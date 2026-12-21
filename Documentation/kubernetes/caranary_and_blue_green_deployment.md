# Kubernetes Deployment Strategies — Part 2: Blue/Green & Canary

In Part 1, we covered **Rolling Update** (gradual swap inside one Deployment) and **Recreate** (stop all → start all). Now we move to the two most popular **zero-downtime, risk-reducing** strategies used across modern production platforms: **Blue/Green** and **Canary**.

---

## Strategy 3: Blue/Green Deployment

### 1. What Is It?
You maintain **two identical production environments** at the same time:
* **Blue (`v1`):** Currently live and serving 100% of real user traffic.
* **Green (`v2`):** Idle staging environment where you deploy, smoke-test, and run automated E2E checks on the new version.

Once **Green** passes every check, you flip the router/Service selector from `Blue` to `Green`—shifting **100% of traffic instantly**. **Blue** stays warm in the background as an instant rollback target.

### 2. How to Remember It for a Long Time (Memory Hook)
> **Analogy: Two Identical Restaurant Kitchens & a Swing Door**
> Kitchen **Blue** is cooking for all customers right now. Meanwhile, you build Kitchen **Green** right next door, test every stove, and taste-test the food. When Green is ready, the waiter simply **swings the serving door** to Green. If a dish tastes bad, swing the door straight back to Blue in **1 second**.

* **Keyword:** *"2 full copies + instant switch (Service selector flip)."*

### 3. How It Works Step-by-Step
1. **Live:** `Service` selector points to `version: blue` (100% traffic → Blue `v1`).
2. **Stage:** Deploy `Green` (`v2`) alongside `Blue` (0% user traffic hits Green).
3. **Test:** Run smoke tests/curl directly against Green using a temporary test Service or `kubectl port-forward`.
4. **Cutover:** Patch the live `Service` selector from `version: blue` to `version: green` (100% traffic → Green `v2`).
5. **Rollback (if needed):** Patch the selector back to `version: blue` instantly.

### 4. Hands-On Kubernetes Example (Ready for Your 3-Node Lab)

```bash
kubectl create ns bg-demo

```

**Step 1: Deploy Blue (`v1`), Green (`v2`), and the Live Service (`blue-green.yaml`)**

```yaml
cat <<EOF "BLUE $(hostname))" (Pod: - -c -f /bin/sh 2 80 Deployment apiVersion: app-blue app: apply apps/v1 bg-demo blue command: containerPort: containers: echo image: kind: kubectl labels: matchLabels: metadata: name: namespace: nginx:1.26-alpine ports: replicas: selector: shop spec: template: v1 version: web |> /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
  namespace: bg-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop
      version: green
  template:
    metadata:
      labels:
        app: shop
        version: green
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          command:
            - /bin/sh
            - -c
            - |
              echo "GREEN v2 (Pod: $(hostname))" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
---
apiVersion: v1
kind: Service
metadata:
  name: shop-live
  namespace: bg-demo
spec:
  selector:
    app: shop
    version: blue     # <-- Traffic switch! Currently pointing to BLUE
  ports:
    - port: 80
      targetPort: 80
EOF

```

**Step 2: Verify Live Traffic Hits Only Blue**

```bash
kubectl run curl-bg -n bg-demo --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "for i in 1 2 3 4; do wget -qO- http://shop-live; done"

```

*Output:* All 4 responses come from `BLUE v1`.

**Step 3: Instant Cutover to Green**

```bash
kubectl patch svc shop-live -n bg-demo -p '{"spec":{"selector":{"version":"green"}}}'

```

Re-run the curl test:

```bash
kubectl run curl-bg -n bg-demo --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "for i in 1 2 3 4; do wget -qO- http://shop-live; done"

```

*Output:* All 4 responses instantly switch to `GREEN v2`!

**Step 4: Instant 1-Second Rollback (If Green Has a Bug)**

```bash
kubectl patch svc shop-live -n bg-demo -p '{"spec":{"selector":{"version":"blue"}}}'

```

### 5. How It Is Used in Industry

* **Tools:** Often automated with **Argo Rollouts** (`blueGreen` strategy with `previewService` and `autoPromotionEnabled: false`), **AWS ALB Target Groups**, or **Harness / GitHub Actions**.
* **Database Gotcha:** Both Blue and Green usually talk to the **same production database**. Always use backward-compatible schema changes (*Expand and Contract* pattern)—never drop a column that Blue still reads before cutover is finalized.

### 6. Pros & Cons

| Pros | Cons |
| --- | --- |
| **Near-zero downtime** during cutover | **2× infrastructure cost** while both Blue and Green run |
| **Instant rollback** (just flip the selector back) | **All-or-nothing blast radius** (100% of users hit Green at once) |
| Full testing on production-identical Green before live users see it | Shared databases require careful backward-compatible migrations |
| No `v1` and `v2` version mixing for users | Long-lived open connections/sessions may drop on cutover |

### 7. Best Scenarios to Use Blue/Green

* **High-uptime customer apps** (banking portals, payment APIs, e-commerce checkout) where instant rollback matters most.
* **Major version releases** where you do not want users seeing a mix of `v1` and `v2` at the same time.

---

## Strategy 4: Canary Deployment

### 1. What Is It?

You roll out the new version (`v2`) to a **tiny slice of real production traffic** first (e.g., **5% or 10%**), while **90–95%** stays safely on `v1`. You monitor error rates, latency, and logs closely. If `v2` looks healthy, you gradually ramp traffic (`5% → 25% → 50% → 100%`). If anything spikes, you route that 5% straight back to `v1`.

### 2. How to Remember It for a Long Time (Memory Hook)

> **Analogy: The Canary in a Coal Mine**
> Coal miners used to carry a small canary bird into the mine. If there was poisonous gas, the bird showed symptoms first—**warning the miners before everyone got hurt**. In DevOps, `v2` is your canary: only a small percentage of users touch it first.

* **Keyword:** *"Small % first → Monitor → Ramp up slowly."*

### 3. How It Works Step-by-Step

1. **Start:** 100% traffic on `v1`.
2. **Canary Release:** Spin up `v2` receiving ~10–25% of requests.
3. **Observe:** Check Prometheus/Grafana metrics (`HTTP 5xx` rate, p99 latency, CPU/RAM).
4. **Promote:** Gradually increase `v2` share (`50% → 100%`) and scale down `v1`.
5. **Abort (if metrics fail):** Immediately delete/scale down `v2` so 100% returns to `v1`.

### 4. Hands-On Kubernetes Example (Native Replica-Ratio Canary)

*(Without a Service Mesh or Argo Rollouts, basic Kubernetes distributes traffic by Pod ratio across a shared Service selector. Example below: **3 `v1` Pods (75%)** + **1 `v2` Pod (25%)**.)*

```bash
kubectl create ns canary-demo

```

```yaml
cat <<EOF "STABLE # $(hostname))" (Pod: - -c -f /bin/sh 3 75% 80 Deployment api api-v1 apiVersion: app: apply apps/v1 canary-demo command: containerPort: containers: echo image: kind: kubectl labels: matchLabels: metadata: name: namespace: nginx:1.26-alpine of ports: replicas: selector: spec: template: traffic v1 version: web |> /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-v2-canary
  namespace: canary-demo
spec:
  replicas: 1          # 25% of traffic
  selector:
    matchLabels:
      app: api
      version: v2
  template:
    metadata:
      labels:
        app: api
        version: v2
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          command:
            - /bin/sh
            - -c
            - |
              echo "CANARY v2 (Pod: $(hostname))" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: canary-demo
spec:
  selector:
    app: api           # Matches BOTH v1 (3 pods) and v2 (1 pod)!
  ports:
    - port: 80
      targetPort: 80
EOF

```

**Test the ~75% / 25% split live:**

```bash
kubectl run curl-canary -n canary-demo --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "for i in \$(seq 1 20); do wget -qO- http://api-svc; done"

```

*Output:* Out of 20 requests, roughly **15** return `STABLE v1` and roughly **5** return `CANARY v2`!

**Promote to 100% (or abort):**

```bash
# Promote:
kubectl scale deploy api-v2-canary -n canary-demo --replicas=4
kubectl scale deploy api-v1 -n canary-demo --replicas=0

# Or Abort (if v2 shows errors):
kubectl scale deploy api-v2-canary -n canary-demo --replicas=0

```

### 5. How It Is Used in Industry

* **Native limitation:** Replica-ratio splitting is coarse (to get a 1% canary, you'd need 99 `v1` Pods + 1 `v2` Pod!).
* **Production standard:** Teams use **Ingress NGINX canary annotations** (`nginx.ingress.kubernetes.io/canary-weight: "5"`), **Argo Rollouts**, **Istio VirtualService**, or **Flagger** to split traffic with exact percentages (e.g., 1%, 5%, 10%) and **automatically roll back** if Prometheus detects elevated `5xx` errors.

### 6. Pros & Cons

| Pros | Cons |
| --- | --- |
| **Lowest real-user risk** (only a small % sees bugs first) | **More complex to manage** (requires metrics/alerts) |
| Lower extra infra cost than full Blue/Green | Native K8s lacks fine-grained % splitting (needs Ingress/Mesh/Argo Rollouts) |
| Validated with **real production traffic**, not just synthetic tests | Both `v1` and `v2` run simultaneously (APIs/DB must be backward-compatible) |
| Supports automated progressive delivery | Slower total rollout time than instant Blue/Green |

### 7. Best Scenarios to Use Canary

* **High-traffic consumer apps & SaaS APIs** where a bad release affecting 100% of users would be catastrophic.
* **Performance-sensitive changes** (new caching logic, JVM tuning, database driver upgrades) you want to validate under real load.

---

## Quick Decision Check: Blue/Green vs. Canary

* **Need instant all-at-once cutover with zero version mixing and 1-second rollback?** → **Blue/Green** (budget permitting).
* **Want to minimize blast radius by testing on a small % of real users first?** → **Canary**.

## Cleanup

```bash
kubectl delete ns bg-demo canary-demo

```

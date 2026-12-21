
# Kubernetes Deployment Strategies — Part 1: Rolling Update & Recreate

Before diving in, let's clarify one quick industry myth from the prompt:
> *"Kubernetes' deployment object helps manage Rolling updates, but we don't recommend it for production software."*

**Nuance / Reality Check:** **Rolling Update IS actually widely used in production** for standard stateless APIs and microservices—especially when paired with proper `readinessProbe`, `preStop` hooks, and `PodDisruptionBudgets`. What enterprises *avoid* in high-stakes production is using a **naive** Rolling Update (no probes, breaking DB migrations, or no automated rollback).

---

## Strategy 1: Rolling Update (`RollingUpdate`)

### 1. What Is It?
Replaces old Pods (`v1`) with new Pods (`v2`) **gradually, a few at a time**, keeping the application available throughout the rollout. It is the **default** strategy in Kubernetes `Deployment`.

### 2. How to Remember It for a Long Time (Memory Hook)
> **Analogy: Changing a Train's Engine / Painting a Bridge Lane by Lane**
> Imagine a 4-lane highway. You don't shut down the whole highway to repave it—you close **1 lane at a time**, repave it, reopen it, and move to the next lane. Cars keep flowing the entire time.

* **Keyword:** *"Gradual swap"* → `maxSurge` (extra lanes you temporarily open) & `maxUnavailable` (lanes allowed closed).

### 3. How It Works Step-by-Step (4-Replica Example)
Suppose `replicas: 4`, `maxSurge: 1`, `maxUnavailable: 1`:
1. **Start:** 4 `v1` Pods running (`[v1, v1, v1, v1]`).
2. **Step 1:** K8s creates 1 new `v2` Pod (`maxSurge: 1` → 5 total) and terminates 1 `v1` Pod (`maxUnavailable: 1` → 3 `v1` left).
3. **Step 2:** Once the new `v2` Pod passes its **`readinessProbe`**, K8s repeats: spawns another `v2`, kills another `v1`.
4. **Finish:** All 4 Pods are now `v2` (`[v2, v2, v2, v2]`). Old `ReplicaSet` stays scaled to `0` for fast rollback.

### 4. Hands-On Kubernetes Example (Ready for Your 3-Node Lab)

```yaml
cat <<EOF # ## ### & (Argo (GitHub (Memory (`Deployment` (`Recreate`) (`maxSurge: (`v1`) (`v2`). (can (cannot (e.g., (must (or (safest!) (since * **0** **Backward-compatible **Instant **Mandatory **Trigger **`readinessProbe`** **all** **stateless *before* *only *same + - --- -f -l / 0 0` 1 1. 1` 1`) 2. 2: 2× 3. 4 5 5% 5. 6. 7. 80 :--- APIs, APIs/DBs) Actions, Argo Best Blue/Green Blue/Green). Both Built CD) CD). CI/CD CPU/RAM Can Cons Deployment E2E EOF Easy Enterprise Environments GitOps Guardrails:** Harder Harness, Hook) How Industry Is It It? Jenkins, Kubernetes Long Never No Pods Proper Pros REST Recreate Remember Rollback:** Rolling RollingUpdate Routine Scenarios Shuts Slower Standard Strategy Teams Time Update Use Used Uses What Zero `25%`) ``` ```bash `kubectl `maxSurge: `maxUnavailable: `v1` `v2` `v2`) a afford an and apiVersion: app="web-rolling" app: apply apps. apps/v1 are at automate back backward-compatible below booting break budgets bug built-in can't capacity changes** compute configured container. containerPort: containers: control database day. default default) deployment/web-rolling dip. doesn't down downtime drop during extra feature first, fixes for frontends, full get go gradually) happen healthy hit httpGet: image image: in initialDelaySeconds: internal into it kind: kubectl labels: like live:** matchLabels: maxSurge: maxUnavailable: metadata: microservices** minimal minor multiple name: namespace: new nginx="nginx:1.27-alpine" nginx:1.26-alpine non-backward-compatible old on path: percentage periodSeconds: pin pipelines port: ports: probes readinessProbe: real releases replicas: right roll rollback rollingUpdate: rollout rollout!). rs run running, selector: send servers set simultaneously so spec: starts stateless status status/undo` strategy: strictly template: temporarily testing than the then* tight time* times to traffic type: undo until up update users using waits watch web web-rolling when where with zero |> **Analogy: Shutting Down a Shop for Renovation ("Closed for Remodeling")**
> You lock the front door, turn off the lights, clear out every customer, replace the entire kitchen overnight, and reopen the next morning.

* **Keyword:** *"Kill all → Start all"* (accepts downtime in exchange for simplicity and zero version mixing).

### 3. How It Works Step-by-Step (4-Replica Example)
1. **Start:** 4 `v1` Pods running (`[v1, v1, v1, v1]`).
2. **Step 1:** K8s terminates all 4 `v1` Pods simultaneously (`[ ]` — **DOWNTIME STARTS**).
3. **Step 2:** Once all `v1` Pods are completely gone, K8s starts 4 `v2` Pods (`[v2, v2, v2, v2]`).
4. **Finish:** `v2` Pods pass readiness checks and traffic resumes (**DOWNTIME ENDS**).

### 4. Hands-On Kubernetes Example

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-recreate
  namespace: default
spec:
  replicas: 3
  strategy:
    type: Recreate    # No maxSurge/maxUnavailable allowed here!
  selector:
    matchLabels:
      app: web-recreate
  template:
    metadata:
      labels:
        app: web-recreate
    spec:
      containers:
        - name: nginx
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
EOF

```

**Trigger an update & watch the downtime gap live:**

```bash
kubectl set image deployment/web-recreate nginx=nginx:1.27-alpine
kubectl get pods -l app=web-recreate -w

```

*(Students will clearly see all 3 old Pods hit `Terminating` before a single new Pod enters `ContainerCreating`!)*

### 5. How It Is Used in Industry

* **Dev / QA / Sandbox environments** where downtime doesn't matter and you want fast, clean resets.
* **Apps using `ReadWriteOnce` (RWO) PVCs** attached to a single disk (if `v1` and `v2` can't both mount the same disk at the same time on different nodes, `RollingUpdate` can deadlock—`Recreate` releases the lock cleanly first).
* **Legacy monoliths or breaking database schema migrations** where `v1` and `v2` *cannot* coexist safely under any circumstances.

### 6. Pros & Cons

| Pros | Cons |
| --- | --- |
| Extremely simple and predictable | **Guaranteed downtime** during every release |
| Zero extra compute/memory overhead | Slow recovery if `v2` fails to start (you have to fix or roll back while down) |
| Clean state—`v1` and `v2` **never** run at the same time | Unacceptable for customer-facing, SLA-backed production apps |
| Safe for `ReadWriteOnce` single-disk workloads | No gradual risk reduction |

### 7. Best Scenarios to Use Recreate

* Non-critical internal tools updated during maintenance windows.
* Dev/test namespaces to save cluster costs.
* Single-replica stateful apps with `ReadWriteOnce` block storage that cannot run two versions simultaneously.

---

## Quick Decision Check: Rolling vs. Recreate

* **Can users tolerate downtime?** → Yes, and `v1`/`v2` can't coexist → **Recreate**.
* **Do users need uptime during updates?** → Yes, and releases are backward-compatible → **Rolling Update** (with `maxUnavailable: 0` + `readinessProbe`).


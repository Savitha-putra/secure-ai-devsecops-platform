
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


Here is a complete, GitHub-ready Markdown guide with **real YAML files**, **step-by-step execution commands**, and **visual explanations** for each of those three `Recreate` scenarios, plus a side-by-side comparison demo for the **Rolling vs. Recreate** decision check.

You can copy this directly into your `README.md` or run it live on your 3-node iximiuz `k8s-omni` cluster.

```markdown
# Deep Dive: When to Use `Recreate` Strategy (With YAML & Step-by-Step Labs)

Let's prepare a dedicated namespace for these labs:
```bash
kubectl create ns recreate-scenarios

```

---

## Scenario 1: Non-Critical Internal Tools (Maintenance Window Updates)

### Real-World Example

An **internal HR leave-portal**, **batch report viewer**, or **Swagger/Admin dashboard** used only by employees during 9 AM–6 PM office hours. Updating it at 11 PM with a 15-second restart has zero business impact, and you don't want old and new versions running together showing conflicting UI/API behavior.

### YAML File (`internal-tool-recreate.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: internal-admin-tool
  namespace: recreate-scenarios
spec:
  replicas: 2
  strategy:
    type: Recreate   # Stops all v1 pods before starting v2 pods
  selector:
    matchLabels:
      app: internal-admin-tool
  template:
    metadata:
      labels:
        app: internal-admin-tool
    spec:
      containers:
        - name: admin-ui
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 3

```

### Step-by-Step Execution

```bash
# 1. Deploy v1
kubectl apply -f internal-tool-recreate.yaml
kubectl get pods -n recreate-scenarios -l app=internal-admin-tool -w
# (Press Ctrl+C once both Pods are Running)

# 2. Trigger the maintenance-window update to v2
kubectl set image deployment/internal-admin-tool admin-ui=nginx:1.27-alpine -n recreate-scenarios

# 3. Watch the exact stop-all -> start-all sequence
kubectl get pods -n recreate-scenarios -l app=internal-admin-tool -w

```

**What students should notice:** Both `1.26` Pods enter `Terminating` and **disappear completely** before Kubernetes starts a single `1.27` Pod. Zero version mixing, simple and clean.

---

## Scenario 2: Dev / Test Namespaces (Saving Cluster Costs)

### Real-World Example

A **Dev or QA namespace** running on a small, cost-capped node pool where you have limited CPU/RAM. With a `RollingUpdate` (`maxSurge: 1`), Kubernetes temporarily needs **extra CPU and memory** to spin up the new Pod *before* killing the old one. In tight dev clusters, that extra Pod gets stuck in `Pending` (`Insufficient cpu/memory`). `Recreate` frees the old Pod's resources **first**, so the new Pod always fits.

### YAML File (`dev-app-recreate.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dev-api
  namespace: recreate-scenarios
spec:
  replicas: 2
  strategy:
    type: Recreate   # Releases old CPU/RAM before requesting new CPU/RAM
  selector:
    matchLabels:
      app: dev-api
  template:
    metadata:
      labels:
        app: dev-api
    spec:
      containers:
        - name: api
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
              memory: 128Mi
            limits:
              cpu: 300m
              memory: 256Mi

```

### Step-by-Step Execution

```bash
# 1. Deploy the dev API
kubectl apply -f dev-app-recreate.yaml

# 2. Check resource requests allocated
kubectl describe deploy dev-api -n recreate-scenarios | grep -A 6 "Requests"

# 3. Update to v2 without needing extra surge capacity
kubectl set image deployment/dev-api api=nginx:1.27-alpine -n recreate-scenarios
kubectl rollout status deployment/dev-api -n recreate-scenarios

```

**What students should notice:** Peak cluster usage during the rollout stays at `2 × 200m = 400m` CPU instead of spiking to `600m` CPU (`3 × 200m`).

---

## Scenario 3: Single-Replica Stateful App with `ReadWriteOnce` (`RWO`) Storage

### Real-World Example

A **single-replica Jenkins server, SonarQube, Prometheus, or SQLite/PostgreSQL** backed by a `ReadWriteOnce` (`RWO`) block volume (like AWS EBS, Azure Disk, or local-path).

**Why `RollingUpdate` breaks here:**

* An `RWO` disk can usually only be mounted on **one Node** at a time.
* If `RollingUpdate` tries to start `v2` on `node-02` while `v1` is still holding the disk lock on `node-01`, `v2` gets stuck forever in **`ContainerCreating`** with a **`Multi-Attach error for volume`**.
* **`Recreate` solves this completely:** It terminates `v1` first (releasing the volume lock cleanly), and *only then* starts `v2` and attaches the disk safely.

### YAML File (`rwo-app-recreate.yaml`)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-rwo-pvc
  namespace: recreate-scenarios
spec:
  accessModes:
    - ReadWriteOnce   # Single-node mount only!
  resources:
    requests:
      storage: 500Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: single-stateful-app
  namespace: recreate-scenarios
spec:
  replicas: 1
  strategy:
    type: Recreate    # Mandatory to prevent Multi-Attach deadlock on RWO volumes!
  selector:
    matchLabels:
      app: single-stateful-app
  template:
    metadata:
      labels:
        app: single-stateful-app
    spec:
      volumes:
        - name: app-data
          persistentVolumeClaim:
            claimName: app-rwo-pvc
      containers:
        - name: web
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: app-data
              mountPath: /usr/share/nginx/html

```

### Step-by-Step Execution

```bash
# 1. Deploy the PVC and single-replica app
kubectl apply -f rwo-app-recreate.yaml
kubectl get pvc,pods -n recreate-scenarios

# 2. Write persistent data to the RWO volume
kubectl exec -n recreate-scenarios deploy/single-stateful-app -- \
  sh -c "echo 'Saved on RWO disk!' > /usr/share/nginx/html/index.html"

# 3. Update the image (v1 terminates -> releases disk -> v2 starts -> reattaches disk)
kubectl set image deployment/single-stateful-app web=nginx:1.27-alpine -n recreate-scenarios
kubectl get pods -n recreate-scenarios -l app=single-stateful-app -w

# 4. Verify the data survived the update
kubectl exec -n recreate-scenarios deploy/single-stateful-app -- \
  cat /usr/share/nginx/html/index.html

```

**Expected Output:** `Saved on RWO disk!` — zero deadlock, zero data loss.

---

## Quick Decision Check: Rolling Update vs. Recreate

| Question | Answer | Best Strategy | Key YAML Setting |
| --- | --- | --- | --- |
| Can users tolerate brief downtime, and `v1`/`v2` **cannot** coexist? | **Yes** | **`Recreate`** | `strategy.type: Recreate` |
| Do users need **zero downtime**, and releases are backward-compatible? | **Yes** | **`RollingUpdate`** | `maxUnavailable: 0`, `maxSurge: 1`, + `readinessProbe` |

### Zero-Downtime `RollingUpdate` Reference YAML (`zero-downtime-rolling.yaml`)

Use this to show students the exact contrast right after running the `Recreate` labs:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prod-web-rolling
  namespace: recreate-scenarios
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # Never drop below 3 healthy pods!
      maxSurge: 1         # Spin up 1 extra v2 pod before killing any v1 pod
  selector:
    matchLabels:
      app: prod-web-rolling
  template:
    metadata:
      labels:
        app: prod-web-rolling
    spec:
      containers:
        - name: nginx
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
          readinessProbe: # Mandatory: K8s waits until v2 is healthy before routing traffic
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 3

```

### Run & Compare Side-by-Side

```bash
kubectl apply -f zero-downtime-rolling.yaml
kubectl set image deployment/prod-web-rolling nginx=nginx:1.27-alpine -n recreate-scenarios
kubectl get pods -n recreate-scenarios -l app=prod-web-rolling -w

```

**What students should notice:** You **always** have at least 3 healthy Pods running during the update—1 new `v2` Pod boots and passes its `readinessProbe` *before* Kubernetes terminates an old `v1` Pod.

---

## Cleanup

```bash
kubectl delete ns recreate-scenarios

```


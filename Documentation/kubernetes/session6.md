Here is **Session 6 – Part A: Detailed Core Concepts** covering **RBAC, ServiceAccounts, NetworkPolicies, and Pod Security**.

As with Session 5, everything is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`. We will break Session 6 into the same structured parts:

* **Part A (This message):** Detailed Core Concepts (RBAC, ServiceAccounts, NetworkPolicies, Pod Security)
* **Part B:** 25 Killercoda / Minikube Hands-On Tasks (Set 1) with Solutions
* **Part C:** 25 Killercoda / Minikube Hands-On Tasks (Set 2) with Solutions
* **Part D:** 25 Home Mini-Projects with In-Depth Solutions
* **Part E:** 25+ Interview Questions & Answers

---

```markdown
# Session 6 (Part A): Security — RBAC, ServiceAccounts, NetworkPolicies & Pod Security

Welcome to **Session 6**! In production Kubernetes clusters, **security is not optional**. If someone accidentally runs `kubectl delete ns prod` or a compromised Pod talks directly to your database, the impact can be severe.

Today we learn the **4 pillars of Kubernetes Security**:
1. **Authentication & ServiceAccounts:** *Who are you?* (Humans vs. Pods)
2. **RBAC (Role-Based Access Control):** *What are you allowed to do?*
3. **NetworkPolicies:** *Who is allowed to talk to whom over the network?*
4. **Pod Security:** *How do we lock down the container itself?*

---

## Module 1: ServiceAccounts & Authentication

Every request that reaches the Kubernetes API server goes through three gates in order:
1. **Authentication (AuthN):** Verifies *identity* (Certificates, OIDC tokens, Bearer tokens).
2. **Authorization (AuthZ):** Checks *permissions* (RBAC).
3. **Admission Control:** Validates/mutates the request (e.g., Pod Security Admission, ResourceQuotas).

### Humans vs. ServiceAccounts
* **Normal Users (Humans):** Managed *outside* Kubernetes (e.g., Active Directory, AWS IAM, Google Workspace, client X.509 certificates).
* **ServiceAccounts (`sa`):** Managed *inside* Kubernetes. They give **Pods** an identity so applications (like Jenkins, Argo CD, Prometheus, or custom automation scripts) can authenticate to the Kubernetes API server.

> **Important Security Rule:** Every namespace has a `default` ServiceAccount. **Never grant broad permissions to the `default` ServiceAccount!** Always create a dedicated ServiceAccount per application and follow the **Principle of Least Privilege**.

---

## Module 2: RBAC (Role-Based Access Control)

RBAC answers: *"Which API actions (`verbs`) can this identity (`subject`) perform on which Kubernetes objects (`resources`)?"*

### The 4 Core RBAC Objects

| Object | Scope | What It Does |
| :--- | :--- | :--- |
| **`Role`** | Namespaced | Defines permissions inside **one specific namespace**. |
| **`ClusterRole`** | Cluster-wide | Defines permissions across **all namespaces** (or for cluster-scoped objects like `nodes`, `pv`, `namespaces`). |
| **`RoleBinding`** | Namespaced | Attaches a `Role` (or `ClusterRole`) to a user/group/ServiceAccount inside **one namespace**. |
| **`ClusterRoleBinding`** | Cluster-wide | Attaches a `ClusterRole` to a user/group/ServiceAccount across the **entire cluster**. |

### Key RBAC Fields
* **`apiGroups`:** Which API group the resource belongs to.
  * `""` (empty string) = Core API group (`pods`, `services`, `configmaps`, `secrets`, `nodes`, `persistentvolumeclaims`).
  * `"apps"` = `deployments`, `replicasets`, `statefulsets`, `daemonsets`.
  * `"batch"` = `jobs`, `cronjobs`.
* **`resources`:** Plural names of objects (e.g., `["pods", "pods/log"]`).
* **`verbs`:** Actions allowed (e.g., `["get", "list", "watch", "create", "update", "patch", "delete"]`).

### Testing Permissions Quickly (`kubectl auth can-i`)
Before applying changes or troubleshooting `403 Forbidden` errors, always test permissions with:
```bash
kubectl auth can-i list pods -n dev --as=system:serviceaccount:dev:my-sa
kubectl auth can-i delete deployments -n prod --as=alice

```

---

## Module 3: NetworkPolicies (Kubernetes Firewalls)

### The Default Kubernetes Networking Behavior

By default, Kubernetes uses a **flat, wide-open network**:

* Every Pod can talk to **every other Pod** in every namespace with **no restrictions**.
* If a frontend web Pod gets hacked, an attacker can immediately scan and hit your database Pod.

A **`NetworkPolicy`** acts like a **software firewall** at the Pod level (enforced by your CNI plugin such as Calico, Cilium, or Weave).

### How NetworkPolicies Work (Allow-List Model)

* If **no** NetworkPolicy selects a Pod → **All traffic is allowed.**
* The moment **even one** NetworkPolicy selects a Pod (for `Ingress` or `Egress`) → **All traffic not explicitly allowed is DENIED** (*default deny*).
* NetworkPolicies are **additive** (union of all matching policies). There is **no** explicit `deny` rule.

### Essential Selectors in a NetworkPolicy

* **`podSelector`:** Matches Pods using labels inside the **same namespace**.
* **`namespaceSelector`:** Matches all Pods inside namespaces that have specific labels.
* **`ipBlock`:** Matches external IP ranges using CIDR notation (e.g., `10.0.0.0/8` or `0.0.0.0/0` with `except`).

> **Critical Gotcha (AND vs. OR in `from` / `to`):**
> * **Two separate list items (`-`) = OR** (matches either rule).
> * **Two selectors under the same list item = AND** (must match both namespace label AND pod label).
> 
> 

### Best Practice: Start with Default Deny

Production namespaces typically apply a baseline **Default Deny Ingress** policy first, then selectively open only required paths (e.g., *Frontend → Backend on port 8080*, *Backend → DB on port 5432*).

---

## Module 4: Pod Security (Hardening Containers)

Even if RBAC and NetworkPolicies are tight, a container running as `root` can still be risky. We lock down containers using **`securityContext`** and **Pod Security Admission (PSA)**.

### 1. Container & Pod `securityContext`

Applied directly inside the Pod YAML:

* **`runAsNonRoot: true`:** Refuses to start the container if the image tries to run as UID `0` (`root`).
* **`runAsUser: 1000`:** Runs the container process as a non-root user ID.
* **`readOnlyRootFilesystem: true`:** Prevents attackers from modifying binaries or dropping malware scripts inside the container filesystem (use `emptyDir` for `/tmp` if the app needs scratch space).
* **`allowPrivilegeEscalation: false`:** Blocks processes inside the container from gaining more privileges than their parent process.
* **`capabilities.drop: ["ALL"]`:** Drops unnecessary Linux kernel capabilities (you can selectively add back only what is needed, e.g., `NET_BIND_SERVICE`).

### 2. Pod Security Admission (PSA) Standards

Kubernetes replaces the older deprecated PodSecurityPolicy (PSP) with built-in **Pod Security Standards** enforced at the **Namespace** level via labels:

| Level | Description | Typical Use Case |
| --- | --- | --- |
| **`privileged`** | Unrestricted (allows everything). | System components (`kube-system`, CNI plugins). |
| **`baseline`** | Blocks known privilege escalations (no `hostNetwork`, no `privileged: true`). | Standard dev/test workloads. |
| **`restricted`** | Heavily hardened (must run non-root, drop `ALL` capabilities, `allowPrivilegeEscalation: false`). | Production application namespaces. |

#### PSA Enforcement Modes (Label Prefixes)

* **`enforce`:** Rejects non-compliant Pods immediately.
* **`audit`:** Allows the Pod, but records an audit log event.
* **`warn`:** Allows the Pod, but prints a warning to the user's terminal.

Example namespace label:

```bash
kubectl label ns prod pod-security.kubernetes.io/enforce=restricted

```
Here is **Session 6 – Part B: 25 Killercoda / Minikube Hands-On Tasks (Set 1: ServiceAccounts, RBAC, NetworkPolicies & Pod Security)** with step-by-step solutions and in-depth explanations.

Everything is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`.

```markdown
# Session 6 (Part B): 25 Killercoda / Minikube Hands-On Tasks (Set 1)

> **Lab Environment Setup:** All tasks run smoothly on **Killercoda (Kubernetes Playground)** or **Minikube / Kind** on WSL2.
> Create a dedicated namespace for this session:
> ```bash
> kubectl create ns sec-lab
> ```

---

## Module 1: ServiceAccounts & RBAC Hands-On Tasks (Tasks 1–10)

### Task 1: Inspect the `default` ServiceAccount in a Namespace
**Goal:** View the `default` ServiceAccount created automatically inside `sec-lab` and check its YAML definition.

**Solution:**
```bash
kubectl get sa -n sec-lab
kubectl get sa default -n sec-lab -o yaml

```

**In-Depth Explanation:** Every Kubernetes namespace automatically gets a `default` ServiceAccount. Any Pod that doesn't specify `spec.serviceAccountName` runs using `default`, which typically has zero API permissions in modern clusters.

---

### Task 2: Create a Dedicated ServiceAccount (`app-reader-sa`)

**Goal:** Create a ServiceAccount named `app-reader-sa` inside `sec-lab` imperatively.

**Solution:**

```bash
kubectl create serviceaccount app-reader-sa -n sec-lab
# Verify:
kubectl get sa app-reader-sa -n sec-lab

```

**In-Depth Explanation:** Best practice is to create one dedicated ServiceAccount per application (or microservice) so you can grant minimal permissions without affecting other workloads.

---

### Task 3: Create a Short-Lived Token for a ServiceAccount

**Goal:** Generate a temporary Bearer token (valid for 1 hour) for `app-reader-sa` using the TokenRequest API.

**Solution:**

```bash
kubectl create token app-reader-sa -n sec-lab --duration=1h

```

**In-Depth Explanation:** Since Kubernetes 1.24+, Kubernetes no longer auto-creates permanent Secret tokens for ServiceAccounts. `kubectl create token` generates a short-lived, bound JWT token—much safer if accidentally leaked.

---

### Task 4: Create a Read-Only `Role` for Pods

**Goal:** Create a `Role` named `pod-reader` inside `sec-lab` that allows `get`, `list`, and `watch` on `pods` and `pods/log`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: sec-lab
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
EOF

```

**In-Depth Explanation:** Notice `apiGroups: [""]` (empty string) represents the Core API group (`pods`, `services`, `configmaps`, `secrets`). Sub-resources like logs are written as `pods/log`.

---

### Task 5: Bind the `Role` to the ServiceAccount (`RoleBinding`)

**Goal:** Attach the `pod-reader` Role to `app-reader-sa` inside `sec-lab`.

**Solution:**

```bash
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=sec-lab:app-reader-sa \
  -n sec-lab

```

**Verify:**

```bash
kubectl describe rolebinding pod-reader-binding -n sec-lab

```

**In-Depth Explanation:** A `Role` only defines *what* can be done; a `RoleBinding` connects *who* (`subject`) gets those permissions inside that specific namespace.

---

### Task 6: Test Permissions Using `kubectl auth can-i`

**Goal:** Verify that `app-reader-sa` can list pods in `sec-lab`, cannot delete pods in `sec-lab`, and cannot list pods in `default`.

**Solution:**

```bash
# Should return: yes
kubectl auth can-i list pods -n sec-lab --as=system:serviceaccount:sec-lab:app-reader-sa

# Should return: no
kubectl auth can-i delete pods -n sec-lab --as=system:serviceaccount:sec-lab:app-reader-sa

# Should return: no
kubectl auth can-i list pods -n default --as=system:serviceaccount:sec-lab:app-reader-sa

```

**In-Depth Explanation:** The `--as=system:serviceaccount:<namespace>:<sa-name>` flag lets you impersonate any ServiceAccount to test RBAC safely before deploying an app.

---

### Task 7: Run a Pod Using `app-reader-sa` and Query the API Server

**Goal:** Launch a Pod named `rbac-test-pod` using `app-reader-sa`, install/use `curl` (or `bitnami/kubectl`), and prove it can list Pods in `sec-lab` from *inside* the cluster.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: rbac-test-pod
  namespace: sec-lab
spec:
  serviceAccountName: app-reader-sa
  containers:
    - name: kubectl-box
      image: bitnami/kubectl:latest
      command: ["sleep", "3600"]
EOF

```

Test inside the Pod:

```bash
kubectl exec -n sec-lab rbac-test-pod -- kubectl get pods -n sec-lab
# This should fail with Forbidden:
kubectl exec -n sec-lab rbac-test-pod -- kubectl get secrets -n sec-lab

```

**In-Depth Explanation:** By default, Kubernetes automatically mounts the ServiceAccount token at `/var/run/secrets/kubernetes.io/serviceaccount/token` inside the container, allowing `kubectl` or SDKs to authenticate automatically.

---

### Task 8: Disable Automatic Token Mounting for Apps That Don't Need API Access

**Goal:** Create a Pod named `no-token-pod` with `automountServiceAccountToken: false`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: no-token-pod
  namespace: sec-lab
spec:
  automountServiceAccountToken: false
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
EOF

```

**Verify:**

```bash
kubectl exec -n sec-lab no-token-pod -- ls /var/run/secrets/kubernetes.io/serviceaccount

```

**In-Depth Explanation:** The directory will not exist. Most web frontends and databases don't talk to the Kubernetes API—disabling token automounting reduces the blast radius if a container is compromised.

---

### Task 9: Create a `ClusterRole` for Viewing Nodes

**Goal:** Create a `ClusterRole` named `node-viewer` that allows `get`, `list`, and `watch` on `nodes`.

**Solution:**

```bash
kubectl create clusterrole node-viewer --verb=get,list,watch --resource=nodes
kubectl get clusterrole node-viewer -o yaml

```

**In-Depth Explanation:** Because `nodes` are cluster-scoped (they don't belong to any namespace), you **must** use a `ClusterRole` (not a `Role`) to grant access to them.

---

### Task 10: Bind a `ClusterRole` with `ClusterRoleBinding` vs `RoleBinding`

**Goal:** Bind `node-viewer` to `app-reader-sa` using a `ClusterRoleBinding`, verify with `can-i`, and understand why `RoleBinding` can also reference a `ClusterRole`.

**Solution:**

```bash
kubectl create clusterrolebinding node-viewer-binding \
  --clusterrole=node-viewer \
  --serviceaccount=sec-lab:app-reader-sa

kubectl auth can-i list nodes --as=system:serviceaccount:sec-lab:app-reader-sa

```

**In-Depth Explanation:** A `ClusterRoleBinding` grants permissions cluster-wide. Alternatively, you can bind a built-in `ClusterRole` (like `view` or `edit`) using a namespaced **`RoleBinding`**—this gives the user that `ClusterRole`'s rules **only inside that single namespace**.

---

## Module 2: NetworkPolicy Hands-On Tasks (Tasks 11–18)

### Task 11: Deploy a 2-Tier Test Setup (Frontend + Backend)

**Goal:** Create two Pods in `sec-lab`: `backend` (Nginx, label `role=backend`) with a ClusterIP Service, and `frontend` (BusyBox, label `role=frontend`).

**Solution:**

```bash
kubectl run backend -n sec-lab --image=nginx:1.27-alpine --labels="role=backend" --expose --port=80
kubectl run frontend -n sec-lab --image=busybox:1.36 --labels="role=frontend" --command -- sleep 3600
kubectl run intruder -n sec-lab --image=busybox:1.36 --labels="role=intruder" --command -- sleep 3600

```

**Verify default open network:**

```bash
kubectl exec -n sec-lab intruder -- wget -qO- --timeout=2 http://backend

```

**In-Depth Explanation:** With no NetworkPolicy applied, **both** `frontend` and `intruder` can reach `backend` freely.

---

### Task 12: Apply a Default-Deny Ingress NetworkPolicy

**Goal:** Block **all** incoming traffic to all Pods in `sec-lab`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: sec-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
EOF

```

**Test:**

```bash
kubectl exec -n sec-lab frontend -- wget -qO- --timeout=2 http://backend

```

**In-Depth Explanation:** `podSelector: {}` matches **every Pod** in `sec-lab`. Because no `ingress:` allow rules are specified, all incoming connections time out (assuming your cluster uses a NetworkPolicy-enforcing CNI like Calico or Cilium).

---

### Task 13: Allow Only `frontend` Pods to Reach `backend` on Port 80

**Goal:** Create an additive NetworkPolicy named `allow-frontend-to-backend` that allows TCP port `80` only from Pods labeled `role=frontend`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: sec-lab
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 80
EOF

```

**Test:**

```bash
# Allowed:
kubectl exec -n sec-lab frontend -- wget -qO- --timeout=2 http://backend
# Blocked:
kubectl exec -n sec-lab intruder -- wget -qO- --timeout=2 http://backend

```

**In-Depth Explanation:** NetworkPolicies are **additive**. Even though `default-deny-ingress` is still active, `allow-frontend-to-backend` opens the exact path from `role=frontend` to `role=backend` on TCP `80`.

---

### Task 14: Allow Cross-Namespace Ingress Using `namespaceSelector`

**Goal:** Label a second namespace (`web-ns`) with `access=granted`, and allow Pods in `web-ns` to reach `backend` in `sec-lab`.

**Solution:**

```bash
kubectl create ns web-ns
kubectl label ns web-ns access=granted

```

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-ns
  namespace: sec-lab
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              access: granted
      ports:
        - protocol: TCP
          port: 80
EOF

```

**In-Depth Explanation:** `namespaceSelector` lets you control traffic across namespace boundaries using namespace labels.

---

### Task 15: Combine `namespaceSelector` AND `podSelector` (The Classic Gotcha!)

**Goal:** Allow traffic **only** from Pods labeled `app=portal` **inside** namespaces labeled `access=granted`.

**Solution:**

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            access: granted
        podSelector:            # <-- NO dash (-) here = AND logic!
          matchLabels:
            app: portal

```

**In-Depth Explanation:** Removing the `-` before `podSelector` combines both selectors with **AND** logic. If you accidentally put a `-` in front of `podSelector`, it becomes **OR** logic—opening your backend to every Pod in `access=granted` namespaces *and* every `app=portal` Pod in `sec-lab`.

---

### Task 16: Create a Default-Deny Egress Policy (While Keeping DNS Working!)

**Goal:** Block outbound internet/pod traffic from `intruder`, while still allowing DNS lookups on UDP/TCP port `53`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-egress-allow-dns
  namespace: sec-lab
spec:
  podSelector:
    matchLabels:
      role: intruder
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector: {}
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
EOF

```

**In-Depth Explanation:** When writing `Egress` policies, **always remember to allow port `53` to CoreDNS**—otherwise, Pods won't even be able to resolve Kubernetes Service names!

---

### Task 17: Allow Egress to a Specific CIDR Range Using `ipBlock`

**Goal:** Allow `frontend` to call an external subnet `192.0.2.0/24` on port `443`, excluding `192.0.2.10/32`.

**Solution:**

```yaml
egress:
  - to:
      - ipBlock:
          cidr: 192.0.2.0/24
          except:
            - 192.0.2.10/32
    ports:
      - protocol: TCP
        port: 443

```

**In-Depth Explanation:** `ipBlock` is used for external IPs outside the Kubernetes cluster (such as an external RDS database, payment gateway, or corporate API).

---

### Task 18: Clean Up NetworkPolicies for Next Section

**Goal:** Remove test NetworkPolicies and the extra `web-ns` namespace.

**Solution:**

```bash
kubectl delete networkpolicy --all -n sec-lab
kubectl delete ns web-ns

```

---

## Module 3: Pod Security Hands-On Tasks (Tasks 19–25)

### Task 19: Run a Container as a Non-Root User (`runAsNonRoot` & `runAsUser`)

**Goal:** Deploy a Pod named `nonroot-pod` running as UID `1000` and verify `id` inside the container.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nonroot-pod
  namespace: sec-lab
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
EOF

```

**Verify:**

```bash
kubectl exec -n sec-lab nonroot-pod -- id

```

**In-Depth Explanation:** Output will show `uid=1000 gid=3000`. Even if an attacker achieves Remote Code Execution (RCE) inside the container, they do not have `root` privileges.

---

### Task 20: Observe `CreateContainerConfigError` When `runAsNonRoot: true` Meets a Root Image

**Goal:** Run `nginx:1.27-alpine` with `runAsNonRoot: true` (and no `runAsUser`) and diagnose why it refuses to start.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: root-blocked-pod
  namespace: sec-lab
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      securityContext:
        runAsNonRoot: true
EOF

```

**Verify:**

```bash
kubectl get pod root-blocked-pod -n sec-lab
kubectl describe pod root-blocked-pod -n sec-lab | tail -n 10

```

**In-Depth Explanation:** Standard `nginx` starts as UID `0` (root), so the kubelet blocks it with `CreateContainerConfigError: container has runAsNonRoot and image will run as root`.

---

### Task 21: Lock Down the Container Filesystem (`readOnlyRootFilesystem: true`)

**Goal:** Run a Pod with a read-only root filesystem and mount a writable `emptyDir` at `/tmp`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: ro-pod
  namespace: sec-lab
spec:
  volumes:
    - name: tmp-vol
      emptyDir: {}
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
      volumeMounts:
        - name: tmp-vol
          mountPath: /tmp
EOF

```

**Test:**

```bash
kubectl exec -n sec-lab ro-pod -- touch /etc/hack.txt   # Fails (Read-only file system)
kubectl exec -n sec-lab ro-pod -- touch /tmp/safe.txt   # Succeeds

```

---

### Task 22: Drop All Linux Capabilities (`capabilities.drop: ["ALL"]`)

**Goal:** Harden a container by dropping all Linux kernel capabilities and preventing privilege escalation.

**Solution:**

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL

```

**In-Depth Explanation:** Dropping `ALL` removes dangerous kernel powers (like `NET_RAW`, `SYS_ADMIN`, `CHOWN`) that could otherwise be abused for container escapes.

---

### Task 23: Enforce Pod Security Admission (`restricted`) on a Namespace

**Goal:** Create a namespace `prod-sec` labeled with `pod-security.kubernetes.io/enforce=restricted` and test launching an unhardened Pod inside it.

**Solution:**

```bash
kubectl create ns prod-sec
kubectl label ns prod-sec pod-security.kubernetes.io/enforce=restricted

# Try launching a default BusyBox pod (should be rejected!):
kubectl run bad-pod -n prod-sec --image=busybox:1.36 --command -- sleep 3600

```

**In-Depth Explanation:** The API server immediately rejects the Pod, listing exactly which `restricted` fields are missing (`allowPrivilegeEscalation: false`, `runAsNonRoot: true`, `capabilities.drop: ["ALL"]`, `seccompProfile.type: RuntimeDefault`).

---

### Task 24: Deploy a Fully `restricted`-Compliant Pod

**Goal:** Launch a Pod named `secure-pod` inside `prod-sec` that passes all `restricted` Pod Security Admission checks.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: prod-sec
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
EOF

```

**Verify:**

```bash
kubectl get pod secure-pod -n prod-sec

```

**In-Depth Explanation:** This is the gold-standard baseline Pod security spec required by most enterprise and banking Kubernetes clusters.

---

### Task 25: Clean Up All Session 6 Part B Resources

**Goal:** Remove `sec-lab`, `prod-sec`, and the `node-viewer` cluster RBAC objects.

**Solution:**

```bash
kubectl delete ns sec-lab prod-sec
kubectl delete clusterrolebinding node-viewer-binding
kubectl delete clusterrole node-viewer

```

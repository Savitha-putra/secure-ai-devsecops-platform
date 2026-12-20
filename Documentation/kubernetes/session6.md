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


Here is **Session 6 – Part C: 25 Killercoda / Minikube Hands-On Tasks (Set 2: Advanced RBAC, NetworkPolicies & Pod Security)** with step-by-step solutions and in-depth explanations.

Everything is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`.

```markdown
# Session 6 (Part C): 25 Killercoda / Minikube Hands-On Tasks (Set 2)

> **Lab Environment Setup:** Continue in the `sec-lab` namespace from Part B (`kubectl create ns sec-lab` if starting fresh).
> These tasks focus on **real-world production security**: debugging RBAC failures, aggregating ClusterRoles, multi-tier NetworkPolicies, and hardening containers against Kubernetes Pod Security Admission (`baseline` & `restricted`).

---

## Module 1: Advanced RBAC & ServiceAccounts (Tasks 26–33)

### Task 26: Grant Access Only to a Specific Named Resource (`resourceNames`)
**Goal:** Create a `Role` named `single-cm-reader` in `sec-lab` that allows `get` **only** on a ConfigMap named `app-config` (not any other ConfigMap).

**Solution:**
```yaml
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: single-cm-reader
  namespace: sec-lab
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["app-config"]
    verbs: ["get"]
EOF

```

**In-Depth Explanation:** `resourceNames` narrows permissions down to exact object names—ideal when a microservice needs to read one specific Secret or ConfigMap without listing all of them in the namespace. *(Note: `list` and `create` cannot be restricted by `resourceNames`.)*

---

### Task 27: Bind a Built-In `ClusterRole` (`view`) Inside a Single Namespace

**Goal:** Give `app-reader-sa` read-only access to standard workloads (Deployments, Services, Pods) **only inside `sec-lab`** without creating a custom Role.

**Solution:**

```bash
kubectl create rolebinding sa-view-binding \
  --clusterrole=view \
  --serviceaccount=sec-lab:app-reader-sa \
  -n sec-lab

```

**Verify:**

```bash
kubectl auth can-i list deployments -n sec-lab --as=system:serviceaccount:sec-lab:app-reader-sa
kubectl auth can-i list deployments -n default --as=system:serviceaccount:sec-lab:app-reader-sa

```

**In-Depth Explanation:** A `RoleBinding` referencing a `ClusterRole` limits the `ClusterRole`'s permissions strictly to the `RoleBinding`'s namespace. This is one of the cleanest ways to reuse Kubernetes' built-in `view`, `edit`, and `admin` roles.

---

### Task 28: List All Permissions of a ServiceAccount (`kubectl auth can-i --list`)

**Goal:** Audit everything `app-reader-sa` is currently allowed to do inside `sec-lab`.

**Solution:**

```bash
kubectl auth can-i --list -n sec-lab --as=system:serviceaccount:sec-lab:app-reader-sa

```

**In-Depth Explanation:** This is your go-to RBAC audit command. It prints every resource, API group, and allowed verb so you can quickly spot overly broad permissions.

---

### Task 29: Bind a `Role` to a Group Instead of a Single User

**Goal:** Grant the `pod-reader` Role in `sec-lab` to an entire OIDC/AD group named `dev-team`.

**Solution:**

```bash
kubectl create rolebinding dev-team-pods \
  --role=pod-reader \
  --group=dev-team \
  -n sec-lab

```

**Test:**

```bash
kubectl auth can-i list pods -n sec-lab --as=ravi --as-group=dev-team

```

**In-Depth Explanation:** In enterprise banking/cloud clusters, permissions are almost always bound to **Groups** (synced from Active Directory / Azure AD / Okta) rather than individual usernames, so onboarding/offboarding is handled centrally.

---

### Task 30: Create an Aggregated `ClusterRole` (How Operators Extend `view`/`edit`)

**Goal:** Create a `ClusterRole` labeled with `rbac.authorization.k8s.io/aggregate-to-view: "true"` to automatically extend the built-in `view` role with read access to `networkpolicies`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: view-netpol-extension
  labels:
    rbac.authorization.k8s.io/aggregate-to-view: "true"
rules:
  - apiGroups: ["networking.k8s.io"]
    resources: ["networkpolicies"]
    verbs: ["get", "list", "watch"]
EOF

```

**In-Depth Explanation:** Kubernetes automatically merges the rules of any `ClusterRole` carrying the `aggregate-to-view: "true"` label into the main `view` ClusterRole. This is how tools like Argo CD or Cert-Manager seamlessly extend default user roles.

---

### Task 31: Grant Access to `pods/exec` and `pods/portforward` Sub-Resources

**Goal:** Create a Role named `pod-debugger` allowing developers to exec into Pods and port-forward to them in `sec-lab`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-debugger
  namespace: sec-lab
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
  - apiGroups: [""]
    resources: ["pods/exec", "pods/portforward"]
    verbs: ["create"]
EOF

```

**In-Depth Explanation:** Notice `pods/exec` requires the **`create`** verb (not `get` or `exec`). This is a frequent interview and CKA exam trick!

---

### Task 32: Create a Role for Restarting Deployments (`apps` API Group)

**Goal:** Allow a CI/CD ServiceAccount (`ci-sa`) to trigger `kubectl rollout restart deployment` in `sec-lab` without allowing `delete`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deploy-restarter
  namespace: sec-lab
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "patch", "update"]
EOF

```

**In-Depth Explanation:** `kubectl rollout restart` works by patching an annotation (`kubectl.kubernetes.io/restartedAt`) on the Deployment's Pod template—so `patch` is required, while `delete` stays blocked.

---

### Task 33: Disable Token Automounting at the `ServiceAccount` Level

**Goal:** Create a ServiceAccount `no-api-sa` that disables token mounting by default for **every** Pod that uses it.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: no-api-sa
  namespace: sec-lab
automountServiceAccountToken: false
EOF

```

**In-Depth Explanation:** Setting `automountServiceAccountToken: false` on the ServiceAccount is cleaner and safer than remembering to set it on every individual Pod YAML.

---

## Module 2: Advanced NetworkPolicy Patterns (Tasks 34–41)

### Task 34: Create a 3-Tier Microservice Network Isolation Setup

**Goal:** Deploy `web` (`tier=web`), `api` (`tier=api`), and `db` (`tier=db`) Pods in `sec-lab` with default-deny on both Ingress and Egress.

**Solution:**

```bash
kubectl run web -n sec-lab --image=busybox:1.36 --labels="tier=web" --command -- sleep 3600
kubectl run api -n sec-lab --image=nginx:1.27-alpine --labels="tier=api" --expose --port=80
kubectl run db -n sec-lab --image=nginx:1.27-alpine --labels="tier=db" --expose --port=80

```

Apply default-deny for both Ingress and Egress:

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: sec-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
EOF

```

**In-Depth Explanation:** This is the strictest "Zero Trust" starting baseline—nothing enters or leaves any Pod in `sec-lab` unless explicitly allowed.

---

### Task 35: Allow DNS Egress for All Pods in `sec-lab`

**Goal:** Add a baseline policy allowing every Pod in `sec-lab` to query CoreDNS on UDP/TCP port `53`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: sec-lab
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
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

**In-Depth Explanation:** Kubernetes automatically adds the `kubernetes.io/metadata.name` label to every namespace—using it lets you target `kube-system` reliably without manual labeling.

---

### Task 36: Allow `web` → `api` (Both Egress & Ingress Required!)

**Goal:** Allow `tier=web` to send traffic to `tier=api` on TCP `80`, and allow `tier=api` to receive it.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-to-api-egress
  namespace: sec-lab
spec:
  podSelector:
    matchLabels:
      tier: web
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              tier: api
      ports:
        - protocol: TCP
          port: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-from-web-ingress
  namespace: sec-lab
spec:
  podSelector:
    matchLabels:
      tier: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              tier: web
      ports:
        - protocol: TCP
          port: 80
EOF

```

**In-Depth Explanation:** When both Ingress and Egress default-deny are active, **both sides must permit the flow**—`web` needs Egress permission to `api`, and `api` needs Ingress permission from `web`. *(Return traffic is automatically allowed because NetworkPolicies are stateful.)*

---

### Task 37: Prove `web` Cannot Bypass `api` to Reach `db`

**Goal:** Verify that `web` can reach `api`, while `web` → `db` times out.

**Solution:**

```bash
# Should succeed:
kubectl exec -n sec-lab web -- wget -qO- --timeout=2 http://api | head -n 5

# Should time out (blocked!):
kubectl exec -n sec-lab web -- wget -qO- --timeout=2 http://db

```

**In-Depth Explanation:** This demonstrates **lateral movement prevention**—even if an attacker compromises the public `web` Pod, they cannot jump straight to your database.

---

### Task 38: Allow `monitoring` Namespace (Prometheus) to Scrape Metrics

**Goal:** Allow Pods in a namespace labeled `purpose=monitoring` to reach port `9090` on any Pod in `sec-lab`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scrape
  namespace: sec-lab
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              purpose: monitoring
      ports:
        - protocol: TCP
          port: 9090
EOF

```

**In-Depth Explanation:** Leaving `podSelector: {}` empty applies the allow rule to all Pods in `sec-lab`, making it easy for centralized Prometheus scrapers to collect metrics without opening application ports.

---

### Task 39: Inspect NetworkPolicy Details & Selectors

**Goal:** List all NetworkPolicies in `sec-lab` and describe `api-from-web-ingress` to verify its exact `PodSelector` and `Allowing ingress traffic` rules.

**Solution:**

```bash
kubectl get netpol -n sec-lab
kubectl describe netpol api-from-web-ingress -n sec-lab

```

**In-Depth Explanation:** `netpol` is the short name for `networkpolicies`. Always check `describe` output to confirm your `from`/`to` rules compiled as AND vs. OR.

---

### Task 40: Allow Multiple Ports (`80` and `443`) in a Single Rule

**Goal:** Open both HTTP (`80`) and HTTPS (`443`) on `tier=api` from `tier=web`.

**Solution:**

```yaml
ports:
  - protocol: TCP
    port: 80
  - protocol: TCP
    port: 443

```

**In-Depth Explanation:** In Kubernetes NetworkPolicy specs, listing multiple ports under `ports:` uses **OR** logic—traffic matching *either* port 80 or port 443 is permitted.

---

### Task 41: Clean Up NetworkPolicies

**Goal:** Remove the NetworkPolicy test resources from `sec-lab`.

**Solution:**

```bash
kubectl delete netpol --all -n sec-lab
kubectl delete pod web api db -n sec-lab
kubectl delete svc api db -n sec-lab

```

---

## Module 3: Advanced Pod Security & Admission (Tasks 42–50)

### Task 42: Use `fsGroup` So Non-Root Containers Can Write to a Shared Volume

**Goal:** Mount an `emptyDir` volume inside a Pod running as `runAsUser: 1000` with `fsGroup: 2000`, and verify the group ownership of files created inside the volume.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: fsgroup-pod
  namespace: sec-lab
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  volumes:
    - name: data-vol
      emptyDir: {}
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: data-vol
          mountPath: /data
EOF

```

**Verify:**

```bash
kubectl exec -n sec-lab fsgroup-pod -- sh -c "touch /data/test && ls -l /data/test"

```

**In-Depth Explanation:** `fsGroup: 2000` tells the kubelet to automatically assign group ownership `2000` to mounted volumes so non-root processes can read/write safely without `chmod 777`.

---

### Task 43: Configure `seccompProfile: RuntimeDefault`

**Goal:** Apply the default container runtime seccomp syscall filter to restrict dangerous Linux kernel system calls.

**Solution:**

```yaml
securityContext:
  seccompProfile:
    type: RuntimeDefault

```

**In-Depth Explanation:** `seccomp` restricts which Linux kernel syscalls a container can execute (blocking rarely needed dangerous calls like `kexec_load` or `reboot`). It is mandatory for the **`restricted`** Pod Security Standard.

---

### Task 44: Set `audit` and `warn` Modes on a Namespace Before Enforcing

**Goal:** Test Pod Security Admission safely on an existing namespace (`sec-lab`) by turning on **`warn=restricted`** and **`audit=restricted`** without breaking running Pods.

**Solution:**

```bash
kubectl label ns sec-lab \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted \
  --overwrite

kubectl run warn-test -n sec-lab --image=busybox:1.36 --command -- sleep 3600

```

**In-Depth Explanation:** The Pod **still starts**, but Kubernetes prints a clear `Warning: would violate PodSecurity "restricted:latest"` message listing every field your team needs to fix before switching to `enforce=restricted`.

---

### Task 45: Pin a Specific Pod Security Standard Version (`enforce-version`)

**Goal:** Lock a namespace to the exact `v1.31` Pod Security Standard rules so a future Kubernetes upgrade doesn't suddenly break existing deployments.

**Solution:**

```bash
kubectl label ns sec-lab \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/enforce-version=v1.31 \
  --overwrite

```

**In-Depth Explanation:** By default, PSA enforces `latest`—pinning `enforce-version` makes cluster upgrades predictable and safe in regulated enterprise environments.

---

### Task 46: Verify Privileged Containers Are Blocked Under `baseline`

**Goal:** Try launching a Pod with `privileged: true` inside `sec-lab` (now enforcing `baseline`) and observe the rejection.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: priv-blocked
  namespace: sec-lab
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        privileged: true
EOF

```

**In-Depth Explanation:** The API server blocks the Pod immediately—`privileged: true` gives a container nearly full root access to the host node's kernel and devices.

---

### Task 47: Override Pod-Level `securityContext` at the Container Level

**Goal:** Set `runAsUser: 1000` at the Pod level, and override it with `runAsUser: 2000` for one specific container inside the same Pod.

**Solution:**

```yaml
spec:
  securityContext:
    runAsUser: 1000
  containers:
    - name: app-a
      image: busybox:1.36
      command: ["sleep", "3600"]
    - name: app-b
      image: busybox:1.36
      command: ["sleep", "3600"]
      securityContext:
        runAsUser: 2000

```

**Verify:** `app-a` runs as UID `1000`; `app-b` runs as UID `2000`.
**In-Depth Explanation:** Container-level `securityContext` fields always take precedence over Pod-level `securityContext` fields when both are set.

---

### Task 48: Use `NET_BIND_SERVICE` Capability Without Running as Root

**Goal:** Drop `ALL` capabilities and selectively add back only `NET_BIND_SERVICE` (allows binding to privileged ports `< 1024`).

**Solution:**

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
    add:
      - NET_BIND_SERVICE

```

**In-Depth Explanation:** This is the textbook Principle of Least Privilege at the Linux kernel level—granting only the single capability required instead of full root.

---

### Task 49: Audit All Pods Running as `root` in a Namespace

**Goal:** Run a quick `kubectl` query checking `runAsNonRoot` settings across all Pods in `sec-lab`.

**Solution:**

```bash
kubectl get pods -n sec-lab -o custom-columns=NAME:.metadata.name,POD_USER:.spec.securityContext.runAsUser,NON_ROOT:.spec.securityContext.runAsNonRoot

```

**In-Depth Explanation:** Fast, zero-tool security audit command to spot misconfigured workloads during code reviews or compliance checks.

---

### Task 50: Clean Up All Session 6 Part C Resources

**Goal:** Remove `sec-lab` and the custom ClusterRole created during Task 30.

**Solution:**

```bash
kubectl delete ns sec-lab
kubectl delete clusterrole view-netpol-extension

```
Here is **Session 6 – Part D: 25 Home Mini-Projects with In-Depth Solutions** covering **RBAC, ServiceAccounts, NetworkPolicies, and Pod Security**.

Everything is formatted cleanly inside a single Markdown block so you can copy and paste it straight into your GitHub `README.md`.

```markdown
# Session 6 (Part D): 25 Home Mini-Projects & In-Depth Solutions

> **How to use these projects:** Assign 2–3 mini-projects per weekend or have students pick 5 to build and showcase in their GitHub portfolio. Every project runs locally on **Kind / Minikube (WSL2)** or **Killercoda**.
> *(Note: For NetworkPolicy projects, make sure your cluster uses a NetworkPolicy-enforcing CNI such as Calico or Cilium.)*

---

## Module 1: RBAC & ServiceAccount Mini-Projects (Projects 1–9)

### Project 1: Intern Read-Only Namespace Access
**Challenge:** Give a new intern (`intern-sa`) read-only access to Pods, Logs, and Services inside `dev-team`—while blocking access to Secrets and all `delete` actions.

**Solution & Architecture:**
1. Create namespace `dev-team` and ServiceAccount `intern-sa`.
2. Create a `Role` (`intern-readonly`) with `apiGroups: [""]`, `resources: ["pods", "pods/log", "services"]`, `verbs: ["get", "list", "watch"]`.
3. Bind it with a `RoleBinding` inside `dev-team`.
4. **Verify:** Run `kubectl auth can-i get secrets -n dev-team --as=system:serviceaccount:dev-team:intern-sa` (returns `no`) and `list pods` (returns `yes`).
5. **Key Takeaway:** Always omit `secrets` from general read-only roles to avoid leaking passwords and API tokens.

---

### Project 2: CI/CD Deployment Rollout Bot
**Challenge:** Create a dedicated ServiceAccount (`cicd-bot`) that can update images and restart Deployments in `staging` without being able to delete Deployments or touch `prod`.

**Solution & Architecture:**
1. Create `Role` (`deployer-role`) in `staging` with `apiGroups: ["apps"]`, `resources: ["deployments"]`, `verbs: ["get", "list", "patch", "update"]`.
2. Bind `cicd-bot` via `RoleBinding` inside `staging`.
3. **Key Takeaway:** `kubectl set image` and `kubectl rollout restart` rely on `patch`/`update`—leaving out `delete` limits the blast radius if a CI/CD token leaks.

---

### Project 3: Single-ConfigMap Reader Microservice
**Challenge:** Allow a microservice (`billing-sa`) to read *only* a ConfigMap named `tax-rates` inside `finance`, blocking it from reading any other ConfigMap.

**Solution & Architecture:**
```yaml
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["tax-rates"]
    verbs: ["get"]

```

**Key Takeaway:** `resourceNames` enforces strict object-level access control (remember: `list` and `create` cannot be restricted by `resourceNames`).

---

### Project 4: Pod Exec Debugger Role for L2 Support

**Challenge:** Allow L2 support engineers (`group: l2-support`) to view Pods, read logs, and run `kubectl exec` in `uat`, without allowing them to edit or delete Deployments.

**Solution & Architecture:**

1. Create a `Role` granting `get`, `list` on `pods` and `pods/log`, plus **`create`** on `pods/exec`.
2. Bind it to `--group=l2-support`.
3. **Key Takeaway:** In Kubernetes RBAC, `pods/exec` and `pods/portforward` require the `create` verb.

---

### Project 5: Cluster-Wide Node Health Auditor

**Challenge:** Build a monitoring ServiceAccount (`node-audit-sa`) that can list all cluster Nodes and inspect node metrics, without any write privileges or Pod access.

**Solution & Architecture:**

1. Create a `ClusterRole` (`node-auditor`) with `apiGroups: [""]`, `resources: ["nodes"]`, `verbs: ["get", "list", "watch"]`.
2. Attach via `ClusterRoleBinding`.
3. **Key Takeaway:** Because `nodes` are cluster-scoped resources, a namespaced `Role` cannot grant access to them—you must use a `ClusterRole`.

---

### Project 6: Reusing Built-In `view` Role Safely

**Challenge:** Give a QA team (`group: qa-engineers`) read-only visibility across Deployments, Services, and Pods in `qa-env` only—without writing a custom `Role` from scratch.

**Solution & Architecture:**

```bash
kubectl create rolebinding qa-view \
  --clusterrole=view \
  --group=qa-engineers \
  -n qa-env

```

**Key Takeaway:** Binding a `ClusterRole` with a namespaced `RoleBinding` restricts those permissions strictly to that single namespace.

---

### Project 7: Tokenless Hardened Web App

**Challenge:** Deploy an Nginx frontend that runs with a dedicated ServiceAccount (`web-sa`) where `automountServiceAccountToken: false` is enforced at the ServiceAccount level.

**Solution & Architecture:**

1. Set `automountServiceAccountToken: false` on `ServiceAccount/web-sa`.
2. Reference `serviceAccountName: web-sa` in the Deployment.
3. **Verify:** Exec into the Pod and confirm `/var/run/secrets/kubernetes.io/serviceaccount` does not exist.

---

### Project 8: Automated RBAC Audit Script

**Challenge:** Write a short Bash script that takes a namespace and ServiceAccount name, runs `kubectl auth can-i --list`, and flags dangerous permissions (`*`, `delete`, `secrets`).

**Solution & Architecture:**

```bash
#!/bin/bash
NS=$1
SA=$2
kubectl auth can-i --list -n "$NS" --as="system:serviceaccount:$NS:$SA" | grep -E "secrets|delete|\*"

```

**Key Takeaway:** A quick pre-release check to catch overly permissive Roles before promoting to production.

---

### Project 9: Short-Lived Token Generator for External Scripts

**Challenge:** Generate a 15-minute Bearer token for `intern-sa` and use `curl` against the Kubernetes API server (`$APISERVER/api/v1/namespaces/dev-team/pods`) to list Pods without a permanent Secret.

**Solution & Architecture:**

```bash
TOKEN=$(kubectl create token intern-sa -n dev-team --duration=15m)
APISERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
curl -k -H "Authorization: Bearer $TOKEN" "$APISERVER/api/v1/namespaces/dev-team/pods" | head -n 30

```

**Key Takeaway:** Modern Kubernetes (1.24+) favors short-lived bound JWT tokens via the TokenRequest API instead of long-lived static Secret tokens.

---

## Module 2: NetworkPolicy Mini-Projects (Projects 10–17)

### Project 10: Zero-Trust Namespace Baseline (Default Deny All + DNS)

**Challenge:** Lock down a namespace `zero-trust` so no Ingress or Egress traffic is allowed by default, while keeping CoreDNS lookups working.

**Solution & Architecture:**

1. Apply a `NetworkPolicy` with `podSelector: {}` and `policyTypes: [Ingress, Egress]`.
2. Apply a second `NetworkPolicy` allowing Egress to `kubernetes.io/metadata.name: kube-system` and `k8s-app: kube-dns` on UDP/TCP port `53`.
3. **Key Takeaway:** Always include the DNS Egress rule when denying Egress, otherwise Service name resolution breaks across the namespace.

---

### Project 11: Strict 3-Tier Microservice Firewall (`web` → `api` → `db`)

**Challenge:** Deploy `web`, `api`, and `db` Pods in `zero-trust`. Ensure `web` can reach `api:80`, `api` can reach `db:5432`, and `web` is blocked from reaching `db`.

**Solution & Architecture:**
Apply paired `Egress` and `Ingress` policies:

* `web` Egress → `tier=api` port `80`
* `api` Ingress ← `tier=web` port `80`
* `api` Egress → `tier=db` port `5432`
* `db` Ingress ← `tier=api` port `5432`
**Key Takeaway:** Prevents lateral movement if an attacker compromises the internet-facing `web` tier.

---

### Project 12: Cross-Namespace Prometheus Scrape Allow-List

**Challenge:** Allow a Prometheus Pod running in namespace `monitoring` (labeled `purpose=monitoring`) to scrape `/metrics` on port `9090` of apps in `zero-trust`.

**Solution & Architecture:**
Use `namespaceSelector` matching `purpose: monitoring` with `ports: [{protocol: TCP, port: 9090}]`.
**Key Takeaway:** Grants centralized observability without exposing application ports broadly.

---

### Project 13: AND vs. OR Selector Drill

**Challenge:** Write two NetworkPolicies—one allowing traffic from `app=portal` **OR** any Pod in namespace `env=partner`, and one allowing traffic **ONLY** from `app=portal` **AND** inside namespace `env=partner`.

**Solution & Architecture:**

* **OR (two `-` list items):**
```yaml
from:
  - namespaceSelector: {matchLabels: {env: partner}}
  - podSelector: {matchLabels: {app: portal}}

```


* **AND (one `-` list item):**
```yaml
from:
  - namespaceSelector: {matchLabels: {env: partner}}
    podSelector: {matchLabels: {app: portal}}

```



---

### Project 14: External API Egress Allow-List (`ipBlock`)

**Challenge:** Allow a `payment-svc` Pod to send outbound HTTPS (`443`) traffic *only* to `203.0.113.0/24` while blocking one specific internal IP `203.0.113.50/32`.

**Solution & Architecture:**
Use `egress[].to[].ipBlock` with `cidr: 203.0.113.0/24` and `except: ["203.0.113.50/32"]`.
**Key Takeaway:** Useful for preventing compromised Pods from exfiltrating data to arbitrary public IPs.

---

### Project 15: Admin-Only Database Debug Pod Rule

**Challenge:** Keep `db` locked down so only `api` and a temporary Pod labeled `role=db-admin` can connect to port `5432`.

**Solution & Architecture:**
Add a separate additive `NetworkPolicy` targeting `tier=db` allowing Ingress from `role=db-admin` on TCP `5432`. Delete the policy immediately after maintenance.

---

### Project 16: Multi-Port Microservice Rule (HTTP + gRPC)

**Challenge:** Allow `gateway` Pods to call `orders` Pods on both TCP `8080` (HTTP) and TCP `50051` (gRPC) using a single NetworkPolicy.

**Solution & Architecture:**
List both ports under `ingress[].ports` (`8080` and `50051`). Multiple entries under `ports` act as an **OR**.

---

### Project 17: NetworkPolicy Troubleshooting Drill

**Challenge:** Intentionally break a working `web` → `api` connection by changing the `api` Pod's label from `tier=api` to `tier=backend`, diagnose the timeout with `kubectl describe netpol`, and fix it.

**Solution & Architecture:**

1. Run `kubectl get pods --show-labels` and `kubectl describe netpol`.
2. Notice the `PodSelector` mismatch (`tier=api` selects zero Pods).
3. Restore the label or update the policy selector to restore connectivity.

---

## Module 3: Pod Security & Hardening Mini-Projects (Projects 18–25)

### Project 18: Harden a Stock Nginx Deployment to Non-Root

**Challenge:** Take a standard `nginx:1.27-alpine` image and run it as a non-root user on port `8080` (using `nginxinc/nginx-unprivileged:1.27-alpine`) with `readOnlyRootFilesystem: true`.

**Solution & Architecture:**

1. Use `nginxinc/nginx-unprivileged:1.27-alpine` (listens on `8080` as UID `101`).
2. Set `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: ["ALL"]`.
3. Mount `emptyDir` at `/tmp` and `/var/cache/nginx`.

---

### Project 19: Namespace Rollout Strategy (`warn` → `audit` → `enforce`)

**Challenge:** Simulate migrating a legacy namespace (`legacy-app`) to `restricted` Pod Security Admission safely without causing an outage.

**Solution & Architecture:**

1. Week 1: Label with `pod-security.kubernetes.io/warn=restricted` and `audit=restricted`.
2. Fix all Pod specs triggering warnings (non-root, `seccompProfile`, drop `ALL`).
3. Week 2: Apply `pod-security.kubernetes.io/enforce=restricted`.

---

### Project 20: Shared Volume Ownership Fix with `fsGroup`

**Challenge:** Run a non-root container (`runAsUser: 1001`) writing to an `emptyDir` volume where permissions initially fail without `fsGroup`, then fix it using `fsGroup: 2001`.

**Solution & Architecture:**
Add `fsGroup: 2001` under `spec.securityContext` so the kubelet sets group ownership on the mounted volume automatically.

---

### Project 21: Restricted-Compliant Init Container + App Pod

**Challenge:** Build a Pod containing an `initContainer` and main container inside a `restricted`-enforced namespace, where the `initContainer` writes a greeting file to `/work-dir` and the main container reads it.

**Solution & Architecture:**
Apply `runAsNonRoot: true`, `runAsUser: 1000`, `seccompProfile.type: RuntimeDefault` at the Pod level, and `allowPrivilegeEscalation: false` + `capabilities.drop: ["ALL"]` on **both** the `initContainer` and the main container.

---

### Project 22: Minimal Capability Elevation (`NET_BIND_SERVICE`)

**Challenge:** Configure a container that drops `ALL` Linux capabilities and adds back only `NET_BIND_SERVICE`, verifying it stays blocked from privileged operations.

**Solution & Architecture:**

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
    add: ["NET_BIND_SERVICE"]

```

---

### Project 23: Seccomp Profile Enforcement Verification

**Challenge:** Confirm a Pod in a `restricted` namespace is rejected if `seccompProfile` is omitted, and accepted as soon as `seccompProfile.type: RuntimeDefault` is added.

**Solution & Architecture:**
Compare `kubectl apply` output before and after adding `seccompProfile: {type: RuntimeDefault}` under `spec.securityContext`.

---

### Project 24: Security Audit One-Liner Report

**Challenge:** Generate a quick table listing every Pod in a namespace along with its `serviceAccountName`, `automountServiceAccountToken`, `runAsNonRoot`, and `readOnlyRootFilesystem` status.

**Solution & Architecture:**

```bash
kubectl get pods -A -o custom-columns=\
NS:.metadata.namespace,\
POD:.metadata.name,\
SA:.spec.serviceAccountName,\
NONROOT:.spec.securityContext.runAsNonRoot

```

---

### Project 25: Complete Secure Microservice Capstone

**Challenge:** Combine all 4 pillars of Session 6 into one deployable YAML bundle inside a `restricted` namespace (`capstone-sec`):

1. Dedicated `ServiceAccount` (`api-sa`) with `automountServiceAccountToken: false`.
2. Strict `Role` + `RoleBinding` (read-only access to one named ConfigMap).
3. Default-Deny `NetworkPolicy` (Ingress + Egress) + DNS allow + explicit `frontend` → `api` rule.
4. Fully hardened `Deployment` passing `restricted` Pod Security Admission (`runAsNonRoot`, `readOnlyRootFilesystem`, `seccompProfile: RuntimeDefault`, `drop: ["ALL"]`, `allowPrivilegeEscalation: false`).

**Solution & Architecture:**
Deploy the bundle into `capstone-sec`, verify `kubectl get pods,netpol,sa,role,rolebinding -n capstone-sec`, test connectivity and RBAC with `kubectl auth can-i`, and push your manifests + architecture diagram to GitHub!

Here is **Session 6 – Part E: 30 Interview Questions & In-Depth Answers** covering **Kubernetes RBAC, ServiceAccounts, NetworkPolicies, and Pod Security**.

Everything is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`.

```markdown
# Session 6 (Part E): 30 Interview Questions & In-Depth Answers

> **Interview Tip:** These questions progress from **Fresher / L1** fundamentals to **Mid-Senior / DevOps Engineer** scenario-based troubleshooting. When answering in interviews, structure your response as: **Definition → How it works → Real-world use case / Gotcha**.

---

## Module 1: Authentication, ServiceAccounts & RBAC (Q1–Q10)

### Q1. What are the three gates every request passes through when hitting the Kubernetes API Server?
* **Answer:**
  1. **Authentication (AuthN):** Verifies *who* you are (X.509 client certificates, OIDC/SSO tokens, Bearer tokens).
  2. **Authorization (AuthZ):** Checks *what* you are allowed to do (typically RBAC).
  3. **Admission Control:** Validates or mutates the request before storing it in `etcd` (e.g., Pod Security Admission, ResourceQuotas, LimitRanges).

### Q2. What is the difference between a normal User and a ServiceAccount in Kubernetes?
* **Answer:**
  * **Normal User (Human):** Not a Kubernetes API object; managed externally via Active Directory, Okta, AWS IAM, Google Workspace, or client certificates.
  * **ServiceAccount (`sa`):** A namespaced Kubernetes object used by **Pods/processes** (like Jenkins, Argo CD, Prometheus) to authenticate to the Kubernetes API server.

### Q3. Why shouldn't you grant permissions to the `default` ServiceAccount?
* **Answer:** Any Pod deployed without an explicit `serviceAccountName` automatically uses the namespace's `default` ServiceAccount. Granting broad permissions to `default` unintentionally exposes those API privileges to every Pod in that namespace, significantly increasing the blast radius if any container is compromised.

### Q4. Explain the difference between `Role`, `ClusterRole`, `RoleBinding`, and `ClusterRoleBinding`.
* **Answer:**
  * **`Role`:** Namespaced rules defining allowed `verbs` on `resources` inside a single namespace.
  * **`ClusterRole`:** Cluster-wide rules (needed for cluster-scoped objects like `nodes`, `pv`, `namespaces`, or reusable roles across namespaces).
  * **`RoleBinding`:** Attaches a `Role` (or `ClusterRole`) to a subject within **one specific namespace**.
  * **`ClusterRoleBinding`:** Attaches a `ClusterRole` to a subject across the **entire cluster**.

### Q5. Can a `RoleBinding` reference a `ClusterRole`? If yes, what happens?
* **Answer:** **Yes.** Binding a `ClusterRole` (like the built-in `view` or `edit`) with a namespaced `RoleBinding` restricts those permissions strictly to the namespace where the `RoleBinding` lives. This avoids duplicating common `Role` YAML across dozens of namespaces.

### Q6. What `apiGroups` and `verbs` are required to run `kubectl exec` into a Pod?
* **Answer:** `pods/exec` is a sub-resource in the Core API group (`""`), and it requires the **`create`** verb (not `get` or `exec`). You usually pair it with `get`/`list` on `pods`.

### Q7. How do you restrict a ServiceAccount to read only ONE specific ConfigMap in a namespace?
* **Answer:** Use **`resourceNames`** inside the `Role` rule:
  ```yaml
  rules:
    - apiGroups: [""]
      resources: ["configmaps"]
      resourceNames: ["app-config"]
      verbs: ["get"]

```

*Gotcha:* `list` and `create` verbs cannot be restricted by `resourceNames`.

### Q8. How did ServiceAccount tokens change in Kubernetes 1.24+?

* **Answer:** Kubernetes stopped automatically creating permanent, non-expiring Secret tokens for ServiceAccounts. Instead, Kubernetes uses the **TokenRequest API** (`kubectl create token <sa> --duration=1h`) and projected volumes to issue short-lived, bound JWT tokens—reducing the risk of leaked static credentials.

### Q9. How do you test whether a ServiceAccount or User has permission to perform an action without logging in as them?

* **Answer:** Use `kubectl auth can-i` with impersonation:
```bash
kubectl auth can-i list secrets -n prod --as=system:serviceaccount:prod:app-sa
kubectl auth can-i --list -n dev --as=alice --as-group=dev-team

```



### Q10. Why should you set `automountServiceAccountToken: false` on web/database Pods?

* **Answer:** Most application Pods never call the Kubernetes API. Disabling token automounting prevents the kubelet from mounting `/var/run/secrets/kubernetes.io/serviceaccount/token` inside the container, eliminating a common target for attackers after a Remote Code Execution (RCE) exploit.

---

## Module 2: NetworkPolicies Interview Questions (Q11–Q20)

### Q11. What is the default network behavior between Pods in Kubernetes?

* **Answer:** By default, Kubernetes has a flat, open network—every Pod can communicate with every other Pod across all namespaces with no restrictions. A `NetworkPolicy` acts as a Pod-level allow-list firewall.

### Q12. Do NetworkPolicies work out of the box on every Kubernetes cluster?

* **Answer:** **No.** `NetworkPolicy` resources are simply API objects; they are **only enforced if your CNI plugin supports them** (e.g., Calico, Cilium, Weave). On clusters using basic plugins like Flannel alone, creating a `NetworkPolicy` succeeds in the API, but no traffic is actually blocked.

### Q13. Are Kubernetes NetworkPolicies additive or deny-by-default? Can you write an explicit `deny` rule?

* **Answer:** There is **no explicit `deny` rule** in standard Kubernetes NetworkPolicies.
* When **no** policy selects a Pod, all traffic is allowed.
* The moment **even one** policy selects a Pod (for `Ingress` or `Egress`), traffic not explicitly allowed by the union (**additive** combination) of all matching policies is denied.



### Q14. What is the critical difference between `AND` and `OR` logic in a NetworkPolicy `from` block?

* **Answer:**
* **OR (two separate `-` list items):** Traffic is allowed if it matches *either* the `namespaceSelector` **OR** the `podSelector`.
* **AND (same `-` list item, no dash before second selector):** Traffic is allowed *only* if the source Pod matches **both** the namespace label **AND** the Pod label.



### Q15. You applied a Default-Deny Egress NetworkPolicy and suddenly Pods can't reach any Kubernetes Service by name. Why?

* **Answer:** Blocking all `Egress` also blocks outbound **DNS queries on port `53` (UDP/TCP)** to CoreDNS in `kube-system`. You must add an explicit Egress rule allowing port `53` to Pods labeled `k8s-app: kube-dns` inside the `kube-system` namespace.

### Q16. If Pod A (`web`) calls Pod B (`api`), and both Ingress and Egress default-deny are enabled, what policies do you need?

* **Answer:** You need **both**:
1. An **Egress** policy on `web` allowing traffic out to `api`.
2. An **Ingress** policy on `api` allowing traffic in from `web`.
*(You do **not** need a separate rule for the response packet because NetworkPolicies are stateful—return traffic for an allowed connection is automatically permitted.)*



### Q17. When should you use `ipBlock` instead of `podSelector` or `namespaceSelector`?

* **Answer:** Use `ipBlock` (CIDR notation, e.g., `203.0.113.0/24` with optional `except:`) when controlling traffic to or from **external IP ranges outside the cluster**, such as an on-prem database, corporate subnet, or external payment gateway API.

### Q18. How do you allow traffic from all Pods in a specific namespace without adding a custom label to it?

* **Answer:** Use the built-in immutable label that Kubernetes automatically attaches to every namespace:
```yaml
namespaceSelector:
  matchLabels:
    kubernetes.io/metadata.name: monitoring

```



### Q19. Why can't you filter traffic by HTTP URL path (e.g., `/admin` vs `/api`) with a standard Kubernetes NetworkPolicy?

* **Answer:** Standard Kubernetes `NetworkPolicy` operates at **Layer 3/Layer 4** (IP addresses, Pods, Namespaces, Protocols, and Ports). For **Layer 7** rules (HTTP paths, headers, methods), you need a Service Mesh (like Istio/Linkerd) or an L7-aware CNI (like Cilium).

### Q20. A Pod is still reachable even though you applied a NetworkPolicy blocking it. What are the first 3 things you check?

* **Answer:**
1. Does `podSelector` match the target Pod's labels (`kubectl get pods --show-labels`)?
2. Is `policyTypes` explicitly set (`Ingress`, `Egress`, or both)?
3. Does the cluster's CNI actually enforce NetworkPolicies?



---

## Module 3: Pod Security & Hardening Interview Questions (Q21–Q30)

### Q21. What replaced the deprecated `PodSecurityPolicy` (PSP) in modern Kubernetes?

* **Answer:** **Pod Security Admission (PSA)**, a built-in admission controller that enforces the three **Pod Security Standards** (`privileged`, `baseline`, `restricted`) using simple **Namespace labels**—requiring no extra CRDs or RBAC complexity.

### Q22. Explain the three Pod Security Standards (`privileged`, `baseline`, `restricted`).

* **Answer:**
* **`privileged`:** Unrestricted policy (intended only for trusted system namespaces like `kube-system` or CNI agents).
* **`baseline`:** Blocks known privilege escalations (prevents `privileged: true`, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath`).
* **`restricted`:** Heavily hardened policy aligned with container security best practices (must run non-root, drop `ALL` capabilities, `allowPrivilegeEscalation: false`, and set `seccompProfile`).



### Q23. What are the three PSA enforcement modes on a Namespace?

* **Answer:**
* **`enforce`:** Immediately rejects Pods that violate the standard.
* **`audit`:** Allows the Pod, but records an audit log annotation.
* **`warn`:** Allows the Pod, but displays a warning message to the user running `kubectl`.



### Q24. How do you safely roll out `enforce=restricted` on a busy production namespace without causing an outage?

* **Answer:** First label the namespace with `warn=restricted` and `audit=restricted`. Collect and fix every violating Deployment/Pod spec reported in warnings and audit logs. Only after zero warnings remain, apply `enforce=restricted` (optionally pinning `enforce-version` to make future cluster upgrades predictable).

### Q25. Why does a container fail with `CreateContainerConfigError` when `runAsNonRoot: true` is set?

* **Answer:** The image's default `USER` is UID `0` (`root`), and no non-zero `runAsUser` was specified in the Pod/Container `securityContext`. The kubelet blocks startup with `container has runAsNonRoot and image will run as root`. Fix it by using a non-root image (e.g., `nginxinc/nginx-unprivileged`) or setting an explicit non-zero `runAsUser`.

### Q26. What is the difference between `readOnlyRootFilesystem: true` and `allowPrivilegeEscalation: false`?

* **Answer:**
* **`readOnlyRootFilesystem: true`:** Mounts the container's root filesystem read-only so attackers cannot modify binaries or drop scripts/malware (pair with `emptyDir` for writable folders like `/tmp`).
* **`allowPrivilegeEscalation: false`:** Sets the Linux `no_new_privs` flag so a child process cannot gain more privileges than its parent process (e.g., via `setuid` binaries like `sudo`).



### Q27. Why do we set `capabilities.drop: ["ALL"]` and sometimes `add: ["NET_BIND_SERVICE"]`?

* **Answer:** Dropping `ALL` removes unnecessary Linux kernel powers (like `NET_RAW` or `SYS_ADMIN`) that could aid container escapes. Adding back only `NET_BIND_SERVICE` allows a non-root process to bind to privileged ports (`< 1024`, like port `80` or `443`) without granting full root.

### Q28. What does `fsGroup` do in a Pod's `securityContext`?

* **Answer:** When running as a non-root user, mounted volumes may be owned by `root` and throw `Permission denied`. Setting `fsGroup: 2000` instructs the kubelet to automatically assign group ownership `2000` to mounted volumes so non-root containers can read and write safely without insecure `chmod 777` workarounds.

### Q29. What is a `seccompProfile`, and why is `RuntimeDefault` mandatory for `restricted`?

* **Answer:** `seccomp` (Secure Computing Mode) restricts which **Linux kernel system calls (syscalls)** a container process can invoke. `RuntimeDefault` applies the container runtime's curated allow-list (blocking rarely needed dangerous syscalls), dramatically shrinking the kernel attack surface.

### Q30. If both Pod-level and Container-level `securityContext` define `runAsUser`, which one wins?

* **Answer:** The **Container-level `securityContext`** always takes precedence over the Pod-level setting when both define the same field. Pod-level settings act as defaults for containers that don't override them.

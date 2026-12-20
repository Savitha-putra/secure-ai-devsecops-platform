Here is **Session 5 – Part A: Detailed Core Concepts** covering **Storage, Autoscaling, and Helm**.

Everything is formatted cleanly so you can copy and paste it straight into your GitHub `README.md`. As requested, we will break Session 5 into parts:

* **Part A (This message):** Detailed Core Concepts (Storage, Autoscaling, Helm)
* **Part B:** 25 Killercoda / Minikube Hands-On Tasks (Set 1) with Solutions
* **Part C:** 25 Killercoda / Minikube Hands-On Tasks (Set 2) with Solutions
* **Part D:** 25 Home Mini-Projects with In-Depth Solutions
* **Part E:** 25+ Interview Questions & Answers

---


# Session 5 (Part A): Storage, Autoscaling, and Helm — Core Concepts

Welcome to **Session 5**! In this session, we move from running basic workloads to operating **production-ready Kubernetes applications**. You will learn how Kubernetes keeps data alive across restarts (**Storage**), how it automatically handles traffic spikes (**Autoscaling**), and how DevOps engineers package, version, and deploy complex applications (**Helm**).

## Module 1: Kubernetes Storage

### 1. Why Do We Need Kubernetes Storage?
By default, a container's filesystem is **ephemeral** (temporary). If a container crashes, restarts, or gets evicted to another node, every file written inside that container is **lost forever**.

Kubernetes solves this by decoupling **compute** (Pods) from **storage** (Volumes).

### 2. Ephemeral Volumes vs. Persistent Volumes
* **Ephemeral Volumes (`emptyDir`, `configMap`, `secret`):** Live only as long as the **Pod** lives. If the Pod is deleted, the data is gone.
  * *Use case:* `emptyDir` is great for sharing temporary cache files between two containers inside the **same Pod**.
* **Persistent Volumes (`PV`, `PVC`, `StorageClass`):** Outlive both containers and Pods. Even if a Pod is deleted and recreated on a different node, its data remains intact.
  * *Use case:* Databases (PostgreSQL, MySQL), message queues, file uploads, and stateful logs.

### 3. The Core Storage Trio: PV, PVC, and StorageClass

Think of Kubernetes storage like a **library or hotel booking system**:

| Object | Scope | Analogy | Who Manages It? |
| :--- | :--- | :--- | :--- |
| **PersistentVolume (`PV`)** | Cluster-wide | An actual physical disk (e.g., AWS EBS, Azure Disk, NFS share, local folder). | Cluster Admin (or dynamic provisioner) |
| **PersistentVolumeClaim (`PVC`)** | Namespaced | A developer's request ticket saying *"I need 10Gi of fast storage."* | Developer / Application Team |
| **StorageClass (`SC`)** | Cluster-wide | A menu of disk tiers (e.g., `gp3-ssd`, `standard-hdd`, `nfs-shared`). | Cluster Admin |

#### Static vs. Dynamic Provisioning
* **Static Provisioning:** An admin manually pre-creates a pool of PVs. When a user creates a PVC, Kubernetes looks for a matching free PV and binds them (`Bound`).
* **Dynamic Provisioning (Standard in Production):** No one pre-creates PVs. The user creates a PVC pointing to a `storageClassName`. A **CSI (Container Storage Interface)** driver automatically creates the cloud disk on demand, creates the PV object, and binds it to the PVC.

### 4. Access Modes (Very Important for Interviews!)
Access modes control *how* nodes can mount a volume:
* **`ReadWriteOnce` (`RWO`):** Can be mounted as read-write by a **single node**. *(All Pods on that same node can access it; Pods on a different node cannot.)*
* **`ReadOnlyMany` (`ROX`):** Can be mounted as read-only by **many nodes** simultaneously.
* **`ReadWriteMany` (`RWX`):** Can be mounted as read-write by **many nodes** simultaneously (requires network storage like NFS, AWS EFS, or Azure Files).
* **`ReadWriteOncePod` (`RWOP`):** Can be mounted as read-write by a **single Pod** only (strictest mode, available for CSI volumes).

### 5. Reclaim Policies (What Happens When a PVC Is Deleted?)
* **`Retain`:** The PVC is deleted, **but the PV and its data stay intact** (marked as `Released`). An admin must manually recover or clean it. *(Safest for production databases!)*
* **`Delete`:** Deleting the PVC automatically deletes the PV **and** the underlying cloud disk (data is wiped). *(Common default for dynamic provisioning in dev/cloud.)*

### 6. Volume Binding Modes (`volumeBindingMode`)
* **`Immediate`:** The PV is provisioned as soon as the PVC is created—even before a Pod uses it. *(Risk: In multi-AZ clouds, the disk might be created in Zone A while the Pod gets scheduled in Zone B!)*
* **`WaitForFirstConsumer`:** Kubernetes waits until a Pod using the PVC is actually scheduled onto a node, then provisions the disk in the **exact same Availability Zone** as that Pod. *(Recommended best practice!)*

---

## Module 2: Kubernetes Autoscaling

### 1. Why Autoscale?
Traffic is never flat. During a flash sale, you need more capacity so users don't see `503 Service Unavailable`. At 3:00 AM, you want fewer Pods/Nodes so you don't burn money on idle servers.

Kubernetes provides **three distinct layers of autoscaling**:

| Autoscaler | What It Scales | How It Works |
| :--- | :--- | :--- |
| **HPA** (Horizontal Pod Autoscaler) | **Number of Pods** (replicas) | Adds/removes Pod replicas based on CPU, memory, or custom metrics. |
| **VPA** (Vertical Pod Autoscaler) | **Pod Size** (CPU/RAM requests & limits) | Adjusts how much CPU/Memory each Pod gets (usually requires Pod restart). |
| **CA / Karpenter** (Cluster Autoscaler) | **Number of Nodes** (VMs) | Adds nodes when Pods are stuck in `Pending`, removes underutilized nodes. |

### 2. Horizontal Pod Autoscaler (HPA) Deep Dive
HPA runs as a control loop (default every **15 seconds**) comparing **current metric usage** against your **target utilization**.

#### The Golden Formula
```text
desiredReplicas = ceil[ currentReplicas * ( currentMetricValue / desiredMetricValue ) ]

```

* **Example:** You have `2` Pods running. Target CPU is `50%`. Current average CPU spikes to `100%`.
* `desiredReplicas = ceil[ 2 * (100 / 50) ] = 4` Pods.



#### Critical Prerequisites for HPA

1. **Metrics Server:** Must be installed in the cluster (`kubectl top nodes` and `kubectl top pods` must work).
2. **Resource `requests`:** Your Pod spec **must** define `resources.requests.cpu` (or memory). Without a request value, Kubernetes cannot calculate a percentage!

#### Stabilization Windows (Preventing Flapping)

Traffic bounces up and down constantly. Using the `behavior` block in `autoscaling/v2`:

* **Scale Up:** Usually fast (e.g., `0s` stabilization window) so users don't experience downtime.
* **Scale Down:** Slow (default **`300s` / 5 minutes** stabilization window) so Pods aren't killed prematurely during a brief lull.

### 3. Vertical Pod Autoscaler (VPA)

* Adjusts `requests` and `limits` automatically based on historical usage.
* **Update Modes:**
* `Off`: Only calculates and displays recommendations (safest way to right-size).
* `Initial`: Sets resources only when a new Pod is created.
* `Auto` / `Recreate`: Evicts and recreates running Pods to apply new CPU/RAM values.


* **Rule of Thumb:** **Never run HPA and VPA on the same metric (CPU/Memory) at the same time**, because they will fight each other!

### 4. Cluster Autoscaler (CA)

* Watches for Pods stuck in **`Pending`** state due to insufficient CPU/RAM on existing nodes.
* Communicates with the cloud provider's Auto Scaling Group / Node Group to launch a new VM.
* When a node stays underutilized (typically for 10 minutes), CA cordons, drains, and terminates the node (respecting `PodDisruptionBudgets`).

---

## Module 3: Helm (The Package Manager for Kubernetes)

### 1. Why Do We Need Helm?

Deploying a single real-world app requires 5–10 YAML files (`Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`, `PVC`, `HPA`). Deploying that same app to **Dev, Staging, and Production** means duplicating and manually editing dozens of files.

**Helm** solves this—just like `apt` (Ubuntu), `yum` (RHEL), or `npm` (Node.js) manage software packages.

### 2. Core Helm Concepts & Terminology

* **Chart:** A packaged bundle of Kubernetes YAML templates + metadata (e.g., `nginx`, `prometheus`, `my-app-chart`).
* **Repository (Repo):** A web server storing and sharing packaged Charts (e.g., Bitnami, Artifact Hub).
* **Release:** A **running instance** of a Chart installed inside a Kubernetes cluster. You can install the *same* Chart twice in different namespaces (or with different names), creating two independent Releases (`dev-redis` and `prod-redis`).
* **Values (`values.yaml`):** A single configuration file holding variables (image tags, replica counts, ports) injected into templates at install time.
* **Revision:** Every `helm install` or `helm upgrade` bumps the release revision (`1`, `2`, `3`...), making rollbacks a single command.

### 3. Anatomy of a Helm Chart

When you run `helm create my-app`, Helm generates this standard directory structure:

```text
my-app/
├── Chart.yaml          # Metadata: chart name, version, appVersion, description
├── values.yaml         # Default configuration values for templates
├── charts/             # Dependency sub-charts (e.g., PostgreSQL)
├── templates/          # Go-templated Kubernetes YAML manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── _helpers.tpl    # Reusable template snippets (labels, naming rules)
│   └── NOTES.txt       # Helpful post-install instructions printed to user
└── .helmignore         # Files to exclude when packaging the chart

```

### 4. Value Precedence (How Helm Resolves Conflicts)

From **lowest priority** to **highest priority**:

1. Default `values.yaml` inside the Chart.
2. Parent Chart's `values.yaml` (if using sub-charts).
3. Custom values file passed via `-f prod-values.yaml` (if multiple `-f` files are passed, the **rightmost** file wins).
4. Inline override passed via `--set key=value` (**highest priority**).

### 5. Essential Go Template Syntax in Helm

* **Accessing Values:** `{{ .Values.replicaCount }}`
* **Release Info:** `{{ .Release.Name }}`, `{{ .Release.Namespace }}`
* **Chart Info:** `{{ .Chart.Name }}`, `{{ .Chart.Version }}`
* **Indentation Helper:** `{{ toYaml .Values.resources | nindent 12 }}`
* **Conditionals:**
```yaml
{{- if .Values.hpa.enabled }}
kind: HorizontalPodAutoscaler
{{- end }}

```


* **Always preview before applying!**
* `helm template <release> <chart>` — renders the final YAML locally (no cluster needed).
* `helm upgrade --install <release> <chart> --dry-run --debug` — validates rendered YAML against the cluster API without creating anything.



### 6. How Helm Stores Release History

In Helm 3 (no Tiller!), release state and history are stored directly inside Kubernetes as **Secrets** (compressed and base64-encoded) in the release's namespace:

```bash
kubectl get secrets -n <namespace> -l owner=helm

```
Here is **Session 5 – Part A: Detailed Core Concepts** covering **Storage, Autoscaling, and Helm**.

Everything is formatted cleanly so you can copy and paste it straight into your GitHub `README.md`. As requested, we will break Session 5 into parts:

* **Part A (This message):** Detailed Core Concepts (Storage, Autoscaling, Helm)
* **Part B:** 25 Killercoda / Minikube Hands-On Tasks (Set 1) with Solutions
* **Part C:** 25 Killercoda / Minikube Hands-On Tasks (Set 2) with Solutions
* **Part D:** 25 Home Mini-Projects with In-Depth Solutions
* **Part E:** 25+ Interview Questions & Answers

---

```markdown
# Session 5 (Part A): Storage, Autoscaling, and Helm — Core Concepts

Welcome to **Session 5**! In this session, we move from running basic workloads to operating **production-ready Kubernetes applications**. You will learn how Kubernetes keeps data alive across restarts (**Storage**), how it automatically handles traffic spikes (**Autoscaling**), and how DevOps engineers package, version, and deploy complex applications (**Helm**).

---

## Module 1: Kubernetes Storage

### 1. Why Do We Need Kubernetes Storage?
By default, a container's filesystem is **ephemeral** (temporary). If a container crashes, restarts, or gets evicted to another node, every file written inside that container is **lost forever**.

Kubernetes solves this by decoupling **compute** (Pods) from **storage** (Volumes).

### 2. Ephemeral Volumes vs. Persistent Volumes
* **Ephemeral Volumes (`emptyDir`, `configMap`, `secret`):** Live only as long as the **Pod** lives. If the Pod is deleted, the data is gone.
  * *Use case:* `emptyDir` is great for sharing temporary cache files between two containers inside the **same Pod**.
* **Persistent Volumes (`PV`, `PVC`, `StorageClass`):** Outlive both containers and Pods. Even if a Pod is deleted and recreated on a different node, its data remains intact.
  * *Use case:* Databases (PostgreSQL, MySQL), message queues, file uploads, and stateful logs.

### 3. The Core Storage Trio: PV, PVC, and StorageClass

Think of Kubernetes storage like a **library or hotel booking system**:

| Object | Scope | Analogy | Who Manages It? |
| :--- | :--- | :--- | :--- |
| **PersistentVolume (`PV`)** | Cluster-wide | An actual physical disk (e.g., AWS EBS, Azure Disk, NFS share, local folder). | Cluster Admin (or dynamic provisioner) |
| **PersistentVolumeClaim (`PVC`)** | Namespaced | A developer's request ticket saying *"I need 10Gi of fast storage."* | Developer / Application Team |
| **StorageClass (`SC`)** | Cluster-wide | A menu of disk tiers (e.g., `gp3-ssd`, `standard-hdd`, `nfs-shared`). | Cluster Admin |

#### Static vs. Dynamic Provisioning
* **Static Provisioning:** An admin manually pre-creates a pool of PVs. When a user creates a PVC, Kubernetes looks for a matching free PV and binds them (`Bound`).
* **Dynamic Provisioning (Standard in Production):** No one pre-creates PVs. The user creates a PVC pointing to a `storageClassName`. A **CSI (Container Storage Interface)** driver automatically creates the cloud disk on demand, creates the PV object, and binds it to the PVC.

### 4. Access Modes (Very Important for Interviews!)
Access modes control *how* nodes can mount a volume:
* **`ReadWriteOnce` (`RWO`):** Can be mounted as read-write by a **single node**. *(All Pods on that same node can access it; Pods on a different node cannot.)*
* **`ReadOnlyMany` (`ROX`):** Can be mounted as read-only by **many nodes** simultaneously.
* **`ReadWriteMany` (`RWX`):** Can be mounted as read-write by **many nodes** simultaneously (requires network storage like NFS, AWS EFS, or Azure Files).
* **`ReadWriteOncePod` (`RWOP`):** Can be mounted as read-write by a **single Pod** only (strictest mode, available for CSI volumes).

### 5. Reclaim Policies (What Happens When a PVC Is Deleted?)
* **`Retain`:** The PVC is deleted, **but the PV and its data stay intact** (marked as `Released`). An admin must manually recover or clean it. *(Safest for production databases!)*
* **`Delete`:** Deleting the PVC automatically deletes the PV **and** the underlying cloud disk (data is wiped). *(Common default for dynamic provisioning in dev/cloud.)*

### 6. Volume Binding Modes (`volumeBindingMode`)
* **`Immediate`:** The PV is provisioned as soon as the PVC is created—even before a Pod uses it. *(Risk: In multi-AZ clouds, the disk might be created in Zone A while the Pod gets scheduled in Zone B!)*
* **`WaitForFirstConsumer`:** Kubernetes waits until a Pod using the PVC is actually scheduled onto a node, then provisions the disk in the **exact same Availability Zone** as that Pod. *(Recommended best practice!)*

---

## Module 2: Kubernetes Autoscaling

### 1. Why Autoscale?
Traffic is never flat. During a flash sale, you need more capacity so users don't see `503 Service Unavailable`. At 3:00 AM, you want fewer Pods/Nodes so you don't burn money on idle servers.

Kubernetes provides **three distinct layers of autoscaling**:

| Autoscaler | What It Scales | How It Works |
| :--- | :--- | :--- |
| **HPA** (Horizontal Pod Autoscaler) | **Number of Pods** (replicas) | Adds/removes Pod replicas based on CPU, memory, or custom metrics. |
| **VPA** (Vertical Pod Autoscaler) | **Pod Size** (CPU/RAM requests & limits) | Adjusts how much CPU/Memory each Pod gets (usually requires Pod restart). |
| **CA / Karpenter** (Cluster Autoscaler) | **Number of Nodes** (VMs) | Adds nodes when Pods are stuck in `Pending`, removes underutilized nodes. |

### 2. Horizontal Pod Autoscaler (HPA) Deep Dive
HPA runs as a control loop (default every **15 seconds**) comparing **current metric usage** against your **target utilization**.

#### The Golden Formula
```text
desiredReplicas = ceil[ currentReplicas * ( currentMetricValue / desiredMetricValue ) ]

```

* **Example:** You have `2` Pods running. Target CPU is `50%`. Current average CPU spikes to `100%`.
* `desiredReplicas = ceil[ 2 * (100 / 50) ] = 4` Pods.



#### Critical Prerequisites for HPA

1. **Metrics Server:** Must be installed in the cluster (`kubectl top nodes` and `kubectl top pods` must work).
2. **Resource `requests`:** Your Pod spec **must** define `resources.requests.cpu` (or memory). Without a request value, Kubernetes cannot calculate a percentage!

#### Stabilization Windows (Preventing Flapping)

Traffic bounces up and down constantly. Using the `behavior` block in `autoscaling/v2`:

* **Scale Up:** Usually fast (e.g., `0s` stabilization window) so users don't experience downtime.
* **Scale Down:** Slow (default **`300s` / 5 minutes** stabilization window) so Pods aren't killed prematurely during a brief lull.

### 3. Vertical Pod Autoscaler (VPA)

* Adjusts `requests` and `limits` automatically based on historical usage.
* **Update Modes:**
* `Off`: Only calculates and displays recommendations (safest way to right-size).
* `Initial`: Sets resources only when a new Pod is created.
* `Auto` / `Recreate`: Evicts and recreates running Pods to apply new CPU/RAM values.


* **Rule of Thumb:** **Never run HPA and VPA on the same metric (CPU/Memory) at the same time**, because they will fight each other!

### 4. Cluster Autoscaler (CA)

* Watches for Pods stuck in **`Pending`** state due to insufficient CPU/RAM on existing nodes.
* Communicates with the cloud provider's Auto Scaling Group / Node Group to launch a new VM.
* When a node stays underutilized (typically for 10 minutes), CA cordons, drains, and terminates the node (respecting `PodDisruptionBudgets`).

---

## Module 3: Helm (The Package Manager for Kubernetes)

### 1. Why Do We Need Helm?

Deploying a single real-world app requires 5–10 YAML files (`Deployment`, `Service`, `ConfigMap`, `Secret`, `Ingress`, `PVC`, `HPA`). Deploying that same app to **Dev, Staging, and Production** means duplicating and manually editing dozens of files.

**Helm** solves this—just like `apt` (Ubuntu), `yum` (RHEL), or `npm` (Node.js) manage software packages.

### 2. Core Helm Concepts & Terminology

* **Chart:** A packaged bundle of Kubernetes YAML templates + metadata (e.g., `nginx`, `prometheus`, `my-app-chart`).
* **Repository (Repo):** A web server storing and sharing packaged Charts (e.g., Bitnami, Artifact Hub).
* **Release:** A **running instance** of a Chart installed inside a Kubernetes cluster. You can install the *same* Chart twice in different namespaces (or with different names), creating two independent Releases (`dev-redis` and `prod-redis`).
* **Values (`values.yaml`):** A single configuration file holding variables (image tags, replica counts, ports) injected into templates at install time.
* **Revision:** Every `helm install` or `helm upgrade` bumps the release revision (`1`, `2`, `3`...), making rollbacks a single command.

### 3. Anatomy of a Helm Chart

When you run `helm create my-app`, Helm generates this standard directory structure:

```text
my-app/
├── Chart.yaml          # Metadata: chart name, version, appVersion, description
├── values.yaml         # Default configuration values for templates
├── charts/             # Dependency sub-charts (e.g., PostgreSQL)
├── templates/          # Go-templated Kubernetes YAML manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── _helpers.tpl    # Reusable template snippets (labels, naming rules)
│   └── NOTES.txt       # Helpful post-install instructions printed to user
└── .helmignore         # Files to exclude when packaging the chart

```

### 4. Value Precedence (How Helm Resolves Conflicts)

From **lowest priority** to **highest priority**:

1. Default `values.yaml` inside the Chart.
2. Parent Chart's `values.yaml` (if using sub-charts).
3. Custom values file passed via `-f prod-values.yaml` (if multiple `-f` files are passed, the **rightmost** file wins).
4. Inline override passed via `--set key=value` (**highest priority**).

### 5. Essential Go Template Syntax in Helm

* **Accessing Values:** `{{ .Values.replicaCount }}`
* **Release Info:** `{{ .Release.Name }}`, `{{ .Release.Namespace }}`
* **Chart Info:** `{{ .Chart.Name }}`, `{{ .Chart.Version }}`
* **Indentation Helper:** `{{ toYaml .Values.resources | nindent 12 }}`
* **Conditionals:**
```yaml
{{- if .Values.hpa.enabled }}
kind: HorizontalPodAutoscaler
{{- end }}

```


* **Always preview before applying!**
* `helm template <release> <chart>` — renders the final YAML locally (no cluster needed).
* `helm upgrade --install <release> <chart> --dry-run --debug` — validates rendered YAML against the cluster API without creating anything.



### 6. How Helm Stores Release History

In Helm 3 (no Tiller!), release state and history are stored directly inside Kubernetes as **Secrets** (compressed and base64-encoded) in the release's namespace:

```bash
kubectl get secrets -n <namespace> -l owner=helm

```

Here is **Session 5 – Part C: 25 Killercoda / Minikube Hands-On Tasks (Set 2: Advanced Storage, Autoscaling & Custom Helm Charts)** with step-by-step solutions and in-depth explanations.

It is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`.

```markdown
# Session 5 (Part C): 25 Killercoda / Minikube Hands-On Tasks (Set 2)

> **Prerequisite:** Continue in the `session5-lab` namespace from Part B (`kubectl create ns session5-lab` if starting fresh).
> These tasks move from basic usage into **real-world production patterns**: StatefulSet storage, PV recovery, custom StorageClasses, memory/behavior-tuned HPAs, and authoring your own Helm Charts from scratch.

---

## Module 1: Advanced Storage Hands-On Tasks (Tasks 26–33)

### Task 26: Create a Custom `StorageClass` with `Retain` & `WaitForFirstConsumer`
**Goal:** Create a StorageClass named `prod-local` using `rancher.io/local-path` (Killercoda/Kind/K3s) or `k8s.io/minikube-hostpath` (Minikube) with `reclaimPolicy: Retain`, `volumeBindingMode: WaitForFirstConsumer`, and `allowVolumeExpansion: true`.

**Solution:**
```yaml
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: prod-local
provisioner: rancher.io/local-path  # Use k8s.io/minikube-hostpath on Minikube
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
EOF

```

**Verify:**

```bash
kubectl get sc prod-local

```

**In-Depth Explanation:** In production, `Retain` prevents accidental data loss if someone runs `kubectl delete pvc`. `WaitForFirstConsumer` ensures the disk is provisioned on the exact node/AZ where the Pod lands.

---

### Task 27: Recover a `Released` PV (Admin Recovery Workflow)

**Goal:** Take a `Released` PV (`manual-pv` from Part B) and make it `Available` again so a new PVC can bind to it.

**Solution:**

```bash
kubectl patch pv manual-pv --type='json' -p='[{"op": "remove", "path": "/spec/claimRef"}]'
kubectl get pv manual-pv

```

**In-Depth Explanation:** When a PVC with `Retain` policy is deleted, Kubernetes keeps the old PVC's reference inside `spec.claimRef`. Removing `claimRef` resets the PV status from `Released` back to `Available` while leaving all files on disk untouched.

---

### Task 28: Mount a ConfigMap as a Read-Only Volume Using `subPath`

**Goal:** Inject a single file (`nginx.conf`) from a ConfigMap into `/etc/nginx/conf.d/custom.conf` **without** wiping out the other existing files inside `/etc/nginx/conf.d/`.

**Solution:**

```bash
kubectl create configmap custom-nginx -n session5-lab \
  --from-literal=custom.conf="server { listen 8080; location / { return 200 'SubPath Works!'; } }"

```

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: subpath-pod
  namespace: session5-lab
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      volumeMounts:
        - name: cfg-vol
          mountPath: /etc/nginx/conf.d/custom.conf
          subPath: custom.conf
  volumes:
    - name: cfg-vol
      configMap:
        name: custom-nginx
EOF

```

**In-Depth Explanation:** Normally, mounting a volume at a directory hides all original files inside that directory. `subPath` mounts **only one specific file**, preserving the rest of the directory. *(Trade-off: ConfigMap updates are not automatically hot-reloaded when using `subPath`.)*

---

### Task 29: Use a Downward API Volume to Expose Pod Metadata as Files

**Goal:** Mount the Pod's own `name`, `namespace`, and `labels` as files inside `/etc/podinfo` using the Downward API.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: downward-pod
  namespace: session5-lab
  labels:
    env: staging
    team: devops
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: podinfo
          mountPath: /etc/podinfo
  volumes:
    - name: podinfo
      downwardAPI:
        items:
          - path: "labels"
            fieldRef:
              fieldPath: metadata.labels
          - path: "pod_name"
            fieldRef:
              fieldPath: metadata.name
EOF

```

**Verify:**

```bash
kubectl exec -n session5-lab downward-pod -- cat /etc/podinfo/labels
kubectl exec -n session5-lab downward-pod -- cat /etc/podinfo/pod_name

```

**In-Depth Explanation:** Apps like Prometheus agents or log collectors often need to know their own Pod name and labels without calling the Kubernetes API server directly.

---

### Task 30: Create an `emptyDir` Backed by RAM (`medium: Memory`)

**Goal:** Create a high-speed temporary cache volume backed by RAM (`tmpfs`) with a strict `64Mi` size limit.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: ram-cache-pod
  namespace: session5-lab
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: ram-vol
          mountPath: /cache
  volumes:
    - name: ram-vol
      emptyDir:
        medium: Memory
        sizeLimit: 64Mi
EOF

```

**Verify:**

```bash
kubectl exec -n session5-lab ram-cache-pod -- df -h /cache

```

**In-Depth Explanation:** Setting `medium: Memory` mounts a `tmpfs` filesystem in RAM—much faster than disk I/O, ideal for temporary sockets or secrets processing. Note that files written here count against the container's memory limit!

---

### Task 31: Check PVC Protection Finalizer (`kubernetes.io/pvc-protection`)

**Goal:** Observe why Kubernetes refuses to delete a PVC while a Pod is still actively mounting it.

**Solution:**
Try deleting `dynamic-pvc` while `dynamic-pod` (from Part B) is still running (add `--wait=false` so your terminal doesn't hang):

```bash
kubectl delete pvc dynamic-pvc -n session5-lab --wait=false
kubectl get pvc dynamic-pvc -n session5-lab
kubectl describe pvc dynamic-pvc -n session5-lab | grep Finalizers

```

**In-Depth Explanation:** You will see status **`Terminating`** because of the `kubernetes.io/pvc-protection` finalizer. Kubernetes blocks deletion until all Pods using that PVC are deleted, preventing live data corruption.

---

### Task 32: Share One PVC Between Two Containers in the Same Pod

**Goal:** Mount `dynamic-pvc` in two containers (`app` writes logs, `sidecar` reads logs) inside a single Pod.

**Solution:**

```yaml
cat <<EOF "-c", "while - -f Pod ["/bin/sh", apiVersion: app app-data apply busybox:1.36 claimName: command: containers: date do dynamic-pvc image: kind: kubectl metadata: multi-vol-pod name: namespace: persistentVolumeClaim: session5-lab spec: true; v1 volumes: |>> /data/app.log; sleep 5; done"]
      volumeMounts:
        - name: app-data
          mountPath: /data
    - name: sidecar
      image: busybox:1.36
      command: ["/bin/sh", "-c", "tail -f /logs/app.log"]
      volumeMounts:
        - name: app-data
          mountPath: /logs
          readOnly: true
EOF

```

**In-Depth Explanation:** Even with `ReadWriteOnce` (`RWO`), multiple containers inside the **same Pod** (or different Pods on the **same node**) can mount the same PVC simultaneously.

---

### Task 33: Create a StatefulSet with `volumeClaimTemplates` and Scale to 2

**Goal:** Deploy a 2-replica StatefulSet named `db-sim` using the `prod-local` StorageClass (or default if on Minikube) so each Pod gets its own dedicated PVC.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db-sim
  namespace: session5-lab
spec:
  serviceName: "db-headless"
  replicas: 2
  selector:
    matchLabels:
      app: db-sim
  template:
    metadata:
      labels:
        app: db-sim
    spec:
      containers:
        - name: db
          image: busybox:1.36
          command: ["sleep", "3600"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
EOF

```

**Verify:**

```bash
kubectl get pvc -n session5-lab | grep db-sim

```

**In-Depth Explanation:** You will see two separate PVCs automatically created: `data-db-sim-0` and `data-db-sim-1`.

---

## Module 2: Advanced Autoscaling Hands-On Tasks (Tasks 34–40)

### Task 34: Create a Memory-Based HPA (`autoscaling/v2`)

**Goal:** Create an HPA targeting **70% average memory utilization** (instead of CPU) for a Deployment named `mem-app`.

**Solution:**

```yaml
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mem-app
  namespace: session5-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mem-app
  template:
    metadata:
      labels:
        app: mem-app
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          resources:
            requests:
              memory: 64Mi
            limits:
              memory: 128Mi
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mem-app-hpa
  namespace: session5-lab
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mem-app
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
EOF

```

**In-Depth Explanation:** Memory autoscaling is trickier than CPU because apps (especially Java/Python) often don't release heap memory immediately after a traffic spike ends, which can keep replicas elevated.

---

### Task 35: Create a Multi-Metric HPA (CPU + Memory Together)

**Goal:** Configure `mem-app-hpa` to scale on **both** `cpu: 50%` and `memory: 70%` simultaneously.

**Solution:**
Add CPU `requests` to `mem-app` and update the `metrics` array in `mem-app-hpa`:

```yaml
metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70

```

**In-Depth Explanation:** When multiple metrics are defined, HPA calculates the desired replicas for *each* metric independently and **picks the highest number** (most conservative/safe choice).

---

### Task 36: Prevent Aggressive Scale-Ups Using `selectPolicy: Min`

**Goal:** Write a `behavior.scaleUp` rule that allows adding **at most 1 Pod per 60 seconds** even during a massive spike.

**Solution:**

```yaml
behavior:
  scaleUp:
    stabilizationWindowSeconds: 0
    selectPolicy: Min
    policies:
      - type: Pods
        value: 1
        periodSeconds: 60
      - type: Percent
        value: 100
        periodSeconds: 60

```

**In-Depth Explanation:** With `selectPolicy: Min`, Kubernetes evaluates both policies and picks whichever adds **fewer** Pods—great for protecting downstream databases from sudden connection storms.

---

### Task 37: Calculate HPA Scaling Manually (Exam/Interview Drill)

**Scenario:** You have `3` replicas running. `resources.requests.cpu` is `400m`. Current average CPU usage is `320m`. Your HPA target is `40%`. What will `desiredReplicas` be?

**Solution & Math:**

1. Current Utilization % = `320m / 400m` = **`80%`**.
2. `desiredReplicas = ceil[ 3 * (80 / 40) ] = ceil[ 3 * 2 ]` = **`6` replicas**.

*(Verify note: Remember Kubernetes ignores small fluctuations within a default `10%` tolerance band to prevent unnecessary scaling.)*

---

### Task 38: Pause Autoscaling Temporarily Using `minReplicas = maxReplicas`

**Goal:** Lock `mem-app-hpa` to exactly `2` replicas during a maintenance window without deleting the HPA object.

**Solution:**

```bash
kubectl patch hpa mem-app-hpa -n session5-lab --type='merge' \
  -p '{"spec":{"minReplicas":2,"maxReplicas":2}}'

```

**In-Depth Explanation:** Setting `minReplicas` equal to `maxReplicas` pins the Deployment safely while preserving all your custom metric/behavior YAML for later.

---

### Task 39: Protect Pods During Node Scale-Down with a `PodDisruptionBudget` (`PDB`)

**Goal:** Create a `PodDisruptionBudget` ensuring at least `2` Pods of `mem-app` remain available when Cluster Autoscaler drains a node.

**Solution:**

```yaml
cat <<EOF ""/tag: "1.27-alpine"/' "1.27-alpine"` "2.0.0"/' ## ### & 's/appVersion: 's/replicaCount: 's/tag: (GitHub (Tasks (`AbleToScale`, (`Conditions` (or **Goal:** **In-Depth **Solution:** **Verify:** - --- -f -i -la -n .*/appVersion: ./my-api-chart / 1/replicaCount: 15 2 2/' 2`, 3: 40: 41: 41–50) 42: 43: 44: Actions Always Autoscaler Best-Practice Both CI Change Chart Check Cluster Conditions Custom Customize EOF Edit Errors Events Explanation:** Generate Go HPA Hands-On Helm If Inspect Jenkins) Kubernetes Lint Local Look Manifests Module New PDBs PodDisruptionBudget Pods, Real-Time Render Run Scaffold Scratch Syntax Task Tasks YAML Your `"2.0.0"` `Chart.yaml` `Chart.yaml`, `Conditions` `Events`) `NOTES.txt`. `ScalingActive`, `ScalingLimited` `ScalingLimited`). `True`, `_helpers.tpl`, ``` ```bash `appVersion` `deployment.yaml`, `helm `hpa.yaml`, `image.repository: `image.tag: `kubectl `maxReplicas` `mem-app-hpa`. `minReplicas` `my-api-chart/Chart.yaml` `my-api-chart/values.yaml` `my-api-chart`. `replicaCount: `sed`): `service.yaml`, `values.yaml` `values.yaml`, `values.yaml`. a and apiVersion: app app: apply at before best-practice bugs builds catch chart closely cluster. complete create create` decision deploying. describe dev-api drain` early. ensuring evicting final for from head helm hit hpa in indentation internal is it kind: kubectl lint lint` locally log ls maintenance. matchLabels: means mem-app mem-app-hpa mem-app-pdb metadata: minAvailable: missing my-api-chart my-api-chart/ my-api-chart/Chart.yaml my-api-chart/templates/ my-api-chart/values.yaml name: named namespace: nginx`, of or pipeline policy. policy/v1 quickly rate-limit respect run section sed selector: session5-lab set skeleton spec: starter template template` templates the to touching update using validate variable with without your zero-downtime |> rendered.yaml
head -n 60 rendered.yaml

```

**In-Depth Explanation:** `helm template` is the fastest way to debug Go template logic (`if/else`, `range`, `nindent`).

---

### Task 45: Deploy Dev and Staging from the Same Chart Using Separate Values Files

**Goal:** Create `values-dev.yaml` (`replicaCount: 1`) and `values-stage.yaml` (`replicaCount: 3`), then install both releases in `session5-lab`.

**Solution:**

```bash
echo "replicaCount: 1" > values-dev.yaml
echo "replicaCount: 3" > values-stage.yaml

helm upgrade --install api-dev ./my-api-chart -n session5-lab -f values-dev.yaml
helm upgrade --install api-stage ./my-api-chart -n session5-lab -f values-stage.yaml
helm list -n session5-lab

```

**In-Depth Explanation:** `helm upgrade --install` is **idempotent**—it installs the release if it doesn't exist, or upgrades it if it already exists. This is the exact command used in CI/CD pipelines.

---

### Task 46: Verify Value Precedence (`--set` Overrides `-f`)

**Goal:** Run `helm template` passing both `-f values-dev.yaml` (`replicaCount: 1`) and `--set replicaCount=4` and verify which wins.

**Solution:**

```bash
helm template api-dev ./my-api-chart -f values-dev.yaml --set replicaCount=4 | grep "replicas:"

```

**In-Depth Explanation:** Output will be `replicas: 4`. Inline `--set` flags always have the highest precedence over `-f` files and default `values.yaml`.

---

### Task 47: View Rendered Values & Manifests of a Live Release

**Goal:** Inspect the exact values and generated YAML of the live `api-dev` release stored inside the cluster.

**Solution:**

```bash
helm get values api-dev -n session5-lab
helm get manifest api-dev -n session5-lab | head -n 40

```

**In-Depth Explanation:** Add `--all` to `helm get values` to see default values merged with your overrides.

---

### Task 48: Enable Built-In HPA Inside Your Custom Chart

**Goal:** Upgrade `api-stage` to turn on the chart's built-in `HorizontalPodAutoscaler` template (`autoscaling.enabled=true`).

**Solution:**

```bash
helm upgrade api-stage ./my-api-chart -n session5-lab \
  -f values-stage.yaml \
  --set autoscaling.enabled=true \
  --set autoscaling.minReplicas=2 \
  --set autoscaling.maxReplicas=6 \
  --set resources.requests.cpu=100m
kubectl get hpa -n session5-lab

```

**In-Depth Explanation:** This showcases the power of `{{- if .Values.autoscaling.enabled }}` inside `templates/hpa.yaml`—turning entire Kubernetes objects on/off with one boolean flag.

---

### Task 49: Package Your Chart into a `.tgz` Archive

**Goal:** Package `my-api-chart` into a distributable tarball archive ready for uploading to Nexus, JFrog Artifactory, or an OCI registry.

**Solution:**

```bash
helm package ./my-api-chart
ls -la my-api-chart-*.tgz

```

**In-Depth Explanation:** Packaged `.tgz` charts follow Semantic Versioning (`0.1.0`) defined in `Chart.yaml`, making chart releases immutable and traceable.

---

### Task 50: Clean Up All Session 5 Lab Resources

**Goal:** Uninstall Helm releases and remove the `session5-lab` namespace and `prod-local` StorageClass.

**Solution:**

```bash
helm uninstall api-dev api-stage -n session5-lab
kubectl delete ns session5-lab
kubectl delete sc prod-local
kubectl delete pv manual-pv

```
Here is **Session 5 – Part D: 25 Home Mini-Projects with In-Depth Solutions** covering **Storage, Autoscaling, and Helm**.

Everything is formatted cleanly inside a single Markdown block so you can copy and paste it straight into your GitHub `README.md`.

```markdown
# Session 5 (Part D): 25 Home Mini-Projects & In-Depth Solutions

> **How to use these projects:** Assign 2–3 mini-projects per weekend or have students pick 5 to build and showcase in their GitHub portfolio. Every project runs locally on **Kind / Minikube (WSL2)** or **Killercoda**.

---

## Module 1: Storage Mini-Projects (Projects 1–9)

### Project 1: Persistent Blog Site (Nginx + PVC)
**Challenge:** Deploy an Nginx blog whose HTML content is stored on a `1Gi` PVC. Update the blog post, delete the Pod, and prove the new post survives.

**Solution & Architecture:**
1. Create a PVC (`blog-pvc`, `1Gi`, `ReadWriteOnce`).
2. Create a Deployment (`blog-web`) mounting `blog-pvc` at `/usr/share/nginx/html`.
3. Exec into the Pod and write an HTML page to `/usr/share/nginx/html/index.html`.
4. Delete the Pod (`kubectl delete pod -l app=blog-web`).
5. **Key Takeaway:** Because the Deployment recreates the Pod and reattaches `blog-pvc`, the blog post remains live with zero data loss.

---

### Project 2: Sidecar Log Processor (`emptyDir`)
**Challenge:** Build a Pod with an `app` container generating mock JSON logs every 3 seconds and a `log-shipper` sidecar container filtering only `ERROR` lines into a second file.

**Solution & Architecture:**
1. Define an `emptyDir: {}` volume named `shared-logs`.
2. Mount `shared-logs` at `/var/log/app` in both containers.
3. `app` runs: `while true; do echo '{"level":"ERROR","msg":"db timeout"}' >> /var/log/app/app.log; sleep 3; done`
4. `log-shipper` runs: `tail -f /var/log/app/app.log | grep ERROR`
5. **Key Takeaway:** `emptyDir` is the cleanest way for tightly coupled helper containers inside the same Pod to exchange temporary files at disk speed.

---

### Project 3: Disaster Recovery Drill (`Retain` Reclaim Policy)
**Challenge:** Simulate a junior engineer accidentally deleting a production PVC, then recover the data without losing a single byte.

**Solution & Architecture:**
1. Create a `StorageClass` with `reclaimPolicy: Retain`.
2. Create a PV, bind a PVC, write `"CRITICAL_DATA_2026"` inside a Pod, then delete both the Pod and PVC.
3. Observe the PV status becomes **`Released`** (data is safe on disk).
4. Recover by removing `claimRef`:
   ```bash
   kubectl patch pv <pv-name> --type='json' -p='[{"op":"remove","path":"/spec/claimRef"}]'

```

5. Create a brand-new PVC bound to that PV, mount it in a recovery Pod, and verify `"CRITICAL_DATA_2026"` is still there.

---

### Project 4: Database Init Script Injection (`subPath` + ConfigMap)

**Challenge:** Run PostgreSQL (`postgres:16-alpine`) and automatically seed a `users` table on startup by mounting `init.sql` into `/docker-entrypoint-initdb.d/init.sql` using `subPath`.

**Solution & Architecture:**

1. Create a ConfigMap containing `init.sql`:
```bash
kubectl create configmap pg-init --from-literal=init.sql="CREATE TABLE users(id INT, name TEXT);"

```


2. Mount the ConfigMap with `mountPath: /docker-entrypoint-initdb.d/init.sql` and `subPath: init.sql`.
3. Provide `POSTGRES_PASSWORD` via a Secret and mount a PVC at `/var/lib/postgresql/data`.
4. **Key Takeaway:** Using `subPath` prevents overwriting other files in `/docker-entrypoint-initdb.d/`.

---

### Project 5: RAM-Backed Fast Cache (`emptyDir` with `medium: Memory`)

**Challenge:** Configure a Pod with a `128Mi` RAM disk at `/dev/shm-cache` and verify `df -h` reports `tmpfs`.

**Solution & Architecture:**

```yaml
volumes:
  - name: fast-cache
    emptyDir:
      medium: Memory
      sizeLimit: 128Mi

```

**Key Takeaway:** Ideal for ultra-fast temporary processing, but every megabyte written counts against the container's `resources.limits.memory`—exceeding it triggers **`OOMKilled` (exit code 137)**.

---

### Project 6: Read-Only Config & Static Asset Hardening

**Challenge:** Deploy a web app where the root filesystem is read-only (`readOnlyRootFilesystem: true`), while writable temp folders (`/tmp`, `/var/cache/nginx`) use `emptyDir`.

**Solution & Architecture:**

1. Set `securityContext.readOnlyRootFilesystem: true` on the container.
2. Mount `emptyDir` volumes at `/tmp` and `/var/cache/nginx`.
3. **Key Takeaway:** Hardens containers against attackers trying to drop malware scripts onto the filesystem.

---

### Project 7: Automated Backup CronJob for a PVC

**Challenge:** Build a Kubernetes `CronJob` running every 5 minutes that mounts an app's PVC as `readOnly: true` and tars up its files into a backup PVC.

**Solution & Architecture:**

1. Mount `app-pvc` at `/source` (`readOnly: true`) and `backup-pvc` at `/backups`.
2. Command: `tar -czf /backups/backup-$(date +%s).tar.gz -C /source .`
3. **Key Takeaway:** Mounting source storage read-only guarantees backup jobs can never accidentally corrupt live application data.

---

### Project 8: Multi-Replica StatefulSet Storage Verification

**Challenge:** Deploy a 3-replica `StatefulSet` where each Pod writes its own hostname (`app-0`, `app-1`, `app-2`) into `/data/id.txt`, scale down to `1`, then scale back up to `3`.

**Solution & Architecture:**

1. Use `volumeClaimTemplates` to auto-generate `data-app-0`, `data-app-1`, `data-app-2`.
2. Scale down: `kubectl scale sts app --replicas=1` (PVCs for `1` and `2` remain untouched!).
3. Scale back up to `3` and verify `app-1` and `app-2` immediately reattach their original `id.txt` files.

---

### Project 9: Pod Metadata Audit Writer (Downward API Volume)

**Challenge:** Mount a Pod's `metadata.name`, `metadata.namespace`, and `metadata.labels` as files inside `/etc/pod-meta` and print them cleanly on startup.

**Solution & Architecture:**
Use `volumes[].downwardAPI.items` with `fieldRef` pointing to `metadata.name`, `metadata.namespace`, and `metadata.labels`.
**Key Takeaway:** Exposes Kubernetes context directly as files without giving the app RBAC permissions to query the API server.

---

## Module 2: Autoscaling Mini-Projects (Projects 10–17)

### Project 10: Flash-Sale Web Auto-Scaler (HPA + Load Generator)

**Challenge:** Deploy `registry.k8s.io/hpa-example`, configure HPA (`min: 1`, `max: 8`, target CPU `40%`), blast it with load until it hits `>= 4` replicas, and record the scale-up/scale-down timeline.

**Solution & Architecture:**

1. Set `resources.requests.cpu: 200m` and `limits.cpu: 500m`.
2. Attach `autoscaling/v2` HPA with `stabilizationWindowSeconds: 0` on `scaleUp` and `60` on `scaleDown`.
3. Run load generator: `while sleep 0.01; do wget -q -O- http://php-apache; done`.
4. **Key Takeaway:** Fast scale-up protects users during spikes; slower scale-down prevents flapping.

---

### Project 11: Multi-Metric Safety Net (CPU + Memory HPA)

**Challenge:** Build an HPA that monitors both CPU (`50%`) and Memory (`75%`), ensuring Kubernetes scales up whenever *either* metric crosses its threshold.

**Solution & Architecture:**
Define both `cpu` and `memory` inside `spec.metrics[]`. Remember: Kubernetes calculates desired replicas for each metric separately and **chooses the maximum value**.

---

### Project 12: Conservative Database-Safe Scale-Up

**Challenge:** Prevent a sudden traffic spike from spawning 20 Pods at once and crashing your backend database.

**Solution & Architecture:**

```yaml
behavior:
  scaleUp:
    selectPolicy: Min
    policies:
      - type: Pods
        value: 2
        periodSeconds: 60
      - type: Percent
        value: 50
        periodSeconds: 60

```

**Key Takeaway:** `selectPolicy: Min` picks the smaller allowed jump (`+2 Pods` or `+50%` per minute), smoothing out connection storms.

---

### Project 13: Graceful Scale-Down with `preStop` Hook + HPA

**Challenge:** Ensure Pods finishing active HTTP requests aren't abruptly killed when HPA scales down.

**Solution & Architecture:**
Add a `lifecycle.preStop` hook (`sleep 15`) and `terminationGracePeriodSeconds: 30` to the Deployment template alongside HPA.
**Key Takeaway:** Gives Kubernetes time to remove the Pod IP from Service Endpoints while in-flight requests finish cleanly.

---

### Project 14: Scheduled Maintenance Pinning Script

**Challenge:** Write a short Bash script that pins an HPA to `min=4, max=4` before a release and restores `min=2, max=10` afterward.

**Solution & Architecture:**

```bash
# Pin before deploy
kubectl patch hpa my-app-hpa --type='merge' -p '{"spec":{"minReplicas":4,"maxReplicas":4}}'
# Restore after deploy
kubectl patch hpa my-app-hpa --type='merge' -p '{"spec":{"minReplicas":2,"maxReplicas":10}}'

```

---

### Project 15: High-Availability Node Drain Simulator (PDB + Drain)

**Challenge:** Run 4 replicas of Nginx with a `PodDisruptionBudget` (`minAvailable: 3`), then run `kubectl drain <worker-node> --ignore-daemonsets` and observe how Kubernetes respects your PDB.

**Solution & Architecture:**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: web

```

**Key Takeaway:** Protects apps during Cluster Autoscaler scale-downs and node upgrades by refusing to evict Pods below the safe threshold.

---

### Project 16: Missing Request Troubleshooting Lab

**Challenge:** Intentionally deploy an HPA with no `resources.requests.cpu`, capture the exact `FailedGetResourceMetric` event, fix it via `kubectl set resources`, and watch `TARGETS` turn from `<unknown>/50%` to `0%/50%`.

**Solution & Architecture:**

```bash
kubectl set resources deployment <name> --requests=cpu=100m --limits=cpu=250m
kubectl get hpa -w

```

---

### Project 17: Right-Sizing Audit Report Script

**Challenge:** Write a one-liner/script comparing `kubectl top pods` actual usage against configured `requests.cpu` and `requests.memory` to identify over-provisioned Pods.

**Solution & Architecture:**

```bash
kubectl top pods --all-namespaces --sort-by=memory | head -n 15
kubectl get pods -o custom-columns=NAME:.metadata.name,CPU_REQ:.spec.containers[0].resources.requests.cpu,MEM_REQ:.spec.containers[0].resources.requests.memory

```

**Key Takeaway:** This mirrors how VPA (`updateMode: Off`) helps platform teams cut cloud bills by right-sizing requests.

---

## Module 3: Helm Mini-Projects (Projects 18–25)

### Project 18: Build a Complete Custom Web App Helm Chart

**Challenge:** Create a reusable chart (`my-webapp`) from scratch containing `Chart.yaml`, `values.yaml`, `deployment.yaml`, `service.yaml`, and `NOTES.txt`.

**Solution & Architecture:**

1. Run `helm create my-webapp`.
2. Customize `image.repository`, `service.port`, and resource limits in `values.yaml`.
3. Validate with `helm lint ./my-webapp` and inspect output with `helm template test ./my-webapp`.

---

### Project 19: Multi-Environment Promotion (`dev`, `qa`, `prod`)

**Challenge:** Deploy the exact same `my-webapp` chart into 3 namespaces (`dev`, `qa`, `prod`) using `values-dev.yaml`, `values-qa.yaml`, and `values-prod.yaml`.

**Solution & Architecture:**

* `values-dev.yaml`: `replicaCount: 1`, `autoscaling.enabled: false`
* `values-qa.yaml`: `replicaCount: 2`, `autoscaling.enabled: false`
* `values-prod.yaml`: `replicaCount: 3`, `autoscaling.enabled: true`, `minReplicas: 3`, `maxReplicas: 10`
Deploy idempotently:

```bash
helm upgrade --install web-prod ./my-webapp -n prod --create-namespace -f values-prod.yaml

```

---

### Project 20: Secret-Safe Helm Values with `--set`

**Challenge:** Pass a database password into a Helm chart template without ever committing plaintext passwords to `values.yaml` in Git.

**Solution & Architecture:**
In `templates/secret.yaml`, render `{{ .Values.dbPassword | b64enc | quote }}` and pass the value at deploy time:

```bash
helm upgrade --install api ./my-webapp --set dbPassword="$DB_PASSWORD"

```

**Key Takeaway:** Keeps Git repositories clean and secret-free (works smoothly with GitHub Actions / Jenkins secrets).

---

### Project 21: Conditional Toggle for Optional Components (`if/end`)

**Challenge:** Add a boolean flag `persistence.enabled` in `values.yaml` so a PVC is created *only* when `persistence.enabled: true`.

**Solution & Architecture:**
Wrap `templates/pvc.yaml` in:

```yaml
{{- if .Values.persistence.enabled }}
apiVersion: v1
kind: PersistentVolumeClaim
...
{{- end }}

```

Test both states with `helm template --set persistence.enabled=false` and `true`.

---

### Project 22: Automated ConfigMap Rollout Trigger (`sha256sum`)

**Challenge:** Force Deployment Pods to automatically restart whenever a ConfigMap inside the Helm chart changes.

**Solution & Architecture:**
Add this annotation inside `spec.template.metadata.annotations` in `templates/deployment.yaml`:

```yaml
checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}

```

**Key Takeaway:** Because the checksum hash changes whenever `configmap.yaml` changes, Kubernetes automatically triggers a rolling update of the Pods.

---

### Project 23: Helm Hook for Pre-Upgrade Database Check

**Challenge:** Add a Helm `pre-upgrade` Job hook that runs a quick echo/connectivity check before upgrading the main Deployment.

**Solution & Architecture:**
Add these annotations to a Job YAML inside `templates/pre-upgrade-job.yaml`:

```yaml
annotations:
  "helm.sh/hook": pre-upgrade
  "helm.sh/hook-delete-policy": hook-succeeded

```

**Key Takeaway:** Helm runs the hook Job *before* applying the new Deployment, and cleans up the Job automatically once it succeeds.

---

### Project 24: Helm Release Rollback Drill

**Challenge:** Deliberately deploy a broken image tag (`nginx:does-not-exist`) using `helm upgrade --atomic --timeout 60s` and watch Helm automatically roll back to the last healthy revision.

**Solution & Architecture:**

```bash
helm upgrade web-dev ./my-webapp -n dev --set image.tag=does-not-exist --atomic --timeout 60s
helm history web-dev -n dev

```

**Key Takeaway:** `--atomic` is a lifesaver in CI/CD pipelines—if a release fails to become ready within the timeout, Helm automatically reverts it.

---

### Project 25: Full Stack Capstone Chart (App + PVC + HPA + Service)

**Challenge:** Combine everything from Session 5 into one single Helm chart:

* Configurable `Deployment` with CPU/memory requests & limits
* Optional `PersistentVolumeClaim` (`persistence.enabled`)
* Optional `HorizontalPodAutoscaler` (`autoscaling.enabled`)
* `Service` + custom `NOTES.txt` printing the exact `kubectl port-forward` command

**Solution & Architecture:**
Package the final chart (`helm package ./capstone-chart`), install it cleanly (`helm upgrade --install capstone ./capstone-chart-0.1.0.tgz -n capstone --create-namespace`), verify with `helm test` / `kubectl get all,pvc,hpa`, and push the full repo with a clean `README.md` to GitHub!

```
Here is **Session 5 – Part E: 30 Interview Questions & In-Depth Answers** covering **Kubernetes Storage, Autoscaling, and Helm**.

It is formatted cleanly inside a single Markdown block so you can paste it straight into your GitHub `README.md`.

```markdown
# Session 5 (Part E): 30 Interview Questions & In-Depth Answers

> **Interview Tip:** These questions progress from **Fresher / L1** fundamentals to **Mid-Senior / DevOps Engineer** scenario-based troubleshooting. When answering in interviews, always follow the pattern: **Definition → How it works → Real-world use case / Gotcha**.

---

## Module 1: Kubernetes Storage Interview Questions (Q1–Q10)

### Q1. What is the difference between a `PersistentVolume` (`PV`) and a `PersistentVolumeClaim` (`PVC`)?
* **Answer:** A **PV** is a cluster-wide storage resource (an actual disk, EBS volume, NFS share, or local path) provisioned by an administrator or dynamically by a StorageClass. A **PVC** is a namespaced request by a user or application asking for a specific size and access mode (e.g., `10Gi`, `ReadWriteOnce`).
* **Analogy:** A PV is a hotel room; a PVC is a guest's reservation ticket matching the room type.

### Q2. What is the difference between Static and Dynamic Volume Provisioning?
* **Answer:**
  * **Static Provisioning:** An admin manually pre-creates a pool of PVs. When a PVC is created, Kubernetes binds it to an existing available PV.
  * **Dynamic Provisioning:** No PV is pre-created. When a PVC specifies a `storageClassName`, the StorageClass's CSI (Container Storage Interface) provisioner automatically creates the underlying cloud disk, registers the PV object, and binds it to the PVC.

### Q3. Explain the Kubernetes Access Modes (`RWO`, `ROX`, `RWX`, `RWOP`).
* **Answer:**
  * **`ReadWriteOnce` (`RWO`):** Can be mounted read-write by a **single node** (multiple Pods on that same node can share it). Common for block storage (AWS EBS, Azure Disk).
  * **`ReadOnlyMany` (`ROX`):** Can be mounted read-only by **multiple nodes** simultaneously.
  * **`ReadWriteMany` (`RWX`):** Can be mounted read-write by **multiple nodes** simultaneously. Requires shared network filesystems (AWS EFS, Azure Files, NFS).
  * **`ReadWriteOncePod` (`RWOP`):** Can be mounted read-write by a **single Pod** only across the entire cluster.

### Q4. Why does `volumeBindingMode: WaitForFirstConsumer` matter in multi-AZ cloud clusters?
* **Answer:** With `Immediate` binding, a cloud disk (like AWS EBS) is created the moment the PVC is submitted—potentially in Availability Zone `us-east-1a`. If the Pod later gets scheduled on a node in `us-east-1b`, the Pod cannot attach the disk and stays stuck in `Pending`. **`WaitForFirstConsumer`** delays provisioning until the scheduler places the Pod, ensuring the disk is created in the exact same AZ as the node.

### Q5. What happens to the underlying data when you delete a PVC?
* **Answer:** It depends on the PV's **`persistentVolumeReclaimPolicy`**:
  * **`Retain`:** The PVC is deleted, the PV moves to **`Released`** state, and the data remains intact on disk. An admin must manually recover or clean it. *(Best for production databases.)*
  * **`Delete`:** Both the PV object and the underlying storage volume/cloud disk are automatically deleted.

### Q6. A PV is stuck in `Released` state after a PVC was deleted. How do you make it reusable?
* **Answer:** By default, Kubernetes preserves `spec.claimRef` on a `Retain` PV so no new PVC accidentally mounts the old app's data. After verifying/backing up the data, remove `spec.claimRef`:
  ```bash
  kubectl patch pv <pv-name> --type='json' -p='[{"op":"remove","path":"/spec/claimRef"}]'

```

Its status transitions back to `Available`.

### Q7. Why does a PVC get stuck in `Terminating` when you run `kubectl delete pvc`?

* **Answer:** Because of the **`kubernetes.io/pvc-protection`** finalizer. As long as at least one Pod is actively mounting that PVC, Kubernetes blocks deletion to prevent live data corruption. Delete the consuming Pod first, and the PVC will finish terminating.

### Q8. What is the difference between `emptyDir` and `hostPath`?

* **Answer:**
* **`emptyDir`:** Created empty when a Pod is assigned to a node, lives for the lifetime of that Pod, and is deleted when the Pod is deleted. Great for sharing temporary files between containers inside the same Pod.
* **`hostPath`:** Mounts a specific file or directory directly from the host node's filesystem into the Pod. Data survives Pod deletion on that node, but poses security risks and breaks portability if the Pod reschedules to another node.



### Q9. What happens when you mount a ConfigMap using `subPath` vs without `subPath`?

* **Answer:** Without `subPath`, mounting a ConfigMap at `/etc/nginx/conf.d/` hides all existing files inside that directory. With `subPath`, only the single specified file is mounted, preserving the rest of the directory. **Trade-off:** ConfigMap updates are **not** automatically synced/hot-reloaded inside the container when using `subPath`.

### Q10. Why do `StatefulSets` use `volumeClaimTemplates` instead of a regular shared PVC?

* **Answer:** A regular `Deployment` shares a single PVC across all replicas, which causes data corruption for databases. A `StatefulSet` uses `volumeClaimTemplates` so every replica (`db-0`, `db-1`, `db-2`) automatically receives its own dedicated, sticky PVC (`data-db-0`, `data-db-1`, `data-db-2`) that reattaches to the same Pod identity even after crashes or restarts.

---

## Module 2: Kubernetes Autoscaling Interview Questions (Q11–Q20)

### Q11. Explain the difference between HPA, VPA, and Cluster Autoscaler (CA).

* **Answer:**
* **HPA (Horizontal Pod Autoscaler):** Scales the **number of Pod replicas** out/in based on CPU, memory, or custom metrics.
* **VPA (Vertical Pod Autoscaler):** Scales **CPU/memory requests and limits** up/down for individual Pods (typically requires restarting the Pod).
* **CA (Cluster Autoscaler):** Scales the **number of Worker Nodes** in the cluster up when Pods are stuck in `Pending` due to insufficient resources, and down when nodes are underutilized.



### Q12. What are the two mandatory prerequisites for a CPU-based HPA to work?

* **Answer:**
1. **Metrics Server** must be installed and healthy (`kubectl top nodes` and `kubectl top pods` must return data).
2. The target Pod spec **must define `resources.requests.cpu`** so Kubernetes has a denominator to calculate utilization percentage.



### Q13. How does HPA calculate the desired number of replicas?

* **Answer:**
```text
desiredReplicas = ceil[ currentReplicas * ( currentMetricValue / desiredMetricValue ) ]

```


*Example:* `currentReplicas = 2`, `currentCPU = 120%`, `desiredCPU = 60%` → `ceil[2 * (120 / 60)] = 4` replicas.

### Q14. What causes `TARGETS` to display `<unknown>/50%` in `kubectl get hpa`?

* **Answer:** The two most common causes are:
1. Missing `resources.requests.cpu` on the Deployment/Pod template (`FailedGetResourceMetric`).
2. **Metrics Server** is missing, unhealthy, or unreachable (`FailedGetResourceMetric: unable to get metrics`).
Always run `kubectl describe hpa <name>` to read the exact event reason.



### Q15. What is "flapping" (thrashing) in HPA, and how do you prevent it?

* **Answer:** Flapping occurs when traffic oscillates rapidly, causing HPA to repeatedly spin up and tear down Pods every minute. It is prevented using **stabilization windows** (`behavior.scaleDown.stabilizationWindowSeconds`, default `300s` / 5 minutes) and rate-limiting **policies** (`Pods` or `Percent` per `periodSeconds`).

### Q16. Can you run HPA and VPA together on the same Deployment?

* **Answer:** **Never on the same metric (CPU/Memory)**, because they will conflict—VPA tries to increase Pod size while HPA simultaneously tries to add more Pods. You *can* use them together if **VPA is set to `updateMode: Off`** (recommendations only) or if HPA scales on **custom/external metrics** (like HTTP requests per second or queue depth) while VPA manages CPU/Memory.

### Q17. When multiple metrics (e.g., CPU and Memory) are configured in an `autoscaling/v2` HPA, how does Kubernetes decide the replica count?

* **Answer:** Kubernetes calculates the desired replica count for **each metric independently** and chooses the **highest (maximum)** value to ensure the application remains safely provisioned.

### Q18. Why is memory-based HPA generally harder to tune than CPU-based HPA?

* **Answer:** Unlike CPU, which drops immediately when traffic stops, many runtimes (like JVM/Java or Python) hold onto allocated heap memory for garbage collection or caching. As a result, memory usage stays high after a spike, preventing HPA from scaling back down promptly.

### Q19. How does Cluster Autoscaler handle a Pod stuck in `Pending` due to an Affinity rule or missing PVC?

* **Answer:** Cluster Autoscaler **only** triggers a node scale-up when a Pod is `Pending` due to **insufficient compute resources (CPU/RAM)**. It simulates scheduling before launching a new VM—if adding a node wouldn't resolve the scheduling constraint, it will not scale up.

### Q20. What is the role of a `PodDisruptionBudget` (`PDB`) during autoscaling?

* **Answer:** When Cluster Autoscaler decides to scale down and drain an underutilized node, it checks `PodDisruptionBudgets` (`minAvailable` or `maxUnavailable`). If evicting a Pod would violate the PDB, CA respects the budget and delays draining that node so application availability isn't broken.

---

## Module 3: Helm Interview Questions (Q21–Q30)

### Q21. What is the difference between a Helm Chart, a Repository, and a Release?

* **Answer:**
* **Chart:** The packaged bundle of YAML templates, `Chart.yaml`, and default `values.yaml`.
* **Repository:** A remote server hosting packaged `.tgz` charts (e.g., Bitnami, JFrog Artifactory, Harbor).
* **Release:** A specific **running instance** of a chart deployed inside a Kubernetes cluster. You can have multiple independent releases of the same chart (e.g., `dev-app`, `prod-app`).



### Q22. What was the biggest architectural change from Helm 2 to Helm 3?

* **Answer:** Helm 3 **completely removed Tiller** (the server-side component that required broad cluster-admin RBAC privileges). Helm 3 interacts directly with the Kubernetes API server using the user's own `kubeconfig` permissions and stores release state inside **Secrets** (not ConfigMaps) in the release's namespace.

### Q23. Where does Helm 3 store release history and state?

* **Answer:** Inside the release's namespace as base64-encoded, gzipped **Kubernetes Secrets** labeled with `owner=helm` (`kubectl get secrets -n <ns> -l owner=helm`).

### Q24. Explain Helm value precedence from lowest to highest priority.

* **Answer:**
1. Default `values.yaml` inside the chart (lowest)
2. Parent chart's `values.yaml` (if using sub-charts)
3. Values files passed with `-f / --values` (if multiple `-f` flags are used, the **rightmost** file wins)
4. Inline overrides passed with `--set` (**highest** priority)



### Q25. What is the difference between `helm template`, `helm install --dry-run --debug`, and `helm lint`?

* **Answer:**
* **`helm lint`:** Checks chart syntax, metadata, and best practices locally.
* **`helm template`:** Renders Go templates into final Kubernetes YAML locally—does **not** require a running cluster.
* **`helm install --dry-run --debug`:** Renders templates *and* sends them to the Kubernetes API server for validation without actually creating resources.



### Q26. Why is `helm upgrade --install --atomic` recommended in CI/CD pipelines?

* **Answer:**
* **`--install`:** Makes the command idempotent (installs on first run, upgrades on subsequent runs).
* **`--atomic`:** Automatically rolls back the release to the previous healthy revision if the upgrade fails or Pods fail to become ready before `--timeout` expires.



### Q27. How does `helm rollback <release> <revision>` work under the hood?

* **Answer:** It does **not** erase history. Rolling back from Revision `3` to Revision `1` actually creates a **new Revision `4`** containing the exact manifests and values from Revision `1`.

### Q28. What are Helm Hooks, and give a real-world use case?

* **Answer:** Helm Hooks allow you to run specific Kubernetes resources (typically `Jobs`) at key points in a release lifecycle (`pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`) using annotations like `"helm.sh/hook": pre-upgrade`.
* *Use case:* Running database schema migrations or checking external API connectivity **before** rolling out a new application version.

### Q29. Why doesn't a Pod restart automatically when you only change a ConfigMap inside a Helm chart?

* **Answer:** Because the Deployment's Pod template spec itself did not change, Kubernetes doesn't trigger a rolling update. The standard Helm solution is adding a checksum annotation to `spec.template.metadata.annotations`:
```yaml
checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}

```


Whenever the ConfigMap changes, the SHA-256 hash changes, forcing a clean rolling restart.

### Q30. What happens to PVCs when you run `helm uninstall <release>`?

* **Answer:** By default, many charts (especially databases like PostgreSQL/MySQL) protect data by **not deleting PVCs** during `helm uninstall` (or using the `"helm.sh/resource-policy": keep` annotation). Admins must manually delete orphaned PVCs if they truly want to wipe the data.



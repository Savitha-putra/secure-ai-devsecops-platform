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





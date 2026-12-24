Here is a complete, classroom-ready **Markdown Lab Guide** for **NodePort** and **LoadBalancer** Services in Killercoda, followed by both a **Command Cheat Sheet** and a **YAML Cheat Sheet** for your students.

---

# Kubernetes Hands-On Lab: NodePort & LoadBalancer Services

**Environment:** Killercoda (Kubernetes Playground)

**Target Audience:** Beginners / Freshers

**Goal:** Learn how to expose an internal Deployment outside the cluster using **NodePort** and **LoadBalancer** Services, and understand how Killercoda handles LoadBalancers differently from cloud clusters.

---

## Quick Concept Overview (For Students)

| Service Type | Accessible From | Port Range / IP | Best Used For |
| --- | --- | --- | --- |
| **ClusterIP** | Inside the cluster only | Internal virtual IP | Microservices, databases, backend APIs |
| **NodePort** | Outside the cluster via `<NodeIP>:<NodePort>` | `30000–32767` | Demos, bare-metal clusters, quick external testing |
| **LoadBalancer** | Outside the cluster via an external IP | Cloud/LB-assigned IP | Production apps on AWS (EKS), Azure (AKS), GCP (GKE) |

---

## Part 1: NodePort Service Hands-On

### Step 1: Create a Sample Deployment (`web-deploy.yaml`)

Deploy 2 replicas of NGINX so students can see the Service routing traffic to multiple Pods.

```bash
cat <<EOF > web-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
EOF

kubectl apply -f web-deploy.yaml
kubectl get pods -l app=web-app -o wide

```

---

### Step 2: Create the NodePort Service YAML (`nodeport-svc.yaml`)

```bash
cat <<EOF > nodeport-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web-app
  ports:
  - port: 80          # ClusterIP port (internal)
    targetPort: 80    # Container port (inside the Pod)
    nodePort: 30080   # External port on every Node (30000-32767)
EOF

```

### Line-by-Line Explanation (The 3 Ports)

* `port: 80`: The port other Pods inside the cluster use (`http://web-nodeport:80`).
* `targetPort: 80`: The port your container (`nginx`) is actually listening on.
* `nodePort: 30080`: The port opened on the Linux host/node IP so external users can reach it. *(If omitted, Kubernetes picks a random port between `30000–32767`.)*

---

### Step 3: Deploy & Verify the NodePort Service

```bash
kubectl apply -f nodeport-svc.yaml
kubectl get svc web-nodeport
kubectl get endpoints web-nodeport

```

**Expected Output:**

```text
NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
web-nodeport   NodePort   10.96.120.45    <none>        80:30080/TCP   5s

```

Notice `80:30080/TCP` — internal port `80` maps to external node port `30080`.

---

### Step 4: Test Access via Node IP + Port `30080`

Get the Node's internal IP and `curl` it on port `30080`:

```bash
kubectl get nodes -o wide
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
echo "Node IP: $NODE_IP"
curl -s http://$NODE_IP:30080 | head -n 5

```

**Expected Output:** You see the HTML header (`<!DOCTYPE html>`) of the NGINX welcome page.

> **Common Student Mistake:** Putting a `nodePort` outside the `30000–32767` range (like `8080` or `80`). Kubernetes will reject the YAML immediately.

---

## Part 2: LoadBalancer Service Hands-On

### Step 5: Create the LoadBalancer Service YAML (`lb-svc.yaml`)

```bash
cat <<EOF > lb-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
EOF

```

*(Note: A LoadBalancer automatically creates a ClusterIP and a NodePort underneath!)*

---

### Step 6: Deploy & Inspect in Killercoda

```bash
kubectl apply -f lb-svc.yaml
kubectl get svc web-lb

```

**Expected Output (in Killercoda):**

```text
NAME     TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
web-lb   LoadBalancer   10.96.210.18    <pending>     80:31245/TCP   6s

```

### Important Teaching Point: Why is `EXTERNAL-IP` `<pending>`?

* On **AWS (EKS)**, **Azure (AKS)**, or **GCP (GKE)**, the cloud controller automatically provisions a real cloud Load Balancer and replaces `<pending>` with a public IP.
* In **Killercoda** (and bare-metal clusters), there is no cloud provider built in, so `EXTERNAL-IP` stays `<pending>` unless you install something like **MetalLB**.
* **Good news for testing:** You can still reach it immediately via the auto-assigned NodePort shown in `PORT(S)` (e.g., `31245` above) OR using `kubectl port-forward`.

---

### Step 7: Test the LoadBalancer Service

**Option A — Test via its auto-assigned NodePort:**

```bash
LB_NODEPORT=$(kubectl get svc web-lb -o jsonpath='{.spec.ports[0].nodePort}')
curl -s http://$NODE_IP:$LB_NODEPORT | head -n 5

```

**Option B — Test via `kubectl port-forward` (works everywhere):**

```bash
kubectl port-forward svc/web-lb 8080:80

```

*(Open a second terminal tab and run `curl -s http://localhost:8080 | head -n 5`, then press `Ctrl + C` in the first tab to stop.)*

---

### Step 8: Cleanup

```bash
kubectl delete -f lb-svc.yaml nodeport-svc.yaml web-deploy.yaml
rm -f lb-svc.yaml nodeport-svc.yaml web-deploy.yaml

```

---

## Command Cheat Sheet (Kubernetes Services)

| Task | Command |
| --- | --- |
| **Apply a YAML file** | `kubectl apply -f <file.yaml>` |
| **List all Services** | `kubectl get svc` |
| **List Services in all namespaces** | `kubectl get svc -A` |
| **Describe a Service (events, selector, IPs)** | `kubectl describe svc <svc-name>` |
| **Check which Pod IPs are attached** | `kubectl get endpoints <svc-name>` |
| **Check Pod labels (to match selector)** | `kubectl get pods --show-labels` |
| **Get Node IP addresses** | `kubectl get nodes -o wide` |
| **Quickly expose a Deployment (NodePort)** | `kubectl expose deploy web-deploy --name=web-np --port=80 --target-port=80 --type=NodePort` |
| **Quickly expose a Deployment (LoadBalancer)** | `kubectl expose deploy web-deploy --name=web-lb --port=80 --target-port=80 --type=LoadBalancer` |
| **Forward local port to Service** | `kubectl port-forward svc/<svc-name> 8080:80` |
| **Delete a Service** | `kubectl delete svc <svc-name>` |
| **Generate YAML without creating** | `kubectl create svc nodeport my-svc --tcp=80:80 --dry-run=client -o yaml > svc.yaml` |

---

## YAML Cheat Sheet (Service Types Side-by-Side)

### 1. Minimal `ClusterIP` (Internal Only)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-clusterip
spec:
  type: ClusterIP       # Default (can be omitted)
  selector:
    app: web-app        # Must match Pod metadata.labels
  ports:
  - port: 80            # Service port
    targetPort: 80      # Container port

```

### 2. Minimal `NodePort` (Node IP + Port `30000–32767`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nodeport
spec:
  type: NodePort
  selector:
    app: web-app
  ports:
  - port: 80            # Internal Service port
    targetPort: 80      # Container port
    nodePort: 30080     # Optional: 30000-32767

```

### 3. Minimal `LoadBalancer` (Cloud / External IP)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
  - port: 80            # External & internal Service port
    targetPort: 80      # Container port

```

### Golden YAML Rules to Remember

1. `spec.selector` **must exactly match** the Pod's `metadata.labels` — if it doesn't, `kubectl get endpoints` will be `<none>`.
2. `targetPort` **must match** the port your application actually listens on inside the container.
3. Indentation is always **2 spaces** (never use Tabs).
4. `nodePort` is valid only between **`30000` and `32767`**.

Here is the complete guide formatted in clean, raw GitHub-flavored Markdown so you can copy and paste it directly into a README.md or course repository file:
markdown
# Kubernetes Core Concepts: Beginner Cheat Sheets & Reference Guide

A beginner-friendly guide covering **StatefulSets**, **ConfigMaps**, **Services**, and **Ingress**—including when and where to use them, industry standards, starter YAML manifests, and essential `kubectl` run/monitoring commands.

---

## Table of Contents
- [1. Kubernetes StatefulSets](#1-kubernetes-statefulsets)
- [2. Kubernetes ConfigMaps](#2-kubernetes-configmaps)
- [3. Kubernetes Services](#3-kubernetes-services)
- [4. Kubernetes Ingress](#4-kubernetes-ingress)

---

## 1. Kubernetes StatefulSets

### What is a StatefulSet?
A **StatefulSet** manages stateful applications that require **stable, unique network identities** and **persistent storage** that stays attached to a specific Pod even if it restarts or moves to another node.

* **Sticky Identities:** Pods are named sequentially (`web-0`, `web-1`, `web-2`) instead of random hashes.
* **Ordered Operations:** Pods start in order (`0 → 1 → 2`) and terminate/update in reverse order (`2 → 1 → 0`).
* **Dedicated Storage:** Each Pod gets its own dedicated PersistentVolumeClaim (PVC) that reattaches to that exact Pod ordinal upon reschedule.

### When & Where to Use It
* **Relational & NoSQL Databases:** PostgreSQL, MySQL, MongoDB, Cassandra.
* **Distributed Caches & Key-Value Stores:** Redis Cluster, etcd, Consul.
* **Message Brokers & Streaming:** Apache Kafka, RabbitMQ, ZooKeeper.

<p align="center">
  <img src="./images/statefulsethw.jpg" alt="Diagram" width="1000">
</p>

### Industry Standards & Best Practices
* **Pair with a Headless Service:** Always create a Service with `clusterIP: None` so each Pod gets a predictable DNS record (`web-0.nginx-headless.default.svc.cluster.local`).
* **Use `volumeClaimTemplates`:** Let Kubernetes dynamically provision a separate PersistentVolume per Pod rather than sharing one volume across replicas.
* **Retain PVCs on Delete:** Deleting a StatefulSet does **not** automatically delete its PVCs—this protects production database data from accidental deletion.
* **Set Resource Requests/Limits:** Prevent noisy neighbors from starving database memory and IOPS.

### Basic YAML (`web-sts.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
spec:
  clusterIP: None
  selector:
    app: web-sts
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx-headless"
  replicas: 2
  selector:
    matchLabels:
      app: web-sts
  template:
    metadata:
      labels:
        app: web-sts
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 250m
              memory: 256Mi
```
<p align="center">
  <img src="./images/statefulsets.jpg" alt="Diagram" width="1000">
</p>

### Run, Inspect & Monitor Commands

| Task | Command | What to Look For |
| :--- | :--- | :--- |
| **Apply YAML** | `kubectl apply -f web-sts.yaml` | Creates the Headless Service and StatefulSet. |
| **Check Status** | `kubectl get sts` | Verify `READY` matches `DESIRED` (`2/2`). |
| **Watch Ordered Startup** | `kubectl get pods -l app=web-sts -w` | Watch `web-0` become `Running` before `web-1` starts. |
| **Check Storage Claims** | `kubectl get pvc` | Verify each Pod has its own bound PVC (e.g., `data-web-0`, `data-web-1`). |
| **Inspect & Events** | `kubectl describe sts web` | View Pod ordinal status, volume templates, and events. |
| **Check Pod Logs** | `kubectl logs web-0` | Inspect logs of a specific replica by its sticky name. |

---

## 2. Kubernetes ConfigMaps

<p align="center">
  <img src="./images/configmap.jpg" alt="Diagram" width="1000">
</p>

### What is a ConfigMap?
A **ConfigMap** is an API object used to store **non-confidential configuration data in key-value pairs**, separating environment-specific settings from your container image.

* **Build Once, Run Anywhere:** Use the exact same Docker image across Dev, Staging, and Production by swapping ConfigMaps.
* **Flexible Consumption:** Inject values into Pods as **environment variables**, **command-line arguments**, or **mounted configuration files**.

### When & Where to Use It
* **Application Flags & URLs:** `APP_ENV=production`, `LOG_LEVEL=debug`, `API_BASE_URL=http://backend-svc`.
* **Full Configuration Files:** Mounting `nginx.conf`, `application.properties`, `config.json`, or `prometheus.yml` inside a container.
* **Feature Toggles:** Enabling/disabling app features without rebuilding code.

### Industry Standards & Best Practices
* **Never Store Secrets:** Never put passwords, tokens, or TLS keys in ConfigMaps (they are stored unencrypted in etcd)—use Kubernetes **Secrets** or an external secret manager instead.
* **Keep Size Under 1 MiB:** ConfigMaps are capped at `1 MiB` and stored in etcd; large files slow down cluster control plane operations.
* **Use `immutable: true`:** Lock production ConfigMaps (`immutable: true`) to prevent accidental edits and reduce API server watch load.
* **Volume Mounts Auto-Update:** ConfigMaps mounted as volumes update automatically after ~1 minute, whereas environment variables require a Pod restart (`kubectl rollout restart`).

### Basic YAML (`app-config.yaml`)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  nginx.conf: |
    server {
      listen 80;
      location / {
        return 200 'Configured via ConfigMap!';
      }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: config-demo-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo Env=$APP_ENV Level=$LOG_LEVEL; cat /etc/config/nginx.conf; sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
  volumes:
    - name: config-vol
      configMap:
        name: app-config
```

### Run, Inspect & Monitor Commands

<p align="center">
  <img src="./images/configmaphw.jpg" alt="Diagram" width="1000">
</p>

| Task | Command | What to Look For |
| :--- | :--- | :--- |
| **Apply YAML** | `kubectl apply -f app-config.yaml` | Creates the ConfigMap and demo Pod. |
| **Create Imperatively** | `kubectl create cm quick-cm --from-literal=MODE=fast` | Quickly creates a ConfigMap from CLI flags or `--from-file`. |
| **List ConfigMaps** | `kubectl get cm` | Shows all ConfigMaps and how many `DATA` keys each holds. |
| **Inspect Keys & Values** | `kubectl describe cm app-config` | Displays all stored keys and file contents clearly. |
| **View Raw YAML** | `kubectl get cm app-config -o yaml` | Exports the full manifest for auditing or backup. |
| **Verify Inside Pod** | `kubectl logs config-demo-pod` | Confirms the container received the injected env vars and file. |

---

## 3. Kubernetes Services

### What is a Service?
A **Service** provides a **stable virtual IP address, DNS name, and load balancer** in front of a dynamic group of Pods.

<p align="center">
  <img src="./images/services.jpg" alt="Diagram" width="1000">
</p>

* **Solves Ephemeral Pod IPs:** Pods die and get new IPs constantly; a Service gives clients one permanent endpoint (`web-svc.default.svc.cluster.local`).
* **Label-Based Routing:** Services continuously watch Pods matching their `selector` labels and forward traffic only to healthy, ready Pods.

<p align="center">
  <img src="./images/serviceshw.jpg" alt="Diagram" width="1000">
</p>

### When & Where to Use Each Service Type
* **`ClusterIP` (Default):** Internal cluster-only communication (e.g., Frontend talking to Backend API or Redis).
* **`NodePort`:** Exposes the app on a static port (`30000–32767`) on every node's IP—best for local labs (`minikube`/`kind`) or quick debugging.
* **`LoadBalancer`:** Provisions an external cloud load balancer (AWS NLB/ALB, GCP LB, Azure LB) with a public IP for external traffic.
* **`ExternalName`:** Maps a Kubernetes Service name to an external DNS hostname (e.g., an external managed RDS database).

### Industry Standards & Best Practices
* **Always Define `readinessProbe`:** Without a readiness probe, a Service sends traffic to newly booted Pods before the app is ready, causing `502`/`503` errors.
* **Default to `ClusterIP`:** Keep microservices internal with `ClusterIP` and expose HTTP/HTTPS apps publicly through a single **Ingress** instead of creating dozens of expensive cloud `LoadBalancer` services.
* **Match Selector Labels Carefully:** If `Endpoints` is `<none>`, your Service's `spec.selector` does not match your Pod's `metadata.labels`.

### Basic YAML (`web-svc.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80         # Port exposed by the Service
      targetPort: 8080 # Port the container listens on
```

clusterip

<p align="center">
  <img src="./images/clusterip.png" alt="Diagram" width="1000">
</p>

<p align="center">
  <img src="./images/clusterip1.png" alt="Diagram" width="1000">
</p>

clusterip service

<p align="center">
  <img src="./images/clusterip2.jpeg" alt="Diagram" width="1000">
</p>

Nodeport

<p align="center">
  <img src="./images/nodeport.png" alt="Diagram" width="1000">
</p>


Loadbalancer service
<p align="center">
  <img src="./images/loadbalancer.png" alt="Diagram" width="1000">
</p>

### Run, Inspect & Monitor Commands

| Task | Command | What to Look For |
| :--- | :--- | :--- |
| **Apply YAML** | `kubectl apply -f web-svc.yaml` | Creates the Service and assigns a ClusterIP. |
| **List Services** | `kubectl get svc` | Check `TYPE`, `CLUSTER-IP`, `EXTERNAL-IP`, and `PORT(S)`. |
| **Check Backend Pods** | `kubectl get endpoints web-svc` | **Critical check:** Verify Pod IPs are listed (not `<none>`). |
| **Inspect Details** | `kubectl describe svc web-svc` | Shows selector labels, target ports, and active endpoints. |
| **Test Locally** | `kubectl port-forward svc/web-svc 8080:80` | Forwards local port `8080` to the Service for browser testing. |

---

## 4. Kubernetes Ingress

### What is an Ingress?
An **Ingress** is a **Layer-7 (HTTP/HTTPS) smart traffic router** that exposes multiple internal Services under a single external IP address using domain names and URL paths.

* **Two Parts Required:** You need an **Ingress Controller** (the reverse proxy engine like NGINX, Traefik, or AWS ALB running in the cluster) plus **Ingress Resources** (the YAML routing rules you write).
* **Cost & SSL Efficiency:** Instead of paying for 10 separate Cloud LoadBalancers, 1 Ingress routes all external web traffic and handles HTTPS certificates in one place.

### When & Where to Use It
* **Path-Based Routing:** Route `https://example.com` to `api-svc` and `https://example.com` to `shop-svc`.
Use code with caution.
• Host-Based (Virtual Host) Routing: Route https://example.com and https://example.com to different backend Services.
• SSL/TLS Termination: Decrypt HTTPS traffic at the edge using TLS certificates so backend Pods only handle plain HTTP.

Industry Standards & Best Practices

• Automate TLS with cert-manager: Pair Ingress with cert-manager and Let's Encrypt to automatically issue and renew HTTPS certificates.
• Always Set ingressClassName: Explicitly define ingressClassName: nginx (or alb, traefik) so clusters with multiple controllers know which one owns the rule.
• Harden with Annotations: Configure rate limiting, request body size limits (proxy-body-size), and HTTP-to-HTTPS redirects via Ingress annotations or policy objects.
• Layer-7 Only: Ingress only supports HTTP/HTTPS—for raw TCP/UDP (like databases or SSH), use a LoadBalancer Service instead.

Basic YAML (app-ingress.yaml)

yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: myapp.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 8080
Use code with caution.

Run, Inspect & Monitor Commands


Task	Command	What to Look For
Apply YAML	kubectl apply -f app-ingress.yaml	Registers the HTTP routing rules with the Ingress Controller.
Check Ingress IP	kubectl get ingress	Verify CLASS, HOSTS, and ADDRESS (external IP assigned).
Inspect Routing Rules	kubectl describe ingress app-ingress	Check Rules, Backends (ensure Pod IPs show up), and Events.
Check Controller Health	kubectl get pods -n ingress-nginx	Ensure the Ingress Controller Pod itself is Running.
Monitor Traffic Logs	kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx --tail=50	View live HTTP access logs, 404/502 errors, and routing hits.

Run, Inspect & Monitor CommandsExport to Sheets

<FollowUp>
If you want, I can:

* Add **image links** (`![StatefulSet Cheat Sheet](./images/statefulset.png)`) into this Markdown so you can drop the 4 generated PNGs straight into an `images/` folder in your GitHub repo
* Create a **single end-to-end Minikube lab `README.md`** where your students deploy a ConfigMap, StatefulSet, Service, and Ingress together in one project
</FollowUp>


# 5-Minute Minikube End-to-End Lab: ConfigMap → StatefulSet → Service → Ingress

This hands-on lab connects four core Kubernetes building blocks into a single working HTTP request flow:

`[External User]` ➔ **`Ingress`** (`shop.local`) ➔ **`ClusterIP Service`** (`web-svc`) ➔ **`StatefulSet Pods`** (`web-0`, `web-1`) ⬅ **`ConfigMap`** (`welcome-page-cm`)

---

## Prerequisites
* [Minikube](https://k8s.io) installed
* `kubectl` CLI installed
* `curl` available in your terminal

---

## Step 1: Start Minikube & Enable the Ingress Addon (60 seconds)

Start an isolated Minikube profile and enable the built-in NGINX Ingress Controller:

```bash
minikube start -p k8s-core-lab
minikube addons enable ingress -p k8s-core-lab
```

Wait until the Ingress Controller pod is running before proceeding:

```bash
kubectl get pods -n ingress-nginx
```

---

## Step 2: Deploy the All-in-One Stack (`full-stack-lab.yaml`) (90 seconds)

Apply a single manifest containing:
1. **ConfigMap (`welcome-page-cm`)**: Stores a custom `index.html` page.
2. **StatefulSet (`web`)**: Runs 2 ordered replicas (`web-0`, `web-1`) mounting the ConfigMap as `/usr/share/nginx/html`.
3. **Service (`web-svc`)**: Exposes the StatefulSet pods internally on port `80` via `ClusterIP`.
4. **Ingress (`web-ingress`)**: Routes external HTTP traffic for `shop.local/` to `web-svc`.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: welcome-page-cm
data:
  index.html: |
    <h1>Hello from Kubernetes!</h1>
    <p>Served via: Ingress -> ClusterIP Service -> StatefulSet Pod -> ConfigMap</p>
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "web-svc"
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
          image: nginx:1.25-alpine
          ports:
            - containerPort: 80
          volumeMounts:
            - name: html-vol
              mountPath: /usr/share/nginx/html
      volumes:
        - name: html-vol
          configMap:
            name: welcome-page-cm
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: shop.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
EOF
```

---

## Step 3: Verify Every Link in the Chain (90 seconds)

Run each verification command to confirm that every resource is healthy and connected:

```bash
# 1. Verify the ConfigMap exists
kubectl get cm welcome-page-cm

# 2. Verify StatefulSet ordered Pods (web-0, web-1) are Running
kubectl get pods -l app=web-app -o wide

# 3. Verify the Service discovered both Pod IPs as Endpoints
kubectl get endpoints web-svc

# 4. Verify the Ingress received an ADDRESS (IP)
kubectl get ingress web-ingress
```

---

## Step 4: Test Live Traffic & Live ConfigMap Updates (60 seconds)

### 1. Send an HTTP Request Through the Ingress Controller
Use `curl` with a custom `Host` header pointing to your Minikube IP:

```bash
curl -H "Host: shop.local" http://\$(minikube ip -p k8s-core-lab)
```

*(Note: If you are running Docker Desktop driver on macOS or Windows where the Minikube IP isn't directly routable from your host, run `minikube tunnel -p k8s-core-lab` in a separate terminal and query `curl -H "Host: shop.local" http://127.0.0.1` instead.)*

### 2. Live Demo: Update Website Content Without Rebuilding an Image
Patch the ConfigMap directly and watch NGINX serve the updated HTML once `kubelet` syncs the mounted volume (~60 seconds):

```bash
kubectl patch cm welcome-page-cm -p '{"data":{"index.html":"<h1>Updated Live via ConfigMap!</h1>"}}'
```

Wait ~60 seconds, then re-run the `curl` command:

```bash
curl -H "Host: shop.local" http://\$(minikube ip -p k8s-core-lab)
```

---

## Step 5: Cleanup

Delete the lab cluster when finished:

```bash
minikube delete -p k8s-core-lab
```

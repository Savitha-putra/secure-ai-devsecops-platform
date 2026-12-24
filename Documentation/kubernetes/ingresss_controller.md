```markdown
# Kubernetes Ingress: Complete Guide & Killercoda Hands-On Lab

## What is Kubernetes Ingress?

**Ingress** is a Kubernetes API object that manages **external HTTP and HTTPS access (Layer 7)** to internal Services (`ClusterIP`). Think of it as the **smart receptionist** at the front door of your cluster: instead of giving every microservice its own public IP/Load Balancer, users hit **one single entry point**, and Ingress routes traffic based on the **domain name (host)** or **URL path**.

> **Important Rule for Students:** An `Ingress` YAML alone does **nothing** unless an **Ingress Controller** (like NGINX, Traefik, HAProxy, or Envoy) is installed inside the cluster to read those rules and actually route the traffic.

---

## Why & Where Is Ingress Used?

* **Why it's used:** Creating a separate cloud `LoadBalancer` for every microservice gets expensive fast and wastes public IPs. Ingress lets you expose **dozens of services through a single Load Balancer IP** while centralising SSL/TLS certificates.
* **Where it's used:**
  * **Microservices architectures:** `myapp.com/web` -> Frontend, `myapp.com/api` -> Backend, `myapp.com/shop` -> Store.
  * **Multi-domain hosting (Virtual Hosting):** `app1.company.com` and `app2.company.com` sharing one cluster IP.
  * **SSL/TLS Termination:** Managing HTTPS certificates in one place instead of inside every container.
  * **Production web apps:** E-commerce, SaaS dashboards, REST APIs, and internal tools.

---

## Pros & Cons of Ingress

| Pros | Cons |
| :--- | :--- |
| **Saves Cloud Cost:** One Load Balancer IP instead of one per Service. | **Requires a Controller:** You must install and maintain an Ingress Controller separately. |
| **Layer 7 Routing:** Supports host-based (`a.com`, `b.com`) and path-based (`/api`, `/web`) rules. | **HTTP/HTTPS Only:** Standard Ingress does not natively handle raw TCP/UDP (like databases/SSH) without controller-specific workarounds. |
| **Centralised TLS:** Easy HTTPS termination with tools like `cert-manager`. | **Annotation Sprawl:** Advanced features (rewrites, rate limiting, CORS) depend on vendor-specific annotations. |
| **Keeps Backends Private:** All app Services stay safely as `ClusterIP`. | **Being Succeeded by Gateway API:** Newer setups are gradually adopting Kubernetes **Gateway API** for more standardised, role-oriented routing. |

---

## Hands-On Killercoda Demo (Step-by-Step from Scratch)

**Goal:** Install the **NGINX Ingress Controller**, deploy two simple apps (`app1` and `app2`) behind `ClusterIP` Services, and route `/app1` and `/app2` through a **single Ingress**.

### Step 1: Install the NGINX Ingress Controller

Killercoda's default Kubernetes playground does not come with an Ingress Controller pre-installed. Deploy the bare-metal manifest:

```bash
kubectl apply -f [https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/baremetal/deploy.yaml](https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.0/deploy/static/provider/baremetal/deploy.yaml)
```

Wait until the controller Pod is `Running` and `1/1 Ready`:

```bash
kubectl get pods -n ingress-nginx -w
```
*(Press `Ctrl + C` once `ingress-nginx-controller-...` shows `1/1 Running`.)*

---

### Step 2: Deploy Two Sample Apps (`app1` and `app2`)

We will use `hashicorp/http-echo` so students can clearly see which app responds:

```bash
cat <<EOF> apps.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
      - name: app1
        image: hashicorp/http-echo
        args:
        - "-text=Hello from APP 1 (Frontend)"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app1-svc
spec:
  type: ClusterIP
  selector:
    app: app1
  ports:
  - port: 80
    targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app2-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app2
  template:
    metadata:
      labels:
        app: app2
    spec:
      containers:
      - name: app2
        image: hashicorp/http-echo
        args:
        - "-text=Hello from APP 2 (Backend API)"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app2-svc
spec:
  type: ClusterIP
  selector:
    app: app2
  ports:
  - port: 80
    targetPort: 5678
EOF

kubectl apply -f apps.yaml
kubectl get pods,svc
```

---

### Step 3: Create the Ingress Resource (`my-ingress.yaml`)

This tells the NGINX Ingress Controller to route `/app1` to `app1-svc` and `/app2` to `app2-svc`.

```bash
cat <<EOF> my-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /app1
        pathType: Prefix
        backend:
          service:
            name: app1-svc
            port:
              number: 80
      - path: /app2
        pathType: Prefix
        backend:
          service:
            name: app2-svc
            port:
              number: 80
EOF

kubectl apply -f my-ingress.yaml
```

### Verify the Ingress
```bash
kubectl get ingress
kubectl describe ingress demo-ingress
```

---

### Step 4: Test Both Paths Through the Single Ingress Controller

Find the NodePort assigned to the `ingress-nginx-controller` Service:

```bash
INGRESS_PORT=$(kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}')
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

echo "Testing Ingress at http://$NODE_IP:$INGRESS_PORT"
curl http://$NODE_IP:$INGRESS_PORT/app1
curl http://$NODE_IP:$INGRESS_PORT/app2
```

**Expected Output:**
```text
Hello from APP 1 (Frontend)
Hello from APP 2 (Backend API)
```

> **Common Student Mistake:** Forgetting `ingressClassName: nginx` in the YAML. Without it, the Ingress Controller may ignore the rule and return a `404 Not Found`.

---

### Step 5: Cleanup

```bash
kubectl delete -f my-ingress.yaml -f apps.yaml
rm -f my-ingress.yaml apps.yaml
```

---

## Ingress Command Cheat Sheet

| Task | Command |
| :--- | :--- |
| **List all Ingresses** | `kubectl get ingress` (or `kubectl get ing`) |
| **List Ingresses across all namespaces** | `kubectl get ing -A` |
| **Inspect rules, host, backends & events** | `kubectl describe ing <ingress-name>` |
| **Check available IngressClasses** | `kubectl get ingressclass` |
| **Check Ingress Controller Pods** | `kubectl get pods -n ingress-nginx` |
| **View Ingress Controller logs (debugging)** | `kubectl logs -n ingress-nginx deploy/ingress-nginx-controller` |
| **Check Controller Service & NodePort** | `kubectl get svc -n ingress-nginx` |
| **Generate starter Ingress YAML (dry-run)** | `kubectl create ingress demo --rule="myapp.com/app1=app1-svc:80" --class=nginx --dry-run=client -o yaml > ing.yaml` |
| **Delete an Ingress** | `kubectl delete ing <ingress-name>` |

---

## Ingress YAML Cheat Sheet

### 1. Path-Based Routing (`/app1`, `/app2`)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /app1
        pathType: Prefix          # Prefix | Exact | ImplementationSpecific
        backend:
          service:
            name: app1-svc
            port:
              number: 80
      - path: /app2
        pathType: Prefix
        backend:
          service:
            name: app2-svc
            port:
              number: 80
```

### 2. Host-Based Routing (`web.myapp.com` vs `api.myapp.com`) + TLS
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-tls-ingress
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - web.myapp.com
    - api.myapp.com
    secretName: myapp-tls-secret   # Secret containing tls.crt & tls.key
  rules:
  - host: web.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
```

### Key YAML Fields to Remember
* `apiVersion`: Always `networking.k8s.io/v1` in modern Kubernetes.
* `ingressClassName`: Links the Ingress to your controller (e.g., `nginx`, `alb`, `traefik`).
* `pathType`: Usually `Prefix` (matches `/app1` and `/app1/anything`) or `Exact` (matches only `/app1`).
* `backend.service.name`: Must match an existing **Service name** (not a Pod or Deployment name).

```

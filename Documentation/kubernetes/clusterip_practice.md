Here is a complete, classroom-ready **ClusterIP** guide in the same Markdown format you can copy straight into your notes or run live in a **KillerCoda** Kubernetes playground.

### Before you start (Core concept to tell students)

A **ClusterIP** Service is the **default** Service type in Kubernetes. It gives a group of Pods a **single, stable virtual IP address and DNS name** that is reachable **only from inside the cluster**.

* **Why Pods aren't enough:** Pod IPs are ephemeral—if a Pod crashes or gets replaced, it gets a brand-new IP.
* **How ClusterIP helps:** Frontends and microservices talk to `backend-svc` (the ClusterIP Service) instead of chasing individual Pod IPs. Kubernetes automatically load-balances traffic across all matching healthy Pods.

---

## 1. Example YAML (`clusterip-demo.yaml`)

Save this as `clusterip-demo.yaml`. It creates:

1. A **Deployment** (`backend-deploy`) with 3 Nginx replicas—each customized to print its own Pod name/IP so students can visually see load balancing in action.
2. A **ClusterIP Service** (`backend-svc`) that selects those Pods using `app: backend`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deploy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
          lifecycle:
            postStart:
              exec:
                command:
                  - /bin/sh
                  - -c
                  - echo "Handled by Pod $(hostname) ($(hostname -i))" > /usr/share/nginx/html/index.html
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP   # Default type (can even be omitted)
  selector:
    app: backend    # Must match the Pod template labels!
  ports:
    - protocol: TCP
      port: 80        # Port exposed by the Service
      targetPort: 80  # Port the container listens on

```

Apply it:

```bash
kubectl apply -f clusterip-demo.yaml

```

---

## 2. What to show students (with commands)

### A. Verify Pods, Service & Endpoints

Show how Kubernetes automatically connects the Service to the 3 Pod IPs via the label selector.

```bash
# 1. Check the 3 Pods and their individual IPs
kubectl get pods -l app=backend -o wide

# 2. Check the ClusterIP Service
kubectl get svc backend-svc

# 3. Check the Endpoints (or EndpointSlices) automatically populated by Kubernetes
kubectl get endpoints backend-svc
kubectl describe svc backend-svc

```

* **Point out:** The `Endpoints` list matches the exact 3 Pod IPs from `kubectl get pods -o wide`. Note that `ClusterIP` has no `EXTERNAL-IP`—it is strictly internal.

### B. Prove Internal Load Balancing & DNS Resolution

Launch a temporary `busybox` pod inside the cluster and hit the Service name multiple times:

```bash
kubectl run client-test --image=busybox:1.36 --rm -it --restart=Never -- sh

```

Inside the `client-test` shell, run:

```sh
# 1. Resolve the Service name (returns the single virtual ClusterIP)
nslookup backend-svc

# 2. Hit the Service 6 times to watch traffic balance across different Pods
for i in 1 2 3 4 5 6; do wget -qO- http://backend-svc; done
exit

```

* **Point out:** Every request hits the **exact same DNS name (`backend-svc`)**, yet the responses rotate across different Pod hostnames and IPs.
* **Cross-namespace note:** If a Pod is in another namespace, it reaches this Service using the FQDN: `backend-svc.default.svc.cluster.local`.

### C. Prove the Virtual IP is NOT reachable outside the cluster

Try curling the ClusterIP directly from the KillerCoda host terminal (outside the cluster network):

```bash
CLUSTER_IP=$(kubectl get svc backend-svc -o jsonpath='{.spec.clusterIP}')
curl --connect-timeout 3 http://$CLUSTER_IP

```

* **Point out:** It times out or fails to connect (depending on the lab environment's routing), demonstrating that `ClusterIP` is meant for internal **Pod-to-Pod** / microservice communication.

### D. Prove Self-Healing (Pod dies, Service stays the same)

Delete one of the backend Pods and check the Service endpoints again:

```bash
# Grab one Pod name and delete it
POD_TO_DELETE=$(kubectl get pods -l app=backend -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $POD_TO_DELETE

# Watch Endpoints automatically update with the NEW Pod IP
kubectl get endpoints backend-svc
kubectl get svc backend-svc

```

* **Point out:** The Pod IP changed, **but `backend-svc`'s ClusterIP and DNS name never changed**.

### E. Bonus: Creating a ClusterIP imperatively (Quick CLI way)

Great for CKA/CKAD exam prep:

```bash
kubectl expose deployment backend-deploy --name=backend-cli-svc --port=80 --target-port=80 --type=ClusterIP
kubectl get svc backend-cli-svc

```

---

## 3. Clean up

```bash
kubectl delete -f clusterip-demo.yaml
kubectl delete svc backend-cli-svc

```

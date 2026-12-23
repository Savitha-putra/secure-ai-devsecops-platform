Here is a complete, classroom-ready guide you can copy directly into your notes or run live in a **KillerCoda** Kubernetes playground.

### Before you start (KillerCoda tip)

In KillerCoda, check which StorageClass is available as the default so your `volumeClaimTemplates` don't get stuck in `Pending`:

```bash
kubectl get storageclass

```

*(If none is marked `(default)`, you may need to remove `volumeClaimTemplates` or match the `storageClassName` shown in the output.)*

---

## 1. Example YAML (`statefulset-demo.yaml`)

Save this as `statefulset-demo.yaml`. It creates two things:

1. A **Headless Service** (`clusterIP: None`) for stable DNS names.
2. A **StatefulSet** running 3 Nginx pods with their own persistent volume.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
  labels:
    app: nginx
spec:
  ports:
    - port: 80
      name: web
  clusterIP: None # Makes this a Headless Service
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx-headless"
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:alpine
          ports:
            - containerPort: 80
              name: web
          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi

```

Apply it:

```bash
kubectl apply -f statefulset-demo.yaml

```

---

## 2. What to show students (with commands)

### A. Ordered creation & predictable pod names

Unlike a Deployment (random hashes, created in parallel), a StatefulSet creates pods strictly one-by-one: `web-0`, then `web-1`, then `web-2`.

```bash
# Watch pods come up sequentially (Ctrl+C to stop)
kubectl get pods -l app=nginx -w

```

* **Point out:** `web-1` only starts after `web-0` is `Running` and `Ready`.

### B. Dedicated Persistent Storage (PVCs)

Every pod gets its own PersistentVolumeClaim (PVC) named `<volumeClaimTemplate-name>-<statefulset-name>-<ordinal>`.

```bash
kubectl get pvc

```

* **Point out:** You will see `www-web-0`, `www-web-1`, and `www-web-2`. They do not share a single volume.

### C. Unique data per pod & survival after deletion

Write each pod's own hostname into its `index.html`, then delete `web-0` to prove the data and identity survive.

```bash
# Write unique content into each pod's persistent volume
for i in 0 1 2; do
  kubectl exec web-$i -- sh -c "echo 'Hello from pod web-$i' > /usr/share/nginx/html/index.html"
done

# Delete web-0
kubectl delete pod web-0

# Verify it comes back with the EXACT same name and data
kubectl get pods -l app=nginx
kubectl exec web-0 -- cat /usr/share/nginx/html/index.html

```

* **Point out:** With a Deployment, deleting a pod gives you a new random name and wipes container-local changes. Here, `web-0` returns as `web-0` and reattaches to `www-web-0`.

### D. Stable Network Identity (Headless DNS)

Each pod gets a permanent DNS record following the pattern:
`<pod-name>.<headless-service-name>.<namespace>.svc.cluster.local`

Spin up a temporary pod to test DNS resolution and curl individual pods:

```bash
kubectl run dns-test --image=busybox:1.36 --rm -it --restart=Never -- sh

```

Inside the `dns-test` shell, run:

```sh
nslookup web-0.nginx-headless
nslookup web-1.nginx-headless
wget -qO- http://web-0.nginx-headless
wget -qO- http://web-2.nginx-headless
exit

```

* **Point out:** Even if a pod restarts and gets a new Pod IP, `web-0.nginx-headless` automatically resolves to the new IP.

### E. Ordered Scaling (Up & Down)

Scaling up adds `web-3`; scaling down removes the highest ordinal (`web-3`, then `web-2`) first.

```bash
# Scale down to 2
kubectl scale sts web --replicas=2
kubectl get pods -l app=nginx -w

```

Then check the PVCs:

```bash
kubectl get pvc

```

* **Point out (crucial production lesson):** `web-2` is terminated, **but `www-web-2` PVC is NOT deleted**. Kubernetes protects your data by default when scaling down a StatefulSet.

---

## 3. Clean up

```bash
kubectl delete -f statefulset-demo.yaml
# Delete PVCs separately (since StatefulSet deletion doesn't remove them)
kubectl delete pvc -l app=nginx

```

Here is a complete, classroom-ready **ConfigMap** guide in the same Markdown format you can copy straight into your notes or run live in a **KillerCoda** Kubernetes playground.

### Before you start (Core concept to tell students)

A **ConfigMap** lets you separate **non-confidential configuration** (app settings, feature flags, config files) from your container image. That way, you can use the exact same image in `dev`, `staging`, and `prod` just by swapping the ConfigMap—without rebuilding the image.

*(Never store passwords, API keys, or tokens in a ConfigMap—use a **Secret** for those.)*

---

## 1. Example YAML (`configmap-demo.yaml`)

Save this as `configmap-demo.yaml`. It creates:

1. A **ConfigMap** with simple key-value pairs (`APP_ENV`, `APP_COLOR`) **and** a full configuration file (`app.properties`).
2. A **Pod** that consumes the ConfigMap in **all three ways**: single environment variable, all keys as environment variables, and a mounted file volume.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # 1. Simple key-value pairs
  APP_ENV: "production"
  APP_COLOR: "blue"
  LOG_LEVEL: "info"
  # 2. Multi-line configuration file
  app.properties: |
    server.port=8080
    theme=dark
    feature.beta=true
---
apiVersion: v1
kind: Pod
metadata:
  name: config-demo-pod
  labels:
    app: config-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      # Method A: Inject a SINGLE key as an environment variable
      env:
        - name: MY_ENVIRONMENT
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
      # Method B: Inject ALL keys as environment variables at once
      envFrom:
        - configMapRef:
            name: app-config
      # Method C: Mount ConfigMap as files inside a directory
      volumeMounts:
        - name: config-volume
          mountPath: /etc/app-config
          readOnly: true
  volumes:
    - name: config-volume
      configMap:
        name: app-config

```

Apply it:

```bash
kubectl apply -f configmap-demo.yaml

```

---

## 2. What to show students (with commands)

### A. Inspect the ConfigMap

Show students how Kubernetes stores the data in plain text.

```bash
kubectl get configmap
kubectl describe configmap app-config

```

* **Point out:** Notice that `APP_ENV`, `APP_COLOR`, and `app.properties` are all visible in plain text—which is why sensitive data does not belong here.

### B. Verify Environment Variables (Methods A & B)

Exec into the pod to see the injected environment variables.

```bash
kubectl exec config-demo-pod -- env | grep -E "MY_ENVIRONMENT|APP_|LOG_LEVEL"

```

* **Point out:**
* `MY_ENVIRONMENT=production` came from `valueFrom.configMapKeyRef` (Method A — useful when you want to rename a key).
* `APP_ENV`, `APP_COLOR`, and `LOG_LEVEL` came automatically from `envFrom` (Method B — useful for loading many keys quickly).



### C. Verify Mounted Files (Method C)

Show how every key in the ConfigMap becomes a **file** inside `/etc/app-config`.

```bash
# List the files created from the ConfigMap
kubectl exec config-demo-pod -- ls -l /etc/app-config

# Read the contents of app.properties
kubectl exec config-demo-pod -- cat /etc/app-config/app.properties

# Read a simple key mounted as a file
kubectl exec config-demo-pod -- cat /etc/app-config/APP_COLOR

```

* **Point out:** Each key in `data:` becomes a filename, and its value becomes the file's content.

### D. The "Aha!" Moment: Live Updates (Volume vs. Env Var)

This is a classic interview and production lesson. Edit the ConfigMap while the pod is running, then compare the environment variable vs. the mounted file.

```bash
# Update APP_COLOR from "blue" to "green"
kubectl patch configmap app-config -p '{"data":{"APP_COLOR":"green"}}'

# Wait ~30-60 seconds for kubelet to sync volumes, then check both:
kubectl exec config-demo-pod -- printenv APP_COLOR
kubectl exec config-demo-pod -- cat /etc/app-config/APP_COLOR

```

* **Point out:**
* `printenv APP_COLOR` **still prints `blue`** — environment variables are only read when the container starts. You must restart/recreate the pod to see changes.
* `cat /etc/app-config/APP_COLOR` **updates to `green` automatically** (usually within ~60 seconds) without restarting the pod! *(Note: this auto-update only works when mounted as a directory volume, not when using `subPath`.)*



### E. Bonus: Creating ConfigMaps imperatively (Quick CLI way)

Show students how to create a ConfigMap quickly during labs or exams without writing YAML:

```bash
# From literal values
kubectl create configmap quick-cm --from-literal=DB_HOST=mysql-0 --from-literal=DB_PORT=3306

# From an existing file
echo "mode=fast" > settings.conf
kubectl create configmap file-cm --from-file=settings.conf

kubectl get cm

```

---

## 3. Clean up

```bash
kubectl delete -f configmap-demo.yaml
kubectl delete cm quick-cm file-cm
rm -f settings.conf

```

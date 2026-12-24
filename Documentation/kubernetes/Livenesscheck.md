Here is a complete, classroom-ready **Markdown Lab Guide** formatted specifically for Killercoda. You can copy-paste this directly into your GitHub repo or Obsidian notes for your students.

---

# Kubernetes Hands-On Lab: Health Probes (Liveness, Readiness & Startup)

**Environment:** Killercoda (Kubernetes Playground)

**Target Audience:** Beginners / Freshers

**Goal:** Understand how Kubernetes monitors container health, routes traffic safely, and handles slow-starting applications using **Liveness**, **Readiness**, and **Startup** probes.

---

## Quick Concept Overview (For Students)

Before running commands, think of a **restaurant** analogy:

* **Startup Probe:** *"Is the kitchen even unlocked and turned on yet?"* (Runs first. Pauses the other two checks until it passes.)
* **Liveness Probe:** *"Is the chef still conscious?"* (If it fails, Kubernetes **restarts the container**.)
* **Readiness Probe:** *"Is the chef ready to take customer orders?"* (If it fails, Kubernetes **removes the Pod from Service traffic**, without restarting it.)

---

## Step 13: Create the Liveness Probe YAML (`live.yaml`)

Create a Pod named `live-app` running NGINX with an HTTP Liveness Probe checking port `80`.

```bash
cat <<EOF > live.yaml
apiVersion: v1
kind: Pod
metadata:
  name: live-app
spec:
  containers:
  - name: nginx-container
    image: nginx:alpine
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 3
EOF

```

### Verify the file

```bash
cat live.yaml

```

### Line-by-Line Explanation

* `httpGet`: Tells kubelet to send an HTTP `GET` request to the container's IP. Any status code `200–399` means **healthy**.
* `path: /`: Checks the default NGINX homepage (`/usr/share/nginx/html/index.html`).
* `port: 80`: Must match the port the app is listening on (`containerPort: 80`).
* `initialDelaySeconds: 5`: Wait 5 seconds after container start before running the first check.
* `periodSeconds: 5`: How often (interval) to run the probe.
* `timeoutSeconds: 2`: How long to wait for a response before marking that single attempt as failed.
* `failureThreshold: 3`: After 3 consecutive failures, restart the container.

> **Common Student Mistake:** Pointing `path` to a non-existent route (like `/healthz` on default NGINX). That returns `404 Not Found` and causes an infinite restart loop.

---

## Step 14: Deploy the Liveness Probe

Apply the manifest to the cluster:

```bash
kubectl apply -f live.yaml

```

Inspect the Pod status and events:

```bash
kubectl describe pod live-app

```

**What to explain to students:**

Look at the `Conditions` and `Events` sections. Even though the container is `Running`, kubelet is actively polling `http://:<pod-ip>:80/` every 5 seconds in the background.

> **Common Student Mistake:** Setting `initialDelaySeconds` too low for heavy runtimes (like Java/Spring Boot apps that take 30–60 seconds to boot). If it's too short, Kubernetes kills the app before it even finishes starting.

---

## Step 15: Verify Probe Execution

Filter the `describe` output to confirm the exact probe limits configured on the container:

```bash
kubectl describe pod live-app | grep -A 3 "Liveness"

```

**Expected Output:**

```text
    Liveness:       http-get http://:80/ delay=5s timeout=2s period=5s #success=1 #failure=3

```

> **Common Student Mistake:** Confusing `timeoutSeconds` with `periodSeconds`.
> * `periodSeconds` = **how often** the check runs (interval).
> * `timeoutSeconds` = **how long to wait** for the app to answer before timing out.
> 
> 

---

## Step 16: Trigger a Liveness Failure & Watch Self-Healing

We will delete `index.html` inside the running container so NGINX returns `403`/`404` on `/`.

```bash
kubectl exec -it live-app -- rm /usr/share/nginx/html/index.html

```

Now watch the Pod in real time (press `Ctrl + C` to stop watching after you see the restart):

```bash
kubectl get pods live-app -w

```

Check the events to confirm Kubernetes killed and restarted the container:

```bash
kubectl describe pod live-app | grep -A 10 "Events:"

```

**What students should observe:**

1. After 3 failed checks (~15 seconds), the `RESTARTS` column increments from `0` to `1`.
2. Because the container restarts from the fresh image, `index.html` is **automatically back** and the Pod becomes healthy again!

> **Common Student Mistake:** Assuming the **Pod** is destroyed and recreated with a new name/IP. A Liveness probe **only restarts the container inside the same Pod**—the Pod name and UID stay the same.

---

## Step 17: Write the Readiness Probe YAML (`ready.yaml`)

Now we create a Pod named `ready-app` that checks for a `/ready` endpoint on port `80`. Because `/ready` does not exist yet in the default NGINX image, this Pod will start in a **Not Ready (`0/1`)** state.

```bash
cat <<EOF > ready.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ready-app
  labels:
    app: web
spec:
  containers:
  - name: nginx-container
    image: nginx:alpine
    ports:
    - containerPort: 80
    readinessProbe:
      httpGet:
        path: /ready
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 5
      failureThreshold: 1
EOF

```

Verify the file:

```bash
cat ready.yaml

```

> **Common Student Mistake:** Using the wrong port value in `readinessProbe` (for example, `8080` when NGINX listens on `80`). That causes a `Connection refused` error forever.

---

## Step 18: Deploy the Readiness Probe & Observe Traffic Gating

Apply the manifest:

```bash
kubectl apply -f ready.yaml

```

Wait ~5 seconds and check the Pod status:

```bash
kubectl get pods ready-app

```

**Expected Output:**

```text
NAME        READY   STATUS    RESTARTS   AGE
ready-app   0/1     Running   0          10s

```

**What to highlight to students:**

* `STATUS` is `Running` (the container is alive and **not restarting**—`RESTARTS` stays `0`).
* `READY` is `0/1`. If a Kubernetes `Service` targets `app: web`, it will **not** send any traffic to `ready-app` until this becomes `1/1`.

> **Common Student Mistake:** Not defining the actual backend check script/endpoint in the application, causing Pods to stay stuck at `0/1` indefinitely while the developer wonders why the Service isn't routing traffic.

---

## Step 19: Simulate App Readiness

Manually create the `/ready` file inside the NGINX web root so the HTTP probe gets a `200 OK`:

```bash
kubectl exec -it ready-app -- sh -c 'echo "I am ready!" > /usr/share/nginx/html/ready'

```

Watch the Pod shift from `0/1` to `1/1`:

```bash
kubectl get pods ready-app -w

```

**Expected Output:**

```text
NAME        READY   STATUS    RESTARTS   AGE
ready-app   1/1     Running   0          35s

```

*(Press `Ctrl + C` to exit watch mode.)*

> **Common Student Mistake:** Running `echo ... >` or write commands on a **read-only filesystem** (for example, when `readOnlyRootFilesystem: true` or a read-only ConfigMap/Secret volume mount is used). Default NGINX in Killercoda allows writes to `/usr/share/nginx/html`, which is why this demo works cleanly.

---

## Step 20: Add a Startup Probe YAML (`startup.yaml`)

Use a **Startup Probe** for slow-starting applications (e.g., legacy Java apps, ML model loaders). Here, we configure it with generous retries (`30 × 5s = 150 seconds` max boot time) alongside Liveness and Readiness probes.

```bash
cat <<EOF > startup.yaml
apiVersion: v1
kind: Pod
metadata:
  name: startup-app
spec:
  containers:
  - name: nginx-container
    image: nginx:alpine
    ports:
    - containerPort: 80
    startupProbe:
      httpGet:
        path: /
        port: 80
      failureThreshold: 30
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
      failureThreshold: 3
    readinessProbe:
      httpGet:
        path: /
        port: 80
      periodSeconds: 5
      failureThreshold: 2
EOF

```

Verify and deploy:

```bash
cat startup.yaml
kubectl apply -f startup.yaml
kubectl describe pod startup-app | grep -E "Startup|Liveness|Readiness"

```

### Key Math to Teach Students

```text
Max Startup Time = failureThreshold × periodSeconds
                 = 30 × 5s = 150 seconds (2.5 minutes)

```

> **Common Student Mistake:** Forgetting that the **Startup Probe pauses both Liveness and Readiness probes** until it succeeds once. Students often panic when they don't see Liveness/Readiness events immediately during boot—that's actually the Startup Probe doing its job!

---

## Comparison Cheat Sheet (For Revision)

| Probe Type | Question It Answers | Action on Failure | Runs When? |
| --- | --- | --- | --- |
| **Startup** | Has the app finished booting? | Restarts the container | First (pauses Liveness & Readiness) |
| **Liveness** | Is the app still alive / not deadlocked? | Restarts the container | After Startup succeeds |
| **Readiness** | Can the app handle user traffic right now? | Removes Pod from Service endpoints (No restart) | After Startup succeeds |

---

## Cleanup Commands

Run these after the class finishes the lab:

```bash
kubectl delete -f live.yaml ready.yaml startup.yaml
rm -f live.yaml ready.yaml startup.yaml

```

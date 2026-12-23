 1. What is a Kubernetes Service? 🤔

  A Service is a stable address (a permanent phone number) that gives access to a group of Pods running your application.

  Even though Pods come and go (they crash, get replaced, scale up/down), the Service stays the same. So users, other apps, and tools can always reach your app using the
  same address.

  🏨  Real-World Analogy — The Hotel

  ┌────────────────────┬───────────────────────────────────────────────────────────────────────┐
  │ Kubernetes Concept │                             Hotel Analogy                             │
  ├────────────────────┼───────────────────────────────────────────────────────────────────────┤
  │ Pod                │ A specific hotel room (changes every time a guest leaves)             │
  ├────────────────────┼───────────────────────────────────────────────────────────────────────┤
  │ Service            │ The hotel's main phone number (always the same)                       │
  ├────────────────────┼───────────────────────────────────────────────────────────────────────┤
  │ Selector           │ "All rooms on floor 5" — used to find which rooms to forward calls to │
  ├────────────────────┼───────────────────────────────────────────────────────────────────────┤
  │ kube-proxy         │ The hotel reception desk that routes the call                         │
  └────────────────────┴───────────────────────────────────────────────────────────────────────┘

  A guest calls the hotel's main number ➜ Reception routes the call to any available room on floor 5 ➜ The guest doesn't need to know which specific room number they got.

  ---

  2. Why Do We Need Services? ❓

  The Problem — Pods Are Ephemeral (Temporary)

  Every Pod in Kubernetes gets its own IP address, but Pods are not permanent:

  - ❌  They can crash and be replaced
  - ❌  They can be scaled up (new Pods appear)
  - ❌  They can be scaled down (Pods disappear)
  - ❌  They can be migrated to another Node

  👉  This means the IP of a Pod today might be a different Pod tomorrow.

  🧪  Imagine This Without a Service

  Morning:    Your app is at Pod IP → 10.244.1.5
  Pod crashes.
  Afternoon:  A new Pod starts   → 10.244.3.9   ← different IP!
  Your users still try 10.244.1.5 → ❌  Connection refused

  ✅  With a Service

  Users always call → my-app-service.default.svc.cluster.local:80
  Service forwards to whichever healthy Pod exists RIGHT NOW

  The Service detects new Pods automatically and starts routing to them. Old dead Pods are removed from the list.

  ---

  3. What Does a Service Actually Do? ⚙️ 

  A Service performs 3 main jobs:

  1. 🛰️  Service Discovery — Keeps a list of healthy Pods (called Endpoints) always up to date.
  2. 🔀  Load Balancing — Splits traffic across all healthy Pods (round-robin by default).
  3. 🧹  Stable IP & DNS — Provides a permanent virtual IP + DNS name that never changes.

  ---

  4. How Does a Service Find Pods? (Labels + Selectors) 🧲

  A Service uses labels (on Pods) and selectors (on the Service) — the same idea as filtering by tag.

  Pod manifest — pod.yaml

  apiVersion: v1
  kind: Pod
  metadata:
    name: my-app-pod
    labels:
      app: my-app        # ← the label on the Pod
  spec:
    containers:
    - name: my-app
      image: nginx
      ports:
      - containerPort: 80

  Service manifest — service.yaml

  apiVersion: v1
  kind: Service
  metadata:
    name: my-app-service
  spec:
    selector:
      app: my-app        # ← the selector (must match the Pod label)
    ports:
    - port: 80           # Service port (what clients connect to)
      targetPort: 80     # Port inside the Pod where the app listens

  ▎ 💡  Golden Rule: Selector values must match label values exactly.

  ---

  5. The 3 Ports You Must Understand 🚪

  ┌────────────┬─────────────────────────────┬────────────────────────────────────────────────┐
  │ Port Name  │       Where It Lives        │                  Who Uses It                   │
  ├────────────┼─────────────────────────────┼────────────────────────────────────────────────┤
  │ port       │ On the Service              │ Other Pods / clients connecting to the Service │
  ├────────────┼─────────────────────────────┼────────────────────────────────────────────────┤
  │ targetPort │ On the Pod                  │ The Service forwards traffic to this port      │
  ├────────────┼─────────────────────────────┼────────────────────────────────────────────────┤
  │ nodePort   │ On the Node (NodePort only) │ External traffic from outside the cluster      │
  └────────────┴─────────────────────────────┴────────────────────────────────────────────────┘

  ▎ 💡  Beginner Tip: port and targetPort can be the same number — they often are in tutorials. They're separate so you can expose a Pod on port 8080 using a friendly
  ▎ Service port like 80.

  ---

  6. Service Types at a Glance 🗂️ 

  There are 5 Service types in Kubernetes. Each gets a deep-dive in upcoming sessions.

  ┌───────────────────────────────────────────┬─────────────────────────────────────────────┬─────────────────────────────────────────────────────────────┐
  │                   Type                    │               Reachable From                │                         Common Use                          │
  ├───────────────────────────────────────────┼─────────────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
  │ ClusterIP (default)                       │ Inside the cluster only                     │ Internal microservice-to-microservice communication         │
  ├───────────────────────────────────────────┼─────────────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
  │ NodePort                                  │ Outside the cluster via <NodeIP>:<NodePort> │ Dev/test, simple external access                            │
  ├───────────────────────────────────────────┼─────────────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
  │ LoadBalancer                              │ Outside via cloud load balancer             │ Production public-facing apps                               │
  ├───────────────────────────────────────────┼─────────────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
  │ ExternalName                              │ Inside the cluster                          │ Alias to an external service (e.g., a database outside K8s) │
  ├───────────────────────────────────────────┼─────────────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
  │ Headless (ClusterIP with clusterIP: None) │ Inside the cluster                          │ Pod-to-Pod direct access (e.g., StatefulSets)               │
  └───────────────────────────────────────────┴─────────────────────────────────────────────┴─────────────────────────────────────────────────────────────┘

  📅  Upcoming sessions: Each type gets its own deep-dive with hands-on labs and 5 industry examples.

  ---

  7. Hands-On Lab — Your First Service 🧪

  ▎ 🎯  Goal: Deploy 2 Nginx Pods, create a Service, and watch traffic flow to them.

  Prerequisites

  - A running Kubernetes cluster (minikube, kind, Docker Desktop, KillerCoda, or any cloud cluster)
  - kubectl installed and configured
  - Verify with:

  kubectl version --short
  kubectl get nodes

  👉  KillerCoda: https://killercoda.com/playgrounds/scenario-kubernetes

  ---

  Step 1 — Create a Deployment with 2 replicas

  Save this as deployment.yaml:

  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: hello-nginx
  spec:
    replicas: 2
    selector:
      matchLabels:
        app: hello
    template:
      metadata:
        labels:
          app: hello
      spec:
        containers:
        - name: nginx
          image: nginx:1.27
          ports:
          - containerPort: 80

  Apply it and check:

  kubectl apply -f deployment.yaml
  kubectl get pods -l app=hello

  Expected output (your Pod names will differ):

  NAME                          READY   STATUS    RESTARTS   AGE
  hello-nginx-7c5fb5f6f8-aaaaa   1/1     Running   0          10s
  hello-nginx-7c5fb5f6f8-bbbbb   1/1     Running   0          10s

  ---

  Step 2 — Create the Service

  Save this as service.yaml:

  apiVersion: v1
  kind: Service
  metadata:
    name: hello-service
  spec:
    type: ClusterIP          # ← default; we'll explore other types later
    selector:
      app: hello             # ← must match the Pod label
    ports:
    - port: 80
      targetPort: 80

  Apply it:

  kubectl apply -f service.yaml
  kubectl get service hello-service

  Expected output:

  NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
  hello-service   ClusterIP   10.96.123.45    <none>        80/TCP    8s

  ---

  Step 3 — See the Magic: Endpoints

  kubectl get endpoints hello-service

  Expected output:

  NAME            ENDPOINTS                       AGE
  hello-service   10.244.1.4:80,10.244.2.7:80     12s

  🎉  That's the Service's internal list of Pods! It found them automatically because the selector matched the label.

  ---

  Step 4 — Test Load Balancing

  kubectl run curl-test --image=radial/busyboxplus:curl -it --rm --restart=Never -- curl -s http://hello-service

  Run it 5 times — each request will likely hit a different Pod. That's load balancing in action!

  ▎ 💡  If radial/busyboxplus:curl is blocked, use nicolaka/netshoot or any curl-capable image available in your environment.

  ---

  Step 5 — Watch the Service Auto-Update

  # Scale up
  kubectl scale deployment hello-nginx --replicas=4
  kubectl get endpoints hello-service    # now 4 IPs!

  # Scale down
  kubectl scale deployment hello-nginx --replicas=1
  kubectl get endpoints hello-service    # now 1 IP!

  🔥  The Service automatically updated its Endpoints list — no restart needed.

  ---

  Step 6 — Cleanup

  kubectl delete -f deployment.yaml
  kubectl delete -f service.yaml

  ---

  8. Common Beginner Mistakes 🚧

  ┌─────────────────────────────────────────┬───────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────────┐
  │                 Mistake                 │                     What Happens                      │                               Fix                                │
  ├─────────────────────────────────────────┼───────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┤
  │ Selector value doesn't match labels     │ Service has no Endpoints; traffic fails               │ Run kubectl describe service <name> to see why                   │
  ├─────────────────────────────────────────┼───────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┤
  │ Wrong targetPort                        │ Service forwards to a port nothing is listening on    │ Confirm with kubectl get pod <pod> -o yaml and look at           │
  │                                         │                                                       │ containerPort                                                    │
  ├─────────────────────────────────────────┼───────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┤
  │ Forgot containerPort in Pod spec        │ Connection refused even though labels match           │ Always declare the port the app actually listens on              │
  ├─────────────────────────────────────────┼───────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────────┤
  │ Same name used for Deployment and       │ No functional problem, but easy to confuse in kubectl │ Use clear, distinct names                                        │
  │ Service                                 │  get                                                  │                                                                  │
  └─────────────────────────────────────────┴───────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────────┘

  ---

  9. Recap ✅

  - A Service is a stable network entry point for a group of Pods.
  - It solves the problem of Pods being temporary.
  - It performs service discovery, load balancing, and provides a stable IP / DNS.
  - It uses labels + selectors to find Pods.
  - There are 5 Service types — each is covered in upcoming sessions.

  ---

  10. Quick Quiz 📝

  Try to answer without scrolling back up:

  1. Why can't we just use Pod IPs directly in Kubernetes?
  2. What's the difference between port and targetPort?
  3. What command shows the list of Pods a Service is sending traffic to?
  4. If you change a Pod's label from app=hello to app=hello-v2, what happens to the Service?
  5. Which Service type is the default in Kubernetes?

  <details>
  <summary>🔎  Click to reveal answers</summary>

  1. Pods are ephemeral — their IPs change when they restart, get rescheduled, or scale.
  2. port lives on the Service; targetPort lives on the Pod where the app actually listens.
  3. kubectl get endpoints <service-name> (short form: kubectl get ep).
  4. The Service stops sending traffic to that Pod — it no longer matches the selector.
  5. ClusterIP is the default type.

  </details>

  ---

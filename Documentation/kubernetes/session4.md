# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 4 — Services, Ingress, and Configuration Management

### 1. Session Goal
- Expose application workloads internally and externally using Kubernetes Service types (`ClusterIP`, `NodePort`, `LoadBalancer`).
- Configure domain-based and path-based routing using an **Ingress Controller**.
- Decouple configuration from code using **ConfigMaps** and secure sensitive data using **Secrets**.
- Inject configurations and secrets into containers dynamically via environment variables and mounted file layers.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: Kubernetes Services Discovery, ConfigMaps vs. Secrets, and Ingress routing |
| 0:15–0:40 | Concept Demo: Exposing service endpoint pools, mapping DNS routes, and injection methods |
| 0:40–1:40 | Hands-on: 25 Tasks (ClusterIP, NodePort, Ingress, ConfigMaps, and Secrets) |
| 1:40–1:55 | Mini Project Review: Real-world microservice configuration and connection scenarios |
| 1:55–2:00 | Recap and Session 5 Preview (Persistent Storage, Autoscaling, and Helm) |

### 3. Industry Task
**Secure Configured Multi-Tier Microservice Deployment:**
"The backend engineering team has updated the service layer. You must deploy a multi-replica API that requires an API key (to be stored in a **Secret**) and a non-sensitive target backend URL (to be stored in a **ConfigMap**). Furthermore, you must expose this API internally via a `ClusterIP` service, map external traffic to it using an **Ingress Route** for domain routing, and verify secure endpoint injection."

### 4. Core Concepts
- **ClusterIP:** (Default) Exposes the Service on a cluster-internal IP. Makes the Service only reachable from within the cluster.
- **NodePort:** Exposes the Service on each Node's IP at a static port (30000-32767). Redirects traffic to the internal Service.
- **LoadBalancer:** Exposes the Service externally using a cloud provider's load balancer.
- **ConfigMap:** Stores non-confidential configuration data as key-value pairs that pods can consume.
- **Secret:** Stores confidential data (like passwords, keys, and tokens) encoded in Base64.
- **Ingress:** An API object that manages external access to the services in a cluster, typically HTTP/S, providing load balancing, SSL termination, and name-based virtual hosting.




  1. What is a Kubernetes Service? 🤔

  A Service is a stable address (a permanent phone number) that gives access to a group of
  Pods running your application.

  Even though Pods come and go (they crash, get replaced, scale up/down), the Service stays 
  the same. So users, other apps, and tools can always reach your app using the same address.

  🏨 Real-World Analogy: The Hotel

  ┌────────────────────┬─────────────────────────────────────────────────────────────────┐
  │ Kubernetes Concept │                          Hotel Analogy                          │
  ├────────────────────┼─────────────────────────────────────────────────────────────────┤
  │ Pod                │ A specific hotel room (changes every time a guest leaves)       │
  ├────────────────────┼─────────────────────────────────────────────────────────────────┤
  │ Service            │ The hotel's main phone number (always the same)                 │
  ├────────────────────┼─────────────────────────────────────────────────────────────────┤
  │ Selector           │ "All rooms on floor 5" — used to find which rooms to forward to │
  ├────────────────────┼─────────────────────────────────────────────────────────────────┤
  │ kube-proxy         │ The hotel reception desk that routes the call                   │
  └────────────────────┴─────────────────────────────────────────────────────────────────┘

  A guest calls the hotel's number ➜ Reception routes the call to any available room on floor
  5 ➜ The guest doesn't need to know which room number they got.

  ---

  2. Why Do We Need Services? ❓

  The Problem: Pods Are Ephemeral (Temporary)

  Every Pod in Kubernetes gets its own IP address, but Pods are not permanent:
  - They can crash and be replaced
  - They can be scaled up (new Pods appear)
  - They can be scaled down (Pods disappear)
  - They can be migrated to another Node

  👉  This means the IP of a Pod today might be a different Pod tomorrow.

  🧪  Try to Imagine This Without a Service

  Morning:   Your app is at Pod IP → 10.244.1.5
  Pod crashes.
  Afternoon: A new Pod starts  → 10.244.3.9  ← different IP!
  Your users still try 10.244.1.5 → ❌ Connection refused

  ✅ With a Service

  Users always call → my-app-service.default.svc.cluster.local:80
  Service → forwards to whichever healthy Pod exists RIGHT NOW

  The Service detects new Pods automatically and starts routing to them. Old dead Pods are
  removed from the list.

  ---

  3. What Does a Service Actually Do? ⚙️ 

  A Service does 3 main jobs:

  1. 🛰️  Service Discovery — Keeps a list of healthy Pods (called Endpoints) always up to date
  2. 🔀 Load Balancing  — Splits traffic across all healthy Pods (round-robin by default)
  3. 🧹 Stable IP & DNS — Gives a permanent virtual IP + DNS name that never changes

  ---

  4. How Does a Service Know Which Pods to Forward To? 🧲

  A Service uses labels and selectors — same idea as filtering by tag.

  # These Pods have the label: app=my-app
  apiVersion: v1
  kind: Pod
  metadata:
    name: my-app-pod
    labels:
      app: my-app        # ← the label
  spec:
    containers:
    - name: my-app
      image: nginx

  # This Service says: "Send traffic to any Pod that has label app=my-app"
  apiVersion: v1
  kind: Service
  metadata:
    name: my-app-service
  spec:
    selector:
      app: my-app        # ← the selector (matches the label)
    ports:
    - port: 80           # Service port (what clients connect to)
      targetPort: 8080   # Port inside the Pod where the app listens

  📌  Golden Rule: Selector values must match label values exactly.

  ---

  5. The 3 Ports You Must Understand 🚪

  ┌────────────┬────────────────────────────────┬────────────────────────────────────────┐
  │ Port Name  │         Where It Lives         │              Who Uses It               │
  ├────────────┼────────────────────────────────┼────────────────────────────────────────┤
  │ port       │ On the Service                 │ Other Pods / clients connecting to the │
  │            │                                │  Service                               │
  ├────────────┼────────────────────────────────┼────────────────────────────────────────┤
  │ targetPort │ On the Pod                     │ The Service forwards traffic to this   │
  │            │                                │ port                                   │
  ├────────────┼────────────────────────────────┼────────────────────────────────────────┤
  │ nodePort   │ On the Node (only for NodePort │ External traffic from outside the      │
  │            │  type)                         │ cluster                                │
  └────────────┴────────────────────────────────┴────────────────────────────────────────┘

  ▎ 💡  Beginner Tip: port and targetPort can be the same number — they often are in
  ▎ tutorials. They're separate so you can expose a Pod on port 8080 using a friendly Service
  ▎ port like 80.

  ---

  6. Service Types at a Glance 🗂️ 

  There are 4 types of Services in Kubernetes. We'll deep-dive each in upcoming sessions.

  ┌────────────────────┬──────────────────────────┬─────────────────────────────────────┐
  │        Type        │      Reachable From      │             Common Use              │
  ├────────────────────┼──────────────────────────┼─────────────────────────────────────┤
  │ ClusterIP          │                          │ Internal                            │
  │ (default)          │ Inside the cluster only  │ microservice-to-microservice        │
  │                    │                          │ communication                       │
  ├────────────────────┼──────────────────────────┼─────────────────────────────────────┤
  │ NodePort           │ Outside the cluster, via │ Dev/test, simple external access    │
  │                    │  <NodeIP>:<NodePort>     │                                     │
  ├────────────────────┼──────────────────────────┼─────────────────────────────────────┤
  │ LoadBalancer       │ Outside, via cloud load  │ Production public-facing apps       │
  │                    │ balancer                 │                                     │
  ├────────────────────┼──────────────────────────┼─────────────────────────────────────┤
  │ ExternalName       │ Inside the cluster       │ Alias to an external service (e.g., │
  │                    │                          │  a database outside K8s)            │
  ├────────────────────┼──────────────────────────┼─────────────────────────────────────┤
  │ Headless           │                          │ Pod-to-Pod direct access (e.g.,     │
  │ (ClusterIP with    │ Inside the cluster       │ StatefulSets)                       │
  │ clusterIP: None)   │                          │                                     │
  └────────────────────┴──────────────────────────┴─────────────────────────────────────┘

  📅  Upcoming sessions: Each type gets its own deep-dive with hands-on labs and 5 industry
  examples.

  ---

  7. Your First Hands-On Lab 🧪

  ▎ Goal: Deploy 2 Pods running Nginx, create a Service, and watch traffic flow to them.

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

  Apply it:

  kubectl apply -f deployment.yaml
  kubectl get pods -l app=hello

  You'll see 2 Pods like hello-nginx-xxxx-yyyy.

  Step 2 — Create the Service

  Save this as service.yaml:

  apiVersion: v1
  kind: Service
  metadata:
    name: hello-service
  spec:
    type: ClusterIP           # ← default; we'll explore others later
    selector:
      app: hello              # ← must match the Pod label
    ports:
    - port: 80
      targetPort: 80

  Apply it:

  kubectl apply -f service.yaml
  kubectl get service hello-service

  Step 3 — See the Magic: Endpoints

  kubectl get endpoints hello-service

  You'll see something like:

  NAME            ENDPOINTS                       AGE
  hello-service   10.244.1.4:80,10.244.2.7:80      10s

  🎉  That's the Service's internal list of Pods! It found them automatically because of the
  label match.

  Step 4 — Test Load Balancing

  # Run a temporary curl Pod inside the cluster
  kubectl run curl-test --image=radial/busyboxplus:curl -it --rm --restart=Never -- curl -s
  http://hello-service

  Run it 5 times — each time you'll likely hit a different Pod. That's load balancing in
  action!

  Step 5 — Watch the Service Auto-Update

  # Scale up
  kubectl scale deployment hello-nginx --replicas=4
  kubectl get endpoints hello-service   # now 4 IPs!

  # Scale down
  kubectl scale deployment hello-nginx --replicas=1
  kubectl get endpoints hello-service   # now 1 IP!

  🔥  The Service automatically updated its Endpoints list — no restart needed.

  Step 6 — Cleanup

  kubectl delete -f deployment.yaml
  kubectl delete -f service.yaml

  ---

  8. Common Beginner Mistakes 🚧

  ┌──────────────────────────┬──────────────────────────┬────────────────────────────────┐
  │         Mistake          │       What Happens       │              Fix               │
  ├──────────────────────────┼──────────────────────────┼────────────────────────────────┤
  │ Selector value doesn't   │ Service has no           │ Run kubectl describe service   │
  │ match labels             │ Endpoints; traffic fails │ <name> to see why              │
  ├──────────────────────────┼──────────────────────────┼────────────────────────────────┤
  │                          │ Service forwards to a    │ Confirm with kubectl get pod   │
  │ Wrong targetPort         │ port nothing is          │ -o yaml and look at            │
  │                          │ listening on             │ containerPort                  │
  ├──────────────────────────┼──────────────────────────┼────────────────────────────────┤
  │ Forgot containerPort in  │ Connection refused even  │ Always declare the port the    │
  │ Pod spec                 │ though labels match      │ app actually listens on        │
  ├──────────────────────────┼──────────────────────────┼────────────────────────────────┤
  │ Used the same name for   │ No problem, but easy to  │ Use clear names                │
  │ Deployment and Service   │ confuse in kubectl get   │                                │
  └──────────────────────────┴──────────────────────────┴────────────────────────────────┘

  ---

  9. Recap — What You Learned ✅

  - A Service is a stable network entry point for a group of Pods.
  - It solves the problem of Pods being temporary.
  - It does service discovery, load balancing, and provides a stable IP/DNS.
  - It uses labels + selectors to find Pods.
  - There are 4 Service types (we'll cover each in next sessions).

  ---

  10. Quick Quiz — Test Yourself 📝

  Try to answer without scrolling back up:

  1. Why can't we just use Pod IPs directly in Kubernetes?
  2. What's the difference between port and targetPort?
  3. What command shows the list of Pods a Service is sending traffic to?
  4. If you change a Pod's label from app=hello to app=hello-v2, what happens to the Service?
  5. Which Service type is the default in Kubernetes?

  <details>
  <summary>Click to reveal answers</summary>

  1. Pods are ephemeral — their IPs change when they restart, get rescheduled, or scale.
  2. port is on the Service; targetPort is on the Pod where the app actually listens.
  3. kubectl get endpoints <service-name> (or kubectl get ep).
  4. The Service stops sending traffic to that Pod — it no longer matches the selector.
  5. ClusterIP is the default type.

  </details>
---

### 5. 25 Killercoda / Minikube Hands-On Tasks
*Target Platform: [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes) or Local Minikube*

| # | Task Name | Prerequisites | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake / Failure Point |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Create Sandbox Namespace | Cluster active | `kubectl create namespace config-sandbox` | Sandbox workspace created | `kubectl get ns` | Working in the wrong namespace |
| 2 | Create ClusterIP Service | Workload running | `kubectl create service clusterip test-service --tcp=80:80 -n config-sandbox` | Internal-only Service initialized | `kubectl get svc -n config-sandbox` | Port ordering syntax confusion |
| 3 | Expose Deployment via NodePort | Running deployment | `kubectl expose deployment web --type=NodePort --port=80 --target-port=80 --name=web-np -n config-sandbox` | NodePort service created | `kubectl get svc web-np -n config-sandbox` | Assigning a nodePort manually outside range |
| 4 | Dry-Run Ingress Manifest | Cluster active | `kubectl create ingress my-routes --rule="app.local/=web-np:80" --dry-run=client -o yaml > ingress.yaml` | Saves template locally | `cat ingress.yaml` | Typo in rule route mapping syntax |
| 5 | Apply Ingress Manifest | `ingress.yaml` created | `kubectl apply -f ingress.yaml -n config-sandbox` | Routing rules configured | `kubectl get ingress -n config-sandbox` | Missing/Disabled Ingress Controller in cluster |
| 6 | Create Literal ConfigMap | Cluster active | `kubectl create configmap app-config --from-literal=DB_HOST=db.local --from-literal=LOG_LEVEL=debug -n config-sandbox` | ConfigMap with key-values generated | `kubectl get cm app-config -o yaml -n config-sandbox` | Duplicate keys inside identical ConfigMap specs |
| 7 | Create Secret from Literal | Cluster active | `kubectl create secret generic app-secret --from-literal=API_KEY=supersecretkey -n config-sandbox` | General secure Secret object created | `kubectl get secret app-secret -o yaml -n config-sandbox` | Plaintext values displayed in terminal (Base64 only) |
| 8 | View Decoded Secret | Secret running | `kubectl get secret app-secret -n config-sandbox -o jsonpath='{.data.API_KEY}' \| base64 --decode` | Decoded value displayed as `"supersecretkey"` | Command verifies token | Incorrect JSONPath formatting query |
| 9 | Write Env Injection YAML | CM & Secret created | Create `pod-env.yaml` injecting variables from ConfigMap and Secret | YAML Pod manifest generated | `cat pod-env.yaml` | Typing wrong key mapping references in spec |
| 10 | Deploy Env Injected Pod | `pod-env.yaml` created | `kubectl apply -f pod-env.yaml -n config-sandbox` | Container pod executes injection | `kubectl get pods -n config-sandbox` | Pod crash due to non-existent CM/Secret references |
| 11 | Verify Injected Config Env | Pod running | `kubectl exec -it env-pod -n config-sandbox -- env \| grep -E "DB_HOST\|API_KEY"` | Outputs values correctly | Verified values | Expecting variables before container runs |
| 12 | Volume Mount ConfigMap | Cluster active | Create `pod-cm-vol.yaml` mounting CM `app-config` as file | YAML Pod spec generated | `cat pod-cm-vol.yaml` | Mounting over directory with existing system files |
| 13 | Deploy Config Volume Pod | Spec created | `kubectl apply -f pod-cm-vol.yaml -n config-sandbox` | File mount pod initialized | `kubectl get pods -n config-sandbox` | Mount path permissions blockages |
| 14 | Verify Mounted CM file | Pod running | `kubectl exec -it cm-vol-pod -n config-sandbox -- cat /config/DB_HOST` | Displays `"db.local"` | Verified outputs | Looking in wrong mount directories |
| 15 | Expose via Service LoadBalancer| Minikube | `kubectl expose deployment web --type=LoadBalancer --port=80 --name=web-lb -n config-sandbox` | Configures external LB endpoint | `kubectl get svc web-lb -n config-sandbox` | Forgetting to run `minikube tunnel` on local setups |
| 16 | Edit ConfigMap dynamically | ConfigMap active | `kubectl edit configmap app-config -n config-sandbox` | Command opens default editor | Config updates immediately | Messing up indentation during edit sessions |
| 17 | Auto-Reload Mounted CM Check| Mount pod running | `kubectl exec -it cm-vol-pod -n config-sandbox -- sleep 10 && cat /config/DB_HOST` | File contents reflect the dynamic CM change | Change verified | Env variables do NOT reload automatically, but volumes do! |
| 18 | Secret File Volume Mounting | Cluster active | Create `pod-sec-vol.yaml` mounting `app-secret` to path | Manifest structured | `cat pod-sec-vol.yaml` | Mismatched secret metadata names |
| 19 | Deploy Secret Volume Pod | YAML generated | `kubectl apply -f pod-sec-vol.yaml -n config-sandbox` | Secure file mount active | `kubectl get pods -n config-sandbox` | Non-existent mount references |
| 20 | Verify Secure Files | Pod running | `kubectl exec -it sec-vol-pod -n config-sandbox -- cat /sec/API_KEY` | Displays decrypted `"supersecretkey"` | Plain text value verified | Secret directories not restricted |
| 21 | Describe Ingress Rules | Ingress applied | `kubectl describe ingress my-routes -n config-sandbox` | Prints rules, backends, and endpoints | Rules validated | Empty backend services returned |
| 22 | Create ConfigMap from File | Local test files | `echo "PORT=8080" > config.env && kubectl create configmap file-config --from-file=config.env -n config-sandbox` | Generates ConfigMap from local file | `kubectl get cm file-config -o yaml -n config-sandbox` | Passing wrong directory paths |
| 23 | Extract Endpoint IP details | Services running | `kubectl get endpoints test-service -n config-sandbox` | Shows associated backends | Endpoints mapped | Pods missing matching labels (null arrays returned) |
| 24 | Create Multi-Port Service | Local specs | Create `svc-multi.yaml` exposing dual ports (80/443) | Saves configuration specification | `kubectl apply -f svc-multi.yaml -n config-sandbox` | Duplicate port configurations |
| 25 | Config Sandbox Cleanup | Cluster active | `kubectl delete namespace config-sandbox` | Erases sandbox environments | `kubectl get ns` | Removing essential system workspaces |

---

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Session 4: Services, Ingress, and Configuration Management)

These home mini-projects are designed to master service discovery, declarative application configurations, external traffic routing via Ingress controllers, and secure secret injection. Students will build and commit these projects to a dedicated GitHub repository (`kubernetes-routing-config-portfolio`).

---

### Part B1: Projects 1–12 (Kubernetes Services & Ingress)

#### 1. The ClusterIP Service Connector
* **One-Line Summary:** Deploy an internal Python backend and expose it securely to a frontend application using a `ClusterIP` service.
* **DevOps Value:** Master internal service discovery and container-to-container routing using internal DNS.
* **Stack Used:** Python, Nginx, ClusterIP Service.
* **Deliverable:** `01-backend-service.yaml` on GitHub.
* **GitHub Repo Structure:** `/01-clusterip-link/service.yaml`
* **Screenshot/Demo Idea:** Curl execution log showing successful connection using the internal Service hostname.
* **LinkedIn Post Caption:**
```text
🌐 Decoupling Microservices! Today I designed and deployed an internal backend service in Kubernetes exposed securely via ClusterIP. Service discovery and internal DNS in action! #Kubernetes #Microservices #Networking #DevOps
```

#### 2. The NodePort External Gateway
* **One-Line Summary:** Expose a web deployment on a static port across all cluster worker nodes using a `NodePort` service.
* **DevOps Value:** Understanding direct node ingress routes, host-to-container port mapping, and development exposing patterns.
* **Stack Used:** Httpd, NodePort Service.
* **Deliverable:** `02-nodeport.yaml`.
* **GitHub Repo Structure:** `/02-nodeport-gateway/manifest.yaml`
* **Screenshot/Demo Idea:** Browser screenshot showing the Apache welcome page via `localhost:30080`.
* **LinkedIn Post Caption:**
```text
🔌 Exposing workloads externally using NodePort! Mapped internal Apache deployments to port 30080 across all active cluster nodes. Fast, declarative web hosting! #Kubernetes #Containers #PortMapping #LearnDevOps
```

#### 3. The Path-Based Ingress Router
* **One-Line Summary:** Deploy a single Ingress resource that routes traffic to `/api` and `/web` endpoints using different backend services.
* **DevOps Value:** Mastering multi-tier routing architecture, Layer 7 load balancing, and single-IP gateways.
* **Stack Used:** Ingress Controller, Nginx, Alpine.
* **Deliverable:** `03-ingress-routes.yaml`.
* **GitHub Repo Structure:** `/03-ingress-paths/ingress.yaml`
* **Screenshot/Demo Idea:** Curl logs showcasing differing server responses based on URL paths.
* **LinkedIn Post Caption:**
```text
🧭 Path-based routing with Ingress! Successfully mapped an enterprise Layer 7 API gateway to route traffic across distinct frontend and backend services using a single IP. #CloudNative #K8s #SystemArchitecture #Ingress
```

#### 4. The Domain-Based Ingress Host
* **One-Line Summary:** Configure Ingress rules to route traffic dynamically to differing backends based on Host headers (`dev.company.com` vs `prod.company.com`).
* **DevOps Value:** Resolving multi-tenant ingress, subdomains, and staging environments.
* **Stack Used:** Ingress Controller, Ingress manifests.
* **Deliverable:** `04-ingress-domains.yaml`.
* **GitHub Repo Structure:** `/04-ingress-hosts/ingress.yaml`
* **Screenshot/Demo Idea:** Screenshot of locally spoofed `/etc/hosts` resolves displaying sub-domain routing.
* **LinkedIn Post Caption:**
```text
🌍 Multi-tenant routing solved! Configured sub-domain rules inside Ingress to route staging and production requests using unique host header specifications. #PlatformEngineering #Cloud #SystemDesign
```

#### 5. The LoadBalancer Service Bridge
* **One-Line Summary:** Expose a deployment using a `LoadBalancer` service type and tunnel traffic through local Minikube gateway profiles.
* **DevOps Value:** Simulating cloud platform integrations, external cloud load balancers, and network load balancing patterns.
* **Stack Used:** Minikube, LoadBalancer Service.
* **Deliverable:** `05-loadbalancer.yaml`.
* **GitHub Repo Structure:** `/05-loadbalancer-svc/manifest.yaml`
* **Screenshot/Demo Idea:** Terminal output display showing external IP resolution and successful connection.
* **LinkedIn Post Caption:**
```text
🌉 Simulation of Cloud Ingress! Exposed my containerized web app via a LoadBalancer service, tunneling local traffic using Minikube features. Ready for production! #CloudPlatform #AWS #K8s #NetworkEngineering
```

#### 6. Multi-Port Service Mapper
* **One-Line Summary:** Configure a service designed to map separate HTTP and HTTPS entry ports concurrently to identical app backends.
* **DevOps Value:** Multi-channel networking configurations and managing complex container service profiles.
* **Stack Used:** Nginx, Kubernetes Services.
* **Deliverable:** `06-multiport-svc.yaml`.
* **GitHub Repo Structure:** `/06-multiport/service.yaml`
* **Screenshot/Demo Idea:** Port list table displayed cleanly inside service resource details outputs.
* **LinkedIn Post Caption:**
```text
🚦 Configured a dual-channel service today! Created a single multi-port Service specification to route secure SSL and standard traffic to the same web application. #Networking #SysAdmin #Kubernetes
```

#### 7. The Endpoint Auditor
* **One-Line Summary:** Deploy a service without selectors and manually map endpoints directly to external third-party IPs.
* **DevOps Value:** Connecting Kubernetes workloads to legacy or external database backends safely.
* **Stack Used:** Kubernetes Endpoints.
* **Deliverable:** `07-endpoints.yaml` (Service and Endpoints manifests).
* **GitHub Repo Structure:** `/07-endpoints-manual/manifests.yaml`
* **Screenshot/Demo Idea:** `kubectl get endpoints` output displaying external target mappings.
* **LinkedIn Post Caption:**
```text
🔗 Linking K8s to legacy architecture! Configured a manual Endpoint resource to bridge cluster pods with external databases running outside the cluster. #HybridCloud #Migration #Integration #DevOps
```

#### 8. The Headless Service Discovery
* **One-Line Summary:** Create a "Headless" Service (`clusterIP: None`) and audit the returned direct pod IP allocations.
* **DevOps Value:** Mastering DNS mapping configurations, stateful pod discovery, and clustering mechanisms.
* **Stack Used:** CoreDNS, Headless Service.
* **Deliverable:** `08-headless-svc.yaml`.
* **GitHub Repo Structure:** `/08-headless/service.yaml`
* **Screenshot/Demo Idea:** `nslookup` output returning multiple pod IPs instead of a single service VIP.
* **LinkedIn Post Caption:**
```text
🤯 Demystified Headless Services! Created a ClusterIP: None headless setup to fetch individual pod IPs directly. Essential for stateful clustered databases! #SystemDesign #Cassandra #Kafka #Kubernetes
```

#### 9. Custom NodePort Allocation Guard
* **One-Line Summary:** Build and run a Service where a specific, custom port within the 30000–32767 range is assigned dynamically.
* **DevOps Value:** Reserving predefined firewall ports and coordinating enterprise port allocations.
* **Stack Used:** NodePort configurations.
* **Deliverable:** `09-custom-nodeport.yaml`.
* **GitHub Repo Structure:** `/09-custom-node/service.yaml`
* **Screenshot/Demo Idea:** Port allocation validated using descriptions.
* **LinkedIn Post Caption:**
```text
🔐 Hardening port scopes! Configured explicit NodePort values inside K8s specs to comply with custom firewall rules and enterprise boundary standards. #NetworkSecurity #Infra #DevOps
```

#### 10. ExternalName DNS CNAME Aliasing
* **One-Line Summary:** Create an `ExternalName` service mapping an internal alias securely to an external domain name.
* **DevOps Value:** Abstracting external APIs, making domains switchable without redeploying code.
* **Stack Used:** ExternalName Service.
* **Deliverable:** `10-externalname.yaml`.
* **GitHub Repo Structure:** `/10-cname-alias/service.yaml`
* **Screenshot/Demo Idea:** Code displaying call abstractions to target domains.
* **LinkedIn Post Caption:**
```text
🧩 Domain abstraction is easy! Created an ExternalName service mapping internal app endpoints to external third-party cloud APIs. Cleaner code pipelines! #SoftwareEngineering #Automation #CloudArchitecture
```

#### 11. Custom Session Affinity Stickiness
* **One-Line Summary:** Set `sessionAffinity: ClientIP` inside a Service manifest to route a client's requests to the same pod.
* **DevOps Value:** Enabling sticky sessions for legacy stateful session applications.
* **Stack Used:** Service parameters.
* **Deliverable:** `11-sticky-session.yaml`.
* **GitHub Repo Structure:** `/11-session-affinity/service.yaml`
* **Screenshot/Demo Idea:** Trace output logs displaying requests continuously hitting a single pod.
* **LinkedIn Post Caption:**
```text
🍯 Mastered Sticky Sessions! Configured client IP session affinity to keep user sessions routed consistently to the same pod. Essential for stateful apps! #WebPerformance #SoftwareDesign #K8s
```

#### 12. ExternalTrafficPolicy Local Retention
* **One-Line Summary:** Deploy a NodePort service using `externalTrafficPolicy: Local` to preserve client source IP addresses.
* **DevOps Value:** Retaining client source IPs for analytics or compliance while reducing inter-node proxy hops.
* **Stack Used:** Service spec.
* **Deliverable:** `12-local-policy.yaml`.
* **GitHub Repo Structure:** `/12-traffic-policy/service.yaml`
* **Screenshot/Demo Idea:** Container logs displaying original client IP instead of node internal proxy IP.
* **LinkedIn Post Caption:**
```text
🛡️ Preserving Client source IPs! Configured the externalTrafficPolicy parameter to prevent SNAT masking. Better audit logs and security diagnostics! #CyberSecurity #Compliance #SRE #PlatformEngineering
```

---

### Part B2: Projects 13–25 (ConfigMaps, Secrets, & Configurations)

```
       ConfigMap (JSON/Files)             Secret (Base64 Tokens)
                 │                                  │
                 ▼                                  ▼
      +────────────────────────────────────────────────+
      |        Workload / Pod (API Service)            |
      |                                                |
      |   - Environment variables (runtime config)     |
      |   - File Mounts (JSON/API-keys)                |
      +────────────────────────────────────────────────+
```

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Declarative ConfigMap** | Deploy a ConfigMap containing application variables and mount them as environment vars. | Basic configurations injection. | ConfigMaps, Python | `13-configmap.yaml` committed to GitHub. |
| **14** | **Base64 Secret Generator**| Manually encode secrets and write a declarative `Secret` manifest. | Enterprise secrets security lifecycle. | Secrets, Base64 | `14-secret.yaml` manifest config. |
| **15** | **ConfigMap File Mounting** | Mount a multi-key ConfigMap as JSON/Configuration files on a container path. | Live config injection profiles. | YAML mounts | Config mount specifications. |
| **16** | **Secret Volume Injection** | Mount a Secure Secret as file layers and read permissions blocks inside container shell. | Zero-Trust security injection. | Volume mounts | Hardened file mounting pod. |
| **17** | **EnvFrom Bulk Injector** | Use `envFrom` to load every variable from a ConfigMap into a container in one block. | Streamlining configurations management. | ConfigMaps | Config spec file configuration. |
| **18** | **Auto-Reloading Mount Test**| Run a container with mounted ConfigMap files, update the ConfigMap, and watch the file auto-update. | Dynamic configuration hot-reloads. | Alpine | Validation report and scripts. |
| **19** | **FastAPI Injected Setup** | Deploy a Python FastAPI container utilizing both injected environment variables and secret tokens. | Microservice configuration practices. | Python, FastAPI | Manifest file + app source code. |
| **20** | **Multi-File Config Scaffolder**| Create a ConfigMap from an entire local directory of config profiles. | Scaffolding enterprise configurations. | `kubectl` CLI | Scaffolding automation script. |
| **21** | **Secret Registry Pull Secret**| Generate and construct a custom Docker Registry Image Pull Secret. | Pulling securely from private registries. | `imagePullSecrets` | Manifest + authentication notes. |
| **22** | **Default Optional Variables** | Inject environment variables from a ConfigMap that is marked as `optional`. | Fallback/Optional configurations design. | ConfigMaps | Flexible YAML specification. |
| **23** | **SecurityContext Secrets** | Restrict file access permissions of mounted Secret files using `defaultMode`. | Enterprise file hardening and protection. | Secrets | Manifest with file permissions masks. |
| **24** | **Config Change Rollout Trigger**| Write a script that annotates a deployment with a ConfigMap hash to trigger rolling restarts. | Dynamic release automation cycles. | Bash, SHA256 hashes | GitOps build automation scripts. |
| **25** | **Config & Ingress Capstone** | Create a unified multi-tier, Ingress-routed application using ConfigMap and Secret volumes. | **Session 4 Comprehensive Portfolio.**| K8s Configs & Routing| Structured GitHub repository assets. |

---

### 🚀 LinkedIn/GitHub Details for Projects 13–25

**GitHub Repo Structure:**
```text
kubernetes-routing-config-portfolio/
├── README.md
├── projects/
│   ├── 03-path-ingress/
│   │   └── ingress.yaml
│   ├── 15-configmap-file-mount/
│   │   └── pod.yaml
│   └── 25-capstone-configs/
│       ├── ingress.yaml
│       ├── secrets.yaml
│       └── deployment.yaml
```

**LinkedIn Post Template:**
```text
🏆 Kubernetes DevOps Capstone Complete: Service Routing & Cloud Configuration! ☸️

Moved past isolated pods to create a fully-routed, securely configured multi-tier API gateway architecture!

What I Implemented & Achieved:
✅ Domain & Path-based traffic routing via Layer 7 Ingress Controller.
✅ Decoupled application configurations using declarative ConfigMaps.
✅ Secured database connection tokens through volume-mounted Secrets.
✅ Implemented ClientIP Session Affinity to manage sticky sessions for stateful legacy workloads.

Check out the full GitOps configurations and manifests here:
🔗 [Insert GitHub Repository Link]

#Kubernetes #NetworkOrchestration #CloudSecurity #DevOps #YAML #PlatformEngineering
```

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**
# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 4)

This final part of **Session 4** covers interview-level technical questions regarding Kubernetes Services, Ingress routing, ConfigMaps, and Secrets injection, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Services & Config)

#### **Category 1: Kubernetes Services & DNS**
1. **Q: What is a Kubernetes Service, and why is it needed?**
   - **A:** A Service is an abstraction that defines a logical set of Pods and a policy to access them. Pods are ephemeral and their IPs change constantly; Services provide a single, stable IP address and DNS name to route traffic reliably to matching Pods.
2. **Q: What are the primary Service types in Kubernetes, and what are their default scopes?**
   - **A:** 
     - `ClusterIP` (default): Exposes the service internally within the cluster.
     - `NodePort`: Exposes the service on a static port on each Node's IP.
     - `LoadBalancer`: Provisions an external load balancer in supported cloud environments.
     - `ExternalName`: Maps a service to a CNAME DNS record.
3. **Q: How does a Service locate and group Pods to route traffic to?**
   - **A:** It uses **Label Selectors**. The service continuously queries the API server for Pods matching its defined labels and updates its associated `Endpoints` controller list.
4. **Q: What is a "Headless Service" (ClusterIP: None), and what is its use case?**
   - **A:** A Headless Service does not allocate a single ClusterIP or perform load balancing. Instead, querying its DNS returns the direct A-records (IPs) of all backing Pods. This is used for stateful, clustered systems like Apache Kafka or Elasticsearch.
5. **Q: What ranges of ports are allocated for NodePort services by default?**
   - **A:** The default range is **30000 to 32767**.

#### **Category 2: Ingress Controller & Routing**
6. **Q: What is the difference between a Service of type LoadBalancer and an Ingress?**
   - **A:** A LoadBalancer Service provisions a distinct cloud-level load balancer per service (which can be expensive and inefficient). An Ingress operates at Layer 7 (HTTP/HTTPS) as a single entry point (reverse proxy) that routes traffic to multiple backend services based on Host headers or URL paths.
7. **Q: What is an Ingress Controller?**
   - **A:** It is the active daemon (like Nginx Ingress, Traefik, or Kong) running in the cluster that watches the API server for Ingress resources and reconfigures its routing tables to implement the defined paths.
8. **Q: How do you configure path-based routing in an Ingress resource?**
   - **A:** By defining multiple `path` objects under the same host rules, each mapping to a different backend service:
     ```yaml
     paths:
     - path: /api
       backend:
         service:
           name: api-service
           port:
             number: 80
     ```
9. **Q: What command do you run to inspect configured routing rules and backend statuses on an Ingress resource?**
   - **A:** `kubectl describe ingress <ingress_name>`
10. **Q: How do you configure Ingress to support SSL/TLS termination?**
    - **A:** By adding a `tls` block inside the Ingress spec referencing a Kubernetes Secret that contains the SSL certificate and private key.

#### **Category 3: ConfigMaps & Secrets Configuration**
11. **Q: What is the primary difference between a ConfigMap and a Secret?**
    - **A:** A **ConfigMap** is designed for non-confidential plain text configuration parameters. A **Secret** is designed for confidential credentials, tokens, or private keys, storing data encoded in Base64 (and encrypted at rest if the cluster is configured to do so).
12. **Q: Are Kubernetes Secrets encrypted by default?**
    - **A:** No, by default Secrets are stored unencrypted in `etcd` as Base64-encoded strings, which is easily decoded. For true production security, you must enable encryption at rest in `etcd` or integrate an external secret manager like HashiCorp Vault.
13. **Q: How do you inject an entire ConfigMap's keys as environment variables into a container in one step?**
    - **A:** Using the `envFrom` block:
      ```yaml
      envFrom:
      - configMapRef:
          name: app-config
      ```
14. **Q: What happens to a mounted ConfigMap file inside a container if the ConfigMap resource is updated in the API server?**
    - **A:** If mounted as a Volume, Kubernetes automatically synchronizes and updates the files inside the container after a short delay (propagation period). If injected as environment variables, the variables do **not** update dynamically; the Pod must be restarted to load the new values.
15. **Q: How do you encode a plaintext string (e.g., "mysecret") to Base64 using the terminal?**
    - **A:** `echo -n "mysecret" | base64`
16. **Q: How do you decrypt a base64-encoded field returned from a Secret query?**
    - **A:** `kubectl get secret <secret_name> -o jsonpath='{.data.<key>}' | base64 --decode`
17. **Q: What occurs if you mount a volume (like a ConfigMap) directly onto an existing, populated folder (like `/usr/share/nginx/html`) inside a container?**
    - **A:** The mount hides the existing files in that folder, replacing them with the files defined by the ConfigMap. To inject individual files without overwriting the folder's contents, use the `subPath` field in the volume mount.
18. **Q: How do you generate a Secret using the CLI directly from a local database password file?**
    - **A:** `kubectl create secret generic db-secret --from-file=password.txt`
19. **Q: What does `defaultMode` do inside a Secret Volume configuration?**
    - **A:** It sets strict file permissions (e.g., `0400` read-only) on the mounted secret files to prevent unauthorized processes in the container from reading or tampering with them.
20. **Q: How do you configure an `imagePullSecret` to allow your pod to pull images from a private container registry?**
    - **A:** Define your registry credentials in a secret of type `kubernetes.io/dockerconfigjson`, then reference it in your Pod's spec:
      ```yaml
      imagePullSecrets:
      - name: my-registry-secret
      ```

#### **Category 4: Troubleshooting Service & Configuration Issues**
21. **Q: You run `kubectl get svc` but can't access your application. What is the first thing to check?**
    - **A:** Verify if the service has active endpoints allocated using `kubectl get endpoints <service_name>`. If the endpoint array is empty, the service selector labels do not match the labels on your Pods.
22. **Q: An Ingress route displays a "503 Service Temporarily Unavailable" error. What is the cause?**
    - **A:** The Ingress controller is active, but it cannot reach the backend service. This occurs if the backend service is down, misconfigured, or has no active endpoints (pods).
23. **Q: A Pod stays stuck in a `CreateContainerConfigError` state. What is wrong?**
    - **A:** The Pod's specification references a ConfigMap or Secret that does not exist in the namespace. Double-check for typos or create the missing resource.
24. **Q: What is the difference between `port` and `targetPort` in a Service manifest?**
    - **A:** `port` is the port number Exposed by the Service resource itself (where clients send traffic). `targetPort` is the port number the container is listening on (where the Service forwards traffic).
25. **Q: How can you safely trigger a rolling restart of all Pods in a Deployment to load updated environment variables from a ConfigMap?**
    - **A:** `kubectl rollout restart deployment/<deployment_name>`

---

### 8. LinkedIn Posting Template (Session 4 Completion)
> 🌐 **Kubernetes Routing & Configuration — Session 4 Completed!**
> 
> Modern microservice architectures require strict separation of concerns, secure access controls, and intelligent traffic routing. Today, I mastered Services, Ingress gateways, and Configuration Management in Kubernetes!
> 
> **Key Achievements:**
> - Connected multi-tier apps securely using internal **ClusterIP** and exposed gateways via **NodePort**.
> - Engineered a single entry-point Layer 7 **Ingress Router** to map dynamic path-based domains.
> - Decoupled application logic from configs by injecting **ConfigMaps** and secure, Base64-encoded **Secrets** via environments and mounted volume file systems.
> 
> 🍌 *[Insert Screenshot: Terminal showing active Service Endpoints and successfully decrypted Secrets volume mounting]*
> 
> Trace my configuration blueprints and YAMLs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 5: Storage, Helm, and Autoscaling! ☸️🚀
> 
> #Kubernetes #PlatformEngineering #DevOps #SRE #SystemDesign #ConfigurationManagement #TechPortfolio

---

### 9. GitHub Documentation Snippet
*Copy this section into your `kubernetes-routing-config-portfolio` repository README.*

```markdown
# Kubernetes Service Routing & Configuration Lab

## 📌 Overview
This repository holds my declarative Service specifications, Layer 7 Ingress routing configurations, decoupled ConfigMaps, and Base64 Secrets injection workspaces for **Session 4**.

## 🛠️ Key Engineering Practices Demonstrated
- **Declarative Service Architectures:** Structuring ClusterIP, NodePort, and multi-port services.
- **Layer 7 Ingress Gateway Routing:** Building centralized path-based and host-based routing models.
- **Decoupled Configuration Architectures:** Injecting configuration properties via ConfigMap volumes and environment states.
- **Zero-Trust Hardening:** Injecting protected sensitive runtime secrets with strict mount-point file permissions (`defaultMode`).

## 📂 Repository Structure
- `/projects/03-path-ingress`: High-performance Layer 7 multi-path routing.
- `/projects/15-configmap-file-mount`: Dynamic volume-mounted file state configuration.
- `/projects/25-capstone-configs`: Enterprise multi-service configuration Capstone.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Service & Routing Architecture** | Struggles with port mapping; relies on standalone container IPs. | Configures ClusterIP and NodePort services successfully. | Implements Layer 7 Ingress routes with multi-path/host limits, headless services, and session affinity rules. |
| **Configuration Injection** | Hardcodes connection profiles and sensitive credentials in YAML. | Separates configurations using basic environment variable injections. | Integrates volume-mounted ConfigMaps/Secrets, uses optional settings, and secures mounts via `defaultMode` limits. |
| **Hands-On Completion** | Completed < 10 Killercoda tasks. | Completed 20+ tasks. | Completed all 25+ tasks with verified outputs. |
| **GitHub Portfolio** | Missing manifests or unstructured workspace. | Organized workspace directories with basic description files. | Production-grade repository with detailed logs, verified API configurations, and step-by-step documentation. |

**Total Score: /20**

***
Here are the complete solutions, step-by-step implementation steps, and YAML manifests for **all 25 mini-projects from Session 4** (Services, Ingress, and Configuration Management).

---

### Part B1: Projects 1–12 (Kubernetes Services & Ingress)

#### Project 1: The ClusterIP Service Connector
* **Solution:** Create an Nginx backend pod and expose it via a `ClusterIP` service.
```yaml
# backend-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: app
        image: nginx:alpine
---
# backend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: backend
```
Deploy and verify internal routing from another pod:
```bash
kubectl apply -f backend-deploy.yaml -f backend-service.yaml
kubectl run curl-test --image=curlimages/curl --rm -it -- curl http://backend-service
```

---

#### Project 2: The NodePort External Gateway
* **Solution:** Expose the backend via a static `NodePort` on port 30080.
```yaml
# nodeport-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: external-gateway
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  selector:
    app: backend
```
Deploy and verify:
```bash
kubectl apply -f nodeport-service.yaml
# Access via Node's IP (or localhost inside Minikube)
curl http://localhost:30080
```

---

#### Project 3: The Path-Based Ingress Router
* **Solution:** Route traffic to different backends depending on the path.
```yaml
# path-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 80
```

---

#### Project 4: The Domain-Based Ingress Host
* **Solution:** Configure virtual hosts dynamically.
```yaml
# host-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  rules:
  - host: dev.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 80
```

---

#### Project 5: The LoadBalancer Service Bridge
* **Solution:** Expose the workload using a `LoadBalancer` service.
```yaml
# lb-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: external-lb
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: backend
```
Local check on Minikube:
```bash
kubectl apply -f lb-service.yaml
# In a separate terminal run: minikube tunnel
```

---

#### Project 6: Multi-Port Service Mapper
* **Solution:** Expose both HTTP and HTTPS ports using a single service.
```yaml
# multiport-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-multiport
spec:
  ports:
  - name: http
    port: 80
    targetPort: 80
  - name: https
    port: 443
    targetPort: 443
  selector:
    app: backend
```

---

#### Project 7: The Endpoint Auditor
* **Solution:** Create a Service without selectors, then write a manual Endpoints resource to route to an external database at IP `192.168.1.100`.
```yaml
# external-db-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: external-database
spec:
  ports:
  - port: 5432
    targetPort: 5432
---
# external-db-endpoints.yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: external-database
subsets:
- addresses:
  - ip: 192.168.1.100
  ports:
  - port: 5432
```

---

#### Project 8: The Headless Service Discovery
* **Solution:** Configure service discovery directly returning pod IPs instead of a single VIP.
```yaml
# headless-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: db-headless
spec:
  clusterIP: None
  ports:
  - port: 27017
    targetPort: 27017
  selector:
    app: backend
```

---

#### Project 9: Custom NodePort Allocation Guard
* **Solution:** Configure an explicit NodePort validation configuration.
```yaml
# service-strict-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: firewall-protected-svc
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 80
    nodePort: 32222
  selector:
    app: backend
```

---

#### Project 10: ExternalName DNS CNAME Aliasing
* **Solution:** Abstract external cloud-native services by registering them as a CNAME inside internal CoreDNS registry layers.
```yaml
# externalname-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: cloud-api-alias
spec:
  type: ExternalName
  externalName: api.github.com
```

---

#### Project 11: Custom Session Affinity Stickiness
* **Solution:** Force client connections to hit the same container.
```yaml
# sticky-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: sticky-session-service
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: backend
```

---

#### Project 12: ExternalTrafficPolicy Local Retention
* **Solution:** Preserve source client IPs.
```yaml
# local-policy-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: local-source-svc
spec:
  type: NodePort
  externalTrafficPolicy: Local
  ports:
  - port: 80
    targetPort: 80
    nodePort: 31111
  selector:
    app: backend
```

---

### Part B2: Projects 13–25 (ConfigMaps, Secrets, & Configurations)

#### Project 13: Declarative ConfigMap
* **Solution:** Deploy config metadata and inject it via environment vars.
```yaml
# configmap-app.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: literal-config
data:
  DB_USER: "db_admin"
  APP_ENV: "staging"
---
# pod-literal-config.yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-test-pod
spec:
  containers:
  - name: test-app
    image: alpine
    command: ["sh", "-c", "echo DB User: $DATABASE_USER - Env: $ENVIRONMENT; sleep 3600"]
    env:
    - name: DATABASE_USER
      valueFrom:
        configMapKeyRef:
          name: literal-config
          key: DB_USER
    - name: ENVIRONMENT
      valueFrom:
        configMapKeyRef:
          name: literal-config
          key: APP_ENV
```

---

#### Project 14: Base64 Secret Generator
* **Solution:** Programmatically generate the Base64 equivalents of credentials, then apply a declarative Secret resource.
```bash
# Generate the base64-encoded strings
echo -n "superadmin" | base64   # outputs: c3VwZXJhZG1pbg==
echo -n "P@ssw0rd123" | base64  # outputs: UEBzc3cwcmQxMjM=
```
Define the Secret:
```yaml
# secret-db.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: c3VwZXJhZG1pbg==
  password: UEBzc3cwcmQxMjM=
```

---

#### Project 15: ConfigMap File Mounting
* **Solution:** Create configuration layers and mount them as files.
```yaml
# config-volume-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: cm-volume-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
    volumeMounts:
    - name: config-volume
      mountPath: /etc/app-configs
  volumes:
  - name: config-volume
    configMap:
      name: literal-config
```

---

#### Project 16: Secret Volume Injection
* **Solution:** Mount the generic database credentials file securely.
```yaml
# secret-volume-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-vol-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sleep", "3600"]
    volumeMounts:
    - name: sec-vol
      mountPath: /etc/secrets
  volumes:
  - name: sec-vol
    secret:
      secretName: db-credentials
```

---

#### Project 17: EnvFrom Bulk Injector
* **Solution:** Inject all keys from a ConfigMap automatically.
```yaml
# pod-bulk-env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: bulk-env-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sleep", "3600"]
    envFrom:
    - configMapRef:
        name: literal-config
```

---

#### Project 18: Auto-Reloading Mount Test
* **Solution:** Demonstrating that mounted files dynamically update inside the pod container.
```bash
# 1. Start the volume mounted pod
kubectl apply -f config-volume-pod.yaml

# 2. Check the initial file content
kubectl exec -it cm-volume-pod -- cat /etc/app-configs/DB_USER

# 3. Edit the ConfigMap to change the DB_USER value
kubectl patch configmap literal-config --type json -p='[{"op": "replace", "path": "/data/DB_USER", "value": "db_stage_admin"}]'

# 4. Wait ~60s for sync propagation and verify
kubectl exec -it cm-volume-pod -- cat /etc/app-configs/DB_USER
```

---

#### Project 19: FastAPI Injected Setup
* **Solution:** Inject both configurations and secret database credentials as environment variables into a Python FastAPI pod.
```yaml
# fastapi-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: fastapi-secured-app
spec:
  containers:
  - name: fastapi
    image: python:3.9-slim
    command: ["sh", "-c", "env; sleep 3600"]
    env:
    - name: APP_ENV
      valueFrom:
        configMapKeyRef:
          name: literal-config
          key: APP_ENV
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

---

#### Project 20: Multi-File Config Scaffolder
* **Solution:** Generate a ConfigMap imperatively from a directory containing multiple configuration files.
```bash
# 1. Create a workspace folder with configuration files
mkdir -p /tmp/config-dir
echo "server { listen 80; }" > /tmp/config-dir/nginx.conf
echo "timeout=30" > /tmp/config-dir/app.properties

# 2. Imperatively generate the ConfigMap
kubectl create configmap multi-file-cm --from-file=/tmp/config-dir/
```

---

#### Project 21: Secret Registry Pull Secret
* **Solution:** Build a configuration manifest to pull protected private images.
```bash
kubectl create secret docker-registry private-repo-credentials \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=customuser \
  --docker-password=password-token \
  --docker-email=user@company.com
```

---

#### Project 22: Default Optional Variables
* **Solution:** reference a ConfigMap that does not exist or is marked as optional to prevent the pod from crashing if the configuration is missing.
```yaml
# pod-optional-env.yaml
apiVersion: v1
kind: Pod
metadata:
  name: optional-env-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sh", "-c", "echo Optional Var is: $OPT_VAR; sleep 3600"]
    env:
    - name: OPT_VAR
      valueFrom:
        configMapKeyRef:
          name: missing-configmap-reference
          key: non-existent-key
          optional: true
```

---

#### Project 23: SecurityContext Secrets
* **Solution:** Mount secrets in the container with strict read-only permissions (`0400`) for non-root processes.
```yaml
# pod-secured-secrets-mount.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secured-secret-pod
spec:
  containers:
  - name: app
    image: alpine
    command: ["sleep", "3600"]
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secure-secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: db-credentials
      defaultMode: 256 # 256 in decimal corresponds to 0400 in octal permissions
```

---

#### Project 24: Config Change Rollout Trigger
* **Solution:** Write a script that forces a rolling deployment update by injecting the SHA256 checksum hash of the ConfigMap into the pod annotations.
```bash
#!/bin/bash
# rollout-config-trigger.sh

# 1. Calculate the SHA256 checksum of the local ConfigMap
CONFIG_HASH=$(sha256sum configmap-app.yaml | awk '{print $1}')

# 2. Patch the Deployment to inject the hash as an annotation, triggering a rolling update
kubectl patch deployment/backend-app -p "{\"spec\":{\"template\":{\"metadata\":{\"annotations\":{\"config-checksum\":\"$CONFIG_HASH\"}}}}}"
```

---

#### Project 25: Config & Ingress Capstone
* **Solution:** Combine multi-path Ingress routing, Service exposures, base64 Secrets, and volume-mounted ConfigMaps into a secure, single-endpoint microservice deployment stack.
```yaml
# deployment-ingress-capstone.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: gateway-cm
data:
  API_URL: "http://gateway-service/api"
---
apiVersion: v1
kind: Secret
metadata:
  name: gateway-secret
type: Opaque
data:
  API_TOKEN: c3VwZXJhZG1pbg== # base64 encoded token
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gateway-api
  template:
    metadata:
      labels:
        app: gateway-api
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80
        env:
        - name: API_URL
          valueFrom:
            configMapKeyRef:
              name: gateway-cm
              key: API_URL
        - name: API_TOKEN
          valueFrom:
            secretKeyRef:
              name: gateway-secret
              key: API_TOKEN
---
apiVersion: v1
kind: Service
metadata:
  name: gateway-service
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: gateway-api
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: gateway-ingress
spec:
  rules:
  - host: company.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: gateway-service
            port:
              number: 80
```
Deploy and verify the complete architecture:
```bash
kubectl apply -f deployment-ingress-capstone.yaml
kubectl get ingress,service,deployment,pods
```

***

**SESSION 4 COMPLETE.**

**Please reply “NEXT” to proceed to Session 5: Storage, Autoscaling, and Helm!**

**SESSION 4 COMPLETE.**

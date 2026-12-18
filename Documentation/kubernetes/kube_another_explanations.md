I recommend keeping this as a **GitHub-ready Markdown teaching document (**`.md`**)**, using Mermaid diagrams for architecture, request flows, Pod lifecycle and Service networking.

Mermaid diagrams are especially useful because GitHub can render them directly inside Markdown. Students can view the diagrams in the repository without downloading separate images.

Below is the complete document, structured as classroom material.

GitHub ready

Mermaid flowcharts

Beginner level

**Suggested filename:** `KUBERNETES_INTERNAL_ARCHITECTURE.md`

# Kubernetes Internal Architecture

## Complete Beginner's Guide – Control Plane, Worker Nodes, Deployment, Services and Networking

> **Learning objective:** Understand what happens internally inside Kubernetes when we execute `kubectl create deployment` and `kubectl expose deployment`.

This document explains Kubernetes from the ground up using real-world examples, architecture diagrams, Mermaid flowcharts, practical commands and production troubleshooting scenarios.

---

# Table of Contents

1. What is Kubernetes?
2. Kubernetes Cluster Architecture
3. Control Plane Components
4. Worker Node Components
5. What Happens When We Create a Deployment?
6. Understanding the Deployment, ReplicaSet and Pod Relationship
7. What Happens When We Create a Service?
8. How Does User Traffic Reach a Container?
9. What Happens When a Pod Crashes?
10. Complete Practical Lab
11. Production Troubleshooting
12. Remember Kubernetes Forever
13. Interview Questions
14. Knowledge Assessment

---

# 1. What is Kubernetes?

Imagine you are working in a company that has multiple applications.

Each application needs:

- Containers to run.
- CPU and memory resources.
- Network connectivity.
- Application availability.
- Monitoring.
- Automatic recovery when something fails.
- Application scaling.

Managing all these things manually becomes difficult.

This is where Kubernetes comes into the picture.

**Kubernetes is a container orchestration platform that automates the deployment, scaling and management of containerized applications.**

### Real-world example

Imagine you are managing a manufacturing company.

You want to manufacture 100 products.

You do not personally operate every machine.

Instead:

1. You give instructions to management.
2. Management decides how to distribute the work.
3. Factory supervisors coordinate operations.
4. Machines manufacture the products.
5. Supervisors monitor the production.

Kubernetes works in a similar way.

| Manufacturing company       | Kubernetes          |
| --------------------------- | ------------------- |
| Company management          | Control Plane       |
| Reception desk              | API Server          |
| Company database            | etcd                |
| Production manager          | Controllers         |
| Resource allocation manager | Scheduler           |
| Factory                     | Worker Node         |
| Factory supervisor          | kubelet             |
| Production machine          | Container Runtime   |
| Product                     | Running application |

**Remember:**

- Control Plane = Brain.
- Worker Node = Execution.
- API Server = Communication.
- etcd = Memory.
- Scheduler = Decision-making.
- Controllers = Desired-state management.

---

# 2. Kubernetes Cluster Architecture

A Kubernetes cluster has two major sections:

1. Control Plane
2. Worker Nodes

## 2.1 Complete Architecture Diagram

```
flowchart TB
    U["Administrator / DevOps Engineer"]
    K["kubectl"]

    subgraph CP["KUBERNETES CONTROL PLANE"]
        API["API Server"]
        ETCD[("etcd Database")]
        SCH["Scheduler"]
        CM["Controller Manager"]
    end

    subgraph W1["WORKER NODE 1"]
        KL1["kubelet"]
        CR1["Container Runtime"]
        KP1["kube-proxy"]
        P1["Pod 1 - Nginx"]
    end

    subgraph W2["WORKER NODE 2"]
        KL2["kubelet"]
        CR2["Container Runtime"]
        KP2["kube-proxy"]
        P2["Pod 2 - Nginx"]
    end

    U --> K
    K --> API
    API <--> ETCD
    API <--> SCH
    API <--> CM
    API <--> KL1
    API <--> KL2
    KL1 --> CR1
    KL2 --> CR2
    CR1 --> P1
    CR2 --> P2
```

*Note: This is a conceptual architecture diagram. Kubernetes components communicate through the API Server, and controllers and agents independently watch and reconcile cluster state.*

## 2.2 Control Plane – The Brain

The Control Plane manages the Kubernetes cluster.

Its responsibilities include:

- Accepting Kubernetes API requests.
- Maintaining cluster state.
- Scheduling Pods.
- Managing application resources.
- Monitoring cluster health.
- Reconciling actual state with desired state.

## 2.3 Worker Node – The Execution Machine

Worker Nodes execute application workloads.

Their responsibilities include:

- Running Pods.
- Running containers.
- Managing container lifecycle.
- Configuring Pod networking.
- Monitoring application health.
- Reporting status to the Control Plane.

---

# 3. Control Plane Components

There are four important components to understand.

## 3.1 API Server – The Entry Point

The API Server is the main communication gateway of Kubernetes.

Whenever you execute:

```
kubectl get pods
kubectl create deployment nginx --image=nginx
kubectl delete pod nginx
```

kubectl communicates with the Kubernetes API Server.

### Internal request flow

```
flowchart TD
    A["Administrator"]
    B["kubectl command"]
    C["API Server"]
    D["Authentication"]
    E["Authorization"]
    F["Admission Control"]
    G["Object Validation"]
    H[("etcd")]

    A --> B --> C
    C --> D --> E --> F --> G --> H
```

### What happens?

1. Administrator executes a kubectl command.
2. kubectl creates an HTTP API request.
3. API Server receives the request.
4. Authentication verifies the identity.
5. Authorization checks permissions.
6. Admission control applies configured policies and mutations.
7. API Server validates the resource.
8. The accepted object is persisted in etcd.

### Important

The API Server does NOT directly create containers on worker nodes.

It accepts, validates and processes Kubernetes API requests.

### Real-world analogy

Imagine entering an office:

| Office activity                 | Kubernetes        |
| ------------------------------- | ----------------- |
| Security checks your identity   | Authentication    |
| Manager checks your permissions | Authorization     |
| Company policy verification     | Admission Control |
| Reception records your request  | API Server        |

---

## 3.2 etcd – Kubernetes Database

etcd is a distributed key-value database.

Kubernetes uses etcd to persist cluster state.

It stores information about:

- Deployments.
- ReplicaSets.
- Pods.
- Services.
- ConfigMaps.
- Secrets.
- Nodes.
- Cluster configuration.

### Example

You execute:

```
kubectl create deployment nginx --image=nginx --replicas=2
```

The API Server persists the Deployment object in etcd.

Conceptually:

```
Deployment:
  name: nginx
  replicas: 2
  image: nginx
```

This is a simplified representation, not the complete stored object.

### Remember

**etcd stores Kubernetes state. It does not execute containers.**

---

## 3.3 Controller Manager – The Supervisor

This is one of the most important concepts in Kubernetes.

Kubernetes continuously compares:

- Desired State.
- Actual State.

If the actual state does not match the desired state, controllers attempt to correct it.

This process is called **Reconciliation**.

### Example: Three replicas

You execute:

```
kubectl create deployment nginx --image=nginx --replicas=3
```

Desired state:

```
3 Pods
```

Now imagine one Pod is deleted.

Actual state:

```
2 Pods
```

The ReplicaSet Controller detects the difference and creates a replacement Pod.

### Reconciliation Flow

```
flowchart TD
    A["Desired State: 3 Pods"]
    B["Actual State: 3 Pods"]
    C["One Pod crashes or is deleted"]
    D["Actual State: 2 Pods"]
    E["ReplicaSet Controller detects difference"]
    F["Creates replacement Pod"]
    G["Actual State returns to 3 Pods"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### Important Controllers

| Controller               | Responsibility                                 |
| ------------------------ | ---------------------------------------------- |
| Deployment Controller    | Manages Deployment and ReplicaSet progression  |
| ReplicaSet Controller    | Maintains the required number of Pods          |
| Node Controller          | Monitors node health                           |
| Job Controller           | Manages Job resources                          |
| EndpointSlice Controller | Maintains Service backend endpoint information |

### Interview Question

**Who creates a replacement Pod when one Pod is deleted?**

Answer: ReplicaSet Controller.

The kubelet does not decide the desired replica count.

---

## 3.4 Scheduler – Decides Where Pods Run

Imagine a Kubernetes cluster with three worker nodes.

| Worker Node | Available CPU | Available Memory |
| ----------- | ------------- | ---------------- |
| Worker 1    | 2 CPU         | 4 GB             |
| Worker 2    | 4 CPU         | 8 GB             |
| Worker 3    | 1 CPU         | 2 GB             |

You create multiple Pods.

Who decides which worker node should run each Pod?

**Answer: kube-scheduler.**

### Scheduler workflow

1. Watches for unscheduled Pods.
2. Identifies eligible worker nodes.
3. Filters nodes that cannot satisfy scheduling requirements.
4. Scores eligible nodes.
5. Selects a suitable node.
6. Records the Pod-to-node assignment through the API Server.

### Scheduling Flowchart

```
flowchart TD
    A["New Pod Created"]
    B["Scheduler Watches API Server"]
    C["Is Pod Already Assigned?"]
    D["Find Eligible Nodes"]
    E["Filter Nodes"]
    F["Score Remaining Nodes"]
    G["Select Suitable Node"]
    H["Record Node Assignment"]
    I["kubelet on Selected Node Notices Pod"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| I
    D --> E --> F --> G --> H --> I
```

The Scheduler considers:

- CPU requests.
- Memory requests.
- Node selectors.
- Taints and tolerations.
- Node affinity.
- Pod affinity and anti-affinity.
- Other scheduling constraints.

### Important

Scheduler does not start containers.

It only selects a suitable node and records the assignment.

---

# 4. Worker Node Components

A Worker Node is a physical or virtual machine where application Pods run.

Three important components are:

1. kubelet
2. Container Runtime
3. kube-proxy

We also need to understand CNI.

## 4.1 kubelet – Worker Node Supervisor

kubelet is an agent running on each worker node.

Responsibilities:

- Communicates with the API Server.
- Watches for Pods assigned to its node.
- Requests the container runtime to create and manage containers.
- Monitors container and Pod lifecycle.
- Reports status to the API Server.

### Example

Control Plane:

```
Worker Node 1 must run Pod 1.
```

Worker Node 1 kubelet:

```
I received the Pod specification.
I need to make sure this Pod runs.
```

## 4.2 Container Runtime – Runs Containers

Kubernetes requires a container runtime to run containers.

Examples:

- containerd
- CRI-O

Responsibilities:

- Pull container images.
- Create container sandboxes.
- Create containers.
- Start and stop containers.
- Manage container lifecycle.

kubelet communicates with the runtime through the Container Runtime Interface (CRI).

### Internal Flow

```
flowchart TD
    A["API Server"]
    B["kubelet"]
    C["Container Runtime"]
    D["Pull Container Image"]
    E["Create Pod Sandbox"]
    F["Create and Start Container"]
    G["Application Running"]

    A --> B --> C --> D --> E --> F --> G
```

## 4.3 kube-proxy – Service Networking

kube-proxy traditionally implements Kubernetes Service networking on worker nodes.

It watches Service and EndpointSlice information.

It configures networking rules to direct traffic towards eligible backend Pods.

Traditional implementations can use:

- iptables
- IPVS
- nftables

Some Kubernetes clusters use alternative networking implementations, such as eBPF-based data planes, instead of kube-proxy.

## 4.4 CNI – Container Network Interface

CNI provides the networking integration used when Pods are created and deleted.

Responsibilities:

- Assign Pod IP addresses.
- Configure Pod network interfaces.
- Enable Pod-to-Pod connectivity.
- Configure networking between nodes.

Examples:

- Calico
- Cilium
- Flannel

### Difference Between Components

| Component         | Responsibility                                              |
| ----------------- | ----------------------------------------------------------- |
| kubelet           | Ensures assigned Pods are running                           |
| Container Runtime | Runs containers                                             |
| CNI               | Configures Pod networking                                   |
| kube-proxy        | Implements Service traffic forwarding in traditional setups |

---

# 5. What Happens When We Create a Deployment?

Now let's understand the most important practical example.

We have:

- One Control Plane.
- Two Worker Nodes.
- Nginx application.
- Two replicas.

Execute:

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

What happens internally?

## 5.1 Complete Deployment Request Flow

```
flowchart TD
    A["1. Administrator Executes kubectl Command"]
    B["2. kubectl Sends API Request"]
    C["3. API Server Validates Request"]
    D[("4. Deployment Stored in etcd")]
    E["5. Deployment Controller Creates ReplicaSet"]
    F["6. ReplicaSet Controller Creates 2 Pod Objects"]
    G["7. Scheduler Selects Worker Nodes"]
    H["8. kubelet Notices Assigned Pods"]
    I["9. Container Runtime Pulls Image"]
    J["10. Runtime Creates and Starts Containers"]
    K["11. CNI Configures Pod Networking"]
    L["12. kubelet Reports Pod Status"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L
```

Let's understand every step.

### Step 1 – Administrator Executes Command

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

We are telling Kubernetes:

"I need an application called nginx, using the nginx image, with two replicas."

At this point, no application container has been started.

### Step 2 – kubectl Communicates With API Server

kubectl reads Kubernetes connection configuration from:

```
~/.kube/config
```

This file contains:

- Cluster endpoint.
- Authentication configuration.
- User information.
- Current context.

kubectl sends an HTTP API request to the API Server.

### Step 3 – API Server Validates the Request

The API Server performs:

1. Authentication.
2. Authorization.
3. Admission control.
4. Resource validation.

### Step 4 – Deployment Is Stored in etcd

The API Server persists the Deployment object.

Kubernetes now has a recorded desired state:

```
Application: nginx
Image: nginx
Replicas: 2
```

**Important:** The Deployment object exists, but application containers may not exist yet.

### Step 5 – Deployment Controller Creates ReplicaSet

Deployment Controller observes the new Deployment.

It creates a ReplicaSet to manage the required Pods.

```
Deployment
    |
    v
ReplicaSet
```

### Step 6 – ReplicaSet Controller Creates Two Pods

The ReplicaSet Controller notices:

```
Desired replicas = 2
Current replicas = 0
```

It creates two Pod objects.

```
Deployment
    |
    v
ReplicaSet
    |
    +----------+
    |          |
    v          v
  Pod 1      Pod 2
```

These are Kubernetes API objects. They are not necessarily running containers yet.

### Step 7 – Scheduler Selects Worker Nodes

Suppose we have:

```
Control Plane
     |
     +---------------------+
     |                     |
     v                     v
Worker Node 1         Worker Node 2
```

For our example, assume:

```
Pod 1 ---> Worker Node 1
Pod 2 ---> Worker Node 2
```

Scheduler records these assignments through the API Server.

### Step 8 – kubelet Notices Assigned Pods

Worker Node 1 kubelet notices:

```
Pod 1 is assigned to my node.
I need to make sure it runs.
```

Worker Node 2 kubelet notices:

```
Pod 2 is assigned to my node.
I need to make sure it runs.
```

### Step 9 – Container Runtime Pulls Image

kubelet communicates with the container runtime through CRI.

The runtime checks whether the image is available locally.

If necessary, it pulls the image:

```
nginx
```

### Step 10 – Container Runtime Starts Container

The runtime performs:

1. Pod sandbox creation.
2. Container creation.
3. Container startup.

```
flowchart TD
    A["kubelet"]
    B["Container Runtime"]
    C{"Image Available Locally?"}
    D["Pull Image"]
    E["Create Pod Sandbox"]
    F["Create Container"]
    G["Start Nginx"]
    H["Container Running"]

    A --> B --> C
    C -->|No| D --> E
    C -->|Yes| E
    E --> F --> G --> H
```

### Step 11 – CNI Configures Pod Networking

The runtime invokes the configured CNI plugin as part of Pod network setup.

Example:

```
Pod 1: 10.244.1.10
Pod 2: 10.244.2.10
```

These IP addresses are illustrative.

### Step 12 – kubelet Reports Status

kubelet monitors the Pod and container state.

It reports information to the API Server.

Now execute:

```
kubectl get pods -o wide
```

Example output:

```
NAME                     READY   STATUS    NODE
nginx-7d8b49557c-a1b2c   1/1     Running   worker-1
nginx-7d8b49557c-d3e4f   1/1     Running   worker-2
```

Our Deployment has successfully created two running Pods.

---

# 6. Understanding Deployment, ReplicaSet and Pod Relationship

This is a very important concept for Kubernetes beginners.

```
flowchart TD
    D["Deployment: nginx"]
    R["ReplicaSet: nginx-xxxxx"]
    P1["Pod 1"]
    P2["Pod 2"]
    P3["Pod 3"]

    D --> R
    R --> P1
    R --> P2
    R --> P3
```

### What is a Deployment?

Deployment manages application rollout and rollback.

It creates and manages ReplicaSets.

### What is a ReplicaSet?

ReplicaSet maintains the required number of Pod replicas.

### What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

A Pod contains one or more containers that share certain resources, including networking.

### Remember

```
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Containers
    |
    v
Application
```

---

# 7. What Happens When We Create a Service?

We have successfully created two Nginx Pods.

Example:

```
Pod 1: 10.244.1.10
Pod 2: 10.244.2.10
```

Now the question is:

**How can another application access these Pods?**

We cannot depend on Pod IP addresses remaining permanent.

Pods are temporary resources.

When a Pod is replaced, its IP address can change.

We need a stable network endpoint.

That is why Kubernetes provides Services.

## 7.1 What Is a Service?

A Service provides a stable network endpoint for a group of Pods.

```
flowchart TD
    C["Client Application"]
    S["NGINX SERVICE"]
    ES["EndpointSlice"]
    P1["Pod 1 - Nginx"]
    P2["Pod 2 - Nginx"]

    C --> S
    S --> ES
    ES --> P1
    ES --> P2
```

Instead of accessing individual Pod IP addresses, applications access the Service.

The Service uses labels to identify eligible Pods.

## 7.2 Create a Service

We already created the Deployment:

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

Now expose it:

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

### Understand the parameters

| Parameter        | Meaning                                   |
| ---------------- | ----------------------------------------- |
| expose           | Create a Service for an existing resource |
| deployment nginx | Use the nginx Deployment                  |
| --port=80        | Service port                              |
| --target-port=80 | Application container port                |
| --type=NodePort  | Expose Service through a node port        |

## 7.3 What Happens Internally?

```
flowchart TD
    A["Administrator Executes kubectl expose"]
    B["API Server Validates Service"]
    C[("Service Stored in etcd")]
    D["EndpointSlice Controller"]
    E["Finds Pods Matching Service Selector"]
    F["EndpointSlice Created or Updated"]
    G["kube-proxy Watches Service and EndpointSlice"]
    H["Node Networking Rules Updated"]
    I["Client Accesses Service"]
    J["Traffic Reaches Eligible Pod"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

### Step 1 – Service Request Reaches API Server

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

kubectl sends a Service creation request to the API Server.

### Step 2 – Service Object Is Stored

The API Server validates and persists the Service object in etcd.

Example simplified Service configuration:

```
apiVersion: v1
kind: Service

metadata:
  name: nginx

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

The actual NodePort is normally assigned automatically when omitted.

### Step 3 – EndpointSlice Controller Finds Matching Pods

The Service contains:

```
selector:
  app: nginx
```

The EndpointSlice Controller identifies Pods with matching labels.

Example:

```
Pod 1:
app=nginx

Pod 2:
app=nginx
```

Both Pods match.

The controller creates or updates EndpointSlice objects containing the backend endpoint information.

### Step 4 – kube-proxy Updates Networking Rules

kube-proxy watches Service and EndpointSlice changes.

It configures networking rules to direct Service traffic towards eligible backend Pods.

### Step 5 – Client Accesses Service

Inside the cluster, another application can access:

```
http://nginx.default.svc.cluster.local
```

From outside the cluster, NodePort can be accessed using:

```
http://WORKER_NODE_IP:30080
```

The node IP and firewall must be reachable.

---

# 8. How Does User Traffic Reach a Container?

This is where we connect Deployment, Service, Pods and networking.

```
flowchart TD
    U["USER / BROWSER"]
    N["Worker Node IP : NodePort"]
    S["NGINX SERVICE"]
    ES["EndpointSlice"]
    P1["NGINX POD 1"]
    P2["NGINX POD 2"]
    R["HTTP RESPONSE"]

    U --> N
    N --> S
    S --> ES
    ES --> P1
    ES --> P2
    P1 --> R
    P2 --> R
```

### Traffic Flow

1. User sends an HTTP request.
2. Traffic reaches the worker node IP and NodePort.
3. Node networking rules process the request.
4. Traffic is forwarded to an eligible backend Pod.
5. Nginx processes the HTTP request.
6. The response returns to the client.

The exact packet path depends on the Kubernetes networking implementation and cluster configuration.

## 8.1 Three Important Service Types

| Service Type | Purpose                                   | Example                         |
| ------------ | ----------------------------------------- | ------------------------------- |
| ClusterIP    | Internal cluster access                   | Backend to database             |
| NodePort     | Exposes Service on node IP and port       | External testing                |
| LoadBalancer | Integrates with an external load balancer | Production application exposure |

### ClusterIP

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Provides internal cluster access.

### NodePort

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

Exposes the Service on a port on each eligible node.

The default NodePort range is generally:

```
30000-32767
```

### LoadBalancer

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=LoadBalancer
```

In a supported environment, Kubernetes integrates with a load balancer implementation or cloud provider to provision an external load balancer.

---

# 9. What Happens When a Pod Crashes?

This is a common production scenario.

Imagine:

```
Deployment: nginx
Desired replicas: 2

Pod 1: Running
Pod 2: Running
```

Suddenly Pod 1 crashes.

What happens internally?

```
flowchart TD
    A["Deployment Desired Replicas = 2"]
    B["Pod 1 Running"]
    C["Pod 2 Running"]
    D["Pod 1 Crashes or Is Deleted"]
    E["ReplicaSet Controller Observes Only 1 Replica"]
    F["Replacement Pod Object Created"]
    G["Scheduler Assigns Node if Required"]
    H["kubelet Starts Replacement Container"]
    I["Desired State Restored: 2 Replicas"]

    A --> B
    A --> C
    B --> D
    D --> E --> F --> G --> H --> I
```

### Scenario A – Container Crashes Inside a Pod

- kubelet detects container termination.
- The Pod's restart policy determines restart behavior.
- Deployments use `restartPolicy: Always`.
- kubelet asks the container runtime to restart the container.

### Scenario B – Pod Is Deleted

- ReplicaSet Controller notices the replica count has decreased.
- It creates a replacement Pod.
- Scheduler assigns a node if needed.
- kubelet starts the new workload.

### Scenario C – Worker Node Becomes Unavailable

- Node Controller monitors node health.
- Node may become `NotReady`.
- Kubernetes handles node failure and Pod eviction according to configured tolerations and timing.
- Replacement Pods may be created, depending on workload and failure conditions.

**Important:** Recovery is not always immediate. Resource availability, node health and scheduling constraints affect recovery time.

---

# 10. Complete Practical Lab

Now students will perform the entire workflow.

## Lab Objective

Create an Nginx Deployment with two replicas and expose it using NodePort.

### Step 1 – Create Deployment

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

### Step 2 – Check Deployment

```
kubectl get deployments
```

### Step 3 – Check ReplicaSet

```
kubectl get replicasets
```

### Step 4 – Check Pods

```
kubectl get pods -o wide
```

### Step 5 – Check Pod Labels

```
kubectl get pods --show-labels
```

### Step 6 – Describe Deployment

```
kubectl describe deployment nginx
```

Identify:

- Desired replicas.
- Available replicas.
- Image.
- Selector.
- Events.

### Step 7 – Create Service

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

### Step 8 – Check Service

```
kubectl get services
```

### Step 9 – Check EndpointSlices

```
kubectl get endpointslices
```

### Step 10 – Describe Service

```
kubectl describe service nginx
```

Identify:

- Service IP.
- Service type.
- Port.
- TargetPort.
- NodePort.
- Selector.
- Endpoints.

### Step 11 – Inspect Service and Pod Relationship

```
kubectl get pods --show-labels

kubectl get service nginx -o yaml

kubectl get endpointslices -o wide
```

### Step 12 – Test Application

```
kubectl get nodes -o wide

kubectl get service nginx
```

Access:

```
http://WORKER_NODE_IP:NODE_PORT
```

For Minikube:

```
minikube service nginx --url
```

The exact testing method depends on your cluster environment.

---

# 11. Production Troubleshooting

Understanding internal architecture helps us troubleshoot real production problems.

## Scenario 1 – Deployment Exists but Pods Are Not Created

Check:

```
kubectl get deployment

kubectl get replicasets

kubectl describe deployment nginx

kubectl get events --sort-by=.metadata.creationTimestamp
```

Possible causes:

- ReplicaSet controller issues.
- Admission policies.
- Resource quotas.
- API errors.

## Scenario 2 – Pods Are Pending

Check:

```
kubectl get pods -o wide

kubectl describe pod POD_NAME
```

Possible causes:

- Insufficient CPU.
- Insufficient memory.
- Node selector mismatch.
- Taints and tolerations.
- Persistent volume issues.
- Scheduling constraints.

## Scenario 3 – Pods Are in ImagePullBackOff

Check:

```
kubectl describe pod POD_NAME
```

Possible causes:

- Incorrect image name.
- Incorrect image tag.
- Private registry authentication failure.
- Registry unavailable.
- Network problems.

## Scenario 4 – Pod Is in CrashLoopBackOff

Check:

```
kubectl get pods

kubectl describe pod POD_NAME

kubectl logs POD_NAME

kubectl logs POD_NAME --previous
```

Possible causes:

- Application startup failure.
- Incorrect configuration.
- Missing environment variables.
- Dependency unavailable.
- Incorrect startup command.

## Scenario 5 – Service Is Not Reaching Pods

Check:

```
kubectl get service

kubectl describe service nginx

kubectl get pods --show-labels

kubectl get endpointslices

kubectl get endpoints
```

Possible causes:

- Incorrect Service selector.
- Pod labels do not match.
- Pods are not Ready.
- Incorrect targetPort.
- Network policy restrictions.
- CNI or Service networking issues.

---

# 12. Remember Kubernetes Forever

## The Manufacturing Company Analogy

Imagine you are the CEO of a manufacturing company.

You want to manufacture 100 products.

You give the instruction to the receptionist.

| Manufacturing Company             | Kubernetes                     |
| --------------------------------- | ------------------------------ |
| CEO gives instruction             | Administrator executes kubectl |
| Receptionist                      | API Server                     |
| Identity verification             | Authentication                 |
| Permission checking               | Authorization                  |
| Company database                  | etcd                           |
| Production manager                | Deployment Controller          |
| Quantity supervisor               | ReplicaSet Controller          |
| Factory allocation manager        | Scheduler                      |
| Factory                           | Worker Node                    |
| Factory supervisor                | kubelet                        |
| Production machine operator       | Container Runtime              |
| Factory connectivity              | CNI                            |
| Customer access point             | Service                        |
| Available production destinations | EndpointSlice                  |
| Traditional traffic forwarding    | kube-proxy                     |

### One Story to Remember

1. CEO gives an instruction.
2. Receptionist accepts the request.
3. Company records the request.
4. Production manager creates the production plan.
5. Quantity supervisor ensures the required number of products.
6. Allocation manager chooses factories.
7. Factory supervisors receive instructions.
8. Machines manufacture products.
9. Connectivity is configured.
10. Customers access products through a common access point.

**That is Kubernetes in simple terms.**

## Five Statements Students Should Never Forget

1. kubectl does not directly create containers. It communicates with the API Server.
2. API Server does not schedule Pods. Scheduler selects the worker node.
3. Scheduler does not start containers. kubelet and the container runtime handle execution.
4. Service does not create Pods. It provides a stable endpoint for eligible backend Pods.
5. Kubernetes continuously reconciles state to maintain the desired configuration.

---

# 13. Interview Questions

### Q1. What happens internally when you execute kubectl create deployment?

The request reaches the API Server, is validated and persisted in etcd. The Deployment Controller creates a ReplicaSet, ReplicaSet Controller creates Pods, Scheduler assigns nodes, and kubelet works with the container runtime to start containers.

### Q2. Does API Server create containers?

No. It manages Kubernetes API requests and resource objects.

### Q3. Who creates ReplicaSets?

Deployment Controller.

### Q4. Who maintains the number of Pods?

ReplicaSet Controller.

### Q5. Who assigns Pods to worker nodes?

Scheduler.

### Q6. Who pulls the container image?

The container runtime, working through kubelet and CRI.

### Q7. What is the responsibility of kubelet?

It ensures assigned Pods are running on its node and reports their status.

### Q8. What is etcd?

The distributed key-value database used to persist Kubernetes cluster state.

### Q9. Why do we need a Service?

To provide a stable network endpoint for accessing a group of Pods.

### Q10. Who maintains EndpointSlices?

EndpointSlice Controller.

### Q11. What happens if a Pod is deleted?

ReplicaSet Controller detects the replica deficit and creates a replacement Pod.

### Q12. What happens if the container crashes?

kubelet works with the container runtime to restart it according to the Pod restart policy.

### Q13. What is CNI?

Container Network Interface, used to integrate Pod networking.

### Q14. What is the difference between kube-proxy and kubelet?

kubelet manages Pods on its node. kube-proxy traditionally implements Service traffic forwarding.

### Q15. Does Scheduler start containers?

No. Scheduler only selects and assigns a node.

---

# 14. Knowledge Assessment

Ask students to answer these questions without referring to the document.

1. What is Kubernetes?
2. What are the two major sections of Kubernetes architecture?
3. What is the responsibility of API Server?
4. Where does Kubernetes store cluster state?
5. What is the difference between desired state and actual state?
6. Who creates ReplicaSets?
7. Who creates replacement Pods?
8. Who assigns Pods to worker nodes?
9. What does kubelet do?
10. What is a Container Runtime?
11. What is CRI?
12. What is CNI?
13. What does kube-proxy do?
14. Why do we need Kubernetes Services?
15. What is the difference between ClusterIP and NodePort?
16. What is an EndpointSlice?
17. What happens internally when a Pod crashes?
18. What happens when a worker node becomes unavailable?
19. Can we directly access a Pod IP?
20. Explain the complete flow from kubectl create deployment to a running Nginx container.

---

# Final Revision – Complete Kubernetes Architecture

```
flowchart TD
    A["ADMINISTRATOR"]
    B["kubectl"]
    
    subgraph CP["CONTROL PLANE"]
        C["API Server"]
        D[("etcd")]
        E["Controller Manager"]
        F["Scheduler"]
    end

    subgraph W1["WORKER NODE 1"]
        G["kubelet"]
        H["Container Runtime"]
        I["Pod 1 - Nginx"]
    end

    subgraph W2["WORKER NODE 2"]
        J["kubelet"]
        K["Container Runtime"]
        L["Pod 2 - Nginx"]
    end

    M["SERVICE"]
    N["USER / CLIENT"]

    A --> B --> C
    C <--> D
    C <--> E
    C <--> F
    C <--> G
    C <--> J
    G --> H --> I
    J --> K --> L
    I --> M
    L --> M
    M --> N

    classDef control fill:#245A89,color:#fff,stroke:#193B61
    classDef worker fill:#23764C,color:#fff,stroke:#155535
    classDef service fill:#7952A0,color:#fff,stroke:#54367C
    class C,D,E,F control
    class G,H,I,J,K,L worker
    class M service
```

## The Most Important Sentence

> **You tell Kubernetes WHAT you want. The Control Plane decides HOW to achieve it. The Worker Nodes execute the workload. Controllers continuously work to maintain the desired state.**

---

## Recommended Official Learning References

- Kubernetes Architecture: [https://kubernetes.io/docs/concepts/architecture/](https://kubernetes.io/docs/concepts/architecture/)
- Kubernetes Components: [https://kubernetes.io/docs/concepts/overview/components/](https://kubernetes.io/docs/concepts/overview/components/)
- Deployments: [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- ReplicaSets: [https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- Services: [https://kubernetes.io/docs/concepts/services-networking/service/](https://kubernetes.io/docs/concepts/services-networking/service/)
- kube-proxy: [https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/)
- Container Runtime Interface: [https://kubernetes.io/docs/concepts/containers/cri/](https://kubernetes.io/docs/concepts/containers/cri/)
- Pod Networking: [https://kubernetes.io/docs/concepts/cluster-administration/networking/](https://kubernetes.io/docs/concepts/cluster-administration/networking/)

**End of Kubernetes Internal Architecture – Beginner Training Module**

## **How to use this in GitHub**

1. Create a repository folder named `Kubernetes`.
2. Create a file named `KUBERNETES_INTERNAL_ARCHITECTURE.md`.
3. Copy the complete document into that file.
4. Commit and push it to GitHub.
5. Open the Markdown file in GitHub to see the rendered Mermaid diagrams.

**Teaching suggestion:** Ask students to redraw the Deployment flow and Service traffic flow on a whiteboard without looking at the document. This is one of the best ways to check whether they understand Kubernetes internals.

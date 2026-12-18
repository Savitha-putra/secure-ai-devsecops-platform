# **Kubernetes Internal Architecture – Complete Request Flow**

## **Beginner-friendly teaching guide: How Kubernetes Control Plane and Worker Nodes Work Internally**

**Objective:** By the end of this lesson, students should understand exactly what happens inside Kubernetes when an administrator executes:

```
kubectl create deployment nginx --image=nginx --replicas=2

kubectl expose deployment nginx --port=80 --type=NodePort
```

We are not just learning Kubernetes commands. We are understanding the internal communication between Kubernetes components.

The most important thing students should remember:

> **You give Kubernetes the desired state. The Control Plane decides what needs to happen. Worker Nodes execute the workload. Kubernetes continuously monitors and corrects the state.**

# **SESSION 1 – First understand the big picture**

## **1. What is Kubernetes?**

Imagine you are managing an application in a company.

Your application needs:

- 3 containers.
- A specific Docker image.
- A particular amount of CPU and memory.
- A network endpoint.
- Automatic recovery if a container crashes.

If you manage everything manually, you have to:

1. Create containers.
2. Find servers.
3. Decide where containers should run.
4. Monitor containers.
5. Restart failed containers.
6. Configure networking.
7. Maintain communication between applications.

Kubernetes automates these responsibilities.

**Kubernetes is a container orchestration platform.**

It manages containerized applications across multiple machines.

## **2. Understand the architecture visually**

A Kubernetes cluster has two major sections:

**CONTROL PLANE**

The brain – makes decisions and manages the cluster

**API Server**

Entry point

**etcd**

Cluster database

**Scheduler**

Chooses node

**Controllers**

Maintain desired state

Kubernetes API communication

**WORKER NODE 1**

kubelet

Container Runtime

kube-proxy\*

**Pod 1**

Nginx container

**WORKER NODE 2**

kubelet

Container Runtime

kube-proxy\*

**Pod 2**

Nginx container

\*kube-proxy is the traditional Service networking implementation; some clusters use alternative implementations.

Think of it like this:

| Component         | Real-world analogy          |
| ----------------- | --------------------------- |
| Control Plane     | Company management          |
| API Server        | Reception desk              |
| etcd              | Company database            |
| Scheduler         | Resource allocation manager |
| Controllers       | Supervisors                 |
| Worker Node       | Factory                     |
| kubelet           | Factory supervisor          |
| Container Runtime | Machine operator            |
| Pod               | Production unit             |
| Container         | Actual application          |

**Memory trick:**

- Control Plane = Think.
- Worker Node = Work.
- API Server = Communicate.
- etcd = Remember.
- Scheduler = Decide.
- Controller = Reconcile.

# **SESSION 2 – Understand every Control Plane component**

Before executing commands, students must understand what each component does.

## **3. API Server – The entry point**

[Kubernetes의 kube-apiserver 소개 | Hyunhoo's blog](https://images.openai.com/static-rsc-4/fOkH1c0WB8TpzLx_zdcOMOGlRoSohjDZ_rl4gSpscVrKNgWPjtHA1S9U-mDl6Y8mgzsmDzLDc7s19TuE-LcM3vhKUxLBnPCa7kWb3Pt4AKNvziOzN2p6bGvDt5_73zoxHPcte8NNNCnI2pltTydfdZFkdWQ4Q_L-Fmx1hpNaJ60?purpose=inline)

[gornoba.github.io](https://gornoba.github.io/devops/kubernetes/core-concepts/kube-api-server?utm_source=chatgpt.com)

The API Server is the main communication gateway of Kubernetes.

Whenever you execute:

```
kubectl get pods
kubectl create deployment nginx --image=nginx
kubectl delete pod nginx
```

Your request goes through the API Server.

### **What happens internally?**

1. You execute a kubectl command.
2. kubectl converts your request into an HTTP API request.
3. The API Server receives the request.
4. Authentication verifies who you are.
5. Authorization checks whether you have permission.
6. Admission control performs additional policy checks and possible mutations.
7. The API Server validates and processes the object.
8. The updated object is persisted in etcd.

**Important:** The API Server does not itself create containers on worker nodes.

It accepts and processes API requests and exposes the Kubernetes API to the other components.

### **Real-world example**

Imagine you are entering a company.

- Security guard checks your identity = Authentication.
- Manager checks your access permissions = Authorization.
- Company policy checks your request = Admission Control.
- Reception records your request = API Server.

## **4. etcd – The Kubernetes database**

[etcd Is Your Kubernetes Database: What Breaks and What to Watch - DEV Community](https://images.openai.com/static-rsc-4/mzA_VlSskYQNSGRRFanB6GVhx04hziwdtnPgvu0QnlwY5ZMCOZuLJagXD4UGZwYdZPKUN4-_1_q94ki7uOLqpN9nrLjxbcX7BJJ3cubyhW4BT81NlYnl0dKE8OchX_ZuvfUeWzoRDw0iDeqCtbG11vxPYgii25cuWHlHXmwhqqw?purpose=inline)

[dev.to](https://dev.to/ntctech/etcd-is-your-kubernetes-database-what-breaks-and-what-to-watch-50i3?utm_source=chatgpt.com)

etcd is a distributed key-value database used by Kubernetes to store cluster state.

It stores information such as:

- Deployments.
- ReplicaSets.
- Pods.
- Services.
- ConfigMaps.
- Secrets.
- Node information.
- Cluster configuration and state.

Suppose you execute:

```
kubectl create deployment nginx --image=nginx --replicas=2
```

The Deployment specification is stored in etcd after the API Server processes the request.

Later, other components observe the new object through the API Server and take action.

**Remember:**

> etcd remembers what Kubernetes should have and what Kubernetes has recorded. It does not run containers.

## **5. Controller Manager – The supervisor**

This is one of the most important concepts in Kubernetes.

Kubernetes uses controllers to continuously compare:

- Desired state.
- Current state.

If both are different, the controller attempts to correct the difference.

This process is called **Reconciliation**.

### **Example: You want 3 replicas**

You execute:

```
kubectl create deployment nginx --image=nginx --replicas=3
```

Kubernetes records that you want three replicas.

Imagine that one Pod crashes.

**Desired state vs actual state**

**Desired replicas**

3 Pods

Pod 1

Pod 2

Pod 3

**Actual state after failure**

2 Running

Pod 1

Pod 2

Pod 3 failed

**ReplicaSet Controller reconciles**

**New Pod created**

Kubernetes works towards the desired count of 3.

There are different controllers for different responsibilities.

| Controller               | Responsibility                                 |
| ------------------------ | ---------------------------------------------- |
| Deployment Controller    | Manages Deployment and ReplicaSet progression  |
| ReplicaSet Controller    | Maintains the required Pod count               |
| Node Controller          | Monitors node health                           |
| Job Controller           | Manages Jobs                                   |
| EndpointSlice Controller | Maintains Service backend endpoint information |

**Important interview question:**

Who creates a new Pod when one Pod is deleted?

Answer: The ReplicaSet Controller notices that the actual count is below the desired count and creates a replacement Pod.

The kubelet does not decide how many replicas should exist.

## **6. Scheduler – Decides where Pods should run**

[Kubernetes Scheduling: Taints, Affinity & Topology Spread](https://images.openai.com/static-rsc-4/1_XL_hu7S8D7knD5tVwQmJvTXWwH-nC8FKYtwZquDgOj82VDPZITEmw2vl_dfSm0723hDCn_3S5m2QeClXFxu_LdTv0ilCD9Hef5pXwt57SmEp4yQUnWEY31aYsjT4Fmz7t0lK1wV2JuBo_u9zsK3PmmGsljyUnyFf7H--p2DSM?purpose=inline)

[cloudrps.com](https://cloudrps.com/blog/kubernetes-pod-scheduling-taints-affinity-explained/?utm_source=chatgpt.com)

Imagine you have three worker nodes:

| Node     | Available CPU | Available Memory |
| -------- | ------------- | ---------------- |
| Worker 1 | 2 CPU         | 4 GB             |
| Worker 2 | 4 CPU         | 8 GB             |
| Worker 3 | 1 CPU         | 2 GB             |

You create three Pods.

Who decides which worker node receives each Pod?

**Answer: kube-scheduler.**

### **Scheduler workflow**

1. Scheduler watches for Pods that have not yet been assigned to a node.
2. It identifies eligible nodes.
3. It filters out nodes that cannot satisfy scheduling requirements.
4. It scores the remaining nodes.
5. It selects a suitable node.
6. It communicates the binding through the API Server.

The scheduling decision considers factors such as:

- CPU and memory requests.
- Node selectors.
- Taints and tolerations.
- Node affinity.
- Pod affinity and anti-affinity.
- Scheduling constraints.

**Important:** Scheduler does not start the container. It only selects the node and records the assignment.

## **7. Control Plane – Quick revision**

| Component          | One-line responsibility                       |
| ------------------ | --------------------------------------------- |
| API Server         | Accepts and processes Kubernetes API requests |
| etcd               | Stores cluster state                          |
| Controller Manager | Reconciles actual state with desired state    |
| Scheduler          | Selects worker nodes for unscheduled Pods     |

Memory sentence:

**API Server receives → etcd remembers → Controller reconciles → Scheduler assigns.**

# **SESSION 3 – Understand Worker Node components**

Now we move to the machines that actually run applications.

## **8. What is a Worker Node?**

A Worker Node is a machine (physical or virtual) where your application Pods run.

A worker node generally contains three important components.

[Azure AKS — Network components, part 1 | by Hristo Stoychev | Medium](https://images.openai.com/static-rsc-4/F6eHyZEFphT5K2SwH63DiLiFAa0Cba3uofH-WgNulGHVxl3Jc9MwvtNc8W3mAfWLigML7CQZPxwKXjX3UCgdlmTsXiz2WiqNglXqjJzPkbr2Majoi9lXfyDbwk68Uh86XC0WooxmPEqIjCoBi2J11mTTiv23f-RzQ5xeM4i1LAI?purpose=inline)

[medium.com](https://medium.com/%40h.stoychev87/azure-aks-network-components-part-1-2025-edition-ce5439f4c767?utm_source=chatgpt.com)

### **8.1 kubelet – Worker Node supervisor**

kubelet is an agent running on each worker node.

Its responsibilities:

1. Communicates with the API Server.
2. Watches for Pods assigned to its node.
3. Requests the container runtime to create and manage containers.
4. Monitors container and Pod health.
5. Reports node and Pod status back to the API Server.

Think of kubelet as the supervisor of a factory.

The Control Plane says:

"Worker Node 1, you need to run this Pod."

kubelet receives the Pod specification and makes sure the required workload is running.

### **8.2 Container Runtime – Runs containers**

Kubernetes needs software to run containers.

Examples:

- containerd
- CRI-O

The container runtime is responsible for tasks such as:

- Pulling container images.
- Creating containers.
- Starting containers.
- Stopping containers.
- Managing container lifecycle.

kubelet communicates with the runtime through the Container Runtime Interface (CRI).

Remember:

```
API Server
    |
    v
  kubelet
    |
    v
Container Runtime
    |
    v
  Container
```

### **8.3 kube-proxy – Service networking**

kube-proxy is traditionally responsible for implementing Kubernetes Service networking on nodes.

It watches Service and EndpointSlice information and configures networking rules.

These rules help direct traffic to the correct backend Pods.

Depending on the cluster, networking may instead be implemented by an alternative such as an eBPF-based CNI solution.

### **8.4 CNI – Container networking**

CNI stands for Container Network Interface.

It provides the networking integration used when Pods are created and removed.

For example:

- Assigning Pod IP addresses.
- Configuring Pod network interfaces.
- Setting up network connectivity.
- Enabling communication between Pods.

Examples of networking solutions include:

- Calico
- Cilium
- Flannel

**Remember the difference:**

| Component         | Responsibility                                              |
| ----------------- | ----------------------------------------------------------- |
| kubelet           | Ensures assigned Pods are running                           |
| Container Runtime | Runs containers                                             |
| CNI               | Configures Pod networking                                   |
| kube-proxy        | Implements Service traffic forwarding in traditional setups |

# **SESSION 4 – The most important practical example**

# **What happens internally when I execute&#x20;**`kubectl create deployment`**?**

This is the section I recommend spending the most classroom time on.

We will use this command:

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

Our requirement:

- Application: Nginx.
- Container image: nginx.
- Number of replicas: 2.
- Kubernetes cluster: 1 Control Plane + 2 Worker Nodes.

## **9. Understand the complete Deployment request flow**

## **Deployment creation – 12 steps**

Follow the arrows from top to bottom.

## **1**

**Administrator**

Executes kubectl create deployment

## **2**

**kubectl**

Sends HTTP request to API Server

## **3**

**API Server**

Authenticates, authorizes and validates request

## **4**

**etcd**

Stores the Deployment object

## **5**

**Deployment Controller**

Creates a ReplicaSet

## **6**

**ReplicaSet Controller**

Creates 2 Pod objects

## **7**

**Scheduler**

Selects suitable worker nodes for the Pods

## **8**

**kubelet**

Notices Pods assigned to its node

## **9**

**Container Runtime**

Pulls nginx image and creates containers

## **10**

**CNI**

Configures Pod networking

## **11**

**kubelet**

Monitors Pods and reports their status

## **12**

**API Server / etcd**

Stores updated status information

Now let's understand every step in detail.

## **10. Step-by-step internal explanation**

### **Step 1 – Administrator executes the command**

```
kubectl create deployment nginx --image=nginx --replicas=2
```

What are we telling Kubernetes?

"We need an application named nginx, using the nginx image, with two replicas."

At this point, no container has been started.

### **Step 2 – kubectl communicates with API Server**

kubectl reads your Kubernetes connection configuration from:

```
~/.kube/config
```

This file contains information such as:

- Kubernetes cluster endpoint.
- Authentication information.
- Current context.
- User credentials or references to authentication plugins.

kubectl sends an API request to the API Server.

Conceptually:

```
kubectl
   |
   | HTTP API request
   |
   v
API Server
```

### **Step 3 – API Server validates the request**

The API Server performs:

1. Authentication.
2. Authorization.
3. Admission control.
4. API object validation.

If the request is accepted, it proceeds to persistence.

### **Step 4 – Deployment is saved in etcd**

The API Server persists the Deployment specification in etcd.

Conceptually, Kubernetes has recorded:

```
Deployment:
  name: nginx
  replicas: 2
  image: nginx
```

This is a simplified representation, not the complete stored Deployment object.

**Important teaching point:**

At this stage, the Deployment exists in the Kubernetes API, but the actual application containers might not exist yet.

### **Step 5 – Deployment Controller creates ReplicaSet**

The Deployment Controller continuously watches Deployment objects.

It notices:

```
Deployment: nginx
Desired replicas: 2
```

It creates a ReplicaSet to manage the required Pods.

The relationship:

```
Deployment
    |
    v
ReplicaSet
```

Why do we need ReplicaSet?

Because Deployment manages application rollout and ReplicaSet maintains the desired number of Pods.

### **Step 6 – ReplicaSet Controller creates two Pods**

The ReplicaSet Controller notices:

```
Desired replicas = 2
Current replicas = 0
```

It creates two Pod objects.

```
Deployment: nginx
       |
       v
ReplicaSet: nginx-xxxxx
       |
       +----------------+
       |                |
       v                v
     Pod 1            Pod 2
```

These Pods are API objects at this stage.

They have not necessarily started running on worker nodes.

### **Step 7 – Scheduler selects worker nodes**

Now the Scheduler notices that two Pods need scheduling.

Suppose our cluster has:

```
Control Plane
     |
     |
     +----------------------+
     |                      |
     v                      v
Worker Node 1          Worker Node 2
```

The Scheduler evaluates available resources and scheduling rules.

For this example, assume:

```
Pod 1 ---> Worker Node 1
Pod 2 ---> Worker Node 2
```

The Scheduler records the node assignments through the API Server.

The Pods now have node assignments.

**Remember:** Scheduler does not create the containers.

### **Step 8 – kubelet notices the assigned Pods**

Each worker node has its own kubelet.

Worker Node 1 kubelet notices:

```
Pod 1 is assigned to my node.
I need to make sure this Pod runs.
```

Worker Node 2 kubelet notices:

```
Pod 2 is assigned to my node.
I need to make sure this Pod runs.
```

kubelet obtains the Pod specification from the API Server.

### **Step 9 – Container Runtime starts the container**

kubelet communicates with the container runtime through CRI.

The runtime performs the necessary work:

1. Checks whether the image is available locally.
2. Downloads the image if necessary.
3. Creates the Pod sandbox.
4. Starts the application container.

For example:

```
Worker Node 1

kubelet
   |
   v
containerd
   |
   v
Pull nginx image
   |
   v
Create Pod sandbox
   |
   v
Start nginx container
```

The same process happens on Worker Node 2.

### **Step 10 – CNI configures networking**

The Pod needs network connectivity.

The container runtime invokes the configured CNI plugin as part of Pod network setup.

For example:

```
Pod 1 ---> 10.244.1.10
Pod 2 ---> 10.244.2.10
```

These IP addresses are illustrative only.

The CNI plugin configures the required networking for each Pod.

### **Step 11 – kubelet monitors the application**

kubelet monitors the container and Pod lifecycle.

It reports information such as:

- Pod phase.
- Container state.
- Container readiness.
- Container restart information.
- Node health.

### **Step 12 – Kubernetes updates status**

The API Server receives status updates from kubelet and persists the relevant state in etcd.

Now you execute:

```
kubectl get pods -o wide
```

Example output:

```
NAME                     READY   STATUS    NODE
nginx-7d8b49557c-a1b2c   1/1     Running   worker-1
nginx-7d8b49557c-d3e4f   1/1     Running   worker-2
```

Your two replicas are running!

Deployment completed

# **SESSION 5 – What happens when I create a Kubernetes Service?**

Now comes the networking part.

Students often understand Deployment but get confused about Service.

Explain this scenario:

We have successfully created two Nginx Pods.

```
Pod 1: 10.244.1.10
Pod 2: 10.244.2.10
```

Question:

**How can another application access these Pods?**

Can users directly depend on Pod IP addresses?

Not reliably.

Why?

Because Pods are temporary.

If a Pod crashes and gets replaced, the replacement can have a different IP address.

We need a stable way to access application Pods.

That is why we need a Kubernetes Service.

## **11. What is a Service?**

A Service provides a stable network endpoint for a group of Pods.

Imagine this:

**NGINX SERVICE**

# **10.96.0.10**

Example ClusterIP

Traffic forwarded to eligible endpoints

**Pod 1**

10.244.1.10

**Pod 2**

10.244.2.10

Instead of accessing individual Pod IP addresses, applications access the Service.

The Service selects Pods using labels.

## **12. Create a Service – Execute this command**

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

What does this command mean?

| Parameter        | Meaning                                   |
| ---------------- | ----------------------------------------- |
| expose           | Create a Service for an existing resource |
| deployment nginx | Use the nginx Deployment                  |
| --port=80        | Service port                              |
| --target-port=80 | Application container port                |
| --type=NodePort  | Expose the Service through a node port    |

We can also use:

```
kubectl create service nodeport nginx --tcp=80:80
```

For this example, the generated Service selector should match the Deployment's `app=nginx` Pod labels. Always verify it.

## **13. What happens internally when we create the Service?**

This is the complete internal flow.

## **Service creation – Internal flow**

### **1**

**Administrator**

Executes kubectl expose deployment nginx

### **2**

**API Server**

Validates the Service request

### **3**

**etcd**

Stores the Service object

### **4**

**EndpointSlice Controller**

Finds matching Pods using the Service selector

### **5**

**EndpointSlice**

Stores eligible backend endpoint information

### **6**

**kube-proxy**

Watches Service and EndpointSlice changes

### **7**

**Node networking**

Installs or updates traffic forwarding rules

### **8**

**Client**

Accesses the Service using its IP or DNS name

### **9**

**Networking**

Forwards traffic to an eligible backend Pod

Let's understand the most important parts.

### **Step 1 – Service request reaches API Server**

You execute:

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

kubectl sends a Service creation request to the API Server.

### **Step 2 – Service object is stored**

The API Server validates and stores the Service in etcd.

The Service contains information such as:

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

This is an illustrative example. Kubernetes normally assigns the NodePort automatically if you don't specify it.

### **Step 3 – EndpointSlice Controller finds matching Pods**

This is a very important internal mechanism.

The Service has a selector:

```
selector:
  app: nginx
```

The EndpointSlice Controller looks for Pods with this matching label.

For example:

```
Pod 1:
app=nginx

Pod 2:
app=nginx
```

Both Pods match.

The controller creates or updates EndpointSlice objects containing the backend endpoint information.

Conceptually:

```
Service: nginx
     |
     v
EndpointSlice
     |
     +----------------+
     |                |
     v                v
   Pod 1            Pod 2
10.244.1.10       10.244.2.10
```

**Remember:**

The Service does not directly create or start Pods.

The EndpointSlice Controller maintains the list of eligible backend endpoints.

### **Step 4 – kube-proxy updates networking rules**

kube-proxy watches Service and EndpointSlice changes.

It updates node networking rules so traffic destined for the Service can be forwarded to eligible backend Pods.

In traditional implementations, these rules may use:

- iptables.
- IPVS.
- Modern nftables mode.

Some clusters use alternative networking implementations, such as eBPF-based data planes, instead of kube-proxy.

### **Step 5 – Client accesses the Service**

Now another application can access:

```
http://nginx.default.svc.cluster.local
```

Or from outside the cluster, with NodePort:

```
http://WORKER_NODE_IP:30080
```

The Service networking implementation forwards the traffic to an eligible backend Pod.

The exact packet path depends on the networking implementation and cluster configuration.

# **SESSION 6 – How does actual user traffic reach the Nginx container?**

This is where we connect Deployment, Service, Pods and networking together.

## **14. Understand the complete application architecture**

**USER / BROWSER**

http\://WORKER_NODE_IP:30080

**WORKER NODE**

NodePort: 30080

Node networking rules

**NGINX SERVICE**

# **ClusterIP: 10.96.0.10**

Service port: 80

One eligible backend selected

Backend A

**NGINX POD 1**

10.244.1.10:80

Backend B

**NGINX POD 2**

10.244.2.10:80

Let's explain what happens:

1. User sends an HTTP request to the worker node IP and NodePort.
2. The node's networking rules handle the incoming traffic.
3. Traffic is forwarded towards the Service's eligible backend Pods.
4. One backend Pod receives the request.
5. Nginx processes the request.
6. The response travels back to the user.

Important: Kubernetes Service traffic distribution is not necessarily equal request-by-request round-robin. The networking implementation determines how connections or flows are distributed.

## **15. Understand the three important Service types**

| Service type | Purpose                                               | Example                         |
| ------------ | ----------------------------------------------------- | ------------------------------- |
| ClusterIP    | Internal cluster access                               | Backend application to database |
| NodePort     | Expose Service on node IP and port                    | External testing                |
| LoadBalancer | Provision or integrate with an external load balancer | Production application exposure |

[ClusterIP vs NodePort vs LoadBalancer vs Ingress - Red Hat Learning Community](https://images.openai.com/static-rsc-4/-cXcZtSfkB9FEvx1TtYmszAw6dThsO35aESXy1q_WWcvKtYGRc7EjStvFqoZ6t4cLf8Y5dgIF2Ln9Ql2m9W9P2J81gk7E9k_t11aXlSbe3XSupVdkiVtD1JSj9k_g836QuI7SASG4tYAsxLpvtq0_nySf0zzKb5tXCRUVy0aGuA?purpose=inline)

[Basic Networking | Kaizen Dorks](https://images.openai.com/static-rsc-4/2DQ8-EFlpGRDkJT7Gzw-xni_NeIzhcf79vS86LgKP6M_nN8tZl4OrZfzw8EcquPocLaUGXA425p0FU_NRgTjEIFkGaA0rTqiuVa79Br2yC2yQYeMpnkyM0SwHsqON1sDdvZNiSyFCgc6jViiY3fmUNqjWLTmdPDKWA7TktufEbA?purpose=inline)

[Getting started with Kubernetes Services - Spectro Cloud](https://images.openai.com/static-rsc-4/9q9PtIuPLnk1AGFr44cGg-Bfrv81EHwAE-WwlzN4IoCx2KdCwM9dQR4nym4dqzkzXT8y_vPB_mtkfUwJCpLqMvnMxpGD_Ah0TpmXVnZqbfD8HZ_BU7wFM3xBEHG2lhDemr8E0lqcZ2MLIbmGHSHp-TDPpsDzbKLIVYRrBp8gTkI?purpose=inline)

9

### **ClusterIP**

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Only reachable through the cluster networking.

### **NodePort**

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

Exposes the Service on a port on each eligible node, subject to node networking and firewall configuration.

Default NodePort range is generally:

```
30000–32767
```

### **LoadBalancer**

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=LoadBalancer
```

In a supported environment, Kubernetes integrates with a load balancer implementation or cloud provider to provision an external load balancer.

# **SESSION 7 – What happens when a Pod crashes?**

This is an excellent real-world production scenario.

Imagine we have:

```
Deployment: nginx
Desired replicas: 2

Pod 1: Running
Pod 2: Running
```

Suddenly Pod 1 crashes.

What happens?

## **16. Internal failure recovery**

**Initial state**

Pod 1 Running

Pod 2 Running

**Pod 1 crashes**

Container failure or Pod termination

**ReplicaSet Controller**

Observes that only one replica remains

**Creates replacement Pod**

Scheduler assigns a node if needed

**Desired state restored**

Pod 2 Running

New Pod Running

### **Important distinction: Container crash vs Pod deletion**

Students must understand this difference.

**Scenario A: Container crashes inside a Pod**

- kubelet detects the container termination.
- Depending on the Pod restart policy, kubelet asks the runtime to restart it.
- For a normal Deployment, the restart policy is `Always`.

**Scenario B: Pod gets deleted**

- ReplicaSet Controller notices that the desired Pod count is not maintained.
- It creates a replacement Pod.
- Scheduler assigns it to a suitable node if it is not already assigned.

**Scenario C: Worker Node becomes unavailable**

- Node Controller detects the node health problem.
- The node may become `NotReady`.
- Pod eviction and replacement behavior follows Kubernetes node-failure mechanisms and configured tolerations/timeouts.

A replacement Pod does not necessarily start immediately. Scheduling resources and node health matter.

# **SESSION 8 – Complete practical lab for students**

Now let students perform the entire workflow themselves.

## **17. Execute the lab**

### **Step 1: Create a Deployment**

```
kubectl create deployment nginx \
  --image=nginx \
  --replicas=2
```

### **Step 2: Check the Deployment**

```
kubectl get deployments
```

### **Step 3: Check ReplicaSet**

```
kubectl get replicasets
```

### **Step 4: Check Pods**

```
kubectl get pods -o wide
```

### **Step 5: Check Pod labels**

```
kubectl get pods --show-labels
```

### **Step 6: Describe Deployment**

```
kubectl describe deployment nginx
```

Ask students to identify:

- Desired replicas.
- Available replicas.
- Image.
- Pod selector.
- Events.

### **Step 7: Create a Service**

```
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --type=NodePort
```

### **Step 8: Check Service**

```
kubectl get services
```

### **Step 9: Check EndpointSlices**

```
kubectl get endpointslices
```

### **Step 10: Describe Service**

```
kubectl describe service nginx
```

Ask students to identify:

- Service IP.
- Service type.
- Port.
- TargetPort.
- NodePort.
- Selector.
- Endpoints.

### **Step 11: Check the relationship between Pods and Services**

```
kubectl get pods --show-labels
kubectl get service nginx -o yaml
kubectl get endpointslices -o wide
```

### **Step 12: Test the application**

If you are using a cluster where the worker node IP is reachable:

```
kubectl get nodes -o wide
kubectl get service nginx
```

Open:

```
http://WORKER_NODE_IP:NODE_PORT
```

If you are using Minikube:

```
minikube service nginx --url
```

The availability of this command depends on your cluster environment.

# **SESSION 9 – Make students remember Kubernetes forever**

## **18. One complete story to remember**

Tell your students this story.

Imagine you are the CEO of a manufacturing company.

You want to manufacture 100 products.

You give an instruction to the receptionist.

| Kubernetes            | Manufacturing company                     |
| --------------------- | ----------------------------------------- |
| kubectl               | You giving instructions                   |
| API Server            | Receptionist                              |
| Authentication        | Security verification                     |
| Authorization         | Permission checking                       |
| Admission Control     | Company policy                            |
| etcd                  | Company records                           |
| Deployment Controller | Production manager                        |
| ReplicaSet Controller | Quantity supervisor                       |
| Scheduler             | Factory allocation manager                |
| Worker Node           | Factory                                   |
| kubelet               | Factory supervisor                        |
| Container Runtime     | Machine operator                          |
| Container             | Actual product manufacturing process      |
| CNI                   | Factory connectivity                      |
| Service               | Common customer access point              |
| EndpointSlice         | List of available production destinations |
| kube-proxy            | Traffic distribution mechanism            |

Now tell them:

**You don't go to the factory and manually start each machine. You tell the company what you want, and the management system coordinates the work.**

That is Kubernetes.

## **19. The complete Kubernetes flow in one diagram**

## **Kubernetes – End-to-end architecture**

**ADMINISTRATOR**

kubectl create deployment / expose

**API SERVER**

Authentication · Authorization · Admission

**etcd**

Persists Kubernetes objects and state

**CONTROL PLANE CONTROLLERS**

Deployment Controller

ReplicaSet Controller

Create and maintain desired resources

**SCHEDULER**

Assigns Pods to suitable worker nodes

**WORKER 1**

kubelet

Runtime

**Pod 1**

Nginx

**WORKER 2**

kubelet

Runtime

**Pod 2**

Nginx

**SERVICE**

Stable network access to eligible Pods

**USER ACCESSES APPLICATION**

One technical detail to reinforce: the diagram is a conceptual sequence, not a single synchronous chain. Kubernetes components independently watch API objects and reconcile their responsibilities.

# **SESSION 10 – Test whether students understood the internals**

Use these questions in class. Ask students to answer without looking at the notes.

**Kubernetes architecture quiz**

0/10 answered

**1. Which component receives requests from kubectl?**

Scheduler

API Server

kubelet

etcd

**2. Where is Kubernetes cluster state persisted?**

Docker

kubelet

etcd

Scheduler

**3. Who creates the ReplicaSet for a Deployment?**

Deployment Controller

kube-proxy

Container Runtime

CNI

**4. Who maintains the desired number of Pods?**

API Server

ReplicaSet Controller

Scheduler

kube-proxy

**5. Who selects the worker node for a Pod?**

kubelet

etcd

Scheduler

CNI

**6. Who communicates with the container runtime?**

kubelet

Scheduler

etcd

Deployment Controller

**7. Who configures Pod networking?**

etcd

CNI plugin

Deployment Controller

Scheduler

**8. What maintains the backend endpoint information for a Service?**

Deployment Controller

Node Controller

EndpointSlice Controller

Scheduler

**9. What provides a stable network endpoint for Pods?**

ReplicaSet

Service

Container

Node

**10. If a Pod is deleted, who creates a replacement to maintain two replicas?**

kube-proxy

API Server

ReplicaSet Controller

CNI

Submit answers

# **20. Five statements students should never forget**

1. **kubectl does not directly create containers.** It communicates with the API Server.
2. **API Server does not schedule Pods.** Scheduler selects the worker node.
3. **Scheduler does not start containers.** kubelet and the container runtime handle execution.
4. **Service does not create Pods.** It provides a stable endpoint and selects eligible backends.
5. **Kubernetes continuously reconciles state.** Controllers work to maintain the desired state.

## **My recommended teaching sequence**

For beginners, teach this over three classroom sessions rather than explaining everything in one sitting.

| Class | Topics                                                                | Practical outcome                |
| ----- | --------------------------------------------------------------------- | -------------------------------- |
| Day 1 | Architecture, Control Plane, etcd, API Server, Controllers, Scheduler | Understand Deployment creation   |
| Day 2 | Worker Nodes, kubelet, Runtime, CNI, Pod lifecycle                    | Create and troubleshoot Pods     |
| Day 3 | Services, EndpointSlices, kube-proxy, traffic flow, failure recovery  | Expose Nginx and test networking |

**The most effective classroom exercise:** Before showing students the answer, execute the Deployment command and ask them to draw the internal flow from kubectl to API Server to etcd to Controllers to Scheduler to kubelet to container runtime.

Then create the Service and ask them to draw how traffic reaches the Nginx Pods.

If they can draw both flows and explain the responsibility of each component without referring to notes, they have understood the Kubernetes fundamentals rather than just memorized kubectl commands.

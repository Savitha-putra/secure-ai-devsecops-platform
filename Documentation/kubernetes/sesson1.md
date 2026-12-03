Because of the high volume of requirements (25 hands-on tasks, 25 home mini projects, and 25+ Q&A), **Session 1** will be delivered in **three parts** (Part A, Part B, and Part C) to ensure maximum depth and prevent output truncation.

---

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 1 — Kubernetes Architecture & Cluster Installation

### 1. Session Goal
- Understand core Kubernetes architecture (Control Plane vs. Worker Nodes).
- Successfully set up and interact with a local Kubernetes cluster using Minikube or Killercoda.
- Master essential `kubectl` imperative commands for cluster inspection and resource querying.
- Verify cluster health and core component status.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: Container Orchestration & Kubernetes Architecture Overview |
| 0:15–0:40 | Concept Demo: Control Plane Components (`api-server`, `etcd`, `controller-manager`, `scheduler`) & Worker Nodes (`kubelet`, `kube-proxy`, container runtime) |
| 0:40–1:40 | Hands-on: 25 Killercoda / Minikube Tasks (`kubectl` Mastery & Cluster Setup) |
| 1:40–1:55 | Mini Project Review & Industry Task Discussion |
| 1:55–2:00 | Recap and Session 2 Preview (Pods & Deployments) |

### 3. Industry Task
**Cluster Bootstrap & Health Verification:**
"Your platform engineering team has provisioned a new Kubernetes environment on Minikube/AWS EKS. Ops has asked you to verify that the cluster control plane is healthy, check all system namespaces and worker nodes, and use `kubectl` CLI commands to extract node resource details and cluster version metadata before application deployments begin."

### 4. Core Concepts
- **Control Plane:** The brain of the cluster responsible for global decisions (scheduling, detecting/responding to cluster events). Key components: API Server, `etcd` (cluster store), Controller Manager, and Scheduler.
- **Worker Node:** The machine (VM/physical) that runs your containerized workloads. Key components: Kubelet, Kube-Proxy, and Container Runtime (e.g., Docker, containerd).
- **Minikube / EKS:** Local development cluster vs managed cloud Kubernetes service.
- **`kubectl`:** The command-line tool for communicating with the Kubernetes API server.

### 5. 25 Killercoda / Minikube Hands-On Tasks
*Target Platform: [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes) or Local Minikube*

| # | Task Name | Killercoda / Minikube Lab | Prerequisites | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake / Failure Point |
|:---|:---|:---|:---|:---|:---|:---|:---|
| 1 | Check kubectl Version | Local / Playground | Terminal access | `kubectl version --client` | Displays client version details | `kubectl version` | Expecting server version when cluster isn't running yet |
| 2 | Start Minikube Cluster | Local Minikube / [Equivalent Lab] | Minikube installed | `minikube start` | Starts local single-node cluster | `minikube status` | Insufficient RAM/CPU allocation in VM |
| 3 | Verify Cluster Info | Local / Playground | Running cluster | `kubectl cluster-info` | Outputs control plane & DNS service URLs | `kubectl cluster-info dump` | Wrong kubeconfig context active |
| 4 | List Cluster Nodes | Local / Playground | Running cluster | `kubectl get nodes` | Lists worker/control plane nodes as Ready | `kubectl describe node` | Nodes stuck in NotReady due to CNI plugin issues |
| 5 | Inspect Node Details | Local / Playground | Node running | `kubectl describe node minikube` | Outputs detailed hardware & status metadata | `kubectl get nodes -o wide` | Getting overwhelmed by massive JSON/YAML output |
| 6 | View All Namespaces | Local / Playground | Cluster access | `kubectl get namespaces` | Lists default, kube-system, kube-public | `kubectl get ns` | Looking for namespaced resources in the wrong namespace |
| 7 | List System Pods | Local / Playground | Cluster access | `kubectl get pods -n kube-system` | Lists CoreDNS, etcd, kube-apiserver pods | `kubectl get pods --all-namespaces` | Forgetting the `-n kube-system` flag |
| 8 | Imperative Run Pod | Local / Playground | Namespace access | `kubectl run nginx-pod --image=nginx` | Creates a standalone Nginx pod | `kubectl get pods` | Assuming imperative pods have self-healing scaling |
| 9 | Check Pod Status | Local / Playground | Pod created | `kubectl get pods` | Shows pod running status and age | `kubectl get pods -o wide` | Checking status before container image pulls completely |
| 10 | Inspect Pod Metadata | Local / Playground | Pod running | `kubectl describe pod nginx-pod` | Displays events, IP, and container state | `kubectl get pod nginx-pod -o yaml` | Trying to edit describe output directly |
| 11 | View Pod Logs | Local / Playground | Pod running | `kubectl logs nginx-pod` | Outputs Nginx access/error logs | `kubectl logs nginx-pod --tail=10` | Running logs on a pod that hasn't started its container |
| 12 | Exec into Pod Shell | Local / Playground | Pod running | `kubectl exec -it nginx-pod -- sh` | Opens interactive shell inside container | `whoami` | Forgetting `--` separator between kubectl args and container command |
| 13 | Port Forwarding | Local / Playground | Pod running | `kubectl port-forward nginx-pod 8080:80` | Forwards local port to container port | `curl localhost:8080` | Terminating the port-forward process prematurely |
| 14 | Delete Pod Imperatively | Local / Playground | Pod running | `kubectl delete pod nginx-pod` | Deletes the standalone pod | `kubectl get pods` | Expecting Kubernetes to recreate a standalone pod automatically |
| 15 | Create Deployment | Local / Playground | Cluster access | `kubectl create deployment web-app --image=nginx --replicas=2` | Creates a Deployment with 2 replicas | `kubectl get deployments` | Typo in image name causing `ImagePullBackOff` |
| 16 | Scale Deployment | Local / Playground | Deployment active | `kubectl scale deployment web-app --replicas=4` | Scales pod replica count up to 4 | `kubectl get pods` | Expecting immediate scaling without waiting for scheduler |
| 17 | Expose Deployment | Local / Playground | Deployment active | `kubectl expose deployment web-app --type=NodePort --port=80` | Creates a NodePort service | `kubectl get services` | Confusing ClusterIP with NodePort accessibility |
| 18 | Access Service URL | Minikube | Service exposed | `minikube service web-app --url` | Returns accessible local browser URL | `curl $(minikube service web-app --url)` | Running `minikube service` outside Minikube environment |
| 19 | Output YAML Manifest | Local / Playground | Deployment active | `kubectl get deployment web-app -o yaml` | Dumps full declarative YAML specification | `kubectl get deploy web-app -o json` | Trying to apply raw uncleaned YAML directly without pruning status |
| 20 | Dry Run Manifest Gen | Local / Playground | Cluster access | `kubectl create deployment test --image=nginx --dry-run=client -o yaml` | Generates clean YAML without creating resource | `kubectl apply --dry-run=client` | Running dry-run with server-side conflicts |
| 21 | Label a Resource | Local / Playground | Pod active | `kubectl label pod <pod-name> env=production` | Attaches custom metadata label | `kubectl get pods --show-labels` | Applying duplicate conflicting label keys |
| 22 | Filter by Selector | Local / Playground | Labeled pods | `kubectl get pods -l env=production` | Filters resource lists by label selector | `kubectl get pods -l env!=production` | Incorrect label selector syntax |
| 23 | View Cluster Events | Local / Playground | Cluster access | `kubectl get events --sort-by='.metadata.creationTimestamp'` | Lists cluster activity timeline chronologically | `kubectl get events -w` | Missing critical warning events due to older timestamps |
| 24 | Delete Resource by YAML | Local / Playground | Manifest created | `kubectl delete -f deployment.yaml` | Deletes resources defined in manifest file | `kubectl get all` | Passing a file path that doesn't exist |
| 25 | Stop Minikube Cluster | Local Minikube | Minikube running | `minikube stop` | Gracefully stops local Kubernetes cluster | `minikube status` | Forgetting to stop local VMs, consuming host battery |

---

**Please reply “CONTINUE” to receive Part B: 25 Home Mini Projects.**

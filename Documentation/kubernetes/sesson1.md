Because of the high volume of requirements (25 hands-on tasks, 25 home mini projects, and 25+ Q&A), **Session 1** will be delivered in **three parts** (Part A, Part B, and Part C) to ensure maximum depth and prevent output truncation.

---

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 1 — Kubernetes Architecture & Cluster Installation

### 1. Session Goal
- Understand core Kubernetes architecture (Control Plane vs. Worker Nodes).
- Successfully set up and interact with a local Kubernetes cluster using Minikube or Killercoda.
- Master essential `kubectl` imperative commands for cluster inspection and resource querying.
- Verify cluster health and core component status.

In Kubernetes, a **Context** tells `kubectl` *which cluster* to talk to (and as which user), while a **Namespace** divides a single cluster into isolated virtual folders for organizing your workloads.

---

### 1. Context vs. Namespace (Simple Analogy)

Think of Kubernetes like an office building complex:

* **Cluster:** A specific office building (e.g., `kind-riyadh-airgap`, `kind-prod-lab`, or `eks-prod`).
* **User:** Your security badge/credentials (`kind-riyadh-airgap-admin`).
* **Namespace:** A specific department floor inside that building (e.g., `default`, `kube-system`, or `regulated-payments`).
* **Context:** A saved shortcut in your `~/.kube/config` file that bundles all three together:

$$\text{Context} = \text{Cluster} + \text{User} + \text{Default Namespace}$$



| Feature | Kubernetes Context | Kubernetes Namespace |
| --- | --- | --- |
| **Where it lives** | Locally on your laptop inside `~/.kube/config` | Inside the Kubernetes cluster (`etcd` database) |
| **What it selects** | Which **cluster** and **user** `kubectl` connects to (plus optional default namespace) | Which **logical partition** inside that cluster holds your Pods, Services, and Secrets |
| **Example names** | `kind-riyadh-airgap`, `kind-prod-lab`, `docker-desktop` | `default`, `kube-system`, `regulated-payments`, `lab-scenarios` |
| **If omitted** | Uses `current-context` from `~/.kube/config` | Defaults to the `default` namespace (unless your context specifies another) |

---

### 2. How to Check Which Context & Namespace You Are Currently In

Run these commands in your WSL2 Ubuntu terminal:

#### A. Check Your Active Context (Which Cluster You Are Talking To)

```bash
kubectl config current-context

```

*Example output:* `kind-prod-lab`

#### B. Check Your Active Namespace (Where Commands Run by Default)

```bash
kubectl config view --minify --output 'jsonpath={..namespace}'; echo

```

* **If it prints a name** (such as `lab-scenarios` or `regulated-payments`), all your `kubectl` commands automatically run inside that namespace.
* **If it prints a blank line**, your context has no custom namespace set, which means `kubectl` is using the **`default`** namespace.

#### C. View All Contexts, Clusters, and Namespaces in One Table

```bash
kubectl config get-contexts

```

*Example output:*

```text
CURRENT   NAME                  CLUSTER               AUTHINFO              NAMESPACE
*         kind-prod-lab         kind-prod-lab         kind-prod-lab         lab-scenarios
          kind-riyadh-airgap    kind-riyadh-airgap    kind-riyadh-airgap    regulated-payments

```

The row marked with an asterisk (`*`) under `CURRENT` shows both your active cluster and your active default namespace.

---

### 3. How to Switch Contexts or Namespaces Safely

| Goal | Command |
| --- | --- |
| **Switch to a different cluster/context** | `kubectl config use-context <context-name>` |
| **Change default namespace for current context** | `kubectl config set-context --current --namespace=<namespace-name>` |
| **Reset namespace back to `default**` | `kubectl config set-context --current --namespace=default` |
| **Run a single command in another namespace without switching** | `kubectl get pods -n <namespace-name>` |
| **List all namespaces in the current cluster** | `kubectl get namespaces` (or `kubectl get ns`) |

> **Production Safety Tip:** Always run `kubectl config current-context` and check your namespace before running `kubectl delete` or `kubectl apply`—especially when switching between local Kind clusters and staging/production clusters.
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
# Part B: 25 Home Mini Projects (Session 1: Kubernetes Architecture & Cluster Installation)

These mini-projects are designed for students to build a dedicated GitHub repository (`kubernetes-fundamentals-portfolio`) to showcase their early Kubernetes mastery and `kubectl` CLI proficiency.

---

### Part B1: Projects 1–12 (Cluster Inspection & Imperative Pod Management)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **Cluster Health Auditor** | Inspect cluster nodes and verify control plane component status. | Cluster bootstrapping validation. | Minikube / kubectl | Markdown health audit report. |
| **2** | **Namespace Explorer** | List, inspect, and filter system vs user namespaces. | Resource scoping & multi-tenancy basics. | Kubernetes Namespaces | Terminal output log and notes. |
| **3** | **Imperative Nginx Pod** | Launch a standalone Nginx pod using `kubectl run`. | Basic pod creation. | Nginx | Pod running confirmation screenshot. |
| **4** | **Pod Log Investigator** | Extract and filter logs from a running application pod. | Observability and troubleshooting. | Kubernetes Logs | Log capture text file. |
| **5** | **Interactive Pod Exec** | Execute an interactive shell inside a running container pod. | Debugging container filesystems. | Linux shell | Screenshot of `whoami` and `uname -a`. |
| **6** | **Local Port Forwarding** | Forward a local port directly to a pod port to test traffic. | Temporary traffic debugging. | Port-forwarding | Browser screenshot of Nginx welcome page. |
| **7** | **Imperative Multi-Replica Deploy** | Create a Deployment with 3 replicas using `kubectl create deployment`. | Declarative workload scaling introduction. | Kubernetes Deployments | `kubectl get pods` showing 3 running pods. |
| **8** | **Deployment Scaling Lab** | Scale a Deployment up to 5 replicas and down to 1 replica. | Managing workload capacity. | Deployment scaling | Timestamped scaling log history. |
| **9** | **Imperative Service Exposing** | Expose a Deployment via a NodePort service. | Basic cluster ingress. | NodePort Service | `kubectl get svc` output. |
| **10** | **Resource YAML Exporter** | Export a running deployment configuration into a clean YAML manifest using `-o yaml`. | Transitioning from imperative to declarative. | YAML Manifests | `deployment.yaml` file on GitHub. |
| **11** | **Dry-Run Manifest Generator** | Generate a Redis deployment YAML without deploying it using `--dry-run=client`. | Infrastructure-as-Code best practices. | YAML Dry-Run | Generated manifest file. |
| **12** | **Cluster Events Watcher** | Stream live cluster events using `kubectl get events -w`. | Real-time cluster monitoring. | Kubernetes Events | Terminal event capture log. |

---

### Part B2: Projects 13–25 (Advanced kubectl Mastery & Node Management)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Label Selector Filtering** | Attach custom labels to pods and filter resource lists using `-l`. | Resource organization and labeling standards. | Labels & Selectors | Filtered `kubectl get pods` output. |
| **14** | **JSONPath Output Query** | Use JSONPath formatting to extract specific pod IP addresses via `kubectl get`. | Advanced scripting and automation. | JSONPath | Bash command snippet and output. |
| **15** | **Custom Output Formatting** | Create custom tabular views using `custom-columns` formatting in `kubectl`. | Tailored cluster reporting. | Kubectl Custom Columns | Custom table output log. |
| **16** | **Node Resource Inspector** | Describe a worker node to audit allocatable CPU, memory, and system conditions. | Capacity planning and hardware auditing. | Node Describing | Node capacity Markdown report. |
| **17** | **Imperative Resource Deletion** | Delete pods, deployments, and services using imperative CLI commands. | Resource lifecycle management. | Kubernetes CLI | Teardown verification log. |
| **18** | **Dry-Run Service Creation** | Generate a LoadBalancer service manifest using client-side dry-run. | Declarative networking setup. | Service YAML | Service manifest file. |
| **19** | **Pod Deletion & Recreation Test** | Delete a pod managed by a Deployment and observe self-healing recreation. | Understanding self-healing controllers. | ReplicaSets | Chronological event timeline report. |
| **20** | **Cluster Version Audit** | Extract precise client and server version metadata from the API server. | Environment auditing and compatibility checks. | Version inspection | Version details JSON output. |
| **21** | **API Resource Discovery** | List all available API resources and supported verbs using `kubectl api-resources`. | Discovering cluster capabilities. | API Discovery | Resource list documentation. |
| **22** | **Explain Command Explorer** | Use `kubectl explain` to examine pod spec fields and documentation offline. | Self-documented infrastructure workflows. | Kubectl Explain | Markdown reference notes. |
| **23** | **Context and Config Manager** | Inspect kubeconfig settings and active cluster contexts. | Multi-cluster management. | Kubeconfig | Config file snippet. |
| **24** | **Imperative Job Execution** | Run a one-off batch job pod using `kubectl run --rm` with auto-cleanup. | Batch processing workflows. | Kubernetes Jobs | Job completion execution logs. |
| **25** | **Capstone: Kubernetes Intro** | A structured GitHub repository containing manifests, CLI notes, and health audit reports. | **Resume Portfolio Artifact.** | All Session 1 Tools | Professional GitHub Repository. |

---

### 🚀 LinkedIn/GitHub Details for Session 1

**GitHub Repo Structure:**
```text
kubernetes-fundamentals-portfolio/
├── README.md
├── 01-cluster-health-audit/
├── 03-imperative-pods/
├── 10-exported-manifests/
└── 25-capstone-intro/
```

**LinkedIn Post Template:**
> 🚀 **Day 1 of my Kubernetes Journey: Cluster Architecture & Kubectl Mastery!**
> 
> I just kicked off my Kubernetes training, diving deep into Control Plane vs. Worker Node architecture and mastering the `kubectl` CLI!
> 
> **Key Achievements:**
> ⚙️ Bootstrapped and verified a local Kubernetes cluster using Minikube.
> 🛠️ Mastered imperative pod creation, scaling, and port-forwarding.
> 📊 Explored namespaces, node resource audits, and live event tracking.
> 
> 🍌 *[Insert Screenshot: Terminal showing healthy cluster nodes and running pods]*
> 
> Check out my configuration labs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 2: Pods, Deployments, and Scaling! ☸️
> 
> #Kubernetes #DevOps #CloudNative #K8s #ContainerOrchestration #LearningInPublic #TechPortfolio

---

# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 1)

This final part of **Session 1** covers interview-level technical questions regarding Kubernetes architecture, `kubectl` mastery, and control plane components, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Architecture & kubectl)

#### **Category 1: Kubernetes Architecture & Control Plane**
1. **Q: What are the core components of the Kubernetes Control Plane?**
   - **A:** The Control Plane consists of the **API Server** (`kube-apiserver`), the cluster datastore (**`etcd`**), the **Controller Manager** (`kube-controller-manager`), and the **Scheduler** (`kube-scheduler`).
2. **Q: What is the role of `etcd` in a Kubernetes cluster?**
   - **A:** `etcd` is a consistent and highly-available distributed key-value store used as Kubernetes' ultimate backing store for all cluster data, configuration state, and metadata.
3. **Q: What does the `kube-apiserver` do?**
   - **A:** It is the front end for the Kubernetes control plane, exposing the Kubernetes API REST endpoints and handling all administrative requests from `kubectl` or controllers.
4. **Q: What is the function of the `kube-scheduler`?**
   - **A:** It watches for newly created pods with no assigned node and selects an optimal, resource-available worker node for them to run on.
5. **Q: What components run on every Worker Node in a Kubernetes cluster?**
   - **A:** Each worker node runs the **Kubelet** (node agent), **Kube-Proxy** (network proxy for routing services), and a **Container Runtime** (e.g., Docker, containerd, CRI-O).

#### **Category 2: Kubectl CLI Mastery**
6. **Q: What command do you use to check the health and status of cluster nodes?**
   - **A:** `kubectl get nodes`
7. **Q: How do you view all pods running across all namespaces in a cluster?**
   - **A:** `kubectl get pods --all-namespaces` (or `-A`).
8. **Q: How do you inspect detailed configuration and recent events for a failing pod?**
   - **A:** `kubectl describe pod <pod_name>`
9. **Q: What command outputs the full YAML configuration of a running deployment?**
   - **A:** `kubectl get deployment <deployment_name> -o yaml`
10. **Q: How do you open an interactive shell inside a running container pod?**
    - **A:** `kubectl exec -it <pod_name> -- sh` (or `bash`).
11. **Q: What is the purpose of the `--dry-run=client` flag when generating resources?**
    - **A:** It allows you to generate a clean, valid YAML manifest on your local machine without actually sending the request to create the resource on the cluster.
12. **Q: How do you filter pods by custom labels using `kubectl`?**
    - **A:** Using the `-l` flag: `kubectl get pods -l env=production`.
13. **Q: What command streams live logs from a pod container?**
    - **A:** `kubectl logs -f <pod_name>`
14. **Q: How do you forward a local port directly to a pod for testing?**
    - **A:** `kubectl port-forward <pod_name> 8080:80`
15. **Q: Where does `kubectl` look for cluster connection credentials by default?**
    - **A:** In the user's home directory under `~/.kube/config` (the kubeconfig file).

#### **Category 3: Namespaces & Resource Scoping**
16. **Q: What are Kubernetes Namespaces, and why are they used?**
    - **A:** Namespaces provide a mechanism for isolating cluster resources within a single physical cluster, enabling multi-tenancy, environment separation (dev/staging/prod), and resource quota scoping.
17. **Q: Which system namespace houses core cluster components like CoreDNS and `etcd`?**
    - **A:** `kube-system`
18. **Q: How do you create a new namespace imperatively?**
    - **A:** `kubectl create namespace <namespace_name>`
19. **Q: How do you run a command against a specific namespace without changing your default context?**
    - **A:** Using the `-n` flag: `kubectl get pods -n <namespace_name>`.
20. **Q: What resources are *not* namespaced in Kubernetes?**
    - **A:** Cluster-wide resources such as `Nodes`, `PersistentVolumes`, `Namespaces`, and `ClusterRoles`.

#### **Category 4: Troubleshooting & Scenarios**
21. **Q: You run `kubectl get pods` and see a pod stuck in `Pending` state. What does this mean?**
    - **A:** The scheduler cannot assign the pod to any node, usually due to insufficient CPU/memory resources, missing persistent volumes, or node selector constraints.
22. **Q: You try to run a `kubectl` command and receive a "The connection to the server localhost:8080 was refused" error. What is wrong?**
    - **A:** Your local cluster is not running (e.g., Minikube is stopped), or your kubeconfig context is misconfigured.
23. **Q: How do you check recent cluster-wide events in chronological order?**
    - **A:** `kubectl get events --sort-by='.metadata.creationTimestamp'`
24. **Q: What command provides offline CLI documentation for any Kubernetes resource field?**
    - **A:** `kubectl explain <resource_name>.<field>` (e.g., `kubectl explain pod.spec`).
25. **Q: How do you switch your active `kubectl` context to another cluster?**
    - **A:** `kubectl config use-context <context_name>`

---

### 8. LinkedIn Posting Template (Session 1 Completion)
> ☸️ **Kubernetes Journey — Session 1 Completed!**
> 
> Just wrapped up the foundational session of my Kubernetes training course! Moving from Docker to orchestration, I explored the core architecture that powers modern cloud-native infrastructure.
> 
> **Key Achievements:**
> ⚙️ Mastered Control Plane (`api-server`, `etcd`, `scheduler`) vs. Worker Node architecture.
> 🛠️ Bootstrapped a local Kubernetes cluster using Minikube.
> 📊 Mastered `kubectl` CLI commands for pod creation, scaling, logging, and cluster health auditing.
> 
> 🍌 *[Insert Screenshot: Terminal showing healthy cluster nodes and running pod deployments]*
> 
> Check out my cluster configuration labs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 2: Pods, Deployments, and Scaling! 🚀
> 
> #Kubernetes #DevOps #CloudNative #K8s #ContainerOrchestration #LearningInPublic #TechPortfolio

---

### 9. GitHub Documentation Snippet
*Copy this section into your `kubernetes-fundamentals-portfolio` repository README.*

```markdown
# Kubernetes Architecture & Cluster Lab

## 📌 Overview
This repository contains my cluster inspection notes, imperative labs, and `kubectl` CLI mastery exercises for **Session 1**.

## 🛠️ Key Engineering Practices Demonstrated
- **Cluster Bootstrapping:** Setting up and verifying local Kubernetes nodes via Minikube.
- **Imperative Management:** Launching pods, scaling deployments, and exposing services via CLI.
- **Observability:** Extracting logs, auditing node capacities, and streaming live cluster events.
- **Resource Scoping:** Navigating namespaces and managing kubeconfig contexts.

## 🚀 Key Kubectl Commands Reference
| Task | Command |
|------|---------|
| Check Nodes | `kubectl get nodes -o wide` |
| View System Pods | `kubectl get pods -n kube-system` |
| Describe Pod | `kubectl get pod <pod> -o yaml` |
| Port Forward | `kubectl port-forward pod/name 8080:80` |

## 📂 Repository Structure
- `/01-cluster-health-audit`: Node and control plane inspection.
- `/03-imperative-pods`: Standalone pod management logs.
- `/10-exported-manifests`: Clean YAML manifests generated via dry-run.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Cluster Management** | Cannot start or verify local Minikube cluster health. | Successfully bootstraps cluster and verifies node readiness. | Manages multi-context kubeconfigs and inspects deep control plane components. |
| **Kubectl Proficiency** | Struggles with basic pod queries and log extraction. | Executes imperative pod runs, scales deployments, and checks logs fluently. | Uses advanced JSONPath filtering, dry-run manifest generation, and custom column outputs. |
| **Hands-On Completion** | Completed < 10 Killercoda/Minikube tasks. | Completed 20+ tasks. | Completed all 25+ tasks with automated logs. |
| **GitHub Portfolio** | Missing code samples or unstructured repo. | Well-structured repo with clean README files. | Comprehensive portfolio featuring detailed terminal logs and exported YAML templates. |

**Total Score: /20**

***
Here are the complete solutions, step-by-step implementation commands, and expected outputs for all **25 mini projects** from Session 1. This acts as the master answer key for students or your GitHub portfolios before moving to Session 2.

---

### Project 1: Cluster Health Auditor
* **Objective:** Inspect cluster nodes and verify control plane component status.
* **Solution / Steps:**
  1. Check the statuses of all nodes:
     ```bash
     kubectl get nodes
     ```
  2. Verify the status of control-plane component pods running in the system namespace:
     ```bash
     kubectl get pods -n kube-system
     ```
  3. Run a general diagnostics cluster check:
     ```bash
     kubectl cluster-info
     ```

---

### Project 2: Namespace Explorer
* **Objective:** List, inspect, and filter system vs user namespaces.
* **Solution / Steps:**
  1. List all active namespaces:
     ```bash
     kubectl get namespaces
     ```
  2. Inspect details of the default namespace:
     ```bash
     kubectl describe namespace default
     ```
  3. Create a custom sandbox namespace to separate your training work:
     ```bash
     kubectl create namespace dev-sandbox
     ```

---

### Project 3: Imperative Nginx Pod
* **Objective:** Launch a standalone Nginx pod using `kubectl run`.
* **Solution / Steps:**
  1. Spin up the pod in the `dev-sandbox` namespace:
     ```bash
     kubectl run nginx-test-pod --image=nginx:alpine -n dev-sandbox
     ```
  2. Verify that the pod status shifts to "Running":
     ```bash
     kubectl get pods -n dev-sandbox
     ```

---

### Project 4: Pod Log Investigator
* **Objective:** Extract and filter logs from a running application pod.
* **Solution / Steps:**
  1. Stream logs from the pod to generate baseline activity data:
     ```bash
     kubectl logs nginx-test-pod -n dev-sandbox
     ```
  2. Save the log output directly into a local file for reporting:
     ```bash
     kubectl logs nginx-test-pod -n dev-sandbox > /tmp/nginx-logs.txt
     ```

---

### Project 5: Interactive Pod Exec
* **Objective:** Execute an interactive shell inside a running container pod.
* **Solution / Steps:**
  1. Execute a command inside the running Nginx container to check its kernel version:
     ```bash
     kubectl exec -it nginx-test-pod -n dev-sandbox -- uname -a
     ```
  2. Start an interactive terminal session to browse files:
     ```bash
     kubectl exec -it nginx-test-pod -n dev-sandbox -- sh
     # Type 'exit' to return to host
     ```

---

### Project 6: Local Port Forwarding
* **Objective:** Forward a local port directly to a pod port to test traffic.
* **Solution / Steps:**
  1. Bind a local host port to container port 80:
     ```bash
     kubectl port-forward nginx-test-pod -n dev-sandbox 8080:80
     ```
  2. Open a separate terminal window and curl the service:
     ```bash
     curl http://localhost:8080
     ```

---

### Project 7: Imperative Multi-Replica Deploy
* **Objective:** Create a Deployment with 3 replicas using `kubectl create deployment`.
* **Solution / Steps:**
  1. Spin up a multi-replica HTTPD server:
     ```bash
     kubectl create deployment web-apache --image=httpd:alpine --replicas=3 -n dev-sandbox
     ```
  2. Verify the 3 pods are scheduled and running:
     ```bash
     kubectl get deployment web-apache -n dev-sandbox
     ```

---

### Project 8: Deployment Scaling Lab
* **Objective:** Scale a Deployment up to 5 replicas and down to 1 replica.
* **Solution / Steps:**
  1. Scale up:
     ```bash
     kubectl scale deployment web-apache --replicas=5 -n dev-sandbox
     kubectl get pods -n dev-sandbox
     ```
  2. Scale down to a single instance:
     ```bash
     kubectl scale deployment web-apache --replicas=1 -n dev-sandbox
     ```

---

### Project 9: Imperative Service Exposing
* **Objective:** Expose a Deployment via a NodePort service.
* **Solution / Steps:**
  1. Expose the `web-apache` deployment on port 80:
     ```bash
     kubectl expose deployment web-apache --type=NodePort --port=80 --name=apache-svc -n dev-sandbox
     ```
  2. Fetch the assigned NodePort:
     ```bash
     kubectl get svc apache-svc -n dev-sandbox
     ```

---

### Project 10: Resource YAML Exporter
* **Objective:** Export a running deployment configuration into a clean YAML manifest.
* **Solution / Steps:**
  1. Export the active configuration to a file:
     ```bash
     kubectl get deployment web-apache -n dev-sandbox -o yaml > /tmp/apache-deployment.yaml
     ```
  2. View and clean the file of runtime metadata status block:
     ```bash
     grep -v "status:" /tmp/apache-deployment.yaml
     ```

---

### Project 11: Dry-Run Manifest Generator
* **Objective:** Generate a Redis deployment YAML without deploying it.
* **Solution / Steps:**
  1. Generate dry-run resource definition:
     ```bash
     kubectl create deployment cache-redis --image=redis:alpine --dry-run=client -o yaml > redis-deploy.yaml
     ```
  2. Confirm the file `redis-deploy.yaml` has been written successfully.

---

### Project 12: Cluster Events Watcher
* **Objective:** Stream live cluster events using `kubectl get events -w`.
* **Solution / Steps:**
  1. Run the live watch in your terminal:
     ```bash
     kubectl get events -w -n dev-sandbox
     ```
  2. Open a second terminal, execute `kubectl run test --image=nginx -n dev-sandbox`, and watch the first terminal capture Scheduled, Pulling, Pulled, and Started events in real-time.

---

### Project 13: Label Selector Filtering
* **Objective:** Attach custom labels to pods and filter resource lists using `-l`.
* **Solution / Steps:**
  1. Apply labels to your running pods:
     ```bash
     kubectl label pod nginx-test-pod env=prod tier=frontend -n dev-sandbox
     ```
  2. Retrieve only pods possessing the specific production tag:
     ```bash
     kubectl get pods -l env=prod -n dev-sandbox
     ```

---

### Project 14: JSONPath Output Query
* **Objective:** Use JSONPath formatting to extract specific pod IP addresses.
* **Solution / Steps:**
  1. Run the query targeting the pod:
     ```bash
     kubectl get pod nginx-test-pod -n dev-sandbox -o jsonpath='{.status.podIP}'
     ```
  2. **Expected Output:** An IP address (e.g., `10.244.0.5`).

---

### Project 15: Custom Output Formatting
* **Objective:** Create custom tabular views using `custom-columns` formatting in `kubectl`.
* **Solution / Steps:**
  1. Format command to display name and status fields:
     ```bash
     kubectl get pods -n dev-sandbox -o custom-columns=POD_NAME:.metadata.name,STATUS:.status.phase
     ```

---

### Project 16: Node Resource Inspector
* **Objective:** Describe a worker node to audit allocatable CPU and memory.
* **Solution / Steps:**
  1. List node names: `kubectl get nodes`
  2. Describe Node and filter to view allocated CPU and memory percentages:
     ```bash
     kubectl describe node | grep -A 5 "Allocated resources"
     ```

---

### Project 17: Imperative Resource Deletion
* **Objective:** Delete pods, deployments, and services using imperative CLI commands.
* **Solution / Steps:**
  1. Delete resources:
     ```bash
     kubectl delete svc apache-svc -n dev-sandbox
     kubectl delete deployment web-apache -n dev-sandbox
     kubectl delete pod nginx-test-pod -n dev-sandbox
     ```

---

### Project 18: Dry-Run Service Creation
* **Objective:** Generate a LoadBalancer service manifest using client-side dry-run.
* **Solution / Steps:**
  1. Execute dry-run generate command:
     ```bash
     kubectl create service loadbalancer redis-svc --tcp=6379:6379 --dry-run=client -o yaml > redis-svc.yaml
     ```
  2. Review the clean file output of `redis-svc.yaml`.

---

### Project 19: Pod Deletion & Recreation Test
* **Objective:** Delete a pod managed by a Deployment and observe self-healing replication.
* **Solution / Steps:**
  1. Create a quick deployment:
     ```bash
     kubectl create deployment heal-test --image=nginx --replicas=2 -n dev-sandbox
     ```
  2. Get pod name: `kubectl get pods -n dev-sandbox`
  3. Delete one pod:
     ```bash
     kubectl delete pod <pod-name-from-previous-step> -n dev-sandbox
     ```
  4. Immediately check pods: The Deployment controller has automatically scheduled a replacement to maintain the desired count of 2.

---

### Project 20: Cluster Version Audit
* **Objective:** Extract precise client and server version metadata from the API server.
* **Solution / Steps:**
  1. Execute:
     ```bash
     kubectl version -o json
     ```

---

### Project 21: API Resource Discovery
* **Objective:** List all available API resources and supported verbs.
* **Solution / Steps:**
  1. Discover resource endpoints:
     ```bash
     kubectl api-resources --namespaced=true
     ```

---

### Project 22: Explain Command Explorer
* **Objective:** Use `kubectl explain` to examine pod spec fields and documentation.
* **Solution / Steps:**
  1. Drill down into the container specifications structure:
     ```bash
     kubectl explain pod.spec.containers.image
     ```

---

### Project 23: Context and Config Manager
* **Objective:** Inspect kubeconfig settings and active cluster contexts.
* **Solution / Steps:**
  1. View active configurations:
     ```bash
     kubectl config view
     ```
  2. Get current active connection context:
     ```bash
     kubectl config current-context
     ```

---

### Project 24: Imperative Job Execution
* **Objective:** Run a one-off batch job pod with auto-cleanup.
* **Solution / Steps:**
  1. Create a one-off run with `--rm`:
     ```bash
     kubectl run temp-worker --image=alpine --rm -it -n dev-sandbox -- echo "Task Completed!"
     ```
  2. The terminal runs the container, prints `Task Completed!`, and safely terminates, deleting the pod instance automatically.

---

### Project 25: Capstone: Kubernetes Intro
* **Objective:** Structure and push your Session 1 learning assets into a dedicated GitHub portfolio.
* **Solution / Steps:**
  1. Run the following on your workstation:
     ```bash
     mkdir -p k8s-session1-portfolio/manifests
     cd k8s-session1-portfolio
     cp /tmp/apache-deployment.yaml manifests/
     # Write README.md summarizing commands learned
     git init
     git add .
     git commit -m "feat: complete K8s session 1 labs"
     # Add remote URL and git push
     ```

---

Whenever you're ready, reply **"NEXT"** to proceed to **Session 2: Pods, Deployments, and Scaling!**
**SESSION 1 COMPLETE.**



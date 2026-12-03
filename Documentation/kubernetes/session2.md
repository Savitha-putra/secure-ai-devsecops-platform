# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 2 — Pods, Deployments, and Scaling

### 1. Session Goal
- Master the design, anatomy, and lifecycle of Kubernetes Pods and Deployments.
- Write raw, declarative YAML manifests for Pods, multi-container Pods, and multi-replica Deployments from scratch.
- Understand the role of ReplicaSets in ensuring high availability and self-healing.
- Execute declarative operations using `kubectl apply` and perform scaling actions.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: The Declarative Paradigm & Anatomy of a Pod vs. Deployment Manifest |
| 0:15–0:40 | Concept Demo: ReplicaSet controllers, selector matching, and multi-container patterns (sidecar) |
| 0:40–1:40 | Hands-on: 25 Tasks (Declarative YAML Writing, Deployment Management, Scaling) |
| 1:40–1:55 | Mini Project Review: Real-world microservice scaling scenarios |
| 1:55–2:00 | Recap and Session 3 Preview (Rolling Updates & Health Probes) |

### 3. Industry Task
**The Microservice Migration Strategy:**
"The development team has provided a Python Flask API that must run alongside a Redis cache container. Your task is to write a declarative multi-container Pod manifest for the local dev test, then design a highly available, declarative Deployment manifest with 3 replicas for the production deployment. This ensures that the frontend pods are correctly matched to the backend endpoints using label selectors."

### 4. Core Concepts
- **Pod:** The smallest deployable computing unit in Kubernetes. It contains one or more containers (e.g., helper containers/sidecars) sharing network, storage, and a lifecycle.
- **Deployment:** A declarative manager that handles stateless application lifecycles. It utilizes an underlying **ReplicaSet** to maintain a specific number of healthy, running Pod replicas.
- **Labels & Selectors:** Labels are key-value pairs attached to resources (like Pods). Selectors use these labels to construct logical queries (used by ReplicaSets to monitor Pods).
- **Declarative Approach:** Managing infrastructure through state files (`kubectl apply -f file.yaml`) instead of imperative run commands.

---

### 5. 25 Killercoda / Minikube Hands-On Tasks
*Target Platform: [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes) or Local Minikube*

| # | Task Name | Prerequisites | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake / Failure Point |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Dry-Run Pod Manifest Gen | Running cluster | `kubectl run api-pod --image=python:3.9-slim --dry-run=client -o yaml > pod.yaml` | Saves template YAML locally | `cat pod.yaml` | Accidentally leaving out the output redirected operator `>` |
| 2 | Customize Pod Manifest | `pod.yaml` created | Add labels (`app: api`, `tier: backend`) under `metadata.labels` | Formatted labels added to spec | `grep -A 2 "labels" pod.yaml` | Messy indentation causing YAML parse errors |
| 3 | Apply Declarative Pod | Modified `pod.yaml` | `kubectl apply -f pod.yaml` | Pod created on the API server | `kubectl get pods` | Using `kubectl create` instead of `kubectl apply` |
| 4 | Dry-Run Deployment Gen | Running cluster | `kubectl create deployment web-deploy --image=nginx:alpine --dry-run=client -o yaml > deploy.yaml` | YAML file generated | `cat deploy.yaml` | Confusing Deployment manifests with simple Pod manifests |
| 5 | Inspect Replica specifications | `deploy.yaml` created | Look for `replicas: 1` in the manifest | Manifest displays 1 replica | `grep "replicas" deploy.yaml` | Assuming the default replica count is something other than 1 |
| 6 | Edit Replica Counts | `deploy.yaml` created | Edit `deploy.yaml` manually and change `replicas:` to `3` | Replicas count is now 3 | `grep "replicas" deploy.yaml` | Modifying replicas in the wrong YAML block level |
| 7 | Apply Deployment Manifest | `deploy.yaml` created | `kubectl apply -f deploy.yaml` | Deployment with 3 pods created | `kubectl get deploy,pods` | Applying file while in the wrong working directory |
| 8 | View Created ReplicaSet | Deployment running | `kubectl get replicaset` (or `rs`) | Displays active RS with target counts | `kubectl describe rs` | Believing that you need to manually construct ReplicaSets |
| 9 | Audit RS-to-Pod Selectors | Deployment running | `kubectl get rs -o wide` | Shows selectors used for tracking | `kubectl get pods --show-labels` | Selectors in deploy spec mismatching Pod labels |
| 10 | Scale Deployment via CLI | Deployment running | `kubectl scale deployment web-deploy --replicas=5` | Instantly initiates 2 new pods | `kubectl get pods` | Using imperative scaling for declarative workflows permanently |
| 11 | Audit Scale in Manifest | Scaled via CLI | Compare local file to running resource | Manifest file still shows old replica count | `cat deploy.yaml` | Failing to update files after imperative CLI modifications |
| 12 | Declarative Scaling | `deploy.yaml` created | Change replicas to 2 in `deploy.yaml` and run `kubectl apply -f deploy.yaml` | Deployment scales down to 2 | `kubectl get pods` | Mismatching active spec states |
| 13 | Multi-Container Pod Setup | Running cluster | Create `multi-pod.yaml` containing a primary web app and a sidecar container | Spec file created with 2 container entries | `cat multi-pod.yaml` | Using identical ports on containers in the same Pod |
| 14 | Deploy Multi-Container Pod| `multi-pod.yaml` created| `kubectl apply -f multi-pod.yaml` | Single pod starts with 2 running containers | `kubectl get pod <name>` (shows 2/2 ready) | Creating separate Pod profiles instead of nesting |
| 15 | View Multi-Pod Logs | Multi-pod running | `kubectl logs <pod-name> -c <container-name>` | Output of specific container is printed | `kubectl logs <pod-name>` (fails without `-c`) | Omitting the `-c` container name flag |
| 16 | Exec into Sidecar | Multi-pod running | `kubectl exec -it <pod-name> -c <sidecar-name> -- sh` | Opens prompt in secondary container | `ps aux` | Executing into the wrong container layer |
| 17 | Self-Healing Pod test | Deployment running | Run `kubectl delete pod <one-managed-pod>` | Immediately schedules recreation | `kubectl get pods -w` | Deleting the deployment itself instead of an isolated pod |
| 18 | Force Delete for Speeds | Pod running | `kubectl delete pod <pod-name> --force --grace-period=0` | Instantly removes the pod | `kubectl get pods` | Running force delete on crucial stateful workloads |
| 19 | Check Spec Discrepancy | Running cluster | Run `kubectl diff -f deploy.yaml` | Computes diff comparison on resources | CLI prints difference stdout | Running diff command on non-existent files |
| 20 | Label Deployments | Deployment running | `kubectl label deployment web-deploy release=stable` | Applies metadata tag | `kubectl get deploy --show-labels` | Forgetting to specify the resource type |
| 21 | List Pod IP endpoints | Deployment running | `kubectl get pods -o custom-columns=NAME:.metadata.name,IP:.status.podIP` | Neatly shows internal IP endpoints | Outputs custom text table | Pod status showing pending (missing IPs) |
| 22 | Simulate Nodes Drainage | Multi-node cluster | `kubectl drain <node-name> --ignore-daemonsets --force` | Deployment pods reschedule to other nodes | `kubectl get pods -o wide` | Draining the only available node in a single-node setup |
| 23 | Uncordon Node | Node drained | `kubectl uncordon <node-name>` | Returns node to schedule capability | `kubectl get nodes` | Failing to uncordon after maintenance tasks |
| 24 | Explaining Deployment fields | Local | `kubectl explain deployment.spec.template` | Displays schema reference documentation | Text block displayed | Mistyping hierarchy paths |
| 25 | Session Work Cleanup | Running cluster | `kubectl delete -f deploy.yaml && kubectl delete -f pod.yaml && kubectl delete -f multi-pod.yaml` | Safely removes all session resources | `kubectl get all` | Accidentally leaving resource files running on shared environments |

***

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Session 2: Pods, Deployments, and Scaling)

These home mini-projects are designed to transition students from basic imperative commands to intermediate-level declarative automation. Students will build and showcase these projects in a dedicated GitHub repository (`kubernetes-workloads-portfolio`).

---

### Projects 1–13: Core Pods, Labels, and Multi-Container Patterns

#### 1. The Declarative Webserver Pod
* **One-Line Summary:** Deploy a single static HTML page running on an Nginx pod configured entirely via raw YAML.
* **DevOps Value:** Master raw YAML syntax parsing, dry-run commands, and basic pod structures.
* **Stack Used:** Kubernetes, Nginx, YAML.
* **Deliverable:** A file named `01-pod-nginx.yaml` committed to GitHub.
* **GitHub Repo Structure:** `/01-nginx-pod/pod.yaml`
* **Screenshot/Demo Idea:** Browser displaying the Nginx homepage after executing a `kubectl port-forward`.
* **LinkedIn Post Caption:**
```text
🚀 DevOps Lab 1 Complete: Built a custom static webserver pod using raw Kubernetes YAML from scratch! Mastered syntax validation and local port forwarding. Check out my manifest repository on GitHub! #Kubernetes #DevOps #YAML #LearningInPublic
```

#### 2. The Python App dry-run Builder
* **One-Line Summary:** Generate a Python FastAPI pod manifest without executing it on the live API server.
* **DevOps Value:** Perfecting CLI automation pipelines and local file scaffolding.
* **Stack Used:** Python, FastAPI, `kubectl`.
* **Deliverable:** Manifest `02-fastapi-dryrun.yaml`.
* **GitHub Repo Structure:** `/02-python-dryrun/fastapi-pod.yaml`
* **Screenshot/Demo Idea:** Code block showing the dry-run CLI command alongside the generated YAML output.
* **LinkedIn Post Caption:**
```text
🐳 Creating manifests manually is slow and error-prone. Today I automated my workflow using dry-run generation commands to spin up a Python FastAPI pod scaffold! #Automation #InfrastructureAsCode #Kubernetes
```

#### 3. The Isolated Multi-Namespace Deployment
* **One-Line Summary:** Deploy identical pods across two distinct namespaces (`dev` and `prod`).
* **DevOps Value:** Understanding environment boundaries, tenant isolation, and namespace context settings.
* **Stack Used:** Kubernetes, Alpine.
* **Deliverable:** Namespace setup scripts and two deployment commands.
* **GitHub Repo Structure:** `/03-namespaces/setup.sh`
* **Screenshot/Demo Idea:** Running `kubectl get pods -A` showing pods running in parallel namespaces.
* **LinkedIn Post Caption:**
```text
🛡️ Environment isolation is crucial. I successfully isolated my dev and prod workloads using distinct namespaces to prevent development accidents in production clusters! #DevOps #Security #MultiTenancy #K8s
```

#### 4. The Log Stream Auditor
* **One-Line Summary:** Deploy a busybox container that generates custom application logs and streams them to host-captured text files.
* **DevOps Value:** Understanding log redirection, log persistence, and live process inspection.
* **Stack Used:** Bash, Busybox, Kubernetes.
* **Deliverable:** Executable capture scripts and log manifest configuration files.
* **GitHub Repo Structure:** `/04-log-audit/` containing `busybox-pod.yaml` and `capture.sh`.
* **Screenshot/Demo Idea:** Execution terminal displaying flowing logs and local log outputs.
* **LinkedIn Post Caption:**
```text
📊 Container observability checked! Set up an automated logger pod and used tailing scripts to pipeline live container logs. Essential troubleshooting tool unlocked! #Observability #SRE #Docker #Kubernetes
```

#### 5. The Pod Spec Documenter
* **One-Line Summary:** Use `kubectl explain` recursively to build a custom markdown spec template.
* **DevOps Value:** Self-documenting processes and reading official schemas directly from the cluster interface.
* **Stack Used:** Kubernetes API, Markdown.
* **Deliverable:** A detailed reference sheet of pod spec fields.
* **GitHub Repo Structure:** `/05-specs/spec-reference.md`
* **Screenshot/Demo Idea:** Visual representation of nested specification hierarchies.
* **LinkedIn Post Caption:**
```text
🧠 No more looking up schemas! Decoded K8s specs from the command line using recursive explain commands. Built a custom cheat sheet for faster YAML composition! #LearnDevOps #Kubernetes #CareerGrowth
```

#### 6. The Multi-Tier Label Routing Lab
* **One-Line Summary:** Deploy 4 pods with combinations of labels (`tier=frontend`, `tier=backend`) and retrieve them selectively.
* **DevOps Value:** Mastering selective targeting, metadata architecture, and logical grouping queries.
* **Stack Used:** Kubernetes, Alpine.
* **Deliverable:** Manifest files containing the configured metadata labels.
* **GitHub Repo Structure:** `/06-labels/` containing `frontend-pod.yaml` and `backend-pod.yaml`.
* **Screenshot/Demo Idea:** Terminal output of `kubectl get pods --show-labels`.
* **LinkedIn Post Caption:**
```text
🏷️ Structured my first metadata grouping strategy in Kubernetes! Tagged distinct application tiers and queried endpoints using logical label selectors. #CloudNative #InfrastructureAsCode #DevOps
```

#### 7. The Shared Volume Multi-Container Pod (Sidecar Pattern)
* **One-Line Summary:** Design a single Pod containing a primary webserver and a sidecar that writes logs to a shared mount.
* **DevOps Value:** Mastering multi-container designs, ephemeral shared storage configurations, and inter-container mounts.
* **Stack Used:** Nginx, Debian, Kubernetes.
* **Deliverable:** Multi-container pod manifest configuration.
* **GitHub Repo Structure:** `/07-sidecar/pod-spec.yaml`
* **Screenshot/Demo Idea:** Sidecar population of webpage logs viewed on webserver terminal.
* **LinkedIn Post Caption:**
```text
🐳 Unlocked the Sidecar Pattern! Deployed a multi-container pod where a logging sidecar collects metrics generated by Nginx via a shared, in-memory mount layer. #CloudNative #KubernetesArchitecture #Microservices
```

#### 8. Standalone Redis Cache with Custom Ports
* **One-Line Summary:** Deploy a persistent caching engine running with non-standard configurations and connection endpoints.
* **DevOps Value:** Managing application port mappings, configurations, and isolated container execution.
* **Stack Used:** Redis, Alpine.
* **Deliverable:** Pod definition file `08-redis-custom.yaml`.
* **GitHub Repo Structure:** `/08-redis/pod.yaml`
* **Screenshot/Demo Idea:** Execution output showing active `redis-cli` connection.
* **LinkedIn Post Caption:**
```text
⚡ Caching layer containerized! Successfully configured and deployed a Redis caching engine with custom startup overrides using raw K8s declarative YAML specs. #Database #Redis #NoSQL #Kubernetes
```

#### 9. The Fail-Stop Pod Diagnostics
* **One-Line Summary:** Deploy a broken pod that crashes immediately and inspect why it enters `CrashLoopBackOff`.
* **DevOps Value:** Deep diagnosing of startup commands, runtime variables, and failure logs.
* **Stack Used:** Alpine, Kubernetes API.
* **Deliverable:** Root-cause analysis report summarizing findings.
* **GitHub Repo Structure:** `/09-diagnostics/` containing `broken-pod.yaml` and `report.md`.
* **Screenshot/Demo Idea:** Output of `kubectl get pods` showing `CrashLoopBackOff` status.
* **LinkedIn Post Caption:**
```text
🚨 Mastered Troubleshooting! Intentionally deployed a crashing pod to study how Kubernetes processes exit codes and triggers restart back-offs. #SiteReliability #CloudInfrastructure #DevOps
```

#### 10. The Dynamic Environment Injector
* **One-Line Summary:** Run an Alpine container that prints custom environment configs passed through the spec.
* **DevOps Value:** Environment variable abstraction, container configuration, and Twelve-Factor App compliance.
* **Stack Used:** Alpine, K8s spec.
* **Deliverable:** Manifest injecting dynamic variables.
* **GitHub Repo Structure:** `/10-env-injector/pod.yaml`
* **Screenshot/Demo Idea:** Log dump reflecting evaluated environmental parameters.
* **LinkedIn Post Caption:**
```text
⚙️ Practice Twelve-Factor app config! I containerized an app and dynamically injected connection endpoints using environment variables via K8s specs. #DevOpsEngineer #CloudArchitecture #SoftwareEngineering
```

#### 11. Multi-Port Service Endpoint Pod
* **One-Line Summary:** Deploy an Nginx pod configured to expose both HTTP (80) and HTTPS (443) endpoints.
* **DevOps Value:** Configuring multi-channel communications and container port specs.
* **Stack Used:** Nginx, Kubernetes.
* **Deliverable:** Pod spec configuration file.
* **GitHub Repo Structure:** `/11-multiport/pod.yaml`
* **Screenshot/Demo Idea:** Ports output listed cleanly in resource details list.
* **LinkedIn Post Caption:**
```text
🌐 Set up multi-port exposing today! Configured standard HTTP and secure HTTPS listener ports on Nginx workloads using a single, unified declarative pod spec. #Networking #WebServices #Security #K8s
```

#### 12. Host OS Network Sharing Pod
* **One-Line Summary:** Run a network auditing container sharing the host machine's routing table directly.
* **DevOps Value:** Low-level diagnostic deployment, networking overrides, and troubleshooting capabilities.
* **Stack Used:** Alpine, Linux routing.
* **Deliverable:** Spec configuration utilizing `hostNetwork: true`.
* **GitHub Repo Structure:** `/12-hostnet/pod.yaml`
* **Screenshot/Demo Idea:** Comparison of interfaces output displaying host adapter states.
* **LinkedIn Post Caption:**
```text
🔌 Network audits in action! Deployed a troubleshooting container leveraging the host machine's networking adapters directly to capture routing details. #SysAdmin #Kubernetes #Networking #Security
```

#### 13. System Resource Boundary Auditor
* **One-Line Summary:** Configure an Alpine pod with strict CPU and RAM usage ceilings.
* **DevOps Value:** Restricting container footprints, preventing host exhaustion, and capacity boundaries.
* **Stack Used:** Kubernetes constraints.
* **Deliverable:** Pod manifest specifying resources.
* **GitHub Repo Structure:** `/13-resources/pod.yaml`
* **Screenshot/Demo Idea:** Resource blocks displayed under pod metadata fields.
* **LinkedIn Post Caption:**
```text
🔒 No more resource hogging! Configured resource allocation baselines (limits and requests) on my workloads to protect host cluster health. #CloudNative #CapacityPlanning #SRE #Kubernetes
```

---

### Projects 14–25: Declarative Deployments, ReplicaSets, and Scaling

```
  +------------------+
  |    Deployment    |
  +--------+---------+
           | manages
  +--------v---------+
  |    ReplicaSet    |
  +--------+---------+
           | monitors
  +--------v---------+
  |   Active Pods    |  <-- Scaled Up / Down dynamically!
  +------------------+
```

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **14** | **Imperative-to-Declarative**| Convert an imperatively created deployment into clean, reusable declarative YAML. | Infrastructure-as-Code pipeline hygiene. | `kubectl`, YAML | Reusable Deployment file on GitHub. |
| **15** | **The Three-Replica Stack** | Deploy a multi-instance Nginx application with 3 active replicas. | High Availability & Load Isolation. | Nginx | Active Deployment status report. |
| **16** | **ReplicaSet Identity Lab** | Deploy a ReplicaSet, trace generated names, and understand naming algorithms. | Workspace debugging fundamentals. | ReplicaSets | Tracing matrix report document. |
| **17** | **The Self-Healing Demo** | Force-kill multiple running deployment pods and observe instant restoration. | Disaster recovery and resilience testing. | Kubernetes CLI | Timestamped event timeline logs. |
| **18** | **On-Demand Scale-Up** | Scale a deployment from 2 to 6 replicas on-demand and document resource allocations. | Load management & Capacity scaling. | Kubernetes | Execution commands and terminal capture. |
| **19** | **The Scaled Teardown** | Scale a deployment down to 0 replicas to simulate scheduled offline maintenance. | Resource savings & maintenance flows. | Kubernetes | Active pod count showing 0. |
| **20** | **The Orphaned Pod Claim** | Run a standalone pod, apply matching labels, and see a ReplicaSet claim it. | Understanding selector controller logic. | Kubernetes | Event tracing report. |
| **21** | **Multi-Env Config Set** | Create environment-specific overrides (Dev, Prod) for a web deployment. | Release management strategies. | YAML, Env | Dev and Prod deployment files. |
| **22** | **Zero-Downtime Replica Audit**| Inspect replica health, generation changes, and active deployment fields. | Workload analysis and status verification. | `kubectl` format | Detailed CLI diagnostics printout. |
| **23** | **CPU/RAM Limit Deploy** | Deploy a multi-instance stack running with CPU and RAM allocations. | Multi-tenant cluster stability. | Nginx, Resources | Hardened Deployment file. |
| **24** | **Deployment Selector Mismatch**| Purposely write mismatched deployment-template labels and debug the parse error. | Parsing error analysis. | Kubernetes Engine | Debugging resolution notes. |
| **25** | **Deployment Mastery Repo** | Create a complete workspace containing all Session 2 files, YAMLs, and reports. | **Ultimate Session 2 Portfolio.** | K8s Workloads | Clean GitHub repository structure. |

---

### 🚀 LinkedIn/GitHub Details for Projects 14–25

**GitHub Repo Structure (Complete Workloads Repository):**
```text
kubernetes-workloads-portfolio/
├── README.md
├── projects/
│   ├── 07-sidecar-logger/
│   │   └── pod-spec.yaml
│   ├── 15-three-replica-web/
│   │   └── deployment.yaml
│   └── 25-master-capstone/
│       └── manifests/
```

**LinkedIn Post Template (Session Workloads Capstone Completion):**
```text
🎓 DevOps Portfolio Milestone: Mastered Declarative Kubernetes Workloads! ☸️

Moved beyond manual scripts to advanced, production-ready declarative deployment setups!

Key Skills Gained:
✅ Multi-container Pod configuration utilizing the Sidecar pattern.
✅ Scaling stateless applications up and down dynamically.
✅ Enforcing memory/CPU boundaries to guarantee cluster stability.
✅ Tracing ReplicaSet controller loops for self-healing tests.

All configuration files and troubleshooting sheets are hosted in my GitHub repository:
🔗 [Insert GitHub Repository Link]

#Kubernetes #CloudNative #DevOps #SRE #PlatformEngineering #TechPortfolio #YAML
```

***

# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 2)

This final part of **Session 2** covers interview-level technical questions regarding Pod design, multi-container structures, Deployments, ReplicaSets, and scaling strategies, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Pods & Deployments)

#### **Category 1: Pod Anatomy & Multi-Container Patterns**
1. **Q: What is a Pod, and why does Kubernetes use it instead of running containers directly?**
   - **A:** A Pod is the smallest deployable unit in Kubernetes, acting as a wrapper for one or more closely coupled containers. Kubernetes uses Pods to share namespaces (Network, IPC, UTS) and storage volumes among those containers, allowing them to communicate via localhost and share storage easily.
2. **Q: How do containers inside the same Pod communicate with each other?**
   - **A:** They communicate using `localhost` on different port numbers since they share the same network namespace and IP address.
3. **Q: What is the "Sidecar" design pattern in Kubernetes Pods?**
   - **A:** A design pattern where a secondary container (the sidecar) runs alongside the primary application container to enhance or extend its functionality—such as a logging agent, data syncer, or proxy—without altering the primary application's source code.
4. **Q: What is an Init Container, and how does it differ from a standard App container?**
   - **A:** An Init Container runs to completion before any standard application containers start. It is used to run initialization scripts, database migrations, or dependency checks that must succeed before the main application starts.
5. **Q: What happens if one container in a multi-container Pod crashes but the other runs fine?**
   - **A:** The Kubelet will monitor the container states and, based on the Pod's `restartPolicy` (default: `Always`), it will automatically restart the failed container while keeping the other container running.

#### **Category 2: Deployments & ReplicaSets**
6. **Q: What is a Kubernetes Deployment, and what does it manage?**
   - **A:** A Deployment is a declarative resource that manages the lifecycle of stateless applications. It abstracts the management of **ReplicaSets**, which in turn manage the creation, scaling, update, and deletion of Pods.
7. **Q: What is the relationship between a Deployment and a ReplicaSet?**
   - **A:** A Deployment creates and manages a ReplicaSet to maintain the desired number of Pod replicas. When you update a Deployment (e.g., change the image version), the Deployment controller creates a new ReplicaSet and gradually shifts traffic to it.
8. **Q: How does a ReplicaSet identify which Pods to monitor and manage?**
   - **A:** It uses **Label Selectors** (defined in `spec.selector.matchLabels`) to track Pods whose labels match the selector query.
9. **Q: What happens to running Pods if a Deployment or ReplicaSet is deleted?**
   - **A:** By default, deleting a Deployment or ReplicaSet deletes all associated Pods. However, you can use the `--cascade=orphan` flag to delete the parent controller and leave the Pods running independently.
10. **Q: How do you verify the current number of running, desired, and updated replicas in a Deployment?**
    - **A:** Run `kubectl get deployment <deployment_name>` or `kubectl describe deployment <deployment_name>`.

#### **Category 3: Labels, Selectors, and Metadata**
11. **Q: What are Labels and Selectors, and why are they critical in Kubernetes?**
    - **A:** Labels are key-value pairs attached to objects (like Pods) to organize and select subsets of objects. Selectors are queries that resources (like ReplicaSets and Services) use to target and group labeled objects.
12. **Q: Can you apply more than one label to a single Pod?**
    - **A:** Yes, you can attach any number of custom labels to represent environment tiers, applications, release versions, and domains.
13. **Q: What is a "Selector Mismatch Error" during Deployment validation?**
    - **A:** It occurs if the labels specified in the Deployment's Pod template (`spec.template.metadata.labels`) do not match the labels specified in the Deployment selector block (`spec.selector.matchLabels`). The API server will reject this configuration.
14. **Q: How do you add a new label to an active, running Pod using the command line?**
    - **A:** `kubectl label pod <pod_name> env=staging`
15. **Q: What command retrieves all Pods in a namespace along with their associated labels?**
    - **A:** `kubectl get pods --show-labels`

#### **Category 4: Scaling Workloads**
16. **Q: What are the two primary ways to scale a Deployment in Kubernetes?**
   - **A:** **Imperatively** via the command line: `kubectl scale deployment <name> --replicas=5`. **Declaratively** by updating the `replicas` count inside your YAML manifest and running `kubectl apply -f <file>.yaml`.
17. **Q: What is the difference between manual scaling and autoscaling in K8s?**
    - **A:** Manual scaling requires user intervention to set the replica count. Autoscaling automatically adjusts replica counts based on metrics like CPU/RAM utilization using a Horizontal Pod Autoscaler (HPA).
18. **Q: What happens when you scale a Deployment down to 0 replicas?**
    - **A:** The controller terminates all running Pods associated with that Deployment, leaving the Deployment resource intact. This is useful for saving resources on non-critical dev stacks when not in use.
19. **Q: If a worker node goes offline, how does a Deployment ensure the desired replica count is maintained?**
    - **A:** The Controller Manager detects that Pods on the lost node are unreachable and schedules new replica instances on the remaining healthy worker nodes.
20. **Q: How does the Kubelet ensure a Pod's resource utilization does not exceed the node limits?**
    - **A:** It enforces the limits defined under `resources.limits` in the Pod spec, terminating containers with Out-Of-Memory (OOM) errors if they exceed specified memory constraints.

#### **Category 5: Troubleshooting & Declarative Workflow**
21. **Q: Why is the declarative workflow (`kubectl apply -f`) preferred over imperative runs (`kubectl run`)?**
    - **A:** Declarative management allows you to store your infrastructure configurations as code (YAML files) in Git repositories, facilitating version control, auditing, replication, and disaster recovery.
22. **Q: What command computes the differences between your local YAML file and the running cluster resource before applying it?**
    - **A:** `kubectl diff -f <filename>.yaml`
23. **Q: What does a status of `ImagePullBackOff` mean, and how do you debug it?**
    - **A:** It means Kubernetes cannot pull the specified container image, usually due to a typo in the image name/tag, or a missing image registry access secret. Debug by running `kubectl describe pod <pod_name>` and checking the Events block.
24. **Q: What does a status of `CrashLoopBackOff` indicate?**
    - **A:** It indicates that the container is repeatedly starting and crashing. Debug by inspecting the application logs using `kubectl logs <pod_name>` or `kubectl logs <pod_name> --previous` to find runtime exceptions.
25. **Q: How do you force-terminate a locked or non-responsive Pod instantly?**
    - **A:** `kubectl delete pod <pod_name> --force --grace-period=0`

---

### 8. LinkedIn Posting Template (Session 2 Completion)
> 🏗️ **Kubernetes workloads under control — Session 2 Completed!**
> 
> Moving from simple interactive command lines to declarative automation! Today, I mastered designing Pod architectures and managing highly-available stateless applications using Kubernetes Deployments and ReplicaSets.
> 
> **Key Achievements:**
> 📝 Wrote multi-container Pod specs implementing the Sidecar pattern for log isolation.
> 🔄 Set up self-healing multi-instance workloads controlled by ReplicaSets.
> ⚡ Practiced dynamic workload scaling, live spec diff audits, and troubleshooting image configurations.
> 
> 🍌 *[Insert Screenshot: Dynamic replica scaling verification logs]*
> 
> Check out my workload configuration blueprints and YAMLs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 3: Rolling Updates, Rollbacks, and Probes! 🚀
> 
> #Kubernetes #DevOps #SRE #PlatformEngineering #DeclarativeInfrastructure #CloudNative #K8s

---

### 9. GitHub Documentation Snippet
*Copy this section into your `kubernetes-workloads-portfolio` repository README.*

```markdown
# Kubernetes Declarative Workloads Lab

## 📌 Overview
This repository houses my declarative Pod specifications, multi-container sidecar implementations, high-availability deployments, and ReplicaSet configurations for **Session 2**.

## 🛠️ Key Engineering Practices Demonstrated
- **Declarative Operations:** Applying states via `kubectl apply -f`.
- **High Availability Workloads:** Defining Deployments with multiple running replica checkpoints.
- **Architectural Isolation:** Constructing multi-container sidecars sharing volume layers on `localhost`.
- **Infrastructure Auditing:** Running `kubectl diff` verification cycles before deploy runs.

## 🚀 Key Manifest Reference Table
| Workload File | Target API Version | Selector Match Label | Purpose |
|---------------|--------------------|----------------------|---------|
| `/01-nginx-pod/pod.yaml` | `v1` | `tier: frontend` | Single Webserver Instance |
| `/07-sidecar/pod-spec.yaml` | `v1` | `app: sidecar-logger`| Multi-container Logging Setup |
| `/15-three-replica-web/deployment.yaml`| `apps/v1` | `app: web-server` | 3-Replica High-Availability Stack |

## 📂 Repository Structure
- `/projects/01-nginx-pod`: Basic declarative single pods.
- `/projects/07-sidecar`: Multi-container sidecar pattern specs.
- `/projects/15-three-replica-web`: Declarative high-availability multi-instance setups.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Declarative Workflow** | Relies on imperative CLI runs; cannot construct raw YAML specifications. | Generates and applies declarative YAML specs using `kubectl apply`. | Leverages `kubectl diff` validation and structures clean, annotated manifests from scratch. |
| **Pod Architecture** | Unable to handle multi-container patterns or shared mounts. | Designs single pods and basic multi-container specs correctly. | Implements fully decoupled multi-container pods utilizing sidecar patterns and shared volume mounts. |
| **Deployment & RS Scaling** | Struggles with label selector routing; unable to scale workloads correctly. | Creates multi-instance Deployments and handles manual scaling tasks via CLI. | Designs high-availability Deployments with exact matching metadata selectors and structures dynamic scaling templates. |
| **Portfolio Documentation**| Messy files or missing readme explanations. | Organized directory structure with basic installation logs. | Enterprise-ready workspace with detailed troubleshooting reports, diff examples, and semantic file mapping. |

**Total Score: /20**

***
Here are the complete solutions, step-by-step commands, and manifest YAMLs for **all 25 mini-projects suggested in Session 2** (Pods, Deployments, and Scaling). 

---

### Project 1: The Declarative Webserver Pod
* **Solution:** Create `pod-nginx.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: static-webserver
    labels:
      tier: frontend
  spec:
    containers:
    - name: nginx
      image: nginx:alpine
      ports:
      - containerPort: 80
  ```
  Deploy and verify:
  ```bash
  kubectl apply -f pod-nginx.yaml
  kubectl port-forward static-webserver 8080:80
  ```

---

### Project 2: The Python App dry-run Builder
* **Solution:** Generate the dry-run file:
  ```bash
  kubectl run fastapi-app --image=python:3.9-slim --dry-run=client -o yaml > fastapi-pod.yaml
  ```

---

### Project 3: The Isolated Multi-Namespace Deployment
* **Solution:** Set up namespaces and deploy:
  ```bash
  # Create namespaces
  kubectl create namespace dev
  kubectl create namespace prod
  
  # Run pods in each
  kubectl run web-pod --image=nginx:alpine -n dev
  kubectl run web-pod --image=nginx:alpine -n prod
  ```

---

### Project 4: The Log Stream Auditor
* **Solution:** Create `busybox-pod.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: logger-pod
  spec:
    containers:
    - name: busybox
      image: busybox
      command: ["sh", "-c", "while true; do echo 'LOG_AUDIT_OK: '$(date); sleep 5; done"]
  ```
  Apply and redirect logs to a host file:
  ```bash
  kubectl apply -f busybox-pod.yaml
  kubectl logs logger-pod --tail=10 > audit-log.txt
  ```

---

### Project 5: The Pod Spec Documenter
* **Solution:** Extract deep schemas directly from the command-line interface:
  ```bash
  kubectl explain pod.spec.containers > spec-reference.md
  kubectl explain pod.spec.volumes >> spec-reference.md
  ```

---

### Project 6: The Multi-Tier Label Routing Lab
* **Solution:** Apply custom tiers and query selectively:
  ```bash
  # Deploy pods
  kubectl run frontend-pod --image=nginx:alpine --labels="tier=frontend,env=prod"
  kubectl run backend-pod --image=redis:alpine --labels="tier=backend,env=prod"
  
  # Query using selectors
  kubectl get pods -l tier=frontend --show-labels
  ```

---

### Project 7: The Shared Volume Multi-Container Pod (Sidecar Pattern)
* **Solution:** Create `pod-sidecar.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: sidecar-pod
  spec:
    containers:
    - name: web-app
      image: nginx:alpine
      volumeMounts:
      - name: shared-logs
        mountPath: /var/log/nginx
    - name: log-sidecar
      image: busybox
      command: ["sh", "-c", "tail -f /logs/access.log"]
      volumeMounts:
      - name: shared-logs
        mountPath: /logs
    volumes:
    - name: shared-logs
      emptyDir: {}
  ```
  Apply: `kubectl apply -f pod-sidecar.yaml`

---

### Project 8: Standalone Redis Cache with Custom Ports
* **Solution:** Create `redis-custom.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: redis-cache
  spec:
    containers:
    - name: redis
      image: redis:alpine
      command: ["redis-server", "--port", "6380"]
      ports:
      - containerPort: 6380
  ```
  Apply and verify: `kubectl apply -f redis-custom.yaml`

---

### Project 9: The Fail-Stop Pod Diagnostics
* **Solution:** Deploy a pod designed to crash immediately:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: diagnostics-crash
  spec:
    containers:
    - name: alpine
      image: alpine
      command: ["sh", "-c", "echo 'Simulating fatal error'; exit 1"]
  ```
  Analyze the results:
  ```bash
  kubectl apply -f crash.yaml
  kubectl get pods --watch # Notice the transition to CrashLoopBackOff
  kubectl describe pod diagnostics-crash
  ```

---

### Project 10: The Dynamic Environment Injector
* **Solution:** Create `pod-env.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: env-injector
  spec:
    containers:
    - name: alpine
      image: alpine
      command: ["sh", "-c", "echo 'API endpoint is: '$API_ENDPOINT; sleep 3600"]
      env:
      - name: API_ENDPOINT
        value: "https://api.company.com/v1"
  ```
  Apply and inspect logs:
  ```bash
  kubectl apply -f pod-env.yaml
  kubectl logs env-injector
  ```

---

### Project 11: Multi-Port Service Endpoint Pod
* **Solution:** Configure a container exposing dual listener ports in `multi-port.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: multiport-server
  spec:
    containers:
    - name: nginx
      image: nginx:alpine
      ports:
      - containerPort: 80
        name: http
      - containerPort: 443
        name: https
  ```
  Apply: `kubectl apply -f multi-port.yaml`

---

### Project 12: Host OS Network Sharing Pod
* **Solution:** Share the host network namespace via `pod-hostnetwork.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: host-network-audit
  spec:
    hostNetwork: true
    containers:
    - name: network-auditor
      image: alpine
      command: ["sh", "-c", "apk add --no-cache iproute2 && ip route show; sleep 3600"]
  ```
  Apply and check output: `kubectl apply -f pod-hostnetwork.yaml`

---

### Project 13: System Resource Boundary Auditor
* **Solution:** Set allocations under `pod-resources.yaml`:
  ```yaml
  apiVersion: v1
  kind: Pod
  metadata:
    name: resource-bounded-app
  spec:
    containers:
    - name: alpine
      image: alpine
      command: ["sleep", "3600"]
      resources:
        requests:
          memory: "64Mi"
          cpu: "250m"
        limits:
          memory: "128Mi"
          cpu: "500m"
  ```

---

### Project 14: Imperative-to-Declarative Deployment
* **Solution:** Create the deployment imperatively, then export and clean it:
  ```bash
  kubectl create deployment web-export --image=nginx:alpine --replicas=2 --dry-run=client -o yaml > deployment-clean.yaml
  ```

---

### Project 15: The Three-Replica Stack
* **Solution:** Write a 3-replica web deployment called `deployment-three.yaml`:
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: three-replica-web
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: web-server
    template:
      metadata:
        labels:
          app: web-server
      spec:
        containers:
        - name: nginx
          image: nginx:alpine
  ```
  Apply: `kubectl apply -f deployment-three.yaml`

---

### Project 16: ReplicaSet Identity Lab
* **Solution:** Trace generated ReplicaSet and Pod suffixes:
  ```bash
  kubectl get deploy three-replica-web
  kubectl get rs # Notice the rs hash (e.g., three-replica-web-58fc9c)
  kubectl get pods # Notice the pod suffix generated from the RS name
  ```

---

### Project 17: The Self-Healing Demo
* **Solution:** Delete deployment pods and track status changes:
  ```bash
  # Delete a pod
  kubectl delete pod -l app=web-server
  # Check immediate recreation
  kubectl get pods -l app=web-server -w
  ```

---

### Project 18: On-Demand Scale-Up
* **Solution:** Execute scale adjustments:
  ```bash
  # Scale to 6
  kubectl scale deployment three-replica-web --replicas=6
  kubectl get pods -l app=web-server
  ```

---

### Project 19: The Scaled Teardown
* **Solution:** Scale down to zero to preserve cluster resources:
  ```bash
  kubectl scale deployment three-replica-web --replicas=0
  kubectl get pods -l app=web-server # No active running pods remaining
  ```

---

### Project 20: The Orphaned Pod Claim
* **Solution:** Create a standalone pod with specific matching labels, run a deployment, and watch the controller manage it:
  ```bash
  # 1. Start standalone pod
  kubectl run orphan-pod --image=nginx:alpine --labels="app=web-server"
  
  # 2. Scale deployment up to 1
  kubectl scale deployment three-replica-web --replicas=1
  
  # 3. List pods: The ReplicaSet adopts the existing pod instead of making a new one!
  kubectl get pods -l app=web-server
  ```

---

### Project 21: Multi-Env Config Set
* **Solution:** Create `deployment-dev.yaml` and `deployment-prod.yaml` using differing replica numbers and environment tags inside their respective labels.

---

### Project 22: Zero-Downtime Replica Audit
* **Solution:** Interrogate deployment status fields using advanced output selectors:
  ```bash
  kubectl get deployment three-replica-web -o jsonpath='{.status.availableReplicas}'
  ```

---

### Project 23: CPU/RAM Limit Deploy
* **Solution:** Set allocation limits on a multi-replica template:
  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: restricted-deploy
  spec:
    replicas: 2
    selector:
      matchLabels:
        app: protected
    template:
      metadata:
        labels:
          app: protected
      spec:
        containers:
        - name: nginx
          image: nginx:alpine
          resources:
            limits:
              memory: "128Mi"
              cpu: "250m"
  ```

---

### Project 24: Deployment Selector Mismatch
* **Solution:** Try creating an invalid manifest where `spec.selector.matchLabels` does not match the template labels. The API server will reject the creation of the resource with a validation error on apply.

---

### Project 25: Deployment Mastery Repo
* **Solution:** Save all YAML configs into local folders and execute:
  ```bash
  mkdir -p kubernetes-workloads-portfolio/manifests
  mv *.yaml kubernetes-workloads-portfolio/manifests/
  cd kubernetes-workloads-portfolio
  git init && git add . && git commit -m "feat: complete K8s session 2 workload manifests"
  ```

---

**SESSION 2 COMPLETE.**

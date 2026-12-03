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

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 3 — Rolling Updates, Rollbacks, and Health Probes

### 1. Session Goal
- Execute zero-downtime application upgrades using the `RollingUpdate` strategy.
- Master rollout management: check rollout status, track histories, and perform immediate rollbacks to older stable versions.
- Configure liveness, readiness, and startup probes to enable self-healing and ensure that traffic only routes to healthy containers.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: Rolling Updates, Rollbacks, and the Lifecycle of a Probe |
| 0:15–0:40 | Concept Demo: `RollingUpdate` parameters (`maxSurge`/`maxUnavailable`) & Liveness vs. Readiness Probes |
| 0:40–1:40 | Hands-on: 25 Tasks (Rollout commands, rollback scenarios, configuring active health probes) |
| 1:40–1:55 | Mini Project Review: Real-world rolling rollout and recovery scenarios |
| 1:55–2:00 | Recap and Session 4 Preview (Services, ConfigMaps, and Secrets) |

### 3. Industry Task
**Zero-Downtime Pipeline Upgrade:**
"An update needs to be pushed to our core microservice. To guarantee zero downtime, you must write a declarative Deployment manifest utilizing the `RollingUpdate` strategy with strict `maxSurge` and `maxUnavailable` controls. Additionally, you must attach readiness and liveness probes to prevent bad image versions from cutting off traffic to active users."

### 4. Core Concepts
- **RollingUpdate vs. Recreate:** `RollingUpdate` (default) replaces Pods gradually with zero downtime. `Recreate` kills all existing Pods before starting new ones, causing temporary downtime but avoiding mixed versions.
- **`maxSurge` and `maxUnavailable`:** Fine-tune rollout speeds. `maxSurge` dictates how many additional Pods can run during an update, while `maxUnavailable` specifies how many Pods can go offline.
- **Startup Probe:** Monitors slow-starting applications, pausing other checks until initialization completes.
- **Liveness Probe:** Periodically checks container health; restarts the container if the check fails.
- **Readiness Probe:** Periodically checks if the container is ready to serve traffic; removes the Pod from Service endpoints if it fails.

---

### 5. 25 Killercoda / Minikube Hands-On Tasks
*Target Platform: [Killercoda Kubernetes Playground](https://killercoda.com/playgrounds/scenario/kubernetes) or Local Minikube*

| # | Task Name | Prerequisites | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake / Failure Point |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Create Rollout Sandbox | Running cluster | `kubectl create namespace rollout-sandbox` | Sandbox namespace created | `kubectl get ns` | Operating in the wrong default namespace |
| 2 | Create V1 Web Deploy | Cluster access | `kubectl create deployment web --image=nginx:1.19 --replicas=3 -n rollout-sandbox` | Deployment with Nginx V1 initialized | `kubectl get deploy -n rollout-sandbox` | Typo in name or replicas argument |
| 3 | Inspect Default Strategy | Deployment running | `kubectl get deploy web -n rollout-sandbox -o jsonpath='{.spec.strategy}'` | Displays rolling update settings | `kubectl describe deploy web -n rollout-sandbox` | Expecting Recreate by default |
| 4 | Upgrade Image to V2 | V1 Running | `kubectl set image deployment/web nginx=nginx:1.21 -n rollout-sandbox` | Triggers rollout to V2 | `kubectl rollout status deploy/web -n rollout-sandbox` | Spelling container name wrong |
| 5 | Verify Rollout Status | Rollout triggered | `kubectl rollout status deploy/web -n rollout-sandbox` | Displays update stream in real-time | `kubectl get pods -n rollout-sandbox` | Closing terminal before status exits |
| 6 | View Rollout History | Rollout finished | `kubectl rollout history deploy/web -n rollout-sandbox` | Displays revisions list | `kubectl rollout history deploy/web --revision=1 -n rollout-sandbox` | Expecting change causes without annotations |
| 7 | Push Broken Image (V3) | Running stack | `kubectl set image deployment/web nginx=nginx:broken-tag -n rollout-sandbox` | Triggers bad update rollout | `kubectl get pods -n rollout-sandbox` | Forgetting to check logs for the failure |
| 8 | Monitor Blocked Rollout | V3 applied | `kubectl rollout status deploy/web -n rollout-sandbox` | Rollout blocks; some pods enter error states | `kubectl get pods -l app=web -n rollout-sandbox` | Thinking a bad update stops automatically |
| 9 | Undo Rollout (Rollback) | Bad update blocked | `kubectl rollout undo deploy/web -n rollout-sandbox` | Cancels rollout and reverts to stable V2 | `kubectl rollout history deploy/web -n rollout-sandbox` | Rollbacking too early without checking errors |
| 10 | Rollback to Specific Revision | revision history | `kubectl rollout undo deploy/web --to-revision=1 -n rollout-sandbox` | Reverts the deploy to Nginx V1 | `kubectl get deploy web -o wide -n rollout-sandbox` | Reverting to non-existent revisions |
| 11 | Deploy Recreate Strategy | Cluster access | Create `recreate-deploy.yaml` setting `type: Recreate` | Save strategy specification | `cat recreate-deploy.yaml` | Indentation errors in strategy block |
| 12 | Test Recreate update | Recreate file | `kubectl apply -f recreate-deploy.yaml` | Spins up recreate instance | `kubectl get pods` | Expecting zero downtime from Recreate |
| 13 | Write Liveness YAML | Cluster access | Create `live.yaml` with an HTTP liveness probe on port 80 | YAML specification created | `cat live.yaml` | Pointing probe path to non-existent route |
| 14 | Deploy Liveness probe | YAML created | `kubectl apply -f live.yaml` | Pod starts monitoring route | `kubectl describe pod live-app` | Putting too short initial delays for heavy runtimes |
| 15 | Verify Probe Execution | Pod running | `kubectl describe pod live-app \| grep -A 3 "Liveness"` | Confirming check limits | Pod events confirm starting probe | Confusing timeoutSeconds with interval |
| 16 | Trigger Liveness Failure | Modified test app | Delete targeted path inside container to simulate crash | Container restarts automatically | `kubectl get pods` (restarts column increments) | Assuming pod is destroyed (it only restarts) |
| 17 | Write Readiness Probe YAML | Cluster access | Create `ready.yaml` with readiness check on `/ready` endpoint | YAML spec file constructed | `cat ready.yaml` | Using wrong port values in probe specs |
| 18 | Deploy Readiness probe | YAML created | `kubectl apply -f ready.yaml` | Service holds pod from endpoint pool | `kubectl get pods` (shows 0/1 ready) | Not defining backend endpoint check script |
| 19 | Simulate App Readiness | Readiness running | Create targeted `/ready` file inside container filesystem | Pod state shifts to 1/1 Ready | `kubectl get pods` (shows 1/1 ready) | Using write commands on read-only mount layers |
| 20 | Add Startup Probe YAML | Cluster access | Create `startup.yaml` with startup check setting max retries | YAML manifest structured | `cat startup.yaml` | Forgetting startup pauses other checks |
| 21 | Pause Rollout midway | Running upgrade | `kubectl set image deploy/web nginx=nginx:1.21 && kubectl rollout pause deploy/web` | upgrade process pauses instantly | `kubectl rollout status deploy/web` | Pausing completed rollouts |
| 22 | Resume Rollout | Paused update | `kubectl rollout resume deploy/web` | Rollout continues upgrade cycle | `kubectl rollout status deploy/web` | Trying to resume unpaused states |
| 23 | Describe Rollout Errors | Upgrade failed | Run describe on deployment | Check rollout conditions in output | Output prints error event lists | Not reading the conditions logs correctly |
| 24 | Record Command Flag | Running cluster | `kubectl set image deploy/web nginx=nginx:1.19 --record -n rollout-sandbox` | Records command syntax in history | `kubectl rollout history deploy/web -n rollout-sandbox` | Record flag deprecated in some specs but useful to test |
| 25 | Session Sandbox Clean | Local | `kubectl delete namespace rollout-sandbox` | Entire workspace deleted | `kubectl get ns` | Removing wrong namespace databases |

---

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Session 3: Rolling Updates, Rollbacks, and Health Probes)

These projects focus on zero-downtime application deployments, rollout management, rollback automation, and configuring self-healing probes. Students will build a dedicated GitHub repository (`kubernetes-resilience-portfolio`) to showcase these configurations.

---

### Part B1: Projects 1–12 (Rollout Management & Update Strategies)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **The Stable-to-Staged Rollout** | Execute a rolling update from Nginx v1.19 to v1.21 and verify the process in real-time. | Basic rollout tracking. | Nginx, Kubernetes | `deployment.yaml` with upgrade script logs. |
| **2** | **The Recreate Strategy Lab** | Reconfigure a stateless app to use the `Recreate` strategy and audit the traffic downtime. | Choosing update strategies. | Httpd, Kubernetes | Before/after transition timeline documentation. |
| **3** | **Zero-Downtime maxSurge Tuning** | Set `maxSurge: 50%` and `maxUnavailable: 0%` to maximize update speed without reducing capacity. | Optimization of release pipelines. | Nginx | Declarative strategy manifest. |
| **4** | **Resource-Constrained Sentinel** | Set `maxSurge: 0` and `maxUnavailable: 25%` to run updates within tight node resource budgets. | Cloud cost/resource management. | Alpine | Strategy YAML manifest with notes. |
| **5** | **Automated Rollback Script** | Write a Bash script that executes a rollback if a rollout fails to complete within 60 seconds. | Release pipeline auto-mitigation. | Bash, `kubectl` | Executable `.sh` automation script. |
| **6** | **History Limits Audit** | Configure `revisionHistoryLimit: 3` to limit old ReplicaSet artifacts and clean up cluster storage. | Cluster storage maintenance. | Kubernetes | YAML file + `kubectl get rs` verification output. |
| **7** | **The Pause-and-Inspect Deploy** | Deploy a rolling update, pause it immediately, inspect the cluster state, and resume the rollout. | Canary deployment patterns. | Nginx | Commands and state transition logs. |
| **8** | **Rollout Annotation Tracker** | Deploy updates using annotations to record custom deployment messages. | Release auditing and tracking. | Kubernetes | Annotated history console output. |
| **9** | **Multi-Version Monitor** | Write a script to detect if multiple image versions are running in the cluster during an active update. | Continuous deployment monitoring. | Bash | Monitoring script execution logs. |
| **10** | **Resource-Hardened Rollout** | Ensure memory/CPU limits are applied and respected during rolling updates. | Prevention of out-of-memory cascading crashes. | Python | Hardened strategy manifest file. |
| **11** | **Dynamic Tag Rollout** | Write a script that updates a deployment manifest's image tag using `sed` and applies it cleanly. | GitOps and release workflow automation. | Bash, YAML | Build script + updated manifest file. |
| **12** | **Deploy Strategy Validator** | Create a dry-run client-side manifest comparing `Recreate` vs `RollingUpdate` specifications. | Schema design and infrastructure planning. | YAML specs | Comparison report in Markdown. |

#### 🚀 GitHub Details & LinkedIn Scaffolding (Projects 1–12)

**GitHub Repo Structure:**
```text
kubernetes-resilience-portfolio/
├── README.md
├── projects/
│   ├── 01-staged-rollout/
│   │   ├── rollout-script.sh
│   │   └── deployment.yaml
│   ├── 05-rollback-script/
│   │   └── auto-rollback.sh
```

**LinkedIn Post Template (Apply to any of the above):**
> 🔄 **Mastering Kubernetes Rollouts & Zero-Downtime Upgrades!**
> 
> Ever wonder how enterprise systems upgrade their code without dropping active user sessions? Today, I dove deep into Kubernetes rollout strategies and configured automated rollbacks!
> 
> **Key Implementations:**
> ⚡ Tuned `maxSurge` and `maxUnavailable` for rapid deployment paths.
> 🛡️ Wrote an automated bash shell script to trigger auto-rollback on failed rollouts.
> 🔍 Tracked revision history limits to keep cluster workspaces clean.
> 
> 🍌 *[Insert Screenshot: Rollout status transition and rollback confirmation logs]*
> 
> Trace my release automation on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #Kubernetes #DevOps #ContinuousDeployment #ZeroDowntime #Automation #SRE

---

### Part B2: Projects 13–25 (Health Probes & Self-Healing Workloads)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **HTTP Liveness Sentinel** | Deploy an Nginx pod with an HTTP liveness probe monitoring the `/healthz` path. | Automated application health checks. | Nginx, Probes | `liveness-pod.yaml` file. |
| **14** | **TCP Port Liveness Guard** | Use a TCP socket probe to verify a Redis instance is listening on port 6379. | Monitoring non-HTTP databases. | Redis, Probes | Caching Guard manifest file. |
| **15** | **Exec Command Readiness Probe**| Build a readiness probe that checks for the existence of a file `/tmp/ready` before allowing traffic. | Dynamic initialization gating. | Alpine | Command probe manifest file. |
| **16** | **The Slow-Booting App Shield** | Configure a `startupProbe` to give a slow Java application 60 seconds to initialize before liveness probes start. | Preventing restart loop crashes. | Java, Probes | Multi-probe deployment manifest. |
| **17** | **Readiness Traffic Blocker** | Simulate an application dependency failure and verify that the readiness probe removes the pod from endpoints. | Fail-safe routing during outages. | Python FastAPI | Verification report & event logs. |
| **18** | **Self-Healing API Recovery** | Build an API container that intentionally fails its liveness check after 30 seconds and watch Kubernetes restart it. | Resilience and self-healing. | Python, Probes | Application logs & pod restart event logs. |
| **19** | **Probe Interval Optimizer** | Tune `periodSeconds`, `timeoutSeconds`, and `failureThreshold` to optimize recovery time for a web service. | Advanced microservice tuning. | Nginx, Probes | Optimized YAML configuration file. |
| **20** | **Custom Health-Check Endpoint**| Build and containerize a Python FastAPI exposing an explicit `/health` endpoint to test with K8s probes. | Designing cloud-native apps. | FastAPI, Python | Source code + deployment manifest. |
| **21** | **NodePort and Probes Setup** | Expose a probe-guarded deployment via a NodePort service and test traffic routing. | End-to-end traffic resilience. | Service, Probes | Operational verification report. |
| **22** | **Resource Exhaustion Audit** | Trigger an out-of-memory error inside a pod and analyze the events (OOMKilled vs Failed Probe). | Root-cause analysis & diagnostics. | Linux CLI | Post-mortem markdown analysis report. |
| **23** | **Audit Failed Probe Logs** | Inspect and filter Kubelet events and log streams to extract failed probe warning events. | Infrastructure observability. | Kubernetes Events | Extracted log file on GitHub. |
| **24** | **Non-Root Exec Probe** | Run an exec probe that executes commands safely inside a container running as a non-root user. | Security and compliance. | Alpine, Security | Hardened, secure manifest file. |
| **25** | **Capstone: The Resilient Stack**| Unify a rolling update strategy, startup probes, readiness probes, and liveness checks into a master deployment. | **Resume Portfolio Artifact.** | All Session 3 tools | Professional GitHub Repository. |

#### 🚀 GitHub Details & LinkedIn Scaffolding (Projects 13–25)

**GitHub Repo Structure:**
```text
kubernetes-resilience-portfolio/
├── README.md
├── projects/
│   ├── 16-slow-boot-java/
│   │   └── java-deploy.yaml
│   ├── 25-capstone-resilience/
│   │   ├── deployment.yaml
│   │   └── health-test-script.sh
```

**LinkedIn Post Template (For Capstone Completion):**
> 🛡️ **Major Capstone Complete: Designing Highly Resilient, Self-Healing Systems in Kubernetes!**
> 
> I just wrapped up an intensive module of my Kubernetes course, focusing on high availability, rolling updates, and automated health checks. I built a **Self-Healing Web Workload** that manages its own lifecycle and keeps itself running!
> 
> **Key Achievements:**
> ✅ Multi-probe implementation: Combined **Startup**, **Liveness**, and **Readiness** checks.
> ✅ Configured **RollingUpdate** triggers with custom bounds to guarantee zero downtime.
> ✅ Verified automatic pod isolation and traffic redirection when dependencies fail.
> 
> 🍌 *[Insert Screenshot: Pod restarts incrementing as the self-healing controller triggers automated recovery]*
> 
> Dive into my resilience blueprints on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #Kubernetes #SelfHealing #SRE #PlatformEngineering #CloudNative #DevOpsJourney #HighAvailability

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**
# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 3)

This final part of **Session 3** covers interview-level technical questions regarding rolling updates, rollbacks, liveness probes, readiness probes, and startup checks, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Rollouts & Probes)

#### **Category 1: Rollout & Rollback Mechanics**
1. **Q: What is the default update strategy for a Kubernetes Deployment?**
   - **A:** The default update strategy is `RollingUpdate`. It replaces old Pods with new ones gradually, ensuring zero downtime.
2. **Q: How can you check the current progress and status of a running rollout?**
   - **A:** Run `kubectl rollout status deployment/<deployment_name>`.
3. **Q: How do you undo a failed deployment and rollback to the immediate previous stable state?**
   - **A:** Use the command: `kubectl rollout undo deployment/<deployment_name>`.
4. **Q: How do you view the change history of a specific deployment?**
   - **A:** `kubectl rollout history deployment/<deployment_name>`
5. **Q: How do you rollback to a specific revision number (e.g., revision 3)?**
   - **A:** Run `kubectl rollout undo deployment/<deployment_name> --to-revision=3`.
6. **Q: What is the risk of utilizing the `Recreate` deployment strategy?**
   - **A:** The `Recreate` strategy terminates all running Pods before starting new ones, causing application downtime equal to the startup time of the new Pods.
7. **Q: Explain `maxSurge` and `maxUnavailable` in a `RollingUpdate` strategy.**
   - **A:** `maxSurge` defines the maximum number of Pods that can be created above the desired replica count during an upgrade. `maxUnavailable` defines the maximum number of Pods that can be offline during the update.
8. **Q: What command triggers a clean, manual restart of all Pods in a Deployment without changing the image or configuration?**
   - **A:** `kubectl rollout restart deployment/<deployment_name>`
9. **Q: How do you pause an ongoing deployment rollout to inspect intermediate states (Canary testing)?**
   - **A:** `kubectl rollout pause deployment/<deployment_name>`
10. **Q: What does the `revisionHistoryLimit` field do?**
    - **A:** It specifies the number of old ReplicaSets that Kubernetes should retain to allow for future rollbacks. Old ReplicaSets continue to occupy storage configuration history if not limited.

#### **Category 2: Probes (Liveness, Readiness, Startup)**
11. **Q: What is the main difference between a Liveness Probe and a Readiness Probe?**
    - **A:** A **Liveness Probe** determines if a container needs to be restarted (heals deadlocked apps). A **Readiness Probe** determines if a container is ready to start accepting network traffic (gated behind the Service endpoint pool).
12. **Q: What is a Startup Probe, and when should it be used?**
    - **A:** A Startup Probe monitors slow-starting applications. It disables Liveness and Readiness checks until the app starts up, preventing early crash loops and restarts.
13. **Q: What are the three types of handler mechanisms that probes can execute?**
    - **A:** `httpGet` (HTTP request check), `tcpSocket` (TCP port ping check), and `exec` (runs an arbitrary command inside the container filesystem).
14. **Q: What range of HTTP status codes does an `httpGet` probe consider to be "healthy"?**
    - **A:** Any status code greater than or equal to 200 and less than 400.
15. **Q: What happens when a Liveness Probe fails continuously past its failure threshold?**
    - **A:** The Kubelet terminates the failing container and triggers a restart operation based on the Pod's defined `restartPolicy`.
16. **Q: What happens when a Readiness Probe fails?**
    - **A:** The endpoint controller removes the Pod's IP address from all matching Kubernetes Services, stopping traffic from being routed to it until it becomes healthy again.
17. **Q: How does a `periodSeconds` option affect probe configurations?**
    - **A:** It specifies how frequently (in seconds) the Kubelet should perform the probe check.
18. **Q: What is `initialDelaySeconds` used for?**
    - **A:** It is the delay (in seconds) that the Kubelet waits after the container has started before executing the first probe check.
19. **Q: What is the danger of configuring `initialDelaySeconds` too low for a Liveness probe?**
    - **A:** If the container takes longer to start up than the delay, the liveness probe will fail and restart the container, locking it in an infinite crash loop.
20. **Q: How can you retrieve events related to failed probes?**
    - **A:** Use `kubectl describe pod <pod_name>` and look at the "Events" section for warning logs such as "Unhealthy".

#### **Category 3: Troubleshooting & Advanced Scenarios**
21. **Q: You upgrade an image and the rollout is stuck because of a typo in the image tag. How do you recover?**
    - **A:** Run `kubectl rollout undo deployment/<deployment_name>` to rollback, or run `kubectl set image` again with the correct image tag to trigger a fresh rollout.
22. **Q: How does Kubelet execute an `exec` command probe?**
    - **A:** It executes the command directly inside the container's environment. If the command returns an exit code of `0`, the container is considered healthy; any other exit code is treated as a failure.
23. **Q: What occurs to the old ReplicaSet when a rollout completes successfully?**
    - **A:** The old ReplicaSet is scaled down to `0` replicas but remains stored in the API registry to facilitate rollbacks.
24. **Q: How do you find out what image version is running on each revision of a deployment's rollout history?**
    - **A:** Run `kubectl rollout history deployment/<deployment_name> --revision=<revision_number>`.
25. **Q: If a Readiness probe on an Nginx container fails, does the Nginx process stop running?**
    - **A:** No. The container remains running, but the Pod is removed from active Service endpoint load-balancers, protecting users from accessing an uninitialized app.

---

### 8. LinkedIn Posting Template (Session 3 Completion)
> 🔄 **Kubernetes Resilience — Session 3 Completed!**
> 
> Continuous deployments demand zero-downtime stability. Today, I mastered application release management and health auditing in Kubernetes!
> 
> **Key Implementations:**
> - Managed zero-downtime upgrades using the **RollingUpdate** strategy.
> - Handled release failures and executed instant rollbacks (`rollout undo`).
> - Hardened workloads by configuring nested **Startup, Liveness, and Readiness probes** to enable automated self-healing.
> 
> 🍌 *[Insert Screenshot: Status tracking of a successful rollout and rollback recovery]*
> 
> Trace my configuration scripts and blueprints on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #Kubernetes #PlatformEngineering #DevOps #SRE #ZeroDowntime #Automation #TechPortfolio

---

### 9. GitHub Documentation Snippet
*Copy this section into your `kubernetes-resilience-portfolio` repository README.*

```markdown
# Kubernetes Rolling Upgrades & Self-Healing Probes

## 📌 Overview
This repository contains my declarative manifests, automated upgrade logs, rollback scripts, and multi-probe configuration templates for **Session 3**.

## 🛠️ Key Engineering Practices Demonstrated
- **Zero-Downtime Releases:** Configuring fine-tuned `maxSurge` and `maxUnavailable` strategies.
- **Auto-Healing Engines:** Implementing nested Startup, Liveness, and Readiness probes.
- **Rollback Orchestration:** Rolling back buggy tags to older stable configurations.
- **Workload Resilience:** Debugging container start sequences and tracking Kubelet event failures.

## 📂 Repository Structure
- `/projects/01-staged-rollout`: Automated RollingUpdates manifests.
- `/projects/05-rollback-script`: Rollback recovery scripts.
- `/projects/25-capstone-resilience`: High-availability self-healing Capstone deployment.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Upgrade Management** | Cannot track rollouts or execute rollbacks when updates crash. | Triggers rolling updates and performs manual rollback commands via CLI. | Leverages advanced rollback automations, pauses/resumes runs, and controls history revision limits. |
| **Health Probes Configuration**| Struggles to distinguish probe purposes; omits probe definitions. | Implements liveness and readiness probes with default settings. | Configures customized Startup, Liveness, and Readiness checks with optimized thresholds and handlers. |
| **Hands-On Completion** | Completed < 10 Killercoda tasks. | Completed 20+ tasks. | Completed all 25+ tasks with verified terminal logs. |
| **GitHub Portfolio** | Messy files or missing documentation notes. | Well-structured repo with clean README directories. | Comprehensive portfolio featuring detailed markdown post-mortem logs and rollback history records. |

**Total Score: /20**

***
Here are the complete solutions, manifest configurations, automation scripts, and command blocks for **all 25 mini-projects suggested in Session 3** (Rolling Updates, Rollbacks, and Health Probes).

---

### Part B1: Projects 1–12 (Rollout Management & Strategies)

#### Project 1: The Stable-to-Staged Rollout
* **Solution:** Create and deploy a base Nginx Deployment, update it to a newer tag, and track the status.
```yaml
# deployment-staged.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-staged
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.19
        ports:
        - containerPort: 80
```
Execution:
```bash
# 1. Apply baseline deployment
kubectl apply -f deployment-staged.yaml

# 2. Trigger rolling update
kubectl set image deployment/web-staged nginx=nginx:1.21

# 3. Stream real-time status
kubectl rollout status deployment/web-staged
```

---

#### Project 2: The Recreate Strategy Lab
* **Solution:** Define a Deployment using the `Recreate` update strategy, causing all existing pods to be terminated before new ones are started.
```yaml
# deployment-recreate.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-recreate
spec:
  strategy:
    type: Recreate
  replicas: 4
  selector:
    matchLabels:
      app: web-recreate
  template:
    metadata:
      labels:
        app: web-recreate
    spec:
      containers:
      - name: httpd
        image: httpd:alpine
        ports:
        - containerPort: 80
```
Execution:
```bash
kubectl apply -f deployment-recreate.yaml
# Trigger an update and watch the rapid deletion and recreation phases
kubectl set image deployment/web-recreate httpd=httpd:latest && kubectl get pods -w
```

---

#### Project 3: Zero-Downtime maxSurge Tuning
* **Solution:** Configure a Deployment's update parameters to spin up extra pods first to guarantee that 100% of the required application capacity remains active during updates.
```yaml
# deployment-fast-surge.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fast-surge
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 50%
      maxUnavailable: 0%
  replicas: 4
  selector:
    matchLabels:
      app: fast-surge
  template:
    metadata:
      labels:
        app: fast-surge
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
```
Execution:
```bash
kubectl apply -f deployment-fast-surge.yaml
```

---

#### Project 4: Resource-Constrained Sentinel
* **Solution:** Configure the rollout strategy so that no extra pods are created, updating the nodes by gradually taking one pod offline at a time to stay within strict hardware budgets.
```yaml
# deployment-conservative.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: conservative-deploy
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 25%
  replicas: 4
  selector:
    matchLabels:
      app: conservative-deploy
  template:
    metadata:
      labels:
        app: conservative-deploy
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
```

---

#### Project 5: Automated Rollback Script
* **Solution:** Write a Bash script (`auto-rollback.sh`) that monitors an update and executes an automated rollback if it fails to resolve within a specific timeframe.
```bash
#!/bin/bash
# auto-rollback.sh
DEPLOYMENT_NAME="web-staged"
TIMEOUT=30

echo "🚀 Triggering rollout check for $DEPLOYMENT_NAME..."

# Monitor rollout status with a timeout
timeout $TIMEOUT kubectl rollout status deployment/$DEPLOYMENT_NAME
STATUS=$?

if [ $STATUS -eq 124 ]; then
    echo "❌ Rollout timed out or hung! Triggering automated rollback..."
    kubectl rollout undo deployment/$DEPLOYMENT_NAME
    echo "✅ Rollback completed successfully."
    exit 1
else
    echo "✨ Rollout completed cleanly!"
    exit 0
fi
```
Execution:
```bash
chmod +x auto-rollback.sh
./auto-rollback.sh
```

---

#### Project 6: History Limits Audit
* **Solution:** Limit the retained ReplicaSet history count using `revisionHistoryLimit`.
```yaml
# deployment-history-limit.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: history-limited-app
spec:
  revisionHistoryLimit: 3
  replicas: 2
  selector:
    matchLabels:
      app: limited-app
  template:
    metadata:
      labels:
        app: limited-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
```

---

#### Project 7: The Pause-and-Inspect Deploy
* **Solution:** Trigger an update, pause it immediately to run validation tasks, and then resume it to completion.
```bash
# 1. Trigger an update
kubectl set image deployment/web-staged nginx=nginx:latest

# 2. Pause instantly (creates a split-version Canary state)
kubectl rollout pause deployment/web-staged

# 3. Verify that both versions are running in the cluster
kubectl get pods -o wide

# 4. Resume the rollout
kubectl rollout resume deployment/web-staged
```

---

#### Project 8: Rollout Annotation Tracker
* **Solution:** Use metadata annotations to document rollout reasons in the revision history.
```bash
# Set an image with the change-cause annotation recorded
kubectl annotate deployment/web-staged kubernetes.io/change-cause="Upgraded Nginx to 1.21 for security patch CVE-X" --overwrite

# View the change log in the rollout history
kubectl rollout history deployment/web-staged
```

---

#### Project 9: Multi-Version Monitor
* **Solution:** A script (`multi-version-checker.sh`) that analyzes running pods during a rollout to verify if multiple image versions are running concurrently.
```bash
#!/bin/bash
# multi-version-checker.sh
DEPLOY_SELECTOR="app=web"

echo "🔍 Active running image versions:"
kubectl get pods -l $DEPLOY_SELECTOR -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' | sort | uniq -c
```

---

#### Project 10: Resource-Hardened Rollout
* **Solution:** A rolling update config that combines resource limits with rollout strategy boundaries to prevent OOM (Out-Of-Memory) cascading issues.
```yaml
# deployment-hardened-rollout.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hardened-rollout
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  replicas: 3
  selector:
    matchLabels:
      app: hardened
  template:
    metadata:
      labels:
        app: hardened
    spec:
      containers:
      - name: app
        image: python:3.9-slim
        command: ["python", "-c", "import time; time.sleep(3600)"]
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
```

---

#### Project 11: Dynamic Tag Rollout
* **Solution:** A build script helper that dynamically changes the target deployment tag in your YAML manifest files.
```bash
#!/bin/bash
# tag-rollout.sh
NEW_TAG="1.21.1"

# Dynamically modify file
sed -i "s|image: nginx:.*|image: nginx:$NEW_TAG|g" deployment-staged.yaml

# Apply the update
kubectl apply -f deployment-staged.yaml
```

---

#### Project 12: Deploy Strategy Validator
* **Solution:** Perform a dry-run validation to test strategy shifts between Recreate and RollingUpdate.
```bash
# Perform server-side validation checks without applying them
kubectl apply -f deployment-recreate.yaml --dry-run=server
```

---

### Part B2: Projects 13–25 (Health Probes & Self-Healing Workloads)

#### Project 13: HTTP Liveness Sentinel
* **Solution:** Configure an Nginx pod with an HTTP-based liveness check.
```yaml
# pod-liveness-http.yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-http
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
```

---

#### Project 14: TCP Port Liveness Guard
* **Solution:** Monitor a Redis database's TCP port readiness directly.
```yaml
# pod-liveness-tcp.yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-tcp
spec:
  containers:
  - name: redis
    image: redis:alpine
    ports:
    - containerPort: 6379
    livenessProbe:
      tcpSocket:
        port: 6379
      initialDelaySeconds: 5
      periodSeconds: 10
```

---

#### Project 15: Exec Command Readiness Probe
* **Solution:** Run an Alpine container that remains unready until a target file is written to `/tmp/ready`.
```yaml
# pod-readiness-exec.yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-exec
spec:
  containers:
  - name: alpine
    image: alpine
    command: ["sh", "-c", "sleep 5; touch /tmp/ready; sleep 3600"]
    readinessProbe:
      exec:
        command:
        - cat
        - /tmp/ready
      initialDelaySeconds: 2
      periodSeconds: 5
```

---

#### Project 16: The Slow-Booting App Shield
* **Solution:** Combine a `startupProbe` with liveness checks to protect a slow-starting service from being killed prematurely.
```yaml
# deployment-slow-startup.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: slow-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: slow-app
  template:
    metadata:
      labels:
        app: slow-app
    spec:
      containers:
      - name: web
        image: nginx:alpine
        startupProbe:
          httpGet:
            path: /
            port: 80
          failureThreshold: 30 # 30 attempts * 2s = 60s max start time allowance
          periodSeconds: 2
        livenessProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 10
```

---

#### Project 17: Readiness Traffic Blocker
* **Solution:** Verify that an unready pod is excluded from active service discovery endpoints.
```bash
# 1. Start deployment with a failing readiness check
kubectl apply -f pod-readiness-exec.yaml

# 2. Expose the workload
kubectl expose pod readiness-exec --port=80 --name=readiness-svc

# 3. Confirm that the service endpoint pool is empty (no endpoints available)
kubectl get endpoints readiness-svc
```

---

#### Project 18: Self-Healing API Recovery
* **Solution:** Create an API container designed to fail its health check after 30 seconds, demonstrating the automated self-healing restart loop.
```yaml
# pod-self-healing.yaml
apiVersion: v1
kind: Pod
metadata:
  name: self-healing-api
spec:
  containers:
  - name: api
    image: alpine
    command: ["sh", "-c", "touch /tmp/health; sleep 30; rm /tmp/health; sleep 3600"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/health
      initialDelaySeconds: 5
      periodSeconds: 5
```
Apply and watch:
```bash
kubectl apply -f pod-self-healing.yaml
kubectl get pods --watch # Reinstantiates container after 30 seconds
```

---

#### Project 19: Probe Interval Optimizer
* **Solution:** Configure fine-tuned interval options on a liveness check to minimize error recovery times.
```yaml
# pod-optimized-probes.yaml
apiVersion: v1
kind: Pod
metadata:
  name: optimized-probes
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 2
      periodSeconds: 3
      timeoutSeconds: 1
      failureThreshold: 2
```

---

#### Project 20: Custom Health-Check Endpoint
* **Solution:** Build a Python FastAPI application that exposes a dedicated JSON health endpoint, and configure the manifest to check it.
```python
# app.py
from fastapi import FastAPI, Response, status

app = FastAPI()

@app.get("/health")
def health_check(response: Response):
    # Perform custom database connection check, dependency audit etc.
    return {"status": "healthy"}
```
Associated Manifest:
```yaml
# fastapi-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fastapi
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      containers:
      - name: fastapi
        image: python:3.9-slim
        command: ["sh", "-c", "pip install fastapi uvicorn && python -m uvicorn app:app --host 0.0.0.0 --port 8000"]
        ports:
        - containerPort: 8000
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 15
```

---

#### Project 21: NodePort and Probes Setup
* **Solution:** Expose a probe-guarded web service via a NodePort and query it.
```bash
# 1. Deploy app
kubectl apply -f pod-liveness-http.yaml

# 2. Expose with NodePort
kubectl expose pod liveness-http --type=NodePort --port=80 --name=node-probe-svc

# 3. Fetch nodeport URL and verify connectivity
kubectl get svc node-probe-svc
```

---

#### Project 22: Resource Exhaustion Audit
* **Solution:** Deploy a pod with memory limits and trigger an OOM (Out-of-Memory) error.
```yaml
# pod-oom-trigger.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-triggered-app
spec:
  containers:
  - name: memory-hog
    image: alpine
    command: ["sh", "-c", "apk add --no-cache python3 && python3 -c 'a = []\nwhile True: a.append(\" \" * 10**6)'"]
    resources:
      limits:
        memory: "32Mi"
```
Execution:
```bash
kubectl apply -f pod-oom-trigger.yaml
# Run describe to audit output (exited status: OOMKilled)
kubectl describe pod oom-triggered-app
```

---

#### Project 23: Audit Failed Probe Logs
* **Solution:** Run a query to extract and filter failed probe warning events from the cluster.
```bash
# Query event warnings from the namespace
kubectl get events --field-selector reason=Unhealthy --sort-by='.metadata.creationTimestamp'
```

---

#### Project 24: Non-Root Exec Probe
* **Solution:** Run a container as a non-root user, and configure a check command that executes under that user's security context.
```yaml
# pod-nonroot-probe.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nonroot-probe
spec:
  securityContext:
    runAsUser: 1000
  containers:
  - name: secure-alpine
    image: alpine
    command: ["sleep", "3600"]
    securityContext:
      allowPrivilegeEscalation: false
    livenessProbe:
      exec:
        command:
        - whoami
      initialDelaySeconds: 3
      periodSeconds: 5
```

---

#### Project 25: Capstone: The Resilient Stack
* **Solution:** Unify the rolling update configuration, resource constraints, startup, liveness, and readiness checks into a single production-grade Deployment.
```yaml
# deployment-resilient-capstone.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resilient-capstone
  labels:
    app: api-service
spec:
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0%
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
    spec:
      containers:
      - name: main-api
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "250m"
        startupProbe:
          httpGet:
            path: /
            port: 80
          failureThreshold: 15
          periodSeconds: 2
        livenessProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          periodSeconds: 5
```
Deploy and verify the complete setup:
```bash
kubectl apply -f deployment-resilient-capstone.yaml
kubectl rollout status deployment/resilient-capstone
```

***

**SESSION 3 COMPLETE.**

**Please reply “NEXT” to proceed to Session 4: Services, Ingress, and Configuration Management!**

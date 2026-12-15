Here is **Session 4**, completing the 4-part Docker training course. It follows the exact same rigorous, high-volume format as the previous sessions (complete with time plan, industry task, 25 Killercoda hands-on tasks, 25 home mini projects, 25+ interview Q&A, LinkedIn templates, GitHub snippets, and a grading rubric).

Because of the high volume of requirements (25 tasks, 25 projects, and 25+ Q&A), this final session is delivered in **three parts**.

---

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 4 — Docker Compose, Docker Hub, and AWS ECR

### 1. Session Goal
- Master **Docker Compose** to define, configure, and run multi-container applications with a single file.
- Handle multi-service variables, environment configuration files (`.env`), networks, and volumes declaratively.
- Authenticate, tag, and publish production images to **Docker Hub**.
- Securely authenticate, create repositories, tag, push, and pull production images using **AWS Elastic Container Registry (ECR)**.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: Moving from Single Containers to Multi-Container Orchestration via Compose |
| 0:15–0:40 | Concept Demo: Writing `docker-compose.yml`, Environment Files, & Registry Workflows |
| 0:40–1:40 | Hands-on: 25 Killercoda Tasks (Docker Compose, Docker Hub, & AWS ECR) |
| 1:40–1:55 | Mini Project Review & Capstone Integration Discussion |
| 1:55–2:00 | Course Wrap-up, Final Portfolio Polish, and Career Next Steps |

### 3. Industry Task
**The Multi-Service Production Deployment:**
"Your engineering team needs to deploy a 3-tier microservice application (Web, API, and PostgreSQL) to a staging environment. Instead of manual multi-step `docker run` commands, your task is to author a declarative `docker-compose.yml` file, manage database credentials securely using `.env` files, build local images, and push the final hardened release artifacts to both Docker Hub and an AWS ECR repository."

### 4. Core Concepts
- **Docker Compose:** A tool for defining and running multi-container Docker applications using YAML files (`version`, `services`, `networks`, `volumes`).
- **Environment Management:** Injecting runtime variables via `.env` files and `environment:` keys in Compose.
- **Docker Hub Workflow:** `docker login`, `docker tag`, `docker push`, and pulling public/private images.
- **AWS ECR Workflow:** Authenticating via AWS CLI (`aws ecr get-login-password`), creating remote repositories, tagging images with the ECR URI scheme, and pushing/pulling securely.

### 5. 25 Killercoda Hands-On Tasks
*Target Platform: [Killercoda Docker Playground](https://killercoda.com/playgrounds/scenario/docker)* *(Note: For AWS ECR tasks requiring AWS CLI, use mocked local tags or Killercoda's cloud sandbox environment).*

| # | Task Name | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake |
|:---|:---|:---|:---|:---|:---|
| 1 | Check Compose Version | `docker compose version` | Displays installed Compose plugin version | `docker compose` | Using old hyphenated syntax `docker-compose` instead of `docker compose` |
| 2 | Create Compose Workspace | `mkdir compose-lab && cd compose-lab` | Creates clean project directory | `pwd` | Executing commands outside project path |
| 3 | Write Basic Compose File | `echo -e "services:\n  web:\n    image: nginx\n    ports:\n      - \"8080:80\"" > docker-compose.yml` | YAML file generated | `cat docker-compose.yml` | Incorrect YAML indentation (spaces vs tabs) |
| 4 | Spin Up Compose Stack | `docker compose up -d` | Pulls Nginx and starts container in background | `docker compose ps` | Running `up` without `-d` blocking the terminal |
| 5 | Verify Compose Service | `curl localhost:8080` | Returns default Nginx welcome page | `docker compose logs` | Checking wrong host port |
| 6 | Scale Compose Service | `docker compose up -d --scale web=3` *(Note: requires unique ports or load balancer in real setup)* | Scales service instances | `docker compose ps` | Port collision errors when scaling fixed port mappings |
| 7 | Stop Compose Stack | `docker compose stop` | Stops running containers without removing them | `docker compose ps -a` | Using `down` when you only want to temporarily pause |
| 8 | Down Compose Stack | `docker compose down` | Stops and removes containers and default networks | `docker ps` | Forgetting that `--volumes` (`-v`) is required to wipe named volumes |
| 9 | Add Environment File | `echo "PORT=5000" > .env` | Creates environment file | `cat .env` | Putting quotes or spaces around variable equals signs |
| 10 | Use Env Vars in Compose | Add `environment:` block referencing `${PORT}` in Compose | Injects variables successfully | `docker compose config` | Not matching variable names between `.env` and Compose file |
| 11 | Define Named Volume in Compose| Add `volumes:` section to `docker-compose.yml` for database persistence | Configures persistent storage declaratively | `docker compose volume ls` | Incorrect volume driver mapping syntax |
| 12 | Define Custom Network in Compose| Add `networks:` block to isolate multi-tier services | Creates custom bridge network | `docker network ls` | Attaching services to undeclared networks |
| 13 | Build Image via Compose | Add `build: .` context instruction under a service | Builds custom Dockerfile during stack spin-up | `docker compose images` | Pointing build context to invalid directory paths |
| 14 | Docker Hub Login | `docker login` | Prompts for credentials, logs into Docker Hub | `cat ~/.docker/config.json` | Using plain text passwords instead of Docker Hub Access Tokens |
| 15 | Tag Image for Docker Hub | `docker tag my-app:latest username/my-app:v1.0` | Creates remote repository tag pointer | `docker images` | Not prefixing tag with correct Docker Hub username |
| 16 | Push Image to Docker Hub | `docker push username/my-app:v1.0` | Uploads image layers to Docker Hub | Check Docker Hub web dashboard | Pushing without logging in first |
| 17 | Pull Image from Docker Hub | `docker pull username/my-app:v1.0` | Downloads image from public registry | `docker images` | Trying to push/pull private repositories without permission |
| 18 | Inspect Image Digest | `docker inspect --format='{{index .RepoDigests 0}}' username/my-app:v1.0` | Returns unique cryptographic content digest | `docker pull username/my-app@sha256:...` | Confusing tag hashes with image content digests |
| 19 | AWS ECR Login Simulation | `aws ecr get-login-password --region us-east-1 \| docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com` | Authenticates Docker client with ECR | `docker login` status check | Invalid AWS credentials or missing IAM permissions |
| 20 | Create ECR Repository (CLI)| `aws ecr create-repository --repository-name my-enterprise-app --region us-east-1` | Creates remote AWS ECR repository | `aws ecr describe-repositories` | Insufficient AWS CLI configuration |
| 21 | Tag Image for AWS ECR | `docker tag my-app:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-enterprise-app:v1.0` | Prepares image tag for AWS registry | `docker images` | Typos in the 12-digit AWS account ID or region |
| 22 | Push Image to AWS ECR | `docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-enterprise-app:v1.0` | Uploads layers to AWS ECR | Check AWS ECR console dashboard | Forgetting to authenticate ECR session before pushing |
| 23 | Pull Image from AWS ECR | `docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-enterprise-app:v1.0` | Downloads image from AWS registry | `docker images` | Expired ECR auth token (tokens expire after 12 hours) |
| 24 | Compose Registry Deployment | Configure Compose file to pull pre-built images from Docker Hub or ECR | Orchestrates cloud-registry images seamlessly | `docker compose pull` | Trying to build local services that reference remote registry URIs |
| 25 | Comprehensive Final Cleanup | `docker compose down --volumes --rmi all && docker system prune -a -f` | Complete system wipe and teardown | `docker ps -a && docker images` | Running destructive cleanup on shared servers |

***

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Session 4: Docker Compose, Docker Hub, and AWS ECR)

These mini-projects focus on multi-container orchestration with Docker Compose, environment configuration, and pushing/pulling artifacts to public and private cloud registries (Docker Hub & AWS ECR). Students will build a dedicated GitHub repository (`docker-orchestration-registry-portfolio`) to showcase these artifacts.

---

### Part B1: Projects 1–12 (Docker Compose Orchestration)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **Single Service Compose** | Deploy an Nginx server using a basic `docker-compose.yml` file. | Introduction to declarative infrastructure. | Nginx, Compose | `docker-compose.yml` + Terminal logs. |
| **2** | **Two-Tier Web & DB Stack** | Spin up an Nginx web server and a PostgreSQL database in a single stack. | Multi-container dependency orchestration. | Nginx, Postgres, Compose | Running container stack proof. |
| **3** | **Environment File Injection** | Pass database passwords and ports securely using an external `.env` file. | Twelve-Factor App configuration management. | Compose, `.env` | `.env` template and compose file. |
| **4** | **Custom Network Compose** | Define a custom bridge network inside `docker-compose.yml` for isolated communication. | Declarative networking. | Compose, Networks | `docker network ls` confirmation. |
| **5** | **Named Volume Persistence** | Configure named volumes in Compose to ensure database data survives `compose down`. | Persistent data management in Compose. | Postgres, Volumes | Volume verification after stack teardown. |
| **6** | **Build Context Compose** | Build a custom local Dockerfile directly inside a Compose service definition. | Integrated local build pipelines. | Dockerfile, Compose | Successful build and run log. |
| **7** | **Depends_On Health Ordering** | Use `depends_on` with condition checks to start the database before the API service. | Startup race condition prevention. | Compose | Startup sequence logs. |
| **8** | **Scale Service Instances** | Scale a worker service to 3 replicas using `docker compose up -d --scale worker=3`. | Horizontal scaling basics. | Compose | `docker compose ps` showing 3 instances. |
| **9** | **Compose Log Aggregation** | Tail logs across all services simultaneously using `docker compose logs -f`. | Centralized debugging. | Compose | Log output screenshot. |
| **10** | **Override File Pattern** | Use `docker-compose.override.yml` to inject development settings over production defaults. | Multi-environment configuration management. | Compose | Config inspection output. |
| **11** | **Resource Limits in Compose**| Enforce CPU and memory limits per service inside the compose file. | Resource governance. | Compose | `docker stats` verification. |
| **12** | **Compose Troubleshooting Lab**| Intentionally break a compose file syntax/dependency and document the fix. | Incident response. | Compose | Markdown troubleshooting report. |

---

### Part B2: Projects 13–25 (Docker Hub, AWS ECR & Cloud Registries)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Docker Hub Authentication**| Authenticate local Docker client with Docker Hub securely using Access Tokens. | Registry authentication security. | Docker Hub | Successful login confirmation log. |
| **14** | **Tag & Push to Docker Hub** | Tag a local image with your Docker Hub username and push it to a public repository. | Public artifact publishing. | Docker Hub | Public repo link & push logs. |
| **15** | **Pull & Run from Hub** | Pull your pushed image from Docker Hub onto a fresh machine and run it. | End-to-end artifact verification. | Docker Hub | Running container verification. |
| **16** | **Semantic Version Tagging** | Tag an image with multiple versions (`v1.0.0`, `v1`, `latest`) and push all tags. | Release management & versioning. | Docker Hub | Hub repository tags dashboard screenshot. |
| **17** | **AWS ECR Auth Simulation** | Simulate or execute AWS ECR login using `aws ecr get-login-password`. | Cloud registry authentication. | AWS ECR, AWS CLI | Auth success token generation log. |
| **18** | **Create ECR Repository** | Create a private AWS ECR repository using the AWS CLI (`aws ecr create-repository`). | Infrastructure-as-Code registry setup. | AWS ECR | CLI JSON response output. |
| **19** | **Tag for AWS ECR** | Re-tag a local image to match the full ECR registry URI schema. | Cloud deployment preparation. | AWS ECR | `docker images` showing ECR URI tag. |
| **20** | **Push to AWS ECR** | Push the production image layers up to your private AWS ECR repository. | Cloud artifact publishing. | AWS ECR | Successful push layer transfer log. |
| **21** | **Pull from AWS ECR** | Pull the production image down from AWS ECR to verify retrieval permissions. | Secure deployment validation. | AWS ECR | Local `docker images` entry. |
| **22** | **Compose with Registry Images**| Configure a `docker-compose.yml` to pull pre-built images directly from Docker Hub / ECR. | Cloud-native deployment orchestration. | Compose, ECR | Running stack pulling from cloud registry. |
| **23** | **Image Digest Inspection** | Inspect and document the immutable SHA256 content digest of a pushed registry image. | Supply chain security & immutability. | Docker CLI | Digest inspection log. |
| **24** | **Registry Cleanup Automation**| Write a script to clean up local images and remove untagged remote repository tags. | Storage hygiene. | Bash | Executable cleanup script. |
| **25** | **Capstone: The Complete Pipeline**| A repository containing a multi-service Compose app, custom Dockerfile, and ECR push scripts. | **Resume Portfolio Artifact.** | All Stacks | Professional GitHub Repository. |

---

### 🚀 LinkedIn/GitHub Details for Session 4

**GitHub Repo Structure:**
```text
docker-orchestration-registry-portfolio/
├── README.md
├── 02-two-tier-compose/
├── ...
├── 20-ecr-push-pipeline/
└── 25-capstone-complete-pipeline/
```

**LinkedIn Post Template:**
> 🚀 **Docker Mastery Journey — Session 4 Completed! (Course Finished!)**
> 
> I have officially completed my intensive Docker training course! In today's final session, I mastered multi-container orchestration and cloud registries!
> 
> **Key Achievements:**
> 🐳 Authored declarative `docker-compose.yml` stacks with `.env` secrets and persistent volumes.
> 📦 Authenticated, tagged, and published production images to **Docker Hub**.
> ☁️ Created repositories, pushed, and pulled secure container artifacts using **AWS ECR**.
> 
> 🍌 *[Insert Screenshot: Terminal showing successful `docker compose up` and ECR push logs]*
> 
> Check out my complete orchestration portfolio on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #DevOps #Docker #DockerCompose #AWSECR #CloudNative #TechPortfolio #JobReady

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**

# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 4)

This final part of **Session 4** covers interview-level technical questions regarding Docker Compose, environment secrets management, Docker Hub, and AWS ECR workflows, along with templates for your final course completion documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Compose & Registries)

#### **Category 1: Docker Compose Architecture & Syntax**
1. **Q: What is Docker Compose, and what problem does it solve?**
   - **A:** Docker Compose is a tool for defining and running multi-container Docker applications. It allows you to manage multi-service architectures (networking, volumes, environment variables) declaratively using a single YAML file (`docker-compose.yml`), eliminating complex manual multi-step shell commands.
2. **Q: What is the difference between `docker compose up` and `docker compose start`?**
   - **A:** `docker compose up` creates and starts containers (building images if necessary) based on the compose configuration. `docker compose start` only starts containers that have *already* been created but are currently stopped.
3. **Q: What does the `depends_on` instruction do in a Compose file?**
   - **A:** It defines service startup and shutdown dependencies, ensuring that dependent services (like an API) are started after foundational services (like a database) are initiated. *(Note: In modern Compose, use condition checks like `service_healthy` to wait until the service is fully ready).*
4. **Q: How do you scale a service instance in Docker Compose?**
   - **A:** Using the `--scale` flag during execution: `docker compose up -d --scale worker=3`.
5. **Q: What is the purpose of the `docker-compose.override.yml` file?**
   - **A:** Docker Compose automatically reads this file to merge or override configurations over the default `docker-compose.yml`, which is ideal for injecting local development settings without modifying production configurations.

#### **Category 2: Environment Configuration & Secrets**
6. **Q: How do you pass environment variables from an external file into a Compose stack?**
   - **A:** By placing an `.env` file in the same directory as the Compose file, or by explicitly declaring `env_file: .env` under a service definition.
7. **Q: What is the syntax for referencing an environment variable inside a `docker-compose.yml` file?**
   - **A:** Using shell-style interpolation: `${VARIABLE_NAME}` or `${VARIABLE_NAME:-default_value}`.
8. **Q: Why should you avoid hardcoding database passwords directly inside a `docker-compose.yml` file?**
   - **A:** Hardcoding secrets in plaintext YAML files exposes sensitive credentials if the repository is pushed to public or unencrypted version control systems. They should always be injected via `.env` files or secure secret managers.
9. **Q: How do you verify the final resolved configuration of your Compose file?**
   - **A:** Running `docker compose config` parses the YAML file, evaluates environment variables, and prints the complete merged configuration.
10. **Q: What command stops a Compose stack *and* deletes its associated named volumes?**
    - **A:** `docker compose down -v` (or `--volumes`).

#### **Category 3: Docker Hub & Image Publishing**
11. **Q: How do you authenticate your local Docker CLI with Docker Hub from the terminal?**
    - **A:** Using `docker login` (it is strongly recommended to use a Docker Hub Personal Access Token instead of your plaintext account password).
12. **Q: What naming convention must you follow when tagging a local image for pushing to Docker Hub?**
    - **A:** The tag must start with your Docker Hub username or organization prefix: `<docker_hub_username>/<repository_name>:<tag>`.
13. **Q: How do you push a tagged image to Docker Hub?**
    - **A:** `docker push <docker_hub_username>/<repository_name>:<tag>`
14. **Q: What is an image digest, and why is it important for security?**
    - **A:** An image digest is a unique cryptographic SHA256 hash representing the exact content of an image layer manifest. Pinning images by digest guarantees immutability, ensuring that downstream deployments always run the exact same code even if a tag (like `latest`) is overwritten.
15. **Q: Can you host private repositories on Docker Hub?**
    - **A:** Yes, Docker Hub supports both public and private repositories, though private repositories may require specific plan tiers or access controls.

#### **Category 4: AWS Elastic Container Registry (ECR)**
16. **Q: What is AWS ECR?**
    - **A:** Amazon Elastic Container Registry (ECR) is a fully managed, highly secure private Docker container registry hosted by AWS that makes it easy to store, manage, and deploy container images.
17. **Q: How do you authenticate your Docker client with AWS ECR?**
    - **A:** By generating an auth token via the AWS CLI and piping it into Docker login:
      `aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com`
18. **Q: How long do AWS ECR authentication tokens last before expiring?**
    - **A:** AWS ECR auth tokens expire after **12 hours**, requiring re-authentication before pushing or pulling images.
19. **Q: What is the URL structure of an AWS ECR repository?**
    - **A:** `<aws_account_id>.dkr.ecr.<region>.amazonaws.com/<repository_name>:<tag>`
20. **Q: How do you create a new ECR repository using the AWS CLI?**
    - **A:** `aws ecr create-repository --repository-name <repo_name> --region <region>`
21. **Q: What IAM permissions are required to push images to AWS ECR?**
    - **A:** The IAM user or role requires permissions such as `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:CompleteLayerUpload`, `ecr:UploadLayerPart`, and `ecr:PutImage`.

#### **Category 5: Troubleshooting & Scenarios**
22. **Q: You run `docker compose up`, and a service fails because it cannot connect to a database. What is the likely cause?**
    - **A:** The database service is either still initializing or lacks a proper `depends_on` health condition check, causing the API container to attempt connection before the database is ready.
23. **Q: You try to push an image to Docker Hub, but get a "denied: requested access to the resource is denied" error. Why?**
    - **A:** You either forgot to run `docker login`, your auth token expired, or you are trying to push to a namespace/username that you do not own.
24. **Q: An AWS ECR `docker push` fails with an invalid repository name error. What went wrong?**
    - **A:** The local image tag does not match the precise 12-digit AWS account ID, correct region, or repository name configured in ECR.
25. **Q: How do you clean up all local containers, networks, and orphaned volumes created by a Compose stack?**
    - **A:** `docker compose down --volumes --remove-orphans`

---

### 8. LinkedIn Posting Template (Course Completion)
> 🎓 **I am officially a Job-Ready Docker User! Course Completed!**
> 
> Today, I successfully finished my comprehensive DevOps Docker training course! Over 4 intensive sessions, I transitioned from basic CLI commands to production-grade container orchestration.
> 
> **What I Mastered Across the Course:**
> 🛠️ **Session 1:** Container lifecycles, CLI mastery, and resource monitoring.
> 🏗️ **Session 2:** Production Dockerfiles, layer caching, security hardening, and **Multi-Stage Builds** (reducing image sizes by 90%+).
> 🌐 **Session 3:** Custom bridge networks, container DNS discovery, Named Volumes, and Bind Mounts.
> 🐳 **Session 4:** Multi-container orchestration via **Docker Compose**, environment secrets, and cloud publishing to **Docker Hub** & **AWS ECR**.
> 
> I've documented all my code, labs, and 10 major capstone projects in my GitHub repository!
> 
> 🔗 **Check out my portfolio:** [Insert Your GitHub Portfolio Link]
> 
> Ready for the next step in my DevOps journey! 🚀
> 
> #DevOps #Docker #DockerCompose #AWSECR #CloudNative #TechPortfolio #JobReady #ContinuousLearning

---

### 9. GitHub Documentation Snippet
*Copy this final section into your main course portfolio repository `README.md`.*

```markdown
# DevOps Docker Training & Capstone Portfolio

## 📌 Overview
This repository houses my complete labs, mini-projects, and enterprise capstones completed during my intensive **Docker & Containerisation Training Course**. 

## 🗺️ Course Modules Completed
1. **Module 1: Docker Fundamentals** — CLI lifecycle management, image architecture, and resource monitoring.
2. **Module 2: Dockerfiles & Multi-Stage Builds** — Optimization, layer caching, non-root security, and scratch deployments.
3. **Module 3: Networking & Volumes** — Custom bridge networks, container DNS discovery, named volumes, and bind mounts.
4. **Module 4: Orchestration & Registries** — Declarative multi-container stacks via Docker Compose, Docker Hub, and AWS ECR publishing.

## 🏆 Major Capstone Projects Included
- Three-Tier Production Stack (Node.js + PostgreSQL + Redis)
- Zero-OS Go Microservice (`FROM scratch`)
- Enterprise Java Spring Boot Network Segmentation
- Self-Healing Architecture with Native HEALTHCHECKs
- Disaster Recovery Automated Backup Engine
- Ultimate Production Cloud Deployment Masterpiece

## 🚀 Author
- **Name:** [Your Name]
- **Role:** DevOps Engineer / Cloud Native Practitioner
```

---

### 10. Assessment and Rubric (Final Course Evaluation)
*For Instructors or Final Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Compose Orchestration** | Struggles to write YAML; relies on manual single-container runs. | Authors working multi-service Compose files with basic `.env` secrets. | Implements health-check conditions, service scaling, override patterns, and multi-network topologies. |
| **Cloud Registry Workflows** | Cannot push/pull images; unfamiliar with ECR/Hub auth. | Successfully tags and pushes images to Docker Hub and AWS ECR. | Implements immutable image digest pinning, multi-arch builds, and automated registry release pipelines. |
| **Overall Capstone Quality** | Incomplete projects; unstructured repositories. | Well-organized repository with clean README documentation. | Production-grade codebases featuring hardened multi-stage Dockerfiles, persistent named volumes, and professional portfolio updates. |

Here are the reference solutions, implementation steps, and command snippets for **all 25 mini-projects** from Session 4 (Docker Compose, Docker Hub, and AWS ECR). You can use these keys to grade student submissions or share them as reference implementations.

---

### Project 1: Single Service Compose
* **Objective:** Deploy an Nginx server using a basic `docker-compose.yml` file.
* **Solution / Steps:**
  1. Create `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       web:
         image: nginx:alpine
         ports:
           - "8080:80"
     ```
  2. Run the stack: `docker compose up -d`
  3. Verify: `curl localhost:8080`

---

### Project 2: Two-Tier Web & DB Stack
* **Objective:** Spin up an Nginx web server and a PostgreSQL database in a single stack.
* **Solution / Steps:**
  1. Create `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       web:
         image: nginx:alpine
       db:
         image: postgres:14-alpine
         environment:
           POSTGRES_PASSWORD: secretpassword
     ```
  2. Run: `docker compose up -d`
  3. Verify running containers: `docker compose ps`

---

### Project 3: Environment File Injection
* **Objective:** Pass database passwords and ports securely using an external `.env` file.
* **Solution / Steps:**
  1. Create `.env`:
     ```env
     POSTGRES_PASSWORD=mysecurepassword
     APP_PORT=8080
     ```
  2. Create `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       db:
         image: postgres:14-alpine
         environment:
           POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
     ```
  3. Run: `docker compose up -d`

---

### Project 4: Custom Network Compose
* **Objective:** Define a custom bridge network inside `docker-compose.yml` for isolated communication.
* **Solution / Steps:**
  1. Configure networks in `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       app:
         image: alpine
         command: sleep 3600
         networks:
           - custom-net
     networks:
       custom-net:
         driver: bridge
     ```
  2. Run and check: `docker network ls`

---

### Project 5: Named Volume Persistence
* **Objective:** Configure named volumes in Compose to ensure database data survives `compose down`.
* **Solution / Steps:**
  1. Configure volumes in `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       db:
         image: postgres:14-alpine
         environment:
           POSTGRES_PASSWORD: pass
         volumes:
           - db_data:/var/lib/postgresql/data
     volumes:
       db_data:
     ```
  2. Run `docker compose down` and verify the volume still exists via `docker volume ls`.

---

### Project 6: Build Context Compose
* **Objective:** Build a custom local Dockerfile directly inside a Compose service definition.
* **Solution / Steps:**
  1. Create a basic `Dockerfile` and a `docker-compose.yml`:
     ```yaml
     version: '3.8'
     services:
       custom-app:
         build: .
         ports:
           - "5000:5000"
     ```
  2. Run: `docker compose up --build -d`

---

### Project 7: Depends_On Health Ordering
* **Objective:** Use `depends_on` to start the database before the API service.
* **Solution / Steps:**
  1. Configure dependency order:
     ```yaml
     version: '3.8'
     services:
       api:
         image: alpine
         depends_on:
           - db
       db:
         image: postgres:14-alpine
         environment:
           POSTGRES_PASSWORD: pass
     ```

---

### Project 8: Scale Service Instances
* **Objective:** Scale a worker service to 3 replicas using the CLI scale flag.
* **Solution / Steps:**
  1. Define a worker service in compose, then run:
     ```bash
     docker compose up -d --scale worker=3
     ```
  2. Verify: `docker compose ps`

---

Here is a beginner-friendly, step-by-step guide in clean Markdown so you can copy it directly into your Obsidian notes and practice all four projects (Projects 9, 10, 11, and 12) on Docker Desktop.

All four projects build smoothly inside one practice folder so you don't have to start over from scratch each time.

---

# Docker Compose Hands-On Lab (Projects 9 to 12)

### Before You Start: Folder Setup

Open **Docker Desktop** (make sure the bottom-left icon is green) and open your terminal (WSL2 Ubuntu or Git Bash). Create a clean workspace folder:

```bash
mkdir -p ~/compose-mini-projects
cd ~/compose-mini-projects

```

*Verification:* Run `pwd` to confirm you are inside `/home/<your-user>/compose-mini-projects`.

---

## Project 9: Compose Log Aggregation

### What Is This & Why Do We Use It?

When your app has multiple containers (like a web server + a database), checking logs one by one is slow. `docker compose logs` combines the live messages from **every container** into one color-coded screen so you can watch them talk to each other in real time.

### Step 1: Create a Multi-Service `compose.yaml` File

Create a file named `compose.yaml` with two services: a web server (`web`) and a background worker (`worker`) that prints a message every 3 seconds.

```bash
cat <<'EOF' > compose.yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8085:80"

  worker:
    image: alpine:latest
    command: sh -c "while true; do echo 'Worker heartbeat: processing queue...'; sleep 3; done"
EOF

```

### Step 2: Start Both Containers in the Background

```bash
docker compose up -d

```

*(The `-d` flag stands for "detached", which runs containers in the background so you get your terminal prompt back.)*

*Verification:* Run `docker compose ps` and confirm both `web-1` and `worker-1` show status `Up`.

### Step 3: Watch Combined Live Logs

```bash
docker compose logs -f

```

*(The `-f` flag stands for "follow", which streams new logs live as they happen.)*

### Step 4: Generate Web Traffic to See Both Streams Together

Open a **second terminal window** (or open `http://localhost:8085` in your browser) and run:

```bash
curl http://localhost:8085

```

*Verification:* Look at your first terminal—you will see color-coded lines from `worker-1` (`Worker heartbeat...`) mixed live with HTTP `GET / 200` access logs from `web-1`.

Press **`Ctrl + C`** in the log terminal to stop watching (your containers keep running safely in the background).

---

## Project 10: Override File Pattern (`compose.override.yaml`)

### What Is This & Why Do We Use It?

In real projects, your main `compose.yaml` holds clean **production defaults**. Instead of editing that main file on your laptop and accidentally pushing test settings to GitHub, Docker Compose automatically looks for a second file called `compose.override.yaml` (or `docker-compose.override.yml`) and **merges** your local development settings on top of it.

### Step 1: Create `compose.override.yaml`

Let's override the `web` service to add a development environment variable (`APP_ENV=local-dev`) and expose an extra local port (`8086:80`) without touching `compose.yaml`.

```bash
cat <<'EOF' > compose.override.yaml
services:
  web:
    ports:
      - "8086:80"
    environment:
      - APP_ENV=local-dev
      - DEBUG_MODE=true
EOF

```

### Step 2: Preview the Merged Configuration (Before Starting Anything)

```bash
docker compose config

```

*Verification:* Look at the output under `web:`. You will see **both** ports (`8085` from `compose.yaml` and `8086` from `compose.override.yaml`) plus your new `APP_ENV: local-dev` variable merged automatically.

### Step 3: Apply the Override & Test It

```bash
docker compose up -d
curl -I http://localhost:8086

```

*Verification:* Both `http://localhost:8085` and `http://localhost:8086` return `HTTP/1.1 200 OK`, and running `docker compose exec web env | grep APP_ENV` prints `APP_ENV=local-dev`.

*(Clean up the override file before Project 11 so your workspace stays tidy: `rm compose.override.yaml`)*

---

## Project 11: Resource Limits in Compose

### What Is This & Why Do We Use It?

By default, a single buggy container can eat 100% of your laptop's RAM and CPU, freezing Docker Desktop. Adding `deploy.resources.limits` puts a hard ceiling on how much CPU and memory a container is allowed to consume.

### Step 1: Update `compose.yaml` with CPU and Memory Limits

```bash
cat <<'EOF' > compose.yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8085:80"
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 256M

  worker:
    image: alpine:latest
    command:
      - sh
      - -c
      - "while true; do echo 'Running within limits...'; sleep 5; done"
    deploy:
      resources:
        limits:
          cpus: "0.25"
          memory: 128M
EOF

```

*(Here, `0.50` means half of one CPU core, and `256M` caps memory at 256 Megabytes.)*

### Step 2: Apply the Updated Limits

```bash
docker compose up -d

```

*Verification:* Docker recreates `web` and `worker` with the new limits.

### Step 3: Verify Live Resource Caps

Run `docker stats --no-stream` (or check the **Stats** tab inside Docker Desktop for the container):

```bash
docker stats --no-stream

```

*Verification:* Under the `MEM USAGE / LIMIT` column, `web-1` shows a cap of **`256MiB`** and `worker-1` shows **`128MiB`**.

---

## Project 12: Compose Troubleshooting Lab

### What Is This & Why Do We Use It?

YAML files are strict about spaces (tabs are forbidden, and wrong indentation breaks the structure). `docker compose config` acts like a spell-checker for your Compose file—it catches syntax, indentation, and port mistakes *before* you try to start containers.

### Step 1: Intentionally Break the File (Simulate a Real Mistake)

Run this command to create a broken file (`compose-broken.yaml`) with **two common beginner errors**: wrong indentation on `ports:` and a duplicate host port (`8085` used twice):

```bash
cat <<'EOF' > compose-broken.yaml
services:
  web-one:
    image: nginx:alpine
  ports:
    - "8085:80"

  web-two:
    image: nginx:alpine
    ports:
      - "8085:80"
EOF

```

### Step 2: Diagnose the Error Using `docker compose config`

```bash
docker compose -f compose-broken.yaml config

```

*Verification:* Instead of crashing mid-startup, Docker immediately prints:
`validating .../compose-broken.yaml: (root) Additional property ports is not allowed`
This tells you `ports:` was indented too far to the left (aligned with `web-one` instead of nested inside `web-one`).

### Step 3: Fix the Indentation and Spot the Port Collision

Fix the indentation, then test what happens when two services share host port `8085`:

```bash
cat <<'EOF' > compose-broken.yaml
services:
  web-one:
    image: nginx:alpine
    ports:
      - "8085:80"

  web-two:
    image: nginx:alpine
    ports:
      - "8085:80"
EOF

docker compose -f compose-broken.yaml up -d

```

*Verification:* `web-one` starts, while `web-two` fails with: `Bind for 0.0.0.0:8085 failed: port is already allocated`. Changing `web-two`'s host port to `"8087:80"` resolves the collision completely.

### Step 4: Clean Up Your Lab Workspace

When you finish all four projects, stop and remove the practice containers cleanly:

```bash
docker compose -f compose-broken.yaml down 2>/dev/null || true
docker compose down
rm -f compose-broken.yaml

```

*Verification:* `docker compose ps` shows an empty list.

---


### Project 13: Docker Hub Authentication
* **Objective:** Authenticate local Docker client with Docker Hub securely using Access Tokens.
* **Solution / Steps:**
  1. Run: `docker login`
  2. Enter username and Personal Access Token (PAT) when prompted.

---

### Project 14: Tag & Push to Docker Hub
* **Objective:** Tag a local image and push it to a public Docker Hub repository.
* **Solution / Steps:**
  ```bash
  docker tag my-local-app:latest yourusername/my-local-app:v1.0
  docker push yourusername/my-local-app:v1.0
  ```

---

### Project 15: Pull & Run from Hub
* **Objective:** Pull your pushed image from Docker Hub and run it.
* **Solution / Steps:**
  ```bash
  docker pull yourusername/my-local-app:v1.0
  docker run -d -p 8080:80 yourusername/my-local-app:v1.0
  ```

---

### Project 16: Semantic Version Tagging
* **Objective:** Tag an image with multiple versions (`v1.0.0`, `v1`, `latest`) and push all tags.
* **Solution / Steps:**
  ```bash
  docker tag my-app:latest user/app:v1.0.0
  docker tag my-app:latest user/app:v1
  docker tag my-app:latest user/app:latest
  docker push --all-tags user/app
  ```

---

### Project 17: AWS ECR Auth Simulation
* **Objective:** Generate an AWS ECR login password token via AWS CLI.
* **Solution / Steps:**
  ```bash
  aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
  ```

---

### Project 18: Create ECR Repository
* **Objective:** Create a private AWS ECR repository using the AWS CLI.
* **Solution / Steps:**
  ```bash
  aws ecr create-repository --repository-name enterprise-api --region us-east-1
  ```

---

### Project 19: Tag for AWS ECR
* **Objective:** Re-tag a local image to match the full ECR registry URI schema.
* **Solution / Steps:**
  ```bash
  docker tag enterprise-api:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/enterprise-api:v1.0
  ```

---

### Project 20: Push to AWS ECR
* **Objective:** Push the production image layers up to your private AWS ECR repository.
* **Solution / Steps:**
  ```bash
  docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/enterprise-api:v1.0
  ```

---

### Project 21: Pull from AWS ECR
* **Objective:** Pull the production image down from AWS ECR to verify retrieval permissions.
* **Solution / Steps:**
  ```bash
  docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/enterprise-api:v1.0
  ```

---

### Project 22: Compose with Registry Images
* **Objective:** Configure a `docker-compose.yml` to pull pre-built images directly from Docker Hub or ECR.
* **Solution / Steps:**
  1. Reference remote registry URIs in compose:
     ```yaml
     services:
       api:
         image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/enterprise-api:v1.0
     ```
  2. Run: `docker compose pull && docker compose up -d`

---

### Project 23: Image Digest Inspection
* **Objective:** Inspect and document the immutable SHA256 content digest of a pushed registry image.
* **Solution / Steps:**
  ```bash
  docker inspect --format='{{index .RepoDigests 0}}' yourusername/my-local-app:v1.0
  ```

---

### Project 24: Registry Cleanup Automation
* **Objective:** Write a script to clean up local images and remove stale build cache artifacts.
* **Solution / Steps:**
  ```bash
  #!/bin/bash
  echo "Cleaning up local container cache and unused images..."
  docker system prune -a -f --volumes
  echo "Cleanup complete!"
  ```

---

### Project 25: Capstone - The Complete Pipeline
* **Objective:** Combine a multi-service Compose app, custom Dockerfile, and ECR push scripts into a professional GitHub repository.
* **Solution / Steps:**
  1. Structure repo containing `docker-compose.yml`, multi-stage `Dockerfile`, `.env.example`, and deployment shell scripts. Push to GitHub to finalize the portfolio.
 
Here is a clear, zero-jargon Markdown classroom lab designed to show your students **why containers are ephemeral (temporary)** by default, how data vanishes when a container is removed, and how **Docker Volumes** solve this problem permanently.

---

```markdown
# Why Containers Are Ephemeral & Why We Use Volumes

## 1. The Classroom Analogy: "The Whiteboard vs. The Notebook"

Before running any commands, give your students this simple picture:

* **A Container's Internal Disk = A Classroom Whiteboard:**
  * You can write notes on it while class is running (`docker run`).
  * The moment the class ends and the janitor wipes the board (`docker rm`), **everything written on it is gone forever**.
* **A Docker Volume = Your Personal Notebook:**
  * It sits **outside** the classroom on the host machine.
  * Even if the classroom is demolished and rebuilt (`docker rm` + new `docker run`), you bring your notebook into the new room and **all your notes are still there**.

---

## 2. Part 1: Prove Containers Are Ephemeral (Watch Data Disappear!)

In this 3-step demo, students write a file inside a container, delete the container, start a new one from the same image, and discover the file is gone.

### Step 1: Start a Container and Write a File Inside It
```bash
docker run -d --name whiteboard-box alpine:3.20 sleep 3600

# Create a file inside the container's internal filesystem
docker exec whiteboard-box sh -c "echo 'Student Attendance: 25 present' > /tmp/notes.txt"

# Verify the file exists right now
docker exec whiteboard-box cat /tmp/notes.txt

```

* **What happens:** The file `/tmp/notes.txt` is written to the container's thin **writable layer** (OverlayFS).

---

### Step 2: Delete the Container (`docker rm -f`)

```bash
docker rm -f whiteboard-box

```

* **What happens:** Docker deletes the container **and** its writable layer together. The whiteboard is wiped clean.

---

### Step 3: Start a New Container from the Exact Same Image

```bash
docker run -d --name whiteboard-box-2 alpine:3.20 sleep 3600

# Try to read the file again
docker exec whiteboard-box-2 cat /tmp/notes.txt || echo "DATA LOST: Containers are ephemeral!"

# Clean up
docker rm -f whiteboard-box-2

```

* **Classroom Takeaway:** Images (`alpine:3.20`) are read-only templates. Any changes made inside a running container live only as long as that container lives.

---

## 3. Part 2: Solve It with a Named Docker Volume (Watch Data Survive!)

Now repeat the exact same experiment—except attach a **Docker Volume** (`class-notebook`) to `/data`.

### Step 1: Create a Named Volume

```bash
docker volume create class-notebook

```

* **What happens:** Docker creates a managed storage folder on the Linux host (`/var/lib/docker/volumes/class-notebook/_data`) that lives **independently** of any container.

---

### Step 2: Mount the Volume (`-v`) into Container #1 and Save Data

```bash
docker run -d --name app-v1 -v class-notebook:/data alpine:3.20 sleep 3600

# Write data inside /data (which points to the volume)
docker exec app-v1 sh -c "echo 'Order #101: Paid ₹500' > /data/orders.txt"
docker exec app-v1 cat /data/orders.txt

```

---

### Step 3: Destroy Container #1 Completely

```bash
docker rm -f app-v1

```

* **Check if the volume still exists even with zero containers running:**
```bash
docker volume ls | grep class-notebook

```



---

### Step 4: Attach the Same Volume to Container #2 (Simulating an App Upgrade)

```bash
docker run -d --name app-v2 -v class-notebook:/data alpine:3.20 sleep 3600

# Read the file from the brand-new container!
docker exec app-v2 cat /data/orders.txt

```

* **Output:** `Order #101: Paid ₹500` — **100% preserved!**

---

## 4. Real-World Database Example (PostgreSQL)

Show students why this matters in production—if you upgrade PostgreSQL from `16.1` to `16.2` without a volume, you wipe the company's database:

```bash
# 1. Start Postgres with a named volume
docker run -d --name orders-db \
  -e POSTGRES_PASSWORD=secret \
  -v pg-orders-data:/var/lib/postgresql/data \
  postgres:16-alpine

sleep 4

# 2. Create a table and insert a row
docker exec orders-db psql -U postgres -c "CREATE TABLE sales(item text); INSERT INTO sales VALUES ('Laptop');"

# 3. Delete the database container!
docker rm -f orders-db

# 4. Start a brand-new Postgres container pointing to the same volume
docker run -d --name orders-db-upgraded \
  -e POSTGRES_PASSWORD=secret \
  -v pg-orders-data:/var/lib/postgresql/data \
  postgres:16-alpine

sleep 4

# 5. Query the table — the data is still there!
docker exec orders-db-upgraded psql -U postgres -c "SELECT * FROM sales;"

```

---

## 5. Clean Up Lab Resources

```bash
docker rm -f app-v2 orders-db-upgraded
docker volume rm class-notebook pg-orders-data

```

---

## 6. Quick Student Recap

| Storage Type | Where Data Lives | Survives `docker rm`? | Best Used For |
| --- | --- | --- | --- |
| **Container Writable Layer** | Inside the container | **No** (deleted with container) | Temporary logs, scratch calculations |
| **Named Volume (`-v name:/path`)** | Managed by Docker on host (`/var/lib/docker/volumes/`) | **Yes** | Databases (Postgres, MySQL, Redis), uploads |
| **Bind Mount (`-v ./src:/app`)** | Your specific host folder | **Yes** | Live source code editing during local dev |

```

```

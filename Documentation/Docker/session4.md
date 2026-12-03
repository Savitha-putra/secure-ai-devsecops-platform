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

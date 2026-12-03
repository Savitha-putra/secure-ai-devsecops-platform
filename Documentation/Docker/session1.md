Because of the high volume of requirements (25 tasks, 25 projects, and 25+ Q&A), this session will be delivered in **three parts** to ensure maximum quality and prevent the AI from cutting off the content.

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 1 — Docker Fundamentals

### 1. Session Goal
- Understand the Docker architecture (Client, Host, Registry).
- Differentiate between Docker Images and Containers.
- Master the essential Docker CLI for managing the container lifecycle.
- Successfully pull, run, manage, and clean up containers and images.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: What is Containerization? vs Virtual Machines |
| 0:15–0:40 | Concept Demo: Docker Engine, Images, and Containers |
| 0:40–1:40 | Hands-on: 25 Killercoda Tasks (The Core Practice) |
| 1:40–1:55 | Mini Project Preview & Industry Task Discussion |
| 1:55–2:00 | Recap and Session 2 Preview (Dockerfile) |

### 3. Industry Task
**The "Works on my Machine" Fix:**
"A developer has a Python script that runs perfectly on their laptop but fails on the production Linux server due to missing dependencies and version mismatches. Your task is to use Docker to pull a consistent environment, run the script inside a container, and verify that the environment is identical regardless of the host OS."

### 4. Core Concepts
- **Docker Engine:** The runtime that manages containers.
- **Image:** A read-only template (the "blueprint") containing the OS, code, and dependencies.
- **Container:** A running instance of an image (the "house" built from the blueprint).
- **Docker Registry:** A storage system for images (e.g., Docker Hub, AWS ECR).
- **Lifecycle:** Pull $\rightarrow$ Run $\rightarrow$ Stop $\rightarrow$ Remove.

### 5. 25 Killercoda Hands-On Tasks
*Target Platform: [Killercoda Docker Playground](https://killercoda.com/playgrounds/scenario/docker)*

| # | Task Name | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake |
|:---|:---|:---|:---|:---|:---|
| 1 | Verify Installation | `docker version` | Display Client & Server versions | `docker info` | Assuming Docker is installed without checking |
| 2 | Check System Info | `docker info` | Detailed system/kernel info | `docker info | grep Containers` | Overlooking host resource limits |
| 3 | First Container | `docker run hello-world` | "Hello from Docker!" message | `docker ps -a` | Forgetting that `hello-world` exits immediately |
| 4 | Pull an Image | `docker pull nginx` | Download nginx image | `docker images` | Trying to run before pulling (not an error, but slower) |
| 5 | List Images | `docker images` | Table showing local images | `docker images | grep nginx` | Confusing images with containers |
| 6 | Run Detached | `docker run -d --name web-server nginx` | Returns a long Container ID | `docker ps` | Forgetting `-d` (container stays in foreground) |
| 7 | List Running | `docker ps` | Show active containers | `docker ps --format "table {{.Names}}\t{{.Status}}"` | Looking for stopped containers in `ps` |
| 8 | List All | `docker ps -a` | Show all (running + stopped) | `docker ps -a | wc -l` | Thinking a stopped container is deleted |
| 9 | Stop Container | `docker stop web-server` | Container status changes to Exited | `docker ps` | Trying to stop a container that isn't running |
| 10 | Start Container | `docker start web-server` | Container status changes to Up | `docker ps` | Forgetting the container name or ID |
| 11 | Restart Container| `docker restart web-server` | Container stops and starts | `docker ps` | Using `restart` when `stop/start` is needed |
| 12 | Remove Container| `docker rm web-server` | Container is deleted | `docker ps -a` | Trying to remove a running container (use `-f`) |
| 13 | Force Remove | `docker rm -f web-server` | Running container is killed & removed | `docker ps -a` | Not knowing `-f` exists for emergency cleanup |
| 14 | Interactive Shell| `docker run -it alpine sh` | Opens a shell inside Alpine | `whoami` | Forgetting `-it` (terminal won't be interactive) |
| 15 | Exit Shell | `exit` | Returns to host terminal | `docker ps` | Using `Ctrl+C` (can sometimes kill the container) |
| 16 | View Logs | `docker logs web-server` | Display container stdout/stderr | `docker logs --tail 5 web-server` | Expecting logs from a container that didn't log |
| 17 | Inspect Metadata | `docker inspect web-server` | Huge JSON output of config | `docker inspect web-server | grep IPAddress` | Getting lost in the massive JSON output |
| 18 | Container Stats | `docker stats` | Live stream of CPU/Mem usage | `docker stats --no-stream` | Not realizing it's a live-updating stream |
| 19 | Container Process| `docker top web-server` | Shows processes inside container | `docker top web-server` | Expecting host processes instead of container ones |
| 20 | Image History | `docker history nginx` | List layers that make up the image | `docker history nginx | head -n 5` | Expecting code history instead of layer history |
| 21 | Remove Image | `docker rmi nginx` | Deletes the local image | `docker images` | Trying to delete an image being used by a container |
| 22 | Tag an Image | `docker tag nginx my-nginx:v1` | Creates a new tag for the image | `docker images | grep my-nginx` | Not understanding that tags are just pointers |
| 23 | Remove Unused | `docker system prune` | Deletes stopped containers/unused nets | `docker ps -a` | Running this without realizing it clears data |
| 24 | Check Port Map | `docker port web-server` | Shows mapped ports | `docker inspect --format='{{.NetworkSettings.IPAddress}}' web-server` | Forgetting that port mapping is defined at `run` |
| 25 | Cleanup All | `docker rm $(docker ps -aq) && docker rmi $(docker images -q)` | Deletes everything | `docker ps -a` | Running this on a production machine! |

***
To ensure I do not violate the quality rules or the "minimum 25" count by compressing the information, I am splitting **Part B** into two sub-parts.

# Part B: 25 Home Mini Projects (Part 1 of 2: Projects 1–12)

These projects are designed for students to build a "Docker Fundamentals" repository on GitHub, which serves as proof of skill for recruiters.

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **The Static Web Server** | Deploy a basic Nginx container with a custom `index.html`. | Understanding web service containerization. | Nginx, HTML | A running container + Screenshot of browser. |
| **2** | **Image Size Auditor** | Compare the disk footprint of `ubuntu` vs `alpine` images. | Optimization & Cost management mindset. | Docker CLI | A Markdown table in GitHub comparing sizes. |
| **3** | **Python Sandbox** | Run a simple Python script inside a container without local install. | Environment isolation & reproducibility. | Python, Alpine | Script + Console output log. |
| **4** | **Database Quick-Start** | Spin up a PostgreSQL container and verify connectivity. | Database containerization basics. | PostgreSQL | A screenshot of a successful `psql` connection. |
| **5** | **Redis Cache Runner** | Run a Redis instance and perform a `SET/GET` via CLI. | Understanding in-memory data stores. | Redis | `redis-cli` command logs. |
| **6** | **Env-Var Configurator** | Run a container and pass custom metadata via `-e` flags. | Configuration management principles. | Alpine, Bash | Proof of `echo $MY_VAR` inside the container. |
| **7** | **The Container Explorer** | Use `docker exec` to navigate and list files in a Debian container. | Debugging & Troubleshooting skills. | Debian, Bash | Screenshot of `ls -la` from inside the container. |
| **8** | **Version Tagging Lab** | Create three different tags (v1, v2, latest) for the same image. | Release management & Versioning. | Nginx | `docker images` output showing tags. |
| **9** | **The Log Detective** | Intentionally run a broken command and extract the error log. | Observability & Incident Response. | Any Image | A text file containing the extracted `docker logs`. |
| **10** | **Resource Monitor** | Use `docker stats` to track a container's CPU/RAM usage. | Capacity planning & Monitoring. | Docker CLI | A screenshot of the live `docker stats` dashboard. |
| **11** | **Container Hygiene Script**| A small Bash script to clean up all stopped containers. | Operational hygiene & Storage optimization. | Bash, Docker | A `.sh` file uploaded to GitHub. |
| **12** | **The Port Mapper** | Map a container's port 80 to host port 8080 and verify. | Understanding Network abstraction. | Nginx | Screenshot of `localhost:8080` in a browser. |

### 🚀 LinkedIn/GitHub Details for Projects 1–12

**GitHub Repo Structure (Recommended for all):**
```text
docker-fundamentals-portfolio/
├── README.md (Summary of all projects)
├── projects/
│   ├── 01-static-web-server/
│   │   ├── screenshots/
│   │   └── notes.md
│   ├── 02-image-audit/
│   │   └── comparison_table.md
│   └── ...
└── scripts/
    └── cleanup.sh
```

**LinkedIn Post Template (Apply to any of the above):**
> 🚀 **Day 1 of my Docker Journey: Mastered the Fundamentals!**
>
> I just completed the first module of my Docker training, focusing on the container lifecycle. I didn't just read the theory; I got my hands dirty with 25+ tasks on Killercoda!
>
> **Key Highlights:**
> ✅ Managed container lifecycles (Run, Stop, Inspect, Remove)
> ✅ Explored Image vs. Container architecture
> ✅ Performed resource monitoring and log analysis
> ✅ Built mini-projects like [Insert Project Name here, e.g., a Static Nginx Server]
>
> Check out my progress on GitHub: [Insert Your GitHub Link]
>
> #Docker #DevOps #Containerization #LearningJourney #CloudComputing #FreshersToDevOps

***

**Please reply "CONTINUE" to receive Part B (Part 2 of 2: Projects 13–25).**
**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Part 2 of 2: Projects 13–25)

The following projects complete the set. These are designed to move the student from "running a command" to "solving a problem," which is what recruiters look for.

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Multi-Container Ping** | Run two containers (Alpine & Ubuntu) and try to ping one from the other. | Troubleshooting network connectivity. | Alpine, Ubuntu | Log file showing successful/failed ping. |
| **14** | **The OS Inspector** | Pull Alpine, Ubuntu, and Centos; compare their file systems and sizes. | Understanding lightweight vs heavyweight base images. | Docker CLI | A comparison table in a Markdown file. |
| **15** | **Lifecycle Mastery** | Execute a full cycle: Run $\rightarrow$ Pause $\rightarrow$ Unpause $\rightarrow$ Stop $\rightarrow$ Start $\rightarrow$ RM. | Mastering container state management. | Docker CLI | A timestamped log of all commands. |
| **16** | **The Tagging Workflow** | Pull `nginx:latest`, tag it as `my-web:v1`, `my-web:v2`, and `my-web:prod`. | Understanding release versioning and stability. | Nginx | `docker images` screenshot showing all tags. |
| **17** | **Environment Injection** | Run a container that prints specific environment variables (e.g., DB_URL, API_KEY). | Understanding "Twelve-Factor App" configuration. | Alpine/Bash | A text file with the `env` command output. |
| **18** | **Resource Limit Lab** | Run a container with `--memory="50m"` and observe its behavior under load. | Capacity planning and preventing "Noisy Neighbor" issues. | Docker CLI | Screenshot of `docker stats` showing limits. |
| **19** | **Port Conflict Resolution**| Try to run two containers on port 80 and document how to fix the error. | Understanding host-port mapping and conflict management. | Nginx | A "Troubleshooting Report" in Markdown. |
| **20** | **The Zombie Hunter** | Identify and remove all "dangling" images and exited containers. | Maintaining system health and disk space. | Docker CLI | A "Before and After" disk usage report. |
| **21** | **Toolbox via Container**| Run `git` or `curl` using a container without installing them on the host. | Using containers as portable developer tools. | Git/Alpine | Command output showing the tool working. |
| **22** | **Persistence Proof** | Create a container, write a file, delete the container, and prove the file is gone. | Understanding why Volumes (Session 3) are necessary. | Alpine | A "Proof of Loss" text file. |
| **23** | **Image Layer Deep-Dive**| Use `docker history` to analyze how many layers an image has. | Optimizing build time and image size. | Docker CLI | A Markdown table of layers and their sizes. |
| **24** | **The Log Collector** | Run a container that generates frequent logs and extract them to a host file. | Learning how to collect logs for observability. | Nginx/Bash | A `.log` file saved on the host machine. |
| **25** | **Capstone: The Docker Portfolio**| A single GitHub Repo containing all 24 previous projects organized neatly. | **This is the student's primary resume piece.** | All Docker | A professional GitHub Repository. |

### 🚀 LinkedIn/GitHub Details for Projects 13–25

**GitHub Repo Structure (Final Portfolio):**
```text
docker-fundamentals-portfolio/
├── README.md (The "Master" README)
├── 01-static-web-server/
├── ...
├── 13-multi-container-ping/
├── 25-capstone-portfolio/
└── assets/ (All screenshots/videos)
```

**LinkedIn Post Template (For Capstone Completion):**
> 🎓 **Mission Accomplished: Docker Fundamentals Completed!**
>
> I am excited to share that I have completed an intensive 8-hour hands-on deep dive into Docker! 🐳
>
> Instead of just watching videos, I completed **25 mini-projects** and **25+ industry-style tasks** on Killercoda, focusing on:
> 🛠️ Container Lifecycle & CLI Mastery
> 📊 Resource Monitoring (`docker stats`)
> 🏗️ Image Layer Optimization & Tagging
> 🕵️ Troubleshooting & Log Analysis
>
> I've documented my entire journey, including troubleshooting reports and resource audits, in my GitHub repository.
>
> 🔗 **View my work here:** [Insert Your GitHub Link]
>
> Ready to apply these skills to real-world DevOps workflows! 🚀
>
> #Docker #DevOps #CloudNative #Containerization #LearningByDoing #JobReady #TechPortfolio

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**

# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment

This is the final part of **Session 1**. This section is designed to prepare students for the "Technical Round" of an interview and to provide them with the professional documentation tools they need to showcase their work.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition)

These questions are categorized to help students prepare for different styles of interviews.

#### **Category 1: Core Concepts (The "Why" and "What")**
1. **Q: What is the difference between a Virtual Machine (VM) and a Docker Container?**
   - **A:** A VM includes a full Guest OS, making it heavy and slow to start. A container shares the Host OS kernel and only contains the application and its dependencies, making it lightweight, fast, and efficient.
2. **Q: Explain the relationship between an Image and a Container.**
   - **A:** An image is a read-only template (the blueprint). A container is a running, writable instance of that image.
3. **Q: What is a Docker Registry?**
   - **A:** A storage system for Docker images. Docker Hub is the most common public registry.
4. **Q: What is the Docker Daemon?**
   - **A:** The background service (`dockerd`) that manages Docker objects like images, containers, networks, and volumes.
5. **Q: What does "Container Isolation" mean?**
   - **A:** It means processes inside one container cannot see or interfere with processes in another container or the host OS, unless explicitly permitted.

#### **Category 2: Command Mastery (The "How")**
6. **Q: How do you run a container in the background?**
   - **A:** Use the `-d` (detached) flag. `docker run -d <image>`
7. **Q: What is the difference between `docker stop` and `docker kill`?**
   - **A:** `docker stop` sends a `SIGTERM` signal (allowing the container to shut down gracefully). `docker kill` sends a `SIGKILL` (terminating the process immediately).
8. **Q: How can you see the logs of a running container?**
   - **A:** `docker logs <container_id_or_name>`
9. **Q: How do you enter an interactive shell inside a running container?**
   - **A:** `docker exec -it <container_id_or_name> sh` (or `bash`).
10. **Q: How do you list all containers, including those that are stopped?**
    - **A:** `docker ps -a`
11. **Q: How do you remove an image from your local system?**
    - **A:** `docker rmi <image_id>`
12. **Q: How do you check how much CPU and Memory a container is using?**
    - **A:** `docker stats`
13. **Q: How do you find the IP address of a running container?**
    - **A:** `docker inspect <container_name> | grep IPAddress`
14. **Q: What command would you use to clean up all stopped containers and unused networks?**
    - **A:** `docker system prune`
15. **Q: How do you map host port 8080 to container port 80?**
    - **A:** `docker run -p 8080:80 <image>`

#### **Category 3: Troubleshooting & Scenarios (The "Real World")**
16. **Q: You run `docker ps` but your container is not listed. What is the first thing you check?**
    - **A:** Run `docker ps -a` to see if the container exited due to an error.
17. **Q: A container starts and immediately exits. How do you investigate?**
    - **A:** Check the logs using `docker logs <container_id>`.
18. **Q: You get an error: "Bind for 0.0.0.0:80 failed: port is already allocated". What does this mean?**
    - **A:** Another process (or another Docker container) is already using port 80 on your host machine.
19. **Q: What is a "dangling image"?**
    - **A:** An image that has no relationship to any tagged image; it usually occurs when you build a new version of an image with the same name/tag.
20. **Q: How can you run a container if you don't have the image locally?**
    - **A:** Docker will automatically attempt to `pull` the image from the registry if it's not found locally when you run `docker run`.
21. **Q: Can you run multiple containers from the same image?**
    - **A:** Yes, each `docker run` command creates a new, independent instance (container) from that single image.
22. **Q: What is the purpose of the `-it` flag in `docker run -it alpine sh`?**
    - **A:** `-i` (interactive) keeps STDIN open, and `-t` (tty) allocates a pseudo-TTY, allowing you to interact with the shell.
23. **Q: How do you pass an environment variable to a container at runtime?**
    - **A:** Using the `-e` flag: `docker run -e MY_VAR=hello alpine env`
24. **Q: If a container is consuming too much memory, how can you identify it?**
    - **A:** Use `docker stats` to see real-time resource consumption.
25. **Q: How do you verify if a container is still running?**
    - **A:** `docker ps` (it will only show running containers).

---

### 8. LinkedIn Posting Template (The "Quick Win" Version)
*Students can use this for smaller daily updates.*

> 🐳 **Docker Day 1: Done!**
>
> Just finished my first deep dive into Docker Fundamentals. From pulling images to managing the container lifecycle and troubleshooting exited containers, I've moved from "What is a container?" to "I can manage containers!"
>
> **Key skills unlocked:**
> 🛠️ Docker CLI (run, stop, ps, rm, logs)
> 🛠️ Image & Container lifecycle management
> 🛠️ Troubleshooting container exits
>
> Onward to Session 2: Dockerfiles! 🚀
>
> #Docker #DevOps #LearningInPublic #Containers #TechJourney

---

### 9. GitHub Documentation Snippet
*Students should copy this into their `README.md` for their project repositories.*

```markdown
# Docker Fundamentals - Learning Lab

## 📌 Overview
This repository contains my hands-on practice and mini-projects for **Session 1: Docker Fundamentals**. The goal of this module is to master the Docker CLI and understand the container lifecycle.

## 🛠️ Skills Demonstrated
- **Container Lifecycle:** Creating, starting, stopping, and removing containers.
- **Image Management:** Pulling, tagging, and inspecting images.
- **Resource Monitoring:** Tracking CPU/Memory usage via `docker stats`.
- **Troubleshooting:** Using `docker logs` and `docker inspect` to debug container issues.

## 🚀 Key Commands Used
| Command | Purpose |
|---------|---------|
| `docker run -d` | Run container in detached mode |
| `docker ps -a` | List all containers |
| `docker exec -it` | Enter a running container |
| `docker logs` | View container output |
| `docker system prune`| Cleanup unused data |

## 📂 Project Structure
- `/projects/01-static-web-server`: Deployment of Nginx.
- `/projects/02-image-audit`: Comparison of Alpine vs Ubuntu sizes.
...
```

---

### 10. Assessment and Rubric
*For the Instructor to grade the student's progress.*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Hands-on Completion** | Completed < 10 Killercoda tasks. | Completed 20+ Killercoda tasks. | Completed all 25+ tasks perfectly. |
| **Mini Projects** | 0-5 projects documented. | 10-20 projects documented. | 25 projects documented with screenshots. |
| **GitHub Portfolio** | No repository or very messy. | Organized repo with README. | Professional repo with clear structure & templates. |
| **Technical Quiz** | Cannot answer basic CLI questions. | Can answer most CLI & concept questions. | Can troubleshoot complex "what-if" scenarios. |
| **LinkedIn/Proof** | No proof of learning shared. | Shared one basic update. | Shared high-quality project demos/summaries. |

**Total Score: /25**

***

**SESSION 1 COMPLETE.**
Here are the answers, solutions, and implementation steps for **all 25 mini projects** from Session 1. You can use these reference guides to grade student submissions or share them as solution keys.

---

### Project 1: The Static Web Server
* **Objective:** Deploy a basic Nginx container with a custom `index.html`.
* **Solution / Steps:**
  1. Create a local file named `index.html`:
     ```html
     <h1>Hello from My Docker Container!</h1>
     ```
  2. Run Nginx and mount your local file into the container's web root:
     ```bash
     docker run -d --name my-web-server -p 8080:80 -v $(pwd)/index.html:/usr/share/nginx/html/index.html nginx
     ```
  3. **Verification:** Open `http://localhost:8080` in your browser or run `curl localhost:8080`.

---

### Project 2: Image Size Auditor
* **Objective:** Compare the disk footprint of `ubuntu` vs `alpine` images.
* **Solution / Steps:**
  1. Pull both images:
     ```bash
     docker pull ubuntu
     docker pull alpine
     ```
  2. Check their sizes using the images command:
     ```bash
     docker images | grep -E "ubuntu|alpine"
     ```
  3. **Result:** Document the size difference (Ubuntu is ~77MB+, Alpine is ~5MB) in your Markdown report.

---

### Project 3: Python Sandbox
* **Objective:** Run a simple Python script inside a container without a local installation.
* **Solution / Steps:**
  1. Run an interactive Python container:
     ```bash
     docker run -it --rm python:3.9-slim python -c "print('Hello from Python inside Docker!')"
     ```
  2. **Verification:** The script executes and the container automatically deletes itself (`--rm`).

---

### Project 4: Database Quick-Start
* **Objective:** Spin up a PostgreSQL container and verify connectivity.
* **Solution / Steps:**
  1. Start Postgres in detached mode with environment variables:
     ```bash
     docker run -d --name my-postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 postgres
     ```
  2. Connect to it using the container's built-in client:
     ```bash
     docker exec -it my-postgres psql -U postgres
     ```
  3. **Verification:** Run `\l` inside the `psql` prompt to see databases, then type `\q` to exit.

---

### Project 5: Redis Cache Runner
* **Objective:** Run a Redis instance and perform a `SET/GET` via CLI.
* **Solution / Steps:**
  1. Run Redis:
     ```bash
     docker run -d --name my-redis -p 6379:6379 redis
     ```
  2. Run commands using `redis-cli` inside the container:
     ```bash
     docker exec -it my-redis redis-cli set training "docker"
     docker exec -it my-redis redis-cli get training
     ```
  3. **Verification:** The output should return `"docker"`.

---

### Project 6: Env-Var Configurator
* **Objective:** Run a container and pass custom metadata via `-e` flags.
* **Solution / Steps:**
  1. Run an Alpine container passing an environment variable:
     ```bash
     docker run --rm -e ENVIRONMENT=production -e APP_NAME=user-service alpine env
     ```
  2. **Verification:** Look for `ENVIRONMENT=production` and `APP_NAME=user-service` in the output list.

---

### Project 7: The Container Explorer
* **Objective:** Use `docker exec` to navigate and list files in a Debian container.
* **Solution / Steps:**
  1. Start a long-running container:
     ```bash
     docker run -d --name debian-box debian sleep 3600
     ```
  2. Execute an interactive shell to explore:
     ```bash
     docker exec -it debian-box bash
     ```
  3. Inside the shell, run `ls -la /` and then type `exit`. Clean up with `docker rm -f debian-box`.

---

### Project 8: Version Tagging Lab
* **Objective:** Create three different tags (`v1`, `v2`, `latest`) for the same image.
* **Solution / Steps:**
  1. Pull base image:
     ```bash
     docker pull nginx:alpine
     ```
  2. Tag it multiple times:
     ```bash
     docker tag nginx:alpine mycompany/web:v1
     docker tag nginx:alpine mycompany/web:v2
     docker tag nginx:alpine mycompany/web:latest
     ```
  3. **Verification:** Run `docker images` to see all custom tags pointing to the same image ID.

---

### Project 9: The Log Detective
* **Objective:** Intentionally run a broken command and extract the error log.
* **Solution / Steps:**
  1. Run a container with a command that crashes immediately:
     ```bash
     docker run --name broken-app alpine sh -c "echo 'Starting...' && exit 1"
     ```
  2. Extract the logs:
     ```bash
     docker logs broken-app > error.log
     ```
  3. **Verification:** View the `error.log` file contents using `cat error.log`.

---

### Project 10: Resource Monitor
* **Objective:** Use `docker stats` to track a container's CPU/RAM usage.
* **Solution / Steps:**
  1. Start a resource-intensive container (e.g., an infinite loop):
     ```bash
     docker run -d --name stress-container alpine sh -c "while true; do echo 'working'; done"
     ```
  2. Open another terminal and run stats without streaming continuously:
     ```bash
     docker stats --no-stream
     ```
  3. Clean up: `docker rm -f stress-container`.

---

### Project 11: Container Hygiene Script
* **Objective:** Write a Bash script to clean up all stopped containers automatically.
* **Solution / Steps:**
  1. Create a script file named `clean.sh`:
     ```bash
     #!/bin/bash
     echo "Cleaning up stopped containers..."
     docker container prune -f
     echo "Cleanup complete!"
     ```
  2. Make it executable and run it:
     ```bash
     chmod +x clean.sh
     ./clean.sh
     ```

---

### Project 12: The Port Mapper
* **Objective:** Map a container's port 80 to host port 8080 and verify it.
* **Solution / Steps:**
  1. Run Nginx with port mapping:
     ```bash
     docker run -d --name port-test -p 8080:80 nginx
     ```
  2. Test connection:
     ```bash
     curl -I http://localhost:8080
     ```
  3. Clean up: `docker rm -f port-test`.

---

### Project 13: Multi-Container Ping
* **Objective:** Run two containers and try to ping one from the other (note: requires a shared network or bridge, but basic default bridge behavior can be tested via inspect/IP).
* **Solution / Steps:**
  1. Run a container and get its IP:
     ```bash
     docker run -d --name target-alpine alpine sleep 3600
     TARGET_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' target-alpine)
     ```
  2. Run another container and ping that IP:
     ```bash
     docker run --rm alpine ping -c 3 $TARGET_IP
     ```
  3. Clean up: `docker rm -f target-alpine`.

---

### Project 14: The OS Inspector
* **Objective:** Compare file systems and contents of `alpine` vs `ubuntu`.
* **Solution / Steps:**
  1. Check files inside Alpine: `docker run --rm alpine ls -la /`
  2. Check files inside Ubuntu: `docker run --rm ubuntu ls -la /`
  3. **Result:** Document that Alpine lacks standard packages like `bash` or `apt`, whereas Ubuntu uses `apt` and includes more pre-installed utilities.

---

### Project 15: Lifecycle Mastery
* **Objective:** Execute a full cycle: Run $\rightarrow$ Pause $\rightarrow$ Unpause $\rightarrow$ Stop $\rightarrow$ Start $\rightarrow$ RM.
* **Solution / Steps:**
  ```bash
  docker run -d --name lifecycle-box nginx
  docker pause lifecycle-box      # State: Paused
  docker unpause lifecycle-box    # State: Running
  docker stop lifecycle-box       # State: Exited
  docker start lifecycle-box      # State: Running
  docker rm -f lifecycle-box      # Deleted
  ```

---

### Project 16: The Tagging Workflow
* **Objective:** Practice tagging images with environment indicators.
* **Solution / Steps:**
  ```bash
  docker pull redis:alpine
  docker tag redis:alpine myapp-cache:dev
  docker tag redis:alpine myapp-cache:staging
  docker images | grep myapp-cache
  ```

---

### Project 17: Environment Injection
* **Objective:** Run a container that prints specific environment variables.
* **Solution / Steps:**
  ```bash
  docker run --rm -e DB_HOST=localhost -e DB_PORT=5432 alpine sh -c "env | grep DB_"
  ```
  * **Expected Output:**
    ```text
    DB_HOST=localhost
    DB_PORT=5432
    ```

---

### Project 18: Resource Limit Lab
* **Objective:** Run a container with strict memory boundaries.
* **Solution / Steps:**
  ```bash
  docker run -d --name memory-limited -m 50m nginx
  docker inspect memory-limited | grep -i memory
  docker rm -f memory-limited
  ```

---

### Project 19: Port Conflict Resolution
* **Objective:** Handle a port conflict gracefully.
* **Solution / Steps:**
  1. Run container A on port 80:
     ```bash
     docker run -d --name web1 -p 80:80 nginx
     ```
  2. Try running container B on port 80 (will fail):
     ```bash
     docker run -d --name web2 -p 80:80 nginx  # Error!
     ```
  3. Fix by mapping to a different host port:
     ```bash
     docker run -d --name web2 -p 8081:80 nginx  # Success!
     ```
  4. Cleanup: `docker rm -f web1 web2`.

---

### Project 20: The Zombie Hunter
* **Objective:** Clean up dangling items.
* **Solution / Steps:**
  1. Run and exit multiple containers to build up clutter:
     ```bash
     for i in {1..3}; do docker run --rm alpine echo "done $i"; done
     ```
  2. Run system prune to clean up:
     ```bash
     docker system prune -f
     ```

---

### Project 21: Toolbox via Container
* **Objective:** Use a containerized utility without local installation.
* **Solution / Steps:**
  1. Run `curl` via an alpine container:
     ```bash
     docker run --rm appropriate/curl https://icanhazip.com
     ```
     *(Alternative standard image: `curlimages/curl`)*

---

### Project 22: Persistence Proof
* **Objective:** Prove data loss when a container is removed without volumes.
* **Solution / Steps:**
  1. Create a file inside a container:
     ```bash
     docker run --name temp-container alpine touch /data.txt
     ```
  2. Remove the container:
     ```bash
     docker rm temp-container
     ```
  3. Recreate/inspect: The file `data.txt` is completely gone because container layers are ephemeral. *(This sets up the requirement for Session 3: Volumes).*

---

### Project 23: Image Layer Deep-Dive
* **Objective:** Analyze image layers using `docker history`.
* **Solution / Steps:**
  ```bash
  docker history nginx --no-trunc
  ```
  * **Result:** Students can observe the individual instruction layers that were executed to build the official Nginx image.

---

### Project 24: The Log Collector
* **Objective:** Extract and persist container logs to a host file.
* **Solution / Steps:**
  ```bash
  docker run -d --name log-gen nginx
  # Generate some traffic
  curl localhost
  # Save logs to host
  docker logs log-gen > host-nginx.log
  cat host-nginx.log
  docker rm -f log-gen
  ```

---

### Project 25: Capstone - The Docker Portfolio
* **Objective:** Combine everything into a structured GitHub Repository.
* **Solution / Steps:**
  1. Initialize a Git repository locally:
     ```bash
     git init docker-fundamentals-portfolio
     ```
  2. Create folders `01-static-web-server` through `24-log-collector`, adding a short markdown notes file and terminal screenshots for each.
  3. Write a comprehensive `README.md` pointing to each project folder.
  4. Push to GitHub to complete the portfolio artifact.

---

Whenever you're ready, reply **"NEXT"** to proceed to **Session 2: Dockerfile and Multi-stage Builds!**

**Please reply “NEXT” for Session 2: Dockerfile and Multi-stage Builds.**

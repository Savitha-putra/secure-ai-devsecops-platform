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

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**

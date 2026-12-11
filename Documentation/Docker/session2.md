Here is **Session 2**, following the exact same rigorous, high-volume format as Session 1 (complete with time plan, industry task, 25 Killercoda hands-on tasks, 25 home mini projects, 25+ interview Q&A, LinkedIn templates, GitHub snippets, and a grading rubric).

Because of the high volume of requirements (25 tasks, 25 projects, and 25+ Q&A), this session is delivered in **three parts**.

---

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 2 — Dockerfile and Multi-stage Builds

### 1. Session Goal
- Master writing efficient, production-ready `Dockerfile` configurations from scratch.
- Understand Docker layer caching mechanics to speed up build times.
- Implement security hardening (non-root users, `.dockerignore`, minimal base images).
- Master advanced image optimization using **Multi-stage builds** to reduce image sizes from hundreds of megabytes down to kilobytes.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: Anatomy of a Dockerfile & Layer Caching Strategy |
| 0:15–0:40 | Concept Demo: Single-stage vs. Multi-stage builds (Go/Node/Python) |
| 0:40–1:40 | Hands-on: 25 Killercoda Tasks (Dockerfile & Optimization) |
| 1:40–1:55 | Mini Project Review & Security Best Practices Discussion |
| 1:55–2:00 | Recap and Session 3 Preview (Networking & Volumes) |

### 3. Industry Task
**The Bloated Image Crisis:**
"Your security team flagged a company microservice because its Docker image is 850MB, contains a full Linux build toolchain (GCC, git, make), and runs as the `root` user. Your task is to refactor the build process using a **multi-stage build**, drop the size below 30MB, remove build-time tools from production, and enforce a non-root security context."

### 4. Core Concepts
- **Dockerfile Instructions:** `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, `EXPOSE`, `USER`, `CMD`, `ENTRYPOINT`.
- **Layer Caching:** Docker caches each instruction layer; order matters to maximize cache hits.
- **`.dockerignore`:** Prevents sending unnecessary local files (like `node_modules` or `.git`) to the Docker daemon.
- **Multi-stage Builds:** Compiling or building an app in a heavy SDK image, then copying only the final binary/artifact into a lightweight runtime image (e.g., Alpine or scratch).

### 5. 25 Killercoda Hands-On Tasks
*Target Platform: [Killercoda Docker Playground](https://killercoda.com/playgrounds/scenario/docker)*

| # | Task Name | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake |
|:---|:---|:---|:---|:---|:---|
| 1 | Create Working Dir | `mkdir docker-lab2 && cd docker-lab2` | Empty folder created | `pwd` | Running commands outside the project workspace |
| 2 | Simple HTML Dockerfile | `echo -e "FROM nginx\nCOPY index.html /usr/share/nginx/html/" > Dockerfile` | Dockerfile generated | `cat Dockerfile` | Using wrong case or typos in instructions |
| 3 | Create Context File | `echo "<h1>Hello Multi-stage</h1>" > index.html` | File created | `ls -l` | Forgetting to create the file before building |
| 4 | Build First Image | `docker build -t my-nginx-app:v1 .` | Builds layers 1 to 3 successfully | `docker images` | Forgetting the trailing dot `.` (build context) |
| 5 | Run Built Image | `docker run -d -p 8080:80 my-nginx-app:v1` | Container runs successfully | `curl localhost:8080` | Port conflict if 8080 is already used |
| 6 | Add `.dockerignore` | `echo "node_modules" > .dockerignore` | Ignore file created | `cat .dockerignore` | Misspelling filename (`dockerignore` without dot) |
| 7 | Check Layer History | `docker history my-nginx-app:v1` | Lists layer sizes and commands | `docker history --no-trunc my-nginx-app:v1` | Not understanding how caching reads layers |
| 8 | Optimize Cache Order | Reorder Dockerfile instructions (move `COPY` below `RUN apt-get`) | Demonstrates layer cache invalidation | `docker build -t test:v2 .` | Placing fast-changing source code above dependency installation |
| 9 | Use ENV Instruction | Add `ENV PORT=8080` to Dockerfile | Environment variable embedded | `docker inspect test:v2` | Hardcoding values that should be runtime configs |
| 10 | CMD vs ENTRYPOINT | Test `ENTRYPOINT ["echo"]` with `CMD ["Hello"]` | Concatenates arguments correctly | `docker run test:v3 World` | Confusing shell form vs exec form syntax |
| 11 | Add HEALTHCHECK | Add HEALTHCHECK CMD curl --fail http://localhost/ || exit 1 | Container reports health status | `docker inspect --format='{{.State.Health.Status}}' <container>` | Missing healthcheck binary inside minimal base image |
| 12 | Create Non-Root User| Add `RUN adduser -D appuser && USER appuser` | Runs processes as non-root | `docker run --rm test:v4 whoami` | Trying to bind to privileged ports (< 1024) as non-root |
| 13 | Multi-stage Setup (Go/Node)| Write a multi-stage `Dockerfile` with a builder stage | Compiles code cleanly | `docker images` | Not copying artifacts correctly between stages (`--from=builder`) |
| 14 | Verify Size Reduction | Compare single-stage vs multi-stage image sizes | Final image is a fraction of original size | `docker images | grep multi` | Leaving build tools in the final stage |
| 15 | Build with Custom File| `docker build -f Dockerfile.prod -t prod-app:v1 .` | Builds using custom named Dockerfile | `docker images` | Forgetting the `-f` flag |
| 16 | No-Cache Build Flag | `docker build --no-cache -t my-app:fresh .` | Forces rebuild of all layers without cache | `docker images` | Relying on stale cache during debugging |
| 17 | BuildKit Enablement | `DOCKER_BUILDKIT=1 docker build -t kit-app .` | Leverages modern BuildKit engine | `docker buildx version` | Not exporting BuildKit environment flag |
| 18 | Target Specific Stage| `docker build --target builder -t builder-stage .` | Stops build at intermediate stage | `docker images` | Specifying a target name that doesn't exist |
| 19 | Build and Tag Multiple| `docker build -t app:v1 -t app:latest .` | Applies multiple tags in single build | `docker images | grep app` | Syntax errors when chaining tags |
| 20 | Inspect Image Metadata| `docker inspect my-nginx-app:v1` | Returns JSON config including user/cmd | `docker inspect --format='{{.Config.User}}' my-nginx-app:v1` | Overlooking JSON nesting syntax |
| 21 | Clean Dangling Images | `docker image prune -f` | Removes untagged intermediate images | `docker images` | Deleting active cache layers needed for fast rebuilds |
| 22 | Export Container Files| `docker create --name temp-ctr my-app:v1 && docker export temp-ctr > app.tar` | Exports rootfs archive | `ls -lh app.tar` | Exporting a running container instead of created |
| 23 | Scan Image for Vulns | `docker scout quickview my-nginx-app:v1` *(or Trivy)* | Displays security vulnerabilities | `docker scout cves my-nginx-app:v1` | Running scanner without an initialized local session |
| 24 | Build with Build Args | Pass `--build-arg VERSION=1.2` during build | Dynamically injects build-time variables | `docker history <image>` | Not declaring `ARG` inside the Dockerfile |
| 25 | Comprehensive Cleanup| `docker system prune -a --volumes` | Deep cleans system build cache and containers | `docker system df` | Running on a shared server wiping other users' work |

***
```
FROM nginx
COPY index.html /usr/share/nginx/html/
ENV PORT=8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD curl --fail http://localhost/ || exit 1
ENTRYPOINT ["echo"]
CMD ["Hello Kannada Batch Students"]
```
With this Dockerfile (ENTRYPOINT ["echo"] and CMD ["Hello Kannada Batch Students"]), you can pass different parameters simply by adding words at the end of docker run, and you can pass a completely different command by adding the --entrypoint flag before the image name.1. Give a Different Parameter (Replaces CMD, Keeps ENTRYPOINT ["echo"])Because ENTRYPOINT and CMD are written in exec form (["..."]), anything you type after the image name replaces CMD and gets passed as arguments to echo:Bash# Default run (uses CMD from Dockerfile):
docker run --rm my-image
# Output: Hello Kannada Batch Students

# Pass a different parameter (replaces CMD):
docker run --rm my-image "Welcome to DevOps Day 2!"
# Output: Welcome to DevOps Day 2!

# Pass multiple parameters:
docker run --rm my-image Hello Dheeraj Batch
# Output: Hello Dheeraj Batch
2. Give a Completely Different Command (Overrides ENTRYPOINT with --entrypoint)To replace echo itself with another executable (such as cat, ls, whoami, or an interactive bash shell), pass --entrypoint <new-command> before the image name, and any arguments after the image name:Bash# Run 'cat' instead of 'echo' to read index.html:
docker run --rm --entrypoint cat my-image /usr/share/nginx/html/index.html

# Run 'ls' to list files inside the Nginx web folder:
docker run --rm --entrypoint ls my-image -la /usr/share/nginx/html/

# Open an interactive bash shell inside the container:
docker run -it --rm --entrypoint /bin/bash my-image

# Start the actual Nginx web server (overriding echo):
docker run -d --name web-test -p 8080:80 --entrypoint nginx my-image -g "daemon off;"
Quick Summary Rule for StudentsWhat You Want to ChangeWhere to Put It in docker runExampleDifferent parameter (replaces CMD)After <image-name>docker run --rm my-image "New Message"Different command (replaces ENTRYPOINT)Before <image-name> with --entrypointdocker run --rm --entrypoint ls my-image -l /appDifferent environment variable (replaces ENV)Before <image-name> with -edocker run --rm -e PORT=9090 --entrypoint env my-image
how to add user into docker file 
```
FROM nginx

# 1. Place RUN right after FROM for optimal layer caching (Debian syntax: useradd)
RUN useradd -m -s /bin/bash appuser

COPY index.html /usr/share/nginx/html/
ENV PORT=8080

HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD curl --fail http://localhost/ || exit 1

# 2. USER is its own Dockerfile instruction on a separate line
USER appuser

ENTRYPOINT []
CMD ["/bin/bash"]
```
How to create docker images from our own file 
```
docker build -f path/to/file/myown -t imagename .
```
# Docker Mastery — Session 1 (Simplified): Multi-Stage Builds & Build Flags (Topics 13–16)

> **Quick Recap:** Yesterday we learned how to write a basic `Dockerfile`. Today we learn how to make our Docker images **tiny, fast, and clean** for real production servers.

---

## Topic 13: Multi-Stage Setup (The "Kitchen vs. Dining Table" Rule)

### 1. Easy Analogy for Freshers
Imagine cooking biryani:
* In the **kitchen**, you have messy pots, peels, spices, and gas stoves.
* On the **dining table**, you only bring the **clean serving bowl**—not the messy pots!

In Docker:
* **Stage 1 (`builder`):** The **kitchen**. It has heavy compilers and tools to build your app.
* **Stage 2 (Final Image):** The **dining table**. It starts fresh and copies **only the finished app** using `COPY --from=builder`.

### 2. Simple Example (`Dockerfile.multi`)
Let's create a simple Python or Node example without messy compiler flags:

```dockerfile
# syntax=docker/dockerfile:1

# 1. FROM: Initializes a new build stage and sets the base filesystem layer
FROM alpine:3.20

# 2. WORKDIR: Sets the active directory for subsequent instructions (creates it if missing)
WORKDIR /app

# 3. COPY: Transfers files from the client's build context into the image filesystem
COPY app.sh ./

# 4. RUN: Executes a command in a temporary container over the previous layer and commits the diff
RUN chmod +x /app/app.sh && \
    echo "Built at $(date -u)" > /app/build-info.txt

CMD ["/app/app.sh"]
```

### 3. Step-by-Step Commands
1. **Build the image:**
   ```bash
   docker build -f Dockerfile.multi -t my-multi:v1 .
   ```
2. **Run it:**
   ```bash
   docker run --rm my-multi:v1
   ```
* **Common Mistake:** Forgetting `--from=builder` in `COPY --from=builder ...`. Without it, Docker looks on your laptop instead of Stage 1 and fails.
* **Why DevOps Uses It:** Keeps production containers tiny and removes extra tools that hackers could misuse.

---

## Topic 14: Verify Size Reduction

### 1. Simple Concept
A normal single-stage image carries the entire programming language SDK (around **150 MB to 800 MB**). A multi-stage image carries only what is needed to run (around **8 MB to 20 MB**).

### 2. Side-by-Side Comparison
Compare a single-stage `node:20-alpine` image against our `my-multi:v1` image:

```bash
# 1. Create a single-stage Dockerfile
cat << 'EOF' > Dockerfile.single
FROM node:20-alpine
WORKDIR /app
RUN echo 'console.log("Hello! Single stage.");' > app.js
CMD ["node", "app.js"]
EOF

# 2. Build both and compare sizes
docker build -f Dockerfile.single -t my-single:v1 .
docker images | grep -E "my-single|my-multi"
```

### 3. What Your Team Will See
```text
REPOSITORY   TAG   IMAGE ID       CREATED          SIZE
my-multi     v1    1111aaaa2222   10 seconds ago   7.8MB
my-single    v1    3333bbbb4444   15 seconds ago   135MB
```
* **DevOps Remark:** Both do the job, but `my-multi:v1` is **17x smaller**! Smaller images download much faster on cloud servers (AWS/Kubernetes).

---

## Topic 15: Build with Custom File (`-f`)

### 1. Simple Concept
By default, `docker build .` only looks for a file named `Dockerfile`.
In real projects, teams keep separate files in the same folder:
* `Dockerfile.dev` (for developers)
* `Dockerfile.prod` (for production)

Use the **`-f` (file)** flag to tell Docker which file to use.

### 2. Step-by-Step Commands
1. **Create a custom production file:**
   ```bash
   cat << 'EOF' > Dockerfile.prod
   FROM nginx:alpine
   RUN echo "<h1>Welcome to Production!</h1>" > /usr/share/nginx/html/index.html
   EOF
   ```
2. **Build using `-f`:**
   ```bash
   docker build -f Dockerfile.prod -t prod-app:v1 .
   ```
3. **Check the image:**
   ```bash
   docker images | grep prod-app
   ```
* **Common Mistake:** Forgetting the `-f` flag or forgetting the `.` at the very end of the command.

---

## Topic 16: No-Cache Build Flag (`--no-cache`)

### 1. Simple Concept
Docker saves every step in a **cache** to make future builds super fast.
**The Problem:** If you installed a tool last month, Docker reuses that old cached step today instead of downloading the newest security updates.

Use **`--no-cache`** to tell Docker: *"Ignore saved memory and build every single line fresh from scratch."*

### 2. Simple Example (`Dockerfile.time`)
```dockerfile
FROM alpine:3.20
RUN date > /built-at.txt
CMD ["cat", "/built-at.txt"]
```

### 3. Step-by-Step Commands
1. **Build twice normally (Watch the time stay frozen):**
   ```bash
   docker build -f Dockerfile.time -t time-app:v1 .
   sleep 5
   docker build -f Dockerfile.time -t time-app:v1 .
   docker run --rm time-app:v1
   ```
   *(Notice it prints the **old** time because `RUN date` was `CACHED`!)*

2. **Now rebuild with `--no-cache` (Watch the time update):**
   ```bash
   docker build --no-cache -f Dockerfile.time -t time-app:v2 .
   docker run --rm time-app:v2
   ```
   *(Now it runs `date` fresh and prints the **current** time).*
* **DevOps Remark:** Use normal cached builds during daily coding for speed, and use `--no-cache` before production releases so your app gets fresh security patches.

These mini-projects focus on transforming messy, bloated application code into optimized, production-grade container images. Students will build a dedicated GitHub repository (`dockerfile-mastery-portfolio`) to showcase these artifacts.

---

### Part B1: Projects 1–12 (Dockerfile Fundamentals & Best Practices)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **The Nginx Custom Page** | Package a static website into Nginx using a custom `Dockerfile`. | Basic web server containerization. | Nginx, HTML | `Dockerfile` + Screenshot of browser. |
| **2** | **Python Script Container** | Containerize a standalone Python script with dependency installation (`pip`). | Python app packaging. | Python, Pip | Working script + execution logs. |
| **3** | **The `.dockerignore` Audit** | Build an app with and without `.dockerignore`, comparing build context size. | Build performance & security hygiene. | Docker CLI | Size comparison report in Markdown. |
| **4** | **Layer Caching Optimizer** | Reorder `Dockerfile` instructions to maximize cache hits on source code changes. | Build speed optimization. | Node.js/Python | Before/after build log timestamps. |
| **5** | **Environment Defaulting** | Set default runtime environment variables using `ENV` in a Dockerfile. | Configuration management best practices. | Alpine, Bash | Output of `docker inspect` showing variables. |
| **6** | **The Non-Root Hardening** | Modify a root-running container to execute under a custom non-user group. | Container security & privilege restriction. | Linux, Alpine | Output of `whoami` returning `appuser`. |
| **7** | **Custom Entrypoint Wrapper** | Use `ENTRYPOINT` with `CMD` to create a flexible CLI wrapper container. | Executable container design patterns. | Python/Bash | Command execution logs with arguments. |
| **8** | **Healthcheck Integration** | Add a native `HEALTHCHECK` command to an API container. | Automated container health monitoring. | Node/Express | `docker ps` status showing `(healthy)`. |
| **9** | **Build-Time Arguments (`ARG`)** | Use `ARG` to pass application version strings dynamically during build time. | Dynamic release labeling. | Dockerfile | Output showing version metadata embedded. |
| **10** | **Label Metadata Injection** | Add standard OCI labels (maintainer, version, description) to a Dockerfile. | Enterprise container governance & auditing. | Dockerfile | `docker inspect` showing label metadata. |
| **11** | **Alpine-Based Node App** | Package a Node.js web server using `node:alpine` instead of standard `node`. | Base image footprint reduction. | Node.js, Alpine | Image size report (< 150MB). |
| **12** | **Alpine-Based Python App**| Package a Flask or FastAPI app using `python:alpine` and install system dependencies. | Minimalist runtime deployment. | Python, Alpine | Working API endpoint curl test. |

---

### Part B2: Projects 13–25 (Multi-Stage Builds & Advanced Optimization)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Go Binary Multi-Stage** | Compile a Go application in a heavy SDK container and copy the binary to a scratch image. | Ultimate image minimalism (Zero OS). | Go, Scratch | Image size report (< 20MB). |
| **14** | **React Frontend Multi-Stage**| Build React assets using Node.js and serve static output via Nginx. | Production frontend build pipeline. | Node, Nginx | Running web application. |
| **15** | **Java Maven Multi-Stage** | Build a Java Spring Boot `.jar` via Maven and deploy it to a slim JRE runtime. | Enterprise Java containerization. | Java, Maven | Successful application startup logs. |
| **16** | **Python Wheel Multi-Stage** | Build heavy Python wheels in stage 1 and install pre-built wheels in stage 2. | Removing build-tools from python runtimes. | Python, Pip | Clean runtime image without compiler bloat. |
| **17** | **C++ Native Compilation** | Compile a native C++ application in stage 1 and run it on Alpine in stage 2. | Native binary containerization. | C++, Alpine | Execution log output. |
| **18** | **Vulnerability Scan Report** | Run `docker scout` or `trivy` on a newly built Dockerfile and fix a high CVE. | Container vulnerability management. | Docker Scout | Before/after CVE count report. |
| **19** | **BuildKit Advanced Caching** | Enable Docker BuildKit inline caching for lightning-fast CI builds. | CI/CD pipeline acceleration. | BuildKit | Build duration comparison logs. |
| **20** | **Multi-Architecture Build** | Use `docker buildx` to build an image for multiple platforms (`linux/amd64`, `linux/arm64`). | Cross-platform cloud deployment. | Buildx | Multi-arch manifest verification. |
| **21** | **Shared Volume Build Artifacts**| Extract compiled build artifacts out of a multi-stage container using anonymous volumes. | Local artifact extraction. | Docker CLI | Copied `.tar` files on the host. |
| **22** | **The Broken Cache Debugger** | Intentionally break layer caching and document the exact step that invalidated the cache. | Troubleshooting build workflows. | Dockerfile | Root-cause analysis document. |
| **23** | **Minimalist Scratch Server** | Build a static binary web server in Rust/Go and deploy it using `FROM scratch`. | Ultimate security surface minimization. | Scratch | Running scratch container test. |
| **24** | **Automated Dockerfile Linter**| Use `hadolint` to analyze and fix linting errors in 5 different custom Dockerfiles. | Enforcing coding standards and best practices. | Hadolint | Linting error-free reports. |
| **25** | **Capstone: Dockerfile Mastery**| A repository combining all multi-stage files, size comparison charts, and optimization reports. | **Resume Portfolio Artifact.** | All Stacks | Professional GitHub Repository. |

---

### 🚀 LinkedIn/GitHub Details for Session 2

**GitHub Repo Structure:**
```text
dockerfile-mastery-portfolio/
├── README.md
├── 01-custom-nginx/
├── ...
├── 13-go-scratch-multistage/
└── 25-optimization-report/
```

**LinkedIn Post Template:**
> 🚀 **Session 2 Completed: Dockerfile Architecture & Multi-Stage Optimization!**
> 
> Tired of bloated 800MB container images? Today, I dove deep into Dockerfile design, layer caching strategies, security hardening, and **Multi-Stage Builds**!
> 
> **Key Achievements:**
> 🛡️ Implemented non-root user security contexts and native HEALTHCHECKS
> ⚡ Optimized build cache ordering for rapid deployments
> 📦 Reduced microservice image sizes by over 90% using multi-stage builds
> 
> 🍌 *[Insert Screenshot: Terminal showing before/after multi-stage image size reduction]*
> 
> Check out my optimization reports and code on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #DevOps #Docker #MultiStageBuilds #CloudNative #ContainerSecurity #TechPortfolio

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**

# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 2)

This final part of **Session 2** covers interview-level technical questions regarding Dockerfiles, layer caching, security, and multi-stage builds, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Dockerfiles & Multi-Stage Builds)

#### **Category 1: Dockerfile Anatomy & Instructions**
1. **Q: What is the difference between `CMD` and `ENTRYPOINT` in a Dockerfile?**
   - **A:** `CMD` provides default arguments that can be easily overridden when running the container. `ENTRYPOINT` configures a container that will run as an executable, and arguments passed via `docker run` are appended to it.
2. **Q: Why does the order of instructions matter in a Dockerfile?**
   - **A:** Docker builds images layer by layer and caches each instruction. If a layer changes (e.g., modifying source code), all subsequent layers must be rebuilt, invalidating the cache for everything below it.
3. **Q: What is the purpose of the `.dockerignore` file?**
   - **A:** It prevents sensitive data, credentials, and unnecessary files (like `node_modules`, `.git`, or large logs) from being sent to the Docker daemon as part of the build context.
4. **Q: How do you pass a variable into a Dockerfile during the build process?**
   - **A:** Using the `ARG` instruction inside the Dockerfile and passing the value via the command line: `docker build --build-arg VERSION=1.2 .`
5. **Q: What is the difference between `ENV` and `ARG`?**
   - **A:** `ARG` is only available *during* the build phase. `ENV` persists in the final image and is available at *runtime* inside the container.

#### **Category 2: Image Optimization & Multi-Stage Builds**
6. **Q: What is a multi-stage build, and why is it used?**
   - **A:** A technique where you use multiple `FROM` statements in a single Dockerfile. You can use a heavy SDK image to compile code in stage one, and then copy only the compiled binary/artifact into a tiny runtime image (like Alpine or scratch) in stage two, drastically reducing image size.
7. **Q: What does `FROM scratch` mean?**
   - **A:** It represents an empty image layer. It contains zero files and is used for building ultra-lightweight containers (like static Go or Rust binaries) with the smallest possible security footprint.
8. **Q: Why are official base images like `alpine` or `slim` preferred?**
   - **A:** They strip out unnecessary binaries, package managers, and debugging tools, which significantly reduces the attack surface and download time.
9. **Q: How do you check what layers an image is built from and how much space each takes?**
   - **A:** Using the `docker history <image_name>` command.
10. **Q: What happens to intermediate layers when you run a standard `docker build`?**
    - **A:** They are kept locally as a cache to speed up subsequent builds, but they can accumulate and consume disk space if not periodically pruned (`docker image prune`).

#### **Category 3: Security & Hardening**
11. **Q: Why is running containers as the `root` user a security risk?**
    - **A:** If a container is compromised, an attacker gains root privileges inside that container. Depending on kernel configurations and volume mounts, this could potentially expose or compromise the host system.
12. **Q: How do you enforce running a container as a non-root user?**
    - **A:** By adding instructions in your Dockerfile to create a user and switch to it: `RUN adduser -D myuser` followed by `USER myuser`.
13. **Q: What is the purpose of the `HEALTHCHECK` instruction?**
    - **A:** It instructs Docker how to test a container to check that it is still working properly (e.g., hitting an HTTP health endpoint), allowing container orchestrators to restart deadlocked services automatically.
14. **Q: What is a container vulnerability scanner, and why should you use one?**
    - **A:** Tools like `docker scout` or `trivy` scan your base image layers and application packages for known Common Vulnerabilities and Exposures (CVEs) before deployment.
15. **Q: Can you override the user specified in the Dockerfile at runtime?**
    - **A:** Yes, using the `-u` flag during execution: `docker run -u 1001:1001 <image>`.

#### **Category 4: Troubleshooting & Advanced Scenarios**
16. **Q: You modified a line of code at the top of your app, but your build didn't reflect the change. Why?**
    - **A:** Docker cached a middle layer and skipped execution. You likely need to run `docker build --no-cache` to force a clean build.
17. **Q: Why does your build fail with "No such file or directory" during a `COPY` instruction?**
    - **A:** Either the source file does not exist in the build context, or it was incorrectly excluded by a rule inside the `.dockerignore` file.
18. **Q: What is Docker BuildKit?**
    - **A:** An improved backend engine for building images that provides concurrent step execution, better caching features, and faster build performance.
19. **Q: How do you build an image for an ARM64 architecture on an AMD64 machine?**
    - **A:** Using Docker Buildx: `docker buildx build --platform linux/arm64 -t my-app .`.
20. **Q: How can you inspect the configuration of an image to see what command it runs by default?**
    - **A:** `docker inspect <image_name>` and look at the `Config` section, or run `docker image inspect --format='{{.Config.Cmd}}' <image_name>`.
21. **Q: What is a "dangling" build image?**
    - **A:** An intermediate image layer that is no longer associated with any tagged image (usually created when you rebuild an image with the same name).
22. **Q: How do you remove all unused build cache data?**
    - **A:** `docker builder prune`.
23. **Q: Why might a non-root user fail to bind to port 80?**
    - **A:** On Linux systems, ports below 1024 are privileged system ports. Non-root users cannot bind to them directly without explicit capabilities or mapping them to higher ports (e.g., 8080).
24. **Q: What does the `--target` flag do during a build?**
    - **A:** It allows you to stop a multi-stage build at a specific named stage, which is useful for debugging or running unit tests in an intermediate build phase.
25. **Q: How do you verify that your `.dockerignore` file is successfully excluding files?**
    - **A:** You can add a debug step in your Dockerfile like `RUN ls -la /app` to print files present in the build context during construction.

---

### 8. LinkedIn Posting Template (Session 2 Completion)
> 🚀 **Docker Mastery Journey — Session 2 Completed!**
> 
> Moving past basic CLI commands, I tackled the core of production containerization today: **Writing robust Dockerfiles and building multi-stage pipelines!**
> 
> 🛠️ **What I Learned & Implemented:**
> - Mastered layer caching mechanics to build lightning-fast CI workflows.
> - Hardened security by shifting away from root users to non-root execution contexts.
> - Used **Multi-Stage Builds** to compress microservice image sizes by over 90%!
> 
> 🍌 *[Insert Screenshot: Before/After Multi-Stage image size comparison terminal output]*
> 
> Check out my optimization code and reports on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 3: Networking & Volumes! 🌐
> 
> #DevOps #Docker #MultiStageBuilds #CloudNative #ContinuousLearning #TechPortfolio

---

### 9. GitHub Documentation Snippet
*Copy this section into your `dockerfile-mastery-portfolio` repository README.*

```markdown
# Dockerfile Architecture & Multi-Stage Optimization Lab

## 📌 Overview
This repository contains my production-grade Dockerfiles, multi-stage compilation pipelines, and image optimization reports for **Session 2**.

## 🛠️ Key Engineering Practices Demonstrated
- **Layer Caching Optimization:** Structuring instructions to maximize build speeds.
- **Security Hardening:** Implementing non-root users, OCI metadata labels, and native `HEALTHCHECK` configurations.
- **Size Reduction:** Using multi-stage builds to strip build toolchains out of runtime containers.
- **Context Hygiene:** Utilizing `.dockerignore` to streamline build payloads.

## 🚀 Key Optimization Metrics
| Service / App | Single-Stage Size | Multi-Stage Size | Reduction % |
|---------------|-------------------|------------------|-------------|
| Go Microservice | ~800MB | ~18MB | 97.7% |
| Node.js Frontend | ~450MB | ~45MB | 90.0% |

## 📂 Repository Structure
- `/01-custom-nginx`: Basic web server build.
- `/13-go-scratch-multistage`: Zero-OS binary packaging.
- `/24-hadolint-reports`: Linting compliance logs.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Dockerfile Design** | Uses default root user, unoptimized cache order. | Follows basic best practices and ignores build clutter. | Implements multi-stage compilation, non-root users, and explicit health checks. |
| **Size Optimization** | Images remain bloated (>300MB for simple scripts). | Uses slim base images effectively. | Implements multi-stage builds reducing sizes down to absolute minimums (<30MB). |
| **Hands-On Completion** | Completed < 10 Killercoda tasks. | Completed 20+ Killercoda tasks. | Completed all 25+ tasks with automated logs. |
| **GitHub Portfolio** | Missing code samples or unstructured repo. | Well-structured repo with clean README files. | Comprehensive portfolio featuring before/after metrics and optimization reports. |

**Total Score: /20**

***

**SESSION 2 COMPLETE.**

Here are the reference solutions, implementation steps, and code snippets for **all 25 mini-projects** from Session 2 (Dockerfile and Multi-Stage Builds). You can use these keys to grade submissions or share them as reference implementations.

---

### Project 1: The Nginx Custom Page
* **Objective:** Package a static website into Nginx using a custom `Dockerfile`.
* **Solution / Steps:**
  1. Create `index.html`: `<h1>Welcome to My Dockerfile Lab</h1>`
  2. Create `Dockerfile`:
     ```dockerfile
     FROM nginx:alpine
     COPY index.html /usr/share/nginx/html/index.html
     ```
  3. Build and run: `docker build -t custom-nginx . && docker run -d -p 8080:80 custom-nginx`

---

### Project 2: Python Script Container
* **Objective:** Containerize a standalone Python script with dependency installation.
* **Solution / Steps:**
  1. Create `app.py`: `import requests; print("Requests version:", requests.__version__)`
  2. Create `requirements.txt`: `requests==2.31.0`
  3. Create `Dockerfile`:
     ```dockerfile
     FROM python:3.9-slim
     WORKDIR /app
     COPY requirements.txt .
     RUN pip install --no-cache-dir -r requirements.txt
     COPY app.py .
     CMD ["python", "app.py"]
     ```
  4. Build and run: `docker build -t py-script . && docker run --rm py-script`

---

### Project 3: The `.dockerignore` Audit
* **Objective:** Compare build context sizes with and without `.dockerignore`.
* **Solution / Steps:**
  1. Create a dummy large log file in your workspace: `dd if=/dev/zero of=huge.log bs=1M count=50`
  2. Create `.dockerignore` containing: `huge.log`
  3. Create a basic Dockerfile and run `docker build -t audit-test .`. Observe how fast the build context transfer is compared to omitting the `.dockerignore`.

---

### Project 4: Layer Caching Optimizer
* **Objective:** Maximize cache hits by reordering instructions.
* **Solution / Steps:**
  1. **Bad Order:** Copy source code *before* running `npm install` or `pip install` (invalidates package cache on every code change).
  2. **Optimized Order:**
     ```dockerfile
     FROM node:18-alpine
     WORKDIR /app
     COPY package*.json ./
     RUN npm install          # Cached unless package files change
     COPY . .                  # Source code copied last
     CMD ["npm", "start"]
     ```

---

### Project 5: Environment Defaulting
* **Objective:** Set default runtime environment variables using `ENV`.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM alpine:3.19
     ENV PORT=3000
     ENV NODE_ENV=production
     CMD ["sh", "-c", "echo Port is $PORT and Env is $NODE_ENV"]
     ```
  2. Build and test overriding: `docker build -t env-test . && docker run --rm -e PORT=8080 env-test`

---

### Project 6: The Non-Root Hardening
* **Objective:** Execute container processes under a non-root user.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM alpine:3.19
     RUN adduser -D appuser
     USER appuser
     WORKDIR /home/appuser
     CMD ["whoami"]
     ```
  2. Build and verify: `docker build -t secure-user . && docker run --rm secure-user` (Should output `appuser` instead of `root`).

---

### Project 7: Custom Entrypoint Wrapper
* **Objective:** Create a flexible CLI wrapper container using `ENTRYPOINT` and `CMD`.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM alpine:3.19
     ENTRYPOINT ["ping", "-c"]
     CMD ["3", "localhost"]
     ```
  2. Test default: `docker build -t ping-box . && docker run --rm ping-box`
  3. Test override: `docker run --rm ping-box 1 8.8.8.8`

---

### Project 8: Healthcheck Integration
* **Objective:** Add a native `HEALTHCHECK` instruction to an API container.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM nginx:alpine
     HEALTHCHECK --interval=5s --timeout=3s \
       CMD wget --no-verbose --tries=1 http://localhost/ || exit 1
     ```
  2. Build, run, and check status using `docker ps`.

---

### Project 9: Build-Time Arguments (`ARG`)
* **Objective:** Pass dynamic release versions using `ARG`.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM alpine:3.19
     ARG APP_VERSION=1.0.0
     RUN echo "Building version: $APP_VERSION" > /version.txt
     CMD ["cat", "/version.txt"]
     ```
  2. Build with custom arg: `docker build --build-arg APP_VERSION=2.5.0 -t arg-test . && docker run --rm arg-test`

---

### Project 10: Label Metadata Injection
* **Objective:** Inject standard OCI metadata labels.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM alpine:3.19
     LABEL org.opencontainers.image.authors="devops-team@example.com"
     LABEL org.opencontainers.image.version="1.0.0"
     ```
  2. Verify: `docker inspect --format='{{json .Config.Labels}}' <image_id>`

---

### Project 11: Alpine-Based Node App
* **Objective:** Package a Node app using `node:alpine`.
* **Solution / Steps:**
  1. Use a standard mini Express app structure, and use `FROM node:18-alpine` in the Dockerfile.
  2. Verify the final image size is well under 150MB via `docker images`.

---

### Project 12: Alpine-Based Python App
* **Objective:** Package a Python app using `python:alpine` with necessary build dependencies.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM python:3.9-alpine
     WORKDIR /app
     RUN apk add --no-cache gcc musl-dev
     COPY requirements.txt .
     RUN pip install --no-cache-dir -r requirements.txt
     COPY . .
     CMD ["python", "main.py"]
     ```

---

### Project 13: Go Binary Multi-Stage
* **Objective:** Compile Go in stage 1, copy binary to `scratch` in stage 2.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM golang:1.21-alpine AS builder
     WORKDIR /app
     COPY main.go .
     RUN go build -o myapp main.go

     FROM scratch
     COPY --from=builder /app/myapp /myapp
     CMD ["/myapp"]
     ```
  2. Verify final image size is under 20MB.

---

### Project 14: React Frontend Multi-Stage
* **Objective:** Build React assets via Node and serve via Nginx.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM node:18-alpine AS builder
     WORKDIR /app
     COPY package*.json ./
     RUN npm install
     COPY . .
     RUN npm run build

     FROM nginx:alpine
     COPY --from=builder /app/build /usr/share/nginx/html
     ```

---

### Project 15: Java Maven Multi-Stage
* **Objective:** Build a Spring Boot JAR via Maven and deploy to a slim JRE runtime.
* **Solution / Steps:**
  1. Create `Dockerfile`:
     ```dockerfile
     FROM maven:3.8.5-openjdk-17 AS builder
     WORKDIR /app
     COPY . .
     RUN mvn clean package -DskipTests

     FROM eclipse-temurin:17-jre-alpine
     WORKDIR /app
     COPY --from=builder /app/target/*.jar app.jar
     CMD ["java", "-jar", "app.jar"]
     ```

---

### Project 16: Python Wheel Multi-Stage
* **Objective:** Compile heavy wheels in stage 1, install pre-built wheels in stage 2.
* **Solution / Steps:**
  1. Stage 1 installs compiler tools (`build-base`) and builds wheels (`pip wheel -r requirements.txt -w /wheels`).
  2. Stage 2 copies wheels and installs them without needing the heavy build tools: `pip install --no-index --find-links=/wheels /wheels/*`.

---

### Project 17: C++ Native Compilation
* **Objective:** Compile C++ in stage 1, run on Alpine in stage 2.
* **Solution / Steps:**
  1. Stage 1 (`gcc:latest`): `g++ -o app main.cpp`
  2. Stage 2 (`alpine:3.19`): `COPY --from=builder /app/app /app`

---

### Project 18: Vulnerability Scan Report
* **Objective:** Scan image using `docker scout` or `trivy`.
* **Solution / Steps:**
  1. Run command: `docker scout quickview <image_name>` or `trivy image <image_name>`.
  2. Document vulnerabilities and patch base image tags to resolve them.

---

### Project 19: BuildKit Advanced Caching
* **Objective:** Enable inline caching for fast CI pipelines.
* **Solution / Steps:**
  1. Build with BuildKit enabled and cache export flags:
     ```bash
     DOCKER_BUILDKIT=1 docker build --cache-from=my-cache-image -t my-app .
     ```

---

### Project 20: Multi-Architecture Build
* **Objective:** Build multi-arch images (`amd64`, `arm64`) using `buildx`.
* **Solution / Steps:**
  1. Create builder instance: `docker buildx create --use`
  2. Build and push/inspect: `docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest .`

---

### Project 21: Shared Volume Build Artifacts
* **Objective:** Extract compiled assets from an intermediate build stage.
* **Solution / Steps:**
  1. Build a specific target stage and tag it: `docker build --target builder -t temp-builder .`
  2. Copy files out using a temporary container container instance: `docker create --name dummy temp-builder && docker cp dummy:/app/dist ./host-dist && docker rm dummy`

---

### Project 22: The Broken Cache Debugger
* **Objective:** Intentionally break cache and document the point of failure.
* **Solution / Steps:**
  1. Place an unstable timestamp instruction (`RUN date`) before a slow dependency installation layer (`RUN apt-get update`) to observe complete cache invalidation on every run.

---

### Project 23: Minimalist Scratch Server
* **Objective:** Build a static web server in Go/Rust and deploy on `FROM scratch`.
* **Solution / Steps:**
  1. Compile a statically linked Go binary using `CGO_ENABLED=0 go build -ldflags="-s -w" -o server main.go`.
  2. Copy into a `FROM scratch` Dockerfile with exposed ports.

---

### Project 24: Automated Dockerfile Linter
* **Objective:** Use `hadolint` to check Dockerfiles for bad practices.
* **Solution / Steps:**
  1. Run linter via container against local Dockerfiles:
     ```bash
     docker run --rm -i hadolint/hadolint < Dockerfile
     ```

---

### Project 25: Capstone - Dockerfile Mastery
* **Objective:** Combine all multi-stage files, optimization metrics, and lint reports into a clean GitHub repository.
* **Solution / Steps:**
  1. Structure repo with directories (`01-custom-nginx` to `24-hadolint`), include a master `README.md` containing the size reduction comparison table, and push to GitHub.
 
# Docker Mastery — Session 2 (Part 1): BuildKit, `--target` Stages & Multi-Tagging (Topics 17–19)

---

## Topic 17: BuildKit Enablement (`DOCKER_BUILDKIT=1` & `docker buildx`)

### 1. Simple Analogy for Students (So They Never Forget)
Think of building a house with two different contractors:
* **Legacy Docker Builder (Old Contractor):** Works strictly **one room at a time** in a single straight line. Even if the plumber and electrician don't depend on each other, the electrician sits idle until the plumber finishes. Also, if you have a spare guest room nobody uses, the old contractor still builds and paints it!
* **BuildKit (Modern Smart Contractor):** Reads the entire blueprint first, sends the plumber and electrician to work **at the exact same time (parallel)**, skips unused rooms completely, and locks private keys in a safe so nobody leaves them behind in the house.

### 2. What It Is Doing Under the Hood
When you run `docker build`, Docker uses a backend engine to turn your `Dockerfile` into image layers:
* **Legacy Builder:** Executes line-by-line sequentially, streams the entire build folder even when unused, and lacks support for `--mount=type=cache` or `--mount=type=secret`.
* **BuildKit (`DOCKER_BUILDKIT=1` / `docker buildx`):** Builds a **DAG (Directed Acyclic Graph)** of all instructions. Independent stages run in parallel, unused stages are skipped, secrets stay out of image layers, and output shows clean step timers (`[1/4]`, `[2/4]`).

### 3. Why We Do It
1. **Much Faster Builds:** Independent multi-stage steps run concurrently instead of waiting in line.
2. **Smarter Caching:** Only transfers modified files from your laptop to the Docker daemon.
3. **Required for Modern Dockerfile Features:** Features like `RUN --mount=type=cache`, `RUN --mount=type=secret`, and multi-architecture builds (`amd64` + `arm64`) only work when BuildKit is active.

### 4. Step-by-Step Hands-On Examples

#### Example 1: Check Your BuildKit / Buildx Setup
```bash
# 1. Verify Buildx (BuildKit CLI plugin) is installed
docker buildx version

# 2. Check active builder instances
docker buildx ls
```

#### Example 2: Compare Legacy Builder vs. BuildKit Output
Create a simple `Dockerfile`:
```dockerfile
FROM alpine:3.20
RUN echo "Step 1: Installing tools" && sleep 2
RUN echo "Step 2: Configuring app" && sleep 1
CMD ["echo", "Built with BuildKit!"]
```

Run with **Legacy Builder** (`0`) vs. **BuildKit** (`1`):
```bash
# Legacy mode (Notice old "Step 1/4 : FROM alpine..." output)
DOCKER_BUILDKIT=0 docker build -t legacy-app .

# Modern BuildKit mode (Notice "#1 [internal]...", step timers, and parallel solver)
DOCKER_BUILDKIT=1 docker build -t kit-app .
```

#### Example 3: Parallel Stage Execution with BuildKit
Create `Dockerfile.parallel` where Stage 1 (`frontend`) and Stage 2 (`backend`) do not depend on each other:
```dockerfile
FROM alpine:3.20 AS frontend
RUN echo "Building React UI..." && sleep 3 && echo "UI Done" > /ui.txt

FROM alpine:3.20 AS backend
RUN echo "Building Go API..." && sleep 3 && echo "API Done" > /api.txt

FROM alpine:3.20
COPY --from=frontend /ui.txt /ui.txt
COPY --from=backend /api.txt /api.txt
CMD ["cat", "/ui.txt", "/api.txt"]
```
Run it:
```bash
DOCKER_BUILDKIT=1 docker build -f Dockerfile.parallel -t parallel-app .
```
* **What Students Will Notice:** Both `sleep 3` steps run **at the same time** in ~3 seconds total instead of 6 seconds!

#### Example 4: Make BuildKit Permanent in Linux / WSL2
If a student or CI server has an older Docker version where BuildKit isn't enabled by default:
```bash
# Option A: Export in shell profile (~/.bashrc)
echo 'export DOCKER_BUILDKIT=1' >> ~/.bashrc
source ~/.bashrc

# Option B: Enable globally in /etc/docker/daemon.json
# { "features": { "buildkit": true } }
```

### 5. Common Mistake & Industry Usage
* **Common Mistake:** Running `DOCKER_BUILDKIT=1` on one terminal tab, opening a new terminal tab without exporting it in `~/.bashrc`, or running on an older Jenkins agent where `docker-buildx-plugin` is not installed.
* **How Industry Uses It:** Every modern CI/CD pipeline (GitHub Actions `docker/build-push-action`, GitLab CI, Jenkins agents) enables BuildKit by default to build multi-arch images (`linux/amd64` for standard EC2 + `linux/arm64` for AWS Graviton EKS nodes) and persist remote layer caches in AWS ECR.

---

## Topic 18: Target Specific Stage (`--target`)

### 1. Simple Analogy for Students (So They Never Forget)
Imagine a car factory assembly line with 3 stations:
1. **Station 1 (`builder`):** Welds the engine and chassis.
2. **Station 2 (`tester`):** Runs crash and quality tests on the car.
3. **Station 3 (`production`):** Paints and polishes the final car for the showroom.

Normally, the assembly line runs from Station 1 all the way to Station 3.
With **`--target`**, a mechanic says: *"Stop the assembly line right after Station 1 (`builder`) and hand me the car there so I can inspect the engine!"*

### 2. What It Is Doing Under the Hood
In a multi-stage `Dockerfile`, every `FROM ... AS <stage_name>` creates a named checkpoint.
When you pass `--target <stage_name>`:
* Docker executes from the top of the `Dockerfile` **down to the end of `<stage_name>`** and stops immediately.
* Any stages written *below* `<stage_name>` are completely ignored.
* The image tagged with `-t` is that intermediate stage itself (including all its compilers, test runners, and debug tools).

### 3. Why We Do It
1. **Debugging Failed Builds:** If your production stage is minimal (`alpine` or `distroless` with no shell), you can build `--target builder` and `docker exec` into it with `sh`/`bash` to inspect compiled files.
2. **One Dockerfile for Dev, Test, and Prod:** Maintain a single `Dockerfile` instead of 3 separate files—CI runs `--target test` to execute unit tests, developers run `--target dev` with hot-reload, and release pipelines build the final stage.
3. **Faster Local Iteration:** Skip slow final packaging/minification steps when testing compilation.

### 4. Step-by-Step Hands-On Examples

#### Example 1: Create a 3-Stage Dockerfile (`Dockerfile.stages`)
```dockerfile
# --- STAGE 1: builder ---
FROM node:20-alpine AS builder
WORKDIR /app
RUN echo 'console.log("App running!");' > index.js
RUN echo 'console.log("All 10 tests PASSED!");' > test.js

# --- STAGE 2: tester ---
FROM builder AS tester
RUN node test.js

# --- STAGE 3: production ---
FROM alpine:3.20 AS production
WORKDIR /app
COPY --from=builder /app/index.js .
CMD ["cat", "index.js"]
```

#### Example 2: Stop at Stage 1 (`builder`) to Inspect Tools
```bash
# Build ONLY up to the "builder" stage
docker build -f Dockerfile.stages --target builder -t my-builder:v1 .

# Verify it has Node.js installed and inspect files inside
docker run --rm my-builder:v1 node -v
docker run --rm my-builder:v1 ls -la /app
```

#### Example 3: Stop at Stage 2 (`tester`) in CI Pipelines
```bash
# Run unit tests inside Docker without building the production image
docker build -f Dockerfile.stages --target tester -t my-tester:v1 .
```

#### Example 4: Compare Sizes of All 3 Targets
```bash
docker build -f Dockerfile.stages -t my-prod:v1 .
docker images | grep -E "my-builder|my-tester|my-prod"
```
* **What Students Will See:** `my-builder` and `my-tester` are ~135 MB (full Node SDK), while `my-prod` is ~7.8 MB (Alpine + `index.js` only).

### 5. Common Mistake & Industry Usage
* **Common Mistake:** Typing `--target build` when the `Dockerfile` says `FROM ... AS builder`. Docker immediately fails with:
  `ERROR: failed to solve: target stage "build" could not be found` (the name must match `AS <name>` character-for-character).
* **How Industry Uses It:** In Jenkins and GitHub Actions, pipelines first run `docker build --target tester .` as a quality gate. Only if tests pass does the pipeline run `docker build --target production -t <ecr-repo>:<git-sha> .` to push to production.

---

## Topic 19: Build and Tag Multiple (`-t tag1 -t tag2`)

### 1. Simple Analogy for Students (So They Never Forget)
Think of a single person in your company who has two contact labels in your phone:
* `"Dheeraj - Senior DevOps"` (specific identity)
* `"On-Call Lead"` (current active role—which moves to someone else next week)

Both labels point to the **exact same person**—you didn't clone a second human!
Similarly, in Docker, a **tag** is just a sticky-note label pointing to a 64-character SHA-256 `IMAGE ID`. Passing `-t` multiple times attaches multiple labels to **one single built image** in one command.

### 2. What It Is Doing Under the Hood
When you run `docker build -t app:v1 -t app:latest .`:
* Docker builds the image layers **only once**.
* At the exporting phase, Docker writes multiple manifest pointers (`app:v1` and `app:latest`) in its local metadata store, all referencing the **exact same `IMAGE ID`**.
* Zero extra disk space is consumed, and zero extra build time is spent.

### 3. Why We Do It
1. **Traceability + Convenience:** Every production deployment needs an immutable version/Git commit tag (`app:v1.4.2` or `app:a9f3c12`) so you can roll back reliably, plus a moving pointer (`app:latest` or `app:prod`) for quick testing.
2. **Multi-Registry Pushing:** Tag the same build for both Docker Hub (`dheeraj/app:v1`) and AWS ECR (`123456789012.dkr.ecr.ap-south-1.amazonaws.com/app:v1`) in a single build step without rebuilding.

### 4. Step-by-Step Hands-On Examples

#### Example 1: Apply Version Tag + `latest` Tag in One Build
```bash
docker build -t app:v1 -t app:latest .
docker images | grep "^app "
```
**Expected Output (Notice Identical `IMAGE ID` and `SIZE`):**
```text
REPOSITORY   TAG      IMAGE ID       CREATED          SIZE
app          latest   7c9e2b4a1f88   12 seconds ago   7.8MB
app          v1       7c9e2b4a1f88   12 seconds ago   7.8MB
```

#### Example 2: Tag for Semantic Version, Git Commit SHA, and Environment Simultaneously
```bash
GIT_SHA=$(git rev-parse --short HEAD 2>/dev/null || echo "abc1234")

docker build \
  -t payment-api:1.0.0 \
  -t payment-api:${GIT_SHA} \
  -t payment-api:staging \
  -t payment-api:latest .

docker images | grep payment-api
```

#### Example 3: Tag for Both Docker Hub and AWS ECR in One Command
```bash
docker build \
  -t dheerajm/payment-api:1.0.0 \
  -t [123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:1.0.0](https://123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:1.0.0) .
```

### 5. Common Mistake & Industry Usage
* **Common Mistake:** Writing `-t app:v1 app:latest` (forgetting the second `-t` flag!). Docker treats `app:latest` as the build context path and fails with `unable to prepare context: path "app:latest" not found`. You **must** repeat `-t` before every tag.
* **How Industry Uses It:** Production Kubernetes manifests (`deployment.yaml`) **never** deploy `:latest` (because `:latest` is mutable and breaks rollbacks). CI pipelines use multi-tagging to attach `:git-sha` + `:semver` + `:latest` in one build, deploy `:git-sha` to EKS/ECS via Argo CD or Helm, and push all tags together using `docker push --all-tags <repo>`.

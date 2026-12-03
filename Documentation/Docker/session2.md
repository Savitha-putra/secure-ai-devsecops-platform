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
| 11 | Add HEALTHCHECK | Add `HEALTHCHECK CMD curl --fail http://localhost/ || exit 1` | Container reports health status | `docker inspect --format='{{.State.Health.Status}}' <container>` | Missing healthcheck binary inside minimal base image |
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

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**

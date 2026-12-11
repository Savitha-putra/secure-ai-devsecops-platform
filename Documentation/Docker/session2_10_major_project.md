```markdown
# Docker Build Internals: Classroom & GitHub Study Guide

> **Instructor Note:** This guide is structured in clean, GitHub-ready Markdown so you can commit it directly to your study repository and walk students step-by-step from internal BuildKit mechanics to 2026 enterprise DevSecOps standards.

---

## Step 1: The Big Picture — How `docker build` Works Internally

When you run `docker build -t myapp:1.0 .`, two separate components cooperate across a client-server boundary:

```text
[1. Docker CLI (Your Laptop / CI Runner)]           [2. Docker Engine (dockerd + BuildKit)]
┌────────────────────────────────────────┐           ┌──────────────────────────────────────────┐
│ Project Folder                         │           │ A. Receives filtered Tar Build Context   │
│ ├── Dockerfile                         │  Stream   │ B. Parses Dockerfile into a DAG          │
│ ├── .dockerignore ──(filters out)──┐   ├──────────►│ C. Checks SHA-256 Layer Cache            │
│ ├── src/                           │   │           │ D. Runs steps & snapshots OverlayFS diffs│
│ └── node_modules/  ◄───────────────┘   │           │ E. Exports final OCI Image + Config JSON │
└────────────────────────────────────────┘           └──────────────────────────────────────────┘

```

1. **Client-Side Filtering:** The Docker CLI reads `.dockerignore` **first**, strips ignored paths, and streams the remaining directory (the **build context**) as a tar archive to the daemon.
2. **DAG Scheduling:** BuildKit parses your `Dockerfile` into a **Directed Acyclic Graph (DAG)** so independent build stages can execute concurrently and unused stages are skipped automatically.
3. **Immutable Layer Stacking:** Filesystem-modifying instructions create read-only, content-addressable layers (identified by SHA-256 `diff_id`s). At runtime, Linux **OverlayFS** merges these read-only `lowerdir` layers beneath a thin writable container `upperdir`.

---

## Step 2: Dockerfile Instructions — Internal Mechanics & Memory Hooks

### Easy Classroom Mnemonic: **"Find Work, Copy Run — Env Expose User, Command Entry"**

* **First 4 (`FROM`, `WORKDIR`, `COPY`, `RUN`)** $\rightarrow$ Touch the **filesystem** (create layers).
* **Next 5 (`ENV`, `EXPOSE`, `USER`, `CMD`, `ENTRYPOINT`)** $\rightarrow$ Write **JSON metadata** into the image config (`docker image inspect`).

| Instruction | Creates FS Layer? | Internal Mechanic (Under the Hood) | 2026 Industry Standard |
| --- | --- | --- | --- |
| **`FROM`** | **Yes** (Base layers) | Pulls the base image manifest and unpacks its read-only `lowerdir` tar layers. Starts a new build stage. | Always pin exact patch versions or digests (`node:22.11.0-slim`); avoid `:latest` in production. |
| **`WORKDIR`** | **Yes** (0 B dir layer) | Updates `Config.WorkingDir` in image JSON and runs `mkdir -p` if the directory does not exist. | Always use absolute paths (`WORKDIR /app`). Never use `RUN cd /app` because each `RUN` spawns a fresh subshell. |
| **`COPY`** | **Yes** (File diff layer) | Computes SHA-256 checksums of source file contents/permissions and writes them into a new filesystem layer. | Prefer `COPY` over `ADD` because `COPY` performs predictable local file transfers without implicit URL fetches or auto-tar extraction. |
| **`RUN`** | **Yes** (FS diff layer) | Spawns a temporary container from the parent layer, runs the command, snapshots filesystem diffs into a new layer, and deletes the temp container. | Chain commands with `&&` and delete package caches in the **same** `RUN` layer; use `--mount=type=cache`. |
| **`ENV`** | **No** (Metadata only) | Writes key-value pairs into `Config.Env` inside the image JSON. Available during subsequent `RUN` steps and at container runtime. | Use for non-sensitive defaults (`NODE_ENV=production`, `PORT=8080`). **Never** put passwords or API tokens in `ENV`. |
| **`EXPOSE`** | **No** (Metadata only) | Writes port numbers into `Config.ExposedPorts` in the image JSON. Does **not** open firewall rules or map host ports. | Serves as documentation for engineers and tools (`-P`); actual port publishing happens via `docker run -p` or Kubernetes Services. |
| **`USER`** | **No** (Metadata only) | Sets `Config.User` in image JSON so subsequent `RUN`, `CMD`, and `ENTRYPOINT` processes execute with that UID/GID. | Mandatory for security: run as an explicit non-root UID (`USER 10001:10001` or `nonroot`). |
| **`ENTRYPOINT`** | **No** (Metadata only) | Sets `Config.Entrypoint`—the fixed executable started as **PID 1** when the container launches. | Always use **Exec Form** `["./app"]` so your binary is PID 1 and receives `SIGTERM` directly for graceful shutdown. |
| **`CMD`** | **No** (Metadata only) | Sets `Config.Cmd`—default arguments passed to `ENTRYPOINT`, or the default command if `ENTRYPOINT` is not defined. | Use for overridable default flags (`["--port", "8080"]`) that operators can replace at `docker run` without changing the binary. |

### Two Critical Classroom Traps to Highlight

#### Trap 1: Shell Form vs. Exec Form (`PID 1` Signal Problem)

* **Shell Form (Avoid):** `ENTRYPOINT node server.js`
* Docker wraps this inside `/bin/sh -c "node server.js"`.
* `/bin/sh` becomes **PID 1** and ignores `SIGTERM` signals during Kubernetes rolling updates, causing a 30-second freeze before `SIGKILL` terminates the pod.


* **Exec Form (Production Standard):** `ENTRYPOINT ["node", "server.js"]`
* Docker executes `node` directly via `execve()` without a shell wrapper. `node` is **PID 1** and shuts down cleanly in milliseconds.



#### Trap 2: How `ENTRYPOINT` and `CMD` Work Together

```dockerfile
ENTRYPOINT ["python3", "manage.py"]
CMD ["runserver", "0.0.0.0:8000"]

```

* `docker run my-django` $\rightarrow$ runs `python3 manage.py runserver 0.0.0.0:8000`
* `docker run my-django migrate` $\rightarrow$ **replaces `CMD**`, running `python3 manage.py migrate`

---

## Step 3: Layer Caching — Why Instruction Order Controls Build Speed

### Internal Cache Lookup Formula

Before executing any instruction, BuildKit calculates a cache lookup key:

$$\text{Cache Key} = \text{SHA256}(\text{Parent Layer Digest} + \text{Instruction Text} + \text{Copied File Checksums})$$

* **Cache Hit:** All three inputs match an existing cached layer $\rightarrow$ BuildKit skips execution in milliseconds.
* **Cache Miss (The Domino Effect):** If **one** instruction changes, its output digest changes—**invalidating the cache for every single instruction below it**.

### Side-by-Side Comparison: Bad vs. Production Ordering

```dockerfile
# ❌ ANTI-PATTERN: Changing 1 line in src/ busts cache and re-downloads all packages
FROM node:22-slim
WORKDIR /app
COPY . .                                 # <-- Cache busts on every code edit!
RUN npm ci                               # <-- Re-runs full install every time!
CMD ["node", "src/server.js"]

# ✅ PRODUCTION PATTERN: Order from least-frequently changed (top) to most-frequently changed (bottom)
FROM node:22-slim
WORKDIR /app
COPY package.json package-lock.json ./   # 1. Changes ONLY when dependencies change
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev                    # 2. Stays cached across 95% of commits
COPY src/ ./src/                         # 3. Changes on every commit (takes < 0.1s)
CMD ["node", "src/server.js"]

```

---

## Step 4: `.dockerignore` — The Client-Side Gatekeeper

### Internal Mechanic

`.dockerignore` is evaluated by the **Docker CLI on your machine** *before* creating the build context tar archive. Even if your `Dockerfile` never copies `node_modules` or `.env`, omitting `.dockerignore` forces the CLI to package and stream them to the daemon anyway.

### Four Reasons Industry Enforces `.dockerignore`

1. **Faster Build Startup:** Stops sending 300–600 MB of local `node_modules/` or `.venv/` across the socket/network.
2. **Protects Layer Cache:** Prevents `COPY . .` from busting cache when local logs, IDE settings, or test artifacts change.
3. **Blocks Secret Leaks:** Prevents `.env`, `*.pem`, or cloud credential files from accidentally entering image layers.
4. **Hides Git Metadata:** Excludes `.git/` so internal commit history and branch names are never packaged.

### Copy-Paste Production `.dockerignore`

```dockerignore
# Version control & CI files
.git
.gitignore
.github

# Local dependencies & build outputs
node_modules
.venv
__pycache__
target/
dist/

# Local secrets & environment files
.env
.env.*
*.pem
*.key

# Documentation, tests & IDE configs
*.md
tests/
.vscode/
.idea/
Dockerfile*
docker-compose*.yml

```

---

## Step 5: Multi-Stage Builds — Separate the Kitchen from the Dining Plate

### Classroom Analogy

You do not serve dinner with raw flour bags, blenders, and dirty mixing bowls on the dining table—you cook in the **kitchen** (`builder` stage) and bring only the finished dish to the **dining plate** (`runtime` stage).

### Internal Mechanic

* Each `FROM ... AS <stage>` instruction initializes an isolated build stage with its own clean filesystem.
* `COPY --from=builder /src/artifact /app/artifact` transfers **only** the compiled binary or JAR across stage boundaries.
* Compilers (`gcc`, `go`, `javac`, `maven`, `npm`), header files, and build caches remain in the `builder` stage and **never enter the final production image**.

### Real-World Multi-Stage Example (Go Static Binary $\rightarrow$ Distroless: ~12 MB vs ~850 MB)

```dockerfile
# syntax=docker/dockerfile:1.7

# --- STAGE 1: Heavy Build Kitchen (Go SDK) ---
FROM golang:1.23-bookworm AS builder
WORKDIR /src

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /out/orders-api ./cmd/api

# --- STAGE 2: Minimal Dining Plate (Google Distroless — No shell, apt, or curl) ---
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app

COPY --from=builder --chown=nonroot:nonroot /out/orders-api /app/orders-api

EXPOSE 8080
USER 65532:65532
ENTRYPOINT ["/app/orders-api"]

```

---

## Step 6: How Industry Uses Docker Today (2026 Enterprise Standards)

In enterprise DevSecOps pipelines (GitHub Actions, Harness, Jenkins, Argo CD), teams enforce five non-negotiable rules on every production image:

| # | 2026 Industry Standard | How It Is Implemented | Production Impact |
| --- | --- | --- | --- |
| **1** | **Distroless / Slim Runtimes** | Use `gcr.io/distroless/...` or `-slim` bases instead of full OS images. | Eliminates `bash`/`curl`/`apt` post-exploitation tools and cuts CVE counts by 70–90%. |
| **2** | **Zero Secrets in Layers** | Mount private registry tokens via `RUN --mount=type=secret,id=npm_token`. | Secrets live in RAM (`tmpfs`) only during that `RUN` step—zero trace in `docker history`. |
| **3** | **Non-Root by Default** | Set `USER 10001:10001` or `USER nonroot:nonroot` in the final stage. | Passes Kubernetes Pod Security Standards (`restricted` profile) out of the box. |
| **4** | **Remote CI Layer Caching** | Use `docker buildx build --cache-from type=registry,... --cache-to type=registry,...,mode=max`. | Gives ephemeral CI runners sub-minute cache hits across builds. |
| **5** | **SBOM + Scan + Sign Gate** | Build with `--sbom=true`, gate with `trivy image --exit-code 1`, and sign with `cosign sign`. | Blocks critical CVEs and guarantees cryptographic image provenance before deployment. |

---

## Step 7: 3-Minute Classroom Revision Checklist

* [ ] **Add `# syntax=docker/dockerfile:1.7**` at line 1 to enable BuildKit cache and secret mounts.
* [ ] **Create `.dockerignore` first** so `node_modules`, `.git`, and `.env` never leave the client.
* [ ] **Order layers by volatility:** OS/Runtime $\rightarrow$ Lockfiles + `install` $\rightarrow$ Source code $\rightarrow$ Runtime metadata.
* [ ] **Use Exec Form (`["..."]`)** for `ENTRYPOINT` and `CMD` so your app runs as **PID 1**.
* [ ] **Ship multi-stage + non-root:** Compile in an SDK stage; run in `distroless` or `-slim` as `USER 10001`.


```markdown
# 2026 Enterprise DevSecOps Dockerfile Standards: Real-World Examples & CI Execution

In enterprise DevSecOps pipelines (GitHub Actions, Harness, Jenkins, Argo CD), teams enforce five production standards across every containerized service. Below are real, copy-paste `Dockerfile` examples and the exact CLI/CI commands used to run and verify them.

---

## Standard 1 & 3: Distroless/Slim Base + Non-Root User (`USER 10001`)

Production teams separate the build SDK from a minimal runtime base (`distroless` or `-slim`) and enforce an explicit non-root UID (`10001` or `65532`) so Kubernetes Pod Security Standards (`restricted` profile) accept the pod out of the box without requiring `runAsUser` overrides.

### Real-World `Dockerfile` (Node.js API -> Google Distroless)
```dockerfile
# syntax=docker/dockerfile:1.7

# --- STAGE 1: Build Stage (Full Node SDK) ---
FROM node:22-bookworm-slim AS builder
WORKDIR /build

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

COPY src/ ./src/

# --- STAGE 2: Production Runtime (Distroless — No bash, curl, apt, or npm) ---
FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app

# Copy only production node_modules and source files with non-root ownership
COPY --from=builder --chown=nonroot:nonroot /build/node_modules ./node_modules
COPY --from=builder --chown=nonroot:nonroot /build/src ./src
COPY --from=builder --chown=nonroot:nonroot /build/package.json ./

ENV NODE_ENV=production
EXPOSE 8080

# Built-in UID 65532 (nonroot); explicit declaration satisfies static security scanners (Checkov/Trivy)
USER 65532:65532

CMD ["src/server.js"]

```

### How It Is Built & Verified Locally or in CI

```bash
# 1. Build the image
docker build -t payment-api:1.0.0 .

# 2. Verify image size (~125 MB vs ~1.1 GB on full node:22)
docker images payment-api:1.0.0

# 3. Verify non-root UID and absence of a shell (this MUST fail)
docker run --rm --entrypoint /bin/sh payment-api:1.0.0
# Output: exec: "/bin/sh": executable file not found in $PATH

```

---

## Standard 2: Zero Secrets in Layers (`--mount=type=secret`)

When pulling internal packages from private registries (JFrog Artifactory, AWS CodeArtifact, GitHub Packages), passing tokens via `ARG` or `ENV` embeds them in `docker history`. BuildKit's `--mount=type=secret` mounts the secret into `/run/secrets/<id>` in RAM (`tmpfs`) **only for that single `RUN` step**.

### Real-World `Dockerfile` (Python App Pulling from Private Artifactory/PyPI)

```dockerfile
# syntax=docker/dockerfile:1.7

FROM python:3.12-slim AS builder
WORKDIR /build

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .

# Secret is mounted in memory at /run/secrets/pip_index_url during this command only
RUN --mount=type=cache,target=/root/.cache/pip \
    --mount=type=secret,id=pip_index_url \
    PIP_EXTRA_INDEX_URL="$(cat /run/secrets/pip_index_url)" \
    pip install --require-hashes -r requirements.txt

# --- Runtime Stage ---
FROM python:3.12-slim
RUN groupadd -g 10001 appgroup && useradd -u 10001 -g appgroup -s /sbin/nologin appuser
WORKDIR /app

COPY --from=builder --chown=appuser:appgroup /opt/venv /opt/venv
COPY --chown=appuser:appgroup app/ ./app/

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

USER 10001:10001
EXPOSE 8000
ENTRYPOINT ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

```

### How It Is Run in CI / Terminal

```bash
# Pass the secret from an environment variable (never written to disk or image layers)
export PIP_INDEX_URL="https://deploy-user:${ARTIFACTORY_TOKEN}@artifactory.corp.internal/api/pypi/simple"

docker build \
  --secret id=pip_index_url,env=PIP_INDEX_URL \
  -t customer-service:1.0.0 .

# Audit check: verify zero trace of the token exists in image history
docker history --no-trunc customer-service:1.0.0 | grep -i "artifactory" || echo "Clean: No secret leaked"

```

---

## Standard 4: Remote CI Layer Caching (`--cache-from` / `--cache-to`)

Because ephemeral CI runners (GitHub Actions, Jenkins Kubernetes agents, Harness pods) start with an empty disk on every run, teams store BuildKit layer cache externally in a container registry (`type=registry`) or GitHub Actions cache (`type=gha`).

### How It Is Run in GitHub Actions / Jenkins / Harness (`docker buildx`)

```bash
# Step 1: Create a Buildx builder that supports remote cache export (docker-container driver)
docker buildx create --name ci-builder --driver docker-container --use

# Step 2: Build, pull remote cache, and push updated cache back to registry
docker buildx build \
  --platform linux/amd64 \
  --cache-from type=registry,ref=[123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:buildcache](https://123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:buildcache) \
  --cache-to type=registry,ref=[123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:buildcache,mode=max](https://123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:buildcache,mode=max) \
  --tag [123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:v1.4.2](https://123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment-api:v1.4.2) \
  --push .

```

* **`mode=max`**: Exports cache layers for **all** intermediate stages (including `builder`), not just the final runtime stage—reducing CI build times from ~4 minutes down to ~25 seconds.

---

## Standard 5: SBOM Generation, Trivy Scan & Cosign Signing Gate

Before an image reaches Kubernetes (via Argo CD or Helm), the CI pipeline attests its Software Bill of Materials (SBOM), blocks `HIGH`/`CRITICAL` CVEs, and cryptographically signs the digest.

### Complete End-to-End CI Pipeline Script (Jenkins / GitHub Actions / Harness)

```bash
IMAGE="ghcr.io/my-org/payment-api"
TAG="v1.4.2"

# 1. Build with embedded SPDX SBOM + SLSA Provenance attestations
docker buildx build \
  --sbom=true \
  --provenance=mode=max \
  --tag "${IMAGE}:${TAG}" \
  --push .

# 2. Vulnerability Gate: Fail the pipeline if any fixable HIGH or CRITICAL CVE exists
trivy image \
  --severity HIGH,CRITICAL \
  --ignore-unfixed \
  --exit-code 1 \
  "${IMAGE}:${TAG}"

# 3. Resolve immutable SHA-256 digest and sign with Cosign (keyless OIDC or KMS key)
DIGEST=$(docker buildx imagetools inspect "${IMAGE}:${TAG}" --format '{{.Manifest.Digest}}')

cosign sign --yes "${IMAGE}@${DIGEST}"

# 4. Kubernetes admission controller (Kyverno / OPA Gatekeeper) verifies signature before pod creation
cosign verify "${IMAGE}@${DIGEST}" \
  --certificate-oidc-issuer="[https://token.actions.githubusercontent.com](https://token.actions.githubusercontent.com)" \
  --certificate-identity-regexp="[https://github.com/my-org/](https://github.com/my-org/).*"

```

---

## Quick Classroom Summary Matrix

| Standard | Dockerfile / CLI Flag | What It Prevents in Production |
| --- | --- | --- |
| **1. Distroless / Slim** | `FROM gcr.io/distroless/...` | Shell-based RCE (`curl | bash`) & bloat CVEs |
| **2. Secret Mounts** | `RUN --mount=type=secret,id=...` | Credentials exposed via `docker history` or layer extraction |
| **3. Non-Root User** | `USER 10001:10001` | Container escape escalating to host `root` |
| **4. Remote Cache** | `--cache-from` / `--cache-to type=registry,mode=max` | Slow 5-minute cold builds on ephemeral CI runners |
| **5. SBOM + Scan + Sign** | `--sbom=true` + `trivy` + `cosign sign` | Unverified or vulnerable images deployed into Kubernetes |

```

<FollowUp label="Want a complete Declarative Jenkinsfile or GitHub Actions workflow tying all 5 standards together?" query="Create a complete copy-paste Declarative Jenkinsfile and GitHub Actions workflow in Markdown that builds a multi-stage Dockerfile using --mount=type=secret, remote BuildKit caching, Trivy CVE gating, and Cosign signing."/>

```
```markdown
# Docker Dangling Images (`<none>:<none>`): Classroom Lab & Revision Guide

> **Acknowledgment:** Future responses in this conversation will follow clean, step-by-step GitHub-ready Markdown formatting so you can commit them directly to your repository.

---

## Step 1: Understand the Core Concept

### The Sticky-Note Analogy
* Think of a **Docker image layer stack** as a physical book on a shelf, and a **tag** (`myapp:v1`) as a sticky note placed on that book.
* When you rebuild `myapp:v1` after editing your `Dockerfile`, Docker prints a new book and moves the sticky note (`myapp:v1`) onto the new book.
* The old book stays on the shelf with **no sticky note**. That untagged, unreferenced book is a **dangling image** (`<none>:<none>`).

### Key Distinction: Dangling Image vs. Intermediate Layer

| Image Type | Command to View | What It Is | Safe to Delete? |
| :--- | :--- | :--- | :--- |
| **Dangling Image** | `docker images -f "dangling=true"` | Top-level untagged image left behind after a tag moved to a new build or pull. | **Yes** (once no container uses it). |
| **Intermediate Layer** | `docker images -a` | Read-only parent layers actively shared by your existing tagged images. | **No** (Docker protects these automatically). |

---

## Step 2: Reproduce a Dangling Image (60-Second WSL2 / Docker Desktop Demo)

Run these steps with your students on Ubuntu WSL2 or Docker Desktop to watch a dangling image appear in real time.

### 2.1 Create a Lab Workspace and `Dockerfile`
```bash
mkdir -p ~/docker-labs/dangling-demo && cd ~/docker-labs/dangling-demo

cat << 'EOF' > Dockerfile
FROM alpine:3.20
RUN echo "Release v1" > /release.txt
CMD ["cat", "/release.txt"]
EOF

```

### 2.2 Build the Initial Tagged Image

```bash
docker build -t demo-app:latest .
docker images

```

**Expected Output:**

```text
REPOSITORY   TAG       IMAGE ID       CREATED         SIZE
demo-app     latest    91c4a012d3e4   5 seconds ago   7.8MB

```

### 2.3 Modify the `Dockerfile` and Rebuild the Same Tag

```bash
sed -i 's/Release v1/Release v2/' Dockerfile
docker build -t demo-app:latest .

```

* **What happened internally:** BuildKit generated a new image digest, moved the `demo-app:latest` tag pointer to the new image, and orphaned the `Release v1` image as `<none>:<none>`.

*(Note: Running `docker pull nginx:latest` after an upstream image update produces the exact same result.)*

---

## Step 3: Recognize & Audit Dangling Images

### 3.1 List Only Dangling Images

```bash
docker images -f "dangling=true"

```

**Expected Output:**

```text
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
<none>       <none>    91c4a012d3e4   2 minutes ago    7.8MB

```

### 3.2 Check Total Reclaimable Disk Space

```bash
docker system df

```

**Expected Output:**

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          2         0         15.6MB    7.8MB (50%)
Containers      0         0         0B        0B
Local Volumes   0         0         0B        0B
Build Cache     4         0         2.1kB     2.1kB

```

---

## Step 4: Delete Dangling Images Safely

### 4.1 Remove Only Dangling `<none>:<none>` Images (Recommended)

```bash
# Interactive confirmation prompt
docker image prune

# Non-interactive (used in automation/scripts)
docker image prune -f

```

### 4.2 Remove a Specific Dangling Image by ID

```bash
docker rmi 91c4a012d3e4

```

* **Troubleshooting Tip:** If Docker throws `Error response from daemon: conflict: unable to delete ... image is being used by stopped container`, remove the exited container first:
```bash
docker ps -a
docker rm <CONTAINER_ID>
docker rmi 91c4a012d3e4

```



### 4.3 Critical Safety Warning (`prune` vs. `prune -a`)

```bash
# SAFE: Removes ONLY untagged <none>:<none> dangling images
docker image prune -f

# AGGRESSIVE: Removes ALL unused images (including tagged base images like alpine, ubuntu, node)
docker image prune -a -f

```

---

## Step 5: Enterprise Industry Standards

In production CI/CD environments (GitHub Actions, Jenkins, Harness) and registries (AWS ECR, Azure ACR, JFrog Artifactory), teams follow four standard practices:

1. **Use Immutable Tags (Git SHA / SemVer):**
* Tag builds as `payment-api:v1.4.2-a9f3c1e` instead of overwriting `:latest`. Because tags are never reassigned, builds typically do not create dangling images.


2. **Run Ephemeral CI Build Agents:**
* Ephemeral Jenkins Kubernetes pods or GitHub Actions runners are destroyed immediately after each job, preventing local disk exhaustion.


3. **Schedule Time-Filtered Pruning on Persistent Hosts:**
* On shared developer VMs or persistent runners, scheduled jobs remove only older orphaned artifacts while preserving recent BuildKit cache:
```bash
docker image prune -f --filter "until=24h"
docker builder prune -f --keep-storage=10GB

```




4. **Enforce Container Registry Lifecycle Policies:**
* Multi-architecture builds and Cosign signatures push untagged sub-manifests into ECR/ACR. Teams configure automated lifecycle rules to expire untagged digests older than 1–7 days.



---

## Step 6: Classroom Verification Check (2-Minute Quiz)

Ask students to run `docker build -t cache-test:1.0 .` **twice in a row** without editing the `Dockerfile`, then check `docker images -f "dangling=true"`.

* **Question:** Why did building the same tag twice produce **zero** dangling images?
* **Answer:** BuildKit hit 100% cache on every layer and resolved the **exact same SHA-256 digest**. Because no new image was created, the tag never moved.

```

```
---
Here are **10 Industry-Grade Big Capstone Projects for Session 2 (Dockerfile and Multi-Stage Builds)**. 

Each capstone project solves a real-world enterprise engineering problem (such as shrinking bloated images, enforcing strict container security, or compiling multi-language runtimes). They synthesize all the mini-projects and foundational skills from Session 2 into portfolio-ready deliverables.

For each project, you get:
1. **Real-World Engineering Use Case**
2. **Complete Solution / Implementation Code** (Advanced Dockerfile & scripts)
3. **GitHub Repository Structure**
4. **Ready-to-use LinkedIn Update Template** (complete with visual markers and placeholder hooks for screenshots and GitHub links).


### Capstone Project 1: The Node.js Production Hardener (Image Size Reduction & Non-Root Security)
* **Real-World Use Case:** A standard Node.js development image is bloated with build tools and runs as `root`. You need to shrink the footprint by 80% and enforce strict non-root runtime security.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build dependencies and run tests
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Production runtime image
FROM node:18-alpine AS runner
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .

# Security hardening: Create non-root user and change ownership
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001 && \
    chown -R nodejs:nodejs /app

USER nodejs
EXPOSE 3000
CMD ["node", "server.js"]
```
* **GitHub Structure:** `/session2-capstone-01-nodejs-hardener/` containing `Dockerfile`, source files, and size comparison metrics.
* **LinkedIn Update Template:**
> 🛡️ **Session 2 Capstone 1: Node.js Production Hardening & Image Optimization!**
> 
> Containerized a Node.js microservice by shifting from a heavy default setup to a hardened production build, enforcing non-root user execution (`USER nodejs`) and stripping out dev dependencies.
> 
> 🍌 *[Insert Screenshot: `docker images` terminal output showing significant size reduction]*
> 
> Check out the source and Dockerfile on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #NodeJS #Docker #ContainerSecurity #DevOps #CloudNative #BestPractices

---

### Capstone Project 2: Zero-Dependency Go Microservice (FROM scratch Multi-Stage Build)
* **Real-World Use Case:** Compiling a high-performance Go application and deploying it using `FROM scratch` to achieve an ultra-lightweight image with zero operating system attack surface.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build binary with static linking
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o main .

# Stage 2: Ultimate minimalist runtime
FROM scratch
COPY --from=builder /app/main /main
EXPOSE 8080
ENTRYPOINT ["/main"]
```
* **GitHub Structure:** `/session2-capstone-02-go-scratch/` with `Dockerfile`, Go code, and binary verification notes.
* **LinkedIn Update Template:**
> 🚀 **Session 2 Capstone 2: Zero-OS Footprint with Go & `FROM scratch`!**
> 
> Pushed container optimization to the absolute limit by compiling a statically linked Go binary and packaging it into a `FROM scratch` container—achieving an image size under 15MB with zero OS vulnerabilities!
> 
> 🍌 *[Insert Screenshot: Terminal showing final image size of ~12MB via `docker images`]*
> 
> Explore the codebase on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #GoLang #Docker #ZeroTrust #Microservices #DevOps #CloudArchitecture

---

### Capstone Project 3: Production Java Spring Boot Multi-Stage Build
* **Real-World Use Case:** Java development images require heavy JDK build tools, but runtime environments only need a lightweight JRE. You need a clean multi-stage separation for enterprise Java deployment.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build the artifact using Maven & JDK 17
FROM maven:3.8.5-openjdk-17-slim AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run using minimal JRE runtime
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```
* **GitHub Structure:** `/session2-capstone-03-java-spring/` with `pom.xml`, source code, and multi-stage Dockerfile.
* **LinkedIn Update Template:**
> ☕ **Session 2 Capstone 3: Enterprise Java Spring Boot Multi-Stage Pipeline!**
> 
> Designed a robust production pipeline separating the heavy Maven build environment from the lightweight JRE runtime, keeping enterprise container deployments secure and clean.
> 
> 🍌 *[Insert Screenshot: Successful application startup logs inside the container]*
> 
> View the complete project structure on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #Java #Springboot #Docker #MultiStageBuilds #EnterpriseDevOps #CloudComputing

---

### Capstone Project 4: React SPA Production Serving Pipeline (Node Build + Nginx Serve)
* **Real-World Use Case:** Single Page Applications (SPAs) like React or Vue need Node.js to compile static assets, but in production, those assets should be served via a high-performance web server like Nginx without shipping Node.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build static assets
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve via Nginx
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
* **GitHub Structure:** `/session2-capstone-04-react-nginx/` with React source configuration and multi-stage Dockerfile.
* **LinkedIn Update Template:**
> ⚛️ **Session 2 Capstone 4: React SPA Build & Nginx Production Pipeline!**
> 
> Built a dual-stage container pipeline that compiles frontend React code using Node.js and extracts only the optimized static distribution files into a lean Nginx runtime image.
> 
> 🍌 *[Insert Screenshot: Browser rendering the containerized React application dashboard]*
> 
> Check out the repository on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #ReactJS #Nginx #Docker #FrontendDevOps #WebPerformance #CloudNative

---

### Capstone Project 5: Python Wheel Compilation & Optimization Pipeline
* **Real-World Use Case:** Compiling Python packages that require C-extensions (like `numpy` or `cryptography`) requires heavy build-tools (`gcc`, `musl-dev`). You need to build pre-compiled wheels in stage 1 and discard the compilers in stage 2.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build wheels
FROM python:3.9-alpine AS builder
WORKDIR /wheels
RUN apk add --no-cache gcc musl-dev
COPY requirements.txt .
RUN pip wheel --no-cache-dir --no-deps --wheel-dir /wheels/wheels -r requirements.txt

# Stage 2: Clean runtime install from local wheels
FROM python:3.9-alpine
WORKDIR /app
COPY --from=builder /wheels/wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache-dir --no-index --find-links=/wheels /wheels/*
COPY . .
CMD ["python", "app.py"]
```
* **GitHub Structure:** `/session2-capstone-05-python-wheels/` containing multi-stage Dockerfile, script, and requirement configurations.
* **LinkedIn Update Template:**
> 🐍 **Session 2 Capstone 5: Advanced Python Wheel Optimization Pipeline!**
> 
> Eliminated heavy build toolchains (`gcc`, compiler dependencies) from production Python containers by compiling binary wheels in an isolated builder stage and installing them cleanly.
> 
> 🍌 *[Insert Screenshot: Comparison of image layers showing stripped compiler packages]*
> 
> Explore the multi-stage implementation on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #Python #Docker #Optimization #SoftwareEngineering #DevOpsJourney #CleanCode

---

### Capstone Project 6: Self-Healing API Container with Native HEALTHCHECK
* **Real-World Use Case:** Orchestration platforms need to know if an application container is truly healthy (not just running). You need to embed native health check routines directly into the Dockerfile.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
COPY app.py requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD curl --fail http://localhost:5000/health || exit 1

EXPOSE 5000
CMD ["python", "app.py"]
```
* **GitHub Structure:** `/session2-capstone-06-healthcheck-api/` with app code, Dockerfile, and resilience verification guides.
* **LinkedIn Update Template:**
> 🔄 **Session 2 Capstone 6: Self-Healing Containers via Native Docker HEALTHCHECK!**
> 
> Embedded automated health probe instructions directly into the Dockerfile, allowing container runtimes to continuously monitor service availability and trigger automatic recovery.
> 
> 🍌 *[Insert Screenshot: `docker ps` showing container status transitioning to `(healthy)`]*
> 
> View the configuration on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #SRE #Resilience #Docker #DevOps #HighAvailability #CloudInfrastructure

---

### Capstone Project 7: BuildKit Inline Caching CI/CD Acceleration Suite
* **Real-World Use Case:** Speeding up remote CI/CD image builds by leveraging Docker BuildKit cache exports and inline cache metadata storage.
* **Solution / Configuration (`Dockerfile` & Build Script):**
```dockerfile
# syntax=docker/dockerfile:1
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci
COPY . .
CMD ["npm", "start"]
```
*(Build Command Script)*:
```bash
#!/bin/bash
export DOCKER_BUILDKIT=1
docker build --build-arg BUILDKIT_INLINE_CACHE=1 -t my-app:latest .
```
* **GitHub Structure:** `/session2-capstone-07-buildkit-cache/` with specialized Dockerfile syntax, build scripts, and performance benchmark logs.
* **LinkedIn Update Template:**
> ⚡ **Session 2 Capstone 7: CI/CD Pipeline Acceleration with Docker BuildKit!**
> 
> Configured advanced BuildKit cache mounts and inline cache metadata to drastically cut down image build times across pipeline runs. Speed is everything in DevOps!
> 
> 🍌 *[Insert Screenshot: Terminal comparison logs of cached vs non-cached build durations]*
> 
> Check out the pipeline configuration on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #CICD #BuildKit #Docker #Performance #Automation #DevOpsLife

---

### Capstone Project 8: Multi-Architecture Container Compilation (AMD64 & ARM64)
* **Real-World Use Case:** Modern cloud environments run on mixed architectures (AWS Graviton ARM64 nodes and standard Intel AMD64 nodes). You need to build and publish multi-arch manifest images using Buildx.
* **Solution / Configuration (Automation Script `build-multiarch.sh`):**
```bash
#!/bin/bash
# Create and bootstrap a new multi-arch builder instance
docker buildx create --name multiarch-builder --use
docker buildx inspect --bootstrap

# Build and push cross-platform manifest
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myregistry/my-app:v1.0.0 \
  --push .
```
* **GitHub Structure:** `/session2-capstone-08-multiarch/` with automation scripts, Dockerfiles, and cross-platform verification docs.
* **LinkedIn Update Template:**
> 🌐 **Session 2 Capstone 8: Multi-Architecture Image Builds with Docker Buildx!**
> 
> Mastered cross-platform container building to target both x86_64 (AMD64) and ARM64 (AWS Graviton) hardware architectures seamlessly from a single build command.
> 
> 🍌 *[Insert Screenshot: `docker buildx imagetools inspect` confirming multi-arch support]*
> 
> Explore the build scripts on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #AWS #ARM64 #DockerBuildx #CloudComputing #DevOps #MultiArch

---

### Capstone Project 9: Enterprise Linter & Policy Enforcement Suite (Hadolint)
* **Real-World Use Case:** Enforcing strict company-wide Dockerfile best practices and catching syntax or security issues automatically before code reaches version control.
* **Solution / Configuration (CI Pipeline Workflow `lint-dockerfile.sh`):**
```bash
#!/bin/bash
echo "Running Hadolint checks on all project Dockerfiles..."

for file in $(find . -name "Dockerfile*"); do
  echo "Checking $file..."
  docker run --rm -i hadolint/hadolint < "$file"
  if [ $? -ne 0 ]; then
    echo "❌ Linting failed for $file"
    exit 1
  fi
done
echo "✨ All Dockerfiles passed compliance checks!"
```
* **GitHub Structure:** `/session2-capstone-09-linter-suite/` containing sample lint-failed Dockerfiles, fixed versions, and validation automation scripts.
* **LinkedIn Update Template:**
> 🔍 **Session 2 Capstone 9: Automated Dockerfile Linting & Governance!**
> 
> Integrated automated compliance testing using `hadolint` into local developer workflows to enforce strict Dockerfile best practices and catch vulnerabilities early.
> 
> 🍌 *[Insert Screenshot: Terminal showing successful validation pass across all project Dockerfiles]*
> 
> View the governance scripts on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #CodeQuality #Docker #Governance #Automation #DevOps #SecurityCompliance

---

### Capstone Project 10: The Ultimate Production Multi-Stage Showcase (Capstone Portfolio)
* **Real-World Use Case:** A comprehensive master capstone uniting every lesson from Session 2: multi-stage compilation, strict non-root user security hardening, layer optimization, `.dockerignore` context hygiene, and health checks into one production-ready microservice.
* **Solution / Configuration (`Dockerfile`):**
```dockerfile
# Stage 1: Build application assets
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o production-api .

# Stage 2: Secure production runtime
FROM alpine:3.19
RUN apk add --no-cache curl ca-certificates && \
    adduser -D -g '' appuser
WORKDIR /home/appuser
COPY --from=builder /app/production-api .

USER appuser
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1

ENTRYPOINT ["./production-api"]
```
* **GitHub Structure:** `/session2-capstone-10-ultimate-showcase/` complete with professional README, size-reduction audit charts, architecture notes, and test coverage.
* **LinkedIn Update Template:**
> 🏆 **Session 2 Capstone 10: Ultimate Production Dockerfile & Multi-Stage Masterclass!**
> 
> I have successfully built an enterprise-grade, ultra-secure production microservice combining multi-stage compilation, non-root user hardening, native health checks, and strict build context hygiene! 🐳🔥
> 
> 🍌 *[Insert Screenshot: Architecture breakdown diagram & final container status CLI output]*
> 
> Access the complete project architecture and code on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> #DevOpsEngineer #Docker #MultiStageBuilds #CloudNative #ProductionReady #JobReady #TechPortfolio

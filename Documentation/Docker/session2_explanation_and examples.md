# Complete Docker & Container Engineering Guide

---

## 1. Docker Fundamentals

Docker packages an application and its dependencies into an isolated, portable unit called a **container** using Linux kernel primitives rather than full hardware virtualization.

| Component | Role & Mechanism |
| :--- | :--- |
| **Namespaces** | Isolate what a process can *see*: `pid` (process tree), `net` (network interfaces/ports), `mnt` (filesystem mounts), `uts` (hostname), `ipc` (shared memory), and `user` (UID/GID mapping). |
| **cgroups (Control Groups)** | Limit and meter what a process can *use*: CPU shares/quotas, memory ceilings (OOM killer triggers on breach), block I/O, and PID counts. |
| **Union Filesystem (`overlay2`)** | Stacks immutable read-only **image layers** (`lowerdir`) beneath a single ephemeral read-write container layer (`upperdir`), merged into a unified view (`merged`) using copy-on-write. |
| **Docker Engine Architecture** | `docker` CLI talks via REST API (`/var/run/docker.sock`) to `dockerd` (daemon), which delegates container lifecycle management to `containerd` and low-level OCI runtime execution (`runc`). |
| **Image vs. Container** | An **image** is an immutable, content-addressable template (identified by SHA-256 manifest digest); a **container** is a running process instance atop that image with a thin writable layer. |

---

## 2. Dockerfile Mechanics & Layer Caching

A `Dockerfile` is a declarative build recipe executed top-to-bottom by **BuildKit**. Each instruction creates a cached layer; if an instruction or its input files change, that layer and all subsequent layers are invalidated.

| Instruction | Purpose & Best Practice |
| :--- | :--- |
| `FROM` | Sets the base image; pin explicit digests or minimal variants (`-slim`, `-alpine`, `distroless`). |
| `WORKDIR` | Sets working directory (creates it if absent); replaces `RUN cd ...`. |
| `COPY` vs `ADD` | Use `COPY` for local files; reserve `ADD` only when auto-extracting local tarballs. |
| `RUN` | Executes build-time commands; chain `apt-get update && apt-get install -y --no-install-recommends ... && rm -rf /var/lib/apt/lists/*` in one layer. |
| `ENV` vs `ARG` | `ARG` exists only during `docker build`; `ENV` persists into the running container environment. |
| `USER` | Switches from `root` to a dedicated non-root UID/GID (`USER 10001:10001`) before runtime. |
| `EXPOSE` | Documents the listening port for operators and tooling (does not publish ports to the host). |
| `ENTRYPOINT` vs `CMD` | Exec-form `ENTRYPOINT ["app"]` defines the fixed executable so PID 1 receives `SIGTERM` directly; `CMD ["--port=8080"]` supplies default overridable arguments. |
| `HEALTHCHECK` | Runs periodic liveness probes inside the container (`HEALTHCHECK --interval=30s CMD ...`). |

**Cache Optimization Rule:** Copy dependency manifests (`package.json`, `pom.xml`, `requirements.txt`, `go.mod`) and install dependencies *before* copying application source code so code edits do not trigger full dependency re-downloads.

---

## 3. Multi-Stage Builds

Multi-stage builds use multiple `FROM` statements in one `Dockerfile` so heavy compilers, SDKs, build tools, and private credentials stay in intermediate stages while only compiled binaries and runtime assets are copied (`COPY --from=<stage>`) into a minimal final image.

* **Security:** Eliminates shells, package managers (`apt`, `apk`), `curl`, and compilers from production images, shrinking the CVE attack surface.
* **Size & Pull Speed:** Cuts images from 800 MB–1.5 GB down to 10–120 MB, accelerating Kubernetes pod scheduling and CI/CD pushes.
* **BuildKit Parallelism:** Independent stages execute concurrently, and `--target <stage>` allows building test, debug, or production targets from a single `Dockerfile`.

---

## 4. Docker Networking

Docker uses the Container Network Model (CNM) via `libnetwork` to wire container network namespaces.

| Network Driver | Behavior & Use Case |
| :--- | :--- |
| **`bridge` (User-Defined)** | Default isolated subnet (`172.18.0.0/16`) with built-in **embedded DNS (`127.0.0.11`)** allowing containers to resolve each other by container or service name. (The legacy default `bridge` lacks automatic DNS resolution). |
| **`host`** | Shares the host's network stack directly with zero NAT overhead; Linux-only, useful for high-throughput network appliances or node exporters. |
| **`none`** | Disables all networking except loopback (`lo`); ideal for offline batch processing or untrusted code sandboxes. |
| **`macvlan` / `ipvlan`** | Assigns a routable LAN IP/MAC directly to the container so it appears as a physical host on the upstream switch. |
| **`overlay`** | VXLAN-encapsulated multi-host network used by Docker Swarm to connect containers across separate daemon nodes. |

---

## 5. Volumes & Storage Persistence

Because a container's writable layer is destroyed on `docker rm`, persistent state requires host-managed mounts.

| Mount Type | Managed By | Best Use Case |
| :--- | :--- | :--- |
| **Named Volumes** (`-v pgdata:/var/lib/postgresql/data`) | Docker daemon (`/var/lib/docker/volumes/`) | Databases, stateful queues, and production persistence; supports volume drivers (NFS, EBS) and initializes empty volumes with image directory contents. |
| **Bind Mounts** (`-v $(pwd)/src:/app/src`) | Host filesystem path | Local development hot-reloading, injecting host config files, or mounting `/var/run/docker.sock` for CI agents. |
| **`tmpfs` Mounts** (`--tmpfs /run/secrets`) | Host RAM only | Ephemeral secrets, session tokens, or high-IOPS scratch space that never touches disk. |

---

## 6. Master prompt to learn all below docker files and run it in Killercoda

# Role & Objective
Act as a Principal DevOps & Cloud Security Architect mentoring me through a hands-on **Killercoda Docker Lab** and **Senior DevOps / Platform Engineer Interview Prep**.

I have a master curriculum of **50 Dockerfiles** (25 Single-Stage + 25 Multi-Stage builds) listed below. Do **NOT** answer all 50 in one response. Instead, deliver them in **structured, bite-sized batches of 3 Dockerfiles per turn** so I can build, run, verify, and absorb each one in Killercoda without information overload.

---

# Output Rules & Format (Strict)
1. **Format:** Output everything in clean, scannable **GitHub/Obsidian-ready Markdown** (`##`, `###`, tables, callouts, and copy-pasteable `bash` / `Dockerfile` blocks).
2. **Pacing:** Cover **only 3 Dockerfiles per response**. At the end of each batch, pause and ask me to reply `"Next"` (or ask questions) before moving to the next 3.
3. **Killercoda Ready:** Every Dockerfile must include exact, minimal dummy source files (`cat << 'EOF' > ...`) so I can copy-paste, build, and test it inside a fresh Killercoda Ubuntu/Docker playground in under 3 minutes—without needing external codebases.

---

# Required Structure for EACH Dockerfile in a Batch

For each of the 3 Dockerfiles in the current batch, provide these exact 6 sections:

### 1. Killercoda Lab Setup (Copy-Paste & Run)
* Create an isolated folder (e.g., `mkdir -p ~/docker-50/01-flask && cd ~/docker-50/01-flask`).
* Provide `cat << 'EOF' > ...` commands for all required dummy files (`app.py`, `requirements.txt`, `nginx.conf`, `go.mod`, etc.) AND the `Dockerfile`.
* Provide the exact `docker build`, `docker run` (detached/interactive), and verification command (`curl`, `docker exec`, `docker ps`, or `docker images`) to prove it works, followed by cleanup (`docker rm -f ...`).

### 2. Line-by-Line Mechanics ("The Why")
* Use a compact Markdown table breaking down every instruction (`FROM`, `WORKDIR`, `COPY`, `RUN`, `USER`, `EXPOSE`, `CMD`/`ENTRYPOINT`, `--from=builder`)—explaining **what** it does under the hood (layer caching, BuildKit, PID 1 signals, Linux UIDs) and **how** it helps.

### 3. Industry Standards & Production Hardening (2026)
* What would a Principal DevOps Engineer change before shipping this to production (e.g., digest pinning, `.dockerignore`, `HEALTHCHECK`, `exec` vs `shell` form, read-only root filesystem, BuildKit `--mount=type=cache` / `--mount=type=secret`, Trivy/Cosign gates)?

### 4. Real-World Variations You Will Write on the Job
* List 2–3 closely related Dockerfiles DevOps engineers write in real enterprise projects for this same stack (e.g., adding Celery/Gunicorn workers, distroless runtime, private artifact registry auth, or OpenShift arbitrary UID `chgrp 0` compatibility).

### 5. DevOps Interview Q&A + Memory Hook
* **1 Real Interview Question** (with a sharp, senior-level answer) targeting a subtle bug or trap in this specific Dockerfile.
* **1-Line Memory Hook** so I can recall the pattern instantly under interview pressure.

---

# Master Curriculum (50 Dockerfiles)

## Part A: 25 Single-Stage Dockerfiles
1. **Python Flask API (Slim):** `python:3.12-slim`, `requirements.txt`, `USER 10001`, `gunicorn`
2. **Node.js Express Service:** `node:20-alpine`, `package*.json`, `npm ci --only=production`, `USER node`
3. **Static Website on Nginx:** `nginx:1.27-alpine`, custom `nginx.conf`, `daemon off;`
4. **PHP 8.3 with Apache:** `php:8.3-apache`, `docker-php-ext-install pdo pdo_mysql`, `a2enmod rewrite`, `www-data`
5. **Ruby on Rails API:** `ruby:3.3-slim`, `build-essential libpq-dev`, `bundle install --without development test`, `puma`
6. **Custom Redis Configuration:** `redis:7.2-alpine`, custom `redis.conf`
7. **Custom PostgreSQL with Init Scripts:** `postgres:16-alpine`, `POSTGRES_DB=orders`, `/docker-entrypoint-initdb.d/01-schema.sql`
8. **Pre-built Spring Boot Fat JAR:** `eclipse-temurin:21-jre-alpine`, `spring` non-root user, `-XX:MaxRAMPercentage=75.0`
9. **Pre-built .NET 8 Runtime App:** `mcr.microsoft.com/dotnet/aspnet:8.0-alpine`, `USER $APP_UID`, `OrderService.dll`
10. **Pre-compiled Go Binary on Alpine:** `alpine:3.20`, `ca-certificates tzdata`, `appuser`, `/usr/local/bin/worker`
11. **DevOps CLI Toolbox:** `alpine:3.20`, `curl bash jq git openssh-client python3 awscli`
12. **Jenkins Inbound SSH/JNLP Build Agent:** `jenkins/inbound-agent:latest-jdk17`, `maven git curl`, switching `USER root` back to `USER jenkins`
13. **Ansible Control Node:** `python:3.12-alpine`, `openssh-client sshpass git ansible-core boto3`, `ENTRYPOINT ["ansible-playbook"]`
14. **Cron Scheduled Backup Runner:** `alpine:3.20`, `postgresql16-client aws-cli`, `/etc/crontabs/root`, `crond -f -l 2`
15. **Celery Background Worker:** `python:3.12-slim`, `USER 10001`, `celery -A tasks worker`
16. **Custom Prometheus with Alert Rules:** `prom/prometheus:v2.53.0`, `prometheus.yml`, `alert_rules.yml`
17. **Grafana with Provisioned Dashboards:** `grafana/grafana:11.1.0`, `provisioning/`, `dashboards/`
18. **HAProxy Reverse Proxy:** `haproxy:3.0-alpine`, `haproxy.cfg`, ports `80 443`
19. **Caddy Server with Automatic TLS Config:** `caddy:2.8-alpine`, `Caddyfile`, `/srv`
20. **Jupyter Data Science Notebook:** `python:3.11-slim`, `jupyterlab pandas numpy scikit-learn matplotlib`
21. **Playwright End-to-End Test Runner:** `mcr.microsoft.com/playwright:v1.45.0-jammy`, `npm ci`, `npx playwright test`
22. **Fluent Bit Log Forwarder:** `fluent/fluent-bit:3.1`, `fluent-bit.conf`, `parsers.conf`
23. **Mosquitto MQTT IoT Broker:** `eclipse-mosquitto:2.0`, `mosquitto.conf`, ports `1883 9001`
24. **WordPress with Custom PHP Uploads Ini:** `wordpress:6.6-php8.3-fpm-alpine`, `uploads.ini`
25. **Shell Script Utility with Healthcheck:** `alpine:3.20`, `HEALTHCHECK`, `entrypoint.sh`

## Part B: 25 Multi-Stage Build Dockerfiles
26. **Go Static Binary to `scratch` (~8 MB):** `golang:1.22-alpine` -> `scratch`, `CGO_ENABLED=0`, `-ldflags="-s -w"`, `USER 65534:65534`
27. **Go Microservice to Google Distroless:** `golang:1.22` -> `gcr.io/distroless/static-debian12:nonroot`
28. **Java Spring Boot (Maven -> Temurin JRE):** `maven:3.9-eclipse-temurin-21` -> `eclipse-temurin:21-jre-alpine`
29. **Java Spring Boot (Gradle -> Temurin JRE Jammy):** `gradle:8.8-jdk21` -> `eclipse-temurin:21-jre-jammy`
30. **Java Custom Minimal Runtime via `jlink`:** `eclipse-temurin:21-jdk-alpine` (`jlink --compress=zip-6`) -> `alpine:3.20`
31. **React / Vite SPA (Node -> Nginx):** `node:20-alpine` (`npm run build`) -> `nginx:1.27-alpine`
32. **Next.js Standalone Production Build:** `node:20-alpine` -> `node:20-alpine` (`.next/standalone`, `.next/static`, `public`)
33. **TypeScript Node.js Backend (`tsc` -> Distroless):** `node:20-alpine` (`npm prune --omit=dev`) -> `gcr.io/distroless/nodejs20-debian12:nonroot`
34. **Angular Production Build to Caddy:** `node:20-alpine` (`ng build`) -> `caddy:2.8-alpine`
35. **Python Virtualenv Builder to Slim Runtime:** `python:3.12-slim` (`gcc libpq-dev`, `/opt/venv`) -> `python:3.12-slim` (`libpq5`, zero compilers)
36. **Python Poetry Dependency Export to Slim:** `python:3.12-slim` (`poetry install --only main`) -> `python:3.12-slim`
37. **Rust Static Binary with `musl` to `scratch`:** `rust:1.80-alpine` (`musl-dev`) -> `scratch`
38. **C# / .NET 8 Web API (SDK -> ASP.NET Runtime):** `mcr.microsoft.com/dotnet/sdk:8.0-alpine` -> `mcr.microsoft.com/dotnet/aspnet:8.0-alpine`
39. **.NET 8 Native AOT Binary to Runtime-Deps:** `mcr.microsoft.com/dotnet/sdk:8.0-alpine` (`clang`, `--self-contained`) -> `mcr.microsoft.com/dotnet/runtime-deps:8.0-alpine`
40. **C++ CMake Binary to Debian Slim:** `gcc:13` (`cmake`) -> `debian:bookworm-slim`
41. **PHP Laravel with Composer Vendor Stage:** `composer:2.7` -> `php:8.3-fpm-alpine` (`pdo_mysql opcache`)
42. **Ruby on Rails with Asset Precompilation:** `ruby:3.3-alpine` (`assets:precompile`) -> `ruby:3.3-alpine`
43. **Elixir Phoenix Release:** `elixir:1.17-alpine` (`mix release`) -> `alpine:3.20`
44. **Hugo Static Blog Compiled to Nginx:** `hugomods/hugo:exts-0.128.0` -> `nginx:1.27-alpine`
45. **MkDocs Technical Documentation Site:** `python:3.12-slim` (`mkdocs-material`) -> `nginx:1.27-alpine`
46. **gRPC Protobuf Codegen + Go Server:** `bufbuild/buf:1.34.0` -> `golang:1.22-alpine` -> `gcr.io/distroless/static-debian12:nonroot`
47. **Multi-Target Dockerfile (`base` -> `test` & `production`):** `node:20-alpine` with `--target` builds
48. **Custom Nginx Compiled with Brotli Module:** `alpine:3.20` (`ngx_brotli` dynamic module) -> `nginx:1.27-alpine`
49. **Scala Play/Akka Fat JAR via `sbt`:** `sbtscala/scala-sbt` (`sbt assembly`) -> `eclipse-temurin:21-jre-alpine`
50. **GraphQL Schema Bundler + Apollo Server:** `node:20-alpine` (`npm run codegen && npm run build`) -> `node:20-alpine`

---

# Kickoff Instruction
Start now with **Batch 1: Dockerfiles #1 (Python Flask API), #2 (Node.js Express Service), and #3 (Static Website on Nginx)**. Follow all formatting, Killercoda setup, and interview rules strictly.


---

## 7. Docker Hub & AWS ECR

| Feature | Docker Hub | AWS Elastic Container Registry (ECR) |
| :--- | :--- | :--- |
| **Registry URI Format** | `docker.io/<namespace>/<repo>:<tag>` | `<account_id>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>` |
| **Authentication** | `docker login` (PAT or username/password) | Short-lived 12-hour IAM token: `aws ecr get-login-password --region ap-south-1 \| docker login --username AWS --password-stdin <account>.dkr.ecr.ap-south-1.amazonaws.com` |
| **Security & Governance** | Docker Scout vulnerability scanning, official/verified publisher badges | IAM resource policies, KMS encryption at rest, immutable image tags, Amazon Inspector scanning, lifecycle policies to expire untagged images |
| **Multi-Arch Support** | OCI Image Index (`linux/amd64`, `linux/arm64`) via `docker buildx build --push` | Full OCI Image Index support for Graviton (`arm64`) and x86 (`amd64`) EKS workloads |

---

## 8. 25 Single-Stage Dockerfile Examples

### 1. Python Flask API (Slim)
```dockerfile
mkdir -p ~/docker-50-prod/01-flask && cd ~/docker-50-prod/01-flask

cat << 'EOF' > .dockerignore
.git
.gitignore
.env*
__pycache__
*.pyc
.venv
tests/
Dockerfile
EOF

cat << 'EOF' > requirements.txt
flask==3.0.3
gunicorn==23.0.0
EOF

cat << 'EOF' > app.py
import os
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/health")
def health():
    return jsonify(status="healthy", uid=os.getuid(), pid=os.getpid()), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
EOF

cat << 'EOF' > Dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

RUN useradd --uid 10001 --create-home --shell /sbin/nologin appuser
COPY --chown=10001:10001 app.py .

USER 10001

EXPOSE 8000

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0')"]

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "--worker-tmp-dir", "/dev/shm", "app:app"]
EOF

# 1. Build production image
docker build -t prod01-flask:1.0.0 .

# 2. Run with strict runtime security policies
docker run -d \
  --name flask-prod \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --pids-limit=100 \
  --memory=256m \
  -p 8001:8000 \
  prod01-flask:1.0.0

# 3. Verify health status, read-only enforcement, and graceful stop
sleep 12
docker inspect --format='Health={{.State.Health.Status}} | ReadOnlyRootfs={{.HostConfig.ReadonlyRootfs}}' flask-prod
curl -s http://localhost:8001/health && echo ""
docker exec flask-prod touch /app/hack.txt 2>&1 || true
docker stop -t 5 flask-prod && docker rm -f flask-prod

```

### 2. Node.js Express Service
```dockerfile
FROM node:20-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

### 3. Static Website on Nginx
```dockerfile
FROM nginx:1.27-alpine
RUN rm -rf /usr/share/nginx/html/*
COPY ./public /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 4. PHP 8.3 with Apache
```dockerfile
FROM php:8.3-apache
RUN docker-php-ext-install pdo pdo_mysql && a2enmod rewrite
COPY src/ /var/www/html/
RUN chown -R www-data:www-data /var/www/html
EXPOSE 80
```

### 5. Ruby on Rails API
```dockerfile
FROM ruby:3.3-slim
RUN apt-get update && apt-get install -y --no-install-recommends build-essential libpq-dev && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY Gemfile* ./
RUN bundle install --without development test
COPY . .
CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

### 6. Custom Redis Configuration
```dockerfile
FROM redis:7.2-alpine
COPY redis.conf /usr/local/etc/redis/redis.conf
EXPOSE 6379
CMD ["redis-server", "/usr/local/etc/redis/redis.conf"]
```

### 7. Custom PostgreSQL with Init Scripts
```dockerfile
FROM postgres:16-alpine
ENV POSTGRES_DB=orders
COPY ./init-schema.sql /docker-entrypoint-initdb.d/01-schema.sql
EXPOSE 5432
```

### 8. Pre-built Spring Boot Fat JAR
```dockerfile
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
WORKDIR /app
COPY target/app.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "app.jar"]
```

### 9. Pre-built .NET 8 Runtime App
```dockerfile
FROM [mcr.microsoft.com/dotnet/aspnet:8.0-alpine](https://mcr.microsoft.com/dotnet/aspnet:8.0-alpine)
WORKDIR /app
COPY ./publish .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

### 10. Pre-compiled Go Binary on Alpine
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache ca-certificates tzdata && adduser -D appuser
USER appuser
COPY bin/worker /usr/local/bin/worker
ENTRYPOINT ["/usr/local/bin/worker"]
```

### 11. DevOps CLI Toolbox (AWS, kubectl, Terraform, jq)
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl bash jq git openssh-client python3 py3-pip \
    && pip3 install --no-cache-dir --break-system-packages awscli
CMD ["/bin/bash"]
```

### 12. Jenkins Inbound SSH/JNLP Build Agent
```dockerfile
FROM jenkins/inbound-agent:latest-jdk17
USER root
RUN apt-get update && apt-get install -y --no-install-recommends maven git curl && rm -rf /var/lib/apt/lists/*
USER jenkins
```

### 13. Ansible Control Node
```dockerfile
FROM python:3.12-alpine
RUN apk add --no-cache openssh-client sshpass git \
    && pip install --no-cache-dir ansible-core boto3
WORKDIR /ansible
ENTRYPOINT ["ansible-playbook"]
```

### 14. Cron Scheduled Backup Runner
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache postgresql16-client aws-cli bash
COPY backup.sh /usr/local/bin/backup.sh
RUN chmod +x /usr/local/bin/backup.sh && echo "0 2 * * * /usr/local/bin/backup.sh" > /etc/crontabs/root
CMD ["crond", "-f", "-l", "2"]
```

### 15. Celery Background Worker
```dockerfile
FROM python:3.12-slim
WORKDIR /worker
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER 10001
CMD ["celery", "-A", "tasks", "worker", "--loglevel=info"]
```

### 16. Custom Prometheus with Alert Rules
```dockerfile
FROM prom/prometheus:v2.53.0
COPY prometheus.yml /etc/prometheus/prometheus.yml
COPY alert_rules.yml /etc/prometheus/alert_rules.yml
EXPOSE 9090
```

### 17. Grafana with Provisioned Dashboards
```dockerfile
FROM grafana/grafana:11.1.0
COPY provisioning/ /etc/grafana/provisioning/
COPY dashboards/ /var/lib/grafana/dashboards/
EXPOSE 3000
```

### 18. HAProxy Reverse Proxy
```dockerfile
FROM haproxy:3.0-alpine
COPY haproxy.cfg /usr/local/etc/haproxy/haproxy.cfg
EXPOSE 80 443
```

### 19. Caddy Server with Automatic TLS Config
```dockerfile
FROM caddy:2.8-alpine
COPY Caddyfile /etc/caddy/Caddyfile
COPY site/ /srv
EXPOSE 80 443
```

### 20. Jupyter Data Science Notebook
```dockerfile
FROM python:3.11-slim
RUN pip install --no-cache-dir jupyterlab pandas numpy scikit-learn matplotlib
WORKDIR /notebooks
EXPOSE 8888
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--no-browser", "--allow-root"]
```

### 21. Playwright End-to-End Test Runner
```dockerfile
FROM [mcr.microsoft.com/playwright:v1.45.0-jammy](https://mcr.microsoft.com/playwright:v1.45.0-jammy)
WORKDIR /e2e
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npx", "playwright", "test"]
```

### 22. Fluent Bit Log Forwarder
```dockerfile
FROM fluent/fluent-bit:3.1
COPY fluent-bit.conf /fluent-bit/etc/fluent-bit.conf
COPY parsers.conf /fluent-bit/etc/parsers.conf
```

### 23. Mosquitto MQTT IoT Broker
```dockerfile
FROM eclipse-mosquitto:2.0
COPY mosquitto.conf /mosquitto/config/mosquitto.conf
EXPOSE 1883 9001
```

### 24. WordPress with Custom PHP Uploads Ini
```dockerfile
FROM wordpress:6.6-php8.3-fpm-alpine
COPY uploads.ini /usr/local/etc/php/conf.d/uploads.ini
EXPOSE 9000
```

### 25. Shell Script Utility with Healthcheck
```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl bash
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/health || exit 1
ENTRYPOINT ["/entrypoint.sh"]
```

---

## 9. 25 Multi-Stage Build Dockerfile Examples

### 1. Go Static Binary to `scratch` (~8 MB)
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app ./cmd/server

FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /app /app
USER 65534:65534
ENTRYPOINT ["/app"]
```

### 2. Go Microservice to Google Distroless
```dockerfile
FROM golang:1.22 AS builder
WORKDIR /src
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /service .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /service /service
ENTRYPOINT ["/service"]
```

### 3. Java Spring Boot with Maven to Temurin JRE
```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 4. Java Spring Boot with Gradle & Layered JAR
```dockerfile
FROM gradle:8.8-jdk21 AS builder
WORKDIR /build
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
COPY --from=builder /build/build/libs/*.jar app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 5. Java Custom Minimal Runtime via `jlink`
```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
RUN jlink --add-modules java.base,java.logging,java.sql,java.naming,java.management \
    --strip-debug --no-man-pages --no-header-files --compress=zip-6 --output /custom-jre
COPY target/app.jar /app.jar

FROM alpine:3.20
ENV JAVA_HOME=/jre
ENV PATH="$JAVA_HOME/bin:$PATH"
COPY --from=builder /custom-jre /jre
COPY --from=builder /app.jar /app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 6. React / Vite SPA Built with Node, Served by Nginx
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 7. Next.js Standalone Production Build
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

### 8. TypeScript Node.js Backend (`tsc` Compile to Distroless)
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig.json ./
RUN npm ci
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM gcr.io/distroless/nodejs20-debian12:nonroot
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["dist/index.js"]
```

### 9. Angular Production Build to Caddy
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npx ng build --configuration production

FROM caddy:2.8-alpine
COPY --from=builder /app/dist/my-app/browser /usr/share/caddy
EXPOSE 80
```

### 10. Python Virtualenv Builder to Slim Runtime (Zero Compilers)
```dockerfile
FROM python:3.12-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 && rm -rf /var/lib/apt/lists/*
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /app
COPY . .
USER 10001
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 11. Python Poetry Dependency Export to Distroless
```dockerfile
FROM python:3.12-slim AS builder
RUN pip install --no-cache-dir poetry && python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /build
COPY pyproject.toml poetry.lock ./
RUN poetry install --only main --no-root

FROM python:3.12-slim
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /app
COPY src/ .
USER 10001
CMD ["python", "main.py"]
```

### 12. Rust Static Binary with `musl` to `scratch`
```dockerfile
FROM rust:1.80-alpine AS builder
RUN apk add --no-cache musl-dev
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release

FROM scratch
COPY --from=builder /app/target/release/rust-api /rust-api
USER 65534:65534
ENTRYPOINT ["/rust-api"]
```

### 13. C# / .NET 8 Web API SDK to ASP.NET Runtime
```dockerfile
FROM [mcr.microsoft.com/dotnet/sdk:8.0-alpine](https://mcr.microsoft.com/dotnet/sdk:8.0-alpine) AS builder
WORKDIR /src
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore

FROM [mcr.microsoft.com/dotnet/aspnet:8.0-alpine](https://mcr.microsoft.com/dotnet/aspnet:8.0-alpine)
WORKDIR /app
COPY --from=builder /app/publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "WebApi.dll"]
```

### 14. .NET 8 Native AOT Binary to Runtime-Deps
```dockerfile
FROM [mcr.microsoft.com/dotnet/sdk:8.0-alpine](https://mcr.microsoft.com/dotnet/sdk:8.0-alpine) AS builder
RUN apk add --no-cache clang build-base zlib-dev
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -r linux-musl-x64 --self-contained -o /app/out

FROM [mcr.microsoft.com/dotnet/runtime-deps:8.0-alpine](https://mcr.microsoft.com/dotnet/runtime-deps:8.0-alpine)
WORKDIR /app
COPY --from=builder /app/out/NativeApp .
USER $APP_UID
ENTRYPOINT ["./NativeApp"]
```

### 15. C++ CMake Binary to Debian Slim
```dockerfile
FROM gcc:13 AS builder
RUN apt-get update && apt-get install -y cmake
WORKDIR /src
COPY . .
RUN cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build

FROM debian:bookworm-slim
COPY --from=builder /src/build/server /usr/local/bin/server
USER 10001
ENTRYPOINT ["server"]
```

### 16. PHP Laravel with Composer Vendor Stage
```dockerfile
FROM composer:2.7 AS vendor
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --optimize-autoloader --no-scripts

FROM php:8.3-fpm-alpine
RUN docker-php-ext-install pdo_mysql opcache
WORKDIR /var/www/html
COPY . .
COPY --from=vendor /app/vendor ./vendor
USER www-data
```

### 17. Ruby on Rails with Asset Precompilation
```dockerfile
FROM ruby:3.3-alpine AS builder
RUN apk add --no-cache build-base postgresql-dev nodejs yarn
WORKDIR /app
COPY Gemfile* ./
RUN bundle install --without development test
COPY . .
RUN SECRET_KEY_BASE=dummy bundle exec rails assets:precompile

FROM ruby:3.3-alpine
RUN apk add --no-cache postgresql-client tzdata
WORKDIR /app
COPY --from=builder /usr/local/bundle /usr/local/bundle
COPY --from=builder /app /app
USER 10001
CMD ["bundle", "exec", "puma"]
```

### 18. Elixir Phoenix Release
```dockerfile
FROM elixir:1.17-alpine AS builder
WORKDIR /app
ENV MIX_ENV=prod
COPY mix.exs mix.lock ./
RUN mix local.hex --force && mix deps.get --only prod && mix deps.compile
COPY . .
RUN mix release

FROM alpine:3.20
RUN apk add --no-cache libstdc++ openssl ncurses-libs
WORKDIR /app
COPY --from=builder /app/_build/prod/rel/my_app ./
USER 10001
CMD ["bin/my_app", "start"]
```

### 19. Hugo Static Blog Compiled to Nginx
```dockerfile
FROM hugomods/hugo:exts-0.128.0 AS builder
WORKDIR /site
COPY . .
RUN hugo --minify

FROM nginx:1.27-alpine
COPY --from=builder /site/public /usr/share/nginx/html
EXPOSE 80
```

### 20. MkDocs Technical Documentation Site
```dockerfile
FROM python:3.12-slim AS builder
RUN pip install --no-cache-dir mkdocs-material
WORKDIR /docs
COPY . .
RUN mkdocs build

FROM nginx:1.27-alpine
COPY --from=builder /docs/site /usr/share/nginx/html
EXPOSE 80
```

### 21. gRPC Protobuf Code Generation + Go Server
```dockerfile
FROM bufbuild/buf:1.34.0 AS proto
WORKDIR /proto
COPY proto/ .
RUN buf generate

FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
COPY --from=proto /proto/gen ./gen
RUN CGO_ENABLED=0 go build -o /grpc-server .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /grpc-server /grpc-server
ENTRYPOINT ["/grpc-server"]
```

### 22. Multi-Target Dockerfile (Test Stage + Production Stage)
```dockerfile
FROM node:20-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

FROM base AS test
RUN npm test

FROM base AS production
RUN npm prune --omit=dev
USER node
CMD ["node", "index.js"]
```

### 23. Custom Nginx Compiled with Brotli Compression Module
```dockerfile
FROM alpine:3.20 AS builder
RUN apk add --no-cache gcc libc-dev make openssl-dev pcre-dev zlib-dev git curl \
    && curl -fSL [https://nginx.org/download/nginx-1.27.0.tar.gz](https://nginx.org/download/nginx-1.27.0.tar.gz) | tar xz \
    && git clone --depth 1 [https://github.com/google/ngx_brotli.git](https://github.com/google/ngx_brotli.git) \
    && cd nginx-1.27.0 && ./configure --with-compat --add-dynamic-module=../ngx_brotli && make modules

FROM nginx:1.27-alpine
COPY --from=builder /nginx-1.27.0/objs/ngx_http_brotli_*.so /etc/nginx/modules/
EXPOSE 80
```

### 24. Scala Play/Akka Fat JAR via `sbt`
```dockerfile
FROM sbtscala/scala-sbt:eclipse-temurin-21.0.2_13_1.10.0_3.4.2 AS builder
WORKDIR /app
COPY build.sbt .
COPY project ./project
RUN sbt update
COPY src ./src
RUN sbt assembly

FROM eclipse-temurin:21-jre-alpine
COPY --from=builder /app/target/scala-3.4.2/*-assembly-*.jar /app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### 25. GraphQL Schema Bundler + Apollo Server
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run codegen && npm run build && npm prune --omit=dev

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/schema.graphql ./schema.graphql
USER node
CMD ["node", "dist/server.js"]
```

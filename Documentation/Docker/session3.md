Here is **Session 3**, following the exact same rigorous, high-volume format as Sessions 1 and 2 (complete with time plan, industry task, 25 Killercoda hands-on tasks, 25 home mini projects, 25+ interview Q&A, LinkedIn templates, GitHub snippets, and a grading rubric).

Because of the high volume of requirements (25 tasks, 25 projects, and 25+ Q&A), this session is delivered in **three parts**.

---

# Part A: Session Overview, Time Plan, Industry Task, and 25 Hands-On Tasks

## Session 3 — Docker Networking and Volumes

### 1. Session Goal
- Master Docker networking drivers (`bridge`, `host`, `none`, and user-defined bridge networks).
- Understand container name resolution and DNS communication across custom networks.
- Manage container data persistence using **Bind Mounts** and **Named Volumes**.
- Troubleshoot connectivity, storage bottlenecks, and port-mapping issues like a professional DevOps engineer.

### 2. 2-Hour Time Plan
| Time | Activity |
|------|----------|
| 0:00–0:15 | Intro: The Ephemeral Nature of Containers & Why Data/Networks Matter |
| 0:15–0:40 | Concept Demo: Default Bridge vs. User-Defined Networks & Volume Types |
| 0:40–1:40 | Hands-on: 25 Killercoda Tasks (Networking & Storage) |
| 1:40–1:55 | Mini Project Review & Troubleshooting Best Practices |
| 1:55–2:00 | Recap and Session 4 Preview (Docker Compose & Registries) |

### 3. Industry Task
**The Database Crash Recovery Incident:**
"A production container running PostgreSQL crashed unexpectedly. When the operations team restarted the container, all user transaction logs and database tables were completely wiped out because data was stored inside the ephemeral container layer instead of persistent storage. Your task is to redesign the storage architecture using **Named Volumes** and configure an isolated **user-defined network** so the web application can securely talk to the database by container name."

### 4. Core Concepts
- **Default vs. User-Defined Bridge:** Default bridge lacks automatic DNS resolution between containers; user-defined custom networks enable built-in container-to-container DNS resolution by container name.
- **Network Drivers:** `bridge` (isolated internal network), `host` (shares host network stack), `none` (complete isolation).
- **Volumes vs. Bind Mounts:** 
  - **Named Volumes:** Managed entirely by Docker (`/var/lib/docker/volumes/`), best for production data persistence.
  - **Bind Mounts:** Maps a specific host directory/file directly into the container, ideal for local development and hot-reloading.
- **Troubleshooting Commands:** `docker inspect`, `docker network ls`, `docker volume inspect`, `docker exec`.

### 5. 25 Killercoda Hands-On Tasks
*Target Platform: [Killercoda Docker Playground](https://killercoda.com/playgrounds/scenario/docker)*

| # | Task Name | Step-by-Step Commands | Expected Result | Verification Command | Common Mistake |
|:---|:---|:---|:---|:---|:---|
| 1 | List Default Networks | `docker network ls` | Lists default bridge, host, none networks | `docker network inspect bridge` | Confusing container IDs with network IDs |
| 2 | Inspect Bridge Network | `docker network inspect bridge` | Outputs JSON config of default bridge | `docker network inspect bridge --format='{{.Driver}}'` | Overlooking massive JSON structural nesting |
| 3 | Create Custom Network | `docker network create --driver bridge my-app-net` | Returns long network ID string | `docker network ls` | Typo in driver name or network name |
| 4 | Run Container on Custom Net| `docker run -d --name web1 --network my-app-net nginx` | Starts container attached to custom net | `docker inspect web1` | Trying to attach a running container to a network without disconnecting |
| 5 | Test Container DNS Resolve| `docker run --rm --network my-app-net alpine nslookup web1` | Resolves container name to IP address | Ping test between containers | Expecting DNS resolution on the *default* bridge network |
| 6 | Connect Second Container | `docker run -d --name db1 --network my-app-net redis` | Starts Redis container on same net | `docker network inspect my-app-net` | Forgetting `--network` flag during execution |
| 7 | Inter-Container Ping | `docker exec -it web1 ping -c 2 db1` | Successful packet transmission | `docker exec -it web1 nc -zv db1 6379` | Assuming all containers can talk to each other across separate networks |
| 8 | Disconnect Container | `docker network disconnect my-app-net web1` | Removes container from network | `docker network inspect my-app-net` | Trying to disconnect from a network the container isn't in |
| 9 | Connect to Host Network | `docker run -d --name host-nginx --network host nginx` | Container shares host network stack directly | `curl localhost` | Port mapping conflicts if host port 80 is busy |
| 10 | Use None Network | `docker run -dit --name isolated --network none alpine` | Container has no network interface except loopback | `docker exec -it isolated ip addr` | Expecting outbound internet access in an isolated container |
| 11 | Clean Up Networks | `docker network prune -f` | Deletes all unused custom networks | `docker network ls` | Deleting networks currently in use by active containers |
| 12 | Create Named Volume | `docker volume create app_data` | Creates persistent named volume | `docker volume ls` | Naming volumes with invalid special characters |
| 13 | Inspect Named Volume | `docker volume inspect app_data` | Displays mount path on host filesystem | `docker volume inspect app_data --format='{{.Mountpoint}}'` | Trying to manually edit files inside `/var/lib/docker/volumes` directly as non-root |
| 14 | Run Container with Volume | `docker run -d --name db-persist -v app_data:/var/lib/postgresql/data postgres:alpine` | Mounts volume to container path | `docker inspect db-persist` | Confusing host path order with container path order |
| 15 | Write Data to Volume | `docker exec -it db-persist sh -c "echo 'test data' > /var/lib/postgresql/data/test.txt"` | Writes file into persistent storage | `docker exec -it db-persist cat /var/lib/postgresql/data/test.txt` | Writing data outside the designated mount directory |
| 16 | Remove and Verify Persistence| `docker rm -f db-persist` | Container is deleted, but volume survives | `docker volume ls` | Accidentally running `docker volume rm` instead of `docker rm` |
| 17 | Spin Up New Container with Volume| `docker run -it --rm -v app_data:/data alpine cat /data/test.txt` | Outputs `"test data"` successfully | File content printed to terminal | Forgetting that the volume retained state across container lifecycle |
| 18 | Create Bind Mount | `mkdir /tmp/host-dir && echo 'hello host' > /tmp/host-dir/index.html` | Creates local host directory | `ls /tmp/host-dir` | Using relative paths instead of absolute paths for bind mounts |
| 19 | Run Container with Bind Mount | `docker run -d --name bind-web -v /tmp/host-dir:/usr/share/nginx/html -p 8085:80 nginx` | Mounts host folder into container web root | `curl localhost:8085` | Incorrect permissions on host directory |
| 20 | Test Live Bind Sync | `echo '<h1>Updated</h1>' > /tmp/host-dir/index.html` | Updates file on host machine | `curl localhost:8085` (returns updated HTML instantly) | Caching issues in web browser |
| 21 | Read-Only Mount Flag | `docker run -d --name ro-web -v /tmp/host-dir:/usr/share/nginx/html:ro nginx` | Mounts directory as read-only | `docker inspect ro-web` | Trying to write files inside a read-only mounted directory |
| 22 | Inspect Mounts via Format | `docker inspect --format='{{json .Mounts}}' bind-web` | Prints clean JSON mount configuration | Formatted output verification | Complex JSON parsing syntax errors |
| 23 | Prune Unused Volumes | `docker volume prune -f` | Deletes all unattached named volumes | `docker volume ls` | Wiping active production database volumes by accident |
| 24 | Container Port Mapping Check| `docker port bind-web` | Displays container-to-host port bindings | `docker inspect --format='{{range .NetworkSettings.Ports}}{{.}}{{end}}' bind-web` | Checking ports on unmapped containers |
| 25 | Comprehensive Cleanup | `docker rm -f $(docker ps -aq) && docker volume prune -f && docker network prune -f` | Deep cleans containers, volumes, and networks | `docker ps -a && docker volume ls` | Executing bulk cleanup on an active production cluster |

***

**Please reply "CONTINUE" to receive Part B: 25 Home Mini Projects.**
# Part B: 25 Home Mini Projects (Session 3: Docker Networking and Volumes)

These mini-projects focus on mastering container communication, custom bridge networks, DNS resolution, data persistence, and bind mounts. Students will build a dedicated GitHub repository (`docker-networking-volumes-portfolio`) to showcase these artifacts.

---

### Part B1: Projects 1–12 (Docker Networking & DNS Resolution)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **1** | **Default Bridge Audit** | Run two containers on the default bridge and test IP-based communication vs name resolution failure. | Understanding network limitations of default bridges. | Alpine, Docker CLI | Terminal logs showing DNS failure on default bridge. |
| **2** | **Custom Bridge Creation** | Create a custom user-defined bridge network named `app-net`. | Network isolation and custom driver configuration. | Docker CLI | `docker network ls` confirmation. |
| **3** | **Container DNS Resolution** | Spin up two containers on `app-net` and prove name-based resolution works. | Microservice discovery basics. | Alpine, Netcat | Successful `nslookup` output. |
| **4** | **Two-Tier Web-DB Network** | Deploy an Nginx container and a Redis container on a shared custom network. | Inter-container routing. | Nginx, Redis | Working connection log. |
| **5** | **Network Isolation Test** | Create two separate custom networks and prove containers cannot talk across them. | Security boundary enforcement. | Alpine | Failed ping test log between networks. |
| **6** | **Multi-Network Attachment** | Connect a single proxy container to both a public network and a private backend network. | Gateway/Proxy pattern design. | Nginx, Alpine | `docker inspect` showing multi-network bindings. |
| **7** | **Host Network Performance** | Run an Nginx container using `--network host` and measure port accessibility. | Network overhead elimination. | Nginx, Host | Port binding verification report. |
| **8** | **None Network Sandbox** | Deploy a container with `--network none` and verify complete network isolation. | Ultra-secure air-gapped container testing. | Alpine | `ip addr` output showing only loopback. |
| **9** | **Container IP Inspection** | Write a bash command using `docker inspect` to extract a specific container's IP address. | Automated scripting & monitoring. | Bash, Docker CLI | Script file uploaded to GitHub. |
| **10** | **Custom Subnet Configuration**| Create a custom bridge network with a specific subnet range (`192.168.100.0/24`). | Advanced IPAM (IP Address Management). | Docker CLI | `docker network inspect` showing subnet range. |
| **11** | **Port Forwarding Mapping** | Run an application container mapping host port `9000` to container port `80`. | External traffic routing. | Nginx | Browser screenshot of `localhost:9000`. |
| **12** | **Network Troubleshooting Lab**| Intentionally misconfigure a network connection and document the debugging steps. | Incident response and debugging. | Docker CLI | Markdown troubleshooting report. |

---

### Part B2: Projects 13–25 (Volumes, Bind Mounts & Data Persistence)

| # | Project Title | Summary | DevOps Value | Stack | Deliverable |
|:---|:---|:---|:---|:---|:---|
| **13** | **Ephemeral Data Loss Proof**| Write data inside a container, delete the container, and prove the data is completely lost. | Understanding container ephemeral storage layers. | Alpine | "Proof of Loss" text report. |
| **14** | **Named Volume Persistence** | Create a named volume (`db_data`), mount it to a container, write data, delete container, and verify data survives. | Production data persistence. | PostgreSQL / Alpine | Screenshot of data recovery in a new container. |
| **15** | **Volume Mountpoint Audit** | Inspect a named volume to find its exact physical storage path on the host filesystem. | Low-level storage inspection. | Docker CLI | Path inspection output log. |
| **16** | **Bind Mount Web Development**| Mount a local host folder into an Nginx container for instant static file editing. | Local developer experience (Hot reloading). | Nginx, HTML | Side-by-side screenshot of code edit and browser update. |
| **17** | **Read-Only Bind Mounts** | Mount a configuration folder as read-only (`:ro`) and test write restrictions. | Security hardening for configuration files. | Linux, Alpine | Error log showing write permission denied. |
| **18** | **Multi-Container Volume Sharing**| Attach the exact same named volume to two different containers simultaneously. | Shared storage patterns. | Alpine | Read/write sync test log between containers. |
| **19** | **Database Volume Backup** | Spin up a Postgres database with a named volume and create a manual `.sql` backup archive. | Disaster recovery and backup strategies. | PostgreSQL | Backup `.sql` file on the host machine. |
| **20** | **Volume Pruning Automation** | Write a cleanup script to safely purge all unused, dangling Docker volumes. | Storage hygiene and cost optimization. | Bash, Docker CLI | Executable `.sh` script file. |
| **21** | **Tmpfs Mount Security** | Mount sensitive temporary data into memory using `--tmpfs` storage. | In-memory ephemeral security. | Alpine | `df -h` showing tmpfs mount. |
| **22** | **Named vs Bind Comparison** | Create a structured Markdown comparison table detailing use cases for Named Volumes vs. Bind Mounts. | Architecture decision-making. | Markdown | Comparison table document. |
| **23** | **Orphaned Volume Hunter** | Identify and list all named volumes that are no longer attached to any active or stopped containers. | Resource auditing. | Docker CLI | Audit report output. |
| **24** | **Volume Migration Exercise** | Export data from an old named volume and import it into a newly created volume. | State migration procedures. | Docker CLI | Migration log verification. |
| **25** | **Capstone: Networking & Storage** | A comprehensive repository combining custom networks, DNS communication, named volumes, and bind mounts. | **Resume Portfolio Artifact.** | All Stacks | Professional GitHub Repository. |

---

### 🚀 LinkedIn/GitHub Details for Session 3

**GitHub Repo Structure:**
```text
docker-networking-volumes-portfolio/
├── README.md
├── 01-default-bridge-audit/
├── ...
├── 14-named-volume-persistence/
└── 25-capstone-storage-network/
```

**LinkedIn Post Template:**
> 🌐 **Session 3 Completed: Docker Networking & Data Persistence!**
> 
> Containers are ephemeral by design—today, I mastered how to keep data alive and connect microservices securely!
> 
> **Key Achievements:**
> 🌉 Configured custom bridge networks with container DNS name resolution.
> 💾 Implemented Named Volumes for robust production data persistence.
> 💻 Used Bind Mounts for seamless local development and hot-reloading.
> 
> 🍌 *[Insert Screenshot: Terminal showing successful container-to-container DNS ping and volume persistence]*
> 
> Check out my configuration labs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 4: Docker Compose & AWS ECR! 🚀
> 
> #DevOps #Docker #Networking #DataPersistence #CloudNative #TechPortfolio

***

**Please reply "CONTINUE" to receive Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment.**
# Part C: 25+ Q&A, LinkedIn Templates, GitHub Snippet, and Assessment (Session 3)

This final part of **Session 3** covers interview-level technical questions regarding Docker networking drivers, DNS resolution, named volumes, bind mounts, and storage troubleshooting, along with templates for your portfolio documentation.

---

### 7. 25+ Q&A (Interview & Troubleshooting Edition: Networking & Volumes)

#### **Category 1: Docker Networking Drivers & Architecture**
1. **Q: What are the primary default network drivers in Docker?**
   - **A:** `bridge` (default isolated network for containers), `host` (removes network isolation between container and host), and `none` (completely isolates the container from all networks).
2. **Q: What is the main limitation of the default `bridge` network?**
   - **A:** Containers running on the default bridge network **cannot** resolve each other by container name (automatic DNS resolution is disabled); they must communicate strictly via IP addresses.
3. **Q: Why should you use user-defined bridge networks in production?**
   - **A:** User-defined networks provide automatic built-in container-to-container DNS resolution (service discovery) by container name, superior isolation, and customizable subnet configurations.
4. **Q: What does the `host` network driver do?**
   - **A:** It attaches the container directly to the host machine's network stack. The container shares the host's IP address and port space without any network translation or port mapping (`-p`).
5. **Q: How does the `none` network driver work?**
   - **A:** It creates a container with only a loopback interface (`lo`), completely isolating it from external networks and other containers.

#### **Category 2: Container DNS & Communication**
6. **Q: How does Docker handle container name resolution on custom networks?**
   - **A:** Docker runs an internal embedded DNS server that automatically registers container names and maps them to their respective internal IP addresses within custom user-defined networks.
7. **Q: How do you verify network connectivity between two running containers?**
   - **A:** You can use `docker exec -it <container_name> ping <target_container>` or use network utility tools like `nc` (netcat) or `curl`.
8. **Q: Can a container be attached to multiple networks simultaneously?**
   - **A:** Yes. Using `docker network connect <network> <container>`, a single container can bridge multiple networks (e.g., acting as a proxy between a public network and a private backend network).
9. **Q: What command lists all active Docker networks on your host?**
   - **A:** `docker network ls`
10. **Q: How do you remove all unused, dangling custom networks?**
    - **A:** `docker network prune`

#### **Category 3: Data Persistence (Volumes vs. Bind Mounts)**
11. **Q: What is the difference between a Named Volume and a Bind Mount?**
    - **A:** **Named Volumes** are managed entirely by Docker and stored in a dedicated directory on the host (`/var/lib/docker/volumes/`), making them ideal for production. **Bind Mounts** map a specific, arbitrary file or directory from the host machine directly into the container.
12. **Q: Why is container storage ephemeral by default?**
    - **A:** Any data written inside a standard container writable layer is tightly coupled to the container's lifecycle. When the container is deleted (`docker rm`), that storage layer is permanently wiped out.
13. **Q: Where are named volumes physically stored on a Linux host machine?**
    - **A:** Typically under `/var/lib/docker/volumes/<volume_name>/_data`.
14. **Q: What does the `:ro` flag mean when mounting a volume or bind mount?**
    - **A:** It mounts the storage in **Read-Only** mode, preventing the container from modifying or writing files to that directory.
15. **Q: How do you create a named volume independently before attaching it to a container?**
    - **A:** Using `docker volume create <volume_name>`.

#### **Category 4: Troubleshooting & Scenarios**
16. **Q: You start two containers on different custom networks, and they cannot communicate. Why?**
    - **A:** Containers on separate user-defined networks are isolated from each other. They must be on the same network or connected via a shared multi-network gateway to communicate.
17. **Q: A database container crashed, and all data was lost. What likely went wrong?**
    - **A:** The database data directory was not mapped to a persistent Named Volume, meaning data was written to the ephemeral container file system and destroyed upon container termination.
18. **Q: You get a permission denied error when using a bind mount on Linux. What is the cause?**
    - **A:** Host file permissions or SELinux/AppArmor security policies may prevent the container user (especially non-root users) from reading or writing to the specified host directory.
19. **Q: How do you inspect the physical mount path of a named volume?**
    - **A:** `docker volume inspect <volume_name>`
20. **Q: How do you safely clean up all unattached volumes without deleting active ones?**
    - **A:** `docker volume prune`
21. **Q: What is a `tmpfs` mount, and when would you use it?**
    - **A:** A `tmpfs` mount stores files entirely in the host's system memory (RAM) rather than disk storage. It is used for high-security, ultra-fast temporary data that should never persist to disk.
22. **Q: How do you check which ports are currently mapped between a container and the host?**
    - **A:** `docker port <container_name>`
23. **Q: Can you mount a volume into a container that is already running?**
    - **A:** No. Volumes and port bindings must be declared when the container is created using `docker run` or `docker create`.
24. **Q: What command inspects the networking configuration details of a specific container in JSON format?**
    - **A:** `docker inspect <container_name>` (specifically inspecting the `NetworkSettings` block).
25. **Q: How do you delete a named volume that is currently attached to a stopped container?**
    - **A:** You must first remove the stopped container (`docker rm <container>`), or force-remove the volume using `docker volume rm -f <volume_name>`.

---

### 8. LinkedIn Posting Template (Session 3 Completion)
> 🌐 **Docker Mastery Journey — Session 3 Completed!**
> 
> Containers are ephemeral by design—today, I mastered how to keep data alive and connect microservices securely!
> 
> **Key Achievements:**
> 🌉 Configured custom user-defined bridge networks with automatic container DNS name resolution.
> 💾 Implemented Named Volumes for robust, production-grade database data persistence.
> 💻 Used Bind Mounts and read-only storage flags for seamless local development and security hardening.
> 
> 🍌 *[Insert Screenshot: Terminal output showing successful inter-container DNS ping and persistent volume recovery]*
> 
> Check out my networking and storage labs on GitHub: 
> 🔗 [Insert GitHub Repository Link]
> 
> Onward to Session 4: Docker Compose & AWS ECR! 🚀
> 
> #DevOps #Docker #Networking #DataPersistence #CloudNative #TechPortfolio

---

### 9. GitHub Documentation Snippet
*Copy this section into your `docker-networking-volumes-portfolio` repository README.*

```markdown
# Docker Networking & Volumes Lab

## 📌 Overview
This repository contains my hands-on configuration labs, networking isolation tests, and data persistence solutions for **Session 3**.

## 🛠️ Key Engineering Practices Demonstrated
- **Custom Bridge Networks:** Setting up isolated networks with built-in container DNS resolution.
- **Data Persistence:** Using Named Volumes to survive container lifecycles.
- **Local Development:** Utilizing Bind Mounts for hot-reloading code.
- **Security Hardening:** Implementing read-only mounts (`:ro`) and air-gapped network sandboxing.

## 🚀 Key Commands Reference
| Task | Command |
|------|---------|
| Create Custom Network | `docker network create --driver bridge my-net` |
| Create Named Volume | `docker volume create app_data` |
| Run with Volume Mount | `docker run -v app_data:/data -d nginx` |
| Inspect Network DNS | `docker network inspect my-net` |

## 📂 Repository Structure
- `/01-default-bridge-audit`: Default bridge testing.
- `/14-named-volume-persistence`: Database volume storage recovery.
- `/16-bind-mount-dev`: Local hot-reload configuration.
```

---

### 10. Assessment and Rubric
*For Instructors or Self-Evaluation*

| Criteria | Needs Improvement (1) | Meets Expectations (3) | Exceeds Expectations (5) |
|----------|-----------------------|------------------------|--------------------------|
| **Networking Architecture** | Uses default bridge only; struggles with container-to-container DNS. | Creates custom bridge networks and verifies basic DNS resolution. | Implements multi-network routing, proxy patterns, and strict isolation boundaries. |
| **Data Persistence** | Relies on ephemeral container storage; loses data on restarts. | Correctly uses Named Volumes for basic state retention. | Implements backup sidecars, read-only volume hardening, and disaster recovery workflows. |
| **Hands-On Completion** | Completed < 10 Killercoda tasks. | Completed 20+ Killercoda tasks. | Completed all 25+ tasks with automated logs. |
| **GitHub Portfolio** | Missing code samples or unstructured repo. | Well-structured repo with clean README files. | Comprehensive portfolio featuring troubleshooting reports and clear directory setups. |

**Total Score: /20**

***

**SESSION 3 COMPLETE.**

Here are the reference solutions, implementation steps, and command snippets for **all 25 mini-projects** from Session 3 (Docker Networking and Volumes). You can use these keys to grade student submissions or share them as reference implementations.

---

### Project 1: Default Bridge Audit
* **Objective:** Run two containers on the default bridge and test IP-based communication vs name resolution failure.
* **Solution / Steps:**
  1. Run two containers on the default bridge:
     ```bash
     docker run -d --name c1 alpine sleep 3600
     docker run -d --name c2 alpine sleep 3600
     ```
  2. Attempt to ping by name (will fail):
     ```bash
     docker exec -it c1 ping -c 1 c2
     ```
  3. Inspect c2's IP address and ping by IP (will succeed):
     ```bash
     IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' c2)
     docker exec -it c1 ping -c 1 $IP
     ```
  4. Cleanup: `docker rm -f c1 c2`

---

### Project 2: Custom Bridge Creation
* **Objective:** Create a custom user-defined bridge network named `app-net`.
* **Solution / Steps:**
  1. Create the network:
     ```bash
     docker network create --driver bridge app-net
     ```
  2. Verify:
     ```bash
     docker network ls | grep app-net
     ```

---

### Project 3: Container DNS Resolution
* **Objective:** Spin up two containers on `app-net` and prove name-based resolution works.
* **Solution / Steps:**
  1. Run containers on the custom network:
     ```bash
     docker run -d --name server-app --network app-net nginx
     docker run -d --name client-app --network app-net alpine sleep 3600
     ```
  2. Test DNS resolution:
     ```bash
     docker exec -it client-app nslookup server-app
     ```

---

### Project 4: Two-Tier Web-DB Network
* **Objective:** Deploy an Nginx container and a Redis container on a shared custom network.
* **Solution / Steps:**
  1. Create network: `docker network create two-tier-net`
  2. Run web and cache containers:
     ```bash
     docker run -d --name web-tier --network two-tier-net nginx
     docker run -d --name cache-tier --network two-tier-net redis
     ```
  3. Verify connectivity: `docker exec -it web-tier nc -zv cache-tier 6379`

---

### Project 5: Network Isolation Test
* **Objective:** Prove containers on separate custom networks cannot communicate.
* **Solution / Steps:**
  1. Create two isolated networks:
     ```bash
     docker network create net-a
     docker network create net-b
     ```
  2. Run a container in each:
     ```bash
     docker run -d --name container-a --network net-a alpine sleep 3600
     docker run -d --name container-b --network net-b alpine sleep 3600
     ```
  3. Attempt communication (fails): `docker exec -it container-a ping -c 1 container-b`

---

### Project 6: Multi-Network Attachment
* **Objective:** Connect a single container to both a public network and a private backend network.
* **Solution / Steps:**
  1. Create networks: `docker network create public-net` && `docker network create private-net`
  2. Run container on public net: `docker run -d --name proxy --network public-net nginx`
  3. Attach to private net: `docker network connect private-net proxy`
  4. Verify: `docker inspect proxy` (check networks list).

---

### Project 7: Host Network Performance
* **Objective:** Run an Nginx container using `--network host`.
* **Solution / Steps:**
  1. Run container: `docker run -d --name host-nginx --network host nginx`
  2. Verify access directly on localhost without port mapping: `curl localhost`
  3. Cleanup: `docker rm -f host-nginx`

---

### Project 8: None Network Sandbox
* **Objective:** Deploy a container with `--network none` for complete isolation.
* **Solution / Steps:**
  1. Run container: `docker run -dit --name air-gapped --network none alpine`
  2. Verify interfaces: `docker exec -it air-gapped ip addr` (only loopback `lo` is present).
  3. Cleanup: `docker rm -f air-gapped`

---

### Project 9: Container IP Inspection
* **Objective:** Extract a container's IP address automatically via script.
* **Solution / Steps:**
  1. Run a container: `docker run -d --name test-ip alpine sleep 3600`
  2. Extract IP:
     ```bash
     docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' test-ip
     ```

---

### Project 10: Custom Subnet Configuration
* **Objective:** Create a custom bridge network with a specific subnet range.
* **Solution / Steps:**
  1. Create network with subnet:
     ```bash
     docker network create --subnet=192.168.100.0/24 custom-subnet-net
     ```
  2. Verify: `docker network inspect custom-subnet-net`

---

### Project 11: Port Forwarding Mapping
* **Objective:** Map host port `9000` to container port `80`.
* **Solution / Steps:**
  1. Run container: `docker run -d --name port-map-test -p 9000:80 nginx`
  2. Test via curl: `curl -I http://localhost:9000`
  3. Cleanup: `docker rm -f port-map-test`

---

### Project 12: Network Troubleshooting Lab
* **Objective:** Document a network misconfiguration error and fix.
* **Solution / Steps:**
  1. Simulate common error: Trying to link or ping containers across isolated user-defined networks. Write a short Markdown report explaining why explicit network connection (`docker network connect`) is required.

---

### Project 13: Ephemeral Data Loss Proof
* **Objective:** Prove data written inside a container is lost when the container is deleted.
* **Solution / Steps:**
  1. Run container and write a file:
     ```bash
     docker run --name ephemeral-box alpine sh -c "echo 'secret' > /data.txt"
     ```
  2. Remove container: `docker rm ephemeral-box`
  3. Recreate and check: The file is gone because it was in the ephemeral container write layer.

---

### Project 14: Named Volume Persistence
* **Objective:** Verify data survives container deletion using named volumes.
* **Solution / Steps:**
  1. Create volume and run container:
     ```bash
     docker volume create my-vol
     docker run -d --name vol-container -v my-vol:/app-data alpine sleep 3600
     ```
  2. Write data: `docker exec -it vol-container sh -c "echo 'persistent data' > /app-data/note.txt"`
  3. Remove container: `docker rm -f vol-container`
  4. Spin up a new container using the same volume to prove data survived:
     ```bash
     docker run --rm -v my-vol:/app-data alpine cat /app-data/note.txt
     ```

---

### Project 15: Volume Mountpoint Audit
* **Objective:** Inspect a named volume to find its physical host path.
* **Solution / Steps:**
  1. Create volume: `docker volume create audit-vol`
  2. Inspect mountpoint:
     ```bash
     docker volume inspect audit-vol --format='{{.Mountpoint}}'
     ```

---

### Project 16: Bind Mount Web Development
* **Objective:** Mount a local host folder into an Nginx container for hot-reloading.
* **Solution / Steps:**
  1. Create local folder and file:
     ```bash
     mkdir -p /tmp/my-web && echo "<h1>Original</h1>" > /tmp/my-web/index.html
     ```
  2. Run Nginx with bind mount:
     ```bash
     docker run -d --name bind-web -v /tmp/my-web:/usr/share/nginx/html -p 8080:80 nginx
     ```
  3. Modify local file and verify browser updates instantly.

---

### Project 17: Read-Only Bind Mounts
* **Objective:** Mount a configuration folder as read-only (`:ro`).
* **Solution / Steps:**
  1. Run container with read-only flag:
     ```bash
     docker run -d --name ro-container -v /tmp/my-web:/usr/share/nginx/html:ro nginx
     ```
  2. Attempt to write a file inside the mount (will fail):
     ```bash
     docker exec -it ro-container touch /usr/share/nginx/html/hack.txt # Permission denied
     ```

---

### Project 18: Multi-Container Volume Sharing
* **Objective:** Attach the same named volume to two containers simultaneously.
* **Solution / Steps:**
  1. Create volume: `docker volume create shared-vol`
  2. Run two containers sharing it:
     ```bash
     docker run -d --name writer-box -v shared-vol:/data alpine sleep 3600
     docker run -d --name reader-box -v shared-vol:/data alpine sleep 3600
     ```
  3. Write from writer-box, read from reader-box to verify synchronization.

---

### Project 19: Database Volume Backup
* **Objective:** Spin up Postgres with a named volume and backup database state.
* **Solution / Steps:**
  1. Run Postgres with volume:
     ```bash
     docker volume create pg-data
     docker run -d --name pg-db -e POSTGRES_PASSWORD=pass -v pg-data:/var/lib/postgresql/data postgres:alpine
     ```
  2. Perform backup via `pg_dump` or snapshot the volume directory from the host mountpoint.

---

### Project 20: Volume Pruning Automation
* **Objective:** Write a cleanup script to safely purge unused volumes.
* **Solution / Steps:**
  1. Create `clean-volumes.sh`:
     ```bash
     #!/bin/bash
     echo "Pruning unused Docker volumes..."
     docker volume prune -f
     echo "Cleanup complete!"
     ```
  2. Make executable: `chmod +x clean-volumes.sh`

---

### Project 21: Tmpfs Mount Security
* **Objective:** Mount sensitive temporary data into system RAM using `--tmpfs`.
* **Solution / Steps:**
  1. Run container with tmpfs:
     ```bash
     docker run --rm --tmpfs /app/secure-cache:rw,size=64m alpine df -h
     ```
  2. Verify storage is mounted in memory.

---

### Project 22: Named vs Bind Comparison
* **Objective:** Create a Markdown decision matrix comparing Named Volumes vs Bind Mounts.
* **Solution / Steps:**
  * Draft a Markdown table outlining:
    - **Named Volumes:** Managed by Docker, portable, best for production data.
    - **Bind Mounts:** Managed by host file path, dependent on host OS, best for local dev hot-reloading.

---

### Project 23: Orphaned Volume Hunter
* **Objective:** List all named volumes not attached to any container.
* **Solution / Steps:**
  1. List dangling volumes:
     ```bash
     docker volume ls -f dangling=true
     ```

---

### Project 24: Volume Migration Exercise
* **Objective:** Migrate data between two named volumes.
* **Solution / Steps:**
  1. Spin up a temporary helper container mounting both old and new volumes, then use `cp` or `tar` to copy data across:
     ```bash
     docker run --rm -v old-vol:/old -v new-vol:/new alpine sh -c "cp -av /old/. /new/"
     ```

---

### Project 25: Capstone - Networking & Storage
* **Objective:** Combine custom networks, DNS communication, named volumes, and bind mounts into a unified GitHub repository.
* **Solution / Steps:**
  1. Create structured repo layout containing compose examples and architecture notes demonstrating multi-container networking with persistent storage mounts. Push to GitHub.

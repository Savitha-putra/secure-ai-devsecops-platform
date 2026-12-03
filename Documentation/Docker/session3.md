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

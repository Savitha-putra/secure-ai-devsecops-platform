```markdown
# Setting Up Java 17 & Connecting Jenkins Inbound Agent (`agent-2`) on Ubuntu WSL2

This guide documents how to resolve a missing Java runtime (`Command 'java' not found`), handle an active `apt-get` lock error, configure the agent working directory, and connect a WebSocket Jenkins inbound agent (`agent-2`) to a local Jenkins controller (`jenkins/jenkins:lts-jdk17`).

## Prerequisites
* Running Jenkins controller accessible at `http://localhost:8080/` (running JDK 17)
* Ubuntu WSL2 terminal (`dheeraj@Dheeraj-pc-best`)
* Node `agent-2` pre-created in Jenkins under **Manage Jenkins** $\rightarrow$ **Nodes**

---

## Troubleshooting & Resolution Steps

### 1. Resolve `apt-get` Lock Contention
When attempting to update packages and install OpenJDK, an active background `apt-get` process held the package lock:

```text
E: Could not get lock /var/lib/apt/lists/lock. It is held by process 1513 (apt-get)
E: Unable to lock directory /var/lib/apt/lists/

```

Check whether the locking process is still actively running before taking action:

```bash
ps -fp 1513

```

* **If active:** Wait 30–60 seconds for the background update to finish naturally.
* **If hung:** Terminate the stuck process and repair `dpkg` (never delete lock files manually):
```bash
sudo kill -9 1513
sudo dpkg --configure -a

```



---

### 2. Install OpenJDK 17

Install `openjdk-17-jre-headless` to match the `jenkins/jenkins:lts-jdk17` controller runtime:

```bash
sudo apt update && sudo apt install -y openjdk-17-jre-headless

```

Verify the Java installation:

```bash
java -version

```

Expected output:

```text
openjdk version "17.0.x"

```

---

### 3. Prepare the Agent Working Directory

Create `/home/jenkins/agent` and assign ownership to the current user (`dheeraj`) so `agent.jar` can write logs, remoting caches, and build workspaces without permission errors:

```bash
sudo mkdir -p /home/jenkins/agent && sudo chown -R $USER:$USER /home/jenkins/agent

```

Verify ownership:

```bash
ls -ld /home/jenkins/agent

```

---

### 4. Download `agent.jar` and Connect `agent-2`

Navigate into the working directory, download `agent.jar` from the Jenkins controller, and launch the WebSocket inbound agent (replace `<AGENT_SECRET>` with the node secret from Jenkins):

```bash
cd /home/jenkins/agent
curl -sO http://localhost:8080/jnlpJars/agent.jar
java -jar agent.jar \
  -url http://localhost:8080/ \
  -secret <AGENT_SECRET> \
  -name "agent-2" \
  -webSocket \
  -workDir "/home/jenkins/agent"

```

---

## Verification

1. Confirm the terminal logs output:
```text
INFO: Connected

```


2. Open `http://localhost:8080/computer/` in the browser and verify that **agent-2** appears as **Online** and ready to accept pipeline builds.

> **Security Note:** Always redact the `-secret` token before pushing agent connection commands or logs to a public GitHub repository.


my output
```
sudo apt update && sudo apt install -y openjdk-17-jre-headless
sudo mkdir -p /home/jenkins/agent && sudo chown -R $USER:$USER /home/jenkins/agent
cd /home/jenkins/agent
curl -sO http://localhost:8080/jnlpJars/agent.jar
java -jar agent.jar -url http://localhost:8080/ -secret 1145f0ad93ed536e3fe3c69ad036294ddf6ec2f68faba1b4e889ddd582a41acf -name "agent-2" -webSocket -workDir "/home/jenkins/agent"
```

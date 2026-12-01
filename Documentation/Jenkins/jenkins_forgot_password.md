```markdown
# Resetting a Forgotten Jenkins Admin Password in Docker

This guide documents how to recover access to a local Jenkins controller (`jenkins/jenkins:lts-jdk17`) running inside Docker (`jenkins-controller`) when the administrator password is forgotten.

## Prerequisites
* Docker Desktop / Docker Engine running locally
* Terminal access (`Ubuntu WSL2`, `PowerShell`, or `Git Bash`)
* Running Jenkins container (`jenkins-controller` mapped on port `8080`)

---

## Step-by-Step Recovery Procedure

### 1. Verify the Running Container
Confirm the container name/ID and status:

```bash
docker ps

```

Example output:

```text
CONTAINER ID   IMAGE                       COMMAND                  STATUS         PORTS                                         NAMES
cf5108c2f9b1   jenkins/jenkins:lts-jdk17   "/usr/bin/tini -- /u…"   Up 5 seconds   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp   jenkins-controller

```

### 2. Check for `initialAdminPassword` (Fresh Setup Only)

If initial setup was never completed, retrieve the auto-generated setup password:

```bash
docker exec jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword

```

* **If a 32-character string is returned:** Paste it at `http://localhost:8080` to unlock Jenkins and create an admin user.
* **If `No such file or directory` is returned:** An admin user already exists; proceed to **Step 3**.

### 3. Temporarily Disable Security in `config.xml`

Update `<useSecurity>true</useSecurity>` to `<useSecurity>false</useSecurity>` inside `/var/jenkins_home/config.xml`:

```bash
docker exec -u root jenkins-controller sed -i 's/<useSecurity>true<\/useSecurity>/<useSecurity>false<\/useSecurity>/g' /var/jenkins_home/config.xml

```

Verify the change:

```bash
docker exec jenkins-controller grep useSecurity /var/jenkins_home/config.xml

```

Expected output:

```xml
<useSecurity>false</useSecurity>

```

### 4. Restart the Jenkins Controller

Restart the container so Jenkins loads the updated configuration:

```bash
docker restart jenkins-controller

```

Wait ~20 seconds and navigate to `http://localhost:8080`. The Jenkins Dashboard will open without requiring login credentials.

### 5. Re-Enable Security and Update the Password

1. Navigate to **Manage Jenkins** $\rightarrow$ **Security**.
2. Under **Authentication**, select **Jenkins’ own user database** (keep *Allow users to sign up* unchecked).
3. Under **Authorization**, select **Logged-in users can do anything** and uncheck *Allow anonymous read access*.
4. Click **Save**.
5. Navigate to **Manage Jenkins** $\rightarrow$ **Users** $\rightarrow$ select your admin user.
6. Under the **Password** section, enter and confirm the new password, then click **Save**.

---

## Verification

1. Log out of Jenkins (or open an incognito browser window).
2. Open `http://localhost:8080` and log in using your username and the newly configured password.

> **Security Note:** Always re-enable `useSecurity` immediately after resetting the password so unauthenticated users cannot access the Jenkins controller.

```

```

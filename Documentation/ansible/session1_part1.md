Assistant: # Training Plan (6 Hours)

| Session | Part A (30 min) | Part B (30 min) | Part C (30 min) | Part D (30 min) |
|---|---|---|---|---|
| **1: Foundations** | Configuration management overview | Introduction to Ansible and architecture | Installation and configuration | Static inventory and ad-hoc commands |
| **2: Playbooks** | YAML and first playbook | Variables and facts | Loops and conditionals | Handlers and idempotency |
| **3: Real-world Ansible** | AWS dynamic inventory | Roles | Galaxy and Vault | Ansible vs Terraform, final project |

Below is **Session 1, Part A**. Use the copy button on the block and paste it into a file such as `session-1/part-a.md`.

````markdown
# Session 1 - Part A: Overview of Configuration Management

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Basic Linux commands

## Learning Objectives

By the end of this part, you will be able to:

- Explain configuration management in simple words
- Describe the problems with manual server setup
- Define configuration drift, desired state, and idempotency
- Compare push and pull models
- Explain where Ansible fits in DevOps

## Suggested Timing

| Topic | Time |
|---|---|
| The problem with manual setup | 5 min |
| What is configuration management? | 5 min |
| Key concepts | 8 min |
| Push vs pull, and tools | 5 min |
| Hands-on demo | 5 min |
| Recap and quiz | 2 min |

---

## 1. The Problem: Manual Server Setup

Imagine your manager says:

> "Install Nginx on this server, start it, and deploy our web page."

You log in and run:

```bash
ssh ubuntu@server1
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
echo "Welcome" | sudo tee /var/www/html/index.html
```

This is easy for one server. **Now do it for 100 servers.**

### What goes wrong?

| Problem | Example |
|---|---|
| **Slow** | You repeat the same commands 100 times |
| **Human error** | You forget to start Nginx on server 47 |
| **Inconsistency** | Some servers have different versions |
| **No history** | Nobody knows who changed what, or why |
| **Hard to recover** | A server crashes and nobody remembers its setup |

### The "It works on my server" problem

```text
Development : Python 3.12, port 8080, debug ON
Testing     : Python 3.10, port 8080, debug ON
Production  : Python 3.8,  port 80,   debug OFF
```

The code is the same, but the environments differ, so the application may
work in one place and fail in another.

---

## 2. What Is Configuration Management?

> **Configuration management is the practice of defining, applying, and
> maintaining the setup of systems in a consistent and repeatable way.**

In simple words: **write down how a server should look, and let a tool make it so.**

### Real-life analogy: a restaurant chain

A burger chain makes the same burger in every branch because each branch
follows the same recipe.

| Restaurant | Configuration management |
|---|---|
| Recipe | Configuration code |
| Kitchen branches | Servers |
| Chef following the recipe | Automation tool |
| Same burger everywhere | Consistent servers |

### What can we manage?

- **Packages:** install, update, or remove software
- **Services:** start, stop, restart, or enable at boot
- **Files:** copy configuration files and set permissions
- **Users and groups:** create accounts and manage access
- **Security settings:** firewall rules and SSH settings
- **Applications:** deploy code and settings

---

## 3. Key Concepts

### 3.1 Desired state

The desired state is **how you want the system to look**.

```text
Current state              Desired state
-------------              -------------
Nginx not installed  --->  Nginx installed
Service stopped      --->  Service running
```

The tool compares the two and makes the changes needed.

### 3.2 Configuration drift

Drift happens when a server **slowly moves away from its expected setup**,
often because of manual changes.

```text
Day 1  : Server A = Server B = Server C
Day 30 : Someone manually edits Server B
Day 60 : Server B behaves differently, and nobody knows why
```

**Analogy:** You tidy your room on Sunday. By Friday it is messy. Running
your automation again is like tidying it back to the agreed layout.

> **Note:** A tool corrects only the settings it manages, and only when it runs.

### 3.3 Idempotency

> **An operation is idempotent if running it many times leaves the system in
> the same final state as running it once.**

**Analogy:** Pressing a lift button five times still calls the lift only once.

| Action | Idempotent? | Reason |
|---|---|---|
| `mkdir /tmp/app` | No | Second run gives an error |
| `mkdir -p /tmp/app` | Yes | Directory simply exists |
| `echo "hi" >> file` | No | Adds a new line every time |
| `echo "hi" > file` | Yes | File content ends up the same |

### 3.4 Imperative vs declarative

| Style | Meaning | Taxi analogy |
|---|---|---|
| **Imperative** | Describe **how**, step by step | "Turn left, then go 2 km" |
| **Declarative** | Describe **what** you want | "Take me to the airport" |

**Imperative (shell):**

```bash
sudo apt install -y nginx
sudo systemctl start nginx
```

**Declarative style (Ansible):**

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Ensure Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
```

Do not worry about the syntax yet. Notice the words `present` and `started`:
they describe a **state**, not an action.

> **Note:** Ansible is a mix of both styles. Many modules are declarative,
> but tasks run in the order you write them.

### 3.5 Infrastructure as Code (IaC)

IaC means managing infrastructure and configuration using **code files
instead of manual steps**. These files can be stored in Git, which gives you:

- Version history
- Team review through pull requests
- Reuse across environments
- The ability to return to an earlier version of the code

---

## 4. Provisioning vs Configuration vs Deployment

**Analogy: opening a new shop**

| Stage | Shop analogy | IT example | Common tools |
|---|---|---|---|
| **Provisioning** | Construct the building | Create an EC2 instance | Terraform, CloudFormation |
| **Configuration** | Add furniture and power | Install and configure Nginx | Ansible, Puppet, Chef |
| **Deployment** | Put products on shelves | Release the application | Jenkins, Argo CD, Ansible |

```text
Provision server  --->  Configure server  --->  Deploy application
```

Tools can overlap. For example, Ansible can also create cloud resources.

---

## 5. Push Model vs Pull Model

### Push: the central machine sends changes

```text
                  +--> Server 1
Control machine --+--> Server 2
                  +--> Server 3
```

**Analogy:** A teacher hands out homework to each student.

### Pull: servers fetch their configuration

```text
Server 1 --+
Server 2 --+--> Central server
Server 3 --+
```

**Analogy:** Students regularly check the notice board for homework.

| Feature | Push | Pull |
|---|---|---|
| Who starts it? | Control machine | Managed server |
| Agent on servers? | Often not needed | Usually needed |
| Drift correction | When you run or schedule it | At regular intervals |
| Example | Ansible (default) | Puppet, Chef |

---

## 6. Popular Tools

| Tool | Language used | Typical model | Agent needed? |
|---|---|---|---|
| **Ansible** | YAML | Push | No |
| **Puppet** | Puppet DSL | Pull | Usually |
| **Chef** | Ruby-based DSL | Pull | Usually |
| **Salt** | YAML and Jinja | Push and pull | Usually |

### Why is Ansible good for beginners?

- Uses readable YAML
- Needs no special agent on managed servers
- Uses SSH for Linux servers by default
- Has a large collection of ready-made modules

---

## 7. Hands-on Demo: See Idempotency in Action

You need only a Linux terminal. Ansible is not required yet.

### Step 1: Run a non-idempotent command

```bash
rm -f /tmp/demo.conf

echo "port=8080" >> /tmp/demo.conf
echo "port=8080" >> /tmp/demo.conf
echo "port=8080" >> /tmp/demo.conf

cat /tmp/demo.conf
```

**Output:**

```text
port=8080
port=8080
port=8080
```

The same line was added three times.

### Step 2: Create an idempotent script

```bash
cat > /tmp/setup.sh <<'EOF'
#!/bin/bash
FILE=/tmp/demo.conf
LINE="port=8080"

touch "$FILE"

if grep -qxF "$LINE" "$FILE"; then
  echo "OK: no change needed"
else
  echo "$LINE" >> "$FILE"
  echo "CHANGED: line added"
fi
EOF
```

### Step 3: Run it twice

```bash
rm -f /tmp/demo.conf
bash /tmp/setup.sh
bash /tmp/setup.sh
```

**Output:**

```text
CHANGED: line added
OK: no change needed
```

### Step 4: Create drift and fix it

```bash
echo "port=9999" > /tmp/demo.conf   # Someone makes a manual change
bash /tmp/setup.sh
cat /tmp/demo.conf
```

**Output:**

```text
CHANGED: line added
port=9999
port=8080
```

The required line is back, but the wrong line is **still there**. Our script
checks only for one line. Handling every such case in shell takes extra work,
which is one reason we use tools like Ansible.

---

## 8. Common Misunderstandings

| Myth | Fact |
|---|---|
| "It is only for large companies" | It helps even with one server |
| "Automation removes all errors" | A wrong script can spread an error quickly, so test first |
| "Shell scripts are useless now" | They are still useful for small tasks |
| "Every Ansible task is idempotent" | Not always, especially with `shell` and `command` |

---

## 9. Key Takeaways

- Manual setup is slow, error-prone, and hard to repeat
- Configuration management keeps systems consistent
- **Desired state** is how the system should look
- **Drift** is movement away from that state
- **Idempotency** means repeated runs give the same final state
- Ansible uses a push model by default and needs no special agent

---

## 10. Quick Quiz

1. What is configuration drift?
2. Is `mkdir /tmp/test` idempotent?
3. Which model does Ansible use by default?
4. Is creating an EC2 instance provisioning or configuration?

<details>
<summary>Click to see the answers</summary>

1. A system moving away from its expected configuration over time.
2. No. The second run fails because the directory exists. Use `mkdir -p`.
3. The push model.
4. Provisioning.

</details>

## 11. Interview Questions

1. What is configuration management, and why is it needed?
2. Explain idempotency with an example.
3. What is the difference between push and pull models?
4. How do provisioning and configuration management differ?
5. How does configuration management help reduce drift?

## 12. Practice Task

Write a shell script that:

1. Creates the directory `/tmp/myapp` only if it does not exist
2. Creates `/tmp/myapp/app.conf` containing `env=dev`
3. Can run three times without errors or duplicate lines

---

**Next:** Session 1 - Part B: Introduction to Ansible and Its Architecture
````

## Trainer Tips

- **Start with a question:** "How would you install Nginx on 100 servers?" Let students name the problems before you show the table.
- **Spend the most time on idempotency.** It comes up again in playbooks, handlers, and roles.
- **Run the demo live**, and ask students to predict the output before each step.
- **If you run short of time**, assign the interview questions and practice task as homework.

Reply **"next"** for **Session 1, Part B: Introduction to Ansible and Architecture**. Also, will your students use **AWS EC2, local VMs, or Docker containers** for the labs? I'll tailor the installation steps in Part C to match

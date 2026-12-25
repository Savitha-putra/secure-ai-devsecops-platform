```markdown
# Session 1 - Part B: Introduction to Ansible and Its Architecture

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 1 - Part A

## Learning Objectives

By the end of this part, you will be able to:

- Explain what Ansible is and where it is used
- Describe control nodes, managed nodes, inventories, and modules
- Explain what happens when Ansible runs a task
- Tell the difference between a module, task, play, and playbook

## Suggested Timing

| Topic | Time |
|---|---|
| What is Ansible? | 5 min |
| Architecture and components | 10 min |
| How a task runs | 5 min |
| Hands-on demo | 7 min |
| Recap and quiz | 3 min |

---

## 1. What Is Ansible?

> **Ansible is an open-source automation tool used to configure systems,
> deploy applications, and automate IT tasks.**

In simple words: **you write instructions once, and Ansible applies them to
one or many servers.**

### Quick facts

| Item | Detail |
|---|---|
| Created by | Michael DeHaan, in 2012 |
| Supported by | Red Hat (acquired Ansible in 2015) and the community |
| Written in | Mainly Python |
| Playbook language | YAML |
| Default Linux connection | SSH |

### What can it do?

| Use case | Example |
|---|---|
| Configuration management | Install and configure Nginx |
| Application deployment | Release a new app version |
| Patching | Update packages on 50 servers |
| User management | Create accounts for new employees |
| Cloud automation | Create an EC2 instance |
| Orchestration | Update the database first, then the web servers |

---

## 2. Key Features

- **Agentless:** no special Ansible software runs permanently on managed servers
- **Readable:** playbooks use YAML
- **Push-based:** the control node sends work to the servers by default
- **Idempotent modules:** many modules change only what is needed
- **Extensible:** collections add support for AWS, Docker, Kubernetes, and more

> **Important:** Agentless does not mean "no requirements". Linux managed
> nodes normally need SSH access and a supported Python version.

---

## 3. Ansible Architecture

```text
+--------------------------------------+
|             CONTROL NODE             |
|                                      |
|  Ansible Core     Inventory          |
|  Playbooks        Modules            |
|  Plugins          ansible.cfg        |
+------------------+-------------------+
                   |
                   | SSH
       +-----------+-----------+
       |           |           |
       v           v           v
  +---------+ +---------+ +---------+
  |  web1   | |  web2   | |   db1   |
  +---------+ +---------+ +---------+
             MANAGED NODES
```

### Real-life analogy: an orchestra

| Orchestra | Ansible |
|---|---|
| Conductor | Control node |
| Musicians | Managed nodes |
| List of musicians | Inventory |
| Sheet music | Playbook |
| Individual skills | Modules |

---

## 4. Main Components

### 4.1 Control node

The machine where **Ansible is installed and commands are run**.

- Can be a laptop, virtual machine, or EC2 instance
- Can run Linux or macOS
- On Windows, use **WSL**, because Windows is not natively supported as a control node

### 4.2 Managed nodes

The machines that **Ansible controls**. They are also called **hosts**.

| Type | Common connection |
|---|---|
| Linux servers | SSH |
| Windows servers | WinRM, PSRP, or SSH |
| Network devices | SSH or an API |

You do not need to install Ansible on them.

### 4.3 Inventory

A list of managed nodes, often organised into groups.

```ini
[web]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[db]
db1 ansible_host=10.0.2.10
```

**Analogy:** The inventory is your phone's contact list, and groups are like
"Family" and "Work".

### 4.4 Modules

A module is a **small program that does a specific job**.

| Module | Purpose |
|---|---|
| `ansible.builtin.ping` | Test login and usable Python |
| `ansible.builtin.apt` | Manage packages on Debian and Ubuntu |
| `ansible.builtin.dnf` | Manage packages on RHEL-family systems |
| `ansible.builtin.copy` | Copy files to servers |
| `ansible.builtin.service` | Manage services |
| `ansible.builtin.user` | Manage user accounts |

> **Note:** Ansible's `ping` is not a network (ICMP) ping. It checks that
> Ansible can connect and run Python on the host.

**What does `ansible.builtin.copy` mean?**

```text
ansible . builtin . copy
   |         |       |
namespace collection module
```

This is called a **Fully Qualified Collection Name (FQCN)**. It makes clear
exactly which module you are using.

### 4.5 Plugins

Plugins **extend how Ansible itself works**.

| Plugin type | Purpose |
|---|---|
| Connection | Connect to hosts, for example over SSH |
| Inventory | Read hosts from sources such as AWS |
| Callback | Control how output is displayed |
| Lookup | Read data from outside sources |

**Easy difference:** modules do the work of a task, while plugins add
abilities to Ansible.

### 4.6 Collections

A **packaged set** of modules, plugins, roles, and documentation.

- `ansible.builtin`: included with Ansible Core
- `amazon.aws`: AWS content
- `community.docker`: Docker content

### 4.7 Configuration file

`ansible.cfg` stores default settings, such as the inventory location.

```ini
[defaults]
inventory = ./inventory.ini
```

---

## 5. Task, Play, and Playbook

```text
Playbook
  +-- Play (which hosts?)
        +-- Task 1 --> Module
        +-- Task 2 --> Module
```

| Term | Meaning |
|---|---|
| **Module** | The tool that does the work |
| **Task** | One call to a module, with options |
| **Play** | Connects a group of hosts to a list of tasks |
| **Playbook** | A YAML file containing one or more plays |

### Example

```yaml
---
- name: Configure web servers          # Play
  hosts: web                           # Inventory group
  become: true                         # Use elevated privileges

  tasks:
    - name: Install Nginx              # Task
      ansible.builtin.apt:             # Module
        name: nginx                    # Module options
        state: present
        update_cache: true

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

**In plain English:** "On all web servers, make sure Nginx is installed,
running, and enabled at boot."

---

## 6. What Happens When You Run a Playbook?

```text
1. Read the configuration, inventory, and playbook
                  |
2. Select the target hosts
                  |
3. Connect to the hosts over SSH
                  |
4. Send the module code and its options
                  |
5. Run the module on each host
                  |
6. Return the result as JSON
                  |
7. Clean up temporary files and show the result
```

This is the usual flow for Python modules on Linux. Some modules and actions
work differently, and some run on the control node.

### Does it run on one server at a time?

By default, Ansible works on up to **5 hosts in parallel**. This setting is
called **forks**. It normally finishes a task on all hosts in the play before
moving to the next task.

### Result words you will see

| Status | Meaning |
|---|---|
| `ok` | Task succeeded; the summary count includes changed tasks |
| `changed` | Ansible made or reported a change |
| `failed` | The task had an error |
| `skipped` | A condition was not met |
| `unreachable` | Ansible could not connect to the host |

---

## 7. Ansible Core vs the Ansible Package

| Package | What it contains |
|---|---|
| **`ansible-core`** | Command-line tools, the engine, and `ansible.builtin` |
| **`ansible`** | `ansible-core` plus many selected community collections |

**Analogy:** `ansible-core` is a phone with basic apps. `ansible` is the same
phone with many extra apps already installed.

---

## 8. Hands-on Demo: Build a Mini Module

Ansible is not required yet. This demo shows the basic idea behind a module:
**receive options, check the state, change if needed, and return JSON.**

### Step 1: Create the mini module

```bash
cat > /tmp/mini_module.py <<'EOF'
import json
import os
import sys

options = json.loads(sys.argv[1])
path = options["path"]

if os.path.isdir(path):
    changed = False
else:
    os.makedirs(path)
    changed = True

print(json.dumps({"changed": changed, "path": path}))
EOF
```

### Step 2: Run it twice

```bash
rm -rf /tmp/ansible-demo
python3 /tmp/mini_module.py '{"path": "/tmp/ansible-demo"}'
python3 /tmp/mini_module.py '{"path": "/tmp/ansible-demo"}'
```

**Output:**

```text
{"changed": true, "path": "/tmp/ansible-demo"}
{"changed": false, "path": "/tmp/ansible-demo"}
```

### What did we learn?

| Demo | Real Ansible |
|---|---|
| Python script | Module |
| `path` | Module option |
| Directory check | Compare the current and desired state |
| JSON output | Task result |
| Second run is `false` | Idempotency |

The real Ansible equivalent is:

```yaml
- name: Ensure the demo directory exists
  ansible.builtin.file:
    path: /tmp/ansible-demo
    state: directory
```

---

## 9. Common Misunderstandings

| Myth | Fact |
|---|---|
| "Install Ansible on every server" | Install it only on the control node |
| "Agentless means no requirements" | Linux hosts usually need SSH and Python |
| "Ansible works only with Linux" | It can also manage Windows, network devices, and cloud services |
| "A module and a playbook are the same" | A playbook contains tasks, and tasks call modules |

---

## 10. Key Takeaways

- The **control node** runs Ansible
- **Managed nodes** are the systems being controlled
- The **inventory** lists those systems
- **Modules** perform the work
- **Playbooks** describe which tasks run on which hosts
- Ansible normally connects to Linux servers using SSH

---

## 11. Quick Quiz

1. Where do we install Ansible?
2. What does agentless mean?
3. Which component lists the servers?
4. What is the difference between a task and a module?
5. Does `ansible.builtin.ping` send an ICMP ping?

<details>
<summary>Click to see the answers</summary>

1. On the control node.
2. No special Ansible agent needs to run on managed nodes.
3. The inventory.
4. A module does the work. A task calls a module with specific options.
5. No. It checks the Ansible connection and Python on the host.

</details>

## 12. Interview Questions

1. Explain the Ansible architecture.
2. Why is Ansible called agentless?
3. What is the difference between modules and plugins?
4. What happens internally when a playbook runs?
5. What are forks in Ansible?
6. How does `ansible-core` differ from the `ansible` package?

## 13. Practice Task

1. Draw the Ansible architecture with one control node and three managed nodes
2. Label the inventory, playbook, modules, and SSH connection
3. Write an inventory with two web servers and one database server
4. Explain the example playbook to a classmate in your own words

---

**Next:** Session 1 - Part C: Installing and Configuring Ansible Core

## Trainer Tips

- **Act out the architecture:** one student is the control node, three are managed nodes, and a sheet of paper is the inventory. Pass out "tasks" and have each student reply `ok` or `changed`.
- **Draw the diagram live** instead of showing it complete, adding one component at a time.
- **Don't teach YAML syntax yet.** Focus on reading the playbook in plain English, as Session 2 covers the syntax.
- **If you run short of time**, skip plugins and collections, which return in Session 3.

Reply **"next"** for **Session 1, Part C: Installation and Configuration**. I'll use **Ubuntu EC2 instances** (one control node and two managed nodes) because your course includes AWS dynamic inventory. If you prefer local VMs or Docker, just tell me

```

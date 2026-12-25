Assistant: Below is **Session 1, Part D**, the final part of Session 1. Save it as `session-1/part-d.md`.

````markdown
# Session 1 - Part D: Static Inventories and Ad-hoc Commands

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Working lab from Part C

## Learning Objectives

By the end of this part, you will be able to:

- Write static inventories in INI and YAML formats
- Organise hosts using groups and variables
- Target specific hosts using patterns
- Run ad-hoc commands for everyday tasks
- Deploy a web page without writing a playbook

## Suggested Timing

| Topic | Time |
|---|---|
| Static inventories | 8 min |
| Host patterns | 3 min |
| Ad-hoc commands | 7 min |
| Hands-on lab | 9 min |
| Recap and quiz | 3 min |

---

## 1. What Is a Static Inventory?

> **A static inventory is a file in which you list your servers by hand.**

| Type | Analogy | Best for |
|---|---|---|
| **Static** | A handwritten guest list | Servers that rarely change |
| **Dynamic** | A live online guest list | Cloud servers that change often |

We will cover AWS dynamic inventory in Session 3.

---

## 2. Inventory Formats

### INI format

```ini
[web]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[db]
db1 ansible_host=10.0.2.10
```

### The same inventory in YAML

```yaml
all:
  children:
    web:
      hosts:
        web1:
          ansible_host: 10.0.1.10
        web2:
          ansible_host: 10.0.1.11
    db:
      hosts:
        db1:
          ansible_host: 10.0.2.10
```

INI is shorter for small labs. YAML is clearer for nested data.

### Default groups

| Group | Contains |
|---|---|
| `all` | Every host |
| `ungrouped` | Hosts that belong to no other group |

### Groups inside groups

```ini
[production:children]
web
db
```

Now `production` includes every host in `web` and `db`.

### Host ranges

```ini
[web]
web[01:50].example.com
```

This represents 50 servers, from `web01` to `web50`.

---

## 3. Inventory Variables

```ini
[web]
web1 ansible_host=10.0.1.10 http_port=8080
web2 ansible_host=10.0.1.11

[web:vars]
http_port=80
```

| Host | `http_port` | Reason |
|---|---|---|
| web1 | 8080 | Host variable overrides the group variable |
| web2 | 80 | Uses the group variable |

### Common connection variables

| Variable | Purpose |
|---|---|
| `ansible_host` | IP address or DNS name |
| `ansible_user` | Login user |
| `ansible_port` | SSH port |
| `ansible_ssh_private_key_file` | Private key path |
| `ansible_python_interpreter` | Python path on the managed node |

### A cleaner layout

```text
ansible-lab/
|-- ansible.cfg
|-- inventory.ini
|-- group_vars/
|   `-- web.yml
`-- host_vars/
    `-- web1.yml
```

Ansible matches these file names to group and host names automatically.

> **Security:** Never store plain-text passwords in an inventory. We will use
> Ansible Vault in Session 3.

---

## 4. Host Patterns

A pattern tells Ansible **which hosts to target**.

| Pattern | Meaning |
|---|---|
| `all` | Every host |
| `web` | Hosts in the web group |
| `web1` | One host |
| `web1,web2` | Both hosts |
| `'web*'` | Names starting with web |
| `'web:db'` | Hosts in web **or** db |
| `'web:!web1'` | Hosts in web **except** web1 |
| `'web:&staging'` | Hosts in **both** web and staging |

Use single quotes so that the shell does not interpret special characters.

**Check the targets before running a command:**

```bash
ansible 'web:!web1' --list-hosts
```

---

## 5. What Is an Ad-hoc Command?

> **An ad-hoc command is a one-line Ansible command for a quick task.**

**Analogy:** An ad-hoc command is a quick phone call. A playbook is a written
procedure that you save and reuse.

### Syntax

```text
ansible  web   -b      -m ansible.builtin.apt   -a "name=nginx state=present"
         ---   --      ----------------------   -----------------------------
        hosts  become  module                   module options
```

### Useful options

| Option | Meaning |
|---|---|
| `-m` | Module name |
| `-a` | Module options |
| `-b` | Use elevated privileges |
| `-K` | Ask for the sudo password |
| `-i` | Choose an inventory |
| `-f` | Number of forks |
| `--limit` | Restrict the target hosts |
| `--check` | Predict changes, where the module supports it |
| `--diff` | Show file differences, where supported |
| `-v` to `-vvv` | Show more detail |

---

## 6. Everyday Ad-hoc Commands

### Check servers

```bash
ansible web -a "uptime"
ansible web -a "df -h"
ansible web -a "free -m"
```

No `-m` is needed here because `command` is the default module.

### Gather facts

```bash
ansible web1 -m ansible.builtin.setup
ansible web -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

**Facts** are details about a host, such as its operating system and memory.

### Manage users

```bash
ansible web -b -m ansible.builtin.user -a "name=devuser state=present"
ansible web -b -m ansible.builtin.user -a "name=devuser state=absent"
```

### Manage files

```bash
ansible web -m ansible.builtin.file -a "path=/tmp/demo state=directory mode=0755"
ansible web -m ansible.builtin.file -a "path=/tmp/demo state=absent"
```

> **Warning:** `state=absent` on a directory deletes everything inside it.

---

## 7. `command` vs `shell`

| Feature | `command` | `shell` |
|---|---|---|
| Runs through a shell | No | Yes |
| Supports pipes and redirects | No | Yes |
| Safer choice | Yes | Use only when needed |

```bash
# The pipe is not interpreted, so this does not work as intended
ansible web -m ansible.builtin.command -a "ps aux | grep nginx"

# This works
ansible web -m ansible.builtin.shell -a "ps aux | grep nginx"
```

**Rule of thumb:** use a dedicated module first, then `command`, then `shell`.

Both usually report `CHANGED`, even for read-only commands such as `uptime`,
because Ansible cannot tell whether the command changed anything.

---

## 8. Hands-on Lab: Deploy a Website

Run everything on the **control node** in `~/ansible-lab`.

### Step 1: Confirm the targets

```bash
cd ~/ansible-lab
ansible web --list-hosts
ansible web -m ansible.builtin.ping
```

### Step 2: Update the package cache

```bash
ansible web -b -m ansible.builtin.apt -a "update_cache=true"
```

### Step 3: Install Nginx

```bash
ansible web -b -m ansible.builtin.apt -a "name=nginx state=present"
```

**Run the same command again.** The first run should show `CHANGED` and the
second `SUCCESS` with `"changed": false`. This is idempotency.

### Step 4: Start and enable Nginx

```bash
ansible web -b -m ansible.builtin.service -a "name=nginx state=started enabled=true"
```

This may report no change, because Ubuntu normally starts Nginx on install.

### Step 5: Create and copy a web page

```bash
echo "<h1>Hello from Ansible!</h1>" > index.html

ansible web -b -m ansible.builtin.copy \
  -a "src=index.html dest=/var/www/html/index.html mode=0644"
```

### Step 6: Verify

```bash
ansible web -m ansible.builtin.uri -a "url=http://localhost return_content=true"
```

Look for `"status": 200` and your message in the output. You can also open
`http://<WEB1_PUBLIC_IP>` in your browser.

### Step 7: Create drift and fix it

```bash
# Simulate a manual change on web1
ansible web1 -b -m ansible.builtin.shell \
  -a "echo 'Changed by hand' > /var/www/html/index.html"

# Preview the correction
ansible web -b -m ansible.builtin.copy \
  -a "src=index.html dest=/var/www/html/index.html mode=0644" --check --diff

# Apply the correction
ansible web -b -m ansible.builtin.copy \
  -a "src=index.html dest=/var/www/html/index.html mode=0644"
```

Only `web1` should report a change, because `web2` is already correct.

---

## 9. Ad-hoc Command or Playbook?

| Situation | Best choice |
|---|---|
| Check disk space now | Ad-hoc |
| Restart one service quickly | Ad-hoc |
| Set up a complete web server | Playbook |
| Repeat a task every week | Playbook |
| Share and review work in Git | Playbook |

In the lab, we ran several commands in the correct order from memory.
A playbook saves all those steps in one file.

---

## 10. Common Mistakes

| Mistake | Fix |
|---|---|
| Forgetting `-b` when installing packages | Add `-b` |
| Using a pipe with `command` | Use `shell` |
| Running on `all` by accident | Check with `--list-hosts` first |
| Writing `name = nginx` in `-a` | Remove the spaces: `name=nginx` |
| Running outside the project directory | `cd ~/ansible-lab` |

---

## 11. Key Takeaways

- A static inventory is a manually maintained list of hosts
- Groups and patterns control where commands run
- Host variables override group variables
- Ad-hoc commands suit quick, one-time tasks
- Prefer dedicated modules over `command` and `shell`

---

## 12. Quick Quiz

1. Which default group contains every host?
2. What does `'web:!web1'` mean?
3. Which module runs when `-m` is not given?
4. Which module supports pipes: `command` or `shell`?
5. How do you see the target hosts without running a task?

<details>
<summary>Click to see the answers</summary>

1. `all`.
2. All hosts in `web` except `web1`.
3. `ansible.builtin.command`.
4. `shell`.
5. Use `--list-hosts`.

</details>

## 13. Interview Questions

1. What is the difference between static and dynamic inventory?
2. How do `group_vars` and `host_vars` work?
3. What is the difference between `command` and `shell`?
4. When would you use an ad-hoc command instead of a playbook?
5. What do `--check` and `--diff` do?

## 14. Practice Task

1. Convert your `inventory.ini` to `inventory.yml` and test it using `-i`
2. Add a `staging` group containing only `web1`
3. Create a user named `trainee` on both servers
4. Install `git` on `web2` only
5. Deploy a different web page to each server

---

## Session 1 Checklist

- [ ] I can explain desired state, drift, and idempotency
- [ ] I can draw the Ansible architecture
- [ ] I can install and configure Ansible Core
- [ ] I can write a static inventory
- [ ] I can run ad-hoc commands

**Next:** Session 2 - Part A: YAML Basics and Your First Playbook
````

## Trainer Tips

- **Pause before the second Nginx install** and ask, "What will happen now?" This connects the lab to idempotency from Part A.
- **Make the drift step a highlight.** Refresh the browser before and after the fix so students can see the result.
- **End with a question:** "Would you want to type all these commands every time?" This leads naturally into playbooks.
- **If you run short of time**, assign the YAML inventory, host ranges, and practice task as homework.

**Session 1 is complete.** Keep the lab instances, as Session 2 uses the same setup. Reply **"next"** for **Session 2, Part A: YAML Basics and Your First Playbook**.

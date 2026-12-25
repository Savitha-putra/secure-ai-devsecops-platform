Assistant: Below is **Session 2, Part A**. Save it as `session-2/part-a.md`.

````markdown
# Session 2 - Part A: YAML Basics and Your First Playbook

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Working lab from Session 1

## Learning Objectives

By the end of this part, you will be able to:

- Read and write basic YAML
- Explain the structure of a playbook
- Write and run a playbook that deploys a website
- Read playbook output
- Check a playbook before running it

## Suggested Timing

| Topic | Time |
|---|---|
| YAML basics | 8 min |
| Playbook structure | 5 min |
| Hands-on lab | 10 min |
| Output and useful options | 4 min |
| Recap and quiz | 3 min |

---

## 1. Why Playbooks?

In Session 1, we deployed a website using several ad-hoc commands. We had to
remember each command and its order.

> **A playbook is a YAML file that stores automation steps so that you can
> repeat, review, and share them.**

**Analogy:** Ad-hoc commands are spoken instructions. A playbook is a written recipe.

---

## 2. YAML Basics

YAML is a **human-readable format for data**. Ansible uses it for playbooks.

### 2.1 Key-value pairs

```yaml
name: nginx
port: 80
enabled: true
```

A **space is required** after the colon.

### 2.2 Lists

```yaml
packages:
  - nginx
  - git
  - curl
```

### 2.3 Dictionaries

```yaml
server:
  name: web1
  port: 80
```

### 2.4 List of dictionaries

```yaml
users:
  - name: asha
    role: admin
  - name: ravi
    role: developer
```

This pattern is important: **a playbook is a list of plays, and each play
contains a list of tasks.**

### 2.5 Comments and multi-line text

```yaml
# This is a comment

keep_lines: |
  Line one
  Line two

fold_lines: >
  These lines become
  one single line
```

| Symbol | Result |
|---|---|
| `\|` | Keeps line breaks |
| `>` | Joins lines using spaces |

---

## 3. YAML Rules to Remember

| Rule | Wrong | Correct |
|---|---|---|
| Space after a colon | `name:nginx` | `name: nginx` |
| Space after a dash | `-nginx` | `- nginx` |
| Use spaces, never tabs | Tab key | 2 spaces |
| Quote values containing `: ` | `msg: Note: done` | `msg: "Note: done"` |
| Quote values starting with `{{` | `port: {{ p }}` | `port: "{{ p }}"` |
| Quote file modes | `mode: 0644` | `mode: "0644"` |

**Indentation shows ownership.** Items at the same level must line up:

```yaml
# Wrong: "state" does not line up with "name"
ansible.builtin.apt:
  name: nginx
   state: present

# Correct
ansible.builtin.apt:
  name: nginx
  state: present
```

> **Tip:** In VS Code, set the tab size to 2 and enable "Insert Spaces".

---

## 4. Playbook Structure

```yaml
---                                   # Start of the YAML document
- name: Configure web servers         # Play name
  hosts: web                          # Target hosts
  become: true                        # Use elevated privileges

  tasks:                              # List of tasks
    - name: Install Nginx             # Task name
      ansible.builtin.apt:            # Module
        name: nginx                   # Module options
        state: present
```

| Keyword | Question it answers |
|---|---|
| `name` | What is this for? |
| `hosts` | Where does it run? |
| `become` | Does it need root access? |
| `tasks` | What should be done? |

### From ad-hoc command to task

```bash
ansible web -b -m ansible.builtin.apt -a "name=nginx state=present"
```

| Ad-hoc | Playbook |
|---|---|
| `web` | `hosts: web` |
| `-b` | `become: true` |
| `-m ansible.builtin.apt` | `ansible.builtin.apt:` |
| `-a "name=nginx state=present"` | Indented module options |

---

## 5. Hands-on Lab: Your First Playbook

Run everything on the **control node**.

### Step 1: Create the web page

```bash
cd ~/ansible-lab
mkdir -p files
echo "<h1>Deployed with a playbook!</h1>" > files/index.html
```

### Step 2: Create `site.yml`

```yaml
---
- name: Deploy a website
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Copy the web page
      ansible.builtin.copy:
        src: index.html
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Ensure Nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

- `src: index.html` works because `copy` also searches the `files/` directory
  next to the playbook.
- `cache_valid_time: 3600` skips the package cache update if it is less than
  one hour old.

### Step 3: Check before running

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --list-hosts
ansible-playbook site.yml --list-tasks
ansible-playbook site.yml --check --diff
```

### Step 4: Run the playbook

```bash
ansible-playbook site.yml
```

### Step 5: Run it again

```bash
ansible-playbook site.yml
```

The second run should show `changed=0`, because the servers already match the
desired state.

### Step 6: Verify the website

```bash
ansible web -m ansible.builtin.uri -a "url=http://localhost return_content=true"
```

You can also open `http://<WEB1_PUBLIC_IP>` in your browser.

---

## 6. Understanding the Output

Example output, shortened. Your values may differ:

```text
PLAY [Deploy a website] ****************************

TASK [Gathering Facts] *****************************
ok: [web1]
ok: [web2]

TASK [Install Nginx] *******************************
ok: [web1]
ok: [web2]

TASK [Copy the web page] ***************************
changed: [web1]
changed: [web2]

TASK [Ensure Nginx is running and enabled] *********
ok: [web1]
ok: [web2]

PLAY RECAP *****************************************
web1 : ok=4 changed=1 unreachable=0 failed=0
web2 : ok=4 changed=1 unreachable=0 failed=0
```

- **Why four tasks when we wrote three?** Ansible runs `Gathering Facts`
  first by default to collect host details.
- **Why is Nginx `ok`?** It was already installed in Session 1.
- **Does `ok=4` include the change?** Yes. Changed tasks are counted in `ok`.

### What if a task fails?

By default, Ansible **stops running further tasks on the failed host** and
continues on the other hosts. It does not automatically undo completed tasks.

---

## 7. Useful Options

| Option | Purpose |
|---|---|
| `--syntax-check` | Check the playbook structure |
| `--check` | Predict changes, where supported |
| `--diff` | Show file differences |
| `--limit web1` | Run on selected hosts |
| `--start-at-task "Copy the web page"` | Start at a chosen task |
| `--step` | Confirm each task before running |
| `-v` to `-vvv` | Show more detail |

> **Note:** Check mode is a preview, not a guarantee. A task may fail in
> check mode if it depends on a change that an earlier task only simulated.

---

## 8. Multiple Plays in One Playbook

One playbook can configure different groups. This is a reading example only,
because our lab has no `db` group:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

- name: Configure database servers
  hosts: db
  become: true
  tasks:
    - name: Install MySQL
      ansible.builtin.apt:
        name: mysql-server
        state: present
```

Plays run **from top to bottom**, and so do the tasks inside them.

---

## 9. Break It and Fix It

What is wrong with this playbook? Find **four** mistakes.

```yaml
---
- name: Broken playbook
  hosts: web
  become:true

  tasks:
    - name: Install Git
      ansible.builtin.apt:
        name: git
         state: present

    - name: Show message
      ansible.builtin.debug:
        msg: Status: complete

    -name: Check uptime
      ansible.builtin.command: uptime
```

<details>
<summary>Click to see the answers</summary>

1. `become:true` needs a space: `become: true`
2. `state` must line up with `name`
3. The message needs quotes: `msg: "Status: complete"`
4. `-name` needs a space: `- name`

</details>

---

## 10. Good Practices

- Give every play and task a clear name
- Use full module names, such as `ansible.builtin.copy`
- Use `true` and `false` for boolean values
- Prefer dedicated modules over `shell`
- Store playbooks in Git
- Test on one host first using `--limit`

Optional code checker, installed on the control node:

```bash
pipx install ansible-lint
ansible-lint site.yml
```

---

## 11. Key Takeaways

- YAML uses spaces and indentation to show structure
- A playbook contains plays, and plays contain tasks
- Plays and tasks run from top to bottom
- `changed=0` on a second run is a good sign of idempotency
- Check your syntax and targets before running a playbook

---

## 12. Quick Quiz

1. Can you indent YAML using tabs?
2. Which keyword selects the target servers?
3. Why does `Gathering Facts` appear in the output?
4. Which option runs a playbook only on `web1`?
5. What happens to other hosts when a task fails on one host?

<details>
<summary>Click to see the answers</summary>

1. No. Use spaces.
2. `hosts`.
3. Ansible collects host details at the start of a play by default.
4. `--limit web1`.
5. By default, Ansible continues running on them.

</details>

## 13. Interview Questions

1. What is the difference between a play and a playbook?
2. How do ad-hoc commands and playbooks differ?
3. How do you test a playbook before running it?
4. What is the difference between `ok` and `changed`?
5. Does Ansible roll back changes when a task fails?

## 14. Practice Task

Write a playbook named `practice.yml` that:

1. Installs `git` and `curl`
2. Creates a user named `appuser`
3. Creates the directory `/opt/myapp`, owned by `appuser`
4. Copies a file named `app.conf` into that directory
5. Shows `changed=0` when run a second time

**Hint:** Use the `apt`, `user`, `file`, and `copy` modules.

---

**Next:** Session 2 - Part B: Variables and Facts
````

## Trainer Tips

- **Type the playbook live** instead of pasting it, so students can see how the indentation works.
- **Show the ad-hoc commands from Session 1 beside the playbook.** Students will see that they already know most of it.
- **Run "Break It and Fix It" in pairs.** Reading errors early will save time in later labs.
- **If you run short of time**, assign multiple plays, `ansible-lint`, and the practice task as homework.

Reply **"next"** for **Session 2, Part B: Variables and Facts**.

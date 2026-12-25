Assistant: Below is **Session 2, Part C**. Save it as `session-2/part-c.md`.

````markdown
# Session 2 - Part C: Loops and Conditionals

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part B

## Learning Objectives

By the end of this part, you will be able to:

- Repeat a task using `loop`
- Loop through lists and dictionaries
- Run tasks only when a condition is true
- Combine loops, conditions, and registered results
- Retry a task until it succeeds

## Suggested Timing

| Topic | Time |
|---|---|
| Loops | 8 min |
| Conditionals | 7 min |
| Combining them, and retries | 4 min |
| Hands-on lab | 8 min |
| Recap and quiz | 3 min |

---

## 1. Why Do We Need Loops?

Without a loop, creating three users needs three nearly identical tasks.
With a loop, it needs one:

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  loop:
    - asha
    - ravi
    - meena
```

> **A loop repeats one task for each item in a list.**

**Analogy:** A teacher taking attendance repeats the same action for each name.

`item` holds the current value: first `asha`, then `ravi`, then `meena`.

---

## 2. Types of Loops

### 2.1 Loop through a variable

```yaml
vars:
  app_dirs:
    - /opt/myapp/config
    - /opt/myapp/logs

tasks:
  - name: Create application directories
    ansible.builtin.file:
      path: "{{ item }}"
      state: directory
      mode: "0755"
    loop: "{{ app_dirs }}"
```

### 2.2 Loop through a list of dictionaries

```yaml
- name: Create users with different shells
  ansible.builtin.user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
  loop:
    - { name: asha, shell: /bin/bash }
    - { name: ravi, shell: /bin/sh }
```

### 2.3 Loop through a dictionary

```yaml
- name: Show application ports
  ansible.builtin.debug:
    msg: "{{ item.key }} uses port {{ item.value }}"
  loop: "{{ app_ports | dict2items }}"
  vars:
    app_ports:
      web: 80
      api: 8080
```

`dict2items` converts a dictionary into a list that `loop` can use.

### 2.4 Cleaner output and custom names

```yaml
- name: Show users
  ansible.builtin.debug:
    msg: "User {{ user.name }}"
  loop: "{{ users }}"
  loop_control:
    loop_var: user
    label: "{{ user.name }}"
```

| Setting | Purpose |
|---|---|
| `loop_var` | Use a clearer name instead of `item` |
| `label` | Show only the chosen value in the output |

> **Security:** `label` does not protect secrets. Use `no_log: true` on tasks
> that handle passwords.

### Do we always need a loop?

No. Package modules such as `apt` accept a list directly, which is more
efficient:

```yaml
- name: Install several packages
  ansible.builtin.apt:
    name:
      - git
      - curl
      - tree
    state: present
```

### `loop` vs `with_items`

You may see `with_items` in older playbooks. It still works, but `loop` is
recommended for most new playbooks.

---

## 3. Conditionals with `when`

> **`when` runs a task only if a condition is true.**

**Analogy:** "**If** it is raining, take an umbrella."

```yaml
- name: Install Apache on Debian-family systems
  ansible.builtin.apt:
    name: apache2
    state: present
  when: ansible_facts['os_family'] == 'Debian'

- name: Install Apache on RHEL-family systems
  ansible.builtin.dnf:
    name: httpd
    state: present
  when: ansible_facts['os_family'] == 'RedHat'
```

These are reading examples. Do not run them in our lab, because Apache and
Nginx would both try to use port 80.

> **Important:** Do not put `{{ }}` around a `when` condition. It is already
> treated as a Jinja2 expression.

### Common conditions

| Condition | Meaning |
|---|---|
| `app_env == 'prod'` | Equal to |
| `app_env != 'prod'` | Not equal to |
| `ansible_facts['memtotal_mb'] > 2000` | Greater than |
| `inventory_hostname in groups['web']` | Host is in the group |
| `app_env is defined` | Variable exists |
| `app_env is not defined` | Variable does not exist |

### AND, OR, and NOT

```yaml
# AND: every condition in the list must be true
when:
  - ansible_facts['distribution'] == 'Ubuntu'
  - ansible_facts['memtotal_mb'] > 500

# OR: at least one must be true
when: app_env == 'dev' or app_env == 'test'

# NOT
when: not maintenance_mode
```

### Watch out for text and booleans

`-e "maintenance_mode=true"` passes the **text** `"true"`, not a boolean.
Convert it with the `bool` filter:

```yaml
when: maintenance_mode | bool
```

---

## 4. Conditions Based on Earlier Results

```yaml
- name: Check whether a reboot is needed
  ansible.builtin.stat:
    path: /var/run/reboot-required
  register: reboot_file

- name: Show a reboot message
  ansible.builtin.debug:
    msg: "{{ inventory_hostname }} needs a reboot"
  when: reboot_file.stat.exists
```

| Test | Meaning |
|---|---|
| `result is changed` | The task made or reported a change |
| `result is failed` | The task failed |
| `result is succeeded` | The task succeeded |
| `result is skipped` | The task was skipped |

To test `is failed` in a later task, the first task needs
`ignore_errors: true`. Otherwise, the failed host stops there.

---

## 5. Using `loop` and `when` Together

```yaml
- name: Create active users only
  ansible.builtin.user:
    name: "{{ item.name }}"
    state: present
  loop: "{{ users }}"
  when: item.active
```

Ansible checks `when` **separately for each item**.

```text
asha  (active: true)   ---> run
ravi  (active: true)   ---> run
meena (active: false)  ---> skip
```

### Registering a loop

When you use `register` with a loop, the results are stored in a list
called `results`:

```yaml
- name: Check services
  ansible.builtin.command: "systemctl is-active {{ item }}"
  loop:
    - nginx
    - cron
  register: service_check
  changed_when: false

- name: Show each service status
  ansible.builtin.debug:
    msg: "{{ item.item }} is {{ item.stdout }}"
  loop: "{{ service_check.results }}"
  loop_control:
    label: "{{ item.item }}"
```

`item.item` is the original item, such as `nginx`.

---

## 6. Retry Until Successful

Some services need time to start. Use `until` to keep checking:

```yaml
- name: Wait for the website
  ansible.builtin.uri:
    url: http://localhost
    status_code: 200
  register: web_result
  until: web_result.status == 200
  retries: 5
  delay: 3
```

| Keyword | Meaning |
|---|---|
| `until` | Condition for success |
| `retries` | Maximum number of retries |
| `delay` | Seconds between attempts |

---

## 7. Group Tasks with `block`

A `block` applies one condition to several tasks:

```yaml
- name: Ubuntu setup
  when: ansible_facts['distribution'] == 'Ubuntu'
  block:
    - name: Install tree
      ansible.builtin.apt:
        name: tree
        state: present

    - name: Show a message
      ansible.builtin.debug:
        msg: "Ubuntu setup complete"
```

Blocks can also handle errors using `rescue` and `always`, similar to
`try`, `except`, and `finally` in Python.

---

## 8. Hands-on Lab: Set Up a Team Server

Run everything on the **control node**.

### Step 1: Create `team.yml`

```yaml
---
- name: Set up team servers
  hosts: web
  become: true

  vars:
    maintenance_mode: false

    common_packages:
      - git
      - curl
      - tree

    users:
      - { name: asha, team: developers, active: true }
      - { name: ravi, team: operations, active: true }
      - { name: meena, team: developers, active: false }

  tasks:
    - name: Install common packages on Ubuntu
      ansible.builtin.apt:
        name: "{{ common_packages }}"
        state: present
        update_cache: true
        cache_valid_time: 3600
      when: ansible_facts['distribution'] == 'Ubuntu'

    - name: Create team groups
      ansible.builtin.group:
        name: "{{ item }}"
        state: present
      loop:
        - developers
        - operations

    - name: Create active users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.team }}"
        append: true
        shell: /bin/bash
        state: present
      loop: "{{ users }}"
      loop_control:
        label: "{{ item.name }}"
      when: item.active

    - name: Create a backup directory on web2 only
      ansible.builtin.file:
        path: /opt/backups
        state: directory
        mode: "0755"
      when: inventory_hostname == 'web2'

    - name: Warn about low memory
      ansible.builtin.debug:
        msg: "Only {{ ansible_facts['memtotal_mb'] }} MB of memory"
      when: ansible_facts['memtotal_mb'] < 2000

    - name: Show the maintenance message
      ansible.builtin.debug:
        msg: "Maintenance mode is ON"
      when: maintenance_mode | bool
```

`append: true` keeps the user's existing additional groups. Without it,
the user could be removed from groups that are not listed.

### Step 2: Check and run

```bash
cd ~/ansible-lab
ansible-playbook team.yml --syntax-check
ansible-playbook team.yml
```

### Step 3: Read the output

Example, shortened:

```text
TASK [Create active users] *************************
changed: [web1] => (item=asha)
changed: [web1] => (item=ravi)
skipping: [web1] => (item=meena)

TASK [Create a backup directory on web2 only] ******
skipping: [web1]
changed: [web2]
```

`skipping` is **not an error**. The condition was simply false.

### Step 4: Verify

```bash
ansible web -a "id asha"
ansible web -a "id ravi"
ansible web2 -a "ls -ld /opt/backups"
```

### Step 5: Turn on maintenance mode

```bash
ansible-playbook team.yml -e "maintenance_mode=true"
```

### Step 6: Think about it

Change `asha` to `active: false` and run the playbook again.
**Is her account removed?**

<details>
<summary>Click to see the answer</summary>

No. `when` only skips the task, so her existing account stays. To remove an
account, you need a task with `state: absent`:

```yaml
- name: Remove inactive users
  ansible.builtin.user:
    name: "{{ item.name }}"
    state: absent
  loop: "{{ users }}"
  loop_control:
    label: "{{ item.name }}"
  when: not item.active
```

By default, this keeps the user's home directory.

</details>

---

## 9. Common Mistakes

| Mistake | Fix |
|---|---|
| `when: "{{ x == 1 }}"` | `when: x == 1` |
| `when: app_env = 'prod'` | Use `==` to compare |
| `when: app_env == prod` | Quote the text: `'prod'` |
| Indenting `loop` under module options | Line it up with the module name |
| Looping over packages one by one | Pass the list to `apt` |
| Expecting `when: false` to undo a change | Write a task for the opposite state |

### Correct position of `loop` and `when`

```yaml
- name: Correct indentation
  ansible.builtin.user:
    name: "{{ item }}"
  loop: "{{ user_names }}"      # Same level as the module
  when: create_users | bool     # Same level as the module
```

---

## 10. Key Takeaways

- `loop` repeats a task, and `item` holds the current value
- `when` decides whether a task should run
- With both, the condition is checked for each item
- `register` with a loop stores a list in `results`
- `until` retries a task
- Skipping a task does not undo earlier changes

---

## 11. Quick Quiz

1. What is the default loop variable?
2. Should you use `{{ }}` around a `when` condition?
3. How does Ansible treat several conditions written as a list?
4. Where are results stored when you register a loop?
5. Does `skipping` mean that a task failed?

<details>
<summary>Click to see the answers</summary>

1. `item`.
2. No.
3. As AND; all must be true.
4. In the `results` list of the registered variable.
5. No. The condition was false.

</details>

## 12. Interview Questions

1. What is the difference between `loop` and `with_items`?
2. How do you loop through a dictionary?
3. How do `loop` and `when` work together?
4. How do you run a task based on an earlier task's result?
5. What are `until`, `retries`, and `delay` used for?
6. What is a `block`, and why is it useful?

## 13. Practice Task

Write a playbook named `practice-loops.yml` that:

1. Creates three directories under `/opt/practice` using a loop
2. Creates files with different names and modes using a list of dictionaries
3. Installs `htop` only on Ubuntu
4. Displays a message only on `web1`
5. Displays "Production server" only when `app_env` is defined and equals `prod`

Test the last step with:

```bash
ansible-playbook practice-loops.yml -e "app_env=prod"
```

---

**Next:** Session 2 - Part D: Handlers and Idempotency
````

## Trainer Tips

- **Act out the loop and condition:** call out student names as `item`, and ask only those wearing glasses to stand. The others are "skipped".
- **Give Step 6 enough time.** Many beginners expect a false condition to remove the user, so let them guess before running it.
- **Show the indentation mistake live** by placing `loop` under the module options, then read the error together.
- **If you run short of time**, assign `block`, dictionary loops, and registered loops as reading material.

Reply **"next"** for **Session 2, Part D: Handlers and Idempotency**, which completes Session 2.

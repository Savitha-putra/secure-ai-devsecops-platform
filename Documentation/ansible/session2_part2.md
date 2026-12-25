Assistant: Below is **Session 2, Part B**. Save it as `session-2/part-b.md`.

````markdown
# Session 2 - Part B: Variables and Facts

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part A

## Learning Objectives

By the end of this part, you will be able to:

- Create and use variables
- Store variables in the right place
- Explain basic variable precedence
- Use facts and registered results
- Create a different web page for each server using a template

## Suggested Timing

| Topic | Time |
|---|---|
| Variable basics | 6 min |
| Where to define variables, and precedence | 7 min |
| Facts and registered variables | 6 min |
| Hands-on lab | 8 min |
| Recap and quiz | 3 min |

---

## 1. What Is a Variable?

> **A variable is a named value that you can reuse and change easily.**

**Analogy:** A variable is a labelled box. The label stays the same, but you
can change what is inside.

**Without a variable:**

```yaml
- name: Install the web server
  ansible.builtin.apt:
    name: nginx
    state: present
```

**With a variable:**

```yaml
vars:
  web_package: nginx

tasks:
  - name: Install the web server
    ansible.builtin.apt:
      name: "{{ web_package }}"
      state: present
```

The `{{ }}` syntax comes from **Jinja2**, the template language Ansible uses.

---

## 2. Variable Names

| Valid | Invalid | Reason |
|---|---|---|
| `http_port` | `http-port` | Hyphens are not allowed |
| `app1` | `1app` | Cannot start with a number |
| `app_name` | `app name` | Spaces are not allowed |

Use clear, lowercase names with underscores.

---

## 3. Types of Variables

```yaml
vars:
  app_name: myapp            # String
  http_port: 80              # Number
  debug_mode: false          # Boolean

  packages:                  # List
    - git
    - curl

  database:                  # Dictionary
    host: 10.0.2.10
    port: 3306
```

| To read | Use |
|---|---|
| A simple value | `{{ app_name }}` |
| The first list item | `{{ packages[0] }}` |
| A dictionary value | `{{ database['host'] }}` |

List positions start at **0**.

### Quoting rule

```yaml
# Wrong: a value starts with {{ and has no quotes
name: {{ app_name }}

# Correct
name: "{{ app_name }}"
```

---

## 4. Where Can We Define Variables?

### 4.1 In the play

```yaml
- name: Example play
  hosts: web
  vars:
    app_name: myapp
```

### 4.2 In a separate file

```yaml
- name: Example play
  hosts: web
  vars_files:
    - vars/app.yml
```

### 4.3 For a group: `group_vars/web.yml`

```yaml
---
app_name: myapp
```

### 4.4 For one host: `host_vars/web1.yml`

```yaml
---
app_name: myapp-special
```

### 4.5 On the command line

```bash
ansible-playbook site.yml -e "app_name=testapp"
```

### Which one should I use?

| Need | Best place |
|---|---|
| Same value for every host | `group_vars/all.yml` |
| Value for one group | `group_vars/<group>.yml` |
| Value for one host | `host_vars/<host>.yml` |
| Temporary override | `-e` |
| Passwords and secrets | Ansible Vault (Session 3) |

---

## 5. Variable Precedence

If a variable is defined in several places, **the higher-priority value wins**.

```text
LOWEST
  Role defaults
  group_vars/all
  group_vars/<group>
  host_vars/<host>
  Play vars
  vars_files
  Task vars
  set_fact and registered variables
  Extra vars (-e)
HIGHEST
```

This is a simplified list. The official documentation has the full order.

**Analogy:** A company has a dress code (group), your team has its own rule
(host), and today the CEO gives a direct instruction (`-e`). The CEO wins.

> **Common surprise:** Play `vars` override `host_vars`. If a host value seems
> to be ignored, check the playbook for the same variable.

---

## 6. Facts

> **Facts are details that Ansible collects from managed nodes.**

They are gathered by the `Gathering Facts` step you saw in Part A.

| Fact | Example value |
|---|---|
| `ansible_facts['hostname']` | `ip-10-0-1-10` |
| `ansible_facts['distribution']` | `Ubuntu` |
| `ansible_facts['distribution_version']` | `24.04` |
| `ansible_facts['os_family']` | `Debian` |
| `ansible_facts['memtotal_mb']` | `914` |
| `ansible_facts['default_ipv4']['address']` | `10.0.1.10` |

### Display a fact

```yaml
- name: Show the operating system
  ansible.builtin.debug:
    msg: "This server runs {{ ansible_facts['distribution'] }}"
```

> **Note:** Older examples use names such as `ansible_distribution`. Prefer
> `ansible_facts['distribution']` in new playbooks.

If a play does not need facts, you can skip gathering them:

```yaml
- name: Play without facts
  hosts: web
  gather_facts: false
```

---

## 7. Magic Variables

Ansible provides these automatically:

| Variable | Meaning |
|---|---|
| `inventory_hostname` | Host name used in the inventory, such as `web1` |
| `group_names` | Groups that the current host belongs to |
| `groups` | All groups and their hosts |
| `hostvars` | Variables of all hosts |

`inventory_hostname` is the inventory name. `ansible_facts['hostname']` is
the name reported by the server, so the two may differ.

---

## 8. Registered Variables

Use `register` to **save the result of a task**.

```yaml
- name: Check uptime
  ansible.builtin.command: uptime
  register: uptime_result
  changed_when: false

- name: Show uptime
  ansible.builtin.debug:
    msg: "{{ uptime_result.stdout }}"
```

| Common field | Meaning |
|---|---|
| `stdout` | Command output |
| `stderr` | Error output |
| `rc` | Return code; 0 usually means success |
| `changed` | Whether the task reported a change |

`changed_when: false` tells Ansible that this command only reads information.

### Create a variable during a play

```yaml
- name: Build the application path
  ansible.builtin.set_fact:
    app_path: "/opt/{{ app_name }}"
```

---

## 9. Useful Filters

Filters change or format a value using the `|` symbol.

| Filter | Example | Result |
|---|---|---|
| `default` | `{{ missing_port \| default(80) }}` | `80` if undefined |
| `upper` | `{{ 'dev' \| upper }}` | `DEV` |
| `length` | `{{ ['a', 'b'] \| length }}` | `2` |
| `join` | `{{ ['a', 'b'] \| join(',') }}` | `a,b` |

> In playbooks, write a plain `|`. The backslash above is only for the
> Markdown table's source.

---

## 10. Hands-on Lab: A Custom Page for Each Server

Run everything on the **control node**.

### Step 1: Create the folders

```bash
cd ~/ansible-lab
mkdir -p group_vars host_vars templates
```

### Step 2: Create `group_vars/web.yml`

```yaml
---
web_package: nginx
page_title: Welcome to our website
page_color: lightblue
```

### Step 3: Create `host_vars/web1.yml`

```yaml
---
page_color: lightgreen
```

### Step 4: Create `templates/index.html.j2`

```html
<html>
  <body style="background-color: {{ page_color }}">
    <h1>{{ page_title }}</h1>
    <p>Server: {{ inventory_hostname }}</p>
    <p>OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}</p>
    <p>Private IP: {{ ansible_facts['default_ipv4']['address'] }}</p>
    <p>Memory: {{ ansible_facts['memtotal_mb'] }} MB</p>
  </body>
</html>
```

### Step 5: Create `variables.yml`

```yaml
---
- name: Deploy a custom web page
  hosts: web
  become: true

  tasks:
    - name: Install the web server
      ansible.builtin.apt:
        name: "{{ web_package }}"
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create the page from a template
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"

    - name: Check the Nginx service
      ansible.builtin.command: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Show the result
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }}: Nginx is {{ nginx_status.stdout }}"
```

### Step 6: Run it

```bash
ansible-playbook variables.yml
```

Open both public IPs in your browser:

| Server | Expected colour | Source |
|---|---|---|
| web1 | Light green | `host_vars/web1.yml` |
| web2 | Light blue | `group_vars/web.yml` |

### Step 7: Test precedence

```bash
ansible-playbook variables.yml -e "page_color=pink"
```

Both pages become pink because extra vars win. Run the playbook again without
`-e` to restore the original colours.

### `copy` vs `template`

| Module | Use it for |
|---|---|
| `copy` | Files that are the same everywhere |
| `template` | Files containing variables, usually ending in `.j2` |

---

## 11. Debugging Variables

```bash
# Show the inventory variables for one host
ansible-inventory --host web1

# Show the value of one variable on every web server
ansible web -m ansible.builtin.debug -a "var=page_color"
```

| Error or problem | Likely cause |
|---|---|
| `'page_color' is undefined` | Spelling mistake or wrong file name |
| Group variables are ignored | File name does not match the group name |
| Facts are undefined | `gather_facts: false` is set |
| Unexpected value | A higher-priority variable is overriding it |

---

## 12. Key Takeaways

- Variables make playbooks reusable
- Use `group_vars` for groups and `host_vars` for single hosts
- Extra vars (`-e`) have the highest precedence
- Facts describe managed nodes
- `register` saves a task's result
- Templates create customised files for each host

---

## 13. Quick Quiz

1. Is `http-port` a valid variable name?
2. Which wins: `group_vars/web.yml` or `host_vars/web1.yml`?
3. Which keyword saves a task's output?
4. Which module replaces variables inside a file?
5. What does `inventory_hostname` contain?

<details>
<summary>Click to see the answers</summary>

1. No. Use `http_port`.
2. `host_vars/web1.yml`, for host `web1`.
3. `register`.
4. `ansible.builtin.template`.
5. The host's name as written in the inventory.

</details>

## 14. Interview Questions

1. Where can you define variables in Ansible?
2. Explain variable precedence with an example.
3. What are facts, and how do you disable gathering them?
4. What is the difference between `register` and `set_fact`?
5. What is the difference between `copy` and `template`?

## 15. Practice Task

1. Add a variable named `owner_name` and display it on the web page
2. Give `web2` a different `page_title` using `host_vars`
3. Show the number of CPUs using `ansible_facts['processor_vcpus']`
4. Register the output of `df -h /` and display it
5. Use `default` to display `dev` when `app_env` is not defined

---

**Next:** Session 2 - Part C: Loops and Conditionals
````

## Trainer Tips

- **Ask students to predict each page colour** before opening the browser. It makes precedence easy to remember.
- **Teach only three precedence levels first:** group, host, and `-e`. Share the longer list as a reference.
- **Create a spelling mistake on purpose**, such as `page_colour`, so students learn to recognise the "undefined" error.
- **If you run short of time**, assign filters, magic variables, and `set_fact` as reading material.

Reply **"next"** for **Session 2, Part C: Loops and Conditionals**.

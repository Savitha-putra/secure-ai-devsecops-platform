Assistant: Below is **Session 3, Part B**. Save it as `session-3/part-b.md`.

````markdown
# Session 3 - Part B: Creating and Managing Ansible Roles

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 3 - Part A

## Learning Objectives

By the end of this part, you will be able to:

- Explain why roles are useful
- Describe the standard role structure
- Create and run a role
- Customise a role using variables
- Explain the order in which roles and tasks run

## Suggested Timing

| Topic | Time |
|---|---|
| Why roles, and their structure | 8 min |
| Defaults, vars, and execution order | 7 min |
| Hands-on lab | 12 min |
| Recap and quiz | 3 min |

---

## 1. Why Do We Need Roles?

As a playbook grows, it becomes hard to read, test, and reuse.

> **A role is a standard folder structure that packages related tasks,
> variables, templates, files, and handlers for reuse.**

**Analogy:** A playbook is a full meal plan. A role is one complete recipe
kit that you can use in many meals.

| One large playbook | Roles |
|---|---|
| Hard to navigate | Organised by purpose |
| Copy and paste to reuse | Call the role by name |
| Hard to share work | Team members can own different roles |

---

## 2. Role Structure

```text
roles/
`-- webserver/
    |-- defaults/main.yml
    |-- files/
    |-- handlers/main.yml
    |-- meta/main.yml
    |-- tasks/main.yml
    |-- templates/
    |-- vars/main.yml
    `-- README.md
```

| Folder | Purpose |
|---|---|
| `tasks` | Main steps |
| `handlers` | Actions triggered by changes |
| `defaults` | Default values that users can easily override |
| `vars` | Higher-priority internal values |
| `templates` | Jinja2 files |
| `files` | Files copied without changes |
| `meta` | Role information and dependencies |

You need only the folders that your role uses. Ansible automatically loads
`main.yml` from folders such as `tasks`, `handlers`, and `defaults`.

> **Important:** `tasks/main.yml` contains a list of tasks only. Do not add
> `hosts:` or `tasks:` to it.

---

## 3. `defaults` vs `vars`

| Feature | `defaults/main.yml` | `vars/main.yml` |
|---|---|---|
| Priority | Very low | High |
| Overridden by inventory variables? | Yes | No |
| Best for | Settings users may change | Internal values |

**Analogy:** Defaults are a phone's factory settings: useful at first, but
easy to change.

Prefix variables with the role name, such as `webserver_port`, to avoid
conflicts with other roles.

---

## 4. Using a Role

### Method 1: `roles`

```yaml
- name: Configure web servers
  hosts: web
  become: true
  roles:
    - role: webserver
```

### Method 2: Inside `tasks`

```yaml
tasks:
  - name: Run the web server role
    ansible.builtin.include_role:
      name: webserver
    when: install_web | default(true) | bool
```

| Method | When it is processed |
|---|---|
| `import_role` | When the playbook is parsed (static) |
| `include_role` | When execution reaches it (dynamic) |

### Execution order

```text
1. pre_tasks    ---> notified handlers
2. roles
3. tasks        ---> handlers notified by roles or tasks
4. post_tasks   ---> notified handlers
```

This order applies even if you write `tasks` above `roles` in the file.

---

## 5. Hands-on Lab: Build a Web Server Role

Run everything on the **control node**. The role creates a site on port 8081,
so it does not conflict with earlier labs.

### Step 1: Create the role

```bash
cd ~/ansible-lab
mkdir -p roles
ansible-galaxy role init webserver --init-path roles
```

Replace the contents of the generated files as shown below.

### Step 2: `roles/webserver/defaults/main.yml`

```yaml
---
webserver_port: 8081
webserver_title: Deployed with a role
webserver_root: /var/www/webserver
```

### Step 3: `roles/webserver/tasks/main.yml`

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Create the website directory
  ansible.builtin.file:
    path: "{{ webserver_root }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Create the web page
  ansible.builtin.template:
    src: index.html.j2
    dest: "{{ webserver_root }}/index.html"
    owner: root
    group: root
    mode: "0644"

- name: Configure the Nginx site
  ansible.builtin.template:
    src: site.conf.j2
    dest: /etc/nginx/conf.d/webserver.conf
    owner: root
    group: root
    mode: "0644"
  notify: Reload Nginx

- name: Validate the Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false

- name: Ensure Nginx is running and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

### Step 4: `roles/webserver/handlers/main.yml`

```yaml
---
- name: Reload Nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

### Step 5: `roles/webserver/templates/index.html.j2`

```html
<h1>{{ webserver_title }}</h1>
<p>Server: {{ inventory_hostname }}</p>
```

### Step 6: `roles/webserver/templates/site.conf.j2`

```nginx
server {
    listen {{ webserver_port }};
    root {{ webserver_root }};
    index index.html;
}
```

### Step 7: Create `role-site.yml` in the project folder

```yaml
---
- name: Deploy a website using a role
  hosts: web
  become: true

  roles:
    - role: webserver

  post_tasks:
    - name: Test the website
      ansible.builtin.uri:
        url: "http://localhost:{{ webserver_port }}"
        return_content: true
      register: site_result
      until: site_result.status == 200
      retries: 5
      delay: 2

    - name: Show the page
      ansible.builtin.debug:
        msg: "{{ site_result.content }}"
```

**Why `post_tasks`?** The reload handler has already run by then, so the new
site configuration is active.

### Step 8: Run it twice

```bash
ansible-playbook role-site.yml --syntax-check
ansible-playbook role-site.yml
ansible-playbook role-site.yml
```

If `aws_ec2.yml` is not your default inventory, either use your static
inventory or add `-i aws_ec2.yml`.

The second run should show `changed=0`. Role tasks appear with the role name:

```text
TASK [webserver : Install Nginx]
```

### Step 9: Override a default

Add this line to `host_vars/web1.yml`:

```yaml
webserver_title: Special page for web1
```

Run the playbook again. Only the page on `web1` should change.
**You customised the result without editing the role.**

---

## 6. Role Dependencies

A role can require another role through `meta/main.yml`:

```yaml
---
dependencies:
  - role: common
```

Here, `common` runs before the current role. This is a reading example, so
do not add it unless you have created a `common` role.

Keep dependencies few. Listing roles in the playbook is often easier to follow.

---

## 7. Common Mistakes

| Problem | Fix |
|---|---|
| `role 'webserver' was not found` | Check `roles/webserver` is beside the playbook |
| Adding `hosts:` to `tasks/main.yml` | Keep only the task list |
| Override is ignored | Move the setting from `vars` to `defaults` |
| Template is not found | Place it in the role's `templates` folder |
| Testing before a handler runs | Use `post_tasks` or `flush_handlers` |

---

## 8. Good Practices

- Give each role one clear purpose
- Put user settings in `defaults`
- Prefix variables with the role name
- Document variables and an example in `README.md`
- Never store plain-text secrets in a role
- Test that a second run makes no changes

---

## 9. Key Takeaways

- Roles organise and package reusable automation
- `tasks/main.yml` is the main entry point
- `defaults` are easy to override, while `vars` have high priority
- Roles run before the play's normal `tasks`
- Playbooks choose the hosts, and roles define the work

---

## 10. Quick Quiz

1. Which file contains a role's main steps?
2. Where should you put values that users may change?
3. Which runs first: `roles` or `tasks`?
4. Which command creates a role structure?
5. Should `tasks/main.yml` contain `hosts:`?

<details>
<summary>Click to see the answers</summary>

1. `tasks/main.yml`.
2. `defaults/main.yml`.
3. `roles`.
4. `ansible-galaxy role init <name>`.
5. No.

</details>

## 11. Interview Questions

1. What is a role, and why would you use one?
2. Explain the standard role directory structure.
3. What is the difference between `defaults` and `vars`?
4. How do `import_role` and `include_role` differ?
5. In what order do `pre_tasks`, `roles`, `tasks`, and `post_tasks` run?

## 12. Practice Task

Create a role named `common` that:

1. Installs `git`, `curl`, and `tree`
2. Creates a user from the variable `common_user`
3. Uses `trainee` as the default user
4. Runs before `webserver` in `role-site.yml`
5. Shows `changed=0` on the second run

Keep this role, as you can reuse it in the final project.

---

**Next:** Session 3 - Part C: Ansible Galaxy and Ansible Vault
````

## Trainer Tips

- **Start with an earlier playbook** and ask students which role folder each section belongs in.
- **Show the folder tree throughout the lab.** Most beginner mistakes come from putting a file in the wrong place.
- **Make Step 9 the highlight.** It shows why defaults make a role reusable.
- **If you run short of time**, provide the two templates ready-made and assign dependencies as reading material.

Reply **"next"** for **Session 3, Part C: Ansible Galaxy and Ansible Vault**.

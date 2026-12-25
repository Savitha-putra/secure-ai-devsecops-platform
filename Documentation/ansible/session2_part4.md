Assistant: Below is **Session 2, Part D**, the final part of Session 2. Save it as `session-2/part-d.md`.

````markdown
# Session 2 - Part D: Handlers and Idempotency

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part C

## Learning Objectives

By the end of this part, you will be able to:

- Use handlers to react to changes
- Explain when and in what order handlers run
- Write idempotent tasks
- Control results with `changed_when` and `failed_when`
- Test a playbook for idempotency

## Suggested Timing

| Topic | Time |
|---|---|
| Handlers | 9 min |
| Idempotency | 8 min |
| Hands-on lab | 10 min |
| Recap and quiz | 3 min |

---

## 1. Why Do We Need Handlers?

Nginx must reload when its configuration changes. A normal task would reload
it on **every run**, even when nothing changed.

> **A handler is a task that runs only when another task notifies it of a change.**

**Analogy:** A doorbell. You go to the door only when someone rings.

```yaml
  tasks:
    - name: Copy the Nginx configuration
      ansible.builtin.template:
        src: training.conf.j2
        dest: /etc/nginx/conf.d/training.conf
        mode: "0644"
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

The `notify` text must **exactly match** the handler name, including capitals.

```text
Task reports changed ---> handler is notified ---> handler runs later
Task reports ok      ---> handler is not notified
```

---

## 2. Handler Rules

| Rule | Explanation |
|---|---|
| Runs only on change | An `ok` task does not notify |
| Runs later | Normally after all tasks in the play finish |
| Runs once | Even if several tasks notify it |
| Runs per host | Only on hosts where a change happened |
| Runs in definition order | Not in the order of notification |

### Notify several handlers

```yaml
notify:
  - Reload Nginx
  - Show a message
```

You can also give several handlers the same `listen` topic and notify that topic.

### Run handlers immediately

```yaml
- name: Run waiting handlers now
  ansible.builtin.meta: flush_handlers
```

This is useful when a later task needs the new configuration to be active.

### Reload vs restart

| State | Meaning |
|---|---|
| `reloaded` | Reads the new configuration, usually without a full stop |
| `restarted` | Stops and starts the service |

Prefer a reload if the service supports it for your change.

### What if a task fails before the handler runs?

By default, **the notified handlers do not run on the failed host**. On the
next run, the file may already be correct, so the task reports `ok` and does
not notify the handler. The service could then keep its old configuration.

Ways to handle this:

- Run with `--force-handlers`
- Set `force_handlers: true` in the play
- Fix the problem, then reload the service manually

---

## 3. Idempotency in Playbooks

> **Running a playbook again should leave the system in the same desired
> state, without unnecessary changes.**

It makes playbooks safer to re-run and helps you notice real drift.

### Not idempotent vs idempotent

| Avoid | Prefer |
|---|---|
| `shell: echo "x" >> file` | `lineinfile` |
| `command: mkdir /opt/app` | `file` with `state: directory` |
| `command: useradd asha` | `user` with `state: present` |
| `shell: apt install nginx` | `apt` with `state: present` |

### Example: `lineinfile`

```yaml
- name: Set the application port
  ansible.builtin.lineinfile:
    path: /opt/app.conf
    regexp: '^port='
    line: port=8080
    create: true
    mode: "0644"
```

If a line starts with `port=`, it is replaced. Otherwise, the line is added.
This solves the leftover `port=9999` problem from Session 1.

### States that need care

| State | Behaviour |
|---|---|
| `present` / `started` | Changes only if needed |
| `latest` | May upgrade when a new version appears |
| `restarted` / `reloaded` | Acts every time, so it suits handlers |

---

## 4. When You Must Use `command` or `shell`

### Option 1: `creates`

```yaml
- name: Initialise the application once
  ansible.builtin.shell: echo "ready" > /opt/app-initialised
  args:
    creates: /opt/app-initialised
```

The command is skipped if the file already exists.

### Option 2: `changed_when`

```yaml
- name: Read the kernel version
  ansible.builtin.command: uname -r
  register: kernel
  changed_when: false
```

### Option 3: `failed_when`

`grep` returns `0` for a match, `1` for no match, and `2` or more for an error:

```yaml
- name: Search for a setting
  ansible.builtin.command: grep "debug=true" /etc/hosts
  register: search
  changed_when: false
  failed_when: search.rc > 1
```

> **Warning:** `changed_when: false` changes only the **reported result**. It
> does not make an unsafe command idempotent.

---

## 5. Hands-on Lab: Reload Only When Needed

Run everything on the **control node**. We will add an Nginx status page on
port 8080 and test it from inside each server.

### Step 1: Create `templates/training.conf.j2`

```nginx
server {
    listen {{ training_port }};

    location / {
        default_type text/plain;
        return 200 "{{ training_message }}\n";
    }
}
```

### Step 2: Create `handlers.yml`

```yaml
---
- name: Configure Nginx with a handler
  hosts: web
  become: true

  vars:
    training_port: 8080
    training_message: Version 1

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Copy the training configuration
      ansible.builtin.template:
        src: training.conf.j2
        dest: /etc/nginx/conf.d/training.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload Nginx

    - name: Validate the Nginx configuration
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: Run waiting handlers now
      ansible.builtin.meta: flush_handlers

    - name: Test the new page
      ansible.builtin.uri:
        url: "http://localhost:{{ training_port }}"
        return_content: true
      register: page
      until: page.status == 200 and training_message in page.content
      retries: 5
      delay: 2

    - name: Show the page
      ansible.builtin.debug:
        msg: "{{ page.content }}"

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

### Step 3: Run it twice

```bash
cd ~/ansible-lab
ansible-playbook handlers.yml
ansible-playbook handlers.yml
```

| Run | Configuration task | Handler |
|---|---|---|
| First | `changed` | Runs |
| Second | `ok` | Does not run |

The second run should show `changed=0`.

### Step 4: Change the message

```bash
ansible-playbook handlers.yml -e "training_message=Version2"
```

The file changes, so the handler runs again.

### Step 5: Create drift on one server

Run the playbook without `-e` to restore Version 1, then change only `web1`:

```bash
ansible-playbook handlers.yml

ansible web1 -b -m ansible.builtin.shell \
  -a "echo '# manual change' >> /etc/nginx/conf.d/training.conf"

ansible-playbook handlers.yml
```

The handler should run **only for web1**.

---

## 6. How to Test Idempotency

1. Run the playbook once
2. Run it again without changing anything
3. Check for `changed=0`
4. Investigate every task that still reports `changed`

> `changed=0` is a strong sign, not proof. A task using
> `changed_when: false` could be hiding a real change.

---

## 7. Common Mistakes

| Mistake | Fix |
|---|---|
| Handler name does not match | Copy the exact name into `notify` |
| Expecting a handler to run immediately | Use `flush_handlers` if needed |
| Expecting a handler to run on `ok` | It needs a `changed` result |
| Placing `notify` under module options | Line it up with the module name |
| Using `changed_when: false` to hide changes | Use it only for read-only tasks |

---

## 8. Key Takeaways

- Handlers react to changes
- They normally run once per host, after the play's tasks
- Dedicated modules are the easiest way to achieve idempotency
- `creates` can prevent a command from repeating
- Always run a playbook twice to test it

---

## 9. Quick Quiz

1. When does a handler run?
2. If three tasks notify one handler, how many times does it normally run per host?
3. What does `flush_handlers` do?
4. Does `changed_when: false` make a command idempotent?
5. Why is `state: restarted` better in a handler?

<details>
<summary>Click to see the answers</summary>

1. When notified by a changed task, normally after all tasks finish.
2. Once, unless handlers are flushed between notifications.
3. It runs all waiting handlers immediately.
4. No. It changes only the reported result.
5. In a normal task, it would restart the service on every run.

</details>

## 10. Interview Questions

1. What is the difference between a task and a handler?
2. In what order do handlers run?
3. What happens to handlers when a play fails?
4. How do you make a `shell` task idempotent?
5. What is the difference between `changed_when` and `failed_when`?

## 11. Practice Task

Write `practice-handlers.yml` that:

1. Creates `/opt/practice.conf` using `lineinfile`
2. Notifies a handler that displays "Configuration changed"
3. Runs a command only once using `creates`
4. Shows `changed=0` on the second run

---

## Session 2 Checklist

- [ ] I can write a playbook using correct YAML
- [ ] I can use variables, facts, and templates
- [ ] I can use loops and conditions
- [ ] I can use handlers
- [ ] I can test a playbook for idempotency

**Next:** Session 3 - Part A: AWS Dynamic Inventory
````

## Trainer Tips

- **Ask before each run:** "Will the handler run this time?" The predictions make the rules easy to remember.
- **Make Step 5 the highlight.** It connects drift, idempotency, and handlers in one demonstration.
- **Break the handler name on purpose**, for example `reload nginx`, and read the error together.
- **If you run short of time**, assign `failed_when`, `--force-handlers`, and `listen` as reading material.

**Session 2 is complete.** Before Session 3, make sure you can create an **IAM role** in your AWS account and attach it to the control node, as dynamic inventory needs read access to EC2.

Reply **"next"** for **Session 3, Part A: AWS Dynamic Inventory**.

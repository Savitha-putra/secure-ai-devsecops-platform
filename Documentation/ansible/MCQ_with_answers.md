## File 1: `final-exam.md`

````markdown
# Ansible Final Exam

**Total marks:** 100 | **Pass mark:** 60 | **Time:** 90 minutes (60 written + 30 practical)

**Name:** ____________________  **Date:** ____________________

| Section | Type | Marks |
|---|---|---|
| A | Multiple choice | 20 |
| B | True or false | 10 |
| C | Read and predict | 10 |
| D | Fix the code | 20 |
| E | Short answers | 20 |
| F | Practical | 20 |

> Sections A to E are closed book. In Section F, you may use `ansible-doc`.

---

## Section A: Multiple Choice (20 x 1 = 20)

**1. What is configuration drift?**
- A) Moving servers between regions
- B) A server moving away from its expected setup
- C) A slow network connection
- D) Upgrading Ansible

**2. Where is Ansible installed?**
- A) On every managed node
- B) Only on database servers
- C) On the control node
- D) On the AWS console

**3. How does Ansible connect to Linux servers by default?**
- A) SSH
- B) FTP
- C) RDP
- D) Telnet

**4. Which file lists the managed nodes?**
- A) Handler
- B) Template
- C) Vault
- D) Inventory

**5. What does `ansible.builtin.ping` check?**
- A) Internet speed
- B) Ansible connection and usable Python
- C) Open ports
- D) Disk space

**6. Which option enables privilege escalation?**
- A) `-m`
- B) `-a`
- C) `-b`
- D) `-i`

**7. Which module runs when `-m` is not given?**
- A) `command`
- B) `shell`
- C) `ping`
- D) `copy`

**8. Which module supports pipes and redirects?**
- A) `command`
- B) `file`
- C) `copy`
- D) `shell`

**9. Which configuration source has the highest priority?**
- A) `/etc/ansible/ansible.cfg`
- B) `ANSIBLE_CONFIG`
- C) `~/.ansible.cfg`
- D) `./ansible.cfg`

**10. Which variable source has the highest precedence?**
- A) Role defaults
- B) `group_vars`
- C) `host_vars`
- D) Extra vars (`-e`)

**11. Which keyword saves a task's result?**
- A) `save`
- B) `notify`
- C) `register`
- D) `output`

**12. Which module fills in variables inside a file?**
- A) `template`
- B) `copy`
- C) `file`
- D) `fetch`

**13. What is the default loop variable?**
- A) `value`
- B) `item`
- C) `loop`
- D) `key`

**14. When does a notified handler normally run?**
- A) Before all tasks
- B) Immediately
- C) After the play's tasks finish
- D) Only on the next run

**15. What does `--check` do?**
- A) Deletes old files
- B) Checks internet access
- C) Encrypts the playbook
- D) Predicts changes, where supported

**16. Which file name works with the `aws_ec2` inventory plugin?**
- A) `aws.yml`
- B) `dev.aws_ec2.yml`
- C) `ec2.ini`
- D) `inventory.txt`

**17. Which setting creates groups from AWS tags?**
- A) `keyed_groups`
- B) `compose`
- C) `regions`
- D) `hostnames`

**18. Where should easily changed role settings go?**
- A) `vars/main.yml`
- B) `meta/main.yml`
- C) `defaults/main.yml`
- D) `handlers/main.yml`

**19. Which command safely changes an encrypted file?**
- A) `ansible-vault view`
- B) `nano`
- C) `ansible-galaxy edit`
- D) `ansible-vault edit`

**20. Which tool records managed resources in a state file?**
- A) Ansible
- B) Terraform
- C) Galaxy
- D) SSH

---

## Section B: True or False (10 x 1 = 10)

| No. | Statement | T / F |
|---|---|---|
| 1 | YAML allows tabs for indentation | |
| 2 | Every `shell` task is automatically idempotent | |
| 3 | A skipped task is a failed task | |
| 4 | The private SSH key stays on the control node | |
| 5 | Ansible automatically undoes changes when a task fails | |
| 6 | `host_vars` override `group_vars` | |
| 7 | Play roles run before the play's normal `tasks` | |
| 8 | Vault automatically hides secrets in task output | |
| 9 | Ansible can create cloud resources | |
| 10 | `changed_when: false` makes any command idempotent | |

---

## Section C: Read and Predict (5 x 2 = 10)

**1.** `group_vars/web.yml` sets `color: blue`. `host_vars/web1.yml` sets
`color: green`. No other values are set. What colour do `web1` and `web2` get?

**2.** The `web` group contains `web1`, `web2`, and `web3`.
Which hosts does `'web:!web1'` select?

**3.** How many tasks succeeded **without** a change?

```text
web1 : ok=5 changed=2 unreachable=0 failed=0
```

**4.** Which users will be created?

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
  loop:
    - { name: asha, active: true }
    - { name: ravi, active: false }
    - { name: meena, active: true }
  when: item.active
```

**5.** Two tasks notify the same handler, and both report `changed`. There is
no `flush_handlers`. How many times does the handler run on that host?

---

## Section D: Fix the Code (4 x 5 = 20)

### D1. Find and fix five mistakes

```yaml
- name: Configure web servers
  host: web
  become:true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
         state: present
    -name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: running
```

### D2. Find four mistakes, then write the correct task

```yaml
- name: Create users
  ansible.builtin.user:
    name: {{ item }}
    state: present
    loop:
      - asha
      - ravi
  when: ansible_facts['distribution'] = Ubuntu
```

### D3. Find and fix five mistakes

The source file contains Jinja2 variables.

```yaml
  tasks:
    - name: Create the Nginx configuration
      ansible.builtin.copy:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: 0644
        notify: reload nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reload
```

### D4. Replace each command with a suitable module

```bash
mkdir /opt/app
useradd appuser
apt install -y git
echo "port=8080" >> /opt/app/app.conf
systemctl start nginx
```

---

## Section E: Short Answers (5 x 4 = 20)

1. Explain idempotency, with one example.
2. Describe control node, managed node, inventory, and module.
3. What is the difference between `copy` and `template`? When would you use each?
4. A host appears in the AWS dynamic inventory but is `UNREACHABLE`.
   Give four things to check.
5. Compare Ansible and Terraform, and explain how they can work together.

---

## Section F: Practical (20 marks, 30 minutes)

Write `exam.yml` for the `web` group. It must:

| No. | Requirement | Marks |
|---|---|---|
| 1 | Use the correct hosts and privilege escalation | 2 |
| 2 | Install `nginx` and `git` | 3 |
| 3 | Create users `exam1` and `exam2` using a loop | 3 |
| 4 | Create a page from a template showing the host name and a variable named `exam_title` | 4 |
| 5 | Deploy an Nginx site on port 8090 that notifies a reload handler | 4 |
| 6 | Create `/opt/exam` only on `web1` | 2 |
| 7 | Show `changed=0` on the second run | 2 |

**Submit:** your playbook, templates, and the output of the second run.

---

**Good luck! Read each question twice, and watch your indentation.**
````

## File 2: `final-exam-answer-key.md`

````markdown
# Ansible Final Exam: Answer Key

> **For trainers only.** Do not publish this file in the students' repository.

---

## Section A: Multiple Choice (20 marks)

| No. | Answer | Why |
|---|---|---|
| 1 | **B** | Drift is movement away from the expected setup |
| 2 | **C** | Managed nodes do not need Ansible |
| 3 | **A** | SSH is the usual default for Linux |
| 4 | **D** | The inventory lists hosts and groups |
| 5 | **B** | It is not an ICMP network ping |
| 6 | **C** | `-b` means become |
| 7 | **A** | `command` is the ad-hoc default |
| 8 | **D** | `shell` runs through a shell |
| 9 | **B** | The environment variable is checked first |
| 10 | **D** | Extra vars always win |
| 11 | **C** | `register` stores the result |
| 12 | **A** | `template` processes Jinja2 |
| 13 | **B** | `item` holds the current value |
| 14 | **C** | Handlers normally wait until the tasks finish |
| 15 | **D** | It is a preview, not a guarantee |
| 16 | **B** | The name must end in `aws_ec2.yml` or `aws_ec2.yaml` |
| 17 | **A** | `keyed_groups` builds groups from host details |
| 18 | **C** | Defaults are easy to override |
| 19 | **D** | It re-encrypts the file after editing |
| 20 | **B** | Terraform uses state to track resources |

---

## Section B: True or False (10 marks)

| No. | Answer | Why |
|---|---|---|
| 1 | **False** | Use spaces |
| 2 | **False** | You must make it safe to repeat |
| 3 | **False** | Its condition was not met |
| 4 | **True** | Only the public key goes on managed nodes |
| 5 | **False** | There is no automatic rollback |
| 6 | **True** | Host values are more specific |
| 7 | **True** | The order is `pre_tasks`, `roles`, `tasks`, `post_tasks` |
| 8 | **False** | Use `no_log: true` |
| 9 | **True** | Cloud modules can do this |
| 10 | **False** | It changes only the reported result |

---

## Section C: Read and Predict (10 marks)

1. `web1` is green and `web2` is blue. *(1 mark each)*
2. `web2` and `web3`. *(1 mark each)*
3. **3**, because `ok` includes changed tasks: 5 - 2 = 3.
4. `asha` and `meena`. *(1 mark each)*
5. **Once.**

---

## Section D: Fix the Code (20 marks)

### D1 (1 mark per fix)

1. `host` becomes `hosts`
2. `become:true` becomes `become: true`
3. `state` must line up with `name`
4. `-name` becomes `- name`
5. `running` becomes `started`

```yaml
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
```

### D2 (1 mark per mistake, 1 for the full task)

1. `{{ item }}` needs quotes
2. `loop` must line up with the module name
3. `=` must be `==`
4. `Ubuntu` needs quotes

```yaml
- name: Create users
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  loop:
    - asha
    - ravi
  when: ansible_facts['distribution'] == 'Ubuntu'
```

### D3 (1 mark per fix)

1. `copy` becomes `template`
2. `0644` becomes `"0644"`
3. `notify` must line up with the module name
4. `reload nginx` must match `Reload Nginx`
5. `reload` becomes `reloaded`

```yaml
  tasks:
    - name: Create the Nginx configuration
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: "0644"
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

### D4 (1 mark per task)

```yaml
- name: Create the application directory
  ansible.builtin.file:
    path: /opt/app
    state: directory
    mode: "0755"

- name: Create the application user
  ansible.builtin.user:
    name: appuser
    state: present

- name: Install Git
  ansible.builtin.apt:
    name: git
    state: present

- name: Set the port
  ansible.builtin.lineinfile:
    path: /opt/app/app.conf
    regexp: '^port='
    line: port=8080
    create: true
    mode: "0644"

- name: Start Nginx
  ansible.builtin.service:
    name: nginx
    state: started
```

Accept `copy` or `template` for the port setting if the result is idempotent.

---

## Section E: Short Answers (20 marks)

**1. Idempotency**
- Repeated runs leave the same final state *(2)*
- Valid example, such as `apt` with `state: present` making no change when the
  package is already installed *(2)*

**2. Components** *(1 mark each)*
- **Control node:** runs Ansible
- **Managed node:** system that Ansible controls
- **Inventory:** list of hosts and groups
- **Module:** code that performs a specific job

**3. `copy` vs `template`**
- `copy` transfers a file without processing Jinja2 variables *(1)*
- `template` fills in Jinja2 variables *(1)*
- Valid use for each, such as a logo and a host-specific configuration *(2)*

**4. Unreachable host** *(1 mark each, any four)*
- Correct IP address, public or private
- Security group allows port 22 from the control node
- Correct SSH user
- Correct private key and permissions
- Public key exists on the managed node
- SSH service is running

**Do not accept** a missing EC2 read permission as the main cause, because
AWS has already returned the host.

**5. Ansible vs Terraform**
- Terraform mainly provisions infrastructure *(1)*
- Ansible mainly configures systems and deploys applications *(1)*
- Terraform uses state; Ansible has no built-in equivalent *(1)*
- Terraform creates tagged servers, and Ansible finds and configures them *(1)*

---

## Section F: Practical, Sample Solution (20 marks)

Other correct solutions should receive full marks.

### `exam.yml`

```yaml
---
- name: Ansible practical exam
  hosts: web
  become: true

  vars:
    exam_title: My Ansible Exam
    exam_port: 8090

  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name:
          - nginx
          - git
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create exam users
      ansible.builtin.user:
        name: "{{ item }}"
        state: present
      loop:
        - exam1
        - exam2

    - name: Create the website directory
      ansible.builtin.file:
        path: /var/www/exam
        state: directory
        mode: "0755"

    - name: Create the web page
      ansible.builtin.template:
        src: exam.html.j2
        dest: /var/www/exam/index.html
        mode: "0644"

    - name: Configure the site
      ansible.builtin.template:
        src: exam.conf.j2
        dest: /etc/nginx/conf.d/exam.conf
        mode: "0644"
      notify: Reload Nginx

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Create a directory on web1 only
      ansible.builtin.file:
        path: /opt/exam
        state: directory
        mode: "0755"
      when: inventory_hostname == 'web1'

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

### `templates/exam.html.j2`

```html
<h1>{{ exam_title }}</h1>
<p>Server: {{ inventory_hostname }}</p>
```

### `templates/exam.conf.j2`

```nginx
server {
    listen {{ exam_port }};
    root /var/www/exam;
    index index.html;
}
```

### Trainer verification

```bash
ansible-playbook exam.yml
ansible-playbook exam.yml
ansible web -m ansible.builtin.uri -a "url=http://localhost:8090 return_content=true"
ansible web -a "id exam1"
ansible web -a "id exam2"
ansible web -a "ls -ld /opt/exam"
```

The last command should succeed on `web1` and fail on `web2`.

---

## Grade Guide

| Marks | Result | Suggested next step |
|---|---|---|
| 85-100 | Excellent | Try Molecule and CI/CD |
| 70-84 | Good | Build another role |
| 60-69 | Pass | Review weak sections |
| Below 60 | Needs practice | Repeat the labs and retake the exam |

| Weak section | Review |
|---|---|
| A or B | Key Takeaways in every part |
| C | Session 2, Parts B to D |
| D | Session 2, Parts A, C, and D |
| E | Session 1 Part B, and Session 3 Parts A and D |
| F | Session 2 labs and Session 3 Part B |
````

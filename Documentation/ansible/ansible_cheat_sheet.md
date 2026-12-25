## File 3: `ansible-cheat-sheet.md`

````markdown
# Ansible Cheat Sheet

> **Remember:** **Inventory** = who | **Module** = tool | **Task** = one step | **Playbook** = full plan

## 1. Must-Know Commands

| I want to... | Command |
|---|---|
| Check the version | `ansible --version` |
| View my hosts | `ansible-inventory --graph` |
| Test connections | `ansible all -m ansible.builtin.ping` |
| Read module help | `ansible-doc ansible.builtin.copy` |
| Check syntax | `ansible-playbook site.yml --syntax-check` |
| Preview changes | `ansible-playbook site.yml --check --diff` |
| Run a playbook | `ansible-playbook site.yml` |
| Run on one host | `ansible-playbook site.yml --limit web1` |
| Override a variable | `ansible-playbook site.yml -e "port=8080"` |
| Debug a problem | `ansible-playbook site.yml -vvv` |

**Safe order:** Syntax -> Preview -> One host -> All hosts -> Run again

## 2. Ad-hoc Commands

```text
ansible  <hosts>  -b  -m <module>  -a "<options>"
```

```bash
ansible web -a "uptime"
ansible web -b -m ansible.builtin.apt -a "name=nginx state=present"
ansible web -b -m ansible.builtin.service -a "name=nginx state=restarted"
```

`-b` become root | `-m` module | `-a` options | `-i` inventory | `-K` ask for sudo password

## 3. Inventory and Patterns

```ini
[web]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[web:vars]
ansible_user=ubuntu
```

| Pattern | Meaning |
|---|---|
| `all` | Everyone |
| `'web:db'` | web **or** db |
| `'web:&dev'` | web **and** dev |
| `'web:!web1'` | web **except** web1 |

## 4. Playbook Template

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  vars:
    packages: [nginx, git]

  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present
        update_cache: true

    - name: Create the configuration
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

## 5. Popular Modules

All names below start with `ansible.builtin.`

| Job | Module | Common state or option |
|---|---|---|
| Packages | `apt`, `dnf` | `present`, `absent`, `latest` |
| Services | `service` | `started`, `stopped`, `reloaded` |
| Files and folders | `file` | `directory`, `touch`, `absent` |
| Copy as it is | `copy` | `src`, `dest`, `mode` |
| Copy with variables | `template` | `src`, `dest`, `mode` |
| Edit one line | `lineinfile` | `regexp`, `line` |
| Users | `user` | `present`, `absent` |
| Test a website | `uri` | `url`, `status_code` |
| Print a message | `debug` | `msg`, `var` |

**Choose in this order:** Dedicated module -> `command` -> `shell`

## 6. Task Keywords

| Keyword | Think of it as | Example |
|---|---|---|
| `loop` | Repeat | `loop: [asha, ravi]` |
| `when` | If | `when: app_env == 'prod'` |
| `register` | Save the result | `register: result` |
| `notify` | Ring the bell | `notify: Reload Nginx` |
| `until` | Keep trying | `until: result.status == 200` |
| `no_log` | Hide details | `no_log: true` |
| `changed_when` | Define a change | `changed_when: false` |

These keywords line up with the **module name**, not its options.

## 7. Variable Priority (Simplified)

```text
Role defaults < group_vars < host_vars < play vars < role vars < extra vars (-e)
   weakest                                                        strongest
```

**Memory trick:** More specific usually wins, and `-e` always wins.

| Useful value | Gives you |
|---|---|
| `inventory_hostname` | Name in the inventory |
| `ansible_facts['distribution']` | Operating system |
| `ansible_facts['default_ipv4']['address']` | Main IP address |
| `{{ port \| default(80) }}` | Fallback value |

## 8. Roles, Galaxy, and Vault

| Role folder | Remember |
|---|---|
| `tasks` | What to do |
| `handlers` | What to do after a change |
| `defaults` | Easy to override |
| `vars` | Hard to override |
| `templates` / `files` | With variables / without variables |

**Run order:** `pre_tasks` -> `roles` -> `tasks` -> `post_tasks`

```bash
ansible-galaxy role init webserver --init-path roles
ansible-galaxy install -r requirements.yml

ansible-vault create vars/vault.yml
ansible-vault edit vars/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

## 9. Read the Result

| Status | Meaning | What to do |
|---|---|---|
| `ok` | Task succeeded | Nothing |
| `changed` | A change was made or reported | Expected on the first run |
| `skipped` | Condition was false | Usually nothing |
| `failed` | Task had an error | Read the message |
| `unreachable` | Connection failed | Check SSH, IP, key, and firewall |

## 10. Five YAML Rules

1. Use **spaces**, never tabs
2. Add a space after `:` and `-`
3. Keep related items lined up
4. Quote values that start with `{{`
5. Quote file modes, such as `"0644"`

## 11. Ansible or Terraform?

**Terraform builds the house. Ansible sets up the rooms.**

## Golden Rules

- Run every playbook **twice** and look for `changed=0`
- Test on **one host** first
- Never put **plain-text secrets** in Git
- Use **clear names** for every task
````

## Trainer Tips

- **Keep the answer key in a private repository**, as students can find it even in the history of a public one.
- **Set up fresh managed nodes for Section F**, or remove earlier lab files, so old configurations don't affect results.
- **To shorten the exam**, use Sections A to D as a 60-mark written test and assign the practical as homework.
- **Print the cheat sheet in two columns** with a small font if you want it on a single sheet of paper.

Would you like the **GitHub README with links to every part** next?

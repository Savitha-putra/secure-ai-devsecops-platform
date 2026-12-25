Assistant: Below is **Session 3, Part D**, the final part of the module. Save it as `session-3/part-d.md`.

````markdown
# Session 3 - Part D: Ansible vs Terraform and Final Project

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** All earlier parts

## Learning Objectives

By the end of this part, you will be able to:

- Compare Ansible and Terraform
- Choose the right tool for a task
- Explain how the two tools work together
- Build a project using inventory, roles, variables, handlers, and Vault

## Suggested Timing

| Topic | Time |
|---|---|
| Ansible vs Terraform | 8 min |
| Final project | 17 min |
| Module review and cleanup | 5 min |

---

# Topic 1: Ansible vs Terraform

## 1. The Simple Difference

> **Terraform is mainly used to create infrastructure.
> Ansible is mainly used to configure it.**

**Analogy:** Terraform constructs the house. Ansible sets up the furniture,
lights, and appliances.

| Feature | Terraform | Ansible |
|---|---|---|
| Main purpose | Provision infrastructure | Configure systems and deploy apps |
| Language | HCL | YAML |
| Style | Declarative | Ordered tasks, often with declarative modules |
| State file | Yes | No built-in equivalent |
| Order of work | Based on dependencies | Top to bottom |
| Preview | `terraform plan` | `--check --diff`, where supported |
| Remove resources | `terraform destroy` | Write tasks for removal |
| Typical connection | Provider APIs | SSH, WinRM, or APIs |

### What is Terraform state?

Terraform records the resources it manages in a **state file**. It uses this
to plan updates and removals. Ansible normally checks the target system
during each run instead.

> **Security:** Terraform state can contain secrets. Store it securely and
> do not commit it to Git.

---

## 2. Which Tool Should I Use?

| Task | Usual choice |
|---|---|
| Create a VPC, subnets, and EC2 instances | Terraform |
| Install and configure Nginx | Ansible |
| Create an RDS database | Terraform |
| Patch 50 existing servers | Ansible |
| Remove a complete test environment | Terraform, if it created it |
| Update servers in a specific order | Ansible |

The tools overlap. Ansible can create cloud resources, and Terraform can pass
startup scripts to servers. Choose the tool that makes the work easiest to
maintain.

---

## 3. Using Them Together

```text
Terraform ---> creates tagged EC2 instances
                         |
                         v
AWS dynamic inventory ---> finds them by tag
                         |
                         v
Ansible ---> configures the servers
```

Terraform reading example (not part of today's lab):

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name        = "web3"
    Project     = "ansible-lab"
    Role        = "web"
    Environment = "dev"
  }
}
```

These tags match the filters in our `aws_ec2.yml`. With suitable SSH and
network access, Ansible could configure this server **without an inventory edit**.

---

# Topic 2: Final Project

## 4. Project Goal

Configure two web servers with one command.

| Requirement | Concept used |
|---|---|
| Find the servers | Dynamic inventory |
| Install common tools and create a user | `common` role |
| Deploy the website | `webserver` role and handler |
| Set the page title | Group and host variables |
| Deploy a secret configuration | Vault and template |
| Confirm that the site works | `uri` and `until` |

### Project structure

```text
ansible-lab/
|-- ansible.cfg
|-- aws_ec2.yml
|-- final.yml
|-- requirements.yml
|-- group_vars/web.yml
|-- host_vars/web1.yml
|-- roles/
|   |-- common/
|   `-- webserver/
|-- templates/db.conf.j2
`-- vars/vault.yml
```

---

## 5. Build the Project

Run everything on the **control node**.

### Step 1: Create the `common` role

Skip this step if you completed it as homework in Part B.

```bash
cd ~/ansible-lab
ansible-galaxy role init common --init-path roles
```

`roles/common/defaults/main.yml`:

```yaml
---
common_user: trainee
common_packages:
  - git
  - curl
  - tree
```

`roles/common/tasks/main.yml`:

```yaml
---
- name: Install common packages
  ansible.builtin.apt:
    name: "{{ common_packages }}"
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Create the common user
  ansible.builtin.user:
    name: "{{ common_user }}"
    shell: /bin/bash
    state: present
```

### Step 2: Set the page title

Add this line to `group_vars/web.yml`:

```yaml
webserver_title: Ansible Final Project
```

If `host_vars/web1.yml` still sets `webserver_title`, `web1` keeps its
special title. This shows variable precedence.

### Step 3: Create `final.yml`

```yaml
---
- name: Final project
  hosts: web
  become: true

  vars_files:
    - vars/vault.yml

  vars:
    db_user: "{{ vault_db_user }}"
    db_password: "{{ vault_db_password }}"

  pre_tasks:
    - name: Check that the server runs Ubuntu
      ansible.builtin.assert:
        that:
          - ansible_facts['distribution'] == 'Ubuntu'
        fail_msg: "This project supports Ubuntu only"

  roles:
    - role: common
    - role: webserver

  tasks:
    - name: Deploy the database configuration
      ansible.builtin.template:
        src: db.conf.j2
        dest: /etc/training-db.conf
        owner: root
        group: root
        mode: "0600"
      no_log: true

  post_tasks:
    - name: Test the website
      ansible.builtin.uri:
        url: "http://localhost:{{ webserver_port }}"
        return_content: true
      register: site_result
      until: site_result.status == 200 and webserver_title in site_result.content
      retries: 5
      delay: 2

    - name: Show the result
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} is ready: {{ webserver_title }}"
```

### Step 4: Check the project

```bash
ansible-inventory -i aws_ec2.yml --graph
ansible-playbook -i aws_ec2.yml final.yml --syntax-check --ask-vault-pass
ansible-playbook -i aws_ec2.yml final.yml --list-tasks --ask-vault-pass
```

### Step 5: Test one server, then run on all

```bash
ansible-playbook -i aws_ec2.yml final.yml --limit web1 --ask-vault-pass
ansible-playbook -i aws_ec2.yml final.yml --ask-vault-pass
```

### Step 6: Test idempotency

```bash
ansible-playbook -i aws_ec2.yml final.yml --ask-vault-pass
```

You should see `changed=0` and `failed=0` for both servers.

---

## 6. Project Checklist

- [ ] Dynamic inventory shows both servers
- [ ] Both roles run successfully
- [ ] Each website shows the expected title
- [ ] The secret is encrypted in the project
- [ ] The second run shows `changed=0`
- [ ] No private keys or vault passwords are in Git

### Extra challenges

1. Add `serial: 1` to the play to update one server at a time
2. Add tags to the roles and run only `webserver`
3. Launch `web3` with the correct AWS tags, add the SSH key, and run the project
4. Run `ansible-lint` and fix the findings

---

# Topic 3: Module Review

## 7. Quick Revision

| Concept | Remember it as |
|---|---|
| Inventory | Who to manage |
| Module | Tool that does the work |
| Playbook | Written instructions |
| Variable | Reusable value |
| Loop | Repeat |
| Condition | Decide |
| Handler | React to a change |
| Role | Reusable package |
| Galaxy | Share and download |
| Vault | Encrypt secrets |

---

## 8. Final Quiz

1. Which tool uses a state file by default: Ansible or Terraform?
2. Can Ansible create cloud resources?
3. How can Ansible find servers created by Terraform?
4. In the project, which run first: roles or `post_tasks`?
5. What does `changed=0` on a second run suggest?

<details>
<summary>Click to see the answers</summary>

1. Terraform.
2. Yes, using suitable modules.
3. By using dynamic inventory with matching tags.
4. Roles.
5. The playbook is likely idempotent.

</details>

## 9. Interview Questions

1. When would you choose Terraform instead of Ansible?
2. How can Terraform and Ansible work together?
3. How would you organise a large Ansible project?
4. How would you safely run a playbook in production?
5. Describe an Ansible project you have built.

---

## 10. AWS Cleanup

Save your work to Git first, without any secrets. Then:

1. Terminate `control`, `web1`, `web2`, and any extra instances
2. Check for leftover EBS volumes and Elastic IPs
3. Delete `managed-sg` first, then `control-sg`
4. Delete `ansible-control-role` and the `AnsibleInventoryRead` policy
5. Delete the `ansible-lab` key pair if you no longer need it

> **Warning:** Termination is permanent. Check the instance names and region
> before you confirm.

---

## 11. What to Learn Next

- **Molecule:** test roles
- **ansible-lint:** check code quality
- **CI/CD:** run playbooks from Jenkins or GitHub Actions
- **AWX or Ansible Automation Platform:** web interface, scheduling, and access control
- **Terraform:** provision infrastructure as code

**Congratulations! You have completed Module 5: Configuration Automation using Ansible.**
````

## Trainer Tips

- **Start with a sorting game:** call out tasks such as "create a VPC" or "patch servers", and let students answer "Terraform" or "Ansible".
- **Prepare the `common` role in advance** for students who missed the homework, as the project has the tightest timing.
- **Let students explain the final output** and name the concept behind each task.
- **Finish cleanup together** so nobody leaves AWS resources running.

**All 3 sessions and 12 parts are now complete.** I can also create a **GitHub README with links to every part**, a **final exam with an answer key**, or a **one-page Ansible cheat sheet**. Which would you like first?

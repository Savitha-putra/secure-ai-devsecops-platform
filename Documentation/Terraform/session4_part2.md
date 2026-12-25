Assistant: Below is **Session 4, Part B**, the final part of the Terraform module. Save it as `terraform/session-4/part-b.md`.

# Session 4 - Part B: Final Project and Cleanup

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** The `13-tf-ansible` project from Part A, with both servers running

## Learning Objectives

By the end of this part, you will be able to:

- Find Terraform-built servers using AWS dynamic inventory
- Configure them with an Ansible role
- Add a server without editing an inventory
- Decide which tool should fix a problem
- Remove all course resources safely

## Suggested Timing

| Topic | Time |
|---|---|
| Dynamic inventory | 5 min |
| Role and deployment | 10 min |
| Scale and fix drift | 7 min |
| Cleanup and review | 8 min |

---

## 1. Project Overview

```text
Terraform ---> tagged EC2 servers
                      |
              Role=web, Project=tf-ansible
                      |
Ansible dynamic inventory ---> webserver role ---> website
```

| Requirement | Concept used |
|---|---|
| Network and servers | Terraform module and `for_each` |
| Shared state | S3 with native locking |
| Find the servers | AWS tags and dynamic inventory |
| Configure Nginx | Ansible role, templates, and handler |
| Add a server | One new line in a Terraform map |

> **Cost:** This project uses up to three EC2 instances and public IPv4
> addresses. **Complete the cleanup in section 6.**

---

## 2. Set Up Dynamic Inventory

### Step 1: Prepare the terminal

```bash
cd ~/terraform-lab/13-tf-ansible/ansible
export AWS_PROFILE=terraform-lab
export TF_VAR_ssh_cidr="$(curl -4 -s https://checkip.amazonaws.com)/32"
```

If you destroyed the servers after Part A, run
`terraform -chdir=../terraform apply` first.

### Step 2: Install the requirements

```bash
pipx inject ansible-core boto3 botocore
ansible-galaxy collection install amazon.aws
```

This assumes that you installed `ansible-core` with pipx.

### Step 3: Create `aws_ec2.yml`

```yaml
---
plugin: amazon.aws.aws_ec2

regions:
  - ap-south-1

filters:
  tag:Project: tf-ansible
  tag:Role: web
  instance-state-name: running

hostnames:
  - tag:Name

keyed_groups:
  - key: tags.Role
    prefix: ""
    separator: ""

compose:
  ansible_host: public_ip_address
```

We use the **public** IP because Ansible runs outside the VPC.

### Step 4: Make it the default

In `ansible.cfg`, change the inventory line:

```ini
inventory = ./aws_ec2.yml
```

```bash
ansible-inventory --graph
ansible web -m ansible.builtin.ping
```

You should see `web1` and `web2` in the `web` group.

---

## 3. Create the Ansible Role

### Step 1: Create the folders

```bash
mkdir -p roles/webserver/{defaults,handlers,tasks,templates}
```

### Step 2: `roles/webserver/defaults/main.yml`

```yaml
---
webserver_message: Built by Terraform, configured by Ansible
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

- name: Configure the default site
  ansible.builtin.template:
    src: default.conf.j2
    dest: /etc/nginx/sites-available/default
    owner: root
    group: root
    mode: "0644"
  notify: Reload Nginx

- name: Create the web page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: "0644"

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

### Step 5: `roles/webserver/templates/default.conf.j2`

```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/html;
    index index.html;
    add_header X-Configured-By "Ansible";

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Step 6: `roles/webserver/templates/index.html.j2`

```html
<h1>{{ webserver_message }}</h1>
<p>Server: {{ inventory_hostname }}</p>
<p>Instance type: {{ instance_type }}</p>
```

`instance_type` comes from AWS through the dynamic inventory.

### Step 7: `site.yml` in the `ansible` folder

```yaml
---
- name: Wait until the servers are ready
  ansible.builtin.import_playbook: ready.yml

- name: Configure the web servers
  hosts: web
  become: true

  roles:
    - role: webserver

  post_tasks:
    - name: Test the website from the control node
      ansible.builtin.uri:
        url: "http://{{ public_ip_address }}"
        return_content: true
      register: site_result
      until: site_result.status == 200 and inventory_hostname in site_result.content
      retries: 5
      delay: 3
      delegate_to: localhost
      become: false

    - name: Show the website address
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }}: http://{{ public_ip_address }}"
```

`delegate_to: localhost` runs the test on your machine. This checks Nginx
**and** the security group.

---

## 4. Deploy and Scale

### Step 1: Deploy twice

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml
ansible-playbook site.yml
```

The second run should show `changed=0`. Open the displayed addresses in a browser.

### Step 2: Add a third server

In `terraform/variables.tf`, add one line to the `servers` default:

```hcl
    web3 = "t3.micro"
```

```bash
terraform -chdir=../terraform plan
```

```text
Plan: 2 to add, 0 to change, 1 to destroy.
```

**Why is one item destroyed?** The generated `inventory.ini` file is replaced
because its content changes. Confirm that **no EC2 instance** is destroyed.

```bash
terraform -chdir=../terraform apply
ansible-inventory --graph
ansible-playbook site.yml
```

`web3` appears automatically and receives the same configuration.
**You changed one line and got one more working web server.**

### Step 3: Use one deployment script

Create `deploy.sh` in the `13-tf-ansible` folder:

```bash
#!/usr/bin/env bash
set -euo pipefail

cd "$(dirname "$0")"

terraform -chdir=terraform init
terraform -chdir=terraform apply

cd ansible
ansible-playbook site.yml
```

```bash
cd ..
chmod +x deploy.sh
./deploy.sh
```

`set -euo pipefail` stops the script when a command fails, so Ansible does not
run after a failed Terraform apply. Terraform still asks for approval.

---

## 5. Which Tool Fixes the Problem?

Change a web page by hand:

```bash
cd ansible
ansible web1 -b -m ansible.builtin.shell \
  -a "echo 'Changed by hand' > /var/www/html/index.html"

terraform -chdir=../terraform plan
```

Terraform shows `No changes`, because it does not manage files inside the server.

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
```

Ansible finds the difference and restores the page on `web1`.

| What changed? | Tool that fixes it |
|---|---|
| Web page or Nginx configuration | Ansible |
| Security group rule or instance tag | Terraform |
| Server was deleted | Terraform first, then Ansible |

---

## 6. Clean Up Everything

> **Warning:** These steps permanently delete resources. Check the account,
> folder, and plan before typing `yes`.

### Step 1: Destroy the project

```bash
cd ~/terraform-lab/13-tf-ansible/terraform
terraform destroy
terraform state list
```

The final command should show nothing. Ansible needs no separate removal,
because its configuration was on the deleted servers.

### Step 2: Check the earlier labs

```bash
cd ~/terraform-lab
for DIR in 02-web 08-modules 12-import 11-environments/live/dev 11-environments/live/prod; do
  echo "== $DIR"
  terraform -chdir="$DIR" state list || true
done
```

If a project still lists managed resources, run `terraform destroy` in it.
A "no state file" message is fine for a project you never applied.

### Step 3: Delete the state bucket last

> Continue only if **no project still needs this bucket**. Deleting it also
> deletes every saved state version.

In `00-bootstrap/main.tf`, change the bucket resource to:

```hcl
resource "aws_s3_bucket" "state" {
  bucket        = "tf-state-lab-${data.aws_caller_identity.current.account_id}"
  force_destroy = true
}
```

This removes the safety lock and allows a bucket containing objects to be deleted.

```bash
cd ~/terraform-lab/00-bootstrap
terraform apply
terraform destroy
```

**Why apply first?** Terraform must record `force_destroy` in its state before
the destroy can use it.

### Step 4: Final checks

- [ ] No lab EC2 instances, volumes, or VPCs remain in `ap-south-1`
- [ ] No lab S3 buckets remain
- [ ] Any training access key has been deleted
- [ ] The lab SSH key has been removed from `~/.ssh`
- [ ] AWS Billing shows no unexpected charges; new charges can appear later

---

## 7. Module Review

| Concept | Remember it as |
|---|---|
| Provider | Contractor |
| Resource | Something to build |
| Data source | Look something up |
| State | Hotel register |
| Backend | Where the register is kept |
| Lock | Fitting room door |
| Variable, local, output | Order, prepare, serve |
| Module | Cookie cutter |
| Import | Add a guest to the register |

### Safe workflow

```text
fmt -> validate -> plan -> review -> apply -> plan again
```

---

## 8. Final Quiz

1. How does Ansible find `web3` without an inventory edit?
2. Why did Terraform not notice the changed web page?
3. Which tool runs first if a server has been deleted?
4. Why is the state bucket deleted last?
5. What does `changed=0` on a second Ansible run suggest?

<details>
<summary>Click to see the answers</summary>

1. Its AWS tags match the dynamic inventory filters.
2. Terraform does not manage that file.
3. Terraform, to create the server. Ansible then configures it.
4. Other projects need their state before they can be destroyed.
5. The playbook is likely idempotent.

</details>

## 9. Interview Questions

1. Describe a project in which you used Terraform and Ansible together.
2. How would you add servers to this design?
3. How would you separate dev and prod in this project?
4. How would you run this workflow in a CI/CD pipeline?
5. What would you improve before using this project in production?

## 10. Extra Challenges

1. Add `serial: 1` so that Ansible updates one server at a time
2. Store a sample secret using Ansible Vault
3. Create a separate prod environment with its own state key
4. Add HTTPS through an Application Load Balancer and an ACM certificate
5. Replace SSH access with AWS Systems Manager Session Manager

These challenges may create extra charges, so clean up afterwards.

---

## Terraform Module Checklist

- [ ] I can explain providers, resources, state, and modules
- [ ] I can plan, apply, and destroy safely
- [ ] I can use S3 state with native locking
- [ ] I can use variables, locals, outputs, and modules
- [ ] I can provision with Terraform and configure with Ansible
- [ ] I have removed all lab resources

**Congratulations! You have completed the Terraform module.**

## Trainer Tips

- **Provide the Ansible role ready-made**, as it is close to the one students built in the Ansible module. Spend the time on dynamic inventory and scaling.
- **Make adding `web3` the highlight.** One changed line leads to a new, fully configured server.
- **Ask "Which tool fixes this?"** before running either command in section 5.
- **Do the cleanup together**, and don't let anyone delete the state bucket until every other project is destroyed.
- **If you run short of time**, demonstrate `deploy.sh` yourself and assign the extra challenges as homework.

**All 4 sessions and 14 parts of the Terraform module are now complete.** Would you like a **Terraform final exam with an answer key** and a **one-page cheat sheet**, like the ones for Ansible? I can also create a **GitHub README** linking both modules.

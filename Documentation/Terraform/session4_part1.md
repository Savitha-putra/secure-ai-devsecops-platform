Assistant: Below is **Session 4, Part A**. Save it as `terraform/session-4/part-a.md`.

# Session 4 - Part A: Integrating Terraform with Ansible

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Terraform Session 3, the Ansible module, and the S3 state bucket

## Learning Objectives

By the end of this part, you will be able to:

- Explain how Terraform and Ansible share the work
- Compare ways to connect the two tools
- Create servers that are ready for Ansible
- Generate an Ansible inventory from Terraform
- Wait for new servers before configuring them

## Suggested Timing

| Topic | Time |
|---|---|
| Roles and integration methods | 8 min |
| Lab: write the Terraform code | 10 min |
| Lab: apply and connect | 9 min |
| Recap and quiz | 3 min |

---

## 1. Who Does What?

> **Terraform builds the house. Ansible sets up the rooms.**

| Terraform | Ansible |
|---|---|
| VPC and subnets | Packages |
| Security groups | Configuration files |
| EC2 instances | Users and services |
| SSH key pair in AWS | Application deployment |

**Give each setting one owner.** If both tools manage the same setting, each
may undo the other's work.

---

## 2. The Handover

```text
Terraform apply ---> servers exist
                         |
                 host names and IPs      <-- the handover
                         |
                  Ansible inventory
                         |
              Wait until servers are ready
                         |
                  Ansible playbook
```

Ansible needs four things: **an address, a user, a key, and network access.**

---

## 3. Ways to Connect Them

| Method | How it works | Good for |
|---|---|---|
| **Generated inventory** | Terraform writes an inventory file | Small projects and learning |
| **Dynamic inventory** | Ansible finds servers by AWS tags | Teams and changing servers |
| **Terraform outputs** | A script reads `terraform output -json` | Custom pipelines |
| **`local-exec`** | Terraform starts Ansible | Last resort |

We use a generated inventory now and a dynamic inventory in Part B.

### Why not run Ansible with `local-exec`?

- It normally runs only when its resource is **created**
- Terraform's plan cannot show what the playbook will change
- A playbook failure can mark the resource as **tainted**, so Terraform plans
  to replace it
- Rerunning only Ansible becomes harder

**Better:** run Terraform and Ansible as two separate steps.

---

## 4. Hands-on Lab

> **Cost:** This lab creates two EC2 instances and two public IPv4 addresses,
> which may cost money. Clean up when you finish.

Run everything on your **own Ubuntu, WSL, or macOS machine**, which is now the
Ansible control node. In WSL, work in your Linux home folder, not `/mnt/c`.

### Step 1: Check the tools

```bash
terraform version
ansible --version
```

If Ansible is missing, install it with `pipx install ansible-core`.

### Step 2: Create the project

```bash
mkdir -p ~/terraform-lab/13-tf-ansible/terraform/modules
mkdir -p ~/terraform-lab/13-tf-ansible/ansible
cd ~/terraform-lab/13-tf-ansible/terraform

cp ../../01-first/.gitignore ../.gitignore
echo "ansible/inventory.ini" >> ../.gitignore
cp -r ../../08-modules/modules/network modules/
export AWS_PROFILE=terraform-lab
```

```text
13-tf-ansible/
|-- terraform/     Infrastructure
`-- ansible/       Configuration
```

### Step 3: Create an SSH key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/tf_ansible -C "tf-ansible-lab"
```

For this short lab, an empty passphrase is acceptable. Terraform will read
only the **public** key, so the private key never enters the state.

### Step 4: Create `versions.tf`

This command fills in your state bucket name:

```bash
STATE_BUCKET=$(terraform -chdir=../../00-bootstrap output -raw bucket_name)

cat > versions.tf <<EOF
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }

  backend "s3" {
    bucket       = "$STATE_BUCKET"
    key          = "tf-ansible/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project   = "tf-ansible"
      ManagedBy = "Terraform"
    }
  }
}
EOF
```

### Step 5: Create `variables.tf`

```hcl
variable "ssh_cidr" {
  description = "IPv4 range allowed to use SSH, such as 203.0.113.10/32"
  type        = string

  validation {
    condition     = can(cidrhost(var.ssh_cidr, 0)) && var.ssh_cidr != "0.0.0.0/0"
    error_message = "Enter a valid CIDR range. Do not open SSH to everyone."
  }
}

variable "servers" {
  description = "Web servers and their instance types"
  type        = map(string)
  default = {
    web1 = "t3.micro"
    web2 = "t3.micro"
  }
}
```

### Step 6: Create `main.tf`

```hcl
module "network" {
  source = "./modules/network"

  name           = "tf-ansible"
  vpc_cidr       = "10.0.0.0/16"
  public_subnets = { a = "10.0.1.0/24" }
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_key_pair" "ansible" {
  key_name   = "tf-ansible-lab"
  public_key = file(pathexpand("~/.ssh/tf_ansible.pub"))
}

resource "aws_security_group" "web" {
  name        = "tf-ansible-web"
  description = "Web and SSH access"
  vpc_id      = module.network.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = var.ssh_cidr
  from_port         = 22
  to_port           = 22
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

resource "aws_instance" "web" {
  for_each = var.servers

  ami                    = data.aws_ami.ubuntu.id
  instance_type          = each.value
  subnet_id              = module.network.public_subnet_ids["a"]
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = aws_key_pair.ansible.key_name

  metadata_options {
    http_tokens = "required"
  }

  tags = {
    Name        = each.key
    Role        = "web"
    Environment = "dev"
  }

  lifecycle {
    ignore_changes = [ami]
  }
}
```

- There is **no `user_data`**. Installing Nginx is now Ansible's job.
- The `Role` tag will help the dynamic inventory in Part B.
- `ignore_changes = [ami]` stops a newer image from replacing these servers.

### Step 7: Create the inventory template

**`inventory.tftpl`**

```text
[web]
%{ for name, ip in servers ~}
${name} ansible_host=${ip}
%{ endfor ~}
```

**`inventory.tf`**

```hcl
resource "local_file" "inventory" {
  filename        = "${path.module}/../ansible/inventory.ini"
  file_permission = "0644"

  content = templatefile("${path.module}/inventory.tftpl", {
    servers = { for name, server in aws_instance.web : name => server.public_ip }
  })
}

output "server_ips" {
  value = { for name, server in aws_instance.web : name => server.public_ip }
}
```

### Step 8: Apply

```bash
export TF_VAR_ssh_cidr="$(curl -4 -s https://checkip.amazonaws.com)/32"
echo "$TF_VAR_ssh_cidr"

terraform init
terraform fmt
terraform validate
terraform apply
```

The plan should show `13 to add`:

| Group | Count |
|---|---|
| Network module | 5 |
| Key pair | 1 |
| Security group and rules | 4 |
| Servers | 2 |
| Inventory file | 1 |

View the handover file:

```bash
cat ../ansible/inventory.ini
```

```ini
[web]
web1 ansible_host=<PUBLIC_IP>
web2 ansible_host=<PUBLIC_IP>
```

**Terraform wrote the Ansible inventory for you.**

### Step 9: Configure Ansible

```bash
cd ../ansible
```

**`ansible.cfg`**

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
private_key_file = ~/.ssh/tf_ansible

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=accept-new
```

`accept-new` trusts a server's key on the first connection, but rejects a
**changed** key later. For stricter security, verify the first key as well.

### Step 10: Wait for the servers

"Created" does not always mean "ready". SSH and first-boot tasks need time.

**`ready.yml`**

```yaml
---
- name: Wait for new servers
  hosts: web
  gather_facts: false

  tasks:
    - name: Wait for an SSH connection
      ansible.builtin.wait_for_connection:
        timeout: 300

    - name: Wait for first-boot setup to finish
      ansible.builtin.command: cloud-init status --wait
      register: cloud_init
      changed_when: false
      failed_when: cloud_init.rc not in [0, 2]

    - name: Test Ansible
      ansible.builtin.ping:
```

- `gather_facts: false` is needed because gathering facts would try to connect
  before the wait begins.
- Exit code `2` means that cloud-init finished with a recoverable problem.

```bash
ansible-playbook ready.yml
ansible web -a "hostname"
```

Both servers should show `failed=0` and `unreachable=0`.

**The handover is complete: Terraform built the servers, and Ansible can manage them.**

---

## 5. Continue or Pause?

**Continuing to Part B now:** keep the servers running.

**Stopping for the day:** destroy them, then apply again before Part B.

```bash
cd ../terraform
terraform destroy
```

In a new terminal, set `AWS_PROFILE` and `TF_VAR_ssh_cidr` again.

---

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| SSH connection times out | Has your public IP changed? Set `TF_VAR_ssh_cidr` again and apply |
| `Permission denied (publickey)` | User `ubuntu`, key path, and key pair |
| `Host key verification failed` | An IP may have been reused; verify the server, then run `ssh-keygen -R <IP>` |
| `No hosts matched` | Are you in the `ansible` folder? Does `inventory.ini` exist? |
| Ansible ignores `ansible.cfg` | Do not work in a world-writable folder |
| Inventory has old IPs | Run `terraform apply` again |
| `InvalidKeyPair.Duplicate` | A key pair named `tf-ansible-lab` already exists; choose another name |

---

## 7. Key Takeaways

- Terraform provisions, and Ansible configures
- The inventory is the bridge between them
- Run the two tools as separate steps
- Wait for new servers before configuring them
- Keep private keys out of Terraform configuration and state

---

## 8. Quick Quiz

1. Which tool should install Nginx in this design?
2. What information passes from Terraform to Ansible?
3. Why is `local-exec` a last resort?
4. Why does `ready.yml` turn off fact gathering?
5. Which SSH key does Terraform send to AWS?

<details>
<summary>Click to see the answers</summary>

1. Ansible.
2. Host names and IP addresses, through the inventory.
3. It hides Ansible's changes from the plan, and normally runs only at creation.
4. Gathering facts needs a connection, which may not be ready yet.
5. The public key.

</details>

## 9. Interview Questions

1. How do Terraform and Ansible work together?
2. How can you pass Terraform's results to Ansible?
3. What are the disadvantages of provisioners?
4. How do you handle servers that are created but not ready?
5. When would you choose dynamic inventory over a generated file?

## 10. Practice Task

1. Add `[web:vars]` to the template, with `app_env=dev`
2. Display `app_env` on both servers using the `debug` module
3. Add `web3` to `servers`, and run **only a plan**
4. Explain why the inventory file must be replaced in that plan
5. Use `terraform output -json server_ips` to display the addresses as JSON

---

**Next:** Session 4 - Part B: Final Project and Cleanup

## Trainer Tips

- **Start with a sorting game:** call out "VPC", "Nginx", "firewall rule", and "user account", and let students answer "Terraform" or "Ansible".
- **Provide `main.tf` ready-made.** Most of it is familiar from earlier parts, so spend the time on the inventory template and handover.
- **Make Step 8 the highlight.** Open `inventory.ini` as soon as the apply finishes to show the bridge between the tools.
- **Check for changing IP addresses.** VPNs and some office networks can cause SSH timeouts, so test this in the training room beforehand.
- **If you run short of time**, explain `local-exec` briefly and assign the practice task as homework.

Reply **"next"** for **Session 4, Part B: Final Project and Cleanup**. It completes the Terraform module with dynamic inventory, an Ansible role, scaling to a third server, and full cleanup.

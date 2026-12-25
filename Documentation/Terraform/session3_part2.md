Assistant: Below is **Session 3, Part B**. Save it as `terraform/session-3/part-b.md`.

# Session 3 - Part B: Creating Terraform Modules

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 3 - Part A

## Learning Objectives

By the end of this part, you will be able to:

- Explain root and child modules
- Create modules with inputs and outputs
- Pass values from one module to another
- Create several copies of a module
- Move existing resources into a module safely

## Suggested Timing

| Topic | Time |
|---|---|
| Module basics | 6 min |
| Inputs, outputs, and data flow | 5 min |
| Hands-on lab | 15 min |
| Recap and quiz | 4 min |

---

## 1. What Is a Module?

> **A module is a folder of Terraform files that work together.**

**Analogy:** A cookie cutter. Make the shape once, then use it many times
with different toppings.

| Term | Meaning |
|---|---|
| **Root module** | The folder where you run Terraform |
| **Child module** | A module called by another module |

| Without modules | With modules |
|---|---|
| Copy and paste code | Call the same code again |
| Fix a bug in many places | Fix it once |
| Each team builds differently | Teams share one standard |

---

## 2. A Module Is Like a Function

| Function | Module |
|---|---|
| Parameters | `variable` blocks |
| Body | Resources and locals |
| Return values | `output` blocks |

```hcl
module "network" {
  source   = "./modules/network"   # Where the code is
  name     = "shop"                # Inputs
  vpc_cidr = "10.0.0.0/16"
}
```

Read a result with `module.<NAME>.<OUTPUT>`, such as `module.network.vpc_id`.

> A parent **cannot** read a child's resources directly. It sees only the
> child's outputs.

---

## 3. How Do Modules Share Data?

```text
              Root module
             /           \
   module.network      module.web
        |                   ^
        +-- outputs --> inputs
        vpc_id, subnet IDs
```

Child modules do not talk to each other directly. The root module passes one
module's outputs to another module's inputs. These references also set the
creation order.

---

## 4. Hands-on Lab: Build Two Modules

The main lab uses **plan only**. Applying it is optional.

### Step 1: Create the folders

```bash
mkdir -p ~/terraform-lab/08-modules
cd ~/terraform-lab/08-modules
mkdir -p modules/network modules/web-server/templates
cp ../01-first/.gitignore .
export AWS_PROFILE=terraform-lab
```

```text
08-modules/
|-- main.tf
|-- outputs.tf
|-- versions.tf
`-- modules/
    |-- network/
    |   |-- main.tf
    |   |-- outputs.tf
    |   |-- variables.tf
    |   `-- versions.tf
    `-- web-server/
        |-- main.tf
        |-- outputs.tf
        |-- variables.tf
        |-- versions.tf
        `-- templates/user-data.sh.tftpl
```

---

### Step 2: Module 1 - Network

**`modules/network/versions.tf`**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
```

Copy this same file to `modules/web-server/versions.tf`:

```bash
cp modules/network/versions.tf modules/web-server/versions.tf
```

**`modules/network/variables.tf`**

```hcl
variable "name" {
  description = "Prefix for resource names"
  type        = string
}

variable "vpc_cidr" {
  description = "IPv4 range for the VPC"
  type        = string
}

variable "public_subnets" {
  description = "Map of subnet names to IPv4 ranges"
  type        = map(string)
}
```

**`modules/network/main.tf`**

```hcl
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true

  tags = {
    Name = "${var.name}-vpc"
  }
}

resource "aws_subnet" "public" {
  for_each = var.public_subnets

  vpc_id                  = aws_vpc.this.id
  cidr_block              = each.value
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.name}-${each.key}"
  }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = {
    Name = "${var.name}-igw"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = {
    Name = "${var.name}-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  for_each = aws_subnet.public

  subnet_id      = each.value.id
  route_table_id = aws_route_table.public.id
}
```

`this` is a common local name when a module has one main resource of a type.

**`modules/network/outputs.tf`**

```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.this.id
}

output "public_subnet_ids" {
  description = "Map of subnet names to IDs"
  value       = { for name, subnet in aws_subnet.public : name => subnet.id }

  depends_on = [aws_route_table_association.public]
}
```

**Why `depends_on` here?** Anything that uses these subnet IDs also waits for
the internet route. Our server needs that route to download Nginx.

---

### Step 3: Module 2 - Web Server

**`modules/web-server/variables.tf`**

```hcl
variable "name" {
  description = "Name of the web server"
  type        = string
}

variable "vpc_id" {
  description = "VPC for the security group"
  type        = string
}

variable "subnet_id" {
  description = "Subnet for the server"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "message" {
  description = "Message on the web page"
  type        = string
  default     = "Hello from a module!"
}
```

**`modules/web-server/templates/user-data.sh.tftpl`**

```bash
#!/bin/bash
apt-get update
apt-get install -y nginx
echo "<h1>${message}</h1>" > /var/www/html/index.html
```

**`modules/web-server/main.tf`**

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_security_group" "this" {
  name        = "${var.name}-sg"
  description = "Web access for ${var.name}"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.this.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.this.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

resource "aws_instance" "this" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.instance_type
  subnet_id                   = var.subnet_id
  vpc_security_group_ids      = [aws_security_group.this.id]
  user_data_replace_on_change = true

  user_data = templatefile("${path.module}/templates/user-data.sh.tftpl", {
    message = var.message
  })

  metadata_options {
    http_tokens = "required"
  }

  tags = {
    Name = var.name
  }

  depends_on = [aws_vpc_security_group_egress_rule.all]
}
```

**`modules/web-server/outputs.tf`**

```hcl
output "instance_id" {
  description = "ID of the server"
  value       = aws_instance.this.id
}

output "url" {
  description = "Address of the website"
  value       = "http://${aws_instance.this.public_ip}"
}
```

---

### Step 4: Root module

Copy the provider settings from Session 1:

```bash
cp ../02-web/versions.tf .
```

**`main.tf`**

```hcl
module "network" {
  source = "./modules/network"

  name     = "module-lab"
  vpc_cidr = "10.0.0.0/16"

  public_subnets = {
    a = "10.0.1.0/24"
    b = "10.0.2.0/24"
  }
}

module "web" {
  source = "./modules/web-server"

  name      = "module-lab-web"
  vpc_id    = module.network.vpc_id
  subnet_id = module.network.public_subnet_ids["a"]
}
```

**`outputs.tf`**

```hcl
output "website_url" {
  value = module.web.url
}
```

### Step 5: Plan

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
```

```text
Plan: 11 to add, 0 to change, 0 to destroy.
```

| Module | Resources |
|---|---|
| Network | 7: VPC, 2 subnets, gateway, route table, 2 associations |
| Web server | 4: security group, 2 rules, instance |

Notice the longer addresses, such as `module.web.aws_instance.this`.

### Step 6: Reuse the module

Replace the `web` module block with:

```hcl
module "web" {
  source   = "./modules/web-server"
  for_each = {
    shop = { subnet = "a", message = "Welcome to the shop" }
    blog = { subnet = "b", message = "Welcome to the blog" }
  }

  name      = "module-lab-${each.key}"
  vpc_id    = module.network.vpc_id
  subnet_id = module.network.public_subnet_ids[each.value.subnet]
  message   = each.value.message
}
```

Replace the output with:

```hcl
output "website_urls" {
  value = { for name, server in module.web : name => server.url }
}
```

```bash
terraform fmt
terraform plan
```

```text
Plan: 15 to add, 0 to change, 0 to destroy.
```

**A second complete web server, without copying any resource code.**

### Step 7: Apply (optional)

> **Cost:** This creates two EC2 instances and two public IPv4 addresses.

```bash
terraform apply
terraform output website_urls
```

Allow time for Nginx to install, then open both URLs. When finished:

```bash
terraform destroy
```

---

## 5. Moving Existing Resources into a Module

Moving code into a module changes its address. Without a `moved` block,
Terraform plans to destroy the old object and create a new one.

```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
```

Add one for each resource that moves, then check that the plan shows no
unexpected destruction.

---

## 6. What Makes a Good Module?

| Do | Avoid |
|---|---|
| Give it one clear purpose | One module that builds everything |
| Add descriptions and types | Unexplained inputs |
| Use sensible defaults | Dozens of required inputs |
| Output values callers need | Outputting secrets |
| Declare `required_providers` | A `provider` block in a reusable module |
| Add a `README.md` with an example | Making users guess |

**Why no `provider` block?** The root module should choose the region and
account. Child modules normally inherit the default provider configuration.

> **Do you always need a module?** No. Wrapping a single simple resource often
> adds complexity without much benefit.

---

## 7. Common Mistakes

| Problem | Fix |
|---|---|
| `Module not installed` | Run `terraform init` |
| `source = "modules/network"` | Start local paths with `./` or `../` |
| `Missing required argument` | Pass every input that has no default |
| `Unsupported attribute` | Add the value to the child module's outputs |
| Template file is not found | Use `path.module` in the path |
| Using `var.vpc_id` that belongs to another module | Pass it through the root module |

---

## 8. Key Takeaways

- Every Terraform folder is a module
- Variables are inputs, and outputs are results
- The root module connects child modules
- `for_each` can create several copies of a module
- Use `moved` when moving existing resources into a module

---

## 9. Quick Quiz

1. What is the root module?
2. How do you read the output `vpc_id` from `module.network`?
3. Can the root module directly read a resource inside a child module?
4. Which command do you run after adding a module?
5. Where should the `provider` block normally be?

<details>
<summary>Click to see the answers</summary>

1. The folder in which you run Terraform.
2. `module.network.vpc_id`.
3. No. The child must provide an output.
4. `terraform init`.
5. In the root module.

</details>

## 10. Interview Questions

1. What is a Terraform module, and why would you use one?
2. How do two child modules share data?
3. How do you create several copies of a module?
4. How do you move an existing resource into a module?
5. What makes a module easy to reuse?

## 11. Practice Task

1. Add a third website named `docs` in subnet `b`, and predict the plan
2. Pass `instance_type` separately for each website
3. Validate that `name` in the web server module is not empty
4. Add an output containing all instance IDs
5. Write a `README.md` for the network module, with an example

<details>
<summary>Click to see the answer to task 1</summary>

The plan has **19** resources to add, because each web server adds 4.

</details>

---

**Next:** Session 3 - Part C: Registry Modules and Versioning

## Trainer Tips

- **Provide the module files ready-made.** There is too much code to type in 15 minutes. Let students write the root `main.tf` themselves, as connecting modules is the main skill.
- **Draw the data flow first:** the network's outputs go up to the root, then down to the web server's inputs.
- **Make Step 6 the highlight.** Going from 11 to 15 resources with a few new lines shows the value of modules.
- **Break it on purpose:** remove the `vpc_id` output from the network module and let students read the error.
- **If you run short of time**, skip the optional apply and assign the practice task as homework.

Reply **"next"** for **Session 3, Part C: Registry Modules and Versioning**.

Assistant: Below is **Session 1, Part C**. Save it as `terraform/session-1/part-c.md`.

# Session 1 - Part C: Resources, Data Sources, and Dependencies

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 1 - Part B

## Learning Objectives

By the end of this part, you will be able to:

- Write resource and data blocks
- Connect resources using references
- Explain implicit and explicit dependencies
- Write code for a network, firewall, and web server
- Preview the result with `terraform plan`

## Suggested Timing

| Topic | Time |
|---|---|
| HCL and resources | 6 min |
| Data sources | 4 min |
| References and dependencies | 6 min |
| Hands-on lab | 11 min |
| Recap and quiz | 3 min |

---

## 1. HCL Basics

```hcl
resource "aws_vpc" "main" {      # Block with two labels
  cidr_block = "10.0.0.0/16"     # Argument = value

  tags = {                       # Map
    Name = "main-vpc"
  }
}
```

| Type | Example |
|---|---|
| String | `"t3.micro"` |
| Number | `80` |
| Boolean | `true` |
| List | `["a", "b"]` |
| Map | `{ Name = "web" }` |

Comments start with `#`. Unlike YAML, indentation does not change the
meaning, but `terraform fmt` keeps it neat.

---

## 2. Resources

> **A resource block describes one or more objects that Terraform should manage.**

| Term | Meaning | Example |
|---|---|---|
| **Argument** | A value you set | `cidr_block` |
| **Attribute** | A value you can read | `id`, `arn` |

**Analogy:** On a passport application, you fill in your name (argument).
The office gives you a passport number (attribute).

AWS chooses some attributes, such as an ID, only after creation. The plan
shows them as `(known after apply)`.

---

## 3. Data Sources

> **A data source reads information without managing the object.**

| | `resource` | `data` |
|---|---|---|
| Purpose | Create and manage | Read |
| Analogy | Build a house | Look up an address |
| Address | `aws_vpc.main` | `data.aws_ami.ubuntu` |

**Common use:** finding the latest Ubuntu image, because AMI IDs differ
between regions and change over time.

---

## 4. References and Dependencies

### 4.1 Implicit dependency

```hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

The subnet refers to the VPC, so Terraform creates the **VPC first**.
The order of blocks in your files does not matter.

### 4.2 Explicit dependency

Use `depends_on` when a real dependency exists but no reference shows it:

```hcl
depends_on = [aws_route_table_association.public]
```

**Example:** Our server downloads Nginx when it starts, so its internet route
must be ready first. Nothing else in the server block mentions that route.

> Prefer references. Use `depends_on` only for hidden dependencies.

### 4.3 The dependency graph

```text
VPC --+--> Subnet -----------+--> Route association --+
      +--> Internet gateway  |                        |
      |        +--> Route table --^                   +--> EC2
      +--> Security group --> Rules ------------------+
```

This is simplified. Terraform creates independent resources in parallel, with
up to 10 operations at once by default. Destroy uses the reverse order.

---

## 5. What Are We Building?

```text
Internet
   |
Internet gateway
   |
+--------------- VPC 10.0.0.0/16 ---------------+
|   +------ Public subnet 10.0.1.0/24 ------+   |
|   |   Security group: allow port 80       |   |
|   |        EC2: Ubuntu + Nginx            |   |
|   +---------------------------------------+   |
+-----------------------------------------------+
```

| Component | Analogy |
|---|---|
| VPC | Private housing estate |
| Subnet | One street |
| Internet gateway | Main gate |
| Route table | Road signs |
| Security group | Security guard |
| EC2 instance | House |

---

## 6. Hands-on Lab: Write the Code

We **write and plan** now. We will create the resources in Part D.

### Step 1: Create the project

```bash
mkdir -p ~/terraform-lab/02-web
cd ~/terraform-lab/02-web
cp ../01-first/.gitignore .
export AWS_PROFILE=terraform-lab
```

### Step 2: `versions.tf`

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"

  default_tags {
    tags = {
      Project   = "terraform-lab"
      ManagedBy = "Terraform"
    }
  }
}
```

`default_tags` adds these tags to AWS resources that support them.

### Step 3: `network.tf`

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true

  tags = {
    Name = "lab-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "lab-public"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "lab-igw"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "lab-public-rt"
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

### Step 4: `security.tf`

```hcl
resource "aws_security_group" "web" {
  name        = "lab-web-sg"
  description = "Allow web traffic"
  vpc_id      = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  description       = "HTTP from the internet"
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  description       = "All outbound IPv4 traffic"
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```

- `-1` means all protocols.
- Port 80 is public because this is a demo website. Port 22 stays closed,
  because this lab does not need SSH.

### Step 5: `compute.tf`

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data_replace_on_change = true
  user_data                   = <<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    echo "<h1>Hello from Terraform!</h1>" > /var/www/html/index.html
  EOF

  metadata_options {
    http_tokens = "required"
  }

  tags = {
    Name = "lab-web"
  }

  depends_on = [
    aws_route_table_association.public,
    aws_vpc_security_group_egress_rule.all
  ]
}
```

| Setting | Meaning |
|---|---|
| `owners` | Trust only images published by Canonical |
| `user_data` | Script that runs on first boot |
| `user_data_replace_on_change` | Replace the server if the script changes |
| `http_tokens = "required"` | Require the safer IMDSv2 metadata service |

### Step 6: `outputs.tf`

```hcl
output "website_url" {
  value = "http://${aws_instance.web.public_ip}"
}
```

`${ }` places a value inside a string.

### Step 7: Check and plan

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

Look for this line:

```text
Plan: 9 to add, 0 to change, 0 to destroy.
```

### Step 8: Read the plan

Find these items in the output:

- [ ] `+` beside every resource
- [ ] `(known after apply)` beside the IDs
- [ ] The AMI ID found by the data source
- [ ] Port 80 in the ingress rule

**Why 9, not 10?** The AMI is a data source, so it is read, not created.

### Step 9: View the dependencies

```bash
terraform graph
```

This prints the graph as text in DOT format, which tools such as Graphviz can draw.

---

## 7. Common Mistakes

| Mistake | Fix |
|---|---|
| `vpc_id = "aws_vpc.main.id"` | Remove the quotes, or it becomes plain text |
| `aws_ami.ubuntu.id` for a data source | Use `data.aws_ami.ubuntu.id` |
| Fixed resource IDs in the code | Use references |
| Two resources with the same type and local name | Give each a unique local name |
| Adding `depends_on` everywhere | Let references create the order |
| Two resources that refer to each other | Break the cycle, for example with separate rules |

> **Good to know:** With `most_recent = true`, a newer AMI can cause a future
> plan to **replace** the server. In production, pin a tested AMI ID.

---

## 8. Key Takeaways

- Resources manage objects, and data sources read information
- You set arguments and read attributes
- References connect resources and set their order
- Block order in the files does not matter
- Use `depends_on` only for hidden dependencies

---

## 9. Quick Quiz

1. What is the address of `resource "aws_vpc" "main"`?
2. What does `(known after apply)` mean?
3. How does Terraform know to create the VPC before the subnet?
4. Does a data source count as a resource to add?
5. When should you use `depends_on`?

<details>
<summary>Click to see the answers</summary>

1. `aws_vpc.main`.
2. The value will be available only after the change is made.
3. The subnet refers to `aws_vpc.main.id`.
4. No.
5. When a real dependency is not visible through a reference.

</details>

## 10. Interview Questions

1. What is the difference between a resource and a data source?
2. Explain implicit and explicit dependencies.
3. How does Terraform decide the order of creation?
4. What is `user_data`, and when does it run?
5. Why is hardcoding an AMI ID across regions a problem?

## 11. Practice Task

Write the code and run **only** `terraform plan`:

1. Add a second subnet, `10.0.2.0/24`, named `lab-public-2`
2. Associate it with the public route table
3. Predict the new number of resources before planning
4. Add an output for the AMI ID
5. Put quotes around one reference, read the result, and fix it

Remove the extra subnet and association before Part D.

<details>
<summary>Click to see the expected count</summary>

**11.** The subnet and its association add two resources.

</details>

---

**Next:** Session 1 - Part D: Core Commands - Plan, Apply, and Destroy


## Trainer Tips

- **Draw the network first**, then point to each component as you add its block.
- **Provide `network.tf` ready-made** if typing is slow. Spend the time on references and dependencies instead.
- **Ask, "What must exist before this?"** for each resource. Students will build the dependency graph themselves.
- **Show the quoted reference mistake live**, as it is very common among beginners.
- **If you run short of time**, skip `terraform graph` and assign the practice task as homework.

Reply **"next"** for **Session 1, Part D: Core Commands**, where students will create, change, replace, and destroy this web server.

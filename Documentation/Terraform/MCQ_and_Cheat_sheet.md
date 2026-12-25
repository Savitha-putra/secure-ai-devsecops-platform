Assistant: These four files complete both modules. Keep the answer key separate from the student material.

## File 1: `terraform/final-exam.md`

# Terraform Final Exam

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

> Sections A to E are closed book. In Section F, you may use the Terraform
> documentation. **No AWS resources are needed.**

---

## Section A: Multiple Choice (20 x 1 = 20)

**1. What does declarative mean?**
- A) You write every step in order
- B) You describe the result you want
- C) You use only the AWS console
- D) You write code in Python

**2. What does a provider do?**
- A) Stores state
- B) Formats code
- C) Lets Terraform work with a platform's API
- D) Creates Git branches

**3. Which command downloads providers and modules?**
- A) `terraform init`
- B) `terraform plan`
- C) `terraform fmt`
- D) `terraform show`

**4. What does `~> 6.0` allow?**
- A) Only 6.0
- B) Any version
- C) Only 6.0.x
- D) 6.0 or newer, but below 7.0

**5. Which file should be committed to Git?**
- A) `terraform.tfstate`
- B) `.terraform.lock.hcl`
- C) A saved plan file
- D) The `.terraform/` folder

**6. What does `-/+` mean in a plan?**
- A) Update in place
- B) Read a data source
- C) Destroy, then create a replacement
- D) No change

**7. What does a `data` block do?**
- A) Reads information
- B) Creates a database
- C) Deletes a resource
- D) Locks state

**8. What is the default name of the local state file?**
- A) `state.json`
- B) `main.tf`
- C) `backend.tf`
- D) `terraform.tfstate`

**9. Which setting enables S3 native locking?**
- A) `encrypt = true`
- B) `dynamodb_table = "locks"`
- C) `use_lockfile = true`
- D) `lock = "s3"`

**10. What is added to the state file's name to make the S3 lock file's name?**
- A) `.lock.hcl`
- B) `.tflock`
- C) `.backup`
- D) `.tfplan`

**11. Which variable source has the highest precedence?**
- A) Default
- B) `TF_VAR_` environment variable
- C) `terraform.tfvars`
- D) `-var`

**12. How do you read a local named `prefix`?**
- A) `local.prefix`
- B) `locals.prefix`
- C) `var.prefix`
- D) `output.prefix`

**13. Which types does `for_each` accept?**
- A) A number
- B) A list only
- C) A map or a set of strings
- D) A boolean

**14. Which block helps rename a resource without recreating it?**
- A) `import`
- B) `moved`
- C) `data`
- D) `output`

**15. What is the root module?**
- A) The folder where you run Terraform
- B) A module run by the root user
- C) The first registry module
- D) The state bucket

**16. How do you select version `v1.2.0` of a Git module?**
- A) `version = "v1.2.0"`
- B) `tag = "v1.2.0"`
- C) `git = "v1.2.0"`
- D) `?ref=v1.2.0` in the source

**17. Which command moves existing state to a new backend?**
- A) `terraform init -reconfigure`
- B) `terraform init -migrate-state`
- C) `terraform state rm`
- D) `terraform apply -replace`

**18. What does import do?**
- A) Copies a resource to another region
- B) Downloads a provider
- C) Connects an existing object to a resource address
- D) Restores deleted servers

**19. What creates an implicit dependency?**
- A) A reference to another resource
- B) A comment
- C) The order of the files
- D) An output description

**20. How can Ansible find Terraform-built servers without an inventory edit?**
- A) By reading `.terraform.lock.hcl`
- B) With `terraform fmt`
- C) With `ansible-vault`
- D) With dynamic inventory and matching AWS tags

---

## Section B: True or False (10 x 1 = 10)

| No. | Statement | T / F |
|---|---|---|
| 1 | `terraform plan -refresh-only` changes AWS resources | |
| 2 | `sensitive = true` encrypts a value in state | |
| 3 | Terraform automatically rolls back a failed apply | |
| 4 | The order of blocks in `.tf` files does not control creation order | |
| 5 | `.terraform.lock.hcl` locks module versions | |
| 6 | A backend block can use input variables | |
| 7 | `terraform state rm` deletes the real object | |
| 8 | Dev and prod should have separate state | |
| 9 | `prevent_destroy` still works after its resource block is deleted | |
| 10 | A parent module reads a child's results through outputs | |

---

## Section C: Read and Predict (5 x 2 = 10)

**1.** `instance_type` has these values. Which one is used, and why?

```text
Default                 : t3.micro
TF_VAR_instance_type    : t3.small
terraform.tfvars        : t3.medium
```

**2.** `environment` is `"dev"`. What does each expression return?

```hcl
var.environment == "prod" ? 3 : 1
cidrsubnet("10.0.0.0/16", 8, 5)
```

**3.** A plan shows this. What will happen to the server, and which argument
causes it?

```text
-/+ resource "aws_instance" "web" {
      ~ ami = "ami-111" -> "ami-222" # forces replacement
```

**4.** A resource uses `count` with `["web", "app", "db"]`. You remove `"app"`.
Which two resource indexes are affected?

**5.** You run `terraform state rm aws_instance.web`, but keep its code.
What happens to the real server, and what will the next plan propose?

---

## Section D: Fix the Code (4 x 5 = 20)

### D1. Find and fix five mistakes

The AMI is found by a data source named `ubuntu`.

```hcl
resource "aws_instance" {
  ami           = aws_ami.ubuntu.id
  instance_type = "var.instance_type"
  subnet_id     = aws_subnet.public

  tags {
    Name = "web"
  }
}
```

### D2. Repair the backend

```hcl
terraform {
  backend "s3" {
    bucket         = var.state_bucket
    key            = "shop/dev/terraform.tfstate"
    region         = "ap-south-1"
    encrypt        = false
    dynamodb_table = "terraform-locks"
  }
}
```

1. Fix the three problems, using native locking. *(3)*
2. Which command moves existing local state to this backend? *(1)*
3. In which Terraform version did S3 native locking become generally available? *(1)*

### D3. Fix the loop, then rename the resource

```hcl
variable "buckets" {
  type    = list(string)
  default = ["logs", "data"]
}

resource "aws_s3_bucket" "this" {
  for_each = var.buckets
  bucket   = "exam-12345-${count.index}"
}

output "names" {
  value = aws_s3_bucket.this[*].bucket
}
```

1. Find and fix three mistakes. *(3)*
2. Write the block needed to rename `aws_s3_bucket.this` to
   `aws_s3_bucket.app` safely. *(2)*

### D4. Fix the modules

The network module requires `name` and `vpc_cidr`, and has an output named
`vpc_id`. The web module requires only `vpc_id`.

```hcl
module "network" {
  source   = "modules/network"
  version  = "1.0.0"
  vpc_cidr = "10.0.0.0/16"
}

module "web" {
  source = "./modules/web-server"
  vpc_id = module.network.aws_vpc.this.id
}
```

1. Find and fix four mistakes. *(4)*
2. Which command must you run after adding a module? *(1)*

---

## Section E: Short Answers (5 x 4 = 20)

1. What is Terraform state, and why must it be protected?
2. Explain how S3 native locking works, and why teams need it.
3. Compare `count` and `for_each`. When would you use each?
4. What is drift? Give two ways to handle it.
5. Explain how Terraform and Ansible work together. Why is `local-exec` not
   the best way to connect them?

---

## Section F: Practical (20 marks, 30 minutes)

Create a project that writes one configuration file for each server.
Use the `hashicorp/local` provider.

| No. | Requirement | Marks |
|---|---|---|
| 1 | Set `required_version` and `required_providers` | 2 |
| 2 | Add `environment`, and allow only `dev` or `prod` | 3 |
| 3 | Add `servers`, a map of names to ports: web = 80, api = 8080 | 2 |
| 4 | Create a local named `name_prefix`, such as `exam-dev` | 2 |
| 5 | Create a child module that writes a file, with inputs and an output | 5 |
| 6 | Call the module for every server using `for_each` | 3 |
| 7 | Output a map of server names to file paths | 2 |
| 8 | Show `No changes` on a plan after the apply | 1 |

**Example file:** `output/exam-dev-web.conf`

```text
name=web
port=80
```

**Submit:** your `.tf` files, the output map, and the final plan result.

---

**Good luck! Read the plan before you type `yes`.**
````

## File 2: `terraform-final-exam-answer-key.md`

````markdown
# Terraform Final Exam: Answer Key

> **For trainers only.** Store this file in a private repository.

---

## Section A: Multiple Choice (20 marks)

| No. | Answer | Why |
|---|---|---|
| 1 | **B** | You describe the result, and Terraform works out the steps |
| 2 | **C** | Providers communicate with platforms |
| 3 | **A** | `init` prepares the working folder |
| 4 | **D** | Only the last written number can increase |
| 5 | **B** | It keeps provider versions consistent |
| 6 | **C** | The old object is destroyed first |
| 7 | **A** | Data sources read information |
| 8 | **D** | This is the local backend's default |
| 9 | **C** | Native locking is off by default |
| 10 | **B** | The lock object ends in `.tflock` |
| 11 | **D** | Command-line values are strongest in this list |
| 12 | **A** | Declare with `locals`, read with `local.` |
| 13 | **C** | Convert a list with `toset` |
| 14 | **B** | It changes the address without recreating the object |
| 15 | **A** | Every Terraform folder is a module |
| 16 | **D** | `version` works only with registry modules |
| 17 | **B** | It copies state to the new location |
| 18 | **C** | Import does not make a copy |
| 19 | **A** | References set the order |
| 20 | **D** | The inventory plugin finds servers by tag |

---

## Section B: True or False (10 marks)

| No. | Answer | Why |
|---|---|---|
| 1 | **False** | It only previews state updates |
| 2 | **False** | It hides normal output only |
| 3 | **False** | Completed changes remain |
| 4 | **True** | Dependencies control the order |
| 5 | **False** | It locks providers |
| 6 | **False** | Use fixed values or `-backend-config` |
| 7 | **False** | It only stops tracking the object |
| 8 | **True** | This limits the effect of a mistake |
| 9 | **False** | The rule is deleted with the block |
| 10 | **True** | Child resources are not directly visible |

---

## Section C: Read and Predict (10 marks)

1. `t3.medium` *(1)*, because `terraform.tfvars` overrides environment
   variables and defaults *(1)*.
2. `1` *(1)* and `"10.0.5.0/24"` *(1)*.
3. The server is destroyed and then replaced *(1)*. The `ami` argument
   causes it *(1)*.
4. Index `1` changes from app to db *(1)*. Index `2` is removed *(1)*.
5. The real server keeps running *(1)*. The plan proposes to create a new
   one *(1)*.

---

## Section D: Fix the Code (20 marks)

### D1 (1 mark per fix)

1. Add a local name, such as `"web"`
2. Add `data.` before `aws_ami`
3. Remove the quotes around `var.instance_type`
4. Add `.id` to the subnet reference
5. Change `tags {` to `tags = {`

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  subnet_id     = aws_subnet.public.id

  tags = {
    Name = "web"
  }
}
```

### D2

**1.** Use a fixed bucket name, set `encrypt = true`, and replace
`dynamodb_table` with `use_lockfile`. *(1 mark each)*

```hcl
terraform {
  backend "s3" {
    bucket       = "my-state-bucket"
    key          = "shop/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Also accept leaving out `bucket` and supplying it with `-backend-config`.

**2.** `terraform init -migrate-state` *(1)*

**3.** Terraform 1.11 *(1)*

### D3

**1.** Add `toset`, use `each.key`, and use a `for` expression.
*(1 mark each)*

```hcl
resource "aws_s3_bucket" "this" {
  for_each = toset(var.buckets)
  bucket   = "exam-12345-${each.key}"
}

output "names" {
  value = [for b in aws_s3_bucket.this : b.bucket]
}
```

Also accept changing the variable's type to `set(string)`.

**2.** After changing the resource label to `app` *(2)*:

```hcl
moved {
  from = aws_s3_bucket.this
  to   = aws_s3_bucket.app
}
```

References to the resource must use the new name too.

### D4

**1.** *(1 mark each)*

- Start the local path with `./`
- Remove `version`, because this is a local module
- Add the required `name` input
- Use the output `module.network.vpc_id`

```hcl
module "network" {
  source   = "./modules/network"
  name     = "exam"
  vpc_cidr = "10.0.0.0/16"
}

module "web" {
  source = "./modules/web-server"
  vpc_id = module.network.vpc_id
}
```

**2.** `terraform init` *(1)*

---

## Section E: Short Answers (20 marks)

**1. State**
- Records the objects Terraform manages *(1)*
- Connects code addresses to real objects *(1)*
- Can contain secrets in plain text *(1)*
- Losing or damaging it can cause duplicate or incorrect changes *(1)*

**2. Native locking**
- Terraform creates a `.tflock` object before working *(1)*
- A conditional write succeeds only if the lock does not exist *(1)*
- Terraform removes the lock when it finishes *(1)*
- It prevents two people from changing the same state at once *(1)*

**3. `count` and `for_each`**
- `count` identifies copies by number *(1)*
- `for_each` identifies items by key *(1)*
- Use `count` for identical copies or an on/off switch *(1)*
- Use `for_each` for named items with their own settings *(1)*

**4. Drift**
- A difference between code and real infrastructure, usually caused by an
  outside change *(2)*
- Any two: apply to restore the code's settings, update the code to accept the
  change, or use a narrow `ignore_changes` *(2)*

**5. Terraform with Ansible**
- Terraform provisions the infrastructure *(1)*
- Ansible configures the servers *(1)*
- An inventory passes server details between them *(1)*
- A valid `local-exec` problem, such as running only at creation, hiding
  Ansible's changes from the plan, or marking the resource as tainted *(1)*

---

## Section F: Practical, Sample Solution (20 marks)

Give full marks to other correct solutions.

### `modules/config-file/main.tf`

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = ">= 2.5"
    }
  }
}

variable "filename" {
  description = "Path of the file"
  type        = string
}

variable "content" {
  description = "Content of the file"
  type        = string
}

resource "local_file" "this" {
  filename = var.filename
  content  = var.content
}

output "path" {
  description = "Path of the created file"
  value       = local_file.this.filename
}
```

### Root `main.tf`

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "Environment must be dev or prod."
  }
}

variable "servers" {
  description = "Server names and ports"
  type        = map(number)
  default = {
    web = 80
    api = 8080
  }
}

locals {
  name_prefix = "exam-${var.environment}"
}

module "config" {
  source   = "./modules/config-file"
  for_each = var.servers

  filename = "${path.root}/output/${local.name_prefix}-${each.key}.conf"
  content  = "name=${each.key}\nport=${each.value}\n"
}

output "files" {
  value = { for name, config in module.config : name => config.path }
}
```

### Trainer verification

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform apply
cat output/exam-dev-web.conf
cat output/exam-dev-api.conf
terraform output files
terraform plan
terraform plan -var="environment=test"
terraform destroy
```

- The first apply should show `2 added`.
- The plan after the apply should show `No changes`.
- The plan with `environment=test` should fail validation.

---

## Grade Guide

| Marks | Result | Suggested next step |
|---|---|---|
| 85-100 | Excellent | Add CI/CD and Terraform tests |
| 70-84 | Good | Build another reusable module |
| 60-69 | Pass | Review weak sections |
| Below 60 | Needs practice | Repeat the labs and retake the exam |

| Weak section | Review |
|---|---|
| A or B | Key Takeaways in every part |
| C | Session 1 Part D, Session 2 Parts A to C, and Session 3 Part A |
| D | Session 1 Part C, Session 2 Part D, and Session 3 Parts A and B |
| E | Session 2 Parts C and D, Session 3 Parts A and D, and Session 4 Part A |
| F | Session 2 Parts A and B, and Session 3 Parts A and B |
````

## File 3: `terraform/terraform-cheat-sheet.md`


# Terraform Cheat Sheet

> **Remember:** **Provider** = contractor | **Resource** = thing to build |
> **State** = register | **Module** = cookie cutter

## 1. Daily Workflow

```text
init -> fmt -> validate -> plan -> REVIEW -> apply -> plan again
```

| I want to... | Command |
|---|---|
| Prepare the folder | `terraform init` |
| Format the code | `terraform fmt -recursive` |
| Check the code | `terraform validate` |
| Preview changes | `terraform plan` |
| Save a plan | `terraform plan -out=app.tfplan` |
| Apply the saved plan | `terraform apply app.tfplan` |
| Make changes | `terraform apply` |
| Preview removal | `terraform plan -destroy` |
| Remove everything managed here | `terraform destroy` |
| Practise expressions | `terraform console` |
| Read one output | `terraform output -raw NAME` |

## 2. Read the Plan

| Symbol | Meaning | Care |
|---|---|---|
| `+` | Create | Low |
| `~` | Update in place | Medium |
| `-` | Destroy | **High** |
| `-/+` | Destroy, then create | **High** |
| `+/-` | Create, then destroy | **High** |

**Before typing `yes`:** Right account? Right folder? Anything destroyed?

## 3. Starter Template

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  backend "s3" {
    bucket       = "my-state-bucket"
    key          = "shop/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

## 4. Main Blocks

| Block | Purpose | How to read it |
|---|---|---|
| `resource` | Create and manage | `aws_vpc.main.id` |
| `data` | Look up | `data.aws_ami.ubuntu.id` |
| `variable` | Input | `var.name` |
| `locals` | Prepare | `local.name` |
| `output` | Result | `module.NAME.OUTPUT` from a parent |
| `module` | Reuse | `module.NAME` |

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "prod"], var.environment)
    error_message = "Use dev or prod."
  }
}

locals {
  prefix = "shop-${var.environment}"
}

output "prefix" {
  value = local.prefix
}
```

## 5. Variable Priority

```text
default < TF_VAR_ < terraform.tfvars < *.auto.tfvars < -var / -var-file
weakest                                                 strongest
```

## 6. Expressions

| Need | Example |
|---|---|
| If / else | `var.env == "prod" ? 3 : 1` |
| Text with a value | `"web-${var.env}"` |
| Make a list | `[for n in var.names : upper(n)]` |
| Make a map | `{ for n in var.names : n => length(n) }` |
| Combine maps | `merge(local.tags, { Name = "web" })` |
| Calculate a subnet | `cidrsubnet("10.0.0.0/16", 8, 1)` |
| Fill in a template | `templatefile("app.tftpl", { port = 80 })` |

## 7. `count` or `for_each`?

| | `count` | `for_each` |
|---|---|---|
| Think of it as | Numbered seats | Name cards |
| Input | Number | Map or set of strings |
| Current item | `count.index` | `each.key`, `each.value` |
| Address | `web[0]` | `web["shop"]` |
| Best for | Identical copies, on/off | Named items |

## 8. State

| Command | Meaning |
|---|---|
| `terraform state list` | What is managed? |
| `terraform state show ADDRESS` | Show details |
| `terraform state rm ADDRESS` | **Forget**, not delete |
| `terraform init -migrate-state` | Move state to a new backend |
| `terraform init -reconfigure` | Use new settings without moving state |
| `terraform force-unlock LOCK_ID` | Emergency only; check for active runs first |

```hcl
moved {                          # Rename safely
  from = aws_instance.web
  to   = aws_instance.frontend
}

import {                         # Manage an existing object
  to = aws_s3_bucket.logs
  id = "existing-bucket"
}
```

## 9. Modules

```hcl
module "network" {
  source = "./modules/network"
  name   = "shop"
}
```

| Source | How to choose a version |
|---|---|
| Local folder | Not available |
| Registry | `version = "6.0.1"` |
| Git | `?ref=v1.2.0` |

**Versions:** Major **breaks** | Minor **adds** | Patch **fixes**

## 10. Git Checklist

| Commit | Do not commit |
|---|---|
| `*.tf` | `*.tfstate` and backups |
| `.terraform.lock.hcl` | `.terraform/` |
| `terraform.tfvars.example` | Secret `.tfvars` files |
| `README.md` | Plan files and credentials |

## 11. Quick Fixes

| Problem | First check |
|---|---|
| `No valid credential sources found` | `aws sts get-caller-identity` |
| `Module not installed` | `terraform init` |
| State lock error | Is someone else running Terraform? |
| Plan wants to create everything | Backend, key, account, and folder |
| Unexpected replacement | Find `forces replacement` |

## 12. With Ansible

```text
Terraform creates tagged servers -> Ansible finds them -> Ansible configures them
```

## Golden Rules

- **Read every plan** before applying it
- **Protect state** like a password
- Give each environment its **own state**
- **Never edit** the state file by hand
- **Destroy** lab resources when you finish




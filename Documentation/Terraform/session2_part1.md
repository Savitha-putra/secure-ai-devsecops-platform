Assistant: Below is **Session 2, Part A**. Save it as `terraform/session-2/part-a.md`.

# Session 2 - Part A: Variables

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Terraform Session 1

## Learning Objectives

By the end of this part, you will be able to:

- Declare and use input variables
- Choose the correct variable type
- Set values in different ways and explain which one wins
- Validate input
- Handle sensitive values with care

## Suggested Timing

| Topic | Time |
|---|---|
| Variable basics and types | 8 min |
| Setting values and precedence | 6 min |
| Validation and sensitive values | 4 min |
| Hands-on lab | 9 min |
| Recap and quiz | 3 min |

---

## 1. Why Do We Need Variables?

In Session 1, values such as `t3.micro` were written directly in the code.
A second environment would need another copy of the same files.

> **An input variable is a named value that you can change without editing
> the main code.**

**Analogy:** A coffee order form. The process is the same, but the customer
chooses the size and flavour.

```hcl
variable "instance_type" {          # Declare it
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "web" {
  instance_type = var.instance_type # Use it
  # Other arguments are not shown
}
```

| Part | Purpose |
|---|---|
| `description` | Explains the variable |
| `type` | Controls what kind of value is accepted |
| `default` | Used when no value is given |

**No default means the variable is required.** Terraform asks for the value
if you do not provide it.

---

## 2. Variable Types

| Type | Example | Remember it as |
|---|---|---|
| `string` | `"dev"` | Text |
| `number` | `80` | Number |
| `bool` | `true` | Yes or no |
| `list(string)` | `["a", "b"]` | Ordered; duplicates allowed |
| `set(string)` | `["a", "b"]` | Unique; no order |
| `map(string)` | `{ env = "dev" }` | Labels and values |
| `object({...})` | See below | A form with named fields |

### Object example

```hcl
variable "server" {
  type = object({
    name       = string
    size       = optional(string, "t3.micro")
    monitoring = optional(bool, false)
  })

  default = {
    name = "web"
  }
}
```

`optional` lets the caller leave out a field. Its second value is the default.

### Reading values

| Type | Example |
|---|---|
| Simple | `var.environment` |
| List | `var.zones[0]` |
| Map | `var.tags["env"]` |
| Object | `var.server.name` |

Inside a longer string, use `${ }`: `"${var.environment}-web"`.

---

## 3. Ways to Set a Value

| Method | Example | Best for |
|---|---|---|
| Default | `default = "t3.micro"` | Sensible standard value |
| Environment variable | `export TF_VAR_environment=dev` | CI/CD |
| `terraform.tfvars` | `environment = "dev"` | Normal project values |
| `*.auto.tfvars` | `network.auto.tfvars` | Extra files loaded automatically |
| `-var-file` | `-var-file="prod.tfvars"` | Choosing a set of values |
| `-var` | `-var="environment=dev"` | Quick test |

> **Declare in `variables.tf`. Assign in `.tfvars`.** A `.tfvars` file
> contains only values, not `variable` blocks.

### Which value wins?

```text
WEAKEST
  1. Default
  2. TF_VAR_ environment variable
  3. terraform.tfvars
  4. terraform.tfvars.json
  5. *.auto.tfvars (in file name order)
  6. -var and -var-file (the last one given wins)
STRONGEST
```

**Common surprise:** `terraform.tfvars` overrides an environment variable.

---

## 4. Validation

Validation catches a bad value **before** resources are changed.

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}
```

**Analogy:** An online form that rejects an invalid phone number.

If `condition` is false, Terraform stops and displays `error_message`.

---

## 5. Sensitive Values

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

Terraform normally shows this as `(sensitive value)` in its output.

> **Important:** `sensitive = true` hides the value on the screen. It does
> **not** encrypt it. The value may still be stored in state and plan files.

| Do | Do not |
|---|---|
| Use a secrets manager | Put a secret in `default` |
| Restrict access to state | Commit secret `.tfvars` files |
| Use sample values in class | Pass real secrets with `-var` |

Newer Terraform versions also offer **ephemeral values** and **write-only
arguments**, which can keep some secrets out of state where supported.

---

## 6. Hands-on Lab: Remove Hardcoded Values

This lab uses **plan only**, so it creates no AWS resources.

### Step 1: Copy the project

```bash
mkdir -p ~/terraform-lab/03-variables
cd ~/terraform-lab/03-variables
cp ../02-web/*.tf ../02-web/.gitignore .
export AWS_PROFILE=terraform-lab
```

We copy only the code, not the state.

### Step 2: Create `variables.tf`

```hcl
variable "aws_region" {
  description = "AWS region for the lab"
  type        = string
  default     = "ap-south-1"
}

variable "environment" {
  description = "Environment name"
  type        = string

  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "Environment must be dev, test, or prod."
  }
}

variable "vpc_cidr" {
  description = "IPv4 range for the VPC"
  type        = string
  default     = "10.0.0.0/16"

  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Enter a valid CIDR range, such as 10.0.0.0/16."
  }
}

variable "public_subnet_cidr" {
  description = "IPv4 range for the public subnet; must be inside the VPC range"
  type        = string
  default     = "10.0.1.0/24"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "page_message" {
  description = "Message on the web page"
  type        = string
  default     = "Hello from Terraform variables!"
}
```

`can(...)` returns `false` instead of an error when the expression fails.

### Step 3: Use the variables

Change **only these lines** in the existing files:

| File | Block | New line |
|---|---|---|
| `versions.tf` | `provider "aws"` | `region = var.aws_region` |
| `network.tf` | `aws_vpc.main` | `cidr_block = var.vpc_cidr` |
| `network.tf` | `aws_vpc.main` tags | `Name = "${var.environment}-vpc"` |
| `network.tf` | `aws_subnet.public` | `cidr_block = var.public_subnet_cidr` |
| `compute.tf` | `aws_instance.web` | `instance_type = var.instance_type` |
| `compute.tf` | `aws_instance.web` tags | `Name = "${var.environment}-web"` |

In `user_data`, change the `echo` line to:

```bash
echo "<h1>${var.page_message}</h1>" > /var/www/html/index.html
```

Terraform fills in `${var.page_message}` before sending the script to AWS.

### Step 4: Create two value files

`dev.tfvars`:

```hcl
environment   = "dev"
instance_type = "t3.micro"
page_message  = "Welcome to DEV"
```

`prod.tfvars`:

```hcl
environment   = "prod"
instance_type = "t3.small"
page_message  = "Welcome to PRODUCTION"
```

### Step 5: Compare the plans

```bash
terraform init
terraform fmt
terraform validate
terraform plan -var-file="dev.tfvars"
terraform plan -var-file="prod.tfvars"
```

Both plans should show `9 to add`, but with different names and server sizes.

> **Warning:** Separate `.tfvars` files do **not** create separate state.
> If you apply dev and then prod in this same folder, Terraform will try to
> change the dev resources into prod. We will separate environments in Session 3.

### Step 6: Test validation

```bash
terraform plan -var="environment=testing"
```

The error should include:

```text
Environment must be dev, test, or prod.
```

### Step 7: Test precedence

Create `terraform.tfvars`:

```hcl
environment = "dev"
```

Predict each answer before running the command:

```bash
echo 'var.instance_type' | terraform console

export TF_VAR_instance_type=t3.small
echo 'var.instance_type' | terraform console

echo 'instance_type = "t3.medium"' >> terraform.tfvars
echo 'var.instance_type' | terraform console

echo 'var.instance_type' | terraform console -var="instance_type=t3.large"
```

| Test | Winner | Result |
|---|---|---|
| 1 | Default | `"t3.micro"` |
| 2 | Environment variable | `"t3.small"` |
| 3 | `terraform.tfvars` | `"t3.medium"` |
| 4 | `-var` | `"t3.large"` |

`terraform console` evaluates expressions without creating resources.

### Step 8: Clean up the test values

```bash
unset TF_VAR_instance_type
echo 'environment = "dev"' > terraform.tfvars
```

---

## 7. Sharing Values with Your Team

Our `.gitignore` excludes `*.tfvars`. Share a safe example instead:

```bash
cp dev.tfvars terraform.tfvars.example
```

A teammate can copy it to `terraform.tfvars` and add their own values.

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| `instance_type = "var.instance_type"` | Remove the quotes |
| Using `vars.name` | Use `var.name` |
| Declaring a variable inside `.tfvars` | Move it to `variables.tf` |
| Expecting `dev.tfvars` to load automatically | Use `-var-file` |
| Using another variable as a `default` | Use a local value, covered in Part B |
| Making everything a variable | Expose only values that need to change |

---

## 9. Key Takeaways

- Variables make one configuration reusable
- `variables.tf` declares, and `.tfvars` assigns
- Types and validation catch mistakes early
- Command-line values have the highest precedence
- `sensitive` hides output but does not encrypt state
- Different value files do not create separate environments

---

## 10. Quick Quiz

1. How do you refer to a variable named `region`?
2. What happens if a variable has no default?
3. Which wins: `TF_VAR_region` or `terraform.tfvars`?
4. Is `prod.tfvars` loaded automatically?
5. Does `sensitive = true` remove a value from state?

<details>
<summary>Click to see the answers</summary>

1. `var.region`.
2. It is required, so you must provide a value.
3. `terraform.tfvars`.
4. No. Use `-var-file="prod.tfvars"`.
5. No.

</details>

## 11. Interview Questions

1. What are input variables, and why are they useful?
2. Explain Terraform variable precedence.
3. What is the difference between a list, set, map, and object?
4. How do you validate a variable?
5. How should you handle secrets in Terraform?

## 12. Practice Task

1. Add a `http_port` variable of type `number`, with a default of `80`
2. Validate that it is between 1 and 65535
3. Add an `owner` variable with no default, and use it in `default_tags`
4. Run a plan without setting `owner`, and see what happens
5. Create `test.tfvars` and compare its plan with dev

**Hint:** Use `var.http_port >= 1 && var.http_port <= 65535`. For now, use the
variable only in the validation exercise, because Nginx still listens on port 80.

---

**Next:** Session 2 - Part B: Locals, Outputs, and Expressions


## Trainer Tips

- **Start with the coffee order form.** Ask students which parts of the Session 1 project a customer might want to change.
- **Turn Step 7 into a prediction game.** The environment variable losing to `terraform.tfvars` surprises most students.
- **Stress the shared state warning.** Many beginners assume that `dev.tfvars` and `prod.tfvars` create two separate environments.
- **Do the edits in Step 3 together**, one row at a time, and run `terraform validate` if anyone gets stuck.
- **If you run short of time**, assign the object type and practice task as homework.

Reply **"next"** for **Session 2, Part B: Locals, Outputs, and Expressions**.

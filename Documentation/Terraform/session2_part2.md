Assistant: Below is **Session 2, Part B**. Save it as `terraform/session-2/part-b.md`.

# Session 2 - Part B: Locals, Outputs, and Expressions

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part A

## Learning Objectives

By the end of this part, you will be able to:

- Use locals to avoid repetition
- Create useful outputs
- Write conditions and `for` expressions
- Use common Terraform functions
- Choose between a variable, local, and output

## Suggested Timing

| Topic | Time |
|---|---|
| Locals | 6 min |
| Outputs | 5 min |
| Expressions and functions | 8 min |
| Hands-on lab | 8 min |
| Recap and quiz | 3 min |

---

## 1. The Big Picture

```text
Variables  --->  Locals  --->  Resources  --->  Outputs
 (input)        (prepare)       (build)        (result)
```

**Analogy: a kitchen**

| Terraform | Kitchen |
|---|---|
| Variable | Customer's order |
| Local | Prepared ingredients |
| Resource | Cooking the dish |
| Output | Dish served to the customer |

---

## 2. Locals

> **A local is a named expression that you can reuse inside a module.**

```hcl
locals {
  name_prefix = "shop-${var.environment}"

  common_tags = {
    Environment = var.environment
    Team        = "training"
  }
}

resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-vpc"
  })
}
```

> **Remember:** Declare with `locals` (plural). Read with `local.` (singular).

### Variable or local?

| Question | Variable | Local |
|---|---|---|
| Can the caller set it directly? | Yes | No |
| Can it use other values? | Its default cannot | Yes |
| Best for | Choices | Calculated or repeated values |

Do not create a local for every value. Use one when it removes repetition or
makes a long expression easier to understand.

---

## 3. Outputs

> **An output makes a value available outside its module.**

```hcl
output "website_url" {
  description = "Address of the website"
  value       = "http://${aws_instance.web.public_ip}"
}
```

Outputs are useful for:

- Showing important results after an apply
- Passing values from a child module to its parent
- Giving values to scripts and tools such as Ansible

| Command | Result |
|---|---|
| `terraform output` | All outputs |
| `terraform output website_url` | One output, in Terraform format |
| `terraform output -raw website_url` | Plain text for scripts |
| `terraform output -json` | JSON for other tools |

### Sensitive output

```hcl
output "db_password" {
  value     = var.db_password
  sensitive = true
}
```

> **Warning:** This hides the value in normal output, but `-raw` and `-json`
> show it. It is also stored in state. Avoid outputting secrets.

---

## 4. Expressions

### 4.1 Conditional expression

```hcl
instance_type = var.environment == "prod" ? "t3.small" : "t3.micro"
```

```text
condition ? value if true : value if false
```

**Read it as:** "Is it production? If yes, small. Otherwise, micro."

### 4.2 Operators

| Type | Operators |
|---|---|
| Compare | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logic | `&&` (and), `\|\|` (or), `!` (not) |
| Maths | `+`, `-`, `*`, `/`, `%` |

### 4.3 `for` expression

A `for` expression changes one collection into another.

| Goal | Expression | Result |
|---|---|---|
| Make a list | `[for n in ["web", "db"] : upper(n)]` | `["WEB", "DB"]` |
| Make a map | `{ for n in ["web", "db"] : n => "${n}-dev" }` | `{ web = "web-dev", db = "db-dev" }` |
| Filter | `[for n in [1, 2, 3] : n if n > 1]` | `[2, 3]` |

**Memory trick:** `[ ]` makes a list-like result. `{ }` with `=>` makes a
map-like result.

> A `for` expression only transforms values. To create several resources, use
> `count` or `for_each`, which we cover in Session 3.

---

## 5. Useful Functions

| Function | Example | Result |
|---|---|---|
| `upper` | `upper("dev")` | `"DEV"` |
| `length` | `length(["a", "b"])` | `2` |
| `join` | `join("-", ["web", "dev"])` | `"web-dev"` |
| `merge` | `merge({a = 1}, {b = 2})` | `{a = 1, b = 2}` |
| `lookup` | `lookup({a = 1}, "b", 0)` | `0` |
| `contains` | `contains(["dev"], "dev")` | `true` |
| `cidrsubnet` | `cidrsubnet("10.0.0.0/16", 8, 1)` | `"10.0.1.0/24"` |
| `file` | `file("notes.txt")` | File contents |
| `templatefile` | `templatefile("page.tftpl", { name = "web" })` | File with values filled in |

With `merge`, the **later map wins** when both contain the same key.

### Understanding `cidrsubnet`

```text
cidrsubnet("10.0.0.0/16", 8, 1)
                          |  |
                          |  subnet number 1
                          16 + 8 = /24
```

| Expression | Result |
|---|---|
| `cidrsubnet("10.0.0.0/16", 8, 1)` | `10.0.1.0/24` |
| `cidrsubnet("10.0.0.0/16", 8, 2)` | `10.0.2.0/24` |

**Analogy:** Cutting one large plot of land into numbered smaller plots.

---

## 6. Hands-on Lab

This lab uses **console and plan only**. It creates no AWS resources.

### Step 1: Copy the project

```bash
mkdir -p ~/terraform-lab/04-locals
cd ~/terraform-lab/04-locals
cp ../03-variables/*.tf ../03-variables/*.tfvars ../03-variables/.gitignore .
export AWS_PROFILE=terraform-lab
```

### Step 2: Create `locals.tf`

```hcl
locals {
  name_prefix   = "lab-${var.environment}"
  is_production = var.environment == "prod"

  public_subnet_cidr = cidrsubnet(var.vpc_cidr, 8, 1)

  common_tags = {
    Environment = var.environment
    Criticality = local.is_production ? "high" : "low"
  }
}
```

### Step 3: Create `templates/user-data.sh.tftpl`

```bash
mkdir -p templates
```

```bash
#!/bin/bash
apt-get update
apt-get install -y nginx
echo "<h1>${message}</h1><p>Environment: ${environment}</p>" > /var/www/html/index.html
```

In a Terraform template, `${message}` is filled in by Terraform. To keep a
shell expression such as `${HOME}`, write `$${HOME}`.

### Step 4: Use the locals

Change these lines:

| File | Block | New line |
|---|---|---|
| `network.tf` | `aws_vpc.main` tags | `Name = "${local.name_prefix}-vpc"` |
| `network.tf` | `aws_subnet.public` | `cidr_block = local.public_subnet_cidr` |
| `security.tf` | `aws_security_group.web` | `name = "${local.name_prefix}-web-sg"` |

In `compute.tf`, replace the complete `user_data` value, from
`user_data = <<-EOF` to `EOF`, with:

```hcl
  user_data = templatefile("${path.module}/templates/user-data.sh.tftpl", {
    message     = var.page_message
    environment = var.environment
  })
```

Replace the instance's `tags` block with:

```hcl
  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-web"
  })
```

Remove `variable "public_subnet_cidr"` from `variables.tf`, because the subnet
range is now calculated.

`path.module` is the folder containing the current module's code.

### Step 5: Add a summary to `outputs.tf`

```hcl
output "summary" {
  description = "Summary of the deployment"
  value = {
    environment   = var.environment
    instance_type = var.instance_type
    subnet        = local.public_subnet_cidr
    criticality   = local.common_tags["Criticality"]
  }
}
```

### Step 6: Test expressions

```bash
terraform init
terraform console -var-file="prod.tfvars"
```

Enter these one at a time:

```hcl
local.name_prefix
local.is_production
local.public_subnet_cidr
local.common_tags
[for n in ["web", "db"] : "${local.name_prefix}-${n}"]
```

| Expression | Expected result |
|---|---|
| `local.name_prefix` | `"lab-prod"` |
| `local.is_production` | `true` |
| `local.public_subnet_cidr` | `"10.0.1.0/24"` |

Type `exit` to leave the console.

### Step 7: Compare the plans

```bash
terraform fmt -recursive
terraform validate
terraform plan -var-file="dev.tfvars"
terraform plan -var-file="prod.tfvars"
```

Check these differences under `Changes to Outputs`:

| Value | dev | prod |
|---|---|---|
| `environment` | `dev` | `prod` |
| `instance_type` | `t3.micro` | `t3.small` |
| `criticality` | `low` | `high` |

---

## 7. Common Mistakes

| Mistake | Fix |
|---|---|
| `locals.name_prefix` | Use `local.name_prefix` |
| Using `var.` for a local | Use `local.` |
| `if` and `else` statements | Use `condition ? a : b` |
| Expecting `merge` to keep the first value | The later map wins |
| Shell `${NAME}` fails in a template | Write `$${NAME}` |
| Very long one-line expressions | Split them into named locals |
| Output is missing after adding it | Run `terraform apply` to save it in state |

---

## 8. Key Takeaways

- **Variables** receive input
- **Locals** prepare and reuse values
- **Outputs** share results
- `? :` chooses between two values
- `for` transforms collections
- `terraform console` is a safe place to practise expressions

---

## 9. Quick Quiz

1. How do you read a local named `app_name`?
2. What does `5 > 3 ? "yes" : "no"` return?
3. Which function combines maps?
4. What is `cidrsubnet("10.0.0.0/16", 8, 3)`?
5. Does a `for` expression create several servers by itself?

<details>
<summary>Click to see the answers</summary>

1. `local.app_name`.
2. `"yes"`.
3. `merge`.
4. `"10.0.3.0/24"`.
5. No. It only transforms values.

</details>

## 10. Interview Questions

1. What is the difference between a variable and a local?
2. What are outputs used for?
3. How do you write a condition in Terraform?
4. What does `templatefile` do?
5. Why is a sensitive output not completely secure?

## 11. Practice Task

1. Create a local named `owner_label` that converts `"asha"` to `"ASHA"`
2. Add it to `common_tags`
3. Use a `for` expression to turn `["web", "app", "db"]` into names such as
   `lab-dev-web`
4. Use `cidrsubnet` in the console to calculate subnets 10, 20, and 30
5. Create a local that returns `30` for production and `7` for other
   environments, then display it with an output

---

**Next:** Session 2 - Part C: Understanding Terraform State

## Trainer Tips

- **Keep the kitchen analogy on the board:** order, prepare, cook, and serve. It makes the four blocks easy to separate.
- **Use `terraform console` live.** Ask for a prediction before each expression, as feedback is immediate and nothing is created.
- **Teach only four functions first:** `merge`, `join`, `cidrsubnet`, and `templatefile`. Share the rest as a reference.
- **Check Step 4 carefully.** A leftover `EOF` in `compute.tf` is the most likely mistake.
- **If you run short of time**, provide the edited `compute.tf` ready-made and assign `for` expressions as homework.

Reply **"next"** for **Session 2, Part C: Understanding Terraform State**, which prepares students for S3 remote state and native locking in Part D.

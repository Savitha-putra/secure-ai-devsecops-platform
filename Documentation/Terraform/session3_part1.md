Assistant: Below is **Session 3, Part A**. Save it as `terraform/session-3/part-a.md`.

# Session 3 - Part A: `count`, `for_each`, and Lifecycle

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Terraform Session 2

## Learning Objectives

By the end of this part, you will be able to:

- Create several resources from one block
- Choose between `count` and `for_each`
- Move from `count` to `for_each` without recreating resources
- Control replacement and deletion using `lifecycle`

## Suggested Timing

| Topic | Time |
|---|---|
| `count` and `for_each` | 9 min |
| Lifecycle rules | 5 min |
| Hands-on lab | 13 min |
| Recap and quiz | 3 min |

---

## 1. Why Do We Need Them?

Three similar servers should not need three copied blocks.

| Method | Analogy | Best for |
|---|---|---|
| `count` | Numbered seats: 0, 1, 2 | Identical copies, or on/off |
| `for_each` | Seats with name cards | Items with their own identity |

Both are **meta-arguments**: special settings that Terraform itself understands.
A resource block can use one or the other, not both.

---

## 2. `count`

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index + 1}"
  }
}
```

| Need | Expression |
|---|---|
| Current number, starting at 0 | `count.index` |
| First server's ID | `aws_instance.web[0].id` |
| All IDs | `aws_instance.web[*].id` |

### Use `count` as an on/off switch

```hcl
count = var.create_server ? 1 : 0
```

`1` creates the resource. `0` creates nothing.

---

## 3. `for_each`

`for_each` accepts a **map** or a **set of strings**.

```hcl
resource "aws_subnet" "this" {
  for_each = {
    public  = "10.0.1.0/24"
    private = "10.0.2.0/24"
  }

  vpc_id     = aws_vpc.main.id
  cidr_block = each.value

  tags = {
    Name = each.key
  }
}
```

| Need | Expression |
|---|---|
| Current key | `each.key` |
| Current value | `each.value` |
| One subnet's ID | `aws_subnet.this["public"].id` |
| All IDs | `[for s in aws_subnet.this : s.id]` |

To use a list of unique strings, convert it: `for_each = toset(var.names)`.
In a set, `each.key` and `each.value` are the same.

> Keys must be known during the plan and cannot be sensitive. Use names you
> choose, not IDs that AWS creates later.

---

## 4. The `count` Trap

Start with `["web", "app", "db"]`, then remove `app`:

| Address | Before | After |
|---|---|---|
| `server[0]` | web | web |
| `server[1]` | app | **db** |
| `server[2]` | db | **removed** |

You wanted to remove only `app`, but `db` moved to a new number and is affected too.

With `for_each`, only `server["app"]` is removed.

> **Rule of thumb:** Identical copies? Use `count`. Named items? Use `for_each`.

---

## 5. Lifecycle Rules

```hcl
lifecycle {
  create_before_destroy = true
}
```

| Rule | Meaning | Analogy |
|---|---|---|
| `create_before_destroy` | Build the replacement first | Rent a new home before leaving the old one |
| `prevent_destroy` | Reject a plan that destroys it | Safety lock |
| `ignore_changes` | Ignore changes to chosen arguments | "Leave this setting alone" |
| `replace_triggered_by` | Replace it when another managed item changes | Change the lock, change the key |

### Know the limits

- **`create_before_destroy`:** can fail if both copies need the same unique name.
- **`prevent_destroy`:** gives no protection if you delete the whole resource
  block, or if someone deletes the object outside Terraform.
- **`ignore_changes`:** can hide drift. List only the arguments you need:

```hcl
lifecycle {
  ignore_changes = [tags["LastScanned"]]
}
```

---

## 6. Hands-on Lab

We use `terraform_data`, a resource built into Terraform. It creates
**nothing in AWS**, so you can experiment freely.

### Step 1: Create the project

```bash
mkdir -p ~/terraform-lab/07-loops
cd ~/terraform-lab/07-loops
cp ../01-first/.gitignore .
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.11.0"
}

variable "servers" {
  type    = list(string)
  default = ["web", "app", "db"]
}

resource "terraform_data" "server" {
  count            = length(var.servers)
  input            = var.servers[count.index]
  triggers_replace = var.servers[count.index]
}
```

`triggers_replace` forces a replacement when the name changes, so our
pretend servers behave like resources that cannot be renamed.

```bash
terraform init
terraform apply
terraform state list
```

```text
terraform_data.server[0]
terraform_data.server[1]
terraform_data.server[2]
```

### Step 2: See the `count` trap

Predict the result, then run **only a plan**:

```bash
terraform plan -var='servers=["web","db"]'
```

```text
Plan: 1 to add, 0 to change, 2 to destroy.
```

We removed one name, but **two** existing objects would be destroyed.

### Step 3: Move to `for_each` safely

Replace the resource block with:

```hcl
resource "terraform_data" "server" {
  for_each         = toset(var.servers)
  input            = each.key
  triggers_replace = each.key
}

moved {
  from = terraform_data.server[0]
  to   = terraform_data.server["web"]
}

moved {
  from = terraform_data.server[1]
  to   = terraform_data.server["app"]
}

moved {
  from = terraform_data.server[2]
  to   = terraform_data.server["db"]
}
```

```bash
terraform plan
terraform apply
terraform state list
```

The plan shows `0 to add, 0 to change, 0 to destroy`. Only the addresses change:

```text
terraform_data.server["app"]
terraform_data.server["db"]
terraform_data.server["web"]
```

### Step 4: Remove `app` again

```bash
terraform plan -var='servers=["web","db"]'
```

```text
Plan: 0 to add, 0 to change, 1 to destroy.
```

**Only `app` is affected.** Do not apply this plan.

### Step 5: Give each server its own settings

Replace the `servers` variable with:

```hcl
variable "servers" {
  type = map(object({
    size = string
    port = number
  }))

  default = {
    web = { size = "t3.micro", port = 80 }
    app = { size = "t3.small", port = 8080 }
    db  = { size = "t3.medium", port = 3306 }
  }
}
```

In the resource, change these two lines:

```hcl
  for_each         = var.servers
  input            = each.value
```

Add an output:

```hcl
output "server_sizes" {
  value = { for name, server in terraform_data.server : name => server.output.size }
}
```

```bash
terraform fmt
terraform apply
```

You should see `3 to change`, followed by a map of names and sizes. The names
did not change, so nothing is replaced.

### Step 6: Change the replacement order

```bash
terraform plan -replace='terraform_data.server["web"]'
```

Find `-/+`: destroy first, then create. Now add this inside the resource:

```hcl
  lifecycle {
    create_before_destroy = true
  }
```

Run the same plan again. The symbol is now `+/-`: create first, then destroy.

### Step 7: Test the safety lock

Add `prevent_destroy = true` to the same `lifecycle` block, then run:

```bash
terraform destroy
```

The error should include:

```text
Error: Instance cannot be destroyed
```

### Step 8: Clean up

Remove the `prevent_destroy` line, then run:

```bash
terraform destroy
```

---

## 7. Bonus: `dynamic` Blocks

`for_each` repeats a whole resource. A `dynamic` block repeats a **nested
block inside** a resource:

```hcl
dynamic "ingress" {
  for_each = toset([80, 443])

  content {
    from_port   = ingress.value
    to_port     = ingress.value
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

This is a reading example from inside an `aws_security_group`. Use `dynamic`
sparingly, because it can make code harder to read. For our labs, separate
rule resources with `for_each` are clearer.

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| `for_each = ["a", "b"]` | Use `toset(["a", "b"])` |
| `count` and `for_each` in one block | Choose one |
| `aws_instance.web.id` when using `count` | Add an index: `aws_instance.web[0].id` |
| `aws_subnet.this[*].id` with `for_each` | Use a `for` expression |
| Shell error with `server["web"]` | Put single quotes around the address |
| `Invalid for_each argument` | Use keys that are known during the plan |
| Switching to `for_each` without `moved` | Add `moved` blocks first |

---

## 9. Key Takeaways

- `count` identifies copies by number
- `for_each` identifies items by key
- Removing a middle item from a `count` list can affect the others
- `moved` blocks help you change addresses safely
- Lifecycle rules control replacement, but they are not a backup

---

## 10. Quick Quiz

1. What is the first value of `count.index`?
2. Which types does `for_each` accept?
3. Which is better for named subnets: `count` or `for_each`?
4. What does `+/-` mean?
5. Does `prevent_destroy` still work after you delete the resource block?

<details>
<summary>Click to see the answers</summary>

1. `0`.
2. A map or a set of strings.
3. `for_each`.
4. Create the replacement, then destroy the old object.
5. No. The rule is deleted along with the block.

</details>

## 11. Interview Questions

1. What is the difference between `count` and `for_each`?
2. What happens when you remove the first item from a `count` list?
3. How would you migrate from `count` to `for_each`?
4. When would you use `create_before_destroy`?
5. What are the risks of `ignore_changes`?

## 12. Practice Task

1. Add a server named `cache` to the map, and predict the plan
2. Add an output that lists only the server names
3. Add a `create_servers` boolean, and create nothing when it is `false`
4. Write a `for_each` resource for two S3 buckets, and run only a plan
5. Explain the `count` trap to a classmate using numbered seats

<details>
<summary>Click to see a hint for task 3</summary>

```hcl
for_each = { for name, server in var.servers : name => server if var.create_servers }
```

</details>

---

**Next:** Session 3 - Part B: Creating Terraform Modules

## Trainer Tips

- **Act out the `count` trap.** Seat three students in numbered chairs, remove the middle one, and have the third move up. Then repeat it with name cards.
- **Compare Steps 2 and 4 side by side.** `2 to destroy` against `1 to destroy` is the key lesson of this part.
- **Make sure students only plan in Steps 2 and 4.** Applying either one changes the starting point for later steps.
- **If you run short of time**, skip Step 6 and assign `dynamic` blocks as reading material.

Reply **"next"** for **Session 3, Part B: Creating Terraform Modules**, where students will turn the web server project into a reusable module.

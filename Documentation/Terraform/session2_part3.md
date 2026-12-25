Assistant: Below is **Session 2, Part C**. Save it as `terraform/session-2/part-c.md`.

# Session 2 - Part C: Understanding Terraform State

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part B

## Learning Objectives

By the end of this part, you will be able to:

- Explain what state is and why Terraform needs it
- Inspect state safely
- Rename a resource without recreating it
- Stop managing a resource without deleting it
- Explain the risks of local state

## Suggested Timing

| Topic | Time |
|---|---|
| What state is and how it works | 8 min |
| State commands and safe changes | 6 min |
| Hands-on lab | 12 min |
| Recap and quiz | 4 min |

---

## 1. What Is State?

> **State is Terraform's record of the objects it manages.**

**Analogy:** A hotel register. It records which guest is in which room.
Without it, the guests are still there, but reception cannot match them to rooms.

| Your code | State | Real world |
|---|---|---|
| `aws_instance.web` | `i-0abc123` | The EC2 instance |
| Desired setup | Last recorded details | Actual setup |

### Why is it needed?

| Purpose | Meaning |
|---|---|
| **Mapping** | Connects each resource address to a real object |
| **Attributes** | Remembers IDs, IP addresses, and other values |
| **Dependencies** | Helps remove objects in the correct order |
| **Outputs** | Stores output values |

---

## 2. Code, State, and Reality

| Situation | Terraform usually plans to |
|---|---|
| In code, not in state | Create it |
| In code and state, but settings differ | Update or replace it |
| In state, but removed from code | Destroy it |
| In code and state, but deleted by hand | Create it again |
| Exists in AWS only | Ignore it |

---

## 3. Inside the State File

A shortened example:

```json
{
  "version": 4,
  "serial": 7,
  "lineage": "3f1c-example",
  "outputs": {},
  "resources": []
}
```

| Field | Meaning |
|---|---|
| `version` | State file format |
| `serial` | Increases when the state changes |
| `lineage` | Unique identity of this state |
| `outputs` | Saved outputs |
| `resources` | Managed resources and data source results |

| Local file | Purpose |
|---|---|
| `terraform.tfstate` | Current state |
| `terraform.tfstate.backup` | Previous version |

> **Never edit the state file by hand.** A small mistake can break the link
> between your code and your real infrastructure.

---

## 4. State Commands

| Command | Purpose | Changes state? |
|---|---|---|
| `terraform state list` | List addresses | No |
| `terraform state show ADDRESS` | Show one resource | No |
| `terraform show` | Show the whole state | No |
| `terraform state pull` | Print the raw state | No |
| `terraform state mv OLD NEW` | Change an address | **Yes** |
| `terraform state rm ADDRESS` | Stop tracking an object | **Yes** |
| `terraform state push` | Upload a state file | **Yes; emergency use only** |

> **`state rm` is not `destroy`.** It removes the record, not the real object.
> That object continues to exist and may continue to cost money.

---

## 5. Safer Changes Using Code

Blocks in your code can be reviewed in Git and previewed with `plan`.

### Rename a resource: `moved`

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.frontend
}
```

Without this block, Terraform sees a rename as **destroy the old, create the new**.

### Stop managing a resource: `removed`

First delete its `resource` block, then add:

```hcl
removed {
  from = aws_instance.web

  lifecycle {
    destroy = false
  }
}
```

`destroy = false` keeps the real object. This block needs Terraform 1.7 or later.

---

## 6. Hands-on Lab: Explore State

This lab creates only a **local file and random values**. It uses no AWS resources.

### Step 1: Create the project

```bash
mkdir -p ~/terraform-lab/05-state
cd ~/terraform-lab/05-state
cp ../01-first/.gitignore .
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

resource "random_pet" "name" {
  length = 2
}

resource "random_password" "demo" {
  length = 16
}

resource "local_file" "notes" {
  filename = "${path.module}/notes.txt"
  content  = "Server name: ${random_pet.name.id}\n"
}

output "password" {
  value     = random_password.demo.result
  sensitive = true
}
```

### Step 2: Apply and inspect

```bash
terraform init
terraform apply
cat notes.txt
terraform state list
terraform state show random_pet.name
```

You should have three resources:

```text
local_file.notes
random_password.demo
random_pet.name
```

### Step 3: Find the hidden password

```bash
terraform output
grep '"result"' terraform.tfstate
```

`terraform output` shows `<sensitive>`, but the state file shows the
**real password in plain text**.

> This is why state must be protected like a secret.

### Step 4: See locking in action

In `main.tf`, change `Server name:` to `My server:`.

**Terminal 1:** run this and leave it waiting at the approval question:

```bash
terraform apply
```

**Terminal 2:** open the same folder and run:

```bash
cd ~/terraform-lab/05-state
terraform plan
```

Terminal 2 should show:

```text
Error: Error acquiring the state lock
```

Now type `yes` in Terminal 1. When it finishes, run the plan again in Terminal 2.

**Analogy:** A lock on a fitting room door. One person uses it at a time.

### Step 5: Rename without `moved`

Change the resource label from `notes` to `readme`:

```hcl
resource "local_file" "readme" {
```

```bash
terraform plan
```

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

**Do not apply.** For a real database, this plan could mean lost data.

### Step 6: Rename with `moved`

Add this to `main.tf`:

```hcl
moved {
  from = local_file.notes
  to   = local_file.readme
}
```

```bash
terraform plan
terraform apply
terraform state list
```

The plan now shows `0 to add, 0 to change, 0 to destroy`. Only the address
in the state changes.

### Step 7: Make Terraform forget an object

```bash
terraform state rm local_file.readme
ls notes.txt
terraform plan
```

The file **still exists**, but Terraform plans to create it because it no
longer has a record of it. In AWS, this could cause a duplicate resource or
an "already exists" error.

Apply to manage the file again:

```bash
terraform apply
```

### Step 8: Clean up

```bash
terraform destroy
terraform state list
```

---

## 7. Why Local State Is Risky for Teams

| Problem | Result |
|---|---|
| State is on one laptop | Teammates cannot work safely |
| Laptop is lost | The record may be lost |
| Each person has a copy | Copies disagree |
| Local lock covers one machine | Two laptops can still conflict |
| Plain-text file | Secrets may leak |

```text
Local state                      Remote state

Asha's laptop: copy 1            Asha --+
Ravi's laptop: copy 2            Ravi --+--> Shared, locked state
CI server:     copy 3            CI   --+
```

**The solution is remote state**, which we build with S3 in Part D.

---

## 8. State Problems and First Actions

| Problem | First action |
|---|---|
| State file is lost | Stop. Restore a backup or an earlier version |
| State is locked | Check who is running Terraform |
| Object was deleted by hand | Run a plan and review it |
| State was committed to Git | Rotate exposed secrets, then clean the history |
| Plan wants to create everything | Check the folder, backend, and state before applying |

If no backup exists, you may need to **import** the real objects. We cover
that in Session 3.

> Use `terraform force-unlock` only when you are certain that no Terraform
> run is still using the lock.

---

## 9. Key Takeaways

- State connects code to real objects
- It can contain secrets in plain text
- Never edit it by hand or commit it to Git
- `moved` renames an address without recreating the object
- `state rm` forgets an object but does not delete it
- Teams need shared, protected, and locked state

---

## 10. Quick Quiz

1. What does state connect?
2. Does `sensitive = true` encrypt a value in state?
3. What happens to a real server after `terraform state rm`?
4. Which block helps you rename a resource safely?
5. Why is a state lock useful?

<details>
<summary>Click to see the answers</summary>

1. Resource addresses in code and real objects.
2. No.
3. It keeps running, but Terraform no longer manages it.
4. `moved`.
5. It stops two operations from changing the same state at once.

</details>

## 11. Interview Questions

1. Why does Terraform need a state file?
2. What would you do if the state file were lost?
3. What is the difference between `terraform destroy` and `terraform state rm`?
4. How do you rename a resource without recreating it?
5. Why should state not be stored in Git?

## 12. Practice Task

1. Apply the lab again and note the `serial` value in the state file
2. Change the file content, apply, and compare the `serial`
3. Delete `notes.txt` by hand, then predict and check the plan
4. Rename `random_pet.name` to `random_pet.server` using a `moved` block
5. Use a `removed` block to stop managing the file while keeping it on disk
6. Destroy the remaining resources, then delete `notes.txt` by hand

**Hint:** For task 5, delete the file's `resource` block and any `moved` block
that refers to it before you add the `removed` block.

---

**Next:** Session 2 - Part D: S3 Remote State with Native Locking

## Trainer Tips

- **Make Step 3 the highlight.** Seeing a "sensitive" password in plain text is more memorable than any warning.
- **Prepare two terminals before Step 4**, side by side, so students can see the lock appear.
- **Pause after Step 5** and ask, "What if this were your production database?" Then introduce `moved` as the solution.
- **Repeat one line often:** "`destroy` deletes the object, and `state rm` only forgets it."
- **If you run short of time**, demonstrate Step 7 yourself and assign the `removed` block as homework.

**Before Part D**, check that students can create S3 buckets in the training account.

Reply **"next"** for **Session 2, Part D: S3 Remote State with Native Locking**, which also covers moving from the older DynamoDB method.

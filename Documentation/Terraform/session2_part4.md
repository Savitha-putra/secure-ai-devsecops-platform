
Assistant: Below is **Session 2, Part D**, the final part of Session 2. Save it as `terraform/session-2/part-d.md`.

# Session 2 - Part D: S3 Remote State with Native Locking

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 2 - Part C and permission to create S3 buckets

## Learning Objectives

By the end of this part, you will be able to:

- Explain backends and remote state
- Create a protected S3 bucket for state
- Move local state to S3
- Use S3 native locking
- Move from DynamoDB locking to S3 locking

## Suggested Timing

| Topic | Time |
|---|---|
| Backends and native locking | 7 min |
| Lab: bucket and migration | 11 min |
| Lab: see the lock | 5 min |
| Moving from DynamoDB | 4 min |
| Recap and quiz | 3 min |

---

## 1. What Is a Backend?

> **A backend decides where Terraform stores its state.**

| Backend | State location | Best for |
|---|---|---|
| `local` (default) | Your computer | Learning alone |
| `s3` | An S3 bucket | Teams using AWS |

**Analogy:** Local state is a notebook in your bag. Remote state is one
official register in a locked office.

| Need | S3 feature |
|---|---|
| Shared access | One central object |
| Recovery | Bucket versioning |
| Protection | IAM, encryption, and blocked public access |
| One writer at a time | Native lock file |

---

## 2. How Does Native Locking Work?

```hcl
use_lockfile = true
```

```text
1. Terraform tries to create  terraform.tfstate.tflock
2. Created?         ---> you hold the lock
   Already exists?  ---> stop with a lock error
3. Work finishes    ---> the lock file is deleted
```

S3 **conditional writes** allow the lock file to be created only if it does
not already exist. Two people cannot both succeed.

### Old method vs new method

| Feature | S3 + DynamoDB | S3 native locking |
|---|---|---|
| Setting | `dynamodb_table` | `use_lockfile = true` |
| Services needed | Two | One |
| Extra table | Yes | No |
| Status | Deprecated | **Recommended** |

Native locking arrived as an experimental feature in Terraform 1.10 and
became generally available in **1.11**.

> **Important:** S3 locking is **off by default**. Set `use_lockfile = true`.

---

## 3. The Chicken-and-Egg Problem

The bucket must exist **before** Terraform can store state in it. We therefore
use a small, separate **bootstrap** project:

```text
00-bootstrap (local state) ---> creates the S3 bucket
                                       |
06-remote-state  ---> stores its state in that bucket
```

---

## 4. Hands-on Lab

> **Cost:** S3 storage and requests may cost a small amount. Keep the bucket
> for Session 3, and remove it after the course.

### Step 1: Create the bootstrap project

```bash
mkdir -p ~/terraform-lab/00-bootstrap
cd ~/terraform-lab/00-bootstrap
cp ../01-first/.gitignore .
export AWS_PROFILE=terraform-lab
```

Create `main.tf`:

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
}

data "aws_caller_identity" "current" {}

resource "aws_s3_bucket" "state" {
  bucket = "tf-state-lab-${data.aws_caller_identity.current.account_id}"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "state" {
  bucket = aws_s3_bucket.state.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "bucket_name" {
  value = aws_s3_bucket.state.bucket
}
```

| Setting | Protects against |
|---|---|
| `prevent_destroy` | Deleting the bucket through a Terraform plan |
| Versioning | Losing an earlier state |
| Encryption | Reading stored data without authorisation |
| Public access block | Making the bucket public by mistake |

```bash
terraform init
terraform apply
terraform output -raw bucket_name
```

You should see `4 added`. Copy the bucket name.

### Step 2: Create a project with local state

```bash
mkdir -p ~/terraform-lab/06-remote-state
cd ~/terraform-lab/06-remote-state
cp ../01-first/.gitignore .
```

Create `main.tf`:

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

resource "random_pet" "server" {
  length = 2
}

output "server_name" {
  value = random_pet.server.id
}
```

```bash
terraform init
terraform apply
```

Write down the server name.

### Step 3: Add the S3 backend

Create `backend.tf`, using **your bucket name**:

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-state-lab-123456789012"
    key          = "training/remote-state/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

| Setting | Meaning |
|---|---|
| `bucket` | Where to store state |
| `key` | Path of the state object; **unique for each project** |
| `region` | Region of the bucket |
| `encrypt` | Request server-side encryption |
| `use_lockfile` | Turn on native locking |

> Backend blocks **cannot use variables, locals, or resource references**.

### Step 4: Move the state

```bash
terraform init -migrate-state
```

Read the question, then type `yes` to copy the state to S3.

```bash
terraform state list
terraform output server_name
terraform plan
```

The name should be the same, and the plan should show `No changes`.

Check the object in S3:

```bash
BUCKET=$(terraform -chdir=../00-bootstrap output -raw bucket_name)
aws s3 ls "s3://$BUCKET/training/remote-state/"
```

Local state and backup files may remain after the migration. Once you have
verified the remote state, remove them securely, as they may contain secrets.

### Step 5: See the lock

In `main.tf`, change `length = 2` to `length = 3`.

**Terminal 1:** leave this waiting at the approval question:

```bash
terraform apply
```

**Terminal 2:**

```bash
cd ~/terraform-lab/06-remote-state
export AWS_PROFILE=terraform-lab
BUCKET=$(terraform -chdir=../00-bootstrap output -raw bucket_name)

aws s3 ls "s3://$BUCKET/training/remote-state/"
terraform plan
```

You should see `terraform.tfstate.tflock` in the list, followed by:

```text
Error: Error acquiring the state lock
```

Type `yes` in Terminal 1. When it finishes, list the folder again. The
`.tflock` file is gone.

### Step 6: View earlier versions

```bash
aws s3api list-object-versions \
  --bucket "$BUCKET" \
  --prefix "training/remote-state/terraform.tfstate" \
  --query 'Versions[].[Key,VersionId,LastModified,IsLatest]' \
  --output table
```

Versioning gives you a recovery point. Before restoring one, stop all
Terraform runs, back up the current state, and compare the version with the
real infrastructure. **Restoring state does not roll back your resources.**

### Step 7: Clean up the demo

```bash
terraform destroy
```

This removes the demo resource. **Keep the bucket for Session 3.**

---

## 5. Required S3 Permissions

| Permission | Applies to |
|---|---|
| `s3:ListBucket` | The bucket |
| `s3:GetObject`, `s3:PutObject` | The state object |
| `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` | The `.tflock` object |

If you use your own KMS key, the identity also needs suitable KMS permissions.

> Anyone who can read the state object may be able to read its secrets.

---

## 6. Moving from DynamoDB Locking

You will still see this in older projects:

```hcl
dynamodb_table = "terraform-locks"
```

### Safe migration

**1.** Upgrade everyone, including CI/CD, to Terraform 1.11 or later.
Confirm that no runs are active, and add the `.tflock` permissions.

**2.** Turn on both locks for a short transition:

```hcl
dynamodb_table = "terraform-locks"
use_lockfile   = true
```

```bash
terraform init -reconfigure
terraform plan
```

Terraform must now get **both** locks.

**3.** After every user and pipeline has the new settings, remove
`dynamodb_table`, then run the same two commands again.

**4.** Delete the table only after checking that **no other project uses it**.

The state stays in the same S3 location, so it does not need to be moved.

### `-migrate-state` or `-reconfigure`?

| Option | Use it when |
|---|---|
| `-migrate-state` | State must move to a new location |
| `-reconfigure` | Use new settings without moving state |

> **Warning:** Using `-reconfigure` after changing the bucket or key can make
> Terraform see an empty state and plan to create everything again.

---

## 7. Handling a Stuck Lock

A crash or lost connection can leave a lock behind.

1. Read the lock error: who created it, and when?
2. Contact that person or check the CI/CD job
3. Confirm that no Terraform process is running
4. Only then, use the ID from the error:

```bash
terraform force-unlock LOCK_ID
```

**Analogy:** Do not break the fitting room lock until you know it is empty.

For a short wait instead of an immediate error, use:

```bash
terraform plan -lock-timeout=2m
```

---

## 8. Troubleshooting

| Problem | What to check |
|---|---|
| `Backend initialization required` | Run `terraform init` and read its message |
| `NoSuchBucket` | Bucket name; has bootstrap been applied? |
| `AccessDenied` | Profile, IAM policy, and `.tflock` permissions |
| `Variables not allowed` | Use fixed values in the backend block |
| Plan wants to create everything | Check the bucket, key, and account; do not apply |
| No lock file appears | Is `use_lockfile = true` set? Is a run active? |

---

## 9. Good Practices

- Use a different `key` for every project and environment
- Turn on versioning and block public access
- Give people and pipelines only the access they need
- Keep production state in a separate AWS account where possible
- Never disable locking to get past an error
- Protect the bootstrap project's state too

---

## 10. Key Takeaways

- A backend decides where state is stored
- S3 gives teams one shared, versioned state
- `use_lockfile = true` enables native locking
- DynamoDB locking is deprecated
- `-migrate-state` moves state between locations
- Unlock by force only when no run is active

---

## 11. Quick Quiz

1. Which setting enables S3 native locking?
2. What is added to the state file's name to make the lock file's name?
3. Can a backend block use `var.bucket_name`?
4. Which option moves local state to S3?
5. Does restoring an old state version restore the old infrastructure?

<details>
<summary>Click to see the answers</summary>

1. `use_lockfile = true`.
2. `.tflock`.
3. No.
4. `terraform init -migrate-state`.
5. No. It changes only Terraform's record.

</details>

## 12. Interview Questions

1. Why should a team use remote state?
2. How does S3 native locking work?
3. How would you migrate from DynamoDB locking?
4. What is the difference between `-migrate-state` and `-reconfigure`?
5. What would you check before using `force-unlock`?

## 13. Practice Task

1. Create a second small project that uses the same bucket and a different `key`
2. Confirm that each project has its own state object
3. Hold a lock in one project, and check whether the other can still plan
4. Remove the `bucket` line from the backend block, then supply it with:

```bash
terraform init -reconfigure -backend-config="bucket=YOUR_BUCKET_NAME"
```

5. Destroy the practice resources, but keep the bucket

<details>
<summary>Click to see the answer to task 3</summary>

Yes. Different state keys have different lock files, so the projects do not
block each other.

</details>

---

## Session 2 Checklist

- [ ] I can use variables, locals, and outputs
- [ ] I can explain and inspect state
- [ ] I can rename a resource using `moved`
- [ ] I can store state in S3
- [ ] I can enable and explain native locking

**Next:** Session 3 - Part A: `count`, `for_each`, and Lifecycle

## Trainer Tips

- **Apply the bootstrap project before class** if time is tight, then walk through its code. This leaves more time for migration and locking.
- **Make Step 5 the highlight.** Show the `.tflock` file appearing and disappearing in the S3 console.
- **Point out the placeholder bucket name.** Forgetting to replace `123456789012` is a likely mistake.
- **Explain why DynamoDB is still taught:** students will meet it in existing projects and interviews, but should choose native locking for new work.
- **If you run short of time**, assign object versions and the DynamoDB migration as reading material.

**Terraform Session 2 is complete.** Reply **"next"** for **Session 3, Part A: `count`, `for_each`, and Lifecycle**.

You:

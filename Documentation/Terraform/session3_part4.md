Assistant: Below is **Session 3, Part D**, the final part of Session 3. Save it as `terraform/session-3/part-d.md`.

# Session 3 - Part D: Environments, Import, and Drift

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 3 - Part C and the state bucket from Session 2

## Learning Objectives

By the end of this part, you will be able to:

- Separate dev and prod safely
- Compare directories with workspaces
- Import an existing resource into Terraform
- Detect drift and choose how to handle it

## Suggested Timing

| Topic | Time |
|---|---|
| Environments | 5 min |
| Lab 1: dev and prod | 8 min |
| Drift and Lab 2 | 6 min |
| Import and Lab 3 | 8 min |
| Recap and quiz | 3 min |

---

## 1. Separating Environments

A mistake in dev must not damage prod, so **each environment needs its own state**.

**Analogy:** Practise in a training kitchen, not the restaurant's kitchen.

| | Separate directories | CLI workspaces |
|---|---|---|
| Code | Folder per environment, shared modules | One folder |
| State | Separate backend `key` or bucket | Separate state, same backend |
| Different accounts and access | Easy | Harder |
| Main risk | Some repeated code | Working in the wrong workspace |
| Best for | **Long-lived dev and prod** | Short-lived, similar copies |

### Workspace commands

```bash
terraform workspace list
terraform workspace new feature-a
terraform workspace select default
```

The current name is available in code as `terraform.workspace`.

> For stronger protection, use separate AWS accounts for dev and prod.

---

## 2. Lab 1: Create Dev and Prod

> **Cost:** The labs create empty S3 buckets. Requests may cost a very small amount.

### Step 1: Create a shared module

```bash
mkdir -p ~/terraform-lab/11-environments/modules/storage
cd ~/terraform-lab/11-environments
cp ../01-first/.gitignore .
export AWS_PROFILE=terraform-lab
```

**`modules/storage/main.tf`**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}

variable "bucket_name" {
  type = string
}

variable "environment" {
  type = string
}

resource "aws_s3_bucket" "this" {
  bucket = var.bucket_name

  tags = {
    Environment = var.environment
  }
}

output "bucket_name" {
  value = aws_s3_bucket.this.bucket
}
```

### Step 2: Generate both environments

```bash
STATE_BUCKET=$(terraform -chdir=../00-bootstrap output -raw bucket_name)
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

for ENV in dev prod; do
  mkdir -p "live/$ENV"
  cat > "live/$ENV/main.tf" <<EOF
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  backend "s3" {
    bucket       = "$STATE_BUCKET"
    key          = "environments/$ENV/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}

provider "aws" {
  region = "ap-south-1"
}

module "storage" {
  source      = "../../modules/storage"
  bucket_name = "lab-app-$ENV-$ACCOUNT_ID"
  environment = "$ENV"
}

output "bucket_name" {
  value = module.storage.bucket_name
}
EOF
done
```

```text
11-environments/
|-- modules/storage/main.tf
`-- live/
    |-- dev/main.tf    ---> state key: environments/dev/...
    `-- prod/main.tf   ---> state key: environments/prod/...
```

### Step 3: Apply both

```bash
terraform -chdir=live/dev init
terraform -chdir=live/dev apply
terraform -chdir=live/prod init
terraform -chdir=live/prod apply
```

Each plan should show `1 to add`. `-chdir` runs Terraform in another folder.

### Step 4: Confirm the separation

```bash
aws s3 ls "s3://$STATE_BUCKET/environments/" --recursive
terraform -chdir=live/dev plan -destroy
```

There are two state objects, and the dev destroy plan contains **only the dev
bucket**. Do not destroy it yet.

---

## 3. What Is Drift?

> **Drift is a difference between your code and the real infrastructure,
> usually caused by a change outside Terraform.**

| Choice | Action |
|---|---|
| The manual change was wrong | Run `terraform apply` to restore the code's settings |
| The manual change was right | Update the code, then plan and apply |
| Another system owns the setting | Consider a narrow `ignore_changes` |

### What does `-refresh-only` do?

| Command | Changes AWS? | Changes state? |
|---|---|---|
| `terraform plan -refresh-only` | No | No |
| `terraform apply -refresh-only` | No | Yes, after approval |

> A refresh-only apply does not update your code. If the code still differs,
> the next normal plan will propose to change AWS back.

Terraform does not notice every manual change. A new server created by hand,
for example, is not in state and will not appear in the plan.

---

## 4. Lab 2: Detect and Correct Drift

### Step 1: Change a tag by hand

```bash
DEV_BUCKET=$(terraform -chdir=live/dev output -raw bucket_name)

aws s3api put-bucket-tagging \
  --bucket "$DEV_BUCKET" \
  --tagging 'TagSet=[{Key=Environment,Value=changed-by-hand}]'
```

### Step 2: View the drift

```bash
terraform -chdir=live/dev plan -refresh-only
terraform -chdir=live/dev plan
```

The first plan reports what changed outside Terraform. The second proposes a fix:

```text
~ "Environment" = "changed-by-hand" -> "dev"
```

### Step 3: Correct it

```bash
terraform -chdir=live/dev apply
terraform -chdir=live/dev plan
```

The final plan should show `No changes`.

### Finding drift automatically

Schedule this command in CI/CD:

```bash
terraform plan -detailed-exitcode
```

Exit code `2` means that changes are pending. Send an alert for a person to
review. The cause may be drift or code that has not been applied.

---

## 5. What Is Import?

> **Import connects an existing object to a Terraform resource address.**

**Analogy:** A guest is already in the hotel, but is missing from the register.
Import adds the entry.

```hcl
import {
  to = aws_s3_bucket.legacy
  id = "existing-bucket-name"
}
```

| Method | Preview in plan? | Best for |
|---|---|---|
| `import` block | Yes | **Most work; easy to review** |
| `terraform import ADDRESS ID` | No | Older workflows |

The ID format depends on the resource. Check the **Import** section of its
registry documentation.

---

## 6. Lab 3: Import an Existing Bucket

### Step 1: Create a bucket outside Terraform

```bash
mkdir -p ~/terraform-lab/12-import
cd ~/terraform-lab/12-import
cp ../01-first/.gitignore .
cp ../02-web/versions.tf .

ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export TF_VAR_legacy_bucket="lab-legacy-$ACCOUNT_ID"

aws s3api create-bucket \
  --bucket "$TF_VAR_legacy_bucket" \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

### Step 2: Create `main.tf`

```hcl
variable "legacy_bucket" {
  type = string
}

import {
  to = aws_s3_bucket.legacy
  id = var.legacy_bucket
}

resource "aws_s3_bucket" "legacy" {
  bucket = var.legacy_bucket
}
```

### Step 3: Preview and import

```bash
terraform init
terraform plan
```

Look for `1 to import`, `0 to add`, and `0 to destroy`. An in-place change is
expected, because `versions.tf` adds default tags to the bucket.

```bash
terraform apply
terraform state list
terraform plan
```

The bucket is now managed, and the final plan should show `No changes`. You
may delete the `import` block after a successful import.

> **Warning:** If an import plan shows `-/+`, stop. Correct the code before
> applying, or the existing object may be replaced.

### Can Terraform write the code for me?

Yes. If you have an `import` block but no matching `resource` block, run:

```bash
terraform plan -generate-config-out=generated.tf
```

Treat the result as a **draft**. It may need corrections and usually needs
tidying before you use it.

---

## 7. Clean Up

```bash
terraform destroy
cd ../11-environments
terraform -chdir=live/dev destroy
terraform -chdir=live/prod destroy
unset TF_VAR_legacy_bucket
```

The first command deletes the imported bucket too, because Terraform now
manages it. **Keep the state bucket for Session 4.**

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| Two environments with the same backend `key` | Give each a unique key |
| Assuming `dev.tfvars` creates separate state | Use a separate backend key or workspace |
| Applying in the wrong folder | Check the folder, account, and plan |
| Using import to copy a resource | Import manages the original; it makes no copy |
| Importing one object into two states | Give each object one owner |
| Correcting drift without asking why | Find out whether it was an emergency fix |

---

## 9. Key Takeaways

- Every environment needs separate state
- Directories suit long-lived environments
- Drift needs a decision: restore the setting or update the code
- Import adds an existing object to state
- After an import, aim for a plan with no unexpected changes

---

## 10. Quick Quiz

1. Why should dev and prod have separate state?
2. Which is usually better for long-lived environments: directories or workspaces?
3. Does `plan -refresh-only` change AWS?
4. Does import create a new AWS object?
5. What happens if you import a bucket and then run `terraform destroy`?

<details>
<summary>Click to see the answers</summary>

1. To limit the effect of a mistake to one environment.
2. Directories.
3. No.
4. No. It connects an existing object to Terraform.
5. Terraform plans to delete the bucket, because it now manages it.

</details>

## 11. Interview Questions

1. How do you manage several environments in Terraform?
2. What are the limits of CLI workspaces?
3. How would you detect drift automatically?
4. How do you bring an existing resource under Terraform's control?
5. What would you check before applying an import plan?

## 12. Practice Task

1. Add a `test` environment with its own state key
2. Create two workspaces in a small local project, and compare their state
3. Change a tag by hand, but this time update the code to accept it
4. Import a manually created security group, and run the plan until it is clean
5. Destroy all practice resources

---

## Session 3 Checklist

- [ ] I can choose between `count` and `for_each`
- [ ] I can create and connect modules
- [ ] I can use and upgrade module versions
- [ ] I can separate environments
- [ ] I can import resources and handle drift

**Next:** Session 4 - Part A: Integrating Terraform with Ansible

## Trainer Tips

- **Make the dev destroy plan the highlight of Lab 1.** Seeing that prod is absent proves why separate state matters.
- **For drift, ask "Who is right: the code or the manual change?"** Students should learn that restoring the code isn't always the correct answer.
- **Use one terminal throughout**, because the labs rely on shell variables such as `STATE_BUCKET`.
- **Warn students before cleanup** that destroying an imported resource deletes the original.
- **If you run short of time**, demonstrate Lab 3 and assign workspaces as homework.

**Terraform Session 3 is complete.** Reply **"next"** for **Session 4, Part A: Integrating Terraform with Ansible**, where students will provision servers with Terraform and prepare them for Ansible.

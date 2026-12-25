Assistant: Below is **Session 1, Part B**. Save it as `terraform/session-1/part-b.md`.

# Session 1 - Part B: Installation, AWS Access, and Providers

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 1 - Part A and an AWS account

## Learning Objectives

By the end of this part, you will be able to:

- Install and verify Terraform
- Connect Terraform to AWS safely
- Configure a provider and its version
- Explain what `terraform init` does
- Run your first configuration without creating AWS resources

## Suggested Timing

| Topic | Time |
|---|---|
| Install Terraform | 6 min |
| Set up AWS access | 7 min |
| Providers and versions | 7 min |
| Hands-on lab | 7 min |
| Recap and quiz | 3 min |

---

## 1. Install Terraform

### Ubuntu or WSL

```bash
sudo apt update
sudo apt install -y wget gpg lsb-release unzip curl

wget -O- https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
sudo apt install -y terraform
```

### macOS

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

### Verify

```bash
terraform version
```

> Use **version 1.11 or later** for this course. We will use S3 native state
> locking in Session 2.

**Optional:** Install the HashiCorp Terraform extension in VS Code for
highlighting and auto-completion.

---

## 2. Set Up AWS Access

Terraform must prove its identity to AWS before it can manage anything.

**Analogy:** Terraform is a contractor. Credentials are the entry pass, and
IAM permissions decide which rooms it may enter.

### Step 1: Install AWS CLI version 2

For Ubuntu or WSL on an x86_64 machine:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

On macOS, use `brew install awscli`.

### Step 2: Choose an access method

| Method | Best for | Credentials |
|---|---|---|
| **IAM Identity Center (SSO)** | People using laptops | Temporary |
| **IAM role** | EC2 instances and CI/CD | Temporary |
| **IAM user access key** | Labs with no better option | Long-lived |

**Recommended: IAM Identity Center**

```bash
aws configure sso --profile terraform-lab
aws sso login --profile terraform-lab
```

**Fallback for a training account: access key**

```bash
aws configure --profile terraform-lab
```

Enter the access key, secret key, region `ap-south-1`, and output `json`.

### Step 3: Select and test the profile

```bash
export AWS_PROFILE=terraform-lab
aws sts get-caller-identity
```

You should see your account ID and ARN. The `export` applies only to the
current terminal, so repeat it in each new one.

> **Security rules**
> - Never use root user access keys
> - Never write credentials in `.tf` files
> - Never commit credentials to Git
> - Delete lab access keys after the training

---

## 3. What Is a Provider?

> **A provider is a plugin that lets Terraform work with a platform.**

**Analogy:** A translator between Terraform and the platform's API.

| Provider | Manages |
|---|---|
| `hashicorp/aws` | AWS |
| `hashicorp/azurerm` | Azure |
| `hashicorp/google` | Google Cloud |
| `hashicorp/random` | Random values |
| `integrations/github` | GitHub |

Find providers at <https://registry.terraform.io>.

### Two blocks, two jobs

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
```

| Block | Question it answers |
|---|---|
| `required_providers` | **Which** plugin and version? |
| `provider` | **How** should it be configured? |

---

## 4. Version Constraints

| Constraint | Meaning |
|---|---|
| `= 6.2.0` | Exactly this version |
| `>= 6.0` | This version or newer |
| `~> 6.0` | 6.0 or newer, but below 7.0 |
| `~> 6.2.0` | 6.2.0 or newer, but below 6.3.0 |

**Memory trick:** `~>` lets only the **last written number** increase.

### The lock file

`terraform init` creates `.terraform.lock.hcl`, which records the selected
provider versions and checksums.

| Item | Commit to Git? | Why |
|---|---|---|
| `*.tf` | Yes | Your code |
| `.terraform.lock.hcl` | **Yes** | Same provider versions for the team |
| `.terraform/` | No | Downloaded files |
| `*.tfstate` | No | May contain secrets |

To upgrade providers within your constraints, run `terraform init -upgrade`.

> This **dependency lock file** is different from **state locking**, which
> we cover in Session 2.

---

## 5. What Does `terraform init` Do?

```text
terraform init
   |-- Sets up the backend (where state is stored)
   |-- Downloads modules
   |-- Downloads providers
   `-- Creates or updates the lock file
```

Run it for a new project, after cloning one, or after changing providers,
modules, or the backend. It is safe to run again.

---

## 6. Hands-on Lab: Your First Configuration

This lab only **reads** account details. It creates no AWS resources.

### Step 1: Create the project

```bash
mkdir -p ~/terraform-lab/01-first
cd ~/terraform-lab/01-first
```

### Step 2: Create `versions.tf`

Copy both blocks from section 3 into this file.

### Step 3: Create `main.tf`

```hcl
data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}

output "region" {
  value = data.aws_region.current.region
}
```

| Block | Purpose |
|---|---|
| `data` | Reads existing information |
| `output` | Displays a value |

Terraform loads all `.tf` files in the folder together. File names are only
for organisation.

### Step 4: Create `.gitignore`

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
crash.log
```

`*.tfvars` files may contain secrets. Teams sometimes commit safe ones deliberately.

### Step 5: Initialise and check

```bash
terraform init
terraform fmt
terraform validate
```

| Command | Purpose |
|---|---|
| `fmt` | Formats the code neatly |
| `validate` | Checks that the configuration is valid |

`validate` does not check your AWS permissions or whether an apply will succeed.

### Step 6: Plan and apply

```bash
terraform plan
terraform apply
```

Type `yes` when asked. Expected ending, with your own account ID:

```text
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

account_id = "123456789012"
region = "ap-south-1"
```

**Terraform can now talk to your AWS account.**

### Step 7: Explore

```bash
ls -a
terraform providers
terraform output
```

Find `.terraform/`, `.terraform.lock.hcl`, and `terraform.tfstate`.

---

## 7. Using Multiple Regions

Use an `alias` for an additional provider configuration:

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "virginia"
  region = "us-east-1"
}

data "aws_region" "virginia" {
  provider = aws.virginia
}
```

The provider without an alias is the default. This is a reading example.

---

## 8. Troubleshooting

| Error | Likely cause | Fix |
|---|---|---|
| `terraform: command not found` | Not installed or not in `PATH` | Repeat the installation check |
| `No valid credential sources found` | Profile not selected | Set `AWS_PROFILE` |
| Expired token | SSO session ended | Run `aws sso login` again |
| `AccessDenied` or `UnauthorizedOperation` | Missing IAM permission | Check the policy |
| `Inconsistent dependency lock file` | Provider requirements changed | Run `terraform init` |
| `Unsupported Terraform Core version` | Terraform is too old | Upgrade Terraform |

**First check:** Does `aws sts get-caller-identity` work in the same terminal?

---

## 9. Key Takeaways

- Providers connect Terraform to platforms
- Prefer temporary AWS credentials
- `required_providers` selects the plugin, and `provider` configures it
- `terraform init` prepares the working folder
- Commit the lock file, but never state or credentials

---

## 10. Quick Quiz

1. Which command downloads providers?
2. What does `~> 6.0` allow?
3. Should `.terraform.lock.hcl` be committed to Git?
4. Does a `data` block create a resource?
5. Which command shows your current AWS identity?

<details>
<summary>Click to see the answers</summary>

1. `terraform init`.
2. Version 6.0 or newer, but below 7.0.
3. Yes.
4. No. It reads information.
5. `aws sts get-caller-identity`.

</details>

## 11. Interview Questions

1. What happens when you run `terraform init`?
2. How should Terraform authenticate to AWS?
3. What is the purpose of the dependency lock file?
4. What is the difference between `required_providers` and `provider`?
5. How do you use two AWS regions in one configuration?

## 12. Practice Task

1. Add an output for `data.aws_caller_identity.current.arn`
2. Add the data source `aws_availability_zones` and output its `names`
3. Mess up the spacing in `main.tf`, then run `terraform fmt`
4. Set `AWS_PROFILE` to a wrong name, read the error, and fix it
5. Delete `.terraform/`, run `terraform plan`, and then recover

---

**Next:** Session 1 - Part C: Resources, Data Sources, and Dependencies

## Trainer Tips

- **Ask students to install Terraform and the AWS CLI before class.** Downloads and account problems can easily use up the whole session.
- **Hide your credentials when sharing your screen**, and never type a secret key while recording.
- **Test AWS first, then Terraform.** If `aws sts get-caller-identity` fails, fix that before continuing.
- **Clear up the two "locks" early:** the lock file fixes provider versions, while state locking stops two people from changing state together.
- **If you run short of time**, assign multiple regions and version constraints as reading material.

Reply **"next"** for **Session 1, Part C: Resources, Data Sources, and Dependencies**, where students will write code for a VPC, security group, and EC2 web server.

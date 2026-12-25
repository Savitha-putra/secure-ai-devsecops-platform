Assistant: Below is **Session 3, Part C**. Save it as `terraform/session-3/part-c.md`.

# Session 3 - Part C: Registry Modules and Versioning

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 3 - Part B

## Learning Objectives

By the end of this part, you will be able to:

- Find and evaluate modules in the Terraform Registry
- Use a public module with a safe version constraint
- Explain semantic versioning
- Publish and use module versions with Git tags
- Upgrade a module safely

## Suggested Timing

| Topic | Time |
|---|---|
| Registry and module sources | 7 min |
| Versioning | 6 min |
| Lab 1: registry module | 6 min |
| Lab 2: version your own module | 8 min |
| Recap and quiz | 3 min |

---

## 1. What Is the Terraform Registry?

> **The Terraform Registry is a public library of providers and modules.**

**Analogy:** In Part B, you cooked from scratch. The registry sells ready-made
meals. They save time, but you should still read the label.

Website: <https://registry.terraform.io>

| Terraform | Ansible equivalent |
|---|---|
| Terraform Registry | Ansible Galaxy |
| Module | Role |
| `terraform init` downloads it | `ansible-galaxy install` downloads it |

### Read a module address

```text
terraform-aws-modules / vpc / aws
          |              |     |
      namespace        name  provider
```

---

## 2. Where Can a Module Come From?

| Source | Example | How to choose a version |
|---|---|---|
| Local folder | `./modules/network` | Uses the files as they are |
| Registry | `terraform-aws-modules/vpc/aws` | `version` argument |
| Git | `git::https://github.com/ORG/REPO.git?ref=v1.2.0` | `ref` in the address |

> **Remember:** `version` works only with registry modules. For Git, use `?ref=`.

For a module in a subfolder of a Git repository, use a double slash:

```hcl
source = "git::https://github.com/ORG/REPO.git//modules/network?ref=v1.2.0"
```

---

## 3. Check Before You Trust

A module can create costly or insecure resources in your account. Before using one:

- [ ] Is it actively maintained?
- [ ] Are the inputs, outputs, and examples documented?
- [ ] Which Terraform and provider versions does it need?
- [ ] What resources does it create?
- [ ] Does the plan contain anything unexpected?

A "partner" or "verified" label is helpful, but it does not replace your own review.

---

## 4. Semantic Versioning

```text
   2   .   4   .   1
 MAJOR   MINOR   PATCH
```

| Part | Meaning | Example | Risk |
|---|---|---|---|
| **Major** | Breaking change | An input is renamed | High |
| **Minor** | New compatible feature | An optional input is added | Lower |
| **Patch** | Compatible fix | A bug is fixed | Lowest |

**Memory trick:** Major **breaks**, minor **adds**, patch **fixes**.

This is a promise made by the author, not a guarantee. Always read the plan.

### Which constraint should I use?

| Constraint | Allows | Good for |
|---|---|---|
| `"6.0.1"` | Only that version | Production root modules |
| `"~> 6.0"` | 6.0 or newer, below 7.0 | Labs and regular updates |
| No version | Newest available | **Avoid** |

### An important surprise

> **`.terraform.lock.hcl` locks providers, not modules.**

With `~> 6.0`, a teammate who runs `init` later could download a newer module
version than yours. Use an **exact version** when everyone must get the same code.

---

## 5. Lab 1: Use a Registry Module

This lab uses **plan only**. It creates no AWS resources.

### Step 1: Create the project

```bash
mkdir -p ~/terraform-lab/09-registry
cd ~/terraform-lab/09-registry
cp ../01-first/.gitignore .
cp ../02-web/versions.tf .
export AWS_PROFILE=terraform-lab
```

### Step 2: Create `main.tf`

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "registry-lab"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]

  enable_nat_gateway = false
}

output "vpc_id" {
  value = module.vpc.vpc_id
}
```

> **Cost warning:** NAT gateways are charged while they exist and for the data
> they process. We keep them off in this lab.

### Step 3: Initialise and plan

```bash
terraform init
terraform validate
terraform plan
```

The exact number of resources can differ between module versions.

### Step 4: Investigate

```bash
python3 -m json.tool .terraform/modules/modules.json
ls .terraform/modules/vpc
```

Find the downloaded version. Then answer these questions from the plan:

1. How many subnets will be created?
2. Is there a NAT gateway?
3. Did the module include anything you did not expect?

**Discuss:** You wrote a few lines, but the module plans many resources.
You are responsible for all of them.

---

## 6. Lab 2: Version Your Own Module

We use a local Git repository, so no GitHub account or AWS resource is needed.
Our module creates standard names.

### Step 1: Create the module repository

```bash
mkdir -p ~/terraform-lab/terraform-label
cd ~/terraform-lab/terraform-label
git init
git config user.name "Terraform Student"
git config user.email "student@example.com"

cat > main.tf <<'EOF'
variable "name" {
  type = string
}

variable "environment" {
  type = string
}

output "id" {
  value = "${var.name}-${var.environment}"
}
EOF

git add main.tf
git commit -m "Create label module"
git tag v1.0.0
```

### Step 2: Release a breaking change

We rename the input `environment` to `env`:

```bash
sed -i.bak 's/environment/env/g' main.tf
rm main.tf.bak
git add main.tf
git commit -m "Rename environment input to env"
git tag v2.0.0
git tag
```

**Why v2.0.0?** Existing callers use the old input name, so this change breaks them.

### Step 3: Use version 1

```bash
mkdir -p ~/terraform-lab/10-versions
cd ~/terraform-lab/10-versions

cat > main.tf <<EOF
module "label" {
  source      = "git::file://$HOME/terraform-lab/terraform-label?ref=v1.0.0"
  name        = "shop"
  environment = "dev"
}

output "label" {
  value = module.label.id
}
EOF

terraform init
terraform plan
```

You should see:

```text
+ label = "shop-dev"
```

The newest code is v2.0.0, but this project safely stays on v1.0.0.

### Step 4: Upgrade and read the error

In `main.tf`, change `v1.0.0` to `v2.0.0`, then run:

```bash
terraform init
```

Terraform should report two problems:

| Error | Reason |
|---|---|
| Missing required argument | `env` is now required |
| Unsupported argument | `environment` no longer exists |

### Step 5: Fix the caller

Change this line in `main.tf`:

```hcl
  env = "dev"
```

It replaces the `environment = "dev"` line. Then run:

```bash
terraform fmt
terraform init
terraform plan
```

The result is `shop-dev` again. **The upgrade was a deliberate, reviewed change.**

---

## 7. How to Upgrade a Module Safely

```text
Read the changelog
       |
Change the version in a Git branch
       |
terraform init -upgrade
       |
terraform plan  ---> look for - and -/+
       |
Test in dev  --->  review  --->  production
```

- `-upgrade` looks for newer **module and provider** versions allowed by your
  constraints.
- Upgrade one major version at a time, and follow the author's upgrade guide.
- Commit any changes to `.terraform.lock.hcl` with the upgrade.

---

## 8. Build or Reuse?

| Situation | Good choice |
|---|---|
| Common, complex design such as a VPC | Consider a registry module |
| Strict company rules | Build your own, or wrap a public module |
| One simple resource | Write the resource directly |
| Shared by several teams | Versioned module in Git or a private registry |

---

## 9. Common Mistakes

| Problem | Fix |
|---|---|
| Registry module has no version | Add a `version` |
| `version` used with a Git source | Use `?ref=` |
| Version changed, but `Module not installed` appears | Run `terraform init` |
| Editing files in `.terraform/modules` | Change inputs or the source repository |
| Moving an existing Git tag | Publish a new version |
| Following a branch such as `main` | Use a release tag or commit |
| Assuming the lock file covers modules | Pin exact module versions |

---

## 10. Key Takeaways

- The registry provides reusable modules, but you must review them
- Registry modules use `version`, and Git modules use `ref`
- Major breaks, minor adds, patch fixes
- The dependency lock file does not lock module versions
- Treat every module upgrade as an infrastructure change

---

## 11. Quick Quiz

1. In `terraform-aws-modules/vpc/aws`, what is `vpc`?
2. How do you choose version `v1.2.0` of a Git module?
3. Which number changes when an input is renamed?
4. Does `.terraform.lock.hcl` lock module versions?
5. Which option checks for newer allowed versions?

<details>
<summary>Click to see the answers</summary>

1. The module name.
2. Add `?ref=v1.2.0` to its source.
3. The major version.
4. No. It locks providers.
5. `terraform init -upgrade`.

</details>

## 12. Interview Questions

1. How do you evaluate a public Terraform module?
2. What is the difference between `version` and `ref`?
3. Explain semantic versioning with a module example.
4. How would you upgrade a production module?
5. Why might two teammates get different module versions?

## 13. Practice Task

1. In Lab 1, replace `~> 6.0` with the exact version you downloaded
2. Find the VPC module's output for public subnet IDs, and display it
3. Set `enable_nat_gateway = true`, run **only** a plan, and count the NAT gateways
4. Set it back to `false`
5. Add an optional `team` input to the label module. Should this be v2.1.0 or v3.0.0?

<details>
<summary>Click to see the answers to tasks 2 and 5</summary>

**Task 2:** `module.vpc.public_subnets`

**Task 5:** `v2.1.0`, provided the input has a default and existing results do
not change.

</details>

---

**Next:** Session 3 - Part D: Environments, Import, and Drift

## Trainer Tips

- **Run `terraform init` for Lab 1 before class** if your network is slow, as it downloads both the AWS provider and the module.
- **Make Lab 2 the highlight.** Students see a breaking change from both sides: as the module's author and as its user.
- **Ask, "Major, minor, or patch?"** for a few examples, such as fixing a typo, adding an optional input, and removing an output.
- **Repeat the lock file surprise.** Many experienced users also assume that it pins module versions.
- **If you run short of time**, demonstrate Lab 1 and let students complete Lab 2 themselves.

Reply **"next"** for **Session 3, Part D: Environments, Import, and Drift**, which completes Session 3.

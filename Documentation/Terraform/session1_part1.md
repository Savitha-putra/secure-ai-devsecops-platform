Assistant: # Terraform Training Plan (7 Hours)

| Session | Part A (30 min) | Part B (30 min) | Part C (30 min) | Part D (30 min) |
|---|---|---|---|---|
| **1: Foundations** (2 hrs) | IaC and Terraform introduction | Installation, AWS access, and providers | Resources, data sources, and dependencies | Core commands: init, plan, apply, destroy |
| **2: Configuration and State** (2 hrs) | Variables | Locals, outputs, and expressions | State basics | S3 remote state with native locking |
| **3: Modules and Reuse** (2 hrs) | `count`, `for_each`, and lifecycle | Creating modules | Registry modules and versioning | Environments, import, and drift |
| **4: Terraform + Ansible** (1 hr) | Integration methods | Final project and cleanup | - | - |


# Session 1 - Part A: Infrastructure as Code and Introduction to Terraform

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Basic Linux and AWS knowledge

## Learning Objectives

By the end of this part, you will be able to:

- Explain Infrastructure as Code (IaC) in simple words
- Describe what Terraform is and why teams use it
- Define provider, resource, state, and module
- Explain the write, plan, and apply workflow
- Read a simple Terraform configuration

## Suggested Timing

| Topic | Time |
|---|---|
| Manual setup and IaC | 6 min |
| What is Terraform? | 5 min |
| Building blocks and architecture | 8 min |
| Hands-on demo | 8 min |
| Recap and quiz | 3 min |

---

## 1. The Problem: Creating Infrastructure by Hand

Your manager says:

> "Create a network, two servers, and a firewall. Then create the same setup
> for testing and production."

In the AWS console, this means many screens and clicks, repeated three times.

| Problem | Example |
|---|---|
| **Slow** | The same clicks for every environment |
| **Human error** | Port 22 is opened to everyone by mistake |
| **Inconsistency** | Test and production do not match |
| **Poor history** | The reason for a change is not recorded |
| **Difficult cleanup** | A forgotten server keeps costing money |

---

## 2. What Is Infrastructure as Code?

> **Infrastructure as Code means defining infrastructure in files instead of
> creating it by hand.**

**Analogy:** An architect's blueprint. You can review it before building, and
use it again to build the same house elsewhere.

| Benefit | Meaning |
|---|---|
| Repeatable | Build similar environments from the same code |
| Reviewable | Teammates check changes before they are applied |
| Versioned | Git records who changed what |
| Reusable | One design can serve many projects |

---

## 3. What Is Terraform?

> **Terraform is an IaC tool that creates, changes, and removes
> infrastructure using configuration files.**

| Item | Detail |
|---|---|
| Created by | HashiCorp, first released in 2014 |
| Language | HCL (HashiCorp Configuration Language) |
| File extension | `.tf` |
| Style | Declarative |
| Works with | AWS, Azure, Google Cloud, Kubernetes, GitHub, and more |
| Licence | Business Source License since version 1.6 |

**OpenTofu** is an open-source fork of Terraform with a similar workflow.

### Declarative style

You describe **what** you want, and Terraform works out the steps.

```text
You write : "I want 3 servers"
Existing  : 2 servers
Terraform : "I will create 1 more"
```

**Analogy:** You tell a taxi driver the destination, not every turn.

> **Note:** Terraform supports many clouds, but the code is not automatically
> portable. An AWS server and an Azure server use different resource types.

---

## 4. The Four Building Blocks

| Block | Simple meaning | House analogy |
|---|---|---|
| **Provider** | Plugin that talks to a platform | Contractor |
| **Resource** | Something to create or manage | Door, wall, or room |
| **State** | Record of what Terraform manages | Property register |
| **Module** | Reusable group of configuration | Ready-made room design |

### 4.1 Provider

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

The AWS provider translates Terraform's requests into AWS API calls.

### 4.2 Resource

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "my-unique-training-logs"
}
```

```text
resource   "aws_s3_bucket"   "logs"
   |              |             |
block type   resource type   local name
```

The resource address is `aws_s3_bucket.logs`. The local name is used inside
Terraform. The real bucket name is `my-unique-training-logs`.

### 4.3 State

State connects your code to real objects:

```text
Code                     State                    AWS
aws_instance.web  --->   i-0abc123        --->    Real EC2 instance
```

By default, it is stored in a local file named `terraform.tfstate`.

> **Security:** State can contain secrets in plain text. Never commit it to Git.

### 4.4 Module

```hcl
module "network" {
  source = "./modules/network"
}
```

Every Terraform configuration is already a module. The folder in which you
run Terraform is called the **root module**.

---

## 5. Terraform Architecture

```text
   .tf files            State
       |                  |
       +--------+---------+
                |
                v
        +----------------+
        | Terraform Core |   Compares and plans
        +-------+--------+
                |
                v
        +----------------+
        |    Provider    |   Calls the API
        +-------+--------+
                |
                v
        AWS / Azure / GitHub
```

| Part | Job |
|---|---|
| **Terraform Core** | Reads code and state, then builds the plan |
| **Provider** | Reads and changes objects through an API |

Terraform needs no agent on the servers it creates.

---

## 6. The Terraform Workflow

```text
Write  --->  Init  --->  Plan  --->  Apply
                                       |
                    Destroy  <---------+
                 (when no longer needed)
```

| Step | Command | Meaning |
|---|---|---|
| Write | - | Describe the infrastructure |
| Init | `terraform init` | Prepare the folder and download providers |
| Plan | `terraform plan` | Preview the changes |
| Apply | `terraform apply` | Make the changes after approval |
| Destroy | `terraform destroy` | Remove the managed resources |

### Plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `-` | Destroy |
| `~` | Update in place |
| `-/+` | Destroy, then create a replacement |

> **Golden rule:** Always read the plan. Look carefully for `-` and `-/+`.

---

## 7. Terraform vs Other Tools

| Tool | Main use | Scope |
|---|---|---|
| **Terraform** | Provision infrastructure | Many platforms |
| **CloudFormation** | Provision infrastructure | Mainly AWS |
| **Pulumi** | Provision with programming languages | Many platforms |
| **Ansible** | Configure systems and deploy apps | Many platforms |

**Remember:** Terraform builds the house. Ansible sets up the rooms.

---

## 8. Hands-on Demo: Build a Mini Terraform

You need only Python 3. No AWS account or Terraform installation is required.
This demo compares **desired resources** with **saved state**.

### Step 1: Create the script

```bash
mkdir -p ~/mini-terraform
cd ~/mini-terraform

cat > mini.py <<'EOF'
import json
import os
import sys

STATE = "state.json"

with open("desired.json") as f:
    desired = json.load(f)

state = {}
if os.path.exists(STATE):
    with open(STATE) as f:
        state = json.load(f)

changes = 0
for name in sorted(set(desired) | set(state)):
    if name not in state:
        print(f"+ create  {name}: {desired[name]}")
        changes += 1
    elif name not in desired:
        print(f"- destroy {name}")
        changes += 1
    elif desired[name] != state[name]:
        print(f"~ update  {name}: {state[name]} -> {desired[name]}")
        changes += 1

if changes == 0:
    print("No changes.")

if len(sys.argv) > 1 and sys.argv[1] == "apply":
    with open(STATE, "w") as f:
        json.dump(desired, f, indent=2)
    print("Apply complete.")
EOF
```

### Step 2: Plan, then apply

```bash
echo '{"web1": "small", "web2": "small"}' > desired.json

python3 mini.py
python3 mini.py apply
python3 mini.py
```

**Output:**

```text
+ create  web1: small
+ create  web2: small
+ create  web1: small
+ create  web2: small
Apply complete.
No changes.
```

The first command only previews. The second applies. The third finds nothing to do.

### Step 3: Change the desired state

```bash
echo '{"web1": "large", "web3": "small"}' > desired.json
python3 mini.py
```

**Output:**

```text
~ update  web1: small -> large
- destroy web2
+ create  web3: small
```

We never wrote "delete web2". Removing it from the desired state was enough.

### Step 4: Lose the state

```bash
python3 mini.py apply
rm state.json
python3 mini.py
```

**Output of the last command:**

```text
+ create  web1: large
+ create  web3: small
```

The tool forgot what it had created and wants to create everything again.
**This is why protecting state matters.**

> **Demo limit:** Our script creates nothing real. Terraform also reads real
> objects through providers and handles dependencies between them.

---

## 9. Common Misunderstandings

| Myth | Fact |
|---|---|
| "Terraform works only with AWS" | It has providers for many platforms |
| "`plan` creates resources" | It previews changes |
| "Deleting code only deletes text" | The next apply may destroy the real resource |
| "Terraform manages everything in my account" | It manages only the objects tracked in its state |
| "State is just a temporary file" | It is essential and must be protected |

---

## 10. Key Takeaways

- IaC makes infrastructure repeatable and reviewable
- Terraform is declarative
- **Providers** communicate with platforms
- **Resources** describe what to manage
- **State** records what is managed
- **Modules** make configuration reusable
- Always review the plan before applying

---

## 11. Quick Quiz

1. What does declarative mean?
2. Which component communicates with AWS?
3. Which command previews changes?
4. What does `-/+` mean in a plan?
5. Why should state not be stored in Git?

<details>
<summary>Click to see the answers</summary>

1. You describe the result you want, not every step.
2. The AWS provider.
3. `terraform plan`.
4. The resource will be destroyed and then replaced.
5. It can contain secrets. Git also provides no state locking.

</details>

## 12. Interview Questions

1. What is Infrastructure as Code, and what are its benefits?
2. Explain the Terraform architecture.
3. What is the difference between a provider and a resource?
4. Why does Terraform need state?
5. How does Terraform differ from Ansible?

## 13. Practice Task

1. Draw the Terraform architecture from memory
2. Add `db1` to `desired.json`, and predict the plan before running it
3. Change `desired.json` to `{}` and explain the result
4. Find the AWS provider at <https://registry.terraform.io>
5. Explain state to a classmate using your own analogy

---

**Next:** Session 1 - Part B: Installation, AWS Access, and Providers


## Trainer Tips

- **Ask students to predict every demo output** before you press Enter.
- **Make Step 4 the highlight.** Losing the state shows its importance better than a definition, and prepares students for the S3 lesson.
- **Repeat the four building blocks often:** contractor, room, register, and design.
- **If you run short of time**, assign the tool comparison and misunderstandings as reading material.

**Before Part B**, each student needs an AWS account with permission to manage EC2, VPC, and S3 resources. I'll use **Ubuntu or WSL** and the **`ap-south-1`** region unless you prefer something else.

Reply **"next"** for **Session 1, Part B: Installation, AWS Access, and Providers**.


````markdown
# DevOps Automation Training: Ansible and Terraform

A beginner-friendly, hands-on course on **configuring servers with Ansible**
and **building infrastructure with Terraform**.

> **Terraform builds the house. Ansible sets up the rooms.**

| Module | Duration | Parts | You will build |
|---|---|---|---|
| [Ansible](#module-1-ansible) | 6 hours | 12 | Web servers configured with roles and Vault |
| [Terraform](#module-2-terraform) | 7 hours | 14 | AWS servers built with Terraform and configured by Ansible |

---

## Who Is This For?

- Freshers and beginners in DevOps
- System administrators learning automation
- Trainers looking for ready-to-use lessons

## What You Need

- Basic Linux command-line knowledge
- Ubuntu, WSL, or macOS
- Git and a code editor
- An AWS account for the cloud labs
- Terraform 1.11 or later for the Terraform module

---

## Module 1: Ansible

### Session 1: Foundations

| Part | Topic |
|---|---|
| A | [Overview of configuration management](ansible/session1_part1.md) |
| B | [Introduction to Ansible and its architecture](ansible/session1_part2.md) |
| C | [Installing and configuring Ansible Core](ansible/session1_part3.md) |
| D | [Static inventories and ad-hoc commands](ansible/session1_part4.md) |

### Session 2: Playbooks

| Part | Topic |
|---|---|
| A | [YAML basics and your first playbook](ansible/session2_part1.md) |
| B | [Variables and facts](ansible/session2_part2.md) |
| C | [Loops and conditionals](ansible/session2_part3.md) |
| D | [Handlers and idempotency](ansible/session2_part4.md) |

### Session 3: Real-World Ansible

| Part | Topic |
|---|---|
| A | [AWS dynamic inventory](ansible/session3_part1.md) |
| B | [Creating and managing roles](ansible/session3_part2.md) |
| C | [Ansible Galaxy and Ansible Vault](ansible/session3_part3.md) |
| D | [Ansible vs Terraform and final project](ansible/session3_part4.md) |

**Review:** [Cheat sheet](ansible/ansible-cheat-sheet.md) | [Final exam](ansible/final-exam.md)

---

## Module 2: Terraform

### Session 1: Foundations

| Part | Topic |
|---|---|
| A | [Infrastructure as Code and introduction to Terraform](Terraform/session1_part1.md) |
| B | [Installation, AWS access, and providers](Terraform/session1_part2.md) |
| C | [Resources, data sources, and dependencies](Terraform/session1_part3.md) |
| D | [Core commands: plan, apply, and destroy](Terraform/session1_part4.md) |

### Session 2: Configuration and State

| Part | Topic |
|---|---|
| A | [Variables](Terraform/session2_part1.md) |
| B | [Locals, outputs, and expressions](Terraform/session2_part2.md) |
| C | [Understanding Terraform state](Terraform/session2_part3.md) |
| D | [S3 remote state with native locking](Terraform/session2_part4.md) |

### Session 3: Modules and Reuse

| Part | Topic |
|---|---|
| A | [`count`, `for_each`, and lifecycle](Terraform/session3_part1.md) |
| B | [Creating Terraform modules](Terraform/session3_part2.md) |
| C | [Registry modules and versioning](Terraform/session3_part3.md) |
| D | [Environments, import, and drift](Terraform/session3_part4.md) |

### Session 4: Terraform with Ansible

| Part | Topic |
|---|---|
| A | [Integrating Terraform with Ansible](Terraform/session4_part1.md) |
| B | [Final project and cleanup](Terraform/session4_part2.md) |

**Review:** [Cheat sheet](terraform/terraform-cheat-sheet.md) | [Final exam](terraform/final-exam.md)

---

## Learning Path

```text
Ansible basics -> Playbooks -> Roles and Vault
                                     |
                                     v
Terraform basics -> State -> Modules -> Terraform + Ansible project
```

Complete the Ansible module first, because the final Terraform session uses it.

## How to Use This Course

1. Read the learning objectives
2. Type and run the lab commands yourself
3. Predict the result before each run
4. Answer the quiz without looking back
5. Complete the practice task
6. Clean up your lab resources

---

## Repository Structure

```text
.
|-- README.md
|-- ansible/
|   |-- session-1/ to session-3/
|   |-- ansible-cheat-sheet.md
|   `-- final-exam.md
`-- terraform/
    |-- session-1/ to session-4/
    |-- terraform-cheat-sheet.md
    `-- final-exam.md
```

---

## Cost and Safety

> **Some labs create AWS resources that may cost money.**

- Use a training account, not a production account
- Set up an AWS budget alert before you start
- Read every Terraform plan before approving it
- Follow the cleanup steps at the end of each lab
- Never commit passwords, private keys, access keys, or state files

---

## Progress Tracker

- [ ] Ansible Session 1
- [ ] Ansible Session 2
- [ ] Ansible Session 3
- [ ] Ansible final exam
- [ ] Terraform Session 1
- [ ] Terraform Session 2
- [ ] Terraform Session 3
- [ ] Terraform Session 4
- [ ] Terraform final exam

---

## Useful Links

- [Ansible documentation](https://docs.ansible.com)
- [Ansible Galaxy](https://galaxy.ansible.com)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Registry](https://registry.terraform.io)

## Contributing

Found a mistake or have an idea? Open an issue or a pull request. Please test
any commands before you submit them.


## Before You Publish

- **Move the Ansible files into an `ansible/` folder.** I originally suggested paths such as `session-1/part-a.md`, but the README links expect `ansible/session-1/part-a.md`.
- **Keep both answer keys out of the public repository**, including its Git history.
- **Run every lab once in your training account.** I haven't executed them, and tool versions, AWS settings, and account permissions can affect the results.
- **Add a `LICENSE` file** if you want others to reuse or adapt your material.

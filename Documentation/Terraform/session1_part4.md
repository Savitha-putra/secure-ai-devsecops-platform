Assistant: Below is **Session 1, Part D**, the final part of Session 1. Save it as `terraform/session-1/part-d.md`.

# Session 1 - Part D: Core Commands - Plan, Apply, and Destroy

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** The `02-web` project from Part C

## Learning Objectives

By the end of this part, you will be able to:

- Create, change, replace, and destroy infrastructure
- Read a plan with confidence
- Use a saved plan
- Detect and correct drift
- Handle a failed apply

## Suggested Timing

| Topic | Time |
|---|---|
| Plan, apply, and destroy | 6 min |
| Lab: create and change | 10 min |
| Lab: drift, replace, and destroy | 9 min |
| Recap and quiz | 5 min |

> **Cost:** This lab creates a real EC2 instance and public IPv4 address,
> which may cost money. **Complete the destroy step.**

---

## 1. The Three Core Commands

| Command | Analogy | What it does |
|---|---|---|
| `terraform plan` | Reading the bill | Previews the changes |
| `terraform apply` | Paying the bill | Makes the changes |
| `terraform destroy` | Closing the account | Removes all resources managed by this configuration's state |

### What happens during a plan?

```text
1. Read the state
2. Check the real objects in AWS (refresh)
3. Compare them with your code
4. Show the proposed changes
```

### What happens during an apply?

`terraform apply` creates a new plan, asks for approval, makes the changes in
dependency order, and updates the state. Only the exact word `yes` is accepted.

---

## 2. Reading a Plan

| Symbol | Meaning | Care level |
|---|---|---|
| `+` | Create | Low |
| `~` | Update in place | Medium |
| `-` | Destroy | **High** |
| `-/+` | Destroy, then create | **High** |
| `+/-` | Create the replacement, then destroy the old one | **High** |
| `<=` | Read a data source | Low |

Look for the words **`forces replacement`**. They show which argument causes
the replacement.

> "Update in place" does not always mean no downtime. For example, changing
> an instance type normally stops and starts the server.

### Three questions before typing `yes`

1. Am I in the correct account, region, and folder?
2. Does the summary match what I expected?
3. Is anything being destroyed or replaced?

---

## 3. Hands-on Lab

### Step 1: Prepare

```bash
cd ~/terraform-lab/02-web
export AWS_PROFILE=terraform-lab
aws sts get-caller-identity
```

Remove the extra subnet and association if you added them as homework.

Add this to `outputs.tf`:

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

### Step 2: Save and apply a plan

```bash
terraform plan -out=web.tfplan
terraform show web.tfplan
terraform apply web.tfplan
```

Expected result:

```text
Apply complete! Resources: 9 added, 0 changed, 0 destroyed.
```

**Why was there no `yes` prompt?** You are applying a plan that was already
saved for review. Terraform rejects it if the state has changed since then.

> **Security:** Plan files can contain secrets. Do not commit them to Git.

### Step 3: Test the website

Allow time for Nginx to install after the server starts, then run:

```bash
curl "$(terraform output -raw website_url)"
```

```text
<h1>Hello from Terraform!</h1>
```

If the connection fails at first, wait and try again. You can also open the
URL in a browser, using `http`, not `https`.

### Step 4: Run plan again

```bash
terraform plan
```

```text
No changes. Your infrastructure matches the configuration.
```

This is **idempotency**, just as you saw with Ansible.

### Step 5: Update in place

In `compute.tf`, change the `Name` tag from `lab-web` to `lab-web-server`:

```bash
terraform plan
terraform apply
```

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

The server stays the same. Only its tag changes.

### Step 6: Create and correct drift

Make a change outside Terraform:

```bash
aws ec2 create-tags \
  --region ap-south-1 \
  --resources "$(terraform output -raw instance_id)" \
  --tags Key=Name,Value=changed-by-hand

terraform plan
```

Terraform plans to change the tag back:

```text
~ "Name" = "changed-by-hand" -> "lab-web-server"
```

```bash
terraform apply
```

**The code is the desired state, so Terraform corrects the drift.**

### Step 7: Force a replacement

In `user_data`, change the message to `Hello, version 2!`, then run:

```bash
terraform output instance_id
terraform plan
```

Look for `forces replacement` and this summary:

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

```bash
terraform apply
terraform output instance_id
```

The instance ID is different because this is a **new server**. Its public IP
will normally change too. Any data stored only on the old root disk is lost.

### Step 8: Look at the managed resources

```bash
terraform state list
```

You should see 9 resources and one data source.

### Step 9: Destroy everything

```bash
terraform plan -destroy
terraform destroy
```

Check that the plan contains only lab resources, then type `yes`:

```text
Destroy complete! Resources: 9 destroyed.
```

```bash
terraform state list
```

There should be no output. Your code is still there, so you can build the
same design again with `terraform apply`.

---

## 4. Useful Options

| Command | Purpose |
|---|---|
| `terraform plan -out=file.tfplan` | Save a plan |
| `terraform apply file.tfplan` | Apply that saved plan |
| `terraform apply -replace="aws_instance.web"` | Replace one resource deliberately |
| `terraform plan -refresh-only` | Show drift without planning to correct it |
| `terraform plan -detailed-exitcode` | Return a code for scripts and CI |
| `terraform apply -auto-approve` | Skip the approval question |
| `terraform plan -target=ADDRESS` | Focus on part of the configuration |

- **`-auto-approve`:** use it only where another review or control exists.
- **`-target`:** keep it for unusual recovery situations, because it can
  leave the infrastructure only partly updated.

### Detailed exit codes

| Code | Meaning |
|---|---|
| `0` | Succeeded, with no changes |
| `1` | Error |
| `2` | Succeeded, with changes to make |

---

## 5. What If an Apply Fails?

Terraform **does not automatically roll back**. Suppose the VPC is created,
but the server fails:

```text
VPC     created  ---> kept and saved in the state
Subnet  created  ---> kept and saved in the state
EC2     failed   ---> fix the problem and apply again
```

**What to do:**

1. Read the first error carefully
2. Fix the code, permission, or quota problem
3. Run `terraform plan`
4. Run `terraform apply` again

Do not delete the state file to "start fresh". Terraform would forget the
resources, but they would still exist in AWS.

---

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| `UnauthorizedOperation` | IAM permissions |
| `VpcLimitExceeded` | Unused VPCs or your account quota |
| Website does not open | Wait, use `http`, and check port 80 |
| `Saved plan is stale` | Create a new plan |
| `Error acquiring the state lock` | Another Terraform command may be running |
| Unexpected replacement | Find `forces replacement` in the plan |
| VPC cannot be deleted | Look for resources added to it by hand |

---

## 7. Key Takeaways

- `plan` previews, `apply` changes, and `destroy` removes
- A saved plan lets you apply what was reviewed
- Some changes update a resource, while others replace it
- A later apply can correct drift in managed settings
- A failed apply does not roll back
- Destroy lab resources when you finish

---

## 8. Quick Quiz

1. What does `~` mean?
2. Which words explain why a resource will be replaced?
3. Why does applying a saved plan not ask for approval?
4. Does Terraform undo completed changes after a failure?
5. Does `terraform destroy` delete your `.tf` files?

<details>
<summary>Click to see the answers</summary>

1. Update in place.
2. `forces replacement`.
3. The plan was saved for review before the apply.
4. No.
5. No. It removes the managed infrastructure, not the code.

</details>

## 9. Interview Questions

1. What happens internally when you run `terraform plan`?
2. Why would you save a plan to a file?
3. How does Terraform detect and correct drift?
4. What would you do after a partly failed apply?
5. Why should `-target` not be used routinely?

## 10. Practice Task

1. Apply the project again and record the instance ID
2. Replace the server using `-replace`, and compare the IDs
3. Change `instance_type` to `t3.small`, and run **only** a plan
4. Is that change an update or a replacement? Restore the original value
5. Run `terraform plan -detailed-exitcode`, followed by `echo $?`
6. **Destroy everything when you finish**

---

## Session 1 Checklist

- [ ] I can explain providers, resources, state, and modules
- [ ] I can connect Terraform to AWS
- [ ] I can write resources and data sources
- [ ] I can read a plan before applying it
- [ ] I can update, replace, and destroy resources
- [ ] I have destroyed my lab resources

**Next:** Session 2 - Part A: Variables


## Trainer Tips

- **Ask "update or replace?"** before Steps 5 and 7. Let students commit to an answer before they see the plan.
- **Make drift the highlight.** Show the changed name in the AWS console, then show Terraform correcting it.
- **Use the waiting time well.** While AWS creates or replaces the server, go through the plan symbols or quiz questions.
- **Check cleanup together.** Ask each student to show an empty `terraform state list` before leaving.
- **If you run short of time**, demonstrate Step 7 yourself and assign the options table as reading material.

**Terraform Session 1 is complete.** Reply **"next"** for **Session 2, Part A: Variables**, where students will remove the hardcoded values from this project.

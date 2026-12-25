Assistant: Below is **Session 3, Part A**. Save it as `session-3/part-a.md`.

````markdown
# Session 3 - Part A: AWS Dynamic Inventory

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Sessions 1 and 2, and the EC2 lab

## Learning Objectives

By the end of this part, you will be able to:

- Explain why cloud environments need dynamic inventory
- Give Ansible secure read access to EC2
- Configure the `aws_ec2` inventory plugin
- Group servers automatically using AWS tags
- Run your existing playbooks with a dynamic inventory

## Suggested Timing

| Topic | Time |
|---|---|
| Static vs dynamic | 4 min |
| IAM role, tags, and installation | 9 min |
| Inventory file | 6 min |
| Hands-on lab | 8 min |
| Recap and quiz | 3 min |

---

## 1. Why Dynamic Inventory?

Cloud servers are created, replaced, and deleted often, and their IP addresses
can change. A handwritten list quickly becomes outdated.

> **A dynamic inventory gets the current host list from a source such as AWS
> each time Ansible needs it.**

**Analogy:** A printed phone book versus the live contact list on your phone.

| Feature | Static | Dynamic |
|---|---|---|
| Updated by | You | The source, such as AWS |
| Best for | Small, stable environments | Changing cloud environments |
| Needs cloud access? | No | Yes |
| Grouping | Written by hand | Built from tags and other details |

---

## 2. How It Works

```text
Ansible ---> aws_ec2 plugin ---> AWS EC2 API
                                     |
Hosts and groups <--- instance details
        |
        +---> SSH to the selected instances
```

There are **two separate permissions**:

| Step | Needs |
|---|---|
| Find the instances | AWS IAM permission |
| Log in to the instances | SSH key and network access |

Finding a server does not mean that Ansible can log in to it.

---

## 3. Prepare AWS

### Step 1: Create an IAM policy

In the AWS console, create a policy named `AnsibleInventoryRead`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeRegions"
      ],
      "Resource": "*"
    }
  ]
}
```

### Step 2: Create and attach a role

1. Open **IAM > Roles > Create role**
2. Choose **AWS service**, then **EC2**
3. Attach `AnsibleInventoryRead`
4. Name the role `ansible-control-role`
5. Open **EC2**, select the `control` instance, then choose
   **Actions > Security > Modify IAM role**
6. Select the role and save

> **Security:** The role provides temporary credentials automatically. Do not
> put AWS access keys in playbooks, inventories, or Git.

### Step 3: Tag the instances

| Instance | Name | Project | Role | Environment |
|---|---|---|---|---|
| Control node | `control` | `ansible-lab` | `control` | `dev` |
| Managed node 1 | `web1` | `ansible-lab` | `web` | `dev` |
| Managed node 2 | `web2` | `ansible-lab` | `web` | `dev` |

Tag names and values are **case-sensitive**. Here, `Role` is an AWS tag. It is
not an IAM role or an Ansible role.

---

## 4. Install the Requirements

Run on the **control node**:

```bash
pipx inject ansible-core boto3 botocore
ansible-galaxy collection install amazon.aws
ansible-galaxy collection list amazon.aws
```

| Item | Purpose |
|---|---|
| `boto3` and `botocore` | Python libraries for calling AWS |
| `amazon.aws` | Collection containing the inventory plugin |

`pipx inject` adds the libraries to the same isolated environment as Ansible.

---

## 5. Create the Inventory File

Create `~/ansible-lab/aws_ec2.yml`, using **your own region**:

```yaml
---
plugin: amazon.aws.aws_ec2

regions:
  - ap-south-1

filters:
  tag:Project: ansible-lab
  tag:Role: web
  instance-state-name: running

hostnames:
  - tag:Name

keyed_groups:
  - key: tags.Role
    prefix: ""
    separator: ""
  - key: tags.Environment
    prefix: env

compose:
  ansible_host: private_ip_address
```

> **Important:** The file name must end in `aws_ec2.yml` or `aws_ec2.yaml`.
> For example, `dev.aws_ec2.yml` works, but `aws.yml` does not.

### What does each setting mean?

| Setting | Meaning |
|---|---|
| `plugin` | Inventory plugin to use |
| `regions` | AWS regions to search |
| `filters` | Which instances to include |
| `hostnames` | Which value becomes the inventory name |
| `keyed_groups` | Create groups from instance details |
| `compose` | Create or set host variables |

### How are the groups created?

| Tag | Ansible group |
|---|---|
| `Role=web` | `web` |
| `Environment=dev` | `env_dev` |

Your existing playbooks use `hosts: web`, so they **work without changes**.
`group_vars/web.yml` and `host_vars/web1.yml` also continue to match.

> **Tip:** Keep each `Name` tag unique, because it is used as the host name.

### Why use the private IP?

The control node is in the same VPC. If your control node is outside AWS,
you might use `public_ip_address`, with suitable security group rules.

---

## 6. Hands-on Lab

Run everything on the **control node**.

### Step 1: View the inventory

```bash
cd ~/ansible-lab
ansible-inventory -i aws_ec2.yml --graph
```

Expected structure (the order may differ):

```text
@all:
  |--@ungrouped:
  |--@aws_ec2:
  |  |--web1
  |  |--web2
  |--@web:
  |  |--web1
  |  |--web2
  |--@env_dev:
  |  |--web1
  |  |--web2
```

### Step 2: View one host

```bash
ansible-inventory -i aws_ec2.yml --host web1
```

You will see details such as the instance ID, type, tags, and private IP.
Some Ansible versions may warn that `tags` is a reserved variable name. The
inventory can still work.

### Step 3: Test the connection

```bash
ansible web -i aws_ec2.yml -m ansible.builtin.ping
```

### Step 4: Run an existing playbook

```bash
ansible-playbook -i aws_ec2.yml variables.yml
```

You changed the inventory source, **not the playbook**.

### Step 5: See it update

In the AWS console, change the `Environment` tag of `web2` from `dev` to
`test`. Then run:

```bash
ansible-inventory -i aws_ec2.yml --graph
ansible env_test -i aws_ec2.yml -m ansible.builtin.ping
```

`web2` now appears in `env_test`, without editing any inventory file.
Change the tag back to `dev` when you finish.

### Step 6: Make it the default (optional)

Edit `ansible.cfg`:

```ini
[defaults]
inventory = ./aws_ec2.yml
```

Change only the `inventory` line and keep your other settings. You can then
leave out `-i aws_ec2.yml`.

---

## 7. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Unable to locate credentials` | No IAM role attached | Attach the role to `control` |
| `UnauthorizedOperation` | Missing permission | Check the IAM policy |
| Error about `boto3` | Library is in another Python environment | Run the `pipx inject` command |
| File cannot be parsed | Wrong file name or YAML | Check the `aws_ec2.yml` ending and indentation |
| Empty inventory | Region, tags, or state do not match | Check the filters |
| Host is `UNREACHABLE` | SSH or network problem | Check the key, user, and security group |

For more detail:

```bash
ansible-inventory -i aws_ec2.yml --graph -vvv
```

**Debugging tip:** If the list is empty, temporarily remove the tag filters.
If hosts appear, the problem is in your tags.

---

## 8. Good Practices

- Use IAM roles instead of long-lived access keys
- Grant only the permissions you need
- Agree on a tagging standard with your team
- Filter by project and environment
- Check targets with `--graph` or `--list-hosts` before making changes
- Protect who can change tags, because tags decide which servers are targeted

---

## 9. Key Takeaways

- Dynamic inventory reads the current hosts from AWS
- The `aws_ec2` plugin uses a YAML configuration file
- Tags can create Ansible groups automatically
- IAM permissions find servers, while SSH logs in to them
- Playbooks can stay the same when the inventory source changes

---

## 10. Quick Quiz

1. Why is static inventory difficult to maintain in the cloud?
2. What must the inventory file name end with?
3. Which setting creates groups from tags?
4. Which is safer on EC2: an IAM role or saved access keys?
5. If a host is listed but unreachable, is the IAM policy the likely problem?

<details>
<summary>Click to see the answers</summary>

1. Servers and IP addresses change often.
2. `aws_ec2.yml` or `aws_ec2.yaml`.
3. `keyed_groups`.
4. An IAM role.
5. No. Check SSH and the network, because AWS discovery already worked.

</details>

## 11. Interview Questions

1. What is the difference between static and dynamic inventory?
2. How does the `aws_ec2` plugin authenticate to AWS?
3. What is the difference between `filters` and `keyed_groups`?
4. What is `compose` used for?
5. How would you troubleshoot an empty dynamic inventory?

## 12. Practice Task

1. Add an `Owner` tag to both web servers
2. Create groups from it with the prefix `owner`
3. Create groups from `instance_type` with the prefix `type`
4. Run `uptime` only on servers in `env_dev`
5. Stop `web2`, view the inventory, and explain the result

**Hint:** For task 3, use `key: instance_type`. Start `web2` again before Part B.

---

**Next:** Session 3 - Part B: Creating and Managing Ansible Roles
````

## Trainer Tips

- **Create the IAM policy and role before class.** Some student accounts may not have permission to create them.
- **Make Step 5 the highlight.** Changing a tag and seeing the group update makes the benefit clear.
- **Separate the two access checks:** AWS permission finds the server, and SSH logs in to it. Students often confuse these.
- **Check the region first** if a student sees an empty inventory.
- **If you run short of time**, skip Step 6 and assign the practice task as homework.

Reply **"next"** for **Session 3, Part B: Creating and Managing Ansible Roles**.

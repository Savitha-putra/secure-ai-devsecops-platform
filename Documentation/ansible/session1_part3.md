Assistant: Below is **Session 1, Part C**. Save it as `session-1/part-c.md`.

````markdown
# Session 1 - Part C: Installing and Configuring Ansible Core

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Parts A and B, and an AWS account

## Learning Objectives

By the end of this part, you will be able to:

- Prepare one control node and two managed nodes
- Install Ansible Core
- Set up SSH key authentication
- Create an `ansible.cfg` file and a basic inventory
- Test the connection and fix common errors

## Suggested Timing

| Topic | Time |
|---|---|
| Lab overview and checks | 5 min |
| Install Ansible Core | 5 min |
| Set up SSH keys | 8 min |
| Configure Ansible | 7 min |
| Test, troubleshoot, and recap | 5 min |

> **Trainer note:** Create the EC2 instances before class to fit this timing.

---

## 1. Lab Architecture

```text
 Your laptop
     |
     | SSH
     v
+-----------------+      SSH      +-------------+
|  control node   |-------------->|    web1     |
|  Ansible Core   |               +-------------+
|                 |      SSH      +-------------+
|                 |-------------->|    web2     |
+-----------------+               +-------------+
```

| Instance name | Role | Install Ansible? |
|---|---|---|
| `control` | Control node | Yes |
| `web1` | Managed node | No |
| `web2` | Managed node | No |

---

## 2. Create the EC2 Instances

Launch three instances in the **same VPC**:

| Setting | Value |
|---|---|
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | A small type, such as `t3.micro` |
| Key pair | `ansible-lab.pem` |
| Login user | `ubuntu` |

### Security group rules

**Control node (`control-sg`)**

| Port | Source | Reason |
|---|---|---|
| 22 | Your IP | Log in from your laptop |

**Managed nodes (`managed-sg`)**

| Port | Source | Reason |
|---|---|---|
| 22 | `control-sg` | Ansible connection |
| 22 | Your IP | Initial key setup |
| 80 | Your IP | View the web page in later labs |

> **Security:** Do not open port 22 to `0.0.0.0/0`.

> **Cost:** Running instances, storage, and public IPv4 addresses may cost
> money. Clean up after the training.

Write down these addresses:

| Instance | Public IP | Private IP |
|---|---|---|
| control | | |
| web1 | | |
| web2 | | |

Use **public IPs from your laptop** and **private IPs from the control node**.

---

## 3. Install Ansible Core

### Step 1: Log in to the control node

Run on your **laptop** (Linux, macOS, or WSL):

```bash
chmod 400 ansible-lab.pem
ssh -i ansible-lab.pem ubuntu@<CONTROL_PUBLIC_IP>
```

### Step 2: Install with pipx

Run on the **control node**:

```bash
sudo apt update
sudo apt install -y pipx
pipx install ansible-core
pipx ensurepath
```

Log out and log in again so that the updated `PATH` is loaded.

**Why pipx?** It installs Python applications in their own isolated
environment, away from the system's Python packages.

### Step 3: Verify

```bash
ansible --version
```

Look for these lines (your values may differ):

```text
ansible [core 2.x.x]
  config file = None
  python version = 3.12.x
```

`config file = None` is fine. We will create one soon.

### Other installation methods

| Method | Command | Note |
|---|---|---|
| Ubuntu package | `sudo apt install ansible-core` | Simple, but may be an older version |
| macOS Homebrew | `brew install ansible` | Installs the larger Ansible package |
| pipx, full package | `pipx install --include-deps ansible` | Includes many collections |

Choose **one** method to avoid confusion between versions.

### Commands you now have

| Command | Purpose |
|---|---|
| `ansible` | Run ad-hoc commands |
| `ansible-playbook` | Run playbooks |
| `ansible-inventory` | View the inventory |
| `ansible-doc` | Read module documentation |
| `ansible-config` | View configuration |
| `ansible-galaxy` | Manage roles and collections |
| `ansible-vault` | Encrypt secrets |

---

## 4. Set Up SSH Keys

### How do SSH keys work?

| Item | Analogy | Location |
|---|---|---|
| **Private key** | Your house key; never share it | Control node |
| **Public key** | The lock; safe to share | Managed nodes |

### Step 1: Create a key pair

Run on the **control node**:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key -C "ansible-lab"
```

For this short lab, press Enter for an empty passphrase. In real projects,
protect the key with a passphrase and use `ssh-agent`.

### Step 2: Display the public key

```bash
cat ~/.ssh/ansible_key.pub
```

Copy the complete line that starts with `ssh-ed25519`.

### Step 3: Add it to each managed node

Open a new terminal on your **laptop** and log in to `web1`:

```bash
ssh -i ansible-lab.pem ubuntu@<WEB1_PUBLIC_IP>
```

On **web1**, run this with your copied key:

```bash
echo "PASTE_PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

Repeat for **web2**.

> **Warning:** Use `>>`, not `>`. A single `>` replaces the file and can
> remove your existing access.

### Step 4: Test SSH

Run on the **control node**:

```bash
ssh -i ~/.ssh/ansible_key ubuntu@<WEB1_PRIVATE_IP> hostname
ssh -i ~/.ssh/ansible_key ubuntu@<WEB2_PRIVATE_IP> hostname
```

On the first connection, check the host fingerprint and type `yes`.
You should see each server's hostname without a password prompt.

> **Golden rule:** If normal SSH does not work, Ansible over SSH will not work.

---

## 5. Create the Ansible Project

Run on the **control node**:

```bash
mkdir -p ~/ansible-lab
cd ~/ansible-lab
```

### Step 1: Create the inventory

Create `inventory.ini`, replacing the placeholders with private IPs:

```ini
[web]
web1 ansible_host=<WEB1_PRIVATE_IP>
web2 ansible_host=<WEB2_PRIVATE_IP>
```

### Step 2: Create `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
private_key_file = ~/.ssh/ansible_key
host_key_checking = True
forks = 5

[privilege_escalation]
become = False
become_method = sudo
become_user = root
```

### What does each setting mean?

| Setting | Meaning |
|---|---|
| `inventory` | Where the server list is stored |
| `remote_user` | User for SSH login |
| `private_key_file` | Private key for SSH |
| `host_key_checking` | Verify the identity of servers |
| `forks` | Maximum number of parallel host processes |
| `become` | Whether to use elevated privileges by default |
| `become_method` | How to gain those privileges |
| `become_user` | Which user to become |

We keep `become = False` and request root access only when a task needs it.

### Project structure

```text
ansible-lab/
|-- ansible.cfg
`-- inventory.ini
```

---

## 6. Which Configuration File Does Ansible Use?

Ansible uses the **first** file it finds in this order:

| Priority | Location |
|---|---|
| 1 | File set in the `ANSIBLE_CONFIG` environment variable |
| 2 | `ansible.cfg` in the current directory |
| 3 | `~/.ansible.cfg` |
| 4 | `/etc/ansible/ansible.cfg` |

**It does not merge these files.** For safety, it also ignores an
`ansible.cfg` in a world-writable current directory.

Check your configuration:

```bash
ansible --version
ansible-config dump --only-changed
```

`ansible --version` should now show:

```text
config file = /home/ubuntu/ansible-lab/ansible.cfg
```

---

## 7. Test the Setup

### Step 1: View the inventory

```bash
ansible-inventory --graph
```

```text
@all:
  |--@ungrouped:
  |--@web:
  |  |--web1
  |  |--web2
```

### Step 2: Test the connection

```bash
ansible web -m ansible.builtin.ping
```

The output should include this for each server:

```text
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

You may also see information about the discovered Python interpreter.

### Step 3: Test root access

```bash
ansible web -m ansible.builtin.command -a "whoami"
ansible web -b -m ansible.builtin.command -a "whoami"
```

| Command | Expected user |
|---|---|
| Without `-b` | `ubuntu` |
| With `-b` (become) | `root` |

**Congratulations! Your control node can now manage two servers.**

---

## 8. Read Documentation from the Terminal

```bash
ansible-doc ansible.builtin.copy       # Full documentation
ansible-doc -s ansible.builtin.copy    # Short playbook snippet
ansible-doc -l                         # List available modules
```

Press `q` to leave the documentation screen.

---

## 9. Troubleshooting

| Error | Likely cause | What to check |
|---|---|---|
| `ansible: command not found` | `PATH` not loaded | Run `pipx ensurepath`, then log in again |
| `Permission denied (publickey)` | Wrong user or key | `remote_user`, key path, `authorized_keys` |
| `Connection timed out` | Network problem | IP address, instance state, security group |
| `UNPROTECTED PRIVATE KEY FILE` | Key permissions too open | `chmod 600 ~/.ssh/ansible_key` |
| `Host key verification failed` | Unknown or changed host key | Verify the server before updating `known_hosts` |
| `No hosts matched` | Wrong group or inventory | `ansible-inventory --graph` |
| `Missing sudo password` | User needs a sudo password | Use `-K` or check sudo access |

For more connection details:

```bash
ansible web1 -m ansible.builtin.ping -vvv
```

### Troubleshooting order

```text
Instance running? -> Network open? -> SSH works? -> Inventory correct? -> Python works?
```

---

## 10. Good Practices

- Keep a separate `ansible.cfg` in each project
- Never commit private keys or `.pem` files to Git
- Keep host key checking enabled
- Use root access only when needed
- Use the same Ansible version across your team

Example `.gitignore`:

```text
*.pem
*_key
.vault_pass
```

---

## 11. Key Takeaways

- Install Ansible only on the **control node**
- The private key stays on the control node; public keys go on managed nodes
- `ansible.cfg` stores project settings
- Ansible uses the first configuration file it finds
- Always test normal SSH before troubleshooting Ansible

---

## 12. Quick Quiz

1. On which machine do we install Ansible?
2. Which key is placed on managed nodes?
3. Which has higher priority: `./ansible.cfg` or `~/.ansible.cfg`?
4. What does `-b` do?
5. Which command displays the inventory as a tree?

<details>
<summary>Click to see the answers</summary>

1. The control node.
2. The public key.
3. `./ansible.cfg`.
4. It enables privilege escalation, which uses root by default.
5. `ansible-inventory --graph`.

</details>

## 13. Interview Questions

1. How do you install and verify Ansible Core?
2. What is the search order for `ansible.cfg`?
3. How does Ansible authenticate to Linux servers?
4. What is `become`, and when do you use it?
5. How would you troubleshoot an `UNREACHABLE` error?

## 14. Practice Task

1. Change `forks` to `10` and verify it with `ansible-config dump --only-changed`
2. Run `uptime` on both servers using the `command` module
3. Change `remote_user` to a wrong name, read the error, and then fix it
4. Find an example of the `ansible.builtin.user` module using `ansible-doc`

## 15. Lab Cleanup

**Keep the instances if you are continuing to Part D.** You can stop them
between sessions, but storage charges may still apply. Public IPs may change
after a restart, while private IPs normally stay the same.

After the full training, **terminate** all three instances.

---

**Next:** Session 1 - Part D: Static Inventories and Ad-hoc Commands
````

## Trainer Tips

- **Prepare a backup environment** in case a student has trouble with AWS access.
- **Label your terminals** `laptop`, `control`, and `web1`. Running commands on the wrong machine is a very common beginner mistake.
- **Break it on purpose:** use a wrong username, show the error, and let students find the cause.
- **If you run short of time**, share the other installation methods and `ansible-doc` section as reading material.

Reply **"next"** for **Session 1, Part D: Static Inventories and Ad-hoc Commands**, which completes Session 1.

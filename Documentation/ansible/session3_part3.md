Assistant: Below is **Session 3, Part C**. Save it as `session-3/part-c.md`.

````markdown
# Session 3 - Part C: Ansible Galaxy and Ansible Vault

**Duration:** 30 minutes | **Level:** Beginner | **Prerequisite:** Session 3 - Part B

## Learning Objectives

By the end of this part, you will be able to:

- Find and install community roles and collections
- Manage dependencies with `requirements.yml`
- Encrypt secrets using Ansible Vault
- Use encrypted variables in a playbook
- Prevent secrets from appearing in output

## Suggested Timing

| Topic | Time |
|---|---|
| Ansible Galaxy | 8 min |
| Vault basics | 7 min |
| Hands-on lab | 12 min |
| Recap and quiz | 3 min |

---

# Topic 1: Ansible Galaxy

## 1. What Is Ansible Galaxy?

> **Ansible Galaxy is a public website for sharing Ansible roles and
> collections.** `ansible-galaxy` is the command that installs them.

**Analogy:** Galaxy is like an app store for Ansible content.

Website: <https://galaxy.ansible.com>

| Feature | Role | Collection |
|---|---|---|
| Contains | Tasks, templates, handlers, and more | Modules, plugins, roles, and more |
| Name example | `geerlingguy.git` | `community.general` |
| Install command | `ansible-galaxy role install` | `ansible-galaxy collection install` |

---

## 2. Install Content with `requirements.yml`

List your project's dependencies in one file:

```yaml
---
roles:
  - name: geerlingguy.git

collections:
  - name: community.general
  - name: amazon.aws
```

```bash
ansible-galaxy install -r requirements.yml
```

**Why use this file?** Teammates and CI/CD pipelines can install the same
dependencies with one command.

For real projects, **pin tested versions** by adding a `version` to each
entry. This prevents an unexpected update from changing your automation.

### Check before you trust

Community content can run with root access on your servers. Before using it:

- Read the tasks and documentation
- Check recent updates and open issues
- Check the supported operating systems and Ansible versions
- Test it outside production

---

# Topic 2: Ansible Vault

## 3. Why Do We Need Vault?

```yaml
db_password: MyPassword123    # Never commit this to Git
```

Anyone who can read the repository can read this password. Deleting it later
does not remove it from the Git history.

> **Ansible Vault encrypts sensitive data so that it can be stored more safely.**

**Analogy:** A locked box. People may see the box, but need the key to see inside.

An encrypted file looks like this:

```text
$ANSIBLE_VAULT;1.1;AES256
62313365396662343061393464336163...
```

> **Important:** Vault protects **stored** data. Once decrypted during a run,
> a secret can still leak through output or files on the server.

---

## 4. Vault Commands

| Command | Purpose |
|---|---|
| `ansible-vault create file.yml` | Create an encrypted file |
| `ansible-vault view file.yml` | Read it |
| `ansible-vault edit file.yml` | Edit it |
| `ansible-vault encrypt file.yml` | Encrypt an existing file |
| `ansible-vault decrypt file.yml` | Save it as plain text |
| `ansible-vault rekey file.yml` | Change the vault password |
| `ansible-vault encrypt_string` | Encrypt one value |

Prefer `view` and `edit` over `decrypt`, so you do not leave a plain-text
file behind.

### Providing the vault password

| Method | Best for |
|---|---|
| `--ask-vault-pass` | Manual runs |
| `--vault-password-file <file>` | Automation, with a well-protected file |
| `--vault-id dev@prompt` | Separate passwords for each environment |

---

## 5. Hands-on Lab

Run everything on the **control node**.

### Step 1: Install a collection

Create `requirements.yml` using the example in section 2, then run:

```bash
cd ~/ansible-lab
ansible-galaxy install -r requirements.yml
ansible-galaxy collection list community.general
ansible-galaxy role list
```

### Step 2: Use a community module

Create `timezone.yml`:

```yaml
---
- name: Use a community module
  hosts: web
  become: true

  tasks:
    - name: Set the timezone
      community.general.timezone:
        name: Asia/Kolkata
```

```bash
ansible-playbook timezone.yml
ansible web -a "date"
```

### Step 3: Create an encrypted file

```bash
mkdir -p vars
export EDITOR=nano
ansible-vault create vars/vault.yml
```

Choose a vault password, then enter this **sample** data:

```yaml
---
vault_db_user: appuser
vault_db_password: Training-Only-123
```

Save and exit nano using `Ctrl+O`, `Enter`, and `Ctrl+X`.

### Step 4: Compare the two views

```bash
cat vars/vault.yml
ansible-vault view vars/vault.yml
```

`cat` shows encrypted text. `view` asks for the password and shows the data.

### Step 5: Create `templates/db.conf.j2`

```ini
db_user={{ db_user }}
db_password={{ db_password }}
```

### Step 6: Create `vault-demo.yml`

```yaml
---
- name: Deploy a protected configuration
  hosts: web
  become: true

  vars_files:
    - vars/vault.yml

  vars:
    db_user: "{{ vault_db_user }}"
    db_password: "{{ vault_db_password }}"

  tasks:
    - name: Create the database configuration
      ansible.builtin.template:
        src: db.conf.j2
        dest: /etc/training-db.conf
        owner: root
        group: root
        mode: "0600"
      no_log: true
```

| Protection | Purpose |
|---|---|
| Vault | Protects the secret in your project |
| `no_log: true` | Hides the task's details in the output |
| `mode: "0600"` | Allows only the owner to read and write the file |

The `vault_` prefix shows readers where the real value comes from.

### Step 7: Run it

First, run it without the vault password and read the error:

```bash
ansible-playbook vault-demo.yml
```

Then run it correctly:

```bash
ansible-playbook vault-demo.yml --ask-vault-pass
```

### Step 8: Verify the permissions

```bash
ansible web -b -a "ls -l /etc/training-db.conf"
ansible web -a "cat /etc/training-db.conf"
```

The second command should fail with `Permission denied`, because it runs as
`ubuntu` without `-b`. **This failure is the expected result.**

The deployed file itself is plain text, because the application must read it.
That is why its permissions matter.

---

## 6. Common Mistakes

| Problem | Fix |
|---|---|
| `Attempting to decrypt but no vault secrets found` | Add `--ask-vault-pass` |
| `Decryption failed` | Check the vault password |
| Committing the vault password file | Add it to `.gitignore` |
| Secret appears in output | Use `no_log: true` and avoid `debug` |
| Vault password is lost | There is no recovery option; replace the secrets |
| Secret was committed as plain text | Change the secret immediately |

---

## 7. Good Practices

- Pin tested versions in `requirements.yml`
- Review community code before running it
- Store the vault password in a password manager
- Use different vault passwords for development and production
- Change secrets regularly, and when team members leave

Changing the vault password with `rekey` does **not** change the database
password stored inside the file.

For larger environments, teams often use a service such as AWS Secrets
Manager or HashiCorp Vault. HashiCorp Vault is a different product from
Ansible Vault.

---

## 8. Key Takeaways

- Galaxy provides reusable roles and collections
- `requirements.yml` records project dependencies
- Vault encrypts stored secrets
- `no_log` helps keep secrets out of task output
- Never store the vault password beside the encrypted data in Git

---

## 9. Quick Quiz

1. What is the difference between a role and a collection?
2. Which file lists Galaxy dependencies?
3. Which command safely edits an encrypted file?
4. Does Vault automatically hide secrets in task output?
5. Does `rekey` change the passwords stored inside the file?

<details>
<summary>Click to see the answers</summary>

1. A role packages automation for a purpose. A collection can contain
   modules, plugins, roles, and more.
2. `requirements.yml`.
3. `ansible-vault edit`.
4. No. Use `no_log: true` on sensitive tasks.
5. No. It changes only the vault password.

</details>

## 10. Interview Questions

1. What is Ansible Galaxy?
2. Why should you pin role and collection versions?
3. How does Ansible Vault protect secrets?
4. How would you use Vault in a CI/CD pipeline?
5. What would you do if a password were committed to Git?

## 11. Practice Task

1. Add a `vault_api_key` with a sample value using `ansible-vault edit`
2. Add the key to `db.conf.j2` and deploy it again
3. Change the vault password using `rekey`
4. Encrypt one value using this command, then type the value when asked:

```bash
ansible-vault encrypt_string --ask-vault-pass --stdin-name 'demo_secret'
```

Press `Ctrl+D` twice after typing the value, without pressing Enter first.

---

**Next:** Session 3 - Part D: Ansible vs Terraform and Final Project
````

## Trainer Tips

- **Use only sample passwords**, especially when sharing your screen or recording.
- **Show `cat` and `ansible-vault view` side by side.** The difference makes encryption easy to understand.
- **Let the playbook fail first in Step 7** so students learn to recognise the missing password error.
- **Install the Galaxy content before class** if your training network is slow.
- **If you run short of time**, skip the timezone demo and assign `encrypt_string` as homework.

Reply **"next"** for **Session 3, Part D: Ansible vs Terraform and Final Project**, which completes the module.

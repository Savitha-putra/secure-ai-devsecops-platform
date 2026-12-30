# Ansible Hands-On CLI Lab Guide (Killercoda)

This lab guide walks through **30 essential Ansible commands** across inventory management, ad-hoc administration, module documentation, playbooks, and Ansible Vault.

---

## Step 0: Lab Environment Setup

Run this setup block first on `controlplane` to create a clean inventory file and a local `ansible.cfg` so you do not have to pass `-i /root/hosts` with every command.

```bash
# 1. Create a clean inventory file (using underscores instead of hyphens in group names)
cat << 'EOF' > /root/hosts
[servers]
controlplane
node01

[web]
node01
EOF

# 2. Create a local ansible.cfg file
cat << 'EOF' > /root/ansible.cfg
[defaults]
inventory = /root/hosts
host_key_checking = False
interpreter_python = auto_silent
EOF
```

---

## Part 1: Configuration & Inventory Commands

### 1. Check Ansible Version & Active Config File
Displays the installed Ansible version, Python version, and which `ansible.cfg` file is currently active.
```bash
ansible --version
```

### 2. View Modified Configuration Settings
Shows only the configuration values that differ from Ansible's built-in defaults.
```bash
ansible-config dump --only-changed
```

### 3. Generate a Reference Configuration File
Creates a full template containing all possible Ansible settings (commented out) for reference.
```bash
ansible-config init --disabled > /root/ansible.cfg.reference
```

### 4. List All Hosts in Inventory
Verifies which hosts Ansible detects from your active inventory without connecting to them.
```bash
ansible all --list-hosts
```

### 5. Target Specific Groups & Exclusions
Lists hosts in the `servers` group while excluding `controlplane`.
```bash
ansible 'servers:!controlplane' --list-hosts
```

### 6. Display Inventory as a Visual Tree
Prints a hierarchical ASCII graph of all groups and hosts in your inventory.
```bash
ansible-inventory --graph
```

### 7. Export Inventory in JSON Format
Outputs the full inventory structure and host variables in JSON (useful for debugging dynamic inventories).
```bash
ansible-inventory --list
```

---

## Part 2: Ad-Hoc Commands (System & File Management)

Ad-hoc commands let you run single tasks immediately without writing a YAML playbook.

### 8. Test Connectivity (`ping` module)
Verifies SSH connectivity and Python availability on all managed nodes (returns `pong`).
```bash
ansible all -m ping
```

### 9. Run Basic Linux Commands (`command` module)
Executes a simple binary command on remote nodes (does not process shell variables or pipes).
```bash
ansible servers -m command -a "uptime"
```

### 10. Run Complex Shell Commands (`shell` module)
Executes commands through `/bin/sh`, allowing pipes (`|`), redirects (`>`), and environment variables.
```bash
ansible servers -m shell -a "free -m | grep Mem"
```

### 11. Gather System Facts (`setup` module)
Collects detailed hardware, OS, and network information from target hosts.
```bash
ansible node01 -m setup
```

### 12. Filter Specific System Facts
Retrieves only the OS distribution details from `node01`.
```bash
ansible node01 -m setup -a "filter=ansible_distribution*"
```

### 13. Copy a File to Managed Nodes (`copy` module)
Transfers a file from `controlplane` to `node01` and sets file permissions.
```bash
echo "Welcome to DevOps Lab" > /tmp/welcome.txt
ansible node01 -m copy -a "src=/tmp/welcome.txt dest=/tmp/welcome.txt mode=0644"
```

### 14. Create a Directory (`file` module)
Ensures a directory exists on all servers with specific ownership and permissions.
```bash
ansible servers -m file -a "path=/opt/app_data state=directory mode=0755"
```

### 15. Delete a File or Directory (`file` module)
Removes the `/tmp/welcome.txt` file from `node01` (`state=absent` ensures deletion).
```bash
ansible node01 -m file -a "path=/tmp/welcome.txt state=absent"
```

### 16. Add a Line to a File (`lineinfile` module)
Safely inserts or updates a single line inside a configuration file idempotently.
```bash
ansible node01 -m lineinfile -a "path=/etc/hosts line='127.0.0.1 myapp.local'"
```

### 17. Fetch a File from a Managed Node (`fetch` module)
Downloads a file from `node01` back to `controlplane` (useful for collecting logs or configs).
```bash
ansible node01 -m fetch -a "src=/etc/hostname dest=/tmp/fetched_files/"
```

---

## Part 3: Package, Service & User Management

### 18. Install a Software Package (`apt` / `package` module)
Updates the package cache and installs `tree` on all nodes in the `servers` group.
```bash
ansible servers -m apt -a "name=tree state=present update_cache=yes"
```

### 19. Remove a Software Package
Uninstalls `tree` from `node01`.
```bash
ansible node01 -m apt -a "name=tree state=absent"
```

### 20. Manage System Services (`service` module)
Ensures the `ssh` service is running and enabled at boot on all servers.
```bash
ansible servers -m service -a "name=ssh state=started enabled=yes"
```

### 21. Create a Linux User (`user` module)
Creates a new user named `student1` with a `/bin/bash` shell on `node01`.
```bash
ansible node01 -m user -a "name=student1 shell=/bin/bash state=present"
```

### 22. Remove a Linux User (`user` module)
Deletes the user `student1` and removes their home directory (`remove=yes`).
```bash
ansible node01 -m user -a "name=student1 state=absent remove=yes"
```

---

## Part 4: Built-in Documentation (`ansible-doc`)

### 23. List All Available Modules
Displays a searchable list of every Ansible module installed on the system.
```bash
ansible-doc -l | grep -i docker
```

### 24. Read Module Manual & Examples
Opens the full documentation page for the `copy` module (press `q` to quit).
```bash
ansible-doc copy
```

### 25. Generate a Ready-to-Use YAML Snippet
Prints a clean YAML task template for the `user` module that you can copy into a playbook.
```bash
ansible-doc -s user
```

---

## Part 5: Playbooks & Interactive Console

First, create a sample playbook named `web_setup.yml` to test execution flags:

```bash
cat << 'EOF' > /root/web_setup.yml
---
- name: Configure Web Server
  hosts: web
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Create custom index page
      copy:
        content: "<h1>Deployed by Ansible on {{ inventory_hostname }}</h1>\n"
        dest: /var/www/html/index.html

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
EOF
```

### 26. Validate Playbook YAML Syntax
Checks the playbook for syntax or indentation errors without executing any tasks.
```bash
ansible-playbook web_setup.yml --syntax-check
```

### 27. Perform a Dry Run (`--check` & `--diff`)
Simulates playbook execution and shows what changes *would* be made without modifying the server.
```bash
ansible-playbook web_setup.yml --check --diff
```

### 28. Execute the Playbook
Runs the playbook and applies all tasks to the target hosts.
```bash
ansible-playbook web_setup.yml
```

### 29. Run a Playbook Against a Single Host (`--limit`)
Restricts execution to `node01` even if the playbook targets a larger group.
```bash
ansible-playbook web_setup.yml --limit node01
```

---

## Part 6: Secrets Management & Interactive Shell

### 30. Encrypt Sensitive Data with `ansible-vault`
Creates an AES-256 encrypted YAML file for storing passwords or API keys (prompts you to set a vault password).
```bash
ansible-vault create /root/secrets.yml
```
*(Bonus: Use `ansible-vault view /root/secrets.yml` to read it, or `ansible-vault edit /root/secrets.yml` to modify it.)*

### Bonus: Launch the Interactive REPL (`ansible-console`)
Opens an interactive command prompt where you can type module names directly without repeating `ansible servers -m`.
```bash
ansible-console servers
```
*Inside the console, try typing `ping`, then `uptime`, and type `exit` when finished.*

# Getting Started Guide

A complete step-by-step tutorial for setting up, configuring, and using the `ans_dev_sandbox_role` Ansible role.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [Environment Setup](#environment-setup)
5. [First Playbook](#first-playbook)
6. [Running the Role](#running-the-role)
7. [Verifying Success](#verifying-success)
8. [Working with Vault](#working-with-vault)
9. [Troubleshooting](#troubleshooting)
10. [Next Steps](#next-steps)

---

## Prerequisites

Before using this role, ensure you have:

### Required Software

```bash
# Check Ansible version (2.9+)
ansible --version

# Check Git version
git --version

# Check Python version (3.10+)
python3 --version
```

**Installation Instructions:**

- **macOS (Homebrew):**
  ```bash
  brew install ansible
  brew install git
  brew install python@3.12
  ```

- **Ubuntu/Debian (apt):**
  ```bash
  sudo apt-get install ansible
  sudo apt-get install git
  sudo apt-get install python3.12
  ```

- **RHEL/CentOS (dnf/yum):**
  ```bash
  sudo dnf install ansible
  sudo dnf install git
  sudo dnf install python3.12
  ```

### Verify Installation

```bash
# All commands should return version information
ansible --version
git --version
python3 --version
```

### System Requirements

- **CPU:** 1+ cores
- **Memory:** 512 MB minimum
- **Disk:** 100 MB free space
- **Network:** Internet access for Git cloning

---

## Installation

### Step 1: Clone the Repository

```bash
# Clone the role repository
git clone https://github.com/briankearney/ans_dev_sandbox_role.git

# Navigate into the directory
cd ans_dev_sandbox_role
```

### Step 2: Verify Repository Structure

```bash
# List the directory structure
ls -la

# Expected output:
# defaults/  meta/  tasks/  vars/  
# ACTIVATE_SANDBOX_ENV.bash
# DECRYPT_VAULTED_ITEMS.py
# vault-pw.txt
# README.md
# LICENSE
```

### Step 3: Check Git Status

```bash
# Verify git repository
git status

# Expected: On branch master (or main)
# Your branch is up to date with 'origin/master'
```

---

## Quick Start

### Three-Step Setup

#### Step 1: Activate Sandbox Environment

```bash
# Source the activation script
source ./ACTIVATE_SANDBOX_ENV.bash
```

**What This Does:**
- Deactivates any existing Python virtual environments
- Creates/activates `.venv` virtual environment
- Installs `ansible-dev-tools`
- Configures Ansible environment variables
- Sets up convenience aliases

**Expected Output:**
```
No .venv found — locating a suitable Python (newest < 3.14)...
Creating virtualenv using: /usr/local/bin/python3.12
Collecting pip
...
Successfully installed ansible-dev-tools-...
Setup complete, shell ready
```

**Verification:**
```bash
# Check virtual environment is active (parentheses in prompt)
# (.venv) user@hostname project $

# Verify ansible is available
ansible --version

# Verify alias is set
type avdad  # Should output: avdad is aliased to ...
```

#### Step 2: Create a Simple Playbook

Create a file named `test-playbook.yml`:

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: false
  
  roles:
    - role: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/briankearney/ans_dev_sandbox_role"
        git_repo_version: "main"
```

#### Step 3: Run the Playbook

```bash
# Run the playbook
ansible-playbook test-playbook.yml

# With extra verbosity for detailed output
ansible-playbook -vvv test-playbook.yml
```

---

## Environment Setup

### Understanding ACTIVATE_SANDBOX_ENV.bash

The activation script handles several important tasks:

#### Virtual Environment Management

```bash
# Script automatically:
# 1. Deactivates existing venvs
deactivate 2>/dev/null || true

# 2. Creates .venv if not present
python3 -m venv .venv

# 3. Activates the venv
source .venv/bin/activate
```

#### Ansible Configuration

The script sets these environment variables:

```bash
export ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
export ANSIBLE_CALLBACKS_ENABLED='profile_tasks'
export ANSIBLE_LOG_PATH=./ansible.log
export ANSIBLE_ROLES_PATH=roles
export ANSIBLE_VAULT_PASSWORD_FILE="$PLAYBOOK_PATH/vault-pw.txt"
export ANSIBLE_CALLBACK_RESULT_FORMAT=yaml
```

**Explanations:**

| Variable | Purpose |
|----------|---------|
| `ANSIBLE_DISPLAY_ARGS_TO_STDOUT` | Suppress argument display |
| `ANSIBLE_CALLBACKS_ENABLED` | Enable task timing |
| `ANSIBLE_LOG_PATH` | Write logs to `ansible.log` |
| `ANSIBLE_ROLES_PATH` | Where to find roles |
| `ANSIBLE_VAULT_PASSWORD_FILE` | Vault password location |
| `ANSIBLE_CALLBACK_RESULT_FORMAT` | Output format (YAML) |

#### Python Interpreter Selection

The script intelligently selects the best Python version:

```bash
# 1. Search for Python 3.x interpreters
for p in /usr/bin/python3* /usr/local/bin/python3*; do
    # ... (check versions)
done

# 2. Select newest version < 3.14
# 3. Create venv with that version
# 4. Activate and install packages
```

### Manual Activation

If needed, you can manually activate the environment:

```bash
# Activate virtual environment
source .venv/bin/activate

# Set Ansible environment variables
export ANSIBLE_VAULT_PASSWORD_FILE="./vault-pw.txt"
export ANSIBLE_LOG_PATH="./ansible.log"
export ANSIBLE_ROLES_PATH="roles"
```

---

## First Playbook

### Creating Your First Playbook

Create `my-first-playbook.yml`:

```yaml
---
# Simple playbook demonstrating ans_dev_sandbox_role
- name: My First Playbook
  hosts: localhost
  connection: local
  gather_facts: no  # Optional: Skip fact gathering
  
  vars:
    # Override default variables
    git_repo_url: "https://github.com/ansible/ansible"
    git_repo_version: "devel"
  
  roles:
    # Include the role
    - ans_dev_sandbox_role
```

### Playbook Components Explained

```yaml
- name: My First Playbook
  # Play name (appears in output)
  
  hosts: localhost
  # Target hosts (localhost = local machine)
  
  connection: local
  # Connection type (local = no SSH needed)
  
  gather_facts: no
  # Skip gathering system facts (faster for demos)
  
  vars:
    # Variables specific to this play
    git_repo_url: "https://github.com/ansible/ansible"
    git_repo_version: "devel"
  
  roles:
    # Include roles with optional variables
    - ans_dev_sandbox_role
```

### Running Your Playbook

```bash
# Basic execution
ansible-playbook my-first-playbook.yml

# With verbose output (shows more details)
ansible-playbook -v my-first-playbook.yml

# With very verbose output (shows all details)
ansible-playbook -vv my-first-playbook.yml

# With maximum verbosity (includes module debugging)
ansible-playbook -vvv my-first-playbook.yml

# With syntax check (dry-run, no execution)
ansible-playbook --syntax-check my-first-playbook.yml

# With diff output (shows what changed)
ansible-playbook --diff my-first-playbook.yml
```

---

## Running the Role

### Basic Role Execution

```bash
# Create a minimal playbook
cat > basic-playbook.yml << 'EOF'
---
- hosts: localhost
  connection: local
  gather_facts: no
  roles:
    - ans_dev_sandbox_role
EOF

# Run it
ansible-playbook basic-playbook.yml
```

### With Custom Variables

```bash
# Create playbook with custom Git repository
cat > custom-repo-playbook.yml << 'EOF'
---
- hosts: localhost
  connection: local
  gather_facts: no
  roles:
    - role: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/openstack/ansible"
        git_repo_version: "stable/zed"
EOF

# Run it
ansible-playbook custom-repo-playbook.yml
```

### Override Variables at Runtime

```bash
# Override with extra variables (-e flag)
ansible-playbook test-playbook.yml \
  -e "git_repo_url=https://github.com/torvalds/linux" \
  -e "git_repo_version=master"

# Or in compact JSON format
ansible-playbook test-playbook.yml \
  -e '{"git_repo_url":"https://github.com/kubernetes/kubernetes","git_repo_version":"release-1.28"}'
```

### Selective Task Execution

```bash
# Only run tasks tagged with "clone"
ansible-playbook test-playbook.yml --tags clone

# Skip specific tasks
ansible-playbook test-playbook.yml --skip-tags debug

# List available tags
ansible-playbook test-playbook.yml --list-tags
```

---

## Verifying Success

### Check Output

After running the playbook, you should see output like:

```
PLAY [Demo Playbook] ***********************************

TASK [Include Clone Task] ******************************
included: /path/to/role/tasks/git_clone.yml for localhost

TASK [Create Temporary Directory] **********************
changed: [localhost]

TASK [Clone GitHub Repository] *************************
changed: [localhost]

TASK [List Cloned Files] *******************************
ok: [localhost]

TASK [Display Files Found in Repository] **************
ok: [localhost] => {
    "msg": "Repository cloned successfully to: /tmp/xyz_ansible_sandbox\nTotal files found: 42\nFile list:\n- path: /tmp/xyz_ansible_sandbox/.gitignore\n  ...
}

PLAY RECAP [all] ***************************************
localhost: ok=5 changed=2 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

### Check Temporary Directory

```bash
# List recently created temporary directories
ls -lt /tmp | grep ansible_sandbox | head -5

# Check files in temporary directory
ls -la /tmp/xxxxx_ansible_sandbox

# View file count
find /tmp/xxxxx_ansible_sandbox -type f | wc -l
```

### Check Ansible Log

```bash
# View the Ansible execution log
cat ansible.log

# Follow the log in real-time during execution
tail -f ansible.log
```

### Verify Variables Were Used

```bash
# Check the role defaults
cat defaults/main.yml | grep git_repo

# Run with debug output to see variable resolution
ansible-playbook test-playbook.yml -v
```

---

## Working with Vault

### Understanding Vault

Ansible Vault encrypts sensitive data in YAML files:

```yaml
# Encrypted variable (vault-protected)
ans_dev_sandbox_role_some_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  39623765303836663961306533383933386432353630653465663063643738636562
  ...
```

### Decrypting Vault Items

#### Using the Provided Utility

```bash
# Decrypt and display
python DECRYPT_VAULTED_ITEMS.py \
  -f defaults/main.yml \
  -i ans_dev_sandbox_role_some_password

# With color output
python DECRYPT_VAULTED_ITEMS.py \
  -f defaults/main.yml \
  -i ans_dev_sandbox_role_some_password \
  --color

# Using the convenience alias
avdad -f defaults/main.yml -i ans_dev_sandbox_role_some_password --color
```

### Creating New Vault Variables

```bash
# Create a vault-encrypted string
ansible-vault encrypt_string --vault-password-file vault-pw.txt 'my_secret_value' --name 'my_secret_var'

# This outputs:
# my_secret_var: !vault |
#   $ANSIBLE_VAULT;1.1;AES256
#   ...

# Add to defaults/main.yml
```

### Vault File Operations

```bash
# Edit encrypted file (re-encrypts on save)
ansible-vault edit --vault-password-file vault-pw.txt defaults/main.yml

# View encrypted file
ansible-vault view --vault-password-file vault-pw.txt defaults/main.yml

# Encrypt existing file
ansible-vault encrypt --vault-password-file vault-pw.txt sensitive-file.yml

# Decrypt file (warning: removes encryption)
ansible-vault decrypt --vault-password-file vault-pw.txt sensitive-file.yml
```

### Vault in Playbooks

```yaml
# Reference vault variables in playbooks
- name: Use Vault Variables
  hosts: localhost
  connection: local
  vars_files:
    - defaults/main.yml
  
  tasks:
    - name: Display Secret
      debug:
        msg: "Username: {{ ans_dev_sandbox_role_some_username }}"
      # Password automatically decrypted if vault password file set
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: Module Not Found

**Error:**
```
ERROR! Couldn't find module with name ansible.builtin.tempfile
```

**Solution:**
```bash
# Update Ansible
pip install --upgrade ansible

# Verify modules available
ansible-doc tempfile

# Check Ansible version
ansible --version
```

#### Issue: Git Clone Fails

**Error:**
```
FAILED - PLAY RECAP - failed: [localhost]
```

**Solutions:**
```bash
# Check Git connectivity
git clone https://github.com/briankearney/ans_dev_sandbox_role

# Verify Git is installed
git --version

# Check network connectivity
ping github.com

# Run with verbose output
ansible-playbook test-playbook.yml -vvv
```

#### Issue: Vault Password Not Found

**Error:**
```
ERROR! Vault password file not found at /path/to/vault-pw.txt
```

**Solutions:**
```bash
# Verify vault-pw.txt exists
ls -la vault-pw.txt

# Check ANSIBLE_VAULT_PASSWORD_FILE is set
echo $ANSIBLE_VAULT_PASSWORD_FILE

# Re-activate environment
source ./ACTIVATE_SANDBOX_ENV.bash

# Or specify vault password manually
ansible-playbook test-playbook.yml --vault-password-file vault-pw.txt
```

#### Issue: Python Virtual Environment Not Activating

**Error:**
```
command not found: python
```

**Solutions:**
```bash
# Check if activated (should show (.venv) in prompt)
which python

# Manually activate
source .venv/bin/activate

# Create new venv
python3 -m venv .venv
source .venv/bin/activate

# Or re-run activation script
source ./ACTIVATE_SANDBOX_ENV.bash
```

#### Issue: Permission Denied on Bash Script

**Error:**
```
bash: ./ACTIVATE_SANDBOX_ENV.bash: Permission denied
```

**Solution:**
```bash
# Make script executable
chmod +x ACTIVATE_SANDBOX_ENV.bash

# Then run it
source ./ACTIVATE_SANDBOX_ENV.bash
```

#### Issue: Temporary Directory Not Created

**Error:**
```
FAILED - The temp directory did not exist
```

**Solutions:**
```bash
# Check /tmp is writable
touch /tmp/test-write && rm /tmp/test-write

# Check disk space
df -h /tmp

# Check permissions
ls -ld /tmp

# Run with specific temp directory
ANSIBLE_TMP_DIR=/var/tmp ansible-playbook test-playbook.yml
```

#### Issue: Module Import Failed

**Error:**
```
ERROR! We were unable to read the SSH key file, or it does not exist
```

**Solution:**
```bash
# For local execution, ensure connection: local
# In playbook:
- hosts: localhost
  connection: local
```

### Getting More Help

```bash
# Check Ansible logs
cat ansible.log

# Run with maximum verbosity
ansible-playbook -vvvv test-playbook.yml

# Check specific module documentation
ansible-doc git
ansible-doc tempfile
ansible-doc find

# List available modules
ansible-doc -l

# Get help on command-line
ansible-playbook --help
```

---

## Next Steps

After successfully running the role:

### 1. **Explore Advanced Features**
   - See **[Advanced Usage](Advanced-Usage.md)** for customization
   - Learn about adding new tasks
   - Understand variable precedence

### 2. **Extend the Role**
   - Create custom task files
   - Add new variables
   - Integrate with other roles

### 3. **Study the Architecture**
   - Review **[Architecture](Architecture.md)** for design patterns
   - Understand **[Flowcharts](Flowcharts.md)** for execution flows
   - Study **[Sequence Diagrams](Sequence-Diagrams.md)** for interactions

### 4. **Reference File Details**
   - Check **[File Reference](File-Reference.md)** for detailed file documentation
   - Understand each file's purpose and functionality

### 5. **Real-World Usage**
   - Adapt the role for your specific needs
   - Combine with other Ansible roles
   - Create complex playbooks

### 6. **Share Your Knowledge**
   - Contribute improvements
   - Report issues on GitHub
   - Create documentation

---

## Quick Reference

### Essential Commands

```bash
# Activate environment
source ./ACTIVATE_SANDBOX_ENV.bash

# Create playbook
cat > playbook.yml << 'EOF'
---
- hosts: localhost
  connection: local
  roles:
    - ans_dev_sandbox_role
EOF

# Run playbook
ansible-playbook playbook.yml

# Run with verbosity
ansible-playbook -vvv playbook.yml

# Override variables
ansible-playbook playbook.yml -e '{"git_repo_url":"https://..."}'

# Check syntax
ansible-playbook --syntax-check playbook.yml

# List tags
ansible-playbook --list-tags playbook.yml

# Run specific tags
ansible-playbook --tags clone playbook.yml

# Decrypt vault
avdad -f defaults/main.yml -i ans_dev_sandbox_role_some_password --color
```

---

## Related Documentation

- **[Architecture](Architecture.md)** - Core design and patterns
- **[File Reference](File-Reference.md)** - Detailed file summaries
- **[Flowcharts](Flowcharts.md)** - Visual execution flows
- **[Sequence Diagrams](Sequence-Diagrams.md)** - Task interactions
- **[Advanced Usage](Advanced-Usage.md)** - Customization guide

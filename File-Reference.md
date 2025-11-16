# File Reference Guide

A comprehensive summary of each file and directory in the `ans_dev_sandbox_role` repository with detailed descriptions of their functionality and purpose.

---

## Directory Structure Overview

```
ans_dev_sandbox_role/
├── defaults/                    # Default role variables
├── vars/                        # Internal role variables
├── tasks/                       # Role task definitions
├── meta/                        # Galaxy metadata
├── .github/                     # GitHub integration
├── ACTIVATE_SANDBOX_ENV.bash    # Environment setup script
├── DECRYPT_VAULTED_ITEMS.py    # Vault decryption utility
├── vault-pw.txt                 # Vault password (demo)
├── README.md                    # Project overview
└── LICENSE                      # MIT license
```

---

## Core Role Files

### `tasks/main.yml`

**Purpose:** Entry point for the Ansible role. Contains the main task that orchestrates the role's workflow.

**Functionality:**
- Uses `ansible.builtin.include_tasks` to include external task files
- Loads `tasks/git_clone.yml` for the primary workflow
- Provides the foundation for task composition and modularity

**Key Content:**
```yaml
- name: Include Clone Task
  ansible.builtin.include_tasks:
    file: git_clone.yml
```

**When Used:**
- Executed automatically when the role is included in a playbook
- Acts as the dispatcher for all role operations

**Extension Points:**
- Add new `include_tasks` directives to chain additional workflows
- Tag sections for selective execution

---

### `tasks/git_clone.yml`

**Purpose:** Implements the core Git cloning functionality with file enumeration and result reporting.

**Functionality:**

#### Task 1: Create Temporary Directory
- Uses `ansible.builtin.tempfile` module
- Creates isolated temporary directory for cloning
- Suffix: `_ansible_sandbox` for easy identification
- Registers result in `temp_dir_results` variable

**Key Concepts:**
- Isolation: Each execution gets a fresh temporary space
- Cleanup: Temporary files persist until manual deletion
- Path: Registered as `{{ temp_dir_results.path }}`

#### Task 2: Clone GitHub Repository
- Uses `ansible.builtin.git` module
- Performs HTTPS-based Git clone (no authentication prompts)
- Environment variables prevent interactive input:
  - `GIT_TERMINAL_PROMPT=false`
  - `GIT_ASKPASS=/bin/true`
- Variables Used:
  - `git_repo_url` - Repository URL
  - `git_repo_version` - Branch/tag/commit
- Registers result in `git_clone_results` variable
- Error Control:
  - `failed_when: git_clone_results.failed`
  - `changed_when: git_clone_results.changed`

**Example Variables:**
```yaml
git_repo_url: "https://github.com/briankearney/ans_dev_sandbox_role"
git_repo_version: "main"
```

#### Task 3: Find All Files
- Uses `ansible.builtin.find` module
- Recursively discovers all files in cloned repository
- Conditional Execution:
  - Only runs if clone was successful: `when: not git_clone_results.failed`
- Registers result in `find_results` variable
- Output: Array of file objects with metadata

#### Task 4: Display Results
- Two conditional debug tasks:
  1. **Display Files Found** - When files exist
     - Shows repository path
     - Shows total file count
     - Displays complete file list in YAML format
  2. **Display Empty Message** - When no files found

**Use Cases:**
- Verify Git operations
- Demonstrate Ansible module interactions
- Educational reference for role patterns

---

### `defaults/main.yml`

**Purpose:** Default variables with the lowest precedence in Ansible. Safe for users to override.

**Functionality & Variables:**

#### Simple Variables
```yaml
ans_dev_sandbox_role_some_username: "{{ some_username | default('UserName') }}"
ans_dev_sandbox_role_some_variable: "{{ some_variable | default('foo') }}"
```
- Uses template filters for sensible defaults
- Allows override via same-named variables

#### Git Configuration
```yaml
git_repo_url: "https://github.com/briankearney/ans_dev_sandbox_role"
git_repo_version: "main"
```
- Repository URL used by git_clone task
- Branch/tag to checkout
- Users can override in playbooks

#### Vault-Encrypted Password
```yaml
ans_dev_sandbox_role_some_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted content...]
```
- Demonstrates Ansible Vault usage
- Encrypted with vault password file
- Can be decrypted with `DECRYPT_VAULTED_ITEMS.py` utility

**Variable Precedence:**
- Lowest priority (easily overridden)
- Overridable by: inventory vars, group vars, host vars, playbook vars, extra vars

**Extension:**
- Add new user-configurable variables here
- Maintain naming convention: `ans_dev_sandbox_role_*`

---

### `vars/main.yml`

**Purpose:** Role-specific variables with higher precedence than defaults. Used for internal role configuration.

**Functionality:**
- Currently empty (reserved for future internal variables)
- Higher precedence than defaults (not easily overridden by users)
- Not intended for user configuration

**When to Use:**
- Internal role constants
- Variables that should not be overridden
- Fixed mappings or role-specific configuration

**Note:** This role prefers placing variables in `defaults/main.yml` for user flexibility.

---

### `meta/main.yml`

**Purpose:** Galaxy metadata for Ansible role publication and configuration.

**Functionality:**

#### Galaxy Information
```yaml
galaxy_info:
  author: "Brian Kearney"
  description: "Ansible role providing a development sandbox..."
  role_name: ans_dev_sandbox_role
  namespace: mcindi
  company: "McIndi Solutions"
  license: "MIT"
```

#### Platform Support
```yaml
platforms:
  - name: EL              # Red Hat, CentOS
  - name: Fedora
  - name: Ubuntu
  - name: Debian
  - name: GenericLinux
```
- Specifies supported OS families
- Multiple versions per platform

#### Requirements
```yaml
min_ansible_version: "2.9"
dependencies: []
```
- Minimum Ansible version: 2.9+
- No role dependencies

#### Tags
```yaml
tags:
  - ansible
  - sandbox
  - development
  - ci
  - demo
```
- Keywords for Galaxy search
- Help users discover the role

**Used For:**
- Galaxy publication and discovery
- Dependency management
- Version compatibility checking

---

## Documentation Files

### Per-Directory README Files

Each major directory contains a `README.md` explaining its purpose:

#### `defaults/README.md`
- Explains default variable organization
- Documents vault security practices
- Provides override examples

#### `vars/README.md`
- Explains variable precedence
- Guidance for when to use vars vs defaults
- Best practices for contributors

#### `tasks/README.md`
- Describes task flow and structure
- Explains how to extend tasks
- Documents variable usage
- Shows tag usage examples

#### `meta/README.md`
- Explains Galaxy metadata purpose
- Documents platform support
- Shows how to update metadata

**Overall Documentation:**
- Organized within each directory
- Provides context-specific guidance
- Helps new contributors understand the structure

---

## Helper Scripts

### `ACTIVATE_SANDBOX_ENV.bash`

**Purpose:** Environment initialization script for development sandbox setup.

**Functionality:**

1. **Deactivate Existing Environments**
   - Removes any active Python virtual environments
   - Prevents conflicts

2. **Determine Script Location**
   - Resolves symlinks
   - Sets `PLAYBOOK_PATH` environment variable

3. **Configure Ansible Environment Variables**
   ```bash
   ANSIBLE_ROLES_PATH=roles
   ANSIBLE_VAULT_PASSWORD_FILE=$PLAYBOOK_PATH/vault-pw.txt
   ANSIBLE_LOG_PATH=./ansible.log
   ANSIBLE_DISPLAY_ARGS_TO_STDOUT=false
   ANSIBLE_CALLBACKS_ENABLED='profile_tasks'
   ... (and more)
   ```

4. **Virtual Environment Management**
   - Checks for existing `.venv` directory
   - If exists: activates it
   - If missing: creates new venv

5. **Python Selection**
   - Searches for Python 3.x interpreters
   - Selects best (newest version < 3.14)
   - Creates venv with selected Python

6. **Dependencies Installation**
   ```bash
   pip install --upgrade pip
   pip install ansible-dev-tools
   ```

7. **Convenience Alias**
   ```bash
   alias avdad='python "$PLAYBOOK_PATH/DECRYPT_VAULTED_ITEMS.py"'
   ```

**Usage:**
```bash
source ./ACTIVATE_SANDBOX_ENV.bash
```

**Output:**
- Activated virtual environment
- Ready Ansible environment
- `avdad` alias for vault operations

**Key Features:**
- Portable Python selection logic
- Automatic venv creation
- Configures complete Ansible environment
- Idempotent (safe to run multiple times)

---

### `DECRYPT_VAULTED_ITEMS.py`

**Purpose:** Utility script for decrypting and inspecting Ansible vault-encrypted variables.

**Functionality:**

#### Command-Line Interface
```
Usage: python DECRYPT_VAULTED_ITEMS.py -f FILE -i ID [--color] [--decode]
```

**Arguments:**
- `-f, --file` (required): YAML file containing vaulted items
- `-i, --id` (required): Vault ID to decrypt
- `-c, --color` (optional): Colorize output with Pygments
- `-d, --decode` (optional): Attempt base64 decoding

#### Decryption Process

1. **Parse Arguments**
   - Extract file path, vault ID, and options

2. **Extract Vault Content**
   - Search for vault marker: `<id>: !vault |`
   - Collect indented vault block
   - Handle multi-line vault content

3. **Decrypt with ansible-vault**
   - Calls `ansible-vault decrypt` via subprocess
   - Uses vault password file from environment
   - Captures stdout and stderr

4. **Optional Base64 Decoding**
   - Attempts to decode output as base64
   - Tracks decoding status (true/false)
   - Falls back to raw output if decode fails

5. **Format Output**
   - Creates result dictionary with metadata:
     ```python
     {
       "decrypted_vault": {
         "decoded": bool,
         "encoding": str,
         "error": str,
         "file": str,
         "id": str,
         "output": str
       }
     }
     ```

6. **Optional Syntax Highlighting**
   - Uses Pygments for YAML highlighting
   - Terminal256Formatter for color output
   - Plain YAML output if no color flag

**Example Usage:**
```bash
# Decrypt without color
python DECRYPT_VAULTED_ITEMS.py -f defaults/main.yml -i ans_dev_sandbox_role_some_password

# Decrypt with color and base64 decoding
python DECRYPT_VAULTED_ITEMS.py -f defaults/main.yml -i ans_dev_sandbox_role_some_password --color --decode

# Using convenience alias
avdad -f defaults/main.yml -i ans_dev_sandbox_role_some_password --color
```

**Dependencies:**
- Python 3.10+
- `yaml` module
- `argparse` (standard)
- `subprocess` (standard)
- `pygments` (for color output)
- `base64` (standard, for decoding)

**Use Cases:**
- Inspect vault-encrypted passwords
- Verify vault encryption
- Debug vault issues
- Educational reference for Python/Ansible integration

---

## Configuration Files

### `vault-pw.txt`

**Purpose:** Vault password file (demonstration purposes only).

**Content:**
- Single line containing the vault password
- Used by Ansible to decrypt vault-encrypted items

**Security Note:**
- **DO NOT** commit vault passwords to version control in production
- This file is for demonstration purposes only
- In production, use more secure password management:
  - Environment variables
  - Vault systems (HashiCorp Vault, AWS Secrets Manager)
  - `.gitignore` to prevent accidental commits

**Usage:**
- Referenced by `ACTIVATE_SANDBOX_ENV.bash`
- Set via `ANSIBLE_VAULT_PASSWORD_FILE` environment variable
- Used by `DECRYPT_VAULTED_ITEMS.py` when decrypting

---

### `.gitignore`

**Purpose:** Specifies files to exclude from Git version control.

**Typically Excludes:**
- Virtual environments (`.venv/`, `venv/`)
- Python cache files (`__pycache__/`, `*.pyc`)
- IDE configuration (`.vscode/`, `.idea/`)
- OS-specific files (`.DS_Store`)
- Temporary files (`ansible.log`, `.tmp/`)
- Sensitive files (vault passwords, actual secrets)

**Purpose:** Protects sensitive data and reduces repo clutter

---

## Root Project Files

### `README.md`

**Purpose:** Main project documentation and quick start guide.

**Content Sections:**
1. **Overview** - Role purpose and key concepts
2. **Usage** - How to use the role in playbooks
3. **Variables** - Description of available variables
4. **Repository Structure** - Directory layout overview
5. **Prerequisites** - Software requirements
6. **Quick Start** - Three-step setup instructions
7. **Contributing** - Contribution guidelines
8. **License** - MIT license reference

**Key Information:**
- Role name and author
- Minimum Ansible version (2.9+)
- Python version requirement (3.10+)
- Link references to directory-specific READMEs

---

### `LICENSE`

**Purpose:** MIT License text for the repository.

**Content:**
- Full MIT license grant
- Permissions, conditions, limitations
- Copyright notice with author name

**Significance:**
- Publicly available code
- Permissive open-source license
- Allows use, modification, distribution with attribution

---

### `.github/` Directory

#### `.github/.copilot-instructions.md`

**Purpose:** Instructions for GitHub Copilot integration (if enabled).

**Content:**
- Guidelines for AI-assisted code generation
- Coding standards and patterns
- References to documentation

**Usage:**
- Guides Copilot suggestions
- Maintains consistency with role patterns
- Helps generate code aligned with project standards

---

## File Statistics Summary

| File/Directory | Type | Purpose |
|---|---|---|
| `defaults/main.yml` | YAML | Default variables |
| `vars/main.yml` | YAML | Internal role variables |
| `tasks/main.yml` | YAML | Main task orchestration |
| `tasks/git_clone.yml` | YAML | Git operations |
| `meta/main.yml` | YAML | Galaxy metadata |
| `ACTIVATE_SANDBOX_ENV.bash` | Bash | Environment setup |
| `DECRYPT_VAULTED_ITEMS.py` | Python | Vault decryption |
| `vault-pw.txt` | Text | Vault password demo |
| `README.md` | Markdown | Project overview |
| `LICENSE` | Text | MIT license |
| `defaults/README.md` | Markdown | Defaults documentation |
| `vars/README.md` | Markdown | Vars documentation |
| `tasks/README.md` | Markdown | Tasks documentation |
| `meta/README.md` | Markdown | Meta documentation |

---

## File Dependencies

```
tasks/main.yml
    ↓ includes
tasks/git_clone.yml
    ↓ uses variables from
defaults/main.yml (and vars/main.yml)
    ↓ encrypted variables
vault-pw.txt
    ↓ used by
DECRYPT_VAULTED_ITEMS.py
```

---

## Extension Points

Each file provides extension opportunities:

| File | Extension Points |
|---|---|
| `tasks/main.yml` | Add new `include_tasks` directives |
| `defaults/main.yml` | Add new default variables |
| `vars/main.yml` | Add internal constants/mappings |
| `meta/main.yml` | Update metadata for Galaxy |
| `ACTIVATE_SANDBOX_ENV.bash` | Add custom environment setup |

---

## Related Documentation

- **[Architecture](Architecture.md)** - Role design and patterns
- **[Flowcharts](Flowcharts.md)** - Visual execution flows
- **[Sequence Diagrams](Sequence-Diagrams.md)** - Task interactions
- **[Getting Started](Getting-Started.md)** - Setup and usage
- **[Advanced Usage](Advanced-Usage.md)** - Customization guide

# Core Architecture

## Overview

**ans_dev_sandbox_role** is an Ansible role that demonstrates best practices for role development, organization, and maintenance. It serves as both an educational resource and a practical example of professional-grade Ansible infrastructure-as-code patterns.

### Purpose

This role illustrates:
- **Standard Ansible Role Structure**: Following Ansible conventions with organized directories for tasks, variables, defaults, and metadata
- **Git Version Control Integration**: Secure repository cloning within Ansible tasks
- **Secure Secrets Management**: Vault-encrypted variables with decryption utilities
- **Development Environment Setup**: Reproducible sandboxed execution environment
- **Modular Task Design**: Clean separation of concerns with included task files

### Target Audience

- **Beginners**: Learning Ansible role best practices and patterns
- **Learners**: Understanding infrastructure-as-code and automation workflows
- **Portfolio Reviewers**: Assessing technical proficiency in Ansible
- **Professionals**: Exploring advanced automation and organization patterns

---

## Role Structure

```
ans_dev_sandbox_role/
├── defaults/              # Default variables (lowest precedence)
│   ├── README.md          # Documentation for defaults
│   └── main.yml           # Default variable definitions
├── vars/                  # Role-specific variables (higher precedence)
│   ├── README.md          # Documentation for vars
│   └── main.yml           # Internal role variables
├── tasks/                 # Task definitions
│   ├── README.md          # Documentation for tasks
│   ├── main.yml           # Main task entry point
│   └── git_clone.yml      # Git cloning task suite
├── meta/                  # Galaxy metadata
│   ├── README.md          # Documentation for metadata
│   └── main.yml           # Galaxy role information
├── .github/               # GitHub-specific files
│   └── .copilot-instructions.md  # GitHub Copilot instructions
├── ACTIVATE_SANDBOX_ENV.bash     # Virtual environment setup script
├── DECRYPT_VAULTED_ITEMS.py      # Vault item decryption utility
├── vault-pw.txt           # Vault password (for demo purposes)
├── README.md              # Project overview
└── LICENSE                # MIT license file
```

---

## Ansible Role Hierarchy & Variable Precedence

Variables in Ansible follow a strict precedence order (lowest to highest):

```
1. defaults/main.yml       ← Lowest (easily overridable)
2. vars/main.yml           ← Higher (role-internal)
3. host variables          ↑
4. group variables         |
5. playbook vars           |
6. extra vars (-e flag)    ← Highest (command-line)
```

**In this role:**
- `defaults/main.yml` provides user-configurable values (git repo URL, branch, etc.)
- `vars/main.yml` reserves space for internal role constants
- Users override via playbook variables or extra vars as needed

---

## Core Architecture Concepts

### 1. **Modular Task Design**

Tasks are organized into separate files:

- **`tasks/main.yml`** - Entry point that includes other task files
- **`tasks/git_clone.yml`** - Specific task suite for Git operations

This pattern allows:
- Easy task reuse and inclusion
- Clear separation of concerns
- Selective task execution via tags

### 2. **Variable Organization**

**Default Variables** (`defaults/main.yml`):
- Safe for users to override in playbooks or inventories
- Examples: Git repository URL, branch, and demo variables
- Includes vault-encrypted secrets for demonstration

**Role Variables** (`vars/main.yml`):
- Higher precedence than defaults
- Used for role-internal configuration
- Not typically overridden by users

### 3. **Secure Secrets Management**

The role demonstrates Ansible Vault usage:

```yaml
# In defaults/main.yml
ans_dev_sandbox_role_some_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  [encrypted content here]
```

**Utilities provided:**
- `DECRYPT_VAULTED_ITEMS.py` - Script to decrypt and inspect vault items
- `ACTIVATE_SANDBOX_ENV.bash` - Sets up environment with vault password file

### 4. **Environment Configuration**

The `ACTIVATE_SANDBOX_ENV.bash` script:

- Deactivates any existing virtual environments
- Locates suitable Python 3 interpreter (< 3.14)
- Creates/activates Python virtual environment
- Installs `ansible-dev-tools` package
- Configures Ansible environment variables
- Sets up convenient aliases (e.g., `avdad` for vault decryption)

---

## Key Components

### Task Flow: Git Clone

The primary workflow executed by this role:

```
1. Create Temporary Directory
   ↓ (Register: temp_dir_results)
2. Clone Git Repository (HTTPS)
   ↓ (Register: git_clone_results)
3. Find All Files in Cloned Directory
   ↓ (Register: find_results)
4. Display Results or Empty Message
```

**Key Features:**
- Uses temporary directories for isolation
- Supports HTTPS cloning without interactive prompts
- Handles both successful and failed scenarios
- Recursively discovers cloned repository contents
- Provides detailed output of found files

### Variable Interaction

```
Input Variables:
├── git_repo_url       → Repository HTTPS URL
└── git_repo_version   → Branch/tag/commit to checkout

Registered Variables (task outputs):
├── temp_dir_results   → Temporary directory path
├── git_clone_results  → Git clone operation status
└── find_results       → List of cloned files
```

---

## Galaxy Metadata

The role is configured for publication to Ansible Galaxy:

```yaml
galaxy_info:
  author: "Brian Kearney"
  namespace: "mcindi"
  company: "McIndi Solutions"
  license: "MIT"
  min_ansible_version: "2.9"
  platforms:
    - name: EL (Red Hat, CentOS)
    - name: Fedora
    - name: Ubuntu
    - name: Debian
    - name: GenericLinux
  tags:
    - ansible
    - sandbox
    - development
    - ci
    - demo
```

**Supported Platforms:** Linux distributions including RHEL, Fedora, Ubuntu, Debian, and generic Linux

---

## Design Patterns

### Pattern 1: Include Pattern

The role uses `ansible.builtin.include_tasks` to compose tasks:

```yaml
# tasks/main.yml
- name: Include Clone Task
  ansible.builtin.include_tasks:
    file: git_clone.yml
```

**Benefits:**
- Separates concerns into distinct files
- Enables selective execution via tags
- Improves readability and maintainability

### Pattern 2: Template Variables

Variables use templating for defaults:

```yaml
ans_dev_sandbox_role_some_username: "{{ some_username | default('UserName') }}"
```

This allows:
- Override via variable with matching name
- Sensible fallback default
- User-friendly variable names

### Pattern 3: Environment Isolation

Tasks use `environment` parameter to control behavior:

```yaml
environment:
  GIT_TERMINAL_PROMPT: "false"
  GIT_ASKPASS: /bin/true
```

Prevents interactive prompts and ensures non-blocking execution.

### Pattern 4: Conditional Task Execution

Tasks use `when` conditions for flow control:

```yaml
when: not git_clone_results.failed
```

Prevents unnecessary operations if prerequisites fail.

---

## Best Practices Demonstrated

| Practice | Implementation |
|----------|-----------------|
| **Task Documentation** | Each task includes comments with Ansible module references |
| **Variable Naming** | Consistent role-prefixed naming convention |
| **Error Handling** | Uses `failed_when` and `changed_when` for precise control |
| **Security** | Vault-encrypted secrets with helper utilities |
| **Organization** | Modular structure with clear separation of concerns |
| **Idempotence** | Tasks designed to be safely re-runnable |
| **Galaxy Readiness** | Complete metadata for Galaxy publication |

---

## Extension Points

Users can extend this role by:

1. **Adding New Task Files** - Create new `.yml` files in `tasks/` directory
2. **Including from main.yml** - Add `include_tasks` entries to chain new workflows
3. **Adding Variables** - Define new defaults or role variables as needed
4. **Using Tags** - Tag task blocks for selective execution
5. **Custom Playbooks** - Reference this role in custom playbooks with custom variables

See the **Advanced Usage** documentation for detailed extension examples.

---

## Technology Stack

- **Ansible**: 2.9+
- **Python**: 3.10+
- **Git**: For repository operations
- **Bash**: For environment setup script
- **Ansible Vault**: For secrets encryption
- **Pygments**: For colored output in vault decryption utility

---

## Related Documentation

- **[Getting Started](Getting-Started.md)** - Quick start and setup guide
- **[File Reference](File-Reference.md)** - Detailed file summaries
- **[Flowcharts](Flowcharts.md)** - Visual execution flows
- **[Sequence Diagrams](Sequence-Diagrams.md)** - Task interaction diagrams
- **[Advanced Usage](Advanced-Usage.md)** - Customization and extension

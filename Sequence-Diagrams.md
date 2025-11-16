# Sequence Diagrams

This document provides detailed sequence diagrams showing interactions between role components and Ansible modules during execution.

---

## Primary Git Clone Workflow

```mermaid
sequenceDiagram
    participant Playbook as Playbook
    participant Ansible as Ansible Runner
    participant TaskMain as tasks/main.yml
    participant TaskClone as tasks/git_clone.yml
    participant Modules as Ansible Modules
    participant System as System/OS
    
    Playbook->>Ansible: Execute role
    Ansible->>TaskMain: Load tasks/main.yml
    TaskMain->>TaskMain: Include git_clone.yml
    TaskMain->>TaskClone: Call included tasks
    
    TaskClone->>Modules: Task 1: Create Temp Directory
    Modules->>System: Create temp dir in /tmp
    System-->>Modules: Return: /tmp/xxxxx_ansible_sandbox
    Modules-->>TaskClone: Register: temp_dir_results
    
    TaskClone->>Modules: Task 2: Clone Git Repository
    Modules->>System: Execute git clone (HTTPS)
    System->>System: GIT_TERMINAL_PROMPT=false
    System->>System: GIT_ASKPASS=/bin/true
    System-->>Modules: Git clone complete
    Modules-->>TaskClone: Register: git_clone_results
    
    TaskClone->>TaskClone: Check: not git_clone_results.failed?
    
    alt Failed Clone
        TaskClone->>TaskClone: Skip Find Task
        Note over TaskClone: when condition: false
    else Successful Clone
        TaskClone->>Modules: Task 3: Find Files
        Modules->>System: Recursively find all files
        System-->>Modules: Return: file list
        Modules-->>TaskClone: Register: find_results
    end
    
    TaskClone->>TaskClone: Check: find_results.files defined?
    
    alt Files Found
        TaskClone->>Modules: Task 4a: Display Files Found
        Modules-->>Playbook: Output: File count and list
    else Empty Repository
        TaskClone->>Modules: Task 4b: Display Empty Message
        Modules-->>Playbook: Output: Empty message
    end
```

---

## Variable Resolution Sequence

```mermaid
sequenceDiagram
    participant User as User/Playbook
    participant Ansible as Ansible Engine
    participant VarProvider as Variable Providers
    participant Role as Role Execution
    
    User->>Ansible: Include role with vars
    Ansible->>VarProvider: Load defaults/main.yml
    VarProvider-->>Ansible: git_repo_url: https://github.com/briankearney/...
    VarProvider-->>Ansible: git_repo_version: main
    
    Ansible->>VarProvider: Load vars/main.yml
    Note over VarProvider: No overrides defined
    
    alt User Override Provided
        User->>Ansible: Extra vars: -e '{"git_repo_url":"..."}'
        Ansible->>VarProvider: Merge extra vars
        VarProvider-->>Ansible: Final git_repo_url: (from extra vars)
    else No User Override
        Ansible->>Role: Use defaults
        Role-->>Ansible: git_repo_url: (from defaults/main.yml)
    end
    
    Ansible->>Role: Pass resolved variables
    Role->>Role: Execute with final variable values
```

---

## Vault Decryption Sequence

```mermaid
sequenceDiagram
    participant User as User
    participant Script as DECRYPT_VAULTED_ITEMS.py
    participant FileSystem as File System
    participant VaultCmd as ansible-vault Command
    participant Output as Output Formatter
    
    User->>Script: python DECRYPT_VAULTED_ITEMS.py -f defaults/main.yml -i ans_dev_sandbox_role_some_password
    Script->>FileSystem: Open file: defaults/main.yml
    FileSystem-->>Script: File content
    
    Script->>Script: Parse arguments: file, id, color, decode
    Script->>Script: Search for vault marker
    Script-->>Script: Find: ans_dev_sandbox_role_some_password: !vault |
    
    Script->>Script: Extract indented vault content
    Script->>Script: Collect all vault lines
    
    Script->>VaultCmd: Pass vault content to ansible-vault decrypt
    VaultCmd->>VaultCmd: Decrypt using vault password file
    VaultCmd-->>Script: stdout (decrypted), stderr (errors)
    
    alt Decode Flag Set
        Script->>Script: Attempt base64 decode
        Script-->>Script: decoded=true/false
    else No Decode
        Script-->>Script: Use raw output
    end
    
    Script->>Output: Compile result dict
    
    alt Color Flag Set
        Output->>Output: Load Pygments lexer (YAML)
        Output->>Output: Syntax highlight output
    else No Color
        Output->>Output: Plain YAML output
    end
    
    Output-->>User: Display formatted result
```

---

## Environment Setup Sequence

```mermaid
sequenceDiagram
    participant User as User/Terminal
    participant Script as ACTIVATE_SANDBOX_ENV.bash
    participant System as System/OS
    participant Python as Python
    participant PIP as pip Package Manager
    
    User->>Script: source ./ACTIVATE_SANDBOX_ENV.bash
    Script->>Script: Deactivate existing venv
    
    Script->>System: Get script directory path
    System-->>Script: /path/to/ans_dev_sandbox_role
    
    Script->>Script: Set Ansible environment variables
    Note over Script: ANSIBLE_ROLES_PATH=roles<br/>ANSIBLE_VAULT_PASSWORD_FILE=vault-pw.txt<br/>... etc
    
    Script->>System: Check: .venv directory exists?
    
    alt .venv Exists
        Script->>System: Source .venv/bin/activate
        System-->>Script: Virtual environment activated
    else .venv Missing
        Script->>System: Find Python 3.x candidates
        System-->>Script: List of available Python interpreters
        
        Script->>Script: Select best (newest < 3.14)
        Script->>System: Create venv with selected Python
        System->>Python: python3.13 -m venv .venv
        Python-->>System: .venv created
        
        Script->>System: Source .venv/bin/activate
        System-->>Script: Virtual environment activated
        
        Script->>PIP: Upgrade pip
        PIP-->>Script: pip upgraded
        
        Script->>PIP: Install ansible-dev-tools
        PIP-->>Script: ansible-dev-tools installed
    end
    
    Script->>Script: Create alias: avdad (vault decryption)
    Script-->>User: Setup complete, shell ready
```

---

## Error Handling Sequence

```mermaid
sequenceDiagram
    participant Task as Task Execution
    participant Condition as Condition Checker
    participant Module as Ansible Module
    participant Handler as Error Handler
    participant Report as Report Result
    
    Task->>Condition: Evaluate 'when' clause
    
    alt when=false
        Condition->>Report: Task skipped
        Report-->>Task: End (no execution)
    else when=true or not defined
        Condition->>Module: Execute module
        Module->>Module: Run operation
        
        Module->>Handler: Operation result
        Handler->>Handler: Check 'failed_when' condition
        
        alt failed_when matches
            Handler->>Report: Task failed
            Report-->>Task: Mark failed
            Report->>Task: Continue to next task
        else failed_when doesn't match
            Handler->>Handler: Check 'changed_when' condition
            
            alt changed_when=true
                Report->>Report: changed=true
            else changed_when=false
                Report->>Report: changed=false
            else changed_when undefined
                Report-->>Module: Auto-detect changed status
            end
            
            Report->>Report: Task succeeded
            Report-->>Task: Mark succeeded with changed status
        end
    end
```

---

## Module Dependency Sequence

```mermaid
sequenceDiagram
    participant Core as Ansible Core
    participant Runner as Task Runner
    participant Include as include_tasks
    participant Tempfile as tempfile Module
    participant Git as git Module
    participant Find as find Module
    participant Debug as debug Module
    
    Core->>Runner: Execute role
    Runner->>Include: Process include_tasks directive
    Include->>Tempfile: Queue tempfile task
    Include->>Git: Queue git task
    Include->>Find: Queue find task (conditional)
    Include->>Debug: Queue debug task
    
    Runner->>Tempfile: Execute: Create temp directory
    Tempfile-->>Runner: Return temp_dir_results
    
    Runner->>Git: Execute: Clone repository
    Git-->>Runner: Return git_clone_results
    
    alt when condition met
        Runner->>Find: Execute: Find files
        Find-->>Runner: Return find_results
    else when condition not met
        Find-->>Runner: Skip execution
    end
    
    alt find_results has files
        Runner->>Debug: Execute: Display results
    else find_results empty
        Runner->>Debug: Execute: Display empty message
    end
    
    Debug-->>Runner: Display complete
    Runner-->>Core: Role execution complete
```

---

## Task Execution with Registered Variables

```mermaid
sequenceDiagram
    participant TaskFile as git_clone.yml
    participant Module as Ansible Module
    participant VarStore as Variable Store
    participant NextTask as Next Task
    
    TaskFile->>Module: Execute: tempfile
    Module-->>TaskFile: Result object
    TaskFile->>VarStore: register as: temp_dir_results
    VarStore->>VarStore: Store path, state, suffix
    
    TaskFile->>NextTask: temp_dir_results now available
    NextTask->>NextTask: {{ temp_dir_results.path }}
    
    TaskFile->>Module: Execute: git clone
    Module-->>TaskFile: Result object
    TaskFile->>VarStore: register as: git_clone_results
    VarStore->>VarStore: Store failed, changed, cmd, msg
    
    TaskFile->>NextTask: git_clone_results now available
    NextTask->>NextTask: Check: git_clone_results.failed
    NextTask->>NextTask: Check: git_clone_results.changed
    
    TaskFile->>Module: Execute: find (if when=true)
    Module-->>TaskFile: Result object
    TaskFile->>VarStore: register as: find_results
    VarStore->>VarStore: Store files[], examined_paths[]
    
    TaskFile->>NextTask: find_results now available
    NextTask->>NextTask: Iterate find_results.files
    NextTask->>NextTask: Map attributes: path, size, etc.
```

---

## Git Operation with Environment Variables

```mermaid
sequenceDiagram
    participant Task as Git Clone Task
    participant Ansible as Ansible Executor
    participant Env as Environment
    participant Git as Git Command
    participant Repo as Remote Repository
    
    Task->>Ansible: Execute git module
    Ansible->>Env: Set environment variables
    Env->>Env: GIT_TERMINAL_PROMPT=false
    Env->>Env: GIT_ASKPASS=/bin/true
    
    Note over Env: Prevents interactive prompts<br/>that would block execution
    
    Ansible->>Git: Execute: git clone repo.git dest
    Git->>Git: Check terminal prompt setting
    Git->>Git: GIT_TERMINAL_PROMPT=false → skip prompts
    
    Git->>Repo: Establish HTTPS connection
    Repo-->>Git: Connection established
    Git->>Repo: Request repository data
    Repo-->>Git: Streaming repository objects
    Git->>Git: Write objects to dest directory
    Git-->>Ansible: Clone complete
    
    Ansible->>Task: Return git_clone_results
    Task->>Task: failed_when: git_clone_results.failed
    Task->>Task: changed_when: git_clone_results.changed
```

---

## Conditional Debug Output Sequence

```mermaid
sequenceDiagram
    participant Find as Find Task
    participant Condition1 as when: find_results.files defined
    participant Debug1 as Display Files Task
    participant Condition2 as when: find_results.files empty
    participant Debug2 as Display Empty Task
    participant User as User Output
    
    Find->>Find: Register find_results
    Find->>Condition1: Check: is find_results defined?
    
    alt find_results is defined and has items
        Condition1->>Debug1: when=true
        Debug1->>Debug1: Build message:<br/>Repository cloned successfully...<br/>Total files found: N<br/>File list: (YAML)
        Debug1-->>User: Display message
    else find_results is not defined
        Condition1->>Condition2: when=false (skip)
        Condition2->>Debug2: Check: is empty?
        Debug2->>Debug2: when=true
        Debug2->>Debug2: Build message:<br/>Repository was cloned but<br/>no files were found
        Debug2-->>User: Display message
    else find_results has zero items
        Condition1->>Condition2: when=false
        Condition2->>Debug2: when=true
        Debug2-->>User: Display empty message
    end
```

---

## Related Documentation

- **[Architecture](Architecture.md)** - Core design and concepts
- **[Flowcharts](Flowcharts.md)** - Visual execution flows
- **[File Reference](File-Reference.md)** - Detailed file summaries
- **[Getting Started](Getting-Started.md)** - Quick start guide

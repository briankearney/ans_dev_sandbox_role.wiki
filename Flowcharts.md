# Flowcharts & Execution Flow

This document provides visual flowcharts for understanding the role's execution flows and decision logic.

---

## Overall Role Execution Flow

```mermaid
graph TD
    A["Role Included in Playbook"] --> B["tasks/main.yml Executed"]
    B --> C["Include Clone Task"]
    C --> D["tasks/git_clone.yml Starts"]
    D --> E{Create Temp Directory}
    E -->|Success| F["Register: temp_dir_results"]
    E -->|Failure| Z1["Role Fails"]
    F --> G{Clone Git Repository}
    G -->|Success| H["Register: git_clone_results<br/>changed=true"]
    G -->|Failure| Z2["Task Failed<br/>failed_when triggered"]
    H --> I{Find Files in<br/>Temp Directory}
    I -->|Success| J["Register: find_results"]
    I -->|Failure| K["find_results undefined"]
    J --> L{Check if Files<br/>Found}
    L -->|Files Found| M["Display Results"]
    L -->|No Files| N["Display Empty Message"]
    M --> O["Role Complete"]
    N --> O
    K --> P{Check Condition:<br/>not git_clone_results.failed}
    P -->|False| O
    P -->|True| M
```

---

## Task Execution Sequence

```mermaid
sequenceDiagram
    participant Playbook
    participant tasks/main.yml
    participant Temp Module
    participant Git Module
    participant Find Module
    participant Debug Module
    
    Playbook->>tasks/main.yml: Call role
    tasks/main.yml->>tasks/main.yml: Include git_clone.yml
    
    tasks/main.yml->>Temp Module: Create Temporary Directory
    Temp Module-->>tasks/main.yml: Return: temp_dir_results
    
    tasks/main.yml->>Git Module: Clone Repository (HTTPS)
    Git Module-->>tasks/main.yml: Return: git_clone_results
    
    alt git_clone_results.failed
        tasks/main.yml->>Debug Module: Skip Find
    else git_clone_results.passed
        tasks/main.yml->>Find Module: Recursively Find Files
        Find Module-->>tasks/main.yml: Return: find_results
    end
    
    alt find_results has files
        tasks/main.yml->>Debug Module: Display File List
    else no files
        tasks/main.yml->>Debug Module: Display Empty Message
    end
    
    Debug Module-->>Playbook: Role Execution Complete
```

---

## Git Clone Task Decision Tree

```mermaid
graph TD
    START["Start: git_clone.yml"] --> T1["Create Temporary Directory"]
    T1 --> T1_OK{Creation<br/>Successful?}
    T1_OK -->|No| FAIL1["❌ Role Fails"]
    T1_OK -->|Yes| T1_REG["✓ Register temp_dir_results"]
    
    T1_REG --> T2["Clone Git Repository<br/>(HTTPS)"]
    T2 --> T2_RESULT{Clone<br/>Successful?}
    T2_RESULT -->|No| T2_FAIL["❌ Task Failed"]
    T2_RESULT -->|Yes| T2_REG["✓ Register git_clone_results<br/>changed=true"]
    
    T2_FAIL --> END_FAIL["End with Failure"]
    T2_REG --> T3["Find All Files<br/>in Cloned Directory"]
    
    T3 --> T3_WHEN{Check: not<br/>git_clone_results.failed?}
    T3_WHEN -->|No| SKIP_FIND["⊘ Skip Find Task"]
    T3_WHEN -->|Yes| T3_RUN["✓ Run Find Task"]
    
    T3_RUN --> T3_REG["Register find_results"]
    SKIP_FIND --> T4["Display Results"]
    T3_REG --> T4
    
    T4 --> T4_COND{Check: find_results.files<br/>is defined and<br/>has items?}
    T4_COND -->|Yes| DISPLAY_FULL["✓ Display Files Found<br/>with Count and List"]
    T4_COND -->|No| DISPLAY_EMPTY["✓ Display Empty<br/>Repository Message"]
    
    DISPLAY_FULL --> END_OK["End Successfully"]
    DISPLAY_EMPTY --> END_OK
    FAIL1 --> END_FAIL
```

---

## Variable Resolution Flow

```mermaid
graph LR
    subgraph Priority["Variable Precedence (lowest to highest)"]
        D["defaults/main.yml<br/>(git_repo_url)<br/>(git_repo_version)"]
        V["vars/main.yml<br/>(empty in this role)"]
        O["Host/Group vars<br/>(if provided)"]
        P["Playbook vars<br/>(if provided)"]
        E["Extra vars<br/>(-e flag)"]
    end
    
    D --> V --> O --> P --> E
    
    style D fill:#e8f5e9
    style V fill:#f5f5f5
    style O fill:#fff3e0
    style P fill:#fff3e0
    style E fill:#ffebee
```

**Example Variable Override:**
```
Command: ansible-playbook site.yml -e '{"git_repo_url":"https://..."}'
Resolution: Extra vars (-e) → Override defaults → Final git_repo_url value
```

---

## Environment Setup Flow

```mermaid
graph TD
    A["Run: ACTIVATE_SANDBOX_ENV.bash"] --> B["Deactivate<br/>Existing venv"]
    B --> C["Determine<br/>Script Directory"]
    C --> D["Set Ansible<br/>Environment Variables"]
    D --> E{Check for<br/>existing .venv?}
    
    E -->|Yes| F["Source .venv/bin/activate<br/>✓ Activate Existing"]
    E -->|No| G["Find Python 3.x<br/>Candidates"]
    
    G --> H["Select Best<br/>Python < 3.14"]
    H --> I{Python<br/>Found?}
    
    I -->|No| FAIL["❌ Error:<br/>No suitable Python"]
    I -->|Yes| J["Create .venv<br/>with Selected Python"]
    
    J --> K{venv<br/>Created?}
    K -->|No| FAIL
    K -->|Yes| L["Source .venv/bin/activate"]
    
    L --> M["Upgrade pip"]
    M --> N["Install ansible-dev-tools"]
    N --> O["Create 'avdad' alias<br/>for vault decryption"]
    
    F --> P["✓ Setup Complete"]
    O --> P
```

---

## Vault Decryption Flow

```mermaid
graph TD
    A["Start: DECRYPT_VAULTED_ITEMS.py"] --> B["Parse<br/>Command-line Arguments"]
    B --> C["Extract Vault Content<br/>from YAML File"]
    
    C --> D{Vault ID<br/>Found?}
    D -->|No| FAIL1["❌ Error:<br/>ID not found"]
    D -->|Yes| E["Extract Indented<br/>Vault Block"]
    
    E --> F["Call ansible-vault decrypt<br/>via subprocess"]
    F --> G{Decryption<br/>Successful?}
    
    G -->|No| H["Capture stderr<br/>for error reporting"]
    G -->|Yes| I{--decode<br/>Flag Set?}
    
    I -->|Yes| J["Attempt base64<br/>Decoding"]
    I -->|No| K["Use raw<br/>decrypted output"]
    
    J --> L{Decoding<br/>Successful?}
    L -->|Yes| M["✓ Mark: decoded=true"]
    L -->|No| N["✓ Mark: decoded=false"]
    
    H --> O["Compile Result Dict"]
    M --> O
    N --> O
    K --> O
    
    O --> P{--color<br/>Flag Set?}
    P -->|Yes| Q["Syntax Highlight<br/>Output with Pygments"]
    P -->|No| R["Output Plain YAML"]
    
    Q --> S["✓ Display Result"]
    R --> S
```

---

## Module Dependencies

```mermaid
graph TD
    subgraph "Ansible Built-in Modules Used"
        A["ansible.builtin.include_tasks"]
        B["ansible.builtin.tempfile"]
        C["ansible.builtin.git"]
        D["ansible.builtin.find"]
        E["ansible.builtin.debug"]
    end
    
    subgraph "External Tools"
        F["git command"]
        G["ansible-vault command"]
        H["Python 3.10+"]
    end
    
    subgraph "Python Libraries"
        I["yaml"]
        J["argparse"]
        K["subprocess"]
        L["pygments"]
        M["base64"]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    C --> F
    G --> H
    K --> G
```

---

## Error Handling Flow

```mermaid
graph TD
    A["Task Executes"] --> B{Check<br/>failed_when?}
    
    B -->|Condition Met| C["❌ Task Marked Failed"]
    B -->|Condition Not Met| D{Check<br/>when Condition?}
    
    D -->|when=false| E["⊘ Task Skipped"]
    D -->|when=true| F{Task Logic<br/>Succeeds?}
    
    F -->|No| G["❌ Task Failed<br/>(natural failure)"]
    F -->|Yes| H{Check<br/>changed_when?}
    
    H -->|Set to true| I["✓ Task Success<br/>changed=true"]
    H -->|Set to false| J["✓ Task Success<br/>changed=false"]
    H -->|Not Set| K["✓ Task Success<br/>(auto-detect)"]
    
    C --> L["Continue to<br/>Next Task or End"]
    E --> L
    G --> L
    I --> L
    J --> L
    K --> L
```

---

## Data Flow: From Git Clone to Output

```mermaid
graph LR
    subgraph Input["Input Variables"]
        A["git_repo_url<br/>git_repo_version"]
    end
    
    subgraph Processing["Processing Steps"]
        B["Temp Directory Created"]
        C["Repository Cloned"]
        D["Files Enumerated"]
    end
    
    subgraph Output["Output: Registered Variables"]
        E["temp_dir_results.path"]
        F["git_clone_results.status"]
        G["find_results.files"]
    end
    
    subgraph Display["Final Output"]
        H["Debug Message<br/>with File List"]
    end
    
    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    E --> H
    F --> H
    G --> H
```

---

## Related Documentation

- **[Architecture](Architecture.md)** - Core design and concepts
- **[File Reference](File-Reference.md)** - Detailed file summaries
- **[Sequence Diagrams](Sequence-Diagrams.md)** - Task interaction diagrams
- **[Getting Started](Getting-Started.md)** - Quick start guide

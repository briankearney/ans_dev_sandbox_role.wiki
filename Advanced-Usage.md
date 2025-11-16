# Advanced Usage & Customization

Comprehensive guide to extending, customizing, and integrating the `ans_dev_sandbox_role` into advanced automation scenarios.

---

## Table of Contents

1. [Extending the Role](#extending-the-role)
2. [Creating Custom Tasks](#creating-custom-tasks)
3. [Variable Customization](#variable-customization)
4. [Advanced Playbook Patterns](#advanced-playbook-patterns)
5. [Integration with Other Roles](#integration-with-other-roles)
6. [Using Tags for Selective Execution](#using-tags-for-selective-execution)
7. [Error Handling & Conditional Execution](#error-handling--conditional-execution)
8. [Performance Optimization](#performance-optimization)
9. [Testing & Validation](#testing--validation)
10. [Production Deployment](#production-deployment)

---

## Extending the Role

### Understanding the Extension Architecture

The role is designed to be easily extended with new functionality:

```
ans_dev_sandbox_role/
├── tasks/
│   ├── main.yml           # Entry point
│   ├── git_clone.yml      # Existing: Git cloning
│   ├── custom_task.yml    # (You add this)
│   └── another_task.yml   # (You add this)
├── defaults/main.yml
├── vars/main.yml
└── ...
```

### Step 1: Create a Custom Task File

Create `tasks/custom_operation.yml`:

```yaml
---
# Task suite for custom operations
# This demonstrates the role extension pattern

- name: Debug Custom Task
  ansible.builtin.debug:
    msg: "Running custom operation task"

- name: Create Fact From Variable
  ansible.builtin.set_fact:
    custom_output: "Processed: {{ custom_input | default('default_value') }}"

- name: Display Custom Fact
  ansible.builtin.debug:
    msg: "{{ custom_output }}"
```

### Step 2: Include in Main Task File

Modify `tasks/main.yml`:

```yaml
---
# Original tasks
- name: Include Clone Task
  ansible.builtin.include_tasks:
    file: git_clone.yml

# New: Include custom task
- name: Include Custom Task
  ansible.builtin.include_tasks:
    file: custom_operation.yml
  tags:
    - custom
```

### Step 3: Add Variables to Defaults

Add to `defaults/main.yml`:

```yaml
# Custom operation variables
custom_input: "sample_data"
custom_enabled: true
```

### Step 4: Use in Playbook

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  roles:
    - role: ans_dev_sandbox_role
      vars:
        custom_input: "my_custom_value"
        custom_enabled: true
```

---

## Creating Custom Tasks

### Pattern 1: Simple Debug Task

```yaml
---
- name: Custom: Output Message
  ansible.builtin.debug:
    msg: "Custom task executed successfully"
```

**Use Case:** Logging, status reporting

### Pattern 2: File Operations

```yaml
---
- name: Custom: Create Configuration File
  ansible.builtin.copy:
    content: |
      Configuration from ans_dev_sandbox_role
      Generated at: {{ ansible_date_time.iso8601 }}
    dest: "/tmp/custom_config.txt"
  register: config_result

- name: Custom: Display File Creation Result
  ansible.builtin.debug:
    msg: "Configuration created at: {{ config_result.dest }}"
```

**Use Case:** Creating config files, templates

### Pattern 3: Conditional Task Execution

```yaml
---
- name: Custom: Conditional Operation
  ansible.builtin.debug:
    msg: "Operation allowed"
  when: 
    - custom_enabled | bool
    - ansible_os_family == 'RedHat' or ansible_os_family == 'Debian'
  tags:
    - custom

- name: Custom: Alternative Operation
  ansible.builtin.debug:
    msg: "Running alternative path"
  when: not custom_enabled | bool
```

**Use Case:** OS-specific operations, feature flags

### Pattern 4: Registered Variables & Fact Setting

```yaml
---
- name: Custom: Register Command Output
  ansible.builtin.shell:
    cmd: "echo 'Custom output' && date"
  register: custom_command_result
  changed_when: false

- name: Custom: Extract Fact
  ansible.builtin.set_fact:
    extracted_data: "{{ custom_command_result.stdout }}"

- name: Custom: Use Extracted Fact
  ansible.builtin.debug:
    msg: "Extracted: {{ extracted_data }}"
```

**Use Case:** Data extraction, conditional logic

### Pattern 5: Looping & Iteration

```yaml
---
- name: Custom: Process Multiple Items
  ansible.builtin.debug:
    msg: "Processing: {{ item }}"
  loop:
    - item1
    - item2
    - item3
  tags:
    - custom

- name: Custom: Process Dictionary Items
  ansible.builtin.debug:
    msg: "Key: {{ item.key }}, Value: {{ item.value }}"
  loop: "{{ custom_dict | dict2items }}"
  vars:
    custom_dict:
      setting1: value1
      setting2: value2
  when: custom_dict is defined
```

**Use Case:** Batch operations, configuration management

### Pattern 6: Error Handling

```yaml
---
- name: Custom: Task With Error Handling
  ansible.builtin.shell:
    cmd: "{{ custom_command }}"
  register: custom_result
  failed_when: 
    - custom_result.rc != 0
    - custom_result.rc != 2  # Allow exit code 2
  changed_when: custom_result.rc == 0
  ignore_errors: true

- name: Custom: Report Failure
  ansible.builtin.debug:
    msg: "Command failed with RC: {{ custom_result.rc }}"
  when: custom_result.rc != 0
```

**Use Case:** Graceful error handling, non-blocking failures

---

## Variable Customization

### Default Variable Override Patterns

#### Pattern 1: Playbook-Level Variables

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  vars:
    # Override defaults at playbook level
    ans_dev_sandbox_role_some_username: "CustomUser"
    git_repo_url: "https://github.com/your-org/your-repo"
    git_repo_version: "develop"
  
  roles:
    - ans_dev_sandbox_role
```

#### Pattern 2: Role-Level Variables

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  roles:
    - role: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/your-org/your-repo"
        git_repo_version: "feature/new-feature"
        # Role-specific variables
        ans_dev_sandbox_role_some_variable: "custom_value"
```

#### Pattern 3: Variable Files

Create `vars/custom_vars.yml`:

```yaml
---
ans_dev_sandbox_role_some_username: "CustomUser"
git_repo_url: "https://github.com/your-org/your-repo"
git_repo_version: "main"
custom_setting: "enabled"
```

Use in playbook:

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  vars_files:
    - vars/custom_vars.yml
  
  roles:
    - ans_dev_sandbox_role
```

#### Pattern 4: Command-Line Extra Variables

```bash
# Override via command-line (highest precedence)
ansible-playbook playbook.yml \
  -e "git_repo_url=https://github.com/your-org/your-repo" \
  -e "git_repo_version=release-1.0"

# Or in JSON format
ansible-playbook playbook.yml \
  -e '{
    "git_repo_url": "https://github.com/your-org/your-repo",
    "git_repo_version": "main"
  }'
```

#### Pattern 5: Inventory Variables

Create `inventory/hosts.yml`:

```yaml
---
all:
  hosts:
    localhost:
      ansible_connection: local
      ans_dev_sandbox_role_some_username: "InventoryUser"
      git_repo_url: "https://github.com/your-org/your-repo"
  
  groups:
    sandbox:
      hosts:
        localhost:
          git_repo_version: "develop"
```

Use in playbook:

```bash
ansible-playbook -i inventory/hosts.yml playbook.yml
```

### Variable Templating Advanced Patterns

```yaml
# Dynamic variable composition
constructed_path: "{{ temp_dir_results.path }}/{{ project_name }}"

# Conditional values
branch_to_use: "{{ 'main' if use_stable else 'develop' }}"

# Filtered variables
username_upper: "{{ ans_dev_sandbox_role_some_username | upper }}"

# Complex expressions
repo_url_base: "{{ git_repo_url | urlsplit('hostname') }}"

# Nested templates
full_url: "{{ 'https://' + git_host + '/' + git_org + '/' + git_repo }}"
```

---

## Advanced Playbook Patterns

### Pattern 1: Multiple Role Inclusion with Different Variables

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    # First role execution with specific variables
    - name: Run Role - Clone Public Repo
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/ansible/ansible"
        git_repo_version: "devel"
    
    # Second role execution with different variables
    - name: Run Role - Clone Private Repo
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/your-org/private-repo"
        git_repo_version: "main"
```

### Pattern 2: Conditional Role Inclusion

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  vars:
    enable_sandbox: true
  
  pre_tasks:
    - name: Check Prerequisites
      debug:
        msg: "Checking prerequisites"
  
  roles:
    - role: ans_dev_sandbox_role
      when: enable_sandbox | bool
  
  post_tasks:
    - name: Cleanup
      debug:
        msg: "Cleanup operations"
```

### Pattern 3: Role with Dynamic Variables

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    - name: Set Dynamic Variables
      set_fact:
        repos_to_clone:
          - url: "https://github.com/repo1"
            version: "main"
          - url: "https://github.com/repo2"
            version: "develop"
    
    - name: Clone Multiple Repositories
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "{{ item.url }}"
        git_repo_version: "{{ item.version }}"
      loop: "{{ repos_to_clone }}"
```

### Pattern 4: Role with Pre/Post Tasks

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  pre_tasks:
    - name: Pre: Validate Inputs
      assert:
        that:
          - git_repo_url is defined
        fail_msg: "git_repo_url must be defined"
    
    - name: Pre: Create Backup
      copy:
        src: "{{ item }}"
        dest: "{{ item }}.backup"
      with_items:
        - "defaults/main.yml"
  
  roles:
    - ans_dev_sandbox_role
  
  post_tasks:
    - name: Post: Verify Results
      stat:
        path: "/tmp/xxxxx_ansible_sandbox"
      register: clone_result
    
    - name: Post: Report Success
      debug:
        msg: "Clone verified at: {{ clone_result.stat.path }}"
```

### Pattern 5: Role with Error Recovery

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  roles:
    - ans_dev_sandbox_role
  
  tasks:
    - name: Check for Failure
      set_fact:
        operation_failed: "{{ ansible_failed_task is defined }}"
    
    - name: Recovery: Re-run on Failure
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_version: "main"
      when: operation_failed | bool
```

---

## Integration with Other Roles

### Pattern 1: Role Dependencies

Create `meta/main.yml` with dependencies:

```yaml
---
dependencies:
  - role: geerlingguy.git
  - role: geerlingguy.python
```

### Pattern 2: Sequential Role Execution

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  roles:
    # First: Setup environment
    - role: common_role
    
    # Second: Clone repository
    - role: ans_dev_sandbox_role
    
    # Third: Process cloned content
    - role: post_processing_role
```

### Pattern 3: Role with External Dependencies

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  pre_tasks:
    - name: Install Required System Packages
      package:
        name:
          - git
          - python3
          - python3-pip
        state: present
      become: yes
  
  roles:
    - ans_dev_sandbox_role
```

### Pattern 4: Cross-Role Variable Passing

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    - name: Role 1: Determine Repository
      include_role:
        name: repo_selector_role
      register: repo_info
    
    - name: Role 2: Clone Using Selected Repo
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "{{ repo_info.selected_repo }}"
        git_repo_version: "{{ repo_info.selected_version }}"
```

---

## Using Tags for Selective Execution

### Adding Tags to Tasks

Modify `tasks/git_clone.yml`:

```yaml
---
- name: Create Temporary Directory
  ansible.builtin.tempfile:
    state: directory
    suffix: _ansible_sandbox
  register: temp_dir_results
  tags:
    - setup
    - always

- name: Clone GitHub Repository
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  environment:
    GIT_TERMINAL_PROMPT: "false"
    GIT_ASKPASS: /bin/true
  register: git_clone_results
  failed_when: git_clone_results.failed
  changed_when: git_clone_results.changed
  tags:
    - clone

- name: List Cloned Files
  ansible.builtin.find:
    paths: "{{ temp_dir_results.path }}"
    recurse: true
  register: find_results
  when: not git_clone_results.failed
  tags:
    - inspect
```

### Using Tags in Playbooks

```bash
# Run only specific tags
ansible-playbook playbook.yml --tags "clone,inspect"

# Skip specific tags
ansible-playbook playbook.yml --skip-tags "setup"

# List available tags
ansible-playbook playbook.yml --list-tags

# Run only setup phase
ansible-playbook playbook.yml --tags setup

# Run everything except inspect
ansible-playbook playbook.yml --skip-tags inspect
```

### Advanced Tag Patterns

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    - name: Task 1
      debug:
        msg: "Task 1"
      tags:
        - phase1
        - all
    
    - name: Task 2
      debug:
        msg: "Task 2"
      tags:
        - phase2
        - critical
    
    - name: Task 3
      debug:
        msg: "Task 3"
      tags:
        - phase3
        - optional
```

**Execution Examples:**
```bash
# Run critical phase only
ansible-playbook playbook.yml --tags critical

# Run everything except optional
ansible-playbook playbook.yml --skip-tags optional

# Run phase1 or critical
ansible-playbook playbook.yml --tags "phase1,critical"
```

---

## Error Handling & Conditional Execution

### Pattern 1: Failed When Conditions

```yaml
---
- name: Clone with Custom Failure Detection
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  register: git_result
  failed_when:
    - git_result.rc != 0
    - "'Connection refused' in git_result.stderr"
  tags:
    - clone
```

### Pattern 2: Changed When Conditions

```yaml
---
- name: Check Repository Status
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  register: git_result
  changed_when:
    - git_result.before != git_result.after
  tags:
    - clone
```

### Pattern 3: Ignore Errors

```yaml
---
- name: Clone with Error Tolerance
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  register: git_result
  ignore_errors: yes
  tags:
    - clone

- name: Report Error Without Failing
  debug:
    msg: "Clone failed but continuing: {{ git_result.msg }}"
  when: git_result is failed
```

### Pattern 4: Rescue and Retry

```yaml
---
- name: Clone with Retry Logic
  block:
    - name: Attempt Clone
      ansible.builtin.git:
        repo: "{{ git_repo_url }}"
        dest: "{{ temp_dir_results.path }}/"
        version: "{{ git_repo_version }}"
      register: git_result
      retries: 3
      delay: 5
      until: git_result is succeeded
  
  rescue:
    - name: Handle Clone Failure
      debug:
        msg: "Clone failed after retries: {{ ansible_failed_result.msg }}"
  
  always:
    - name: Cleanup on Completion
      debug:
        msg: "Cleanup operations"
```

### Pattern 5: Conditional Blocks

```yaml
---
- name: Conditional Task Execution
  block:
    - name: Check Condition
      debug:
        msg: "Checking conditions"
    
    - name: Clone if Not Exists
      ansible.builtin.git:
        repo: "{{ git_repo_url }}"
        dest: "{{ temp_dir_results.path }}/"
        version: "{{ git_repo_version }}"
      when: not clone_exists | bool
  
  when: enable_cloning | bool
```

---

## Performance Optimization

### Pattern 1: Parallel Execution

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  strategy: free  # Allow tasks to run in parallel
  
  tasks:
    - name: Clone Repository 1
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/repo1"
    
    - name: Clone Repository 2
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/repo2"
    
    - name: Clone Repository 3
      include_role:
        name: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/repo3"
```

### Pattern 2: Async Tasks

```yaml
---
- name: Clone with Async
  ansible.builtin.git:
    repo: "{{ git_repo_url }}"
    dest: "{{ temp_dir_results.path }}/"
    version: "{{ git_repo_version }}"
  async: 300
  poll: 0
  register: clone_job
  tags:
    - clone

- name: Check Async Job Status
  async_status:
    jid: "{{ clone_job.ansible_job_id }}"
  register: clone_result
  until: clone_result.finished
  retries: 30
  delay: 10
```

### Pattern 3: Caching Variables

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  vars_cache:
    - git_clone_cache
  
  tasks:
    - name: Cache Clone Result
      set_fact:
        git_clone_cache: "{{ clone_result }}"
      when: clone_result is defined

    - name: Use Cached Result
      debug:
        msg: "Using cached clone: {{ git_clone_cache }}"
      when: git_clone_cache is defined
```

---

## Testing & Validation

### Pattern 1: Syntax Validation

```bash
# Check YAML syntax
ansible-playbook --syntax-check playbook.yml

# Lint YAML files (requires ansible-lint)
ansible-lint playbook.yml

# Check Galaxy metadata
ansible-galaxy role metadata ans_dev_sandbox_role
```

### Pattern 2: Dry-Run Testing

```bash
# Run in check mode (no changes applied)
ansible-playbook playbook.yml --check

# Check mode with diff
ansible-playbook playbook.yml --check --diff

# Check specific tags
ansible-playbook playbook.yml --check --tags clone
```

### Pattern 3: Assertion-Based Testing

```yaml
---
- hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    - name: Validate Prerequisites
      assert:
        that:
          - git_repo_url is defined
          - git_repo_url | regex_search('^https://')
          - git_repo_version is defined
        fail_msg: "Prerequisites not met"
    
    - include_role:
        name: ans_dev_sandbox_role
    
    - name: Validate Results
      assert:
        that:
          - temp_dir_results.path is defined
          - find_results.files | length > 0
        fail_msg: "Clone validation failed"
```

### Pattern 4: Integration Testing

```bash
# Run test playbook
ansible-playbook test-playbook.yml -vvv

# Run with specific inventory
ansible-playbook test-playbook.yml -i test-inventory.yml

# Run and verify idempotence (run twice, should be unchanged)
ansible-playbook test-playbook.yml
ansible-playbook test-playbook.yml  # Second run should show no changes
```

---

## Production Deployment

### Pattern 1: Production Configuration

Create `playbooks/production.yml`:

```yaml
---
- name: Production Deployment
  hosts: prod_servers
  gather_facts: yes
  
  vars:
    environment: production
    enable_logging: true
    enable_monitoring: true
  
  pre_tasks:
    - name: Pre-Deploy: Backup Configuration
      shell: "cp -r /etc/myapp /etc/myapp.backup.{{ ansible_date_time.iso8601 }}"
      become: yes
    
    - name: Pre-Deploy: Notify Monitoring
      debug:
        msg: "Deployment started"
  
  roles:
    - role: ans_dev_sandbox_role
      vars:
        git_repo_url: "https://github.com/production/app"
        git_repo_version: "release-1.0"
  
  post_tasks:
    - name: Post-Deploy: Verify Deployment
      debug:
        msg: "Deployment completed successfully"
    
    - name: Post-Deploy: Health Check
      uri:
        url: "http://localhost:8080/health"
        method: GET
        status_code: 200
      retries: 5
      delay: 10
```

### Pattern 2: Staging to Production Pipeline

```yaml
---
- name: Staging
  hosts: staging
  gather_facts: yes
  
  roles:
    - ans_dev_sandbox_role
  
  post_tasks:
    - name: Run Tests
      shell: "make test"
      register: test_result
    
    - name: Fail if Tests Fail
      fail:
        msg: "Tests failed"
      when: test_result.rc != 0

- name: Production
  hosts: production
  gather_facts: yes
  when: test_result.rc == 0
  
  roles:
    - ans_dev_sandbox_role
```

### Pattern 3: Gradual Rollout

```yaml
---
- name: Blue-Green Deployment
  hosts: localhost
  connection: local
  gather_facts: no
  
  tasks:
    - name: Deploy to Blue Environment
      include_role:
        name: ans_dev_sandbox_role
      vars:
        deployment_target: blue
        git_repo_version: "release-1.0"
    
    - name: Test Blue Environment
      uri:
        url: "http://blue.local/health"
        status_code: 200
    
    - name: Switch Traffic to Blue
      shell: "nginx -s reload"
      become: yes
      when: test_result is succeeded
```

---

## Best Practices Summary

1. **Always use version control** - Track playbooks and role changes
2. **Implement testing** - Use `--check` mode and assert validations
3. **Document variables** - Keep defaults/main.yml well documented
4. **Use tags** - Enable selective task execution
5. **Handle errors gracefully** - Use `rescue`, `always`, `failed_when`
6. **Follow naming conventions** - Consistent variable and task names
7. **Optimize for performance** - Use async, caching, and parallel execution
8. **Secure secrets** - Use Ansible Vault for sensitive data
9. **Test idempotence** - Ensure tasks can run multiple times safely
10. **Monitor and log** - Track execution with Ansible logs

---

## Related Documentation

- **[Architecture](Architecture.md)** - Core design principles
- **[Getting Started](Getting-Started.md)** - Basic usage guide
- **[File Reference](File-Reference.md)** - Detailed file documentation
- **[Flowcharts](Flowcharts.md)** - Visual execution flows
- **[Sequence Diagrams](Sequence-Diagrams.md)** - Interaction diagrams

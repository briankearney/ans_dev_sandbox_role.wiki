# ans_dev_sandbox_role Wiki

Welcome to the comprehensive documentation for the **ans_dev_sandbox_role** - a professional Ansible role demonstrating best practices for role development, Git integration, secure variable management, and infrastructure-as-code patterns.

## 📚 Documentation Overview

This wiki provides complete documentation for learning and using the `ans_dev_sandbox_role`. Whether you're a beginner learning Ansible or an experienced developer looking for advanced patterns, you'll find detailed guides, visual diagrams, and practical examples.

---

## 🎯 Quick Navigation

### **Getting Started**

**New to this role?** Start here to get up and running quickly.

- **[Getting Started Guide](Getting-Started.md)** - Step-by-step setup, installation, and first playbook
	- Prerequisites and software installation
	- Quick 3-step quick start
	- Environment setup and configuration
	- First playbook creation and execution
	- Verifying successful installation
	- Working with Ansible Vault
	- Troubleshooting common issues
	- Next steps and further learning

### **Understanding the Architecture**

**Understand how the role is structured and designed.**

- **[Core Architecture](Architecture.md)** - Role design, structure, and best practices
	- Role purpose and overview
	- Directory structure and organization
	- Ansible variable precedence and hierarchy
	- Core architecture concepts and patterns
	- Key components and workflows
	- Design patterns demonstrated
	- Best practices implemented
	- Extension points for customization

### **Visual Guides**

**See how the role works with Mermaid diagrams and flowcharts.**

- **[Flowcharts](Flowcharts.md)** - Visual execution flows and decision trees
	- Overall role execution flow
	- Task execution sequence
	- Git clone decision tree
	- Variable resolution flow
	- Environment setup flow
	- Vault decryption flow
	- Module dependencies
	- Error handling flow
	- Data flow visualization

- **[Sequence Diagrams](Sequence-Diagrams.md)** - Detailed interaction sequences
	- Primary Git clone workflow
	- Variable resolution sequence
	- Vault decryption sequence
	- Environment setup sequence
	- Error handling sequence
	- Module dependency sequence
	- Task execution with registered variables
	- Git operation with environment variables
	- Conditional debug output sequence

### **File Reference**

**Detailed documentation of each file and directory.**

- **[File Reference Guide](File-Reference.md)** - Complete file summaries and functionality
	- Directory structure overview
	- Core role files (tasks, defaults, vars, meta)
	- Documentation files (README.md in each directory)
	- Helper scripts (ACTIVATE_SANDBOX_ENV.bash, DECRYPT_VAULTED_ITEMS.py)
	- Configuration files (vault-pw.txt, .gitignore)
	- Root project files
	- File dependencies and relationships
	- Extension points for each file

### **Advanced Usage**

**Learn how to customize, extend, and integrate the role.**

- **[Advanced Usage & Customization](Advanced-Usage.md)** - Extending and customizing the role
	- Extending the role with new functionality
	- Creating custom task files
	- Variable customization patterns
	- Advanced playbook patterns
	- Integration with other Ansible roles
	- Using tags for selective execution
	- Error handling and conditional execution
	- Performance optimization techniques
	- Testing and validation strategies
	- Production deployment patterns

---

## 🗂️ Documentation Structure

```
ans_dev_sandbox_role.wiki/
├── Home.md                    ← You are here
├── Getting-Started.md         ← Start here for quick setup
├── Architecture.md            ← Learn the design
├── Flowcharts.md              ← Visual execution flows
├── Sequence-Diagrams.md       ← Interaction details
├── File-Reference.md          ← File documentation
└── Advanced-Usage.md          ← Customization & extension
```

---

## 🎓 Learning Paths

### **Path 1: Complete Beginner**

1. Read: [Getting Started Guide](Getting-Started.md) - Prerequisites & Setup
2. Read: [Architecture](Architecture.md) - Understand the role structure
3. View: [Flowcharts](Flowcharts.md) - See execution visually
4. Explore: [File Reference](File-Reference.md) - Understand each file
5. Try: Create your first playbook and run it

### **Path 2: Experienced with Ansible**

1. Skim: [Getting Started](Getting-Started.md) - Quick setup
2. Read: [Architecture](Architecture.md) - Design patterns
3. Study: [File Reference](File-Reference.md) - Implementation details
4. Review: [Sequence Diagrams](Sequence-Diagrams.md) - Interaction flows
5. Jump to: [Advanced Usage](Advanced-Usage.md) - Customization

### **Path 3: Integration/Extension Focus**

1. Understand: [Architecture](Architecture.md) - Extension points
2. Study: [Advanced Usage](Advanced-Usage.md) - Customization patterns
3. Reference: [Flowcharts](Flowcharts.md) - Execution flows
4. Review: [File Reference](File-Reference.md) - File dependencies
5. Create custom tasks and variables

### **Path 4: Visual Learner**

1. Start: [Flowcharts](Flowcharts.md) - See the execution flow
2. Study: [Sequence Diagrams](Sequence-Diagrams.md) - Detailed interactions
3. Reference: [Architecture](Architecture.md) - Understanding diagrams
4. Read: [File Reference](File-Reference.md) - Component details
5. Follow: [Getting Started](Getting-Started.md) - Practical application

---

## 🚀 Quick Start (TL;DR)

```bash
# 1. Clone the repository
git clone https://github.com/briankearney/ans_dev_sandbox_role.git
cd ans_dev_sandbox_role

# 2. Activate sandbox environment
source ./ACTIVATE_SANDBOX_ENV.bash

# 3. Create and run a playbook
cat > test.yml << 'EOF'
---
- hosts: localhost
	connection: local
	gather_facts: no
	roles:
		- ans_dev_sandbox_role
EOF

ansible-playbook test.yml
```

---

## 📋 Key Concepts at a Glance

| Concept | Description | See |
|---------|-------------|-----|
| **Role** | Reusable Ansible automation package | [Architecture](Architecture.md) |
| **Tasks** | Individual Ansible operations | [File-Reference.md#tasksmain-yml](File-Reference.md) |
| **Variables** | Configuration values with precedence | [Architecture.md#variable-precedence](Architecture.md) |
| **Vault** | Encrypted secrets management | [Getting-Started.md#working-with-vault](Getting-Started.md) |
| **Tags** | Selective task execution | [Advanced-Usage.md#using-tags](Advanced-Usage.md) |
| **Environment Setup** | Sandbox initialization | [File-Reference.md#activate-sandbox-envbash](File-Reference.md) |
| **Git Integration** | Repository cloning | [Flowcharts.md#git-clone-workflow](Flowcharts.md) |
| **Error Handling** | Failure recovery patterns | [Advanced-Usage.md#error-handling](Advanced-Usage.md) |

---

## 🎯 Common Tasks

### **I want to...**

- **Run the role for the first time**
	→ [Getting Started Guide](Getting-Started.md) - Quick Start section

- **Understand the code structure**
	→ [Architecture](Architecture.md) - Role Structure section

- **See how tasks execute**
	→ [Flowcharts](Flowcharts.md) - Task Execution Sequence

- **Know what each file does**
	→ [File Reference Guide](File-Reference.md)

- **Create a custom task**
	→ [Advanced Usage](Advanced-Usage.md) - Creating Custom Tasks

- **Override default variables**
	→ [Advanced Usage](Advanced-Usage.md) - Variable Customization

- **Integrate with other roles**
	→ [Advanced Usage](Advanced-Usage.md) - Integration with Other Roles

- **Deploy to production**
	→ [Advanced Usage](Advanced-Usage.md) - Production Deployment

- **Debug a problem**
	→ [Getting Started](Getting-Started.md) - Troubleshooting section

- **Decrypt vault secrets**
	→ [Getting Started](Getting-Started.md) - Working with Vault section

---

## 📊 Documentation Features

### **Comprehensive Content**
- ✅ Step-by-step tutorials
- ✅ Visual Mermaid diagrams
- ✅ Code examples for every pattern
- ✅ Best practices and design patterns
- ✅ Troubleshooting guides
- ✅ Advanced usage scenarios
- ✅ Integration patterns

### **Multiple Formats**
- 📖 Detailed markdown documentation
- 📊 Mermaid flowcharts and diagrams
- 💾 YAML code examples
- 🐍 Python script documentation
- 🔧 Bash script explanations

### **Learning Aids**
- 🎯 Quick reference tables
- 🗂️ Clear directory structure
- 📋 Step-by-step procedures
- 🔗 Cross-linked references
- 💡 Best practices highlighted

---

## 🔍 Technology Stack

- **Ansible**: 2.9+ (Infrastructure as Code)
- **Python**: 3.10+ (Automation & scripting)
- **Bash**: Shell scripting (Environment setup)
- **Git**: Version control (Repository operations)
- **YAML**: Configuration language (Playbooks & roles)
- **Ansible Vault**: Secrets encryption
- **Mermaid**: Diagram generation (Documentation)

---

## 📞 Support & Resources

### **Documentation Resources**
- [Official Ansible Documentation](https://docs.ansible.com/)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [GitHub Repository](https://github.com/briankearney/ans_dev_sandbox_role)
- [Git Documentation](https://git-scm.com/doc)
- [Python Documentation](https://docs.python.org/3/)

### **Related Concepts**
- Infrastructure as Code (IaC)
- Configuration Management
- Continuous Integration/Deployment (CI/CD)
- DevOps Practices
- Secrets Management

---

## 📝 Document Map

```mermaid
graph TD
		Home["🏠 Home<br/>(You are here)"]
    
		Home --> GS["🚀 Getting Started<br/>Setup & first playbook"]
		Home --> Arch["🏗️ Architecture<br/>Design & structure"]
		Home --> Flow["📊 Flowcharts<br/>Execution flows"]
		Home --> Seq["🔄 Sequence Diagrams<br/>Interactions"]
		Home --> File["📄 File Reference<br/>File documentation"]
		Home --> Adv["⚙️ Advanced Usage<br/>Customization"]
    
		GS --> Q1["✓ Prerequisites"]
		GS --> Q2["✓ Installation"]
		GS --> Q3["✓ First Playbook"]
		GS --> Q4["✓ Troubleshooting"]
    
		Arch --> A1["✓ Role Structure"]
		Arch --> A2["✓ Variables"]
		Arch --> A3["✓ Patterns"]
    
		Flow --> F1["✓ Execution"]
		Flow --> F2["✓ Decision Trees"]
		Flow --> F3["✓ Data Flow"]
    
		Seq --> S1["✓ Git Workflow"]
		Seq --> S2["✓ Variable Resolution"]
		Seq --> S3["✓ Vault Ops"]
    
		File --> C1["✓ Task Files"]
		File --> C2["✓ Variable Files"]
		File --> C3["✓ Scripts"]
    
		Adv --> E1["✓ Extending"]
		Adv --> E2["✓ Custom Tasks"]
		Adv --> E3["✓ Integration"]
		Adv --> E4["✓ Production"]
    
		style Home fill:#e1f5ff,stroke:#01579b,stroke-width:3px
		style GS fill:#f3e5f5,stroke:#4a148c
		style Arch fill:#e8f5e9,stroke:#1b5e20
		style Flow fill:#fff3e0,stroke:#e65100
		style Seq fill:#fce4ec,stroke:#880e4f
		style File fill:#f1f8e9,stroke:#33691e
		style Adv fill:#e0f2f1,stroke:#004d40
```

---

## ✨ Next Steps

1. **Choose your learning path** - Pick one from the sections above
2. **Start with Getting Started** - Most users should start here
3. **Reference Architecture** - Understand the design
4. **Study Examples** - Follow code examples in Advanced Usage
5. **Build Your Playbooks** - Create your own automation
6. **Extend the Role** - Customize for your needs

---

**Happy learning! 🎉**

Start with the **[Getting Started Guide](Getting-Started.md)** for setup instructions and your first playbook.

*** End Patch

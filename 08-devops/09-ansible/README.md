# Ansible

Ansible is an open-source automation and configuration management platform used to automate infrastructure administration, application deployment, system configuration, and operational tasks.

It allows administrators and engineers to manage multiple servers consistently through declarative automation files called playbooks.

Ansible uses SSH for managing most Linux and Unix systems and WinRM or other supported connection methods for Windows systems.

Unlike traditional configuration management systems that require agents installed on managed machines, Ansible generally uses an agentless architecture.

# 🗁 What Is Ansible?

Ansible is an Infrastructure as Code (IaC) and automation tool that helps teams define and execute repeatable infrastructure operations.

It can automate tasks such as:

* Installing and updating software packages.
* Creating users and managing permissions.
* Configuring servers and services.
* Deploying web applications.
* Managing files and directories.
* Configuring firewalls and networking.
* Managing cloud infrastructure.
* Performing system maintenance.
* Orchestrating multi-server deployments.

Instead of manually executing commands on individual servers, engineers define automation tasks once and execute them across multiple managed hosts.

# 🗁 Why Ansible Is Used

Managing infrastructure manually becomes difficult as the number of servers increases.

Consider an environment with 50 Linux servers.

An administrator needs to:

1. Install Nginx.
2. Configure the service.
3. Create application directories.
4. Deploy application files.
5. Start the service.
6. Verify that the service is running.

Performing these tasks manually on every server is time-consuming and introduces configuration inconsistencies.

Ansible automates the entire process through reusable playbooks.

# 🗁 Ansible Architecture

Ansible commonly uses a control node to manage multiple remote hosts.

```mermaid
flowchart TD
    A["Ansible Control Node"] --> B["Inventory"]
    A --> C["Playbooks"]
    A --> D["Modules"]

    B --> E["Managed Nodes"]
    C --> F["Task Execution"]
    D --> F

    F --> G["SSH Connection"]
    G --> H["Linux Managed Nodes"]
    G --> I["Unix Managed Nodes"]
    G --> J["Network Devices"]

    H --> K["Execute Tasks"]
    I --> K
    J --> K

    K --> L["Configuration Management"]
    K --> M["Application Deployment"]
    K --> N["System Automation"]

    L --> O["Automation Results"]
    M --> O
    N --> O
```

The main architectural components are:

**Control Node**

The machine where Ansible is installed and automation commands are executed.

**Managed Nodes**

Remote servers and devices that Ansible manages.

**Inventory**

A list of managed hosts and their associated configuration variables.

**Playbooks**

YAML files that define automation tasks and execution workflows.

**Modules**

Reusable units of code that perform specific operations on managed hosts.

**Plugins**

Components that extend Ansible functionality, including connection handling, callbacks, inventory processing, and other execution behavior.

# 🗁 How Ansible Works

Ansible follows a controller-based execution model.

```mermaid
flowchart TD
    A["Administrator"] --> B["Ansible Control Node"]
    B --> C["Read Inventory"]
    C --> D["Load Playbook"]
    D --> E["Execute Tasks"]
    E --> F["Connect to Managed Nodes"]
    F --> G["Run Modules"]
    G --> H["Return Results"]
    H --> I["Display Execution Summary"]
```

A typical execution process:

1. An administrator writes an inventory file.
2. An automation playbook defines the desired operations.
3. Ansible reads the inventory and playbook.
4. Ansible connects to managed hosts.
5. Required modules execute on remote systems.
6. Results are returned to the control node.
7. Ansible displays task results and execution status.

For Linux systems, SSH is the most common connection method.

# 🗁 Ansible Agentless Architecture

Ansible is generally agentless.

This means managed Linux hosts do not normally require a permanently installed Ansible agent.

Instead, Ansible connects to remote machines using SSH and executes the required modules.

Advantages include:

* No persistent management agent to maintain.
* Simpler deployment architecture.
* Reduced software requirements on managed hosts.
* Easier integration with existing infrastructure.
* Centralized automation management.

Managed nodes still need appropriate access, compatible Python support for most POSIX modules, and any required system dependencies.

# 🗁 Ansible vs Traditional Configuration Management

Traditional configuration management platforms may use persistent agents that communicate with a central server.

Ansible generally executes automation remotely when required.

| Feature | Ansible | Agent-based systems |
|---|---|---|
| Architecture | Generally agentless | Usually agent-based |
| Linux connection | SSH | Agent communication |
| Configuration format | YAML | Tool-dependent |
| Learning curve | Relatively straightforward | Varies |
| Execution model | Push by default | Often pull or centralized |
| Remote management | Yes | Yes |
| Extensibility | Modules and plugins | Tool-dependent |

Ansible also supports pull-based execution through mechanisms such as Ansible Pull.

# 🗁 Ansible Use Cases

**Server Provisioning**

Automate the installation and configuration of operating systems and server packages.

**Configuration Management**

Maintain consistent settings across development, staging, and production servers.

**Application Deployment**

Deploy application releases, update configuration files, and restart services.

**Cloud Automation**

Manage resources and services across supported cloud platforms.

**Network Automation**

Configure supported routers, switches, firewalls, and network appliances.

**Security Automation**

Apply security configurations, manage users, enforce policies, and automate compliance checks.

**Orchestration**

Coordinate complex workflows involving multiple servers and infrastructure components.

# 🗁 Ansible Core Components

| Component | Description |
|---|---|
| Control Node | Executes Ansible automation. |
| Managed Node | System being managed. |
| Inventory | Defines managed hosts and groups. |
| Playbook | Defines automation workflows. |
| Play | Maps tasks to selected hosts. |
| Task | Represents an individual automation operation. |
| Module | Performs a specific operation. |
| Role | Organizes reusable automation content. |
| Variable | Stores configurable values. |
| Handler | Executes tasks when notified by other tasks. |
| Plugin | Extends Ansible functionality. |
| Collection | Packages reusable Ansible content. |

# 🗁 Ansible Directory Structure

A simple Ansible project may use the following structure:

```text
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       └── webservers.yml
├── playbooks/
│   └── site.yml
├── roles/
│   └── nginx/
│       ├── tasks/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── templates/
│       ├── files/
│       ├── vars/
│       ├── defaults/
│       └── meta/
└── requirements.yml
```

Each directory has a specific responsibility.

* `ansible.cfg`: Project-level Ansible configuration.
* `inventory/`: Managed host definitions and inventory variables.
* `playbooks/`: Automation playbooks.
* `roles/`: Reusable automation components.
* `requirements.yml`: External role or collection dependencies.

# 🗁 Ansible Playbook Example

A playbook defines a sequence of tasks to execute against selected managed hosts.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Update package cache
      ansible.builtin.apt:
        update_cache: true

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

This playbook:

1. Targets hosts in the `webservers` group.
2. Executes tasks with privilege escalation.
3. Updates the package cache.
4. Installs Nginx.
5. Starts and enables the Nginx service.

The example uses Debian-based package management.

# 🗁 Ansible Inventory Example

An inventory defines the systems Ansible manages.

Example `inventory/hosts.ini`:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[production:children]
webservers
databases
```

Test connectivity:

```bash
ansible all -i inventory/hosts.ini -m ansible.builtin.ping
```

Ansible uses the inventory to identify which hosts should receive automation tasks.

# 🗁 Ansible Execution Example

Run an individual playbook:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/site.yml
```

Check connectivity:

```bash
ansible all -i inventory/hosts.ini -m ansible.builtin.ping
```

Execute a command remotely:

```bash
ansible webservers \
  -i inventory/hosts.ini \
  -m ansible.builtin.command \
  -a "uptime"
```

Check syntax:

```bash
ansible-playbook --syntax-check playbooks/site.yml
```

Run a playbook in check mode:

```bash
ansible-playbook --check \
  -i inventory/hosts.ini \
  playbooks/site.yml
```

Check mode simulates supported changes rather than applying them. Not every module supports complete check-mode behavior.

# 🗁 Ansible Idempotency

Idempotency is one of Ansible's most important concepts.

An operation is idempotent when repeatedly executing it with the same desired inputs does not create additional unintended changes.

Example:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

The task ensures Nginx is installed.

If Nginx is already installed, Ansible generally reports that no change is required.

Similarly:

```yaml
- name: Ensure Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
```

The task ensures the service is running.

Idempotency makes automation predictable and safe to execute repeatedly.

Not every Ansible module or command is inherently idempotent. The automation author must choose suitable modules and design tasks carefully.

# 🗁 Ansible Advantages

* Agentless architecture for common Linux management.
* YAML-based playbook syntax.
* SSH-based remote execution.
* Easy integration with existing infrastructure.
* Reusable roles and collections.
* Large ecosystem of modules and plugins.
* Support for Linux, Windows, cloud, and network automation.
* Idempotent configuration management.
* Suitable for small and large infrastructure environments.
* Integration with CI/CD pipelines.

# 🗁 Ansible Limitations

* Large inventories and complex playbooks require careful organization.
* YAML indentation mistakes can cause syntax errors.
* SSH connectivity and authentication must be configured correctly.
* Some modules require Python or additional dependencies on managed hosts.
* Complex execution workflows can become difficult to maintain without roles.
* Check mode does not accurately simulate every module operation.
* Parallel execution and orchestration require resource planning.
* Secrets must be protected through appropriate mechanisms such as Ansible Vault.

# 🗁 Ansible vs Terraform

Ansible and Terraform are both widely used in DevOps environments, but they solve different infrastructure problems.

| Feature | Ansible | Terraform |
|---|---|---|
| Primary purpose | Configuration management and automation | Infrastructure provisioning and lifecycle management |
| Language | YAML | HCL |
| Architecture | Generally agentless | Provider-based |
| State management | No Terraform-style resource state model | Central state management |
| Main execution | Playbooks | Plan and apply |
| Typical operations | Install packages, configure services | Create networks, instances, databases |
| Idempotency | Module and task dependent | Desired infrastructure reconciliation |
| Infrastructure provisioning | Supported | Core capability |

A common workflow uses Terraform to provision infrastructure and Ansible to configure the resulting servers.

```mermaid
flowchart TD
    A["Terraform"] --> B["Provision Infrastructure"]
    B --> C["Create Virtual Machines"]
    C --> D["Ansible"]
    D --> E["Install Software"]
    E --> F["Configure Services"]
    F --> G["Deploy Applications"]
```

# 🗁 Ansible Best Practices

* Use inventory groups to organize managed hosts.
* Prefer built-in Ansible modules over raw shell commands.
* Write idempotent tasks.
* Organize reusable automation into roles.
* Store sensitive values using Ansible Vault or another secrets-management system.
* Use descriptive playbook and task names.
* Keep environment-specific variables separate.
* Validate playbooks before execution.
* Use check mode where supported.
* Apply least-privilege access.
* Test automation in development environments before production.
* Pin and manage collection dependencies.
* Keep playbooks version-controlled.

# 🗁 Learning Path

The recommended learning sequence for this Ansible curriculum is:

1. Ansible fundamentals.
2. Installation and environment setup.
3. Inventory management.
4. Ansible configuration.
5. Ad-hoc commands.
6. Playbooks and tasks.
7. Variables and conditionals.
8. Handlers and templates.
9. Roles and reusable automation.
10. Advanced features, including Vault and error handling.

Understanding these concepts provides the foundation for automating real-world infrastructure.

# 🗁 Summary

Ansible is an automation and configuration management platform that simplifies infrastructure administration.

Its major concepts include:

* Control nodes and managed nodes.
* Agentless remote execution.
* SSH-based Linux management.
* Inventory management.
* YAML-based playbooks.
* Modules and plugins.
* Roles and collections.
* Idempotent automation.
* Infrastructure orchestration.
* CI/CD integration.

Ansible helps organizations replace repetitive manual administration with consistent, reusable, and maintainable automation.

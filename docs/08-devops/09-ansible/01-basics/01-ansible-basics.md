# Ansible Basics

Ansible is an automation platform used to configure systems, manage infrastructure, deploy applications, and execute operational tasks across multiple machines.

Understanding Ansible fundamentals is essential before working with inventories, playbooks, roles, and advanced automation workflows.

This document covers Ansible's basic concepts, execution model, commands, modules, configuration, and practical usage.

# 🗁 Ansible Command-Line Tools

Ansible provides several command-line tools for different automation tasks.

| Command | Purpose |
|---|---|
| `ansible` | Executes ad-hoc commands against managed hosts. |
| `ansible-playbook` | Executes Ansible playbooks. |
| `ansible-inventory` | Displays and validates inventory information. |
| `ansible-config` | Inspects and manages Ansible configuration. |
| `ansible-doc` | Displays documentation for modules and plugins. |
| `ansible-galaxy` | Manages roles and collections. |
| `ansible-vault` | Encrypts and decrypts sensitive data. |
| `ansible-pull` | Retrieves and executes automation from a repository. |

Check the installed version:

```bash
ansible --version
```

Display available command-line options:

```bash
ansible --help
```

# 🗁 Control Node and Managed Nodes

Ansible uses a control-node architecture.

**Control Node**

The machine where Ansible is installed and commands are executed.

Responsibilities include:

* Maintaining inventories.
* Storing playbooks.
* Managing credentials.
* Executing automation.
* Collecting execution results.

**Managed Nodes**

The remote machines controlled by Ansible.

Examples include:

* Linux servers.
* Windows servers.
* Virtual machines.
* Network devices.
* Cloud instances.

A typical environment:

```text
ansible-project/
│
├── Control Node
│   ├── Ansible
│   ├── Inventory
│   └── Playbooks
│
└── Managed Nodes
    ├── Web Server 1
    ├── Web Server 2
    └── Database Server
```

# 🗁 Ansible Execution Model

Ansible normally uses a push-based execution model.

The control node initiates connections to managed nodes and executes automation tasks.

```mermaid
flowchart TD
    A["Ansible Control Node"] --> B["Load Inventory"]
    B --> C["Select Target Hosts"]
    C --> D["Establish Connection"]
    D --> E["Transfer and Execute Module"]
    E --> F["Managed Node Performs Operation"]
    F --> G["Return Execution Result"]
    G --> H["Display Result"]
```

For Linux and Unix systems, SSH is the standard connection method.

For Windows systems, Ansible commonly uses WinRM or supported SSH connections.

# 🗁 Ansible Agentless Architecture

Ansible is generally agentless.

Managed Linux systems do not normally need a continuously running Ansible agent.

Instead, Ansible connects to remote systems when automation is executed.

For most POSIX modules, managed nodes need Python and any required module dependencies.

Some modules can operate without Python, depending on their implementation and connection method.

# 🗁 Ansible Inventory Basics

Inventory defines the managed hosts and their groups.

Ansible supports several inventory formats, including:

* INI.
* YAML.
* Dynamic inventory sources.

Example `inventory.ini`:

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

Display inventory hosts:

```bash
ansible-inventory -i inventory.ini --list
```

Display the inventory graph:

```bash
ansible-inventory -i inventory.ini --graph
```

Test connectivity:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

The `ping` module checks whether Ansible can communicate with a managed node and execute the module. It is not an ICMP network ping.

# 🗁 Ansible Modules

Modules are reusable units of code that perform specific operations.

Examples include:

| Module | Purpose |
|---|---|
| `ansible.builtin.ping` | Tests Ansible connectivity. |
| `ansible.builtin.command` | Executes commands without a shell. |
| `ansible.builtin.shell` | Executes commands through a shell. |
| `ansible.builtin.copy` | Copies files to managed nodes. |
| `ansible.builtin.file` | Manages files, directories, and permissions. |
| `ansible.builtin.apt` | Manages Debian-based packages. |
| `ansible.builtin.dnf` | Manages DNF packages. |
| `ansible.builtin.service` | Manages services. |
| `ansible.builtin.user` | Manages user accounts. |
| `ansible.builtin.group` | Manages groups. |

Module documentation:

```bash
ansible-doc ansible.builtin.copy
```

List available modules:

```bash
ansible-doc -l
```

# 🗁 Ansible Ad-Hoc Commands

Ad-hoc commands execute individual tasks without creating a playbook.

General syntax:

```bash
ansible HOST_PATTERN -i INVENTORY -m MODULE -a "ARGUMENTS"
```

Example:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

Check server uptime:

```bash
ansible webservers \
  -i inventory.ini \
  -m ansible.builtin.command \
  -a "uptime"
```

Check disk usage:

```bash
ansible all \
  -i inventory.ini \
  -m ansible.builtin.command \
  -a "df -h"
```

Check memory:

```bash
ansible all \
  -i inventory.ini \
  -m ansible.builtin.command \
  -a "free -h"
```

Ad-hoc commands are useful for quick operational tasks, while playbooks are better for repeatable and complex automation.

# 🗁 Ansible Playbooks

A playbook is a YAML file that defines automation instructions.

A playbook contains one or more plays.

Each play specifies:

* Target hosts.
* Execution privileges.
* Variables.
* Tasks.
* Handlers.
* Other execution settings.

Example `site.yml`:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Execute:

```bash
ansible-playbook -i inventory.ini site.yml
```

Validate syntax:

```bash
ansible-playbook --syntax-check site.yml
```

# 🗁 YAML Basics for Ansible

Ansible playbooks use YAML syntax.

YAML represents structured data using indentation, key-value pairs, lists, and nested objects.

Example:

```yaml
---
name: Web Server
port: 80
enabled: true

packages:
  - nginx
  - curl
  - git

server:
  hostname: web01
  environment: production
```

Important YAML rules:

* Use spaces instead of tabs for indentation.
* Maintain consistent indentation levels.
* Use a colon to separate keys and values.
* Use hyphens for list items.
* Quote strings when necessary.
* Use `true` and `false` for Boolean values.
* Use `---` as an optional document-start marker.

Incorrect indentation can cause YAML parsing errors or unexpected data structures.

# 🗁 Ansible Variables

Variables make automation reusable and configurable.

Example:

```yaml
---
- name: Configure Application Server
  hosts: webservers

  vars:
    package_name: nginx
    service_name: nginx

  tasks:
    - name: Install package
      ansible.builtin.apt:
        name: "{{ package_name }}"
        state: present

    - name: Start service
      ansible.builtin.service:
        name: "{{ service_name }}"
        state: started
```

Variables can be defined in multiple places, including:

* Playbooks.
* Inventory files.
* Group variables.
* Host variables.
* Role defaults.
* Role variables.
* Command-line arguments.

Ansible variable precedence determines which value takes effect when the same variable is defined in multiple locations.

# 🗁 Privilege Escalation

Ansible can execute tasks with elevated privileges using `become`.

Example:

```yaml
---
- name: Configure Linux Server
  hosts: all
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

Execute a playbook with privilege escalation:

```bash
ansible-playbook -i inventory.ini site.yml --become
```

Specify the privilege escalation user:

```bash
ansible-playbook -i inventory.ini site.yml \
  --become \
  --become-user root
```

For privilege escalation that requires a password:

```bash
ansible-playbook -i inventory.ini site.yml --ask-become-pass
```

The remote connection user and the privilege escalation user are separate concepts.

# 🗁 Ansible Configuration

Ansible configuration controls default execution behavior.

The main configuration file is:

```text
ansible.cfg
```

Example:

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ansible
host_key_checking = True
timeout = 30
forks = 10
```

Run a command using the configuration:

```bash
ansible all -m ansible.builtin.ping
```

Ansible searches for configuration files according to its configuration discovery rules.

Inspect the active configuration file:

```bash
ansible --version
```

Display configuration settings:

```bash
ansible-config list
```

Show the effective configuration:

```bash
ansible-config dump --only-changed
```

# 🗁 Ansible Connection Basics

Ansible needs a connection method to access managed systems.

For Linux systems, SSH is commonly used.

Example inventory:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ansible
web2 ansible_host=192.168.1.11 ansible_user=ansible
```

Use an SSH private key:

```ini
[webservers:vars]
ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
```

Test connectivity:

```bash
ansible webservers -m ansible.builtin.ping
```

The remote account must have appropriate permissions and the SSH key must be accepted by the managed hosts.

# 🗁 Ansible Execution Options

Ansible provides useful command-line options for controlling execution.

| Option | Purpose |
|---|---|
| `-i` | Specifies an inventory source. |
| `-m` | Specifies a module. |
| `-a` | Supplies module arguments. |
| `-u` | Specifies the remote connection user. |
| `-b` | Enables privilege escalation. |
| `-K` | Prompts for a privilege escalation password. |
| `-k` | Prompts for an SSH connection password. |
| `-l` | Limits execution to selected hosts. |
| `-f` | Controls the number of parallel forks. |
| `-v` | Increases output verbosity. |
| `--check` | Runs supported tasks in check mode. |
| `--diff` | Displays supported file differences. |

Examples:

Run against a specific host:

```bash
ansible web1 -i inventory.ini -m ansible.builtin.ping
```

Limit a playbook to one host:

```bash
ansible-playbook -i inventory.ini site.yml --limit web1
```

Increase verbosity:

```bash
ansible-playbook -i inventory.ini site.yml -vvv
```

Execute with five parallel forks:

```bash
ansible-playbook -i inventory.ini site.yml -f 5
```

# 🗁 Ansible Check Mode

Check mode simulates changes for modules that support it.

Example:

```bash
ansible-playbook -i inventory.ini site.yml --check
```

It helps administrators inspect potential changes before applying them.

Use check mode with diff output:

```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```

Check mode is not a complete simulation of every possible operation. Some tasks depend on previous tasks or actual remote changes and may behave differently.

# 🗁 Ansible Execution Results

Ansible reports task results using several common status indicators.

| Status | Meaning |
|---|---|
| `ok` | Task completed without changing the target system. |
| `changed` | Task modified the target system. |
| `failed` | Task execution failed. |
| `skipped` | Task was not executed. |
| `unreachable` | Ansible could not connect to the managed host. |
| `rescued` | A failure was handled through a rescue block. |
| `ignored` | A failure was ignored by task configuration. |

Example:

```text
PLAY [Configure Web Servers]

TASK [Install Nginx]
changed: [web1]
ok: [web2]

TASK [Start Nginx]
ok: [web1]
ok: [web2]

PLAY RECAP
web1 : ok=2 changed=1 unreachable=0 failed=0
web2 : ok=2 changed=0 unreachable=0 failed=0
```

These results help identify which systems changed and which operations failed.

# 🗁 Ansible Idempotency Basics

Idempotency ensures that repeatedly executing automation with the same desired inputs does not produce additional unintended changes.

Example:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

First execution:

```text
changed: [web1]
```

Second execution, assuming the system remains in the desired state:

```text
ok: [web1]
```

This is a key reason to prefer dedicated Ansible modules over arbitrary shell commands.

For operations that must execute every time, use appropriate task design rather than assuming every task is automatically idempotent.

# 🗁 Ansible Facts

Facts are information gathered from managed nodes.

They describe properties of the remote systems, such as:

* Operating system.
* Hostname.
* IP addresses.
* CPU information.
* Memory.
* Network interfaces.
* Filesystem information.

Example:

```yaml
---
- name: Display Server Information
  hosts: all

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        var: ansible_hostname

    - name: Display operating system
      ansible.builtin.debug:
        var: ansible_distribution
```

Facts are commonly gathered automatically at the beginning of a play when fact gathering is enabled.

Gather facts explicitly:

```yaml
- name: Gather Server Facts
  hosts: all
  gather_facts: true

  tasks:
    - name: Show operating system
      ansible.builtin.debug:
        var: ansible_distribution
```

# 🗁 Ansible Documentation

Ansible provides built-in documentation for modules, plugins, and other components.

Display module documentation:

```bash
ansible-doc ansible.builtin.apt
```

Display plugin documentation:

```bash
ansible-doc -t connection ssh
```

List available modules:

```bash
ansible-doc -l
```

Search module names:

```bash
ansible-doc -l | grep service
```

Official documentation:

* [Ansible Documentation](https://docs.ansible.com/)
* [Ansible Module Index](https://docs.ansible.com/ansible/latest/collections/index_module.html)
* [Ansible Configuration Settings](https://docs.ansible.com/ansible/latest/reference_appendices/config.html)

# 🗁 Practical Example

Create a small Ansible project that installs and starts Nginx on two Linux servers.

Project structure:

```text
ansible-basics-lab/
├── ansible.cfg
├── inventory.ini
└── site.yml
```

**ansible.cfg**

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ansible
host_key_checking = True
```

**inventory.ini**

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11
```

**site.yml**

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

    - name: Start and enable Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Verify Nginx package
      ansible.builtin.command:
        cmd: nginx -v
      register: nginx_version
      changed_when: false

    - name: Display Nginx version
      ansible.builtin.debug:
        var: nginx_version.stderr
```

Validate the inventory:

```bash
ansible-inventory --graph
```

Test connectivity:

```bash
ansible webservers -m ansible.builtin.ping
```

Validate the playbook:

```bash
ansible-playbook --syntax-check site.yml
```

Preview supported changes:

```bash
ansible-playbook site.yml --check
```

Execute:

```bash
ansible-playbook site.yml
```

Verify the Nginx version on the managed servers:

```bash
ansible webservers \
  -m ansible.builtin.command \
  -a "nginx -v"
```

The example assumes both servers use Debian-based Linux distributions, have valid SSH access, and permit the required privilege escalation.

# 🗁 Summary

Ansible fundamentals provide the foundation for infrastructure automation.

Important concepts include:

* Control nodes and managed nodes.
* Agentless remote execution.
* Inventory and host groups.
* Ad-hoc commands.
* Modules and playbooks.
* YAML syntax.
* Variables and facts.
* SSH connectivity.
* Privilege escalation.
* Ansible configuration.
* Check mode and execution results.
* Idempotent automation.

Understanding these concepts makes it easier to build reusable automation and manage infrastructure consistently.

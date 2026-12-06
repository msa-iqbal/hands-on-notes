# Ansible Configuration

Ansible configuration controls how Ansible behaves when executing commands, connecting to managed hosts, loading inventories, running playbooks, and managing automation tasks.

Ansible provides configurable settings that allow administrators to customize its execution environment.

These settings can control:

* Default inventory locations.
* Remote connection behavior.
* SSH configuration.
* Privilege escalation.
* Parallel execution.
* Logging.
* Roles and collections paths.
* Fact gathering.
* Host key checking.
* Retry behavior.

Understanding Ansible configuration is essential for building consistent and maintainable automation environments.

# 🗁 Ansible Configuration File

Ansible uses a configuration file named:

```text
ansible.cfg
```

The configuration file contains settings organized into sections.

Example:

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
host_key_checking = True
forks = 10

[privilege_escalation]
become = False
become_method = sudo
become_user = root
```

The `[defaults]` section contains general Ansible settings.

The `[privilege_escalation]` section controls privilege escalation behavior.

# 🗁 Configuration File Locations

Ansible searches for configuration files in a specific order.

The supported locations are:

1. Path specified by the `ANSIBLE_CONFIG` environment variable.
2. `ansible.cfg` in the current directory.
3. `~/.ansible.cfg` in the user's home directory.
4. `/etc/ansible/ansible.cfg` as the system-wide configuration.

Ansible uses the first configuration file it finds.

Example project structure:

```text
ansible-project/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   └── site.yml
└── roles/
```

When executed from the project directory, Ansible can automatically load the project's `ansible.cfg`.

# 🗁 Creating a Project Configuration

Create a configuration file:

```bash
touch ansible.cfg
```

Add the following settings:

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
private_key_file = ~/.ssh/ansible_ed25519
host_key_checking = True
retry_files_enabled = False
forks = 10
```

This configuration establishes common defaults for the project.

Ansible uses the configured inventory, remote username, and SSH private key when connecting to managed hosts.

# 🗁 Viewing Active Configuration

Use the `ansible-config` command to inspect configuration settings.

Display the active configuration:

```bash
ansible-config dump
```

Display settings with their source information:

```bash
ansible-config dump --only-changed
```

Display all configuration options:

```bash
ansible-config list
```

Display configuration file paths and search information:

```bash
ansible-config --version
```

The output of `ansible-config dump` helps identify which values are currently active.

# 🗁 Validating Configuration

Validate an Ansible configuration file:

```bash
ansible-config validate
```

This checks the configuration file for valid settings and values.

You can also inspect a specific configuration option:

```bash
ansible-config dump | grep DEFAULT_REMOTE_USER
```

For example:

```bash
ansible-config dump | grep DEFAULT_FORKS
```

These commands are useful when troubleshooting unexpected configuration behavior.

# 🗁 Important Configuration Sections

Ansible configuration is organized into sections.

Common sections include:

| Section | Purpose |
|---|---|
| `[defaults]` | General Ansible behavior. |
| `[privilege_escalation]` | Privilege escalation settings. |
| `[ssh_connection]` | SSH connection behavior. |
| `[persistent_connection]` | Persistent connection settings. |
| `[colors]` | Terminal output colors. |

Not every project needs to configure all sections.

# 🗁 Default Settings

The `[defaults]` section controls general Ansible behavior.

Example:

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
forks = 20
timeout = 30
host_key_checking = True
retry_files_enabled = False
log_path = ./ansible.log
roles_path = ./roles
collections_path = ./collections
```

Important options:

| Option | Description |
|---|---|
| `inventory` | Default inventory source. |
| `remote_user` | Default remote SSH username. |
| `forks` | Maximum number of parallel worker processes. |
| `timeout` | Connection timeout. |
| `host_key_checking` | Controls SSH host key verification. |
| `log_path` | Ansible log file location. |
| `roles_path` | Locations where Ansible searches for roles. |
| `collections_path` | Locations where Ansible searches for collections. |
| `retry_files_enabled` | Controls creation of retry files for failed hosts. |
| `gathering` | Controls fact-gathering behavior. |

# 🗁 Inventory Configuration

The `inventory` setting specifies the default inventory source.

Example:

```ini
[defaults]
inventory = ./inventory/production/hosts.ini
```

Ansible automatically uses this inventory when commands do not provide another inventory source.

Override the configured inventory from the command line:

```bash
ansible all -i inventory/staging/hosts.ini -m ansible.builtin.ping
```

The command-line inventory option takes precedence over the configured default.

# 🗁 Remote User Configuration

The `remote_user` setting defines the default account used for remote connections.

Example:

```ini
[defaults]
remote_user = ubuntu
```

Ansible attempts to connect to managed hosts using the `ubuntu` account.

A different user can be specified in the inventory:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=admin
```

It can also be specified in a playbook:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  remote_user: deploy

  tasks:
    - name: Display current user
      ansible.builtin.command: whoami
      changed_when: false
```

# 🗁 Parallel Execution with Forks

The `forks` setting controls how many worker processes Ansible can use to execute tasks across managed hosts simultaneously.

Example:

```ini
[defaults]
forks = 20
```

If the inventory contains many hosts, increasing the fork count can improve execution time.

Example:

```text
20 managed hosts
forks = 5
```

Ansible can process hosts in batches using its available worker processes.

The actual execution time depends on network latency, task duration, remote resources, and connection limits.

Choose a suitable value based on infrastructure capacity.

# 🗁 Connection Timeout

The `timeout` setting controls the connection timeout for connection-related operations.

Example:

```ini
[defaults]
timeout = 30
```

This configures a 30-second timeout.

A longer timeout may be appropriate for slow or distant infrastructure.

A shorter timeout can help automation fail faster when hosts are unreachable.

# 🗁 SSH Host Key Checking

SSH host key checking verifies the identity of a remote SSH server.

Ansible enables host key checking by default.

Example:

```ini
[defaults]
host_key_checking = True
```

When a remote host's key is unknown or has changed, SSH may refuse the connection until the key is verified.

This helps prevent connections to unexpected or impersonated hosts.

For controlled temporary environments, host key checking can be disabled:

```ini
[defaults]
host_key_checking = False
```

Disabling host key checking removes an important SSH identity verification mechanism. Production environments should generally keep it enabled.

# 🗁 Logging Configuration

Ansible can write execution logs to a file.

Example:

```ini
[defaults]
log_path = ./logs/ansible.log
```

Create the directory first:

```bash
mkdir -p logs
```

Run a playbook:

```bash
ansible-playbook site.yml
```

Ansible writes supported execution log information to the configured file.

Protect log files because they may contain infrastructure details and task output.

Avoid exposing passwords, tokens, and other secrets through task output or logging.

# 🗁 Retry File Configuration

Ansible can generate retry files for hosts that fail during playbook execution.

Retry files contain the names of failed hosts and can be used for targeted reruns.

Enable retry files:

```ini
[defaults]
retry_files_enabled = True
```

Disable retry files:

```ini
[defaults]
retry_files_enabled = False
```

Retry files are optional. In modern automation workflows, explicit host targeting and controlled reruns are often easier to maintain.

# 🗁 Roles and Collections Paths

Ansible searches configured paths to locate reusable roles and collections.

Example:

```ini
[defaults]
roles_path = ./roles:/usr/share/ansible/roles
collections_path = ./collections:~/.ansible/collections:/usr/share/ansible/collections
```

Multiple paths are separated using the operating system's path separator.

On Linux, this is a colon (`:`).

Project-local paths make automation dependencies easier to organize and manage.

# 🗁 Privilege Escalation Configuration

Privilege escalation allows Ansible to execute tasks with elevated permissions.

The `[privilege_escalation]` section controls default escalation behavior.

Example:

```ini
[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Important options:

| Option | Description |
|---|---|
| `become` | Enables privilege escalation by default. |
| `become_method` | Specifies the escalation mechanism. |
| `become_user` | Specifies the target user. |
| `become_ask_pass` | Controls whether Ansible prompts for the escalation password. |

Privilege escalation can also be configured at playbook or task level.

Example:

```yaml
---
- name: Install System Packages
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

# 🗁 SSH Connection Configuration

The `[ssh_connection]` section controls SSH-specific connection behavior.

Example:

```ini
[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

Important options:

| Option | Description |
|---|---|
| `ssh_args` | Additional arguments passed to SSH. |
| `pipelining` | Reduces some remote connection operations. |
| `control_path_dir` | Directory for SSH control socket files. |
| `retries` | Number of connection attempts in supported SSH connection workflows. |

SSH multiplexing can reuse an existing SSH connection for multiple operations.

This can reduce connection overhead when Ansible executes many tasks against the same host.

# 🗁 SSH Pipelining

Pipelining reduces the number of SSH operations needed to execute certain Ansible modules.

Enable it:

```ini
[ssh_connection]
pipelining = True
```

Pipelining can improve performance by sending module execution content through an existing SSH connection.

It may require compatible remote privilege escalation configuration, particularly when using sudo with options that require a terminal.

Test it in the target environment before enabling it broadly.

# 🗁 Environment Variables

Ansible supports environment variables for configuration.

They use the `ANSIBLE_` prefix.

Examples:

```bash
export ANSIBLE_CONFIG=./ansible.cfg
export ANSIBLE_INVENTORY=./inventory/hosts.ini
export ANSIBLE_REMOTE_USER=ubuntu
export ANSIBLE_FORKS=20
```

Execute Ansible:

```bash
ansible all -m ansible.builtin.ping
```

Environment variables can override corresponding configuration file settings.

View a variable:

```bash
echo "$ANSIBLE_CONFIG"
```

Remove a variable:

```bash
unset ANSIBLE_CONFIG
```

Environment variables are useful for temporary configuration and automated execution environments.

# 🗁 Command-Line Configuration Overrides

Ansible commands support options that override certain configuration defaults.

Examples:

```bash
ansible all -i inventory/hosts.ini -m ansible.builtin.ping
```

Specify a remote user:

```bash
ansible all -u ubuntu -m ansible.builtin.ping
```

Specify a private key:

```bash
ansible all --private-key ~/.ssh/ansible_ed25519 -m ansible.builtin.ping
```

Specify parallel execution:

```bash
ansible all -f 20 -m ansible.builtin.ping
```

Enable privilege escalation:

```bash
ansible all -b -m ansible.builtin.command -a "whoami"
```

Command-line options override applicable configuration defaults.

# 🗁 Configuration Precedence

Ansible can receive configuration values from multiple sources.

The general precedence for Ansible configuration settings is:

1. Configuration settings supplied through applicable command-line options.
2. Environment variables.
3. Settings in the active `ansible.cfg`.
4. Built-in default values.

Not every configuration setting has a corresponding command-line option or environment variable.

Also, configuration precedence is different from playbook variable precedence.

For example:

```ini
[defaults]
forks = 10
```

Override the value for one command:

```bash
ansible all -f 30 -m ansible.builtin.ping
```

The command executes with the specified fork count rather than the configured default.

# 🗁 Configuration Security Best Practices

Recommended practices:

* Keep project configuration files under version control.
* Avoid disabling SSH host key checking in production.
* Protect log files and configuration directories.
* Never store plaintext passwords in configuration files.
* Use SSH keys and approved authentication mechanisms.
* Use Ansible Vault or external secret management for sensitive values.
* Keep privilege escalation limited to the tasks that require it.
* Use separate configurations for different environments when necessary.
* Review configuration changes before applying them to production.
* Inspect active settings when troubleshooting unexpected behavior.

# 🗁 Practical Project Configuration

Create a project:

```bash
mkdir -p ansible-config-lab/inventory
mkdir -p ansible-config-lab/playbooks
mkdir -p ansible-config-lab/logs

cd ansible-config-lab
```

Create `ansible.cfg`:

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
private_key_file = ~/.ssh/ansible_ed25519
host_key_checking = True
forks = 10
timeout = 30
retry_files_enabled = False
log_path = ./logs/ansible.log

[privilege_escalation]
become = False
become_method = sudo
become_user = root

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
```

Create `inventory/hosts.ini`:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11
```

Create `playbooks/site.yml`:

```yaml
---
- name: Verify Managed Web Servers
  hosts: webservers
  gather_facts: false

  tasks:
    - name: Test Ansible connectivity
      ansible.builtin.ping:

    - name: Display managed hostname
      ansible.builtin.debug:
        var: inventory_hostname
```

Inspect active configuration:

```bash
ansible-config dump --only-changed
```

Inspect inventory:

```bash
ansible-inventory --graph
```

Execute the playbook:

```bash
ansible-playbook playbooks/site.yml
```

This project demonstrates how configuration, inventory, SSH settings, and playbooks work together.

# 🗁 Summary

Ansible configuration defines the default behavior of the automation environment.

Important concepts include:

* Configuration file discovery.
* `ansible.cfg` structure.
* Configuration sections.
* Default inventory and remote user.
* Parallel execution and timeouts.
* SSH host key checking.
* Logging and retry settings.
* Privilege escalation.
* SSH connection optimization.
* Environment variables.
* Command-line overrides.
* Configuration precedence.
* Security best practices.

A well-designed configuration provides consistent execution behavior across development, staging, and production environments.

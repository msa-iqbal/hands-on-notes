# Ansible Ad-Hoc Commands

Ansible ad-hoc commands allow administrators to execute individual tasks against managed hosts directly from the command line without creating a playbook.

They are useful for quick infrastructure operations, troubleshooting, system administration, and testing connectivity.

Common use cases include:

* Checking connectivity.
* Executing shell commands.
* Managing packages.
* Starting and stopping services.
* Creating files and directories.
* Managing users and groups.
* Gathering system information.
* Restarting remote servers.

Ad-hoc commands are particularly useful when an operation is simple and does not require a reusable automation workflow.

# 🗁 Ad-Hoc Command Structure

The general syntax is:

```bash
ansible <host-pattern> [options] -m <module> -a "<arguments>"
```

Components:

| Component | Description |
|---|---|
| `ansible` | Ansible command-line executable. |
| `host-pattern` | Target host or group. |
| `options` | Optional execution settings. |
| `-m` | Specifies the module. |
| `module` | Module to execute. |
| `-a` | Supplies module arguments. |
| `arguments` | Arguments passed to the module. |

Example:

```bash
ansible webservers -m ansible.builtin.ping
```

This executes the ping module against every host in the `webservers` group.

# 🗁 Understanding Modules

Ansible modules are reusable units of automation that perform specific operations.

Examples:

| Module | Purpose |
|---|---|
| `ansible.builtin.ping` | Tests Ansible connectivity. |
| `ansible.builtin.command` | Executes commands without a shell. |
| `ansible.builtin.shell` | Executes commands through a shell. |
| `ansible.builtin.copy` | Copies files to managed hosts. |
| `ansible.builtin.file` | Manages files and directories. |
| `ansible.builtin.package` | Manages system packages. |
| `ansible.builtin.service` | Manages services. |
| `ansible.builtin.user` | Manages user accounts. |
| `ansible.builtin.group` | Manages groups. |
| `ansible.builtin.setup` | Gathers system facts. |
| `ansible.builtin.debug` | Displays messages and variable values. |
| `ansible.builtin.reboot` | Reboots managed hosts. |

Using fully qualified collection names, such as `ansible.builtin.ping`, makes module references explicit.

# 🗁 Testing Connectivity

The Ansible ping module verifies that Ansible can connect to a managed host and execute a basic Python-based module.

```bash
ansible all -m ansible.builtin.ping
```

Target a specific group:

```bash
ansible webservers -m ansible.builtin.ping
```

Target an individual host:

```bash
ansible web1 -m ansible.builtin.ping
```

Successful output:

```text
web1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

The ping module is not an ICMP network ping. It verifies Ansible connectivity and module execution.

# 🗁 Executing Commands

The `command` module executes commands on managed hosts without invoking a shell.

Example:

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

Check the hostname:

```bash
ansible all -m ansible.builtin.command -a "hostname"
```

Check disk usage:

```bash
ansible all -m ansible.builtin.command -a "df -h"
```

Check memory usage:

```bash
ansible all -m ansible.builtin.command -a "free -h"
```

Check the current user:

```bash
ansible all -m ansible.builtin.command -a "whoami"
```

The command module does not process shell operators, pipes, redirection, or shell variables.

# 🗁 Using the Shell Module

The `shell` module executes commands through the remote shell.

It supports shell features such as:

* Pipes.
* Redirection.
* Environment variable expansion.
* Command chaining.
* Shell operators.

Example:

```bash
ansible all -m ansible.builtin.shell -a "uptime | awk '{print $1}'"
```

Check running processes:

```bash
ansible all -m ansible.builtin.shell -a "ps aux | grep nginx"
```

Redirect command output:

```bash
ansible all -m ansible.builtin.shell -a "date > /tmp/current-date.txt"
```

Use `shell` only when shell functionality is necessary. Prefer `command` or a dedicated Ansible module for ordinary operations.

# 🗁 Managing Files

The `file` module manages files, directories, symbolic links, and file permissions.

Create a directory:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/opt/application state=directory"
```

Create an empty file:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/opt/application/app.log state=touch"
```

Remove a file:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/tmp/old-file.txt state=absent"
```

Set file permissions:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/opt/application/app.log mode=0644"
```

Change file ownership:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/opt/application owner=ubuntu group=ubuntu state=directory"
```

The file module is idempotent: repeated execution with the same desired state normally produces no additional changes.

# 🗁 Copying Files

The `copy` module transfers files from the Ansible controller to managed hosts.

Example:

```bash
ansible webservers -m ansible.builtin.copy \
  -a "src=./index.html dest=/var/www/html/index.html"
```

Specify permissions:

```bash
ansible webservers -m ansible.builtin.copy \
  -a "src=./config.conf dest=/etc/application.conf mode=0644"
```

Specify ownership:

```bash
ansible webservers -m ansible.builtin.copy \
  -a "src=./config.conf dest=/etc/application.conf owner=root group=root mode=0644" \
  --become
```

The source path normally refers to the Ansible controller unless remote-source behavior is explicitly configured.

# 🗁 Managing Packages

The `package` module provides a generic interface for package management across supported operating systems.

Install Nginx:

```bash
ansible webservers -m ansible.builtin.package \
  -a "name=nginx state=present" \
  --become
```

Remove Nginx:

```bash
ansible webservers -m ansible.builtin.package \
  -a "name=nginx state=absent" \
  --become
```

Install multiple packages:

```bash
ansible all -m ansible.builtin.package \
  -a "name=git,curl,vim state=present" \
  --become
```

Upgrade all installed packages:

```bash
ansible all -m ansible.builtin.package \
  -a "name=* state=latest" \
  --become
```

The exact package behavior depends on the operating system's package manager.

# 🗁 Managing Services

The `service` module manages system services.

Start Nginx:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=started" \
  --become
```

Stop Nginx:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=stopped" \
  --become
```

Restart Nginx:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=restarted" \
  --become
```

Reload Nginx:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=reloaded" \
  --become
```

Enable Nginx at system startup:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx enabled=true" \
  --become
```

Check the service status:

```bash
ansible webservers -m ansible.builtin.command \
  -a "systemctl status nginx"
```

# 🗁 Managing Users

The `user` module manages user accounts.

Create a user:

```bash
ansible all -m ansible.builtin.user \
  -a "name=developer state=present" \
  --become
```

Remove a user:

```bash
ansible all -m ansible.builtin.user \
  -a "name=developer state=absent" \
  --become
```

Create a user with a home directory and shell:

```bash
ansible all -m ansible.builtin.user \
  -a "name=developer home=/home/developer shell=/bin/bash create_home=true state=present" \
  --become
```

Lock an account:

```bash
ansible all -m ansible.builtin.user \
  -a "name=developer password_lock=true" \
  --become
```

User management operations may require elevated privileges.

# 🗁 Managing Groups

The `group` module manages system groups.

Create a group:

```bash
ansible all -m ansible.builtin.group \
  -a "name=developers state=present" \
  --become
```

Remove a group:

```bash
ansible all -m ansible.builtin.group \
  -a "name=developers state=absent" \
  --become
```

Create a user and assign a primary group:

```bash
ansible all -m ansible.builtin.user \
  -a "name=developer group=developers state=present" \
  --become
```

The primary group must exist before assigning it to a user.

# 🗁 Gathering System Facts

The `setup` module gathers information about managed hosts.

```bash
ansible all -m ansible.builtin.setup
```

Display operating system information:

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

Display memory information:

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_mem*"
```

Display network interface information:

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_interfaces"
```

Display processor information:

```bash
ansible all -m ansible.builtin.setup \
  -a "filter=ansible_processor*"
```

Fact gathering helps administrators understand the characteristics of managed infrastructure.

# 🗁 Using Privilege Escalation

The `--become` option enables privilege escalation for an ad-hoc command.

Example:

```bash
ansible all -m ansible.builtin.command \
  -a "whoami" \
  --become
```

Specify the target user:

```bash
ansible all -m ansible.builtin.command \
  -a "whoami" \
  --become \
  --become-user root
```

Prompt for the privilege escalation password:

```bash
ansible all -m ansible.builtin.command \
  -a "whoami" \
  --become \
  --ask-become-pass
```

The short options are:

| Option | Purpose |
|---|---|
| `-b` | Enable privilege escalation. |
| `-K` | Prompt for the privilege escalation password. |
| `-u` | Specify the remote connection user. |
| `--become-user` | Specify the target escalation user. |

# 🗁 Targeting Multiple Hosts

Ad-hoc commands support Ansible host patterns.

Execute against every host:

```bash
ansible all -m ansible.builtin.ping
```

Execute against a group:

```bash
ansible webservers -m ansible.builtin.ping
```

Execute against multiple groups:

```bash
ansible 'webservers:databases' -m ansible.builtin.ping
```

Exclude a group:

```bash
ansible 'all:!databases' -m ansible.builtin.ping
```

Target a single host:

```bash
ansible web1 -m ansible.builtin.ping
```

Use patterns to control exactly which infrastructure receives an operation.

# 🗁 Using Inventory Options

Specify an inventory file:

```bash
ansible all -i inventory/hosts.ini -m ansible.builtin.ping
```

Specify multiple inventory sources:

```bash
ansible all \
  -i inventory/production.ini \
  -i inventory/staging.ini \
  -m ansible.builtin.ping
```

Specify a remote user:

```bash
ansible all -u ubuntu -m ansible.builtin.ping
```

Specify a private key:

```bash
ansible all \
  --private-key ~/.ssh/ansible_ed25519 \
  -m ansible.builtin.ping
```

These options are useful when executing commands across different environments.

# 🗁 Limiting Execution to Specific Hosts

The `--limit` option restricts execution to a subset of hosts already selected by the host pattern.

Example:

```bash
ansible all \
  --limit web1 \
  -m ansible.builtin.ping
```

Limit execution to multiple hosts:

```bash
ansible all \
  --limit 'web1,web2' \
  -m ansible.builtin.ping
```

Limit execution to a group:

```bash
ansible all \
  --limit webservers \
  -m ansible.builtin.ping
```

The `--limit` option is particularly useful for controlled maintenance and troubleshooting.

# 🗁 Controlling Execution Behavior

Several command-line options help control ad-hoc execution.

| Option | Purpose |
|---|---|
| `-f` | Set the number of parallel workers. |
| `-v` | Display verbose output. |
| `-vv` | Display more detailed output. |
| `-vvv` | Display connection and execution debugging information. |
| `-vvvv` | Display maximum verbosity. |
| `-o` | Display condensed output. |
| `-C` | Check mode for modules that support it. |
| `-D` | Show differences when supported. |
| `-T` | Set the connection timeout. |

Examples:

```bash
ansible all -f 20 -m ansible.builtin.ping
```

```bash
ansible all -m ansible.builtin.ping -v
```

```bash
ansible all -m ansible.builtin.ping -o
```

Use check mode when supported by the selected module:

```bash
ansible webservers \
  -m ansible.builtin.file \
  -a "path=/opt/application state=directory" \
  --check
```

Check mode is a simulation, not a guarantee that every module can predict its changes accurately.

# 🗁 Registering and Displaying Command Output

Ad-hoc commands return structured results containing information about execution.

Example:

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

Typical output:

```text
web1 | CHANGED | rc=0 >>
10:30:00 up 12 days, 3:20, 2 users, load average: 0.10, 0.20, 0.15
```

Important result fields include:

| Field | Meaning |
|---|---|
| `changed` | Whether Ansible reports a change. |
| `failed` | Whether execution failed. |
| `rc` | Command return code. |
| `stdout` | Standard output. |
| `stderr` | Standard error. |
| `msg` | Module result message. |

Unlike playbooks, ad-hoc commands do not provide the same play-level workflow for registering results into variables and reusing them across tasks.

For multi-step operations, use a playbook.

# 🗁 Asynchronous Ad-Hoc Commands

Ansible supports asynchronous execution for long-running tasks through `async` and `poll` parameters on supported modules.

Example:

```bash
ansible all -m ansible.builtin.command \
  -a "sleep 60" \
  -B 120 \
  -P 0
```

Options:

* `-B 120`: Allow up to 120 seconds for the asynchronous task.
* `-P 0`: Do not wait for task completion.

To wait and poll for completion:

```bash
ansible all -m ansible.builtin.command \
  -a "sleep 60" \
  -B 120 \
  -P 10
```

Ansible waits and checks the task status at the specified polling interval.

For asynchronous workflows requiring multiple dependent operations, playbooks provide better control.

# 🗁 Practical Administration Examples

Check system uptime:

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

Check disk space:

```bash
ansible all -m ansible.builtin.command -a "df -h"
```

Check memory:

```bash
ansible all -m ansible.builtin.command -a "free -h"
```

Check operating system:

```bash
ansible all -m ansible.builtin.command -a "cat /etc/os-release"
```

Check network addresses:

```bash
ansible all -m ansible.builtin.command -a "ip addr"
```

Check listening ports:

```bash
ansible all -m ansible.builtin.command -a "ss -tuln"
```

Create a backup directory:

```bash
ansible all -m ansible.builtin.file \
  -a "path=/opt/backups state=directory mode=0750" \
  --become
```

Install Git:

```bash
ansible all -m ansible.builtin.package \
  -a "name=git state=present" \
  --become
```

Restart an application service:

```bash
ansible webservers -m ansible.builtin.service \
  -a "name=nginx state=restarted" \
  --become
```

# 🗁 Ad-Hoc Commands vs Playbooks

Ad-hoc commands and playbooks serve different automation requirements.

| Feature | Ad-Hoc Commands | Playbooks |
|---|---|---|
| Execution | Single command invocation | Structured automation workflow |
| Reusability | Limited | High |
| Task sequencing | Not designed for multi-task workflows | Supported |
| Variables | Limited command-level usage | Extensive variable support |
| Handlers | Not supported as playbook handlers | Supported |
| Error handling | Limited | Advanced control |
| Reporting | Command output | Structured task results |
| Best use | Quick administrative tasks | Repeatable infrastructure automation |

Use ad-hoc commands for quick operations.

Use playbooks for repeatable, multi-step, and maintainable automation.

# 🗁 Best Practices

* Prefer fully qualified module names.
* Use dedicated modules instead of shell commands when possible.
* Use `command` instead of `shell` unless shell functionality is required.
* Target specific groups rather than every host unnecessarily.
* Use `--limit` for controlled execution.
* Enable privilege escalation only when required.
* Use check mode for supported operations before applying changes.
* Avoid passing passwords or secrets directly in command arguments.
* Use playbooks for complex or repeatable workflows.
* Review command output and return codes.
* Test potentially disruptive operations on non-production systems first.

# 🗁 Summary

Ansible ad-hoc commands provide a quick way to execute automation tasks directly from the terminal.

Important concepts include:

* Ad-hoc command syntax.
* Ansible modules.
* Connectivity testing.
* Command and shell execution.
* File and package management.
* Service and user management.
* System fact gathering.
* Privilege escalation.
* Host patterns and inventory selection.
* Execution controls.
* Asynchronous tasks.
* Ad-hoc commands versus playbooks.

Ad-hoc commands are ideal for quick infrastructure administration, while playbooks are the preferred approach for structured and repeatable automation.

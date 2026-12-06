# Ansible Playbooks

Ansible playbooks are YAML files that define a sequence of automation tasks to execute against managed hosts.

They provide a structured and reusable way to automate infrastructure operations, application deployment, system configuration, and server administration.

Unlike ad-hoc commands, playbooks support multiple tasks, variables, conditionals, loops, handlers, error handling, and reusable automation components.

Common use cases include:

* Installing and configuring software.
* Deploying applications.
* Managing users and permissions.
* Configuring web and database servers.
* Managing system services.
* Performing infrastructure maintenance.
* Automating multi-server environments.
* Implementing repeatable deployment workflows.

# 🗁 What Is an Ansible Playbook?

A playbook describes the desired operations that Ansible should perform on managed hosts.

Playbooks are written in YAML and commonly use the `.yml` or `.yaml` extension.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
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
2. Enables privilege escalation.
3. Installs Nginx.
4. Starts the Nginx service.
5. Configures Nginx to start automatically during boot.

# 🗁 Playbook Structure

A playbook contains one or more plays.

Each play defines the target hosts and the operations to perform.

A typical playbook structure:

```yaml
---
- name: First Play
  hosts: webservers

  vars:
    application_name: example

  tasks:
    - name: First Task
      ansible.builtin.debug:
        msg: "Executing first play"

- name: Second Play
  hosts: databases

  tasks:
    - name: Second Task
      ansible.builtin.debug:
        msg: "Executing second play"
```

Important components:

| Component | Purpose |
|---|---|
| `name` | Describes the play. |
| `hosts` | Selects managed hosts. |
| `vars` | Defines play-level variables. |
| `tasks` | Defines automation operations. |
| `become` | Enables privilege escalation. |
| `roles` | Includes reusable roles. |
| `handlers` | Defines event-triggered tasks. |
| `gather_facts` | Controls system fact gathering. |

Not every play needs every component.

# 🗁 Plays and Tasks

A play is a collection of operations targeting a particular group of hosts.

A task is an individual operation within a play.

Example:

```yaml
---
- name: Configure Application Servers
  hosts: webservers

  tasks:
    - name: Display hostname
      ansible.builtin.command:
        cmd: hostname

    - name: Display current date
      ansible.builtin.command:
        cmd: date
```

The play targets the `webservers` group.

The tasks execute sequentially on each selected host, subject to Ansible's execution strategy and configuration.

# 🗁 Creating Your First Playbook

Create a project directory:

```bash
mkdir ansible-playbook-lab

cd ansible-playbook-lab

mkdir inventory playbooks
```

Create an inventory:

`inventory/hosts.ini`

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11
```

Create a playbook:

`playbooks/first-playbook.yml`

```yaml
---
- name: My First Ansible Playbook
  hosts: webservers
  gather_facts: false

  tasks:
    - name: Display a welcome message
      ansible.builtin.debug:
        msg: "Hello from Ansible!"

    - name: Display the hostname
      ansible.builtin.command:
        cmd: hostname
      changed_when: false
```

Execute the playbook:

```bash
ansible-playbook \
  -i inventory/hosts.ini \
  playbooks/first-playbook.yml
```

The first task displays a message.

The second task executes the hostname command on each managed host.

# 🗁 YAML Syntax in Playbooks

Ansible playbooks rely on YAML syntax.

Important YAML rules:

* Use spaces for indentation.
* Do not use tabs for indentation.
* Use a colon to separate keys and values.
* Use hyphens for list items.
* Quote strings when necessary.
* Maintain consistent indentation.
* Use `true` and `false` for Boolean values.
* Use `---` to mark the beginning of a YAML document.

Example:

```yaml
---
application:
  name: inventory-api
  port: 3000
  enabled: true

packages:
  - nginx
  - git
  - curl
```

Incorrect indentation can make a playbook invalid or change its structure.

# 🗁 Understanding the Name Field

The `name` field provides a human-readable description of a play or task.

Example:

```yaml
---
- name: Install Web Server
  hosts: webservers

  tasks:
    - name: Install Nginx Package
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start Nginx Service
      ansible.builtin.service:
        name: nginx
        state: started
```

Descriptive names make execution output easier to understand.

They are especially useful when troubleshooting large playbooks.

# 🗁 Selecting Target Hosts

The `hosts` field specifies which inventory hosts should execute a play.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers

  tasks:
    - name: Display hostname
      ansible.builtin.command:
        cmd: hostname
```

Target all hosts:

```yaml
hosts: all
```

Target database servers:

```yaml
hosts: databases
```

Target multiple groups:

```yaml
hosts: webservers:databases
```

Exclude a group:

```yaml
hosts: all:!staging
```

Host patterns provide flexible targeting without changing the playbook structure.

# 🗁 Gathering Facts

Ansible can automatically collect information about managed hosts before executing tasks.

This information is called facts.

Facts may include:

* Operating system.
* Distribution version.
* Hostname.
* IP addresses.
* Memory information.
* Processor information.
* Network interfaces.
* Mounted filesystems.

Example:

```yaml
---
- name: Display System Information
  hosts: all
  gather_facts: true

  tasks:
    - name: Display operating system
      ansible.builtin.debug:
        var: ansible_distribution

    - name: Display hostname
      ansible.builtin.debug:
        var: ansible_hostname

    - name: Display memory
      ansible.builtin.debug:
        var: ansible_memtotal_mb
```

Disable fact gathering when it is unnecessary:

```yaml
gather_facts: false
```

Fact gathering can increase execution time, particularly across large inventories.

# 🗁 Running Playbooks

Use `ansible-playbook` to execute a playbook.

Basic syntax:

```bash
ansible-playbook playbook.yml
```

Specify an inventory:

```bash
ansible-playbook -i inventory/hosts.ini playbook.yml
```

Specify a remote user:

```bash
ansible-playbook -u ubuntu playbook.yml
```

Enable privilege escalation:

```bash
ansible-playbook -b playbook.yml
```

Prompt for the privilege escalation password:

```bash
ansible-playbook -K playbook.yml
```

Increase output verbosity:

```bash
ansible-playbook -vvv playbook.yml
```

Limit execution to a particular host:

```bash
ansible-playbook playbook.yml --limit web1
```

# 🗁 Playbook Execution Order

By default, Ansible executes plays in the order they appear in the playbook.

Within a play, tasks normally execute in their declared order.

Example:

```yaml
---
- name: Application Setup
  hosts: webservers

  tasks:
    - name: First Task
      ansible.builtin.debug:
        msg: "Step 1"

    - name: Second Task
      ansible.builtin.debug:
        msg: "Step 2"

    - name: Third Task
      ansible.builtin.debug:
        msg: "Step 3"
```

Execution order:

```mermaid
flowchart TD
    A["Start Playbook"] --> B["Select Managed Hosts"]
    B --> C["Gather Facts"]
    C --> D["Execute First Task"]
    D --> E["Execute Second Task"]
    E --> F["Execute Third Task"]
    F --> G["Finish Play"]
```

Fact gathering is skipped when `gather_facts: false` is configured.

# 🗁 Multiple Plays in One Playbook

A single playbook can contain multiple plays targeting different infrastructure groups.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

- name: Configure Database Servers
  hosts: databases
  become: true

  tasks:
    - name: Install PostgreSQL
      ansible.builtin.package:
        name: postgresql
        state: present
```

The first play configures web servers.

The second play configures database servers.

This approach is useful when automating complete infrastructure environments.

# 🗁 Privilege Escalation in Playbooks

Many administrative operations require elevated permissions.

Use `become: true` at the play level:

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

You can also enable privilege escalation for an individual task:

```yaml
---
- name: Application Configuration
  hosts: webservers

  tasks:
    - name: Display current user
      ansible.builtin.command:
        cmd: whoami
      changed_when: false

    - name: Create application directory
      ansible.builtin.file:
        path: /opt/application
        state: directory
        owner: root
        mode: "0755"
      become: true
```

Task-level privilege escalation is useful when only specific operations require administrative permissions.

# 🗁 Variables in Playbooks

Variables make playbooks configurable and reusable.

Example:

```yaml
---
- name: Configure Web Server
  hosts: webservers

  vars:
    package_name: nginx
    service_name: nginx

  tasks:
    - name: Install Web Server
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present
      become: true

    - name: Start Web Server
      ansible.builtin.service:
        name: "{{ service_name }}"
        state: started
      become: true
```

The `{{ variable_name }}` syntax references a variable using Ansible's templating system.

Variables can come from multiple sources, including inventory, playbooks, variable files, and command-line arguments.

# 🗁 Including Variable Files

External variable files help separate configuration data from automation logic.

Example:

`vars.yml`

```yaml
---
application_name: inventory-api
application_port: 3000
application_directory: /opt/inventory-api
```

Playbook:

```yaml
---
- name: Configure Application
  hosts: webservers

  vars_files:
    - vars.yml

  tasks:
    - name: Display application configuration
      ansible.builtin.debug:
        msg: "{{ application_name }} listens on port {{ application_port }}"
```

This makes configuration easier to reuse and maintain.

# 🗁 Passing Variables from the Command Line

The `-e` option supplies extra variables when executing a playbook.

Example:

```bash
ansible-playbook playbook.yml \
  -e "environment=production"
```

Multiple variables:

```bash
ansible-playbook playbook.yml \
  -e "environment=production version=2.0"
```

JSON-style extra variables:

```bash
ansible-playbook playbook.yml \
  -e '{"environment":"production","version":"2.0"}'
```

Playbook:

```yaml
---
- name: Display Deployment Information
  hosts: webservers

  tasks:
    - name: Display environment
      ansible.builtin.debug:
        var: environment

    - name: Display version
      ansible.builtin.debug:
        var: version
```

Command-line extra variables have very high variable precedence.

# 🗁 Task Execution Results

Ansible reports the result of each task.

Common result states:

| Status | Meaning |
|---|---|
| `ok` | Task completed without reporting a change. |
| `changed` | Task changed the managed system. |
| `failed` | Task execution failed. |
| `skipped` | Task was not executed. |
| `unreachable` | Ansible could not establish communication with the host. |

Example output:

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

The recap summarizes the execution results for each managed host.

# 🗁 Idempotency in Playbooks

Idempotency is an important Ansible principle.

An idempotent operation produces the same desired system state when executed repeatedly.

Example:

```yaml
---
- name: Ensure Nginx Is Installed
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

The first execution may install Nginx and report `changed`.

Subsequent executions normally report `ok` if Nginx remains installed.

Idempotency helps prevent unnecessary system modifications and makes repeated automation safer.

# 🗁 Checking Playbook Syntax

Validate YAML and Ansible playbook structure:

```bash
ansible-playbook playbook.yml --syntax-check
```

This identifies many syntax and structural problems before execution.

It does not guarantee that every task will succeed on the managed hosts.

# 🗁 Listing Plays and Tasks

List plays in a playbook:

```bash
ansible-playbook playbook.yml --list-plays
```

List all tasks:

```bash
ansible-playbook playbook.yml --list-tasks
```

List available tags:

```bash
ansible-playbook playbook.yml --list-tags
```

These commands help inspect automation before running it.

# 🗁 Check Mode and Diff Mode

Check mode simulates supported changes without applying them.

```bash
ansible-playbook playbook.yml --check
```

Diff mode displays supported configuration differences.

```bash
ansible-playbook playbook.yml --diff
```

Combine both:

```bash
ansible-playbook playbook.yml --check --diff
```

These modes are particularly useful when reviewing infrastructure configuration changes.

Some modules and tasks do not fully support check mode, so simulation results may be incomplete.

# 🗁 Tags in Playbooks

Tags allow selected tasks to be executed independently.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
      become: true
      tags:
        - installation

    - name: Configure Nginx
      ansible.builtin.debug:
        msg: "Configuring Nginx"
      tags:
        - configuration
```

Execute only installation tasks:

```bash
ansible-playbook playbook.yml --tags installation
```

Execute only configuration tasks:

```bash
ansible-playbook playbook.yml --tags configuration
```

Skip selected tasks:

```bash
ansible-playbook playbook.yml --skip-tags installation
```

Tags become especially useful in larger playbooks.

# 🗁 Importing and Including Other Playbooks

Ansible supports reusing automation through imports and includes.

Import another playbook:

```yaml
---
- import_playbook: webservers.yml
- import_playbook: databases.yml
```

This allows multiple playbooks to be combined into a larger execution workflow.

Ansible also supports importing and including task files within plays.

These mechanisms are useful for organizing automation into smaller components.

# 🗁 Playbook Best Practices

* Use descriptive play and task names.
* Keep YAML indentation consistent.
* Prefer fully qualified module names.
* Use modules instead of shell commands whenever possible.
* Design tasks to be idempotent.
* Separate configuration data into variable files.
* Use inventory groups to organize environments.
* Apply privilege escalation only when required.
* Validate syntax before execution.
* Use check mode and diff mode where supported.
* Avoid hardcoding sensitive information.
* Use Ansible Vault or external secret management.
* Keep playbooks under version control.
* Divide large automation workflows into reusable components.

# 🗁 Summary

Ansible playbooks provide structured automation through YAML-based configuration files.

Important concepts include:

* Playbook and play structure.
* Tasks and modules.
* YAML syntax.
* Host targeting.
* Fact gathering.
* Multiple plays.
* Variables and variable files.
* Privilege escalation.
* Execution order.
* Task results and idempotency.
* Syntax validation.
* Check mode and diff mode.
* Tags.
* Playbook reuse.

Playbooks are the foundation of repeatable Ansible automation and provide the structure needed to manage complex infrastructure environments.

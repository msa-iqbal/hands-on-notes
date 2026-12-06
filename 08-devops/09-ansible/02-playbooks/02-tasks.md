# Ansible Tasks

Ansible tasks are individual units of work inside a playbook. Each task invokes an Ansible module to perform an operation on managed hosts.

Tasks are the building blocks of Ansible automation. They allow administrators to install software, configure services, manage files, create users, execute commands, and maintain infrastructure.

A well-structured task should perform a clearly defined operation and describe the desired state of a managed resource.

# 🗁 What Is an Ansible Task?

A task represents one automation operation executed by Ansible.

Example:

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
```

In this example:

* `tasks` defines the list of operations.
* `name` describes the task.
* `ansible.builtin.package` identifies the module.
* `name: nginx` specifies the package.
* `state: present` describes the desired package state.

Ansible executes tasks in their declared order by default.

# 🗁 Task Structure

A typical task contains a name, a module, and module arguments.

```yaml
- name: Create Application Directory
  ansible.builtin.file:
    path: /opt/application
    state: directory
    owner: root
    group: root
    mode: "0755"
```

Task components:

| Component | Purpose |
|---|---|
| `name` | Human-readable task description. |
| Module | Performs the operation. |
| Module arguments | Configure the operation. |
| `when` | Controls conditional execution. |
| `loop` | Repeats a task over multiple items. |
| `register` | Stores task results in a variable. |
| `become` | Enables privilege escalation. |
| `notify` | Triggers handlers when a task reports a change. |
| `tags` | Groups tasks for selective execution. |
| `ignore_errors` | Controls handling of ordinary task failures. |
| `changed_when` | Defines when a task reports a change. |
| `failed_when` | Defines when a task is considered failed. |

These task-level keywords provide control over execution behavior.

# 🗁 Task Names

Task names describe what an operation does.

Example:

```yaml
tasks:
  - name: Install Git
    ansible.builtin.package:
      name: git
      state: present

  - name: Create Application Directory
    ansible.builtin.file:
      path: /opt/application
      state: directory
```

Use descriptive names rather than generic labels such as `Task 1` or `Execute Command`.

Good task names make playbook output easier to understand and troubleshoot.

# 🗁 Module Execution

Every ordinary Ansible task invokes a module.

Example:

```yaml
tasks:
  - name: Check Hostname
    ansible.builtin.command:
      cmd: hostname
    changed_when: false

  - name: Check Disk Usage
    ansible.builtin.command:
      cmd: df -h
    changed_when: false
```

The module performs the operation on the managed host and returns structured execution results.

Prefer dedicated modules over generic command execution whenever a suitable module exists.

# 🗁 Sequential Task Execution

Tasks normally execute in the order in which they are declared.

Example:

```yaml
---
- name: Configure Application
  hosts: webservers
  become: true

  tasks:
    - name: Create Application Directory
      ansible.builtin.file:
        path: /opt/application
        state: directory

    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
```

Execution order:

1. Create the application directory.
2. Install Nginx.
3. Start Nginx.

If an ordinary task fails, Ansible normally stops executing subsequent tasks for that host. Other hosts may continue.

# 🗁 Idempotent Tasks

An idempotent task ensures that a resource reaches a desired state without repeatedly applying unnecessary changes.

Example:

```yaml
tasks:
  - name: Ensure Nginx Is Installed
    ansible.builtin.package:
      name: nginx
      state: present
      become: true
```

The first execution may install Nginx.

Subsequent executions normally report `ok` if the package is already installed.

Another example:

```yaml
tasks:
  - name: Ensure Application Directory Exists
    ansible.builtin.file:
      path: /opt/application
      state: directory
      mode: "0755"
```

The file module ensures the directory exists with the specified permissions.

Idempotency is a fundamental principle of reliable Ansible automation.

# 🗁 Task Arguments

Modules accept arguments that define how an operation should be performed.

Example:

```yaml
tasks:
  - name: Create Configuration Directory
    ansible.builtin.file:
      path: /etc/myapp
      state: directory
      owner: root
      group: root
      mode: "0755"
```

Here:

* `path` identifies the directory.
* `state` defines the desired resource type and state.
* `owner` specifies the owner.
* `group` specifies the group.
* `mode` defines permissions.

Module arguments vary depending on the module.

Consult the documentation for the selected module to identify supported parameters.

# 🗁 Using the Command Module

The `ansible.builtin.command` module executes commands without invoking a shell.

Example:

```yaml
tasks:
  - name: Display Hostname
    ansible.builtin.command:
      cmd: hostname
    changed_when: false

  - name: Display System Uptime
    ansible.builtin.command:
      cmd: uptime
    changed_when: false
```

The command module is appropriate for straightforward command execution.

It does not support shell operators such as pipes, redirection, or shell variable expansion.

# 🗁 Using the Shell Module

The `ansible.builtin.shell` module executes commands through a remote shell.

Example:

```yaml
tasks:
  - name: Find Nginx Processes
    ansible.builtin.shell:
      cmd: ps aux | grep nginx
    changed_when: false
```

Another example:

```yaml
tasks:
  - name: Write Current Date to File
    ansible.builtin.shell:
      cmd: date > /tmp/current-date.txt
```

Use the shell module when shell functionality is required.

For ordinary operations, prefer dedicated modules or the command module.

# 🗁 Using the Copy Module

The `ansible.builtin.copy` module transfers files from the controller to managed hosts.

Example:

```yaml
tasks:
  - name: Copy Application Configuration
    ansible.builtin.copy:
      src: files/application.conf
      dest: /etc/application/application.conf
      owner: root
      group: root
      mode: "0644"
    become: true
```

The source file is resolved on the Ansible controller by default.

The destination refers to the managed host.

# 🗁 Using the Template Module

The `ansible.builtin.template` module generates files using Jinja2 templates.

Example:

```yaml
tasks:
  - name: Generate Nginx Configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/nginx.conf
      owner: root
      group: root
      mode: "0644"
    become: true
```

Example template:

```nginx
server {
    listen {{ nginx_port }};
    server_name {{ server_name }};

    location / {
        root {{ document_root }};
        index index.html;
    }
}
```

The template module renders variables before transferring the generated file to the managed host.

# 🗁 Task Variables

Tasks can use variables defined at the play, inventory, or other supported variable scopes.

Example:

```yaml
---
- name: Configure Application
  hosts: webservers

  vars:
    application_name: inventory-api
    application_port: 3000

  tasks:
    - name: Display Application Information
      ansible.builtin.debug:
        msg: "{{ application_name }} runs on port {{ application_port }}"
```

Variables make tasks reusable across different environments.

# 🗁 Registering Task Results

The `register` keyword stores the result of a task in a variable.

Example:

```yaml
---
- name: Check Web Server
  hosts: webservers

  tasks:
    - name: Check Nginx Version
      ansible.builtin.command:
        cmd: nginx -v
      register: nginx_version
      changed_when: false
      failed_when: false

    - name: Display Nginx Version
      ansible.builtin.debug:
        var: nginx_version.stderr
```

Registered results can contain:

* `stdout`
* `stderr`
* `rc`
* `changed`
* `failed`
* `msg`

The exact returned fields depend on the module.

Registered variables are commonly used with conditionals and later tasks.

# 🗁 Conditional Task Execution

The `when` keyword determines whether a task should execute.

Example:

```yaml
tasks:
  - name: Install Nginx on Debian Systems
    ansible.builtin.package:
      name: nginx
      state: present
    become: true
    when: ansible_os_family == "Debian"
```

Another example:

```yaml
tasks:
  - name: Install Apache on RedHat Systems
    ansible.builtin.package:
      name: httpd
      state: present
    become: true
    when: ansible_os_family == "RedHat"
```

Conditions are evaluated using Ansible expressions.

Multiple conditions can be combined:

```yaml
when:
  - ansible_os_family == "Debian"
  - ansible_distribution_major_version | int >= 12
```

# 🗁 Looping Over Tasks

The `loop` keyword repeats a task for each item in a list.

Example:

```yaml
tasks:
  - name: Install Required Packages
    ansible.builtin.package:
      name: "{{ item }}"
      state: present
    become: true
    loop:
      - git
      - curl
      - vim
      - nginx
```

Ansible executes the package task for each item.

Loops reduce repeated task definitions and make playbooks more maintainable.

# 🗁 Task Tags

Tags allow administrators to select specific tasks during playbook execution.

Example:

```yaml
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
ansible-playbook site.yml --tags installation
```

Execute only configuration tasks:

```bash
ansible-playbook site.yml --tags configuration
```

Tags are useful when a playbook contains many independent operations.

# 🗁 Task-Level Privilege Escalation

The `become` keyword enables privilege escalation for an individual task.

Example:

```yaml
tasks:
  - name: Display Current User
    ansible.builtin.command:
      cmd: whoami
    changed_when: false

  - name: Install Nginx
    ansible.builtin.package:
      name: nginx
      state: present
    become: true
```

Only the installation task requires elevated permissions.

This approach follows the principle of least privilege.

# 🗁 Task Delegation

The `delegate_to` keyword executes a task on a different host than the one currently being processed.

Example:

```yaml
tasks:
  - name: Check Load Balancer
    ansible.builtin.command:
      cmd: systemctl is-active nginx
    delegate_to: loadbalancer1
    changed_when: false
```

Although the task belongs to a play targeting other hosts, its execution is delegated to `loadbalancer1`.

Delegation is useful for operations involving:

* Load balancers.
* Centralized monitoring servers.
* Database administration hosts.
* Deployment controllers.
* External coordination systems.

Delegation changes where a task executes, not necessarily which host is represented by its inventory variables.

# 🗁 Running Tasks Once

The `run_once` keyword executes a task only once for the current play execution batch.

Example:

```yaml
tasks:
  - name: Display Deployment Message
    ansible.builtin.debug:
      msg: "Starting deployment"
    run_once: true
```

This is useful for operations that should not be repeated independently on every managed host.

With certain strategies and serial execution settings, `run_once` applies once per execution batch rather than necessarily once for the entire playbook.

# 🗁 Conditional Change Reporting

The `changed_when` keyword controls when Ansible reports a task as changed.

Example:

```yaml
tasks:
  - name: Check System Uptime
    ansible.builtin.command:
      cmd: uptime
    register: uptime_result
    changed_when: false
```

This task gathers information but does not modify the system, so it reports `ok` rather than `changed`.

Another example:

```yaml
tasks:
  - name: Execute Deployment Script
    ansible.builtin.command:
      cmd: /opt/application/deploy.sh
    register: deployment_result
    changed_when: "'Deployment completed' in deployment_result.stdout"
```

The task reports a change only when the specified condition is satisfied.

# 🗁 Conditional Failure Reporting

The `failed_when` keyword defines the conditions under which a task should be considered failed.

Example:

```yaml
tasks:
  - name: Check Application Response
    ansible.builtin.command:
      cmd: curl -s -o /dev/null -w "%{http_code}" http://localhost
    register: response
    changed_when: false
    failed_when: response.stdout != "200"
```

The task fails if the application does not return HTTP status `200`.

This provides control over command result interpretation.

# 🗁 Ignoring Task Errors

The `ignore_errors` keyword allows execution to continue after an ordinary task failure.

Example:

```yaml
tasks:
  - name: Check Optional Service
    ansible.builtin.command:
      cmd: systemctl status optional-service
    register: service_status
    changed_when: false
    ignore_errors: true

  - name: Continue Configuration
    ansible.builtin.debug:
      msg: "Continuing automation"
```

This is useful when a failure is expected or non-critical.

However, `ignore_errors` does not handle every type of failure, such as unreachable hosts or invalid task definitions.

Use explicit failure conditions and recovery tasks when more control is required.

# 🗁 Task Blocks

The `block` keyword groups related tasks into a logical unit.

Example:

```yaml
tasks:
  - name: Configure Application
    block:
      - name: Create Application Directory
        ansible.builtin.file:
          path: /opt/application
          state: directory

      - name: Copy Application File
        ansible.builtin.copy:
          src: files/app.conf
          dest: /opt/application/app.conf

    become: true
```

Blocks can apply shared task-level settings and organize related operations.

They also support `rescue` and `always` sections for structured error handling.

# 🗁 Practical Example

Create a playbook that configures a basic web server.

Project structure:

```text
ansible-task-lab/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── files/
│   └── index.html
└── site.yml
```

Inventory:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11
```

File:

`files/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ansible Deployment</title>
</head>
<body>
    <h1>Deployed with Ansible</h1>
</body>
</html>
```

Playbook:

`site.yml`

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  vars:
    web_package: nginx
    web_root: /var/www/html

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: "{{ web_package }}"
        state: present

    - name: Ensure Web Root Exists
      ansible.builtin.file:
        path: "{{ web_root }}"
        state: directory
        mode: "0755"

    - name: Deploy Website
      ansible.builtin.copy:
        src: files/index.html
        dest: "{{ web_root }}/index.html"
        owner: root
        group: root
        mode: "0644"
      notify: Restart Nginx

    - name: Ensure Nginx Is Running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Execute:

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

This example combines:

* Variables.
* Package management.
* Directory management.
* File deployment.
* Service management.
* Handler notifications.
* Privilege escalation.

# 🗁 Task Execution Best Practices

* Give every task a meaningful name.
* Prefer declarative modules over shell commands.
* Design tasks to be idempotent.
* Use variables instead of repeating configuration values.
* Use loops for repetitive operations.
* Use conditions to control execution.
* Register results when later tasks need them.
* Use `changed_when` for commands that do not accurately report changes.
* Use `failed_when` for custom failure conditions.
* Apply privilege escalation only where necessary.
* Organize related tasks into blocks.
* Use tags for selective execution.
* Avoid ignoring failures without a clear reason.
* Test tasks using check mode when supported.

# 🗁 Summary

Ansible tasks are the fundamental execution units of playbooks.

Important concepts include:

* Task structure and naming.
* Module execution.
* Sequential execution.
* Idempotency.
* Module arguments.
* Variables and registered results.
* Conditional execution.
* Loops and tags.
* Privilege escalation.
* Delegation and `run_once`.
* Change and failure conditions.
* Error handling with blocks.

Understanding tasks makes it possible to build reliable, reusable, and maintainable Ansible automation.

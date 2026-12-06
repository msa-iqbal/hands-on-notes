# Ansible Conditionals

Ansible conditionals allow tasks, plays, and other automation operations to execute only when specified conditions are satisfied.

They make playbooks dynamic by allowing Ansible to make decisions based on variables, facts, registered task results, operating system information, and other runtime data.

For example, you can:

* Install different packages on Ubuntu and Red Hat systems.
* Restart a service only when a configuration file changes.
* Execute tasks only on specific hosts.
* Skip unnecessary operations when a condition is false.
* Validate application settings before deployment.
* Perform different actions depending on a task's result.

Ansible primarily uses the `when` keyword to define conditional execution.

# 🗁 Understanding the When Keyword

The `when` keyword defines a condition that must evaluate to true for a task to execute.

Example:

```yaml
---
- name: Conditional Execution
  hosts: localhost
  connection: local

  vars:
    install_nginx: true

  tasks:
    - name: Install Nginx
      ansible.builtin.debug:
        msg: "Installing Nginx"
      when: install_nginx
```

If `install_nginx` is true, the task executes.

If it is false, Ansible skips the task.

Unlike ordinary YAML values, the expression after `when` is written directly without surrounding Jinja2 delimiters.

Correct:

```yaml
when: install_nginx
```

Incorrect:

```yaml
when: "{{ install_nginx }}"
```

# 🗁 Boolean Conditions

Boolean conditions are useful when tasks depend on enabled or disabled settings.

Example:

```yaml
---
- name: Configure Optional Services
  hosts: localhost
  connection: local

  vars:
    enable_firewall: true
    enable_monitoring: false

  tasks:
    - name: Configure Firewall
      ansible.builtin.debug:
        msg: "Configuring firewall"
      when: enable_firewall

    - name: Configure Monitoring
      ansible.builtin.debug:
        msg: "Configuring monitoring"
      when: enable_monitoring
```

Boolean variables should use native YAML Boolean values:

```yaml
enable_firewall: true
enable_monitoring: false
```

Avoid using quoted Boolean strings when an actual Boolean is intended:

```yaml
enable_firewall: "true"
```

# 🗁 Comparison Operators

Ansible conditionals support common comparison operators.

| Operator | Meaning |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Example:

```yaml
---
- name: Compare Variables
  hosts: localhost
  connection: local

  vars:
    application_port: 3000
    minimum_port: 1024

  tasks:
    - name: Validate Application Port
      ansible.builtin.debug:
        msg: "Application port is valid"
      when: application_port >= minimum_port

    - name: Check Production Port
      ansible.builtin.debug:
        msg: "Application uses the production port"
      when: application_port == 3000
```

Comparison expressions are evaluated using Ansible's templating system.

# 🗁 Multiple Conditions with AND

Use `and` when all conditions must be true.

Example:

```yaml
---
- name: Validate Production Configuration
  hosts: localhost
  connection: local

  vars:
    environment: production
    application_enabled: true

  tasks:
    - name: Deploy Application
      ansible.builtin.debug:
        msg: "Deploying production application"
      when:
        - environment == "production"
        - application_enabled
```

Both conditions must be true for the task to execute.

A list of conditions under `when` is treated as logical AND.

Equivalent expression:

```yaml
when: environment == "production" and application_enabled
```

# 🗁 Multiple Conditions with OR

Use `or` when at least one condition must be true.

Example:

```yaml
---
- name: Check Supported Environments
  hosts: localhost
  connection: local

  vars:
    environment: staging

  tasks:
    - name: Deploy Application
      ansible.builtin.debug:
        msg: "Deploying application"
      when: environment == "production" or environment == "staging"
```

The task executes when either condition is true.

# 🗁 Combining AND and OR

You can combine logical operators to build more complex conditions.

Example:

```yaml
---
- name: Validate Deployment
  hosts: localhost
  connection: local

  vars:
    environment: production
    application_enabled: true
    maintenance_mode: false

  tasks:
    - name: Execute Deployment
      ansible.builtin.debug:
        msg: "Deployment approved"
      when:
        - environment == "production"
        - application_enabled or maintenance_mode
```

All list entries must be true. Within the second expression, either `application_enabled` or `maintenance_mode` must be true.

Use parentheses when combining logical operators in a single expression to make evaluation order explicit.

# 🗁 Checking Variable Definitions

The `is defined` test checks whether a variable exists.

Example:

```yaml
---
- name: Check Optional Variables
  hosts: localhost
  connection: local

  tasks:
    - name: Display Optional Message
      ansible.builtin.debug:
        msg: "{{ optional_message }}"
      when: optional_message is defined
```

If `optional_message` is undefined, the task is skipped instead of failing because of an undefined variable reference in the message.

You can also check the opposite:

```yaml
when: optional_message is not defined
```

This is useful when optional configuration values are supplied by different inventory environments.

# 🗁 Checking Empty and Non-Empty Values

Use the `length` filter or truthiness checks to evaluate collections and strings.

Example:

```yaml
---
- name: Validate Application Configuration
  hosts: localhost
  connection: local

  vars:
    application_packages:
      - nginx
      - curl

    optional_packages: []

  tasks:
    - name: Install Application Packages
      ansible.builtin.debug:
        msg: "Packages are available"
      when: application_packages | length > 0

    - name: Display Optional Packages
      ansible.builtin.debug:
        msg: "Optional packages are available"
      when: optional_packages | length > 0
```

You can also check whether a value is empty:

```yaml
when: application_packages | length == 0
```

# 🗁 Checking String Values

String comparisons allow tasks to execute based on text configuration.

Example:

```yaml
---
- name: Environment-Based Configuration
  hosts: localhost
  connection: local

  vars:
    environment: production

  tasks:
    - name: Apply Production Configuration
      ansible.builtin.debug:
        msg: "Applying production settings"
      when: environment == "production"

    - name: Apply Development Configuration
      ansible.builtin.debug:
        msg: "Applying development settings"
      when: environment == "development"
```

String comparisons are case-sensitive by default.

You can normalize values using filters:

```yaml
when: environment | lower == "production"
```

# 🗁 Checking List Membership

Use the `in` operator to check whether a value exists in a list.

Example:

```yaml
---
- name: Check Supported Operating Systems
  hosts: localhost
  connection: local

  vars:
    supported_systems:
      - Debian
      - Ubuntu
      - Rocky

    operating_system: Ubuntu

  tasks:
    - name: Check Operating System Support
      ansible.builtin.debug:
        msg: "Operating system is supported"
      when: operating_system in supported_systems
```

The opposite condition is:

```yaml
when: operating_system not in supported_systems
```

# 🗁 Operating System-Based Conditions

Ansible gathers operating system facts that can be used in conditionals.

Example:

```yaml
---
- name: Install Web Server
  hosts: all
  become: true

  tasks:
    - name: Install Nginx on Debian Systems
      ansible.builtin.apt:
        name: nginx
        state: present
      when: ansible_os_family == "Debian"

    - name: Install Nginx on Red Hat Systems
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_os_family == "RedHat"
```

Common operating system facts include:

| Fact | Description |
|---|---|
| `ansible_os_family` | Operating system family |
| `ansible_distribution` | Distribution name |
| `ansible_distribution_version` | Distribution version |
| `ansible_distribution_major_version` | Major distribution version |
| `ansible_architecture` | System architecture |

Fact gathering must be enabled for these values to be available.

# 🗁 Version-Based Conditions

Version comparisons are useful when automation depends on operating system or software versions.

Example:

```yaml
---
- name: Check Operating System Version
  hosts: all
  gather_facts: true

  tasks:
    - name: Display Modern Ubuntu Message
      ansible.builtin.debug:
        msg: "Ubuntu version is 22.04 or newer"
      when:
        - ansible_distribution == "Ubuntu"
        - ansible_distribution_version is version("22.04", ">=")
```

The `version` test supports operators such as:

* `==`
* `!=`
* `>`
* `<`
* `>=`
* `<=`

Using a version-aware test is generally preferable to comparing version strings directly.

# 🗁 Registered Variables in Conditions

Registered variables store task results and can control subsequent task execution.

Example:

```yaml
---
- name: Check Application Service
  hosts: webservers

  tasks:
    - name: Check Nginx Service
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      register: nginx_status
      changed_when: false
      failed_when: false

    - name: Display Active Service Message
      ansible.builtin.debug:
        msg: "Nginx is running"
      when: nginx_status.rc == 0

    - name: Display Inactive Service Message
      ansible.builtin.debug:
        msg: "Nginx is not running"
      when: nginx_status.rc != 0
```

The registered variable contains the command result.

The `rc` field represents the command's return code. For this command, zero indicates success.

# 🗁 Checking Task Results

Ansible provides special result tests for evaluating task outcomes.

Common tests include:

| Test | Meaning |
|---|---|
| `is succeeded` | Task completed successfully |
| `is failed` | Task failed |
| `is changed` | Task reported a change |
| `is skipped` | Task was skipped |

Example:

```yaml
---
- name: Analyze Task Results
  hosts: localhost
  connection: local

  tasks:
    - name: Execute Validation
      ansible.builtin.command:
        cmd: /usr/bin/true
      register: validation_result
      changed_when: false

    - name: Display Success Message
      ansible.builtin.debug:
        msg: "Validation succeeded"
      when: validation_result is succeeded

    - name: Display Failure Message
      ansible.builtin.debug:
        msg: "Validation failed"
      when: validation_result is failed
```

These tests are useful when later tasks depend on earlier task results.

# 🗁 Checking File Existence

The `stat` module retrieves information about files and directories.

Its result can be used in conditional expressions.

Example:

```yaml
---
- name: Check Application Configuration
  hosts: webservers

  tasks:
    - name: Inspect Configuration File
      ansible.builtin.stat:
        path: /etc/application/application.conf
      register: application_config

    - name: Display Existing Configuration
      ansible.builtin.debug:
        msg: "Application configuration exists"
      when: application_config.stat.exists

    - name: Display Missing Configuration
      ansible.builtin.debug:
        msg: "Application configuration is missing"
      when: not application_config.stat.exists
```

You can also check whether a path is a directory:

```yaml
when: application_config.stat.isdir
```

And whether it is a regular file:

```yaml
when: application_config.stat.isreg
```

# 🗁 Conditionals with Loops

The `when` keyword can be combined with loops to filter individual items.

Example:

```yaml
---
- name: Install Selected Packages
  hosts: localhost
  connection: local
  become: true

  vars:
    packages:
      - nginx
      - curl
      - apache2
      - git

  tasks:
    - name: Install Nginx and Curl
      ansible.builtin.debug:
        msg: "Installing {{ item }}"
      loop: "{{ packages }}"
      when: item in ["nginx", "curl"]
```

Ansible evaluates the condition separately for each loop item.

Only matching items execute the task.

# 🗁 Conditional Task Blocks

The `block` keyword groups related tasks.

A condition applied to a block is inherited by the tasks inside that block.

Example:

```yaml
---
- name: Configure Production Environment
  hosts: appservers

  vars:
    environment: production

  tasks:
    - name: Production Configuration
      when: environment == "production"
      block:
        - name: Install Production Dependencies
          ansible.builtin.debug:
            msg: "Installing production dependencies"

        - name: Configure Production Settings
          ansible.builtin.debug:
            msg: "Applying production configuration"

        - name: Restart Application
          ansible.builtin.debug:
            msg: "Restarting production application"
```

This is useful when several tasks share the same condition.

# 🗁 Conditional Imports and Includes

Ansible supports conditional task inclusion.

There is an important distinction between static imports and dynamic includes.

**Static import**

```yaml
- name: Import Debian Tasks
  ansible.builtin.import_tasks: debian.yml
  when: ansible_os_family == "Debian"
```

Conditions on static imports are applied to the imported tasks individually.

**Dynamic include**

```yaml
- name: Include Debian Tasks
  ansible.builtin.include_tasks: debian.yml
  when: ansible_os_family == "Debian"
```

The condition on a dynamic include determines whether the include operation itself is executed. It is not automatically re-evaluated as an inherited condition for each task inside the included file.

Dynamic includes are useful when tasks should be loaded conditionally at runtime.

# 🗁 Skipping Tasks with Conditions

When a condition evaluates to false, Ansible reports the task as skipped.

Example:

```yaml
---
- name: Conditional Task Execution
  hosts: localhost
  connection: local

  vars:
    enable_backup: false

  tasks:
    - name: Create Backup
      ansible.builtin.debug:
        msg: "Creating backup"
      when: enable_backup

    - name: Continue Deployment
      ansible.builtin.debug:
        msg: "Continuing deployment"
```

The backup task is skipped, but the deployment task still executes.

Skipped tasks are not considered failures.

# 🗁 Using Assert for Validation

The `ansible.builtin.assert` module validates conditions and stops execution when an assertion fails.

Example:

```yaml
---
- name: Validate Application Configuration
  hosts: localhost
  connection: local

  vars:
    application_port: 3000
    application_name: inventory-api

  tasks:
    - name: Validate Application Port
      ansible.builtin.assert:
        that:
          - application_port >= 1
          - application_port <= 65535
        fail_msg: "Application port must be between 1 and 65535"
        success_msg: "Application port is valid"

    - name: Validate Application Name
      ansible.builtin.assert:
        that:
          - application_name is defined
          - application_name | length > 0
        fail_msg: "Application name must not be empty"
```

Assertions are useful for validating required configuration before making changes to managed systems.

# 🗁 Using Fail for Explicit Conditions

The `ansible.builtin.fail` module deliberately stops execution with a custom error message.

Example:

```yaml
---
- name: Validate Deployment Environment
  hosts: localhost
  connection: local

  vars:
    environment: development

  tasks:
    - name: Reject Development Deployment
      ansible.builtin.fail:
        msg: "Production deployment requires the production environment"
      when: environment != "production"

    - name: Continue Deployment
      ansible.builtin.debug:
        msg: "Production deployment approved"
```

Use `assert` when validating expected conditions and `fail` when explicitly rejecting an execution path.

# 🗁 Conditionals with Tags

Tags and conditionals serve different purposes.

* Tags select tasks for execution.
* Conditions determine whether selected tasks should execute.

Example:

```yaml
---
- name: Configure Application
  hosts: appservers

  vars:
    environment: production

  tasks:
    - name: Deploy Application
      ansible.builtin.debug:
        msg: "Deploying application"
      when: environment == "production"
      tags:
        - deployment

    - name: Configure Monitoring
      ansible.builtin.debug:
        msg: "Configuring monitoring"
      tags:
        - monitoring
```

Run only deployment tasks:

```bash
ansible-playbook site.yml --tags deployment
```

Even when a task is selected by its tag, its condition must still be satisfied.

# 🗁 Practical Example: Multi-Distribution Web Server Setup

Create a playbook that installs Nginx on Debian-based and Red Hat-based systems.

Project structure:

```text
ansible-conditionals/
├── inventory/
│   └── hosts.ini
└── site.yml
```

Inventory:

`inventory/hosts.ini`

```ini
[webservers]
ubuntu01 ansible_host=192.168.1.10
rocky01 ansible_host=192.168.1.20
```

Playbook:

`site.yml`

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Install Nginx on Debian Systems
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
      when: ansible_os_family == "Debian"

    - name: Install Nginx on Red Hat Systems
      ansible.builtin.dnf:
        name: nginx
        state: present
      when: ansible_os_family == "RedHat"

    - name: Start Nginx on Debian Systems
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
      when: ansible_os_family == "Debian"

    - name: Start Nginx on Red Hat Systems
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
      when: ansible_os_family == "RedHat"

    - name: Verify Supported Operating System
      ansible.builtin.assert:
        that:
          - ansible_os_family in ["Debian", "RedHat"]
        fail_msg: "Unsupported operating system family"
```

Execute:

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

Ansible gathers facts from each managed host and selects the appropriate installation and service tasks.

# 🗁 Conditional Best Practices

* Use `when` for straightforward conditional execution.
* Use native Boolean values instead of quoted Boolean strings.
* Use `is defined` before referencing optional variables.
* Use version-aware tests for software and operating system versions.
* Prefer facts over manually maintained operating system identifiers when appropriate.
* Use `assert` to validate important configuration.
* Use `fail` for explicit rejection conditions.
* Group related conditional tasks using blocks.
* Keep complex expressions readable.
* Avoid unnecessary nested conditionals.
* Remember that lists of conditions under `when` use logical AND.
* Understand the difference between static imports and dynamic includes.
* Test conditional behavior on every supported operating system.

# 🗁 Summary

Ansible conditionals control task execution based on runtime conditions.

Important concepts include:

* The `when` keyword.
* Boolean conditions.
* Comparison operators.
* Logical AND and OR.
* Variable definition checks.
* String and list comparisons.
* Operating system and version conditions.
* Registered task results.
* File existence checks.
* Loop conditions.
* Conditional blocks.
* Imports and includes.
* Assertions and explicit failures.
* Conditional execution with tags.

Conditionals make Ansible playbooks adaptable to different systems, environments, and deployment requirements.

# Ansible Playbook Variables

Variables in Ansible allow you to store reusable values and reference them throughout playbooks, tasks, templates, and roles.

They make automation flexible by separating configuration data from task definitions.

Instead of hardcoding server names, package versions, ports, directory paths, or application settings, you can define variables and reuse them wherever needed.

For example, a web server playbook can use variables to configure different environments without duplicating the entire playbook.

# 🗁 Why Use Variables?

Variables provide several benefits:

* **Reusability:** Define a value once and use it in multiple locations.
* **Flexibility:** Change configuration without rewriting tasks.
* **Maintainability:** Keep configuration data separate from automation logic.
* **Environment management:** Use different values for development, staging, and production.
* **Consistency:** Apply the same configuration across multiple hosts.
* **Dynamic configuration:** Generate files and commands using variable values.

Without variables:

```yaml
tasks:
  - name: Install Nginx
    ansible.builtin.apt:
      name: nginx
      state: present

  - name: Create Web Directory
    ansible.builtin.file:
      path: /var/www/html
      state: directory
```

With variables:

```yaml
vars:
  web_package: nginx
  web_directory: /var/www/html

tasks:
  - name: Install Web Server
    ansible.builtin.apt:
      name: "{{ web_package }}"
      state: present

  - name: Create Web Directory
    ansible.builtin.file:
      path: "{{ web_directory }}"
      state: directory
```

# 🗁 Defining Variables in a Playbook

The `vars` keyword defines variables at the play level.

Example:

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: true

  vars:
    web_package: nginx
    web_service: nginx
    web_root: /var/www/html
    web_port: 80

  tasks:
    - name: Install Web Server
      ansible.builtin.apt:
        name: "{{ web_package }}"
        state: present
        update_cache: true

    - name: Ensure Web Directory Exists
      ansible.builtin.file:
        path: "{{ web_root }}"
        state: directory
        mode: "0755"

    - name: Start Web Server
      ansible.builtin.service:
        name: "{{ web_service }}"
        state: started
        enabled: true
```

Variables defined under `vars` are available to tasks in the same play.

# 🗁 Referencing Variables

Ansible uses Jinja2 expressions to reference variables.

Basic syntax:

```jinja2
{{ variable_name }}
```

Example:

```yaml
vars:
  application_name: inventory-api
  application_port: 3000

tasks:
  - name: Display Application Details
    ansible.builtin.debug:
      msg: "Application {{ application_name }} runs on port {{ application_port }}"
```

Output:

```text
Application inventory-api runs on port 3000
```

Use quotes around YAML values containing Jinja2 expressions, particularly when the expression appears at the beginning of a scalar value.

Correct:

```yaml
name: "{{ package_name }}"
```

Incorrect:

```yaml
name: {{ package_name }}
```

# 🗁 Variables in Task Arguments

Variables can be used in almost any task argument that accepts templated values.

Example:

```yaml
---
- name: Manage Application
  hosts: appservers
  become: true

  vars:
    package_name: nginx
    config_path: /etc/nginx/nginx.conf
    service_name: nginx

  tasks:
    - name: Install Package
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present

    - name: Check Configuration File
      ansible.builtin.stat:
        path: "{{ config_path }}"
      register: config_status

    - name: Display Configuration Status
      ansible.builtin.debug:
        var: config_status.stat.exists

    - name: Start Service
      ansible.builtin.service:
        name: "{{ service_name }}"
        state: started
```

# 🗁 Variables in Separate Files

For larger playbooks, keeping variables in separate files improves organization.

Example project structure:

```text
ansible-project/
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── webservers.yml
├── vars/
│   └── application.yml
└── site.yml
```

Variable file:

`vars/application.yml`

```yaml
application_name: inventory-api
application_port: 3000
application_user: appuser
application_directory: /opt/inventory-api
```

Load the file using `vars_files`:

```yaml
---
- name: Configure Application
  hosts: appservers
  become: true

  vars_files:
    - vars/application.yml

  tasks:
    - name: Display Application Name
      ansible.builtin.debug:
        msg: "{{ application_name }}"

    - name: Create Application Directory
      ansible.builtin.file:
        path: "{{ application_directory }}"
        state: directory
        owner: "{{ application_user }}"
        mode: "0755"
```

The `vars_files` keyword loads variables from external YAML files.

# 🗁 Variables from Group Variables

Ansible supports automatically loading variables from `group_vars` directories.

These variables apply to hosts belonging to the corresponding inventory groups.

Example structure:

```text
ansible-project/
├── inventory/
│   └── hosts.ini
├── group_vars/
│   ├── all.yml
│   └── webservers.yml
└── site.yml
```

Inventory:

`inventory/hosts.ini`

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11

[dbservers]
db01 ansible_host=192.168.1.20
```

Global variables:

`group_vars/all.yml`

```yaml
environment: production
timezone: UTC
```

Web server variables:

`group_vars/webservers.yml`

```yaml
web_package: nginx
web_service: nginx
web_root: /var/www/html
```

Playbook:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Web Server
      ansible.builtin.package:
        name: "{{ web_package }}"
        state: present

    - name: Display Environment
      ansible.builtin.debug:
        msg: "Environment: {{ environment }}"
```

Ansible automatically associates `group_vars/all.yml` with all inventory hosts and `group_vars/webservers.yml` with the `webservers` group when these directories are in the relevant inventory or playbook directory hierarchy.

# 🗁 Variables from Host Variables

Host-specific variables allow different configuration values for individual machines.

Example structure:

```text
ansible-project/
├── inventory/
│   └── hosts.ini
├── host_vars/
│   ├── web01.yml
│   └── web02.yml
└── site.yml
```

Inventory:

```ini
[webservers]
web01 ansible_host=192.168.1.10
web02 ansible_host=192.168.1.11
```

`host_vars/web01.yml`

```yaml
server_role: primary
web_port: 8080
```

`host_vars/web02.yml`

```yaml
server_role: secondary
web_port: 8081
```

Playbook:

```yaml
---
- name: Configure Web Servers
  hosts: webservers

  tasks:
    - name: Display Host Configuration
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} uses port {{ web_port }}"
```

Each host receives its own values.

# 🗁 Variables from Inventory

Variables can be defined directly in inventory files.

Example:

```ini
[webservers]
web01 ansible_host=192.168.1.10 web_port=8080
web02 ansible_host=192.168.1.11 web_port=8081
```

They can also be defined using group variables in INI inventory files:

```ini
[webservers:vars]
web_package=nginx
environment=production
```

For YAML inventory:

```yaml
all:
  children:
    webservers:
      hosts:
        web01:
          ansible_host: 192.168.1.10
          web_port: 8080
        web02:
          ansible_host: 192.168.1.11
          web_port: 8081
      vars:
        web_package: nginx
        environment: production
```

For larger environments, separate `group_vars` and `host_vars` files are generally easier to maintain.

# 🗁 Variables from the Command Line

You can pass variables when executing a playbook using `--extra-vars` or `-e`.

Example:

```bash
ansible-playbook site.yml -e "environment=production"
```

Multiple variables:

```bash
ansible-playbook site.yml -e "environment=production web_port=8080"
```

JSON format:

```bash
ansible-playbook site.yml -e '{"environment":"production","web_port":8080}'
```

External YAML or JSON file:

```bash
ansible-playbook site.yml -e @vars/production.yml
```

Command-line extra variables have very high precedence and can override many other variable definitions.

# 🗁 Default Variable Values

Jinja2's `default` filter provides a fallback when a variable is undefined.

Example:

```yaml
tasks:
  - name: Display Application Port
    ansible.builtin.debug:
      msg: "Port: {{ application_port | default(3000) }}"
```

If `application_port` is undefined, the output uses `3000`.

The default filter can also handle variables that are undefined or false-like, depending on its second argument.

Example:

```yaml
vars:
  application_port: 0

tasks:
  - name: Display Port
    ansible.builtin.debug:
      msg: "{{ application_port | default(3000, true) }}"
```

With the second argument set to `true`, false-like values such as `0`, `false`, and an empty string also trigger the default.

# 🗁 Boolean Variables

Boolean variables represent true or false values.

Example:

```yaml
vars:
  enable_firewall: true
  enable_monitoring: false

tasks:
  - name: Display Firewall Setting
    ansible.builtin.debug:
      msg: "Firewall enabled: {{ enable_firewall }}"

  - name: Enable Firewall
    ansible.builtin.debug:
      msg: "Firewall configuration will be applied"
    when: enable_firewall
```

Use YAML boolean values rather than quoted strings when defining actual Boolean variables.

Correct:

```yaml
enable_firewall: true
```

Less suitable:

```yaml
enable_firewall: "true"
```

The second value is a string, not a Boolean.

# 🗁 Lists as Variables

Lists allow multiple values to be stored in a single variable.

Example:

```yaml
vars:
  packages:
    - nginx
    - curl
    - git

tasks:
  - name: Install Required Packages
    ansible.builtin.package:
      name: "{{ packages }}"
      state: present
```

Ansible's package module accepts a list of package names.

You can also access individual list elements using indexes.

Example:

```yaml
vars:
  ports:
    - 80
    - 443
    - 8080

tasks:
  - name: Display First Port
    ansible.builtin.debug:
      msg: "{{ ports[0] }}"
```

List indexes begin at zero.

# 🗁 Dictionaries as Variables

Dictionaries store related key-value pairs.

Example:

```yaml
vars:
  application:
    name: inventory-api
    port: 3000
    environment: production
    directory: /opt/inventory-api

tasks:
  - name: Display Application Name
    ansible.builtin.debug:
      msg: "{{ application.name }}"

  - name: Display Application Port
    ansible.builtin.debug:
      msg: "{{ application['port'] }}"
```

Both dot notation and bracket notation can access dictionary values.

Bracket notation is useful when dictionary keys contain special characters or conflict with attribute names.

# 🗁 Nested Variables

Variables can contain nested dictionaries and lists.

Example:

```yaml
vars:
  application:
    name: inventory-api
    database:
      host: 192.168.1.20
      port: 5432
      name: inventory
    services:
      - api
      - worker

tasks:
  - name: Display Database Host
    ansible.builtin.debug:
      msg: "{{ application.database.host }}"

  - name: Display Database Port
    ansible.builtin.debug:
      msg: "{{ application.database.port }}"

  - name: Display Services
    ansible.builtin.debug:
      var: application.services
```

Nested structures help organize complex application configuration.

# 🗁 Registered Variables

Registered variables capture the result of a task.

Use the `register` keyword to store task output.

Example:

```yaml
---
- name: Inspect Web Server
  hosts: webservers

  tasks:
    - name: Check Nginx Service
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      register: nginx_status
      changed_when: false
      failed_when: false

    - name: Display Service Output
      ansible.builtin.debug:
        var: nginx_status.stdout
```

The registered result is a structured object that may contain:

* `stdout`: Standard output.
* `stderr`: Standard error.
* `rc`: Return code.
* `changed`: Whether the task reported a change.
* `failed`: Whether the task failed.
* `stdout_lines`: Standard output split into lines.
* `stderr_lines`: Standard error split into lines.

Exact fields depend on the module and task execution.

Registered variables are particularly useful for validation, conditional execution, and troubleshooting.

# 🗁 Facts as Variables

Facts are system information collected from managed hosts.

Ansible gathers facts using the `ansible.builtin.setup` module.

Example:

```yaml
---
- name: Display System Information
  hosts: all
  gather_facts: true

  tasks:
    - name: Display Hostname
      ansible.builtin.debug:
        msg: "{{ ansible_hostname }}"

    - name: Display Operating System
      ansible.builtin.debug:
        msg: "{{ ansible_distribution }}"

    - name: Display IP Address
      ansible.builtin.debug:
        msg: "{{ ansible_default_ipv4.address }}"
```

Common facts include:

| Fact | Description |
|---|---|
| `ansible_hostname` | System hostname |
| `ansible_fqdn` | Fully qualified domain name |
| `ansible_distribution` | Operating system distribution |
| `ansible_distribution_version` | Distribution version |
| `ansible_architecture` | System architecture |
| `ansible_memtotal_mb` | Total memory in MB |
| `ansible_processor_vcpus` | Number of virtual CPUs |
| `ansible_default_ipv4.address` | Default IPv4 address |

Fact availability depends on the managed host and gathered information.

# 🗁 Variable Precedence

Ansible supports multiple variable sources.

When the same variable is defined in several places, Ansible applies variable precedence rules to determine the effective value.

Some common sources include:

* Role defaults.
* Inventory group variables.
* Inventory host variables.
* Playbook variables.
* Task variables.
* Registered variables and facts.
* Role variables.
* Include and block variables.
* Command-line extra variables.

A simplified precedence overview, from lower to higher, is:

1. Role defaults.
2. Inventory variables.
3. Play variables.
4. Role variables.
5. Task variables.
6. Command-line extra variables.

This is an illustrative overview, not the complete precedence order. Ansible has more specific rules for inventory sources, role parameters, include variables, `set_fact`, and other variable mechanisms.

The official variable precedence documentation defines the complete ordering.

Example:

```yaml
---
- name: Variable Precedence Example
  hosts: localhost
  connection: local

  vars:
    application_port: 3000

  tasks:
    - name: Display Application Port
      ansible.builtin.debug:
        var: application_port
```

Execute:

```bash
ansible-playbook site.yml -e "application_port=8080"
```

The output uses `8080` because command-line extra variables have higher precedence than ordinary play variables.

# 🗁 Variable Naming Rules

Use clear and consistent variable names.

Recommended:

```yaml
application_name: inventory-api
database_host: 192.168.1.20
nginx_port: 80
enable_monitoring: true
```

Avoid ambiguous names:

```yaml
x: inventory-api
value: 80
data: production
```

Good naming practices:

* Use descriptive names.
* Prefer lowercase letters.
* Separate words using underscores.
* Avoid unnecessary abbreviations.
* Use consistent prefixes for related variables.
* Avoid reserved or confusing names.
* Do not redefine important Ansible magic variables.

# 🗁 Ansible Magic Variables

Magic variables are special variables automatically provided by Ansible.

They expose information about the current play, host, inventory, and execution context.

Common examples:

| Variable | Purpose |
|---|---|
| `inventory_hostname` | Current inventory hostname |
| `ansible_play_hosts` | Hosts participating in the current play |
| `ansible_play_batch` | Hosts in the current execution batch |
| `groups` | Inventory groups and their hosts |
| `hostvars` | Variables and facts associated with inventory hosts |
| `group_names` | Groups containing the current host |
| `playbook_dir` | Directory containing the current playbook |
| `role_name` | Current role name when applicable |

Example:

```yaml
tasks:
  - name: Display Current Host
    ansible.builtin.debug:
      msg: "Managing {{ inventory_hostname }}"

  - name: Display Host Groups
    ansible.builtin.debug:
      var: group_names

  - name: Display Web Server Inventory
    ansible.builtin.debug:
      var: groups['webservers']
```

Magic variables are useful when automation needs information about the inventory or current execution context.

# 🗁 Best Practices for Variables

* Separate configuration values from task definitions.
* Store reusable configuration in `group_vars` and `host_vars`.
* Use `vars_files` for structured external configuration.
* Use descriptive and consistent variable names.
* Avoid duplicating values across multiple playbooks.
* Use `default` filters for optional values.
* Prefer native YAML types such as lists, dictionaries, and Booleans.
* Understand variable precedence before overriding configuration.
* Avoid storing passwords and tokens in ordinary plaintext variable files.
* Use Ansible Vault for sensitive variable data.
* Keep environment-specific values separate.
* Avoid excessive nesting when simpler structures are sufficient.

# 🗁 Summary

Ansible variables make playbooks reusable, configurable, and maintainable.

Important concepts include:

* Play-level variables using `vars`.
* External variable files using `vars_files`.
* Inventory variables.
* `group_vars` and `host_vars`.
* Command-line variables using `--extra-vars`.
* Default values using the `default` filter.
* Lists and dictionaries.
* Registered variables.
* System facts.
* Magic variables.
* Variable precedence.

A well-organized variable structure makes automation easier to reuse across multiple hosts and environments.

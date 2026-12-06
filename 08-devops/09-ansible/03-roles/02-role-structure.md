# Ansible Role Structure

Ansible role structure defines how automation components are organized inside a reusable role.

A well-designed role separates tasks, variables, handlers, templates, static files, and metadata into dedicated directories.

This organization makes automation easier to understand, test, maintain, and reuse across different projects and environments.

Understanding role structure is essential when building production-grade Ansible automation.

# 🗁 Standard Role Directory Layout

Ansible uses a conventional directory structure for roles.

Example:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── files/
    │   └── index.html
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── tests/
    │   ├── inventory
    │   └── test.yml
    ├── vars/
    │   └── main.yml
    └── README.md
```

Each directory has a specific responsibility.

| Directory | Responsibility |
|---|---|
| `defaults/` | Default configurable variables |
| `files/` | Static files |
| `handlers/` | Event-driven tasks |
| `meta/` | Role metadata and dependencies |
| `tasks/` | Main automation tasks |
| `templates/` | Jinja2 templates |
| `tests/` | Optional role tests |
| `vars/` | Role variables |
| `README.md` | Documentation |

The only essential directory for a functional role is generally `tasks/` with its `main.yml` entry point. Other directories are optional.

# 🗁 Tasks Directory

The `tasks/` directory contains the automation operations performed by the role.

Its primary entry point is:

```text
tasks/
└── main.yml
```

Example:

`tasks/main.yml`

```yaml
---
- name: Install Nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Ensure Nginx Is Running
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

Ansible automatically loads `tasks/main.yml` when the role executes.

For larger roles, tasks can be divided into multiple files.

Example:

```text
tasks/
├── main.yml
├── install.yml
├── configure.yml
├── service.yml
└── validate.yml
```

The main task file can include them:

```yaml
---
- name: Install Nginx
  ansible.builtin.import_tasks: install.yml

- name: Configure Nginx
  ansible.builtin.import_tasks: configure.yml

- name: Manage Nginx Service
  ansible.builtin.import_tasks: service.yml

- name: Validate Nginx
  ansible.builtin.import_tasks: validate.yml
```

This approach separates installation, configuration, service management, and validation.

# 🗁 Defaults Directory

The `defaults/` directory contains default variable definitions.

Entry point:

```text
defaults/
└── main.yml
```

Example:

`defaults/main.yml`

```yaml
---
nginx_package: nginx
nginx_service: nginx
nginx_port: 80
nginx_worker_processes: auto
nginx_document_root: /var/www/html
nginx_enable_service: true
```

Role defaults have very low variable precedence.

They are designed to be overridden by users through inventory variables, playbook variables, or other higher-precedence variable sources.

For example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  roles:
    - role: nginx
      vars:
        nginx_port: 8080
        nginx_document_root: /var/www/application
```

This makes the role reusable without modifying its internal files.

# 🗁 Variables Directory

The `vars/` directory contains role-specific variables.

Entry point:

```text
vars/
└── main.yml
```

Example:

`vars/main.yml`

```yaml
---
nginx_config_file: /etc/nginx/nginx.conf
nginx_config_directory: /etc/nginx/conf.d
nginx_system_user: www-data
```

Role variables generally have higher precedence than role defaults.

Use `vars/` for internal values that are not intended to be routinely customized by role consumers.

Avoid putting every configurable value in this directory because doing so makes the role harder to customize.

# 🗁 Files Directory

The `files/` directory stores static files that the role can copy to managed hosts.

Example:

```text
files/
├── index.html
├── robots.txt
└── maintenance.html
```

Task:

```yaml
---
- name: Deploy Website Homepage
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: "0644"
```

When the source path is relative, Ansible searches the role's `files/` directory.

Static files are copied without Jinja2 template rendering.

# 🗁 Templates Directory

The `templates/` directory contains Jinja2 templates.

Example:

```text
templates/
├── nginx.conf.j2
├── application.env.j2
└── virtual-host.conf.j2
```

Template:

`templates/nginx.conf.j2`

```nginx
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};

    root {{ nginx_document_root }};

    location / {
        index index.html;
    }
}
```

Task:

```yaml
---
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/application.conf
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx
```

Templates allow configuration files to be generated dynamically using variables, conditions, loops, and filters.

# 🗁 Handlers Directory

The `handlers/` directory contains handlers triggered by task notifications.

Entry point:

```text
handlers/
└── main.yml
```

Example:

`handlers/main.yml`

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: nginx
    state: restarted

- name: Reload Nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

A task can notify these handlers:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/application.conf
  notify: Restart Nginx
```

Handlers execute when notified by tasks that report changes, normally at handler flush points.

# 🗁 Metadata Directory

The `meta/` directory stores role metadata.

Entry point:

```text
meta/
└── main.yml
```

Example:

`meta/main.yml`

```yaml
---
galaxy_info:
  author: DevOps Team
  description: Reusable Nginx configuration role
  company: Example Organization
  license: MIT
  min_ansible_version: "2.15"

dependencies: []
```

Metadata can describe the role and declare dependencies.

Dependencies allow one role to declare that another role should execute before it.

Example:

```yaml
---
dependencies:
  - role: common
  - role: security
```

When the role is used, Ansible processes its declared dependencies as part of role execution.

Avoid unnecessary dependencies because they increase coupling between roles.

# 🗁 Role Dependencies

A role can depend on other roles.

For example, an application role may require a common configuration role and a database client role.

Project structure:

```text
roles/
├── common/
│   └── tasks/
│       └── main.yml
├── database_client/
│   └── tasks/
│       └── main.yml
└── application/
    ├── meta/
    │   └── main.yml
    └── tasks/
        └── main.yml
```

Application metadata:

`roles/application/meta/main.yml`

```yaml
---
dependencies:
  - role: common

  - role: database_client
```

When the application role executes, Ansible also processes its dependencies.

Dependencies may also receive variables:

```yaml
---
dependencies:
  - role: database_client
    vars:
      database_client_package: postgresql-client
```

Role dependencies are useful when a role requires other automation components to establish its prerequisites.

# 🗁 Role Entry Points

Ansible uses `main.yml` as the conventional entry point for each role component directory.

For example:

```text
roles/nginx/
├── tasks/
│   └── main.yml
├── handlers/
│   └── main.yml
├── defaults/
│   └── main.yml
└── vars/
    └── main.yml
```

The main task file can import or include additional task files.

Example:

```yaml
---
- name: Import Installation Tasks
  ansible.builtin.import_tasks: install.yml

- name: Import Configuration Tasks
  ansible.builtin.import_tasks: configure.yml
```

For handlers, the main file can also import additional handler files.

This keeps the role organized while preserving standard entry points.

# 🗁 Organizing Large Task Files

A large `tasks/main.yml` file becomes difficult to maintain.

Separate tasks according to their responsibility.

Example:

```text
tasks/
├── main.yml
├── prerequisites.yml
├── installation.yml
├── configuration.yml
├── permissions.yml
├── service.yml
└── validation.yml
```

Main task file:

```yaml
---
- name: Install Prerequisites
  ansible.builtin.import_tasks: prerequisites.yml

- name: Install Application
  ansible.builtin.import_tasks: installation.yml

- name: Configure Application
  ansible.builtin.import_tasks: configuration.yml

- name: Configure Permissions
  ansible.builtin.import_tasks: permissions.yml

- name: Manage Application Service
  ansible.builtin.import_tasks: service.yml

- name: Validate Application
  ansible.builtin.import_tasks: validation.yml
```

Static imports make the task structure visible during playbook parsing.

For runtime-dependent inclusion, use `ansible.builtin.include_tasks`.

# 🗁 Conditional Task Files

Roles can organize operating-system-specific tasks into separate files.

Example:

```text
tasks/
├── main.yml
├── debian.yml
└── redhat.yml
```

Main task file:

```yaml
---
- name: Install Debian Packages
  ansible.builtin.import_tasks: debian.yml
  when: ansible_os_family == "Debian"

- name: Install Red Hat Packages
  ansible.builtin.import_tasks: redhat.yml
  when: ansible_os_family == "RedHat"
```

Debian tasks:

`tasks/debian.yml`

```yaml
---
- name: Install Nginx on Debian
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
```

Red Hat tasks:

`tasks/redhat.yml`

```yaml
---
- name: Install Nginx on Red Hat
  ansible.builtin.dnf:
    name: nginx
    state: present
```

Static import conditions are applied to the imported tasks.

This structure keeps platform-specific operations separate.

# 🗁 Optional Role Directories

Ansible roles may also contain additional directories for organization and testing.

Example:

```text
roles/
└── application/
    ├── docs/
    ├── examples/
    ├── library/
    ├── module_utils/
    ├── plugins/
    ├── tests/
    └── README.md
```

These are not all standard role component directories.

They may be used by particular projects or collection layouts for documentation, examples, custom modules, plugins, and tests.

A role does not need all of them.

# 🗁 Role Documentation

A role should contain a `README.md` explaining its purpose and usage.

A useful README should document:

* Role purpose.
* Supported operating systems.
* Requirements.
* Installation instructions.
* Role variables.
* Default values.
* Example playbooks.
* Dependencies.
* Execution commands.
* Testing instructions.

Example:

`roles/nginx/README.md`

```markdown
# Nginx Role

Installs and configures Nginx on supported Linux systems.

### 🖆 Requirements

- Ansible
- SSH access to managed hosts
- Privilege escalation for package installation

### 🖆 Role Variables

| Variable | Default | Description |
|---|---|---|
| nginx_package | nginx | Package name |
| nginx_port | 80 | Listening port |
| nginx_document_root | /var/www/html | Website directory |

### 🖆 Example

```yaml
- hosts: webservers
  become: true
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
```

### 🖆 Execution

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

```

Good documentation makes a role easier for other engineers to understand and reuse.

# 🗁 Testing Directory

The `tests/` directory can contain files used to test a role.

A simple structure:

```text
tests/
├── inventory
└── test.yml
```

Example inventory:

```ini
[webservers]
localhost ansible_connection=local
```

Example test playbook:

```yaml
---
- name: Test Nginx Role
  hosts: webservers
  become: true

  roles:
    - nginx

  tasks:
    - name: Verify Nginx Service
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Assert Nginx Is Active
      ansible.builtin.assert:
        that:
          - nginx_status.stdout == "active"
```

For more advanced role testing, Ansible projects commonly use Molecule and appropriate testing environments.

# 🗁 Role Naming Conventions

Use clear and consistent role names.

Recommended:

```text
roles/
├── nginx/
├── postgresql/
├── docker/
├── monitoring/
├── common/
└── application/
```

Avoid ambiguous names:

```text
roles/
├── role1/
├── setup/
├── misc/
└── test/
```

Good naming conventions help engineers identify a role's responsibility without inspecting its implementation.

# 🗁 Complete Production-Oriented Role Layout

A larger infrastructure automation project may use the following organization:

```text
ansible-infrastructure/
├── ansible.cfg
├── inventory/
│   ├── development/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   ├── staging/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   └── production/
│       ├── hosts.yml
│       └── group_vars/
├── playbooks/
│   ├── site.yml
│   ├── webservers.yml
│   └── databases.yml
├── roles/
│   ├── common/
│   │   ├── defaults/
│   │   ├── handlers/
│   │   ├── tasks/
│   │   └── templates/
│   ├── nginx/
│   │   ├── defaults/
│   │   ├── handlers/
│   │   ├── meta/
│   │   ├── tasks/
│   │   ├── templates/
│   │   └── vars/
│   ├── postgresql/
│   │   ├── defaults/
│   │   ├── handlers/
│   │   ├── tasks/
│   │   └── templates/
│   └── monitoring/
│       ├── defaults/
│       ├── handlers/
│       └── tasks/
├── requirements.yml
└── README.md
```

This structure separates:

* Environment-specific inventory.
* Playbook orchestration.
* Reusable role implementations.
* External role and collection dependencies.
* Project documentation.

It is suitable for infrastructure automation that needs to support multiple environments.

# 🗁 Role Structure Best Practices

* Follow Ansible's conventional role directory layout.
* Keep each role focused on one responsibility.
* Use `tasks/main.yml` as the role's task entry point.
* Divide large task files into smaller logical files.
* Put customizable values in `defaults/main.yml`.
* Keep internal variables in `vars/main.yml` only when appropriate.
* Separate static files from Jinja2 templates.
* Keep handlers focused on change-triggered operations.
* Declare only necessary role dependencies.
* Document variables, requirements, and usage.
* Separate environment-specific values from reusable role logic.
* Test roles independently before using them in production.
* Avoid creating directories that have no meaningful purpose.

# 🗁 Summary

Ansible role structure organizes automation into reusable components.

Important directories include:

* `tasks/` for automation tasks.
* `defaults/` for default variables.
* `vars/` for role variables.
* `files/` for static files.
* `templates/` for dynamic configuration.
* `handlers/` for event-driven tasks.
* `meta/` for metadata and dependencies.
* `tests/` for optional testing.
* `README.md` for documentation.

A consistent role structure improves maintainability, portability, collaboration, and scalability across infrastructure automation projects.

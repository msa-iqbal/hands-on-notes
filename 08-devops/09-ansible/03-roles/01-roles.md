# Ansible Roles

Ansible roles provide a standardized way to organize and reuse automation content.

As Ansible projects grow, playbooks can become large and difficult to maintain. Tasks, variables, handlers, templates, and files may be scattered across multiple directories.

Roles solve this problem by organizing related automation components into a predictable directory structure.

A role can represent a complete operational responsibility, such as:

* Installing and configuring Nginx.
* Deploying an application.
* Managing PostgreSQL.
* Configuring Linux users.
* Setting up monitoring agents.
* Applying server security configurations.

Instead of duplicating automation across playbooks, you can create a role once and reuse it across multiple environments.

# 🗁 What Is an Ansible Role?

An Ansible role is a reusable collection of related automation components organized into predefined directories.

A role can contain:

| Directory | Purpose |
|---|---|
| `tasks/` | Main automation tasks |
| `handlers/` | Event-driven tasks |
| `defaults/` | Default variables with low precedence |
| `vars/` | Role variables with higher precedence |
| `files/` | Static files copied to managed hosts |
| `templates/` | Jinja2 templates |
| `meta/` | Role metadata and dependencies |
| `tests/` | Optional testing files |
| `README.md` | Role documentation |

Not every directory is required. Ansible loads the components that exist.

# 🗁 Why Use Roles?

Roles provide several architectural benefits.

**Reusability**

A role can be reused by multiple playbooks and projects.

**Maintainability**

Related automation components remain together.

**Modularity**

Large automation projects can be divided into smaller responsibilities.

**Consistency**

The same configuration logic can be applied across multiple environments.

**Collaboration**

Different engineers can develop and maintain independent roles.

**Scalability**

Roles make it easier to manage automation across many servers and applications.

# 🗁 Basic Role Structure

A typical role has the following structure:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── vars/
    │   └── main.yml
    └── README.md
```

The role name in this example is `nginx`.

Ansible automatically recognizes standard role directories and loads their contents according to role execution rules.

The `main.yml` file is the conventional entry point for each role component directory.

# 🗁 Creating Your First Role

Ansible provides the `ansible-galaxy` command to create role directory structures.

Create a project directory:

```bash
mkdir ansible-roles
cd ansible-roles
```

Create a role:

```bash
ansible-galaxy role init nginx
```

Expected structure:

```text
nginx/
├── README.md
├── defaults/
│   └── main.yml
├── files/
├── handlers/
│   └── main.yml
├── meta/
│   └── main.yml
├── tasks/
│   └── main.yml
├── templates/
├── tests/
│   ├── inventory
│   └── test.yml
└── vars/
    └── main.yml
```

The generated structure provides a starting point for developing a reusable role.

# 🗁 Role Tasks

The `tasks/main.yml` file contains the primary tasks executed by the role.

Example:

`roles/nginx/tasks/main.yml`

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

These tasks install Nginx and ensure that its service is running.

The role can now be included in a playbook.

# 🗁 Role Defaults

The `defaults/` directory contains default variable values.

Example:

`roles/nginx/defaults/main.yml`

```yaml
---
nginx_package: nginx
nginx_service: nginx
nginx_port: 80
nginx_document_root: /var/www/html
```

Defaults have very low variable precedence.

They are intended to be overridden by inventory variables, playbook variables, or other higher-precedence sources.

This makes them ideal for configurable roles.

# 🗁 Role Variables

The `vars/` directory contains role variables.

Example:

`roles/nginx/vars/main.yml`

```yaml
---
nginx_configuration_path: /etc/nginx/nginx.conf
nginx_configuration_directory: /etc/nginx/conf.d
```

Role variables generally have higher precedence than role defaults.

Use them for values that are intended to remain internal to the role rather than being routinely customized by users.

For values that users should configure, prefer `defaults/main.yml`.

# 🗁 Role Handlers

The `handlers/` directory contains handlers used by the role.

Example:

`roles/nginx/handlers/main.yml`

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: restarted
```

A task can notify this handler:

`roles/nginx/tasks/main.yml`

```yaml
---
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ nginx_configuration_path }}"
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx
```

When the configuration changes, the handler is notified.

Role handlers are integrated into Ansible's handler execution system.

# 🗁 Role Templates

The `templates/` directory contains Jinja2 templates.

Example:

`roles/nginx/templates/nginx.conf.j2`

```nginx
user www-data;
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    server {
        listen {{ nginx_port }};
        server_name _;

        root {{ nginx_document_root }};

        location / {
            index index.html;
        }
    }
}
```

The role task can deploy the template:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ nginx_configuration_path }}"
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx
```

Ansible renders the template using the role's available variables.

# 🗁 Role Static Files

The `files/` directory stores static files that can be copied to managed hosts.

Example structure:

```text
roles/
└── nginx/
    ├── files/
    │   └── index.html
    └── tasks/
        └── main.yml
```

Task:

```yaml
- name: Deploy Website Homepage
  ansible.builtin.copy:
    src: index.html
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: "0644"
```

When a role task references a relative file path, Ansible searches the role's `files/` directory.

Use `files/` for static content and `templates/` for content that requires variable substitution.

# 🗁 Role Metadata

The `meta/` directory contains role metadata and dependency information.

Example:

`roles/nginx/meta/main.yml`

```yaml
---
galaxy_info:
  author: DevOps Team
  description: Install and configure Nginx
  company: Example Organization
  license: MIT
  min_ansible_version: "2.15"

dependencies: []
```

Metadata can describe the role and declare dependencies on other roles.

The metadata structure and supported fields depend on the Ansible Galaxy and collection specifications being used.

# 🗁 Using a Role in a Playbook

There are several ways to execute roles in a playbook.

The most common approach is using `roles`.

Example project:

```text
ansible-roles/
├── inventory/
│   └── hosts.ini
├── roles/
│   └── nginx/
│       ├── defaults/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── handlers/
│           └── main.yml
└── site.yml
```

Playbook:

`site.yml`

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  roles:
    - nginx
```

Ansible looks for the role in configured role search paths, including the project's `roles/` directory when it is in the expected location.

Execute:

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

Ansible loads and executes the Nginx role.

# 🗁 Passing Variables to Roles

You can customize a role by passing variables when including it.

Example:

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

These variables override the role's defaults.

This approach allows the same role to support different deployment configurations.

# 🗁 Using Roles with Tasks

The `ansible.builtin.include_role` module dynamically includes a role during task execution.

Example:

```yaml
---
- name: Configure Application Servers
  hosts: appservers
  become: true

  tasks:
    - name: Prepare Application Environment
      ansible.builtin.debug:
        msg: "Preparing application environment"

    - name: Configure Nginx Role
      ansible.builtin.include_role:
        name: nginx
      vars:
        nginx_port: 8080

    - name: Complete Configuration
      ansible.builtin.debug:
        msg: "Configuration completed"
```

The role executes at the position where `include_role` appears in the task sequence.

This provides more control over execution order than the play-level `roles` section.

# 🗁 Static Role Import

The `ansible.builtin.import_role` module statically imports role tasks.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Import Nginx Role
      ansible.builtin.import_role:
        name: nginx
```

Static imports are processed during playbook parsing.

Dynamic includes are processed during task execution.

This distinction affects task listing, tags, conditionals, and variable handling.

# 🗁 Roles and Execution Order

When using the play-level `roles` section, Ansible executes roles in the order they are listed.

Example:

```yaml
---
- name: Configure Application Infrastructure
  hosts: appservers
  become: true

  roles:
    - common
    - nginx
    - application
    - monitoring
```

The general execution order for a traditional play is:

1. `pre_tasks`.
2. Roles listed under `roles`.
3. Ordinary `tasks`.
4. `post_tasks`.
5. Pending handlers at handler flush points.

Handlers are executed according to notification and handler flush behavior, not simply as ordinary sequential tasks.

# 🗁 Role Search Paths

Ansible searches configured role paths to locate roles.

Display configured role paths:

```bash
ansible-config dump --only-changed
```

Inspect the role search path configuration:

```bash
ansible-config dump | grep DEFAULT_ROLES_PATH
```

A common project layout is:

```text
project/
├── ansible.cfg
├── inventory/
├── roles/
└── site.yml
```

Configuration:

`ansible.cfg`

```ini
[defaults]
roles_path = ./roles
inventory = ./inventory/hosts.ini
```

This allows playbooks to locate roles inside the project's `roles/` directory.

# 🗁 Installing Roles from Ansible Galaxy

Ansible Galaxy provides a distribution mechanism for sharing and installing reusable automation content.

Install a role:

```bash
ansible-galaxy role install geerlingguy.nginx
```

Install into a specific directory:

```bash
ansible-galaxy role install geerlingguy.nginx -p ./roles
```

List installed roles:

```bash
ansible-galaxy role list
```

Install roles from a requirements file:

```yaml
---
roles:
  - name: geerlingguy.nginx
    version: "3.2.0"
```

Save this as:

`requirements.yml`

Install:

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
```

Pinning versions helps maintain consistent automation across environments.

# 🗁 Roles and Ansible Collections

Roles can also be distributed through Ansible collections.

Collections provide a larger packaging structure containing:

* Roles.
* Modules.
* Plugins.
* Module utilities.
* Documentation.

Example installation:

```bash
ansible-galaxy collection install community.general
```

A role inside a collection can be referenced using its fully qualified collection name:

```yaml
---
- name: Configure Infrastructure
  hosts: all

  roles:
    - community.general.some_role
```

The role must actually exist in the installed collection.

Collections provide a standardized distribution mechanism for reusable Ansible content.

# 🗁 Practical Example: Complete Nginx Role

Create the following project:

```text
ansible-nginx-project/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── roles/
│   └── nginx/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       └── templates/
│           └── nginx.conf.j2
└── site.yml
```

Configuration:

`ansible.cfg`

```ini
[defaults]
inventory = ./inventory/hosts.ini
roles_path = ./roles
```

Inventory:

`inventory/hosts.ini`

```ini
[webservers]
web01 ansible_host=192.168.1.10
```

Default variables:

`roles/nginx/defaults/main.yml`

```yaml
---
nginx_package: nginx
nginx_service: nginx
nginx_port: 80
nginx_document_root: /var/www/html
```

Tasks:

`roles/nginx/tasks/main.yml`

```yaml
---
- name: Install Nginx
  ansible.builtin.package:
    name: "{{ nginx_package }}"
    state: present

- name: Ensure Web Root Exists
  ansible.builtin.file:
    path: "{{ nginx_document_root }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/application.conf
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx

- name: Ensure Nginx Is Enabled and Running
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: started
    enabled: true
```

Template:

`roles/nginx/templates/nginx.conf.j2`

```nginx
server {
    listen {{ nginx_port }};
    server_name _;

    root {{ nginx_document_root }};

    location / {
        index index.html;
    }
}
```

Handler:

`roles/nginx/handlers/main.yml`

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: restarted
```

Main playbook:

`site.yml`

```yaml
---
- name: Deploy Nginx Web Servers
  hosts: webservers
  become: true

  roles:
    - role: nginx
      vars:
        nginx_port: 8080
        nginx_document_root: /var/www/application
```

Execute:

```bash
ansible-playbook site.yml
```

The role installs Nginx, creates the document root, deploys the configuration, and starts the service.

If the rendered configuration changes, the handler restarts Nginx.

For production environments, also validate the generated Nginx configuration before applying a restart, and ensure the target operating system's package and service configuration matches the role.

# 🗁 Role Development Best Practices

* Give each role one clear responsibility.
* Keep tasks focused and logically organized.
* Put user-customizable values in `defaults/main.yml`.
* Reserve `vars/main.yml` for values that should not normally be overridden.
* Use descriptive task and handler names.
* Keep static files in `files/`.
* Use Jinja2 templates for dynamic configuration.
* Notify handlers instead of restarting services unconditionally.
* Document required variables and supported platforms.
* Pin external role and collection versions.
* Test roles independently.
* Avoid unnecessary dependencies between roles.
* Keep roles portable across compatible environments.
* Use fully qualified collection names for modules and plugins.

# 🗁 Summary

Ansible roles provide a modular structure for organizing reusable automation.

Important concepts include:

* Role directory structure.
* Tasks, handlers, and variables.
* Defaults and role variables.
* Static files and templates.
* Role metadata.
* Using roles in playbooks.
* Passing variables to roles.
* `include_role` and `import_role`.
* Role execution order.
* Role search paths.
* Ansible Galaxy.
* Ansible collections.
* Role development practices.

Roles make large Ansible projects easier to maintain, reuse, test, and scale.

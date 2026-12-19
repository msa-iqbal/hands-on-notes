# Reusable Ansible Roles

Reusable Ansible roles are modular automation components designed to work across multiple playbooks, projects, servers, and environments.

Instead of writing the same installation and configuration tasks repeatedly, you can develop a role once and reuse it wherever the same operational responsibility is required.

For example, an Nginx role can be reused to configure web servers in development, staging, and production environments by changing its variables rather than modifying its implementation.

Reusable roles are fundamental to scalable infrastructure automation.

# 🗁 Understanding Role Reusability

A reusable role separates automation logic from environment-specific configuration.

Consider two environments:

| Configuration | Development | Production |
|---|---|---|
| Nginx port | 8080 | 80 |
| Worker processes | 2 | auto |
| Document root | `/var/www/dev` | `/var/www/html` |
| Environment | development | production |

Without reusable roles, you might maintain separate playbooks for each environment.

With reusable roles, you maintain one implementation and supply different variable values.

# 🗁 Designing Reusable Roles

A good reusable role should have:

* A clearly defined responsibility.
* Configurable defaults.
* Minimal external dependencies.
* Portable tasks.
* Predictable behavior.
* Appropriate handlers.
* Clear documentation.
* Testable automation logic.

Example role structure:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   ├── main.yml
    │   ├── install.yml
    │   └── configure.yml
    ├── templates/
    │   └── nginx.conf.j2
    └── README.md
```

The role should not assume that every environment uses identical ports, paths, package names, or service settings.

# 🗁 Configurable Role Defaults

The `defaults/main.yml` file defines values that consumers can override.

Example:

`roles/nginx/defaults/main.yml`

```yaml
---
nginx_package: nginx
nginx_service: nginx

nginx_port: 80
nginx_worker_processes: auto

nginx_document_root: /var/www/html
nginx_server_name: localhost

nginx_enable_service: true
```

These values establish the default behavior of the role.

A playbook can override them:

```yaml
---
- name: Configure Development Web Servers
  hosts: development
  become: true

  roles:
    - role: nginx
      vars:
        nginx_port: 8080
        nginx_document_root: /var/www/development
        nginx_server_name: dev.example.com
```

This allows the same role to support different configurations without changing its implementation.

# 🗁 Avoiding Hardcoded Values

Hardcoded values reduce portability.

Less reusable:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Deploy Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/conf.d/default.conf
```

More reusable:

```yaml
---
- name: Install Nginx
  ansible.builtin.package:
    name: "{{ nginx_package }}"
    state: present

- name: Deploy Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ nginx_configuration_file }}"
```

The corresponding defaults:

```yaml
---
nginx_package: nginx
nginx_configuration_file: /etc/nginx/conf.d/default.conf
```

Using variables allows users to adapt the role to different environments.

Not every value should be configurable. Expose meaningful configuration options rather than creating variables for every internal implementation detail.

# 🗁 Supporting Multiple Operating Systems

A reusable role may need to support multiple Linux distributions.

Operating systems can differ in:

* Package names.
* Package managers.
* Service names.
* Configuration paths.
* Default users and groups.
* Firewall management tools.

Use operating system facts and conditional task files to handle these differences.

Example structure:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    └── tasks/
        ├── main.yml
        ├── debian.yml
        └── redhat.yml
```

Main task file:

`roles/nginx/tasks/main.yml`

```yaml
---
- name: Install Nginx on Debian Systems
  ansible.builtin.import_tasks: debian.yml
  when: ansible_os_family == "Debian"

- name: Install Nginx on Red Hat Systems
  ansible.builtin.import_tasks: redhat.yml
  when: ansible_os_family == "RedHat"
```

Debian tasks:

`roles/nginx/tasks/debian.yml`

```yaml
---
- name: Install Nginx on Debian
  ansible.builtin.apt:
    name: "{{ nginx_package }}"
    state: present
    update_cache: true
```

Red Hat tasks:

`roles/nginx/tasks/redhat.yml`

```yaml
---
- name: Install Nginx on Red Hat
  ansible.builtin.dnf:
    name: "{{ nginx_package }}"
    state: present
```

Defaults:

```yaml
---
nginx_package: nginx
```

The `ansible.builtin.package` module can also provide a portable package-management interface when the package name and required behavior are consistent across supported platforms.

# 🗁 Environment-Specific Role Configuration

A reusable role should not contain development or production settings directly in its task implementation.

Instead, define environment-specific values in inventory variables.

Example project:

```text
ansible-project/
├── inventory/
│   ├── development/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   │       └── webservers.yml
│   └── production/
│       ├── hosts.yml
│       └── group_vars/
│           └── webservers.yml
├── roles/
│   └── nginx/
└── site.yml
```

Development variables:

`inventory/development/group_vars/webservers.yml`

```yaml
---
nginx_port: 8080
nginx_server_name: dev.example.com
nginx_document_root: /var/www/development
```

Production variables:

`inventory/production/group_vars/webservers.yml`

```yaml
---
nginx_port: 80
nginx_server_name: example.com
nginx_document_root: /var/www/html
```

Run the same playbook against different inventories:

```bash
ansible-playbook -i inventory/development/hosts.yml site.yml
```

```bash
ansible-playbook -i inventory/production/hosts.yml site.yml
```

The role remains unchanged while its configuration varies by environment.

# 🗁 Reusing a Role Across Multiple Playbooks

A single role can be included in several playbooks.

Example:

```text
playbooks/
├── webservers.yml
├── application.yml
└── infrastructure.yml

roles/
├── nginx/
├── common/
└── monitoring/
```

Web server playbook:

```yaml
---
- name: Configure Web Servers
  hosts: webservers
  become: true

  roles:
    - common
    - nginx
```

Application playbook:

```yaml
---
- name: Configure Application Servers
  hosts: appservers
  become: true

  roles:
    - common
    - monitoring
```

Infrastructure playbook:

```yaml
---
- name: Configure Infrastructure
  hosts: all
  become: true

  roles:
    - common
    - monitoring
```

Each playbook reuses existing automation components rather than duplicating tasks.

# 🗁 Reusing Roles with Different Variables

The same role can be included more than once with different parameters.

For example, a project might configure separate Nginx instances for different applications.

Using `include_role`:

```yaml
---
- name: Configure Multiple Web Applications
  hosts: webservers
  become: true

  tasks:
    - name: Configure Application A
      ansible.builtin.include_role:
        name: nginx
      vars:
        nginx_port: 8080
        nginx_server_name: app-a.example.com
        nginx_document_root: /var/www/app-a

    - name: Configure Application B
      ansible.builtin.include_role:
        name: nginx
      vars:
        nginx_port: 8081
        nginx_server_name: app-b.example.com
        nginx_document_root: /var/www/app-b
```

When the same role is dynamically included multiple times, Ansible's role deduplication behavior differs from traditional play-level role execution. Dynamic inclusion is useful when each invocation needs independent parameters.

The role's internal implementation must also support multiple instances correctly. For example, avoid writing both configurations to the same destination file or assigning conflicting handler behavior.

# 🗁 Role Parameters and Variable Precedence

Variables can be passed to roles in several ways.

Example:

```yaml
---
- name: Configure Web Servers
  hosts: webservers

  vars:
    nginx_port: 8080

  roles:
    - role: nginx
      vars:
        nginx_server_name: example.com
```

Role parameters and other variable sources have different precedence rules.

Ansible's role parameter variables have very high precedence. When a value must remain configurable through ordinary inventory variables, prefer designing the role around its defaults and avoid unnecessary parameter-based overrides.

Understanding variable precedence prevents unexpected configuration behavior.

# 🗁 Reusable Role Handlers

Handlers should be reusable and configurable rather than relying on hardcoded service names.

Example:

`roles/nginx/defaults/main.yml`

```yaml
---
nginx_service: nginx
```

`roles/nginx/handlers/main.yml`

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: restarted
```

A configuration task can notify the handler:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ nginx_configuration_file }}"
    mode: "0644"
  notify: Restart Nginx
```

This allows the role to adapt its service name and configuration location when necessary.

# 🗁 Using Listen Topics in Reusable Roles

The `listen` keyword separates notification topics from individual handler names.

Example:

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
  listen: nginx configuration changed

- name: Reload Monitoring Agent
  ansible.builtin.service:
    name: monitoring-agent
    state: reloaded
  listen: nginx configuration changed
```

Tasks can notify the shared topic:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: nginx configuration changed
```

This makes the notification interface easier to extend when additional handlers are introduced.

# 🗁 Reusable Role Dependencies

A role may depend on other roles to prepare its environment.

Example:

`roles/application/meta/main.yml`

```yaml
---
dependencies:
  - role: common

  - role: monitoring
```

When the application role is used, Ansible processes its dependencies.

Dependencies are useful when a role cannot operate correctly without other automation components.

However, avoid excessive dependencies. Roles should remain loosely coupled whenever possible.

# 🗁 Using Tags with Reusable Roles

Tags allow operators to select specific automation operations.

Example:

```yaml
---
- name: Configure Infrastructure
  hosts: all
  become: true

  roles:
    - role: nginx
      tags:
        - web
        - nginx

    - role: monitoring
      tags:
        - monitoring
```

Execute only Nginx-related automation:

```bash
ansible-playbook site.yml --tags nginx
```

Execute monitoring automation:

```bash
ansible-playbook site.yml --tags monitoring
```

Role-level tags can be useful for selecting entire roles. Use task-level tags when individual operations need more granular selection.

# 🗁 Reusable Role Requirements

A reusable role should clearly define its prerequisites.

For example, an Nginx role may require:

* A supported Linux distribution.
* Python on the managed host when required by the selected modules.
* Privilege escalation for package installation and service management.
* Network access to package repositories.
* Sufficient disk space.
* Compatible Nginx packages.

These requirements should be documented in the role's README.

The role can also validate important assumptions before making changes.

Example:

```yaml
---
- name: Validate Supported Operating System
  ansible.builtin.assert:
    that:
      - ansible_os_family in ["Debian", "RedHat"]
    fail_msg: "This role supports Debian and Red Hat operating system families."
```

# 🗁 Idempotency in Reusable Roles

Idempotency is essential for reliable role reuse.

An idempotent role can execute repeatedly without producing unnecessary changes when the target system already matches the desired state.

Prefer declarative Ansible modules:

```yaml
- name: Ensure Nginx Is Installed
  ansible.builtin.package:
    name: nginx
    state: present
```

Avoid unnecessary shell-based installation:

```yaml
- name: Install Nginx
  ansible.builtin.shell: apt install nginx -y
```

The declarative module understands the desired package state and can determine whether a change is required.

When command or shell operations are necessary, define appropriate change and failure conditions.

# 🗁 Testing Reusable Roles

Testing ensures that a role behaves correctly across supported systems and configurations.

Useful testing approaches include:

**Syntax validation**

```bash
ansible-playbook site.yml --syntax-check
```

**Task listing**

```bash
ansible-playbook site.yml --list-tasks
```

**Check mode**

```bash
ansible-playbook site.yml --check
```

**Diff mode**

```bash
ansible-playbook site.yml --diff
```

**Role execution**

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

**Repeated execution**

Run the same playbook again and verify that unnecessary changes are not reported.

For advanced role testing, Molecule can help create test instances, converge configurations, verify expected behavior, and clean up test environments.

# 🗁 Using Ansible Galaxy for Role Distribution

Ansible Galaxy provides a way to distribute and install reusable roles.

Search for roles:

```bash
ansible-galaxy role search nginx
```

Install a role:

```bash
ansible-galaxy role install geerlingguy.nginx
```

Install into a project directory:

```bash
ansible-galaxy role install geerlingguy.nginx -p ./roles
```

List installed roles:

```bash
ansible-galaxy role list
```

A requirements file can define external role dependencies:

`requirements.yml`

```yaml
---
roles:
  - name: geerlingguy.nginx
    version: "3.2.0"
```

Install dependencies:

```bash
ansible-galaxy role install -r requirements.yml -p ./roles
```

Pinning versions improves repeatability across development and production systems.

# 🗁 Complete Example: Reusable Nginx Role

Create a project:

```text
reusable-ansible/
├── ansible.cfg
├── inventory/
│   ├── development.ini
│   └── production.ini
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

Project configuration:

`ansible.cfg`

```ini
[defaults]
roles_path = ./roles
```

Role defaults:

`roles/nginx/defaults/main.yml`

```yaml
---
nginx_package: nginx
nginx_service: nginx

nginx_port: 80
nginx_server_name: localhost
nginx_document_root: /var/www/html

nginx_configuration_file: /etc/nginx/conf.d/application.conf
```

Role tasks:

`roles/nginx/tasks/main.yml`

```yaml
---
- name: Install Nginx
  ansible.builtin.package:
    name: "{{ nginx_package }}"
    state: present

- name: Create Website Directory
  ansible.builtin.file:
    path: "{{ nginx_document_root }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: "{{ nginx_configuration_file }}"
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx

- name: Ensure Nginx Is Running
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: started
    enabled: true
```

Role handlers:

`roles/nginx/handlers/main.yml`

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: "{{ nginx_service }}"
    state: restarted
```

Role template:

`roles/nginx/templates/nginx.conf.j2`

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

Development inventory:

`inventory/development.ini`

```ini
[webservers]
dev-web01 ansible_host=192.168.1.10
```

Production inventory:

`inventory/production.ini`

```ini
[webservers]
prod-web01 ansible_host=192.168.1.20
prod-web02 ansible_host=192.168.1.21
```

Main playbook:

`site.yml`

```yaml
---
- name: Configure Nginx Infrastructure
  hosts: webservers
  become: true

  roles:
    - role: nginx
```

Run in development:

```bash
ansible-playbook -i inventory/development.ini site.yml \
  -e "nginx_port=8080 nginx_server_name=dev.example.com"
```

Run in production:

```bash
ansible-playbook -i inventory/production.ini site.yml \
  -e "nginx_port=80 nginx_server_name=example.com"
```

The same role and playbook configure both environments with different values.

# 🗁 Reusable Role Best Practices

* Design roles around clear operational responsibilities.
* Keep environment-specific configuration outside role implementation.
* Use `defaults/main.yml` for configurable values.
* Avoid unnecessary hardcoded paths and service names.
* Support only explicitly documented operating systems.
* Prefer declarative Ansible modules.
* Maintain idempotent tasks.
* Keep role dependencies minimal.
* Use handlers for change-triggered operations.
* Document required variables and supported configurations.
* Pin external dependencies.
* Test roles across supported environments.
* Avoid duplicate role implementations for similar systems.
* Use meaningful tags and task names.
* Keep secrets encrypted and outside ordinary plaintext configuration.

# 🗁 Summary

Reusable Ansible roles provide modular automation that can be shared across different projects and environments.

Important concepts include:

* Role design principles.
* Configurable defaults.
* Avoiding hardcoded values.
* Multi-operating-system support.
* Environment-specific configuration.
* Reusing roles across playbooks.
* Passing role variables.
* Role dependencies.
* Handlers and notification topics.
* Idempotency.
* Testing and validation.
* Ansible Galaxy distribution.

A well-designed reusable role reduces duplication, improves consistency, and makes infrastructure automation easier to scale.

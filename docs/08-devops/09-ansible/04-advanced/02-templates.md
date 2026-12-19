# Ansible Templates

Ansible templates allow dynamic configuration file generation using variables, expressions, conditionals, loops, and other template features.

Ansible uses the Jinja2 templating engine to process template files and generate configuration files on managed hosts.

Templates are particularly useful when managing configuration files that differ between servers or environments.

For example, the same Nginx configuration template can generate different configurations for development, staging, and production servers by using different variable values.

# 🗁 Understanding Ansible Templates

A template is a text file containing static content and dynamic expressions.

Ansible processes the template and replaces expressions with their corresponding values.

Template files conventionally use the `.j2` extension.

Example:

`nginx.conf.j2`

```jinja2
server {
    listen {{ nginx_port }};
    server_name {{ server_name }};

    root {{ document_root }};
}
```

Variables:

```yaml
---
nginx_port: 80
server_name: example.com
document_root: /var/www/html
```

Generated configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/html;
}
```

The generated file contains actual values instead of template expressions.

# 🗁 Understanding Jinja2 Syntax

Jinja2 provides several syntax types.

| Syntax | Purpose |
|---|---|
| `{{ variable }}` | Output a variable or expression |
| `{% statement %}` | Execute a control statement |
| `{# comment #}` | Add a template comment |

Variable output:

```jinja2
Hello, {{ username }}
```

Conditional statement:

```jinja2
{% if environment == "production" %}
Production Configuration
{% endif %}
```

Template comment:

```jinja2
{# This is an internal template comment #}
```

Template comments are not included in the generated file.

# 🗁 Using the Template Module

Ansible provides `ansible.builtin.template` to render Jinja2 templates and copy the generated files to managed hosts.

Example project:

```text
ansible-project/
├── playbook.yml
└── templates/
    └── application.conf.j2
```

Template:

`templates/application.conf.j2`

```jinja2
application {
    name = "{{ app_name }}"
    port = {{ app_port }}
    environment = "{{ environment }}"
}
```

Playbook:

`playbook.yml`

```yaml
---
- name: Configure Application
  hosts: appservers
  become: true

  vars:
    app_name: inventory-api
    app_port: 3000
    environment: production

  tasks:
    - name: Generate Application Configuration
      ansible.builtin.template:
        src: templates/application.conf.j2
        dest: /etc/application/application.conf
        owner: root
        group: root
        mode: "0644"
```

Execute:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Ansible renders the template on the controller and transfers the generated file to the managed host.

# 🗁 Template Module Parameters

The template module supports several useful parameters.

| Parameter | Purpose |
|---|---|
| `src` | Source template file |
| `dest` | Destination file on the managed host |
| `owner` | File owner |
| `group` | File group |
| `mode` | File permissions |
| `backup` | Create a backup before replacing an existing file |
| `force` | Replace the destination when necessary |
| `validate` | Validate the temporary rendered file before installation |
| `newline_sequence` | Define the generated newline sequence |
| `output_encoding` | Specify output encoding |
| `variable_start_string` | Change the variable opening delimiter |
| `variable_end_string` | Change the variable closing delimiter |

Example:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    backup: true
```

# 🗁 Using Variables in Templates

Variables make templates configurable.

Template:

`application.conf.j2`

```jinja2
application {
    name = "{{ application_name }}"
    version = "{{ application_version }}"
    port = {{ application_port }}
    debug = {{ application_debug | lower }}
}
```

Variables:

```yaml
---
application_name: inventory-api
application_version: "1.0.0"
application_port: 3000
application_debug: false
```

Generated configuration:

```text
application {
    name = "inventory-api"
    version = "1.0.0"
    port = 3000
    debug = false
}
```

The `lower` filter converts the Boolean value into lowercase text.

Always consider the target configuration format when rendering variables. YAML, JSON, INI, and application-specific configuration formats have different quoting and escaping requirements.

# 🗁 Using Conditional Statements

Jinja2 supports conditional statements.

Example:

```jinja2
{% if environment == "production" %}
debug = false
log_level = "warning"
{% elif environment == "staging" %}
debug = true
log_level = "info"
{% else %}
debug = true
log_level = "debug"
{% endif %}
```

Variables:

```yaml
---
environment: production
```

Generated output:

```text
debug = false
log_level = "warning"
```

Conditional rendering helps generate environment-specific configurations without maintaining separate template files.

# 🗁 Using Boolean Conditions

Templates can evaluate Boolean variables.

Example:

```jinja2
{% if enable_ssl %}
ssl_enabled = true
{% else %}
ssl_enabled = false
{% endif %}
```

Variables:

```yaml
---
enable_ssl: true
```

Generated output:

```text
ssl_enabled = true
```

For simple values, directly rendering a Boolean may be more concise:

```jinja2
ssl_enabled = {{ enable_ssl | lower }}
```

# 🗁 Using Loops in Templates

Jinja2 supports loops for generating repeated configuration entries.

Example:

```jinja2
upstream application_backend {
{% for server in backend_servers %}
    server {{ server }};
{% endfor %}
}
```

Variables:

```yaml
---
backend_servers:
  - 192.168.1.10:3000
  - 192.168.1.11:3000
  - 192.168.1.12:3000
```

Generated output:

```nginx
upstream application_backend {
    server 192.168.1.10:3000;
    server 192.168.1.11:3000;
    server 192.168.1.12:3000;
}
```

Loops reduce duplication and make configuration easier to maintain.

# 🗁 Using Dictionaries in Templates

Jinja2 can access dictionary values through dot notation or bracket notation.

Variables:

```yaml
---
database:
  host: db.example.com
  port: 5432
  name: application_db
  user: application
```

Template:

```jinja2
database {
    host = "{{ database.host }}"
    port = {{ database.port }}
    name = "{{ database['name'] }}"
    user = "{{ database.user }}"
}
```

Generated output:

```text
database {
    host = "db.example.com"
    port = 5432
    name = "application_db"
    user = "application"
}
```

Bracket notation is useful when dictionary keys conflict with object attributes or contain characters unsuitable for dot notation.

# 🗁 Using Filters in Templates

Jinja2 filters transform values before rendering.

Common filters include:

| Filter | Purpose |
|---|---|
| `default` | Provide a fallback value |
| `upper` | Convert text to uppercase |
| `lower` | Convert text to lowercase |
| `capitalize` | Capitalize the first character |
| `trim` | Remove surrounding whitespace |
| `replace` | Replace matching text |
| `join` | Combine list elements |
| `length` | Return the number of elements |
| `to_json` | Serialize a value as JSON |
| `to_yaml` | Serialize a value as YAML |
| `to_nice_yaml` | Produce readable YAML |
| `bool` | Convert a value to Boolean |

Example:

```jinja2
server_name = "{{ server_name | upper }}"
```

Default value:

```jinja2
port = {{ application_port | default(3000) }}
```

Joining a list:

```jinja2
allowed_hosts = "{{ allowed_hosts | join(',') }}"
```

Variables:

```yaml
---
server_name: application
allowed_hosts:
  - app.example.com
  - api.example.com
```

Generated output:

```text
server_name = "APPLICATION"
allowed_hosts = "app.example.com,api.example.com"
```

# 🗁 Using the Default Filter

The `default` filter provides a fallback when a variable is undefined.

```jinja2
port = {{ application_port | default(3000) }}
```

If `application_port` is undefined, the rendered value becomes `3000`.

To use the default when a variable is undefined or evaluates as false, pass the second argument:

```jinja2
debug = {{ application_debug | default(false, true) | lower }}
```

This distinction matters because an explicitly defined value such as `false`, `0`, or an empty string is not necessarily the same as an undefined variable.

# 🗁 Generating JSON Configuration

Templates can generate JSON files.

Template:

`application.json.j2`

```jinja2
{
  "name": {{ application_name | to_json }},
  "port": {{ application_port | to_json }},
  "debug": {{ application_debug | to_json }},
  "allowed_hosts": {{ allowed_hosts | to_json }}
}
```

Variables:

```yaml
---
application_name: inventory-api
application_port: 3000
application_debug: false

allowed_hosts:
  - app.example.com
  - api.example.com
```

Generated output:

```json
{
  "name": "inventory-api",
  "port": 3000,
  "debug": false,
  "allowed_hosts": [
    "app.example.com",
    "api.example.com"
  ]
}
```

Using `to_json` ensures that values are serialized according to JSON rules.

It is safer than manually adding quotes around arbitrary string variables.

# 🗁 Generating YAML Configuration

Jinja2 can also generate YAML.

Template:

`application.yml.j2`

```jinja2
application:
  name: {{ application_name | to_json }}
  port: {{ application_port }}
  debug: {{ application_debug | to_json }}

database:
{{ database | to_nice_yaml(indent=2) | indent(2, true) }}
```

Variables:

```yaml
---
application_name: inventory-api
application_port: 3000
application_debug: false

database:
  host: db.example.com
  port: 5432
  name: application_db
```

For structured data, serialization filters are generally preferable to manually constructing complex YAML strings.

Always validate the generated file with an appropriate YAML parser.

# 🗁 Managing Whitespace in Templates

Jinja2 supports whitespace control.

Whitespace can affect generated configuration files, especially when using loops and conditionals.

Consider:

```jinja2
{% for user in users %}
user {{ user }}
{% endfor %}
```

The template may produce additional blank lines depending on the surrounding whitespace.

Use whitespace-control syntax when needed:

```jinja2
{%- for user in users %}
user {{ user }}
{%- endfor %}
```

The `-` character removes surrounding whitespace at the corresponding delimiter.

Use whitespace control carefully because removing newlines can also combine configuration directives unintentionally.

# 🗁 Using Template Comments

Template comments are useful for documenting template logic.

Example:

```jinja2
{# Generate the application server configuration #}

server {
    listen {{ application_port }};

    {# Configure the application hostname #}
    server_name {{ server_name }};
}
```

Comments inside `{# ... #}` are not included in the generated output.

If the generated configuration needs comments, use the target file format's comment syntax instead.

# 🗁 Template Variables and Ansible Facts

Templates can use Ansible facts collected from managed hosts.

Example:

```jinja2
server {
    hostname = "{{ ansible_hostname }}"
    operating_system = "{{ ansible_distribution }}"
    architecture = "{{ ansible_architecture }}"
}
```

These values allow configuration files to contain information specific to each managed host.

For example, different servers can generate different hostnames without requiring separate templates.

Facts must be available through fact gathering or another appropriate mechanism.

# 🗁 Using Host-Specific Templates

Ansible processes templates separately for each target host.

This makes it possible to generate unique configuration files.

Example:

`inventory.ini`

```ini
[webservers]
web01 ansible_host=192.168.1.10 server_port=8080
web02 ansible_host=192.168.1.11 server_port=8081
```

Template:

`nginx.conf.j2`

```jinja2
server {
    listen {{ server_port }};
    server_name {{ inventory_hostname }}.example.com;
}
```

Each host receives a configuration containing its own inventory hostname and port.

# 🗁 Validating Rendered Templates

A generated configuration should be validated before replacing the active configuration.

The `validate` parameter executes a validation command against a temporary rendered file.

Example:

```yaml
- name: Deploy Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    validate: "/usr/sbin/nginx -t -c %s"
  notify: Restart Nginx
```

The `%s` placeholder is replaced with the temporary file path.

If validation fails, Ansible does not replace the destination file.

This protects the existing configuration from invalid template output.

The validation command must support checking the temporary file without requiring the new configuration to be installed first.

# 🗁 Using Backup with Templates

The `backup` parameter creates a backup of an existing destination file before replacing it.

Example:

```yaml
- name: Deploy Application Configuration
  ansible.builtin.template:
    src: application.conf.j2
    dest: /etc/application/application.conf
    backup: true
```

Backups can help recover from accidental configuration changes.

However, backup files may contain sensitive information. Their storage location and retention should be controlled.

# 🗁 Using Templates in Roles

Templates are commonly stored inside a role's `templates/` directory.

Example structure:

```text
roles/
└── nginx/
    ├── defaults/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    └── templates/
        ├── nginx.conf.j2
        └── virtual-host.conf.j2
```

Role task:

`roles/nginx/tasks/main.yml`

```yaml
---
- name: Deploy Main Nginx Configuration
  ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: "0644"
    validate: "/usr/sbin/nginx -t -c %s"
  notify: Restart Nginx

- name: Deploy Virtual Host Configuration
  ansible.builtin.template:
    src: virtual-host.conf.j2
    dest: /etc/nginx/conf.d/application.conf
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx
```

Ansible automatically searches the role's template directory when resolving template sources.

This keeps template files organized and makes roles reusable.

# 🗁 Template Lookup and Rendering

The `template` module renders a file and transfers it to a managed host.

Ansible also provides lookup functionality for reading and rendering templates on the controller.

Example:

```yaml
- name: Render Configuration into a Variable
  ansible.builtin.set_fact:
    rendered_config: "{{ lookup('ansible.builtin.template', 'templates/application.conf.j2') }}"
```

The resulting value can be used by other tasks.

Use the template module when the objective is to create or update a file on a managed host.

Use the template lookup when rendered content is needed as a controller-side value.

# 🗁 Managing Sensitive Template Content

Templates may contain confidential information such as passwords, tokens, or private configuration values.

Example:

```jinja2
database {
    host = "{{ database_host }}"
    user = "{{ database_user }}"
    password = "{{ database_password }}"
}
```

Sensitive variables can be encrypted using Ansible Vault.

When deploying the template:

```yaml
- name: Deploy Database Configuration
  ansible.builtin.template:
    src: database.conf.j2
    dest: /etc/application/database.conf
    owner: root
    group: application
    mode: "0640"
  no_log: true
```

Important practices:

* Encrypt sensitive source variables.
* Restrict generated file permissions.
* Avoid exposing rendered content in debug output.
* Do not commit plaintext generated configurations.
* Protect backups containing credentials.
* Use appropriate secret rotation procedures.

Vault protects encrypted source data at rest, but the generated destination file is normally plaintext unless the target application supports another encryption mechanism.

# 🗁 Common Template Errors

**Undefined variable**

Example:

```text
'server_port' is undefined
```

Cause:

The template references a variable that has not been defined.

Solution:

Define the variable in inventory, group variables, host variables, role defaults, or the playbook.

**Invalid Jinja2 syntax**

Example:

```jinja2
{% if environment == "production" %}
```

Cause:

A missing `{% endif %}` or another syntax error.

Solution:

Check opening and closing template statements.

**Incorrect generated configuration**

Cause:

Variables may contain unexpected values, invalid formatting, or incorrect escaping.

Solution:

Inspect the generated file and validate it with the target application's configuration checker.

**Incorrect template source path**

Cause:

Ansible cannot locate the requested template file.

Solution:

Check the project or role template directory and verify the source path.

**Incorrect file permissions**

Cause:

The generated configuration has permissions that prevent the application from reading it or expose sensitive information.

Solution:

Specify appropriate ownership, group, and file mode.

**Service fails after configuration deployment**

Cause:

The generated configuration may be syntactically valid Jinja2 but invalid for the target application.

Solution:

Use the `validate` parameter and test the service configuration before restarting the service.

# 🗁 Complete Example: Dynamic Nginx Configuration

Project structure:

```text
ansible-project/
├── inventory.ini
├── site.yml
└── templates/
    └── nginx.conf.j2
```

Inventory:

`inventory.ini`

```ini
[webservers]
web01 ansible_host=192.168.1.10

[webservers:vars]
nginx_port=80
nginx_server_name=example.com
nginx_document_root=/var/www/html
nginx_workers=auto
```

Template:

`templates/nginx.conf.j2`

```jinja2
user www-data;
worker_processes {{ nginx_workers }};

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    server {
        listen {{ nginx_port }};
        server_name {{ nginx_server_name }};

        root {{ nginx_document_root }};
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }

{% if enable_health_endpoint | default(true) %}
        location /health {
            access_log off;
            return 200 "healthy\n";
        }
{% endif %}
    }
}
```

Playbook:

`site.yml`

```yaml
---
- name: Configure Nginx Web Servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Deploy Nginx Configuration
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: "0644"
        validate: "/usr/sbin/nginx -t -c %s"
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
ansible-playbook -i inventory.ini site.yml
```

The playbook installs Nginx, generates its configuration using inventory variables, validates the generated configuration, and restarts Nginx when the configuration changes.

# 🗁 Template Best Practices

* Use `.j2` extensions for template files.
* Keep templates separate from playbook logic.
* Use descriptive variable names.
* Prefer structured variables for complex configurations.
* Use conditionals and loops to avoid duplicated templates.
* Use serialization filters for JSON and YAML.
* Apply correct whitespace control.
* Validate generated configuration before deployment.
* Set explicit file ownership and permissions.
* Protect templates containing sensitive data.
* Use Ansible Vault for encrypted source variables.
* Keep templates compatible with supported application versions.
* Test rendered output before production deployment.
* Use role-level template directories for reusable components.

# 🗁 Summary

Ansible templates provide dynamic configuration generation through Jinja2.

Important concepts include:

* Jinja2 syntax.
* The `ansible.builtin.template` module.
* Variable rendering.
* Conditional statements.
* Loops and dictionaries.
* Filters and default values.
* JSON and YAML serialization.
* Whitespace control.
* Ansible facts.
* Host-specific configuration.
* Configuration validation.
* Template integration with roles.
* Sensitive configuration management.

Templates make infrastructure automation more flexible by allowing one configuration template to generate different files for different servers and environments.

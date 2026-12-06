# Ansible Inventory

Ansible inventory is a configuration source that defines the managed hosts and groups that Ansible can connect to and automate.

It tells Ansible which machines exist, how to connect to them, and which variables should be associated with individual hosts or groups.

Inventory is one of the most important components of Ansible because every automation task needs a target host or host group.

Ansible supports static inventories, dynamic inventories, and inventory plugins for different infrastructure environments.

# 🗁 What Is Ansible Inventory?

An inventory represents the infrastructure that Ansible manages.

It can contain:

* Hostnames.
* IP addresses.
* Host groups.
* Connection settings.
* SSH usernames.
* SSH private key paths.
* Ports.
* Privilege escalation settings.
* Host-specific variables.
* Group-specific variables.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20
```

This inventory defines three managed hosts in two groups.

* `webservers`: Contains two web servers.
* `databases`: Contains one database server.

# 🗁 Types of Ansible Inventory

Ansible supports several inventory approaches.

**Static Inventory**

A manually maintained list of hosts and groups.

Common formats:

* INI.
* YAML.

**Dynamic Inventory**

An inventory generated from external infrastructure sources.

Examples include:

* AWS EC2.
* Microsoft Azure.
* Google Cloud.
* Kubernetes.
* VMware.

**Inventory Plugins**

Plugins that retrieve and process inventory data from external sources.

Inventory plugins provide a standardized way to integrate external infrastructure with Ansible.

# 🗁 Default Inventory Location

Ansible commonly uses:

```text
/etc/ansible/hosts
```

The default inventory can be overridden through:

* Command-line `-i` option.
* `inventory` setting in `ansible.cfg`.
* Environment configuration.

Example:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

Use a project-specific configuration:

```ini
[defaults]
inventory = ./inventory.ini
```

Then execute:

```bash
ansible all -m ansible.builtin.ping
```

# 🗁 INI Inventory Format

INI is a simple and commonly used format for static inventories.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[loadbalancers]
lb1 ansible_host=192.168.1.30
```

The square brackets define groups.

Each line inside a group represents a host.

Hostnames can be aliases, while `ansible_host` specifies the actual address used for the connection.

# 🗁 Host Variables

Host variables define settings for an individual managed host.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu
web2 ansible_host=192.168.1.11 ansible_user=admin
```

Different hosts can use different connection settings.

Common host variables include:

| Variable | Purpose |
|---|---|
| `ansible_host` | Actual hostname or IP address. |
| `ansible_user` | Remote connection username. |
| `ansible_port` | Remote connection port. |
| `ansible_ssh_private_key_file` | SSH private key path. |
| `ansible_connection` | Connection plugin. |
| `ansible_python_interpreter` | Python interpreter path on managed hosts. |
| `ansible_become` | Enables privilege escalation. |
| `ansible_become_user` | User to become during privilege escalation. |

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu ansible_port=22
```

# 🗁 Group Variables

Group variables define shared settings for all hosts within a group.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=ubuntu
ansible_port=22
ansible_become=true
```

Both web servers inherit the group variables.

Group variables reduce repetition and make inventory easier to maintain.

# 🗁 Parent and Child Groups

Ansible supports hierarchical groups.

A parent group can contain multiple child groups.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20
db2 ansible_host=192.168.1.21

[production:children]
webservers
databases

[production:vars]
environment=production
ansible_user=ubuntu
```

The `production` group contains both `webservers` and `databases`.

All hosts in the child groups can inherit variables from the parent group.

Hierarchy:

```mermaid id="p9k1wz"
flowchart TD
    A["production"] --> B["webservers"]
    A --> C["databases"]
    B --> D["web1"]
    B --> E["web2"]
    C --> F["db1"]
    C --> G["db2"]
```

# 🗁 Special Inventory Groups

Ansible provides two special groups:

**all**

Represents every host in the inventory.

Example:

```bash
ansible all -i inventory.ini -m ansible.builtin.ping
```

**ungrouped**

Represents hosts that do not belong to any group other than the implicit `all` group.

Example:

```ini
standalone ansible_host=192.168.1.50

[webservers]
web1 ansible_host=192.168.1.10
```

The `standalone` host belongs to `ungrouped`.

# 🗁 YAML Inventory Format

Ansible also supports YAML inventories.

Example `inventory.yml`:

```yaml
---
all:
  children:
    webservers:
      hosts:
        web1:
          ansible_host: 192.168.1.10
        web2:
          ansible_host: 192.168.1.11

    databases:
      hosts:
        db1:
          ansible_host: 192.168.1.20
```

YAML inventories are useful for complex structures and nested configuration.

Display the inventory:

```bash
ansible-inventory -i inventory.yml --list
```

# 🗁 Inventory Host Patterns

Host patterns determine which hosts Ansible targets during execution.

Common patterns include:

| Pattern | Meaning |
|---|---|
| `all` | Every inventory host. |
| `webservers` | All hosts in the webservers group. |
| `db1` | A specific host. |
| `webservers:databases` | Hosts in either group. |
| `webservers:&production` | Hosts in both groups. |
| `webservers:!staging` | Web servers excluding staging hosts. |
| `all:!databases` | Every host except database hosts. |

Examples:

Target web servers:

```bash
ansible webservers -i inventory.ini -m ansible.builtin.ping
```

Target multiple groups:

```bash
ansible 'webservers:databases' \
  -i inventory.ini \
  -m ansible.builtin.ping
```

Target hosts in both groups:

```bash
ansible 'webservers:&production' \
  -i inventory.ini \
  -m ansible.builtin.ping
```

Exclude database servers:

```bash
ansible 'all:!databases' \
  -i inventory.ini \
  -m ansible.builtin.ping
```

Patterns can be combined to build precise host selections.

# 🗁 Numeric and Host Ranges

INI inventory supports host ranges.

Example:

```ini
[webservers]
web[01:05].example.com

[databases]
db[01:03].example.com
```

This represents:

```text
web01.example.com
web02.example.com
web03.example.com
web04.example.com
web05.example.com
```

Database hosts:

```text
db01.example.com
db02.example.com
db03.example.com
```

Alphabetic ranges are also supported:

```ini
[application_servers]
app-[a:c].example.com
```

This creates:

```text
app-a.example.com
app-b.example.com
app-c.example.com
```

# 🗁 Inventory Directory Structure

For larger projects, inventory data should be separated from playbooks and automation roles.

Example:

```text
ansible-project/
├── ansible.cfg
├── inventory/
│   ├── production/
│   │   ├── hosts.ini
│   │   ├── group_vars/
│   │   │   ├── all.yml
│   │   │   └── webservers.yml
│   │   └── host_vars/
│   │       └── web1.yml
│   │
│   └── staging/
│       ├── hosts.ini
│       ├── group_vars/
│       │   └── all.yml
│       └── host_vars/
│
├── playbooks/
│   └── site.yml
└── roles/
```

This structure separates environments and host-specific configuration.

# 🗁 Group Variables Directory

Group variables can be stored in dedicated YAML files.

Example:

```text
inventory/
└── production/
    ├── hosts.ini
    └── group_vars/
        ├── all.yml
        └── webservers.yml
```

**group_vars/all.yml**

```yaml
---
environment: production
timezone: Asia/Dhaka
```

**group_vars/webservers.yml**

```yaml
---
nginx_port: 80
nginx_worker_processes: auto
application_directory: /var/www/html
```

All hosts in the corresponding groups receive these variables.

# 🗁 Host Variables Directory

Host-specific configuration can be maintained using `host_vars`.

Example:

```text
inventory/
└── production/
    ├── hosts.ini
    └── host_vars/
        ├── web1.yml
        └── web2.yml
```

**host_vars/web1.yml**

```yaml
---
server_role: frontend
server_memory: 8GB
```

**host_vars/web2.yml**

```yaml
---
server_role: backend
server_memory: 16GB
```

Ansible automatically loads matching host variable files from recognized inventory directories.

# 🗁 Dynamic Inventory

Dynamic inventory allows Ansible to discover managed hosts from external systems.

Instead of maintaining server IP addresses manually, Ansible can retrieve host information from cloud providers or infrastructure platforms.

Examples include:

* AWS EC2 inventory.
* Azure inventory.
* Google Cloud inventory.
* VMware inventory.
* Kubernetes inventory.

Dynamic inventory is useful when infrastructure changes frequently.

For example, cloud environments may automatically create and remove virtual machines.

A dynamic inventory plugin can discover these instances and expose them as Ansible hosts.

# 🗁 Dynamic Inventory Plugins

Inventory plugins provide a standardized way to retrieve hosts from external sources.

An AWS EC2 inventory plugin can retrieve instance information from AWS.

Example `aws_ec2.yml`:

```yaml
---
plugin: amazon.aws.aws_ec2

regions:
  - us-east-1

keyed_groups:
  - key: tags.Environment
    prefix: environment

  - key: tags.Role
    prefix: role

hostnames:
  - private-ip-address
```

Install the required collection:

```bash
ansible-galaxy collection install amazon.aws
```

Install the required Python dependencies for the plugin and AWS authentication environment.

Display discovered hosts:

```bash
ansible-inventory -i aws_ec2.yml --graph
```

The plugin retrieves instances from AWS based on its configuration and available permissions.

# 🗁 Multiple Inventory Sources

Ansible can use multiple inventory sources.

Example:

```bash
ansible all \
  -i inventory/production/hosts.ini \
  -i inventory/staging/hosts.ini \
  -m ansible.builtin.ping
```

It can also use an inventory directory:

```bash
ansible all -i inventory/ -m ansible.builtin.ping
```

This is useful when inventory information is separated across multiple files or plugins.

Ensure that duplicate host definitions are intentional and that variable merging produces the expected results.

# 🗁 Inventory Inspection Commands

Ansible provides `ansible-inventory` for inspecting inventory data.

List inventory in JSON format:

```bash
ansible-inventory -i inventory.ini --list
```

Display inventory hierarchy:

```bash
ansible-inventory -i inventory.ini --graph
```

Display host variables:

```bash
ansible-inventory -i inventory.ini --host web1
```

Display YAML output:

```bash
ansible-inventory -i inventory.ini --list --yaml
```

Validate inventory parsing:

```bash
ansible-inventory -i inventory.ini --list
```

These commands help troubleshoot inventory structure and variable configuration.

# 🗁 Inventory and SSH Configuration

Ansible inventory can define SSH connection settings.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[webservers:vars]
ansible_user=ubuntu
ansible_port=22
ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
```

Test connectivity:

```bash
ansible webservers -m ansible.builtin.ping
```

For a non-standard SSH port:

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_port=2222
```

Ansible uses the connection variables to establish the remote session.

# 🗁 Inventory and Privilege Escalation

Inventory can define privilege escalation settings.

Example:

```ini
[webservers]
web1 ansible_host=192.168.1.10

[webservers:vars]
ansible_user=ubuntu
ansible_become=true
ansible_become_method=sudo
ansible_become_user=root
```

These settings can be overridden by applicable playbook directives and command-line options according to Ansible's variable and configuration rules.

# 🗁 Inventory Variable Precedence

The same variable may be defined in multiple locations.

For example:

* `group_vars/all.yml`
* `group_vars/webservers.yml`
* `host_vars/web1.yml`
* Playbook variables.
* Command-line extra variables.

Ansible applies a defined precedence system to determine which value is used.

Inventory group relationships also matter when several groups assign different values to the same variable.

Example:

**group_vars/all.yml**

```yaml
environment: default
```

**group_vars/webservers.yml**

```yaml
environment: production
```

**host_vars/web1.yml**

```yaml
environment: critical-production
```

The host-specific value normally takes precedence over the applicable group values.

Extra variables supplied through `-e` have very high precedence.

Avoid defining the same variable unnecessarily in many places because it makes automation difficult to understand and debug.

# 🗁 Inventory Security Best Practices

Inventory files can contain sensitive infrastructure information.

Recommended practices:

* Avoid storing plaintext passwords in inventory files.
* Use SSH keys or approved authentication mechanisms.
* Store secrets using Ansible Vault or an external secrets manager.
* Restrict access to production inventories.
* Separate development, staging, and production environments.
* Use descriptive host and group names.
* Avoid unnecessary duplication.
* Validate dynamic inventory permissions.
* Keep inventory configuration under version control.
* Never commit private keys or credentials to repositories.

# 🗁 Practical Example

Create an inventory-based Ansible project.

Project structure:

```text
ansible-inventory-lab/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   ├── group_vars/
│   │   ├── all.yml
│   │   └── webservers.yml
│   └── host_vars/
│       └── web1.yml
└── site.yml
```

**ansible.cfg**

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ubuntu
host_key_checking = True
```

**inventory/hosts.ini**

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[production:children]
webservers
databases
```

**inventory/group_vars/all.yml**

```yaml
---
environment: production
timezone: Asia/Dhaka
```

**inventory/group_vars/webservers.yml**

```yaml
---
web_server_port: 80
web_server_package: nginx
```

**inventory/host_vars/web1.yml**

```yaml
---
server_role: frontend
```

**site.yml**

```yaml
---
- name: Display Inventory Information
  hosts: all
  gather_facts: false

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        var: inventory_hostname

    - name: Display environment
      ansible.builtin.debug:
        var: environment

- name: Display Web Server Configuration
  hosts: webservers
  gather_facts: false

  tasks:
    - name: Display web server package
      ansible.builtin.debug:
        var: web_server_package

    - name: Display server role
      ansible.builtin.debug:
        var: server_role
      when: server_role is defined
```

Inspect the inventory:

```bash
ansible-inventory --graph
```

Display all inventory variables:

```bash
ansible-inventory --list
```

Display variables for a specific host:

```bash
ansible-inventory --host web1
```

Execute the playbook:

```bash
ansible-playbook site.yml
```

This example demonstrates host groups, parent groups, group variables, host variables, and inventory-based playbook targeting.

# 🗁 Summary

Ansible inventory defines the infrastructure that Ansible manages.

Important concepts include:

* Static and dynamic inventories.
* INI and YAML formats.
* Host and group definitions.
* Host-specific and group-specific variables.
* Parent and child groups.
* Host patterns.
* Inventory directory structures.
* Dynamic inventory plugins.
* SSH connection settings.
* Privilege escalation variables.
* Variable precedence.
* Inventory inspection commands.

A well-organized inventory makes infrastructure automation easier to maintain, scale, and operate across multiple environments.

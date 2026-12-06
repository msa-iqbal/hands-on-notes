# Set Up an Ansible Project

Ansible is an agentless automation and configuration-management tool. It uses SSH to manage Linux hosts and WinRM or other supported connection methods for Windows hosts.

An Ansible project organizes inventory, configuration, playbooks, roles, templates, variables, and reusable automation tasks.

This guide demonstrates how to create a maintainable Ansible project that can:

* Connect to remote Linux servers.
* Manage users, packages, services, and configuration files.
* Organize infrastructure into inventories and groups.
* Reuse automation through Ansible roles.
* Validate configurations before applying changes.
* Run automation safely and consistently.

# 🗁 Prerequisites

You need:

* A Linux workstation or control node.
* Python 3 installed on the control node.
* Ansible installed on the control node.
* SSH access to one or more managed Linux servers.
* A user account with appropriate privileges on managed hosts.
* SSH key-based authentication configured.

The control node runs Ansible. Managed nodes are the remote systems Ansible configures.

```mermaid
flowchart LR
    A[Ansible Control Node] -->|SSH| B[Web Server]
    A -->|SSH| C[Application Server]
    A -->|SSH| D[Database Server]
    A -->|SSH| E[Other Managed Hosts]
```

# 🗁 Install Ansible

### 🖆 Install on Ubuntu or Debian

Update package information and install Ansible:

```bash
sudo apt update
sudo apt install ansible -y
```

Verify the installation:

```bash
ansible --version
```

### 🖆 Install with pip

For an isolated or user-managed installation, use a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install ansible
```

Verify:

```bash
ansible --version
```

Use one installation method consistently. Avoid mixing system-managed and pip-managed Ansible installations without understanding which executable is being used.

# 🗁 Configure SSH Access

Ansible normally connects to Linux managed hosts over SSH.

### 🖆 Generate an SSH key

If you do not already have an appropriate key:

```bash
ssh-keygen -t ed25519 -C "ansible-control-node"
```

Accept the default key path or provide a dedicated key path for automation.

### 🖆 Copy the public key to a managed host

```bash
ssh-copy-id deploy@192.168.1.101
```

Test the connection:

```bash
ssh deploy@192.168.1.101
```

Ansible must be able to authenticate without interactive password prompts when using unattended automation.

### 🖆 Configure SSH client settings

Create or edit:

```bash
nano ~/.ssh/config
```

Example:

```sshconfig
Host web-01
    HostName 192.168.1.101
    User deploy
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Set appropriate permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Test the alias:

```bash
ssh web-01
```

Keep private keys secure. Do not commit them to the project repository.

# 🗁 Create the Project Directory

Create a dedicated project:

```bash
mkdir -p ~/ansible-project
cd ~/ansible-project
```

Create the initial structure:

```bash
mkdir -p inventories/{development,staging,production}
mkdir -p playbooks
mkdir -p roles
mkdir -p group_vars
mkdir -p host_vars
mkdir -p files
mkdir -p templates
```

A practical project structure:

```text
ansible-project/
├── ansible.cfg
├── requirements.yml
├── inventories/
│   ├── development/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   ├── staging/
│   │   ├── hosts.yml
│   │   └── group_vars/
│   └── production/
│       ├── hosts.yml
│       └── group_vars/
├── group_vars/
│   └── all.yml
├── host_vars/
├── playbooks/
│   ├── site.yml
│   ├── ping.yml
│   └── webservers.yml
├── roles/
│   └── nginx/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       ├── templates/
│       └── files/
├── files/
├── templates/
└── requirements.yml
```

Ansible automatically recognizes conventional role directories. Other directories such as `inventories`, `playbooks`, and `group_vars` are project organization choices.

# 🗁 Configure Ansible

Create the project configuration file:

```bash
nano ansible.cfg
```

Add:

```ini
[defaults]
inventory = inventories/development/hosts.yml
roles_path = ./roles
host_key_checking = True
retry_files_enabled = False
stdout_callback = default
interpreter_python = auto_silent

[privilege_escalation]
become = False
```

Important settings:

| Setting | Purpose |
|---|---|
| `inventory` | Default inventory file |
| `roles_path` | Location of project roles |
| `host_key_checking` | Verifies SSH host identity |
| `retry_files_enabled` | Controls retry-file generation |
| `interpreter_python` | Controls Python interpreter discovery |
| `become` | Controls default privilege escalation |

Keep SSH host-key checking enabled in normal environments. Verify and trust host fingerprints through a reliable process rather than disabling verification.

Confirm the active configuration:

```bash
ansible --version
```

The output includes the configuration file Ansible is using.

# 🗁 Create an Inventory

An inventory defines the managed hosts and their groups.

Create:

```bash
nano inventories/development/hosts.yml
```

Add:

```yaml
all:
  children:
    webservers:
      hosts:
        web-01:
          ansible_host: 192.168.1.101
        web-02:
          ansible_host: 192.168.1.102

    databases:
      hosts:
        db-01:
          ansible_host: 192.168.1.110

  vars:
    ansible_user: deploy
    ansible_ssh_private_key_file: ~/.ssh/id_ed25519
```

The inventory contains:

* `all`: Parent group containing every managed host.
* `webservers`: Group containing web servers.
* `databases`: Group containing database servers.
* `ansible_host`: Network address of a managed host.
* `ansible_user`: SSH account used for connections.
* `ansible_ssh_private_key_file`: SSH private key path.

Inspect the inventory:

```bash
ansible-inventory --list
```

Display the inventory graph:

```bash
ansible-inventory --graph
```

Example:

```text
@all:
  |--@databases:
  |  |--db-01
  |--@webservers:
  |  |--web-01
  |  |--web-02
```

# 🗁 Test Managed Host Connectivity

### 🖆 Test SSH connectivity

Run:

```bash
ansible all -m ping
```

Test only web servers:

```bash
ansible webservers -m ping
```

Expected result:

```text
web-01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

The Ansible `ping` module is a connectivity test. It is not an ICMP network ping.

### 🖆 Gather system information

```bash
ansible all -m setup
```

Display selected facts:

```bash
ansible all -m setup -a 'filter=ansible_distribution*'
```

### 🖆 Check disk usage

```bash
ansible all -a 'df -h'
```

Ad hoc commands are useful for quick operations. Use playbooks for repeatable infrastructure automation.

# 🗁 Create Your First Playbook

A playbook defines automation as a sequence of plays and tasks.

Create:

```bash
nano playbooks/ping.yml
```

Add:

```yaml
---
- name: Test managed hosts
  hosts: all
  gather_facts: true

  tasks:
    - name: Display managed hostname
      ansible.builtin.debug:
        msg: "Connected to {{ inventory_hostname }}"

    - name: Display operating system
      ansible.builtin.debug:
        msg: "{{ ansible_distribution }} {{ ansible_distribution_version }}"
```

Run the playbook:

```bash
ansible-playbook playbooks/ping.yml
```

Useful execution options:

```bash
# Check syntax without executing
ansible-playbook --syntax-check playbooks/ping.yml

# Preview changes where supported
ansible-playbook --check playbooks/ping.yml

# Display differences where supported
ansible-playbook --diff playbooks/ping.yml

# Run against a specific group
ansible-playbook -i inventories/development/hosts.yml \
  playbooks/ping.yml --limit webservers

# Display available tasks
ansible-playbook playbooks/ping.yml --list-tasks
```

Check mode is a simulation, not a guarantee that every task can predict its changes accurately. Some modules and tasks do not fully support it.

# 🗁 Create an Nginx Configuration Playbook

This example installs Nginx, starts the service, and ensures it starts automatically.

Create:

```bash
nano playbooks/webservers.yml
```

Add:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run:

```bash
ansible-playbook playbooks/webservers.yml
```

The `become: true` setting enables privilege escalation for tasks that require administrative access.

The SSH user must have permission to use `sudo` on managed hosts.

# 🗁 Create and Use an Ansible Role

Roles organize related tasks, handlers, variables, templates, and files into reusable components.

Create a role:

```bash
ansible-galaxy role init roles/nginx
```

A role can contain:

```text
roles/nginx/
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
└── vars/
    └── main.yml
```

### 🖆 Define role defaults

Edit:

```bash
nano roles/nginx/defaults/main.yml
```

Add:

```yaml
---
nginx_package_name: nginx
nginx_service_name: nginx
nginx_document_root: /var/www/html
nginx_server_name: _
```

Defaults are intended for values that users should be able to override easily.

### 🖆 Define role tasks

Edit:

```bash
nano roles/nginx/tasks/main.yml
```

Add:

```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: "{{ nginx_package_name }}"
    state: present
    update_cache: true
    cache_valid_time: 3600

- name: Ensure document root exists
  ansible.builtin.file:
    path: "{{ nginx_document_root }}"
    state: directory
    owner: www-data
    group: www-data
    mode: "0755"

- name: Ensure Nginx is enabled and running
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: started
    enabled: true
```

### 🖆 Include the role in a playbook

Create or edit:

```bash
nano playbooks/site.yml
```

Add:

```yaml
---
- name: Configure web infrastructure
  hosts: webservers
  become: true

  roles:
    - nginx
```

Execute:

```bash
ansible-playbook playbooks/site.yml
```

The role can now be reused in multiple playbooks.

# 🗁 Use Handlers

Handlers run when notified by tasks. They are useful for restarting or reloading services only when their configuration changes.

Create a handler:

```bash
nano roles/nginx/handlers/main.yml
```

Add:

```yaml
---
- name: Reload Nginx
  ansible.builtin.service:
    name: "{{ nginx_service_name }}"
    state: reloaded
```

Add a configuration task to:

```bash
nano roles/nginx/tasks/main.yml
```

Example:

```yaml
- name: Deploy Nginx virtual host configuration
  ansible.builtin.template:
    src: default.conf.j2
    dest: /etc/nginx/sites-available/default
    owner: root
    group: root
    mode: "0644"
    validate: "nginx -t -c %s"
  notify: Reload Nginx
```

The handler runs when the template task reports a change.

For a real Nginx deployment, ensure the target configuration file and validation command match the managed host's Nginx layout. A reload requires a running service and a valid configuration.

# 🗁 Use Jinja2 Templates

Templates allow configuration files to contain dynamic variables.

Create:

```bash
nano roles/nginx/templates/default.conf.j2
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name {{ nginx_server_name }};

    root {{ nginx_document_root }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

The `ansible.builtin.template` module renders Jinja2 variables before deploying the file.

Templates are useful for:

* Nginx virtual hosts.
* Application configuration.
* Environment-specific settings.
* Systemd service definitions.
* Monitoring agent configuration.

# 🗁 Manage Environment-Specific Variables

Use separate inventory directories for development, staging, and production.

For example:

```text
inventories/
├── development/
│   ├── hosts.yml
│   └── group_vars/
│       └── webservers.yml
├── staging/
│   ├── hosts.yml
│   └── group_vars/
│       └── webservers.yml
└── production/
    ├── hosts.yml
    └── group_vars/
        └── webservers.yml
```

Development variables:

```yaml
---
nginx_server_name: dev.example.local
nginx_document_root: /var/www/dev
```

Production variables:

```yaml
---
nginx_server_name: example.com
nginx_document_root: /var/www/html
```

Run against a specific environment:

```bash
ansible-playbook \
  -i inventories/development/hosts.yml \
  playbooks/site.yml
```

For production:

```bash
ansible-playbook \
  -i inventories/production/hosts.yml \
  playbooks/site.yml
```

Keep environment-specific settings separate. Avoid accidentally applying development inventory or variables to production systems.

# 🗁 Manage Secrets with Ansible Vault

Sensitive values should not be stored as plaintext in Git.

Create an encrypted variables file:

```bash
ansible-vault create group_vars/all/vault.yml
```

Example contents:

```yaml
---
database_password: "replace-with-a-secure-secret"
api_token: "replace-with-a-secure-token"
```

Edit an existing encrypted file:

```bash
ansible-vault edit group_vars/all/vault.yml
```

Encrypt an existing file:

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

Run a playbook with Vault:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Alternatively, use a protected password file:

```bash
ansible-playbook playbooks/site.yml \
  --vault-password-file ~/.ansible-vault-password
```

Protect the password file:

```bash
chmod 600 ~/.ansible-vault-password
```

Never commit Vault passwords, private keys, or unencrypted secrets to a repository.

# 🗁 Install External Collections and Roles

Ansible collections package modules, plugins, roles, and related content.

Create:

```bash
nano requirements.yml
```

Example:

```yaml
---
collections:
  - name: community.general
    version: ">=10.0.0"

roles: []
```

Install the requirements:

```bash
ansible-galaxy collection install -r requirements.yml
```

List installed collections:

```bash
ansible-galaxy collection list
```

For reproducible automation, pin tested collection versions instead of relying on unrestricted version ranges.

# 🗁 Validate and Execute the Project

Before applying changes, validate the project.

```bash
# Check Ansible configuration
ansible-config dump --only-changed

# Validate inventory
ansible-inventory --graph

# Validate playbook syntax
ansible-playbook --syntax-check playbooks/site.yml

# List target hosts
ansible-playbook playbooks/site.yml --list-hosts

# List tasks
ansible-playbook playbooks/site.yml --list-tasks

# Preview supported changes
ansible-playbook playbooks/site.yml --check --diff

# Execute the playbook
ansible-playbook playbooks/site.yml
```

Use an explicit inventory when switching environments. Review the target hosts and expected changes before running production automation.

# 🗁 Automation Workflow

```mermaid
flowchart TD
    A[Create Ansible Project] --> B[Configure Ansible]
    B --> C[Define Inventory]
    C --> D[Configure SSH Access]
    D --> E[Test Connectivity]
    E --> F[Write Playbooks]
    F --> G[Create Reusable Roles]
    G --> H[Define Variables and Templates]
    H --> I[Protect Secrets with Vault]
    I --> J[Validate Syntax and Inventory]
    J --> K[Run Check Mode]
    K --> L{Changes Approved?}
    L -->|No| F
    L -->|Yes| M[Execute Playbook]
    M --> N[Verify Managed Hosts]
```

# 🗁 Best Practices

### 🖆 Project Organization

* Keep inventories separate for development, staging, and production.
* Organize reusable automation into roles.
* Use descriptive playbook, task, variable, and handler names.
* Store environment-specific variables with their respective inventories.
* Keep project configuration in version control.

### 🖆 Security

* Use SSH key-based authentication.
* Keep SSH host-key verification enabled.
* Use dedicated automation accounts with minimum required privileges.
* Use Ansible Vault for sensitive variables.
* Restrict access to private keys and Vault password files.
* Avoid exposing secrets in task output, logs, or command-line arguments.
* Review third-party collections and roles before installing them.

### 🖆 Reliability

* Prefer idempotent Ansible modules over shell commands.
* Use handlers for service reloads and restarts.
* Validate configuration files before deploying them.
* Test changes in development or staging before production.
* Use check mode and diff mode where supported.
* Keep inventories and variables under review.
* Record and review automation execution results.

### 🖆 Maintainability

* Use roles for reusable infrastructure components.
* Keep defaults configurable.
* Document required variables and dependencies.
* Pin tested collection and role versions.
* Use meaningful Git commits for infrastructure changes.
* Test automation after changing Ansible versions or dependencies.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| SSH connection refused | SSH service unavailable or firewall blocking access | Verify SSH service, network path, and firewall |
| Permission denied | Incorrect SSH user or key | Verify inventory credentials and authorized keys |
| Host key verification failed | Host fingerprint changed or is unknown | Verify the fingerprint and update trusted known-host entries |
| Python interpreter error | Python missing or incorrectly detected | Install Python or configure `ansible_python_interpreter` |
| Sudo permission denied | User lacks privilege escalation permissions | Configure appropriate sudo privileges |
| Host not found | Incorrect inventory hostname or address | Validate inventory and DNS |
| Role not found | Incorrect role directory or role name | Check `roles_path` and project structure |
| Undefined variable | Variable missing or incorrectly named | Check variable scope and spelling |
| Playbook syntax error | Invalid YAML indentation or structure | Run `--syntax-check` and inspect the reported location |
| Handler not executed | Task did not report a change or notification name differs | Check task results and handler names |

# 🗁 Final Project Checklist

* [ ] Ansible is installed on the control node.
* [ ] SSH access is configured for managed hosts.
* [ ] Project directories are organized.
* [ ] `ansible.cfg` is configured.
* [ ] Development, staging, and production inventories are defined.
* [ ] Managed host connectivity is verified.
* [ ] Playbooks are created and syntax-checked.
* [ ] Reusable roles are implemented.
* [ ] Handlers and templates are configured where needed.
* [ ] Environment-specific variables are separated.
* [ ] Sensitive values are protected with Ansible Vault.
* [ ] Required collections are documented.
* [ ] Changes are reviewed before production execution.

# 🗁 Useful Commands Reference

| Command | Description |
|---|---|
| `ansible --version` | Display Ansible version and configuration location |
| `ansible all -m ping` | Test connectivity |
| `ansible-inventory --graph` | Display inventory groups |
| `ansible-inventory --list` | Display inventory data |
| `ansible-playbook playbooks/site.yml` | Execute a playbook |
| `ansible-playbook --syntax-check playbooks/site.yml` | Validate playbook syntax |
| `ansible-playbook --check --diff playbooks/site.yml` | Preview supported changes |
| `ansible-galaxy role init roles/example` | Create a role structure |
| `ansible-galaxy collection install -r requirements.yml` | Install collection dependencies |
| `ansible-vault create secrets.yml` | Create an encrypted file |
| `ansible-vault edit secrets.yml` | Edit an encrypted file |

A well-organized Ansible project makes infrastructure configuration repeatable, auditable, and easier to maintain. Start with a small inventory and a focused playbook, then expand into reusable roles and environment-specific automation as the infrastructure grows.

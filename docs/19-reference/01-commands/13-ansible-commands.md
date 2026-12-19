# Ansible Commands

Ansible is an open-source automation and configuration management tool used to automate infrastructure provisioning, application deployment, system configuration, and routine administrative tasks.

Ansible uses SSH for managing most Linux and Unix systems and WinRM or other supported connection methods for Windows hosts. It generally operates without installing an agent on managed nodes.

Ansible is commonly used for:

* Configuration management.
* Server provisioning.
* Application deployment.
* Package installation and updates.
* User and permission management.
* Service management.
* Infrastructure automation.
* Cloud resource management.
* Security configuration.
* CI/CD automation.
* Orchestration across multiple servers.

Ansible automation is primarily written using YAML-based playbooks.

# 🗁 Ansible Architecture

Ansible uses a control node to execute automation against managed nodes.

```mermaid
flowchart TD
    A["Ansible Control Node"] --> B["Inventory"]
    A --> C["Configuration"]
    A --> D["Playbooks"]
    D --> E["Modules"]
    E --> F["Managed Node 1"]
    E --> G["Managed Node 2"]
    E --> H["Managed Node 3"]
    F --> I["SSH"]
    G --> I
    H --> I
```

| Component | Description |
|---|---|
| Control node | Machine where Ansible commands execute |
| Managed node | System controlled by Ansible |
| Inventory | Defines managed hosts and groups |
| Playbook | YAML automation instructions |
| Task | Individual automation operation |
| Module | Performs a specific operation |
| Role | Reusable automation structure |
| Collection | Distributable package of Ansible content |
| Variable | Stores configurable values |
| Handler | Runs when notified by a task |
| Plugin | Extends Ansible functionality |

# 🗁 Installation

Check whether Ansible is installed:

```bash
ansible --version
```

On Ubuntu, install Ansible using the distribution package:

```bash
sudo apt update
sudo apt install ansible
```

Install Ansible using Python's package manager in an isolated environment:

```bash
python3 -m venv ~/.venvs/ansible
source ~/.venvs/ansible/bin/activate

python -m pip install --upgrade pip
python -m pip install ansible
```

Install the community package:

```bash
python -m pip install ansible
```

Install the minimal Ansible package:

```bash
python -m pip install ansible-core
```

The `ansible` package includes a broader collection of community content, while `ansible-core` provides the core automation engine and essential command-line tools.

Verify the installation:

```bash
ansible --version
ansible-playbook --version
ansible-galaxy --version
```

# 🗁 Ansible Command Syntax

```bash
ansible [OPTIONS] HOST_PATTERN -m MODULE -a ARGUMENTS
```

General structure:

| Component | Description |
|---|---|
| `ansible` | Ad hoc command-line tool |
| `OPTIONS` | Command options |
| `HOST_PATTERN` | Target hosts or groups |
| `-m` | Specifies a module |
| `-a` | Supplies module arguments |

Example:

```bash
ansible all -m ping
```

This runs the Ansible `ping` module against all hosts in the inventory.

# 🗁 Checking Ansible Version

Display Ansible version:

```bash
ansible --version
```

Display the installed Ansible Core version:

```bash
ansible --version
```

Display Ansible configuration and related paths:

```bash
ansible --version
```

The output includes information such as:

* Ansible version.
* Python interpreter.
* Configuration file location.
* Module search paths.
* Collection locations.
* Executable location.

# 🗁 Ansible Configuration

Ansible uses `ansible.cfg` to configure default behavior.

Check the active configuration file:

```bash
ansible --version
```

Display the configuration file search order:

```bash
ansible-config init --disabled
```

Display available configuration settings:

```bash
ansible-config list
```

Show effective configuration values:

```bash
ansible-config dump
```

Show only changed configuration values:

```bash
ansible-config dump --only-changed
```

Validate a configuration file:

```bash
ansible-config validate
```

Generate a sample configuration:

```bash
ansible-config init --disabled > ansible.cfg
```

Example `ansible.cfg`:

```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
host_key_checking = True
forks = 10
timeout = 30
interpreter_python = auto_silent

[privilege_escalation]
become = False
become_method = sudo
become_user = root
```

Important configuration settings:

| Setting | Purpose |
|---|---|
| `inventory` | Default inventory path |
| `remote_user` | Default remote login user |
| `host_key_checking` | Controls SSH host-key verification |
| `forks` | Maximum parallel worker processes |
| `timeout` | Connection timeout |
| `roles_path` | Role search paths |
| `collections_path` | Collection search paths |
| `private_key_file` | Default SSH private key |
| `interpreter_python` | Python interpreter discovery behavior |

Keep SSH host-key checking enabled in production environments.

# 🗁 Inventory Management

Inventory defines the systems managed by Ansible.

Create an inventory file:

```ini
[web]
web1.example.com
web2.example.com

[database]
db1.example.com

[production:children]
web
database
```

Run commands against all hosts:

```bash
ansible all -i inventory.ini -m ping
```

Run commands against the web group:

```bash
ansible web -i inventory.ini -m ping
```

Run commands against the database group:

```bash
ansible database -i inventory.ini -m ping
```

List all inventory hosts:

```bash
ansible all -i inventory.ini --list-hosts
```

List hosts in a specific group:

```bash
ansible web -i inventory.ini --list-hosts
```

Display inventory in graph format:

```bash
ansible-inventory -i inventory.ini --graph
```

Display inventory as JSON:

```bash
ansible-inventory -i inventory.ini --list
```

Display inventory in YAML:

```bash
ansible-inventory -i inventory.ini --list --yaml
```

# 🗁 Inventory Host Variables

Define variables for individual hosts:

```ini
[web]
web1.example.com ansible_user=ubuntu ansible_port=22
web2.example.com ansible_user=admin ansible_port=2222
```

Define group variables:

```ini
[web:vars]
ansible_user=ubuntu
ansible_python_interpreter=auto_silent
```

Use an SSH private key:

```ini
[web]
web1.example.com ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

Define host aliases:

```ini
[web]
web01 ansible_host=192.168.1.101 ansible_user=ubuntu
web02 ansible_host=192.168.1.102 ansible_user=ubuntu
```

Run a command using an alias:

```bash
ansible web01 -i inventory.ini -m ping
```

# 🗁 Dynamic Inventory

Dynamic inventory obtains host information from external infrastructure sources.

Display hosts from a dynamic inventory source:

```bash
ansible-inventory -i inventory.aws_ec2.yml --list
```

Display its group structure:

```bash
ansible-inventory -i inventory.aws_ec2.yml --graph
```

Inspect a specific host:

```bash
ansible-inventory -i inventory.aws_ec2.yml --host web-server-01
```

Dynamic inventory can be implemented through:

* Cloud provider inventory plugins.
* Kubernetes inventory plugins.
* Custom inventory scripts.
* External inventory integrations.

Install the AWS collection:

```bash
ansible-galaxy collection install amazon.aws
```

Example AWS EC2 inventory configuration:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - ap-south-1

filters:
  instance-state-name: running

keyed_groups:
  - key: tags.Environment
    prefix: environment
```

The required collection, cloud credentials, SDK dependencies, and plugin configuration must be available on the control node.

# 🗁 Testing Connectivity

Use the `ping` module to test Ansible connectivity.

```bash
ansible all -i inventory.ini -m ping
```

Test a specific group:

```bash
ansible web -i inventory.ini -m ping
```

Test one host:

```bash
ansible web01 -i inventory.ini -m ping
```

Use a specific remote user:

```bash
ansible all -i inventory.ini -m ping -u ubuntu
```

Use a private SSH key:

```bash
ansible all -i inventory.ini -m ping \
  --private-key ~/.ssh/id_ed25519
```

Test with privilege escalation:

```bash
ansible all -i inventory.ini -m ping -b
```

The Ansible `ping` module is not an ICMP network ping. It checks whether Ansible can connect to the managed host and execute its module successfully.

# 🗁 Ad Hoc Commands

Ad hoc commands execute individual operations without creating a playbook.

Check uptime:

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

Check system hostname:

```bash
ansible all -i inventory.ini -m command -a "hostname"
```

Check disk usage:

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

Check memory usage:

```bash
ansible all -i inventory.ini -m command -a "free -h"
```

Check kernel version:

```bash
ansible all -i inventory.ini -m command -a "uname -r"
```

Check operating system information:

```bash
ansible all -i inventory.ini -m command -a "cat /etc/os-release"
```

Run a command against a specific host:

```bash
ansible web01 -i inventory.ini -m command -a "uptime"
```

Run a command as another user:

```bash
ansible all -i inventory.ini -m command \
  -a "whoami" -u ubuntu
```

# 🗁 Command and Shell Modules

The `command` module executes commands without invoking a shell.

```bash
ansible all -i inventory.ini \
  -m command \
  -a "uptime"
```

The `shell` module executes commands through a shell.

```bash
ansible all -i inventory.ini \
  -m shell \
  -a "echo $HOME"
```

Use shell pipelines:

```bash
ansible all -i inventory.ini \
  -m shell \
  -a "ps aux | grep nginx"
```

Execute multiple commands:

```bash
ansible all -i inventory.ini \
  -m shell \
  -a "cd /var/log && ls -lah"
```

Use the `chdir` argument with the command module:

```bash
ansible all -i inventory.ini \
  -m command \
  -a "ls -lah chdir=/var/log"
```

Prefer the `command` module when shell features are unnecessary. Use `shell` only when pipes, redirection, shell expansion, or other shell functionality is required.

# 🗁 Managing Packages

Install Nginx on Debian or Ubuntu:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.apt \
  -a "name=nginx state=present"
```

Update package indexes:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.apt \
  -a "update_cache=yes"
```

Upgrade installed packages:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.apt \
  -a "upgrade=dist update_cache=yes"
```

Install packages on RHEL-based systems:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.dnf \
  -a "name=nginx state=present"
```

Remove a package:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.apt \
  -a "name=nginx state=absent"
```

Install multiple packages:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.apt \
  -a "name=nginx,curl,git state=present"
```

# 🗁 Managing Services

Start Nginx:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.service \
  -a "name=nginx state=started"
```

Stop Nginx:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.service \
  -a "name=nginx state=stopped"
```

Restart Nginx:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.service \
  -a "name=nginx state=restarted"
```

Reload Nginx:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.service \
  -a "name=nginx state=reloaded"
```

Enable a service at boot:

```bash
ansible web -i inventory.ini \
  -b \
  -m ansible.builtin.service \
  -a "name=nginx enabled=yes"
```

Check service status:

```bash
ansible web -i inventory.ini \
  -m command \
  -a "systemctl status nginx"
```

# 🗁 Managing Files and Directories

Create a directory:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/opt/application state=directory mode=0755"
```

Create an empty file:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/opt/application/app.log state=touch mode=0644"
```

Delete a file:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/tmp/old-file state=absent"
```

Change file permissions:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/opt/application/app.conf mode=0640"
```

Change file ownership:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/opt/application owner=ubuntu group=ubuntu state=directory"
```

Recursively change directory ownership:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.file \
  -a "path=/opt/application owner=ubuntu group=ubuntu recurse=yes state=directory"
```

# 🗁 Copying Files

Copy a local file to managed hosts:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.copy \
  -a "src=app.conf dest=/etc/app.conf"
```

Copy with specific permissions:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.copy \
  -a "src=app.conf dest=/etc/app.conf owner=root group=root mode=0644"
```

Copy a directory:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.copy \
  -a "src=./application/ dest=/opt/application/"
```

Copy a file from managed hosts to the control node:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.fetch \
  -a "src=/var/log/syslog dest=./logs/"
```

# 🗁 Managing Users and Groups

Create a user:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.user \
  -a "name=developer state=present"
```

Create a user with a home directory:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.user \
  -a "name=developer create_home=yes shell=/bin/bash"
```

Add a user to a group:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.user \
  -a "name=developer groups=sudo append=yes"
```

Remove a user:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.user \
  -a "name=developer state=absent remove=yes"
```

Create a group:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.group \
  -a "name=developers state=present"
```

# 🗁 Managing Cron Jobs

Create a scheduled task:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.cron \
  -a "name=Daily Backup minute=0 hour=2 job='/usr/local/bin/backup.sh'"
```

Remove a scheduled task:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.cron \
  -a "name=Daily Backup state=absent"
```

Create a cron job for a specific user:

```bash
ansible all -i inventory.ini \
  -b \
  -m ansible.builtin.cron \
  -a "name=Log Cleanup minute=30 hour=1 job='/usr/local/bin/cleanup.sh' user=root"
```

# 🗁 Managing Firewall Rules

Ansible can manage firewall configuration through operating-system-specific modules and collections.

Example using the `community.general` collection with UFW:

Install the collection:

```bash
ansible-galaxy collection install community.general
```

Allow SSH:

```bash
ansible all -i inventory.ini \
  -b \
  -m community.general.ufw \
  -a "rule=allow port=22 proto=tcp"
```

Allow HTTP:

```bash
ansible all -i inventory.ini \
  -b \
  -m community.general.ufw \
  -a "rule=allow port=80 proto=tcp"
```

Enable UFW:

```bash
ansible all -i inventory.ini \
  -b \
  -m community.general.ufw \
  -a "state=enabled"
```

Check firewall status:

```bash
ansible all -i inventory.ini \
  -b \
  -m command \
  -a "ufw status"
```

Ensure remote administrative access is permitted before enabling firewall rules.

# 🗁 Running Commands with Privilege Escalation

Use `-b` or `--become` to execute tasks with elevated privileges.

```bash
ansible all -i inventory.ini -b -m command -a "whoami"
```

Specify the privilege escalation method:

```bash
ansible all -i inventory.ini \
  -b \
  --become-method=sudo \
  -m command \
  -a "whoami"
```

Run as a specific privileged user:

```bash
ansible all -i inventory.ini \
  -b \
  --become-user=root \
  -m command \
  -a "whoami"
```

Ask for the privilege escalation password:

```bash
ansible all -i inventory.ini -b -K -m ping
```

Use a different remote login user:

```bash
ansible all -i inventory.ini \
  -u ubuntu \
  -b \
  -m command \
  -a "whoami"
```

# 🗁 SSH Connection Options

Specify the SSH user:

```bash
ansible all -i inventory.ini -u ubuntu -m ping
```

Specify a private key:

```bash
ansible all -i inventory.ini \
  --private-key ~/.ssh/id_ed25519 \
  -m ping
```

Specify an SSH port:

```bash
ansible all -i inventory.ini \
  -e ansible_port=2222 \
  -m ping
```

Ask for the SSH password:

```bash
ansible all -i inventory.ini -k -m ping
```

Use an SSH connection timeout:

```bash
ansible all -i inventory.ini \
  -T 30 \
  -m ping
```

Use SSH connection multiplexing and other SSH settings through the appropriate Ansible SSH configuration options or SSH client configuration.

# 🗁 Running Playbooks

Use `ansible-playbook` to execute YAML playbooks.

Run a playbook:

```bash
ansible-playbook -i inventory.ini site.yml
```

Run against a specific group:

```bash
ansible-playbook -i inventory.ini site.yml --limit web
```

Run against a single host:

```bash
ansible-playbook -i inventory.ini site.yml --limit web01
```

Run with a specific user:

```bash
ansible-playbook -i inventory.ini site.yml -u ubuntu
```

Run with privilege escalation:

```bash
ansible-playbook -i inventory.ini site.yml -b
```

Ask for the SSH password:

```bash
ansible-playbook -i inventory.ini site.yml -k
```

Ask for the privilege escalation password:

```bash
ansible-playbook -i inventory.ini site.yml -K
```

Run with a variable file:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e @production.yml
```

Run with a variable:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e "environment=production"
```

# 🗁 Ansible Playbook Example

Create `site.yml`:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Update package cache
      ansible.builtin.apt:
        update_cache: true

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Execute the playbook:

```bash
ansible-playbook -i inventory.ini site.yml
```

# 🗁 Checking Playbook Syntax

Validate playbook syntax:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

This checks the playbook structure and syntax without executing its tasks.

List tasks:

```bash
ansible-playbook -i inventory.ini site.yml --list-tasks
```

List target hosts:

```bash
ansible-playbook -i inventory.ini site.yml --list-hosts
```

List available tags:

```bash
ansible-playbook -i inventory.ini site.yml --list-tags
```

# 🗁 Dry Run and Check Mode

Use `--check` to simulate task execution where the relevant modules support check mode.

```bash
ansible-playbook -i inventory.ini site.yml --check
```

Combine check mode with diff output:

```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```

Check mode does not guarantee that every task can predict its changes. Some modules do not fully support check mode, and tasks dependent on actual changes may behave differently.

# 🗁 Debugging Playbooks

Increase output verbosity:

```bash
ansible-playbook -i inventory.ini site.yml -v
```

Use higher verbosity:

```bash
ansible-playbook -i inventory.ini site.yml -vv
```

Detailed debugging:

```bash
ansible-playbook -i inventory.ini site.yml -vvv
```

Maximum verbosity:

```bash
ansible-playbook -i inventory.ini site.yml -vvvv
```

Use the debug module in a playbook:

```yaml
---
- name: Debug variables
  hosts: all

  tasks:
    - name: Display a message
      ansible.builtin.debug:
        msg: "Ansible is working"
```

Display a variable:

```yaml
- name: Display hostname
  ansible.builtin.debug:
    var: inventory_hostname
```

# 🗁 Working with Tags

Run a playbook with a specific tag:

```bash
ansible-playbook -i inventory.ini site.yml --tags nginx
```

Skip a tag:

```bash
ansible-playbook -i inventory.ini site.yml --skip-tags database
```

List available tags:

```bash
ansible-playbook -i inventory.ini site.yml --list-tags
```

Example tagged task:

```yaml
---
- name: Install application
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
      tags:
        - nginx
        - packages

    - name: Install Git
      ansible.builtin.apt:
        name: git
        state: present
      tags:
        - git
        - packages
```

# 🗁 Limiting Playbook Execution

Run against one group:

```bash
ansible-playbook -i inventory.ini site.yml --limit web
```

Run against one host:

```bash
ansible-playbook -i inventory.ini site.yml --limit web01
```

Run against multiple hosts:

```bash
ansible-playbook -i inventory.ini site.yml --limit "web01,web02"
```

Exclude a host:

```bash
ansible-playbook -i inventory.ini site.yml --limit 'all:!db01'
```

Run against a subset of hosts using a pattern:

```bash
ansible-playbook -i inventory.ini site.yml --limit 'web:&production'
```

# 🗁 Managing Variables in Playbooks

Pass a variable through the command line:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e "app_version=2.0.0"
```

Pass multiple variables:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e "environment=production app_port=8080"
```

Load variables from a JSON file:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e @vars.json
```

Load variables from a YAML file:

```bash
ansible-playbook -i inventory.ini site.yml \
  -e @vars.yml
```

Example `vars.yml`:

```yaml
---
app_name: my-application
app_version: "2.0.0"
app_port: 8080
environment: production
```

# 🗁 Working with Roles

Roles organize automation into reusable directories.

Create a role:

```bash
ansible-galaxy role init nginx
```

Typical role structure:

```text
nginx/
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
├── vars/
│   └── main.yml
└── README.md
```

Use a role in a playbook:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  roles:
    - nginx
```

Install roles from Ansible Galaxy:

```bash
ansible-galaxy role install geerlingguy.nginx
```

List installed roles:

```bash
ansible-galaxy role list
```

Remove an installed role:

```bash
ansible-galaxy role remove geerlingguy.nginx
```

# 🗁 Managing Collections

Collections package Ansible modules, plugins, roles, and documentation.

Install a collection:

```bash
ansible-galaxy collection install community.general
```

Install a specific collection version:

```bash
ansible-galaxy collection install community.general:10.0.0
```

List installed collections:

```bash
ansible-galaxy collection list
```

Display collection details:

```bash
ansible-doc community.general.ufw
```

Install collections from a requirements file:

```bash
ansible-galaxy collection install -r requirements.yml
```

Example `requirements.yml`:

```yaml
---
collections:
  - name: community.general
    version: "10.0.0"

  - name: ansible.posix
    version: "2.0.0"
```

The versions are examples. Select versions compatible with the installed Ansible Core release.

# 🗁 Ansible Documentation Commands

Display module documentation:

```bash
ansible-doc ansible.builtin.ping
```

Display apt module documentation:

```bash
ansible-doc ansible.builtin.apt
```

Display service module documentation:

```bash
ansible-doc ansible.builtin.service
```

Display documentation for a collection module:

```bash
ansible-doc community.general.ufw
```

List available modules:

```bash
ansible-doc -l
```

Search module documentation:

```bash
ansible-doc -l | grep nginx
```

Display plugin documentation:

```bash
ansible-doc -t connection -l
```

Display documentation for a specific connection plugin:

```bash
ansible-doc -t connection ansible.builtin.ssh
```

# 🗁 Managing Vault Secrets

Ansible Vault encrypts sensitive data such as passwords, API keys, and credentials.

Create an encrypted file:

```bash
ansible-vault create secrets.yml
```

Encrypt an existing file:

```bash
ansible-vault encrypt secrets.yml
```

Decrypt a file:

```bash
ansible-vault decrypt secrets.yml
```

Edit an encrypted file:

```bash
ansible-vault edit secrets.yml
```

View an encrypted file:

```bash
ansible-vault view secrets.yml
```

Change the Vault password:

```bash
ansible-vault rekey secrets.yml
```

Encrypt a string:

```bash
ansible-vault encrypt_string 'MySecretPassword'
```

Encrypt a string with a variable name:

```bash
ansible-vault encrypt_string \
  --name 'database_password' \
  'MySecretPassword'
```

Run a playbook using a Vault password prompt:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

Run using a password file:

```bash
ansible-playbook -i inventory.ini site.yml \
  --vault-password-file .vault-pass
```

Use a Vault ID:

```bash
ansible-playbook -i inventory.ini site.yml \
  --vault-id production@prompt
```

Encrypt a file with a Vault ID:

```bash
ansible-vault encrypt secrets.yml \
  --vault-id production@prompt
```

Vault encrypts data at rest. Decrypted values may still appear in task output or logs unless sensitive tasks use appropriate protections such as `no_log: true`.

# 🗁 Working with Facts

Ansible facts contain information collected from managed nodes.

Gather facts:

```bash
ansible all -i inventory.ini -m ansible.builtin.setup
```

Gather only network-related facts:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.setup \
  -a "filter=ansible_*_ipv4"
```

Display distribution information:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.setup \
  -a "filter=ansible_distribution*"
```

Display memory facts:

```bash
ansible all -i inventory.ini \
  -m ansible.builtin.setup \
  -a "filter=ansible_mem*"
```

Disable fact gathering in a playbook:

```yaml
---
- name: Configure servers
  hosts: all
  gather_facts: false

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        var: inventory_hostname
```

# 🗁 Managing Handlers

Handlers execute when notified by tasks.

Example:

```yaml
---
- name: Configure Nginx
  hosts: web
  become: true

  tasks:
    - name: Update Nginx configuration
      ansible.builtin.copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        owner: root
        group: root
        mode: "0644"
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Handlers normally execute once at the end of a play when notified, even if multiple tasks notify the same handler.

# 🗁 Managing Async Tasks

Ansible supports asynchronous task execution.

Run a task asynchronously:

```yaml
---
- name: Run long-running task
  hosts: all

  tasks:
    - name: Execute background operation
      ansible.builtin.command: /usr/local/bin/long-task.sh
      async: 3600
      poll: 0
      register: task_result

    - name: Check task status
      ansible.builtin.async_status:
        jid: "{{ task_result.ansible_job_id }}"
      register: job_status
      until: job_status.finished
      retries: 60
      delay: 10
```

The `async` value specifies the maximum allowed runtime in seconds. A `poll` value of `0` starts the operation without immediately waiting for completion.

# 🗁 Managing Parallel Execution

Control the number of simultaneous hosts using `--forks`.

Run against 20 hosts in parallel:

```bash
ansible all -i inventory.ini -f 20 -m ping
```

Run a playbook with 10 forks:

```bash
ansible-playbook -i inventory.ini site.yml -f 10
```

Set the default fork count in `ansible.cfg`:

```ini
[defaults]
forks = 10
```

Use serial execution in a playbook:

```yaml
---
- name: Rolling application deployment
  hosts: web
  serial: 2

  tasks:
    - name: Display deployment target
      ansible.builtin.debug:
        msg: "Deploying to {{ inventory_hostname }}"
```

`serial` controls how many hosts are processed in each batch, while forks controls parallel worker capacity.

# 🗁 Managing Playbook Execution Strategies

Ansible supports different execution strategies.

Linear strategy:

```yaml
---
- name: Configure servers
  hosts: all
  strategy: linear

  tasks:
    - name: First task
      ansible.builtin.debug:
        msg: "First task"

    - name: Second task
      ansible.builtin.debug:
        msg: "Second task"
```

Free strategy:

```yaml
---
- name: Configure servers
  hosts: all
  strategy: free

  tasks:
    - name: Run operation
      ansible.builtin.command: uptime
```

The linear strategy synchronizes task progression across hosts within the current batch. The free strategy allows each host to proceed through tasks independently.

# 🗁 Managing Windows Hosts

Ansible can manage Windows systems using supported Windows connection methods and modules.

Install the Windows collection if required:

```bash
ansible-galaxy collection install ansible.windows
```

Example inventory:

```ini
[windows]
win01 ansible_host=192.168.1.50

[windows:vars]
ansible_connection=winrm
ansible_user=Administrator
ansible_port=5986
ansible_winrm_transport=ntlm
ansible_winrm_server_cert_validation=validate
```

Check Windows connectivity:

```bash
ansible windows -i inventory.ini -m ansible.windows.win_ping
```

Run a PowerShell command:

```bash
ansible windows -i inventory.ini \
  -m ansible.windows.win_shell \
  -a "Get-ComputerInfo"
```

Check Windows services:

```bash
ansible windows -i inventory.ini \
  -m ansible.windows.win_service_info
```

Install a Windows package using the appropriate supported package module or Windows package-management tooling.

Windows management requires appropriate WinRM or other supported connection configuration, authentication, and firewall access.

# 🗁 Ansible Lint

Ansible Lint checks playbooks and roles for common issues and recommended practices.

Install:

```bash
python -m pip install ansible-lint
```

Check version:

```bash
ansible-lint --version
```

Lint a playbook:

```bash
ansible-lint site.yml
```

Lint a project:

```bash
ansible-lint .
```

Run linting in a CI pipeline:

```bash
ansible-lint --offline .
```

Use the options supported by the installed Ansible Lint version. Keep linting configuration under version control for consistent results.

# 🗁 Ansible Navigator

Ansible Navigator provides an interface for working with Ansible automation execution environments and content.

Check installation:

```bash
ansible-navigator --version
```

Display configuration:

```bash
ansible-navigator settings
```

Run a playbook:

```bash
ansible-navigator run site.yml
```

Run a playbook using an inventory:

```bash
ansible-navigator run site.yml \
  -i inventory.ini
```

Run with a specific execution environment:

```bash
ansible-navigator run site.yml \
  --eei quay.io/ansible/creator-ee:latest
```

Execution environments package Ansible Core, collections, Python dependencies, and other required automation components.

# 🗁 Ansible Command-Line Options

| Option | Description |
|---|---|
| `-i` | Specify inventory |
| `-m` | Specify module |
| `-a` | Specify module arguments |
| `-u` | Specify remote user |
| `-b` | Enable privilege escalation |
| `-K` | Ask for privilege escalation password |
| `-k` | Ask for SSH password |
| `-e` | Set extra variables |
| `-f` | Set parallel forks |
| `-l` | Limit target hosts |
| `-v` | Increase verbosity |
| `-vv` | More detailed output |
| `-vvv` | Debug-level output |
| `-vvvv` | Connection debugging |
| `-T` | Set connection timeout |
| `--check` | Run in check mode |
| `--diff` | Display file differences |
| `--syntax-check` | Check playbook syntax |
| `--list-hosts` | List target hosts |
| `--list-tasks` | List playbook tasks |
| `--list-tags` | List playbook tags |
| `--tags` | Run selected tags |
| `--skip-tags` | Skip selected tags |
| `--private-key` | Specify SSH private key |
| `--ask-vault-pass` | Prompt for Vault password |
| `--vault-password-file` | Specify Vault password file |
| `--limit` | Restrict execution to matching hosts |
| `--start-at-task` | Start at a named task |
| `--step` | Confirm tasks interactively |
| `--flush-cache` | Clear the fact cache |

# 🗁 Important Ansible Commands Reference

| Command | Purpose |
|---|---|
| `ansible --version` | Display version information |
| `ansible all -m ping` | Test managed-node connectivity |
| `ansible all -m setup` | Gather system facts |
| `ansible all --list-hosts` | List inventory hosts |
| `ansible-inventory --list` | Display inventory |
| `ansible-inventory --graph` | Display inventory hierarchy |
| `ansible-config list` | List configuration settings |
| `ansible-config dump` | Display effective configuration |
| `ansible-doc -l` | List module documentation |
| `ansible-doc MODULE` | Display module documentation |
| `ansible-playbook site.yml` | Execute a playbook |
| `ansible-playbook site.yml --check` | Run check mode |
| `ansible-playbook site.yml --syntax-check` | Validate playbook syntax |
| `ansible-playbook site.yml --list-tasks` | List tasks |
| `ansible-playbook site.yml --list-hosts` | List target hosts |
| `ansible-galaxy role init ROLE` | Create a role |
| `ansible-galaxy role list` | List installed roles |
| `ansible-galaxy collection install NAME` | Install a collection |
| `ansible-galaxy collection list` | List installed collections |
| `ansible-vault create FILE` | Create an encrypted file |
| `ansible-vault encrypt FILE` | Encrypt a file |
| `ansible-vault decrypt FILE` | Decrypt a file |
| `ansible-vault edit FILE` | Edit an encrypted file |
| `ansible-vault view FILE` | View an encrypted file |
| `ansible-lint PLAYBOOK` | Check automation quality |
| `ansible-navigator run PLAYBOOK` | Execute through Navigator |

# 🗁 Common Troubleshooting

**Ansible command not found**

Check whether Ansible is installed:

```bash
ansible --version
```

Check the executable path:

```bash
which ansible
```

Activate the Python virtual environment if Ansible was installed inside one:

```bash
source ~/.venvs/ansible/bin/activate
```

**SSH connection failure**

Test SSH directly:

```bash
ssh ubuntu@192.168.1.101
```

Check SSH connectivity and host configuration:

```bash
ansible web -i inventory.ini -m ping -vvv
```

Verify:

* Managed host IP address.
* SSH service availability.
* Remote username.
* Private key permissions.
* Firewall rules.
* SSH port.
* Host-key verification.

**Permission denied**

Use privilege escalation:

```bash
ansible all -i inventory.ini -b -m ping
```

If required, request the privilege escalation password:

```bash
ansible all -i inventory.ini -b -K -m ping
```

**Python interpreter not found**

Inspect Python on the managed host:

```bash
ansible all -i inventory.ini \
  -m raw \
  -a "python3 --version"
```

Set the interpreter in inventory:

```ini
[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

The `raw` module does not require Python on the managed node, making it useful for initial bootstrap operations.

**Host unreachable**

Check the inventory:

```bash
ansible-inventory -i inventory.ini --graph
```

Test connectivity:

```bash
ansible all -i inventory.ini -m ping -vvv
```

**Invalid YAML syntax**

Validate the playbook:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

Check indentation and YAML structure.

**Module not found**

Check installed collections:

```bash
ansible-galaxy collection list
```

Install the required collection:

```bash
ansible-galaxy collection install community.general
```

**Vault password failure**

Verify the Vault password and the selected Vault ID.

Run interactively:

```bash
ansible-playbook site.yml --ask-vault-pass
```

**Unexpected task changes**

Run check mode:

```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```

Inspect task output and module documentation.

# 🗁 Best Practices

* Use a dedicated control node for automation.
* Keep inventories and playbooks under version control.
* Organize environments into separate inventories or inventory groups.
* Use YAML syntax consistently.
* Prefer fully qualified collection names for modules.
* Use declarative modules instead of shell commands where possible.
* Make tasks idempotent.
* Use roles to organize reusable automation.
* Store sensitive values with Ansible Vault or an appropriate secrets manager.
* Avoid committing plaintext passwords and private keys.
* Use SSH keys or supported secure authentication mechanisms.
* Keep host-key checking enabled.
* Apply least-privilege access.
* Use `become` only where necessary.
* Validate playbooks before execution.
* Run check mode and review diffs where supported.
* Use tags for selectively executing tasks.
* Use handlers for service restarts and reloads.
* Pin collection versions in production.
* Test automation in development before production.
* Use structured inventories for larger environments.
* Protect automation logs from sensitive data exposure.
* Use `no_log: true` for tasks that handle secrets.
* Document roles, variables, and dependencies.
* Use Ansible Lint in CI pipelines.

# 🗁 Official Documentation

* Ansible documentation: <https://docs.ansible.com/>
* Ansible installation guide: <https://docs.ansible.com/ansible/latest/installation_guide/>
* Ansible command-line tools: <https://docs.ansible.com/ansible/latest/command_guide/>
* Ansible ad hoc commands: <https://docs.ansible.com/ansible/latest/command_guide/intro_adhoc.html>
* Ansible playbooks: <https://docs.ansible.com/ansible/latest/playbook_guide/>
* Ansible inventory: <https://docs.ansible.com/ansible/latest/inventory_guide/>
* Ansible modules: <https://docs.ansible.com/ansible/latest/collections/>
* Ansible Galaxy: <https://galaxy.ansible.com/>
* Ansible Vault: <https://docs.ansible.com/ansible/latest/vault_guide/>
* Ansible Lint: <https://docs.ansible.com/projects/lint/>

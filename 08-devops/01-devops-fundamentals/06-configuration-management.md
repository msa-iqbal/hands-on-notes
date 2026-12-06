# Configuration Management

Configuration management is the practice of defining, maintaining, and controlling the configuration of systems, servers, applications, and infrastructure.

In DevOps, configuration management ensures that systems operate with consistent and predictable configurations across development, testing, staging, and production environments.

Without configuration management, servers can gradually become different because of manual changes, inconsistent software versions, missing dependencies, and undocumented modifications.

Configuration management addresses these problems through standardized configuration definitions, automation, version control, and continuous validation.

# 🗁 What Is Configuration Management?

Configuration management is the process of maintaining systems in a known and desired state.

A configuration may include:

* Operating system settings.
* Installed software packages.
* User accounts and permissions.
* Network configuration.
* Firewall rules.
* Application settings.
* System services.
* Environment variables.
* Security policies.
* File permissions.
* Scheduled tasks.

For example, a web server may require:

* Nginx installed.
* Nginx enabled at startup.
* Nginx service running.
* A specific configuration file deployed.
* Firewall rules allowing HTTP and HTTPS traffic.

Configuration management defines these requirements and applies them consistently.

# 🗁 Why Configuration Management Is Important

### 🖆 Configuration Consistency

Ensures that multiple servers maintain the same required configuration.

### 🖆 Reduced Manual Errors

Automates configuration tasks that would otherwise require repeated manual execution.

### 🖆 Configuration Drift Prevention

Detects and corrects differences between the intended configuration and the actual system state.

### 🖆 Faster Server Provisioning

Allows engineers to configure newly created servers automatically.

### 🖆 Reproducibility

Makes it possible to recreate a system using documented and version-controlled configuration definitions.

### 🖆 Improved Security

Standardizes security settings, user permissions, firewall rules, and software updates.

### 🖆 Easier Maintenance

Centralized configuration definitions make system changes easier to review, track, and maintain.

# 🗁 Configuration Management Lifecycle

A typical configuration management process includes:

1. Define the desired configuration.
2. Store configuration definitions.
3. Validate configuration changes.
4. Apply configuration to target systems.
5. Verify the resulting system state.
6. Detect configuration drift.
7. Correct unexpected differences.
8. Update configuration definitions when requirements change.

```mermaid id="k4v8ym"
flowchart TD
    A["Define Desired Configuration"] --> B["Store in Version Control"]
    B --> C["Validate Configuration"]
    C --> D["Apply Configuration"]
    D --> E["Verify System State"]
    E --> F["Detect Configuration Drift"]
    F --> G{"System Matches Desired State?"}
    G -->|Yes| H["Maintain Configuration"]
    G -->|No| I["Correct Configuration"]
    I --> E
    H --> J["Review and Improve"]
    J --> A
```

# 🗁 Desired State Configuration

Desired state configuration describes how a system should look after configuration management has been applied.

Instead of manually specifying every action, engineers define the required final state.

For example, a desired configuration may specify:

```yaml
web_server:
  package: nginx
  service:
    enabled: true
    state: started
  firewall:
    allow:
      - 80/tcp
      - 443/tcp
```

This describes the expected configuration of a web server.

A configuration management tool evaluates the actual system state and applies the required changes.

### 🖆 Desired State vs Imperative Configuration

**Desired State**

Defines the required final condition.

Example:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

**Imperative Configuration**

Defines the exact commands or steps to execute.

Example:

```bash
sudo apt-get update
sudo apt-get install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

Desired-state tools generally provide better consistency because they evaluate whether changes are actually necessary.

Imperative commands remain useful for specialized operations and procedural tasks.

# 🗁 Configuration Management Architecture

Configuration management commonly involves a control system and one or more managed systems.

### 🖆 Control Node

The control node is the system from which configuration management operations are initiated.

Depending on the tool, it may:

* Store configuration definitions.
* Maintain inventories.
* Execute automation workflows.
* Connect to managed systems.
* Validate configuration changes.
* Report execution results.

### 🖆 Managed Nodes

Managed nodes are the systems whose configurations are controlled.

Examples include:

* Linux servers.
* Windows servers.
* Virtual machines.
* Cloud instances.
* Application servers.
* Database servers.

### 🖆 Architecture Diagram

```mermaid
flowchart TD
    A["Engineer"] --> B["Configuration Repository"]
    B --> C["Configuration Management Control Node"]
    C --> D["Managed Server 1"]
    C --> E["Managed Server 2"]
    C --> F["Managed Server 3"]
    D --> G["Configured Services"]
    E --> H["Configured Services"]
    F --> I["Configured Services"]
```

Different configuration management tools use different communication models. Some use an agent on each managed node, while others use remote connections such as SSH or WinRM.

# 🗁 Configuration Management Approaches

### 🖆 Agent-Based Configuration Management

Agent-based tools install an agent on managed systems.

The agent communicates with a central management service or retrieves configuration policies.

Common characteristics:

* Agents run on managed nodes.
* Configuration can be applied periodically.
* Centralized policy management is supported.
* Continuous or scheduled configuration enforcement is possible.

Examples:

* Puppet.
* Chef.

### 🖆 Agentless Configuration Management

Agentless tools manage systems without requiring a dedicated configuration management agent on every managed node.

They commonly use existing remote management protocols.

Common characteristics:

* Remote execution.
* SSH for many Linux systems.
* WinRM for Windows systems.
* Centralized automation definitions.
* Reduced agent installation requirements.

Examples:

* Ansible.
* SSH-based automation scripts.

# 🗁 Configuration Management Tools

### 🖆 Ansible

Ansible is an automation and configuration management tool that uses YAML-based playbooks to describe tasks.

Important characteristics:

* Agentless architecture for many common environments.
* SSH-based management for Linux and Unix-like systems.
* WinRM support for Windows management.
* YAML playbooks.
* Reusable roles and collections.
* Idempotent modules for many configuration tasks.

Example:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

### 🖆 Puppet

Puppet is a configuration management platform that defines the desired state of managed systems using declarative manifests.

Important characteristics:

* Commonly uses an agent-based architecture.
* Supports centralized configuration management.
* Uses resources and manifests.
* Supports automated configuration enforcement.
* Provides reporting and compliance capabilities.

Example Puppet manifest:

```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

### 🖆 Chef

Chef is an infrastructure automation and configuration management platform.

It uses Ruby-based configuration definitions called recipes and organizes them into cookbooks.

Important characteristics:

* Uses recipes and cookbooks.
* Supports desired-state resource management.
* Commonly uses an agent-based architecture.
* Supports infrastructure automation.
* Provides reusable configuration components.

Example Chef recipe:

```ruby
package 'nginx' do
  action :install
end

service 'nginx' do
  action [:enable, :start]
end
```

### 🖆 Salt

Salt, also known as Salt Project, is an automation and configuration management platform.

It supports remote execution, configuration management, and event-driven automation.

Important characteristics:

* Supports agent-based and agentless operation modes.
* Uses YAML-based state definitions.
* Supports remote command execution.
* Provides event-driven automation capabilities.
* Supports large-scale infrastructure management.

Example Salt state:

```yaml
nginx:
  pkg.installed: []

nginx-service:
  service.running:
    - name: nginx
    - enable: true
    - require:
      - pkg: nginx
```

# 🗁 Configuration Management Tools Comparison

| Feature | Ansible | Puppet | Chef | Salt |
|---|---|---|---|---|
| Configuration Format | YAML | Puppet DSL | Ruby | YAML |
| Common Architecture | Agentless | Agent-based | Agent-based | Agent-based or agentless |
| Communication | SSH, WinRM and other connection plugins | Agent-server communication | Agent-server communication | Salt transport and remote execution |
| Learning Curve | Relatively easy | Moderate | Moderate to advanced | Moderate |
| Primary Use | Configuration and automation | Configuration enforcement | Configuration automation | Remote execution and configuration |
| Reusable Components | Roles and collections | Modules | Cookbooks | Formulas |

Tool selection should depend on infrastructure requirements, operational expertise, scale, integration needs, and maintenance expectations.

# 🗁 Configuration Files and Formats

Configuration management systems use structured files to define system settings and automation requirements.

Common formats include:

### 🖆 YAML

YAML is commonly used in Ansible playbooks, Kubernetes manifests, and CI/CD workflows.

Example:

```yaml
application:
  name: myapp
  port: 3000
  environment: production

database:
  host: localhost
  port: 5432
```

### 🖆 JSON

JSON is frequently used for application configuration, APIs, and infrastructure definitions.

Example:

```json
{
  "application": {
    "name": "myapp",
    "port": 3000,
    "environment": "production"
  },
  "database": {
    "host": "localhost",
    "port": 5432
  }
}
```

### 🖆 INI

INI is a simple configuration format based on sections and key-value pairs.

Example:

```ini
[application]
name=myapp
port=3000
environment=production

[database]
host=localhost
port=5432
```

### 🖆 TOML

TOML is commonly used for application and development tool configuration.

Example:

```toml
[application]
name = "myapp"
port = 3000
environment = "production"

[database]
host = "localhost"
port = 5432
```

# 🗁 Configuration Version Control

Configuration files should be maintained in version control systems such as Git.

Version control helps teams:

* Track configuration changes.
* Review modifications before deployment.
* Identify who changed a configuration.
* Restore previous configurations.
* Collaborate on infrastructure changes.
* Maintain consistent configuration across environments.

### 🖆 Example Repository Structure

```text
infrastructure/
├── ansible.cfg
├── inventory/
│   ├── development.ini
│   ├── staging.ini
│   └── production.ini
├── playbooks/
│   ├── webserver.yml
│   ├── database.yml
│   └── application.yml
├── roles/
│   ├── nginx/
│   ├── postgresql/
│   └── application/
└── group_vars/
    ├── development.yml
    ├── staging.yml
    └── production.yml
```

Sensitive credentials should not be committed as plaintext configuration values.

Use encrypted secrets, dedicated secret-management systems, or approved CI/CD secret stores.

# 🗁 Configuration Drift

Configuration drift occurs when the actual state of a system differs from its intended configuration.

Drift may happen because of:

* Manual changes made directly on servers.
* Untracked software installations.
* Different package versions.
* Modified configuration files.
* Inconsistent security settings.
* Failed automation runs.
* Environment-specific changes.

### 🖆 Configuration Drift Example

Suppose three web servers should have the same Nginx configuration.

| Setting | Server 1 | Server 2 | Server 3 |
|---|---|---|---|
| Nginx Version | Same | Same | Different |
| HTTP Port | 80 | 80 | 80 |
| HTTPS Port | 443 | 443 | 443 |
| Service Enabled | Yes | Yes | No |
| Configuration File | Standard | Standard | Modified |

Servers 2 and 3 may no longer match the intended configuration.

### 🖆 Detecting Configuration Drift

Configuration drift can be detected through:

* Periodic configuration checks.
* Automated compliance scans.
* Version-controlled configuration comparisons.
* Infrastructure policy checks.
* Configuration management reports.
* File integrity monitoring.

### 🖆 Correcting Configuration Drift

A configuration management tool can reapply the desired configuration to correct unexpected differences.

```mermaid id="3fz9ko"
flowchart TD
    A["Desired Configuration"] --> B["Compare Actual State"]
    C["Actual Server State"] --> B
    B --> D{"Drift Detected?"}
    D -->|No| E["Configuration Compliant"]
    D -->|Yes| F["Apply Corrective Changes"]
    F --> G["Verify Configuration"]
    G --> H["System Matches Desired State"]
```

Configuration drift should also be investigated to understand why the unexpected change occurred.

# 🗁 Idempotency in Configuration Management

Idempotency means that applying the same configuration repeatedly produces the same intended final state.

For example, an Ansible task can ensure that Nginx is installed:

```yaml
- name: Ensure Nginx is installed
  ansible.builtin.apt:
    name: nginx
    state: present
```

If Nginx is already installed, Ansible generally reports that no change is necessary.

This makes configuration management safer and more predictable.

### 🖆 Why Idempotency Matters

* Repeated automation runs are predictable.
* Unnecessary changes are avoided.
* Configuration becomes easier to maintain.
* Recovery procedures become simpler.
* Automated configuration enforcement becomes practical.

Not every operation is inherently idempotent. Tasks that append data, create timestamped resources, or perform irreversible actions require special handling.

# 🗁 Configuration Management and Infrastructure as Code

Configuration management and Infrastructure as Code (IaC) are related practices, but they focus on different aspects of infrastructure.

**Infrastructure as Code** defines and manages infrastructure resources through code.

**Configuration Management** defines and maintains the software and settings of systems.

### 🖆 Infrastructure as Code Example

Terraform provisions a virtual machine and its associated infrastructure.

```hcl
resource "local_file" "server_config" {
  filename = "${path.module}/server.txt"
  content  = "Server provisioned through Terraform"
}
```

### 🖆 Configuration Management Example

Ansible installs and configures Nginx on an existing server.

```yaml
---
- name: Configure web server
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

### 🖆 Working Together

Terraform can provision infrastructure, while Ansible configures the operating systems and software running on that infrastructure.

```mermaid id="r29pm8"
flowchart TD
    A["Infrastructure Definition"] --> B["Terraform"]
    B --> C["Provision Infrastructure"]
    C --> D["Server Inventory"]
    D --> E["Ansible"]
    E --> F["Install Packages"]
    F --> G["Configure Services"]
    G --> H["Deploy Application"]
    H --> I["Monitor System"]
```

This separation of responsibilities makes infrastructure easier to manage and maintain.

# 🗁 Configuration Management Across Environments

Applications commonly run in development, testing, staging, and production environments.

Each environment may require different configuration values while maintaining a consistent application structure.

| Configuration | Development | Staging | Production |
|---|---|---|---|
| Application Debugging | Enabled | Disabled | Disabled |
| Database | Development DB | Staging DB | Production DB |
| Logging Level | Debug | Info | Info or Warning |
| API Endpoint | Development API | Staging API | Production API |
| Credentials | Development secrets | Staging secrets | Production secrets |
| Resource Limits | Flexible | Production-like | Production requirements |

### 🖆 Environment-Specific Variables

Ansible supports variables for different environments.

Example structure:

```text
ansible/
├── inventory/
│   ├── development.ini
│   ├── staging.ini
│   └── production.ini
├── group_vars/
│   ├── development.yml
│   ├── staging.yml
│   └── production.yml
└── playbooks/
    └── deploy.yml
```

Development configuration:

```yaml
app_environment: development
app_port: 3000
log_level: debug
```

Production configuration:

```yaml
app_environment: production
app_port: 3000
log_level: info
```

Sensitive values should be supplied through a secure secret-management mechanism rather than stored directly in these files.

# 🗁 Configuration Management Security

Configuration management systems often have privileged access to servers and infrastructure.

Poorly protected configuration definitions can expose an entire environment.

### 🖆 Security Best Practices

* Follow least-privilege access.
* Protect configuration repositories.
* Encrypt sensitive configuration values.
* Avoid storing passwords in plaintext.
* Use SSH keys or approved authentication mechanisms.
* Restrict access to production inventories.
* Review configuration changes before deployment.
* Maintain audit logs.
* Validate external configuration inputs.
* Use secure communication between control systems and managed nodes.
* Keep automation tools and dependencies updated.
* Regularly review system permissions and security settings.

### 🖆 Ansible Vault

Ansible Vault provides encryption for sensitive data used in Ansible projects.

Create an encrypted file:

```bash
ansible-vault create secrets.yml
```

Edit an encrypted file:

```bash
ansible-vault edit secrets.yml
```

Encrypt an existing file:

```bash
ansible-vault encrypt credentials.yml
```

Decrypt a file:

```bash
ansible-vault decrypt credentials.yml
```

Run a playbook using an encrypted file:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Ansible Vault protects sensitive file contents, but the vault password and access to decrypted values must also be protected.

# 🗁 Practical Example: Managing Multiple Web Servers

Consider an environment containing three Linux web servers.

All servers must maintain:

* Nginx installed.
* Nginx enabled at startup.
* Nginx running.
* A standardized configuration file.
* Consistent service behavior.

### 🖆 Inventory File

Create `inventory.ini`:

```ini
[webservers]
web01 ansible_host=192.168.1.101
web02 ansible_host=192.168.1.102
web03 ansible_host=192.168.1.103
```

### 🖆 Ansible Configuration Playbook

Create `nginx.yml`:

```yaml
---
- name: Configure all web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is enabled and running
      ansible.builtin.service:
        name: nginx
        enabled: true
        state: started

    - name: Verify Nginx service
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      register: nginx_status
      changed_when: false

    - name: Display Nginx status
      ansible.builtin.debug:
        msg: "Nginx status: {{ nginx_status.stdout }}"
```

### 🖆 Execute the Playbook

```bash
ansible-playbook -i inventory.ini nginx.yml
```

The playbook applies the same configuration to all servers in the `webservers` group.

### 🖆 Expected Result

All three servers should have:

| Requirement | Expected State |
|---|---|
| Nginx Package | Installed |
| Nginx Service | Running |
| Startup Configuration | Enabled |
| Service Status | Active |

This example demonstrates how configuration management maintains consistency across multiple systems.

# 🗁 Common Configuration Management Challenges

| Challenge | Description | Solution |
|---|---|---|
| Configuration Drift | Systems develop different configurations. | Use automated configuration enforcement. |
| Manual Changes | Direct server modifications bypass version control. | Manage changes through reviewed automation. |
| Secret Exposure | Credentials are stored in configuration files. | Use encrypted secrets and secret-management systems. |
| Inconsistent Environments | Development and production configurations differ unexpectedly. | Standardize configuration and separate environment variables. |
| Complex Dependencies | Services require specific packages or execution order. | Define dependencies explicitly. |
| Automation Failures | Configuration tasks fail during execution. | Implement validation, error handling, and reporting. |
| Tool Complexity | Large configurations become difficult to maintain. | Use reusable modules, roles, and structured repositories. |
| Unauthorized Changes | Users modify production configuration without approval. | Apply access control and auditing. |

# 🗁 Best Practices

* Define configuration through version-controlled files.
* Use declarative desired-state definitions where appropriate.
* Prefer idempotent configuration tasks.
* Separate configuration from application source code.
* Maintain environment-specific variables.
* Store secrets securely.
* Use reusable roles and modules.
* Validate configuration before applying it.
* Test changes in non-production environments.
* Monitor and correct configuration drift.
* Document configuration requirements.
* Restrict production configuration access.
* Maintain audit trails for infrastructure changes.

# 🗁 Key Takeaways

* Configuration management maintains consistent system configurations.
* Desired-state configuration describes the required final system state.
* Ansible, Puppet, Chef, and Salt are common configuration management tools.
* Agent-based and agentless approaches use different management architectures.
* Configuration drift occurs when actual system state differs from the intended state.
* Idempotency makes repeated configuration runs predictable.
* Infrastructure as Code provisions resources, while configuration management configures systems.
* Version control and secure secret management are essential.
* Configuration management improves repeatability, security, and operational reliability.

# 🗁 Practice Exercises

1. Explain configuration management and its importance in DevOps.
2. Describe the difference between desired-state and imperative configuration.
3. Compare agent-based and agentless configuration management.
4. Explain the roles of Ansible, Puppet, Chef, and Salt.
5. Create an Ansible playbook that installs and starts Nginx.
6. Configure three Linux servers using a single Ansible inventory.
7. Explain configuration drift and describe how to detect it.
8. Demonstrate idempotency using an Ansible task.
9. Compare Infrastructure as Code and configuration management.
10. Create separate configuration variables for development and production.
11. Explain how Ansible Vault protects sensitive configuration data.
12. Design a configuration management workflow for a production web application.

# 🗁 Further Learning

The next topic covers DevOps best practices, including collaboration, continuous delivery, automation standards, reliability, security, and continuous improvement.

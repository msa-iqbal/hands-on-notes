# Automation

Automation is one of the fundamental practices of DevOps. It uses scripts, tools, and automated workflows to execute repetitive tasks with minimal manual intervention.

In software development and IT operations, many activities require repeated execution, including building applications, running tests, provisioning infrastructure, configuring servers, deploying releases, and monitoring services.

Performing these tasks manually can introduce human errors, inconsistent results, and unnecessary delays.

DevOps automation makes these processes repeatable, predictable, and easier to maintain.

# 🗁 What Is Automation?

Automation is the process of using software or predefined instructions to perform tasks that would otherwise require manual execution.

For example, instead of manually installing dependencies, building an application, and running tests, a developer can execute a single command:

```bash
npm ci && npm run build && npm test
```

A CI/CD pipeline can execute the same operations automatically whenever code changes are pushed to a repository.

# 🗁 Why Automation Is Important in DevOps

Automation helps engineering teams improve software delivery and infrastructure management.

### 🖆 Reduced Manual Work

Repetitive tasks can be executed automatically, allowing engineers to focus on development, architecture, and problem-solving.

### 🖆 Consistency

Automated processes execute predefined instructions consistently, reducing differences between environments and deployments.

### 🖆 Faster Delivery

Automated builds, testing, and deployment reduce the time required to deliver software changes.

### 🖆 Fewer Human Errors

Automation reduces mistakes caused by manually repeating complex procedures.

### 🖆 Scalability

Automated workflows can manage larger infrastructure environments without requiring a proportional increase in manual effort.

### 🖆 Repeatability

Scripts and automation definitions can be version-controlled, reviewed, tested, and executed whenever needed.

### 🖆 Improved Reliability

Automated validation, health checks, and recovery procedures help teams identify and handle failures.

# 🗁 Areas of DevOps Automation

Automation can be applied throughout the software delivery lifecycle.

| Area | Automation Activities | Example Tools |
|---|---|---|
| Development | Code formatting, linting, testing | ESLint, Prettier |
| Version Control | Validation on commits and pull requests | Git hooks, GitHub Actions |
| Build | Compilation and packaging | npm, Maven, Gradle |
| Testing | Unit, integration, and end-to-end tests | Jest, Playwright |
| Containerization | Building container images | Docker |
| Infrastructure | Creating servers, networks, and storage | Terraform |
| Configuration | Installing and configuring software | Ansible |
| Deployment | Releasing applications | GitHub Actions, Jenkins |
| Monitoring | Collecting metrics and generating alerts | Prometheus, Grafana |
| Logging | Collecting and forwarding logs | Fluent Bit, Logstash |
| Security | Dependency and image scanning | Trivy, Dependabot |

# 🗁 Types of Automation

### 🖆 Script Automation

Script automation uses programming languages or command-line scripts to execute predefined operations.

Common scripting languages include:

* Bash.
* Python.
* PowerShell.
* JavaScript.

Example Bash script:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Starting application deployment"

npm ci
npm run build
npm test

echo "Application validation completed"
```

The `set -euo pipefail` instruction helps the script fail when commands fail, unset variables are referenced, or pipeline commands return errors.

### 🖆 Build Automation

Build automation executes the operations required to transform source code into deployable artifacts.

Common activities:

* Installing dependencies.
* Compiling source code.
* Generating production assets.
* Running build-time checks.
* Packaging applications.
* Creating container images.

Example:

```bash
npm ci
npm run build
```

### 🖆 Testing Automation

Testing automation executes predefined tests to validate application behavior.

Example:

```bash
npm test
```

Testing can include:

* Unit testing.
* Integration testing.
* API testing.
* End-to-end testing.
* Regression testing.
* Security testing.

### 🖆 Infrastructure Automation

Infrastructure automation creates and manages computing resources through scripts and configuration definitions.

Examples:

* Creating cloud virtual machines.
* Configuring virtual networks.
* Provisioning databases.
* Creating storage volumes.
* Configuring load balancers.
* Managing firewall rules.

Terraform and OpenTofu are commonly used for infrastructure provisioning.

### 🖆 Configuration Automation

Configuration automation installs software and maintains consistent system configurations.

Examples:

* Installing Nginx.
* Creating Linux users.
* Configuring SSH.
* Managing system services.
* Applying security settings.
* Deploying application configuration.

Ansible is commonly used for these tasks.

### 🖆 Deployment Automation

Deployment automation releases application artifacts into target environments.

Common activities:

* Pulling container images.
* Updating application instances.
* Applying environment configuration.
* Restarting services.
* Executing database migrations.
* Running deployment health checks.

### 🖆 Monitoring Automation

Monitoring automation continuously observes infrastructure and application behavior.

Examples:

* Collecting CPU and memory metrics.
* Checking service availability.
* Detecting unusual error rates.
* Generating alerts.
* Triggering predefined recovery procedures.

# 🗁 Automation with Shell Scripting

Shell scripting is a practical foundation for DevOps automation.

Linux administrators and DevOps engineers frequently use Bash scripts to automate server operations.

### 🖆 Basic Bash Script

Create a file named `system-info.sh`:

```bash
#!/usr/bin/env bash

echo "System Information"
echo "------------------"

echo "Hostname:"
hostname

echo "Current User:"
whoami

echo "Current Date:"
date

echo "Disk Usage:"
df -h

echo "Memory Usage:"
free -h
```

Make the script executable:

```bash
chmod +x system-info.sh
```

Execute it:

```bash
./system-info.sh
```

### 🖆 Automating Backup Operations

Example script for creating a compressed backup:

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE="/var/www/application"
BACKUP_DIR="/var/backups/application"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"

tar -czf "$BACKUP_DIR/application-$TIMESTAMP.tar.gz" \
  -C "$(dirname "$SOURCE")" \
  "$(basename "$SOURCE")"

echo "Backup completed successfully"
```

This script creates a timestamped archive of the application directory.

For production use, backup automation should also include retention policies, access controls, backup verification, and recovery testing.

# 🗁 Automation with Python

Python is useful for infrastructure scripts, API integrations, monitoring utilities, and operational automation.

### 🖆 Example: Checking Disk Usage

```python
import shutil

path = "/"

total, used, free = shutil.disk_usage(path)

total_gb = total / (1024 ** 3)
used_gb = used / (1024 ** 3)
free_gb = free / (1024 ** 3)

print(f"Total: {total_gb:.2f} GB")
print(f"Used:  {used_gb:.2f} GB")
print(f"Free:  {free_gb:.2f} GB")

usage_percent = (used / total) * 100

if usage_percent >= 80:
    print("WARNING: Disk usage is high")
else:
    print("Disk usage is normal")
```

### 🖆 Example: Calling an HTTP API

```python
import urllib.request

url = "https://example.com/health"

try:
    with urllib.request.urlopen(url, timeout=10) as response:
        print(f"HTTP Status: {response.status}")

        if response.status == 200:
            print("Service is healthy")
except Exception as error:
    print(f"Health check failed: {error}")
```

Python automation is useful when operational tasks require data processing, conditional logic, API communication, or integration with other systems.

# 🗁 Task Scheduling Automation

Task scheduling automatically executes commands or scripts at predefined times or intervals.

### 🖆 Cron

Cron is a time-based job scheduler commonly available on Linux and Unix-like systems.

A cron entry follows this format:

```text
minute hour day-of-month month day-of-week command
```

Example:

```cron
0 2 * * * /usr/local/bin/backup.sh
```

This executes the backup script every day at 2:00 AM according to the system's local time.

Common cron expressions:

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 2 * * *` | Every day at 2:00 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 9 * * 1-5` | Weekdays at 9:00 AM |

Edit the current user's crontab:

```bash
crontab -e
```

List scheduled jobs:

```bash
crontab -l
```

### 🖆 Systemd Timers

Systemd timers provide another method for scheduling tasks on Linux systems.

They integrate with systemd services and support calendar-based and monotonic scheduling.

They are useful when tasks require systemd service management, logging, dependencies, or execution controls.

# 🗁 CI/CD Automation

CI/CD automation connects source code changes with automated validation and software delivery.

A pipeline can execute multiple stages without requiring engineers to manually perform each step.

### 🖆 CI/CD Workflow

```mermaid id="1qk7mx"
flowchart TD
    A["Developer Pushes Code"] --> B["Source Control Event"]
    B --> C["Install Dependencies"]
    C --> D["Code Quality Checks"]
    D --> E["Build Application"]
    E --> F["Run Automated Tests"]
    F --> G{"Validation Passed?"}
    G -->|No| H["Report Failure"]
    G -->|Yes| I["Create Artifact"]
    I --> J["Publish Artifact"]
    J --> K["Deploy Application"]
    K --> L["Run Health Checks"]
```

### 🖆 Example GitHub Actions Workflow

Create the following file:

`.github/workflows/ci.yml`

```yaml
name: Application CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run linting
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

This workflow automatically validates application changes whenever a push or pull request targets the `main` branch.

# 🗁 Infrastructure Automation

Infrastructure automation manages resources using machine-readable configuration and repeatable execution workflows.

### 🖆 Terraform Example

Terraform can define infrastructure resources declaratively.

Example configuration:

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "local_file" "infrastructure_note" {
  filename = "${path.module}/infrastructure.txt"
  content  = "Infrastructure managed by Terraform"
}
```

Initialize the working directory:

```bash
terraform init
```

Preview the changes:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

This example uses the local provider to create a file rather than provisioning a cloud server.

### 🖆 Benefits

* Infrastructure definitions are version-controlled.
* Resource creation becomes repeatable.
* Configuration changes can be reviewed.
* Infrastructure can be recreated when necessary.
* Manual provisioning effort is reduced.

# 🗁 Configuration Automation

Configuration automation ensures that servers and services maintain the desired configuration.

Ansible is a popular tool for automating configuration management.

### 🖆 Example Ansible Playbook

The following playbook installs and starts Nginx on Debian-based systems.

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
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Execute the playbook:

```bash
ansible-playbook -i inventory.ini nginx.yml
```

Ansible can manage multiple servers using a common configuration definition.

# 🗁 Infrastructure Automation vs Configuration Automation

These two practices are related but have different responsibilities.

| Area | Infrastructure Automation | Configuration Automation |
|---|---|---|
| Primary Purpose | Creates and manages infrastructure resources | Configures existing systems |
| Typical Tasks | Creating servers, networks, and storage | Installing packages and configuring services |
| Common Tools | Terraform, OpenTofu, Pulumi | Ansible, Puppet, Chef |
| Main Focus | Infrastructure lifecycle | Desired system configuration |

A common workflow uses Terraform to provision infrastructure and Ansible to configure the resulting servers.

```mermaid id="x8x6r5"
flowchart TD
    A["Infrastructure Requirements"] --> B["Terraform"]
    B --> C["Provision Servers and Networks"]
    C --> D["Ansible"]
    D --> E["Install and Configure Software"]
    E --> F["Deploy Application"]
    F --> G["Monitor Infrastructure"]
```

# 🗁 Event-Driven Automation

Event-driven automation executes predefined actions when specific events occur.

Examples:

* A Git push triggers a CI pipeline.
* A pull request triggers automated tests.
* A new container image triggers a deployment workflow.
* A monitoring alert triggers an incident notification.
* A cloud resource event triggers an automation function.

### 🖆 Event-Driven Workflow

```mermaid id="kg9d5b"
flowchart TD
    A["Event Occurs"] --> B["Event Detection"]
    B --> C["Evaluate Conditions"]
    C --> D{"Condition Matches?"}
    D -->|No| E["Ignore Event"]
    D -->|Yes| F["Execute Automation"]
    F --> G["Record Result"]
    G --> H["Notify or Continue Workflow"]
```

Event-driven automation is especially useful for distributed systems and cloud-native infrastructure.

# 🗁 Automation Orchestration

Automation orchestration coordinates multiple automated tasks and systems into a complete workflow.

For example, deploying a web application may require:

1. Provisioning infrastructure.
2. Configuring servers.
3. Building a container image.
4. Publishing the image.
5. Deploying application containers.
6. Updating traffic routing.
7. Running health checks.
8. Sending deployment notifications.

Orchestration ensures that tasks execute in the correct order and that dependencies and failures are handled appropriately.

### 🖆 Automation vs Orchestration

| Automation | Orchestration |
|---|---|
| Executes an individual task or process automatically. | Coordinates multiple automated tasks and processes. |
| Focuses on reducing manual execution. | Focuses on managing dependencies and workflows. |
| Example: Install Nginx. | Example: Provision a server, install Nginx, configure TLS, and deploy an application. |

Orchestration is built on automation, but it manages a broader workflow.

# 🗁 Idempotency in Automation

Idempotency is the property of an operation where executing it multiple times produces the same intended final state as executing it once.

This is an important principle in infrastructure and configuration automation.

### 🖆 Non-Idempotent Example

```bash
echo "server configuration" >> config.txt
```

Executing this command repeatedly appends the same content multiple times.

### 🖆 Idempotent Example

```bash
cat > config.txt <<'EOF'
server configuration
EOF
```

Executing this command repeatedly produces the same file content.

Configuration management tools such as Ansible use declarative tasks and desired-state checks to make operations more predictable.

Idempotency does not mean every command has no side effects. It means the intended managed state remains consistent across repeated executions.

# 🗁 Error Handling and Failure Management

Automation should handle failures explicitly.

A poorly designed script may continue executing after an important operation fails, producing incomplete or inconsistent results.

### 🖆 Important Practices

* Validate required inputs.
* Check command exit codes.
* Use timeouts for network operations.
* Log important operations.
* Handle expected exceptions.
* Avoid exposing secrets in logs.
* Clean up temporary resources.
* Make retry behavior explicit.
* Stop dependent tasks when prerequisites fail.

### 🖆 Example Bash Error Handling

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

cleanup() {
    echo "Performing cleanup"
}

trap cleanup EXIT

echo "Starting deployment"

if ! docker pull nginx:stable; then
    echo "Failed to pull container image"
    exit 1
fi

echo "Image pulled successfully"
```

The script exits when an unhandled command fails and executes the cleanup function when the script terminates.

# 🗁 Automation Security

Automation often interacts with infrastructure, repositories, deployment environments, and sensitive credentials.

It must therefore be designed with security in mind.

### 🖆 Security Best Practices

* Follow least-privilege access.
* Store credentials in dedicated secret stores.
* Avoid hardcoding passwords and tokens.
* Protect CI/CD secrets.
* Validate external inputs.
* Review scripts before execution.
* Restrict production deployment permissions.
* Pin or verify third-party automation dependencies.
* Maintain audit logs.
* Protect automation runners and execution environments.
* Avoid printing sensitive values in logs.

# 🗁 Automation Testing

Automation code should be tested just like application code.

Testing helps identify errors before scripts or workflows affect production systems.

### 🖆 Common Testing Approaches

| Testing Type | Purpose |
|---|---|
| Syntax Validation | Checks whether scripts and configuration files are valid. |
| Unit Testing | Tests individual automation functions. |
| Integration Testing | Tests interactions with external systems. |
| Dry Run | Previews intended changes without applying them when supported. |
| Idempotency Testing | Verifies repeated execution maintains the desired state. |
| Failure Testing | Checks behavior when commands or dependencies fail. |

Examples:

Validate Bash syntax:

```bash
bash -n deploy.sh
```

Run a ShellCheck analysis:

```bash
shellcheck deploy.sh
```

Validate an Ansible playbook:

```bash
ansible-playbook --syntax-check nginx.yml
```

Preview Terraform changes:

```bash
terraform plan
```

# 🗁 Common Automation Challenges

| Challenge | Description | Solution |
|---|---|---|
| Script Complexity | Large scripts become difficult to maintain. | Use modular functions and reusable components. |
| Configuration Drift | Systems become inconsistent. | Use configuration management. |
| Secret Exposure | Credentials appear in scripts or logs. | Use secure secret storage. |
| Unhandled Failures | Workflows continue after critical errors. | Implement error handling and validation. |
| Dependency Problems | Automation relies on unavailable or incompatible tools. | Pin and manage dependencies. |
| Insufficient Testing | Defects affect production systems. | Test automation before deployment. |
| Excessive Permissions | Automation has unnecessary access. | Apply least-privilege permissions. |
| Poor Observability | Execution failures are difficult to investigate. | Add structured logging and notifications. |

# 🗁 Practical Example: Automating Application Deployment

Consider a Node.js application that is deployed using Docker.

The deployment workflow includes:

1. Developer pushes code to GitHub.
2. GitHub Actions starts a workflow.
3. Dependencies are installed.
4. Automated tests execute.
5. A Docker image is built.
6. The image is pushed to a container registry.
7. The deployment server pulls the image.
8. The application container is updated.
9. A health check verifies the deployment.
10. The pipeline reports the result.

```mermaid id="4knvqb"
flowchart TD
    A["Git Push"] --> B["GitHub Actions"]
    B --> C["Install Dependencies"]
    C --> D["Run Tests"]
    D --> E{"Tests Passed?"}
    E -->|No| F["Stop and Report Failure"]
    E -->|Yes| G["Build Docker Image"]
    G --> H["Push to Registry"]
    H --> I["Deployment Automation"]
    I --> J["Update Application Container"]
    J --> K["Health Check"]
    K --> L{"Healthy?"}
    L -->|Yes| M["Deployment Successful"]
    L -->|No| N["Recovery or Rollback"]
```

### 🖆 Example Deployment Script

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

IMAGE="myapp:1.0.0"
CONTAINER="myapp"
PORT="3000"

echo "Pulling application image"

docker pull "$IMAGE"

echo "Replacing application container"

docker rm -f "$CONTAINER" 2>/dev/null || true

docker run -d \
    --name "$CONTAINER" \
    --restart unless-stopped \
    -p "$PORT:3000" \
    "$IMAGE"

echo "Waiting for application startup"

sleep 5

if ! docker inspect \
    --format='{{.State.Running}}' \
    "$CONTAINER" | grep -q true; then
    echo "Application container failed to start"
    exit 1
fi

echo "Deployment completed"
```

This example illustrates basic deployment automation. A production implementation should also use immutable image tags or digests, secure configuration, readiness checks, controlled traffic switching, and a tested rollback mechanism.

# 🗁 Automation Best Practices

* Automate repetitive and well-defined tasks first.
* Keep scripts small, modular, and reusable.
* Store automation code in version control.
* Use consistent naming conventions.
* Validate inputs and configuration.
* Implement error handling.
* Make operations idempotent where possible.
* Test scripts in non-production environments.
* Protect credentials and execution permissions.
* Log important actions and outcomes.
* Use automation orchestration for complex workflows.
* Document execution requirements and recovery procedures.
* Review and maintain automation regularly.

# 🗁 Key Takeaways

* Automation reduces manual work and improves operational consistency.
* DevOps automation covers development, testing, infrastructure, deployment, and monitoring.
* Bash and Python are useful scripting languages for operational tasks.
* Terraform automates infrastructure provisioning.
* Ansible automates system configuration.
* CI/CD platforms automate software delivery.
* Orchestration coordinates multiple automated tasks.
* Idempotency makes repeated operations predictable.
* Error handling, testing, and security are essential parts of reliable automation.

# 🗁 Practice Exercises

1. Explain why automation is important in DevOps.
2. Identify ten manual activities that could be automated in a software project.
3. Write a Bash script that displays CPU, memory, and disk usage.
4. Create a backup script that generates timestamped archives.
5. Schedule a daily backup using cron.
6. Write a Python script that checks whether an HTTP endpoint is available.
7. Create a GitHub Actions workflow that installs dependencies and runs application tests.
8. Explain the differences between Terraform and Ansible.
9. Describe the difference between automation and orchestration.
10. Explain idempotency and demonstrate it with two shell commands.
11. Add error handling and logging to a deployment script.
12. Design an automated deployment workflow with health checks and recovery procedures.

# 🗁 Further Learning

The next topic explores configuration management, including desired-state configuration, configuration drift, infrastructure consistency, and tools used to manage system configurations.

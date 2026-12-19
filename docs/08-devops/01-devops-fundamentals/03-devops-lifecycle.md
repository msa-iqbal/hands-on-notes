# DevOps Lifecycle

The DevOps lifecycle is a continuous process that integrates software development, delivery, deployment, operations, and monitoring.

It describes how engineering teams plan, develop, build, test, release, deploy, operate, and continuously improve software systems.

Unlike traditional software delivery approaches that treat development and operations as separate phases, DevOps encourages continuous collaboration and feedback throughout the entire lifecycle.

The lifecycle is not a strictly linear process. Information from production monitoring, user feedback, and operational incidents continuously influences future planning and development.

# 🗁 DevOps Lifecycle Overview

The commonly used DevOps lifecycle consists of the following stages:

1. Plan
2. Code
3. Build
4. Test
5. Release
6. Deploy
7. Operate
8. Monitor

These stages form a continuous cycle.

```mermaid
flowchart TD
    A["Plan"] --> B["Code"]
    B --> C["Build"]
    C --> D["Test"]
    D --> E["Release"]
    E --> F["Deploy"]
    F --> G["Operate"]
    G --> H["Monitor"]
    H --> I["Feedback"]
    I --> A
```

Each stage has specific objectives, activities, tools, and responsibilities.

# 🗁 Planning

Planning defines what needs to be developed, why it is needed, and how the work will be delivered.

Development and operations teams collaborate to understand business requirements, technical constraints, infrastructure needs, and operational expectations.

### 🖆 Common Activities

* Collecting business requirements.
* Defining application features.
* Creating development tasks.
* Estimating implementation effort.
* Prioritizing work.
* Identifying technical dependencies.
* Planning infrastructure requirements.
* Defining reliability and security requirements.

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| Jira | Project and issue management |
| GitHub Projects | Task and project planning |
| GitLab Issues | Issue tracking |
| Trello | Workflow organization |
| Confluence | Technical documentation |

### 🖆 Example

A team plans a new authentication feature for a web application.

The team identifies:

* Login and registration functionality.
* Password hashing requirements.
* Database schema changes.
* API endpoints.
* Automated testing requirements.
* Deployment dependencies.
* Monitoring and security requirements.

The work is divided into manageable tasks and added to the development backlog.

# 🗁 Coding

Coding is the stage where developers implement application functionality.

Developers write source code, create features, fix defects, and maintain existing functionality.

Source control systems manage code changes and enable collaboration.

### 🖆 Common Activities

* Writing application code.
* Creating new features.
* Fixing bugs.
* Reviewing code.
* Managing branches.
* Committing changes.
* Merging pull requests.
* Maintaining automated tests.
* Following coding standards.

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Repository hosting and collaboration |
| GitLab | Source code management |
| Visual Studio Code | Code editing |
| ESLint | JavaScript and TypeScript linting |
| Prettier | Code formatting |

### 🖆 Example Git Workflow

```bash
git checkout -b feature/user-authentication

git add .

git commit -m "Add user authentication"

git push origin feature/user-authentication
```

The developer opens a pull request so the changes can be reviewed before merging into the main branch.

# 🗁 Building

The build stage transforms source code into an executable or deployable application artifact.

Depending on the application, building may involve compiling code, installing dependencies, generating static assets, and packaging application components.

### 🖆 Common Activities

* Installing dependencies.
* Compiling source code.
* Generating production assets.
* Running build-time checks.
* Packaging applications.
* Building container images.
* Assigning version identifiers.

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| npm | JavaScript package management and scripts |
| Maven | Java project building |
| Gradle | Build automation |
| Webpack | Module bundling |
| Vite | Frontend development and production builds |
| Docker | Container image building |

### 🖆 Example

Building a Node.js frontend application:

```bash
npm ci
npm run build
```

For a Docker-based application:

```bash
docker build -t myapp:1.0.0 .
```

The resulting build artifact can be stored in an artifact repository or container registry.

# 🗁 Testing

Testing validates application behavior and verifies that changes meet the required quality standards.

Automated testing is commonly integrated into CI pipelines so defects can be detected before a release reaches production.

### 🖆 Types of Testing

| Testing Type | Purpose |
|---|---|
| Unit Testing | Tests individual functions or components |
| Integration Testing | Tests interactions between components |
| API Testing | Validates API behavior and responses |
| End-to-End Testing | Tests complete application workflows |
| Regression Testing | Checks that existing functionality still works |
| Performance Testing | Measures application performance |
| Security Testing | Identifies security weaknesses |
| Acceptance Testing | Verifies business requirements |

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| Jest | JavaScript testing |
| Vitest | JavaScript and TypeScript testing |
| JUnit | Java testing |
| Playwright | Browser automation and end-to-end testing |
| Cypress | Web application testing |
| Postman | API testing |
| OWASP ZAP | Web application security testing |

### 🖆 Example

Running application tests:

```bash
npm test
```

A pipeline should prevent failed validation stages from progressing to release unless an explicitly approved exception process exists.

# 🗁 Releasing

The release stage prepares a validated application version for deployment.

It ensures that the correct artifact, configuration, and release information are available for delivery.

### 🖆 Common Activities

* Selecting a validated build.
* Assigning release versions.
* Creating release notes.
* Verifying dependencies.
* Reviewing deployment requirements.
* Performing security checks.
* Obtaining required approvals.
* Preparing rollback procedures.

### 🖆 Versioning

Semantic Versioning is commonly used to identify application releases.

The format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

* MAJOR: Introduces incompatible changes.
* MINOR: Adds functionality in a backward-compatible manner.
* PATCH: Includes backward-compatible bug fixes.

### 🖆 Common Tools

* GitHub Releases.
* GitLab Releases.
* Container registries.
* Artifact repositories.
* CI/CD platforms.

# 🗁 Deploying

Deployment makes a validated application version available in a target environment.

It can be performed manually or through an automated deployment pipeline.

### 🖆 Common Activities

* Preparing deployment infrastructure.
* Supplying environment configuration.
* Injecting required secrets.
* Applying database migrations.
* Deploying application artifacts.
* Updating containers or services.
* Performing deployment health checks.
* Verifying application functionality.

### 🖆 Deployment Strategies

| Strategy | Description |
|---|---|
| Recreate | Stops the old version before starting the new version. |
| Rolling Deployment | Gradually replaces existing application instances. |
| Blue-Green Deployment | Maintains two environments and switches traffic between them. |
| Canary Deployment | Releases a new version to a small portion of traffic first. |
| Shadow Deployment | Sends a copy of production traffic to a new version without serving its responses to users. |

### 🖆 Common Tools

* Docker.
* Kubernetes.
* Ansible.
* Terraform.
* GitHub Actions.
* Jenkins.
* Nginx.

# 🗁 Operating

The operate stage focuses on running and maintaining applications and infrastructure in production.

The objective is to keep services available, secure, performant, and reliable.

### 🖆 Common Activities

* Managing servers and containers.
* Maintaining application services.
* Managing databases.
* Scaling infrastructure.
* Applying security updates.
* Managing backups.
* Handling incidents.
* Maintaining network connectivity.
* Managing service availability.
* Performing recovery operations.

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| Linux | Server administration |
| Docker | Container management |
| Kubernetes | Container orchestration |
| Ansible | Configuration automation |
| Terraform | Infrastructure provisioning |
| Nginx | Web serving and traffic management |
| SSH | Remote administration |

### 🖆 Example

Checking the status of a Linux service:

```bash
sudo systemctl status nginx
```

Restarting the service:

```bash
sudo systemctl restart nginx
```

Checking running Docker containers:

```bash
docker ps
```

# 🗁 Monitoring

Monitoring collects and analyzes information about application and infrastructure behavior.

It helps teams understand system health, identify abnormal conditions, detect failures, and measure operational performance.

### 🖆 Common Activities

* Collecting system metrics.
* Monitoring application performance.
* Collecting application logs.
* Tracking distributed requests.
* Monitoring service availability.
* Configuring alerts.
* Investigating production incidents.
* Analyzing capacity and resource utilization.

### 🖆 Common Metrics

| Metric | Description |
|---|---|
| CPU Usage | Processor utilization |
| Memory Usage | Application and system memory consumption |
| Disk Usage | Storage capacity utilization |
| Network Traffic | Incoming and outgoing network activity |
| Response Time | Time required to respond to requests |
| Error Rate | Frequency of failed requests |
| Request Throughput | Number of requests processed over time |
| Availability | Proportion of time a service is operational |

### 🖆 Common Tools

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and alerting |
| Grafana | Dashboards and visualization |
| Loki | Log aggregation |
| Elasticsearch | Search and analysis of logs |
| Fluent Bit | Log collection and forwarding |
| Jaeger | Distributed tracing |
| OpenTelemetry | Instrumentation and telemetry collection |

# 🗁 Feedback and Continuous Improvement

Feedback connects production operations with future planning and development.

Monitoring data, user reports, deployment results, and incident investigations provide information that helps teams improve applications and infrastructure.

### 🖆 Sources of Feedback

* User reviews and support requests.
* Production error reports.
* Performance measurements.
* Security findings.
* Incident reports.
* Deployment outcomes.
* Monitoring alerts.
* Operational team observations.

### 🖆 Continuous Improvement Process

```mermaid
flowchart TD
    A["Collect Feedback"] --> B["Analyze Results"]
    B --> C["Identify Problems"]
    C --> D["Prioritize Improvements"]
    D --> E["Implement Changes"]
    E --> F["Test Changes"]
    F --> G["Deploy Improvements"]
    G --> H["Monitor Results"]
    H --> A
```

Continuous improvement helps organizations reduce recurring failures and improve delivery efficiency over time.

# 🗁 DevOps Lifecycle and CI/CD

The DevOps lifecycle and CI/CD are closely related, but they are not identical.

**DevOps lifecycle** covers the broader activities involved in developing, delivering, operating, and improving software.

**Continuous Integration** focuses on integrating and validating code changes frequently.

**Continuous Delivery** keeps validated software ready for release.

**Continuous Deployment** automatically releases validated changes to production.

CI/CD primarily automates parts of the software delivery lifecycle, while DevOps also includes organizational culture, infrastructure operations, monitoring, security, and feedback.

# 🗁 DevOps Lifecycle Automation

Automation connects different lifecycle stages and reduces manual intervention.

A CI/CD pipeline can automatically:

1. Detect source code changes.
2. Install application dependencies.
3. Execute code quality checks.
4. Build the application.
5. Run automated tests.
6. Create deployment artifacts.
7. Publish artifacts to a registry.
8. Deploy to a target environment.
9. Execute health checks.
10. Report deployment results.

### 🖆 Example GitHub Actions Workflow

The following example demonstrates a basic CI workflow for a Node.js application.

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build-and-test:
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

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

This workflow validates code changes whenever a push or pull request targets the `main` branch.

# 🗁 DevOps Lifecycle Best Practices

* Automate repetitive development and operational tasks.
* Maintain source code in version control.
* Integrate code changes frequently.
* Run automated tests throughout development.
* Use reproducible build processes.
* Store and version deployment artifacts.
* Keep environments consistent.
* Manage infrastructure through code.
* Protect credentials and sensitive configuration.
* Monitor applications and infrastructure continuously.
* Use deployment strategies appropriate to application risk.
* Maintain rollback and disaster recovery procedures.
* Encourage collaboration and shared ownership.
* Review incidents and continuously improve processes.

# 🗁 Common Challenges

| Challenge | Description | Improvement |
|---|---|---|
| Siloed Teams | Development and operations work independently. | Encourage shared ownership and collaboration. |
| Manual Processes | Repetitive tasks increase delivery time and errors. | Introduce automation. |
| Weak Testing | Defects reach later delivery stages. | Improve automated test coverage. |
| Configuration Drift | Environments become inconsistent. | Use configuration management and infrastructure as code. |
| Poor Monitoring | Failures remain undetected. | Implement metrics, logs, traces, and alerts. |
| Deployment Risk | Releases introduce service interruptions. | Adopt appropriate deployment strategies. |
| Security Gaps | Security checks happen too late. | Integrate security throughout the lifecycle. |
| Lack of Feedback | Teams repeat operational mistakes. | Review incidents and operational data. |

# 🗁 Key Takeaways

* The DevOps lifecycle connects planning, coding, building, testing, releasing, deploying, operating, and monitoring.
* Each stage contributes to reliable software delivery.
* CI/CD automates important parts of the lifecycle.
* Monitoring and feedback create a continuous improvement loop.
* Automation improves repeatability and reduces manual errors.
* Security and reliability should be considered throughout the lifecycle.
* DevOps is a continuous engineering and organizational practice rather than a one-time implementation.

# 🗁 Practice Exercises

1. Draw the complete DevOps lifecycle using Mermaid.
2. Explain the purpose of each lifecycle stage.
3. Identify suitable tools for planning, coding, building, testing, releasing, deploying, operating, and monitoring.
4. Explain the difference between Continuous Integration and Continuous Deployment.
5. Create a basic CI pipeline for a Node.js application.
6. Describe how production monitoring contributes to future development.
7. Identify five activities that can be automated in a DevOps lifecycle.
8. Compare rolling, blue-green, and canary deployment strategies.
9. Explain how incident reviews support continuous improvement.
10. Design a complete software delivery lifecycle for a small web application.

# 🗁 Further Learning

The next topic explores infrastructure, including servers, networking, storage, virtualization, cloud platforms, and the resources required to operate modern software systems.

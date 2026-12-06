# Cloud Computing and Cloud Infrastructure Recipes

Cloud computing provides on-demand access to computing resources such as virtual machines, storage, databases, networking, application platforms, and managed services over the internet.

Instead of purchasing and maintaining all infrastructure locally, organizations can provision cloud resources from providers such as:

* **Amazon Web Services (AWS)**
* **Microsoft Azure**
* **Google Cloud Platform (GCP)**

This section contains practical, step-by-step recipes for deploying applications, configuring cloud infrastructure, managing access, and monitoring cloud resources.

The recipes focus on real-world implementation using cloud consoles, command-line interfaces, infrastructure configuration, and deployment workflows.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand cloud computing concepts and service models.
* Deploy Node.js applications to AWS, Azure, and Google Cloud.
* Configure cloud object storage.
* Provision and connect managed cloud databases.
* Design basic cloud networking.
* Manage cloud identities, roles, and permissions.
* Configure cloud monitoring and operational alerts.
* Apply security, reliability, and cost-management practices.

# 🗁 Cloud Computing Fundamentals

### 🖆 What Is Cloud Computing?

Cloud computing is a model for delivering computing resources over a network.

Resources can be provisioned, configured, scaled, and released as application requirements change.

Common cloud resources include:

| Resource | Purpose | Examples |
|---|---|---|
| Compute | Run applications and workloads | Virtual machines, containers, serverless functions |
| Storage | Store files and application data | Object storage, block storage, file storage |
| Database | Persist structured and unstructured data | Managed PostgreSQL, MySQL, NoSQL |
| Networking | Connect and protect resources | Virtual networks, subnets, gateways |
| Identity | Control access to resources | Users, roles, service accounts |
| Monitoring | Observe infrastructure and applications | Metrics, logs, traces, alerts |

### 🖆 Cloud Service Models

Cloud services are commonly divided into three service models.

| Model | Description | Examples |
|---|---|---|
| IaaS | Infrastructure such as virtual machines, networks, and storage | Amazon EC2, Azure Virtual Machines, Compute Engine |
| PaaS | Managed application platforms that reduce infrastructure management | Azure App Service, Google App Engine, AWS Elastic Beanstalk |
| SaaS | Complete software applications delivered over the internet | Microsoft 365, Google Workspace, Salesforce |

### 🖆 Cloud Deployment Models

| Model | Description |
|---|---|
| Public Cloud | Infrastructure operated by a cloud provider and shared across customers through isolated environments |
| Private Cloud | Cloud infrastructure dedicated to a single organization |
| Hybrid Cloud | Combination of private infrastructure and public cloud services |
| Multi-Cloud | Use of services from multiple cloud providers |

# 🗁 Cloud Architecture

A typical cloud-hosted application contains several infrastructure layers.

```mermaid
flowchart TD
    A[Users] --> B[DNS]
    B --> C[Load Balancer]
    C --> D[Application Compute]
    D --> E[Managed Database]
    D --> F[Object Storage]
    D --> G[External Services]
    H[Identity and Access Management] --> C
    H --> D
    H --> E
    I[Monitoring and Logging] --> C
    I --> D
    I --> E
```

### 🖆 Core Architecture Components

**Compute Layer**

Runs application workloads using virtual machines, containers, application platforms, or serverless functions.

**Networking Layer**

Connects application components through virtual networks, subnets, routing tables, firewalls, and load balancers.

**Storage Layer**

Stores application files, backups, static assets, and persistent data.

**Database Layer**

Provides managed database services for relational and non-relational workloads.

**Security Layer**

Controls identities, permissions, encryption, network access, and secret management.

**Operations Layer**

Provides logging, monitoring, alerting, backup, auditing, and operational visibility.

# 🗁 Cloud Provider Comparison

### 🖆 Amazon Web Services

AWS provides a broad collection of cloud infrastructure and managed services.

Common services:

| Service | Purpose |
|---|---|
| EC2 | Virtual machines |
| S3 | Object storage |
| RDS | Managed relational databases |
| VPC | Virtual networking |
| IAM | Identity and access management |
| CloudWatch | Monitoring and logging |
| Route 53 | DNS and domain services |
| ECS | Container orchestration |
| EKS | Managed Kubernetes |
| Lambda | Serverless computing |

### 🖆 Microsoft Azure

Azure provides cloud infrastructure and application services integrated with Microsoft's ecosystem.

Common services:

| Service | Purpose |
|---|---|
| Azure Virtual Machines | Virtual machines |
| Azure Blob Storage | Object storage |
| Azure SQL Database | Managed relational database |
| Azure Virtual Network | Virtual networking |
| Microsoft Entra ID | Identity management |
| Azure Monitor | Monitoring and logging |
| Azure DNS | DNS hosting |
| Azure Container Apps | Managed container applications |
| Azure Kubernetes Service | Managed Kubernetes |
| Azure Functions | Serverless computing |

### 🖆 Google Cloud Platform

Google Cloud provides infrastructure and managed services for application hosting, data processing, and cloud-native workloads.

Common services:

| Service | Purpose |
|---|---|
| Compute Engine | Virtual machines |
| Cloud Storage | Object storage |
| Cloud SQL | Managed relational databases |
| Virtual Private Cloud | Virtual networking |
| Cloud IAM | Identity and access management |
| Cloud Monitoring | Monitoring and alerting |
| Cloud DNS | DNS hosting |
| Cloud Run | Managed container applications |
| Google Kubernetes Engine | Managed Kubernetes |
| Cloud Functions | Event-driven functions |

# 🗁 Cloud Resource Organization

Cloud resources should be organized according to application boundaries, environments, ownership, and security requirements.

A typical organization may use separate environments:

```mermaid
flowchart TD
    A[Cloud Organization] --> B[Development]
    A --> C[Staging]
    A --> D[Production]
    B --> E[Development Resources]
    C --> F[Staging Resources]
    D --> G[Production Resources]
```

Recommended environment separation:

| Environment | Purpose |
|---|---|
| Development | Feature development and experimentation |
| Staging | Pre-production validation and testing |
| Production | Live application workloads |

Use separate accounts, subscriptions, or projects when appropriate to isolate permissions, billing, and operational boundaries.

# 🗁 Cloud Development Workflow

A typical cloud deployment workflow follows this process:

```mermaid
flowchart TD
    A[Application Source Code] --> B[Build Application]
    B --> C[Run Tests]
    C --> D{Tests Passed?}
    D -->|No| E[Fix Issues]
    E --> B
    D -->|Yes| F[Prepare Cloud Environment]
    F --> G[Configure Identity and Networking]
    G --> H[Provision Infrastructure]
    H --> I[Deploy Application]
    I --> J[Configure DNS and HTTPS]
    J --> K[Verify Application]
    K --> L[Monitor and Maintain]
```

Typical deployment activities:

* Prepare the application and build artifacts.
* Configure cloud credentials and identity permissions.
* Provision compute and networking resources.
* Configure storage and databases.
* Deploy the application.
* Configure domain names and HTTPS.
* Verify application availability.
* Configure monitoring, logging, and alerts.
* Establish backup and recovery procedures.

# 🗁 Cloud Security Fundamentals

Cloud security follows a shared responsibility model.

The cloud provider manages the security of the underlying cloud infrastructure, while customers remain responsible for securing their configurations, identities, applications, and data according to the service model.

Important security practices:

### 🖆 Identity and Access Management

* Apply least-privilege permissions.
* Use roles and service identities for applications.
* Avoid sharing administrator credentials.
* Enable multifactor authentication.
* Review unused identities and permissions.
* Rotate credentials when required.
* Prefer short-lived credentials over long-lived access keys.

### 🖆 Network Security

* Place private application components in private subnets.
* Restrict inbound and outbound traffic.
* Avoid exposing databases directly to the internet.
* Use firewalls and security groups.
* Protect administrative access through controlled channels.
* Separate public-facing and internal services.

### 🖆 Data Protection

* Enable encryption at rest and in transit.
* Protect database credentials and application secrets.
* Restrict storage bucket access.
* Configure backup and retention policies.
* Apply appropriate data classification and retention controls.

### 🖆 Monitoring and Auditing

* Enable cloud audit logging.
* Monitor identity and permission changes.
* Track infrastructure configuration changes.
* Configure alerts for suspicious activity.
* Review security findings regularly.

# 🗁 Cloud Cost Management

Cloud resources can generate costs even when applications are not actively serving users.

Cost management should be part of infrastructure design and ongoing operations.

Recommended practices:

* Select resource sizes based on measured workload requirements.
* Stop or remove unused development resources.
* Configure automatic scaling where appropriate.
* Monitor storage growth and data transfer costs.
* Review managed service pricing and billing dimensions.
* Set budgets and billing alerts.
* Use resource tags or labels for cost allocation.
* Review reserved capacity and savings plans where suitable.

Common cost categories:

| Category | Examples |
|---|---|
| Compute | Virtual machines, containers, serverless execution |
| Storage | Object storage, disks, snapshots, backups |
| Networking | Data transfer, NAT gateways, load balancers |
| Database | Database instances, storage, I/O |
| Monitoring | Log ingestion, metric retention, tracing |
| Support | Provider support plans and additional services |

# 🗁 Infrastructure as Code

Infrastructure as Code (IaC) manages cloud resources through version-controlled configuration files.

Instead of manually creating every resource through a web console, teams define infrastructure declaratively or procedurally.

Common IaC tools:

| Tool | Description |
|---|---|
| Terraform | Multi-provider infrastructure provisioning |
| OpenTofu | Open-source infrastructure as code |
| AWS CloudFormation | AWS-native infrastructure templates |
| Azure Bicep | Azure infrastructure definitions |
| Google Cloud Deployment Manager | Google Cloud infrastructure management |
| Ansible | Configuration management and infrastructure automation |

A typical IaC workflow:

```mermaid
flowchart TD
    A[Write Infrastructure Configuration] --> B[Validate Configuration]
    B --> C[Review Planned Changes]
    C --> D{Approved?}
    D -->|No| E[Revise Configuration]
    E --> B
    D -->|Yes| F[Apply Infrastructure Changes]
    F --> G[Verify Cloud Resources]
    G --> H[Store State and Configuration]
```

Keep infrastructure configuration in version control. Protect state files and secrets, review changes before applying them, and avoid unmanaged changes that cause configuration drift.

# 🗁 Cloud Monitoring and Operations

Cloud monitoring helps maintain application availability, performance, and reliability.

Important monitoring areas:

| Area | Metrics and signals |
|---|---|
| Compute | CPU, memory, disk, instance health |
| Application | Request rate, latency, error rate |
| Database | Connections, query latency, storage, CPU |
| Networking | Throughput, packet loss, connection errors |
| Storage | Capacity, request rate, access errors |
| Security | Authentication failures, permission changes |
| Availability | Health checks, uptime, service status |

Operational practices:

* Configure dashboards for critical resources.
* Define meaningful alert thresholds.
* Monitor application and infrastructure logs.
* Test backup restoration.
* Document incident response procedures.
* Review resource utilization and cloud costs.
* Establish recovery objectives.

# 🗁 Recipes in This Section

This section contains the following practical guides.

### 🖆 AWS

| File | Description |
|---|---|
| `01-deploy-node-app-to-aws.md` | Deploy a Node.js application to AWS |
| `04-setup-cloud-storage.md` | Configure cloud object storage, including AWS storage options |
| `05-setup-cloud-database.md` | Provision and connect a managed cloud database |
| `06-setup-cloud-network.md` | Configure cloud networking |
| `07-setup-cloud-iam.md` | Configure cloud identities and permissions |
| `08-configure-cloud-monitoring.md` | Configure cloud monitoring and alerts |

### 🖆 Microsoft Azure

| File | Description |
|---|---|
| `02-deploy-node-app-to-azure.md` | Deploy a Node.js application to Microsoft Azure |

### 🖆 Google Cloud Platform

| File | Description |
|---|---|
| `03-deploy-node-app-to-gcp.md` | Deploy a Node.js application to Google Cloud |

# 🗁 Recommended Prerequisites

Before following the recipes, prepare:

* A basic understanding of Linux and command-line operations.
* Familiarity with Git and application deployment.
* Basic networking knowledge, including IP addresses, DNS, ports, and firewalls.
* Basic understanding of databases and application configuration.
* A working Node.js development environment.
* A cloud provider account with appropriate permissions.
* A secure way to authenticate cloud CLI tools.

Cloud resources may incur charges. Review pricing, free-tier eligibility, quotas, and resource cleanup requirements before provisioning services.

# 🗁 Best Practices

* Design cloud infrastructure around application requirements.
* Use separate development, staging, and production environments.
* Apply least-privilege access controls.
* Automate infrastructure provisioning.
* Keep secrets out of source code and Git repositories.
* Use managed services when they reduce operational complexity.
* Enable monitoring and logging from the beginning.
* Configure backups and test recovery procedures.
* Use version-controlled deployment workflows.
* Apply resource tags and cost controls.
* Document architecture and operational procedures.
* Review security, reliability, and costs regularly.

# 🗁 Completion Checklist

* [ ] Understand cloud computing service and deployment models.
* [ ] Understand the core services of AWS, Azure, and Google Cloud.
* [ ] Deploy a Node.js application to AWS.
* [ ] Deploy a Node.js application to Azure.
* [ ] Deploy a Node.js application to Google Cloud.
* [ ] Configure cloud object storage.
* [ ] Provision and connect a managed database.
* [ ] Configure cloud networking.
* [ ] Manage identities, roles, and permissions.
* [ ] Configure cloud monitoring and alerts.
* [ ] Apply cloud security best practices.
* [ ] Review cloud costs and resource utilization.
* [ ] Understand infrastructure automation and operational workflows.

Completing these recipes provides practical experience with cloud application deployment and infrastructure management across the major cloud platforms.

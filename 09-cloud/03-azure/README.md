# Microsoft Azure

Microsoft Azure is a cloud computing platform that provides infrastructure, platform, and software services through Microsoft's global data center network.

This section of Hands-on-Notes covers Microsoft Azure from foundational concepts to practical cloud infrastructure management, application deployment, security, networking, monitoring, and troubleshooting.

The objective is to develop a strong understanding of Azure services and the architectural skills required to design, deploy, secure, and operate cloud-based systems.

### 🖆 Learning Objectives

By completing this section, you should be able to:

* Understand Azure's global cloud infrastructure.
* Navigate and manage Azure subscriptions and resources.
* Deploy and configure Azure compute services.
* Work with Azure storage and database services.
* Design virtual networks and cloud networking architectures.
* Build serverless applications.
* Manage identities, permissions, and access.
* Monitor Azure resources and application performance.
* Troubleshoot common Azure infrastructure problems.
* Automate deployments using command-line tools and infrastructure as code.

# 🗁 Azure Curriculum

### 🖆 Basics

Learn the fundamental concepts required to work with Microsoft Azure.

Topics include:

* Azure overview.
* Azure subscriptions.
* Resource groups.
* Azure regions.
* Azure Portal.
* Azure CLI.

### 🖆 Compute

Understand Azure compute services and how to deploy applications and workloads.

Topics include:

* Virtual machines.
* Virtual machine images.
* Disks and networking.
* Virtual machine scale sets.
* App Service.
* Containers.
* Azure Kubernetes Service.

### 🖆 Storage

Learn how Azure stores and manages different types of application data.

Topics include:

* Storage accounts.
* Blob Storage.
* Azure Files.
* Queue Storage.
* Table Storage.
* Storage security.
* Redundancy and lifecycle management.

### 🖆 Database

Explore Azure database services and their application architectures.

Topics include:

* Azure SQL Database.
* Azure SQL Managed Instance.
* Azure Database for PostgreSQL.
* Azure Database for MySQL.
* Azure Cosmos DB.
* Database backup and performance.

### 🖆 Networking

Understand how Azure resources communicate securely across virtual and external networks.

Topics include:

* Virtual Networks.
* Subnets.
* Network Security Groups.
* Public and private IP addresses.
* Azure Load Balancer.
* Application Gateway.
* Azure DNS.
* VPN Gateway.
* ExpressRoute.

### 🖆 Serverless

Learn how to build event-driven applications without managing traditional server infrastructure.

Topics include:

* Azure Functions.
* Function triggers and bindings.
* Durable Functions.
* Logic Apps.
* Event Grid.
* Service Bus.
* Event-driven architecture.

### 🖆 Identity

Understand identity management and security across Azure resources.

Topics include:

* Microsoft Entra ID.
* Users and groups.
* Service principals.
* Managed identities.
* Azure RBAC.
* Conditional Access.
* Multi-factor authentication.
* Key Vault.

### 🖆 Monitoring

Learn how to observe, analyze, and maintain Azure infrastructure and applications.

Topics include:

* Azure Monitor.
* Log Analytics.
* Application Insights.
* Metrics and logs.
* Alerts.
* Diagnostic settings.
* Activity logs.
* Monitoring dashboards.

### 🖆 Troubleshooting

Develop practical troubleshooting skills for common Azure infrastructure and application problems.

Topics include:

* Virtual machine troubleshooting.
* Storage troubleshooting.
* Networking troubleshooting.
* Database troubleshooting.
* Identity and access troubleshooting.
* Monitoring and diagnostics.

# 🗁 Recommended Learning Approach

### 🖆 Conceptual Learning

Start by understanding each Azure service, its purpose, architecture, capabilities, and limitations.

Focus on understanding why a service exists and when it should be used rather than memorizing product names.

### 🖆 Practical Implementation

Use Azure Portal, Azure CLI, and PowerShell to deploy and manage resources.

Practice with small environments before attempting production-style architectures.

### 🖆 Architecture and Design

Study how Azure services work together.

Pay particular attention to:

* Scalability.
* High availability.
* Fault tolerance.
* Security.
* Cost optimization.
* Disaster recovery.
* Operational maintainability.

### 🖆 Automation

Learn to automate repeatable infrastructure deployments.

Useful technologies include:

* Azure CLI.
* Azure PowerShell.
* ARM templates.
* Bicep.
* Terraform.
* CI/CD pipelines.

# 🗁 Azure Architecture Overview

The following diagram illustrates a simplified cloud application architecture using Azure services.

```mermaid
flowchart TD
    U["Application Users"] --> DNS["Azure DNS"]
    DNS --> GW["Application Gateway"]

    GW --> APP["Azure App Service"]

    APP --> ID["Microsoft Entra ID"]
    APP --> DB["Azure Database"]
    APP --> STORAGE["Azure Storage"]

    APP --> MON["Azure Monitor"]
    DB --> MON
    STORAGE --> MON

    ADMIN["Cloud Administrator"] --> PORTAL["Azure Portal / CLI"]
    PORTAL --> ARM["Azure Resource Manager"]

    ARM --> APP
    ARM --> DB
    ARM --> STORAGE
```

This architecture is illustrative. Actual implementations depend on application requirements, security boundaries, networking, and availability objectives.

# 🗁 Practical Learning Environment

### 🖆 Required Tools

The following tools are useful throughout this curriculum:

| Tool | Purpose |
|---|---|
| Azure Account | Access Azure services |
| Azure Portal | Graphical resource management |
| Azure CLI | Command-line administration |
| Azure PowerShell | PowerShell-based automation |
| Visual Studio Code | Editing configuration and code |
| Git | Version control |
| Bicep | Azure infrastructure as code |
| Terraform | Multi-cloud infrastructure as code |

### 🖆 Official Learning Resources

* [Microsoft Azure Documentation](https://learn.microsoft.com/azure/)
* [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
* [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
* [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
* [Azure Free Account](https://azure.microsoft.com/free/)
* [Azure CLI Documentation](https://learn.microsoft.com/cli/azure/)

# 🗁 Completion Goals

After completing this curriculum, you should be able to:

* Explain Azure's infrastructure and resource hierarchy.
* Provision and manage Azure resources.
* Deploy virtual machines and cloud applications.
* Configure storage and databases.
* Build secure cloud networking architectures.
* Develop serverless applications.
* Implement identity and access controls.
* Monitor and troubleshoot cloud environments.
* Automate infrastructure provisioning.
* Apply cloud architecture and operational best practices.

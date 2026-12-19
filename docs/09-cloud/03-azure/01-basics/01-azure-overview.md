# Microsoft Azure Overview

Microsoft Azure is a cloud computing platform developed by Microsoft. It provides infrastructure, platform, and software services through globally distributed data centers.

Azure enables organizations and developers to build, deploy, manage, and scale applications without maintaining all the underlying physical infrastructure.

This document introduces Azure's architecture, core services, deployment models, resource management, and practical concepts required before working with individual Azure services.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain what Microsoft Azure is and how cloud computing works.
* Understand Azure's global infrastructure.
* Distinguish Azure regions, availability zones, and resource groups.
* Identify major Azure service categories.
* Understand Azure resource management and subscriptions.
* Explain Azure's shared responsibility model.
* Navigate the Azure Portal, Azure CLI, and Azure PowerShell.
* Understand common Azure deployment and management workflows.

# 🗁 Introduction to Microsoft Azure

### 🖆 What Is Microsoft Azure?

Microsoft Azure is a public cloud computing platform that provides on-demand access to computing, storage, networking, databases, analytics, artificial intelligence, security, and application-hosting services.

Instead of purchasing and maintaining physical servers, organizations can provision cloud resources through Azure and pay according to their selected pricing model.

Common Azure use cases include:

* Hosting websites and web applications.
* Running virtual machines and containerized workloads.
* Building serverless applications.
* Managing relational and NoSQL databases.
* Storing files, backups, and application assets.
* Deploying enterprise applications.
* Building AI-powered applications.
* Implementing disaster recovery solutions.
* Managing hybrid cloud infrastructure.

### 🖆 How Azure Works

Azure operates through Microsoft's global infrastructure.

Customers request resources through management interfaces such as the Azure Portal, Azure CLI, PowerShell, SDKs, and infrastructure-as-code tools.

Azure's management platform processes these requests and provisions the required resources.

```mermaid
flowchart TD
    A["Developer or Organization"] --> B["Azure Management Interfaces"]
    B --> C["Azure Resource Manager"]
    C --> D["Azure Control Plane"]
    D --> E["Azure Global Infrastructure"]

    E --> F["Compute Resources"]
    E --> G["Storage Resources"]
    E --> H["Networking Resources"]
    E --> I["Database Resources"]

    F --> J["Applications and Workloads"]
    G --> J
    H --> J
    I --> J
```

### 🖆 Azure Service Categories

Azure provides services across several major categories.

| Category | Purpose | Examples |
|---|---|---|
| Compute | Run applications and workloads | Virtual Machines, App Service |
| Storage | Store files and application data | Blob Storage, Azure Files |
| Networking | Connect and secure resources | Virtual Network, Load Balancer |
| Databases | Manage structured and unstructured data | Azure SQL Database, Cosmos DB |
| Containers | Run containerized applications | Azure Kubernetes Service, Container Apps |
| Serverless | Execute code without managing servers | Azure Functions |
| Identity | Manage users and authentication | Microsoft Entra ID |
| Monitoring | Observe infrastructure and applications | Azure Monitor |
| Security | Protect cloud resources | Microsoft Defender for Cloud |
| AI and Machine Learning | Build intelligent applications | Azure AI services, Azure Machine Learning |

# 🗁 Azure Global Infrastructure

Azure infrastructure is distributed across geographical locations to provide availability, performance, resilience, and compliance options.

Understanding this infrastructure is important when designing production applications.

### 🖆 Azure Regions

An Azure region is a geographical area containing one or more data centers connected through a dedicated regional network.

Each region provides access to Azure services and resources.

Examples of Azure regions include:

* East US
* West US
* UK South
* West Europe
* Central India
* Southeast Asia
* East Asia

A region is selected when deploying many Azure resources.

The choice of region can affect:

* Application latency.
* Data residency.
* Regulatory compliance.
* Service availability.
* Disaster recovery architecture.
* Resource pricing.

For example, an application primarily serving users in Southeast Asia may benefit from deploying its application infrastructure in a nearby Azure region, provided the required services are available there.

### 🖆 Availability Zones

Availability Zones are physically separate locations within supported Azure regions.

Each zone has independent infrastructure, including power, cooling, and networking.

Applications can distribute resources across multiple zones to reduce the impact of individual data center failures.

```mermaid
flowchart TD
    U["Application Users"] --> LB["Azure Load Balancer"]

    LB --> Z1["Availability Zone 1"]
    LB --> Z2["Availability Zone 2"]
    LB --> Z3["Availability Zone 3"]

    Z1 --> A1["Application Instance"]
    Z2 --> A2["Application Instance"]
    Z3 --> A3["Application Instance"]

    A1 --> DB["Highly Available Data Layer"]
    A2 --> DB
    A3 --> DB
```

Availability Zones are not available in every Azure region or for every service. Always verify the regional and service-specific availability requirements.

### 🖆 Region Pairs

Some Azure regions are associated with another region in the same geography through Microsoft's region-pairing strategy.

Region pairs support disaster recovery and certain platform update strategies.

A region pair can help organizations design applications that continue operating when a regional failure occurs.

However, region pairing does not automatically make every resource highly available or replicate every application workload.

Organizations must configure appropriate replication, backup, failover, and recovery procedures.

### 🖆 Azure Data Center Hierarchy

The following conceptual hierarchy illustrates how Azure infrastructure is organized.

```mermaid
flowchart TD
    A["Microsoft Azure Global Infrastructure"] --> B["Geographical Region"]
    B --> C["Availability Zone"]
    C --> D["Data Center Infrastructure"]
    D --> E["Physical Servers"]
    E --> F["Virtualization and Cloud Services"]
    F --> G["Azure Resources"]
```

This is a conceptual representation rather than a strict physical deployment hierarchy. Individual Azure services may use different infrastructure arrangements.

# 🗁 Azure Resource Organization

Azure provides a logical hierarchy for organizing, managing, securing, and governing cloud resources.

The main organizational components are management groups, subscriptions, resource groups, and resources.

### 🖆 Management Groups

Management groups provide a way to organize multiple Azure subscriptions.

They are especially useful for enterprises managing many subscriptions across departments, business units, or environments.

Management groups allow organizations to apply governance policies and access controls across multiple subscriptions.

Example:

```text
Organization
├── Production Management Group
│   ├── Production Subscription
│   └── Shared Services Subscription
│
├── Development Management Group
│   ├── Development Subscription
│   └── Testing Subscription
│
└── Security Management Group
    └── Security Subscription
```

### 🖆 Azure Subscriptions

An Azure subscription is a logical container associated with billing, resource organization, and access management.

Azure resources are deployed within subscriptions.

Organizations may create separate subscriptions for:

* Production environments.
* Development environments.
* Testing environments.
* Individual business departments.
* Separate applications.
* Security and shared infrastructure.

Subscriptions provide an important boundary for managing costs, permissions, and resource deployment.

### 🖆 Resource Groups

A resource group is a logical container for Azure resources.

Every Azure resource belongs to exactly one resource group.

Resources in a resource group can be managed together, making it easier to deploy, monitor, organize, and remove related components.

For example, a web application may use:

```text
ecommerce-resource-group
├── Virtual Machine
├── Virtual Network
├── Network Security Group
├── Public IP Address
├── Storage Account
└── Azure SQL Database
```

Resource groups are logical management containers. Their resources do not necessarily have to exist in the same Azure region.

### 🖆 Azure Resources

An Azure resource is an individual service instance or infrastructure component deployed within a subscription.

Examples include:

* Virtual machines.
* Storage accounts.
* Virtual networks.
* Network interfaces.
* Public IP addresses.
* SQL databases.
* App Service applications.
* Key Vault instances.

Each resource has properties such as:

* Resource name.
* Resource type.
* Subscription.
* Resource group.
* Location.
* Tags.
* Configuration settings.

### 🖆 Azure Resource Hierarchy

```mermaid
flowchart TD
    A["Microsoft Entra Tenant"] --> B["Management Group"]
    B --> C["Azure Subscription"]
    C --> D["Resource Group"]
    D --> E["Virtual Machine"]
    D --> F["Storage Account"]
    D --> G["Virtual Network"]
    D --> H["Azure SQL Database"]
```

A tenant can contain multiple management groups and subscriptions. Subscriptions can also exist without being placed under a management group other than the tenant's root management group.

# 🗁 Azure Service Models

Azure provides multiple cloud service models that determine how much infrastructure and software management is handled by Microsoft versus the customer.

### 🖆 Infrastructure as a Service (IaaS)

Infrastructure as a Service provides virtualized computing resources such as virtual machines, networking, and storage.

Customers manage the operating system, runtime, applications, and much of the configuration within their virtual machines.

Microsoft manages the underlying physical infrastructure and virtualization platform.

Examples:

* Azure Virtual Machines.
* Azure Virtual Network.
* Azure Managed Disks.

Typical use cases:

* Hosting custom applications.
* Migrating traditional server workloads.
* Running software requiring operating system-level control.
* Building custom network architectures.

### 🖆 Platform as a Service (PaaS)

Platform as a Service provides a managed application platform.

Developers can deploy applications without managing the underlying operating system and physical infrastructure.

Microsoft handles more of the infrastructure and platform maintenance.

Examples:

* Azure App Service.
* Azure SQL Database.
* Azure Functions.
* Azure Container Apps.

Typical use cases:

* Hosting web applications.
* Building APIs.
* Deploying backend services.
* Running managed databases.

### 🖆 Software as a Service (SaaS)

Software as a Service provides complete software applications through the internet.

The provider manages the application infrastructure and platform, while customers primarily configure and use the application.

Examples from Microsoft's broader cloud ecosystem include:

* Microsoft 365.
* Dynamics 365.
* Microsoft Power BI service.

Typical use cases:

* Email and collaboration.
* Enterprise resource planning.
* Customer relationship management.
* Business intelligence.

### 🖆 Service Model Comparison

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical infrastructure | Microsoft | Microsoft | Provider |
| Virtualization | Microsoft | Microsoft | Provider |
| Operating system | Customer | Microsoft | Provider |
| Runtime | Customer | Microsoft | Provider |
| Application | Customer | Customer | Provider |
| Application data | Customer | Customer | Shared responsibility |
| Application configuration | Customer | Customer | Customer configuration |

The exact responsibility boundaries depend on the selected service and its configuration.

### 🖆 Service Model Architecture

```mermaid
flowchart TD
    A["Cloud Service Models"] --> B["IaaS"]
    A --> C["PaaS"]
    A --> D["SaaS"]

    B --> E["Virtual Machines"]
    B --> F["Virtual Networks"]
    B --> G["Managed Disks"]

    C --> H["App Service"]
    C --> I["Azure SQL Database"]
    C --> J["Azure Functions"]

    D --> K["Microsoft 365"]
    D --> L["Dynamics 365"]
    D --> M["Power BI Service"]
```

# 🗁 Azure Shared Responsibility Model

The shared responsibility model describes how cloud security and operational responsibilities are divided between Microsoft and its customers.

Moving workloads to Azure does not eliminate customer responsibility for security.

The responsibility depends on the selected service model.

### 🖆 Microsoft Responsibilities

Microsoft is responsible for securing and operating the underlying cloud infrastructure.

This generally includes:

* Physical data center security.
* Physical servers.
* Storage infrastructure.
* Networking infrastructure.
* Virtualization infrastructure.
* The underlying cloud platform.

### 🖆 Customer Responsibilities

Customers remain responsible for securing and configuring their workloads.

Depending on the service, this can include:

* Identity and access management.
* Application security.
* Data classification and protection.
* Network configuration.
* Operating system patching.
* Application updates.
* Security monitoring.
* Backup and recovery configuration.

### 🖆 Responsibility Comparison

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical data center | Microsoft | Microsoft | Provider |
| Physical network | Microsoft | Microsoft | Provider |
| Physical hosts | Microsoft | Microsoft | Provider |
| Virtualization | Microsoft | Microsoft | Provider |
| Operating system | Customer | Microsoft | Provider |
| Network controls | Shared | Shared | Shared |
| Application | Customer | Customer | Provider |
| Data | Customer | Customer | Shared |
| Identity and access | Shared | Shared | Shared |

The table is a simplified overview. Consult the responsibility documentation for the specific Azure service being deployed.

# 🗁 Azure Management Interfaces

Azure provides several interfaces for creating, configuring, and managing resources.

### 🖆 Azure Portal

The Azure Portal is a browser-based graphical interface for managing Azure resources.

Portal:

<https://portal.azure.com/>

Common operations include:

* Creating virtual machines.
* Configuring storage accounts.
* Managing virtual networks.
* Monitoring resource health.
* Reviewing billing information.
* Managing access permissions.
* Deploying applications.

The portal is useful for learning Azure concepts and performing interactive administrative tasks.

### 🖆 Azure CLI

Azure CLI is a command-line interface for managing Azure resources.

It supports automation and scripting across supported operating systems.

Install and configure Azure CLI according to the official documentation:

<https://learn.microsoft.com/cli/azure/install-azure-cli>

Log in:

```bash
az login
```

List available subscriptions:

```bash
az account list --output table
```

Show the active subscription:

```bash
az account show
```

Select a subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

Display available Azure regions:

```bash
az account list-locations --output table
```

List resource groups:

```bash
az group list --output table
```

### 🖆 Azure PowerShell

Azure PowerShell provides PowerShell modules for managing Azure resources.

It is useful for administrators and engineers who already work with PowerShell automation.

Install the Az module:

```powershell
Install-Module -Name Az -Repository PSGallery -Force
```

Connect to Azure:

```powershell
Connect-AzAccount
```

Display subscriptions:

```powershell
Get-AzSubscription
```

Display resource groups:

```powershell
Get-AzResourceGroup
```

Select a subscription:

```powershell
Set-AzContext -SubscriptionId "<SUBSCRIPTION_ID>"
```

### 🖆 Azure SDKs and APIs

Azure SDKs allow applications to interact with Azure services programmatically.

Developers can use supported programming languages such as:

* JavaScript and TypeScript.
* Python.
* C# and .NET.
* Java.
* Go.

Azure management operations can also be performed through Azure Resource Manager APIs.

SDKs are useful when building applications that provision resources, upload files, manage cloud services, or integrate Azure capabilities into existing software.

### 🖆 Management Interface Comparison

| Interface | Primary Purpose | Typical Use |
|---|---|---|
| Azure Portal | Graphical management | Interactive administration |
| Azure CLI | Command-line management | Cross-platform automation |
| Azure PowerShell | PowerShell management | Administrative scripting |
| Azure SDKs | Application integration | Programmatic service access |
| Azure REST APIs | Direct API integration | Custom automation and tooling |
| Infrastructure as Code | Declarative provisioning | Repeatable deployments |

# 🗁 Azure Resource Manager

Azure Resource Manager (ARM) is the deployment and management service for Azure.

It provides a consistent management layer for creating, updating, deleting, and organizing Azure resources.

When a user creates a resource through the Azure Portal, CLI, PowerShell, or an API, the request is processed through Azure Resource Manager.

### 🖆 ARM Responsibilities

Azure Resource Manager supports:

* Resource deployment.
* Resource organization.
* Role-based access control integration.
* Resource tagging.
* Policy enforcement.
* Deployment templates.
* Dependency management.
* Resource configuration.

### 🖆 ARM Deployment Flow

```mermaid
flowchart TD
    A["Administrator or Deployment Pipeline"] --> B["Azure Portal / CLI / PowerShell / API"]
    B --> C["Azure Resource Manager"]
    C --> D["Authentication and Authorization"]
    D --> E["Policy and Governance Evaluation"]
    E --> F["Resource Provider"]
    F --> G["Azure Resource Deployment"]
    G --> H["Deployment Result"]
```

### 🖆 Resource Providers

A resource provider is a service that manages a specific category of Azure resources.

Examples:

| Resource Provider | Resource Category |
|---|---|
| Microsoft.Compute | Virtual machines and disks |
| Microsoft.Storage | Storage accounts |
| Microsoft.Network | Virtual networks and network resources |
| Microsoft.Sql | Azure SQL resources |
| Microsoft.Web | App Service resources |
| Microsoft.KeyVault | Key Vault resources |

Resource providers expose operations for creating and managing their supported resource types.

# 🗁 Azure Resource Naming and Tags

Consistent naming and tagging help maintain large Azure environments.

### 🖆 Resource Naming

A resource naming convention should communicate useful information about the resource.

A common naming structure is:

```text
<organization>-<environment>-<region>-<service>-<instance>
```

Example:

```text
contoso-prod-eus-vm-001
contoso-dev-sea-storage-001
contoso-prod-weu-vnet-001
```

The naming convention should consider the naming restrictions of each Azure resource type, including allowed characters and maximum lengths.

### 🖆 Resource Tags

Tags are key-value pairs attached to supported Azure resources.

They help classify resources and support cost management, governance, and operational reporting.

Example tags:

| Tag | Value |
|---|---|
| Environment | Production |
| Department | Engineering |
| Owner | Platform Team |
| Project | ECommerce |
| CostCenter | CC-1001 |
| ManagedBy | Terraform |

Example Azure CLI command:

```bash
az tag update \
  --resource-id "<RESOURCE_ID>" \
  --operation Merge \
  --tags Environment=Production Owner=PlatformTeam
```

Tags do not automatically enforce access permissions or security boundaries. Azure Policy can be used to enforce tagging requirements.

# 🗁 Azure Identity and Access Management

Identity and access management determines who can access Azure resources and what actions they can perform.

Microsoft Entra ID is Microsoft's cloud identity and access management service.

It provides identity capabilities for users, groups, applications, and service principals.

### 🖆 Microsoft Entra ID

Microsoft Entra ID supports:

* User authentication.
* Group management.
* Application identities.
* Multi-factor authentication.
* Conditional Access.
* Single sign-on.
* Identity governance.

It is central to controlling access to Azure and many Microsoft cloud services.

### 🖆 Azure Role-Based Access Control

Azure Role-Based Access Control (Azure RBAC) controls access to Azure resources.

A role assignment connects:

* A security principal.
* A role definition.
* A scope.

For example, an administrator may assign the Reader role to a developer at the resource-group scope.

The developer can view supported resources within that scope but cannot modify them through that role assignment.

### 🖆 RBAC Scope Hierarchy

```mermaid
flowchart TD
    A["Management Group"] --> B["Subscription"]
    B --> C["Resource Group"]
    C --> D["Individual Resource"]

    E["Role Assignment"] --> A
    E --> B
    E --> C
    E --> D
```

Permissions assigned at a higher scope can be inherited by resources beneath that scope, subject to the applicable authorization rules.

# 🗁 Azure Deployment Models

Azure supports different approaches to deploying infrastructure and applications.

### 🖆 Manual Deployment

Manual deployment uses the Azure Portal or command-line tools to create and configure resources.

This approach is suitable for learning, exploration, and small administrative tasks.

However, manually repeating complex deployments can introduce configuration inconsistencies.

### 🖆 Infrastructure as Code

Infrastructure as Code (IaC) describes infrastructure using configuration files or programming languages.

Instead of manually creating every resource, engineers define the desired infrastructure and deploy it through automation.

Common Azure IaC technologies include:

* ARM templates.
* Bicep.
* Terraform.
* Pulumi.

### 🖆 Azure Bicep

Bicep is a declarative language for deploying Azure resources.

Example:

```bicep
param location string = resourceGroup().location

param storageAccountName string

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
  }
}
```

The template describes the desired storage account configuration.

### 🖆 Deployment Workflow

```mermaid
flowchart TD
    A["Infrastructure Requirements"] --> B["Write IaC Configuration"]
    B --> C["Validate Configuration"]
    C --> D["Review Deployment Changes"]
    D --> E["Deploy to Azure"]
    E --> F["Azure Resource Manager"]
    F --> G["Provision Resources"]
    G --> H["Verify Deployment"]
    H --> I["Monitor and Maintain"]
```

# 🗁 Azure Pricing and Cost Management

Azure uses several pricing models depending on the service and resource configuration.

Understanding cloud costs is essential for designing efficient infrastructure.

### 🖆 Pay-As-You-Go

Pay-As-You-Go allows customers to pay for consumed resources without committing to a long-term contract.

It is useful for development environments, variable workloads, and experimentation.

### 🖆 Reserved Capacity

Some Azure services provide reservation options that offer discounted pricing in exchange for a commitment over a specified period.

Reservations are service-specific and have eligibility and utilization conditions.

### 🖆 Spot Virtual Machines

Azure Spot Virtual Machines provide access to unused Azure compute capacity at discounted prices.

However, Azure can evict Spot Virtual Machines when capacity is needed or when configured pricing conditions are reached.

They are suitable for interruptible workloads such as:

* Batch processing.
* CI/CD build agents.
* Development and testing.
* Distributed computation.
* Fault-tolerant background jobs.

They are generally unsuitable for workloads requiring uninterrupted execution.

### 🖆 Azure Cost Management

Azure Cost Management helps organizations analyze, monitor, and control cloud spending.

It supports:

* Cost analysis.
* Budgets.
* Cost alerts.
* Forecasting.
* Cost allocation.
* Resource usage analysis.

Useful cost-management practices include:

* Removing unused resources.
* Choosing appropriate resource sizes.
* Monitoring idle virtual machines.
* Using budgets and alerts.
* Applying consistent resource tags.
* Reviewing storage and network consumption.
* Selecting suitable pricing models.

# 🗁 Azure Monitoring and Governance

Operating cloud infrastructure requires visibility, policy enforcement, and operational controls.

### 🖆 Azure Monitor

Azure Monitor collects and analyzes monitoring data from Azure resources and applications.

It provides capabilities such as:

* Metrics.
* Logs.
* Alerts.
* Dashboards.
* Application monitoring.
* Diagnostic settings.

### 🖆 Azure Policy

Azure Policy helps enforce organizational standards and assess compliance across Azure resources.

Example policy requirements:

* Require approved Azure regions.
* Require specific resource tags.
* Restrict certain resource types.
* Audit encryption configurations.
* Enforce allowed virtual machine SKUs.

Azure Policy evaluates resources against defined policy rules. Depending on the policy effect, it can audit, deny, modify, or deploy related configurations.

### 🖆 Azure Resource Locks

Resource locks help prevent accidental deletion or modification of important resources.

Common lock levels include:

* CanNotDelete: Prevents deletion while allowing permitted modifications.
* ReadOnly: Prevents modification and deletion through the management plane.

Resource locks are useful for protecting critical infrastructure, but they do not replace access controls, backups, or security policies.

# 🗁 Practical Lab: Explore Azure

This lab introduces the Azure management environment using Azure Portal and Azure CLI.

### 🖆 Lab Requirements

* An Azure account with access to a subscription.
* Azure CLI installed.
* A terminal or command prompt.
* Permission to create resource groups.

### 🖆 Step 1: Sign In

Authenticate with Azure CLI:

```bash
az login
```

Review the active account:

```bash
az account show --output table
```

### 🖆 Step 2: Review Subscriptions

List accessible subscriptions:

```bash
az account list --output table
```

Select the subscription you intend to use:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

### 🖆 Step 3: Explore Available Regions

Display available regions:

```bash
az account list-locations \
  --query "[].{Name:name,DisplayName:displayName}" \
  --output table
```

### 🖆 Step 4: Create a Resource Group

Choose a supported Azure region and create a resource group:

```bash
az group create \
  --name hands-on-notes-lab \
  --location eastus
```

### 🖆 Step 5: Inspect the Resource Group

```bash
az group show \
  --name hands-on-notes-lab \
  --output json
```

### 🖆 Step 6: Add Tags

```bash
az tag create \
  --resource-id "$(az group show \
    --name hands-on-notes-lab \
    --query id \
    --output tsv)" \
  --tags Environment=Development Project=HandsOnNotes
```

### 🖆 Step 7: List Resource Groups

```bash
az group list --output table
```

### 🖆 Step 8: Clean Up

When the lab is complete, remove the resource group:

```bash
az group delete \
  --name hands-on-notes-lab \
  --yes \
  --no-wait
```

Deleting a resource group deletes the resources contained within it. Verify that it contains only lab resources before performing this operation.

# 🗁 Azure Architecture Example

Consider a production web application deployed on Azure.

The application uses Azure App Service for hosting, Azure SQL Database for relational data, Azure Blob Storage for files, and Microsoft Entra ID for identity integration.

Azure Monitor collects operational telemetry.

```mermaid
flowchart TD
    U["Users"] --> DNS["DNS"]
    DNS --> APP["Azure App Service"]

    APP --> ID["Microsoft Entra ID"]
    APP --> DB["Azure SQL Database"]
    APP --> STORAGE["Azure Blob Storage"]

    APP --> MON["Azure Monitor"]
    DB --> MON
    STORAGE --> MON

    ADMIN["Cloud Administrator"] --> PORTAL["Azure Portal / CLI"]
    PORTAL --> ARM["Azure Resource Manager"]
    ARM --> APP
    ARM --> DB
    ARM --> STORAGE
```

### 🖆 Architecture Considerations

A production architecture should consider:

* Regional availability and disaster recovery.
* Network isolation and private connectivity.
* Authentication and authorization.
* Data encryption.
* Application scaling.
* Database performance.
* Backup and recovery.
* Monitoring and alerting.
* Cost optimization.
* Deployment automation.

The correct architecture depends on workload requirements, security constraints, performance targets, and operational capabilities.

# 🗁 Best Practices

### 🖆 Resource Organization

* Organize subscriptions around meaningful ownership and operational boundaries.
* Use resource groups to manage related application components.
* Apply consistent resource naming conventions.
* Use tags for cost allocation and operational reporting.
* Separate production and non-production environments where appropriate.

### 🖆 Security

* Apply least-privilege access through Azure RBAC.
* Use Microsoft Entra ID for identity management.
* Enable multifactor authentication where appropriate.
* Prefer managed identities over embedded application credentials.
* Store secrets in Azure Key Vault.
* Apply network security controls.
* Monitor security events and configuration changes.

### 🖆 Reliability

* Use Availability Zones where supported and appropriate.
* Design applications for component failure.
* Configure backups and test restoration procedures.
* Implement regional disaster recovery when required.
* Monitor application health and service dependencies.

### 🖆 Cost Optimization

* Monitor resource consumption.
* Remove unused infrastructure.
* Right-size compute resources.
* Use budgets and cost alerts.
* Review storage tiers and retention policies.
* Evaluate reservations for predictable workloads.

### 🖆 Automation

* Use Bicep or Terraform for repeatable infrastructure deployment.
* Store infrastructure configuration in version control.
* Validate deployments before applying changes.
* Use CI/CD pipelines.
* Maintain separate configurations for different environments.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Microsoft Azure?
2. What is the difference between an Azure region and an Availability Zone?
3. What is the purpose of an Azure subscription?
4. What is a resource group?
5. Can resources in the same resource group exist in different Azure regions?
6. What are the primary differences between IaaS, PaaS, and SaaS?
7. What is Azure Resource Manager?
8. What is the role of Microsoft Entra ID?
9. What is Azure RBAC?
10. What is the purpose of Azure Policy?
11. What is Infrastructure as Code?
12. Why should organizations use resource tags?
13. What is the purpose of Azure Monitor?
14. What is the difference between CanNotDelete and ReadOnly resource locks?
15. Why should production applications use availability and disaster recovery strategies?

### 🖆 Practical Exercises

* Sign in to Azure using Azure CLI.
* Identify the active subscription.
* List available Azure regions.
* Create a resource group.
* Add tags to the resource group.
* Inspect the resource group's configuration.
* Locate the resource group in Azure Portal.
* Review Azure Cost Management.
* Identify the difference between Azure Policy and Azure RBAC.
* Remove the lab resource group after verifying its contents.

# 🗁 Summary

Microsoft Azure is a comprehensive cloud computing platform for deploying and operating modern applications and infrastructure.

Important concepts covered in this document include:

* Azure's global infrastructure and geographical regions.
* Availability Zones and region pairs.
* Management groups, subscriptions, resource groups, and resources.
* IaaS, PaaS, and SaaS service models.
* The shared responsibility model.
* Azure Portal, CLI, PowerShell, SDKs, and APIs.
* Azure Resource Manager and resource providers.
* Resource naming and tagging.
* Microsoft Entra ID and Azure RBAC.
* Infrastructure as Code and deployment automation.
* Pricing, cost management, monitoring, and governance.

These concepts establish the foundation for working with individual Azure services and designing cloud-native infrastructure.

### 🖆 Official Documentation

* [Microsoft Azure Documentation](https://learn.microsoft.com/azure/)
* [Azure Global Infrastructure](https://azure.microsoft.com/explore/global-infrastructure/)
* [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
* [Azure Resource Manager Documentation](https://learn.microsoft.com/azure/azure-resource-manager/)
* [Azure CLI Documentation](https://learn.microsoft.com/cli/azure/)
* [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
* [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)

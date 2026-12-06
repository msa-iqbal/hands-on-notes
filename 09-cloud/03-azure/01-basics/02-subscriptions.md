# Azure Subscriptions

An Azure subscription is a logical container that provides access to Azure services and resources while establishing an important boundary for billing, resource organization, access management, and governance.

Every Azure resource is associated with a subscription. Understanding subscriptions is essential when designing Azure environments for development, testing, production, and enterprise workloads.

This document explains Azure subscription architecture, subscription management, billing, access control, governance, resource organization, and practical management using Azure Portal and Azure CLI.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain what an Azure subscription is.
* Understand the relationship between Microsoft Entra tenants and Azure subscriptions.
* Identify subscription types and purchasing models.
* Understand subscription boundaries and resource organization.
* Manage subscriptions using Azure Portal and Azure CLI.
* Understand subscription-level access control.
* Apply governance and cost-management practices.
* Design subscription structures for development, testing, and production environments.

# 🗁 Understanding Azure Subscriptions

### 🖆 What Is an Azure Subscription?

An Azure subscription is a logical agreement and management boundary through which an organization accesses Azure services.

It provides a container for Azure resources and establishes an important boundary for:

* Billing and cost management.
* Resource deployment.
* Access control.
* Governance and policy assignment.
* Service quotas and limits.
* Subscription-level configuration.

For example, an organization may maintain separate subscriptions for production and development workloads.

```text
Contoso Organization
│
├── Production Subscription
│   ├── Production Virtual Machines
│   ├── Production Databases
│   └── Production Networking
│
├── Development Subscription
│   ├── Development Virtual Machines
│   ├── Development Databases
│   └── Development Networking
│
└── Testing Subscription
    ├── Testing Virtual Machines
    ├── Testing Databases
    └── Testing Networking
```

Each subscription provides a separate resource and management boundary.

### 🖆 Why Azure Subscriptions Matter

Subscriptions help organizations separate workloads and control how Azure resources are deployed and managed.

Common reasons for using multiple subscriptions include:

* Separating production and non-production environments.
* Allocating costs to different departments.
* Isolating workloads with different security requirements.
* Managing service quotas independently.
* Applying different governance policies.
* Delegating administrative responsibilities.
* Separating applications or business units.

A well-designed subscription structure improves operational control and reduces the complexity of managing large Azure environments.

# 🗁 Azure Tenant and Subscription Relationship

### 🖆 Microsoft Entra Tenant

A Microsoft Entra tenant is a dedicated identity boundary representing an organization.

It contains identity objects such as:

* Users.
* Groups.
* Applications.
* Service principals.
* Managed identities.
* Directory configuration.

Azure subscriptions are associated with a Microsoft Entra tenant for identity and access management.

### 🖆 Tenant Versus Subscription

A tenant and a subscription serve different purposes.

| Feature | Microsoft Entra Tenant | Azure Subscription |
|---|---|---|
| Primary purpose | Identity management | Resource and billing management |
| Contains | Users, groups, applications | Azure resources |
| Authentication | Provides identity authentication | Uses tenant identities |
| Resource deployment | Not a resource container | Contains resource groups and resources |
| Access management | Directory-level identity management | Azure resource authorization |
| Billing boundary | Not normally a billing container | Important billing boundary |

A single tenant can be associated with multiple Azure subscriptions.

```mermaid
flowchart TD
    A["Microsoft Entra Tenant"] --> B["Production Subscription"]
    A --> C["Development Subscription"]
    A --> D["Testing Subscription"]

    B --> E["Production Resource Groups"]
    C --> F["Development Resource Groups"]
    D --> G["Testing Resource Groups"]

    E --> H["Azure Resources"]
    F --> I["Azure Resources"]
    G --> J["Azure Resources"]
```

### 🖆 Multiple Tenants

Organizations may operate multiple Microsoft Entra tenants when they require separate identity boundaries.

For example:

* A parent company may maintain separate tenants for subsidiaries.
* An organization may use separate tenants for isolated business operations.
* A company may maintain separate identity environments for regulatory or organizational reasons.

Multiple tenants introduce additional identity and administration complexity. They should be created when a genuine organizational requirement exists.

# 🗁 Azure Subscription Hierarchy

### 🖆 Management Group Hierarchy

Azure provides a hierarchy for organizing subscriptions and applying governance controls.

The hierarchy includes:

* Tenant root management group.
* Management groups.
* Subscriptions.
* Resource groups.
* Individual resources.

Management groups allow organizations to manage multiple subscriptions through a centralized governance structure.

```mermaid
flowchart TD
    A["Microsoft Entra Tenant"] --> B["Tenant Root Management Group"]

    B --> C["Production Management Group"]
    B --> D["Non-Production Management Group"]
    B --> E["Shared Services Management Group"]

    C --> F["Production Subscription"]
    D --> G["Development Subscription"]
    D --> H["Testing Subscription"]
    E --> I["Shared Services Subscription"]

    F --> J["Resource Groups"]
    G --> K["Resource Groups"]
    H --> L["Resource Groups"]
    I --> M["Resource Groups"]
```

### 🖆 Management Group Benefits

Management groups are useful for:

* Applying policies across multiple subscriptions.
* Assigning administrative permissions.
* Organizing subscriptions by business unit.
* Implementing enterprise governance.
* Enforcing organizational standards.
* Managing large cloud environments.

Policies and role assignments applied at a management group scope can be inherited by child scopes, subject to Azure's authorization and policy behavior.

### 🖆 Subscription Placement

A subscription can belong to one management group at a time within a tenant's management group hierarchy.

Subscriptions are initially associated with the tenant root management group unless moved elsewhere.

A subscription can be moved between management groups when the user has the required permissions.

# 🗁 Azure Subscription Types and Purchasing Options

Azure provides different purchasing options and account arrangements depending on the customer, organization, and service.

The available options depend on eligibility, region, and Microsoft's current commercial offerings.

### 🖆 Free Account

The Azure Free Account is intended for users who want to explore Azure services.

Depending on eligibility and the current offer, it may include:

* Initial account credits.
* Limited free access to selected services.
* Certain services with monthly free usage allowances.
* Access to the Azure Portal and management tools.

Free offers have eligibility requirements, expiration periods, and usage limitations.

Official information:

<https://azure.microsoft.com/free/>

### 🖆 Pay-As-You-Go

Pay-As-You-Go allows customers to consume Azure services and pay according to their usage.

Characteristics include:

* No general long-term commitment.
* Flexible resource provisioning.
* Usage-based charges.
* Suitable for variable workloads.
* Billing based on the applicable service pricing rules.

This model is useful for development environments, small projects, and workloads with unpredictable consumption.

### 🖆 Enterprise Agreement

Enterprise Agreement arrangements are designed for eligible organizations purchasing Microsoft products and cloud services under an enterprise commercial agreement.

They can provide centralized purchasing and billing arrangements for large organizations.

Enterprise customers may organize subscriptions according to departments, business units, or workload ownership.

Availability and commercial terms depend on the agreement.

### 🖆 Microsoft Customer Agreement

The Microsoft Customer Agreement provides a contractual framework for purchasing Microsoft products and services.

Azure subscriptions purchased through supported Microsoft Customer Agreement arrangements can be managed through the associated billing account and billing profiles.

### 🖆 Cloud Solution Provider

The Cloud Solution Provider program allows eligible Microsoft partners to sell and manage Microsoft cloud services for customers.

A partner may help with:

* Subscription provisioning.
* Billing administration.
* Cloud migration.
* Technical support.
* Resource management.
* Managed cloud services.

The exact administrative relationship depends on the customer's agreement and delegated permissions.

### 🖆 Purchasing Model Comparison

| Purchasing Option | Typical Audience | Main Characteristic |
|---|---|---|
| Free Account | Learners and evaluators | Limited free usage and credits |
| Pay-As-You-Go | Individuals and organizations | Usage-based billing |
| Enterprise Agreement | Large organizations | Enterprise purchasing arrangement |
| Microsoft Customer Agreement | Organizations and businesses | Microsoft commercial agreement |
| Cloud Solution Provider | Partner-managed customers | Partner-assisted purchasing and management |

# 🗁 Subscription Billing and Cost Management

### 🖆 Subscription Billing

An Azure subscription is an important billing boundary, but the complete billing structure depends on the customer's purchasing agreement.

Organizations may use a billing account, billing profiles, invoice sections, and subscriptions to organize financial responsibilities.

The billing account represents the commercial relationship with Microsoft.

A billing profile can represent an invoicing arrangement.

An invoice section can help organize charges within a billing profile.

Subscriptions contain the resources whose consumption contributes to applicable charges.

### 🖆 Billing Hierarchy

```mermaid
flowchart TD
    A["Microsoft Commercial Agreement"] --> B["Billing Account"]
    B --> C["Billing Profile"]
    C --> D["Invoice Section"]
    D --> E["Azure Subscription"]
    E --> F["Resource Group"]
    F --> G["Azure Resources"]
    G --> H["Usage and Charges"]
```

The exact billing hierarchy depends on the purchasing agreement. Not every billing account uses every level shown above.

### 🖆 Cost Allocation

Multiple subscriptions make it easier to allocate cloud costs across teams and departments.

Example:

| Subscription | Owner | Purpose | Cost Center |
|---|---|---|---|
| Production | Platform Team | Production workloads | CC-1001 |
| Development | Engineering Team | Development workloads | CC-1002 |
| Testing | QA Team | Testing infrastructure | CC-1003 |
| Shared Services | Infrastructure Team | Centralized services | CC-1004 |

This structure allows financial teams to analyze cloud spending according to organizational ownership.

### 🖆 Azure Cost Management

Azure Cost Management provides tools for analyzing, monitoring, and optimizing cloud expenditure.

Important capabilities include:

* Cost analysis.
* Cost forecasting.
* Budget creation.
* Cost alerts.
* Cost allocation.
* Usage reporting.
* Exporting cost data.

Organizations should establish budgets and monitor consumption before production workloads are deployed.

### 🖆 Create a Budget

A subscription budget can help notify administrators when spending approaches defined thresholds.

Typical thresholds include:

* 50% of the budget.
* 80% of the budget.
* 100% of the budget.

A budget is primarily a monitoring and notification mechanism. Creating a budget does not automatically stop resource consumption when its threshold is reached.

# 🗁 Azure Subscription Access Control

### 🖆 Subscription-Level Permissions

Azure subscriptions support Role-Based Access Control (Azure RBAC).

Azure RBAC determines what actions a user, group, service principal, or managed identity can perform on Azure resources.

A role assignment consists of:

* Security principal.
* Role definition.
* Scope.

The subscription itself can be used as the scope of a role assignment.

### 🖆 Common Azure RBAC Roles

| Role | Permissions |
|---|---|
| Owner | Full resource management and permission assignment |
| Contributor | Manage resources but cannot grant access through Azure RBAC |
| Reader | View resources without modifying them |
| User Access Administrator | Manage access to Azure resources |
| Billing Reader | View applicable billing information |

Built-in roles have specific permission definitions. Always verify the actual role permissions before assigning them.

### 🖆 Role Assignment Scope

Azure RBAC supports several scopes.

* Management group.
* Subscription.
* Resource group.
* Individual resource.

A role assignment at subscription scope can provide permissions across the subscription's resource hierarchy.

```mermaid
flowchart TD
    A["Management Group Scope"] --> B["Subscription Scope"]
    B --> C["Resource Group Scope"]
    C --> D["Resource Scope"]

    E["Owner Role"] -.-> A
    F["Contributor Role"] -.-> B
    G["Reader Role"] -.-> C
    H["Custom Role"] -.-> D
```

The diagram illustrates possible assignment scopes, not a requirement to assign every role at every level.

### 🖆 Least-Privilege Access

The principle of least privilege means granting only the permissions required to perform a task.

Recommended practices:

* Avoid assigning Owner unnecessarily.
* Use Reader for users who only need visibility.
* Assign Contributor when resource management is required.
* Use resource-group scope when subscription-wide access is unnecessary.
* Prefer groups over individual user assignments.
* Review role assignments periodically.
* Use privileged identity management capabilities where applicable.

# 🗁 Managing Azure Subscriptions

Azure subscriptions can be managed through the Azure Portal, Azure CLI, PowerShell, and management APIs.

### 🖆 View Subscriptions in Azure Portal

1. Open the Azure Portal.
2. Navigate to Subscriptions.
3. Review the subscriptions available to your account.
4. Select a subscription.
5. Inspect its overview, resource usage, access control, and cost information.

Portal:

<https://portal.azure.com/>

The subscriptions page displays subscription information based on the permissions and directory context of the signed-in account.

### 🖆 Sign In Using Azure CLI

Authenticate:

```bash
az login
```

For environments with multiple available tenants, you can specify a tenant:

```bash
az login --tenant "<TENANT_ID>"
```

### 🖆 List Subscriptions

Display all subscriptions accessible to the authenticated account:

```bash
az account list --output table
```

Display subscription information as JSON:

```bash
az account list --output json
```

### 🖆 Display the Active Subscription

```bash
az account show --output table
```

Display only the subscription ID:

```bash
az account show --query id --output tsv
```

Display the tenant ID:

```bash
az account show --query tenantId --output tsv
```

### 🖆 Change the Active Subscription

Select a subscription:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

Verify the selected subscription:

```bash
az account show --output table
```

The active subscription determines the default subscription context for many Azure CLI operations.

### 🖆 Filter Subscriptions

List subscription names and IDs:

```bash
az account list \
  --query "[].{Name:name,Id:id}" \
  --output table
```

List enabled subscriptions:

```bash
az account list \
  --query "[?state=='Enabled'].{Name:name,Id:id}" \
  --output table
```

### 🖆 Inspect Subscription Information

Retrieve the current subscription:

```bash
az account show
```

Retrieve its name:

```bash
az account show --query name --output tsv
```

Retrieve its state:

```bash
az account show --query state --output tsv
```

# 🗁 Managing Subscriptions with Azure PowerShell

Azure PowerShell provides another approach to subscription administration.

### 🖆 Connect to Azure

```powershell
Connect-AzAccount
```

For a specific tenant:

```powershell
Connect-AzAccount -Tenant "<TENANT_ID>"
```

### 🖆 List Subscriptions

```powershell
Get-AzSubscription
```

### 🖆 Select a Subscription

```powershell
Set-AzContext -SubscriptionId "<SUBSCRIPTION_ID>"
```

### 🖆 Inspect the Current Context

```powershell
Get-AzContext
```

The current context includes information about the authenticated account, tenant, and selected subscription.

### 🖆 List Subscription Resource Groups

```powershell
Get-AzResourceGroup
```

This command displays resource groups accessible within the current subscription context.

# 🗁 Subscription Quotas and Limits

### 🖆 What Are Azure Quotas?

Azure quotas define limits on the quantity or capacity of resources that can be provisioned.

Examples include:

* Number of virtual machine cores.
* Number of public IP addresses.
* Storage account limits.
* Networking resource limits.
* Service-specific capacity limits.

Quotas vary according to service, region, subscription type, and resource configuration.

### 🖆 Regional Quotas

Some Azure compute quotas are enforced at the subscription and regional level.

For example, an organization may have a limit on the total number of virtual machine vCPUs it can deploy in a particular region.

A deployment may fail if it exceeds an applicable quota.

### 🖆 Quota Management

Before deploying large workloads:

1. Identify the required Azure services.
2. Estimate resource consumption.
3. Review applicable regional quotas.
4. Check current quota usage.
5. Request increases where supported.
6. Validate the deployment capacity.

Quota increases are subject to Azure service rules and approval.

# 🗁 Subscription Governance

### 🖆 Azure Policy

Azure Policy helps organizations enforce governance requirements across subscriptions and resources.

Policies can be assigned at different scopes, including:

* Management groups.
* Subscriptions.
* Resource groups.
* Individual resources.

Example governance requirements:

* Restrict deployment to approved regions.
* Require mandatory resource tags.
* Audit supported encryption configurations.
* Restrict specific resource types.
* Enforce approved resource configurations.

### 🖆 Resource Locks

Resource locks protect important resources from accidental deletion or modification.

The two common lock levels are:

| Lock | Behavior |
|---|---|
| CanNotDelete | Prevents deletion but permits permitted modifications |
| ReadOnly | Prevents management-plane modification and deletion |

Locks can be applied at subscription scope and inherited by supported child resources.

### 🖆 Azure Resource Tags

Tags provide metadata for organizing and reporting on resources.

Example:

| Tag | Value |
|---|---|
| Environment | Production |
| Department | Engineering |
| Owner | PlatformTeam |
| SubscriptionPurpose | Production |
| CostCenter | CC-1001 |

A consistent tagging strategy improves resource identification and cost allocation.

# 🗁 Designing a Subscription Strategy

### 🖆 Environment-Based Separation

One common strategy is to create separate subscriptions for development, testing, and production.

```mermaid
flowchart TD
    A["Organization"] --> B["Development Subscription"]
    A --> C["Testing Subscription"]
    A --> D["Production Subscription"]

    B --> E["Developer Workloads"]
    C --> F["QA Workloads"]
    D --> G["Customer-Facing Workloads"]

    E --> H["Development Access Policies"]
    F --> I["Testing Access Policies"]
    G --> J["Production Security Policies"]
```

Benefits:

* Stronger separation between environments.
* Independent cost reporting.
* Different access permissions.
* Different governance requirements.
* Reduced risk of accidental production changes.

### 🖆 Application-Based Separation

Organizations may also create separate subscriptions for major applications or business systems.

Example:

```text
Organization
│
├── ERP Subscription
│   ├── ERP Application
│   └── ERP Database
│
├── E-Commerce Subscription
│   ├── Web Application
│   └── E-Commerce Database
│
└── Analytics Subscription
    ├── Data Processing
    └── Analytics Platform
```

This model can be useful when applications have different owners, cost centers, compliance requirements, or operational responsibilities.

### 🖆 Enterprise Subscription Strategy

Large organizations often combine multiple organizational approaches.

For example:

* Management groups represent governance boundaries.
* Subscriptions represent operational and billing boundaries.
* Resource groups organize related application resources.
* Tags provide ownership and cost-allocation metadata.

The appropriate design depends on organizational size, compliance requirements, operational structure, and expected resource growth.

# 🗁 Subscription Lifecycle

### 🖆 Subscription Lifecycle Stages

An Azure subscription moves through several operational stages.

1. Subscription creation.
2. Tenant association.
3. Access configuration.
4. Governance configuration.
5. Resource deployment.
6. Monitoring and cost management.
7. Operational maintenance.
8. Subscription retirement or cancellation.

### 🖆 Lifecycle Diagram

```mermaid
flowchart TD
    A["Create Subscription"] --> B["Associate with Tenant"]
    B --> C["Configure Access"]
    C --> D["Apply Governance"]
    D --> E["Deploy Resources"]
    E --> F["Monitor Usage and Costs"]
    F --> G{"Subscription Still Required?"}

    G -->|Yes| H["Continue Operations"]
    H --> F

    G -->|No| I["Review Dependencies"]
    I --> J["Migrate or Remove Resources"]
    J --> K["Retire Subscription"]
```

### 🖆 Subscription Cancellation Considerations

Before cancelling a subscription:

* Identify all deployed resources.
* Review application dependencies.
* Back up important data.
* Migrate required workloads.
* Review outstanding charges.
* Remove unnecessary resources.
* Verify retention and recovery requirements.
* Confirm the impact on connected services.

Subscription cancellation can affect access to resources and services. It should be treated as a planned operational change.

# 🗁 Practical Lab: Explore Azure Subscriptions

This lab uses Azure CLI to inspect and manage subscription context.

### 🖆 Lab Requirements

* An Azure account.
* Access to at least one Azure subscription.
* Azure CLI installed.
* Permission to view subscription information.

### 🖆 Step 1: Authenticate

```bash
az login
```

### 🖆 Step 2: List Available Subscriptions

```bash
az account list --output table
```

Record the following information:

* Subscription name.
* Subscription ID.
* Tenant ID.
* Subscription state.

### 🖆 Step 3: Inspect the Active Subscription

```bash
az account show --output json
```

### 🖆 Step 4: Display Subscription Details

```bash
az account show \
  --query "{name:name,id:id,tenantId:tenantId,state:state}" \
  --output json
```

### 🖆 Step 5: Select Another Subscription

If multiple subscriptions are available:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

Verify the result:

```bash
az account show --output table
```

### 🖆 Step 6: List Resource Groups

```bash
az group list --output table
```

### 🖆 Step 7: Inspect Subscription Quotas

Open the Azure Portal.

Navigate to:

```text
Subscriptions
    → Select Subscription
        → Usage + quotas
```

Review the available quota information for supported services and regions.

### 🖆 Step 8: Review Cost Management

Navigate to:

```text
Subscriptions
    → Select Subscription
        → Cost Management
            → Cost analysis
```

Review available cost information and identify the most significant resource categories.

### 🖆 Lab Tasks

* Identify the tenant associated with your subscription.
* Determine whether your account has access to multiple subscriptions.
* Compare the subscription IDs.
* Identify the active subscription.
* Review its resource groups.
* Inspect available quotas.
* Explore its cost-management options.
* Identify which Azure RBAC roles your account has.

# 🗁 Best Practices

### 🖆 Subscription Architecture

* Design subscriptions around meaningful security, operational, and billing boundaries.
* Separate production and non-production environments when appropriate.
* Use management groups for enterprise governance.
* Avoid creating unnecessary subscriptions.
* Plan for subscription growth and resource quotas.

### 🖆 Access Management

* Follow least-privilege principles.
* Avoid unnecessary subscription-level Owner assignments.
* Prefer group-based access management.
* Review role assignments regularly.
* Separate billing permissions from resource-management permissions where appropriate.

### 🖆 Cost Management

* Establish budgets for important subscriptions.
* Monitor usage and spending.
* Use tags for cost allocation.
* Review unused and oversized resources.
* Separate workloads with different financial owners.

### 🖆 Governance and Security

* Apply Azure Policy to enforce organizational standards.
* Protect critical resources with appropriate locks.
* Use approved deployment regions.
* Monitor subscription activity.
* Maintain documented ownership and administrative responsibilities.

### 🖆 Operational Management

* Document subscription purposes and owners.
* Maintain an inventory of important resources.
* Monitor quota consumption.
* Review subscription access periodically.
* Plan subscription retirement carefully.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an Azure subscription?
2. What is the difference between a Microsoft Entra tenant and an Azure subscription?
3. Can one Microsoft Entra tenant contain multiple Azure subscriptions?
4. What is the purpose of a management group?
5. What is the relationship between a subscription and a resource group?
6. How does subscription separation help with cost management?
7. What is the difference between Pay-As-You-Go and an enterprise purchasing arrangement?
8. What is Azure RBAC?
9. What are the differences between Owner, Contributor, and Reader?
10. What is the principle of least privilege?
11. What are Azure quotas?
12. Why should organizations review regional quotas before deployment?
13. What is the purpose of Azure Policy?
14. What is the difference between a CanNotDelete lock and a ReadOnly lock?
15. Why should production and development workloads sometimes use separate subscriptions?

### 🖆 Practical Exercises

* Authenticate using Azure CLI.
* List all subscriptions available to your account.
* Inspect the active subscription.
* Switch subscription contexts.
* List resource groups.
* Review subscription quotas.
* Explore subscription-level access control.
* Inspect cost-management capabilities.
* Design a subscription hierarchy for a company with development, testing, and production environments.

# 🗁 Summary

An Azure subscription is a fundamental organizational and management boundary in Microsoft Azure.

It provides a container for Azure resources and supports billing, resource organization, access management, governance, and quota management.

Important concepts covered in this document include:

* Azure subscription architecture.
* Microsoft Entra tenants and their relationship with subscriptions.
* Management groups and subscription hierarchy.
* Azure purchasing options.
* Billing accounts and cost allocation.
* Subscription-level Azure RBAC.
* Subscription quotas and limits.
* Azure Policy and resource locks.
* Subscription architecture strategies.
* Subscription lifecycle management.
* Azure Portal, CLI, and PowerShell administration.

A well-designed subscription strategy provides a strong foundation for secure, scalable, and manageable Azure environments.

### 🖆 Official Documentation

* [Azure Subscriptions Overview](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/initial-subscriptions)
* [Azure Management Groups](https://learn.microsoft.com/azure/governance/management-groups/overview)
* [Azure Resource Manager and Subscription Organization](https://learn.microsoft.com/azure/azure-resource-manager/management/overview)
* [Azure Role-Based Access Control](https://learn.microsoft.com/azure/role-based-access-control/overview)
* [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/costs/overview-cost-management)
* [Azure CLI Account Commands](https://learn.microsoft.com/cli/azure/account)
* [Azure Governance Documentation](https://learn.microsoft.com/azure/governance/)

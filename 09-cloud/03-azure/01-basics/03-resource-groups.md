# Azure Resource Groups

An **Azure Resource Group** is a logical container used to organize and manage related Azure resources. It provides a common management boundary for resources such as virtual machines, virtual networks, storage accounts, databases, and application services.

Resource groups are fundamental to Azure Resource Manager (ARM). Every Azure resource must belong to exactly one resource group, although resources within a group can depend on resources located in other groups.

Resource groups help organize infrastructure, manage access, apply governance policies, monitor resources, and control resource lifecycles.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Azure Resource Groups and their purpose.
* Create, inspect, update, and delete resource groups.
* Organize resources using practical naming conventions.
* Apply tags for resource organization and cost management.
* Understand resource group deployment and lifecycle behavior.
* Manage resource groups using Azure CLI and PowerShell.
* Troubleshoot common resource group problems.

# 🗁 What Is an Azure Resource Group?

A resource group is a management container for Azure resources.

For example, a web application might require:

* An Azure App Service.
* An Azure SQL Database.
* A Storage Account.
* An Application Insights resource.
* A Key Vault.

These resources can be placed in one resource group because they belong to the same application and may share a deployment lifecycle.

```mermaid
flowchart TD
    A["Azure Subscription"] --> B["Resource Group: rg-webapp-prod"]
    B --> C["App Service"]
    B --> D["Azure SQL Database"]
    B --> E["Storage Account"]
    B --> F["Application Insights"]
    B --> G["Key Vault"]
```

A resource group does not necessarily represent a physical location or network boundary. It is primarily a logical management boundary.

# 🗁 Resource Group Characteristics

Important characteristics include:

* Every Azure resource belongs to one resource group.
* A resource group belongs to one Azure subscription.
* Resources inside a resource group can be deployed across supported Azure regions.
* A resource group has its own location, which stores its metadata.
* Resources can communicate with resources in other resource groups when their configurations and permissions allow it.
* Resource groups support role-based access control (RBAC).
* Azure Policy can be assigned at the resource group scope.
* Tags can be applied to resource groups and individual resources.
* Deleting a resource group deletes the resources contained within it, subject to Azure resource deletion behavior and applicable protections.

# 🗁 Resource Group Location vs Resource Location

A resource group's location and the locations of its resources are separate concepts.

**Resource group location:** The region where Azure stores the resource group's metadata.

**Resource location:** The Azure region where an individual resource is deployed.

For example:

| Resource | Location |
|---|---|
| Resource Group | East US |
| Virtual Machine | East US |
| Storage Account | West Europe |
| Azure SQL Database | Southeast Asia |

This arrangement is possible when the relevant Azure services support the selected regions.

The resource group's metadata location does not force every resource inside it to use the same region.

# 🗁 Resource Group Scope Hierarchy

Azure resources are organized through a management hierarchy.

```mermaid
flowchart TD
    A["Microsoft Entra Tenant"] --> B["Management Groups"]
    B --> C["Azure Subscription"]
    C --> D["Resource Group"]
    D --> E["Azure Resources"]
```

The hierarchy provides multiple levels for governance and administration.

| Scope | Purpose |
|---|---|
| Tenant | Identity and organizational boundary |
| Management Group | Organize multiple subscriptions |
| Subscription | Billing and resource management boundary |
| Resource Group | Organize related resources |
| Resource | Individual Azure service or component |

# 🗁 Naming Conventions

A consistent naming convention makes resource groups easier to identify and manage.

A practical naming format is:

`rg-<application>-<environment>-<region>`

Examples:

```text
rg-webapp-prod-eus
rg-webapp-dev-eus
rg-api-staging-sea
rg-data-prod-weu
rg-network-shared-eus
```

Common naming components:

| Component | Meaning | Example |
|---|---|---|
| `rg` | Resource group | `rg` |
| Application | Workload or project | `webapp` |
| Environment | Deployment environment | `prod` |
| Region | Azure region abbreviation | `eus` |

Use lowercase letters, numbers, and hyphens where supported. Check the naming rules and character limits of the relevant Azure resource type because naming requirements differ between services.

# 🗁 Creating a Resource Group Using Azure Portal

Follow these steps:

1. Sign in to the [Azure Portal](https://portal.azure.com/).
2. Search for **Resource groups**.
3. Select **Create**.
4. Select the required subscription.
5. Enter a resource group name.
6. Select a region for the resource group's metadata.
7. Configure tags if required.
8. Review the configuration.
9. Select **Create**.

After deployment, open the resource group to inspect its properties and manage its resources.

# 🗁 Creating a Resource Group Using Azure CLI

Azure CLI provides command-line management for Azure resources.

First, authenticate:

```bash
az login
```

List available subscriptions:

```bash
az account list --output table
```

Select a subscription:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

Create a resource group:

```bash
az group create \
  --name rg-webapp-dev-eus \
  --location eastus
```

Display the resource group:

```bash
az group show \
  --name rg-webapp-dev-eus \
  --output json
```

Display resource groups in the current subscription:

```bash
az group list --output table
```

# 🗁 Creating a Resource Group Using Azure PowerShell

Install the Az PowerShell module if it is not already available:

```powershell
Install-Module -Name Az -Repository PSGallery -Force
```

Authenticate:

```powershell
Connect-AzAccount
```

Select a subscription:

```powershell
Set-AzContext -SubscriptionId "SUBSCRIPTION_ID"
```

Create a resource group:

```powershell
New-AzResourceGroup `
    -Name "rg-webapp-dev-eus" `
    -Location "East US"
```

Retrieve resource group information:

```powershell
Get-AzResourceGroup -Name "rg-webapp-dev-eus"
```

List all resource groups:

```powershell
Get-AzResourceGroup
```

# 🗁 Managing Resource Groups

Resource groups can be inspected, updated, and deleted through the Azure Portal, Azure CLI, or PowerShell.

**Update resource group tags:**

```bash
az group update \
  --name rg-webapp-dev-eus \
  --set tags.Environment=Development \
        tags.Owner=Engineering \
        tags.Project=WebApplication
```

**List resources inside a resource group:**

```bash
az resource list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

**Check resource group deployment history:**

```bash
az deployment group list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

**Export a resource group's ARM template:**

```bash
az group export \
  --name rg-webapp-dev-eus \
  --output json
```

An exported template can help inspect resource definitions and serve as a starting point for infrastructure-as-code work. It may require adjustments before reuse.

# 🗁 Understanding Resource Group Tags

Tags are key-value pairs used to classify and organize Azure resources.

Example tags:

```text
Environment = Production
Department  = Engineering
Owner       = PlatformTeam
Project     = CustomerPortal
CostCenter  = CC-1001
ManagedBy   = Terraform
```

Tags are useful for:

* Cost allocation and reporting.
* Identifying resource ownership.
* Separating development, staging, and production environments.
* Finding resources by project or department.
* Supporting governance and operational automation.

Create a resource group with tags:

```bash
az group create \
  --name rg-webapp-prod-eus \
  --location eastus \
  --tags \
    Environment=Production \
    Department=Engineering \
    Owner=PlatformTeam
```

List resource groups and their tags:

```bash
az group list \
  --query "[].{Name:name,Location:location,Tags:tags}" \
  --output table
```

Tags applied to a resource group are not automatically inherited by its resources. Use Azure Policy when you need to enforce or propagate tagging requirements.

# 🗁 Resource Group Organization Strategies

Resource groups should be designed around operational requirements rather than simply placing every resource in one large container.

Common strategies include:

**Application-based organization**

Place resources belonging to the same application in one resource group.

```text
rg-customer-portal-prod
    App Service
    SQL Database
    Key Vault
    Application Insights
```

**Environment-based organization**

Separate development, staging, and production environments.

```text
rg-customer-portal-dev
rg-customer-portal-staging
rg-customer-portal-prod
```

**Shared infrastructure organization**

Place infrastructure used by multiple applications in dedicated resource groups.

```text
rg-network-shared
rg-monitoring-shared
rg-security-shared
```

**Lifecycle-based organization**

Group resources that should be deployed, maintained, and deleted together.

For example, temporary testing infrastructure can be isolated from long-lived production infrastructure.

# 🗁 Resource Group Lifecycle

A resource group's lifecycle generally follows this sequence:

```mermaid
flowchart TD
    A["Plan Resource Group"] --> B["Create Resource Group"]
    B --> C["Deploy Resources"]
    C --> D["Configure RBAC, Tags and Policies"]
    D --> E["Monitor and Maintain"]
    E --> F{"Still Required?"}
    F -->|Yes| E
    F -->|No| G["Review Dependencies"]
    G --> H["Delete Resources or Resource Group"]
```

Deleting a resource group is a significant operation because it can delete all resources contained within it.

Before deletion:

* Identify all resources inside the group.
* Check dependencies from resources outside the group.
* Confirm whether resources contain production data.
* Verify backup and recovery requirements.
* Review resource locks and deletion protections.
* Confirm that the group is no longer required.

# 🗁 Deleting a Resource Group Using Azure CLI

Delete a resource group:

```bash
az group delete \
  --name rg-webapp-dev-eus
```

Azure CLI normally asks for confirmation unless confirmation is disabled or the command is configured for non-interactive execution.

To skip confirmation:

```bash
az group delete \
  --name rg-webapp-dev-eus \
  --yes
```

To wait for deletion to finish:

```bash
az group wait \
  --name rg-webapp-dev-eus \
  --deleted
```

Deletion is not a substitute for a backup strategy. Back up important data and verify recovery requirements before removing a resource group.

# 🗁 Resource Locks

Resource locks help prevent accidental deletion or modification of important Azure resources.

Azure supports two common lock levels:

| Lock | Behavior |
|---|---|
| CanNotDelete | Prevents deletion but allows modification |
| ReadOnly | Prevents modification and deletion |

Create a deletion lock on a resource group:

```bash
az lock create \
  --name production-delete-lock \
  --lock-type CanNotDelete \
  --resource-group rg-webapp-prod-eus
```

List locks:

```bash
az lock list \
  --resource-group rg-webapp-prod-eus \
  --output table
```

Delete a lock:

```bash
az lock delete \
  --name production-delete-lock \
  --resource-group rg-webapp-prod-eus
```

A resource lock at resource group scope applies to resources within that scope. An authorized administrator may remove the lock before performing a protected operation.

Locks do not replace RBAC, backups, or change-management processes.

# 🗁 Role-Based Access Control at Resource Group Scope

Azure RBAC allows administrators to grant users and applications permissions at different scopes.

A role assignment at resource group scope can provide access to all applicable resources within that group.

Example: assign the Contributor role to a user:

```bash
az role assignment create \
  --assignee user@example.com \
  --role Contributor \
  --resource-group rg-webapp-dev-eus
```

List role assignments:

```bash
az role assignment list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

Common built-in roles:

| Role | Purpose |
|---|---|
| Owner | Manage resources and access permissions |
| Contributor | Manage resources without granting access to others |
| Reader | View resources without modifying them |
| User Access Administrator | Manage access to Azure resources |

Use the principle of least privilege. Grant only the permissions required for each user, group, or service principal.

# 🗁 Resource Groups and Azure Policy

Azure Policy provides governance controls for Azure resources.

Policies can be assigned at resource group scope to enforce organizational requirements.

Examples include:

* Restricting deployments to approved regions.
* Requiring specific tags.
* Restricting permitted resource types.
* Enforcing security configurations.
* Auditing non-compliant resources.

The following diagram illustrates a simplified governance workflow:

```mermaid
flowchart TD
    A["Administrator"] --> B["Assign Azure Policy"]
    B --> C["Resource Group"]
    C --> D["Resource Deployment"]
    D --> E{"Policy Evaluation"}
    E -->|Compliant| F["Deployment Allowed"]
    E -->|Non-compliant| G["Audit, Deny or Modify"]
```

The actual result depends on the policy definition and its effect, such as `Audit`, `Deny`, `Modify`, or `DeployIfNotExists`.

# 🗁 Resource Group Deployment Using ARM Templates

Azure Resource Manager templates define infrastructure as code.

A resource group deployment can create or update resources inside an existing resource group.

Example deployment command:

```bash
az deployment group create \
  --resource-group rg-webapp-dev-eus \
  --template-file main.bicep
```

You can also validate a deployment before executing it:

```bash
az deployment group validate \
  --resource-group rg-webapp-dev-eus \
  --template-file main.bicep
```

For a deployment preview, use a What-If operation:

```bash
az deployment group what-if \
  --resource-group rg-webapp-dev-eus \
  --template-file main.bicep
```

These commands help identify configuration problems and understand the expected changes before deployment.

# 🗁 Cross-Resource Group Dependencies

Resources in different resource groups can work together.

For example:

```mermaid
flowchart TD
    A["Subscription"] --> B["rg-application-prod"]
    A --> C["rg-network-shared"]
    A --> D["rg-security-shared"]

    B --> E["App Service"]
    B --> F["Application Database"]

    C --> G["Virtual Network"]
    C --> H["Network Security Group"]

    D --> I["Key Vault"]
    D --> J["Security Monitoring"]

    E --> G
    E --> I
    F --> I
```

Separating shared resources can improve ownership and lifecycle management, but it introduces additional considerations:

* Resource dependencies must be configured correctly.
* Permissions must cover the required resource scopes.
* Network connectivity must be configured appropriately.
* Deleting one resource group must not unintentionally disrupt workloads in another.

# 🗁 Common Resource Group Problems

**Resource group creation fails**

Possible causes:

* Insufficient permissions.
* Invalid resource group name.
* Subscription restrictions.
* Invalid or unsupported location.

Useful commands:

```bash
az account show
az account list --output table
az group list --output table
```

**Cannot delete a resource group**

Possible causes:

* A resource lock exists.
* The user lacks deletion permissions.
* A resource has a dependency or deletion restriction.
* A resource provider operation is still running.

Inspect locks:

```bash
az lock list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

Inspect resources:

```bash
az resource list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

**Cannot deploy a resource**

Possible causes:

* The deployment identity lacks permissions.
* Azure Policy denies the deployment.
* The requested resource type is unavailable in the selected region.
* Required resource providers are not registered.
* The deployment template contains invalid configuration.

Inspect deployment operations:

```bash
az deployment group list \
  --resource-group rg-webapp-dev-eus \
  --output table
```

Inspect deployment details:

```bash
az deployment group show \
  --resource-group rg-webapp-dev-eus \
  --name DEPLOYMENT_NAME
```

# 🗁 Best Practices

* Use descriptive and consistent resource group names.
* Organize resources according to application ownership and lifecycle.
* Separate production and non-production environments.
* Use tags for cost allocation, ownership, and governance.
* Apply RBAC using the principle of least privilege.
* Use Azure Policy to enforce organizational standards.
* Protect critical resource groups with appropriate resource locks.
* Avoid placing unrelated workloads in the same resource group.
* Review dependencies before deleting a resource group.
* Use Bicep or ARM templates for repeatable deployments.
* Keep shared infrastructure separate when it has an independent lifecycle.
* Monitor resource group deployments and operational changes.
* Maintain backups independently of resource group organization.

# 🗁 Practical Lab: Create and Manage a Resource Group

In this lab, you will create a resource group, apply tags, inspect its properties, and practice resource group management.

**Step 1: Authenticate**

```bash
az login
```

**Step 2: Select a subscription**

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

**Step 3: Create a resource group**

```bash
az group create \
  --name rg-hands-on-dev \
  --location eastus
```

**Step 4: Add tags**

```bash
az group update \
  --name rg-hands-on-dev \
  --set tags.Environment=Development \
        tags.Owner=Engineering \
        tags.Project=HandsOnNotes
```

**Step 5: Inspect the resource group**

```bash
az group show \
  --name rg-hands-on-dev \
  --output json
```

**Step 6: List resource groups**

```bash
az group list --output table
```

**Step 7: Inspect its resources**

```bash
az resource list \
  --resource-group rg-hands-on-dev \
  --output table
```

**Step 8: Create a deletion lock**

```bash
az lock create \
  --name lab-delete-lock \
  --lock-type CanNotDelete \
  --resource-group rg-hands-on-dev
```

**Step 9: Inspect the lock**

```bash
az lock list \
  --resource-group rg-hands-on-dev \
  --output table
```

**Step 10: Remove the lock and clean up**

```bash
az lock delete \
  --name lab-delete-lock \
  --resource-group rg-hands-on-dev
```

After confirming that the resource group contains no required resources, delete it:

```bash
az group delete \
  --name rg-hands-on-dev \
  --yes
```

# 🗁 Knowledge Check

1. What is an Azure Resource Group?
2. Can resources inside one resource group exist in different Azure regions?
3. What is the difference between a resource group's location and a resource's location?
4. Can an Azure resource belong to multiple resource groups simultaneously?
5. What happens when a resource group is deleted?
6. What is the purpose of Azure resource tags?
7. Do resource group tags automatically propagate to resources?
8. What is the difference between `CanNotDelete` and `ReadOnly` locks?
9. How does RBAC at resource group scope affect access?
10. What is the purpose of Azure Policy?
11. Why should production and development resources often be separated?
12. How can you inspect the resources inside a resource group using Azure CLI?

# 🗁 Summary

Azure Resource Groups provide a logical management boundary for organizing Azure resources.

They support resource organization, access control, governance, tagging, deployment management, and lifecycle operations.

Understanding resource groups is essential for managing Azure infrastructure effectively. They also provide the foundation for working with Azure subscriptions, compute services, storage, networking, databases, and infrastructure as code.

# 🗁 Official Documentation

* [Azure Resource Manager Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
* [Manage Azure Resource Groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)
* [Azure CLI Resource Group Commands](https://learn.microsoft.com/en-us/cli/azure/group)
* [Azure PowerShell Resource Groups](https://learn.microsoft.com/en-us/powershell/module/az.resources/)
* [Apply Resource Locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
* [Azure Resource Tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
* [Azure Role-Based Access Control](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

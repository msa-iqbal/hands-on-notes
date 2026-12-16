# Azure Portal

The **Azure Portal** is Microsoft's web-based management interface for creating, configuring, monitoring, and managing Azure resources.

It provides a graphical user interface (GUI) for interacting with Azure services without requiring users to execute command-line instructions.

Through the Azure Portal, administrators and developers can manage virtual machines, storage accounts, databases, networking, identity, security, monitoring, and other cloud services.

The portal is built on Azure Resource Manager (ARM), which provides a consistent management layer for Azure resources.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the Azure Portal and its architecture.
* Navigate the Azure Portal interface.
* Understand dashboards, menus, and resource blades.
* Create and manage Azure resources through the portal.
* Use Azure Resource Manager for resource management.
* Configure portal dashboards and favorites.
* Monitor resources and review deployment activity.
* Understand Azure Portal security and access management.
* Troubleshoot common portal problems.

# 🗁 What Is the Azure Portal?

The Azure Portal is a browser-based application used to manage Azure infrastructure and services.

It provides access to:

* Virtual Machines.
* Virtual Networks.
* Storage Accounts.
* Azure SQL Database.
* App Services.
* Azure Kubernetes Service.
* Microsoft Entra ID.
* Azure Monitor.
* Azure Key Vault.
* Azure Resource Groups.
* Cost Management.

Official portal:

[https://portal.azure.com/](https://portal.azure.com/)

# 🗁 Azure Portal Architecture

The Azure Portal communicates with Azure management services through authenticated management APIs.

Azure Resource Manager acts as the management layer that processes resource management operations.

```mermaid
flowchart TD
    A["Administrator or Developer"] --> B["Web Browser"]
    B --> C["Azure Portal"]
    C --> D["Microsoft Entra ID Authentication"]
    D --> E["Azure Resource Manager"]
    E --> F["Azure Resource Providers"]
    F --> G["Virtual Machines"]
    F --> H["Storage Accounts"]
    F --> I["Virtual Networks"]
    F --> J["Databases"]
```

The portal provides the graphical interface, while Azure Resource Manager and resource providers perform the underlying management operations.

# 🗁 Accessing the Azure Portal

Follow these steps:

1. Open a supported web browser.
2. Navigate to [https://portal.azure.com/](https://portal.azure.com/).
3. Select **Sign in**.
4. Enter your Microsoft account or organizational account credentials.
5. Complete any required authentication steps.
6. Select the appropriate tenant and subscription if multiple are available.
7. Wait for the Azure Portal dashboard to load.

After authentication, the portal displays the services and resources available to your account.

# 🗁 Understanding the Azure Portal Interface

The Azure Portal provides several navigation and management areas.

```mermaid
flowchart TD
    A["Microsoft Azure Portal"] --> B["Azure Portal Dashboard"]

    B --> C["Resource Groups"]
    B --> D["Virtual Machines"]
    B --> E["Storage Accounts"]
    B --> F["Networking"]
    B --> G["Microsoft Entra ID"]
    B --> H["Key Vault"]
    B --> I["Monitor"]

    C --> J["Organize Azure Resources"]
    D --> K["Manage Virtual Infrastructure"]
    E --> L["Manage Cloud Storage"]
    F --> M["Configure Network Services"]
    G --> N["Manage Identities and Access"]
    H --> O["Manage Secrets and Keys"]
    I --> P["Monitor Resource Health"]

    J --> Q["Azure Cloud Resource Management"]
    K --> Q
    L --> Q
    M --> Q
    N --> Q
    O --> Q
    P --> Q
```

Important interface components include:

| Component | Purpose |
|---|---|
| Global Search | Find Azure services, resources, documentation, and marketplace items |
| Navigation Menu | Access portal services and management sections |
| Dashboard | Display customized resource information |
| Resource Groups | Organize and manage Azure resources |
| All Services | Browse available Azure services |
| Notifications | Display deployment and operation notifications |
| Settings | Configure portal preferences |
| Cloud Shell | Execute Azure CLI or PowerShell commands |
| Directory and Subscription Filter | Select the tenant and subscriptions to work with |

The portal interface can evolve as Microsoft updates its design and features.

# 🗁 Global Search

Global Search allows users to locate Azure resources and services quickly.

Examples of search terms:

```text
Virtual Machines
Storage Accounts
Resource Groups
Azure SQL
Microsoft Entra ID
Key Vault
Azure Monitor
```

Search can also help locate existing resources by name.

A typical workflow:

```mermaid
flowchart TD
    A["Open Azure Portal"] --> B["Select Global Search"]
    B --> C["Enter Resource or Service Name"]
    C --> D["Review Search Results"]
    D --> E["Open Required Resource"]
    E --> F["Manage Resource"]
```

# 🗁 Navigation Menu

The navigation menu provides shortcuts to commonly used Azure services.

Typical sections include:

* Home.
* All Services.
* Resource Groups.
* All Resources.
* Dashboard.
* Azure Monitor.
* Cost Management.
* Microsoft Entra ID.
* Subscriptions.

The available menu items depend on portal configuration and account permissions.

# 🗁 All Services

The **All Services** section provides access to Azure services grouped by category.

Common service categories include:

| Category | Examples |
|---|---|
| Compute | Virtual Machines, App Service, AKS |
| Networking | Virtual Networks, Load Balancer, VPN Gateway |
| Storage | Storage Accounts, Azure Files |
| Databases | Azure SQL, Cosmos DB |
| Security | Key Vault, Defender for Cloud |
| Identity | Microsoft Entra ID |
| Monitoring | Azure Monitor, Log Analytics |

Use All Services when you know the service category but do not remember its exact portal location.

# 🗁 Azure Portal Dashboards

Dashboards provide a customizable view of important Azure resources and operational information.

A dashboard can contain tiles representing:

* Virtual machines.
* Resource groups.
* Monitoring metrics.
* Service health.
* Cost information.
* Application performance.
* Deployment status.

Example dashboard architecture:

```mermaid
flowchart TD
    A["Azure Portal Dashboard"] --> B["Compute Overview"]
    A --> C["Networking Overview"]
    A --> D["Storage Overview"]
    A --> E["Monitoring Overview"]
    A --> F["Cost Overview"]

    B --> G["Virtual Machines"]
    C --> H["Virtual Networks"]
    D --> I["Storage Accounts"]
    E --> J["Azure Monitor"]
    F --> K["Cost Management"]
```

# 🗁 Creating a Dashboard

To create a dashboard:

1. Open the Azure Portal.
2. Navigate to **Dashboard**.
3. Select the option to create a new dashboard.
4. Choose a dashboard layout.
5. Add supported tiles from available services.
6. Arrange the tiles according to your requirements.
7. Rename the dashboard.
8. Save the dashboard.

Dashboards can help administrators monitor frequently used resources from one location.

# 🗁 Dashboard Tiles

A tile is an individual dashboard component that displays information about a resource or service.

Examples:

* Virtual Machine status.
* Resource group information.
* Monitoring metrics.
* Service Health information.
* Cost analysis.
* Application performance.

Tiles may provide shortcuts to the underlying Azure resource.

# 🗁 Favorites

Favorites provide quick access to frequently used Azure services.

Examples:

```text
Resource Groups
Virtual Machines
Storage Accounts
Azure Monitor
Microsoft Entra ID
Cost Management
```

To add a service to favorites:

1. Search for the required service.
2. Open its service page.
3. Locate the favorite or pin option where available.
4. Add the service to your favorites.
5. Access it later through the portal navigation.

Favorites reduce repetitive navigation.

# 🗁 Resource Management Through the Portal

Azure Portal provides graphical workflows for creating and managing resources.

A typical resource creation process includes:

```mermaid
flowchart TD
    A["Open Azure Portal"] --> B["Select Create a Resource"]
    B --> C["Choose Azure Service"]
    C --> D["Configure Resource Settings"]
    D --> E["Review Configuration"]
    E --> F["Validate Deployment"]
    F --> G["Create Resource"]
    G --> H["Monitor Deployment"]
    H --> I["Open Resource"]
```

Common configuration settings include:

* Subscription.
* Resource Group.
* Resource Name.
* Region.
* Resource SKU.
* Networking.
* Security.
* Monitoring.
* Tags.

The exact settings depend on the selected Azure service.

# 🗁 Creating a Resource Group Through the Portal

A resource group provides a logical container for Azure resources.

To create one:

1. Search for **Resource groups**.
2. Open the Resource Groups service.
3. Select **Create**.
4. Choose a subscription.
5. Enter the resource group name.
6. Select the resource group location.
7. Add optional tags.
8. Review the configuration.
9. Select **Create**.

Example:

```text
Resource Group: rg-webapp-dev
Region: East US

Tags:
    Environment = Development
    Owner = Engineering
```

# 🗁 Deploying a Virtual Machine Through the Portal

Virtual Machines can be created through a graphical configuration wizard.

```mermaid
flowchart TD
    A["Azure Portal"] --> B["Create Virtual Machine"]

    B --> C["Basics"]
    B --> D["Disks"]
    B --> E["Networking"]
    B --> F["Management"]
    B --> G["Monitoring"]
    B --> H["Advanced"]

    C --> I["Subscription and Resource Group"]
    C --> J["VM Name and Region"]
    C --> K["Image and VM Size"]
    C --> L["Administrator Account"]

    D --> M["OS and Data Disks"]
    E --> N["Virtual Network and Subnet"]
    E --> O["Public IP and Network Security Group"]
    F --> P["Identity and Auto-Shutdown"]
    G --> Q["Boot Diagnostics"]
    H --> R["Extensions and Custom Data"]

    I --> S["Review and Validate"]
    J --> S
    K --> S
    L --> S
    M --> S
    N --> S
    O --> S
    P --> S
    Q --> S
    R --> S

    S --> T["Create Virtual Machine"]
    T --> U["Running Azure VM"]
```

General workflow:

1. Search for **Virtual Machines**.
2. Open the Virtual Machines service.
3. Select **Create**.
4. Choose **Azure virtual machine**.
5. Select the subscription.
6. Select an existing resource group or create one.
7. Enter the virtual machine name.
8. Select the region.
9. Choose an availability option.
10. Select the operating system image.
11. Choose the virtual machine size.
12. Configure administrator authentication.
13. Configure disks.
14. Configure networking.
15. Review monitoring and security settings.
16. Validate the configuration.
17. Deploy the virtual machine.

The selected image, size, and configuration determine the resulting virtual machine capabilities and cost.

# 🗁 Resource Overview Blade

When you open an Azure resource, the portal displays its management interface.

This interface is commonly called a resource blade.

A resource blade provides access to:

* Overview.
* Activity Log.
* Access Control (IAM).
* Tags.
* Resource configuration.
* Monitoring.
* Networking.
* Security.
* Resource-specific settings.

The available sections depend on the resource type.

For example, a virtual machine blade includes operating system, size, networking, disks, and monitoring information.

# 🗁 Resource Activity Log

The Activity Log records subscription-level management events and other supported events related to Azure resources.

Examples include:

* Resource creation.
* Resource deletion.
* Configuration updates.
* Role assignment changes.
* Deployment operations.

To inspect activity:

1. Open the Azure Portal.
2. Navigate to the required resource or subscription.
3. Select **Activity Log**.
4. Choose a time range.
5. Apply filters.
6. Open an event to inspect its details.

The Activity Log is useful for auditing administrative changes and troubleshooting management operations.

# 🗁 Access Control (IAM)

Access Control (IAM) allows administrators to manage permissions through Azure Role-Based Access Control.

RBAC controls what users, groups, service principals, and managed identities can do at a particular scope.

Common built-in roles include:

| Role | Description |
|---|---|
| Owner | Manage resources and assign access |
| Contributor | Manage resources without assigning access |
| Reader | View resources |
| User Access Administrator | Manage access permissions |

To assign a role:

1. Open the required resource or resource group.
2. Select **Access Control (IAM)**.
3. Select **Add**.
4. Choose **Add role assignment**.
5. Select the required role.
6. Select the user, group, or service principal.
7. Review the assignment.
8. Save the role assignment.

```mermaid
flowchart TD
    A["Azure Resource"] --> B["Access Control (IAM)"]
    B --> C["Select Role"]
    C --> D["Select User or Group"]
    D --> E["Assign Role"]
    E --> F["Access Granted at Scope"]
```

Always follow the principle of least privilege.

# 🗁 Azure Portal and Azure Resource Manager

Azure Portal uses Azure Resource Manager to manage resources.

Azure Resource Manager provides a consistent management interface for:

* Creating resources.
* Updating configurations.
* Deleting resources.
* Managing deployments.
* Applying access control.
* Enforcing governance policies.

The portal is one of several interfaces for managing Azure resources.

Other interfaces include:

* Azure CLI.
* Azure PowerShell.
* ARM Templates.
* Bicep.
* REST APIs.
* SDKs.

All of these can interact with Azure management services.

# 🗁 Azure Cloud Shell

Azure Cloud Shell is a browser-accessible command-line environment integrated into the Azure Portal.

It supports:

* Azure CLI using Bash.
* Azure PowerShell.

```mermaid
flowchart TD
    A["Microsoft Azure Portal"] --> B["Azure Cloud Shell"]

    B --> C["Bash"]
    B --> D["PowerShell"]

    C --> E["Azure CLI"]
    D --> F["Azure PowerShell"]

    E --> G["Manage Azure Resources"]
    F --> G

    G --> H["Virtual Machines"]
    G --> I["Storage Accounts"]
    G --> J["Virtual Networks"]
    G --> K["Resource Groups"]

    H --> L["Cloud Resource Automation"]
    I --> L
    J --> L
    K --> L

    B --> M["Persistent Cloud Storage"]
    B --> N["Preauthenticated Azure Session"]
```

Cloud Shell provides a convenient way to execute commands without installing Azure CLI or Azure PowerShell locally.

Open Cloud Shell:

1. Sign in to the Azure Portal.
2. Select the Cloud Shell icon in the portal toolbar.
3. Choose Bash or PowerShell.
4. Complete the initial storage configuration if requested.
5. Start executing commands.

Example Azure CLI commands:

```bash
az account show
```

```bash
az group list --output table
```

```bash
az vm list --output table
```

Cloud Shell provides a persistent file environment through its associated storage configuration.

# 🗁 Azure Portal Settings

The portal provides settings for customizing the user experience.

Common settings include:

* Directory and subscription selection.
* Language and regional preferences.
* Appearance.
* Startup behavior.
* Dashboard configuration.
* Portal notifications.
* Accessibility options.

These settings help administrators customize the portal for their working environment.

# 🗁 Directory and Subscription Filtering

Users may have access to multiple Microsoft Entra tenants and Azure subscriptions.

The directory and subscription filter helps select which resources should appear in the portal.

Example:

```text
Directory: Contoso Organization

Subscriptions:
    Development Subscription
    Testing Subscription
    Production Subscription
```

A user may have different permissions in each subscription.

Selecting the wrong subscription can cause confusion when searching for resources or creating new deployments.

# 🗁 Azure Portal Notifications

The notification area displays messages about Azure operations.

Examples include:

* Resource deployment completed.
* Resource deployment failed.
* Virtual machine operation completed.
* Configuration update succeeded.
* Subscription-related notifications.

Notifications provide quick feedback about management operations.

For detailed troubleshooting, inspect the relevant resource's deployment history, Activity Log, or diagnostic information.

# 🗁 Monitoring Resources Through the Portal

Azure Portal integrates with Azure Monitor and related services.

Administrators can use portal monitoring features to inspect:

* CPU utilization.
* Memory metrics where supported.
* Network activity.
* Storage metrics.
* Application performance.
* Diagnostic logs.
* Alerts.
* Service health.

Monitoring capabilities depend on the resource type and the diagnostic configuration.

A simplified monitoring workflow:

```mermaid
flowchart TD
    A["Azure Resource"] --> B["Azure Monitor"]
    B --> C["Metrics"]
    B --> D["Logs"]
    B --> E["Alerts"]
    C --> F["Dashboards"]
    D --> F
    E --> G["Notifications and Actions"]
```

# 🗁 Azure Portal Cost Management

Cost Management provides tools for analyzing Azure spending.

Through the portal, administrators can:

* Review subscription costs.
* Analyze spending by resource.
* Filter costs by resource group.
* Examine cost trends.
* Create budgets.
* Configure cost alerts.
* Identify potential optimization opportunities.

To access cost information:

1. Open the Azure Portal.
2. Search for **Cost Management**.
3. Open Cost Management.
4. Select the required subscription or scope.
5. Open Cost Analysis.
6. Choose a date range.
7. Group or filter the results.

Cost information may be delayed depending on the service and billing data processing.

# 🗁 Azure Portal Security

The Azure Portal provides access to sensitive infrastructure management operations.

Security should include:

* Strong authentication.
* Multifactor authentication.
* Conditional Access where appropriate.
* Role-Based Access Control.
* Least-privilege permissions.
* Privileged Identity Management where applicable.
* Audit logging.
* Secure administrator accounts.

Microsoft Entra ID provides identity and authentication capabilities for accessing the portal.

Azure RBAC determines which management operations an authenticated identity can perform.

# 🗁 Azure Portal vs Azure CLI vs Azure PowerShell

Azure provides several management interfaces.

| Feature | Azure Portal | Azure CLI | Azure PowerShell |
|---|---|---|---|
| Interface | Graphical | Command-line | PowerShell |
| Automation | Limited manual workflows | Excellent | Excellent |
| Interactive management | Excellent | Good | Good |
| Scripting | Not primary | Shell scripting | PowerShell scripting |
| Resource deployment | Supported | Supported | Supported |
| Best suited for | Visual administration | Cross-platform automation | PowerShell-based administration |

Choose the interface according to the task.

For example:

* Use Azure Portal for visual configuration and exploration.
* Use Azure CLI for shell-based automation.
* Use Azure PowerShell for PowerShell administration.
* Use Bicep or ARM templates for repeatable infrastructure deployments.

# 🗁 Common Azure Portal Problems

**Cannot sign in**

Possible causes:

* Incorrect credentials.
* Authentication requirements not completed.
* Account restrictions.
* Conditional Access policies.
* Tenant access problems.

Troubleshooting:

1. Verify the account.
2. Confirm the correct directory.
3. Complete required authentication.
4. Check organizational access policies.
5. Review relevant sign-in logs if authorized.

**Resource is not visible**

Possible causes:

* Wrong directory selected.
* Wrong subscription selected.
* Insufficient Reader permissions.
* Incorrect resource filters.
* Resource does not exist.

Troubleshooting:

1. Check the selected directory.
2. Open the subscription filter.
3. Confirm the subscription is enabled.
4. Verify resource group and resource permissions.
5. Search using the exact resource name.

**Deployment fails**

Possible causes:

* Insufficient permissions.
* Invalid configuration.
* Resource quota limitations.
* Regional availability restrictions.
* Azure Policy restrictions.
* Resource provider registration problems.

Troubleshooting:

1. Open the deployment notification.
2. Inspect the deployment details.
3. Review the error message.
4. Check the Activity Log.
5. Validate the resource configuration.
6. Review quotas and policies.
7. Retry after correcting the underlying problem.

**Portal page does not load correctly**

Possible causes:

* Browser cache problems.
* Browser extensions.
* Network connectivity.
* Temporary portal service issues.

Troubleshooting:

1. Refresh the page.
2. Open the portal in a private browsing window.
3. Check browser compatibility.
4. Review network connectivity.
5. Check Azure Service Health.

# 🗁 Best Practices

* Use the correct directory and subscription before managing resources.
* Organize resources using meaningful resource groups.
* Use consistent naming conventions.
* Apply appropriate tags.
* Assign permissions through RBAC.
* Use multifactor authentication and organizational identity controls.
* Avoid granting unnecessary administrative permissions.
* Monitor important resources through Azure Monitor.
* Review Activity Logs when investigating changes.
* Use Cloud Shell for quick command-line operations.
* Use infrastructure as code for repeatable deployments.
* Review cost information regularly.
* Protect production resources through appropriate governance controls.
* Verify deployment settings before creating expensive resources.

# 🗁 Practical Lab: Explore the Azure Portal

In this lab, you will explore the Azure Portal and inspect an existing resource group.

**Step 1: Open the portal**

Navigate to:

[https://portal.azure.com/](https://portal.azure.com/)

**Step 2: Sign in**

Authenticate using your Azure account.

**Step 3: Verify the directory**

Open the directory and subscription filter and confirm the intended tenant.

**Step 4: Explore global search**

Search for:

```text
Resource Groups
```

**Step 5: Open a resource group**

Select an existing resource group or create a new development resource group.

**Step 6: Inspect the overview**

Review:

* Resource group name.
* Subscription.
* Location.
* Tags.
* Resources.

**Step 7: Explore Access Control (IAM)**

Inspect the role assignments available to your account.

Do not change permissions unless you have the required authorization.

**Step 8: Explore Activity Log**

Review recent management operations.

**Step 9: Open Cloud Shell**

Select Bash and execute:

```bash
az account show --output table
```

Then execute:

```bash
az group list --output table
```

**Step 10: Explore Cost Management**

Open Cost Management and inspect the cost information available for your subscription.

**Step 11: Customize your dashboard**

Add a useful resource or monitoring tile to your dashboard if the selected service supports it.

**Step 12: Document your findings**

Record the portal sections you explored and explain which management interface you would choose for different administrative tasks.

# 🗁 Knowledge Check

1. What is the Azure Portal?
2. What is Azure Resource Manager?
3. How does the portal communicate with Azure management services?
4. What is the purpose of Global Search?
5. What is an Azure Portal dashboard?
6. What are dashboard tiles?
7. What is a resource blade?
8. What information can be found in the Activity Log?
9. What is Access Control (IAM)?
10. What is the purpose of Azure Cloud Shell?
11. Which command-line environments are supported by Cloud Shell?
12. What is the purpose of directory and subscription filtering?
13. How does Azure Portal integrate with Azure Monitor?
14. What can Cost Management help administrators understand?
15. What is the difference between Azure Portal, Azure CLI, and Azure PowerShell?

# 🗁 Summary

Azure Portal is a graphical management interface for administering Azure infrastructure and services.

It provides centralized access to resource creation, configuration, monitoring, access control, governance, and cost management.

Understanding the portal interface makes it easier to explore Azure services and manage cloud infrastructure.

For professional administration, combine Azure Portal with Azure CLI, Azure PowerShell, and infrastructure-as-code tools to build repeatable and maintainable cloud environments.

# 🗁 Official Documentation

* [Azure Portal Documentation](https://learn.microsoft.com/en-us/azure/azure-portal/)
* [Azure Portal Overview](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-overview)
* [Create and Manage Azure Dashboards](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-dashboards)
* [Azure Cloud Shell](https://learn.microsoft.com/en-us/azure/cloud-shell/overview)
* [Azure Resource Manager Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
* [Azure Role-Based Access Control](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
* [Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview)
* [Microsoft Cost Management](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management)

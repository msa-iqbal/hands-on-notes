# Azure Activity Log

Azure Activity Log is a platform-level log that records subscription-level control-plane events occurring within Azure.

It provides visibility into operations performed on Azure resources, including:

* Resource creation.
* Resource deletion.
* Resource configuration changes.
* Resource deployment operations.
* Role assignment changes.
* Administrative operations.
* Service health events.
* Policy-related events.

Activity Log helps administrators understand what happened to Azure resources, when an operation occurred, and which identity initiated it.

It is particularly useful for auditing, troubleshooting, security investigations, and operational monitoring.

# 🗁 What Is Azure Activity Log?

Azure Activity Log records events associated with operations performed on Azure resources through the Azure Resource Manager control plane.

For example, when an administrator creates a virtual machine, Azure records an event describing the resource operation.

An Activity Log record can contain information such as:

* Event timestamp.
* Event category.
* Operation name.
* Operation status.
* Resource ID.
* Resource group.
* Subscription ID.
* Caller identity.
* Correlation ID.
* Event properties.

Activity Log is collected automatically by the Azure platform. Users do not need to install an agent to enable the basic subscription Activity Log.

# 🗁 Control Plane vs Data Plane

Understanding the difference between control-plane and data-plane operations is important.

**Control-plane operations** manage Azure resources and their configuration.

Examples:

* Creating a virtual machine.
* Deleting a storage account.
* Updating a virtual network.
* Assigning an Azure role.
* Changing resource configuration.

**Data-plane operations** interact with the data or functionality hosted by a resource.

Examples:

* Reading a blob.
* Uploading a file.
* Executing a database query.
* Reading a message from a queue.

Azure Activity Log primarily records control-plane operations. Data-plane activities generally require resource-specific logging or diagnostic configuration.

```mermaid
flowchart TD
    A["Azure Resource"] --> B["Control Plane"]
    A --> C["Data Plane"]

    B --> D["Resource Management Operations"]
    D --> E["Azure Activity Log"]

    C --> F["Data Access Operations"]
    F --> G["Resource-Specific Logs"]
    G --> H["Diagnostic Settings"]
```

# 🗁 Activity Log Categories

Azure Activity Log events are organized into categories.

| Category | Description | Examples |
|---|---|---|
| Administrative | Resource management operations | Create, update, delete |
| Service Health | Azure service health events | Service incidents and maintenance |
| Resource Health | Changes in resource health | Available, unavailable, degraded |
| Alert | Alert-related events | Alert activation |
| Autoscale | Autoscaling operations | Scale-out and scale-in |
| Recommendation | Recommendation-related events | Operational recommendations |
| Policy | Policy evaluation and compliance events | Policy-related changes |

The categories and event details available depend on the Azure service and event type.

# 🗁 Administrative Events

Administrative events describe operations performed against Azure resources.

Examples include:

* Microsoft.Compute/virtualMachines/write
* Microsoft.Compute/virtualMachines/delete
* Microsoft.Network/virtualNetworks/write
* Microsoft.Storage/storageAccounts/write
* Microsoft.Authorization/roleAssignments/write

An administrative event can help answer:

* Who created a resource?
* Who deleted a virtual machine?
* When was a network configuration modified?
* Which operation failed?
* Which resource group was affected?

Administrative events are especially important for infrastructure auditing.

# 🗁 Activity Log Record Structure

An Activity Log record contains fields that describe the event.

Important fields include:

| Field | Description |
|---|---|
| `eventTimestamp` | Time when the event occurred |
| `category` | Event category |
| `operationName` | Operation associated with the event |
| `status` | Event status |
| `resourceId` | Resource associated with the event |
| `resourceGroupName` | Resource group containing the resource |
| `subscriptionId` | Subscription associated with the event |
| `caller` | Identity that initiated the operation |
| `correlationId` | Identifier used to correlate related operations |
| `level` | Event severity level |
| `properties` | Additional event-specific information |

The exact fields and available details vary between event types.

# 🗁 Activity Log Workflow

The following diagram illustrates a typical control-plane operation and its associated Activity Log record.

```mermaid
sequenceDiagram
    actor Admin as Administrator
    participant ARM as Azure Resource Manager
    participant Resource as Azure Resource Provider
    participant Log as Azure Activity Log

    Admin->>ARM: Request resource modification
    ARM->>Resource: Execute operation
    Resource-->>ARM: Operation result
    ARM->>Log: Record control-plane event
    ARM-->>Admin: Return operation result
```

Activity Log provides an audit trail of platform control-plane operations. It is not a complete record of every application or data-access operation.

# 🗁 Viewing Activity Log in Azure Portal

You can inspect Activity Log events through the Azure portal.

Steps:

1. Sign in to the Azure portal.
2. Search for **Monitor**.
3. Open Azure Monitor.
4. Select **Activity Log**.
5. Select the required subscription.
6. Choose a time range.
7. Apply filters such as resource group, resource, category, status, or operation.
8. Open an event to inspect its details.

You can also access Activity Log from supported subscription and resource-management interfaces.

# 🗁 Filtering Activity Log Events

Filtering helps narrow down events during investigations.

Common filters include:

* Subscription.
* Time range.
* Event category.
* Resource group.
* Resource.
* Operation name.
* Event status.
* Caller.

For example, an administrator investigating an unexpected virtual machine deletion can filter for:

* Administrative category.
* Virtual machine resource type.
* Delete operation.
* Relevant time range.

This reduces unrelated events and makes investigation faster.

# 🗁 Querying Activity Log with Azure CLI

Azure CLI provides commands for retrieving Activity Log events.

### 🖆 List Recent Events

```bash
az monitor activity-log list \
  --offset 24h \
  --output table
```

This retrieves events from the previous 24 hours.

### 🖆 Filter by Resource Group

```bash
az monitor activity-log list \
  --resource-group "<RESOURCE_GROUP>" \
  --offset 7d \
  --output table
```

### 🖆 Filter by Status

```bash
az monitor activity-log list \
  --status Failed \
  --offset 7d \
  --output table
```

### 🖆 Filter by Category

```bash
az monitor activity-log list \
  --category Administrative \
  --offset 7d \
  --output table
```

### 🖆 Retrieve Events for a Specific Resource

```bash
az monitor activity-log list \
  --resource-id "<RESOURCE_ID>" \
  --offset 7d \
  --output json
```

### 🖆 Retrieve Events with a Specific Operation

```bash
az monitor activity-log list \
  --namespace Microsoft.Compute \
  --offset 7d \
  --output table
```

Use the appropriate filters for the investigation. Large result sets may require additional filtering and pagination.

# 🗁 Querying Activity Log with PowerShell

Azure PowerShell provides `Get-AzActivityLog` for retrieving Activity Log records.

### 🖆 Connect to Azure

```powershell
Connect-AzAccount
```

### 🖆 Select Subscription

```powershell
Set-AzContext -SubscriptionId "<SUBSCRIPTION_ID>"
```

### 🖆 Retrieve Recent Events

```powershell
Get-AzActivityLog `
    -StartTime (Get-Date).AddDays(-1)
```

### 🖆 Filter Failed Events

```powershell
Get-AzActivityLog `
    -StartTime (Get-Date).AddDays(-7) |
    Where-Object {
        $_.Status.Value -eq "Failed"
    }
```

### 🖆 Filter by Resource Group

```powershell
Get-AzActivityLog `
    -ResourceGroupName "<RESOURCE_GROUP>" `
    -StartTime (Get-Date).AddDays(-7)
```

# 🗁 Exporting Activity Log

Activity Log is retained in Azure for a limited platform-defined period. For longer retention, centralized analysis, or integration with external systems, configure diagnostic settings.

Activity Log can be routed to supported destinations, including:

* Log Analytics workspace.
* Storage account.
* Event Hubs.

```mermaid
flowchart TD
    A["Azure Subscription Activity Log"] --> B["Diagnostic Settings"]
    B --> C["Log Analytics Workspace"]
    B --> D["Storage Account"]
    B --> E["Event Hubs"]

    C --> F["KQL Queries and Alerts"]
    D --> G["Long-Term Archive"]
    E --> H["External SIEM or Processing"]
```

### 🖆 Configure Export Through the Portal

1. Open Azure Monitor.
2. Select Activity Log.
3. Open the diagnostic settings interface.
4. Create a diagnostic setting.
5. Select the required event categories.
6. Choose one or more supported destinations.
7. Save the configuration.

The available categories and destination options depend on the diagnostic setting interface and platform support.

### 🖆 Create an Activity Log Diagnostic Setting with Azure CLI

First, identify the subscription ID.

```bash
az account show \
  --query id \
  --output tsv
```

Create a diagnostic setting that sends selected Activity Log categories to a Log Analytics workspace.

```bash
az monitor diagnostic-settings create \
  --name "activity-log-to-workspace" \
  --resource "<SUBSCRIPTION_RESOURCE_ID>" \
  --workspace "<LOG_ANALYTICS_WORKSPACE_RESOURCE_ID>" \
  --logs '[
    {
      "category": "Administrative",
      "enabled": true
    },
    {
      "category": "Security",
      "enabled": true
    },
    {
      "category": "Policy",
      "enabled": true
    },
    {
      "category": "ServiceHealth",
      "enabled": true
    }
  ]'
```

Replace the resource IDs with actual values. Select categories supported by the subscription's Activity Log diagnostic settings.

You can inspect available categories before configuring the export:

```bash
az monitor diagnostic-settings categories list \
  --resource "<SUBSCRIPTION_RESOURCE_ID>" \
  --output table
```

# 🗁 Activity Log in Log Analytics

When Activity Log data is routed to a Log Analytics workspace, it can be analyzed using KQL.

Depending on the diagnostic configuration and table mode, Activity Log records can be available in the `AzureActivity` table.

### 🖆 Find Recent Administrative Events

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| where CategoryValue == "Administrative"
| project TimeGenerated, OperationNameValue, ActivityStatusValue, Caller, ResourceGroup
| order by TimeGenerated desc
```

### 🖆 Find Failed Operations

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| where ActivityStatusValue == "Failure"
| project TimeGenerated, OperationNameValue, Caller, ResourceId, ResourceGroup
| order by TimeGenerated desc
```

### 🖆 Find Resource Deletion Events

```kusto
AzureActivity
| where TimeGenerated > ago(30d)
| where OperationNameValue contains "delete"
| project TimeGenerated, OperationNameValue, Caller, ResourceId, ActivityStatusValue
| order by TimeGenerated desc
```

### 🖆 Identify Operations by Caller

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| summarize OperationCount = count() by Caller
| order by OperationCount desc
```

### 🖆 Find Changes to a Specific Resource Group

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| where ResourceGroup == "<RESOURCE_GROUP>"
| project TimeGenerated, OperationNameValue, ActivityStatusValue, Caller, ResourceId
| order by TimeGenerated desc
```

Table columns and values can vary with the ingestion schema. Inspect the actual workspace schema when adapting queries.

# 🗁 Activity Log Alerts

Activity Log alerts detect selected subscription-level events and notify administrators when matching events occur.

Examples include:

* A virtual machine is deleted.
* A network security group is modified.
* A role assignment is created.
* An Azure service health incident affects a subscription.
* A resource enters an unexpected state.

An Activity Log alert rule generally contains:

* Subscription or resource scope.
* Event category.
* Conditions and filters.
* Action group.

### 🖆 Example Alert Architecture

```mermaid
flowchart TD
    A["Azure Control-Plane Event"] --> B["Activity Log"]
    B --> C["Activity Log Alert Rule"]
    C --> D{"Matches Conditions?"}
    D -->|No| E["No Alert"]
    D -->|Yes| F["Create Alert"]
    F --> G["Action Group"]
    G --> H["Email Notification"]
    G --> I["Webhook or Automation"]
```

### 🖆 Example: Monitor Resource Deletion

An organization may want to receive a notification whenever a resource is deleted.

A suitable alert rule can use:

* Scope: Subscription.
* Category: Administrative.
* Operation: Resource deletion operation.
* Status: Successful.
* Action group: Infrastructure notification group.

The exact operation name should match the resource provider operation being monitored.

# 🗁 Correlation IDs

A correlation ID helps associate related operations within a larger workflow.

For example, a deployment can generate multiple events involving different resources.

The correlation ID can help investigators identify records belonging to the same operation sequence.

```mermaid
flowchart TD
    A["Deployment Request"] --> B["Resource Group Operation"]
    A --> C["Virtual Network Operation"]
    A --> D["Virtual Machine Operation"]

    B --> E["Related Activity Log Records"]
    C --> E
    D --> E

    F["Shared Correlation ID"] -.-> E
```

Correlation IDs are useful when investigating complex deployments, failed operations, and resource-management workflows.

# 🗁 Activity Log vs Resource Logs

Activity Log and resource logs provide different levels of visibility.

| Characteristic | Activity Log | Resource Logs |
|---|---|---|
| Scope | Subscription-level platform events | Individual resource services |
| Focus | Control-plane operations | Resource-specific operations |
| Examples | Create or delete a VM | Storage access diagnostics |
| Collection | Automatically collected by Azure | Requires supported diagnostic configuration |
| Typical investigation | Who changed a resource? | What happened inside a service? |

For comprehensive monitoring, organizations should use Activity Log together with resource-specific logs and metrics.

# 🗁 Activity Log vs Audit Logs

These logging systems serve different purposes.

**Azure Activity Log** records Azure resource-management operations.

**Microsoft Entra audit logs** record directory-related activities, such as changes to users, groups, applications, and directory settings.

For example:

| Scenario | Relevant Log |
|---|---|
| A virtual machine is deleted | Azure Activity Log |
| A resource group is modified | Azure Activity Log |
| A user account is created | Microsoft Entra audit logs |
| A group membership is changed | Microsoft Entra audit logs |
| A directory application is modified | Microsoft Entra audit logs |

Some identity and authorization operations may also generate Azure Activity Log events when they involve Azure resource management.

# 🗁 Security and Compliance

Activity Log is an important component of an Azure auditing strategy.

Recommended practices:

* Export important Activity Log categories to a centralized destination.
* Retain records according to organizational and regulatory requirements.
* Restrict access to diagnostic settings and exported logs.
* Monitor sensitive administrative operations.
* Configure alerts for critical resource-management changes.
* Review failed operations and unexpected deletions.
* Correlate Activity Log events with identity and security logs.
* Use centralized security monitoring where appropriate.
* Protect exported logs from unauthorized modification or deletion.

Activity Log provides an audit trail, but it should not be treated as a complete record of all user activity or data access.

# 🗁 Practical Lab: Investigate a Resource Modification

This lab demonstrates how to identify who modified an Azure resource.

### 🖆 Prerequisites

* An Azure subscription.
* Permission to view Activity Log events.
* An existing resource group.
* Azure CLI installed.

### 🖆 Step 1: Sign In

```bash
az login
```

### 🖆 Step 2: Select a Subscription

```bash
az account set \
  --subscription "<SUBSCRIPTION_ID>"
```

### 🖆 Step 3: Retrieve Recent Administrative Events

```bash
az monitor activity-log list \
  --category Administrative \
  --offset 7d \
  --output json
```

### 🖆 Step 4: Filter Failed Operations

```bash
az monitor activity-log list \
  --status Failed \
  --offset 7d \
  --output table
```

### 🖆 Step 5: Investigate a Specific Resource

```bash
az monitor activity-log list \
  --resource-id "<RESOURCE_ID>" \
  --offset 7d \
  --output json
```

Review:

* Event timestamp.
* Operation name.
* Caller.
* Status.
* Resource ID.
* Correlation ID.

### 🖆 Step 6: Analyze the Result

Determine:

1. Which operation was performed?
2. When did it happen?
3. Which identity initiated it?
4. Did the operation succeed or fail?
5. Are there related events with the same correlation ID?

### 🖆 Expected Outcome

You should be able to use Activity Log to reconstruct a basic resource-management event and identify the associated caller and operation status.

# 🗁 Troubleshooting

### 🖆 Activity Log Events Are Missing

Possible causes:

* The selected subscription is incorrect.
* The selected time range excludes the event.
* Filters are too restrictive.
* The operation was a data-plane operation rather than a control-plane operation.
* The event is outside the platform retention period.
* The user lacks the required permissions.

Investigation:

1. Verify the active subscription.
2. Expand the time range.
3. Remove filters and search again.
4. Confirm whether the operation should generate an Activity Log event.
5. Check the appropriate resource-specific or identity logs for data-plane or directory activity.
6. Review access permissions.

### 🖆 Events Are Not Appearing in Log Analytics

Possible causes:

* Diagnostic settings are not configured.
* The wrong subscription scope is selected.
* The required categories are disabled.
* The destination workspace is incorrect.
* Ingestion has not completed.
* The query uses an incorrect table or column name.

Investigation:

1. Inspect subscription diagnostic settings.
2. Verify the workspace destination.
3. Confirm the selected categories.
4. Check the workspace schema.
5. Query the `AzureActivity` table after allowing for ingestion time.

### 🖆 Caller Information Is Unexpected

Possible causes:

* An automation identity initiated the operation.
* A service principal performed the action.
* A managed identity executed an automated workflow.
* The operation was initiated by an Azure service.
* A delegated or cross-tenant identity was involved.

Review the caller and related identity records to determine which principal performed the operation.

# 🗁 Best Practices

* Export important Activity Log events for long-term retention.
* Monitor administrative operations affecting critical resources.
* Configure alerts for sensitive operations such as resource deletion and role assignment changes.
* Use Log Analytics for historical investigation and correlation.
* Correlate Activity Log records with Microsoft Entra audit logs.
* Review failed operations regularly.
* Restrict access to monitoring and logging configuration.
* Use correlation IDs when investigating multi-resource operations.
* Distinguish control-plane events from data-plane activity.
* Validate log export and alert delivery periodically.

# 🗁 Knowledge Check

1. What is Azure Activity Log?
2. Which type of operations does Activity Log primarily record?
3. What is the difference between control-plane and data-plane operations?
4. Does Activity Log require an agent for basic collection?
5. What information can the caller field provide?
6. What is a correlation ID?
7. How can Activity Log data be exported?
8. What is the purpose of an Activity Log alert?
9. How does Activity Log differ from resource logs?
10. How does Azure Activity Log differ from Microsoft Entra audit logs?
11. Which Log Analytics table commonly contains exported Activity Log records?
12. Why should organizations configure long-term log retention?

# 🗁 Summary

Azure Activity Log provides visibility into Azure subscription-level control-plane operations.

It helps administrators identify who performed an operation, which resource was affected, when the event occurred, and whether the operation succeeded.

Through Azure Monitor, diagnostic settings, Log Analytics, and Activity Log alerts, organizations can build an effective resource-management auditing and investigation process.

For comprehensive observability, Activity Log should be combined with resource-specific diagnostic logs, application telemetry, and identity audit records.

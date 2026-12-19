# Azure Monitor

Azure Monitor is Microsoft's unified observability platform for collecting, analyzing, and acting on telemetry from Azure resources, applications, virtual machines, containers, and hybrid environments.

It helps administrators, developers, and operations teams understand:

* Whether infrastructure and applications are operating correctly.
* How resources perform under different workloads.
* Where failures and performance bottlenecks occur.
* Whether systems satisfy availability and performance objectives.
* When automated actions or human intervention are required.

Azure Monitor brings together metrics, logs, traces, alerts, dashboards, and diagnostic capabilities.

# 🗁 Why Azure Monitor Matters

Modern cloud environments consist of distributed services, networks, databases, applications, and infrastructure components. Monitoring each component independently makes it difficult to understand the health of the overall system.

Azure Monitor provides a centralized observability foundation.

Common use cases include:

* Monitoring virtual machine CPU, memory-related indicators, disk activity, and network traffic.
* Tracking application response times and failure rates.
* Detecting resource saturation before it causes outages.
* Investigating failed deployments and configuration changes.
* Creating alerts for operational incidents.
* Analyzing historical telemetry to identify performance trends.
* Monitoring hybrid environments that include on-premises infrastructure.

# 🗁 Azure Monitor Architecture

Azure Monitor collects telemetry from multiple sources, processes it, stores it in appropriate data stores, and makes it available for analysis and automated responses.

```mermaid
flowchart TD
    A["Azure Resources"] --> B["Azure Monitor"]
    C["Applications"] --> B
    D["Virtual Machines"] --> B
    E["Containers"] --> B
    F["Hybrid Environments"] --> B

    B --> G["Metrics"]
    B --> H["Logs"]
    B --> I["Traces"]

    G --> J["Metrics Explorer"]
    H --> K["Log Analytics"]
    I --> L["Application Insights"]

    J --> M["Alerts and Visualization"]
    K --> M
    L --> M

    M --> N["Dashboards and Workbooks"]
    M --> O["Automated Actions"]
    M --> P["Operational Investigation"]
```

# 🗁 Core Components

Azure Monitor consists of several integrated capabilities.

| Component | Purpose |
|---|---|
| Metrics | Numerical measurements collected over time |
| Logs | Records containing detailed operational and diagnostic information |
| Traces | Information about request execution across distributed components |
| Alerts | Detect conditions that require attention |
| Log Analytics | Query and analyze log data |
| Workbooks | Create interactive monitoring reports |
| Dashboards | Display important monitoring information |
| Diagnostic settings | Route supported resource logs and metrics to destinations |
| Data collection rules | Configure how supported monitoring data is collected and processed |
| Application Insights | Monitor application performance and behavior |

# 🗁 Metrics

Metrics are numerical values collected at regular intervals to describe the condition or performance of a resource.

Examples include:

* Percentage of CPU utilization.
* Network bytes received and transmitted.
* Disk read and write operations.
* Request count.
* Application response duration.
* Database connection count.

Metrics are particularly useful for identifying trends and evaluating resource performance.

For example, a virtual machine's CPU percentage can help identify whether the machine has sufficient processing capacity.

### 🖆 Metric Dimensions

A metric can contain dimensions that provide additional context.

For example, network traffic metrics may include dimensions representing a network interface or direction.

Dimensions allow monitoring data to be filtered and grouped for more detailed analysis.

### 🖆 Metrics Explorer

Metrics Explorer is an Azure portal interface for visualizing and analyzing metrics.

It supports operations such as:

* Selecting a monitored resource.
* Choosing an available metric.
* Selecting aggregation methods.
* Filtering by dimensions.
* Adjusting the time range.
* Creating charts.
* Pinning visualizations to dashboards.

### 🖆 Metric Aggregations

Common aggregation methods include:

| Aggregation | Description |
|---|---|
| Average | Calculates the average value |
| Minimum | Returns the smallest value |
| Maximum | Returns the largest value |
| Total | Adds values together |
| Count | Counts the number of observations where supported |

The available aggregations depend on the metric.

# 🗁 Logs

Logs contain detailed records about events, operations, diagnostics, and application behavior.

Unlike metrics, which are generally numerical measurements, logs provide structured or semi-structured information that can explain what happened.

Examples include:

* Application exceptions.
* Web server requests.
* Authentication events.
* Database diagnostics.
* Resource diagnostic records.
* Custom application events.

Azure Monitor Logs stores supported log data in a Log Analytics workspace.

### 🖆 Log Analytics Workspace

A Log Analytics workspace is a centralized environment for storing and querying log data.

It provides:

* Centralized log storage.
* Kusto Query Language (KQL) queries.
* Log analysis across supported resources.
* Integration with Azure Monitor alerts.
* Retention and access configuration.

A workspace can receive data from multiple Azure resources, depending on their diagnostic and collection configurations.

### 🖆 Kusto Query Language

KQL is the query language used to analyze data in Azure Monitor Logs.

Example: Find recent records from the Azure activity log table.

```kusto
AzureActivity
| where TimeGenerated > ago(24h)
| project TimeGenerated, OperationNameValue, ActivityStatusValue, ResourceGroup
| order by TimeGenerated desc
```

Example: Analyze average request duration from an Application Insights request table.

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| summarize AverageDuration = avg(DurationMs) by bin(TimeGenerated, 5m)
| order by TimeGenerated asc
```

The available tables depend on the data sources and collection configuration.

# 🗁 Metrics vs Logs

Metrics and logs serve different monitoring purposes.

| Characteristic | Metrics | Logs |
|---|---|---|
| Data type | Numerical measurements | Detailed records |
| Primary purpose | Performance monitoring | Investigation and analysis |
| Typical usage | CPU utilization | Application exceptions |
| Data structure | Time-series measurements | Tables containing records |
| Analysis | Aggregation and visualization | KQL queries |
| Common interface | Metrics Explorer | Log Analytics |

Use metrics to identify unusual behavior and logs to investigate its causes.

# 🗁 Distributed Tracing

Distributed tracing tracks a request as it travels through multiple services and components.

Consider an application that receives an HTTP request, queries a database, and calls an external API.

A distributed trace can help identify which operation consumed the most time or failed.

```mermaid
flowchart TD
    A["Client Request"] --> B["API Gateway"]
    B --> C["Application Service"]
    C --> D["Database"]
    C --> E["External API"]

    D --> F["Response"]
    E --> F
    F --> G["Client Response"]

    H["Distributed Trace"] -.-> B
    H -.-> C
    H -.-> D
    H -.-> E
```

A trace commonly contains:

* A trace identifier.
* Span identifiers.
* Parent-child relationships.
* Operation names.
* Start and end timestamps.
* Duration.
* Status and error information.

Distributed tracing is particularly valuable for microservices and applications that depend on multiple remote services.

Application Insights provides application telemetry and distributed tracing capabilities built on Azure Monitor.

# 🗁 Alerts

Azure Monitor Alerts detect important conditions and notify operators or trigger automated actions.

An alert rule evaluates a condition against monitoring data.

When the condition is satisfied, Azure Monitor creates an alert instance and can execute configured actions.

Common alert categories include:

| Alert Type | Description |
|---|---|
| Metric alerts | Evaluate numerical metric conditions |
| Log search alerts | Evaluate results returned by scheduled log queries |
| Activity Log alerts | Detect selected control-plane events |
| Service Health alerts | Notify about relevant Azure service issues |
| Resource Health alerts | Detect changes in resource availability or health |

### 🖆 Alert Components

An alert rule generally includes:

* **Scope:** The resource or resources being monitored.
* **Condition:** The metric or query condition to evaluate.
* **Evaluation frequency:** How frequently the condition is evaluated.
* **Threshold:** The value or expression that determines when an alert fires.
* **Action group:** The notification or automation actions to execute.
* **Alert processing rules:** Rules that can modify or suppress alert notifications under defined conditions.

### 🖆 Alert Workflow

```mermaid
flowchart TD
    A["Monitoring Data"] --> B["Alert Rule Evaluation"]
    B --> C{"Condition Met?"}
    C -->|No| D["Continue Monitoring"]
    C -->|Yes| E["Create Alert"]
    E --> F["Action Group"]
    F --> G["Email or SMS"]
    F --> H["Webhook or Automation"]
    F --> I["ITSM Integration"]
```

### 🖆 Action Groups

Action groups define what happens when an alert is triggered.

Possible actions include:

* Sending email notifications.
* Sending SMS notifications.
* Making voice calls where supported.
* Calling webhooks.
* Invoking Azure Functions.
* Triggering supported automation workflows.
* Integrating with incident-management systems.

An action group can be reused by multiple alert rules.

# 🗁 Workbooks

Azure Monitor Workbooks provide interactive reports for analyzing and visualizing monitoring data.

They can combine:

* Metrics.
* Log queries.
* Charts.
* Tables.
* Text and documentation.
* Parameters and filters.
* Resource selections.

Workbooks are useful for building operational reports and investigation interfaces.

Examples include:

* Virtual machine performance reports.
* Application availability reports.
* Network monitoring reports.
* Database performance analysis.
* Infrastructure health summaries.

# 🗁 Azure Dashboards

Azure dashboards provide a customizable view of important Azure resources and monitoring information.

They can display supported visualizations and resource information in a single interface.

Typical dashboard content includes:

* Resource health.
* CPU and network metrics.
* Application availability.
* Alert summaries.
* Operational charts.
* Resource status information.

Dashboards are useful for operational overviews, while Workbooks are better suited to interactive analysis and reporting.

# 🗁 Diagnostic Settings

Diagnostic settings configure how supported Azure resource logs and metrics are exported.

Common destinations include:

* Log Analytics workspaces.
* Azure Storage accounts.
* Event Hubs.

A diagnostic setting can route supported categories of resource logs and metrics to one or more configured destinations.

```mermaid
flowchart TD
    A["Azure Resource"] --> B["Diagnostic Settings"]
    B --> C["Log Analytics Workspace"]
    B --> D["Storage Account"]
    B --> E["Event Hubs"]

    C --> F["KQL Analysis"]
    D --> G["Long-Term Retention"]
    E --> H["External Processing"]
```

Diagnostic settings are especially useful when centralized monitoring, long-term retention, or integration with external analytics systems is required.

Not every Azure resource exposes the same diagnostic categories or supports every destination.

# 🗁 Data Collection Rules

Data Collection Rules (DCRs) define how supported monitoring data is collected and processed.

They are commonly used with Azure Monitor Agent for virtual machines and other supported collection scenarios.

A DCR can specify:

* Which data sources to collect.
* Which performance counters to monitor.
* Which Windows event logs to collect.
* Which Linux syslog facilities and severities to collect.
* How supported data transformations are applied.
* Which destinations receive the collected data.

### 🖆 Data Collection Architecture

```mermaid
flowchart TD
    A["Virtual Machine"] --> B["Azure Monitor Agent"]
    B --> C["Data Collection Rule"]
    C --> D["Data Processing"]
    D --> E["Log Analytics Workspace"]
    D --> F["Other Supported Destinations"]
```

DCRs help standardize collection configurations across multiple machines.

# 🗁 Azure Monitor Agent

Azure Monitor Agent (AMA) collects monitoring data from supported virtual machines and other supported environments.

It works with Data Collection Rules to determine what data should be collected and where it should be sent.

Typical use cases include:

* Collecting Windows event logs.
* Collecting Linux syslog records.
* Collecting performance counters.
* Sending supported machine telemetry to Log Analytics.

Azure Monitor Agent replaces older monitoring approaches for many scenarios. The appropriate agent and migration strategy depend on the workload and monitoring feature.

# 🗁 Resource Monitoring

Azure Monitor supports monitoring many Azure services and resource types.

Examples include:

| Resource | Monitoring Examples |
|---|---|
| Virtual Machines | CPU, disk, network, guest telemetry |
| App Service | HTTP requests, availability, application logs |
| Azure SQL Database | Database performance and diagnostic logs |
| Storage Accounts | Transactions, availability, latency |
| Virtual Networks | Supported network diagnostics and traffic information |
| Load Balancer | Health probes and supported platform metrics |
| Azure Functions | Execution count, failures, duration |

Available metrics, diagnostic categories, and monitoring capabilities vary by resource type.

# 🗁 Monitoring Strategy

A practical monitoring strategy should combine infrastructure, application, and service-level observability.

### 🖆 Infrastructure Monitoring

Monitor the underlying resources that support applications.

Examples:

* CPU and memory-related indicators.
* Disk capacity and latency.
* Network utilization.
* Virtual machine availability.
* Resource health.

### 🖆 Application Monitoring

Monitor application behavior and user-facing performance.

Examples:

* Request duration.
* Failed requests.
* Exception rates.
* Dependency failures.
* Availability.

### 🖆 Operational Monitoring

Monitor events and conditions that may require operational intervention.

Examples:

* Failed deployments.
* Configuration changes.
* Unexpected resource deletion.
* Service health incidents.
* Security-related operational events.

### 🖆 Monitoring Architecture

```mermaid
flowchart TD
    A["Cloud Workload"] --> B["Infrastructure Monitoring"]
    A --> C["Application Monitoring"]
    A --> D["Operational Monitoring"]

    B --> E["Azure Monitor Metrics"]
    C --> F["Application Telemetry"]
    D --> G["Logs and Activity Data"]

    E --> H["Centralized Analysis"]
    F --> H
    G --> H

    H --> I["Dashboards"]
    H --> J["Alerts"]
    H --> K["Incident Investigation"]
```

# 🗁 Cost and Data Retention Considerations

Monitoring produces data, and storing or processing that data can incur costs.

Important considerations include:

* The volume of logs ingested.
* Log Analytics workspace retention settings.
* Data export and destination costs.
* Metrics and alerting usage.
* Diagnostic settings configuration.
* Data collection frequency.
* Unnecessary or duplicated telemetry.

Recommended practices:

* Collect only the data required for operational and compliance needs.
* Avoid collecting excessively verbose logs in production.
* Use appropriate retention policies.
* Review workspace ingestion and usage.
* Separate high-volume diagnostic data when appropriate.
* Monitor the cost of monitoring itself.

# 🗁 Security and Access Control

Monitoring data may contain operational details and sensitive application information.

Apply appropriate security controls:

* Use Azure RBAC to control access to monitoring resources.
* Restrict access to Log Analytics workspaces.
* Use managed identities where supported.
* Avoid storing credentials and secrets in telemetry.
* Configure secure access to diagnostic destinations.
* Apply appropriate retention and data protection policies.
* Review access to workbooks, dashboards, and alert configurations.

# 🗁 Practical Lab: Create an Azure Monitor Alert

This lab demonstrates how to create a basic metric alert for a virtual machine.

### 🖆 Prerequisites

* An active Azure subscription.
* An existing resource group.
* A running virtual machine.
* Permission to create monitoring resources and alert rules.

### 🖆 Step 1: Identify the Virtual Machine

Sign in to Azure CLI.

```bash
az login
```

Set the subscription.

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

List virtual machines.

```bash
az vm list \
  --resource-group "<RESOURCE_GROUP>" \
  --output table
```

### 🖆 Step 2: Inspect Available Metrics

List metric definitions for the virtual machine.

```bash
az monitor metrics list-definitions \
  --resource "<VM_RESOURCE_ID>" \
  --output table
```

Identify an appropriate metric, such as Percentage CPU.

### 🖆 Step 3: Create an Action Group

Create an action group for email notifications.

```bash
az monitor action-group create \
  --resource-group "<RESOURCE_GROUP>" \
  --name "vm-alert-actions" \
  --short-name "VMAlerts"
```

Add an email receiver.

```bash
az monitor action-group update \
  --resource-group "<RESOURCE_GROUP>" \
  --name "vm-alert-actions" \
  --add-action email vm-admin "<EMAIL_ADDRESS>"
```

Replace the example email address with an actual notification recipient.

### 🖆 Step 4: Create a Metric Alert

Create an alert rule for high CPU utilization.

```bash
az monitor metrics alert create \
  --name "high-vm-cpu-alert" \
  --resource-group "<RESOURCE_GROUP>" \
  --scopes "<VM_RESOURCE_ID>" \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action vm-alert-actions \
  --description "Virtual machine CPU utilization is above 80 percent."
```

Verify the alert rule.

```bash
az monitor metrics alert list \
  --resource-group "<RESOURCE_GROUP>" \
  --output table
```

### 🖆 Step 5: Review the Alert

Open the Azure portal.

1. Navigate to Azure Monitor.
2. Open Alerts.
3. Select the alert rule.
4. Review its condition and configuration.
5. Inspect fired alert instances when the condition is met.

A metric alert is evaluated periodically. The notification is sent when its configured evaluation and alert conditions are satisfied.

# 🗁 Troubleshooting

### 🖆 No Monitoring Data Appears

Possible causes:

* The resource does not expose the selected metric.
* Diagnostic settings are not configured.
* The required agent is missing or unhealthy.
* The Data Collection Rule is not associated correctly.
* Data ingestion has not completed.
* The user does not have sufficient access.

Investigation:

1. Verify the resource's supported metrics and diagnostic categories.
2. Check diagnostic settings.
3. Review agent health where applicable.
4. Inspect Data Collection Rule associations.
5. Check workspace data and ingestion configuration.
6. Verify monitoring permissions.

### 🖆 Alerts Are Not Triggering

Possible causes:

* The metric name or condition is incorrect.
* The threshold is not being reached.
* The evaluation window is inappropriate.
* The alert rule is disabled.
* The alert scope is incorrect.

Investigation:

1. Review the alert rule configuration.
2. Check the underlying metric in Metrics Explorer.
3. Confirm the aggregation and threshold.
4. Review the evaluation frequency and window.
5. Check the alert rule's fired instances.

### 🖆 Logs Are Missing from Log Analytics

Possible causes:

* Diagnostic settings are missing or incorrectly configured.
* The selected log category is unavailable.
* The destination workspace is incorrect.
* The resource is not generating the expected events.
* Data ingestion is delayed.

Investigation:

1. Verify the resource's diagnostic settings.
2. Confirm the destination workspace.
3. Check whether the selected category is supported.
4. Query the expected table.
5. Review ingestion and access configuration.

# 🗁 Best Practices

* Establish monitoring requirements before deploying production workloads.
* Monitor infrastructure and applications together.
* Use metrics for performance trends and logs for detailed investigation.
* Configure actionable alerts instead of generating excessive notifications.
* Reuse action groups where appropriate.
* Use Data Collection Rules to standardize supported machine telemetry.
* Centralize logs when cross-resource analysis is required.
* Build dashboards and workbooks around operational responsibilities.
* Protect monitoring data through appropriate access controls.
* Review ingestion volume and retention costs regularly.
* Test alert delivery and automated responses.
* Document monitoring ownership and incident procedures.

# 🗁 Knowledge Check

1. What is Azure Monitor?
2. What is the difference between metrics and logs?
3. What is a Log Analytics workspace?
4. What language is used to query Azure Monitor Logs?
5. What is distributed tracing?
6. What are Azure Monitor Alerts?
7. What is the purpose of an action group?
8. How do Workbooks differ from dashboards?
9. What are diagnostic settings used for?
10. What is the purpose of a Data Collection Rule?
11. How does Azure Monitor Agent work with DCRs?
12. Why should monitoring data ingestion and retention be reviewed regularly?

# 🗁 Summary

Azure Monitor provides a unified observability platform for Azure infrastructure, applications, and supported hybrid environments.

Its major capabilities include metrics, logs, distributed tracing, alerts, Log Analytics, Workbooks, dashboards, diagnostic settings, and data collection rules.

By combining these capabilities, organizations can monitor resource health, identify performance problems, investigate failures, and automate operational responses.

Azure Monitor is a foundational service for maintaining the reliability, availability, and performance of cloud workloads.

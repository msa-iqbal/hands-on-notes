# Azure Logic Apps

Azure Logic Apps is a cloud-based integration and workflow automation service that allows developers and organizations to connect applications, services, databases, and systems through automated workflows.

It provides a visual workflow designer, built-in connectors, triggers, and actions for implementing business processes without building every integration from scratch.

Logic Apps is commonly used for:

* Business process automation.
* Application integration.
* Data synchronization.
* Approval workflows.
* Email and notification automation.
* Scheduled data processing.
* Enterprise system integration.
* Event-driven workflows.
* Connecting SaaS applications with Azure services.
* Automating operational tasks.

# 🗁 What Are Azure Logic Apps?

A Logic App is an Azure resource that contains one or more workflows.

A workflow consists of a trigger and a sequence of actions. The trigger starts execution, and the actions perform tasks such as calling APIs, reading database records, sending messages, or transforming data.

Example:

```text
New Email Received
        |
        v
Check Email Conditions
        |
        v
Extract Attachments
        |
        v
Save Files to Azure Storage
        |
        v
Send Notification
```

Logic Apps allows these operations to be configured through a visual designer or represented in workflow definitions.

# 🗁 Workflow Architecture

A Logic Apps workflow follows a trigger-and-action execution model.

```mermaid
flowchart TD
    Trigger["Workflow Trigger"]
    Condition["Evaluate Conditions"]
    Action1["Execute Action"]
    Action2["Execute Another Action"]
    Output["Workflow Result"]

    Trigger --> Condition
    Condition --> Action1
    Action1 --> Action2
    Action2 --> Output
```

A workflow can also contain branches, loops, parallel execution, scopes, error handling, and nested workflows.

# 🗁 Core Components

| Component | Purpose |
|---|---|
| Logic App | Azure resource that hosts workflows |
| Workflow | Sequence of automated operations |
| Trigger | Starts workflow execution |
| Action | Performs an operation |
| Connector | Connects to an external service |
| Condition | Controls conditional execution |
| Loop | Repeats actions over a collection |
| Scope | Groups workflow actions |
| Run History | Records workflow executions |
| Parameters | Stores reusable workflow configuration |
| Managed Identity | Provides identity-based authentication |

# 🗁 Logic App Workflow

A workflow defines the sequence of operations required to complete a business process.

Example:

```text
Workflow: Order Processing

Trigger:
  HTTP Request Received

Actions:
  1. Validate Order
  2. Retrieve Customer
  3. Check Inventory
  4. Create Order Record
  5. Send Confirmation Email
  6. Return Result
```

A workflow can execute actions sequentially or in parallel, depending on the process requirements.

# 🗁 Triggers

A trigger starts a Logic Apps workflow.

Common trigger categories include:

| Trigger | Description |
|---|---|
| Recurrence | Starts a workflow according to a schedule |
| HTTP Request | Starts a workflow when an HTTP request arrives |
| Event-based | Starts a workflow when a supported event occurs |
| Service Connector | Starts a workflow when a connected service detects an event |
| Messaging | Starts a workflow when a supported message is received |

Example:

```text
Recurrence Trigger
       |
       v
Run Every Day
       |
       v
Generate Daily Report
```

A workflow generally has one trigger definition. Different trigger configurations can be used for different workflow entry points.

# 🗁 Recurrence Trigger

A Recurrence Trigger executes a workflow according to a configured schedule.

Common use cases include:

* Daily reports.
* Weekly summaries.
* Scheduled database synchronization.
* Periodic data cleanup.
* Automated notifications.
* Scheduled API requests.

Example schedule:

```text
Frequency: Day
Interval: 1
Time: 02:00
```

This configuration represents a workflow that runs daily at the configured time.

For production workflows, configure the time zone explicitly when the business schedule depends on local time.

# 🗁 HTTP Request Trigger

An HTTP Request Trigger starts a workflow when an HTTP request reaches its endpoint.

It is useful for:

* Webhooks.
* API integrations.
* External application callbacks.
* Backend automation.
* Event notifications from applications.

Example request:

```http
POST /workflows/order-processing
Content-Type: application/json
```

Request body:

```json
{
  "orderId": "ORD-1001",
  "customerId": "CUS-2001",
  "amount": 2500
}
```

The workflow can validate the request, execute business operations, and return an HTTP response when configured to do so.

Treat the generated callback URL as sensitive when it contains a shared access signature.

# 🗁 Actions

An action is an operation performed after a workflow trigger or another action completes.

Common actions include:

* Send an email.
* Insert a database record.
* Retrieve an API response.
* Create a file.
* Update a document.
* Send a message to a queue.
* Execute a stored procedure.
* Transform JSON data.
* Call another workflow.

Example:

```text
HTTP Request Trigger
        |
        v
Validate Input
        |
        v
Create Database Record
        |
        v
Send Email
        |
        v
Return HTTP Response
```

Each action can use outputs from earlier steps.

# 🗁 Connectors

Connectors provide reusable integrations between Logic Apps and external systems.

A connector exposes triggers and actions for a supported service.

Common connector categories include:

| Category | Examples |
|---|---|
| Microsoft services | Microsoft 365, SharePoint, Teams |
| Azure services | Azure Blob Storage, Service Bus |
| Databases | SQL Server and supported database services |
| Communication | Outlook, email services |
| Business applications | Salesforce, Dynamics 365 |
| Productivity | Google services and collaboration tools |
| HTTP integrations | HTTP and HTTP with Microsoft Entra ID |

Connector availability, authentication options, and licensing requirements vary.

# 🗁 Built-In vs Managed Connectors

Logic Apps supports built-in connectors and managed connectors.

| Feature | Built-in Connector | Managed Connector |
|---|---|---|
| Execution | Runs within the Logic Apps runtime | Uses a managed connector service |
| Integration | Direct runtime integration | Connector-based integration |
| Configuration | Depends on workflow runtime | Often uses an API connection resource |
| Availability | Depends on workflow type | Depends on connector availability |
| Examples | Request, HTTP, control operations | Microsoft 365, SharePoint, Salesforce |

Standard and Consumption workflows have different connector capabilities and execution models.

Choose connectors according to workflow type, authentication requirements, network access, and operational constraints.

# 🗁 Logic Apps Consumption

The Consumption hosting model provides a serverless workflow execution model.

Characteristics include:

* Consumption-based billing.
* Managed workflow infrastructure.
* Automatic scaling within platform limits.
* Multi-tenant hosting.
* Individual workflow resource deployment.
* Broad managed connector integration.

It is useful for workflows with variable execution frequency and organizations that prefer a fully managed integration platform.

# 🗁 Logic Apps Standard

Logic Apps Standard provides a more flexible hosting model based on the Azure Functions runtime infrastructure.

Characteristics include:

* Single-tenant hosting.
* Multiple workflows within one Logic App resource.
* Built-in connectors.
* Virtual network integration capabilities.
* More control over workflow hosting.
* Stateful and stateless workflow types.
* Support for local development and deployment workflows.

It is useful for enterprise integration scenarios that require greater control over networking, hosting, and workflow execution.

# 🗁 Consumption vs Standard

| Feature | Consumption | Standard |
|---|---|---|
| Hosting | Multi-tenant | Single-tenant |
| Workflow organization | Individual workflow resource | Multiple workflows in one Logic App resource |
| Billing | Consumption-based | Hosting plan and execution-related costs |
| Built-in connectors | More limited | Broad built-in connector support |
| Managed connectors | Supported | Supported |
| Network control | More limited | Greater networking flexibility |
| Workflow types | Stateful | Stateful and stateless |
| Local development | Supported through relevant tools | Stronger local development support |

The best model depends on execution patterns, connector requirements, networking, isolation, and cost structure.

# 🗁 Stateful Workflows

A stateful workflow persists execution state and run history.

This allows a workflow to retain information between actions and support long-running processes.

Common use cases include:

* Approval processes.
* Multi-step business operations.
* Processes involving delays.
* Human interaction.
* Long-running integrations.
* Workflows requiring detailed execution history.

Stateful workflows are useful when visibility and execution continuity are important.

# 🗁 Stateless Workflows

A stateless workflow does not maintain persistent workflow state in the same way as a stateful workflow.

It is designed for short-running, high-throughput processing scenarios.

Common use cases include:

* Lightweight API orchestration.
* Request processing.
* Simple transformations.
* Short-running integrations.
* High-volume workflow operations.

Because execution history and state persistence differ, applications should not assume that stateless workflows provide the same run-history behavior as stateful workflows.

# 🗁 Workflow Control Operations

Logic Apps provides control operations for managing workflow execution.

Common control operations include:

| Operation | Purpose |
|---|---|
| Condition | Executes branches based on an expression |
| Switch | Selects a branch based on a value |
| For Each | Iterates through a collection |
| Until | Repeats operations until a condition is met |
| Scope | Groups related actions |
| Terminate | Ends workflow execution |
| Parallel Branch | Executes independent operations concurrently |

These operations allow developers to implement complex business logic without writing a complete orchestration engine.

# 🗁 Conditions

A Condition action evaluates an expression and selects a branch.

Example:

```text
Order Amount >= 1000?

       |
       +---- Yes
       |       |
       |       v
       |   Manager Approval
       |
       +---- No
               |
               v
          Auto Approval
```

Conditions are useful for implementing business rules and decision-making processes.

# 🗁 Switch Operations

A Switch action selects a workflow branch based on a specific value.

Example:

```text
Order Status
     |
     +---- Pending
     |       |
     |       v
     |   Process Order
     |
     +---- Approved
     |       |
     |       v
     |   Ship Order
     |
     +---- Cancelled
             |
             v
         Refund Order
```

Switch operations are useful when a workflow must handle several known business states.

# 🗁 For Each Loops

A For Each operation processes each item in a collection.

Example input:

```json
{
  "items": [
    {
      "productId": "P100",
      "quantity": 2
    },
    {
      "productId": "P200",
      "quantity": 1
    }
  ]
}
```

Workflow:

```text
For Each Item
      |
      v
Read Product ID
      |
      v
Check Inventory
      |
      v
Process Item
```

Where parallel execution is enabled, iteration order and concurrency should be considered carefully.

# 🗁 Until Loops

An Until operation repeats workflow actions until a configured condition becomes true or an execution limit is reached.

Example:

```text
Check Deployment Status
          |
          v
Is Deployment Complete?
          |
      +---+---+
      |       |
     No      Yes
      |       |
      v       v
    Wait    Continue
      |
      +----> Check Again
```

Until loops are useful for polling asynchronous operations, but they should have appropriate timeouts and iteration limits.

# 🗁 Parallel Execution

Logic Apps can execute independent actions in parallel.

Example:

```mermaid
flowchart TD
    Trigger["Order Created"]
    A["Update Inventory"]
    B["Send Confirmation"]
    C["Create Analytics Event"]
    Join["Continue Workflow"]

    Trigger --> A
    Trigger --> B
    Trigger --> C

    A --> Join
    B --> Join
    C --> Join
```

Parallel execution can reduce total processing time.

Use it when operations do not depend on one another. Configure concurrency carefully when multiple operations modify shared resources.

# 🗁 Workflow Expressions

Logic Apps provides expressions for accessing workflow data and implementing dynamic behavior.

Expressions can reference:

* Trigger outputs.
* Action outputs.
* Variables.
* Parameters.
* Workflow metadata.
* Functions for string and data manipulation.

Example:

```text
triggerBody()?['orderId']
```

This expression accesses the `orderId` property from the trigger body.

Another example:

```text
toUpper(triggerBody()?['customerName'])
```

This converts the customer name to uppercase.

Expressions are particularly useful for mapping data between different systems.

# 🗁 Variables

Variables store values during workflow execution.

Common variable types include:

* String.
* Integer.
* Float.
* Boolean.
* Array.
* Object.

Example:

```text
Initialize Variable:
  Name: orderStatus
  Type: String
  Value: Pending
```

Variables can be initialized, assigned, incremented, or appended to depending on their type and the supported workflow operations.

In workflows with parallel branches, avoid unsafe shared-variable updates.

# 🗁 Data Transformation

Logic Apps supports data manipulation and transformation through expressions, built-in operations, and integration capabilities.

Common transformation tasks include:

* JSON property extraction.
* String formatting.
* Array filtering.
* Object construction.
* Date and time conversion.
* Data mapping.
* XML processing where supported.

Example input:

```json
{
  "firstName": "Muhammad",
  "lastName": "Iqbal"
}
```

A workflow can construct a new object:

```json
{
  "fullName": "Muhammad Iqbal"
}
```

For complex transformations, consider using an appropriate mapping tool, integration account capability, or a dedicated Azure Function.

# 🗁 Error Handling

Workflow error handling determines how a Logic App responds when an action fails.

Common approaches include:

* Retry policies.
* Configure run after.
* Scope-based error handling.
* Failure branches.
* Terminate actions.
* Notifications.
* Compensating operations.
* Logging and alerting.

Example:

```mermaid
flowchart TD
    Start["Start Workflow"]
    Action["Call External API"]
    Success{"Action Successful?"}
    Continue["Continue Processing"]
    Retry["Retry Operation"]
    Failure["Log Failure"]
    Alert["Send Alert"]

    Start --> Action
    Action --> Success
    Success -->|Yes| Continue
    Success -->|No| Retry
    Retry --> Action
    Retry --> Failure
    Failure --> Alert
```

Retries should be bounded and should account for whether the failed operation is safe to repeat.

# 🗁 Configure Run After

Configure run after controls whether an action executes based on the status of a preceding action.

Common statuses include:

* Is successful.
* Has failed.
* Is skipped.
* Has timed out.

This mechanism is useful for implementing cleanup operations, error notifications, and failure-handling branches.

For example, an error-handling scope can run when the main processing scope fails or times out.

# 🗁 Retry Policies

Retry policies allow Logic Apps to repeat an action after a failure.

Common retry strategies include:

* Fixed interval.
* Exponential interval.

Example:

```text
Operation:
  Call External API

Retry Strategy:
  Exponential

Retry Count:
  4
```

A retry policy should match the external service's rate limits and failure behavior.

Do not automatically retry permanent failures such as invalid input or authorization errors.

# 🗁 Authentication and Managed Identity

Logic Apps can authenticate to supported Azure services and external systems using several methods.

Common authentication approaches include:

* Managed identity.
* Microsoft Entra ID OAuth authentication.
* API keys.
* Basic authentication.
* Service-specific credentials.
* Certificates where supported.

Managed identity is particularly useful for connecting Logic Apps to Azure resources without storing passwords or access keys in workflow definitions.

Example:

```mermaid
flowchart LR
    LogicApp["Logic App"]
    Identity["Managed Identity"]
    Entra["Microsoft Entra ID"]
    Storage["Azure Storage"]

    LogicApp --> Identity
    Identity --> Entra
    Entra -->|"Access Token"| LogicApp
    LogicApp -->|"Authorized Request"| Storage
```

The identity must have the required permissions on the target resource.

# 🗁 Security

Workflow security should cover incoming requests, connector authentication, data access, and execution history.

Recommended controls include:

* Use managed identity wherever supported.
* Restrict HTTP request access.
* Protect callback URLs and shared access signatures.
* Use secure inputs and outputs for sensitive workflow actions.
* Store secrets in Azure Key Vault.
* Apply least-privilege permissions.
* Restrict network access where supported.
* Validate incoming data.
* Monitor workflow failures and unusual activity.
* Review connector permissions.
* Protect deployment credentials.

Sensitive values should not appear in workflow logs or diagnostic outputs unnecessarily.

# 🗁 Integration with Azure Functions

Logic Apps and Azure Functions complement each other.

Logic Apps provides workflow orchestration and service integration, while Azure Functions provides custom code execution.

Example:

```mermaid
flowchart TD
    Trigger["New Order Event"]
    LogicApp["Azure Logic App"]
    Function["Azure Function"]
    Database["Azure SQL Database"]
    Email["Email Connector"]

    Trigger --> LogicApp
    LogicApp --> Function
    Function --> Database
    LogicApp --> Email
```

Use Logic Apps for coordinating business processes and Functions for custom computation, specialized validation, or code-heavy operations.

# 🗁 Integration with Azure Service Bus

Logic Apps can integrate with Azure Service Bus through supported connectors.

This is useful for building asynchronous enterprise workflows.

Example:

```text
Application
     |
     v
Service Bus Queue
     |
     v
Logic Apps Workflow
     |
     v
Validate Message
     |
     v
Call Business Service
     |
     v
Update Database
```

Service Bus provides messaging capabilities such as queues, topics, subscriptions, and dead-letter handling.

# 🗁 Integration with Azure Storage

Logic Apps can connect to Azure Storage for file-based workflows.

Common use cases include:

* Processing uploaded documents.
* Moving files between containers.
* Archiving completed records.
* Generating reports.
* Sending notifications after file creation.

Example:

```text
New File
   |
   v
Azure Blob Storage
   |
   v
Logic Apps Trigger
   |
   v
Validate File
   |
   v
Move to Processed Container
   |
   v
Notify User
```

The selected trigger and connector should match the required event-detection behavior and latency.

# 🗁 Monitoring and Run History

Logic Apps provides workflow run history for inspecting individual executions.

Run history helps developers investigate:

* Trigger execution.
* Action input and output.
* Execution duration.
* Failed operations.
* Retry attempts.
* Workflow status.
* Error messages.

Azure Monitor and diagnostic settings can provide additional operational visibility.

Useful monitoring practices include:

* Track workflow failures.
* Monitor execution latency.
* Create alerts for repeated failures.
* Review connector errors.
* Monitor resource consumption.
* Protect sensitive run-history information.
* Maintain operational dashboards.

# 🗁 Workflow Deployment

Logic Apps supports different deployment methods depending on workflow type.

Common deployment approaches include:

* Azure Portal.
* Visual Studio Code.
* Azure CLI.
* ARM templates.
* Bicep.
* Terraform.
* GitHub Actions.
* Azure DevOps pipelines.

A typical deployment process:

```mermaid
flowchart TD
    Source["Workflow Definition"]
    Validate["Validate Configuration"]
    Package["Package Deployment"]
    Deploy["Deploy Logic App"]
    Configure["Configure Connections and Settings"]
    Test["Execute Test Workflow"]
    Monitor["Monitor Production"]

    Source --> Validate
    Validate --> Package
    Package --> Deploy
    Deploy --> Configure
    Configure --> Test
    Test --> Monitor
```

Use infrastructure as code for repeatable deployments and consistent environments.

# 🗁 Practical Example: Scheduled Notification Workflow

**Objective:** Create a workflow that runs every day and sends a notification.

**Step 1: Create a Logic App**

1. Open the Azure Portal.
2. Search for Logic Apps.
3. Select Create.
4. Choose the required subscription and resource group.
5. Enter a unique Logic App name.
6. Select the required region and hosting model.
7. Review the configuration.
8. Create the resource.

**Step 2: Open the Workflow Designer**

Open the newly created Logic App and launch its workflow designer.

**Step 3: Add a Recurrence Trigger**

Configure:

```text
Frequency: Day
Interval: 1
```

Set the appropriate time zone and schedule.

**Step 4: Add an Email Action**

Select an available email connector, authenticate, and configure:

```text
To:
  operations@example.com

Subject:
  Daily Infrastructure Report

Body:
  The scheduled report workflow has executed.
```

The email address is an illustrative recipient. Use an actual authorized recipient in a real workflow.

**Step 5: Save the Workflow**

Save the workflow definition.

**Step 6: Test the Workflow**

Run the workflow manually where supported, or wait for its configured recurrence.

**Step 7: Inspect Run History**

Open the workflow's run history and inspect the trigger and email action results.

# 🗁 Practical Example: HTTP-Based Order Approval

**Objective:** Build an HTTP-triggered workflow that evaluates an order amount and sends it for approval when required.

Workflow logic:

```mermaid
flowchart TD
    Request["HTTP Request Received"]
    Validate["Validate Order"]
    Amount{"Amount >= 1000?"}
    Approval["Request Manager Approval"]
    Automatic["Mark as Automatically Approved"]
    Complete["Return Workflow Result"]

    Request --> Validate
    Validate --> Amount
    Amount -->|Yes| Approval
    Amount -->|No| Automatic
    Approval --> Complete
    Automatic --> Complete
```

Example request:

```json
{
  "orderId": "ORD-1001",
  "amount": 2500,
  "requester": "developer@example.com"
}
```

Implementation steps:

1. Create an HTTP Request Trigger.
2. Define the expected request schema.
3. Validate required fields.
4. Add a Condition action.
5. Compare the amount with the approval threshold.
6. Add an approval action for orders requiring review.
7. Add an automatic approval branch for smaller orders.
8. Return the final workflow result.
9. Test both branches.
10. Inspect the run history.

For production systems, add authentication, authorization, input validation, and persistent order-state management.

# 🗁 Best Practices

Recommended Azure Logic Apps practices:

* Keep workflows focused on clear business responsibilities.
* Choose Consumption or Standard based on hosting requirements.
* Use managed identity for Azure resource access where supported.
* Protect HTTP callback URLs.
* Store sensitive configuration in secure services.
* Use secure inputs and outputs for sensitive actions.
* Validate incoming payloads.
* Use bounded retry policies.
* Implement error-handling scopes.
* Avoid unnecessary sequential execution.
* Use parallel branches for independent operations.
* Design workflows to tolerate duplicate events.
* Avoid unsafe shared-variable updates during parallel execution.
* Monitor run history and workflow failures.
* Use diagnostic settings and Azure Monitor.
* Apply least-privilege connector permissions.
* Use infrastructure as code for repeatable deployment.
* Separate development, testing, and production environments.
* Document external system dependencies.
* Review connector limitations and licensing requirements.

# 🗁 Practical Lab

**Objective:** Build an automated file-processing workflow using Azure Logic Apps and Azure Blob Storage.

**Requirements:**

* Azure subscription.
* Azure Storage Account.
* Azure Logic App.
* An available Blob Storage connector.

**Step 1: Create an Azure Storage Account**

Create a storage account through the Azure Portal or Azure CLI.

**Step 2: Create a Blob Container**

Create a container named:

```text
incoming-documents
```

**Step 3: Create a Logic App**

Create a Logic App using the appropriate hosting model.

**Step 4: Add a Blob Storage Trigger**

Configure a supported trigger to detect new files in the incoming container.

**Step 5: Add a File Validation Action**

Check the file name, extension, and metadata.

**Step 6: Add a Condition**

Determine whether the file meets the expected requirements.

**Step 7: Add Processing Branches**

```mermaid
flowchart TD
    Upload["New Blob Detected"]
    Validate["Validate File"]
    Valid{"File Valid?"}
    Process["Process File"]
    Archive["Move or Copy to Processed Storage"]
    Reject["Record Validation Failure"]
    Notify["Send Notification"]

    Upload --> Validate
    Validate --> Valid
    Valid -->|Yes| Process
    Process --> Archive
    Archive --> Notify
    Valid -->|No| Reject
    Reject --> Notify
```

**Step 8: Configure Error Handling**

Add an error-handling scope or failure branch for unsuccessful storage operations.

**Step 9: Test the Workflow**

Upload both a valid and an invalid file.

Verify that the workflow processes each file through the correct branch.

**Step 10: Review Run History**

Inspect trigger execution, action results, failures, and execution duration.

# 🗁 Knowledge Check

1. What is Azure Logic Apps?
2. What is a workflow?
3. What is the difference between a trigger and an action?
4. What is a connector?
5. What is the difference between built-in and managed connectors?
6. What is the Consumption hosting model?
7. What is Logic Apps Standard?
8. What is the difference between stateful and stateless workflows?
9. How does a Recurrence Trigger work?
10. How does an HTTP Request Trigger work?
11. What is a Condition action?
12. What is the purpose of a Switch operation?
13. How does a For Each loop work?
14. What is an Until loop?
15. How does parallel execution improve workflow performance?
16. What are workflow expressions?
17. How are variables used in Logic Apps?
18. How can Logic Apps handle failed actions?
19. What is Configure run after?
20. Why should retry policies be bounded?
21. How does managed identity improve workflow security?
22. How can Logic Apps integrate with Azure Service Bus?
23. What is the difference between Logic Apps and Azure Functions?
24. How can workflow execution be monitored?
25. How would you design an automated document-processing workflow?
26. How would you implement approval automation for enterprise orders?

# 🗁 Official Documentation

* [Azure Logic Apps Overview](https://learn.microsoft.com/azure/logic-apps/logic-apps-overview)
* [Create and Manage Logic Apps](https://learn.microsoft.com/azure/logic-apps/quickstart-create-first-logic-app-workflow)
* [Logic Apps Standard](https://learn.microsoft.com/azure/logic-apps/single-tenant-overview-compare)
* [Logic Apps Consumption](https://learn.microsoft.com/azure/logic-apps/logic-apps-pricing)
* [Workflow Triggers and Actions](https://learn.microsoft.com/azure/logic-apps/logic-apps-workflow-actions-triggers)
* [Logic Apps Connectors](https://learn.microsoft.com/connectors/)
* [Workflow Definition Language](https://learn.microsoft.com/azure/logic-apps/logic-apps-workflow-definition-language)
* [Control Workflow Operations](https://learn.microsoft.com/azure/logic-apps/logic-apps-control-flow-loops)
* [Handle Errors and Exceptions](https://learn.microsoft.com/azure/logic-apps/logic-apps-exception-handling)
* [Managed Identity Authentication](https://learn.microsoft.com/azure/logic-apps/authenticate-with-managed-identity)
* [Monitor Logic Apps](https://learn.microsoft.com/azure/logic-apps/monitor-logic-apps)
* [Deploy Logic Apps](https://learn.microsoft.com/azure/logic-apps/logic-apps-azure-resource-manager-templates-overview)

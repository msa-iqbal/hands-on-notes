# Azure Functions

Azure Functions is a serverless compute service that allows developers to execute application code in response to events without managing the underlying server infrastructure.

It supports event-driven application development using programming languages such as C#, JavaScript, TypeScript, Python, Java, and PowerShell.

Azure Functions automatically manages much of the infrastructure required to execute functions, including compute allocation and scaling according to the selected hosting plan.

Common use cases include:

* Building serverless APIs.
* Processing files uploaded to Azure Storage.
* Responding to database changes.
* Processing messages from queues and event streams.
* Running scheduled background jobs.
* Automating infrastructure operations.
* Implementing event-driven microservices.
* Integrating applications with external services.

# 🗁 What Are Azure Functions?

An Azure Function is a unit of code that executes when a configured trigger occurs.

A function typically performs a focused task, such as processing an HTTP request, transforming a file, or handling a queue message.

Example:

```javascript
module.exports = async function (context, req) {
    const name = req.query.name || "Developer";

    context.res = {
        status: 200,
        body: `Hello, ${name}!`
    };
};
```

This example represents the general idea of an HTTP-triggered function. The actual project structure and programming model depend on the selected Azure Functions runtime and language.

# 🗁 Serverless Execution Model

Azure Functions follows an event-driven execution model.

Instead of continuously running an application server and waiting for requests, a function executes when its trigger receives an event.

```mermaid
flowchart TD
    Event["Incoming Event"]
    Trigger["Function Trigger"]
    Runtime["Azure Functions Runtime"]
    Code["Execute Function Code"]
    Output["Return Result or Perform Action"]

    Event --> Trigger
    Trigger --> Runtime
    Runtime --> Code
    Code --> Output
```

The function can execute in response to HTTP requests, timers, storage events, messages, and other supported event sources.

# 🗁 Core Components

Azure Functions applications consist of several important components.

| Component | Purpose |
|---|---|
| Function App | Logical container for one or more functions |
| Function | Unit of executable application code |
| Trigger | Starts function execution |
| Binding | Connects a function to input or output services |
| Runtime | Executes and manages functions |
| Host | Coordinates function execution |
| Application Settings | Stores configuration values |
| Hosting Plan | Defines compute allocation and scaling behavior |
| Deployment Package | Contains application code and dependencies |

# 🗁 Function App

A Function App is the deployment and management boundary for one or more Azure Functions.

Functions within the same Function App typically share:

* Runtime configuration.
* Hosting plan.
* Application settings.
* Deployment lifecycle.
* Networking configuration.
* Monitoring configuration.

Example:

```text
Function App: app-order-processing

Functions:
  ├── create-order
  ├── process-payment
  ├── send-confirmation
  └── generate-invoice
```

A Function App can contain multiple functions that perform related application tasks.

For stronger isolation, different functions can be deployed into separate Function Apps.

# 🗁 Function

A function is an individual unit of executable code.

Each function has:

* A function name.
* A trigger.
* Optional input bindings.
* Optional output bindings.
* Application logic.
* Runtime and dependency requirements.

Example architecture:

```mermaid
flowchart TD
    App["Function App"]
    HTTP["create-order"]
    Queue["process-order"]
    Timer["daily-report"]

    App --> HTTP
    App --> Queue
    App --> Timer
```

Each function can respond to a different event while remaining part of the same Function App.

# 🗁 Triggers

A trigger determines when an Azure Function executes.

Every function has one trigger.

Common trigger types include:

| Trigger | Execution condition |
|---|---|
| HTTP Trigger | HTTP request received |
| Timer Trigger | Scheduled time reached |
| Queue Storage Trigger | Queue message available |
| Blob Storage Trigger | Storage object change detected through its configured mechanism |
| Event Grid Trigger | Event Grid event received |
| Service Bus Trigger | Service Bus message available |
| Event Hubs Trigger | Event stream data received |
| Cosmos DB Trigger | Relevant database changes detected |

Example:

```text
HTTP Request
     |
     v
HTTP Trigger
     |
     v
Azure Function
     |
     v
HTTP Response
```

The trigger controls how execution begins. It does not necessarily determine where the function stores or retrieves its data.

# 🗁 HTTP Trigger

An HTTP trigger executes a function when an HTTP request reaches its configured endpoint.

Common use cases include:

* REST APIs.
* Webhook endpoints.
* Backend application services.
* Authentication callbacks.
* Lightweight API operations.

Example request:

```http
GET /api/hello?name=Muhammad
```

Example response:

```json
{
  "message": "Hello, Muhammad!"
}
```

HTTP-triggered functions can use authorization levels to control access.

Common authorization levels include:

* Anonymous.
* Function.
* Admin.

For production APIs, authentication and authorization should be designed deliberately rather than relying only on a function key.

# 🗁 Timer Trigger

A Timer Trigger executes a function according to a configured schedule.

It is useful for:

* Daily reports.
* Periodic cleanup.
* Scheduled data synchronization.
* Database maintenance tasks.
* Automated notifications.
* Recurring background processing.

Azure Functions uses NCRONTAB expressions for timer schedules.

Example:

```text
0 */5 * * * *
```

This schedule runs every five minutes.

Another example:

```text
0 0 2 * * *
```

This schedule runs daily at 02:00 UTC.

Timer schedules normally use UTC unless an applicable time-zone configuration is supported and configured for the hosting environment.

# 🗁 Queue Storage Trigger

A Queue Storage Trigger executes a function when messages become available in an Azure Storage queue.

It is useful for asynchronous processing.

Example:

```text
Application
    |
    v
Azure Storage Queue
    |
    v
Queue Trigger
    |
    v
Azure Function
    |
    v
Process Message
```

Queue-based processing helps separate request handling from longer-running background tasks.

# 🗁 Blob Storage Trigger

A Blob Storage Trigger executes a function when a blob-related event is detected through its configured trigger mechanism.

Common use cases include:

* Image processing.
* Document conversion.
* File validation.
* Data ingestion.
* Media processing.
* Automated file archiving.

Example:

```text
File Uploaded
      |
      v
Azure Blob Storage
      |
      v
Blob Trigger
      |
      v
Azure Function
      |
      v
Process File
```

For event-driven blob processing, Azure Event Grid-based approaches can provide lower-latency event notification than polling-based approaches, depending on the chosen trigger configuration.

# 🗁 Event Grid Trigger

An Event Grid Trigger executes a function when an event is delivered through Azure Event Grid.

It is useful for event-driven integrations across Azure services.

Example:

```text
Blob Created
     |
     v
Azure Event Grid
     |
     v
Event Grid Trigger
     |
     v
Azure Function
     |
     v
Process Event
```

Event Grid supports event routing and filtering, allowing applications to respond only to relevant events.

# 🗁 Service Bus Trigger

A Service Bus Trigger executes a function when a message becomes available from an Azure Service Bus queue or subscription.

It is commonly used in enterprise messaging architectures.

Typical use cases include:

* Order processing.
* Payment workflows.
* Background jobs.
* Distributed application communication.
* Reliable message-driven processing.

Service Bus supports features such as message locks, retries, dead-lettering, and duplicate detection, depending on the configuration.

# 🗁 Bindings

Bindings provide declarative connections between Azure Functions and external services.

They reduce the amount of integration code required to read from or write to supported services.

Two common binding categories are:

| Binding | Purpose |
|---|---|
| Input Binding | Supplies data to a function |
| Output Binding | Sends function output to an external service |

Example:

```text
Azure Function
    |
    ├── Input Binding
    |       |
    |       v
    |   Azure Storage
    |
    └── Output Binding
            |
            v
        Service Bus
```

Bindings are optional. Developers can also use service SDKs directly when they need more control over service operations.

# 🗁 Trigger vs Binding

Triggers and bindings serve different purposes.

| Feature | Trigger | Binding |
|---|---|---|
| Purpose | Starts function execution | Connects function to a service |
| Required | Every function requires one trigger | Optional |
| Direction | Event enters the function | Input or output |
| Example | HTTP request | Storage input |
| Execution | Initiates invocation | Supplies or receives data |

A trigger is a special kind of binding that initiates execution.

# 🗁 Azure Functions Runtime

The Azure Functions runtime provides the execution environment for functions.

It manages:

* Function discovery.
* Trigger listeners.
* Invocation coordination.
* Binding integration.
* Dependency loading.
* Logging.
* Runtime lifecycle.
* Scaling integration with supported hosting plans.

The runtime is versioned independently of individual application dependencies.

Azure Functions supports runtime versions such as the v4 runtime. Developers should select a supported runtime and language version for their application.

# 🗁 Programming Models

Azure Functions provides different programming models depending on the language and runtime integration.

For Node.js, the supported programming models include the older Node.js programming model and the newer v4 programming model.

The Node.js v4 programming model uses code-based function registration.

Example:

```javascript
const { app } = require("@azure/functions");

app.http("hello", {
    methods: ["GET"],
    authLevel: "anonymous",
    handler: async (request, context) => {
        const name = request.query.get("name") || "Developer";

        return {
            status: 200,
            jsonBody: {
                message: `Hello, ${name}!`
            }
        };
    }
});
```

This example demonstrates an HTTP-triggered function using the Node.js v4 programming model.

# 🗁 Hosting Plans

Azure Functions supports multiple hosting plans.

The hosting plan determines how compute resources are allocated, how scaling works, and which infrastructure capabilities are available.

| Hosting plan | Description |
|---|---|
| Flex Consumption | Serverless hosting with configurable compute and scaling options |
| Consumption | Event-driven serverless hosting with automatic scaling |
| Premium | Enhanced serverless hosting with additional performance and networking capabilities |
| Dedicated | Runs on an App Service plan with dedicated compute resources |
| Container Apps | Runs functions in a managed container environment through Azure Container Apps |

Availability and feature support vary by operating system, region, runtime, and plan.

# 🗁 Consumption Plan

The Consumption plan provides serverless execution with automatic scaling based on application demand.

It is suitable for workloads that benefit from event-driven compute and variable execution volume.

Characteristics include:

* Automatic scaling.
* Event-driven execution.
* Usage-based billing.
* Infrastructure abstraction.
* Scale-to-zero behavior for supported configurations.

Cold starts can occur when an application has been idle and new compute instances must be initialized.

# 🗁 Flex Consumption Plan

Flex Consumption is a serverless hosting plan that provides more configurable scaling and compute options.

It supports features such as:

* Per-function scaling for supported trigger types.
* Configurable instance memory.
* Improved control over scaling behavior.
* Virtual network integration.
* Always-ready instances.
* Event-driven scaling.

Flex Consumption is useful when an application needs serverless economics but requires more control over performance and networking.

# 🗁 Premium Plan

The Premium plan provides enhanced hosting capabilities for workloads with more demanding performance and networking requirements.

Common characteristics include:

* Pre-warmed instances.
* Reduced cold-start impact.
* Automatic scaling.
* Virtual network integration.
* More control over compute resources.
* Support for workloads requiring longer execution durations than some consumption configurations allow.

It is suitable for production workloads requiring more predictable performance and advanced networking capabilities.

# 🗁 Dedicated Plan

The Dedicated plan runs Azure Functions on an App Service plan.

It is useful when an organization wants to run functions on dedicated compute resources or share an existing App Service plan.

Typical characteristics include:

* Dedicated App Service compute.
* Predictable allocated capacity.
* Integration with App Service capabilities.
* Manual or configured scaling.
* No scale-to-zero behavior in ordinary always-on configurations.

# 🗁 Choosing a Hosting Plan

Choose a hosting plan based on workload characteristics.

| Requirement | Consideration |
|---|---|
| Variable event-driven workloads | Consumption or Flex Consumption |
| More control over serverless scaling | Flex Consumption |
| Reduced cold-start impact | Premium or always-ready configuration where supported |
| Advanced networking requirements | Flex Consumption or Premium, subject to feature support |
| Existing dedicated App Service capacity | Dedicated |
| Container-based deployment | Azure Container Apps |

Review current regional availability, trigger support, networking features, and pricing before selecting a plan.

# 🗁 Scaling

Azure Functions can scale compute resources according to incoming events and workload demand.

Scaling behavior depends on the hosting plan and trigger type.

Example:

```mermaid
flowchart TD
    Events["Incoming Events"]
    Monitor["Scale Controller"]
    Instances["Function Instances"]
    Process["Process Events"]

    Events --> Monitor
    Monitor --> Instances
    Instances --> Process
```

When demand increases, the platform can add instances according to the selected plan's scaling rules.

When demand decreases, instances can be reduced.

Some hosting configurations support scale-to-zero, while others maintain allocated or pre-warmed instances.

# 🗁 Cold Starts

A cold start occurs when a function invocation requires the platform to initialize or activate an execution environment before running application code.

Possible causes include:

* No currently active instances.
* New instance allocation.
* Runtime initialization.
* Dependency loading.
* Application startup logic.
* Network or service initialization.

Cold starts can increase the latency of the first request after inactivity or scaling.

Ways to reduce cold-start impact include:

* Choosing a suitable hosting plan.
* Using always-ready or pre-warmed capacity where supported.
* Reducing unnecessary application dependencies.
* Keeping startup logic efficient.
* Avoiding expensive initialization during module loading.
* Using asynchronous I/O appropriately.

# 🗁 Execution Lifecycle

A typical function invocation follows a sequence of steps.

```mermaid
flowchart TD
    Event["Event Arrives"]
    Listener["Trigger Listener Receives Event"]
    Host["Functions Host Coordinates Invocation"]
    Bindings["Resolve Input Bindings"]
    Execute["Execute Function Code"]
    Output["Process Output Bindings"]
    Complete["Complete Invocation"]

    Event --> Listener
    Listener --> Host
    Host --> Bindings
    Bindings --> Execute
    Execute --> Output
    Output --> Complete
```

The exact internal sequence varies by trigger, binding configuration, and programming model.

# 🗁 Application Settings

Application settings provide configuration values to a Function App.

They are commonly used for:

* Connection strings.
* Service endpoints.
* Environment-specific settings.
* Feature flags.
* Runtime configuration.
* Integration credentials.

Example:

```text
FUNCTIONS_WORKER_RUNTIME = node
FUNCTIONS_EXTENSION_VERSION = ~4
AzureWebJobsStorage = <storage-connection>
```

Do not hardcode sensitive credentials in application source code.

Use managed identities and Azure Key Vault where appropriate.

# 🗁 Managed Identity

Managed identity allows an Azure Function App to authenticate to supported Azure services without storing long-lived credentials in application configuration.

For example, a Function App can use a managed identity to access Azure Storage.

```mermaid
flowchart LR
    Function["Azure Function"]
    Identity["Managed Identity"]
    Entra["Microsoft Entra ID"]
    Storage["Azure Storage"]

    Function --> Identity
    Identity --> Entra
    Entra -->|"Access Token"| Function
    Function -->|"Authorized Request"| Storage
```

The identity must be granted the appropriate permissions through Azure role-based access control or the target service's authorization mechanism.

# 🗁 Deployment

Azure Functions supports several deployment approaches.

Common methods include:

* Azure Functions Core Tools.
* Azure Portal.
* Visual Studio.
* Visual Studio Code.
* Azure CLI.
* GitHub Actions.
* Azure DevOps pipelines.
* Zip deployment.
* Container deployment for supported hosting configurations.

A typical deployment workflow:

```mermaid
flowchart TD
    Source["Application Source Code"]
    Build["Build and Test"]
    Package["Create Deployment Package"]
    Deploy["Deploy to Function App"]
    Verify["Verify Function Endpoints"]
    Monitor["Monitor Production Execution"]

    Source --> Build
    Build --> Package
    Package --> Deploy
    Deploy --> Verify
    Verify --> Monitor
```

Production deployments should use repeatable CI/CD pipelines and environment-specific configuration.

# 🗁 Monitoring and Logging

Azure Functions integrates with Azure Monitor and Application Insights.

Monitoring helps developers understand:

* Invocation count.
* Execution duration.
* Failures.
* Exceptions.
* Dependency calls.
* Application traces.
* Resource consumption.
* Scaling behavior.

Example Node.js logging:

```javascript
const { app } = require("@azure/functions");

app.http("health", {
    methods: ["GET"],
    authLevel: "anonymous",
    handler: async (request, context) => {
        context.log("Health endpoint invoked");

        return {
            status: 200,
            jsonBody: {
                status: "healthy"
            }
        };
    }
});
```

Avoid logging passwords, access tokens, personal information, or other sensitive values.

# 🗁 Error Handling and Retries

Functions should handle failures deliberately.

Common failure scenarios include:

* Network interruptions.
* Temporary service unavailability.
* Invalid input.
* Authorization failures.
* Dependency timeouts.
* Message processing errors.

Retry behavior depends on the trigger and its supported configuration.

For queue-based and event-driven workloads, design processing to tolerate repeated delivery.

Important techniques include:

* Idempotent operations.
* Bounded retries.
* Exponential backoff where appropriate.
* Dead-letter handling.
* Structured error logging.
* Poison-message detection.
* Timeout management.

# 🗁 Idempotency

An operation is idempotent when executing it multiple times produces the same intended final result as executing it once.

Idempotency is important in serverless systems because event delivery and retry behavior can cause a function to process the same logical operation more than once.

Example:

```text
Order ID: ORD-1001

First invocation:
  Payment processed

Repeated invocation:
  Existing payment result detected
  No duplicate payment created
```

A function can use an idempotency key, transaction record, or deduplication mechanism to prevent duplicate side effects.

# 🗁 Security

Azure Functions security should cover both the function endpoint and the resources it accesses.

Recommended controls include:

* Use Microsoft Entra ID authentication for protected APIs where appropriate.
* Restrict HTTP authorization levels.
* Use managed identities.
* Store secrets in Azure Key Vault.
* Apply least-privilege RBAC.
* Validate incoming requests.
* Restrict network access where supported.
* Protect application settings.
* Keep runtime and dependencies updated.
* Monitor authentication and invocation activity.
* Avoid exposing administrative endpoints.
* Use secure deployment pipelines.

An anonymous HTTP trigger should be used only when public access is intentionally required and the application has appropriate protections.

# 🗁 Practical Example: HTTP Function with Node.js

This example creates a simple HTTP-triggered function using the Node.js v4 programming model.

**Step 1: Install Azure Functions Core Tools**

Follow the official installation instructions for your operating system.

Documentation:

<https://learn.microsoft.com/azure/azure-functions/functions-run-local>

**Step 2: Create a project**

```bash
func init azure-functions-demo --worker-runtime node --model V4
```

**Step 3: Enter the project directory**

```bash
cd azure-functions-demo
```

**Step 4: Create an HTTP-triggered function**

```bash
func new --name hello --template "HTTP trigger"
```

Select an appropriate authorization level when prompted.

**Step 5: Implement the function**

For a Node.js v4 project, a function can be registered in a JavaScript file:

```javascript
const { app } = require("@azure/functions");

app.http("hello", {
    methods: ["GET"],
    authLevel: "anonymous",
    handler: async (request, context) => {
        const name = request.query.get("name") || "Developer";

        context.log(`Request received for ${name}`);

        return {
            status: 200,
            jsonBody: {
                message: `Hello, ${name}!`
            }
        };
    }
});
```

Ensure the project uses the required `@azure/functions` package and that its entry point loads the function file.

**Step 6: Start the local Functions host**

```bash
func start
```

**Step 7: Test the endpoint**

```bash
curl "http://localhost:7071/api/hello?name=Muhammad"
```

Expected response:

```json
{
  "message": "Hello, Muhammad!"
}
```

# 🗁 Creating a Function App Using Azure CLI

The following example creates the Azure resources needed for a basic Function App deployment using a Linux Consumption-style configuration.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-functions-lab \
  --location eastus
```

**Step 2: Create a Storage Account**

Use a globally unique storage account name containing only lowercase letters and numbers.

```bash
az storage account create \
  --name stfunctionslab12345 \
  --resource-group rg-functions-lab \
  --location eastus \
  --sku Standard_LRS
```

**Step 3: Create a Function App**

The following example uses the Linux Consumption plan with the Node.js runtime.

```bash
az functionapp create \
  --resource-group rg-functions-lab \
  --name func-app-lab-12345 \
  --storage-account stfunctionslab12345 \
  --consumption-plan-location eastus \
  --runtime node \
  --runtime-version 22 \
  --functions-version 4 \
  --os-type Linux
```

The Function App name must be globally unique. Confirm the supported Node.js runtime versions for the selected hosting plan and region.

**Step 4: Inspect the Function App**

```bash
az functionapp show \
  --resource-group rg-functions-lab \
  --name func-app-lab-12345 \
  --output json
```

**Step 5: Configure application settings**

```bash
az functionapp config appsettings set \
  --resource-group rg-functions-lab \
  --name func-app-lab-12345 \
  --settings \
    FUNCTIONS_WORKER_RUNTIME=node \
    FUNCTIONS_EXTENSION_VERSION=~4
```

**Step 6: Deploy the application**

From the local project directory:

```bash
func azure functionapp publish func-app-lab-12345
```

**Step 7: Inspect deployed functions**

```bash
az functionapp function list \
  --resource-group rg-functions-lab \
  --name func-app-lab-12345 \
  --output table
```

**Step 8: Clean up**

```bash
az group delete \
  --name rg-functions-lab \
  --yes \
  --no-wait
```

# 🗁 Best Practices

Recommended Azure Functions practices:

* Keep functions focused on a single responsibility.
* Select the hosting plan according to workload requirements.
* Use managed identities instead of stored credentials where possible.
* Keep function startup logic lightweight.
* Design functions to be stateless where practical.
* Implement idempotent message processing.
* Use asynchronous I/O for network and storage operations.
* Configure appropriate retry behavior.
* Monitor execution failures and latency.
* Separate development, testing, and production environments.
* Use CI/CD for repeatable deployments.
* Store secrets in Azure Key Vault.
* Apply least-privilege access permissions.
* Validate all external input.
* Avoid long-running synchronous HTTP operations.
* Use queues or durable orchestration for background workflows.
* Review execution limits and hosting plan constraints.
* Keep dependencies and runtime versions supported.
* Use structured logging and distributed tracing.
* Design for duplicate events and transient failures.

# 🗁 Practical Lab

**Objective:** Build and test an HTTP-triggered Azure Function locally.

**Requirements:**

* Node.js.
* Azure Functions Core Tools.
* Azure Functions Node.js programming model v4.
* Visual Studio Code or another code editor.

**Step 1: Initialize the project**

```bash
func init order-functions --worker-runtime node --model V4
```

**Step 2: Enter the project directory**

```bash
cd order-functions
```

**Step 3: Install the Azure Functions package if it is not already included**

```bash
npm install @azure/functions
```

**Step 4: Create a function file**

Create `src/functions/create-order.js`:

```javascript
const { app } = require("@azure/functions");

app.http("create-order", {
    methods: ["POST"],
    authLevel: "anonymous",
    handler: async (request, context) => {
        try {
            const order = await request.json();

            if (!order || !order.productId || !order.quantity) {
                return {
                    status: 400,
                    jsonBody: {
                        error: "productId and quantity are required"
                    }
                };
            }

            if (!Number.isInteger(order.quantity) || order.quantity <= 0) {
                return {
                    status: 400,
                    jsonBody: {
                        error: "quantity must be a positive integer"
                    }
                };
            }

            const result = {
                orderId: crypto.randomUUID(),
                productId: order.productId,
                quantity: order.quantity,
                status: "accepted"
            };

            context.log("Order accepted", result.orderId);

            return {
                status: 201,
                jsonBody: result
            };
        } catch (error) {
            context.error("Order request failed", error);

            return {
                status: 400,
                jsonBody: {
                    error: "Invalid JSON request body"
                }
            };
        }
    }
});
```

Ensure the project entry point loads the `src/functions` directory and that the Node.js runtime supports the `crypto.randomUUID()` API.

**Step 5: Start the local Functions host**

```bash
func start
```

**Step 6: Send a test request**

```bash
curl -X POST \
  http://localhost:7071/api/create-order \
  -H "Content-Type: application/json" \
  -d '{"productId":"PROD-100","quantity":2}'
```

**Step 7: Test invalid input**

```bash
curl -X POST \
  http://localhost:7071/api/create-order \
  -H "Content-Type: application/json" \
  -d '{"productId":"PROD-100","quantity":0}'
```

Verify that the function returns an appropriate validation response.

**Step 8: Extend the application**

Add the following features:

* Persist orders in Azure Storage or a database.
* Add authentication.
* Add structured logging.
* Publish an order-created message to Azure Service Bus.
* Add automated tests.
* Deploy the Function App to Azure.

# 🗁 Knowledge Check

1. What is Azure Functions?
2. What is a Function App?
3. What is the difference between a function and a Function App?
4. What is a trigger?
5. What is an HTTP trigger?
6. What is a Timer Trigger?
7. What is a Queue Storage Trigger?
8. What is an Event Grid Trigger?
9. What is a Service Bus Trigger?
10. What are input and output bindings?
11. What is the difference between a trigger and a binding?
12. What does the Azure Functions runtime do?
13. What is the Node.js v4 programming model?
14. What is the difference between Consumption and Premium hosting?
15. What is Flex Consumption?
16. What is a cold start?
17. How does Azure Functions scale?
18. What is managed identity?
19. Why is idempotency important in serverless applications?
20. How can Azure Functions be monitored?
21. How would you handle repeated queue messages?
22. How would you secure an HTTP-triggered function?
23. When would you choose Azure Functions instead of a continuously running application server?
24. How would you design an event-driven order-processing application using Azure Functions?

# 🗁 Official Documentation

* [Azure Functions Overview](https://learn.microsoft.com/azure/azure-functions/functions-overview)
* [Azure Functions Hosting Options](https://learn.microsoft.com/azure/azure-functions/functions-scale)
* [Azure Functions Triggers and Bindings](https://learn.microsoft.com/azure/azure-functions/functions-triggers-bindings)
* [Azure Functions Node.js Developer Guide](https://learn.microsoft.com/azure/azure-functions/functions-reference-node)
* [Node.js v4 Programming Model](https://learn.microsoft.com/azure/azure-functions/functions-node-upgrade-v4)
* [Azure Functions Core Tools](https://learn.microsoft.com/azure/azure-functions/functions-run-local)
* [Create a Function App Using Azure CLI](https://learn.microsoft.com/azure/azure-functions/create-first-function-cli-node)
* [Azure Functions Monitoring](https://learn.microsoft.com/azure/azure-functions/functions-monitoring)
* [Azure Functions Security Concepts](https://learn.microsoft.com/azure/azure-functions/security-concepts)
* [Azure Functions Managed Identity](https://learn.microsoft.com/azure/azure-functions/functions-identity-access-azure-resources)
* [Azure Functions Best Practices](https://learn.microsoft.com/azure/azure-functions/functions-best-practices)

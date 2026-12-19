# Azure Event Grid

Azure Event Grid is a fully managed event-routing service that enables applications and Azure services to communicate through an event-driven architecture.

It receives events from event sources and routes them to event handlers based on configured subscriptions.

Instead of requiring applications to continuously poll other systems for changes, Event Grid allows event producers to publish events that interested consumers can receive.

Common use cases include:

* Reacting to file uploads in Azure Blob Storage.
* Triggering Azure Functions when resources change.
* Building event-driven microservices.
* Automating cloud resource operations.
* Processing application events.
* Integrating distributed applications.
* Sending notifications between services.
* Implementing loosely coupled architectures.

# 🗁 What Is Event Grid?

Event Grid is an event broker.

An event producer publishes information about something that happened. Event Grid receives the event and delivers it to subscribed event handlers.

Example:

```text
File Uploaded to Blob Storage
             |
             v
        Azure Event Grid
             |
       +-----+-----+
       |           |
       v           v
 Azure Function  Webhook
       |           |
       v           v
 Process File   Notify System
```

The producer does not need to know the internal implementation of every consumer.

# 🗁 Event-Driven Architecture

Event-driven architecture (EDA) is a software architecture pattern in which components communicate through events.

An event represents a fact about something that has already happened.

Examples:

* `OrderCreated`
* `PaymentCompleted`
* `FileUploaded`
* `UserRegistered`
* `InventoryUpdated`
* `DeviceConnected`

An event-driven system typically contains producers, an event broker, and consumers.

```mermaid
flowchart LR
    Producer1["Order Service"]
    Producer2["Payment Service"]
    Grid["Azure Event Grid"]
    Consumer1["Notification Function"]
    Consumer2["Analytics Service"]
    Consumer3["Inventory Service"]

    Producer1 --> Grid
    Producer2 --> Grid

    Grid --> Consumer1
    Grid --> Consumer2
    Grid --> Consumer3
```

# 🗁 Core Components

| Component | Purpose |
|---|---|
| Event Source | Produces events |
| Event | Describes something that happened |
| Event Publisher | Sends events to Event Grid |
| Event Topic | Endpoint that receives events |
| Event Subscription | Defines event delivery configuration |
| Event Handler | Receives and processes events |
| Filter | Selects which events should be delivered |
| Delivery Attempt | An attempt to deliver an event |
| Dead-Letter Destination | Stores events that cannot be delivered after configured attempts |

# 🗁 Event Sources

An event source is the service or application where an event originates.

Common Azure event sources include:

* Azure Blob Storage.
* Azure Resource Manager.
* Azure subscriptions.
* Azure Container Registry.
* Azure Event Hubs.
* Custom applications publishing to custom topics.

For example, when a blob is created, Azure Storage can publish an event describing that operation.

# 🗁 Event Publishers

An event publisher sends events to Event Grid.

Publishers can be Azure services or custom applications.

Examples:

```text
Azure Storage
      |
      v
Event Grid System Topic

Custom Application
      |
      v
Event Grid Custom Topic
```

A publisher should provide meaningful event information, including the event type, source, subject, and event data.

# 🗁 Events

An event is a structured message describing an occurrence.

An event commonly includes:

| Property | Description |
|---|---|
| id | Unique event identifier |
| source | Origin of the event |
| specversion | Event format specification version |
| type | Event type |
| subject | Resource or entity associated with the event |
| time | Event occurrence time |
| data | Event-specific information |
| datacontenttype | Content type of the event data |

Event Grid supports CloudEvents 1.0 and the Event Grid event schema. The selected schema determines the event structure.

# 🗁 CloudEvents Schema

CloudEvents is a specification for describing event data in a consistent format.

Example CloudEvent:

```json
{
  "specversion": "1.0",
  "id": "event-1001",
  "source": "/orders/service",
  "type": "com.example.order.created",
  "subject": "orders/ORD-1001",
  "time": "2026-11-30T10:00:00Z",
  "datacontenttype": "application/json",
  "data": {
    "orderId": "ORD-1001",
    "amount": 2500,
    "status": "created"
  }
}
```

CloudEvents helps standardize event communication across different platforms and services.

# 🗁 Event Grid Event Schema

The Event Grid event schema is another supported event format.

Example:

```json
{
  "id": "event-1001",
  "eventType": "Microsoft.Storage.BlobCreated",
  "subject": "/blobServices/default/containers/uploads/blobs/report.pdf",
  "eventTime": "2026-11-30T10:00:00Z",
  "data": {
    "api": "PutBlob",
    "contentType": "application/pdf",
    "url": "https://example.blob.core.windows.net/uploads/report.pdf"
  },
  "dataVersion": "1.0",
  "metadataVersion": "1"
}
```

The exact event data depends on the event source and event type.

# 🗁 Topics

A topic is an endpoint where events are published.

Event Grid supports several topic models.

| Topic Type | Purpose |
|---|---|
| System Topic | Represents events from a supported Azure service |
| Custom Topic | Receives events from custom applications |
| Partner Topic | Receives events from integrated partner services |
| Namespace Topic | Provides namespace-based event publishing and subscription capabilities |

A topic provides a logical boundary for event publishing and subscription management.

# 🗁 System Topics

A system topic represents an event source from an Azure service.

For example:

```text
Azure Blob Storage
       |
       v
System Topic
       |
       v
Event Subscription
       |
       v
Azure Function
```

System topics are useful when integrating Azure services without building a custom event-publishing mechanism.

# 🗁 Custom Topics

A custom topic allows an application to publish its own events.

Example:

```text
Order Management API
         |
         v
Custom Event Topic
         |
         v
Azure Event Grid
         |
    +----+----+
    |         |
    v         v
Function   Webhook
```

Custom topics are useful when an application needs to publish domain events to multiple independent consumers.

# 🗁 Partner Topics

Partner topics enable event integration with supported external services.

A partner service publishes events through an integration with Event Grid.

Common architectural scenarios include:

* SaaS application integration.
* Third-party platform notifications.
* External business system events.
* Partner application automation.

Partner availability and onboarding requirements depend on the service provider.

# 🗁 Event Subscriptions

An event subscription defines which events should be delivered and where they should be sent.

A subscription can configure:

* Event type filters.
* Subject filters.
* Advanced filters.
* Destination endpoint.
* Delivery configuration.
* Retry behavior.
* Dead-letter destination.

Example:

```text
Event Topic
     |
     v
Event Subscription
     |
     +---- Event Type Filter
     |
     +---- Subject Filter
     |
     +---- Destination
```

A topic can have multiple subscriptions, allowing different consumers to receive the events they need.

# 🗁 Event Handlers

An event handler is the destination that receives and processes an event.

Common event handlers include:

* Azure Functions.
* Azure Logic Apps.
* Webhooks.
* Azure Service Bus queues.
* Azure Service Bus topics.
* Azure Event Hubs.
* Supported Azure services.

Example:

```mermaid
flowchart TD
    Source["Blob Storage"]
    Grid["Event Grid"]
    Function["Azure Function"]
    Logic["Azure Logic App"]
    Queue["Service Bus Queue"]

    Source --> Grid
    Grid --> Function
    Grid --> Logic
    Grid --> Queue
```

Each handler can perform a different operation based on the same event.

# 🗁 Event Filtering

Event filtering allows subscriptions to receive only relevant events.

Filtering reduces unnecessary event delivery and helps separate application responsibilities.

Common filtering methods include:

* Event type filtering.
* Subject prefix filtering.
* Subject suffix filtering.
* Advanced attribute filtering.

Example:

```text
Event Type:
  Microsoft.Storage.BlobCreated

Subject Prefix:
  /blobServices/default/containers/uploads/

Subject Suffix:
  .pdf
```

This subscription is intended to receive PDF blob-creation events from the specified container path.

# 🗁 Advanced Filters

Advanced filters allow subscriptions to filter events using supported event properties.

Common filtering operations include:

* String equality.
* String prefix.
* String suffix.
* Numeric comparisons.
* Boolean equality.
* Array containment.
* Null checks.

Example:

```text
Filter:
  data.amount

Operator:
  Greater Than

Value:
  1000
```

This can be used to route high-value order events to a specialized processing service.

The supported filter operators depend on the event schema and filtering configuration.

# 🗁 Event Delivery

Event Grid delivers events to subscribed destinations.

Delivery is generally performed using a push model: Event Grid sends an event to the configured handler.

A typical delivery sequence:

```mermaid
sequenceDiagram
    participant P as Publisher
    participant G as Event Grid
    participant H as Event Handler

    P->>G: Publish Event
    G->>G: Match Subscriptions
    G->>H: Deliver Event
    H-->>G: Successful Response
    G-->>P: Publish Accepted
```

A successful publishing response means Event Grid accepted the event. It does not necessarily mean every destination has completed processing it.

# 🗁 Webhook Validation

When configuring a webhook destination, Event Grid validates endpoint ownership before normal event delivery.

The endpoint must correctly handle the subscription validation event and return the required validation response.

This prevents an unauthorized publisher from silently registering an endpoint it does not control.

For webhook integrations, implement the validation protocol supported by the selected event schema and delivery model.

# 🗁 Retry Policies

Event Grid retries delivery when a destination cannot successfully receive an event.

Retry behavior depends on the destination and event delivery configuration.

Common failure conditions include:

* Endpoint unavailable.
* Network connection failure.
* Request timeout.
* Server error.
* Rate limiting.
* Unsuccessful HTTP response.

Retry policies should be configured with appropriate delivery limits and expiration behavior.

# 🗁 Dead-Lettering

Dead-lettering provides a mechanism for retaining events that cannot be successfully delivered after the configured delivery attempts.

An Azure Storage account can be configured as a dead-letter destination for supported Event Grid subscriptions.

Example:

```mermaid
flowchart TD
    Grid["Event Grid"]
    Handler["Event Handler"]
    Success{"Delivery Successful?"}
    Retry["Retry Delivery"]
    Dead["Dead-Letter Storage"]
    Process["Process Event"]

    Grid --> Handler
    Handler --> Success
    Success -->|Yes| Process
    Success -->|No| Retry
    Retry --> Handler
    Retry --> Dead
```

Dead-lettered events should be monitored and reprocessed through a controlled recovery process.

Dead-lettering is not a substitute for application-level error handling.

# 🗁 Event Grid vs Azure Service Bus

Event Grid and Azure Service Bus are both messaging-related services, but they solve different problems.

| Feature | Event Grid | Service Bus |
|---|---|---|
| Primary purpose | Event routing | Enterprise messaging |
| Communication model | Push-based event delivery | Message-based communication |
| Main use case | Reacting to events | Reliable business messaging |
| Message retention | Delivery and dead-letter behavior | Configurable message storage and retention |
| Message ordering | Not a general ordered-message processing service | Sessions can support ordered processing |
| Filtering | Event subscription filters | Subscription rules and filters |
| Typical example | Blob created event | Order-processing queue |

Choose Event Grid when services need to react to events. Choose Service Bus when applications need richer message-broker capabilities such as queues, durable messaging, and sessions.

# 🗁 Event Grid vs Event Hubs

Event Grid and Event Hubs also serve different architectural purposes.

| Feature | Event Grid | Event Hubs |
|---|---|---|
| Primary purpose | Event routing | Event streaming |
| Data pattern | Discrete events | Continuous event streams |
| Consumer model | Event subscriptions | Consumer groups |
| Typical workload | Resource and application notifications | Telemetry and large-scale streaming |
| Retention | Delivery-oriented | Configurable event retention |
| Example | File created notification | Millions of device telemetry events |

Use Event Hubs for high-throughput telemetry and streaming workloads. Use Event Grid for routing discrete events to interested handlers.

# 🗁 Event Grid vs Logic Apps

| Feature | Event Grid | Logic Apps |
|---|---|---|
| Primary responsibility | Event distribution | Workflow orchestration |
| Main operation | Route events | Execute business processes |
| Workflow designer | No general-purpose workflow designer | Visual workflow designer |
| Event subscriptions | Core capability | Can consume events through supported triggers |
| Integration | Event routing | Connectors and workflow actions |

These services are often used together.

Event Grid detects and routes an event, while Logic Apps performs the business workflow.

# 🗁 Integration with Azure Functions

Azure Functions is a common Event Grid event handler.

A function can be triggered when an event is delivered through an Event Grid trigger binding.

Example:

```text
Blob Created
     |
     v
Event Grid
     |
     v
Azure Function
     |
     v
Process Uploaded File
```

A simplified C# function using the isolated worker model:

```csharp
using Azure.Messaging;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

public class BlobCreatedFunction
{
    private readonly ILogger<BlobCreatedFunction> _logger;

    public BlobCreatedFunction(
        ILogger<BlobCreatedFunction> logger)
    {
        _logger = logger;
    }

    [Function("BlobCreatedFunction")]
    public void Run(
        [EventGridTrigger] CloudEvent cloudEvent)
    {
        _logger.LogInformation(
            "Event type: {EventType}",
            cloudEvent.Type);

        _logger.LogInformation(
            "Event ID: {EventId}",
            cloudEvent.Id);
    }
}
```

The project must include the appropriate Azure Functions Event Grid extension and Azure SDK dependencies.

# 🗁 Integration with Logic Apps

Logic Apps can consume Event Grid events through supported event triggers and connectors.

Example:

```text
Azure Resource Event
         |
         v
Azure Event Grid
         |
         v
Azure Logic Apps
         |
         v
Validate Event
         |
         v
Send Notification
         |
         v
Update Business Record
```

This combination is useful when event reception should initiate a multi-step business workflow.

# 🗁 Integration with Azure Service Bus

Event Grid can route events to supported Service Bus destinations.

This creates an architecture where event notification and durable business-message processing are separate responsibilities.

Example:

```mermaid
flowchart LR
    Producer["Order Service"]
    Grid["Event Grid"]
    Queue["Service Bus Queue"]
    Worker["Background Worker"]
    Database["Database"]

    Producer --> Grid
    Grid --> Queue
    Queue --> Worker
    Worker --> Database
```

The background worker processes queued messages independently of the event producer.

# 🗁 Event Grid Namespaces

Event Grid namespaces provide a namespace-based model for publishing and consuming events.

They support capabilities such as:

* Namespace topics.
* MQTT-related messaging capabilities.
* Pull-based event consumption.
* Push-based delivery where supported.
* More advanced event communication scenarios.

Namespace capabilities and protocol support differ from the classic custom-topic and system-topic model.

Choose the namespace model when the application requires its specific messaging capabilities rather than assuming it is interchangeable with every Event Grid topic type.

# 🗁 Security

Event Grid security includes publisher authentication, subscriber authentication, authorization, and network controls.

Recommended practices include:

* Use Microsoft Entra ID authentication where supported.
* Prefer managed identity for Azure service integrations.
* Apply least-privilege role assignments.
* Protect access keys and shared access signatures.
* Use private connectivity where supported.
* Validate webhook endpoints.
* Restrict event publishing permissions.
* Avoid placing sensitive information in event payloads unnecessarily.
* Monitor authorization failures.
* Rotate credentials when key-based authentication is required.

For production deployments, select the authentication mechanism based on the topic type, destination, and supported integration.

# 🗁 Monitoring

Azure Event Grid integrates with Azure Monitor for operational visibility.

Monitoring should cover:

* Published event volume.
* Successful delivery.
* Failed delivery.
* Delivery latency.
* Dead-lettered events.
* Authentication failures.
* Throttling and service errors.

Diagnostic settings can send supported logs and metrics to configured monitoring destinations.

Create alerts for persistent delivery failures and unexpected event-volume changes.

# 🗁 Azure CLI Management

Azure CLI can manage Event Grid resources.

**Log in:**

```bash
az login
```

**Select a subscription:**

```bash
az account set \
  --subscription "<SUBSCRIPTION_ID>"
```

**Create a resource group:**

```bash
az group create \
  --name rg-event-grid-demo \
  --location eastus
```

**Create a custom topic:**

```bash
az eventgrid topic create \
  --name eg-orders-demo \
  --resource-group rg-event-grid-demo \
  --location eastus
```

**Show topic details:**

```bash
az eventgrid topic show \
  --name eg-orders-demo \
  --resource-group rg-event-grid-demo
```

**List custom topics:**

```bash
az eventgrid topic list \
  --resource-group rg-event-grid-demo
```

**Delete a custom topic:**

```bash
az eventgrid topic delete \
  --name eg-orders-demo \
  --resource-group rg-event-grid-demo
```

Event subscription creation requires a valid destination and the appropriate destination-specific configuration. Use the current Azure CLI command reference for the selected endpoint type.

# 🗁 Troubleshooting

Common Event Grid problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Events not received | Subscription misconfiguration | Inspect subscription filters and destination |
| Webhook validation failure | Incorrect validation response | Verify webhook validation implementation |
| Delivery failures | Destination unavailable | Inspect endpoint health and delivery metrics |
| Duplicate processing | At-least-once delivery behavior | Implement idempotent handlers |
| Unexpected event volume | Incorrect filtering | Review event types and advanced filters |
| Authorization failure | Missing permissions | Check identity and role assignments |
| Dead-lettered events | Repeated delivery failures | Inspect dead-letter storage |
| Delayed processing | Slow or throttled handler | Review latency, concurrency, and destination capacity |

# 🗁 Duplicate Event Handling

Event delivery can result in duplicate processing attempts.

Consumers should therefore be designed to handle repeated events safely.

A common approach is to track processed event IDs.

Example:

```text
Receive Event
     |
     v
Check Event ID
     |
     v
Already Processed?
     |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
 Ignore   Process
           |
           v
      Save Event ID
```

The event ID should be stored with appropriate durability and concurrency controls.

This approach helps prevent duplicate business operations such as charging a customer twice or creating duplicate orders.

# 🗁 Best Practices

Recommended Azure Event Grid practices:

* Design applications around meaningful domain events.
* Use CloudEvents when interoperability is important.
* Keep event payloads focused and reasonably small.
* Avoid embedding unnecessary sensitive information.
* Use event filters to reduce irrelevant deliveries.
* Make event handlers idempotent.
* Expect duplicate delivery attempts.
* Configure dead-lettering where supported and appropriate.
* Monitor delivery failures and latency.
* Implement retry-aware consumers.
* Avoid using Event Grid as a replacement for durable business queues.
* Use Service Bus for workflows requiring richer queue semantics.
* Use Event Hubs for high-volume streaming workloads.
* Apply least-privilege permissions.
* Use managed identity where supported.
* Separate event publishers from event consumers.
* Version event contracts carefully.
* Document event types and payload schemas.
* Test webhook validation and failure scenarios.
* Establish a dead-letter recovery procedure.

# 🗁 Practical Lab

**Objective:** Build an event-driven file-processing system using Azure Blob Storage, Event Grid, and Azure Functions.

**Requirements:**

* Azure subscription.
* Azure Storage Account.
* Azure Function App.
* Azure Event Grid support in the selected region.
* Appropriate permissions to configure event subscriptions.

**Step 1: Create a Resource Group**

```bash
az group create \
  --name rg-event-grid-lab \
  --location eastus
```

**Step 2: Create a Storage Account**

Choose a globally unique storage account name.

```bash
az storage account create \
  --name <UNIQUE_STORAGE_ACCOUNT_NAME> \
  --resource-group rg-event-grid-lab \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2
```

**Step 3: Create a Blob Container**

```bash
az storage container create \
  --name uploads \
  --account-name <UNIQUE_STORAGE_ACCOUNT_NAME> \
  --auth-mode login
```

**Step 4: Create an Azure Function App**

Create a Function App using a supported hosting plan and runtime.

**Step 5: Implement an Event Grid Trigger**

Create a function that receives and logs the event ID, event type, and relevant blob information.

**Step 6: Create an Event Subscription**

Configure the Storage Account as the event source and the Azure Function as the destination.

Select the blob-created event type.

**Step 7: Upload a Test File**

```bash
echo "Event Grid Lab" > sample.txt
```

Upload the file using an authenticated storage command:

```bash
az storage blob upload \
  --account-name <UNIQUE_STORAGE_ACCOUNT_NAME> \
  --container-name uploads \
  --name sample.txt \
  --file sample.txt \
  --auth-mode login
```

**Step 8: Verify Event Delivery**

Inspect the Function App logs and confirm that the function received the event.

**Step 9: Test Failure Handling**

Temporarily make the destination unavailable in a controlled test environment.

Observe delivery failures and retry behavior.

**Step 10: Review Monitoring**

Inspect Event Grid metrics, subscription configuration, and Function App execution logs.

# 🗁 Knowledge Check

1. What is Azure Event Grid?
2. What is event-driven architecture?
3. What is an event producer?
4. What is an event handler?
5. What is an event topic?
6. What is an event subscription?
7. What is the difference between system topics and custom topics?
8. What is a partner topic?
9. What information is commonly included in a CloudEvent?
10. What is the Event Grid event schema?
11. What is the purpose of event filtering?
12. What is an advanced filter?
13. How does event delivery work?
14. Why does Event Grid validate webhook endpoints?
15. What happens when an event handler is unavailable?
16. What is dead-lettering?
17. How can duplicate event processing be prevented?
18. What is the difference between Event Grid and Service Bus?
19. What is the difference between Event Grid and Event Hubs?
20. How can Event Grid trigger an Azure Function?
21. How can Event Grid integrate with Logic Apps?
22. What are Event Grid namespaces?
23. How does managed identity improve security?
24. Which metrics should be monitored in production?
25. How would you design an event-driven file-processing architecture?
26. How would you build a reliable order-notification system using Event Grid and Service Bus?

# 🗁 Official Documentation

* [Azure Event Grid Overview](https://learn.microsoft.com/azure/event-grid/overview)
* [Event Grid Concepts](https://learn.microsoft.com/azure/event-grid/concepts)
* [CloudEvents Schema](https://learn.microsoft.com/azure/event-grid/cloud-event-schema)
* [Event Grid Event Schema](https://learn.microsoft.com/azure/event-grid/event-schema)
* [Event Subscriptions](https://learn.microsoft.com/azure/event-grid/concepts#event-subscriptions)
* [Event Filtering](https://learn.microsoft.com/azure/event-grid/event-filtering)
* [Event Delivery and Retry](https://learn.microsoft.com/azure/event-grid/delivery-and-retry)
* [Dead-Letter Events](https://learn.microsoft.com/azure/event-grid/dead-letter-event-subscriptions)
* [Event Grid with Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-bindings-event-grid-trigger)
* [Event Grid Namespaces](https://learn.microsoft.com/azure/event-grid/namespace-overview)
* [Monitor Event Grid](https://learn.microsoft.com/azure/event-grid/monitor-event-delivery)
* [Azure CLI Event Grid Reference](https://learn.microsoft.com/cli/azure/eventgrid)

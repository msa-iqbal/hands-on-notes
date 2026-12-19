# Event Sources

An event source is a system, service, application, or external component that generates events and makes them available for processing.

In serverless architectures, event sources initiate function execution or deliver messages to event-processing services. They allow applications to react to changes, user actions, scheduled operations, incoming messages, and external system notifications without continuously running application servers.

Understanding event sources is essential for designing event-driven applications that are reliable, scalable, and loosely coupled.

# 🗁 What Is an Event Source?

An event source is the origin of an event.

Examples include:

* A file uploaded to object storage.
* A new message published to a queue.
* A database record being inserted or modified.
* An HTTP request received by an API.
* A scheduled task reaching its execution time.
* A payment provider sending a webhook.
* An IoT device reporting a sensor reading.

The event source generates or exposes information about something that has happened. An event delivery mechanism then makes that information available to a consumer.

### 🖆 Basic Event Source Architecture

```mermaid
flowchart LR
    A["Event Source"] --> B["Event"]
    B --> C["Delivery Mechanism"]
    C --> D["Event Consumer"]
    D --> E["Application Logic"]
    E --> F["Database or External Service"]
```

# 🗁 Event Source Components

A typical event-driven integration contains several components.

| Component | Responsibility |
|---|---|
| Event producer | Creates or publishes events |
| Event source | Represents the origin of an event |
| Event payload | Contains event data and metadata |
| Event transport | Delivers events to consumers |
| Event router | Routes events based on configured rules |
| Event consumer | Receives and processes events |
| Event destination | Receives the result or output of processing |

These responsibilities can be combined in a single managed service or distributed across multiple services.

# 🗁 Common Types of Event Sources

### 🖆 Object Storage Events

Object storage systems can generate events when objects are created, modified, or deleted.

Examples:

* File upload.
* Object deletion.
* Object restoration.
* Object metadata changes.

Typical use cases:

* Image resizing.
* Document processing.
* Video transcoding.
* File validation.
* Malware scanning.
* Data ingestion.

Example architecture:

```mermaid
flowchart TD
    A["User Uploads File"] --> B["Object Storage"]
    B --> C["Object Created Event"]
    C --> D["Event Router"]
    D --> E["Serverless Function"]
    E --> F["Process File"]
    F --> G["Store Processed Result"]
```

Cloud examples:

* Amazon S3 event notifications.
* Azure Blob Storage events.
* Google Cloud Storage events.

### 🖆 Queue-Based Events

Message queues store messages until consumers retrieve and process them.

Queues are useful when producers and consumers need to operate independently.

Typical use cases:

* Background jobs.
* Email delivery.
* Order processing.
* Payment workflows.
* Task distribution.
* Workload buffering.

Example architecture:

```mermaid
flowchart LR
    A["Application"] --> B["Message Queue"]
    B --> C["Consumer or Poller"]
    C --> D["Serverless Function"]
    D --> E["Process Message"]
    E --> F["Update Database"]
```

Cloud examples:

* Amazon Simple Queue Service (SQS).
* Azure Service Bus queues.
* Google Cloud Pub/Sub subscriptions.

A queue commonly distributes work among competing consumers. Multiple consumers do not necessarily receive independent copies of every message.

### 🖆 Publish-Subscribe Events

Publish-subscribe systems allow producers to publish events to a topic or event channel. Multiple subscribers can receive their own deliveries.

Typical use cases:

* Notifications.
* Order status updates.
* Microservice communication.
* Audit events.
* Real-time application updates.

Example:

```mermaid
flowchart TD
    A["Order Service"] --> B["Event Topic"]
    B --> C["Email Subscriber"]
    B --> D["Inventory Subscriber"]
    B --> E["Analytics Subscriber"]
    C --> F["Send Email"]
    D --> G["Update Inventory"]
    E --> H["Record Analytics"]
```

Cloud examples:

* Amazon SNS.
* Azure Service Bus topics.
* Google Cloud Pub/Sub topics.

A topic-based system can distribute the same logical event to multiple subscribers, depending on subscription configuration.

### 🖆 Event Bus Sources

An event bus receives events from applications and services and routes them to targets according to rules.

Typical use cases:

* Cross-service integration.
* Business event routing.
* Application event distribution.
* SaaS integrations.
* Multi-service workflows.

Example:

```mermaid
flowchart TD
    A["Application"] --> D["Event Bus"]
    B["Storage Service"] --> D
    C["External SaaS"] --> D
    D --> E{"Routing Rules"}
    E -->|Order Events| F["Order Function"]
    E -->|User Events| G["User Function"]
    E -->|Audit Events| H["Audit Processor"]
```

Cloud examples:

* Amazon EventBridge.
* Azure Event Grid.
* Google Cloud Eventarc.

An event bus is different from a traditional work queue. Its primary responsibility is event routing and distribution rather than simply holding tasks for competing workers.

### 🖆 Database Change Events

Databases can expose events when records or documents change.

These events may be captured through:

* Change data capture (CDC).
* Database transaction logs.
* Change streams.
* Database-native event notifications.
* Managed database integration services.

Typical use cases:

* Synchronizing databases.
* Updating search indexes.
* Maintaining analytics pipelines.
* Triggering business workflows.
* Propagating data changes to other services.

Example:

```mermaid
flowchart TD
    A["Application"] --> B["Database"]
    B --> C["Database Change Stream"]
    C --> D["Event Consumer"]
    D --> E["Serverless Function"]
    E --> F["Update Search Index"]
    E --> G["Publish Domain Event"]
```

Cloud examples:

* Amazon DynamoDB Streams.
* Amazon RDS integrations with change data capture tools.
* Azure Cosmos DB change feed.
* Google Cloud database integrations and change data capture services.

Database change events may contain sensitive information. Event payloads should expose only the data necessary for downstream processing.

### 🖆 HTTP Requests and Webhooks

HTTP requests can directly trigger serverless functions or enter an event-processing system through an API gateway or webhook endpoint.

A webhook is an HTTP callback sent by one system to notify another system about an event.

Typical use cases:

* Payment notifications.
* User registration events.
* Repository activity notifications.
* Subscription changes.
* External application integrations.

Example:

```mermaid
sequenceDiagram
    participant P as External Provider
    participant G as API Gateway
    participant F as Serverless Function
    participant Q as Message Queue

    P->>G: HTTP Webhook
    G->>F: Forward Request
    F->>F: Validate Signature
    F->>Q: Publish Event
    F-->>P: Acknowledge Request
    Q->>F: Process Event Asynchronously
```

Important webhook practices:

* Verify signatures or authentication tokens.
* Validate request payloads.
* Use replay protection where supported.
* Acknowledge requests promptly.
* Process expensive operations asynchronously.
* Make handlers idempotent.
* Handle provider retries and duplicate deliveries.

### 🖆 Scheduled Events

A scheduler generates events according to configured time-based rules.

Typical use cases:

* Daily reports.
* Database cleanup.
* Expired session removal.
* Automated backups.
* Periodic synchronization.
* Scheduled notifications.

Example:

```mermaid
flowchart TD
    A["Scheduler"] --> B["Scheduled Event"]
    B --> C["Serverless Function"]
    C --> D["Execute Scheduled Task"]
    D --> E["Store Result"]
```

Cloud examples:

* Amazon EventBridge Scheduler.
* Azure Functions timer trigger.
* Google Cloud Scheduler with an HTTP or event-driven target.

Time zones, daylight saving transitions, missed executions, retries, and duplicate invocations should be considered when designing scheduled workloads. UTC is often a useful default for infrastructure schedules.

# 🗁 Push-Based and Pull-Based Delivery

Event sources can deliver events using different communication models.

### 🖆 Push-Based Delivery

In a push-based model, the source or event-routing service sends an event to a target.

```mermaid
flowchart LR
    A["Event Source"] -->|Push| B["Function Endpoint"]
    B --> C["Process Event"]
```

Characteristics:

* The source initiates delivery.
* The consumer exposes or is configured as a target.
* Delivery retries may be managed by the source.
* The consumer must handle duplicate deliveries when they are possible.

Examples include webhook delivery, EventBridge targets, and Azure Event Grid event delivery.

### 🖆 Pull-Based Delivery

In a pull-based model, the consumer or managed polling mechanism retrieves available events or messages from a source.

```mermaid
flowchart LR
    A["Queue or Stream"] --> B["Poller"]
    B -->|Retrieve Events| C["Consumer Function"]
    C --> D["Process Records"]
    D --> E["Checkpoint or Acknowledge"]
```

Characteristics:

* Consumers retrieve available messages.
* Processing can be controlled through batching and concurrency settings.
* Acknowledgment or checkpointing determines processing progress.
* Messages may become available again if processing fails, depending on the source.

Examples include SQS event source mappings, Kinesis consumers, and Pub/Sub pull subscriptions.

### 🖆 Push vs Pull Comparison

| Characteristic | Push | Pull |
|---|---|---|
| Initiator | Source or router | Consumer or poller |
| Delivery | Sent to target | Retrieved by consumer |
| Consumer control | Depends on target integration | Often more control over retrieval |
| Common use | Webhooks and event routing | Queues and streams |
| Scaling | Depends on source and target behavior | Depends on polling and consumer configuration |
| Failure handling | Source-specific retries | Acknowledgment, visibility, or checkpoint behavior |

Some managed services use an intermediary polling component to connect a queue or stream to a function. Therefore, a serverless function may appear event-triggered even though the underlying integration uses polling.

# 🗁 Cloud Provider Event Sources

### 🖆 Amazon Web Services

Common AWS event sources include:

| Service | Event Source Capability |
|---|---|
| Amazon S3 | Object storage notifications |
| Amazon SQS | Queue messages |
| Amazon SNS | Topic notifications |
| Amazon EventBridge | Event routing and scheduled events |
| Amazon DynamoDB Streams | Database change events |
| Amazon Kinesis | Streaming records |
| Amazon API Gateway | HTTP requests |
| Amazon EventBridge Scheduler | Time-based events |

AWS Lambda can integrate with these sources through direct service integrations, event source mappings, or other supported mechanisms.

### 🖆 Microsoft Azure

Common Azure event sources include:

| Service | Event Source Capability |
|---|---|
| Azure Blob Storage | Storage events |
| Azure Queue Storage | Queue messages |
| Azure Service Bus | Queue and topic messages |
| Azure Event Grid | Event routing |
| Azure Event Hubs | Streaming events |
| Azure Cosmos DB | Change feed |
| Azure Functions HTTP Trigger | HTTP requests |
| Azure Functions Timer Trigger | Scheduled execution |

Azure Functions supports multiple trigger types and bindings for connecting functions to external services.

### 🖆 Google Cloud Platform

Common Google Cloud event sources include:

| Service | Event Source Capability |
|---|---|
| Cloud Storage | Object storage events |
| Pub/Sub | Messaging events |
| Eventarc | Event routing |
| Cloud Scheduler | Scheduled execution |
| Firestore | Database events |
| Cloud SQL integrations | Database change processing through supported integrations |
| Cloud Run functions HTTP triggers | HTTP requests |

Eventarc can route supported events to Cloud Run services and other supported destinations.

# 🗁 Event Source Selection

Choosing an appropriate event source depends on the application's communication and processing requirements.

Consider the following factors:

| Factor | Questions |
|---|---|
| Event origin | Where does the event originate? |
| Delivery model | Is push or pull delivery more appropriate? |
| Throughput | How many events must be handled? |
| Latency | How quickly must events be processed? |
| Ordering | Does processing require ordered events? |
| Durability | Must events remain available during consumer downtime? |
| Delivery guarantees | Can events be delivered more than once? |
| Filtering | Can irrelevant events be excluded early? |
| Replay | Must historical events be processed again? |
| Security | How will producers and consumers be authenticated? |
| Cost | What are the storage, request, transfer, and processing costs? |

### 🖆 Example Selection Scenarios

| Requirement | Suitable Event Source |
|---|---|
| Process uploaded images | Object storage events |
| Execute background jobs | Message queue |
| Notify multiple services | Publish-subscribe topic |
| Route business events | Event bus |
| Synchronize database changes | Change data capture |
| Receive payment notifications | Webhook endpoint |
| Generate daily reports | Scheduler |
| Process continuous sensor data | Streaming platform |

# 🗁 Reliability and Security Considerations

### 🖆 Duplicate Events

Some event sources provide at-least-once delivery. The same event may therefore be delivered more than once.

Use idempotent processing and stable event identifiers to prevent duplicate side effects.

### 🖆 Event Ordering

Not all event sources guarantee ordering. Even when ordering is supported, it may be limited to a partition, message group, or individual key.

Design consumers around the actual ordering guarantees of the selected service.

### 🖆 Retry Handling

Retries can recover from temporary failures, but repeated delivery can also cause duplicate processing.

Define retry limits, failure destinations, and recovery procedures according to the event source.

### 🖆 Dead-Letter Queues

A dead-letter queue (DLQ) or equivalent failure destination can isolate messages that cannot be processed successfully.

This makes it possible to investigate failures and perform controlled redrive or replay operations.

### 🖆 Authentication and Authorization

Restrict which systems can publish events and which consumers can access them.

Use service identities, scoped permissions, authenticated endpoints, and encrypted transport where supported.

### 🖆 Payload Validation

Validate event schemas and required fields before processing. Treat external event payloads as untrusted input.

### 🖆 Sensitive Data

Avoid placing passwords, access tokens, or unnecessary personal information in event payloads. Apply appropriate encryption, access controls, and retention policies.

# 🗁 Practical Example: Order Event Processing

Consider an e-commerce application that publishes an event whenever a customer places an order.

```mermaid
flowchart TD
    A["Customer Places Order"] --> B["Order Service"]
    B --> C["Publish OrderCreated Event"]
    C --> D["Event Bus"]
    D --> E["Inventory Function"]
    D --> F["Notification Function"]
    D --> G["Analytics Function"]
    E --> H["Update Inventory"]
    F --> I["Send Confirmation"]
    G --> J["Record Order Metrics"]
```

A possible event payload:

```json
{
  "eventId": "evt-10025",
  "eventType": "order.created",
  "eventVersion": "1.0",
  "occurredAt": "2026-12-01T10:30:00Z",
  "data": {
    "orderId": "ORD-10025",
    "customerId": "CUS-501",
    "totalAmount": 125.50,
    "currency": "USD"
  }
}
```

The event contains an identifier, event type, version, timestamp, and business data.

Each consumer processes the event independently:

* Inventory processing updates available stock.
* Notification processing sends an order confirmation.
* Analytics processing records business metrics.

Each consumer should handle duplicate delivery safely and report processing failures independently.

# 🗁 Hands-On Lab

### 🖆 Lab: Build an Event-Driven File Processing Workflow

**Objective:** Create a workflow in which uploading a file triggers serverless processing.

**Architecture:**

```mermaid
flowchart TD
    A["Upload File"] --> B["Object Storage"]
    B --> C["Storage Event"]
    C --> D["Serverless Function"]
    D --> E["Validate File"]
    E --> F{"Valid?"}
    F -->|Yes| G["Process File"]
    F -->|No| H["Record Failure"]
    G --> I["Save Processed Output"]
    H --> J["Send Error Notification"]
```

**Tasks:**

1. Create an object storage bucket or container.
2. Configure an object-created event notification.
3. Create a serverless function.
4. Configure the storage event as its trigger.
5. Read the event payload in the function.
6. Extract the uploaded object's name and location.
7. Validate the file type and size.
8. Process a valid file.
9. Store the processing result.
10. Configure logging and failure handling.
11. Upload several test files.
12. Verify successful and unsuccessful processing.

**Expected Result:**

Uploading a supported file should automatically trigger the function and produce a processed output. Invalid files should be handled without silently losing the event.

# 🗁 Knowledge Check

1. What is an event source?
2. How does a queue differ from a publish-subscribe topic?
3. What is the difference between push-based and pull-based delivery?
4. Which event source is appropriate for detecting object uploads?
5. What is database change data capture?
6. How do webhooks communicate events?
7. Why should webhook signatures be verified?
8. What is the purpose of a scheduler?
9. Why must consumers handle duplicate events?
10. How do dead-letter queues support event processing?

# 🗁 Key Takeaways

* Event sources generate or expose events for downstream processing.
* Storage, queues, topics, event buses, databases, HTTP endpoints, and schedulers are common event sources.
* Push and pull are different event delivery models.
* Cloud providers offer managed integrations between event sources and serverless compute.
* Delivery guarantees, ordering, retries, and replay capabilities vary by service.
* Idempotency, authentication, payload validation, and failure handling are essential for reliable event-driven systems.
* Select event sources according to workload requirements rather than choosing a service based only on familiarity.

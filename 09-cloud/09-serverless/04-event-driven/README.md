# Event-Driven Architecture

The `04-EVENT-DRIVEN/` section explores **event-driven architecture (EDA)** and its role in modern serverless applications.

Event-driven architecture allows independent components to communicate through events. Instead of directly depending on other services, a component publishes an event when something happens, and interested consumers process that event.

This approach supports loosely coupled systems, asynchronous processing, independent scaling, and integration between distributed services.

# 🗁 Learning Objectives

By completing this section, you will understand:

* Event-driven architecture and its fundamental concepts.
* Event producers, consumers, and brokers.
* Event structures, payloads, and schemas.
* Different types of event sources.
* Synchronous and asynchronous event processing.
* Event routing, filtering, and delivery.
* Event processing strategies and patterns.
* Retry policies, dead-letter queues, and error handling.
* Event ordering, idempotency, and duplicate detection.
* Reliable and scalable event-driven application design.

# 🗁 Section Structure

| File | Description |
|---|---|
| `01-events.md` | Event fundamentals, producers, consumers, event payloads, and event-driven architecture |
| `02-event-sources.md` | Event sources, triggers, cloud events, and event integration |
| `03-event-processing.md` | Event processing models, delivery, retries, ordering, reliability, and error handling |

# 🗁 Event-Driven Architecture Overview

An event-driven system consists of producers, an event transport or broker, and consumers.

```mermaid
flowchart TD
    A["Event Producers"] --> B["Event Broker or Router"]
    B --> C["Event Consumer A"]
    B --> D["Event Consumer B"]
    B --> E["Event Consumer C"]

    C --> F["Business Operation A"]
    D --> G["Business Operation B"]
    E --> H["Business Operation C"]
```

# 🗁 Core Components

**Event Producer**

Creates and publishes an event when an application occurrence takes place.

**Event Consumer**

Receives events and performs the required processing.

**Event Broker**

Receives, routes, buffers, or delivers events between producers and consumers.

**Event Schema**

Defines the structure and expected data types of an event.

**Event Handler**

Contains the application logic that processes an incoming event.

# 🗁 Common Event Sources

Events can originate from different application and infrastructure components.

| Event Source | Example |
|---|---|
| HTTP APIs | Customer submits an order |
| Object Storage | A file is uploaded |
| Database | A record is inserted or updated |
| Message Queue | A new message becomes available |
| Event Bus | A business event is published |
| Scheduler | A scheduled execution time is reached |
| IoT Device | A sensor reports a measurement |
| External Service | A payment provider sends a webhook |

# 🗁 Event Processing Flow

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Event Broker
    participant C as Consumer
    participant D as Database

    P->>B: Publish Event
    B-->>P: Accept Event
    B->>C: Deliver Event
    C->>D: Process and Update Data
    D-->>C: Processing Result
    C-->>B: Acknowledge Event
```

The actual delivery and acknowledgment mechanisms depend on the messaging service and event source.

# 🗁 Event-Driven Communication Models

**Direct Event Invocation**

An event source invokes a function or service directly.

**Event Routing**

An event router evaluates event attributes and forwards events to matching targets.

**Message Queue**

A queue buffers messages until consumers process them.

**Publish-Subscribe**

Multiple subscribers receive events published to a topic or equivalent distribution mechanism.

**Event Streaming**

Events are stored in an ordered stream or log and consumed by independent applications.

# 🗁 Event-Driven Reliability

Reliable event processing requires careful handling of:

* Duplicate event delivery.
* Processing failures.
* Retry behavior.
* Event ordering.
* Dead-letter queues.
* Idempotency.
* Event schema compatibility.
* Durable event storage.
* Observability and monitoring.

# 🗁 Cloud Provider Services

| Provider | Relevant Services |
|---|---|
| AWS | EventBridge, SNS, SQS, Lambda |
| Microsoft Azure | Event Grid, Service Bus, Event Hubs, Azure Functions |
| Google Cloud | Eventarc, Pub/Sub, Cloud Run functions |

These services provide different capabilities and delivery semantics. Select a service according to the required communication model rather than treating all event services as interchangeable.

# 🗁 Recommended Learning Path

1. Study `01-events.md` to understand events and the fundamental architecture.
2. Study `02-event-sources.md` to explore where events originate and how they trigger processing.
3. Study `03-event-processing.md` to learn how events are delivered, processed, retried, and monitored.

# 🗁 Practical Outcome

After completing this section, you should be able to:

* Design event-driven application architectures.
* Identify suitable event sources.
* Publish and consume events.
* Integrate serverless functions with messaging services.
* Design event schemas and versioning strategies.
* Handle duplicate events and processing failures.
* Apply retry and dead-letter strategies.
* Build reliable asynchronous workflows.
* Monitor and troubleshoot event-driven applications.

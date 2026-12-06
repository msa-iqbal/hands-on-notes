# Events in Serverless Computing

An **event** is a record of something that has happened within a system. It represents a change, action, or occurrence that may trigger another operation.

In serverless architectures, events are fundamental building blocks. They allow independent services and functions to communicate without requiring continuous direct interaction.

For example, when a customer places an order, the application can publish an order-created event. Other services can independently react to that event to update inventory, process payment, and send notifications.

This approach is known as **event-driven architecture (EDA)**.

# 🗁 Learning Objectives

By completing this topic, you will understand:

* What events are and how they work.
* The role of events in serverless architectures.
* Event producers and consumers.
* Event payloads and schemas.
* Synchronous and asynchronous communication.
* Event-driven processing patterns.
* Event delivery guarantees.
* Event ordering and duplicate delivery.
* Event filtering and routing.
* Event reliability and observability.

# 🗁 What Is an Event?

An event is an immutable representation of an occurrence that has already happened.

Examples include:

* A customer registered.
* An order was created.
* A payment was completed.
* A file was uploaded.
* A database record was updated.
* A serverless function completed processing.
* A scheduled task reached its execution time.

An event describes something that happened rather than simply requesting that something happen.

For example:

```json
{
  "event_id": "evt-1001",
  "event_type": "order.created",
  "occurred_at": "2026-12-01T10:30:00Z",
  "data": {
    "order_id": "ORD-1001",
    "customer_id": "CUS-2001",
    "total": 150.00
  }
}
```

This event indicates that an order was created.

A consumer can use the information to perform additional processing.

# 🗁 Event-Driven Architecture

Event-driven architecture is a software architecture in which components communicate by producing and consuming events.

Instead of requiring one service to directly invoke every other service, a producer publishes an event and interested consumers process it independently.

```mermaid id="v8p4xk"
flowchart TD
    A["Order Service"] --> B["Publish Order Created Event"]
    B --> C["Event Broker"]
    C --> D["Inventory Consumer"]
    C --> E["Payment Consumer"]
    C --> F["Notification Consumer"]
    D --> G["Update Inventory"]
    E --> H["Process Payment"]
    F --> I["Send Confirmation"]
```

This architecture supports loose coupling and asynchronous processing.

# 🗁 Event Producers

An event producer is a component that creates and publishes events.

Common producers include:

* Web applications.
* Mobile applications.
* Serverless functions.
* Databases.
* Object storage services.
* Message queues.
* Scheduled jobs.
* External SaaS platforms.
* IoT devices.

Example:

An order service publishes an event after successfully creating an order.

```python
event = {
    "event_type": "order.created",
    "order_id": "ORD-1001",
    "customer_id": "CUS-2001"
}

publish_event(event)
```

The producer should publish the event only when the corresponding business operation has reached the intended state.

# 🗁 Event Consumers

An event consumer receives and processes events.

A consumer may be:

* A serverless function.
* A containerized service.
* A background worker.
* A message-processing application.
* A workflow.
* Another event-driven system.

Example:

```python
def handle_order_created(event):
    order_id = event["order_id"]

    update_inventory(order_id)
    send_order_notification(order_id)
```

In production systems, independent responsibilities are generally better handled by separate consumers so that failures and scaling can be managed independently.

# 🗁 Event Producer and Consumer Flow

```mermaid id="p7k3mz"
sequenceDiagram
    participant P as Producer
    participant B as Event Broker
    participant C1 as Consumer A
    participant C2 as Consumer B

    P->>B: Publish Event
    B-->>P: Accept Event
    B->>C1: Deliver Event
    B->>C2: Deliver Event
    C1->>C1: Process Event
    C2->>C2: Process Event
    C1-->>B: Acknowledge
    C2-->>B: Acknowledge
```

The actual acknowledgment and delivery behavior depends on the event transport and provider.

# 🗁 Event Payload

An event payload contains the information associated with an event.

A well-designed event payload usually includes:

| Field | Purpose |
|---|---|
| `event_id` | Unique event identifier |
| `event_type` | Describes the event |
| `source` | Identifies the producer |
| `occurred_at` | Records when the event occurred |
| `subject` | Identifies the affected resource |
| `data` | Contains event-specific information |
| `schema_version` | Identifies the payload schema version |

Example:

```json
{
  "event_id": "evt-2026-0001",
  "event_type": "user.registered",
  "source": "user-service",
  "occurred_at": "2026-12-01T10:30:00Z",
  "subject": "users/USR-1001",
  "schema_version": "1.0",
  "data": {
    "user_id": "USR-1001",
    "email": "user@example.com"
  }
}
```

A consistent event structure improves interoperability between services.

# 🗁 Event Naming Conventions

Event names should clearly communicate what happened.

Examples:

```text
user.registered
user.profile.updated
order.created
order.cancelled
payment.completed
payment.failed
inventory.reserved
file.uploaded
invoice.generated
```

Recommended naming practices:

* Use consistent naming conventions.
* Describe completed business occurrences.
* Avoid vague names such as `update` or `process`.
* Keep event names stable.
* Avoid including sensitive information in event names.
* Document the meaning of every event type.

# 🗁 Event vs Command

Events and commands are related but represent different concepts.

A command requests that an operation be performed.

An event reports that something has happened.

| Feature | Event | Command |
|---|---|---|
| Meaning | Something happened | Perform an operation |
| Intent | Descriptive | Directive |
| Typical naming | `order.created` | `create.order` |
| Ownership | Published by the producer | Sent to a responsible handler |
| Expected result | Consumers react independently | A handler attempts the requested operation |
| Multiple receivers | Common | Usually one logical handler |

Example:

```text
Command:
CreateOrder

Event:
OrderCreated
```

A command may fail. An event should describe a fact that has already occurred.

# 🗁 Synchronous Event Processing

In synchronous processing, the caller waits for the operation to complete or for a response.

Example:

```mermaid id="f4y7tw"
sequenceDiagram
    participant C as Client
    participant A as API
    participant F as Function
    participant D as Database

    C->>A: Submit Request
    A->>F: Invoke Function
    F->>D: Save Record
    D-->>F: Success
    F-->>A: Return Result
    A-->>C: HTTP Response
```

**Advantages**

* Immediate response.
* Straightforward request-response flow.
* Easier handling of immediate validation errors.

**Limitations**

* Caller depends on backend availability.
* Long operations increase response latency.
* Failures may propagate to the caller.
* Scaling and timeout behavior require careful design.

# 🗁 Asynchronous Event Processing

In asynchronous processing, the producer publishes an event without waiting for every consumer to finish processing it.

An event broker or messaging service delivers the event to consumers.

```mermaid id="x8d2rp"
sequenceDiagram
    participant P as Producer
    participant B as Event Broker
    participant C as Consumer

    P->>B: Publish Event
    B-->>P: Accept Event
    Note over P: Producer continues
    B->>C: Deliver Event
    C->>C: Process Event
    C-->>B: Acknowledge
```

**Advantages**

* Reduced coupling.
* Independent consumer scaling.
* Better support for background processing.
* Improved workload buffering.
* Consumers can process events independently.

**Limitations**

* Results may not be immediately available.
* Eventual consistency must be considered.
* Duplicate delivery may occur.
* Monitoring and debugging can be more complex.

# 🗁 Event Brokers

An event broker is an intermediary system that receives, stores, routes, or delivers events between producers and consumers.

Depending on the platform, brokers may provide:

* Event routing.
* Message buffering.
* Delivery management.
* Subscription management.
* Filtering.
* Retry handling.
* Dead-letter handling.
* Event retention.

Examples include:

| Platform | Event or Messaging Service |
|---|---|
| AWS | Amazon EventBridge |
| AWS | Amazon SNS |
| AWS | Amazon SQS |
| Azure | Azure Event Grid |
| Azure | Azure Service Bus |
| Google Cloud | Eventarc |
| Google Cloud | Pub/Sub |

These services have different semantics. An event router, notification service, message queue, and durable event log should not be treated as interchangeable.

# 🗁 Event Delivery Guarantees

Event delivery guarantees describe how a messaging or event-processing system handles message delivery.

**At-Most-Once Delivery**

An event is delivered zero or one time.

A failed delivery may result in the event being lost.

**At-Least-Once Delivery**

An event is delivered one or more times until the configured delivery or acknowledgment conditions are satisfied.

Duplicate processing is possible.

**Exactly-Once Processing**

The system provides guarantees that a logical operation affects the intended state exactly once within a defined scope.

True end-to-end exactly-once behavior across independent services and external side effects is difficult. Systems commonly combine delivery guarantees with idempotency, deduplication, transactions, or effectively-once processing techniques.

| Delivery Model | Possible Outcome | Main Consideration |
|---|---|---|
| At-most-once | Zero or one delivery | Potential message loss |
| At-least-once | One or multiple deliveries | Duplicate handling |
| Exactly-once processing | One logical effect within defined guarantees | Requires carefully defined scope and coordination |

# 🗁 Duplicate Events and Idempotency

Duplicate events can occur because of retries, redelivery, consumer failures, or network interruptions.

Consumers should be designed to handle duplicate events safely.

An idempotent operation produces the same intended result when repeated with the same logical input.

Example:

```python
def process_event(event):
    event_id = event["event_id"]

    if already_processed(event_id):
        return {
            "status": "duplicate_ignored",
            "event_id": event_id
        }

    apply_business_operation(event)

    record_processed_event(event_id)

    return {
        "status": "processed",
        "event_id": event_id
    }
```

For production use, the business operation and deduplication record may need to be coordinated transactionally. Otherwise, a failure between the two operations can still cause duplicate side effects.

# 🗁 Event Ordering

Some applications require events to be processed in a particular order.

For example:

```text
1. OrderCreated
2. PaymentCompleted
3. OrderShipped
4. OrderDelivered
```

Processing these events out of order can produce incorrect application state.

Event ordering can be affected by:

* Concurrent producers.
* Multiple consumers.
* Network delays.
* Retry behavior.
* Parallel processing.
* Partitioning strategies.

Possible solutions include:

* Partitioning by entity identifier.
* Sequence numbers.
* Version numbers.
* Ordered queues or streams.
* State-transition validation.
* Idempotent event handlers.

Ordering guarantees are usually limited to a specific queue, partition, message group, or processing scope.

# 🗁 Event Filtering

Event filtering allows consumers or event routers to receive only events relevant to their responsibilities.

For example, an inventory service may subscribe only to order creation and cancellation events.

```mermaid id="t8v3qa"
flowchart TD
    A["Event Producer"] --> B["Event Router"]
    B --> C{"Event Type"}

    C -->|order.created| D["Inventory Consumer"]
    C -->|payment.completed| E["Accounting Consumer"]
    C -->|user.registered| F["Notification Consumer"]
    C -->|Other| G["No Matching Subscription"]
```

Filtering reduces unnecessary processing and helps organize event-driven systems.

# 🗁 Event Schema and Versioning

An event schema defines the structure, field types, and expected meaning of an event.

Schema versioning helps maintain compatibility when event formats change.

Example version 1:

```json
{
  "event_type": "order.created",
  "schema_version": "1.0",
  "data": {
    "order_id": "ORD-1001"
  }
}
```

Example version 2:

```json
{
  "event_type": "order.created",
  "schema_version": "2.0",
  "data": {
    "order_id": "ORD-1001",
    "currency": "USD",
    "total": 150.00
  }
}
```

Recommended practices:

* Prefer backward-compatible changes.
* Add optional fields when possible.
* Avoid removing fields unexpectedly.
* Define required and optional properties.
* Validate events against schemas.
* Document version migration.
* Keep consumers compatible with supported versions.

# 🗁 Eventual Consistency

Event-driven systems frequently use eventual consistency.

This means different services may temporarily contain different views of application state, but they are expected to converge after successful event processing.

For example:

1. An order is created.
2. The order service stores the order.
3. An `order.created` event is published.
4. The inventory service receives the event.
5. Inventory is updated.

There may be a short period when the order exists but the inventory service has not processed the event.

Applications must account for this delay when designing user experiences and business rules.

# 🗁 Event Reliability

Reliable event processing requires attention to publishing, delivery, processing, and recovery.

Important techniques include:

* Durable messaging where required.
* Retry policies.
* Dead-letter queues.
* Idempotent consumers.
* Transactional outbox patterns.
* Event schema validation.
* Monitoring and alerting.
* Event replay where supported.
* Retention and recovery planning.

**Transactional Outbox Pattern**

The transactional outbox pattern helps prevent a database update from succeeding while its corresponding event publication fails.

Instead of directly publishing an event during a database transaction, the application stores an event record in an outbox table within the same transaction as the business update.

A separate publisher sends pending outbox records to the event broker.

```mermaid id="v5n8qk"
flowchart TD
    A["Application Request"] --> B["Database Transaction"]
    B --> C["Update Business Record"]
    B --> D["Insert Outbox Event"]
    C --> E["Commit Transaction"]
    D --> E
    E --> F["Outbox Publisher"]
    F --> G["Event Broker"]
    G --> H["Event Consumer"]
```

The publisher and consumer should still support retries and duplicate handling.

# 🗁 Event Observability

Event-driven architectures require visibility into events as they move between services.

Useful observability data includes:

| Data | Purpose |
|---|---|
| Event ID | Identifies a specific event |
| Correlation ID | Connects related operations |
| Event type | Identifies the business occurrence |
| Producer | Identifies the source |
| Consumer | Identifies the processing component |
| Published timestamp | Records publication time |
| Processing timestamp | Records processing time |
| Processing status | Tracks success or failure |
| Retry count | Helps identify repeated failures |

Use structured logging and distributed tracing where supported.

Avoid placing sensitive personal information, credentials, or secrets in event payloads unless explicitly required and appropriately protected.

# 🗁 Common Event-Driven Use Cases

**Order Processing**

An order-created event triggers inventory reservation, payment processing, and notifications.

**File Processing**

A file-upload event triggers validation, conversion, and storage operations.

**User Registration**

A user-registered event triggers email delivery and account initialization.

**Payment Processing**

A payment-completed event triggers invoice generation and order updates.

**Data Synchronization**

A database change event triggers synchronization with other systems.

**IoT Processing**

Device events trigger alerts, analytics, and automated responses.

# 🗁 Best Practices

* Design events around meaningful business occurrences.
* Use consistent event naming conventions.
* Include unique event identifiers.
* Define and document event schemas.
* Keep event payloads appropriately sized.
* Avoid coupling consumers to unnecessary producer implementation details.
* Make consumers idempotent.
* Handle retries and duplicate delivery.
* Define ordering requirements explicitly.
* Use durable messaging when event loss is unacceptable.
* Monitor event processing latency and failures.
* Protect sensitive information in event payloads.
* Use transactional outbox techniques when database updates and event publication must remain consistent.

# 🗁 Practical Lab: Build a Simple Event-Driven Order Flow

**Objective:** Simulate an order service publishing an event and independent consumers processing it.

Create a Python file named `event_demo.py`:

```python
import json
import uuid
from datetime import datetime, timezone


def create_order(order_id, customer_id, total):
    event = {
        "event_id": str(uuid.uuid4()),
        "event_type": "order.created",
        "occurred_at": datetime.now(
            timezone.utc
        ).isoformat(),
        "data": {
            "order_id": order_id,
            "customer_id": customer_id,
            "total": total
        }
    }

    return event


def inventory_consumer(event):
    order_id = event["data"]["order_id"]

    print(f"Reserving inventory for {order_id}")


def notification_consumer(event):
    customer_id = event["data"]["customer_id"]

    print(f"Sending confirmation to {customer_id}")


def accounting_consumer(event):
    total = event["data"]["total"]

    print(f"Recording order total: {total}")


if __name__ == "__main__":
    order_event = create_order(
        order_id="ORD-1001",
        customer_id="CUS-2001",
        total=150.00
    )

    print("Published event:")
    print(json.dumps(order_event, indent=2))

    inventory_consumer(order_event)
    notification_consumer(order_event)
    accounting_consumer(order_event)
```

Run the program:

```bash
python event_demo.py
```

**Expected Behavior**

The program should:

1. Create an order event.
2. Generate a unique event identifier.
3. Include the event type and timestamp.
4. Pass the event to three independent consumers.
5. Simulate inventory, notification, and accounting operations.

**Additional Tasks**

* Add an event consumer for payment processing.
* Add event-type filtering.
* Implement duplicate event detection.
* Add a correlation identifier.
* Simulate a consumer failure.
* Implement retry behavior.
* Replace direct function calls with a message broker in a cloud deployment.

This lab simulates event-driven communication. The consumers execute sequentially in one process; a production event-driven system would typically use separate services or managed messaging infrastructure.

# 🗁 Knowledge Check

1. What is an event in event-driven architecture?
2. What is the difference between an event producer and an event consumer?
3. How does an event broker support communication?
4. What is the difference between a command and an event?
5. How does asynchronous event processing reduce coupling?
6. What is the difference between at-most-once and at-least-once delivery?
7. Why should event consumers be idempotent?
8. Why is event ordering important?
9. What is eventual consistency?
10. How does the transactional outbox pattern improve event reliability?

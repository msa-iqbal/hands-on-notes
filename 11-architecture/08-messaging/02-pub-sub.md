# Publish-Subscribe Messaging

Publish-Subscribe (Pub/Sub) is a messaging communication pattern in which publishers send messages to a topic or channel, and subscribers receive messages based on their subscriptions.

Publishers and subscribers do not need to communicate directly or know each other's identities.

A messaging system or broker manages message distribution between them.

Pub/Sub is widely used in distributed systems, microservices, event-driven architectures, real-time applications, and IoT platforms.

# 🗁 What Is Publish-Subscribe?

Publish-Subscribe is a messaging pattern that separates message producers from message consumers.

A publisher sends a message to a topic without specifying individual recipients.

Subscribers register their interest in topics and receive matching messages.

```mermaid
flowchart TD
    A[Publisher] --> B[Messaging System]
    B --> C[Topic: orders.created]
    C --> D[Inventory Subscriber]
    C --> E[Notification Subscriber]
    C --> F[Analytics Subscriber]
```

For example, when an order is created:

* The order service publishes an `order.created` event.
* The inventory service receives it and updates stock.
* The notification service sends an order confirmation.
* The analytics service records the event.

The publisher does not need to know how many subscribers exist or how they process the message.

# 🗁 Core Components

A Pub/Sub system consists of several important components.

# 🗁 Publisher

A publisher creates and sends messages to a topic or channel.

Responsibilities include:

* Creating messages.
* Validating message data.
* Selecting the destination topic.
* Adding message metadata.
* Publishing messages.
* Handling publishing failures.

Example:

```javascript
const event = {
  eventId: "evt-1001",
  type: "order.created",
  payload: {
    orderId: 5001,
    customerId: 101,
    total: 2500
  }
};

await pubsub.publish("orders.created", event);
```

The publisher does not directly invoke the subscribers.

# 🗁 Subscriber

A subscriber registers interest in one or more topics.

When matching messages arrive, the subscriber receives and processes them.

Example:

```javascript
await pubsub.subscribe(
  "orders.created",
  async (message) => {
    console.log("Received:", message);

    await updateInventory(message.payload);
  }
);
```

A subscriber should handle failures, duplicate deliveries, and message validation.

# 🗁 Topic

A topic is a named destination through which publishers distribute messages to interested subscribers.

Examples:

```text
orders.created
orders.cancelled
payments.completed
users.registered
notifications.email
inventory.updated
```

Topics help organize messages by business domain or communication purpose.

A well-designed topic structure should be consistent and easy to understand.

# 🗁 Broker

A broker or messaging platform manages message distribution.

Depending on the technology, it may:

* Receive published messages.
* Match messages to subscriptions.
* Store messages.
* Deliver messages to subscribers.
* Track consumer progress.
* Apply access controls.
* Handle retries and failures.

Some Pub/Sub systems use a centralized broker, while others use distributed infrastructure.

# 🗁 Subscription

A subscription represents a subscriber's interest in a topic.

A subscription determines how messages are delivered and consumed.

Depending on the platform, subscriptions may have:

* Independent message state.
* Delivery configuration.
* Acknowledgment settings.
* Retry policies.
* Filters.
* Retention settings.
* Dead-letter handling.

A topic can have multiple subscriptions, allowing independent applications to receive the same published information.

# 🗁 How Publish-Subscribe Works

The general message flow follows these steps:

1. A publisher creates a message.
2. The publisher sends it to a topic.
3. The messaging platform receives the message.
4. The platform identifies matching subscriptions.
5. Messages are delivered to subscribers according to the platform's delivery model.
6. Subscribers process the messages.
7. Subscribers acknowledge successful processing when required.

```mermaid
sequenceDiagram
    participant P as Publisher
    participant B as Broker
    participant T as Topic
    participant S1 as Subscriber A
    participant S2 as Subscriber B

    P->>B: Publish Message
    B->>T: Route Message
    T->>S1: Deliver Message
    T->>S2: Deliver Message
    S1->>S1: Process Message
    S2->>S2: Process Message
    S1-->>B: Acknowledge
    S2-->>B: Acknowledge
```

The exact delivery and acknowledgment behavior depends on the messaging platform and subscription type.

# 🗁 Pub/Sub vs Point-to-Point Messaging

Pub/Sub and point-to-point messaging solve different communication problems.

| Feature | Publish-Subscribe | Point-to-Point |
|---|---|---|
| Communication | One-to-many | Sender-to-receiver |
| Destination | Topic | Queue |
| Consumers | Multiple subscribers | One competing consumer per message |
| Distribution | Independent subscriptions | Work distribution |
| Typical use | Event broadcasting | Task processing |
| Consumer independence | Usually high | Depends on queue configuration |

**Point-to-point example**

A report-generation task is placed in a queue. One worker processes each task.

**Pub/Sub example**

An order-created event is published to a topic. Inventory, notification, and analytics subscriptions each receive the event.

# 🗁 Fan-Out Message Distribution

Fan-out means distributing one published message to multiple independent subscribers.

For example, a payment-completed event may be consumed by:

* Order management.
* Accounting.
* Customer notifications.
* Analytics.

```mermaid
flowchart TD
    A[Payment Service] --> B[payment.completed]
    B --> C[Accounting Subscription]
    B --> D[Order Subscription]
    B --> E[Notification Subscription]
    B --> F[Analytics Subscription]
```

Each subscription can process the message independently.

Fan-out is useful when one business event triggers several unrelated operations.

# 🗁 Independent Subscription Processing

In many Pub/Sub platforms, each subscription maintains its own delivery state.

This means one subscriber's processing progress does not necessarily affect another subscriber.

For example:

* The accounting subscription may process a message immediately.
* The notification subscription may process it later.
* The analytics subscription may temporarily fall behind.

```mermaid
flowchart TD
    A[Topic] --> B[Accounting Subscription]
    A --> C[Notification Subscription]
    A --> D[Analytics Subscription]

    B --> E[Processed]
    C --> F[Pending]
    D --> G[Processing]
```

Independent subscriptions improve workload isolation.

However, the exact isolation guarantees depend on the platform's storage and subscription architecture.

# 🗁 Subscription Models

Different messaging technologies implement subscriptions differently.

# 🗁 Competing Consumers

In a competing-consumer model, multiple workers share the same subscription or queue workload.

Each message is generally assigned to one worker for processing.

```mermaid
flowchart TD
    A[Message Destination] --> B[Consumer Group]
    B --> C[Worker A]
    B --> D[Worker B]
    B --> E[Worker C]
```

This model is useful for scaling message processing.

It differs from independent Pub/Sub subscriptions because workers share the same logical workload rather than each receiving a separate copy.

# 🗁 Durable Subscriptions

A durable subscription allows a subscriber to receive retained messages after a temporary disconnection, provided the messaging platform supports and is configured for that behavior.

Durability is useful for consumers that may be temporarily unavailable.

The platform may retain messages according to configured storage and retention policies.

# 🗁 Non-Durable Subscriptions

A non-durable subscription generally receives messages while the subscriber is actively connected.

Messages published while the subscriber is disconnected may not be available later.

This model can be suitable for transient notifications or real-time updates where historical delivery is unnecessary.

The precise behavior depends on the messaging implementation.

# 🗁 Subscription Filters

Some messaging systems allow subscribers to receive only messages matching specific attributes.

For example, a subscriber may only be interested in high-priority orders.

Conceptual filter:

```text
eventType = "order.created"
AND priority = "high"
```

Another subscriber may filter messages by region:

```text
region = "asia"
```

Filtering reduces unnecessary processing.

Filters should be designed carefully because unsupported or overly restrictive expressions can prevent expected messages from reaching consumers.

# 🗁 Topic Naming Strategies

Topic names should describe the business meaning of the published information.

Examples:

```text
orders.created
orders.updated
orders.cancelled

payments.authorized
payments.completed
payments.failed

users.registered
users.updated
users.deactivated
```

Common naming practices:

* Use consistent naming conventions.
* Prefer meaningful domain names.
* Separate business domains.
* Avoid ambiguous abbreviations.
* Define event naming standards.
* Document topic ownership.
* Avoid exposing implementation details in public topic names.

A topic name should communicate what subscribers can expect to receive.

# 🗁 Message Filtering and Routing

Message filtering and routing are related but different concepts.

**Routing**

Determines where a message should be sent.

**Filtering**

Determines which messages a subscription should receive.

```mermaid
flowchart TD
    A[Publisher] --> B[Messaging Platform]
    B --> C[Topic]
    C --> D{Subscription Filter}
    D -->|priority = high| E[High Priority Subscriber]
    D -->|priority = low| F[Low Priority Subscriber]
    D -->|No Match| G[Not Delivered to This Subscription]
```

A message may match multiple subscriptions if their filtering rules allow it.

# 🗁 Pub/Sub Message Example

Consider an order-created event.

```json
{
  "messageId": "msg-1001",
  "eventType": "order.created",
  "schemaVersion": 1,
  "timestamp": "2026-12-02T08:30:00Z",
  "correlationId": "order-5001",
  "payload": {
    "orderId": 5001,
    "customerId": 101,
    "total": 2500,
    "currency": "BDT"
  }
}
```

The same event may be consumed by several subscribers.

**Inventory subscriber**

```javascript
async function handleOrderCreated(event) {
  await reserveInventory(event.payload.orderId);
}
```

**Notification subscriber**

```javascript
async function handleOrderCreated(event) {
  await sendOrderConfirmation(
    event.payload.customerId,
    event.payload.orderId
  );
}
```

**Analytics subscriber**

```javascript
async function handleOrderCreated(event) {
  await recordOrderMetric(event.payload);
}
```

Each subscriber performs a separate responsibility.

# 🗁 Pub/Sub in Microservices

Pub/Sub is commonly used to connect independently deployable services.

Example:

```mermaid
flowchart TD
    A[Order Service] --> B[orders.created Topic]

    B --> C[Inventory Service]
    B --> D[Payment Service]
    B --> E[Notification Service]
    B --> F[Analytics Service]

    C --> G[Inventory Database]
    D --> H[Payment Provider]
    E --> I[Email Provider]
    F --> J[Analytics Database]
```

The order service publishes an event without needing to know the internal implementation of downstream services.

Each service owns its own processing logic.

# 🗁 Pub/Sub in Real-Time Applications

Pub/Sub is useful for applications that distribute updates to multiple connected clients or services.

Common examples include:

* Live notifications.
* Chat systems.
* Real-time dashboards.
* Stock market updates.
* Online gaming.
* Collaborative applications.
* IoT monitoring.

Example:

```mermaid
flowchart TD
    A[Temperature Sensor] --> B[Telemetry Topic]
    B --> C[Monitoring Dashboard]
    B --> D[Alert Service]
    B --> E[Data Storage]
```

A sensor publishes temperature readings, and several systems consume them for different purposes.

# 🗁 Pub/Sub Technologies

Several technologies support publish-subscribe communication.

| Technology | Pub/Sub Capabilities |
|---|---|
| Apache Kafka | Topics, partitions, consumer groups |
| Google Cloud Pub/Sub | Managed topics and subscriptions |
| AWS SNS | Managed topic-based message distribution |
| Redis Pub/Sub | Channel-based message broadcasting |
| RabbitMQ | Topic and fanout exchanges |
| MQTT Brokers | Topic-based IoT messaging |
| NATS | Subject-based publish-subscribe messaging |
| Apache Pulsar | Topics and independent subscriptions |

These technologies are not interchangeable in every situation.

Their persistence, replay, ordering, delivery, and scalability characteristics differ.

# 🗁 Pub/Sub in Apache Kafka

Kafka uses topics to organize records.

Producers publish records to topics, and consumers read those records.

Topics are divided into partitions, which provide parallelism and ordering within individual partitions.

```mermaid
flowchart TD
    A[Producer] --> B[Kafka Topic]
    B --> C[Partition 0]
    B --> D[Partition 1]
    B --> E[Partition 2]

    C --> F[Consumer Group A]
    D --> F
    E --> F
```

Kafka consumer groups allow consumers to share topic partitions.

Different consumer groups can independently read the same topic.

Kafka also supports replaying retained records by moving consumer offsets.

# 🗁 Pub/Sub in RabbitMQ

RabbitMQ supports publish-subscribe through exchanges.

A publisher sends messages to an exchange, which routes them to queues according to exchange type and binding rules.

A fanout exchange broadcasts a message to all queues bound to it.

```mermaid
flowchart TD
    A[Publisher] --> B[Fanout Exchange]
    B --> C[Queue A]
    B --> D[Queue B]
    B --> E[Queue C]

    C --> F[Consumer A]
    D --> G[Consumer B]
    E --> H[Consumer C]
```

A topic exchange can route messages using routing-key patterns.

This provides flexible message distribution.

# 🗁 Pub/Sub in Redis

Redis Pub/Sub allows publishers to send messages to channels.

Subscribers listening to a channel receive published messages.

Example:

```text
PUBLISH notifications "New message received"

SUBSCRIBE notifications
```

Redis Pub/Sub is designed for real-time message delivery.

It does not retain messages for disconnected subscribers, so it should not be treated as a durable message queue.

Redis Streams provide a different model with retained records and consumer-group capabilities.

# 🗁 Pub/Sub Advantages

**Loose coupling**

Publishers do not need direct references to subscribers.

**Scalability**

Independent subscribers can scale according to their workload.

**Fan-out**

One message can trigger multiple independent operations.

**Extensibility**

New subscribers can be introduced without changing the publisher.

**Workload isolation**

Different subscribers can process messages independently.

**Technology interoperability**

Different applications can communicate through supported messaging interfaces and formats.

# 🗁 Pub/Sub Disadvantages

**Operational complexity**

A messaging platform introduces additional infrastructure and configuration.

**Eventual consistency**

Subscribers may process messages at different times.

**Duplicate delivery**

Some systems can redeliver messages.

**Ordering challenges**

Parallel processing may change completion order.

**Debugging complexity**

A single event can trigger operations across several independent services.

**Message schema evolution**

Changes to message contracts can affect existing subscribers.

**Delivery uncertainty**

A publisher's successful publish operation does not necessarily mean every subscriber has completed processing.

# 🗁 Common Pub/Sub Use Cases

| Use Case | Example |
|---|---|
| Notifications | Send email and SMS updates |
| E-commerce | Distribute order-created events |
| IoT | Broadcast sensor readings |
| Monitoring | Distribute infrastructure metrics |
| Analytics | Collect application events |
| Financial systems | Notify services about payment events |
| Logistics | Broadcast shipment status changes |
| Chat applications | Distribute new messages |
| Real-time dashboards | Publish live system updates |

# 🗁 Common Design Mistakes

**Using Pub/Sub for every communication**

Not every service interaction requires event broadcasting. Simple request-response operations may be better handled through HTTP or RPC.

**Creating unclear topics**

Ambiguous topic names make integrations difficult to maintain.

**Ignoring subscriber failures**

Subscribers need proper error handling, retry policies, and monitoring.

**Assuming exactly-once delivery**

A subscriber should not assume that every message will be delivered exactly once.

**Publishing oversized messages**

Large payloads increase network, storage, and processing costs.

**Sharing internal database structures**

Events should represent stable business information rather than expose internal database implementation details.

**Ignoring schema compatibility**

Message contract changes should be planned to avoid breaking existing subscribers.

**Confusing consumer groups with independent subscriptions**

Consumers within the same group generally share work, while independent subscriptions generally receive their own copies.

# 🗁 Pub/Sub Design Best Practices

* Use meaningful topic names.
* Define clear event contracts.
* Keep publishers independent of subscriber implementations.
* Design subscribers to be idempotent.
* Configure retention and persistence according to requirements.
* Use independent subscriptions when every application needs its own copy.
* Use consumer groups when workers should share processing.
* Apply filtering where it reduces unnecessary work.
* Monitor subscriber lag and processing failures.
* Include message IDs and correlation IDs.
* Version message schemas.
* Configure retry and dead-letter strategies.
* Secure topics and subscriptions.
* Document ownership and responsibilities.

# 🗁 Practical Design Checklist

* [ ] Identify publishers.
* [ ] Identify subscribers.
* [ ] Define topics and naming conventions.
* [ ] Define message schemas.
* [ ] Decide whether subscriptions are durable.
* [ ] Determine whether subscribers need independent copies.
* [ ] Define filtering requirements.
* [ ] Select an appropriate messaging platform.
* [ ] Define acknowledgment behavior.
* [ ] Plan retry and failure handling.
* [ ] Implement duplicate-safe processing.
* [ ] Configure monitoring and tracing.
* [ ] Document topic ownership and access permissions.

# 🗁 Summary

Publish-Subscribe is a messaging pattern that enables one publisher to distribute messages to multiple interested subscribers.

Its core concepts include:

* Publishers.
* Subscribers.
* Topics.
* Brokers.
* Subscriptions.
* Fan-out distribution.
* Subscription filtering.
* Independent processing.
* Durable and non-durable subscriptions.

Pub/Sub is especially useful when a business event needs to trigger multiple independent operations.

Choosing the correct subscription model, delivery configuration, and message contract is essential for building scalable and maintainable distributed systems.

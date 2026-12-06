# Event Streaming

Event streaming is an architectural approach in which applications continuously produce, store, process, and consume streams of events.

An event represents something that happened in a system at a particular point in time.

Examples include:

* An order was created.
* A payment was completed.
* A user logged in.
* A product's inventory changed.
* A sensor reported a temperature reading.
* A financial transaction was recorded.

Event streaming enables applications to process these events continuously rather than relying exclusively on periodic batch processing.

It is widely used in real-time analytics, distributed systems, microservices, fraud detection, monitoring, and data integration.

# 🗁 What Is Event Streaming?

Event streaming is the continuous movement and processing of event records between producers and consumers.

An event producer publishes records to a streaming platform. The platform stores and distributes those records, allowing consumers to process them independently.

```mermaid
flowchart LR
    A[Event Producers] --> B[Streaming Platform]
    B --> C[Event Storage]
    C --> D[Stream Consumers]
    D --> E[Applications]
    D --> F[Analytics]
    D --> G[Data Warehouse]
```

For example, an e-commerce application generates events whenever customers interact with the system.

The streaming platform can distribute these events to inventory services, analytics systems, recommendation engines, and monitoring applications.

# 🗁 What Is an Event?

An event is a record describing something that has already happened.

Events are generally represented using immutable records.

Examples:

```text
order.created
order.cancelled
payment.completed
user.registered
inventory.updated
```

An event usually contains:

* Event identifier.
* Event type.
* Timestamp.
* Source information.
* Schema version.
* Business payload.
* Correlation or tracing metadata.

Example:

```json
{
  "eventId": "evt-1001",
  "eventType": "order.created",
  "timestamp": "2026-12-02T08:30:00Z",
  "schemaVersion": 1,
  "source": "order-service",
  "payload": {
    "orderId": 5001,
    "customerId": 101,
    "total": 2500,
    "currency": "BDT"
  }
}
```

An event describes a fact, not merely an instruction.

For example:

* `order.created` describes something that happened.
* `create.order` describes a requested action.

# 🗁 Event Streaming vs Traditional Messaging

Traditional message brokers often focus on delivering messages to consumers, frequently removing successfully processed messages from queue-based destinations.

Event-streaming platforms generally retain records according to configured retention policies, allowing consumers to read or replay them independently.

| Feature | Traditional Messaging | Event Streaming |
|---|---|---|
| Main abstraction | Messages and queues | Event streams |
| Consumption | Often delivery-oriented | Consumer reads retained records |
| Storage | Depends on broker configuration | Commonly retained logs |
| Replay | Platform-dependent | Common capability |
| Ordering | Destination-dependent | Typically within a partition |
| Consumer progress | Acknowledgment or queue state | Offsets or subscription cursors |
| Common use | Background task processing | Continuous event processing |

These models overlap. Modern messaging brokers can support persistence and replay, while event-streaming platforms can also support task-oriented processing.

# 🗁 Core Components of Event Streaming

An event-streaming architecture commonly includes several components.

# 🗁 Event Producer

An event producer generates events and publishes them to a streaming platform.

Examples:

* Order services.
* Payment systems.
* Web applications.
* IoT devices.
* Database change-data-capture connectors.
* Application monitoring agents.

Example:

```javascript
const event = {
  eventId: "evt-1001",
  type: "order.created",
  payload: {
    orderId: 5001,
    status: "created"
  }
};

await producer.send({
  topic: "orders",
  messages: [
    {
      key: "5001",
      value: JSON.stringify(event)
    }
  ]
});
```

The producer should follow the event schema and handle publishing failures.

# 🗁 Event Stream

An event stream is an ordered sequence of event records.

```mermaid
flowchart LR
    A[Event 1] --> B[Event 2]
    B --> C[Event 3]
    C --> D[Event 4]
    D --> E[Event 5]
```

A stream may contain events associated with:

* A particular business domain.
* A specific entity.
* An application.
* A device.
* A database table.
* A particular topic.

The order guarantee depends on the streaming platform and stream partitioning strategy.

# 🗁 Topic

A topic is a named destination used to organize event records.

Examples:

```text
orders
payments
users
inventory
shipments
```

Topics help separate event categories and allow consumers to subscribe to relevant streams.

# 🗁 Partition

A partition divides a topic into smaller ordered sequences of records.

Partitions provide parallelism and scalability.

```mermaid
flowchart TD
    A[Orders Topic] --> B[Partition 0]
    A --> C[Partition 1]
    A --> D[Partition 2]

    B --> E[Consumer]
    C --> F[Consumer]
    D --> G[Consumer]
```

Each partition maintains its own record order.

A streaming platform does not generally guarantee a single global ordering across all partitions.

# 🗁 Event Consumer

A consumer reads and processes events from a stream.

Consumers may:

* Update databases.
* Generate analytics.
* Trigger business workflows.
* Build search indexes.
* Send notifications.
* Maintain materialized views.

Example:

```javascript
async function processOrderEvent(event) {
  if (event.type === "order.created") {
    await updateOrderAnalytics(event.payload);
  }
}
```

Consumers should be designed to handle replay, duplicate processing, and failures.

# 🗁 Consumer Group

A consumer group is a collection of consumers that cooperate to process records from a topic.

In systems such as Apache Kafka, partitions are assigned among consumers within a group.

```mermaid
flowchart TD
    A[Orders Topic] --> B[Partition 0]
    A --> C[Partition 1]
    A --> D[Partition 2]

    B --> E[Consumer Group]
    C --> E
    D --> E

    E --> F[Consumer A]
    E --> G[Consumer B]
    E --> H[Consumer C]
```

A partition is generally assigned to at most one active consumer within the same Kafka consumer group at a time.

Different consumer groups can independently consume the same topic.

# 🗁 Offset

An offset identifies the position of a record within a partition.

Consumers use offsets to track their reading progress.

Example:

```text
Partition 0

Offset 0 -> Event A
Offset 1 -> Event B
Offset 2 -> Event C
Offset 3 -> Event D
```

A consumer that has processed through offset 2 can continue from the next record according to its committed position and consumption configuration.

Offsets are partition-specific.

# 🗁 Event Streaming Lifecycle

A typical event-streaming workflow includes:

1. An application generates an event.
2. The producer serializes the event.
3. The producer publishes it to a topic.
4. The streaming platform stores the record.
5. Consumers read records from assigned partitions.
6. Consumers process the records.
7. Consumers track or commit their progress.

```mermaid
sequenceDiagram
    participant P as Producer
    participant S as Streaming Platform
    participant T as Topic Partition
    participant C as Consumer

    P->>S: Publish Event
    S->>T: Append Record
    C->>T: Fetch Records
    T-->>C: Return Records
    C->>C: Process Events
    C->>S: Commit Offset
```

The exact storage, acknowledgment, and offset behavior depends on the streaming platform.

# 🗁 Event Logs

An event log is an ordered record of events stored over time.

Instead of treating each event only as a message to be delivered, an event log preserves a history of records.

```text
Offset 0: order.created
Offset 1: payment.completed
Offset 2: inventory.reserved
Offset 3: order.shipped
```

Event logs are useful for:

* Reconstructing application state.
* Replaying historical events.
* Debugging business workflows.
* Building analytical datasets.
* Synchronizing distributed systems.

A retained event log can become an important source of historical information.

# 🗁 Event Retention

Retention determines how long event records remain available.

Common retention strategies include:

**Time-based retention**

Records are retained for a configured period.

Example:

```text
Retention: 7 days
```

**Size-based retention**

Records are retained until configured storage limits require older data to be removed.

**Compacted retention**

The platform retains the latest record for each key rather than preserving every historical value indefinitely.

For example:

```text
Key: product-101
Value: stock = 20

Key: product-101
Value: stock = 15

Key: product-101
Value: stock = 12
```

A compacted topic can eventually retain only the latest value for `product-101`.

Compaction behavior and timing depend on the platform.

# 🗁 Event Replay

Event replay means reading previously stored events again.

Replay is useful when:

* A consumer needs to rebuild its database.
* A processing bug has been fixed.
* A new consumer needs historical data.
* An analytics pipeline needs recalculation.
* A materialized view needs reconstruction.

```mermaid
flowchart TD
    A[Retained Event Log] --> B[Replay Events]
    B --> C[Consumer]
    C --> D[Rebuild Application State]
```

Replay requires retained records to remain available.

A consumer should be designed to handle repeated processing safely.

# 🗁 Event Streaming vs Batch Processing

Batch processing collects data and processes it in groups.

Event streaming processes events continuously as they become available.

| Feature | Batch Processing | Event Streaming |
|---|---|---|
| Processing | Scheduled groups | Continuous |
| Latency | Often higher | Often lower |
| Data handling | Collected datasets | Individual or grouped events |
| Infrastructure | Batch processing engine | Streaming platform and processors |
| Typical use | Monthly reports | Live monitoring |
| Example | Daily sales aggregation | Real-time order analytics |

Some architectures combine both approaches.

For example, an application can process events continuously and periodically generate batch reports from stored data.

# 🗁 Event Streaming vs Publish-Subscribe

Publish-subscribe is a communication pattern.

Event streaming is an architecture for continuously producing, retaining, and processing event records.

| Feature | Publish-Subscribe | Event Streaming |
|---|---|---|
| Primary concept | Message distribution | Continuous event processing |
| Data model | Messages | Ordered event records |
| Retention | Platform-dependent | Commonly configurable |
| Replay | Not always available | Common capability |
| Consumption | Subscription-based | Stream or partition reading |
| Example | Redis Pub/Sub | Apache Kafka |

A system can implement publish-subscribe using an event-streaming platform.

However, not every Pub/Sub implementation provides durable event history or replay.

# 🗁 Event Streaming Technologies

Several technologies support event streaming.

| Technology | Main Characteristics |
|---|---|
| Apache Kafka | Distributed partitioned event logs |
| Apache Pulsar | Distributed messaging and streaming |
| Amazon Kinesis Data Streams | Managed real-time data streaming |
| Google Cloud Pub/Sub | Managed event messaging and distribution |
| Azure Event Hubs | Managed event ingestion and streaming |
| Redpanda | Kafka-compatible streaming platform |
| Apache Flink | Distributed stream processing |
| Spark Structured Streaming | Stream processing using Spark |

These technologies do not all serve the same architectural role.

For example, Kafka and Pulsar are event-streaming platforms, while Flink is primarily a stream-processing engine.

# 🗁 Apache Kafka Architecture

Apache Kafka is one of the most widely used event-streaming platforms.

Its architecture consists of producers, brokers, topics, partitions, and consumers.

```mermaid
flowchart TD
    A[Producer A] --> B[Kafka Cluster]
    C[Producer B] --> B

    B --> D[Orders Topic]
    D --> E[Partition 0]
    D --> F[Partition 1]
    D --> G[Partition 2]

    E --> H[Consumer Group A]
    F --> H
    G --> H

    H --> I[Consumer Applications]
```

Important Kafka concepts include:

* Broker.
* Topic.
* Partition.
* Record.
* Offset.
* Producer.
* Consumer.
* Consumer group.
* Replication factor.
* Retention policy.

# 🗁 Kafka Topic Example

Create a Kafka topic:

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders \
  --partitions 3 \
  --replication-factor 1
```

List topics:

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --list
```

Describe a topic:

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --topic orders
```

Publish a message:

```bash
kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders
```

Consume messages:

```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --from-beginning
```

These commands assume a Kafka distribution with the corresponding command-line scripts available.

# 🗁 Event Streaming with Node.js and Kafka

Install KafkaJS:

```bash
npm install kafkajs
```

Create a producer:

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "order-service",
  brokers: ["localhost:9092"]
});

const producer = kafka.producer();

async function publishEvent() {
  await producer.connect();

  await producer.send({
    topic: "orders",
    messages: [
      {
        key: "5001",
        value: JSON.stringify({
          eventId: "evt-1001",
          type: "order.created",
          payload: {
            orderId: 5001,
            total: 2500
          }
        })
      }
    ]
  });

  await producer.disconnect();
}

publishEvent().catch(console.error);
```

Create a consumer:

```javascript
const { Kafka } = require("kafkajs");

const kafka = new Kafka({
  clientId: "analytics-service",
  brokers: ["localhost:9092"]
});

async function startConsumer() {
  const consumer = kafka.consumer({
    groupId: "analytics-group"
  });

  await consumer.connect();

  await consumer.subscribe({
    topic: "orders",
    fromBeginning: true
  });

  await consumer.run({
    eachMessage: async ({ message }) => {
      const event = JSON.parse(
        message.value.toString()
      );

      console.log("Event:", event);
    }
  });
}

startConsumer().catch(console.error);
```

The producer publishes an event to the `orders` topic, while the consumer reads events using the `analytics-group` consumer group.

# 🗁 Stream Processing

Stream processing means continuously transforming, filtering, aggregating, or analyzing incoming event data.

Common operations include:

* Filtering.
* Mapping.
* Aggregation.
* Windowing.
* Joining streams.
* Enrichment.
* Pattern detection.

Example:

```mermaid
flowchart LR
    A[Incoming Events] --> B[Stream Processor]
    B --> C[Filter]
    C --> D[Transform]
    D --> E[Aggregate]
    E --> F[Output Stream]
```

A stream processor may calculate the number of orders received within a time window or detect unusual payment activity.

# 🗁 Stateless Stream Processing

Stateless processing handles each event independently.

The processor does not need to maintain historical business state between records.

Examples:

* Filtering invalid events.
* Converting data formats.
* Renaming fields.
* Enriching records using independent reference data.

```javascript
function normalizeEvent(event) {
  return {
    eventId: event.eventId,
    type: event.type.toLowerCase(),
    timestamp: event.timestamp
  };
}
```

Stateless operations are generally easier to scale because each event can be processed independently.

# 🗁 Stateful Stream Processing

Stateful processing maintains information across multiple events.

Examples:

* Counting orders.
* Tracking customer activity.
* Calculating running totals.
* Detecting repeated failed transactions.
* Maintaining current inventory state.

```javascript
const orderCounts = new Map();

function countCustomerOrders(event) {
  const customerId = event.payload.customerId;

  const currentCount =
    orderCounts.get(customerId) ?? 0;

  orderCounts.set(customerId, currentCount + 1);
}
```

This example uses in-memory state for illustration. Production systems need durable state management and recovery mechanisms.

# 🗁 Event Time and Processing Time

Streaming systems distinguish between different notions of time.

**Event time**

The time when an event actually occurred.

**Processing time**

The time when a processing system handles the event.

**Ingestion time**

The time when the streaming platform receives the event.

Example:

```text
Event occurred:    10:00:00
Event ingested:    10:00:05
Event processed:   10:00:08
```

These timestamps may differ because of network latency, buffering, and processing delays.

Event-time processing is particularly important when analyzing data from distributed devices or applications.

# 🗁 Time Windows

A time window groups events according to a time interval.

Windows are useful for calculating metrics over time.

Common window types include:

**Tumbling window**

A fixed-size, non-overlapping interval.

```text
10:00 - 10:05
10:05 - 10:10
10:10 - 10:15
```

**Sliding window**

A fixed-size window that moves at regular intervals and may overlap.

```text
10:00 - 10:05
10:01 - 10:06
10:02 - 10:07
```

**Session window**

A window that groups events based on periods of activity separated by inactivity gaps.

```mermaid
flowchart TD
    A[Events] --> B[Windowing]
    B --> C[Tumbling Windows]
    B --> D[Sliding Windows]
    B --> E[Session Windows]
```

Windowing is useful for live analytics, monitoring, and fraud detection.

# 🗁 Event-Time Watermarks

A watermark is a mechanism used by stream processors to estimate how far event time has progressed.

It helps determine when a time window can be considered sufficiently complete for processing.

Watermarks are important because events can arrive late or out of order.

A watermark does not guarantee that no older event will ever arrive. Stream processors need policies for handling late events.

# 🗁 Change Data Capture and Event Streaming

Change Data Capture (CDC) captures changes made to a database and makes them available to downstream applications.

Typical database changes include:

* Insert.
* Update.
* Delete.

```mermaid
flowchart LR
    A[Application] --> B[Database]
    B --> C[CDC Connector]
    C --> D[Event Streaming Platform]
    D --> E[Search Index]
    D --> F[Analytics]
    D --> G[Data Warehouse]
```

CDC is useful for:

* Database synchronization.
* Search indexing.
* Data integration.
* Real-time analytics.
* Data lake ingestion.

CDC events describe database changes, while domain events describe business facts. They are related but not interchangeable.

# 🗁 Event Sourcing and Event Streaming

Event sourcing stores application state as a sequence of domain events.

Event streaming distributes and processes event records continuously.

These concepts can be used together, but they solve different architectural problems.

| Feature | Event Sourcing | Event Streaming |
|---|---|---|
| Primary purpose | Represent application state through events | Distribute and process event streams |
| Storage | Event store | Streaming platform |
| State reconstruction | Replay domain events | Consumers may rebuild derived state |
| Main focus | Application persistence model | Event transport and processing |

A Kafka topic is not automatically an event store for event sourcing. Event sourcing requires suitable persistence, consistency, concurrency control, and domain-event guarantees.

# 🗁 Stream Processing Frameworks

Several frameworks provide capabilities for processing event streams.

**Apache Flink**

A distributed stream-processing framework supporting stateful processing, event-time operations, and fault-tolerant execution.

**Kafka Streams**

A Java library for building stream-processing applications using Kafka.

**Spark Structured Streaming**

A Spark-based processing engine that supports streaming workloads through its structured data APIs.

**Apache Beam**

A unified programming model for batch and streaming data processing, supported by different execution engines.

Framework selection depends on latency, state management, deployment requirements, language support, and operational complexity.

# 🗁 Event Streaming Use Cases

| Use Case | Example |
|---|---|
| Real-time analytics | Monitor orders per minute |
| Fraud detection | Detect unusual payment patterns |
| IoT monitoring | Process sensor readings |
| Log aggregation | Collect application logs |
| Recommendation systems | Analyze customer activity |
| Data integration | Synchronize database changes |
| Financial systems | Process transaction events |
| Infrastructure monitoring | Analyze system metrics |
| User activity tracking | Analyze clicks and sessions |
| Operational dashboards | Display live business metrics |

# 🗁 Event Streaming Advantages

**Continuous processing**

Applications can react to incoming events without waiting for scheduled batch jobs.

**Scalability**

Partitioning and distributed processing support high event volumes.

**Replayability**

Retained events can be processed again when necessary.

**Independent consumers**

Different applications can consume the same event stream.

**Historical data**

Retained records provide a history of system activity.

**Real-time analytics**

Applications can calculate metrics as events arrive.

**System integration**

Streaming platforms connect independent services and data-processing systems.

# 🗁 Event Streaming Challenges

**Operational complexity**

Distributed streaming infrastructure requires monitoring, capacity planning, and maintenance.

**Consumer lag**

Consumers may fall behind producers.

**Ordering limitations**

Ordering is generally scoped to partitions or other platform-specific units.

**Duplicate processing**

Events may be processed again after retries or failures.

**Schema evolution**

Changing event structures can affect existing consumers.

**Late-arriving events**

Network delays can cause events to arrive after their expected processing window.

**State management**

Stateful stream processing requires reliable storage and recovery.

**Data retention costs**

Long retention periods increase storage requirements.

# 🗁 Event Streaming Best Practices

* Define clear event schemas.
* Use stable event identifiers.
* Include event timestamps and source information.
* Choose partition keys carefully.
* Understand partition-level ordering.
* Make consumers idempotent.
* Monitor consumer lag.
* Configure retention according to business requirements.
* Use schema compatibility policies.
* Handle late-arriving events.
* Design replay procedures.
* Protect sensitive event data.
* Monitor processing latency and throughput.
* Test consumer recovery and failure scenarios.
* Separate domain events from database change records.

# 🗁 Practical Architecture Example

Consider an e-commerce platform that uses event streaming to process customer and order activity.

```mermaid
flowchart TD
    A[Customer Application] --> B[Order Service]
    B --> C[Kafka Producers]
    C --> D[Orders Topic]

    D --> E[Inventory Consumer]
    D --> F[Analytics Consumer]
    D --> G[Notification Consumer]
    D --> H[Data Warehouse Consumer]

    E --> I[Inventory Database]
    F --> J[Analytics Database]
    G --> K[Notification Provider]
    H --> L[Data Warehouse]
```

The order service publishes events after relevant business operations.

Different consumers process the same stream for separate purposes.

This architecture allows analytics and downstream integrations to evolve independently from the order service.

# 🗁 Event Streaming Design Checklist

* [ ] Identify event producers.
* [ ] Identify event consumers.
* [ ] Define topic structure.
* [ ] Design event schemas.
* [ ] Select partition keys.
* [ ] Determine ordering requirements.
* [ ] Define retention policies.
* [ ] Configure replication.
* [ ] Select consumer group strategies.
* [ ] Define offset management.
* [ ] Design replay procedures.
* [ ] Implement idempotent processing.
* [ ] Configure monitoring and alerting.
* [ ] Plan schema evolution.
* [ ] Test failure recovery.
* [ ] Define security and access policies.

# 🗁 Summary

Event streaming enables applications to continuously publish, retain, process, and consume event records.

Its important concepts include:

* Event producers and consumers.
* Event streams and topics.
* Partitions and offsets.
* Consumer groups.
* Event logs and retention.
* Event replay.
* Stream processing.
* Time windows and watermarks.
* Change Data Capture.
* Event streaming platforms.

Event streaming is particularly useful when applications need continuous data processing, independent consumers, historical event access, and real-time analytics.

A successful event-streaming architecture requires careful attention to partitioning, schema evolution, retention, consumer progress, and failure recovery.

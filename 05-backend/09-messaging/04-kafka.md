# Apache Kafka

Apache Kafka is a distributed event streaming platform designed to publish, store, process, and consume streams of events at high throughput.

It allows applications and services to exchange event data reliably across distributed systems.

Unlike traditional message queues that commonly remove messages after acknowledgment, Kafka stores records in an append-only distributed log.

Consumers track their progress using offsets, allowing them to process events independently and replay previously stored records.

Kafka is commonly used for:

* Event-driven microservices.
* Real-time data pipelines.
* Log aggregation.
* Activity tracking.
* Monitoring and analytics.
* Event sourcing.
* Stream processing.
* Data synchronization.
* Distributed application integration.

```mermaid
flowchart TD
    P1["Producer 1"]
    P2["Producer 2"]

    subgraph K["Kafka Cluster"]
        subgraph B1["Broker 1"]
            T1["Topic: orders<br/>Partition 0"]
        end

        subgraph B2["Broker 2"]
            T2["Topic: orders<br/>Partition 1"]
        end

        subgraph B3["Broker 3"]
            T3["Topic: orders<br/>Partition 2"]
        end
    end

    P1 -->|Publish Events| T1
    P1 --> T2
    P2 --> T3

    T1 --> CG["Consumer Group"]
    T2 --> CG
    T3 --> CG

    CG --> C1["Consumer 1"]
    CG --> C2["Consumer 2"]
    CG --> C3["Consumer 3"]

    style K fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    style B1 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B2 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B3 fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style CG fill:#d1fae5,stroke:#059669,color:#064e3b
```

# 🗁 Why Apache Kafka?

Consider an e-commerce application that generates thousands of events every second.

Different services may need to process the same information:

* Inventory updates stock.
* Analytics records customer activity.
* Notifications send confirmations.
* Fraud detection analyzes transactions.
* Data warehouses receive business events.

Direct communication between every service creates unnecessary dependencies.

Kafka provides a centralized event streaming platform.

```text
              Application Services
                       |
                       v
                 Kafka Cluster
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Inventory Analytics Notifications
           Service    Service     Service
```

Kafka provides several important capabilities:

* **High Throughput:** Handles large volumes of event data.
* **Distributed Storage:** Stores records across multiple brokers.
* **Scalability:** Supports partitioning and horizontal scaling.
* **Fault Tolerance:** Replicates partitions across brokers.
* **Event Replay:** Allows consumers to reread retained events.
* **Consumer Independence:** Different consumer groups maintain independent progress.
* **Stream Processing:** Supports real-time event transformations and aggregations.

# 🗁 Kafka Architecture

Kafka consists of several important components.

**Producer**

An application that publishes records to Kafka topics.

**Consumer**

An application that subscribes to topics and reads records.

**Broker**

A Kafka server responsible for storing and serving topic partitions.

**Cluster**

A group of Kafka brokers working together.

**Topic**

A named category or logical stream of records.

**Partition**

A topic is divided into partitions to distribute storage and processing across brokers.

**Offset**

A sequential identifier assigned to a record within a partition.

**Consumer Group**

A group of consumers that coordinate partition assignments and processing.

**Replication**

A mechanism that maintains copies of partitions across brokers.

# 🗁 How Kafka Works

A basic Kafka workflow follows this sequence:

```text
Producer
   |
   | Publish Record
   v
Kafka Topic
   |
   | Partition
   v
Kafka Broker
   |
   | Store Record
   v
Consumer Group
   |
   | Read Records
   v
Consumer
   |
   | Process Record
   v
Commit Offset
```

The workflow:

* A producer creates an event.
* The producer publishes the record to a topic.
* Kafka assigns the record to a partition.
* The broker stores the record.
* A consumer subscribes to the topic.
* The consumer reads records from its assigned partitions.
* The consumer processes the records.
* The consumer commits its progress using offsets.

Kafka retains records according to topic retention configuration, not simply according to whether consumers have acknowledged them.

# 🗁 Topics

A topic is a logical category used to organize Kafka records.

Examples:

```text
orders
payments
users
notifications
inventory
application-logs
```

A producer publishes records to a topic.

A consumer subscribes to a topic to receive its records.

Example:

```text
             Order Service
                   |
                   v
              orders topic
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Inventory Analytics Shipping
```

Multiple consumer groups can independently read the same topic.

# 🗁 Partitions

A partition is an ordered, append-only sequence of records.

Kafka divides topics into partitions to distribute storage and processing.

Example:

```text
                orders topic
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Partition 0 Partition 1 Partition 2
          |          |          |
          v          v          v
       Broker A   Broker B   Broker C
```

Each partition maintains its own record ordering.

A topic with multiple partitions can support parallel consumption.

Important characteristics:

* Records within one partition have an ordered offset sequence.
* Different partitions can be processed independently.
* A consumer group can process multiple partitions concurrently.
* A partition is the unit of parallelism within a consumer group.
* Ordering across different partitions is not guaranteed.

Partition count is an important architectural decision because increasing partitions can affect ordering, consumer assignment, and operational complexity.

# 🗁 Offsets

An offset is a record's position within a partition.

Example:

```text
Partition 0

Offset 0 -> order.created
Offset 1 -> order.paid
Offset 2 -> order.shipped
Offset 3 -> order.completed
Offset 4 -> order.archived
```

Consumers use offsets to track their reading progress.

For example:

```text
Committed Offset: 3

Previously Processed:
    0
    1
    2

Next Position:
    3
```

Offsets are partition-specific.

Offset `10` in partition 0 is unrelated to offset `10` in partition 1.

# 🗁 Kafka Brokers

A broker is an individual Kafka server.

A Kafka cluster contains one or more brokers.

Example:

```text
                 Kafka Cluster
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Broker 1     Broker 2     Broker 3
          |            |            |
          v            v            v
       Partitions   Partitions   Partitions
```

Each broker stores partition replicas and handles producer and consumer requests.

Adding brokers can increase cluster capacity, although partitions must be distributed appropriately to benefit from the additional resources.

# 🗁 Replication

Replication maintains copies of partitions across brokers.

This improves availability and helps protect data against individual broker failures.

Kafka uses leader and follower replicas.

**Leader Replica**

The leader handles normal reads and writes for a partition.

**Follower Replica**

Followers replicate records from the leader.

Example:

```text
             Partition 0
                  |
          +-------+-------+
          |               |
          v               v
      Broker 1         Broker 2
       Leader           Follower
          |               |
          +------ Replication
```

Kafka tracks replica synchronization using the In-Sync Replicas (ISR) set.

Important configuration includes:

* `replication.factor`
* `min.insync.replicas`
* Producer `acks`

Replication improves fault tolerance, but it does not eliminate every possibility of data loss.

# 🗁 Leader and Follower Replicas

Every replicated partition has a leader and one or more followers.

For example:

```text
Topic: orders
Partition: 0

Broker 1:
    Leader

Broker 2:
    Follower

Broker 3:
    Follower
```

Producers normally write to the leader.

Followers replicate the leader's log.

If a leader becomes unavailable, Kafka can elect an eligible replica as the new leader.

The availability and durability of this process depend on replication configuration and replica synchronization.

# 🗁 Producers

A Kafka producer publishes records to topics.

A record generally contains:

* Topic.
* Key.
* Value.
* Timestamp.
* Optional headers.

Example record:

```json
{
  "key": "order-1001",
  "value": {
    "eventType": "order.created",
    "customerId": "customer-101",
    "total": 250
  }
}
```

The producer serializes the record and sends it to Kafka.

A record key can influence partition selection.

Records with the same key are normally assigned to the same partition when using the standard key-based partitioning strategy, helping preserve per-key ordering.

# 🗁 Consumers

A Kafka consumer reads records from topics.

Unlike a traditional competing-consumer queue, Kafka consumers maintain their own reading position.

Example:

```text
Kafka Topic
     |
     v
Consumer A
     |
     v
Process Records
     |
     v
Commit Offset
```

Consumers can read records independently and resume from committed offsets.

# 🗁 Consumer Groups

A consumer group allows multiple consumers to share the processing of a topic.

Kafka assigns partitions among consumers within the same group.

Example:

```text
                 orders topic
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Part 0     Part 1     Part 2
           |          |          |
           v          v          v
       Consumer A Consumer B Consumer C
                 Group A
```

Each partition is assigned to one consumer within a group at a time under normal group assignment.

If the group has fewer consumers than partitions, some consumers may receive multiple partitions.

If the group has more consumers than partitions, some consumers remain idle.

# 🗁 Multiple Consumer Groups

Different consumer groups can independently consume the same topic.

Example:

```text
                  orders topic
                       |
          +------------+------------+
          |                         |
          v                         v
      Group A                    Group B
          |                         |
          v                         v
     Inventory                 Analytics
      Service                    Service
```

Each group maintains its own offsets.

This means the inventory service and analytics service can independently process the same order events.

# 🗁 Consumer Rebalancing

Rebalancing occurs when Kafka redistributes partition assignments among consumers in a group.

Common causes include:

* A new consumer joins.
* A consumer leaves.
* A consumer crashes.
* Topic partitions change.
* Group membership changes.

Example:

```text
Before Rebalance:

Consumer A -> Partition 0
Consumer B -> Partition 1

New Consumer Joins:

Consumer A -> Partition 0
Consumer B -> Partition 1
Consumer C -> Partition 2
```

Rebalancing helps distribute work as group membership changes.

However, rebalancing can temporarily interrupt consumption.

Kafka provides different assignment and group coordination strategies to manage this behavior.

# 🗁 Message Keys and Partitioning

A Kafka message key helps determine which partition receives a record.

Example:

```typescript
{
  key: "order-1001",
  value: {
    eventType: "order.created"
  }
}
```

Records with the same key are typically routed to the same partition by the default keyed partitioning strategy.

This is useful when events related to the same entity need ordering.

For example:

```text
order-1001:
    order.created
    order.paid
    order.shipped

order-1002:
    order.created
    order.paid
    order.shipped
```

Using the order ID as the key can keep each order's events in one partition.

It does not guarantee a global ordering across all orders.

# 🗁 Record Retention

Kafka stores records according to topic retention policies.

Records can remain available even after a consumer has processed them.

Common retention strategies include:

**Time-Based Retention**

Delete records after a configured time period.

**Size-Based Retention**

Retain records within a configured storage limit.

**Log Compaction**

Retain the latest value for each key over time, subject to compaction behavior.

Example topic configuration:

```properties
cleanup.policy=delete
retention.ms=604800000
```

This configures time-based retention of approximately seven days.

For log compaction:

```properties
cleanup.policy=compact
```

Retention policies are useful for balancing storage requirements and replay capabilities.

# 🗁 Kafka Delivery Semantics

Kafka supports different processing and delivery guarantees.

**At-Most-Once**

A consumer may commit its offset before completing processing.

If processing fails, the record may not be processed again.

**At-Least-Once**

A consumer processes a record before committing its offset.

If it crashes after processing but before committing, the record may be processed again.

**Exactly-Once Semantics**

Kafka provides transactional and idempotent producer capabilities that can support exactly-once processing within defined Kafka workflows.

However, exactly-once behavior does not automatically extend to arbitrary external databases, email systems, payment providers, or HTTP APIs.

External side effects still require appropriate transactional integration or idempotency controls.

# 🗁 Producer Acknowledgments

The producer `acks` setting determines how much acknowledgment it requires from Kafka before considering a write successful.

Common values:

| Setting | Meaning |
| --- | --- |
| `acks=0` | Producer does not wait for broker acknowledgment |
| `acks=1` | Leader acknowledges the write |
| `acks=all` | Leader waits for the required in-sync replicas |

For important data, `acks=all` is commonly combined with suitable replication and `min.insync.replicas` settings.

Example:

```properties
replication.factor=3
min.insync.replicas=2
```

The appropriate configuration depends on availability, durability, and latency requirements.

# 🗁 Kafka vs RabbitMQ

Both technologies support asynchronous communication, but their architectures differ.

| Feature | Kafka | RabbitMQ |
| --- | --- | --- |
| Primary model | Distributed event log | Message broker |
| Storage model | Append-only partitions | Queues |
| Message retention | Configurable retention | Usually queue lifecycle and acknowledgment based |
| Message replay | Native offset-based replay | Not generally a built-in replay model |
| Routing | Topics and partitions | Exchanges, bindings, and routing keys |
| Consumer model | Consumer groups | Competing consumers and subscriptions |
| Ordering | Per partition | Queue-dependent delivery behavior |
| Typical use | Event streaming and data pipelines | Background jobs and application messaging |
| Throughput | Designed for high-throughput streaming | Depends on broker configuration and workload |

Choose Kafka when durable event streams, replay, and high-throughput distributed processing are important.

Choose RabbitMQ when flexible message routing and traditional task queues are central requirements.

# 🗁 Kafka vs Redis Streams

| Feature | Kafka | Redis Streams |
| --- | --- | --- |
| Architecture | Distributed event streaming platform | Redis data structure |
| Storage | Distributed partition logs | Redis-managed stream entries |
| Consumer groups | Yes | Yes |
| Message replay | Offset-based | Entry ID-based |
| Partitioning | Native topic partitions | Application-level stream distribution |
| Scaling | Multi-broker distributed architecture | Depends on Redis deployment architecture |
| Typical use | Large-scale event streaming | Lightweight persistent messaging and event processing |

Both can support asynchronous workflows, but they have different operational and scalability characteristics.

# 🗁 Installing Kafka with Docker

Kafka can be run locally using Docker.

A simple single-node development setup can use the official Apache Kafka image.

```bash
docker run -d \
  --name kafka \
  -p 9092:9092 \
  apache/kafka:4.1.0
```

This is a local development example, not a production cluster configuration.

Kafka supports KRaft mode, which allows it to manage cluster metadata without requiring Apache ZooKeeper.

# 🗁 Kafka Command-Line Tools

Kafka provides command-line utilities for managing topics and inspecting records.

**Create a Topic**

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders \
  --partitions 3 \
  --replication-factor 1
```

**List Topics**

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --list
```

**Describe a Topic**

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --topic orders
```

**Publish Messages**

```bash
kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders
```

Enter messages in the terminal.

**Consume Messages**

```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --from-beginning
```

The `--from-beginning` option reads available records from the beginning according to the consumer's offset configuration.

# 🗁 Kafka with Node.js and TypeScript

KafkaJS is a popular Node.js client for Apache Kafka.

Install it:

```bash
npm install kafkajs
```

# 🗁 Creating a Kafka Client

```typescript
import { Kafka } from "kafkajs";

const kafka = new Kafka({
  clientId: "orders-service",
  brokers: ["localhost:9092"],
});
```

The client configuration identifies the application and the Kafka brokers.

# 🗁 Creating a Topic

```typescript
const admin = kafka.admin();

await admin.connect();

await admin.createTopics({
  topics: [
    {
      topic: "orders",
      numPartitions: 3,
      replicationFactor: 1,
    },
  ],
});

await admin.disconnect();
```

The example uses a single broker, so the replication factor is one.

Production clusters should use appropriate replication settings.

# 🗁 Producing Messages

Create a producer:

```typescript
const producer = kafka.producer();

await producer.connect();
```

Publish an event:

```typescript
await producer.send({
  topic: "orders",
  messages: [
    {
      key: "order-1001",
      value: JSON.stringify({
        eventType: "order.created",
        orderId: "order-1001",
        customerId: "customer-101",
        total: 250,
      }),
    },
  ],
});
```

The key helps Kafka select a partition.

# 🗁 Consuming Messages

Create a consumer:

```typescript
const consumer = kafka.consumer({
  groupId: "inventory-service",
});

await consumer.connect();

await consumer.subscribe({
  topic: "orders",
  fromBeginning: true,
});
```

Process records:

```typescript
await consumer.run({
  eachMessage: async ({
    topic,
    partition,
    message,
  }) => {
    const event = JSON.parse(
      message.value?.toString() ?? "{}",
    );

    console.log({
      topic,
      partition,
      offset: message.offset,
      event,
    });

    await processOrderEvent(event);
  },
});
```

KafkaJS manages consumer group participation and offset handling according to its configuration.

With automatic offset commits, the application must understand the relationship between processing completion and commit timing.

For critical workloads, configure and manage offset commits deliberately.

# 🗁 Manual Offset Management

Kafka offsets represent consumer progress.

A consumer can disable automatic commits and commit offsets explicitly.

```typescript
const consumer = kafka.consumer({
  groupId: "inventory-service",
  allowAutoTopicCreation: false,
});

await consumer.connect();

await consumer.subscribe({
  topic: "orders",
  fromBeginning: false,
});

await consumer.run({
  autoCommit: false,

  eachMessage: async ({
    topic,
    partition,
    message,
  }) => {
    const event = JSON.parse(
      message.value?.toString() ?? "{}",
    );

    await processOrderEvent(event);

    await consumer.commitOffsets([
      {
        topic,
        partition,
        offset: (
          BigInt(message.offset) + 1n
        ).toString(),
      },
    ]);
  },
});
```

Kafka commits the next offset to consume, which is why the example adds one to the processed record's offset.

In production, consider batching commits and handling partition revocation carefully.

# 🗁 Graceful Shutdown

Applications should disconnect Kafka clients cleanly.

```typescript
async function shutdown() {
  await consumer.disconnect();
  await producer.disconnect();
}

process.once("SIGINT", () => {
  void shutdown();
});

process.once("SIGTERM", () => {
  void shutdown();
});
```

A production shutdown handler should also stop accepting new work, wait for in-flight processing, and avoid starting multiple simultaneous shutdown sequences.

# 🗁 Kafka Security

Kafka security is important because records may contain sensitive application data.

Common security mechanisms include:

* TLS encryption.
* SASL authentication.
* Access Control Lists (ACLs).
* Topic-level authorization.
* Secure credential management.
* Network isolation.
* Schema validation.
* Audit logging.

Applications should receive only the permissions they require.

For example, an analytics consumer may need permission to read the `orders` topic but should not automatically receive permission to publish or administer topics.

# 🗁 Kafka Monitoring

Important Kafka metrics include:

| Metric | Purpose |
| --- | --- |
| Messages per second | Producer throughput |
| Bytes in per second | Incoming data volume |
| Bytes out per second | Consumer traffic |
| Consumer lag | Difference between latest available records and consumer progress |
| Under-replicated partitions | Replication health |
| Offline partitions | Partition availability |
| Request latency | Broker response performance |
| Disk usage | Storage consumption |
| ISR count | Replica synchronization |
| Rebalance frequency | Consumer group stability |

Consumer lag is especially important.

A growing lag may indicate that consumers cannot keep up with incoming records.

Monitoring tools commonly include:

* Kafka's built-in metrics.
* JMX.
* Prometheus.
* Grafana.
* Kafka exporter integrations.

# 🗁 Common Kafka Use Cases

**Event-Driven Microservices**

```text
Order Service
      |
      v
orders topic
      |
  +---+---+
  |       |
  v       v
Inventory Analytics
Service   Service
```

**Log Aggregation**

```text
Application A
Application B ---> Kafka ---> Log Processing
Application C                  |
                               v
                         Storage Platform
```

**Real-Time Analytics**

```text
User Activity
      |
      v
Kafka Topic
      |
      v
Stream Processor
      |
      v
Analytics Dashboard
```

**Data Synchronization**

```text
Database Changes
       |
       v
  Change Data Capture
       |
       v
    Kafka
       |
       v
Data Warehouse
```

# 🗁 Best Practices

* Choose partition counts based on expected throughput and consumer parallelism.
* Use meaningful topic names.
* Select message keys carefully.
* Use replication for important data.
* Configure appropriate retention policies.
* Monitor consumer lag.
* Make consumers idempotent.
* Understand offset commit behavior.
* Use `acks=all` for important writes when appropriate.
* Configure `min.insync.replicas` consistently with replication requirements.
* Handle consumer rebalancing.
* Avoid oversized messages.
* Use schema validation and versioning.
* Secure brokers and client connections.
* Plan partition distribution across brokers.
* Test broker failures and consumer crashes.
* Use transactions when Kafka-to-Kafka processing requires atomicity.
* Avoid assuming exactly-once guarantees automatically cover external systems.

# 🗁 Practical Exercises

**Exercise: Install Kafka**

Run Kafka locally using Docker.

Connect to the broker and inspect its status.

**Exercise: Create Topics**

Create an `orders` topic with three partitions.

Inspect the partition configuration.

**Exercise: Producer and Consumer**

Create a Node.js producer that publishes order events.

Create a consumer that reads and prints them.

**Exercise: Consumer Groups**

Create two consumer instances with the same group ID.

Observe how Kafka distributes partitions.

**Exercise: Multiple Consumer Groups**

Create an inventory consumer group and an analytics consumer group.

Verify that both groups independently receive the same topic records.

**Exercise: Message Keys**

Publish records using different order IDs as keys.

Inspect partition distribution and verify that records with the same key normally go to the same partition.

**Exercise: Offset Management**

Disable automatic commits.

Process messages and commit offsets manually.

Restart the consumer and observe where processing resumes.

**Exercise: Consumer Lag**

Stop a consumer while producers continue publishing.

Restart the consumer and observe how it catches up.

**Exercise: Replication**

Run a multi-broker development cluster.

Create a replicated topic and inspect its leader and follower replicas.

**Exercise: Event Replay**

Consume records from the beginning.

Experiment with resetting consumer group offsets.

# 🗁 Key Takeaways

* Apache Kafka is a distributed event streaming platform.
* Kafka organizes records into topics.
* Topics are divided into partitions.
* Each partition maintains its own ordered record sequence.
* Offsets identify record positions within partitions.
* Producers publish records and consumers read them.
* Consumer groups distribute partition processing.
* Different consumer groups can independently consume the same topic.
* Replication improves availability and fault tolerance.
* Kafka retains records according to retention policies.
* Consumers can replay retained events by changing their offsets.
* Ordering is guaranteed within a partition, not globally across a topic.
* Kafka supports at-least-once processing and transactional exactly-once capabilities within defined boundaries.
* Kafka is well suited for high-throughput event streaming and distributed data pipelines.
* Idempotency, monitoring, security, and careful offset management are essential in production systems.

# 🗁 Further Reading

* [Apache Kafka Official Documentation](https://kafka.apache.org/documentation/)
* [Apache Kafka Quickstart](https://kafka.apache.org/quickstart/)
* [Apache Kafka Design](https://kafka.apache.org/documentation/#design)
* [Kafka Producer Configuration](https://kafka.apache.org/documentation/#producerconfigs)
* [Kafka Consumer Configuration](https://kafka.apache.org/documentation/#consumerconfigs)
* [KafkaJS Documentation](https://kafka.js.org/)
* [Confluent Developer — Apache Kafka](https://developer.confluent.io/)
* [Apache Kafka GitHub Repository](https://github.com/apache/kafka)

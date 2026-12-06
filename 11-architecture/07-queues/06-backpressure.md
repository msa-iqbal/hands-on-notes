# Backpressure

Backpressure is a flow-control mechanism used in queue-based and distributed systems to prevent producers from overwhelming consumers. It helps systems remain stable when incoming workloads exceed available processing capacity.

Without backpressure, messages can accumulate faster than consumers can process them, causing increasing latency, resource exhaustion, and eventually system failure.

# 🗁 What Is Backpressure?

Backpressure is a mechanism that communicates processing capacity from downstream components to upstream components.

When a consumer cannot process incoming messages quickly enough, the system slows down, pauses, rejects, or otherwise limits the production of additional messages.

For example:

* A service receives 1,000 messages per second.
* Its consumers can process only 600 messages per second.
* The remaining 400 messages accumulate in the queue every second.
* Backpressure limits incoming traffic or increases processing capacity to prevent uncontrolled queue growth.

The basic relationship is:

* **Producer:** Generates messages.
* **Queue:** Buffers messages waiting for processing.
* **Consumer:** Processes messages.
* **Backpressure:** Controls the flow when incoming work exceeds processing capacity.

# 🗁 Why Backpressure Is Necessary

A queue provides temporary buffering, but it does not automatically solve capacity limitations.

When the producer continuously generates messages faster than consumers can process them, the backlog grows.

Consider the following situation:

* Producer rate: 2,000 messages/second.
* Consumer capacity: 1,200 messages/second.
* Backlog growth: 800 messages/second.

If this continues, the queue eventually consumes excessive memory or disk space.

Common problems include:

* **Queue growth:** Messages accumulate faster than they are processed.
* **Memory exhaustion:** In-memory queues consume available RAM.
* **Storage exhaustion:** Persistent queues consume disk capacity.
* **Increasing latency:** Messages wait longer before processing.
* **Consumer overload:** Consumers become overwhelmed by excessive work.
* **Retry amplification:** Failed messages generate additional processing attempts.
* **Cascading failures:** Overloaded services affect dependent services.
* **Resource contention:** CPU, memory, network, and database resources become saturated.

Backpressure helps control these problems before they become system-wide failures.

# 🗁 How Backpressure Works

A typical backpressure workflow monitors downstream processing capacity and adjusts upstream message production.

```mermaid
flowchart TD
    A[Producer] --> B[Message Queue]
    B --> C[Consumer]
    C --> D{Consumer Capacity Available?}
    D -->|Yes| E[Process Message]
    E --> C
    D -->|No| F[Apply Backpressure]
    F --> G[Slow, Pause, or Reject Production]
    G --> A
```

The important principle is that message production should respect the processing capacity of downstream components.

Backpressure does not necessarily mean stopping all producers. It can also mean reducing their rate or controlling how much work they send.

# 🗁 Producer Rate and Consumer Rate

Two important measurements determine whether a queue is accumulating messages.

**Producer rate (\(\lambda_p\))**

The number of messages generated per unit of time.

**Consumer rate (\(\lambda_c\))**

The number of messages successfully processed per unit of time.

The backlog growth rate can be approximated as:

\[
G = \lambda_p - \lambda_c
\]

Where:

* \(G\) = backlog growth rate.
* \(\lambda_p\) = producer rate.
* \(\lambda_c\) = consumer processing rate.

When:

* \(\lambda_p < \lambda_c\): Consumers can process messages faster than producers generate them.
* \(\lambda_p = \lambda_c\): Incoming and processing rates are balanced.
* \(\lambda_p > \lambda_c\): The backlog grows.

For example:

\[
\lambda_p = 1500
\]

\[
\lambda_c = 1000
\]

\[
G = 1500 - 1000 = 500
\]

The queue accumulates 500 messages every second.

# 🗁 Calculating Queue Growth

Suppose a system has the following workload:

| Metric | Value |
|---|---:|
| Producer rate | 2,000 messages/second |
| Consumer rate | 1,500 messages/second |
| Initial backlog | 10,000 messages |
| Backlog growth | 500 messages/second |

After 60 seconds:

\[
Q_t = Q_0 + (\lambda_p-\lambda_c)t
\]

\[
Q_t = 10000 + (2000-1500)\times60
\]

\[
Q_t = 40000
\]

The queue contains approximately 40,000 pending messages after one minute, assuming constant rates and no other message removals.

This calculation helps estimate how quickly a system approaches its queue capacity.

# 🗁 Backpressure Mechanisms

Different systems implement backpressure using different techniques.

The appropriate mechanism depends on whether producers can pause, whether messages can be rejected, and how much buffering the system can tolerate.

# 🗁 Bounded Queues

A bounded queue has a maximum capacity.

When the queue reaches its configured limit, it stops accepting additional messages or applies a configured overflow policy.

Example:

```javascript
class BoundedQueue {
  constructor(maxSize) {
    this.maxSize = maxSize;
    this.items = [];
  }

  enqueue(message) {
    if (this.items.length >= this.maxSize) {
      return false;
    }

    this.items.push(message);
    return true;
  }

  dequeue() {
    return this.items.shift() ?? null;
  }

  get size() {
    return this.items.length;
  }
}

const queue = new BoundedQueue(1000);

const accepted = queue.enqueue({
  id: 1,
  type: "email"
});

console.log(accepted);
```

The queue accepts messages until its capacity is reached.

Advantages:

* Prevents unlimited memory growth.
* Provides a predictable resource boundary.
* Makes overload easier to detect.

Disadvantages:

* Messages may be rejected when capacity is exhausted.
* Producers need a strategy for handling rejected messages.
* A poorly chosen capacity can cause unnecessary rejections.

A production queue should also consider concurrency, persistence, and the cost of storing each message.

# 🗁 Blocking Producers

A blocking producer waits until the queue has available capacity.

Instead of immediately rejecting a message, the producer pauses until a consumer removes an existing message.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Bounded Queue
    participant C as Consumer

    P->>Q: Submit message
    Q-->>P: Queue is full
    Note over P: Producer waits
    C->>Q: Consume message
    Q-->>P: Capacity available
    P->>Q: Submit message
    Q-->>P: Message accepted
```

Advantages:

* Preserves messages when waiting is acceptable.
* Naturally slows producers.
* Helps maintain a bounded backlog.

Disadvantages:

* Producers may experience increased latency.
* Blocked requests can consume threads or connections.
* Long blocking periods can cause upstream timeouts.

Blocking is particularly useful when producers and consumers operate within the same controlled application or infrastructure.

# 🗁 Message Rejection

A queue can reject new messages when it reaches its capacity.

The producer receives a failure response and decides what to do next.

Possible responses include:

* Retry after a delay.
* Send the message to an alternative queue.
* Persist the message elsewhere.
* Return an error to the caller.
* Discard the message if the workload is explicitly disposable.

Example:

```javascript
async function publishMessage(queue, message) {
  const accepted = await queue.publish(message);

  if (!accepted) {
    throw new Error("Queue capacity exceeded");
  }
}
```

Message rejection protects the queue, but the application must define a reliable rejection-handling strategy.

# 🗁 Load Shedding

Load shedding deliberately drops or rejects work when the system is overloaded.

Unlike ordinary message rejection, load shedding is often a system-level decision to protect critical resources.

Examples:

* Rejecting low-priority analytics events.
* Dropping duplicate telemetry messages.
* Skipping optional background processing.
* Rejecting requests that exceed service capacity.

A load-shedding policy should distinguish between critical and noncritical workloads.

For example, a payment-processing system should not silently discard payment transactions merely because its queue is full.

# 🗁 Throttling

Throttling reduces the rate at which producers send messages.

A service may be allowed to publish only a specific number of messages during a given period.

Example:

```javascript
const MAX_MESSAGES_PER_SECOND = 100;

let messageCount = 0;

setInterval(() => {
  messageCount = 0;
}, 1000);

function canPublish() {
  if (messageCount >= MAX_MESSAGES_PER_SECOND) {
    return false;
  }

  messageCount++;

  return true;
}
```

This simplified example demonstrates the concept. A production implementation should use a proper rate-limiting algorithm and shared coordination when multiple application instances publish messages.

Throttling can be applied at:

* API gateways.
* Producer applications.
* Message brokers.
* Service boundaries.
* Consumer interfaces.

# 🗁 Pull-Based Consumption

In a pull-based model, consumers request messages when they are ready to process them.

The consumer controls how frequently it retrieves work.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Queue
    participant C as Consumer

    P->>Q: Publish messages
    C->>Q: Request messages
    Q-->>C: Return available messages
    C->>C: Process messages
    C->>Q: Request next batch
    Q-->>C: Return next batch
```

Advantages:

* Consumers control their workload.
* Processing capacity can influence retrieval frequency.
* Consumers can reduce polling or retrieval during overload.

Disadvantages:

* Frequent polling may introduce unnecessary overhead.
* Infrequent polling can increase message latency.
* Polling intervals require careful configuration.

Kafka consumers use a pull-based consumption model through polling. Amazon SQS also supports polling, including long polling.

# 🗁 Push-Based Flow Control

In a push-based model, a broker or upstream service sends messages to consumers.

Without flow control, the sender may deliver more messages than the consumer can process.

A push-based system can introduce limits such as:

* Maximum in-flight messages.
* Consumer credits.
* Prefetch limits.
* Delivery windows.
* Acknowledgment-based flow control.

For example, RabbitMQ supports consumer prefetch limits that control the number of unacknowledged messages delivered to a consumer.

This prevents a consumer from receiving an unlimited number of messages before acknowledging previous deliveries.

# 🗁 Prefetch Limits

Prefetch determines how many messages a consumer can receive before acknowledging previously delivered messages.

Suppose:

* Consumer prefetch limit: 20.
* Messages currently unacknowledged: 20.
* Additional messages available in the queue: 500.

The broker does not deliver more messages to that consumer until acknowledgments free capacity, subject to the configured prefetch behavior.

Example with RabbitMQ and Node.js:

```javascript
const amqp = require("amqplib");

async function startConsumer() {
  const connection = await amqp.connect(
    "amqp://localhost"
  );

  const channel = await connection.createChannel();

  const queue = "email_tasks";

  await channel.assertQueue(queue, {
    durable: true
  });

  await channel.prefetch(20);

  await channel.consume(queue, async (message) => {
    if (!message) return;

    try {
      const task = JSON.parse(
        message.content.toString()
      );

      await processEmail(task);

      channel.ack(message);
    } catch (error) {
      channel.nack(message, false, true);
    }
  });
}

async function processEmail(task) {
  // Perform email processing.
}
```

The prefetch setting limits the number of unacknowledged messages delivered to the consumer.

The example requeues failed messages. In a production system, repeated failures should be handled with bounded retries and an appropriate dead-letter policy.

# 🗁 Consumer Scaling

Another way to handle growing backlogs is to increase the number of consumers.

Suppose each consumer can process 500 messages per second.

| Consumers | Total Processing Capacity |
|---:|---:|
| 1 | 500 messages/second |
| 2 | 1,000 messages/second |
| 4 | 2,000 messages/second |
| 8 | 4,000 messages/second |

If the producer generates 2,000 messages per second, four consumers can theoretically match the incoming rate.

However, actual capacity depends on:

* CPU availability.
* Database throughput.
* Network bandwidth.
* External service limits.
* Message processing complexity.
* Lock contention.
* Shared-resource bottlenecks.

Adding consumers does not guarantee linear performance improvement.

# 🗁 Batching

Batching combines multiple messages into a single processing operation.

Instead of processing each message individually, a consumer processes a group of messages together.

For example:

* Individual processing: 100 database writes.
* Batch processing: One bulk database operation containing 100 records.

Advantages:

* Reduces network overhead.
* Improves database efficiency.
* Can increase overall throughput.

Disadvantages:

* Messages may wait while a batch is collected.
* Large batches require more memory.
* A failed batch may require individual message recovery.

Batch size and maximum waiting time should be configured according to the application's latency requirements.

# 🗁 Buffering

Buffering temporarily stores messages before processing.

It absorbs short-term workload spikes and prevents brief increases in producer activity from immediately overwhelming consumers.

However, buffering is not a permanent solution to a sustained capacity shortage.

If the average producer rate remains higher than the consumer rate, the backlog continues growing regardless of the initial buffer size.

# 🗁 Reactive Streams Backpressure

Reactive Streams defines a protocol for asynchronous stream processing with non-blocking backpressure.

Its central idea is that a subscriber explicitly communicates how many elements it is ready to receive.

A subscriber can request a specific number of elements using `request(n)`.

For example:

```text
Subscriber requests 10 elements
        |
        v
Publisher emits up to 10 elements
        |
        v
Subscriber processes the elements
        |
        v
Subscriber requests another 10
```

This allows downstream processing capacity to influence upstream production.

The main participants are:

* **Publisher:** Produces elements.
* **Subscriber:** Receives and processes elements.
* **Subscription:** Controls demand and cancellation.
* **Processor:** Acts as both a subscriber and publisher.

A simplified flow:

```mermaid
sequenceDiagram
    participant S as Subscriber
    participant U as Subscription
    participant P as Publisher

    S->>P: Subscribe
    P-->>S: onSubscribe
    S->>U: request(10)
    P-->>S: onNext(element 1)
    P-->>S: onNext(element 2)
    P-->>S: onNext(... up to 10)
    S->>U: request(10)
    P-->>S: Next requested elements
```

Reactive Streams is useful for asynchronous pipelines where producers and consumers need coordinated demand management.

Technologies and libraries that support reactive programming include Project Reactor, RxJava, and Akka Streams.

# 🗁 Broker-Level Backpressure

Message brokers provide different mechanisms for controlling message delivery and consumption.

**RabbitMQ**

RabbitMQ supports:

* Consumer prefetch limits.
* Acknowledgment-based delivery control.
* Queue length limits.
* Publisher confirms.
* Consumer flow control.

These mechanisms help prevent consumers and brokers from becoming overwhelmed.

**Apache Kafka**

Kafka consumers retrieve records using polling.

Important considerations include:

* Consumer polling frequency.
* Maximum records returned per poll.
* Consumer processing capacity.
* Partition assignment.
* Consumer lag.

Kafka does not generally push records to consumers in the same way as a traditional push-based broker. Consumers control retrieval through polling.

**Amazon SQS**

Amazon SQS provides:

* Short polling.
* Long polling.
* Visibility timeouts.
* Configurable message retention.
* Queue-level and service-level throughput controls.

Consumers should retrieve messages at a rate that their processing capacity can support.

**Redis Streams**

Redis Streams consumer groups support:

* Message delivery tracking.
* Pending entries.
* Consumer acknowledgments.
* Claiming messages from inactive consumers.

These features help applications coordinate consumption and recover messages that remain unprocessed.

# 🗁 Queue Capacity and Overflow Policies

A queue should have a capacity strategy that reflects available resources and workload requirements.

Common policies include:

| Policy | Behavior |
|---|---|
| Reject new messages | Refuse messages when full |
| Block producers | Wait until capacity becomes available |
| Drop newest | Discard incoming messages |
| Drop oldest | Remove older queued messages |
| Drop low-priority work | Preserve more important workloads |
| Persist externally | Move backlog to durable storage |

The correct policy depends on message importance and delivery guarantees.

For example:

* Payment transactions generally require durable handling.
* Debug telemetry may be suitable for controlled dropping.
* Email notifications may be retried or stored for later processing.
* Real-time sensor readings may prioritize freshness over processing every historical reading.

Never select an overflow policy without understanding the consequences of losing or delaying messages.

# 🗁 Queue Retention and Backlog Management

Queue retention determines how long messages remain available for processing.

A retention policy may be based on:

* Maximum message age.
* Maximum queue size.
* Maximum storage usage.
* Application-specific expiration rules.

Retention limits protect storage resources, but they can also result in message expiration.

Backlog management should define:

* Maximum acceptable queue depth.
* Maximum acceptable message age.
* Expiration behavior.
* Dead-letter handling.
* Recovery procedures after an extended outage.

A queue that remains within its storage limit can still be unhealthy if messages wait too long before processing.

# 🗁 Backpressure and Little's Law

Little's Law describes the relationship between the average number of items in a stable system, arrival rate, and average time spent in the system.

\[
L = \lambda W
\]

Where:

* \(L\) = Average number of messages in the system.
* \(\lambda\) = Average arrival or throughput rate.
* \(W\) = Average time a message spends in the system.

For example, if a system processes 200 messages per second and the average time spent in the system is 5 seconds:

\[
L = 200 \times 5
\]

\[
L = 1000
\]

The system contains an average of approximately 1,000 messages.

This relationship is useful for understanding queue depth and processing latency.

It assumes a stable system with well-defined long-term averages. It does not mean that increasing queue depth will improve throughput.

# 🗁 Backpressure vs Throttling vs Rate Limiting vs Load Shedding

These concepts are related but serve different purposes.

| Concept | Primary Purpose |
|---|---|
| Backpressure | Communicate downstream capacity and control upstream flow |
| Throttling | Reduce the rate of incoming work |
| Rate limiting | Enforce a defined request or message rate |
| Load shedding | Reject or discard work to protect system resources |

For example:

* A consumer requests fewer messages because it is overloaded: backpressure.
* A producer slows down to 100 messages per second: throttling.
* An API allows 1,000 requests per minute: rate limiting.
* A service rejects noncritical requests during overload: load shedding.

A production architecture can use all four techniques together.

# 🗁 Dynamic Backpressure and Auto-Scaling

A system can adjust its processing capacity based on observed workload.

For example, when queue depth increases beyond a threshold, the infrastructure can add consumer instances.

```mermaid
flowchart TD
    A[Monitor Queue Metrics] --> B{Queue Backlog Increasing?}
    B -->|No| C[Maintain Current Capacity]
    B -->|Yes| D{Can Consumers Scale?}
    D -->|Yes| E[Add Consumer Instances]
    E --> F[Increase Processing Capacity]
    F --> G[Monitor Queue Recovery]
    D -->|No| H[Throttle or Reject Producers]
    H --> I[Protect System Resources]
```

Useful scaling signals include:

* Queue depth.
* Consumer utilization.
* Message processing latency.
* Oldest message age.
* Consumer lag.
* Incoming message rate.
* Processing rate.

Autoscaling must account for startup delays, downstream dependencies, and resource limits.

Adding consumers can make an overloaded database even more overloaded if every consumer performs expensive database operations.

Scaling should therefore be coordinated with the capacity of dependent systems.

# 🗁 Monitoring Backpressure

Backpressure is only effective when the system can detect overload conditions.

Important operational metrics include:

| Metric | What It Indicates |
|---|---|
| Queue depth | Number of pending messages |
| Enqueue rate | Incoming message rate |
| Dequeue rate | Message retrieval rate |
| Processing rate | Successfully completed messages |
| Oldest message age | How long the oldest pending message has waited |
| Processing latency | Time required to process a message |
| Consumer utilization | How busy consumers are |
| Unacknowledged messages | Messages delivered but not acknowledged |
| Rejection count | Number of messages refused |
| Retry count | Number of processing attempts |
| Dead-letter count | Number of messages moved to dead-letter storage |
| Consumer lag | Difference between produced and consumed progress |

Queue depth alone is not enough.

For example, a queue containing 10,000 messages may be healthy if consumers can process them quickly. The same queue depth may be critical if the oldest message has been waiting for several hours.

# 🗁 Example: Order Processing System

Consider an e-commerce application that receives customer orders.

The system uses a queue to process order-related background tasks.

Initially:

* Producers generate 800 tasks per second.
* Consumers process 1,000 tasks per second.
* The queue remains stable.

During a promotional event:

* Producers generate 3,000 tasks per second.
* Consumers still process 1,000 tasks per second.
* The backlog grows by 2,000 tasks per second.

The architecture can respond using several techniques:

1. Monitor queue depth and oldest message age.
2. Increase consumer instances when downstream capacity permits.
3. Apply bounded prefetch to prevent individual consumers from receiving too many tasks.
4. Throttle noncritical producers.
5. Reject or defer optional workloads when capacity is exhausted.
6. Preserve critical order-processing messages in durable storage.
7. Monitor processing rates until the backlog returns to an acceptable level.

```mermaid
flowchart TD
    A[Customer Places Order] --> B[Order Service]
    B --> C[Order Queue]
    C --> D[Queue Monitoring]
    D --> E[Consumer Group]
    E --> F[Order Processing]
    F --> G[Database]
    D --> H{Overloaded?}
    H -->|No| I[Normal Processing]
    H -->|Yes| J[Apply Backpressure]
    J --> K[Scale Consumers]
    J --> L[Throttle Noncritical Work]
    J --> M[Limit Message Delivery]
    K --> E
    L --> B
    M --> E
```

The objective is not necessarily to eliminate every temporary backlog. The objective is to keep the system within its resource and latency limits while preserving the required delivery guarantees.

# 🗁 Implementation Best Practices

Follow these principles when designing backpressure into a queue-based architecture:

* Define maximum queue capacity.
* Measure producer and consumer rates.
* Track queue depth and oldest message age.
* Choose an explicit overflow policy.
* Use bounded in-flight message delivery.
* Apply consumer prefetch limits where supported.
* Use pull-based consumption when it suits the workload.
* Scale consumers only when downstream dependencies have capacity.
* Implement controlled retries with backoff.
* Prevent failed messages from retrying indefinitely.
* Use dead-letter queues for messages requiring separate handling.
* Prioritize critical workloads where appropriate.
* Apply rate limits at service boundaries.
* Avoid unlimited in-memory buffering.
* Monitor resource consumption and processing latency.
* Test overload behavior before production deployment.
* Document what happens when every queue reaches capacity.

# 🗁 Common Mistakes

**Using an unlimited queue**

An unlimited queue postpones overload rather than solving it. Eventually, available memory or storage can be exhausted.

**Scaling consumers without checking dependencies**

More consumers can increase database connections, API requests, and resource contention.

**Using retries without limits**

Aggressive retries can increase traffic during an outage and make the original failure worse.

**Ignoring message age**

A queue may have a manageable message count while still violating application latency requirements.

**Using large prefetch values without measurement**

Excessive prefetch can distribute too many unacknowledged messages to individual consumers.

**Dropping messages without defining business rules**

Discarding work may cause lost orders, notifications, or other important operations.

**Treating buffering as unlimited capacity**

Buffering is useful for temporary spikes, not for a sustained imbalance between production and consumption.

# 🗁 Backpressure Design Checklist

* [ ] Producer and consumer throughput have been measured.
* [ ] Maximum queue capacity has been configured.
* [ ] Queue overflow behavior is explicitly defined.
* [ ] Consumer concurrency is controlled.
* [ ] In-flight message limits are configured.
* [ ] Producers can handle throttling or rejection.
* [ ] Critical messages have appropriate delivery guarantees.
* [ ] Retry policies are bounded.
* [ ] Dead-letter handling is configured.
* [ ] Queue depth and message age are monitored.
* [ ] Consumer scaling considers downstream capacity.
* [ ] Overload and recovery scenarios have been tested.

# 🗁 Summary

Backpressure is an essential flow-control technique for queue-based and distributed systems.

It prevents producers from overwhelming downstream consumers by controlling how much work enters or moves through the system.

Important techniques include:

* Bounded queues.
* Blocking producers.
* Message rejection.
* Load shedding.
* Throttling.
* Pull-based consumption.
* Prefetch limits.
* Consumer scaling.
* Batching and buffering.
* Reactive Streams demand management.

A reliable queue architecture should not assume that consumers can always process every incoming message immediately. It should explicitly define how the system behaves when demand exceeds capacity.

The central principle is simple:

**Control incoming work according to available processing capacity, rather than allowing an uncontrolled backlog to accumulate.**

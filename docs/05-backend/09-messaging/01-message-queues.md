# Message Queues

A message queue is a communication mechanism that allows applications or services to exchange messages asynchronously.

Messages are placed into a queue by producers and retrieved by consumers for processing.

The queue acts as an intermediary between the producer and consumer, allowing them to operate independently.

For example, an e-commerce application may need to send an order confirmation email after a customer places an order.

Instead of sending the email directly during the HTTP request, the application can place an email job into a queue.

A background worker retrieves the job and sends the email.

```text
                 Client
                   |
                   v
              Order API
                   |
                   v
              Save Order
                   |
                   v
             Message Queue
                   |
                   v
              Email Worker
                   |
                   v
              Send Email
```

The API does not need to wait for email delivery before responding to the client.

# 🗁 Why Message Queues Matter

Message queues help applications handle workloads that do not need to be completed immediately.

Important benefits include:

* **Asynchronous Processing:** Execute time-consuming tasks outside the main request-response cycle.
* **Loose Coupling:** Producers do not need direct knowledge of consumer implementations.
* **Load Leveling:** Absorb traffic spikes and process work at a controlled rate.
* **Scalability:** Add more consumers when processing demand increases.
* **Reliability:** Durable queues can retain messages when consumers are temporarily unavailable.
* **Fault Isolation:** A consumer failure does not necessarily prevent producers from submitting new messages.
* **Task Distribution:** Multiple workers can process different messages concurrently.

Message queues are commonly used for:

* Sending emails and SMS messages.
* Processing payments.
* Generating reports.
* Resizing uploaded images.
* Processing video files.
* Synchronizing external systems.
* Sending notifications.
* Running scheduled background jobs.
* Processing orders.
* Updating search indexes.

# 🗁 Core Message Queue Components

A message queue architecture contains several components.

**Producer**

A producer creates and publishes messages to a queue.

Example: An order service creates a message when a customer places an order.

**Queue**

A queue stores messages until consumers retrieve and process them.

**Consumer**

A consumer receives messages and executes the associated business logic.

Example: An email worker receives an email job and sends the message.

**Message Broker**

A message broker manages message storage, routing, delivery, and acknowledgment.

Examples include RabbitMQ, Apache Kafka, and Redis Streams, although their underlying messaging models differ.

**Acknowledgment**

An acknowledgment indicates that a consumer has successfully processed a message according to the broker's delivery protocol.

**Dead-Letter Queue**

A dead-letter queue stores messages that cannot be processed successfully after configured attempts or under specific failure conditions.

# 🗁 How a Message Queue Works

A basic message queue workflow follows this sequence:

```text
Producer
   |
   | 1. Create Message
   v
Message Broker
   |
   | 2. Store Message
   v
Queue
   |
   | 3. Deliver Message
   v
Consumer
   |
   | 4. Process Message
   v
Business Operation
   |
   | 5. Acknowledge
   v
Message Broker
   |
   v
Message Completed
```

The exact acknowledgment and deletion behavior depends on the messaging technology.

For example, RabbitMQ generally removes an acknowledged message from its queue.

Kafka retains records according to its retention configuration, even after consumers process them.

# 🗁 Message Structure

A message usually contains a payload and metadata.

Example:

```json
{
  "messageId": "msg-1001",
  "type": "email.send",
  "createdAt": "2026-11-22T08:00:00.000Z",
  "payload": {
    "to": "alice@example.com",
    "subject": "Order Confirmation",
    "body": "Your order has been received."
  }
}
```

Common message fields include:

| Field | Purpose |
| --- | --- |
| `messageId` | Unique message identifier |
| `type` | Identifies the message or operation |
| `createdAt` | Message creation timestamp |
| `payload` | Business data required for processing |
| `correlationId` | Connects related operations |
| `traceId` | Helps distributed tracing |
| `retryCount` | Tracks retry attempts when managed by the application |
| `priority` | Represents processing priority when supported |

Not every broker provides these fields automatically. Applications often define their own message envelope.

# 🗁 Producer and Consumer Separation

One of the main advantages of message queues is that producers and consumers do not need to operate at the same time.

Consider this example:

```text
10:00 AM

Producer:
    Publishes 100 email jobs.

Queue:
    Stores 100 messages.

Consumer:
    Temporarily unavailable.

10:05 AM

Consumer:
    Starts running.

Queue:
    Delivers pending messages.

Consumer:
    Processes email jobs.
```

A durable queue can retain messages while consumers are unavailable.

This allows producers to continue accepting work without requiring consumers to be immediately available.

The guarantee depends on the broker configuration, message persistence, replication, and acknowledgment behavior.

# 🗁 Point-to-Point Messaging

Point-to-point messaging is a common queue communication model.

A producer sends messages to a queue, and competing consumers process those messages.

```text
                 Producer
                     |
                     v
                   Queue
                     |
             +-------+-------+
             |               |
             v               v
         Consumer A      Consumer B
```

Each message is normally assigned to one competing consumer.

For example:

```text
Queue:
    Job 1
    Job 2
    Job 3
    Job 4

Consumer A:
    Job 1
    Job 3

Consumer B:
    Job 2
    Job 4
```

The broker determines how messages are distributed according to its delivery and scheduling behavior.

Common use cases include:

* Background task processing.
* Email delivery.
* Payment jobs.
* Image processing.
* Report generation.

# 🗁 Competing Consumers

Competing consumers are multiple workers that consume messages from the same queue.

They allow applications to process jobs concurrently.

Example:

```text
                  Job Queue
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Worker A    Worker B    Worker C
```

If one worker becomes unavailable, other workers may continue processing messages.

Adding consumers can increase processing capacity, provided the downstream services and broker can handle the additional workload.

However, more consumers do not always mean better performance.

Consider:

* Database connection limits.
* External API rate limits.
* CPU and memory consumption.
* Message processing duration.
* Broker throughput.
* Ordering requirements.

# 🗁 Message Acknowledgment

Acknowledgment, commonly called ACK, informs the broker that a message has been processed successfully.

For brokers with acknowledgment-based delivery, a message may remain eligible for redelivery until it is acknowledged.

Consider this workflow:

```text
Queue
  |
  v
Deliver Message
  |
  v
Consumer Processes Message
  |
  v
ACK
  |
  v
Message Completed
```

If a consumer crashes before acknowledging the message, the broker may deliver it again.

This protects against certain message-loss scenarios but introduces the possibility of duplicate processing.

# 🗁 Automatic vs Manual Acknowledgment

**Automatic Acknowledgment**

The broker or client considers a message handled without waiting for the application to explicitly acknowledge successful business processing.

This can be convenient, but depending on the broker and configuration, a crash during processing can result in message loss.

**Manual Acknowledgment**

The consumer explicitly acknowledges the message after successful processing.

Example using RabbitMQ:

```typescript
channel.consume("email-queue", async (message) => {
  if (!message) {
    return;
  }

  try {
    const email = JSON.parse(
      message.content.toString(),
    );

    await sendEmail(email);

    channel.ack(message);
  } catch (error) {
    channel.nack(message, false, true);
  }
});
```

The `ack` method acknowledges successful processing.

The `nack` method negatively acknowledges a message.

In this example, the final argument requests requeueing.

Repeated immediate requeueing can create a retry loop. Production systems should use bounded retries and delayed retry mechanisms.

# 🗁 Message Durability

Message durability determines whether messages survive broker restarts or failures.

Durability depends on several factors:

* Durable queue configuration.
* Persistent message configuration.
* Broker persistence mechanisms.
* Replication and redundancy.
* Successful publisher confirmation.
* Infrastructure failure characteristics.

For example, in RabbitMQ, declaring a durable queue does not automatically make every published message persistent.

A durable queue and persistent messages are separate configuration concerns.

A simplified RabbitMQ declaration:

```typescript
await channel.assertQueue("email-queue", {
  durable: true,
});
```

Publishing a persistent message:

```typescript
channel.sendToQueue(
  "email-queue",
  Buffer.from(
    JSON.stringify({
      to: "alice@example.com",
      subject: "Welcome",
    }),
  ),
  {
    persistent: true,
  },
);
```

Publisher confirms can provide additional assurance that the broker has accepted the publication according to its configured guarantees.

Durability is not an absolute guarantee against every possible infrastructure failure.

# 🗁 Message Ordering

Message ordering describes the sequence in which messages are delivered or processed.

Consider these order events:

```text
order.created
order.paid
order.shipped
```

Processing `order.shipped` before `order.paid` may cause incorrect application behavior.

Queue ordering depends on:

* Broker implementation.
* Number of consumers.
* Acknowledgment behavior.
* Redelivery.
* Retry mechanisms.
* Priority configuration.
* Parallel processing.

Even if a broker delivers messages in order, concurrent consumers may finish processing them in a different order.

If ordering is important, consider:

* Processing related messages sequentially.
* Partitioning work by entity identifier.
* Using a single consumer for a specific ordered workflow.
* Implementing sequence numbers.
* Rejecting outdated events.
* Using a broker with appropriate partition-ordering guarantees.

# 🗁 Message Priority

Some messaging systems support message priorities.

Priority allows important messages to be processed ahead of less important messages.

Example:

```text
High Priority:
    Payment Confirmation
    Security Notification

Normal Priority:
    Welcome Email
    Report Generation

Low Priority:
    Background Analytics
```

RabbitMQ supports queue priorities through queue configuration.

However, priority can introduce starvation: low-priority messages may wait indefinitely if high-priority traffic is continuously available.

Priority support and scheduling behavior vary by broker.

# 🗁 Queue Backlog

A queue backlog is the number of messages waiting to be processed.

Example:

```text
Queue Statistics

Pending Messages: 10,000
Active Consumers: 2
Average Processing Time: 500 ms
```

A growing backlog can indicate:

* Insufficient consumer capacity.
* Slow processing.
* Downstream service failures.
* Unexpected traffic spikes.
* Consumer crashes.
* Incorrect acknowledgment handling.

Important queue metrics include:

* Queue depth.
* Message arrival rate.
* Message processing rate.
* Oldest message age.
* Consumer count.
* Unacknowledged messages.
* Retry count.
* Dead-letter count.

A healthy queue does not necessarily need to remain empty. The important factor is whether messages are processed within the application's acceptable latency.

# 🗁 Backpressure and Load Leveling

Backpressure is a mechanism for controlling work when a system cannot process incoming requests at the current rate.

Message queues can absorb traffic spikes and allow consumers to process messages at a manageable rate.

Example:

```text
Incoming Requests:
    1,000 jobs/second

Queue:
    Stores pending jobs

Consumers:
    Process 300 jobs/second
```

The backlog grows because incoming traffic exceeds processing capacity.

If the traffic spike is temporary, consumers may eventually catch up.

If the arrival rate continuously exceeds processing capacity, the queue will keep growing.

Possible solutions include:

* Increasing consumer capacity.
* Reducing processing cost.
* Applying producer rate limits.
* Rejecting low-priority work.
* Scaling downstream dependencies.
* Introducing load shedding.
* Setting queue capacity or backlog policies.

A queue delays work; it does not eliminate insufficient processing capacity.

# 🗁 Message Queue vs Direct HTTP Communication

| Feature | Message Queue | Direct HTTP |
| --- | --- | --- |
| Communication | Asynchronous by default | Usually synchronous request-response |
| Coupling | Lower runtime coupling | Caller depends on receiver availability |
| Response | Usually processed later | Response returned during request |
| Traffic spikes | Can absorb temporary spikes | Requires immediate processing capacity |
| Delivery | Can provide durable delivery | Request delivery depends on the HTTP workflow |
| Retry | Often supported by broker or application | Usually implemented by client or service |
| Ordering | Broker-dependent | Request ordering is application-dependent |
| Best suited for | Background jobs and asynchronous workflows | Immediate queries and synchronous operations |

Use HTTP when the caller needs an immediate response.

Use messaging when the work can be processed asynchronously or needs to be distributed independently.

Many production applications use both.

# 🗁 Message Queue vs Publish-Subscribe

Although both are messaging approaches, their delivery models differ.

| Feature | Message Queue | Publish-Subscribe |
| --- | --- | --- |
| Primary model | Point-to-point work distribution | Event distribution |
| Consumers | Usually competing consumers | Independent subscribers |
| Message handling | One competing consumer processes a message | Multiple subscribers can receive the same publication |
| Common purpose | Execute jobs | Notify interested components |
| Example | Send an email job | Broadcast `order.created` |

Some brokers support both patterns through queues, exchanges, topics, subscriptions, or consumer groups.

# 🗁 RabbitMQ Message Queue Example

RabbitMQ is a message broker commonly used for queue-based task processing.

Install the client:

```bash
npm install amqplib
npm install -D @types/amqplib
```

Start a RabbitMQ server locally, then create a connection.

**Producer**

```typescript
import amqp from "amqplib";

async function publishEmailJob() {
  const connection = await amqp.connect(
    "amqp://localhost",
  );

  const channel = await connection.createChannel();

  const queue = "email-queue";

  await channel.assertQueue(queue, {
    durable: true,
  });

  const message = {
    to: "alice@example.com",
    subject: "Welcome",
    body: "Welcome to our application.",
  };

  channel.sendToQueue(
    queue,
    Buffer.from(JSON.stringify(message)),
    {
      persistent: true,
    },
  );

  await channel.close();
  await connection.close();
}

publishEmailJob().catch(console.error);
```

This example demonstrates basic publishing.

For production publishing, use a confirm channel and wait for publisher confirmation. Also manage connection lifecycle and handle backpressure.

**Consumer**

```typescript
import amqp from "amqplib";

async function startEmailWorker() {
  const connection = await amqp.connect(
    "amqp://localhost",
  );

  const channel = await connection.createChannel();

  const queue = "email-queue";

  await channel.assertQueue(queue, {
    durable: true,
  });

  await channel.prefetch(5);

  await channel.consume(
    queue,
    async (message) => {
      if (!message) {
        return;
      }

      try {
        const email = JSON.parse(
          message.content.toString(),
        );

        await sendEmail(email);

        channel.ack(message);
      } catch (error) {
        console.error("Email processing failed:", error);

        channel.nack(message, false, false);
      }
    },
    {
      noAck: false,
    },
  );
}

startEmailWorker().catch(console.error);
```

The consumer processes messages and acknowledges successful operations.

The example uses `nack` without requeueing for failed messages. Depending on queue configuration, such messages can be discarded or routed to a dead-letter exchange.

For production systems, configure a deliberate retry and dead-letter strategy.

# 🗁 Redis Streams as a Message Queue

Redis Streams provides a persistent append-only stream structure that supports consumer groups.

Unlike Redis Pub/Sub, stream entries can remain available for consumers that are temporarily disconnected, subject to the stream's retention and trimming configuration.

A stream can be used to distribute background jobs.

**Publishing a Message**

```typescript
await redis.xAdd(
  "email-stream",
  "*",
  {
    to: "alice@example.com",
    subject: "Welcome",
    body: "Welcome to our application.",
  },
);
```

The `*` argument asks Redis to generate an entry ID.

**Creating a Consumer Group**

```typescript
await redis.xGroupCreate(
  "email-stream",
  "email-workers",
  "0",
  {
    MKSTREAM: true,
  },
);
```

The `MKSTREAM` option creates the stream if it does not exist.

**Reading Messages**

```typescript
const messages = await redis.xReadGroup(
  "email-workers",
  "worker-1",
  [
    {
      key: "email-stream",
      id: ">",
    },
  ],
  {
    COUNT: 5,
    BLOCK: 5000,
  },
);
```

The `>` ID requests messages that have not previously been delivered to another consumer in the group.

**Acknowledging a Message**

After successfully processing a message:

```typescript
await redis.xAck(
  "email-stream",
  "email-workers",
  messageId,
);
```

Acknowledgment removes the message from the consumer group's pending-entry tracking.

It does not delete the entry from the stream.

**Important Considerations**

Redis Streams requires additional handling for:

* Pending entries.
* Consumer crashes.
* Message claiming and recovery.
* Retry limits.
* Duplicate processing.
* Stream retention and trimming.
* Consumer group monitoring.

A complete worker should recover abandoned pending messages rather than assuming that every delivered message is successfully processed.

# 🗁 Message Queue in a Node.js Application

A practical backend architecture separates HTTP request handling from background processing.

```text
                 Client
                   |
                   v
               Express API
                   |
                   v
              Create Order
                   |
                   v
              Save Database
                   |
                   v
              Publish Job
                   |
                   v
              Message Queue
                   |
                   v
              Order Worker
                   |
                   v
           Send Confirmation
```

A simplified API handler:

```typescript
app.post("/orders", async (req, res) => {
  const order = await database.orders.create({
    data: req.body,
  });

  await publishOrderConfirmation({
    orderId: order.id,
    customerId: order.customerId,
  });

  res.status(201).json({
    message: "Order created",
    orderId: order.id,
  });
});
```

A background worker can process the job independently.

In production, consider the possibility that the database transaction succeeds but publishing the message fails.

The transactional outbox pattern can help make the database change and event recording reliable.

# 🗁 Message Queue Failure Scenarios

A reliable messaging architecture must account for failures at different stages.

**Producer Failure**

The producer may fail before publishing the message.

The application should handle publication failures and avoid reporting an operation as successfully queued when it was not accepted.

**Broker Failure**

The broker may become unavailable.

Possible mitigation strategies include:

* Durable broker configuration.
* Replication.
* Publisher confirms.
* Connection recovery.
* Retry with backoff.
* Monitoring and alerting.

**Consumer Failure**

A consumer may crash while processing a message.

If the message has not been acknowledged, the broker may redeliver it.

**Processing Failure**

A consumer may receive a message but fail because of an external dependency.

The application should apply a bounded retry policy and route permanently failing messages to a dead-letter mechanism.

**Duplicate Delivery**

A message may be delivered more than once.

Consumers should use idempotency controls to avoid duplicate business effects.

# 🗁 Security Considerations

Message queues can contain sensitive business information.

Important security practices include:

* Require authentication for broker connections.
* Use TLS for communication across untrusted networks.
* Apply least-privilege permissions.
* Restrict which applications can publish and consume messages.
* Validate message payloads.
* Avoid placing unnecessary secrets in messages.
* Protect message retention and backups.
* Monitor unauthorized access.
* Use separate environments and credentials.
* Define message expiration and retention policies.

A consumer should never assume that a message is trustworthy merely because it came from a broker.

# 🗁 Best Practices

* Use message queues for work that does not need to finish during the HTTP request.
* Keep message payloads small and focused.
* Include unique message identifiers.
* Define message contracts and versioning rules.
* Use durable queues and persistent messages when appropriate.
* Use publisher confirmations where supported.
* Prefer manual acknowledgment for operations that require processing confirmation.
* Make consumers idempotent.
* Configure bounded retries and exponential backoff.
* Use dead-letter queues for messages that cannot be processed.
* Monitor queue depth and message age.
* Apply consumer prefetch or concurrency limits.
* Avoid unbounded queue growth.
* Keep producers independent of consumer implementation details.
* Handle broker and consumer failures explicitly.
* Use distributed tracing and correlation identifiers.
* Test duplicate delivery, redelivery, and consumer crashes.
* Use an outbox pattern when database updates and message publication must be coordinated reliably.

# 🗁 Practical Exercises

**Exercise: Basic Message Queue**

Create a producer that publishes messages to a queue.

Create a consumer that retrieves and prints each message.

Verify that the consumer can process messages published before it starts.

**Exercise: Background Email Worker**

Build an API endpoint that accepts email requests and publishes jobs to a queue.

Create a separate worker that sends the emails.

Return the API response without waiting for email delivery.

**Exercise: Competing Consumers**

Run multiple workers against the same queue.

Publish several messages and observe how the broker distributes work.

Measure processing throughput as you increase the number of workers.

**Exercise: Manual Acknowledgment**

Implement manual acknowledgment.

Simulate a consumer crash before acknowledgment.

Verify that the message can be redelivered.

**Exercise: Retry and Dead-Letter Handling**

Make a consumer fail intentionally.

Implement bounded retries and route permanently failing messages to a dead-letter queue.

**Exercise: Idempotent Consumer**

Publish the same message multiple times.

Use a unique message identifier and database uniqueness constraint to prevent duplicate business operations.

**Exercise: Queue Monitoring**

Measure:

* Pending message count.
* Processing rate.
* Consumer count.
* Failed messages.
* Oldest message age.

Create an alert when the queue backlog exceeds a defined threshold.

# 🗁 Key Takeaways

* A message queue enables asynchronous communication between producers and consumers.
* Producers publish messages, while consumers process them independently.
* Message brokers manage delivery, storage, routing, and acknowledgments.
* Point-to-point queues are useful for distributing background jobs.
* Competing consumers allow multiple workers to process messages concurrently.
* Acknowledgments determine when a broker considers a message successfully handled.
* Durable queues and persistent messages help protect messages against certain failures.
* Message ordering depends on broker behavior and consumer concurrency.
* Backpressure and load leveling help control processing workloads.
* At-least-once delivery requires idempotent consumers.
* RabbitMQ and Redis Streams provide different approaches to queue-based processing.
* Retries, dead-letter queues, monitoring, and failure recovery are essential for production systems.

# 🗁 Further Reading

* [RabbitMQ Documentation — Queues](https://www.rabbitmq.com/docs/queues)
* [RabbitMQ Documentation — Consumers](https://www.rabbitmq.com/docs/consumers)
* [RabbitMQ Documentation — Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
* [RabbitMQ Documentation — Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
* [Redis Documentation — Streams](https://redis.io/docs/latest/develop/data-types/streams/)
* [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
* [Microsoft — Asynchronous Messaging](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/messaging)
* [AWS — Message Queues](https://aws.amazon.com/message-queue/)

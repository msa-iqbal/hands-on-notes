# RabbitMQ

RabbitMQ is an open-source message broker that enables applications and services to communicate through asynchronous messaging.

It receives messages from producers, routes them through exchanges, stores them in queues, and delivers them to consumers.

RabbitMQ is commonly used for:

* Background job processing.
* Microservice communication.
* Asynchronous task execution.
* Event-driven architectures.
* Work distribution.
* Reliable message delivery.
* Application integration.

For example, an e-commerce application can use RabbitMQ to process orders, send notifications, generate invoices, and update inventory without performing every operation inside the original HTTP request.

```mermaid
flowchart LR
    P1["Producer 1"]
    P2["Producer 2"]

    subgraph RMQ["RabbitMQ Message Broker"]
        E["Exchange"]
        Q1["Queue 1"]
        Q2["Queue 2"]
        Q3["Queue 3"]

        E -->|Routing Key A| Q1
        E -->|Routing Key B| Q2
        E -->|Routing Key C| Q3
    end

    C1["Consumer 1"]
    C2["Consumer 2"]
    C3["Consumer 3"]

    P1 -->|Publish Message| E
    P2 -->|Publish Message| E

    Q1 --> C1
    Q2 --> C2
    Q3 --> C3

    style RMQ fill:#fff7ed,stroke:#ea580c,color:#7c2d12
    style E fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style Q1 fill:#d1fae5,stroke:#059669,color:#064e3b
    style Q2 fill:#d1fae5,stroke:#059669,color:#064e3b
    style Q3 fill:#d1fae5,stroke:#059669,color:#064e3b
```

# 🗁 Why RabbitMQ?

Without a message broker, applications often communicate directly through HTTP requests.

This creates dependencies between services.

For example:

```text
                 Order API
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Inventory  Email     Analytics
       Service   Service    Service
```

If the email service becomes unavailable, the order API may experience delays or failures.

RabbitMQ introduces an intermediary:

```text
                 Order API
                    |
                    v
                 RabbitMQ
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Inventory  Email     Analytics
       Worker    Worker     Worker
```

The order service publishes messages without waiting for every consumer to finish processing them.

# 🗁 RabbitMQ Architecture

RabbitMQ uses several important components.

**Producer**

An application that publishes messages to RabbitMQ.

**Exchange**

An exchange receives messages from producers and routes them to queues according to its type and configuration.

**Queue**

A queue stores messages until consumers receive and process them.

**Binding**

A binding connects an exchange to a queue and can include a routing key.

**Routing Key**

A routing key is a string used by certain exchange types to determine where a message should be routed.

**Consumer**

An application that receives and processes messages from a queue.

**Broker**

The RabbitMQ server that manages connections, channels, exchanges, queues, and message delivery.

# 🗁 How RabbitMQ Works

A typical RabbitMQ workflow follows these steps:

```text
Producer
   |
   | Publish Message
   v
Exchange
   |
   | Apply Routing Rules
   v
Queue
   |
   | Deliver Message
   v
Consumer
   |
   | Process Message
   v
Acknowledgment
   |
   v
Message Removed
```

The workflow can be described as:

* The producer creates a message.
* The producer publishes it to an exchange.
* The exchange evaluates its routing configuration.
* The message is routed to one or more queues.
* A consumer receives the message.
* The consumer processes the message.
* The consumer acknowledges successful processing.
* RabbitMQ removes the acknowledged message from the queue.

If processing fails, the consumer can reject or negatively acknowledge the message according to the configured behavior.

# 🗁 Exchanges

An exchange is responsible for routing published messages to queues.

RabbitMQ provides four commonly used exchange types:

* Direct Exchange.
* Fanout Exchange.
* Topic Exchange.
* Headers Exchange.

Each exchange type uses a different routing strategy.

# 🗁 Direct Exchange

A direct exchange routes messages to queues whose binding key exactly matches the message routing key.

Example:

```text
                 Producer
                    |
                    v
              Direct Exchange
                    |
             Routing Key: email
                    |
          +---------+---------+
          |                   |
          v                   v
       Email Queue        SMS Queue
       Binding: email     Binding: sms
```

If the producer publishes a message with the routing key `email`, it is routed to the email queue.

Example:

```typescript
channel.publish(
  "notifications",
  "email",
  Buffer.from("Send welcome email"),
);
```

A queue binding:

```typescript
await channel.bindQueue(
  "email-queue",
  "notifications",
  "email",
);
```

Direct exchanges are useful for routing messages to specific categories.

# 🗁 Fanout Exchange

A fanout exchange broadcasts messages to every queue bound to it.

It ignores the routing key.

Example:

```text
                 Producer
                    |
                    v
              Fanout Exchange
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Queue A   Queue B   Queue C
```

Every bound queue receives a copy of the publication.

Example:

```typescript
await channel.assertExchange(
  "order-events",
  "fanout",
  {
    durable: true,
  },
);

channel.publish(
  "order-events",
  "",
  Buffer.from(
    JSON.stringify({
      eventType: "order.created",
      orderId: "order-1001",
    }),
  ),
);
```

Fanout exchanges are useful for:

* Notifications.
* Event broadcasting.
* Cache invalidation.
* Distributed application events.

# 🗁 Topic Exchange

A topic exchange routes messages using routing-key patterns.

It supports two important wildcard characters:

* `*` matches exactly one word.
* `#` matches zero or more words.

Consider these routing keys:

```text
order.created
order.updated
order.cancelled

payment.completed
payment.failed

user.registered
user.updated
```

A topic exchange can use patterns to route related messages.

Example bindings:

| Binding Key | Matches |
| --- | --- |
| `order.*` | `order.created`, `order.updated` |
| `payment.*` | `payment.completed`, `payment.failed` |
| `*.created` | `order.created`, `user.created` |
| `order.#` | `order.created`, `order.item.added` |
| `#` | All routing keys |

Example:

```typescript
await channel.assertExchange(
  "application-events",
  "topic",
  {
    durable: true,
  },
);

await channel.bindQueue(
  "order-queue",
  "application-events",
  "order.*",
);

await channel.bindQueue(
  "payment-queue",
  "application-events",
  "payment.*",
);
```

Publishing an event:

```typescript
channel.publish(
  "application-events",
  "order.created",
  Buffer.from(
    JSON.stringify({
      orderId: "order-1001",
    }),
  ),
);
```

Topic exchanges are useful for event-driven systems with multiple event categories.

# 🗁 Headers Exchange

A headers exchange routes messages based on message headers instead of routing keys.

It supports matching strategies such as:

* `all`: All configured header values must match.
* `any`: At least one configured header value must match.

Example:

```typescript
await channel.assertExchange(
  "notification-headers",
  "headers",
  {
    durable: true,
  },
);

await channel.bindQueue(
  "priority-queue",
  "notification-headers",
  "",
  {
    "x-match": "all",
    priority: "high",
    category: "notification",
  },
);
```

A matching publication:

```typescript
channel.publish(
  "notification-headers",
  "",
  Buffer.from("Important notification"),
  {
    headers: {
      priority: "high",
      category: "notification",
    },
  },
);
```

Headers exchanges are useful when routing decisions depend on multiple metadata fields.

# 🗁 Default Exchange

RabbitMQ also provides a special default exchange.

Its name is an empty string:

```typescript
""
```

The default exchange is a direct exchange automatically available to producers.

Every declared queue is automatically bound to it using its queue name as the routing key.

Example:

```typescript
channel.sendToQueue(
  "email-queue",
  Buffer.from("Send welcome email"),
);
```

Internally, `sendToQueue` publishes to the default exchange using `email-queue` as the routing key.

# 🗁 Queues

A queue stores messages until they are delivered to consumers or otherwise removed according to queue policies.

Example:

```typescript
await channel.assertQueue("email-queue", {
  durable: true,
});
```

Common queue properties include:

| Property | Purpose |
| --- | --- |
| `durable` | Determines whether the queue definition survives broker restart |
| `exclusive` | Restricts queue access to its declaring connection |
| `autoDelete` | Deletes the queue when its last consumer disappears, subject to queue rules |
| `arguments` | Configures additional queue behavior |

A queue can receive messages from multiple exchanges through bindings.

# 🗁 Durable Queues

A durable queue survives a normal broker restart.

Example:

```typescript
await channel.assertQueue("orders", {
  durable: true,
});
```

However, queue durability alone does not guarantee that every message survives a failure.

For stronger persistence, consider:

* Durable queue configuration.
* Persistent messages.
* Publisher confirms.
* Appropriate queue type.
* Replication and storage configuration.

# 🗁 Persistent Messages

RabbitMQ messages can be published as persistent.

Example:

```typescript
channel.sendToQueue(
  "orders",
  Buffer.from(
    JSON.stringify({
      orderId: "order-1001",
    }),
  ),
  {
    persistent: true,
  },
);
```

Persistent messages are intended to survive broker restarts when used with appropriate durable queue configuration.

Persistent publishing does not replace publisher confirms.

# 🗁 Queue Types

RabbitMQ supports different queue types with different performance and availability characteristics.

**Classic Queues**

Classic queues provide traditional RabbitMQ queue functionality.

They are suitable for many standard messaging workloads.

**Quorum Queues**

Quorum queues are replicated queues designed for higher data safety and availability.

They use a majority-based replication model.

A quorum queue can continue operating when a majority of its members remain available.

Example:

```typescript
await channel.assertQueue("critical-orders", {
  durable: true,
  arguments: {
    "x-queue-type": "quorum",
  },
});
```

**Stream Queues**

RabbitMQ streams provide an append-only log-like structure with retention and replay capabilities.

They are useful for high-throughput event streaming and workloads requiring repeated consumption.

Queue type selection should reflect durability, replication, throughput, and consumption requirements.

# 🗁 Bindings and Routing Keys

A binding connects an exchange to a queue.

Example:

```typescript
await channel.assertExchange(
  "orders",
  "direct",
  {
    durable: true,
  },
);

await channel.assertQueue(
  "order-created",
  {
    durable: true,
  },
);

await channel.bindQueue(
  "order-created",
  "orders",
  "created",
);
```

The routing key determines which queues receive the message through a direct exchange.

A message can be routed to multiple queues if multiple bindings match.

# 🗁 Connections and Channels

RabbitMQ clients communicate with the broker through connections and channels.

**Connection**

A network connection between an application and RabbitMQ.

**Channel**

A lightweight logical communication session operating inside a connection.

Applications generally reuse connections and create channels for separate publishing or consuming workflows.

```text
                 Application
                      |
                      v
                 Connection
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Channel 1   Channel 2   Channel 3
          |           |           |
          v           v           v
       Publisher   Consumer    Publisher
```

Creating a new network connection for every message is inefficient.

Reuse long-lived connections and manage channel lifecycles deliberately.

# 🗁 Installing RabbitMQ

RabbitMQ can be installed locally or run using Docker.

A simple Docker command:

```bash
docker run -d \
  --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  rabbitmq:4-management
```

The management image provides a web-based administration interface.

Common ports:

| Port | Purpose |
| --- | --- |
| `5672` | AMQP client connections |
| `15672` | Management HTTP interface |

The management interface is available at:

```text
http://localhost:15672
```

For a local development instance, the default credentials are commonly:

```text
Username: guest
Password: guest
```

The default guest account is restricted to localhost connections. Configure proper credentials for other environments.

# 🗁 Installing the Node.js Client

For a Node.js and TypeScript application, install `amqplib`:

```bash
npm install amqplib
npm install -D @types/amqplib
```

The package provides an AMQP client for connecting to RabbitMQ.

# 🗁 Connecting to RabbitMQ

Create a reusable connection:

```typescript
import amqp from "amqplib";

const connection = await amqp.connect(
  "amqp://localhost",
);

const channel = await connection.createChannel();
```

For production, use environment variables:

```env
RABBITMQ_URL=amqp://username:password@localhost:5672
```

Then:

```typescript
const connection = await amqp.connect(
  process.env.RABBITMQ_URL!,
);
```

Avoid committing credentials to source control.

# 🗁 Publishing Messages

A basic producer publishes a message to a queue.

```typescript
import amqp from "amqplib";

async function publishOrder() {
  const connection = await amqp.connect(
    process.env.RABBITMQ_URL!,
  );

  const channel = await connection.createChannel();

  const queue = "orders";

  await channel.assertQueue(queue, {
    durable: true,
  });

  const message = {
    orderId: "order-1001",
    customerId: "customer-101",
    total: 250,
  };

  channel.sendToQueue(
    queue,
    Buffer.from(JSON.stringify(message)),
    {
      persistent: true,
      contentType: "application/json",
    },
  );

  await channel.close();
  await connection.close();
}

publishOrder().catch(console.error);
```

For production, use a confirm channel to verify broker acceptance and handle the result of publishing.

# 🗁 Publisher Confirms

Publisher confirms allow a producer to receive confirmation from RabbitMQ that the broker has handled a publication according to its configured guarantees.

This helps detect publication failures that would otherwise be difficult to identify.

A confirm channel:

```typescript
import amqp from "amqplib";

async function publishOrder() {
  const connection = await amqp.connect(
    process.env.RABBITMQ_URL!,
  );

  const channel = await connection.createConfirmChannel();

  await channel.assertQueue("orders", {
    durable: true,
  });

  const message = {
    orderId: "order-1001",
  };

  await new Promise<void>((resolve, reject) => {
    channel.sendToQueue(
      "orders",
      Buffer.from(JSON.stringify(message)),
      {
        persistent: true,
      },
      (error) => {
        if (error) {
          reject(error);
          return;
        }

        resolve();
      },
    );
  });

  await channel.close();
  await connection.close();
}

publishOrder().catch(console.error);
```

Publisher confirms are distinct from consumer acknowledgments.

* Publisher confirms concern the producer-to-broker publication.
* Consumer acknowledgments concern broker-to-consumer processing.

# 🗁 Consuming Messages

A consumer receives messages from a queue.

```typescript
import amqp from "amqplib";

async function startWorker() {
  const connection = await amqp.connect(
    process.env.RABBITMQ_URL!,
  );

  const channel = await connection.createChannel();

  const queue = "orders";

  await channel.assertQueue(queue, {
    durable: true,
  });

  await channel.consume(queue, (message) => {
    if (!message) {
      return;
    }

    const order = JSON.parse(
      message.content.toString(),
    );

    console.log("Received order:", order);

    channel.ack(message);
  });
}

startWorker().catch(console.error);
```

This example acknowledges messages after parsing them.

In production, acknowledge only after the required business operation has completed successfully.

# 🗁 Manual Acknowledgment

RabbitMQ supports manual message acknowledgments.

A consumer can acknowledge, negatively acknowledge, or reject a message.

**ACK**

Indicates successful processing.

```typescript
channel.ack(message);
```

**NACK**

Negatively acknowledges a message.

```typescript
channel.nack(message, false, true);
```

The second argument controls whether multiple messages are acknowledged together.

The third argument controls whether the message is requeued.

**Reject**

Rejects one message.

```typescript
channel.reject(message, false);
```

The second argument controls whether the message is requeued.

Repeatedly requeueing a failing message can create an infinite processing loop.

Use retry limits and dead-letter handling instead.

# 🗁 Automatic Acknowledgment

Automatic acknowledgment can be enabled using `noAck: true`.

```typescript
await channel.consume(
  "orders",
  (message) => {
    if (!message) {
      return;
    }

    console.log(
      message.content.toString(),
    );
  },
  {
    noAck: true,
  },
);
```

With automatic acknowledgment, RabbitMQ considers the message delivered without waiting for explicit application acknowledgment.

This can improve throughput but increases the risk of message loss if the consumer fails before completing its processing.

Manual acknowledgment is generally preferable for business-critical processing.

# 🗁 Prefetch and Consumer Flow Control

Prefetch controls how many unacknowledged messages RabbitMQ can deliver to a consumer under the configured quality-of-service settings.

Example:

```typescript
await channel.prefetch(10);
```

This limits the number of outstanding unacknowledged deliveries for the applicable consumer/channel configuration.

Without appropriate limits, a consumer can receive more work than it can process efficiently.

Prefetch helps control:

* Consumer memory usage.
* Processing concurrency.
* Message distribution.
* Backpressure.
* Unacknowledged message volume.

Choose a value based on processing time, message size, and available resources.

# 🗁 Work Queues

A work queue distributes tasks among multiple workers.

Example:

```text
                 Producer
                    |
                    v
                 Job Queue
                    |
          +---------+---------+
          |                   |
          v                   v
       Worker A            Worker B
```

RabbitMQ distributes messages among competing consumers.

This is useful for:

* Image processing.
* PDF generation.
* Email delivery.
* Report generation.
* Background calculations.

Workers can be scaled independently from the API application.

# 🗁 Dead-Letter Exchanges

A dead-letter exchange receives messages that are dead-lettered by a queue.

Messages can be dead-lettered when:

* They are rejected without requeueing.
* Their expiration time is reached.
* A queue length limit is exceeded.
* Other configured dead-letter conditions apply.

Example queue configuration:

```typescript
await channel.assertExchange(
  "orders-dlx",
  "direct",
  {
    durable: true,
  },
);

await channel.assertQueue(
  "orders-dead",
  {
    durable: true,
  },
);

await channel.bindQueue(
  "orders-dead",
  "orders-dlx",
  "failed",
);

await channel.assertQueue(
  "orders",
  {
    durable: true,
    arguments: {
      "x-dead-letter-exchange": "orders-dlx",
      "x-dead-letter-routing-key": "failed",
    },
  },
);
```

A rejected message without requeueing can be routed to the configured dead-letter exchange.

For production systems, evaluate the dead-lettering guarantees of the selected queue type and RabbitMQ version. Quorum queues support more robust dead-letter strategies through appropriate configuration.

# 🗁 Message TTL

TTL stands for Time to Live.

RabbitMQ can expire messages after a configured period.

Example:

```typescript
await channel.assertQueue("temporary-jobs", {
  durable: true,
  arguments: {
    "x-message-ttl": 60000,
  },
});
```

Messages in this queue have a configured lifetime of 60 seconds.

TTL can be used for:

* Temporary notifications.
* Time-sensitive jobs.
* Expiring messages.
* Delayed processing designs.

Expired messages may be discarded or dead-lettered depending on the queue configuration.

# 🗁 Retry Strategies

Retries are useful when a failure may be temporary.

A common retry workflow:

```text
              Main Queue
                  |
                  v
               Consumer
                  |
          +-------+-------+
          |               |
          v               v
       Success          Failure
          |               |
          v               v
       ACK             Retry Queue
                          |
                          v
                     Main Queue
```

A production retry system should include:

* Maximum retry attempts.
* Retry delays.
* Exponential backoff.
* Jitter.
* Dead-letter routing.
* Failure monitoring.

Avoid immediately requeueing a failing message indefinitely.

# 🗁 Message Ordering

RabbitMQ queues generally provide FIFO-oriented delivery behavior, but the final processing order can change because of:

* Multiple consumers.
* Consumer acknowledgment timing.
* Message redelivery.
* Priority queues.
* Requeue operations.
* Concurrent business processing.

If strict ordering is important, use an appropriate single-consumer or partitioned processing strategy.

Do not assume that multiple concurrent consumers will complete messages in their original queue order.

# 🗁 Reliability and High Availability

RabbitMQ supports several mechanisms for reliable messaging.

**Durable Queues**

Queue definitions survive broker restarts.

**Persistent Messages**

Messages are marked for persistence.

**Publisher Confirms**

Publishers receive confirmation from the broker.

**Manual Acknowledgments**

Consumers acknowledge successfully processed messages.

**Quorum Queues**

Replicate queue data across multiple nodes.

**Dead-Letter Exchanges**

Route failed or expired messages to another destination.

**Connection Recovery**

Applications reconnect after network or broker failures.

These mechanisms work together, but none should be treated as a universal guarantee against every failure.

# 🗁 Graceful Shutdown

Workers should stop accepting new work and allow in-flight processing to complete before shutting down.

A simplified Node.js example:

```typescript
import amqp from "amqplib";

async function startWorker() {
  const connection = await amqp.connect(
    process.env.RABBITMQ_URL!,
  );

  const channel = await connection.createChannel();

  await channel.assertQueue("orders", {
    durable: true,
  });

  await channel.prefetch(5);

  const consumer = await channel.consume(
    "orders",
    async (message) => {
      if (!message) {
        return;
      }

      try {
        const order = JSON.parse(
          message.content.toString(),
        );

        await processOrder(order);

        channel.ack(message);
      } catch (error) {
        console.error(error);

        channel.nack(message, false, false);
      }
    },
    {
      noAck: false,
    },
  );

  async function shutdown() {
    if (consumer) {
      await channel.cancel(consumer.consumerTag);
    }

    await channel.close();
    await connection.close();
  }

  process.once("SIGINT", shutdown);
  process.once("SIGTERM", shutdown);
}

startWorker().catch(console.error);
```

Cancelling the consumer prevents new deliveries.

Closing the channel and connection completes the shutdown sequence. In-flight processing should be tracked explicitly in production so that the worker waits for active tasks before closing the channel.

# 🗁 RabbitMQ Monitoring

Monitoring helps identify problems before they affect application users.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Ready messages | Messages waiting in queues |
| Unacknowledged messages | Messages delivered but not acknowledged |
| Consumer count | Number of active consumers |
| Publish rate | Incoming message rate |
| Delivery rate | Message delivery rate |
| Acknowledgment rate | Successful consumer acknowledgments |
| Redelivery rate | Messages delivered again |
| Queue age | How long messages have been waiting |
| Connection count | Active client connections |
| Channel count | Active AMQP channels |

RabbitMQ provides a management interface and monitoring integrations.

Useful commands:

```bash
rabbitmqctl status
rabbitmqctl list_queues
rabbitmqctl list_exchanges
rabbitmqctl list_bindings
rabbitmqctl list_consumers
```

For production monitoring, use the RabbitMQ Prometheus integration and an observability platform.

# 🗁 RabbitMQ Security

RabbitMQ security should be configured carefully.

Important practices include:

* Use dedicated application users.
* Apply least-privilege permissions.
* Restrict access to virtual hosts.
* Use TLS for encrypted connections.
* Rotate credentials.
* Protect the management interface.
* Restrict network access to broker ports.
* Validate message payloads.
* Avoid storing unnecessary sensitive data in messages.
* Monitor authentication and authorization failures.

Do not expose the RabbitMQ management interface publicly without appropriate access controls.

# 🗁 RabbitMQ Best Practices

* Reuse long-lived connections.
* Use separate channels for independent publishing and consuming workflows.
* Declare queues and exchanges explicitly.
* Use durable queues where persistence is required.
* Publish persistent messages when appropriate.
* Use publisher confirms for important publications.
* Prefer manual acknowledgments for critical processing.
* Configure prefetch to control consumer workload.
* Make consumers idempotent.
* Implement bounded retries.
* Configure dead-letter handling.
* Monitor queue depth and oldest message age.
* Handle connection failures and reconnection.
* Use quorum queues when replicated queue availability is required.
* Avoid unbounded message accumulation.
* Keep messages small and versioned.
* Use TLS and least-privilege permissions.
* Test broker restarts and consumer crashes.

# 🗁 Practical Exercises

**Exercise: Install RabbitMQ**

Run RabbitMQ using Docker.

Open the management interface and explore exchanges, queues, connections, and channels.

**Exercise: Basic Producer and Consumer**

Create a producer that publishes messages to an orders queue.

Create a consumer that processes those messages.

**Exercise: Direct Exchange**

Create an exchange named `notifications`.

Route email and SMS messages into separate queues using routing keys.

**Exercise: Fanout Exchange**

Create an `order-events` fanout exchange.

Bind inventory, notification, and analytics queues.

Verify that each queue receives every publication.

**Exercise: Topic Exchange**

Create a topic exchange for application events.

Use routing keys such as:

```text
order.created
order.updated
payment.completed
payment.failed
```

Experiment with `*` and `#` binding patterns.

**Exercise: Manual Acknowledgment**

Implement manual acknowledgment.

Simulate a consumer failure before acknowledgment and observe message redelivery.

**Exercise: Prefetch**

Run multiple consumers and experiment with different prefetch values.

Compare throughput and unacknowledged message counts.

**Exercise: Dead-Letter Exchange**

Configure a dead-letter exchange.

Reject messages without requeueing and inspect the dead-letter queue.

**Exercise: Publisher Confirms**

Implement a confirm channel and verify successful publication confirmation.

**Exercise: High Availability**

Explore quorum queues and observe how replication affects availability.

# 🗁 Key Takeaways

* RabbitMQ is a message broker used for asynchronous communication.
* Producers publish messages to exchanges.
* Exchanges route messages to queues.
* Consumers receive and process queued messages.
* Bindings connect exchanges to queues.
* Routing keys help determine message destinations.
* Direct exchanges use exact routing-key matching.
* Fanout exchanges broadcast messages to bound queues.
* Topic exchanges support pattern-based routing.
* Headers exchanges route based on message metadata.
* Durable queues and persistent messages provide complementary persistence mechanisms.
* Publisher confirms and consumer acknowledgments protect different stages of message delivery.
* Prefetch controls outstanding unacknowledged deliveries.
* Quorum queues provide replicated queue storage.
* Dead-letter exchanges support failure handling.
* Idempotent consumers are essential for handling duplicate delivery.
* Monitoring and security are critical for production deployments.

# 🗁 Further Reading

* [RabbitMQ Official Documentation](https://www.rabbitmq.com/docs)
* [RabbitMQ — Exchanges](https://www.rabbitmq.com/docs/exchanges)
* [RabbitMQ — Queues](https://www.rabbitmq.com/docs/queues)
* [RabbitMQ — Consumers](https://www.rabbitmq.com/docs/consumers)
* [RabbitMQ — Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
* [RabbitMQ — Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)
* [RabbitMQ — Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
* [RabbitMQ — Management Plugin](https://www.rabbitmq.com/docs/management)
* [RabbitMQ — Prometheus Monitoring](https://www.rabbitmq.com/docs/prometheus)

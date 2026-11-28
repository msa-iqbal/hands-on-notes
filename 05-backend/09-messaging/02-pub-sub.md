# Publish-Subscribe (Pub/Sub)

Publish-Subscribe, commonly called Pub/Sub, is a messaging pattern in which publishers send messages to a communication channel without knowing which consumers will receive them.

Subscribers express interest in specific channels or topics and receive messages published to those channels.

Unlike a traditional point-to-point queue, where competing consumers typically distribute work among themselves, Pub/Sub allows multiple independent subscribers to receive the same publication.

For example, when a customer places an order, several parts of an application may need to react:

* The notification service sends an order confirmation.
* The inventory service updates stock.
* The analytics service records the purchase.
* The shipping service prepares fulfillment.

The order service publishes an event once. Each interested subscriber receives it independently.

```text
                  Order Service
                        |
                        | Publish
                        v
                   Message Broker
                        |
                   Topic: orders
                        |
             +----------+----------+
             |          |          |
             v          v          v
        Inventory   Notification  Analytics
         Service       Service     Service
```

The publisher does not need direct knowledge of these services.

# 🗁 Why Pub/Sub Matters

Pub/Sub helps applications distribute information to multiple independent components.

Important benefits include:

* **Loose Coupling:** Publishers do not need to know subscriber implementations.
* **Multiple Subscribers:** One publication can reach several interested consumers.
* **Scalability:** Subscribers can scale independently.
* **Extensibility:** New subscribers can be introduced without changing the publisher.
* **Asynchronous Processing:** Subscribers can process messages independently.
* **Event-Driven Architecture:** Services can react to business events.
* **Independent Responsibilities:** Each subscriber performs its own business operation.

Common use cases include:

* Order and payment events.
* Real-time notifications.
* Live dashboards.
* Stock market updates.
* IoT device telemetry.
* User activity tracking.
* Microservice communication.
* Cache invalidation.
* Audit logging.
* Distributed system events.

# 🗁 Core Pub/Sub Components

A Pub/Sub system contains several important components.

**Publisher**

A publisher creates and sends messages.

Example: An order service publishes an `order.created` event.

**Subscriber**

A subscriber receives messages from channels or topics to which it has subscribed.

Example: An inventory service subscribes to order events.

**Topic**

A topic is a named communication destination used to organize messages.

Examples:

```text
orders
payments
notifications
user-events
inventory-updates
```

**Channel**

A channel is a communication destination through which messages are distributed.

The terminology depends on the messaging platform. Some systems use channels, while others use topics, subjects, exchanges, or subscriptions.

**Message Broker**

A broker manages message distribution between publishers and subscribers.

**Subscription**

A subscription represents a consumer's interest in receiving messages from a topic or channel.

**Message**

A message contains the information published to subscribers.

# 🗁 How Pub/Sub Works

A typical Pub/Sub workflow follows these steps:

```text
Publisher
    |
    | 1. Create Event
    v
Message Broker
    |
    | 2. Publish to Topic
    v
Topic: order.created
    |
    +--------------------+
    |                    |
    v                    v
Subscriber A         Subscriber B
    |                    |
    v                    v
Process Event         Process Event
    |                    |
    v                    v
Complete Task          Complete Task
```

Each subscriber receives its own delivery according to the broker's subscription and delivery semantics.

The subscribers do not need to communicate directly with one another.

# 🗁 Pub/Sub Example

Consider an e-commerce application.

When a customer places an order, the application publishes this event:

```json
{
  "eventId": "evt-1001",
  "eventType": "order.created",
  "occurredAt": "2026-11-22T08:30:00.000Z",
  "data": {
    "orderId": "order-5001",
    "customerId": "customer-100",
    "total": 150
  }
}
```

Different services subscribe to the `order.created` topic.

**Inventory Service**

```typescript
async function handleOrderCreated(event: OrderCreatedEvent) {
  await inventory.reserveItems(event.data.orderId);
}
```

**Notification Service**

```typescript
async function handleOrderCreated(event: OrderCreatedEvent) {
  await notifications.sendOrderConfirmation(
    event.data.customerId,
    event.data.orderId,
  );
}
```

**Analytics Service**

```typescript
async function handleOrderCreated(event: OrderCreatedEvent) {
  await analytics.recordOrder(event.data);
}
```

Each service reacts independently to the same business event.

The event publisher does not need to know how many subscribers exist.

# 🗁 Pub/Sub vs Point-to-Point Messaging

These patterns solve different communication problems.

| Feature | Point-to-Point | Pub/Sub |
| --- | --- | --- |
| Primary model | Work distribution | Event distribution |
| Consumers | Competing consumers | Independent subscribers |
| Message delivery | Usually one competing consumer processes a message | Each matching subscription can receive a copy |
| Main purpose | Execute a job | Notify multiple components |
| Consumer independence | Consumers share a work queue | Subscribers have independent subscriptions |
| Example | Process an email job | Broadcast `order.created` |

Consider the difference:

**Point-to-Point**

```text
                 Queue
                   |
             +-----+-----+
             |           |
             v           v
         Worker A    Worker B

       One worker processes
       each delivered message.
```

**Publish-Subscribe**

```text
                 Topic
                   |
             +-----+-----+
             |           |
             v           v
         Subscriber A  Subscriber B

       Both subscriptions receive
       the publication.
```

The exact delivery behavior depends on the broker.

# 🗁 Topics and Subscriptions

Topics organize messages into logical categories.

For example:

```text
orders.created
orders.updated
orders.cancelled

payments.completed
payments.failed

users.registered
users.updated
```

A subscriber can subscribe to a specific topic.

Example:

```text
Notification Service:
    orders.created
    payments.completed

Analytics Service:
    orders.created
    orders.cancelled
    payments.completed
    payments.failed

Inventory Service:
    orders.created
    orders.cancelled
```

This allows services to receive only the events they need.

Some brokers also support topic patterns or wildcard subscriptions.

For example, a topic subscription might match:

```text
orders.*
```

The syntax and matching rules differ between messaging systems.

# 🗁 Event-Driven Architecture

Pub/Sub is a foundational communication pattern in Event-Driven Architecture (EDA).

In an event-driven system, services communicate by producing and reacting to events.

An event represents something that has already happened.

Examples:

```text
user.registered
order.created
payment.completed
payment.failed
product.updated
shipment.dispatched
```

A typical architecture looks like this:

```text
                API Gateway
                     |
                     v
                Order Service
                     |
                     v
              Message Broker
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Inventory  Notification  Analytics
       Service      Service     Service
```

Each service owns its own business logic.

This reduces direct dependencies between services and makes it easier to introduce new event consumers.

# 🗁 Event vs Command

Events and commands are related but represent different intentions.

**Event**

An event describes something that has already happened.

Examples:

```text
order.created
payment.completed
user.registered
```

An event is generally a statement of fact.

**Command**

A command requests that something happen.

Examples:

```text
create.order
process.payment
send.notification
```

A command usually has one intended handler responsible for executing the requested operation.

| Feature | Event | Command |
| --- | --- | --- |
| Meaning | Something happened | Please perform an operation |
| Nature | Descriptive | Imperative |
| Typical recipients | Multiple interested consumers | One intended handler |
| Example | `payment.completed` | `process.payment` |
| Result | Communicates a fact | Requests an action |

A useful naming convention is:

* Events: past tense, such as `order.created`.
* Commands: imperative, such as `create.order`.

# 🗁 Fan-Out Messaging

Fan-out means distributing one publication to multiple independent destinations.

Example:

```text
                    Publisher
                        |
                        v
                    Topic: orders
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Queue A        Queue B        Queue C
          |             |             |
          v             v             v
      Inventory     Notification   Analytics
       Workers        Workers       Workers
```

Each destination receives its own copy of the publication.

This is particularly useful when different services need independent delivery, retry, and processing behavior.

For example, an inventory service may be temporarily unavailable while the notification service continues processing order events.

The inventory subscription can retain its pending messages independently if the messaging system provides durable subscription storage.

# 🗁 Durable and Non-Durable Subscriptions

A subscription determines how messages are delivered to a consumer.

**Non-Durable Subscription**

A non-durable subscription generally exists only while the subscriber is active.

Depending on the broker, messages published while the subscriber is disconnected may not be retained for that subscriber.

**Durable Subscription**

A durable subscription allows the messaging system to retain messages for a subscriber while it is disconnected.

When the subscriber reconnects, it can process pending messages according to the broker's retention and delivery rules.

Durable subscriptions are useful for important business events that must not be missed simply because a consumer temporarily goes offline.

The exact configuration and guarantees vary between platforms.

# 🗁 Message Delivery Semantics

Pub/Sub systems can provide different delivery guarantees.

**At-Most-Once Delivery**

A message is delivered zero or one time.

Messages are not redelivered after certain failures, so processing may be lost.

**At-Least-Once Delivery**

A message is delivered one or more times.

Redelivery improves reliability but can create duplicates.

**Exactly-Once Processing**

Some systems provide narrowly defined exactly-once processing capabilities within specific boundaries.

However, this does not automatically guarantee that an external database update, payment request, or email is executed exactly once.

For reliable business operations, use:

* Idempotent consumers.
* Unique event identifiers.
* Database uniqueness constraints.
* Deduplication records.
* Transactional processing where appropriate.

# 🗁 Ordering and Concurrent Subscribers

Pub/Sub does not automatically guarantee that every subscriber processes events in the same order.

Consider:

```text
order.created
order.paid
order.shipped
```

A subscriber may process events concurrently.

If `order.shipped` finishes before `order.paid`, the resulting business state may be incorrect.

Possible solutions include:

* Sequential processing.
* Partitioning events by order ID.
* Maintaining event sequence numbers.
* Using broker-specific ordering guarantees.
* Rejecting events that arrive out of sequence.
* Designing consumers to handle eventual consistency.

Ordering guarantees are usually scoped to a particular topic, partition, subscription, or message group rather than being universal.

# 🗁 Error Handling and Retries

Subscribers may fail while processing messages.

Possible causes include:

* Database outages.
* External API failures.
* Invalid payloads.
* Network interruptions.
* Application bugs.
* Resource exhaustion.

A reliable subscriber should distinguish between temporary and permanent failures.

**Temporary Failure**

Examples:

* Database temporarily unavailable.
* External API timeout.
* Network interruption.

These failures may be retried.

**Permanent Failure**

Examples:

* Invalid message format.
* Unsupported event version.
* Missing required fields.
* Invalid business data.

These messages may need to be rejected or moved to a dead-letter destination.

Retries should generally use:

* Bounded attempts.
* Exponential backoff.
* Jitter.
* Dead-letter handling.
* Monitoring and alerting.

The retry behavior depends on the broker and the application.

# 🗁 Pub/Sub with RabbitMQ

RabbitMQ supports Pub/Sub using exchanges and queues.

A common implementation uses a fanout exchange.

A fanout exchange routes published messages to all queues bound to it.

```text
                  Publisher
                      |
                      v
               Fanout Exchange
                  (orders)
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Queue A     Queue B     Queue C
          |           |           |
          v           v           v
      Inventory  Notification  Analytics
```

Each service has its own queue.

**Install the Client**

```bash
npm install amqplib
npm install -D @types/amqplib
```

**Publisher**

```typescript
import amqp from "amqplib";

async function publishOrderCreated() {
  const connection = await amqp.connect(
    "amqp://localhost",
  );

  const channel = await connection.createChannel();

  const exchange = "orders";

  await channel.assertExchange(exchange, "fanout", {
    durable: true,
  });

  const event = {
    eventId: "evt-1001",
    eventType: "order.created",
    data: {
      orderId: "order-5001",
      customerId: "customer-100",
    },
  };

  channel.publish(
    exchange,
    "",
    Buffer.from(JSON.stringify(event)),
    {
      persistent: true,
      contentType: "application/json",
    },
  );

  await channel.close();
  await connection.close();
}

publishOrderCreated().catch(console.error);
```

This is a basic publishing example. Production publishers should use publisher confirms and handle backpressure.

**Subscriber**

```typescript
import amqp from "amqplib";

async function startInventorySubscriber() {
  const connection = await amqp.connect(
    "amqp://localhost",
  );

  const channel = await connection.createChannel();

  const exchange = "orders";
  const queue = "inventory-orders";

  await channel.assertExchange(exchange, "fanout", {
    durable: true,
  });

  await channel.assertQueue(queue, {
    durable: true,
  });

  await channel.bindQueue(queue, exchange, "");

  await channel.prefetch(5);

  await channel.consume(
    queue,
    async (message) => {
      if (!message) {
        return;
      }

      try {
        const event = JSON.parse(
          message.content.toString(),
        );

        if (event.eventType === "order.created") {
          await reserveInventory(event.data.orderId);
        }

        channel.ack(message);
      } catch (error) {
        console.error("Event processing failed:", error);

        channel.nack(message, false, false);
      }
    },
    {
      noAck: false,
    },
  );
}

startInventorySubscriber().catch(console.error);
```

Create separate queues for notification and analytics services.

Each queue receives a copy of messages published to the fanout exchange.

**Important RabbitMQ Concepts**

* Exchange: Routes messages to queues.
* Fanout exchange: Broadcasts messages to all bound queues.
* Direct exchange: Routes messages using exact routing keys.
* Topic exchange: Routes messages using topic patterns.
* Queue: Stores messages for consumers.
* Binding: Connects an exchange to a queue.

A RabbitMQ exchange does not generally act as a message store. Messages routed to durable queues can be retained according to queue and message durability configuration.

# 🗁 Pub/Sub with Redis

Redis Pub/Sub provides a lightweight channel-based messaging mechanism.

Publishers send messages to channels.

Subscribers listen to those channels.

**Subscriber**

```typescript
import { createClient } from "redis";

const subscriber = createClient();

await subscriber.connect();

await subscriber.subscribe(
  "orders",
  (message) => {
    console.log("Received:", message);
  },
);
```

**Publisher**

```typescript
import { createClient } from "redis";

const publisher = createClient();

await publisher.connect();

await publisher.publish(
  "orders",
  JSON.stringify({
    eventType: "order.created",
    orderId: "order-5001",
  }),
);
```

Redis Pub/Sub is useful for lightweight real-time communication.

However, Redis Pub/Sub does not retain messages for disconnected subscribers.

If a subscriber is offline when a message is published, it generally misses that publication.

For persistent message processing, consider Redis Streams or another durable messaging system.

# 🗁 Pub/Sub with Apache Kafka

Apache Kafka supports event distribution through topics and consumer groups.

Producers publish records to Kafka topics.

Consumers subscribe to topics and process records.

```text
                 Producer
                     |
                     v
               Kafka Topic
                     |
          +----------+----------+
          |                     |
          v                     v
     Consumer Group A      Consumer Group B
          |                     |
          v                     v
      Inventory             Analytics
```

Different consumer groups can independently consume the same topic.

Within one consumer group, partitions are assigned among its consumers.

This makes Kafka useful for:

* High-throughput event streaming.
* Event-driven microservices.
* Activity tracking.
* Data pipelines.
* Stream processing.
* Event replay.

Kafka is not simply a traditional in-memory queue. It stores records in an append-only log and manages consumer progress through offsets.

# 🗁 Redis Pub/Sub vs Redis Streams vs RabbitMQ vs Kafka

| Feature | Redis Pub/Sub | Redis Streams | RabbitMQ | Kafka |
| --- | --- | --- | --- | --- |
| Primary model | Channel-based messaging | Persistent streams | Message broker | Distributed event log |
| Message retention | No | Yes, configurable | Queue-based | Configurable |
| Offline consumers | Miss publications | Can process retained entries | Can process queued messages | Can read retained records |
| Consumer groups | No traditional groups | Yes | Competing consumers | Yes |
| Message replay | No | Possible while entries remain | Not generally a built-in replay model | Yes, within retention |
| Typical use | Live notifications | Lightweight event processing | Background jobs and routing | Event streaming and data pipelines |

Choose based on the delivery, retention, throughput, replay, and operational requirements of the application.

# 🗁 Common Pub/Sub Use Cases

**Real-Time Notifications**

```text
User Service
     |
     v
user.registered
     |
     +----------+
     |          |
     v          v
  Email       SMS
 Service    Service
```

**Cache Invalidation**

```text
Product Service
      |
      v
 product.updated
      |
      +-----------+
      |           |
      v           v
  Cache A      Cache B
```

Multiple application instances receive an event and invalidate their local caches.

**IoT Messaging**

```text
Temperature Sensor
        |
        v
   temperature
        |
   +----+----+
   |         |
   v         v
 Dashboard  Analytics
```

**Microservice Communication**

```text
Payment Service
       |
       v
payment.completed
       |
  +----+----+
  |         |
  v         v
Order     Notification
Service      Service
```

# 🗁 Best Practices

* Use clear and consistent topic naming conventions.
* Publish events that describe completed business facts.
* Keep event payloads focused and versioned.
* Avoid exposing internal database models directly.
* Include unique event identifiers.
* Use durable subscriptions when missed messages are unacceptable.
* Design subscribers to handle duplicate delivery.
* Keep subscribers independent.
* Apply bounded retries and dead-letter handling.
* Monitor delivery failures and subscriber lag.
* Use correlation IDs and distributed tracing.
* Validate all incoming messages.
* Avoid placing sensitive information in event payloads unnecessarily.
* Define event ownership and schema compatibility rules.
* Avoid creating excessive numbers of topics without a clear purpose.
* Use appropriate partitioning when ordering and scalability matter.
* Choose messaging technology based on actual requirements rather than popularity.

# 🗁 Practical Exercises

**Exercise: Basic Pub/Sub**

Create a publisher that sends messages to a topic.

Create two independent subscribers that receive the same publication.

**Exercise: E-Commerce Events**

Create an `order.created` event.

Implement three subscribers:

* Inventory service.
* Notification service.
* Analytics service.

Verify that each subscriber processes the event independently.

**Exercise: RabbitMQ Fanout**

Create a fanout exchange and three queues.

Bind all queues to the exchange and publish several messages.

Verify that each queue receives a copy.

**Exercise: Redis Pub/Sub**

Create one Redis subscriber and one publisher.

Publish messages and observe real-time delivery.

Disconnect the subscriber and verify that it misses messages published while disconnected.

**Exercise: Redis Streams Comparison**

Implement the same communication workflow using Redis Streams.

Compare its message retention and consumer recovery behavior with Redis Pub/Sub.

**Exercise: Event Versioning**

Create two versions of an `order.created` event.

Update a subscriber to handle both versions without breaking existing messages.

**Exercise: Duplicate Event Handling**

Publish the same event multiple times.

Implement idempotent processing using a unique event ID and a database uniqueness constraint.

# 🗁 Key Takeaways

* Pub/Sub is a messaging pattern for distributing publications to multiple independent subscribers.
* Publishers do not need to know who receives their messages.
* Topics and channels organize messages by category.
* Independent subscriptions allow services to process the same event separately.
* Fan-out messaging distributes a publication to multiple destinations.
* Pub/Sub is a foundational pattern in Event-Driven Architecture.
* Events describe things that happened, while commands request actions.
* Delivery guarantees, persistence, and ordering depend on the messaging platform.
* Redis Pub/Sub provides lightweight real-time messaging but does not retain messages for disconnected subscribers.
* Redis Streams provides persistent stream entries and consumer groups.
* RabbitMQ supports Pub/Sub through exchanges and queues.
* Kafka supports distributed event streaming through topics, partitions, and consumer groups.
* Reliable subscribers should handle duplicates, retries, failures, and event versioning.

# 🗁 Further Reading

* [RabbitMQ Documentation — Exchanges](https://www.rabbitmq.com/docs/exchanges)
* [RabbitMQ Documentation — Publishers](https://www.rabbitmq.com/docs/publishers)
* [Redis Documentation — Pub/Sub](https://redis.io/docs/latest/develop/pubsub/)
* [Redis Documentation — Streams](https://redis.io/docs/latest/develop/data-types/streams/)
* [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
* [Microsoft — Event-Driven Architecture Style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
* [AWS — Publish-Subscribe Messaging](https://aws.amazon.com/what-is/pub-sub-messaging/)

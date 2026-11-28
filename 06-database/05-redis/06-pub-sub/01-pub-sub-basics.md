# Redis Pub/Sub Basics

Redis Pub/Sub (Publish/Subscribe) is a messaging mechanism that allows applications to exchange messages through channels without requiring publishers to know who receives those messages.

In the Pub/Sub model:

* **Publisher:** Sends messages to a channel.
* **Subscriber:** Listens to one or more channels.
* **Channel:** A named communication destination.
* **Message:** The data published to a channel.

Redis acts as the message broker between publishers and subscribers.

A publisher sends a message to a channel, and Redis delivers that message to subscribers currently listening to that channel.

Common use cases include:

* Real-time notifications
* Live dashboards
* Chat applications
* Application event notifications
* Cache invalidation signals
* Live monitoring updates
* Multiplayer application updates
* Real-time user interface updates

# 🗁 Understanding the Publish/Subscribe Model

Traditional request-response communication involves a client sending a request and receiving a response.

Pub/Sub follows a different communication model.

Publishers send messages without directly addressing individual subscribers.

```text
                 Publisher
                     |
                     | PUBLISH
                     v
                Redis Server
                     |
                Channel: news
                     |
           +---------+---------+
           |         |         |
           v         v         v
       Subscriber Subscriber Subscriber
           A         B         C
```

Every subscriber currently subscribed to the channel receives the published message.

The publisher does not need to know:

* How many subscribers exist.
* Which applications receive the message.
* Where subscribers are running.
* How subscribers process the message.

This separation makes Pub/Sub useful for loosely coupled application communication.

# 🗁 Understanding Redis Channels

A channel is a named destination for published messages.

Redis does not require channels to be created in advance.

A channel becomes relevant when clients subscribe to it or publish messages to it.

Example channel names:

```text
notifications
orders
chat:general
chat:room:1001
user:1001:notifications
system:events
cache:invalidation
```

Channel naming is an application-level convention.

Choose names that communicate the purpose and scope of the messages.

### 🖆 Channel-Based Communication

Consider an application with a notification channel.

```text
notifications
```

Three applications subscribe to it:

* Web application
* Mobile application
* Notification service

A publisher sends:

```redis
PUBLISH notifications "New order received"
```

Redis delivers the message to currently subscribed clients.

The publisher does not need separate connections to each application.

# 🗁 Publisher and Subscriber Roles

### 🖆 Publisher

A publisher sends messages to a channel using the `PUBLISH` command.

Example:

```redis
PUBLISH notifications "Welcome to our application"
```

A publisher can publish messages without subscribing to the channel.

The publisher does not receive the messages delivered to subscribers unless it independently subscribes.

### 🖆 Subscriber

A subscriber listens to channels using the `SUBSCRIBE` command.

Example:

```redis
SUBSCRIBE notifications
```

After subscribing, Redis delivers messages published to that channel.

A subscriber can listen to multiple channels through one subscription command:

```redis
SUBSCRIBE notifications orders system:events
```

### 🖆 Redis as the Message Broker

Redis receives published messages and forwards them to matching active subscribers.

Its responsibilities include:

* Managing channel subscriptions.
* Tracking active subscribers.
* Receiving published messages.
* Delivering messages to matching subscribers.
* Supporting channel-pattern subscriptions.

Redis Pub/Sub does not provide a persistent message queue or a durable delivery history.

# 🗁 Redis Pub/Sub Communication Flow

Consider an e-commerce application.

When an order is created, the order service publishes an event.

```redis
PUBLISH orders "Order #1001 created"
```

Other services subscribe to the `orders` channel.

```redis
SUBSCRIBE orders
```

Redis forwards the message to the currently subscribed clients.

```text
              Order Service
                    |
                    | Publish
                    v
              Redis Server
                    |
               orders channel
                    |
           +--------+--------+
           |        |        |
           v        v        v
        Inventory  Admin  Notification
         Service  Dashboard  Service
```

Each subscriber can independently process the received message.

This reduces direct dependencies between application services.

# 🗁 Redis Pub/Sub Characteristics

### 🖆 Real-Time Message Delivery

Redis delivers messages to active subscribers as they are published.

Messages are generally delivered immediately, subject to network and server processing.

### 🖆 One-to-Many Communication

A single publication can reach multiple subscribers.

```text
Publisher
    |
    v
Redis Channel
    |
    +------> Subscriber A
    |
    +------> Subscriber B
    |
    +------> Subscriber C
```

### 🖆 Loose Coupling

Publishers do not need to know subscriber identities or implementation details.

Subscribers can be added or removed independently.

### 🖆 No Message Persistence

Redis Pub/Sub messages are not stored for later delivery.

If a subscriber is disconnected when a message is published, it does not receive that message when it reconnects.

### 🖆 At-Most-Once Delivery

Redis Pub/Sub provides at-most-once delivery semantics.

A message is delivered to a matching active subscriber at most once.

If delivery fails because of a disconnection or other problem, Redis does not automatically redeliver that message.

### 🖆 No Consumer Acknowledgments

Pub/Sub does not provide message acknowledgments.

Redis does not wait for subscribers to confirm that they successfully processed a message.

### 🖆 No Consumer Groups

Traditional Pub/Sub delivers a published message to every matching subscriber.

It does not distribute one message among a group of workers as a shared consumer workload.

Redis Streams provide consumer groups for that type of processing.

# 🗁 Redis Pub/Sub vs Request-Response

| Feature | Request-Response | Pub/Sub |
| --- | --- | --- |
| Communication | Direct interaction | Channel-based |
| Initiator | Client sends request | Publisher sends message |
| Receiver | Specific responding service | Matching subscribers |
| Coupling | Usually stronger | Looser |
| Response | Requester expects response | No automatic response |
| Main purpose | Retrieve or modify information | Broadcast notifications and events |
| Typical example | HTTP API request | Real-time notification |

Pub/Sub is not a replacement for request-response communication.

Use each model according to the application's communication requirements.

# 🗁 Redis Pub/Sub vs Redis Streams

Redis provides another messaging mechanism called Redis Streams.

Both Pub/Sub and Streams support message-oriented communication, but their delivery and storage models are different.

| Feature | Pub/Sub | Streams |
| --- | --- | --- |
| Message storage | No | Yes |
| Message history | No | Yes |
| Offline consumers | Miss messages | Can read retained messages |
| Delivery model | At-most-once | Supports pending and acknowledgment workflows |
| Consumer groups | No | Yes |
| Message acknowledgment | No | Yes, with consumer groups |
| Replay | No | Yes, while entries are retained |
| Main purpose | Live message broadcasting | Persistent event and message processing |

Choose Pub/Sub for transient real-time notifications.

Choose Streams when messages must be retained and processed reliably.

# 🗁 Redis Pub/Sub and Keyspace Notifications

Redis Pub/Sub can also be used by Redis itself through keyspace notifications.

Keyspace notifications publish events when Redis keys or their values change.

For example, an application can subscribe to events related to key expiration.

```redis
CONFIG SET notify-keyspace-events Ex
```

Subscribe to expired-key events in database zero:

```redis
PSUBSCRIBE __keyevent@0__:expired
```

When a key expires, Redis can publish an expiration notification.

Keyspace notifications use Pub/Sub internally and inherit its delivery limitations.

They are not a durable audit log. Subscribers can miss notifications while disconnected.

# 🗁 Redis Pub/Sub Architecture

A common architecture uses Redis as a central messaging broker.

```text
                 Applications
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Service A   Service B   Service C
          |           |           |
          +-----------+-----------+
                      |
                      v
                 Redis Server
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Channel  Channel  Channel
          orders   events   alerts
```

Applications can publish and subscribe to channels according to their responsibilities.

For example:

* Order service publishes order events.
* Notification service subscribes to order events.
* Admin dashboard subscribes to system events.
* Monitoring service subscribes to alert notifications.

This architecture reduces direct service-to-service dependencies.

# 🗁 Pub/Sub Limitations

Redis Pub/Sub is intentionally lightweight, but its limitations matter when designing applications.

### 🖆 Messages Can Be Lost

Messages published while a subscriber is disconnected are not retained for that subscriber.

### 🖆 No Processing Guarantees

Redis does not know whether a subscriber successfully processed a message.

### 🖆 No Automatic Retry

Failed message processing does not trigger automatic redelivery.

### 🖆 No Built-In Message Ordering Across Independent Workflows

Messages published through a channel are delivered in publication order under normal operation, but this does not guarantee that application processing finishes in the same order.

Multiple subscribers can process messages concurrently.

### 🖆 Subscriber Resource Consumption

Every matching subscriber receives its own message delivery.

Large numbers of subscribers or large message payloads can increase network and server resource consumption.

### 🖆 No Durable Backlog

A new subscriber cannot request historical Pub/Sub messages.

If historical processing or recovery is required, use a persistent messaging mechanism such as Redis Streams.

# 🗁 When to Use Redis Pub/Sub

Pub/Sub is appropriate when messages are temporary and immediate delivery to currently connected subscribers is sufficient.

Good use cases:

* Live chat message broadcasting.
* Real-time dashboard updates.
* Notification signals.
* Application status broadcasts.
* Cache invalidation messages.
* WebSocket event distribution.
* Temporary system alerts.

Avoid using Pub/Sub as the only communication mechanism when:

* Every message must eventually be processed.
* Offline consumers must receive missed messages.
* Messages need durable storage.
* Consumers require acknowledgments.
* Failed processing must be retried.
* Messages need to be replayed.

# 🗁 Practical Example: Notification System

Consider an application with a notification service and multiple connected clients.

The notification service publishes:

```redis
PUBLISH user:1001:notifications "Your order has shipped"
```

A connected client subscribes:

```redis
SUBSCRIBE user:1001:notifications
```

Redis forwards the notification to that client.

```text
             Notification Service
                      |
                      v
                 Redis Server
                      |
              user:1001:notifications
                      |
                +-----+-----+
                |           |
                v           v
             Browser      Mobile
              Client      Client
```

If both clients are subscribed when the notification is published, both receive it.

If a client is disconnected, it misses the notification.

For applications that must retain notifications until users read them, store notification records in a durable database and use Pub/Sub only to signal that new data is available.

# 🗁 Hands-on Practice

### 🖆 Exercise: Understand Pub/Sub

Answer these questions:

* What is a publisher?
* What is a subscriber?
* What is a channel?
* Why does Redis not require channels to be created beforehand?
* What happens when a subscriber disconnects?
* Does Pub/Sub store published messages?
* What does at-most-once delivery mean?
* How does Pub/Sub differ from Redis Streams?

### 🖆 Exercise: Design Channel Names

Design channel names for:

* Global notifications.
* Order updates.
* User-specific notifications.
* Live chat rooms.
* System alerts.
* Cache invalidation.

Example:

```text
notifications:global
orders:updates
users:1001:notifications
chat:rooms:general
system:alerts
cache:invalidation
```

### 🖆 Exercise: Design a Messaging Architecture

Design a small application with:

* An order service.
* A notification service.
* An admin dashboard.
* A Redis instance.

Decide:

* Which channels should exist?
* Which services publish messages?
* Which services subscribe?
* Which events are temporary?
* Which messages require durable storage?

# 🗁 Knowledge Check

* What is Redis Pub/Sub?
* What is the role of a Redis channel?
* Can multiple subscribers listen to the same channel?
* Does a publisher need to know its subscribers?
* Does Redis retain messages for disconnected subscribers?
* What is at-most-once delivery?
* Does Pub/Sub support acknowledgments?
* Does Pub/Sub support consumer groups?
* When should Redis Streams be used instead?
* How can Pub/Sub reduce coupling between application services?
* Why should durable notifications be stored separately?

# 🗁 Key Takeaways

* Redis Pub/Sub is a channel-based messaging mechanism.
* Publishers send messages without knowing subscriber identities.
* Subscribers receive messages from channels they currently follow.
* Redis forwards messages to matching active subscribers.
* Pub/Sub provides at-most-once delivery.
* Messages are not persisted or replayed.
* Disconnected subscribers miss messages.
* Pub/Sub does not provide acknowledgments or consumer groups.
* It is useful for real-time notifications and event broadcasting.
* Redis Streams are more appropriate when message persistence and consumer-group processing are required.

# 🗁 Further Reading

* [Redis Pub/Sub Documentation](https://redis.io/docs/latest/develop/pubsub/)
* [Redis PUBLISH Command](https://redis.io/docs/latest/commands/publish/)
* [Redis SUBSCRIBE Command](https://redis.io/docs/latest/commands/subscribe/)
* [Redis PSUBSCRIBE Command](https://redis.io/docs/latest/commands/psubscribe/)
* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)

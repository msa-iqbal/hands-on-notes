# Redis Publish and Subscribe Commands

Redis Pub/Sub provides commands for publishing messages to channels and subscribing to those channels.

The core commands are:

* `PUBLISH` — Sends a message to a channel.
* `SUBSCRIBE` — Subscribes to one or more channels.
* `UNSUBSCRIBE` — Removes channel subscriptions.
* `PUBSUB` — Inspects Pub/Sub activity and channel information.

Redis also provides pattern-based commands such as `PSUBSCRIBE` and `PUNSUBSCRIBE`, which are covered in the pattern subscriptions document.

This document focuses on the practical use of publishing and subscribing to Redis channels.

# 🗁 Understanding the PUBLISH Command

The `PUBLISH` command sends a message to a specified channel.

Syntax:

```redis
PUBLISH channel message
```

Arguments:

| Argument | Description |
| --- | --- |
| `channel` | Destination channel name |
| `message` | Message payload |

Example:

```redis
PUBLISH notifications "New notification received"
```

Redis sends the message to every currently subscribed client listening to `notifications`.

### 🖆 Understanding the Return Value

`PUBLISH` returns the number of clients that received the message.

Example:

```redis
PUBLISH notifications "Hello"
```

Possible response:

```text
(integer) 3
```

This means Redis delivered the publication to three matching subscribers.

Important details:

* The return value is not the number of messages processed successfully by applications.
* It does not confirm that subscribers completed their work.
* It does not indicate whether subscribers stored the message.
* A return value of `0` means no matching subscribers received the publication.

### 🖆 Publishing Multiple Messages

You can publish messages repeatedly to the same channel.

```redis
PUBLISH notifications "Welcome"
PUBLISH notifications "Your profile was updated"
PUBLISH notifications "Your order has shipped"
```

Each command represents a separate publication.

Redis does not combine these messages into a persistent queue.

# 🗁 Understanding the SUBSCRIBE Command

The `SUBSCRIBE` command subscribes the current client to one or more channels.

Syntax:

```redis
SUBSCRIBE channel [channel ...]
```

Example:

```redis
SUBSCRIBE notifications
```

After executing the command, the client enters subscription mode and waits for messages.

When a publisher sends a message:

```redis
PUBLISH notifications "Welcome to Redis Pub/Sub"
```

The subscriber receives a message resembling:

```text
1) "message"
2) "notifications"
3) "Welcome to Redis Pub/Sub"
```

The response contains:

* Message type: `message`
* Channel name: `notifications`
* Published payload: `Welcome to Redis Pub/Sub`

The client continues listening until it unsubscribes or disconnects.

### 🖆 Subscribe to Multiple Channels

A single client can subscribe to multiple channels.

```redis
SUBSCRIBE notifications orders system:events
```

The subscriber receives messages from all three channels.

Example publications:

```redis
PUBLISH notifications "New notification"
PUBLISH orders "Order created"
PUBLISH system:events "Service restarted"
```

Each publication is delivered to the same subscriber because it listens to all three channels.

### 🖆 Subscription Acknowledgment

When a client subscribes, Redis sends a subscription acknowledgment.

Example:

```redis
SUBSCRIBE notifications
```

The response resembles:

```text
1) "subscribe"
2) "notifications"
3) (integer) 1
```

The elements represent:

* Subscription event.
* Channel name.
* Number of active channel and pattern subscriptions for the client.

The acknowledgment confirms that the subscription was established.

# 🗁 Understanding the UNSUBSCRIBE Command

The `UNSUBSCRIBE` command removes subscriptions from one or more channels.

Syntax:

```redis
UNSUBSCRIBE [channel ...]
```

Remove one subscription:

```redis
UNSUBSCRIBE notifications
```

Remove multiple subscriptions:

```redis
UNSUBSCRIBE notifications orders
```

Remove all channel subscriptions:

```redis
UNSUBSCRIBE
```

When a client unsubscribes, Redis sends an acknowledgment.

Example:

```text
1) "unsubscribe"
2) "notifications"
3) (integer) 0
```

The final number represents the client's remaining channel and pattern subscriptions.

After unsubscribing, the client no longer receives publications through the removed channel subscription.

# 🗁 Understanding the PUBSUB Command

The `PUBSUB` command provides information about Redis Pub/Sub activity.

It supports several subcommands:

* `PUBSUB CHANNELS`
* `PUBSUB NUMSUB`
* `PUBSUB NUMPAT`

These commands help inspect channels and subscriber counts.

### 🖆 PUBSUB CHANNELS

Lists active channels with at least one subscriber.

Syntax:

```redis
PUBSUB CHANNELS [pattern]
```

Example:

```redis
PUBSUB CHANNELS
```

Possible response:

```text
1) "notifications"
2) "orders"
3) "system:events"
```

Filter channel names using a glob-style pattern:

```redis
PUBSUB CHANNELS orders:*
```

This could return:

```text
1) "orders:created"
2) "orders:updated"
```

Important: This command lists channels with active subscribers, not every channel ever used.

A channel does not need to be created explicitly.

### 🖆 PUBSUB NUMSUB

Returns the number of direct subscribers for one or more specified channels.

Syntax:

```redis
PUBSUB NUMSUB [channel ...]
```

Example:

```redis
PUBSUB NUMSUB notifications orders
```

Possible response:

```text
1) "notifications"
2) (integer) 3
3) "orders"
4) (integer) 2
```

Interpretation:

* `notifications` has three direct subscribers.
* `orders` has two direct subscribers.

Pattern subscriptions are not included in these counts.

### 🖆 PUBSUB NUMPAT

Returns the number of unique patterns currently subscribed to by clients.

Syntax:

```redis
PUBSUB NUMPAT
```

Example:

```redis
PUBSUB NUMPAT
```

Possible response:

```text
(integer) 4
```

This means four unique subscription patterns are currently registered.

It does not mean that four clients are subscribed to patterns. Multiple clients can subscribe to the same pattern.

# 🗁 Practical Lab: Publish and Subscribe

This lab demonstrates Redis Pub/Sub using two Redis CLI terminals.

### 🖆 Start Redis

Start a Redis server:

```bash
redis-server
```

If Redis is already running, use the existing instance.

### 🖆 Open the Subscriber Terminal

Open a second terminal and connect:

```bash
redis-cli
```

Subscribe to the `notifications` channel:

```redis
SUBSCRIBE notifications
```

The client now waits for messages.

### 🖆 Open the Publisher Terminal

Open another terminal:

```bash
redis-cli
```

Publish a message:

```redis
PUBLISH notifications "Hello from Redis"
```

Example publisher response:

```text
(integer) 1
```

The subscriber terminal receives:

```text
1) "message"
2) "notifications"
3) "Hello from Redis"
```

### 🖆 Publish More Messages

Run these commands in the publisher terminal:

```redis
PUBLISH notifications "First message"
PUBLISH notifications "Second message"
PUBLISH notifications "Third message"
```

The subscriber receives each publication.

### 🖆 Subscribe to Multiple Channels

In the subscriber terminal, subscribe to multiple channels:

```redis
SUBSCRIBE notifications orders alerts
```

Publish to each channel:

```redis
PUBLISH notifications "New notification"
PUBLISH orders "Order #1001 created"
PUBLISH alerts "CPU usage is high"
```

The subscriber receives messages from all subscribed channels.

### 🖆 Unsubscribe from a Channel

Remove the `orders` subscription:

```redis
UNSUBSCRIBE orders
```

Publish another message:

```redis
PUBLISH orders "Order #1002 created"
```

The subscriber no longer receives this publication through the removed subscription.

### 🖆 Inspect Active Channels

Run:

```redis
PUBSUB CHANNELS
```

Inspect subscriber counts:

```redis
PUBSUB NUMSUB notifications orders alerts
```

Inspect pattern subscription count:

```redis
PUBSUB NUMPAT
```

# 🗁 Using Redis Pub/Sub with Node.js

The official Node.js Redis client is `redis`.

Install it:

```bash
npm install redis
```

A practical application usually maintains separate Redis connections for publishing and subscribing.

A subscribed Redis connection is dedicated to subscription-related communication. Keeping publishing and subscribing connections separate makes application behavior easier to manage.

### 🖆 Create the Publisher

Create `publisher.js`:

```javascript
import { createClient } from "redis";

const publisher = createClient({
  url: "redis://localhost:6379",
});

publisher.on("error", (error) => {
  console.error("Redis publisher error:", error);
});

async function main() {
  await publisher.connect();

  const message = {
    type: "order.created",
    orderId: 1001,
    customerId: 501,
  };

  const subscriberCount = await publisher.publish(
    "orders",
    JSON.stringify(message),
  );

  console.log("Message published.");
  console.log("Subscriber count:", subscriberCount);

  await publisher.close();
}

main().catch(console.error);
```

The publisher sends a JSON-encoded message to the `orders` channel.

Redis Pub/Sub transports message payloads as strings or binary data. JSON is an application-level serialization choice.

### 🖆 Create the Subscriber

Create `subscriber.js`:

```javascript
import { createClient } from "redis";

const subscriber = createClient({
  url: "redis://localhost:6379",
});

subscriber.on("error", (error) => {
  console.error("Redis subscriber error:", error);
});

async function main() {
  await subscriber.connect();

  await subscriber.subscribe("orders", (message) => {
    try {
      const event = JSON.parse(message);

      console.log("Received event:", event);
      console.log("Event type:", event.type);
      console.log("Order ID:", event.orderId);
    } catch (error) {
      console.error("Invalid message:", error);
    }
  });

  console.log("Subscribed to orders.");
}

main().catch(console.error);
```

The subscriber receives messages and parses the JSON payload.

Run the subscriber first:

```bash
node subscriber.js
```

Then run the publisher:

```bash
node publisher.js
```

Expected subscriber output:

```text
Subscribed to orders.
Received event: {
  type: 'order.created',
  orderId: 1001,
  customerId: 501
}
Event type: order.created
Order ID: 1001
```

The publisher's subscriber count should reflect the number of matching active subscribers at publication time.

### 🖆 Important Node.js Client Considerations

* Use separate connections for publisher and subscriber responsibilities.
* Register Redis error handlers.
* Parse message payloads according to an agreed schema.
* Validate incoming messages before processing.
* Handle application-level processing failures.
* Close connections during graceful shutdown.
* Remember that a disconnected subscriber misses messages published during its absence.

# 🗁 Message Payload Design

Redis Pub/Sub accepts message payloads, but it does not enforce a message schema.

A useful application convention is to publish structured JSON events.

Example:

```json
{
  "eventId": "evt_10001",
  "type": "order.created",
  "timestamp": "2026-11-24T09:00:00Z",
  "data": {
    "orderId": 1001,
    "customerId": 501,
    "total": 250.75
  }
}
```

A well-designed event payload can include:

| Field | Purpose |
| --- | --- |
| `eventId` | Identifies the event |
| `type` | Describes the event |
| `timestamp` | Records publication or event time |
| `data` | Contains event-specific information |

These fields are application conventions, not Redis requirements.

Avoid publishing unnecessary sensitive information. Subscribers should receive only the data they need.

# 🗁 Operational Considerations

### 🖆 Subscriber Counts Are Not Processing Guarantees

A publication returning `2` indicates two matching subscriber deliveries.

It does not prove that both applications successfully processed the event.

### 🖆 Channel Inspection Is Not a Message History

`PUBSUB CHANNELS` reports currently active subscribed channels.

It cannot retrieve previous messages.

### 🖆 Pattern Subscribers Affect Publication Counts

The `PUBLISH` return value accounts for matching direct and pattern subscriptions. A client subscribed both directly and through a matching pattern can receive multiple matching deliveries.

### 🖆 Redis Cluster Considerations

In Redis Cluster, Pub/Sub messages are propagated across cluster nodes so subscribers connected to different nodes can receive matching publications.

This differs from sharded data access: Pub/Sub is not restricted to a single hash slot.

### 🖆 Authentication and Access Control

Redis ACLs can control access to Pub/Sub commands and channel patterns.

For example, an ACL can restrict a user to permitted channels rather than allowing unrestricted publication or subscription.

Use appropriate Redis authentication and channel permissions when multiple applications share an instance.

# 🗁 Common Mistakes

### 🖆 Expecting Messages Before Subscription

A subscriber only receives messages published while its subscription is active.

**Solution:** Establish subscriptions before publishing messages that subscribers must receive.

### 🖆 Using One Connection for Everything

Subscription mode changes how a Redis client connection is used.

**Solution:** Use dedicated publisher and subscriber connections in application architectures.

### 🖆 Assuming the Return Value Means Processing Succeeded

The `PUBLISH` return value counts matching deliveries, not completed application work.

**Solution:** Use application-level acknowledgments or Redis Streams when processing guarantees are required.

### 🖆 Expecting Historical Messages

Pub/Sub does not retain messages.

**Solution:** Persist important events in a database or use Redis Streams.

### 🖆 Publishing Unstructured Payloads

Inconsistent message formats make subscribers difficult to maintain.

**Solution:** Define a shared event schema and validate incoming payloads.

# 🗁 Hands-on Practice

### 🖆 Command Practice

Execute the following commands and observe their results:

```redis
SUBSCRIBE news updates alerts

PUBLISH news "Technology news published"

PUBLISH updates "Application updated"

PUBSUB CHANNELS

PUBSUB NUMSUB news updates alerts

PUBSUB NUMPAT

UNSUBSCRIBE updates

PUBLISH updates "This message should not reach that subscription"

UNSUBSCRIBE
```

### 🖆 Node.js Practice

Extend the publisher and subscriber examples:

* Subscribe to multiple channels.
* Publish different event types.
* Parse JSON payloads.
* Add message validation.
* Handle malformed JSON.
* Log the publication subscriber count.
* Implement graceful connection shutdown.

### 🖆 Architecture Practice

Design an order notification workflow:

* The order service publishes `order.created`.
* The notification service subscribes to order events.
* The admin dashboard subscribes to order events.
* The analytics service receives relevant events.

Determine how your architecture should handle missed messages and which events require durable storage.

# 🗁 Knowledge Check

* What is the syntax of `PUBLISH`?
* What does the `PUBLISH` return value represent?
* How do you subscribe to multiple channels?
* What response does Redis send after a subscription?
* How do you unsubscribe from one channel?
* How do you remove all channel subscriptions?
* What does `PUBSUB CHANNELS` return?
* What is the difference between `PUBSUB NUMSUB` and `PUBSUB NUMPAT`?
* Do pattern subscribers contribute to `PUBLISH` delivery counts?
* Why should Node.js applications separate publisher and subscriber connections?
* Does Redis Pub/Sub validate JSON payloads?
* How should an application handle messages that must not be lost?

# 🗁 Key Takeaways

* `PUBLISH` sends messages to a channel.
* `SUBSCRIBE` listens to one or more channels.
* `UNSUBSCRIBE` removes channel subscriptions.
* `PUBSUB CHANNELS` lists channels with active subscribers.
* `PUBSUB NUMSUB` reports direct subscriber counts.
* `PUBSUB NUMPAT` reports unique subscribed patterns.
* `PUBLISH` returns the number of matching subscriber deliveries.
* Pub/Sub does not guarantee successful application processing.
* Separate publisher and subscriber connections are a practical Node.js design.
* Structured message payloads improve interoperability between services.

# 🗁 Further Reading

* [Redis PUBLISH](https://redis.io/docs/latest/commands/publish/)
* [Redis SUBSCRIBE](https://redis.io/docs/latest/commands/subscribe/)
* [Redis UNSUBSCRIBE](https://redis.io/docs/latest/commands/unsubscribe/)
* [Redis PUBSUB](https://redis.io/docs/latest/commands/pubsub/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
* [Redis Pub/Sub Documentation](https://redis.io/docs/latest/develop/pubsub/)

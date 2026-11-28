# Redis Pub/Sub Patterns

Redis Pub/Sub is useful for implementing real-time communication between independent application components.

Beyond basic publishing and subscribing, developers can use architectural patterns to solve common application problems such as:

* Real-time notifications.
* Event broadcasting.
* WebSocket message distribution.
* Cache invalidation.
* Service-to-service communication.
* Live dashboards.
* Chat applications.
* System monitoring.

This document explores practical Pub/Sub architecture patterns, their implementation, and the situations in which they are useful.

# 🗁 Understanding Pub/Sub Architecture Patterns

A Pub/Sub pattern defines how publishers, subscribers, channels, and messages interact within an application.

Redis provides the underlying messaging mechanism, while the application defines:

* Channel naming conventions.
* Message formats.
* Event types.
* Publisher responsibilities.
* Subscriber responsibilities.
* Error-handling behavior.
* Message processing rules.

A good Pub/Sub architecture separates message production from message consumption.

```text
              Application Services
                       |
                       v
                 Redis Server
                       |
              +--------+--------+
              |        |        |
              v        v        v
           Channel  Channel  Channel
              |        |        |
              v        v        v
          Subscriber Subscriber Subscriber
```

# 🗁 Event Broadcasting Pattern

Event broadcasting allows one publisher to notify multiple independent subscribers about an event.

For example, when a customer places an order, multiple application components may need to know about it.

* Notification service sends a notification.
* Admin dashboard updates order statistics.
* WebSocket service informs connected users.
* Monitoring service records application activity.

Instead of directly calling each service, the order service publishes one event.

### 🖆 Architecture

```text
                 Order Service
                       |
                       | PUBLISH
                       v
                  Redis Channel
                  orders:events
                       |
             +---------+---------+
             |         |         |
             v         v         v
        Notification  Dashboard  WebSocket
          Service     Service    Service
```

### 🖆 Implementation

Publisher:

```javascript
import { createClient } from "redis";

const publisher = createClient();

await publisher.connect();

async function publishOrderCreated(order) {
  const event = {
    eventId: crypto.randomUUID(),
    type: "order.created",
    occurredAt: new Date().toISOString(),
    data: {
      orderId: order.id,
      customerId: order.customerId,
      total: order.total,
    },
  };

  const subscriberCount = await publisher.publish(
    "orders:events",
    JSON.stringify(event),
  );

  console.log("Delivered to subscribers:", subscriberCount);
}
```

Subscriber:

```javascript
import { createClient } from "redis";

const subscriber = createClient();

await subscriber.connect();

await subscriber.subscribe("orders:events", async (message) => {
  const event = JSON.parse(message);

  if (event.type === "order.created") {
    console.log("New order:", event.data.orderId);
  }
});
```

Each service can subscribe independently.

### 🖆 When to Use

Use event broadcasting when multiple components need to react to the same real-time event.

Examples:

* Order creation.
* User registration.
* Product updates.
* System status changes.
* Live application activity.

Remember that every matching subscriber receives the event. Pub/Sub does not distribute one message to only one worker in a group.

# 🗁 Notification Pattern

A notification pattern sends real-time messages to users or application components.

Notifications can be global, role-based, or user-specific.

### 🖆 Channel Design

Example channel structure:

```text
notifications:global
notifications:admins
notifications:users:1001
notifications:users:1002
```

A publisher can send a user-specific notification:

```javascript
await publisher.publish(
  "notifications:users:1001",
  JSON.stringify({
    type: "order.shipped",
    message: "Your order has been shipped.",
  }),
);
```

A client subscribed to the user's channel receives the message:

```javascript
await subscriber.subscribe(
  "notifications:users:1001",
  (message) => {
    const notification = JSON.parse(message);

    console.log(notification.message);
  },
);
```

### 🖆 Notification Architecture

```text
             Notification Service
                      |
                      v
                 Redis Server
                      |
             notifications:users:1001
                      |
                +-----+-----+
                |           |
                v           v
             Browser      Mobile
              Client      Client
```

For user-specific notifications, the application must authenticate the user and authorize access to the corresponding channel.

Do not assume that knowing a channel name is sufficient authorization.

### 🖆 Durable Notification Design

Pub/Sub alone is not appropriate for notifications that users must be able to retrieve later.

A stronger architecture combines persistent storage with Pub/Sub:

```text
              Notification Service
                       |
              +--------+--------+
              |                 |
              v                 v
         Database Store    Redis Publish
              |                 |
              v                 v
         Notification       Connected
            History           Clients
```

The database stores the notification, while Redis broadcasts a signal to currently connected clients.

When a client reconnects, it retrieves missed notifications from the database.

# 🗁 Real-Time Chat Pattern

Redis Pub/Sub can broadcast chat messages between connected application instances.

Consider a chat application with multiple rooms.

Example channels:

```text
chat:room:general
chat:room:1001
chat:room:1002
```

Each room uses a separate channel.

### 🖆 Chat Message Flow

```text
                 User A
                    |
                    v
              WebSocket Server
                    |
                    v
               Redis Publish
                    |
             chat:room:1001
                    |
          +---------+---------+
          |                   |
          v                   v
    WebSocket Server A  WebSocket Server B
          |                   |
          v                   v
       User B              User C
```

When a user sends a message:

* The WebSocket server receives it.
* The server validates room membership.
* The server publishes the message to the room channel.
* Other WebSocket servers receive the publication.
* Each server forwards the message to its connected room members.

### 🖆 Publisher Example

```javascript
async function publishChatMessage({
  roomId,
  userId,
  message,
}) {
  const event = {
    type: "chat.message",
    roomId,
    userId,
    message,
    timestamp: new Date().toISOString(),
  };

  await publisher.publish(
    `chat:room:${roomId}`,
    JSON.stringify(event),
  );
}
```

### 🖆 Subscriber Example

```javascript
await subscriber.pSubscribe(
  "chat:room:*",
  (message, channel) => {
    const event = JSON.parse(message);

    console.log("Room:", channel);
    console.log("Message:", event.message);

    // Forward the event to authorized local WebSocket clients.
  },
);
```

The example demonstrates pattern-based subscription.

A production implementation should validate room membership, enforce message limits, and handle WebSocket disconnections.

### 🖆 Chat Message Persistence

Redis Pub/Sub does not retain chat messages.

A chat application that needs conversation history should store messages in a database.

Use Redis Pub/Sub for live broadcasting and persistent storage for message history.

# 🗁 WebSocket Scaling Pattern

A WebSocket server maintains long-lived connections with clients.

When an application runs multiple WebSocket servers, a user connected to one server may need to receive an event published by another server.

Redis Pub/Sub can act as a cross-server communication layer.

### 🖆 Architecture

```text
                  Application
                       |
               +-------+-------+
               |               |
               v               v
          WebSocket A     WebSocket B
               |               |
               +-------+-------+
                       |
                       v
                  Redis Pub/Sub
                       |
              Shared Event Channels
```

For example:

* User A connects to WebSocket server A.
* User B connects to WebSocket server B.
* User A sends a message.
* Server A publishes it to Redis.
* Server B receives the event.
* Server B forwards it to User B.

This allows horizontal scaling without requiring every WebSocket server to communicate directly with every other server.

### 🖆 Important Considerations

* Each server should manage its own local WebSocket connections.
* Redis should distribute events between servers.
* Servers should forward messages only to authorized local clients.
* Disconnected WebSocket clients need an independent recovery mechanism.
* Pub/Sub should not be treated as persistent WebSocket message storage.

# 🗁 Cache Invalidation Pattern

Cache invalidation is one of the practical uses of Redis Pub/Sub.

When an application runs multiple instances, each instance may maintain its own local in-memory cache.

Updating data on one instance does not automatically update the caches on other instances.

Redis Pub/Sub can broadcast invalidation signals.

### 🖆 Architecture

```text
                  Application A
                       |
                       v
                 Update Database
                       |
                       v
                Publish Invalidation
                       |
                       v
                  Redis Channel
                  cache:invalidation
                       |
                 +-----+-----+
                 |           |
                 v           v
             Application B Application C
                 |           |
                 v           v
              Clear Cache  Clear Cache
```

### 🖆 Publisher Example

```javascript
await publisher.publish(
  "cache:invalidation",
  JSON.stringify({
    type: "product.updated",
    productId: 1001,
  }),
);
```

### 🖆 Subscriber Example

```javascript
await subscriber.subscribe(
  "cache:invalidation",
  async (message) => {
    const event = JSON.parse(message);

    if (event.type === "product.updated") {
      localCache.delete(`product:${event.productId}`);
    }
  },
);
```

This keeps local caches reasonably synchronized while application instances remain connected.

However, missed invalidation messages can leave stale cache entries.

For important data, combine invalidation with TTLs, version checks, or a reliable invalidation mechanism.

# 🗁 Request Notification Pattern

Pub/Sub can notify a service that new work or new data is available.

For example, an application may publish an event after a report is generated.

```javascript
await publisher.publish(
  "reports:events",
  JSON.stringify({
    type: "report.generated",
    reportId: 5001,
  }),
);
```

A dashboard subscribes:

```javascript
await subscriber.subscribe(
  "reports:events",
  (message) => {
    const event = JSON.parse(message);

    console.log("Report is ready:", event.reportId);
  },
);
```

The subscriber can then retrieve the actual report from persistent storage.

This is useful when the message is a notification signal rather than the only copy of important data.

# 🗁 Monitoring and Alert Broadcasting Pattern

Monitoring applications can use Pub/Sub to distribute real-time alerts.

Example channel structure:

```text
monitoring:cpu
monitoring:memory
monitoring:disk
monitoring:alerts
```

A monitoring service publishes an alert:

```javascript
await publisher.publish(
  "monitoring:alerts",
  JSON.stringify({
    type: "cpu.high",
    server: "api-server-01",
    usage: 95,
    timestamp: new Date().toISOString(),
  }),
);
```

A monitoring dashboard subscribes:

```javascript
await subscriber.subscribe(
  "monitoring:alerts",
  (message) => {
    const alert = JSON.parse(message);

    console.log(
      `${alert.server}: ${alert.type} (${alert.usage}%)`,
    );
  },
);
```

Multiple monitoring dashboards can receive the same alert.

For alerts that must be investigated later, persist them in a database or use a durable event-processing system.

# 🗁 Pub/Sub Security Pattern

Redis Pub/Sub channels are not automatically private because their names contain user identifiers or application-specific information.

A secure architecture should control which clients can publish and subscribe.

### 🖆 Use Authentication

Configure Redis authentication and use dedicated application credentials.

### 🖆 Use Channel Permissions

Redis ACLs support channel-level permissions.

For example, an ACL can restrict a user to channels matching a permitted pattern.

Conceptual ACL example:

```redis
ACL SETUSER notification-service on >strong-password ~* &notifications:* +publish +subscribe +ping
```

This example grants the user access to matching Pub/Sub channels and selected commands. Production ACL design should grant only the exact key and channel permissions required.

### 🖆 Validate Incoming Messages

Subscribers should validate:

* Event type.
* Payload structure.
* Required fields.
* Data types.
* Expected message size.
* Application-specific authorization context.

### 🖆 Avoid Trusting Publisher Identity

A channel name or message payload does not prove who published an event.

Use authenticated application services and appropriate access controls.

# 🗁 Choosing the Right Pub/Sub Pattern

| Pattern | Primary purpose | Example |
| --- | --- | --- |
| Event broadcasting | Notify multiple services | Order created |
| Notification | Send live user updates | Order shipped |
| Chat | Broadcast room messages | New chat message |
| WebSocket scaling | Distribute events across servers | Cross-server messaging |
| Cache invalidation | Signal cache updates | Product changed |
| Request notification | Signal new data availability | Report generated |
| Monitoring | Broadcast live alerts | High CPU usage |
| Security-controlled messaging | Restrict channel access | Private application events |

The correct pattern depends on the application's delivery requirements, number of subscribers, and message importance.

# 🗁 Common Design Mistakes

### 🖆 Treating Pub/Sub as a Durable Queue

Pub/Sub does not retain messages for disconnected subscribers.

Use Redis Streams or persistent storage when missed messages must be recovered.

### 🖆 Publishing Before Subscribers Are Ready

If a message is published before the subscriber establishes its subscription, the subscriber misses it.

Start subscribers before relying on live event delivery.

### 🖆 Sending Every Event Through One Global Channel

A single global channel can create unnecessary message traffic.

Use meaningful channel namespaces and narrower subscriptions.

### 🖆 Ignoring Duplicate Deliveries

Overlapping direct and pattern subscriptions can cause one client to receive multiple deliveries for the same publication.

Design subscriber logic accordingly.

### 🖆 Publishing Sensitive Information

Subscribers should receive only the information they need.

Avoid placing passwords, authentication tokens, or unnecessary personal data in event payloads.

### 🖆 Assuming a Subscriber Has Processed an Event

A successful publication does not prove that subscribers completed their work.

Use an explicit application-level protocol or a durable messaging mechanism when processing confirmation matters.

# 🗁 Hands-on Practice

### 🖆 Exercise: Event Broadcasting

Build an order-event publisher and three subscribers:

* Notification service.
* Admin dashboard.
* Analytics service.

Publish an `order.created` event and verify that every active subscriber receives it.

### 🖆 Exercise: Real-Time Chat

Design a chat application with multiple rooms.

Requirements:

* Separate channel for each room.
* JSON message payload.
* Multiple WebSocket servers.
* Local WebSocket client management.
* Room membership validation.
* Persistent chat history.

### 🖆 Exercise: Cache Invalidation

Create two application instances with independent in-memory caches.

Requirements:

* Both instances cache product information.
* One instance updates a product.
* The updating instance publishes an invalidation event.
* The other instance removes its stale cache entry.
* Both instances retrieve updated data on the next request.

Test what happens when one instance is disconnected during invalidation.

### 🖆 Exercise: Notification Architecture

Design a user notification system that combines:

* Database persistence.
* Redis Pub/Sub.
* WebSocket connections.
* User authentication.
* Notification history.
* Reconnection recovery.

Explain why Redis Pub/Sub alone cannot guarantee delivery of every notification.

# 🗁 Knowledge Check

* What is event broadcasting?
* How can Pub/Sub reduce service-to-service coupling?
* How can Redis distribute chat messages across multiple WebSocket servers?
* Why should chat history be stored separately?
* How can Pub/Sub support cache invalidation?
* What happens when an application misses an invalidation event?
* Why is persistent storage useful for user notifications?
* How can Redis ACLs restrict channel access?
* Why should subscribers validate incoming payloads?
* When should Redis Streams be preferred over Pub/Sub?

# 🗁 Key Takeaways

* Redis Pub/Sub supports several useful real-time communication patterns.
* Event broadcasting allows multiple services to react to the same publication.
* Notification systems can combine persistent storage with live Pub/Sub delivery.
* Chat applications can use channels to represent individual rooms.
* WebSocket servers can use Redis to distribute events across application instances.
* Cache invalidation signals help synchronize local caches.
* Monitoring systems can broadcast real-time alerts.
* Redis ACLs help control channel-level access.
* Pub/Sub does not guarantee durable message processing.
* Important events should be persisted or handled through a suitable reliable messaging mechanism.

# 🗁 Further Reading

* [Redis Pub/Sub Documentation](https://redis.io/docs/latest/develop/pubsub/)
* [Redis PUBLISH](https://redis.io/docs/latest/commands/publish/)
* [Redis SUBSCRIBE](https://redis.io/docs/latest/commands/subscribe/)
* [Redis PSUBSCRIBE](https://redis.io/docs/latest/commands/psubscribe/)
* [Redis ACL Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
* [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)
* [Node.js Redis Client](https://github.com/redis/node-redis)

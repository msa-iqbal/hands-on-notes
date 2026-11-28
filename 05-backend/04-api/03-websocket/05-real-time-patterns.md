# WebSocket Real-Time Patterns

WebSocket provides a persistent, bidirectional communication channel between clients and servers.

However, establishing a WebSocket connection is only the foundation of a real-time application.

Developers must also design how clients communicate, how events are distributed, how application state is synchronized, and how multiple users interact.

These reusable architectural approaches are known as **real-time communication patterns**.

Common patterns include:

* Request-response.
* Publish-subscribe.
* Broadcasting.
* Targeted messaging.
* Room-based communication.
* Presence tracking.
* Real-time notifications.
* Collaborative editing.
* Live dashboards.
* Event synchronization.
* Heartbeat monitoring.
* Server-side event distribution.

Understanding these patterns helps build scalable applications such as chat systems, collaboration tools, multiplayer applications, and monitoring platforms.

# 🗁 Request-Response Pattern

The request-response pattern allows a client to send a command and receive a corresponding response through the same WebSocket connection.

Although WebSocket is bidirectional, applications can implement request-response semantics on top of it.

Example:

```text
Client                    Server
  |                          |
  |---- user.profile.get --->|
  |                          |
  |<--- user.profile.result--|
  |                          |
```

Client request:

```json
{
  "type": "user.profile.get",
  "payload": {
    "userId": "user-101"
  },
  "metadata": {
    "correlationId": "request-101"
  }
}
```

Server response:

```json
{
  "type": "user.profile.result",
  "payload": {
    "userId": "user-101",
    "name": "Example User"
  },
  "metadata": {
    "correlationId": "request-101"
  }
}
```

The `correlationId` connects the response to its original request.

This pattern is useful for:

* Fetching user information.
* Retrieving application state.
* Requesting document data.
* Executing real-time operations.
* Obtaining server-side calculations.

# 🗁 Implementing Request-Response

A client can maintain a collection of pending requests.

```javascript
class WebSocketClient {
  constructor(socket) {
    this.socket = socket;
    this.pendingRequests = new Map();

    socket.addEventListener("message", (event) => {
      this.handleMessage(event);
    });
  }

  request(type, payload) {
    const correlationId = crypto.randomUUID();

    return new Promise((resolve, reject) => {
      const timeout = setTimeout(() => {
        this.pendingRequests.delete(correlationId);

        reject(new Error("Request timed out"));
      }, 5000);

      this.pendingRequests.set(correlationId, {
        resolve,
        reject,
        timeout,
      });

      this.socket.send(
        JSON.stringify({
          type,
          payload,
          metadata: {
            correlationId,
          },
        })
      );
    });
  }

  handleMessage(event) {
    const message = JSON.parse(event.data);

    const correlationId = message.metadata?.correlationId;

    if (!correlationId) {
      return;
    }

    const pending = this.pendingRequests.get(correlationId);

    if (!pending) {
      return;
    }

    clearTimeout(pending.timeout);

    this.pendingRequests.delete(correlationId);

    if (message.type === "error") {
      pending.reject(new Error(message.payload.message));
      return;
    }

    pending.resolve(message.payload);
  }
}
```

Usage:

```javascript
const client = new WebSocketClient(socket);

const profile = await client.request(
  "user.profile.get",
  {
    userId: "user-101",
  }
);

console.log(profile);
```

This example demonstrates the pattern. A production client should also reject or otherwise settle pending requests when the connection closes, validate responses, handle malformed messages, and manage request timeouts.

# 🗁 Publish-Subscribe Pattern

Publish-subscribe, commonly called Pub/Sub, allows publishers to produce events without knowing which clients will receive them.

Subscribers express interest in particular topics.

A publisher sends an event to a topic, and the messaging system distributes it to interested subscribers.

```text
          Publisher
              |
              |
         Publish Event
              |
              v
        Topic / Broker
          /    |    \
         /     |     \
        v      v      v
    Client A Client B Client C
```

Example topics:

```text
notifications
orders
chat.room-101
stock.BTC
dashboard.metrics
```

A client may subscribe to a topic:

```json
{
  "type": "subscription.create",
  "payload": {
    "topic": "notifications"
  }
}
```

The server validates the subscription and registers the client.

When a notification is published, subscribed clients receive it.

Pub/Sub is useful when multiple clients need to receive the same category of updates.

# 🗁 Implementing In-Memory Pub/Sub

A basic Pub/Sub system can be implemented using JavaScript `Map` and `Set`.

```javascript
class PubSub {
  constructor() {
    this.subscribers = new Map();
  }

  subscribe(topic, socket) {
    if (!this.subscribers.has(topic)) {
      this.subscribers.set(topic, new Set());
    }

    this.subscribers.get(topic).add(socket);
  }

  unsubscribe(topic, socket) {
    const subscribers = this.subscribers.get(topic);

    if (!subscribers) {
      return;
    }

    subscribers.delete(socket);

    if (subscribers.size === 0) {
      this.subscribers.delete(topic);
    }
  }

  publish(topic, message) {
    const subscribers = this.subscribers.get(topic);

    if (!subscribers) {
      return;
    }

    for (const socket of subscribers) {
      if (socket.readyState === 1) {
        socket.send(JSON.stringify(message));
      }
    }
  }
}
```

Usage:

```javascript
const pubsub = new PubSub();

pubsub.subscribe("notifications", socket);

pubsub.publish("notifications", {
  type: "notification.created",
  payload: {
    message: "Your order has shipped",
  },
});
```

This implementation works within one Node.js process.

For multiple server instances, use shared messaging infrastructure so publishers and subscribers across different processes can communicate.

# 🗁 Broadcasting Pattern

Broadcasting sends the same event to multiple connected clients.

Example:

```text
             Server
                |
          Announcement
                |
        +-------+-------+
        |       |       |
        v       v       v
      Client  Client  Client
        A       B       C
```

A broadcasting pattern is useful for:

* Public announcements.
* Live scores.
* Global notifications.
* System status updates.
* Public chat messages.

Example using `ws`:

```javascript
import { WebSocket } from "ws";

function broadcast(server, event) {
  const message = JSON.stringify(event);

  for (const client of server.clients) {
    if (client.readyState === WebSocket.OPEN) {
      client.send(message);
    }
  }
}
```

Usage:

```javascript
broadcast(server, {
  type: "announcement.created",
  payload: {
    message: "The maintenance window starts soon",
  },
});
```

Broadcasting should be used carefully.

Sending every event to every client can expose private information and generate unnecessary network traffic.

# 🗁 Targeted Messaging Pattern

Targeted messaging sends an event to a specific user, device, or connection.

For example, a user receives a private notification without other users receiving it.

```text
                Server
                   |
             Target User
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Desktop  Mobile   Tablet
```

A user may have multiple active connections.

Example:

```javascript
import { WebSocket } from "ws";

function sendToUser(userConnections, userId, event) {
  const sockets = userConnections.get(userId);

  if (!sockets) {
    return;
  }

  const message = JSON.stringify(event);

  for (const socket of sockets) {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(message);
    }
  }
}
```

Typical use cases include:

* Private messages.
* Personal notifications.
* Account security alerts.
* Order updates.
* User-specific dashboard information.

The server must determine the target user from trusted authentication data and verify that the user is authorized to receive the event.

# 🗁 Room-Based Communication Pattern

Rooms allow connected clients to participate in logical communication groups.

For example:

```text
Room: chat-101

+-------------------+
|      Server       |
+-------------------+
         |
    +----+----+
    |    |    |
    v    v    v
  User A User B User C
```

Common room examples:

```text
chat:room-101
chat:room-102
meeting:meeting-101
document:document-101
project:project-101
```

Clients can join or leave rooms.

Joining a room:

```json
{
  "type": "room.join",
  "payload": {
    "roomId": "room-101"
  }
}
```

Leaving a room:

```json
{
  "type": "room.leave",
  "payload": {
    "roomId": "room-101"
  }
}
```

The server should validate room membership permissions before accepting either operation.

# 🗁 Implementing Room Management

The `ws` package does not provide built-in room functionality.

An application can implement a room registry using a `Map`.

```javascript
const rooms = new Map();

function joinRoom(roomId, socket) {
  if (!rooms.has(roomId)) {
    rooms.set(roomId, new Set());
  }

  rooms.get(roomId).add(socket);
}

function leaveRoom(roomId, socket) {
  const members = rooms.get(roomId);

  if (!members) {
    return;
  }

  members.delete(socket);

  if (members.size === 0) {
    rooms.delete(roomId);
  }
}

function broadcastToRoom(roomId, event) {
  const members = rooms.get(roomId);

  if (!members) {
    return;
  }

  const message = JSON.stringify(event);

  for (const socket of members) {
    if (socket.readyState === 1) {
      socket.send(message);
    }
  }
}
```

Usage:

```javascript
joinRoom("room-101", socket);

broadcastToRoom("room-101", {
  type: "chat.message.created",
  payload: {
    content: "Hello everyone!",
  },
});
```

A production room manager should also maintain reverse membership information so that all room memberships can be removed efficiently when a socket disconnects.

# 🗁 Presence Pattern

Presence indicates whether users are currently connected or active.

A presence system can display:

* Online users.
* Offline users.
* Last seen timestamps.
* Users currently typing.
* Active meeting participants.
* Users viewing a document.

Example:

```text
Online Users

+----------------------+
| Alice      Online    |
| Bob        Online    |
| Charlie    Offline   |
| David      Online    |
+----------------------+
```

Presence is especially useful for chat applications, collaborative tools, and communication platforms.

# 🗁 Implementing Basic Presence

A simple presence registry can track active connections.

```javascript
const userConnections = new Map();

function userConnected(userId, socket) {
  if (!userConnections.has(userId)) {
    userConnections.set(userId, new Set());
  }

  userConnections.get(userId).add(socket);
}

function userDisconnected(userId, socket) {
  const connections = userConnections.get(userId);

  if (!connections) {
    return;
  }

  connections.delete(socket);

  if (connections.size === 0) {
    userConnections.delete(userId);
  }
}

function isUserOnline(userId) {
  return userConnections.has(userId);
}
```

A user should generally be considered offline only after all their active connections have closed.

For distributed applications, in-memory presence is insufficient because each server instance maintains its own local state.

Use shared infrastructure with expiration and heartbeat information when presence must be visible across instances.

# 🗁 Typing Indicator Pattern

A typing indicator informs other participants that a user is currently entering a message.

Example:

```json
{
  "type": "chat.typing",
  "payload": {
    "roomId": "room-101",
    "isTyping": true
  }
}
```

When the user stops typing:

```json
{
  "type": "chat.typing",
  "payload": {
    "roomId": "room-101",
    "isTyping": false
  }
}
```

Typing indicators should be lightweight and temporary.

A practical implementation should:

* Send typing events only when the state changes or at a controlled interval.
* Automatically expire typing status.
* Remove typing status when the user disconnects.
* Broadcast only to authorized room members.
* Apply rate limits.

Typing indicators should not be treated as durable application events.

# 🗁 Real-Time Notification Pattern

A notification system pushes important updates to users immediately.

Examples:

* A new message arrives.
* An order is shipped.
* A payment succeeds.
* A security alert is generated.
* A background job finishes.

Architecture:

```text
Application Event
       |
       v
Notification Service
       |
       v
User Connection Manager
       |
       v
WebSocket Connection
       |
       v
Browser Notification UI
```

Example event:

```json
{
  "type": "notification.created",
  "payload": {
    "id": "notification-101",
    "title": "Order Update",
    "message": "Your order has been shipped"
  }
}
```

A WebSocket notification is not automatically persistent.

If notifications must remain available after disconnection, store them in a database and provide an API or replay mechanism to retrieve missed notifications.

# 🗁 Live Dashboard Pattern

Live dashboards display frequently changing information without requiring manual refreshes.

Examples include:

* Server CPU usage.
* Memory utilization.
* Network traffic.
* Application request counts.
* Active users.
* Financial market prices.
* Order processing statistics.

Architecture:

```text
Monitoring Sources
        |
        v
Metric Collector
        |
        v
Aggregation Service
        |
        v
WebSocket Server
        |
    +---+---+
    |       |
    v       v
Dashboard Dashboard
   A         B
```

Example event:

```json
{
  "type": "system.metrics.updated",
  "payload": {
    "cpuUsage": 62.5,
    "memoryUsage": 74.2,
    "activeConnections": 1200
  }
}
```

For high-frequency dashboards, consider:

* Batching updates.
* Sending only changed values.
* Sampling metrics.
* Limiting update frequency.
* Applying backpressure.
* Separating high-priority alerts from ordinary metrics.

# 🗁 Collaborative Editing Pattern

Collaborative editing allows multiple users to work on the same document simultaneously.

When one user changes the document, other users receive updates.

```text
         Shared Document
                |
       +--------+--------+
       |        |        |
       v        v        v
     User A   User B   User C
       |        |        |
       +--------+--------+
                |
          WebSocket Server
                |
         Collaboration Logic
```

A document update event might look like:

```json
{
  "type": "document.operation",
  "payload": {
    "documentId": "doc-101",
    "operation": {
      "type": "insert",
      "position": 10,
      "text": "Hello"
    }
  },
  "metadata": {
    "operationId": "operation-101"
  }
}
```

However, simply broadcasting changes is not enough to implement reliable collaborative editing.

Concurrent modifications require conflict-resolution strategies.

Common approaches include:

* Operational Transformation (OT).
* Conflict-Free Replicated Data Types (CRDTs).

These techniques help maintain consistent document state when multiple users edit simultaneously.

WebSocket handles communication, while OT or CRDT logic handles concurrent editing.

# 🗁 Multiplayer Game Pattern

WebSocket can support multiplayer applications that need frequent communication between players and a server.

Typical events include:

```text
player.joined
player.moved
player.action
game.state.updated
game.started
game.finished
```

Example:

```json
{
  "type": "player.moved",
  "payload": {
    "playerId": "player-101",
    "position": {
      "x": 120,
      "y": 80
    }
  }
}
```

A multiplayer architecture may look like:

```text
Player A          Player B
    |                 |
    +--------+--------+
             |
             v
        Game Server
             |
       Game Simulation
             |
       State Updates
             |
       +-----+-----+
       |           |
       v           v
    Player A    Player B
```

Important considerations include:

* Server-authoritative game state.
* Input validation.
* Update frequency.
* Latency.
* State synchronization.
* Prediction and interpolation.
* Cheating prevention.
* Message prioritization.

For extremely latency-sensitive games, UDP-based protocols or specialized networking systems may be more appropriate than WebSocket over TCP.

# 🗁 Event Synchronization Pattern

Event synchronization keeps client state consistent with server state.

A client may receive updates such as:

```text
order.created
order.updated
order.cancelled
```

Each event changes the client's local representation of application data.

Example:

```javascript
function handleOrderEvent(state, event) {
  switch (event.type) {
    case "order.created":
      return {
        ...state,
        orders: [
          ...state.orders,
          event.payload,
        ],
      };

    case "order.updated":
      return {
        ...state,
        orders: state.orders.map((order) =>
          order.id === event.payload.id
            ? event.payload
            : order
        ),
      };

    case "order.cancelled":
      return {
        ...state,
        orders: state.orders.filter(
          (order) => order.id !== event.payload.id
        ),
      };

    default:
      return state;
  }
}
```

This approach resembles a client-side event reducer.

For reliable synchronization, applications should also handle:

* Duplicate events.
* Missing events.
* Out-of-order updates.
* Reconnection.
* State snapshots.
* Version conflicts.

# 🗁 Snapshot and Event Replay Pattern

For some applications, replaying every event from the beginning is inefficient.

A snapshot represents the application state at a particular point in time.

The client can load a snapshot and then process newer events.

```text
       Snapshot at Sequence 100
                  |
                  v
           Current State
                  |
                  v
           Events 101-110
                  |
                  v
           Updated State
```

A synchronization request may contain:

```json
{
  "type": "state.sync",
  "payload": {
    "resourceId": "document-101",
    "lastSequence": 100
  }
}
```

The server can return an appropriate snapshot and subsequent events.

This pattern is useful for:

* Collaborative applications.
* Live dashboards.
* Financial systems.
* Long-running workflows.
* Applications with event history.

# 🗁 Heartbeat Pattern

A heartbeat periodically checks whether a connection is still responsive.

WebSocket provides Ping and Pong control frames for this purpose.

```text
Client                    Server
  |                          |
  |<--------- Ping ----------|
  |                          |
  |---------- Pong --------->|
  |                          |
```

In the `ws` package, a server can send Ping frames and listen for Pong responses.

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

server.on("connection", (socket) => {
  socket.isAlive = true;

  socket.on("pong", () => {
    socket.isAlive = true;
  });
});

const heartbeat = setInterval(() => {
  for (const socket of server.clients) {
    if (!socket.isAlive) {
      socket.terminate();
      continue;
    }

    socket.isAlive = false;
    socket.ping();
  }
}, 30_000);

server.on("close", () => {
  clearInterval(heartbeat);
});
```

Heartbeats help detect stale connections and support connection cleanup.

# 🗁 Microservices with WebSocket

In a microservices architecture, the WebSocket server may be separate from the services that generate application events.

For example:

```text
             Client
                |
                v
          WebSocket Gateway
                |
                v
          Message Broker
          /     |      \
         /      |       \
        v       v        v
      Chat   Order   Notification
    Service Service   Service
```

An order service may publish an event to a message broker.

The WebSocket gateway receives that event and forwards it to the appropriate connected users.

This architecture separates:

* WebSocket connection management.
* Business logic.
* Event production.
* Event distribution.
* Message persistence.

It also makes it easier to scale services independently.

# 🗁 WebSocket with Redis Pub/Sub

Redis Pub/Sub can distribute events between multiple WebSocket server instances.

Example architecture:

```text
            Clients
               |
          Load Balancer
               |
        +------+------+
        |             |
        v             v
    WS Server A   WS Server B
        |             |
        +------+------+
               |
               v
          Redis Pub/Sub
```

Suppose a user connected to Server A needs to receive an event produced by Server B.

Server B can publish the event to Redis.

Server A receives the event through its subscription and forwards it to the user's local connection.

This allows multiple WebSocket servers to share real-time event distribution.

Redis Pub/Sub does not provide durable message storage or replay for disconnected subscribers. Applications requiring reliable delivery should consider Redis Streams, Kafka, RabbitMQ, or another suitable messaging system.

# 🗁 Handling Slow Consumers

A slow consumer cannot process incoming messages as quickly as the server produces them.

For example:

```text
Server Production Rate: 5,000 messages/second
Client Processing Rate: 500 messages/second
```

The message queue may grow continuously.

Possible solutions include:

* Limiting outgoing queue sizes.
* Dropping obsolete updates.
* Batching events.
* Reducing update frequency.
* Prioritizing important messages.
* Disconnecting persistently slow consumers.
* Sending snapshots instead of every intermediate update.

For a live dashboard, sending only the latest metric values may be more useful than delivering every historical intermediate update.

For financial or transactional events, dropping messages may be unacceptable. Use durable storage and an appropriate recovery mechanism instead.

# 🗁 Choosing the Right Pattern

Different applications require different communication patterns.

| Application | Suitable patterns |
| --- | --- |
| Chat application | Rooms, targeted messaging, presence |
| Notification system | Pub/Sub, targeted messaging |
| Live dashboard | Broadcasting, subscriptions, batching |
| Collaborative editor | Rooms, event synchronization, OT or CRDT |
| Multiplayer game | Broadcasting, targeted messaging, state synchronization |
| Monitoring system | Pub/Sub, subscriptions, heartbeat |
| Trading platform | Targeted events, event synchronization, replay |
| Microservices gateway | Pub/Sub, message broker, targeted delivery |

Most real-time applications combine several patterns.

For example, a chat application may use rooms for conversations, targeted messaging for private notifications, presence for online status, and event replay for recovering missed messages.

# 🗁 Real-Time Architecture Best Practices

* Choose communication patterns based on application requirements.
* Separate commands from events.
* Keep WebSocket transport logic separate from business logic.
* Use targeted delivery instead of unnecessary global broadcasting.
* Authorize room membership and subscriptions.
* Support multiple connections per user.
* Maintain presence carefully across server instances.
* Use event identifiers and sequence numbers where appropriate.
* Implement event recovery for important updates.
* Use backpressure controls for high-volume communication.
* Apply batching and sampling to high-frequency data.
* Use shared messaging infrastructure for distributed systems.
* Avoid treating transient WebSocket delivery as durable storage.
* Monitor connection counts, latency, event throughput, and failures.
* Use snapshots and replay when full state recovery is necessary.

# 🗁 Practical Exercises

**Exercise: Build a request-response system**

Create a WebSocket client that requests user information and matches responses using correlation IDs.

**Exercise: Implement Pub/Sub**

Create topics and allow multiple clients to subscribe to specific event categories.

**Exercise: Implement broadcasting**

Build an announcement feature that sends events to all connected clients.

**Exercise: Implement private messaging**

Maintain user-to-connection mappings and deliver private messages to the correct user.

**Exercise: Build a room-based chat**

Allow users to create rooms, join rooms, leave rooms, and exchange messages.

**Exercise: Implement presence**

Track online users and display their connection status.

**Exercise: Build typing indicators**

Notify room members when a user starts or stops typing.

**Exercise: Build a live dashboard**

Stream application metrics to connected browser clients.

**Exercise: Implement collaborative updates**

Create a simple shared document and broadcast document operations to participants.

**Exercise: Add event synchronization**

Use sequence numbers and snapshots to recover client state after disconnection.

**Exercise: Integrate Redis Pub/Sub**

Run two WebSocket server instances and distribute events between them using Redis.

**Exercise: Handle slow consumers**

Introduce bounded message queues and decide how the application should handle excessive update traffic.

# 🗁 Key Takeaways

* Real-time applications require communication patterns beyond simply opening a WebSocket connection.
* Request-response supports command execution and correlated responses.
* Publish-subscribe distributes events through topics.
* Broadcasting sends events to multiple clients.
* Targeted messaging delivers events to specific users or connections.
* Rooms organize clients into logical communication groups.
* Presence tracks online users and active sessions.
* Typing indicators and notifications are common real-time application features.
* Collaborative editing requires conflict-resolution techniques such as OT or CRDT.
* Multiplayer applications need careful state synchronization and latency management.
* Snapshots and event replay help recover application state.
* Redis Pub/Sub enables event distribution across multiple WebSocket servers but does not provide durable delivery.
* Backpressure management protects applications from slow consumers.
* Scalable real-time systems separate connection management, business logic, and event distribution.

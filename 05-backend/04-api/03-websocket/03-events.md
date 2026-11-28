# WebSocket Events

WebSocket events are application-level messages exchanged between connected clients and servers.

They allow real-time applications to communicate meaningful actions and state changes without repeatedly making HTTP requests.

Examples include:

* A user sending a chat message.
* A new notification arriving.
* A user joining a room.
* A document being updated.
* A participant joining a video meeting.
* A live dashboard receiving updated metrics.
* An order changing its status.

WebSocket provides the communication channel, but it does not define your application's event names, message structures, or business rules.

Developers must design these application-level events.

# 🗁 What Are WebSocket Events?

An event represents something that happens in an application.

For example:

```text
chat.message
user.joined
user.left
notification.created
order.updated
document.changed
```

When an event occurs, the application sends a message describing it.

Example:

```json
{
  "type": "chat.message",
  "payload": {
    "messageId": "msg-101",
    "roomId": "room-101",
    "senderId": "user-101",
    "content": "Hello everyone!"
  }
}
```

The `type` identifies the event, while `payload` contains its associated data.

The receiving application uses the event type to determine how to process the message.

# 🗁 Events vs WebSocket Messages

These concepts are related but not identical.

**WebSocket message**

A message is a unit of application data transmitted through a WebSocket connection.

**Application event**

An event is a meaningful application-level occurrence represented by a message.

For example:

```text
WebSocket Message
       |
       v
  Event Type
       |
       v
 chat.message
       |
       v
  Event Payload
```

Not every WebSocket message must represent an event.

A message could also contain:

* A command.
* A response.
* An acknowledgement.
* An error.
* A heartbeat-related application message.

Using consistent message categories makes communication easier to understand.

# 🗁 Event-Driven Communication

WebSocket applications commonly follow an event-driven communication model.

In this model:

* A client performs an action.
* The client sends a message to the server.
* The server validates the message.
* The application processes the operation.
* The server emits an event.
* Interested clients receive the event.

Example chat workflow:

```text
User A
  |
  | chat.send
  v
WebSocket Server
  |
  v
Authentication
  |
  v
Authorization
  |
  v
Message Service
  |
  v
Message Persistence
  |
  v
chat.message
  |
  +------------+
  |            |
  v            v
User A       User B
```

The server should validate and authorize every operation before publishing its result.

# 🗁 Event Naming Conventions

Event names should be consistent, descriptive, and easy to understand.

A common convention is lowercase names separated by dots.

Examples:

```text
user.connected
user.disconnected

chat.message
chat.message.created
chat.message.updated
chat.message.deleted

room.created
room.joined
room.left

notification.created
notification.read

order.created
order.updated
order.cancelled
```

Another convention uses colon-separated names:

```text
chat:message
user:connected
order:updated
```

Both styles are valid application-level conventions.

Choose one convention and use it consistently.

Good event names should:

* Describe the action or occurrence.
* Avoid unnecessary abbreviations.
* Follow a consistent naming structure.
* Clearly distinguish commands from events.
* Avoid ambiguous names such as `update` or `data`.

# 🗁 Commands vs Events

Commands and events represent different concepts.

**Command**

A command asks the server to perform an operation.

Examples:

```text
chat.send
room.join
notification.mark-read
order.cancel
```

**Event**

An event describes something that has happened.

Examples:

```text
chat.message.created
room.member.joined
notification.read
order.cancelled
```

Comparison:

| Command | Event |
| --- | --- |
| Requests an operation | Describes an occurrence |
| Expresses intent | Expresses a fact |
| May succeed or fail | Represents an accepted outcome |
| Usually sent to a server | Often published to interested clients |

Example:

```text
Client
  |
  | room.join
  v
Server
  |
  | Validate membership permission
  |
  v
Room Membership Updated
  |
  | room.member.joined
  v
Subscribed Clients
```

A command should not be treated as a completed event before the server has successfully processed it.

# 🗁 Designing a Message Envelope

A message envelope defines a consistent structure for application-level WebSocket messages.

Example:

```json
{
  "type": "chat.message.created",
  "payload": {
    "id": "msg-101",
    "content": "Hello!"
  },
  "metadata": {
    "messageId": "event-101",
    "timestamp": "2026-11-22T08:00:00.000Z",
    "version": 1
  }
}
```

Common envelope properties include:

| Property | Purpose |
| --- | --- |
| `type` | Identifies the command or event |
| `payload` | Contains application data |
| `metadata` | Contains additional message information |
| `messageId` | Identifies a message |
| `timestamp` | Indicates when the message was created |
| `version` | Identifies the message schema version |
| `correlationId` | Connects related requests and responses |

You do not need every field in every application.

Start with a simple envelope and add metadata when a concrete requirement appears.

# 🗁 Implementing Event Handlers

A WebSocket server can handle different event types through a message dispatcher.

Example:

```javascript
function handleMessage(socket, message) {
  switch (message.type) {
    case "chat.send":
      return handleChatSend(socket, message.payload);

    case "room.join":
      return handleRoomJoin(socket, message.payload);

    case "notification.mark-read":
      return handleNotificationRead(socket, message.payload);

    default:
      return {
        type: "error",
        payload: {
          code: "UNKNOWN_EVENT",
          message: "Unsupported event type",
        },
      };
  }
}
```

The dispatcher routes messages to their corresponding handlers.

For a production application, validate the message envelope and payload before calling these handlers.

# 🗁 Building a WebSocket Event Dispatcher

A reusable dispatcher avoids maintaining a large `switch` statement as the application grows.

```javascript
export class EventDispatcher {
  constructor() {
    this.handlers = new Map();
  }

  register(eventType, handler) {
    this.handlers.set(eventType, handler);
  }

  async dispatch(socket, message) {
    const handler = this.handlers.get(message.type);

    if (!handler) {
      throw new Error(
        `Unknown event: ${message.type}`
      );
    }

    return handler(socket, message.payload);
  }
}
```

Register handlers:

```javascript
const dispatcher = new EventDispatcher();

dispatcher.register("chat.send", async (socket, payload) => {
  console.log("Sending chat message:", payload);
});

dispatcher.register("room.join", async (socket, payload) => {
  console.log("Joining room:", payload.roomId);
});
```

Use the dispatcher:

```javascript
socket.on("message", async (data, isBinary) => {
  if (isBinary) {
    return;
  }

  try {
    const message = JSON.parse(data.toString());

    await dispatcher.dispatch(socket, message);
  } catch (error) {
    console.error("Message processing failed:", error);
  }
});
```

This is a basic architecture. A production dispatcher should also validate input, distinguish expected application errors from unexpected failures, and return structured error responses.

# 🗁 Receiving Events in the Browser

The browser listens for WebSocket messages through the `message` event.

```javascript
const socket = new WebSocket(
  "ws://localhost:3000"
);

socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  console.log("Event:", message.type);
  console.log("Payload:", message.payload);
});
```

You can route incoming events to different application handlers.

```javascript
const eventHandlers = {
  "chat.message.created": (payload) => {
    console.log("New message:", payload);
  },

  "notification.created": (payload) => {
    console.log("New notification:", payload);
  },

  "order.updated": (payload) => {
    console.log("Order updated:", payload);
  },
};

socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  const handler = eventHandlers[message.type];

  if (handler) {
    handler(message.payload);
  }
});
```

For a larger application, organize event handlers into separate modules rather than maintaining one large object.

# 🗁 Sending Commands from the Client

Clients send commands to request operations from the server.

Example:

```javascript
function sendCommand(socket, type, payload) {
  if (socket.readyState !== WebSocket.OPEN) {
    throw new Error("WebSocket is not connected");
  }

  socket.send(
    JSON.stringify({
      type,
      payload,
    })
  );
}
```

Usage:

```javascript
sendCommand(socket, "chat.send", {
  roomId: "room-101",
  content: "Hello everyone!",
});
```

The server receives the command, validates it, checks permissions, and processes the requested operation.

# 🗁 Sending Events from the Server

After processing an operation, the server can publish an event.

Example:

```javascript
function publishEvent(socket, type, payload) {
  if (socket.readyState !== WebSocket.OPEN) {
    return false;
  }

  socket.send(
    JSON.stringify({
      type,
      payload,
    })
  );

  return true;
}
```

Usage:

```javascript
publishEvent(socket, "chat.message.created", {
  id: "msg-101",
  content: "Hello everyone!",
});
```

This sends the event to one connection.

For multiple recipients, the application needs a routing mechanism such as user connections, rooms, or topic subscriptions.

# 🗁 Event Acknowledgements

An acknowledgement confirms that a message or command has been received or processed to a defined stage.

For example:

```json
{
  "type": "chat.send",
  "payload": {
    "roomId": "room-101",
    "content": "Hello!"
  },
  "metadata": {
    "messageId": "request-101"
  }
}
```

The server may respond:

```json
{
  "type": "chat.send.ack",
  "payload": {
    "messageId": "request-101",
    "status": "accepted"
  }
}
```

Acknowledgements can represent different stages:

* Received by the server.
* Validated successfully.
* Accepted for processing.
* Persisted successfully.
* Delivered to a recipient.
* Read by a recipient.

These stages should not be confused.

For example, an acknowledgement that a message was accepted does not necessarily mean the recipient received or read it.

# 🗁 Request and Response Correlation

A client may need to associate a server response with the original request.

A `correlationId` helps connect related messages.

Request:

```json
{
  "type": "user.profile.get",
  "payload": {
    "userId": "user-101"
  },
  "metadata": {
    "correlationId": "request-501"
  }
}
```

Response:

```json
{
  "type": "user.profile.result",
  "payload": {
    "userId": "user-101",
    "name": "Example User"
  },
  "metadata": {
    "correlationId": "request-501"
  }
}
```

The client can use the correlation ID to identify which request produced the response.

This is especially useful when multiple requests are processed concurrently through one connection.

# 🗁 Event Validation

WebSocket messages are untrusted input.

Never assume that a message is valid because it came through an established connection.

Validate:

* Message type.
* Required properties.
* Data types.
* String lengths.
* Numeric ranges.
* Identifier formats.
* Allowed values.
* Nested object structures.
* Message size.

Example using Zod:

```bash
npm install zod
```

```javascript
import { z } from "zod";

const chatMessageSchema = z.object({
  roomId: z.string().min(1).max(100),
  content: z.string().min(1).max(5000),
});

function validateChatMessage(payload) {
  return chatMessageSchema.safeParse(payload);
}
```

Use the schema in an event handler:

```javascript
async function handleChatSend(socket, payload) {
  const result = validateChatMessage(payload);

  if (!result.success) {
    return {
      type: "error",
      payload: {
        code: "INVALID_MESSAGE",
        message: "Invalid chat message",
      },
    };
  }

  const message = result.data;

  console.log("Valid message:", message);
}
```

Validation should happen before business logic or database operations.

# 🗁 Structured Error Events

Errors should have a predictable structure.

Example:

```json
{
  "type": "error",
  "payload": {
    "code": "ROOM_ACCESS_DENIED",
    "message": "You cannot access this room"
  },
  "metadata": {
    "correlationId": "request-501"
  }
}
```

Useful error properties include:

| Property | Purpose |
| --- | --- |
| `code` | Stable machine-readable error identifier |
| `message` | Human-readable description |
| `details` | Optional validation or diagnostic details |
| `correlationId` | Links the error to a request |

Avoid exposing database errors, stack traces, internal service names, or sensitive implementation details.

# 🗁 Event Ordering

Applications sometimes depend on the order in which events are processed.

Consider a document collaboration system:

```text
document.created
document.updated
document.deleted
```

If events are processed out of order, the client may display an incorrect state.

A common solution is to include a sequence number.

```json
{
  "type": "document.updated",
  "payload": {
    "documentId": "doc-101",
    "content": "Updated content"
  },
  "metadata": {
    "sequence": 42
  }
}
```

The client can compare sequence numbers to detect missing or out-of-order events.

WebSocket preserves the order of data messages on a single connection, but this does not guarantee application-level ordering across multiple connections, server instances, asynchronous workers, or independent event sources.

When ordering matters, define an explicit ordering strategy.

# 🗁 Event Deduplication

The same logical event may be processed more than once.

This can happen when:

* A client retries a command.
* A server retries message publication.
* A broker redelivers an event.
* A client reconnects and requests historical events.
* A network interruption occurs around an acknowledgement.

Use stable event or message identifiers to detect duplicates.

Example:

```json
{
  "type": "payment.process",
  "payload": {
    "orderId": "order-101"
  },
  "metadata": {
    "messageId": "payment-request-101"
  }
}
```

The server can record processed identifiers and reject or safely ignore duplicate operations.

For operations involving payments, orders, or other important state changes, combine deduplication with database transactions and idempotent business logic.

# 🗁 Event Versioning

Message structures evolve as applications change.

For example, an earlier chat event might contain:

```json
{
  "type": "chat.message.created",
  "payload": {
    "content": "Hello!"
  }
}
```

A newer version might include additional properties:

```json
{
  "type": "chat.message.created",
  "payload": {
    "id": "msg-101",
    "content": "Hello!",
    "createdAt": "2026-11-22T08:00:00.000Z"
  },
  "metadata": {
    "version": 2
  }
}
```

Versioning helps clients and servers handle changes to message contracts.

Good practices include:

* Prefer backward-compatible changes.
* Add optional fields when possible.
* Avoid changing the meaning of existing fields.
* Validate supported schema versions.
* Document breaking changes.
* Maintain compatibility during client upgrades.

# 🗁 Broadcasting Events

Broadcasting sends an event to multiple connected clients.

Example using `ws`:

```javascript
import { WebSocket } from "ws";

function broadcast(server, type, payload) {
  const message = JSON.stringify({
    type,
    payload,
  });

  for (const client of server.clients) {
    if (client.readyState === WebSocket.OPEN) {
      client.send(message);
    }
  }
}
```

Usage:

```javascript
broadcast(server, "announcement.created", {
  message: "The service will restart soon",
});
```

This broadcasts to every connected client.

For real applications, broadcasting should be scoped according to authorization and subscription rules.

# 🗁 Targeted Event Delivery

Not every event should be sent to every connection.

A targeted delivery system sends an event to a specific user.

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

This pattern is useful for:

* Private chat messages.
* Personal notifications.
* Account updates.
* Order status changes.
* User-specific dashboard events.

The server must derive the target identity from trusted application data and enforce access permissions.

# 🗁 Event Rooms and Channels

Rooms allow groups of connected clients to receive related events.

Examples:

```text
chat:room-101
chat:room-102
document:doc-101
project:project-101
```

A room represents a logical subscription group.

The `ws` library does not provide a built-in room system, so applications must implement their own membership management or use a higher-level framework.

A simple room registry:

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
```

Broadcast to a room:

```javascript
import { WebSocket } from "ws";

function broadcastToRoom(roomId, event) {
  const members = rooms.get(roomId);

  if (!members) {
    return;
  }

  const message = JSON.stringify(event);

  for (const socket of members) {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(message);
    }
  }
}
```

Before allowing a client to join a room, verify that the authenticated user has permission to access it.

Also remove room memberships when a connection closes.

# 🗁 Event Subscriptions

Subscriptions allow clients to express interest in specific event categories or resources.

For example:

```json
{
  "type": "subscription.create",
  "payload": {
    "topic": "orders",
    "resourceId": "order-101"
  }
}
```

The server validates the request and records the subscription.

When an order changes, the server publishes the corresponding event to authorized subscribers.

Subscriptions are useful for dashboards, collaborative applications, notifications, and monitoring systems.

A subscription should have:

* A defined topic.
* A resource or filtering rule.
* Authorization requirements.
* A lifecycle.
* Cleanup behavior.
* Optional expiration or renewal rules.

# 🗁 Event Backpressure

Backpressure occurs when messages arrive faster than a client can process or consume them.

For example:

```text
Server Message Rate: 10,000 messages/second
Client Processing:    1,000 messages/second
```

The client's outgoing or incoming processing capacity may become overwhelmed.

Potential consequences include:

* Growing memory usage.
* Increased latency.
* Delayed message processing.
* Application freezes.
* Connection instability.

The browser WebSocket API exposes `bufferedAmount`, which indicates the number of bytes queued by `send()` but not yet transmitted.

Example:

```javascript
function sendWithLimit(socket, message) {
  const MAX_BUFFERED_BYTES = 1_000_000;

  if (socket.readyState !== WebSocket.OPEN) {
    return false;
  }

  if (socket.bufferedAmount > MAX_BUFFERED_BYTES) {
    return false;
  }

  socket.send(message);

  return true;
}
```

This is a simple client-side safeguard.

A production system may also need bounded application queues, message prioritization, batching, rate limiting, and slow-consumer handling.

# 🗁 Event Security

Events can expose sensitive information or trigger important operations.

Apply security controls to both incoming and outgoing events.

**Incoming event security**

* Validate event types.
* Validate payload schemas.
* Authenticate the sender.
* Authorize requested operations.
* Enforce rate limits.
* Restrict payload size.
* Prevent replay or duplicate operations where necessary.

**Outgoing event security**

* Send events only to authorized recipients.
* Avoid exposing confidential data.
* Validate room membership.
* Avoid trusting client subscription requests.
* Apply appropriate data filtering.

A user who can connect to a WebSocket server should not automatically be able to access every event published by that server.

# 🗁 Event Testing

Event-driven WebSocket applications require tests for both message processing and connection behavior.

Useful testing scenarios include:

* Valid event processing.
* Unknown event types.
* Invalid payloads.
* Unauthorized operations.
* Multiple simultaneous clients.
* Targeted event delivery.
* Room broadcasting.
* Duplicate commands.
* Event ordering.
* Slow consumers.
* Connection closure during event processing.

Example using Node.js and `ws`:

```javascript
import { WebSocket } from "ws";

const socket = new WebSocket(
  "ws://localhost:3000"
);

socket.on("open", () => {
  socket.send(
    JSON.stringify({
      type: "chat.send",
      payload: {
        roomId: "room-101",
        content: "Hello!",
      },
    })
  );
});

socket.on("message", (data) => {
  const event = JSON.parse(data.toString());

  console.log("Received event:", event);
});
```

Automated tests should control server startup and shutdown and avoid depending on manually running external processes.

# 🗁 Event Architecture Best Practices

* Use consistent event naming.
* Distinguish commands from events.
* Define a stable message envelope.
* Validate incoming payloads.
* Use structured error messages.
* Add correlation IDs when request-response matching is needed.
* Use acknowledgements with clearly defined meanings.
* Design for duplicate processing.
* Define ordering requirements explicitly.
* Version message contracts.
* Use rooms or subscriptions for targeted delivery.
* Enforce authorization for every protected operation.
* Control message rates and queue sizes.
* Monitor event throughput and processing failures.
* Keep transport handling separate from business logic.

# 🗁 Practical Exercises

**Exercise: Build an event dispatcher**

Create a reusable event dispatcher that routes messages to registered handlers.

**Exercise: Design a message envelope**

Define a consistent JSON message format with `type`, `payload`, and `metadata`.

**Exercise: Implement chat events**

Create commands and events for sending, receiving, editing, and deleting chat messages.

**Exercise: Implement acknowledgements**

Return an acknowledgement for successfully processed commands and structured errors for rejected commands.

**Exercise: Add correlation IDs**

Associate responses with their originating requests.

**Exercise: Implement rooms**

Allow users to join and leave chat rooms and receive room-specific events.

**Exercise: Add validation**

Use Zod to validate incoming message payloads.

**Exercise: Prevent duplicate processing**

Introduce message IDs and implement duplicate detection for important commands.

**Exercise: Implement event versioning**

Support two versions of a message contract without breaking older clients.

**Exercise: Test targeted delivery**

Connect multiple clients and verify that private events reach only their intended recipients.

# 🗁 Key Takeaways

* WebSocket events represent meaningful application-level occurrences.
* WebSocket messages are the transport units used to carry application data.
* Commands request operations, while events describe accepted outcomes or occurrences.
* Consistent event names and message envelopes simplify communication.
* Event dispatchers separate message routing from application logic.
* Acknowledgements should clearly identify the processing stage they represent.
* Correlation IDs connect requests and responses.
* Validation is essential because WebSocket messages are untrusted input.
* Event IDs and idempotent processing help prevent duplicate operations.
* Sequence numbers can help detect missing or out-of-order events.
* Versioned message contracts support application evolution.
* Rooms and subscriptions enable targeted event delivery.
* Backpressure management protects applications from excessive message queues.
* Authentication and authorization must apply to individual operations and subscriptions.
* Reliable event processing requires application-level mechanisms beyond the WebSocket transport.

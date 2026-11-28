# WebSocket Basics

WebSocket is a communication protocol that provides a persistent, bidirectional communication channel between a client and a server over a single TCP connection.

Unlike traditional HTTP request-response communication, WebSocket allows both sides to send messages independently after the connection is established.

This makes WebSocket useful for applications that require real-time communication, including:

* Chat applications.
* Live notifications.
* Multiplayer games.
* Real-time dashboards.
* Collaborative editors.
* Live tracking systems.
* Trading platforms.
* Monitoring applications.

For example, in a traditional HTTP-based chat application, the client may repeatedly request new messages from the server.

With WebSocket, the server can push new messages to connected clients immediately when they become available.

# 🗁 What Is WebSocket?

WebSocket is a standardized protocol defined by RFC 6455.

It provides a full-duplex communication channel over a single TCP connection.

**Full-duplex communication** means both endpoints can send and receive data independently.

```text
          WebSocket Connection

        Client              Server
          |                    |
          |------ Message ---->|
          |                    |
          |<----- Message -----|
          |                    |
          |------ Message ---->|
          |                    |
          |<----- Message -----|
          |                    |
```

After the connection is established:

* The client can send messages to the server.
* The server can send messages to the client.
* Both sides can communicate without creating a new connection for every message.
* The connection remains open until it is closed or interrupted.

WebSocket is particularly useful when an application needs frequent communication in both directions.

# 🗁 HTTP vs WebSocket

HTTP and WebSocket serve different communication requirements.

| Feature | HTTP | WebSocket |
| --- | --- | --- |
| Communication | Request-response | Bidirectional |
| Connection behavior | Usually independent requests over reusable connections | Persistent connection |
| Server-initiated messages | Requires additional mechanisms | Supported directly |
| Protocol | HTTP | WebSocket |
| Typical use | APIs and document retrieval | Real-time communication |
| Message exchange | HTTP requests and responses | WebSocket frames |

Traditional HTTP request-response:

```text
Client                    Server
  |                          |
  |------ HTTP Request ----->|
  |                          |
  |<----- HTTP Response -----|
  |                          |
  |------ HTTP Request ----->|
  |                          |
  |<----- HTTP Response -----|
```

WebSocket communication:

```text
Client                    Server
  |                          |
  |---- Connection Setup --->|
  |<--- Connection Ready ----|
  |                          |
  |------ Message ---------->|
  |<----- Message -----------|
  |------ Message ---------->|
  |<----- Message -----------|
  |                          |
  |------ Close ------------>|
```

HTTP can also support real-time patterns through polling, Server-Sent Events, and other mechanisms. WebSocket is not the only way to implement real-time applications.

# 🗁 WebSocket Architecture

A WebSocket application generally consists of:

* A WebSocket client.
* A WebSocket server.
* A network connection.
* A message-handling layer.
* Application services.
* Optional message brokers or event infrastructure.

Example architecture:

```text
        Browser / Mobile Client
                  |
                  |
             WebSocket
                  |
                  v
           WebSocket Server
                  |
          +-------+-------+
          |               |
          v               v
     Authentication   Message Handler
                          |
                          v
                    Application Service
                          |
                    +-----+-----+
                    |           |
                    v           v
                 Database   Event Broker
```

The WebSocket server handles connection management and message transport.

Application services handle business operations such as sending messages, updating records, and processing notifications.

Keeping transport handling separate from business logic makes the application easier to maintain and scale.

# 🗁 WebSocket URLs

WebSocket uses dedicated URL schemes.

| Scheme | Description |
| --- | --- |
| `ws://` | WebSocket without transport-level TLS |
| `wss://` | WebSocket over TLS |

Example:

```text
ws://localhost:3000
```

Secure example:

```text
wss://api.example.com/ws
```

In production applications, `wss://` should normally be used to protect communication with TLS.

The WebSocket URL may also include a path:

```text
wss://api.example.com/realtime
```

The path identifies the endpoint that handles WebSocket connections.

# 🗁 WebSocket Handshake

A WebSocket connection typically begins with an HTTP opening handshake.

The client sends an HTTP request asking the server to upgrade the connection to WebSocket.

Example request:

```http
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

Important headers:

| Header | Purpose |
| --- | --- |
| `Upgrade` | Requests a protocol upgrade |
| `Connection` | Indicates connection upgrade intent |
| `Sec-WebSocket-Key` | Provides a client-generated handshake value |
| `Sec-WebSocket-Version` | Specifies the WebSocket protocol version |
| `Origin` | Identifies the initiating origin in browser-based requests |

The server validates the request and responds with an HTTP switching-protocols response.

Example response:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

The `101 Switching Protocols` response indicates that the protocol upgrade was accepted.

After the handshake succeeds, communication continues using WebSocket frames rather than ordinary HTTP request-response messages.

# 🗁 How the WebSocket Handshake Works

The handshake follows these steps:

* The client creates a WebSocket connection request.
* The request includes the required upgrade headers.
* The server validates the handshake.
* The server calculates the `Sec-WebSocket-Accept` value.
* The server responds with `101 Switching Protocols`.
* The connection transitions to WebSocket communication.
* Both endpoints can exchange WebSocket frames.

The `Sec-WebSocket-Accept` value is calculated by taking the client's `Sec-WebSocket-Key`, appending the WebSocket GUID defined by the protocol, calculating a SHA-1 hash, and encoding the result with Base64.

This mechanism helps verify that the server understands the WebSocket handshake. It is not an authentication mechanism.

# 🗁 WebSocket Frames

After the handshake, WebSocket messages are transmitted using frames.

A frame is the protocol-level unit used to transport WebSocket data.

WebSocket defines several frame types.

| Frame type | Opcode | Purpose |
| --- | ---: | --- |
| Continuation | `0x0` | Continues a fragmented message |
| Text | `0x1` | Carries UTF-8 text data |
| Binary | `0x2` | Carries binary data |
| Close | `0x8` | Starts connection closure |
| Ping | `0x9` | Requests a Pong response |
| Pong | `0xA` | Responds to Ping |

A WebSocket message may consist of one frame or multiple fragments.

For example, a large message can be split into several frames and reassembled by the receiving endpoint.

Applications usually work with complete messages rather than manually managing frame boundaries.

# 🗁 Text and Binary Messages

WebSocket supports both text and binary messages.

**Text messages**

Text messages contain valid UTF-8 data.

Example JSON message:

```json
{
  "type": "chat.message",
  "payload": {
    "content": "Hello!"
  }
}
```

Text messages are commonly used for structured application data.

**Binary messages**

Binary messages carry raw binary data.

Common use cases include:

* Images.
* Audio.
* Video chunks.
* Binary application protocols.
* Encoded sensor data.

The browser WebSocket API can receive binary data as either a `Blob` or an `ArrayBuffer`, depending on the `binaryType` setting.

Example:

```javascript
const socket = new WebSocket("wss://example.com/ws");

socket.binaryType = "arraybuffer";

socket.addEventListener("message", (event) => {
  if (event.data instanceof ArrayBuffer) {
    console.log("Received binary data");
  }
});
```

Choose text or binary messages according to the application's data format and performance requirements.

# 🗁 Browser WebSocket API

Modern browsers provide a native WebSocket API.

Create a connection:

```javascript
const socket = new WebSocket(
  "wss://example.com/ws"
);
```

The constructor initiates the connection.

The connection is asynchronous, so the application should wait for the connection to open before sending messages.

# 🗁 WebSocket Connection Events

The browser WebSocket API provides several important events.

| Event | Description |
| --- | --- |
| `open` | Connection established |
| `message` | Message received |
| `error` | Connection or communication error |
| `close` | Connection closed |

Example:

```javascript
const socket = new WebSocket(
  "wss://example.com/ws"
);

socket.addEventListener("open", () => {
  console.log("Connected");
});

socket.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});

socket.addEventListener("error", (event) => {
  console.error("WebSocket error:", event);
});

socket.addEventListener("close", (event) => {
  console.log("Connection closed:", event.code);
});
```

These events allow the application to respond to connection lifecycle changes.

# 🗁 Sending Messages

Use the `send()` method to transmit data through an open WebSocket connection.

Example:

```javascript
const socket = new WebSocket(
  "wss://example.com/ws"
);

socket.addEventListener("open", () => {
  socket.send("Hello server!");
});
```

Sending JSON:

```javascript
const message = {
  type: "chat.message",
  payload: {
    content: "Hello!",
  },
};

socket.addEventListener("open", () => {
  socket.send(JSON.stringify(message));
});
```

The receiver can parse the JSON message:

```javascript
socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  console.log(message.type);
  console.log(message.payload);
});
```

Always validate received messages before using their contents.

# 🗁 WebSocket Ready States

The browser WebSocket API exposes the connection state through `readyState`.

| Constant | Value | Meaning |
| --- | ---: | --- |
| `CONNECTING` | `0` | Connection is being established |
| `OPEN` | `1` | Connection is open |
| `CLOSING` | `2` | Connection is closing |
| `CLOSED` | `3` | Connection is closed |

Example:

```javascript
if (socket.readyState === WebSocket.OPEN) {
  socket.send("Hello server!");
}
```

A reusable helper can prevent sending messages through a connection that is not ready:

```javascript
function sendMessage(socket, message) {
  if (socket.readyState !== WebSocket.OPEN) {
    throw new Error("WebSocket connection is not open");
  }

  socket.send(JSON.stringify(message));
}
```

# 🗁 Closing a WebSocket Connection

Use `close()` to begin closing a WebSocket connection.

```javascript
socket.close();
```

You can provide a close code and reason:

```javascript
socket.close(1000, "Normal closure");
```

The close method begins the closing handshake. It does not necessarily terminate the connection immediately.

The browser eventually emits a `close` event when the connection has closed.

# 🗁 WebSocket Close Codes

WebSocket defines standard close codes.

| Code | Meaning |
| ---: | --- |
| `1000` | Normal closure |
| `1001` | Going away |
| `1002` | Protocol error |
| `1003` | Unsupported data |
| `1007` | Invalid frame payload data |
| `1008` | Policy violation |
| `1009` | Message too big |
| `1011` | Unexpected server condition |

Some values are reserved and must not be sent as ordinary application close codes.

For application-defined close codes, the valid range is generally `3000` through `4999`, subject to the protocol's rules.

Close codes help applications understand why a connection was terminated.

# 🗁 Ping and Pong

WebSocket defines Ping and Pong control frames.

**Ping**

A Ping frame requests a response from the other endpoint.

**Pong**

A Pong frame responds to a Ping frame.

These frames can help determine whether a connection is still responsive.

Example communication:

```text
Client                    Server
  |                          |
  |--------- Ping ---------->|
  |                          |
  |<-------- Pong -----------|
  |                          |
```

Control frames have protocol-defined behavior, including size restrictions.

The browser's native WebSocket API does not expose methods for directly sending Ping or Pong frames. Browser implementations handle protocol-level responses.

WebSocket server libraries commonly provide Ping/Pong support for connection health monitoring.

# 🗁 WebSocket vs Polling

Polling is a technique in which the client repeatedly sends HTTP requests to check whether new data is available.

**Traditional polling**

```text
Client                    Server
  |------ Request --------->|
  |<----- Response ---------|
  |                          |
  |------ Request --------->|
  |<----- Response ---------|
  |                          |
  |------ Request --------->|
  |<----- Response ---------|
```

This can generate unnecessary requests when no new data exists.

**WebSocket**

```text
Client                    Server
  |------ Connect --------->|
  |<----- Connected --------|
  |                          |
  |<----- New Event --------|
  |<----- New Event --------|
  |------ Message ---------->|
```

The server can deliver events when they occur without waiting for another polling request.

| Feature | Polling | WebSocket |
| --- | --- | --- |
| Communication | Client requests repeatedly | Bidirectional |
| Server push | Indirect | Direct |
| Connection | Repeated HTTP requests | Persistent |
| Idle network traffic | Depends on polling interval | Usually lower |
| Implementation | Relatively simple | Requires connection management |
| Best use | Periodic updates | Frequent real-time communication |

Polling can still be appropriate for applications that need occasional updates and do not justify maintaining persistent connections.

# 🗁 WebSocket vs Server-Sent Events

Server-Sent Events (SSE) provide a persistent HTTP connection for server-to-client event streaming.

WebSocket provides bidirectional communication.

| Feature | WebSocket | SSE |
| --- | --- | --- |
| Communication | Bidirectional | Server to client |
| Transport | WebSocket | HTTP |
| Data | Text and binary | Text-based event stream |
| Browser API | `WebSocket` | `EventSource` |
| Client-to-server messages | Supported | Separate HTTP requests |
| Typical use | Chat and interactive applications | Notifications and live feeds |

Choose WebSocket when both client and server need to send messages over the same connection.

Choose SSE when the application mainly needs server-pushed updates.

# 🗁 WebSocket Server in Node.js

Node.js can implement WebSocket servers using third-party libraries.

A commonly used lightweight library is `ws`.

Install it:

```bash
npm install ws
```

Create a WebSocket server:

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

server.on("connection", (socket) => {
  console.log("Client connected");

  socket.on("message", (data) => {
    const message = data.toString();

    console.log("Received:", message);

    socket.send(`Server received: ${message}`);
  });

  socket.on("close", () => {
    console.log("Client disconnected");
  });

  socket.on("error", (error) => {
    console.error("Socket error:", error);
  });
});

console.log("WebSocket server running on port 3000");
```

The server:

* Listens for incoming connections.
* Handles messages from connected clients.
* Sends responses through the same connection.
* Detects connection closure.
* Handles socket errors.

This is a basic example. Production servers also need authentication, validation, connection limits, heartbeat handling, and graceful shutdown.

# 🗁 Broadcasting Messages

A WebSocket server can broadcast a message to multiple connected clients.

Example:

```javascript
import { WebSocketServer, WebSocket } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

server.on("connection", (socket) => {
  socket.on("message", (data) => {
    for (const client of server.clients) {
      if (client.readyState === WebSocket.OPEN) {
        client.send(data.toString());
      }
    }
  });
});
```

This example sends every incoming message to every connected client.

It is useful for demonstrating broadcasting, but real applications should not broadcast private messages indiscriminately.

Use rooms, channels, subscriptions, or authorization-aware routing when different clients should receive different events.

# 🗁 WebSocket Message Format

A consistent message format makes real-time applications easier to maintain.

A common approach is to use JSON messages containing a message type and payload.

Example:

```json
{
  "type": "chat.message",
  "payload": {
    "roomId": "room-101",
    "content": "Hello everyone!"
  }
}
```

Another event:

```json
{
  "type": "notification.created",
  "payload": {
    "id": "notification-101",
    "message": "Your order has been shipped"
  }
}
```

A message format may also include:

* Event identifier.
* Timestamp.
* Request or correlation identifier.
* Schema version.
* Sender identifier.
* Error information.

Define and document the message contract so that clients and servers interpret events consistently.

# 🗁 WebSocket Security Fundamentals

WebSocket connections require the same careful security design as other network-facing application endpoints.

Important practices include:

**Use TLS**

Use `wss://` in production to encrypt data in transit.

**Validate origins**

Browser-based WebSocket servers should validate the `Origin` header against an explicit allowlist.

The `Origin` header is not an authentication credential, and non-browser clients can often supply their own value.

**Authenticate clients**

Verify the identity of connecting clients using a suitable authentication mechanism.

**Authorize messages**

A successful connection does not mean every message or resource is accessible.

Enforce permissions for individual operations.

**Validate message payloads**

Validate message structure, types, sizes, and business rules.

**Prevent abuse**

Apply connection limits, message-rate limits, and payload-size limits.

**Avoid sensitive logging**

Do not log authentication tokens, passwords, or sensitive message contents unnecessarily.

**Protect against cross-site WebSocket hijacking**

Browser cookies may be sent during a WebSocket handshake. Validate origins and use appropriate cookie protections and authentication design.

# 🗁 WebSocket Limitations

WebSocket provides useful real-time capabilities, but it introduces operational complexity.

Common limitations include:

* Persistent connections consume server resources.
* Connection state must be managed.
* Network interruptions require reconnection logic.
* Load balancers must support connection upgrades.
* Horizontal scaling may require shared event infrastructure.
* Message delivery is not automatically durable.
* Backpressure must be considered.
* Authentication and authorization need careful design.
* Deployment and graceful shutdown require connection management.

WebSocket itself does not guarantee that every application message will be delivered exactly once.

Applications that require reliable event processing need additional mechanisms such as acknowledgements, persistent queues, identifiers, retries, and deduplication.

# 🗁 WebSocket Best Practices

* Use WebSocket for communication that genuinely benefits from real-time bidirectional messaging.
* Prefer `wss://` in production.
* Validate browser origins.
* Authenticate clients and authorize individual operations.
* Define a consistent message format.
* Validate every incoming message.
* Set reasonable message-size limits.
* Limit connections and message rates.
* Handle connection errors and closure.
* Implement heartbeat checks where appropriate.
* Design reconnection behavior.
* Avoid broadcasting private events to unauthorized clients.
* Use a shared event system when scaling across multiple server instances.
* Monitor connection counts, message throughput, and error rates.
* Plan for graceful server shutdown.
* Do not assume WebSocket provides durable or exactly-once message delivery.

# 🗁 Practical Exercises

**Exercise: Create a WebSocket connection**

Use the browser WebSocket API to connect to a local Node.js WebSocket server.

Display connection status in the browser.

**Exercise: Send and receive messages**

Build a simple interface that sends text messages to the server and displays responses.

**Exercise: Broadcast messages**

Connect multiple browser clients and broadcast messages to connected users.

**Exercise: Introduce structured messages**

Replace plain text messages with JSON objects containing a `type` and `payload`.

**Exercise: Add connection status**

Display connecting, connected, closing, and disconnected states.

**Exercise: Implement graceful closure**

Allow users to close their connection and display the server's close code and reason.

**Exercise: Add heartbeat monitoring**

Implement server-side Ping/Pong handling and remove clients that stop responding.

**Exercise: Add security controls**

Validate origins, authenticate connections, validate messages, and enforce message-size limits.

# 🗁 Key Takeaways

* WebSocket is a protocol for persistent, bidirectional communication.
* It is standardized by RFC 6455.
* WebSocket begins with an HTTP opening handshake.
* A successful handshake returns `101 Switching Protocols`.
* `ws://` is the non-TLS scheme, while `wss://` uses TLS.
* WebSocket transmits data through frames and supports text and binary messages.
* The browser provides a native `WebSocket` API.
* Important browser events include `open`, `message`, `error`, and `close`.
* WebSocket supports Ping and Pong control frames.
* WebSocket is different from HTTP polling and Server-Sent Events.
* Node.js can implement WebSocket servers using libraries such as `ws`.
* Production applications need authentication, authorization, validation, reconnection, and resource management.
* WebSocket does not automatically guarantee durable or exactly-once message delivery.

# WebSocket

WebSocket is a communication protocol that enables persistent, bidirectional communication between a client and a server over a single TCP connection.

Unlike traditional HTTP communication, where the client typically sends a request and receives a response, WebSocket allows both sides to send messages independently after the connection is established.

WebSocket is commonly used for applications that require real-time communication.

Common use cases include:

* Real-time chat applications.
* Live notifications.
* Multiplayer games.
* Collaborative editors.
* Live dashboards.
* Financial market updates.
* Real-time tracking systems.
* Interactive applications.

# 🗁 Understanding WebSocket

Traditional HTTP communication generally follows a request-response model.

```text
Client                  Server
  │                        │
  │──── HTTP Request ─────►│
  │                        │
  │◄─── HTTP Response ─────│
  │                        │
```

If the client needs updated information, it usually sends another request.

WebSocket establishes a persistent connection that allows communication in both directions.

```text
Client                  Server
  │                        │
  │──── Handshake ────────►│
  │◄── Handshake Response ─│
  │                        │
  │◄════ WebSocket ═══════►│
  │                        │
  │──── Message ──────────►│
  │◄──── Message ──────────│
  │──── Message ──────────►│
  │◄──── Message ──────────│
  │                        │
  │──── Close Connection ─►│
```

Once established, either endpoint can send messages without waiting for the other endpoint to initiate a request.

# 🗁 WebSocket Protocol

WebSocket is standardized by RFC 6455.

It uses these URL schemes:

| Scheme | Description |
| --- | --- |
| `ws://` | WebSocket over an unencrypted connection. |
| `wss://` | WebSocket over TLS encryption. |

Examples:

```text
ws://example.com/socket
wss://example.com/socket
```

Use `wss://` for production applications.

WebSocket communication typically starts with an HTTP-based opening handshake and then switches to the WebSocket protocol.

# 🗁 WebSocket vs HTTP

| Feature | HTTP | WebSocket |
| --- | --- | --- |
| Communication | Request-response | Bidirectional |
| Connection | Depends on HTTP version and connection reuse | Persistent after handshake |
| Data exchange | Client initiates requests | Either side can initiate messages |
| Server push | Requires mechanisms such as SSE, polling, or other features | Native bidirectional messaging |
| Typical use | APIs and document retrieval | Real-time communication |
| Protocol | HTTP | WebSocket |

WebSocket is not a replacement for HTTP.

Most applications use HTTP for ordinary API operations and WebSocket for functionality that benefits from persistent, bidirectional communication.

# 🗁 WebSocket Handshake

A WebSocket connection begins with an opening handshake.

For the traditional HTTP/1.1 handshake, the client sends an HTTP request containing upgrade-related headers.

Example request:

```http
GET /socket HTTP/1.1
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
| `Upgrade` | Requests switching to the WebSocket protocol. |
| `Connection` | Indicates that the connection is being upgraded. |
| `Sec-WebSocket-Key` | Provides a random handshake key. |
| `Sec-WebSocket-Version` | Specifies the WebSocket protocol version. |
| `Origin` | Identifies the origin initiating the connection. |

A successful traditional HTTP/1.1 handshake returns:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

The `Sec-WebSocket-Accept` value is calculated from the client's key and a predefined WebSocket GUID.

After the handshake succeeds, communication continues using WebSocket frames.

HTTP/2 and HTTP/3 support WebSocket through their respective extended CONNECT mechanisms rather than the HTTP/1.1 `101 Switching Protocols` mechanism.

# 🗁 Creating a WebSocket Connection

Browsers provide the WebSocket API through the `WebSocket` constructor.

```javascript
const socket = new WebSocket("wss://example.com/socket");
```

The constructor creates a connection attempt.

The connection is asynchronous, so you should listen for lifecycle events before sending application messages.

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  console.log("WebSocket connected.");
});
```

# 🗁 WebSocket Ready States

A WebSocket connection has four possible ready states.

| Constant | Value | Description |
| --- | ---: | --- |
| `CONNECTING` | 0 | Connection is being established. |
| `OPEN` | 1 | Connection is ready for communication. |
| `CLOSING` | 2 | Connection is closing. |
| `CLOSED` | 3 | Connection is closed or could not be established. |

Check the current state:

```javascript
console.log(socket.readyState);
```

You can also compare it with the built-in constants:

```javascript
if (socket.readyState === WebSocket.OPEN) {
  console.log("Connection is ready.");
}
```

# 🗁 WebSocket Events

The browser WebSocket API provides events for managing the connection.

| Event | Purpose |
| --- | --- |
| `open` | Fires when the connection is established. |
| `message` | Fires when a message is received. |
| `error` | Fires when a connection error occurs. |
| `close` | Fires when the connection closes. |

Example:

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  console.log("Connected.");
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

# 🗁 Sending Messages

Use `send()` to transmit data through an open WebSocket connection.

```javascript
const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  socket.send("Hello Server!");
});
```

You can send several types of data:

* Strings.
* `Blob` objects.
* `ArrayBuffer` objects.
* Typed array views.

Example:

```javascript
socket.addEventListener("open", () => {
  socket.send("Hello");

  socket.send(
    JSON.stringify({
      type: "message",
      text: "Hello from client!",
    })
  );
});
```

WebSocket does not automatically serialize JavaScript objects into JSON.

Use `JSON.stringify()` when sending structured application data as text.

Calling `send()` while the connection is not open can throw an `InvalidStateError`.

Always check the connection state before sending.

```javascript
function sendMessage(socket, message) {
  if (socket.readyState === WebSocket.OPEN) {
    socket.send(JSON.stringify(message));
  } else {
    console.error("WebSocket is not connected.");
  }
}
```

# 🗁 Receiving Messages

Listen for the `message` event to receive server messages.

```javascript
socket.addEventListener("message", (event) => {
  console.log(event.data);
});
```

The received data can have different types depending on what the server sends.

For text messages:

```javascript
socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  console.log(message);
});
```

For binary messages, the browser can expose the data as a `Blob` or `ArrayBuffer`.

By default, `binaryType` is `"blob"`.

You can request binary data as an `ArrayBuffer`:

```javascript
socket.binaryType = "arraybuffer";

socket.addEventListener("message", (event) => {
  console.log(event.data);
});
```

# 🗁 JSON-Based Communication

Most application-level WebSocket protocols use JSON messages to exchange structured data.

For example:

```javascript
const message = {
  type: "chat",
  username: "John",
  text: "Hello everyone!",
  timestamp: Date.now(),
};

socket.send(JSON.stringify(message));
```

The server can parse the JSON and process the message.

```javascript
socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  switch (message.type) {
    case "chat":
      console.log(message.username, message.text);
      break;

    case "notification":
      console.log("New notification:", message);
      break;

    default:
      console.log("Unknown message type.");
  }
});
```

Define a consistent message structure between the client and server.

# 🗁 Closing a WebSocket Connection

Use `close()` to close a WebSocket connection.

```javascript
socket.close();
```

You can provide a close code and a reason:

```javascript
socket.close(1000, "Communication completed.");
```

Common WebSocket close codes include:

| Code | Meaning |
| --- | --- |
| `1000` | Normal closure. |
| `1001` | Going away. |
| `1002` | Protocol error. |
| `1003` | Unsupported data. |
| `1007` | Invalid frame payload data. |
| `1008` | Policy violation. |
| `1009` | Message too large. |
| `1011` | Unexpected server error. |

Some close codes are reserved and cannot be supplied directly through the browser's `close()` method.

Listen for the close event:

```javascript
socket.addEventListener("close", (event) => {
  console.log("Code:", event.code);
  console.log("Reason:", event.reason);
  console.log("Clean:", event.wasClean);
});
```

The `wasClean` property indicates whether the connection closed cleanly according to the protocol.

# 🗁 Handling Connection Errors

WebSocket errors can occur because of:

* Network failures.
* Server unavailability.
* TLS problems.
* Invalid handshake responses.
* Connection interruptions.
* Browser security restrictions.

Listen for the `error` event:

```javascript
socket.addEventListener("error", (event) => {
  console.error("WebSocket connection error:", event);
});
```

The browser intentionally exposes limited diagnostic details through this event.

For more detailed troubleshooting, inspect the Network panel and server logs.

# 🗁 Automatic Reconnection

A WebSocket connection can close unexpectedly.

Applications that require persistent communication should implement a reconnection strategy.

A simple implementation:

```javascript
let socket;

function connectWebSocket() {
  socket = new WebSocket("wss://example.com/socket");

  socket.addEventListener("open", () => {
    console.log("Connected.");
  });

  socket.addEventListener("message", (event) => {
    console.log("Message:", event.data);
  });

  socket.addEventListener("close", () => {
    console.log("Disconnected. Reconnecting...");

    setTimeout(connectWebSocket, 3000);
  });

  socket.addEventListener("error", () => {
    console.error("Connection error.");

    socket.close();
  });
}

connectWebSocket();
```

This is a basic example, not a complete production reconnection system.

A robust implementation should consider:

* Exponential backoff.
* Randomized retry delays, known as jitter.
* Maximum retry limits.
* Connection state management.
* Authentication renewal.
* Application visibility and network conditions.
* Whether a closure is intentional.
* Restoring subscriptions after reconnecting.

# 🗁 Exponential Backoff

Repeatedly reconnecting at a fixed interval can overload a server when many clients disconnect simultaneously.

Exponential backoff increases the delay between retry attempts.

For example:

```javascript
let retryCount = 0;

function getRetryDelay() {
  const baseDelay = 1000;
  const maxDelay = 30000;

  const delay = Math.min(
    baseDelay * 2 ** retryCount,
    maxDelay
  );

  return delay + Math.random() * 1000;
}

function scheduleReconnect() {
  const delay = getRetryDelay();

  retryCount++;

  setTimeout(connectWebSocket, delay);
}

function connectWebSocket() {
  const socket = new WebSocket("wss://example.com/socket");

  socket.addEventListener("open", () => {
    retryCount = 0;
  });

  socket.addEventListener("close", () => {
    scheduleReconnect();
  });
}
```

This example demonstrates the backoff calculation. A production implementation should also prevent duplicate connection attempts and distinguish expected closures from unexpected failures.

# 🗁 Ping and Pong Frames

WebSocket defines Ping and Pong control frames.

They are useful for checking whether the connection is still responsive.

* Ping is sent to request a response.
* Pong is used to respond to Ping.
* A Pong response can indicate that the remote endpoint is reachable.

Browsers automatically handle protocol-level Ping and Pong frames.

The standard browser WebSocket API does not expose methods for sending Ping frames directly.

Applications sometimes implement their own heartbeat messages using ordinary application messages.

Example:

```javascript
socket.send(JSON.stringify({
  type: "ping",
}));
```

The server can respond:

```javascript
{
  "type": "pong"
}
```

Application-level heartbeats can help detect stale connections, especially when combined with server-side timeouts.

# 🗁 WebSocket Buffering and Backpressure

The browser WebSocket API does not provide automatic application-level backpressure.

If messages arrive faster than the application can process them, memory usage can grow.

The `bufferedAmount` property reports the number of bytes queued by `send()` but not yet transmitted.

```javascript
console.log(socket.bufferedAmount);
```

You can use it to avoid sending too much data at once.

```javascript
function sendLargeMessage(socket, message) {
  const MAX_BUFFER_SIZE = 1024 * 1024;

  if (socket.readyState !== WebSocket.OPEN) {
    return;
  }

  if (socket.bufferedAmount > MAX_BUFFER_SIZE) {
    console.warn("WebSocket send buffer is full.");
    return;
  }

  socket.send(message);
}
```

For applications that require more explicit stream backpressure, consider the WebSocketStream API where supported.

# 🗁 WebSocket Security

WebSocket applications require careful security design.

Important considerations:

**Use WSS**

Use encrypted WebSocket connections in production.

```javascript
const socket = new WebSocket("wss://example.com/socket");
```

**Validate the Origin**

Servers should validate the `Origin` header during the handshake to prevent unauthorized browser origins from establishing connections.

**Authenticate Connections**

Use an appropriate authentication mechanism and verify authorization for each operation.

**Validate Incoming Messages**

Never trust messages received from clients.

Validate message types, sizes, structure, and permissions on the server.

**Protect Against Cross-Site WebSocket Hijacking**

Cookie-based authentication can introduce Cross-Site WebSocket Hijacking risks.

Use strict Origin validation and appropriate cookie settings.

**Apply Rate Limits**

Limit message frequency and payload sizes to reduce abuse and resource exhaustion.

**Avoid Exposing Secrets**

Do not place sensitive credentials in WebSocket URLs because URLs may be recorded in logs and monitoring systems.

# 🗁 WebSocket Performance Considerations

WebSocket provides persistent communication, but performance depends on application design.

Consider these practices:

* Keep messages reasonably small.
* Avoid unnecessary serialization.
* Use binary messages for suitable binary workloads.
* Avoid sending excessive updates.
* Implement message batching where appropriate.
* Monitor `bufferedAmount`.
* Handle slow consumers.
* Use heartbeat messages when needed.
* Reconnect with exponential backoff and jitter.
* Clean up event listeners and connections.
* Consider connection limits and server resource consumption.

# 🗁 Practical Example: Real-Time Chat

A simple browser chat client can use WebSocket to send and receive messages.

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>WebSocket Chat</title>
</head>
<body>
  <h1>WebSocket Chat</h1>

  <div id="messages"></div>

  <form id="chat-form">
    <input id="message-input" type="text" required>
    <button type="submit">Send</button>
  </form>

  <script src="./app.js"></script>
</body>
</html>
```

**app.js**

```javascript
const messages = document.querySelector("#messages");
const form = document.querySelector("#chat-form");
const input = document.querySelector("#message-input");

const socket = new WebSocket("wss://example.com/chat");

socket.addEventListener("open", () => {
  console.log("Connected to chat server.");
});

socket.addEventListener("message", (event) => {
  const message = JSON.parse(event.data);

  const item = document.createElement("p");

  item.textContent = `${message.username}: ${message.text}`;

  messages.appendChild(item);
});

socket.addEventListener("close", () => {
  console.log("Disconnected from chat server.");
});

socket.addEventListener("error", (event) => {
  console.error("WebSocket error:", event);
});

form.addEventListener("submit", (event) => {
  event.preventDefault();

  if (socket.readyState !== WebSocket.OPEN) {
    console.error("Chat connection is not available.");
    return;
  }

  const message = {
    type: "chat",
    text: input.value,
  };

  socket.send(JSON.stringify(message));

  input.value = "";
});
```

This example demonstrates the browser client. A compatible WebSocket server must implement the `/chat` endpoint, handle authentication and message validation, and broadcast chat messages to connected clients.

# 🗁 WebSocket vs Server-Sent Events

WebSocket and Server-Sent Events are both useful for real-time web applications, but they have different communication models.

| Feature | WebSocket | Server-Sent Events |
| --- | --- | --- |
| Communication | Bidirectional | Server to client |
| Protocol | WebSocket | HTTP |
| Persistent connection | Yes | Yes |
| Client-to-server messages | Supported | Requires separate HTTP requests |
| Automatic reconnection | Application-managed | Built into EventSource |
| Binary data | Supported | Text-based event stream |
| Typical use | Chat and multiplayer applications | Live feeds and notifications |

Use WebSocket when both client and server need to exchange messages continuously.

Use Server-Sent Events when the server primarily needs to push updates to the client.

# 🗁 Best Practices

* Prefer `wss://` for production communication.
* Handle connection lifecycle events.
* Check `readyState` before sending.
* Implement appropriate reconnection logic.
* Use exponential backoff with jitter.
* Validate all incoming messages.
* Authenticate connections and authorize operations.
* Validate request origins on the server.
* Implement heartbeat mechanisms when needed.
* Monitor outgoing buffered data.
* Avoid unnecessarily large messages.
* Close connections when they are no longer required.
* Use structured message formats.
* Handle server-side connection cleanup.

# 🗁 Summary

WebSocket is a bidirectional communication protocol that enables persistent client-server communication.

Its major capabilities include:

* Establishing persistent connections.
* Sending messages from client to server.
* Receiving messages from server to client.
* Supporting text and binary data.
* Enabling real-time application updates.
* Maintaining communication without repeated HTTP request-response cycles.

WebSocket is an essential technology for applications such as chat systems, collaborative tools, live dashboards, and multiplayer games.

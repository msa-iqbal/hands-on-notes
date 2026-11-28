# WebSocket Connections

A WebSocket connection is a persistent communication channel established between a client and a server.

Unlike ordinary HTTP request-response communication, a WebSocket connection remains open so both endpoints can exchange messages independently.

Managing WebSocket connections correctly is essential for building reliable real-time applications.

Connection management includes:

* Establishing connections.
* Handling connection lifecycle events.
* Tracking connected clients.
* Managing connection state.
* Handling disconnections.
* Cleaning up resources.
* Detecting inactive connections.
* Supporting multiple concurrent connections.
* Managing server shutdown.

This document explores how WebSocket connections work and how to manage them using Node.js and the `ws` library.

# 🗁 WebSocket Connection Lifecycle

A WebSocket connection passes through several stages.

```text
Client                  Server
  |                        |
  |---- Handshake Request->|
  |                        |
  |<--- 101 Switching -----|
  |                        |
  |       CONNECTED        |
  |                        |
  |------ Message -------->|
  |<----- Message ---------|
  |                        |
  |       CLOSING          |
  |                        |
  |------ Close ---------->|
  |<----- Close -----------|
  |                        |
  |        CLOSED          |
```

The lifecycle can be divided into these stages:

* **Connecting:** The client attempts to establish a connection.
* **Open:** The handshake succeeds and communication becomes available.
* **Communication:** Both endpoints exchange messages.
* **Closing:** One endpoint begins the closing handshake.
* **Closed:** The connection has been terminated.

Understanding these stages helps prevent invalid operations and resource leaks.

# 🗁 Connection Establishment

The client establishes a WebSocket connection using the browser's native `WebSocket` constructor.

```javascript
const socket = new WebSocket(
  "ws://localhost:3000"
);
```

The constructor initiates the connection but does not mean that the connection is immediately ready.

The browser performs the opening handshake asynchronously.

Listen for the `open` event:

```javascript
socket.addEventListener("open", () => {
  console.log("WebSocket connected");
});
```

Only send application messages after the connection becomes open.

```javascript
socket.addEventListener("open", () => {
  socket.send("Hello server!");
});
```

# 🗁 Connection State

The browser WebSocket API provides four connection states through the `readyState` property.

| State | Value | Description |
| --- | ---: | --- |
| `CONNECTING` | `0` | Connection is being established |
| `OPEN` | `1` | Connection is available |
| `CLOSING` | `2` | Closing handshake is in progress |
| `CLOSED` | `3` | Connection is closed or could not be established |

Example:

```javascript
function getConnectionState(socket) {
  switch (socket.readyState) {
    case WebSocket.CONNECTING:
      return "Connecting";

    case WebSocket.OPEN:
      return "Connected";

    case WebSocket.CLOSING:
      return "Closing";

    case WebSocket.CLOSED:
      return "Disconnected";

    default:
      return "Unknown";
  }
}
```

The `readyState` property is useful for controlling the application's behavior according to the connection state.

# 🗁 Checking Connection Availability

Before sending a message, check whether the connection is open.

```javascript
function sendMessage(socket, message) {
  if (socket.readyState !== WebSocket.OPEN) {
    console.error("Connection is not available");
    return false;
  }

  socket.send(message);

  return true;
}
```

This prevents attempts to send application data through a connection that is still connecting or already closing.

For JSON messages:

```javascript
function sendJson(socket, message) {
  if (socket.readyState !== WebSocket.OPEN) {
    return false;
  }

  socket.send(JSON.stringify(message));

  return true;
}
```

A production implementation should also consider outgoing message size, queue limits, and the `bufferedAmount` property.

# 🗁 Connection Events

The browser WebSocket API exposes lifecycle events.

**Open event**

Fires when the connection has been established.

```javascript
socket.addEventListener("open", () => {
  console.log("Connected to server");
});
```

**Message event**

Fires when a message is received.

```javascript
socket.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});
```

**Error event**

Indicates that an error occurred during WebSocket communication.

```javascript
socket.addEventListener("error", (event) => {
  console.error("WebSocket error:", event);
});
```

Browser error events expose limited diagnostic information. The accompanying close event may provide additional details.

**Close event**

Fires when the connection closes.

```javascript
socket.addEventListener("close", (event) => {
  console.log("Connection closed");
  console.log("Code:", event.code);
  console.log("Reason:", event.reason);
  console.log("Clean:", event.wasClean);
});
```

The `wasClean` property indicates whether the closing handshake completed cleanly from the browser's perspective.

# 🗁 Creating a WebSocket Server

Node.js does not provide a built-in high-level WebSocket server API.

The `ws` package provides WebSocket server functionality.

Install it:

```bash
npm install ws
```

Create a basic server:

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

server.on("connection", (socket) => {
  console.log("Client connected");

  socket.on("message", (data, isBinary) => {
    const message = isBinary
      ? data
      : data.toString();

    console.log("Received:", message);
  });

  socket.on("close", (code, reason) => {
    console.log("Client disconnected", {
      code,
      reason: reason.toString(),
    });
  });

  socket.on("error", (error) => {
    console.error("Connection error:", error);
  });
});

console.log("WebSocket server listening on port 3000");
```

The server emits a `connection` event whenever a client successfully establishes a WebSocket connection.

The callback receives the connected WebSocket object.

That object represents the individual connection and provides methods and events for managing it.

# 🗁 Tracking Connected Clients

A WebSocket server may need to track active connections.

The `ws` package exposes connected clients through the server's `clients` collection when client tracking is enabled.

Example:

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({
  port: 3000,
  clientTracking: true,
});

server.on("connection", (socket) => {
  console.log(
    "Connected clients:",
    server.clients.size
  );
});
```

The `clients` collection is a `Set` containing connected WebSocket instances.

You can use it to:

* Count active connections.
* Broadcast messages.
* Send server notifications.
* Inspect connection states.
* Close connections during shutdown.

Example:

```javascript
console.log("Active connections:", server.clients.size);
```

For more complex applications, maintain additional metadata in a separate connection registry.

# 🗁 Managing Client Connections

A server may need to associate a connection with application-specific information.

For example:

* User ID.
* Session ID.
* Connection timestamp.
* Subscription list.
* Room membership.
* Authentication status.

A `Map` is useful for maintaining connection metadata.

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

const connections = new Map();

server.on("connection", (socket) => {
  const connectionId = crypto.randomUUID();

  connections.set(connectionId, {
    socket,
    connectedAt: new Date(),
  });

  console.log("Connection created:", connectionId);

  socket.on("close", () => {
    connections.delete(connectionId);

    console.log("Connection removed:", connectionId);
  });
});
```

In this example, every connection receives a unique identifier.

The connection is removed from the registry when it closes.

The cleanup step is important because retaining references to closed connections can cause memory leaks.

# 🗁 Connection Registry Pattern

For larger applications, connection management should be separated from the WebSocket server's event handlers.

A connection manager can provide a centralized interface.

```javascript
export class ConnectionManager {
  constructor() {
    this.connections = new Map();
  }

  add(id, socket, metadata = {}) {
    this.connections.set(id, {
      socket,
      metadata,
      connectedAt: new Date(),
    });
  }

  get(id) {
    return this.connections.get(id);
  }

  remove(id) {
    return this.connections.delete(id);
  }

  get size() {
    return this.connections.size;
  }

  getAll() {
    return [...this.connections.values()];
  }
}
```

Usage:

```javascript
import { WebSocketServer } from "ws";
import { ConnectionManager } from "./connection-manager.js";

const server = new WebSocketServer({
  port: 3000,
});

const manager = new ConnectionManager();

server.on("connection", (socket) => {
  const id = crypto.randomUUID();

  manager.add(id, socket);

  socket.on("close", () => {
    manager.remove(id);
  });
});
```

This pattern separates connection storage from transport event handling.

It also provides a foundation for implementing rooms, user sessions, and connection-aware notifications.

# 🗁 Multiple Connections per User

A user may connect to an application from multiple devices or browser tabs.

For example:

```text
User: user-101

  +--------------------+
  | Desktop Browser    |
  | Connection: A      |
  +--------------------+

  +--------------------+
  | Mobile Browser     |
  | Connection: B      |
  +--------------------+

  +--------------------+
  | Tablet Browser     |
  | Connection: C      |
  +--------------------+
```

A single user can therefore have several active WebSocket connections.

A common approach is to maintain a mapping between user IDs and connection sets.

```javascript
const userConnections = new Map();

function addUserConnection(userId, socket) {
  if (!userConnections.has(userId)) {
    userConnections.set(userId, new Set());
  }

  userConnections.get(userId).add(socket);
}

function removeUserConnection(userId, socket) {
  const connections = userConnections.get(userId);

  if (!connections) {
    return;
  }

  connections.delete(socket);

  if (connections.size === 0) {
    userConnections.delete(userId);
  }
}
```

Send a notification to every active connection belonging to a user:

```javascript
import { WebSocket } from "ws";

function sendToUser(userId, message) {
  const connections = userConnections.get(userId);

  if (!connections) {
    return;
  }

  const payload = JSON.stringify(message);

  for (const socket of connections) {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(payload);
    }
  }
}
```

The user ID must come from a verified authentication process, not from an untrusted message claiming to represent another user.

# 🗁 Connection Cleanup

Every connection consumes server resources.

When a connection closes, associated resources should be released.

Typical cleanup operations include:

* Removing the socket from connection registries.
* Removing room memberships.
* Clearing connection-specific subscriptions.
* Cancelling connection-specific operations.
* Releasing references to buffers and temporary data.
* Clearing heartbeat state.
* Removing user-to-connection mappings.

Example:

```javascript
function registerConnection(socket, connectionId) {
  connections.set(connectionId, socket);

  socket.on("close", () => {
    connections.delete(connectionId);
  });
}
```

Cleanup should be safe to perform even when multiple lifecycle events occur close together.

Avoid creating unnecessary timers or listeners that continue running after a connection closes.

# 🗁 Detecting Disconnected Clients

A network connection may become unavailable without the server immediately receiving a close event.

For example:

* A user loses internet connectivity.
* A laptop enters sleep mode.
* A mobile device switches networks.
* A network router becomes unavailable.
* A proxy silently drops an idle connection.

This creates a situation where the server may temporarily believe that a disconnected client is still connected.

Heartbeat monitoring helps detect these stale connections.

# 🗁 Heartbeat with Ping and Pong

WebSocket defines Ping and Pong control frames.

A server can periodically send Ping frames and expect Pong responses.

The `ws` library provides `ping()` and `pong` event support.

Example:

```javascript
import { WebSocketServer, WebSocket } from "ws";

const server = new WebSocketServer({
  port: 3000,
});

function heartbeat() {
  this.isAlive = true;
}

server.on("connection", (socket) => {
  socket.isAlive = true;

  socket.on("pong", heartbeat);
});

const interval = setInterval(() => {
  for (const socket of server.clients) {
    if (socket.isAlive === false) {
      socket.terminate();
      continue;
    }

    socket.isAlive = false;
    socket.ping();
  }
}, 30_000);

server.on("close", () => {
  clearInterval(interval);
});
```

The process works as follows:

* The server initially marks each connection as alive.
* The server periodically sends a Ping frame.
* The server marks the connection as awaiting a response.
* A Pong response marks the connection as alive again.
* A connection that fails to respond within the monitoring interval is terminated during a subsequent check.

The interval is an example, not a universal production setting. Choose heartbeat timing based on infrastructure timeouts and application requirements.

The heartbeat timer must also be cleared when the server closes.

# 🗁 Graceful Close vs Termination

The `ws` library provides two important connection-ending methods.

**close()**

Begins the WebSocket closing handshake.

```javascript
socket.close(1000, "Normal closure");
```

Use it when the connection can close through the normal protocol process.

**terminate()**

Immediately destroys the underlying connection.

```javascript
socket.terminate();
```

Use it when a connection is unresponsive or cannot be closed reliably through the normal handshake.

| Method | Behavior | Typical use |
| --- | --- | --- |
| `close()` | Performs the closing handshake | Normal disconnection |
| `terminate()` | Immediately destroys the connection | Stale or unresponsive connection |

Avoid using `terminate()` as the default method for ordinary application disconnections.

# 🗁 Connection Authentication

WebSocket connections often require authentication before application messages are accepted.

Common authentication approaches include:

* Secure session cookies.
* Short-lived access tokens.
* Authentication during the opening handshake.
* An application-level authentication message immediately after connecting.

For browser applications, secure session cookies are often a practical option when the application uses cookie-based authentication.

Cookie-based WebSocket authentication requires careful Origin validation to protect against cross-site WebSocket hijacking.

Browser WebSocket constructors do not allow arbitrary custom HTTP headers such as `Authorization`.

This limitation affects browser-based authentication designs.

Do not place long-lived access tokens in query strings because URLs may appear in logs and monitoring systems.

# 🗁 Authentication During the Handshake

The `ws` package can integrate with an existing Node.js HTTP server.

This makes it possible to authenticate an incoming connection before accepting the WebSocket upgrade.

Example:

```javascript
import { createServer } from "node:http";
import { WebSocketServer } from "ws";

const httpServer = createServer();

const wsServer = new WebSocketServer({
  noServer: true,
});

httpServer.on("upgrade", async (request, socket, head) => {
  try {
    const origin = request.headers.origin;

    if (origin !== "https://example.com") {
      socket.write("HTTP/1.1 403 Forbidden\r\n\r\n");
      socket.destroy();
      return;
    }

    const user = await authenticateRequest(request);

    if (!user) {
      socket.write("HTTP/1.1 401 Unauthorized\r\n\r\n");
      socket.destroy();
      return;
    }

    wsServer.handleUpgrade(
      request,
      socket,
      head,
      (webSocket) => {
        webSocket.user = user;

        wsServer.emit("connection", webSocket, request);
      }
    );
  } catch {
    socket.destroy();
  }
});

wsServer.on("connection", (socket) => {
  console.log("Authenticated connection:", socket.user.id);
});

httpServer.listen(3000);
```

`authenticateRequest()` represents an application-specific authentication function that must be implemented.

In production, also handle unexpected upgrade paths, connection limits, timeouts, and errors during the upgrade process.

# 🗁 Connection Authorization

Authentication answers:

> Who is connecting?

Authorization answers:

> What is this connection allowed to do?

An authenticated connection should not automatically receive access to every application resource.

For example, a user may be allowed to:

* Join a public room.
* Receive personal notifications.
* Read messages from permitted conversations.

The same user may not be allowed to:

* Join private rooms without permission.
* Access another user's private messages.
* Perform administrative actions.
* Subscribe to restricted events.

Authorization should be checked when a client requests access to protected resources and when sensitive operations are executed.

# 🗁 Connection Limits

A WebSocket server should enforce connection limits to protect server resources.

Possible limits include:

* Maximum total connections.
* Maximum connections per user.
* Maximum connections per IP address.
* Maximum connections per session.
* Maximum incoming message size.
* Maximum message rate.

Example of a simple total connection limit:

```javascript
import { WebSocketServer } from "ws";

const MAX_CONNECTIONS = 10_000;

const server = new WebSocketServer({
  port: 3000,
});

server.on("connection", (socket) => {
  if (server.clients.size > MAX_CONNECTIONS) {
    socket.close(1013, "Server is busy");
    return;
  }

  console.log("Connection accepted");
});
```

This example illustrates a basic check after the connection event. For a strict admission limit, enforce the check before completing the handshake so rejected clients do not consume an accepted WebSocket connection.

A production implementation should also account for multiple server instances and distributed connection limits where necessary.

# 🗁 Connection Metadata

Connection metadata helps the application manage individual sessions.

Example metadata:

```javascript
const connection = {
  id: "connection-101",
  userId: "user-101",
  connectedAt: new Date(),
  lastActivityAt: new Date(),
  rooms: new Set(),
};
```

Metadata can support:

* User presence.
* Activity tracking.
* Room membership.
* Session management.
* Connection diagnostics.
* Authorization decisions.

Do not treat client-provided metadata as trusted identity information.

# 🗁 Connection Presence

Presence indicates whether a user is currently available or connected.

A real-time application may display:

* Online users.
* Offline users.
* Active sessions.
* Last seen timestamps.
* Users currently viewing a document.
* Participants in a meeting.

A basic presence system can use connection events.

```javascript
function onUserConnected(userId) {
  console.log(`${userId} is online`);
}

function onUserDisconnected(userId) {
  console.log(`${userId} is offline`);
}
```

For users with multiple devices, mark them offline only after their final active connection closes.

In distributed systems, presence often requires a shared store with expiration or heartbeat information because an in-memory map exists only within one server process.

# 🗁 Handling Connection Errors

Errors can occur during connection establishment and communication.

Common causes include:

* Server unavailable.
* Network interruption.
* TLS failure.
* Invalid handshake.
* Proxy timeout.
* Server resource exhaustion.
* Unexpected connection termination.

Client-side handling:

```javascript
socket.addEventListener("error", (event) => {
  console.error("WebSocket communication failed", event);
});

socket.addEventListener("close", (event) => {
  console.log({
    code: event.code,
    reason: event.reason,
    wasClean: event.wasClean,
  });
});
```

Server-side handling:

```javascript
socket.on("error", (error) => {
  console.error("WebSocket error:", error);
});
```

Always register appropriate error handlers.

Do not expose internal server errors or sensitive implementation details to clients.

# 🗁 Handling Server Shutdown

A production WebSocket server should close connections gracefully when the application shuts down.

A typical shutdown sequence is:

* Stop accepting new connections.
* Notify existing clients that the server is shutting down.
* Begin closing active WebSocket connections.
* Wait for connections to close within a bounded period.
* Terminate connections that remain unresponsive.
* Close the HTTP server.
* Release application resources.

Example:

```javascript
import { createServer } from "node:http";
import { WebSocketServer } from "ws";

const httpServer = createServer();

const wsServer = new WebSocketServer({
  server: httpServer,
});

httpServer.listen(3000);

function shutdown() {
  console.log("Shutting down WebSocket server");

  for (const socket of wsServer.clients) {
    socket.close(1001, "Server shutting down");
  }

  wsServer.close(() => {
    httpServer.close(() => {
      console.log("Server shutdown complete");
    });
  });
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

For production, make shutdown idempotent, stop accepting upgrades before draining connections, enforce a shutdown deadline, and clear heartbeat timers. A bounded fallback should terminate remaining sockets and ensure the HTTP server can finish closing.

# 🗁 Connection Management Best Practices

* Track connections using a centralized connection manager.
* Use verified user identities for connection ownership.
* Support multiple connections per user.
* Remove connection references when sockets close.
* Handle all relevant lifecycle events.
* Check connection state before sending messages.
* Implement Ping/Pong heartbeat monitoring.
* Use graceful closure for normal disconnections.
* Terminate unresponsive connections when necessary.
* Enforce connection and message limits.
* Validate origins and authenticate connections.
* Authorize access to protected resources.
* Track connection metadata carefully.
* Design presence for multiple devices and server instances.
* Handle server shutdown without abandoning connections.
* Monitor active connections, connection failures, and disconnections.

# 🗁 Practical Exercises

**Exercise: Build a connection manager**

Create a reusable class that stores active WebSocket connections.

Add methods to register, retrieve, and remove connections.

**Exercise: Track connected clients**

Display the number of currently connected clients.

Verify that the count changes when clients connect and disconnect.

**Exercise: Support multiple devices**

Associate multiple WebSocket connections with one user ID.

Send a notification to all active connections belonging to that user.

**Exercise: Implement heartbeat monitoring**

Send periodic Ping frames and detect clients that fail to respond.

**Exercise: Implement authentication**

Authenticate clients before accepting their WebSocket connections.

**Exercise: Implement connection limits**

Reject new connections when a configured capacity is reached.

**Exercise: Implement graceful shutdown**

Handle `SIGTERM` and `SIGINT`, stop accepting new connections, and close existing connections.

**Exercise: Build presence tracking**

Show which users are online and ensure a user remains online while at least one of their connections is active.

# 🗁 Key Takeaways

* A WebSocket connection has connecting, open, closing, and closed states.
* The browser exposes connection state through `readyState`.
* The `ws` package provides WebSocket server functionality for Node.js.
* A WebSocket server can track active connections using its `clients` collection.
* Connection registries help associate sockets with users and application metadata.
* A single user may have multiple active connections.
* Connection cleanup prevents stale references and resource leaks.
* Ping/Pong heartbeats help detect unresponsive clients.
* `close()` performs the closing handshake, while `terminate()` immediately destroys the connection.
* Authentication and authorization are separate responsibilities.
* Production servers need connection limits, monitoring, and graceful shutdown.
* Distributed presence and connection management require shared infrastructure when multiple server instances are involved.

# Shared Workers

Shared Workers are browser APIs that allow multiple browsing contexts to communicate with and use the same worker instance.

Unlike Dedicated Web Workers, which are associated with a single owning document or worker, Shared Workers can be accessed by multiple same-origin browsing contexts within a compatible storage partition.

These contexts can include:

* Multiple browser tabs.
* Multiple windows.
* Different iframes.
* Other compatible browsing contexts.

Shared Workers execute JavaScript in a separate background thread and provide a shared communication point between connected contexts.

Common use cases include:

* Sharing application state between browser tabs.
* Coordinating multiple windows.
* Maintaining a shared WebSocket connection.
* Synchronizing data between tabs.
* Sharing background computations.
* Broadcasting application events through a central worker.

# 🗁 Dedicated Workers vs Shared Workers

The primary difference is how their instances are associated with browsing contexts.

| Feature | Dedicated Worker | Shared Worker |
| --- | --- | --- |
| Ownership | Associated with one owner | Accessible by multiple compatible contexts |
| Multiple tabs | Separate worker instances | Can connect to the same worker instance |
| Communication | `postMessage()` | `MessagePort` communication |
| Main use case | Background computation | Shared background functionality |
| Constructor | `Worker()` | `SharedWorker()` |
| Worker entry point | `self` | `self` and `onconnect` |

A Dedicated Worker is suitable when one page needs background processing.

A Shared Worker is useful when multiple pages need to coordinate through one worker instance.

# 🗁 Creating a Shared Worker

Create a Shared Worker using the `SharedWorker` constructor.

```javascript
const worker = new SharedWorker("./shared-worker.js");
```

The constructor returns a Shared Worker object containing a `port` property.

```javascript
console.log(worker.port);
```

The `MessagePort` provides the communication channel between the browsing context and the worker.

**Main thread**

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.start();

worker.port.postMessage("Hello Shared Worker!");

worker.port.addEventListener("message", (event) => {
  console.log("Worker message:", event.data);
});
```

**shared-worker.js**

```javascript
self.addEventListener("connect", (event) => {
  const port = event.ports[0];

  port.addEventListener("message", (messageEvent) => {
    console.log("Message:", messageEvent.data);

    port.postMessage("Hello from Shared Worker!");
  });

  port.start();
});
```

When a browsing context connects to the Shared Worker, the worker receives a `connect` event.

The event provides a communication port through `event.ports[0]`.

# 🗁 Understanding MessagePort

A `MessagePort` represents one endpoint of a communication channel.

Shared Workers use message ports to communicate with their connected clients.

Important methods and events include:

| API | Purpose |
| --- | --- |
| `postMessage()` | Sends data through the port. |
| `start()` | Starts message delivery when using event listeners. |
| `close()` | Closes the communication port. |
| `message` | Fires when a message is received. |
| `messageerror` | Fires when a message cannot be deserialized. |

Example:

```javascript
const worker = new SharedWorker("./shared-worker.js");

const port = worker.port;

port.addEventListener("message", (event) => {
  console.log(event.data);
});

port.addEventListener("messageerror", () => {
  console.error("Unable to deserialize message.");
});

port.start();

port.postMessage({
  type: "greeting",
  message: "Hello!",
});
```

When using `addEventListener()`, explicitly call `port.start()` to begin message delivery.

When using the `onmessage` property, the port is started implicitly.

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.onmessage = (event) => {
  console.log(event.data);
};

worker.port.postMessage("Hello!");
```

# 🗁 Connecting Multiple Browser Tabs

The main advantage of Shared Workers is that multiple compatible browsing contexts can connect to the same worker.

Suppose two browser tabs load the same application.

**Tab A**

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.start();

worker.port.postMessage({
  type: "connect",
  tab: "Tab A",
});
```

**Tab B**

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.start();

worker.port.postMessage({
  type: "connect",
  tab: "Tab B",
});
```

**shared-worker.js**

```javascript
const clients = [];

self.addEventListener("connect", (event) => {
  const port = event.ports[0];

  clients.push(port);

  port.addEventListener("message", (messageEvent) => {
    console.log("Received:", messageEvent.data);
  });

  port.start();

  port.postMessage({
    message: "Connected to shared worker.",
  });
});
```

Both tabs can communicate with the same Shared Worker instance when their connections resolve to the same compatible worker.

Each connection receives its own `MessagePort`.

# 🗁 Sharing State Between Tabs

A Shared Worker can maintain state in memory and provide that state to connected tabs.

For example, an application might maintain a shared notification count.

**shared-worker.js**

```javascript
let notificationCount = 0;

const clients = new Set();

self.addEventListener("connect", (event) => {
  const port = event.ports[0];

  clients.add(port);

  port.addEventListener("message", (messageEvent) => {
    const message = messageEvent.data;

    if (message.type === "increment") {
      notificationCount++;
    }

    if (message.type === "get-count") {
      port.postMessage({
        type: "count",
        value: notificationCount,
      });
    }
  });

  port.start();

  port.addEventListener("messageerror", () => {
    console.error("Message deserialization failed.");
  });
});
```

**Main thread**

```javascript
const worker = new SharedWorker("./shared-worker.js");

const port = worker.port;

port.addEventListener("message", (event) => {
  console.log("Notification count:", event.data.value);
});

port.start();

port.postMessage({
  type: "increment",
});

port.postMessage({
  type: "get-count",
});
```

The worker's in-memory state is shared among its connected clients.

However, this state is not permanent. It can disappear when the worker is terminated or the browser closes its execution context.

Use IndexedDB or a server-side database when data must persist beyond the worker's lifetime.

# 🗁 Broadcasting Messages to Connected Tabs

A Shared Worker can send messages to multiple connected tabs.

To do this, maintain a collection of connected ports.

```javascript
const clients = new Set();

self.addEventListener("connect", (event) => {
  const port = event.ports[0];

  clients.add(port);

  port.addEventListener("message", (messageEvent) => {
    const message = messageEvent.data;

    if (message.type === "broadcast") {
      broadcast(message.payload);
    }
  });

  port.addEventListener("messageerror", () => {
    clients.delete(port);
    port.close();
  });

  port.start();
});

function broadcast(data) {
  for (const port of clients) {
    port.postMessage(data);
  }
}
```

The main thread can request a broadcast:

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.start();

worker.port.postMessage({
  type: "broadcast",
  payload: {
    message: "Application data has changed.",
  },
});
```

The worker sends the message to all ports currently tracked in its collection.

A port may become disconnected without the worker receiving a reliable notification for every possible lifecycle event. For robust applications, design communication to tolerate stale ports and closed clients.

# 🗁 Shared WebSocket Connection

A Shared Worker can maintain one WebSocket connection for multiple tabs.

This can reduce duplicate connections when several tabs need the same real-time data.

**shared-worker.js**

```javascript
const clients = new Set();

const socket = new WebSocket("wss://example.com/socket");

socket.addEventListener("open", () => {
  console.log("WebSocket connected.");
});

socket.addEventListener("message", (event) => {
  broadcast({
    type: "server-message",
    data: event.data,
  });
});

socket.addEventListener("error", () => {
  broadcast({
    type: "socket-error",
  });
});

socket.addEventListener("close", () => {
  broadcast({
    type: "socket-closed",
  });
});

self.addEventListener("connect", (event) => {
  const port = event.ports[0];

  clients.add(port);

  port.addEventListener("message", (messageEvent) => {
    const message = messageEvent.data;

    if (message.type === "send") {
      if (socket.readyState === WebSocket.OPEN) {
        socket.send(message.data);
      }
    }
  });

  port.start();
});

function broadcast(message) {
  for (const port of clients) {
    port.postMessage(message);
  }
}
```

**Main thread**

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.port.start();

worker.port.addEventListener("message", (event) => {
  console.log("Real-time update:", event.data);
});

worker.port.postMessage({
  type: "send",
  data: "Hello Server!",
});
```

All connected tabs can send messages through the worker's WebSocket connection.

A production implementation should also handle reconnection, authentication, connection cleanup, message validation, and network failures.

# 🗁 Worker Naming

The `SharedWorker` constructor supports a name option.

```javascript
const worker = new SharedWorker(
  "./shared-worker.js",
  {
    name: "ApplicationSharedWorker",
  }
);
```

The name helps identify a Shared Worker and participates in determining whether a new connection can reuse an existing worker.

Worker identity also depends on factors such as the script URL, constructor options, origin, and storage partition.

Using the same script URL alone does not guarantee that unrelated Shared Worker instances will be shared.

# 🗁 Shared Worker Lifecycle

A Shared Worker is associated with its connected clients.

Its lifecycle is different from a Dedicated Worker because multiple browsing contexts can connect to the same instance.

Important lifecycle considerations:

* A new compatible connection triggers the worker's `connect` event.
* Each connection receives its own communication port.
* A tab can close its port when it no longer needs the worker.
* The worker can continue running while it has active connections.
* The browser can terminate the worker when it is no longer needed.
* In-memory state is lost when the worker instance terminates.

Close a port when finished:

```javascript
worker.port.close();
```

Closing a port disconnects that communication endpoint. It does not directly terminate the Shared Worker for other connected clients.

# 🗁 Error Handling

Handle errors when creating or communicating with Shared Workers.

```javascript
const worker = new SharedWorker("./shared-worker.js");

worker.onerror = (event) => {
  console.error("Shared Worker error:", event.message);
};
```

Handle message deserialization errors:

```javascript
worker.port.addEventListener("messageerror", () => {
  console.error("Unable to deserialize worker message.");
});
```

The worker itself can also report application-level errors through structured messages.

```javascript
port.postMessage({
  type: "error",
  message: "Unable to process the request.",
});
```

Use explicit message types so clients can distinguish successful responses, failures, and notifications.

# 🗁 Shared Worker Security and Compatibility

Shared Workers follow browser security restrictions.

Important considerations:

* Browsing contexts must satisfy the browser's same-origin and storage-partition requirements.
* Worker scripts must be loaded from permitted origins.
* Content Security Policy can restrict worker creation through `worker-src`.
* Worker communication should validate incoming messages.
* Shared in-memory data should not be treated as permanently stored.
* Cross-origin communication is not automatically enabled by using Shared Workers.
* Browser support and behavior can vary, so feature detection is important.

Check whether Shared Workers are supported:

```javascript
if ("SharedWorker" in window) {
  console.log("Shared Workers are supported.");
} else {
  console.log("Shared Workers are not supported.");
}
```

A Shared Worker is not suitable when application requirements depend on browser environments that do not support the API.

Consider alternatives such as `BroadcastChannel`, Web Locks, or server-side coordination when appropriate.

# 🗁 Shared Worker vs BroadcastChannel

Both Shared Workers and BroadcastChannel can coordinate communication between browsing contexts, but they serve different purposes.

| Feature | Shared Worker | BroadcastChannel |
| --- | --- | --- |
| Communication model | Central worker with ports | Message broadcasting |
| Shared execution context | Yes | No |
| Background computation | Yes | No |
| Centralized in-memory state | Yes | No built-in shared state |
| Direct client-to-worker messaging | Yes | Not its primary model |
| Multiple tabs | Supported | Supported |
| Message-based communication | Yes | Yes |

Use Shared Workers when multiple tabs need access to a shared execution context or centralized background functionality.

Use BroadcastChannel when independent contexts simply need to exchange messages.

# 🗁 Best Practices

* Use Shared Workers when multiple browsing contexts genuinely need shared functionality.
* Keep the worker's responsibilities focused.
* Use structured message formats with explicit message types.
* Handle multiple client connections independently.
* Track active communication ports carefully.
* Handle errors and message deserialization failures.
* Close unused ports.
* Avoid treating worker memory as persistent storage.
* Use IndexedDB for durable client-side data.
* Validate all messages received from connected contexts.
* Implement reconnection logic for network-dependent functionality.
* Check browser support before creating a Shared Worker.
* Consider BroadcastChannel when shared execution is unnecessary.

# 🗁 Summary

Shared Workers allow multiple compatible browsing contexts to communicate through a single background worker instance.

Their major capabilities include:

* Sharing worker execution across multiple tabs and windows.
* Communicating through `MessagePort`.
* Maintaining shared in-memory state.
* Broadcasting messages to connected contexts.
* Coordinating application activity.
* Sharing resources such as WebSocket connections.

Shared Workers are especially useful when multiple parts of a web application need centralized background functionality without creating separate worker instances for every tab.

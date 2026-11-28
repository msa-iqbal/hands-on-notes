# WebSocket Reconnection

WebSocket connections are persistent, but they are not guaranteed to remain connected permanently.

Network interruptions, server restarts, proxy timeouts, browser sleep, and mobile network changes can terminate an established connection.

A real-time application must be able to recover from these interruptions.

**WebSocket reconnection** is the process of establishing a new connection after an existing connection has been lost.

A reliable reconnection strategy should handle:

* Unexpected disconnections.
* Temporary network failures.
* Server restarts.
* Connection timeouts.
* Repeated connection failures.
* Authentication expiration.
* Duplicate connections.
* Missed events.
* Reconnection delays.
* Subscription restoration.

Reconnection is not built into the browser's native WebSocket API. Applications must implement their own reconnection logic or use a suitable WebSocket client library.

# 🗁 Why Reconnection Is Necessary

WebSocket connections can fail for several reasons.

| Cause | Description |
| --- | --- |
| Network interruption | Internet connectivity is temporarily lost |
| Server restart | The WebSocket server becomes unavailable |
| Browser sleep | The device suspends network activity |
| Mobile network change | The client switches between Wi-Fi and mobile data |
| Proxy timeout | An intermediary closes an idle connection |
| Server overload | The server cannot maintain additional connections |
| Authentication expiration | The session or token becomes invalid |
| Infrastructure failure | A load balancer or network component terminates the connection |

For example:

```text
Client                 Server
  |                       |
  |------ Connect ------->|
  |<----- Connected ------|
  |                       |
  |<---- Message ---------|
  |                       |
  X Network Interrupted
  |
  |
  X Connection Lost
  |
  |
  |------ Reconnect ----->|
  |<----- Connected ------|
  |                       |
```

Without reconnection logic, the application may remain disconnected until the user manually reloads the page or performs another action.

# 🗁 WebSocket Connection States

Before implementing reconnection, understand the browser WebSocket states.

| State | Value | Description |
| --- | ---: | --- |
| `CONNECTING` | `0` | Connection is being established |
| `OPEN` | `1` | Connection is available |
| `CLOSING` | `2` | Connection is closing |
| `CLOSED` | `3` | Connection has closed |

Example:

```javascript
if (socket.readyState === WebSocket.OPEN) {
  socket.send("Hello server");
}
```

A reconnection system must distinguish between an active connection attempt and a connection that has already failed.

Creating multiple sockets without tracking their states can produce duplicate connections and inconsistent application behavior.

# 🗁 Basic Reconnection Strategy

The simplest reconnection strategy attempts to create a new connection whenever the previous connection closes.

```javascript
let socket;

function connect() {
  socket = new WebSocket("ws://localhost:3000");

  socket.addEventListener("open", () => {
    console.log("Connected");
  });

  socket.addEventListener("message", (event) => {
    console.log("Received:", event.data);
  });

  socket.addEventListener("close", () => {
    console.log("Disconnected");

    setTimeout(connect, 3000);
  });

  socket.addEventListener("error", (error) => {
    console.error("WebSocket error:", error);
  });
}

connect();
```

This implementation retries after three seconds.

However, it has several limitations:

* It retries indefinitely.
* It does not distinguish temporary and permanent failures.
* It does not prevent overlapping connection attempts.
* It does not restore subscriptions.
* It does not account for authentication expiration.
* It does not recover missed messages.

It is suitable as a basic demonstration, not as a complete production strategy.

# 🗁 Automatic Reconnection

Automatic reconnection means the application reconnects without requiring manual user interaction.

A better implementation should:

* Track the current socket.
* Avoid duplicate connection attempts.
* Retry after unexpected disconnections.
* Reset retry state after a successful connection.
* Allow reconnection to be stopped.
* Expose connection status to the application.

Example:

```javascript
class ReconnectingWebSocket {
  constructor(url) {
    this.url = url;
    this.socket = null;
    this.reconnectTimer = null;
    this.shouldReconnect = true;
  }

  connect() {
    if (
      this.socket &&
      (
        this.socket.readyState === WebSocket.OPEN ||
        this.socket.readyState === WebSocket.CONNECTING
      )
    ) {
      return;
    }

    this.socket = new WebSocket(this.url);

    this.socket.addEventListener("open", () => {
      console.log("Connected");
    });

    this.socket.addEventListener("message", (event) => {
      console.log("Message:", event.data);
    });

    this.socket.addEventListener("close", () => {
      console.log("Disconnected");

      if (this.shouldReconnect) {
        this.scheduleReconnect();
      }
    });

    this.socket.addEventListener("error", (error) => {
      console.error("Connection error:", error);
    });
  }

  scheduleReconnect() {
    if (this.reconnectTimer) {
      return;
    }

    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null;
      this.connect();
    }, 3000);
  }

  disconnect() {
    this.shouldReconnect = false;

    clearTimeout(this.reconnectTimer);
    this.reconnectTimer = null;

    this.socket?.close(1000, "Client disconnected");
  }
}

const connection = new ReconnectingWebSocket(
  "ws://localhost:3000"
);

connection.connect();
```

This implementation provides basic automatic reconnection and prevents overlapping attempts.

A production implementation also needs retry limits, backoff, authentication handling, and recovery of application state.

# 🗁 Reconnection Delay

A reconnection delay is the amount of time the client waits before attempting another connection.

An immediate retry may create unnecessary pressure on the server.

Consider a server outage affecting 10,000 connected clients.

If every client retries immediately, the server may receive thousands of connection requests at nearly the same time.

This is called a **thundering herd problem**.

Adding delays helps distribute connection attempts over time.

# 🗁 Fixed Reconnection Delay

A fixed delay uses the same waiting period for every attempt.

Example:

```javascript
const RECONNECT_DELAY = 3000;

function reconnect() {
  setTimeout(connect, RECONNECT_DELAY);
}
```

Advantages:

* Simple to implement.
* Predictable retry intervals.
* Easy to configure.

Disadvantages:

* Many clients may retry simultaneously.
* It does not adapt to repeated failures.
* It may generate unnecessary connection traffic during long outages.

Fixed delays can be acceptable for small applications with limited connection counts.

# 🗁 Exponential Backoff

Exponential backoff increases the delay after each unsuccessful connection attempt.

A common formula is:

\[
D_n = \min(D_{\max}, D_{\text{base}} \times 2^n)
\]

Where:

* \(D_n\) is the delay for the current retry.
* \(D_{\text{base}}\) is the initial delay.
* \(D_{\max}\) is the maximum allowed delay.
* \(n\) is the retry attempt number.

Example:

| Attempt | Delay |
| --- | ---: |
| First | 1 second |
| Second | 2 seconds |
| Third | 4 seconds |
| Fourth | 8 seconds |
| Fifth | 16 seconds |
| Sixth | 30 seconds (maximum) |

Exponential backoff reduces repeated connection pressure during extended outages.

Implementation:

```javascript
function getReconnectDelay(attempt) {
  const BASE_DELAY = 1000;
  const MAX_DELAY = 30000;

  return Math.min(
    MAX_DELAY,
    BASE_DELAY * 2 ** attempt
  );
}
```

Usage:

```javascript
let attempt = 0;

function scheduleReconnect() {
  const delay = getReconnectDelay(attempt);

  console.log(`Reconnecting in ${delay}ms`);

  setTimeout(() => {
    attempt++;
    connect();
  }, delay);
}
```

Reset the attempt counter after a successful connection.

```javascript
socket.addEventListener("open", () => {
  attempt = 0;
});
```

# 🗁 Exponential Backoff with Jitter

Jitter introduces randomness into reconnection delays.

Without jitter, many clients may retry at similar intervals even when exponential backoff is used.

A common strategy is full jitter:

\[
D_n = \operatorname{random}(0, \min(D_{\max}, D_{\text{base}} \times 2^n))
\]

Example:

```javascript
function getReconnectDelay(attempt) {
  const BASE_DELAY = 1000;
  const MAX_DELAY = 30000;

  const maximum = Math.min(
    MAX_DELAY,
    BASE_DELAY * 2 ** attempt
  );

  return Math.random() * maximum;
}
```

This distributes retries across a range of possible delays.

Jitter is especially useful when many clients may reconnect simultaneously after a shared infrastructure failure.

# 🗁 Maximum Reconnection Attempts

Some applications should stop retrying after a configured number of failures.

Example:

```javascript
const MAX_ATTEMPTS = 10;

let attempts = 0;

function scheduleReconnect() {
  if (attempts >= MAX_ATTEMPTS) {
    console.error("Maximum retry attempts reached");
    return;
  }

  attempts++;

  setTimeout(connect, 3000);
}
```

Possible policies include:

* Retry indefinitely with a maximum delay.
* Stop after a fixed number of attempts.
* Retry until the user manually disconnects.
* Retry while the application remains active.
* Stop when authentication becomes invalid.

The appropriate policy depends on the application.

For user-facing applications, expose a manual retry action when automatic retries stop.

# 🗁 A Production-Oriented Reconnection Manager

The following implementation combines several important techniques:

* Automatic reconnection.
* Exponential backoff.
* Full jitter.
* Maximum retry attempts.
* Duplicate connection prevention.
* Manual reconnection.
* Manual disconnection.
* Connection state callbacks.

```javascript
export class ReconnectingWebSocket {
  constructor(url, options = {}) {
    this.url = url;

    this.baseDelay = options.baseDelay ?? 1000;
    this.maxDelay = options.maxDelay ?? 30000;
    this.maxAttempts = options.maxAttempts ?? 10;

    this.socket = null;
    this.attempts = 0;
    this.timer = null;

    this.shouldReconnect = true;
    this.manualClose = false;

    this.onOpen = options.onOpen ?? (() => {});
    this.onMessage = options.onMessage ?? (() => {});
    this.onClose = options.onClose ?? (() => {});
    this.onError = options.onError ?? (() => {});
    this.onStateChange = options.onStateChange ?? (() => {});
  }

  connect() {
    if (
      this.socket &&
      (
        this.socket.readyState === WebSocket.OPEN ||
        this.socket.readyState === WebSocket.CONNECTING
      )
    ) {
      return;
    }

    this.manualClose = false;

    this.onStateChange("connecting");

    const socket = new WebSocket(this.url);

    this.socket = socket;

    socket.addEventListener("open", (event) => {
      if (this.socket !== socket) {
        return;
      }

      this.attempts = 0;

      this.onStateChange("connected");
      this.onOpen(event);
    });

    socket.addEventListener("message", (event) => {
      if (this.socket === socket) {
        this.onMessage(event);
      }
    });

    socket.addEventListener("error", (event) => {
      if (this.socket === socket) {
        this.onError(event);
      }
    });

    socket.addEventListener("close", (event) => {
      if (this.socket !== socket) {
        return;
      }

      this.socket = null;

      this.onClose(event);
      this.onStateChange("disconnected");

      if (this.shouldReconnect && !this.manualClose) {
        this.scheduleReconnect();
      }
    });
  }

  getDelay() {
    const maximum = Math.min(
      this.maxDelay,
      this.baseDelay * 2 ** this.attempts
    );

    return Math.random() * maximum;
  }

  scheduleReconnect() {
    if (
      this.timer ||
      !this.shouldReconnect ||
      this.attempts >= this.maxAttempts
    ) {
      this.onStateChange("reconnect-exhausted");
      return;
    }

    const delay = this.getDelay();

    this.attempts++;

    this.onStateChange("reconnecting");

    this.timer = setTimeout(() => {
      this.timer = null;
      this.connect();
    }, delay);
  }

  send(data) {
    if (!this.socket || this.socket.readyState !== WebSocket.OPEN) {
      return false;
    }

    this.socket.send(data);

    return true;
  }

  reconnect() {
    this.disconnect();

    this.shouldReconnect = true;
    this.manualClose = false;
    this.attempts = 0;

    this.connect();
  }

  disconnect() {
    this.manualClose = true;
    this.shouldReconnect = false;

    clearTimeout(this.timer);
    this.timer = null;

    const socket = this.socket;

    if (
      socket &&
      (
        socket.readyState === WebSocket.OPEN ||
        socket.readyState === WebSocket.CONNECTING
      )
    ) {
      socket.close(1000, "Manual disconnect");
    }

    this.onStateChange("disconnecting");
  }
}
```

Example usage:

```javascript
const connection = new ReconnectingWebSocket(
  "wss://example.com/ws",
  {
    baseDelay: 1000,
    maxDelay: 30000,
    maxAttempts: 10,

    onOpen: () => {
      console.log("Connected");
    },

    onMessage: (event) => {
      console.log("Message:", event.data);
    },

    onClose: (event) => {
      console.log("Closed:", event.code);
    },

    onError: (event) => {
      console.error("WebSocket error:", event);
    },

    onStateChange: (state) => {
      console.log("Connection state:", state);
    },
  }
);

connection.connect();
```

This is a reusable starting point rather than a complete production transport layer. In particular, production code should distinguish retryable failures from permanent failures, handle authentication renewal, enforce an intentional shutdown state, and avoid resetting a retry budget after a connection that opens and immediately fails.

# 🗁 Handling Authentication Expiration

A WebSocket connection may depend on an authentication session or access token.

When authentication expires, reconnecting with the same expired credentials will not solve the problem.

A typical recovery workflow is:

```text
Connection Lost
      |
      v
Reconnect Attempt
      |
      v
Authentication Check
      |
      +---- Valid ----> Connection Established
      |
      +---- Expired
                |
                v
         Refresh Credentials
                |
                v
         Reconnect with
         Valid Credentials
```

The application should:

* Detect authentication-related failures.
* Refresh credentials through the appropriate authentication mechanism.
* Avoid repeatedly retrying with expired credentials.
* Stop reconnecting when the user is logged out.
* Restore subscriptions only after authentication succeeds.

The browser WebSocket constructor cannot attach arbitrary custom HTTP headers. Authentication renewal must use a mechanism supported by the browser and server architecture, such as secure cookies or an application-level authentication message.

# 🗁 Restoring Subscriptions

A successful reconnection creates a new WebSocket connection.

The new connection does not automatically restore the application's previous subscriptions.

For example, a user may have subscribed to:

```text
chat:room-101
chat:room-102
notifications:user-101
```

After reconnecting, the application must subscribe again.

A simple approach is to maintain a subscription registry.

```javascript
const subscriptions = new Set();

function subscribe(socket, topic) {
  subscriptions.add(topic);

  if (socket.readyState !== WebSocket.OPEN) {
    return;
  }

  socket.send(
    JSON.stringify({
      type: "subscription.create",
      payload: {
        topic,
      },
    })
  );
}

function restoreSubscriptions(socket) {
  for (const topic of subscriptions) {
    socket.send(
      JSON.stringify({
        type: "subscription.create",
        payload: {
          topic,
        },
      })
    );
  }
}
```

Restore subscriptions after the new connection opens:

```javascript
socket.addEventListener("open", () => {
  restoreSubscriptions(socket);
});
```

The server must revalidate authorization for every restored subscription.

Do not assume that permissions or session state remain valid simply because the client previously had access.

# 🗁 Recovering Missed Events

Reconnection restores communication, but it does not automatically recover messages sent while the client was disconnected.

Consider this sequence:

```text
Client                    Server
  |                          |
  |------ Connected -------->|
  |<----- Event 101 ----------|
  |                          |
  X Connection Lost
  |                          |
  |                          | Event 102
  |                          | Event 103
  |                          | Event 104
  |                          |
  |------ Reconnect -------->|
  |<----- Connected ----------|
  |                          |
```

Events 102, 103, and 104 may be missed.

If the application requires event recovery, it needs an application-level synchronization mechanism.

A common solution is to assign sequence numbers to events.

Example:

```json
{
  "type": "chat.message.created",
  "payload": {
    "id": "msg-104",
    "content": "Hello!"
  },
  "metadata": {
    "sequence": 104
  }
}
```

The client stores the last successfully processed sequence number.

After reconnecting, it requests events after that position.

```json
{
  "type": "events.replay",
  "payload": {
    "afterSequence": 101
  }
}
```

The server retrieves and sends the missing events if they are available in its event history.

This requires persistent event storage or another reliable replay mechanism.

# 🗁 Event Replay and Synchronization

Event replay allows a client to recover events that occurred while it was disconnected.

A basic workflow:

```text
Client                  Server
  |                        |
  |---- Last Sequence ---->|
  |       101              |
  |                        |
  |<--- Event 102 ---------|
  |<--- Event 103 ---------|
  |<--- Event 104 ---------|
  |                        |
  |---- Live Updates ----->|
```

A reliable implementation should consider:

* Event retention periods.
* Sequence-number generation.
* Duplicate events.
* Event ordering.
* Authorization.
* Pagination for large event histories.
* Snapshot recovery when older events have expired.

A client should be able to detect gaps rather than assuming every event was received.

# 🗁 Idempotent Event Processing

Event replay and retries may cause duplicate events.

For example, the client may receive an event, process it, and lose its connection before successfully recording its processing position.

After reconnection, the server may send that event again.

The client should handle duplicates safely.

A simple identifier-based approach:

```javascript
const processedEvents = new Set();

function processEvent(event) {
  const eventId = event.metadata.eventId;

  if (processedEvents.has(eventId)) {
    return;
  }

  handleApplicationEvent(event);

  processedEvents.add(eventId);
}
```

This example stores processed identifiers only in memory.

A production application may need persistent deduplication, bounded storage, sequence-based processing, or idempotent database operations.

# 🗁 Handling Connection Recovery in the UI

Users should be able to understand the current connection status.

Common UI states include:

| State | Example message |
| --- | --- |
| Connecting | Connecting to server... |
| Connected | Connected |
| Reconnecting | Connection lost. Reconnecting... |
| Disconnected | You are offline |
| Reconnect exhausted | Unable to reconnect |
| Authentication required | Please sign in again |

Example:

```javascript
function updateConnectionUI(state) {
  const status = document.querySelector(
    "#connection-status"
  );

  const messages = {
    connecting: "Connecting...",
    connected: "Connected",
    reconnecting: "Reconnecting...",
    disconnected: "Disconnected",
    "reconnect-exhausted": "Unable to reconnect",
  };

  status.textContent = messages[state] ?? "Unknown";
}
```

Clear connection status helps users understand whether real-time functionality is available.

# 🗁 Browser Online and Offline Events

Browsers expose `online` and `offline` events through the `window` object.

These events can help the application respond to network connectivity changes.

```javascript
window.addEventListener("offline", () => {
  console.log("Browser reports offline");
});

window.addEventListener("online", () => {
  console.log("Browser reports online");
});
```

They are useful hints, but they do not guarantee that a particular WebSocket server is reachable.

A browser may report that it is online while the server is unavailable.

Use actual connection attempts and WebSocket lifecycle events to determine whether the application connection has been restored.

# 🗁 Visibility and Sleep Considerations

Browsers and operating systems may suspend background activity.

For example:

* A mobile device enters sleep mode.
* A browser tab remains inactive.
* A laptop suspends.
* Background timers are throttled.

These conditions can interrupt heartbeat timing or cause connections to become stale.

Applications should avoid relying exclusively on browser timers to determine whether a connection is healthy.

After a tab becomes active again, the application can inspect its connection state and attempt recovery when necessary.

# 🗁 Reconnection and Load Balancers

WebSocket connections often pass through reverse proxies and load balancers.

A typical architecture:

```text
Browser Clients
      |
      v
Load Balancer
      |
      +-------------+
      |             |
      v             v
 WebSocket A    WebSocket B
      |             |
      +------+------+
             |
             v
       Shared Broker
```

When a connection is lost, the client may reconnect to a different server instance.

This introduces several considerations:

* The new instance may not have the previous connection's in-memory state.
* User subscriptions may need to be restored.
* Room membership may need to be synchronized.
* Events may need to be retrieved from shared infrastructure.
* Authentication must be validated again.

Sticky sessions can help keep connections associated with a particular backend during their lifetime, but they do not provide durable connection state or guarantee that reconnections return to the same instance.

Shared storage or messaging infrastructure is usually necessary for distributed real-time applications.

# 🗁 Reconnection and Message Delivery Guarantees

A successful reconnection does not mean that messages sent during the interruption were delivered.

WebSocket provides an ordered transport stream while a connection is functioning, but it does not automatically provide:

* Durable message storage.
* Message replay.
* Exactly-once processing.
* Application-level acknowledgements.
* Guaranteed delivery after disconnection.

Applications that require reliable processing should implement:

* Stable message identifiers.
* Acknowledgements.
* Persistent event history.
* Retry policies.
* Idempotent operations.
* Sequence numbers.
* Event replay.

For critical business operations, a durable message broker or database-backed event mechanism may be more appropriate than relying on WebSocket delivery alone.

# 🗁 Reconnection Security

Reconnection creates additional security considerations.

Important practices include:

* Reauthenticate when required.
* Refresh expired credentials securely.
* Revalidate authorization.
* Validate Origin during every new browser handshake.
* Avoid placing long-lived tokens in connection URLs.
* Limit reconnection attempts.
* Apply rate limits to connection establishment.
* Prevent unauthorized subscription restoration.
* Avoid replaying sensitive events to users who have lost permission.
* Protect against duplicate command execution.

Every new connection should be treated as a new authentication and authorization decision.

# 🗁 Reconnection Monitoring

Monitor reconnection behavior to identify reliability problems.

Useful metrics include:

| Metric | Purpose |
| --- | --- |
| Connection attempts | Measures connection demand |
| Successful connections | Measures connection establishment success |
| Failed connections | Identifies connection problems |
| Reconnection count | Measures recovery activity |
| Average reconnect delay | Measures recovery latency |
| Reconnection exhaustion | Identifies clients that cannot recover |
| Authentication failures | Identifies credential problems |
| Missed event recovery | Measures synchronization requirements |

Structured logs can include:

* Connection identifier.
* User identifier where appropriate.
* Retry attempt.
* Close code.
* Failure category.
* Reconnection delay.
* Server instance identifier.

Avoid logging credentials or sensitive message payloads.

# 🗁 Reconnection Best Practices

* Implement automatic reconnection when the application requires persistent communication.
* Use exponential backoff.
* Add jitter to distribute retry attempts.
* Set a reasonable maximum delay.
* Define a clear retry policy.
* Prevent overlapping connection attempts.
* Reset retry state only after meaningful connection stability.
* Handle authentication expiration separately.
* Restore authorized subscriptions after reconnecting.
* Recover missed events when application requirements demand it.
* Use message identifiers and idempotent processing.
* Expose connection state in the user interface.
* Treat browser online/offline events as hints rather than proof of server availability.
* Account for multiple server instances.
* Monitor reconnection attempts and failures.
* Provide a manual recovery option when automatic retries stop.

# 🗁 Practical Exercises

**Exercise: Implement basic reconnection**

Create a WebSocket client that reconnects automatically after the connection closes.

**Exercise: Add exponential backoff**

Increase the reconnection delay after each unsuccessful attempt.

**Exercise: Add jitter**

Randomize reconnection delays to prevent synchronized retry behavior.

**Exercise: Limit retry attempts**

Stop automatic reconnection after a configurable number of attempts and provide a manual retry action.

**Exercise: Restore subscriptions**

Maintain a subscription registry and restore subscriptions after successful reconnection.

**Exercise: Handle authentication expiration**

Refresh credentials before attempting to reconnect with expired authentication.

**Exercise: Recover missed events**

Implement sequence numbers and request missing events after reconnecting.

**Exercise: Prevent duplicate processing**

Use event identifiers to detect duplicate events during recovery.

**Exercise: Test server failures**

Stop and restart the WebSocket server while multiple browser clients are connected.

Observe reconnection timing and application state recovery.

**Exercise: Test network interruptions**

Simulate offline and online transitions and verify that the application recovers correctly.

# 🗁 Key Takeaways

* WebSocket connections can fail because of network, server, browser, or infrastructure conditions.
* The native browser WebSocket API does not automatically reconnect.
* Applications need an explicit reconnection strategy.
* Exponential backoff reduces repeated connection pressure.
* Jitter helps prevent synchronized reconnection attempts.
* Retry policies should distinguish temporary failures from permanent failures.
* Authentication may need to be refreshed before reconnecting.
* A new connection does not automatically restore previous subscriptions.
* Reconnection does not recover events missed during disconnection.
* Sequence numbers and event replay can support synchronization.
* Duplicate event processing should be handled through identifiers and idempotent operations.
* Load-balanced applications need shared state or messaging infrastructure.
* WebSocket alone does not guarantee durable or exactly-once message delivery.

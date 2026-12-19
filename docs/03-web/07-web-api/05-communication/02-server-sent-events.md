# Server-Sent Events (SSE)

**Server-Sent Events (SSE)** is a browser technology that allows a server to continuously send updates to a client over a single HTTP connection.

SSE provides **one-way communication**:

* The server sends events to the browser.
* The browser receives and processes those events.
* The browser does not send messages back through the same SSE connection.

SSE is useful when an application needs real-time server updates without requiring the bidirectional communication provided by WebSockets.

Common use cases include:

* Live notifications
* News and activity feeds
* Stock market updates
* Order and delivery status
* Application monitoring
* Real-time dashboards
* Background job progress
* Live sports scores

# 🗁 How SSE Works

SSE uses a persistent HTTP connection. The browser opens a connection to a server endpoint, and the server continuously writes event data to the response.

The connection remains open until the client or server closes it.

```text
Browser                         Server
   |                               |
   |------ HTTP GET /events ------>|
   |                               |
   |<----- Connection opened ------|
   |                               |
   |<--------- Event 1 ------------|
   |                               |
   |<--------- Event 2 ------------|
   |                               |
   |<--------- Event 3 ------------|
   |                               |
   |<--------- Event 4 ------------|
   |                               |
   |                               |
   |------ Connection closed ----->|
```

Unlike traditional HTTP request-response communication, the server does not need to wait for a new request before sending each update.

# 🗁 EventSource API

Browsers provide the `EventSource` interface for consuming SSE streams.

Create an EventSource instance by passing the server endpoint URL.

```javascript
const eventSource = new EventSource("/events");
```

The browser automatically establishes an HTTP connection and listens for incoming events.

The EventSource constructor also accepts an options object.

```javascript
const eventSource = new EventSource("/events", {
  withCredentials: true,
});
```

The `withCredentials` option enables credentials such as cookies for cross-origin requests when the server permits credentialed CORS access.

The default value is `false`.

# 🗁 EventSource Events

The EventSource interface provides several events for managing the connection and receiving messages.

#### open

The `open` event fires when the connection has been successfully established.

```javascript
const eventSource = new EventSource("/events");

eventSource.addEventListener("open", () => {
  console.log("SSE connection established");
});
```

#### message

The `message` event fires when the server sends an event without a custom event type.

```javascript
eventSource.addEventListener("message", (event) => {
  console.log(event.data);
});
```

The received event object provides useful properties:

* `data`: Event payload.
* `lastEventId`: Identifier of the event, if provided by the server.
* `origin`: Origin of the event source.

#### error

The `error` event fires when the connection encounters an error or cannot be established.

```javascript
eventSource.addEventListener("error", (event) => {
  console.error("SSE connection error", event);
});
```

An error event does not necessarily mean the connection has permanently failed. EventSource normally attempts to reconnect automatically.

# 🗁 Connection States

EventSource provides three ready-state constants.

| State | Value | Description |
| --- | ---: | --- |
| CONNECTING | 0 | Connection is being established or re-established |
| OPEN | 1 | Connection is open |
| CLOSED | 2 | Connection is permanently closed |

Check the current connection state using `readyState`.

```javascript
const eventSource = new EventSource("/events");

console.log(eventSource.readyState);

if (eventSource.readyState === EventSource.OPEN) {
  console.log("Connection is open");
}
```

The constants are available on the EventSource constructor and its instances.

# 🗁 SSE Message Format

SSE uses a simple text-based streaming format.

The server sends events using UTF-8 encoded text with the `text/event-stream` media type.

An event can contain several fields:

| Field | Purpose |
| --- | --- |
| `data` | Contains the event payload |
| `event` | Defines a custom event type |
| `id` | Assigns an event identifier |
| `retry` | Specifies the reconnection delay in milliseconds |

Each field is written on a separate line.

A blank line marks the end of an event.

Example:

```text
data: Hello from the server

```

The browser receives this as a message event.

# 🗁 Data Field

The `data` field contains the event payload.

```text
data: Server update received

```

JavaScript receives the payload through `event.data`.

```javascript
eventSource.addEventListener("message", (event) => {
  console.log(event.data);
});
```

Multiple `data` lines are combined into a single string separated by newline characters.

```text
data: First line
data: Second line
data: Third line

```

The resulting value is:

```text
First line
Second line
Third line
```

SSE transmits text, so JSON is commonly used when structured data is needed.

```text
data: {"id": 101, "status": "processing"}

```

Parse the JSON in the browser:

```javascript
eventSource.addEventListener("message", (event) => {
  const payload = JSON.parse(event.data);

  console.log(payload.id);
  console.log(payload.status);
});
```

# 🗁 Custom Event Types

The `event` field defines a custom event type.

```text
event: notification
data: You have a new notification

```

Custom events are handled using `addEventListener()`.

```javascript
const eventSource = new EventSource("/events");

eventSource.addEventListener("notification", (event) => {
  console.log(event.data);
});
```

You can define different event types for different application updates.

```text
event: order-updated
data: {"orderId": 101, "status": "shipped"}

event: payment-completed
data: {"paymentId": 501, "amount": 250}

```

Client-side handlers:

```javascript
eventSource.addEventListener("order-updated", (event) => {
  const order = JSON.parse(event.data);

  console.log(order.status);
});

eventSource.addEventListener("payment-completed", (event) => {
  const payment = JSON.parse(event.data);

  console.log(payment.amount);
});
```

When an event contains an explicit event type, it is not delivered through the default `message` event handler.

# 🗁 Event ID

The `id` field assigns an identifier to an event.

```text
id: 1001
data: First update

```

The browser stores the most recently received event ID.

If the connection is interrupted and EventSource reconnects, the browser can send the last received identifier through the `Last-Event-ID` HTTP request header.

Example reconnection request:

```http
GET /events HTTP/1.1
Last-Event-ID: 1001
```

The server can use this identifier to resume the event stream from the appropriate position.

This is particularly useful for applications that must avoid losing updates during temporary network interruptions.

The server must implement event history or another resume mechanism. Event IDs alone do not guarantee that missed events will be recovered.

# 🗁 Retry Field

The `retry` field specifies how long the browser should wait before attempting to reconnect.

The value is expressed in milliseconds.

```text
retry: 5000
data: Connection established

```

The browser uses the specified delay when reconnecting after a connection failure.

Only a valid integer value is accepted.

The default reconnection delay is browser-controlled.

# 🗁 Comments and Heartbeats

Lines beginning with a colon are treated as comments.

Comments are ignored by the browser and do not generate message events.

```text
: This is a comment

```

Comments are useful for sending periodic heartbeat data to keep an idle connection active.

```text
: heartbeat

```

A server can send heartbeat comments periodically to help prevent intermediate proxies from treating an idle connection as inactive.

# 🗁 Creating an SSE Server with Node.js

An SSE server must return the correct response headers and continuously write events to the response stream.

The following example uses Node.js's built-in HTTP module.

```javascript
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.url !== "/events") {
    res.writeHead(404);
    res.end("Not Found");
    return;
  }

  res.writeHead(200, {
    "Content-Type": "text/event-stream; charset=utf-8",
    "Cache-Control": "no-cache, no-transform",
    "Connection": "keep-alive",
    "X-Accel-Buffering": "no",
  });

  res.flushHeaders();

  let counter = 0;

  const sendEvent = () => {
    counter++;

    const payload = {
      id: counter,
      message: `Update ${counter}`,
      timestamp: new Date().toISOString(),
    };

    res.write(`id: ${counter}\n`);
    res.write("event: update\n");
    res.write(`data: ${JSON.stringify(payload)}\n\n`);
  };

  sendEvent();

  const interval = setInterval(sendEvent, 3000);

  const heartbeat = setInterval(() => {
    res.write(": heartbeat\n\n");
  }, 15000);

  req.on("close", () => {
    clearInterval(interval);
    clearInterval(heartbeat);
  });
});

server.listen(3000, () => {
  console.log("SSE server running on port 3000");
});
```

Important implementation details:

* `Content-Type` identifies the response as an SSE stream.
* `Cache-Control` prevents ordinary caching and transformation.
* `Connection: keep-alive` requests a persistent connection where applicable.
* `X-Accel-Buffering: no` disables response buffering in Nginx when that header is honored.
* `flushHeaders()` sends response headers immediately.
* `res.write()` sends data without ending the response.
* `clearInterval()` prevents unnecessary background timers after the client disconnects.

For production systems, also handle response errors, server shutdown, connection limits, and application-level authorization.

# 🗁 Building an SSE Client

The browser can consume the Node.js server using EventSource.

```javascript
const eventSource = new EventSource("http://localhost:3000/events");

eventSource.addEventListener("open", () => {
  console.log("Connected to SSE server");
});

eventSource.addEventListener("update", (event) => {
  const data = JSON.parse(event.data);

  console.log("Update:", data);
});

eventSource.addEventListener("error", () => {
  console.log("Connection interrupted or reconnecting");
});
```

Because the server sends events with the `update` event type, the client listens for `update` rather than relying on the default `message` event.

For a production application, update the interface or application state when events arrive.

# 🗁 Automatic Reconnection

One of the most useful features of EventSource is automatic reconnection.

When the connection is interrupted unexpectedly, the browser normally attempts to reconnect after a delay.

The reconnection process works as follows:

* The browser establishes the initial connection.
* The server sends events.
* The connection is interrupted.
* EventSource waits for its configured reconnection delay.
* The browser attempts to reconnect.
* The browser may include the last received event ID in `Last-Event-ID`.
* The server can resume sending events.

The server can influence the reconnection delay using the `retry` field.

```text
retry: 3000
data: Reconnection delay updated

```

Automatic reconnection is useful for handling temporary network interruptions without manually recreating the EventSource instance.

# 🗁 Closing an SSE Connection

Use the `close()` method to permanently close an EventSource connection.

```javascript
const eventSource = new EventSource("/events");

eventSource.close();

console.log(eventSource.readyState);
```

After calling `close()`, the browser stops attempting automatic reconnection for that EventSource instance.

Create a new instance if another connection is needed.

```javascript
let eventSource;

function connect() {
  eventSource = new EventSource("/events");
}

function disconnect() {
  eventSource?.close();
  eventSource = null;
}

connect();
```

# 🗁 Handling SSE Connection Lifecycle

A reusable connection manager can help organize connection setup and cleanup.

```javascript
let eventSource = null;

function connectToEvents() {
  if (eventSource) {
    return;
  }

  eventSource = new EventSource("/events");

  eventSource.onopen = () => {
    console.log("Connected");
  };

  eventSource.onmessage = (event) => {
    console.log("Received:", event.data);
  };

  eventSource.onerror = () => {
    console.log("Connection error or reconnection attempt");
  };
}

function disconnectFromEvents() {
  eventSource?.close();
  eventSource = null;
}

connectToEvents();
```

Avoid creating multiple EventSource instances for the same logical subscription unless multiple independent connections are intentional.

# 🗁 Cross-Origin SSE and CORS

SSE can connect to endpoints hosted on a different origin.

For example:

```javascript
const eventSource = new EventSource(
  "https://api.example.com/events"
);
```

The server must return appropriate CORS headers.

For a public endpoint:

```http
Access-Control-Allow-Origin: *
```

For a credentialed cross-origin connection:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

The client must enable credentials:

```javascript
const eventSource = new EventSource(
  "https://api.example.com/events",
  {
    withCredentials: true,
  }
);
```

When credentials are enabled, the server must specify an explicit allowed origin rather than `*`.

The server should also implement appropriate origin validation and authentication.

# 🗁 Authentication Limitations

The native EventSource API has important request limitations:

* It uses HTTP GET.
* It does not support custom request headers through its constructor.
* It does not support sending a request body.
* It supports credential configuration through `withCredentials`.

This means the following approach is not supported:

```javascript
// Unsupported EventSource configuration

const eventSource = new EventSource("/events", {
  headers: {
    Authorization: "Bearer token",
  },
});
```

Common authentication approaches include:

* Secure, HTTP-only session cookies.
* Short-lived signed URLs when URL-based credentials are appropriate.
* A fetch-based streaming client when custom authorization headers are required.

Avoid placing long-lived secrets in query parameters because URLs can appear in logs, browser history, monitoring systems, and other infrastructure.

# 🗁 HTTP and Infrastructure Considerations

SSE uses a long-lived HTTP response, so infrastructure must support streaming.

#### HTTP/1.1 Connection Limits

Browsers commonly enforce a relatively small number of simultaneous HTTP/1.1 connections per origin.

Multiple SSE connections can consume those available connections and interfere with other requests.

#### HTTP/2

HTTP/2 multiplexes multiple streams over a single connection.

This makes it more suitable for applications that require several simultaneous SSE streams.

Actual limits still depend on browser, server, and infrastructure configuration.

#### Proxy Buffering

Some reverse proxies buffer response data before forwarding it to clients.

This can prevent events from arriving immediately.

For Nginx, the following response header can disable buffering when configured appropriately:

```http
X-Accel-Buffering: no
```

The proxy configuration itself may also need buffering disabled.

#### Idle Timeouts

Load balancers, proxies, and network devices may close connections that remain idle for too long.

Periodic heartbeat comments can help maintain active connections.

#### Caching

SSE responses should generally not be cached.

Use appropriate cache-control headers:

```http
Cache-Control: no-cache, no-transform
```

# 🗁 Security Considerations

SSE endpoints should follow the same security principles as other authenticated HTTP endpoints.

Important practices include:

* Authenticate users before establishing private event streams.
* Authorize each subscription against the requested resource.
* Validate request origins where appropriate.
* Avoid exposing sensitive information in event payloads.
* Encode or safely render untrusted data in the browser.
* Enforce connection and subscription limits.
* Apply rate limiting where appropriate.
* Avoid leaking authentication tokens through URLs.
* Close subscriptions when users lose access or their sessions expire.

Remember that an established SSE connection can remain active after permissions change. Applications should re-evaluate authorization when necessary and terminate streams that are no longer permitted.

# 🗁 SSE vs WebSocket vs Polling

These technologies provide different approaches to delivering updates from a server.

| Feature | SSE | WebSocket | Polling |
| --- | --- | --- | --- |
| Communication | One-way | Bidirectional | Request-response |
| Transport | HTTP streaming | WebSocket protocol | HTTP requests |
| Connection | Persistent | Persistent | Repeated requests |
| Browser API | EventSource | WebSocket | Fetch |
| Automatic reconnection | Built-in | Manual | New requests |
| Data format | UTF-8 text | Text and binary | Depends on response |
| Server push | Yes | Yes | Only when requested |
| Complexity | Low | Moderate | Low |

**Choose SSE when:**

* The server only needs to push updates to clients.
* Updates are primarily text or JSON.
* Automatic reconnection is useful.
* Standard HTTP infrastructure is preferred.

**Choose WebSocket when:**

* Both client and server must exchange messages continuously.
* Low-latency bidirectional communication is required.
* Binary messages are important.
* The application needs an interactive real-time protocol.

**Choose polling when:**

* Updates are infrequent.
* Persistent connections are unnecessary.
* Simplicity is more important than immediate delivery.

# 🗁 Production Best Practices

A reliable SSE implementation should consider the following practices:

* Send the correct `Content-Type` header.
* Disable unnecessary caching and proxy buffering.
* Send periodic heartbeat comments.
* Use event IDs when clients need to resume missed events.
* Implement server-side event replay where required.
* Handle client disconnections and clean up resources.
* Apply authentication and authorization to subscriptions.
* Monitor active connections and resource consumption.
* Avoid creating duplicate subscriptions.
* Keep event payloads reasonably small.
* Use HTTP/2 where supported and beneficial.
* Configure load balancer and proxy idle timeouts appropriately.

For high-volume applications, consider a message broker or event-streaming system to distribute events across multiple application server instances.

# 🗁 Summary

Server-Sent Events provide a simple mechanism for real-time, one-way communication from a server to a browser over HTTP.

The browser uses the `EventSource` API to establish and maintain a connection, receive events, and automatically reconnect after temporary interruptions.

The server streams UTF-8 text using the `text/event-stream` content type. Event fields such as `data`, `event`, `id`, and `retry` provide the structure needed for application-level event delivery.

SSE is particularly useful for notifications, dashboards, activity feeds, and live status updates where communication primarily flows from the server to the client.

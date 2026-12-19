# Broadcast Channel API

The **Broadcast Channel API** allows different browsing contexts within the same origin to communicate with one another by sending and receiving messages.

A browsing context can be:

* A browser tab
* A browser window
* An iframe
* A worker

The API provides a simple publish-and-subscribe communication mechanism without requiring a server or manually managing shared storage.

Common use cases include:

* Synchronizing authentication state across tabs
* Broadcasting logout events
* Synchronizing application state
* Sharing notifications between tabs
* Coordinating background tasks
* Communicating between a page and a worker

# 🗁 How BroadcastChannel Works

A BroadcastChannel instance connects to a named communication channel.

Any compatible browsing context using the same channel name and origin can send and receive messages.

```text
Browser Tab A                  Browser Tab B
     |                              |
     |------ Create channel --------|
     |                              |
     |                              |------ Create channel
     |                              |
     |------ Post message --------->|
     |                              |
     |<------ Post message ---------|
     |                              |
```

Each participant creates its own BroadcastChannel instance using the same channel name.

Messages sent by one participant are delivered to other eligible participants listening on that channel.

# 🗁 Creating a Broadcast Channel

Use the `BroadcastChannel` constructor to create a communication channel.

```javascript
const channel = new BroadcastChannel("app-channel");
```

The constructor accepts a channel name as a string.

Different browsing contexts using the same name and origin can communicate through that channel.

```javascript
const channelA = new BroadcastChannel("notifications");
const channelB = new BroadcastChannel("notifications");
```

Both instances belong to the same logical channel when they are in compatible browsing contexts under the same origin and storage partition.

Channel names are case-sensitive.

# 🗁 Sending Messages

Use the `postMessage()` method to broadcast data to other participants.

```javascript
const channel = new BroadcastChannel("app-channel");

channel.postMessage("Hello from another tab");
```

The message is delivered asynchronously to other eligible BroadcastChannel objects listening on the same channel.

The sending BroadcastChannel object does not receive its own message.

# 🗁 Receiving Messages

Listen for incoming messages using the `message` event.

```javascript
const channel = new BroadcastChannel("app-channel");

channel.addEventListener("message", (event) => {
  console.log("Received:", event.data);
});
```

The received event provides useful information:

| Property | Description |
| --- | --- |
| `data` | The received message |
| `origin` | Origin of the message sender |
| `source` | Source of the message, generally `null` for BroadcastChannel messages |
| `ports` | Message ports associated with the event, generally an empty array |

The `data` property contains the message payload.

You can also use the `onmessage` property.

```javascript
const channel = new BroadcastChannel("app-channel");

channel.onmessage = (event) => {
  console.log(event.data);
};
```

Use either event listeners or event-handler properties according to your application's event management style.

# 🗁 Sending Structured Data

BroadcastChannel supports structured cloning, allowing many JavaScript values to be transmitted without manually converting them into JSON strings.

For example:

```javascript
const channel = new BroadcastChannel("app-channel");

channel.postMessage({
  type: "USER_UPDATED",
  payload: {
    id: 101,
    name: "John",
    role: "admin",
  },
});
```

Receive the object:

```javascript
const channel = new BroadcastChannel("app-channel");

channel.addEventListener("message", (event) => {
  const message = event.data;

  console.log(message.type);
  console.log(message.payload);
});
```

Structured cloning supports many built-in data types, including:

* Strings
* Numbers
* Booleans
* Arrays
* Plain objects
* Maps
* Sets
* Dates
* ArrayBuffers
* Typed arrays
* Blobs

Functions, DOM nodes, and several other values cannot be structured-cloned.

Attempting to send an unsupported value can throw a `DataCloneError`.

# 🗁 Message Types and Event Architecture

A practical application should define message types instead of broadcasting unrelated values without a consistent structure.

For example:

```javascript
const channel = new BroadcastChannel("app-events");

channel.postMessage({
  type: "AUTH_LOGOUT",
  timestamp: Date.now(),
});

channel.postMessage({
  type: "THEME_CHANGED",
  payload: {
    theme: "dark",
  },
});

channel.postMessage({
  type: "NOTIFICATION_RECEIVED",
  payload: {
    message: "Your order has been shipped",
  },
});
```

Handle different message types:

```javascript
const channel = new BroadcastChannel("app-events");

channel.addEventListener("message", (event) => {
  const message = event.data;

  switch (message.type) {
    case "AUTH_LOGOUT":
      handleLogout();
      break;

    case "THEME_CHANGED":
      applyTheme(message.payload.theme);
      break;

    case "NOTIFICATION_RECEIVED":
      showNotification(message.payload.message);
      break;

    default:
      console.warn("Unknown message type:", message.type);
  }
});
```

This approach makes cross-context communication easier to maintain as an application grows.

# 🗁 Synchronizing Authentication State

A common use case is synchronizing logout events across multiple tabs.

Suppose a user is logged in using several browser tabs. When the user logs out from one tab, other tabs should update their authentication state.

Create a shared authentication channel:

```javascript
const authChannel = new BroadcastChannel("auth-channel");
```

Broadcast the logout event:

```javascript
function logout() {
  localStorage.removeItem("access-token");

  authChannel.postMessage({
    type: "LOGOUT",
  });

  window.location.href = "/login";
}
```

Listen for logout events in other tabs:

```javascript
const authChannel = new BroadcastChannel("auth-channel");

authChannel.addEventListener("message", (event) => {
  if (event.data.type === "LOGOUT") {
    window.location.href = "/login";
  }
});
```

The receiving tabs can immediately respond to the logout event.

The actual authentication state should still be validated by the server. A broadcast message is a synchronization signal, not proof that a session is authenticated or revoked.

# 🗁 Synchronizing Application State

BroadcastChannel can synchronize application preferences between multiple tabs.

For example, when a user changes the theme in one tab, other tabs can update their interfaces.

```javascript
const themeChannel = new BroadcastChannel("theme-channel");

function changeTheme(theme) {
  document.documentElement.dataset.theme = theme;

  themeChannel.postMessage({
    type: "THEME_CHANGED",
    theme,
  });
}

themeChannel.addEventListener("message", (event) => {
  if (event.data.type === "THEME_CHANGED") {
    document.documentElement.dataset.theme = event.data.theme;
  }
});
```

This avoids repeatedly checking shared storage for preference changes.

# 🗁 Communication Between a Page and a Worker

BroadcastChannel also supports communication between a document and compatible workers.

For example, a page can send a message to a dedicated worker.

Main thread:

```javascript
const worker = new Worker("./worker.js");

const channel = new BroadcastChannel("worker-channel");

channel.postMessage({
  type: "START_TASK",
  payload: {
    taskId: 101,
  },
});
```

Worker:

```javascript
const channel = new BroadcastChannel("worker-channel");

channel.addEventListener("message", (event) => {
  if (event.data.type === "START_TASK") {
    console.log("Task started:", event.data.payload.taskId);
  }
});
```

Both contexts use the same channel name and compatible origin and storage partition.

For communication that belongs to one specific worker instance, the worker's built-in `postMessage()` and message events are often a more direct choice.

# 🗁 Closing a Channel

A BroadcastChannel object should be closed when it is no longer needed.

Use the `close()` method:

```javascript
const channel = new BroadcastChannel("app-channel");

channel.close();
```

Closing a channel:

* Releases the object's connection to the channel.
* Stops that object from receiving further messages.
* Prevents it from sending additional messages.

If the application needs communication again, create a new BroadcastChannel instance.

# 🗁 Managing Channel Lifecycle

In larger applications, channel creation and cleanup should be managed carefully.

For example:

```javascript
function createAppChannel() {
  const channel = new BroadcastChannel("app-channel");

  channel.addEventListener("message", (event) => {
    console.log("Received:", event.data);
  });

  return {
    send(message) {
      channel.postMessage(message);
    },

    close() {
      channel.close();
    },
  };
}

const appChannel = createAppChannel();

appChannel.send({
  type: "APP_STARTED",
});

// When communication is no longer needed:
appChannel.close();
```

This encapsulates channel management and provides a simple interface for application code.

# 🗁 BroadcastChannel vs localStorage

Both BroadcastChannel and localStorage can help coordinate state across browser tabs, but they work differently.

| Feature | BroadcastChannel | localStorage |
| --- | --- | --- |
| Primary purpose | Context communication | Persistent key-value storage |
| Message delivery | Direct message events | Storage change events |
| Data persistence | No | Yes |
| Structured data | Structured clone | Strings |
| Manual serialization | Usually unnecessary | Usually required |
| Same-tab notification | Sender does not receive its own message | Storage event does not fire in the document that made the change |
| Cleanup | Close channel | Remove or update stored values |

Use BroadcastChannel when the primary requirement is communication.

Use localStorage when data must persist across page reloads and browser sessions, subject to browser storage policies.

# 🗁 BroadcastChannel vs SharedWorker

A SharedWorker allows multiple browsing contexts to connect to a common worker instance.

A SharedWorker can coordinate communication and maintain shared in-memory state.

BroadcastChannel provides a simpler message-based mechanism without requiring a central worker.

| Feature | BroadcastChannel | SharedWorker |
| --- | --- | --- |
| Communication model | Broadcast messaging | Shared worker with connected ports |
| Central coordinator | Not required | Yes |
| Shared in-memory state | Not inherently | Can be maintained by worker |
| Setup complexity | Low | Higher |
| Communication | Same channel participants | Connected clients and worker |
| Typical use | Notifications and synchronization | Shared background tasks and coordination |

Choose BroadcastChannel for straightforward communication.

Choose SharedWorker when a centralized shared execution context is useful.

# 🗁 BroadcastChannel vs WebSocket

BroadcastChannel and WebSocket solve different communication problems.

| Feature | BroadcastChannel | WebSocket |
| --- | --- | --- |
| Communication scope | Compatible local browsing contexts | Network communication |
| Communication direction | Between participating contexts | Bidirectional client-server |
| Server communication | No direct server connection | Yes |
| Transport | Browser-managed messaging | WebSocket protocol |
| Typical use | Synchronizing tabs | Real-time network applications |

BroadcastChannel does not communicate directly with a remote server.

A WebSocket connection is appropriate when clients need real-time communication with a backend service.

# 🗁 Security Considerations

BroadcastChannel is restricted by origin and storage-partition boundaries, but applications should still validate received messages.

Important practices include:

* Validate the structure of incoming messages.
* Validate message types and payload properties.
* Do not treat messages as trusted authorization decisions.
* Avoid broadcasting access tokens or sensitive credentials.
* Keep communication channels scoped to the functionality that needs them.
* Close unused channels.
* Ensure that application state changes are validated independently.

A message from another same-origin context should not automatically be considered safe. Same-origin pages may include content or scripts that are not equally trusted.

# 🗁 Browser Support and Limitations

BroadcastChannel is supported by modern browsers and is available in several browsing contexts, including documents and workers.

However, there are important limitations:

* Communication is limited to compatible same-origin and storage-partition contexts.
* Messages are not stored for future participants.
* A participant does not receive its own messages.
* There is no built-in message history or replay.
* There is no built-in request-response mechanism.
* There is no guaranteed message delivery after a context closes.
* Unsupported values cannot be transmitted through structured cloning.
* It does not provide direct communication with remote servers.

If an application needs persistent messaging, offline delivery, or communication across different origins, another communication architecture may be necessary.

# 🗁 Practical Example: Cross-Tab Notification System

The following example demonstrates how multiple browser tabs can share notifications.

Create the channel:

```javascript
const notificationChannel = new BroadcastChannel(
  "notification-channel"
);
```

Broadcast a notification:

```javascript
function sendNotification(message) {
  notificationChannel.postMessage({
    type: "NEW_NOTIFICATION",
    payload: {
      message,
      createdAt: Date.now(),
    },
  });
}

sendNotification("A new order has been received");
```

Receive notifications:

```javascript
notificationChannel.addEventListener("message", (event) => {
  const { type, payload } = event.data;

  if (type === "NEW_NOTIFICATION") {
    console.log("Notification:", payload.message);
  }
});
```

Every other eligible tab listening to the same channel can receive the notification.

The sender does not receive its own message, so update the sending tab's interface separately if it also needs to display the notification.

# 🗁 Summary

The Broadcast Channel API provides a straightforward way for compatible browsing contexts to communicate through named message channels.

It uses `BroadcastChannel` to create a channel, `postMessage()` to send structured data, and message events to receive updates.

Unlike localStorage, it is designed primarily for communication rather than persistent storage. Unlike WebSocket, it does not communicate directly with remote servers.

It is particularly useful for cross-tab synchronization, authentication state updates, notifications, and communication between browser contexts and workers.

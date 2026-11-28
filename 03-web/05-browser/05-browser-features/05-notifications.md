# Notifications API

The Notifications API allows web applications to display system-level notifications outside the browser's webpage interface.

Notifications can inform users about important events even when they are viewing another tab or application.

Common use cases include:

* New messages and chat notifications.
* Email alerts.
* Order and payment updates.
* Background task completion.
* Calendar reminders.
* Social media activity.
* Progressive Web App (PWA) notifications.

# 🗁 What Is the Notifications API?

The Notifications API provides the `Notification` interface for displaying notifications to users.

It is accessed through the global `Notification` object.

```javascript
console.log(Notification);
```

The API allows applications to:

* Request notification permission.
* Display notifications.
* Customize notification titles and content.
* Handle notification interactions.
* Detect permission status.

Notifications are controlled by the browser and operating system. Their appearance can differ across platforms.

# 🗁 Checking Browser Support

Before using notifications, check whether the browser supports the API.

```javascript
if ("Notification" in window) {
  console.log("Notifications are supported");
} else {
  console.log("Notifications are not supported");
}
```

A reusable support check:

```javascript
function isNotificationSupported() {
  return "Notification" in window;
}
```

# 🗁 Notification Permission

Web applications must obtain permission before displaying notifications.

The `Notification.permission` property returns the current permission state.

```javascript
console.log(Notification.permission);
```

Possible values:

| Permission | Description |
| --- | --- |
| `granted` | The user has allowed notifications |
| `denied` | The user has blocked notifications |
| `default` | The user has not made a permission decision |

Example:

```javascript
if (Notification.permission === "granted") {
  console.log("Notifications are allowed");
} else if (Notification.permission === "denied") {
  console.log("Notifications are blocked");
} else {
  console.log("Permission has not been requested");
}
```

# 🗁 Requesting Notification Permission

The `Notification.requestPermission()` method asks the user for permission to display notifications.

```javascript
const permission = await Notification.requestPermission();

console.log(permission);
```

The method returns a Promise that resolves to the resulting permission state.

Example:

```javascript
async function requestNotificationPermission() {
  if (!("Notification" in window)) {
    console.log("Notifications are not supported");
    return;
  }

  const permission = await Notification.requestPermission();

  if (permission === "granted") {
    console.log("Permission granted");
  } else if (permission === "denied") {
    console.log("Permission denied");
  } else {
    console.log("Permission dismissed or unchanged");
  }
}
```

Request permission in response to a clear user action rather than automatically when the page loads.

# 🗁 Displaying a Basic Notification

The `Notification` constructor creates a notification.

Syntax:

```javascript
new Notification(title, options);
```

Parameters:

* `title`: The notification title.
* `options`: Optional configuration for the notification.

Example:

```javascript
const notification = new Notification("New Message", {
  body: "You have received a new message.",
  icon: "/images/notification-icon.png"
});
```

The browser displays the notification if permission is granted and the environment supports this notification mode.

# 🗁 Practical Example: Notification Button

HTML:

```html
<button id="notifyButton">
  Enable Notifications
</button>
```

JavaScript:

```javascript
const notifyButton = document.getElementById("notifyButton");

notifyButton.addEventListener("click", async () => {
  if (!("Notification" in window)) {
    alert("Notifications are not supported.");
    return;
  }

  const permission = await Notification.requestPermission();

  if (permission === "granted") {
    new Notification("Welcome!", {
      body: "Notifications are now enabled.",
      icon: "/images/icon.png"
    });
  }
});
```

This example requests permission after a user clicks the button and displays a notification if permission is granted.

# 🗁 Notification Options

The Notification constructor accepts an options object.

Common options include:

| Option | Description |
| --- | --- |
| `body` | Main notification text |
| `icon` | Notification icon |
| `badge` | Small monochrome notification badge |
| `image` | Image displayed in supported notification interfaces |
| `tag` | Identifier used to group or replace notifications |
| `data` | Application-defined data associated with the notification |
| `requireInteraction` | Requests that the notification remain available until user interaction |
| `silent` | Requests that the notification be silent |
| `timestamp` | Notification timestamp |
| `vibrate` | Vibration pattern on supported devices |
| `actions` | Notification action buttons where supported |

Example:

```javascript
new Notification("Order Update", {
  body: "Your order has been shipped.",
  icon: "/images/logo.png",
  badge: "/images/badge.png",
  tag: "order-123",
  data: {
    orderId: 123
  },
  requireInteraction: true
});
```

Not every option is supported by every browser or operating system.

# 🗁 Handling Notification Click Events

The `click` event fires when the user activates a notification.

```javascript
const notification = new Notification("New Message", {
  body: "Click to open your inbox."
});

notification.addEventListener("click", () => {
  console.log("Notification clicked");

  window.focus();
});
```

A page-created notification can use this event to focus the existing browser window or navigate within the current page.

For applications that need reliable background notification handling, use a Service Worker.

# 🗁 Closing Notifications

The `close()` method closes a notification.

```javascript
const notification = new Notification("Temporary Alert", {
  body: "This notification will close shortly."
});

setTimeout(() => {
  notification.close();
}, 5000);
```

The browser may also close notifications automatically according to its own policies.

Avoid relying on exact notification display durations because they vary across platforms.

# 🗁 Notification Events

Notifications support several events.

| Event | Description |
| --- | --- |
| `show` | Fired when the notification is displayed |
| `click` | Fired when the notification is activated |
| `close` | Fired when the notification is closed |
| `error` | Fired when a notification error occurs |

Example:

```javascript
const notification = new Notification("System Alert", {
  body: "A background task has completed."
});

notification.addEventListener("show", () => {
  console.log("Notification displayed");
});

notification.addEventListener("click", () => {
  console.log("Notification activated");
});

notification.addEventListener("close", () => {
  console.log("Notification closed");
});

notification.addEventListener("error", (event) => {
  console.error("Notification error:", event);
});
```

# 🗁 Using Tags to Replace Notifications

The `tag` option identifies notifications that belong to the same group.

When a new notification uses an existing tag, the browser may replace the previous notification instead of displaying another separate one.

Example:

```javascript
new Notification("Download Progress", {
  body: "Download started",
  tag: "download-status"
});

new Notification("Download Progress", {
  body: "Download completed",
  tag: "download-status"
});
```

This is useful for:

* Download progress.
* Message updates.
* Order status changes.
* Repeated alerts for the same event.

Replacement behavior depends on the browser and notification environment.

# 🗁 The `data` Property

The `data` option allows application-defined data to be associated with a notification.

```javascript
const notification = new Notification("New Order", {
  body: "A new order has arrived.",
  data: {
    orderId: 105,
    customerId: 42
  }
});
```

Access the data through:

```javascript
console.log(notification.data);
```

This is useful when an application needs to associate a notification with a specific record or action.

For Service Worker notifications, the same concept is available through the notification event and its associated notification object.

# 🗁 Notifications and Secure Contexts

The Notifications API generally requires a secure context.

Production applications should use HTTPS.

Localhost is generally treated as a potentially trustworthy origin for development.

Check whether the current page is running in a secure context:

```javascript
console.log(window.isSecureContext);
```

A value of `true` indicates that the document is considered a secure context.

# 🗁 Notifications and Service Workers

The `Notification` constructor is intended for notifications created from a document context.

For background notifications and Progressive Web Apps, use the Service Worker Notifications API.

A Service Worker can display notifications even when the application page is not currently open.

Example:

```javascript
async function showServiceWorkerNotification() {
  if (!("serviceWorker" in navigator)) {
    throw new Error("Service Workers are not supported");
  }

  const registration = await navigator.serviceWorker.ready;

  await registration.showNotification("New Message", {
    body: "You have received a new message.",
    icon: "/images/icon.png"
  });
}
```

The Service Worker registration provides the `showNotification()` method.

This is the recommended approach for persistent web application notifications.

# 🗁 Handling Notification Clicks in a Service Worker

Service Worker notification events are handled inside the Service Worker script.

```javascript
self.addEventListener("notificationclick", (event) => {
  event.notification.close();

  event.waitUntil(
    self.clients.openWindow("/messages")
  );
});
```

This example:

* Closes the notification.
* Opens the messages page when the user clicks it.
* Uses `event.waitUntil()` to keep the event alive while the operation completes.

For a more advanced application, use `clients.matchAll()` to find and focus an existing application window before opening another one.

# 🗁 Difference Between Page Notifications and Service Worker Notifications

| Feature | Page Notification | Service Worker Notification |
| --- | --- | --- |
| Created with | `new Notification()` | `registration.showNotification()` |
| Execution context | Document | Service Worker |
| Background notification support | Limited | Supported |
| Works without an open page | No | Can |
| Event handling | Page event listeners | Service Worker event listeners |
| Common use | Simple foreground alerts | PWAs and background alerts |

# 🗁 Notifications vs Push API

The Notifications API and Push API are related but serve different purposes.

**Notifications API:**

Displays notifications to users.

**Push API:**

Allows a Service Worker to receive push messages from a push service, including when the web application is not open.

A typical push notification workflow:

```text
Application
    |
    v
Request notification permission
    |
    v
Register Service Worker
    |
    v
Subscribe using PushManager
    |
    v
Send subscription to backend
    |
    v
Backend sends push message
    |
    v
Service Worker receives push event
    |
    v
Display notification
```

The Push API requires a push service and backend integration. Merely requesting notification permission does not enable remote push notifications.

# 🗁 Practical Example: Notification Utility

The following utility checks browser support, requests permission when needed, and displays a notification.

```javascript
async function showNotification(title, body) {
  if (!("Notification" in window)) {
    throw new Error("Notifications are not supported");
  }

  if (!window.isSecureContext) {
    throw new Error("Notifications require a secure context");
  }

  let permission = Notification.permission;

  if (permission === "default") {
    permission = await Notification.requestPermission();
  }

  if (permission !== "granted") {
    console.log("Notification permission was not granted");
    return;
  }

  const notification = new Notification(title, {
    body,
    icon: "/images/icon.png"
  });

  notification.addEventListener("click", () => {
    window.focus();
  });

  return notification;
}
```

Usage:

```javascript
document
  .getElementById("notifyButton")
  .addEventListener("click", async () => {
    try {
      await showNotification(
        "Task Completed",
        "Your report is ready."
      );
    } catch (error) {
      console.error(error);
    }
  });
```

# 🗁 Common Mistakes

* Requesting notification permission immediately when a page loads.
* Assuming permission is automatically granted.
* Attempting to display notifications without checking browser support.
* Ignoring secure-context requirements.
* Using page-created notifications for background notification workflows.
* Assuming all notification options work across browsers.
* Assuming notifications remain visible for a fixed duration.
* Confusing the Notifications API with the Push API.
* Failing to handle notification click events.
* Sending excessive or irrelevant notifications.

# 🗁 Best Practices

* Request permission after a meaningful user action.
* Explain why notifications are useful before requesting permission.
* Check browser support and permission state.
* Use HTTPS in production.
* Use Service Worker notifications for background functionality.
* Use tags to avoid duplicate or repetitive notifications.
* Keep notification titles and messages concise.
* Handle click events to provide useful navigation.
* Respect the user's notification preferences.
* Avoid sending notifications without meaningful information.
* Test behavior across browsers and operating systems.

# 🗁 Key Takeaways

* The Notifications API displays system-level notifications from web applications.
* `Notification.permission` reports the current permission state.
* `Notification.requestPermission()` requests user permission.
* `new Notification()` creates a document-context notification.
* `notification.close()` closes a notification.
* Notification events include `show`, `click`, `close`, and `error`.
* The `tag` option can help replace related notifications.
* Service Workers provide background notification functionality.
* The Push API enables remote push-message delivery.
* Good notification design respects user consent and avoids unnecessary interruptions.

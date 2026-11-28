# Notifications API

The **Notifications API** allows web applications to display system-level notifications outside the browser's webpage content.

Notifications can appear even when the user is viewing another application or browser tab.

They are commonly used for:

* Chat and messaging alerts.
* Email notifications.
* Background task updates.
* Order and delivery status updates.
* Calendar reminders.
* Social media notifications.
* Web application alerts.

The primary interface is:

```javascript
Notification
```

The Notifications API works with browser permission controls and, in supported cases, Service Workers for persistent notifications.

# 🗁 What Are Web Notifications?

Web notifications are messages displayed by the browser through the operating system's notification system.

Unlike ordinary HTML elements, notifications are not restricted to the current webpage.

For example, a messaging application can display a notification when a new message arrives, even if the user is currently working in another application.

A notification can contain:

* Title.
* Body text.
* Icon.
* Badge.
* Image.
* Timestamp.
* Action buttons.
* Optional interaction data.

The exact appearance depends on the browser and operating system.

# 🗁 Browser Requirements

The Notifications API generally requires a secure context.

Supported environments include:

* HTTPS websites.
* Local development environments such as `localhost`.

Check whether notifications are supported:

```javascript
if ("Notification" in window) {
  console.log("Notifications are supported.");
} else {
  console.log("Notifications are not supported.");
}
```

Browser support and notification behavior may differ across desktop and mobile environments.

# 🗁 Notification Permission

A website must obtain permission before displaying notifications.

The browser provides three permission states:

| State | Meaning |
|---|---|
| `granted` | The user has allowed notifications |
| `denied` | The user has blocked notifications |
| `default` | The user has not made a decision |

Check the current permission:

```javascript
console.log(Notification.permission);
```

Example:

```javascript
if (Notification.permission === "granted") {
  console.log("Notifications are allowed.");
} else if (Notification.permission === "denied") {
  console.log("Notifications are blocked.");
} else {
  console.log("Permission has not been requested.");
}
```

# 🗁 Requesting Notification Permission

Use `Notification.requestPermission()` to request permission from the user.

```javascript
async function requestNotificationPermission() {
  const permission = await Notification.requestPermission();

  console.log(permission);
}
```

The method returns a Promise that resolves to one of the permission states.

A practical implementation:

```html
<button id="enableNotifications">
  Enable Notifications
</button>
```

```javascript
const button = document.querySelector("#enableNotifications");

button.addEventListener("click", async () => {
  const permission = await Notification.requestPermission();

  console.log("Permission:", permission);
});
```

Permission requests should be initiated through a meaningful user interaction, such as clicking an enable-notifications button.

Avoid requesting notification permission immediately when a page loads.

# 🗁 Displaying a Basic Notification

Once permission has been granted, create a notification using the `Notification` constructor.

```javascript
if (Notification.permission === "granted") {
  new Notification("Hello!", {
    body: "This is a browser notification."
  });
}
```

The constructor accepts:

* A notification title.
* An optional configuration object.

The browser displays the notification through its notification system.

# 🗁 Notification Options

The Notification API supports several configuration properties.

```javascript
const notification = new Notification("New Message", {
  body: "You have received a new message.",
  icon: "/images/notification-icon.png",
  badge: "/images/badge.png",
  tag: "new-message",
  requireInteraction: true,
  data: {
    messageId: 123
  }
});
```

Important options:

| Option | Description |
|---|---|
| `body` | Notification message |
| `icon` | Image displayed as the notification icon |
| `badge` | Small notification badge image where supported |
| `image` | Additional notification image where supported |
| `tag` | Identifier used to group or replace notifications |
| `data` | Custom structured data associated with the notification |
| `requireInteraction` | Requests that the notification remain visible until user interaction or dismissal |
| `silent` | Requests silent notification behavior |
| `renotify` | Controls whether a replacement notification should alert again |
| `timestamp` | Notification timestamp |
| `dir` | Text direction |
| `lang` | Language of the notification content |

Not all options are supported consistently across browsers and operating systems.

# 🗁 Notification Events

Notifications support events that allow applications to respond to user interactions.

Important events include:

| Event | Purpose |
|---|---|
| `show` | Triggered when the notification is displayed |
| `click` | Triggered when the notification is clicked |
| `close` | Triggered when the notification is closed |
| `error` | Triggered when an error occurs |

Example:

```javascript
const notification = new Notification("New Message", {
  body: "You have a new message."
});

notification.addEventListener("show", () => {
  console.log("Notification displayed.");
});

notification.addEventListener("click", () => {
  console.log("Notification clicked.");
});

notification.addEventListener("close", () => {
  console.log("Notification closed.");
});

notification.addEventListener("error", event => {
  console.error("Notification error:", event);
});
```

These events are useful for managing notification interactions.

# 🗁 Handling Notification Clicks

The `click` event allows an application to respond when the user selects a notification.

```javascript
const notification = new Notification("New Message", {
  body: "Click to open your inbox."
});

notification.addEventListener("click", () => {
  window.focus();

  notification.close();
});
```

For example, a messaging application can navigate the user to the relevant conversation.

```javascript
const notification = new Notification("New Message", {
  body: "You received a message from Alex.",
  data: {
    conversationId: "conversation-123"
  }
});

notification.addEventListener("click", () => {
  const conversationId = notification.data.conversationId;

  window.location.href = `/messages/${conversationId}`;
});
```

The exact navigation behavior should be adapted to the application's routing system.

# 🗁 Closing Notifications

Use the `close()` method to close a notification programmatically.

```javascript
const notification = new Notification("Processing", {
  body: "Your request is being processed."
});

// Close the notification
notification.close();
```

You can also close a notification after a delay:

```javascript
const notification = new Notification("Saved", {
  body: "Your changes were saved successfully."
});

setTimeout(() => {
  notification.close();
}, 5000);
```

The browser and operating system may control notification visibility and dismissal behavior, so applications should not rely on an exact display duration.

# 🗁 Notification Tags

The `tag` property identifies related notifications.

It can help prevent duplicate notifications by allowing a newer notification to replace an existing notification with the same tag.

```javascript
new Notification("Download Progress", {
  body: "Download started.",
  tag: "download-status"
});

new Notification("Download Progress", {
  body: "Download completed.",
  tag: "download-status"
});
```

When the browser supports the relevant behavior, the second notification replaces the previous notification with the same tag.

This is useful for:

* Download progress.
* Order status updates.
* Repeated alerts.
* Background task updates.

# 🗁 Notification Data

The `data` property stores custom information associated with a notification.

```javascript
const notification = new Notification("New Order", {
  body: "A new order has been received.",
  data: {
    orderId: 9876,
    status: "pending"
  }
});

notification.addEventListener("click", () => {
  console.log(notification.data.orderId);
});
```

The application can use this information to determine what content to display when the user interacts with the notification.

For persistent notifications, the corresponding Service Worker notification events provide access to the notification's data.

# 🗁 Persistent Notifications

The `Notification` constructor creates a non-persistent notification associated with the current page.

For persistent notifications, use the Service Worker API:

```javascript
const registration = await navigator.serviceWorker.ready;

await registration.showNotification("New Message", {
  body: "You have received a new message.",
  icon: "/images/icon.png"
});
```

Persistent notifications are managed through a Service Worker registration.

They can remain available independently of the page that initiated them.

This makes them useful for Progressive Web Apps and applications that need notification interactions even when their pages are not open.

# 🗁 Service Worker Notification Events

Persistent notifications use Service Worker events.

The most important events are:

* `notificationclick`
* `notificationclose`

Example Service Worker code:

```javascript
self.addEventListener("notificationclick", event => {
  event.notification.close();

  event.waitUntil(
    clients.openWindow("/messages")
  );
});
```

This example closes the notification and opens the application's messages page.

The `waitUntil()` method tells the browser that the event handler has asynchronous work to complete.

Handle notification interactions in the Service Worker rather than relying on the page's `Notification` instance.

# 🗁 Notification Click with Existing Tabs

A Service Worker can check whether the application already has an open window before opening another one.

```javascript
self.addEventListener("notificationclick", event => {
  event.notification.close();

  event.waitUntil(
    clients.matchAll({
      type: "window",
      includeUncontrolled: true
    }).then(windowClients => {
      for (const client of windowClients) {
        if (client.url.includes("/messages") && "focus" in client) {
          return client.focus();
        }
      }

      return clients.openWindow("/messages");
    })
  );
});
```

This helps avoid unnecessary duplicate application windows.

# 🗁 Checking Notification Support and Permission

A robust application should check support and permission before displaying a notification.

```javascript
async function showNotification(title, options = {}) {
  if (!("Notification" in window)) {
    console.log("Notifications are not supported.");
    return;
  }

  if (Notification.permission !== "granted") {
    console.log("Notification permission is not granted.");
    return;
  }

  new Notification(title, options);
}
```

Usage:

```javascript
showNotification("Task Completed", {
  body: "Your background task has finished."
});
```

For persistent notifications, use a Service Worker registration's `showNotification()` method instead.

# 🗁 Complete Basic Notification Example

The following example demonstrates:

* Checking notification support.
* Requesting permission.
* Displaying a notification.
* Handling notification clicks.
* Closing a notification.

HTML:

```html
<div>
  <button id="enableButton">
    Enable Notifications
  </button>

  <button id="notifyButton" disabled>
    Show Notification
  </button>
</div>

<p id="status">Notifications are not enabled.</p>
```

JavaScript:

```javascript
const enableButton = document.querySelector("#enableButton");
const notifyButton = document.querySelector("#notifyButton");
const status = document.querySelector("#status");

async function enableNotifications() {
  if (!("Notification" in window)) {
    status.textContent = "Notifications are not supported.";
    return;
  }

  const permission = await Notification.requestPermission();

  if (permission === "granted") {
    status.textContent = "Notifications are enabled.";
    notifyButton.disabled = false;
  } else if (permission === "denied") {
    status.textContent = "Notification permission was denied.";
  } else {
    status.textContent = "Notification permission was not granted.";
  }
}

function showNotification() {
  if (Notification.permission !== "granted") {
    status.textContent = "Notification permission is unavailable.";
    return;
  }

  const notification = new Notification("Task Completed", {
    body: "Your task has been completed successfully.",
    icon: "/images/notification-icon.png",
    tag: "task-completed",
    data: {
      taskId: 123
    }
  });

  notification.addEventListener("click", () => {
    console.log("Task ID:", notification.data.taskId);

    window.focus();

    notification.close();
  });

  notification.addEventListener("close", () => {
    console.log("Notification dismissed.");
  });
}

enableButton.addEventListener("click", enableNotifications);
notifyButton.addEventListener("click", showNotification);
```

This example uses non-persistent notifications. A production application that needs background notification delivery should use a Service Worker and, where appropriate, the Push API.

# 🗁 Notifications vs Push Notifications

Notifications and push notifications are related but different technologies.

| Feature | Notifications API | Push API |
|---|---|---|
| Main purpose | Display notifications | Receive messages from a push service |
| Data source | Application code | Push service |
| Background delivery | Requires suitable background integration | Designed for background message delivery |
| Service Worker | Used for persistent notifications | Required for handling push events |
| Typical use | User-triggered alerts | Server-triggered updates |

A push notification workflow commonly involves:

* The application registers a Service Worker.
* The user grants notification permission.
* The application subscribes to a push service using the Push API.
* The server sends a message to the push service.
* The browser delivers a push event to the Service Worker.
* The Service Worker displays a notification.

The Notifications API displays the notification, while the Push API provides a mechanism for receiving messages.

# 🗁 Security and Privacy

Notifications can expose sensitive information on a user's screen, including messages, financial updates, and personal reminders.

Follow these practices:

* Request permission only when the user understands the feature.
* Do not repeatedly prompt users who have denied permission.
* Avoid displaying sensitive information in notification bodies.
* Use generic notification text when privacy is important.
* Provide notification settings within the application.
* Avoid excessive or unnecessary notifications.
* Handle notification clicks safely.
* Validate notification-related data before using it.
* Respect the user's browser and operating system settings.

# 🗁 Browser Compatibility

The Notifications API is supported by modern browsers, but behavior differs between platforms.

Important differences include:

* Permission request behavior.
* Notification appearance.
* Notification action support.
* Persistent notification support.
* Service Worker integration.
* Mobile browser restrictions.
* Background execution behavior.

Some mobile environments require notifications to be displayed through a Service Worker rather than the page-level `Notification` constructor.

Always test notification functionality on the target browsers and operating systems.

# 🗁 Production Best Practices

* Check for `Notification` support before accessing it.
* Request permission after a meaningful user interaction.
* Check `Notification.permission` before displaying notifications.
* Prefer persistent notifications for Service Worker-based applications.
* Use meaningful titles and concise messages.
* Use tags to manage related notifications.
* Store only necessary information in notification data.
* Handle notification clicks in the appropriate context.
* Avoid exposing sensitive content.
* Avoid excessive notifications.
* Provide users with notification preferences.
* Use the Push API when server-triggered background notifications are required.

# 🗁 Summary

The Notifications API allows web applications to display system-level notifications outside the webpage.

Its primary features include:

* `Notification.requestPermission()` for requesting permission.
* `Notification.permission` for checking permission state.
* `new Notification()` for creating non-persistent notifications.
* `notification.close()` for closing a notification.
* `ServiceWorkerRegistration.showNotification()` for displaying persistent notifications.

The Notifications API can also work with Service Workers and the Push API to support background notification workflows.

It is particularly useful for messaging applications, Progressive Web Apps, reminders, and real-time user updates.

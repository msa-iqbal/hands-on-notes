# Service Workers

Service Workers are browser APIs that allow web applications to run background JavaScript independently of a web page.

A Service Worker acts as an intermediary between a web application, the browser, and the network. It can intercept network requests, manage cached resources, and support offline functionality.

Service Workers are a fundamental technology behind Progressive Web Apps (PWAs).

Common use cases include:

* Offline web applications.
* Network request interception.
* Caching static assets.
* Serving cached content when offline.
* Background synchronization.
* Push notifications.
* Improving application resilience.
* Reducing unnecessary network requests.

# 🗁 Understanding Service Workers

Normally, a browser page requests resources directly from the network or browser cache.

A Service Worker introduces an additional layer between the application and network requests.

```text
Browser
│
├── Web Application
│   │
│   └── Network Request
│       │
│       ▼
│   Service Worker
│       │
│       ├── Cache Storage
│       │
│       └── Network
│
└── Rendered Page
```

The Service Worker can decide whether to:

* Return a cached response.
* Fetch a resource from the network.
* Return a custom response.
* Use a fallback page.
* Combine cached and network data.

Unlike ordinary JavaScript running in a page, a Service Worker does not directly control the DOM.

It communicates with pages through messaging APIs.

# 🗁 Service Worker vs Web Worker

Both Service Workers and Web Workers execute JavaScript outside the main page thread, but they serve different purposes.

| Feature | Web Worker | Service Worker |
| --- | --- | --- |
| Main purpose | Background computation | Network and application lifecycle management |
| DOM access | No | No |
| Lifecycle | Associated with its owner | Browser-managed event-driven lifecycle |
| Network interception | No | Yes, through Fetch events |
| Offline support | Not its primary purpose | Yes |
| Cache Storage | Available | Available |
| Registration | Not required | Required |
| Communication | Message passing | Message passing and client APIs |

Use Dedicated Workers for computational tasks.

Use Service Workers for network interception, caching, offline support, and other browser-managed background capabilities.

# 🗁 Service Worker Requirements

Before using Service Workers, understand their execution requirements.

* Service Workers require a secure context.
* HTTPS is required in production.
* `localhost` is generally treated as a trustworthy origin for development.
* Service Workers are scoped to an origin and registration scope.
* They operate independently of individual page lifecycles.
* Their lifecycle is controlled by the browser.

Check browser support:

```javascript
if ("serviceWorker" in navigator) {
  console.log("Service Workers are supported.");
} else {
  console.log("Service Workers are not supported.");
}
```

# 🗁 Registering a Service Worker

A Service Worker must be registered before it can control a web application.

Use `navigator.serviceWorker.register()`.

**Main JavaScript file**

```javascript
if ("serviceWorker" in navigator) {
  window.addEventListener("load", async () => {
    try {
      const registration =
        await navigator.serviceWorker.register("/service-worker.js");

      console.log("Service Worker registered:", registration.scope);
    } catch (error) {
      console.error("Service Worker registration failed:", error);
    }
  });
}
```

**service-worker.js**

```javascript
self.addEventListener("install", (event) => {
  console.log("Service Worker installed.");
});

self.addEventListener("activate", (event) => {
  console.log("Service Worker activated.");
});
```

The registration method returns a Promise that resolves to a `ServiceWorkerRegistration` object.

The registration manages the worker's lifecycle and provides access to related information.

# 🗁 Service Worker Lifecycle

A Service Worker has a lifecycle managed by the browser.

Its main lifecycle stages are:

* Registration.
* Installation.
* Waiting.
* Activation.
* Running.
* Termination.

```text
Register
   │
   ▼
Install
   │
   ▼
Installed
   │
   ▼
Waiting (if an older worker controls clients)
   │
   ▼
Activate
   │
   ▼
Active
   │
   ▼
Browser-managed execution
```

The browser may terminate an idle Service Worker and start it again when an event needs processing.

Therefore, Service Workers should not rely on global variables to preserve important state between events.

# 🗁 Install Event

The `install` event fires when a Service Worker is installing.

It is commonly used to prepare essential application resources.

For example, cache static assets during installation.

```javascript
const CACHE_NAME = "app-cache-v1";

const ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js",
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS);
    })
  );
});
```

The `event.waitUntil()` method tells the browser that the installation depends on the completion of the supplied Promise.

If the Promise rejects, installation fails.

This is useful because the browser should not consider the worker successfully installed if essential resources could not be cached.

# 🗁 skipWaiting()

When a new Service Worker installs while an older worker is controlling clients, the new worker normally waits before activating.

You can request immediate activation using `skipWaiting()`.

```javascript
self.addEventListener("install", (event) => {
  event.waitUntil(
    self.skipWaiting()
  );
});
```

This allows the newly installed worker to move toward activation without waiting for the older worker's controlled clients to disappear.

Use it carefully because the new worker may activate while existing pages are still running older application code.

# 🗁 Activate Event

The `activate` event fires when the Service Worker becomes active.

It is commonly used to remove outdated caches and perform cleanup.

```javascript
const CACHE_NAME = "app-cache-v2";

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    })
  );
});
```

The `event.waitUntil()` method keeps the activation process pending until cleanup finishes.

Cache cleanup should be carefully scoped. Avoid deleting caches belonging to unrelated application features or other registrations.

# 🗁 clients.claim()

By default, a newly activated Service Worker does not automatically take control of every already-open page immediately.

Use `clients.claim()` to request control of eligible uncontrolled clients within the registration's scope.

```javascript
self.addEventListener("activate", (event) => {
  event.waitUntil(
    self.clients.claim()
  );
});
```

This can allow the active worker to control pages without requiring them to reload.

Be aware that pages may have loaded application resources before the new worker took control.

# 🗁 Understanding ServiceWorkerRegistration

The registration object represents a Service Worker registration.

```javascript
const registration = await navigator.serviceWorker.register(
  "/service-worker.js"
);
```

Important properties include:

| Property | Description |
| --- | --- |
| `scope` | The registration's scope URL. |
| `active` | The active Service Worker, if available. |
| `installing` | The worker currently installing, if available. |
| `waiting` | The installed worker waiting to activate, if available. |
| `navigationPreload` | Navigation preload management interface. |
| `pushManager` | Push subscription management interface. |

Example:

```javascript
console.log(registration.scope);
console.log(registration.active);
console.log(registration.waiting);
console.log(registration.installing);
```

# 🗁 Service Worker Scope

The scope determines which URLs a Service Worker registration can control.

For example:

```javascript
navigator.serviceWorker.register("/service-worker.js");
```

By default, the scope is based on the directory containing the worker script.

A worker at:

```text
/service-worker.js
```

normally has the scope:

```text
/
```

A worker at:

```text
/app/service-worker.js
```

normally has the scope:

```text
/app/
```

You can specify a narrower scope during registration:

```javascript
navigator.serviceWorker.register("/service-worker.js", {
  scope: "/dashboard/",
});
```

A Service Worker cannot normally control pages outside its permitted scope.

To use a broader scope than the worker script's directory, the server must explicitly permit it through the `Service-Worker-Allowed` response header.

# 🗁 Fetch Event

One of the most important Service Worker features is the ability to intercept network requests.

The `fetch` event fires for requests made by controlled clients and for relevant worker-originated requests.

```javascript
self.addEventListener("fetch", (event) => {
  console.log("Request:", event.request.url);
});
```

Use `event.respondWith()` to provide a response for the intercepted request.

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request)
  );
});
```

This example forwards the request to the network and returns its response.

A Service Worker can also return a custom response.

```javascript
self.addEventListener("fetch", (event) => {
  if (event.request.url.endsWith("/hello")) {
    event.respondWith(
      new Response("Hello from Service Worker!", {
        headers: {
          "Content-Type": "text/plain",
        },
      })
    );
  }
});
```

`respondWith()` must be called synchronously during the event handler, although the Promise passed to it can resolve asynchronously.

# 🗁 Cache Storage API

Cache Storage allows applications to store and retrieve HTTP request and response pairs.

It is commonly used by Service Workers to implement offline functionality.

The global `caches` object provides access to Cache Storage.

```javascript
const cache = await caches.open("app-cache-v1");
```

Important Cache Storage methods:

| Method | Purpose |
| --- | --- |
| `caches.open()` | Opens or creates a named cache. |
| `caches.keys()` | Returns cache names. |
| `caches.delete()` | Deletes a named cache. |
| `caches.match()` | Searches available caches for a matching request. |
| `cache.add()` | Fetches a resource and stores its response. |
| `cache.addAll()` | Fetches and stores multiple resources. |
| `cache.put()` | Stores a request and response pair. |
| `cache.match()` | Retrieves a matching response. |
| `cache.delete()` | Deletes a matching cached request. |

# 🗁 Caching Static Assets

A common strategy is to cache essential resources during installation.

```javascript
const CACHE_NAME = "static-cache-v1";

const ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js",
  "/offline.html",
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS);
    })
  );
});
```

The browser stores these resources in Cache Storage.

The application can then use them when network access is unavailable.

# 🗁 Cache First Strategy

The Cache First strategy checks the cache before accessing the network.

It is useful for static assets that do not change frequently.

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    })
  );
});
```

Request flow:

```text
Request
   │
   ▼
Check Cache
   │
   ├── Found ──► Return Cached Response
   │
   └── Missing ──► Fetch from Network
```

This strategy provides fast responses for cached resources but may serve outdated content unless cache invalidation is managed.

# 🗁 Network First Strategy

The Network First strategy tries the network before using cached data.

It is useful for resources that should remain relatively fresh.

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    fetch(event.request)
      .then((response) => {
        return response;
      })
      .catch(async () => {
        const cachedResponse = await caches.match(event.request);

        return cachedResponse || new Response(
          "You are offline.",
          {
            status: 503,
            headers: {
              "Content-Type": "text/plain",
            },
          }
        );
      })
  );
});
```

Request flow:

```text
Request
   │
   ▼
Network Request
   │
   ├── Success ──► Return Network Response
   │
   └── Failure ──► Check Cache
                       │
                       ├── Found ──► Return Cached Response
                       │
                       └── Missing ──► Return Fallback
```

This strategy prioritizes fresh data while retaining an offline fallback.

# 🗁 Stale While Revalidate Strategy

Stale While Revalidate returns cached content immediately when available while requesting an updated version from the network.

It is useful when fast responses are important and slightly outdated content is acceptable.

```javascript
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.open("dynamic-cache-v1").then(async (cache) => {
      const cachedResponse = await cache.match(event.request);

      const networkResponsePromise = fetch(event.request)
        .then((response) => {
          if (response.ok) {
            cache.put(event.request, response.clone());
          }

          return response;
        });

      return cachedResponse || networkResponsePromise;
    })
  );
});
```

The cache receives updated content when the network request succeeds.

For production implementations, also handle network failures when no cached response exists and carefully restrict which requests are eligible for caching.

# 🗁 Offline Fallback Pages

An application can provide a dedicated offline page when navigation requests fail.

```javascript
const CACHE_NAME = "app-cache-v1";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        "/",
        "/offline.html",
      ]);
    })
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.mode === "navigate") {
    event.respondWith(
      fetch(event.request).catch(async () => {
        const cache = await caches.open(CACHE_NAME);

        return cache.match("/offline.html");
      })
    );
  }
});
```

This implementation provides an offline fallback for navigation requests.

It does not automatically make all application functionality available offline. Required data and application resources must also be cached or stored locally.

# 🗁 Background Synchronization

Background Sync allows a Service Worker to retry certain operations when network connectivity becomes available.

For example, an application can store unsent form submissions locally and request synchronization later.

```javascript
const registration = await navigator.serviceWorker.ready;

if ("sync" in registration) {
  await registration.sync.register("submit-pending-data");
}
```

The Service Worker listens for the `sync` event.

```javascript
self.addEventListener("sync", (event) => {
  if (event.tag === "submit-pending-data") {
    event.waitUntil(
      submitPendingData()
    );
  }
});

async function submitPendingData() {
  console.log("Processing pending submissions...");
}
```

Background Sync support varies by browser.

It is not a guarantee that the browser will execute the task immediately or at a particular time.

# 🗁 Push Notifications

Service Workers can receive push events and display notifications.

The Push API allows a server to send messages to a subscribed application.

**Service Worker**

```javascript
self.addEventListener("push", (event) => {
  const data = event.data
    ? event.data.json()
    : {
        title: "New Notification",
        body: "You have a new message.",
      };

  event.waitUntil(
    self.registration.showNotification(data.title, {
      body: data.body,
      icon: "/icons/icon-192.png",
    })
  );
});
```

A notification can also respond to user interaction.

```javascript
self.addEventListener("notificationclick", (event) => {
  event.notification.close();

  event.waitUntil(
    self.clients.openWindow("/")
  );
});
```

Push subscriptions, permission handling, and server-side push delivery are separate parts of the notification system.

# 🗁 Communication Between Page and Service Worker

A page can communicate with its active Service Worker using `postMessage()`.

**Main thread**

```javascript
const registration = await navigator.serviceWorker.ready;

if (registration.active) {
  registration.active.postMessage({
    type: "HELLO",
    message: "Hello Service Worker!",
  });
}
```

**service-worker.js**

```javascript
self.addEventListener("message", (event) => {
  console.log("Message from page:", event.data);
});
```

The Service Worker can respond through the source message port when the page provides one.

**Main thread**

```javascript
const registration = await navigator.serviceWorker.ready;

const messageChannel = new MessageChannel();

messageChannel.port1.addEventListener("message", (event) => {
  console.log("Response:", event.data);
});

messageChannel.port1.start();

registration.active.postMessage(
  {
    type: "GET_STATUS",
  },
  [messageChannel.port2]
);
```

**service-worker.js**

```javascript
self.addEventListener("message", (event) => {
  if (event.data.type === "GET_STATUS") {
    event.ports[0].postMessage({
      status: "Service Worker is active.",
    });
  }
});
```

`MessageChannel` creates two connected ports that allow direct communication between the page and worker.

# 🗁 Detecting Service Worker Updates

The browser checks for updated Service Worker scripts during registration and other update checks.

You can listen for updates using the registration object.

```javascript
const registration = await navigator.serviceWorker.register(
  "/service-worker.js"
);

registration.addEventListener("updatefound", () => {
  const newWorker = registration.installing;

  newWorker.addEventListener("statechange", () => {
    console.log("Worker state:", newWorker.state);
  });
});
```

Possible worker states include:

| State | Meaning |
| --- | --- |
| `installing` | The worker is being installed. |
| `installed` | Installation completed; the worker may be waiting or ready to activate. |
| `activating` | The worker is being activated. |
| `activated` | The worker is active. |
| `redundant` | The worker has been discarded or replaced. |

An application can notify users when a new version is available and allow them to refresh when appropriate.

# 🗁 Unregistering a Service Worker

Use `unregister()` to remove a Service Worker registration.

```javascript
const registration = await navigator.serviceWorker.getRegistration();

if (registration) {
  const result = await registration.unregister();

  console.log("Unregistered:", result);
}
```

Unregistering prevents the registration from being used for future control and updates.

It does not automatically delete Cache Storage or immediately stop every already-running worker operation.

Delete associated caches separately when required.

```javascript
const cacheNames = await caches.keys();

await Promise.all(
  cacheNames.map((name) => caches.delete(name))
);
```

Be careful not to delete caches belonging to unrelated features or registrations.

# 🗁 Complete Service Worker Example

A basic offline-capable application can use the following structure:

```text
project/
│
├── index.html
├── styles.css
├── app.js
├── offline.html
└── service-worker.js
```

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Offline Application</title>
  <link rel="stylesheet" href="/styles.css">
</head>
<body>
  <h1>My Offline Application</h1>

  <p id="status">Checking connection...</p>

  <script src="/app.js"></script>
</body>
</html>
```

**app.js**

```javascript
const status = document.querySelector("#status");

status.textContent = navigator.onLine
  ? "You are online."
  : "You are offline.";

window.addEventListener("online", () => {
  status.textContent = "You are online.";
});

window.addEventListener("offline", () => {
  status.textContent = "You are offline.";
});

if ("serviceWorker" in navigator) {
  window.addEventListener("load", async () => {
    try {
      const registration =
        await navigator.serviceWorker.register("/service-worker.js");

      console.log("Service Worker registered:", registration.scope);
    } catch (error) {
      console.error("Registration failed:", error);
    }
  });
}
```

**service-worker.js**

```javascript
const CACHE_NAME = "offline-app-v1";

const ASSETS = [
  "/",
  "/index.html",
  "/styles.css",
  "/app.js",
  "/offline.html",
];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS);
    })
  );
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((cacheNames) => {
      return Promise.all(
        cacheNames
          .filter((name) => name !== CACHE_NAME)
          .map((name) => caches.delete(name))
      );
    }).then(() => {
      return self.clients.claim();
    })
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.method !== "GET") {
    return;
  }

  if (event.request.mode === "navigate") {
    event.respondWith(
      fetch(event.request).catch(async () => {
        const cache = await caches.open(CACHE_NAME);

        return cache.match("/offline.html");
      })
    );

    return;
  }

  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      return cachedResponse || fetch(event.request);
    })
  );
});
```

**offline.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Offline</title>
</head>
<body>
  <h1>You are offline</h1>

  <p>Please check your internet connection and try again.</p>
</body>
</html>
```

Run the application using a local development server that supports secure contexts.

The first successful visit installs the worker and caches the required resources. Subsequent navigation requests can use the offline fallback when the network is unavailable.

# 🗁 Browser DevTools

Browser developer tools provide interfaces for inspecting Service Workers.

In Chromium-based browsers:

* Open Developer Tools.
* Navigate to the Application panel.
* Select Service Workers.
* Inspect the registered worker and its scope.
* Check whether it is installing, waiting, or active.
* Update or unregister the worker.
* Inspect Cache Storage.
* Clear site storage during testing.

These tools are useful for debugging lifecycle issues, stale caches, and offline behavior.

# 🗁 Security Considerations

Service Workers have significant access to application network traffic, so security is important.

* Serve production applications over HTTPS.
* Register workers from trusted application scripts.
* Use a restrictive Content Security Policy.
* Validate messages received from pages.
* Avoid caching sensitive responses without a deliberate security design.
* Do not cache authenticated or personalized data indiscriminately.
* Handle cache versioning carefully.
* Understand the worker's scope before registration.
* Avoid returning stale security-sensitive content.
* Do not assume that a cached response is always safe or current.

A compromised Service Worker can affect requests made by pages it controls. Protecting the worker script and its update process is therefore important.

# 🗁 Best Practices

* Keep the Service Worker focused on caching and background application tasks.
* Use versioned cache names.
* Delete only caches managed by your application.
* Cache essential resources during installation.
* Use `event.waitUntil()` for asynchronous lifecycle work.
* Use `event.respondWith()` to provide fetch responses.
* Handle network failures and missing cached resources.
* Avoid caching requests indiscriminately.
* Implement an appropriate update strategy.
* Avoid relying on persistent global variables.
* Close unnecessary communication ports.
* Test both online and offline behavior.
* Inspect Service Worker lifecycle states in DevTools.
* Use a library such as Workbox when a project needs more advanced caching strategies.

# 🗁 Summary

Service Workers are event-driven browser workers that act as an intermediary between web applications and network resources.

Their major capabilities include:

* Intercepting network requests.
* Managing Cache Storage.
* Supporting offline experiences.
* Providing fallback responses.
* Handling background synchronization.
* Receiving push events.
* Displaying notifications.
* Coordinating application behavior through messaging.

Service Workers are a foundational technology for building reliable offline-capable web applications and Progressive Web Apps.

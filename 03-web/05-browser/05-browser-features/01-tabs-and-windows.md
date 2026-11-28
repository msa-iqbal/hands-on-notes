# Browser Tabs and Windows

Browser tabs and windows allow web applications to open, manage, communicate with, and navigate between browsing contexts.

JavaScript provides several APIs through the `window` object for working with tabs and windows. These APIs are useful for authentication flows, payment pages, documentation links, OAuth redirects, and multi-window applications.

# 🗁 What Are Browser Tabs and Windows?

A **browser window** is a top-level browsing interface. It can contain one or more tabs.

A **browser tab** is a browsing context that displays a document independently of other tabs.

Each tab generally has its own:

* `Window` object.
* `Document` object.
* JavaScript execution context.
* Navigation history.
* Session history.
* Storage access, subject to origin and browser rules.

A browser tab is represented in JavaScript by its `Window` object.

# 🗁 The `window.open()` Method

The `window.open()` method opens a URL in a new browsing context or navigates an existing named context.

Syntax:

```javascript
window.open(url, target, features);
```

Parameters:

* `url`: The URL to open.
* `target`: The browsing context name or special target.
* `features`: Optional window features, such as dimensions.

Example:

```javascript
const newWindow = window.open(
  "https://example.com",
  "_blank"
);
```

This requests that the browser open the URL in a new tab or window, depending on browser settings.

The method returns:

* A `WindowProxy` reference when a browsing context is successfully opened.
* `null` when the browser blocks the operation or does not provide a reference.

```javascript
const newWindow = window.open("https://example.com");

if (newWindow) {
  console.log("New browsing context opened");
} else {
  console.log("Popup was blocked");
}
```

# 🗁 The `target` Parameter

The `target` parameter determines where the URL should open.

Common values:

| Target | Description |
| --- | --- |
| `_blank` | Opens a new browsing context |
| `_self` | Opens in the current browsing context |
| `_parent` | Opens in the parent browsing context |
| `_top` | Opens in the top-level browsing context |
| Named target | Opens or reuses a context with that name |

Example:

```javascript
window.open("/dashboard", "_self");
```

This navigates the current tab to `/dashboard`.

A named target can reuse an existing browsing context:

```javascript
window.open("/reports", "reportsWindow");

window.open("/analytics", "reportsWindow");
```

If the named context remains available and accessible, the second call navigates that same context rather than requesting another one.

# 🗁 Window Features

The third parameter accepts a comma-separated list of window features.

```javascript
const reportWindow = window.open(
  "/reports",
  "reportWindow",
  "width=1000,height=700,resizable=yes,scrollbars=yes"
);
```

Common features include:

| Feature | Purpose |
| --- | --- |
| `width` | Requested window width |
| `height` | Requested window height |
| `left` | Requested horizontal position |
| `top` | Requested vertical position |
| `resizable` | Requests whether the window can be resized |
| `scrollbars` | Requests scrollbars |

Modern browsers may ignore or restrict some window features. A request for a separate window does not guarantee that the browser will create one rather than a tab.

# 🗁 Popup Blockers and User Activation

Browsers generally restrict opening new windows unless the operation is directly associated with a user action.

This helps prevent unwanted popups.

A user-triggered operation is usually permitted:

```html
<button id="openButton">Open Documentation</button>

<script>
  document
    .getElementById("openButton")
    .addEventListener("click", () => {
      window.open(
        "https://developer.mozilla.org",
        "_blank"
      );
    });
</script>
```

An automatic popup may be blocked:

```javascript
// May be blocked by the browser
window.open("https://example.com", "_blank");
```

Asynchronous operations can also lose transient user activation:

```javascript
button.addEventListener("click", async () => {
  await fetch("/api/check");

  // May be blocked because user activation may have expired
  window.open("/result", "_blank");
});
```

When a new browsing context must be opened after asynchronous work, consider opening it synchronously during the user interaction and navigating it after the operation completes.

```javascript
button.addEventListener("click", async () => {
  const newWindow = window.open("about:blank", "_blank");

  if (!newWindow) {
    return;
  }

  try {
    const response = await fetch("/api/report");

    if (!response.ok) {
      throw new Error("Unable to load report");
    }

    const data = await response.json();

    newWindow.location.href = data.url;
  } catch (error) {
    newWindow.close();
    console.error(error);
  }
});
```

Validate URLs received from external services before navigating to them.

# 🗁 The `WindowProxy` Object

The value returned by `window.open()` is generally a `WindowProxy`.

It provides a reference to another browsing context.

```javascript
const childWindow = window.open(
  "/child.html",
  "_blank"
);

console.log(childWindow);
```

When same-origin restrictions permit, the parent can access properties of the child window:

```javascript
if (childWindow) {
  console.log(childWindow.location.href);
  console.log(childWindow.document.title);
}
```

Cross-origin restrictions prevent unrestricted access to another origin's document and JavaScript objects.

Some limited operations, such as calling `postMessage()`, remain available across origins.

# 🗁 The `window.opener` Property

When a page is opened using `window.open()`, the newly opened page may receive a reference to the opening page through `window.opener`.

Example:

```javascript
// Parent page
const childWindow = window.open(
  "/child.html",
  "_blank"
);
```

Inside `child.html`:

```javascript
console.log(window.opener);
```

The child page can use this reference to communicate with or navigate the opener, subject to browser security restrictions.

For security-sensitive external links, prevent an untrusted destination from controlling the original page.

Using `noopener`:

```javascript
window.open(
  "https://external.example",
  "_blank",
  "noopener"
);
```

For links, use:

```html
<a
  href="https://external.example"
  target="_blank"
  rel="noopener noreferrer"
>
  Open External Website
</a>
```

* `noopener` prevents the opened page from receiving a usable `window.opener` reference.
* `noreferrer` prevents the browser from sending the referrer information and also implies `noopener`.

Modern browsers commonly provide implicit `noopener` behavior for links with `target="_blank"`, but explicitly declaring the relationship is still useful for clarity.

# 🗁 Closing a Window

The `window.close()` method requests that the current browsing context close.

```javascript
window.close();
```

A script can also close a window reference returned by `window.open()`:

```javascript
const popup = window.open("/popup.html", "_blank");

if (popup) {
  popup.close();
}
```

Browsers generally restrict scripts from closing tabs or windows that the user opened independently.

A window opened by a script is generally eligible for script-controlled closing, subject to browser policies.

# 🗁 Checking Whether a Window Is Closed

The `closed` property indicates whether a referenced browsing context has been closed.

```javascript
const popup = window.open("/popup.html", "_blank");

if (popup) {
  console.log(popup.closed);
}
```

It is useful when managing child windows.

```javascript
if (popup && !popup.closed) {
  popup.focus();
}
```

The `focus()` method requests that the referenced window receive focus. Browsers may ignore the request.

# 🗁 Parent, Child, and Top Windows

Browser contexts can have parent-child relationships, especially when iframes are involved.

Important properties:

| Property | Description |
| --- | --- |
| `window.parent` | Reference to the parent browsing context |
| `window.top` | Reference to the top-level browsing context |
| `window.self` | Reference to the current browsing context |
| `window.opener` | Reference to the context that opened the current context |

Example:

```javascript
console.log(window.self === window);
console.log(window.parent);
console.log(window.top);
```

For a top-level page:

```javascript
console.log(window.parent === window);
console.log(window.top === window);
```

For an iframe, `window.parent` normally references the containing page.

Access to parent or child document contents remains subject to the same-origin policy.

# 🗁 Detecting Whether a Page Is Inside an Iframe

The `window.top` and `window.self` properties can help determine whether a document is embedded.

```javascript
const isFramed = window.top !== window.self;

console.log(isFramed);
```

Cross-origin restrictions may prevent access to properties of the top-level window, but comparing these window references is permitted.

This check is useful for applications that need to distinguish embedded pages from top-level pages.

# 🗁 Communicating Between Windows

The `postMessage()` API enables communication between different browsing contexts, including cross-origin windows.

Parent page:

```javascript
const childWindow = window.open(
  "https://child.example",
  "_blank"
);

childWindow?.postMessage(
  {
    type: "GREETING",
    message: "Hello from parent"
  },
  "https://child.example"
);
```

Child page:

```javascript
window.addEventListener("message", (event) => {
  if (event.origin !== "https://parent.example") {
    return;
  }

  console.log(event.data);
});
```

Always validate the sender's origin before processing incoming messages.

When sending sensitive information, use an exact target origin instead of `"*"`.

The `message` event provides useful properties:

* `event.data`: The received message.
* `event.origin`: The sender's origin.
* `event.source`: A reference to the sending browsing context.

# 🗁 Cross-Origin Opener Policy

The Cross-Origin-Opener-Policy (COOP) response header controls whether a document shares a browsing context group with cross-origin documents.

Example:

```http
Cross-Origin-Opener-Policy: same-origin
```

This can isolate a page from cross-origin opener relationships.

COOP is useful for:

* Reducing cross-origin window interference.
* Improving browsing context isolation.
* Enabling certain powerful browser capabilities when combined with other required headers.

A strict COOP policy can affect communication between windows and may cause opener references to be unavailable or disconnected.

# 🗁 Using `window.open()` with Authentication

Authentication flows sometimes open a separate window for an identity provider.

Example:

```javascript
const authWindow = window.open(
  "/auth/start",
  "authWindow",
  "width=600,height=700"
);
```

The authentication page can notify the original page after completing the flow:

```javascript
window.opener?.postMessage(
  {
    type: "AUTH_SUCCESS"
  },
  "https://app.example"
);

window.close();
```

The original page listens for the result:

```javascript
window.addEventListener("message", (event) => {
  if (event.origin !== "https://app.example") {
    return;
  }

  if (event.data?.type === "AUTH_SUCCESS") {
    console.log("Authentication completed");
  }
});
```

In production, the authentication flow should validate the message origin, expected message structure, and transaction state. OAuth implementations should use the appropriate protocol protections, including `state` and PKCE where applicable.

# 🗁 Opening a New Tab with an HTML Link

JavaScript is not required to open a new tab.

Use an anchor element:

```html
<a
  href="https://developer.mozilla.org"
  target="_blank"
  rel="noopener noreferrer"
>
  Visit MDN
</a>
```

This approach provides native browser behavior and works without JavaScript.

It is generally preferable for ordinary navigation.

# 🗁 Practical Example: Managing a Report Window

The following example opens a report page and reuses the same named browsing context.

```html
<button id="openReport">Open Report</button>

<script>
  let reportWindow = null;

  document
    .getElementById("openReport")
    .addEventListener("click", () => {
      if (reportWindow && !reportWindow.closed) {
        reportWindow.focus();
        reportWindow.location.href = "/reports";
        return;
      }

      reportWindow = window.open(
        "/reports",
        "reportWindow",
        "width=1000,height=700"
      );

      if (!reportWindow) {
        console.error("Unable to open report window");
      }
    });
</script>
```

This example demonstrates:

* Opening a browsing context.
* Reusing a named window.
* Checking whether a window is closed.
* Requesting focus.
* Handling popup blocking.

# 🗁 Browser Compatibility and Limitations

Browser window management is affected by browser security policies and user preferences.

Important considerations:

* Popup blockers can prevent `window.open()`.
* Browsers may open new contexts as tabs instead of separate windows.
* Window dimensions and positioning may be restricted.
* Cross-origin access is controlled by the same-origin policy.
* `window.close()` is restricted for independently opened tabs.
* `focus()` is a request, not a guarantee.
* COOP can change opener relationships.
* Private browsing and browser extensions may affect behavior.

# 🗁 Best Practices

* Prefer HTML links for ordinary navigation.
* Open popups only in response to meaningful user actions.
* Check whether `window.open()` returned a usable reference.
* Use named targets when intentionally reusing a browsing context.
* Use `noopener` for untrusted external destinations.
* Validate message origins when using `postMessage()`.
* Avoid exposing sensitive data through cross-window messages.
* Do not rely on popup dimensions or positioning being honored.
* Handle cases where users close a popup manually.
* Keep authentication and payment flows aligned with their security protocols.

# 🗁 Key Takeaways

* `window.open()` opens or reuses a browsing context.
* `window.close()` requests that a script-controlled context close.
* `window.opener` references the context that opened the current page.
* `window.parent` and `window.top` describe browsing context relationships.
* `window.postMessage()` enables controlled communication between windows.
* Popup blockers restrict unsolicited window creation.
* The same-origin policy limits cross-origin document access.
* `noopener` helps prevent an opened page from controlling its opener.
* Browser behavior and user settings determine how tabs and windows are presented.

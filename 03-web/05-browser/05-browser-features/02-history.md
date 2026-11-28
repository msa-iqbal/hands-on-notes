# Browser History

Browser history is the record of documents visited within a browser's browsing context. It allows users to navigate backward and forward through previously visited pages.

JavaScript provides the History API through the `window.history` object. Web applications use this API to manage navigation, update URLs, and support single-page application (SPA) routing without requiring a full document reload for every navigation.

# 🗁 What Is Browser History?

Browser history is a sequence of session history entries associated with a browsing context.

A history entry can represent a document navigation or a same-document navigation, such as changing the URL with `history.pushState()`.

For example:

```text
/home
/about
/products
/products/123
```

A user can navigate through these entries using the browser's Back and Forward buttons.

Each browser tab maintains its own session history.

# 🗁 The History API

The History API is available through the `history` property of the `window` object.

```javascript
console.log(window.history);
```

You can also access it directly:

```javascript
console.log(history);
```

Important properties and methods:

| Property or Method | Description |
| --- | --- |
| `history.length` | Number of entries in the session history |
| `history.state` | State associated with the current history entry |
| `history.back()` | Navigates to the previous history entry |
| `history.forward()` | Navigates to the next history entry |
| `history.go()` | Moves through session history |
| `history.pushState()` | Adds a new same-document history entry |
| `history.replaceState()` | Updates the current history entry |

# 🗁 The `history.length` Property

The `length` property returns the number of entries in the current browsing context's session history.

```javascript
console.log(history.length);
```

Example:

```javascript
if (history.length > 1) {
  console.log("There are multiple history entries");
}
```

Important: `history.length` does not reveal the URLs of those entries or reliably indicate whether the current page can navigate backward within your application.

The browser may include entries that existed before the current page was opened.

# 🗁 Navigating Backward

The `history.back()` method navigates to the previous session history entry.

```javascript
history.back();
```

It behaves similarly to clicking the browser's Back button.

Example:

```html
<button id="backButton">Go Back</button>

<script>
  document
    .getElementById("backButton")
    .addEventListener("click", () => {
      history.back();
    });
</script>
```

If there is no previous entry, the method does not navigate to another page.

# 🗁 Navigating Forward

The `history.forward()` method navigates to the next session history entry.

```javascript
history.forward();
```

It behaves similarly to clicking the browser's Forward button.

Example:

```javascript
document
  .getElementById("forwardButton")
  .addEventListener("click", () => {
    history.forward();
  });
```

Forward navigation is available only when a forward history entry exists.

# 🗁 The `history.go()` Method

The `history.go()` method moves through session history by a specified number of entries.

Syntax:

```javascript
history.go(delta);
```

Examples:

```javascript
// Move backward one entry
history.go(-1);

// Move backward two entries
history.go(-2);

// Move forward one entry
history.go(1);

// Reload the current entry
history.go(0);
```

The `delta` argument determines the relative position:

* Negative values move backward.
* Positive values move forward.
* Zero reloads the current entry.

If the requested entry does not exist, the browser does not navigate.

# 🗁 The `popstate` Event

The `popstate` event fires when the active history entry changes through certain session history traversal operations.

Common triggers include:

* Clicking the browser's Back button.
* Clicking the browser's Forward button.
* Calling `history.back()`.
* Calling `history.forward()`.
* Calling `history.go()` when it causes a history traversal.

Example:

```javascript
window.addEventListener("popstate", (event) => {
  console.log("History entry changed");
  console.log("Current state:", event.state);
  console.log("Current URL:", location.href);
});
```

Important behavior:

* `pushState()` does not immediately trigger `popstate`.
* `replaceState()` does not trigger `popstate`.
* `popstate` is associated with traversing to another session history entry.
* The event's `state` property contains the state associated with the activated entry.

This event is particularly important for client-side routing.

# 🗁 The `history.pushState()` Method

The `pushState()` method adds a new entry to the session history without performing a full page navigation.

Syntax:

```javascript
history.pushState(state, unused, url);
```

Parameters:

* `state`: A serializable state object associated with the new entry.
* `unused`: Reserved parameter; pass an empty string.
* `url`: Optional new URL for the entry.

Example:

```javascript
history.pushState(
  { page: "about" },
  "",
  "/about"
);
```

The browser URL changes to `/about` without reloading the document.

The new entry becomes the active history entry.

Example:

```javascript
history.pushState(
  { page: "products" },
  "",
  "/products"
);

console.log(location.pathname);
```

Output:

```text
/products
```

The URL must satisfy the same-origin restrictions for the current document. The method does not allow arbitrary cross-origin URL changes.

The state value must be serializable using the structured serialization mechanism. Avoid storing large or unnecessary objects in history state.

# 🗁 The `history.replaceState()` Method

The `replaceState()` method updates the current session history entry instead of adding a new one.

Syntax:

```javascript
history.replaceState(state, unused, url);
```

Example:

```javascript
history.replaceState(
  { page: "dashboard" },
  "",
  "/dashboard"
);
```

The current history entry is updated.

Unlike `pushState()`, `replaceState()` does not create another entry.

Use it when the current entry should be modified without changing the user's Back and Forward navigation sequence.

Common use cases:

* Updating the current route.
* Replacing temporary URLs.
* Adding state to the current entry.
* Normalizing URLs without creating additional history entries.

# 🗁 Difference Between `pushState()` and `replaceState()`

| Feature | `pushState()` | `replaceState()` |
| --- | --- | --- |
| Creates a new entry | Yes | No |
| Updates the current URL | Yes, when a URL is supplied | Yes, when a URL is supplied |
| Preserves the previous entry | Yes | No, it replaces the current entry |
| Triggers `popstate` immediately | No | No |
| Common use | New client-side route | Updating the current route |

Example:

```javascript
history.pushState(
  { page: "products" },
  "",
  "/products"
);

history.pushState(
  { page: "about" },
  "",
  "/about"
);

history.replaceState(
  { page: "company" },
  "",
  "/company"
);
```

The history sequence now contains the earlier entry, followed by `/products`, followed by the current `/company` entry.

# 🗁 The `history.state` Property

The `history.state` property returns the state associated with the current history entry.

```javascript
history.pushState(
  { page: "profile", userId: 42 },
  "",
  "/profile"
);

console.log(history.state);
```

Output:

```javascript
{
  page: "profile",
  userId: 42
}
```

You can access the same state after navigating away and returning to that entry through browser history traversal.

Example:

```javascript
window.addEventListener("popstate", (event) => {
  console.log(event.state);
});
```

Use history state for small navigation-related data, not as a replacement for application storage or a backend database.

# 🗁 Building a Simple Client-Side Router

A single-page application can use the History API to change routes without reloading the entire document.

Example:

```html
<nav>
  <button data-route="/">Home</button>
  <button data-route="/about">About</button>
  <button data-route="/contact">Contact</button>
</nav>

<main id="app"></main>

<script>
  const app = document.getElementById("app");

  function renderRoute(path) {
    const routes = {
      "/": "<h1>Home Page</h1>",
      "/about": "<h1>About Page</h1>",
      "/contact": "<h1>Contact Page</h1>"
    };

    app.innerHTML = routes[path] ?? "<h1>404 - Not Found</h1>";
  }

  function navigate(path) {
    history.pushState(
      { path },
      "",
      path
    );

    renderRoute(path);
  }

  document.querySelectorAll("[data-route]").forEach((button) => {
    button.addEventListener("click", () => {
      navigate(button.dataset.route);
    });
  });

  window.addEventListener("popstate", () => {
    renderRoute(location.pathname);
  });

  renderRoute(location.pathname);
</script>
```

This example demonstrates:

* Changing the URL without reloading the document.
* Adding navigation entries with `pushState()`.
* Rendering content based on the current route.
* Handling browser Back and Forward navigation with `popstate`.

For production applications, use safe DOM rendering rather than inserting untrusted content through `innerHTML`. A complete router should also handle route parameters, query strings, error states, and server-side fallback routing.

# 🗁 Handling Initial Page Loads

A client-side router must render the correct page when a user directly opens a URL.

For example, a user might visit:

```text
https://example.com/products
```

The server must return the application entry document for supported client-side routes.

Otherwise, a direct request to `/products` may return a server-side 404 before JavaScript can run.

The application should initialize its route using the current URL:

```javascript
function getCurrentRoute() {
  return location.pathname;
}

renderRoute(getCurrentRoute());
```

Configure the web server or hosting platform to serve the application entry document for routes managed by the client-side router.

# 🗁 The `hashchange` Event

The `hashchange` event fires when the URL fragment changes.

The fragment is the portion of a URL following the `#` character.

Example:

```javascript
window.addEventListener("hashchange", () => {
  console.log(location.hash);
});
```

Changing the fragment:

```javascript
location.hash = "#settings";
```

The browser updates the URL:

```text
https://example.com/#settings
```

The event is useful for:

* Legacy client-side routing.
* Navigating to sections within a document.
* Simple URL-based application state.
* Supporting bookmarkable page sections.

Important: `pushState()` and `replaceState()` do not trigger `hashchange`, even when they update the URL fragment.

# 🗁 History API vs Hash-Based Navigation

| Feature | History API | Hash-Based Navigation |
| --- | --- | --- |
| Main API | `pushState()` | `location.hash` |
| URL format | `/products` | `/#/products` |
| Full page reload | Not required | Not required |
| Back and Forward support | Yes | Yes |
| Event | `popstate` | `hashchange` |
| Server configuration | Usually requires route fallback | Often works without path fallback |

Modern applications generally prefer the History API for clean URLs, provided the server is configured to support client-side routes.

# 🗁 The `pageshow` Event and History Navigation

The `pageshow` event fires when a document becomes visible through certain navigation operations.

It can also fire when a page is restored from the back-forward cache (bfcache).

Example:

```javascript
window.addEventListener("pageshow", (event) => {
  console.log("Page is visible");

  if (event.persisted) {
    console.log("Page was restored from the back-forward cache");
  }
});
```

The `persisted` property indicates whether the page was restored from the back-forward cache.

The browser may preserve a page's previous state when restoring it from this cache.

Applications should not assume that every Back or Forward navigation causes a complete document reload.

# 🗁 Back-Forward Cache (bfcache)

The back-forward cache is a browser optimization that stores a snapshot of a page so it can be restored quickly when users navigate backward or forward.

It can preserve:

* DOM state.
* JavaScript heap state.
* Form input values.
* Scroll position.
* Many other parts of the page's previous state.

When a page is restored from bfcache, the browser may resume the existing page rather than loading it from scratch.

Listen for `pageshow` and `pagehide` when lifecycle-specific handling is required.

```javascript
window.addEventListener("pagehide", (event) => {
  console.log("Page is being hidden");
  console.log("Persisted:", event.persisted);
});

window.addEventListener("pageshow", (event) => {
  console.log("Page is being shown");
  console.log("Persisted:", event.persisted);
});
```

Avoid unnecessary unload handlers and other patterns that can interfere with bfcache eligibility.

# 🗁 Common Mistakes

* Assuming `history.length` reveals the current URL's position in the history stack.
* Expecting `pushState()` to trigger `popstate`.
* Expecting `replaceState()` to create a new history entry.
* Using the History API to navigate to a different origin.
* Forgetting to handle Back and Forward navigation in an SPA.
* Updating the URL without updating the rendered application.
* Failing to configure server-side route fallback.
* Treating `hashchange` and `popstate` as interchangeable.
* Assuming every history navigation reloads the document.
* Using history state to store large application datasets.

# 🗁 Best Practices

* Use `pushState()` when adding a new navigable application route.
* Use `replaceState()` when modifying the current history entry.
* Listen for `popstate` to synchronize application state with browser navigation.
* Initialize the application from the current URL.
* Keep route rendering separate from navigation logic.
* Use `URL` and `URLSearchParams` to parse and construct URLs.
* Configure server-side fallback for client-managed routes.
* Use `pageshow` when handling pages restored from bfcache.
* Keep history state small and serializable.
* Ensure browser Back and Forward controls work naturally.

# 🗁 Key Takeaways

* `window.history` provides access to the current browsing context's session history.
* `history.back()`, `history.forward()`, and `history.go()` perform history traversal.
* `history.pushState()` adds a new entry without a full document navigation.
* `history.replaceState()` updates the current entry.
* `popstate` handles traversal between history entries.
* `hashchange` handles URL fragment changes.
* `pageshow` and `pagehide` help manage document lifecycle events.
* The back-forward cache can restore pages without reloading them.
* The History API is a core building block of modern single-page application routing.

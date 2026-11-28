# Location

The Location API provides information about the current document's URL and allows JavaScript to navigate to other URLs.

The browser exposes this functionality through the `window.location` object.

It is commonly used for:

* Reading the current URL.
* Accessing the hostname and pathname.
* Reading query parameters and URL fragments.
* Redirecting users to another page.
* Reloading the current document.
* Modifying URL components.

# 🗁 What Is the Location Object?

The `location` object represents the URL of the current document.

```javascript
console.log(window.location);
```

You can also access it directly:

```javascript
console.log(location);
```

Example URL:

```text
https://example.com:8080/products?id=42&category=books#details
```

The `location` object exposes different parts of this URL.

# 🗁 Location Properties

Important properties of the `Location` object:

| Property | Example Value | Description |
| --- | --- | --- |
| `href` | `https://example.com:8080/products?id=42&category=books#details` | Complete URL |
| `protocol` | `https:` | URL protocol |
| `host` | `example.com:8080` | Hostname and port |
| `hostname` | `example.com` | Hostname |
| `port` | `8080` | Port number |
| `pathname` | `/products` | URL path |
| `search` | `?id=42&category=books` | Query string |
| `hash` | `#details` | URL fragment |
| `origin` | `https://example.com:8080` | Origin |
| `username` | Empty string | URL username |
| `password` | Empty string | URL password |

Example:

```javascript
console.log(location.href);
console.log(location.protocol);
console.log(location.hostname);
console.log(location.pathname);
console.log(location.search);
console.log(location.hash);
console.log(location.origin);
```

# 🗁 The `location.href` Property

The `href` property returns the complete URL of the current document.

```javascript
console.log(location.href);
```

It can also be used to navigate to another URL.

```javascript
location.href = "https://example.com";
```

This performs a navigation to the specified URL.

The following is equivalent:

```javascript
window.location.href = "https://example.com";
```

You can also use:

```javascript
location.assign("https://example.com");
```

# 🗁 The `location.protocol` Property

The `protocol` property returns the URL scheme, including the trailing colon.

```javascript
console.log(location.protocol);
```

Possible values include:

```text
https:
http:
file:
```

Example:

```javascript
if (location.protocol === "https:") {
  console.log("Secure HTTP connection");
}
```

The protocol alone does not establish whether every operation performed by the page is secure.

# 🗁 The `location.host` Property

The `host` property returns the hostname and port, when a port is specified.

```javascript
console.log(location.host);
```

For:

```text
https://example.com:8080/products
```

Output:

```text
example.com:8080
```

# 🗁 The `location.hostname` Property

The `hostname` property returns the hostname without the port.

```javascript
console.log(location.hostname);
```

Output:

```text
example.com
```

It is useful when determining which host is serving the current document.

# 🗁 The `location.port` Property

The `port` property returns the URL's explicit port number.

```javascript
console.log(location.port);
```

For:

```text
https://example.com:8080
```

Output:

```text
8080
```

If no port is explicitly specified, the property usually returns an empty string, even when the protocol has a default port.

# 🗁 The `location.pathname` Property

The `pathname` property returns the path portion of the URL.

```javascript
console.log(location.pathname);
```

For:

```text
https://example.com/products/electronics
```

Output:

```text
/products/electronics
```

Example:

```javascript
if (location.pathname === "/dashboard") {
  console.log("Dashboard page");
}
```

# 🗁 The `location.search` Property

The `search` property returns the query string, including the leading `?`.

```javascript
console.log(location.search);
```

For:

```text
https://example.com/products?id=42&category=books
```

Output:

```text
?id=42&category=books
```

Use `URLSearchParams` to read individual query parameters.

```javascript
const params = new URLSearchParams(location.search);

console.log(params.get("id"));
console.log(params.get("category"));
```

Output:

```text
42
books
```

# 🗁 The `location.hash` Property

The `hash` property returns the URL fragment, including the leading `#`.

```javascript
console.log(location.hash);
```

For:

```text
https://example.com/products#details
```

Output:

```text
#details
```

You can update the fragment:

```javascript
location.hash = "reviews";
```

The browser updates the URL and may navigate to the corresponding element if one exists in the document.

# 🗁 The `location.origin` Property

The `origin` property returns the origin of the current URL.

An origin consists of:

* Scheme or protocol.
* Hostname.
* Port, when non-default.

```javascript
console.log(location.origin);
```

For:

```text
https://example.com:8080/products
```

Output:

```text
https://example.com:8080
```

The origin is important for understanding the same-origin policy and browser security boundaries.

# 🗁 Navigating to Another URL with `location.assign()`

The `assign()` method navigates the current browsing context to a new URL.

```javascript
location.assign("https://example.com/about");
```

It creates a new session history entry, allowing the user to navigate back to the previous page.

Example:

```javascript
document
  .getElementById("aboutButton")
  .addEventListener("click", () => {
    location.assign("/about");
  });
```

# 🗁 Replacing the Current URL with `location.replace()`

The `replace()` method navigates to a new URL while replacing the current session history entry.

```javascript
location.replace("https://example.com/dashboard");
```

Unlike `assign()`, it does not preserve the current entry as a separate Back-navigation destination.

Common use cases:

* Redirecting away from an expired authentication page.
* Replacing temporary redirect pages.
* Preventing users from returning to an intermediate navigation step.

Example:

```javascript
if (!isAuthenticated) {
  location.replace("/login");
}
```

Use this carefully because the current page is removed from the session history sequence.

# 🗁 Difference Between `assign()` and `replace()`

| Feature | `assign()` | `replace()` |
| --- | --- | --- |
| Navigates to another URL | Yes | Yes |
| Creates a new history entry | Yes | No |
| Keeps the current entry for Back navigation | Yes | No |
| Common use | Normal navigation | Redirect replacement |

# 🗁 Reloading the Current Page

The `location.reload()` method reloads the current document.

```javascript
location.reload();
```

It behaves similarly to the browser's Reload button.

Example:

```javascript
document
  .getElementById("refreshButton")
  .addEventListener("click", () => {
    location.reload();
  });
```

The browser determines caching and resource revalidation behavior.

# 🗁 The `Location` Object Is Also a URL Interface

The `Location` object exposes URL components and navigation methods. For more general URL parsing and construction, the `URL` interface is usually more convenient.

Example:

```javascript
const currentURL = new URL(location.href);

console.log(currentURL.hostname);
console.log(currentURL.pathname);
console.log(currentURL.searchParams.get("id"));
```

This is especially useful when working with query strings.

# 🗁 Constructing URLs with the `URL` API

The `URL` constructor creates a URL object from an absolute URL or a relative URL with a valid base.

```javascript
const url = new URL(
  "/products",
  "https://example.com"
);

console.log(url.href);
```

Output:

```text
https://example.com/products
```

You can modify individual URL components:

```javascript
const url = new URL(location.href);

url.pathname = "/dashboard";
url.searchParams.set("tab", "settings");

console.log(url.href);
```

This approach is generally safer and easier to maintain than manually concatenating URL strings.

# 🗁 Updating Query Parameters

Use `URLSearchParams` to read, add, update, and remove query parameters.

```javascript
const url = new URL(location.href);

// Add or update a parameter
url.searchParams.set("page", "2");

// Add another parameter
url.searchParams.append("sort", "price");

// Read a parameter
console.log(url.searchParams.get("page"));

// Remove a parameter
url.searchParams.delete("sort");
```

To update the current URL without reloading the document:

```javascript
history.replaceState(
  null,
  "",
  url
);
```

This changes the current history entry rather than performing a full navigation.

# 🗁 Detecting URL Changes

The `hashchange` event fires when the fragment identifier changes.

```javascript
window.addEventListener("hashchange", () => {
  console.log("New hash:", location.hash);
});
```

The `popstate` event fires when the active session history entry changes through history traversal.

```javascript
window.addEventListener("popstate", () => {
  console.log("Current URL:", location.href);
});
```

For a single-page application, both events may be relevant depending on whether the application uses hash-based routing or the History API.

# 🗁 Practical Example: Reading URL Parameters

Consider this URL:

```text
https://example.com/products?id=42&category=books
```

HTML:

```html
<h1 id="productTitle"></h1>
<p id="productCategory"></p>
```

JavaScript:

```javascript
const params = new URLSearchParams(location.search);

const productId = params.get("id");
const category = params.get("category");

document.getElementById("productTitle").textContent =
  `Product ID: ${productId}`;

document.getElementById("productCategory").textContent =
  `Category: ${category}`;
```

This technique is useful for search pages, product details, filters, pagination, and shareable application states.

# 🗁 Practical Example: Redirect Based on a Query Parameter

Suppose an application receives a redirect destination through a query parameter.

```text
https://example.com/redirect?next=/dashboard
```

JavaScript:

```javascript
const params = new URLSearchParams(location.search);

const next = params.get("next");

const allowedPaths = [
  "/dashboard",
  "/profile",
  "/settings"
];

if (allowedPaths.includes(next)) {
  location.assign(next);
} else {
  location.assign("/");
}
```

Validate redirect destinations against an explicit allowlist or a trusted same-origin URL policy. Never blindly redirect to arbitrary user-supplied destinations.

# 🗁 Common Mistakes

* Confusing `host` with `hostname`.
* Forgetting that `search` includes the leading `?`.
* Forgetting that `hash` includes the leading `#`.
* Using `assign()` when the current history entry should be replaced.
* Using `replace()` for ordinary navigation when Back navigation should remain available.
* Manually concatenating query strings without encoding values.
* Assuming changing `location.hash` is equivalent to using `history.pushState()`.
* Trusting user-provided redirect URLs without validation.
* Using string comparisons instead of structured URL parsing for security-sensitive checks.

# 🗁 Best Practices

* Use `location.href` when you need the complete current URL.
* Use `URL` for parsing and modifying URL components.
* Use `URLSearchParams` for query-string operations.
* Use `location.assign()` for normal navigation.
* Use `location.replace()` when the current history entry should be replaced.
* Use `location.reload()` when the current document must be reloaded.
* Validate redirect destinations before navigating.
* Avoid manually building URLs through string concatenation.
* Use `popstate` and `hashchange` for the appropriate navigation patterns.
* Prefer structured URL APIs over fragile string manipulation.

# 🗁 Key Takeaways

* `window.location` represents the current document's URL.
* `href` provides the complete URL.
* `protocol`, `host`, `hostname`, and `port` expose connection-related URL components.
* `pathname`, `search`, and `hash` expose different URL sections.
* `origin` identifies the URL's origin.
* `assign()` navigates and creates a new history entry.
* `replace()` navigates while replacing the current history entry.
* `reload()` reloads the current document.
* `URL` and `URLSearchParams` provide structured URL manipulation.
* The Location API is essential for browser navigation and client-side application development.

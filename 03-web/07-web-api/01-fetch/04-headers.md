# Headers API

HTTP headers are key-value pairs that carry additional information about HTTP requests and responses.

They provide metadata that helps clients and servers understand how HTTP communication should be handled.

Headers can describe:

* The expected response format.
* The request body content type.
* Authentication information.
* Caching instructions.
* Cookies.
* Content length.
* Compression.
* Cross-origin access permissions.
* Security policies.

Example HTTP request:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "id": 1,
  "name": "John Doe"
}
```

# 🗁 What Is the Headers API?

The **Headers interface** is part of the Fetch API.

It provides methods for creating, reading, modifying, and deleting HTTP headers.

A Headers object can be used with:

* Request objects.
* Response objects.
* Fetch request options.

Instead of manually managing header objects, the Headers API provides a consistent interface.

# 🗁 Creating a Headers Object

Use the `Headers` constructor to create a Headers object.

```javascript
const headers = new Headers();

console.log(headers);
```

You can initialize it with an object containing header names and values.

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Accept": "application/json"
});
```

You can also initialize it using an array of name-value pairs.

```javascript
const headers = new Headers([
  ["Content-Type", "application/json"],
  ["Accept", "application/json"]
]);
```

# 🗁 Headers.set()

The `set()` method adds a header or replaces its existing value.

```javascript
const headers = new Headers();

headers.set("Content-Type", "application/json");
headers.set("Accept", "application/json");

console.log(headers);
```

If a header already exists, `set()` replaces its value.

```javascript
headers.set("Accept", "text/html");

console.log(headers.get("Accept"));
```

Output:

```text
text/html
```

Use `set()` when you want a header to have a specific value.

# 🗁 Headers.append()

The `append()` method adds a value to a header.

```javascript
const headers = new Headers();

headers.append("Accept", "application/json");
headers.append("Accept", "text/plain");

console.log(headers.get("Accept"));
```

For headers that support multiple values, `append()` adds another value rather than replacing the existing one.

The resulting value may be represented as a combined header value.

Use `append()` when adding another value is appropriate for the specific header.

# 🗁 Headers.get()

The `get()` method retrieves a header value.

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Accept": "application/json"
});

const contentType = headers.get("Content-Type");

console.log(contentType);
```

If the requested header does not exist, `get()` returns `null`.

```javascript
const authorization = headers.get("Authorization");

console.log(authorization);
```

# 🗁 Headers.has()

The `has()` method checks whether a header exists.

```javascript
const headers = new Headers({
  "Content-Type": "application/json"
});

console.log(headers.has("Content-Type"));
console.log(headers.has("Authorization"));
```

Output:

```text
true
false
```

It returns a Boolean value.

# 🗁 Headers.delete()

The `delete()` method removes a header.

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Authorization": "Bearer TOKEN"
});

headers.delete("Authorization");

console.log(headers.has("Authorization"));
```

Output:

```text
false
```

This is useful when removing optional request metadata.

# 🗁 Headers.forEach()

The `forEach()` method executes a callback for each header entry.

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Accept": "application/json",
  "Cache-Control": "no-cache"
});

headers.forEach((value, name) => {
  console.log(`${name}: ${value}`);
});
```

The callback receives:

* `value`: Header value.
* `name`: Header name.
* The Headers object as the third argument.

Header names are normalized to lowercase when exposed through the Headers API.

# 🗁 Iterating Over Headers

Headers objects are iterable.

You can use `for...of` to access their entries.

**Using entries():**

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Accept": "application/json"
});

for (const [name, value] of headers.entries()) {
  console.log(name, value);
}
```

**Using keys():**

```javascript
for (const name of headers.keys()) {
  console.log(name);
}
```

**Using values():**

```javascript
for (const value of headers.values()) {
  console.log(value);
}
```

You can also iterate directly:

```javascript
for (const [name, value] of headers) {
  console.log(`${name}: ${value}`);
}
```

# 🗁 Common HTTP Request Headers

Request headers provide information about what the client is sending and what it expects.

| Header | Purpose |
| --- | --- |
| `Accept` | Specifies acceptable response media types |
| `Accept-Language` | Indicates preferred response languages |
| `Authorization` | Provides authentication credentials |
| `Cache-Control` | Specifies caching directives |
| `Content-Type` | Describes the request body format |
| `If-Modified-Since` | Supports conditional requests |
| `If-None-Match` | Supports conditional requests using entity tags |
| `Origin` | Identifies the origin of a request |
| `Referer` | Identifies the referring URL, subject to browser policy |
| `User-Agent` | Identifies client software |

Some request headers are controlled or restricted by the browser and cannot be freely modified by frontend JavaScript.

# 🗁 Common HTTP Response Headers

Response headers provide information about the returned resource and server behavior.

| Header | Purpose |
| --- | --- |
| `Cache-Control` | Defines caching behavior |
| `Content-Encoding` | Describes content encoding |
| `Content-Length` | Indicates the content length when applicable |
| `Content-Type` | Describes the response body format |
| `ETag` | Provides a resource version identifier |
| `Last-Modified` | Indicates the resource modification time |
| `Location` | Identifies a redirect destination or related resource |
| `Set-Cookie` | Requests that the browser store a cookie |
| `Vary` | Identifies request headers that influence the response |
| `Access-Control-Allow-Origin` | Specifies origins permitted by CORS |

# 🗁 Content-Type Header

The `Content-Type` header describes the media type of an HTTP message body.

It tells the receiving system how to interpret the content.

Common media types:

| Content-Type | Description |
| --- | --- |
| `application/json` | JSON data |
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `text/css` | CSS stylesheet |
| `application/xml` | XML data |
| `application/pdf` | PDF document |
| `multipart/form-data` | Multipart form data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `image/png` | PNG image |
| `image/jpeg` | JPEG image |

Example:

```javascript
const headers = new Headers();

headers.set("Content-Type", "application/json");
```

When sending JSON through Fetch, specify the content type:

```javascript
const response = await fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "John Doe"
  })
});
```

For `FormData`, do not manually set the multipart `Content-Type` header because the browser must generate the boundary.

# 🗁 Accept Header

The `Accept` header indicates which response media types the client can process.

```javascript
const response = await fetch("/api/users", {
  headers: {
    "Accept": "application/json"
  }
});
```

A client can also accept multiple media types:

```javascript
const headers = new Headers();

headers.set(
  "Accept",
  "application/json, text/plain"
);
```

The server can use this information when selecting a response representation.

# 🗁 Authorization Header

The `Authorization` header carries credentials used to authenticate a request.

A common approach is Bearer token authentication.

```javascript
const response = await fetch("/api/profile", {
  headers: {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
  }
});
```

The server validates the token and determines whether the client is authorized to access the requested resource.

Never expose private API secrets in frontend JavaScript. Tokens intended for browser applications must be handled according to an appropriate authentication and security design.

# 🗁 Reading Response Headers

The Response object's `headers` property provides access to response headers.

```javascript
const response = await fetch("/api/users");

const contentType = response.headers.get("Content-Type");
const cacheControl = response.headers.get("Cache-Control");

console.log(contentType);
console.log(cacheControl);
```

You can check whether a header exists:

```javascript
if (response.headers.has("ETag")) {
  console.log("ETag is available");
}
```

# 🗁 Headers and CORS

Cross-Origin Resource Sharing (CORS) controls whether JavaScript can access responses from different origins.

For cross-origin requests, browsers restrict which request headers frontend JavaScript can set.

The following are examples of CORS-safelisted request headers, subject to their value and other restrictions:

* `Accept`
* `Accept-Language`
* `Content-Language`
* `Content-Type` with certain media types.

Other headers, such as `Authorization`, commonly cause a CORS preflight request.

The browser sends an OPTIONS request to check whether the server permits the intended cross-origin operation.

A server may expose additional response headers using `Access-Control-Expose-Headers`.

Example server response:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Expose-Headers: ETag, X-Request-ID
```

JavaScript can then access the exposed headers:

```javascript
const response = await fetch("https://api.example.com/users");

const etag = response.headers.get("ETag");
const requestId = response.headers.get("X-Request-ID");

console.log(etag, requestId);
```

Without appropriate exposure, JavaScript cannot read arbitrary cross-origin response headers even if the response itself is accessible.

# 🗁 Forbidden Request Headers

Browsers protect certain request headers because allowing arbitrary modification could interfere with browser security and networking behavior.

Examples include:

* `Host`
* `Cookie`
* `Content-Length`
* `Origin`
* `Connection`
* `Referer` in browser-controlled contexts.

The exact restrictions are defined by the Fetch standard.

When a header is browser-controlled, configuring it manually through Fetch may be rejected or ignored.

# 🗁 Immutable Headers

Not every Headers object allows modification.

For example, headers associated with certain network responses may have an immutable guard.

Attempting to modify a restricted Headers object can throw a `TypeError`.

```javascript
const response = await fetch("/api/users");

try {
  response.headers.set("X-Custom", "value");
} catch (error) {
  console.error("Unable to modify response headers:", error);
}
```

If you need a separate mutable collection of headers, create a new Headers object:

```javascript
const headers = new Headers(response.headers);

headers.set("X-Custom", "value");
```

This creates a new header collection rather than modifying the original response.

# 🗁 Practical Example: Reusable API Headers

You can create a reusable function for generating common API headers.

```javascript
function createApiHeaders(token) {
  const headers = new Headers();

  headers.set("Accept", "application/json");

  if (token) {
    headers.set("Authorization", `Bearer ${token}`);
  }

  return headers;
}
```

Use it with Fetch:

```javascript
async function getProfile(token) {
  const response = await fetch("/api/profile", {
    method: "GET",
    headers: createApiHeaders(token)
  });

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  return response.json();
}
```

This approach avoids repeating common header configuration across multiple API calls.

# 🗁 Best Practices

* Use the Headers API for structured header management.
* Use `set()` when replacing a header value.
* Use `append()` when adding another supported header value.
* Use `get()` to retrieve header values.
* Use `has()` to check whether a header exists.
* Use `delete()` to remove optional headers.
* Set the correct `Content-Type` when sending JSON.
* Let the browser generate multipart boundaries for FormData.
* Use `Accept` to communicate expected response formats.
* Understand browser restrictions on request headers.
* Configure CORS response headers on the server.
* Never expose private API secrets in frontend code.
* Do not assume every response header is readable cross-origin.

# 🗁 Important Things to Remember

* Headers are key-value pairs used in HTTP communication.
* The Headers interface manages request and response headers.
* `new Headers()` creates a Headers object.
* `set()` adds or replaces a header.
* `append()` adds another header value.
* `get()` reads a header.
* `has()` checks for a header.
* `delete()` removes a header.
* Headers objects support iteration.
* Browsers restrict certain request headers.
* CORS controls access to cross-origin response headers.
* Some Headers objects are immutable.

# 🗁 Related Topics

* Fetch API fundamentals.
* Request interface.
* Response interface.
* HTTP request and response structure.
* Content negotiation.
* Authentication and authorization.
* Same-Origin Policy and CORS.
* HTTP caching.

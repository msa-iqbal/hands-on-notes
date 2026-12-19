# Fetch API Basics

The **Fetch API** is a modern browser API for making HTTP requests and communicating with servers.

It allows JavaScript applications to:

* Retrieve data from REST APIs.
* Submit form data to a server.
* Send and receive JSON.
* Download files and other resources.
* Communicate with backend services.
* Update page content without reloading the entire document.

The Fetch API is built around JavaScript Promises and supports asynchronous programming with both `.then()` and `async/await`.

# 🗁 Why Use Fetch?

Before Fetch became widely available, developers commonly used `XMLHttpRequest` (XHR) for HTTP communication.

Fetch provides a cleaner interface and integrates naturally with modern JavaScript.

```javascript
fetch("/api/users")
  .then((response) => response.json())
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error("Request failed:", error);
  });
```

# 🗁 Basic Syntax

The basic syntax is:

```javascript
fetch(resource, options);
```

**Parameters:**

* `resource`: The URL or `Request` object identifying the resource.
* `options`: An optional configuration object containing request settings.

Common options include:

| Option | Description |
| --- | --- |
| `method` | HTTP method such as GET, POST, PUT, PATCH, or DELETE |
| `headers` | HTTP request headers |
| `body` | Request payload |
| `mode` | Request mode, such as `cors` or `same-origin` |
| `credentials` | Controls whether credentials are included |
| `cache` | Controls HTTP cache behavior |
| `signal` | Allows request cancellation through an `AbortSignal` |

Detailed configuration is covered in the dedicated Request documentation.

# 🗁 How Fetch Works

A typical Fetch operation follows this lifecycle:

* JavaScript calls `fetch()` with a resource URL.
* The browser starts the HTTP request.
* `fetch()` immediately returns a Promise.
* The server processes the request and sends an HTTP response.
* The Promise fulfills with a `Response` object when response headers are available.
* JavaScript reads the response body using an appropriate method.
* The application processes the resulting data.

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  const users = await response.json();

  console.log(users);
}

getUsers();
```

The response body is consumed asynchronously and should be read using the appropriate body-reading method.

# 🗁 Fetch with Promises

Fetch returns a Promise that fulfills with a `Response` object when a response is received.

```javascript
fetch("/api/users")
  .then((response) => {
    return response.json();
  })
  .then((users) => {
    console.log(users);
  });
```

Each `.then()` receives the value returned by the previous callback.

This allows asynchronous operations to be chained together.

# 🗁 Fetch with Async/Await

`async/await` provides a more readable way to work with Fetch.

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  const users = await response.json();

  console.log(users);
}

getUsers();
```

The `await` keyword pauses execution inside the asynchronous function until the Promise settles.

It does not block the browser's main thread.

# 🗁 Handling HTTP Status Codes

An important characteristic of Fetch is that HTTP error responses do not automatically reject the Promise.

For example, these responses normally fulfill the Fetch Promise:

* `400 Bad Request`
* `401 Unauthorized`
* `403 Forbidden`
* `404 Not Found`
* `500 Internal Server Error`

Use `response.ok` to determine whether the HTTP status indicates success.

The `ok` property is `true` for status codes in the `200–299` range.

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  const users = await response.json();

  return users;
}
```

Important response properties:

| Property | Description |
| --- | --- |
| `response.ok` | Indicates whether the status is in the 200–299 range |
| `response.status` | HTTP status code |
| `response.statusText` | Status message when available |
| `response.url` | Final response URL |
| `response.headers` | Response headers |

The Response API is explained in detail in its dedicated documentation.

# 🗁 Reading Response Data

Fetch does not automatically convert response content into JavaScript objects.

You must explicitly read the response body.

Common body-reading methods include:

| Method | Purpose |
| --- | --- |
| `response.json()` | Parses JSON into a JavaScript value |
| `response.text()` | Reads the response as text |
| `response.blob()` | Reads the response as a Blob |
| `response.arrayBuffer()` | Reads the response as an ArrayBuffer |
| `response.formData()` | Parses form data |

These methods return Promises.

**Reading JSON:**

```javascript
const response = await fetch("/api/users");

const users = await response.json();

console.log(users);
```

**Reading plain text:**

```javascript
const response = await fetch("/api/message");

const message = await response.text();

console.log(message);
```

**Reading a binary file:**

```javascript
const response = await fetch("/files/document.pdf");

const file = await response.blob();

console.log(file);
```

A response body is generally consumable only once. If multiple consumers need the same body, consider cloning the response before reading it.

# 🗁 Making GET Requests

GET requests retrieve resources from a server.

GET is the default HTTP method for Fetch, so specifying it is optional.

```javascript
async function getProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return await response.json();
}

getProducts()
  .then((products) => {
    console.log(products);
  })
  .catch((error) => {
    console.error(error);
  });
```

A GET request can include query parameters:

```javascript
const url = new URL("/api/products", window.location.origin);

url.searchParams.set("category", "electronics");
url.searchParams.set("limit", "10");

const response = await fetch(url);

const products = await response.json();

console.log(products);
```

# 🗁 Making POST Requests

POST requests commonly send data to a server to create a resource or perform an operation.

When sending JSON, specify the appropriate `Content-Type` header and serialize the JavaScript value using `JSON.stringify()`.

```javascript
async function createUser() {
  const user = {
    name: "John Doe",
    email: "john@example.com"
  };

  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return await response.json();
}

createUser()
  .then((createdUser) => {
    console.log(createdUser);
  })
  .catch((error) => {
    console.error(error);
  });
```

The `body` option contains the request payload.

For JSON requests, `JSON.stringify()` converts a JavaScript object into a JSON string.

# 🗁 Other HTTP Methods

Fetch supports different HTTP methods through the `method` option.

**PUT:**

Usually replaces an existing resource or its representation.

```javascript
await fetch("/api/users/10", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Updated User",
    email: "updated@example.com"
  })
});
```

**PATCH:**

Usually applies a partial update.

```javascript
await fetch("/api/users/10", {
  method: "PATCH",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "New Name"
  })
});
```

**DELETE:**

Requests deletion of a resource.

```javascript
await fetch("/api/users/10", {
  method: "DELETE"
});
```

The server determines how each method is processed.

# 🗁 Network Errors and HTTP Errors

Fetch distinguishes between transport-level failures and HTTP responses indicating failure.

**Network errors**

A Fetch Promise rejects when the request cannot be completed because of conditions such as:

* Network connectivity failures.
* DNS resolution failures.
* Certain CORS restrictions.
* Invalid request configurations.
* Request abortion.

**HTTP errors**

An HTTP error is a response returned by the server with an unsuccessful status code.

Examples include `404`, `401`, and `500`.

These responses normally do not reject the Fetch Promise.

```javascript
async function getData() {
  try {
    const response = await fetch("/api/data");

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Request failed:", error);
  }
}

getData();
```

The `try...catch` block handles rejected Promises and errors explicitly thrown by the application.

Detailed error-handling strategies are covered separately.

# 🗁 Same-Origin and CORS Basics

Browsers enforce the **Same-Origin Policy (SOP)** to restrict how documents and scripts interact across different origins.

An origin consists of:

* Scheme (protocol).
* Hostname.
* Port.

For example:

```text
https://example.com
https://api.example.com
```

These are different origins because their hostnames differ.

When JavaScript requests a resource from another origin, the browser applies Cross-Origin Resource Sharing (CORS) rules.

The server must provide appropriate CORS response headers to allow the requesting origin to access the response.

```javascript
const response = await fetch("https://api.example.com/users");

const users = await response.json();
```

A cross-origin request does not automatically succeed simply because the URL is reachable.

The browser enforces CORS according to the server's response and request characteristics.

# 🗁 Credentials Basics

Fetch provides a `credentials` option to control whether credentials are included in requests.

Supported values:

| Value | Behavior |
| --- | --- |
| `omit` | Excludes credentials |
| `same-origin` | Includes credentials for same-origin requests; default behavior |
| `include` | Includes credentials for cross-origin requests as well, subject to browser cookie policies and CORS requirements |

Example:

```javascript
const response = await fetch("/api/profile", {
  credentials: "include"
});

const profile = await response.json();
```

This option is commonly relevant when working with session cookies and authenticated APIs.

Cross-origin credentialed requests require appropriate server-side CORS configuration.

# 🗁 Common Fetch Use Cases

The Fetch API is useful in many application scenarios.

**Loading dashboard data:**

```javascript
async function loadDashboard() {
  const response = await fetch("/api/dashboard");

  if (!response.ok) {
    throw new Error("Unable to load dashboard");
  }

  const dashboard = await response.json();

  console.log(dashboard);
}
```

**Submitting form data:**

```javascript
async function submitForm(formElement) {
  const formData = new FormData(formElement);

  const response = await fetch("/api/contact", {
    method: "POST",
    body: formData
  });

  if (!response.ok) {
    throw new Error("Form submission failed");
  }

  return await response.json();
}
```

When sending `FormData`, do not manually set the `Content-Type` header. The browser generates the correct multipart boundary.

**Downloading a file:**

```javascript
async function downloadFile() {
  const response = await fetch("/files/report.pdf");

  if (!response.ok) {
    throw new Error("Download failed");
  }

  const blob = await response.blob();

  const objectURL = URL.createObjectURL(blob);

  const link = document.createElement("a");

  link.href = objectURL;
  link.download = "report.pdf";

  link.click();

  URL.revokeObjectURL(objectURL);
}
```

# 🗁 Best Practices

* Check `response.ok` before processing a response when unsuccessful HTTP statuses should be treated as errors.
* Use `async/await` for readable asynchronous code.
* Handle rejected Promises and parsing errors appropriately.
* Use `JSON.stringify()` when sending JSON request bodies.
* Set the correct `Content-Type` header for JSON requests.
* Avoid manually setting the multipart `Content-Type` header when sending `FormData`.
* Use `URL` and `URLSearchParams` to construct query strings safely.
* Avoid exposing API secrets or private credentials in frontend JavaScript.
* Use HTTPS for production API communication.
* Understand CORS and credential requirements when communicating across origins.
* Cancel requests that are no longer needed when appropriate.
* Avoid reading the same response body multiple times.

# 🗁 Important Things to Remember

* Fetch is a browser API for making HTTP requests.
* `fetch()` returns a Promise.
* A successful Fetch operation provides a `Response` object.
* HTTP error status codes do not normally reject the Fetch Promise.
* `response.ok` helps identify successful HTTP responses.
* Response body methods such as `json()` and `text()` are asynchronous.
* Fetch supports standard HTTP methods and configurable request options.
* Cross-origin requests are subject to CORS.
* Request cancellation is supported through `AbortController`.

# 🗁 Related Topics

* Request configuration and the `Request` object.
* Response objects and response body handling.
* HTTP request and response headers.
* AbortController and request cancellation.
* Fetch error handling and retry strategies.
* URL and URLSearchParams.
* Same-Origin Policy and CORS.

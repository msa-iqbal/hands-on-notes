# Response API

The **Response** interface represents the response returned by the Fetch API after an HTTP request is processed.

It provides access to information sent by the server, including:

* HTTP status code.
* Status message.
* Response headers.
* Response body.
* Final response URL.
* Redirect information.
* Response type.

When a Fetch request receives an HTTP response, its Promise normally fulfills with a `Response` object, even when the HTTP status indicates an error.

```javascript
const response = await fetch("/api/users");

console.log(response);
```

The Response interface allows JavaScript to inspect the response and read its body.

# 🗁 How a Response Is Created

A Response object is normally provided by `fetch()`.

```javascript
const response = await fetch("/api/products");

console.log(response.status);
console.log(response.ok);
console.log(response.headers);
```

The browser resolves the Fetch Promise when the response headers are available. The response body may still need to be downloaded and consumed asynchronously.

# 🗁 Response Constructor

You can also create a Response object manually using the `Response` constructor.

```javascript
const response = new Response(
  JSON.stringify({
    message: "Operation successful"
  }),
  {
    status: 200,
    headers: {
      "Content-Type": "application/json"
    }
  }
);

console.log(response);
```

Constructor syntax:

```javascript
new Response(body, options);
```

**Parameters:**

* `body`: Optional response body.
* `options`: Optional response configuration.

The Response constructor is useful when creating synthetic responses, working with Service Workers, or building custom response-handling logic.

# 🗁 Response Properties

The Response interface provides several properties for inspecting a response.

| Property | Description |
| --- | --- |
| `response.body` | ReadableStream representing the response body |
| `response.bodyUsed` | Indicates whether the body has been consumed |
| `response.headers` | Response headers |
| `response.ok` | Indicates whether the status is between 200 and 299 |
| `response.redirected` | Indicates whether the response followed a redirect |
| `response.status` | HTTP status code |
| `response.statusText` | HTTP status message |
| `response.type` | Response type |
| `response.url` | Final response URL |

Example:

```javascript
const response = await fetch("/api/users");

console.log("URL:", response.url);
console.log("Status:", response.status);
console.log("Status Text:", response.statusText);
console.log("Success:", response.ok);
console.log("Redirected:", response.redirected);
console.log("Type:", response.type);
```

# 🗁 Understanding response.ok

The `ok` property indicates whether the HTTP status code represents success.

It returns:

* `true` for status codes from `200` through `299`.
* `false` for other status codes.

Example:

```javascript
const response = await fetch("/api/users");

if (response.ok) {
  console.log("Request successful");
} else {
  console.log("Request failed:", response.status);
}
```

A `404 Not Found` response has `ok === false`, but it does not automatically cause Fetch to reject.

Always check `response.ok` when unsuccessful HTTP responses should be treated as application errors.

# 🗁 Understanding response.status

The `status` property contains the HTTP response status code.

Common status codes include:

| Status | Meaning |
| --- | --- |
| `200` | OK |
| `201` | Created |
| `202` | Accepted |
| `204` | No Content |
| `301` | Moved Permanently |
| `302` | Found |
| `304` | Not Modified |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `405` | Method Not Allowed |
| `409` | Conflict |
| `422` | Unprocessable Content |
| `429` | Too Many Requests |
| `500` | Internal Server Error |
| `502` | Bad Gateway |
| `503` | Service Unavailable |
| `504` | Gateway Timeout |

Example:

```javascript
const response = await fetch("/api/users");

switch (response.status) {
  case 200:
    console.log("Users retrieved");
    break;

  case 404:
    console.log("Resource not found");
    break;

  case 500:
    console.log("Server error");
    break;

  default:
    console.log("HTTP status:", response.status);
}
```

# 🗁 Reading JSON Responses

The `json()` method reads the response body and parses it as JSON.

It returns a Promise that fulfills with the parsed JavaScript value.

```javascript
const response = await fetch("/api/users");

const users = await response.json();

console.log(users);
```

The response body must contain valid JSON for parsing to succeed.

A JSON response might look like this:

```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com"
}
```

You can access the parsed properties normally:

```javascript
const response = await fetch("/api/user/1");

const user = await response.json();

console.log(user.name);
console.log(user.email);
```

# 🗁 Reading Text Responses

The `text()` method reads the response body as a string.

```javascript
const response = await fetch("/api/message");

const message = await response.text();

console.log(message);
```

It is useful for reading:

* Plain text.
* HTML documents.
* XML documents.
* CSV data.
* Text-based API responses.

Example:

```javascript
const response = await fetch("/pages/about.html");

const html = await response.text();

console.log(html);
```

Reading HTML as text does not automatically insert it into the DOM.

# 🗁 Reading Blob Responses

The `blob()` method reads the response body and returns a Blob.

A Blob represents immutable raw data, commonly used for files and media.

```javascript
const response = await fetch("/files/document.pdf");

const file = await response.blob();

console.log(file);
```

You can create a temporary object URL from the Blob.

```javascript
const response = await fetch("/images/photo.png");

const imageBlob = await response.blob();

const imageURL = URL.createObjectURL(imageBlob);

const image = document.createElement("img");

image.src = imageURL;

document.body.append(image);
```

When the object URL is no longer needed, release it:

```javascript
URL.revokeObjectURL(imageURL);
```

For long-lived applications, revoke object URLs when their associated resources are no longer in use.

# 🗁 Reading ArrayBuffer Responses

The `arrayBuffer()` method reads the response body into an ArrayBuffer.

An ArrayBuffer represents a fixed-length binary data buffer.

```javascript
const response = await fetch("/files/data.bin");

const buffer = await response.arrayBuffer();

console.log(buffer);
```

It is useful for:

* Binary file processing.
* Audio and video data.
* Image processing.
* Cryptographic operations.
* Working with typed arrays.

Example:

```javascript
const response = await fetch("/files/data.bin");

const buffer = await response.arrayBuffer();

const bytes = new Uint8Array(buffer);

console.log(bytes);
```

# 🗁 Reading FormData Responses

The `formData()` method parses a response body as form data.

```javascript
const response = await fetch("/api/form-data");

const formData = await response.formData();

console.log(formData.get("username"));
console.log(formData.get("email"));
```

The response must contain a supported form-data representation, such as `multipart/form-data` or `application/x-www-form-urlencoded`.

# 🗁 Understanding Response Body Streams

The `body` property exposes the response body as a ReadableStream.

```javascript
const response = await fetch("/api/data");

const stream = response.body;

console.log(stream);
```

Streams allow data to be processed incrementally instead of waiting for the entire response body to be read into memory.

This is useful when working with:

* Large downloads.
* Streaming APIs.
* Large text files.
* Incremental data processing.

Example:

```javascript
const response = await fetch("/api/stream");

const reader = response.body.getReader();

while (true) {
  const { done, value } = await reader.read();

  if (done) {
    break;
  }

  console.log(value);
}
```

Each `value` is typically a `Uint8Array` containing a received chunk.

For production stream processing, handle cancellation, decoding, and errors appropriately.

# 🗁 Understanding response.bodyUsed

The `bodyUsed` property indicates whether the response body has been consumed.

```javascript
const response = await fetch("/api/users");

console.log(response.bodyUsed);

const users = await response.json();

console.log(response.bodyUsed);
```

Before reading the body, `bodyUsed` is normally `false`.

After consuming the body, it becomes `true`.

A response body cannot normally be read multiple times.

For example, this fails because the first operation consumes the body:

```javascript
const response = await fetch("/api/users");

const users = await response.json();

const text = await response.text();
```

# 🗁 Cloning a Response

The `clone()` method creates a copy of a Response object.

This is useful when multiple parts of an application need to read the same response body independently.

```javascript
const response = await fetch("/api/users");

const responseCopy = response.clone();

const users = await response.json();

const rawText = await responseCopy.text();

console.log(users);
console.log(rawText);
```

Cloning must happen before the original response body is consumed or otherwise becomes unusable.

The browser handles the underlying body stream so both copies can be consumed independently.

# 🗁 Response Headers

The `headers` property provides access to the response headers through a Headers object.

```javascript
const response = await fetch("/api/users");

console.log(response.headers);
```

Read a specific header using `get()`:

```javascript
const contentType = response.headers.get("Content-Type");

console.log(contentType);
```

Check whether a header exists:

```javascript
if (response.headers.has("Content-Length")) {
  console.log("Content-Length is available");
}
```

Some response headers may not be exposed to JavaScript in cross-origin requests unless the server explicitly exposes them through CORS.

The Headers interface is covered separately.

# 🗁 Response Types

The `type` property identifies the response type.

Common values include:

| Type | Description |
| --- | --- |
| `basic` | Same-origin response with restricted access to certain headers |
| `cors` | Cross-origin response permitted by CORS |
| `opaque` | Restricted response from a no-cors request |
| `opaqueredirect` | Restricted redirect response from a manual redirect request |
| `error` | Network error response |

Example:

```javascript
const response = await fetch("/api/users");

console.log(response.type);
```

An opaque response does not expose its status, headers, or body to JavaScript.

# 🗁 Handling Empty Responses

Not every successful HTTP response contains a body.

For example, `204 No Content` indicates that the request succeeded but there is no response content.

Do not attempt to parse an empty response as JSON.

```javascript
async function deleteUser(id) {
  const response = await fetch(`/api/users/${id}`, {
    method: "DELETE"
  });

  if (!response.ok) {
    throw new Error(`Delete failed: ${response.status}`);
  }

  if (response.status === 204) {
    return null;
  }

  return response.json();
}
```

This prevents JSON parsing errors when an endpoint intentionally returns no content.

# 🗁 Creating JSON Responses Manually

The Response constructor can create a JSON response for local processing or Service Worker operations.

```javascript
const data = {
  id: 1,
  name: "John Doe"
};

const response = Response.json(data);

console.log(response.status);
console.log(response.headers.get("Content-Type"));
```

`Response.json()` creates a Response containing a JSON-serialized value with an appropriate JSON content type.

You can also customize its status and headers:

```javascript
const response = Response.json(
  {
    message: "User created"
  },
  {
    status: 201,
    headers: {
      "Cache-Control": "no-store"
    }
  }
);
```

# 🗁 Response.redirect()

The static `Response.redirect()` method creates a redirect response.

```javascript
const response = Response.redirect(
  "https://example.com",
  302
);

console.log(response.status);
console.log(response.headers.get("Location"));
```

It is particularly useful in Service Workers when generating redirect responses.

The redirect status must be a valid redirect status supported by the method.

# 🗁 Response.error()

The static `Response.error()` method creates a network error Response.

```javascript
const response = Response.error();

console.log(response.type);
console.log(response.status);
```

It produces a response with type `error` and status `0`.

It is mainly useful in specialized Fetch and Service Worker workflows rather than ordinary application-level HTTP error handling.

# 🗁 Practical Example: Loading API Data

The following example combines several Response features.

```javascript
async function loadUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error(
        `HTTP Error: ${response.status}`
      );
    }

    const contentType = response.headers.get("Content-Type");

    if (!contentType?.includes("application/json")) {
      throw new Error("Expected a JSON response");
    }

    const users = await response.json();

    return users;
  } catch (error) {
    console.error("Unable to load users:", error);
    throw error;
  }
}

loadUsers()
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error);
  });
```

This example:

* Sends an HTTP request.
* Checks the HTTP status.
* Inspects the response content type.
* Parses JSON.
* Handles errors.

# 🗁 Best Practices

* Check `response.ok` before treating an HTTP request as successful.
* Use the appropriate body-reading method for the response format.
* Do not parse empty responses as JSON.
* Remember that response bodies are generally consumable only once.
* Clone a response before consuming it when multiple readers need its body.
* Inspect response headers when content type or caching information matters.
* Use streaming for large response bodies when appropriate.
* Handle JSON parsing errors separately from HTTP status errors.
* Do not assume every successful HTTP response contains JSON.
* Understand which headers are exposed in cross-origin responses.

# 🗁 Important Things to Remember

* Response represents an HTTP response.
* Fetch normally fulfills with a Response object even for HTTP error statuses.
* `response.ok` indicates a status between 200 and 299.
* `response.status` contains the HTTP status code.
* `response.json()` parses JSON.
* `response.text()` reads text.
* `response.blob()` reads binary data as a Blob.
* `response.arrayBuffer()` reads binary data into an ArrayBuffer.
* `response.body` exposes a ReadableStream.
* Response bodies are generally consumed once.
* `response.clone()` allows independent body consumption.
* `Response.json()` creates a JSON response.

# 🗁 Related Topics

* Fetch API fundamentals.
* Request interface.
* Headers interface.
* ReadableStream and Streams API.
* HTTP status codes.
* HTTP content types.
* Service Workers.
* CORS and response header exposure.

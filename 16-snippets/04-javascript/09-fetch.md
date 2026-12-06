# JavaScript Fetch API

The Fetch API provides a modern interface for making HTTP requests from JavaScript. It allows applications to communicate with servers, retrieve resources, submit data, and interact with REST APIs.

The `fetch()` function returns a Promise that fulfills with a `Response` object when a response is received.

Common use cases include:

* Retrieving data from REST APIs
* Sending form data to a server
* Creating, updating, and deleting resources
* Uploading and downloading files
* Sending authentication tokens
* Handling JSON responses
* Communicating with backend services

# 🗁 Basic fetch() Syntax

```javascript
fetch(url, options)
  .then((response) => {
    // Handle the response
  })
  .catch((error) => {
    // Handle request errors
  });
```

Parameters:

* `url`: The resource URL.
* `options`: An optional configuration object containing the HTTP method, headers, request body, credentials, cache settings, and other request options.

The options parameter is optional. If omitted, Fetch performs a GET request using its default settings.

**Basic example**

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => {
    console.log(response);
  })
  .catch((error) => {
    console.error("Request failed:", error.message);
  });
```

# 🗁 Understanding the Fetch Lifecycle

A typical Fetch request follows this process:

```mermaid
flowchart TD
    A["Call fetch()"] --> B["Request sent"]
    B --> C["Server processes request"]
    C --> D["Response received"]
    D --> E["Fetch Promise fulfills with Response"]
    E --> F["Check HTTP status"]
    F --> G["Read response body"]
    G --> H["Process returned data"]
    B --> I["Network or request failure"]
    I --> J["Fetch Promise rejects"]
```

The Fetch Promise generally fulfills when response headers are received, even when the server returns an unsuccessful HTTP status such as `404` or `500`.

The response body must be read separately using methods such as:

* `response.json()`
* `response.text()`
* `response.blob()`
* `response.arrayBuffer()`
* `response.formData()`

# 🗁 Handling Response Objects

The `fetch()` function returns a `Response` object.

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((response) => {
    console.log(response);
    console.log(response.status);
    console.log(response.ok);
    console.log(response.statusText);
  });
```

Important Response properties:

| Property | Description |
|---|---|
| `response.status` | HTTP status code |
| `response.statusText` | HTTP status message |
| `response.ok` | `true` when status is in the 200–299 range |
| `response.headers` | Response headers |
| `response.url` | Final response URL |
| `response.redirected` | Indicates whether the response followed a redirect |
| `response.type` | Response type |
| `response.body` | Readable stream of the response body |
| `response.bodyUsed` | Indicates whether the body has been consumed |

**Checking response status**

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((response) => {
    if (response.ok) {
      console.log("Request successful");
    } else {
      console.log("HTTP error:", response.status);
    }
  });
```

Always check `response.ok` when the application requires successful HTTP responses.

# 🗁 Fetching JSON Data

Use `response.json()` to read a JSON response body.

It returns a Promise that fulfills with the parsed JavaScript value.

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then((users) => {
    console.log(users);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

**Fetching a single user**

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((response) => {
    if (!response.ok) {
      throw new Error("Unable to fetch user");
    }

    return response.json();
  })
  .then((user) => {
    console.log("Name:", user.name);
    console.log("Email:", user.email);
    console.log("Company:", user.company.name);
  })
  .catch(console.error);
```

# 🗁 Using async and await with fetch()

The `async` and `await` syntax provides a readable way to work with Fetch.

```javascript
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.error("Request failed:", error.message);
  }
}

getUsers();
```

The function waits for the Fetch Promise and then waits for the response body to be parsed.

**Fetching one user**

```javascript
async function getUser(userId) {
  try {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${userId}`
    );

    if (!response.ok) {
      throw new Error(`User request failed: ${response.status}`);
    }

    const user = await response.json();

    return user;
  } catch (error) {
    console.error(error.message);
    throw error;
  }
}

getUser(1)
  .then(console.log)
  .catch(console.error);
```

# 🗁 HTTP Request Methods

Fetch supports different HTTP methods through the `method` option.

| Method | Purpose |
|---|---|
| `GET` | Retrieve resources |
| `POST` | Create or submit resources |
| `PUT` | Replace a resource |
| `PATCH` | Partially update a resource |
| `DELETE` | Delete a resource |
| `HEAD` | Retrieve response headers without a response body |
| `OPTIONS` | Discover communication options supported by a resource |

If the method is not specified, Fetch uses `GET`.

# 🗁 GET Request

A GET request retrieves data from a server.

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
  .then((response) => {
    if (!response.ok) {
      throw new Error("Unable to retrieve users");
    }

    return response.json();
  })
  .then((users) => {
    console.log(users);
  })
  .catch(console.error);
```

**GET request with async and await**

```javascript
async function getPosts() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

getPosts()
  .then(console.log)
  .catch(console.error);
```

# 🗁 GET Request with Query Parameters

Use `URLSearchParams` to construct query strings safely.

```javascript
const params = new URLSearchParams({
  userId: 1,
  _limit: 5
});

const url = `https://jsonplaceholder.typicode.com/posts?${params}`;

fetch(url)
  .then((response) => {
    if (!response.ok) {
      throw new Error("Unable to fetch posts");
    }

    return response.json();
  })
  .then(console.log)
  .catch(console.error);
```

**Building query parameters dynamically**

```javascript
function buildQueryString(filters) {
  const params = new URLSearchParams();

  for (const [key, value] of Object.entries(filters)) {
    if (value !== undefined && value !== null && value !== "") {
      params.set(key, String(value));
    }
  }

  return params.toString();
}

const query = buildQueryString({
  search: "javascript",
  category: "programming",
  page: 1,
  limit: 10
});

console.log(query);
```

Output:

```text
search=javascript&category=programming&page=1&limit=10
```

# 🗁 POST Request

A POST request submits data to a server, commonly to create a resource.

Use `JSON.stringify()` to convert a JavaScript object into a JSON request body.

```javascript
async function createUser() {
  const userData = {
    name: "Muhammad",
    email: "muhammad@example.com",
    role: "Developer"
  };

  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users",
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(userData)
    }
  );

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

createUser()
  .then(console.log)
  .catch(console.error);
```

Important options:

* `method`: Defines the HTTP request method.
* `headers`: Specifies request headers.
* `body`: Contains the request payload.

The server must support the requested operation. A successful response depends on the API implementation.

# 🗁 PUT Request

A PUT request generally replaces an existing resource with the submitted representation.

```javascript
async function updateUser(userId) {
  const userData = {
    id: userId,
    name: "Muhammad Iqbal",
    email: "muhammad@example.com"
  };

  const response = await fetch(
    `https://jsonplaceholder.typicode.com/users/${userId}`,
    {
      method: "PUT",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(userData)
    }
  );

  if (!response.ok) {
    throw new Error(`Unable to update user: ${response.status}`);
  }

  return response.json();
}

updateUser(1)
  .then(console.log)
  .catch(console.error);
```

PUT is generally used when the client submits a complete replacement representation of a resource.

# 🗁 PATCH Request

A PATCH request applies a partial modification to an existing resource.

```javascript
async function updateUserEmail(userId) {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/users/${userId}`,
    {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        email: "newemail@example.com"
      })
    }
  );

  if (!response.ok) {
    throw new Error("Unable to update user");
  }

  return response.json();
}

updateUserEmail(1)
  .then(console.log)
  .catch(console.error);
```

The exact PATCH behavior depends on the API and its supported patch format.

# 🗁 DELETE Request

A DELETE request asks the server to remove a resource.

```javascript
async function deleteUser(userId) {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/users/${userId}`,
    {
      method: "DELETE"
    }
  );

  if (!response.ok) {
    throw new Error(`Unable to delete user: ${response.status}`);
  }

  console.log("User deleted successfully");
}

deleteUser(1).catch(console.error);
```

A successful DELETE response may have an empty body, commonly with status `204 No Content`.

Do not automatically call `response.json()` when the server does not return JSON.

# 🗁 HEAD Request

A HEAD request retrieves response headers without downloading the response body.

```javascript
async function checkResource(url) {
  const response = await fetch(url, {
    method: "HEAD"
  });

  console.log("Status:", response.status);
  console.log("Content-Type:", response.headers.get("Content-Type"));
  console.log("Content-Length:", response.headers.get("Content-Length"));
}

checkResource("https://example.com")
  .catch(console.error);
```

HEAD is useful for checking resource metadata when the server supports it.

# 🗁 OPTIONS Request

An OPTIONS request asks the server which communication options are available for a resource.

```javascript
async function checkOptions(url) {
  const response = await fetch(url, {
    method: "OPTIONS"
  });

  console.log("Allowed methods:", response.headers.get("Allow"));
}

checkOptions("https://example.com")
  .catch(console.error);
```

OPTIONS is also used by browsers during CORS preflight requests.

# 🗁 Request Headers

Headers provide additional information about an HTTP request.

Common headers include:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the request body format |
| `Accept` | Specifies acceptable response media types |
| `Authorization` | Sends authentication credentials |
| `Cache-Control` | Provides caching directives |
| `X-Request-ID` | Identifies a request when supported by the API |

**Setting headers**

```javascript
fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Accept": "application/json",
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
  },
  body: JSON.stringify({
    name: "Muhammad"
  })
});
```

Avoid placing real credentials directly in source code.

**Using Headers**

```javascript
const headers = new Headers();

headers.append("Content-Type", "application/json");
headers.append("Accept", "application/json");

fetch("/api/users", {
  method: "POST",
  headers,
  body: JSON.stringify({
    name: "Muhammad"
  })
});
```

You can retrieve, update, or remove headers using the `Headers` API.

```javascript
const headers = new Headers({
  "Content-Type": "application/json",
  "Accept": "application/json"
});

console.log(headers.get("Content-Type"));

headers.set("Accept", "application/problem+json");
headers.delete("Content-Type");
```

# 🗁 Reading Response Headers

Use `response.headers` to inspect response headers.

```javascript
async function getResponseHeaders() {
  const response = await fetch("https://jsonplaceholder.typicode.com/users");

  console.log(response.headers.get("Content-Type"));
  console.log(response.headers.get("Cache-Control"));
  console.log(response.headers.get("Date"));

  for (const [name, value] of response.headers) {
    console.log(name, value);
  }
}

getResponseHeaders().catch(console.error);
```

Header names are case-insensitive.

For cross-origin responses, browser JavaScript can access only permitted response headers. Additional headers must be exposed by the server through CORS configuration.

# 🗁 Request Body Formats

Fetch supports different request body types.

Common formats include:

* JSON
* Plain text
* URL-encoded form data
* Multipart form data
* Blob
* ArrayBuffer
* ReadableStream

# 🗁 Sending JSON Data

```javascript
const user = {
  name: "Muhammad",
  email: "muhammad@example.com"
};

fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(user)
});
```

# 🗁 Sending Plain Text

```javascript
fetch("/api/messages", {
  method: "POST",
  headers: {
    "Content-Type": "text/plain"
  },
  body: "Hello from JavaScript"
});
```

The server must support the submitted media type.

# 🗁 Sending URL-Encoded Data

Use `URLSearchParams` to create `application/x-www-form-urlencoded` data.

```javascript
const formData = new URLSearchParams();

formData.append("username", "muhammad");
formData.append("email", "muhammad@example.com");

fetch("/api/login", {
  method: "POST",
  headers: {
    "Content-Type": "application/x-www-form-urlencoded"
  },
  body: formData
});
```

When a `URLSearchParams` instance is supplied as the body, the browser serializes it into URL-encoded form data.

# 🗁 Sending FormData

`FormData` is useful for submitting HTML form fields and files.

```javascript
const formData = new FormData();

formData.append("name", "Muhammad");
formData.append("email", "muhammad@example.com");

fetch("/api/users", {
  method: "POST",
  body: formData
});
```

Do not manually set the `Content-Type` header when sending `FormData` with Fetch.

The browser automatically generates the multipart content type and its boundary.

**Creating FormData from an HTML form**

```javascript
const form = document.querySelector("#userForm");

const formData = new FormData(form);

fetch("/api/users", {
  method: "POST",
  body: formData
});
```

# 🗁 Uploading Files

Use `FormData` to upload files to a server.

**HTML form**

```html
<form id="uploadForm">
  <input type="file" name="document">
  <button type="submit">Upload</button>
</form>
```

**JavaScript**

```javascript
const form = document.querySelector("#uploadForm");

form.addEventListener("submit", async (event) => {
  event.preventDefault();

  const formData = new FormData(form);

  try {
    const response = await fetch("/api/upload", {
      method: "POST",
      body: formData
    });

    if (!response.ok) {
      throw new Error("File upload failed");
    }

    const result = await response.json();

    console.log(result);
  } catch (error) {
    console.error(error.message);
  }
});
```

The server must support multipart file uploads and validate the uploaded content.

# 🗁 Downloading Files

Use `response.blob()` to read binary response data.

```javascript
async function downloadFile() {
  const response = await fetch("/files/report.pdf");

  if (!response.ok) {
    throw new Error("Unable to download file");
  }

  const blob = await response.blob();

  const url = URL.createObjectURL(blob);

  const link = document.createElement("a");

  link.href = url;
  link.download = "report.pdf";

  document.body.appendChild(link);
  link.click();
  link.remove();

  URL.revokeObjectURL(url);
}

downloadFile().catch(console.error);
```

`URL.createObjectURL()` creates a temporary object URL for the downloaded data.

The object URL should be revoked after it is no longer needed. For downloads where the browser may need time to consume the resource, defer revocation until it is safe to do so.

# 🗁 Reading Different Response Types

Fetch provides several methods for consuming a response body.

| Method | Returns | Use case |
|---|---|---|
| `response.json()` | Promise of parsed JavaScript value | JSON responses |
| `response.text()` | Promise of string | Plain text, HTML, XML |
| `response.blob()` | Promise of Blob | Images, PDFs, binary files |
| `response.arrayBuffer()` | Promise of ArrayBuffer | Binary processing |
| `response.formData()` | Promise of FormData | Multipart form responses |
| `response.bytes()` | Promise of Uint8Array | Direct byte access in supporting environments |

A response body is generally a one-time consumable stream. Once consumed, it cannot be read again from the same Response object unless it was cloned beforehand.

**Reading plain text**

```javascript
async function getText() {
  const response = await fetch("/api/message");

  if (!response.ok) {
    throw new Error("Unable to load message");
  }

  const message = await response.text();

  console.log(message);
}

getText().catch(console.error);
```

**Reading an image**

```javascript
async function loadImage() {
  const response = await fetch("/images/photo.jpg");

  if (!response.ok) {
    throw new Error("Unable to load image");
  }

  const blob = await response.blob();

  const imageUrl = URL.createObjectURL(blob);

  const image = document.querySelector("#preview");

  image.src = imageUrl;

  image.addEventListener("load", () => {
    URL.revokeObjectURL(imageUrl);
  }, { once: true });
}

loadImage().catch(console.error);
```

# 🗁 Response Body Consumption

The response body is represented by a readable stream.

Methods such as `json()`, `text()`, and `blob()` consume the body.

Incorrect:

```javascript
const response = await fetch("/api/users");

const data = await response.json();

const text = await response.text();
```

The second body-reading operation fails because the body has already been consumed.

Correct:

```javascript
const response = await fetch("/api/users");

const data = await response.json();

console.log(data);
```

If the same response needs to be consumed in multiple ways, clone it before reading its body.

```javascript
const response = await fetch("/api/users");

const responseCopy = response.clone();

const jsonData = await response.json();
const textData = await responseCopy.text();

console.log(jsonData);
console.log(textData);
```

Cloning a response tees its body stream. For large responses, avoid unnecessary cloning because it can increase memory usage.

# 🗁 Request and Response Objects

The Fetch API provides `Request` and `Response` constructors.

A `Request` object represents an HTTP request.

```javascript
const request = new Request("/api/users", {
  method: "GET",
  headers: {
    "Accept": "application/json"
  }
});

fetch(request)
  .then((response) => response.json())
  .then(console.log)
  .catch(console.error);
```

A `Response` object represents an HTTP response.

```javascript
const response = new Response(
  JSON.stringify({
    message: "Success"
  }),
  {
    status: 200,
    headers: {
      "Content-Type": "application/json"
    }
  }
);

response.json().then(console.log);
```

Custom Response objects are useful in testing, service workers, and other request-handling workflows.

# 🗁 Fetch Options

The Fetch options object controls request behavior.

| Option | Description |
|---|---|
| `method` | HTTP request method |
| `headers` | Request headers |
| `body` | Request payload |
| `mode` | Request mode, such as `cors` or `no-cors` |
| `credentials` | Controls credential handling |
| `cache` | Controls HTTP cache behavior |
| `redirect` | Controls redirect handling |
| `referrer` | Sets the request referrer |
| `referrerPolicy` | Controls referrer information |
| `integrity` | Specifies expected resource integrity |
| `signal` | Provides an AbortSignal |
| `keepalive` | Allows eligible requests to continue during page unloading |
| `priority` | Provides a request priority hint where supported |

Example:

```javascript
fetch("/api/users", {
  method: "GET",
  mode: "cors",
  credentials: "same-origin",
  cache: "no-cache",
  redirect: "follow",
  referrerPolicy: "strict-origin-when-cross-origin",
  headers: {
    "Accept": "application/json"
  }
});
```

# 🗁 CORS and Fetch

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls requests between different origins.

An origin consists of:

* Protocol
* Hostname
* Port

For example:

```text
https://example.com
https://api.example.com
```

These are different origins because their hostnames differ.

A browser may block JavaScript from reading a cross-origin response unless the server provides appropriate CORS headers.

**Cross-origin request**

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then(console.log)
  .catch(console.error);
```

The API server may need to return a header such as:

```http
Access-Control-Allow-Origin: https://example.com
```

**Simple CORS requests**

Some cross-origin requests can be sent without a preflight request when they meet the browser's CORS-safelisted method, header, and content-type requirements.

**Preflight requests**

For requests that require preflight, the browser sends an OPTIONS request to check whether the server permits the intended method and headers.

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Browser->>Server: OPTIONS preflight
    Server-->>Browser: CORS permission headers
    Browser->>Server: Actual HTTP request
    Server-->>Browser: Response with CORS headers
```

The server must correctly configure CORS. Client-side JavaScript cannot bypass browser CORS enforcement.

# 🗁 Fetch Credentials

The `credentials` option controls whether credentials such as cookies are included in requests and whether applicable response credentials are respected.

Supported values:

| Value | Description |
|---|---|
| `omit` | Never send credentials |
| `same-origin` | Send credentials for same-origin requests |
| `include` | Include credentials for cross-origin requests when permitted |

**Same-origin request**

```javascript
fetch("/api/profile", {
  credentials: "same-origin"
});
```

**Cross-origin request with credentials**

```javascript
fetch("https://api.example.com/profile", {
  credentials: "include"
});
```

For credentialed cross-origin requests, the server must allow credentials through CORS and specify an explicit permitted origin rather than `*`.

Cookie settings such as `SameSite`, `Secure`, and browser privacy policies also affect whether cookies are sent.

# 🗁 Fetch Cache Options

The `cache` option controls how Fetch interacts with the browser's HTTP cache.

Common values include:

| Value | Description |
|---|---|
| `default` | Use normal browser cache behavior |
| `no-store` | Do not use the HTTP cache for the request |
| `reload` | Bypass cache lookup and update the cache |
| `no-cache` | Revalidate a cached response before using it |
| `force-cache` | Use a matching cached response when available |
| `only-if-cached` | Use only a cached response; requires compatible request settings |

**Bypassing cache**

```javascript
fetch("/api/users", {
  cache: "no-store"
})
  .then((response) => response.json())
  .then(console.log);
```

**Revalidating cached data**

```javascript
fetch("/api/products", {
  cache: "no-cache"
})
  .then((response) => response.json())
  .then(console.log);
```

Actual caching behavior also depends on HTTP cache headers and browser implementation.

# 🗁 Redirect Handling

The `redirect` option controls how Fetch handles redirects.

| Value | Description |
|---|---|
| `follow` | Automatically follow redirects |
| `error` | Reject when a redirect occurs |
| `manual` | Handle the redirect manually according to Fetch redirect rules |

**Following redirects**

```javascript
fetch("/old-url", {
  redirect: "follow"
})
  .then((response) => {
    console.log(response.url);
    console.log(response.redirected);
  });
```

**Rejecting redirects**

```javascript
fetch("/old-url", {
  redirect: "error"
})
  .then(console.log)
  .catch((error) => {
    console.error("Redirect rejected:", error.message);
  });
```

Manual redirect handling is restricted by browser security rules, particularly for cross-origin requests.

# 🗁 Request Timeout

Fetch does not provide a direct `timeout` option.

Use `AbortController` to implement a timeout.

```javascript
async function fetchWithTimeout(url, timeout = 5000) {
  const controller = new AbortController();

  const timer = setTimeout(() => {
    controller.abort();
  }, timeout);

  try {
    const response = await fetch(url, {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("Request timed out");
    }

    throw error;
  } finally {
    clearTimeout(timer);
  }
}

fetchWithTimeout("/api/users")
  .then(console.log)
  .catch(console.error);
```

# 🗁 Request Cancellation

An `AbortController` can cancel an active Fetch request.

```javascript
const controller = new AbortController();

async function loadUsers() {
  try {
    const response = await fetch("/api/users", {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error("Unable to load users");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Request was cancelled");
      return;
    }

    console.error(error.message);
  }
}

loadUsers();

// Cancel the request when needed.
controller.abort();
```

**Cancellation with a button**

```html
<button id="loadUsers">Load Users</button>
<button id="cancelRequest">Cancel Request</button>
```

```javascript
let controller;

document.querySelector("#loadUsers").addEventListener("click", async () => {
  controller = new AbortController();

  try {
    const response = await fetch("/api/users", {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error("Unable to load users");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    if (error.name === "AbortError") {
      console.log("Request cancelled");
    } else {
      console.error(error.message);
    }
  }
});

document.querySelector("#cancelRequest").addEventListener("click", () => {
  controller?.abort();
});
```

# 🗁 AbortSignal.timeout()

Modern JavaScript environments support `AbortSignal.timeout()`.

It creates an AbortSignal that automatically aborts after the specified number of milliseconds.

```javascript
async function getUsers() {
  const response = await fetch("/api/users", {
    signal: AbortSignal.timeout(5000)
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

getUsers()
  .then(console.log)
  .catch(console.error);
```

The timeout signal can also be combined with another cancellation signal using `AbortSignal.any()`.

```javascript
const controller = new AbortController();

const signal = AbortSignal.any([
  controller.signal,
  AbortSignal.timeout(10000)
]);

fetch("/api/users", { signal })
  .then((response) => response.json())
  .then(console.log)
  .catch(console.error);
```

# 🗁 Handling Network Errors

Fetch rejects when a request cannot be completed because of conditions such as network failures, invalid request configuration, or abort signals.

It does not normally reject merely because the server returns an HTTP error status.

```javascript
async function loadData() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Request failed:", error.message);
  }
}

loadData();
```

Distinguish between:

| Error type | Example |
|---|---|
| Network failure | Server cannot be reached |
| HTTP error | Server returns `404` or `500` |
| Parsing error | Response contains invalid JSON |
| Abort error | Request is cancelled |
| Application error | API returns data that violates application rules |

**Handling HTTP errors separately**

```javascript
async function getUser(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Request or processing error:", error.message);

    throw error;
  }
}
```

# 🗁 Creating a Reusable API Client

A reusable API client centralizes request configuration, headers, response parsing, and error handling.

```javascript
const API_BASE_URL = "/api";

async function apiRequest(endpoint, options = {}) {
  const url = `${API_BASE_URL}${endpoint}`;

  const response = await fetch(url, {
    ...options,
    headers: {
      "Accept": "application/json",
      ...options.headers
    }
  });

  if (!response.ok) {
    throw new Error(
      `API request failed: ${response.status} ${response.statusText}`
    );
  }

  if (response.status === 204) {
    return null;
  }

  const contentType = response.headers.get("Content-Type");

  if (contentType?.includes("application/json")) {
    return response.json();
  }

  return response.text();
}
```

**Using the API client**

```javascript
async function getUsers() {
  return apiRequest("/users");
}

async function createUser(user) {
  return apiRequest("/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });
}

async function deleteUser(id) {
  return apiRequest(`/users/${id}`, {
    method: "DELETE"
  });
}

getUsers()
  .then(console.log)
  .catch(console.error);
```

This example assumes the API uses JSON for ordinary responses and returns `204` for successful operations without a response body.

# 🗁 Adding Authentication Headers

An API may require an access token for protected resources.

```javascript
async function getProtectedData(token) {
  const response = await fetch("/api/protected", {
    headers: {
      "Authorization": `Bearer ${token}`,
      "Accept": "application/json"
    }
  });

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  return response.json();
}
```

For production applications:

* Obtain tokens through the application's authentication flow.
* Do not hardcode secrets in frontend source code.
* Avoid exposing long-lived credentials.
* Use HTTPS.
* Follow the API's token expiration and refresh requirements.

# 🗁 Fetch with Retry

A retry mechanism can repeat a request when a temporary failure occurs.

Not every failure should be retried. Retry only appropriate operations and failure conditions.

For example, a network error or HTTP `503` may be temporary, while an HTTP `400` usually requires correcting the request.

```javascript
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function fetchWithRetry(url, options = {}, retries = 3) {
  let lastError;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, options);

      if (response.ok) {
        return response;
      }

      const shouldRetry = [
        429,
        500,
        502,
        503,
        504
      ].includes(response.status);

      if (!shouldRetry || attempt === retries) {
        throw new Error(`HTTP error: ${response.status}`);
      }

      lastError = new Error(`HTTP error: ${response.status}`);
    } catch (error) {
      if (error.name === "AbortError") {
        throw error;
      }

      lastError = error;

      if (attempt === retries) {
        throw lastError;
      }
    }

    await delay(1000 * (attempt + 1));
  }

  throw lastError;
}
```

This is a basic example. Production retry implementations should consider:

* Whether the request is safe to repeat.
* Exponential backoff.
* Random jitter.
* `Retry-After` response headers.
* Maximum retry duration.
* Request cancellation.
* Idempotency keys for operations that may create or modify resources.

Do not blindly retry POST requests because a server may have completed the operation even if the client did not receive its response.

# 🗁 Parallel Fetch Requests

Use `Promise.all()` when multiple requests are independent.

```javascript
async function loadDashboard() {
  const [usersResponse, postsResponse, productsResponse] =
    await Promise.all([
      fetch("/api/users"),
      fetch("/api/posts"),
      fetch("/api/products")
    ]);

  const responses = [
    usersResponse,
    postsResponse,
    productsResponse
  ];

  for (const response of responses) {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
  }

  const [users, posts, products] = await Promise.all(
    responses.map((response) => response.json())
  );

  return {
    users,
    posts,
    products
  };
}

loadDashboard()
  .then(console.log)
  .catch(console.error);
```

The requests execute concurrently, and the results preserve their corresponding input order.

# 🗁 Fetch with Promise.allSettled()

Use `Promise.allSettled()` when individual request failures should not prevent other results from being processed.

```javascript
async function loadResources() {
  const urls = [
    "/api/users",
    "/api/posts",
    "/api/products"
  ];

  const results = await Promise.allSettled(
    urls.map(async (url) => {
      const response = await fetch(url);

      if (!response.ok) {
        throw new Error(`Request failed: ${response.status}`);
      }

      return response.json();
    })
  );

  results.forEach((result, index) => {
    if (result.status === "fulfilled") {
      console.log(`Resource ${index} loaded:`, result.value);
    } else {
      console.error(`Resource ${index} failed:`, result.reason);
    }
  });
}

loadResources();
```

# 🗁 Fetch with Promise.race()

`Promise.race()` can be used to select the first settled operation.

```javascript
const request = fetch("/api/users");

const timeout = new Promise((resolve, reject) => {
  setTimeout(() => {
    reject(new Error("Request timed out"));
  }, 5000);
});

Promise.race([request, timeout])
  .then((response) => {
    console.log(response);
  })
  .catch((error) => {
    console.error(error.message);
  });
```

This approach does not cancel the original Fetch request when the timeout wins. Prefer `AbortController` when actual request cancellation is required.

# 🗁 Fetch with Promise.any()

`Promise.any()` is useful when the application can retrieve equivalent data from multiple alternative endpoints.

```javascript
const servers = [
  "https://server-one.example.com/api/data",
  "https://server-two.example.com/api/data",
  "https://server-three.example.com/api/data"
];

const requests = servers.map(async (url) => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Server failed: ${response.status}`);
  }

  return response.json();
});

Promise.any(requests)
  .then((data) => {
    console.log("First successful result:", data);
  })
  .catch((error) => {
    console.error("All servers failed:", error.errors);
  });
```

# 🗁 Fetch with Readable Streams

Fetch response bodies are readable streams.

For large responses, processing the stream incrementally can reduce the need to load the entire response into memory.

```javascript
async function readStream(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  if (!response.body) {
    throw new Error("Response body is unavailable");
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  try {
    while (true) {
      const { done, value } = await reader.read();

      if (done) {
        break;
      }

      const chunk = decoder.decode(value, {
        stream: true
      });

      console.log(chunk);
    }

    const remaining = decoder.decode();

    if (remaining) {
      console.log(remaining);
    }
  } finally {
    reader.releaseLock();
  }
}

readStream("/api/large-data").catch(console.error);
```

The `TextDecoder` converts incoming byte chunks into text.

The `stream: true` option preserves incomplete multibyte character sequences between chunks.

# 🗁 Processing Server-Sent Events

Server-Sent Events (SSE) allow a server to send a continuous stream of events to a client.

For standard browser applications, `EventSource` is generally the simplest API for consuming SSE. Fetch can also be used when custom request headers, request methods, or stream processing are required.

```javascript
async function listenToEvents(url) {
  const response = await fetch(url, {
    headers: {
      "Accept": "text/event-stream"
    }
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  if (!response.body) {
    throw new Error("Streaming is unavailable");
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  try {
    while (true) {
      const { done, value } = await reader.read();

      if (done) {
        break;
      }

      const chunk = decoder.decode(value, {
        stream: true
      });

      console.log(chunk);
    }
  } finally {
    reader.releaseLock();
  }
}
```

A production SSE parser must handle event boundaries, partial lines, multiple fields, comments, and reconnection behavior. Reading arbitrary stream chunks as complete events is not sufficient.

# 🗁 Working with Response Types

A server may return different content types.

```javascript
async function handleResponse(response) {
  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const contentType = response.headers.get("Content-Type") || "";

  if (contentType.includes("application/json")) {
    return response.json();
  }

  if (contentType.includes("text/")) {
    return response.text();
  }

  if (contentType.includes("image/")) {
    return response.blob();
  }

  return response.arrayBuffer();
}
```

Use content negotiation and explicit API contracts where possible rather than relying entirely on automatic content-type detection.

# 🗁 Handling Empty Responses

Some successful HTTP responses do not contain a body.

For example, `204 No Content` indicates successful processing without response content.

```javascript
async function deleteResource(id) {
  const response = await fetch(`/api/resources/${id}`, {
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

Do not call `response.json()` on an empty response body.

# 🗁 Working with HTTP Status Codes

Common HTTP status codes include:

| Status | Meaning |
|---|---|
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

**Status-aware handling**

```javascript
async function requestData(url) {
  const response = await fetch(url);

  if (response.status === 401) {
    throw new Error("Authentication required");
  }

  if (response.status === 403) {
    throw new Error("Access denied");
  }

  if (response.status === 404) {
    throw new Error("Resource not found");
  }

  if (response.status === 429) {
    throw new Error("Too many requests");
  }

  if (!response.ok) {
    throw new Error(`Server error: ${response.status}`);
  }

  return response.json();
}
```

# 🗁 Security Considerations

When using Fetch in web applications:

* Always use HTTPS for sensitive communication.
* Validate user input before constructing request URLs.
* Avoid exposing private API keys and secrets in frontend code.
* Do not trust data returned by external APIs.
* Validate response data before using it in application logic.
* Use appropriate authentication and authorization mechanisms.
* Configure CORS on the server.
* Avoid placing sensitive information in query strings.
* Use appropriate content types.
* Handle redirects carefully when dealing with sensitive requests.
* Avoid logging access tokens, passwords, and other sensitive values.
* Use `AbortController` to cancel requests that are no longer needed.
* Follow the server's rate limits and retry policies.

# 🗁 Common Fetch Mistakes

**Not checking response.ok**

Incorrect:

```javascript
const response = await fetch("/api/users");

const users = await response.json();
```

Correct:

```javascript
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error(`HTTP error: ${response.status}`);
}

const users = await response.json();
```

**Forgetting to return response.json()**

Incorrect:

```javascript
fetch("/api/users")
  .then((response) => {
    response.json();
  })
  .then((users) => {
    console.log(users);
  });
```

Correct:

```javascript
fetch("/api/users")
  .then((response) => response.json())
  .then((users) => {
    console.log(users);
  });
```

**Sending an object without JSON serialization**

Incorrect:

```javascript
fetch("/api/users", {
  method: "POST",
  body: {
    name: "Muhammad"
  }
});
```

Correct:

```javascript
fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "Muhammad"
  })
});
```

**Manually setting multipart Content-Type**

Incorrect:

```javascript
fetch("/api/upload", {
  method: "POST",
  headers: {
    "Content-Type": "multipart/form-data"
  },
  body: new FormData()
});
```

Correct:

```javascript
fetch("/api/upload", {
  method: "POST",
  body: new FormData()
});
```

**Reading a response body twice**

Incorrect:

```javascript
const response = await fetch("/api/users");

const users = await response.json();
const text = await response.text();
```

Correct:

```javascript
const response = await fetch("/api/users");

const users = await response.json();

console.log(users);
```

**Assuming HTTP errors reject Fetch**

Incorrect:

```javascript
fetch("/api/users")
  .catch((error) => {
    console.error("This does not handle HTTP 404 or 500 responses");
  });
```

Correct:

```javascript
fetch("/api/users")
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .catch(console.error);
```

# 🗁 Fetch Best Practices

* Use `async` and `await` for readable request workflows.
* Check `response.ok` before processing successful response data.
* Use `URLSearchParams` for query-string construction.
* Use `JSON.stringify()` when sending JSON.
* Set the appropriate `Content-Type` header for the request body.
* Let the browser set the multipart boundary when sending `FormData`.
* Handle network errors and HTTP errors separately.
* Avoid consuming the same response body more than once.
* Use `Promise.all()` for independent requests.
* Use `AbortController` for cancellation and timeouts.
* Use a reusable API client for shared request logic.
* Handle empty responses such as `204 No Content`.
* Validate response data before using it.
* Respect API rate limits.
* Retry only appropriate failures and operations.
* Keep authentication credentials out of frontend source code.
* Use HTTPS for sensitive communication.
* Configure CORS on the server instead of attempting to bypass it in the client.
* Prefer streaming for large response bodies when appropriate.

# 🗁 Quick Reference

| Task | Syntax |
|---|---|
| GET request | `fetch(url)` |
| POST request | `fetch(url, { method: "POST" })` |
| PUT request | `fetch(url, { method: "PUT" })` |
| PATCH request | `fetch(url, { method: "PATCH" })` |
| DELETE request | `fetch(url, { method: "DELETE" })` |
| Set headers | `headers: { "Accept": "application/json" }` |
| Send JSON | `body: JSON.stringify(data)` |
| Read JSON | `response.json()` |
| Read text | `response.text()` |
| Read Blob | `response.blob()` |
| Read ArrayBuffer | `response.arrayBuffer()` |
| Read FormData | `response.formData()` |
| Check status | `response.ok` |
| Get status code | `response.status` |
| Read response header | `response.headers.get("Content-Type")` |
| Cancel request | `controller.abort()` |
| Set timeout | `AbortSignal.timeout(5000)` |
| Query parameters | `new URLSearchParams(params)` |
| Upload files | `body: new FormData()` |
| Handle concurrent requests | `Promise.all([...])` |
| Handle every outcome | `Promise.allSettled([...])` |

# 🗁 Further Reading

* [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN: Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
* [MDN: fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)
* [MDN: Request](https://developer.mozilla.org/en-US/docs/Web/API/Request)
* [MDN: Response](https://developer.mozilla.org/en-US/docs/Web/API/Response)
* [MDN: Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers)
* [MDN: FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
* [MDN: URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
* [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
* [MDN: AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)
* [MDN: ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)
* [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [MDN: HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
* [MDN: HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

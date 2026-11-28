# Request API

The **Request** interface represents an HTTP request in the Fetch API.

It provides a structured way to define request information before sending it to a server.

A Request object can contain:

* Request URL.
* HTTP method.
* Request headers.
* Request body.
* Request mode.
* Credentials policy.
* Cache behavior.
* Redirect behavior.
* Referrer information.
* Abort signal.

The Request interface is useful when you want to separate request configuration from the actual network operation.

# 🗁 Creating a Request Object

Use the `Request` constructor to create a Request object.

```javascript
const request = new Request("/api/users");

console.log(request);
```

The constructor accepts a URL or another Request object and an optional configuration object.

```javascript
const request = new Request("/api/users", {
  method: "GET"
});

const response = await fetch(request);

const users = await response.json();

console.log(users);
```

The Request object can be passed directly to `fetch()`.

# 🗁 Request Constructor Syntax

```javascript
new Request(input, options);
```

**Parameters:**

* `input`: A URL, string, or existing Request object.
* `options`: Optional request configuration.

Example:

```javascript
const request = new Request(
  "https://api.example.com/users",
  {
    method: "GET",
    headers: {
      Accept: "application/json"
    }
  }
);
```

# 🗁 Request Properties

A Request object exposes properties describing the configured request.

| Property | Description |
| --- | --- |
| `request.url` | Request URL |
| `request.method` | HTTP method |
| `request.headers` | Request headers |
| `request.body` | Request body stream, or `null` |
| `request.bodyUsed` | Indicates whether the body has been consumed |
| `request.mode` | Request mode |
| `request.credentials` | Credentials policy |
| `request.cache` | Cache mode |
| `request.redirect` | Redirect handling policy |
| `request.referrer` | Referrer URL |
| `request.referrerPolicy` | Referrer policy |
| `request.integrity` | Subresource integrity metadata |
| `request.signal` | Abort signal associated with the request |
| `request.destination` | Request destination |
| `request.keepalive` | Indicates whether the request is configured to outlive its initiating page context, subject to browser constraints |

Example:

```javascript
const request = new Request("/api/products", {
  method: "GET"
});

console.log(request.url);
console.log(request.method);
console.log(request.headers);
console.log(request.credentials);
console.log(request.mode);
```

Some properties have browser-controlled values and cannot be freely configured.

# 🗁 HTTP Method

The `method` option specifies the HTTP method used for a request.

Common methods include:

* `GET`: Retrieve a resource.
* `POST`: Submit data or create a resource.
* `PUT`: Replace a resource representation.
* `PATCH`: Partially update a resource.
* `DELETE`: Request resource deletion.
* `HEAD`: Retrieve response headers without the response body.
* `OPTIONS`: Discover communication options supported by a server.

Example:

```javascript
const request = new Request("/api/users", {
  method: "POST"
});

console.log(request.method);
```

HTTP method support and behavior are ultimately determined by the server.

# 🗁 Request Headers

Headers provide additional information about a request.

They can describe accepted response formats, content types, authorization information, and other request metadata.

Use the `headers` option to configure headers.

```javascript
const request = new Request("/api/users", {
  method: "GET",
  headers: {
    Accept: "application/json",
    Authorization: "Bearer YOUR_ACCESS_TOKEN"
  }
});
```

You can also pass a `Headers` object.

```javascript
const headers = new Headers();

headers.set("Accept", "application/json");

const request = new Request("/api/users", {
  headers
});
```

The Headers interface is covered in its dedicated documentation.

# 🗁 Request Body

The `body` option contains data sent to the server.

Common body types include:

* Strings.
* `Blob`.
* `ArrayBuffer`.
* Typed arrays.
* `DataView`.
* `FormData`.
* `URLSearchParams`.
* `ReadableStream`, subject to request requirements.

A GET or HEAD request cannot have a body.

**JSON request body:**

```javascript
const user = {
  name: "John Doe",
  email: "john@example.com"
};

const request = new Request("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(user)
});

const response = await fetch(request);
```

**FormData request body:**

```javascript
const formData = new FormData();

formData.append("username", "john");
formData.append("email", "john@example.com");

const request = new Request("/api/register", {
  method: "POST",
  body: formData
});

const response = await fetch(request);
```

When using `FormData`, let the browser generate the multipart boundary rather than manually setting the `Content-Type` header.

# 🗁 Request Mode

The `mode` option controls how a request interacts with browser cross-origin restrictions.

Common values:

| Value | Description |
| --- | --- |
| `cors` | Allows cross-origin requests subject to CORS rules |
| `same-origin` | Restricts requests to the same origin |
| `no-cors` | Allows certain restricted cross-origin requests but produces an opaque response |

Example:

```javascript
const request = new Request("/api/users", {
  mode: "same-origin"
});
```

The default mode for ordinary Fetch requests is generally `cors`.

A `no-cors` request is highly restricted. Its response is opaque, meaning JavaScript cannot inspect its status, headers, or body.

It is not a workaround for CORS restrictions.

# 🗁 Credentials Policy

The `credentials` option controls whether credentials are included with a request.

Supported values:

| Value | Description |
| --- | --- |
| `omit` | Excludes credentials |
| `same-origin` | Includes credentials for same-origin requests |
| `include` | Includes credentials for cross-origin requests as well, subject to browser policies |

Example:

```javascript
const request = new Request("/api/profile", {
  credentials: "include"
});

const response = await fetch(request);
```

This setting is commonly used when an application relies on cookie-based authentication.

Cross-origin credentialed requests also require appropriate server-side CORS configuration.

# 🗁 Cache Mode

The `cache` option controls how Fetch interacts with the browser's HTTP cache.

Common values:

| Value | Description |
| --- | --- |
| `default` | Uses the browser's normal HTTP caching behavior |
| `no-store` | Avoids using the HTTP cache for the request and storing its response there |
| `reload` | Fetches from the network without using a cached response and updates the cache |
| `no-cache` | Revalidates a cached response with the server when applicable |
| `force-cache` | Uses a matching cached response when available, even if stale |
| `only-if-cached` | Uses only a matching cached response; requires `same-origin` mode |

Example:

```javascript
const request = new Request("/api/products", {
  cache: "no-store"
});

const response = await fetch(request);
```

Cache behavior can also be influenced by HTTP caching headers such as `Cache-Control`, `ETag`, and `Last-Modified`.

# 🗁 Redirect Mode

The `redirect` option controls how Fetch handles HTTP redirects.

Supported values:

| Value | Description |
| --- | --- |
| `follow` | Automatically follows redirects |
| `error` | Rejects the request when a redirect occurs |
| `manual` | Exposes redirect handling according to Fetch's manual redirect behavior; cross-origin redirects can produce opaque redirect responses |

Example:

```javascript
const request = new Request("/api/redirect", {
  redirect: "error"
});

const response = await fetch(request);
```

The default behavior is `follow`.

Manual redirect handling has browser security limitations, particularly for cross-origin requests.

# 🗁 Referrer and Referrer Policy

The `referrer` option controls the referrer associated with a request.

The `referrerPolicy` option controls how much referrer information is sent.

Example:

```javascript
const request = new Request("/api/data", {
  referrerPolicy: "strict-origin-when-cross-origin"
});

const response = await fetch(request);
```

Common referrer policies include:

* `no-referrer`
* `origin`
* `same-origin`
* `strict-origin`
* `origin-when-cross-origin`
* `strict-origin-when-cross-origin`
* `no-referrer-when-downgrade`
* `unsafe-url`

The browser applies the selected policy when determining the outgoing referrer information.

# 🗁 Request Integrity

The `integrity` option specifies expected cryptographic hashes for a resource.

It is primarily useful when fetching resources that require Subresource Integrity verification.

```javascript
const request = new Request("/scripts/library.js", {
  integrity: "sha384-EXPECTED_HASH_VALUE"
});

const response = await fetch(request);
```

The browser verifies the downloaded resource against the supplied integrity metadata.

A mismatched integrity value causes the request to fail.

# 🗁 Abort Signal

The `signal` option associates an `AbortSignal` with a request.

It allows the request to be cancelled using an `AbortController`.

```javascript
const controller = new AbortController();

const request = new Request("/api/users", {
  signal: controller.signal
});

const promise = fetch(request);

controller.abort();
```

When the request is aborted, the Fetch Promise rejects with an abort-related error.

This is useful when:

* A user navigates away from a page.
* A search query becomes outdated.
* A component is removed.
* A request exceeds an application-defined timeout.

AbortController and cancellation strategies are covered separately.

# 🗁 Cloning a Request

The `clone()` method creates a copy of a Request object.

```javascript
const originalRequest = new Request("/api/users", {
  method: "GET",
  headers: {
    Accept: "application/json"
  }
});

const clonedRequest = originalRequest.clone();

console.log(originalRequest.url);
console.log(clonedRequest.url);
```

A Request body is a stream. Cloning handles its stream so that both requests can independently consume their respective bodies.

A request with an already consumed or otherwise unusable body cannot be cloned.

# 🗁 Request Body Consumption

Request bodies are streams and generally can be consumed only once.

The `bodyUsed` property indicates whether the body has been read.

```javascript
const request = new Request("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    name: "John"
  })
});

console.log(request.bodyUsed);

const body = await request.json();

console.log(body);
console.log(request.bodyUsed);
```

After the body has been consumed, attempting to read it again will fail.

If multiple independent consumers need access to the body, clone the Request before consuming it.

# 🗁 Reusing Request Objects

A Request object can be passed to `fetch()`.

However, its body cannot be consumed repeatedly.

For reusable request configurations, create a new Request for each operation.

```javascript
function createUsersRequest() {
  return new Request("/api/users", {
    method: "GET",
    headers: {
      Accept: "application/json"
    }
  });
}

async function loadUsers() {
  const request = createUsersRequest();

  const response = await fetch(request);

  if (!response.ok) {
    throw new Error(`HTTP Error: ${response.status}`);
  }

  return response.json();
}
```

This approach keeps request configuration reusable without attempting to reuse an already consumed body.

# 🗁 Request vs Fetch Options

Both a Request object and the second argument of `fetch()` can configure an HTTP request.

**Using fetch options:**

```javascript
const response = await fetch("/api/users", {
  method: "GET",
  headers: {
    Accept: "application/json"
  }
});
```

**Using a Request object:**

```javascript
const request = new Request("/api/users", {
  method: "GET",
  headers: {
    Accept: "application/json"
  }
});

const response = await fetch(request);
```

The Request approach is useful when request configuration needs to be created, inspected, passed between functions, or reused as a template.

# 🗁 Best Practices

* Use Request objects when request configuration needs to be separated from request execution.
* Specify HTTP methods explicitly when they are not GET.
* Use appropriate request headers.
* Serialize JSON request bodies with `JSON.stringify()`.
* Avoid setting multipart boundaries manually when using `FormData`.
* Do not attach bodies to GET or HEAD requests.
* Use HTTPS for sensitive communication.
* Choose an appropriate credentials policy.
* Understand the limitations of `no-cors` mode.
* Use AbortController when requests need cancellation.
* Avoid consuming a request body more than once.
* Create fresh Request objects when performing independent operations.

# 🗁 Important Things to Remember

* `Request` represents an HTTP request.
* Create Request objects using the `Request` constructor.
* Pass a Request object directly to `fetch()`.
* Request properties describe the URL, method, headers, body, and request policies.
* Request bodies are streams and generally can be consumed only once.
* `clone()` creates a copy of a Request.
* `signal` connects a request to cancellation logic.
* Request configuration does not guarantee that the server will accept or process the request.

# 🗁 Related Topics

* Fetch API fundamentals.
* Response objects and response body handling.
* Headers interface.
* AbortController and AbortSignal.
* HTTP methods and status codes.
* CORS and Same-Origin Policy.
* HTTP caching.

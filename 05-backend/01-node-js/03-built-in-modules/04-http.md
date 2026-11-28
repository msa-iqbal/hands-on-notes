# Node.js HTTP Module

The Node.js HTTP module provides functionality for creating HTTP servers, handling incoming HTTP requests, and making HTTP requests to other servers.

HTTP (Hypertext Transfer Protocol) is the foundation of communication between web clients and servers.

Node.js includes a built-in HTTP module, allowing developers to build web servers and HTTP clients without installing external packages.

The module is commonly used for:

* Creating web servers.
* Building REST APIs.
* Handling incoming requests.
* Sending HTTP responses.
* Making requests to external APIs.
* Managing request and response headers.
* Working with HTTP methods and status codes.
* Handling request and response streams.

# 🗁 What Is the HTTP Module?

The `node:http` module implements HTTP/1.1 functionality.

It provides two primary capabilities:

* **HTTP Server:** Receives requests from clients and sends responses.
* **HTTP Client:** Sends requests to other HTTP servers and processes their responses.

Example architecture:

```text
                 HTTP Request
┌────────────┐ ───────────────────► ┌──────────────┐
│   Client   │                      │ Node.js HTTP │
│            │ ◄─────────────────── │    Server    │
└────────────┘     HTTP Response    └──────────────┘
```

A client might be a browser, mobile application, frontend application, or another backend service.

# 🗁 Importing the HTTP Module

The HTTP module is built into Node.js.

No external installation is required.

**ES Modules**

```javascript
import http from "node:http";
```

You can also import specific functions and classes:

```javascript
import {
  createServer,
  request,
  get,
} from "node:http";
```

**CommonJS**

```javascript
const http = require("node:http");
```

# 🗁 Creating an HTTP Server

The `http.createServer()` method creates an HTTP server.

It accepts a callback that executes whenever the server receives a request.

The callback receives two arguments:

* `request` — Information about the incoming request.
* `response` — Methods for sending a response to the client.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.writeHead(200, {
    "Content-Type": "text/plain",
  });

  response.end("Hello from Node.js!");
});

server.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

Run:

```bash
node server.js
```

Open:

```text
http://localhost:3000
```

Response:

```text
Hello from Node.js!
```

**How It Works**

* `http.createServer()` creates the server.
* The callback handles incoming requests.
* `response.writeHead()` sets the response status and headers.
* `response.end()` sends the response and completes it.
* `server.listen()` starts listening for incoming connections.

# 🗁 The HTTP Request Object

The request object represents an incoming HTTP request.

It contains information about what the client requested.

Common properties include:

| Property | Description |
| --- | --- |
| `request.method` | HTTP method |
| `request.url` | Request target |
| `request.headers` | Request headers |
| `request.httpVersion` | HTTP protocol version |
| `request.socket` | Underlying network socket |
| `request.complete` | Whether the request was fully received |

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  console.log("Method:", request.method);
  console.log("URL:", request.url);
  console.log("Headers:", request.headers);

  response.end("Request received");
});

server.listen(3000);
```

Send a request:

```bash
curl http://localhost:3000/users
```

Possible output:

```text
Method: GET
URL: /users
Headers: {
  host: 'localhost:3000',
  'user-agent': 'curl/...',
  accept: '*/*'
}
```

Header names are normalized to lowercase by Node.js.

# 🗁 The HTTP Response Object

The response object provides methods for sending data back to the client.

Common methods include:

| Method | Description |
| --- | --- |
| `writeHead()` | Sets status code and response headers |
| `setHeader()` | Sets an individual response header |
| `getHeader()` | Retrieves a response header |
| `hasHeader()` | Checks whether a header exists |
| `removeHeader()` | Removes a response header |
| `write()` | Writes part of the response body |
| `end()` | Completes the response |
| `writeContinue()` | Sends an HTTP 100 Continue response |
| `writeEarlyHints()` | Sends HTTP 103 Early Hints |

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.statusCode = 200;

  response.setHeader(
    "Content-Type",
    "text/plain"
  );

  response.end("Welcome to the server");
});

server.listen(3000);
```

You can also use `writeHead()`:

```javascript
response.writeHead(200, {
  "Content-Type": "application/json",
});

response.end(
  JSON.stringify({
    message: "Success",
  })
);
```

# 🗁 Understanding HTTP Methods

HTTP methods describe the operation a client wants to perform on a resource.

Common methods include:

| Method | Purpose |
| --- | --- |
| `GET` | Retrieve a resource |
| `POST` | Submit data or create a resource |
| `PUT` | Replace a resource |
| `PATCH` | Partially update a resource |
| `DELETE` | Remove a resource |
| `HEAD` | Retrieve headers without the response body |
| `OPTIONS` | Discover communication options |

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  if (request.method === "GET") {
    response.end("GET request");
    return;
  }

  if (request.method === "POST") {
    response.end("POST request");
    return;
  }

  response.writeHead(405, {
    "Content-Type": "text/plain",
  });

  response.end("Method Not Allowed");
});

server.listen(3000);
```

A real API should also check the request path, not just the HTTP method.

# 🗁 Understanding HTTP Status Codes

HTTP status codes indicate the result of a request.

They are divided into five categories.

| Category | Range | Meaning |
| --- | --- | --- |
| Informational | 100–199 | Request processing information |
| Success | 200–299 | Request succeeded |
| Redirection | 300–399 | Further action or redirection |
| Client Error | 400–499 | Problem with the client request |
| Server Error | 500–599 | Server failed to process the request |

Common status codes:

| Code | Name | Description |
| --- | --- | --- |
| `200` | OK | Request succeeded |
| `201` | Created | Resource created |
| `204` | No Content | Successful response without a body |
| `301` | Moved Permanently | Permanent redirection |
| `302` | Found | Temporary redirection |
| `304` | Not Modified | Cached representation remains valid |
| `400` | Bad Request | Invalid request |
| `401` | Unauthorized | Authentication required or failed |
| `403` | Forbidden | Access denied |
| `404` | Not Found | Resource does not exist |
| `405` | Method Not Allowed | Unsupported method for the resource |
| `409` | Conflict | Request conflicts with resource state |
| `422` | Unprocessable Content | Request content cannot be processed |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected server failure |
| `502` | Bad Gateway | Invalid upstream response |
| `503` | Service Unavailable | Service temporarily unavailable |
| `504` | Gateway Timeout | Upstream response timed out |

Example:

```javascript
response.writeHead(404, {
  "Content-Type": "application/json",
});

response.end(
  JSON.stringify({
    error: "Resource not found",
  })
);
```

Choose status codes according to the actual result of the operation.

# 🗁 Handling Request URLs

The `request.url` property contains the request target, usually including the pathname and query string.

Use the `URL` constructor to parse it.

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const url = new URL(
    request.url,
    "http://localhost:3000"
  );

  console.log("Path:", url.pathname);

  console.log(
    "Search:",
    url.searchParams.get("search")
  );

  response.end("URL processed");
});

server.listen(3000);
```

Request:

```bash
curl "http://localhost:3000/products?search=laptop"
```

Output:

```text
Path: /products
Search: laptop
```

For an HTTP server, a fixed base URL is useful because the request target is generally a relative URL. Do not treat an incoming `Host` header as trusted configuration.

# 🗁 Handling Query Parameters

Query parameters are commonly used for search, filtering, sorting, and pagination.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const url = new URL(
    request.url,
    "http://localhost:3000"
  );

  const page = url.searchParams.get("page") ?? "1";
  const limit = url.searchParams.get("limit") ?? "10";

  response.writeHead(200, {
    "Content-Type": "application/json",
  });

  response.end(
    JSON.stringify({
      page: Number(page),
      limit: Number(limit),
    })
  );
});

server.listen(3000);
```

Request:

```bash
curl "http://localhost:3000/products?page=2&limit=20"
```

Response:

```json
{
  "page": 2,
  "limit": 20
}
```

In production, validate and constrain numeric parameters. For example, ensure pagination values are positive integers and impose a reasonable maximum limit.

# 🗁 Handling Request Headers

HTTP headers carry additional information about requests and responses.

Examples include:

* `Content-Type`
* `Accept`
* `Authorization`
* `User-Agent`
* `Host`
* `Content-Length`
* `Cookie`

Read request headers:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const contentType = request.headers["content-type"];

  const userAgent = request.headers["user-agent"];

  console.log("Content-Type:", contentType);
  console.log("User-Agent:", userAgent);

  response.end("Headers received");
});

server.listen(3000);
```

Set response headers:

```javascript
response.setHeader(
  "Content-Type",
  "application/json"
);

response.setHeader(
  "Cache-Control",
  "no-store"
);
```

Headers must be set before the response headers are sent.

# 🗁 Handling JSON Responses

Backend applications frequently return JSON data.

Use `JSON.stringify()` to serialize JavaScript objects.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const user = {
    id: 1,
    name: "John",
    role: "developer",
  };

  response.writeHead(200, {
    "Content-Type": "application/json",
  });

  response.end(JSON.stringify(user));
});

server.listen(3000);
```

Response:

```json
{
  "id": 1,
  "name": "John",
  "role": "developer"
}
```

The `Content-Type` header tells the client that the response body contains JSON.

# 🗁 Reading Request Bodies

HTTP request bodies are streams.

For methods such as `POST`, `PUT`, and `PATCH`, clients commonly send JSON or form data in the request body.

The server must read the incoming stream before processing the complete body.

Example:

```javascript
import http from "node:http";

const server = http.createServer(async (request, response) => {
  if (request.method !== "POST") {
    response.writeHead(405);
    response.end("Method Not Allowed");
    return;
  }

  try {
    const chunks = [];

    for await (const chunk of request) {
      chunks.push(chunk);
    }

    const body = Buffer.concat(chunks).toString("utf8");

    const data = JSON.parse(body);

    response.writeHead(200, {
      "Content-Type": "application/json",
    });

    response.end(
      JSON.stringify({
        message: "Data received",
        data,
      })
    );
  } catch {
    response.writeHead(400, {
      "Content-Type": "application/json",
    });

    response.end(
      JSON.stringify({
        error: "Invalid JSON request body",
      })
    );
  }
});

server.listen(3000);
```

Test:

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

Response:

```json
{
  "message": "Data received",
  "data": {
    "name": "John",
    "email": "john@example.com"
  }
}
```

**Important considerations:**

* Request bodies can be large.
* Never assume the body is valid JSON.
* Validate the parsed data before using it.
* Apply a maximum body size.
* Handle malformed or incomplete requests.
* Consider request timeouts and client disconnections.

A production server should enforce a body-size limit rather than collecting unlimited chunks in memory.

# 🗁 Implementing a Request Body Size Limit

The following example limits the body size while reading the request.

```javascript
async function readRequestBody(request, maxSize = 1_000_000) {
  const chunks = [];
  let totalSize = 0;

  for await (const chunk of request) {
    totalSize += chunk.length;

    if (totalSize > maxSize) {
      const error = new Error("Request body too large");

      error.statusCode = 413;

      throw error;
    }

    chunks.push(chunk);
  }

  return Buffer.concat(chunks).toString("utf8");
}
```

Usage:

```javascript
import http from "node:http";

const server = http.createServer(async (request, response) => {
  try {
    const body = await readRequestBody(request);

    const data = JSON.parse(body);

    response.writeHead(200, {
      "Content-Type": "application/json",
    });

    response.end(JSON.stringify(data));
  } catch (error) {
    const statusCode = error.statusCode ?? 400;

    response.writeHead(statusCode, {
      "Content-Type": "application/json",
    });

    response.end(
      JSON.stringify({
        error:
          statusCode === 413
            ? "Request body too large"
            : "Invalid request",
      })
    );
  }
});

server.listen(3000);
```

In a complete implementation, also consider whether the connection should be closed or the remaining request body drained after a size limit is exceeded. Avoid logging raw request bodies containing credentials or personal information.

# 🗁 Sending Multiple Response Chunks

The `response.write()` method sends part of a response body.

The `response.end()` method completes the response.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.writeHead(200, {
    "Content-Type": "text/plain",
  });

  response.write("Hello ");
  response.write("from ");
  response.write("Node.js");

  response.end("!");
});

server.listen(3000);
```

Response:

```text
Hello from Node.js!
```

This is useful for streaming large responses instead of building the entire response in memory.

# 🗁 Handling Different Routes

The built-in HTTP module does not provide an advanced routing system like Express.

You can implement basic routing using the URL pathname and HTTP method.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  const url = new URL(
    request.url,
    "http://localhost:3000"
  );

  const { pathname } = url;

  if (request.method === "GET" && pathname === "/") {
    response.end("Home Page");
    return;
  }

  if (request.method === "GET" && pathname === "/users") {
    response.end("Users Page");
    return;
  }

  if (request.method === "GET" && pathname === "/products") {
    response.end("Products Page");
    return;
  }

  response.writeHead(404, {
    "Content-Type": "text/plain",
  });

  response.end("Route Not Found");
});

server.listen(3000);
```

Test:

```bash
curl http://localhost:3000/
curl http://localhost:3000/users
curl http://localhost:3000/products
```

For larger applications, a dedicated routing framework or router abstraction makes route organization easier.

# 🗁 Creating a Simple REST API

You can build a basic REST API using only Node.js HTTP functionality.

Example:

```javascript
import http from "node:http";

const users = [
  {
    id: 1,
    name: "John",
  },
  {
    id: 2,
    name: "David",
  },
];

const server = http.createServer((request, response) => {
  const url = new URL(
    request.url,
    "http://localhost:3000"
  );

  response.setHeader(
    "Content-Type",
    "application/json"
  );

  if (request.method === "GET" && url.pathname === "/users") {
    response.writeHead(200);
    response.end(JSON.stringify(users));
    return;
  }

  if (request.method === "GET" && url.pathname === "/health") {
    response.writeHead(200);
    response.end(
      JSON.stringify({
        status: "ok",
      })
    );
    return;
  }

  response.writeHead(404);

  response.end(
    JSON.stringify({
      error: "Not Found",
    })
  );
});

server.listen(3000, () => {
  console.log("API running on port 3000");
});
```

This example demonstrates basic routing and JSON responses.

A production REST API also needs request validation, structured error handling, authentication, authorization, logging, and appropriate resource management.

# 🗁 Creating an HTTP Client Request

Node.js can also send HTTP requests to external servers.

The `http.request()` method creates an outgoing HTTP request.

Example:

```javascript
import http from "node:http";

const request = http.request(
  {
    hostname: "example.com",
    port: 80,
    path: "/",
    method: "GET",
  },
  (response) => {
    console.log("Status:", response.statusCode);

    response.setEncoding("utf8");

    response.on("data", (chunk) => {
      console.log(chunk);
    });
  }
);

request.on("error", (error) => {
  console.error("Request error:", error.message);
});

request.end();
```

The request callback receives the incoming response from the remote server.

The request must be completed using `request.end()`, even when no request body is sent.

# 🗁 Using HTTP GET

The `http.get()` method is a convenient helper for sending GET requests.

It automatically calls `request.end()`.

Example:

```javascript
import http from "node:http";

http.get("http://example.com", (response) => {
  console.log("Status:", response.statusCode);

  response.setEncoding("utf8");

  response.on("data", (chunk) => {
    console.log(chunk);
  });
}).on("error", (error) => {
  console.error(error.message);
});
```

Use `http.get()` when you need a simple HTTP GET request.

# 🗁 Sending POST Requests

Use `http.request()` when you need to send a request body.

Example:

```javascript
import http from "node:http";

const data = JSON.stringify({
  name: "John",
  email: "john@example.com",
});

const request = http.request(
  {
    hostname: "localhost",
    port: 3000,
    path: "/users",
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Content-Length": Buffer.byteLength(data),
    },
  },
  (response) => {
    console.log("Status:", response.statusCode);

    response.setEncoding("utf8");

    response.on("data", (chunk) => {
      console.log(chunk);
    });
  }
);

request.on("error", (error) => {
  console.error(error.message);
});

request.write(data);

request.end();
```

`Buffer.byteLength()` calculates the byte length of the serialized body, which is more reliable than using JavaScript string length for HTTP content length.

# 🗁 Understanding HTTPS

The `node:http` module handles HTTP connections.

For HTTPS connections, Node.js provides the built-in `node:https` module.

Example:

```javascript
import https from "node:https";

https.get("https://example.com", (response) => {
  console.log("Status:", response.statusCode);

  response.setEncoding("utf8");

  response.on("data", (chunk) => {
    console.log(chunk);
  });
}).on("error", (error) => {
  console.error(error.message);
});
```

The HTTPS module adds TLS encryption and certificate verification to HTTP communication.

Use HTTPS for communication involving sensitive data, authentication, or production services.

# 🗁 Understanding HTTP Headers and Content Types

The `Content-Type` header describes the media type of the request or response body.

Common content types:

| Content-Type | Purpose |
| --- | --- |
| `application/json` | JSON data |
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `application/xml` | XML data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Multipart form submissions |
| `application/octet-stream` | Binary data |

Example:

```javascript
response.setHeader(
  "Content-Type",
  "application/json; charset=utf-8"
);
```

The `Accept` header is different: it describes which response media types the client can accept.

Do not confuse the request's `Content-Type` with the client's `Accept` header.

# 🗁 HTTP Keep-Alive

HTTP Keep-Alive allows connections to be reused for multiple HTTP requests.

Connection reuse reduces the overhead of repeatedly establishing TCP connections.

Node.js supports persistent HTTP connections and provides connection-management options.

For an outgoing HTTP client, `http.Agent` manages connection reuse.

Example:

```javascript
import http from "node:http";

const agent = new http.Agent({
  keepAlive: true,
  maxSockets: 10,
});

http.get(
  "http://example.com",
  { agent },
  (response) => {
    response.resume();
  }
);
```

The agent manages reusable sockets for outgoing requests.

For modern Node.js HTTP clients, the global `fetch()` API is also available and uses connection pooling internally.

# 🗁 HTTP Agent

An HTTP Agent manages connection persistence and reuse for outgoing HTTP requests.

Important options include:

| Option | Description |
| --- | --- |
| `keepAlive` | Enables connection reuse |
| `maxSockets` | Maximum active sockets per origin |
| `maxTotalSockets` | Maximum sockets across all origins |
| `maxFreeSockets` | Maximum idle sockets per origin |
| `timeout` | Socket timeout configuration |

Example:

```javascript
import http from "node:http";

const agent = new http.Agent({
  keepAlive: true,
  maxSockets: 20,
  maxFreeSockets: 5,
});
```

An Agent can improve performance when an application sends many requests to the same destination.

# 🗁 HTTP Server Events

An HTTP server is an EventEmitter.

It emits events that can be used to monitor server activity.

Common events include:

| Event | Description |
| --- | --- |
| `request` | A request is received |
| `connection` | A new connection is established |
| `close` | The server closes |
| `checkContinue` | Client sends `Expect: 100-continue` |
| `clientError` | An error occurs while parsing client input |
| `upgrade` | Client requests a protocol upgrade |

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.end("Hello");
});

server.on("connection", (socket) => {
  console.log("New connection");
});

server.on("close", () => {
  console.log("Server closed");
});

server.listen(3000);
```

These events are useful for diagnostics, connection management, and specialized HTTP handling.

# 🗁 Handling Server Errors

HTTP servers and client requests can encounter errors.

Use error listeners and appropriate response handling.

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  try {
    response.writeHead(200, {
      "Content-Type": "text/plain",
    });

    response.end("Success");
  } catch (error) {
    console.error(error);

    if (!response.headersSent) {
      response.writeHead(500, {
        "Content-Type": "text/plain",
      });

      response.end("Internal Server Error");
    } else {
      response.destroy(error);
    }
  }
});

server.on("clientError", (error, socket) => {
  console.error("Client error:", error.message);

  if (socket.writable) {
    socket.end(
      "HTTP/1.1 400 Bad Request\r\n\r\n"
    );
  } else {
    socket.destroy();
  }
});

server.listen(3000);
```

An error occurring after response headers have been sent cannot be handled by simply sending a new status code. The connection may need to be terminated.

# 🗁 Server Timeouts

Timeouts help prevent requests and connections from remaining open indefinitely.

Node.js HTTP servers expose several timeout-related properties.

| Property | Purpose |
| --- | --- |
| `headersTimeout` | Maximum time allowed to receive complete request headers |
| `requestTimeout` | Maximum time allowed to receive the complete request |
| `timeout` | Socket inactivity timeout |
| `keepAliveTimeout` | Time to wait for additional requests on an idle keep-alive connection |

Example:

```javascript
import http from "node:http";

const server = http.createServer((request, response) => {
  response.end("Server running");
});

server.headersTimeout = 10_000;
server.requestTimeout = 30_000;
server.timeout = 60_000;
server.keepAliveTimeout = 5_000;

server.listen(3000);
```

Timeout configuration should reflect the application's expected traffic, request sizes, and deployment environment.

# 🗁 HTTP Request and Response Lifecycle

A simplified HTTP request lifecycle:

```text
Client
  |
  | Establishes connection
  v
Node.js HTTP Server
  |
  | Receives HTTP request
  v
Request Parsing
  |
  | Creates request and response objects
  v
Application Handler
  |
  | Processes request
  v
Response Headers
  |
  | Sends response body
  v
Response Complete
  |
  v
Client
```

The server may reuse the underlying connection for subsequent requests when connection management permits it.

# 🗁 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
| --- | --- | --- |
| Node.js module | `node:http` | `node:https` |
| Encryption | None by default | TLS encryption |
| Certificate | Not required | Server certificate |
| Security | Data is not protected by TLS | Protects data in transit |
| Default port | 80 | 443 |
| Typical use | Local development and internal testing | Production web communication |

HTTPS is the standard choice for production applications that communicate over untrusted networks.

# 🗁 HTTP vs Fetch API

Node.js provides both the lower-level HTTP module and the higher-level Fetch API.

| Feature | HTTP Module | Fetch API |
| --- | --- | --- |
| Module | `node:http` | Global `fetch()` |
| Abstraction | Lower-level | Higher-level |
| Request handling | Explicit request and response objects | Promise-based |
| Response body | Node.js streams | Web Streams |
| Request body | Writable request stream | Request body options |
| Connection management | Configurable through Agent | Managed internally |
| Common use | HTTP servers and low-level clients | Calling external APIs |

Example using Fetch:

```javascript
const response = await fetch(
  "https://jsonplaceholder.typicode.com/users"
);

const users = await response.json();

console.log(users);
```

Fetch is convenient for ordinary outgoing HTTP requests.

The HTTP module remains important for creating servers and implementing low-level HTTP functionality.

# 🗁 HTTP Security Best Practices

* Prefer HTTPS for production communication.
* Validate incoming request data.
* Set reasonable request body size limits.
* Configure appropriate timeouts.
* Avoid trusting client-supplied headers.
* Avoid exposing internal error details to clients.
* Validate HTTP methods and request paths.
* Use authentication and authorization where required.
* Avoid logging passwords, access tokens, and sensitive request bodies.
* Apply rate limiting to sensitive endpoints.
* Configure appropriate CORS policies when browser-based cross-origin access is required.
* Use secure cookie attributes when handling session cookies.
* Validate content types when parsing request bodies.
* Handle malformed requests and unexpected disconnections.
* Avoid allowing arbitrary user input to control outbound request destinations.

# 🗁 Common Mistakes

**Forgetting response.end()**

A response should be completed with `response.end()` unless the connection is intentionally being managed as a stream.

**Not handling request errors**

Outgoing requests should have error handling.

**Treating request.url as a complete absolute URL**

Incoming request targets are usually relative. Parse them using a suitable base URL.

**Ignoring request bodies**

POST, PUT, and PATCH requests may contain data that must be consumed.

**Assuming request bodies are JSON**

Check the content type and validate the body before parsing it.

**Using string length for Content-Length**

Use `Buffer.byteLength()` to calculate the number of bytes.

**Ignoring status codes**

Return appropriate status codes for successful requests and failures.

**Sending headers after the response starts**

Headers must be configured before they are sent.

**Collecting Unlimited Request Bodies**

Always apply sensible size limits to prevent excessive memory consumption.

**Using HTTP for Sensitive Production Traffic**

Use HTTPS to protect data in transit.

# 🗁 Practical Exercises

* Create a basic HTTP server.
* Return a plain-text response.
* Return a JSON response.
* Inspect incoming request methods and headers.
* Handle GET, POST, PUT, PATCH, and DELETE methods.
* Implement basic route matching.
* Parse URL pathnames and query parameters.
* Read a JSON request body.
* Implement request body size limits.
* Return appropriate HTTP status codes.
* Set custom response headers.
* Stream a response using `response.write()`.
* Create a basic REST API with in-memory data.
* Send an outgoing GET request using `http.get()`.
* Send a POST request using `http.request()`.
* Make an HTTPS request using `node:https`.
* Configure an HTTP Agent.
* Configure server timeout settings.
* Handle malformed requests and client errors.
* Build a small API with health-check and error endpoints.

# 🗁 Key Takeaways

* The `node:http` module provides built-in HTTP server and client functionality.
* `http.createServer()` creates an HTTP server.
* The request object contains incoming request information.
* The response object controls outgoing HTTP responses.
* HTTP methods describe the requested operation.
* Status codes communicate the result of a request.
* Request and response bodies are streams.
* `http.request()` supports configurable outgoing requests.
* `http.get()` provides a convenient GET request helper.
* The `node:https` module handles HTTPS connections.
* HTTP Agents manage outgoing connection reuse.
* Timeouts, validation, and body-size limits are important for reliable servers.
* The built-in HTTP module provides the foundation for understanding higher-level frameworks such as Express and NestJS.

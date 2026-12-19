# Express.js Request and Response

The request-response cycle is the foundation of HTTP communication in Express.js.

When a client sends an HTTP request to an Express server, Express receives the request, processes it through the application, and sends an HTTP response back to the client.

Express provides two important objects for managing this communication:

* `request` (`req`) — Represents the incoming HTTP request.
* `response` (`res`) — Represents the outgoing HTTP response.

Understanding these objects is essential for building REST APIs, web applications, authentication systems, and backend services.

# 🗁 Understanding the Request-Response Cycle

The request-response cycle describes how a client and server communicate.

```text
       Client
         |
         | HTTP Request
         v
   Express Application
         |
         v
   Request Processing
         |
         v
    Route Handler
         |
         v
   Response Processing
         |
         | HTTP Response
         v
       Client
```

Example:

A client requests:

```http
GET /users
```

The Express application processes the request and returns:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "users": [
    {
      "id": 1,
      "name": "John"
    }
  ]
}
```

The request contains information from the client, while the response contains information sent by the server.

# 🗁 Understanding the Request Object

The Express request object represents the incoming HTTP request.

It is commonly accessed through the first argument of a route handler.

```javascript
app.get("/users", (req, res) => {
  console.log(req);
});
```

The request object provides information about:

* HTTP method.
* Requested URL.
* Route parameters.
* Query parameters.
* Request headers.
* Request body.
* Cookies, when supported middleware is configured.
* Client information.
* Request protocol and hostname.

Example:

```javascript
app.get("/users", (req, res) => {
  console.log("Method:", req.method);
  console.log("URL:", req.url);
  console.log("Path:", req.path);

  res.send("Request received");
});
```

The request object is especially useful when an API needs to identify what the client is requesting and what data the client has provided.

# 🗁 Understanding the Response Object

The Express response object represents the HTTP response that the server sends to the client.

It is commonly accessed through the second argument of a route handler.

```javascript
app.get("/", (req, res) => {
  res.send("Hello from Express");
});
```

The response object provides methods for:

* Sending text.
* Sending JSON.
* Setting HTTP status codes.
* Setting response headers.
* Sending files.
* Redirecting clients.
* Ending the response.

Example:

```javascript
app.get("/users", (req, res) => {
  res.status(200).json({
    message: "Users retrieved successfully",
  });
});
```

The response object gives the application control over how information is returned to the client.

# 🗁 Understanding Request Parameters

Route parameters are dynamic values included in the URL path.

Example:

```javascript
app.get("/users/:id", (req, res) => {
  res.json({
    userId: req.params.id,
  });
});
```

Request:

```text
GET /users/25
```

Response:

```json
{
  "userId": "25"
}
```

The value is available through:

```javascript
req.params.id
```

Route parameters are strings by default.

Convert them when numeric values are required:

```javascript
const userId = Number(req.params.id);
```

Validate the converted value before using it in database queries or business logic.

# 🗁 Understanding Multiple Route Parameters

An Express route can contain multiple parameters.

Example:

```javascript
app.get("/users/:userId/posts/:postId", (req, res) => {
  res.json({
    userId: req.params.userId,
    postId: req.params.postId,
  });
});
```

Request:

```text
GET /users/10/posts/50
```

Response:

```json
{
  "userId": "10",
  "postId": "50"
}
```

Route parameters are useful for identifying nested resources.

For example:

```text
/users/10/orders
/users/10/orders/25
/products/100/reviews
```

# 🗁 Understanding Query Parameters

Query parameters provide additional information through the URL query string.

Example URL:

```text
http://localhost:3000/products?page=2&limit=10
```

Express exposes query parameters through:

```javascript
req.query
```

Example:

```javascript
app.get("/products", (req, res) => {
  const page = req.query.page;
  const limit = req.query.limit;

  res.json({
    page,
    limit,
  });
});
```

Response:

```json
{
  "page": "2",
  "limit": "10"
}
```

Query parameter values are generally represented as strings, arrays, or objects depending on the query structure and configured parser.

Convert and validate values before using them.

Example:

```javascript
app.get("/products", (req, res) => {
  const page = Number(req.query.page) || 1;
  const limit = Number(req.query.limit) || 10;

  res.json({
    page,
    limit,
  });
});
```

For production APIs, validate that pagination values are positive and enforce a reasonable maximum limit.

# 🗁 Understanding the Request Body

The request body contains data sent by the client.

It is commonly used with POST, PUT, and PATCH requests.

Example JSON request:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

Express provides access to parsed request body data through:

```javascript
req.body
```

To parse JSON request bodies, register the built-in JSON middleware:

```javascript
app.use(express.json());
```

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {
  const user = req.body;

  res.status(201).json({
    message: "User received",
    user,
  });
});

app.listen(3000);
```

Send a request:

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'
```

Response:

```json
{
  "message": "User received",
  "user": {
    "name": "John",
    "email": "john@example.com"
  }
}
```

Important: `req.body` is user-controlled input. Validate its structure and values before using it.

# 🗁 Understanding Request Headers

HTTP headers carry metadata about a request.

Examples include:

```http
Content-Type: application/json
Authorization: Bearer example-token
Accept: application/json
User-Agent: Mozilla/5.0
```

Express provides access to request headers through:

```javascript
req.headers
```

You can retrieve a specific header using:

```javascript
req.get("Content-Type");
```

Example:

```javascript
app.get("/headers", (req, res) => {
  res.json({
    contentType: req.get("Content-Type"),
    userAgent: req.get("User-Agent"),
    accept: req.get("Accept"),
  });
});
```

Header names are case-insensitive.

For example, `Content-Type` and `content-type` refer to the same header.

# 🗁 Understanding the HTTP Method

The request method identifies the operation requested by the client.

Express exposes it through:

```javascript
req.method
```

Example:

```javascript
app.all("/request-info", (req, res) => {
  res.json({
    method: req.method,
    url: req.originalUrl,
  });
});
```

Depending on the request, `req.method` may contain:

```text
GET
POST
PUT
PATCH
DELETE
OPTIONS
HEAD
```

The HTTP method is useful for request logging, diagnostics, and shared request-processing logic.

# 🗁 Understanding the Request URL

Express provides several properties for inspecting the requested URL.

| Property | Purpose |
| --- | --- |
| `req.url` | Current request URL, including the query string; it can change during mounted routing |
| `req.originalUrl` | Original request URL received by the application |
| `req.baseUrl` | URL path on which a router was mounted |
| `req.path` | URL pathname without the query string |
| `req.protocol` | Request protocol, such as `http` or `https` |
| `req.hostname` | Hostname from the Host header or trusted proxy information |

Example:

```javascript
app.get("/products", (req, res) => {
  res.json({
    url: req.url,
    originalUrl: req.originalUrl,
    path: req.path,
    protocol: req.protocol,
    hostname: req.hostname,
  });
});
```

For example, a request to:

```text
http://localhost:3000/products?page=2
```

has a pathname of `/products` and a query string of `?page=2`.

# 🗁 Understanding the Request IP Address

Express exposes the request IP address through:

```javascript
req.ip
```

Example:

```javascript
app.get("/client-info", (req, res) => {
  res.json({
    ip: req.ip,
  });
});
```

When an application operates behind a reverse proxy or load balancer, the original client IP may be communicated through forwarding headers.

Express provides a `trust proxy` setting for configuring how proxy information is interpreted.

Example:

```javascript
app.set("trust proxy", 1);
```

This setting should reflect the actual trusted proxy topology. An incorrect configuration can allow clients to spoof forwarded IP information.

# 🗁 Understanding Request Cookies

Cookies are small pieces of data sent by browsers through the HTTP Cookie header.

A request may contain:

```http
Cookie: sessionId=abc123
```

Express does not automatically parse cookies into a convenient `req.cookies` object.

You can use the `cookie-parser` package:

```bash
npm install cookie-parser
```

Register the middleware:

```javascript
import express from "express";
import cookieParser from "cookie-parser";

const app = express();

app.use(cookieParser());

app.get("/cookies", (req, res) => {
  res.json({
    cookies: req.cookies,
  });
});
```

Signed cookies can also be supported through cookie-parser configuration and its signing secret.

Cookie security settings such as `HttpOnly`, `Secure`, and `SameSite` are configured when sending cookies, not by simply parsing them.

# 🗁 Understanding Response Status Codes

An HTTP status code communicates the result of a request.

Express provides the `res.status()` method for setting the response status.

Example:

```javascript
app.get("/users", (req, res) => {
  res.status(200).json({
    message: "Users retrieved successfully",
  });
});
```

Common status codes:

| Status | Meaning |
| --- | --- |
| `200 OK` | Request completed successfully |
| `201 Created` | A resource was created |
| `202 Accepted` | Request accepted for processing |
| `204 No Content` | Request succeeded without a response body |
| `400 Bad Request` | Invalid client request |
| `401 Unauthorized` | Authentication is required or invalid |
| `403 Forbidden` | Access is not permitted |
| `404 Not Found` | Requested resource does not exist |
| `409 Conflict` | Request conflicts with the current resource state |
| `422 Unprocessable Content` | Request content cannot be processed |
| `429 Too Many Requests` | Request rate limit exceeded |
| `500 Internal Server Error` | Unexpected server-side error |
| `503 Service Unavailable` | Service is temporarily unavailable |

Choose status codes according to the actual outcome of the operation.

# 🗁 Sending Text Responses

The `res.send()` method sends a response to the client.

Example:

```javascript
app.get("/message", (req, res) => {
  res.send("Hello from Express");
});
```

Response:

```text
Hello from Express
```

Express automatically sets an appropriate content type for common response values.

You can also explicitly set a content type:

```javascript
app.get("/plain-text", (req, res) => {
  res.type("text/plain");

  res.send("This is plain text");
});
```

# 🗁 Sending JSON Responses

The `res.json()` method sends a JSON response.

Example:

```javascript
app.get("/user", (req, res) => {
  res.json({
    id: 1,
    name: "John",
    email: "john@example.com",
  });
});
```

Response:

```json
{
  "id": 1,
  "name": "John",
  "email": "john@example.com"
}
```

JSON responses are commonly used in REST APIs.

You can combine JSON responses with status codes:

```javascript
app.post("/users", (req, res) => {
  res.status(201).json({
    message: "User created successfully",
  });
});
```

# 🗁 Setting Response Headers

Response headers provide metadata about the server response.

Use `res.set()` or `res.setHeader()` to set headers.

Example:

```javascript
app.get("/custom-header", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  res.json({
    message: "Custom header added",
  });
});
```

You can also set multiple headers:

```javascript
app.get("/headers", (req, res) => {
  res.set({
    "X-App-Name": "Hands-on-Notes",
    "X-API-Version": "1.0",
  });

  res.send("Headers configured");
});
```

Headers should be set before the response is committed.

# 🗁 Understanding Response Redirects

The `res.redirect()` method sends a redirect response to the client.

Example:

```javascript
app.get("/old-page", (req, res) => {
  res.redirect("/new-page");
});

app.get("/new-page", (req, res) => {
  res.send("Welcome to the new page");
});
```

Express uses a redirect status code, typically `302`, when no status is explicitly specified.

You can specify a different redirect status:

```javascript
app.get("/permanent-redirect", (req, res) => {
  res.redirect(301, "/new-page");
});
```

Common redirect status codes:

| Status | Meaning |
| --- | --- |
| `301` | Moved Permanently |
| `302` | Found; commonly used for temporary redirects |
| `303` | See Other |
| `307` | Temporary Redirect, preserving the request method |
| `308` | Permanent Redirect, preserving the request method |

Avoid redirecting to arbitrary user-supplied URLs without validating the destination.

# 🗁 Understanding Response Ending

The `res.end()` method ends the response without sending additional content unless a body is provided.

Example:

```javascript
app.delete("/users/:id", (req, res) => {
  res.status(204).end();
});
```

A `204 No Content` response indicates that the operation succeeded and no response body is being returned.

Once the response has ended, it cannot be used to send another response.

# 🗁 Understanding Response Lifecycle

An HTTP response moves through several stages:

```text
Request Received
       |
       v
Request Processing
       |
       v
Response Headers Prepared
       |
       v
Response Headers Sent
       |
       v
Response Body Sent
       |
       v
Response Finished
```

Express provides several response properties for inspecting this lifecycle.

| Property | Meaning |
| --- | --- |
| `res.headersSent` | Indicates whether response headers have been sent |
| `res.writableEnded` | Indicates whether `res.end()` has been called |
| `res.statusCode` | Current response status code |

Example:

```javascript
app.get("/response-info", (req, res) => {
  res.json({
    headersSent: res.headersSent,
    statusCode: res.statusCode,
  });
});
```

Before calling `res.json()`, headers may not have been sent yet.

# 🗁 Understanding the Difference Between Request and Response

The request and response objects serve different purposes.

| Feature | Request (`req`) | Response (`res`) |
| --- | --- | --- |
| Direction | Client to server | Server to client |
| Purpose | Read incoming information | Send outgoing information |
| HTTP method | `req.method` | Not applicable |
| URL | `req.originalUrl` | Not applicable |
| Route parameters | `req.params` | Not applicable |
| Query parameters | `req.query` | Not applicable |
| Request body | `req.body` | Not applicable |
| Request headers | `req.headers` | Not applicable |
| Response status | Not applicable | `res.status()` |
| Response headers | Not applicable | `res.set()` |
| Send text | Not applicable | `res.send()` |
| Send JSON | Not applicable | `res.json()` |
| End response | Not applicable | `res.end()` |

The request object provides data for processing.

The response object controls what the client receives.

# 🗁 Building a Request-Response Example

The following example demonstrates how request information can be used to generate a response.

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.get("/users/:id", (req, res) => {
  const userId = Number(req.params.id);

  if (!Number.isInteger(userId) || userId <= 0) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  res.status(200).json({
    message: "User retrieved successfully",
    user: {
      id: userId,
      name: "John",
    },
  });
});

app.post("/users", (req, res) => {
  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    typeof email !== "string" ||
    !name.trim() ||
    !email.trim()
  ) {
    return res.status(400).json({
      message: "Name and email are required",
    });
  }

  res.status(201).json({
    message: "User created successfully",
    user: {
      id: Date.now(),
      name,
      email,
    },
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

This example demonstrates:

* Reading route parameters.
* Reading JSON request bodies.
* Validating basic input.
* Returning appropriate HTTP status codes.
* Sending JSON responses.
* Handling invalid requests.

For a real application, validation should be implemented using a dedicated validation strategy, and data should be stored persistently.

# 🗁 Common Request-Response Mistakes

**Forgetting JSON middleware**

Without `express.json()`, JSON request bodies are not automatically parsed.

**Sending multiple responses**

A request should not receive multiple completed responses.

Incorrect:

```javascript
app.get("/example", (req, res) => {
  res.send("First response");

  res.send("Second response");
});
```

Correct:

```javascript
app.get("/example", (req, res) => {
  return res.send("Response sent once");
});
```

**Forgetting to return after sending an error response**

Incorrect:

```javascript
app.get("/users/:id", (req, res) => {
  if (!req.params.id) {
    res.status(400).json({
      message: "User ID required",
    });
  }

  res.json({
    id: req.params.id,
  });
});
```

Correct:

```javascript
app.get("/users/:id", (req, res) => {
  if (!req.params.id) {
    return res.status(400).json({
      message: "User ID required",
    });
  }

  return res.json({
    id: req.params.id,
  });
});
```

**Assuming request data is trustworthy**

Route parameters, query parameters, headers, and request bodies are client-controlled.

Validate and normalize input before using it.

**Using the wrong status code**

Use status codes that accurately describe the outcome.

**Exposing sensitive information**

Do not return passwords, private tokens, internal database details, or stack traces in public API responses.

# 🗁 Best Practices

* Use `req` and `res` consistently for request and response objects.
* Validate route parameters, query parameters, headers, and request bodies.
* Use `express.json()` for JSON request parsing.
* Use appropriate HTTP status codes.
* Return consistent JSON response structures for APIs.
* Set response headers before sending the response.
* Send only one completed response per request.
* Use `return` when it helps prevent execution after sending a response.
* Avoid exposing sensitive information.
* Configure trusted proxies correctly when using reverse proxies.
* Use dedicated validation and error-handling strategies.
* Keep request parsing and business logic separated.

# 🗁 Practical Exercises

* Create an endpoint that returns the request method.
* Create an endpoint that returns the requested URL.
* Read a route parameter using `req.params`.
* Read query parameters using `req.query`.
* Parse JSON request bodies using `express.json()`.
* Retrieve request headers using `req.get()`.
* Create an endpoint that returns the client's IP address.
* Return a plain-text response using `res.send()`.
* Return a JSON response using `res.json()`.
* Set a custom HTTP status code.
* Add custom response headers.
* Create a redirect endpoint.
* Return a `204 No Content` response.
* Build a user creation endpoint with basic input validation.
* Build an endpoint that returns a custom error response.
* Test all endpoints using curl or Postman.

# 🗁 Key Takeaways

* Express uses request and response objects to manage HTTP communication.
* `req` represents the incoming request.
* `res` represents the outgoing response.
* `req.params` accesses route parameters.
* `req.query` accesses query parameters.
* `req.body` accesses parsed request body data.
* `req.headers` provides incoming request headers.
* `req.method` identifies the HTTP method.
* `res.status()` sets the response status code.
* `res.send()` sends a response.
* `res.json()` sends JSON data.
* `res.set()` configures response headers.
* `res.redirect()` redirects the client.
* `res.end()` finishes the response.
* Each request should receive only one completed response.
* Validate all client-controlled input before processing it.

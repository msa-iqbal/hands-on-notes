# Express.js Request Object

The **Express Request Object (`req`)** represents the incoming HTTP request received by an Express application.

Whenever a client sends a request to an Express server, Express provides a request object to route handlers and middleware. It contains information about the request, including its HTTP method, URL, route parameters, query parameters, headers, body, and other request metadata.

Understanding the request object is essential for building REST APIs, handling user input, implementing authentication, and processing client requests.

# 🗁 What Is the Request Object?

The request object is commonly accessed through the `req` parameter in an Express route handler or middleware.

```javascript
app.get("/users/:id", (req, res) => {
  console.log(req.method);
  console.log(req.url);
  console.log(req.params);
  console.log(req.query);

  res.json({
    message: "Request received",
  });
});
```

In this example:

* `req` represents the incoming HTTP request.
* `req.method` provides the HTTP method.
* `req.url` provides the request URL.
* `req.params` contains route parameters.
* `req.query` contains query-string parameters.

Express builds on Node.js's native `http.IncomingMessage` object and adds convenient request-related properties and methods.

# 🗁 Request Object Lifecycle

A typical request follows this lifecycle:

```text
Client
  |
  | HTTP Request
  v
Express Server
  |
  v
Middleware
  |
  v
Route Matching
  |
  v
Route Handler
  |
  v
Read Request Data
  |
  v
Process Request
  |
  v
Send Response
```

The request object is passed through the middleware and route-handling pipeline. Each middleware can inspect it, attach additional information, or modify application-specific properties before passing control onward.

# 🗁 Important Request Properties

Express provides several properties for accessing request information.

# 🗁 HTTP Method

The `req.method` property returns the HTTP method used by the client.

```javascript
app.use((req, res, next) => {
  console.log(req.method);

  next();
});
```

Example values:

```text
GET
POST
PUT
PATCH
DELETE
OPTIONS
HEAD
```

The HTTP method describes the intended operation.

# 🗁 Request URL

The `req.url` property contains the URL associated with the current request, including its query string.

```javascript
app.get("/products", (req, res) => {
  console.log(req.url);
});
```

Request:

```text
GET /products?page=2&limit=10
```

Output:

```text
/products?page=2&limit=10
```

The `req.url` value can change as Express processes mounted routers.

# 🗁 Original URL

The `req.originalUrl` property preserves the original request URL received by the Express application, including the query string.

```javascript
app.use("/api", (req, res, next) => {
  console.log(req.originalUrl);

  next();
});
```

Request:

```text
GET /api/users?page=2
```

Output:

```text
/api/users?page=2
```

Unlike `req.url`, `req.originalUrl` remains unchanged when a request passes through mounted routers.

# 🗁 Base URL

The `req.baseUrl` property contains the URL path on which the current router is mounted.

```javascript
const router = express.Router();

router.get("/users", (req, res) => {
  console.log(req.baseUrl);

  res.send("Users route");
});

app.use("/api", router);
```

Request:

```text
GET /api/users
```

Output:

```text
/api
```

This property is especially useful when working with nested routers.

# 🗁 Request Path

The `req.path` property contains the pathname portion of the request URL without the query string.

```javascript
app.get("/products", (req, res) => {
  console.log(req.path);
});
```

Request:

```text
GET /products?page=2
```

Output:

```text
/products
```

# 🗁 Route Parameters

The `req.params` property contains parameters extracted from the matched route path.

```javascript
app.get("/users/:id", (req, res) => {
  console.log(req.params);
  console.log(req.params.id);

  res.json({
    userId: req.params.id,
  });
});
```

Request:

```text
GET /users/42
```

Output:

```javascript
{
  id: "42"
}
```

Route parameters are useful for identifying individual resources.

Multiple parameters are also supported:

```javascript
app.get("/users/:userId/posts/:postId", (req, res) => {
  const { userId, postId } = req.params;

  res.json({
    userId,
    postId,
  });
});
```

Request:

```text
GET /users/42/posts/100
```

# 🗁 Query Parameters

The `req.query` property contains parameters extracted from the query string.

```javascript
app.get("/products", (req, res) => {
  const { page, limit, category } = req.query;

  res.json({
    page,
    limit,
    category,
  });
});
```

Request:

```text
GET /products?page=2&limit=10&category=electronics
```

Output:

```javascript
{
  page: "2",
  limit: "10",
  category: "electronics"
}
```

Query parameter values are generally strings, but their structure can vary depending on the configured query parser.

Convert and validate values before using them in calculations or database queries.

```javascript
const page = Number.parseInt(req.query.page ?? "1", 10);
const limit = Number.parseInt(req.query.limit ?? "10", 10);

if (
  !Number.isInteger(page) ||
  !Number.isInteger(limit) ||
  page < 1 ||
  limit < 1 ||
  limit > 100
) {
  return res.status(400).json({
    message: "Invalid pagination parameters",
  });
}
```

# 🗁 Request Body

The `req.body` property contains data submitted in the HTTP request body.

It is commonly used with `POST`, `PUT`, and `PATCH` requests.

Express does not automatically parse every request body. Register the appropriate body-parsing middleware before routes that need the parsed data.

**JSON request bodies**

```javascript
app.use(express.json());

app.post("/users", (req, res) => {
  console.log(req.body);

  res.status(201).json({
    message: "User received",
    user: req.body,
  });
});
```

Example request body:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

**URL-encoded request bodies**

```javascript
app.use(express.urlencoded({ extended: true }));

app.post("/login", (req, res) => {
  const { email, password } = req.body;

  res.json({
    email,
  });
});
```

URL-encoded data is commonly submitted by traditional HTML forms.

The parsed value depends on the content type and the middleware configured to handle it. For example, multipart form data requires suitable multipart parsing middleware.

# 🗁 Request Headers

The `req.headers` property contains the HTTP request headers sent by the client.

```javascript
app.get("/headers", (req, res) => {
  console.log(req.headers);

  res.json({
    headers: req.headers,
  });
});
```

Example headers:

```text
host: localhost:3000
user-agent: Mozilla/5.0
accept: application/json
content-type: application/json
authorization: Bearer <token>
```

Header names are normalized to lowercase in `req.headers`.

# 🗁 Get a Specific Header

Use `req.get()` to retrieve an individual request header.

```javascript
app.get("/client", (req, res) => {
  const userAgent = req.get("User-Agent");
  const contentType = req.get("Content-Type");

  res.json({
    userAgent,
    contentType,
  });
});
```

Header names are case-insensitive.

# 🗁 Request IP Address

The `req.ip` property provides the IP address of the remote client as observed by Express.

```javascript
app.get("/ip", (req, res) => {
  res.json({
    ip: req.ip,
  });
});
```

When an application runs behind a reverse proxy, the observed address may be the proxy's address.

Configure `trust proxy` appropriately when the application must use forwarded client information.

```javascript
app.set("trust proxy", 1);
```

The correct configuration depends on the actual proxy infrastructure. Do not blindly trust arbitrary forwarded headers from untrusted clients.

# 🗁 Request Protocol

The `req.protocol` property returns the protocol used for the request.

```javascript
app.get("/protocol", (req, res) => {
  res.json({
    protocol: req.protocol,
  });
});
```

Possible values:

```text
http
https
```

When proxy trust is configured, Express may use forwarded protocol information from the trusted proxy.

# 🗁 Secure Connection

The `req.secure` property indicates whether Express considers the request secure.

```javascript
app.get("/secure", (req, res) => {
  res.json({
    secure: req.secure,
  });
});
```

It is equivalent to checking whether `req.protocol` is `"https"`.

# 🗁 Hostname

The `req.hostname` property provides the hostname from the request's Host header or trusted forwarded-host information when proxy trust is enabled.

```javascript
app.get("/hostname", (req, res) => {
  res.json({
    hostname: req.hostname,
  });
});
```

Example:

```text
localhost:3000
```

The hostname value excludes the port number.

# 🗁 Cookies

The `req.cookies` property provides parsed cookies when cookie-parsing middleware is configured.

Express does not include cookie parsing as built-in functionality.

Install the `cookie-parser` package:

```bash
npm install cookie-parser
```

Configure it:

```javascript
import cookieParser from "cookie-parser";

app.use(cookieParser());
```

Access cookies:

```javascript
app.get("/profile", (req, res) => {
  console.log(req.cookies);

  res.json({
    cookies: req.cookies,
  });
});
```

For signed cookies, configure a signing secret:

```javascript
app.use(cookieParser(process.env.COOKIE_SECRET));

app.get("/session", (req, res) => {
  console.log(req.signedCookies);
});
```

Cookie handling and security are covered in the dedicated cookies documentation.

# 🗁 Matched Route Information

The `req.route` property provides information about the route that matched the current request.

```javascript
app.get("/users/:id", (req, res) => {
  console.log(req.route.path);

  res.send("User route");
});
```

Output:

```text
/users/:id
```

This property is available after Express has matched a route. It is not generally available in middleware that runs before route matching.

# 🗁 Content Negotiation

The `req.accepts()` method checks which response content types the client accepts.

```javascript
app.get("/data", (req, res) => {
  if (req.accepts("json")) {
    return res.json({
      message: "JSON response",
    });
  }

  if (req.accepts("html")) {
    return res.send("<h1>HTML response</h1>");
  }

  res.status(406).send("Not Acceptable");
});
```

The method considers the request's `Accept` header.

This is useful when an endpoint supports multiple response formats.

# 🗁 Common Request Properties Reference

| Property or method | Description |
| --- | --- |
| `req.method` | HTTP request method |
| `req.url` | Current request URL |
| `req.originalUrl` | Original request URL |
| `req.baseUrl` | Mounted router path |
| `req.path` | Request pathname |
| `req.params` | Route parameters |
| `req.query` | Query-string parameters |
| `req.body` | Parsed request body |
| `req.headers` | Request headers |
| `req.get()` | Retrieves a request header |
| `req.ip` | Client IP as observed by Express |
| `req.protocol` | Request protocol |
| `req.secure` | Whether the request is secure |
| `req.hostname` | Request hostname |
| `req.cookies` | Parsed cookies when configured |
| `req.signedCookies` | Parsed signed cookies when configured |
| `req.route` | Matched route information |
| `req.accepts()` | Checks accepted response types |

# 🗁 Complete Example

The following example combines several request properties in a single Express application.

```javascript
import express from "express";

const app = express();

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get("/users/:id", (req, res) => {
  const { id } = req.params;
  const { includePosts } = req.query;

  res.json({
    message: "User request received",
    request: {
      method: req.method,
      url: req.originalUrl,
      path: req.path,
      protocol: req.protocol,
      secure: req.secure,
      hostname: req.hostname,
      ip: req.ip,
    },
    parameters: {
      id,
      includePosts,
    },
  });
});

app.post("/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      message: "Name and email are required",
    });
  }

  res.status(201).json({
    message: "User data received",
    user: {
      name,
      email,
    },
  });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

Test the GET endpoint:

```http
GET /users/42?includePosts=true
```

Test the POST endpoint:

```http
POST /users
Content-Type: application/json

{
  "name": "John",
  "email": "john@example.com"
}
```

# 🗁 Important Best Practices

* Validate all incoming request data before processing it.
* Never assume route parameters and query parameters contain valid values.
* Register body-parsing middleware before routes that access `req.body`.
* Use the appropriate parser for the request content type.
* Do not trust client-provided headers or IP addresses without considering your proxy configuration.
* Avoid logging passwords, access tokens, session identifiers, or other sensitive request data.
* Keep request parsing and validation separate from business logic.
* Use dedicated middleware for authentication, authorization, and validation.
* Remember that request properties may be unavailable or undefined depending on the request and middleware configuration.
* Treat all incoming client data as untrusted input.

# 🗁 Key Takeaways

* The Express request object represents an incoming HTTP request.
* `req.params` retrieves route parameters.
* `req.query` retrieves query-string parameters.
* `req.body` retrieves parsed request-body data.
* `req.headers` and `req.get()` provide access to request headers.
* `req.method`, `req.path`, and `req.originalUrl` describe the request.
* Body-parsing and cookie-parsing middleware must be configured when their functionality is needed.
* Request validation is essential before passing data into application logic.

Understanding the request object provides the foundation for handling client input. The next topic focuses on the Express response object and how to construct HTTP responses.

# Express.js Response Object

The **Express Response Object (`res`)** represents the HTTP response that an Express application sends back to the client.

Whenever a client sends a request to an Express server, the server processes that request and uses the response object to return data, status codes, headers, files, or other information.

The response object is commonly accessed through the `res` parameter in route handlers and middleware.

Understanding the response object is essential for building REST APIs, returning structured JSON data, handling errors, setting HTTP headers, and controlling client-server communication.

# 🗁 What Is the Response Object?

The response object provides methods and properties for constructing HTTP responses.

```javascript
app.get("/users", (req, res) => {
  res.send("Welcome to the Users API");
});
```

In this example:

* `res` represents the outgoing HTTP response.
* `res.send()` sends a response body to the client.
* Express automatically handles several response details, including content-type detection for common response values.

Express builds on Node.js's native `http.ServerResponse` object and adds convenient response-related methods.

# 🗁 Response Object Lifecycle

A typical response follows this lifecycle:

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
Route Handler
  |
  v
Process Request
  |
  v
Construct Response
  |
  v
Set Status and Headers
  |
  v
Send Response
  |
  v
Client Receives Response
```

The response object is available throughout the request-processing pipeline.

A route handler or middleware can use it to:

* Set the HTTP status code.
* Set response headers.
* Send text or HTML.
* Return JSON data.
* Redirect the client.
* Send files.
* End the response without a body.

Once the response has been sent, the response lifecycle is complete.

# 🗁 Sending a Basic Response

The `res.send()` method sends an HTTP response to the client.

```javascript
app.get("/", (req, res) => {
  res.send("Hello from Express!");
});
```

It supports several response types, including:

**String response**

```javascript
res.send("Hello World");
```

**HTML response**

```javascript
res.send("<h1>Welcome to Express</h1>");
```

**Object response**

```javascript
res.send({
  message: "Request successful",
});
```

For object and array responses, Express serializes the value as JSON. For JSON APIs, `res.json()` is generally clearer.

# 🗁 Sending JSON Responses

The `res.json()` method sends a JSON response to the client.

```javascript
app.get("/users", (req, res) => {
  res.json({
    id: 1,
    name: "John",
    email: "john@example.com",
  });
});
```

Example response:

```json
{
  "id": 1,
  "name": "John",
  "email": "john@example.com"
}
```

Express automatically serializes the JavaScript object into JSON and sets the appropriate content type.

JSON responses are commonly used when building REST APIs.

# 🗁 Setting HTTP Status Codes

The `res.status()` method sets the HTTP response status code.

```javascript
app.get("/users", (req, res) => {
  res.status(200).json({
    message: "Users retrieved successfully",
  });
});
```

You can chain `res.status()` with other response methods.

Common HTTP status codes include:

| Status | Meaning | Typical usage |
| --- | --- | --- |
| `200` | OK | Successful request |
| `201` | Created | Resource created |
| `202` | Accepted | Request accepted for processing |
| `204` | No Content | Successful response without a body |
| `301` | Moved Permanently | Permanent redirect |
| `302` | Found | Temporary redirect |
| `400` | Bad Request | Invalid request data |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Insufficient permission |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Resource state conflict |
| `422` | Unprocessable Content | Semantically invalid input |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected server failure |
| `503` | Service Unavailable | Service temporarily unavailable |

Choose status codes according to the actual outcome of the request.

# 🗁 Sending a Status Response

The `res.sendStatus()` method sets the status code and sends its standard status message as the response body.

```javascript
app.get("/health", (req, res) => {
  res.sendStatus(200);
});
```

Response:

```text
HTTP/1.1 200 OK

OK
```

Another example:

```javascript
app.get("/missing", (req, res) => {
  res.sendStatus(404);
});
```

This sends a `404 Not Found` response.

Use `res.sendStatus()` when a simple status response is sufficient. Use `res.status().json()` when an API needs a structured response body.

# 🗁 Setting Response Headers

The `res.set()` method sets HTTP response headers.

```javascript
app.get("/headers", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  res.json({
    message: "Custom header added",
  });
});
```

You can also set multiple headers:

```javascript
res.set({
  "X-App-Name": "Hands-on-Notes",
  "Cache-Control": "no-store",
});
```

Response headers provide metadata about the response, including content type, caching instructions, and security policies.

# 🗁 Setting Content Type

The `res.type()` method sets the response `Content-Type` header.

```javascript
app.get("/document", (req, res) => {
  res.type("html");

  res.send("<h1>HTML Document</h1>");
});
```

Other examples:

```javascript
res.type("json");
res.type("text");
res.type("css");
res.type("javascript");
```

You can also provide a complete MIME type:

```javascript
res.type("application/pdf");
```

Express resolves common extensions into their corresponding MIME types.

# 🗁 Redirecting the Client

The `res.redirect()` method sends a redirect response to the client.

```javascript
app.get("/old-page", (req, res) => {
  res.redirect("/new-page");
});
```

You can specify a redirect status code:

```javascript
res.redirect(301, "/new-page");
```

Common redirect status codes:

| Status | Meaning |
| --- | --- |
| `301` | Permanent redirect |
| `302` | Temporary redirect |
| `303` | Redirect using GET for the follow-up request |
| `307` | Temporary redirect preserving the HTTP method |
| `308` | Permanent redirect preserving the HTTP method |

External redirects are also supported:

```javascript
app.get("/google", (req, res) => {
  res.redirect("https://www.google.com");
});
```

Avoid redirecting to arbitrary URLs supplied by clients without validating them. Unvalidated redirects can introduce phishing and other security problems.

# 🗁 Setting a Response Location

The `res.location()` method sets the `Location` response header.

```javascript
app.post("/users", (req, res) => {
  res.location("/users/42");

  res.status(201).json({
    id: 42,
    message: "User created",
  });
});
```

The `Location` header identifies a resource location or redirect target, depending on the response status and context.

# 🗁 Ending the Response

The `res.end()` method ends the response without necessarily sending a response body.

```javascript
app.get("/empty", (req, res) => {
  res.status(204).end();
});
```

This is useful when the request succeeds but no response content is required.

A `204 No Content` response must not include a response body.

# 🗁 Downloading Files

The `res.download()` method sends a file as an attachment, generally prompting the browser to download it.

```javascript
app.get("/download", (req, res) => {
  res.download("./files/report.pdf");
});
```

You can specify a filename for the downloaded file:

```javascript
app.get("/report", (req, res) => {
  res.download(
    "./files/annual-report.pdf",
    "report.pdf"
  );
});
```

For dynamically generated or user-specific files, validate file access and use controlled server-side paths.

# 🗁 Sending Files

The `res.sendFile()` method sends a file to the client.

```javascript
app.get("/document", (req, res) => {
  res.sendFile(
    "/absolute/path/to/document.pdf"
  );
});
```

You can also use the `root` option to resolve a relative path within a controlled directory:

```javascript
app.get("/manual", (req, res) => {
  res.sendFile("manual.pdf", {
    root: "./public/documents",
  });
});
```

Unlike `res.download()`, `res.sendFile()` generally displays supported file types in the browser instead of forcing a download.

# 🗁 Working with Cookies

Express provides `res.cookie()` and `res.clearCookie()` for managing response cookies.

```javascript
app.get("/set-cookie", (req, res) => {
  res.cookie("theme", "dark", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
  });

  res.send("Cookie set");
});
```

Clear a cookie:

```javascript
app.get("/clear-cookie", (req, res) => {
  res.clearCookie("theme");

  res.send("Cookie cleared");
});
```

These methods are built into Express. Unlike `req.cookies`, they do not require `cookie-parser`.

Cookie options should be selected according to the application's security and deployment requirements. For example, `secure: true` requires HTTPS for the cookie to be sent by browsers.

Cookie behavior is covered in detail in the dedicated cookies documentation.

# 🗁 Reading Response Headers

The `res.get()` method retrieves a response header that has been set.

```javascript
app.get("/response-header", (req, res) => {
  res.set("X-App-Name", "Hands-on-Notes");

  const appName = res.get("X-App-Name");

  res.json({
    appName,
  });
});
```

Header names are case-insensitive.

This method is useful when inspecting response configuration before the response is sent.

# 🗁 Response Method Reference

| Method | Description |
| --- | --- |
| `res.send()` | Sends a response body |
| `res.json()` | Sends a JSON response |
| `res.status()` | Sets the HTTP status code |
| `res.sendStatus()` | Sets status and sends its standard message |
| `res.set()` | Sets response headers |
| `res.get()` | Reads a response header |
| `res.type()` | Sets the response content type |
| `res.location()` | Sets the Location header |
| `res.redirect()` | Redirects the client |
| `res.end()` | Ends the response |
| `res.cookie()` | Sets a response cookie |
| `res.clearCookie()` | Clears a response cookie |
| `res.download()` | Sends a file as an attachment |
| `res.sendFile()` | Sends a file to the client |

# 🗁 Complete Example

The following example demonstrates common response operations in an Express application.

```javascript
import express from "express";

const app = express();

app.use(express.json());

const users = [
  {
    id: 1,
    name: "John",
    email: "john@example.com",
  },
  {
    id: 2,
    name: "Jane",
    email: "jane@example.com",
  },
];

app.get("/", (req, res) => {
  res.send("Welcome to the Users API");
});

app.get("/users", (req, res) => {
  res.status(200).json({
    success: true,
    data: users,
  });
});

app.get("/users/:id", (req, res) => {
  const user = users.find(
    (user) => user.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      success: false,
      message: "User not found",
    });
  }

  res.status(200).json({
    success: true,
    data: user,
  });
});

app.post("/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      success: false,
      message: "Name and email are required",
    });
  }

  const user = {
    id: users.length + 1,
    name,
    email,
  };

  users.push(user);

  res
    .status(201)
    .location(`/users/${user.id}`)
    .json({
      success: true,
      message: "User created successfully",
      data: user,
    });
});

app.get("/redirect", (req, res) => {
  res.redirect("/users");
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy",
  });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

This example demonstrates:

* Sending plain text with `res.send()`.
* Returning structured JSON with `res.json()`.
* Setting status codes with `res.status()`.
* Returning an error response with `404`.
* Creating a resource with `201`.
* Setting a resource location with `res.location()`.
* Redirecting with `res.redirect()`.

# 🗁 The Exactly-Once Response Principle

An important rule in Express is that each request should normally receive exactly one final response.

Once a response has been sent, you should not attempt to send another response for the same request.

**Incorrect example**

```javascript
app.get("/users", (req, res) => {
  res.send("First response");

  res.send("Second response");
});
```

This attempts to send two responses. The second attempt causes an error because the response has already been sent.

**Correct example**

```javascript
app.get("/users", (req, res) => {
  if (true) {
    return res.send("User found");
  }

  res.send("User not found");
});
```

Using `return` prevents the handler from continuing after sending the response.

**Avoid calling `next()` after sending a response.**

```javascript
app.get("/users", (req, res, next) => {
  res.json({
    message: "Response sent",
  });

  next();
});
```

Calling `next()` after sending a response can cause downstream middleware to execute after the response has already been completed.

If an error occurs after headers have been sent, error-handling middleware should account for `res.headersSent` rather than trying to send another response.

# 🗁 Common Mistakes

* Sending multiple responses for one request.
* Forgetting to return after sending an early error response.
* Using `res.send()` when a structured JSON API response is more appropriate.
* Returning an incorrect HTTP status code.
* Attempting to send a response body with a `204` status.
* Calling `next()` after completing a response.
* Setting headers after the response has already been sent.
* Redirecting to untrusted user-provided URLs.
* Exposing sensitive internal information in response bodies.
* Sending files using uncontrolled paths.

# 🗁 Best Practices

* Use `res.json()` for JSON API responses.
* Use meaningful HTTP status codes.
* Keep response structures consistent across API endpoints.
* Avoid exposing stack traces, database errors, or secrets to clients.
* Set appropriate headers for caching and security.
* Return immediately after sending an early response.
* Ensure each request has one clear response path.
* Use centralized error-handling middleware for application errors.
* Use `res.download()` and `res.sendFile()` carefully with controlled file paths.
* Keep HTTP response construction separate from business logic when building larger applications.

# 🗁 Key Takeaways

* The Express response object represents the outgoing HTTP response.
* `res.send()` sends text, HTML, or other supported response values.
* `res.json()` sends structured JSON data.
* `res.status()` sets the HTTP status code.
* `res.set()` configures response headers.
* `res.redirect()` redirects clients to another URL.
* `res.sendFile()` and `res.download()` deliver files.
* `res.cookie()` and `res.clearCookie()` manage response cookies.
* Each request should normally receive exactly one final response.
* Once the response is sent, avoid attempting to modify or send it again.

The response object controls how your Express application communicates results to clients. The next topic explores HTTP request and response headers in greater detail.

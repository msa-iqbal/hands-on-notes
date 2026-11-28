# Express.js Error Handling

Error handling is an essential part of building reliable Express.js applications.

Errors can occur during request processing, database operations, authentication, validation, file handling, external API communication, and many other application activities.

A well-designed error-handling system ensures that errors are detected, processed, logged, and returned to clients in a consistent and controlled manner.

Express provides several mechanisms for handling errors, including:

* `try...catch`
* Error-first callbacks
* Promise rejection handling
* `next(err)`
* Error-handling middleware
* Built-in default error handling

# 🗁 What Is Error Handling?

Error handling is the process of detecting and managing unexpected conditions that occur while an application executes.

Consider an API endpoint that retrieves a user:

```javascript
app.get("/users/:id", async (req, res) => {
  const user = await User.findById(req.params.id);

  res.json(user);
});
```

If the database operation fails, the route may encounter an error.

Without appropriate error handling, the application may produce an uncontrolled response or an unhandled rejection, depending on the Express version and execution context.

A better implementation handles the error:

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

The `next(error)` call passes the error to Express error-handling middleware.

# 🗁 Why Error Handling Matters

Proper error handling provides several benefits:

* Prevents unexpected application failures.
* Produces consistent API error responses.
* Improves debugging and troubleshooting.
* Protects sensitive internal information.
* Makes application behavior predictable.
* Improves maintainability.
* Helps developers identify operational problems.
* Separates error-processing logic from business logic.

Error handling is especially important in production applications where unexpected errors must not expose internal implementation details.

# 🗁 Types of Errors in Express Applications

Express applications can encounter several categories of errors.

# 🗁 Client Errors

Client errors occur when a request contains invalid data, violates application rules, or requests a resource that cannot be found.

Examples:

* Invalid request parameters.
* Missing required fields.
* Invalid authentication credentials.
* Insufficient permissions.
* Resource not found.
* Unsupported content type.

Common HTTP status codes:

| Status | Meaning |
| --- | --- |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `409` | Conflict |
| `415` | Unsupported Media Type |
| `422` | Unprocessable Content |

Example:

```javascript
app.get("/users/:id", (req, res) => {
  const id = Number(req.params.id);

  if (!Number.isInteger(id) || id <= 0) {
    return res.status(400).json({
      success: false,
      message: "Invalid user ID",
    });
  }

  res.json({
    userId: id,
  });
});
```

# 🗁 Server Errors

Server errors occur when the application or an external dependency cannot complete a request successfully.

Examples:

* Database connection failures.
* Unexpected programming errors.
* External API failures.
* Filesystem errors.
* Missing application configuration.
* Resource exhaustion.

Common HTTP status codes:

| Status | Meaning |
| --- | --- |
| `500` | Internal Server Error |
| `502` | Bad Gateway |
| `503` | Service Unavailable |
| `504` | Gateway Timeout |

Example:

```javascript
app.get("/reports", async (req, res, next) => {
  try {
    const reports = await getReports();

    res.json(reports);
  } catch (error) {
    next(error);
  }
});
```

Unexpected server errors should be logged internally and represented by safe client-facing responses.

# 🗁 Synchronous Errors

Synchronous errors occur during normal execution of a function.

Express automatically catches exceptions thrown by synchronous route handlers and middleware and forwards them to its error-handling system.

```javascript
app.get("/users", (req, res) => {
  throw new Error("Something went wrong");

  res.send("This will not execute");
});
```

Express catches the exception and passes it to the error-handling middleware.

You can also use `try...catch` when you need to perform additional operations before forwarding an error.

```javascript
app.get("/users", (req, res, next) => {
  try {
    const result = JSON.parse("{ invalid json }");

    res.json(result);
  } catch (error) {
    next(error);
  }
});
```

# 🗁 Asynchronous Errors

Asynchronous errors occur during operations that complete later, such as:

* Database queries.
* HTTP requests.
* File operations.
* Promise-based services.
* Timers.
* Background operations.

Their handling depends on how the asynchronous operation is implemented and which Express version is being used.

# 🗁 Callback Errors

Node.js commonly uses error-first callbacks.

The first callback argument represents an error, if one occurred.

```javascript
import fs from "node:fs";

app.get("/file", (req, res, next) => {
  fs.readFile("data.txt", "utf8", (error, data) => {
    if (error) {
      return next(error);
    }

    res.send(data);
  });
});
```

The callback checks the error and forwards it to Express using `next(error)`.

Without forwarding the error, Express may not know that the asynchronous operation failed.

# 🗁 Promise Errors

Promise-based operations can fail by rejecting their Promise.

Express 5 automatically forwards rejected Promises returned by route handlers and middleware to error-handling middleware.

```javascript
app.get("/users", async (req, res) => {
  const users = await getUsers();

  res.json(users);
});
```

If `getUsers()` rejects, Express 5 forwards the error automatically.

**Express 4**

Express 4 does not automatically forward rejected Promises from ordinary async route handlers.

Use `try...catch`:

```javascript
app.get("/users", async (req, res, next) => {
  try {
    const users = await getUsers();

    res.json(users);
  } catch (error) {
    next(error);
  }
});
```

Or use an async wrapper:

```javascript
const asyncHandler = (handler) => {
  return (req, res, next) => {
    Promise.resolve(handler(req, res, next)).catch(next);
  };
};

app.get(
  "/users",
  asyncHandler(async (req, res) => {
    const users = await getUsers();

    res.json(users);
  })
);
```

The wrapper works by attaching a rejection handler to the Promise returned by the route handler.

# 🗁 Forwarding Errors with next(err)

Express provides the `next()` function to control the middleware execution flow.

Calling `next()` without an argument passes control to the next middleware.

Calling `next(error)` passes control to error-handling middleware.

```javascript
app.get("/users", (req, res, next) => {
  const error = new Error("Unable to retrieve users");

  next(error);
});
```

Express skips ordinary middleware and searches for matching error-handling middleware.

The error is available through the first parameter of the error-handling middleware.

```javascript
app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Something went wrong",
  });
});
```

Error-handling middleware has four parameters:

```javascript
(err, req, res, next)
```

The four-parameter signature distinguishes it from ordinary middleware.

# 🗁 Creating Custom Errors

JavaScript allows developers to create custom error classes by extending the built-in `Error` class.

Custom errors help represent application-specific failure conditions.

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = "error";

    Error.captureStackTrace(this, this.constructor);
  }
}
```

Use the custom error:

```javascript
app.get("/users/:id", (req, res, next) => {
  const userId = Number(req.params.id);

  if (!Number.isInteger(userId) || userId <= 0) {
    return next(
      new AppError("Invalid user ID", 400)
    );
  }

  res.json({
    userId,
  });
});
```

The custom error carries additional information, such as the HTTP status code.

This makes centralized error processing easier.

# 🗁 Handling Resource Not Found Errors

A resource-not-found error occurs when a client requests a route or resource that does not exist.

Express provides a convenient pattern using a middleware registered after all valid routes.

```javascript
app.use((req, res, next) => {
  const error = new Error(
    `Route not found: ${req.originalUrl}`
  );

  error.statusCode = 404;

  next(error);
});
```

For example, a request to:

```text
GET /unknown-route
```

will be forwarded to the error-handling middleware with a `404` status.

The not-found middleware must be registered after the routes it is intended to cover.

# 🗁 Handling Errors in Route Handlers

A route handler can handle expected errors directly or forward them to centralized error middleware.

**Direct response**

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

**Using a custom error**

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      throw new AppError("User not found", 404);
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

The second approach delegates error response construction to centralized middleware.

Both approaches are valid. Centralized handling is especially useful when an application needs consistent error response structures.

# 🗁 Error Handling with Database Operations

Database operations can fail because of:

* Connection errors.
* Invalid queries.
* Constraint violations.
* Missing records.
* Transaction failures.
* Timeouts.

Example:

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);

    if (!user) {
      return next(
        new AppError("User not found", 404)
      );
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

The database-specific error should be interpreted appropriately before being exposed to clients.

For example, a duplicate email constraint violation might become a `409 Conflict` response, while an unexpected connection failure should generally remain an internal server error.

# 🗁 Error Handling with External APIs

Applications often communicate with external services.

External API calls may fail because of:

* Network errors.
* Request timeouts.
* Authentication failures.
* Rate limits.
* Server errors.
* Invalid external responses.

Example:

```javascript
app.get("/weather", async (req, res, next) => {
  try {
    const response = await fetch(
      "https://api.example.com/weather"
    );

    if (!response.ok) {
      throw new AppError(
        "Weather service request failed",
        502
      );
    }

    const data = await response.json();

    res.json(data);
  } catch (error) {
    next(error);
  }
});
```

A production implementation should also configure appropriate timeouts and distinguish between external service failures, network failures, and invalid responses.

# 🗁 Preventing Unhandled Errors

Some asynchronous operations are started without being awaited or returned.

Express cannot automatically handle failures from every detached asynchronous task.

**Problematic example**

```javascript
app.post("/users", async (req, res) => {
  sendNotification(req.body.email);

  res.status(201).json({
    message: "User created",
  });
});
```

If `sendNotification()` returns a rejected Promise and is not awaited or handled, its rejection may become unhandled.

**Handle the Promise explicitly**

```javascript
app.post("/users", async (req, res, next) => {
  try {
    await sendNotification(req.body.email);

    res.status(201).json({
      message: "User created",
    });
  } catch (error) {
    next(error);
  }
});
```

If notification delivery is intentionally independent of the HTTP response, handle its failure separately:

```javascript
app.post("/users", async (req, res) => {
  await createUser(req.body);

  void sendNotification(req.body.email).catch(
    (error) => {
      console.error("Notification failed:", error);
    }
  );

  res.status(201).json({
    message: "User created",
  });
});
```

For reliable background processing, use a job queue or another durable mechanism instead of relying on detached in-process work.

# 🗁 Error Handling Flow

A typical centralized error-handling architecture looks like this:

```text
Incoming Request
       |
       v
Middleware
       |
       v
Route Handler
       |
       v
Business Logic
       |
       v
Operation Successful?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Response  next(error)
           |
           v
    Error Middleware
           |
           v
    Log Error
           |
           v
    Build Safe Response
           |
           v
      Client
```

This architecture separates normal request processing from error processing.

# 🗁 Common Mistakes

* Ignoring errors from asynchronous callbacks.
* Assuming Express 4 automatically handles rejected Promises.
* Forgetting to call `next(error)` when forwarding an error.
* Writing error middleware with only three parameters.
* Registering error middleware before application routes.
* Sending multiple responses for the same request.
* Exposing database errors or stack traces to clients.
* Treating every error as an HTTP `500`.
* Starting asynchronous work without handling its rejection.
* Assuming Express catches every error from timers or detached background tasks.

# 🗁 Best Practices

* Use centralized error-handling middleware.
* Create meaningful application-specific error classes.
* Use appropriate HTTP status codes.
* Forward asynchronous errors correctly.
* Distinguish expected application errors from unexpected system errors.
* Log detailed error information internally.
* Return safe and consistent error responses.
* Avoid exposing stack traces in production.
* Handle errors from database and external service operations.
* Ensure each request receives only one final response.
* Use a durable background job system for important asynchronous tasks.

# 🗁 Key Takeaways

* Error handling makes Express applications more reliable.
* Synchronous route exceptions are automatically forwarded to Express.
* Express 5 automatically forwards rejected Promises returned by route handlers and middleware.
* Express 4 generally requires explicit rejection forwarding.
* `next(error)` passes an error to error-handling middleware.
* Error-handling middleware uses four parameters.
* Custom error classes help represent application-specific failures.
* Not-found middleware should run after valid routes.
* Detached asynchronous operations need their own error handling.
* Production applications should return safe error messages and keep detailed diagnostics in server logs.

Understanding how errors occur and how to forward them provides the foundation for centralized error handling. The next topic focuses specifically on building and configuring Express error-handling middleware.

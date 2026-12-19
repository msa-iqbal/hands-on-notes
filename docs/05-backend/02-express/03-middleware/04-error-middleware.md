# Express.js Error Middleware

Error middleware is a special type of Express middleware responsible for handling errors that occur during request processing.

Applications encounter errors for many reasons:

* Invalid request data.
* Authentication failures.
* Authorization failures.
* Missing resources.
* Database connection failures.
* External API failures.
* Unexpected application exceptions.

Instead of handling every error independently inside every route handler, Express provides centralized error-handling middleware.

This makes application error handling more consistent, maintainable, and predictable.

# 🗁 Understanding Error Middleware

Express identifies error-handling middleware through its four-argument function signature:

```javascript
function errorHandler(err, req, res, next) {
  // Handle the error
}
```

The parameters are:

| Parameter | Description |
| --- | --- |
| `err` | Error passed to the middleware |
| `req` | Incoming HTTP request |
| `res` | HTTP response |
| `next` | Passes the error to another error handler |

The four parameters are required for Express to recognize the function as error-handling middleware.

Example:

```javascript
import express from "express";

const app = express();

app.get("/", (req, res, next) => {
  next(new Error("Something went wrong"));
});

app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal server error",
  });
});

app.listen(3000);
```

When a request reaches `/`:

* The route handler creates an error.
* `next(error)` transfers control to error-handling middleware.
* The error handler logs the error.
* The client receives an HTTP 500 response.

# 🗁 Understanding next(error)

The `next()` function normally passes control to the next applicable middleware or route handler.

When called with an error, it transfers control to Express's error-handling flow.

Example:

```javascript
app.get("/users", (req, res, next) => {
  const error = new Error("Unable to retrieve users");

  next(error);
});
```

Express skips remaining normal middleware and route handlers in the current processing flow and looks for the next applicable error-handling middleware.

The error handler receives the error through its first argument.

```javascript
app.use((err, req, res, next) => {
  res.status(500).json({
    message: err.message,
  });
});
```

# 🗁 Understanding Normal Middleware vs Error Middleware

Normal middleware and error middleware have different signatures and responsibilities.

| Feature | Normal middleware | Error middleware |
| --- | --- | --- |
| Parameters | `req, res, next` | `err, req, res, next` |
| Purpose | Process normal requests | Handle errors |
| Registration | `app.use()` | `app.use()` |
| Execution | Normal request flow | Error-handling flow |
| Error forwarding | `next(error)` | `next(error)` |

Normal middleware:

```javascript
const logger = (req, res, next) => {
  console.log(req.method, req.originalUrl);

  next();
};
```

Error middleware:

```javascript
const errorHandler = (err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal server error",
  });
};
```

The four-argument signature is what distinguishes Express error middleware.

# 🗁 Understanding Error Middleware Registration Order

Error-handling middleware should generally be registered after application routes and normal middleware.

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

app.get("/users", (req, res, next) => {
  next(new Error("Database unavailable"));
});

app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Something went wrong",
  });
});

app.listen(3000);
```

The application processing order is:

```text
Incoming Request
       |
       v
Normal Middleware
       |
       v
Route Handler
       |
       v
next(error)
       |
       v
Error Middleware
       |
       v
HTTP Error Response
```

If the error handler is registered before the route, it will not automatically handle errors generated later in the application stack.

# 🗁 Understanding Multiple Error Handlers

An Express application can have multiple error-handling middleware functions.

Each handler can perform a specific responsibility.

Example:

```javascript
const loggingErrorHandler = (err, req, res, next) => {
  console.error({
    message: err.message,
    path: req.originalUrl,
  });

  next(err);
};

const responseErrorHandler = (err, req, res, next) => {
  res.status(500).json({
    message: "Internal server error",
  });
};

app.use(loggingErrorHandler);
app.use(responseErrorHandler);
```

The first handler logs the error and forwards it.

The second handler sends the response.

Calling `next(err)` inside error middleware passes the error to the next applicable error handler.

If an error handler sends the response without calling `next(err)`, error processing normally ends.

# 🗁 Understanding Skipping Error Middleware

An error handler can decide that it cannot handle a particular error.

In that case, it can pass the error to another handler.

Example:

```javascript
const customErrorHandler = (err, req, res, next) => {
  if (err.code === "DATABASE_UNAVAILABLE") {
    return res.status(503).json({
      message: "Database service unavailable",
    });
  }

  next(err);
};
```

Errors not handled by this middleware continue through the error-handling stack.

If no custom handler handles the error, Express's default error handler is used.

# 🗁 Understanding Express's Default Error Handler

Express includes a built-in default error handler.

If an error is passed through the middleware stack without being handled by custom error middleware, Express uses this default handler.

It generally:

* Sets an appropriate HTTP status code.
* Generates an error response.
* Includes an error message.
* Handles response headers and status information.
* Includes stack information in development environments.

The default handler is useful, but production applications should generally define their own error-handling middleware.

A custom handler gives developers control over response formats, logging, and information exposure.

# 🗁 Understanding Error Objects

JavaScript provides the built-in `Error` class for representing runtime errors.

Example:

```javascript
const error = new Error("User not found");

console.log(error.message);
console.log(error.name);
console.log(error.stack);
```

Important properties:

| Property | Description |
| --- | --- |
| `name` | Error type |
| `message` | Human-readable error description |
| `stack` | Stack trace showing where the error originated |
| `cause` | Optional underlying error that caused the current error |

Example:

```javascript
const databaseError = new Error("Connection failed");

const applicationError = new Error(
  "Unable to retrieve users",
  {
    cause: databaseError,
  }
);
```

The `cause` property helps preserve the original error when wrapping lower-level errors in application-specific errors.

# 🗁 Creating Custom Error Classes

Applications often need errors with additional information, such as HTTP status codes and application-specific error codes.

A custom error class can provide a consistent structure.

Example:

```javascript
class AppError extends Error {
  constructor(message, statusCode = 500, code = "INTERNAL_ERROR") {
    super(message);

    this.name = "AppError";
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;

    Error.captureStackTrace?.(this, this.constructor);
  }
}
```

Usage:

```javascript
app.get("/users/:id", (req, res, next) => {
  const userId = req.params.id;

  if (!/^\d+$/.test(userId)) {
    return next(
      new AppError(
        "Invalid user ID",
        400,
        "INVALID_USER_ID"
      )
    );
  }

  next();
});
```

The error contains:

* A descriptive message.
* An HTTP status code.
* An application-specific error code.
* An operational-error classification.

This makes it easier to build centralized error responses.

# 🗁 Creating Centralized Error Middleware

A centralized error handler converts application errors into consistent HTTP responses.

Example:

```javascript
const errorHandler = (err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message: err.message || "Internal server error",
    code: err.code || "INTERNAL_ERROR",
  });
};
```

Register it after the routes:

```javascript
app.use(errorHandler);
```

Now application errors can be handled consistently.

However, exposing `err.message` directly for every error is not appropriate for production. Unexpected internal errors should return a generic public message while detailed information remains in server-side logs.

# 🗁 Understanding res.headersSent

Express exposes `res.headersSent` to indicate whether response headers have already been sent.

This matters because an error handler cannot safely replace a response after headers have been committed.

Example:

```javascript
const errorHandler = (err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  res.status(500).json({
    message: "Internal server error",
  });
};
```

If headers have already been sent, forwarding the error allows Express's default error handler to handle the remaining error behavior.

Without this check, attempting to send another response may cause a headers-already-sent error.

# 🗁 Understanding Asynchronous Errors

Asynchronous operations are common in backend applications.

Examples include:

* Database queries.
* File operations.
* External API calls.
* Authentication services.
* Background service integrations.

An asynchronous operation may fail after the original route handler has started processing.

Express must receive that failure through its error-handling flow.

**Express 5**

Express 5 automatically forwards rejected promises from asynchronous route handlers and middleware.

Example:

```javascript
app.get("/users", async (req, res) => {
  const users = await userService.findAll();

  res.json({
    data: users,
  });
});
```

If `findAll()` rejects, Express forwards the error to error-handling middleware.

**Express 4**

Express 4 generally requires asynchronous errors to be forwarded explicitly.

Example:

```javascript
app.get("/users", async (req, res, next) => {
  try {
    const users = await userService.findAll();

    res.json({
      data: users,
    });
  } catch (error) {
    next(error);
  }
});
```

An alternative is to use a compatible async wrapper that forwards rejected promises to `next()`.

# 🗁 Understanding Errors in Callbacks

Some Node.js APIs use callback-based error handling.

A common Node.js convention is the error-first callback pattern.

Example:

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

The callback receives an error as its first argument.

If an error occurs, `next(error)` transfers it to Express error middleware.

Errors from asynchronous callbacks must be forwarded explicitly because Express cannot automatically detect every error thrown in an unrelated callback execution context.

# 🗁 Understanding Database Errors

Database operations can fail for different reasons.

Examples:

* Connection unavailable.
* Query execution failure.
* Constraint violation.
* Transaction failure.
* Duplicate records.

A route should not expose raw database errors directly to clients.

Example:

```javascript
app.post("/users", async (req, res, next) => {
  try {
    const user = await userService.create(req.body);

    res.status(201).json({
      data: user,
    });
  } catch (error) {
    next(error);
  }
});
```

A service layer can translate database-specific errors into meaningful application errors.

Example:

```javascript
async function createUser(data) {
  try {
    return await userRepository.create(data);
  } catch (error) {
    if (error.code === "DUPLICATE_EMAIL") {
      throw new AppError(
        "Email address already exists",
        409,
        "EMAIL_ALREADY_EXISTS"
      );
    }

    throw error;
  }
}
```

The example assumes a repository that provides the specified error code. Actual database error codes depend on the database driver and ORM.

This separation prevents database implementation details from leaking into HTTP responses.

# 🗁 Understanding Operational and Programming Errors

Not every error represents the same kind of failure.

**Operational errors**

These are expected failures that occur during normal application operation.

Examples:

* Resource not found.
* Invalid request.
* Authentication failure.
* Database temporarily unavailable.
* External service timeout.

**Programming errors**

These generally indicate defects in application code.

Examples:

* Accessing a property on `undefined`.
* Incorrect assumptions about application state.
* Invalid function usage.
* Unexpected type errors.
* Logic defects.

A robust application should handle expected operational errors gracefully while recording and investigating unexpected programming errors.

The `isOperational` property in a custom error class can help distinguish errors, but it is an application convention rather than a built-in JavaScript or Express feature.

# 🗁 Building a Production-Oriented Error Handler

A production error handler should provide useful information without revealing internal implementation details.

Example:

```javascript
const errorHandler = (err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  const isOperational = err.isOperational === true;

  console.error({
    message: err.message,
    code: err.code,
    method: req.method,
    path: req.originalUrl,
    stack: err.stack,
  });

  res.status(statusCode).json({
    success: false,
    message: isOperational
      ? err.message
      : "Internal server error",
    code: err.code || "INTERNAL_ERROR",
  });
};
```

This example demonstrates the separation between internal error logging and public error responses.

In a production application:

* Use a structured logging system.
* Avoid exposing stack traces to clients.
* Avoid logging secrets or sensitive request data.
* Ensure internal error messages are not returned accidentally.
* Include a request ID for troubleshooting.
* Use consistent HTTP status codes.

# 🗁 Understanding 404 Errors and Error Middleware

A 404 response indicates that the requested resource or route was not found.

A missing route is not automatically the same as an application exception.

You can create a not-found middleware after all application routes.

Example:

```javascript
app.use((req, res) => {
  res.status(404).json({
    success: false,
    message: "Route not found",
  });
});
```

The error handler should be registered after this middleware:

```javascript
app.use((err, req, res, next) => {
  res.status(500).json({
    success: false,
    message: "Internal server error",
  });
});
```

The processing order is:

```text
Incoming Request
       |
       v
Application Middleware
       |
       v
Application Routes
       |
       v
Not Found Middleware
       |
       v
Error Middleware
```

If an error occurs before the not-found middleware, Express enters the error-handling flow and skips normal middleware, including the ordinary not-found handler.

# 🗁 Common Error Middleware Mistakes

**Using only three parameters**

A normal three-argument function is not recognized as Express error middleware.

**Registering error middleware before routes**

Errors generated later in the application stack will not reach an earlier handler.

**Exposing stack traces**

Stack traces and internal implementation details should not be returned to production clients.

**Ignoring asynchronous failures**

Rejected promises and callback errors must enter Express's error-handling flow.

**Sending multiple responses**

Attempting to send another response after headers have been sent can cause additional errors.

**Treating every error as HTTP 500**

Different errors require appropriate status codes, such as 400, 401, 403, 404, 409, and 503.

**Returning raw database errors**

Database-specific details can expose internal implementation information.

**Logging sensitive information**

Never include passwords, access tokens, private keys, or other sensitive values in error logs.

# 🗁 Best Practices

* Use centralized error-handling middleware.
* Always use the four-argument error middleware signature.
* Register error handlers after application routes.
* Forward asynchronous failures correctly.
* Create custom error classes for application-specific errors.
* Use meaningful HTTP status codes.
* Separate public error messages from internal error details.
* Check `res.headersSent` before attempting to send an error response.
* Log unexpected errors with sufficient diagnostic context.
* Use request IDs to correlate errors with requests.
* Translate infrastructure-specific errors into appropriate application errors.
* Keep production responses consistent and predictable.

# 🗁 Practical Exercises

* Create centralized error-handling middleware.
* Trigger an error using `next(error)`.
* Build a custom `AppError` class.
* Return different status codes based on error types.
* Create an error handler that checks `res.headersSent`.
* Forward errors from asynchronous route handlers.
* Handle errors from Node.js callback-based APIs.
* Create a custom 404 middleware.
* Simulate a database connection failure.
* Translate a duplicate-record error into HTTP 409.
* Add request IDs to error logs.
* Build a production-safe error response format.
* Test error propagation through multiple error handlers.

# 🗁 Key Takeaways

* Error middleware centralizes error handling in Express applications.
* Express error middleware requires four parameters: `err`, `req`, `res`, and `next`.
* `next(error)` transfers control to the error-handling flow.
* Error middleware should generally be registered after routes.
* Express provides a default error handler.
* Custom error classes can carry HTTP status codes and application error codes.
* Express 5 automatically forwards rejected promises from async handlers.
* Express 4 generally requires explicit forwarding or a compatible wrapper.
* Callback-based asynchronous errors must be passed to `next(error)`.
* `res.headersSent` helps prevent attempts to send duplicate responses.
* Production applications should avoid exposing internal error details.
* Centralized error handling improves consistency, debugging, and maintainability.

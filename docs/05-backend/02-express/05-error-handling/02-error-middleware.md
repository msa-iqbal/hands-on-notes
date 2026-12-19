# Express.js Error-Handling Middleware

Error-handling middleware is a special type of Express middleware designed to process errors that occur during request handling.

Instead of writing error-response logic repeatedly in every route, an application can centralize error processing in one or more error-handling middleware functions.

This makes Express applications easier to maintain, debug, and extend.

# 🗁 What Is Error-Handling Middleware?

Normal Express middleware uses three parameters:

```javascript
(req, res, next)
```

Error-handling middleware uses four parameters:

```javascript
(err, req, res, next)
```

The first parameter contains the error passed to Express.

Basic example:

```javascript
app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal Server Error",
  });
});
```

Express identifies this middleware by its four-parameter signature.

When an error is forwarded using `next(err)`, Express skips ordinary middleware and searches for the next applicable error-handling middleware.

# 🗁 How Error Middleware Works

A typical request-processing flow looks like this:

```text
Incoming Request
       |
       v
Application Middleware
       |
       v
Route Handler
       |
       v
An Error Occurs
       |
       v
next(error)
       |
       v
Error-Handling Middleware
       |
       v
Log and Process Error
       |
       v
Build HTTP Response
       |
       v
Client Receives Error
```

Example:

```javascript
app.get("/users", (req, res, next) => {
  const error = new Error("Unable to retrieve users");

  next(error);
});

app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Something went wrong",
  });
});
```

The route forwards the error, and the error middleware generates the response.

# 🗁 Error Middleware Registration Order

Error-handling middleware should generally be registered after application routes and other middleware.

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

// Application routes
app.get("/users", (req, res) => {
  res.json([]);
});

// Not-found middleware
app.use((req, res, next) => {
  const error = new Error("Route not found");

  error.statusCode = 404;

  next(error);
});

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err);

  res.status(err.statusCode || 500).json({
    message: err.message || "Internal Server Error",
  });
});

app.listen(3000);
```

The registration order matters because Express processes middleware in the order in which it is registered.

The not-found middleware runs when no earlier route has completed the request.

It forwards a `404` error to the centralized error handler.

# 🗁 Understanding next(error)

The `next()` function controls how Express moves through middleware.

Calling `next()` continues normal middleware execution.

Calling `next(error)` transfers control to error-handling middleware.

Example:

```javascript
app.get("/users/:id", (req, res, next) => {
  const userId = Number(req.params.id);

  if (!Number.isInteger(userId)) {
    return next(
      new Error("Invalid user ID")
    );
  }

  res.json({
    userId,
  });
});
```

When the user ID is invalid, Express skips ordinary middleware and searches for an error handler.

A special case is `next("route")`, which skips the remaining callbacks for the current route and continues searching for another matching route. It is not an error-forwarding mechanism.

# 🗁 Creating an Error Class

A centralized error handler becomes more useful when application errors contain structured information.

Create a custom error class:

```javascript
export class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.status = statusCode >= 500
      ? "error"
      : "fail";

    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

This class provides:

* A human-readable message.
* An HTTP status code.
* A status category.
* An `isOperational` property to identify expected application errors.

Example usage:

```javascript
import { AppError } from "./errors/AppError.js";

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

The centralized handler can use the error properties to build a consistent response.

# 🗁 Building a Centralized Error Handler

A centralized error handler should:

* Determine the appropriate HTTP status code.
* Identify expected and unexpected errors.
* Log relevant error information.
* Avoid exposing sensitive implementation details.
* Return a consistent response structure.
* Delegate errors when the response has already started.

Example:

```javascript
import { AppError } from "./errors/AppError.js";

function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  const message = err.isOperational
    ? err.message
    : "Internal Server Error";

  console.error({
    method: req.method,
    url: req.originalUrl,
    statusCode,
    error: err.message,
    stack: err.stack,
  });

  res.status(statusCode).json({
    success: false,
    message,
  });
}

export default errorHandler;
```

Register it after all routes:

```javascript
app.use(errorHandler);
```

In this example, operational errors expose their intended messages, while unexpected errors receive a generic client-facing message.

# 🗁 Handling Errors When Headers Are Sent

An HTTP response has a lifecycle.

Once response headers have been sent, the application cannot safely replace the response with a new status code or JSON body.

Express exposes this state through:

```javascript
res.headersSent
```

Consider a file or streaming response that encounters an error after sending part of its content.

Trying to send a new JSON response may produce an error such as:

```text
Error: Cannot set headers after they are sent to the client
```

A centralized error handler should account for this condition:

```javascript
function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  res.status(500).json({
    message: "Internal Server Error",
  });
}
```

Calling `next(err)` allows Express's default error handler to deal with the error when the response has already started.

# 🗁 Handling Asynchronous Errors

Asynchronous operations require correct error forwarding.

Express 5 automatically forwards rejected Promises returned by route handlers and middleware.

```javascript
app.get("/users", async (req, res) => {
  const users = await getUsers();

  res.json(users);
});
```

If `getUsers()` rejects, Express 5 forwards the error to error-handling middleware.

In Express 4, rejected Promises from ordinary async route handlers are not automatically forwarded.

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

Or use a reusable wrapper:

```javascript
const asyncHandler = (handler) => {
  return (req, res, next) => {
    Promise.resolve(
      handler(req, res, next)
    ).catch(next);
  };
};
```

Use it:

```javascript
app.get(
  "/users",
  asyncHandler(async (req, res) => {
    const users = await getUsers();

    res.json(users);
  })
);
```

This wrapper is useful in Express 4 projects and remains valid in Express 5, although Express 5 already handles returned rejected Promises.

# 🗁 Handling Callback Errors

Some Node.js APIs use error-first callbacks.

Forward callback errors to Express using `next(error)`.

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

Alternatively, some callback-based operations can be wrapped in a Promise and handled with `async`/`await`.

```javascript
import { readFile } from "node:fs/promises";

app.get("/file", async (req, res, next) => {
  try {
    const data = await readFile("data.txt", "utf8");

    res.send(data);
  } catch (error) {
    next(error);
  }
});
```

This makes asynchronous error handling easier to organize.

# 🗁 Handling Validation Errors

Validation errors occur when incoming request data does not satisfy application requirements.

Example:

```javascript
app.post("/users", (req, res, next) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return next(
      new AppError(
        "Name and email are required",
        400
      )
    );
  }

  res.status(201).json({
    message: "User created",
  });
});
```

The centralized handler can return a consistent error response.

For more complex applications, use a dedicated validation library such as Zod, Joi, or class-validator.

Validation errors may contain multiple issues, so the error structure can be extended to include field-specific details.

# 🗁 Handling Database Errors

Database errors should be translated into meaningful application-level responses when appropriate.

For example:

* A duplicate unique field may become `409 Conflict`.
* A missing record may become `404 Not Found`.
* Invalid input may become `400 Bad Request` or `422 Unprocessable Content`.
* An unexpected database outage may become `500 Internal Server Error` or `503 Service Unavailable`, depending on the circumstances.

Example of translating a known database error:

```javascript
app.post("/users", async (req, res, next) => {
  try {
    const user = await User.create(req.body);

    res.status(201).json(user);
  } catch (error) {
    if (error.code === "DUPLICATE_EMAIL") {
      return next(
        new AppError(
          "Email address already exists",
          409
        )
      );
    }

    next(error);
  }
});
```

The database error code in this example is illustrative. Real error codes depend on the database and driver being used.

Avoid exposing raw SQL queries, database connection details, or internal stack traces in API responses.

# 🗁 Handling Not Found Errors

Express does not automatically create an application-specific JSON response for every unmatched route.

A not-found middleware can handle requests that do not match any registered route.

```javascript
app.use((req, res, next) => {
  next(
    new AppError(
      `Route not found: ${req.originalUrl}`,
      404
    )
  );
});
```

Register it after valid routes but before the centralized error handler.

For example:

```javascript
app.get("/users", (req, res) => {
  res.json([]);
});

app.get("/products", (req, res) => {
  res.json([]);
});

// Not-found middleware
app.use((req, res, next) => {
  next(new AppError("Route not found", 404));
});

// Error handler
app.use(errorHandler);
```

A request to `/unknown` will produce a `404` error response.

# 🗁 Multiple Error-Handling Middleware Functions

Express supports multiple error-handling middleware functions.

This can be useful when different error-processing responsibilities need to be separated.

For example:

```javascript
app.use(errorLogger);

app.use(errorHandler);
```

The logging middleware:

```javascript
function errorLogger(err, req, res, next) {
  console.error({
    message: err.message,
    method: req.method,
    path: req.originalUrl,
  });

  next(err);
}
```

The response middleware:

```javascript
function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  res.status(err.statusCode || 500).json({
    message: err.isOperational
      ? err.message
      : "Internal Server Error",
  });
}
```

The first middleware logs the error and forwards it.

The second middleware generates the HTTP response.

An error handler can also delegate to the next error handler by calling `next(err)`.

# 🗁 Error Response Structure

A consistent error response makes API clients easier to implement.

For example:

```json
{
  "success": false,
  "status": "fail",
  "message": "User not found"
}
```

An error response containing validation details might look like:

```json
{
  "success": false,
  "status": "fail",
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "message": "A valid email address is required"
    },
    {
      "field": "password",
      "message": "Password must contain at least 8 characters"
    }
  ]
}
```

A centralized handler can produce a consistent format, but clients should not receive internal implementation details.

# 🗁 Complete Project Structure

A simple application can organize error handling into separate files.

```text
src/
├── errors/
│   └── AppError.js
├── middleware/
│   ├── notFound.js
│   └── errorHandler.js
├── routes/
│   └── userRoutes.js
├── app.js
└── server.js
```

**errors/AppError.js**

```javascript
export class AppError extends Error {
  constructor(message, statusCode) {
    super(message);

    this.statusCode = statusCode;
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

**middleware/notFound.js**

```javascript
import { AppError } from "../errors/AppError.js";

export function notFound(req, res, next) {
  next(
    new AppError(
      `Route not found: ${req.originalUrl}`,
      404
    )
  );
}
```

**middleware/errorHandler.js**

```javascript
export function errorHandler(err, req, res, next) {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  const message = err.isOperational
    ? err.message
    : "Internal Server Error";

  console.error({
    method: req.method,
    url: req.originalUrl,
    statusCode,
    message: err.message,
    stack: err.stack,
  });

  res.status(statusCode).json({
    success: false,
    message,
  });
}
```

**routes/userRoutes.js**

```javascript
import { Router } from "express";
import { AppError } from "../errors/AppError.js";

const router = Router();

router.get("/:id", async (req, res, next) => {
  try {
    const user = await findUser(req.params.id);

    if (!user) {
      throw new AppError("User not found", 404);
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});

export default router;
```

**app.js**

```javascript
import express from "express";

import userRoutes from "./routes/userRoutes.js";
import { notFound } from "./middleware/notFound.js";
import { errorHandler } from "./middleware/errorHandler.js";

const app = express();

app.use(express.json());

app.use("/users", userRoutes);

app.use(notFound);

app.use(errorHandler);

export default app;
```

**server.js**

```javascript
import app from "./app.js";

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

The `findUser()` function represents an application service or database operation that must be implemented separately.

This structure keeps error definitions, error middleware, routes, and application configuration organized.

# 🗁 Common Mistakes

* Defining error middleware with only three parameters.
* Registering the error handler before routes.
* Forgetting to forward callback errors.
* Assuming Express 4 automatically handles rejected Promises.
* Sending a response after headers have already been sent.
* Calling `next(error)` after successfully sending a response.
* Returning raw stack traces to clients.
* Treating every application error as status `500`.
* Logging errors without useful request context.
* Registering multiple error handlers without forwarding errors correctly.
* Creating custom error classes without a consistent structure.

# 🗁 Best Practices

* Keep error handling centralized.
* Register error middleware after routes and not-found middleware.
* Use custom error classes for application-level errors.
* Return consistent JSON error structures.
* Distinguish operational errors from unexpected programming errors.
* Log detailed diagnostics on the server.
* Never expose sensitive internal information to clients.
* Handle rejected Promises and callback errors correctly.
* Check `res.headersSent` before generating a new response.
* Use appropriate HTTP status codes.
* Keep logging and response generation separate when that improves maintainability.
* Use a dedicated logging system in production applications.

# 🗁 Key Takeaways

* Error-handling middleware uses `(err, req, res, next)`.
* `next(error)` transfers control to error-handling middleware.
* Error middleware should generally be registered after routes.
* Custom error classes provide structured application errors.
* Express 5 automatically forwards rejected Promises returned by route handlers and middleware.
* Express 4 requires explicit forwarding for rejected Promises.
* `res.headersSent` helps prevent attempts to send multiple responses.
* Not-found middleware should be registered before the centralized error handler.
* Multiple error handlers can separate logging, transformation, and response responsibilities.
* Production error responses should be safe, consistent, and informative without revealing internal details.

Centralized error-handling middleware provides a consistent way to process application failures. The next topic focuses on managing errors safely in production environments.

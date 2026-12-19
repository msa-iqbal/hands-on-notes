# Express.js Middleware Basics

Middleware is one of the most important concepts in Express.js.

It provides a mechanism for executing functions during the request-response lifecycle.

Middleware functions can inspect incoming requests, modify request or response objects, execute application logic, terminate requests, or pass control to subsequent middleware.

Express applications are fundamentally built around middleware and routing.

Understanding middleware is essential for building maintainable, secure, and scalable backend applications.

# 🗁 Understanding Middleware

A middleware function is a function that receives three arguments:

* `req` — the incoming HTTP request.
* `res` — the HTTP response.
* `next` — a function that passes control to the next middleware.

Basic syntax:

```javascript
function middleware(req, res, next) {
  // Perform some operation

  next();
}
```

Example:

```javascript
import express from "express";

const app = express();

const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);

  next();
};

app.use(logger);

app.get("/", (req, res) => {
  res.send("Hello, Express!");
});

app.listen(3000);
```

When a request reaches the application:

* The logger middleware executes.
* It prints the HTTP method and URL.
* `next()` passes control to the next applicable middleware.
* The route handler sends the response.

Example terminal output:

```text
GET /
```

# 🗁 Understanding the Request-Response Lifecycle

Express processes incoming requests through a sequence of middleware functions and route handlers.

Each middleware can perform an operation before passing control forward.

A simplified lifecycle:

```text
Incoming HTTP Request
        |
        v
Express Application
        |
        v
Middleware A
        |
        v
Middleware B
        |
        v
Route Handler
        |
        v
HTTP Response
```

A middleware function can take one of several actions:

* Execute logic and call `next()`.
* Modify `req` or `res`, then call `next()`.
* Send a response and stop the remaining normal request flow.
* Pass an error to `next(error)`.

Middleware execution follows the order in which middleware and routes are registered.

# 🗁 Understanding next()

The `next()` function passes control to the next applicable middleware or route handler.

Example:

```javascript
const firstMiddleware = (req, res, next) => {
  console.log("First middleware");

  next();
};

const secondMiddleware = (req, res, next) => {
  console.log("Second middleware");

  next();
};

app.use(firstMiddleware);
app.use(secondMiddleware);

app.get("/", (req, res) => {
  res.send("Request completed");
});
```

For a request to `/`, the output is:

```text
First middleware
Second middleware
```

The route handler then sends the response.

**Important:** Calling `next()` does not immediately execute every middleware in the application. Express continues through the applicable middleware and routing stack in registration order.

# 🗁 Understanding Middleware Without next()

A middleware does not always need to call `next()`.

It can send a response and finish processing the request.

Example:

```javascript
const maintenanceMode = (req, res, next) => {
  res.status(503).json({
    message: "Service temporarily unavailable",
  });
};

app.use(maintenanceMode);
```

Every request reaching this middleware receives a response.

The subsequent normal middleware and route handlers are not executed for that request.

A middleware must either:

* Complete the response, or
* Pass control forward.

If it does neither, the request may remain pending until the client times out or the connection is otherwise closed.

# 🗁 Understanding Middleware Execution Order

Middleware order is important because Express executes middleware according to registration order.

Consider:

```javascript
app.use((req, res, next) => {
  console.log("Middleware A");
  next();
});

app.use((req, res, next) => {
  console.log("Middleware B");
  next();
});

app.get("/", (req, res) => {
  console.log("Route handler");

  res.send("Hello");
});
```

Output:

```text
Middleware A
Middleware B
Route handler
```

If a middleware sends a response before calling `next()`, later middleware will not process the request through the normal flow.

Example:

```javascript
app.use((req, res, next) => {
  console.log("First middleware");

  res.send("Request stopped");
});

app.use((req, res, next) => {
  console.log("Second middleware");

  next();
});
```

Output:

```text
First middleware
```

The second middleware does not execute because the first middleware has already completed the response.

# 🗁 Understanding app.use()

The `app.use()` method registers middleware with an Express application.

Basic syntax:

```javascript
app.use(middleware);
```

Example:

```javascript
const logger = (req, res, next) => {
  console.log("Request received");

  next();
};

app.use(logger);
```

Middleware registered using `app.use()` generally applies to all HTTP methods and matching paths.

You can also specify a mount path:

```javascript
app.use("/api", logger);
```

This middleware applies to requests entering the `/api` path hierarchy.

Examples:

```text
/api/users
/api/products
/api/orders
```

It does not apply to an unrelated path such as:

```text
/about
```

Path matching is based on Express's middleware mounting behavior, not simply exact string equality.

# 🗁 Understanding app.use() vs HTTP Method Middleware

Express provides different ways to register request-processing logic.

| Method | Purpose |
| --- | --- |
| `app.use()` | Registers middleware for matching paths across HTTP methods |
| `app.get()` | Registers a GET route handler |
| `app.post()` | Registers a POST route handler |
| `app.put()` | Registers a PUT route handler |
| `app.patch()` | Registers a PATCH route handler |
| `app.delete()` | Registers a DELETE route handler |
| `app.all()` | Registers a route handler for all HTTP methods on a matching route |

Example:

```javascript
app.use("/api", apiMiddleware);

app.get("/users", getUsers);
app.post("/users", createUser);

app.all("/status", (req, res) => {
  res.send("Status endpoint");
});
```

The `/api` middleware is applied to matching paths under `/api`, regardless of HTTP method.

The `/users` route handlers respond to their respective methods.

The `/status` handler matches all HTTP methods for that route.

# 🗁 Understanding Request Modification

Middleware can modify the request object before passing it to later middleware or route handlers.

This is useful for attaching information such as:

* Authenticated user details.
* Request metadata.
* Validated input.
* Application-specific context.

Example:

```javascript
const attachRequestInfo = (req, res, next) => {
  req.requestTime = new Date();

  next();
};

app.use(attachRequestInfo);

app.get("/", (req, res) => {
  res.json({
    requestTime: req.requestTime,
  });
});
```

The route handler can access the property added by middleware.

Another example:

```javascript
const attachUser = (req, res, next) => {
  req.user = {
    id: 10,
    role: "admin",
  };

  next();
};

app.use(attachUser);

app.get("/profile", (req, res) => {
  res.json({
    user: req.user,
  });
});
```

This example demonstrates request enrichment. In a real application, user information must come from verified authentication, not hardcoded values.

# 🗁 Understanding Response Modification

Middleware can also modify the response object before the response is sent.

For example, it can add headers:

```javascript
const responseHeaders = (req, res, next) => {
  res.setHeader("X-Application", "Hands-on-Notes");

  next();
};

app.use(responseHeaders);

app.get("/", (req, res) => {
  res.send("Hello");
});
```

The response includes:

```text
X-Application: Hands-on-Notes
```

Middleware can also register response lifecycle callbacks.

For example, `res.on("finish")` can be used to observe when the response has been handed off for transmission:

```javascript
const responseLogger = (req, res, next) => {
  res.on("finish", () => {
    console.log({
      method: req.method,
      url: req.originalUrl,
      statusCode: res.statusCode,
    });
  });

  next();
};

app.use(responseLogger);
```

This is useful for request logging and basic observability.

# 🗁 Understanding Multiple Middleware Functions

You can register multiple middleware functions together.

Example:

```javascript
const middlewareA = (req, res, next) => {
  console.log("Middleware A");
  next();
};

const middlewareB = (req, res, next) => {
  console.log("Middleware B");
  next();
};

app.use(middlewareA, middlewareB);
```

You can also pass an array:

```javascript
const middlewareStack = [
  middlewareA,
  middlewareB,
];

app.use(middlewareStack);
```

Express executes the middleware functions in their registered order.

You can also apply middleware to an individual route:

```javascript
app.get(
  "/dashboard",
  middlewareA,
  middlewareB,
  (req, res) => {
    res.send("Dashboard");
  }
);
```

This allows different endpoints to use different middleware stacks.

# 🗁 Understanding Route-Level Middleware

Route-level middleware is middleware attached to a particular route.

Example:

```javascript
const checkApiKey = (req, res, next) => {
  const apiKey = req.headers["x-api-key"];

  if (!apiKey) {
    return res.status(401).json({
      message: "API key required",
    });
  }

  next();
};

app.get("/protected", checkApiKey, (req, res) => {
  res.json({
    message: "Access granted",
  });
});
```

Only requests matching the protected route execute this middleware.

A complete API key authentication system must also validate the supplied key against trusted credentials.

# 🗁 Understanding Middleware Parameters

Middleware can be written as reusable functions that accept configuration.

This pattern is useful when different routes require different behavior.

Example:

```javascript
const requireRole = (role) => {
  return (req, res, next) => {
    if (req.user?.role !== role) {
      return res.status(403).json({
        message: "Forbidden",
      });
    }

    next();
  };
};
```

Usage:

```javascript
app.get(
  "/admin",
  authenticate,
  requireRole("admin"),
  (req, res) => {
    res.send("Admin dashboard");
  }
);
```

Here:

* `requireRole("admin")` creates a middleware function.
* `authenticate` establishes the authenticated user.
* The role middleware checks the user's role.
* The route handler runs only if both middleware functions pass control forward.

This is a middleware factory pattern.

# 🗁 Understanding Middleware and next("route")

Express provides a special form of `next()`:

```javascript
next("route");
```

It skips the remaining callbacks in the current route and continues to the next matching route.

Example:

```javascript
app.get(
  "/users/:id",
  (req, res, next) => {
    if (req.params.id === "admin") {
      return next("route");
    }

    next();
  },
  (req, res) => {
    res.send("Regular user route");
  }
);

app.get("/users/:id", (req, res) => {
  res.send("Alternative user route");
});
```

Request:

```text
GET /users/admin
```

Response:

```text
Alternative user route
```

For other IDs, the first route's handler runs.

`next("route")` is intended for route callback processing. It is not the same as `next(error)`, which enters error-handling middleware.

# 🗁 Understanding Asynchronous Middleware

Middleware can perform asynchronous operations, such as:

* Database queries.
* Authentication checks.
* External API requests.
* File operations.

Example using async middleware:

```javascript
const loadUser = async (req, res, next) => {
  try {
    const user = await userService.findById(req.params.id);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    req.user = user;

    next();
  } catch (error) {
    next(error);
  }
};
```

Usage:

```javascript
app.get("/users/:id", loadUser, (req, res) => {
  res.json({
    data: req.user,
  });
});
```

The middleware waits for the asynchronous operation to finish before continuing.

In Express 5, rejected promises from async middleware and route handlers are automatically forwarded to error-handling middleware.

In Express 4, asynchronous errors generally need to be passed explicitly to `next(error)` or handled through a compatible wrapper.

# 🗁 Understanding Middleware and Error Flow

Calling `next(error)` passes control to Express error-handling middleware.

Example:

```javascript
const validateRequest = (req, res, next) => {
  const userId = req.params.id;

  if (!/^\d+$/.test(userId)) {
    return next(new Error("Invalid user ID"));
  }

  next();
};
```

Error-handling middleware has four parameters:

```javascript
const errorHandler = (err, req, res, next) => {
  res.status(500).json({
    message: err.message,
  });
};
```

Register it after the routes and middleware that may generate errors:

```javascript
app.use(errorHandler);
```

Error-handling middleware is treated differently from normal middleware because of its four-argument signature.

Detailed error-handling patterns are covered in the dedicated error-handling section.

# 🗁 Understanding Middleware Placement

Middleware placement affects application behavior.

A typical Express application might use this order:

```javascript
import express from "express";

const app = express();

// Application-wide middleware
app.use(express.json());

// Request logging
app.use((req, res, next) => {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
});

// Application routes
app.get("/", (req, res) => {
  res.send("Home");
});

app.get("/users", (req, res) => {
  res.json([]);
});

// Not-found handler
app.use((req, res) => {
  res.status(404).json({
    message: "Route not found",
  });
});

// Error-handling middleware
app.use((err, req, res, next) => {
  console.error(err);

  res.status(500).json({
    message: "Internal server error",
  });
});

app.listen(3000);
```

A typical order is:

* Application configuration and common middleware.
* Request parsing middleware.
* Logging and other cross-cutting middleware.
* Application routers and route handlers.
* Not-found handling.
* Error-handling middleware.

The exact order depends on application requirements.

# 🗁 Understanding Middleware Performance

Middleware executes as part of request processing.

Every unnecessary operation can increase request latency.

For better performance:

* Avoid unnecessary database queries.
* Avoid blocking synchronous operations.
* Keep middleware focused.
* Apply expensive middleware only to relevant routes.
* Avoid repeating the same authentication or validation work.
* Use caching where appropriate.
* Avoid excessive logging of large request or response bodies.

For example, applying an expensive middleware globally may be unnecessary if only a small group of endpoints requires it.

Instead of:

```javascript
app.use(expensiveMiddleware);
```

Consider:

```javascript
app.use("/admin", expensiveMiddleware);
```

Choose middleware scope according to the application's requirements.

# 🗁 Common Middleware Mistakes

**Forgetting to call next()**

If middleware neither sends a response nor passes control forward, the request may remain pending.

**Calling next() multiple times**

Calling `next()` more than once in the same execution path can cause unexpected behavior or errors.

**Sending a response and then calling next()**

Once a response has been completed, continuing normal processing may cause duplicate response attempts.

**Registering middleware after routes**

Middleware registered after a route cannot retroactively process requests that have already completed through that route.

**Ignoring asynchronous errors**

Unhandled asynchronous errors can produce failed requests or unhandled promise rejections, depending on the Express version and implementation.

**Using expensive middleware globally**

Unnecessary database queries, remote API calls, and expensive computations can slow down every request.

**Trusting unverified request data**

Middleware must validate and authenticate incoming information before treating it as trusted application data.

# 🗁 Best Practices

* Keep middleware small and focused on one responsibility.
* Use descriptive middleware names.
* Register middleware in the correct order.
* Use `next()` only when control should continue.
* Send a response when the middleware is responsible for completing the request.
* Forward errors through `next(error)` when appropriate.
* Handle asynchronous operations according to the Express version.
* Apply middleware at the narrowest appropriate scope.
* Avoid blocking operations inside middleware.
* Reuse middleware across routes where behavior is shared.
* Never trust client-provided identity or authorization data without verification.
* Keep business logic in services rather than large middleware functions.

# 🗁 Practical Exercises

* Create a request logger middleware.
* Create middleware that records the request timestamp.
* Add a custom response header.
* Build middleware that checks for a required request header.
* Create a reusable middleware factory that checks user roles.
* Attach authenticated user information to `req`.
* Apply middleware globally using `app.use()`.
* Apply middleware to a specific route.
* Register multiple middleware functions in sequence.
* Build asynchronous middleware that loads a user.
* Forward an error using `next(error)`.
* Experiment with `next("route")`.
* Measure how additional middleware affects request latency.
* Organize middleware into a separate directory.

# 🗁 Key Takeaways

* Middleware functions execute during the Express request-response lifecycle.
* Normal middleware receives `req`, `res`, and `next`.
* `next()` passes control to the next applicable middleware or route handler.
* Middleware can inspect and modify request and response objects.
* Middleware can send a response and terminate normal processing.
* `app.use()` registers application-level middleware.
* Middleware can be global, path-specific, router-level, or route-level.
* Middleware order determines execution order.
* `next(error)` transfers control to error-handling middleware.
* `next("route")` skips the remaining callbacks of the current route.
* Express 5 automatically forwards rejected promises from async middleware.
* Well-designed middleware improves code reuse, consistency, security, and maintainability.

# Express.js Custom Middleware

Custom middleware allows developers to create reusable request-processing functions tailored to an application's requirements.

Although Express provides built-in middleware for common operations, real applications often need additional processing logic.

Examples include:

* Request logging.
* Authentication.
* Authorization.
* API key verification.
* Request validation.
* Request metadata.
* Rate limiting.
* Performance monitoring.
* Access control.

Instead of repeating these operations inside individual route handlers, custom middleware centralizes them into reusable functions.

# 🗁 Understanding Custom Middleware

A custom middleware is a function created by the developer that participates in the Express request-response lifecycle.

Basic syntax:

```javascript
const customMiddleware = (req, res, next) => {
  // Custom processing logic

  next();
};
```

The middleware receives:

| Parameter | Description |
| --- | --- |
| `req` | Incoming HTTP request |
| `res` | HTTP response |
| `next` | Passes control to the next middleware or route handler |

Example:

```javascript
import express from "express";

const app = express();

const logger = (req, res, next) => {
  console.log(`${req.method} ${req.originalUrl}`);

  next();
};

app.use(logger);

app.get("/", (req, res) => {
  res.send("Hello, Express!");
});

app.listen(3000);
```

Every matching request passes through the logger before reaching the route handler.

# 🗁 Understanding Middleware Responsibilities

A middleware function generally performs one focused responsibility.

For example:

| Middleware | Responsibility |
| --- | --- |
| Logger | Records incoming requests |
| Authentication | Verifies user identity |
| Authorization | Checks access permissions |
| Validator | Validates request data |
| API key checker | Verifies API credentials |
| Rate limiter | Restricts excessive requests |
| Request context | Attaches request-specific metadata |
| Performance monitor | Measures request processing time |

Keeping middleware focused makes it easier to reuse, test, and maintain.

# 🗁 Creating a Request Logger

A request logger records information about incoming HTTP requests.

Example:

```javascript
const requestLogger = (req, res, next) => {
  const timestamp = new Date().toISOString();

  console.log({
    timestamp,
    method: req.method,
    url: req.originalUrl,
  });

  next();
};
```

Register it globally:

```javascript
app.use(requestLogger);
```

Example output:

```text
{
  timestamp: "2026-11-21T10:00:00.000Z",
  method: "GET",
  url: "/api/users"
}
```

This is useful for debugging and observing application behavior.

For production applications, structured logging libraries are generally preferable to manually logging every request.

# 🗁 Creating a Request Timing Middleware

Middleware can measure how long a request takes to complete.

Example:

```javascript
const requestTimer = (req, res, next) => {
  const start = process.hrtime.bigint();

  res.on("finish", () => {
    const end = process.hrtime.bigint();

    const durationMs =
      Number(end - start) / 1_000_000;

    console.log({
      method: req.method,
      url: req.originalUrl,
      statusCode: res.statusCode,
      durationMs,
    });
  });

  next();
};
```

Register it:

```javascript
app.use(requestTimer);
```

The `finish` event fires when the response has been handed off for transmission by the server.

This measures server-side response processing time, not necessarily the time until the client receives every byte.

For more complete performance analysis, use distributed tracing and application monitoring.

# 🗁 Creating a Request ID Middleware

A request ID helps identify individual requests across application logs.

This is particularly useful when multiple requests are processed concurrently.

Example:

```javascript
import { randomUUID } from "node:crypto";

const requestId = (req, res, next) => {
  req.id = randomUUID();

  res.setHeader("X-Request-ID", req.id);

  next();
};
```

Register it:

```javascript
app.use(requestId);
```

A route can access the request ID:

```javascript
app.get("/", (req, res) => {
  res.json({
    message: "Request completed",
    requestId: req.id,
  });
});
```

The request ID can also be included in logs:

```javascript
const logger = (req, res, next) => {
  console.log({
    requestId: req.id,
    method: req.method,
    url: req.originalUrl,
  });

  next();
};
```

Register the request ID middleware before the logger.

This ensures the ID exists when logging begins.

# 🗁 Creating a Custom Authentication Middleware

Authentication middleware verifies the identity of a requester.

For example, an application may authenticate requests using bearer tokens.

Example using a token verification function:

```javascript
const authenticate = async (req, res, next) => {
  try {
    const authorization = req.headers.authorization;

    if (!authorization?.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required",
      });
    }

    const token = authorization.slice(7);

    const user = await verifyAccessToken(token);

    if (!user) {
      return res.status(401).json({
        message: "Invalid or expired token",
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
app.get("/profile", authenticate, (req, res) => {
  res.json({
    user: req.user,
  });
});
```

The `verifyAccessToken()` function represents an application-specific token verification service.

A production implementation must cryptographically verify the token and validate relevant claims, including expiration and intended issuer or audience where applicable.

Never trust decoded token contents without verification.

# 🗁 Creating a Custom Authorization Middleware

Authentication determines who the user is.

Authorization determines what the authenticated user can access.

A role-based authorization middleware can be implemented as a reusable middleware factory.

Example:

```javascript
const authorize = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required",
      });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Access forbidden",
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
  authorize("admin"),
  (req, res) => {
    res.json({
      message: "Welcome to the admin dashboard",
    });
  }
);
```

The middleware sequence is:

```text
Incoming Request
       |
       v
Authentication
       |
       v
Authorization
       |
       v
Route Handler
```

The route handler executes only after both checks pass.

This example uses roles as a simplified authorization model. More complex applications may require permission-based or resource-level authorization.

# 🗁 Creating a Custom API Key Middleware

Some APIs use API keys to identify and authorize client applications.

A simple middleware can verify an API key against a configured value.

Example:

```javascript
const requireApiKey = (req, res, next) => {
  const apiKey = req.get("X-API-Key");

  if (!apiKey) {
    return res.status(401).json({
      message: "API key required",
    });
  }

  if (apiKey !== process.env.API_KEY) {
    return res.status(403).json({
      message: "Invalid API key",
    });
  }

  next();
};
```

Usage:

```javascript
app.use("/api", requireApiKey);
```

A client sends:

```http
GET /api/users
X-API-Key: your-api-key
```

In production:

* Store API keys securely.
* Avoid hardcoding credentials.
* Use HTTPS.
* Consider hashed key storage and constant-time comparison where appropriate.
* Support key rotation and revocation.
* Apply rate limits.

An API key identifies a client credential but does not necessarily authenticate an individual user.

# 🗁 Creating a Custom Validation Middleware

Validation middleware checks incoming data before it reaches the route handler.

Example:

```javascript
const validateUser = (req, res, next) => {
  const { name, email } = req.body;

  if (!name || typeof name !== "string") {
    return res.status(400).json({
      message: "Valid name is required",
    });
  }

  if (!email || typeof email !== "string") {
    return res.status(400).json({
      message: "Valid email is required",
    });
  }

  next();
};
```

Usage:

```javascript
app.post(
  "/users",
  validateUser,
  (req, res) => {
    res.status(201).json({
      message: "User created",
      data: req.body,
    });
  }
);
```

This is a basic validation example.

Real applications should validate formats, lengths, allowed values, and business constraints using a schema validation library.

# 🗁 Creating a Middleware Factory

A middleware factory is a function that accepts configuration and returns middleware.

This allows developers to customize middleware behavior without duplicating implementation logic.

Example:

```javascript
const requireHeader = (headerName) => {
  return (req, res, next) => {
    const value = req.get(headerName);

    if (!value) {
      return res.status(400).json({
        message: `${headerName} header is required`,
      });
    }

    next();
  };
};
```

Usage:

```javascript
app.get(
  "/reports",
  requireHeader("X-Client-ID"),
  (req, res) => {
    res.send("Reports");
  }
);
```

Another route can require a different header:

```javascript
app.get(
  "/internal",
  requireHeader("X-Internal-Token"),
  (req, res) => {
    res.send("Internal endpoint");
  }
);
```

Middleware factories are useful for configurable authentication, authorization, validation, and request-processing logic.

# 🗁 Organizing Custom Middleware Files

As an application grows, middleware should be separated into dedicated modules.

Example project structure:

```text
src/
├── middleware/
│   ├── logger.middleware.js
│   ├── authenticate.middleware.js
│   ├── authorize.middleware.js
│   ├── validate.middleware.js
│   └── request-id.middleware.js
├── routes/
│   └── user.routes.js
├── app.js
└── server.js
```

**logger.middleware.js**

```javascript
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.originalUrl}`);

  next();
};

export default logger;
```

**request-id.middleware.js**

```javascript
import { randomUUID } from "node:crypto";

const requestId = (req, res, next) => {
  req.id = randomUUID();

  res.setHeader("X-Request-ID", req.id);

  next();
};

export default requestId;
```

**app.js**

```javascript
import express from "express";

import logger from "./middleware/logger.middleware.js";
import requestId from "./middleware/request-id.middleware.js";

const app = express();

app.use(requestId);
app.use(logger);

app.get("/", (req, res) => {
  res.json({
    message: "Hello",
    requestId: req.id,
  });
});

export default app;
```

This structure keeps middleware implementation separate from application configuration.

# 🗁 Understanding Middleware Composition

Middleware composition means combining multiple middleware functions into a processing sequence.

Example:

```javascript
const requestPipeline = [
  requestId,
  logger,
  authenticate,
  validateUser,
];

app.post(
  "/users",
  requestPipeline,
  createUser
);
```

Express supports arrays of middleware functions.

Each middleware performs its responsibility and passes control to the next applicable function.

The resulting pipeline is easier to understand than one large function containing logging, authentication, validation, and business logic.

# 🗁 Understanding Middleware Error Handling

Custom middleware can encounter errors during synchronous or asynchronous processing.

Use `next(error)` to transfer control to Express error-handling middleware.

Example:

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

In Express 5, rejected promises from asynchronous middleware are automatically forwarded to error-handling middleware.

The explicit `try/catch` pattern remains useful when the middleware needs to handle errors locally or customize the response flow.

Detailed error middleware behavior is covered in the dedicated error-handling documents.

# 🗁 Understanding Middleware Scope

Custom middleware can be applied at different levels.

**Application-level middleware**

```javascript
app.use(logger);
```

Applies to matching requests throughout the application.

**Path-specific middleware**

```javascript
app.use("/api", authenticate);
```

Applies to requests entering the `/api` path hierarchy.

**Router-level middleware**

```javascript
userRouter.use(authenticate);
```

Applies to requests handled through the user router.

**Route-level middleware**

```javascript
app.post("/users", validateUser, createUser);
```

Applies to the specified route.

Choose the narrowest scope that satisfies the requirement.

# 🗁 Creating a Reusable Middleware Library

A reusable middleware library can group middleware exports into a single module.

Project structure:

```text
src/
└── middleware/
    ├── logger.middleware.js
    ├── authenticate.middleware.js
    ├── authorize.middleware.js
    └── index.js
```

**index.js**

```javascript
export { default as logger } from "./logger.middleware.js";

export { default as authenticate } from "./authenticate.middleware.js";

export { default as authorize } from "./authorize.middleware.js";
```

Usage:

```javascript
import {
  logger,
  authenticate,
  authorize,
} from "./middleware/index.js";

app.use(logger);

app.get(
  "/admin",
  authenticate,
  authorize("admin"),
  adminController
);
```

This provides a clean import interface for application middleware.

# 🗁 Common Custom Middleware Mistakes

**Forgetting to call next()**

If middleware does not send a response or pass control forward, the request may remain pending.

**Calling next() more than once**

Multiple calls can cause unexpected behavior or duplicate processing.

**Mixing too many responsibilities**

A middleware function should not become a large collection of unrelated operations.

**Performing business logic inside middleware**

Keep complex application logic in services and use middleware for cross-cutting request-processing concerns.

**Trusting client-provided user information**

Authentication middleware must establish identity from verified credentials, not arbitrary request fields.

**Ignoring asynchronous errors**

Handle rejected operations correctly according to the Express version being used.

**Registering middleware in the wrong order**

A logger that needs a request ID must execute after the request ID middleware.

**Exposing sensitive information in logs**

Avoid logging passwords, access tokens, session identifiers, and other sensitive values.

# 🗁 Best Practices

* Give each middleware a clear responsibility.
* Use middleware factories for configurable behavior.
* Keep middleware reusable and independent where practical.
* Separate middleware files from route and controller files.
* Register middleware in the correct order.
* Use `next(error)` to forward errors appropriately.
* Validate all untrusted request data.
* Authenticate before performing user-specific authorization.
* Use HTTPS for sensitive credentials.
* Avoid logging secrets or personal data unnecessarily.
* Apply middleware at the appropriate application, router, or route level.
* Keep business logic inside service modules.
* Write unit tests for middleware behavior.

# 🗁 Practical Exercises

* Create a request logging middleware.
* Generate a unique request ID for every request.
* Measure request processing duration.
* Create an authentication middleware.
* Build a role-based authorization middleware.
* Create a middleware factory that checks required headers.
* Implement request validation middleware.
* Extract custom middleware into separate files.
* Compose multiple middleware functions into a route pipeline.
* Create middleware that attaches metadata to the request.
* Test middleware behavior when `next()` is called.
* Test middleware behavior when a response is sent.
* Forward an asynchronous error to an error handler.
* Write unit tests for authentication and validation middleware.

# 🗁 Key Takeaways

* Custom middleware implements application-specific request-processing logic.
* Middleware receives `req`, `res`, and `next`.
* Middleware can inspect and modify request and response objects.
* Authentication and authorization are separate responsibilities.
* Middleware factories create configurable reusable middleware.
* Middleware composition creates ordered request-processing pipelines.
* Middleware can be applied globally, by path, by router, or by route.
* Custom middleware should remain focused and reusable.
* Asynchronous errors must be forwarded or handled appropriately.
* Well-designed middleware improves consistency, maintainability, and separation of concerns.

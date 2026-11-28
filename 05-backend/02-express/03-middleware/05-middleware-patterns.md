# Express.js Middleware Patterns

Middleware is one of the most important architectural features of Express.js. Beyond individual middleware functions, real-world applications use reusable patterns to organize request processing, enforce application rules, improve maintainability, and separate responsibilities.

Understanding middleware patterns helps developers build Express applications that are modular, scalable, secure, and easier to test.

# 🗁 Understanding Middleware Architecture

An Express application processes requests through a sequence of middleware functions.

Each middleware can:

* Execute code.
* Read or modify the request.
* Read or modify the response.
* End the request-response cycle.
* Pass control to the next middleware.
* Forward an error to error-handling middleware.

A typical application pipeline looks like this:

```text
             Incoming Request
                    |
                    v
          Request Logging Middleware
                    |
                    v
          Security Headers Middleware
                    |
                    v
          Body Parsing Middleware
                    |
                    v
          Authentication Middleware
                    |
                    v
          Authorization Middleware
                    |
                    v
              Route Handler
                    |
                    v
             Response Sent
```

Each middleware has a specific responsibility.

This separation makes it easier to understand, maintain, reuse, and test application behavior.

# 🗁 Understanding Single-Responsibility Middleware

A middleware should generally perform one well-defined task.

Avoid combining unrelated responsibilities into one large middleware function.

**Poor approach:**

```javascript
const middleware = (req, res, next) => {
  console.log(req.method, req.originalUrl);

  req.user = {
    id: 1,
    role: "admin",
  };

  res.setHeader("X-Powered-By", "My API");

  if (!req.headers.authorization) {
    return res.status(401).json({
      message: "Unauthorized",
    });
  }

  next();
};
```

This middleware combines logging, user assignment, security headers, and authentication.

**Better approach:**

```javascript
const requestLogger = (req, res, next) => {
  console.log(req.method, req.originalUrl);
  next();
};

const securityHeaders = (req, res, next) => {
  res.setHeader("X-Application", "My API");
  next();
};

const authenticate = (req, res, next) => {
  const authorization = req.headers.authorization;

  if (!authorization) {
    return res.status(401).json({
      message: "Unauthorized",
    });
  }

  next();
};
```

Register them independently:

```javascript
app.use(requestLogger);
app.use(securityHeaders);
app.use(authenticate);
```

Each middleware can now be reused, tested, and maintained independently.

# 🗁 Understanding Middleware Composition

Middleware composition means combining multiple middleware functions into a processing pipeline.

Instead of placing every operation inside one function, responsibilities are composed in a specific order.

Example:

```javascript
const validateContentType = (req, res, next) => {
  if (
    req.method === "POST" &&
    !req.is("application/json")
  ) {
    return res.status(415).json({
      message: "Content-Type must be application/json",
    });
  }

  next();
};

const validateRequestBody = (req, res, next) => {
  if (!req.body || typeof req.body !== "object") {
    return res.status(400).json({
      message: "Invalid request body",
    });
  }

  next();
};

app.post(
  "/users",
  validateContentType,
  validateRequestBody,
  (req, res) => {
    res.status(201).json({
      message: "User request accepted",
      data: req.body,
    });
  }
);
```

The middleware executes in the order in which it is registered for the route.

```text
POST /users
     |
     v
validateContentType
     |
     v
validateRequestBody
     |
     v
Route Handler
     |
     v
HTTP Response
```

If one middleware sends a response or forwards an error, subsequent normal handlers in that route are not executed.

# 🗁 Understanding Global Middleware

Global middleware applies to every request that reaches its position in the application middleware stack.

It is registered using `app.use()`.

Example:

```javascript
const requestLogger = (req, res, next) => {
  console.log({
    method: req.method,
    url: req.originalUrl,
    time: new Date().toISOString(),
  });

  next();
};

app.use(requestLogger);
```

This middleware runs for requests to different endpoints.

```text
GET /users
POST /users
GET /products
DELETE /products/10
```

Global middleware is appropriate for cross-cutting concerns such as:

* Request logging.
* Security headers.
* Body parsing.
* CORS configuration.
* Request ID generation.
* General request instrumentation.

Register global middleware carefully because it affects a broad portion of the application.

# 🗁 Understanding Route-Level Middleware

Route-level middleware applies only to specific routes or groups of routes.

Example:

```javascript
const requireAuthentication = (req, res, next) => {
  if (!req.headers.authorization) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  next();
};

app.get(
  "/profile",
  requireAuthentication,
  (req, res) => {
    res.json({
      message: "Profile information",
    });
  }
);

app.get("/public", (req, res) => {
  res.json({
    message: "Public information",
  });
});
```

The authentication middleware protects `/profile` but does not affect `/public`.

Route-level middleware is useful when different endpoints require different processing rules.

# 🗁 Understanding Router-Level Middleware

Express routers support their own middleware stack.

This allows middleware to be scoped to a specific feature or route group.

Example:

```javascript
import express from "express";

const router = express.Router();

const requestLogger = (req, res, next) => {
  console.log("User API:", req.method, req.originalUrl);
  next();
};

router.use(requestLogger);

router.get("/", (req, res) => {
  res.json({
    message: "User list",
  });
});

router.get("/:id", (req, res) => {
  res.json({
    message: `User ${req.params.id}`,
  });
});

export default router;
```

Mount the router:

```javascript
import userRouter from "./routes/user.routes.js";

app.use("/users", userRouter);
```

The router-level middleware applies to requests handled by this router.

It does not automatically apply to unrelated application routes.

This pattern is particularly useful for modular applications.

# 🗁 Understanding Conditional Middleware

Sometimes middleware should execute only when a particular condition is satisfied.

For example:

* Apply request validation only to write operations.
* Enable additional logging for selected endpoints.
* Require authentication for protected resources.
* Apply rate limits to sensitive operations.

Example:

```javascript
const requireJsonForWriteRequests = (req, res, next) => {
  const writeMethods = ["POST", "PUT", "PATCH"];

  if (
    writeMethods.includes(req.method) &&
    !req.is("application/json")
  ) {
    return res.status(415).json({
      message: "JSON content is required",
    });
  }

  next();
};

app.use(requireJsonForWriteRequests);
```

Conditional middleware allows one middleware function to support multiple request scenarios without duplicating logic.

Keep conditions clear. When a condition becomes complex, consider extracting it into a separate function or using route-level middleware.

# 🗁 Understanding Middleware Factories

A middleware factory is a function that returns a middleware function.

This pattern is useful when middleware behavior depends on configuration.

Example:

```javascript
const requireRole = (requiredRole) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required",
      });
    }

    if (req.user.role !== requiredRole) {
      return res.status(403).json({
        message: "Insufficient permissions",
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
    res.json({
      message: "Welcome, administrator",
    });
  }
);
```

Another example is configurable request logging:

```javascript
const createLogger = (options = {}) => {
  const { includeTimestamp = true } = options;

  return (req, res, next) => {
    const log = {
      method: req.method,
      url: req.originalUrl,
    };

    if (includeTimestamp) {
      log.timestamp = new Date().toISOString();
    }

    console.log(log);

    next();
  };
};

app.use(
  createLogger({
    includeTimestamp: true,
  })
);
```

Middleware factories make middleware reusable without hardcoding behavior.

# 🗁 Understanding Middleware with Shared Configuration

Middleware may need access to shared configuration such as:

* API keys.
* Rate-limit settings.
* Allowed origins.
* Authentication settings.
* Feature flags.

A factory can receive this configuration when the middleware is created.

Example:

```javascript
const createApiKeyMiddleware = ({ apiKey }) => {
  return (req, res, next) => {
    const providedKey = req.headers["x-api-key"];

    if (providedKey !== apiKey) {
      return res.status(401).json({
        message: "Invalid API key",
      });
    }

    next();
  };
};
```

Register it using environment-based configuration:

```javascript
const apiKeyMiddleware = createApiKeyMiddleware({
  apiKey: process.env.API_KEY,
});

app.use("/internal", apiKeyMiddleware);
```

For production applications, validate required configuration at startup and use appropriate secret-management practices.

# 🗁 Understanding Request Context Middleware

Sometimes multiple middleware functions need access to information generated earlier in the request lifecycle.

A common pattern is to attach request-specific context to the request object.

Examples include:

* Request IDs.
* Authenticated user information.
* Request start time.
* Correlation identifiers.
* Tenant information.

Example:

```javascript
import { randomUUID } from "node:crypto";

const requestContext = (req, res, next) => {
  req.context = {
    requestId: randomUUID(),
    startedAt: Date.now(),
  };

  res.setHeader("X-Request-ID", req.context.requestId);

  next();
};
```

Another middleware can access this context:

```javascript
const requestLogger = (req, res, next) => {
  console.log({
    requestId: req.context.requestId,
    method: req.method,
    url: req.originalUrl,
  });

  next();
};
```

Register the context middleware before middleware that depends on it:

```javascript
app.use(requestContext);
app.use(requestLogger);
```

This creates a shared context for a single request without relying on global mutable variables.

For larger TypeScript applications, extend the Express request type to describe custom properties such as `context`.

# 🗁 Understanding Authentication Middleware

Authentication middleware verifies the identity of a requester.

It commonly:

* Extracts credentials.
* Validates a session or token.
* Loads the authenticated user.
* Attaches user information to the request.
* Rejects unauthenticated requests.

Example:

```javascript
const authenticate = async (req, res, next) => {
  try {
    const token = req.headers.authorization
      ?.replace(/^Bearer\s+/i, "");

    if (!token) {
      return res.status(401).json({
        message: "Authentication required",
      });
    }

    const user = await authService.verifyToken(token);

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

This example assumes that `authService.verifyToken()` validates the token and returns a trusted user object.

Authentication middleware should not simply decode a token and assume its contents are trustworthy. Signature verification, expiration validation, issuer and audience checks where applicable, and other token-validation requirements belong in the authentication service.

# 🗁 Understanding Authorization Middleware

Authorization middleware determines whether an authenticated user has permission to perform an action.

Authentication answers:

**Who are you?**

Authorization answers:

**Are you allowed to perform this action?**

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
        message: "Permission denied",
      });
    }

    next();
  };
};
```

Usage:

```javascript
app.delete(
  "/users/:id",
  authenticate,
  authorize("admin"),
  deleteUser
);
```

This pattern supports reusable authorization policies.

For resource-level permissions, checking only a role may not be sufficient. The application may also need to verify whether the user owns the requested resource or has a specific permission.

# 🗁 Understanding Validation Middleware

Validation middleware checks incoming data before it reaches business logic.

It can validate:

* Request body.
* Route parameters.
* Query parameters.
* Headers.
* Content type.
* Required fields.
* Data types and constraints.

Example:

```javascript
const validateUser = (req, res, next) => {
  const { name, email } = req.body;

  if (typeof name !== "string" || !name.trim()) {
    return res.status(400).json({
      message: "Name is required",
    });
  }

  if (
    typeof email !== "string" ||
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
  ) {
    return res.status(400).json({
      message: "A valid email is required",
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
  createUser
);
```

For production applications, schema-validation libraries such as Zod, Joi, or class-validator provide more structured validation and reusable schemas.

Validation middleware should reject invalid input before it reaches business logic.

# 🗁 Understanding Rate-Limiting Middleware

Rate limiting controls how frequently a client can make requests.

It helps protect APIs from excessive traffic, accidental request loops, and certain forms of abuse.

A typical rate-limiting policy may define:

* A request limit.
* A time window.
* A client identification strategy.
* A response when the limit is exceeded.

Example using `express-rate-limit`:

```bash
npm install express-rate-limit
```

```javascript
import { rateLimit } from "express-rate-limit";

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    message: "Too many requests. Try again later.",
  },
});

app.use("/api", apiLimiter);
```

This example limits requests according to the configured policy.

For distributed deployments, use an appropriate shared store so multiple application instances can enforce a coordinated limit.

Also consider trusted proxy configuration when determining client IP addresses behind reverse proxies.

# 🗁 Understanding Response-Time Middleware

Middleware can measure how long a request takes to process.

This is useful for performance monitoring and debugging.

Example:

```javascript
const responseTimeLogger = (req, res, next) => {
  const startedAt = process.hrtime.bigint();

  res.on("finish", () => {
    const duration =
      Number(process.hrtime.bigint() - startedAt) / 1e6;

    console.log({
      method: req.method,
      url: req.originalUrl,
      statusCode: res.statusCode,
      durationMs: duration,
    });
  });

  next();
};
```

The `finish` event is emitted when the response has been sent.

This measures the duration until the response finishes from the server's perspective. It does not measure the complete time experienced by the client, including network transit.

For more advanced observability, use metrics and tracing systems.

# 🗁 Understanding Error-Handling Middleware Patterns

Error-handling middleware centralizes failures from routes and normal middleware.

A common pattern is to forward errors from application layers and process them through one centralized handler.

Example:

```javascript
const errorHandler = (err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message: err.isOperational
      ? err.message
      : "Internal server error",
  });
};
```

Register it after the routes and other normal middleware:

```javascript
app.use(errorHandler);
```

This separates error generation from error presentation.

The error-handling strategy should also distinguish expected application errors from unexpected programming or infrastructure failures.

# 🗁 Understanding Async Middleware Patterns

Asynchronous middleware often performs operations that require waiting for external resources.

Examples:

* Loading a user from a database.
* Verifying an authentication token.
* Checking permissions.
* Retrieving tenant configuration.
* Querying an external service.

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

    req.userRecord = user;

    next();
  } catch (error) {
    next(error);
  }
};
```

Express 5 automatically forwards rejected promises from asynchronous middleware to error-handling middleware.

The explicit `try/catch` pattern shown here is also useful when you need to handle particular failures locally or support Express 4.

Avoid starting asynchronous operations without awaiting or otherwise handling their failures.

# 🗁 Understanding Middleware Order and Dependencies

Middleware execution order is important because middleware may depend on data created by earlier middleware.

For example:

```javascript
app.use(express.json());

app.use(requestContext);

app.use(requestLogger);

app.use(authenticate);

app.use("/api", apiRouter);

app.use(notFoundHandler);

app.use(errorHandler);
```

The order establishes the processing dependencies:

| Order | Middleware | Responsibility |
| --- | --- | --- |
| First | `express.json()` | Parse JSON request bodies |
| Second | `requestContext` | Generate request-specific context |
| Third | `requestLogger` | Log request information |
| Fourth | `authenticate` | Authenticate applicable requests |
| Fifth | `apiRouter` | Handle API routes |
| Sixth | `notFoundHandler` | Handle unmatched requests |
| Last | `errorHandler` | Handle forwarded errors |

A middleware registered too early may not have access to data created by later middleware.

For example, a middleware that reads `req.body` must run after the appropriate body parser.

A middleware that reads `req.user` must run after authentication middleware.

Correct ordering is essential for predictable request processing.

# 🗁 Understanding Middleware Scope and Prefix Matching

The path passed to `app.use()` determines where middleware is mounted.

Example:

```javascript
app.use("/api", apiMiddleware);
```

This middleware applies to requests under the `/api` path prefix, including paths such as:

```text
/api
/api/users
/api/products
/api/orders/10
```

It does not apply to unrelated paths such as:

```text
/admin
/dashboard
```

This is useful for grouping middleware by application area.

Example:

```javascript
app.use("/api", apiRequestLogger);
app.use("/admin", adminAuthentication);
app.use("/public", publicRequestLogger);
```

Middleware scope should be intentional so that security and processing rules are applied to the correct endpoints.

# 🗁 Understanding Reusable Middleware Modules

As an application grows, middleware should be organized into separate modules.

Example project structure:

```text
src/
├── app.js
├── server.js
├── middleware/
│   ├── request-logger.js
│   ├── request-context.js
│   ├── authenticate.js
│   ├── authorize.js
│   ├── validate-request.js
│   ├── not-found.js
│   └── error-handler.js
└── routes/
    ├── user.routes.js
    └── product.routes.js
```

Example middleware module:

**middleware/request-logger.js**

```javascript
const requestLogger = (req, res, next) => {
  console.log({
    method: req.method,
    path: req.originalUrl,
    timestamp: new Date().toISOString(),
  });

  next();
};

export default requestLogger;
```

Import and register it:

**app.js**

```javascript
import express from "express";
import requestLogger from "./middleware/request-logger.js";

const app = express();

app.use(express.json());
app.use(requestLogger);

export default app;
```

This organization keeps application setup clean and middleware independently maintainable.

# 🗁 Understanding a Complete Middleware Pipeline

The following example combines several middleware patterns into one application.

```javascript
import express from "express";
import { randomUUID } from "node:crypto";

const app = express();

// Request context middleware.
const requestContext = (req, res, next) => {
  req.requestId = randomUUID();

  res.setHeader("X-Request-ID", req.requestId);

  next();
};

// Request logging middleware.
const requestLogger = (req, res, next) => {
  console.log({
    requestId: req.requestId,
    method: req.method,
    path: req.originalUrl,
  });

  next();
};

// Authentication middleware.
const authenticate = (req, res, next) => {
  const authorization = req.headers.authorization;

  if (!authorization) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  req.user = {
    id: 1,
    role: "admin",
  };

  next();
};

// Authorization middleware factory.
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user?.role)) {
      return res.status(403).json({
        message: "Permission denied",
      });
    }

    next();
  };
};

// Global middleware.
app.use(express.json());
app.use(requestContext);
app.use(requestLogger);

// Public endpoint.
app.get("/health", (req, res) => {
  res.json({
    status: "ok",
    requestId: req.requestId,
  });
});

// Protected endpoint.
app.get(
  "/admin",
  authenticate,
  authorize("admin"),
  (req, res) => {
    res.json({
      message: "Welcome, administrator",
      user: req.user,
    });
  }
);

// Not-found middleware.
app.use((req, res) => {
  res.status(404).json({
    message: "Route not found",
  });
});

// Error-handling middleware.
app.use((err, req, res, next) => {
  if (res.headersSent) {
    return next(err);
  }

  console.error({
    requestId: req.requestId,
    message: err.message,
  });

  res.status(500).json({
    message: "Internal server error",
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

This example demonstrates:

* Global middleware.
* Request context.
* Request logging.
* Route-level authentication.
* Factory-based authorization.
* Not-found handling.
* Centralized error handling.

The authentication implementation is intentionally simplified for demonstrating middleware composition. A real application must verify credentials through a trusted authentication mechanism rather than assigning a user directly.

# 🗁 Common Middleware Design Mistakes

**Combining too many responsibilities**

Large middleware functions become difficult to understand, test, and reuse.

**Incorrect registration order**

Middleware may execute before required request data or context has been created.

**Forgetting next()**

A middleware that neither sends a response nor calls `next()` leaves the request unresolved.

**Calling next() multiple times**

Calling `next()` repeatedly can cause unexpected execution and response errors.

**Ignoring asynchronous errors**

Rejected promises and asynchronous callback failures must reach Express error handling.

**Applying authentication globally without considering public routes**

Global authentication can unintentionally block health checks, public endpoints, or other routes that should remain accessible.

**Trusting client-provided identity information**

User identity and authorization decisions must come from verified server-side authentication data, not arbitrary request fields.

**Duplicating middleware logic**

Repeated validation, logging, or authentication logic should be extracted into reusable middleware.

**Ignoring middleware dependencies**

A middleware that depends on `req.body`, `req.user`, or request context must execute after the middleware that creates that information.

# 🗁 Best Practices

* Follow the single-responsibility principle.
* Keep middleware functions small and focused.
* Use middleware composition to create readable request pipelines.
* Separate global, router-level, and route-level middleware.
* Use middleware factories for configurable behavior.
* Share request-specific information through request context.
* Register middleware in a deliberate order.
* Keep authentication and authorization separate.
* Validate untrusted input before business logic executes.
* Use centralized error handling.
* Handle asynchronous failures correctly.
* Extract reusable middleware into independent modules.
* Avoid unnecessary global middleware.
* Test middleware independently and through integration tests.
* Use structured logging and request IDs for production observability.
* Document middleware dependencies and expected behavior.

# 🗁 Practical Exercises

* Create a reusable request logger.
* Build a middleware factory that accepts configuration.
* Generate a unique request ID for every request.
* Create global middleware and compare it with route-level middleware.
* Build router-level logging middleware.
* Implement authentication middleware.
* Implement role-based authorization middleware.
* Create reusable request-validation middleware.
* Add rate limiting to an API.
* Measure request processing time.
* Build centralized error-handling middleware.
* Organize middleware into separate modules.
* Create a complete middleware pipeline for a REST API.
* Write tests for middleware that calls `next()`, sends a response, and forwards an error.

# 🗁 Key Takeaways

* Middleware patterns provide reusable ways to organize request processing.
* Single-responsibility middleware keeps application logic maintainable.
* Middleware composition creates predictable request pipelines.
* Global middleware applies broadly, while route-level and router-level middleware have narrower scopes.
* Middleware factories allow configurable and reusable behavior.
* Request context provides a way to share request-specific information.
* Authentication verifies identity, while authorization checks permissions.
* Validation middleware protects application boundaries.
* Middleware registration order determines execution behavior.
* Async middleware must correctly forward failures.
* Reusable middleware modules help maintain clean application architecture.
* A well-designed middleware pipeline improves security, consistency, testability, and scalability.

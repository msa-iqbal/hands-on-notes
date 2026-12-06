# Secure Error Handling

Secure error handling is the practice of detecting, processing, logging, and responding to application errors without exposing sensitive information or creating additional security vulnerabilities.

Errors are inevitable in software systems. They can occur because of invalid input, database failures, network interruptions, authentication problems, unavailable services, programming defects, or unexpected system conditions.

How an application handles these errors directly affects its security, reliability, and maintainability.

A secure application should provide useful information to legitimate users while keeping internal implementation details protected.

# 🗁 What Is Secure Error Handling?

Secure error handling ensures that application failures do not reveal sensitive internal information or allow attackers to exploit unexpected application behavior.

Consider an application that exposes this error:

```text
Database connection failed.

Host: 192.168.1.50
Username: admin
Password: my-secret-password
Database: production
File: /var/www/app/config/database.js
Stack trace:
...
```

This response reveals infrastructure information and potentially sensitive credentials.

A safer response is:

```json
{
  "success": false,
  "message": "An internal server error occurred.",
  "code": "INTERNAL_SERVER_ERROR"
}
```

Detailed diagnostic information should be recorded in protected server-side logs rather than returned to the client.

# 🗁 Why Error Handling Matters for Security

Improper error handling can expose information that helps attackers understand application internals.

Common risks include:

* Information disclosure through stack traces.
* Exposure of database queries and schema details.
* Leakage of credentials, API keys, or access tokens.
* Revealing internal file paths and server configurations.
* Account enumeration through different authentication errors.
* Inconsistent authorization behavior.
* Denial of service caused by unhandled exceptions.
* Accidental disclosure of personal or confidential data in logs.

# 🗁 Information Disclosure Through Error Messages

Detailed error messages can reveal implementation details.

Unsafe example:

```javascript
app.get("/users/:id", async (req, res) => {
  try {
    const user = await database.findUser(req.params.id);

    res.json(user);
  } catch (error) {
    res.status(500).send(error.stack);
  }
});
```

Returning `error.stack` exposes internal application details.

Safer implementation:

```javascript
app.get("/users/:id", async (req, res) => {
  try {
    const user = await database.findUser(req.params.id);

    if (!user) {
      return res.status(404).json({
        success: false,
        message: "User not found"
      });
    }

    res.json(user);
  } catch (error) {
    console.error("Failed to retrieve user", error);

    res.status(500).json({
      success: false,
      message: "An internal server error occurred."
    });
  }
});
```

The client receives a controlled response, while the server retains diagnostic information.

# 🗁 Centralized Error Handling

Centralized error handling provides a consistent mechanism for processing application failures.

Without centralized handling, individual routes may return different response formats, expose sensitive details, or forget to handle exceptions.

An Express application can use a dedicated error-handling middleware.

```typescript
import express, {
  Request,
  Response,
  NextFunction
} from "express";

const app = express();

class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string
  ) {
    super(message);
    this.name = "AppError";
  }
}

app.get("/example", (req, res, next) => {
  next(
    new AppError(
      400,
      "INVALID_REQUEST",
      "The request is invalid."
    )
  );
});

app.use(
  (
    error: unknown,
    req: Request,
    res: Response,
    next: NextFunction
  ) => {
    if (res.headersSent) {
      return next(error);
    }

    if (error instanceof AppError) {
      return res.status(error.statusCode).json({
        success: false,
        code: error.code,
        message: error.message
      });
    }

    console.error("Unexpected application error", error);

    return res.status(500).json({
      success: false,
      code: "INTERNAL_SERVER_ERROR",
      message: "An internal server error occurred."
    });
  }
);
```

Important considerations:

* Use controlled application error classes.
* Keep internal errors separate from public API errors.
* Never return raw exception messages from unknown errors.
* Check whether response headers have already been sent.
* Delegate errors when Express can no longer safely handle the response.
* Ensure the error middleware is registered after application routes.

# 🗁 Operational and Programming Errors

Not all errors should be handled identically.

Two useful categories are operational errors and programming errors.

| Category | Description | Example |
|---|---|---|
| Operational error | Expected failure during normal operation | Database timeout |
| Programming error | Unexpected defect in application logic | Accessing a property of `undefined` |
| Validation error | Input does not satisfy requirements | Invalid email format |
| Authorization error | Requested operation is not permitted | Insufficient permissions |
| Dependency error | External component fails | Payment provider unavailable |

Operational errors should generally be handled through controlled application logic.

Programming errors should be investigated and corrected. An application experiencing an unknown or corrupted runtime state may need to terminate and restart under a process supervisor rather than continue operating unpredictably.

# 🗁 Authentication Error Handling

Authentication responses can unintentionally reveal whether an account exists.

Unsafe examples:

```text
Email address does not exist.
```

```text
Incorrect password.
```

These different responses can enable account enumeration.

A more consistent response is:

```text
Invalid email address or password.
```

Example:

```typescript
app.post("/login", async (req, res) => {
  const { email, password } = req.body;

  const user = await findUserByEmail(email);

  if (!user) {
    return res.status(401).json({
      success: false,
      message: "Invalid email address or password."
    });
  }

  const passwordMatches = await verifyPassword(
    password,
    user.passwordHash
  );

  if (!passwordMatches) {
    return res.status(401).json({
      success: false,
      message: "Invalid email address or password."
    });
  }

  return res.json({
    success: true,
    message: "Authentication successful."
  });
});
```

For stronger consistency, consider timing differences, rate limiting, and uniform processing paths. A generic message alone does not prevent account enumeration through timing or other observable differences.

# 🗁 Database Error Handling

Database errors can reveal sensitive information, including:

* Table and column names.
* SQL statements.
* Database server versions.
* Internal connection details.
* Database usernames and credentials.

Unsafe example:

```typescript
try {
  await database.query(
    "SELECT * FROM users WHERE id = $1",
    [userId]
  );
} catch (error) {
  res.status(500).json({
    error: String(error)
  });
}
```

Safer implementation:

```typescript
try {
  const result = await database.query(
    "SELECT id, name FROM users WHERE id = $1",
    [userId]
  );

  res.json(result.rows);
} catch (error) {
  logger.error("Database operation failed", {
    operation: "get-user",
    error
  });

  res.status(500).json({
    success: false,
    message: "Unable to retrieve user information."
  });
}
```

Additional practices:

* Use parameterized SQL queries.
* Do not expose database exceptions to clients.
* Avoid logging connection strings containing credentials.
* Handle connection timeouts and unavailable database services.
* Use transaction rollback when an operation fails.
* Avoid returning database records that the caller is not authorized to access.

# 🗁 Async Error Handling in Node.js

Asynchronous operations can fail independently of the synchronous execution flow.

Unhandled promise rejections and uncaught exceptions can cause unpredictable application behavior.

Example using an asynchronous Express route:

```typescript
app.get("/users", async (req, res, next) => {
  try {
    const users = await userService.findAll();

    res.json(users);
  } catch (error) {
    next(error);
  }
});
```

A reusable wrapper can simplify error propagation:

```typescript
import {
  Request,
  Response,
  NextFunction,
  RequestHandler
} from "express";

function asyncHandler(
  handler: RequestHandler
): RequestHandler {
  return (req, res, next) => {
    Promise.resolve(
      handler(req, res, next)
    ).catch(next);
  };
}
```

Usage:

```typescript
app.get(
  "/users",
  asyncHandler(async (req, res) => {
    const users = await userService.findAll();

    res.json(users);
  })
);
```

Express 5 automatically forwards rejected promises from asynchronous route handlers to error middleware. For Express 4, use explicit `try/catch` or a compatible wrapper.

# 🗁 Handling Uncaught Exceptions

An uncaught exception indicates that an error escaped the application's normal error-handling flow.

A process-level handler can record the failure:

```typescript
process.on("uncaughtException", (error) => {
  logger.fatal("Uncaught exception", {
    error
  });

  process.exit(1);
});
```

Do not assume the application can safely continue after an uncaught exception. Its internal state may be inconsistent.

For production systems:

1. Record the failure through a protected logging mechanism.
2. Perform only minimal necessary cleanup.
3. Terminate the process.
4. Let a process manager or orchestrator restart it.
5. Investigate the underlying defect.

Similarly, unhandled promise rejections should be treated as serious application failures and handled through explicit promise rejection paths.

# 🗁 Error Logging and Sensitive Data

Server-side logging is essential for troubleshooting, incident investigation, and security monitoring.

However, logs themselves can become a source of sensitive information disclosure.

Avoid logging:

* Plaintext passwords.
* Authentication tokens.
* Session identifiers.
* API keys and private keys.
* Full payment card details.
* Sensitive personal information.
* Database connection credentials.

Unsafe example:

```typescript
logger.error("Login failed", {
  email,
  password,
  accessToken
});
```

Safer example:

```typescript
logger.warn("Authentication failed", {
  userId: user?.id,
  event: "LOGIN_FAILED",
  requestId: req.requestId
});
```

Use structured logging, access controls, retention policies, and appropriate redaction.

# 🗁 Error Response Design

A consistent error response makes APIs easier to consume and maintain.

Example response structure:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The supplied request data is invalid.",
    "details": [
      {
        "field": "email",
        "message": "A valid email address is required."
      }
    ]
  },
  "requestId": "req-123456"
}
```

The `requestId` allows developers to correlate a client-visible error with protected server-side logs.

Do not include internal stack traces, SQL statements, secret values, or infrastructure details in the public response.

# 🗁 HTTP Status Codes for Error Handling

Use appropriate HTTP status codes to communicate the nature of a failure.

| Status | Meaning | Typical usage |
|---|---|---|
| 400 | Bad Request | Malformed request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated caller lacks permission |
| 404 | Not Found | Requested resource does not exist |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Resource state conflict |
| 413 | Content Too Large | Request body exceeds allowed size |
| 415 | Unsupported Media Type | Unsupported request content type |
| 422 | Unprocessable Content | Semantically invalid input |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected application failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Temporary service unavailability |
| 504 | Gateway Timeout | Upstream service timeout |

Avoid returning `200 OK` for failed operations simply because the server successfully generated an error response.

# 🗁 Error Handling Architecture

A typical application error-handling architecture separates error detection, classification, logging, and response generation.

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Route or Controller"]
    B --> C["Business Logic"]
    C --> D{"Operation Successful?"}
    D -->|"Yes"| E["Return Success Response"]
    D -->|"No"| F["Propagate Error"]
    F --> G["Central Error Middleware"]
    G --> H["Classify Error"]
    H --> I["Record Protected Diagnostic Log"]
    I --> J["Build Safe Error Response"]
    J --> K["Return HTTP Error Status"]
```

This separation makes the application easier to maintain and reduces inconsistent error responses.

# 🗁 Testing Error Handling

Error handling should be tested just like normal application functionality.

Important test scenarios include:

* Invalid request parameters.
* Missing required fields.
* Invalid authentication credentials.
* Insufficient permissions.
* Database connection failures.
* Database query failures.
* External API timeouts.
* Unexpected exceptions.
* Malformed JSON requests.
* Oversized request bodies.
* Rate-limit violations.
* Sensitive information exposure.

Example using Vitest and Supertest:

```typescript
import request from "supertest";
import { describe, expect, it } from "vitest";
import app from "../src/app";

describe("Error handling", () => {
  it("returns a controlled internal server error", async () => {
    const response = await request(app)
      .get("/test/internal-error");

    expect(response.status).toBe(500);

    expect(response.body).toMatchObject({
      success: false,
      code: "INTERNAL_SERVER_ERROR"
    });

    expect(response.body).not.toHaveProperty("stack");
  });

  it("returns a validation error for invalid input", async () => {
    const response = await request(app)
      .post("/users")
      .send({
        email: "invalid-email"
      });

    expect(response.status).toBe(400);

    expect(response.body.success).toBe(false);
  });
});
```

The test routes should be available only in a controlled test environment.

# 🗁 Secure Error Handling Best Practices

1. Implement centralized error-handling middleware.
2. Return consistent and controlled error responses.
3. Never expose stack traces in production responses.
4. Keep credentials and sensitive values out of logs.
5. Use appropriate HTTP status codes.
6. Validate and classify application errors.
7. Handle asynchronous failures explicitly.
8. Treat uncaught exceptions as process-level failures.
9. Avoid account enumeration through authentication errors.
10. Protect diagnostic logs with access controls.
11. Use request IDs to correlate errors across services.
12. Test failure scenarios as part of automated testing.
13. Monitor repeated failures and suspicious error patterns.
14. Avoid revealing internal infrastructure details.
15. Ensure error-handling logic does not bypass authorization or transaction controls.

# 🗁 Key Takeaways

* Secure error handling protects internal application information.
* Client-facing errors should be informative but not expose implementation details.
* Centralized error middleware provides consistent response behavior.
* Operational errors and programming errors require different handling strategies.
* Sensitive information must be excluded from public responses and protected in logs.
* Uncaught exceptions should not leave an application running in an unreliable state.
* Error handling is part of application security, reliability, and observability.

A well-designed error-handling system makes failures predictable, limits information disclosure, and provides developers with the diagnostic information needed to maintain reliable software.

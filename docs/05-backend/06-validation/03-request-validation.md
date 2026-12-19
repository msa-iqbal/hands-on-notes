# Request Validation

Request validation is the process of checking an incoming HTTP request to ensure that its components satisfy the API's expected contract before the request reaches application business logic.

An HTTP request contains several components:

* HTTP method.
* URL path.
* Route parameters.
* Query parameters.
* Request headers.
* Cookies.
* Request body.
* Uploaded files.

Each component can contain client-controlled data that needs appropriate validation.

For example:

```http
POST /api/users/123/orders?page=1
Content-Type: application/json
Authorization: Bearer <token>
```

Request body:

```json
{
  "productId": "product-101",
  "quantity": 2
}
```

The backend may need to validate:

* The HTTP method is supported.
* The route parameter `123` has a valid identifier format.
* The query parameter `page` is a positive integer.
* The content type is supported.
* The authorization credentials are valid.
* The request body contains the expected properties.
* `productId` has the expected format.
* `quantity` is a positive integer.
* The request does not contain unexpected properties.

Request validation establishes a reliable boundary between external HTTP requests and internal application logic.

# 🗁 Request Validation vs Input Validation

These concepts are closely related, but they have different scopes.

**Input validation** focuses on checking individual values and data structures.

Examples:

* Is an email address valid?
* Is an age a positive integer?
* Is a username within the allowed length?
* Does an array contain valid elements?

**Request validation** focuses on validating the complete HTTP request and its different components.

Examples:

* Is the request body valid?
* Are route parameters valid?
* Are query parameters supported?
* Is the content type acceptable?
* Are required headers present?
* Is the request method supported?

| Input validation | Request validation |
| --- | --- |
| Focuses on data values | Focuses on HTTP request components |
| Checks types and constraints | Checks body, params, query, headers, and more |
| Can be used outside HTTP | Primarily applies to HTTP APIs |
| Part of request validation | Combines multiple validation concerns |

Request validation uses input validation as one of its core mechanisms.

# 🗁 HTTP Request Components

Understanding the structure of an HTTP request helps determine what needs validation.

Example:

```http
PATCH /api/users/123?notify=true HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer token-value
Accept: application/json
```

Body:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

The components have different responsibilities.

| Component | Example | Validation concern |
| --- | --- | --- |
| Method | `PATCH` | Supported operation |
| Path | `/api/users/123` | Expected route |
| Route parameter | `123` | Identifier format |
| Query parameter | `notify=true` | Type and allowed value |
| Content-Type | `application/json` | Supported request format |
| Authorization | `Bearer token-value` | Credential verification |
| Accept | `application/json` | Supported response format |
| Body | JSON object | Schema and field constraints |

Not every request needs every component. Validation requirements should match the endpoint's documented contract.

# 🗁 Validating Request Bodies

The request body usually contains data submitted by the client.

Example:

```http
POST /api/users
Content-Type: application/json
```

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25
}
```

An Express application must parse JSON before accessing `req.body`.

```javascript
import express from "express";

const app = express();

app.use(express.json());
```

Create a schema:

```javascript
import { z } from "zod";

export const createUserSchema = z.strictObject({
  name: z.string().trim().min(2).max(100),
  email: z.email(),
  age: z.number().int().min(18).max(120),
});
```

Validate the request:

```javascript
app.post("/api/users", (req, res) => {
  const result = createUserSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      message: "Invalid request body",
      errors: result.error.issues,
    });
  }

  const userData = result.data;

  res.status(201).json({
    message: "User data is valid",
    data: userData,
  });
});
```

The route should use `result.data`, not the original `req.body`, because the parsed result represents the validated data.

# 🗁 Validating Route Parameters

Route parameters identify resources or specify values within a URL path.

Example:

```text
GET /api/users/123
```

Express route:

```javascript
app.get("/api/users/:id", (req, res) => {
  console.log(req.params.id);
});
```

Route parameters are generally represented as strings.

A numeric identifier schema:

```javascript
import { z } from "zod";

const userIdSchema = z.string().regex(/^[1-9]\d*$/);
```

Validate the parameter:

```javascript
app.get("/api/users/:id", (req, res) => {
  const result = userIdSchema.safeParse(req.params.id);

  if (!result.success) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  const userId = Number(result.data);

  res.json({
    userId,
  });
});
```

For database identifiers, use the appropriate validation strategy.

Examples:

* Numeric database IDs.
* UUIDs.
* MongoDB ObjectIds.
* Application-generated identifiers.

A value having the correct format does not establish that the resource exists or that the current user can access it. Those are separate application checks.

# 🗁 Validating Query Parameters

Query parameters are commonly used for filtering, pagination, sorting, and searching.

Example:

```text
GET /api/products?page=2&limit=20&sort=price
```

Express:

```javascript
app.get("/api/products", (req, res) => {
  console.log(req.query);
});
```

Query values are generally strings, and repeated query parameters may be represented as arrays depending on the query parser.

Create a schema:

```javascript
import { z } from "zod";

const productQuerySchema = z.strictObject({
  page: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number),

  limit: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number)
    .pipe(z.number().int().max(100)),

  sort: z.enum([
    "name",
    "price",
    "createdAt",
  ]),
});
```

Validate:

```javascript
app.get("/api/products", (req, res) => {
  const result = productQuerySchema.safeParse(req.query);

  if (!result.success) {
    return res.status(400).json({
      message: "Invalid query parameters",
      errors: result.error.issues,
    });
  }

  const { page, limit, sort } = result.data;

  res.json({
    page,
    limit,
    sort,
  });
});
```

The schema ensures that:

* `page` is a positive integer string.
* `limit` is a positive integer no greater than 100.
* `sort` contains an allowed value.

Query validation is particularly important because query parameters frequently influence database queries and resource consumption.

# 🗁 Validating Request Headers

HTTP headers provide metadata about requests.

Examples:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer token-value
X-Request-ID: request-123
```

Headers should be validated according to their purpose.

Common validation requirements include:

* Supported content types.
* Supported response formats.
* Required custom headers.
* Request identifier formats.
* Authentication credentials.
* Maximum header sizes.

For example, an endpoint expecting JSON can check the content type:

```javascript
app.post("/api/users", (req, res, next) => {
  if (!req.is("application/json")) {
    return res.status(415).json({
      message: "Content-Type must be application/json",
    });
  }

  next();
});
```

The `415 Unsupported Media Type` status code indicates that the request representation uses an unsupported media type.

Authentication headers require more than string validation.

A token must be verified through the application's authentication mechanism, including signature and relevant claim checks when applicable.

Never treat a syntactically valid bearer token as automatically authenticated.

# 🗁 Validating Cookies

Cookies are commonly used for:

* Session identifiers.
* Authentication state.
* User preferences.
* Temporary application state.

Example:

```http
Cookie: session_id=abc123
```

Express applications can use cookie parsing middleware:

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
app.get("/api/profile", (req, res) => {
  const sessionId = req.cookies.session_id;

  res.json({
    hasSessionCookie: Boolean(sessionId),
  });
});
```

Cookie validation depends on the cookie's purpose.

For session cookies:

* Check that the session identifier has the expected format.
* Verify that the session exists.
* Check expiration and revocation.
* Associate the session with the correct user.
* Apply appropriate cookie security attributes.

Important cookie attributes include:

* `HttpOnly`.
* `Secure`.
* `SameSite`.
* `Path`.
* `Domain`.
* `Max-Age` or `Expires`.

A cookie value is client-controlled. The server must verify the associated session or signed data rather than trusting the value itself.

# 🗁 Validating Content Types

The `Content-Type` header describes the representation format of the request body.

Common content types include:

| Content type | Typical use |
| --- | --- |
| `application/json` | JSON API requests |
| `application/x-www-form-urlencoded` | HTML form submissions |
| `multipart/form-data` | File uploads and form fields |
| `text/plain` | Plain text |
| `application/xml` | XML-based APIs |

An endpoint should accept only the formats it actually supports.

Example:

```javascript
app.post("/api/users", (req, res, next) => {
  if (!req.is("application/json")) {
    return res.status(415).json({
      message: "Unsupported media type",
    });
  }

  next();
});
```

Content-type validation does not prove that the body is valid JSON or that its contents are safe.

The body parser and schema validator must still process the data.

# 🗁 Validating HTTP Methods

An API should expose only the HTTP methods required by its contract.

For example:

```text
GET    /api/users
POST   /api/users
GET    /api/users/:id
PATCH  /api/users/:id
DELETE /api/users/:id
```

An unsupported method should not accidentally execute another operation.

Express:

```javascript
app.get("/api/users", getUsers);
app.post("/api/users", createUser);
app.patch("/api/users/:id", updateUser);
app.delete("/api/users/:id", deleteUser);
```

Express does not automatically provide a custom `405 Method Not Allowed` response for every unsupported method. Applications that require this behavior should implement it deliberately.

Example:

```javascript
app.all("/api/users", (req, res) => {
  res.set("Allow", "GET, POST");

  res.status(405).json({
    message: "Method not allowed",
  });
});
```

For resource-specific routes, configure the appropriate methods and allowed-method responses separately.

# 🗁 Validating Request Size

Requests should have size limits to prevent excessive resource consumption.

For JSON bodies:

```javascript
app.use(
  express.json({
    limit: "100kb",
  })
);
```

For URL-encoded forms:

```javascript
app.use(
  express.urlencoded({
    extended: true,
    limit: "100kb",
  })
);
```

The appropriate limit depends on the endpoint.

Additional limits may be necessary for:

* Number of array elements.
* Maximum string length.
* Maximum nesting depth.
* File upload size.
* Number of uploaded files.
* Request processing time.

Large file uploads should use dedicated upload middleware with explicit limits.

# 🗁 Reusable Request Validation Middleware

Validation logic should not be duplicated across every route.

A reusable middleware can validate multiple request components.

Create:

`src/middleware/validate-request.js`

```javascript
export function validateRequest(schemas) {
  return (req, res, next) => {
    const sources = {
      body: req.body,
      params: req.params,
      query: req.query,
    };

    const validated = {};
    const errors = [];

    for (const [source, schema] of Object.entries(schemas)) {
      const result = schema.safeParse(sources[source]);

      if (!result.success) {
        errors.push(
          ...result.error.issues.map((issue) => ({
            source,
            field: issue.path.join("."),
            message: issue.message,
            code: issue.code,
          }))
        );
      } else {
        validated[source] = result.data;
      }
    }

    if (errors.length > 0) {
      return res.status(400).json({
        message: "Request validation failed",
        errors,
      });
    }

    req.validated = validated;

    next();
  };
}
```

This middleware:

* Receives schemas for selected request components.
* Validates each component.
* Collects validation errors.
* Stops processing when validation fails.
* Stores parsed values on `req.validated`.
* Calls `next()` when validation succeeds.

Create schemas:

`src/schemas/user.schema.js`

```javascript
import { z } from "zod";

export const userIdSchema = z.strictObject({
  id: z.string().regex(/^[1-9]\d*$/),
});

export const createUserSchema = z.strictObject({
  name: z.string().trim().min(2).max(100),
  email: z.email(),
  age: z.number().int().min(18).max(120),
});

export const paginationSchema = z.strictObject({
  page: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number),

  limit: z.string()
    .regex(/^[1-9]\d*$/)
    .transform(Number)
    .pipe(z.number().int().max(100)),
});
```

Use the middleware:

```javascript
import express from "express";

import { validateRequest } from "../middleware/validate-request.js";

import {
  userIdSchema,
  createUserSchema,
  paginationSchema,
} from "../schemas/user.schema.js";

const router = express.Router();

router.post(
  "/",
  validateRequest({
    body: createUserSchema,
  }),
  async (req, res) => {
    const userData = req.validated.body;

    res.status(201).json({
      message: "User created",
      data: userData,
    });
  }
);

router.get(
  "/:id",
  validateRequest({
    params: userIdSchema,
    query: paginationSchema,
  }),
  async (req, res) => {
    const { id } = req.validated.params;
    const { page, limit } = req.validated.query;

    res.json({
      id,
      page,
      limit,
    });
  }
);

export default router;
```

This design keeps route handlers focused on application operations instead of repeatedly checking request structures.

# 🗁 Request Validation and Middleware Order

Express middleware executes in the order in which it is registered.

The order matters because some middleware depends on earlier middleware.

A typical application setup:

```javascript
import express from "express";
import cookieParser from "cookie-parser";

const app = express();

app.use(express.json({
  limit: "100kb",
}));

app.use(express.urlencoded({
  extended: true,
  limit: "100kb",
}));

app.use(cookieParser());

// Authentication and API routes follow.
```

A simplified request flow:

```text
Incoming HTTP Request
        |
        v
Request Parsing
        |
        v
General Request Checks
        |
        v
Authentication
        |
        v
Request Validation
        |
        v
Authorization
        |
        v
Business Logic
        |
        v
Database Operations
        |
        v
Response
```

This is an illustrative flow, not a universal middleware order.

Some endpoints must validate certain fields before authentication, while others should authenticate early to avoid exposing protected resources. Authentication, authorization, and validation should be ordered according to security requirements.

The essential rule is that no protected operation should execute without the required validation and authorization checks.

# 🗁 Authentication vs Request Validation

Authentication and request validation solve different problems.

**Request validation** determines whether the request data satisfies the expected contract.

**Authentication** determines whether the requester has presented valid credentials.

For example:

```http
GET /api/profile
Authorization: Bearer invalid-token
```

The URL may be valid, and the headers may have the expected structure, but the token is invalid.

A request can therefore pass structural validation and still fail authentication.

Similarly, an authenticated user can submit an invalid request body.

Both concerns must be handled independently.

# 🗁 Authorization and Resource Validation

A valid request does not necessarily mean the requested operation is permitted.

Consider:

```http
PATCH /api/users/123
Authorization: Bearer valid-token
```

The route parameter may have the correct format, and the token may be valid.

However, the authenticated user may not have permission to modify user `123`.

The backend must check:

* Whether the requested resource exists.
* Whether the authenticated user owns the resource or has the required permission.
* Whether the requested operation is allowed.
* Whether the resource is in a state that permits the operation.

This is authorization and business-rule enforcement, not merely schema validation.

# 🗁 HTTP Status Codes for Request Validation

Use HTTP status codes consistently.

| Status | Meaning | Example |
| --- | --- | --- |
| `400 Bad Request` | Request is malformed or invalid | Invalid query parameter |
| `401 Unauthorized` | Authentication is required or invalid | Missing or invalid token |
| `403 Forbidden` | Requester lacks permission | User cannot modify another account |
| `404 Not Found` | Requested resource does not exist or is intentionally concealed | Unknown user |
| `405 Method Not Allowed` | HTTP method is unsupported for the resource | DELETE not supported |
| `413 Content Too Large` | Request body exceeds configured limits | Oversized JSON payload |
| `415 Unsupported Media Type` | Unsupported request content type | XML sent to JSON-only endpoint |
| `422 Unprocessable Content` | Request content violates application rules | Valid JSON with invalid field values |

The distinction between `400` and `422` depends on the API's error convention.

The important part is to document and apply that convention consistently.

# 🗁 Error Handling for Request Validation

Request validation errors should produce a predictable response format.

Example:

```json
{
  "message": "Request validation failed",
  "errors": [
    {
      "source": "body",
      "field": "email",
      "code": "invalid_format",
      "message": "Invalid email address"
    },
    {
      "source": "query",
      "field": "limit",
      "code": "invalid_value",
      "message": "Limit must be a positive integer"
    }
  ]
}
```

A consistent error structure helps frontend applications display useful feedback.

It also makes API integration easier because clients do not need to handle a different error format for every endpoint.

Avoid returning:

* Passwords.
* Authentication tokens.
* Internal stack traces.
* Database errors.
* Sensitive request values.
* Internal server configuration.

# 🗁 Request Validation Testing

Request validation should be tested at both middleware and integration levels.

**Middleware tests**

Verify that:

* Valid request components pass.
* Invalid components produce errors.
* Missing required values are rejected.
* Optional values are handled correctly.
* Unknown properties follow the configured policy.
* Parsed values are available to downstream handlers.
* `next()` is not called when validation fails.

**Integration tests**

Verify actual HTTP behavior.

Example using Vitest and Supertest:

```javascript
import request from "supertest";
import { describe, it, expect } from "vitest";

import app from "../src/app.js";

describe("POST /api/users", () => {
  it("accepts valid request data", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "Muhammad",
        email: "muhammad@example.com",
        age: 25,
      });

    expect(response.status).toBe(201);
  });

  it("rejects invalid request data", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "",
        email: "invalid",
        age: 15,
      });

    expect(response.status).toBe(400);

    expect(response.body.message).toBe(
      "Request validation failed"
    );
  });
});
```

Additional test cases should cover:

* Missing request body.
* Malformed JSON.
* Unsupported content type.
* Invalid route identifiers.
* Invalid query parameters.
* Repeated query parameters.
* Missing required headers.
* Oversized request bodies.
* Invalid cookies.
* Unexpected request properties.
* Invalid authentication credentials.
* Authenticated users without the required permissions.

# 🗁 Common Request Validation Mistakes

* Validating only the request body.
* Trusting query parameters because they come from the URL.
* Assuming route parameters are numeric.
* Treating content-type validation as body validation.
* Assuming a valid token format proves authentication.
* Using raw request objects in database operations.
* Ignoring repeated query parameters.
* Allowing unrestricted pagination limits.
* Forgetting request size limits.
* Confusing authentication with authorization.
* Treating a valid identifier format as proof that a resource exists.
* Returning inconsistent error structures.
* Running business logic before required validation completes.
* Repeating validation logic in every controller.

# 🗁 Request Validation Best Practices

* Define an explicit contract for every API endpoint.
* Validate request bodies, route parameters, and query parameters.
* Validate relevant headers and cookies.
* Use schema validation for structured data.
* Keep parsing and validation middleware reusable.
* Store parsed values separately from raw request data.
* Apply request body and upload size limits.
* Restrict pagination, sorting, and filtering parameters.
* Verify authentication credentials independently.
* Enforce authorization before protected operations.
* Keep business validation in the service layer.
* Use consistent HTTP status codes and error formats.
* Test malformed requests and security-sensitive edge cases.
* Avoid exposing sensitive data in validation errors.

# 🗁 Key Takeaways

* Request validation checks the complete HTTP request against the API contract.
* HTTP requests contain multiple independently validated components.
* Request bodies, route parameters, and query parameters are common validation targets.
* Headers and cookies also require appropriate checks.
* Content-type validation and body validation are separate concerns.
* Reusable middleware reduces duplication.
* Authentication and authorization are separate from request validation.
* Validated and parsed values should be used by downstream application logic.
* Request size limits help protect server resources.
* Consistent error responses improve API usability and maintainability.

# 🗁 Practical Exercises

* Create a user API with Express.
* Validate request bodies using Zod.
* Validate numeric route parameters.
* Validate UUID-based resource identifiers.
* Validate pagination and sorting query parameters.
* Validate boolean query parameters.
* Check supported request content types.
* Add cookie parsing and session validation.
* Create reusable request validation middleware.
* Validate multiple request components in one middleware.
* Return consistent validation errors.
* Add request body size limits.
* Implement a `405 Method Not Allowed` response for unsupported methods.
* Separate request validation from authentication and authorization.
* Write integration tests for malformed and invalid requests.
* Verify that invalid requests never reach protected business operations.

# 🗁 Further Reading

* [Express — Middleware](https://expressjs.com/en/guide/using-middleware.html)
* [Express — API Reference](https://expressjs.com/en/5x/api.html)
* [Zod Documentation](https://zod.dev/)
* [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
* [MDN — HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [OWASP — Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [OWASP — REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

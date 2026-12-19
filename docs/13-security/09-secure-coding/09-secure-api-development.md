# Secure API Development

Secure API development is the practice of designing, implementing, testing, and maintaining application programming interfaces (APIs) to protect data, enforce access controls, prevent abuse, and reduce security vulnerabilities.

APIs expose application functionality and data to clients, third-party services, mobile applications, and other systems. Because they create direct communication paths into backend services, insecure APIs can expose sensitive information or allow unauthorized operations.

Common API security risks include:

* Broken authentication.
* Broken object-level authorization (BOLA).
* Broken function-level authorization (BFLA).
* Excessive data exposure.
* Mass assignment.
* Injection attacks.
* Unrestricted resource consumption.
* Server-side request forgery (SSRF).
* Insecure configuration.
* Insufficient logging and monitoring.

Secure API development requires security controls at every layer, including routing, authentication, authorization, validation, business logic, data access, and infrastructure.

# 🗁 Secure API Design Principles

A secure API should follow these principles:

### 🖆 Authentication

Authentication verifies the identity of a client or user.

Common authentication mechanisms include:

* Session-based authentication.
* API keys.
* OAuth 2.0 access tokens.
* OpenID Connect authentication.
* Mutual TLS.
* Service-to-service credentials.

Authentication answers:

**Who is making this request?**

### 🖆 Authorization

Authorization determines whether an authenticated identity can perform a specific operation on a particular resource.

Examples:

* A user can view their own profile.
* An administrator can manage user accounts.
* A customer cannot access another customer's invoices.
* A service account can access only its permitted resources.

Authorization answers:

**What is this identity allowed to do?**

Authentication does not automatically grant permission to access every API resource.

### 🖆 Least Privilege

Give each user, service, and application only the permissions required for its responsibilities.

Avoid broad permissions such as unrestricted administrative access.

### 🖆 Defense in Depth

Use multiple independent security controls.

For example:

* TLS protects data in transit.
* Authentication identifies clients.
* Authorization controls access.
* Validation rejects malformed input.
* Rate limiting controls abuse.
* Logging supports detection and investigation.

### 🖆 Fail Securely

When an authorization check, validation process, or security dependency fails, the API should not silently allow the operation.

Default to denying access when permission cannot be established.

# 🗁 API Attack Surface

An API attack surface includes every endpoint, parameter, operation, dependency, and integration that an attacker may interact with.

Common attack surfaces include:

| Attack Surface | Security Concern |
|---|---|
| Authentication endpoints | Credential attacks and token abuse |
| Resource endpoints | Unauthorized data access |
| Administrative endpoints | Privilege escalation |
| Query parameters | Injection and excessive resource usage |
| Request bodies | Malicious or unexpected input |
| File uploads | Malicious files and resource exhaustion |
| Webhooks | Forged requests and replay attacks |
| External URL fetching | SSRF |
| API documentation | Accidental exposure of internal endpoints |
| Error responses | Information disclosure |

Maintain an inventory of API endpoints and identify the authentication, authorization, and validation requirements for each operation.

# 🗁 Object-Level Authorization

Broken Object-Level Authorization (BOLA) occurs when an API allows users to access or modify resources they do not have permission to access.

It is also commonly associated with insecure direct object references (IDOR).

Consider an API endpoint:

```http
GET /api/users/1001
```

An authenticated user might change the identifier:

```http
GET /api/users/1002
```

If the API returns another user's information without checking ownership or permissions, it contains an authorization vulnerability.

### 🖆 Vulnerable Implementation

```typescript
app.get("/api/users/:id", async (req, res) => {
    const user = await db.user.findUnique({
        where: {
            id: req.params.id
        }
    });

    if (!user) {
        return res.sendStatus(404);
    }

    return res.json(user);
});
```

The endpoint retrieves a user by identifier but does not verify whether the requester is authorized to access that user.

### 🖆 Secure Implementation

```typescript
app.get("/api/users/:id", requireAuth, async (req, res) => {
    const requestedUserId = req.params.id;

    if (req.user.id !== requestedUserId && !req.user.isAdmin) {
        return res.sendStatus(403);
    }

    const user = await db.user.findUnique({
        where: {
            id: requestedUserId
        },
        select: {
            id: true,
            name: true,
            email: true
        }
    });

    if (!user) {
        return res.sendStatus(404);
    }

    return res.json(user);
});
```

An alternative is to scope the database query to the authenticated identity.

```typescript
const user = await db.user.findFirst({
    where: {
        id: requestedUserId,
        organizationId: req.user.organizationId
    }
});
```

The exact authorization condition should reflect the application's ownership and access-control model.

### 🖆 BOLA Prevention

* Verify resource ownership on every relevant operation.
* Enforce tenant boundaries.
* Apply authorization to reads, updates, and deletes.
* Avoid relying on unpredictable identifiers as an authorization mechanism.
* Test access using multiple user accounts.
* Centralize reusable authorization policies where practical.

# 🗁 Function-Level Authorization

Broken Function-Level Authorization (BFLA) occurs when users can access API operations that should be restricted to other roles or permission levels.

For example:

```http
DELETE /api/admin/users/1001
```

An ordinary user should not be able to execute administrative operations merely because they know the endpoint.

### 🖆 Secure Role-Based Middleware

```typescript
function requireRole(...roles: string[]) {
    return (req, res, next) => {
        if (!req.user || !roles.includes(req.user.role)) {
            return res.sendStatus(403);
        }

        next();
    };
}
```

Usage:

```typescript
app.delete(
    "/api/admin/users/:id",
    requireAuth,
    requireRole("admin"),
    deleteUser
);
```

### 🖆 BFLA Prevention

* Define access policies for every API operation.
* Protect administrative and internal endpoints.
* Apply authorization on the server.
* Avoid relying on frontend visibility controls.
* Test role boundaries.
* Review authorization when introducing new endpoints.

# 🗁 API Input Validation

All API input should be treated as untrusted, including:

* URL parameters.
* Query parameters.
* Request bodies.
* HTTP headers.
* Uploaded files.
* Webhook payloads.
* Data received from external services.

Validation should enforce expected types, formats, lengths, ranges, and business constraints.

### 🖆 Schema-Based Validation

Using Zod with Express and TypeScript:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
    name: z.string().trim().min(2).max(100),
    email: z.string().email().max(254),
    age: z.number().int().min(18).max(120)
}).strict();

app.post("/api/users", requireAuth, async (req, res) => {
    const result = createUserSchema.safeParse(req.body);

    if (!result.success) {
        return res.status(400).json({
            error: "Invalid request data"
        });
    }

    const user = await db.user.create({
        data: result.data
    });

    return res.status(201).json({
        id: user.id,
        name: user.name,
        email: user.email
    });
});
```

The `.strict()` option rejects unexpected object properties.

### 🖆 Validate Request Content Types

Endpoints should accept only the content types they are designed to process.

For example:

```typescript
app.post(
    "/api/users",
    express.json({ limit: "100kb" }),
    requireAuth,
    createUser
);
```

For JSON-only endpoints, reject unsupported media types with HTTP `415 Unsupported Media Type`.

### 🖆 Request Size Limits

Large requests can consume excessive memory, CPU, and processing time.

Configure limits for:

* JSON request bodies.
* URL-encoded bodies.
* File uploads.
* Multipart requests.
* Individual uploaded files.

Use streaming for large files rather than loading unlimited content into memory.

# 🗁 Mass Assignment Prevention

Mass assignment occurs when an API automatically maps user-controlled request properties to internal application objects or database models.

Consider a user profile update request:

```json
{
  "name": "Alex",
  "email": "alex@example.com",
  "role": "admin",
  "isVerified": true
}
```

If the API accepts every property without authorization, a user may modify privileged fields.

### 🖆 Vulnerable Implementation

```typescript
app.patch("/api/users/:id", async (req, res) => {
    const user = await db.user.update({
        where: {
            id: req.params.id
        },
        data: req.body
    });

    return res.json(user);
});
```

The implementation passes the entire request body into the database update.

### 🖆 Secure Implementation

```typescript
const updateProfileSchema = z.object({
    name: z.string().trim().min(2).max(100).optional(),
    email: z.string().email().max(254).optional()
}).strict();

app.patch("/api/users/me", requireAuth, async (req, res) => {
    const result = updateProfileSchema.safeParse(req.body);

    if (!result.success) {
        return res.status(400).json({
            error: "Invalid request data"
        });
    }

    const updatedUser = await db.user.update({
        where: {
            id: req.user.id
        },
        data: result.data
    });

    return res.json({
        id: updatedUser.id,
        name: updatedUser.name,
        email: updatedUser.email
    });
});
```

### 🖆 Mass Assignment Prevention

* Use explicit request DTOs.
* Allowlist writable properties.
* Separate administrative update operations.
* Avoid passing request bodies directly to database models.
* Enforce property-level authorization.
* Return only explicitly permitted response fields.

# 🗁 API Rate Limiting

Rate limiting restricts how frequently a client can make requests within a defined period.

It helps reduce:

* Brute-force attempts.
* Credential stuffing.
* Automated scraping.
* Excessive API usage.
* Resource exhaustion.
* Denial-of-service impact.

### 🖆 Express Rate Limiting

Using `express-rate-limit`:

```typescript
import rateLimit from "express-rate-limit";

const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 5,
    standardHeaders: "draft-8",
    legacyHeaders: false,
    message: {
        error: "Too many login attempts"
    }
});

app.post("/api/auth/login", loginLimiter, loginHandler);
```

For distributed deployments, use a shared rate-limit store rather than relying only on process-local memory.

### 🖆 Different Rate Limits

Different API operations may require different limits.

| API Operation | Suggested Control |
|---|---|
| Login | Strict per-account and per-IP limits |
| Password reset | Strict abuse prevention |
| Public search | Request and resource limits |
| File upload | Size and frequency limits |
| Payment operations | User, account, and transaction limits |
| Administrative operations | Strict access and activity controls |

Rate limits should account for authenticated identities, IP addresses, tenants, and business-specific usage patterns.

Do not blindly trust client-supplied forwarding headers. Configure trusted proxy behavior correctly before using forwarded IP addresses.

# 🗁 Pagination and Resource Consumption

Unbounded queries can consume excessive database, CPU, and memory resources.

Avoid endpoints that allow arbitrary result sizes:

```http
GET /api/users?limit=1000000
```

### 🖆 Validate Pagination Parameters

```typescript
const paginationSchema = z.object({
    page: z.coerce.number().int().min(1).default(1),
    limit: z.coerce.number().int().min(1).max(100).default(20)
});

app.get("/api/users", requireAuth, async (req, res) => {
    const result = paginationSchema.safeParse(req.query);

    if (!result.success) {
        return res.status(400).json({
            error: "Invalid pagination parameters"
        });
    }

    const { page, limit } = result.data;

    const users = await db.user.findMany({
        skip: (page - 1) * limit,
        take: limit
    });

    return res.json(users);
});
```

### 🖆 Sorting and Filtering

Never pass arbitrary user-controlled database fields or SQL fragments directly into query construction.

Use allowlists:

```typescript
const allowedSortFields = [
    "name",
    "createdAt",
    "email"
] as const;

const sortField = req.query.sort;

const orderBy = allowedSortFields.includes(
    sortField as typeof allowedSortFields[number]
)
    ? sortField
    : "createdAt";
```

For SQL queries, use parameterized values and explicitly allowlist dynamic identifiers such as column names.

### 🖆 Additional Resource Controls

* Maximum page size.
* Query execution timeouts.
* Database connection limits.
* Request timeouts.
* Upload size limits.
* Concurrency limits.
* Maximum filter complexity.
* Per-user and per-tenant quotas.

# 🗁 Secure API Error Handling

Error responses should provide enough information for clients to understand a failure without exposing internal implementation details.

Avoid returning:

* Stack traces.
* Database connection strings.
* SQL statements.
* Internal file paths.
* Secret values.
* Internal service addresses.
* Authentication tokens.

### 🖆 Insecure Error Response

```json
{
  "error": "Database connection failed",
  "stack": "Error: connection refused at /app/src/database.ts:42"
}
```

This exposes internal implementation information.

### 🖆 Secure Error Response

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred"
  }
}
```

### 🖆 Centralized Express Error Handler

```typescript
import type {
    ErrorRequestHandler
} from "express";

const errorHandler: ErrorRequestHandler = (
    error,
    req,
    res,
    next
) => {
    if (res.headersSent) {
        return next(error);
    }

    console.error("API request failed", {
        requestId: req.id,
        method: req.method,
        path: req.path,
        errorName: error.name
    });

    return res.status(500).json({
        error: {
            code: "INTERNAL_SERVER_ERROR",
            message: "An unexpected error occurred"
        }
    });
};

app.use(errorHandler);
```

Use structured internal logging and avoid recording secrets or sensitive request data.

# 🗁 API Response Data Minimization

An API should return only the information required by the client.

Exposing unnecessary properties increases the impact of data breaches and authorization failures.

### 🖆 Insecure Response

```json
{
  "id": "user-1001",
  "name": "Alex",
  "email": "alex@example.com",
  "passwordHash": "$argon2id$...",
  "resetToken": "sensitive-token",
  "internalRole": "admin",
  "privateNotes": "Internal information"
}
```

### 🖆 Secure Response

```json
{
  "id": "user-1001",
  "name": "Alex",
  "email": "alex@example.com"
}
```

Use explicit response DTOs or database projections.

Do not serialize complete database entities automatically when they contain internal or sensitive properties.

# 🗁 Cross-Origin Resource Sharing

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether web pages from one origin can access resources exposed by another origin.

CORS is not an authentication or authorization mechanism.

Non-browser clients can send requests without enforcing browser CORS restrictions.

### 🖆 Secure CORS Configuration

Using the Express `cors` package:

```typescript
import cors from "cors";

const allowedOrigins = new Set([
    "https://app.example.com",
    "https://admin.example.com"
]);

app.use(cors({
    origin(origin, callback) {
        if (!origin || allowedOrigins.has(origin)) {
            return callback(null, true);
        }

        return callback(new Error("Origin not allowed"));
    },
    methods: [
        "GET",
        "POST",
        "PUT",
        "PATCH",
        "DELETE"
    ],
    allowedHeaders: [
        "Content-Type",
        "Authorization"
    ],
    credentials: true
}));
```

When credentials are enabled, do not use `Access-Control-Allow-Origin: *`.

### 🖆 CORS Best Practices

* Allow only trusted origins.
* Restrict permitted methods.
* Restrict permitted request headers.
* Enable credentials only when required.
* Avoid reflecting arbitrary origins.
* Configure preflight requests correctly.
* Keep authorization independent of CORS.

# 🗁 CSRF Protection for Cookie-Based APIs

Cross-Site Request Forgery (CSRF) occurs when an attacker causes a victim's browser to send an authenticated request to an application without the victim's intended action.

Cookie-authenticated APIs are particularly relevant because browsers automatically attach eligible cookies to requests.

### 🖆 Cookie Security Attributes

Use appropriate cookie attributes:

```typescript
res.cookie("session", sessionToken, {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 1000
});
```

Attributes:

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Sends the cookie only over secure connections |
| SameSite | Restricts some cross-site cookie transmission |
| Path | Limits the URL path for which the cookie is sent |
| Max-Age | Defines the cookie lifetime |

HttpOnly does not prevent XSS from performing actions through the user's browser.

### 🖆 CSRF Mitigation

For cookie-authenticated state-changing requests:

* Use a suitable CSRF token strategy.
* Validate request origins where appropriate.
* Configure SameSite cookies.
* Avoid state-changing GET endpoints.
* Require appropriate content types.
* Protect login and other sensitive state transitions.

For cross-site application architectures, `SameSite=None` generally requires `Secure`, and additional CSRF protections remain important.

Bearer tokens explicitly supplied in the `Authorization` header are not automatically attached by browsers in the same way as cookies. However, token storage, XSS, CORS, and other attack surfaces still require protection.

# 🗁 API Key and Token Security

API keys and access tokens are credentials. Anyone who obtains a valid credential may be able to use its associated permissions.

### 🖆 Secure API Key Handling

* Generate high-entropy API keys.
* Store keys securely.
* Restrict each key's permissions.
* Associate keys with owners or services.
* Support expiration and revocation.
* Rotate exposed credentials.
* Avoid logging credentials.
* Never commit secrets to source control.

High-entropy machine-generated API keys can be stored as cryptographic hashes for verification. Human passwords require dedicated password-hashing algorithms such as Argon2id, scrypt, bcrypt, or PBKDF2.

### 🖆 Avoid Tokens in URLs

Never place access tokens or API keys in query strings.

Insecure:

```http
GET /api/orders?access_token=secret-token
```

URLs may be recorded in browser history, reverse-proxy logs, analytics systems, and monitoring tools.

Prefer:

```http
Authorization: Bearer <access-token>
```

Use TLS for all credential-bearing API communication.

# 🗁 TLS and Security Headers

TLS protects API communication against interception and unauthorized modification while data is in transit.

Use HTTPS for public and internal API communication where appropriate.

### 🖆 Security Headers

Common HTTP security headers include:

| Header | Purpose |
|---|---|
| Strict-Transport-Security | Enforces HTTPS in supporting browsers |
| X-Content-Type-Options | Prevents MIME-type sniffing |
| Content-Security-Policy | Restricts permitted browser content sources |
| Referrer-Policy | Controls referrer information |
| Cache-Control | Controls caching of sensitive responses |

Example with Helmet:

```typescript
import helmet from "helmet";

app.use(helmet());
```

Configure headers according to the application's architecture. For example, a browser-facing API and a machine-to-machine API may require different policies.

Sensitive API responses may use:

```http
Cache-Control: no-store
```

# 🗁 Webhook Security

Webhooks allow external systems to send event notifications to an API.

Because webhook endpoints accept requests from external systems, they must verify the authenticity and integrity of incoming messages.

### 🖆 Verify Webhook Signatures

A common approach is HMAC-based request signing.

The sender calculates a message authentication code using a shared secret. The receiver independently calculates the expected value and compares the signatures.

Example:

```typescript
import crypto from "node:crypto";

function verifyWebhookSignature(
    payload: Buffer,
    signature: string,
    secret: string
): boolean {
    const expected = crypto
        .createHmac("sha256", secret)
        .update(payload)
        .digest();

    let received: Buffer;

    try {
        received = Buffer.from(signature, "hex");
    } catch {
        return false;
    }

    if (received.length !== expected.length) {
        return false;
    }

    return crypto.timingSafeEqual(received, expected);
}
```

The signature format must match the sender's documented scheme. In production, validate the complete signature encoding and reject malformed values.

The webhook handler must use the original raw request body if the signing scheme defines the signature over raw bytes. Do not parse and reserialize JSON before verification.

### 🖆 Timestamp and Replay Protection

A valid signature alone does not prevent an attacker from replaying a previously captured request.

Use:

* Signed timestamps.
* A limited timestamp acceptance window.
* Unique event identifiers.
* Replay detection.
* Idempotent event processing.

### 🖆 Idempotency

An idempotent webhook handler produces the same effective result when the same event is delivered multiple times.

Store processed event identifiers and ensure duplicate deliveries do not repeat sensitive operations such as payments or account changes.

# 🗁 Server-Side Request Forgery Prevention

Server-Side Request Forgery (SSRF) occurs when an API makes server-side requests to destinations controlled or influenced by an attacker.

For example, an API may allow users to submit a URL for preview generation or image retrieval.

An attacker may attempt to make the server access:

* Internal services.
* Cloud metadata endpoints.
* Private network addresses.
* Localhost services.
* Restricted administrative interfaces.

### 🖆 SSRF Prevention

* Avoid accepting arbitrary URLs when possible.
* Allowlist permitted hosts and schemes.
* Reject loopback, private, link-local, and reserved destinations where appropriate.
* Validate resolved IP addresses.
* Revalidate destinations after DNS resolution.
* Disable redirects or validate every redirect destination.
* Apply outbound network restrictions.
* Set connection and response timeouts.
* Limit downloaded response sizes.

URL validation must account for DNS rebinding and redirect behavior. A simple string check is not sufficient.

# 🗁 API Logging and Monitoring

API logging helps detect suspicious activity, investigate incidents, and understand application behavior.

Useful events include:

* Authentication failures.
* Authorization failures.
* Rate-limit violations.
* Unexpected request patterns.
* Administrative actions.
* Webhook verification failures.
* Repeated validation failures.
* Unusual resource consumption.

### 🖆 Structured Logging

```typescript
logger.info("API request completed", {
    requestId: req.id,
    method: req.method,
    route: req.route?.path,
    statusCode: res.statusCode,
    durationMs
});
```

Avoid logging:

* Passwords.
* API keys.
* Access tokens.
* Session identifiers.
* Private encryption keys.
* Sensitive personal information.
* Complete payment credentials.

Use request identifiers to correlate related events across application services.

# 🗁 API Versioning and Deprecation

API versioning allows an application to evolve without unexpectedly breaking existing clients.

Example:

```http
GET /api/v1/users
GET /api/v2/users
```

Security considerations include:

* Apply security controls consistently across versions.
* Do not leave obsolete endpoints exposed indefinitely.
* Deprecate insecure authentication methods.
* Remove unsupported endpoints according to a defined policy.
* Document breaking security changes.
* Monitor usage of deprecated versions.

An older API version should not become a permanent exception to current security requirements.

# 🗁 OpenAPI Security Documentation

OpenAPI provides a machine-readable format for describing HTTP APIs.

It can document endpoints, parameters, request schemas, response formats, and security requirements.

### 🖆 Bearer Authentication Example

```yaml
openapi: 3.1.0

info:
  title: Example API
  version: 1.0.0

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []

paths:
  /users/me:
    get:
      summary: Get current user
      responses:
        "200":
          description: Current user information
        "401":
          description: Authentication required
```

The `bearerFormat` field is descriptive metadata. It does not enforce JWT validation.

### 🖆 OpenAPI Security Practices

* Document authentication requirements.
* Describe authorization expectations.
* Define request and response schemas.
* Document error responses.
* Avoid publishing internal secrets.
* Keep documentation synchronized with implementation.
* Clearly identify deprecated endpoints.

API documentation describes security requirements; actual enforcement must happen in application code and infrastructure.

# 🗁 Secure Express API Architecture

A secure Express application should separate responsibilities into distinct layers.

A typical request flow:

```mermaid
flowchart TD
    A[Client Request] --> B[TLS / Reverse Proxy]
    B --> C[Request Size and Content-Type Checks]
    C --> D[Rate Limiting]
    D --> E[Authentication]
    E --> F[Authorization]
    F --> G[Input Validation]
    G --> H[Controller]
    H --> I[Service Layer]
    I --> J[Database / External Service]
    J --> K[Response DTO]
    K --> L[Client Response]
```

### 🖆 Middleware Responsibilities

| Layer | Responsibility |
|---|---|
| Reverse proxy | TLS termination and network-level controls |
| Request validation | Content type and size restrictions |
| Rate limiter | Abuse and resource-consumption control |
| Authentication | Identity verification |
| Authorization | Permission enforcement |
| Validation | Request schema validation |
| Controller | HTTP request and response handling |
| Service | Business rules and application operations |
| Data access | Database queries and tenant scoping |
| Response DTO | Data minimization |

### 🖆 Example Project Structure

```text
src/
├── app.ts
├── server.ts
├── config/
│   ├── environment.ts
│   └── database.ts
├── middleware/
│   ├── authentication.ts
│   ├── authorization.ts
│   ├── rate-limit.ts
│   ├── validation.ts
│   └── error-handler.ts
├── modules/
│   └── users/
│       ├── user.routes.ts
│       ├── user.controller.ts
│       ├── user.service.ts
│       ├── user.repository.ts
│       ├── user.schema.ts
│       └── user.dto.ts
└── shared/
    ├── logger.ts
    └── errors.ts
```

Separating these responsibilities makes security controls easier to maintain, test, and audit.

# 🗁 Secure API Testing

Security testing should verify that controls work under both legitimate and malicious conditions.

### 🖆 Authentication Testing

* Requests without credentials are rejected.
* Invalid tokens are rejected.
* Expired tokens are rejected.
* Revoked credentials cannot be used.
* Authentication failures do not reveal sensitive details.

### 🖆 Authorization Testing

* Users cannot access other users' resources.
* Users cannot perform administrative operations without permission.
* Tenant boundaries are enforced.
* Unauthorized updates and deletions are rejected.
* Permission checks are applied to every relevant operation.

### 🖆 Input Validation Testing

* Invalid data types are rejected.
* Oversized requests are rejected.
* Unexpected object properties are rejected.
* Malformed JSON is handled safely.
* Invalid query parameters do not reach unsafe query construction.

### 🖆 Resource Consumption Testing

* Rate limits are enforced.
* Pagination limits are applied.
* Expensive queries have appropriate timeouts.
* Upload limits are enforced.
* Repeated requests do not exhaust application resources.

### 🖆 Integration Security Testing

* Webhook signatures are verified.
* Replay attempts are rejected.
* CORS policies match intended origins.
* CSRF controls protect cookie-authenticated operations.
* External URL fetching cannot access restricted destinations.
* Sensitive information is excluded from responses and logs.

Use automated tests, integration tests, security scanners, and controlled penetration testing to evaluate API security.

# 🗁 Secure API Development Best Practices

Follow these practices when designing and maintaining APIs:

* Enforce HTTPS using modern TLS configurations.
* Authenticate every protected endpoint.
* Authorize every resource and operation.
* Apply tenant isolation consistently.
* Validate all external input using explicit schemas.
* Use DTO allowlists to prevent mass assignment.
* Limit request sizes and processing complexity.
* Apply rate limiting and abuse detection.
* Use parameterized database queries.
* Return only necessary response properties.
* Configure CORS with explicit trusted origins.
* Protect cookie-authenticated requests against CSRF.
* Store API credentials securely and support rotation.
* Verify webhook signatures and prevent replay attacks.
* Restrict outbound network requests to mitigate SSRF.
* Use safe error responses and structured logging.
* Keep dependencies and API versions maintained.
* Document API security requirements with OpenAPI.
* Test authentication, authorization, and business-level access controls continuously.

# 🗁 Secure API Review Checklist

* [ ] Every protected endpoint requires appropriate authentication.
* [ ] Every operation enforces authorization.
* [ ] Object-level access checks prevent BOLA and IDOR.
* [ ] Function-level permissions prevent privilege escalation.
* [ ] Request bodies and query parameters are schema-validated.
* [ ] Mass assignment is prevented through explicit property allowlists.
* [ ] Request sizes and pagination are bounded.
* [ ] Rate limiting is configured for sensitive operations.
* [ ] Database queries use parameterized values.
* [ ] API responses exclude unnecessary sensitive properties.
* [ ] CORS allows only intended origins.
* [ ] Cookie-authenticated operations have CSRF protection.
* [ ] API keys and tokens are not exposed in URLs or logs.
* [ ] TLS protects API communication.
* [ ] Webhook signatures and replay protection are implemented.
* [ ] Outbound requests are restricted against SSRF.
* [ ] Error responses do not expose internal implementation details.
* [ ] Logging and monitoring capture relevant security events.
* [ ] OpenAPI documentation reflects actual security requirements.
* [ ] Security tests cover authentication and authorization boundaries.

# 🗁 Conclusion

Secure API development requires more than implementing authentication or enabling HTTPS. It requires consistent enforcement of identity, permissions, input validation, resource limits, data protection, and operational security.

BOLA, BFLA, mass assignment, unrestricted resource consumption, CSRF, SSRF, and credential exposure are important risks that must be addressed at the application and infrastructure levels.

By applying least privilege, defense in depth, explicit validation, centralized authorization, secure error handling, and continuous security testing, developers can build APIs that remain reliable and resistant to common attacks.

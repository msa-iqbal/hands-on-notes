# Backend API Error

A backend API error occurs when an API endpoint fails to process a request correctly or returns an unexpected response.

An API (Application Programming Interface) allows applications and services to communicate through defined endpoints, request methods, headers, parameters, and response formats.

Backend API errors can originate from several layers:

* Request validation.
* Routing and endpoint configuration.
* Authentication and authorization.
* Business logic.
* Database operations.
* External service integrations.
* Serialization and response generation.
* Network and infrastructure configuration.

Common symptoms include:

* API requests return unexpected HTTP status codes.
* Endpoints return `400`, `401`, `403`, `404`, or `500` responses.
* API responses contain unexpected or malformed data.
* Requests work in development but fail in production.
* Some API endpoints work while others fail.
* Requests time out or return gateway errors.
* Third-party applications cannot communicate with the backend.

The objective is to identify the failing API layer, reproduce the request, inspect the response and server logs, correct the underlying problem, and verify the endpoint.

# 🗁 Understand the API Request Lifecycle

A typical backend API request passes through several processing stages.

```mermaid
flowchart TD
    A["Client Sends HTTP Request"] --> B["Web Server Receives Request"]
    B --> C["Route Matching"]
    C --> D{"Route Found?"}
    D -->|No| E["404 Not Found"]
    D -->|Yes| F["Middleware Execution"]
    F --> G["Authentication and Authorization"]
    G --> H{"Access Allowed?"}
    H -->|No| I["401 or 403 Response"]
    H -->|Yes| J["Request Validation"]
    J --> K{"Input Valid?"}
    K -->|No| L["400 or 422 Response"]
    K -->|Yes| M["Controller and Business Logic"]
    M --> N["Database or External Service"]
    N --> O{"Operation Successful?"}
    O -->|No| P["Error Handling"]
    O -->|Yes| Q["Serialize Response"]
    P --> R["Error Response"]
    Q --> S["Successful HTTP Response"]
```

Understanding this lifecycle helps narrow down the failure.

For example, a `404` response may indicate a routing problem, while a `500` response usually indicates an unexpected server-side failure.

# 🗁 Understand HTTP Status Codes

HTTP status codes communicate the outcome of an API request.

| Status code | Meaning | Typical cause |
|---|---|---|
| `200` | OK | Request completed successfully |
| `201` | Created | Resource created successfully |
| `202` | Accepted | Request accepted for asynchronous processing |
| `204` | No Content | Request succeeded without a response body |
| `301` | Moved Permanently | Resource permanently redirected |
| `302` | Found | Temporary redirection |
| `400` | Bad Request | Invalid request syntax or parameters |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Authenticated client lacks permission |
| `404` | Not Found | Endpoint or resource does not exist |
| `405` | Method Not Allowed | Unsupported HTTP method |
| `408` | Request Timeout | Request was not received within the expected time |
| `409` | Conflict | Request conflicts with the current resource state |
| `413` | Content Too Large | Request payload exceeds the allowed limit |
| `415` | Unsupported Media Type | Unsupported request content type |
| `422` | Unprocessable Content | Request content fails semantic validation |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected backend failure |
| `501` | Not Implemented | Server does not support the requested functionality |
| `502` | Bad Gateway | Gateway received an invalid upstream response |
| `503` | Service Unavailable | Service temporarily unavailable |
| `504` | Gateway Timeout | Gateway did not receive an upstream response in time |

Do not treat every non-`2xx` response as the same problem. The status code, response body, and server logs provide different diagnostic information.

# 🗁 Step 1: Identify the Failing API Endpoint

First, identify the exact endpoint that produces the error.

Collect:

* Request URL.
* HTTP method.
* Request headers.
* Query parameters.
* Request body.
* Response status code.
* Response headers.
* Response body.
* Request timestamp.
* Environment where the failure occurs.

Example API endpoint:

```text
GET http://localhost:3000/api/users/123
```

Example POST endpoint:

```text
POST http://localhost:3000/api/users
```

Check whether the problem affects:

* A single endpoint.
* Multiple endpoints in the same controller.
* All API endpoints.
* Only authenticated requests.
* Only requests with specific payloads.
* Only production traffic.

This distinction helps determine whether the problem is related to routing, middleware, business logic, or infrastructure.

# 🗁 Step 2: Reproduce the API Error

Use `curl` to reproduce the failing request.

GET request:

```bash
curl -i http://localhost:3000/api/users/123
```

POST request:

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example User",
    "email": "user@example.com"
  }'
```

Include an authorization header when required:

```bash
curl -i http://localhost:3000/api/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

The `-i` option displays the response headers along with the response body.

For more detailed connection diagnostics:

```bash
curl -v http://localhost:3000/api/users/123
```

Inspect:

* Whether the connection succeeds.
* Whether the correct HTTP method is used.
* Whether the server returns the expected status code.
* Whether the response body contains useful error details.
* Whether the request reaches the intended server.

Do not share real access tokens or sensitive request data in troubleshooting reports.

# 🗁 Step 3: Inspect the API Response

An API response usually contains an HTTP status code, response headers, and optionally a response body.

Example successful response:

```json
{
  "id": 123,
  "name": "Example User",
  "email": "user@example.com"
}
```

Example validation error:

```json
{
  "error": "Validation failed",
  "details": {
    "email": "A valid email address is required"
  }
}
```

Example internal server error:

```json
{
  "error": "Internal Server Error",
  "requestId": "req-8f31a2"
}
```

Check whether:

* The response format matches the API contract.
* The status code accurately represents the outcome.
* Required fields are present.
* Data types are correct.
* Error messages are meaningful.
* Sensitive internal information is excluded.

An HTTP `200` response does not automatically mean the business operation succeeded. Inspect the response body and application-level result as well.

# 🗁 Step 4: Check API Route Configuration

A route configuration problem can cause `404 Not Found` or `405 Method Not Allowed` errors.

Example Express route:

```javascript
const express = require("express");

const router = express.Router();

router.get("/users/:id", getUser);
router.post("/users", createUser);

module.exports = router;
```

Register the router:

```javascript
const express = require("express");
const userRoutes = require("./routes/users");

const app = express();

app.use("/api", userRoutes);
```

The resulting endpoints are:

```text
GET  /api/users/:id
POST /api/users
```

Verify:

* The route is registered.
* The route prefix is correct.
* The HTTP method matches the request.
* Route parameters are correctly defined.
* Middleware does not terminate the request unexpectedly.
* Routes are registered before fallback handlers.

For example, requesting `POST /api/users/123` will not match a route registered only for `GET /api/users/:id`.

# 🗁 Step 5: Check Request Headers

Incorrect or missing request headers can cause API failures.

Common headers include:

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the request body format |
| `Accept` | Specifies acceptable response formats |
| `Authorization` | Provides authentication credentials |
| `User-Agent` | Identifies the client application |
| `Origin` | Identifies the requesting origin |
| `X-Request-ID` | Carries a request correlation identifier |

For JSON requests:

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name":"Example User"}'
```

Common problems include:

* Missing `Content-Type`.
* Incorrect content type.
* Invalid authorization header.
* Malformed JSON.
* Unsupported request encoding.
* Unexpected header values.

Verify that the backend parses the request body using the correct middleware.

For Express:

```javascript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

Register the parsing middleware before routes that depend on the parsed request body.

# 🗁 Step 6: Validate Query Parameters and Request Body

Invalid input can cause `400 Bad Request` or `422 Unprocessable Content` responses.

Example request:

```json
{
  "name": "Example User",
  "email": "invalid-email",
  "age": "not-a-number"
}
```

Validate incoming data before processing it.

Example using Express:

```javascript
function validateUser(req, res, next) {
    const { name, email, age } = req.body;

    if (typeof name !== "string" || name.trim() === "") {
        return res.status(400).json({
            error: "Name is required"
        });
    }

    if (
        typeof email !== "string" ||
        !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
    ) {
        return res.status(422).json({
            error: "A valid email address is required"
        });
    }

    if (age !== undefined && !Number.isInteger(age)) {
        return res.status(422).json({
            error: "Age must be an integer"
        });
    }

    next();
}
```

Apply the validation middleware:

```javascript
app.post("/api/users", validateUser, createUser);
```

Check:

* Required fields.
* Field lengths.
* Data types.
* Numeric ranges.
* Valid email and date formats.
* Allowed enumeration values.
* Nested object structure.
* Query parameter encoding.

Use a schema-validation library for larger applications to keep validation consistent.

# 🗁 Step 7: Check Authentication and Authorization

Authentication and authorization failures often appear as `401` and `403` responses.

Authentication verifies the identity of the client.

Authorization determines whether that identity has permission to perform the requested operation.

Check:

* Whether authentication middleware is registered.
* Whether the access token is present.
* Whether the token is valid and unexpired.
* Whether the signing key is correct.
* Whether required roles or permissions are assigned.
* Whether the endpoint requires a particular scope.

Inspect the response status and authentication middleware logs.

A missing or invalid token generally results in `401 Unauthorized`, while a valid identity without sufficient permission generally results in `403 Forbidden`.

Avoid returning `500` for ordinary authentication or authorization failures.

# 🗁 Step 8: Investigate CORS Errors

Cross-Origin Resource Sharing (CORS) controls whether browsers allow frontend applications to access resources from another origin.

A CORS failure can occur even when the backend endpoint is operational.

Example browser error:

```text
Access to fetch at 'https://api.example.com/users'
from origin 'https://app.example.com'
has been blocked by CORS policy.
```

For Express, configure the CORS middleware:

```javascript
const cors = require("cors");

app.use(cors({
    origin: "https://app.example.com",
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"]
}));
```

If the frontend sends requests with credentials:

```javascript
app.use(cors({
    origin: "https://app.example.com",
    credentials: true
}));
```

The client must also enable credentials where appropriate.

Check:

* Allowed frontend origins.
* Allowed HTTP methods.
* Allowed request headers.
* Preflight `OPTIONS` responses.
* Credential configuration.
* Reverse proxy behavior.

When credentials are enabled, the server must specify an explicit allowed origin rather than using `*`.

CORS is enforced by browsers. A request that succeeds through `curl` may still fail in a browser because `curl` does not enforce browser CORS rules.

# 🗁 Step 9: Check Database and Business Logic

An API endpoint may receive a valid request but fail while executing business logic or accessing the database.

Example:

```javascript
async function getUser(req, res, next) {
    try {
        const user = await database.users.findById(req.params.id);

        if (!user) {
            return res.status(404).json({
                error: "User not found"
            });
        }

        return res.json(user);
    } catch (error) {
        next(error);
    }
}
```

Investigate:

* Database connection status.
* Query execution errors.
* Missing records.
* Constraint violations.
* Transaction failures.
* Incorrect business rules.
* Unexpected null values.
* Database migration inconsistencies.

Test the underlying database operation independently when possible.

An API error may be only the visible result of a lower-level database problem.

# 🗁 Step 10: Check External API Dependencies

Backend endpoints may depend on external services.

For example, an order API may call a payment gateway before confirming an order.

If the external service fails, the backend may return an error even when its own application logic is correct.

Test external service connectivity:

```bash
curl -I https://api.example.com/health
```

Check DNS:

```bash
getent hosts api.example.com
```

Check connectivity to the HTTPS port:

```bash
nc -vz api.example.com 443
```

Inspect:

* External service availability.
* API credentials.
* Request payload.
* Response format.
* Connection timeout.
* TLS certificate validation.
* Rate limits.
* Upstream response status.

Use bounded retries for transient failures and avoid retrying non-idempotent operations without an appropriate idempotency strategy.

# 🗁 Step 11: Investigate HTTP 500 Internal Server Errors

An HTTP `500 Internal Server Error` indicates that the server encountered an unexpected condition and could not complete the request.

Possible causes:

* Unhandled exceptions.
* Database query failures.
* Invalid application state.
* Missing environment variables.
* Unexpected external service responses.
* Serialization errors.
* Incorrect application configuration.

Inspect backend logs:

```bash
sudo journalctl -u my-backend.service -n 200
```

For Docker:

```bash
docker logs --tail 200 backend-container
```

For Kubernetes:

```bash
kubectl logs backend-pod --tail=200
```

Locate the request using its timestamp or correlation ID.

Do not expose internal stack traces, database details, filesystem paths, or credentials in public API responses.

# 🗁 Step 12: Investigate API Timeout Errors

An API request may take longer than the configured timeout.

Possible causes:

* Slow database queries.
* External service latency.
* Blocking application operations.
* Resource exhaustion.
* Excessive processing.
* Network problems.
* Incorrect timeout configuration.

Check whether the API server or an intermediary is returning:

* `408 Request Timeout`.
* `502 Bad Gateway`.
* `503 Service Unavailable`.
* `504 Gateway Timeout`.

Inspect request duration and dependency latency.

For NGINX reverse proxy configurations, relevant timeout directives include:

```nginx
location /api/ {
    proxy_pass http://backend;
    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
}
```

These values are examples, not universal settings. Configure timeouts according to the actual workload and service-level requirements.

Increasing a timeout without investigating the underlying latency may only hide the real problem.

# 🗁 Step 13: Check Request Size and Rate Limits

Large request bodies may trigger `413 Content Too Large`.

For Express:

```javascript
app.use(express.json({
    limit: "1mb"
}));
```

If the application legitimately accepts larger payloads, configure a suitable limit and verify that reverse proxies and gateways allow the same request size.

Rate limiting can produce `429 Too Many Requests`.

Check:

* API rate-limit configuration.
* Client request frequency.
* Shared rate-limit storage.
* Proxy-generated limits.
* Retry behavior.
* Rate-limit headers.

A client should respect the server's rate-limit policy and any `Retry-After` header.

Do not remove rate limits merely to make an error disappear.

# 🗁 Step 14: Inspect Reverse Proxy and Gateway Configuration

When a backend is deployed behind NGINX, a load balancer, or an API gateway, the intermediary can cause or expose API failures.

Check the NGINX configuration:

```bash
sudo nginx -t
```

Inspect NGINX service status:

```bash
sudo systemctl status nginx
```

Inspect recent logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Check access logs:

```bash
sudo tail -n 100 /var/log/nginx/access.log
```

Investigate:

* Incorrect upstream address.
* Backend port mismatch.
* Connection refused.
* Upstream timeout.
* Invalid proxy headers.
* Request body size restrictions.
* TLS termination problems.
* Incorrect path rewriting.

Test the backend directly:

```bash
curl -i http://127.0.0.1:3000/api/health
```

Then test through the reverse proxy:

```bash
curl -i https://api.example.com/api/health
```

If direct access succeeds but proxy access fails, investigate the proxy or gateway configuration.

# 🗁 Step 15: Check API Versioning and Contract Compatibility

API failures may occur when frontend and backend versions are incompatible.

For example, an older frontend may expect:

```json
{
  "userId": 123
}
```

But a newer backend may return:

```json
{
  "id": 123
}
```

Both responses may be valid JSON, but the frontend may fail because the API contract changed.

Check:

* Endpoint paths.
* Request field names.
* Response field names.
* Data types.
* Required headers.
* Authentication requirements.
* Pagination format.
* Error response format.
* API version.

Use explicit API versioning where appropriate:

```text
/api/v1/users
/api/v2/users
```

Maintain backward compatibility when existing clients depend on older API contracts.

Document breaking changes and coordinate frontend and backend deployments.

# 🗁 Step 16: Review Application and Deployment Configuration

API behavior can differ between development, staging, and production.

Inspect environment variables:

```bash
printenv | sort
```

Avoid exposing sensitive values in shared logs or terminal recordings.

Check:

* API base URL.
* Database connection settings.
* Authentication configuration.
* CORS origins.
* Proxy settings.
* Service ports.
* Request size limits.
* Timeout settings.
* Feature flags.
* Runtime configuration.

For systemd-managed applications:

```bash
sudo systemctl cat my-backend.service
```

For Docker:

```bash
docker inspect backend-container
```

For Kubernetes:

```bash
kubectl describe deployment backend
```

Compare the configuration with a known-good environment.

Do not copy development credentials or insecure settings into production.

# 🗁 Step 17: Verify the API After Fixing the Problem

After applying the correction, test the endpoint again.

Example:

```bash
curl -i http://localhost:3000/api/users/123
```

Test multiple scenarios:

| Test case | Expected result |
|---|---|
| Valid request | Successful response |
| Missing required field | Validation error |
| Invalid data type | Validation error |
| Missing authentication | `401` where authentication is required |
| Insufficient permission | `403` |
| Nonexistent resource | `404` |
| Unsupported HTTP method | `405` |
| Excessive request rate | `429` |
| Unexpected server exception | Controlled `500` response |

Also verify:

* Response structure.
* Response headers.
* Database changes.
* External service interactions.
* Request logging.
* Error correlation IDs.
* API performance.
* Backward compatibility.

Run automated tests:

```bash
npm test
```

For Python:

```bash
python -m pytest
```

For Java Maven:

```bash
mvn verify
```

For .NET:

```bash
dotnet test
```

Monitor the application after deployment to confirm that the original failure has not returned.

# 🗁 Common API Errors and Solutions

| API error | Likely cause | Corrective action |
|---|---|---|
| `400 Bad Request` | Malformed request or invalid parameters | Correct request structure and validation |
| `401 Unauthorized` | Missing or invalid authentication | Verify credentials and authentication middleware |
| `403 Forbidden` | Insufficient permissions | Review roles, permissions, and scopes |
| `404 Not Found` | Incorrect route or missing resource | Verify endpoint and resource identifier |
| `405 Method Not Allowed` | Incorrect HTTP method | Use a supported method |
| `409 Conflict` | Resource state conflict | Resolve the conflicting state |
| `413 Content Too Large` | Request body exceeds configured limit | Review application and proxy size limits |
| `415 Unsupported Media Type` | Incorrect content type | Send a supported `Content-Type` |
| `422 Unprocessable Content` | Semantically invalid input | Correct payload validation |
| `429 Too Many Requests` | Rate limit exceeded | Respect rate limits and retry policy |
| `500 Internal Server Error` | Unexpected backend exception | Inspect application logs and stack traces |
| `502 Bad Gateway` | Invalid upstream response | Check proxy and backend connectivity |
| `503 Service Unavailable` | Backend unavailable or overloaded | Check service health and resource usage |
| `504 Gateway Timeout` | Upstream response timeout | Investigate latency and timeout configuration |
| Browser CORS error | Origin or preflight configuration problem | Correct CORS policy |

# 🗁 API Troubleshooting Checklist

Use this checklist when a backend API fails.

* [ ] Identify the exact endpoint and HTTP method.
* [ ] Record the request URL and timestamp.
* [ ] Capture request headers and payload.
* [ ] Reproduce the request using `curl` or an API client.
* [ ] Inspect the HTTP status code.
* [ ] Examine the response headers and body.
* [ ] Verify route registration and HTTP method.
* [ ] Check request parsing and content type.
* [ ] Validate query parameters and request body.
* [ ] Check authentication and authorization.
* [ ] Investigate CORS configuration where browser access is involved.
* [ ] Inspect application logs and stack traces.
* [ ] Check database queries and business logic.
* [ ] Verify external API dependencies.
* [ ] Investigate timeout and rate-limit behavior.
* [ ] Check reverse proxy and gateway configuration.
* [ ] Verify API version and contract compatibility.
* [ ] Review environment and deployment configuration.
* [ ] Apply a targeted correction.
* [ ] Run API and integration tests.
* [ ] Monitor the endpoint after deployment.

# 🗁 Summary

Backend API errors can originate from request formatting, routing, authentication, validation, business logic, database operations, external dependencies, or infrastructure.

Begin by identifying the failing endpoint and reproducing the request. Inspect the HTTP status code, response body, headers, and backend logs to determine which layer is responsible.

Apply a targeted correction and verify the endpoint with valid and invalid requests, automated tests, and post-deployment monitoring.

A reliable API should provide predictable status codes, consistent response formats, meaningful error handling, and sufficient diagnostic information without exposing sensitive internal details.

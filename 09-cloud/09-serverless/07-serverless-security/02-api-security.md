# API Security

API security focuses on protecting application programming interfaces from unauthorized access, data exposure, abuse, and malicious requests.

In serverless architectures, APIs commonly act as the entry point for functions that execute business logic and access cloud resources.

An insecure API can expose sensitive information, allow unauthorized operations, consume excessive resources, or provide attackers with access to backend services.

API security requires multiple layers of protection, including authentication, authorization, input validation, rate limiting, encryption, monitoring, and secure error handling.

# 🗁 API Security Architecture

A secure serverless API uses several controls before allowing requests to reach application logic.

```mermaid id="9v3jkl"
flowchart TD
    A["Client Application"] --> B["HTTPS"]
    B --> C["API Gateway"]
    C --> D["Rate Limiting"]
    D --> E["Authentication"]
    E --> F["Authorization"]
    F --> G["Request Validation"]
    G --> H["Serverless Function"]
    H --> I["Database or External Service"]
    C --> J["API Logging"]
    H --> K["Application Monitoring"]
```

Each layer addresses a different security concern. A successful authentication check does not automatically authorize every requested operation.

# 🗁 API Security Fundamentals

Important API security concepts include:

* **Authentication:** Verifying the identity of a client or user.
* **Authorization:** Determining which operations and resources an identity may access.
* **Input validation:** Ensuring incoming data conforms to expected formats and constraints.
* **Rate limiting:** Restricting the number of requests allowed within a defined period.
* **Throttling:** Controlling request processing when traffic exceeds configured capacity.
* **Encryption:** Protecting information during transmission and storage.
* **Auditing:** Recording security-relevant activities for investigation.
* **Monitoring:** Detecting suspicious behavior and operational anomalies.

# 🗁 HTTPS and TLS

APIs should use HTTPS to protect communication between clients and servers.

HTTPS uses Transport Layer Security (TLS) to provide:

* Encryption in transit.
* Server authentication through certificates.
* Message integrity.
* Protection against network interception and modification.

Use current TLS configurations supported by the platform and avoid exposing sensitive API endpoints over unencrypted HTTP.

# 🗁 API Authentication

Authentication establishes the identity of an API caller.

Common authentication mechanisms include:

**API Keys**

API keys identify or control access for an application or client.

They are useful for application identification, quotas, and usage tracking, but should not be treated as sufficient user authentication for sensitive operations.

**OAuth 2.0**

OAuth 2.0 provides delegated authorization through access tokens and defined authorization flows.

It is commonly used when applications need controlled access to protected APIs.

**OpenID Connect**

OpenID Connect adds an identity layer on top of OAuth 2.0. It is commonly used for user authentication and identity claims.

**JSON Web Tokens**

JWTs are compact tokens that can carry signed claims. APIs must validate the signature, issuer, audience, expiration, and relevant authorization claims.

**Mutual TLS**

Mutual TLS allows both the client and server to authenticate using certificates.

It is useful for service-to-service communication where certificate-based identity is required.

# 🗁 API Authorization

Authorization determines which actions an authenticated identity can perform.

Common authorization models include:

* Role-Based Access Control (RBAC).
* Attribute-Based Access Control (ABAC).
* Resource-based authorization.
* Scope-based authorization.
* Policy-based authorization.

For example, a customer may view their own order but should not be allowed to view another customer's order merely by changing the order identifier in the request.

Authorization must be enforced on the server side for every protected operation.

# 🗁 Role-Based Access Control

RBAC assigns permissions through roles.

Example:

| Role | Permissions |
|---|---|
| Guest | View public resources |
| Customer | View and manage own resources |
| Manager | Manage assigned business resources |
| Administrator | Perform approved administrative operations |

A user should receive only the permissions required for their responsibilities.

# 🗁 JWT Validation

When an API uses JWT authentication, it should validate the token before trusting its claims.

Important checks include:

* Signature verification.
* Allowed signing algorithm.
* Issuer validation.
* Audience validation.
* Expiration validation.
* Not-before time validation where applicable.
* Required scopes or roles.
* Key rotation and trusted signing keys.

Never trust decoded JWT claims without validating the token's signature and required claims.

# 🗁 API Gateway Security

An API gateway provides a centralized location for applying API-level security controls.

Common capabilities include:

* Authentication integration.
* Authorization enforcement.
* Rate limiting.
* Request validation.
* Request and response transformation.
* TLS termination.
* IP filtering where supported.
* API version management.
* Access logging.
* Usage quotas.

A gateway does not eliminate the need for authorization checks inside application logic, especially when access depends on business data or resource ownership.

# 🗁 Input Validation

Every API request should be validated before application processing.

Validate:

* HTTP method.
* URL parameters.
* Query parameters.
* Request headers.
* Request body.
* Content type.
* Data types.
* Required fields.
* String lengths.
* Numeric ranges.
* Nested object structures.

Use schema validation where appropriate.

Example request:

```json id="s2p8v4"
{
  "name": "John",
  "email": "john@example.com",
  "age": 28
}
```

A validation schema might require:

* `name` to be a non-empty string.
* `email` to follow an accepted email format.
* `age` to be an integer within the application's allowed range.

Validation should be performed at the API boundary and reinforced wherever data enters sensitive application operations.

# 🗁 Common API Attacks

**Broken Object Level Authorization (BOLA)**

An attacker accesses another user's resource by changing an object identifier.

Mitigation: Verify resource ownership and permissions for every operation.

**Broken Authentication**

Weak or improperly implemented authentication allows unauthorized access.

Mitigation: Use established authentication protocols, secure token handling, and appropriate session controls.

**Injection Attacks**

Untrusted input changes the behavior of database queries or other commands.

Mitigation: Use parameterized queries, safe APIs, and strict input validation.

**Cross-Site Scripting (XSS)**

Untrusted content is interpreted as executable script in a browser.

Mitigation: Apply context-aware output encoding, safe rendering, and content security controls where relevant.

**Cross-Site Request Forgery (CSRF)**

A browser is tricked into making an unwanted authenticated request.

Mitigation: Use appropriate CSRF defenses for browser-based cookie authentication, such as anti-CSRF tokens and suitable cookie settings.

**Denial of Service (DoS)**

Excessive requests consume application or backend resources.

Mitigation: Apply rate limits, quotas, traffic filtering, timeouts, and capacity controls.

**Server-Side Request Forgery (SSRF)**

An attacker influences a server-side request to access unintended destinations.

Mitigation: Restrict outbound destinations, validate URLs, and block access to sensitive internal endpoints and metadata services.

# 🗁 Rate Limiting and Throttling

Rate limiting restricts how frequently a client can call an API.

Common strategies include:

* Fixed window.
* Sliding window.
* Token bucket.
* Leaky bucket.
* Per-user limits.
* Per-API-key limits.
* Per-IP limits.

Example:

```text id="f7b3e1"
Maximum requests: 100
Time window: 1 minute
Scope: Authenticated client

If the limit is exceeded:
Return HTTP 429 Too Many Requests
```

The actual limit should reflect application capacity, usage requirements, and abuse risks.

Rate limiting should also consider distributed clients and attackers who can rotate IP addresses.

# 🗁 CORS Configuration

Cross-Origin Resource Sharing (CORS) controls whether browser-based applications from one origin can access resources from another origin.

Important CORS settings include:

* Allowed origins.
* Allowed HTTP methods.
* Allowed request headers.
* Exposed response headers.
* Credential support.
* Preflight request handling.

Avoid allowing every origin when the application requires access only from specific trusted websites.

CORS is a browser security mechanism, not an authentication or authorization system.

# 🗁 API Versioning

API versioning helps maintain compatibility when an API changes.

Common approaches include:

* URI versioning: `/api/v1/users`
* Header versioning.
* Query parameter versioning.
* Media type versioning.

Security considerations include:

* Maintaining authentication across versions.
* Applying consistent authorization rules.
* Removing deprecated endpoints safely.
* Monitoring old client usage.
* Preventing weaker legacy versions from bypassing current controls.

# 🗁 Secure Error Handling

API error responses should provide enough information for clients to understand failures without exposing internal details.

Common HTTP status codes include:

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Do not expose stack traces, database details, internal hostnames, credentials, or sensitive implementation information in public responses.

# 🗁 API Security Headers

Security-related HTTP headers can help reduce certain browser and transport security risks.

Examples include:

* `Strict-Transport-Security`
* `Content-Security-Policy`
* `X-Content-Type-Options`
* `Referrer-Policy`
* `Cache-Control`

The appropriate headers depend on whether the API serves browser content, sensitive data, or machine-to-machine responses.

# 🗁 Secrets and Credential Protection

API credentials must be protected throughout their lifecycle.

Best practices include:

* Store secrets in managed secret services.
* Avoid embedding credentials in frontend applications.
* Rotate keys and tokens.
* Use short-lived credentials where practical.
* Restrict token scopes.
* Revoke compromised credentials.
* Avoid exposing credentials in logs.
* Use secure deployment configuration.

A frontend application cannot keep a secret merely by hiding it in JavaScript or a bundled configuration file.

# 🗁 API Monitoring and Auditing

Monitor API activity to identify suspicious access patterns and operational issues.

Important monitoring data includes:

* Request volume.
* Authentication failures.
* Authorization failures.
* HTTP status codes.
* Rate-limit violations.
* Unusual geographic or network patterns.
* Latency.
* Function invocation errors.
* Backend database errors.
* Unexpected traffic spikes.

Use correlation IDs to connect gateway requests, function executions, and backend operations.

Avoid collecting unnecessary personal information or logging sensitive credentials.

# 🗁 API Security Testing

A complete API security testing process should include:

**Authentication Testing**

* Test missing and invalid tokens.
* Test expired tokens.
* Verify issuer and audience validation.
* Check token scope enforcement.

**Authorization Testing**

* Attempt access to another user's resources.
* Test role boundaries.
* Verify permissions for each HTTP method.
* Check administrative endpoints.

**Input Testing**

* Submit malformed JSON.
* Test unexpected data types.
* Test oversized requests.
* Test injection payloads.
* Test invalid identifiers.

**Abuse Testing**

* Test rate limits.
* Test repeated authentication failures.
* Test large request volumes.
* Verify timeout and throttling behavior.

**Configuration Testing**

* Verify HTTPS enforcement.
* Review CORS settings.
* Check security headers.
* Review public endpoint exposure.
* Inspect gateway and function permissions.

# 🗁 AWS API Gateway Security Example

An API exposed through Amazon API Gateway can use several security controls:

* IAM authorization for AWS-authenticated callers.
* Cognito user pools for supported user authentication flows.
* Lambda authorizers for custom authorization logic.
* API keys and usage plans for client identification and quotas where supported.
* AWS WAF for supported web request filtering.
* CloudWatch for monitoring and logs.
* AWS CloudTrail for relevant API management activity.

The correct combination depends on the API's authentication model, caller types, and security requirements.

# 🗁 Practical Example: Secure User API

Consider a serverless user management API.

```mermaid id="t4z7r2"
flowchart TD
    A["Client"] --> B["HTTPS Request"]
    B --> C["API Gateway"]
    C --> D["JWT Validation"]
    D --> E["Authorization Check"]
    E --> F["Request Validation"]
    F --> G["User Function"]
    G --> H["Ownership Check"]
    H --> I["User Database"]
    G --> J["Audit Logging"]
    C --> K["Rate Limiting"]
```

The API supports:

* Creating user records.
* Retrieving user profiles.
* Updating user information.
* Deleting user records when authorized.

For every operation, the backend validates the caller's identity and checks whether the caller has permission to access the requested resource.

# 🗁 Practical Lab: Secure a Serverless API

**Objective:** Build an authenticated API with authorization, validation, and abuse protection.

**Tasks:**

1. Create an API gateway endpoint.
2. Configure HTTPS.
3. Select an authentication mechanism.
4. Validate access tokens or supported identity credentials.
5. Define user roles or permissions.
6. Connect the endpoint to a serverless function.
7. Validate request parameters and body data.
8. Implement resource ownership checks.
9. Configure rate limits or usage quotas.
10. Restrict CORS origins where applicable.
11. Configure secure error responses.
12. Enable API and function monitoring.
13. Test unauthorized and malformed requests.

**Expected Result:**

An API that authenticates callers, enforces resource-level authorization, validates incoming data, and applies appropriate traffic controls.

# 🗁 Common Mistakes

* Treating API keys as complete user authentication.
* Accepting JWTs without verifying their signatures.
* Failing to validate token issuer and audience.
* Checking authentication but not resource-level authorization.
* Assuming CORS protects an API from unauthorized access.
* Allowing unrestricted CORS origins.
* Returning detailed internal errors to clients.
* Ignoring rate limiting.
* Exposing secrets in frontend code.
* Trusting client-side validation.
* Applying inconsistent security policies across API versions.
* Logging access tokens or sensitive request bodies.

# 🗁 Knowledge Check

1. What is the difference between API authentication and authorization?
2. Why should a JWT signature be validated?
3. What is Broken Object Level Authorization?
4. Why are API keys insufficient for many user authentication scenarios?
5. What is the purpose of API rate limiting?
6. What is the difference between CORS and authentication?
7. How can parameterized queries prevent injection attacks?
8. Why should APIs avoid exposing stack traces?
9. What is the purpose of a Lambda authorizer?
10. Which tests should be performed before deploying a public API?

# 🗁 Summary

API security protects serverless application entry points from unauthorized access, malicious requests, data exposure, and resource abuse.

A secure API combines HTTPS, strong authentication, resource-level authorization, input validation, rate limiting, secure error handling, and continuous monitoring.

Security must be enforced across the API gateway, serverless function, and backend data services rather than relying on a single protective mechanism.

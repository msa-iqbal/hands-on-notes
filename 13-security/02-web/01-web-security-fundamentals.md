# Web Security Fundamentals

Web security fundamentals are the core concepts, principles, and mechanisms used to protect websites, web applications, APIs, and web infrastructure against cyber threats.

Understanding these fundamentals is essential for developers, software architects, system administrators, and security engineers who design, build, deploy, and maintain web applications.

A secure web application must protect users, data, application logic, communication channels, and infrastructure throughout the entire application lifecycle.

# 🗁 How Web Applications Work

A web application typically follows a client-server architecture.

* The client sends HTTP requests.
* DNS resolves the requested domain.
* Network infrastructure routes the traffic.
* The web server or reverse proxy receives the request.
* The application processes the request.
* The application communicates with databases or external services.
* The server returns an HTTP response.
* The browser processes and displays the response.

```mermaid
flowchart TD
    A["User"] --> B["Web Browser"]
    B --> C["DNS Resolution"]
    C --> D["Network Connection"]
    D --> E["HTTPS / TLS"]
    E --> F["Web Server / Reverse Proxy"]
    F --> G["Application Server"]
    G --> H["Authentication and Authorization"]
    G --> I["Business Logic"]
    I --> J["Database"]
    I --> K["External Services"]
    G --> L["HTTP Response"]
    L --> B
```

Every communication boundary and processing component can introduce security risks.

# 🗁 The Web Security Attack Surface

An attack surface is the collection of points through which an attacker could attempt to interact with or compromise a system.

A web application's attack surface may include:

| Component | Potential Attack Surface |
|---|---|
| Domain and DNS | DNS manipulation, domain takeover |
| Network | Unauthorized connections, traffic interception |
| Web Server | Insecure configuration, vulnerable software |
| Application | Injection, business logic vulnerabilities |
| Authentication | Password attacks, account takeover |
| Authorization | Privilege escalation, unauthorized resource access |
| API | Broken access control, excessive resource consumption |
| Database | SQL injection, excessive permissions |
| File Upload | Malicious files, path traversal |
| Browser | XSS, clickjacking |
| Dependencies | Known vulnerabilities, supply-chain compromise |
| Administration | Exposed management interfaces, weak credentials |

Reducing the attack surface means removing unnecessary functionality, restricting access, and securely configuring exposed components.

# 🗁 Fundamental Security Principles

### 🖆 Confidentiality

Confidentiality ensures that information is accessible only to authorized users and systems.

Examples:

* Encrypt sensitive communication.
* Restrict access to private records.
* Protect authentication credentials.
* Avoid exposing confidential information in URLs.
* Prevent unauthorized database access.

### 🖆 Integrity

Integrity ensures that information and operations cannot be modified without authorization.

Examples:

* Validate transaction ownership.
* Enforce database constraints.
* Protect administrative operations.
* Use HMACs or digital signatures when authenticated integrity is required.
* Maintain appropriate audit records.

### 🖆 Availability

Availability ensures that authorized users can access services and information when required.

Examples:

* Rate limiting.
* DDoS protection.
* Redundant infrastructure.
* Resource limits.
* Monitoring and alerting.
* Backup and recovery.

These three objectives are commonly known as the CIA triad.

# 🗁 Authentication and Authorization

Authentication and authorization are separate security responsibilities.

### 🖆 Authentication

Authentication verifies the identity of a user, application, or service.

Common authentication methods:

* Passwords.
* Multi-factor authentication.
* Passkeys.
* Client certificates.
* Federated identity providers.
* OAuth 2.0 and OpenID Connect.

### 🖆 Authorization

Authorization determines which resources and operations an authenticated identity can access.

Common authorization models:

* Role-Based Access Control (RBAC).
* Attribute-Based Access Control (ABAC).
* Relationship-Based Access Control (ReBAC).
* Access Control Lists (ACLs).

Example:

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Authenticate Identity"]
    B --> C{"Identity Valid?"}
    C -->|"No"| D["401 Unauthorized"]
    C -->|"Yes"| E["Evaluate Permissions"]
    E --> F{"Permission Granted?"}
    F -->|"No"| G["403 Forbidden"]
    F -->|"Yes"| H["Process Request"]
```

A valid login does not automatically grant access to every resource.

# 🗁 HTTP Security Fundamentals

HTTP is a stateless application-layer protocol used for communication between clients and servers.

Important HTTP concepts include:

* Request methods.
* Request headers.
* Request bodies.
* Response status codes.
* Response headers.
* Cookies.
* Caching.
* Content types.

### 🖆 HTTP Request Structure

Example:

```http
GET /api/users/42 HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer <access-token>
```

### 🖆 HTTP Response Structure

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "id": 42,
  "name": "Alex"
}
```

Security considerations:

* Validate incoming request data.
* Avoid exposing secrets in URLs.
* Use appropriate HTTP methods.
* Configure caching for sensitive responses.
* Return appropriate status codes.
* Avoid exposing internal implementation details.

# 🗁 HTTP Methods and Security

HTTP methods communicate the intended operation.

| Method | Typical Purpose | Security Consideration |
|---|---|---|
| GET | Retrieve resources | Should not perform state-changing operations |
| POST | Submit or create resources | Validate input and authorization |
| PUT | Replace a resource | Verify ownership and permissions |
| PATCH | Partially update a resource | Validate permitted fields |
| DELETE | Remove a resource | Verify deletion permissions |
| OPTIONS | Discover communication options | Configure CORS and supported methods carefully |
| HEAD | Retrieve response headers | Avoid unintended information disclosure |

GET requests should remain safe and should not perform state-changing operations. Operations that modify server state should use appropriate methods and protections.

# 🗁 HTTP Status Codes and Security

Correct HTTP status codes improve application behavior and security handling.

| Status Code | Meaning | Typical Security Use |
|---|---|---|
| 200 | OK | Successful request |
| 201 | Created | Resource created |
| 204 | No Content | Successful operation without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Authenticated identity lacks permission |
| 404 | Not Found | Resource unavailable or not disclosed |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 413 | Content Too Large | Request exceeds size limit |
| 415 | Unsupported Media Type | Unsupported content type |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |

Avoid returning stack traces, SQL errors, internal paths, or secrets in client-facing error responses.

# 🗁 HTTPS and TLS

HTTPS is HTTP communication protected by Transport Layer Security (TLS).

TLS provides:

* Confidentiality through encryption.
* Integrity protection for transmitted data.
* Authentication of the server through certificate validation.

Recommended practices:

* Enforce HTTPS.
* Use modern TLS configurations.
* Maintain valid certificates.
* Disable obsolete protocol versions.
* Configure secure cipher suites.
* Redirect HTTP traffic to HTTPS.
* Use HSTS where appropriate.
* Avoid mixed content.

HTTPS protects communication in transit, but it does not prevent application vulnerabilities such as SQL injection, XSS, or broken access control.

# 🗁 Same-Origin Policy

The Same-Origin Policy (SOP) is a browser security mechanism that restricts how scripts from one origin interact with resources from another origin.

An origin consists of:

* Scheme.
* Host.
* Port.

Example:

| URL | Origin Relationship |
|---|---|
| `https://example.com` | Original origin |
| `https://example.com/profile` | Same origin |
| `https://example.com:8443` | Different origin |
| `http://example.com` | Different origin |
| `https://api.example.com` | Different origin |

SOP reduces unauthorized cross-origin interactions between web documents.

# 🗁 Cross-Origin Resource Sharing

Cross-Origin Resource Sharing (CORS) allows servers to specify which browser origins may access cross-origin responses.

Example:

```typescript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: "https://app.example.com",
    methods: ["GET", "POST", "PUT"],
    credentials: true,
  }),
);
```

Important considerations:

* Avoid unrestricted origins for sensitive applications.
* Do not combine credentialed requests with wildcard origins.
* Allow only necessary methods and headers.
* Understand preflight requests.
* Do not use CORS as an authentication mechanism.

CORS primarily controls browser access to cross-origin responses. It does not prevent non-browser clients from making HTTP requests.

# 🗁 Cookies and Browser Storage

Web applications use browser storage mechanisms to maintain state and store application data.

Common mechanisms:

| Storage | Lifetime | Accessible to JavaScript | Typical Use |
|---|---|---|---|
| Cookies | Configurable | Depends on `HttpOnly` | Session identifiers |
| localStorage | Until removed | Yes | Non-sensitive persistent preferences |
| sessionStorage | Browser tab session | Yes | Temporary tab-specific state |
| IndexedDB | Persistent | Yes | Structured client-side storage |

### 🖆 Secure Cookie Attributes

Important cookie attributes include:

* `HttpOnly`: Prevents JavaScript from reading the cookie.
* `Secure`: Restricts cookie transmission to secure connections.
* `SameSite`: Controls cross-site cookie sending behavior.
* `Path`: Restricts the request paths where the cookie is sent.
* `Domain`: Controls the hosts that receive the cookie.
* `Max-Age`: Defines the cookie lifetime.

Example:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 30 * 60 * 1000,
});
```

Avoid storing long-lived sensitive authentication tokens in browser-accessible storage without carefully evaluating the risks.

# 🗁 Input Validation and Output Encoding

Input validation and output encoding address different security problems.

### 🖆 Input Validation

Input validation checks whether incoming data meets the application's expected requirements.

Examples:

* Data type validation.
* String length limits.
* Numeric ranges.
* Email format validation.
* Allowed file types.
* Request schema validation.

Example using Zod:

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
});

const result = userSchema.safeParse({
  name: "Alex Morgan",
  email: "alex@example.com",
});

if (!result.success) {
  throw new Error("Invalid input");
}
```

### 🖆 Output Encoding

Output encoding ensures that untrusted data is interpreted as data rather than executable content in its output context.

Examples:

* HTML encoding.
* HTML attribute encoding.
* JavaScript string encoding.
* URL encoding.
* CSS context encoding.

Use framework-provided escaping and safe DOM APIs whenever possible. Encoding must match the output context.

# 🗁 Database Security Fundamentals

Database security protects stored information and database operations.

Important controls include:

* Parameterized queries.
* Database authentication.
* Least-privilege permissions.
* Network access restrictions.
* Encryption.
* Audit logging.
* Backup and recovery.
* Secure credential management.

Example using PostgreSQL:

```typescript
const result = await db.query(
  "SELECT id, email FROM users WHERE email = $1",
  [email],
);
```

Parameterized queries prevent user-supplied values from being interpreted as SQL syntax.

# 🗁 API Security Fundamentals

APIs connect web applications with browsers, mobile applications, internal services, and external systems.

Important API security practices:

* Authentication.
* Authorization.
* Object-level access checks.
* Input validation.
* Rate limiting.
* Request size limits.
* Secure error handling.
* Token protection.
* Audit logging.
* Dependency management.

An API must independently enforce access control. Hiding buttons or restricting navigation in the frontend does not secure backend endpoints.

# 🗁 Common Web Security Vulnerabilities

The following table introduces major vulnerability categories.

| Vulnerability | Description | Primary Defense |
|---|---|---|
| SQL Injection | Untrusted input changes SQL behavior | Parameterized queries |
| XSS | Attacker-controlled content executes in a browser | Output encoding and sanitization |
| CSRF | Authenticated browser sends unintended requests | CSRF tokens and cookie policies |
| SSRF | Server accesses unintended destinations | Destination validation and egress controls |
| Clickjacking | User is tricked into interacting with embedded content | CSP `frame-ancestors` |
| Path Traversal | Attacker accesses unintended filesystem paths | Safe path handling and access restrictions |
| Command Injection | Input changes operating-system command execution | Avoid shell execution and validate arguments |
| Broken Access Control | Unauthorized resources or actions are accessible | Server-side authorization |
| Security Misconfiguration | Insecure system configuration | Secure configuration baselines |
| Vulnerable Components | Dependencies contain known weaknesses | Dependency scanning and patching |

# 🗁 Secure Web Application Architecture

A secure architecture combines security mechanisms across multiple layers.

```mermaid
flowchart TD
    A["Internet"] --> B["DDoS Protection"]
    B --> C["Network Firewall"]
    C --> D["Reverse Proxy / WAF"]
    D --> E["Application Gateway"]
    E --> F["Authentication"]
    F --> G["Authorization"]
    G --> H["Application Services"]
    H --> I["Database Access Layer"]
    I --> J["Protected Database"]

    H --> K["External Services"]
    H --> L["Centralized Logging"]
    J --> L
    F --> L
    G --> L
```

The architecture should also include:

* Secrets management.
* Network segmentation.
* TLS certificate management.
* Backup infrastructure.
* Vulnerability management.
* Security monitoring.
* Incident response.

# 🗁 Security Testing Fundamentals

Security testing verifies whether an application contains vulnerabilities and whether its security controls work correctly.

Common testing techniques:

### 🖆 Static Application Security Testing

Analyzes source code or compiled artifacts without executing the application.

### 🖆 Dynamic Application Security Testing

Tests a running application by sending requests and examining responses.

### 🖆 Software Composition Analysis

Identifies known vulnerabilities in third-party packages and dependencies.

### 🖆 Penetration Testing

Uses authorized security testing techniques to evaluate whether vulnerabilities can be exploited.

### 🖆 Fuzz Testing

Provides varied, unexpected, or malformed inputs to identify crashes, unexpected behavior, and security weaknesses.

### 🖆 Manual Security Review

Examines application architecture, business logic, access controls, and security-sensitive code.

# 🗁 Web Security Development Workflow

Security should be integrated into the software development lifecycle.

```mermaid
flowchart TD
    A["Requirements"] --> B["Threat Modeling"]
    B --> C["Secure Architecture"]
    C --> D["Implementation"]
    D --> E["Code Review"]
    E --> F["Automated Security Testing"]
    F --> G["Security Assessment"]
    G --> H["Deployment"]
    H --> I["Production Monitoring"]
    I --> J["Maintenance"]
    J --> B
```

# 🗁 Practical Exercises

Create a small Express and PostgreSQL application and complete the following exercises:

1. Implement user registration and authentication.
2. Store passwords using Argon2id.
3. Implement role-based authorization.
4. Add object-level ownership checks.
5. Validate request bodies using Zod.
6. Replace dynamic SQL construction with parameterized queries.
7. Configure secure session cookies.
8. Configure CORS for a specific frontend origin.
9. Add rate limiting to authentication endpoints.
10. Configure HTTP security headers.
11. Implement centralized security logging.
12. Scan dependencies for known vulnerabilities.
13. Test unauthorized access to protected resources.
14. Test the application's input validation.
15. Document the security architecture using Mermaid.

# 🗁 Key Takeaways

* Web security protects the entire web application ecosystem.
* The attack surface includes browsers, servers, APIs, databases, dependencies, and infrastructure.
* Confidentiality, integrity, and availability are fundamental security objectives.
* Authentication establishes identity, while authorization determines access.
* HTTPS protects data in transit but does not eliminate application vulnerabilities.
* Browser mechanisms such as SOP and CORS help control cross-origin interactions.
* Cookies and browser storage must be configured according to their security properties.
* Input validation and output encoding solve different security problems.
* Database and API security must be enforced on the server side.
* Security testing and continuous monitoring are essential throughout the application lifecycle.

# 🗁 Further Reading

* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
* [MDN Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
* [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)

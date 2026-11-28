# Security Checklist

A **Backend Security Checklist** is a structured set of security requirements used to protect an application, its APIs, infrastructure, data, and users.

Backend applications handle sensitive operations such as:

* User authentication.
* Authorization.
* Database access.
* Payment processing.
* File uploads.
* Personal information.
* External service integrations.
* Administrative operations.

A security checklist helps developers identify vulnerabilities, establish secure defaults, and verify that essential security controls are implemented before deploying an application.

Security should be part of the entire software development lifecycle rather than something added immediately before production.

# 🗁 Security Fundamentals

Backend security is built around several important principles.

**Confidentiality**

Only authorized users and systems should access sensitive information.

Examples:

* Encrypting sensitive data.
* Restricting database access.
* Protecting API credentials.
* Preventing unauthorized data disclosure.

**Integrity**

Data should not be modified by unauthorized users or processes.

Examples:

* Validating input.
* Enforcing authorization.
* Using database constraints.
* Verifying signed tokens and requests.

**Availability**

Applications and services should remain accessible to legitimate users.

Examples:

* Rate limiting.
* Resource limits.
* DDoS protection.
* Redundancy and backups.

These principles are commonly known as the CIA Triad.

# 🗁 Authentication Security

Authentication verifies the identity of a user or system.

A secure authentication implementation should cover the following areas.

**Password Storage**

* Never store plaintext passwords.
* Use a dedicated password-hashing algorithm.
* Prefer Argon2id where supported.
* Consider bcrypt or scrypt when appropriate.
* Use unique salts through the password-hashing library.
* Configure appropriate work factors.
* Never log passwords.

Example using Argon2:

```typescript
import argon2 from "argon2";

async function hashPassword(
  password: string,
): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id,
  });
}

async function verifyPassword(
  password: string,
  hash: string,
): Promise<boolean> {
  return argon2.verify(hash, password);
}
```

**Login Protection**

* Apply rate limiting to login endpoints.
* Use generic authentication error messages.
* Monitor repeated failed attempts.
* Protect against credential stuffing.
* Implement account recovery securely.
* Consider multi-factor authentication.
* Avoid account lockout policies that enable denial-of-service attacks.

**Session Management**

* Generate unpredictable session identifiers.
* Store session state securely.
* Rotate session identifiers after authentication.
* Invalidate sessions after logout.
* Expire inactive sessions.
* Revoke sessions after important security events.
* Use secure cookie settings when using cookie-based sessions.

**Token Security**

* Validate JWT signatures.
* Verify allowed signing algorithms.
* Validate issuer and audience where applicable.
* Validate expiration and not-before claims.
* Protect refresh tokens.
* Rotate refresh tokens when appropriate.
* Support token revocation strategies.
* Never place sensitive information inside JWT payloads.

# 🗁 Authorization Security

Authentication determines who a user is.

Authorization determines what that user is allowed to do.

A secure application must enforce authorization on the server for every protected operation.

**Role-Based Access Control**

Define permissions according to roles.

Example:

```typescript
type Role = "admin" | "editor" | "user";

const permissions: Record<Role, string[]> = {
  admin: [
    "users:read",
    "users:write",
    "users:delete",
  ],

  editor: [
    "users:read",
    "users:write",
  ],

  user: [
    "profile:read",
    "profile:update",
  ],
};
```

**Resource Ownership**

Verify that users can access only resources they are authorized to access.

Incorrect implementation:

```typescript
app.get("/users/:id", async (req, res) => {
  const user = await findUser(req.params.id);

  res.json(user);
});
```

This can expose another user's information if no authorization check exists.

Improved implementation:

```typescript
app.get("/users/:id", async (req, res) => {
  if (req.user.id !== req.params.id) {
    return res.status(403).json({
      error: "Forbidden",
    });
  }

  const user = await findUser(req.params.id);

  if (!user) {
    return res.status(404).json({
      error: "User not found",
    });
  }

  res.json(user);
});
```

In real applications, authorization should also account for administrative privileges and resource-specific policies.

**Authorization Checklist**

* Enforce permissions on the backend.
* Check resource ownership.
* Prevent privilege escalation.
* Avoid trusting client-supplied roles.
* Apply authorization to background jobs and internal services.
* Deny access by default.
* Test horizontal and vertical privilege escalation.
* Avoid exposing administrative functionality to ordinary users.

# 🗁 Input Validation and Sanitization

All external input should be considered untrusted.

Input may come from:

* HTTP request bodies.
* URL parameters.
* Query strings.
* HTTP headers.
* Uploaded files.
* WebSocket messages.
* Message queues.
* Third-party APIs.

**Validation**

Validation ensures that input matches the expected structure and constraints.

Example using Zod:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(100),

  email: z.string().email(),

  age: z.number().int().min(18).max(120),
});

const result = createUserSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json({
    error: "Invalid input",
    details: result.error.issues,
  });
}
```

**Sanitization**

Sanitization transforms input to reduce unsafe content where appropriate.

However, sanitization is not a replacement for context-aware output encoding, parameterized database queries, or correct HTML rendering.

**Input Validation Checklist**

* Validate request bodies.
* Validate query parameters.
* Validate path parameters.
* Validate HTTP headers when relevant.
* Enforce maximum input lengths.
* Restrict accepted data types.
* Reject unexpected fields where appropriate.
* Validate file metadata and content.
* Validate external service responses.
* Avoid trusting frontend validation.

# 🗁 SQL Injection Prevention

SQL injection occurs when untrusted input changes the structure of a database query.

Vulnerable example:

```typescript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

An attacker may supply input that changes the query's intended behavior.

Use parameterized queries:

```typescript
const result = await pool.query(
  "SELECT * FROM users WHERE email = $1",
  [email],
);
```

**SQL Injection Checklist**

* Use parameterized queries.
* Prefer ORM query APIs that safely bind values.
* Avoid concatenating user input into SQL.
* Validate dynamic table and column identifiers.
* Use database accounts with minimum required privileges.
* Avoid exposing raw database errors.
* Test query construction and filtering logic.

Remember that prepared statements protect values, but dynamic identifiers generally require explicit allowlisting.

# 🗁 NoSQL Injection Prevention

NoSQL injection occurs when untrusted input is interpreted as query operators or executable query logic.

Example of risky query construction:

```typescript
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password,
});
```

If the application accepts unexpected objects instead of strings, malicious query operators may alter the query.

A safer approach:

```typescript
const email = z.string().email().parse(
  req.body.email,
);

const user = await User.findOne({
  email,
});
```

**NoSQL Security Checklist**

* Validate input types.
* Reject unexpected query objects.
* Avoid passing raw request objects into database filters.
* Restrict query operators.
* Use safe database APIs.
* Apply least-privilege database permissions.
* Keep database drivers and libraries updated.

# 🗁 Cross-Site Scripting (XSS)

Cross-Site Scripting occurs when untrusted content is executed as JavaScript in a user's browser.

Common categories include:

* Stored XSS.
* Reflected XSS.
* DOM-based XSS.

Example of unsafe content:

```html
<div>
  <script>alert("XSS")</script>
</div>
```

Backend systems can contribute to XSS when they store or return untrusted content without proper handling.

**XSS Prevention Checklist**

* Apply context-aware output encoding.
* Avoid rendering untrusted HTML directly.
* Sanitize user-generated HTML when rich text is required.
* Use Content Security Policy.
* Use secure frontend rendering practices.
* Avoid unsafe DOM APIs.
* Configure cookies with appropriate protections.
* Test stored and reflected content.

Input sanitization alone does not prevent every form of XSS.

# 🗁 Cross-Site Request Forgery (CSRF)

CSRF occurs when an attacker tricks a user's browser into sending an unwanted authenticated request to an application.

It is particularly relevant to applications that authenticate users through automatically attached cookies.

**Prevention Techniques**

* Use CSRF tokens.
* Configure appropriate `SameSite` cookie attributes.
* Validate request origins where appropriate.
* Use secure cookie settings.
* Avoid state-changing operations through GET requests.
* Consider framework-provided CSRF protections.

Example cookie configuration:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
});
```

`SameSite` is an important defense, but it should not automatically be treated as a complete replacement for CSRF protection in every application.

For token-based authentication, consider how credentials are stored and transmitted before deciding whether CSRF protections are required.

# 🗁 Cross-Origin Resource Sharing (CORS)

CORS controls which browser origins can access resources from an API.

It is a browser-enforced policy, not an authentication or authorization mechanism.

Example Express configuration:

```typescript
import cors from "cors";

app.use(
  cors({
    origin: [
      "https://example.com",
      "https://admin.example.com",
    ],

    methods: [
      "GET",
      "POST",
      "PUT",
      "PATCH",
      "DELETE",
    ],

    credentials: true,
  }),
);
```

**CORS Security Checklist**

* Allow only trusted origins.
* Avoid reflecting arbitrary origins.
* Do not combine wildcard origins with credentialed requests.
* Restrict allowed methods.
* Restrict allowed headers.
* Understand preflight requests.
* Do not rely on CORS to protect sensitive endpoints.

# 🗁 Transport Security

Use HTTPS to protect data transmitted between clients and servers.

HTTPS uses TLS to provide confidentiality, integrity, and server authentication.

**TLS Checklist**

* Enforce HTTPS.
* Use modern TLS configurations.
* Keep certificates valid.
* Automate certificate renewal.
* Redirect HTTP traffic to HTTPS.
* Configure secure reverse-proxy communication.
* Avoid sending secrets through insecure channels.
* Enable HSTS where appropriate.
* Disable obsolete TLS versions and weak cipher suites.

Example HSTS header:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Only enable HSTS after HTTPS is correctly configured for the relevant domain and its subdomains.

# 🗁 Security Headers

HTTP security headers provide additional browser-side protections.

Common headers include:

| Header | Purpose |
| --- | --- |
| `Content-Security-Policy` | Restricts permitted content sources |
| `Strict-Transport-Security` | Enforces HTTPS in supporting browsers |
| `X-Content-Type-Options` | Prevents MIME-type sniffing |
| `Referrer-Policy` | Controls referrer information |
| `X-Frame-Options` | Helps restrict framing |
| `Permissions-Policy` | Controls access to selected browser features |

Example Express implementation using Helmet:

```bash
npm install helmet
```

```typescript
import helmet from "helmet";

app.use(helmet());
```

Review the generated headers and configure CSP according to the actual frontend architecture.

# 🗁 Secrets Management

Secrets include:

* Database passwords.
* API keys.
* JWT signing keys.
* OAuth client secrets.
* Encryption keys.
* Cloud credentials.
* SMTP passwords.

**Secrets Checklist**

* Never commit secrets to Git.
* Use environment variables or dedicated secret-management systems.
* Restrict access to secrets.
* Rotate compromised credentials.
* Avoid logging secret values.
* Separate development and production credentials.
* Use different credentials for different services.
* Remove unused credentials.
* Scan repositories for accidentally committed secrets.
* Avoid embedding secrets in frontend bundles.

Example:

```typescript
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}
```

For production environments, consider dedicated secret managers rather than relying exclusively on manually maintained environment files.

# 🗁 Database Security

Databases often contain the application's most valuable information.

**Database Security Checklist**

* Use dedicated database accounts.
* Apply least-privilege permissions.
* Require authentication.
* Restrict database network access.
* Encrypt connections.
* Encrypt sensitive stored data where required.
* Use parameterized queries.
* Apply database updates and security patches.
* Configure automated backups.
* Test backup restoration.
* Monitor suspicious database activity.
* Avoid exposing database ports publicly.
* Separate application and administrative accounts.

**Least Privilege Example**

An application account that only reads and writes application records should not automatically receive database superuser privileges.

Separate administrative access from ordinary application access.

# 🗁 File Upload Security

File uploads introduce security risks because uploaded content may be malicious or unexpectedly large.

**File Upload Checklist**

* Limit upload size.
* Restrict allowed file types.
* Validate actual file content.
* Do not trust filename extensions.
* Generate server-side filenames.
* Prevent path traversal.
* Store uploads outside executable application directories.
* Avoid executing uploaded content.
* Scan files when appropriate.
* Restrict access to private uploads.
* Use signed URLs for temporary object-storage access.
* Configure safe download headers.

Example validation:

```typescript
const allowedMimeTypes = [
  "image/jpeg",
  "image/png",
  "image/webp",
];

function isAllowedMimeType(mimeType: string): boolean {
  return allowedMimeTypes.includes(mimeType);
}
```

MIME-type validation alone is insufficient because clients can manipulate metadata. Inspect file signatures and content where appropriate.

# 🗁 API Security

APIs expose application functionality and should be protected at every layer.

**API Security Checklist**

* Authenticate protected endpoints.
* Enforce authorization.
* Validate all input.
* Apply rate limiting.
* Restrict request sizes.
* Use HTTPS.
* Configure CORS appropriately.
* Avoid exposing internal errors.
* Validate pagination parameters.
* Restrict expensive queries.
* Protect administrative endpoints.
* Version APIs deliberately.
* Document authentication requirements.
* Monitor suspicious activity.
* Avoid exposing unnecessary data.

**Mass Assignment Protection**

Avoid blindly passing request bodies into database update operations.

Risky:

```typescript
await User.updateOne(
  { _id: userId },
  req.body,
);
```

Safer:

```typescript
const update = {
  name: req.body.name,
  email: req.body.email,
};

await User.updateOne(
  { _id: userId },
  update,
);
```

Explicitly selecting permitted fields prevents clients from modifying protected properties such as roles, account status, or internal permissions.

# 🗁 Rate Limiting and Abuse Prevention

Rate limiting protects sensitive operations from excessive usage.

**Checklist**

* Apply limits to login attempts.
* Limit password-reset requests.
* Limit OTP generation and verification.
* Protect expensive endpoints.
* Use per-user or per-API-key limits.
* Use shared storage for distributed enforcement.
* Return HTTP 429 when appropriate.
* Monitor repeated violations.
* Consider infrastructure-level DDoS protection.

# 🗁 Error Handling and Information Disclosure

Error responses should help clients understand failures without exposing internal implementation details.

Avoid responses such as:

```json
{
  "error": "Database connection failed",
  "stack": "Error: connection refused at /app/src/database.ts:42"
}
```

Prefer:

```json
{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred."
}
```

Record technical details in protected server-side logs.

**Error Handling Checklist**

* Use centralized error handling.
* Avoid returning stack traces in production.
* Do not expose SQL queries.
* Avoid leaking filesystem paths.
* Avoid exposing internal hostnames.
* Use appropriate HTTP status codes.
* Keep client-facing messages predictable.
* Log enough context for debugging.
* Avoid logging secrets or sensitive personal information.

# 🗁 Logging and Auditing

Security logging helps detect suspicious activity and investigate incidents.

Useful security events include:

* Successful authentication.
* Failed authentication.
* Password changes.
* Permission changes.
* Account lockouts.
* API-key creation and revocation.
* Administrative actions.
* Sensitive data access.
* Configuration changes.
* Suspicious request patterns.

**Logging Checklist**

* Use structured logs.
* Record timestamps.
* Record relevant request identifiers.
* Identify authenticated actors.
* Record important authorization failures.
* Protect log storage.
* Restrict access to logs.
* Define retention policies.
* Avoid logging passwords, tokens, and secrets.
* Avoid unnecessarily recording sensitive personal data.
* Protect logs against unauthorized modification.

For audit records, capture who performed an action, what happened, when it happened, and the relevant target resource.

# 🗁 Dependency and Supply Chain Security

Backend applications depend on external packages, libraries, frameworks, and container images.

A vulnerable dependency can introduce security issues even when application code is correct.

**Dependency Security Checklist**

* Keep dependencies updated.
* Review security advisories.
* Remove unused packages.
* Use lockfiles.
* Audit dependency trees.
* Pin critical infrastructure versions appropriately.
* Use trusted package registries.
* Review package ownership and maintenance.
* Scan container images.
* Generate and review Software Bills of Materials (SBOMs) where appropriate.
* Protect CI/CD dependency installation.
* Avoid installing untrusted packages.

Useful commands:

```bash
npm audit
```

```bash
npm outdated
```

These commands help identify known vulnerabilities and outdated dependencies, but they do not replace a complete dependency-security process.

# 🗁 Infrastructure and Deployment Security

Application security also depends on deployment configuration.

**Infrastructure Checklist**

* Run containers as non-root users where practical.
* Use minimal container images.
* Avoid exposing unnecessary ports.
* Restrict network access.
* Apply least privilege to cloud identities.
* Secure SSH access.
* Disable unused services.
* Patch operating systems.
* Restrict administrative interfaces.
* Use secure container registries.
* Store secrets outside container images.
* Configure resource limits.
* Enable appropriate network monitoring.

**CI/CD Security Checklist**

* Protect production deployment permissions.
* Require reviews for sensitive changes.
* Protect repository secrets.
* Restrict workflow permissions.
* Pin third-party CI actions to trusted versions or immutable references.
* Secure build artifacts.
* Scan dependencies and images.
* Avoid exposing secrets in pipeline logs.
* Separate build and deployment privileges.
* Audit deployment activity.

# 🗁 Database Backup and Recovery Security

Backups protect against data loss, accidental deletion, ransomware, and infrastructure failures.

**Backup Checklist**

* Automate backups.
* Encrypt backup data.
* Restrict backup access.
* Store backups separately from primary infrastructure.
* Define retention policies.
* Test restoration regularly.
* Monitor backup failures.
* Protect backup credentials.
* Consider point-in-time recovery.
* Define recovery objectives.

Two important concepts:

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO)**

The target time within which a service should be restored.

A secure backup strategy must ensure that backups cannot be easily altered or deleted by an attacker who compromises the production environment.

# 🗁 Security Testing

Security testing helps discover vulnerabilities before attackers do.

Common testing approaches include:

**Static Application Security Testing (SAST)**

Analyzes source code without executing the application.

**Dynamic Application Security Testing (DAST)**

Tests a running application for security weaknesses.

**Software Composition Analysis (SCA)**

Identifies vulnerabilities in third-party dependencies.

**Penetration Testing**

Simulates attacks to evaluate application security.

**Configuration Auditing**

Reviews infrastructure, cloud services, and deployment settings.

**Security Testing Checklist**

* Test authentication and authorization.
* Test input validation.
* Test SQL and NoSQL injection resistance.
* Test XSS and CSRF protections.
* Test rate limits.
* Test file upload restrictions.
* Test access control.
* Scan dependencies.
* Scan container images.
* Test backup restoration.
* Review infrastructure configuration.
* Perform periodic penetration testing.

# 🗁 Common Web Application Security Risks

The OWASP Top 10 is a widely used awareness document for important web application security risks.

Its 2025 edition includes categories such as:

* Broken Access Control.
* Security Misconfiguration.
* Software Supply Chain Failures.
* Cryptographic Failures.
* Injection.
* Insecure Design.
* Authentication Failures.
* Software or Data Integrity Failures.
* Security Logging and Alerting Failures.
* Mishandling of Exceptional Conditions.

Use the OWASP Top 10 as a starting point for security reviews, not as an exhaustive security specification.

# 🗁 Production Security Checklist

Use the following checklist when preparing a backend application for production.

**Authentication and Authorization**

* [ ] Passwords are securely hashed.
* [ ] Login endpoints have appropriate rate limits.
* [ ] Authentication tokens are securely validated.
* [ ] Sessions are protected and expire appropriately.
* [ ] Authorization is enforced server-side.
* [ ] Resource ownership is checked.
* [ ] Administrative permissions are restricted.
* [ ] Account recovery is protected.

**Input and API Security**

* [ ] All external input is validated.
* [ ] SQL queries use parameterized values.
* [ ] NoSQL query objects are validated.
* [ ] Mass assignment is prevented.
* [ ] Request sizes are restricted.
* [ ] File uploads are validated.
* [ ] CORS is configured appropriately.
* [ ] Sensitive endpoints have rate limits.

**Transport and Data Protection**

* [ ] HTTPS is enforced.
* [ ] TLS is configured securely.
* [ ] Security headers are configured.
* [ ] Secrets are stored securely.
* [ ] Sensitive data is encrypted where required.
* [ ] Database connections are protected.
* [ ] Backups are encrypted.
* [ ] Backup restoration is tested.

**Application and Infrastructure**

* [ ] Production errors do not expose internal details.
* [ ] Dependencies are audited.
* [ ] Containers use appropriate security settings.
* [ ] Database access follows least privilege.
* [ ] Network access is restricted.
* [ ] CI/CD permissions are controlled.
* [ ] Unnecessary services and ports are disabled.
* [ ] Production configuration is validated.

**Monitoring and Incident Response**

* [ ] Security events are logged.
* [ ] Logs are protected.
* [ ] Suspicious activity is monitored.
* [ ] Alerts are configured.
* [ ] Incident-response procedures exist.
* [ ] Credential rotation procedures exist.
* [ ] Recovery procedures are documented.

# 🗁 Common Security Mistakes

**Trusting Frontend Validation**

Frontend validation improves user experience but does not protect backend systems.

Always validate input on the server.

**Using Authentication Without Authorization**

A logged-in user is not automatically authorized to access every resource.

**Storing Plaintext Passwords**

Passwords must be hashed using an appropriate password-hashing algorithm.

**Committing Secrets to Git**

Credentials in source control can remain accessible through repository history even after the visible file is changed.

**Returning Internal Errors**

Stack traces and database errors can expose implementation details.

**Using Wildcard CORS Without Understanding the Consequences**

Overly broad CORS configuration can expose browser-accessible resources to unintended origins.

**Trusting Proxy Headers Blindly**

Client IP addresses can be manipulated when proxy trust is configured incorrectly.

**Ignoring Dependency Vulnerabilities**

An outdated package can introduce a known vulnerability into an otherwise secure application.

**Testing Security Only Before Release**

Security must be maintained continuously through development, deployment, monitoring, and maintenance.

# 🗁 Security Development Workflow

A practical security workflow can be organized into these stages:

```text
Requirements
     │
     ▼
Threat Modeling
     │
     ▼
Secure Architecture
     │
     ▼
Secure Implementation
     │
     ▼
Code and Dependency Review
     │
     ▼
Automated Security Testing
     │
     ▼
Deployment Security Checks
     │
     ▼
Production Monitoring
     │
     ▼
Incident Response
     │
     ▼
Continuous Improvement
```

Security controls should be included in architecture decisions, code reviews, CI/CD pipelines, and production operations.

# 🗁 Practical Exercises

**Exercise: Review Authentication Security**

Inspect your authentication implementation.

Verify password hashing, login rate limiting, session expiration, token validation, and account recovery.

**Exercise: Test Authorization**

Create two user accounts.

Attempt to access and modify each other's resources.

Verify that the backend rejects unauthorized operations.

**Exercise: Prevent SQL Injection**

Identify unsafe query construction.

Replace string concatenation with parameterized queries.

**Exercise: Validate API Input**

Use Zod to validate request bodies, query parameters, and path parameters.

Reject unexpected or invalid input.

**Exercise: Secure File Uploads**

Build an upload endpoint with:

* File size restrictions.
* File type allowlists.
* Content validation.
* Randomized filenames.
* Safe storage.
* Access control.

**Exercise: Configure Security Headers**

Install Helmet in an Express application.

Inspect the response headers and configure an appropriate Content Security Policy.

**Exercise: Audit Dependencies**

Run dependency audits.

Review vulnerabilities and update affected packages.

**Exercise: Implement Security Logging**

Record authentication failures, permission changes, and administrative actions.

Verify that tokens and passwords are never written to logs.

**Exercise: Perform a Security Review**

Use the production security checklist to inspect an existing backend application.

Document each finding, its severity, and the proposed remediation.

# 🗁 Key Takeaways

* Backend security protects application code, APIs, data, and infrastructure.
* Authentication verifies identity; authorization controls permissions.
* Passwords must be stored using secure password-hashing algorithms.
* All external input must be validated.
* Parameterized queries prevent SQL injection through untrusted values.
* HTTPS and secure TLS configuration protect data in transit.
* Secrets must never be exposed through source control or logs.
* Rate limiting helps protect sensitive operations from abuse.
* Security headers provide additional browser-side protections.
* Dependency and infrastructure security are part of application security.
* Backups, monitoring, and incident response support operational resilience.
* Security is a continuous process, not a one-time checklist.

# 🗁 Further Reading

* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
* [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

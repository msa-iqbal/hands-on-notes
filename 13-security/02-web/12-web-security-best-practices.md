# Web Security Best Practices

Web security best practices are a collection of engineering principles, implementation techniques, and operational procedures used to protect web applications, APIs, infrastructure, and user data against security threats.

A secure web application requires more than a firewall or an authentication system. Security must be integrated throughout the software development lifecycle, from architecture and coding to deployment, monitoring, and maintenance.

Modern web applications commonly involve browsers, frontend frameworks, backend services, databases, external APIs, cloud infrastructure, and third-party dependencies. Each component introduces potential attack surfaces that must be identified and controlled.

This document consolidates essential security practices for designing, developing, deploying, and maintaining secure web applications.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How to establish a secure web application architecture.
* How to protect application inputs and outputs.
* How to implement secure authentication and authorization.
* How to protect sessions, cookies, and tokens.
* How to prevent common web vulnerabilities.
* How to secure APIs and database interactions.
* How to manage dependencies and application secrets.
* How to configure secure HTTP communication.
* How to implement security logging and monitoring.
* How to integrate security testing into development workflows.

# 🗁 Security by Design

### 🖆 What Is Security by Design?

Security by Design means incorporating security requirements into an application's architecture and development process from the beginning rather than treating security as a final deployment task.

Security decisions should be considered during:

* Requirement analysis.
* System architecture.
* Database design.
* API design.
* Implementation.
* Testing.
* Deployment.
* Maintenance.

For example, a document-management application should define ownership and access permissions when designing its data model, rather than adding authorization checks after the application is complete.

### 🖆 Security by Default

Security by Default means that an application starts with restrictive security settings.

Examples:

* Users receive only the permissions they need.
* Private resources are inaccessible without authorization.
* Debugging interfaces are disabled in production.
* Sensitive responses are not cached unnecessarily.
* Unnecessary network services are disabled.
* Security headers are configured.
* Database accounts have restricted privileges.

### 🖆 Least Privilege

The Principle of Least Privilege requires every user, service, process, and component to receive only the permissions necessary for its responsibilities.

For example:

```text
Application Architecture
│
├── Public API
│   └── Access to public resources
│
├── User Service
│   └── Access to user-related records
│
├── Payment Service
│   └── Access to payment operations
│
└── Reporting Service
    └── Read-only reporting access
```

Avoid giving every service unrestricted access to the entire database or filesystem.

### 🖆 Defense in Depth

Defense in Depth uses multiple independent security controls to protect important resources.

For example:

1. A firewall restricts network access.
2. TLS protects communication.
3. Authentication verifies user identity.
4. Authorization restricts resource access.
5. Input validation rejects invalid data.
6. Database permissions restrict operations.
7. Monitoring detects suspicious activity.

If one control fails, other controls may still reduce the impact.

# 🗁 Secure Application Architecture

### 🖆 Separate Application Layers

A well-structured application separates responsibilities between its components.

```mermaid
flowchart TD
    A["Browser or Client"] --> B["Reverse Proxy / WAF"]
    B --> C["Frontend or Web Server"]
    C --> D["API Layer"]
    D --> E["Authentication and Authorization"]
    E --> F["Business Logic"]
    F --> G["Database Layer"]
    F --> H["External Services"]
    D --> I["Security Logging"]
    F --> I
```

Security responsibilities should be enforced at the appropriate layers.

For example, frontend validation improves usability, but the backend must independently validate every security-sensitive request.

### 🖆 Minimize Attack Surface

An attack surface is the collection of entry points through which an attacker might interact with an application or its infrastructure.

Reduce the attack surface by:

* Removing unused endpoints.
* Disabling unnecessary services.
* Restricting administrative interfaces.
* Removing unused dependencies.
* Limiting exposed network ports.
* Restricting file upload capabilities.
* Avoiding unnecessary third-party integrations.
* Removing development and debugging endpoints from production.

### 🖆 Trust Boundaries

A trust boundary separates components with different security assumptions.

Examples include:

* Browser and backend.
* Backend and database.
* Application and external API.
* Public network and private network.
* User account and administrator account.
* Trusted files and uploaded files.

Never assume that data crossing a trust boundary is trustworthy.

### 🖆 Fail Securely

When a security-related operation fails, the application should avoid granting unintended access.

Examples:

* If authorization fails, deny access.
* If session validation fails, reject the request.
* If a permission service is unavailable, do not silently grant permissions.
* If file validation fails, do not process the file.
* If a security configuration is missing, fail startup rather than using insecure defaults.

# 🗁 Input Validation

### 🖆 Validate All Untrusted Input

Every value received from an external source should be treated as untrusted.

Common input sources include:

* Query parameters.
* URL path parameters.
* Request headers.
* Request bodies.
* Cookies.
* Uploaded files.
* WebSocket messages.
* External API responses.
* Queue messages and background-job payloads.

Validate data on the server, even when the frontend already performs validation.

### 🖆 Use Allowlist Validation

Allowlist validation defines the values or formats that an application accepts.

Example:

```javascript
function validateUsername(username) {
  return (
    typeof username === "string" &&
    /^[a-zA-Z0-9_]{3,30}$/.test(username)
  );
}
```

This accepts usernames containing letters, numbers, and underscores within a defined length.

Avoid relying exclusively on blocklists that attempt to identify every malicious input.

### 🖆 Validate Data Types and Lengths

Define explicit constraints for application fields.

Example:

```javascript
const userSchema = {
  username: {
    type: "string",
    minLength: 3,
    maxLength: 30
  },
  age: {
    type: "integer",
    minimum: 18,
    maximum: 120
  }
};
```

Use a maintained validation library or schema validator in production.

Validation should cover:

* Required fields.
* Data types.
* Length limits.
* Numeric ranges.
* Allowed values.
* Nested object structures.
* Unexpected properties.

### 🖆 Validate Business Rules

Syntactically valid data may still violate application rules.

For example:

```javascript
if (order.quantity > product.availableStock) {
  throw new Error("Insufficient stock");
}
```

Business-rule validation must be enforced on the server and should be protected against concurrent operations where necessary.

# 🗁 Output Encoding

### 🖆 What Is Output Encoding?

Output encoding transforms data so that it is interpreted as data rather than executable syntax in a particular output context.

It is essential for preventing injection vulnerabilities, particularly Cross-Site Scripting.

The correct encoding depends on where the data is placed.

| Context | Security practice |
|---|---|
| HTML text | HTML entity encoding |
| HTML attributes | Attribute-safe encoding |
| JavaScript strings | Avoid dynamic interpolation; use safe serialization and context-aware handling |
| URL parameters | URL encoding |
| CSS values | Avoid untrusted CSS construction |
| SQL statements | Parameterized queries |

### 🖆 Use Safe DOM APIs

Prefer:

```javascript
element.textContent = userInput;
```

Avoid inserting untrusted content through:

```javascript
element.innerHTML = userInput;
```

When rich HTML is required, use a maintained HTML sanitization library with an explicit allowlist.

### 🖆 Avoid Unsafe Template Rendering

Template engines often provide automatic output escaping.

Do not disable escaping for untrusted values unless the content has been appropriately sanitized for its intended context.

# 🗁 Authentication Security

### 🖆 Use Established Authentication Mechanisms

Authentication verifies the identity of a user or service.

Implement authentication using maintained frameworks and libraries where possible.

Important practices include:

* Secure password verification.
* Multi-factor authentication.
* Account recovery protection.
* Login attempt monitoring.
* Session invalidation.
* Secure token handling.
* Protection against credential stuffing.

### 🖆 Secure Password Storage

Never store plaintext passwords.

Use an established password-hashing algorithm such as:

* Argon2id.
* bcrypt.
* scrypt.

Use an appropriately configured work factor and unique salt for each password.

Do not use fast general-purpose hashes such as plain SHA-256 as password-storage algorithms.

### 🖆 Multi-Factor Authentication

MFA requires multiple independent authentication factors.

Common factors include:

* Something the user knows.
* Something the user possesses.
* Something the user is.

Prefer phishing-resistant authentication methods, such as passkeys using WebAuthn, where practical.

### 🖆 Protect Account Recovery

Password reset and account recovery endpoints are security-sensitive.

Best practices:

* Use cryptographically random reset tokens.
* Store only a secure representation of reset tokens where appropriate.
* Apply short expiration periods.
* Make tokens single-use.
* Bind recovery operations to the intended account.
* Rate-limit recovery requests.
* Avoid revealing whether an account exists.
* Invalidate relevant sessions after recovery.

# 🗁 Authorization Security

### 🖆 Enforce Authorization on Every Sensitive Request

Authentication alone does not grant permission to access every resource.

Every sensitive operation should verify whether the authenticated identity is authorized to perform the requested action on the requested resource.

Example:

```javascript
async function getDocument(req, res) {
  const document = await Document.findById(
    req.params.id
  );

  if (!document) {
    return res.status(404).json({
      message: "Document not found"
    });
  }

  if (document.ownerId !== req.user.id) {
    return res.status(403).json({
      message: "Forbidden"
    });
  }

  return res.json(document);
}
```

The example illustrates ownership checking. Production applications should use a consistent authorization layer and consider whether revealing resource existence is appropriate.

### 🖆 Prevent Insecure Direct Object References

IDOR occurs when an application exposes an object identifier without correctly checking access permissions.

Never assume that a user is authorized merely because they know a record ID.

Verify access based on ownership, role, tenant, and other applicable policies.

### 🖆 Use Centralized Authorization

Centralize permission checks where possible.

For example:

```javascript
function canAccessDocument(user, document) {
  return (
    user.id === document.ownerId ||
    user.permissions.includes("documents:read:any")
  );
}
```

In complex systems, use a dedicated policy engine or established authorization framework rather than scattering inconsistent permission logic throughout route handlers.

### 🖆 Deny by Default

If the application cannot establish that an operation is authorized, deny it.

Avoid fallback behavior that grants access when permission metadata is missing or an authorization service fails.

# 🗁 Session and Cookie Security

### 🖆 Use Secure Session Identifiers

Session identifiers should be:

* Cryptographically unpredictable.
* Sufficiently long.
* Generated by trusted server-side code or a maintained session framework.
* Invalidated on logout.
* Rotated after authentication or privilege changes when appropriate.

Avoid storing sensitive session information directly in client-readable identifiers.

### 🖆 Configure Cookie Attributes

Example:

```http
Set-Cookie: __Host-session=opaque-value; Path=/; Secure; HttpOnly; SameSite=Lax
```

Important attributes:

* `Secure`: Sends the cookie only over HTTPS.
* `HttpOnly`: Prevents ordinary JavaScript access.
* `SameSite`: Restricts cross-site cookie sending.
* `Path`: Controls cookie path scope.
* `Domain`: Controls cookie domain scope.

### 🖆 Protect Against CSRF

For cookie-authenticated applications, use appropriate CSRF defenses.

Depending on the architecture, these may include:

* Synchronizer tokens.
* Signed double-submit cookies.
* SameSite cookie attributes.
* Origin validation.
* Framework-provided CSRF protection.

CORS is not a replacement for CSRF protection.

### 🖆 Session Lifecycle Management

Implement:

* Idle expiration.
* Absolute expiration where appropriate.
* Session rotation after login.
* Session invalidation after logout.
* Revocation after password changes when appropriate.
* Session management for suspicious activity.
* Secure handling of concurrent sessions.

# 🗁 API Security

### 🖆 Authenticate API Requests

Protect private endpoints with appropriate authentication.

Common mechanisms include:

* Secure server-side sessions.
* OAuth 2.0 access tokens.
* OpenID Connect.
* Mutual TLS for selected service-to-service environments.
* API keys for appropriate service identification use cases.

API keys should not be treated as user authentication or authorization by themselves.

### 🖆 Validate API Payloads

Validate:

* Content type.
* Request structure.
* Required fields.
* Field types.
* Maximum payload size.
* Allowed values.
* Nested objects.
* Business constraints.

Reject unexpected or unsupported input where appropriate.

### 🖆 Implement Rate Limiting

Rate limiting helps control excessive request volume.

Apply limits to sensitive operations such as:

* Login.
* Password reset.
* OTP verification.
* Registration.
* Search endpoints.
* Expensive report generation.
* Public APIs.

Use appropriate identity and network-based dimensions. Distributed deployments generally need a shared rate-limit store or gateway-level enforcement.

### 🖆 Prevent Mass Assignment

Mass assignment occurs when applications bind untrusted request properties directly to sensitive database fields.

Avoid:

```javascript
await User.findByIdAndUpdate(req.user.id, req.body);
```

Prefer explicitly selecting allowed fields:

```javascript
const updates = {
  displayName: req.body.displayName,
  timezone: req.body.timezone
};

await User.findByIdAndUpdate(
  req.user.id,
  updates,
  { new: true, runValidators: true }
);
```

Never allow clients to modify privileged fields such as roles, permissions, account ownership, or verification status through ordinary profile-update endpoints.

### 🖆 Use API Versioning and Deprecation

Maintain an explicit API lifecycle.

* Document supported versions.
* Remove obsolete endpoints safely.
* Disable deprecated functionality.
* Avoid exposing internal administrative APIs.
* Maintain consistent authentication and authorization across versions.

### 🖆 Set Request and Response Limits

Protect application resources by restricting:

* Request body size.
* Upload size.
* Pagination limits.
* Query complexity.
* Processing time.
* Concurrent operations.
* Response size.

These controls help reduce resource-exhaustion attacks.

# 🗁 Database Security

### 🖆 Use Parameterized Queries

Never construct SQL statements by concatenating untrusted input.

Unsafe:

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

Safer:

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

Parameterized queries separate SQL structure from user-supplied values.

### 🖆 Apply Database Least Privilege

Use separate database accounts for different application responsibilities.

For example:

| Account | Permissions |
|---|---|
| Application account | Required application operations |
| Reporting account | Read-only access to reporting data |
| Migration account | Schema changes |
| Backup account | Required backup privileges |
| Administrator account | Controlled administrative operations |

Do not run the ordinary application using a database superuser account.

### 🖆 Protect Sensitive Data

Classify information according to its sensitivity.

Examples:

* Public information.
* Internal application data.
* Personal information.
* Authentication credentials.
* Financial information.
* Security-sensitive configuration.

Use encryption where appropriate, restrict access, and define retention policies.

### 🖆 Secure Database Connections

* Use encrypted connections when appropriate.
* Restrict network access.
* Verify TLS certificates.
* Avoid exposing database ports publicly.
* Use secure credential management.
* Monitor database authentication failures.
* Apply regular security updates.

### 🖆 Manage Backups Securely

Backups often contain the same sensitive information as production databases.

Protect them through:

* Encryption at rest.
* Restricted access.
* Secure transfer.
* Retention policies.
* Backup integrity verification.
* Recovery testing.
* Separation from production credentials.

# 🗁 File Upload and Download Security

### 🖆 Validate Uploaded Files

Never trust the filename or MIME type supplied by a client.

Apply multiple validation layers:

* File size limits.
* Allowed extension lists.
* MIME-type checks.
* File signature inspection.
* Format-specific parser validation.
* Malware scanning where appropriate.
* Safe archive handling.

### 🖆 Generate Server-Controlled Filenames

Use unpredictable server-generated identifiers for stored files.

Keep the original filename as metadata rather than using it as the storage path.

### 🖆 Store Uploads Safely

* Store private files outside the public web root.
* Apply restrictive permissions.
* Prevent execution of uploaded content.
* Separate public and private storage.
* Use a dedicated storage service where practical.
* Enforce authorization on downloads.

### 🖆 Prevent Path Traversal

Resolve file paths against a trusted storage root and enforce containment.

Prefer opaque identifiers mapped to server-controlled storage locations.

### 🖆 Protect Downloads

Before returning a file:

1. Authenticate the requester when required.
2. Authorize access to the specific file.
3. Retrieve trusted file metadata.
4. Validate the storage location.
5. Set an appropriate content type.
6. Use safe content-disposition behavior.
7. Avoid exposing sensitive filesystem paths.

# 🗁 Cryptography and Data Protection

### 🖆 Use Modern Cryptographic Algorithms

Select well-established, maintained cryptographic implementations.

Common choices include:

| Requirement | Recommended approach |
|---|---|
| Password storage | Argon2id, bcrypt, or scrypt |
| Symmetric encryption | Authenticated encryption such as AES-GCM |
| Message authentication | HMAC |
| Digital signatures | Ed25519 or appropriate RSA/ECDSA schemes |
| Key exchange | Modern authenticated key exchange protocols |
| Secure transport | TLS 1.2 or TLS 1.3, with modern configuration |

Choose algorithms and parameters according to current standards and the application's threat model.

### 🖆 Prefer Authenticated Encryption

Encryption alone does not necessarily provide integrity or authenticity.

Authenticated encryption schemes such as AES-GCM provide confidentiality and integrity protection when used correctly.

Never reuse a nonce with the same key in schemes where nonce uniqueness is required.

### 🖆 Protect Cryptographic Keys

* Use a dedicated secrets or key-management system.
* Restrict key access.
* Rotate keys according to risk and policy.
* Separate encryption keys from encrypted data.
* Maintain recovery procedures.
* Audit sensitive key operations.
* Avoid embedding private keys in source code.

### 🖆 Minimize Sensitive Data Collection

Do not collect or retain information without a clear business requirement.

Reducing stored sensitive information reduces the impact of a potential breach.

# 🗁 Transport and Browser Security

### 🖆 Enforce HTTPS

Use HTTPS for all application traffic that carries sensitive or authenticated information.

Configure TLS with modern protocol versions and secure cipher suites.

Avoid transmitting passwords, tokens, session identifiers, or personal information over plaintext HTTP.

### 🖆 Configure HSTS

Use HTTP Strict Transport Security after confirming HTTPS availability across the intended domain scope.

Example:

```http
Strict-Transport-Security: max-age=31536000
```

Use `includeSubDomains` only when every affected subdomain is ready for HTTPS.

### 🖆 Configure Security Headers

Useful headers include:

```http
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'
X-Frame-Options: DENY
```

Adapt policies to the application's requirements and browser compatibility needs.

### 🖆 Configure CORS Carefully

CORS should allow only the origins and methods required by the application.

Avoid unrestricted origin reflection and overly broad credentialed cross-origin access.

CORS is a browser-enforced response-sharing policy, not an API access-control mechanism.

# 🗁 Dependency and Supply Chain Security

### 🖆 Keep Dependencies Updated

Third-party packages can introduce vulnerabilities into an otherwise secure application.

Maintain an inventory of dependencies and regularly review security advisories.

Useful practices:

* Update vulnerable packages.
* Remove unused dependencies.
* Pin or constrain versions appropriately.
* Review dependency changes.
* Monitor transitive dependencies.
* Use supported runtime versions.
* Verify package provenance where possible.

### 🖆 Use Automated Dependency Scanning

Integrate tools such as:

* npm audit.
* Dependabot.
* Snyk.
* OWASP Dependency-Check.
* Software composition analysis tools.

Automated findings should be prioritized according to exploitability, exposure, and application impact.

### 🖆 Protect the Build Pipeline

CI/CD systems are part of the application's security boundary.

Protect them through:

* Strong access controls.
* Protected branches.
* Required code reviews.
* Restricted deployment credentials.
* Secure build environments.
* Dependency integrity checks.
* Artifact provenance.
* Secret scanning.
* Controlled release approvals.

### 🖆 Generate a Software Bill of Materials

An SBOM describes the software components included in an application.

It can help organizations identify affected components when a new vulnerability is disclosed.

Maintain SBOMs for important releases and use a format such as SPDX or CycloneDX.

# 🗁 Secrets Management

### 🖆 Never Commit Secrets

Do not commit the following to version control:

* Database passwords.
* API keys.
* Access tokens.
* Private keys.
* Session-signing secrets.
* Cloud credentials.
* Encryption keys.

Use secret-management systems or protected deployment configuration.

### 🖆 Use Environment Variables Appropriately

Environment variables are useful for injecting deployment configuration.

However, they are not a complete secrets-management solution.

Consider:

* Process visibility.
* Crash dumps.
* Debug output.
* Container configuration.
* CI/CD logs.
* Developer machine security.

Use dedicated secret stores when stronger lifecycle management and access auditing are required.

### 🖆 Rotate Compromised Secrets

When a secret is exposed:

1. Identify the affected credential.
2. Revoke or rotate it.
3. Identify affected systems.
4. Review access logs.
5. Remove the exposed secret from active configuration.
6. Investigate the exposure source.
7. Review and update the secret-handling process.

Removing a secret from the latest commit does not remove it from historical Git commits or previously distributed artifacts.

# 🗁 Error Handling and Logging

### 🖆 Avoid Exposing Internal Errors

Do not return sensitive implementation details to clients.

Avoid exposing:

* Stack traces.
* Database connection strings.
* Filesystem paths.
* Internal IP addresses.
* Environment variables.
* Secret values.
* SQL query details.
* Internal service credentials.

Use generic client-facing errors and retain appropriate diagnostic details in protected logs.

### 🖆 Implement Structured Logging

Structured logs make security events easier to search and analyze.

Example:

```javascript
logger.warn({
  event: "authorization_denied",
  userId: req.user?.id,
  resourceType: "document",
  resourceId: req.params.id,
  requestId: req.id
});
```

Avoid logging passwords, access tokens, session identifiers, or unnecessary personal information.

### 🖆 Log Security-Relevant Events

Important events include:

* Authentication success and failure.
* Password reset requests.
* Account lockouts.
* Permission changes.
* Administrative operations.
* Access-denied events.
* Sensitive data exports.
* Configuration changes.
* Secret-management operations.
* Unusual API usage.

### 🖆 Protect Log Integrity

Logs should have appropriate access controls and retention policies.

Consider centralized logging, protected storage, access auditing, and tamper-resistant retention mechanisms.

### 🖆 Implement Alerting

Generate alerts for meaningful security events, such as:

* Repeated failed login attempts.
* Unusual privilege escalation.
* Suspicious administrative activity.
* Unexpected data exports.
* Repeated authorization failures.
* Unusual service-to-service access.

Avoid generating excessive alerts that obscure important incidents.

# 🗁 Infrastructure and Deployment Security

### 🖆 Secure Production Configuration

Production should not expose development functionality.

Disable or restrict:

* Debug endpoints.
* Development dashboards.
* Test credentials.
* Verbose error pages.
* Unnecessary management interfaces.
* Sample data endpoints.
* Unused services.

### 🖆 Restrict Network Access

Apply network segmentation and firewall rules.

For example:

```mermaid
flowchart TD
    A["Internet"] --> B["Public Reverse Proxy"]
    B --> C["Private Application Network"]
    C --> D["Private Database Network"]
    C --> E["Internal Services"]
    F["Administrative Network"] --> G["Restricted Management Access"]
    G --> C
```

Only expose services that must be publicly reachable.

### 🖆 Secure Containers

Container security practices include:

* Use minimal trusted base images.
* Run as a non-root user.
* Avoid unnecessary Linux capabilities.
* Use read-only filesystems where practical.
* Restrict container privileges.
* Scan images for vulnerabilities.
* Protect runtime secrets.
* Apply resource limits.
* Keep container runtimes updated.

### 🖆 Secure Cloud Infrastructure

For cloud-hosted applications:

* Use role-based cloud access.
* Restrict public storage access.
* Protect metadata services.
* Enable relevant audit logs.
* Encrypt sensitive storage.
* Apply network segmentation.
* Review IAM permissions.
* Secure deployment credentials.
* Monitor configuration changes.

### 🖆 Maintain Patch Management

Regularly update:

* Operating systems.
* Web servers.
* Application runtimes.
* Frameworks.
* Database servers.
* Container images.
* Infrastructure components.
* Third-party libraries.

Prioritize security fixes according to severity, exposure, exploitability, and operational risk.

# 🗁 Web Vulnerability Prevention Checklist

### 🖆 Common Vulnerabilities and Defenses

| Vulnerability | Recommended defense |
|---|---|
| SQL Injection | Parameterized queries |
| Cross-Site Scripting | Context-aware output encoding and safe DOM APIs |
| Cross-Site Request Forgery | CSRF tokens and appropriate cookie policies |
| Server-Side Request Forgery | Destination allowlists and network egress restrictions |
| Path Traversal | Trusted storage roots and path containment |
| Command Injection | Avoid shell execution and validate process arguments |
| Clickjacking | CSP `frame-ancestors` |
| Broken Access Control | Server-side authorization |
| Authentication Failures | Secure authentication and MFA |
| Session Hijacking | Secure cookies, HTTPS, and session lifecycle controls |
| Insecure File Uploads | File validation and isolated storage |
| Security Misconfiguration | Hardened deployment configuration |
| Sensitive Data Exposure | Data minimization and appropriate encryption |

### 🖆 OWASP Top 10 Awareness

Use the current OWASP Top 10 as a starting point for identifying common web application security risks.

As of the 2025 edition, the categories include:

1. Broken Access Control.
2. Security Misconfiguration.
3. Software Supply Chain Failures.
4. Cryptographic Failures.
5. Injection.
6. Insecure Design.
7. Authentication Failures.
8. Software or Data Integrity Failures.
9. Security Logging and Alerting Failures.
10. Mishandling of Exceptional Conditions.

The OWASP Top 10 is an awareness document, not a complete application security testing standard.

# 🗁 Secure Software Development Lifecycle

### 🖆 Integrate Security into Development

Security should be part of every development stage.

```mermaid
flowchart TD
    A["Requirements"] --> B["Threat Modeling"]
    B --> C["Secure Architecture"]
    C --> D["Secure Implementation"]
    D --> E["Code Review"]
    E --> F["Security Testing"]
    F --> G["Deployment"]
    G --> H["Monitoring"]
    H --> I["Maintenance"]
    I --> B
```

### 🖆 Threat Modeling

Identify:

* Valuable assets.
* Trust boundaries.
* Entry points.
* Potential attackers.
* Abuse cases.
* Threat scenarios.
* Existing controls.
* Residual risks.

Use a structured methodology such as STRIDE when appropriate.

### 🖆 Secure Code Review

Review code for:

* Missing authorization checks.
* Unsafe database queries.
* Insecure file operations.
* Secret exposure.
* Unsafe deserialization.
* Insecure cryptographic usage.
* Improper error handling.
* Untrusted input reaching dangerous operations.

### 🖆 Static Application Security Testing

SAST analyzes source code or compiled artifacts to identify potential security problems.

It can detect patterns such as:

* SQL injection risks.
* Hardcoded secrets.
* Unsafe API usage.
* Insecure cryptographic functions.
* Potential command injection.

SAST findings require review because not every finding represents an exploitable vulnerability.

### 🖆 Dynamic Application Security Testing

DAST tests a running application from the perspective of an external client.

It can help identify:

* Exposed endpoints.
* Missing security headers.
* Authentication weaknesses.
* Injection vulnerabilities.
* Session configuration issues.
* Unexpected application behavior.

### 🖆 Software Composition Analysis

SCA examines application dependencies for known vulnerabilities and licensing concerns.

Combine SCA with dependency update automation and release controls.

### 🖆 Penetration Testing

Penetration testing evaluates application security through controlled, authorized testing.

A typical assessment includes:

1. Scope definition.
2. Information gathering.
3. Attack-surface identification.
4. Vulnerability assessment.
5. Controlled validation.
6. Impact analysis.
7. Reporting.
8. Remediation verification.

Testing must be conducted within an explicitly authorized scope.

# 🗁 Web Security Testing Strategy

### 🖆 Testing Pyramid

A balanced security testing strategy uses multiple testing levels.

```mermaid
flowchart TD
    A["Security Testing"] --> B["Unit Tests"]
    A --> C["Integration Tests"]
    A --> D["DAST and API Tests"]
    A --> E["Penetration Testing"]
    B --> F["Validate Security Logic"]
    C --> G["Validate Component Interactions"]
    D --> H["Validate Running Application"]
    E --> I["Validate Realistic Attack Scenarios"]
```

### 🖆 Unit Security Tests

Test individual security functions:

* Password verification.
* Permission evaluation.
* Input validation.
* Token expiration.
* Path containment.
* Rate-limit logic.

### 🖆 Integration Security Tests

Test interactions between components:

* Authentication middleware and routes.
* Authorization and database queries.
* CSRF protection and session cookies.
* File storage and download endpoints.
* API validation and business logic.

### 🖆 End-to-End Security Tests

Verify complete user workflows:

* Login and logout.
* Password recovery.
* Permission changes.
* Document uploads.
* Document downloads.
* Account deletion.
* Administrative operations.

### 🖆 Regression Testing

After fixing a vulnerability, add a regression test that verifies the original issue cannot return.

Include security tests in the regular CI pipeline.

# 🗁 Production Security Checklist

### 🖆 Application Security

* [ ] Validate all untrusted input on the server.
* [ ] Encode output according to its context.
* [ ] Use parameterized database queries.
* [ ] Enforce authorization on every sensitive operation.
* [ ] Prevent mass assignment.
* [ ] Apply appropriate rate limits.
* [ ] Protect file uploads and downloads.
* [ ] Prevent path traversal and command injection.
* [ ] Configure CSP and other security headers.
* [ ] Avoid exposing internal error details.

### 🖆 Authentication and Authorization

* [ ] Hash passwords with an appropriate password-hashing algorithm.
* [ ] Support MFA for sensitive accounts and operations.
* [ ] Secure account recovery.
* [ ] Use secure session identifiers.
* [ ] Configure cookie security attributes.
* [ ] Implement session expiration and revocation.
* [ ] Enforce object-level authorization.
* [ ] Apply least privilege.

### 🖆 Infrastructure Security

* [ ] Enforce HTTPS.
* [ ] Configure modern TLS.
* [ ] Restrict network access.
* [ ] Secure production environment variables and secrets.
* [ ] Disable unnecessary services.
* [ ] Run applications with restricted privileges.
* [ ] Secure containers and cloud permissions.
* [ ] Maintain backup and recovery procedures.
* [ ] Apply regular security updates.

### 🖆 Monitoring and Maintenance

* [ ] Enable security-relevant logging.
* [ ] Protect logs from unauthorized access.
* [ ] Monitor authentication failures.
* [ ] Alert on suspicious activity.
* [ ] Scan application dependencies.
* [ ] Run automated security tests.
* [ ] Perform periodic security reviews.
* [ ] Track and remediate vulnerabilities.
* [ ] Maintain an incident-response procedure.

# 🗁 Practical Exercises

### 🖆 Exercise: Secure an Express Application

Create an Express application that implements:

* Helmet security headers.
* Request-body size limits.
* Schema-based validation.
* Secure authentication.
* Authorization middleware.
* Rate limiting.
* Centralized error handling.
* Structured security logging.

### 🖆 Exercise: Secure a Document API

Build a private document-management API with:

* Server-generated file identifiers.
* Database-backed file metadata.
* User ownership validation.
* Private storage.
* Secure upload validation.
* Path containment checks.
* Authorized downloads.
* Audit logging.

### 🖆 Exercise: Build a Security Testing Pipeline

Create a CI pipeline that includes:

* Unit tests.
* Integration tests.
* Dependency scanning.
* Secret scanning.
* Static analysis.
* Container image scanning.
* Security regression tests.

Define which findings block deployment and how security exceptions are approved.

### 🖆 Exercise: Conduct a Security Review

Review an existing web application and document:

1. Its attack surface.
2. Its trust boundaries.
3. Authentication and authorization mechanisms.
4. Input validation and output encoding.
5. Session and cookie configuration.
6. Database security.
7. File-handling security.
8. Dependency and infrastructure risks.
9. Logging and monitoring coverage.
10. Recommended remediation priorities.

# 🗁 Key Takeaways

* Security must be integrated throughout the software development lifecycle.
* Secure defaults, least privilege, and defense in depth reduce application risk.
* Every external input must be treated as untrusted.
* Output encoding must match the destination context.
* Authentication and authorization are separate security responsibilities.
* Sessions, cookies, and tokens require careful lifecycle management.
* Database queries must use parameterization.
* File handling requires validation, authorization, and controlled storage.
* Cryptographic keys and application secrets need dedicated protection.
* HTTPS and browser security headers strengthen communication and browser-side security.
* Dependencies, build pipelines, containers, and cloud infrastructure are part of the application attack surface.
* Logging, monitoring, automated testing, and incident response support ongoing security.
* Security controls must be continuously reviewed as applications evolve.

**The central security principle:** Build security into every application layer, enforce trust boundaries on the server, minimize privileges, and continuously verify that security controls work as intended.

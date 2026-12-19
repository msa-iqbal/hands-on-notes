# OWASP Top 10

The **OWASP Top 10** is a widely recognized awareness document that identifies major security risks affecting web applications. It helps developers, architects, security engineers, and organizations understand common application security weaknesses and prioritize security improvements.

The current release is **OWASP Top 10:2025**. It contains ten categories covering access control, configuration, software supply chains, cryptography, injection, design, authentication, integrity, logging, and exceptional conditions.

The OWASP Top 10 is a starting point for application security, not a complete security standard, vulnerability checklist, or substitute for a comprehensive security program.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose and limitations of the OWASP Top 10.
* Identify all ten OWASP Top 10:2025 categories.
* Recognize common vulnerability patterns and their consequences.
* Understand practical mitigation strategies.
* Integrate OWASP recommendations into the software development lifecycle.
* Apply security testing techniques to web applications.

# 🗁 OWASP Top 10:2025 Categories

The official 2025 categories are:

| ID | Category | Primary Concern |
|---|---|---|
| A01:2025 | Broken Access Control | Unauthorized access to resources or operations |
| A02:2025 | Security Misconfiguration | Insecure application, infrastructure, or platform settings |
| A03:2025 | Software Supply Chain Failures | Compromised or vulnerable software dependencies and delivery systems |
| A04:2025 | Cryptographic Failures | Inadequate protection of sensitive information |
| A05:2025 | Injection | Untrusted input interpreted as executable instructions |
| A06:2025 | Insecure Design | Missing or ineffective security controls in system design |
| A07:2025 | Authentication Failures | Weak or improperly implemented identity verification |
| A08:2025 | Software or Data Integrity Failures | Failure to verify the integrity and trustworthiness of software or data |
| A09:2025 | Security Logging and Alerting Failures | Insufficient security event visibility and response |
| A10:2025 | Mishandling of Exceptional Conditions | Unsafe behavior when unexpected conditions occur |

# 🗁 A01:2025 – Broken Access Control

Broken Access Control occurs when an application does not correctly enforce authorization rules. An authenticated user may access resources, records, or operations that should be restricted.

Authentication establishes who a user is. Authorization determines what that user is allowed to do.

### 🖆 Common Vulnerability Patterns

**Insecure Direct Object Reference (IDOR)**

An application exposes resource identifiers without verifying whether the requesting user is authorized to access the corresponding resource.

Example:

```http
GET /api/invoices/1001
```

Changing the identifier to another invoice must not expose another customer's information.

**Privilege Escalation**

A user obtains permissions beyond their assigned role.

Examples:

* A normal user accesses administrator endpoints.
* An employee modifies another employee's account.
* A customer invokes an internal management operation.

**Missing Function-Level Authorization**

An application protects its user interface but does not enforce authorization on the backend API.

Hiding an administrator button is not an authorization mechanism.

**Server-Side Request Forgery (SSRF)**

An attacker manipulates a server-side request to access resources that the application should not expose.

The 2025 edition incorporates SSRF into Broken Access Control rather than maintaining it as a separate category.

### 🖆 Impact

* Unauthorized access to confidential information.
* Modification or deletion of other users' data.
* Privilege escalation.
* Account takeover through improperly protected operations.
* Unauthorized administrative actions.
* Access to internal services through server-side request manipulation.

### 🖆 Mitigation Strategies

* Enforce authorization on every protected server-side operation.
* Apply deny-by-default authorization.
* Verify resource ownership or access permissions for every request.
* Implement role-based or attribute-based access control where appropriate.
* Avoid relying on frontend restrictions.
* Use centralized authorization policies.
* Restrict access to administrative functionality.
* Validate and restrict server-side outbound requests.
* Test authorization using multiple user roles and ownership scenarios.

### 🖆 Example: Resource Ownership Validation

Illustrative Express.js implementation:

```javascript
app.get("/api/invoices/:invoiceId", authenticate, async (req, res) => {
  const invoice = await Invoice.findOne({
    _id: req.params.invoiceId,
    ownerId: req.user.id
  });

  if (!invoice) {
    return res.status(404).json({
      message: "Invoice not found"
    });
  }

  res.json(invoice);
});
```

The database query includes the authenticated user's identifier, preventing access to invoices belonging to other users.

The appropriate response may be `403 Forbidden` when the application intentionally distinguishes an existing but inaccessible resource. Returning `404 Not Found` can also prevent resource enumeration.

### 🖆 Testing Checklist

* [ ] Can one user access another user's records?
* [ ] Can a normal user invoke administrative endpoints?
* [ ] Are permissions checked on every API request?
* [ ] Are ownership checks performed server-side?
* [ ] Are authorization rules consistent across endpoints?
* [ ] Are server-side outbound requests restricted?

# 🗁 A02:2025 – Security Misconfiguration

Security Misconfiguration occurs when application, infrastructure, framework, or platform settings are insecure, incomplete, or incorrectly configured.

A secure application can become vulnerable because of its deployment environment.

### 🖆 Common Vulnerability Patterns

* Default credentials remain enabled.
* Debug mode is active in production.
* Unnecessary services or ports are exposed.
* Directory listing is enabled.
* Security headers are missing or incorrectly configured.
* Cloud storage permissions are public unintentionally.
* Error responses expose internal implementation details.
* Database or administrative interfaces are publicly accessible.
* Development configuration is reused in production.
* Access permissions are broader than necessary.

### 🖆 Impact

* Unauthorized access to infrastructure.
* Exposure of sensitive configuration and application information.
* Remote exploitation of administrative interfaces.
* Information disclosure through verbose errors.
* Increased attack surface.
* Compromise of cloud resources.

### 🖆 Mitigation Strategies

* Maintain secure baseline configurations.
* Disable debug and development features in production.
* Remove default accounts and credentials.
* Expose only necessary network services.
* Apply least-privilege permissions.
* Configure security headers.
* Disable unnecessary HTTP methods and services.
* Restrict administrative interfaces.
* Keep infrastructure configuration version-controlled.
* Continuously scan deployed environments for configuration drift.

### 🖆 Example: Environment-Specific Configuration

```javascript
const isProduction = process.env.NODE_ENV === "production";

const app = express();

app.disable("x-powered-by");

if (isProduction) {
  app.set("trust proxy", 1);
}
```

The `trust proxy` setting must match the actual trusted proxy topology. It should not be enabled indiscriminately.

### 🖆 Configuration Management

A secure deployment process should separate environment-specific configuration:

```text
application/
├── src/
├── config/
│   ├── development.js
│   ├── test.js
│   └── production.js
└── .env.example
```

Production secrets should come from an approved secret-management mechanism rather than being committed to source control.

### 🖆 Testing Checklist

* [ ] Is production debug mode disabled?
* [ ] Are default credentials removed?
* [ ] Are unnecessary ports and services disabled?
* [ ] Are security headers configured?
* [ ] Are cloud storage permissions restricted?
* [ ] Are error messages free from sensitive implementation details?
* [ ] Are production configurations reviewed and scanned?

# 🗁 A03:2025 – Software Supply Chain Failures

Software Supply Chain Failures involve weaknesses or compromises in the components, tools, processes, and infrastructure used to develop, build, distribute, and maintain software.

Modern applications depend on external packages, build tools, container images, CI/CD systems, package registries, and deployment infrastructure.

A vulnerability in any trusted component can affect the entire application.

### 🖆 Common Vulnerability Patterns

**Vulnerable Dependencies**

An application uses a library containing a known security vulnerability.

**Dependency Confusion**

A package manager retrieves an unintended package because internal and public package names or registry configurations are improperly controlled.

**Compromised Dependencies**

An attacker publishes a malicious package or compromises a legitimate dependency.

**Compromised Build Pipeline**

An attacker modifies build scripts, CI/CD workflows, or deployment artifacts.

**Untrusted Container Images**

An application uses an image from an untrusted or compromised source.

**Insufficient Dependency Verification**

A build process does not verify package provenance, integrity, or authenticity.

### 🖆 Impact

* Remote code execution through malicious dependencies.
* Theft of credentials and secrets.
* Unauthorized modification of application artifacts.
* Compromise of production environments.
* Malicious code distributed to downstream users.
* Large-scale organizational compromise.

### 🖆 Mitigation Strategies

* Maintain a software inventory and Software Bill of Materials (SBOM).
* Use trusted package registries.
* Pin dependency versions where appropriate.
* Verify package integrity and provenance.
* Scan dependencies for known vulnerabilities.
* Review dependency updates and transitive dependencies.
* Protect CI/CD credentials and build infrastructure.
* Restrict permissions granted to build processes.
* Use signed artifacts and trusted container images.
* Apply dependency update and vulnerability remediation policies.

### 🖆 Example: Dependency Locking

A Node.js project should maintain its lockfile:

```text
package.json
package-lock.json
```

Use reproducible installation in automated environments:

```bash
npm ci
```

This installs dependencies according to the lockfile rather than resolving a fresh dependency tree from scratch.

A lockfile improves reproducibility but does not prove that dependencies are safe. Vulnerability scanning and provenance verification remain necessary.

### 🖆 Example: Dependency Review

```bash
npm audit
```

For containerized applications, scan container images using an approved vulnerability scanner before deployment.

### 🖆 Software Supply Chain Flow

```mermaid
flowchart TD
    A["Source Code"] --> B["Dependencies"]
    B --> C["Build Pipeline"]
    C --> D["Build Artifact"]
    D --> E["Container or Package Registry"]
    E --> F["Deployment"]
    F --> G["Production Application"]

    H["Dependency Verification"] -.-> B
    I["CI/CD Security"] -.-> C
    J["Artifact Signing"] -.-> D
    K["Registry Access Control"] -.-> E
    L["Deployment Verification"] -.-> F
```

### 🖆 Testing Checklist

* [ ] Are dependencies inventoried?
* [ ] Are known vulnerabilities scanned?
* [ ] Are lockfiles maintained?
* [ ] Are package sources trusted?
* [ ] Are CI/CD credentials protected?
* [ ] Are build artifacts verified?
* [ ] Are container images scanned?
* [ ] Are dependency updates reviewed?

# 🗁 A04:2025 – Cryptographic Failures

Cryptographic Failures occur when cryptography is missing, improperly implemented, or incorrectly configured, resulting in insufficient protection of sensitive information.

Applications commonly process passwords, payment information, personal data, authentication tokens, and confidential business records.

### 🖆 Common Vulnerability Patterns

* Sensitive information transmitted without encryption.
* Passwords stored in plaintext.
* Weak or obsolete cryptographic algorithms.
* Hardcoded encryption keys.
* Insecure key generation.
* Reuse of initialization vectors where uniqueness is required.
* Improper certificate validation.
* Weak password hashing configurations.
* Sensitive information stored without appropriate protection.
* Improper encryption key rotation.

### 🖆 Impact

* Disclosure of confidential information.
* Password compromise.
* Identity theft.
* Unauthorized access to protected resources.
* Exposure of financial and personal information.
* Long-term compromise when encryption keys are stolen.

### 🖆 Mitigation Strategies

* Use modern, well-maintained cryptographic libraries.
* Protect data in transit with properly configured TLS.
* Encrypt sensitive data at rest when required by the threat model.
* Use Argon2id, scrypt, or appropriately configured bcrypt for password hashing.
* Never store plaintext passwords.
* Use authenticated encryption, such as AES-GCM or ChaCha20-Poly1305.
* Generate keys and nonces using cryptographically secure randomness.
* Store keys separately from encrypted data.
* Implement key rotation and access controls.
* Validate TLS certificates correctly.
* Avoid designing custom cryptographic algorithms.

### 🖆 Encryption vs Hashing

| Property | Encryption | Hashing |
|---|---|---|
| Purpose | Confidentiality | One-way transformation |
| Reversible | Yes, with the key | No practical reversal |
| Key required | Usually | Not for ordinary cryptographic hashing |
| Typical use | Protect sensitive data | Password verification, fingerprints |
| Example | AES-GCM | SHA-256 |

Password hashing should use a dedicated password-hashing algorithm rather than a fast general-purpose hash such as SHA-256.

### 🖆 Example: Password Hashing

Illustrative Node.js example using a maintained Argon2 implementation:

```javascript
import argon2 from "argon2";

async function hashPassword(password) {
  return argon2.hash(password, {
    type: argon2.argon2id
  });
}

async function verifyPassword(hash, password) {
  return argon2.verify(hash, password);
}
```

The library manages the password-hashing parameters and salt as part of the encoded hash.

Production deployments should select parameters appropriate for their hardware and security requirements.

### 🖆 Testing Checklist

* [ ] Is sensitive information encrypted in transit?
* [ ] Are passwords stored using a dedicated password-hashing algorithm?
* [ ] Are encryption keys stored securely?
* [ ] Are cryptographic algorithms and parameters current?
* [ ] Are TLS certificates validated?
* [ ] Are cryptographically secure random values used?
* [ ] Are key rotation and revocation procedures defined?

# 🗁 A05:2025 – Injection

Injection vulnerabilities occur when untrusted input is interpreted as commands, queries, or executable instructions by another component.

The underlying problem is a failure to maintain a clear separation between data and executable instructions.

### 🖆 Common Types of Injection

**SQL Injection**

Untrusted input modifies the structure or meaning of a database query.

**NoSQL Injection**

Untrusted input changes the structure or behavior of a NoSQL database query.

**Command Injection**

User-controlled input affects operating-system command execution.

**Cross-Site Scripting (XSS)**

Untrusted content is interpreted as executable browser-side script.

**LDAP Injection**

Untrusted input changes the structure of an LDAP query.

**Template Injection**

Untrusted input is interpreted as executable template expressions.

### 🖆 Impact

* Unauthorized database access.
* Data disclosure or modification.
* Authentication bypass.
* Remote command execution.
* Session compromise.
* Unauthorized access to internal resources.
* Application compromise.

### 🖆 Mitigation Strategies

* Use parameterized database queries.
* Avoid building SQL queries through string concatenation.
* Prefer safe ORM and query-builder APIs.
* Validate input according to expected types and formats.
* Use context-aware output encoding for browser content.
* Avoid shell execution when an application-level API is available.
* Use safe template rendering.
* Apply least privilege to database and operating-system accounts.
* Avoid unsafe dynamic evaluation.
* Test input-handling boundaries.

### 🖆 Example: SQL Injection Prevention

Unsafe pattern:

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

Safer pattern using parameterized queries:

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

The database receives the SQL structure separately from the supplied value.

### 🖆 Secure Data Flow

```mermaid
flowchart TD
    A["Untrusted Input"] --> B["Input Validation"]
    B --> C["Parameterized Query or Safe API"]
    C --> D["Database or Interpreter"]
    D --> E["Controlled Result"]
    E --> F["Context-Aware Output Encoding"]
    F --> G["Client Response"]
```

### 🖆 Testing Checklist

* [ ] Are database queries parameterized?
* [ ] Are dynamic SQL fragments avoided or strictly controlled?
* [ ] Are command execution APIs used safely?
* [ ] Is output encoded for its rendering context?
* [ ] Are template expressions protected from untrusted input?
* [ ] Are database permissions restricted?

# 🗁 A06:2025 – Insecure Design

Insecure Design describes weaknesses caused by missing or ineffective security controls in the architecture, business logic, or system design.

Unlike an implementation bug, an insecure design may work exactly as programmed while still allowing an attacker to abuse the system.

### 🖆 Common Vulnerability Patterns

* Missing business-rule validation.
* No protection against automated abuse.
* Insufficient limits on sensitive operations.
* Inadequate account recovery design.
* Missing authorization requirements in workflows.
* No protection against repeated financial transactions.
* Insecure multi-step business processes.
* Failure to define trust boundaries.
* No threat modeling during system design.

### 🖆 Impact

* Business logic abuse.
* Financial losses.
* Unauthorized transactions.
* Fraud and account abuse.
* Exposure of confidential information.
* Systemic security weaknesses that are difficult to fix through isolated code changes.

### 🖆 Mitigation Strategies

* Perform threat modeling before implementation.
* Define security requirements for each feature.
* Identify assets, actors, trust boundaries, and abuse cases.
* Design secure business workflows.
* Enforce transaction limits and rate limits.
* Require appropriate authorization for sensitive actions.
* Implement fraud detection where necessary.
* Design account recovery and identity verification carefully.
* Use defense in depth.
* Review architecture and security assumptions before deployment.

### 🖆 Example: Transaction Limit

Suppose an application allows users to transfer money.

A secure design should define:

* Maximum transaction amount.
* Daily transaction limits.
* Account ownership verification.
* Sufficient balance checks.
* Transaction authorization requirements.
* Idempotency and duplicate-request handling.
* Fraud detection and audit logging.

These requirements must be enforced by the backend, not only by the user interface.

### 🖆 Threat Modeling Workflow

```mermaid
flowchart TD
    A["Identify Assets"] --> B["Identify Actors"]
    B --> C["Map Trust Boundaries"]
    C --> D["Identify Threats"]
    D --> E["Define Security Requirements"]
    E --> F["Design Mitigations"]
    F --> G["Validate Through Testing"]
    G --> H["Review and Improve"]
```

### 🖆 Testing Checklist

* [ ] Have business abuse cases been identified?
* [ ] Are sensitive workflows protected?
* [ ] Are transaction limits enforced server-side?
* [ ] Are security requirements documented?
* [ ] Has threat modeling been performed?
* [ ] Are failure and recovery scenarios considered?

# 🗁 A07:2025 – Authentication Failures

Authentication Failures occur when an application does not correctly verify user identity or securely manage authentication-related processes.

Authentication is responsible for establishing the identity of a user, service, or system.

### 🖆 Common Vulnerability Patterns

* Weak password requirements.
* Missing brute-force protection.
* Credential stuffing.
* Weak account recovery processes.
* Improper session management.
* Predictable authentication tokens.
* Insecure multi-factor authentication implementation.
* Session fixation.
* Failure to invalidate sessions after password changes.
* Inadequate protection of authentication endpoints.

### 🖆 Impact

* Account takeover.
* Unauthorized access.
* Identity impersonation.
* Privilege escalation through compromised accounts.
* Exposure of sensitive user information.
* Compromise of administrative accounts.

### 🖆 Mitigation Strategies

* Use established authentication frameworks.
* Implement secure password storage.
* Support multi-factor authentication.
* Apply rate limits and abuse detection.
* Protect password reset workflows.
* Use cryptographically secure session identifiers.
* Regenerate sessions after authentication and privilege changes.
* Invalidate sessions during logout and security-sensitive account changes.
* Set appropriate cookie attributes.
* Monitor suspicious authentication activity.

### 🖆 Example: Secure Session Cookie

```javascript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/"
});
```

The attributes provide different protections:

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents JavaScript from directly reading the cookie |
| `Secure` | Sends the cookie only over secure connections |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Restricts the URL paths where the cookie is sent |

Cookie attributes do not replace server-side session validation or appropriate CSRF defenses.

### 🖆 Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Verifies permissions |
| Answers: Who are you? | Answers: What can you do? |
| Login process | Access-control process |
| May establish a session | Evaluates access to resources |

### 🖆 Testing Checklist

* [ ] Are passwords securely hashed?
* [ ] Are brute-force and credential-stuffing attempts controlled?
* [ ] Is MFA supported for sensitive accounts?
* [ ] Are session identifiers unpredictable?
* [ ] Are sessions regenerated after authentication?
* [ ] Are expired sessions invalidated?
* [ ] Are password reset workflows protected?

# 🗁 A08:2025 – Software or Data Integrity Failures

Software or Data Integrity Failures occur when an application does not properly verify the integrity and trustworthiness of software, updates, code, or data.

The application may trust an artifact or data source without verifying whether it has been modified or is authentic.

### 🖆 Common Vulnerability Patterns

* Unverified software updates.
* Insecure deserialization.
* Untrusted serialized data.
* Unsigned application artifacts.
* Unverified deployment packages.
* Insecure CI/CD workflow changes.
* Client-side data trusted without server-side validation.
* Improper integrity checks on critical business data.

### 🖆 Impact

* Execution of malicious code.
* Unauthorized modification of application data.
* Deployment of compromised software.
* Manipulation of business transactions.
* Compromise of application infrastructure.
* Persistent application compromise.

### 🖆 Mitigation Strategies

* Verify the integrity and authenticity of software artifacts.
* Use digital signatures where appropriate.
* Protect deployment pipelines.
* Restrict who can modify production build workflows.
* Avoid unsafe deserialization.
* Validate data at trust boundaries.
* Use authenticated communication channels.
* Verify update signatures before installation.
* Maintain audit trails for sensitive data modifications.

### 🖆 Integrity Mechanisms

| Mechanism | Purpose |
|---|---|
| Cryptographic hash | Detects changes when compared against a trusted digest |
| HMAC | Provides integrity and authenticity using a shared secret |
| Digital signature | Provides integrity and authenticity using asymmetric cryptography |
| Artifact signing | Helps verify software artifact origin and integrity |
| Secure serialization | Reduces risks associated with processing untrusted serialized data |

A hash alone does not prove authenticity. An attacker who can replace both a file and its expected hash can defeat a simple hash comparison. The expected digest must come from a trusted source, or the artifact must be authenticated using an appropriate mechanism.

### 🖆 Example: Artifact Verification

A deployment pipeline can verify a signed software artifact before publishing it:

```text
Build Source
    ↓
Generate Artifact
    ↓
Sign Artifact
    ↓
Verify Signature
    ↓
Publish Artifact
    ↓
Deploy Verified Artifact
```

The verification process must trust the signing identity and protect the signing keys.

### 🖆 Testing Checklist

* [ ] Are software artifacts verified before deployment?
* [ ] Are update packages authenticated?
* [ ] Is untrusted deserialization avoided?
* [ ] Are critical data modifications validated?
* [ ] Are CI/CD workflows protected?
* [ ] Are signing keys securely managed?

# 🗁 A09:2025 – Security Logging and Alerting Failures

Security Logging and Alerting Failures occur when an application does not generate, protect, monitor, or respond to security-relevant events effectively.

Logging without alerting may provide historical evidence but fail to trigger timely incident response.

### 🖆 Common Vulnerability Patterns

* Authentication failures are not logged.
* Administrative operations are not audited.
* Security events are not monitored.
* Logs are stored without appropriate access controls.
* Logs contain passwords, tokens, or other sensitive information.
* Attack indicators are not connected to alerts.
* Log retention is insufficient.
* Logs can be modified or deleted by unauthorized users.
* Incident response procedures are missing.

### 🖆 Impact

* Delayed detection of attacks.
* Inability to investigate incidents.
* Reduced forensic visibility.
* Continued unauthorized access.
* Failure to identify compromised accounts.
* Incomplete compliance evidence.

### 🖆 Mitigation Strategies

* Log authentication and authorization events.
* Record sensitive administrative actions.
* Log important business operations.
* Use structured logging.
* Protect logs against unauthorized modification.
* Centralize logs when appropriate.
* Establish monitoring and alerting rules.
* Define retention and access-control policies.
* Avoid logging passwords, access tokens, and sensitive personal information.
* Synchronize system clocks.
* Integrate logs with incident response procedures.

### 🖆 Security Events to Monitor

| Event | Monitoring Purpose |
|---|---|
| Failed login attempts | Detect brute-force activity |
| Successful login from unusual context | Identify suspicious authentication |
| Password reset | Detect account recovery abuse |
| Permission changes | Identify privilege escalation |
| Administrative actions | Track sensitive operations |
| Repeated authorization failures | Detect access-control probing |
| Configuration changes | Detect unexpected modifications |
| Unusual API traffic | Identify possible automated abuse |

### 🖆 Example: Structured Security Logging

```javascript
logger.warn({
  event: "authentication_failed",
  userId: user?.id ?? null,
  requestId: req.id,
  ip: req.ip,
  timestamp: new Date().toISOString()
});
```

Do not log the submitted password, authentication token, session cookie, or other credentials.

### 🖆 Logging and Alerting Flow

```mermaid
flowchart TD
    A["Application Events"] --> B["Structured Logs"]
    B --> C["Centralized Log Collection"]
    C --> D["Monitoring and Detection"]
    D --> E{"Security Threshold Exceeded?"}
    E -->|Yes| F["Generate Alert"]
    F --> G["Incident Response"]
    E -->|No| H["Continue Monitoring"]
```

### 🖆 Testing Checklist

* [ ] Are authentication failures recorded?
* [ ] Are privilege changes audited?
* [ ] Are sensitive operations logged?
* [ ] Are secrets excluded from logs?
* [ ] Are logs protected from unauthorized modification?
* [ ] Are security alerts configured?
* [ ] Are incident response procedures tested?

# 🗁 A10:2025 – Mishandling of Exceptional Conditions

Mishandling of Exceptional Conditions is a 2025 category that focuses on vulnerabilities arising when applications handle unexpected states, errors, failures, and abnormal conditions incorrectly.

An application should fail safely when it encounters an unexpected condition.

### 🖆 Common Vulnerability Patterns

* Improper exception handling.
* Fail-open behavior.
* Inconsistent error handling.
* Missing validation of exceptional states.
* Incorrect transaction rollback.
* Resource exhaustion during failure conditions.
* Unhandled asynchronous errors.
* Sensitive information exposed through stack traces.
* Race conditions during concurrent operations.
* Security checks skipped when dependent services fail.

### 🖆 Impact

* Unauthorized access.
* Information disclosure.
* Data corruption.
* Inconsistent business transactions.
* Denial of service.
* Security controls bypassed during failures.
* Unexpected application behavior.

### 🖆 Fail-Open vs Fail-Closed

**Fail-Open**

The application permits an operation when a security check or dependency fails.

This may be appropriate for some availability-oriented systems, but it is dangerous for authorization and other security-sensitive decisions.

**Fail-Closed**

The application denies or restricts an operation when it cannot safely establish whether the operation is permitted.

For security-sensitive operations, fail-closed behavior is generally preferable.

### 🖆 Example: Authorization Dependency Failure

Unsafe conceptual behavior:

```javascript
let allowed = true;

try {
  allowed = await authorizationService.check(user, resource);
} catch {
  // Continue with the operation.
}

if (allowed) {
  performSensitiveOperation();
}
```

If the authorization service fails, the operation continues.

Safer behavior:

```javascript
let allowed;

try {
  allowed = await authorizationService.check(user, resource);
} catch (error) {
  logger.error({
    event: "authorization_service_failure",
    requestId: req.id
  });

  return res.status(503).json({
    message: "Service temporarily unavailable"
  });
}

if (!allowed) {
  return res.status(403).json({
    message: "Forbidden"
  });
}

performSensitiveOperation();
```

The operation is not performed when authorization cannot be established.

The exact error response should reflect the application architecture and avoid leaking internal details.

### 🖆 Transaction Safety

Database transactions should preserve consistency when an operation fails.

```javascript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  await client.query(
    "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
    [amount, sourceAccountId]
  );

  await client.query(
    "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
    [amount, destinationAccountId]
  );

  await client.query("COMMIT");
} catch (error) {
  await client.query("ROLLBACK");
  throw error;
} finally {
  client.release();
}
```

A production implementation should additionally validate account ownership, transaction limits, available balance, currency consistency, and concurrency requirements. It should also handle failures during rollback and commit according to the database driver's transaction semantics.

### 🖆 Mitigation Strategies

* Define safe failure behavior for critical operations.
* Use centralized exception handling.
* Validate state transitions.
* Apply transaction boundaries correctly.
* Implement timeouts and resource limits.
* Avoid exposing stack traces to clients.
* Handle asynchronous failures explicitly.
* Use idempotency controls for retryable operations.
* Test dependency failures and partial system outages.
* Monitor unexpected application states.

### 🖆 Testing Checklist

* [ ] Does authorization fail safely when dependencies are unavailable?
* [ ] Are database transactions rolled back correctly?
* [ ] Are exceptions handled consistently?
* [ ] Are stack traces hidden from public responses?
* [ ] Are timeouts and resource limits configured?
* [ ] Are retry operations safe and idempotent?
* [ ] Are partial failures tested?

# 🗁 OWASP Top 10:2021 vs 2025

The 2025 release changes the organization and scope of several categories.

| OWASP Top 10:2021 | OWASP Top 10:2025 | Change |
|---|---|---|
| A01 Broken Access Control | A01 Broken Access Control | Retained; SSRF is incorporated |
| A02 Cryptographic Failures | A04 Cryptographic Failures | Repositioned |
| A03 Injection | A05 Injection | Repositioned |
| A04 Insecure Design | A06 Insecure Design | Repositioned |
| A05 Security Misconfiguration | A02 Security Misconfiguration | Repositioned |
| A06 Vulnerable and Outdated Components | A03 Software Supply Chain Failures | Expanded scope |
| A07 Identification and Authentication Failures | A07 Authentication Failures | Renamed |
| A08 Software and Data Integrity Failures | A08 Software or Data Integrity Failures | Retained with updated wording |
| A09 Security Logging and Monitoring Failures | A09 Security Logging and Alerting Failures | Updated emphasis |
| A10 Server-Side Request Forgery | A01 Broken Access Control | Incorporated into another category |

Two notable additions or changes deserve attention:

* **Software Supply Chain Failures:** Expands the focus beyond vulnerable dependencies to include the broader software ecosystem, build systems, and distribution infrastructure.
* **Mishandling of Exceptional Conditions:** Introduces a dedicated category for unsafe behavior during errors, abnormal states, and exceptional conditions.

# 🗁 Integrating OWASP Top 10 into the Software Development Lifecycle

The OWASP Top 10 should influence the entire software development lifecycle rather than being used only during penetration testing.

### 🖆 Secure Development Lifecycle

```mermaid
flowchart TD
    A["Requirements"] --> B["Threat Modeling"]
    B --> C["Secure Architecture"]
    C --> D["Secure Implementation"]
    D --> E["Code Review"]
    E --> F["Security Testing"]
    F --> G["Dependency and Configuration Scanning"]
    G --> H["Secure Deployment"]
    H --> I["Monitoring and Incident Response"]
    I --> J["Continuous Improvement"]
    J --> B
```

### 🖆 Development Phase Mapping

| Development Phase | Security Activities |
|---|---|
| Requirements | Define security and privacy requirements |
| Architecture | Threat modeling and trust-boundary analysis |
| Implementation | Secure coding and input validation |
| Code Review | Identify authorization and logic flaws |
| Testing | SAST, DAST, dependency scanning, and security tests |
| Build | Verify dependencies and artifact integrity |
| Deployment | Harden configurations and infrastructure |
| Operations | Logging, alerting, monitoring, and patch management |

### 🖆 Security Testing Techniques

**Static Application Security Testing (SAST)**

Analyzes source code or compiled artifacts without executing the application.

Useful for identifying:

* Unsafe input handling.
* Hardcoded secrets.
* Insecure coding patterns.
* Potential injection vulnerabilities.

**Dynamic Application Security Testing (DAST)**

Tests a running application from an external perspective.

Useful for identifying:

* Authentication weaknesses.
* Access-control problems.
* Injection vulnerabilities.
* Misconfigured HTTP responses.

**Software Composition Analysis (SCA)**

Identifies third-party dependencies and checks them for known vulnerabilities and licensing issues.

**Interactive Application Security Testing (IAST)**

Combines runtime observation with application instrumentation to identify vulnerabilities during execution.

**Manual Security Testing**

Security engineers investigate business logic, authorization boundaries, workflow abuse, and complex vulnerabilities that automated tools may miss.

# 🗁 OWASP Top 10 Security Review Checklist

Use this checklist during application security reviews.

### 🖆 Access Control

* [ ] Authorization is enforced server-side.
* [ ] Resource ownership is verified.
* [ ] Privilege escalation paths are tested.
* [ ] Administrative endpoints are protected.

### 🖆 Security Configuration

* [ ] Production configuration is hardened.
* [ ] Debug mode is disabled.
* [ ] Unnecessary services are disabled.
* [ ] Security headers are configured.

### 🖆 Software Supply Chain

* [ ] Dependencies are inventoried.
* [ ] Vulnerable packages are identified.
* [ ] Build pipelines are protected.
* [ ] Software artifacts are verified.

### 🖆 Cryptography

* [ ] Sensitive data is protected in transit.
* [ ] Passwords use secure password hashing.
* [ ] Encryption keys are securely managed.
* [ ] Weak cryptographic algorithms are avoided.

### 🖆 Injection

* [ ] Database queries are parameterized.
* [ ] Input validation is implemented.
* [ ] Output encoding is context-aware.
* [ ] Unsafe command execution is avoided.

### 🖆 Secure Design

* [ ] Threat modeling is performed.
* [ ] Security requirements are documented.
* [ ] Sensitive workflows are protected.
* [ ] Business abuse scenarios are considered.

### 🖆 Authentication

* [ ] Authentication mechanisms are secure.
* [ ] MFA is supported where appropriate.
* [ ] Session management is secure.
* [ ] Account recovery is protected.

### 🖆 Integrity

* [ ] Software artifacts are verified.
* [ ] Updates are authenticated.
* [ ] Untrusted deserialization is avoided.
* [ ] Critical data changes are validated.

### 🖆 Logging and Alerting

* [ ] Security events are logged.
* [ ] Logs do not expose secrets.
* [ ] Security alerts are configured.
* [ ] Incident response procedures exist.

### 🖆 Exceptional Conditions

* [ ] Security-sensitive operations fail safely.
* [ ] Exceptions are handled consistently.
* [ ] Transactions preserve data consistency.
* [ ] Partial failures and timeouts are tested.

# 🗁 Practical Exercises

### 🖆 Exercise: Review a Web Application

Choose a web application that you own or are authorized to test.

Inspect its authentication, authorization, API endpoints, configuration, dependencies, and error-handling behavior.

Create a report containing:

* Identified security weaknesses.
* Related OWASP Top 10:2025 categories.
* Potential business impact.
* Recommended remediation.
* Verification steps.

### 🖆 Exercise: Build an OWASP Security Matrix

Create a spreadsheet or Markdown table with these columns:

| Column | Description |
|---|---|
| Category ID | OWASP category identifier |
| Category Name | Security risk category |
| Identified Issue | Observed weakness |
| Affected Component | API, database, frontend, infrastructure |
| Severity | Assessed risk severity |
| Evidence | Relevant test result |
| Remediation | Recommended fix |
| Status | Open, In Progress, Resolved |
| Verification | How the fix was validated |

### 🖆 Exercise: Secure an Express.js API

Build a small API containing:

* User registration and login.
* Role-based access control.
* Resource ownership validation.
* Parameterized database queries.
* Secure session or token handling.
* Centralized exception handling.
* Security event logging.
* Dependency vulnerability scanning.

Map each implemented security control to the relevant OWASP category.

### 🖆 Exercise: Threat Modeling

Design a simple e-commerce checkout system.

Identify:

* Important assets.
* User and administrator roles.
* External services.
* Trust boundaries.
* Potential abuse cases.
* Security controls.
* Failure scenarios.

Draw the architecture and threat flow using Mermaid.

# 🗁 Key Takeaways

* OWASP Top 10:2025 identifies ten major categories of web application security risk.
* Broken Access Control remains a critical application security concern.
* Security misconfiguration can undermine otherwise secure software.
* Supply-chain security must cover dependencies, build pipelines, and artifact distribution.
* Cryptography must be implemented with appropriate algorithms and key management.
* Injection prevention requires separation of untrusted data from executable instructions.
* Secure design addresses security requirements before implementation.
* Authentication and authorization solve different security problems.
* Software and data integrity require trustworthy verification mechanisms.
* Logging must be connected to monitoring and alerting.
* Applications must fail safely when exceptional conditions occur.
* Security is a continuous engineering responsibility throughout development and operations.

# 🗁 Further Reading

* [OWASP Top 10:2025 – Official Project](https://top10.owasp.org/)
* [OWASP Top 10:2025 – Introduction](https://top10.owasp.org/2025/0x00_2025-Introduction/)
* [OWASP Developer Guide](https://devguide.owasp.org/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

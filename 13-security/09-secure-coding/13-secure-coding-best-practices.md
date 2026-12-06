# Secure Coding Best Practices

Secure coding is the practice of designing, implementing, testing, and maintaining software in ways that minimize security vulnerabilities.

It integrates security into every stage of software development rather than treating security as a separate activity performed only before deployment.

For web developers and software architects, secure coding requires understanding how applications process untrusted input, manage identities, handle sensitive information, communicate with external systems, and enforce access controls.

This document consolidates practical secure coding principles and establishes a reusable security baseline for application development.

# 🗁 Objectives of Secure Coding

Secure coding aims to:

* Prevent common application vulnerabilities.
* Protect sensitive information.
* Enforce authentication and authorization correctly.
* Reduce application attack surfaces.
* Protect APIs, databases, files, and external integrations.
* Minimize the impact of security failures.
* Improve software reliability and maintainability.
* Establish consistent security practices across development teams.

# 🗁 Secure Coding Principles

Several foundational principles guide secure software development.

**Least privilege**

Every user, service, process, and application component should receive only the permissions required to perform its responsibilities.

**Defense in depth**

Use multiple independent security controls so that one failed control does not expose the entire system.

**Secure by default**

Default application configurations should favor restrictive and secure behavior.

**Fail securely**

When an operation fails, the application should not accidentally expose data or grant unauthorized access.

**Complete mediation**

Validate authorization whenever a protected resource or operation is accessed.

**Minimize attack surface**

Remove unnecessary endpoints, dependencies, permissions, services, and functionality.

**Separation of duties**

Separate sensitive responsibilities so that one compromised component or identity cannot automatically control the entire system.

**Keep security simple**

Prefer straightforward, well-understood security mechanisms over complicated custom implementations.

# 🗁 Threat Modeling Before Implementation

Threat modeling identifies potential attacks and security weaknesses before code is written.

A useful process is:

1. Identify application assets.
2. Identify trust boundaries.
3. Map application entry points.
4. Identify potential attackers and capabilities.
5. Analyze threats.
6. Determine security controls.
7. Validate the proposed mitigations.

The STRIDE model provides a practical threat classification:

| Threat | Description |
|---|---|
| Spoofing | Impersonating another identity |
| Tampering | Unauthorized modification of data |
| Repudiation | Denying an action without sufficient evidence |
| Information Disclosure | Exposing confidential information |
| Denial of Service | Making a service unavailable |
| Elevation of Privilege | Gaining unauthorized permissions |

Example threat-model diagram:

```mermaid
flowchart TD
    A["User or External Client"] --> B["API Gateway"]
    B --> C["Authentication"]
    C --> D["Authorization"]
    D --> E["Application Service"]
    E --> F["Database"]
    E --> G["External Service"]

    H["Attacker"] -.-> A
    H -.-> B
    H -.-> G

    I["Security Controls"] --> B
    I --> C
    I --> D
    I --> E
    I --> F
```

Security controls should be selected according to the assets, trust boundaries, and threats identified.

# 🗁 Input Validation

Never trust input received from clients, external services, files, or other systems.

Validate input on the server, even when client-side validation is already implemented.

A secure validation strategy includes:

* Type validation.
* Required-field validation.
* Length restrictions.
* Range validation.
* Format validation.
* Allowlist validation.
* Business-rule validation.
* Rejection of unexpected properties.

Example using TypeScript:

```typescript
interface CreateUserInput {
  name: string;
  email: string;
  age: number;
}

function validateCreateUser(
  input: unknown
): CreateUserInput {
  if (
    typeof input !== "object" ||
    input === null ||
    Array.isArray(input)
  ) {
    throw new Error("Invalid request body");
  }

  const data = input as Record<string, unknown>;

  if (
    typeof data.name !== "string" ||
    data.name.length < 2 ||
    data.name.length > 100
  ) {
    throw new Error("Invalid name");
  }

  if (
    typeof data.email !== "string" ||
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email)
  ) {
    throw new Error("Invalid email");
  }

  if (
    typeof data.age !== "number" ||
    !Number.isInteger(data.age) ||
    data.age < 18 ||
    data.age > 120
  ) {
    throw new Error("Invalid age");
  }

  return {
    name: data.name,
    email: data.email,
    age: data.age
  };
}
```

For production applications, use established validation libraries and schemas rather than building increasingly complex validation systems manually.

# 🗁 Output Encoding

Encode output according to its destination context.

Untrusted data should not be inserted directly into HTML, JavaScript, CSS, or URL contexts.

Example:

```typescript
const userInput = "<script>alert('xss')</script>";
```

When rendered as plain text, it should remain text rather than executable markup.

Use framework-provided escaping and safe DOM APIs.

Avoid:

```javascript
element.innerHTML = userInput;
```

Prefer:

```javascript
element.textContent = userInput;
```

For server-rendered applications, use template engines that escape values by default and avoid unsafe rendering features unless the content has been properly sanitized.

# 🗁 SQL Injection Prevention

Never construct SQL statements by concatenating untrusted input.

Unsafe:

```typescript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

An attacker may manipulate the query structure through the supplied value.

Use parameterized queries:

```typescript
const result = await db.query(
  "SELECT id, email FROM users WHERE email = $1",
  [email]
);
```

For dynamic SQL identifiers such as table names or sort columns, use strict allowlists because ordinary value parameters do not generally represent SQL identifiers.

# 🗁 Cross-Site Scripting Prevention

Cross-Site Scripting (XSS) occurs when untrusted content is interpreted as executable browser content.

Prevention strategies include:

* Context-aware output encoding.
* Safe DOM manipulation.
* Avoiding unsafe HTML insertion.
* Sanitizing intentionally accepted HTML.
* Using Content Security Policy.
* Avoiding unsafe JavaScript URL schemes.
* Keeping frontend dependencies updated.

Example Content Security Policy:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Adapt policies to the application's actual resources and deployment architecture.

# 🗁 Cross-Site Request Forgery Prevention

Cross-Site Request Forgery (CSRF) can cause a browser to send unwanted authenticated requests to an application.

For applications using cookie-based authentication:

* Use appropriate CSRF protection.
* Validate anti-CSRF tokens.
* Configure cookies with `SameSite` appropriately.
* Use secure cookie attributes.
* Validate request origins where appropriate.
* Do not perform state-changing operations through GET requests.

Example:

```http
Set-Cookie: session=opaque-value; HttpOnly; Secure; SameSite=Lax; Path=/
```

`SameSite` is one layer of protection and should not automatically replace a proper CSRF defense when the application requires one.

# 🗁 Authentication Security

Authentication verifies the identity of a user or system.

Secure authentication practices include:

* Use established authentication protocols.
* Require appropriate password strength.
* Implement account recovery securely.
* Support multi-factor authentication.
* Apply rate limits to login attempts.
* Avoid revealing whether an account exists.
* Use secure session management.
* Monitor suspicious authentication activity.

Never implement password storage using plaintext or reversible encryption.

# 🗁 Password Hashing

Passwords should be stored using dedicated password-hashing algorithms.

Recommended choices include:

* Argon2id.
* scrypt.
* bcrypt.
* PBKDF2 with appropriate parameters.

Use a unique salt for every password and rely on a maintained implementation that handles salt generation and verification correctly.

Example using Argon2:

```typescript
import argon2 from "argon2";

async function hashPassword(
  password: string
): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id
  });
}

async function verifyPassword(
  hash: string,
  password: string
): Promise<boolean> {
  return argon2.verify(hash, password);
}
```

Do not invent a custom password-hashing algorithm.

# 🗁 Authorization and Access Control

Authentication alone does not establish permission to access a resource.

Every protected operation must enforce authorization.

Example:

```typescript
interface User {
  id: string;
  role: "admin" | "user";
}

function canDeleteUser(
  currentUser: User,
  targetUserId: string
): boolean {
  return (
    currentUser.role === "admin" ||
    currentUser.id === targetUserId
  );
}
```

The example illustrates a policy decision, but real applications should enforce permissions consistently at the service or authorization layer.

For resource-based access, verify ownership or explicit permissions on every request.

Never rely exclusively on frontend controls to protect sensitive operations.

# 🗁 Session Management

Sessions maintain authenticated state between requests.

Secure session practices include:

* Generate unpredictable session identifiers.
* Store session state securely.
* Use `HttpOnly` and `Secure` cookie attributes.
* Apply appropriate `SameSite` settings.
* Regenerate session identifiers after authentication.
* Expire inactive sessions.
* Invalidate sessions during logout.
* Revoke sessions after sensitive account changes.
* Protect session storage from unauthorized access.

Example Express configuration:

```typescript
import session from "express-session";

app.use(
  session({
    name: "app_session",
    secret: process.env.SESSION_SECRET!,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: true,
      sameSite: "lax",
      maxAge: 1000 * 60 * 30
    }
  })
);
```

Use a production-ready shared session store rather than Express's default in-memory store.

Ensure the secret is validated at startup and that secure cookie settings match the deployment environment.

# 🗁 Secure Token Handling

Tokens are commonly used for authentication, authorization, and API access.

Secure token practices include:

* Protect signing keys and secrets.
* Verify token signatures.
* Validate issuer and audience where applicable.
* Validate expiration and not-before claims.
* Restrict accepted signing algorithms.
* Avoid storing sensitive information in readable token claims.
* Use short-lived access tokens where appropriate.
* Implement refresh-token rotation and revocation strategies.
* Prevent token leakage through logs and URLs.

Never trust a token merely because its payload can be decoded.

# 🗁 Secrets Management

Never hardcode credentials, API keys, database passwords, or signing secrets in source code.

Avoid:

```typescript
const databasePassword = "my-secret-password";
```

Prefer environment-based configuration or a dedicated secrets-management system.

```typescript
const databasePassword =
  process.env.DATABASE_PASSWORD;

if (!databasePassword) {
  throw new Error(
    "DATABASE_PASSWORD is not configured"
  );
}
```

Production secrets should be stored in controlled secret-management systems and made available only to authorized workloads.

Never commit real secrets to Git repositories.

# 🗁 Secure Error Handling

Error messages should provide useful information without exposing internal implementation details.

Avoid returning:

* Stack traces.
* Database queries.
* Internal file paths.
* Environment variables.
* Authentication tokens.
* Passwords.
* Infrastructure details.

Example Express error handler:

```typescript
import {
  Request,
  Response,
  NextFunction
} from "express";

function errorHandler(
  error: Error,
  req: Request,
  res: Response,
  next: NextFunction
) {
  console.error("Request failed", {
    message: error.message,
    path: req.path
  });

  res.status(500).json({
    error: "Internal server error"
  });
}
```

In production, use structured logging with appropriate redaction and avoid exposing sensitive values through error objects.

# 🗁 Secure Logging and Monitoring

Logs are essential for detecting security incidents and investigating failures.

Useful security events include:

* Authentication failures.
* Successful login events.
* Authorization failures.
* Password and credential changes.
* Administrative operations.
* Suspicious request patterns.
* Configuration changes.
* Security policy violations.

Never log passwords, session identifiers, access tokens, or other sensitive secrets.

Use centralized logging with appropriate access controls, retention policies, and tamper-resistant storage where required.

# 🗁 Secure HTTP Headers

HTTP security headers help browsers enforce additional security restrictions.

Common headers include:

| Header | Purpose |
|---|---|
| Content-Security-Policy | Restricts permitted content sources |
| Strict-Transport-Security | Enforces HTTPS after browser policy is established |
| X-Content-Type-Options | Prevents MIME-type sniffing |
| Referrer-Policy | Controls referrer information |
| Permissions-Policy | Restricts selected browser capabilities |
| frame-ancestors | Controls embedding through CSP |

Example Express configuration using Helmet:

```typescript
import helmet from "helmet";

app.use(helmet());
```

Review the generated headers and configure policies according to application requirements.

# 🗁 Secure File Handling

File uploads and downloads create risks involving malicious content, path traversal, unauthorized access, and resource exhaustion.

Follow these practices:

* Restrict upload size.
* Validate file extensions.
* Inspect actual file content.
* Generate server-side filenames.
* Store uploads outside executable application directories.
* Prevent path traversal.
* Enforce authorization on downloads.
* Scan files where appropriate.
* Avoid trusting client-provided MIME types.
* Apply storage quotas and retention policies.

Example:

```typescript
import path from "node:path";
import crypto from "node:crypto";

function createStoredFilename(
  originalName: string
): string {
  const extension = path.extname(originalName)
    .toLowerCase();

  const allowed = new Set([
    ".pdf",
    ".png",
    ".jpg"
  ]);

  if (!allowed.has(extension)) {
    throw new Error("Unsupported file type");
  }

  return `${crypto.randomUUID()}${extension}`;
}
```

This is only a filename-generation example. Actual upload handling must also validate file contents, enforce authorization, and safely store the uploaded data.

# 🗁 Secure API Development

APIs should enforce consistent security controls across every endpoint.

Essential practices include:

* Authenticate protected requests.
* Enforce resource-level authorization.
* Validate request bodies and parameters.
* Restrict accepted content types.
* Apply request-size limits.
* Rate-limit sensitive operations.
* Use HTTPS.
* Configure CORS explicitly.
* Validate pagination and filtering parameters.
* Avoid excessive data exposure.
* Version APIs carefully.
* Document authentication and authorization requirements.

Example Express configuration:

```typescript
import express from "express";
import helmet from "helmet";
import rateLimit from "express-rate-limit";

const app = express();

app.use(helmet());

app.use(express.json({
  limit: "100kb"
}));

app.use(
  rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100,
    standardHeaders: "draft-8",
    legacyHeaders: false
  })
);
```

This provides baseline controls. Apply stricter limits to login, password recovery, payment, and other sensitive endpoints.

# 🗁 CORS Configuration

Cross-Origin Resource Sharing controls which browser origins may access resources.

Avoid unrestricted production policies when the application handles sensitive data.

Example:

```typescript
import cors from "cors";

app.use(
  cors({
    origin: [
      "https://app.example.com"
    ],
    methods: [
      "GET",
      "POST",
      "PUT",
      "DELETE"
    ],
    credentials: true
  })
);
```

When credentials are enabled, do not use a wildcard origin. Validate allowed origins against an explicit policy.

CORS is a browser access-control mechanism, not a replacement for authentication or authorization.

# 🗁 Cryptography Best Practices

Use established cryptographic libraries and protocols.

Important practices:

* Prefer modern, standardized algorithms.
* Use authenticated encryption for confidential data.
* Use secure random-number generators.
* Protect private keys.
* Rotate cryptographic keys according to policy.
* Avoid deprecated algorithms.
* Never invent custom cryptographic protocols.
* Use TLS for data in transit.
* Use appropriate password-hashing algorithms for passwords.

For random values in Node.js:

```typescript
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("hex");
```

Do not use `Math.random()` for security-sensitive tokens.

# 🗁 Secure Dependency Management

Third-party packages can introduce vulnerabilities and supply-chain threats.

Maintain dependency security through:

* Regular vulnerability scanning.
* Trusted package registries.
* Lockfile management.
* Package provenance review where available.
* Automated dependency update pull requests.
* Removal of unused dependencies.
* Review of installation scripts.
* Software Bill of Materials generation.
* Timely remediation of vulnerable packages.

Example:

```bash
npm ci
npm audit
npm outdated
```

Treat scanner findings as inputs to risk assessment rather than assuming every reported vulnerability is exploitable.

# 🗁 Memory and Resource Safety

Applications should handle memory, CPU, file descriptors, network connections, and other resources carefully.

Prevent resource exhaustion by:

* Limiting request body sizes.
* Applying execution timeouts.
* Limiting concurrent operations.
* Closing database connections appropriately.
* Releasing resources after use.
* Avoiding unbounded collections.
* Limiting recursive processing.
* Validating uploaded file sizes.
* Applying rate limits.

Example:

```typescript
const controller = new AbortController();

const timeout = setTimeout(() => {
  controller.abort();
}, 5000);

try {
  const response = await fetch(
    "https://api.example.com/data",
    {
      signal: controller.signal
    }
  );

  if (!response.ok) {
    throw new Error("External request failed");
  }
} finally {
  clearTimeout(timeout);
}
```

Use bounded timeouts and cancellation throughout external service integrations.

# 🗁 Database Security

Databases frequently contain sensitive application data and require dedicated protection.

Follow these practices:

* Use parameterized queries.
* Apply least-privilege database accounts.
* Restrict network access.
* Encrypt connections.
* Protect backups.
* Separate administrative and application accounts.
* Avoid exposing database errors.
* Apply appropriate constraints.
* Monitor suspicious database activity.
* Patch database software regularly.

Avoid granting application accounts unrestricted administrative privileges.

# 🗁 Data Protection and Privacy

Applications should collect and process only the information required for their intended purpose.

Important practices include:

* Data minimization.
* Appropriate encryption at rest.
* Encryption in transit.
* Access restrictions.
* Retention and deletion policies.
* Sensitive-data classification.
* Secure backups.
* Privacy-aware logging.
* Controlled data exports.
* Secure handling of personal information.

Avoid storing sensitive data unnecessarily, especially in logs, caches, analytics systems, and browser storage.

# 🗁 Secure Configuration Management

Security-sensitive configuration should be explicit and environment-specific.

Examples include:

* Database connection settings.
* Session configuration.
* Authentication providers.
* CORS policies.
* TLS settings.
* Allowed upload types.
* Request-size limits.
* Rate limits.
* Feature flags.
* Secrets and credentials.

Use secure defaults and validate required configuration during application startup.

Avoid exposing internal configuration through public endpoints or error messages.

# 🗁 Secure Development Lifecycle

Security should be integrated throughout the Software Development Life Cycle (SDLC).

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

Each stage has distinct security responsibilities.

| SDLC Stage | Security Activities |
|---|---|
| Requirements | Define security and privacy requirements |
| Design | Threat modeling and trust-boundary analysis |
| Implementation | Apply secure coding standards |
| Review | Inspect code and dependency changes |
| Testing | Perform SAST, DAST, and security tests |
| Deployment | Apply secure configuration and access controls |
| Monitoring | Detect suspicious activity |
| Maintenance | Patch vulnerabilities and improve controls |

# 🗁 Security Testing Strategy

No single testing technique can identify every security weakness.

Use multiple complementary approaches.

**Static Application Security Testing (SAST)**

Analyzes source code without executing the application.

**Dynamic Application Security Testing (DAST)**

Tests a running application by sending requests and examining its behavior.

**Software Composition Analysis (SCA)**

Identifies vulnerable third-party dependencies and related supply-chain risks.

**Interactive Application Security Testing (IAST)**

Observes application behavior during execution using instrumentation.

**Penetration Testing**

Simulates realistic attack techniques to identify exploitable weaknesses.

**Manual Code Review**

Allows engineers to evaluate business logic, authorization boundaries, and security assumptions that automated tools may miss.

```mermaid
flowchart TD
    A["Application Security Testing"] --> B["SAST"]
    A --> C["DAST"]
    A --> D["SCA"]
    A --> E["IAST"]
    A --> F["Penetration Testing"]
    A --> G["Manual Code Review"]
```

# 🗁 Security Code Review Checklist

Before merging application changes, review the following areas:

**Input and output**

* [ ] All untrusted input is validated.
* [ ] Output is encoded according to context.
* [ ] SQL queries use parameterization.
* [ ] File paths and uploaded files are validated.
* [ ] Request sizes and formats are restricted.

**Authentication and authorization**

* [ ] Authentication is enforced where required.
* [ ] Authorization is checked for every protected operation.
* [ ] Resource ownership is verified.
* [ ] Session handling is secure.
* [ ] Sensitive actions have appropriate additional verification.

**Data and secrets**

* [ ] No credentials are hardcoded.
* [ ] Sensitive data is protected.
* [ ] Secrets are not exposed in logs.
* [ ] Encryption is implemented using established libraries.
* [ ] Data retention and deletion requirements are respected.

**Application configuration**

* [ ] Secure HTTP headers are configured.
* [ ] CORS follows an explicit policy.
* [ ] Production debug settings are disabled.
* [ ] Error responses do not expose internal details.
* [ ] Rate limits and timeouts are configured.

**Dependencies and deployment**

* [ ] Dependencies are scanned.
* [ ] Lockfiles are committed.
* [ ] Container images are scanned where applicable.
* [ ] CI/CD permissions follow least privilege.
* [ ] Deployment secrets are managed securely.

**Testing and monitoring**

* [ ] Security tests cover important operations.
* [ ] Authorization failures are tested.
* [ ] Security events are logged appropriately.
* [ ] Automated security checks pass.
* [ ] Remaining risks are documented.

# 🗁 Common Secure Coding Mistakes

| Mistake | Security Impact |
|---|---|
| Trusting client-side validation | Malicious input reaches server logic |
| Concatenating SQL strings | SQL injection |
| Rendering untrusted HTML | Cross-Site Scripting |
| Checking permissions only in the frontend | Unauthorized resource access |
| Storing plaintext passwords | Credential compromise |
| Hardcoding secrets | Secret exposure |
| Returning detailed errors | Information disclosure |
| Using predictable tokens | Session or token compromise |
| Disabling TLS verification | Susceptibility to interception |
| Using unrestricted CORS | Unintended cross-origin access |
| Ignoring dependency vulnerabilities | Supply-chain exposure |
| Logging sensitive information | Credential and data leakage |
| Running services with excessive privileges | Increased impact of compromise |

# 🗁 Secure Coding Standards and References

Use established security standards and guidance when defining organizational development practices.

| Standard or Resource | Purpose |
|---|---|
| OWASP Top 10 | Common web application security risks |
| OWASP ASVS | Application security verification requirements |
| OWASP Cheat Sheet Series | Practical implementation guidance |
| OWASP SAMM | Software assurance maturity model |
| CWE | Common software weakness classifications |
| NIST SSDF | Secure software development practices |
| CERT Secure Coding Standards | Language-specific secure coding guidance |
| ISO/IEC 27001 | Information security management requirements |

These resources complement internal engineering standards and application-specific threat models.

# 🗁 Practical Secure Coding Workflow for Node.js

A practical baseline for an Express and TypeScript application can be organized into the following steps:

1. Validate environment configuration at startup.
2. Configure security middleware.
3. Apply request-size and rate limits.
4. Validate request bodies and parameters.
5. Authenticate protected routes.
6. Enforce authorization in service operations.
7. Use parameterized database queries.
8. Protect sessions and authentication tokens.
9. Handle errors centrally.
10. Apply structured logging and secret redaction.
11. Scan dependencies and review updates.
12. Run automated security tests in CI/CD.
13. Deploy with least-privilege permissions.
14. Monitor security events and remediate findings.

Example application structure:

```text
src/
├── config/
│   ├── environment.ts
│   └── database.ts
├── middleware/
│   ├── authentication.ts
│   ├── authorization.ts
│   ├── error-handler.ts
│   └── rate-limit.ts
├── modules/
│   └── users/
│       ├── user.controller.ts
│       ├── user.service.ts
│       ├── user.repository.ts
│       └── user.schema.ts
├── security/
│   ├── password.ts
│   └── token.ts
├── app.ts
└── server.ts
```

This organization separates configuration, middleware, business logic, persistence, and security-related functionality. It is a structural example rather than a mandatory architecture.

# 🗁 Secure Coding Maturity

Secure coding practices can be improved progressively.

| Level | Characteristics |
|---|---|
| Initial | Basic validation and ad hoc security reviews |
| Developing | Shared coding standards and automated checks |
| Established | Threat modeling, security testing, and dependency management |
| Advanced | Continuous security monitoring and measurable remediation |
| Optimized | Risk-driven security engineering and continuous improvement |

Maturity should be measured through practical outcomes such as vulnerability remediation time, recurring defect rates, security-test coverage, and policy compliance.

# 🗁 Final Secure Coding Checklist

* [ ] Security requirements are defined before implementation.
* [ ] Threat modeling is performed for important features.
* [ ] Untrusted input is validated on the server.
* [ ] Output is encoded safely.
* [ ] Database queries are parameterized.
* [ ] Authentication uses established mechanisms.
* [ ] Authorization is enforced at resource and operation levels.
* [ ] Passwords use secure password-hashing algorithms.
* [ ] Sessions and tokens are protected.
* [ ] Secrets are managed outside source code.
* [ ] Errors do not expose sensitive information.
* [ ] Security events are logged without leaking secrets.
* [ ] HTTPS and appropriate security headers are configured.
* [ ] File uploads and downloads are restricted.
* [ ] APIs enforce rate limits and request validation.
* [ ] Dependencies are regularly scanned and updated.
* [ ] Sensitive data is protected throughout its lifecycle.
* [ ] Security tests are integrated into CI/CD.
* [ ] Production systems use least-privilege access.
* [ ] Security findings are tracked and remediated.

# 🗁 Summary

Secure coding is a continuous engineering discipline that reduces vulnerabilities throughout the software lifecycle.

It requires secure architecture, input validation, output encoding, strong authentication, correct authorization, safe data handling, dependency management, security testing, and continuous monitoring.

The most effective approach is to make security part of everyday development decisions, supported by repeatable standards, automated controls, code review, and measurable remediation processes.

Security is not a final feature added to an application. It is a quality attribute that must be maintained throughout the application's lifetime.

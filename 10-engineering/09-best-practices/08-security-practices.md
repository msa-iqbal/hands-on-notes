# Security Practices

Software security is the discipline of protecting applications, infrastructure, data, and users against unauthorized access, exploitation, modification, disclosure, and disruption.

Secure software is designed to prevent vulnerabilities, detect suspicious activity, limit the impact of successful attacks, and recover safely from security incidents.

Security must be considered throughout the software development lifecycle rather than treated as a final deployment task.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand fundamental software security principles.
* Identify common application vulnerabilities.
* Apply secure coding practices.
* Protect authentication and authorization mechanisms.
* Validate and sanitize untrusted input.
* Secure APIs, databases, and infrastructure.
* Manage secrets and dependencies safely.
* Understand encryption and secure communication.
* Integrate security testing into development workflows.
* Apply defense-in-depth and secure deployment practices.

# 🗁 Security Fundamentals

### 🖆 What Is Software Security?

Software security protects software systems against threats that could compromise confidentiality, integrity, or availability.

Security engineering considers:

* Users and identities.
* Application code.
* Data storage.
* Network communication.
* Infrastructure.
* Third-party dependencies.
* Deployment pipelines.
* Operational procedures.

A vulnerability is a weakness that can be exploited.

A threat is a potential cause of harm.

An attack is an attempt to exploit a weakness.

A security incident occurs when an event compromises or threatens security objectives.

### 🖆 CIA Triad

The CIA triad is a foundational information-security model.

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Prevent unauthorized information disclosure | Encrypt sensitive customer data |
| Integrity | Prevent unauthorized or incorrect modification | Validate and authorize financial transactions |
| Availability | Ensure authorized users can access services | Protect against denial-of-service attacks |

All three properties must be considered when designing secure systems.

### 🖆 Authentication

Authentication verifies the identity of a user, application, or system.

Common authentication mechanisms include:

* Passwords.
* Multi-factor authentication.
* One-time passwords.
* Passkeys.
* Client certificates.
* API keys.
* OAuth 2.0 and OpenID Connect.

Authentication answers:

"Who are you?"

### 🖆 Authorization

Authorization determines what an authenticated identity is permitted to do.

Examples:

* A customer can view their own orders.
* An administrator can manage user accounts.
* A support agent can inspect assigned customer records.
* A service account can access a specific API.

Authorization answers:

"What are you allowed to do?"

Authentication and authorization are separate security controls. Successful authentication does not automatically grant access to every resource.

### 🖆 Accounting and Auditing

Accounting and auditing record security-relevant actions.

Examples include:

* Login attempts.
* Password changes.
* Permission changes.
* Administrative operations.
* Data exports.
* Sensitive record access.
* Failed authorization attempts.

Audit logs support investigations, compliance, and accountability.

# 🗁 Security Principles

### 🖆 Principle of Least Privilege

Every user, process, and service should receive only the permissions necessary to perform its responsibilities.

Examples:

* A reporting service receives read-only database access.
* A deployment process can update application infrastructure but cannot access unrelated production secrets.
* A customer cannot access another customer's records.
* A background worker can consume only its assigned queue.

Least privilege reduces the damage caused by compromised credentials or software vulnerabilities.

### 🖆 Defense in Depth

Defense in depth uses multiple independent security controls to protect a system.

For example:

```mermaid
flowchart TD
    A[External Threats] --> B[Network Security]
    B --> C[Application Gateway]
    C --> D[Authentication]
    D --> E[Authorization]
    E --> F[Input Validation]
    F --> G[Application Logic]
    G --> H[Database Access Controls]
    H --> I[Encryption and Monitoring]
```

If one control fails, other controls can still reduce the risk or impact of an attack.

### 🖆 Secure by Default

Systems should begin with restrictive and secure configurations.

Examples:

* Deny access unless explicitly permitted.
* Disable unused services.
* Avoid publicly exposing administrative interfaces.
* Require authentication for protected endpoints.
* Disable debug mode in production.
* Use secure cookie settings.
* Reject invalid input.

### 🖆 Fail Securely

When a security control fails, the system should avoid granting unintended access.

For example, if an authorization service is unavailable, a sensitive operation should not automatically become permitted.

The application should return an appropriate failure response and record the operational event.

### 🖆 Separation of Duties

Sensitive operations should not depend on unrestricted authority held by a single identity.

Examples:

* One person requests a production deployment and another approves it.
* Financial transfers require separate initiation and approval.
* Privileged access requires an explicit authorization process.

### 🖆 Minimize Attack Surface

The attack surface consists of the interfaces, components, services, and entry points that attackers may target.

Reduce it by:

* Removing unused endpoints.
* Disabling unnecessary services.
* Limiting exposed network ports.
* Removing unused dependencies.
* Restricting administrative access.
* Avoiding unnecessary permissions.
* Keeping software updated.

# 🗁 Threat Modeling

### 🖆 What Is Threat Modeling?

Threat modeling is a structured process for identifying potential threats and deciding how to reduce their impact.

It should be performed during architecture and design, then revisited when significant system changes occur.

A threat model typically identifies:

* Assets.
* Trust boundaries.
* Entry points.
* Actors.
* Data flows.
* Threat scenarios.
* Security controls.
* Residual risks.

### 🖆 Assets

Assets are resources that require protection.

Examples:

* Customer information.
* Authentication credentials.
* Payment records.
* Source code.
* API tokens.
* Business transactions.
* Infrastructure configurations.

### 🖆 Trust Boundaries

A trust boundary separates components or environments with different security assumptions.

Examples:

* Internet and internal network.
* Browser and backend API.
* Application and database.
* One microservice and another.
* Development and production environments.

Data crossing a trust boundary should be validated and authorized appropriately.

### 🖆 STRIDE Model

STRIDE is a threat-classification model.

| Threat | Description | Example |
|---|---|---|
| Spoofing | Impersonating another identity | Stolen session token |
| Tampering | Unauthorized data modification | Changing transaction parameters |
| Repudiation | Denying an action without adequate evidence | Missing audit records |
| Information Disclosure | Exposing protected information | Leaking database records |
| Denial of Service | Making a service unavailable | Flooding an API |
| Elevation of Privilege | Gaining unauthorized permissions | Exploiting an authorization flaw |

### 🖆 Threat Modeling Workflow

```mermaid
flowchart TD
    A[Identify System and Assets] --> B[Map Architecture and Data Flows]
    B --> C[Identify Trust Boundaries]
    C --> D[Identify Threats]
    D --> E[Evaluate Risk]
    E --> F[Select Security Controls]
    F --> G[Validate Mitigations]
    G --> H[Review After System Changes]
```

### 🖆 Risk Assessment

Risk assessment considers the likelihood and impact of a threat.

A simple model is:

\[
Risk = Likelihood \times Impact
\]

This is a prioritization aid rather than a universal quantitative security formula.

Consider:

* Probability of exploitation.
* Required attacker capabilities.
* Exposure of the vulnerable component.
* Sensitivity of affected data.
* Business consequences.
* Existing compensating controls.

# 🗁 Common Application Vulnerabilities

### 🖆 OWASP Top 10

The OWASP Top 10 is a widely used awareness document describing important web application security risk categories.

The 2025 edition includes:

* A01: Broken Access Control.
* A02: Security Misconfiguration.
* A03: Software Supply Chain Failures.
* A04: Cryptographic Failures.
* A05: Injection.
* A06: Insecure Design.
* A07: Authentication Failures.
* A08: Software or Data Integrity Failures.
* A09: Security Logging and Alerting Failures.
* A10: Mishandling of Exceptional Conditions.

These categories are not a complete security checklist. Applications should also use threat modeling, secure architecture reviews, and testing.

### 🖆 Broken Access Control

Broken access control occurs when users can perform actions or access resources outside their permissions.

Example vulnerability:

```typescript
app.get("/users/:id", async (req, res) => {
  const user = await database.users.findById(
    req.params.id,
  );

  return res.json(user);
});
```

This endpoint does not demonstrate any ownership or permission check.

A safer approach:

```typescript
app.get("/users/:id", requireAuthentication, async (req, res) => {
  const requestedUserId = req.params.id;
  const currentUser = req.user;

  if (
    currentUser.id !== requestedUserId &&
    currentUser.role !== "admin"
  ) {
    return res.status(403).json({
      error: "Forbidden",
    });
  }

  const user = await database.users.findById(
    requestedUserId,
  );

  if (!user) {
    return res.status(404).json({
      error: "User not found",
    });
  }

  return res.json(user);
});
```

Authorization must be enforced on the server. Hiding buttons in the frontend is not an authorization mechanism.

### 🖆 Injection Attacks

Injection occurs when untrusted input is interpreted as executable commands or query syntax.

Common types include:

* SQL injection.
* NoSQL injection.
* Operating-system command injection.
* LDAP injection.
* Template injection.

Vulnerable SQL example:

```typescript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

An attacker may manipulate the query through the supplied email value.

Use parameterized queries:

```typescript
const result = await database.query(
  "SELECT id, email FROM users WHERE email = $1",
  [email],
);
```

Parameterized queries separate data from executable SQL syntax.

### 🖆 Cross-Site Scripting

Cross-Site Scripting (XSS) occurs when untrusted content is executed as script in another user's browser.

Common categories:

* Stored XSS.
* Reflected XSS.
* DOM-based XSS.

Potential defenses:

* Context-aware output encoding.
* Safe DOM APIs.
* Sanitization of permitted HTML.
* Content Security Policy.
* Avoiding unsafe HTML insertion.
* Secure framework rendering practices.

React example:

```tsx
function UserProfile({ name }: { name: string }) {
  return <h1>{name}</h1>;
}
```

React escapes ordinary text content by default.

Avoid rendering untrusted content through `dangerouslySetInnerHTML` unless it has been processed using a suitable, maintained HTML sanitizer and a well-defined policy.

### 🖆 Cross-Site Request Forgery

Cross-Site Request Forgery (CSRF) tricks an authenticated browser into sending an unwanted request to an application.

Potential defenses include:

* Anti-CSRF tokens.
* SameSite cookie settings.
* Origin and Referer validation where appropriate.
* Requiring re-authentication for sensitive operations.
* Avoiding state-changing GET requests.

SameSite cookies are useful but should not be treated as a universal replacement for CSRF defenses in every authentication architecture.

### 🖆 Server-Side Request Forgery

Server-Side Request Forgery (SSRF) occurs when an attacker causes a server to make requests to unintended destinations.

For example, a URL-fetching feature may be manipulated into accessing:

* Internal services.
* Cloud metadata endpoints.
* Private network resources.
* Administrative interfaces.

Defenses include:

* Allowlisting permitted destinations.
* Restricting private and reserved IP ranges.
* Validating DNS resolution.
* Revalidating redirect destinations.
* Restricting outbound network access.
* Applying connection and response-size limits.

### 🖆 Path Traversal

Path traversal occurs when user-controlled paths access files outside an intended directory.

Vulnerable example:

```typescript
const filePath = `/uploads/${req.query.file}`;
```

A safer implementation should:

* Resolve paths against a fixed storage directory.
* Normalize paths.
* Reject paths outside the allowed directory.
* Avoid trusting user-provided filesystem paths.
* Prefer server-generated file identifiers.

Example:

```typescript
import path from "node:path";

const uploadDirectory = path.resolve("uploads");

function resolveUploadPath(fileName: string): string {
  const resolvedPath = path.resolve(
    uploadDirectory,
    fileName,
  );

  if (
    resolvedPath === uploadDirectory ||
    !resolvedPath.startsWith(
      uploadDirectory + path.sep,
    )
  ) {
    throw new Error("Invalid file path");
  }

  return resolvedPath;
}
```

For systems exposed to untrusted filesystem operations, account for symbolic links and filesystem race conditions as well.

# 🗁 Input Validation and Data Handling

### 🖆 Validate All Untrusted Input

Untrusted input can originate from:

* HTTP requests.
* Query parameters.
* Request bodies.
* URL paths.
* Uploaded files.
* Message queues.
* Third-party APIs.
* Environment variables.
* External data imports.

Validation should enforce:

* Expected data types.
* Required fields.
* Allowed values.
* String length.
* Numeric ranges.
* Data formats.
* Business constraints.

Example using Zod:

```typescript
import { z } from "zod";

const CreateUserSchema = z.object({
  name: z.string().trim().min(2).max(100),
  email: z.string().email().max(254),
  age: z.number().int().min(18).max(120),
});

type CreateUserInput = z.infer<
  typeof CreateUserSchema
>;

function validateCreateUser(input: unknown): CreateUserInput {
  return CreateUserSchema.parse(input);
}
```

Validation libraries should be configured according to the application's exact data requirements.

### 🖆 Validation Versus Sanitization

Validation determines whether input conforms to an expected specification.

Sanitization transforms input into an acceptable representation.

For example:

* Validation rejects an invalid email address.
* Sanitization removes or encodes unsafe HTML according to a specific output context.

Sanitization is not a universal defense against injection. Prefer parameterized queries, context-aware encoding, and safe APIs.

### 🖆 File Upload Security

File uploads introduce security risks.

Controls should include:

* File-size limits.
* Allowed file types.
* Content-type verification.
* File-signature inspection.
* Randomized server-side filenames.
* Storage outside publicly executable directories.
* Malware scanning where appropriate.
* Access control.
* Safe download headers.

Do not trust the filename extension or client-supplied MIME type as proof of file content.

# 🗁 Authentication Security

### 🖆 Password Storage

Passwords should never be stored as plaintext or reversibly encrypted for routine authentication.

Use a dedicated password-hashing algorithm.

Recommended choices include:

* Argon2id.
* scrypt.
* bcrypt.
* PBKDF2 with suitable parameters.

Argon2id is a strong general-purpose choice for new password-storage systems.

Example using a password-hashing library:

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

Use maintained libraries and parameters appropriate for the deployment environment.

### 🖆 Multi-Factor Authentication

Multi-factor authentication (MFA) requires multiple independent authentication factors.

Common factors:

* Something you know: Password or PIN.
* Something you have: Hardware security key or authenticator device.
* Something you are: Biometric characteristic.

MFA reduces the risk associated with compromised passwords.

Phishing-resistant authentication methods, such as appropriately configured passkeys and security keys, provide stronger protection against credential phishing.

### 🖆 Brute-Force Protection

Brute-force attacks attempt many authentication combinations.

Defenses include:

* Rate limiting.
* Progressive delays.
* Account-level risk detection.
* MFA.
* Credential-stuffing detection.
* Suspicious-login monitoring.
* Secure recovery mechanisms.

Avoid permanent account lockouts that attackers can abuse to deny service to legitimate users.

### 🖆 Session Management

A session represents an authenticated interaction between a client and an application.

Important controls:

* Generate unpredictable session identifiers.
* Rotate session IDs after authentication and privilege changes.
* Set idle and absolute expiration.
* Invalidate sessions on logout.
* Support session revocation.
* Protect session cookies.

Example cookie configuration:

```typescript
res.cookie("session", sessionToken, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  maxAge: 60 * 60 * 1000,
  path: "/",
});
```

The application must also configure the session store and server-side expiration appropriately.

### 🖆 JWT Security

JSON Web Tokens (JWTs) are commonly used to carry signed claims between systems.

Important practices:

* Verify signatures.
* Allowlist accepted algorithms.
* Validate issuer and audience.
* Check expiration.
* Validate token purpose and context.
* Keep access tokens short-lived where appropriate.
* Protect signing keys.
* Implement revocation or rotation strategies when required.

A JWT is not encrypted by default. Its payload can generally be decoded by anyone possessing the token.

Do not place passwords, private keys, or unnecessary sensitive information inside ordinary signed JWT payloads.

# 🗁 Authorization Models

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions through roles.

Example:

```typescript
type Role = "user" | "editor" | "admin";

const permissions: Record<Role, string[]> = {
  user: [
    "profile:read",
    "profile:update",
  ],
  editor: [
    "profile:read",
    "profile:update",
    "article:create",
    "article:update",
  ],
  admin: [
    "profile:read",
    "profile:update",
    "article:create",
    "article:update",
    "user:manage",
  ],
};

function hasPermission(
  role: Role,
  permission: string,
): boolean {
  return permissions[role].includes(permission);
}
```

Roles simplify permission management when users have relatively predictable responsibility groups.

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates attributes of:

* The subject.
* The resource.
* The action.
* The environment.

Example:

A manager may approve a purchase request only when:

* The manager belongs to the same department.
* The purchase amount is within the manager's approval limit.
* The request is in a pending state.

ABAC is useful when permissions depend on contextual rules rather than fixed roles alone.

### 🖆 Object-Level Authorization

Every operation involving a protected resource should verify that the current identity is permitted to access that particular object.

This is particularly important for APIs that accept resource IDs.

A user changing `/orders/100` to `/orders/101` should not gain access to another user's order.

# 🗁 Cryptography and Secure Communication

### 🖆 Encryption

Encryption transforms readable information into ciphertext using a cryptographic algorithm and key.

Two broad categories are:

**Symmetric encryption**

The same secret key is used for encryption and decryption.

Examples:

* AES-GCM.
* ChaCha20-Poly1305.

**Asymmetric cryptography**

Uses mathematically related public and private keys.

Examples:

* RSA.
* Elliptic-curve cryptography.

Asymmetric cryptography is commonly used for key exchange, digital signatures, and identity verification.

### 🖆 Hashing

Hashing transforms input into a fixed-size digest.

Common uses include:

* Data integrity verification.
* Digital signatures.
* Password verification when using a dedicated password-hashing algorithm.
* Content identification.

A cryptographic hash function should have properties such as preimage resistance and collision resistance.

Examples:

* SHA-256.
* SHA-3.
* BLAKE2.

A fast general-purpose hash such as SHA-256 is not suitable by itself for password storage.

### 🖆 Digital Signatures

Digital signatures provide a way to verify authenticity and integrity.

A private key creates a signature, and the corresponding public key verifies it.

Common uses:

* Signed software packages.
* JWT signatures.
* Document signing.
* Secure update verification.

### 🖆 TLS and HTTPS

Transport Layer Security (TLS) protects communication between network endpoints.

HTTPS uses HTTP over TLS.

TLS provides:

* Encryption.
* Integrity protection.
* Server authentication through certificates.
* Optional client authentication.

Production applications should use modern TLS configurations and maintain valid certificate chains.

### 🖆 Data at Rest and in Transit

Sensitive information may need protection in two states.

**Data at rest**

Information stored in databases, files, backups, or object storage.

Controls include:

* Disk encryption.
* Database encryption.
* Application-level encryption where justified.
* Key management.
* Access restrictions.

**Data in transit**

Information moving between clients, services, and infrastructure.

Controls include:

* HTTPS.
* TLS for service-to-service communication.
* Secure database connections.
* Certificate validation.
* Appropriate network segmentation.

Encryption does not replace authorization or application-level security controls.

# 🗁 Secrets Management

### 🖆 What Are Secrets?

Secrets are sensitive values used to authenticate or authorize access to systems.

Examples:

* Database passwords.
* API keys.
* OAuth client secrets.
* Private keys.
* Signing keys.
* Cloud credentials.
* Encryption keys.

### 🖆 Never Hardcode Secrets

Avoid embedding secrets directly in source code.

Unsafe:

```typescript
const databasePassword = "my-production-password";
```

Use environment variables or a dedicated secrets-management service.

```typescript
const databasePassword =
  process.env.DATABASE_PASSWORD;

if (!databasePassword) {
  throw new Error("Database password is missing");
}
```

Environment variables improve configuration management, but they are not automatically a complete secrets-management solution.

### 🖆 Secrets Management Services

Dedicated secrets managers can provide:

* Centralized secret storage.
* Access policies.
* Secret versioning.
* Audit logs.
* Rotation.
* Temporary credentials.
* Integration with deployment platforms.

Examples include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.

### 🖆 Secret Rotation

Secret rotation replaces credentials periodically or when compromise is suspected.

A safe rotation procedure should account for:

1. Creating the replacement credential.
2. Updating dependent applications.
3. Verifying successful authentication.
4. Revoking the previous credential.
5. Monitoring for unexpected authentication failures.

# 🗁 API Security

### 🖆 Secure API Design

APIs should enforce security controls at every entry point.

Important practices:

* Authenticate protected requests.
* Authorize each operation.
* Validate request schemas.
* Limit request sizes.
* Apply rate limits.
* Enforce timeouts.
* Use HTTPS.
* Avoid exposing internal errors.
* Log security-relevant events.
* Restrict cross-origin access appropriately.

### 🖆 Rate Limiting

Rate limiting restricts the number of requests a client can make within a defined interval.

Example:

```typescript
import rateLimit from "express-rate-limit";

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/auth/login", loginLimiter);
```

For multi-instance deployments, use a shared rate-limit store where consistent enforcement is required.

Rate limits should account for legitimate client behavior and avoid relying only on easily spoofed identifiers.

### 🖆 CORS

Cross-Origin Resource Sharing (CORS) controls which browser origins may access resources through cross-origin requests.

Example:

```typescript
import cors from "cors";

app.use(
  cors({
    origin: ["https://app.example.com"],
    methods: ["GET", "POST", "PUT", "DELETE"],
    credentials: true,
  }),
);
```

Avoid combining credentialed requests with an unrestricted origin policy.

CORS is a browser access-control mechanism, not a replacement for authentication or authorization.

### 🖆 Security Headers

Security headers help browsers apply protective behavior.

Common headers include:

* Content-Security-Policy.
* Strict-Transport-Security.
* X-Content-Type-Options.
* Referrer-Policy.
* Permissions-Policy.
* Frame-ancestors through Content-Security-Policy.

Example using Helmet:

```typescript
import helmet from "helmet";

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        objectSrc: ["'none'"],
        frameAncestors: ["'none'"],
      },
    },
  }),
);
```

A Content Security Policy must be designed around actual application resources. An overly restrictive policy can break legitimate functionality, while an overly permissive policy provides limited protection.

# 🗁 Database Security

### 🖆 Database Access Control

Database access should follow least privilege.

Examples:

* Separate application and administrative accounts.
* Use read-only credentials for reporting.
* Restrict network access.
* Limit schema permissions.
* Prevent application accounts from modifying database roles.
* Rotate database credentials.

### 🖆 SQL Injection Prevention

Use parameterized queries rather than concatenating untrusted input into SQL.

Example:

```typescript
const result = await database.query(
  "SELECT id, name FROM users WHERE id = $1",
  [userId],
);
```

Dynamic SQL identifiers such as table names and column names generally cannot be passed as ordinary query parameters. Use strict allowlists when dynamic identifiers are necessary.

### 🖆 Data Masking

Data masking replaces or obscures sensitive information for use cases such as testing, analytics, and demonstrations.

Example:

```text
Original email: customer@example.com
Masked email:   c******r@example.com
```

Masking should be designed so that the transformed data does not unnecessarily expose the original information.

### 🖆 Sensitive Data Retention

Store sensitive information only when there is a legitimate requirement.

Define:

* Data classification.
* Retention periods.
* Deletion procedures.
* Access restrictions.
* Backup retention.
* Legal and regulatory requirements.

Data minimization reduces both privacy exposure and security impact.

# 🗁 Dependency and Supply Chain Security

### 🖆 Third-Party Dependency Risks

External libraries and packages introduce dependencies on code maintained outside your organization.

Potential risks include:

* Known vulnerabilities.
* Malicious packages.
* Compromised maintainers.
* Dependency confusion.
* Typosquatting.
* Unmaintained software.
* Malicious installation scripts.

### 🖆 Dependency Management

Recommended practices:

* Use maintained packages.
* Remove unused dependencies.
* Pin or constrain versions appropriately.
* Commit lockfiles.
* Review package provenance.
* Monitor security advisories.
* Update vulnerable dependencies.
* Evaluate transitive dependencies.

### 🖆 Software Composition Analysis

Software Composition Analysis (SCA) identifies third-party components and checks them for known security issues and license concerns.

Tools include:

* npm audit.
* Dependabot.
* Snyk.
* OWASP Dependency-Check.
* Trivy.

Example:

```bash
npm audit
```

To inspect dependency updates:

```bash
npm outdated
```

A vulnerability report requires triage. Consider exploitability, exposure, affected versions, available patches, and compensating controls.

### 🖆 Software Bill of Materials

A Software Bill of Materials (SBOM) is an inventory of software components included in a product.

It helps organizations:

* Identify vulnerable dependencies.
* Understand component provenance.
* Respond to security advisories.
* Support software supply-chain transparency.

Common SBOM formats include:

* SPDX.
* CycloneDX.

# 🗁 Secure Development Lifecycle

### 🖆 Security Throughout Development

Security should be integrated into every stage of software development.

```mermaid
flowchart TD
    A[Requirements] --> B[Threat Modeling]
    B --> C[Secure Architecture]
    C --> D[Secure Implementation]
    D --> E[Security Testing]
    E --> F[Security Review]
    F --> G[Secure Deployment]
    G --> H[Monitoring and Response]
    H --> B
```

### 🖆 Security Requirements

Define security requirements before implementation.

Examples:

* All protected endpoints require authentication.
* Users can access only authorized resources.
* Sensitive information is encrypted in transit.
* Passwords use a dedicated password-hashing algorithm.
* Administrative actions are audited.
* Authentication endpoints enforce abuse protection.

### 🖆 Secure Code Review

Review code for:

* Missing authorization checks.
* Unsafe query construction.
* Hardcoded secrets.
* Insecure cryptographic usage.
* Improper error handling.
* Sensitive information in logs.
* Unsafe deserialization.
* Untrusted file handling.
* Insecure defaults.

### 🖆 Security Testing

Security testing identifies vulnerabilities through automated and manual techniques.

Important categories:

| Testing Type | Purpose |
|---|---|
| SAST | Analyze source code for potential vulnerabilities |
| DAST | Test running applications from an external perspective |
| SCA | Identify vulnerable third-party dependencies |
| IAST | Analyze application behavior during execution |
| Penetration Testing | Simulate attacks to identify exploitable weaknesses |
| Fuzz Testing | Supply varied or malformed inputs to discover unexpected behavior |

### 🖆 Static Application Security Testing

SAST examines source code or compiled artifacts without requiring the application to be attacked as a running system.

It can identify:

* Unsafe function usage.
* Potential injection vulnerabilities.
* Hardcoded credentials.
* Dangerous data flows.
* Weak cryptographic patterns.

### 🖆 Dynamic Application Security Testing

DAST evaluates a running application by sending requests and examining responses.

It can discover:

* Missing security headers.
* Authentication weaknesses.
* Injection vulnerabilities.
* Misconfigured endpoints.
* Information disclosure.

DAST should be performed in an authorized test environment.

### 🖆 Fuzz Testing

Fuzz testing supplies many unexpected, malformed, or boundary-value inputs to identify crashes, logic errors, and security weaknesses.

Useful targets include:

* Parsers.
* File upload handlers.
* API endpoints.
* Serialization code.
* Input-validation logic.

# 🗁 Production Security

### 🖆 Secure Configuration

Production systems should use restrictive configurations.

Checklist:

* Disable debug mode.
* Disable development endpoints.
* Remove default credentials.
* Restrict administrative interfaces.
* Configure secure cookies.
* Enforce HTTPS.
* Restrict network access.
* Apply security headers.
* Protect secrets.
* Limit service permissions.

### 🖆 Container Security

Container security includes:

* Using trusted base images.
* Scanning container images.
* Running as a non-root user where possible.
* Removing unnecessary packages.
* Restricting Linux capabilities.
* Avoiding privileged containers.
* Using read-only filesystems where practical.
* Keeping images updated.

Example Dockerfile:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

Production image construction should also account for build-stage separation, dependency provenance, vulnerability scanning, and reproducible builds.

### 🖆 Infrastructure Security

Important controls include:

* Network segmentation.
* Firewall policies.
* Identity and access management.
* Secure remote administration.
* Centralized logging.
* Patch management.
* Infrastructure configuration scanning.
* Backup protection.
* Access monitoring.

### 🖆 Security Patching

Security patches correct known vulnerabilities.

A patch-management process should include:

1. Identify affected components.
2. Evaluate severity and exposure.
3. Prioritize remediation.
4. Test the update.
5. Deploy through a controlled process.
6. Verify the installed version.
7. Monitor for regressions.

# 🗁 Security Monitoring and Incident Response

### 🖆 Security Logging

Security logs should capture events relevant to detection and investigation.

Examples:

* Failed login attempts.
* Successful privileged logins.
* Permission changes.
* Password resets.
* Token issuance and revocation.
* Administrative actions.
* Unusual access patterns.
* Security policy violations.

Logs should include enough context for investigation without exposing passwords, session tokens, private keys, or unnecessary sensitive information.

### 🖆 Security Monitoring

Monitor for:

* Repeated authentication failures.
* Unusual login locations or patterns.
* Unexpected privilege escalation.
* Abnormal API request volume.
* Suspicious file uploads.
* Unusual data exports.
* Unexpected network connections.
* Changes to security configurations.

### 🖆 Incident Response

A security incident-response process should include:

```mermaid
flowchart TD
    A[Detect Security Event] --> B[Analyze and Classify]
    B --> C[Contain Threat]
    C --> D[Preserve Evidence]
    D --> E[Eradicate Cause]
    E --> F[Recover Systems]
    F --> G[Validate Security]
    G --> H[Post-Incident Review]
```

Important activities:

* Detect and classify the incident.
* Limit ongoing exposure.
* Preserve relevant evidence.
* Identify affected systems and accounts.
* Rotate compromised credentials.
* Remove malicious access.
* Restore trusted systems.
* Verify security controls.
* Document lessons learned.

Incident procedures should define responsibilities, communication channels, escalation paths, and applicable reporting requirements.

# 🗁 Practical Security Architecture

### 🖆 Example: Secure Web Application

A secure web application can use multiple security layers.

```mermaid
flowchart TD
    User[User Browser] --> HTTPS[HTTPS and TLS]
    HTTPS --> WAF[Web Application Firewall]
    WAF --> Gateway[API Gateway]
    Gateway --> RateLimit[Rate Limiting]
    RateLimit --> Auth[Authentication]
    Auth --> Authorization[Authorization]
    Authorization --> Validation[Input Validation]
    Validation --> API[Application Services]
    API --> DB[(Database)]
    API --> Cache[(Cache)]
    API --> Secrets[Secrets Manager]
    API --> Audit[Security Audit Logs]
    Audit --> SIEM[Security Monitoring]
```

Each component has a specific responsibility:

* TLS protects communication.
* WAF helps filter malicious traffic.
* API gateway manages entry-point policies.
* Rate limiting controls excessive requests.
* Authentication verifies identities.
* Authorization enforces permissions.
* Validation checks untrusted input.
* Database controls protect stored information.
* Secrets management protects credentials.
* Audit logs support investigation.

No single layer guarantees security. Controls must work together and be continuously evaluated.

# 🗁 Practical Security Checklist

### 🖆 Application Security

* [ ] Validate all untrusted input.
* [ ] Use parameterized database queries.
* [ ] Enforce authorization on protected operations.
* [ ] Prevent cross-site scripting.
* [ ] Apply appropriate CSRF defenses.
* [ ] Restrict file uploads.
* [ ] Protect against SSRF and path traversal.
* [ ] Use secure error handling.
* [ ] Avoid exposing sensitive information.

### 🖆 Authentication and Authorization

* [ ] Use secure password hashing.
* [ ] Support MFA where appropriate.
* [ ] Apply login abuse protection.
* [ ] Configure secure session management.
* [ ] Validate JWT claims and signatures.
* [ ] Apply least privilege.
* [ ] Enforce object-level authorization.
* [ ] Audit privileged operations.

### 🖆 Data and Cryptography

* [ ] Use HTTPS.
* [ ] Protect sensitive data at rest.
* [ ] Use appropriate cryptographic algorithms.
* [ ] Manage encryption keys securely.
* [ ] Avoid storing unnecessary sensitive information.
* [ ] Define retention and deletion policies.
* [ ] Protect backups.
* [ ] Restrict database access.

### 🖆 Infrastructure and Dependencies

* [ ] Remove unused services.
* [ ] Apply secure infrastructure configurations.
* [ ] Scan dependencies.
* [ ] Review package provenance.
* [ ] Generate and maintain SBOMs where appropriate.
* [ ] Scan container images.
* [ ] Restrict network access.
* [ ] Protect production credentials.
* [ ] Apply security patches.

### 🖆 Security Operations

* [ ] Enable security logging.
* [ ] Monitor suspicious behavior.
* [ ] Configure actionable alerts.
* [ ] Maintain incident-response procedures.
* [ ] Test security recovery processes.
* [ ] Conduct security reviews.
* [ ] Perform authorized penetration testing.
* [ ] Track and remediate identified vulnerabilities.

# 🗁 Practical Exercises

### 🖆 Exercise: Secure an Authentication API

Build an authentication API with:

* User registration.
* Password hashing.
* Login.
* Session management.
* Logout.
* Password reset.
* Rate limiting.
* MFA support.

Test:

* Weak passwords.
* Invalid credentials.
* Repeated login attempts.
* Session expiration.
* Session fixation.
* Password-reset token reuse.

### 🖆 Exercise: Prevent SQL Injection

Create a database-backed search endpoint.

First, identify unsafe query construction.

Then implement parameterized queries and test input containing SQL metacharacters.

Verify that input is treated as data rather than executable SQL.

### 🖆 Exercise: Implement Authorization

Build an API with user and administrator roles.

Test whether:

* Users can access their own records.
* Users cannot access another user's records.
* Administrators can access authorized administrative operations.
* Unauthorized requests are rejected.
* Permission changes are logged.

### 🖆 Exercise: Perform Threat Modeling

Choose an e-commerce application.

Identify:

* Important assets.
* User roles.
* Trust boundaries.
* External dependencies.
* Authentication entry points.
* Payment flows.
* Potential STRIDE threats.
* Security controls.

Create a threat register with risk ratings and mitigation owners.

### 🖆 Exercise: Build a Security Pipeline

Create a CI pipeline that performs:

* Dependency vulnerability scanning.
* Static application security testing.
* Secret detection.
* Container image scanning.
* Unit and integration testing.
* Build artifact verification.

Define which findings should block a release and which require tracked remediation.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the CIA triad?
2. What is the difference between authentication and authorization?
3. What does least privilege mean?
4. How does defense in depth improve security?
5. What is threat modeling?
6. What does STRIDE represent?
7. What is broken access control?
8. Why are parameterized queries important?
9. What are the main categories of XSS?
10. How does CSRF differ from XSS?
11. What is SSRF?
12. Why should passwords be hashed instead of encrypted for ordinary authentication storage?
13. What is the difference between symmetric and asymmetric cryptography?
14. Why is a JWT not necessarily confidential?
15. What is the purpose of a secrets manager?
16. What is the difference between SAST and DAST?
17. Why are dependency lockfiles important?
18. What is an SBOM?
19. Why should applications use secure defaults?
20. What are the major stages of incident response?

### 🖆 Answer Guide

1. Confidentiality, Integrity, and Availability.
2. Authentication verifies identity; authorization determines permitted actions.
3. Granting only the permissions necessary for a task.
4. Multiple independent controls reduce the impact of individual control failures.
5. A structured process for identifying threats and selecting mitigations.
6. Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.
7. A vulnerability that allows unauthorized resource access or actions.
8. They separate query data from executable SQL syntax.
9. Stored, reflected, and DOM-based XSS.
10. XSS executes unwanted script in a browser; CSRF causes a browser to submit an unwanted authenticated request.
11. A vulnerability that causes a server to make unintended requests.
12. Password hashing is designed to make recovering the original password computationally difficult; encryption is reversible with the appropriate key.
13. Symmetric cryptography uses a shared secret key; asymmetric cryptography uses related public and private keys.
14. A signed JWT is generally readable by anyone who possesses it unless an encryption mechanism is also used.
15. Securely storing, controlling, auditing, and rotating sensitive credentials.
16. SAST analyzes source code or artifacts; DAST tests a running application.
17. They make dependency resolution more reproducible and help control installed versions.
18. An inventory of software components included in a product.
19. Secure defaults reduce the chance of accidental exposure and insecure configuration.
20. Detection, analysis, containment, evidence preservation, eradication, recovery, validation, and review.

# 🗁 Key Takeaways

* Security is a continuous engineering responsibility throughout the software lifecycle.
* The CIA triad establishes confidentiality, integrity, and availability as core security objectives.
* Authentication verifies identity, while authorization controls access.
* Least privilege, defense in depth, and secure defaults reduce security exposure.
* Threat modeling helps identify security risks before implementation.
* Input validation, parameterized queries, and context-aware output encoding prevent common application vulnerabilities.
* Passwords require dedicated password-hashing algorithms.
* Sessions, tokens, secrets, and cryptographic keys need deliberate lifecycle management.
* APIs and databases must enforce access controls independently of frontend behavior.
* Dependency security and software supply-chain integrity are essential parts of modern application security.
* Automated security testing should be integrated into CI/CD pipelines.
* Security monitoring and incident response help detect, contain, and recover from attacks.

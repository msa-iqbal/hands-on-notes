# Security Best Practices

Security best practices are established techniques, policies, and procedures that help protect applications, systems, networks, infrastructure, and information from security threats.

They provide practical guidance for reducing vulnerabilities, preventing unauthorized access, protecting sensitive data, detecting suspicious activities, and maintaining secure operations.

Security should be treated as an ongoing engineering and operational responsibility rather than a one-time implementation task.

# 🗁 Objectives of Security Best Practices

Security best practices help organizations:

* Protect confidentiality, integrity, and availability.
* Reduce the attack surface.
* Prevent unauthorized access.
* Protect sensitive information.
* Reduce software vulnerabilities.
* Improve incident detection and response.
* Maintain system reliability.
* Protect infrastructure and endpoints.
* Reduce operational and business risks.
* Establish consistent security standards.

# 🗁 Identity and Access Management

Identity and access management determines who can access resources and what actions they can perform.

### 🖆 Use Strong Authentication

Implement secure authentication mechanisms.

Best practices:

* Require strong authentication for sensitive accounts.
* Enable multi-factor authentication.
* Use secure password storage.
* Implement account lockout or throttling strategies carefully.
* Protect password reset workflows.
* Avoid storing plaintext passwords.
* Monitor suspicious authentication attempts.

For password storage, use dedicated password-hashing algorithms such as Argon2id, scrypt, or appropriately configured bcrypt.

### 🖆 Apply Least Privilege

Grant users and services only the permissions necessary for their responsibilities.

Best practices:

* Avoid shared administrator accounts.
* Separate administrative and ordinary user accounts.
* Restrict database permissions.
* Review access permissions periodically.
* Remove access when employees leave.
* Avoid granting wildcard permissions without justification.
* Use dedicated service accounts.

### 🖆 Implement Role-Based Access Control

Use roles to organize permissions.

Example:

| Role | Permissions |
|---|---|
| Guest | Read public information |
| Customer | Manage own account and orders |
| Support | View permitted customer support information |
| Manager | Access approved management functions |
| Administrator | Manage administrative resources |

Always enforce authorization on the server side.

# 🗁 Password Security

Passwords remain an important authentication factor and should be handled securely.

Best practices:

* Encourage long, unique passwords.
* Avoid predictable password requirements.
* Support password managers.
* Check passwords against known compromised-password lists where appropriate.
* Use secure password hashing.
* Apply rate limiting to authentication endpoints.
* Protect password reset tokens.
* Never log passwords.
* Never transmit passwords over unencrypted connections.

Example using Argon2id in Node.js:

```typescript
import argon2 from "argon2";

async function hashPassword(
  password: string,
): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 19456,
    timeCost: 2,
    parallelism: 1,
  });
}

async function verifyPassword(
  hash: string,
  password: string,
): Promise<boolean> {
  return argon2.verify(hash, password);
}
```

These are example Argon2id parameters, not universal settings. Benchmark and configure them according to the application's performance requirements and current security guidance.

# 🗁 Application Security

Application security protects software against vulnerabilities that could compromise data or system operations.

### 🖆 Validate All Untrusted Input

Treat input from users, external APIs, files, headers, and other systems as untrusted.

Best practices:

* Validate input on the server.
* Use allowlists where practical.
* Enforce data types and length limits.
* Validate file uploads.
* Reject unexpected input structures.
* Use schema validation libraries.
* Avoid trusting client-side validation.

Example using Zod:

```typescript
import { z } from "zod";

const userSchema = z.object({
  name: z.string().trim().min(2).max(100),
  email: z.string().email().max(254),
  age: z.number().int().min(18).max(120),
});

const result = userSchema.safeParse({
  name: "Alex Morgan",
  email: "alex@example.com",
  age: 28,
});

if (!result.success) {
  console.error(result.error.issues);
} else {
  console.log(result.data);
}
```

### 🖆 Prevent SQL Injection

Use parameterized queries instead of constructing SQL statements through string concatenation.

Unsafe:

```typescript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

Safer:

```typescript
const result = await db.query(
  "SELECT id, email FROM users WHERE email = $1",
  [email],
);
```

Parameterized queries separate SQL instructions from user-supplied values.

### 🖆 Prevent Cross-Site Scripting

Best practices:

* Apply context-aware output encoding.
* Avoid unsafe HTML insertion.
* Sanitize HTML when rich HTML content is required.
* Configure Content Security Policy.
* Use framework-provided escaping correctly.
* Avoid treating untrusted content as executable code.

### 🖆 Prevent Cross-Site Request Forgery

For cookie-based authentication:

* Use appropriate CSRF protection.
* Configure `SameSite` cookie attributes.
* Validate request origins where appropriate.
* Require CSRF tokens for protected state-changing requests.
* Avoid using GET requests for state-changing operations.

### 🖆 Protect File Uploads

Best practices:

* Restrict allowed file types.
* Validate actual file content rather than trusting extensions.
* Set file size limits.
* Generate server-side filenames.
* Store uploads outside publicly executable directories.
* Prevent path traversal.
* Scan uploaded files when appropriate.
* Restrict access to uploaded content.

# 🗁 API Security

APIs expose application functionality and must enforce security independently of the client application.

Best practices:

* Require authentication for protected endpoints.
* Enforce object-level and function-level authorization.
* Validate request parameters and bodies.
* Apply rate limiting.
* Use HTTPS.
* Restrict HTTP methods.
* Set request size limits.
* Protect API credentials.
* Avoid exposing sensitive internal errors.
* Monitor unusual request patterns.
* Maintain API versioning and deprecation policies.

Example Express configuration:

```typescript
import express from "express";
import helmet from "helmet";
import rateLimit from "express-rate-limit";

const app = express();

app.disable("x-powered-by");

app.use(helmet());

app.use(express.json({
  limit: "100kb",
}));

const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", apiLimiter);
```

Rate limits should be appropriate for the endpoint, user identity, infrastructure, and expected traffic. Sensitive authentication endpoints may need separate limits.

# 🗁 Data Protection

Data protection focuses on preventing unauthorized disclosure, modification, destruction, or loss of information.

### 🖆 Classify Data

Identify the sensitivity of information before selecting protection mechanisms.

Example:

| Classification | Examples | Protection |
|---|---|---|
| Public | Published documentation | Integrity and availability controls |
| Internal | Internal procedures | Restricted organizational access |
| Confidential | Employee information | Access control and encryption |
| Restricted | Passwords, private keys, financial secrets | Strict access control, secure storage, monitoring |

### 🖆 Encrypt Sensitive Data

Use appropriate cryptographic mechanisms.

Best practices:

* Use TLS for data in transit.
* Use strong encryption for sensitive data at rest.
* Protect encryption keys separately from encrypted data.
* Rotate keys according to a defined policy.
* Restrict access to cryptographic operations.
* Use authenticated encryption where appropriate.
* Avoid implementing custom cryptographic algorithms.

### 🖆 Minimize Data Collection

Collect only information necessary for the application's purpose.

Best practices:

* Avoid collecting unnecessary personal information.
* Define retention periods.
* Delete information when it is no longer required.
* Restrict access to sensitive records.
* Mask sensitive information in application interfaces and logs.
* Protect exported data.

# 🗁 Session Management

Sessions maintain authenticated user state across multiple requests.

Best practices:

* Generate unpredictable session identifiers.
* Use secure session storage.
* Set `HttpOnly` cookies.
* Set `Secure` cookies when using HTTPS.
* Configure appropriate `SameSite` attributes.
* Regenerate session identifiers after authentication and privilege changes.
* Implement idle and absolute session expiration.
* Invalidate sessions during logout.
* Protect against session fixation.
* Avoid placing session identifiers in URLs.

Example cookie configuration:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  path: "/",
  maxAge: 30 * 60 * 1000,
});
```

The session identifier must be generated securely and validated against server-side session state. Cookie configuration alone does not implement complete session security.

# 🗁 Cryptography Best Practices

Cryptography protects information and supports secure communication, authentication, and integrity verification.

Best practices:

* Use established cryptographic libraries.
* Prefer authenticated encryption such as AES-GCM or ChaCha20-Poly1305.
* Use cryptographically secure random number generators.
* Use secure password-hashing algorithms for passwords.
* Use HMAC or digital signatures when authenticated integrity is required.
* Protect private keys and encryption keys.
* Avoid obsolete algorithms and protocol configurations.
* Establish key rotation and revocation procedures.

Never confuse these mechanisms:

| Mechanism | Primary Purpose |
|---|---|
| Encryption | Confidentiality |
| Cryptographic hash | Integrity verification when compared against a trusted reference |
| HMAC | Integrity and authenticity using a shared secret |
| Digital signature | Integrity and signer authentication using asymmetric cryptography |
| Password hashing | Secure password verification |

A plain hash does not independently prove who created the data. Use an authenticated mechanism when authenticity is required.

# 🗁 Network Security

Network security protects communication infrastructure and limits unauthorized access.

Best practices:

* Use firewalls.
* Segment networks.
* Restrict administrative interfaces.
* Use secure remote access.
* Disable unnecessary services and ports.
* Protect wireless networks.
* Monitor network traffic.
* Use secure DNS configurations.
* Encrypt sensitive network communication.
* Review firewall rules periodically.

Example network segmentation:

```mermaid id="x9r4za"
flowchart TD
    A["Internet"] --> B["Perimeter Firewall"]
    B --> C["DMZ"]
    B --> D["Internal Firewall"]
    D --> E["Application Network"]
    D --> F["Database Network"]
    D --> G["Management Network"]

    C --> H["Public Reverse Proxy"]
    E --> I["Application Servers"]
    F --> J["Database Servers"]
    G --> K["Administrative Systems"]
```

A segmented architecture should explicitly define permitted communication paths between network zones.

# 🗁 Operating System and Server Security

Operating systems and servers should be securely configured and maintained.

Best practices:

* Install security updates promptly.
* Remove unnecessary software.
* Disable unused services.
* Restrict administrative privileges.
* Configure host firewalls.
* Enforce secure SSH access.
* Monitor system logs.
* Protect sensitive configuration files.
* Use endpoint security tools.
* Perform regular vulnerability assessments.

For Linux systems, review:

* User accounts and groups.
* File permissions.
* SSH configuration.
* Running services.
* Open network ports.
* Package versions.
* Scheduled jobs.
* System audit logs.

# 🗁 Dependency and Supply Chain Security

Modern applications rely on external libraries, frameworks, packages, and services.

A vulnerable dependency can introduce security weaknesses into an otherwise well-designed application.

Best practices:

* Maintain an inventory of dependencies.
* Use trusted package registries.
* Review package maintainers and provenance.
* Pin or constrain dependency versions appropriately.
* Monitor security advisories.
* Scan dependencies for known vulnerabilities.
* Remove unused packages.
* Review lockfile changes.
* Generate and maintain a Software Bill of Materials when appropriate.
* Protect build pipelines and deployment credentials.

Useful tools include:

* npm audit.
* Dependabot.
* OSV-Scanner.
* Snyk.
* OWASP Dependency-Check.

Example:

```bash
npm audit
```

Review the reported vulnerabilities and determine whether they affect the application. Do not blindly apply automated fixes without checking compatibility and potential breaking changes.

# 🗁 Secrets Management

Secrets include passwords, API keys, access tokens, certificates, and private keys.

Best practices:

* Never commit secrets to source control.
* Use environment-specific configuration.
* Prefer dedicated secrets-management systems.
* Restrict secret access.
* Rotate compromised credentials immediately.
* Avoid exposing secrets in logs.
* Scan repositories for accidentally committed secrets.
* Use separate credentials for development, testing, and production.
* Avoid embedding secrets in container images.

Example:

```typescript
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error(
    "DATABASE_URL is not configured",
  );
}
```

Environment variables provide configuration separation, but they are not automatically a complete secrets-management solution. Production secrets require appropriate access controls, storage protection, and rotation.

# 🗁 Logging and Monitoring

Logging and monitoring help detect security incidents and investigate system behavior.

Best practices:

* Record authentication events.
* Record authorization failures.
* Log sensitive administrative actions.
* Monitor unusual activity.
* Centralize security logs.
* Protect logs against unauthorized modification.
* Synchronize system clocks.
* Define log retention policies.
* Restrict access to log data.
* Avoid recording passwords, access tokens, and unnecessary personal information.

Example structured security event:

```typescript
logger.warn({
  event: "authorization_failure",
  userId: authenticatedUser.id,
  resource: "admin_reports",
  timestamp: new Date().toISOString(),
});
```

Use a structured logging library and ensure that logged fields are validated and sensitive values are excluded.

# 🗁 Backup and Recovery

Backups protect against accidental deletion, hardware failure, ransomware, and other disruptions.

Best practices:

* Schedule automated backups.
* Encrypt sensitive backups.
* Restrict backup access.
* Maintain separate backup copies.
* Use immutable or offline backups where appropriate.
* Define retention policies.
* Test restoration procedures.
* Monitor backup failures.
* Document recovery responsibilities.

A useful backup strategy follows the 3-2-1 principle:

* Maintain at least three copies of important data.
* Store copies on at least two different types of storage.
* Keep at least one copy off-site.

The principle is a starting point, not a complete disaster recovery strategy. Define recovery time objectives (RTO) and recovery point objectives (RPO), then test whether the backup architecture meets them.

# 🗁 Security in the Software Development Lifecycle

Security should be integrated into every development stage.

```mermaid id="d8w2kf"
flowchart TD
    A["Planning"] --> B["Security Requirements"]
    B --> C["Secure Architecture"]
    C --> D["Secure Development"]
    D --> E["Code Review"]
    E --> F["Security Testing"]
    F --> G["Secure Deployment"]
    G --> H["Monitoring"]
    H --> I["Maintenance"]
    I --> A
```

Recommended practices:

| Development Stage | Security Practice |
|---|---|
| Planning | Threat modeling |
| Requirements | Define security requirements |
| Design | Secure architecture review |
| Development | Secure coding standards |
| Code Review | Peer review and static analysis |
| Testing | SAST, DAST, and dependency scanning |
| Deployment | Secure configuration and secret management |
| Operations | Monitoring and incident response |
| Maintenance | Patching and vulnerability remediation |

# 🗁 Security Testing Best Practices

Security testing verifies whether implemented controls are effective.

Common testing approaches:

### 🖆 Static Application Security Testing

SAST analyzes source code or compiled artifacts to identify potential security weaknesses without executing the application.

Examples:

* Semgrep.
* SonarQube.
* CodeQL.

### 🖆 Dynamic Application Security Testing

DAST evaluates a running application by sending requests and analyzing responses.

Examples:

* OWASP ZAP.
* Burp Suite.

### 🖆 Software Composition Analysis

SCA identifies known vulnerabilities in third-party dependencies.

Examples:

* npm audit.
* OSV-Scanner.
* Dependabot.

### 🖆 Penetration Testing

Penetration testing evaluates the security of a system through controlled, authorized security assessments.

It can help identify exploitable weaknesses and validate defensive controls.

### 🖆 Security Configuration Review

Review infrastructure and application configurations for insecure settings.

Examples:

* Publicly accessible storage.
* Excessive IAM permissions.
* Unnecessary open ports.
* Insecure TLS configurations.
* Missing security headers.

# 🗁 Incident Response Best Practices

Security incidents require a structured response process.

A common incident response lifecycle includes:

```mermaid id="a2p7vn"
flowchart TD
    A["Preparation"] --> B["Detection and Analysis"]
    B --> C["Containment"]
    C --> D["Eradication"]
    D --> E["Recovery"]
    E --> F["Post-Incident Review"]
    F --> A
```

Best practices:

* Maintain an incident response plan.
* Assign incident response responsibilities.
* Define escalation procedures.
* Preserve relevant evidence.
* Contain affected systems.
* Remove the root cause.
* Restore services safely.
* Document lessons learned.
* Improve controls based on findings.

# 🗁 Security Governance and Compliance

Security governance establishes organizational responsibility for protecting systems and information.

Best practices:

* Maintain documented security policies.
* Assign security ownership.
* Perform periodic risk assessments.
* Review access permissions.
* Establish vendor security requirements.
* Maintain asset inventories.
* Define acceptable-use policies.
* Conduct employee awareness training.
* Track security exceptions.
* Review regulatory obligations.

Relevant frameworks and standards include:

* ISO/IEC 27001.
* NIST Cybersecurity Framework.
* CIS Critical Security Controls.
* SOC 2 Trust Services Criteria.
* PCI DSS for applicable payment-card environments.

Framework selection should reflect the organization's business model, regulatory obligations, and risk profile.

# 🗁 Security Best Practices Checklist

Use this checklist when reviewing an application or infrastructure environment.

### 🖆 Identity and Access

* [ ] MFA enabled for privileged accounts.
* [ ] Least privilege enforced.
* [ ] Passwords securely hashed.
* [ ] Authorization enforced server-side.
* [ ] Inactive accounts reviewed and removed.
* [ ] Administrative access monitored.

### 🖆 Application Security

* [ ] Input validation implemented.
* [ ] Output encoding applied appropriately.
* [ ] SQL queries use parameterization.
* [ ] CSRF protection implemented where required.
* [ ] File uploads validated and restricted.
* [ ] Security headers configured.
* [ ] Error responses avoid sensitive information.

### 🖆 Data Protection

* [ ] Sensitive data classified.
* [ ] TLS configured for sensitive communication.
* [ ] Sensitive data encrypted at rest where appropriate.
* [ ] Encryption keys protected.
* [ ] Data retention policies defined.
* [ ] Sensitive information excluded from logs.

### 🖆 Infrastructure

* [ ] Security patches installed.
* [ ] Unnecessary services disabled.
* [ ] Firewalls configured.
* [ ] Network segmentation implemented where appropriate.
* [ ] Server access restricted.
* [ ] Endpoint security enabled.

### 🖆 Monitoring and Recovery

* [ ] Security events logged.
* [ ] Logs centrally monitored.
* [ ] Alerts configured.
* [ ] Backups automated.
* [ ] Backup restoration tested.
* [ ] Incident response procedures documented.

### 🖆 Development and Supply Chain

* [ ] Dependencies reviewed.
* [ ] Source code scanned.
* [ ] Secrets scanning enabled.
* [ ] Code reviews performed.
* [ ] Security tests included in CI/CD.
* [ ] Production deployment permissions restricted.

# 🗁 Common Security Mistakes

Avoid these common mistakes:

* Assuming HTTPS makes an application completely secure.
* Storing passwords using ordinary hashes such as MD5 or SHA-1.
* Trusting frontend validation.
* Exposing API keys in browser code.
* Granting excessive administrator permissions.
* Using outdated dependencies.
* Ignoring security alerts.
* Logging authentication secrets.
* Keeping backups without testing restoration.
* Treating compliance certification as proof of complete security.
* Performing security testing only before initial release.
* Assuming internal networks are automatically trustworthy.

# 🗁 Practical Exercises

Perform a security review of a Node.js and Express application.

1. Review authentication and authorization.
2. Verify password hashing configuration.
3. Inspect session and cookie settings.
4. Test input validation.
5. Review SQL query construction.
6. Check security-related HTTP headers.
7. Review file upload handling.
8. Inspect dependency vulnerabilities.
9. Search for exposed secrets.
10. Review database permissions.
11. Inspect logging practices.
12. Verify backup and restoration procedures.
13. Test rate limiting.
14. Document discovered security weaknesses.
15. Create a remediation plan and prioritize findings by risk.

# 🗁 Key Takeaways

* Security best practices must be applied across applications, infrastructure, networks, and organizational processes.
* Authentication and authorization are separate security responsibilities.
* Least privilege reduces the impact of compromised accounts.
* Input validation, output encoding, and parameterized queries reduce common application vulnerabilities.
* Encryption and secure key management protect sensitive information.
* Dependencies and secrets require continuous management.
* Logging and monitoring support incident detection and investigation.
* Backups must be tested through actual restoration exercises.
* Security testing should be integrated into the software development lifecycle.
* Security is a continuous process of assessment, implementation, monitoring, and improvement.

# 🗁 Further Reading

* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
* [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
* [CIS Critical Security Controls](https://www.cisecurity.org/controls)
* [ISO/IEC 27001](https://www.iso.org/standard/27001)

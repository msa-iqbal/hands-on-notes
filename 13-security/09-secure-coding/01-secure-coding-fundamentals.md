# Secure Coding Fundamentals

Secure coding is the practice of designing, writing, testing, and maintaining software in ways that prevent security vulnerabilities and protect applications, systems, and user data.

It integrates security into every stage of the software development lifecycle rather than treating security as a final testing activity.

For web developers and software engineers, secure coding is essential because application vulnerabilities can expose sensitive information, compromise user accounts, enable unauthorized operations, and affect entire infrastructure environments.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What secure coding means.
* Why secure coding is important.
* Secure software development principles.
* Common application security vulnerabilities.
* Input validation and output encoding.
* Authentication and authorization security.
* Secure session and token handling.
* Error handling and logging.
* Dependency and configuration security.
* Secure API development.
* Security testing and code review.
* Secure coding practices in Node.js and TypeScript.

# 🗁 What Is Secure Coding?

Secure coding is the implementation of software development practices that reduce vulnerabilities and protect application resources against unauthorized access, misuse, and exploitation.

It focuses on preventing security weaknesses before they become exploitable.

Examples include:

* Validating user input.
* Encoding untrusted output.
* Using parameterized database queries.
* Enforcing authorization checks.
* Protecting authentication credentials.
* Managing secrets securely.
* Handling errors without exposing sensitive information.
* Using secure cryptographic algorithms.
* Keeping dependencies updated.
* Testing security requirements.

# 🗁 Why Secure Coding Matters

Applications process valuable information and provide access to important resources.

An insecure implementation can lead to:

| Security Problem | Potential Impact |
|---|---|
| SQL injection | Unauthorized database access |
| Cross-site scripting | Malicious script execution |
| Broken authentication | Account compromise |
| Broken authorization | Unauthorized operations |
| Sensitive data exposure | Privacy and financial damage |
| Insecure deserialization | Unexpected application behavior or code execution |
| Command injection | Unauthorized system commands |
| Path traversal | Access to restricted files |
| Weak cryptography | Compromised confidentiality or integrity |
| Vulnerable dependencies | Exploitation through third-party components |

Secure coding reduces the likelihood and impact of these problems.

# 🗁 Secure Software Development Lifecycle

Security should be integrated throughout the software development lifecycle.

```mermaid
flowchart TD
    A[Requirements] --> B[Security Requirements]
    B --> C[Architecture and Design]
    C --> D[Threat Modeling]
    D --> E[Secure Implementation]
    E --> F[Security Code Review]
    F --> G[Security Testing]
    G --> H[Deployment]
    H --> I[Monitoring]
    I --> J[Maintenance and Patching]
    J --> C
```

**Requirements**

Identify security requirements, sensitive information, compliance obligations, and access restrictions.

**Architecture and design**

Design secure boundaries, authentication mechanisms, authorization policies, and data flows.

**Threat modeling**

Identify potential attackers, attack surfaces, trust boundaries, and abuse scenarios.

**Implementation**

Apply secure coding patterns and established security libraries.

**Code review**

Review code for security weaknesses and unsafe implementation patterns.

**Testing**

Perform automated and manual security testing.

**Deployment and maintenance**

Secure production configuration, monitor threats, and maintain dependencies.

# 🗁 Core Secure Coding Principles

**Least privilege**

Grant users, applications, and services only the permissions they require.

**Defense in depth**

Use multiple independent security controls so that failure of one control does not compromise the entire system.

**Fail securely**

When a security check fails, deny access rather than silently allowing an operation.

**Secure by default**

Choose secure default configurations and require explicit authorization for sensitive operations.

**Complete mediation**

Validate authorization whenever a protected resource is accessed.

**Separation of duties**

Separate sensitive responsibilities to reduce the impact of a single compromised identity.

**Minimize attack surface**

Expose only necessary application functionality, endpoints, services, and permissions.

**Keep security simple**

Prefer clear, well-understood security mechanisms over unnecessary custom implementations.

# 🗁 Defense in Depth

Defense in depth uses multiple security layers to protect an application.

For example, a web application may combine:

* Network firewalls.
* TLS encryption.
* Authentication.
* Authorization.
* Input validation.
* Output encoding.
* Database access controls.
* Security logging.
* Runtime monitoring.

```mermaid
flowchart TD
    A[Internet] --> B[Network Security]
    B --> C[Reverse Proxy and WAF]
    C --> D[Application Security]
    D --> E[Authentication and Authorization]
    E --> F[Business Logic Validation]
    F --> G[Database Access Controls]
    G --> H[Protected Data]
```

Each layer provides a separate security boundary.

# 🗁 Identify and Protect Sensitive Data

Before implementing security controls, identify what information the application processes.

Common sensitive data includes:

* User passwords.
* Personal information.
* Financial information.
* Authentication tokens.
* API credentials.
* Session identifiers.
* Private cryptographic keys.
* Business-critical information.

Classify data according to sensitivity and business requirements.

Example:

| Data Classification | Example | Protection |
|---|---|---|
| Public | Published documentation | Integrity controls |
| Internal | Internal configuration | Access restrictions |
| Confidential | Customer information | Encryption and authorization |
| Highly sensitive | Passwords and private keys | Specialized protection and strict access control |

Passwords should be stored using an appropriate password-hashing algorithm rather than reversible encryption.

# 🗁 Input Validation

Input validation ensures that application data conforms to expected rules before processing.

Never assume that client-side validation provides security.

Attackers can bypass browser validation and send requests directly to application endpoints.

Example using TypeScript:

```typescript
interface CreateUserInput {
  email: string;
  age: number;
}

function validateUserInput(
  input: CreateUserInput
): void {
  if (
    typeof input.email !== "string" ||
    !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(input.email)
  ) {
    throw new Error("Invalid email address");
  }

  if (
    !Number.isInteger(input.age) ||
    input.age < 18 ||
    input.age > 120
  ) {
    throw new Error("Invalid age");
  }
}
```

Production applications should use established schema-validation libraries and validate all untrusted input at appropriate trust boundaries.

# 🗁 Output Encoding

Output encoding prevents untrusted data from being interpreted as executable code.

For example, HTML-sensitive characters should be encoded when inserting untrusted text into HTML contexts.

Unsafe:

```typescript
const html = `<div>${userInput}</div>`;
```

Safer approaches include:

* Use framework-supported automatic escaping.
* Avoid direct HTML construction.
* Use context-specific output encoding.
* Sanitize HTML only when rich HTML input is genuinely required.

Encoding requirements differ between HTML, JavaScript, URL, CSS, and other contexts.

# 🗁 Parameterized Database Queries

Never construct SQL queries by concatenating untrusted input.

Unsafe:

```typescript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

An attacker may manipulate the query structure.

Use parameterized queries:

```typescript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

Parameterized queries separate SQL instructions from user-provided values.

They are one of the most important defenses against SQL injection.

# 🗁 Authentication Security

Authentication verifies the identity of a user or system.

Secure authentication should include:

* Strong password policies appropriate to the application.
* Secure password hashing.
* Multi-factor authentication where appropriate.
* Protection against credential stuffing.
* Login rate limiting.
* Secure account recovery.
* Secure session establishment.
* Appropriate authentication monitoring.

Never store plaintext passwords.

Use established password-hashing algorithms such as Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate parameters.

# 🗁 Authorization Security

Authorization determines which operations an authenticated identity may perform.

Authentication alone does not guarantee permission to access a resource.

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
    currentUser.role === "admin" &&
    currentUser.id !== targetUserId
  );
}
```

This is an illustrative business rule. Production authorization should be enforced centrally and should account for resource ownership, tenant boundaries, and applicable policies.

Never trust a role, user ID, or permission supplied directly by the client.

# 🗁 Secure Session Management

Sessions maintain authenticated state across multiple requests.

Secure session practices include:

* Use unpredictable session identifiers.
* Regenerate session identifiers after authentication.
* Set appropriate expiration times.
* Invalidate sessions after logout.
* Protect session cookies with `HttpOnly`.
* Use `Secure` cookies over HTTPS.
* Configure an appropriate `SameSite` policy.
* Protect cookie-based authentication against CSRF.
* Avoid exposing session identifiers in URLs.

Example:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/"
});
```

Cookie attributes must be selected according to the application's deployment and authentication architecture.

# 🗁 Cryptography Best Practices

Cryptography protects confidentiality, integrity, and authenticity.

Secure coding should use established cryptographic libraries and algorithms.

Recommended practices:

* Use TLS for network communication.
* Use authenticated encryption for sensitive data.
* Use cryptographically secure randomness.
* Use appropriate password-hashing algorithms.
* Protect private keys.
* Apply proper key rotation.
* Validate digital signatures.
* Avoid deprecated cryptographic algorithms.

Never implement custom encryption algorithms for production applications.

Base64 encoding is not encryption, and ordinary hashing is not a substitute for password hashing.

# 🗁 Secure Error Handling

Error messages should provide useful information without revealing sensitive internal details.

Avoid returning:

* Stack traces to ordinary production users.
* Database credentials.
* Internal filesystem paths.
* Access tokens.
* SQL query details.
* Internal service configuration.
* Sensitive infrastructure information.

Example:

```typescript
app.use((err, req, res, next) => {
  logger.error({
    message: "Request processing failed",
    errorName: err.name,
    requestId: req.id
  });

  res.status(500).json({
    error: "Internal server error"
  });
});
```

The production implementation should also avoid logging secrets or sensitive request payloads.

# 🗁 Secure Logging and Monitoring

Security logging helps detect suspicious activity and investigate incidents.

Important events include:

* Failed authentication attempts.
* Successful privileged operations.
* Authorization failures.
* Account changes.
* Password reset requests.
* Secret access events.
* Security configuration changes.
* Unusual API activity.

Logs should include useful context, such as timestamps, request identifiers, and relevant actor information.

Protect logs against unauthorized modification and access.

Never log passwords, private keys, or complete authentication tokens.

# 🗁 Dependency Security

Modern applications rely on third-party packages and libraries.

A vulnerable dependency can introduce security weaknesses even when application code is correctly implemented.

Recommended practices:

* Use trusted package sources.
* Review dependency changes.
* Remove unused packages.
* Monitor security advisories.
* Update vulnerable dependencies.
* Use lockfiles.
* Scan direct and transitive dependencies.
* Review package installation scripts.
* Pin or constrain versions appropriately.

For Node.js applications:

```bash
npm audit
```

To inspect outdated packages:

```bash
npm outdated
```

Dependency scanning should be part of the development and CI/CD process.

# 🗁 Secure API Development

APIs expose application functionality and data through defined interfaces.

Secure API development should include:

* Authentication for protected endpoints.
* Object-level authorization.
* Input validation.
* Rate limiting.
* Request-size limits.
* Secure error handling.
* TLS.
* CORS configuration.
* API versioning and lifecycle management.
* Audit logging for sensitive operations.

A secure API must verify access to individual resources, not merely verify that the caller is authenticated.

# 🗁 Secure File Handling

File uploads and downloads create additional attack surfaces.

Common risks include:

* Malicious file uploads.
* Path traversal.
* Executable file uploads.
* Oversized files.
* MIME-type spoofing.
* Unauthorized file access.

Recommended controls:

* Restrict allowed file types.
* Validate file content, not just file extensions.
* Generate server-side filenames.
* Enforce file-size limits.
* Store uploads outside publicly executable directories.
* Apply authorization to downloads.
* Scan uploaded files where appropriate.
* Prevent path traversal.
* Use isolated storage for untrusted files.

# 🗁 Security Testing

Security testing identifies vulnerabilities before deployment and during ongoing operation.

Common approaches include:

| Testing Method | Purpose |
|---|---|
| SAST | Analyze source code for security weaknesses |
| DAST | Test a running application |
| SCA | Identify vulnerable dependencies |
| IAST | Analyze application behavior during execution |
| Penetration testing | Assess exploitable security weaknesses |
| Manual code review | Identify logic and design vulnerabilities |
| Configuration review | Find insecure deployment settings |

No single testing method can identify every vulnerability.

Combine automated scanning, manual review, and risk-based testing.

# 🗁 Secure Code Review

Security-focused code review should examine:

* Authentication and authorization checks.
* Input validation.
* Database query construction.
* Output encoding.
* Secret handling.
* Cryptographic usage.
* Error handling.
* File access.
* API permissions.
* Dependency changes.
* Security-sensitive business logic.

Reviewers should pay special attention to changes that affect trust boundaries or access-control decisions.

# 🗁 Common Secure Coding Mistakes

| Mistake | Risk | Correct Approach |
|---|---|---|
| Trusting client-side validation | Invalid input reaches backend | Validate server-side |
| String-concatenated SQL | SQL injection | Parameterized queries |
| Plaintext password storage | Credential compromise | Password hashing |
| Missing authorization | Unauthorized access | Centralized access checks |
| Hardcoded secrets | Credential exposure | Secret management |
| Detailed production errors | Information disclosure | Generic client errors |
| Unescaped HTML output | XSS | Context-aware encoding |
| Weak randomness | Predictable tokens | Cryptographic randomness |
| Unrestricted file uploads | Malicious file execution | File validation and isolation |
| Outdated dependencies | Known vulnerabilities | Dependency maintenance |

# 🗁 Practical Secure Coding Workflow

A practical secure development workflow can follow these steps:

```mermaid
flowchart TD
    A[Understand Requirements] --> B[Identify Sensitive Data]
    B --> C[Define Trust Boundaries]
    C --> D[Perform Threat Modeling]
    D --> E[Implement Secure Controls]
    E --> F[Review Source Code]
    F --> G[Run Automated Security Tests]
    G --> H{Security Issues Found?}
    H -->|Yes| I[Fix and Retest]
    I --> F
    H -->|No| J[Approve Deployment]
    J --> K[Monitor Production]
```

Security should remain an ongoing engineering responsibility after deployment.

# 🗁 Secure Coding Checklist

**Design**

* [ ] Identify sensitive information.
* [ ] Define trust boundaries.
* [ ] Perform threat modeling.
* [ ] Apply least privilege.
* [ ] Design secure defaults.

**Implementation**

* [ ] Validate all untrusted input.
* [ ] Encode untrusted output.
* [ ] Use parameterized database queries.
* [ ] Enforce authentication and authorization.
* [ ] Protect sessions and tokens.
* [ ] Use established cryptographic libraries.
* [ ] Protect secrets.
* [ ] Handle errors securely.
* [ ] Avoid sensitive information in logs.

**Dependencies and configuration**

* [ ] Review third-party packages.
* [ ] Scan dependencies.
* [ ] Remove unused packages.
* [ ] Secure application configuration.
* [ ] Protect production environments.

**Testing and operations**

* [ ] Perform security code reviews.
* [ ] Run SAST and DAST where appropriate.
* [ ] Test authorization boundaries.
* [ ] Monitor security events.
* [ ] Patch vulnerabilities.
* [ ] Maintain an incident-response process.

# 🗁 Summary

Secure coding is a continuous engineering discipline that integrates security into software design, implementation, testing, deployment, and maintenance.

Its core principles include least privilege, defense in depth, secure defaults, input validation, output encoding, strong authentication, proper authorization, secure secret management, and reliable error handling.

Security should not depend on a single mechanism. Multiple controls must work together to protect application data, users, services, and infrastructure.

A secure application is not simply one that passes security tests at release time. It is one that continuously manages vulnerabilities, adapts to emerging threats, and maintains secure behavior throughout its lifecycle.

# 🗁 References

* [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
* [CWE — Common Weakness Enumeration](https://cwe.mitre.org/)
* [Node.js Security Best Practices](https://nodejs.org/en/learn/getting-started/security-best-practices)
* [Mozilla Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)

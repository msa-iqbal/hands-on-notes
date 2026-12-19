# Security Fundamentals

Security is the discipline of protecting information, applications, systems, networks, and infrastructure against unauthorized access, disclosure, modification, destruction, and disruption.

In software engineering, security involves designing and implementing systems that protect sensitive data, enforce access restrictions, maintain reliable operations, and resist malicious activities.

Security must be considered throughout the entire software development lifecycle, from requirements analysis and architecture design to implementation, deployment, and maintenance.

# 🗁 What Is Information Security?

Information security, commonly called InfoSec, focuses on protecting information and information systems against unauthorized activities.

Its primary objectives are to preserve:

* Confidentiality
* Integrity
* Availability

Information security applies to digital information, physical documents, databases, communication systems, and organizational processes.

For example, a company may protect its employee records through access permissions, encryption, authentication, backups, and security monitoring.

# 🗁 What Is Cybersecurity?

Cybersecurity focuses on protecting digital systems, networks, applications, devices, and data from cyber threats.

It includes technical and operational measures designed to prevent, detect, respond to, and recover from cyberattacks.

Common cybersecurity activities include:

* Securing web applications and APIs.
* Protecting servers and network infrastructure.
* Detecting malicious software.
* Preventing unauthorized access.
* Monitoring suspicious activities.
* Responding to security incidents.
* Maintaining secure configurations.
* Protecting cloud environments.

# 🗁 Information Security vs Cybersecurity

These terms are closely related, but they have different scopes.

| Aspect | Information Security | Cybersecurity |
|---|---|---|
| Primary focus | Protecting information | Protecting digital environments |
| Scope | Digital and physical information | Digital systems and assets |
| Protection targets | Documents, records, databases, information systems | Applications, networks, servers, devices, digital data |
| Examples | Document classification, access policies, encryption | Firewall configuration, endpoint protection, penetration testing |
| Relationship | Broad information protection discipline | Focuses on security in cyberspace |

Cybersecurity is commonly treated as a specialized part of the broader information security discipline.

# 🗁 Why Security Is Important

Modern applications process sensitive information and provide access to critical business operations.

Without appropriate security measures, applications and infrastructure may be exposed to:

* Unauthorized access to user accounts.
* Theft of personal and financial information.
* Modification or destruction of business data.
* Service interruptions and downtime.
* Malware and ransomware infections.
* Fraudulent transactions.
* Exposure of confidential business information.
* Abuse of application functionality.
* Regulatory and compliance violations.

Security protects organizations, customers, employees, and the integrity of business operations.

# 🗁 Common Security Objectives

Security engineering aims to achieve several objectives.

### 🖆 Confidentiality

Ensure that sensitive information is accessible only to authorized users and systems.

Examples:

* Encrypting sensitive database fields.
* Restricting access to employee records.
* Protecting API credentials.
* Enforcing authorization checks.

### 🖆 Integrity

Ensure that information remains accurate, complete, and protected against unauthorized modification.

Examples:

* Validating financial transactions.
* Using cryptographic hashes to detect file changes.
* Enforcing database constraints.
* Maintaining audit logs.

### 🖆 Availability

Ensure that applications, systems, and information remain accessible when required.

Examples:

* Maintaining regular backups.
* Using redundant infrastructure.
* Implementing rate limiting.
* Protecting services against denial-of-service attacks.

These three objectives form the CIA triad, which is explained in detail in a dedicated topic.

# 🗁 Security Terminology

Understanding common terminology is essential when discussing security architecture, vulnerabilities, and incidents.

| Term | Meaning |
|---|---|
| Asset | Anything valuable that requires protection. |
| Threat | A potential cause of harm to an asset or system. |
| Vulnerability | A weakness that could be exploited. |
| Exploit | A technique or method used to take advantage of a vulnerability. |
| Risk | The potential impact of a threat exploiting a vulnerability. |
| Attack | An attempt to compromise a system or asset. |
| Attack Vector | A path or method used to carry out an attack. |
| Attack Surface | The collection of exposed points through which a system may be attacked. |
| Security Control | A safeguard that reduces security risk. |
| Incident | An event that compromises or threatens security. |
| Authentication | Verifying the identity of a user or system. |
| Authorization | Determining what an authenticated identity is permitted to do. |
| Encryption | Transforming readable information into protected ciphertext. |
| Decryption | Recovering readable information from ciphertext. |
| Patch | An update that fixes defects, including security vulnerabilities. |

# 🗁 How Security Works in a Software Application

Consider a web application that allows users to register, authenticate, and manage their personal information.

A secure implementation uses several mechanisms working together.

```mermaid
flowchart TD
    A["User"] --> B["Web Application"]
    B --> C["Authentication"]
    C --> D["Authorization"]
    D --> E["Input Validation"]
    E --> F["Business Logic"]
    F --> G["Database Access"]
    G --> H[("Database")]

    B -.-> I["HTTPS / TLS"]
    C -.-> J["Password Hashing"]
    D -.-> K["Access Control"]
    F -.-> L["Audit Logging"]
    G -.-> M["Parameterized Queries"]
```

The security mechanisms serve different purposes:

1. HTTPS protects communication between the browser and server.
2. Authentication verifies the user's identity.
3. Password hashing protects stored password credentials.
4. Authorization restricts access to permitted resources.
5. Input validation checks untrusted data.
6. Parameterized queries help prevent SQL injection.
7. Audit logging records relevant security events.

No single mechanism provides complete protection. Security depends on correctly implementing multiple controls.

# 🗁 Security Across the Software Development Lifecycle

Security should be integrated into every development phase.

| Development Phase | Security Activities |
|---|---|
| Requirements | Identify sensitive assets and security requirements. |
| Architecture | Design trust boundaries and access controls. |
| Development | Apply secure coding standards and validation. |
| Testing | Perform security testing and vulnerability analysis. |
| Deployment | Configure TLS, secrets, permissions, and infrastructure securely. |
| Operations | Monitor security events and maintain system updates. |
| Maintenance | Patch vulnerabilities and review security controls. |

This approach is commonly associated with Secure Software Development Lifecycle (SSDLC) practices.

# 🗁 Practical Example: Protecting User Data

Imagine a user registration system built with Node.js, TypeScript, Express.js, and PostgreSQL.

A secure registration process should:

* Validate user input on the server.
* Normalize email addresses consistently.
* Hash passwords using an appropriate password-hashing algorithm such as Argon2id.
* Enforce unique email constraints in the database.
* Use parameterized SQL queries.
* Avoid exposing passwords or sensitive information in logs.
* Apply appropriate rate limits to registration endpoints.
* Protect communication using HTTPS.
* Return generic error messages where detailed errors could expose sensitive information.

Example of password hashing with Argon2:

```typescript
import argon2 from "argon2";

async function hashPassword(password: string): Promise<string> {
  return argon2.hash(password, {
    type: argon2.argon2id,
  });
}

async function verifyPassword(
  hash: string,
  password: string,
): Promise<boolean> {
  return argon2.verify(hash, password);
}
```

The database should store the resulting password hash rather than the original password.

Password hashing is deliberately designed to make recovering the original password computationally difficult. It is different from reversible encryption.

# 🗁 Security Challenges

Software engineers commonly encounter the following security challenges:

| Challenge | Description |
|---|---|
| Human Error | Users or developers unintentionally introduce security weaknesses. |
| Misconfiguration | Incorrect server, database, cloud, or application settings expose resources. |
| Weak Authentication | Poor password policies or inadequate identity verification enable account compromise. |
| Broken Authorization | Users gain access to resources or operations they should not control. |
| Injection Attacks | Untrusted input changes the behavior of database queries or commands. |
| Dependency Vulnerabilities | Third-party packages contain known security weaknesses. |
| Data Exposure | Sensitive information is disclosed through insecure storage or communication. |
| Insufficient Monitoring | Security incidents remain undetected for extended periods. |

# 🗁 Security Mindset for Software Engineers

A security-focused engineer should evaluate every important component by asking:

* What information or resource needs protection?
* Who should be allowed to access it?
* What happens if an attacker controls the input?
* Can a user access another user's resources?
* What happens when authentication or authorization fails?
* Could sensitive information appear in logs or error messages?
* What happens if a third-party dependency is compromised?
* How will suspicious activities be detected?
* How can the system recover from a security incident?

These questions help identify weaknesses before they become production vulnerabilities.

# 🗁 Best Practices

* Treat all external input as untrusted.
* Enforce authorization on the server side.
* Never store plaintext passwords.
* Use modern, well-maintained cryptographic libraries.
* Encrypt sensitive communication using TLS.
* Store secrets outside source code.
* Keep dependencies and infrastructure updated.
* Apply the principle of least privilege.
* Log security-relevant events without exposing sensitive data.
* Perform regular security testing.
* Maintain reliable backups and recovery procedures.
* Review security requirements whenever application functionality changes.

# 🗁 Key Takeaways

* Information security protects information regardless of its storage format.
* Cybersecurity focuses on protecting digital systems and environments.
* Confidentiality, integrity, and availability are fundamental security objectives.
* Threats, vulnerabilities, exploits, and risks describe different aspects of security problems.
* Security must be integrated throughout the software development lifecycle.
* Secure applications rely on multiple complementary security controls.
* Security is an ongoing engineering responsibility rather than a one-time implementation task.

# 🗁 Further Reading

* [NIST Computer Security Resource Center](https://csrc.nist.gov/)
* [OWASP Foundation](https://owasp.org/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
* [CWE - Common Weakness Enumeration](https://cwe.mitre.org/)

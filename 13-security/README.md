# Security

Security is a fundamental discipline of software engineering focused on protecting applications, systems, networks, infrastructure, and data against unauthorized access, misuse, disruption, modification, and destruction.

This curriculum provides a practical and structured path to understanding security concepts and applying them throughout the software development lifecycle.

The goal is not simply to learn security terminology. It is to develop the ability to identify vulnerabilities, understand attack techniques, design appropriate defenses, and implement secure software systems.

# 🗁 Learning Objectives

By completing this curriculum, you will be able to:

* Understand fundamental information security concepts and principles.
* Identify security threats, vulnerabilities, risks, and attack surfaces.
* Apply security controls and defense-in-depth strategies.
* Recognize and prevent common web application vulnerabilities.
* Implement authentication and authorization mechanisms.
* Understand encryption, hashing, digital signatures, and key management.
* Secure application communication using TLS.
* Implement OAuth 2.0 and OpenID Connect authentication flows.
* Understand JWT structure, signing, verification, and security considerations.
* Protect application secrets, API keys, passwords, and credentials.
* Apply secure coding practices to backend and web applications.
* Perform security testing and identify software vulnerabilities.
* Integrate security practices into application architecture and development workflows.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Fundamentals|Security principles, CIA, threats, vulnerabilities, risk management, threat modeling, and security controls|
|02|Web|Web vulnerabilities, OWASP risks, injection attacks, security headers, and web security practices|
|03|Auth|Authentication, authorization, passwords, MFA, sessions, access control, and authentication practices|
|04|Cryptography|Encryption, hashing, MACs, digital signatures, key management, randomness, and key exchange|
|05|TLS|TLS fundamentals, handshakes, certificates, PKI, versions, cipher suites, and mutual TLS|
|06|OAuth|OAuth concepts, roles, authorization flows, PKCE, tokens, scopes, consent, and OpenID Connect|
|07|JWT|JWT structure, claims, signing, verification, tokens, expiration, storage, and security risks|
|08|Secrets|Secrets management, environment variables, API keys, credentials, storage, rotation, and scanning|
|09|Secure Coding|Secure development practices, validation, encoding, error handling, logging, dependencies, and security testing|

# 🗁 Structure

The notes progress from **security fundamentals → web security → authentication → cryptography → TLS → OAuth → JWT → secrets management → secure coding**.

The first sections establish core security principles, threats, vulnerabilities, risk management, and common security controls. Web security and authentication then focus on protecting applications, users, sessions, and access to resources.

Cryptography introduces the mathematical foundations used to protect information, followed by TLS for securing network communication. OAuth and JWT then cover widely used mechanisms for delegated authorization, identity, and token-based authentication.

Secrets management focuses on protecting credentials and sensitive configuration data. The final section brings these concepts into software development through secure coding practices, dependency security, security testing, and static analysis.

Each topic is separated into focused notes for easier learning, implementation, revision, and practical security work.

# 🗁 Curriculum Structure

This curriculum contains nine major sections.

### 🖆 Security Fundamentals

Introduces the foundations of information security, including security principles, confidentiality, integrity, availability, threats, vulnerabilities, risk management, threat modeling, security controls, and defense in depth.

### 🖆 Web Security

Explores web application security and common vulnerabilities, including OWASP Top 10, SQL injection, cross-site scripting, CSRF, SSRF, clickjacking, file upload vulnerabilities, command injection, and path traversal.

### 🖆 Authentication and Authorization

Covers identity verification and access control mechanisms, including password authentication, password hashing, multi-factor authentication, session management, role-based access control, and attribute-based access control.

### 🖆 Cryptography

Explains the mathematical and practical foundations of cryptography, including symmetric encryption, asymmetric encryption, hashing, message authentication codes, digital signatures, key management, randomness, and key exchange.

### 🖆 TLS

Explores secure network communication through TLS, including the TLS handshake, SSL versus TLS, digital certificates, certificate authorities, public key infrastructure, cipher suites, and mutual TLS.

### 🖆 OAuth

Covers delegated authorization using OAuth 2.0, including its roles, authorization flows, authorization code flow, PKCE, client credentials, refresh tokens, scopes, consent, and OpenID Connect.

### 🖆 JWT

Explains JSON Web Tokens, including their structure, claims, signing, verification, access and refresh tokens, expiration, storage, security risks, and implementation practices.

### 🖆 Secrets Management

Focuses on protecting sensitive application information, including environment variables, configuration files, API keys, credentials, secret storage, rotation, scanning, and vault solutions.

### 🖆 Secure Coding

Covers practical software security engineering, including input validation, output encoding, secure error handling, logging, dependency security, memory safety, file handling, API development, static analysis, and security testing.

# 🗁 Learning Path

Follow the sections in their original order. Each section builds on concepts introduced in previous sections.

```mermaid
flowchart TD
    A["Security Fundamentals"] --> B["Web Security"]
    B --> C["Authentication and Authorization"]
    C --> D["Cryptography"]
    D --> E["TLS"]
    E --> F["OAuth"]
    F --> G["JWT"]
    G --> H["Secrets Management"]
    H --> I["Secure Coding"]
```

# 🗁 Recommended Development Environment

The following tools and technologies provide a practical environment for learning and testing application security.

| Category | Recommended Tools |
|---|---|
| Programming Language | TypeScript, JavaScript |
| Runtime | Node.js |
| Backend Framework | Express.js |
| Database | PostgreSQL |
| API Testing | Postman, Insomnia |
| Browser Testing | Chrome DevTools, Firefox Developer Tools |
| Version Control | Git |
| Containerization | Docker |
| Security Testing | OWASP ZAP |
| Dependency Auditing | npm audit |
| Static Analysis | Semgrep, ESLint |
| Operating System | Linux |

You can use these tools to build sample applications, examine vulnerabilities, implement security controls, and evaluate application behavior.

# 🗁 Core Security Principles

Understand and apply these principles throughout the curriculum.

* **Confidentiality:** Ensure information is accessible only to authorized individuals and systems.
* **Integrity:** Protect information against unauthorized modification or destruction.
* **Availability:** Ensure systems and information remain accessible when required.
* **Least Privilege:** Give users, applications, and services only the permissions they need.
* **Defense in Depth:** Implement multiple independent security layers.
* **Secure by Design:** Incorporate security considerations into architecture and development from the beginning.
* **Fail Securely:** Ensure that system failures do not expose protected resources or grant unauthorized access.
* **Separation of Duties:** Distribute sensitive responsibilities to reduce the risk of misuse.
* **Attack Surface Reduction:** Minimize unnecessary services, permissions, interfaces, and functionality.
* **Zero Trust:** Verify access requests explicitly rather than automatically trusting users or systems based on their network location.

# 🗁 Practical Learning Approach

Use a hands-on approach to understand security concepts and their real-world implications.

1. Study each security concept and understand the underlying principles.
2. Identify how the relevant vulnerability or attack works.
3. Build small applications to explore security mechanisms.
4. Examine vulnerable implementations in controlled local environments.
5. Implement appropriate security protections.
6. Test the protections using automated and manual security tools.
7. Document findings, remediation steps, and security best practices.

For vulnerability demonstrations, use intentionally vulnerable applications or isolated local environments.

# 🗁 Important Security Standards and References

The following resources provide authoritative security guidance and technical specifications.

| Resource | Description |
|---|---|
| [OWASP](https://owasp.org/) | Application security projects, standards, and guidance. |
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | Practical security recommendations for developers. |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Framework for managing cybersecurity risks. |
| [NIST CSRC](https://csrc.nist.gov/) | Security standards, guidelines, and technical publications. |
| [IETF RFC Editor](https://www.rfc-editor.org/) | Official specifications for Internet protocols and standards. |
| [CWE](https://cwe.mitre.org/) | Common Weakness Enumeration for software and hardware weaknesses. |
| [CVE](https://www.cve.org/) | Public catalog of known cybersecurity vulnerabilities. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Knowledge base of adversary tactics and techniques. |

# 🗁 Expected Outcomes

After completing this curriculum, you should be able to:

* Evaluate application security risks and identify common attack vectors.
* Design secure application architectures.
* Implement authentication and authorization correctly.
* Apply cryptographic techniques for protecting sensitive information.
* Secure communication between clients, servers, and services.
* Protect application credentials and secrets.
* Identify and mitigate common web application vulnerabilities.
* Integrate security testing into software development workflows.
* Apply security best practices when designing, developing, deploying, and maintaining software systems.

Security is an ongoing engineering responsibility. The concepts and techniques in this curriculum should become part of your regular software development and architectural decision-making process.

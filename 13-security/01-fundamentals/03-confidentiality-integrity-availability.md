# Confidentiality, Integrity, and Availability

The CIA triad is a foundational information security model consisting of three essential objectives: Confidentiality, Integrity, and Availability.

These objectives help organizations and software engineers evaluate security requirements, identify weaknesses, and design appropriate protection mechanisms.

Every secure information system should protect sensitive information from unauthorized disclosure, prevent unauthorized modification, and ensure that authorized users can access resources when needed.

# 🗁 What Is the CIA Triad?

The CIA triad represents three fundamental properties of information security:

* **Confidentiality:** Information must be accessible only to authorized users and systems.
* **Integrity:** Information must remain accurate, complete, and protected against unauthorized modification.
* **Availability:** Information and services must remain accessible to authorized users when required.

```mermaid
flowchart TD
    A["Information Security"] --> B["Confidentiality"]
    A --> C["Integrity"]
    A --> D["Availability"]

    B --> E["Prevent Unauthorized Disclosure"]
    C --> F["Prevent Unauthorized Modification"]
    D --> G["Ensure Reliable Access"]
```

All three properties are important. A system that protects confidentiality but frequently loses data does not provide complete security.

# 🗁 Confidentiality

Confidentiality ensures that sensitive information is not disclosed to unauthorized individuals, applications, or systems.

It protects information from unauthorized access, exposure, and distribution.

### 🖆 Examples

* Preventing users from viewing another user's private profile.
* Encrypting sensitive database records.
* Protecting passwords and API credentials.
* Restricting access to financial information.
* Preventing unauthorized access to administrative dashboards.
* Protecting confidential business documents.

### 🖆 Common Threats to Confidentiality

| Threat | Description |
|---|---|
| Unauthorized Access | An attacker accesses information without permission. |
| Data Breach | Sensitive information is exposed or stolen. |
| Credential Theft | Login credentials are obtained by an unauthorized party. |
| Eavesdropping | Communication is intercepted to obtain sensitive information. |
| Privilege Escalation | An attacker obtains permissions beyond their authorization. |
| Information Leakage | Sensitive information is exposed through logs, errors, or misconfiguration. |

### 🖆 Confidentiality Security Controls

**Encryption**

Encryption transforms readable information into ciphertext so that unauthorized parties cannot understand it without the required decryption key.

Common applications include:

* HTTPS using TLS.
* Database encryption.
* Encrypted backups.
* File encryption.
* Encrypted communication channels.

**Authentication**

Authentication verifies the identity of a user or system before granting access.

Common mechanisms include:

* Password authentication.
* Multi-factor authentication.
* Security keys.
* Client certificates.
* Biometric authentication.

**Authorization**

Authorization determines which resources an authenticated identity can access.

For example, a normal user should not be allowed to access administrative resources.

**Access Control**

Access control policies restrict access based on roles, permissions, ownership, or other attributes.

### 🖆 Example: Protecting Confidential Information

Consider a user profile API.

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
}

function canViewProfile(
  authenticatedUserId: string,
  requestedUserId: string,
): boolean {
  return authenticatedUserId === requestedUserId;
}
```

This example enforces a basic ownership rule. A production application should also support explicitly authorized administrative access where required.

# 🗁 Integrity

Integrity ensures that information remains accurate, complete, consistent, and trustworthy throughout its lifecycle.

It protects information against unauthorized modification, deletion, insertion, or corruption.

Integrity is particularly important for financial systems, healthcare applications, databases, transaction processing, and audit records.

### 🖆 Examples

* Preventing unauthorized modification of account balances.
* Ensuring payment amounts are not changed during processing.
* Protecting database records against unauthorized updates.
* Verifying downloaded files have not been altered.
* Maintaining accurate transaction histories.
* Ensuring software packages come from trusted sources.

### 🖆 Common Threats to Integrity

| Threat | Description |
|---|---|
| Unauthorized Modification | Data is changed without permission. |
| Data Tampering | An attacker manipulates information. |
| SQL Injection | Malicious input modifies database operations. |
| Man-in-the-Middle Attack | Communication is intercepted and potentially modified. |
| Malware | Malicious software changes or corrupts information. |
| Data Corruption | Information becomes inaccurate or unusable. |
| Replay Attack | A previously valid message or request is reused maliciously. |

### 🖆 Integrity Security Controls

**Cryptographic Hashing**

A cryptographic hash function generates a fixed-length digest from input data.

Even a small change to the input should produce a substantially different digest.

Common algorithms include:

* SHA-256.
* SHA-384.
* SHA-512.
* SHA-3.

Hashing can help detect unexpected changes, but a plain hash alone does not establish authenticity if an attacker can replace both the data and its hash.

**Message Authentication Codes**

A Message Authentication Code (MAC) uses a secret key to help verify message integrity and authenticity.

HMAC is a commonly used construction based on cryptographic hash functions.

**Digital Signatures**

Digital signatures use asymmetric cryptography to verify the authenticity and integrity of digitally signed information.

They can also provide evidence that a message was signed using a particular private key.

**Database Constraints**

Database constraints help maintain data consistency and prevent invalid records.

Examples include:

* Primary keys.
* Foreign keys.
* Unique constraints.
* Check constraints.
* Not-null constraints.

**Access Controls**

Restricting modification permissions helps prevent unauthorized changes to sensitive information.

### 🖆 Example: Verifying Data Integrity

```typescript
import { createHash } from "node:crypto";

function calculateHash(data: string): string {
  return createHash("sha256")
    .update(data, "utf8")
    .digest("hex");
}

const original = "transaction-amount=500";
const modified = "transaction-amount=900";

const originalHash = calculateHash(original);
const modifiedHash = calculateHash(modified);

console.log(originalHash === modifiedHash);
// false
```

This example demonstrates how hashing detects a change when compared against a trusted original digest.

For adversarial environments, use an authenticated integrity mechanism such as HMAC or a digital signature rather than relying on an unprotected hash.

# 🗁 Availability

Availability ensures that information, applications, services, and infrastructure remain accessible to authorized users when needed.

A secure system must not only protect information but also provide reliable access to it.

Availability is essential for online services, financial systems, communication platforms, healthcare systems, and business operations.

### 🖆 Examples

* Keeping an application accessible during high traffic.
* Recovering services after infrastructure failures.
* Preventing denial-of-service attacks.
* Maintaining database backups.
* Using redundant servers.
* Monitoring system health and performance.

### 🖆 Common Threats to Availability

| Threat | Description |
|---|---|
| Denial of Service (DoS) | An attack makes a service unavailable. |
| Distributed Denial of Service (DDoS) | Multiple systems overwhelm a target service. |
| Hardware Failure | Physical infrastructure stops functioning. |
| Software Failure | Application defects cause service interruptions. |
| Ransomware | Malicious software prevents access to systems or data. |
| Resource Exhaustion | CPU, memory, storage, or connections become unavailable. |
| Network Outage | Network failures interrupt communication. |
| Power Failure | Loss of electricity interrupts infrastructure operations. |

### 🖆 Availability Security Controls

**Redundancy**

Use multiple resources to reduce dependency on a single component.

Examples:

* Multiple application servers.
* Database replicas.
* Redundant network connections.
* Backup power systems.

**Load Balancing**

Distribute incoming traffic across multiple application instances to improve performance and resilience.

**Backups**

Maintain recoverable copies of important information.

Backup strategies should include regular verification and restoration testing.

**Rate Limiting**

Restrict the frequency of requests to reduce abuse and resource exhaustion.

**Monitoring and Alerting**

Monitor application health, server resources, network traffic, and service availability.

**Disaster Recovery**

Prepare procedures for restoring critical systems after major failures or security incidents.

### 🖆 Example: Basic Express.js Rate Limiting

```typescript
import express from "express";
import rateLimit from "express-rate-limit";

const app = express();

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", apiLimiter);

app.get("/api/health", (_req, res) => {
  res.json({
    status: "ok",
  });
});
```

This example limits requests to 100 per client IP within a one-minute window.

For production deployments, consider distributed rate-limit storage, trusted proxy configuration, and appropriate limits for individual endpoints.

# 🗁 CIA Triad Comparison

| Property | Primary Objective | Main Security Concern | Common Controls |
|---|---|---|---|
| Confidentiality | Prevent unauthorized disclosure | Information exposure | Encryption, authentication, authorization |
| Integrity | Prevent unauthorized modification | Data tampering | Hashing, MAC, digital signatures, database constraints |
| Availability | Ensure reliable access | Service disruption | Redundancy, backups, monitoring, rate limiting |

# 🗁 Real-World Example: Online Banking Application

Consider an online banking application that allows customers to view account balances, transfer money, and download transaction histories.

Each CIA property protects a different aspect of the system.

### 🖆 Confidentiality

The application must ensure that customers can only access their own account information.

Security measures:

* Strong authentication.
* Multi-factor authentication.
* Role-based access control.
* HTTPS using TLS.
* Encryption of sensitive stored information.

### 🖆 Integrity

The application must ensure that financial transactions cannot be manipulated.

Security measures:

* Server-side transaction validation.
* Database transactions.
* Strict authorization checks.
* Audit logging.
* Cryptographic integrity mechanisms where appropriate.

### 🖆 Availability

The application must remain operational when customers need to perform transactions.

Security measures:

* High-availability infrastructure.
* Database backups.
* Disaster recovery procedures.
* DDoS protection.
* Service monitoring.
* Infrastructure redundancy.

```mermaid
flowchart TD
    A["Online Banking Application"]

    A --> B["Confidentiality"]
    A --> C["Integrity"]
    A --> D["Availability"]

    B --> B1["Authentication"]
    B --> B2["Encryption"]
    B --> B3["Authorization"]

    C --> C1["Transaction Validation"]
    C --> C2["Database Constraints"]
    C --> C3["Audit Logging"]

    D --> D1["Redundant Servers"]
    D --> D2["Backups"]
    D --> D3["Monitoring"]
```

# 🗁 Balancing the CIA Triad

Security decisions sometimes involve trade-offs between confidentiality, integrity, and availability.

For example:

* Strong authentication improves confidentiality but may introduce additional access friction.
* Extensive integrity verification can increase processing overhead.
* Strict access restrictions can reduce availability when legitimate users are incorrectly denied.
* Highly available replicas can introduce additional requirements for data consistency and access control.

Security engineers must evaluate these trade-offs according to the application's requirements and risk profile.

The objective is not to maximize one property while ignoring the others. It is to establish an appropriate balance.

# 🗁 Additional Information Security Properties

Although the CIA triad provides three fundamental objectives, real-world security systems often require additional properties.

| Property | Description |
|---|---|
| Authenticity | Ensures that an identity, message, or resource is genuine. |
| Accountability | Ensures that actions can be attributed to responsible identities. |
| Non-Repudiation | Provides evidence that helps prevent a party from credibly denying a particular action. |
| Privacy | Protects personal information and governs its appropriate processing. |
| Reliability | Ensures that systems operate consistently under expected conditions. |

These properties complement the CIA triad and help define broader security requirements.

# 🗁 Mapping Security Controls to the CIA Triad

A single security control may support more than one CIA property.

| Security Control | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Encryption | Strong support | Can support with authenticated encryption | Depends on key and service availability |
| Authentication | Strong support | Indirect support | Can prevent unauthorized resource usage |
| Authorization | Strong support | Prevents unauthorized modification | Can restrict legitimate access if misconfigured |
| Hashing | Limited direct support | Supports change detection | Limited direct support |
| Digital Signatures | Limited direct support | Strong support | Limited direct support |
| Backups | Limited direct support | Supports recovery of trusted data | Strong support |
| Redundancy | Depends on implementation | Depends on consistency mechanisms | Strong support |
| Monitoring | Helps detect exposure | Helps detect tampering | Helps detect outages |

# 🗁 Practical Exercises

Use a sample e-commerce application built with TypeScript, Express.js, and PostgreSQL.

Complete the following exercises:

1. Identify sensitive customer information and explain how confidentiality should be protected.
2. Implement user authentication and resource-level authorization.
3. Use SHA-256 to calculate file digests and detect accidental modifications.
4. Explain why a plain hash is insufficient for authenticated integrity verification.
5. Create database constraints to protect transaction consistency.
6. Configure API rate limiting to reduce request abuse.
7. Design a backup and restoration strategy for the application database.
8. Identify possible availability threats against the application.
9. Map the application's security controls to the CIA triad.
10. Identify situations where improving one CIA property could affect another.

# 🗁 Key Takeaways

* The CIA triad represents three fundamental information security objectives.
* Confidentiality protects information against unauthorized disclosure.
* Integrity protects information against unauthorized modification and corruption.
* Availability ensures authorized users can access information and services when needed.
* Encryption, authentication, and authorization support confidentiality.
* Hashing, MACs, digital signatures, and database constraints support integrity.
* Redundancy, backups, monitoring, and rate limiting support availability.
* Real-world applications require an appropriate balance between all three properties.
* Authenticity, accountability, non-repudiation, and privacy complement the CIA triad.

# 🗁 Further Reading

* [NIST Computer Security Resource Center](https://csrc.nist.gov/)
* [NIST FIPS 199: Standards for Security Categorization](https://csrc.nist.gov/pubs/fips/199/final)
* [NIST SP 800-53: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104)
* [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

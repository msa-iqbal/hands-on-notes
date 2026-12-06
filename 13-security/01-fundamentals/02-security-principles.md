# Security Principles

Security principles are fundamental guidelines used to design, implement, operate, and maintain secure systems.

They help software engineers make consistent security decisions, reduce vulnerabilities, limit unauthorized access, and protect sensitive information.

These principles apply across application architecture, backend development, databases, APIs, cloud infrastructure, and network environments.

Understanding them is essential for building software that remains secure as it grows and evolves.

# 🗁 Why Security Principles Matter

Without established security principles, developers may introduce weaknesses through poor architectural decisions, excessive permissions, insecure defaults, or insufficient validation.

Security principles help organizations:

* Establish consistent security requirements.
* Reduce application attack surfaces.
* Prevent unauthorized access.
* Minimize the impact of security failures.
* Improve system reliability and resilience.
* Protect sensitive information.
* Simplify security reviews and audits.
* Build secure systems from the beginning.

# 🗁 Principle of Least Privilege

The Principle of Least Privilege (PoLP) states that every user, process, application, and service should receive only the minimum permissions necessary to perform its assigned responsibilities.

Excessive permissions increase the potential impact of compromised accounts and vulnerable components.

### 🖆 Example

Consider an application with three user roles:

| Role | Permissions |
|---|---|
| Administrator | Manage users, roles, settings, and system resources. |
| Editor | Create and update assigned content. |
| Viewer | Read permitted content. |

A viewer should not be able to modify content or manage users.

### 🖆 TypeScript Example

```typescript
type Role = "admin" | "editor" | "viewer";

const permissions: Record<Role, string[]> = {
  admin: ["read", "create", "update", "delete", "manage-users"],
  editor: ["read", "create", "update"],
  viewer: ["read"],
};

function hasPermission(
  role: Role,
  permission: string,
): boolean {
  return permissions[role].includes(permission);
}

console.log(hasPermission("viewer", "read")); 
// true

console.log(hasPermission("viewer", "delete")); 
// false
```

This example demonstrates permission checking. Production systems should also validate resource ownership, tenant boundaries, and contextual authorization requirements.

### 🖆 Practical Applications

* Give database accounts only the permissions they require.
* Avoid running application processes as root.
* Restrict access to administrative endpoints.
* Use separate credentials for different services.
* Avoid granting broad cloud IAM permissions.
* Review and remove unnecessary permissions regularly.

# 🗁 Principle of Defense in Depth

Defense in Depth means implementing multiple independent layers of security rather than relying on a single protective mechanism.

If one security control fails, additional controls should help prevent or limit the attack.

### 🖆 Example

A web application can implement the following security layers:

1. Network firewall.
2. Web application firewall.
3. HTTPS encryption.
4. Authentication.
5. Authorization.
6. Input validation.
7. Database access restrictions.
8. Security monitoring.

```mermaid id="d9wq2a"
flowchart TD
    A["External Threat"] --> B["Network Firewall"]
    B --> C["Web Application Firewall"]
    C --> D["HTTPS / TLS"]
    D --> E["Authentication"]
    E --> F["Authorization"]
    F --> G["Input Validation"]
    G --> H["Application Logic"]
    H --> I["Database Access Controls"]
    I --> J[("Protected Data")]
```

Each layer addresses different security risks.

For example, authentication may verify a user's identity, while authorization ensures that the user cannot access another user's private records.

### 🖆 Practical Applications

* Combine authentication with authorization.
* Use firewalls and application-level security controls.
* Encrypt sensitive information in transit and at rest.
* Maintain backups and recovery procedures.
* Monitor application and infrastructure activities.
* Apply security controls at network, application, and data layers.

# 🗁 Fail-Safe Defaults

Fail-Safe Defaults means that access should be denied unless it has been explicitly permitted.

A system should not automatically grant access because a permission is missing, a configuration is incomplete, or an authorization check fails.

This principle is also known as default-deny security.

### 🖆 Example

A secure authorization check should reject access when no permission is explicitly granted.

```typescript
interface User {
  id: string;
  role: string;
}

function canAccessAdminPanel(user: User): boolean {
  return user.role === "admin";
}

const user: User = {
  id: "user-101",
  role: "viewer",
};

console.log(canAccessAdminPanel(user));
// false
```

A production authorization system should additionally verify that the role and permissions come from a trusted source.

### 🖆 Practical Applications

* Deny access by default.
* Require explicit permissions for sensitive operations.
* Avoid public access to newly created resources.
* Disable unused services and endpoints.
* Treat missing or invalid authorization data as a denial.
* Ensure failed authentication does not grant access.

# 🗁 Complete Mediation

Complete Mediation means that every access to a protected resource should be checked against the applicable authorization policy.

A previous successful authorization decision should not automatically authorize every future request.

### 🖆 Example

A user requests access to a document:

```mermaid id="k9s2mx"
flowchart TD
    A["User Requests Document"] --> B["Authenticate User"]
    B --> C["Identify Requested Resource"]
    C --> D["Check Authorization"]
    D --> E{"Access Allowed?"}
    E -->|Yes| F["Return Document"]
    E -->|No| G["Reject Request"]
```

Even if the user has previously accessed a document, the application should verify permissions again when required.

This is particularly important when:

* Permissions change during a session.
* A resource changes ownership.
* An account is suspended.
* Administrative access is revoked.
* Sensitive resources require contextual checks.

### 🖆 Practical Applications

* Enforce authorization on every protected API request.
* Validate resource ownership.
* Avoid relying exclusively on frontend restrictions.
* Recheck permissions after sensitive role or account changes.
* Avoid caching authorization decisions longer than appropriate.

# 🗁 Separation of Duties

Separation of Duties (SoD) means distributing sensitive responsibilities among multiple users or roles to reduce the possibility of fraud, misuse, and unauthorized actions.

One individual should not necessarily control every stage of a critical operation.

### 🖆 Example

In a financial application:

| Responsibility | Role |
|---|---|
| Create payment request | Accountant |
| Approve payment | Finance Manager |
| Execute payment | Payment Operator |
| Audit transaction | Auditor |

The person creating a payment should not automatically be able to approve and execute it.

### 🖆 Practical Applications

* Require independent approval for sensitive transactions.
* Separate development and production access.
* Restrict security administration to authorized personnel.
* Separate code review and deployment responsibilities.
* Maintain independent audit capabilities.

# 🗁 Economy of Mechanism

Economy of Mechanism means keeping security mechanisms as simple and small as reasonably possible.

Complex security implementations are harder to understand, test, maintain, and audit. They can introduce additional vulnerabilities.

### 🖆 Example

Instead of implementing custom password encryption, use established password-hashing libraries and well-maintained authentication frameworks.

Prefer:

* Standard authentication protocols.
* Established cryptographic algorithms.
* Small and focused security modules.
* Clearly defined authorization policies.
* Minimal dependencies.
* Simple and predictable configurations.

Avoid unnecessary custom security mechanisms when established solutions are available.

# 🗁 Open Design

Open Design means that system security should not depend on keeping the system's design or implementation secret.

A system should remain secure even when attackers understand its architecture, algorithms, and implementation details.

This principle is closely associated with Kerckhoffs's Principle in cryptography.

For example, a password storage system should remain secure even when an attacker knows which password-hashing algorithm is being used.

Security should depend on properly protected secrets, such as cryptographic keys and credentials, rather than hidden implementation details.

### 🖆 Practical Applications

* Use publicly reviewed cryptographic algorithms.
* Avoid relying on undocumented security mechanisms.
* Keep encryption keys separate from encrypted data.
* Document security architecture.
* Use established protocols instead of proprietary security schemes.

# 🗁 Least Common Mechanism

The Least Common Mechanism principle recommends minimizing the amount of functionality, data, and resources shared among different users or security domains.

Shared mechanisms can create unintended paths through which information may leak or one component may affect another.

### 🖆 Example

A multi-tenant application should prevent one tenant from accessing another tenant's data through shared database connections, caching systems, or background jobs.

### 🖆 Practical Applications

* Isolate tenant data.
* Separate application credentials.
* Avoid unnecessary shared temporary storage.
* Restrict communication between services.
* Separate sensitive workloads where appropriate.

# 🗁 Psychological Acceptability

Psychological Acceptability means security mechanisms should be understandable and convenient enough that users can apply them correctly.

Security controls that are unnecessarily complicated may encourage users to bypass them or adopt insecure workarounds.

### 🖆 Example

A well-designed authentication system should:

* Provide clear login instructions.
* Explain authentication failures without exposing sensitive details.
* Support practical multi-factor authentication methods.
* Provide secure account recovery.
* Make security settings understandable.

Security and usability should be considered together.

# 🗁 Zero Trust Security

Zero Trust is a security approach based on the principle of never automatically trusting a user, device, or service simply because it is inside a network or has previously authenticated.

Access decisions should consider identity, permissions, device state, resource sensitivity, and other relevant context.

Common Zero Trust concepts include:

* Explicit verification.
* Least-privilege access.
* Continuous evaluation.
* Resource-level protection.
* Strong identity management.
* Monitoring and policy enforcement.

### 🖆 Example

An internal employee accessing an administrative API should still pass identity verification and authorization checks.

Being connected to the company's internal network should not automatically grant administrative access.

# 🗁 Security by Design

Security by Design means incorporating security requirements into the architecture and development process from the beginning.

Security should not be treated as an optional feature added after an application has been completed.

### 🖆 Example

When designing a user management API, consider:

* Authentication requirements.
* Authorization policies.
* Password storage.
* Input validation.
* Rate limiting.
* Audit logging.
* Sensitive data handling.
* Secure error responses.

These requirements should influence the API design before implementation begins.

# 🗁 Privacy by Design

Privacy by Design means considering personal data protection throughout the design and operation of a system.

It focuses on collecting, processing, storing, and sharing personal information responsibly.

Important practices include:

* Data minimization.
* Purpose limitation.
* Appropriate access restrictions.
* Data retention policies.
* Secure deletion.
* Transparency about data processing.
* Privacy-preserving defaults.

For example, an application should not collect a user's phone number if that information is unnecessary for the service.

# 🗁 Principle Comparison

| Principle | Main Objective |
|---|---|
| Least Privilege | Minimize permissions. |
| Defense in Depth | Use multiple security layers. |
| Fail-Safe Defaults | Deny access unless explicitly allowed. |
| Complete Mediation | Check every protected access. |
| Separation of Duties | Distribute sensitive responsibilities. |
| Economy of Mechanism | Keep security mechanisms simple. |
| Open Design | Do not depend on hidden designs for security. |
| Least Common Mechanism | Minimize shared mechanisms and resources. |
| Psychological Acceptability | Make security usable and understandable. |
| Zero Trust | Verify access explicitly. |
| Security by Design | Integrate security into system architecture. |
| Privacy by Design | Protect personal data throughout its lifecycle. |

# 🗁 Applying Security Principles in Application Architecture

Consider a typical application architecture:

```mermaid id="v8c2jm"
flowchart TD
    A["Client Application"] --> B["API Gateway"]
    B --> C["Authentication Service"]
    C --> D["Authorization Layer"]
    D --> E["Application Services"]
    E --> F["Database"]
    E --> G["External Services"]

    H["Security Monitoring"] -.-> B
    H -.-> C
    H -.-> D
    H -.-> E

    I["Secrets Management"] -.-> C
    I -.-> E
    J["Network Security"] -.-> B
    J -.-> F
```

Security principles can be applied as follows:

| Component | Relevant Principles |
|---|---|
| API Gateway | Defense in Depth, Fail-Safe Defaults |
| Authentication Service | Economy of Mechanism, Security by Design |
| Authorization Layer | Least Privilege, Complete Mediation |
| Application Services | Least Common Mechanism, Complete Mediation |
| Database | Least Privilege, Defense in Depth |
| External Services | Zero Trust, Least Privilege |
| Secrets Management | Open Design, Least Privilege |
| Security Monitoring | Defense in Depth, Complete Mediation |

# 🗁 Practical Exercises

Use a simple REST API built with Node.js, TypeScript, Express.js, and PostgreSQL.

Complete the following exercises:

1. Create administrator, editor, and viewer roles.
2. Implement permission-based authorization.
3. Ensure unauthenticated users cannot access protected endpoints.
4. Verify resource ownership before returning private data.
5. Create separate database credentials for application operations.
6. Implement a default-deny authorization policy.
7. Add audit logging for sensitive administrative operations.
8. Design a payment approval workflow using separation of duties.
9. Review the application architecture and identify opportunities to apply defense in depth.
10. Evaluate whether the application's security mechanisms are unnecessarily complex.

# 🗁 Key Takeaways

* Security principles provide the foundation for secure system architecture.
* Least privilege minimizes unnecessary permissions.
* Defense in depth reduces dependence on individual security controls.
* Fail-safe defaults ensure unauthorized access is denied.
* Complete mediation requires appropriate access checks for protected operations.
* Separation of duties reduces the possibility of misuse.
* Economy of mechanism encourages simpler and more maintainable security designs.
* Open design avoids depending on hidden implementation details.
* Zero Trust requires explicit verification of access requests.
* Security and privacy should be integrated into system design from the beginning.

# 🗁 Further Reading

* [NIST Computer Security Resource Center](https://csrc.nist.gov/)
* [NIST SP 800-53: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
* [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [RFC 2196: Site Security Handbook](https://www.rfc-editor.org/rfc/rfc2196)

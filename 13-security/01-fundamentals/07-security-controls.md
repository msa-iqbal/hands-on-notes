# Security Controls

Security controls are safeguards, mechanisms, policies, and procedures designed to protect information systems, applications, networks, and data against security threats.

They help organizations prevent unauthorized access, detect suspicious activities, respond to security incidents, and recover from disruptions.

Security controls are an essential part of information security because no single security mechanism can protect an entire system against every possible threat.

# 🗁 What Are Security Controls?

A security control is a measure implemented to reduce security risks and protect the confidentiality, integrity, and availability of information.

Security controls can be implemented through:

* Technical mechanisms.
* Organizational policies.
* Administrative procedures.
* Physical safeguards.
* Operational processes.

Examples include:

* Multi-factor authentication.
* Firewalls.
* Encryption.
* Access control policies.
* Security awareness training.
* Intrusion detection systems.
* Backup and recovery procedures.
* Physical access restrictions.

# 🗁 Objectives of Security Controls

Security controls help organizations achieve several security objectives:

* Prevent unauthorized access to systems and information.
* Protect sensitive data from disclosure.
* Prevent unauthorized modification of information.
* Detect security violations and suspicious activities.
* Reduce the impact of security incidents.
* Maintain business continuity.
* Support regulatory and compliance requirements.
* Establish accountability for system activities.

# 🗁 Types of Security Controls by Function

Security controls can be classified according to the purpose they serve.

### 🖆 Preventive Controls

Preventive controls are designed to stop security incidents before they occur.

Examples:

* Multi-factor authentication.
* Network firewalls.
* Role-based access control.
* Input validation.
* Encryption.
* Physical access restrictions.
* Secure configuration policies.

Example:

An API requires authentication before allowing a user to access protected resources.

```mermaid id="p4k8wd"
flowchart TD
    A["Incoming API Request"] --> B{"Authenticated?"}
    B -->|"No"| C["Reject Request"]
    B -->|"Yes"| D["Check Authorization"]
    D --> E["Allow Access"]
```

### 🖆 Detective Controls

Detective controls identify security incidents, suspicious activities, or policy violations.

Examples:

* Intrusion detection systems.
* Security monitoring.
* Audit logs.
* File integrity monitoring.
* Failed login alerts.
* Network traffic analysis.
* Security information and event management systems.

Example:

A monitoring system detects repeated failed login attempts and generates an alert.

```mermaid id="k6v2xm"
flowchart TD
    A["Login Attempts"] --> B["Authentication Monitoring"]
    B --> C{"Suspicious Activity?"}
    C -->|"No"| D["Continue Monitoring"]
    C -->|"Yes"| E["Generate Security Alert"]
    E --> F["Security Team Investigation"]
```

### 🖆 Corrective Controls

Corrective controls help restore systems to a secure operating condition after an incident or failure.

Examples:

* Applying security patches.
* Removing malicious software.
* Restoring clean backups.
* Resetting compromised credentials.
* Reconfiguring vulnerable services.
* Repairing compromised application components.

### 🖆 Deterrent Controls

Deterrent controls discourage individuals from attempting unauthorized activities.

Examples:

* Security warning banners.
* Visible surveillance cameras.
* Acceptable-use policies.
* Disciplinary policies.
* Legal notices.
* Security awareness programs.

Deterrent controls may discourage attackers, but they do not guarantee that attacks will not occur.

### 🖆 Recovery Controls

Recovery controls help restore normal operations after a security incident or disruption.

Examples:

* Disaster recovery plans.
* Business continuity procedures.
* Backup restoration.
* Redundant infrastructure.
* Failover systems.
* Recovery testing.

### 🖆 Compensating Controls

Compensating controls provide alternative safeguards when the preferred security control cannot be implemented.

For example, if a legacy application cannot support MFA, an organization might restrict access through a protected network, enforce stronger authentication at a secure gateway, and closely monitor access.

A compensating control should reduce the relevant risk to an acceptable level rather than simply replace a missing control on paper.

# 🗁 Security Controls by Implementation Category

Another common classification organizes controls according to how they are implemented.

### 🖆 Administrative Controls

Administrative controls are policies, procedures, standards, and management practices that govern security activities.

Examples:

* Information security policies.
* Password policies.
* Access management procedures.
* Employee security training.
* Risk assessment procedures.
* Incident response plans.
* Vendor security assessments.
* Security responsibilities and approvals.

### 🖆 Technical Controls

Technical controls use hardware, software, or system configurations to enforce security requirements.

Examples:

* Firewalls.
* Antivirus and endpoint protection.
* Encryption.
* Authentication systems.
* Access control mechanisms.
* Network segmentation.
* Intrusion detection systems.
* Security logging.

### 🖆 Physical Controls

Physical controls protect buildings, equipment, facilities, and physical infrastructure.

Examples:

* Door access systems.
* CCTV cameras.
* Security guards.
* Biometric access systems.
* Server room locks.
* Fire suppression systems.
* Environmental monitoring.
* Physical security barriers.

# 🗁 Classification Comparison

| Classification | Main Purpose | Examples |
|---|---|---|
| Preventive | Stop incidents | MFA, firewall |
| Detective | Identify incidents | IDS, audit logs |
| Corrective | Fix security problems | Patching, malware removal |
| Deterrent | Discourage attacks | Warning signs, policies |
| Recovery | Restore operations | Backups, disaster recovery |
| Compensating | Provide alternative protection | Secure gateway, additional monitoring |
| Administrative | Govern security practices | Policies, training |
| Technical | Enforce security electronically | Encryption, access control |
| Physical | Protect physical resources | Locks, CCTV |

These classifications describe different dimensions of security controls. A single control can belong to multiple categories.

For example, a firewall is generally a technical and preventive control. Depending on its logging and monitoring capabilities, it can also support detective controls.

# 🗁 Security Controls and the CIA Triad

Security controls support the three fundamental information security objectives.

| Security Objective | Purpose | Example Controls |
|---|---|---|
| Confidentiality | Prevent unauthorized disclosure | Encryption, access control |
| Integrity | Prevent unauthorized modification | Digital signatures, hashes, database constraints |
| Availability | Maintain reliable access to services | Backups, redundancy, DDoS protection |

Example:

An online banking application may use:

* Encryption to protect customer information.
* Transaction authorization to protect financial integrity.
* Redundant infrastructure to maintain service availability.

# 🗁 Security Controls Across the Software Development Lifecycle

Security controls should be implemented throughout the software development lifecycle rather than added only after deployment.

```mermaid id="c5n8qj"
flowchart TD
    A["Requirements"] --> B["Security Requirements"]
    B --> C["Architecture and Design"]
    C --> D["Secure Design Controls"]
    D --> E["Implementation"]
    E --> F["Secure Coding Controls"]
    F --> G["Testing"]
    G --> H["Security Testing"]
    H --> I["Deployment"]
    I --> J["Production Security Controls"]
    J --> K["Monitoring and Maintenance"]
```

### 🖆 Requirements Phase

Define security requirements before implementation.

Examples:

* Authentication requirements.
* Authorization rules.
* Data protection requirements.
* Audit requirements.
* Availability objectives.

### 🖆 Design Phase

Define the security architecture and select appropriate controls.

Examples:

* Network segmentation.
* Trust boundaries.
* Encryption architecture.
* Identity management.
* Secure communication protocols.

### 🖆 Development Phase

Implement controls directly into application code.

Examples:

* Input validation.
* Output encoding.
* Parameterized SQL queries.
* Secure session management.
* Authorization checks.

### 🖆 Testing Phase

Verify that security controls work as intended.

Examples:

* Authentication tests.
* Authorization tests.
* Vulnerability scanning.
* Dependency analysis.
* Penetration testing.

### 🖆 Deployment Phase

Apply secure infrastructure and deployment configurations.

Examples:

* HTTPS enforcement.
* Secret management.
* Firewall rules.
* Secure environment configuration.
* Restricted service permissions.

### 🖆 Operations Phase

Continuously monitor and maintain security controls.

Examples:

* Security monitoring.
* Log analysis.
* Patch management.
* Backup verification.
* Access reviews.
* Incident response.

# 🗁 Security Control Selection

Selecting an appropriate security control requires understanding the threat, the asset being protected, and the expected risk reduction.

Consider the following factors:

* Threat severity.
* Likelihood of exploitation.
* Business impact.
* Asset sensitivity.
* Implementation cost.
* Operational complexity.
* Performance impact.
* Compatibility with existing systems.
* Legal and regulatory requirements.
* Residual risk after implementation.

A security control should be proportionate to the risk it addresses.

# 🗁 Security Control Mapping Example

Consider an application that stores customer information and processes online payments.

| Asset | Threat | Security Control | Control Type |
|---|---|---|---|
| User Accounts | Account takeover | MFA | Preventive |
| Customer Data | Unauthorized disclosure | Encryption and access control | Preventive |
| Payment Records | Unauthorized modification | Transaction authorization and audit logging | Preventive and Detective |
| API Service | Excessive requests | Rate limiting | Preventive |
| Application Server | Malware infection | Endpoint protection | Preventive and Detective |
| Database | Data loss | Backup and recovery | Recovery |
| Server Room | Unauthorized physical access | Access control and CCTV | Preventive and Detective |

# 🗁 Example: Implementing Security Controls in Node.js

Consider an Express API that protects customer records.

A secure implementation should combine authentication, authorization, validation, and monitoring.

### 🖆 Authentication Middleware

```typescript
import type {
  Request,
  Response,
  NextFunction,
} from "express";

interface AuthenticatedRequest extends Request {
  user?: {
    id: string;
    role: "admin" | "customer";
  };
}

function requireAuthentication(
  req: AuthenticatedRequest,
  res: Response,
  next: NextFunction,
): void {
  if (!req.user) {
    res.status(401).json({
      error: "Authentication required",
    });
    return;
  }

  next();
}
```

This example assumes that an earlier, properly implemented authentication middleware verifies the credential and populates `req.user` from trusted authentication data.

### 🖆 Authorization Middleware

```typescript
function requireAdmin(
  req: AuthenticatedRequest,
  res: Response,
  next: NextFunction,
): void {
  if (req.user?.role !== "admin") {
    res.status(403).json({
      error: "Insufficient permissions",
    });
    return;
  }

  next();
}
```

### 🖆 Protected Route

```typescript
import express from "express";

const app = express();

app.get(
  "/api/admin/reports",
  requireAuthentication,
  requireAdmin,
  (_req, res) => {
    res.json({
      message: "Administrative report",
    });
  },
);
```

The route applies two controls:

* Authentication verifies that the requester has an established identity.
* Authorization verifies that the requester has the required permission.

Production systems must also implement secure token verification, error handling, logging, and appropriate access policies.

# 🗁 Security Control Testing

Security controls must be tested regularly to ensure they are effective.

| Control | Testing Method | Expected Result |
|---|---|---|
| Authentication | Access endpoint without credentials | Request rejected |
| Authorization | Access restricted resource without permission | Access denied |
| Input Validation | Submit invalid input | Invalid request rejected |
| Encryption | Inspect network communication | Sensitive traffic protected |
| Rate Limiting | Exceed request threshold | Excessive requests restricted |
| Logging | Perform sensitive operation | Appropriate audit event recorded |
| Backup | Restore a backup | Data successfully recovered |
| Firewall | Attempt unauthorized network access | Connection blocked |

Testing should cover both successful operation and failure scenarios.

# 🗁 Security Control Monitoring

Implement monitoring to determine whether controls remain effective over time.

Useful monitoring indicators include:

* Failed authentication attempts.
* Unauthorized access attempts.
* Privilege changes.
* Security policy violations.
* Firewall events.
* Endpoint security alerts.
* Backup failures.
* Vulnerability remediation status.
* Security patch compliance.
* Incident response times.

Monitoring results should be reviewed by the responsible security or operations team.

# 🗁 Common Security Control Mistakes

Common mistakes include:

* Relying on a single security control.
* Implementing authentication without authorization.
* Trusting client-side validation.
* Giving users excessive permissions.
* Disabling security logging.
* Failing to update security software.
* Treating backups as a substitute for recovery testing.
* Implementing controls without verifying their effectiveness.
* Ignoring third-party service security.
* Failing to review access permissions periodically.

Security controls work best as complementary layers of protection.

# 🗁 Defense in Depth

Defense in depth is a security strategy that combines multiple independent or complementary controls to protect systems.

If one control fails, additional controls should reduce the probability or impact of a successful attack.

Example:

```mermaid id="w8f3qa"
flowchart TD
    A["External Threat"] --> B["Network Firewall"]
    B --> C["Web Application Firewall"]
    C --> D["Authentication"]
    D --> E["Authorization"]
    E --> F["Application Validation"]
    F --> G["Database Access Controls"]
    G --> H["Encryption and Monitoring"]
```

A layered approach is more resilient than relying on a single defensive mechanism.

# 🗁 Practical Exercises

Design a security control plan for a web application that manages employee records.

1. Identify the application's critical assets.
2. Identify threats against each asset.
3. Define preventive controls.
4. Define detective controls.
5. Define corrective and recovery controls.
6. Identify administrative, technical, and physical controls.
7. Map controls to confidentiality, integrity, and availability.
8. Implement authentication and authorization middleware.
9. Write tests for unauthorized access.
10. Define security monitoring indicators.
11. Document control owners and responsibilities.
12. Review the effectiveness of each control.

# 🗁 Key Takeaways

* Security controls are safeguards used to reduce security risks.
* Preventive controls stop or reduce the likelihood of incidents.
* Detective controls identify suspicious activities and violations.
* Corrective controls address security problems.
* Recovery controls restore normal operations after disruptions.
* Administrative, technical, and physical controls protect different aspects of an organization.
* Security controls should support confidentiality, integrity, and availability.
* Controls must be tested, monitored, and periodically reviewed.
* Defense in depth combines multiple security controls to improve overall protection.

# 🗁 Further Reading

* [NIST SP 800-53: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
* [ISO/IEC 27001](https://www.iso.org/standard/27001)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [CIS Critical Security Controls](https://www.cisecurity.org/controls)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

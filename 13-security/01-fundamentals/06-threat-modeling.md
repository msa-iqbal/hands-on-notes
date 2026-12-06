# Threat Modeling

Threat modeling is a structured security engineering process used to identify potential threats, analyze attack paths, evaluate security weaknesses, and determine appropriate mitigations before or during software development.

It helps developers and architects understand how an attacker might interact with an application, which assets are at risk, and what security controls are necessary to protect the system.

Instead of waiting for vulnerabilities to appear in production, threat modeling encourages teams to identify security problems during architecture and design.

# 🗁 What Is Threat Modeling?

Threat modeling is the process of systematically examining a system from a security perspective to identify:

* Valuable assets that require protection.
* Potential threat actors.
* System entry points and attack surfaces.
* Trust boundaries between components.
* Potential attack paths.
* Security threats and weaknesses.
* Possible business and technical impacts.
* Security controls and mitigation strategies.

The primary objective is to understand what could go wrong and determine how to prevent or reduce the resulting risks.

# 🗁 Why Threat Modeling Matters

Threat modeling helps software engineering teams:

* Identify architectural security weaknesses early.
* Understand how attackers may exploit application functionality.
* Protect sensitive information.
* Reduce attack surfaces.
* Improve authentication and authorization designs.
* Establish security requirements before implementation.
* Prioritize security controls based on risk.
* Reduce expensive security fixes after deployment.

Finding design-level security problems early is generally less expensive than correcting them after an application has been deployed.

# 🗁 Core Components of Threat Modeling

A threat modeling exercise typically examines several important components.

### 🖆 Assets

Assets are resources that require protection.

Examples:

* User credentials.
* Customer information.
* Financial transactions.
* Application source code.
* Database records.
* API keys.
* Administrative accounts.

### 🖆 Threat Actors

Threat actors are individuals or groups capable of performing actions that may compromise system security.

Examples:

* External attackers.
* Cybercriminals.
* Malicious insiders.
* Automated bots.
* Compromised third-party services.

### 🖆 Entry Points

Entry points are locations where users, external systems, or other processes interact with an application.

Examples:

* REST API endpoints.
* Login forms.
* Registration forms.
* File upload endpoints.
* WebSocket connections.
* Administrative interfaces.

### 🖆 Trust Boundaries

A trust boundary separates components or environments with different security assumptions or trust levels.

Examples:

* Browser to backend API.
* Public network to private network.
* Application server to database.
* Application to third-party service.
* Normal user context to administrative context.

### 🖆 Attack Surface

The attack surface includes all exposed interfaces and components through which an attacker may attempt to interact with a system.

### 🖆 Mitigations

Mitigations are security controls designed to prevent threats, reduce their likelihood, or limit their impact.

Examples:

* Authentication.
* Authorization.
* Input validation.
* Encryption.
* Rate limiting.
* Network isolation.
* Security monitoring.

# 🗁 Threat Modeling Process

A practical threat modeling workflow can be organized into the following stages.

```mermaid id="7x4m2n"
flowchart TD
    A["Define System Scope"] --> B["Identify Assets"]
    B --> C["Understand Architecture"]
    C --> D["Identify Trust Boundaries"]
    D --> E["Identify Threat Actors"]
    E --> F["Identify Potential Threats"]
    F --> G["Analyze and Prioritize Risks"]
    G --> H["Define Mitigations"]
    H --> I["Validate Security Controls"]
    I --> J["Review and Update Model"]
    J --> C
```

# 🗁 Step 1: Define System Scope

Begin by determining which application, service, component, or infrastructure environment will be analyzed.

Define:

* System purpose.
* Application boundaries.
* Included components.
* External dependencies.
* Data flows.
* User roles.
* Security objectives.

Example scope:

A REST API that supports customer registration, authentication, profile management, and order processing.

# 🗁 Step 2: Identify Assets

Identify the information and resources that attackers may target.

Example:

| Asset | Description | Security Priority |
|---|---|---|
| User Credentials | Authentication information | Critical |
| Customer Records | Personal information | High |
| Payment Records | Financial transaction information | Critical |
| Access Tokens | API authentication credentials | Critical |
| Order Information | Customer purchases | High |
| Application Configuration | Runtime settings | High |

Security priority depends on the asset's sensitivity and business value.

# 🗁 Step 3: Understand System Architecture

Create an architectural representation showing the application's components and communication paths.

Consider an e-commerce application with:

* Web frontend.
* API gateway.
* Authentication service.
* Application services.
* PostgreSQL database.
* Payment provider.
* Background workers.

Example architecture:

```mermaid id="8m2w5k"
flowchart TD
    U["Customer"] --> W["Web Frontend"]
    W --> A["API Gateway"]
    A --> AU["Authentication Service"]
    A --> AP["Application Services"]
    AP --> DB[("PostgreSQL Database")]
    AP --> P["External Payment Provider"]
    AP --> Q["Background Job Queue"]
    Q --> BW["Background Worker"]
    BW --> DB
```

This diagram helps identify components, dependencies, and possible attack paths.

# 🗁 Step 4: Identify Trust Boundaries

Determine where information crosses from one security domain into another.

A trust boundary is important because data crossing it may require additional validation, authentication, authorization, or encryption.

Example:

```mermaid id="f2j9qk"
flowchart TD
    subgraph Public["Untrusted Environment"]
        A["Browser"]
    end

    subgraph Application["Application Trust Boundary"]
        B["API Gateway"]
        C["Authentication Service"]
        D["Application Services"]
    end

    subgraph Data["Protected Data Boundary"]
        E[("PostgreSQL Database")]
    end

    A -->|"HTTPS Request"| B
    B --> C
    B --> D
    D --> E
```

Important questions:

* Can untrusted users access internal endpoints?
* Are API requests authenticated?
* Are permissions checked at the server?
* Is communication encrypted?
* Can one service access resources belonging to another service?
* Are database credentials restricted?

# 🗁 Step 5: Identify Threat Actors

Identify who might attack the application and what capabilities they may have.

| Threat Actor | Motivation | Possible Activities |
|---|---|---|
| External Attacker | Financial gain or unauthorized access | Exploit public APIs |
| Cybercriminal | Financial gain | Credential theft and ransomware |
| Malicious Insider | Personal or organizational motives | Abuse legitimate permissions |
| Automated Bot | Automated exploitation | Credential stuffing and scanning |
| Compromised Service | Abuse of trusted integration | Unauthorized API requests |

Threat modeling should consider both malicious actors and accidental failures.

# 🗁 Step 6: Identify Potential Threats

Use structured threat identification techniques to examine the system.

One widely used methodology is STRIDE.

# 🗁 STRIDE Threat Modeling

STRIDE is a threat classification methodology originally developed by Microsoft.

It categorizes threats into six groups.

| Category | Meaning | Security Property Affected |
|---|---|---|
| Spoofing | Pretending to be another identity | Authenticity |
| Tampering | Unauthorized modification of information | Integrity |
| Repudiation | Denying an action without sufficient evidence | Accountability |
| Information Disclosure | Exposing protected information | Confidentiality |
| Denial of Service | Disrupting service availability | Availability |
| Elevation of Privilege | Obtaining unauthorized permissions | Authorization |

### 🖆 Spoofing

Spoofing occurs when an attacker impersonates a legitimate user, service, or system.

Examples:

* Using stolen credentials.
* Forging authentication tokens.
* Impersonating an internal service.

Possible mitigations:

* Strong authentication.
* Multi-factor authentication.
* Secure session management.
* Proper token verification.
* Mutual TLS for appropriate service-to-service communication.

### 🖆 Tampering

Tampering involves unauthorized modification of information or system behavior.

Examples:

* Changing transaction amounts.
* Modifying database records.
* Manipulating API request parameters.
* Altering configuration files.

Possible mitigations:

* Authorization checks.
* Input validation.
* Database constraints.
* Cryptographic integrity mechanisms.
* Audit logging.

### 🖆 Repudiation

Repudiation occurs when an individual denies performing an action and the system lacks sufficient evidence to establish what happened.

Examples:

* A user denies approving a payment.
* An administrator denies changing permissions.
* A transaction cannot be attributed to an authenticated identity.

Possible mitigations:

* Audit logging.
* Reliable timestamps.
* User and service identity attribution.
* Tamper-resistant log storage.
* Appropriate digital signatures for specific workflows.

### 🖆 Information Disclosure

Information disclosure occurs when sensitive information becomes accessible to unauthorized parties.

Examples:

* Exposing customer records.
* Returning database errors containing sensitive details.
* Leaking API credentials.
* Allowing users to access another user's files.

Possible mitigations:

* Encryption.
* Authentication.
* Authorization.
* Secure error handling.
* Data minimization.
* Access monitoring.

### 🖆 Denial of Service

Denial of Service occurs when an attacker or failure condition prevents legitimate users from accessing a service.

Examples:

* Excessive API requests.
* Resource exhaustion.
* Expensive database queries.
* Malicious file uploads.

Possible mitigations:

* Rate limiting.
* Resource quotas.
* Request size limits.
* Load balancing.
* DDoS protection.
* Infrastructure redundancy.

### 🖆 Elevation of Privilege

Elevation of Privilege occurs when an attacker gains permissions beyond those legitimately assigned.

Examples:

* A normal user accessing administrative functionality.
* A low-privileged service gaining root access.
* A user modifying another user's account.

Possible mitigations:

* Least privilege.
* Role-based access control.
* Server-side authorization.
* Privilege separation.
* Regular permission reviews.

# 🗁 STRIDE Applied to a Web Application

Consider a user management application.

| STRIDE Category | Example Threat | Potential Mitigation |
|---|---|---|
| Spoofing | Attacker impersonates a user | MFA and secure authentication |
| Tampering | User modifies another user's profile | Object-level authorization |
| Repudiation | User denies performing a sensitive action | Audit logging |
| Information Disclosure | API exposes private user information | Access control and encryption |
| Denial of Service | API is overwhelmed with requests | Rate limiting and resource controls |
| Elevation of Privilege | Viewer accesses administrator functions | Server-side permission enforcement |

# 🗁 Step 7: Analyze and Prioritize Threats

After identifying threats, evaluate their likelihood, exploitability, and potential impact.

Common evaluation factors include:

* Attack complexity.
* Required attacker privileges.
* Required user interaction.
* Network exposure.
* Sensitivity of affected data.
* Potential business impact.
* Existing security controls.

Example:

| Threat | Likelihood | Impact | Priority |
|---|---|---|---|
| Account impersonation | High | High | Critical |
| Unauthorized record modification | Medium | High | High |
| Sensitive information disclosure | High | Critical | Critical |
| Denial-of-service attack | Medium | High | High |
| Missing audit trail | Medium | Medium | Medium |

The ratings are illustrative and should be adjusted to the application's actual environment.

# 🗁 Step 8: Define Security Mitigations

For each important threat, identify security controls that reduce its likelihood or impact.

Example:

| Threat | Security Mitigation |
|---|---|
| Spoofing | MFA, secure sessions, token validation |
| Tampering | Input validation, authorization, integrity checks |
| Repudiation | Audit logs and reliable event attribution |
| Information Disclosure | Encryption and access controls |
| Denial of Service | Rate limiting and resource management |
| Elevation of Privilege | Least privilege and server-side authorization |

Mitigations should be specific enough to become implementation and testing requirements.

# 🗁 Step 9: Validate Security Controls

A mitigation is useful only when it is implemented correctly and works as intended.

Validation methods include:

* Code reviews.
* Security testing.
* API authorization tests.
* Dependency scanning.
* Configuration reviews.
* Penetration testing.
* Architecture reviews.

For example, if a mitigation requires users to access only their own orders, write automated tests verifying that another user's order cannot be retrieved by manipulating its identifier.

# 🗁 Step 10: Review and Maintain the Threat Model

Threat models must evolve as systems change.

Review the model when:

* New API endpoints are introduced.
* Authentication mechanisms change.
* New third-party integrations are added.
* Database architecture changes.
* New user roles are introduced.
* Cloud infrastructure changes.
* Significant vulnerabilities are discovered.
* Security incidents occur.

Threat modeling should be part of ongoing architecture and security reviews.

# 🗁 Other Threat Modeling Methodologies

STRIDE is not the only threat modeling methodology.

Different methodologies serve different security analysis needs.

| Methodology | Focus | Typical Usage |
|---|---|---|
| STRIDE | Threat classification | Application architecture analysis |
| PASTA | Process for Attack Simulation and Threat Analysis | Risk-centric threat modeling |
| LINDDUN | Privacy threat identification | Privacy and data protection |
| Attack Trees | Attack objectives and paths | Understanding attacker strategies |
| OCTAVE | Operationally critical threat, asset, and vulnerability evaluation | Organizational risk assessment |
| MITRE ATT&CK | Adversary tactics and techniques | Threat-informed defense and security analysis |

# 🗁 Attack Trees

An attack tree represents how an attacker might achieve a particular malicious objective through different attack paths.

The root node represents the attacker's goal, while child nodes describe possible methods or intermediate objectives.

Example: Stealing customer information.

```mermaid id="j3v7mw"
flowchart TD
    A["Steal Customer Information"]
    A --> B["Compromise User Account"]
    A --> C["Exploit Application"]
    A --> D["Compromise Database"]

    B --> B1["Credential Theft"]
    B --> B2["Session Hijacking"]

    C --> C1["SQL Injection"]
    C --> C2["Broken Access Control"]

    D --> D1["Exposed Database"]
    D --> D2["Stolen Database Credentials"]
```

Attack trees help teams understand alternative paths an attacker may use to reach an objective.

# 🗁 Threat Modeling Tools

The following tools can support threat modeling and security architecture analysis.

| Tool | Purpose |
|---|---|
| [Microsoft Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool) | Create system diagrams and identify threats using structured methodologies. |
| [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/) | Open-source threat modeling and diagramming tool. |
| [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling) | Guidance and resources for application threat modeling. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Understand real-world adversary tactics and techniques. |
| [IriusRisk](https://www.iriusrisk.com/) | Threat modeling and security architecture management. |

# 🗁 Practical Example: Threat Modeling a REST API

Consider an API built with:

* Node.js.
* TypeScript.
* Express.js.
* PostgreSQL.
* JWT-based authentication.

The API supports:

* User registration.
* Login.
* Profile management.
* Order creation.
* Payment processing.
* Administrative operations.

### 🖆 System Assets

| Asset | Security Requirement |
|---|---|
| Password Hashes | Confidentiality |
| Access Tokens | Confidentiality and Integrity |
| Customer Profiles | Confidentiality and Integrity |
| Orders | Integrity and Confidentiality |
| Payment Records | Integrity and Confidentiality |
| Administrative Functions | Authorization |

### 🖆 Identified Threats

| Threat | STRIDE Category | Mitigation |
|---|---|---|
| Forged access token | Spoofing | Verify signatures and claims |
| Modified order details | Tampering | Server-side validation and authorization |
| Missing transaction evidence | Repudiation | Audit logging |
| Exposed customer profiles | Information Disclosure | Object-level authorization |
| Excessive API requests | Denial of Service | Rate limiting |
| Unauthorized admin access | Elevation of Privilege | Role-based authorization |

### 🖆 Example Authorization Requirement

A user must not access another user's order unless explicitly authorized.

```typescript
interface AuthenticatedUser {
  id: string;
  role: "admin" | "customer";
}

interface Order {
  id: string;
  customerId: string;
}

function canAccessOrder(
  user: AuthenticatedUser,
  order: Order,
): boolean {
  return (
    user.role === "admin" ||
    user.id === order.customerId
  );
}
```

This example illustrates an authorization policy. In a production application, enforce it on the server and ensure the user identity and role are obtained from trusted authentication context.

### 🖆 Example Security Requirements

Convert identified threats into testable requirements:

* Every protected endpoint must require authentication.
* Every resource access must enforce the appropriate authorization policy.
* JWT signatures, issuer, audience, and expiration must be validated.
* Sensitive information must not appear in application logs.
* Database operations must use parameterized queries.
* Authentication endpoints must enforce appropriate rate limits.
* Administrative operations must produce audit events.

# 🗁 Threat Modeling Documentation

A useful threat model should be documented so that developers, architects, and security teams can understand and maintain it.

Recommended documentation fields:

| Field | Description |
|---|---|
| System Name | Application or infrastructure being analyzed |
| Scope | Components included in the assessment |
| Assets | Information and resources requiring protection |
| Architecture | Components and data flows |
| Trust Boundaries | Security domain boundaries |
| Threat Actors | Potential attackers or harmful actors |
| Threat Description | Identified security threat |
| STRIDE Category | Relevant threat classification |
| Impact | Potential consequences |
| Likelihood | Estimated probability |
| Risk Level | Prioritized risk classification |
| Mitigation | Proposed security controls |
| Validation | Testing or evidence of effectiveness |
| Owner | Person responsible for remediation |
| Status | Open, in progress, mitigated, or accepted |

# 🗁 Practical Exercises

Build a simple e-commerce REST API and perform a threat modeling exercise.

1. Draw the system architecture using Mermaid.
2. Identify at least ten assets.
3. Identify public and internal entry points.
4. Define trust boundaries between the frontend, API, database, and external services.
5. Identify at least two potential threat actors.
6. Apply STRIDE to each major application component.
7. Create an attack tree for unauthorized access to customer information.
8. Evaluate the likelihood and impact of identified threats.
9. Prioritize the highest-risk threats.
10. Define practical security mitigations.
11. Convert mitigations into testable security requirements.
12. Create automated tests to validate important authorization controls.
13. Document the completed threat model.
14. Update the model after introducing a new application feature.

# 🗁 Key Takeaways

* Threat modeling identifies potential security problems before they become incidents.
* Assets, threat actors, entry points, trust boundaries, and attack surfaces are important modeling elements.
* STRIDE provides a structured way to classify six major threat categories.
* Attack trees help visualize alternative paths to an attacker's objective.
* Threat prioritization helps determine which security problems require attention first.
* Mitigations should become concrete development and testing requirements.
* Threat models must be reviewed whenever application architecture or functionality changes.
* Threat modeling is an ongoing security engineering activity.

# 🗁 Further Reading

* [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling)
* [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)
* [Microsoft Security Development Lifecycle](https://www.microsoft.com/en-us/securityengineering/sdl)
* [Microsoft Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool)
* [NIST SP 800-154: Guide to Data-Centric System Threat Modeling](https://csrc.nist.gov/pubs/sp/800/154/ipd)
* [MITRE ATT&CK](https://attack.mitre.org/)
* [LINDDUN Privacy Threat Modeling](https://linddun.org/)

# Cloud Security Fundamentals

Cloud security fundamentals are the core principles, concepts, and practices used to protect cloud-based infrastructure, applications, identities, networks, and data.

Cloud environments provide flexible infrastructure and managed services, but their distributed architecture introduces security challenges such as:

* Unauthorized access.
* Misconfigured cloud resources.
* Data exposure.
* Credential theft.
* Insecure application interfaces.
* Network attacks.
* Vulnerable workloads.
* Privilege escalation.
* Service disruption.
* Supply-chain compromise.

Understanding cloud security fundamentals helps engineers design, deploy, and operate cloud environments securely.

# 🗁 What Is Cloud Security?

Cloud security is the practice of protecting cloud computing environments through technical controls, security policies, operational procedures, and governance.

It covers several layers:

| Security Layer | Purpose |
|---|---|
| Physical Security | Protect data centers and hardware |
| Infrastructure Security | Protect compute, storage, and virtualization |
| Network Security | Control network communication |
| Identity Security | Verify users and services |
| Application Security | Protect application code and interfaces |
| Data Security | Protect stored and transmitted information |
| Operational Security | Monitor, investigate, and respond to threats |

Cloud security is a continuous process. Security controls must be maintained throughout the lifecycle of cloud resources.

# 🗁 Security Objectives

The primary objectives of information security are confidentiality, integrity, and availability.

These objectives are commonly represented by the CIA triad.

```mermaid
flowchart TD
    CIA["CIA Triad"]
    CIA --> C["Confidentiality"]
    CIA --> I["Integrity"]
    CIA --> A["Availability"]

    C --> C1["Prevent unauthorized disclosure"]
    I --> I1["Prevent unauthorized modification"]
    A --> A1["Maintain reliable access"]
```

# 🗁 Confidentiality

Confidentiality ensures that information is accessible only to authorized users, applications, and services.

Examples:

* Restrict database access to approved application identities.
* Encrypt sensitive files.
* Require multi-factor authentication.
* Prevent public access to private object storage.
* Apply role-based access control.
* Protect credentials and API keys.

Common confidentiality threats include:

* Credential theft.
* Unauthorized access.
* Data leakage.
* Privilege abuse.
* Exposed storage resources.

# 🗁 Integrity

Integrity ensures that information remains accurate, complete, and protected against unauthorized modification.

Examples:

* Use cryptographic hashes to verify file integrity.
* Apply database permissions.
* Enable audit logging.
* Protect infrastructure configuration.
* Use signed software artifacts.
* Maintain version-controlled deployment definitions.

Common integrity threats include:

* Unauthorized database updates.
* Configuration tampering.
* Malicious software modification.
* Compromised deployment pipelines.
* Unauthorized changes to cloud resources.

# 🗁 Availability

Availability ensures that systems, applications, and information remain accessible when required.

Examples:

* Deploy applications across multiple availability zones.
* Configure health checks.
* Use load balancing.
* Maintain backups.
* Apply autoscaling.
* Implement disaster recovery procedures.
* Protect services against denial-of-service attacks.

Common availability threats include:

* Distributed denial-of-service attacks.
* Infrastructure failures.
* Resource exhaustion.
* Ransomware.
* Network outages.
* Accidental deletion.

# 🗁 Cloud Shared Responsibility Model

The shared responsibility model defines the security responsibilities of the cloud provider and the customer.

The provider protects the cloud infrastructure, while the customer protects the resources and configurations they control.

The exact responsibility boundary depends on the service model and provider.

```mermaid
flowchart TD
    CLOUD["Cloud Environment"]
    CLOUD --> PROVIDER["Cloud Provider Responsibilities"]
    CLOUD --> CUSTOMER["Customer Responsibilities"]

    PROVIDER --> P1["Physical Data Centers"]
    PROVIDER --> P2["Hardware and Infrastructure"]
    PROVIDER --> P3["Underlying Virtualization"]
    PROVIDER --> P4["Managed Service Components"]

    CUSTOMER --> C1["Identity and Access"]
    CUSTOMER --> C2["Data Protection"]
    CUSTOMER --> C3["Application Security"]
    CUSTOMER --> C4["Resource Configuration"]
    CUSTOMER --> C5["Workload Security"]
```

# 🗁 Responsibility by Cloud Service Model

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical infrastructure | Provider | Provider | Provider |
| Hardware | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Runtime environment | Customer | Provider | Provider |
| Application code | Customer | Customer | Provider |
| Application configuration | Customer | Customer | Shared, service-dependent |
| Data governance | Customer | Customer | Customer |
| User access management | Customer | Customer | Customer |

These are general responsibility boundaries. Actual responsibilities vary by provider, product, configuration, and service agreement.

# 🗁 Cloud Security Deployment Models

Cloud deployment models influence how infrastructure is owned, operated, accessed, and secured.

**Public Cloud**

Infrastructure and services are provided by a cloud provider and shared across multiple customers through logical isolation.

Examples:

* Amazon Web Services.
* Microsoft Azure.
* Google Cloud.

Security considerations:

* Identity and access management.
* Resource isolation.
* Network configuration.
* Data protection.
* Provider security controls.

**Private Cloud**

Infrastructure is dedicated to a single organization.

Security considerations:

* Infrastructure hardening.
* Access management.
* Internal network security.
* Physical security.
* Operational maintenance.

**Hybrid Cloud**

Combines public cloud services with private infrastructure.

Security considerations:

* Secure connectivity.
* Consistent identity management.
* Data movement protection.
* Centralized monitoring.
* Cross-environment policy enforcement.

**Multi-Cloud**

Uses services from multiple cloud providers.

Security considerations:

* Consistent access policies.
* Centralized security visibility.
* Credential management.
* Network connectivity.
* Configuration governance.

# 🗁 Cloud Security Threat Landscape

Cloud environments face threats from attackers, malicious insiders, compromised credentials, software vulnerabilities, and operational mistakes.

Important threats include:

| Threat | Description | Example |
|---|---|---|
| Account Compromise | Unauthorized use of an account | Stolen administrator credentials |
| Misconfiguration | Insecure resource settings | Publicly accessible storage |
| Data Breach | Unauthorized disclosure of information | Exposed customer records |
| Privilege Escalation | Obtaining higher permissions | Exploiting excessive IAM permissions |
| Malware | Malicious software execution | Compromised virtual machine |
| DDoS | Overwhelming a service with traffic | Application becomes unavailable |
| API Abuse | Exploiting insecure interfaces | Unauthorized API operations |
| Supply-Chain Attack | Compromising dependencies or build systems | Malicious package in a deployment |
| Insider Threat | Misuse of legitimate access | Unauthorized data export |

# 🗁 Cloud Attack Surface

An attack surface is the collection of points where an attacker could attempt to access, manipulate, or disrupt a system.

Cloud attack surfaces include:

* Public IP addresses.
* Internet-facing applications.
* API endpoints.
* Administrative interfaces.
* Identity providers.
* Storage services.
* Databases.
* Virtual machines.
* Containers.
* Serverless functions.
* CI/CD pipelines.
* Third-party integrations.
* Exposed credentials.

A larger attack surface can create more opportunities for exploitation.

```mermaid
flowchart TD
    ATTACKER["Potential Attacker"]

    ATTACKER --> WEB["Public Web Applications"]
    ATTACKER --> API["API Endpoints"]
    ATTACKER --> IAM["Identity Interfaces"]
    ATTACKER --> STORAGE["Storage Services"]
    ATTACKER --> NETWORK["Public Network Services"]
    ATTACKER --> PIPELINE["CI/CD Pipeline"]

    WEB --> CLOUD["Cloud Environment"]
    API --> CLOUD
    IAM --> CLOUD
    STORAGE --> CLOUD
    NETWORK --> CLOUD
    PIPELINE --> CLOUD

    CLOUD --> PROTECT["Security Controls"]
    PROTECT --> MONITOR["Monitoring and Detection"]
```

# 🗁 Threat Modeling

Threat modeling is a structured process for identifying potential threats, analyzing risks, and selecting appropriate security controls before or during system implementation.

A threat model helps answer:

* What are we building?
* What assets need protection?
* Who might attack the system?
* How could an attack occur?
* What would the impact be?
* Which controls reduce the risk?

A practical threat modeling workflow:

```mermaid
flowchart TD
    A["Define System Scope"] --> B["Identify Assets"]
    B --> C["Map Architecture and Data Flows"]
    C --> D["Identify Threats"]
    D --> E["Assess Risks"]
    E --> F["Select Security Controls"]
    F --> G["Validate Controls"]
    G --> H["Review and Update"]
    H --> D
```

# 🗁 STRIDE Threat Modeling

STRIDE is a threat classification model used to identify common categories of security threats.

| Category | Meaning | Example |
|---|---|---|
| Spoofing | Pretending to be another identity | Stolen cloud credentials |
| Tampering | Unauthorized modification | Changing deployment configuration |
| Repudiation | Denying an action without sufficient evidence | Missing audit logs |
| Information Disclosure | Exposing sensitive information | Public database access |
| Denial of Service | Making a service unavailable | Resource exhaustion |
| Elevation of Privilege | Obtaining unauthorized permissions | Exploiting excessive privileges |

STRIDE helps teams systematically evaluate security risks in applications and infrastructure.

# 🗁 Risk Management

Cloud security risk management identifies, evaluates, prioritizes, and treats security risks.

Risk assessment generally considers:

* Threat likelihood.
* Vulnerability severity.
* Potential business impact.
* Data sensitivity.
* Exposure level.
* Existing security controls.

A simplified risk model is:

\[
\text{Risk} = \text{Likelihood} \times \text{Impact}
\]

For example:

| Scenario | Likelihood | Impact | Priority |
|---|---|---|---|
| Public exposure of sensitive database | High | Critical | Critical |
| Unpatched internet-facing server | High | High | High |
| Unused low-privilege test account | Medium | Low | Medium |
| Missing documentation for internal resource | Low | Low | Low |

Risk scoring should follow the organization's documented methodology rather than relying on this simplified model alone.

# 🗁 Risk Treatment Strategies

Organizations commonly use four risk treatment approaches.

**Risk Avoidance**

Eliminate an activity or design that creates unacceptable risk.

Example: Do not deploy an unnecessary public-facing administrative service.

**Risk Mitigation**

Implement controls that reduce likelihood or impact.

Example: Restrict access using private networking, MFA, and least privilege.

**Risk Transfer**

Transfer some financial or contractual consequences to another party.

Example: Cyber insurance or contractual allocation of specific risks.

Risk transfer does not eliminate the underlying technical responsibility.

**Risk Acceptance**

Formally accept a risk when it falls within approved organizational tolerance.

Example: Accept a low-impact risk with documented ownership and review dates.

# 🗁 Defense in Depth

Defense in depth uses multiple layers of security controls to reduce the likelihood that a single failure leads to compromise.

Typical layers include:

* Identity protection.
* Network controls.
* Host security.
* Application security.
* Data encryption.
* Monitoring.
* Incident response.

```mermaid
flowchart TD
    OUTER["External Threats"]
    OUTER --> L1["Identity and Access Controls"]
    L1 --> L2["Network Security"]
    L2 --> L3["Infrastructure Security"]
    L3 --> L4["Application Security"]
    L4 --> L5["Data Protection"]
    L5 --> ASSET["Protected Cloud Assets"]

    L1 --> MON["Centralized Monitoring"]
    L2 --> MON
    L3 --> MON
    L4 --> MON
    L5 --> MON
```

For example, a database may be protected by private networking, identity-based access, database permissions, encryption, audit logging, and backup controls.

# 🗁 Zero Trust Security

Zero Trust is a security approach based on the principle of never automatically trusting an access request.

Every access request should be evaluated using relevant identity, device, resource, and contextual information.

Core Zero Trust principles include:

* Verify explicitly.
* Use least-privilege access.
* Assume breach.
* Continuously evaluate access.
* Segment access to resources.
* Monitor activity.

```mermaid
flowchart TD
    REQUEST["Access Request"]
    REQUEST --> IDENTITY["Verify Identity"]
    IDENTITY --> DEVICE["Evaluate Device"]
    DEVICE --> CONTEXT["Evaluate Context and Risk"]
    CONTEXT --> POLICY["Apply Access Policy"]
    POLICY --> DECISION{"Authorized?"}
    DECISION -->|Yes| ACCESS["Grant Limited Access"]
    DECISION -->|No| DENY["Deny Access"]
    ACCESS --> MONITOR["Continuously Monitor"]
```

Zero Trust does not mean removing network security. It means that network location alone is not sufficient to establish trust.

# 🗁 Least Privilege

Least privilege means granting users, applications, and services only the permissions required to perform their assigned tasks.

Examples:

* A web application should not receive administrator permissions.
* A developer should not automatically receive production database access.
* A monitoring service should receive read-only permissions where possible.
* Temporary administrative access should expire.
* Unused permissions should be removed.

Least privilege reduces the potential impact of compromised accounts and applications.

# 🗁 Security Governance

Security governance defines how an organization establishes, implements, monitors, and improves its security program.

Important governance elements include:

* Security policies.
* Security standards.
* Operational procedures.
* Risk management.
* Asset ownership.
* Access reviews.
* Compliance requirements.
* Incident management.
* Security awareness.
* Audit and reporting.

Governance ensures that technical security controls align with organizational objectives and obligations.

# 🗁 Security Policies and Standards

A security policy defines organizational security expectations and requirements.

A security standard establishes specific mandatory technical or operational requirements.

A procedure explains how to perform a security-related activity.

| Document | Purpose | Example |
|---|---|---|
| Policy | Defines organizational direction | Cloud Security Policy |
| Standard | Defines mandatory requirements | MFA required for privileged accounts |
| Procedure | Defines operational steps | Process for rotating credentials |
| Guideline | Provides recommended practices | Secure storage configuration guidance |

Policies should have clear ownership, approval, review schedules, and enforcement mechanisms.

# 🗁 Security by Design

Security by design integrates security considerations into architecture, development, deployment, and operations.

Important practices include:

* Identify security requirements early.
* Use secure architecture patterns.
* Apply least privilege.
* Encrypt sensitive data.
* Validate user input.
* Protect application interfaces.
* Use secure software dependencies.
* Automate security testing.
* Monitor production workloads.
* Review architecture changes.

Security should not be treated as a final deployment checklist.

# 🗁 Security Automation

Security automation uses scripts, policies, cloud-native services, and deployment pipelines to enforce security controls consistently.

Examples:

* Automated vulnerability scanning.
* Infrastructure configuration checks.
* IAM policy validation.
* Secret detection.
* Container image scanning.
* Security compliance checks.
* Automated alerting.
* Automated remediation for approved scenarios.

Infrastructure as Code allows security requirements to be reviewed and enforced as part of the infrastructure lifecycle.

# 🗁 Cloud Security Architecture Example

Consider a cloud-hosted web application with a public frontend, private application services, and a private database.

```mermaid
flowchart TD
    USER["Internet Users"] --> WAF["Web Application Firewall"]
    WAF --> LB["Public Load Balancer"]
    LB --> WEB["Web Application"]

    WEB --> APP["Private Application Services"]
    APP --> DB["Private Database"]

    IAM["Identity and Access Management"] --> WEB
    IAM --> APP
    IAM --> DB

    SECRETS["Secrets Management"] --> APP
    KMS["Key Management Service"] --> DB

    WEB --> LOGS["Centralized Logging"]
    APP --> LOGS
    DB --> LOGS
    IAM --> LOGS

    LOGS --> ALERT["Security Monitoring and Alerts"]
```

Security controls in this architecture include:

* A web application firewall for application-layer protection.
* A public load balancer for controlled internet entry.
* Private application and database networks.
* Identity-based access control.
* Managed secrets storage.
* Encryption key management.
* Centralized logging.
* Security monitoring and alerting.

The exact implementation depends on the cloud provider and application architecture.

# 🗁 Common Cloud Security Misconfigurations

| Misconfiguration | Security Impact | Recommended Control |
|---|---|---|
| Public storage access | Data exposure | Restrict public access |
| Overly permissive IAM policy | Unauthorized operations | Apply least privilege |
| Unrestricted SSH or RDP | Increased attack surface | Use private access and controlled administration |
| Hardcoded credentials | Credential compromise | Use managed secrets |
| Disabled audit logging | Reduced visibility | Enable and centralize audit logs |
| Unencrypted sensitive data | Data exposure | Enable encryption |
| Unpatched workloads | Exploitable vulnerabilities | Establish patch management |
| Missing backups | Data loss | Implement tested backups |
| Unrestricted network rules | Unnecessary exposure | Apply network segmentation |
| Unverified deployment artifacts | Supply-chain compromise | Verify signatures and provenance |

# 🗁 Practical Lab: Review a Cloud Security Design

**Objective**

Identify security weaknesses in a sample cloud architecture and propose appropriate controls.

**Scenario**

An organization deploys a web application with:

* A public virtual machine.
* A database with a public endpoint.
* An administrator account shared by several engineers.
* Application credentials stored in a source-code repository.
* No centralized audit logging.
* No documented backup recovery procedure.

**Tasks**

1. Identify the sensitive assets.
2. Identify the attack surfaces.
3. List the potential threats.
4. Assess the likely impact of each threat.
5. Propose security controls.
6. Redesign the architecture.
7. Define monitoring and incident response requirements.

**Expected Improvements**

* Place the database in a private network.
* Restrict administrative access.
* Assign individual identities to engineers.
* Enforce MFA for privileged accounts.
* Move application credentials to a managed secrets service.
* Enable centralized audit logging.
* Implement encrypted backups.
* Test the recovery procedure.
* Review IAM permissions regularly.

# 🗁 Practical Lab: Create a Threat Model

Use the following example to create a simple threat model for a cloud-hosted API.

| Component | Potential Threat | Security Control |
|---|---|---|
| API Gateway | Unauthorized requests | Authentication and rate limiting |
| Application | Injection attacks | Input validation and secure coding |
| Database | Unauthorized access | Private networking and database permissions |
| Service Identity | Credential theft | Workload identity and least privilege |
| Storage | Public data exposure | Private access and encryption |
| Deployment Pipeline | Malicious artifact | Artifact verification and pipeline protection |

Document the identified threats, affected assets, risk levels, mitigation controls, and remaining risks.

# 🗁 Troubleshooting Security Problems

**Unexpected Public Resource Exposure**

Possible causes:

* Incorrect firewall rules.
* Public storage configuration.
* Misconfigured load balancer.
* Incorrect network routing.

Investigation:

* Review resource access settings.
* Inspect network security rules.
* Check public IP assignments.
* Review configuration change logs.
* Apply the appropriate access restrictions.

**Unauthorized Access**

Possible causes:

* Compromised credentials.
* Excessive permissions.
* Missing MFA.
* Exposed access tokens.

Investigation:

* Review identity audit logs.
* Identify the affected principal.
* Examine recent permission changes.
* Revoke compromised credentials.
* Remove unnecessary permissions.
* Investigate related resource activity.

**Unexpected Resource Changes**

Possible causes:

* Unauthorized API calls.
* Compromised automation credentials.
* Incorrect deployment configuration.
* Excessively privileged service identities.

Investigation:

* Review cloud audit events.
* Identify the actor and source.
* Compare current configuration with approved infrastructure definitions.
* Restore approved settings.
* Rotate compromised credentials if necessary.

# 🗁 Common Mistakes

* Assuming the cloud provider secures every customer resource.
* Treating a private network as a complete security solution.
* Granting administrator permissions unnecessarily.
* Ignoring application and API security.
* Storing credentials in source code.
* Disabling security logging to reduce costs.
* Treating encryption as a replacement for access control.
* Ignoring software supply-chain risks.
* Assuming compliance certification guarantees secure configuration.
* Failing to review security policies.
* Treating security as a one-time implementation task.

# 🗁 Best Practices

* Understand the shared responsibility model for every cloud service.
* Apply confidentiality, integrity, and availability principles.
* Use least privilege for human and workload identities.
* Enforce MFA for privileged access.
* Design security controls using defense in depth.
* Apply Zero Trust principles where appropriate.
* Reduce unnecessary public exposure.
* Maintain an accurate inventory of cloud assets.
* Use threat modeling for important systems.
* Classify and protect sensitive data.
* Encrypt data at rest and in transit.
* Store credentials in managed secrets services.
* Centralize security logs.
* Monitor suspicious activity.
* Automate security checks in deployment pipelines.
* Maintain tested backup and recovery procedures.
* Review security posture continuously.
* Document security policies and incident response procedures.

# 🗁 Knowledge Check

1. What is cloud security?
2. What are the three objectives of the CIA triad?
3. What is the shared responsibility model?
4. How do security responsibilities differ between IaaS, PaaS, and SaaS?
5. What is a cloud attack surface?
6. What is threat modeling?
7. What are the six STRIDE threat categories?
8. How is cloud security risk assessed?
9. What are the four common risk treatment strategies?
10. What is defense in depth?
11. What does Zero Trust mean?
12. Why is least privilege important?
13. What is the difference between a security policy and a security standard?
14. What does security by design mean?
15. How can security automation improve cloud security?

# 🗁 Summary

Cloud security fundamentals establish the principles required to protect cloud environments.

The most important concepts include:

* Confidentiality, integrity, and availability.
* Shared responsibility.
* Cloud security threats and attack surfaces.
* Threat modeling and risk management.
* Defense in depth.
* Zero Trust.
* Least privilege.
* Security governance.
* Security by design.
* Security automation.

A secure cloud environment requires coordinated controls across identities, networks, infrastructure, applications, data, and operations.

Security must be continuously evaluated as cloud resources, workloads, and business requirements change.

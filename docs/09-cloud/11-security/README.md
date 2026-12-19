# Cloud Security

Cloud security is the collection of technologies, policies, processes, and operational practices used to protect cloud infrastructure, applications, networks, identities, and data.

Cloud environments introduce a shared responsibility model in which cloud providers and customers have different security responsibilities.

Cloud providers protect the underlying infrastructure and managed services according to their service agreements. Customers remain responsible for configuring and protecting their workloads, identities, data, applications, and access permissions according to the services they use.

A comprehensive cloud security strategy must address:

* Cloud infrastructure protection.
* Network security.
* Data protection.
* Encryption.
* Identity and access management.
* Secrets management.
* Security monitoring.
* Threat detection and incident response.
* Regulatory compliance.
* Security governance.

# 🗁 Learning Objectives

By completing this section, you will understand:

* Cloud security fundamentals.
* Cloud shared responsibility.
* Cloud security architecture.
* Infrastructure and workload protection.
* Network security controls.
* Data security and classification.
* Encryption at rest and in transit.
* Cloud secrets management.
* Security logs and monitoring.
* Security alerts and threat detection.
* Cloud compliance requirements.
* Cloud security best practices.
* Security incident response.

# 🗁 Cloud Security Architecture

Cloud security uses multiple layers of protection to secure cloud resources.

```mermaid
flowchart TB
    USER["Users and Administrators"] --> IAM["Identity and Access Management"]

    IAM --> NETWORK["Network Security"]
    IAM --> APP["Application Security"]

    NETWORK --> INFRA["Cloud Infrastructure"]
    APP --> DATA["Data Protection"]

    INFRA --> MON["Security Monitoring"]
    DATA --> MON
    NETWORK --> MON
    IAM --> MON

    MON --> ALERT["Detection and Alerting"]
    ALERT --> RESPONSE["Incident Response"]
    RESPONSE --> GOVERNANCE["Security Governance and Compliance"]
```

Security controls should work together rather than operate as isolated solutions.

# 🗁 Cloud Shared Responsibility Model

The shared responsibility model defines how security responsibilities are divided between cloud providers and customers.

The exact division depends on the cloud service model.

| Service Model | Provider Responsibilities | Customer Responsibilities |
|---|---|---|
| IaaS | Physical infrastructure, facilities, hardware, and virtualization | Operating systems, applications, data, identities, and network configuration |
| PaaS | Infrastructure, operating system, and managed platform components | Application code, data, identities, and service configuration |
| SaaS | Application platform and underlying infrastructure | User access, data governance, configuration, and account security |

The customer remains responsible for understanding the security configuration of the services they consume.

# 🗁 Core Cloud Security Principles

Important cloud security principles include:

**Least Privilege**

Give users, applications, and services only the permissions necessary for their responsibilities.

**Defense in Depth**

Use multiple security controls so that the failure of one control does not expose the entire environment.

**Zero Trust**

Continuously evaluate identity, device, resource, and contextual information rather than automatically trusting network location.

**Secure by Default**

Prefer secure configurations and disable unnecessary functionality.

**Continuous Monitoring**

Monitor cloud resources, identities, network activity, and workloads for suspicious behavior.

**Automation**

Use policy enforcement, infrastructure as code, and automated security checks to reduce configuration errors.

**Data Protection**

Protect sensitive information throughout its lifecycle.

# 🗁 Cloud Security Domains

This curriculum is organized into the following domains:

| Domain | Focus |
|---|---|
| Cloud Security | Security fundamentals, responsibility, and governance |
| Network Security | Network protection and segmentation |
| Data Security | Data protection and classification |
| Encryption | Encryption at rest and in transit |
| Secrets Management | Secure storage and access to credentials |
| Security Monitoring | Logs, monitoring, and security visibility |
| Compliance | Standards, regulations, and audits |
| Security Best Practices | Practical cloud security controls |

# 🗁 Cloud Security Fundamentals

Cloud security fundamentals establish the foundation for protecting cloud environments.

Important topics include:

* Security objectives.
* Confidentiality, integrity, and availability.
* Shared responsibility.
* Threat modeling.
* Attack surfaces.
* Security architecture.
* Risk management.
* Security policies.
* Security governance.

The confidentiality, integrity, and availability model is commonly known as the CIA triad.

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

# 🗁 Network Security

Cloud network security protects communication between cloud resources, users, applications, and external systems.

Important controls include:

* Virtual networks.
* Subnets.
* Network security groups.
* Security groups.
* Firewalls.
* Routing controls.
* Network access control lists.
* Private connectivity.
* Network segmentation.
* Intrusion detection and prevention.

Network segmentation limits unnecessary communication between workloads and reduces the potential impact of compromised resources.

# 🗁 Data Security

Cloud data security protects information from unauthorized access, disclosure, alteration, and destruction.

Important practices include:

* Data classification.
* Data ownership.
* Access control.
* Data loss prevention.
* Backup and recovery.
* Data retention.
* Secure deletion.
* Database security.
* Object storage security.
* Data lifecycle management.

Sensitive data should receive protection according to its classification and business impact.

# 🗁 Encryption

Encryption protects information by transforming readable data into ciphertext using cryptographic algorithms and keys.

Two important encryption categories are:

**Encryption at Rest**

Protects stored data, including disks, databases, backups, and object storage.

**Encryption in Transit**

Protects data while it moves between clients, applications, services, and networks.

Encryption must be combined with appropriate key management, identity controls, and access policies.

# 🗁 Secrets Management

Secrets management protects sensitive credentials used by applications and infrastructure.

Examples include:

* Database passwords.
* API keys.
* Access tokens.
* Private keys.
* Certificates.
* Service credentials.
* Encryption keys.

Cloud secret management services provide controlled storage, access policies, auditing, and rotation capabilities.

Applications should avoid hardcoding secrets in source code, container images, or configuration repositories.

# 🗁 Security Monitoring

Security monitoring provides visibility into cloud resource activity and potential security threats.

Important monitoring sources include:

* Cloud audit logs.
* Identity activity.
* Network flow logs.
* Firewall logs.
* Application logs.
* Database audit logs.
* Operating system events.
* Workload runtime events.
* Configuration changes.

Monitoring systems help identify unusual behavior and provide evidence for investigations.

# 🗁 Security Alerts and Threat Detection

Security alerts notify teams about potentially harmful activity.

Examples include:

* Repeated authentication failures.
* Privilege escalation.
* Unusual API requests.
* Suspicious network connections.
* Public exposure of sensitive resources.
* Unexpected resource creation.
* Unauthorized configuration changes.
* Potential credential compromise.

Effective alerting requires meaningful detection rules, severity classification, ownership, and response procedures.

# 🗁 Cloud Compliance

Cloud compliance involves meeting applicable legal, regulatory, contractual, and organizational requirements.

Examples of security and compliance frameworks include:

* ISO/IEC 27001.
* SOC 2.
* PCI DSS.
* HIPAA Security Rule.
* GDPR.
* NIST Cybersecurity Framework.
* CIS Benchmarks.

Applicability depends on the organization, its industry, the information it processes, and the jurisdictions involved.

Using a cloud provider with relevant certifications does not automatically make every customer workload compliant. Customers must configure and operate their environments according to applicable requirements.

# 🗁 Cloud Security Best Practices

**Identity and Access**

* Apply least privilege.
* Use multi-factor authentication.
* Prefer workload identities over long-lived credentials.
* Review permissions regularly.
* Remove unused accounts.
* Monitor privileged operations.

**Network Protection**

* Segment workloads.
* Restrict unnecessary inbound and outbound traffic.
* Avoid exposing administrative services publicly.
* Use private connectivity where appropriate.
* Monitor network activity.

**Data Protection**

* Classify sensitive information.
* Encrypt stored and transmitted data.
* Restrict access to sensitive resources.
* Maintain tested backups.
* Apply data retention policies.

**Infrastructure Protection**

* Use secure infrastructure templates.
* Patch operating systems and workloads.
* Harden virtual machines and containers.
* Remove unused resources.
* Apply secure configuration baselines.

**Monitoring and Response**

* Centralize security logs.
* Configure meaningful alerts.
* Monitor configuration changes.
* Maintain incident response procedures.
* Test recovery and response processes.

# 🗁 Cloud Security Learning Path

Follow the curriculum in the original folder order.

```mermaid
flowchart TD
    START["Cloud Security"]
    START --> A["Cloud Security Fundamentals"]
    A --> B["Network Security"]
    B --> C["Data Security"]
    C --> D["Encryption"]
    D --> E["Secrets Management"]
    E --> F["Security Monitoring"]
    F --> G["Compliance"]
    G --> H["Security Best Practices"]
```

# 🗁 Section Structure

The following files form this section:

```text
11-security/
├── README.md
├── 01-cloud-security/
│   ├── 01-security-fundamentals.md
│   └── 02-security-best-practices.md
├── 02-network-security/
│   ├── 01-network-protection.md
│   └── 02-network-segmentation.md
├── 03-data-security/
│   ├── 01-data-protection.md
│   └── 02-data-classification.md
├── 04-encryption/
│   ├── 01-encryption-at-rest.md
│   └── 02-encryption-in-transit.md
├── 05-secrets-management/
│   └── 01-cloud-secrets.md
├── 06-security-monitoring/
│   ├── 01-security-logs.md
│   └── 02-security-alerts.md
├── 07-compliance/
│   └── 01-cloud-compliance.md
└── 08-security-best-practices/
    └── 01-cloud-security-best-practices.md
```

# 🗁 Practical Learning Activities

Use the following activities to reinforce the concepts in this section:

* Design a secure cloud network with public and private subnets.
* Configure firewall rules using least privilege.
* Classify sample business data by sensitivity.
* Enable encryption for cloud storage.
* Store an application credential in a managed secrets service.
* Enable cloud audit logging.
* Create alerts for suspicious identity activity.
* Review cloud security posture findings.
* Map cloud resources to an applicable compliance framework.
* Create a cloud security incident response procedure.

# 🗁 Knowledge Check

1. What is cloud security?
2. What is the shared responsibility model?
3. How do IaaS, PaaS, and SaaS responsibilities differ?
4. What is the CIA triad?
5. What does least privilege mean?
6. What is defense in depth?
7. What is Zero Trust?
8. Why is network segmentation important?
9. What is data classification?
10. What is the difference between encryption at rest and in transit?
11. Why should applications use managed secrets services?
12. What information should cloud audit logs capture?
13. What makes a security alert actionable?
14. Does using a certified cloud provider automatically make a workload compliant?
15. Why should cloud security be continuously monitored?

# 🗁 Summary

Cloud security protects cloud infrastructure, applications, identities, networks, and data through coordinated technical and organizational controls.

The major security domains covered in this section are:

* Cloud security fundamentals.
* Network security.
* Data security.
* Encryption.
* Secrets management.
* Security monitoring.
* Compliance.
* Cloud security best practices.

A strong cloud security strategy combines least privilege, defense in depth, secure configuration, encryption, continuous monitoring, governance, and incident response.

Security is a continuous operational responsibility throughout the cloud resource lifecycle.

# DevOps Security

DevOps Security is the practice of integrating security principles, controls, and automated validation throughout the software development and infrastructure lifecycle.

It combines development, operations, and security practices to protect applications, infrastructure, deployment pipelines, and organizational data.

Traditional security approaches often perform security reviews near the end of the development process. DevOps security integrates security earlier and continuously throughout development, testing, deployment, and production operations.

This approach is commonly associated with DevSecOps.

# 🗁 What Is DevOps Security?

DevOps Security ensures that security is considered throughout the entire software delivery process.

It covers:

* Source code security.
* Dependency security.
* Container security.
* Infrastructure security.
* CI/CD pipeline security.
* Secrets management.
* Identity and access management.
* Network security.
* Runtime protection.
* Security monitoring.
* Vulnerability management.

The goal is to make security an integrated engineering responsibility rather than a separate activity performed only before production releases.

# 🗁 DevOps Security vs DevSecOps

DevOps Security describes the security practices and controls applied to DevOps environments.

DevSecOps is an approach that integrates security responsibilities and automation into the DevOps lifecycle.

| Aspect | Traditional Security | DevSecOps |
|---|---|---|
| Security Timing | Often late in development | Throughout development |
| Responsibility | Dedicated security team | Shared responsibility |
| Testing | Periodic assessments | Continuous automated checks |
| Feedback | Often delayed | Early and continuous |
| Automation | Limited or selective | Integrated into pipelines |
| Deployment | Security approval near release | Security controls throughout delivery |

DevSecOps does not eliminate dedicated security professionals. It encourages developers, operations engineers, and security specialists to collaborate continuously.

# 🗁 DevSecOps Lifecycle

Security should be integrated into every stage of the software delivery lifecycle.

```mermaid
flowchart TD
    P[Plan] --> C[Code]
    C --> B[Build]
    B --> T[Test]
    T --> R[Release]
    R --> D[Deploy]
    D --> O[Operate]
    O --> M[Monitor]
    M --> P
    S[Continuous Security] -.-> P
    S -.-> C
    S -.-> B
    S -.-> T
    S -.-> R
    S -.-> D
    S -.-> O
    S -.-> M
```

Security activities include:

* **Plan:** Threat modeling and security requirements.
* **Code:** Secure coding practices and code analysis.
* **Build:** Dependency and image scanning.
* **Test:** Dynamic security testing.
* **Release:** Security validation and artifact verification.
* **Deploy:** Secure infrastructure and access controls.
* **Operate:** Runtime protection and patch management.
* **Monitor:** Security events, alerts, and incident detection.

# 🗁 Shared Security Responsibility

DevSecOps distributes security responsibilities across engineering teams.

**Developers**

* Write secure application code.
* Validate user input.
* Protect application secrets.
* Fix identified vulnerabilities.
* Review dependencies.

**Operations Engineers**

* Secure infrastructure.
* Configure network access.
* Maintain operating systems.
* Manage deployment environments.
* Monitor production systems.

**Security Engineers**

* Define security standards.
* Perform threat modeling.
* Establish security policies.
* Assess vulnerabilities.
* Support incident response.
* Validate security controls.

**Platform and DevOps Engineers**

* Integrate security tools into CI/CD.
* Automate policy enforcement.
* Secure build environments.
* Manage infrastructure permissions.
* Protect deployment credentials.

# 🗁 Security by Design

Security by Design means incorporating security requirements into architecture and implementation decisions from the beginning.

Important principles include:

* Least privilege.
* Defense in depth.
* Secure defaults.
* Explicit access control.
* Separation of duties.
* Minimal attack surface.
* Fail-safe behavior.
* Continuous verification.

For example, a newly created application should not automatically expose administrative interfaces to the public internet.

Security controls should be included in the architecture rather than added as emergency fixes after deployment.

# 🗁 Threat Modeling

Threat modeling is a structured process for identifying possible attacks against an application or infrastructure system.

It helps teams understand:

* What assets need protection.
* Who might attack the system.
* Which entry points are exposed.
* How attackers could exploit weaknesses.
* Which controls can reduce risk.

A typical threat-modeling process:

```mermaid
flowchart TD
    A[Identify System Assets] --> B[Map Architecture]
    B --> C[Identify Trust Boundaries]
    C --> D[Identify Threats]
    D --> E[Assess Risk]
    E --> F[Define Security Controls]
    F --> G[Validate Mitigations]
```

Common threat-modeling frameworks include:

* STRIDE.
* PASTA.
* Attack Trees.
* MITRE ATT&CK.

**STRIDE** classifies threats into six categories:

| Category | Description |
|---|---|
| Spoofing | Pretending to be another identity |
| Tampering | Unauthorized modification of data |
| Repudiation | Denying an action without adequate evidence |
| Information Disclosure | Exposing sensitive information |
| Denial of Service | Disrupting service availability |
| Elevation of Privilege | Gaining unauthorized permissions |

Threat modeling should be repeated when significant architectural changes introduce new risks.

# 🗁 Security Scanning Categories

Different security tools identify different types of vulnerabilities.

**Static Application Security Testing (SAST)**

Analyzes source code or compiled artifacts without executing the application.

It can identify:

* SQL injection patterns.
* Insecure function usage.
* Hardcoded credentials.
* Unsafe data handling.
* Certain authentication weaknesses.

**Dynamic Application Security Testing (DAST)**

Tests a running application from the outside.

It can identify:

* Runtime configuration problems.
* Authentication weaknesses.
* Insecure HTTP behavior.
* Exposed application endpoints.
* Certain injection vulnerabilities.

**Software Composition Analysis (SCA)**

Analyzes third-party dependencies and libraries.

It identifies:

* Known vulnerable packages.
* Outdated dependencies.
* License-policy violations.
* Dependency risks.

**Infrastructure as Code Scanning**

Analyzes infrastructure configuration files for insecure settings.

It can detect:

* Publicly exposed storage.
* Overly permissive firewall rules.
* Unencrypted resources.
* Excessive IAM permissions.

**Container Image Scanning**

Analyzes container images for vulnerable operating-system packages, application dependencies, and certain configuration problems.

# 🗁 Security in CI/CD Pipelines

CI/CD pipelines can execute security checks automatically during software delivery.

A secure pipeline might include:

```mermaid
flowchart TD
    A[Source Code] --> B[Secret Scanning]
    B --> C[SAST]
    C --> D[Dependency Scanning]
    D --> E[Build]
    E --> F[Container Image Scanning]
    F --> G[Security Tests]
    G --> H[Artifact Verification]
    H --> I[Deployment Approval]
    I --> J[Production]
```

Pipeline security controls should include:

* Protected source repositories.
* Restricted pipeline permissions.
* Secure build environments.
* Dependency verification.
* Secret protection.
* Artifact integrity checks.
* Deployment authorization.
* Security audit logs.

Security gates should be designed around risk severity and operational requirements so that teams can prioritize meaningful vulnerabilities.

# 🗁 Identity and Access Management

Identity and Access Management (IAM) controls who or what can access infrastructure and application resources.

IAM is important for:

* Cloud infrastructure.
* Kubernetes clusters.
* CI/CD systems.
* Container registries.
* Source-code repositories.
* Production servers.
* Monitoring platforms.

Important IAM principles:

**Least Privilege**

Grant only the permissions required to perform a task.

**Role-Based Access Control**

Assign permissions through predefined roles.

**Multi-Factor Authentication**

Require additional verification beyond a password.

**Short-Lived Credentials**

Use temporary credentials when supported instead of permanent access keys.

**Separation of Duties**

Ensure critical operations are not controlled by a single unrestricted identity.

# 🗁 Network Security

Network security protects communication between infrastructure components.

Common controls include:

* Firewalls.
* Security groups.
* Network segmentation.
* Private subnets.
* VPN connections.
* Network access control lists.
* Web Application Firewalls.
* Intrusion detection and prevention.

A simplified secure network architecture:

```mermaid
flowchart TD
    I[Internet] --> WAF[Web Application Firewall]
    WAF --> FW[Public Firewall]
    FW --> LB[Load Balancer]
    LB --> APP[Private Application Network]
    APP --> DB[Restricted Database Network]
    M[Management Network] --> APP
    M --> DB
```

Only required communication paths should be permitted between network segments.

# 🗁 Secrets Management

Secrets are sensitive values used to authenticate or authorize access to systems.

Examples include:

* API keys.
* Database passwords.
* SSH private keys.
* TLS private keys.
* Cloud access credentials.
* Signing keys.
* OAuth client secrets.

Secrets should not be committed to source control or embedded directly into container images.

Recommended practices:

* Use a dedicated secrets manager.
* Restrict secret access.
* Encrypt secrets at rest and in transit.
* Rotate credentials regularly.
* Audit secret access.
* Use temporary credentials where possible.
* Prevent secrets from appearing in logs.

# 🗁 Container Security

Container security protects container images, runtime environments, and container infrastructure.

Important practices include:

* Use trusted base images.
* Pin image versions or digests.
* Scan images for vulnerabilities.
* Run containers as non-root users where possible.
* Minimize installed packages.
* Restrict container capabilities.
* Use read-only filesystems when practical.
* Avoid privileged containers.
* Protect container runtime access.
* Apply network policies.

A container image should contain only the software and files required by the application.

# 🗁 Kubernetes Security

Kubernetes security covers cluster access, workload isolation, network communication, and runtime protection.

Important controls include:

* Role-Based Access Control.
* Service account restrictions.
* Pod Security Standards.
* Network Policies.
* Secret protection.
* Admission policies.
* API server access restrictions.
* Image verification.
* Audit logging.
* Node security.

Kubernetes security should be applied across the control plane, worker nodes, workloads, and surrounding infrastructure.

# 🗁 Infrastructure Security

Infrastructure security protects the underlying computing environment.

It includes:

* Operating-system hardening.
* Secure server configurations.
* Patch management.
* SSH access control.
* Firewall configuration.
* Disk encryption.
* Backup protection.
* Monitoring.
* Vulnerability management.

Infrastructure configurations should be maintained through controlled automation and reviewed regularly.

# 🗁 Vulnerability Management

Vulnerability management is the continuous process of identifying, evaluating, prioritizing, and remediating security weaknesses.

A typical workflow:

```mermaid
flowchart TD
    A[Discover Assets] --> B[Scan for Vulnerabilities]
    B --> C[Evaluate Findings]
    C --> D[Prioritize Risk]
    D --> E[Remediate]
    E --> F[Rescan and Verify]
    F --> G[Report Results]
```

Risk prioritization should consider:

* Vulnerability severity.
* Exploit availability.
* Internet exposure.
* Asset importance.
* Business impact.
* Existing compensating controls.

CVSS is commonly used to communicate technical vulnerability severity, but a CVSS score alone does not determine the organization's actual business risk.

# 🗁 Security Monitoring

Security monitoring collects and analyzes information to identify suspicious activities and potential attacks.

Important monitoring sources include:

* Authentication logs.
* Application logs.
* Firewall logs.
* Operating-system logs.
* Cloud audit logs.
* Kubernetes audit logs.
* CI/CD execution logs.
* Network traffic information.

Monitoring systems can detect:

* Repeated authentication failures.
* Unexpected privilege escalation.
* Unauthorized infrastructure changes.
* Suspicious network connections.
* Unusual deployment activity.
* Access from unexpected locations.

Security monitoring should integrate with alerting and incident-response processes.

# 🗁 Security Incident Response

Incident response is the structured process of handling security incidents.

A common lifecycle includes:

```mermaid
flowchart TD
    P[Preparation] --> D[Detection]
    D --> A[Analysis]
    A --> C[Containment]
    C --> E[Eradication]
    E --> R[Recovery]
    R --> L[Lessons Learned]
    L --> P
```

The objective is to reduce impact, restore secure operations, and prevent similar incidents.

Incident response should define:

* Responsibilities.
* Escalation procedures.
* Communication channels.
* Evidence handling.
* Recovery procedures.
* Post-incident reviews.

# 🗁 Compliance and Security Standards

DevOps environments may need to follow organizational, industry, or regulatory security requirements.

Common frameworks and standards include:

* ISO/IEC 27001.
* SOC 2.
* NIST Cybersecurity Framework.
* CIS Critical Security Controls.
* PCI DSS.
* OWASP Application Security Verification Standard.

Compliance requirements depend on the organization's industry, customers, geography, and data-processing activities.

Security automation can help collect evidence, enforce policies, and demonstrate control effectiveness.

# 🗁 DevSecOps Best Practices

* Integrate security checks early in development.
* Apply least-privilege access across all environments.
* Automate source-code and dependency scanning.
* Scan container images before deployment.
* Protect CI/CD credentials.
* Use dedicated secrets-management systems.
* Review infrastructure configurations.
* Enforce network segmentation.
* Maintain secure base images.
* Monitor production environments continuously.
* Prioritize vulnerabilities based on actual risk.
* Maintain incident-response procedures.
* Perform regular security reviews.
* Educate developers and operations engineers.
* Document security requirements and exceptions.

# 🗁 Practical DevOps Security Checklist

**Development**

* [ ] Secure coding practices are documented.
* [ ] Source-code scanning is enabled.
* [ ] Dependency scanning is enabled.
* [ ] Secrets are excluded from source control.
* [ ] Code reviews include security considerations.

**CI/CD**

* [ ] Pipeline permissions follow least privilege.
* [ ] Build environments are protected.
* [ ] Credentials are stored securely.
* [ ] Artifacts are verified before deployment.
* [ ] Security findings are reviewed.

**Infrastructure**

* [ ] Servers use secure configurations.
* [ ] Administrative access is restricted.
* [ ] Network segmentation is implemented.
* [ ] Security patches are applied.
* [ ] Infrastructure changes are controlled.

**Containers and Kubernetes**

* [ ] Images are scanned.
* [ ] Containers avoid unnecessary privileges.
* [ ] Kubernetes RBAC is configured.
* [ ] Network Policies are applied where required.
* [ ] Workload security settings are reviewed.

**Operations**

* [ ] Security monitoring is enabled.
* [ ] Vulnerabilities are tracked.
* [ ] Incident-response procedures are documented.
* [ ] Backups are protected.
* [ ] Security reviews are performed regularly.

# 🗁 Key Takeaways

* DevOps Security integrates security into the software delivery lifecycle.
* DevSecOps makes security a shared responsibility.
* Threat modeling identifies potential attacks before deployment.
* SAST, DAST, SCA, and infrastructure scanning detect different security problems.
* CI/CD pipelines should enforce security controls automatically.
* IAM and least privilege protect access to infrastructure.
* Network segmentation reduces unnecessary communication.
* Secrets must be protected throughout their lifecycle.
* Container and Kubernetes security require controls at multiple layers.
* Vulnerability management prioritizes and remediates weaknesses.
* Security monitoring and incident response protect production environments.
* Continuous security improvement is essential for reliable DevOps operations.

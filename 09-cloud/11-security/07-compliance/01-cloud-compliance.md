# Cloud Compliance

Cloud compliance is the practice of ensuring that cloud infrastructure, applications, data, and operational processes follow applicable laws, regulations, contractual obligations, and security standards.

Organizations use cloud platforms to store sensitive information, process transactions, host applications, and operate critical business systems. These activities may be subject to regulatory and industry requirements.

Cloud compliance establishes controls and evidence to demonstrate that an organization's cloud environment meets its obligations.

Common compliance frameworks and regulations include:

* ISO/IEC 27001.
* SOC 2.
* PCI DSS.
* HIPAA.
* GDPR.
* NIST Cybersecurity Framework.
* CIS Benchmarks.
* NIST SP 800-53.

Compliance requirements depend on the organization's industry, location, customers, data, and business activities.

Using a certified cloud provider does not automatically make every customer workload compliant. The organization must configure, operate, and monitor its own environment according to applicable requirements.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What cloud compliance means.
* Why compliance matters in cloud environments.
* The difference between laws, regulations, standards, and frameworks.
* The cloud shared responsibility model.
* Common cloud compliance frameworks.
* Data privacy and residency requirements.
* Compliance controls and evidence.
* Cloud governance and risk management.
* Continuous compliance monitoring.
* AWS, Azure, and Google Cloud compliance capabilities.
* Compliance auditing and reporting.
* How to build a practical cloud compliance program.

# 🗁 What Is Cloud Compliance?

Cloud compliance means operating cloud resources according to defined legal, regulatory, contractual, and organizational requirements.

It includes:

* Protecting sensitive information.
* Restricting unauthorized access.
* Encrypting data where required.
* Maintaining security logs.
* Managing vulnerabilities.
* Controlling infrastructure changes.
* Protecting backups.
* Enforcing retention and deletion requirements.
* Monitoring security controls.
* Maintaining audit evidence.

Example:

A financial organization operating a cloud-hosted payment application may need to demonstrate that:

* Cardholder data is protected.
* Access is restricted to authorized personnel.
* Network boundaries are controlled.
* Security events are monitored.
* Vulnerabilities are managed.
* Changes are approved and recorded.
* Evidence is available for audits.

# 🗁 Why Cloud Compliance Matters

**Legal obligations**

Organizations may be legally required to protect personal, financial, healthcare, or other regulated information.

**Customer trust**

Customers expect organizations to protect the information they provide.

**Risk reduction**

Compliance controls reduce the likelihood and impact of security incidents.

**Business requirements**

Enterprise customers and business partners may require specific certifications or independent audit reports.

**Operational consistency**

Documented controls establish repeatable security and governance processes.

**Audit readiness**

Maintained evidence reduces the effort required to demonstrate that controls are operating effectively.

# 🗁 Compliance Terminology

Understanding compliance terminology helps distinguish different types of requirements.

| Term | Meaning | Example |
|---|---|---|
| Law | Legally binding requirement | Applicable data protection legislation |
| Regulation | Rules established by a regulatory authority | Financial-sector regulations |
| Standard | Published requirements or specifications | ISO/IEC 27001 |
| Framework | Structured guidance for managing risk and controls | NIST CSF |
| Certification | Formal confirmation against defined criteria | ISO/IEC 27001 certification |
| Attestation | Independent statement about specified controls | SOC 2 report |
| Audit | Systematic examination of evidence and controls | Security compliance audit |
| Control | Safeguard used to meet a requirement | MFA enforcement |
| Evidence | Information demonstrating control operation | Authentication logs |

A framework is not necessarily a law, and certification does not automatically establish compliance with every applicable regulation.

# 🗁 Cloud Shared Responsibility and Compliance

Cloud compliance responsibilities are divided between the cloud provider and the customer.

The exact boundary depends on the cloud service model and contract.

```mermaid
flowchart TD
    Provider[Cloud Provider]
    Customer[Cloud Customer]

    subgraph ProviderScope[Provider Responsibilities]
        Physical[Physical Data Centers]
        Hardware[Physical Hardware]
        Core[Core Cloud Infrastructure]
        Managed[Managed Service Components]
    end

    subgraph CustomerScope[Customer Responsibilities]
        Identity[Identity and Access]
        Data[Data Classification and Protection]
        Config[Resource Configuration]
        Workload[Application and Workload Security]
        Governance[Compliance Governance]
    end

    Provider --> ProviderScope
    Customer --> CustomerScope
```

# 🗁 Infrastructure as a Service

In Infrastructure as a Service (IaaS), the provider manages the physical infrastructure and virtualization platform.

The customer generally manages:

* Operating systems.
* Applications.
* Identity and access.
* Network configuration.
* Data protection.
* Workload security.

# 🗁 Platform as a Service

In Platform as a Service (PaaS), the provider manages additional platform components.

The customer remains responsible for areas such as:

* Application configuration.
* Data protection.
* Identity and access.
* Application security.
* Service configuration.
* Business-specific compliance controls.

# 🗁 Software as a Service

In Software as a Service (SaaS), the provider manages most of the application infrastructure and platform.

The customer remains responsible for areas such as:

* User access.
* Identity lifecycle.
* Data classification.
* Information sharing.
* Tenant configuration.
* Appropriate use of the service.

The provider's contractual and compliance commitments should be reviewed for each service.

# 🗁 Major Cloud Compliance Frameworks

# 🗁 ISO/IEC 27001

ISO/IEC 27001 specifies requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

An ISMS provides a structured approach to managing information security risks.

Core concepts include:

* Information security policy.
* Risk assessment.
* Risk treatment.
* Security objectives.
* Defined responsibilities.
* Operational controls.
* Internal audits.
* Management reviews.
* Continual improvement.

Organizations pursuing certification must establish an ISMS within a defined scope and undergo an independent certification audit.

Cloud compliance programs may use ISO/IEC 27001 as a foundation for security governance.

# 🗁 SOC 2

SOC 2 is an attestation framework developed by the American Institute of Certified Public Accountants (AICPA).

It evaluates controls relevant to one or more Trust Services Criteria:

* Security.
* Availability.
* Processing Integrity.
* Confidentiality.
* Privacy.

SOC 2 reports are commonly used by technology and service organizations to demonstrate how relevant controls are designed and operated.

**SOC 2 Type I**

Evaluates the design of controls at a specified point in time.

**SOC 2 Type II**

Evaluates control design and operating effectiveness over a defined review period.

A SOC 2 report is an attestation report, not a universal certification that guarantees an organization is secure.

# 🗁 PCI DSS

The Payment Card Industry Data Security Standard (PCI DSS) establishes security requirements for environments that store, process, or transmit payment card account data, and for systems that can affect the security of the cardholder data environment.

Important control areas include:

* Network security.
* Secure configuration.
* Protection of stored account data.
* Encryption during transmission.
* Vulnerability management.
* Access control.
* Authentication.
* Logging and monitoring.
* Security testing.
* Security governance.

Organizations should determine their applicable PCI DSS scope and validation requirements with appropriate payment industry guidance.

# 🗁 HIPAA

The Health Insurance Portability and Accountability Act (HIPAA) establishes requirements concerning protected health information in the United States.

Relevant HIPAA rules include:

* Privacy Rule.
* Security Rule.
* Breach Notification Rule.

Cloud workloads handling electronic protected health information (ePHI) require appropriate administrative, physical, and technical safeguards.

Organizations should assess:

* Access control.
* Audit controls.
* Integrity protections.
* Transmission security.
* Risk analysis.
* Business associate arrangements.
* Incident response.
* Workforce procedures.

A cloud provider's healthcare-related compliance commitments do not independently make a customer's application HIPAA compliant.

# 🗁 GDPR

The General Data Protection Regulation (GDPR) is a European Union regulation concerning personal data protection and privacy.

Important principles include:

* Lawfulness, fairness, and transparency.
* Purpose limitation.
* Data minimization.
* Accuracy.
* Storage limitation.
* Integrity and confidentiality.
* Accountability.

Cloud architecture should consider:

* Personal data inventory.
* Data processing purposes.
* Lawful basis.
* Data subject rights.
* Data retention.
* Processor agreements.
* International data transfers.
* Breach notification obligations.
* Privacy by design.

Organizations should assess GDPR applicability based on their processing activities and legal obligations.

# 🗁 NIST Cybersecurity Framework

The NIST Cybersecurity Framework (CSF) provides guidance for managing cybersecurity risk.

Its six functions in CSF 2.0 are:

* Govern.
* Identify.
* Protect.
* Detect.
* Respond.
* Recover.

```mermaid
flowchart TD
    Govern[Govern]
    Identify[Identify]
    Protect[Protect]
    Detect[Detect]
    Respond[Respond]
    Recover[Recover]

    Govern --> Identify
    Govern --> Protect
    Govern --> Detect
    Govern --> Respond
    Govern --> Recover

    Identify --> Protect
    Protect --> Detect
    Detect --> Respond
    Respond --> Recover
    Recover --> Identify
```

The framework helps organizations organize cybersecurity activities and communicate risk management priorities.

It is not itself a certification scheme.

# 🗁 CIS Benchmarks

The Center for Internet Security (CIS) publishes security configuration recommendations known as CIS Benchmarks.

Benchmarks cover areas such as:

* Cloud provider configurations.
* Operating systems.
* Databases.
* Containers.
* Kubernetes.
* Network devices.
* Web servers.

Examples of cloud-related benchmark topics include:

* IAM configuration.
* Logging.
* Network exposure.
* Storage permissions.
* Encryption.
* Security monitoring.

CIS Benchmark recommendations should be evaluated against workload requirements. Applying every recommendation without considering architecture may cause compatibility or operational issues.

# 🗁 Compliance Control Categories

A compliance program usually combines several control categories.

# 🗁 Administrative Controls

Administrative controls define policies, processes, responsibilities, and governance.

Examples:

* Security policies.
* Risk assessment.
* Employee security training.
* Vendor management.
* Incident response plans.
* Change management.
* Access review procedures.
* Business continuity planning.

# 🗁 Technical Controls

Technical controls use technology to enforce security requirements.

Examples:

* MFA.
* Role-based access control.
* Encryption.
* Firewalls.
* Security monitoring.
* Vulnerability scanning.
* Endpoint protection.
* Backup automation.
* Data loss prevention.

# 🗁 Physical Controls

Physical controls protect facilities, hardware, and physical access.

Examples:

* Data center access restrictions.
* Surveillance systems.
* Environmental controls.
* Hardware disposal processes.
* Physical security monitoring.

Cloud customers should review the provider's relevant assurance reports and contractual commitments for provider-managed physical controls.

# 🗁 Preventive, Detective, and Corrective Controls

| Control Type | Purpose | Example |
|---|---|---|
| Preventive | Stop unwanted activity | MFA and network restrictions |
| Detective | Identify unwanted activity | Audit logging and alerts |
| Corrective | Restore an acceptable state | Configuration remediation |
| Deterrent | Discourage unwanted behavior | Security policies and enforcement |
| Compensating | Provide alternative protection | Additional monitoring when a primary control is unavailable |

A mature compliance program uses multiple control types rather than relying on a single safeguard.

# 🗁 Compliance Mapping

Compliance mapping connects requirements from different frameworks to common organizational controls.

For example, one MFA control may contribute to several framework requirements.

| Organizational Control | ISO 27001 | SOC 2 | PCI DSS | NIST CSF |
|---|---|---|---|---|
| MFA for privileged users | Access control | Logical access | Authentication requirements | Protect |
| Centralized logging | Monitoring | Security monitoring | Logging requirements | Detect |
| Encryption | Cryptographic controls | Confidentiality | Data protection | Protect |
| Vulnerability management | Technical vulnerability management | Risk management | Vulnerability management | Protect |
| Incident response | Incident management | Incident response | Incident response | Respond |

This table is illustrative. Actual mappings require review of the applicable framework version, scope, control wording, and assessment criteria.

# 🗁 Compliance Management Lifecycle

Compliance is an ongoing management process.

```mermaid
flowchart TD
    Scope[Define Compliance Scope]
    Identify[Identify Requirements]
    Assess[Assess Risks and Gaps]
    Design[Design Controls]
    Implement[Implement Controls]
    Collect[Collect Evidence]
    Monitor[Monitor Compliance]
    Audit[Perform Internal and External Audits]
    Improve[Remediate and Improve]

    Scope --> Identify
    Identify --> Assess
    Assess --> Design
    Design --> Implement
    Implement --> Collect
    Collect --> Monitor
    Monitor --> Audit
    Audit --> Improve
    Improve --> Assess
```

# 🗁 Define Compliance Scope

The first step is to identify which systems, data, people, and processes are included.

Scope may include:

* Cloud accounts.
* Subscriptions.
* Projects.
* Applications.
* Databases.
* Storage resources.
* Employees.
* Contractors.
* Third-party services.
* Business processes.

An incorrect scope can lead to incomplete controls and inaccurate compliance claims.

# 🗁 Identify Applicable Requirements

Identify requirements from:

* Applicable laws.
* Industry regulations.
* Customer contracts.
* Security frameworks.
* Internal policies.
* Data protection obligations.
* Cloud provider agreements.

Maintain a requirement register that identifies the source, applicability, owner, and evidence needed for each requirement.

# 🗁 Perform a Gap Assessment

A gap assessment compares the current environment with required controls.

Example:

| Requirement | Current State | Gap | Required Action |
|---|---|---|---|
| MFA for privileged accounts | Partially enabled | Some accounts excluded | Enforce MFA |
| Centralized audit logging | Enabled in production only | Development missing | Extend log collection |
| Storage encryption | Mixed configuration | Some resources unverified | Validate and remediate |
| Access review | Informal process | No recurring review | Establish review schedule |
| Backup testing | Backups configured | Recovery not tested | Perform restore tests |

Prioritize remediation based on risk and compliance obligations.

# 🗁 Implement Compliance Controls

Controls should be implemented through repeatable processes.

Examples:

* Identity policies.
* Encryption policies.
* Network security rules.
* Logging configuration.
* Backup policies.
* Vulnerability management.
* Secure deployment pipelines.
* Change approval workflows.

Infrastructure as Code can help standardize control implementation across environments.

# 🗁 Collect Compliance Evidence

Evidence demonstrates that a control exists and operates as intended.

Examples:

* IAM policy exports.
* MFA configuration reports.
* Cloud audit logs.
* Encryption settings.
* Vulnerability scan results.
* Backup and restore test records.
* Access review approvals.
* Change management tickets.
* Incident response records.
* Training completion records.

Evidence should be accurate, relevant, time-bound, and protected from unauthorized modification.

# 🗁 Continuous Compliance Monitoring

Traditional audits examine controls at defined intervals.

Cloud environments change frequently, so organizations should continuously monitor important controls.

Examples:

* Public storage exposure.
* Unencrypted resources.
* Excessive IAM permissions.
* Missing audit logging.
* Unrestricted network access.
* Unsupported software.
* Missing backups.
* Configuration drift.

Continuous monitoring helps identify deviations before the next formal audit.

# 🗁 Data Residency and Data Sovereignty

Data residency concerns where data is physically stored or processed.

Data sovereignty concerns the laws and jurisdiction that may apply to data because of its location, ownership, processing, or legal context.

These concepts are related but not identical.

Cloud architecture should consider:

* Data storage region.
* Backup region.
* Replication destination.
* Disaster recovery location.
* Data processing location.
* Support access arrangements.
* International transfer requirements.
* Applicable contractual restrictions.

Selecting a cloud region alone does not necessarily guarantee that all related processing and support operations remain within that jurisdiction.

# 🗁 Data Privacy and Protection

Privacy controls should be integrated into cloud architecture.

Important practices include:

* Collect only necessary personal information.
* Define legitimate processing purposes.
* Restrict access to personal data.
* Apply encryption where appropriate.
* Use masking or pseudonymization where suitable.
* Establish retention periods.
* Support deletion requirements.
* Protect data transfers.
* Monitor access to sensitive records.

# 🗁 Data Retention and Secure Deletion

Compliance programs should define how long data must be retained and when it should be deleted.

Retention policies should cover:

* Primary storage.
* Replicas.
* Backups.
* Snapshots.
* Log archives.
* Exported datasets.
* Temporary files.
* Test environments.

Secure deletion can be complicated in distributed cloud systems because data may exist in backups, replicas, and provider-managed storage layers.

Use documented service deletion procedures and understand the provider's retention and recovery behavior.

# 🗁 Third-Party and Cloud Provider Compliance

Organizations should evaluate cloud providers and other vendors before processing sensitive information.

Review:

* Independent assurance reports.
* Security certifications.
* Service-specific compliance coverage.
* Data processing agreements.
* Data residency options.
* Subprocessor information.
* Incident notification commitments.
* Data deletion procedures.
* Business continuity capabilities.
* Contractual security obligations.

A provider's compliance status should be evaluated for the specific service, region, and intended workload.

# 🗁 AWS Compliance Capabilities

AWS provides compliance-related resources and security services.

Important resources and services include:

* AWS Artifact.
* AWS Config.
* AWS Audit Manager.
* AWS Security Hub.
* AWS CloudTrail.
* AWS Control Tower.
* AWS Organizations.

# 🗁 AWS Artifact

AWS Artifact provides access to supported AWS compliance reports and agreements.

Organizations can use it to review provider assurance documentation.

Common activities include:

* Reviewing compliance reports.
* Accessing supported certifications.
* Reviewing agreements.
* Sharing relevant reports with authorized auditors.

AWS Artifact reports describe provider controls and should be evaluated alongside customer responsibilities.

# 🗁 AWS Config

AWS Config records resource configuration changes and supports compliance evaluation through rules and conformance packs.

Example:

```bash
aws configservice describe-compliance-by-config-rule
```

List configuration recorders:

```bash
aws configservice describe-configuration-recorders
```

AWS Config can help detect configuration drift and noncompliant resources.

# 🗁 AWS Audit Manager

AWS Audit Manager helps collect and organize evidence for supported compliance assessments.

It can help teams:

* Define assessment scopes.
* Map controls to frameworks.
* Collect evidence from supported sources.
* Review evidence.
* Generate assessment reports.

Evidence collection does not automatically prove that all applicable requirements have been satisfied. Organizations still need to validate control operation and assessment scope.

# 🗁 AWS Security Hub

AWS Security Hub centralizes supported security findings and security posture information.

It can help monitor:

* Security misconfigurations.
* Compliance-related control findings.
* Security standards.
* Findings from integrated AWS services.

Use it alongside AWS Config, CloudTrail, and other controls to support continuous monitoring.

# 🗁 Azure Compliance Capabilities

Azure provides compliance and governance capabilities through several services.

Important resources include:

* Microsoft Service Trust Portal.
* Microsoft Purview.
* Azure Policy.
* Microsoft Defender for Cloud.
* Microsoft Sentinel.
* Microsoft Entra ID.
* Azure Monitor.

# 🗁 Microsoft Service Trust Portal

Microsoft Service Trust Portal provides information about Microsoft's security, privacy, and compliance practices.

Organizations can review available documentation such as:

* Compliance reports.
* Certifications.
* Audit documentation.
* Privacy information.
* Security guidance.

Review the scope and service coverage of each document before using it as audit evidence.

# 🗁 Azure Policy

Azure Policy evaluates resources against defined organizational rules.

It can help enforce requirements such as:

* Allowed resource locations.
* Required tags.
* Approved resource types.
* Encryption-related configuration.
* Network restrictions.
* Diagnostic settings.

List policy assignments:

```bash
az policy assignment list \
  --output table
```

List policy definitions:

```bash
az policy definition list \
  --output table
```

Inspect compliance states through the Azure portal or supported policy compliance commands and APIs.

# 🗁 Microsoft Defender for Cloud

Microsoft Defender for Cloud provides security posture management and workload protection capabilities.

Its capabilities can support compliance monitoring through:

* Security recommendations.
* Regulatory compliance dashboards.
* Vulnerability findings.
* Security alerts.
* Resource configuration assessments.

Compliance dashboards provide assessment information, not automatic legal certification.

# 🗁 Microsoft Purview

Microsoft Purview provides data governance and data management capabilities.

Depending on the selected services and configuration, it can support:

* Data discovery.
* Data classification.
* Data cataloging.
* Data lineage.
* Data governance.
* Data protection and compliance workflows.

Use it to improve visibility into organizational data and governance responsibilities.

# 🗁 Google Cloud Compliance Capabilities

Google Cloud provides compliance resources and security services.

Important services include:

* Compliance Reports Manager.
* Security Command Center.
* Organization Policy.
* Cloud Audit Logs.
* Cloud Logging.
* Cloud Asset Inventory.
* Sensitive Data Protection.

# 🗁 Google Cloud Compliance Reports

Google Cloud provides compliance documentation and assurance information for supported services.

Organizations can review provider documentation to understand:

* Available certifications.
* Independent audit reports.
* Security controls.
* Privacy practices.
* Service coverage.

Provider documentation should be mapped to the customer's own compliance requirements.

# 🗁 Organization Policy

Google Cloud Organization Policy helps enforce governance constraints across an organization.

Example:

```bash
gcloud org-policies list \
  --organization=<organization-id>
```

Organization policies can restrict selected resource configurations and reduce policy violations.

The available constraints and enforcement behavior depend on the organization policy configuration and supported resource types.

# 🗁 Security Command Center

Security Command Center helps identify security posture issues and supported threats.

It can support continuous compliance activities by identifying:

* Misconfigured resources.
* Exposed assets.
* Vulnerability findings.
* Security risks.
* Policy-related issues.

Findings should be reviewed against the applicable organizational control requirements.

# 🗁 Sensitive Data Protection

Google Cloud Sensitive Data Protection provides capabilities for discovering and inspecting sensitive data.

It can support:

* Data discovery.
* Sensitive information inspection.
* Classification.
* De-identification.
* Data loss prevention workflows.

The appropriate use depends on the data type, processing requirements, and privacy obligations.

# 🗁 Compliance as Code

Compliance as Code expresses security and governance requirements as machine-readable policies and automated checks.

Examples include:

* Terraform policy validation.
* Cloud organization policies.
* Azure Policy.
* AWS Config rules.
* Open Policy Agent.
* Checkov.
* Conftest.

Example Terraform policy concept:

```hcl
resource "aws_s3_bucket_server_side_encryption_configuration" "example" {
  bucket = aws_s3_bucket.example.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

This configuration demonstrates an S3 default server-side encryption setting. Production policies should account for the organization's required encryption model, including customer-managed keys where necessary.

Compliance checks can run during CI/CD:

```mermaid
flowchart TD
    Developer[Developer]
    Code[Infrastructure Code]
    Scan[Policy and Security Checks]
    Decision{Compliant?}
    Deploy[Deploy Infrastructure]
    Block[Block Deployment]
    Monitor[Continuous Monitoring]
    Evidence[Compliance Evidence]

    Developer --> Code
    Code --> Scan
    Scan --> Decision
    Decision -->|Yes| Deploy
    Decision -->|No| Block
    Deploy --> Monitor
    Monitor --> Evidence
```

# 🗁 Infrastructure Compliance Checklist

A cloud infrastructure compliance checklist may include:

**Identity and access**

* MFA enabled for privileged identities.
* Least-privilege access applied.
* Service identities controlled.
* Access reviews performed.
* Privileged operations audited.

**Network security**

* Public exposure reviewed.
* Firewall rules restricted.
* Network segmentation implemented.
* Administrative access protected.
* Network activity monitored.

**Data protection**

* Sensitive data classified.
* Encryption configuration verified.
* Key access restricted.
* Backup protection implemented.
* Retention and deletion policies defined.

**Logging and monitoring**

* Audit logging enabled.
* Logs centralized.
* Log retention configured.
* Security alerts configured.
* Logging changes monitored.

**Infrastructure management**

* Secure configuration baselines defined.
* Vulnerability management established.
* Changes recorded.
* Approved deployment processes used.
* Configuration drift monitored.

# 🗁 Common Cloud Compliance Mistakes

**Assuming provider certification guarantees customer compliance**

Provider certifications cover defined services and control scopes. Customer responsibilities remain.

**Ignoring service-specific scope**

A provider's general compliance statement may not apply to every service, feature, or region.

**Treating compliance as a one-time activity**

Cloud resources change continuously. Compliance must be monitored.

**Collecting incomplete evidence**

A policy document alone does not prove that a control operates effectively.

**Ignoring data residency**

Storage, replication, backups, and processing locations may have different implications.

**Using security tools without governance**

Tools do not replace ownership, policies, procedures, and accountability.

**Failing to manage third-party services**

External integrations may introduce additional data processing and compliance obligations.

**Applying controls without business context**

Controls must satisfy requirements while preserving availability and legitimate business operations.

**Ignoring exceptions**

Exceptions should have documented owners, approvals, compensating controls, and review dates.

# 🗁 Troubleshooting Cloud Compliance

| Problem | Possible Cause | Resolution |
|---|---|---|
| Resource marked noncompliant | Configuration violates policy | Inspect the specific control and remediate |
| Missing audit evidence | Logging or collection not configured | Enable required collection and evidence sources |
| Conflicting policy requirements | Multiple frameworks or organizational rules | Map requirements and resolve conflicts |
| Unexpected data residency finding | Replication or backup region differs | Review all data locations |
| Provider report does not cover service | Service outside report scope | Verify service-specific coverage |
| Compliance dashboard shows gaps | Missing configuration or unsupported resource | Review assessment details |
| Audit evidence is outdated | Collection schedule insufficient | Establish recurring evidence collection |
| Policy deployment blocked | Constraint conflicts with workload | Review exception process and approved alternatives |
| Retention requirement not met | Incorrect lifecycle configuration | Update retention and archive policies |
| Control ownership unclear | Governance responsibilities not defined | Assign control owners and accountability |

# 🗁 Practical Lab: Build a Cloud Compliance Matrix

**Objective**

Create a compliance matrix for a cloud-hosted application.

Assume the application contains:

* User accounts.
* Customer records.
* A managed database.
* Object storage.
* Public APIs.
* Production virtual machines.
* Centralized logging.

Create a matrix:

| Control ID | Control Area | Requirement | Implementation | Evidence | Owner |
|---|---|---|---|---|---|
| IAM-01 | Identity | MFA for privileged users | IAM policy | MFA report | Security |
| IAM-02 | Access | Least privilege | Role policies | Access review | Cloud team |
| DATA-01 | Encryption | Protect stored data | Storage encryption | Resource configuration | Cloud team |
| LOG-01 | Monitoring | Record administrative activity | Audit logging | Audit log records | Security |
| NET-01 | Network | Restrict public exposure | Firewall rules | Network configuration | Network team |
| BAK-01 | Recovery | Maintain protected backups | Backup policy | Backup and restore records | Operations |

Tasks:

1. Identify the applicable compliance requirements.
2. Define the application scope.
3. Map each requirement to one or more controls.
4. Assign control owners.
5. Identify evidence sources.
6. Define assessment frequency.
7. Record implementation gaps.
8. Prioritize remediation.
9. Establish continuous monitoring.

# 🗁 Practical Lab: Audit AWS Resource Compliance

**Objective**

Inspect AWS configuration and identify resources that require compliance review.

**Step 1: Review AWS Config recorders**

```bash
aws configservice describe-configuration-recorders
```

**Step 2: Review compliance results**

```bash
aws configservice describe-compliance-by-config-rule
```

**Step 3: Review Security Hub findings**

```bash
aws securityhub get-findings \
  --max-results 20
```

**Step 4: Review CloudTrail configuration**

```bash
aws cloudtrail describe-trails
```

**Step 5: Document findings**

For each finding, record:

* Resource.
* Control requirement.
* Current configuration.
* Risk.
* Remediation action.
* Owner.
* Evidence.

# 🗁 Practical Lab: Azure Policy Compliance Review

**Objective**

Review policy assignments and resource compliance.

**Step 1: List policy assignments**

```bash
az policy assignment list \
  --output table
```

**Step 2: List policy definitions**

```bash
az policy definition list \
  --output table
```

**Step 3: Inspect compliance results**

Use the Azure portal or supported Azure Policy compliance interfaces to review:

* Compliant resources.
* Noncompliant resources.
* Exempt resources.
* Evaluation timestamps.
* Policy details.

**Step 4: Remediate**

Apply the required configuration or use a documented exception process.

**Step 5: Verify**

Re-evaluate compliance and retain evidence of the result.

# 🗁 Practical Lab: Google Cloud Organization Policy Review

**Objective**

Inspect organization-level governance constraints.

**Step 1: List organization policies**

```bash
gcloud org-policies list \
  --organization=<organization-id>
```

**Step 2: Review asset inventory**

```bash
gcloud asset search-all-resources \
  --scope=organizations/<organization-id>
```

**Step 3: Review security findings**

Use Security Command Center to inspect available findings and affected resources.

**Step 4: Map findings**

Associate each relevant finding with an organizational compliance control.

**Step 5: Document remediation**

Record the resource, control, owner, corrective action, and verification evidence.

# 🗁 Cloud Compliance Checklist

* [ ] Applicable laws and regulations identified.
* [ ] Compliance scope documented.
* [ ] Cloud provider responsibilities reviewed.
* [ ] Customer responsibilities assigned.
* [ ] Compliance framework requirements mapped.
* [ ] Risk assessment performed.
* [ ] Security controls implemented.
* [ ] Data classification established.
* [ ] Data residency requirements reviewed.
* [ ] Encryption requirements verified.
* [ ] IAM and access reviews performed.
* [ ] Security logging enabled.
* [ ] Retention policies configured.
* [ ] Backup and recovery requirements documented.
* [ ] Vulnerability management established.
* [ ] Third-party providers assessed.
* [ ] Compliance evidence collected.
* [ ] Continuous monitoring configured.
* [ ] Internal audits scheduled.
* [ ] Findings and exceptions tracked.
* [ ] Remediation actions assigned.
* [ ] Management reviews performed.

# 🗁 Knowledge Check

1. What is cloud compliance?
2. Why does provider certification not guarantee customer compliance?
3. What is the shared responsibility model?
4. How do laws, regulations, standards, and frameworks differ?
5. What is an Information Security Management System?
6. How do SOC 2 Type I and Type II differ?
7. What does PCI DSS protect?
8. What is the purpose of GDPR?
9. What are the six functions of NIST CSF 2.0?
10. What are CIS Benchmarks?
11. What is the difference between administrative and technical controls?
12. What is compliance mapping?
13. Why is continuous compliance monitoring important?
14. How do data residency and data sovereignty differ?
15. What is compliance evidence?
16. What is the purpose of AWS Artifact?
17. How does Azure Policy support governance?
18. What is the purpose of Google Cloud Organization Policy?
19. What is Compliance as Code?
20. Why should compliance exceptions be documented and reviewed?

# 🗁 Summary

Cloud compliance ensures that cloud infrastructure, applications, data, and processes meet applicable legal, regulatory, contractual, and organizational requirements.

A successful compliance program combines governance, risk assessment, technical controls, evidence collection, continuous monitoring, auditing, and remediation.

Frameworks such as ISO/IEC 27001, SOC 2, PCI DSS, HIPAA, GDPR, NIST CSF, and CIS Benchmarks provide different forms of guidance and requirements.

AWS Artifact, AWS Config, Azure Policy, Microsoft Defender for Cloud, Google Cloud Organization Policy, and Security Command Center can support compliance management and monitoring.

Compliance is an ongoing responsibility. Organizations must understand their obligations, define control ownership, verify implementation, preserve evidence, and continually improve their cloud security posture.

# Cloud Security Issues

Cloud security protects cloud infrastructure, applications, identities, networks, and data against unauthorized access, misuse, vulnerabilities, and attacks.

Security incidents can originate from misconfigured resources, exposed credentials, excessive permissions, vulnerable applications, insecure network configurations, compromised workloads, or malicious activity.

Troubleshooting cloud security requires identifying the affected resource, understanding the security control involved, examining relevant logs, determining the root cause, and applying corrective measures without disrupting legitimate services.

This document covers common cloud security failures, security monitoring, incident investigation, vulnerability management, encryption, network protection, and provider-specific troubleshooting.

# 🗁 Understanding Cloud Security Issues

### 🖆 Common Security Problem Categories

| Category | Symptoms | Possible causes |
|---|---|---|
| Unauthorized access | Unexpected access to resources | Stolen credentials or excessive permissions |
| Data exposure | Publicly accessible sensitive data | Incorrect storage permissions |
| Network attacks | Suspicious traffic or connection attempts | Exposed services or weak firewall rules |
| Vulnerable workloads | Security scan findings | Outdated packages or insecure configurations |
| Credential compromise | Unexpected API activity | Leaked keys or compromised accounts |
| Encryption failures | Data cannot be decrypted | Incorrect keys or key permissions |
| Malware activity | Unusual process or network behavior | Compromised virtual machines or containers |
| Security policy violations | Compliance or configuration findings | Incorrect resource configuration |
| Suspicious privilege changes | Unexpected administrative access | Privilege escalation or policy modification |
| Logging gaps | Missing security evidence | Disabled audit logging or insufficient retention |

### 🖆 Security Troubleshooting Workflow

```mermaid
flowchart TD
    A["Security Alert or Incident"] --> B["Identify Affected Resource"]
    B --> C["Determine Severity and Scope"]
    C --> D["Preserve Relevant Evidence"]
    D --> E["Inspect Security and Audit Logs"]
    E --> F["Identify Attack Vector or Misconfiguration"]
    F --> G["Contain the Threat"]
    G --> H["Remove Root Cause"]
    H --> I["Recover Affected Resources"]
    I --> J["Validate Security Controls"]
    J --> K["Document Findings and Lessons"]
```

# 🗁 Unauthorized Access Problems

### 🖆 Common Indicators

Unauthorized access may be indicated by:

* Sign-ins from unexpected locations.
* Unusual API calls.
* Unexpected resource creation.
* Unrecognized privileged identities.
* Unexpected access key usage.
* Repeated authentication failures.
* Changes to IAM policies.
* Access outside normal operating hours.
* Unusual data downloads or transfers.

An individual indicator does not necessarily prove an attack. Correlate identity, resource, network, and activity information before determining the incident scope.

### 🖆 Investigate Suspicious Activity

Identify:

1. The affected identity.
2. The source IP address.
3. The authentication method.
4. The accessed resources.
5. The requested operations.
6. The time and duration of activity.
7. Related policy or configuration changes.
8. Other identities or resources involved.

### 🖆 AWS CloudTrail Investigation

Search recent account activity:

```bash
aws cloudtrail lookup-events \
  --max-results 50
```

Search for IAM policy changes:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventSource,AttributeValue=iam.amazonaws.com
```

Inspect events associated with a specific identity or operation to determine whether the activity was expected.

### 🖆 Azure Investigation

Review:

* Microsoft Entra sign-in logs.
* Microsoft Entra audit logs.
* Azure Activity Logs.
* Defender for Cloud alerts.
* Resource-specific diagnostic logs.

List recent subscription activity:

```bash
az monitor activity-log list \
  --max-events 50 \
  --output table
```

### 🖆 Google Cloud Investigation

Read recent audit events:

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com"' \
  --limit=50 \
  --format=json
```

Investigate:

* Principal identity.
* Service name.
* Method name.
* Resource name.
* Source IP where available.
* Authorization decision.
* Request status.

# 🗁 Exposed Credentials and Secret Problems

### 🖆 Common Credential Exposure Scenarios

Credentials can become exposed through:

* Public source code repositories.
* Application configuration files.
* Container images.
* Deployment artifacts.
* CI/CD logs.
* Debugging output.
* Insecure storage.
* Compromised developer workstations.

Exposed credentials may allow attackers to access cloud resources without exploiting an application vulnerability.

### 🖆 Detect Credential Exposure

Inspect:

* Secret scanning alerts.
* Repository history.
* Cloud audit logs.
* Access key usage.
* Authentication logs.
* Unusual API requests.
* Unexpected service account activity.

Searching only the current source tree is insufficient because a secret may remain in previous commits or build artifacts.

### 🖆 Credential Incident Response

1. Identify the exposed credential.
2. Determine which systems use it.
3. Identify the associated identity and permissions.
4. Disable or revoke the compromised credential.
5. Issue a replacement credential where necessary.
6. Update dependent applications.
7. Inspect activity performed using the credential.
8. Remove exposed copies from accessible locations.
9. Review permissions and secret storage.
10. Monitor for further unauthorized activity.

### 🖆 AWS Access Key Investigation

List access keys for an IAM user:

```bash
aws iam list-access-keys \
  --user-name USER_NAME
```

Inspect access key activity:

```bash
aws iam get-access-key-last-used \
  --access-key-id ACCESS_KEY_ID
```

Do not assume that an unused key is safe to keep. Verify ownership and operational dependencies before removing credentials.

### 🖆 Secret Management Best Practices

* Store credentials in managed secret services.
* Prefer short-lived credentials.
* Avoid hardcoded secrets.
* Restrict secret access using IAM.
* Enable secret access auditing.
* Rotate credentials when exposure is suspected.
* Prevent secrets from appearing in logs.
* Scan source code and deployment artifacts.

# 🗁 Data Exposure and Storage Security Problems

### 🖆 Common Data Exposure Causes

Data exposure can occur when:

* Object storage is publicly accessible.
* Resource policies allow unintended principals.
* Database ports are exposed publicly.
* Snapshots are shared incorrectly.
* Encryption is disabled where required.
* Backups are stored without adequate access controls.
* Application APIs return excessive information.

### 🖆 Investigate Public Storage Access

Inspect the security configuration of storage resources.

For AWS S3:

```bash
aws s3api get-public-access-block \
  --bucket BUCKET_NAME
```

Inspect the bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket BUCKET_NAME
```

Inspect bucket ACLs:

```bash
aws s3api get-bucket-acl \
  --bucket BUCKET_NAME
```

A complete investigation should also consider account-level and organization-level public access restrictions.

### 🖆 Azure Storage Investigation

Inspect storage account configuration:

```bash
az storage account show \
  --name STORAGE_ACCOUNT \
  --resource-group RESOURCE_GROUP \
  --query '{publicAccess:allowBlobPublicAccess,httpsOnly:enableHttpsTrafficOnly}'
```

Review:

* Public blob access.
* Network access restrictions.
* Shared key access.
* SAS token permissions and expiration.
* Role assignments.
* Private endpoint configuration.
* Storage diagnostic logs.

### 🖆 Google Cloud Storage Investigation

Inspect bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy \
  gs://BUCKET_NAME
```

Inspect bucket configuration:

```bash
gcloud storage buckets describe \
  gs://BUCKET_NAME
```

Review:

* Public IAM bindings.
* Uniform bucket-level access.
* Public access prevention.
* Retention configuration.
* Encryption settings.
* Network and identity restrictions where applicable.

### 🖆 Data Exposure Response

```mermaid
flowchart TD
    A["Potential Data Exposure"] --> B["Identify Affected Data"]
    B --> C["Determine Public or Unauthorized Access"]
    C --> D["Inspect Access and Audit Logs"]
    D --> E["Restrict Unintended Access"]
    E --> F["Identify Whether Data Was Accessed"]
    F --> G["Preserve Evidence"]
    G --> H["Review Encryption and Permissions"]
    H --> I["Validate Access Restrictions"]
    I --> J["Document Incident"]
```

# 🗁 Network Security Problems

### 🖆 Common Network Security Issues

* Publicly exposed management ports.
* Overly permissive security groups.
* Incorrect network ACL rules.
* Missing network segmentation.
* Unrestricted outbound traffic.
* Exposed databases.
* Unprotected administrative endpoints.
* Incorrect private endpoint configuration.
* Unexpected traffic between workloads.

### 🖆 Investigate Exposed Ports

For a Linux virtual machine:

```bash
sudo ss -tulpen
```

Inspect firewall rules:

```bash
sudo iptables -L -n -v
```

For systems using UFW:

```bash
sudo ufw status verbose
```

These commands inspect operating-system-level networking controls. Cloud firewalls and network security groups must be inspected separately.

### 🖆 AWS Security Group Investigation

Describe security groups:

```bash
aws ec2 describe-security-groups \
  --group-ids SECURITY_GROUP_ID
```

Review:

* Inbound rules.
* Outbound rules.
* Source CIDR ranges.
* Referenced security groups.
* Unnecessary public access.
* Management ports such as SSH and RDP.

### 🖆 Azure Network Security Group Investigation

Inspect an NSG:

```bash
az network nsg show \
  --name NSG_NAME \
  --resource-group RESOURCE_GROUP
```

Inspect its rules:

```bash
az network nsg rule list \
  --nsg-name NSG_NAME \
  --resource-group RESOURCE_GROUP \
  --output table
```

### 🖆 Google Cloud Firewall Investigation

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a specific rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Review target tags, service accounts, source ranges, destination ranges, and allowed protocols.

### 🖆 Network Security Remediation

* Restrict administrative access.
* Remove unnecessary public exposure.
* Use private connectivity where appropriate.
* Segment workloads.
* Apply explicit inbound and outbound rules.
* Monitor network traffic.
* Review firewall changes.
* Validate connectivity after remediation.

# 🗁 Vulnerability and Patch Management Problems

### 🖆 Common Vulnerability Findings

Cloud vulnerability assessments may identify:

* Outdated operating systems.
* Vulnerable application dependencies.
* Unpatched runtime components.
* Insecure container images.
* Exposed services.
* Weak TLS configurations.
* Vulnerable libraries.
* Unsupported software versions.

### 🖆 Investigate Vulnerability Findings

For each finding, determine:

1. Affected asset.
2. Vulnerability identifier.
3. Severity.
4. Affected software version.
5. Exposure and exploitability.
6. Available remediation.
7. Operational impact.
8. Required maintenance window.

### 🖆 Linux Package Inspection

For Debian-based systems:

```bash
apt list --upgradable
```

For Red Hat-based systems:

```bash
dnf check-update
```

Inspect installed packages:

```bash
dpkg -l
```

or:

```bash
rpm -qa
```

### 🖆 Container Image Investigation

Inspect image metadata:

```bash
docker image inspect IMAGE_NAME
```

Scan an image using Trivy:

```bash
trivy image IMAGE_NAME
```

Scan a filesystem:

```bash
trivy fs .
```

Review:

* Critical and high-severity findings.
* Vulnerable package versions.
* Base image age.
* Unsupported dependencies.
* Available fixed versions.

### 🖆 Patch Remediation Workflow

```mermaid
flowchart TD
    A["Vulnerability Detected"] --> B["Identify Affected Asset"]
    B --> C["Assess Severity and Exposure"]
    C --> D["Identify Available Fix"]
    D --> E["Test Patch in Nonproduction"]
    E --> F["Deploy Patch"]
    F --> G["Rescan Asset"]
    G --> H{"Finding Resolved?"}
    H -->|Yes| I["Close Finding"]
    H -->|No| J["Investigate Remaining Risk"]
    J --> D
```

# 🗁 Malware and Compromised Workload Problems

### 🖆 Common Indicators of Compromise

A compromised workload may show:

* Unexpected processes.
* Unusual CPU or memory consumption.
* Suspicious outbound connections.
* Unauthorized scheduled tasks.
* Unknown user accounts.
* Modified system binaries.
* Unexpected file changes.
* Unusual authentication attempts.
* Unexpected container execution.

These indicators require investigation and correlation. High CPU utilization alone does not establish malware infection.

### 🖆 Linux Investigation Commands

Inspect processes:

```bash
ps aux --sort=-%cpu | head
```

Inspect network connections:

```bash
sudo ss -tupn
```

Inspect logged-in users:

```bash
who
```

Inspect recent login history:

```bash
last -n 20
```

Inspect scheduled tasks:

```bash
crontab -l
```

Inspect system services:

```bash
systemctl list-units --type=service --state=running
```

### 🖆 Compromised Workload Response

1. Identify the suspected workload.
2. Determine incident severity.
3. Preserve relevant logs and evidence.
4. Isolate the workload where appropriate.
5. Restrict compromised credentials.
6. Inspect processes, files, and network connections.
7. Identify the initial access vector.
8. Remove malicious persistence mechanisms.
9. Rebuild from a trusted image when necessary.
10. Restore validated data and services.
11. Monitor for recurrence.

For high-impact incidents, coordinate containment and evidence preservation with the organization's incident response team.

# 🗁 Encryption and Key Management Problems

### 🖆 Common Encryption Failures

Encryption-related problems may include:

* Missing encryption keys.
* Disabled keys.
* Incorrect key permissions.
* Expired certificates.
* Incorrect key rotation.
* Key deletion.
* Invalid encryption configuration.
* Unsupported cryptographic algorithms.
* Application using the wrong key version.

### 🖆 AWS KMS Investigation

Describe a key:

```bash
aws kms describe-key \
  --key-id KEY_ID
```

Inspect key policy:

```bash
aws kms get-key-policy \
  --key-id KEY_ID \
  --policy-name default
```

Review:

* Key state.
* Key policy.
* IAM permissions.
* Grants.
* Key rotation configuration.
* Encryption context requirements.
* Regional availability.

### 🖆 Azure Key Vault Investigation

Inspect a key vault:

```bash
az keyvault show \
  --name KEY_VAULT_NAME
```

List keys:

```bash
az keyvault key list \
  --vault-name KEY_VAULT_NAME \
  --output table
```

Check:

* Key status.
* Expiration settings.
* Access policies or Azure RBAC configuration.
* Network restrictions.
* Managed identity permissions.
* Soft-delete and purge protection settings.

### 🖆 Google Cloud KMS Investigation

Describe a key:

```bash
gcloud kms keys describe KEY_NAME \
  --keyring=KEY_RING \
  --location=LOCATION \
  --keyring=KEY_RING \
  --project=PROJECT_ID
```

Inspect key IAM permissions:

```bash
gcloud kms keys get-iam-policy KEY_NAME \
  --keyring=KEY_RING \
  --location=LOCATION \
  --project=PROJECT_ID
```

Check:

* Key state.
* Key version state.
* IAM permissions.
* Encryption and decryption permissions.
* Location.
* Rotation configuration.

### 🖆 Encryption Troubleshooting Checklist

* Verify the correct key identifier.
* Confirm that the key is enabled.
* Inspect the calling identity.
* Verify encryption and decryption permissions.
* Check key version and rotation history.
* Inspect audit logs.
* Confirm the service and key are in compatible locations.
* Verify application configuration.

# 🗁 Security Monitoring and Alert Problems

### 🖆 Common Monitoring Failures

Security monitoring may be ineffective because:

* Audit logging is disabled.
* Logs are not centralized.
* Alert thresholds are incorrect.
* Security findings are not assigned.
* Log retention is insufficient.
* Detection rules are incomplete.
* Notifications are misconfigured.
* Monitoring agents are unavailable.

### 🖆 AWS Security Monitoring

Inspect GuardDuty detector configuration:

```bash
aws guardduty list-detectors
```

List findings:

```bash
aws guardduty list-findings \
  --detector-id DETECTOR_ID
```

Inspect findings:

```bash
aws guardduty get-findings \
  --detector-id DETECTOR_ID \
  --finding-ids FINDING_ID
```

Also review:

* CloudTrail.
* AWS Security Hub.
* Amazon Inspector.
* AWS Config.
* CloudWatch alarms.

### 🖆 Azure Security Monitoring

Use Microsoft Defender for Cloud and Microsoft Sentinel to investigate:

* Security recommendations.
* Security alerts.
* Regulatory compliance findings.
* Identity-related threats.
* Network security events.
* Workload protection findings.

Inspect subscription activity:

```bash
az monitor activity-log list \
  --max-events 50 \
  --output json
```

### 🖆 Google Cloud Security Monitoring

Review:

* Security Command Center findings.
* Cloud Audit Logs.
* Cloud Logging.
* Event Threat Detection findings.
* Vulnerability Assessment results.
* Organization Policy violations.

List relevant findings using the configured Security Command Center integration or supported API.

### 🖆 Alert Investigation

For every alert, establish:

* What happened?
* Which resource was affected?
* Which identity was involved?
* When did the event occur?
* What evidence supports the alert?
* Is the activity expected?
* What is the potential impact?
* What containment is required?

# 🗁 Security Configuration and Compliance Problems

### 🖆 Common Misconfigurations

* Public management interfaces.
* Missing encryption.
* Overly permissive IAM roles.
* Disabled audit logging.
* Unrestricted storage access.
* Missing backups.
* Weak password policies.
* Insecure TLS settings.
* Unrestricted outbound traffic.
* Noncompliant resource configurations.

### 🖆 Configuration Assessment

Use cloud configuration assessment tools to identify deviations from approved security baselines.

Examples include:

* AWS Config.
* Microsoft Defender for Cloud.
* Google Security Command Center.
* Infrastructure-as-code scanning.
* Container image scanning.
* Cloud security posture management tools.

### 🖆 Terraform Security Validation

Format and validate Terraform:

```bash
terraform fmt -check
terraform validate
```

Inspect planned changes:

```bash
terraform plan
```

Scan infrastructure configuration using Checkov:

```bash
checkov -d .
```

Security scanning should be integrated into development and deployment pipelines so that insecure configurations are detected before reaching production.

# 🗁 Incident Containment and Recovery

### 🖆 Security Incident Response Stages

A security incident requires a coordinated process.

| Stage | Objective |
|---|---|
| Preparation | Establish tools, access, and response procedures |
| Detection | Identify suspicious activity |
| Analysis | Determine scope and impact |
| Containment | Limit further damage |
| Eradication | Remove the root cause |
| Recovery | Restore trusted services |
| Lessons learned | Improve security controls |

### 🖆 Containment Techniques

Depending on the incident, containment may include:

* Disabling compromised credentials.
* Restricting network access.
* Removing public resource exposure.
* Isolating virtual machines.
* Disabling compromised service identities.
* Blocking malicious IP addresses.
* Suspending suspicious integrations.
* Restricting affected API endpoints.

Containment should preserve required business continuity where possible without allowing the threat to continue.

### 🖆 Recovery Validation

Before restoring normal operations:

1. Confirm the original vulnerability is removed.
2. Validate identity and access controls.
3. Verify network restrictions.
4. Rebuild compromised workloads when required.
5. Restore trusted data.
6. Rotate affected credentials.
7. Confirm monitoring is operational.
8. Test application functionality.
9. Monitor for repeated suspicious activity.
10. Document the recovery.

# 🗁 Security Troubleshooting Best Practices

### 🖆 Preventive Security Controls

* Enforce least privilege.
* Require strong authentication.
* Use MFA for privileged access.
* Encrypt sensitive data.
* Restrict public resource exposure.
* Patch vulnerable workloads.
* Secure container images.
* Maintain network segmentation.
* Protect credentials and secrets.
* Enable centralized audit logging.

### 🖆 Operational Security Practices

* Maintain an asset inventory.
* Define incident severity levels.
* Establish security response procedures.
* Review privileged access regularly.
* Test backup restoration.
* Validate security policies.
* Monitor configuration changes.
* Maintain evidence retention.
* Perform periodic security assessments.

### 🖆 Security Metrics

Track:

| Metric | Purpose |
|---|---|
| Critical vulnerabilities | Identify urgent remediation requirements |
| Failed authentication attempts | Detect suspicious login activity |
| Privileged role changes | Monitor elevated access |
| Publicly exposed resources | Detect data and service exposure |
| Security finding age | Measure remediation delays |
| Unpatched workloads | Track vulnerability exposure |
| Incident response time | Measure response effectiveness |
| Credential rotation status | Track credential hygiene |
| Audit logging coverage | Measure monitoring completeness |

# 🗁 Practical Labs

### 🖆 Lab: Investigate a Suspicious IAM Change

Objective: Identify unexpected permission modifications.

Tasks:

1. Create a test cloud identity.
2. Configure an IAM policy.
3. Modify the policy in a test environment.
4. Inspect audit logs.
5. Identify the principal that made the change.
6. Review the changed permissions.
7. Restore the approved configuration.
8. Verify the final policy.

Expected result: You can identify and investigate an IAM configuration change using cloud audit records.

### 🖆 Lab: Detect Public Storage Exposure

Objective: Identify and remediate an insecure storage configuration.

Tasks:

1. Create a test storage bucket.
2. Configure an intentionally permissive access policy.
3. Inspect its access configuration.
4. Identify public or unintended access.
5. Restrict access.
6. Verify the effective policy.
7. Review relevant access logs.

Expected result: The storage resource is accessible only to approved identities.

### 🖆 Lab: Investigate a Vulnerable Container Image

Objective: Identify vulnerable dependencies in a container image.

Tasks:

1. Build a sample container image.
2. Scan it using Trivy.
3. Review critical and high-severity findings.
4. Identify affected packages.
5. Update vulnerable dependencies or the base image.
6. Rebuild the image.
7. Scan the new image.
8. Compare the results.

Expected result: You can identify and remediate container image vulnerabilities.

### 🖆 Lab: Investigate a Suspicious Network Connection

Objective: Analyze unexpected network activity.

Tasks:

1. Inspect a test virtual machine's network connections.
2. Identify unexpected outbound connections.
3. Review cloud firewall rules.
4. Inspect available network flow logs.
5. Determine whether the traffic is expected.
6. Apply a suitable network restriction.
7. Validate legitimate application connectivity.

Expected result: You can investigate suspicious network behavior without unnecessarily disrupting legitimate traffic.

### 🖆 Lab: Perform a Security Incident Simulation

Objective: Practice cloud security incident response.

Tasks:

1. Simulate exposure of a test credential.
2. Identify its associated identity.
3. Inspect related audit activity.
4. Revoke the test credential.
5. Review the identity's permissions.
6. Investigate potentially affected resources.
7. Restore a secure credential configuration.
8. Verify application functionality.
9. Document the incident and lessons learned.

Expected result: You can investigate, contain, remediate, and document a simulated credential exposure incident.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are common indicators of unauthorized cloud access?
2. Why should exposed credentials be revoked promptly?
3. How can public storage configurations cause data exposure?
4. What is the purpose of cloud audit logging?
5. How do security groups and network ACLs differ?
6. What is a vulnerability assessment?
7. Why should container images be scanned?
8. What are common indicators of a compromised workload?
9. How can incorrect key permissions cause application failures?
10. What is the purpose of cloud security posture management?
11. What is the difference between containment and eradication?
12. Why should incident evidence be preserved?
13. What is the purpose of a security baseline?
14. How does least privilege reduce security risk?
15. Why should security monitoring cover identities, networks, and workloads?

### 🖆 Practical Challenge

A cloud security monitoring system reports suspicious API activity associated with an application identity. The identity has accessed storage resources and modified permissions shortly before the alert.

Investigate the incident by:

1. Identifying the application identity.
2. Reviewing authentication and audit logs.
3. Identifying the source of the API activity.
4. Determining which permissions were modified.
5. Inspecting the affected storage resources.
6. Checking whether data was accessed or modified.
7. Assessing the identity's privileges.
8. Containing suspicious activity.
9. Rotating or revoking compromised credentials where necessary.
10. Restoring approved permissions.
11. Validating storage access restrictions.
12. Documenting the incident and preventive actions.

Expected outcome: A documented security investigation that identifies the affected identity, determines the scope of unauthorized activity, restores secure access controls, and establishes monitoring to detect recurrence.

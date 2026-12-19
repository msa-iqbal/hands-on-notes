# Security Logs

Security logs are records of events related to the security, identity, access, configuration, and operation of cloud infrastructure and applications.

They provide visibility into activities such as:

* User authentication and authorization.
* Administrative operations.
* Resource creation, modification, and deletion.
* Network access and traffic.
* Security policy changes.
* Failed access attempts.
* Application security events.
* Key management operations.
* Suspicious or unexpected behavior.

Security logs are essential for detecting threats, investigating incidents, auditing administrative activities, and maintaining security compliance.

A cloud environment without reliable security logging has limited visibility into what happened, who performed an action, and which resources were affected.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What security logs are and why they matter.
* The difference between security logs, application logs, and audit logs.
* Common cloud security event categories.
* How cloud audit logging works.
* How to collect and centralize security logs.
* How to protect log integrity and confidentiality.
* How to configure log retention.
* How AWS, Azure, and Google Cloud provide security logging.
* How to query and investigate security events.
* How to integrate logs with SIEM platforms.
* How to build a practical cloud security logging architecture.

# 🗁 What Are Security Logs?

Security logs are timestamped records of events that may affect the confidentiality, integrity, or availability of systems and data.

A security log entry commonly contains:

| Field | Description |
|---|---|
| Timestamp | When the event occurred |
| Event ID | Unique event identifier, when available |
| Actor | User, service account, or workload responsible |
| Action | Operation performed |
| Resource | Resource affected |
| Source IP | Originating network address, when available |
| Result | Success, failure, or denied |
| User Agent | Client or application information, when available |
| Region | Cloud region associated with the event |
| Severity | Event importance or risk classification |
| Metadata | Additional event-specific information |

Example:

```json
{
  "timestamp": "2026-12-01T10:15:30Z",
  "event_type": "iam.policy.update",
  "actor": "admin@example.com",
  "resource": "production-project",
  "source_ip": "203.0.113.25",
  "action": "UpdatePolicy",
  "result": "success",
  "severity": "high"
}
```

This is an illustrative event structure. Actual fields and event names differ between cloud providers.

# 🗁 Why Security Logging Matters

**Threat detection**

Logs help identify suspicious activities, unauthorized access attempts, and unexpected changes.

**Incident investigation**

Investigators can reconstruct event sequences and determine which identities, resources, and systems were involved.

**Accountability**

Audit records provide evidence of administrative and user activities.

**Compliance**

Organizations can use logs to demonstrate that security-relevant activities are monitored and retained according to applicable requirements.

**Operational visibility**

Security teams can identify configuration changes, access failures, and abnormal system behavior.

**Forensic analysis**

Detailed event records support post-incident analysis and help establish timelines.

# 🗁 Security Logs vs Other Logs

Different log categories serve different purposes.

| Log Type | Primary Purpose | Example |
|---|---|---|
| Security logs | Detect and investigate security events | Suspicious login |
| Audit logs | Record who performed which action | IAM policy modification |
| Application logs | Record application behavior | Authentication failure |
| System logs | Record operating-system events | Service startup |
| Network logs | Record network activity | Firewall connection record |
| Access logs | Record requests to a resource | HTTP request to an API |

These categories can overlap. An application authentication failure may be both an application event and a security event.

# 🗁 Common Security Event Categories

# 🗁 Authentication Events

Authentication logs record attempts to establish identity.

Examples:

* Successful login.
* Failed login.
* Multi-factor authentication failure.
* Password reset.
* Account lockout.
* Suspicious login location.
* Session creation.
* Session termination.

Repeated failed authentication attempts may indicate password guessing or credential stuffing.

# 🗁 Authorization Events

Authorization logs record access decisions.

Examples:

* Permission granted.
* Permission denied.
* Role assignment.
* Role removal.
* Policy modification.
* Privilege escalation.
* Access to restricted resources.

An unexpected permission change can indicate a compromised administrative account.

# 🗁 Administrative Events

Administrative logs record changes to cloud infrastructure.

Examples:

* Virtual machine creation.
* Storage bucket policy modification.
* Firewall rule changes.
* Network configuration updates.
* Database configuration changes.
* Resource deletion.
* Organization policy modification.

Administrative events are particularly important because attackers may modify infrastructure to maintain access or weaken security controls.

# 🗁 Network Security Events

Network-related security logs provide visibility into traffic and connection decisions.

Examples:

* Firewall allow and deny events.
* Network access control changes.
* Suspicious outbound traffic.
* Unexpected exposed services.
* VPN connection activity.
* DDoS-related events.
* DNS security events.

Network logs should be correlated with identity and workload events when investigating incidents.

# 🗁 Data Access Events

Data access logs record operations involving stored information.

Examples:

* Object download.
* Object deletion.
* Database connection.
* Sensitive record access.
* Storage policy modification.
* Bulk data export.
* Backup access.

Data access logging can generate substantial volume. Define which operations and data classifications require detailed auditing.

# 🗁 Key Management Events

Key management logs record cryptographic key operations.

Examples:

* Key creation.
* Key rotation.
* Key disablement.
* Key deletion scheduling.
* Decryption requests.
* Access policy modification.

Unexpected decryption activity or key policy changes may indicate an attempt to access protected information.

# 🗁 Security Logging Architecture

A cloud security logging architecture collects events from multiple sources and centralizes them for analysis.

```mermaid
flowchart TD
    IAM[IAM and Authentication]
    Cloud[Cloud Control Plane]
    Network[Network Security]
    Storage[Storage and Database]
    App[Applications and Workloads]

    Collector[Log Collection]
    Central[Centralized Log Storage]
    Process[Parsing and Normalization]
    SIEM[SIEM and Security Analytics]
    Alert[Security Alerts]
    Analyst[Security Team]

    IAM --> Collector
    Cloud --> Collector
    Network --> Collector
    Storage --> Collector
    App --> Collector

    Collector --> Central
    Central --> Process
    Process --> SIEM
    SIEM --> Alert
    Alert --> Analyst
```

# 🗁 Log Collection

Log collection gathers events from cloud services, applications, networks, and infrastructure.

Collection methods include:

* Native cloud audit services.
* Cloud logging agents.
* Application logging libraries.
* Operating-system agents.
* Network flow logging.
* Event streaming.
* API-based log ingestion.
* Security monitoring integrations.

Collection should be reliable and should account for event delivery delays, duplicate records, missing data, and service-specific logging limitations.

# 🗁 Centralized Logging

Centralized logging stores logs from multiple cloud accounts, subscriptions, projects, and environments in a controlled location.

Benefits include:

* Unified security visibility.
* Consistent retention policies.
* Easier cross-account investigations.
* Centralized access control.
* Integration with SIEM platforms.
* Reduced dependence on individual workload logs.

A central logging environment should be isolated from ordinary application administration where practical.

# 🗁 Log Normalization

Cloud providers and applications use different event formats.

Normalization converts records into a consistent structure so that security analytics can process them.

Common normalized fields include:

* Event timestamp.
* Event category.
* Actor identity.
* Source address.
* Target resource.
* Action.
* Result.
* Severity.
* Cloud account or project.
* Environment.

Normalization should preserve the original event payload so that investigators can inspect provider-specific details.

# 🗁 Log Integrity and Protection

Security logs are valuable evidence. They must be protected against unauthorized access, modification, and deletion.

Important controls include:

**Restricted access**

Only authorized identities should read, export, or administer logs.

**Write separation**

Workload administrators should not automatically have permission to delete centralized security logs.

**Immutable retention**

Where supported, use retention locks or immutable storage controls to prevent premature modification or deletion.

**Encryption**

Protect logs at rest and in transit.

**Audit logging**

Record access to the logging platform and changes to its configuration.

**Integrity verification**

Use supported integrity validation, checksums, signatures, or provider-specific log validation mechanisms where appropriate.

**Independent storage**

Store critical audit records in a separate security account, subscription, or project when practical.

# 🗁 Log Retention

Log retention defines how long records must be stored.

Retention requirements depend on:

* Legal and regulatory obligations.
* Organizational security policy.
* Investigation requirements.
* Storage costs.
* Data sensitivity.
* Business needs.

Example retention policy:

| Log Category | Example Retention |
|---|---|
| Authentication events | 90 days |
| Administrative audit events | 365 days |
| Network flow logs | 90 days |
| Application security events | 180 days |
| Critical security incidents | According to investigation and legal requirements |

These are illustrative values, not universal compliance requirements.

A retention policy should also define archival, deletion, legal holds, and access procedures.

# 🗁 Log Monitoring and Analysis

Collected logs become useful when they are continuously analyzed.

Common analysis techniques include:

* Rule-based detection.
* Threshold-based detection.
* Statistical anomaly detection.
* Correlation across multiple log sources.
* Threat intelligence matching.
* User and Entity Behavior Analytics.
* Query-based investigation.

Example detection logic:

```text
IF failed_login_count >= 10
AND time_window <= 5 minutes
AND source_ip is the same
THEN create a high-priority security event
```

This is a simplified detection rule. Production implementations should account for legitimate retries, shared IP addresses, distributed attacks, and identity-specific behavior.

# 🗁 SIEM Integration

A Security Information and Event Management (SIEM) platform collects, normalizes, correlates, and analyzes security events.

Common SIEM capabilities include:

* Log ingestion.
* Event normalization.
* Search and investigation.
* Correlation rules.
* Threat detection.
* Incident management.
* Dashboards.
* Alert generation.
* Compliance reporting.

Examples of SIEM platforms include:

* Microsoft Sentinel.
* Splunk Enterprise Security.
* IBM QRadar.
* Google Security Operations.

A SIEM is not a substitute for collecting complete and reliable source logs.

# 🗁 AWS Security Logging

AWS provides multiple services for collecting and analyzing security events.

Important services include:

* AWS CloudTrail.
* Amazon CloudWatch Logs.
* Amazon VPC Flow Logs.
* AWS Config.
* Amazon GuardDuty.
* AWS Security Hub.

# 🗁 AWS CloudTrail

AWS CloudTrail records supported account activity and API events.

It helps answer questions such as:

* Who created a resource?
* Which identity changed a security group?
* When was an IAM policy modified?
* Which API operation deleted a resource?
* From which source address did an API request originate?

CloudTrail event categories include:

* Management events.
* Data events.
* Network activity events for supported integrations and configurations.

Management events include control-plane operations. Data events record supported data-plane operations, such as selected S3 object and Lambda function activities. Data events may incur additional charges and are not necessarily enabled by default.

Inspect recent event history:

```bash
aws cloudtrail lookup-events \
  --max-results 20
```

Filter events by event name:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=ConsoleLogin
```

Inspect configured trails:

```bash
aws cloudtrail describe-trails
```

Inspect trail status:

```bash
aws cloudtrail get-trail-status \
  --name <trail-name>
```

For centralized and long-term logging, configure an appropriate trail and destination, such as a protected S3 bucket, with required retention and access controls.

# 🗁 AWS CloudWatch Logs

CloudWatch Logs collects and stores logs from supported AWS services and applications.

Common use cases:

* Application security events.
* Lambda execution logs.
* System logs from configured agents.
* Service logs.
* Security-related metric filters.

List log groups:

```bash
aws logs describe-log-groups
```

List streams in a log group:

```bash
aws logs describe-log-streams \
  --log-group-name <log-group-name>
```

Read recent events:

```bash
aws logs get-log-events \
  --log-group-name <log-group-name> \
  --log-stream-name <log-stream-name>
```

CloudWatch Logs Insights can query logs using its query language.

Example:

```sql
fields @timestamp, @message
| filter @message like /AccessDenied/
| sort @timestamp desc
| limit 50
```

# 🗁 AWS VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from supported network interfaces and resources.

They help investigate:

* Unexpected network connections.
* Rejected traffic.
* Unusual traffic volume.
* Communication with unknown destinations.
* Network access patterns.

Create VPC Flow Logs:

```bash
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids <vpc-id> \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name <log-group-name> \
  --deliver-logs-permission-arn <iam-role-arn>
```

Inspect flow log configuration:

```bash
aws ec2 describe-flow-logs
```

Flow Logs do not capture every possible network event or provide full packet contents. They should be combined with firewall, DNS, application, and other relevant telemetry.

# 🗁 AWS Config

AWS Config records resource configuration changes and evaluates resources against defined rules.

It helps identify:

* Publicly accessible storage.
* Unencrypted resources.
* Unrestricted security group rules.
* Configuration drift.
* Noncompliant resource settings.

Inspect configuration recorders:

```bash
aws configservice describe-configuration-recorders
```

Inspect compliance results:

```bash
aws configservice describe-compliance-by-config-rule
```

AWS Config is configuration history and compliance evidence, not a replacement for CloudTrail API activity records.

# 🗁 AWS GuardDuty

Amazon GuardDuty analyzes supported AWS data sources to identify suspicious activity and potential threats.

It can produce findings related to:

* Suspicious API behavior.
* Credential compromise indicators.
* Malware activity in supported contexts.
* Unusual network behavior.
* Potential reconnaissance.

Inspect detector configuration:

```bash
aws guardduty list-detectors
```

Inspect findings:

```bash
aws guardduty list-findings \
  --detector-id <detector-id>
```

GuardDuty findings should be validated and investigated using supporting evidence.

# 🗁 Azure Security Logging

Azure provides security logging through several services.

Important services include:

* Azure Monitor.
* Azure Activity Log.
* Azure Monitor Logs.
* Microsoft Entra ID logs.
* Microsoft Defender for Cloud.
* Microsoft Sentinel.

# 🗁 Azure Activity Log

Azure Activity Log records subscription-level control-plane events.

Examples:

* Resource creation.
* Resource deletion.
* Configuration changes.
* Role assignment changes.
* Administrative operations.

Read recent activity:

```bash
az monitor activity-log list \
  --max-events 20 \
  --output table
```

Filter by resource group:

```bash
az monitor activity-log list \
  --resource-group <resource-group> \
  --output table
```

Activity Log retention and export options should be configured according to operational and compliance requirements.

# 🗁 Azure Monitor Logs

Azure Monitor Logs stores and analyzes collected telemetry in Log Analytics workspaces.

Kusto Query Language (KQL) is used for querying supported log data.

Example query for administrative activity:

```kusto
AzureActivity
| sort by TimeGenerated desc
| take 50
```

Find failed administrative operations:

```kusto
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup
| sort by TimeGenerated desc
```

The exact table and column availability depend on diagnostic settings and data ingestion configuration.

# 🗁 Microsoft Entra ID Logs

Microsoft Entra ID provides identity-related logs, including:

* Sign-in logs.
* Audit logs.
* Risk-related events where supported.
* Service principal activity information where available.

Example investigation questions:

* Were there repeated failed sign-ins?
* Was a privileged role assigned?
* Did a user authenticate from an unusual location?
* Was a service principal credential changed?

Access and retention depend on licensing, configuration, and the specific log category.

# 🗁 Microsoft Defender for Cloud

Microsoft Defender for Cloud provides cloud security posture management and workload protection capabilities.

It can help identify:

* Security recommendations.
* Vulnerability findings.
* Suspicious workload activity.
* Misconfigurations.
* Security alerts.

Findings should be reviewed with supporting logs and resource context before making incident decisions.

# 🗁 Microsoft Sentinel

Microsoft Sentinel is Microsoft's cloud-native SIEM and security orchestration platform.

It supports:

* Log collection.
* Analytics rules.
* Incident creation.
* Threat hunting.
* Workbooks.
* Automation through supported integrations.

Example KQL query for sign-in failures:

```kusto
SigninLogs
| where ResultType != "0"
| project TimeGenerated, UserPrincipalName, IPAddress, ResultType
| sort by TimeGenerated desc
```

Table availability depends on the connected data sources and workspace configuration.

# 🗁 Google Cloud Security Logging

Google Cloud provides logging and security analytics capabilities through:

* Cloud Audit Logs.
* Cloud Logging.
* VPC Flow Logs.
* Security Command Center.
* Google Security Operations.

# 🗁 Google Cloud Audit Logs

Cloud Audit Logs records supported administrative and access-related activity.

Common categories include:

* Admin Activity logs.
* Data Access logs.
* System Event logs.
* Policy Denied logs.

Admin Activity logs record administrative operations and are generally enabled automatically.

Data Access logging may require explicit configuration for relevant services and can generate significant volume.

Query audit logs:

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com"' \
  --limit=20 \
  --format=json
```

Filter denied operations:

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com/policy"' \
  --limit=20 \
  --format=json
```

The precise log names and filters should be verified against the service's audit log configuration.

# 🗁 Google Cloud Logging

Cloud Logging provides centralized log storage, search, analysis, and routing.

List recent log entries:

```bash
gcloud logging read \
  'severity>=WARNING' \
  --limit=50 \
  --format=json
```

Find entries associated with a resource:

```bash
gcloud logging read \
  'resource.type="gce_instance"' \
  --limit=50 \
  --format=json
```

Cloud Logging supports log sinks that route selected logs to supported destinations, including Cloud Storage, BigQuery, and Pub/Sub.

# 🗁 Google Cloud VPC Flow Logs

VPC Flow Logs provide network flow telemetry for supported Google Cloud networking resources.

They help investigate:

* Traffic between workloads.
* Unexpected outbound connections.
* Network access patterns.
* Communication between subnets.
* Potentially suspicious traffic.

Flow Logs are sampled and aggregated according to service behavior and configuration. They should not be treated as complete packet captures.

# 🗁 Security Command Center

Security Command Center provides security posture management, findings, and threat detection capabilities for supported Google Cloud environments.

It can help identify:

* Misconfigured resources.
* Vulnerability findings.
* Threat indicators.
* Exposed services.
* Security posture issues.

The available capabilities depend on the selected service tier and configuration.

# 🗁 Security Log Correlation

A single event rarely provides the complete picture of an incident.

Correlation combines events from different sources to establish relationships.

Example:

1. An account experiences repeated failed login attempts.
2. A successful login occurs from an unusual source address.
3. A privileged role is assigned.
4. A storage bucket policy is modified.
5. A large volume of data is accessed.

Individually, some events may appear legitimate. Together, they may indicate account compromise and data exfiltration.

```mermaid
flowchart TD
    A[Repeated Failed Logins]
    B[Unusual Successful Login]
    C[Privileged Role Assignment]
    D[Storage Policy Change]
    E[Large Data Access]
    F[Correlated Security Incident]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Correlation rules should account for time windows, identity relationships, resource context, and expected operational activity.

# 🗁 Common Security Detection Scenarios

| Scenario | Relevant Log Sources | Investigation Focus |
|---|---|---|
| Brute-force attempts | Authentication logs | Source IP and failed attempts |
| Privilege escalation | IAM audit logs | Role and policy changes |
| Public storage exposure | Audit and configuration logs | Bucket or container policy |
| Suspicious data access | Storage and database logs | Identity, volume, and target |
| Unusual network traffic | Flow and firewall logs | Source and destination |
| Key misuse | KMS audit logs | Key operations and principal |
| Resource deletion | Cloud audit logs | Actor and deletion sequence |
| Logging disabled | Audit and logging configuration | Configuration changes and missing events |

# 🗁 Security Logging Best Practices

**Enable relevant audit logs**

Enable the required management, data access, authentication, and security event categories.

**Centralize security logs**

Use a dedicated logging environment with controlled administrative access.

**Protect log storage**

Apply encryption, restricted permissions, and immutable retention where appropriate.

**Monitor logging configuration**

Detect changes that disable log collection, modify destinations, or reduce retention.

**Use consistent timestamps**

Normalize timestamps and synchronize systems using reliable time sources.

**Capture identity context**

Record the actor, service identity, role, and authentication context where available.

**Avoid sensitive information in logs**

Do not record passwords, private keys, access tokens, or unnecessary personal information.

**Define retention policies**

Align retention with legal, operational, and investigation requirements.

**Monitor log delivery**

Detect missing records, ingestion failures, and unexpected drops in event volume.

**Test detection rules**

Use controlled scenarios to confirm that expected events are collected and alerts are generated.

**Document investigation procedures**

Maintain clear procedures for searching, preserving, exporting, and analyzing evidence.

# 🗁 Common Security Logging Mistakes

**Collecting only application logs**

Cloud control-plane and identity events may remain invisible.

**Allowing administrators to delete audit records**

An attacker with administrative access may erase evidence.

**Ignoring data access events**

Important reads, exports, and deletions may not be recorded.

**Using insufficient retention**

Investigations may require evidence older than the configured retention period.

**Failing to monitor log delivery**

A logging pipeline may stop working without being noticed.

**Storing secrets in log messages**

Credentials and tokens may become accessible to users who can read logs.

**Treating every alert as a confirmed incident**

Alerts require validation and contextual investigation.

**Ignoring time synchronization**

Inconsistent timestamps make event correlation unreliable.

**Relying on one log source**

A single source rarely provides enough context for a complete investigation.

# 🗁 Troubleshooting Security Logs

| Problem | Possible Cause | Resolution |
|---|---|---|
| No audit events | Logging not enabled or wrong scope | Verify service and account configuration |
| Missing data access records | Data event category not enabled | Enable required data logging |
| Logs not reaching central storage | Delivery role or destination issue | Check permissions and routing |
| Access denied when querying logs | Insufficient IAM permissions | Review read and query permissions |
| Unexpected log gaps | Ingestion or delivery failure | Inspect pipeline health and service status |
| Logs disappear too early | Retention configuration | Review retention and archive policies |
| Duplicate events | Multiple collection paths | Check ingestion and deduplication |
| Queries return no results | Incorrect filters or table names | Validate schema and time range |
| Timestamps do not match | Time zone or clock differences | Normalize timestamps to UTC |
| Sensitive data appears in logs | Excessive application logging | Apply redaction and structured logging |

# 🗁 Practical Lab: AWS CloudTrail Investigation

**Objective**

Investigate recent AWS API activity using CloudTrail.

**Step 1: Inspect available trails**

```bash
aws cloudtrail describe-trails
```

**Step 2: Check trail delivery status**

```bash
aws cloudtrail get-trail-status \
  --name <trail-name>
```

**Step 3: Search recent events**

```bash
aws cloudtrail lookup-events \
  --max-results 50
```

**Step 4: Search for console login activity**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=ConsoleLogin
```

**Step 5: Inspect event details**

Review:

* Event time.
* Username or principal.
* Event name.
* Source IP address.
* AWS region.
* Error information.
* Request parameters.

**Step 6: Document the investigation**

Record the event, identity, affected resource, source address, and whether the activity was expected.

# 🗁 Practical Lab: Azure Activity Log Investigation

**Objective**

Review administrative activity in an Azure subscription.

**Step 1: List recent activity**

```bash
az monitor activity-log list \
  --max-events 50 \
  --output table
```

**Step 2: Filter failed operations**

```bash
az monitor activity-log list \
  --status Failed \
  --output json
```

**Step 3: Review resource group activity**

```bash
az monitor activity-log list \
  --resource-group <resource-group> \
  --output json
```

**Step 4: Identify the actor**

Inspect the caller, operation, timestamp, target resource, and status.

**Step 5: Document findings**

Record unexpected administrative operations and the actions required for investigation.

# 🗁 Practical Lab: Google Cloud Audit Log Investigation

**Objective**

Search Google Cloud audit events.

**Step 1: Read recent audit records**

```bash
gcloud logging read \
  'logName:"cloudaudit.googleapis.com"' \
  --limit=30 \
  --format=json
```

**Step 2: Filter by resource**

```bash
gcloud logging read \
  'resource.type="gce_instance"
   AND logName:"cloudaudit.googleapis.com"' \
  --limit=30 \
  --format=json
```

**Step 3: Review event fields**

Inspect:

* Principal identity.
* Method name.
* Resource name.
* Timestamp.
* Authentication information.
* Authorization information.
* Status.

**Step 4: Identify suspicious activity**

Look for unexpected resource modifications, denied operations, and unfamiliar principals.

# 🗁 Practical Lab: Design a Centralized Security Logging System

**Objective**

Design a centralized logging architecture for a multi-environment cloud deployment.

Required sources:

* Production account or project.
* Development account or project.
* IAM and authentication events.
* Network flow logs.
* Storage access logs.
* Application security logs.
* Key management events.

Suggested architecture:

```mermaid
flowchart TD
    Dev[Development Environment]
    Prod[Production Environment]
    Identity[Identity Provider]
    Network[Network Services]

    Collect[Central Log Collection]
    Store[Protected Log Archive]
    SIEM[SIEM Platform]
    Alerts[Security Alerts]
    Team[Security Operations]

    Dev --> Collect
    Prod --> Collect
    Identity --> Collect
    Network --> Collect

    Collect --> Store
    Store --> SIEM
    SIEM --> Alerts
    Alerts --> Team
```

Implementation tasks:

1. Define required log categories.
2. Configure log collection in each environment.
3. Create a central logging destination.
4. Apply least-privilege access.
5. Configure encryption and retention.
6. Protect logs against unauthorized deletion.
7. Create queries for suspicious activity.
8. Configure security alerts.
9. Test log delivery.
10. Document incident investigation procedures.

# 🗁 Security Logging Checklist

* [ ] Cloud audit logging is enabled.
* [ ] Authentication events are collected.
* [ ] Authorization events are collected.
* [ ] Administrative changes are recorded.
* [ ] Important data access events are collected.
* [ ] Network security logs are available.
* [ ] Key management events are recorded.
* [ ] Logs are centralized.
* [ ] Log storage is encrypted.
* [ ] Access to logs is restricted.
* [ ] Log deletion is controlled.
* [ ] Retention policies are configured.
* [ ] Log delivery is monitored.
* [ ] Timestamps are normalized.
* [ ] SIEM integration is configured where required.
* [ ] Detection rules are tested.
* [ ] Incident investigation procedures are documented.

# 🗁 Knowledge Check

1. What is the primary purpose of security logging?
2. What is the difference between security logs and audit logs?
3. Why should cloud control-plane events be collected?
4. What information should a security event contain?
5. What is centralized logging?
6. Why should log storage be protected against deletion?
7. What is the difference between management events and data access events?
8. Which AWS service records supported API activity?
9. Which Azure service records subscription-level administrative operations?
10. What are the main categories of Google Cloud Audit Logs?
11. What is the purpose of log normalization?
12. Why should logs from different sources be correlated?
13. What is a SIEM platform?
14. Why is log delivery monitoring important?
15. How can an organization protect sensitive information from appearing in logs?

# 🗁 Summary

Security logs provide essential visibility into cloud identities, infrastructure, applications, networks, and data access.

An effective logging architecture should collect relevant events, centralize records, protect log integrity, enforce retention policies, and support continuous analysis.

AWS CloudTrail, Azure Activity Log, and Google Cloud Audit Logs provide important audit capabilities. Cloud logging services, network telemetry, security analytics, and SIEM platforms extend that visibility.

Security logging is most effective when it is designed as a complete operational capability rather than a collection of isolated log files.

The next step is to turn important security events into actionable detections and alerts.

# Log Retention

Log retention is the process of storing log records for a defined period and managing their lifecycle according to operational, security, compliance, and business requirements.

Applications and infrastructure generate large volumes of logs continuously. Keeping every record indefinitely can increase storage costs, reduce search performance, and create unnecessary data-management complexity.

A log retention strategy defines how long logs are stored, where they are stored, when they are archived, and when they are permanently deleted.

# 🗁 What Is Log Retention?

Log retention determines the period during which collected log records remain available for searching, monitoring, investigation, and auditing.

For example:

```text
Application Logs
       |
       v
Centralized Log Storage
       |
       v
Hot Storage: 7 Days
       |
       v
Warm Storage: 30 Days
       |
       v
Cold Archive: 180 Days
       |
       v
Expiration and Deletion
```

The actual retention periods depend on the organization's requirements, storage capacity, and applicable policies.

# 🗁 Why Log Retention Matters

| Purpose | Benefit |
|---|---|
| Troubleshooting | Allows investigation of historical application failures |
| Security | Preserves evidence for security investigations |
| Auditing | Supports review of historical system activity |
| Compliance | Helps satisfy applicable data-retention requirements |
| Performance | Prevents unlimited growth of active log storage |
| Cost Management | Controls storage and indexing expenses |
| Incident Investigation | Provides historical context for security and operational incidents |

A well-designed retention policy balances accessibility, cost, and data-management requirements.

# 🗁 Types of Log Retention

Different log categories may require different retention periods.

| Log Category | Typical Consideration |
|---|---|
| Application Logs | Debugging and application support |
| Access Logs | Request history and traffic investigation |
| Security Logs | Security monitoring and investigations |
| Audit Logs | Accountability and audit requirements |
| Database Logs | Database troubleshooting and operational analysis |
| Infrastructure Logs | Server and network diagnostics |
| Container Logs | Application and container lifecycle investigation |

There is no universal retention period for each category. Organizations should define periods based on their actual operational, legal, and business requirements.

# 🗁 Log Lifecycle Management

Log lifecycle management covers the complete journey of a log record.

```mermaid
flowchart TD
    A["Log Generation"] --> B["Log Collection"]
    B --> C["Log Processing"]
    C --> D["Hot Storage"]
    D --> E["Warm Storage"]
    E --> F["Cold Archive"]
    F --> G["Retention Expiration"]
    G --> H["Secure Deletion"]
```

The lifecycle generally includes:

1. Log generation by applications and infrastructure.
2. Collection and forwarding to a logging platform.
3. Parsing, normalization, and enrichment.
4. Storage in an appropriate tier.
5. Migration to lower-cost storage when necessary.
6. Expiration according to retention policies.
7. Secure deletion after the retention period.

Not every logging architecture requires all storage tiers.

# 🗁 Hot, Warm, and Cold Storage

Log storage tiers balance search performance and storage cost.

<text weight="semibold">Hot Storage</text>

Hot storage contains recent logs that require frequent searching and fast access.

Characteristics:

* Fast indexing and search.
* Higher storage cost.
* Suitable for active troubleshooting.
* Often backed by high-performance disks.

<text weight="semibold">Warm Storage</text>

Warm storage contains older logs that are still regularly accessed but do not require the fastest search performance.

Characteristics:

* Lower cost than hot storage.
* Moderate search performance.
* Suitable for historical investigations.
* May use less expensive storage resources.

<text weight="semibold">Cold Storage</text>

Cold storage contains older records that are rarely accessed but must remain available.

Characteristics:

* Lower storage cost.
* Slower retrieval.
* Suitable for archival and compliance purposes.
* Often uses object storage or archival storage systems.

| Tier | Access Frequency | Performance | Relative Cost |
|---|---|---|---|
| Hot | High | Fast | High |
| Warm | Moderate | Moderate | Medium |
| Cold | Low | Slower | Low |

# 🗁 Retention Policy Design

A retention policy defines how long specific log categories remain stored.

A useful policy should specify:

* Log category.
* Data classification.
* Retention duration.
* Storage tier.
* Access requirements.
* Archive requirements.
* Expiration conditions.
* Deletion method.
* Policy owner.

Example:

| Log Category | Hot | Warm | Cold | Total Retention |
|---|---:|---:|---:|---:|
| Application Logs | 7 days | 23 days | 60 days | 90 days |
| Access Logs | 7 days | 23 days | 150 days | 180 days |
| Security Logs | 30 days | 60 days | 275 days | 365 days |
| Debug Logs | 3 days | 4 days | 0 days | 7 days |

These values are illustrative policy examples, not universal compliance requirements.

# 🗁 Factors Affecting Retention Periods

Several factors influence how long logs should be stored.

**Operational Requirements**

Production troubleshooting may require recent logs to remain searchable.

**Security Requirements**

Security investigations may require longer historical records.

**Compliance Requirements**

Applicable regulations, contracts, and organizational policies may define retention obligations.

**Storage Capacity**

Available disk and object storage capacity affects how much data can be retained.

**Log Volume**

High-volume applications generate more storage demand.

**Data Sensitivity**

Logs containing personal or confidential information require appropriate access controls and retention limits.

**Business Requirements**

Some historical records may be necessary for reporting, auditing, or customer support.

# 🗁 Estimating Log Storage Requirements

Log retention planning requires estimating daily log volume and total storage requirements.

A basic calculation is:

\[
\text{Storage Required} =
\text{Daily Log Volume}
\times
\text{Retention Days}
\]

Example:

* Daily log volume: 5 GB
* Retention period: 30 days

\[
5 \times 30 = 150\text{ GB}
\]

The estimated raw storage requirement is 150 GB.

Actual storage consumption can differ because of compression, indexing, replication, metadata, and storage-engine overhead.

A more practical planning model is:

\[
S = V \times D \times R \times O
\]

Where:

* \(S\) = Estimated storage capacity.
* \(V\) = Daily raw log volume.
* \(D\) = Retention duration in days.
* \(R\) = Replication factor.
* \(O\) = Storage overhead multiplier.

For example, assuming:

* Daily volume: 5 GB.
* Retention: 30 days.
* Replication factor: 2.
* Overhead multiplier: 1.3.

\[
S = 5 \times 30 \times 2 \times 1.3
\]

\[
S = 390\text{ GB}
\]

This is a planning estimate. Compression and indexing characteristics should be measured using actual workloads.

# 🗁 Log Rotation vs. Log Retention

Log rotation and log retention are related but different processes.

| Feature | Log Rotation | Log Retention |
|---|---|---|
| Purpose | Creates new log files and manages active files | Controls how long records are preserved |
| Main Concern | File size and file lifecycle | Storage duration and expiration |
| Trigger | Size, time, or other rotation conditions | Retention policy |
| Typical Action | Rename, compress, or reopen files | Archive or delete expired records |
| Example | Rotate application.log daily | Keep rotated logs for 30 days |

Log rotation controls individual log files. Log retention controls how long log data remains available.

# 🗁 Log Rotation in Linux

Linux systems commonly use `logrotate` to manage local log files.

A configuration example:

```text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

Explanation:

| Directive | Purpose |
|---|---|
| `daily` | Rotate logs daily |
| `rotate 14` | Retain up to 14 rotated files |
| `compress` | Compress rotated files |
| `delaycompress` | Delay compression until the next rotation |
| `missingok` | Do not report an error if a log file is missing |
| `notifempty` | Skip empty log files |
| `create` | Create a new log file with specified permissions |

Test a configuration:

```bash
sudo logrotate -d /etc/logrotate.d/myapp
```

Force rotation:

```bash
sudo logrotate -f /etc/logrotate.d/myapp
```

Run the configuration normally:

```bash
sudo logrotate /etc/logrotate.conf
```

The `rotate 14` directive retains rotated files, not necessarily 14 calendar days. Actual retention depends on the rotation schedule and whether files are empty or missing.

# 🗁 Managing Journald Retention

Systemd journal storage can be controlled using `journald` configuration.

Configuration file:

```text
/etc/systemd/journald.conf
```

Example:

```ini
[Journal]
Storage=persistent
SystemMaxUse=1G
SystemKeepFree=500M
SystemMaxFileSize=100M
MaxRetentionSec=30day
Compress=yes
```

Important settings:

| Setting | Purpose |
|---|---|
| `Storage` | Controls journal storage location and persistence |
| `SystemMaxUse` | Limits disk space used by persistent journal files |
| `SystemKeepFree` | Reserves available filesystem space |
| `SystemMaxFileSize` | Limits the size of individual journal files |
| `MaxRetentionSec` | Configures a maximum journal retention age |
| `Compress` | Enables compression where applicable |

Apply configuration changes:

```bash
sudo systemctl restart systemd-journald
```

Inspect journal disk usage:

```bash
journalctl --disk-usage
```

Remove archived journal files older than 30 days:

```bash
sudo journalctl --vacuum-time=30d
```

Limit journal storage to 500 MB:

```bash
sudo journalctl --vacuum-size=500M
```

Vacuum operations remove archived journal files. Active journal files may not be removed until they become archived.

# 🗁 Retention in Elasticsearch

Elasticsearch provides Index Lifecycle Management (ILM) to automate index transitions and expiration.

An ILM policy can define:

* Hot phase.
* Warm phase.
* Cold phase.
* Delete phase.

Example policy:

```json
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_primary_shard_size": "30gb",
            "max_age": "1d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "allocate": {
            "number_of_replicas": 0
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

This illustrative policy:

1. Rolls over the write index when it reaches the configured size or age.
2. Moves eligible indices into the warm phase after seven days.
3. Deletes eligible indices after 30 days.

The actual available lifecycle actions depend on the Elasticsearch version, cluster configuration, and storage architecture. Production policies should also account for replicas, snapshots, and recovery requirements.

# 🗁 Creating an ILM Policy

Create a lifecycle policy using the Elasticsearch API:

```http
PUT _ilm/policy/application-logs-policy
Content-Type: application/json
```

Example request body:

```json
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1d",
            "max_primary_shard_size": "30gb"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

Check the policy:

```http
GET _ilm/policy/application-logs-policy
```

Inspect lifecycle status:

```http
GET my-application-logs-*/_ilm/explain
```

A policy must be associated with an appropriate index template or index configuration. Rollover also requires a correctly configured rollover alias or data stream.

# 🗁 Data Streams and Log Retention

Elasticsearch data streams are designed for time-series data such as application and infrastructure logs.

A data stream generally consists of multiple backing indices.

Example:

```text
logs-application-production
    |
    +-- .ds-logs-application-production-2026.11.27-000001
    |
    +-- .ds-logs-application-production-2026.11.28-000002
    |
    +-- .ds-logs-application-production-2026.11.29-000003
```

Data streams support lifecycle management through appropriate index templates and ILM policies.

Benefits include:

* Automated rollover.
* Time-oriented data organization.
* Lifecycle policy integration.
* Easier management of high-volume log ingestion.
* Separation of active and historical data.

# 🗁 Retention in Object Storage

Object storage is commonly used for long-term log archives.

Examples include:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.
* S3-compatible private object storage.

A typical archival workflow:

```text
Centralized Log Platform
        |
        v
Export Historical Logs
        |
        v
Compress Log Files
        |
        v
Upload to Object Storage
        |
        v
Apply Lifecycle Policy
        |
        v
Expire Archived Objects
```

Object storage lifecycle policies can automatically transition objects to lower-cost storage classes or expire them after a defined period.

For example, an archival policy might:

* Keep recent objects in standard storage.
* Move older objects to an archival tier.
* Delete objects after the approved retention period.

Archive retrieval time and retrieval cost should be considered when selecting storage classes.

# 🗁 Compression and Log Retention

Compression reduces storage requirements for historical logs.

Common compression formats include:

| Format | Characteristics |
|---|---|
| gzip | Widely supported and suitable for general log compression |
| zstd | Offers configurable compression levels and fast decompression |
| xz | Often provides high compression ratios with higher processing cost |

Example:

```bash
gzip application.log
```

Compress multiple files:

```bash
gzip *.log
```

Decompress:

```bash
gunzip application.log.gz
```

Inspect compressed logs:

```bash
zcat application.log.gz
```

Search compressed logs:

```bash
zgrep "ERROR" application.log.gz
```

Compression is particularly useful for archived logs that do not require frequent access.

# 🗁 Secure Log Deletion

When logs reach the end of their approved retention period, they should be deleted according to the organization's data-management policy.

Important considerations include:

* Remove expired records from active storage.
* Apply expiration rules to archived copies.
* Consider snapshots and backup copies.
* Follow storage-provider deletion semantics.
* Restrict deletion permissions.
* Maintain evidence of retention-policy execution.
* Handle legal holds and investigation preservation requirements.

Deleting an index does not automatically guarantee that every copy has disappeared from snapshots, backups, replicas, or external archives.

Retention systems should define how all copies are handled.

# 🗁 Legal Holds and Retention Exceptions

A legal hold prevents relevant records from being deleted while they are required for an investigation, litigation, or another authorized purpose.

A retention system should support:

* Identifying affected records.
* Suspending normal expiration where required.
* Restricting access to preserved records.
* Recording who authorized the hold.
* Documenting the hold's scope.
* Releasing the hold when authorized.

Retention exceptions should be controlled and documented rather than implemented through undocumented manual changes.

# 🗁 Log Retention Security

Stored logs may contain sensitive operational and business information.

Security controls should include:

* Encryption in transit.
* Encryption at rest.
* Role-based access control.
* Restricted administrative privileges.
* Auditing of log access.
* Protection against unauthorized modification.
* Secure handling of archived data.
* Separation of log administration and application administration where appropriate.

Logs should not contain passwords, API keys, access tokens, or unnecessary personal information.

Data minimization should be applied before storage, not treated as something that retention policies can solve afterward.

# 🗁 Monitoring Log Storage Capacity

Log storage should be monitored continuously.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Daily Ingestion Volume | Measures incoming log data |
| Storage Utilization | Tracks consumed capacity |
| Available Disk Space | Detects capacity shortages |
| Index Growth | Identifies rapidly growing indices |
| Archive Size | Measures long-term storage usage |
| Expired Data Count | Tracks retention execution |
| Deletion Failures | Identifies lifecycle-management problems |
| Search Latency | Measures the impact of storage growth |

Example Linux commands:

Check filesystem usage:

```bash
df -h
```

Check directory size:

```bash
du -sh /var/log
```

Find large log files:

```bash
sudo find /var/log -type f -size +100M -print
```

Find files older than 30 days:

```bash
sudo find /var/log -type f -mtime +30 -print
```

These commands help inspect storage usage. They do not replace a centrally managed retention policy.

# 🗁 Common Log Retention Problems

| Problem | Cause | Solution |
|---|---|---|
| Disk becomes full | Logs grow without rotation or expiration | Configure rotation and retention |
| High storage costs | Excessive retention or indexing overhead | Optimize retention tiers and compression |
| Missing historical logs | Retention period is too short | Review investigation requirements |
| Old data remains searchable | Lifecycle policy is not applied correctly | Inspect lifecycle configuration |
| Logs disappear unexpectedly | Incorrect expiration settings | Validate policies before deployment |
| Archive retrieval is slow | Data stored in deep archival tiers | Define retrieval requirements |
| Duplicate archived records | Repeated export operations | Use reliable export and deduplication controls |
| Sensitive data remains stored | Incomplete deletion or backup policies | Include copies and archives in data lifecycle controls |

# 🗁 Log Retention Best Practices

* Define retention policies for each log category.
* Base retention periods on documented operational and business requirements.
* Separate hot, warm, and cold storage where appropriate.
* Configure automatic log rotation.
* Use lifecycle management for centralized log storage.
* Compress historical log files.
* Monitor ingestion volume and storage capacity.
* Test retention policies before production deployment.
* Verify that expiration works across indices, snapshots, and archives.
* Protect logs with encryption and access controls.
* Minimize sensitive data before it enters the logging pipeline.
* Document legal holds and retention exceptions.
* Review retention policies periodically.
* Maintain recovery procedures for archived logs.

# 🗁 Practical Log Retention Workflow

A production logging system can implement the following lifecycle:

```mermaid
flowchart TD
    A["Application and Infrastructure Logs"] --> B["Centralized Collection"]
    B --> C["Structured Processing"]
    C --> D["Hot Storage"]
    D --> E{"Retention Threshold Reached?"}
    E -->|No| D
    E -->|Yes| F["Move to Warm Storage"]
    F --> G{"Archive Required?"}
    G -->|Yes| H["Cold Storage or Object Archive"]
    G -->|No| I["Check Expiration Policy"]
    H --> I
    I --> J{"Legal Hold or Exception?"}
    J -->|Yes| K["Preserve and Review"]
    K --> I
    J -->|No| L["Secure Expiration and Deletion"]
```

A successful implementation should be measurable and auditable. Teams should periodically verify that logs are retained, archived, and deleted according to the approved policy.

# 🗁 Key Takeaways

* Log retention defines how long log records remain available.
* Retention policies balance operational needs, storage costs, security, and compliance.
* Hot, warm, and cold storage provide different performance and cost characteristics.
* Log rotation manages files, while log retention manages data lifetime.
* Linux `logrotate` and `journald` support local log lifecycle management.
* Elasticsearch ILM automates index rollover and lifecycle transitions.
* Object storage supports long-term log archiving.
* Compression reduces historical storage requirements.
* Secure deletion must account for snapshots, backups, and archived copies.
* Storage monitoring helps prevent capacity problems.
* A documented and tested retention policy makes log management predictable and auditable.

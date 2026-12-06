# Archive Storage

Archive storage is a low-cost storage tier designed for data that must be retained for long periods but is rarely accessed.

It is optimized for long-term retention rather than frequent application access.

Organizations use archive storage for:

* Regulatory and compliance records.
* Historical business documents.
* Long-term backups.
* Completed project data.
* Financial records.
* Security and audit logs.
* Historical media.
* Disaster recovery copies.
* Data that must be retained for legal or contractual reasons.

Archive storage generally offers lower storage prices than hot and cool storage, but retrieval may involve higher costs, longer delays, restoration operations, and minimum storage-duration requirements.

# 🗁 Archive Storage Fundamentals

### 🖆 What Is Archive Storage?

Archive storage is a storage class intended for data that is rarely retrieved.

Unlike hot and cool storage, archive storage may not provide immediate access to an object.

Depending on the service, retrieving archived data can require a restoration or rehydration operation before the object becomes available for normal access.

For example, a company may retain financial records for seven years. Employees rarely access records from previous years, but the organization must preserve them and retrieve them when required for audits.

Archive storage is suitable for this type of workload.

### 🖆 Characteristics

* Very low storage cost compared with online storage tiers.
* Designed for long-term data retention.
* Infrequent retrieval.
* Retrieval latency may range from milliseconds to hours or longer, depending on the tier.
* Retrieval and restoration charges may apply.
* Minimum storage-duration requirements may apply.
* Lifecycle policies can automate transitions.
* Retention and access controls are important.

Exact characteristics depend on the cloud provider and selected archive class.

# 🗁 Hot, Cool, and Archive Storage

| Feature | Hot | Cool | Archive |
|---|---|---|---|
| Access frequency | Frequent | Infrequent | Rare |
| Storage cost | Generally high | Lower | Generally lowest |
| Retrieval latency | Immediate | Usually immediate | May require restoration |
| Retrieval charges | Often lower | May apply | Often higher |
| Minimum duration | Service-dependent | May apply | Often longer |
| Typical workload | Active application data | Historical operational data | Long-term retention |

The correct storage class depends on access requirements, recovery objectives, retention periods, and total cost.

# 🗁 Archive Storage Architecture

A common storage architecture moves data through multiple tiers as its business value and access frequency change.

```mermaid
flowchart TD
    A["Application Creates Data"] --> B["Hot Storage"]
    B --> C{"Data Becomes Infrequently Accessed?"}
    C -->|No| B
    C -->|Yes| D["Cool Storage"]
    D --> E{"Long-Term Retention Required?"}
    E -->|No| F["Delete According to Policy"]
    E -->|Yes| G["Archive Storage"]
    G --> H{"Retrieval Required?"}
    H -->|No| G
    H -->|Yes| I["Restore or Rehydrate"]
    I --> J["Retrieve Data"]
    J --> K["Application or User"]
```

This design reduces storage expenses while preserving the ability to retrieve historical information.

# 🗁 Cloud Provider Archive Storage Services

Major cloud providers offer archive storage through their object-storage platforms.

### 🖆 Amazon S3 Glacier Storage Classes

Amazon S3 provides multiple archival storage classes.

Important classes include:

* **S3 Glacier Instant Retrieval:** For rarely accessed archive data that still requires millisecond retrieval.
* **S3 Glacier Flexible Retrieval:** For archive workloads where retrieval can take minutes to hours, depending on the retrieval option.
* **S3 Glacier Deep Archive:** For long-term retention where retrieval can take many hours.

These classes have different retrieval models, pricing, and minimum storage durations.

### 🖆 S3 Glacier Instant Retrieval

Suitable for archived data that is rarely accessed but must be available immediately.

Typical use cases:

* Medical images.
* Historical media.
* Long-term records requiring occasional rapid access.

Example upload:

```bash
aws s3 cp medical-image.dcm \
  s3://my-archive-bucket/medical/medical-image.dcm \
  --storage-class GLACIER_IR
```

Inspect the object:

```bash
aws s3api head-object \
  --bucket my-archive-bucket \
  --key medical/medical-image.dcm
```

### 🖆 S3 Glacier Flexible Retrieval

Designed for archival data where retrieval can take longer.

Common retrieval options include:

* Expedited.
* Standard.
* Bulk.

Availability and retrieval times depend on the selected option, service conditions, and current product limits.

Upload an object:

```bash
aws s3 cp historical-report.pdf \
  s3://my-archive-bucket/reports/historical-report.pdf \
  --storage-class GLACIER
```

Restore an archived object:

```bash
aws s3api restore-object \
  --bucket my-archive-bucket \
  --key reports/historical-report.pdf \
  --restore-request '{
    "Days": 5,
    "GlacierJobParameters": {
      "Tier": "Standard"
    }
  }'
```

Check restoration status:

```bash
aws s3api head-object \
  --bucket my-archive-bucket \
  --key reports/historical-report.pdf
```

The restore operation makes a temporary accessible copy for the requested period. The original archived object remains in its archive class.

### 🖆 S3 Glacier Deep Archive

Deep Archive is intended for data that must be retained for long periods and is rarely retrieved.

Typical use cases:

* Regulatory records.
* Historical financial documents.
* Long-term backups.
* Legal evidence.
* Historical research datasets.

Upload an object:

```bash
aws s3 cp compliance-record.pdf \
  s3://my-archive-bucket/compliance/compliance-record.pdf \
  --storage-class DEEP_ARCHIVE
```

Restore an object:

```bash
aws s3api restore-object \
  --bucket my-archive-bucket \
  --key compliance/compliance-record.pdf \
  --restore-request '{
    "Days": 7,
    "GlacierJobParameters": {
      "Tier": "Standard"
    }
  }'
```

Deep Archive restoration can take many hours. Applications must account for this delay.

### 🖆 Google Cloud Storage Archive

Google Cloud Storage Archive is designed for data that is accessed very rarely and retained for long periods.

Typical use cases:

* Long-term backups.
* Compliance archives.
* Historical datasets.
* Disaster recovery copies.
* Data retained for legal requirements.

Important characteristics:

* Online object access through the Cloud Storage API.
* Lower storage pricing than Standard, Nearline, and Coldline in suitable workloads.
* Retrieval and operation charges may apply.
* A minimum storage duration of 365 days.
* Lifecycle management support.

Unlike some traditional archive systems, Google Cloud Storage Archive does not require a separate object restoration process before reading an object.

Upload an object:

```bash
gcloud storage cp compliance-report.pdf \
  gs://my-archive-bucket/compliance-report.pdf \
  --storage-class=ARCHIVE
```

Inspect the object:

```bash
gcloud storage objects describe \
  gs://my-archive-bucket/compliance-report.pdf
```

The storage class and minimum-duration rules should be evaluated against the current bucket configuration and pricing.

### 🖆 Azure Blob Storage Archive Tier

Azure Blob Storage Archive is an offline storage tier for rarely accessed block blob data.

Typical use cases:

* Long-term compliance records.
* Historical documents.
* Old backups.
* Legal archives.
* Data that does not require immediate access.

Important characteristics:

* Very low storage cost.
* Offline access.
* Rehydration required before normal reading.
* Rehydration can take hours.
* Retrieval and rehydration charges may apply.
* Minimum storage-duration requirements apply.

Upload a blob using the Archive tier:

```bash
az storage blob upload \
  --account-name mystorageaccount \
  --container-name archive \
  --name old-record.pdf \
  --file ./old-record.pdf \
  --tier Archive \
  --auth-mode login
```

Inspect blob properties:

```bash
az storage blob show \
  --account-name mystorageaccount \
  --container-name archive \
  --name old-record.pdf \
  --auth-mode login
```

Rehydrate the blob to the Cool tier:

```bash
az storage blob set-tier \
  --account-name mystorageaccount \
  --container-name archive \
  --name old-record.pdf \
  --tier Cool \
  --rehydrate-priority Standard \
  --auth-mode login
```

Rehydration is asynchronous. The blob must finish rehydrating before it can be read normally.

Depending on the account configuration and operation, Azure also supports copying archived data into an online tier.

# 🗁 Archive Retrieval Models

Archive services do not all use the same retrieval model.

### 🖆 Immediate Access

Some archive classes allow data to be read immediately.

For example, S3 Glacier Instant Retrieval and Google Cloud Storage Archive support online access without the traditional restore workflow.

However, retrieval charges and other pricing conditions may still apply.

### 🖆 Restore-Based Access

Some archive classes require a restore operation.

The process generally involves:

1. Request restoration.
2. Wait for the restoration job.
3. Confirm that the object is accessible.
4. Download or read the restored object.
5. Allow the temporary restored copy to expire or manage its lifecycle.

### 🖆 Rehydration-Based Access

Some archive services require data to be moved into an online tier before it can be read.

For example, Azure Blob Archive requires rehydration into an online access tier.

### 🖆 Retrieval Comparison

| Service | Archive class | Access model |
|---|---|---|
| Amazon S3 | Glacier Instant Retrieval | Immediate |
| Amazon S3 | Glacier Flexible Retrieval | Restore-based |
| Amazon S3 | Glacier Deep Archive | Restore-based |
| Google Cloud Storage | Archive | Online access |
| Azure Blob Storage | Archive | Rehydration required |

Understanding these differences is essential when designing recovery workflows.

# 🗁 Retrieval Planning

Archive storage should be selected according to how quickly data must become available.

### 🖆 Recovery Time Objective

Recovery Time Objective (RTO) defines the maximum acceptable time to restore a service or dataset after an interruption.

For archive storage, retrieval time contributes to the overall recovery process.

For example, an application requiring historical documents within five minutes may not be compatible with an archive tier that requires several hours of restoration.

### 🖆 Recovery Point Objective

Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss measured in time.

Archive storage alone does not establish an appropriate RPO.

A backup strategy must determine how frequently data is copied into the archive and whether the archived copy is sufficiently recent.

### 🖆 Retrieval Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant S as Archive Storage
    participant R as Restore Service

    U->>A: Request historical document
    A->>S: Check object availability
    S-->>A: Object requires restoration
    A->>R: Submit restore request
    R-->>A: Restore job accepted
    R->>S: Prepare accessible copy
    S-->>A: Object available
    A->>S: Retrieve document
    S-->>A: Return document
    A-->>U: Deliver document
```

Applications should expose an appropriate pending or processing state when restoration is asynchronous.

# 🗁 Archive Storage Cost Model

Archive storage reduces the cost of retaining data, but the total cost includes more than the storage rate.

A simplified model is:

\[
C_{total} =
C_{storage} +
C_{retrieval} +
C_{requests} +
C_{transfer} +
C_{early\ deletion} +
C_{temporary\ storage}
\]

Depending on the provider, additional costs may include:

* Retrieval operations.
* Data transfer.
* Rehydration or restoration.
* Temporary restored copies.
* Minimum-duration charges.
* Metadata and request operations.

### 🖆 Storage Cost

Archive tiers generally offer a lower price per GB-month than hot and cool tiers.

This makes them attractive for large datasets with long retention periods.

### 🖆 Retrieval Cost

Retrieving archived data can be significantly more expensive than reading hot storage.

The cost may depend on:

* Retrieval volume.
* Retrieval priority.
* Archive class.
* Region.
* Request type.

### 🖆 Early Deletion Cost

Archive classes frequently have minimum storage durations.

For example, Amazon S3 Glacier Flexible Retrieval and Deep Archive have different minimum-duration requirements. Google Cloud Storage Archive and Azure Blob Archive also have their own retention-duration rules.

Deleting or transitioning objects before the applicable minimum duration may result in charges.

### 🖆 Temporary Restoration Cost

Some restore-based services maintain an accessible copy for a specified number of days.

The original archive copy and temporary restored copy can have separate billing implications.

# 🗁 Archive Storage and Backup Strategy

Archive storage is frequently used as part of a broader backup architecture.

A backup system may retain:

* Recent backups in hot storage.
* Intermediate recovery points in cool storage.
* Long-term recovery points in archive storage.

```mermaid
flowchart TD
    A["Production Data"] --> B["Backup Process"]
    B --> C["Recent Backups: Hot"]
    C --> D["Older Backups: Cool"]
    D --> E["Long-Term Backups: Archive"]
    E --> F["Retention and Compliance"]
    F --> G["Restore When Required"]
```

Archive storage should not be treated as a complete backup strategy by itself.

A reliable strategy also considers:

* Independent copies.
* Backup consistency.
* Encryption.
* Access separation.
* Retention policies.
* Recovery testing.
* Geographic redundancy.
* Protection against accidental deletion and malicious modification.

# 🗁 Security and Compliance

Archive storage frequently contains data that must be protected for several years.

### 🖆 Encryption

Use encryption at rest and in transit.

Consider:

* Provider-managed encryption.
* Customer-managed encryption keys.
* Key rotation.
* Key access policies.
* Secure API communication.

Encryption keys must remain available for the entire period in which archived data may need to be recovered.

### 🖆 Access Control

Apply least-privilege permissions.

Recommended controls:

* Restrict archive read permissions.
* Separate restore and delete permissions.
* Use dedicated workload identities.
* Audit access and administrative operations.
* Prevent unauthorized public access.
* Require approval for sensitive deletion operations.

### 🖆 Retention Policies

Retention requirements may come from:

* Government regulations.
* Financial regulations.
* Legal agreements.
* Organizational policies.
* Industry standards.

Use appropriate retention controls and legal holds where supported.

### 🖆 Immutability

Immutable storage prevents data from being modified or deleted during a configured retention period.

It can protect archive data against:

* Accidental deletion.
* Unauthorized modification.
* Ransomware-related deletion attempts.
* Malicious administrative activity.

Examples include S3 Object Lock and Azure immutable blob storage. Google Cloud Storage also provides retention policies and object retention controls.

Immutability settings must be designed carefully because they can prevent legitimate deletion or modification.

# 🗁 Archive Storage Use Cases

### 🖆 Regulatory Compliance

Organizations retain records for legally required periods.

Archive storage reduces the cost of preserving historical records that are rarely accessed.

### 🖆 Long-Term Backups

Older recovery points can be retained in archive storage when the recovery time requirements permit delayed retrieval.

### 🖆 Historical Analytics

Completed datasets can be archived after active analysis has finished.

### 🖆 Media Preservation

Organizations can retain old video, audio, images, and digital assets for long periods.

### 🖆 Security Logs

Older security and audit logs can be retained for investigations and compliance.

### 🖆 Research Data

Research organizations may preserve large datasets that are accessed only occasionally.

# 🗁 Common Mistakes

### 🖆 Ignoring Retrieval Delays

Archive storage may not satisfy applications requiring immediate access.

Always evaluate the actual retrieval model.

### 🖆 Using Archive for Active Data

Frequently accessed data can become expensive when retrieval charges are considered.

### 🖆 Ignoring Minimum Duration

Early deletion may trigger additional charges.

### 🖆 Assuming All Archive Tiers Work the Same Way

Some services offer immediate online access, while others require restoration or rehydration.

### 🖆 Forgetting Encryption Key Availability

Encrypted archive data may become unrecoverable if its encryption keys are deleted or inaccessible.

### 🖆 Treating Archive as a Backup

An archive copy does not automatically provide independent recovery protection.

### 🖆 Failing to Test Restoration

An untested restore process can fail when the organization needs it most.

### 🖆 Ignoring Metadata

Archived objects should retain useful identifiers, timestamps, ownership information, and application context.

# 🗁 Best Practices

* Use archive storage for rarely accessed data.
* Select a tier according to retrieval requirements.
* Estimate storage, retrieval, and restoration costs.
* Understand minimum storage-duration rules.
* Automate archival using lifecycle policies.
* Protect archived data with encryption.
* Use least-privilege access controls.
* Apply retention policies and immutability where appropriate.
* Preserve encryption keys and recovery metadata.
* Maintain independent backup copies for critical workloads.
* Test restoration procedures regularly.
* Monitor archive growth and retrieval expenses.
* Document recovery responsibilities and expected retrieval times.

# 🗁 Practical Lab: Archive and Restore an Object with Amazon S3

This lab demonstrates uploading an object to S3 Glacier Flexible Retrieval and restoring it.

### 🖆 Prerequisites

* An AWS account.
* AWS CLI installed.
* AWS credentials configured.
* An S3 bucket.
* Permissions to upload, inspect, restore, and retrieve objects.

Verify the CLI:

```bash
aws --version
```

Verify authentication:

```bash
aws sts get-caller-identity
```

### 🖆 Step 1: Create a Sample File

```bash
echo "Long-term archival document" > archive-report.txt
```

### 🖆 Step 2: Upload to Glacier Flexible Retrieval

```bash
aws s3 cp archive-report.txt \
  s3://my-archive-bucket/reports/archive-report.txt \
  --storage-class GLACIER
```

### 🖆 Step 3: Inspect the Object

```bash
aws s3api head-object \
  --bucket my-archive-bucket \
  --key reports/archive-report.txt
```

Review the storage class and object metadata.

### 🖆 Step 4: Request Restoration

```bash
aws s3api restore-object \
  --bucket my-archive-bucket \
  --key reports/archive-report.txt \
  --restore-request '{
    "Days": 3,
    "GlacierJobParameters": {
      "Tier": "Standard"
    }
  }'
```

The request starts an asynchronous restoration process.

### 🖆 Step 5: Check Restoration Status

```bash
aws s3api head-object \
  --bucket my-archive-bucket \
  --key reports/archive-report.txt
```

Check the `Restore` field.

The object becomes downloadable after restoration completes.

### 🖆 Step 6: Retrieve the Restored Object

```bash
aws s3 cp \
  s3://my-archive-bucket/reports/archive-report.txt \
  ./restored-report.txt
```

Verify its contents:

```bash
cat restored-report.txt
```

### 🖆 Step 7: Review the Object

```bash
aws s3api head-object \
  --bucket my-archive-bucket \
  --key reports/archive-report.txt
```

Confirm that the original object remains in the archive storage class and inspect its restoration status.

### 🖆 Step 8: Clean Up

Remove the test object when it is no longer required:

```bash
aws s3 rm \
  s3://my-archive-bucket/reports/archive-report.txt
```

Consider minimum storage-duration charges before deleting the object.

# 🗁 Knowledge Check

1. What is archive storage?
2. How does archive storage differ from cool storage?
3. What is the purpose of Amazon S3 Glacier Deep Archive?
4. What is the difference between S3 Glacier Flexible Retrieval and Glacier Instant Retrieval?
5. Does Google Cloud Storage Archive require a separate restoration operation before reading an object?
6. Why must Azure Blob Archive data be rehydrated?
7. What is the difference between restoration and rehydration?
8. How do minimum storage-duration requirements affect archive costs?
9. Why should encryption keys be preserved for archived data?
10. How does archive storage support long-term backup retention?

# 🗁 Summary

Archive storage provides a cost-efficient way to retain data that is rarely accessed but must remain available for future business, legal, or operational requirements.

Amazon S3 Glacier classes, Google Cloud Storage Archive, and Azure Blob Storage Archive provide different archival capabilities and retrieval models.

The most important design considerations are retrieval latency, restoration requirements, retention duration, security, immutability, and total cost.

A well-designed archival strategy combines automated lifecycle management, access controls, encryption, independent backup protection, and regularly tested recovery procedures.

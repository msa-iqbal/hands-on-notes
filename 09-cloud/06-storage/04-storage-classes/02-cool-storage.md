# Cool Storage

Cool storage is a storage tier designed for data that is accessed less frequently than active application data but still needs to remain readily available.

It provides a balance between storage cost and retrieval accessibility.

Cool storage is commonly used for:

* Older application documents.
* Historical reports.
* Infrequently accessed media.
* Previous application releases.
* Periodic backups.
* Compliance records.
* Historical analytics datasets.
* Data retained for business or operational purposes.

Cool storage generally has a lower storage price than hot storage, but may introduce additional costs or restrictions for data retrieval, transactions, and early deletion.

# 🗁 Cool Storage Fundamentals

### 🖆 What Is Cool Storage?

Cool storage is optimized for data with relatively low access frequency.

Unlike archive storage, cool storage usually keeps data online and accessible without a separate restoration workflow.

For example, an organization may store its latest operational reports in hot storage and move older reports to a cool tier.

Users can still retrieve those reports when necessary, but the organization pays a lower storage rate for data that is rarely accessed.

### 🖆 Characteristics

* Lower storage cost than comparable hot tiers.
* Online data access in supported services.
* Suitable for infrequent reads.
* May include retrieval charges.
* May have minimum storage-duration requirements.
* May have different availability or redundancy options.
* Supports lifecycle-based transitions in many object-storage services.

Exact behavior depends on the provider, storage product, region, and selected redundancy configuration.

# 🗁 Hot vs Cool Storage

| Feature | Hot Storage | Cool Storage |
|---|---|---|
| Access frequency | Frequent | Infrequent |
| Storage price | Generally higher | Generally lower |
| Retrieval charges | Often lower or absent | May be higher |
| Access behavior | Online | Usually online |
| Minimum storage duration | Depends on service | May apply |
| Typical workload | Active application data | Historical or infrequently accessed data |

The appropriate tier depends on the total cost of storing and retrieving the data, not simply the storage price.

# 🗁 Cool Storage Architecture

A common design stores newly created objects in hot storage and transitions older objects into a cool tier.

```mermaid id="m0x8ay"
flowchart TD
    App["Application"] --> Upload["Upload Object"]
    Upload --> Hot["Hot Storage"]
    Hot --> Monitor["Monitor Object Access"]
    Monitor --> Decision{"Access Frequency Decreases?"}
    Decision -->|No| Hot
    Decision -->|Yes| Cool["Cool Storage"]
    Cool --> Retrieve["Retrieve When Required"]
    Retrieve --> App
```

This approach allows frequently accessed data to remain in a performance-oriented tier while older data uses a lower-cost storage class.

# 🗁 Cloud Provider Cool Storage Services

Cloud providers use different names and pricing models for infrequent-access storage.

### 🖆 Amazon S3 Infrequent Access Classes

Amazon S3 offers several storage classes for infrequently accessed data.

Important examples include:

* **S3 Standard-IA:** For infrequently accessed data requiring rapid access and multi-Availability Zone resilience.
* **S3 One Zone-IA:** For infrequently accessed data that can tolerate storage in a single Availability Zone.
* **S3 Glacier Instant Retrieval:** Designed for rarely accessed archive data that still requires millisecond retrieval.

Standard-IA and One Zone-IA are online access tiers. Glacier Instant Retrieval belongs to the S3 Glacier family and has its own pricing and minimum-duration characteristics.

### 🖆 🗁 S3 Standard-IA

Typical use cases:

* Long-term application documents.
* Disaster recovery copies.
* Historical reports.
* Infrequently accessed media.

Upload an object using Standard-IA:

```bash
aws s3 cp report.pdf \
  s3://my-storage-bucket/archive/report.pdf \
  --storage-class STANDARD_IA
```

Inspect the object:

```bash
aws s3api head-object \
  --bucket my-storage-bucket \
  --key archive/report.pdf
```

### 🖆 🗁 S3 One Zone-IA

One Zone-IA stores data in a single Availability Zone.

It may be appropriate for reproducible or secondary data that does not require multi-AZ storage resilience.

Upload an object:

```bash
aws s3 cp processed-data.csv \
  s3://my-storage-bucket/processed/processed-data.csv \
  --storage-class ONEZONE_IA
```

Do not use One Zone-IA as the only copy of irreplaceable data.

### 🖆 Google Cloud Storage Nearline

Google Cloud Storage Nearline is designed for data that is accessed infrequently.

Typical use cases:

* Monthly reports.
* Backup data.
* Historical datasets.
* Disaster recovery copies.

Key characteristics:

* Online object access.
* Lower storage pricing than Standard in suitable workloads.
* Retrieval and operation charges.
* A minimum storage duration of 30 days.
* Lifecycle management support.

Upload an object with Nearline storage:

```bash
gcloud storage cp report.pdf \
  gs://my-storage-bucket/report.pdf \
  --storage-class=NEARLINE
```

Inspect the object:

```bash
gcloud storage objects describe \
  gs://my-storage-bucket/report.pdf
```

Change an object's storage class where supported:

```bash
gcloud storage objects update \
  gs://my-storage-bucket/report.pdf \
  --storage-class=NEARLINE
```

Google Cloud Storage class names and transition behavior should be checked against the current bucket and object configuration.

### 🖆 Azure Blob Storage Cool Tier

Azure Blob Storage provides the Cool access tier for supported block blobs.

It is intended for data that is stored for a relatively long period and accessed infrequently.

Key characteristics:

* Online access.
* Lower storage costs than Hot in suitable workloads.
* Potentially higher read and retrieval costs.
* Minimum storage-duration requirements.
* Lifecycle management support.

Typical use cases:

* Historical documents.
* Older reports.
* Infrequently accessed media.
* Long-term application data.

Upload a blob to the Cool tier:

```bash
az storage blob upload \
  --account-name mystorageaccount \
  --container-name documents \
  --name old-report.pdf \
  --file ./old-report.pdf \
  --tier Cool \
  --auth-mode login
```

Inspect blob properties:

```bash
az storage blob show \
  --account-name mystorageaccount \
  --container-name documents \
  --name old-report.pdf \
  --auth-mode login
```

Change the access tier:

```bash
az storage blob set-tier \
  --account-name mystorageaccount \
  --container-name documents \
  --name old-report.pdf \
  --tier Cool \
  --auth-mode login
```

Azure tier availability and minimum-duration rules depend on the account type, region, and blob configuration.

# 🗁 Access Patterns

Cool storage is useful when data is accessed occasionally rather than continuously.

### 🖆 Infrequent Reads

A document may be uploaded once and retrieved only when needed.

For example, an organization may retain monthly financial reports for several years.

### 🖆 Periodic Access

Some datasets are accessed on a predictable schedule.

Examples:

* Monthly analytics reports.
* Quarterly compliance documents.
* Weekly backup verification.
* Annual operational reviews.

### 🖆 Unpredictable Access

Other datasets are rarely accessed but may need to be retrieved unexpectedly.

Examples:

* Historical customer records.
* Older project documents.
* Incident investigation data.

For unpredictable access, evaluate retrieval costs and operational requirements before selecting a cool tier.

# 🗁 Retrieval Costs

Cool storage can reduce storage costs while increasing the cost of accessing stored data.

### 🖆 Storage Cost

Storage cost is generally calculated according to the amount of data retained over time.

For example, a service may charge per GB-month.

### 🖆 Retrieval Cost

Some cool storage classes charge for data retrieval.

The cost may depend on:

* Amount of data retrieved.
* Retrieval request type.
* Storage class.
* Region.
* Data transfer destination.

### 🖆 Request Costs

Operations such as listing, reading, and updating objects may have separate charges.

### 🖆 Early Deletion Charges

Some storage classes impose a minimum storage duration.

Deleting or transitioning an object before that duration ends may result in an early deletion charge.

### 🖆 Total Cost Model

A simplified cost model is:

\[
C_{total} =
C_{storage} +
C_{retrieval} +
C_{requests} +
C_{transfer} +
C_{early\ deletion}
\]

The actual billing model differs by provider and storage class.

### 🖆 Example Cost Comparison

Assume an organization stores 1 TB of historical documents.

| Cost factor | Hot storage | Cool storage |
|---|---|---|
| Monthly storage cost | Higher | Lower |
| Monthly retrieval volume | Frequent | Low |
| Retrieval charges | Often lower | May be higher |
| Minimum duration | Service-dependent | May apply |
| Best fit | Active documents | Historical documents |

Cool storage is advantageous when reduced storage cost exceeds additional retrieval and operational costs.

# 🗁 Minimum Storage Duration

Some cool storage classes require objects to remain stored for a minimum period.

Examples of published minimum-duration characteristics include:

| Storage class | Example minimum duration |
|---|---:|
| Amazon S3 Standard-IA | 30 days |
| Amazon S3 One Zone-IA | 30 days |
| Google Cloud Storage Nearline | 30 days |
| Azure Blob Storage Cool | 30 days for applicable configurations |

These are service-level characteristics, not universal rules for all storage products. Verify the current pricing and conditions before deployment.

### 🖆 Why Minimum Duration Matters

Consider an object uploaded to a cool tier and deleted after five days.

If its storage class has a 30-day minimum duration, early deletion charges may apply to the remaining period.

Therefore, cool storage should be selected based on expected retention duration as well as access frequency.

# 🗁 Lifecycle Management

Lifecycle policies automatically move objects between storage classes according to age, access-related criteria where supported, or other configured conditions.

Example lifecycle:

```mermaid id="j8p7qz"
flowchart TD
    A["Object Created"] --> B["Hot Storage"]
    B --> C["After 30 Days"]
    C --> D["Cool Storage"]
    D --> E{"Still Required?"}
    E -->|Yes| F["Retain"]
    E -->|No| G["Delete According to Policy"]
```

A lifecycle policy reduces the need for manual storage-tier management.

### 🖆 Example AWS Lifecycle Configuration

The following example transitions objects under the `reports/` prefix to Standard-IA after 30 days.

```json
{
  "Rules": [
    {
      "ID": "reports-to-standard-ia",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "reports/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        }
      ]
    }
  ]
}
```

Apply the configuration:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-storage-bucket \
  --lifecycle-configuration file://lifecycle.json
```

Before applying a policy, verify minimum-duration rules and whether the transition is appropriate for the object workload.

# 🗁 Security Considerations

Cool storage frequently contains historical business records, backups, and documents that remain sensitive.

### 🖆 Access Control

* Apply least-privilege permissions.
* Restrict access to authorized users and workloads.
* Use IAM roles or managed identities.
* Separate read and delete permissions.
* Audit object access.
* Avoid public access unless explicitly required.

### 🖆 Encryption

Use encryption at rest and secure transport.

Consider:

* Provider-managed encryption keys.
* Customer-managed encryption keys.
* Key rotation.
* Key access policies.
* TLS for API communication.

### 🖆 Retention and Deletion

Historical data may be subject to legal, contractual, or regulatory retention requirements.

Coordinate lifecycle deletion with retention policies and legal holds.

### 🖆 Backup and Recovery

A cool tier is not automatically an independent backup.

Protect important data using appropriate backup, versioning, replication, and recovery procedures.

# 🗁 Common Use Cases

### 🖆 Historical Reports

Organizations retain reports that are rarely accessed but may be required for audits or business analysis.

### 🖆 Application Documents

Older user uploads can move to cool storage when access frequency decreases.

### 🖆 Backup Retention

Recent backups may remain in hot storage while older recovery points move to a lower-cost tier.

### 🖆 Analytics Data

Completed analytics datasets can move from hot to cool storage after active processing ends.

### 🖆 Disaster Recovery Copies

Secondary copies can use cool storage when recovery requirements permit occasional retrieval.

However, ensure that retrieval latency and cost are compatible with the disaster recovery objectives.

# 🗁 Common Mistakes

### 🖆 Moving Data Too Early

Recently created objects may still receive frequent access.

Moving them immediately to cool storage can increase retrieval costs.

### 🖆 Ignoring Retrieval Charges

A lower storage price does not guarantee lower total cost.

Estimate expected retrieval volume and operation costs.

### 🖆 Ignoring Minimum Duration

Deleting objects early may trigger additional charges.

### 🖆 Using Cool Storage for Active Applications

Frequently accessed application data may be more economical in hot storage.

### 🖆 Treating Cool Storage as Archive Storage

Cool storage is usually online, while archive tiers may require restoration.

Choose the correct class according to access latency and recovery requirements.

### 🖆 Ignoring Redundancy

Some low-cost classes have reduced redundancy.

For example, S3 One Zone-IA stores data in a single Availability Zone. The risk profile must be acceptable for the workload.

# 🗁 Best Practices

* Use cool storage for infrequently accessed data.
* Estimate retrieval volume before choosing a tier.
* Understand minimum storage-duration rules.
* Automate transitions using lifecycle policies.
* Monitor storage and retrieval costs.
* Maintain appropriate redundancy.
* Use encryption and least-privilege access.
* Verify retention requirements before deleting data.
* Test retrieval procedures.
* Keep recovery-critical data accessible within required recovery times.
* Review storage-class selection periodically.

# 🗁 Practical Lab: Manage Cool Storage with AWS S3

This lab demonstrates uploading an object to S3 Standard-IA, inspecting it, retrieving it, and reviewing the lifecycle configuration.

### 🖆 Prerequisites

* An AWS account.
* AWS CLI installed.
* AWS credentials configured.
* An S3 bucket.
* Permissions for object operations and lifecycle management.

Verify AWS CLI:

```bash
aws --version
```

Verify authentication:

```bash
aws sts get-caller-identity
```

### 🖆 Step 1: Create a Sample File

```bash
echo "Historical business report" > historical-report.txt
```

### 🖆 Step 2: Upload to Standard-IA

```bash
aws s3 cp historical-report.txt \
  s3://my-storage-bucket/reports/historical-report.txt \
  --storage-class STANDARD_IA
```

### 🖆 Step 3: Inspect Object Metadata

```bash
aws s3api head-object \
  --bucket my-storage-bucket \
  --key reports/historical-report.txt
```

Review the `StorageClass` field.

### 🖆 Step 4: Retrieve the Object

```bash
aws s3 cp \
  s3://my-storage-bucket/reports/historical-report.txt \
  ./retrieved-report.txt
```

Inspect its contents:

```bash
cat retrieved-report.txt
```

### 🖆 Step 5: Compare Storage Classes

Upload another object to Standard:

```bash
aws s3 cp historical-report.txt \
  s3://my-storage-bucket/reports/active-report.txt \
  --storage-class STANDARD
```

Inspect both objects:

```bash
aws s3api head-object \
  --bucket my-storage-bucket \
  --key reports/active-report.txt
```

```bash
aws s3api head-object \
  --bucket my-storage-bucket \
  --key reports/historical-report.txt
```

### 🖆 Step 6: Configure Lifecycle Management

Create `lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "reports-to-standard-ia",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "reports/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        }
      ]
    }
  ]
}
```

Apply the lifecycle configuration:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-storage-bucket \
  --lifecycle-configuration file://lifecycle.json
```

Inspect it:

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket my-storage-bucket
```

The policy applies to eligible objects according to their age and lifecycle evaluation. It does not immediately transition newly uploaded objects.

### 🖆 Step 7: Clean Up

Remove the test objects when they are no longer required:

```bash
aws s3 rm \
  s3://my-storage-bucket/reports/historical-report.txt
```

```bash
aws s3 rm \
  s3://my-storage-bucket/reports/active-report.txt
```

If the lifecycle configuration was created only for this lab, remove it:

```bash
aws s3api delete-bucket-lifecycle \
  --bucket my-storage-bucket
```

Account for any minimum-duration or early deletion charges before removing objects.

# 🗁 Knowledge Check

1. What is cool storage?
2. How does cool storage differ from hot storage?
3. Why can retrieval charges apply to cool storage?
4. What is Amazon S3 Standard-IA?
5. What is the purpose of Google Cloud Storage Nearline?
6. What is the Azure Blob Cool tier designed for?
7. What is a minimum storage duration?
8. How can lifecycle policies reduce storage costs?
9. Why is S3 One Zone-IA unsuitable as the only copy of critical data?
10. Why should retrieval costs be included in storage planning?

# 🗁 Summary

Cool storage provides a lower-cost option for data that is accessed infrequently but still needs online availability.

Amazon S3 Standard-IA, Google Cloud Storage Nearline, and Azure Blob Storage Cool are examples of cool or infrequent-access storage options.

Selecting an appropriate class requires evaluating access frequency, retrieval charges, minimum storage duration, redundancy, retention requirements, and recovery objectives.

Lifecycle policies and access monitoring help organizations balance storage costs with operational requirements.

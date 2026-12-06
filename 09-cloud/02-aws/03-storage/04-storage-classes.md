# AWS Storage Classes

AWS provides multiple storage classes across its storage services to accommodate different data access patterns, performance requirements, availability needs, and cost constraints.

A storage class defines how data is stored and optimized within a storage service.

Selecting the appropriate storage class is important for balancing:

* Storage cost.
* Data retrieval cost.
* Access frequency.
* Availability.
* Durability.
* Performance.
* Data retention requirements.

AWS storage classes are available in services such as Amazon S3 and Amazon EFS. Amazon EBS uses volume types rather than storage classes.

# 🗁 What Is a Storage Class?

A storage class is a storage configuration optimized for a particular workload or data access pattern.

For example:

* Frequently accessed data needs immediate access.
* Infrequently accessed data can use lower-cost storage.
* Long-term archival data can use archival storage.
* Shared application files may require an elastic file storage class.

Choosing a storage class based on actual usage can significantly reduce infrastructure costs.

# 🗁 AWS Storage Service Categories

AWS offers different storage services for different data models.

| Service | Storage Model | Configuration Options |
|---|---|---|
| Amazon S3 | Object storage | S3 storage classes |
| Amazon EBS | Block storage | EBS volume types |
| Amazon EFS | File storage | EFS storage classes |
| Amazon FSx | Managed file systems | Service-specific storage options |
| AWS Backup | Backup management | Backup storage and lifecycle policies |

Storage classes should not be confused with storage services. A service defines the storage capability, while a storage class or volume type defines how the storage is optimized.

# 🗁 Amazon S3 Storage Classes

Amazon S3 provides multiple storage classes for different access patterns.

# 🗁 S3 Standard

S3 Standard is designed for frequently accessed data.

Characteristics:

* High durability.
* High availability.
* Low-latency access.
* No minimum storage duration.
* No retrieval fee.

Use cases:

* Websites.
* Mobile applications.
* Frequently accessed documents.
* Application assets.
* Data analytics.

Example:

```bash
aws s3 cp report.pdf s3://my-bucket/reports/report.pdf \
  --storage-class STANDARD
```

# 🗁 S3 Intelligent-Tiering

S3 Intelligent-Tiering automatically moves objects between access tiers based on observed access patterns.

It is useful when access frequency is unpredictable or changes over time.

Characteristics:

* Automatic tier optimization.
* No retrieval charges for the frequent, infrequent, and archive instant access tiers.
* Small monthly monitoring and automation charges per eligible object.
* Optional asynchronous archive tiers.
* Suitable for changing access patterns.

Use cases:

* Large application datasets.
* Data lakes.
* User-generated content.
* Long-lived business data.

The Archive Access and Deep Archive Access tiers are optional and require configuration. Objects in those tiers must be restored before normal access.

# 🗁 S3 Standard-Infrequent Access

S3 Standard-IA is designed for data that is accessed less frequently but requires rapid retrieval when needed.

Characteristics:

* High durability.
* Multi-AZ storage.
* Millisecond access.
* Lower storage cost than S3 Standard.
* Retrieval charges.
* Minimum storage duration of 30 days.
* Minimum billable object size of 128 KB.

Use cases:

* Backups.
* Disaster recovery data.
* Older application files.
* Long-term business documents.

# 🗁 S3 One Zone-Infrequent Access

S3 One Zone-IA stores data in a single Availability Zone.

Characteristics:

* Lower storage cost than S3 Standard-IA.
* Data stored in one Availability Zone.
* Millisecond access.
* Retrieval charges.
* Minimum storage duration of 30 days.
* Minimum billable object size of 128 KB.

Use cases:

* Re-creatable data.
* Secondary copies of data.
* Non-critical application files.
* Data that can be recovered from another source.

It is not appropriate as the only copy of critical data requiring multi-AZ resilience.

# 🗁 S3 Glacier Instant Retrieval

S3 Glacier Instant Retrieval is designed for archival data that is accessed rarely but must be retrieved immediately when needed.

Characteristics:

* Millisecond retrieval.
* Lower storage cost than frequent-access classes.
* Retrieval charges.
* Minimum storage duration of 90 days.
* Minimum billable object size of 128 KB.

Use cases:

* Medical images.
* Archived documents.
* Historical business records.
* Digital assets accessed occasionally.

# 🗁 S3 Glacier Flexible Retrieval

S3 Glacier Flexible Retrieval is designed for archival data where retrieval can take minutes to hours.

Retrieval options include:

* Expedited.
* Standard.
* Bulk.

Characteristics:

* Low-cost archival storage.
* Multiple retrieval options.
* Asynchronous restoration.
* Minimum storage duration of 90 days.

Use cases:

* Long-term backups.
* Disaster recovery archives.
* Historical datasets.
* Compliance records.

# 🗁 S3 Glacier Deep Archive

S3 Glacier Deep Archive is designed for long-term archival data that is rarely accessed.

Characteristics:

* Very low storage cost.
* Retrieval generally takes hours.
* Asynchronous restoration.
* Minimum storage duration of 180 days.

Use cases:

* Regulatory archives.
* Long-term financial records.
* Historical data.
* Compliance backups.

# 🗁 S3 Express One Zone

S3 Express One Zone is a high-performance S3 storage class designed for latency-sensitive workloads that require frequent data access within a single Availability Zone.

Characteristics:

* Single Availability Zone storage.
* High request performance.
* Low-latency data access.
* Directory bucket architecture.
* Designed for performance-intensive workloads.

Use cases:

* Machine learning workloads.
* High-performance computing.
* Data analytics.
* Latency-sensitive applications.

# 🗁 Comparing S3 Storage Classes

| Storage Class | Access Pattern | Availability Scope | Retrieval |
|---|---|---|---|
| Standard | Frequent | Multi-AZ | Immediate |
| Intelligent-Tiering | Changing or unknown | Depends on tier | Immediate or asynchronous |
| Standard-IA | Infrequent | Multi-AZ | Immediate |
| One Zone-IA | Infrequent | Single AZ | Immediate |
| Glacier Instant Retrieval | Rare | Multi-AZ | Immediate |
| Glacier Flexible Retrieval | Archival | Multi-AZ | Minutes to hours |
| Glacier Deep Archive | Very rare | Multi-AZ | Hours |
| Express One Zone | High-performance | Single AZ | Immediate |

# 🗁 Choosing an S3 Storage Class

The correct storage class depends on access frequency, retrieval requirements, durability expectations, and cost.

```mermaid
flowchart TD
    A["Choose S3 Storage Class"] --> B{"How frequently is data accessed?"}
    B -->|"Frequently"| C["S3 Standard"]
    B -->|"Unknown or Changing"| D["S3 Intelligent-Tiering"]
    B -->|"Infrequently"| E{"Must data be multi-AZ?"}
    E -->|"Yes"| F["S3 Standard-IA"]
    E -->|"No"| G["S3 One Zone-IA"]
    B -->|"Rarely"| H{"How quickly is retrieval required?"}
    H -->|"Immediately"| I["Glacier Instant Retrieval"]
    H -->|"Minutes to Hours"| J["Glacier Flexible Retrieval"]
    H -->|"Long-Term Archive"| K["Glacier Deep Archive"]
```

For workloads requiring very high request performance within one Availability Zone, evaluate S3 Express One Zone separately.

# 🗁 S3 Lifecycle Management

S3 Lifecycle Management automatically transitions objects between storage classes or expires objects based on configured rules.

Example lifecycle strategy:

```mermaid
flowchart TD
    A["New Object"] --> B["S3 Standard"]
    B -->|"After 30 Days"| C["S3 Standard-IA"]
    C -->|"After 90 Days"| D["S3 Glacier Flexible Retrieval"]
    D -->|"After 365 Days"| E["S3 Glacier Deep Archive"]
    E -->|"Retention Ends"| F["Object Expiration"]
```

The diagram represents an example policy, not a universal recommendation. Transition eligibility, minimum storage durations, object size, and applicable charges must be considered before configuring lifecycle rules.

# 🗁 Creating an S3 Lifecycle Rule

You can configure lifecycle rules through the AWS Management Console or AWS CLI.

Example lifecycle configuration:

```json
{
  "Rules": [
    {
      "ID": "ArchiveOldObjects",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "archive/"
      },
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "Expiration": {
        "Days": 365
      }
    }
  ]
}
```

Apply the lifecycle configuration:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-bucket \
  --lifecycle-configuration file://lifecycle.json
```

Retrieve the lifecycle configuration:

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket my-bucket
```

# 🗁 Amazon EFS Storage Classes

Amazon EFS provides storage classes for frequently and infrequently accessed file data.

# 🗁 EFS Standard

EFS Standard is designed for frequently accessed file data.

Characteristics:

* Regional storage.
* Multi-AZ resilience.
* Low-latency access.
* Suitable for active workloads.

Use cases:

* Active application files.
* Shared web content.
* Frequently accessed project data.

# 🗁 EFS Standard-IA

EFS Standard-IA is designed for infrequently accessed data stored in a Regional file system.

Characteristics:

* Lower storage cost.
* Retrieval charges.
* Integrated with lifecycle management.
* Regional availability characteristics.

Use cases:

* Older project files.
* Historical application data.
* Infrequently accessed shared documents.

# 🗁 EFS One Zone

EFS One Zone stores file system data within a single Availability Zone.

Characteristics:

* Single-AZ storage.
* Lower cost than Regional storage.
* Suitable for workloads with less demanding availability requirements.

Use cases:

* Development environments.
* Temporary shared data.
* Applications with independent recovery mechanisms.

# 🗁 EFS One Zone-IA

EFS One Zone-IA is designed for infrequently accessed data stored in a single Availability Zone.

Characteristics:

* Lower storage cost.
* Retrieval charges.
* Single-AZ storage.
* Lifecycle management support.

Use cases:

* Infrequently accessed development files.
* Secondary application data.
* Cost-sensitive workloads.

# 🗁 EFS Lifecycle Policies

EFS lifecycle management automatically transitions files between storage classes based on access patterns.

Example:

```mermaid
flowchart TD
    A["Frequently Accessed File"] --> B["EFS Standard"]
    B -->|"No Access During Configured Period"| C["EFS Standard-IA"]
    D["One Zone File"] --> E["EFS One Zone"]
    E -->|"No Access During Configured Period"| F["EFS One Zone-IA"]
```

Lifecycle policies help optimize storage costs while preserving access through the file system.

# 🗁 EFS Storage Class Comparison

| Storage Class | Availability | Access Pattern |
|---|---|---|
| Standard | Regional, Multi-AZ | Frequent |
| Standard-IA | Regional, Multi-AZ | Infrequent |
| One Zone | Single AZ | Frequent |
| One Zone-IA | Single AZ | Infrequent |

# 🗁 EBS Volume Types Are Not Storage Classes

Amazon EBS uses volume types rather than storage classes.

The main EBS volume types include:

**General Purpose SSD**

* gp3
* gp2

**Provisioned IOPS SSD**

* io2 Block Express
* io2
* io1

**Throughput Optimized HDD**

* st1

**Cold HDD**

* sc1

These volume types are optimized for different performance requirements.

For example:

* gp3 is suitable for general-purpose workloads.
* io2 is suitable for demanding transactional workloads.
* st1 is suitable for throughput-intensive sequential workloads.
* sc1 is suitable for infrequently accessed sequential workloads.

# 🗁 AWS Storage Class Cost Factors

Storage class selection affects more than the price per gigabyte.

Important cost factors include:

* Stored data volume.
* Number of objects or files.
* Retrieval requests.
* Data retrieval volume.
* Minimum storage duration.
* Minimum billable object size.
* Data transfer.
* Replication.
* Lifecycle transition requests.
* Backup and recovery requirements.

A storage class with a lower storage price may become more expensive if retrieval charges are high.

# 🗁 Storage Class Optimization Strategies

**Analyze Access Patterns**

Review how frequently applications read and write data.

**Use Lifecycle Policies**

Automatically transition older data to suitable lower-cost classes.

**Avoid Unnecessary Transitions**

Frequent movement between storage classes can introduce additional costs.

**Review Minimum Storage Durations**

Understand early deletion or transition-related charges.

**Use Intelligent-Tiering When Appropriate**

It can help when object access patterns are unpredictable.

**Separate Critical and Non-Critical Data**

Choose availability characteristics based on business requirements.

**Monitor Storage Costs**

Use AWS Cost Explorer and AWS Cost and Usage Reports to understand storage spending.

# 🗁 AWS Storage Security Considerations

Storage class selection does not replace security controls.

Apply appropriate security measures across storage services:

* Enable encryption at rest.
* Use encryption in transit.
* Apply least-privilege IAM policies.
* Restrict public access.
* Protect backup and archive data.
* Monitor storage activity.
* Configure lifecycle policies carefully.
* Apply retention and deletion controls.
* Review cross-account and cross-Region access.

# 🗁 Practical Exercises

**Exercise: Compare S3 Storage Classes**

1. Create an S3 bucket.
2. Upload test files.
3. Upload objects using different storage classes.
4. Inspect object storage class information.
5. Compare retrieval requirements.

**Exercise: Configure S3 Lifecycle Management**

1. Create a lifecycle configuration file.
2. Configure transition rules.
3. Apply the configuration to an S3 bucket.
4. Retrieve the lifecycle configuration.
5. Review transition eligibility and cost implications.

**Exercise: Configure S3 Intelligent-Tiering**

1. Upload objects to an S3 bucket.
2. Configure the Intelligent-Tiering storage class.
3. Review monitoring and automation behavior.
4. Examine available access tiers.

**Exercise: Configure EFS Lifecycle Management**

1. Create an EFS file system.
2. Enable lifecycle management.
3. Create test files.
4. Review storage class configuration.
5. Monitor storage usage.

**Exercise: Evaluate EBS Volume Types**

1. Create a gp3 volume.
2. Review IOPS and throughput configuration.
3. Compare it with an io2 volume configuration.
4. Examine workload requirements.
5. Identify the appropriate volume type.

# 🗁 Knowledge Check

* What is an AWS storage class?
* What is the difference between a storage service and a storage class?
* Which S3 storage class is designed for frequently accessed data?
* What is S3 Intelligent-Tiering?
* What is the difference between S3 Standard-IA and One Zone-IA?
* What is S3 Glacier Instant Retrieval?
* How does Glacier Flexible Retrieval differ from Deep Archive?
* What is S3 Express One Zone?
* What is S3 Lifecycle Management?
* Why should minimum storage duration be considered?
* What is the difference between EFS Standard and Standard-IA?
* What is the difference between EFS Regional and One Zone storage?
* How does EFS lifecycle management work?
* Why does EBS use volume types instead of storage classes?
* Which factors influence AWS storage costs?
* How can lifecycle policies reduce storage expenses?

# 🗁 Summary

AWS storage classes and volume types help optimize storage infrastructure for different workloads.

Important concepts include:

* Storage service categories.
* S3 storage classes.
* EFS storage classes.
* EBS volume types.
* Lifecycle management.
* Access patterns.
* Retrieval requirements.
* Availability and durability.
* Storage cost optimization.
* Security considerations.

The correct storage configuration should be selected according to workload behavior, performance requirements, recovery objectives, and total storage cost.

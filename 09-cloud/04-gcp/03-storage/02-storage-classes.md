# Google Cloud Storage Classes

Google Cloud Storage provides multiple storage classes designed for different data access patterns, retention requirements, and cost considerations.

A storage class determines the pricing characteristics of stored objects and helps organizations optimize storage costs according to how frequently data is accessed.

Choosing the appropriate storage class is important when designing scalable cloud storage architectures.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Storage classes.
* Compare Standard, Nearline, Coldline, and Archive.
* Understand minimum storage duration.
* Explain retrieval and operational costs.
* Change an object's storage class.
* Configure storage classes during bucket creation.
* Use lifecycle rules to transition objects.
* Select storage classes for different workloads.
* Apply storage cost optimization strategies.

# 🗁 What Are Cloud Storage Classes?

A storage class is a classification that determines the pricing and storage characteristics of objects stored in Cloud Storage.

Google Cloud provides four primary storage classes:

1. Standard
2. Nearline
3. Coldline
4. Archive

All four classes provide the same general object storage interface and are designed for high durability.

Their main differences involve storage pricing, minimum storage duration, retrieval charges, and typical access patterns.

# 🗁 Storage Class Overview

```mermaid
flowchart TD
    A["Google Cloud Storage Classes"] --> B["Standard"]
    A --> C["Nearline"]
    A --> D["Coldline"]
    A --> E["Archive"]

    B --> F["Frequently Accessed Data"]
    C --> G["Accessed Approximately Monthly"]
    D --> H["Accessed Approximately Quarterly"]
    E --> I["Rarely Accessed Long-Term Data"]

    F --> J["Active Applications and Websites"]
    G --> K["Backups and Infrequent Access"]
    H --> L["Disaster Recovery Backups"]
    I --> M["Long-Term Archival"]

    J --> N["Choose Storage Class Based on Access Frequency and Cost"]
    K --> N
    L --> N
    M --> N
```

| Storage Class | Typical Access Pattern | Minimum Storage Duration |
|---|---|---:|
| Standard | Frequently accessed | None |
| Nearline | Approximately once per month | 30 days |
| Coldline | Approximately once per quarter | 90 days |
| Archive | Less than once per year | 365 days |

Minimum storage duration affects early deletion charges. It does not prevent an object from being accessed or deleted before the minimum duration expires.

# 🗁 Standard Storage

Standard Storage is designed for frequently accessed data.

It is suitable for workloads where users or applications regularly retrieve objects.

**Common use cases**

* Website images and assets.
* Application uploads.
* Frequently accessed documents.
* Streaming media.
* Active datasets.
* Content delivery.
* Application-generated files.

**Characteristics**

* No minimum storage duration.
* No retrieval fee.
* Suitable for frequently accessed objects.
* Supports regional, dual-region, and multi-region configurations where available.

Example:

```text
Bucket: application-assets
Storage Class: Standard

Objects:
├── logo.png
├── homepage-banner.jpg
├── product-image-01.jpg
└── product-image-02.jpg
```

Create a Standard bucket:

```bash
gcloud storage buckets create gs://my-standard-bucket \
  --location=asia-south1 \
  --default-storage-class=STANDARD
```

Use Standard when predictable low-latency access and frequent retrieval are important.

# 🗁 Nearline Storage

Nearline Storage is designed for data that is accessed infrequently, approximately once per month or less.

It offers lower storage pricing than Standard in exchange for retrieval charges and a 30-day minimum storage duration.

**Common use cases**

* Monthly backups.
* Infrequently accessed reports.
* Historical application data.
* Long-term business documents.
* Disaster recovery copies.

**Characteristics**

* 30-day minimum storage duration.
* Retrieval charges apply.
* Lower storage pricing than Standard in many configurations.
* Suitable for occasional access.

Example:

```text
Bucket: monthly-backups
Storage Class: Nearline

Objects:
├── database-backup-january.sql
├── database-backup-february.sql
└── database-backup-march.sql
```

Create a Nearline bucket:

```bash
gcloud storage buckets create gs://my-nearline-bucket \
  --location=asia-south1 \
  --default-storage-class=NEARLINE
```

Nearline is useful when data needs to remain accessible but is not regularly retrieved.

# 🗁 Coldline Storage

Coldline Storage is designed for data that is accessed infrequently, approximately once per quarter or less.

It offers lower storage pricing than Nearline in many configurations, but retrieval costs and the minimum storage duration are higher.

**Common use cases**

* Quarterly backups.
* Historical analytics datasets.
* Disaster recovery data.
* Infrequently accessed archives.
* Long-term operational records.

**Characteristics**

* 90-day minimum storage duration.
* Retrieval charges apply.
* Lower storage pricing than Nearline in many configurations.
* Suitable for infrequent access.

Example:

```text
Bucket: quarterly-backups
Storage Class: Coldline

Objects:
├── backup-q1.tar.gz
├── backup-q2.tar.gz
└── backup-q3.tar.gz
```

Create a Coldline bucket:

```bash
gcloud storage buckets create gs://my-coldline-bucket \
  --location=asia-south1 \
  --default-storage-class=COLDLINE
```

Coldline is appropriate when data must be retained for a long period but is rarely accessed.

# 🗁 Archive Storage

Archive Storage is designed for long-term data retention and very infrequent access.

It provides the lowest storage pricing among the primary Cloud Storage classes in many configurations.

It also has retrieval charges and a 365-day minimum storage duration.

**Common use cases**

* Regulatory records.
* Long-term backups.
* Historical business data.
* Compliance archives.
* Old application logs.
* Disaster recovery archives.

**Characteristics**

* 365-day minimum storage duration.
* Retrieval charges apply.
* Designed for rarely accessed data.
* Suitable for long-term retention.

Example:

```text
Bucket: compliance-archive
Storage Class: Archive

Objects:
├── financial-records-2022.zip
├── financial-records-2023.zip
└── financial-records-2024.zip
```

Create an Archive bucket:

```bash
gcloud storage buckets create gs://my-archive-bucket \
  --location=asia-south1 \
  --default-storage-class=ARCHIVE
```

Archive is useful when retention is more important than frequent access.

# 🗁 Storage Class Comparison

| Feature | Standard | Nearline | Coldline | Archive |
|---|---|---|---|---|
| Access frequency | Frequent | Monthly or less | Quarterly or less | Yearly or less |
| Minimum duration | None | 30 days | 90 days | 365 days |
| Retrieval charges | No | Yes | Yes | Yes |
| Storage cost | Highest in many configurations | Lower | Lower | Lowest in many configurations |
| Typical purpose | Active data | Monthly backups | Quarterly backups | Long-term archives |

Actual costs depend on location, data volume, operations, retrieval, network transfer, and other billing factors.

# 🗁 Minimum Storage Duration

Minimum storage duration is the period for which an object is expected to remain stored before deletion or replacement without incurring an early deletion charge.

| Storage Class | Minimum Duration |
|---|---:|
| Standard | None |
| Nearline | 30 days |
| Coldline | 90 days |
| Archive | 365 days |

For example, suppose an object is stored in Coldline and deleted after 20 days.

The object has not reached its 90-day minimum storage duration, so an early deletion charge may apply.

The same principle applies when an object is overwritten or moved to another storage class.

```mermaid
flowchart TD
    A["Object Created"]
    A --> B["Storage Class Selected"]
    B --> C{"Minimum Duration Reached?"}
    C -->|Yes| D["Normal Deletion or Transition"]
    C -->|No| E["Early Deletion Charge May Apply"]
    E --> F["Object Deleted or Replaced"]
    D --> G["Operation Completed"]
    F --> G
```

The exact billing calculation depends on the applicable Cloud Storage pricing rules.

# 🗁 Retrieval Costs

Retrieval charges are additional charges associated with accessing data stored in certain storage classes.

Standard does not have retrieval fees.

Nearline, Coldline, and Archive have retrieval charges.

For example:

```text
Scenario:

A backup is stored in Archive.

The application retrieves the backup for disaster recovery.

Potential costs:
- Storage charges
- Retrieval charges
- Network transfer charges
- Operation charges
```

Retrieval charges are separate from ordinary storage charges.

When estimating costs, consider both the amount of stored data and the amount of data retrieved.

# 🗁 Storage Class Selection Strategy

Choose a storage class based on expected access frequency and retention requirements.

```mermaid
flowchart TD
    A["Select Storage Class"]
    A --> B{"Frequently Accessed?"}
    B -->|Yes| C["Standard"]
    B -->|No| D{"Accessed Approximately Monthly?"}
    D -->|Yes| E["Nearline"]
    D -->|No| F{"Accessed Approximately Quarterly?"}
    F -->|Yes| G["Coldline"]
    F -->|No| H["Archive"]
```

This is a practical selection guide, not a strict technical requirement.

A workload should also consider:

* Minimum storage duration.
* Retrieval charges.
* Network egress.
* Data residency.
* Availability requirements.
* Operational requirements.
* Compliance and retention policies.

# 🗁 Default Storage Class

A bucket can define a default storage class.

Objects uploaded without an explicitly specified storage class use the bucket's default storage class.

Inspect a bucket:

```bash
gcloud storage buckets describe gs://my-storage-bucket
```

Create a bucket with Standard as its default class:

```bash
gcloud storage buckets create gs://my-storage-bucket \
  --location=asia-south1 \
  --default-storage-class=STANDARD
```

Create a bucket with Nearline as its default class:

```bash
gcloud storage buckets create gs://my-storage-bucket \
  --location=asia-south1 \
  --default-storage-class=NEARLINE
```

The default storage class can also be changed for future uploads.

```bash
gcloud storage buckets update gs://my-storage-bucket \
  --default-storage-class=ARCHIVE
```

Changing the bucket's default storage class does not automatically change the storage class of existing objects.

# 🗁 Setting Storage Class During Upload

You can specify the storage class when uploading an object.

Upload an object using Standard:

```bash
gcloud storage cp report.pdf \
  gs://my-storage-bucket/ \
  --storage-class=STANDARD
```

Upload an object using Nearline:

```bash
gcloud storage cp report.pdf \
  gs://my-storage-bucket/ \
  --storage-class=NEARLINE
```

Upload an object using Coldline:

```bash
gcloud storage cp report.pdf \
  gs://my-storage-bucket/ \
  --storage-class=COLDLINE
```

Upload an object using Archive:

```bash
gcloud storage cp report.pdf \
  gs://my-storage-bucket/ \
  --storage-class=ARCHIVE
```

Explicit storage class selection is useful when a bucket contains objects with different access patterns.

# 🗁 Inspecting Object Storage Class

Use the object description command:

```bash
gcloud storage objects describe \
  gs://my-storage-bucket/report.pdf
```

Inspect the storage class field in the returned object metadata.

For example:

```text
bucket: my-storage-bucket
name: report.pdf
size: 102400
storageClass: NEARLINE
```

The exact output fields may vary with CLI version and resource configuration.

# 🗁 Changing an Object Storage Class

An existing object's storage class can be changed using a rewrite operation.

For example, change an object from Standard to Nearline:

```bash
gcloud storage objects update \
  gs://my-storage-bucket/report.pdf \
  --storage-class=NEARLINE
```

Change an object to Archive:

```bash
gcloud storage objects update \
  gs://my-storage-bucket/report.pdf \
  --storage-class=ARCHIVE
```

Changing storage classes may result in operation charges and early deletion charges depending on the previous class and how long the object has been stored.

Changing a bucket's default storage class and changing an existing object's storage class are different operations.

# 🗁 Automatic Storage Class Transitions

Cloud Storage lifecycle management can automatically change object storage classes based on configured conditions.

For example:

* Keep newly uploaded objects in Standard.
* Transition objects to Nearline after 30 days.
* Transition objects to Coldline after 90 days.
* Delete objects after a defined retention period.

A lifecycle configuration can define a storage class transition.

Example:

```json
{
  "rule": [
    {
      "action": {
        "type": "SetStorageClass",
        "storageClass": "NEARLINE"
      },
      "condition": {
        "age": 30
      }
    },
    {
      "action": {
        "type": "SetStorageClass",
        "storageClass": "COLDLINE"
      },
      "condition": {
        "age": 90
      }
    }
  ]
}
```

Save the configuration as `storage-lifecycle.json`.

Apply it:

```bash
gcloud storage buckets update \
  gs://my-storage-bucket \
  --lifecycle-file=storage-lifecycle.json
```

Lifecycle rules are evaluated according to Cloud Storage lifecycle behavior. Multiple matching rules are subject to lifecycle action precedence and should be designed carefully.

# 🗁 Autoclass

Autoclass is a Cloud Storage feature that automatically manages object storage classes based on access patterns.

Instead of manually designing multiple lifecycle transitions, Autoclass can move objects between supported storage classes as their access patterns change.

It is useful when:

* Object access patterns are unpredictable.
* Applications store large numbers of objects.
* Manual lifecycle configuration is difficult.
* Storage optimization should adapt to changing usage.

Autoclass has its own pricing and configuration considerations.

Example bucket creation:

```bash
gcloud storage buckets create gs://my-autoclass-bucket \
  --location=asia-south1 \
  --enable-autoclass
```

Inspect the bucket configuration:

```bash
gcloud storage buckets describe \
  gs://my-autoclass-bucket
```

Autoclass is not a universal replacement for lifecycle management. Choose between them according to workload behavior and cost requirements.

# 🗁 Storage Classes and Location Types

Storage class and bucket location are separate configuration dimensions.

Storage class describes the access and pricing model.

Location describes where Cloud Storage stores data geographically.

For example:

```text
Bucket:
  Name: application-backups
  Location: asia-south1
  Location Type: Region
  Storage Class: COLDLINE
```

Another bucket might use:

```text
Bucket:
  Name: global-assets
  Location: ASIA
  Location Type: Multi-region
  Storage Class: STANDARD
```

The combination of location and storage class affects pricing and availability characteristics.

# 🗁 Cost Optimization Strategies

**Match storage class to access frequency**

Avoid storing rarely accessed historical data in Standard when a colder storage class is more economical.

**Understand retrieval charges**

Estimate how often data will be retrieved before selecting Nearline, Coldline, or Archive.

**Respect minimum storage duration**

Avoid frequent deletion or replacement of objects in classes with minimum storage durations.

**Use lifecycle policies**

Automate storage transitions and deletion based on actual retention requirements.

**Evaluate Autoclass**

Consider Autoclass when access patterns are unpredictable.

**Avoid unnecessary duplicate objects**

Duplicate copies increase storage consumption.

**Monitor object generations**

Object Versioning may preserve old generations and increase storage costs.

**Review network transfer costs**

Retrieving data can generate network charges, especially when transferring data across locations or outside Google Cloud.

**Estimate total cost of ownership**

Consider storage, operations, retrieval, network transfer, and early deletion charges together.

# 🗁 Practical Lab: Configure Different Storage Classes

In this lab, you will create buckets with different storage classes and upload sample objects.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Authenticated account.
* Cloud Storage permissions.

**Step 1: Configure your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Create sample files**

```bash
mkdir storage-class-lab

echo "Standard storage example" \
  > storage-class-lab/standard.txt

echo "Nearline storage example" \
  > storage-class-lab/nearline.txt

echo "Coldline storage example" \
  > storage-class-lab/coldline.txt

echo "Archive storage example" \
  > storage-class-lab/archive.txt
```

**Step 3: Create four buckets**

Use globally unique bucket names.

```bash
gcloud storage buckets create gs://YOUR_STANDARD_BUCKET \
  --location=asia-south1 \
  --default-storage-class=STANDARD

gcloud storage buckets create gs://YOUR_NEARLINE_BUCKET \
  --location=asia-south1 \
  --default-storage-class=NEARLINE

gcloud storage buckets create gs://YOUR_COLDLINE_BUCKET \
  --location=asia-south1 \
  --default-storage-class=COLDLINE

gcloud storage buckets create gs://YOUR_ARCHIVE_BUCKET \
  --location=asia-south1 \
  --default-storage-class=ARCHIVE
```

**Step 4: Upload objects**

```bash
gcloud storage cp storage-class-lab/standard.txt \
  gs://YOUR_STANDARD_BUCKET/

gcloud storage cp storage-class-lab/nearline.txt \
  gs://YOUR_NEARLINE_BUCKET/

gcloud storage cp storage-class-lab/coldline.txt \
  gs://YOUR_COLDLINE_BUCKET/

gcloud storage cp storage-class-lab/archive.txt \
  gs://YOUR_ARCHIVE_BUCKET/
```

**Step 5: Inspect each bucket**

```bash
gcloud storage buckets list
```

**Step 6: Inspect object storage classes**

```bash
gcloud storage objects describe \
  gs://YOUR_STANDARD_BUCKET/standard.txt

gcloud storage objects describe \
  gs://YOUR_NEARLINE_BUCKET/nearline.txt

gcloud storage objects describe \
  gs://YOUR_COLDLINE_BUCKET/coldline.txt

gcloud storage objects describe \
  gs://YOUR_ARCHIVE_BUCKET/archive.txt
```

**Step 7: Change an object's storage class**

```bash
gcloud storage objects update \
  gs://YOUR_STANDARD_BUCKET/standard.txt \
  --storage-class=NEARLINE
```

Inspect the object again to verify the change.

**Step 8: Clean up resources**

Delete the objects:

```bash
gcloud storage rm \
  gs://YOUR_STANDARD_BUCKET/standard.txt

gcloud storage rm \
  gs://YOUR_NEARLINE_BUCKET/nearline.txt

gcloud storage rm \
  gs://YOUR_COLDLINE_BUCKET/coldline.txt

gcloud storage rm \
  gs://YOUR_ARCHIVE_BUCKET/archive.txt
```

Delete the buckets:

```bash
gcloud storage buckets delete gs://YOUR_STANDARD_BUCKET

gcloud storage buckets delete gs://YOUR_NEARLINE_BUCKET

gcloud storage buckets delete gs://YOUR_COLDLINE_BUCKET

gcloud storage buckets delete gs://YOUR_ARCHIVE_BUCKET
```

**Expected Result**

You should understand how to:

* Create buckets with different storage classes.
* Upload objects into each bucket.
* Inspect object storage classes.
* Change an object's storage class.
* Compare storage class characteristics.
* Clean up lab resources.

# 🗁 Knowledge Check

1. What is a Cloud Storage class?
2. What are the four primary Cloud Storage classes?
3. Which storage class is designed for frequently accessed data?
4. What is the minimum storage duration of Nearline?
5. What is the minimum storage duration of Coldline?
6. What is the minimum storage duration of Archive?
7. What are retrieval charges?
8. What is an early deletion charge?
9. How does bucket default storage class work?
10. Does changing a bucket's default storage class automatically update existing objects?
11. How can you inspect an object's storage class?
12. How can you change an object's storage class?
13. What is the purpose of lifecycle transitions?
14. What is Autoclass?
15. What is the difference between a storage class and a bucket location?
16. Why should retrieval frequency be considered during storage class selection?

# 🗁 Official Documentation

* [Cloud Storage Classes](https://cloud.google.com/storage/docs/storage-classes)
* [Cloud Storage Pricing](https://cloud.google.com/storage/pricing)
* [Creating Buckets](https://cloud.google.com/storage/docs/creating-buckets)
* [Managing Storage Classes](https://cloud.google.com/storage/docs/changing-storage-classes)
* [Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)
* [Autoclass](https://cloud.google.com/storage/docs/autoclass)
* [Cloud Storage Locations](https://cloud.google.com/storage/docs/locations)
* [Cloud Storage Object Metadata](https://cloud.google.com/storage/docs/metadata)

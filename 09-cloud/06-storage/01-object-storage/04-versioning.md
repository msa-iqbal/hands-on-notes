# Object Versioning

Object versioning is a storage capability that preserves multiple versions of an object instead of permanently replacing its previous content whenever it is updated.

When versioning is enabled, an object can have several historical versions under the same object key.

For example, an application may repeatedly update a configuration file:

```text
Bucket: application-assets

Object key: configuration/settings.json

Versions:
  Version A: Initial configuration
  Version B: Updated configuration
  Version C: Latest configuration
```

Each version represents a distinct stored state of the object.

Versioning is useful for data recovery, accidental deletion protection, auditability, and application rollback.

# 🗁 How Object Versioning Works

Without versioning, uploading an object using an existing key generally replaces the previous object content.

With versioning enabled, the storage service retains previous versions and assigns a version identifier to each new version.

```mermaid
flowchart TD
    A[Upload settings.json] --> B[Versioning Enabled]
    B --> C[Version 1 Created]

    D[Upload Updated settings.json] --> E[New Version Created]
    E --> F[Version 2 Created]

    G[Upload Another Update] --> H[New Version Created]
    H --> I[Version 3 Created]

    C --> J[Historical Versions]
    F --> J
    I --> K[Current Version]
    J --> L[Version Recovery]
```

The current version is normally the latest version created for the object key.

Older versions remain available until they are permanently deleted or removed by an applicable lifecycle or retention policy.

The exact behavior depends on the storage provider.

# 🗁 Version Identifiers

A version identifier distinguishes one stored version from another.

For example:

```text
Object key: documents/report.pdf

Version ID: v001
Version ID: v002
Version ID: v003
```

These identifiers are illustrative. Real storage services generate version IDs according to their own implementation.

An object can be identified using:

* Bucket name.
* Object key.
* Version identifier.

This allows applications to retrieve a particular historical version rather than only the current object.

# 🗁 Object Versioning Lifecycle

A typical versioning lifecycle includes the following operations:

1. Enable versioning on a bucket.
2. Upload an object.
3. Upload an updated object using the same key.
4. Preserve the previous version.
5. Retrieve a historical version when necessary.
6. Delete or expire old versions according to retention requirements.

```mermaid
sequenceDiagram
    participant A as Application
    participant S as Object Storage

    A->>S: Upload report.pdf
    S-->>A: Version 1 created

    A->>S: Upload updated report.pdf
    S-->>A: Version 2 created

    A->>S: Request previous version
    S-->>A: Return Version 1

    A->>S: Delete current object
    S-->>A: Apply provider-specific deletion behavior
```

Versioning changes how updates and deletions are handled. Applications should understand these semantics before relying on version history for recovery.

# 🗁 Versioning in Amazon S3

Amazon S3 supports versioning for general-purpose buckets.

A bucket can have one of three versioning states:

| State | Behavior |
|---|---|
| Never enabled | Objects are not versioned |
| Enabled | New object versions receive version IDs |
| Suspended | New objects are not assigned new unique version IDs in the same way as an enabled bucket; existing versions remain |

Versioning is configured at the bucket level.

### 🖆 Enable Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket application-assets \
  --versioning-configuration Status=Enabled
```

### 🖆 Check Versioning Status

```bash
aws s3api get-bucket-versioning \
  --bucket application-assets
```

Example response:

```json
{
  "Status": "Enabled"
}
```

An empty status response can indicate that versioning has never been enabled.

### 🖆 Upload an Object

```bash
aws s3 cp \
  report.pdf \
  s3://application-assets/documents/report.pdf
```

### 🖆 Upload an Updated Object

```bash
aws s3 cp \
  updated-report.pdf \
  s3://application-assets/documents/report.pdf
```

With versioning enabled, the new upload creates another version instead of permanently replacing the previous version.

### 🖆 List Object Versions

```bash
aws s3api list-object-versions \
  --bucket application-assets \
  --prefix documents/report.pdf
```

The response includes version information such as:

* Key.
* VersionId.
* IsLatest.
* LastModified.
* Size.
* ETag.

### 🖆 Download a Specific Version

```bash
aws s3api get-object \
  --bucket application-assets \
  --key documents/report.pdf \
  --version-id VERSION_ID \
  restored-report.pdf
```

Replace `VERSION_ID` with an actual version identifier returned by the listing operation.

# 🗁 Delete Markers

In a versioned Amazon S3 bucket, a normal delete operation usually creates a **delete marker** instead of permanently deleting all historical versions.

A delete marker becomes the current version and causes ordinary object retrieval without a version ID to behave as though the object is deleted.

For example:

```text
Object key: documents/report.pdf

Version history:
  Version A: Original file
  Version B: Updated file
  Delete marker: Current version
```

The historical versions remain stored.

This behavior makes it possible to recover an object by removing its delete marker or retrieving a previous version.

### 🖆 Create a Delete Marker

```bash
aws s3api delete-object \
  --bucket application-assets \
  --key documents/report.pdf
```

### 🖆 List Versions and Delete Markers

```bash
aws s3api list-object-versions \
  --bucket application-assets \
  --prefix documents/report.pdf
```

The output separates object versions and delete markers.

### 🖆 Remove a Delete Marker

```bash
aws s3api delete-object \
  --bucket application-assets \
  --key documents/report.pdf \
  --version-id DELETE_MARKER_VERSION_ID
```

Replace the placeholder with the actual delete marker version ID.

Removing the current delete marker can make an earlier object version visible again.

### 🖆 Permanently Delete a Specific Version

```bash
aws s3api delete-object \
  --bucket application-assets \
  --key documents/report.pdf \
  --version-id OBJECT_VERSION_ID
```

This operation permanently removes the specified version.

Deleting a version is different from creating a delete marker.

# 🗁 Versioning in Google Cloud Storage

Google Cloud Storage provides object versioning through its Object Versioning feature.

When Object Versioning is enabled, replacing or deleting a live object can preserve previous generations as noncurrent objects.

Google Cloud Storage uses generation numbers to identify object generations.

A generation number identifies a particular version of an object.

### 🖆 Enable Object Versioning

```bash
gcloud storage buckets update gs://application-assets \
  --versioning
```

### 🖆 Check Bucket Configuration

```bash
gcloud storage buckets describe gs://application-assets
```

Inspect the versioning configuration in the bucket description.

### 🖆 List Object Versions

```bash
gcloud storage ls \
  --all-versions \
  gs://application-assets/documents/
```

### 🖆 Retrieve a Specific Generation

Google Cloud Storage supports generation-specific object operations.

For example, using the JSON API, a particular generation can be selected through its generation parameter.

The application must use the exact generation value returned by the storage service.

### 🖆 Lifecycle Management

Noncurrent object generations can be managed using lifecycle rules.

For example, a lifecycle policy can delete noncurrent generations after a defined retention period.

The policy should be tested against actual recovery requirements before deployment.

# 🗁 Versioning in Azure Blob Storage

Azure Blob Storage supports blob versioning for supported storage accounts and configurations.

When versioning is enabled, modifying a blob can create a new version.

Azure identifies blob versions using version IDs.

### 🖆 Enable Blob Versioning

Azure Blob versioning is configured at the storage account level.

It can be enabled through the Azure portal, supported management interfaces, or Azure CLI commands available for the relevant account configuration.

Example using Azure CLI:

```bash
az storage account blob-service-properties update \
  --account-name mystorageaccount \
  --resource-group my-resource-group \
  --enable-versioning true
```

### 🖆 List Blob Versions

Use Azure Storage management tools or SDKs to list a blob's versions.

Version information can include:

* Version ID.
* Creation time.
* Current-version status.
* Access tier.
* Object properties.

### 🖆 Retrieve a Specific Version

A version-specific blob can be accessed using its version ID through supported Azure Storage APIs or SDKs.

The original blob name and the version ID together identify the historical version.

### 🖆 Retention and Lifecycle

Azure lifecycle management can help control the storage and retention of previous versions.

Lifecycle policies should be designed to preserve versions for the period required by recovery and compliance objectives.

# 🗁 Provider Comparison

| Capability | Amazon S3 | Google Cloud Storage | Azure Blob Storage |
|---|---|---|---|
| Versioning feature | S3 Versioning | Object Versioning | Blob Versioning |
| Version identifier | Version ID | Generation | Version ID |
| Historical objects | Object versions | Noncurrent generations | Blob versions |
| Delete behavior | Delete marker in versioned buckets | Provider-specific generation and soft-delete behavior | Version and deletion behavior depends on configuration |
| Lifecycle management | S3 Lifecycle | Object Lifecycle Management | Azure Lifecycle Management |
| Version-specific retrieval | Supported | Supported | Supported |

Although these services provide similar capabilities, their APIs, version identifiers, deletion behavior, retention options, and recovery procedures differ.

Do not assume that a versioning workflow can be copied unchanged between providers.

# 🗁 Versioning and Object Lifecycle Management

Versioning can increase storage consumption because older versions remain stored.

Lifecycle management helps control these costs.

Typical lifecycle operations include:

* Transitioning old versions to cheaper storage classes.
* Deleting noncurrent versions after a retention period.
* Removing expired delete markers where appropriate.
* Aborting incomplete multipart uploads.
* Retaining important versions for compliance requirements.

Example conceptual lifecycle:

```mermaid
flowchart TD
    A[New Object Version] --> B[Current Version]
    B --> C[New Update]
    C --> D[Previous Version Becomes Noncurrent]

    D --> E[Retention Period]
    E --> F{Recovery Required?}

    F -->|Yes| G[Keep or Restore Version]
    F -->|No| H[Lifecycle Expiration]
    H --> I[Version Permanently Deleted]
```

Lifecycle expiration can permanently remove historical data. Policies should account for legal, operational, and recovery requirements.

# 🗁 Versioning and Backup Strategy

Versioning is a useful recovery mechanism, but it should not be the only protection for critical data.

Consider the following risks:

* An attacker with sufficient permissions may permanently delete object versions.
* Lifecycle rules may remove versions earlier than expected.
* Replication may propagate unwanted changes.
* A compromised account may modify storage configuration.
* Historical versions may exist in the same failure or security boundary as current data.

A stronger protection strategy can combine:

* Object versioning.
* Independent backups.
* Cross-account or cross-project backup storage.
* Cross-region replication.
* Retention controls.
* Immutable storage where supported.
* Restricted administrative permissions.
* Regular recovery testing.

```mermaid
flowchart TD
    A[Application Data] --> B[Primary Object Bucket]
    B --> C[Object Versioning]
    B --> D[Independent Backup]
    B --> E[Cross-Region Replication]

    C --> F[Historical Version Recovery]
    D --> G[Disaster Recovery]
    E --> H[Regional Resilience]

    F --> I[Recovery Strategy]
    G --> I
    H --> I
```

# 🗁 Object Versioning and Concurrency

Versioning alone does not prevent concurrent updates from overwriting each other.

Consider two application instances reading the same object:

1. Instance A reads Version 1.
2. Instance B reads Version 1.
3. Instance A uploads Version 2.
4. Instance B uploads another update.
5. Instance B's update becomes the latest version.

Both versions may be retained, but the application must still decide which update is valid.

### 🖆 Conditional Writes

Conditional writes help prevent unintended overwrites.

Depending on the storage service, applications can use:

* ETag-based conditions.
* Generation-match conditions.
* Version-specific operations.
* Conditional request headers.

For example, Amazon S3 supports conditional writes using request conditions such as `If-Match` and `If-None-Match` for supported operations.

These mechanisms can help enforce optimistic concurrency control.

### 🖆 Application-Level Concurrency Control

For complex applications, maintain object version references in a database.

An application can compare the expected version with the current version before accepting an update.

This provides an explicit application-level consistency strategy.

# 🗁 Versioning Costs

Versioning can increase storage costs because each retained version consumes storage.

For example:

```text
Object key: reports/annual-report.pdf

Version 1: 10 MB
Version 2: 12 MB
Version 3: 15 MB

Total stored version data: 37 MB
```

The example assumes each version is stored as a complete  object of the stated size. Actual provider billing and internal storage behavior may differ.

Additional costs can include:

* Storage for historical versions.
* Requests to retrieve versions.
* Replication operations.
* Data transfer.
* Retrieval fees for archival storage classes.
* Backup and recovery operations.

Cost management practices:

* Define retention periods.
* Monitor noncurrent version storage.
* Use lifecycle rules.
* Remove unnecessary versions.
* Preserve critical versions according to recovery requirements.
* Test lifecycle policies before applying them to production buckets.

# 🗁 Versioning Best Practices

* Enable versioning for important data where recovery is required.
* Define retention requirements before enabling versioning.
* Monitor historical version storage.
* Use lifecycle rules to manage noncurrent versions.
* Restrict permissions that permanently delete versions.
* Separate backup storage from production administrative boundaries.
* Test historical version recovery regularly.
* Understand delete markers and provider-specific deletion behavior.
* Use conditional writes for concurrent updates.
* Record object version identifiers when applications need reproducible references.
* Protect lifecycle and versioning configuration from unauthorized changes.
* Combine versioning with independent backups for critical workloads.

# 🗁 Common Mistakes

### 🖆 Assuming Versioning Is a Backup

Versioning preserves history, but it may not protect against every account compromise, administrative mistake, or infrastructure failure.

### 🖆 Ignoring Noncurrent Versions

Old versions continue consuming storage until they are permanently removed or transitioned according to policy.

### 🖆 Confusing Delete Markers with Permanent Deletion

A delete marker hides an object from ordinary retrieval in a versioned S3 bucket. It does not automatically remove historical versions.

### 🖆 Permanently Deleting the Wrong Version

Deleting an object version by ID can permanently remove that historical copy.

Always verify the bucket, key, and version ID before performing permanent deletion.

### 🖆 Ignoring Concurrency

Versioning preserves multiple writes but does not automatically resolve conflicting application updates.

### 🖆 Applying Aggressive Lifecycle Rules

A lifecycle policy can permanently delete versions that an application still needs for recovery.

Test retention policies before production deployment.

# 🗁 Practical Lab: Enable and Test S3 Versioning

This lab demonstrates how versioning preserves historical object content.

### 🖆 Prerequisites

* AWS CLI installed.
* An authenticated AWS identity.
* An existing test bucket.
* Permissions to manage bucket versioning and objects.

Set the bucket name:

```bash
export BUCKET_NAME=my-versioning-lab-bucket
```

Use a dedicated test bucket. Enabling versioning affects the bucket's future object operations.

### 🖆 Enable Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket "$BUCKET_NAME" \
  --versioning-configuration Status=Enabled
```

Verify:

```bash
aws s3api get-bucket-versioning \
  --bucket "$BUCKET_NAME"
```

### 🖆 Create the First Version

```bash
mkdir -p versioning-lab

echo "Configuration version 1" \
  > versioning-lab/config.txt
```

Upload:

```bash
aws s3api put-object \
  --bucket "$BUCKET_NAME" \
  --key configuration/config.txt \
  --body versioning-lab/config.txt
```

### 🖆 Upload a Second Version

```bash
echo "Configuration version 2" \
  > versioning-lab/config.txt
```

Upload again:

```bash
aws s3api put-object \
  --bucket "$BUCKET_NAME" \
  --key configuration/config.txt \
  --body versioning-lab/config.txt
```

### 🖆 List All Versions

```bash
aws s3api list-object-versions \
  --bucket "$BUCKET_NAME" \
  --prefix configuration/config.txt
```

Identify the version IDs from the response.

### 🖆 Retrieve the Previous Version

Use an actual historical version ID:

```bash
aws s3api get-object \
  --bucket "$BUCKET_NAME" \
  --key configuration/config.txt \
  --version-id VERSION_ID \
  versioning-lab/previous-config.txt
```

Inspect it:

```bash
cat versioning-lab/previous-config.txt
```

### 🖆 Test a Delete Marker

```bash
aws s3api delete-object \
  --bucket "$BUCKET_NAME" \
  --key configuration/config.txt
```

List the versions again:

```bash
aws s3api list-object-versions \
  --bucket "$BUCKET_NAME" \
  --prefix configuration/config.txt
```

Inspect the `DeleteMarkers` section.

### 🖆 Recover the Object

Identify the delete marker's version ID and remove that marker:

```bash
aws s3api delete-object \
  --bucket "$BUCKET_NAME" \
  --key configuration/config.txt \
  --version-id DELETE_MARKER_VERSION_ID
```

Retrieve the current object:

```bash
aws s3 cp \
  "s3://$BUCKET_NAME/configuration/config.txt" \
  versioning-lab/recovered-config.txt
```

Inspect:

```bash
cat versioning-lab/recovered-config.txt
```

### 🖆 Clean Up

For a dedicated lab bucket, list all versions and delete markers:

```bash
aws s3api list-object-versions \
  --bucket "$BUCKET_NAME"
```

Permanently remove each test version and delete marker using its actual key and version ID.

Only after the bucket contains no remaining versions or delete markers should you delete the bucket.

# 🗁 Knowledge Check

1. What is object versioning?
2. Why does a versioned object have multiple version identifiers?
3. What are the three versioning states of an Amazon S3 bucket?
4. What is a delete marker?
5. How does deleting a specific version differ from a normal delete operation?
6. How does Google Cloud Storage identify object generations?
7. How does Azure Blob Storage identify versions?
8. Why can versioning increase storage costs?
9. How do lifecycle policies manage noncurrent versions?
10. Why is versioning not a complete backup strategy?
11. How can conditional writes help prevent conflicting updates?
12. Why should permanent version deletion permissions be restricted?

# 🗁 Summary

Object versioning preserves historical object states and allows applications to recover from accidental overwrites and certain deletion scenarios.

Amazon S3 uses version IDs and delete markers, Google Cloud Storage uses object generations, and Azure Blob Storage uses version IDs.

Versioning should be combined with retention policies, lifecycle management, access controls, concurrency protection, and independent backups to create a reliable data protection strategy.

# 🗁 Official Documentation

* [Amazon S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
* [Amazon S3 Delete Markers](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeleteMarker.html)
* [Amazon S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
* [Google Cloud Storage Object Versioning](https://cloud.google.com/storage/docs/object-versioning)
* [Azure Blob Versioning](https://learn.microsoft.com/en-us/azure/storage/blobs/versioning-overview)

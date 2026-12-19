# Objects in Object Storage

An **object** is the fundamental unit of data stored in an object storage system. It represents a complete data item together with its associated metadata and unique identifier.

Objects can contain many types of data, including:

* Images and photographs.
* Videos and audio files.
* PDF documents.
* Application uploads.
* Database backups.
* Application logs.
* Static website assets.
* Machine learning datasets.
* Software packages and archives.

Unlike traditional file storage, object storage does not require applications to interact with objects through a conventional directory and filesystem hierarchy.

Instead, applications access objects through APIs, SDKs, command-line tools, or HTTP endpoints.

# 🗁 Object Structure

An object generally consists of three fundamental elements:

1. **Data:** The actual content being stored.
2. **Metadata:** Information describing the object.
3. **Unique identifier:** The key used to identify the object within its bucket or container.

```mermaid
flowchart TD
    A[Stored Object] --> B[Object Data]
    A --> C[Object Metadata]
    A --> D[Object Identifier]

    B --> E[Image, Video, PDF, Backup]
    C --> F[Content Type, Size, Tags]
    D --> G[Object Key]
```

For example:

```text
Bucket: application-assets

Object:
  Key: images/profile-001.jpg
  Data: Binary image content
  Metadata:
    Content-Type: image/jpeg
    Content-Length: 245760
    Cache-Control: public, max-age=3600
```

The object key identifies the object, while metadata describes its properties.

# 🗁 Object Keys

An **object key** is the unique name used to identify an object within a bucket.

For example:

```text
images/profile-001.jpg
documents/invoice-1001.pdf
videos/tutorial-001.mp4
backups/database-2026-12-01.sql
```

The object key is not necessarily a filesystem path.

Many object storage systems treat the entire key as a flat string. Slash characters are commonly used to create logical groupings through prefixes.

For example:

```text
application-assets/
    images/profile-001.jpg
    images/product-001.png
    documents/invoice-1001.pdf
```

The prefixes `images/` and `documents/` help organize objects but do not necessarily represent physical directories.

### 🖆 Object Key Naming Best Practices

Use descriptive and predictable keys.

Good examples:

```text
users/1001/profile.jpg
products/2001/images/main.png
reports/2026/12/monthly-report.pdf
backups/postgresql/2026-12-01.sql
```

Avoid ambiguous keys:

```text
file1
test
image-final-new
document123
```

Additional recommendations:

* Use consistent naming conventions.
* Avoid sensitive personal information in keys.
* Use stable identifiers where possible.
* Include dates when they improve organization.
* Avoid unnecessary special characters.
* Consider URL encoding when keys contain spaces or reserved characters.
* Design prefixes around access patterns and operational requirements.

# 🗁 Object Metadata

Metadata describes an object without requiring an application to download its entire content.

For example, an image object may contain:

```text
Content-Type: image/jpeg
Content-Length: 245760
Cache-Control: public, max-age=3600
Last-Modified: Mon, 01 Dec 2026 10:00:00 GMT
```

Metadata can support content delivery, processing, classification, and application behavior.

### 🖆 System Metadata

System metadata is maintained or interpreted by the storage service.

Examples include:

* Object size.
* Last modification timestamp.
* Content type.
* Entity tag (ETag).
* Storage class.
* Encryption information.
* Version identifier.

The exact available fields depend on the provider.

### 🖆 User-Defined Metadata

Applications can attach custom metadata to objects.

Example:

```text
x-amz-meta-owner-id: 1001
x-amz-meta-upload-source: web-application
x-amz-meta-category: profile-image
```

User-defined metadata can store application-specific information.

However, large or frequently changing application records generally belong in a database rather than object metadata.

### 🖆 HTTP Metadata

Some metadata fields influence HTTP responses and browser behavior.

Common examples:

| Header | Purpose |
|---|---|
| Content-Type | Identifies the media type |
| Content-Disposition | Controls inline display or download behavior |
| Cache-Control | Defines caching behavior |
| Content-Encoding | Describes content encoding |
| Content-Language | Identifies the content language |

Example:

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="invoice.pdf"
Cache-Control: private, max-age=3600
```

Correct metadata helps browsers and other clients process downloaded objects appropriately.

# 🗁 Object Operations

Object storage services provide operations for managing stored objects.

### 🖆 Upload

Upload transfers data from an application or client to object storage.

```bash
aws s3 cp report.pdf s3://application-assets/documents/report.pdf
```

### 🖆 Download

Download retrieves an object from storage.

```bash
aws s3 cp \
  s3://application-assets/documents/report.pdf \
  ./report.pdf
```

### 🖆 Read Object Metadata

Applications can inspect object metadata without downloading the entire object.

```bash
aws s3api head-object \
  --bucket application-assets \
  --key documents/report.pdf
```

### 🖆 Delete

Delete removes an object or creates a deletion marker, depending on versioning and provider behavior.

```bash
aws s3 rm \
  s3://application-assets/documents/report.pdf
```

### 🖆 Copy

Copy creates another object using an existing object's data.

```bash
aws s3 cp \
  s3://application-assets/images/profile.jpg \
  s3://application-assets/archives/profile-backup.jpg
```

### 🖆 List

List retrieves object keys matching a bucket or prefix.

```bash
aws s3 ls \
  s3://application-assets/images/
```

Object listing behavior and pagination are provider-specific. Applications should use pagination for large collections rather than assuming every result is returned in one response.

# 🗁 Object Upload Architecture

Applications commonly use two different upload approaches.

### 🖆 Backend-Mediated Upload

The client sends the file to the application backend. The backend validates the request and uploads the file to object storage.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend API
    participant S as Object Storage
    participant D as Database

    U->>F: Select file
    F->>B: Upload request
    B->>B: Authenticate and validate
    B->>S: Upload object
    S-->>B: Object key and result
    B->>D: Save object reference
    D-->>B: Record saved
    B-->>F: Upload successful
    F-->>U: Display confirmation
```

Advantages:

* Centralized validation.
* Easier integration with business logic.
* Backend controls storage credentials.
* Convenient for smaller uploads.

Disadvantages:

* Backend handles file traffic.
* Increased application bandwidth consumption.
* More memory and processing requirements.
* Large uploads may require additional infrastructure.

### 🖆 Direct-to-Object-Storage Upload

The backend generates a temporary upload URL. The browser uploads the file directly to object storage.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend API
    participant S as Object Storage
    participant D as Database

    U->>F: Select file
    F->>B: Request upload URL
    B->>B: Authenticate and authorize
    B->>B: Generate temporary upload URL
    B-->>F: Upload URL and object key
    F->>S: Upload file directly
    S-->>F: Upload result
    F->>B: Confirm upload
    B->>S: Verify stored object
    B->>D: Save object reference
    B-->>F: Upload completed
```

Advantages:

* Reduces backend bandwidth consumption.
* Supports large file uploads.
* Improves scalability.
* Keeps permanent storage credentials on the server.

Disadvantages:

* Requires careful URL expiration and permissions.
* Requires upload verification.
* Requires correct CORS configuration for browser uploads.
* May require additional cleanup for incomplete uploads.

# 🗁 Presigned URLs

A presigned URL grants temporary access to a specific object operation.

It can allow a user to upload or download an object without receiving permanent cloud credentials.

Example conceptual URL:

```text
https://storage.example.com/bucket/object?
signature=temporary-signature
&expires=temporary-expiration
```

The actual format depends on the provider.

### 🖆 Common Use Cases

* Uploading profile pictures.
* Downloading private documents.
* Sharing temporary reports.
* Uploading videos.
* Transferring large files.

### 🖆 Security Considerations

* Use short expiration periods.
* Generate URLs only after authorization.
* Restrict the permitted operation.
* Restrict the object key where supported.
* Avoid logging complete signed URLs.
* Validate uploaded content independently.
* Do not assume a successful upload means the file is safe.

A presigned URL is a temporary bearer credential. Anyone who obtains a valid URL may be able to perform its permitted operation until it expires or becomes invalid.

# 🗁 Object Size and Multipart Upload

Object storage services support different object size limits and upload mechanisms.

For small objects, a single upload request may be sufficient.

For large objects, multipart or resumable upload mechanisms are commonly used.

### 🖆 Multipart Upload

Multipart upload divides a large object into smaller parts.

```mermaid
flowchart TD
    A[Large File] --> B[Split into Parts]
    B --> C[Part 1]
    B --> D[Part 2]
    B --> E[Part 3]
    B --> F[Part 4]

    C --> G[Object Storage]
    D --> G
    E --> G
    F --> G

    G --> H[Complete Multipart Upload]
    H --> I[Final Object]
```

Benefits include:

* Parallel uploads.
* Improved throughput.
* Retry of individual failed parts.
* Better support for large files.
* More resilient transfer behavior.

Incomplete multipart uploads may leave stored parts that incur storage charges. Configure lifecycle cleanup where supported.

### 🖆 Resumable Upload

Resumable upload allows a transfer to continue after interruption without restarting the entire file.

It is useful for:

* Unstable internet connections.
* Large video uploads.
* Mobile applications.
* Remote data ingestion.

Multipart and resumable upload implementations are not identical across providers.

# 🗁 Object Versioning

Versioning allows multiple versions of an object to coexist.

Suppose an application repeatedly updates a configuration file:

```text
configuration.json

Version 1: Initial configuration
Version 2: Updated configuration
Version 3: Latest configuration
```

Instead of simply replacing the previous data, a versioned storage system can preserve earlier versions.

Benefits include:

* Recovery from accidental overwrites.
* Recovery from certain accidental deletions.
* Audit and rollback capabilities.
* Protection against some application errors.

Versioning behavior, deletion markers, retention, and recovery procedures depend on the storage provider.

Versioning also increases storage consumption, so lifecycle policies should account for old versions.

# 🗁 Object Storage Classes

Many object storage systems offer multiple storage classes or tiers.

The appropriate class depends on access frequency, retrieval requirements, retention, and cost.

Common categories include:

| Category | Typical usage |
|---|---|
| Standard or hot | Frequently accessed objects |
| Infrequent access or cool | Occasionally accessed objects |
| Archive or cold | Long-term retention |
| Deep archive | Rarely retrieved data |

Storage class selection affects:

* Storage cost.
* Retrieval cost.
* Retrieval latency.
* Minimum storage duration.
* Availability characteristics.
* Operational requirements.

Not every provider offers identical classes or capabilities.

# 🗁 Object Integrity

Object integrity ensures that stored data has not been unintentionally corrupted or altered during transfer or storage.

### 🖆 Checksums

A checksum is calculated from object data and can be used to verify content integrity.

Common algorithms include:

* CRC32.
* CRC32C.
* SHA-256.
* MD5, where supported for the relevant operation.

For example:

```bash
sha256sum report.pdf
```

The resulting digest can be compared with a trusted checksum generated before upload.

### 🖆 ETag

An ETag is an identifier returned by some object storage APIs.

It may be useful for conditional requests and caching.

However, an ETag should not universally be treated as an MD5 checksum. Multipart uploads and encryption configurations can change its meaning.

Use provider-supported checksum fields when reliable content-integrity verification is required.

# 🗁 Object Consistency

Consistency describes how object storage behaves when data is written, updated, or deleted and then read by clients.

Applications should understand the consistency guarantees of their selected service.

Important questions include:

* When does a newly uploaded object become readable?
* What happens when an object is overwritten?
* How are concurrent writes handled?
* When are deletions visible?
* How do replicated objects behave?
* Are listings immediately consistent?

Do not assume every object storage system has identical consistency semantics.

For distributed architectures, use explicit object versions, conditional writes, checksums, and application-level coordination where required.

# 🗁 Object Security

Objects may contain confidential or sensitive information.

Security controls should protect data throughout its lifecycle.

### 🖆 Encryption at Rest

Encryption at rest protects stored object data.

Depending on the provider, encryption may use:

* Provider-managed keys.
* Customer-managed keys.
* Customer-provided keys.

### 🖆 Encryption in Transit

Use HTTPS when transferring objects between applications and storage services.

### 🖆 Access Authorization

Ensure each application identity has only the required object permissions.

For example:

```text
Upload service:
  Write: uploads/*

Image processor:
  Read: uploads/*
  Write: processed/*

Download service:
  Read: processed/*
```

### 🖆 Malware and Content Validation

Applications should not trust uploaded files simply because they have a valid filename or extension.

A secure upload workflow can include:

1. Authentication and authorization.
2. File size validation.
3. Extension and content-type validation.
4. Content signature inspection.
5. Malware scanning where appropriate.
6. Quarantine before publication.
7. Controlled access to approved objects.

### 🖆 Object Access Logging

Logging can help investigate:

* Unauthorized access attempts.
* Unexpected downloads.
* Suspicious upload patterns.
* Data deletion events.
* Configuration changes.

Logging capabilities and retention vary by provider.

# 🗁 Database References to Objects

Applications commonly store actual files in object storage while keeping their references and business metadata in a relational database.

For example:

```text
Database: files

id: 1001
owner_id: 25
bucket_name: application-assets
object_key: users/25/profile.jpg
content_type: image/jpeg
size: 245760
created_at: 2026-12-01
```

This separation offers several benefits:

* Database queries do not need to load large binary files.
* Object storage handles large data efficiently.
* Application metadata remains relational.
* Access can be controlled through application authorization.
* Objects can be processed asynchronously.

### 🖆 Recommended Architecture

```mermaid
flowchart TD
    A[Frontend] --> B[Backend API]
    B --> C[Authentication and Authorization]
    B --> D[Relational Database]
    B --> E[Object Storage]

    D --> F[Object Key and File Metadata]
    E --> G[Actual File Data]

    B --> H[Temporary Download URL]
    H --> A
```

Store stable object references rather than temporary presigned URLs in the database.

Generate temporary URLs when users need access.

# 🗁 Practical Lab: Upload and Inspect an S3 Object

This lab uses the AWS CLI to upload an object, inspect its metadata, download it, and verify its checksum.

### 🖆 Prerequisites

* AWS CLI installed.
* An authenticated AWS identity.
* An existing bucket.
* Permission to upload, read, and inspect objects.

Set the bucket and key:

```bash
export BUCKET_NAME=my-hands-on-notes-assets
export OBJECT_KEY=lab/documents/example.txt
```

### 🖆 Create a Sample Object

```bash
mkdir -p object-lab

echo "Hands-on Notes object storage lab" \
  > object-lab/example.txt
```

Calculate its checksum:

```bash
sha256sum object-lab/example.txt
```

### 🖆 Upload the Object

```bash
aws s3 cp \
  object-lab/example.txt \
  "s3://$BUCKET_NAME/$OBJECT_KEY" \
  --content-type text/plain \
  --cache-control "no-cache"
```

### 🖆 Inspect Object Metadata

```bash
aws s3api head-object \
  --bucket "$BUCKET_NAME" \
  --key "$OBJECT_KEY"
```

Review the response for fields such as:

* ContentLength.
* ContentType.
* LastModified.
* ETag.
* VersionId, when versioning is enabled.
* ServerSideEncryption, when returned.

### 🖆 Download the Object

```bash
aws s3 cp \
  "s3://$BUCKET_NAME/$OBJECT_KEY" \
  object-lab/downloaded.txt
```

### 🖆 Verify the Downloaded Content

```bash
sha256sum object-lab/downloaded.txt
```

Compare the checksum with the original file.

Matching SHA-256 checksums provide evidence that the downloaded file has the same content as the original file.

### 🖆 Add User-Defined Metadata

Upload the file again with custom metadata:

```bash
aws s3api put-object \
  --bucket "$BUCKET_NAME" \
  --key "lab/documents/metadata-example.txt" \
  --body object-lab/example.txt \
  --content-type text/plain \
  --metadata owner=hands-on-notes,category=training
```

Inspect the metadata:

```bash
aws s3api head-object \
  --bucket "$BUCKET_NAME" \
  --key "lab/documents/metadata-example.txt"
```

### 🖆 List the Lab Objects

```bash
aws s3 ls \
  "s3://$BUCKET_NAME/lab/" \
  --recursive
```

### 🖆 Clean Up

```bash
aws s3 rm \
  "s3://$BUCKET_NAME/$OBJECT_KEY"

aws s3 rm \
  "s3://$BUCKET_NAME/lab/documents/metadata-example.txt"
```

Only remove objects created specifically for this lab.

# 🗁 Common Mistakes

### 🖆 Treating Object Keys as Real Directories

Prefixes create logical organization, not necessarily physical filesystem directories.

### 🖆 Storing Large Files in Relational Databases Without a Clear Requirement

Large binary files can increase database storage and backup requirements.

Object storage is often a better fit for application file content.

### 🖆 Trusting ETags as Universal Checksums

ETags do not always represent MD5 hashes.

Use supported checksum mechanisms for integrity verification.

### 🖆 Storing Temporary URLs Permanently

Presigned URLs expire and should not be treated as permanent object identifiers.

Store the bucket and object key instead.

### 🖆 Ignoring Multipart Upload Cleanup

Incomplete multipart uploads can retain billable parts.

Configure cleanup policies and monitor unfinished uploads.

### 🖆 Allowing Arbitrary Object Keys

Uncontrolled keys can create collisions, naming inconsistencies, and access-control problems.

Generate predictable keys on the backend and validate user-provided input.

### 🖆 Trusting Uploaded Content

A file extension or browser-provided MIME type does not prove that the content is safe.

Validate and inspect uploads before making them available to other users.

# 🗁 Best Practices

* Use predictable object key conventions.
* Store business metadata in a database when appropriate.
* Set accurate content types and HTTP metadata.
* Use checksums for important data transfers.
* Use multipart or resumable uploads for large files.
* Use presigned URLs for controlled direct uploads and downloads.
* Keep permanent cloud credentials out of client applications.
* Enable versioning when recovery requirements justify it.
* Apply lifecycle rules to old versions and incomplete uploads.
* Validate uploaded content.
* Apply encryption and least-privilege access controls.
* Monitor object operations and storage consumption.
* Design object keys around actual access patterns.
* Test object recovery and integrity verification.

# 🗁 Knowledge Check

1. What are the three fundamental elements of an object?
2. What is an object key?
3. Why are object prefixes not necessarily real directories?
4. What is the difference between system metadata and user-defined metadata?
5. How does a presigned URL work?
6. What are the benefits of multipart upload?
7. Why should incomplete multipart uploads be cleaned up?
8. What is the purpose of an object checksum?
9. Why should an ETag not always be treated as an MD5 checksum?
10. How does object versioning support recovery?
11. Why should applications store object keys rather than temporary signed URLs?
12. What is the difference between backend-mediated and direct-to-object-storage uploads?

# 🗁 Summary

Objects are the core data units of object storage. Each object combines data, metadata, and a unique key within a bucket.

Understanding object keys, metadata, upload mechanisms, integrity verification, versioning, security, and database integration helps developers build reliable file-storage architectures.

Objects are not simply files placed in cloud folders. They are resources managed through distributed storage APIs and provider-specific capabilities.

# 🗁 Official Documentation

* [Amazon S3 Objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html)
* [Amazon S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
* [Amazon S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
* [Google Cloud Storage Objects](https://cloud.google.com/storage/docs/objects)
* [Azure Blob Storage Overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)

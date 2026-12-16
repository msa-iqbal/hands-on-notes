# Google Cloud Storage

**Google Cloud Storage (GCS)** is a scalable, durable, and highly available object storage service provided by Google Cloud.

It allows applications and users to store and retrieve unstructured data such as images, videos, documents, backups, logs, datasets, and application files.

Cloud Storage organizes data into buckets and objects. A bucket provides a logical container for storing objects, while an object represents an individual piece of stored data.

Cloud Storage is commonly used for application file storage, static website assets, data lakes, backups, media delivery, and archival workloads.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Storage and object storage.
* Explain buckets and objects.
* Understand Cloud Storage architecture.
* Create and manage storage buckets.
* Upload, download, and delete objects.
* Configure storage locations.
* Understand object names and metadata.
* Configure access control and IAM permissions.
* Use Cloud Storage through Google Cloud CLI.
* Apply security, lifecycle, and cost optimization practices.

# 🗁 What Is Google Cloud Storage?

Google Cloud Storage is an object storage service designed to store large amounts of unstructured data.

Unlike traditional block storage or file systems, object storage stores data as individual objects inside buckets.

An object contains:

* Object data.
* Object name.
* Metadata.
* Generation identifier.
* Storage-related properties.

For example, an application might store uploaded profile images in a Cloud Storage bucket.

```text
Google Cloud Project
│
└── Cloud Storage
    │
    └── Bucket: ecommerce-assets
        │
        ├── products/
        │   ├── laptop.jpg
        │   └── phone.jpg
        │
        ├── users/
        │   ├── user-101.png
        │   └── user-102.png
        │
        └── documents/
            └── invoice-1001.pdf
```

The folder-like structure shown above is generally represented through object names and prefixes rather than traditional directories.

# 🗁 Object Storage Architecture

Cloud Storage stores data as objects inside buckets.

```mermaid
flowchart TD
    A["Application or User"]
    A --> B["Google Cloud Storage API"]
    B --> C["Storage Bucket"]
    C --> D["Object 1: image.jpg"]
    C --> E["Object 2: document.pdf"]
    C --> F["Object 3: backup.zip"]
    D --> G["Object Data and Metadata"]
    E --> H["Object Data and Metadata"]
    F --> I["Object Data and Metadata"]
```

Applications can interact with Cloud Storage through:

* Google Cloud Console.
* Google Cloud CLI.
* Client libraries.
* REST APIs.
* Signed URLs.
* Other supported Google Cloud services.

# 🗁 Key Cloud Storage Concepts

**Bucket**

A bucket is a named container that stores objects.

Every Cloud Storage object belongs to a bucket.

**Object**

An object is an individual stored data item.

Examples include images, videos, PDFs, database exports, and compressed archives.

**Object name**

An object name identifies an object within its bucket.

For example:

```text
products/laptop.jpg
```

**Object metadata**

Metadata contains information about an object, such as content type, size, timestamps, and custom metadata.

**Generation**

A generation identifies a particular version of an object.

Object generations are important for versioning, conditional operations, and concurrency control.

**Metageneration**

A metageneration identifies a version of an object's metadata.

It changes when the object's metadata is updated.

# 🗁 Cloud Storage Features

**Scalability**

Cloud Storage supports large-scale object storage without requiring users to manage storage servers.

**Durability**

Google Cloud Storage is designed for high data durability.

**Availability**

Storage availability depends on the selected storage location and service configuration.

**Storage classes**

Different storage classes support different access patterns and cost requirements.

**Object versioning**

Object Versioning can preserve previous object generations when objects are replaced or deleted.

**Lifecycle management**

Lifecycle rules automate object transitions and deletion.

**IAM integration**

Access can be controlled through Google Cloud IAM.

**Encryption**

Cloud Storage encrypts stored data by default and supports additional key-management configurations.

**Data transfer**

Objects can be accessed through APIs, CLI tools, client libraries, and signed URLs.

# 🗁 Creating a Cloud Storage Bucket

A bucket must exist before objects can be uploaded to it.

Bucket names must be globally unique within the Cloud Storage namespace.

A bucket name should:

* Follow Cloud Storage naming requirements.
* Avoid sensitive information.
* Be suitable for long-term use.
* Avoid names that conflict with another bucket.

Create a bucket using Google Cloud CLI:

```bash
gcloud storage buckets create gs://hands-on-notes-assets \
  --location=asia-south1
```

Replace the bucket name with a globally unique name.

Specify a storage class:

```bash
gcloud storage buckets create gs://hands-on-notes-backups \
  --location=asia-south1 \
  --default-storage-class=STANDARD
```

The bucket's location and storage class affect supported features, data residency, availability characteristics, and cost.

# 🗁 Understanding Bucket Locations

Cloud Storage supports different location types.

**Single-region**

A single-region bucket stores data within a selected region.

It is useful when data residency, regional access, or regional application architecture is important.

**Dual-region**

A dual-region bucket stores data across two selected regions within a supported configuration.

It can improve geographic resilience and support workloads requiring access across those regions.

**Multi-region**

A multi-region bucket stores data across multiple regions within a supported geographic area.

It is useful for globally distributed applications and workloads requiring broader geographic availability.

Example locations:

```text
Single Region:
asia-south1

Dual Region:
A supported pair of regions

Multi-region:
ASIA
```

Location availability and supported combinations depend on the Cloud Storage configuration.

# 🗁 Listing Buckets

List all buckets in the active project:

```bash
gcloud storage buckets list
```

Inspect a bucket:

```bash
gcloud storage buckets describe gs://hands-on-notes-assets
```

Display bucket metadata:

```bash
gcloud storage buckets describe gs://hands-on-notes-assets \
  --format="yaml"
```

The bucket description includes properties such as location, storage class, IAM configuration, and other settings.

# 🗁 Uploading Objects

The `gcloud storage cp` command copies files into Cloud Storage.

Upload a single file:

```bash
gcloud storage cp image.jpg gs://hands-on-notes-assets/
```

Upload a file with a custom object name:

```bash
gcloud storage cp report.pdf \
  gs://hands-on-notes-assets/documents/annual-report.pdf
```

Upload multiple files:

```bash
gcloud storage cp *.jpg gs://hands-on-notes-assets/images/
```

Upload a directory recursively:

```bash
gcloud storage cp --recursive ./uploads \
  gs://hands-on-notes-assets/uploads
```

Cloud Storage treats the resulting object names as flat names containing prefixes. The command-line tool provides directory-like behavior for convenience.

# 🗁 Downloading Objects

Download an object:

```bash
gcloud storage cp \
  gs://hands-on-notes-assets/documents/annual-report.pdf \
  ./annual-report.pdf
```

Download multiple objects using a wildcard:

```bash
gcloud storage cp \
  'gs://hands-on-notes-assets/images/*.jpg' \
  ./images/
```

Download an entire bucket recursively:

```bash
gcloud storage cp --recursive \
  gs://hands-on-notes-assets \
  ./cloud-storage-backup/
```

Use recursive downloads carefully when buckets contain large amounts of data.

# 🗁 Listing Objects

List objects in a bucket:

```bash
gcloud storage ls gs://hands-on-notes-assets
```

List objects recursively:

```bash
gcloud storage ls --recursive gs://hands-on-notes-assets
```

List objects under a prefix:

```bash
gcloud storage ls gs://hands-on-notes-assets/images/
```

Display object details:

```bash
gcloud storage objects describe \
  gs://hands-on-notes-assets/image.jpg
```

Object listing is useful for verifying uploads, checking object names, and inspecting stored data.

# 🗁 Deleting Objects

Delete a single object:

```bash
gcloud storage rm \
  gs://hands-on-notes-assets/image.jpg
```

Delete all objects under a prefix:

```bash
gcloud storage rm --recursive \
  gs://hands-on-notes-assets/temporary/
```

Delete all objects in a bucket:

```bash
gcloud storage rm --recursive \
  gs://hands-on-notes-assets/**
```

Review the target paths before running recursive deletion commands.

# 🗁 Copying Objects

Copy an object within the same bucket:

```bash
gcloud storage cp \
  gs://hands-on-notes-assets/image.jpg \
  gs://hands-on-notes-assets/archive/image.jpg
```

Copy an object between buckets:

```bash
gcloud storage cp \
  gs://source-bucket/data.csv \
  gs://destination-bucket/data.csv
```

Copying creates another object. It does not automatically remove the source object.

# 🗁 Moving and Renaming Objects

Cloud Storage does not use traditional filesystem rename operations.

A move or rename is generally implemented through a copy followed by deletion of the original object.

Move an object:

```bash
gcloud storage mv \
  gs://hands-on-notes-assets/old-name.jpg \
  gs://hands-on-notes-assets/new-name.jpg
```

Move an object to another bucket:

```bash
gcloud storage mv \
  gs://source-bucket/report.pdf \
  gs://destination-bucket/reports/report.pdf
```

The operation may involve copying and deleting data, so permissions, object size, retention policies, and versioning behavior should be considered.

# 🗁 Understanding Object Names

Object names are strings that identify objects within a bucket.

For example:

```text
users/101/profile.png
products/electronics/laptop.jpg
backups/database-2026-11-30.sql
```

The slash character is commonly used to create logical prefixes.

Cloud Storage does not require these prefixes to represent physical directories.

An application can organize object names according to its own naming conventions.

Recommended naming practices include:

* Use predictable naming conventions.
* Avoid unnecessary special characters.
* Include meaningful identifiers.
* Avoid storing sensitive personal information in object names.
* Design prefixes for application access patterns.
* Avoid relying on filesystem directory semantics.

# 🗁 Object Metadata

Cloud Storage objects contain system metadata and can also contain custom metadata.

**System metadata**

Examples include:

* Content type.
* Content encoding.
* Cache control.
* Content disposition.
* Object size.
* Creation time.
* Generation.
* Storage class.

**Custom metadata**

Custom metadata allows applications to attach additional key-value information.

Example:

```bash
gcloud storage objects update \
  gs://hands-on-notes-assets/image.jpg \
  --update-custom-metadata=department=marketing,environment=production
```

Inspect metadata:

```bash
gcloud storage objects describe \
  gs://hands-on-notes-assets/image.jpg
```

Metadata is useful for application classification, content delivery, and object management.

Do not store secrets or sensitive credentials in custom metadata.

# 🗁 Accessing Cloud Storage Objects

Objects can be accessed using several methods.

**Authenticated access**

Users and applications authenticate through Google Cloud identity and receive permissions through IAM.

**Signed URLs**

Signed URLs provide time-limited access to specific Cloud Storage resources.

They are useful when an application needs to let a user upload or download an object without granting that user direct Google Cloud credentials.

**Public access**

An object can be made publicly accessible when the bucket's configuration and organizational policies allow it.

Public access should be enabled only when intentionally required.

# 🗁 Cloud Storage Access Using Google Cloud Console

```mermaid
flowchart TD
    A["Google Cloud Console"] --> B["Cloud Storage"]

    B --> C["Bucket Browser"]
    C --> D["Create Bucket"]
    C --> E["Select Existing Bucket"]

    D --> F["Configure Bucket"]
    F --> G["Bucket Name"]
    F --> H["Location and Storage Class"]
    F --> I["Access Control"]
    F --> J["Data Protection"]

    G --> K["Create Bucket"]
    H --> K
    I --> K
    J --> K

    K --> L["Bucket Objects"]
    E --> L

    L --> M["Upload Objects"]
    L --> N["Download Objects"]
    L --> O["Delete Objects"]
    L --> P["Manage Permissions"]

    M --> Q["Cloud Object Storage"]
    N --> Q
    O --> Q
    P --> Q
```

To manage objects through the Console:

1. Open Google Cloud Console.
2. Select the appropriate project.
3. Navigate to **Cloud Storage**.
4. Open **Buckets**.
5. Select the required bucket.
6. Browse existing objects.
7. Upload, download, or delete objects.
8. Inspect object details and metadata.
9. Review access permissions.

The Console provides a graphical interface for bucket and object administration.

# 🗁 Cloud Storage and IAM

Cloud Storage integrates with Google Cloud IAM for access control.

IAM permissions determine which users and service accounts can perform operations.

Common roles include:

| IAM Role | Purpose |
|---|---|
| `roles/storage.objectViewer` | View objects and object metadata |
| `roles/storage.objectCreator` | Create objects |
| `roles/storage.objectUser` | Read, create, update, and delete objects within granted scope |
| `roles/storage.objectAdmin` | Manage objects |
| `roles/storage.bucketViewer` | View bucket metadata |
| `roles/storage.bucketAdmin` | Manage bucket configuration and permissions |
| `roles/storage.admin` | Full Cloud Storage administration |

Prefer the narrowest role that supports the required operation.

Grant object viewer access at bucket level:

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://hands-on-notes-assets \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

Grant object creator access to a service account:

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://hands-on-notes-assets \
  --member="serviceAccount:app-storage@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectCreator"
```

Replace the example identities with actual principals.

# 🗁 Uniform Bucket-Level Access

Uniform bucket-level access makes IAM the mechanism for controlling access to objects in a bucket.

When enabled, object-level ACLs are disabled.

This simplifies permission management and provides centralized IAM-based access control.

Enable uniform bucket-level access:

```bash
gcloud storage buckets update \
  gs://hands-on-notes-assets \
  --uniform-bucket-level-access
```

Inspect the bucket configuration:

```bash
gcloud storage buckets describe \
  gs://hands-on-notes-assets
```

Uniform bucket-level access is generally a good choice for new application buckets that use IAM-based authorization.

# 🗁 Public Access Prevention

Public access prevention helps prevent buckets and objects from becoming publicly accessible through public IAM principals or ACL-based access.

Enable public access prevention:

```bash
gcloud storage buckets update \
  gs://hands-on-notes-assets \
  --public-access-prevention
```

This is useful for private application storage, backups, internal documents, and sensitive business data.

Public access prevention and uniform bucket-level access address different aspects of access control and can be used together.

# 🗁 Cloud Storage Encryption

Cloud Storage encrypts data at rest by default.

It also supports encryption in transit when clients use secure communication protocols.

Common encryption options include:

**Google-managed encryption keys**

Google manages the encryption keys and encryption operations.

This is the default encryption approach for Cloud Storage.

**Customer-managed encryption keys (CMEK)**

Customers manage keys through Cloud Key Management Service.

CMEK provides additional control over key lifecycle and access policies.

**Customer-supplied encryption keys (CSEK)**

Customers supply encryption keys for supported operations.

CSEK places additional responsibility on customers to securely manage and preserve those keys.

Select an encryption strategy according to security, compliance, and operational requirements.

# 🗁 Storage Classes

Cloud Storage offers storage classes designed for different access patterns.

Common classes include:

| Storage Class | Typical Access Pattern |
|---|---|
| Standard | Frequently accessed data |
| Nearline | Data accessed approximately once per month |
| Coldline | Data accessed approximately once per quarter |
| Archive | Data accessed less than once per year |

Storage class selection affects storage pricing, retrieval costs, and minimum storage duration considerations.

A lower storage price does not necessarily mean lower total cost if objects are frequently retrieved.

Storage class details are covered in the next document.

# 🗁 Cloud Storage Versioning

Object Versioning allows Cloud Storage to preserve previous generations of an object when it is replaced or deleted.

For example:

```text
Bucket: application-backups
│
└── database.sql
    │
    ├── Generation 1001
    ├── Generation 1002
    └── Generation 1003
```

Enable Object Versioning:

```bash
gcloud storage buckets update \
  gs://hands-on-notes-assets \
  --versioning
```

Inspect bucket versioning:

```bash
gcloud storage buckets describe \
  gs://hands-on-notes-assets
```

List object versions:

```bash
gcloud storage ls --all-versions \
  gs://hands-on-notes-assets/
```

Object Versioning can help recover previous object generations, but it can increase storage consumption.

Versioning is not a complete backup or disaster recovery strategy.

# 🗁 Lifecycle Management

Cloud Storage lifecycle management automates actions on objects based on configured rules.

Common lifecycle actions include:

* Changing storage class.
* Deleting objects.
* Managing older object generations.
* Removing objects that meet age or other supported conditions.

For example, an organization may want to delete temporary files after 30 days.

Example lifecycle configuration:

```json
{
  "rule": [
    {
      "action": {
        "type": "Delete"
      },
      "condition": {
        "age": 30,
        "matchesPrefix": [
          "temporary/"
        ]
      }
    }
  ]
}
```

Save the configuration as `lifecycle.json`.

Apply the lifecycle policy:

```bash
gcloud storage buckets update \
  gs://hands-on-notes-assets \
  --lifecycle-file=lifecycle.json
```

Inspect lifecycle configuration:

```bash
gcloud storage buckets describe \
  gs://hands-on-notes-assets
```

Lifecycle policies should be reviewed carefully because matching objects may be deleted automatically.

# 🗁 Cloud Storage Integration with Applications

Applications can interact with Cloud Storage through official client libraries.

Common use cases include:

* User file uploads.
* Image storage.
* Video storage.
* Document management.
* Backup processing.
* Static assets.
* Data ingestion pipelines.

A typical application architecture:

```mermaid
flowchart TD
    A["User"]
    A --> B["Web Application"]
    B --> C["Backend API"]
    C --> D["Cloud Storage"]
    D --> E["Uploaded Object"]
    C --> F["Database"]
    F --> G["Object Metadata and Reference"]
```

The application can store object data in Cloud Storage and store associated metadata or object references in a database.

For large uploads, signed URLs can allow clients to upload directly to Cloud Storage without routing the entire file through the application server.

# 🗁 Cloud Storage with Node.js

The official Google Cloud Storage client library for Node.js is `@google-cloud/storage`.

Install the package:

```bash
npm install @google-cloud/storage
```

Create a storage client:

```javascript
const { Storage } = require("@google-cloud/storage");

const storage = new Storage();

const bucket = storage.bucket("hands-on-notes-assets");
```

Upload a file:

```javascript
async function uploadFile(filePath, destination) {
  const [file] = await bucket.upload(filePath, {
    destination,
    resumable: true
  });

  console.log(`Uploaded: ${file.name}`);
}

uploadFile("./report.pdf", "documents/report.pdf")
  .catch(console.error);
```

Download an object:

```javascript
async function downloadFile(objectName, destination) {
  await bucket.file(objectName).download({
    destination
  });

  console.log("Download completed");
}

downloadFile(
  "documents/report.pdf",
  "./report-downloaded.pdf"
).catch(console.error);
```

List objects:

```javascript
async function listFiles() {
  const [files] = await bucket.getFiles();

  for (const file of files) {
    console.log(file.name);
  }
}

listFiles().catch(console.error);
```

Delete an object:

```javascript
async function deleteFile(objectName) {
  await bucket.file(objectName).delete();

  console.log("Object deleted");
}

deleteFile("documents/report.pdf").catch(console.error);
```

For production applications, use an attached service account or another supported authentication mechanism. Avoid embedding service account private keys in application source code.

# 🗁 Signed URLs

Signed URLs allow temporary access to a specific object or upload operation.

They are particularly useful when a backend needs to authorize a user without exposing its own Google Cloud credentials.

Example: Generate a signed URL for downloading an object.

```javascript
const { Storage } = require("@google-cloud/storage");

const storage = new Storage();

async function generateDownloadUrl() {
  const file = storage
    .bucket("hands-on-notes-assets")
    .file("documents/report.pdf");

  const [url] = await file.getSignedUrl({
    version: "v4",
    action: "read",
    expires: Date.now() + 15 * 60 * 1000
  });

  console.log(url);
}

generateDownloadUrl().catch(console.error);
```

The URL expires after the configured time.

Signed URL generation requires appropriate signing credentials and permissions.

# 🗁 Cloud Storage Monitoring

Cloud Storage integrates with Google Cloud monitoring and logging capabilities.

Important operational information includes:

* Storage consumption.
* Object count.
* Request volume.
* API errors.
* Data retrieval activity.
* Data transfer.
* Bucket configuration.
* Access and audit activity.

Monitoring can help identify unexpected data growth, excessive API requests, and potential access problems.

Use Cloud Monitoring, Cloud Logging, and supported audit logs to investigate storage activity.

# 🗁 Cloud Storage Best Practices

**Use meaningful bucket names**

Choose predictable names that reflect the application's purpose.

**Separate environments**

Use separate buckets or clearly defined storage boundaries for development, testing, and production.

**Enable uniform bucket-level access**

Prefer centralized IAM-based permissions when appropriate.

**Enable public access prevention**

Keep private storage private unless public access is an explicit requirement.

**Use dedicated service accounts**

Give applications only the permissions they need.

**Choose suitable storage locations**

Consider data residency, application latency, availability, and compliance requirements.

**Select appropriate storage classes**

Match storage class to actual access frequency and retention requirements.

**Use lifecycle policies**

Automate retention and cleanup for temporary and aging data.

**Enable versioning when useful**

Protect against accidental object replacement or deletion.

**Use signed URLs for temporary access**

Avoid granting broad bucket permissions when a user needs access to only one object.

**Protect sensitive data**

Use suitable encryption, access controls, and audit logging.

**Monitor storage usage**

Track object growth, request volume, and data retrieval costs.

**Avoid unnecessary object churn**

Design upload and update workflows to reduce avoidable copies and deletions.

# 🗁 Practical Lab: Create and Manage a Cloud Storage Bucket

In this lab, you will create a bucket, upload files, inspect objects, configure metadata, and clean up resources.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Authenticated Google Cloud account.
* Cloud Storage permissions.
* Billing configured where required.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Create a bucket**

Use a globally unique bucket name:

```bash
gcloud storage buckets create \
  gs://YOUR_UNIQUE_BUCKET_NAME \
  --location=asia-south1 \
  --default-storage-class=STANDARD
```

**Step 3: Create sample files**

```bash
mkdir storage-lab

echo "Google Cloud Storage Lab" \
  > storage-lab/readme.txt

echo "Hands-on-Notes storage example" \
  > storage-lab/notes.txt
```

**Step 4: Upload files**

```bash
gcloud storage cp --recursive \
  storage-lab \
  gs://YOUR_UNIQUE_BUCKET_NAME/
```

**Step 5: List bucket objects**

```bash
gcloud storage ls --recursive \
  gs://YOUR_UNIQUE_BUCKET_NAME/
```

**Step 6: Download an object**

```bash
gcloud storage cp \
  gs://YOUR_UNIQUE_BUCKET_NAME/storage-lab/readme.txt \
  ./downloaded-readme.txt
```

**Step 7: Inspect object metadata**

```bash
gcloud storage objects describe \
  gs://YOUR_UNIQUE_BUCKET_NAME/storage-lab/readme.txt
```

**Step 8: Enable uniform bucket-level access**

```bash
gcloud storage buckets update \
  gs://YOUR_UNIQUE_BUCKET_NAME \
  --uniform-bucket-level-access
```

**Step 9: Enable public access prevention**

```bash
gcloud storage buckets update \
  gs://YOUR_UNIQUE_BUCKET_NAME \
  --public-access-prevention
```

**Step 10: Enable object versioning**

```bash
gcloud storage buckets update \
  gs://YOUR_UNIQUE_BUCKET_NAME \
  --versioning
```

**Step 11: Update an existing object**

```bash
echo "Updated storage lab content" \
  > storage-lab/readme.txt

gcloud storage cp \
  storage-lab/readme.txt \
  gs://YOUR_UNIQUE_BUCKET_NAME/storage-lab/readme.txt
```

**Step 12: Inspect object generations**

```bash
gcloud storage ls --all-versions \
  gs://YOUR_UNIQUE_BUCKET_NAME/storage-lab/readme.txt
```

**Step 13: Inspect bucket configuration**

```bash
gcloud storage buckets describe \
  gs://YOUR_UNIQUE_BUCKET_NAME
```

**Step 14: Clean up the lab**

Delete objects and bucket:

```bash
gcloud storage rm --recursive \
  gs://YOUR_UNIQUE_BUCKET_NAME/**
```

Then delete the empty bucket:

```bash
gcloud storage buckets delete \
  gs://YOUR_UNIQUE_BUCKET_NAME
```

If Object Versioning is enabled, noncurrent object generations may remain. Remove retained generations before deleting the bucket.

**Expected Result**

You should have:

* Created a Cloud Storage bucket.
* Uploaded multiple objects.
* Listed and downloaded objects.
* Inspected object metadata.
* Configured bucket-level access controls.
* Enabled object versioning.
* Examined object generations.
* Cleaned up the lab resources.

# 🗁 Troubleshooting Common Cloud Storage Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Bucket creation fails | Bucket name is already in use | Choose a globally unique name |
| Access denied | Missing IAM permissions | Review bucket and project IAM policies |
| Upload fails | Insufficient permissions or network problems | Verify authentication and connectivity |
| Download fails | Missing object access permission | Check object access through IAM |
| Public URL does not work | Public access prevention or IAM restriction | Review the intended access configuration |
| Signed URL generation fails | Missing signing permissions or credentials | Review service account signing configuration |
| Objects are unexpectedly deleted | Lifecycle rule or manual deletion | Inspect lifecycle configuration and audit logs |
| Storage costs increase | Excessive retained objects or old generations | Review versioning, lifecycle, and retention policies |
| Object name appears as a folder | Prefix-based object naming | Inspect the complete object name |
| Bucket location is incorrect | Incorrect location selected during creation | Review location requirements before creating buckets |
| Versioning consumes too much storage | Old generations are retained | Configure appropriate lifecycle rules |
| Application upload fails | Runtime service account lacks object creation permission | Grant the required storage role |

# 🗁 Knowledge Check

1. What is Google Cloud Storage?
2. What is the difference between a bucket and an object?
3. How does object storage differ from block storage?
4. What is an object name?
5. What is the purpose of object metadata?
6. What are the main Cloud Storage location types?
7. How do you create a bucket using Google Cloud CLI?
8. How can you upload and download objects?
9. What is uniform bucket-level access?
10. What is public access prevention?
11. What is the difference between generation and metageneration?
12. What is Object Versioning?
13. How does lifecycle management work?
14. What is a signed URL?
15. Why should applications use dedicated service accounts?
16. How can Cloud Storage be integrated with a Node.js application?

# 🗁 Official Documentation

* [Cloud Storage Documentation](https://cloud.google.com/storage/docs)
* [Cloud Storage Overview](https://cloud.google.com/storage/docs/introduction)
* [Creating and Managing Buckets](https://cloud.google.com/storage/docs/creating-buckets)
* [Uploading Objects](https://cloud.google.com/storage/docs/uploading-objects)
* [Downloading Objects](https://cloud.google.com/storage/docs/downloading-objects)
* [Object Metadata](https://cloud.google.com/storage/docs/metadata)
* [Cloud Storage Locations](https://cloud.google.com/storage/docs/locations)
* [Storage Classes](https://cloud.google.com/storage/docs/storage-classes)
* [IAM for Cloud Storage](https://cloud.google.com/storage/docs/access-control/iam)
* [Uniform Bucket-Level Access](https://cloud.google.com/storage/docs/uniform-bucket-level-access)
* [Public Access Prevention](https://cloud.google.com/storage/docs/public-access-prevention)
* [Object Versioning](https://cloud.google.com/storage/docs/object-versioning)
* [Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)
* [Signed URLs](https://cloud.google.com/storage/docs/access-control/signed-urls)
* [Node.js Client Library](https://cloud.google.com/nodejs/docs/reference/storage/latest)

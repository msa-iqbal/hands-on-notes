# Azure Blob Storage

Azure Blob Storage is Microsoft's object storage service for storing large amounts of unstructured data in the cloud.

It is designed to store data that does not necessarily follow a fixed relational structure, such as images, videos, documents, backups, application logs, and binary files.

Blob Storage is commonly used for:

* Storing application uploads.
* Hosting images and videos.
* Delivering static website assets.
* Storing backups and archives.
* Data lakes and analytics workloads.
* Application log storage.
* Media processing workflows.
* Distributing files through content delivery networks.

# 🗁 What Is Blob Storage?

Blob stands for Binary Large Object.

Azure Blob Storage stores data as objects called blobs inside containers. Containers are organized within an Azure Storage Account.

The basic hierarchy is:

```mermaid
flowchart TD
    Account["Azure Storage Account"]
    Container1["Container: images"]
    Container2["Container: documents"]
    Container3["Container: backups"]
    Blob1["profile.png"]
    Blob2["product.jpg"]
    Blob3["report.pdf"]
    Blob4["database-backup.zip"]

    Account --> Container1
    Account --> Container2
    Account --> Container3

    Container1 --> Blob1
    Container1 --> Blob2
    Container2 --> Blob3
    Container3 --> Blob4
```

Each blob has a name, content, properties, metadata, and other associated information.

# 🗁 Blob Storage Components

**Storage Account**

The storage account provides the namespace and configuration boundary for Blob Storage.

**Container**

A container groups related blobs. It provides a logical organization and an authorization boundary for container-level access.

**Blob**

A blob is an individual object stored inside a container.

**Blob URL**

Each blob can be accessed through a URL when the requesting identity has the necessary permissions.

Example:

```text
https://mystorageaccount.blob.core.windows.net/images/profile.png
```

# 🗁 Blob Types

Azure Blob Storage supports three primary blob types.

| Blob type | Description | Common use |
|---|---|---|
| Block Blob | Stores data as blocks | Images, videos, documents |
| Append Blob | Optimized for append operations | Logs and event records |
| Page Blob | Supports random read/write access | Virtual machine disks |

# 🗁 Block Blobs

Block blobs are designed for storing large amounts of unstructured data.

A block blob consists of blocks that can be uploaded independently and committed to form the final object.

Common use cases:

* Images.
* Videos.
* PDF documents.
* Application uploads.
* Backup files.
* Static website assets.

```mermaid
flowchart TD
    Application["Application"]
    Upload["Upload Data"]
    Blocks["Block Blob"]
    Block1["Block 1"]
    Block2["Block 2"]
    Block3["Block 3"]
    Commit["Commit Block List"]
    Object["Complete Blob"]

    Application --> Upload
    Upload --> Blocks
    Blocks --> Block1
    Blocks --> Block2
    Blocks --> Block3
    Block1 --> Commit
    Block2 --> Commit
    Block3 --> Commit
    Commit --> Object
```

Block blobs are the usual choice for application file storage.

# 🗁 Append Blobs

Append blobs are optimized for append operations.

New data is added to the end of an existing append blob.

Common use cases:

* Application logs.
* Audit records.
* Event streams.
* Sequential data collection.

Append blobs are not intended for arbitrary updates to existing content.

# 🗁 Page Blobs

Page blobs store data in fixed-size pages and support random read and write operations.

They are commonly used for Azure virtual machine disks and workloads requiring random access to storage blocks.

Page blobs use 512-byte aligned pages.

# 🗁 Creating a Blob Container

Azure CLI can create and manage containers.

Authenticate:

```bash
az login
```

Set variables for the storage account:

```bash
RESOURCE_GROUP="rg-storage-lab"
STORAGE_ACCOUNT="mystorageaccount12345"
```

Create a container:

```bash
az storage container create \
  --name images \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

The authenticated identity must have sufficient data-plane permissions, such as an appropriate Blob Storage data role.

List containers:

```bash
az storage container list \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

Inspect a container:

```bash
az storage container show \
  --name images \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

# 🗁 Uploading Blobs

Upload a local file:

```bash
az storage blob upload \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --file ./profile.png \
  --auth-mode login
```

The `--file` option specifies the local file, while `--name` specifies the blob name.

Upload another file:

```bash
az storage blob upload \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name product.jpg \
  --file ./product.jpg \
  --auth-mode login
```

# 🗁 Downloading Blobs

Download a blob to the local filesystem:

```bash
az storage blob download \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --file ./downloaded-profile.png \
  --auth-mode login
```

The destination path is specified using the `--file` option.

# 🗁 Listing Blobs

List all blobs in a container:

```bash
az storage blob list \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --auth-mode login \
  --output table
```

Retrieve detailed blob properties:

```bash
az storage blob show \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --auth-mode login \
  --output json
```

# 🗁 Deleting Blobs

Delete a specific blob:

```bash
az storage blob delete \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --auth-mode login
```

Delete a container:

```bash
az storage container delete \
  --account-name "$STORAGE_ACCOUNT" \
  --name images \
  --auth-mode login
```

Deleting a container also removes the blobs it contains, subject to applicable protection and recovery configurations.

# 🗁 Blob Metadata

Blob metadata consists of user-defined key-value pairs stored with a blob.

Metadata can describe application-specific information such as:

* Document category.
* Uploaded user.
* Business department.
* Processing status.
* Application version.

Example metadata:

```text
category = product-image
uploadedBy = admin
status = approved
```

Set blob metadata:

```bash
az storage blob metadata update \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --metadata category=profile-image status=approved \
  --auth-mode login
```

Retrieve metadata:

```bash
az storage blob metadata show \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --auth-mode login
```

Metadata is useful for lightweight descriptive information. It should not replace a dedicated application database for complex relationships or querying requirements.

# 🗁 Blob Properties

Blob properties describe system-managed characteristics of a blob.

Examples include:

* Content type.
* Content length.
* Last modified time.
* ETag.
* Blob type.
* Access tier.
* Content encoding.
* Content language.

Inspect blob properties:

```bash
az storage blob show \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --auth-mode login \
  --query properties
```

# 🗁 Blob Index Tags

Blob index tags provide searchable key-value attributes for blobs.

Unlike ordinary metadata, blob index tags can be used in supported queries to find blobs based on tag values.

Example tags:

```text
department = marketing
documentType = invoice
status = processed
```

Example query:

```bash
az storage blob query \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name documents \
  --name invoice.pdf \
  --auth-mode login \
  --query-expression "SELECT * FROM BlobStorage WHERE status = 'processed'"
```

Blob index tags and their querying capabilities have service and feature limitations. They are not a substitute for a full database indexing system.

# 🗁 Blob Access Tiers

Azure Blob Storage supports access tiers that balance storage cost and data retrieval requirements.

| Tier | Access pattern | Typical workload |
|---|---|---|
| Hot | Frequent access | Active application files |
| Cool | Infrequent access | Older documents and backups |
| Cold | Rare access | Long-term retained data |
| Archive | Offline access | Long-term archival |

The Hot, Cool, and Cold tiers support online access. Archive blobs must be rehydrated before their contents can be read.

Change a blob's tier:

```bash
az storage blob set-tier \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --tier Cool \
  --auth-mode login
```

The selected tier should reflect the application's access patterns and retention requirements.

# 🗁 Blob Lifecycle Management

Lifecycle management automates blob tier transitions and deletion.

For example:

```mermaid
flowchart TD
    Upload["New Blob Uploaded"]
    Hot["Hot Tier"]
    Cool["Cool Tier"]
    Cold["Cold Tier"]
    Archive["Archive Tier"]
    Delete["Delete Blob"]

    Upload --> Hot
    Hot -->|"After 30 days"| Cool
    Cool -->|"After 90 days"| Cold
    Cold -->|"After 180 days"| Archive
    Archive -->|"After retention period"| Delete
```

A lifecycle policy can use conditions such as:

* Days since creation.
* Days since last modification.
* Days since last access, where supported and configured.
* Blob prefix.
* Blob index tag conditions.

Lifecycle policies help reduce storage costs and automate data retention.

# 🗁 Shared Access Signatures

A Shared Access Signature (SAS) provides delegated access to storage resources.

It allows an application to grant limited access without exposing the storage account access key.

A SAS can define:

* Allowed operations.
* Start time.
* Expiration time.
* Resource scope.
* Allowed protocols.
* Optional IP address restrictions.

Common permissions include:

| Permission | Meaning |
|---|---|
| Read | Read blob content |
| Write | Modify blob content |
| Create | Create a blob |
| Delete | Delete a blob |
| List | List resources |
| Add | Append data to supported blob types |

Generate a read-only SAS for a blob:

```bash
az storage blob generate-sas \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name images \
  --name profile.png \
  --permissions r \
  --expiry 2026-12-01T18:00Z \
  --auth-mode login \
  --as-user \
  --output tsv
```

The user delegation SAS approach requires the appropriate Microsoft Entra permissions.

SAS tokens should be protected like credentials because anyone possessing a valid token can use its delegated permissions until it expires or is otherwise invalidated.

# 🗁 Container Access Levels

Blob containers can have different public access configurations.

| Access level | Description |
|---|---|
| Private | Anonymous access is disabled |
| Blob | Anonymous users can read individual blobs |
| Container | Anonymous users can list and read container blobs |

Public access also depends on the storage account's anonymous-access configuration.

For private application data, use private containers and authenticated access.

# 🗁 Static Website Hosting

Azure Blob Storage can host static websites.

A static website commonly consists of:

* HTML files.
* CSS stylesheets.
* JavaScript bundles.
* Images.
* Fonts.
* Other static assets.

Example project:

```text
website/
├── index.html
├── 404.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── images/
    └── logo.png
```

Enable static website hosting:

```bash
az storage blob service-properties update \
  --account-name "$STORAGE_ACCOUNT" \
  --static-website \
  --index-document index.html \
  --404-document 404.html \
  --auth-mode login
```

Upload website files to the `$web` container:

```bash
az storage blob upload-batch \
  --account-name "$STORAGE_ACCOUNT" \
  --destination '$web' \
  --source ./website \
  --auth-mode login
```

Retrieve the static website endpoint:

```bash
az storage account show \
  --name "$STORAGE_ACCOUNT" \
  --resource-group "$RESOURCE_GROUP" \
  --query primaryEndpoints.web \
  --output tsv
```

Static website hosting is suitable for frontend applications and static content. Dynamic backend processing requires a separate compute service.

# 🗁 Application Integration

Web applications commonly use Blob Storage for user-uploaded files.

A typical architecture is:

```mermaid
flowchart TD
    User["Application User"]
    Frontend["Web Frontend"]
    Backend["Backend API"]
    Identity["Managed Identity"]
    Storage["Azure Blob Storage"]
    Database["Application Database"]

    User --> Frontend
    Frontend --> Backend
    Backend --> Identity
    Identity --> Storage
    Backend --> Database
```

A typical upload workflow:

1. A user selects a file.
2. The frontend sends an upload request to the backend.
3. The backend authenticates the user.
4. The backend validates the file and authorization.
5. The backend uploads the file or issues a short-lived SAS.
6. The application stores the blob reference and related metadata in its database.
7. The application retrieves the file when authorized.

For large uploads, a short-lived, narrowly scoped SAS can allow clients to upload directly to Blob Storage without routing the entire file through the backend.

# 🗁 Security Best Practices

* Prefer Microsoft Entra ID authentication.
* Use managed identities for Azure-hosted applications.
* Avoid embedding account keys in application code.
* Keep containers private unless public access is explicitly required.
* Use short-lived, least-privilege SAS tokens.
* Enforce HTTPS.
* Configure storage firewall rules and private endpoints when appropriate.
* Validate uploaded files before processing.
* Apply file size and content-type restrictions.
* Scan untrusted uploads for malware.
* Use lifecycle policies for data retention.
* Enable appropriate recovery protections.
* Monitor storage access and authorization failures.

# 🗁 Data Protection and Recovery

Blob Storage supports several data protection features.

**Soft delete**

Soft delete allows deleted blobs or containers to remain recoverable for a configured retention period.

**Blob versioning**

Versioning maintains previous versions of a blob when it is modified or overwritten.

**Point-in-time restore**

For supported configurations, point-in-time restore can restore block blobs to an earlier state within the configured retention window.

**Change feed**

The change feed records changes to blobs and can help applications process storage events and maintain an audit trail.

These features have service, account, and workload limitations. Configure them according to the required recovery objectives.

# 🗁 Monitoring Blob Storage

Azure Monitor provides metrics for Blob Storage.

Useful metrics include:

* Transactions.
* Availability.
* Ingress.
* Egress.
* Success server latency.
* Success end-to-end latency.
* Blob capacity.
* Blob count, where available.

Monitoring helps identify:

* Unexpected upload or download activity.
* Excessive request volume.
* Increased latency.
* Authorization failures.
* Storage capacity growth.
* Application integration problems.

Diagnostic settings can route supported resource logs to Log Analytics, Event Hubs, or another supported destination.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Blob upload fails | Missing permissions or network restrictions | Check RBAC and firewall rules |
| Blob download returns 404 | Incorrect container or blob name | Verify the resource path |
| HTTP 403 error | Invalid SAS or insufficient permissions | Check token scope and expiration |
| Anonymous access fails | Account or container blocks public access | Inspect public access settings |
| Slow uploads | Network latency or transfer configuration | Review upload method and network |
| Unexpected costs | Frequent retrieval or unsuitable access tier | Review tier and transaction metrics |
| Archive blob cannot be read | Blob has not been rehydrated | Check rehydration status |
| Application cannot connect | DNS or private endpoint configuration | Inspect network and DNS resolution |

# 🗁 Practical Lab

**Objective:** Create a blob container, upload and download files, inspect metadata, and configure basic storage security.

**Step 1: Set environment variables**

Use the Storage Account created in the previous lesson or create a new one.

```bash
RESOURCE_GROUP="rg-storage-lab"
STORAGE_ACCOUNT="mystorageaccount12345"
CONTAINER="practice"
```

**Step 2: Create a container**

```bash
az storage container create \
  --name "$CONTAINER" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 3: Create a sample file**

```bash
echo "Azure Blob Storage Practice" > sample.txt
```

**Step 4: Upload the file**

```bash
az storage blob upload \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --name sample.txt \
  --file ./sample.txt \
  --auth-mode login
```

**Step 5: List uploaded blobs**

```bash
az storage blob list \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --auth-mode login \
  --output table
```

**Step 6: Download the file**

```bash
az storage blob download \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --name sample.txt \
  --file ./downloaded-sample.txt \
  --auth-mode login
```

**Step 7: Add metadata**

```bash
az storage blob metadata update \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --name sample.txt \
  --metadata category=practice status=active \
  --auth-mode login
```

**Step 8: Inspect blob properties**

```bash
az storage blob show \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --name sample.txt \
  --auth-mode login \
  --output json
```

**Step 9: Delete the sample blob**

```bash
az storage blob delete \
  --account-name "$STORAGE_ACCOUNT" \
  --container-name "$CONTAINER" \
  --name sample.txt \
  --auth-mode login
```

**Step 10: Clean up the container**

```bash
az storage container delete \
  --account-name "$STORAGE_ACCOUNT" \
  --name "$CONTAINER" \
  --auth-mode login
```

# 🗁 Knowledge Check

1. What is Azure Blob Storage?
2. What is the relationship between a storage account, container, and blob?
3. What is the difference between block blobs, append blobs, and page blobs?
4. When should Append Blobs be used?
5. What is blob metadata?
6. How are blob index tags different from metadata?
7. What are the four Blob Storage access tiers?
8. Why is a SAS token useful?
9. How does Azure static website hosting work?
10. How can blob versioning and soft delete help recover data?
11. Why should applications validate uploaded files?
12. When is direct client-to-Blob upload preferable to uploading through a backend API?

# 🗁 Official Documentation

* [Introduction to Azure Blob Storage](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction)
* [Create and Manage Blob Containers](https://learn.microsoft.com/azure/storage/blobs/blob-containers-cli)
* [Upload, Download, and List Blobs](https://learn.microsoft.com/azure/storage/blobs/storage-quickstart-blobs-cli)
* [Blob Access Tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
* [Blob Lifecycle Management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
* [Shared Access Signatures](https://learn.microsoft.com/azure/storage/common/storage-sas-overview)
* [Static Website Hosting](https://learn.microsoft.com/azure/storage/blobs/storage-blob-static-website)
* [Blob Versioning](https://learn.microsoft.com/azure/storage/blobs/versioning-overview)
* [Soft Delete for Blobs](https://learn.microsoft.com/azure/storage/blobs/soft-delete-blob-overview)
* [Monitor Blob Storage](https://learn.microsoft.com/azure/storage/blobs/monitor-blob-storage)

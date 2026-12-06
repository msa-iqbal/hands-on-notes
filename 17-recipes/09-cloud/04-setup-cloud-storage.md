# Set Up Google Cloud Storage

Google Cloud Storage is an object storage service for storing and retrieving data in Google Cloud. It is suitable for application uploads, static assets, backups, archives, logs, and large files.

Unlike a traditional filesystem, Cloud Storage organizes data into **buckets** containing **objects**. Each object consists of the stored data and associated metadata and is identified by an object name.

This guide demonstrates how to configure Cloud Storage using Google Cloud CLI and integrate it with an application.

You will learn how to:

* Create and configure a Google Cloud project.
* Enable the Cloud Storage API.
* Create and manage storage buckets.
* Upload, download, and organize objects.
* Configure IAM permissions.
* Integrate Cloud Storage with a Node.js application.
* Generate signed URLs.
* Configure versioning, lifecycle rules, and retention.
* Configure CORS for browser-based uploads.
* Monitor and secure storage resources.

# 🗁 Cloud Storage Architecture

```mermaid
flowchart TD
    A[Application or User] --> B[Google Cloud Storage API]
    B --> C[Storage Bucket]
    C --> D[Object: Image]
    C --> E[Object: Document]
    C --> F[Object: Backup]
    G[Cloud IAM] --> C
    H[Lifecycle Management] --> C
    I[Cloud Monitoring] --> C
    J[Secret Manager] --> A
```

# 🗁 Prerequisites

Prepare the following:

* A Google Cloud account.
* A Google Cloud project with billing enabled.
* Google Cloud CLI installed.
* Appropriate permissions to create buckets and manage IAM.
* Basic knowledge of cloud storage and object-based storage.
* Node.js and npm if you want to integrate storage with a Node.js application.

Verify Google Cloud CLI:

```bash
gcloud version
```

Authenticate:

```bash
gcloud auth login
```

List available projects:

```bash
gcloud projects list
```

Set the active project:

```bash
gcloud config set project my-node-app-project
```

Replace `my-node-app-project` with your actual project ID.

# 🗁 Enable the Cloud Storage API

Enable the Cloud Storage API:

```bash
gcloud services enable storage.googleapis.com
```

Verify that the API is enabled:

```bash
gcloud services list --enabled
```

The Cloud Storage API allows applications and services to manage buckets and objects programmatically.

# 🗁 Understand Buckets and Objects

A bucket is a top-level container for objects. Every bucket belongs to a Google Cloud project and has a globally unique name.

Example bucket structure:

```text
my-application-storage/
├── uploads/
│   ├── profile-images/
│   │   ├── user-001.jpg
│   │   └── user-002.jpg
│   └── documents/
│       ├── invoice-001.pdf
│       └── report-001.pdf
├── backups/
│   ├── database/
│   └── application/
└── public-assets/
    ├── logo.svg
    └── banner.png
```

Cloud Storage uses object names rather than actual directories. The `/` character in an object name creates a folder-like naming convention.

For example:

```text
uploads/profile-images/user-001.jpg
```

This is one object name, not a traditional filesystem path.

# 🗁 Create a Storage Bucket

Choose a globally unique bucket name:

```bash
BUCKET_NAME=my-node-app-storage-2026
```

Create a bucket:

```bash
gcloud storage buckets create gs://$BUCKET_NAME \
  --location=asia-south1 \
  --uniform-bucket-level-access
```

The options mean:

* `gs://` identifies a Cloud Storage resource.
* `--location` specifies the bucket location.
* `--uniform-bucket-level-access` enables bucket-level IAM access instead of object-level ACL management.

Choose a location based on latency, data residency, availability, and cost requirements.

Common location types include:

* Region: stores data in one selected region.
* Dual-region: stores data across two selected regions.
* Multi-region: stores data across a broader geographic area.

List buckets:

```bash
gcloud storage buckets list
```

Describe a bucket:

```bash
gcloud storage buckets describe gs://$BUCKET_NAME
```

# 🗁 Configure Bucket Access

Cloud Storage supports IAM-based access control.

With uniform bucket-level access enabled, permissions are managed through IAM policies rather than object ACLs.

Common storage roles include:

| Role | Purpose |
|---|---|
| `roles/storage.objectViewer` | View and download objects |
| `roles/storage.objectCreator` | Create objects |
| `roles/storage.objectUser` | Read, create, update, and delete objects |
| `roles/storage.objectAdmin` | Manage objects and their metadata |
| `roles/storage.admin` | Manage buckets and objects |

Grant a user permission to view objects:

```bash
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

Grant a service account permission to create objects:

```bash
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --member="serviceAccount:APP_SERVICE_ACCOUNT" \
  --role="roles/storage.objectCreator"
```

Replace the example email addresses and service account with actual identities.

Inspect the bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy gs://$BUCKET_NAME
```

Apply the principle of least privilege. Avoid granting project-wide or bucket-wide administrative permissions when a narrower role is sufficient.

# 🗁 Upload Files

Create a sample directory:

```bash
mkdir -p storage-files
```

Create a sample file:

```bash
echo "Hello from Google Cloud Storage" > storage-files/example.txt
```

Upload a file:

```bash
gcloud storage cp storage-files/example.txt \
  gs://$BUCKET_NAME/
```

Upload a file to a specific object name:

```bash
gcloud storage cp storage-files/example.txt \
  gs://$BUCKET_NAME/uploads/example.txt
```

Upload an entire directory:

```bash
gcloud storage cp --recursive storage-files \
  gs://$BUCKET_NAME/uploads/
```

Synchronize a local directory with a bucket:

```bash
gcloud storage rsync --recursive storage-files \
  gs://$BUCKET_NAME/uploads/
```

Use `rsync` carefully. Understand its deletion and synchronization options before applying it to production data.

# 🗁 List and Inspect Objects

List objects in a bucket:

```bash
gcloud storage ls gs://$BUCKET_NAME
```

List objects recursively:

```bash
gcloud storage ls --recursive gs://$BUCKET_NAME
```

Inspect an object:

```bash
gcloud storage objects describe \
  gs://$BUCKET_NAME/uploads/example.txt
```

The object metadata can include:

* Object name.
* Content type.
* Size.
* Creation time.
* Generation number.
* Storage class.
* Checksums.

# 🗁 Download Files

Download an object:

```bash
gcloud storage cp \
  gs://$BUCKET_NAME/uploads/example.txt \
  ./example.txt
```

Download an entire directory:

```bash
gcloud storage cp --recursive \
  gs://$BUCKET_NAME/uploads/ \
  ./downloads/
```

Download a bucket's contents:

```bash
gcloud storage cp --recursive \
  gs://$BUCKET_NAME \
  ./bucket-backup/
```

Ensure the identity performing the download has the required object permissions.

# 🗁 Delete Objects

Delete an object:

```bash
gcloud storage rm \
  gs://$BUCKET_NAME/uploads/example.txt
```

Delete a directory-like object prefix:

```bash
gcloud storage rm --recursive \
  gs://$BUCKET_NAME/uploads/old-files/
```

Delete all objects in a bucket:

```bash
gcloud storage rm --recursive \
  gs://$BUCKET_NAME/**
```

Deleting objects is destructive. Verify the target bucket and object names before running recursive deletion commands.

# 🗁 Organize Objects Using Prefixes

Use meaningful object prefixes to organize application data.

Example:

```text
uploads/users/1001/profile.jpg
uploads/users/1002/profile.jpg
uploads/products/2001/image.png
documents/invoices/2026/invoice-001.pdf
backups/postgresql/2026-12-01.sql
```

A well-designed naming convention makes it easier to:

* Organize application uploads.
* Apply lifecycle policies to selected data.
* Separate user and application data.
* Identify backups and archived objects.
* Manage access through separate buckets or IAM conditions where appropriate.

For applications with different security requirements, separate buckets can provide clearer access boundaries.

# 🗁 Configure Storage Classes

Cloud Storage provides storage classes for different access patterns.

| Storage class | Typical use |
|---|---|
| Standard | Frequently accessed data |
| Nearline | Data accessed approximately monthly |
| Coldline | Data accessed approximately quarterly |
| Archive | Data accessed very rarely |

Storage class selection affects storage pricing, retrieval charges, and minimum storage duration requirements.

Set a bucket's default storage class:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --default-storage-class=STANDARD
```

Change an existing object's storage class:

```bash
gcloud storage objects update \
  gs://$BUCKET_NAME/archives/old-backup.zip \
  --storage-class=ARCHIVE
```

Choose storage classes based on actual access patterns rather than storage price alone.

# 🗁 Enable Object Versioning

Object versioning preserves replaced or deleted objects as noncurrent versions, allowing recovery from certain accidental changes.

Enable versioning:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --versioning
```

Check bucket configuration:

```bash
gcloud storage buckets describe gs://$BUCKET_NAME
```

List object versions:

```bash
gcloud storage ls --all-versions \
  gs://$BUCKET_NAME/uploads/example.txt
```

Versioning can increase storage costs because previous object generations remain stored.

To disable versioning:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --no-versioning
```

Disabling versioning does not automatically remove previously retained noncurrent versions.

# 🗁 Configure Lifecycle Management

Lifecycle management automatically performs actions on objects when specified conditions are met.

Common use cases include:

* Moving old objects to lower-cost storage classes.
* Deleting temporary files.
* Removing old noncurrent object versions.
* Managing backup retention.

Create a lifecycle configuration file named `lifecycle.json`:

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
        "type": "Delete"
      },
      "condition": {
        "age": 365
      }
    }
  ]
}
```

Apply the configuration:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --lifecycle-file=lifecycle.json
```

The example rules move eligible objects to Nearline after 30 days and delete eligible objects after 365 days.

Lifecycle rules are evaluated asynchronously. The transition and deletion may not occur immediately when an object meets a condition.

Review storage-class minimum duration requirements before configuring transitions.

# 🗁 Configure Retention Policies

Retention policies help prevent objects from being deleted or replaced before a required retention period expires.

Set a bucket retention period:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --retention-period=30d
```

Inspect the retention configuration:

```bash
gcloud storage buckets describe gs://$BUCKET_NAME
```

Locking a retention policy makes it permanent and can have significant compliance and operational consequences.

Do not lock a retention policy until its duration and legal requirements have been reviewed and approved.

# 🗁 Configure Encryption

Cloud Storage encrypts stored data by default using Google-managed encryption keys.

For additional control, you can use customer-managed encryption keys through Cloud Key Management Service (Cloud KMS).

Typical encryption choices include:

* Google-managed encryption keys.
* Customer-managed encryption keys (CMEK).
* Customer-supplied encryption keys (CSEK).

For CMEK, create or select a Cloud KMS key and grant the Cloud Storage service agent permission to use it.

Enable the Cloud KMS API:

```bash
gcloud services enable cloudkms.googleapis.com
```

Create a key ring:

```bash
gcloud kms keyrings create storage-keyring \
  --location=asia-south1
```

Create an encryption key:

```bash
gcloud kms keys create storage-key \
  --keyring=storage-keyring \
  --location=asia-south1 \
  --purpose=encryption
```

The Cloud Storage bucket and encryption key must use compatible locations.

Before configuring CMEK, identify the Cloud Storage service agent for the project:

```bash
gcloud storage service-agent --project=my-node-app-project
```

Grant that service agent permission to encrypt and decrypt with the key:

```bash
gcloud kms keys add-iam-policy-binding storage-key \
  --keyring=storage-keyring \
  --location=asia-south1 \
  --member="serviceAccount:STORAGE_SERVICE_AGENT" \
  --role="roles/cloudkms.cryptoKeyEncrypterDecrypter"
```

Replace `STORAGE_SERVICE_AGENT` with the service agent email returned by the previous command.

Create a bucket using the encryption key:

```bash
gcloud storage buckets create gs://my-encrypted-storage-bucket \
  --location=asia-south1 \
  --uniform-bucket-level-access \
  --default-encryption-key=projects/my-node-app-project/locations/asia-south1/keyRings/storage-keyring/cryptoKeys/storage-key
```

CMEK introduces key-management responsibilities. Disabling or destroying a key can make encrypted data inaccessible.

# 🗁 Configure CORS for Browser Applications

Cross-Origin Resource Sharing (CORS) controls whether browsers can access resources from a different origin.

For browser-based applications that interact directly with Cloud Storage, configure the required origins and methods.

Create `cors.json`:

```json
[
  {
    "origin": [
      "https://example.com",
      "http://localhost:3000"
    ],
    "method": [
      "GET",
      "HEAD",
      "PUT"
    ],
    "responseHeader": [
      "Content-Type",
      "Authorization"
    ],
    "maxAgeSeconds": 3600
  }
]
```

Apply the configuration:

```bash
gcloud storage buckets update gs://$BUCKET_NAME \
  --cors-file=cors.json
```

Inspect the bucket configuration:

```bash
gcloud storage buckets describe gs://$BUCKET_NAME
```

Use only the origins and methods required by the application. CORS is a browser access policy, not an authentication or authorization mechanism.

# 🗁 Generate Signed URLs

Signed URLs provide time-limited access to a specific Cloud Storage object.

They are useful when:

* A user needs to download a private file.
* A browser needs to upload a file directly to Cloud Storage.
* An application must provide temporary access without making a bucket public.

Generate a signed download URL:

```bash
gcloud storage sign-url \
  gs://$BUCKET_NAME/uploads/example.txt \
  --duration=15m \
  --impersonate-service-account=APP_SERVICE_ACCOUNT
```

Replace `APP_SERVICE_ACCOUNT` with the service account used for signing.

The identity performing impersonation must have the required service account impersonation permissions, and the signing identity must have the relevant object access permissions.

Signed URLs are bearer credentials: anyone who obtains a valid URL can use it within its permitted scope and expiration period.

Never expose signed URLs in public logs or store them permanently.

# 🗁 Integrate Cloud Storage with Node.js

The official Google Cloud Storage Node.js client library provides programmatic access to buckets and objects.

Install the package:

```bash
npm install @google-cloud/storage
```

Create a storage utility file:

```text
src/
└── services/
    └── storage.js
```

Implement the storage service:

```javascript
const { Storage } = require("@google-cloud/storage");

const storage = new Storage();

const bucketName = process.env.GCS_BUCKET_NAME;

if (!bucketName) {
  throw new Error("GCS_BUCKET_NAME is required");
}

const bucket = storage.bucket(bucketName);

async function uploadFile(localPath, destination) {
  await bucket.upload(localPath, {
    destination,
    resumable: true,
  });

  return {
    bucket: bucketName,
    object: destination,
  };
}

async function downloadFile(objectName, destinationPath) {
  await bucket.file(objectName).download({
    destination: destinationPath,
  });
}

async function deleteFile(objectName) {
  await bucket.file(objectName).delete();
}

async function getFileMetadata(objectName) {
  const [metadata] = await bucket.file(objectName).getMetadata();

  return metadata;
}

async function createSignedDownloadUrl(objectName) {
  const [url] = await bucket.file(objectName).getSignedUrl({
    version: "v4",
    action: "read",
    expires: Date.now() + 15 * 60 * 1000,
  });

  return url;
}

module.exports = {
  uploadFile,
  downloadFile,
  deleteFile,
  getFileMetadata,
  createSignedDownloadUrl,
};
```

Configure the bucket name:

```env
GCS_BUCKET_NAME=my-node-app-storage-2026
```

Use Application Default Credentials (ADC) for authentication.

For local development:

```bash
gcloud auth application-default login
```

For production on Cloud Run, assign a dedicated service account to the Cloud Run service and grant it the required bucket permissions.

Do not embed service account JSON keys in source code or container images.

# 🗁 Create an Upload API Endpoint

The following example uses Express and Multer to receive a file and upload it to Cloud Storage.

Install Multer:

```bash
npm install multer
```

Create an upload route:

```javascript
const express = require("express");
const multer = require("multer");
const { Storage } = require("@google-cloud/storage");
const { randomUUID } = require("crypto");

const router = express.Router();

const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024,
  },
});

const storage = new Storage();

const bucket = storage.bucket(process.env.GCS_BUCKET_NAME);

router.post("/upload", upload.single("file"), async (req, res) => {
  try {
    if (!req.file) {
      return res.status(400).json({
        message: "File is required",
      });
    }

    const objectName = `uploads/${randomUUID()}`;

    const file = bucket.file(objectName);

    await file.save(req.file.buffer, {
      resumable: false,
      metadata: {
        contentType: req.file.mimetype,
      },
    });

    return res.status(201).json({
      message: "File uploaded successfully",
      objectName,
    });
  } catch (error) {
    console.error("Cloud Storage upload failed:", error);

    return res.status(500).json({
      message: "Unable to upload file",
    });
  }
});

module.exports = router;
```

Register the route in the application:

```javascript
const uploadRouter = require("./routes/upload");

app.use("/api/files", uploadRouter);
```

The upload endpoint should also implement:

* User authentication.
* Authorization checks.
* File type validation.
* File size limits.
* Safe object naming.
* Rate limiting.
* Malware scanning where required.
* Appropriate error handling.

Do not trust the client-provided filename or MIME type as proof that a file is safe.

For large files, consider direct browser-to-Cloud-Storage uploads using short-lived signed URLs rather than buffering the entire file in application memory.

# 🗁 Configure Cloud Run Access to Storage

When a Node.js application runs on Cloud Run, it should authenticate using its assigned service account.

Create a service account if needed:

```bash
gcloud iam service-accounts create storage-app \
  --display-name="Cloud Run Storage Application"
```

Grant object creation permission on the application bucket:

```bash
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --member="serviceAccount:storage-app@my-node-app-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectCreator"
```

If the application must also read objects, grant an appropriate read permission:

```bash
gcloud storage buckets add-iam-policy-binding gs://$BUCKET_NAME \
  --member="serviceAccount:storage-app@my-node-app-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

Assign the service account to Cloud Run:

```bash
gcloud run services update gcp-node-app \
  --region asia-south1 \
  --service-account=storage-app@my-node-app-project.iam.gserviceaccount.com
```

The application can now use the Google Cloud client library without managing a service account key file.

Grant only the operations required by the application. For example, `roles/storage.objectCreator` does not provide permission to read or delete objects.

# 🗁 Configure Public Access Carefully

Public access allows anonymous users to retrieve objects.

For most application uploads, private buckets with authenticated access or signed URLs are preferable.

If public access is explicitly required, first review the bucket's public access prevention configuration and organizational policies.

Public access prevention can be enforced at the organization, project, folder, or bucket level.

Do not disable public access prevention merely to make a deployment work. Use the intended access model and obtain the necessary approval before exposing data publicly.

# 🗁 Monitor Storage Usage

Use the Google Cloud Console to monitor bucket usage and storage costs.

Useful areas include:

* Cloud Storage bucket details.
* Cloud Monitoring metrics.
* Cloud Audit Logs.
* Billing reports.
* Storage Insights where available.

Useful operational metrics and indicators include:

* Total stored bytes.
* Object count.
* Request volume.
* Data retrieval activity.
* Storage-class distribution.
* Error rates.
* Unexpected access patterns.

Use audit logs to investigate access and administrative changes.

Review storage growth regularly, especially for application uploads, backups, and temporary files.

# 🗁 Backup and Recovery Strategy

Cloud Storage provides durability features, but a complete recovery strategy should also account for accidental deletion, application errors, compromised credentials, and regional requirements.

Consider the following controls:

* Enable object versioning when recovery from overwrites is required.
* Use retention policies for data that must be retained.
* Configure lifecycle policies for old versions.
* Use appropriate regional or dual-region storage.
* Maintain independent backups for critical application data.
* Restrict deletion permissions.
* Test recovery procedures regularly.

Object versioning is not a complete backup strategy. If an attacker or authorized user can delete all object generations, versioning alone may not protect the data.

# 🗁 Common Problems and Troubleshooting

**Bucket creation fails**

Check:

* Bucket name uniqueness.
* Project billing status.
* Storage API availability.
* IAM permissions.
* Organization policies.
* Requested location availability.

**Access denied when uploading**

Verify the active identity:

```bash
gcloud auth list
```

For Cloud Run, verify the configured service account:

```bash
gcloud run services describe gcp-node-app \
  --region asia-south1 \
  --format="value(spec.template.spec.serviceAccountName)"
```

Inspect the bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy gs://$BUCKET_NAME
```

Ensure the identity has the required object permissions.

**Application cannot find the bucket**

Verify the environment variable:

```bash
echo "$GCS_BUCKET_NAME"
```

Check that the bucket name is correct and that the application is using the intended Google Cloud project.

**Application Default Credentials fail**

For local development, authenticate:

```bash
gcloud auth application-default login
```

For Cloud Run, use the service's assigned service account and verify its IAM permissions.

**CORS errors occur in the browser**

Check:

* The browser request origin.
* Allowed HTTP methods.
* Required request headers.
* Bucket CORS configuration.
* Whether the browser is requesting the correct object URL.

Remember that CORS does not grant permission to access private objects.

**Signed URL generation fails**

Check:

* Service account permissions.
* Service account impersonation permissions.
* Signing configuration.
* Object existence.
* URL expiration settings.

**Unexpected storage costs**

Review:

* Old object versions.
* Storage class selection.
* Retrieval operations.
* Incomplete multipart uploads where applicable.
* Unnecessary backups.
* Lifecycle policies.
* Object retention requirements.

# 🗁 Production Best Practices

* Use separate buckets for different application environments when appropriate.
* Enable uniform bucket-level access.
* Enforce public access prevention unless public access is explicitly required.
* Use dedicated service accounts.
* Apply least-privilege IAM permissions.
* Keep sensitive objects private.
* Use signed URLs for temporary access.
* Validate uploaded files on the server.
* Generate unpredictable object names.
* Configure lifecycle management for temporary and historical data.
* Enable versioning where recovery requirements justify its cost.
* Use retention policies for compliance-sensitive data.
* Consider CMEK when encryption key control is required.
* Configure CORS with specific trusted origins.
* Monitor storage usage and billing.
* Test backup and recovery procedures.
* Avoid placing service account keys in application repositories.
* Review bucket location and data residency requirements.

# 🗁 Clean Up Resources

Delete test objects:

```bash
gcloud storage rm --recursive gs://$BUCKET_NAME/**
```

Delete the bucket:

```bash
gcloud storage buckets delete gs://$BUCKET_NAME
```

If a bucket contains retained object versions or has retention restrictions, resolve those conditions before deletion.

Verify that no production application, backup process, or other service depends on the bucket before removing it.

# 🗁 Setup Checklist

* [ ] Google Cloud project selected.
* [ ] Billing configured.
* [ ] Cloud Storage API enabled.
* [ ] Bucket created in the appropriate location.
* [ ] Uniform bucket-level access enabled.
* [ ] Public access prevention reviewed.
* [ ] IAM permissions configured.
* [ ] Upload and download operations tested.
* [ ] Object naming convention established.
* [ ] Storage class selected.
* [ ] Versioning and lifecycle policies reviewed.
* [ ] Retention requirements configured.
* [ ] Encryption requirements reviewed.
* [ ] CORS configured where required.
* [ ] Node.js integration implemented.
* [ ] Cloud Run service account configured.
* [ ] File validation and upload limits implemented.
* [ ] Monitoring and billing reviewed.
* [ ] Backup and recovery procedures tested.

# 🗁 Official Documentation

* Google Cloud Storage: <https://cloud.google.com/storage/docs>
* Cloud Storage buckets: <https://cloud.google.com/storage/docs/buckets>
* Upload objects: <https://cloud.google.com/storage/docs/uploading-objects>
* Download objects: <https://cloud.google.com/storage/docs/downloading-objects>
* IAM permissions: <https://cloud.google.com/storage/docs/access-control/iam-roles>
* Storage classes: <https://cloud.google.com/storage/docs/storage-classes>
* Object versioning: <https://cloud.google.com/storage/docs/object-versioning>
* Lifecycle management: <https://cloud.google.com/storage/docs/lifecycle>
* Retention policies: <https://cloud.google.com/storage/docs/bucket-lock>
* Signed URLs: <https://cloud.google.com/storage/docs/access-control/signed-urls>
* CORS configuration: <https://cloud.google.com/storage/docs/cross-origin>
* Node.js client library: <https://cloud.google.com/nodejs/docs/reference/storage/latest>
* Cloud Run service identity: <https://cloud.google.com/run/docs/securing/service-identity>

# Object Storage

Object storage is a storage architecture designed to store and retrieve large amounts of unstructured data as individual objects.

Unlike traditional file systems that organize data using directories and files, object storage stores data as objects inside containers called buckets.

Each object typically contains:

* **Data:** The actual file or binary content.
* **Key:** A unique identifier used to locate the object.
* **Metadata:** Information describing the object.
* **Version information:** Optional information identifying a particular version of an object.

Object storage is commonly used in backend applications for storing:

* User-uploaded images.
* Videos and audio files.
* PDF documents.
* Backups.
* Application exports.
* Static website assets.
* Logs and archived data.
* Large datasets.

Popular object storage services include:

* Amazon S3.
* Cloudflare R2.
* Google Cloud Storage.
* Azure Blob Storage.
* DigitalOcean Spaces.
* MinIO.

# 🗁 Understanding Object Storage

Consider an application where users upload profile pictures.

A traditional application might store files directly on its server:

```text
application/
  uploads/
    user-1.jpg
    user-2.jpg
    user-3.jpg
```

This works for small applications, but becomes difficult to manage when the application runs across multiple servers.

Object storage provides a centralized storage service.

```text
Backend Application
       |
       | Upload Object
       v
Object Storage
       |
       |-- Bucket: user-uploads
       |
       |-- users/user-1/profile.jpg
       |-- users/user-2/profile.jpg
       |-- users/user-3/profile.jpg
```

The backend stores the object in the storage service and keeps its identifier and related information in the database.

The actual file content does not need to be stored inside the application database.

# 🗁 Object Storage Terminology

| Term | Description |
| --- | --- |
| Object | A stored file or binary data with metadata |
| Bucket | A logical container for objects |
| Key | An identifier used to locate an object |
| Metadata | Additional information associated with an object |
| Region | Geographic location where storage resources are hosted |
| Versioning | Keeping multiple versions of an object |
| Lifecycle policy | Rules for transitioning or deleting objects |
| Access policy | Rules controlling access to buckets and objects |
| Presigned URL | A time-limited URL granting permission to perform a specific operation |
| Multipart upload | Uploading a large object in multiple parts |
| Storage class | A storage tier with different cost and access characteristics |

# 🗁 Object Storage vs File Storage vs Block Storage

These storage architectures solve different problems.

| Feature | Object Storage | File Storage | Block Storage |
| --- | --- | --- | --- |
| Data organization | Objects and keys | Files and directories | Fixed-size blocks |
| Access method | API or HTTP | Filesystem protocols | Block device |
| Metadata | Rich object metadata | File attributes | Limited block-level metadata |
| Scaling | Designed for large-scale object storage | Depends on filesystem architecture | Depends on storage infrastructure |
| Common use | Images, videos, backups | Shared directories | Databases, virtual machine disks |
| Typical access | Object operations | File operations | Read/write block operations |

**Object storage** is appropriate for large collections of independent files.

**File storage** is appropriate when applications need directory-based access and shared filesystem semantics.

**Block storage** is appropriate when applications need low-level disk access, such as database storage.

# 🗁 Object Storage Architecture

A typical backend architecture separates application metadata from file contents.

```text
Client
  |
  | Upload Request
  v
Backend API
  |
  |-- Authentication
  |-- Authorization
  |-- Validation
  |
  v
Object Storage
  |
  |-- Store File
  |-- Generate Object Key
  |-- Return Storage Information
  |
  v
Database
  |
  |-- File ID
  |-- Owner ID
  |-- Object Key
  |-- Filename
  |-- MIME Type
  |-- File Size
  |
  v
Client
```

The database stores references and application metadata, while object storage stores the actual file content.

This separation makes it easier to scale application servers independently from file storage.

# 🗁 Amazon S3 Fundamentals

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by AWS.

Its main concepts include:

* Buckets.
* Objects.
* Object keys.
* Regions.
* Access policies.
* Versioning.
* Lifecycle rules.
* Storage classes.

Example object key:

```text
users/123/profile/avatar.webp
```

A bucket might contain:

```text
application-uploads/
  users/
    123/
      profile/
        avatar.webp
      documents/
        invoice.pdf

    456/
      profile/
        avatar.webp
```

These paths are object key prefixes. They resemble directory structures but do not necessarily represent actual directories.

# 🗁 Configuring Amazon S3

Before using Amazon S3, create a bucket through the AWS Management Console or AWS CLI.

A typical configuration includes:

* Selecting an AWS region.
* Choosing a globally unique bucket name.
* Keeping public access blocked unless public access is explicitly required.
* Configuring versioning when needed.
* Configuring encryption.
* Creating appropriate IAM permissions.
* Defining lifecycle policies where appropriate.

Avoid placing AWS access keys directly inside source code.

Use IAM roles or another supported credential provider when running applications in AWS environments.

For local development, use environment-based credentials or an AWS-supported profile.

# 🗁 Installing AWS SDK for Node.js

AWS provides the AWS SDK for JavaScript v3.

Install the S3 client:

```bash
npm install @aws-sdk/client-s3
```

Install the presigned URL package:

```bash
npm install @aws-sdk/s3-request-presigner
```

The SDK provides commands for common object operations.

# 🗁 Configuring an S3 Client

Create an S3 client:

```javascript
import {
  S3Client,
} from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: process.env.AWS_REGION,
});
```

The SDK can resolve credentials through its default credential provider chain.

For example, credentials may come from:

* IAM roles.
* Environment variables.
* AWS shared credential files.
* Other supported credential providers.

Avoid hardcoding credentials:

```javascript
// Avoid this approach.

const s3 = new S3Client({
  region: "us-east-1",
  credentials: {
    accessKeyId: "YOUR_ACCESS_KEY",
    secretAccessKey: "YOUR_SECRET_KEY",
  },
});
```

Use an appropriate credential provider instead.

# 🗁 Uploading Objects to S3

The `PutObjectCommand` uploads an object to a bucket.

```javascript
import {
  PutObjectCommand,
} from "@aws-sdk/client-s3";

import fs from "node:fs";

import { s3 } from "./s3-client.js";

const upload = async () => {
  const fileStream = fs.createReadStream(
    "uploads/report.pdf"
  );

  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: "reports/report.pdf",
    Body: fileStream,
    ContentType: "application/pdf",
  });

  const result = await s3.send(command);

  console.log(result);
};

upload();
```

Important parameters:

| Parameter | Purpose |
| --- | --- |
| `Bucket` | Destination bucket |
| `Key` | Object identifier |
| `Body` | Object content |
| `ContentType` | MIME type |
| `Metadata` | Custom object metadata |
| `CacheControl` | Caching behavior |
| `ContentDisposition` | Suggested download behavior |

For larger uploads, use multipart upload rather than relying on a single `PutObject` request.

# 🗁 Uploading Large Objects

Large files can be uploaded in multiple parts.

Multipart upload generally involves:

* Initiating an upload.
* Uploading individual parts.
* Completing the upload.
* Aborting the upload if it fails.

AWS SDK provides a high-level upload utility.

Install:

```bash
npm install @aws-sdk/lib-storage
```

Example:

```javascript
import {
  Upload,
} from "@aws-sdk/lib-storage";

import fs from "node:fs";

import { s3 } from "./s3-client.js";

const upload = new Upload({
  client: s3,

  params: {
    Bucket: process.env.S3_BUCKET,
    Key: "videos/tutorial.mp4",
    Body: fs.createReadStream(
      "uploads/tutorial.mp4"
    ),
    ContentType: "video/mp4",
  },

  queueSize: 4,
  partSize: 5 * 1024 * 1024,
  leavePartsOnError: false,
});

upload.on("httpUploadProgress", (progress) => {
  console.log(progress);
});

await upload.done();
```

The upload utility manages multipart operations.

Important considerations:

* Multipart uploads can improve reliability for large files.
* Concurrent parts consume additional memory and network resources.
* Failed multipart uploads should be aborted.
* Incomplete multipart uploads can incur storage costs.
* Configure lifecycle rules to remove abandoned multipart uploads.

# 🗁 Downloading Objects from S3

The `GetObjectCommand` retrieves an object.

```javascript
import {
  GetObjectCommand,
} from "@aws-sdk/client-s3";

import { s3 } from "./s3-client.js";

const command = new GetObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "reports/report.pdf",
});

const response = await s3.send(command);

console.log(response.ContentType);

console.log(response.ContentLength);
```

The returned `Body` is a readable stream in Node.js environments.

You can pipe the stream into an HTTP response or a writable file stream.

Example:

```javascript
import {
  pipeline,
} from "node:stream/promises";

import fs from "node:fs";

const response = await s3.send(command);

await pipeline(
  response.Body,
  fs.createWriteStream("downloaded-report.pdf")
);
```

Streaming avoids loading the entire object into memory at once.

# 🗁 Deleting Objects from S3

The `DeleteObjectCommand` deletes an object.

```javascript
import {
  DeleteObjectCommand,
} from "@aws-sdk/client-s3";

import { s3 } from "./s3-client.js";

const command = new DeleteObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "reports/report.pdf",
});

await s3.send(command);
```

In a versioned bucket, deleting an object may create a delete marker instead of permanently removing all versions.

Permanent deletion of versioned objects requires identifying and deleting the relevant object versions.

# 🗁 Listing Objects

The `ListObjectsV2Command` lists objects in a bucket.

```javascript
import {
  ListObjectsV2Command,
} from "@aws-sdk/client-s3";

import { s3 } from "./s3-client.js";

const command = new ListObjectsV2Command({
  Bucket: process.env.S3_BUCKET,
  Prefix: "users/123/",
  MaxKeys: 100,
});

const result = await s3.send(command);

for (const object of result.Contents ?? []) {
  console.log({
    key: object.Key,
    size: object.Size,
    lastModified: object.LastModified,
  });
}
```

S3 listing operations are paginated.

When a bucket contains many objects, use the continuation token to retrieve subsequent pages.

Do not assume one listing request returns every matching object.

# 🗁 Generating Presigned URLs

A presigned URL provides temporary access to a specific object operation.

It allows a client to upload or download an object without receiving permanent storage credentials.

Presigned URLs are useful for:

* Direct browser uploads.
* Temporary document downloads.
* Sharing private files.
* Reducing backend bandwidth usage.

Install the presigner package:

```bash
npm install @aws-sdk/s3-request-presigner
```

Generate a download URL:

```javascript
import {
  GetObjectCommand,
} from "@aws-sdk/client-s3";

import {
  getSignedUrl,
} from "@aws-sdk/s3-request-presigner";

import { s3 } from "./s3-client.js";

const command = new GetObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "reports/report.pdf",
});

const url = await getSignedUrl(
  s3,
  command,
  {
    expiresIn: 300,
  }
);

console.log(url);
```

The URL is valid for a limited period, subject to the signing credentials and applicable storage permissions.

A presigned URL is a bearer credential: anyone possessing it can use it while it remains valid and authorized.

Avoid logging or exposing these URLs unnecessarily.

# 🗁 Direct Browser Uploads

Direct uploads allow clients to upload files directly to object storage.

Instead of transferring the entire file through the backend, the backend generates a presigned upload URL.

Workflow:

```text
Client
  |
  | Request Upload Permission
  v
Backend API
  |
  | Authenticate and Validate
  |
  | Generate Presigned URL
  v
Client
  |
  | Upload File
  v
Object Storage
  |
  | Upload Complete
  v
Client
  |
  | Confirm Upload
  v
Backend API
  |
  | Verify Object
  |
  | Save Metadata
  v
Database
```

Generate a presigned upload URL:

```javascript
import {
  PutObjectCommand,
} from "@aws-sdk/client-s3";

import {
  getSignedUrl,
} from "@aws-sdk/s3-request-presigner";

import { s3 } from "./s3-client.js";

const generateUploadUrl = async ({
  key,
  contentType,
}) => {
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
  });

  return getSignedUrl(
    s3,
    command,
    {
      expiresIn: 300,
    }
  );
};
```

The client can use the URL:

```javascript
const response = await fetch(uploadUrl, {
  method: "PUT",
  headers: {
    "Content-Type": file.type,
  },
  body: file,
});

if (!response.ok) {
  throw new Error("Upload failed");
}
```

The `Content-Type` used during the upload must match the value included when generating the presigned URL if that header was signed.

# 🗁 Designing Secure Upload Workflows

A presigned URL should not be generated for an arbitrary client-provided object key without validation.

A secure workflow should:

* Authenticate the user.
* Verify upload permissions.
* Generate a server-controlled object key.
* Validate the requested content type.
* Enforce upload-size restrictions where supported.
* Set a short expiration time.
* Restrict allowed operations.
* Verify the uploaded object before marking it complete.
* Save metadata only after successful verification.

Example object key:

```javascript
import { randomUUID } from "node:crypto";

const key = `users/${user.id}/uploads/${randomUUID()}`;
```

Using a generated key avoids trusting filenames as storage identifiers.

# 🗁 CORS Configuration

Cross-Origin Resource Sharing (CORS) controls which browser origins can access an object storage service from frontend JavaScript.

For direct browser uploads, configure the bucket to allow the required frontend origin, HTTP method, and headers.

Example conceptual configuration:

```json
{
  "AllowedOrigins": [
    "https://app.example.com"
  ],
  "AllowedMethods": [
    "GET",
    "PUT"
  ],
  "AllowedHeaders": [
    "Content-Type"
  ],
  "ExposeHeaders": [
    "ETag"
  ],
  "MaxAgeSeconds": 3000
}
```

CORS is a browser access policy, not an authentication or authorization mechanism.

A properly configured CORS policy does not make a private bucket public.

# 🗁 Object Storage Metadata

Object metadata provides additional information about stored objects.

There are two important categories.

**System-defined metadata**

Examples include:

* Content type.
* Content length.
* Cache control.
* Content disposition.
* Last modified time.

**User-defined metadata**

Custom metadata can describe application-specific information.

Example:

```javascript
const command = new PutObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: "documents/invoice.pdf",
  Body: fileStream,
  ContentType: "application/pdf",
  Metadata: {
    owner: "user-123",
    category: "invoice",
    source: "web-application",
  },
});
```

Custom object metadata is not a replacement for a relational database.

Use the database for searchable application relationships, ownership, permissions, processing status, and other business information.

# 🗁 Database Integration

Most applications store object metadata in a database.

Example document table:

```sql
CREATE TABLE documents (
  id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  original_name VARCHAR(255) NOT NULL,
  object_key VARCHAR(1024) NOT NULL UNIQUE,
  mime_type VARCHAR(100) NOT NULL,
  size_bytes BIGINT NOT NULL,
  status VARCHAR(30) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example record:

```json
{
  "id": "document-123",
  "ownerId": "user-456",
  "originalName": "invoice.pdf",
  "objectKey": "users/user-456/documents/abc123.pdf",
  "mimeType": "application/pdf",
  "sizeBytes": 524288,
  "status": "completed"
}
```

The object key connects the database record to the stored object.

The application can retrieve the record, verify ownership, and then access the corresponding object.

# 🗁 Object Storage in Express

A backend service can encapsulate object storage operations.

Example storage service:

```javascript
import {
  PutObjectCommand,
  GetObjectCommand,
  DeleteObjectCommand,
} from "@aws-sdk/client-s3";

import {
  Upload,
} from "@aws-sdk/lib-storage";

import { s3 } from "./s3-client.js";

const bucket = process.env.S3_BUCKET;

export const objectStorage = {
  async upload({
    key,
    body,
    contentType,
  }) {
    const upload = new Upload({
      client: s3,

      params: {
        Bucket: bucket,
        Key: key,
        Body: body,
        ContentType: contentType,
      },
    });

    return upload.done();
  },

  async get(key) {
    return s3.send(
      new GetObjectCommand({
        Bucket: bucket,
        Key: key,
      })
    );
  },

  async delete(key) {
    return s3.send(
      new DeleteObjectCommand({
        Bucket: bucket,
        Key: key,
      })
    );
  },
};
```

The controller should handle HTTP concerns, while the storage service manages interactions with the object storage provider.

Example download route:

```javascript
import express from "express";

import {
  objectStorage,
} from "../services/object-storage.js";

const router = express.Router();

router.get(
  "/documents/:id/download",
  authenticate,
  async (req, res, next) => {
    try {
      const document = await Document.findById(
        req.params.id
      );

      if (!document) {
        return res.status(404).json({
          message: "Document not found",
        });
      }

      if (document.ownerId !== req.user.id) {
        return res.status(403).json({
          message: "Access denied",
        });
      }

      const result = await objectStorage.get(
        document.objectKey
      );

      res.setHeader(
        "Content-Type",
        document.mimeType
      );

      res.setHeader(
        "Content-Disposition",
        `attachment; filename="${encodeURIComponent(
          document.originalName
        )}"`
      );

      result.Body.pipe(res);
    } catch (error) {
      next(error);
    }
  }
);

export default router;
```

In production, also handle stream errors and client disconnections. A streaming pipeline with explicit error handling is preferable for more complex download implementations.

# 🗁 Cloudflare R2

Cloudflare R2 is an object storage service designed to provide S3-compatible APIs.

It is useful when applications want object storage integrated with Cloudflare's infrastructure.

The AWS SDK can communicate with R2 through its S3-compatible endpoint.

Install:

```bash
npm install @aws-sdk/client-s3
```

Example configuration:

```javascript
import {
  S3Client,
} from "@aws-sdk/client-s3";

export const r2 = new S3Client({
  region: "auto",

  endpoint:
    `https://${process.env.R2_ACCOUNT_ID}.r2.cloudflarestorage.com`,

  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});
```

R2 provides an S3-compatible API, but not every AWS S3 feature or behavior should be assumed to work identically.

Consult the provider's documentation when selecting advanced storage features.

# 🗁 MinIO

MinIO is an object storage system that provides an S3-compatible API.

It is commonly used for:

* Local development.
* Self-hosted storage.
* Private infrastructure.
* Testing S3-compatible integrations.

Applications using the AWS SDK can connect to a MinIO endpoint.

Example:

```javascript
import {
  S3Client,
} from "@aws-sdk/client-s3";

const minio = new S3Client({
  region: "us-east-1",

  endpoint: "http://localhost:9000",

  forcePathStyle: true,

  credentials: {
    accessKeyId: process.env.MINIO_ACCESS_KEY,
    secretAccessKey: process.env.MINIO_SECRET_KEY,
  },
});
```

`forcePathStyle` is commonly used with S3-compatible services that expect bucket names in the URL path.

For production deployments, configure secure transport, authentication, storage capacity, backups, and monitoring.

# 🗁 Storage Versioning

Object versioning allows multiple versions of the same object to be retained.

For example:

```text
documents/report.pdf
  |
  |-- Version A
  |-- Version B
  |-- Version C
```

When versioning is enabled, uploading a new object with the same key creates another version.

Benefits include:

* Recovering accidentally overwritten files.
* Restoring previous versions.
* Maintaining document history.
* Supporting certain data recovery workflows.

Versioning can increase storage costs because multiple versions may be retained.

Define lifecycle policies to manage old versions when appropriate.

# 🗁 Lifecycle Management

Lifecycle policies automate object storage management.

Examples include:

* Deleting temporary uploads after a retention period.
* Moving old files to lower-cost storage classes.
* Removing expired object versions.
* Aborting incomplete multipart uploads.
* Cleaning up temporary processing files.

Example lifecycle strategy:

```text
Temporary Uploads
      |
      | After 7 Days
      v
Automatic Deletion

Active Documents
      |
      | After 90 Days
      v
Archive Storage

Old Object Versions
      |
      | After 180 Days
      v
Expiration
```

Lifecycle rules should reflect business retention requirements.

Do not automatically delete files that must be retained for legal, financial, or operational reasons.

# 🗁 Object Storage and CDN

A Content Delivery Network (CDN) distributes content through geographically distributed edge locations.

Object storage and CDNs are frequently used together.

```text
Client
  |
  v
CDN
  |
  | Cache Hit
  |--------------------> Return Cached Object
  |
  | Cache Miss
  v
Object Storage
  |
  v
Return Object
  |
  v
CDN Cache
```

Benefits include:

* Lower latency.
* Reduced storage-origin traffic.
* Improved global delivery.
* Better handling of high traffic.
* Efficient delivery of static assets.

Use appropriate cache headers and cache invalidation strategies.

Private files require an access-control mechanism, such as signed CDN URLs or another authenticated delivery design.

# 🗁 Storage Classes

Object storage providers often offer multiple storage classes.

These classes balance storage cost, retrieval cost, access latency, and availability.

Typical categories include:

| Storage category | Common use |
| --- | --- |
| Standard | Frequently accessed files |
| Infrequent access | Files accessed occasionally |
| Archive | Long-term retention |
| Deep archive | Rarely accessed historical data |

Exact storage classes and retrieval characteristics differ by provider.

Before selecting a storage class, consider:

* Expected access frequency.
* Retrieval latency.
* Minimum storage duration.
* Retrieval fees.
* Availability requirements.
* Data retention policies.

The cheapest storage price does not necessarily produce the lowest total cost.

# 🗁 Object Storage Security

Object storage security should be designed around least privilege.

Important practices include:

**Private by default**

Keep buckets private unless public access is explicitly required.

**Use least-privilege permissions**

Grant applications only the operations and bucket resources they need.

**Use server-controlled object keys**

Do not trust user-provided filenames as storage identifiers.

**Protect credentials**

Use managed identity or supported credential providers where available.

**Validate uploaded content**

Check file size, file signatures, content types, and application-specific restrictions.

**Use encryption**

Configure encryption at rest and secure transport for data in transit.

**Enforce application authorization**

Verify ownership and access permissions before issuing presigned URLs or serving objects.

**Limit presigned URL lifetimes**

Use short expiration periods appropriate to the operation.

**Monitor storage activity**

Review access logs, unusual upload patterns, and permission changes.

**Manage deletion and retention**

Apply lifecycle rules carefully and preserve required backups or versions.

# 🗁 Common Object Storage Problems

| Problem | Possible cause | Solution |
| --- | --- | --- |
| Access denied | Incorrect IAM or bucket permissions | Review access policies |
| Bucket not found | Incorrect bucket name or region | Verify configuration |
| Upload fails | Network issue or invalid credentials | Inspect errors and credentials |
| Large upload fails | Single-request upload limitations | Use multipart upload |
| Presigned URL fails | Expired URL or signed-header mismatch | Generate a valid URL and match headers |
| Browser upload blocked | Incorrect CORS configuration | Configure allowed origins and methods |
| Object cannot be found | Incorrect object key | Verify the stored key |
| Download consumes too much memory | Entire object buffered in memory | Stream the response |
| Storage costs increase | Old objects or versions accumulate | Configure lifecycle rules |
| Public file is inaccessible | Bucket or object policy blocks access | Review the intended access model |
| Deleted object remains available | Versioning or caching behavior | Review object versions and CDN cache |
| Duplicate uploads occur | Unstable object keys or retry behavior | Use controlled keys and idempotent workflows |

# 🗁 Best Practices

* Store large unstructured files in object storage.
* Keep application metadata in a database.
* Use server-generated object keys.
* Keep buckets private by default.
* Use IAM roles or secure credential providers.
* Use multipart uploads for large objects.
* Stream large downloads.
* Use presigned URLs for controlled direct access.
* Configure CORS only for required browser origins and operations.
* Validate uploaded file contents.
* Configure lifecycle rules for temporary and obsolete objects.
* Use versioning when recovery requirements justify it.
* Integrate a CDN for frequently accessed static assets.
* Monitor storage usage, request volume, and costs.
* Handle failed uploads and incomplete multipart operations.
* Separate storage-provider logic from business logic.
* Test against an S3-compatible local environment where useful.

# 🗁 Practical Exercises

* Create an S3 bucket.
* Configure a Node.js S3 client.
* Upload an image to S3.
* Download an object using a readable stream.
* Delete an uploaded object.
* List objects using a key prefix.
* Implement multipart upload for large files.
* Generate a presigned download URL.
* Build a direct browser-to-storage upload workflow.
* Configure CORS for a frontend application.
* Save uploaded object metadata in PostgreSQL.
* Implement an authenticated document download endpoint.
* Connect a Node.js application to MinIO.
* Connect a Node.js application to Cloudflare R2.
* Enable object versioning.
* Configure lifecycle rules.
* Deliver public static assets through a CDN.
* Build a complete file management service with upload, download, and deletion operations.

# 🗁 Key Takeaways

* Object storage stores data as objects inside buckets.
* Objects are identified using keys and can include metadata.
* Object storage is suitable for large amounts of unstructured data.
* Amazon S3 is a widely used object storage service.
* AWS SDK for JavaScript provides object storage operations for Node.js.
* Multipart uploads are useful for large files.
* Presigned URLs enable temporary access without exposing permanent credentials.
* Direct uploads reduce backend bandwidth consumption.
* Database records should reference stored objects rather than contain large file contents.
* Versioning and lifecycle policies help manage object history and retention.
* CDNs improve content delivery performance.
* Private storage, least-privilege access, and application-level authorization are essential.

# 🗁 Further Reading

* Amazon S3 Documentation: <https://docs.aws.amazon.com/s3/>
* AWS SDK for JavaScript v3: <https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/>
* AWS SDK S3 Client: <https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/client/s3/>
* Cloudflare R2 Documentation: <https://developers.cloudflare.com/r2/>
* MinIO Documentation: <https://min.io/docs/>
* Google Cloud Storage Documentation: <https://cloud.google.com/storage/docs>
* Azure Blob Storage Documentation: <https://learn.microsoft.com/en-us/azure/storage/blobs/>

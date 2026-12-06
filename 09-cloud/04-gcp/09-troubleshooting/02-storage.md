# Google Cloud Storage Troubleshooting

Google Cloud Storage troubleshooting is the process of identifying and resolving problems involving object storage, buckets, permissions, uploads, downloads, lifecycle management, storage classes, and data availability.

Google Cloud provides several tools for diagnosing storage-related problems, including:

* Google Cloud Console.
* Google Cloud CLI.
* Cloud Storage API.
* Cloud Logging.
* Cloud Monitoring.
* IAM Policy Troubleshooter.
* Storage Transfer Service monitoring.
* Object metadata and access controls.

Effective troubleshooting requires understanding the relationship between buckets, objects, IAM permissions, access policies, network connectivity, and storage configurations.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand common Cloud Storage problems.
* Troubleshoot bucket creation failures.
* Diagnose upload and download failures.
* Investigate IAM permission problems.
* Troubleshoot public and private object access.
* Understand signed URL failures.
* Diagnose object deletion and lifecycle problems.
* Investigate storage-class and retention issues.
* Troubleshoot object versioning and soft delete.
* Use Google Cloud CLI for storage diagnostics.
* Investigate storage performance and availability.
* Apply Cloud Storage security best practices.

# 🗁 Cloud Storage Troubleshooting Architecture

Cloud Storage operations depend on several components.

```mermaid
flowchart TD
    A["Client or Application"] --> B["Authentication"]
    B --> C["IAM Authorization"]
    C --> D["Cloud Storage API"]
    D --> E["Bucket Configuration"]
    E --> F["Object Operations"]
    F --> G["Upload and Download"]
    F --> H["Metadata and Versioning"]
    F --> I["Lifecycle Management"]
    F --> J["Retention and Soft Delete"]
    K["Network Connectivity"] --> D
    L["Cloud Logging and Monitoring"] --> M["Troubleshooting"]
    G --> M
    H --> M
    I --> M
    J --> M
```

A storage failure can originate from authentication, authorization, bucket configuration, object state, network connectivity, or application behavior.

# 🗁 Initial Troubleshooting Checklist

Before investigating a Cloud Storage problem, collect:

* Google Cloud project ID.
* Bucket name.
* Object name.
* Bucket location.
* Storage class.
* Authentication method.
* Service account or user identity.
* Relevant IAM roles.
* Uniform bucket-level access configuration.
* Public access prevention configuration.
* Retention policy.
* Object versioning configuration.
* Soft delete configuration.
* Error message and HTTP status code.
* Request timestamp.

Identify the failing operation:

1. Bucket creation.
2. Object upload.
3. Object download.
4. Object deletion.
5. Object listing.
6. Metadata retrieval.
7. Signed URL access.
8. Lifecycle management.
9. Cross-project access.
10. Storage transfer.

# 🗁 Inspecting Cloud Storage Buckets

List buckets:

```bash
gcloud storage buckets list
```

List buckets in a specific project:

```bash
gcloud storage buckets list \
  --project=PROJECT_ID
```

Describe a bucket:

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

Display bucket information in YAML:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format=yaml
```

Inspect:

* Location.
* Storage class.
* IAM configuration.
* Uniform bucket-level access.
* Public access prevention.
* Retention policy.
* Versioning.
* Soft delete.
* Lifecycle configuration.

# 🗁 Bucket Creation Failures

Bucket creation can fail for several reasons:

* Bucket name already exists globally.
* Invalid bucket name.
* Missing IAM permissions.
* Invalid location.
* Organization policy restrictions.
* Billing or project configuration problems.
* Resource quota limitations.

Bucket names are globally unique across Cloud Storage.

Create a bucket:

```bash
gcloud storage buckets create gs://UNIQUE_BUCKET_NAME \
  --location=us-central1 \
  --default-storage-class=STANDARD
```

Inspect the project:

```bash
gcloud config get-value project
```

Check the required permissions.

The identity creating a bucket generally needs the `storage.buckets.create` permission on the project.

Possible solutions:

* Choose a globally unique bucket name.
* Verify the project ID.
* Confirm the selected location is supported.
* Check IAM permissions.
* Review organization policies.
* Verify billing and project configuration.

# 🗁 Bucket Name Problems

Cloud Storage bucket names must follow naming requirements.

Common restrictions include:

* Globally unique names.
* Lowercase letters.
* Numbers.
* Hyphens, underscores, and periods where permitted.
* Valid beginning and ending characters.
* Length restrictions.
* Restrictions on certain naming patterns.

An invalid bucket name can cause a bucket creation request to fail.

Example:

```text
my-production-storage-2026
```

Avoid names that expose sensitive internal information or create unnecessary naming conflicts.

# 🗁 Upload Failures

Object uploads can fail because of:

* Missing permissions.
* Network interruptions.
* Incorrect bucket name.
* Invalid object name.
* Request size limitations.
* Application errors.
* Insufficient local disk space.
* Authentication failures.
* Retention or object hold restrictions when replacing an existing object.

Upload a file:

```bash
gcloud storage cp ./report.pdf gs://BUCKET_NAME/
```

Upload a directory recursively:

```bash
gcloud storage cp --recursive ./uploads gs://BUCKET_NAME/uploads/
```

Inspect the destination bucket:

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

Check object permissions and bucket configuration.

# 🗁 Upload Permission Problems

Uploading an object requires appropriate authorization.

A commonly used predefined role for object creation is:

```text
roles/storage.objectCreator
```

This role permits object creation but does not grant general object reading, listing, or deletion permissions.

For broader object management, another role may be appropriate.

Example: grant object creation access to a service account.

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="serviceAccount:APP_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectCreator"
```

Verify:

* The correct principal is being used.
* The binding is applied to the correct bucket.
* IAM conditions do not restrict access.
* Applicable organization policies permit the operation.
* The application is using the expected credentials.

# 🗁 Download Failures

Object downloads can fail because of:

* Missing object permissions.
* Incorrect object path.
* Deleted or archived object.
* Authentication problems.
* Network connectivity.
* Signed URL expiration.
* VPC Service Controls restrictions.
* Object access restrictions.

Download an object:

```bash
gcloud storage cp gs://BUCKET_NAME/report.pdf ./report.pdf
```

List bucket objects:

```bash
gcloud storage ls gs://BUCKET_NAME/
```

Inspect object metadata:

```bash
gcloud storage objects describe gs://BUCKET_NAME/report.pdf
```

Verify the object name carefully.

Cloud Storage object names are case-sensitive.

# 🗁 Object Not Found Errors

An HTTP `404 Not Found` response usually indicates that the requested object or resource could not be found.

Possible causes:

* Incorrect bucket name.
* Incorrect object name.
* Incorrect capitalization.
* Object was deleted.
* Object is being accessed through an incorrect path.
* Wrong project or environment.
* Request targets the wrong object generation.

Inspect bucket contents:

```bash
gcloud storage ls gs://BUCKET_NAME/
```

Search for objects with a prefix:

```bash
gcloud storage ls gs://BUCKET_NAME/uploads/
```

For versioned objects, inspect available generations when object versioning is enabled.

# 🗁 IAM Permission Errors

Cloud Storage uses IAM to control access to buckets and objects.

Common HTTP errors include:

| HTTP Status | Meaning | Possible Cause |
|---|---|---|
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permissions or applicable policy restriction |
| 404 | Not Found | Resource does not exist or is not visible to the requester |
| 409 | Conflict | Resource state or naming conflict |
| 412 | Precondition Failed | Request precondition was not satisfied |
| 429 | Too Many Requests | Request rate or quota limitation |
| 500 | Internal Server Error | Service-side failure |
| 503 | Service Unavailable | Temporary service or availability problem |

A `403` response does not always mean a missing IAM role.

Other possible causes include:

* IAM deny policies.
* IAM conditions.
* Public access prevention.
* VPC Service Controls.
* Organization policies.
* Object retention restrictions.
* Request-specific preconditions.

# 🗁 Inspecting Bucket IAM Policies

Get the bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy gs://BUCKET_NAME
```

Grant object viewer access:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

Grant object administrator access:

```bash
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="serviceAccount:APP_SA@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"
```

Use the least-privilege role that supports the required operation.

# 🗁 Uniform Bucket-Level Access Problems

Uniform bucket-level access disables object ACL-based access control and uses IAM for access management.

When enabled:

* Object ACLs cannot be used to grant access.
* Bucket IAM policies control object access.
* Applications should use IAM-based authorization.

Inspect the configuration:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(uniform_bucket_level_access)"
```

If an application expects to manage object ACLs, it may fail when uniform bucket-level access is enabled.

Review the application's access model rather than disabling uniform access without a security requirement.

# 🗁 Public Access Problems

A bucket or object may not be accessible publicly because of:

* Public access prevention.
* Missing public IAM binding.
* Organization policy restrictions.
* Incorrect object path.
* Application or proxy configuration.

Inspect public access prevention:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(public_access_prevention)"
```

Public access prevention blocks public access through supported public IAM and ACL mechanisms.

For most application architectures, prefer authenticated access or signed URLs instead of making entire buckets public.

# 🗁 Signed URL Problems

Signed URLs provide temporary access to Cloud Storage resources without requiring the requester to have a Google identity.

Common signed URL failures include:

* URL expired.
* Incorrect signature.
* Wrong HTTP method.
* Incorrect request headers.
* Invalid canonical request.
* Signing identity lacks permission.
* Incorrect object path.
* Clock synchronization problems.

Generate a signed URL:

```bash
gcloud storage sign-url gs://BUCKET_NAME/report.pdf \
  --duration=15m \
  --private-key-file=service-account-key.json
```

The signing identity must have the appropriate access to the object.

Signed URLs should be protected because anyone possessing a valid URL can use it within its permitted scope and lifetime.

Avoid exposing signed URLs in public logs, source repositories, or application error messages.

# 🗁 Authentication Problems

Cloud Storage clients authenticate using Google Cloud credentials.

Common authentication approaches include:

* User credentials.
* Attached service accounts.
* Service account impersonation.
* Workload Identity Federation.
* Application Default Credentials.

Check the active Google Cloud CLI account:

```bash
gcloud auth list
```

Inspect the active project:

```bash
gcloud config get-value project
```

Authenticate a user:

```bash
gcloud auth login
```

Configure Application Default Credentials for local development:

```bash
gcloud auth application-default login
```

These authentication mechanisms are separate.

A successful `gcloud auth login` does not automatically mean that an application using Application Default Credentials has the correct identity.

For workloads running on Google Cloud, prefer attached service accounts and Application Default Credentials.

# 🗁 Object Deletion Failures

Object deletion can fail because of:

* Missing `storage.objects.delete` permission.
* Retention policy.
* Object hold.
* IAM deny policy.
* Incorrect object generation.
* Organization policy restrictions.

Delete an object:

```bash
gcloud storage rm gs://BUCKET_NAME/report.pdf
```

Inspect object metadata:

```bash
gcloud storage objects describe gs://BUCKET_NAME/report.pdf
```

Before deletion, inspect whether the object is protected by retention configuration or holds.

Do not assume that granting object creation permission also grants deletion permission.

# 🗁 Object Versioning Problems

Object versioning preserves replaced or deleted object generations.

When versioning is enabled, overwriting an object creates a new live generation while older generations can remain available as noncurrent versions.

Inspect versioning configuration:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(versioning_enabled)"
```

List object versions:

```bash
gcloud storage ls --all-versions gs://BUCKET_NAME/
```

Object versioning can help recover from accidental overwrites or deletions.

However, it can increase storage consumption because multiple generations may be retained.

# 🗁 Soft Delete Problems

Cloud Storage soft delete allows supported deleted objects to remain recoverable for a configured retention period.

It is different from object versioning.

| Feature | Purpose |
|---|---|
| Object versioning | Preserves previous object generations |
| Soft delete | Retains deleted objects temporarily for recovery |
| Retention policy | Prevents deletion or modification during a defined retention period |
| Object hold | Places an individual object under deletion or modification restrictions |

Inspect bucket soft delete configuration:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(soft_delete_policy)"
```

List objects including soft-deleted objects:

```bash
gcloud storage ls --soft-deleted gs://BUCKET_NAME/
```

Restore a soft-deleted object using its generation:

```bash
gcloud storage restore gs://BUCKET_NAME/OBJECT_NAME#GENERATION
```

Use the actual object generation returned by the listing command.

# 🗁 Retention Policy Problems

A retention policy prevents objects from being deleted or replaced before their retention period expires.

Possible symptoms include:

* Failed deletion requests.
* Failed object replacement.
* Retention-related errors.
* Unexpected inability to modify object data.

Inspect the bucket:

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

Review:

* Retention duration.
* Retention policy status.
* Bucket lock status.
* Object retention configuration.
* Temporary or event-based holds.

A locked retention policy has additional restrictions and cannot simply be removed or shortened.

Retention settings should be designed before enabling irreversible configurations.

# 🗁 Lifecycle Management Problems

Cloud Storage lifecycle rules automatically perform actions on objects when specified conditions are met.

Common actions include:

* Changing storage class.
* Deleting eligible objects.
* Managing old object generations.

Inspect lifecycle configuration:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(lifecycle)"
```

Possible causes of unexpected lifecycle behavior:

* Incorrect age condition.
* Incorrect object prefix.
* Incorrect storage class condition.
* Noncurrent version configuration.
* Conflicting lifecycle rules.
* Retention policy preventing deletion.

Example lifecycle configuration:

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
gcloud storage buckets update gs://BUCKET_NAME \
  --lifecycle-file=lifecycle.json
```

Lifecycle rules are evaluated asynchronously. Changes do not necessarily occur immediately when an object meets a condition.

# 🗁 Storage Class Problems

Cloud Storage provides multiple storage classes for different access patterns.

Common classes include:

| Storage Class | Typical Use |
|---|---|
| Standard | Frequently accessed data |
| Nearline | Infrequently accessed data |
| Coldline | Rarely accessed data |
| Archive | Long-term archival data |

Possible problems include:

* Incorrect storage class selection.
* Unexpected retrieval charges.
* Early deletion charges.
* Lifecycle transition delays.
* Application assumptions about access patterns.

Inspect an object's metadata:

```bash
gcloud storage objects describe gs://BUCKET_NAME/report.pdf
```

Change an object's storage class:

```bash
gcloud storage objects update gs://BUCKET_NAME/report.pdf \
  --storage-class=NEARLINE
```

Consider access frequency, minimum storage duration, retrieval charges, and operational requirements before selecting a storage class.

# 🗁 CORS Problems

Cross-Origin Resource Sharing (CORS) controls whether browser-based applications can access resources from different origins.

A browser may block an application request even when the Cloud Storage object exists and the user has the required permissions.

Common causes include:

* Missing allowed origin.
* Incorrect HTTP method.
* Missing allowed request header.
* Incorrect response header configuration.
* Preflight request failure.

Example CORS configuration:

```json
[
  {
    "origin": [
      "https://example.com"
    ],
    "method": [
      "GET",
      "HEAD"
    ],
    "responseHeader": [
      "Content-Type"
    ],
    "maxAgeSeconds": 3600
  }
]
```

Apply the configuration:

```bash
gcloud storage buckets update gs://BUCKET_NAME \
  --cors-file=cors.json
```

Inspect the configuration:

```bash
gcloud storage buckets describe gs://BUCKET_NAME \
  --format="default(cors_config)"
```

Test the browser request and inspect the network tab for preflight and response headers.

CORS is not an authorization mechanism. It does not replace IAM or signed URL access controls.

# 🗁 Upload Performance Problems

Large uploads can fail or take longer than expected because of:

* Network bandwidth limitations.
* Large object size.
* Client-side timeout.
* Unstable network connections.
* Inefficient transfer configuration.
* Application resource constraints.

For larger uploads, use resumable upload functionality where supported.

The Google Cloud CLI supports object transfers:

```bash
gcloud storage cp ./large-file.zip gs://BUCKET_NAME/
```

For directories:

```bash
gcloud storage cp --recursive ./data gs://BUCKET_NAME/data/
```

Inspect transfer behavior and client output.

Possible solutions:

* Use resumable uploads.
* Improve network connectivity.
* Use supported parallel transfer features.
* Reduce unnecessary file operations.
* Monitor application memory and CPU.
* Retry transient failures with exponential backoff.

# 🗁 Request Rate and Retry Problems

Cloud Storage requests may fail temporarily because of transient service errors, rate limits, or resource contention.

Common responses include:

* `429 Too Many Requests`
* `500 Internal Server Error`
* `503 Service Unavailable`

Applications should implement retry logic for retryable failures.

A good retry strategy includes:

* Exponential backoff.
* Randomized jitter.
* Maximum retry limits.
* Request timeouts.
* Idempotent operations where possible.
* Monitoring repeated failures.

Example JavaScript retry helper:

```javascript
async function retry(operation, maxAttempts = 5) {
  let delay = 500;

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      const retryable = [429, 500, 503].includes(
        error.status
      );

      if (!retryable || attempt === maxAttempts) {
        throw error;
      }

      const jitter = Math.random() * 250;

      await new Promise(resolve =>
        setTimeout(resolve, delay + jitter)
      );

      delay *= 2;
    }
  }
}
```

The operation should be safe to retry. For non-idempotent operations, use generation preconditions or another appropriate mechanism to prevent unintended duplicate effects.

# 🗁 Object Generation and Preconditions

Cloud Storage uses object generations to identify object versions.

Generation preconditions help prevent accidental overwrites and race conditions.

For example, an application can require that an object does not already exist before creating it.

A create-only precondition uses:

```text
ifGenerationMatch=0
```

This is useful for:

* Preventing duplicate object creation.
* Avoiding concurrent update conflicts.
* Protecting data during distributed uploads.
* Implementing safe retry behavior.

Precondition failures commonly produce HTTP `412 Precondition Failed`.

# 🗁 Storage Transfer Troubleshooting

Storage Transfer Service moves data between supported storage systems.

Problems can include:

* Missing source permissions.
* Destination write restrictions.
* Network connectivity.
* Invalid transfer configuration.
* Agent installation failures.
* Source object changes.
* Transfer scheduling issues.

Inspect transfer jobs through the Google Cloud Console or Storage Transfer Service API.

Review:

* Job status.
* Transfer specification.
* Source and destination configuration.
* Service account permissions.
* Failed object details.
* Transfer logs.

For agent-based transfers, verify that agents are running and can access both source and destination systems.

# 🗁 Cloud Storage Logging

Cloud Storage audit logs can help investigate administrative and data-access operations.

Open:

<https://console.cloud.google.com/logs>

Find supported Cloud Storage audit logs:

```text
resource.type = "gcs_bucket"
```

Find Admin Activity logs:

```text
log_id("cloudaudit.googleapis.com/activity")
resource.type = "gcs_bucket"
```

Find Data Access logs:

```text
log_id("cloudaudit.googleapis.com/data_access")
resource.type = "gcs_bucket"
```

Find operations associated with a principal:

```text
resource.type = "gcs_bucket"
protoPayload.authenticationInfo.principalEmail = "developer@example.com"
```

Find object deletion operations:

```text
resource.type = "gcs_bucket"
protoPayload.methodName:"DeleteObject"
```

Data Access audit logging must be configured where required.

Audit log availability also depends on service coverage, permissions, and project configuration.

# 🗁 Cloud Storage Monitoring

Cloud Monitoring provides visibility into Cloud Storage usage and operational behavior.

Useful monitoring areas include:

| Indicator | Purpose |
|---|---|
| Stored bytes | Measures storage consumption |
| Object count | Tracks the number of objects |
| Request counts | Tracks API activity |
| Request latency | Helps identify slow operations |
| Error responses | Helps identify failed requests |
| Network egress | Helps analyze data transfer |
| Transfer activity | Helps monitor data movement |

Use Cloud Monitoring dashboards to identify trends and unexpected changes.

Create alerts for operational conditions that affect application availability or storage workflows.

# 🗁 Troubleshooting with Google Cloud CLI

Useful Cloud Storage commands:

| Command | Purpose |
|---|---|
| `gcloud storage buckets list` | Lists buckets |
| `gcloud storage buckets describe` | Inspects bucket configuration |
| `gcloud storage buckets get-iam-policy` | Retrieves bucket IAM policy |
| `gcloud storage ls` | Lists objects |
| `gcloud storage objects describe` | Inspects object metadata |
| `gcloud storage cp` | Copies objects |
| `gcloud storage rm` | Deletes objects |
| `gcloud storage objects update` | Updates object properties |
| `gcloud storage restore` | Restores eligible soft-deleted objects |

For detailed command help:

```bash
gcloud storage --help
```

For bucket commands:

```bash
gcloud storage buckets --help
```

For object commands:

```bash
gcloud storage objects --help
```

# 🗁 Common Cloud Storage Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Bucket creation fails | Name conflict or missing permission | Verify name and IAM |
| Upload returns 403 | Missing object creation permission | Review IAM bindings |
| Download returns 403 | Missing object read permission | Grant appropriate viewer access |
| Object returns 404 | Incorrect path or deleted object | Verify object name and generation |
| Signed URL fails | Expired or invalid signature | Regenerate URL and verify signing configuration |
| Public access fails | Public access prevention | Review intended access architecture |
| Object deletion fails | Retention policy or hold | Inspect retention and object state |
| Lifecycle rule does not execute | Conditions not satisfied | Verify rule configuration |
| Browser blocks request | CORS configuration | Review origins, methods, and headers |
| Upload is slow | Network or transfer configuration | Use resumable and optimized transfers |
| Storage costs increase | Unnecessary versions or retained objects | Review lifecycle and retention |
| API returns 429 | Request rate limitation | Apply exponential backoff |
| API returns 503 | Temporary service problem | Retry safely and inspect service status |
| Application cannot authenticate | Incorrect credentials | Verify ADC or workload identity |
| Cross-project access fails | Missing resource-level permission | Review destination bucket IAM |

# 🗁 Practical Lab: Troubleshoot Cloud Storage Access

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Cloud Storage permissions.
* A service account or user identity.
* A local test file.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Create a test bucket**

```bash
gcloud storage buckets create gs://UNIQUE_BUCKET_NAME \
  --location=us-central1 \
  --default-storage-class=STANDARD
```

**Step 3: Create a test file**

```bash
echo "Google Cloud Storage troubleshooting lab" \
  > report.txt
```

**Step 4: Upload the file**

```bash
gcloud storage cp report.txt gs://UNIQUE_BUCKET_NAME/
```

**Step 5: Verify the object**

```bash
gcloud storage ls gs://UNIQUE_BUCKET_NAME/
```

**Step 6: Inspect object metadata**

```bash
gcloud storage objects describe \
  gs://UNIQUE_BUCKET_NAME/report.txt
```

**Step 7: Inspect bucket IAM policy**

```bash
gcloud storage buckets get-iam-policy \
  gs://UNIQUE_BUCKET_NAME
```

**Step 8: Download the object**

```bash
gcloud storage cp \
  gs://UNIQUE_BUCKET_NAME/report.txt \
  downloaded-report.txt
```

**Step 9: Test an authorization failure**

Use a separate test identity that does not have object access.

Attempt to download the object and inspect the resulting error.

**Step 10: Grant object viewer access**

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://UNIQUE_BUCKET_NAME \
  --member="user:developer@example.com" \
  --role="roles/storage.objectViewer"
```

Replace the example identity with an actual test principal.

**Step 11: Test access again**

```bash
gcloud storage cp \
  gs://UNIQUE_BUCKET_NAME/report.txt \
  downloaded-report.txt
```

**Step 12: Inspect versioning and retention settings**

```bash
gcloud storage buckets describe \
  gs://UNIQUE_BUCKET_NAME
```

**Step 13: Clean up**

Delete the test object:

```bash
gcloud storage rm gs://UNIQUE_BUCKET_NAME/report.txt
```

Delete the test bucket:

```bash
gcloud storage buckets delete gs://UNIQUE_BUCKET_NAME
```

Ensure no retention policy or other protection prevents cleanup.

# 🗁 Cloud Storage Troubleshooting Best Practices

* Verify the project and bucket before running commands.
* Use globally unique bucket names.
* Prefer uniform bucket-level access.
* Apply least-privilege IAM roles.
* Use attached service accounts for workloads.
* Prefer Workload Identity Federation for supported external workloads.
* Avoid storing service account keys in source repositories.
* Use signed URLs for controlled temporary access.
* Enable versioning when recovery requirements justify it.
* Configure soft delete according to recovery needs.
* Use retention policies for compliance requirements.
* Test lifecycle rules before applying them to important data.
* Monitor request errors and storage consumption.
* Implement safe retries with exponential backoff.
* Use generation preconditions for concurrent operations.
* Avoid exposing signed URLs and credentials.
* Enable appropriate audit logging.
* Document bucket ownership and access policies.
* Regularly review storage configuration and permissions.

# 🗁 Knowledge Check

1. What are the common causes of Cloud Storage bucket creation failures?
2. Why must bucket names be globally unique?
3. What permission is commonly required to create an object?
4. How can you inspect bucket IAM policies?
5. What is uniform bucket-level access?
6. What is public access prevention?
7. What is the difference between authentication and authorization?
8. What causes signed URL failures?
9. Why are object names case-sensitive?
10. What is object generation?
11. What is the difference between object versioning and soft delete?
12. How does a retention policy affect object deletion?
13. What are Cloud Storage lifecycle rules?
14. How can CORS problems affect browser applications?
15. Why is CORS not an authorization mechanism?
16. What causes upload performance problems?
17. What is resumable upload?
18. What is exponential backoff?
19. How can generation preconditions prevent race conditions?
20. How can Cloud Logging help investigate storage operations?
21. Why might a `403` error occur even when an IAM role exists?
22. What is the purpose of Storage Transfer Service?
23. Which storage metrics are useful for operational monitoring?
24. How should applications handle temporary Cloud Storage API errors?

# 🗁 Official Documentation

* [Cloud Storage Documentation](https://cloud.google.com/storage/docs)
* [Create and Manage Buckets](https://cloud.google.com/storage/docs/creating-buckets)
* [Upload Objects](https://cloud.google.com/storage/docs/uploading-objects)
* [Download Objects](https://cloud.google.com/storage/docs/downloading-objects)
* [Cloud Storage IAM](https://cloud.google.com/storage/docs/access-control/iam)
* [Uniform Bucket-Level Access](https://cloud.google.com/storage/docs/uniform-bucket-level-access)
* [Public Access Prevention](https://cloud.google.com/storage/docs/public-access-prevention)
* [Signed URLs](https://cloud.google.com/storage/docs/access-control/signed-urls)
* [Object Versioning](https://cloud.google.com/storage/docs/object-versioning)
* [Soft Delete](https://cloud.google.com/storage/docs/soft-delete)
* [Object Retention](https://cloud.google.com/storage/docs/object-lock)
* [Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)
* [Storage Classes](https://cloud.google.com/storage/docs/storage-classes)
* [Cloud Storage CORS](https://cloud.google.com/storage/docs/cross-origin)
* [Request Rate and Access Guidelines](https://cloud.google.com/storage/docs/request-rate)
* [Cloud Storage Monitoring](https://cloud.google.com/storage/docs/monitoring)
* [Cloud Audit Logs](https://cloud.google.com/logging/docs/audit)

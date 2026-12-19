# Cloud Storage Access Control

Cloud storage access control determines who can access stored data, which operations they can perform, and under what conditions access is permitted.

Cloud environments often contain sensitive files, application assets, database backups, logs, and business records. Without appropriate access controls, unauthorized users or compromised workloads may read, modify, delete, or expose important information.

A secure cloud storage architecture uses identity-based permissions, resource policies, network restrictions, encryption, and continuous auditing to protect data.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain cloud storage access control.
* Understand authentication and authorization.
* Distinguish identity-based and resource-based policies.
* Apply least-privilege permissions.
* Understand bucket, object, volume, and file-system permissions.
* Work with AWS IAM, Google Cloud IAM, and Azure RBAC.
* Understand ACLs, signed URLs, and temporary credentials.
* Design secure access for applications and workloads.
* Audit and troubleshoot storage access permissions.

# 🗁 What Is Cloud Storage Access Control?

Cloud storage access control is the process of managing permissions for identities that interact with storage resources.

An identity may be:

* A human user.
* A service account.
* An application.
* A virtual machine.
* A container workload.
* An automated deployment process.
* An external identity federated from another identity provider.

Access control determines whether an identity can perform operations such as:

* List storage containers or buckets.
* Read objects.
* Upload objects.
* Modify object metadata.
* Delete objects.
* Create snapshots.
* Attach or detach volumes.
* Change storage configurations.
* Manage access policies.

A well-designed system grants only the permissions required for each workload.

# 🗁 Authentication vs Authorization

Authentication and authorization are related but different security concepts.

**Authentication**

Authentication verifies the identity of a user or workload.

Examples:

* Username and password.
* Multi-factor authentication.
* Access keys.
* OAuth tokens.
* Workload identity federation.
* Managed identities.

**Authorization**

Authorization determines which actions an authenticated identity is allowed to perform.

Examples:

* Read objects from a bucket.
* Upload files to a storage container.
* Delete a snapshot.
* Create a storage volume.
* Modify an access policy.

```mermaid
flowchart TD
    A[User or Workload] --> B[Authentication]
    B --> C{Identity Verified?}
    C -->|No| D[Reject Request]
    C -->|Yes| E[Authorization]
    E --> F{Permission Granted?}
    F -->|No| G[Access Denied]
    F -->|Yes| H[Allow Storage Operation]
```

Authentication establishes who is making the request. Authorization determines what that identity can do.

# 🗁 Access Control Components

Cloud storage access control typically includes several components.

| Component | Responsibility |
|---|---|
| Identity | Represents a user or workload |
| Role | Defines a collection of permissions |
| Policy | Specifies access rules |
| Resource | Storage bucket, object, volume, or file system |
| Permission | Allows or denies an operation |
| Condition | Restricts access based on context |
| Audit log | Records access-related activity |

These components work together to enforce access decisions.

# 🗁 Identity-Based Access Control

Identity-based access control assigns permissions to identities through roles or policies.

For example:

* A developer can read application logs.
* A backup service can create snapshots.
* A deployment service can upload release artifacts.
* A database workload can access a specific backup repository.

```mermaid
flowchart TD
    A[Identity] --> B[Assigned Role]
    B --> C[Permission Policy]
    C --> D[Storage Resource]
    D --> E[Allowed Operations]
```

Identity-based policies are useful when permissions should follow users or workloads across multiple resources.

# 🗁 Resource-Based Access Control

Resource-based access control attaches permissions directly to a storage resource.

Examples:

* An S3 bucket policy.
* A Google Cloud Storage bucket IAM policy.
* An Azure Storage resource role assignment.

A resource policy can specify which identities are allowed to access a particular resource.

For example, a bucket policy may allow a specific application role to read objects from one bucket while denying public access.

Resource-based policies are especially useful when the resource owner needs to control access independently of the identity's other permissions.

# 🗁 Identity-Based vs Resource-Based Policies

| Feature | Identity-based policy | Resource-based policy |
|---|---|---|
| Attached to | User, group, or role | Storage resource |
| Main purpose | Define identity permissions | Define resource access |
| Typical use | Application roles | Bucket-level access |
| Cross-account access | Depends on provider and policy combination | Often useful for explicitly granting external identities |
| Example | IAM role policy | S3 bucket policy |

The exact authorization evaluation model differs between cloud providers.

For example, AWS evaluates identity-based and resource-based policies together with other applicable controls. Google Cloud IAM uses inherited and resource-level policy bindings. Azure evaluates role assignments through its authorization model and applicable conditions.

# 🗁 Principle of Least Privilege

The principle of least privilege means granting an identity only the permissions necessary to perform its assigned responsibilities.

A storage application that only reads files should not receive permission to delete the entire bucket.

Example:

| Workload | Required permissions |
|---|---|
| Image service | Read image objects |
| Upload service | Create objects |
| Backup service | Write backup objects and create required snapshots |
| Reporting service | Read selected reports |
| Storage administrator | Manage storage configuration |
| Auditor | View configuration and access logs |

Least privilege reduces the impact of compromised credentials and accidental operations.

# 🗁 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions through predefined or custom roles.

Instead of assigning individual permissions to every user, administrators create roles that represent job responsibilities.

Example roles:

* Storage Reader.
* Storage Writer.
* Backup Operator.
* Storage Administrator.
* Security Auditor.

```mermaid
flowchart TD
    A[Users and Workloads] --> B[Role Assignment]
    B --> C[Storage Reader]
    B --> D[Storage Writer]
    B --> E[Backup Operator]
    B --> F[Storage Administrator]
    C --> G[Read Resources]
    D --> H[Create or Update Objects]
    E --> I[Manage Backup Operations]
    F --> J[Manage Storage Configuration]
```

Roles should be scoped as narrowly as the provider's authorization model allows.

# 🗁 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) uses attributes of identities, resources, and requests to make access decisions.

Possible attributes include:

* Department.
* Environment.
* Resource owner.
* Project identifier.
* Data classification.
* Request source.
* Network location.
* Time of access.

Example policy concept:

```text
Allow access when:

identity.department == resource.department
AND
identity.environment == resource.environment
```

ABAC is useful in large environments where manually maintaining individual resource permissions becomes difficult.

Conditions and supported attributes vary between providers.

# 🗁 Access Control Lists

An Access Control List (ACL) defines permissions for specific identities or groups on a resource.

An ACL may grant permissions such as:

* Read.
* Write.
* Read and write.
* Full control.

ACLs have historically been used in object storage and file systems.

However, modern cloud environments generally favor IAM policies and centralized role management where supported.

For example, Amazon S3 supports ACLs, but many deployments use Bucket owner enforced Object Ownership to disable ACL-based access control and manage permissions through policies.

Use ACLs only when the storage service or integration requires them.

# 🗁 Public and Private Storage Access

Cloud object storage can expose data through different access models.

**Private access**

Only authorized identities can access objects.

**Public read access**

Anyone with access to the public endpoint can read the exposed objects.

**Public write access**

External users can upload or modify objects without normal identity authentication.

Public write access can create serious security and operational problems and should be avoided unless a carefully controlled design requires it.

Example public-access architecture:

```mermaid
flowchart TD
    A[Internet User] --> B[Public Storage Endpoint]
    B --> C{Public Access Enabled?}
    C -->|No| D[Authentication Required]
    C -->|Yes| E[Evaluate Public Permissions]
    E --> F[Publicly Accessible Objects]
```

A storage resource should remain private by default.

# 🗁 AWS S3 Access Control

Amazon S3 supports several access control mechanisms:

* AWS IAM identity policies.
* S3 bucket policies.
* Access point policies.
* ACLs where enabled.
* Block Public Access settings.
* Temporary credentials.
* Presigned URLs.

**IAM identity policy**

Grants an identity permissions to perform S3 operations.

Example read-only policy for one bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-private-bucket/*"
    }
  ]
}
```

This policy grants object reads but does not grant permission to list the bucket.

To allow listing, add the appropriate `s3:ListBucket` permission on the bucket ARN.

**S3 bucket policy**

A bucket policy controls access to the bucket and its objects.

Example policy allowing a specific IAM role to read objects:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApplicationRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/ApplicationReader"
      },
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-private-bucket/*"
    }
  ]
}
```

Replace the example account ID and role with actual resource identifiers.

**Enable S3 Block Public Access**

At the account level:

```bash
aws s3control put-public-access-block \
  --account-id 123456789012 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

At the bucket level:

```bash
aws s3api put-public-access-block \
  --bucket my-private-bucket \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

These settings help prevent accidental public exposure. Verify their effect against the intended access architecture.

**Inspect bucket policy**

```bash
aws s3api get-bucket-policy \
  --bucket my-private-bucket
```

**Inspect bucket ACL**

```bash
aws s3api get-bucket-acl \
  --bucket my-private-bucket
```

The ACL command may be unavailable or irrelevant when ACLs are disabled through the bucket's Object Ownership configuration.

# 🗁 Google Cloud Storage Access Control

Google Cloud Storage primarily uses IAM for access control.

Permissions can be granted at different levels:

* Organization.
* Folder.
* Project.
* Bucket.
* Managed folder, where supported.

Policies can be inherited from parent resources.

Example: grant a service account object viewer access to a bucket.

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://my-private-bucket \
  --member="serviceAccount:storage-reader@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

Grant object creator access:

```bash
gcloud storage buckets add-iam-policy-binding \
  gs://my-private-bucket \
  --member="serviceAccount:upload-service@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectCreator"
```

Inspect bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy \
  gs://my-private-bucket
```

Google Cloud Storage also supports ACLs in configurations where fine-grained access control is enabled. Uniform bucket-level access is generally preferred for centralized IAM-based permission management.

# 🗁 Azure Storage Access Control

Azure Storage uses Azure role-based access control for identity-based data access.

Examples of built-in roles include:

* Storage Blob Data Reader.
* Storage Blob Data Contributor.
* Storage Blob Data Owner.

These roles provide different levels of data-plane access.

Azure management-plane roles and storage data-plane roles are distinct.

For example, permission to manage a storage account does not automatically imply permission to read every blob through data-plane APIs.

Assign a role at a storage account scope:

```bash
az role assignment create \
  --assignee user@example.com \
  --role "Storage Blob Data Reader" \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/MY_RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/MYSTORAGEACCOUNT"
```

Inspect role assignments:

```bash
az role assignment list \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/MY_RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/MYSTORAGEACCOUNT" \
  --output table
```

Azure Blob Storage also supports shared access signatures for delegated, time-limited access.

# 🗁 Temporary Credentials

Temporary credentials provide short-lived access to cloud resources.

They are useful for:

* Applications.
* CI/CD pipelines.
* Containers.
* Virtual machines.
* Cross-account workloads.
* External integrations.

Temporary credentials reduce the need for long-lived access keys.

Examples:

* AWS STS temporary credentials.
* Google Cloud short-lived access tokens.
* Azure managed identities and Microsoft Entra access tokens.

A secure workload should obtain credentials through an identity mechanism appropriate to its runtime environment.

Avoid embedding permanent cloud access keys directly in application source code.

# 🗁 Presigned URLs

A presigned URL grants temporary access to a specific object or operation without requiring the recipient to possess permanent cloud credentials.

Common use cases include:

* Temporary file downloads.
* Browser-based uploads.
* Sharing a report with a customer.
* Allowing a mobile application to upload an image.
* Providing short-lived access to generated documents.

Generate an S3 presigned download URL:

```bash
aws s3 presign \
  s3://my-private-bucket/reports/report.pdf \
  --expires-in 900
```

The URL expires after the configured period, subject to the lifetime and validity of the credentials used to generate it.

Presigned URLs should be treated as bearer credentials. Anyone who obtains a valid URL may be able to use its authorized operation until it expires or becomes invalid.

Recommended practices:

* Use short expiration periods.
* Restrict the operation and object.
* Avoid logging complete URLs.
* Do not expose URLs in public repositories.
* Use HTTPS.
* Revoke or invalidate access through the applicable credential or policy controls when necessary.

# 🗁 Shared Access Signatures in Azure

Azure Blob Storage supports Shared Access Signatures (SAS).

A SAS provides delegated access to selected storage resources.

A SAS can restrict:

* Resource scope.
* Allowed operations.
* Start time.
* Expiration time.
* Protocol.
* Optional IP address range.

Common SAS types include:

* User delegation SAS.
* Service SAS.
* Account SAS.

User delegation SAS uses Microsoft Entra credentials and is generally preferred when applicable.

Example concept:

```text
https://mystorageaccount.blob.core.windows.net/reports/report.pdf
    ?sv=VERSION
    &se=EXPIRATION
    &sp=r
    &sig=SIGNATURE
```

The parameters are illustrative, not a valid credential.

A SAS token is sensitive and should be protected like a password.

# 🗁 Network-Based Storage Access Control

Identity policies can be combined with network restrictions.

Examples include:

* Private endpoints.
* VPC endpoints.
* Virtual network service endpoints.
* Firewall rules.
* IP address restrictions.
* Private DNS.
* Network security groups.
* Service-specific network policies.

A network restriction can reduce exposure to public networks, while identity-based authorization determines which authenticated workloads can access the resource.

```mermaid
flowchart TD
    A[Application Workload] --> B[Private Network]
    B --> C[Private Endpoint]
    C --> D[Storage Service]
    E[Identity Authorization] --> D
    F[Storage Policy] --> D
    D --> G[Authorized Data Access]
```

Private network access does not automatically authorize a request. IAM or the storage service's authorization mechanism must still permit it.

# 🗁 Access Control for Block Storage

Block storage access control focuses on which compute resources can attach and use storage volumes.

Important controls include:

* Volume attachment permissions.
* Instance or workload identity.
* Encryption key permissions.
* Snapshot permissions.
* Disk-sharing configuration.
* Operating system access controls.
* Filesystem permissions.

For example, an AWS EBS volume is attached to an EC2 instance through AWS APIs, while operating system permissions determine which processes and users can access the mounted filesystem.

Cloud-level attachment permissions and guest operating system permissions are separate security layers.

# 🗁 Access Control for File Storage

Cloud file storage commonly supports network-level and filesystem-level access control.

Examples include:

* NFS export rules.
* NFS UID and GID permissions.
* POSIX file permissions.
* SMB share permissions.
* Windows NTFS permissions.
* Active Directory integration.
* Identity-based access controls.

For NFS, file access may depend on user and group identifiers presented by the client.

For SMB, access commonly uses authenticated identities and share-level or filesystem-level permissions.

A secure shared file system should combine network restrictions with appropriate filesystem authorization.

# 🗁 Cross-Account and Cross-Project Access

Organizations sometimes need to share storage between separate accounts or projects.

Examples include:

* Production application access to a central data bucket.
* Backup replication into a dedicated security account.
* Analytics access to selected datasets.
* External partner access to specific documents.

Cross-account access should use explicit trust relationships and narrowly scoped permissions.

```mermaid
flowchart LR
    A[Account A] --> B[Application Role]
    B --> C[Cross-Account Authorization]
    C --> D[Storage Resource in Account B]
    D --> E[Allowed Operations]
```

Important considerations:

* Identify the exact external identity.
* Define the allowed operations.
* Restrict access to required resources.
* Protect encryption keys.
* Audit access from external accounts.
* Review trust policies periodically.
* Avoid broad wildcard permissions.

# 🗁 Access Control Auditing

Access auditing helps administrators understand who accessed storage resources and what actions were performed.

Useful audit information includes:

* Identity.
* Requested operation.
* Resource identifier.
* Request timestamp.
* Source IP address, where available.
* Authorization result.
* Authentication context.
* Key usage.
* Administrative policy changes.

Provider examples:

| Provider | Auditing services |
|---|---|
| AWS | CloudTrail, S3 server access logging, CloudWatch |
| Google Cloud | Cloud Audit Logs, Cloud Logging |
| Azure | Azure Monitor, Activity Log, Storage resource logs |

Enable the appropriate data-plane and management-plane audit logs.

A management audit log may record changes to a bucket's policy, while data access logging records object reads or writes. These are different event categories.

# 🗁 Access Denied Troubleshooting

Storage access failures often result from incorrect or incomplete authorization.

Common causes include:

* Missing IAM permissions.
* Incorrect resource ARN or identifier.
* Resource policy denies access.
* Explicit deny policy.
* Incorrect role assignment scope.
* Expired temporary credentials.
* Invalid presigned URL.
* Missing KMS permissions.
* Public access restrictions.
* Network restrictions.
* Organization-level policy restrictions.
* Incorrect filesystem ownership or permissions.

A systematic troubleshooting process:

```mermaid
flowchart TD
    A[Storage Access Failure] --> B[Verify Identity]
    B --> C{Identity Valid?}
    C -->|No| D[Fix Authentication]
    C -->|Yes| E[Inspect Identity Permissions]
    E --> F[Inspect Resource Policy]
    F --> G[Check Network Restrictions]
    G --> H[Check Encryption Key Permissions]
    H --> I[Check Filesystem Permissions]
    I --> J[Retry and Verify]
```

Useful AWS policy troubleshooting command:

```bash
aws sts get-caller-identity
```

Inspect the current identity before reviewing permissions.

For Google Cloud:

```bash
gcloud auth list
gcloud config get-value project
```

For Azure:

```bash
az account show
az role assignment list --all --output table
```

Always investigate the actual identity used by the failing application rather than assuming it uses the administrator's credentials.

# 🗁 Common Access Control Mistakes

**Mistake: Granting administrator permissions to applications**

Applications should use dedicated workload identities with limited permissions.

**Mistake: Making buckets public unnecessarily**

Private storage should be the default. Public access should be explicitly justified.

**Mistake: Using permanent access keys**

Prefer managed identities, workload identity federation, or temporary credentials.

**Mistake: Ignoring resource policies**

Identity permissions alone may not describe the complete authorization decision.

**Mistake: Forgetting encryption key permissions**

An identity may have permission to read an object but still be unable to decrypt it.

**Mistake: Confusing management-plane and data-plane permissions**

Managing a storage account and reading its stored data are different operations.

**Mistake: Sharing long-lived signed URLs**

Temporary access links should have narrow permissions and short expiration periods.

**Mistake: Ignoring inherited permissions**

Parent-level policies can grant access beyond the permissions explicitly assigned at a child resource.

**Mistake: Failing to audit access**

Without appropriate logging, unauthorized or unexpected access may remain undetected.

# 🗁 Best Practices

* Use least-privilege permissions.
* Keep storage private by default.
* Assign dedicated identities to applications.
* Prefer temporary credentials over permanent access keys.
* Separate storage administration from data access.
* Use identity-based policies for centralized authorization.
* Use resource policies for explicit resource-level sharing.
* Restrict public access.
* Apply network restrictions where appropriate.
* Protect encryption keys independently.
* Use short-lived signed URLs.
* Audit data-plane and management-plane operations.
* Review inherited permissions.
* Remove unused identities and role assignments.
* Test access policies before production deployment.
* Monitor unusual access patterns.

# 🗁 Practical Lab: Configure Private S3 Bucket Access

This lab demonstrates how to create a read-only IAM policy for a specific S3 bucket and verify access.

**Requirements**

* AWS account.
* AWS CLI installed and configured.
* An S3 bucket.
* Permission to create and attach IAM policies.
* A test IAM user or role.

**Step 1: Create a bucket**

Choose a globally unique bucket name and an appropriate region.

```bash
aws s3api create-bucket \
  --bucket my-private-access-lab-12345 \
  --region us-east-1
```

For regions other than `us-east-1`, supply the appropriate location constraint.

**Step 2: Enable Block Public Access**

```bash
aws s3api put-public-access-block \
  --bucket my-private-access-lab-12345 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

**Step 3: Create a sample object**

```bash
echo "Private cloud storage document" > private.txt
```

Upload it:

```bash
aws s3 cp private.txt \
  s3://my-private-access-lab-12345/private.txt
```

**Step 4: Create a read-only IAM policy**

Create a file named `storage-reader-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-private-access-lab-12345/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-private-access-lab-12345"
    }
  ]
}
```

**Step 5: Create the IAM policy**

```bash
aws iam create-policy \
  --policy-name PrivateStorageReader \
  --policy-document file://storage-reader-policy.json
```

Save the policy ARN returned by the command.

**Step 6: Attach the policy to a test role**

For an existing test role:

```bash
aws iam attach-role-policy \
  --role-name StorageReaderRole \
  --policy-arn YOUR_POLICY_ARN
```

The role must have a suitable trust policy that allows the intended workload to assume it.

**Step 7: Test object access**

Assume the role using the appropriate AWS STS workflow, then run:

```bash
aws s3 cp \
  s3://my-private-access-lab-12345/private.txt \
  downloaded-private.txt
```

**Step 8: Test write access**

Attempt to upload another object using the read-only role:

```bash
echo "New file" > new-file.txt

aws s3 cp new-file.txt \
  s3://my-private-access-lab-12345/new-file.txt
```

The upload should fail because the role does not have `s3:PutObject`.

**Step 9: Verify the downloaded file**

```bash
cat downloaded-private.txt
```

Expected output:

```text
Private cloud storage document
```

**Step 10: Review and clean up**

Review the role policy and test results. Remove the lab bucket and objects when no longer needed, provided no retention policy prevents deletion.

# 🗁 Knowledge Check

1. What is cloud storage access control?
2. What is the difference between authentication and authorization?
3. How do identity-based and resource-based policies differ?
4. What is the principle of least privilege?
5. How does RBAC simplify permission management?
6. What is ABAC, and when is it useful?
7. What is the purpose of S3 Block Public Access?
8. How does Google Cloud Storage IAM control bucket access?
9. What is the difference between Azure management-plane and data-plane permissions?
10. What are temporary credentials?
11. How does a presigned URL provide temporary access?
12. Why should storage access be audited?
13. Why can an application receive an access-denied error even when it has permission to read an object?
14. Why should network restrictions and identity permissions be used together?

# 🗁 Summary

Cloud storage access control protects stored data by managing identities, roles, policies, and resource permissions.

The main concepts include:

* Authentication and authorization.
* Identity-based and resource-based policies.
* Role-Based Access Control.
* Attribute-Based Access Control.
* Access Control Lists.
* Public and private storage access.
* Temporary credentials.
* Presigned URLs and Shared Access Signatures.
* Network-based restrictions.
* Cross-account access.
* Audit logging and troubleshooting.

A secure storage architecture grants each identity only the permissions it needs, keeps resources private by default, protects encryption keys, and continuously audits access.

# Cloud Storage Permission Troubleshooting

Cloud storage permission troubleshooting focuses on identifying and resolving authorization failures affecting block storage, object storage, file storage, snapshots, backups, and encryption resources.

A storage resource can be operational and reachable while still denying access to an application, virtual machine, service account, or human user.

These failures usually originate from identity permissions, resource policies, filesystem ownership, encryption key permissions, network restrictions, or conflicting access-control configurations.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand cloud storage authorization models.
* Diagnose IAM permission failures.
* Troubleshoot object storage bucket and container policies.
* Investigate filesystem ownership and permission problems.
* Understand block storage attachment authorization.
* Diagnose encryption key access failures.
* Troubleshoot cross-account and cross-project access.
* Analyze access-denied errors.
* Apply least-privilege storage permissions.
* Validate storage access after remediation.

# 🗁 Cloud Storage Authorization Fundamentals

### 🖆 Authentication vs Authorization

Authentication verifies the identity requesting access.

Authorization determines whether that identity is allowed to perform the requested operation.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verify identity | Service account login |
| Authorization | Evaluate permissions | Read an object |
| Identity policy | Define principal permissions | IAM role policy |
| Resource policy | Define resource-level access | Bucket policy |
| ACL | Define object or resource access | Object ACL |
| Filesystem permissions | Control file access | Linux mode bits |
| Encryption key policy | Control cryptographic operations | KMS key permissions |

### 🖆 Storage Authorization Flow

```mermaid
flowchart TD
    REQUEST[Storage Access Request]
    IDENTITY[Identify Requesting Principal]
    AUTH[Authenticate Identity]
    IAM[Evaluate Identity Permissions]
    RESOURCE[Evaluate Resource Policy]
    NETWORK[Evaluate Network Restrictions]
    KEY[Evaluate Encryption Key Permissions]
    DECISION{Access Authorized?}
    ALLOW[Allow Storage Operation]
    DENY[Deny Storage Operation]

    REQUEST --> IDENTITY
    IDENTITY --> AUTH
    AUTH --> IAM
    IAM --> RESOURCE
    RESOURCE --> NETWORK
    NETWORK --> KEY
    KEY --> DECISION
    DECISION -->|Yes| ALLOW
    DECISION -->|No| DENY
```

Actual policy evaluation order and applicable controls vary by cloud provider. Some controls are evaluated together, and explicit denies or organizational restrictions can override otherwise valid permissions.

### 🖆 Common Permission Problems

| Symptom | Possible Cause |
|---|---|
| AccessDenied | Missing or explicitly denied permission |
| Permission denied | Filesystem ownership or mode bits |
| Unauthorized | Invalid identity or insufficient privileges |
| Cannot attach disk | Missing compute or storage permissions |
| Cannot decrypt volume | Encryption key access denied |
| Cannot list bucket | Missing listing permission |
| Cannot upload object | Missing write permission |
| Cannot delete object | Missing delete permission |
| Cross-account access fails | Missing trust or resource policy |
| Backup restore fails | Missing restore or key permissions |

# 🗁 Identity and Access Management

### 🖆 Identify the Requesting Principal

Before changing permissions, identify the exact identity making the request.

Possible principals include:

* Human users.
* IAM roles.
* Service accounts.
* Managed identities.
* Virtual machine identities.
* Container workload identities.
* CI/CD pipeline identities.
* Cross-account roles.

Do not assume that an application uses the same credentials as the administrator's terminal session.

### 🖆 AWS Identity Verification

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

Inspect attached role policies:

```bash
aws iam list-attached-role-policies \
  --role-name application-role
```

Inspect inline role policies:

```bash
aws iam list-role-policies \
  --role-name application-role
```

Retrieve a specific inline policy:

```bash
aws iam get-role-policy \
  --role-name application-role \
  --policy-name storage-access
```

### 🖆 Azure Identity Verification

Inspect the current Azure account:

```bash
az account show
```

Inspect the signed-in user:

```bash
az ad signed-in-user show
```

List role assignments at a resource scope:

```bash
az role assignment list \
  --scope /subscriptions/SUBSCRIPTION_ID/resourceGroups/RESOURCE_GROUP \
  --output table
```

For managed identities, verify:

* The identity is enabled.
* The correct identity is attached to the workload.
* The role assignment targets the correct principal.
* The assignment scope includes the target resource.
* The application obtains a token for the correct resource audience.

### 🖆 Google Cloud Identity Verification

Check the active account:

```bash
gcloud auth list
```

Inspect the active project:

```bash
gcloud config get-value project
```

Inspect project IAM policies:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Inspect service account information:

```bash
gcloud iam service-accounts describe SERVICE_ACCOUNT_EMAIL
```

Verify that the application is using the expected service account rather than an unintended default identity.

# 🗁 Object Storage Permission Troubleshooting

### 🖆 AWS S3 Permissions

S3 authorization can involve:

* IAM identity policies.
* Bucket policies.
* Access point policies.
* Service control policies.
* Permissions boundaries.
* Session policies.
* Object ACLs.
* VPC endpoint policies.
* KMS key policies.

Common S3 permissions include:

| Permission | Purpose |
|---|---|
| `s3:ListBucket` | List bucket contents |
| `s3:GetObject` | Download an object |
| `s3:PutObject` | Upload an object |
| `s3:DeleteObject` | Delete an object |
| `s3:GetBucketLocation` | Retrieve bucket location |
| `s3:GetBucketPolicy` | Retrieve bucket policy |

### 🖆 Diagnose S3 Access Denied

Check the active identity:

```bash
aws sts get-caller-identity
```

Check whether the bucket can be listed:

```bash
aws s3 ls s3://my-bucket/
```

Test object metadata access:

```bash
aws s3api head-object \
  --bucket my-bucket \
  --key documents/report.pdf
```

Inspect the bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket my-bucket
```

Check bucket public access settings:

```bash
aws s3api get-public-access-block \
  --bucket my-bucket
```

An object-level read permission does not automatically grant permission to list the bucket.

### 🖆 Example S3 Read-Only Policy

The following example allows a workload to list one bucket and read its objects.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListApplicationBucket",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-application-bucket"
    },
    {
      "Sid": "ReadApplicationObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-application-bucket/*"
    }
  ]
}
```

This policy does not grant object upload or deletion.

### 🖆 Azure Blob Storage Permissions

Azure Blob Storage access can involve:

* Azure RBAC.
* Storage account access configuration.
* Container-level authorization.
* Shared Key authentication.
* Shared access signatures (SAS).
* Network access restrictions.
* Microsoft Entra ID identities.

Common built-in roles include:

| Role | Capability |
|---|---|
| Storage Blob Data Reader | Read blob data |
| Storage Blob Data Contributor | Read, write, and delete blob data |
| Storage Blob Data Owner | Broad blob data access and ownership operations |
| Reader | Read Azure resource configuration, not necessarily blob contents |
| Contributor | Manage Azure resources, not necessarily blob data |

A management-plane role does not automatically provide the required data-plane permissions.

### 🖆 Diagnose Azure Blob Access

Inspect the storage account:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group my-resource-group
```

List role assignments:

```bash
az role assignment list \
  --scope /subscriptions/SUBSCRIPTION_ID/resourceGroups/my-resource-group/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --output table
```

Test container access using the signed-in identity:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

Inspect container properties:

```bash
az storage container show \
  --name documents \
  --account-name mystorageaccount \
  --auth-mode login
```

### 🖆 Google Cloud Storage Permissions

Cloud Storage authorization commonly involves:

* IAM policies.
* Bucket-level permissions.
* Project-level permissions.
* Uniform bucket-level access.
* Public access prevention.
* Service account identities.
* Organization policies.

Common permissions include:

| Permission | Purpose |
|---|---|
| `storage.buckets.get` | View bucket metadata |
| `storage.objects.list` | List objects |
| `storage.objects.get` | Read objects |
| `storage.objects.create` | Create objects |
| `storage.objects.delete` | Delete objects |

Common predefined roles include:

* Storage Object Viewer.
* Storage Object Creator.
* Storage Object User.
* Storage Object Admin.
* Storage Admin.

### 🖆 Diagnose Google Cloud Storage Access

Inspect bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy \
  gs://my-bucket
```

List objects:

```bash
gcloud storage ls gs://my-bucket/
```

Inspect an object:

```bash
gcloud storage objects describe \
  gs://my-bucket/report.pdf
```

Inspect project IAM:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

### 🖆 Object Storage Permission Troubleshooting Workflow

```mermaid
flowchart TD
    START[Object Access Denied]
    PRINCIPAL[Identify Requesting Principal]
    AUTH[Verify Authentication]
    ACTION[Identify Required API Permission]
    IAM[Inspect Identity IAM Policy]
    BUCKET[Inspect Bucket Policy]
    ORG[Check Organization Restrictions]
    NETWORK[Check Network Restrictions]
    KEY[Check Encryption Key Access]
    TEST[Retest Object Operation]

    START --> PRINCIPAL
    PRINCIPAL --> AUTH
    AUTH --> ACTION
    ACTION --> IAM
    IAM --> BUCKET
    BUCKET --> ORG
    ORG --> NETWORK
    NETWORK --> KEY
    KEY --> TEST
```

# 🗁 Block Storage Permission Troubleshooting

### 🖆 Volume Attachment Authorization

Attaching a cloud disk can require permissions across both storage and compute resources.

Potential requirements include:

* Read volume metadata.
* Attach volume.
* Modify volume.
* Detach volume.
* Read virtual machine information.
* Create snapshots.
* Restore snapshots.
* Access encryption keys.

A user may have permission to view a disk but lack permission to attach it.

### 🖆 AWS EBS Permissions

Common permissions include:

| Permission | Purpose |
|---|---|
| `ec2:DescribeVolumes` | Inspect volume information |
| `ec2:AttachVolume` | Attach a volume |
| `ec2:DetachVolume` | Detach a volume |
| `ec2:CreateSnapshot` | Create a snapshot |
| `ec2:CreateVolume` | Create a volume |
| `ec2:ModifyVolume` | Modify volume configuration |

Inspect volume information:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0
```

Inspect available role policies:

```bash
aws iam list-attached-role-policies \
  --role-name storage-operator
```

When an operation is denied, examine CloudTrail events and policy evaluation context to identify the missing permission or explicit denial.

### 🖆 Azure Managed Disk Permissions

Azure disk operations can require permissions over:

* Managed disk resources.
* Virtual machine resources.
* Resource groups.
* Encryption sets.
* Key Vault keys.

Inspect the disk resource:

```bash
az disk show \
  --resource-group my-resource-group \
  --name my-disk
```

Inspect role assignments:

```bash
az role assignment list \
  --scope /subscriptions/SUBSCRIPTION_ID/resourceGroups/my-resource-group \
  --output table
```

### 🖆 Google Cloud Persistent Disk Permissions

Disk operations can require permissions such as:

* `compute.disks.get`
* `compute.disks.create`
* `compute.disks.delete`
* `compute.disks.use`
* `compute.instances.attachDisk`
* `compute.instances.detachDisk`

Inspect the disk:

```bash
gcloud compute disks describe my-disk \
  --zone=asia-south1-a
```

Inspect project IAM:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

# 🗁 Filesystem Permission Troubleshooting

### 🖆 Linux Filesystem Permissions

Linux filesystem access is controlled by:

* File owner.
* Group ownership.
* Permission bits.
* ACLs.
* Mount options.
* Security modules such as SELinux.

Inspect file permissions:

```bash
ls -l /mnt/data
```

Inspect ownership:

```bash
stat /mnt/data/report.pdf
```

Inspect directory permissions:

```bash
namei -l /mnt/data/report.pdf
```

A user needs execute permission on every parent directory to traverse a path.

### 🖆 Linux Permission Model

Linux permissions are divided into three categories:

| Category | Meaning |
|---|---|
| User | File owner |
| Group | Associated group |
| Others | All other users |

Permission values:

| Permission | Numeric Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Example:

```bash
chmod 640 report.txt
```

This gives:

* Owner: read and write.
* Group: read.
* Others: no permissions.

### 🖆 Correct Ownership Problems

Inspect ownership:

```bash
ls -ld /mnt/data
```

Change ownership when appropriate:

```bash
sudo chown appuser:appgroup /mnt/data
```

Change directory permissions:

```bash
sudo chmod 750 /mnt/data
```

Avoid recursively changing ownership or permissions across an entire mounted volume without understanding its application and security requirements.

### 🖆 Access Control Lists

Inspect ACLs:

```bash
getfacl /mnt/data
```

Grant a specific user access:

```bash
sudo setfacl -m u:appuser:rx /mnt/data
```

Inspect the result:

```bash
getfacl /mnt/data
```

ACLs can provide more granular permissions than standard owner-group-other permission bits.

### 🖆 SELinux Permission Problems

Check SELinux status:

```bash
getenforce
```

Inspect recent access denials:

```bash
sudo ausearch -m AVC -ts recent
```

Inspect file security contexts:

```bash
ls -Z /mnt/data
```

SELinux denials can occur even when standard Linux file permissions appear correct.

### 🖆 Windows NTFS Permissions

Inspect file ACLs:

```powershell
Get-Acl C:\Data\report.txt
```

Inspect directory permissions:

```powershell
Get-Acl C:\Data
```

Display effective permissions using the Windows security interface or suitable administrative tools.

Review:

* NTFS permissions.
* Share permissions.
* User group membership.
* Explicit deny entries.
* Inherited permissions.
* Service account identity.

When accessing a network share, both share permissions and NTFS permissions can affect the effective access granted.

# 🗁 Encryption Key Permission Problems

### 🖆 Why Encryption Permissions Matter

Cloud storage encryption protects stored data using encryption keys.

An identity may have permission to access a storage resource but still be unable to read or write data because it lacks permission to use the associated encryption key.

Typical operations include:

* Encrypt.
* Decrypt.
* Generate data keys.
* Re-encrypt.
* Describe key metadata.

### 🖆 AWS KMS Troubleshooting

Inspect key metadata:

```bash
aws kms describe-key \
  --key-id KEY_ID
```

Inspect key policy:

```bash
aws kms get-key-policy \
  --key-id KEY_ID \
  --policy-name default
```

Common KMS permissions include:

| Permission | Purpose |
|---|---|
| `kms:DescribeKey` | Inspect key metadata |
| `kms:Encrypt` | Encrypt data |
| `kms:Decrypt` | Decrypt data |
| `kms:GenerateDataKey` | Generate data encryption keys |
| `kms:ReEncrypt*` | Re-encrypt data |

For encrypted EBS volumes, verify that the relevant identity and AWS service integration have the required key permissions for the operation being performed.

### 🖆 Azure Key Vault Troubleshooting

Inspect the key:

```bash
az keyvault key show \
  --vault-name my-key-vault \
  --name storage-key
```

Inspect Key Vault role assignments:

```bash
az role assignment list \
  --scope /subscriptions/SUBSCRIPTION_ID/resourceGroups/my-resource-group/providers/Microsoft.KeyVault/vaults/my-key-vault \
  --output table
```

Verify:

* Key availability.
* Key status.
* Key expiration.
* Identity permissions.
* Key Vault access configuration.
* Network access restrictions.
* Managed disk encryption integration.

### 🖆 Google Cloud KMS Troubleshooting

Inspect key metadata:

```bash
gcloud kms keys describe storage-key \
  --keyring=storage-keyring \
  --location=asia-south1 \
  --key-project=KEY_PROJECT
```

Inspect IAM policy:

```bash
gcloud kms keys get-iam-policy storage-key \
  --keyring=storage-keyring \
  --location=asia-south1 \
  --key-project=KEY_PROJECT
```

Verify that the workload or service agent has the necessary cryptographic permissions.

# 🗁 Cross-Account and Cross-Project Access

### 🖆 Cross-Account Storage Access

Cross-account access allows an identity from one account to access storage resources owned by another account.

Common failure causes:

* Missing role trust relationship.
* Missing identity permissions.
* Missing resource policy.
* Incorrect account identifier.
* Explicit deny.
* Encryption key access restrictions.
* Organization-level restrictions.

### 🖆 AWS Cross-Account S3 Access

A typical cross-account design requires:

1. An IAM identity in the requesting account.
2. Permission to assume a role or access the resource.
3. A trust relationship when role assumption is used.
4. Appropriate permissions in the destination account.
5. Bucket and encryption key permissions where applicable.

Inspect role trust policy:

```bash
aws iam get-role \
  --role-name cross-account-storage-role
```

Assume the role:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/cross-account-storage-role \
  --role-session-name storage-troubleshooting
```

### 🖆 Azure Cross-Subscription Access

Verify:

* Correct tenant.
* Correct subscription.
* Identity availability.
* Resource scope.
* Role assignment.
* Resource-level restrictions.

Show active subscription:

```bash
az account show
```

List available subscriptions:

```bash
az account list --output table
```

### 🖆 Google Cloud Cross-Project Access

Verify:

* Requesting service account.
* Resource project.
* Bucket-level IAM.
* Project-level IAM.
* Organization policies.
* Encryption key permissions.

Inspect the bucket IAM policy:

```bash
gcloud storage buckets get-iam-policy \
  gs://destination-bucket
```

# 🗁 Network-Based Storage Access Restrictions

### 🖆 Network Restrictions

Storage access may be restricted by:

* VPC or virtual network configuration.
* Private endpoints.
* Firewall rules.
* Security groups.
* Network ACLs.
* IP allowlists.
* Private DNS.
* Service endpoints.
* Provider-specific storage firewalls.

A permission policy may be correct while the request is rejected because it originates from an unauthorized network.

### 🖆 Diagnose Network Restrictions

Test DNS resolution:

```bash
nslookup storage.example.com
```

Test HTTPS connectivity:

```bash
curl -I https://storage.example.com
```

Test TCP connectivity:

```bash
nc -vz storage.example.com 443
```

Inspect routes:

```bash
ip route
```

For Windows:

```powershell
Test-NetConnection storage.example.com -Port 443
```

Review the storage resource's network access configuration alongside the client network path.

# 🗁 Permission Auditing and Troubleshooting

### 🖆 Audit Storage Access

A storage access audit should identify:

* Who can access each resource.
* Which operations are permitted.
* Which identities have administrative access.
* Whether public access is enabled.
* Whether cross-account access exists.
* Whether encryption keys are appropriately protected.
* Whether unused permissions can be removed.

### 🖆 AWS Access Analysis

AWS IAM Access Analyzer can help identify external access to supported resources.

List analyzers:

```bash
aws accessanalyzer list-analyzers
```

Inspect findings:

```bash
aws accessanalyzer list-findings \
  --analyzer-arn ANALYZER_ARN
```

Use CloudTrail to investigate denied API operations and determine which principal attempted the operation.

### 🖆 Azure Access Analysis

Use Azure access reviews and role assignment inspection to investigate excessive or unexpected access.

Inspect role assignments:

```bash
az role assignment list \
  --all \
  --output table
```

Use Azure Activity Logs to investigate management-plane operations. Use appropriate data-plane diagnostic logs for storage access investigations.

### 🖆 Google Cloud Access Analysis

Use IAM Policy Troubleshooter to investigate whether a principal has a particular permission on a resource.

Inspect IAM policies:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Cloud Audit Logs can help identify the principal, method, resource, and authorization outcome for supported operations.

# 🗁 Least-Privilege Permission Design

### 🖆 Least-Privilege Principles

Follow these practices:

* Grant only required actions.
* Restrict permissions to specific resources.
* Prefer workload identities over static credentials.
* Avoid shared administrative accounts.
* Separate read and write access.
* Restrict deletion privileges.
* Use dedicated identities for applications.
* Review cross-account access.
* Protect encryption keys independently.
* Audit permission changes regularly.

### 🖆 Permission Separation

Example application access design:

| Identity | Storage Permission |
|---|---|
| Application API | Read and write application objects |
| Reporting service | Read-only access |
| Backup service | Backup and snapshot operations |
| Storage administrator | Storage configuration management |
| Auditor | Read-only configuration and audit access |

### 🖆 Permission Troubleshooting Decision Tree

```mermaid
flowchart TD
    START[Storage Access Failure]
    IDENTITY[Is the Correct Identity Used?]
    AUTH[Does Authentication Succeed?]
    RESOURCE[Is the Resource Correct?]
    ACTION[Is the Required Action Granted?]
    POLICY[Does a Policy Deny Access?]
    KEY[Is Encryption Key Access Granted?]
    NETWORK[Are Network Restrictions Satisfied?]
    OS[Are Filesystem Permissions Correct?]
    FIX[Apply Least-Privilege Correction]
    VERIFY[Retest Access]

    START --> IDENTITY
    IDENTITY --> AUTH
    AUTH --> RESOURCE
    RESOURCE --> ACTION
    ACTION --> POLICY
    POLICY --> KEY
    KEY --> NETWORK
    NETWORK --> OS
    OS --> FIX
    FIX --> VERIFY
```

# 🗁 Practical Labs

### 🖆 Lab: Troubleshoot AWS S3 Access Denied

Tasks:

* Create a test S3 bucket.
* Create an IAM role for an application.
* Grant object read permission.
* Attempt to list the bucket.
* Investigate the access-denied response.
* Identify the missing permission.
* Add only the required listing permission.
* Verify successful access.

Deliverables:

* IAM policy.
* Bucket policy.
* Initial error.
* Root cause.
* Corrected configuration.
* Verification output.

### 🖆 Lab: Troubleshoot Linux Filesystem Permissions

Tasks:

* Create a test directory.
* Create two Linux users.
* Assign directory ownership to one user.
* Configure group permissions.
* Attempt access from the second user.
* Inspect permission bits.
* Inspect ACLs.
* Apply a suitable permission correction.
* Verify access.

Deliverables:

* Ownership configuration.
* Permission configuration.
* ACL output.
* Access test results.

### 🖆 Lab: Investigate Encryption Key Access

Tasks:

* Create a test encrypted storage resource.
* Configure an application identity.
* Restrict its encryption key permissions.
* Attempt the relevant storage operation.
* Inspect the authorization failure.
* Review the encryption key policy.
* Grant the minimum required permission.
* Retest the operation.

Deliverables:

* Key configuration.
* Identity policy.
* Key policy.
* Error evidence.
* Corrective action.
* Verification results.

### 🖆 Lab: Configure Cross-Account Storage Access

Tasks:

* Create two test cloud accounts or projects.
* Configure a storage resource in the destination.
* Create a requesting identity.
* Configure the required trust and resource permissions.
* Attempt access.
* Investigate authorization failures.
* Apply the missing permissions.
* Verify access from the requesting environment.

Deliverables:

* Identity configuration.
* Trust configuration.
* Resource policy.
* Access test.
* Security review.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between authentication and authorization?
2. What is an IAM identity policy?
3. What is a resource-based policy?
4. Why can an application receive AccessDenied even when its credentials are valid?
5. What is the difference between AWS `s3:ListBucket` and `s3:GetObject`?
6. Why does Azure Reader not automatically grant blob data access?
7. What is the purpose of Google Cloud Storage Object Viewer?
8. Which permissions are commonly required to attach an EBS volume?
9. Why can filesystem access fail even when cloud IAM permissions are correct?
10. What do Linux user, group, and other permissions represent?
11. What is the purpose of `getfacl`?
12. Why can SELinux deny access when normal file permissions appear correct?
13. What is the relationship between encrypted storage and encryption key permissions?
14. What is a trust policy in AWS IAM?
15. Why can cross-account access fail even when the destination bucket policy allows access?
16. What is the difference between management-plane and data-plane permissions?
17. How can network restrictions cause storage access failures?
18. What information can CloudTrail provide during an AWS permission investigation?
19. What is least privilege?
20. Why should storage permission changes be tested after remediation?

### 🖆 Practical Assignment

Create a storage permission troubleshooting runbook for a cloud environment.

Include:

* Identity verification procedures.
* IAM policy investigation.
* Object storage authorization.
* Block storage attachment permissions.
* Filesystem ownership and ACL checks.
* Encryption key authorization.
* Cross-account access.
* Network restrictions.
* Audit log investigation.
* Least-privilege remediation.
* Access verification.

For each failure scenario, document:

* Requesting principal.
* Target resource.
* Requested operation.
* Expected permission.
* Actual authorization result.
* Relevant policy or configuration.
* Root cause.
* Corrective action.
* Verification evidence.

# 🗁 Summary

Cloud storage permission failures can occur at multiple authorization layers. A valid identity does not guarantee access to a resource because IAM policies, resource policies, network restrictions, filesystem permissions, and encryption key policies may independently restrict operations.

Effective troubleshooting begins by identifying the requesting principal, target resource, and exact operation. Inspect the applicable policies and audit logs, correct the smallest required permission gap, and verify the result.

Least-privilege access, workload identities, regular audits, and encryption key governance are essential for maintaining secure cloud storage environments.

# Cloud Storage Encryption

Cloud storage encryption protects stored data from unauthorized disclosure by transforming readable information into ciphertext using cryptographic algorithms.

Cloud environments store sensitive information such as customer records, application files, database backups, financial documents, logs, and business data. Encryption helps protect this information even if storage media, snapshots, backups, or data transfer channels are exposed.

Encryption is a fundamental part of cloud security. It should be implemented alongside identity and access management, network security, key management, auditing, and data protection policies.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain how cloud storage encryption works.
* Understand encryption at rest and encryption in transit.
* Distinguish symmetric and asymmetric encryption.
* Understand envelope encryption and data encryption keys.
* Compare provider-managed and customer-managed encryption keys.
* Work with AWS KMS, Google Cloud KMS, and Azure Key Vault.
* Apply encryption to object, block, file, and backup storage.
* Understand key rotation, revocation, and recovery.
* Design a secure cloud storage encryption strategy.

# 🗁 What Is Cloud Storage Encryption?

Cloud storage encryption converts plaintext data into ciphertext using a cryptographic algorithm and an encryption key.

* **Plaintext:** Original readable information.
* **Ciphertext:** Encrypted information that cannot be meaningfully read without the required key.
* **Encryption algorithm:** Mathematical procedure used to transform plaintext into ciphertext.
* **Encryption key:** Secret or cryptographic material used by the algorithm.
* **Decryption:** The process of converting ciphertext back into plaintext.

A simplified encryption process:

```mermaid
flowchart TD
    A[Original Data] --> B[Encryption Algorithm]
    C[Encryption Key] --> B
    B --> D[Encrypted Data]
    D --> E[Cloud Storage]
    E --> F[Authorized Retrieval]
    F --> G[Decryption]
    H[Authorized Key Access] --> G
    G --> I[Original Data]
```

Without the appropriate key, encrypted data should remain unreadable to unauthorized parties, assuming the cryptographic implementation and key management are secure.

# 🗁 Why Cloud Storage Encryption Matters

Cloud storage may contain information that must remain confidential throughout its lifecycle.

Encryption helps protect against:

* Unauthorized access to stored files.
* Exposure of physical storage media.
* Compromised backup copies.
* Unauthorized access to snapshots.
* Interception of data during transfer.
* Accidental disclosure of sensitive datasets.
* Unauthorized access by parties who obtain storage objects.
* Data exposure resulting from infrastructure compromise.

Encryption also supports security governance and regulatory requirements.

However, encryption does not replace access control. An attacker who obtains authorized access to an application or encryption service may still be able to retrieve plaintext data.

# 🗁 Types of Cloud Storage Encryption

Cloud storage encryption is commonly divided into two major categories.

**Encryption at rest**

Protects data while it is stored on cloud infrastructure.

Examples:

* Object storage encryption.
* Block volume encryption.
* File system encryption.
* Database storage encryption.
* Snapshot encryption.
* Backup encryption.

**Encryption in transit**

Protects data while it moves between systems.

Examples:

* Application-to-storage communication over HTTPS.
* Secure file transfers.
* TLS-protected API requests.
* Encrypted connections between application servers and databases.

A secure cloud architecture generally requires both.

# 🗁 Encryption at Rest

Encryption at rest protects data stored on persistent storage infrastructure.

The cloud provider or storage service encrypts data before writing it to the underlying storage system.

A typical architecture:

```mermaid
flowchart TD
    A[Application] --> B[Storage Service]
    B --> C[Encryption Layer]
    D[Encryption Key] --> C
    C --> E[Encrypted Storage]
    E --> F[Persistent Storage Infrastructure]
    G[Authorized Decryption Request] --> C
    C --> H[Application Receives Plaintext]
```

Encryption at rest can protect:

* Object storage buckets.
* Virtual machine disks.
* Managed database volumes.
* Shared file systems.
* Snapshots.
* Backup repositories.

The exact encryption behavior depends on the storage service and its configuration.

# 🗁 Encryption in Transit

Encryption in transit protects information while it travels through a network.

TLS is commonly used to protect communication between applications and cloud services.

Example HTTPS request:

```bash
curl https://storage.example.com/files/report.pdf
```

The HTTPS connection uses TLS to protect the communication channel.

A typical architecture:

```mermaid
flowchart LR
    A[Application] --> B[TLS Encryption]
    B --> C[Network]
    C --> D[TLS Decryption]
    D --> E[Cloud Storage API]
```

Recommended practices:

* Use HTTPS for cloud storage APIs.
* Require secure transport where supported.
* Avoid transmitting encryption keys in URLs.
* Validate TLS certificates.
* Use modern TLS configurations.
* Avoid insecure protocols.
* Protect internal service-to-service communication.

Encryption in transit does not automatically encrypt data after it reaches the destination service. Encryption at rest addresses that separate requirement.

# 🗁 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

```mermaid
flowchart LR
    A[Plaintext] --> B[Encryption]
    C[Secret Key] --> B
    B --> D[Ciphertext]
    D --> E[Decryption]
    C --> E
    E --> F[Plaintext]
```

AES is a widely used symmetric encryption algorithm.

Common AES key sizes include:

* AES-128.
* AES-192.
* AES-256.

**Advantages**

* Efficient for large amounts of data.
* Suitable for storage encryption.
* Relatively fast.
* Widely supported by cloud services.

**Challenges**

* The secret key must be protected.
* Authorized systems need access to the key.
* Key distribution and lifecycle management require careful design.

Cloud storage services commonly use symmetric encryption for the actual data encryption process.

# 🗁 Asymmetric Encryption

Asymmetric encryption uses a mathematically related public key and private key.

* Public key: Can be shared with other parties.
* Private key: Must remain protected.

A simplified encryption workflow:

```mermaid
flowchart TD
    A[Plaintext] --> B[Encrypt]
    C[Public Key] --> B
    B --> D[Ciphertext]
    D --> E[Decrypt]
    F[Private Key] --> E
    E --> G[Plaintext]
```

Asymmetric cryptography is useful for key exchange, digital signatures, and certain encryption workflows.

It is generally less efficient than symmetric encryption for encrypting large datasets.

In cloud storage systems, asymmetric cryptography may protect or exchange symmetric encryption keys rather than directly encrypting entire objects.

# 🗁 Envelope Encryption

Envelope encryption is a widely used approach for protecting large amounts of cloud data.

It combines symmetric data encryption with centralized key management.

The main components are:

* **Data Encryption Key (DEK):** Encrypts the actual data.
* **Key Encryption Key (KEK):** Protects the DEK.
* **Key Management Service (KMS):** Manages or controls access to the KEK.

The process:

1. A data encryption key is generated.
2. The application encrypts data using the DEK.
3. The DEK is encrypted using a KEK.
4. The encrypted data and encrypted DEK are stored.
5. An authorized application requests access to decrypt the DEK.
6. The DEK decrypts the stored data.

```mermaid
flowchart TD
    A[Original Data] --> B[Encrypt Data]
    C[Data Encryption Key] --> B
    B --> D[Encrypted Data]
    C --> E[Encrypt Data Key]
    F[Key Encryption Key] --> E
    E --> G[Encrypted Data Key]
    D --> H[Cloud Storage]
    G --> H
    H --> I[Authorized Retrieval]
    I --> J[Decrypt Data Key]
    F --> J
    J --> K[Recovered Data Encryption Key]
    K --> L[Decrypt Data]
    D --> L
    L --> M[Original Data]
```

The storage service can retain encrypted data and an encrypted DEK without exposing the plaintext DEK.

The KEK remains protected by the key management system.

# 🗁 Data Encryption Key and Key Encryption Key

| Component | Responsibility |
|---|---|
| DEK | Encrypts and decrypts application data |
| KEK | Protects the DEK |
| KMS | Controls key lifecycle and access |
| Encrypted DEK | Allows the DEK to be stored without exposing its plaintext form |
| Ciphertext | Encrypted application data |

A major advantage of envelope encryption is that the application can encrypt large files locally without sending all file contents through the key management service.

The KMS typically protects the smaller data key rather than performing bulk data encryption itself.

# 🗁 Cloud Key Management

Key management is the process of creating, storing, protecting, rotating, using, and retiring cryptographic keys.

Cloud providers offer managed key management services.

| Provider | Key management service |
|---|---|
| AWS | AWS Key Management Service (KMS) |
| Google Cloud | Cloud Key Management Service |
| Microsoft Azure | Azure Key Vault |

Key management services commonly support:

* Key creation.
* Key storage.
* Encryption and decryption operations.
* Access policies.
* Key rotation.
* Audit logging.
* Key disabling.
* Key deletion scheduling.
* Integration with cloud storage services.

A KMS centralizes key governance and reduces the need to manage cryptographic keys manually.

# 🗁 Provider-Managed Encryption

Provider-managed encryption uses encryption keys managed by the cloud provider or storage service.

The provider handles much of the key management complexity.

Characteristics:

* Simple configuration.
* Minimal operational overhead.
* Automatic integration with storage services.
* Provider-managed key lifecycle.
* Suitable for many standard workloads.

For example, Amazon S3 encrypts new uploads with server-side encryption by default using SSE-S3 unless another encryption configuration is selected.

Provider-managed encryption is a practical default for many applications.

# 🗁 Customer-Managed Encryption Keys

Customer-managed keys give organizations greater control over key administration and usage.

The customer controls permissions and key policies through the cloud provider's key management service.

Benefits include:

* Centralized key administration.
* Fine-grained access control.
* Audit visibility.
* Control over key disabling.
* Configurable rotation.
* Separation of storage administration and key administration.

Customer-managed keys are useful when organizations require stronger governance or control over cryptographic operations.

However, they introduce additional operational responsibilities.

For example, disabling or deleting a required key can make encrypted data inaccessible.

# 🗁 AWS Storage Encryption

AWS provides encryption capabilities across several storage services.

**Amazon S3**

Common server-side encryption options include:

* SSE-S3: S3-managed encryption keys.
* SSE-KMS: AWS KMS keys.
* DSSE-KMS: Dual-layer server-side encryption with AWS KMS.

S3 also supports client-side encryption architectures where the application encrypts data before uploading it.

Upload an object using SSE-S3:

```bash
aws s3 cp report.pdf \
  s3://my-secure-bucket/report.pdf \
  --sse AES256
```

Upload using an AWS KMS key:

```bash
aws s3 cp report.pdf \
  s3://my-secure-bucket/report.pdf \
  --sse aws:kms \
  --sse-kms-key-id alias/my-storage-key
```

Inspect object encryption settings:

```bash
aws s3api head-object \
  --bucket my-secure-bucket \
  --key report.pdf
```

**Amazon EBS**

EBS encryption protects supported volume data, snapshots, and data transferred between an EC2 instance and its attached encrypted volume.

Create an encrypted EBS volume:

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 20 \
  --volume-type gp3 \
  --encrypted
```

Use a specific KMS key:

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 20 \
  --volume-type gp3 \
  --encrypted \
  --kms-key-id alias/my-ebs-key
```

**Amazon EFS**

Amazon EFS supports encryption at rest and encryption in transit.

Encryption at rest can be configured when creating a file system. Encryption in transit can be used through the EFS mount helper with TLS.

Example:

```bash
sudo mount -t efs \
  -o tls \
  fs-12345678:/ \
  /mnt/efs
```

# 🗁 Google Cloud Storage Encryption

Google Cloud Storage supports several encryption approaches.

**Google-managed encryption keys**

Google manages encryption keys automatically for supported storage operations.

**Customer-managed encryption keys**

Cloud KMS keys allow customers to control key policies and lifecycle.

**Customer-supplied encryption keys**

Customer-supplied keys allow applications to provide encryption key material for supported object operations. These keys require careful handling because Google does not retain the supplied key for the customer.

Upload an object using a Cloud KMS key:

```bash
gcloud storage cp report.pdf \
  gs://my-secure-bucket/report.pdf \
  --encryption-key=projects/PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY_NAME
```

The identity performing the upload must have the required permissions to use the KMS key.

Inspect object metadata:

```bash
gcloud storage objects describe \
  gs://my-secure-bucket/report.pdf
```

Cloud Storage encryption settings can also be configured at the bucket level using supported default encryption configurations.

# 🗁 Azure Storage Encryption

Azure Storage provides encryption at rest for supported storage services.

Azure Storage encryption uses Microsoft-managed keys by default for many storage scenarios.

Customer-managed keys can be integrated through Azure Key Vault or Managed HSM for supported configurations.

**Azure Blob Storage**

Storage encryption protects blob data at rest.

**Azure Managed Disks**

Managed disk encryption protects virtual machine disk data.

**Azure Files**

Azure Files supports encryption at rest and secure transport through supported protocols and configurations.

Inspect a storage account's encryption configuration:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group my-resource-group \
  --query encryption
```

Configure a storage account to use a customer-managed key through the supported Azure Storage and Key Vault integration.

The identity used by the storage account must have the required key permissions.

# 🗁 Storage Encryption Comparison

| Feature | AWS | Google Cloud | Azure |
|---|---|---|---|
| Default managed encryption | SSE-S3 for new S3 uploads | Google-managed encryption | Microsoft-managed encryption |
| Customer-managed keys | AWS KMS | Cloud KMS | Azure Key Vault / Managed HSM |
| Object storage | Amazon S3 | Cloud Storage | Blob Storage |
| Block storage | Amazon EBS | Persistent Disk / Hyperdisk | Managed Disks |
| File storage | Amazon EFS | Filestore | Azure Files |
| Key audit | AWS CloudTrail | Cloud Audit Logs | Azure Monitor / diagnostic logging |

Exact capabilities vary by storage service, key type, region, and configuration.

# 🗁 Client-Side Encryption

Client-side encryption means the application encrypts data before sending it to cloud storage.

The storage provider receives ciphertext rather than plaintext application data.

```mermaid
flowchart TD
    A[Application Data] --> B[Client-Side Encryption]
    C[Application-Controlled Key] --> B
    B --> D[Ciphertext]
    D --> E[Cloud Storage]
    E --> F[Authorized Download]
    F --> G[Client-Side Decryption]
    C --> G
    G --> H[Original Data]
```

Advantages:

* Greater control over plaintext exposure.
* Encryption can occur before data reaches the provider.
* Useful for end-to-end confidentiality requirements.
* Can support independent key management.

Challenges:

* Application complexity.
* Key distribution.
* Key recovery.
* Rotation and migration.
* Search and processing limitations.
* Secure handling of plaintext in memory.

Client-side encryption is particularly useful when the organization wants to control access to plaintext independently of the cloud storage provider.

# 🗁 Server-Side vs Client-Side Encryption

| Feature | Server-side encryption | Client-side encryption |
|---|---|---|
| Encryption location | Storage service | Application or client |
| Key management | Provider or integrated KMS | Application or customer-controlled system |
| Application complexity | Usually lower | Usually higher |
| Provider receives plaintext | May process plaintext before encryption | Receives ciphertext |
| Operational responsibility | Mostly provider-managed | Mostly customer-managed |
| Typical use | General cloud storage protection | Stronger application-controlled confidentiality |

The choice depends on the threat model, compliance requirements, application architecture, and operational capabilities.

# 🗁 Key Rotation

Key rotation replaces an encryption key with a new key version or key material according to a defined policy.

Reasons to rotate keys include:

* Security policy requirements.
* Cryptographic lifecycle management.
* Suspected key exposure.
* Regulatory requirements.
* Organizational governance.

Key rotation does not always require re-encrypting every stored object.

With envelope encryption, a system may re-encrypt the DEK under a new KEK while leaving the encrypted data unchanged.

However, the exact behavior depends on the KMS and storage service.

A simplified rotation workflow:

```mermaid
flowchart TD
    A[Existing Encryption Key] --> B[Create New Key Version]
    B --> C[Use New Key for New Operations]
    C --> D[Preserve Old Key for Existing Data]
    D --> E[Rewrap or Re-encrypt When Required]
    E --> F[Validate Data Decryption]
    F --> G[Retire Old Key When Safe]
```

Before disabling or deleting an old key, verify that no retained data still depends on it.

# 🗁 Key Access Control

Encryption is only as strong as the protection surrounding its keys.

Key access should follow the principle of least privilege.

Examples of key permissions include:

* Create key.
* Encrypt data.
* Decrypt data.
* Generate data keys.
* Rotate key material.
* Disable key.
* Enable key.
* Schedule key deletion.
* Change key policies.

Not every application needs all these permissions.

For example, an application that only encrypts new objects may not need administrative permissions to rotate or delete keys.

Separate application permissions from key administration permissions.

# 🗁 Key Revocation and Deletion

Disabling or deleting a key can prevent encrypted data from being decrypted.

Key revocation may be necessary when:

* A key is suspected to be compromised.
* An employee or workload loses authorization.
* An application is retired.
* A security incident requires containment.

However, key deletion is potentially destructive.

Before deleting a key:

1. Identify all resources encrypted with it.
2. Check backups and snapshots.
3. Check archived objects.
4. Check cross-region copies.
5. Check application dependencies.
6. Confirm retention requirements.
7. Validate recovery procedures.
8. Follow the provider's deletion process.

A key that is deleted without a recoverable alternative may permanently destroy access to the associated data.

# 🗁 Encryption for Backups and Snapshots

Backups and snapshots often contain complete copies of production data.

They must receive the same security attention as the original storage.

Recommended controls:

* Encrypt backup repositories.
* Encrypt block storage snapshots.
* Restrict backup decryption permissions.
* Use separate backup administration roles.
* Protect encryption keys independently.
* Use cross-account or separate-project backup isolation.
* Monitor key usage.
* Test restoration using the required keys.

A secure backup architecture:

```mermaid
flowchart TD
    A[Production Data] --> B[Backup Process]
    B --> C[Backup Encryption]
    D[Backup Encryption Key] --> C
    C --> E[Encrypted Backup Repository]
    E --> F[Isolated Backup Account]
    F --> G[Authorized Recovery]
    D --> G
    G --> H[Restored Data]
```

A backup is not useful if its encryption key is unavailable during recovery.

# 🗁 Encryption and Storage Lifecycle

Encryption should remain effective as data moves between storage classes.

Consider:

* Whether the destination storage class supports the configured encryption method.
* Whether lifecycle transitions preserve encryption settings.
* Whether snapshots inherit or require encryption configuration.
* Whether copied objects use the intended KMS key.
* Whether cross-region replication can access the required key.
* Whether archived data remains decryptable throughout retention.

For example, an S3 lifecycle transition changes the storage class of an object. Encryption and key permissions should be evaluated separately from the transition rule.

# 🗁 Cross-Region Encryption

Cloud applications often replicate data across regions for disaster recovery and availability.

Encrypted replication introduces additional key-management requirements.

Important considerations:

* The destination region must support the selected key type.
* The replication identity must have the required source and destination permissions.
* Destination objects may use a different encryption key.
* Key policies must permit the required operations.
* Key availability must be included in disaster recovery planning.

```mermaid
flowchart LR
    A[Primary Region] --> B[Encrypted Storage]
    C[Primary KMS Key] --> B
    B --> D[Replication]
    D --> E[Secondary Region]
    F[Secondary KMS Key] --> E
    E --> G[Encrypted Replica]
```

A replication process can fail even when the destination bucket or storage account is healthy if the required encryption permissions are missing.

# 🗁 Common Encryption Mistakes

**Mistake: Assuming encryption replaces IAM**

Encryption protects data confidentiality, but access control determines which identities can perform operations.

**Mistake: Storing keys alongside plaintext data**

Keys should be protected separately from the data they encrypt.

**Mistake: Giving applications key-administration permissions**

Applications generally need only the cryptographic operations required for their workload.

**Mistake: Deleting old keys too early**

Retained backups, snapshots, and archives may still depend on older key material.

**Mistake: Ignoring encryption in transit**

Encryption at rest does not protect data while it travels through an insecure network.

**Mistake: Forgetting key recovery**

A lost or unavailable key can make important business data inaccessible.

**Mistake: Treating provider-managed and customer-managed keys as identical**

They offer different levels of control, responsibility, and governance.

**Mistake: Failing to monitor key usage**

Unexpected encryption or decryption operations may indicate misconfiguration or suspicious activity.

# 🗁 Best Practices

* Enable encryption at rest for all supported storage services.
* Use TLS for storage communication.
* Prefer modern, well-supported cryptographic algorithms.
* Use envelope encryption for application-managed encryption workflows.
* Store keys in managed key management services.
* Apply least-privilege key permissions.
* Separate key administration from application access.
* Enable key usage auditing.
* Define a key rotation policy.
* Preserve old keys while retained data depends on them.
* Protect backups and snapshots with encryption.
* Test key recovery and data restoration.
* Review cross-region key dependencies.
* Use customer-managed keys when governance requirements justify the additional responsibility.
* Document key ownership, purpose, rotation, and recovery procedures.

# 🗁 Practical Lab: Encrypt an Amazon S3 Object Using AWS KMS

This lab demonstrates how to create a customer-managed KMS key, upload an encrypted object, and inspect its encryption configuration.

**Requirements**

* AWS account.
* AWS CLI installed and configured.
* Permissions to create and use AWS KMS keys.
* Permissions to upload and inspect S3 objects.

**Step 1: Create a KMS key**

```bash
aws kms create-key \
  --description "Encryption key for cloud storage lab"
```

Save the returned key ID.

**Step 2: Create a key alias**

Replace the key ID with the value returned by the previous command.

```bash
aws kms create-alias \
  --alias-name alias/storage-lab-key \
  --target-key-id YOUR_KEY_ID
```

**Step 3: Create a sample file**

```bash
echo "Confidential cloud storage data" > confidential.txt
```

**Step 4: Upload the object using SSE-KMS**

```bash
aws s3 cp confidential.txt \
  s3://my-secure-bucket/confidential.txt \
  --sse aws:kms \
  --sse-kms-key-id alias/storage-lab-key
```

The identity performing the upload needs permission to use the KMS key and write to the S3 bucket.

**Step 5: Inspect object encryption**

```bash
aws s3api head-object \
  --bucket my-secure-bucket \
  --key confidential.txt \
  --query '{Encryption:ServerSideEncryption,KMSKey:SSEKMSKeyId}'
```

Expected result includes:

* Server-side encryption set to `aws:kms`.
* The KMS key identifier used for encryption.

**Step 6: Download the encrypted object**

```bash
aws s3 cp \
  s3://my-secure-bucket/confidential.txt \
  downloaded-confidential.txt
```

S3 performs the server-side decryption when the requesting identity has the required permissions.

**Step 7: Verify the contents**

```bash
cat downloaded-confidential.txt
```

Expected output:

```text
Confidential cloud storage data
```

**Step 8: Review KMS permissions**

Inspect the key policy:

```bash
aws kms get-key-policy \
  --key-id alias/storage-lab-key \
  --policy-name default
```

Review which identities can use or administer the key.

**Step 9: Clean up**

Remove the sample object only if it is no longer required and no retention policy prevents deletion.

```bash
aws s3 rm \
  s3://my-secure-bucket/confidential.txt
```

Key deletion is not required for this lab. If the test key is no longer needed, follow the appropriate KMS key retirement process and account for any objects or backups that still depend on it.

# 🗁 Knowledge Check

1. What is cloud storage encryption?
2. What is the difference between encryption at rest and encryption in transit?
3. How does symmetric encryption differ from asymmetric encryption?
4. What are DEK and KEK?
5. How does envelope encryption work?
6. What is the difference between provider-managed and customer-managed encryption keys?
7. What are AWS KMS, Google Cloud KMS, and Azure Key Vault?
8. Why is key rotation important?
9. What can happen if an encryption key is deleted while archived data still depends on it?
10. Why should backups and snapshots also be encrypted?
11. What is the difference between server-side and client-side encryption?
12. Why should key administration permissions be separated from application permissions?

# 🗁 Summary

Cloud storage encryption protects information stored in cloud infrastructure and data transmitted between systems.

The main concepts include:

* Encryption at rest.
* Encryption in transit.
* Symmetric and asymmetric cryptography.
* Envelope encryption.
* Data encryption keys and key encryption keys.
* Provider-managed and customer-managed encryption.
* Cloud key management services.
* Key rotation and revocation.
* Backup and snapshot encryption.
* Cross-region encryption.

A secure cloud storage architecture combines encryption with strong identity controls, protected key management, audit logging, lifecycle governance, and tested recovery procedures.

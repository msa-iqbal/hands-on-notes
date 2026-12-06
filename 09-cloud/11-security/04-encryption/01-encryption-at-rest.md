# Encryption at Rest

Encryption at rest protects data while it is stored on persistent storage systems such as disks, databases, object storage, file systems, and backups.

It converts readable information (plaintext) into an unreadable form (ciphertext) using cryptographic algorithms and encryption keys.

If an unauthorized person gains access to encrypted storage, the information remains protected as long as the encryption keys and decryption mechanisms are also secured.

Cloud environments commonly provide encryption at rest through managed storage services, database encryption, disk encryption, and cloud key management services.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What encryption at rest means.
* Why stored data requires encryption.
* How symmetric and asymmetric encryption work.
* How encryption algorithms and keys are used.
* The difference between provider-managed and customer-managed keys.
* How envelope encryption works.
* Storage, database, disk, and backup encryption.
* Cloud encryption services across AWS, Azure, and Google Cloud.
* Key rotation and key access control.
* How to implement and verify encryption at rest.

# 🗁 What Is Encryption at Rest?

Encryption at rest is the process of protecting stored data by transforming plaintext into ciphertext.

The process uses a cryptographic algorithm and an encryption key.

```mermaid id="9m4y2f"
flowchart LR
    Plaintext[Readable Data]
    Encrypt[Encryption Algorithm]
    Key[Encryption Key]
    Ciphertext[Encrypted Data]

    Plaintext --> Encrypt
    Key --> Encrypt
    Encrypt --> Ciphertext
```

Example:

```text
Plaintext:
Customer account information

Encryption:
AES-256 with a protected encryption key

Ciphertext:
Encrypted binary data
```

The ciphertext should not reveal the original information without the appropriate decryption key.

# 🗁 Why Encryption at Rest Matters

**Protect sensitive information**

Encryption helps protect customer records, financial information, credentials, and business documents.

**Reduce storage exposure**

If storage media or an encrypted storage snapshot is accessed without authorization, encryption can prevent straightforward access to the underlying data.

**Support compliance requirements**

Many security standards and regulatory frameworks require or recommend encryption for sensitive information.

**Protect backups**

Encrypted backups help prevent unauthorized disclosure when backup files are copied, transferred, or stored separately.

**Reduce infrastructure risks**

Encryption can reduce the impact of certain storage-level security incidents.

**Support secure data handling**

Encryption provides an important layer of defense alongside access control, monitoring, and secure key management.

# 🗁 Data at Rest Examples

Data at rest exists in many forms.

| Storage Type | Example |
|---|---|
| Object storage | S3 buckets, Azure Blob Storage, Cloud Storage |
| Block storage | Virtual machine disks |
| File storage | Managed network file systems |
| Databases | PostgreSQL, MySQL, SQL Server |
| Data warehouses | BigQuery and cloud analytics platforms |
| Backups | Database snapshots and backup archives |
| Logs | Application and infrastructure logs |
| Archives | Long-term document storage |

Encryption requirements should cover production data and relevant copies such as snapshots, replicas, exports, and backups.

# 🗁 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

```mermaid id="w9p5kz"
flowchart LR
    Plaintext[Plaintext]
    Encrypt[Encryption]
    Ciphertext[Ciphertext]
    Decrypt[Decryption]
    Output[Original Plaintext]
    Key[Shared Secret Key]

    Plaintext --> Encrypt
    Key --> Encrypt
    Encrypt --> Ciphertext
    Ciphertext --> Decrypt
    Key --> Decrypt
    Decrypt --> Output
```

Common symmetric encryption algorithms include:

* AES.
* ChaCha20.

AES supports key sizes of 128, 192, and 256 bits.

AES-GCM is an authenticated encryption mode that provides confidentiality and integrity protection.

Symmetric encryption is widely used for encrypting large amounts of stored data because it is efficient.

# 🗁 Asymmetric Encryption

Asymmetric cryptography uses a public key and a private key.

The two keys are mathematically related but serve different roles.

Typical uses include:

* Key exchange.
* Digital signatures.
* Identity verification.
* Key wrapping.
* Secure communication protocols.

```mermaid id="s9w4vp"
flowchart TD
    Data[Data or Data Encryption Key]
    Public[Public Key]
    Private[Private Key]
    Encrypt[Encrypt or Wrap]
    Ciphertext[Encrypted Key Material]
    Decrypt[Decrypt or Unwrap]

    Data --> Encrypt
    Public --> Encrypt
    Encrypt --> Ciphertext
    Ciphertext --> Decrypt
    Private --> Decrypt
```

Asymmetric cryptography is generally not used to encrypt large storage datasets directly. It is commonly used to protect symmetric encryption keys.

# 🗁 Encryption Algorithm Comparison

| Algorithm | Type | Common Use |
|---|---|---|
| AES-128 | Symmetric | Data encryption |
| AES-256 | Symmetric | Data encryption |
| ChaCha20 | Symmetric | Data encryption |
| RSA | Asymmetric | Key transport and digital signatures |
| Elliptic Curve Cryptography | Asymmetric | Key agreement and digital signatures |

For new storage encryption designs, use well-established authenticated encryption schemes and appropriately managed keys.

# 🗁 Encryption Key

An encryption key is a value used by a cryptographic algorithm to encrypt or decrypt data.

Key security is essential because access to the relevant key can provide access to the encrypted information.

Important key management requirements include:

* Secure generation.
* Protected storage.
* Restricted access.
* Rotation where appropriate.
* Usage monitoring.
* Backup and recovery planning.
* Revocation and destruction procedures.

Encryption without secure key management provides incomplete protection.

# 🗁 Encryption at Rest Architecture

A typical cloud storage encryption architecture contains:

* Application or storage service.
* Data encryption process.
* Data encryption key.
* Key encryption key.
* Key management service.
* Encrypted storage.

```mermaid id="8d6v2p"
flowchart TD
    Application[Application]
    StorageService[Cloud Storage Service]
    DEK[Data Encryption Key]
    KMS[Key Management Service]
    KEK[Key Encryption Key]
    Ciphertext[Encrypted Stored Data]
    WrappedKey[Encrypted Data Key]

    Application --> StorageService
    StorageService --> DEK
    DEK --> Ciphertext
    KMS --> KEK
    KEK --> WrappedKey
    DEK --> WrappedKey
    Ciphertext --> Storage[(Encrypted Storage)]
    WrappedKey --> Storage
```

The actual implementation depends on the cloud provider and storage service.

# 🗁 Envelope Encryption

Envelope encryption is a common approach used by cloud providers and enterprise systems.

It uses two levels of encryption:

**Data Encryption Key (DEK)**

Encrypts the actual data.

**Key Encryption Key (KEK)**

Protects the DEK.

The DEK is used for data encryption, while the KEK encrypts or wraps the DEK.

This reduces the need to use a centralized key management service for every individual data block.

# 🗁 Envelope Encryption Workflow

```mermaid id="3v8h7c"
sequenceDiagram
    participant App as Application
    participant KMS as Key Management Service
    participant Storage as Cloud Storage

    App->>KMS: Request data key
    KMS-->>App: Plaintext DEK and encrypted DEK
    App->>App: Encrypt data using plaintext DEK
    App->>App: Discard plaintext DEK
    App->>Storage: Store ciphertext and encrypted DEK
    Storage-->>App: Stored successfully

    App->>Storage: Retrieve encrypted data and encrypted DEK
    Storage-->>App: Return ciphertext and encrypted DEK
    App->>KMS: Request DEK decryption
    KMS-->>App: Return plaintext DEK
    App->>App: Decrypt data
```

The plaintext DEK should be protected in memory and discarded when it is no longer needed.

# 🗁 Provider-Managed Encryption Keys

Provider-managed keys are created and managed by the cloud provider or service.

Typical characteristics:

* Simplified configuration.
* Provider-managed key lifecycle.
* Reduced administrative overhead.
* Limited customer control over key operations compared with customer-managed keys.

Provider-managed encryption may be suitable when standard storage encryption meets the organization's requirements.

# 🗁 Customer-Managed Encryption Keys

Customer-managed keys provide greater control over key configuration and administration.

Depending on the service, capabilities may include:

* Key creation.
* Access policy configuration.
* Rotation.
* Usage auditing.
* Key disabling.
* Key revocation.
* Key deletion scheduling.

Customer-managed keys are useful when organizations need stronger control over encryption policies, separation of duties, or compliance requirements.

However, customers must manage key availability and lifecycle carefully. Disabling or deleting a required key can make encrypted data inaccessible.

# 🗁 Key Management Services

Cloud providers offer dedicated key management services.

| Provider | Service |
|---|---|
| AWS | AWS Key Management Service (KMS) |
| Microsoft Azure | Azure Key Vault |
| Google Cloud | Cloud Key Management Service |

These services provide controlled access to cryptographic keys and related operations.

Hardware security modules (HSMs) may also be used when stronger hardware-backed key protection is required.

# 🗁 Encryption at Rest vs Encryption in Transit

| Feature | Encryption at Rest | Encryption in Transit |
|---|---|---|
| Protection | Stored data | Data moving between systems |
| Common technologies | AES, storage encryption | TLS, IPsec, SSH |
| Typical location | Disks, databases, object storage | Networks and connections |
| Main risk addressed | Unauthorized storage access | Network interception |
| Key requirement | Storage encryption keys | Session and certificate keys |

A complete data protection strategy requires both forms of encryption where appropriate.

# 🗁 Disk Encryption

Disk encryption protects data stored on block devices.

Common examples include:

* AWS EBS encryption.
* Azure Managed Disk encryption.
* Google Cloud Persistent Disk encryption.

Disk encryption can protect data when disks are detached, copied, or accessed outside their intended environment.

However, disk encryption does not replace operating system security, access control, or application-level authorization.

# 🗁 Database Encryption

Databases may use storage-level or database-specific encryption mechanisms.

Examples include:

* Transparent Data Encryption (TDE).
* Managed database storage encryption.
* Encrypted database backups.
* Application-level field encryption.

Database encryption can protect data files, logs, and backups according to the database engine and service implementation.

For highly sensitive fields, application-level encryption may be appropriate when the application must control how specific values are encrypted and decrypted.

# 🗁 Object Storage Encryption

Object storage services commonly support server-side encryption.

Examples:

* Amazon S3 server-side encryption.
* Azure Storage encryption.
* Google Cloud Storage encryption.

Common encryption models include:

**Provider-managed encryption**

The provider manages the encryption keys and storage encryption process.

**Customer-managed key encryption**

The customer controls a key through an integrated key management service.

**Client-side encryption**

The application encrypts information before sending it to the storage service.

Client-side encryption provides greater control over the plaintext and encryption keys but increases application complexity and key management responsibilities.

# 🗁 Backup Encryption

Backups frequently contain complete copies of production data and must receive appropriate protection.

Backup encryption should cover:

* Database backups.
* Disk snapshots.
* Object storage backups.
* File system backups.
* Cross-region backup copies.
* Long-term archives.

Recommended practices:

* Enable encryption for backup resources.
* Use appropriate key access policies.
* Restrict backup administrators.
* Protect backup deletion operations.
* Monitor key and backup activity.
* Test restoration with the required keys.
* Preserve key availability throughout the backup retention period.

# 🗁 Application-Level Encryption

Application-level encryption encrypts selected data inside the application before storing it.

It is useful when specific fields require protection beyond standard storage encryption.

Example use cases:

* National identification numbers.
* Financial account references.
* Highly sensitive customer fields.
* Application-specific confidential information.

Application-level encryption requires careful management of:

* Key access.
* Nonce or initialization vector generation.
* Authentication tags.
* Ciphertext storage formats.
* Key rotation.
* Data migration.
* Search and indexing limitations.

Avoid designing custom cryptographic algorithms. Use established cryptographic libraries and authenticated encryption modes.

# 🗁 Example: AES-256-GCM Encryption with Python

The following example demonstrates authenticated encryption using the `cryptography` library.

Install the package:

```bash
pip install cryptography
```

Encryption example:

```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)
aesgcm = AESGCM(key)

nonce = os.urandom(12)
plaintext = b"Confidential customer information"

ciphertext = aesgcm.encrypt(
    nonce,
    plaintext,
    None
)

print("Encrypted:", ciphertext.hex())
```

Decryption example:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

aesgcm = AESGCM(key)

decrypted = aesgcm.decrypt(
    nonce,
    ciphertext,
    None
)

print("Decrypted:", decrypted.decode())
```

Important implementation details:

* Never reuse a nonce with the same AES-GCM key.
* Protect the key independently from the encrypted data.
* Store the nonce alongside the ciphertext.
* Preserve the authentication tag included in the library's ciphertext output.
* Use a secure key management system for production keys.
* Handle authentication failures without exposing sensitive details.

This is a learning example. Production systems also need key versioning, rotation, access control, and secure storage.

# 🗁 Key Rotation

Key rotation replaces an existing encryption key with a new key or key version.

Reasons for rotation include:

* Organizational security policies.
* Cryptographic lifecycle requirements.
* Suspected key exposure.
* Personnel or access changes.
* Compliance requirements.

Rotation approaches depend on the key type and encryption architecture.

**Automatic rotation**

The key management service performs supported rotation operations automatically.

**Manual rotation**

An administrator creates and activates a replacement key according to a controlled procedure.

**Re-encryption**

Existing ciphertext is decrypted and encrypted again using a new data encryption key.

Some key management services support automatic key rotation without requiring every stored object to be re-encrypted. This behavior varies by service and key type.

# 🗁 Key Access Control

Key management systems should use strict permissions.

Example access model:

| Identity | Permission |
|---|---|
| Application service | Use an approved key for encryption and decryption |
| Security administrator | Manage key policies |
| Auditor | Read permitted key audit records |
| Developer | No production key administration by default |
| Backup service | Use approved backup encryption keys |

Separate key administration from routine application operations where possible.

# 🗁 Key Rotation Workflow

```mermaid id="x1z7qp"
flowchart TD
    Current[Current Key]
    Create[Create New Key Version]
    Validate[Validate Key Configuration]
    Activate[Activate New Key]
    Encrypt[Use New Key for New Data]
    Migrate[Re-encrypt Existing Data if Required]
    Verify[Verify Data Accessibility]
    Retire[Retire Old Key When Safe]

    Current --> Create
    Create --> Validate
    Validate --> Activate
    Activate --> Encrypt
    Encrypt --> Migrate
    Migrate --> Verify
    Verify --> Retire
```

Do not retire or delete an old key until all required ciphertext, backups, and recovery procedures have been accounted for.

# 🗁 Encryption at Rest in AWS

AWS provides encryption capabilities across storage and database services.

| Service | Encryption Capability |
|---|---|
| Amazon S3 | Server-side and client-side encryption options |
| Amazon EBS | Encrypted block storage volumes and snapshots |
| Amazon RDS | Encryption for supported database storage and backups |
| Amazon EFS | Encryption at rest for supported file system configurations |
| AWS Backup | Encryption support for supported backup resources |
| AWS KMS | Managed cryptographic key operations |

# 🗁 AWS S3 Encryption

Inspect bucket encryption:

```bash
aws s3api get-bucket-encryption \
  --bucket <bucket-name>
```

Configure SSE-S3:

```bash
aws s3api put-bucket-encryption \
  --bucket <bucket-name> \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'
```

Configure SSE-KMS:

```bash
aws s3api put-bucket-encryption \
  --bucket <bucket-name> \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "aws:kms",
          "KMSMasterKeyID": "<kms-key-arn>"
        }
      }
    ]
  }'
```

Inspect an object:

```bash
aws s3api head-object \
  --bucket <bucket-name> \
  --key <object-key>
```

The object response includes server-side encryption metadata when applicable.

# 🗁 AWS EBS Encryption

Create an encrypted EBS volume:

```bash
aws ec2 create-volume \
  --availability-zone <availability-zone> \
  --size 20 \
  --volume-type gp3 \
  --encrypted
```

Use a customer-managed KMS key when required:

```bash
aws ec2 create-volume \
  --availability-zone <availability-zone> \
  --size 20 \
  --volume-type gp3 \
  --encrypted \
  --kms-key-id <kms-key-arn>
```

Inspect volume encryption:

```bash
aws ec2 describe-volumes \
  --volume-ids <volume-id>
```

# 🗁 AWS RDS Encryption

Create an encrypted RDS database instance using the relevant encryption option for the selected engine and configuration.

Example:

```bash
aws rds create-db-instance \
  --db-instance-identifier secure-database \
  --db-instance-class <db-instance-class> \
  --engine postgres \
  --allocated-storage 20 \
  --master-username <admin-username> \
  --manage-master-user-password \
  --storage-encrypted \
  --kms-key-id <kms-key-arn>
```

This command uses managed master-password handling. Review the selected engine's current requirements, available instance classes, and supported configuration options before deployment.

Inspect database encryption:

```bash
aws rds describe-db-instances \
  --db-instance-identifier secure-database \
  --query 'DBInstances[0].StorageEncrypted'
```

# 🗁 AWS KMS Key Inspection

List keys:

```bash
aws kms list-keys
```

Describe a key:

```bash
aws kms describe-key \
  --key-id <kms-key-id>
```

Inspect rotation status where supported:

```bash
aws kms get-key-rotation-status \
  --key-id <kms-key-id>
```

Key rotation availability and behavior depend on the key type and configuration.

# 🗁 Encryption at Rest in Azure

Azure supports encryption across storage, disks, databases, and backups.

| Service | Encryption Capability |
|---|---|
| Azure Blob Storage | Storage encryption |
| Azure Managed Disks | Server-side disk encryption |
| Azure SQL Database | Transparent Data Encryption |
| Azure Key Vault | Key and secret management |
| Azure Backup | Encrypted backup protection |
| Azure Storage | Customer-managed key integration for supported configurations |

# 🗁 Azure Storage Encryption

Azure Storage encrypts supported stored data by default.

Inspect a storage account:

```bash
az storage account show \
  --name <storage-account-name> \
  --resource-group <resource-group> \
  --query encryption
```

Inspect the minimum TLS version:

```bash
az storage account show \
  --name <storage-account-name> \
  --resource-group <resource-group> \
  --query minimumTlsVersion
```

For customer-managed keys, configure the appropriate Azure Key Vault integration and permissions according to the storage account's requirements.

# 🗁 Azure Managed Disk Encryption

Create an encrypted managed disk:

```bash
az disk create \
  --resource-group <resource-group> \
  --name secure-disk \
  --size-gb 32 \
  --location <azure-region> \
  --sku Premium_LRS
```

Azure managed disks use platform-managed encryption by default in supported configurations.

For customer-managed keys, configure a Disk Encryption Set and associate it with the disk according to the required Azure architecture.

# 🗁 Azure SQL Encryption

Azure SQL Database supports Transparent Data Encryption for protecting database files and backups.

Inspect the TDE configuration using the Azure portal, supported management interfaces, or the applicable Azure CLI and database tooling.

Example SQL query:

```sql
SELECT
    name,
    is_encrypted
FROM sys.databases;
```

For supported SQL Server environments, inspect encryption state:

```sql
SELECT
    DB_NAME(database_id) AS database_name,
    encryption_state,
    key_algorithm,
    key_length
FROM sys.dm_database_encryption_keys;
```

Permissions and feature availability depend on the SQL service and deployment model.

# 🗁 Encryption at Rest in Google Cloud

Google Cloud provides encryption across its storage and database services.

| Service | Encryption Capability |
|---|---|
| Cloud Storage | Default server-side encryption and customer-managed key options |
| Persistent Disk | Encryption at rest |
| Cloud SQL | Managed storage encryption |
| BigQuery | Encryption at rest and customer-managed key options |
| Cloud KMS | Cryptographic key management |
| Cloud HSM | Hardware-backed key protection |

# 🗁 Google Cloud Storage Encryption

Cloud Storage encrypts stored data by default.

Inspect bucket encryption configuration:

```bash
gcloud storage buckets describe \
  gs://<bucket-name>
```

Create a bucket using a customer-managed encryption key:

```bash
gcloud storage buckets create \
  gs://<bucket-name> \
  --location=<region> \
  --default-encryption-key=projects/<project-id>/locations/<location>/keyRings/<key-ring>/cryptoKeys/<key-name>
```

The key must exist and the required service identities must have the necessary permissions.

# 🗁 Google Cloud Persistent Disk Encryption

Create a disk:

```bash
gcloud compute disks create secure-disk \
  --size=20GB \
  --zone=<zone>
```

Google Cloud encrypts persistent disks by default.

For customer-managed encryption keys:

```bash
gcloud compute disks create secure-disk \
  --size=20GB \
  --zone=<zone> \
  --kms-key=<kms-key-resource-name>
```

Inspect disk details:

```bash
gcloud compute disks describe secure-disk \
  --zone=<zone>
```

# 🗁 Google Cloud KMS

List key rings:

```bash
gcloud kms keyrings list \
  --location=<location>
```

List cryptographic keys:

```bash
gcloud kms keys list \
  --keyring=<key-ring> \
  --location=<location>
```

Describe a key:

```bash
gcloud kms keys describe <key-name> \
  --keyring=<key-ring> \
  --location=<location>
```

# 🗁 Compliance and Encryption at Rest

Encryption at rest can support security and compliance requirements.

Relevant frameworks may include:

* ISO/IEC 27001.
* PCI DSS.
* HIPAA.
* GDPR.
* SOC 2.
* Local data protection requirements.

However, encryption alone does not establish compliance.

Organizations must also address:

* Access management.
* Key management.
* Audit logging.
* Data classification.
* Retention.
* Backup and recovery.
* Incident response.
* Governance and evidence collection.

# 🗁 Common Encryption Mistakes

**Hardcoded encryption keys**

Keys stored in application source code or configuration files can be exposed through repositories and deployment artifacts.

**Weak key access controls**

Unrestricted key administration can undermine encryption protection.

**Reusing AES-GCM nonces**

Nonce reuse with the same AES-GCM key can compromise security.

**Unprotected backups**

Encrypting production storage while leaving backups unprotected creates a major gap.

**Deleting keys too early**

Destroying a key while encrypted data still depends on it can cause permanent data loss.

**Ignoring replicas and snapshots**

Additional data copies may have different encryption configurations.

**Assuming encryption prevents all data exposure**

Authorized applications can still disclose plaintext through logs, APIs, or compromised identities.

**Failing to rotate keys when required**

Keys may remain in use longer than the organization's policy permits.

**Ignoring application-level data**

Storage encryption does not prevent an authorized application from exposing sensitive fields.

# 🗁 Troubleshooting Encryption at Rest

| Problem | Possible Cause | Investigation |
|---|---|---|
| Storage creation fails | Invalid encryption key or missing permissions | Inspect key policy and service permissions |
| Application cannot decrypt data | Incorrect key or key version | Review key references and encryption metadata |
| Database restore fails | Backup key unavailable | Verify key status and recovery permissions |
| Key rotation fails | Unsupported key type or policy | Inspect key configuration |
| Storage encryption is missing | Incorrect resource configuration | Inspect storage encryption settings |
| Access denied during encryption | Missing key usage permission | Review IAM and key policies |
| Encrypted resource becomes inaccessible | Key disabled or deleted | Inspect key lifecycle and audit events |

# 🗁 Practical Lab: Encrypt an AWS S3 Bucket

**Objective**

Create a cloud storage bucket with encryption at rest.

**Tasks**

1. Create a test S3 bucket.
2. Configure SSE-S3 or SSE-KMS.
3. Block public access.
4. Upload a test object.
5. Inspect object encryption metadata.
6. Inspect the bucket's default encryption configuration.
7. Review the required IAM and KMS permissions.
8. Document the configuration.

**Verification**

```bash
aws s3api get-bucket-encryption \
  --bucket <bucket-name>
```

```bash
aws s3api head-object \
  --bucket <bucket-name> \
  --key <object-key>
```

**Expected Result**

The bucket should apply the intended default encryption configuration, and uploaded objects should report the expected encryption metadata.

# 🗁 Practical Lab: Encrypt a Cloud Disk

**Objective**

Create and inspect an encrypted cloud block storage volume.

**Tasks**

1. Create a test virtual machine.
2. Create an encrypted data disk.
3. Attach the disk to the VM.
4. Format and mount the disk.
5. Store a test file.
6. Inspect the disk encryption configuration.
7. Detach the disk safely.
8. Document the encryption configuration and key dependencies.

**Expected Result**

The disk should use the intended encryption configuration and remain accessible to authorized workloads.

# 🗁 Practical Lab: Application-Level Encryption

**Objective**

Encrypt a sensitive application field using AES-256-GCM.

**Tasks**

1. Install the Python cryptography package.
2. Generate a secure encryption key.
3. Encrypt a test value.
4. Store the nonce and ciphertext.
5. Decrypt the value.
6. Test authentication failure using modified ciphertext.
7. Store the key outside the application source code.
8. Document the key rotation strategy.

**Expected Result**

The application should encrypt and decrypt the test value correctly while rejecting tampered ciphertext.

# 🗁 Encryption at Rest Checklist

* [ ] Sensitive storage resources use encryption.
* [ ] Database storage encryption is configured.
* [ ] Disk encryption is enabled.
* [ ] Object storage encryption is configured.
* [ ] Backups and snapshots are protected.
* [ ] Encryption keys are securely managed.
* [ ] Key access follows least privilege.
* [ ] Key rotation requirements are documented.
* [ ] Key deletion and recovery procedures are defined.
* [ ] Application-level encryption is used where required.
* [ ] Encryption settings are monitored.
* [ ] Encrypted data can be restored and decrypted.
* [ ] Key dependencies are included in disaster recovery planning.

# 🗁 Best Practices

* Use established cryptographic algorithms and libraries.
* Prefer authenticated encryption for application-level data protection.
* Enable encryption at rest for sensitive storage resources.
* Use managed key management services where appropriate.
* Apply least privilege to key administration and key usage.
* Separate encryption key management from routine application administration.
* Protect backups, replicas, snapshots, and archives.
* Rotate keys according to security policy.
* Preserve required keys for the entire data retention period.
* Monitor key usage and configuration changes.
* Test encrypted backup restoration.
* Avoid hardcoding keys in source code.
* Document encryption architecture and key dependencies.
* Combine encryption with identity, network, and application security controls.

# 🗁 Knowledge Check

**What is encryption at rest?**

Protecting stored information by transforming plaintext into ciphertext using cryptographic algorithms and keys.

**What is symmetric encryption?**

Encryption that uses the same secret key for encryption and decryption.

**What is asymmetric encryption?**

Cryptography that uses a mathematically related public and private key pair.

**What is a Data Encryption Key?**

A key used to encrypt and decrypt actual data.

**What is a Key Encryption Key?**

A key used to protect another encryption key, such as a DEK.

**What is envelope encryption?**

A technique in which a data encryption key encrypts data and another key protects the data encryption key.

**What is the difference between provider-managed and customer-managed keys?**

Provider-managed keys are administered by the cloud provider, while customer-managed keys give the customer greater control over key configuration and administration.

**Why is key management important?**

Because unauthorized key access can expose encrypted information, while losing required keys can make data permanently inaccessible.

**Does disk encryption replace application authorization?**

No. Disk encryption protects stored data but does not replace identity, access, and application security.

**Why must backups also be encrypted?**

Backups can contain complete copies of sensitive production information and must be protected against unauthorized access.

# 🗁 Summary

Encryption at rest is a fundamental cloud data protection control that safeguards stored information.

Its major components include:

* Symmetric and asymmetric cryptography.
* Encryption algorithms and keys.
* Envelope encryption.
* Provider-managed and customer-managed keys.
* Cloud key management services.
* Disk, database, object storage, and backup encryption.
* Application-level encryption.
* Key rotation and access control.

Effective encryption requires more than selecting an algorithm. Key generation, storage, access, rotation, recovery, and destruction must also be managed securely.

The central principle is to protect stored information with strong cryptography while ensuring that encryption keys remain available only to authorized identities.

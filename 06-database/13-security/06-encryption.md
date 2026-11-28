# Database Encryption

Database encryption is the process of converting readable information (plaintext) into an unreadable form (ciphertext) using cryptographic algorithms and keys.

Encryption protects sensitive information against unauthorized access, particularly when database files, backups, storage devices, or network traffic are exposed.

Database encryption is an important part of a broader security strategy that also includes authentication, authorization, access control, auditing, and secure key management.

# 🗁 Why Database Encryption Matters

Databases frequently contain sensitive information:

* Personal information.
* Email addresses and phone numbers.
* Financial records.
* Payment-related information.
* Authentication tokens.
* Business confidential information.
* Medical and organizational records.

Without appropriate encryption, an attacker who obtains access to database files or network traffic may be able to read sensitive information.

Encryption helps protect data in several situations:

* Database storage media is stolen.
* Backup files are exposed.
* Network traffic is intercepted.
* Database snapshots are leaked.
* Storage infrastructure is accessed without authorization.
* Sensitive information is stored outside the primary database.

Encryption does not automatically prevent authorized but malicious users from accessing data through an application or database account. It must be combined with appropriate access controls.

# 🗁 Fundamental Cryptography Concepts

Understanding database encryption requires familiarity with several cryptographic concepts.

**Plaintext**

The original readable information before encryption.

```text id="0tk5iw"
customer@example.com
```

**Ciphertext**

The encrypted representation of plaintext.

```text id="qpj2hw"
8f4a2d9c...encrypted-data...
```

**Encryption**

The process of transforming plaintext into ciphertext.

**Decryption**

The process of recovering plaintext from ciphertext using the appropriate key.

**Cryptographic key**

A value used by a cryptographic algorithm to perform encryption or decryption.

**Cipher**

The algorithm used to transform plaintext into ciphertext and back.

**Initialization vector (IV) or nonce**

An additional value used by certain encryption modes to ensure secure encryption behavior. Requirements depend on the algorithm and mode.

**Authentication tag**

A value produced by authenticated encryption modes to help detect ciphertext tampering.

# 🗁 Types of Database Encryption

Database encryption can be classified according to where and how encryption is applied.

The major approaches include:

* Encryption in transit.
* Encryption at rest.
* Transparent Data Encryption.
* Column-level encryption.
* Application-level encryption.
* Field-level encryption.
* Backup encryption.

These approaches solve different security problems and can be used together.

# 🗁 Encryption in Transit

Encryption in transit protects information while it travels between systems.

For example:

```text id="y2zzjh"
Application
    |
    | Encrypted TLS Connection
    |
    v
Database Server
```

Without encryption, network traffic may expose:

* Database credentials.
* SQL statements.
* Query results.
* Session information.
* Sensitive application data.

TLS (Transport Layer Security) protects communication against interception and unauthorized modification when correctly configured and authenticated.

**PostgreSQL TLS configuration**

A PostgreSQL server can be configured to support TLS.

Example server configuration:

```ini id="05x1hp"
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'
```

Client connection:

```text id="2ohf6z"
postgresql://app_runtime:password@db.example.com:5432/app_db?sslmode=verify-full
```

`verify-full` verifies the server certificate and checks that the hostname matches the certificate.

For production systems, use certificates issued by an appropriate trusted certificate authority and protect private keys.

**MySQL TLS configuration**

A MySQL server can require secure transport:

```ini id="qec9ef"
[mysqld]
require_secure_transport = ON
```

A client should verify the server certificate rather than merely encrypting traffic without authentication.

**MongoDB TLS configuration**

MongoDB supports TLS for client and internal connections.

Example configuration:

```yaml id="a6m2ud"
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/mongodb/server.pem
    CAFile: /etc/mongodb/ca.pem
```

The certificate and key files must be securely managed.

**Redis TLS configuration**

Redis supports TLS-enabled client connections.

Example:

```bash id="6ebx80"
redis-cli \
  --tls \
  --cacert ca.crt \
  -h redis.example.com \
  -p 6379
```

TLS configuration and available options depend on the Redis deployment and version.

# 🗁 Encryption at Rest

Encryption at rest protects stored database information.

It may protect:

* Database data files.
* Transaction logs.
* Temporary database files.
* Database snapshots.
* Storage volumes.
* Backup files.

A simplified architecture:

```text id="i6rjwy"
Application
    |
    v
Database Engine
    |
    v
Encryption Layer
    |
    v
Encrypted Storage
```

When the database reads encrypted storage, the authorized encryption layer decrypts the information for processing.

Encryption at rest is especially valuable when an attacker obtains physical storage media or storage snapshots without also obtaining the required encryption keys.

# 🗁 Transparent Data Encryption (TDE)

Transparent Data Encryption (TDE) encrypts database storage while allowing applications to interact with the database normally.

The database engine performs encryption and decryption without requiring every application query to implement cryptographic operations.

Conceptual workflow:

```text id="kq4s01"
Application Query
       |
       v
Database Engine
       |
       v
Encryption / Decryption
       |
       v
Storage Engine
       |
       v
Encrypted Database Files
```

Advantages:

* Minimal application changes.
* Transparent storage protection.
* Centralized encryption management.
* Reduced risk of exposing raw database files.

Limitations:

* Authorized database users can generally still retrieve plaintext through normal queries.
* Database processes need access to encryption keys.
* TDE does not automatically protect data in application memory.
* Backups and exports need their own protection strategy.
* Performance and operational complexity may increase.

TDE availability and implementation differ between database products, editions, and deployment platforms.

# 🗁 PostgreSQL Encryption at Rest

PostgreSQL does not provide a built-in general-purpose TDE feature in its standard community distribution.

Encryption at rest is commonly implemented using:

* Encrypted operating-system storage.
* Encrypted cloud block volumes.
* Encrypted filesystem storage.
* Encrypted backup repositories.
* Application-level encryption for selected fields.

For example, a Linux deployment may use an encrypted block device or filesystem to protect PostgreSQL data files.

The encryption layer must also account for database backups, WAL archives, temporary files, and other storage locations.

# 🗁 MySQL Encryption at Rest

MySQL supports encryption features for InnoDB tablespaces, redo logs, undo logs, and other storage components depending on version and configuration.

A typical InnoDB tablespace encryption configuration uses a keyring component or plugin.

Conceptual configuration:

```ini id="wsc71a"
[mysqld]
early-plugin-load=keyring_file.so
```

The exact keyring configuration is version-dependent. The keyring must be initialized and configured according to the documentation for the installed MySQL release.

Table encryption can be enabled where supported:

```sql id="ojfxvh"
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    email VARCHAR(255) NOT NULL
)
ENCRYPTION = 'Y';
```

Existing table encryption support and behavior depend on the MySQL storage engine and server configuration.

# 🗁 MongoDB Encryption at Rest

MongoDB provides encryption at rest through supported enterprise features and managed deployment capabilities.

Common approaches include:

* Encrypted storage volumes.
* Cloud provider storage encryption.
* MongoDB Enterprise encryption features.
* Client-side field-level encryption.

The appropriate mechanism depends on deployment requirements and product edition.

# 🗁 Redis Encryption at Rest

Redis primarily stores data in memory, but persistent data may be written to:

* RDB snapshots.
* AOF files.
* Backup archives.
* Storage volumes.

Protect these files using encrypted storage or an encrypted backup process.

Redis persistence files should not be assumed to be encrypted simply because Redis uses TLS for network communication.

# 🗁 Column-Level Encryption

Column-level encryption protects selected database columns rather than encrypting the entire database storage layer.

For example, an application might encrypt:

* Government identification numbers.
* Bank account details.
* Confidential business information.
* Sensitive personal information.

A simplified table:

```sql id="h5m00n"
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    encrypted_tax_id BYTEA
);
```

The `encrypted_tax_id` column stores encrypted binary data.

Column-level encryption provides more selective protection than encrypting an entire database volume.

However, it requires appropriate key management and application or database cryptographic functionality.

# 🗁 Application-Level Encryption

Application-level encryption occurs before sensitive information is stored in the database.

Conceptual architecture:

```text id="p5xpx3"
Application
    |
    v
Plaintext Sensitive Data
    |
    v
Encryption Library
    |
    v
Ciphertext
    |
    v
Database
```

When authorized application logic needs the original information:

```text id="v5rv7p"
Database
    |
    v
Ciphertext
    |
    v
Application
    |
    v
Decryption Library
    |
    v
Plaintext
```

Advantages:

* Sensitive values can remain encrypted even when database files are exposed.
* Database administrators may not automatically have access to plaintext.
* Encryption can be applied selectively.
* Encryption policies can be controlled by application identities.

Limitations:

* Application complexity increases.
* Key management becomes essential.
* Searching and indexing encrypted values becomes more difficult.
* Data validation and migration require additional handling.
* Authorized application processes can still expose plaintext.

# 🗁 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

```text id="x0qvzh"
Plaintext
    |
    | Encryption + Secret Key
    |
    v
Ciphertext
    |
    | Decryption + Same Secret Key
    |
    v
Plaintext
```

A common modern symmetric encryption algorithm is AES (Advanced Encryption Standard).

AES supports key sizes of:

* 128 bits.
* 192 bits.
* 256 bits.

For application-level encryption, use an authenticated encryption mode such as AES-256-GCM when it fits the system requirements.

Authenticated encryption provides confidentiality and integrity protection.

# 🗁 AES-GCM Example in Node.js

Node.js provides cryptographic functionality through the built-in `crypto` module.

The following example encrypts and decrypts a string using AES-256-GCM.

```javascript id="vht0bd"
import {
    randomBytes,
    createCipheriv,
    createDecipheriv
} from "node:crypto";

const algorithm = "aes-256-gcm";

const key = randomBytes(32);

function encrypt(plaintext) {
    const iv = randomBytes(12);

    const cipher = createCipheriv(
        algorithm,
        key,
        iv
    );

    const ciphertext = Buffer.concat([
        cipher.update(plaintext, "utf8"),
        cipher.final()
    ]);

    const authTag = cipher.getAuthTag();

    return {
        iv: iv.toString("base64"),
        ciphertext: ciphertext.toString("base64"),
        authTag: authTag.toString("base64")
    };
}

function decrypt(encryptedData) {
    const decipher = createDecipheriv(
        algorithm,
        key,
        Buffer.from(encryptedData.iv, "base64")
    );

    decipher.setAuthTag(
        Buffer.from(encryptedData.authTag, "base64")
    );

    const plaintext = Buffer.concat([
        decipher.update(
            Buffer.from(encryptedData.ciphertext, "base64")
        ),
        decipher.final()
    ]);

    return plaintext.toString("utf8");
}

const encrypted = encrypt("Sensitive customer information");

const decrypted = decrypt(encrypted);

console.log(decrypted);
```

Important implementation details:

* AES-256 requires a 32-byte key.
* The example uses a 12-byte initialization vector.
* The IV must be unique for every encryption operation under the same key.
* The authentication tag is required for successful authenticated decryption.
* Ciphertext, IV, and authentication tag must all be stored.
* The key must be stored separately from the encrypted database data.

The example generates its key in memory for demonstration. A production application must retrieve a persistent, securely managed key rather than generate a new key every time it starts.

# 🗁 Asymmetric Encryption

Asymmetric encryption uses a public key and a private key.

* Public key: used for encryption in applicable schemes.
* Private key: used for decryption.
* Private keys must remain protected.

Conceptually:

```text id="cfrzfk"
Plaintext
    |
    | Encrypt with Public Key
    |
    v
Ciphertext
    |
    | Decrypt with Private Key
    |
    v
Plaintext
```

Common public-key cryptographic systems include RSA and elliptic-curve-based schemes.

Asymmetric cryptography is commonly used for:

* Key exchange.
* Digital signatures.
* Certificate-based authentication.
* Protecting symmetric encryption keys.

For large database records, symmetric encryption is generally more efficient.

A common architecture is envelope encryption, where a symmetric data-encryption key encrypts the data and a key-encryption key protects the data-encryption key.

# 🗁 Envelope Encryption

Envelope encryption separates data encryption from key protection.

It uses two main keys:

**Data Encryption Key (DEK)**

Encrypts the actual database information.

**Key Encryption Key (KEK)**

Encrypts or protects the DEK.

Conceptual workflow:

```text id="z7ix4m"
Sensitive Data
      |
      v
Data Encryption Key
      |
      v
Encrypted Data
      |
      v
Database

Data Encryption Key
      |
      v
Key Encryption Key
      |
      v
Encrypted Data Key
      |
      v
Key Management System
```

The application retrieves the protected DEK through an authorized key-management workflow and uses it to encrypt or decrypt data.

Benefits include:

* Separation of data and key storage.
* Centralized key management.
* Easier key rotation strategies.
* Reduced exposure of master encryption keys.
* Support for large-scale encryption systems.

# 🗁 Key Management

Encryption is only as secure as its key-management process.

A database may contain strongly encrypted information, but exposing the encryption key can make that protection ineffective.

Key-management responsibilities include:

* Key generation.
* Secure key storage.
* Key distribution.
* Key access control.
* Key rotation.
* Key revocation.
* Key backup and recovery.
* Key destruction.

Never store encryption keys directly beside the ciphertext without an appropriate security design.

For example, this is unsafe:

```text id="jyr52j"
database/
    customers.db
    encryption.key
```

If an attacker obtains the entire directory, both the encrypted information and the key may be exposed.

Prefer dedicated key-management systems or secrets managers with suitable access controls.

# 🗁 Key Rotation

Key rotation replaces an existing encryption key with a new key.

Unlike password rotation, encryption-key rotation requires special attention to previously encrypted data.

If old ciphertext was encrypted using key A, replacing key A with key B does not automatically make that ciphertext decryptable using key B.

Common strategies include:

**Re-encryption**

Decrypt existing data with the old key and encrypt it again with the new key.

**Envelope key rotation**

Re-encrypt the data-encryption key using a new key-encryption key without re-encrypting all application data.

**Multi-version key support**

Maintain access to old key versions while new records are encrypted using the latest key.

A safe rotation plan must preserve access to existing data throughout the migration.

# 🗁 Password Hashing vs Encryption

Password hashing and encryption solve different problems.

| Property | Encryption | Password hashing |
| --- | --- | --- |
| Purpose | Protect information while preserving recoverability | Verify passwords without storing plaintext |
| Reversible | Yes, with the appropriate key | No practical reversal |
| Output | Ciphertext | Password hash |
| Typical use | Sensitive application data | User passwords |
| Examples | AES-GCM | Argon2id, bcrypt |

Passwords should normally be hashed rather than encrypted.

Example using Argon2id:

```javascript id="oxq1nh"
import argon2 from "argon2";

const passwordHash = await argon2.hash(
    userPassword,
    {
        type: argon2.argon2id
    }
);

const isValid = await argon2.verify(
    passwordHash,
    suppliedPassword
);
```

The database stores the password hash rather than the original password.

# 🗁 Hashing and Integrity

Cryptographic hashing converts input into a fixed-length digest.

For example:

```javascript id="8e8jbp"
import { createHash } from "node:crypto";

const digest = createHash("sha256")
    .update("database record")
    .digest("hex");

console.log(digest);
```

Hashing is useful for integrity checks and fingerprinting.

However, ordinary hashing is not encryption:

* It does not provide decryption.
* It does not hide low-entropy information from guessing attacks.
* It does not automatically authenticate the origin of a message.

For integrity and authenticity, use an appropriate message authentication mechanism such as HMAC or authenticated encryption.

# 🗁 Searchable Encrypted Data

Encryption creates challenges when applications need to search protected information.

For example, suppose customer email addresses are encrypted before storage.

A normal SQL query cannot search encrypted ciphertext using ordinary email comparison:

```sql
SELECT *
FROM customers
WHERE encrypted_email = 'alice@example.com';
```

The database does not know that the plaintext value corresponds to the stored ciphertext.

Possible approaches include:

**Decrypt and search in the application**

Retrieve authorized records and perform comparisons after decryption.

This can be expensive and may expose more plaintext than necessary.

**Blind indexes**

Store a separate keyed hash of a normalized value to support exact-match lookups.

Conceptual example:

```javascript
import { createHmac } from "node:crypto";

function createEmailIndex(email, indexKey) {
    return createHmac("sha256", indexKey)
        .update(email.trim().toLowerCase())
        .digest("hex");
}
```

The database stores:

```text id="r5m8jn"
encrypted_email
email_lookup_hash
```

An application can calculate the lookup hash and query the indexed column.

Blind indexes introduce tradeoffs:

* Equal values produce equal lookup hashes under the same key and normalization rules.
* Frequency patterns may reveal information.
* They support only the matching operations they were designed for.
* Key compromise can expose the ability to test candidate values.
* Normalization changes require careful migration.

Blind indexes are not a replacement for encryption or access control.

**Specialized searchable encryption**

Some cryptographic approaches support selected search operations over encrypted data.

They introduce additional complexity and may leak information depending on their design.

Avoid assuming that encrypted data can safely support arbitrary SQL operations.

# 🗁 PostgreSQL pgcrypto

PostgreSQL provides the `pgcrypto` extension for cryptographic functions.

Enable the extension:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

It provides functions for encryption, decryption, hashing, HMAC, and other cryptographic operations.

Example using a symmetric encryption function:

```sql
SELECT pgp_sym_encrypt(
    'Sensitive customer information',
    'example-secret'
);
```

Decrypt:

```sql
SELECT pgp_sym_decrypt(
    encrypted_data,
    'example-secret'
);
```

The example illustrates functionality, not a complete production key-management strategy.

Considerations:

* Database users executing the function may need access to the encryption key.
* Keys should not be hardcoded into SQL statements or source code.
* Encryption and decryption operations can expose plaintext within database processes.
* Database logging and auditing must be configured carefully.
* Application-level encryption may provide stronger separation between database access and decryption authority.

# 🗁 MongoDB Client-Side Field Level Encryption

MongoDB supports Client-Side Field Level Encryption (CSFLE) in supported deployments and drivers.

The application encrypts selected fields before sending documents to MongoDB.

Conceptually:

```text id="4t6fpe"
Application
    |
    v
Client-Side Encryption
    |
    v
Encrypted Document
    |
    v
MongoDB Server
```

This can help prevent database administrators or infrastructure operators from reading selected protected fields through ordinary database access.

MongoDB also provides Queryable Encryption for supported operations and configurations.

The exact supported query types, deployment requirements, and driver capabilities depend on MongoDB version and configuration.

# 🗁 Backup Encryption

Database backups frequently contain large amounts of sensitive information.

Even when the primary database is encrypted, backup files may remain exposed if they are stored without equivalent protection.

Protect:

* Logical SQL dumps.
* Physical database backups.
* WAL archives.
* MongoDB dump archives.
* Redis RDB snapshots.
* Redis AOF files.
* Cloud storage snapshots.

A secure backup workflow:

```text id="k74a3k"
Database Backup
      |
      v
Backup Encryption
      |
      v
Encrypted Archive
      |
      v
Protected Storage
      |
      v
Controlled Restore Process
```

Encryption should be applied before backups leave trusted infrastructure whenever appropriate.

The encryption keys must remain recoverable through a controlled disaster-recovery process.

A backup that cannot be decrypted during recovery is not a usable backup.

# 🗁 Common Encryption Mistakes

**Using encryption without key management**

Strong algorithms do not help when keys are exposed or lost.

**Reusing nonces incorrectly**

Authenticated encryption modes such as AES-GCM require strict nonce-uniqueness requirements under a given key.

**Using outdated algorithms**

Avoid obsolete algorithms and weak cryptographic configurations.

**Encrypting passwords instead of hashing them**

Passwords should normally use dedicated password-hashing algorithms.

**Storing keys beside ciphertext**

This defeats much of the intended separation between encrypted data and key material.

**Assuming TLS protects stored files**

TLS protects network communication, not database files or backups.

**Assuming TDE protects application queries**

Authorized database users can generally access plaintext through normal database operations.

**Ignoring backups**

Unencrypted backup files can undermine an otherwise secure database encryption design.

**Failing to test recovery**

Encryption keys and backup procedures must be tested together.

# 🗁 Practical Exercise

Design an encryption strategy for an e-commerce database.

Assume the database stores:

```text id="f01kvc"
users
customers
orders
payments
audit_logs
```

Implement a security plan that includes:

* TLS for application-to-database connections.
* Encryption at rest for database storage.
* Encryption for backup files.
* Application-level encryption for selected sensitive fields.
* Secure storage of encryption keys.
* A key-rotation procedure.
* A recovery procedure for lost or unavailable keys.
* Appropriate password hashing.
* A policy for searching encrypted customer data.
* Access controls that restrict plaintext decryption.

Then document which encryption layer protects each data type and what happens if the database, backup storage, application, or key-management service is compromised.

# 🗁 Knowledge Check

1. What is database encryption?
2. What is the difference between plaintext and ciphertext?
3. What is encryption in transit?
4. What is encryption at rest?
5. How does Transparent Data Encryption work?
6. What is the difference between symmetric and asymmetric encryption?
7. Why is AES-GCM an authenticated encryption mode?
8. What is envelope encryption?
9. Why should encryption keys be stored separately from ciphertext?
10. What is the difference between password hashing and encryption?
11. Why is searching encrypted information difficult?
12. What is a blind index?
13. Why must backup files also be encrypted?
14. What happens to existing ciphertext when an encryption key is rotated?
15. Why does TLS not replace encryption at rest?

# 🗁 Key Takeaways

* Database encryption protects sensitive information in storage and during communication.
* TLS protects data in transit, while storage encryption protects data at rest.
* TDE provides transparent storage-level encryption without requiring application query changes.
* Application-level encryption protects selected fields before they reach the database.
* Symmetric encryption is commonly used for bulk data encryption.
* AES-GCM provides confidentiality and integrity when correctly implemented.
* Envelope encryption separates data-encryption keys from key-encryption keys.
* Passwords should normally be hashed using dedicated password-hashing algorithms.
* Key management, rotation, backup, and recovery are essential parts of encryption.
* Encryption should complement least privilege, authentication, authorization, and auditing.

# 🗁 Further Reading

* OWASP Cryptographic Storage Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
* OWASP Key Management Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html>
* PostgreSQL pgcrypto: <https://www.postgresql.org/docs/current/pgcrypto.html>
* PostgreSQL SSL Support: <https://www.postgresql.org/docs/current/ssl-tcp.html>
* MySQL Data-at-Rest Encryption: <https://dev.mysql.com/doc/refman/8.4/en/innodb-data-encryption.html>
* MongoDB Client-Side Field Level Encryption: <https://www.mongodb.com/docs/manual/core/csfle/>
* MongoDB Queryable Encryption: <https://www.mongodb.com/docs/manual/core/queryable-encryption/>
* Node.js Crypto Documentation: <https://nodejs.org/api/crypto.html>
* NIST Cryptographic Standards: <https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines>

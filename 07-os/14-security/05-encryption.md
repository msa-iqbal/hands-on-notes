# Operating System Encryption

Encryption is a security mechanism that converts readable information into an unreadable format using cryptographic algorithms and keys.

Operating systems use encryption to protect files, storage devices, network communication, credentials, and sensitive system data.

Encryption helps maintain data confidentiality even when unauthorized users gain access to stored information or communication channels.

# 🗁 Encryption Fundamentals

### 🖆 What Is Encryption?

Encryption transforms plaintext into ciphertext using an encryption algorithm and a cryptographic key.

* Plaintext: Original readable information.
* Ciphertext: Encrypted information.
* Encryption algorithm: Mathematical procedure used to transform data.
* Encryption key: Secret or public cryptographic value used by the algorithm.
* Decryption: Process of recovering plaintext from ciphertext.

The basic process:

```mermaid
flowchart TD
    A["Plaintext"] --> B["Encryption Algorithm"]
    C["Encryption Key"] --> B
    B --> D["Ciphertext"]
    D --> E["Decryption Algorithm"]
    F["Decryption Key"] --> E
    E --> G["Original Plaintext"]
```

### 🖆 Why Operating Systems Use Encryption

Operating systems use encryption to protect:

* Personal files.
* Application data.
* System configuration.
* User credentials.
* Storage devices.
* Backup files.
* Network communication.
* Sensitive authentication information.

### 🖆 Encryption and the CIA Triad

Encryption primarily supports confidentiality, but cryptographic systems can also contribute to integrity and authenticity.

| Security Property | Purpose | Cryptographic Mechanism |
|---|---|---|
| Confidentiality | Prevent unauthorized information disclosure | Encryption |
| Integrity | Detect unauthorized modification | Hashes and message authentication codes |
| Authentication | Verify identities or message origin | Digital signatures and authentication protocols |

Encryption alone does not guarantee integrity or authenticity. Authenticated encryption and other cryptographic mechanisms provide these additional properties.

# 🗁 Types of Encryption

### 🖆 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption.

Both communicating parties must securely possess the key.

```mermaid
flowchart TD
    A["Plaintext"] --> B["Encryption"]
    C["Shared Secret Key"] --> B
    B --> D["Ciphertext"]
    D --> E["Decryption"]
    C --> E
    E --> F["Original Plaintext"]
```

Common symmetric algorithms include:

* AES.
* ChaCha20.
* Camellia.

Advantages:

* High performance.
* Efficient for large amounts of data.
* Relatively low computational overhead.

Limitations:

* Secret keys must be distributed securely.
* Key management becomes difficult at scale.
* Compromised keys can expose protected data.

### 🖆 Asymmetric Encryption

Asymmetric cryptography uses a mathematically related public key and private key.

* Public key: Can be shared with other parties.
* Private key: Must remain protected by its owner.

The keys support different operations depending on the cryptographic algorithm and protocol.

For public-key encryption, a simplified model is:

```mermaid
flowchart TD
    A["Plaintext"] --> B["Encryption"]
    C["Recipient Public Key"] --> B
    B --> D["Ciphertext"]
    D --> E["Decryption"]
    F["Recipient Private Key"] --> E
    E --> G["Original Plaintext"]
```

Common asymmetric algorithms include:

* RSA.
* Elliptic Curve Cryptography (ECC).
* ElGamal.

Advantages:

* Supports public-key distribution.
* Enables digital signatures.
* Helps establish secure communication.

Limitations:

* Generally slower than symmetric encryption.
* Requires secure private-key storage.
* Public-key authenticity must be verified.

### 🖆 Hybrid Encryption

Hybrid encryption combines asymmetric and symmetric cryptography.

A common approach is:

1. Establish or exchange a symmetric session key using an asymmetric cryptographic mechanism.
2. Use the session key to encrypt application data.
3. Use authenticated cryptographic protocols to protect communication.

TLS uses hybrid cryptographic techniques to establish secure communication sessions.

### 🖆 Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | Shared secret key | Public and private keys |
| Performance | Generally faster | Generally slower |
| Large data encryption | Well suited | Usually not preferred directly |
| Key distribution | Requires secure sharing | Public key can be distributed |
| Digital signatures | Not provided by ordinary symmetric encryption alone | Supported |
| Examples | AES, ChaCha20 | RSA, ECC |

# 🗁 Cryptographic Algorithms

### 🖆 Advanced Encryption Standard (AES)

AES is a widely used symmetric block cipher.

It supports three key sizes:

| AES Variant | Key Size |
|---|---|
| AES-128 | 128 bits |
| AES-192 | 192 bits |
| AES-256 | 256 bits |

AES operates on fixed-size 128-bit blocks.

Common operating system applications include:

* Full-disk encryption.
* File encryption.
* Encrypted backups.
* Secure communication.
* Application data protection.

### 🖆 ChaCha20

ChaCha20 is a symmetric stream cipher.

It is commonly used with Poly1305 authentication in authenticated encryption systems.

ChaCha20-Poly1305 is used in modern network protocols and applications.

### 🖆 RSA

RSA is an asymmetric cryptographic algorithm based on the mathematical difficulty of factoring large integers.

It can support:

* Public-key encryption.
* Digital signatures.
* Key transport in compatible protocols.

Modern cryptographic systems require appropriate key sizes and secure padding schemes.

### 🖆 Elliptic Curve Cryptography

Elliptic Curve Cryptography uses mathematical structures based on elliptic curves.

It provides public-key cryptographic functionality with comparatively small key sizes.

Common applications include:

* Digital signatures.
* Key agreement.
* Secure authentication.

Examples include ECDSA and ECDH.

### 🖆 Hash Functions

A cryptographic hash function transforms input data into a fixed-length digest.

Unlike encryption, hashing is designed to be one-way.

Common hash algorithms include:

* SHA-256.
* SHA-384.
* SHA-512.
* SHA-3.

Example:

```bash
printf "Operating System Security" | sha256sum
```

A hash digest can help detect whether data has changed.

Hashing is not encryption because the original input cannot normally be recovered from the digest.

### 🖆 Password Hashing

Operating systems should not store user passwords as plaintext or as ordinary fast cryptographic hashes.

Password hashing algorithms are designed to make password guessing more expensive.

Common algorithms include:

* Argon2id.
* scrypt.
* bcrypt.
* PBKDF2.

These algorithms use salts and configurable computational or memory costs.

# 🗁 Data Encryption at Rest

### 🖆 What Is Encryption at Rest?

Encryption at rest protects data stored on persistent storage devices.

Examples include:

* Hard disk drives.
* Solid-state drives.
* USB storage.
* External drives.
* Database files.
* Backup storage.

If an encrypted storage device is disconnected or stolen, its contents remain protected without the required decryption key.

### 🖆 Full-Disk Encryption

Full-disk encryption protects an entire storage device or selected storage partitions.

It commonly encrypts:

* Operating system files.
* Application files.
* User data.
* Temporary files on protected volumes.
* Filesystem metadata within the encrypted area.

Common technologies include:

* Linux LUKS.
* Windows BitLocker.
* Apple FileVault.

### 🖆 Linux Unified Key Setup (LUKS)

LUKS is a standard for Linux block-device encryption.

It commonly uses dm-crypt to provide transparent encryption for block devices.

Inspect available block devices:

```bash
lsblk
```

Inspect encrypted device metadata:

```bash
sudo cryptsetup luksDump /dev/sdb1
```

The device path is an example. Use the actual encrypted device when performing an inspection.

### 🖆 Create an Encrypted LUKS Volume

The following commands demonstrate the general process using a dedicated lab partition.

Initialize LUKS:

```bash
sudo cryptsetup luksFormat /dev/sdb1
```

Open the encrypted device:

```bash
sudo cryptsetup open /dev/sdb1 secure_volume
```

Create a filesystem:

```bash
sudo mkfs.ext4 /dev/mapper/secure_volume
```

Create a mount point:

```bash
sudo mkdir -p /mnt/secure
```

Mount the encrypted filesystem:

```bash
sudo mount /dev/mapper/secure_volume /mnt/secure
```

Create a test file:

```bash
echo "Encrypted storage test" | sudo tee /mnt/secure/test.txt
```

Unmount the filesystem:

```bash
sudo umount /mnt/secure
```

Close the encrypted mapping:

```bash
sudo cryptsetup close secure_volume
```

### 🖆 Inspect LUKS Information

Inspect encrypted device metadata:

```bash
sudo cryptsetup luksDump /dev/sdb1
```

Inspect device mappings:

```bash
lsblk
```

Inspect active device mapper devices:

```bash
sudo dmsetup ls
```

### 🖆 BitLocker

BitLocker is Microsoft's full-volume encryption technology.

It can protect Windows operating system volumes and supported data volumes.

Check BitLocker status:

```powershell
manage-bde -status
```

Inspect protectors for a volume:

```powershell
manage-bde -protectors -get C:
```

BitLocker can use a Trusted Platform Module (TPM) to help protect encryption keys and support secure startup.

### 🖆 FileVault

FileVault provides full-disk encryption for macOS startup volumes.

Check FileVault status:

```bash
fdesetup status
```

List FileVault users:

```bash
sudo fdesetup list
```

FileVault integrates with macOS account authentication and recovery mechanisms.

# 🗁 File and Directory Encryption

### 🖆 File-Level Encryption

File-level encryption protects individual files rather than an entire storage device.

Benefits include:

* Selective protection.
* Easier sharing of encrypted files.
* Protection of sensitive documents.
* Separate encryption policies for different files.

### 🖆 GNU Privacy Guard (GPG)

GPG supports file encryption, decryption, digital signatures, and key management.

Encrypt a file using a passphrase:

```bash
gpg --symmetric secret.txt
```

This produces an encrypted file, typically named `secret.txt.gpg`.

Decrypt it:

```bash
gpg --output secret.txt --decrypt secret.txt.gpg
```

Inspect a GPG key:

```bash
gpg --list-keys
```

### 🖆 OpenSSL File Encryption

OpenSSL provides cryptographic tools for encryption and decryption.

Encrypt a file using AES-256-CBC with password-based key derivation:

```bash
openssl enc -aes-256-cbc -pbkdf2 -salt \
  -in secret.txt \
  -out secret.enc
```

Decrypt it:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 \
  -in secret.enc \
  -out secret.txt
```

For new application designs, prefer authenticated encryption such as AES-GCM or ChaCha20-Poly1305 rather than unauthenticated CBC encryption alone.

# 🗁 Encryption in Operating System Architecture

### 🖆 Encryption Layers

Encryption can be applied at different layers of an operating system.

| Layer | Protection |
|---|---|
| Storage layer | Disk and partition encryption |
| Filesystem layer | File and directory encryption |
| Application layer | Application-specific encrypted data |
| Network layer | Encrypted communication |
| Memory layer | Protection of selected data while in memory |
| Backup layer | Protection of stored backups |

Each layer protects different resources and has different operational requirements.

### 🖆 Kernel-Level Encryption

Operating systems may provide encryption services through kernel components.

Linux examples include:

* dm-crypt.
* Device Mapper.
* Filesystem encryption features.
* Kernel cryptographic API.

These mechanisms allow applications and storage systems to use cryptographic functionality without implementing all cryptographic operations themselves.

### 🖆 Transparent Encryption

Transparent encryption occurs automatically without requiring applications to manually encrypt or decrypt every storage operation.

For example, an encrypted block device can transparently encrypt data before writing it to storage and decrypt it when reading.

```mermaid
flowchart TD
    A["Application"] --> B["Filesystem"]
    B --> C["Encryption Layer"]
    C --> D["Storage Device"]
    D --> C
    C --> B
    B --> A
```

# 🗁 Key Management

### 🖆 What Is Key Management?

Key management covers the creation, storage, distribution, rotation, backup, and destruction of cryptographic keys.

Strong encryption can become ineffective if keys are exposed or poorly managed.

Important operations include:

* Secure key generation.
* Secure key storage.
* Access control.
* Key rotation.
* Key backup.
* Key revocation.
* Key destruction.

### 🖆 Key Generation

Cryptographic keys must be generated using secure random number generators.

Linux provides access to the kernel random number generator through interfaces such as:

```bash
openssl rand -hex 32
```

This generates 32 random bytes represented as hexadecimal text.

The generated value is an example of random material, not a replacement for an application's proper key-management design.

### 🖆 Hardware Security Modules

A Hardware Security Module (HSM) is a specialized device that protects cryptographic keys and performs cryptographic operations.

Common uses include:

* Certificate authority operations.
* Enterprise key management.
* Digital signatures.
* Payment systems.
* Secure authentication.

### 🖆 Trusted Platform Module

A Trusted Platform Module (TPM) is a hardware security component that provides cryptographic and platform-security capabilities.

It can support:

* Secure key storage.
* Platform measurements.
* Device authentication.
* Secure boot integration.
* Disk encryption key protection.

Inspect TPM-related device availability on Linux:

```bash
ls -l /dev/tpm*
```

A TPM device may not be present or accessible on every system.

### 🖆 Recovery Keys

Recovery keys provide an alternative way to regain access to encrypted storage when normal authentication methods are unavailable.

Recovery mechanisms should be:

* Stored securely.
* Protected from unauthorized access.
* Tested periodically.
* Available to authorized recovery personnel.
* Kept separate from the encrypted device when appropriate.

# 🗁 Encryption in Network Communication

### 🖆 Transport Layer Security

TLS protects communication between applications over networks.

It provides mechanisms for:

* Encryption.
* Integrity protection.
* Server authentication.
* Optional client authentication.

Common applications include:

* HTTPS.
* Secure APIs.
* Email transport.
* Secure application connections.

### 🖆 SSH Encryption

SSH provides encrypted remote login and secure command execution.

Connect to a remote host:

```bash
ssh username@server.example.com
```

Generate an SSH key pair:

```bash
ssh-keygen -t ed25519
```

SSH keys use public-key cryptography for authentication.

### 🖆 VPN Encryption

Virtual Private Networks establish protected communication paths over other networks.

Common technologies include:

* WireGuard.
* IPsec.
* OpenVPN.

VPN encryption protects network traffic according to the VPN protocol and configuration.

# 🗁 Encryption Security Considerations

### 🖆 Weak Encryption

Weak algorithms and configurations can expose sensitive information.

Examples of outdated or unsuitable choices include:

* DES.
* RC4.
* MD5 for security-sensitive hashing.
* SHA-1 for new digital-signature designs.
* Insecure cipher modes.
* Weak password-derived keys.

Modern systems should use established cryptographic libraries and recommended algorithms.

### 🖆 Key Exposure

If an attacker obtains an encryption key, they may be able to decrypt protected data.

Common key exposure risks include:

* Hardcoded keys.
* Plaintext configuration files.
* Insecure backups.
* Weak access permissions.
* Compromised application memory.
* Exposed environment variables.
* Unprotected key logs.

### 🖆 Brute-Force Attacks

A brute-force attack attempts many possible keys or passwords until the correct value is found.

Resistance depends on:

* Key length.
* Password strength.
* Key derivation settings.
* Rate limiting where applicable.
* Secure authentication design.

### 🖆 Data in Use

Storage encryption protects data at rest, but data must often be decrypted before applications can process it.

This means sensitive information may exist in application memory while in use.

Additional protections may include:

* Process isolation.
* Memory access restrictions.
* Secure application design.
* Hardware-backed confidential computing where appropriate.

### 🖆 Secure Encryption Practices

Recommended practices include:

* Use modern, authenticated encryption.
* Generate keys using secure random sources.
* Protect private keys.
* Use strong password-based key derivation.
* Rotate keys according to policy.
* Maintain secure recovery procedures.
* Avoid custom cryptographic implementations.
* Keep cryptographic libraries updated.
* Verify certificates and public keys.
* Protect backups and exported keys.

# 🗁 Practical Exercises

### 🖆 Exercise: Generate a SHA-256 Hash

Create a test file:

```bash
echo "Operating System Security" > sample.txt
```

Generate its hash:

```bash
sha256sum sample.txt
```

Modify the file:

```bash
echo "Additional information" >> sample.txt
```

Generate the hash again:

```bash
sha256sum sample.txt
```

Compare the two results.

### 🖆 Exercise: Encrypt and Decrypt a File with GPG

Create a test file:

```bash
echo "Confidential information" > confidential.txt
```

Encrypt it:

```bash
gpg --symmetric confidential.txt
```

Inspect the resulting files:

```bash
ls -l
```

Decrypt the file:

```bash
gpg --output recovered.txt --decrypt confidential.txt.gpg
```

Compare the original and recovered content:

```bash
cmp confidential.txt recovered.txt
```

### 🖆 Exercise: Inspect Linux Encrypted Storage

List block devices:

```bash
lsblk -f
```

Inspect device mapper information:

```bash
sudo dmsetup ls
```

Check whether a LUKS device is available:

```bash
sudo blkid
```

Inspect LUKS metadata only on a device known to contain a LUKS volume:

```bash
sudo cryptsetup luksDump /dev/sdb1
```

### 🖆 Exercise: Inspect BitLocker

Open PowerShell as an administrator:

```powershell
manage-bde -status
```

Inspect the encryption status of the system drive.

### 🖆 Exercise: Inspect FileVault

On macOS, run:

```bash
fdesetup status
```

Determine whether the startup volume is protected by FileVault.

# 🗁 Summary

Encryption protects operating system data by converting plaintext into ciphertext using cryptographic algorithms and keys.

Important concepts include:

* Symmetric encryption.
* Asymmetric encryption.
* Hybrid encryption.
* Cryptographic hashing.
* Password hashing.
* Full-disk encryption.
* File-level encryption.
* Key management.
* Network encryption.
* Hardware-backed security.

Common operating system encryption technologies include Linux LUKS, Windows BitLocker, macOS FileVault, GPG, and TLS.

Effective encryption requires strong algorithms, secure key management, correct configuration, and appropriate access controls.

# 🗁 Further Learning

* [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
* [Linux dm-crypt Documentation](https://docs.kernel.org/admin-guide/device-mapper/dm-crypt.html)
* [Cryptsetup Documentation](https://gitlab.com/cryptsetup/cryptsetup)
* [GNU Privacy Guard Documentation](https://gnupg.org/documentation/)
* [OpenSSL Documentation](https://docs.openssl.org/)
* [Microsoft BitLocker Documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
* [Apple FileVault Documentation](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac)
* [TLS 1.3 Specification](https://www.rfc-editor.org/rfc/rfc8446)

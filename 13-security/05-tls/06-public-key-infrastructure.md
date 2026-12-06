# Public Key Infrastructure (PKI)

Public Key Infrastructure (PKI) is a framework of technologies, policies, procedures, and trusted entities used to create, distribute, manage, validate, and revoke digital certificates and cryptographic keys.

PKI establishes trust between users, devices, servers, and applications through public-key cryptography and certificate authorities.

It is widely used in:

* HTTPS and TLS communication.
* Secure API communication.
* Digital signatures.
* Client and device authentication.
* Enterprise identity management.
* Secure email.
* Code signing.
* VPN authentication.

# 🗁 What Is Public Key Infrastructure?

PKI provides a structured system for managing public keys and their associated identities.

It connects cryptographic keys to identities through digitally signed certificates.

For example, when a browser connects to an HTTPS website, PKI allows it to verify that the public key presented by the server belongs to the requested domain and chains to a trusted certificate authority.

PKI combines several components:

* Public and private key pairs.
* Digital certificates.
* Certificate Authorities (CAs).
* Registration Authorities (RAs).
* Certificate repositories.
* Certificate revocation mechanisms.
* Trust stores.
* Policies and operational procedures.

# 🗁 Why PKI Is Important

Public-key cryptography allows two parties to perform cryptographic operations without sharing the same secret key beforehand.

However, public-key cryptography alone does not establish whose public key is being used.

An attacker could provide a different public key and claim that it belongs to a legitimate server.

PKI addresses this identity problem by providing a trusted certificate issuance and validation system.

PKI helps achieve:

* Identity authentication.
* Public-key authenticity.
* Secure key distribution.
* Digital signature verification.
* Certificate lifecycle management.
* Certificate revocation.
* Trust relationships across systems.

# 🗁 Core Components of PKI

**Certificate Authority (CA)**

A CA issues and digitally signs certificates.

It establishes trust by binding identities to public keys according to defined certificate policies.

**Registration Authority (RA)**

An RA performs identity verification and registration activities on behalf of a CA.

Depending on the PKI architecture, the RA may validate certificate requests before the CA issues a certificate.

**Digital Certificate**

A digital certificate is a digitally signed document that binds a public key to an identity.

X.509 is the most common certificate format used in TLS.

**Public and Private Keys**

A key pair consists of:

* Public key: Shared with other parties.
* Private key: Protected by its owner.

The appropriate cryptographic operation depends on the algorithm and use case.

**Certificate Repository**

A repository stores and distributes certificates and related PKI information.

It may contain:

* CA certificates.
* Issued certificates.
* Certificate Revocation Lists (CRLs).
* Authority information.
* Certificate policies.

**Trust Store**

A trust store contains certificates or trust anchors that a client uses to determine which certificate authorities it trusts.

**Revocation Infrastructure**

PKI includes mechanisms for communicating certificate revocation status, such as CRLs and OCSP.

# 🗁 PKI Architecture

A simplified PKI architecture looks like this:

```mermaid
flowchart TD
    A["Root Certificate Authority"] --> B["Intermediate CA"]
    B --> C["Issuing CA"]
    D["Registration Authority"] --> C
    E["Certificate Requester"] --> D
    C --> F["Digital Certificates"]
    C --> G["CRL and OCSP Information"]
    F --> H["Certificate Repository"]
    G --> H
    H --> I["Clients and Applications"]
    J["Trusted Root Store"] --> I
```

The architecture separates certificate issuance, identity verification, certificate distribution, and certificate validation.

Real deployments may combine some responsibilities or use multiple intermediate authorities.

# 🗁 Public-Key Cryptography in PKI

PKI relies on asymmetric cryptography.

A public-key cryptographic system uses mathematically related public and private keys.

For digital signatures:

1. The signer creates a message.
2. The signing algorithm processes the message and creates a signature using the private key.
3. The recipient verifies the signature using the corresponding public key.

For key agreement:

1. Participants exchange public key material.
2. They perform a key-agreement operation.
3. Both derive shared secret material.
4. A key derivation function produces cryptographic session keys.

PKI does not mean that every communication message is encrypted using public-key cryptography.

TLS commonly uses certificates for authentication and ephemeral key agreement for establishing symmetric session keys.

# 🗁 Certificate-Based Trust Model

A certificate authority signs certificates using its private signing key.

A client verifies the certificate's signature using the corresponding trusted CA public key.

The client also checks the certificate's identity, validity period, permitted usage, and chain constraints.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant CA as Certificate Authority

    Note over S,CA: Certificate issued in advance
    S->>CA: Submit Certificate Request
    CA->>CA: Validate Request
    CA->>S: Issue Signed Certificate

    C->>S: Initiate Secure Connection
    S->>C: Send Certificate Chain
    C->>C: Validate Certificate Chain
    C->>C: Verify Server Identity
    S->>C: Prove Private-Key Possession
    C->>C: Verify Cryptographic Proof
    Note over C,S: TLS Handshake Continues
```

A valid CA signature does not automatically mean that a certificate is acceptable for every connection.

The relying application must validate the certificate for the intended identity and purpose.

# 🗁 Certificate Chain of Trust

A certificate chain connects an end-entity certificate to a trusted root certificate.

A typical chain contains:

1. Root CA certificate.
2. Intermediate CA certificate.
3. Server or client certificate.

```mermaid
flowchart TD
    A["Trusted Root CA"] --> B["Intermediate CA"]
    B --> C["Server Certificate"]
    C --> D["api.example.com"]
    E["Client Trust Store"] --> A
    D --> F["Certificate Path Validation"]
```

The client verifies the chain by checking certificate signatures, CA constraints, validity periods, and other applicable rules.

The root CA acts as a trust anchor.

The server generally sends its leaf certificate and necessary intermediate certificates. The client already has or otherwise obtains an appropriate trust anchor.

# 🗁 Certificate Lifecycle Management

PKI manages certificates throughout their lifecycle.

A certificate lifecycle typically includes:

* Key generation.
* Certificate request creation.
* Identity verification.
* Certificate issuance.
* Certificate deployment.
* Certificate renewal.
* Certificate revocation.
* Certificate expiration.
* Key retirement and destruction.

```mermaid
flowchart TD
    A["Generate Key Pair"] --> B["Create CSR"]
    B --> C["Identity Verification"]
    C --> D["Certificate Issuance"]
    D --> E["Certificate Deployment"]
    E --> F["Certificate Monitoring"]
    F --> G{"Lifecycle Event"}
    G -->|Renewal| B
    G -->|Compromise| H["Certificate Revocation"]
    G -->|Expiration| I["Certificate Replacement"]
    H --> J["Retire Compromised Key"]
    I --> E
```

Effective certificate lifecycle management prevents expired certificates, unauthorized certificates, and unmanaged private keys from creating security problems.

# 🗁 Registration Authority (RA)

A Registration Authority assists a CA by performing identity verification and certificate enrollment activities.

Its responsibilities may include:

* Receiving certificate requests.
* Verifying requester identity.
* Validating organizational information.
* Confirming domain or device ownership.
* Approving or rejecting requests.
* Forwarding approved requests to a CA.

An RA does not necessarily issue or sign certificates itself.

The CA remains responsible for certificate issuance.

# 🗁 Certificate Revocation

Certificate revocation invalidates a certificate before its normal expiration date.

Common reasons include:

* Private-key compromise.
* Incorrect certificate issuance.
* Unauthorized certificate creation.
* Domain ownership changes.
* Device loss.
* Employee departure.
* Changes in security requirements.

PKI commonly uses two revocation mechanisms.

**Certificate Revocation List (CRL)**

A CA publishes a digitally signed list of revoked certificates.

Clients can download and inspect the list according to their validation policy.

**Online Certificate Status Protocol (OCSP)**

OCSP allows a relying party to request status information about a certificate from an OCSP responder.

**OCSP Stapling**

A server can provide a signed OCSP response during a TLS handshake when supported and configured.

Revocation checking behavior differs among clients and environments. Applications should understand the actual behavior of their TLS implementation rather than assume universal real-time checking.

# 🗁 PKI Trust Models

Different PKI architectures establish trust in different ways.

**Hierarchical Trust Model**

A root CA delegates certificate issuance authority to intermediate CAs.

```mermaid
flowchart TD
    A["Root CA"] --> B["Intermediate CA"]
    B --> C["Issuing CA"]
    C --> D["Server Certificates"]
    C --> E["Client Certificates"]
```

This is a common model for public TLS certificates and enterprise PKI.

**Mesh Trust Model**

Multiple CAs establish cross-certification relationships.

A certificate path may be built through different trusted authorities, depending on the available certificates and trust configuration.

**Bridge CA Model**

A bridge CA connects otherwise independent PKI hierarchies through cross-certification.

This is useful when multiple organizations need to establish interoperable trust without replacing their existing root CAs.

**Web of Trust**

In a web-of-trust model, users establish trust through direct key verification and endorsements from other trusted participants.

This differs from the centralized CA hierarchy commonly used by public web PKI.

# 🗁 PKI vs Public Key Cryptography

These concepts are related but not interchangeable.

| Public Key Cryptography | Public Key Infrastructure |
|---|---|
| Cryptographic techniques | Complete trust-management framework |
| Uses public and private keys | Manages keys and certificates |
| Provides encryption, signatures, or key agreement | Connects public keys to verified identities |
| Does not inherently establish identity trust | Establishes trust through certificates and policies |
| Includes algorithms such as RSA and ECC | Includes CAs, RAs, certificates, and revocation |

Public-key cryptography supplies the cryptographic foundation.

PKI supplies the operational and trust-management infrastructure.

# 🗁 PKI vs Certificate Authority

A Certificate Authority is one component of PKI.

| Certificate Authority | Public Key Infrastructure |
|---|---|
| Issues and signs certificates | Manages the complete certificate trust ecosystem |
| Performs certificate issuance | Includes issuance, validation, distribution, and revocation |
| Uses a protected signing key | Uses multiple cryptographic keys and trust mechanisms |
| Operates under certificate policies | Defines broader policies and procedures |

A CA cannot be treated as the entire PKI system.

# 🗁 PKI in HTTPS and TLS

HTTPS uses TLS to secure communication between clients and servers.

PKI supports certificate-based server authentication.

A simplified TLS certificate workflow is:

1. The client connects to a server.
2. The server presents its certificate chain.
3. The client builds and validates a certificate path.
4. The client checks that the certificate matches the requested hostname.
5. The server proves possession of the associated private key through the TLS handshake.
6. The handshake establishes cryptographic session keys.
7. Encrypted application communication begins.

TLS 1.3 uses certificate-based signatures and key agreement as distinct parts of the handshake.

The certificate authenticates the server's public signing key, while ephemeral key agreement normally establishes shared secret material for symmetric encryption.

# 🗁 PKI in Mutual TLS (mTLS)

Mutual TLS uses certificate-based authentication for both the client and server.

In ordinary server-authenticated TLS, the server presents its certificate and the client validates it.

In mTLS, the client also presents a certificate when requested by the server.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant PKI as Trusted PKI

    C->>S: Initiate TLS Connection
    S->>C: Server Certificate
    C->>C: Validate Server Certificate
    S->>C: Request Client Certificate
    C->>S: Client Certificate
    S->>S: Validate Client Certificate
    C->>S: Prove Private-Key Possession
    S->>C: Prove Private-Key Possession
    Note over C,S: Mutual Authentication Established
```

mTLS is commonly used for:

* Internal APIs.
* Microservice communication.
* Enterprise device authentication.
* Service-to-service authentication.
* Zero-trust network architectures.

A valid client certificate establishes a cryptographic identity, but the application must still perform authorization checks.

# 🗁 PKI Security Risks

PKI introduces important security and operational risks.

| Risk | Description | Mitigation |
|---|---|---|
| CA Compromise | Unauthorized access to CA signing infrastructure | HSMs, isolation, strict access control |
| Private-Key Theft | An attacker obtains a private key | Secure key storage and rotation |
| Misissued Certificate | A certificate is issued to an unauthorized requester | Strong identity validation and monitoring |
| Expired Certificate | A certificate becomes invalid | Automated renewal and monitoring |
| Incorrect Trust Configuration | Untrusted authorities are accepted | Controlled trust stores |
| Weak Cryptographic Algorithms | Inadequate cryptographic protection | Modern algorithms and parameters |
| Unauthorized CA Enrollment | Unapproved users or devices obtain certificates | Enrollment policies and authorization |
| Revocation Failure | Revoked certificates continue to be accepted | Appropriate status checking and incident response |
| Poor Key Backup | Critical keys cannot be recovered or safely retired | Secure backup and recovery procedures |

# 🗁 PKI Security Best Practices

* Use a hierarchical CA architecture.
* Keep root CA private keys offline where practical.
* Use HSMs for high-value signing keys.
* Protect intermediate CA signing keys.
* Enforce strict certificate issuance policies.
* Validate identities before issuing certificates.
* Use strong, modern cryptographic algorithms.
* Maintain certificate inventories.
* Automate certificate renewal.
* Monitor certificate expiration.
* Monitor Certificate Transparency logs for public domains.
* Maintain appropriate revocation mechanisms.
* Distribute trust anchors securely.
* Restrict access to private keys.
* Audit certificate issuance and administrative operations.
* Maintain tested key recovery and incident-response procedures.
* Separate certificate authentication from application authorization.

# 🗁 Practical PKI Tools

Several tools and technologies are commonly used to implement or operate PKI.

| Tool or Technology | Purpose |
|---|---|
| OpenSSL | Generate keys, create CSRs, inspect certificates, and perform cryptographic operations |
| Let's Encrypt | Public certificate issuance |
| Certbot | ACME certificate automation |
| step-ca | Private certificate authority implementation |
| Microsoft Active Directory Certificate Services | Enterprise certificate services |
| HashiCorp Vault PKI Secrets Engine | Dynamic certificate issuance and PKI management |
| Hardware Security Module | Protect cryptographic keys and signing operations |

The appropriate solution depends on certificate volume, trust requirements, infrastructure, compliance needs, and operational capabilities.

# 🗁 Final Recommendations

PKI provides the infrastructure required to manage digital identities and public-key trust at scale.

For secure application and infrastructure development:

1. Understand the role of CAs and RAs.
2. Learn how X.509 certificates work.
3. Understand certificate chains and trust anchors.
4. Learn certificate issuance and revocation.
5. Protect private keys.
6. Understand public and private PKI.
7. Learn how PKI supports TLS and mTLS.
8. Automate certificate lifecycle management.
9. Monitor certificate issuance and expiration.
10. Maintain strong CA security and recovery procedures.

PKI is more than certificate issuance. It is a complete framework for establishing, maintaining, and managing cryptographic trust across systems.

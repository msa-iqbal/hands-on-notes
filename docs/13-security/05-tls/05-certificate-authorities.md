# Certificate Authorities

A Certificate Authority (CA) is a trusted organization or service responsible for issuing and digitally signing digital certificates.

Certificate authorities play a central role in Public Key Infrastructure (PKI) by establishing trust between communicating parties.

When a browser connects to an HTTPS website, it uses certificate validation to determine whether the server's certificate chains to a trusted CA and represents the requested hostname.

# 🗁 What Is a Certificate Authority?

A Certificate Authority is an entity that verifies certificate requests and issues digitally signed certificates according to defined policies.

A CA performs several important responsibilities:

* Validates domain ownership or control.
* Verifies organizational identity when required.
* Issues digital certificates.
* Digitally signs certificates.
* Maintains certificate issuance records.
* Publishes certificate revocation information.
* Manages certificate lifecycle operations.
* Protects its certificate-signing infrastructure.

A CA uses its private signing key to sign certificates.

Clients use the corresponding trusted public key to verify those signatures.

# 🗁 Why Certificate Authorities Are Important

Without a trusted certificate authority system, clients would need to manually verify the identity and public key of every server they communicate with.

CAs provide a scalable trust model.

For example, a browser does not need a separately configured trust relationship with every website. Instead, it can validate a website's certificate through a chain leading to a trusted root CA.

# 🗁 How a Certificate Authority Works

A typical certificate issuance process involves the following steps:

1. A server administrator generates a private and public key pair.
2. The administrator creates a Certificate Signing Request (CSR).
3. The CSR is submitted to a certificate authority.
4. The CA validates the requested identity.
5. The CA checks that the request satisfies its issuance requirements.
6. The CA creates and signs the certificate.
7. The issued certificate is returned to the requester.
8. The requester installs the certificate on the server.

```mermaid
sequenceDiagram
    participant A as Administrator
    participant S as Server
    participant CA as Certificate Authority

    A->>S: Generate Key Pair
    S-->>A: Private Key and Public Key
    A->>S: Create CSR
    S-->>A: CSR
    A->>CA: Submit CSR
    CA->>CA: Validate Domain or Organization
    CA->>CA: Apply Issuance Policy
    CA-->>A: Signed Certificate
    A->>S: Install Certificate
```

The CA never needs to receive the server's private key during normal CSR-based issuance.

# 🗁 Certificate Authority Hierarchy

Certificate authorities commonly operate in a hierarchy.

The hierarchy separates the highly trusted root CA from intermediate certificate authorities that perform routine certificate issuance.

```mermaid
flowchart TD
    A["Root Certificate Authority"] --> B["Intermediate CA"]
    B --> C["Issuing CA"]
    C --> D["Server Certificate"]
    C --> E["Client Certificate"]
    C --> F["Other End-Entity Certificates"]
```

**Root CA**

The root CA is the trust anchor at the top of a certificate hierarchy.

Its certificate is typically self-signed and distributed through trusted root certificate stores.

**Intermediate CA**

An intermediate CA is certified by a root CA or another intermediate CA.

It issues certificates to other intermediate authorities or end entities, depending on its constraints and policies.

**Issuing CA**

An issuing CA performs certificate issuance for end entities, such as web servers, users, devices, and applications.

An issuing CA is commonly an intermediate CA rather than a separate hierarchy level.

# 🗁 Root Certificate Authority

A root CA is the highest-level authority in a particular certificate hierarchy.

Its certificate is commonly self-signed, but a self-signature alone does not make it trusted.

Trust comes from the client explicitly recognizing the root certificate as a trust anchor.

Root CA private keys require particularly strong protection.

Common security measures include:

* Hardware Security Modules (HSMs).
* Offline or isolated signing environments.
* Restricted administrative access.
* Multi-person authorization.
* Physical security controls.
* Auditing and monitoring.
* Documented key ceremonies.
* Secure backup and recovery procedures.

Root CA private keys are often kept offline and used only for controlled certificate-management operations.

# 🗁 Intermediate Certificate Authority

An intermediate CA is a subordinate authority whose certificate is signed by a trusted root CA or another intermediate CA.

Intermediate CAs provide operational flexibility and reduce direct exposure of root CA private keys.

For example:

```mermaid
flowchart TD
    A["Offline Root CA"] --> B["TLS Intermediate CA"]
    A --> C["Code Signing Intermediate CA"]
    B --> D["Website Certificates"]
    B --> E["API Certificates"]
    C --> F["Software Signing Certificates"]
```

If an intermediate CA is compromised, it can potentially issue fraudulent certificates within the scope of its authority.

The affected intermediate can be revoked, helping preserve the root CA's private key and other independent branches of the hierarchy.

# 🗁 Certificate Authority Validation Levels

Public certificate authorities commonly issue certificates under different identity-validation levels.

**Domain Validation (DV)**

The CA verifies that the requester controls the requested domain.

Common validation methods include:

* DNS-based challenges.
* HTTP-based challenges.
* Email-based domain validation where permitted by applicable requirements.

**Organization Validation (OV)**

The CA performs additional checks to establish the identity and legitimacy of the organization associated with the certificate.

**Extended Validation (EV)**

The CA performs more extensive organizational identity verification under applicable industry requirements.

| Validation Level | Main Validation Focus |
|---|---|
| DV | Domain control |
| OV | Domain control and organization identity |
| EV | Domain control and more extensive organization identity verification |

DV, OV, and EV describe identity-validation procedures, not encryption strength.

A properly configured DV certificate can use the same TLS cryptographic algorithms and provide the same level of transport encryption as an OV or EV certificate.

# 🗁 Public Certificate Authorities

Public CAs issue certificates intended to be trusted by a broad range of clients.

Their root certificates are distributed through browser, operating system, and application trust programs.

Examples include:

* Let's Encrypt.
* DigiCert.
* GlobalSign.
* Sectigo.
* Entrust.

Publicly trusted certificates are commonly used for:

* Public websites.
* Internet-facing APIs.
* SaaS applications.
* Public-facing services.
* Secure communication between external clients and servers.

A certificate must satisfy the relevant CA issuance requirements and the relying client's validation policy to be accepted.

# 🗁 Private Certificate Authorities

A private CA is operated by an organization for its own internal trust requirements.

Unlike public CAs, private CAs are not automatically trusted by browsers and operating systems.

The organization must distribute the private root certificate to authorized clients through a secure and controlled mechanism.

Private CAs are useful for:

* Internal applications.
* Enterprise networks.
* Internal APIs.
* Device authentication.
* Service-to-service communication.
* Corporate VPN infrastructure.
* Development and testing environments.

Example:

```mermaid
flowchart TD
    A["Organization Private Root CA"] --> B["Internal Issuing CA"]
    B --> C["Internal API Certificate"]
    B --> D["Employee Device Certificate"]
    B --> E["Internal Service Certificate"]
    F["Managed Devices"] --> G["Trusted Root Store"]
    G --> A
    C --> H["Authenticated Internal Communication"]
```

Private PKI provides control over certificate issuance, trust relationships, and organizational certificate policies.

# 🗁 Public CA vs Private CA

| Feature | Public CA | Private CA |
|---|---|---|
| Trust Scope | Broad public trust | Organization-defined trust |
| Root Distribution | Through trust programs | Managed by the organization |
| Typical Usage | Public websites and APIs | Internal systems and devices |
| Issuance Control | CA policies and validation rules | Organization-defined policies |
| Operational Responsibility | External CA provider | Internal team or managed PKI provider |
| Certificate Costs | Free or paid, depending on provider | Infrastructure and operational costs |
| Client Configuration | Usually trusted automatically when properly chained | Private root must be trusted by clients |

Choose the CA model according to the intended trust boundary.

# 🗁 Certificate Issuance and Signing

A certificate authority signs certificate data using its private signing key.

The signature allows clients to verify that the certificate was issued by the corresponding CA and has not been modified without detection.

Conceptually:

```mermaid
flowchart TD
    A["Certificate Information"] --> B["CA Signing Process"]
    C["CA Private Signing Key"] --> B
    B --> D["Digitally Signed Certificate"]
    D --> E["Client Receives Certificate"]
    F["Trusted CA Public Key"] --> G["Signature Verification"]
    E --> G
    G --> H{"Signature Valid?"}
    H -->|Yes| I["Continue Certificate Validation"]
    H -->|No| J["Reject Certificate"]
```

A valid signature is necessary but not sufficient for accepting a certificate.

Clients must also check identity, validity, certificate constraints, trust paths, and other applicable validation requirements.

# 🗁 Certificate Authority and Certificate Signing Requests

A CSR is submitted to a CA to request certificate issuance.

The CSR typically contains:

* Public key.
* Subject information.
* Requested SAN entries.
* Requested extensions.
* A proof-of-possession signature.

The CA validates the request and determines which fields and extensions will be included in the issued certificate.

Example CSR generation:

```bash
openssl req \
  -new \
  -newkey rsa:2048 \
  -nodes \
  -keyout server-key.pem \
  -out server.csr \
  -subj "/CN=example.com" \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com"
```

Inspect the CSR:

```bash
openssl req \
  -in server.csr \
  -noout \
  -text
```

The private key remains with the requester and must be protected.

# 🗁 Certificate Revocation Responsibilities

A CA may revoke a certificate when it should no longer be considered valid.

Common reasons include:

* Private-key compromise.
* Incorrect certificate issuance.
* Domain control changes.
* Unauthorized certificate issuance.
* Organizational changes.
* Security-policy violations.

A CA can publish revocation information through:

**Certificate Revocation Lists (CRLs)**

A CA signs and publishes a list of revoked certificates.

**Online Certificate Status Protocol (OCSP)**

A relying party can request certificate status information from an OCSP responder.

**OCSP Stapling**

A TLS server periodically obtains a signed OCSP response and sends it to clients during the TLS handshake when supported and configured.

This can reduce the need for clients to contact the CA's OCSP responder directly.

Revocation checking is not implemented identically by every client, so applications must understand the behavior of their actual TLS stack and trust environment.

# 🗁 Certificate Authority Compromise

A CA compromise is a serious PKI security incident.

An attacker who gains unauthorized access to a CA's signing capabilities may issue fraudulent certificates.

Potential consequences include:

* Impersonation of legitimate websites.
* Unauthorized certificates for protected domains.
* Man-in-the-middle opportunities.
* Compromised internal service authentication.
* Loss of confidence in the affected CA hierarchy.

Defensive measures include:

* Protecting CA private keys with HSMs.
* Restricting certificate issuance permissions.
* Using isolated signing infrastructure.
* Monitoring certificate issuance.
* Auditing CA operations.
* Maintaining incident-response procedures.
* Revoking compromised intermediate certificates.
* Replacing affected trust anchors when necessary.
* Monitoring Certificate Transparency logs for unexpected public certificates.

# 🗁 Certificate Transparency

Certificate Transparency (CT) is a framework that makes the issuance of publicly trusted TLS certificates more observable.

Publicly trusted certificate issuance is recorded in publicly auditable, append-only logs.

This helps domain owners, security researchers, and monitoring services identify unexpected certificate issuance.

A simplified workflow:

```mermaid
sequenceDiagram
    participant CA as Certificate Authority
    participant CT as CT Log
    participant M as Monitoring Service
    participant O as Domain Owner

    CA->>CT: Submit Certificate or Precertificate
    CT->>CA: Signed Certificate Timestamp
    CT->>CT: Record Entry
    M->>CT: Monitor Certificate Entries
    CT-->>M: New Certificate Information
    M->>O: Report Unexpected Certificate
```

Certificate Transparency improves visibility, but it does not replace certificate validation or CA security controls.

# 🗁 ACME Protocol

The Automatic Certificate Management Environment (ACME) protocol automates certificate issuance and renewal.

ACME is widely used by services such as Let's Encrypt.

An ACME client communicates with an ACME server and proves control over a domain through supported challenge methods.

Common challenge types include:

**HTTP-01**

The ACME client makes a token available through a specific HTTP path on the domain.

**DNS-01**

The client creates a specific DNS TXT record to demonstrate domain control.

**TLS-ALPN-01**

The client uses a specially configured TLS endpoint to complete domain validation.

A typical automated workflow:

```mermaid
flowchart TD
    A["ACME Client"] --> B["Request Certificate"]
    B --> C["ACME Server Issues Challenge"]
    C --> D["Client Completes Challenge"]
    D --> E["CA Validates Domain Control"]
    E --> F["Certificate Issued"]
    F --> G["Install Certificate"]
    G --> H["Schedule Automatic Renewal"]
```

ACME automation reduces manual certificate-management work and helps prevent expiration-related outages.

# 🗁 Let's Encrypt

Let's Encrypt is a public certificate authority that provides automated Domain Validated certificates.

It supports ACME-based certificate issuance and renewal.

Common characteristics include:

* Automated certificate issuance.
* Domain-control validation.
* Widely supported HTTPS certificates.
* ACME client integration.
* Automated renewal workflows.

A common ACME client is Certbot.

Example installation and issuance workflows depend on the operating system and web server.

A typical Certbot command for an Nginx-managed website is:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Check certificate status:

```bash
sudo certbot certificates
```

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Production deployments should verify that renewal scheduling, certificate installation, and service reloads work correctly.

# 🗁 Certificate Authority Security Best Practices

* Protect root CA private keys using strong isolation and access controls.
* Use intermediate CAs for routine certificate issuance.
* Keep certificate issuance permissions limited.
* Validate domain ownership before public certificate issuance.
* Maintain accurate certificate issuance records.
* Monitor public Certificate Transparency logs.
* Use suitable certificate profiles and constraints.
* Revoke certificates when compromise or misissuance requires it.
* Secure OCSP and CRL infrastructure.
* Automate certificate renewal where practical.
* Maintain CA incident-response and recovery procedures.
* Audit CA operations regularly.
* Distribute private CA trust anchors through controlled mechanisms.
* Never distribute CA private keys to ordinary application servers.

# 🗁 Common Certificate Authority Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Trusting every self-signed certificate | Removes meaningful identity verification |
| Sharing root CA private keys | Creates a major compromise risk |
| Using the root CA for routine issuance | Increases exposure of the primary trust anchor |
| Ignoring certificate expiration | Causes TLS connection failures |
| Skipping hostname validation | Allows identity impersonation |
| Treating a valid signature as complete validation | Ignores identity, validity, and policy checks |
| Failing to monitor issuance | Delays detection of unauthorized certificates |
| Assuming private CA certificates are publicly trusted | Causes trust failures on unmanaged clients |

# 🗁 Final Recommendations

Certificate authorities are fundamental components of the certificate-based trust model used by TLS.

For secure application and infrastructure development:

1. Understand root and intermediate CA responsibilities.
2. Distinguish public and private certificate authorities.
3. Understand DV, OV, and EV validation.
4. Learn how CSRs are generated and processed.
5. Understand certificate signing and chain validation.
6. Protect CA private keys.
7. Monitor certificate issuance and revocation.
8. Use Certificate Transparency monitoring for public domains.
9. Automate certificate issuance and renewal using ACME.
10. Maintain a complete certificate inventory.

A certificate authority establishes a trusted relationship between an identity and a public key, but secure communication still depends on correct certificate validation and private-key protection.

# TLS Certificates

A TLS certificate is a digitally signed electronic document that binds a public key to an identity.

Certificates enable clients to verify the identity of servers and establish trust before exchanging sensitive information.

They are essential to HTTPS, secure APIs, database connections, and other TLS-protected communication systems.

TLS commonly uses X.509 certificates, which follow a standardized structure for representing identities, public keys, validity periods, and digital signatures.

# 🗁 What Is a TLS Certificate?

A TLS certificate contains information that associates a public key with an identity.

For an HTTPS website, the certificate typically identifies one or more DNS hostnames.

For example:

```text
Domain: api.example.com
Public Key: Server's Public Key
Issuer: Example Certificate Authority
Valid From: 2026-01-01
Valid Until: 2026-04-01
Signature: Certificate Authority's Digital Signature
```

When a browser connects to `api.example.com`, it validates the certificate and verifies that the server possesses the corresponding private key.

A certificate does not contain the server's private key.

# 🗁 Why TLS Certificates Are Important

TLS certificates provide the foundation for certificate-based authentication.

They help establish:

* Server identity.
* Public-key authenticity.
* Trust through certificate authorities.
* Secure TLS handshake authentication.
* Protection against certain man-in-the-middle attacks.

Without proper certificate validation, a client may unknowingly establish a connection with an impersonating server.

# 🗁 How TLS Certificates Work

A certificate authority (CA) issues a certificate by signing a certificate request or otherwise validating and signing certificate information according to its issuance process.

The server installs the certificate and retains the corresponding private key.

During a TLS handshake:

1. The server sends its certificate chain.
2. The client validates the certificate chain.
3. The client checks the requested hostname.
4. The client checks certificate validity and usage.
5. The server proves possession of the associated private key.
6. The TLS handshake completes if the required checks succeed.

```mermaid id="v8q2xm"
sequenceDiagram
    participant C as Client
    participant S as Server
    participant CA as Certificate Authority

    Note over S,CA: Certificate issued before connection
    S->>CA: Certificate Signing Request
    CA->>S: Signed Certificate
    C->>S: Initiate TLS Connection
    S->>C: Certificate Chain
    C->>C: Validate Chain and Hostname
    S->>C: CertificateVerify Proof
    C->>C: Verify Signature
    Note over C,S: Authenticated TLS Handshake Continues
```

The certificate authority does not normally participate in every TLS connection. Its signature is verified using trusted CA certificates already available to the client.

# 🗁 X.509 Certificate Format

X.509 is the standard certificate format commonly used by TLS.

An X.509 certificate contains several fields.

| Field | Description |
|---|---|
| Version | X.509 certificate version |
| Serial Number | Unique identifier assigned by the issuer |
| Signature Algorithm | Algorithm used by the issuer to sign the certificate |
| Issuer | Certificate authority that issued the certificate |
| Validity | Certificate start and expiration timestamps |
| Subject | Identity associated with the certificate |
| Subject Public Key Info | Public key and associated algorithm information |
| Extensions | Additional certificate constraints and identity information |
| Signature Value | Issuer's digital signature |

Modern TLS certificates commonly use X.509 version 3, which supports extensions such as Subject Alternative Name and Key Usage.

# 🗁 Certificate Subject

The Subject field identifies the entity associated with a certificate.

Historically, a certificate's Common Name (CN) was frequently used to identify a hostname.

Modern TLS hostname validation relies on the Subject Alternative Name (SAN) extension instead.

For example:

```text
Subject:
    CN=example.com

Subject Alternative Name:
    DNS:example.com
    DNS:www.example.com
    DNS:api.example.com
```

The certificate can therefore represent multiple DNS names.

Do not rely on the Common Name as a replacement for SAN hostname validation.

# 🗁 Subject Alternative Name (SAN)

Subject Alternative Name is an X.509 extension that specifies the identities for which a certificate is valid.

Common SAN types include:

* DNS names.
* IP addresses.
* Email addresses.
* Uniform Resource Identifiers.

For HTTPS hostname verification, DNS SAN entries are particularly important.

Example:

```text
X509v3 Subject Alternative Name:
    DNS:example.com
    DNS:www.example.com
    DNS:api.example.com
```

A certificate containing `DNS:api.example.com` can authenticate that hostname when the remaining certificate and TLS validation requirements are satisfied.

# 🗁 Certificate Validity Period

A certificate includes two timestamps:

* Not Before: The beginning of the certificate's validity period.
* Not After: The end of the certificate's validity period.

Example:

```text
Validity:
    Not Before: Jan 01 00:00:00 2026 GMT
    Not After : Apr 01 00:00:00 2026 GMT
```

A client should reject a certificate that is not currently valid according to its configured validation policy.

Certificate validity periods should be monitored to prevent unexpected service interruptions.

# 🗁 Certificate Public Key and Private Key

TLS certificates contain public keys.

The corresponding private key is kept separately and must remain confidential.

```mermaid id="f7j3kp"
flowchart TD
    A["Generate Key Pair"] --> B["Public Key"]
    A --> C["Private Key"]
    B --> D["Certificate Signing Request"]
    D --> E["Certificate Authority"]
    E --> F["Signed TLS Certificate"]
    F --> G["Install Certificate on Server"]
    C --> H["Secure Private Key Storage"]
    G --> I["TLS Authentication"]
    H --> I
```

The public key is shared through the certificate.

The private key is used to perform cryptographic operations required by the selected authentication mechanism.

For example, during a typical TLS 1.3 certificate-authenticated handshake, the server uses its private signing key to produce a CertificateVerify signature.

The private key should never be included in a certificate or exposed to clients.

# 🗁 Certificate Signing Request (CSR)

A Certificate Signing Request (CSR) is a request containing information used to obtain a signed certificate from a certificate authority.

It generally includes:

* Requested subject information.
* Requested public key.
* Requested certificate extensions.
* A signature created using the corresponding private key.

A CSR does not contain the private key.

Example using OpenSSL:

```bash
openssl req \
  -new \
  -newkey rsa:2048 \
  -nodes \
  -keyout server-key.pem \
  -out server.csr \
  -subj "/CN=example.com"
```

This generates a private key and a CSR.

The command uses `-nodes` to leave the generated private key unencrypted. This is convenient for an isolated demonstration but requires strict filesystem protection. Production private-key storage should follow the deployment's key-protection requirements.

For modern certificate requests, configure SAN entries explicitly rather than relying only on the Common Name.

# 🗁 Generate a Private Key and CSR with SAN

Create an OpenSSL configuration file:

```ini
[req]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = req_ext

[dn]
CN = example.com

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = example.com
DNS.2 = www.example.com
DNS.3 = api.example.com
```

Generate the private key and CSR:

```bash
openssl req \
  -new \
  -newkey rsa:2048 \
  -nodes \
  -keyout server-key.pem \
  -out server.csr \
  -config openssl.cnf
```

Inspect the CSR:

```bash
openssl req \
  -in server.csr \
  -noout \
  -text
```

The resulting CSR contains the requested SAN information.

The certificate authority decides which requested names and extensions it will include in the issued certificate.

# 🗁 Certificate Types

TLS certificates can be classified according to validation level, identity coverage, or issuance model.

**Domain Validated (DV)**

The certificate authority verifies control over the requested domain.

Commonly used for:

* Personal websites.
* Business websites.
* APIs.
* Web applications.

**Organization Validated (OV)**

The certificate authority performs additional checks to validate the organization associated with the certificate.

Commonly used for organizational websites and services.

**Extended Validation (EV)**

The certificate authority performs more extensive identity verification under the applicable CA/Browser Forum requirements.

EV does not provide stronger TLS encryption than a properly configured DV or OV certificate.

# 🗁 Certificate Coverage Types

| Certificate Type | Coverage |
|---|---|
| Single-Domain | One specific DNS hostname |
| Wildcard | Multiple matching subdomains at a particular DNS level |
| Multi-Domain (SAN) | Multiple explicitly listed identities |
| IP Address Certificate | An IP address included as an IP SAN |

Examples:

```text
Single-Domain:
    api.example.com

Wildcard:
    *.example.com

Multi-Domain:
    example.com
    api.example.com
    example.net
```

A wildcard certificate for `*.example.com` generally matches `api.example.com`, but not `example.com` or `v2.api.example.com`.

# 🗁 Certificate Chain of Trust

A TLS server commonly sends its leaf certificate along with intermediate CA certificates needed to build a chain toward a trusted root.

The client validates this chain using its configured trust store.

```mermaid id="x2k9wv"
flowchart TD
    A["Trusted Root CA"] --> B["Intermediate CA"]
    B --> C["Server Certificate"]
    C --> D["api.example.com"]
    E["Client Trust Store"] --> A
    D --> F["TLS Certificate Validation"]
```

A root CA is generally distributed through operating system, browser, or application trust stores.

The server usually sends the required intermediate certificates but does not need to send the root certificate.

The client must validate the chain and the certificate's intended identity.

# 🗁 Certificate Extensions

X.509 extensions provide additional information and constraints.

Important extensions include:

| Extension | Purpose |
|---|---|
| Subject Alternative Name | Identifies DNS names and other supported identities |
| Basic Constraints | Indicates whether a certificate is a CA certificate |
| Key Usage | Defines permitted cryptographic key operations |
| Extended Key Usage | Restricts certificate purposes |
| Subject Key Identifier | Identifies a certificate's public key |
| Authority Key Identifier | Identifies the issuer's signing key |
| CRL Distribution Points | Provides certificate revocation-list locations |
| Authority Information Access | Provides information such as issuer certificate locations and OCSP endpoints |

For a typical TLS server certificate, relevant usage extensions commonly permit digital signatures and include the server authentication extended key usage.

Actual certificate profiles depend on the intended application and applicable standards.

# 🗁 Certificate Revocation

A certificate may need to be revoked before its expiration date.

Reasons include:

* Private key compromise.
* Incorrect certificate issuance.
* Domain ownership changes.
* Certificate authority security incidents.
* Changes in organizational requirements.

Two established certificate revocation mechanisms are:

**Certificate Revocation List (CRL)**

A signed list of certificates that a certificate authority has revoked.

**Online Certificate Status Protocol (OCSP)**

A protocol that allows a client or other relying party to obtain certificate status information from an OCSP responder.

Certificate revocation checking behavior varies by client, platform, and deployment policy. Do not assume every TLS client performs identical real-time revocation checks.

# 🗁 Certificate Lifecycle

Certificates require ongoing management.

A typical lifecycle includes:

```mermaid id="m3z7qa"
flowchart TD
    A["Generate Private Key"] --> B["Create CSR"]
    B --> C["Submit Certificate Request"]
    C --> D["CA Validates Identity"]
    D --> E["Certificate Issued"]
    E --> F["Install Certificate"]
    F --> G["Monitor Validity"]
    G --> H{"Renewal or Revocation Required?"}
    H -->|Renewal| B
    H -->|Revocation| I["Revoke Certificate"]
    I --> J["Retire Certificate and Key"]
```

Good certificate management includes:

* Secure private-key generation.
* Controlled certificate issuance.
* Secure certificate installation.
* Expiration monitoring.
* Automated renewal.
* Revocation when required.
* Secure key retirement.

# 🗁 Inspect a TLS Certificate Using OpenSSL

OpenSSL can display the details of a certificate.

Inspect a local certificate:

```bash
openssl x509 \
  -in server-cert.pem \
  -noout \
  -text
```

Display its subject:

```bash
openssl x509 \
  -in server-cert.pem \
  -noout \
  -subject
```

Display its issuer:

```bash
openssl x509 \
  -in server-cert.pem \
  -noout \
  -issuer
```

Display its validity dates:

```bash
openssl x509 \
  -in server-cert.pem \
  -noout \
  -dates
```

Display its SAN extension:

```bash
openssl x509 \
  -in server-cert.pem \
  -noout \
  -ext subjectAltName
```

These commands help administrators inspect certificate identity, issuer, validity, and extension information.

# 🗁 Inspect a Remote Server Certificate

Retrieve certificate information from a remote TLS endpoint:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -showcerts
```

To inspect the leaf certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null |
openssl x509 -noout -subject -issuer -dates
```

For hostname and certificate-chain verification, use:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -verify_hostname example.com \
  -verify_return_error
```

The verification result also depends on the trust store available to the OpenSSL environment.

# 🗁 Common Certificate Problems

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Certificate expired | Renewal was missed | Renew and deploy the certificate |
| Hostname mismatch | SAN does not include requested hostname | Obtain a correctly issued certificate |
| Untrusted issuer | Missing or untrusted CA chain | Configure a trusted certificate chain |
| Missing intermediate | Server does not provide required intermediate certificates | Install the complete intermediate chain |
| Private key mismatch | Certificate and private key belong to different key pairs | Install the matching private key |
| Invalid certificate signature | Certificate or chain validation failure | Investigate issuance and trust configuration |
| Weak key or algorithm | Outdated cryptographic configuration | Replace with suitable modern cryptographic parameters |
| Revoked certificate | CA revoked the certificate | Obtain and deploy a valid replacement |

# 🗁 TLS Certificate Security Best Practices

* Obtain certificates from trusted certificate authorities.
* Use SAN entries for hostname identification.
* Validate certificate chains.
* Validate the requested hostname.
* Protect private keys from unauthorized access.
* Use appropriate cryptographic key sizes and algorithms.
* Automate certificate issuance and renewal.
* Monitor certificate expiration.
* Revoke compromised or incorrectly issued certificates.
* Avoid sharing private keys unnecessarily.
* Use separate certificates and keys where practical.
* Restrict certificate issuance permissions.
* Keep certificate-management software updated.
* Maintain an inventory of active certificates.

# 🗁 Final Recommendations

TLS certificates establish the identity-to-public-key relationship required for certificate-based authentication.

For modern application development:

1. Understand the X.509 certificate structure.
2. Learn how certificate signing requests work.
3. Understand certificate authorities and trust chains.
4. Use SAN for hostname verification.
5. Protect private keys.
6. Validate certificate chains and validity periods.
7. Understand certificate revocation mechanisms.
8. Automate certificate renewal.
9. Inspect certificates using OpenSSL.
10. Monitor certificate lifecycle events.

A TLS certificate is only trustworthy when its chain, identity, validity, intended usage, and associated cryptographic proof are correctly verified.

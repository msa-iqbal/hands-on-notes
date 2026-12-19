# SSL vs TLS

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols designed to protect communication over networks.

TLS is the modern successor to SSL. Although people still commonly use the term SSL, current secure implementations should use TLS rather than obsolete SSL versions.

For example, expressions such as *SSL certificate*, *SSL connection*, and *SSL configuration* are still widely used in documentation and infrastructure tools, even when the underlying technology is TLS.

# 🗁 What Is SSL?

SSL was developed by Netscape to provide secure communication over computer networks.

Its purpose was to protect transmitted information through encryption, authentication, and integrity mechanisms.

SSL introduced the foundation for secure web communication.

However, SSL versions contain security weaknesses and are no longer suitable for modern production environments.

Historical SSL versions include:

* SSL 1.0: Never publicly released as a production protocol.
* SSL 2.0: Released in 1995 and subsequently deprecated.
* SSL 3.0: Released in 1996 and later deprecated.

SSL 2.0 and SSL 3.0 should not be enabled in modern systems.

# 🗁 What Is TLS?

TLS is the successor to SSL.

It provides cryptographic protection for communication between applications over a network.

TLS improves security, cryptographic design, protocol negotiation, and authentication compared with historical SSL versions.

Modern TLS versions include:

* TLS 1.0.
* TLS 1.1.
* TLS 1.2.
* TLS 1.3.

TLS 1.0 and TLS 1.1 are deprecated. TLS 1.2 remains supported for compatibility, while TLS 1.3 is the preferred modern version.

# 🗁 SSL vs TLS: Main Differences

| Feature | SSL | TLS |
|---|---|---|
| Full Form | Secure Sockets Layer | Transport Layer Security |
| Developer | Netscape | IETF |
| Protocol Status | Obsolete | Modern security protocol |
| Encryption | Historical cipher designs | Modern cryptographic algorithms |
| Authentication | Certificate-based mechanisms | Certificate-based and PSK-based mechanisms |
| Integrity | Historical MAC mechanisms | Modern authenticated record protection |
| Key Establishment | Older mechanisms | Modern key agreement and derivation |
| Current Recommendation | Do not use | Prefer TLS 1.3 |

TLS is not simply a renamed SSL protocol. It evolved through multiple protocol versions with important changes to cryptographic operations and security properties.

# 🗁 SSL and TLS Version History

The following table summarizes the major protocol versions.

| Version | Release Year | Status |
|---|---:|---|
| SSL 1.0 | Not publicly released | Never deployed as a public standard |
| SSL 2.0 | 1995 | Deprecated |
| SSL 3.0 | 1996 | Deprecated |
| TLS 1.0 | 1999 | Deprecated |
| TLS 1.1 | 2006 | Deprecated |
| TLS 1.2 | 2008 | Supported |
| TLS 1.3 | 2018 | Preferred |

TLS 1.0 and TLS 1.1 were formally deprecated by the IETF.

SSL 2.0 and SSL 3.0 are also prohibited by modern security standards.

# 🗁 TLS Protocol Evolution

```mermaid
flowchart TD
    A["SSL 2.0"] --> B["SSL 3.0"]
    B --> C["TLS 1.0"]
    C --> D["TLS 1.1"]
    D --> E["TLS 1.2"]
    E --> F["TLS 1.3"]
    style A fill:#f8d7da,stroke:#dc3545
    style B fill:#f8d7da,stroke:#dc3545
    style C fill:#f8d7da,stroke:#dc3545
    style D fill:#f8d7da,stroke:#dc3545
    style E fill:#d1e7dd,stroke:#198754
    style F fill:#d1e7dd,stroke:#198754
```

The diagram shows historical progression, not a recommendation to enable intermediate versions.

# 🗁 Major Differences Between TLS 1.2 and TLS 1.3

TLS 1.3 introduced important improvements over TLS 1.2.

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake | More complex negotiation | Simplified handshake |
| Full Handshake | Typically two round trips before application data | Typically one round trip before application data |
| Cipher Suites | Include multiple cryptographic algorithm choices | Primarily specify AEAD and hash choices |
| Key Exchange | Supports several historical mechanisms | Uses ephemeral DH groups or PSK-based modes |
| RSA Key Transport | Supported by some TLS 1.2 configurations | Removed |
| Forward Secrecy | Depends on selected key exchange | Supported through ephemeral DH key exchange |
| Encryption | Supports older modes and modern AEAD | Requires AEAD |
| 0-RTT | Not available | Supported with replay considerations |
| Security Configuration | More compatibility options | More restrictive cryptographic design |

TLS 1.3 reduces protocol complexity and removes several outdated cryptographic options.

# 🗁 Cipher Suite Differences

TLS 1.2 cipher suites can identify multiple cryptographic choices, including:

* Key exchange mechanism.
* Authentication algorithm.
* Symmetric encryption algorithm.
* Message authentication algorithm.

For example:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
```

This indicates ephemeral elliptic-curve Diffie-Hellman key exchange, RSA authentication, AES-128-GCM encryption, and SHA-256 for the relevant TLS PRF/hash operations.

TLS 1.3 uses a simplified cipher-suite naming model.

Examples:

```text
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```

In TLS 1.3, the cipher suite does not specify the key-exchange group or authentication signature algorithm. Those are negotiated separately.

# 🗁 Handshake Differences

TLS 1.2 and TLS 1.3 use different handshake designs.

TLS 1.2 generally requires more handshake round trips than TLS 1.3.

TLS 1.3 streamlines the handshake and encrypts more handshake messages after the initial negotiation.

**Simplified TLS 1.2 handshake:**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello
    S->>C: ServerHello
    S->>C: Certificate
    S->>C: ServerKeyExchange (when required)
    S->>C: ServerHelloDone
    C->>S: ClientKeyExchange
    C->>S: ChangeCipherSpec and Finished
    S->>C: ChangeCipherSpec and Finished
    Note over C,S: Protected application communication
```

The exact TLS 1.2 messages depend on the negotiated cipher suite and authentication configuration.

**Simplified TLS 1.3 handshake:**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello + Key Share
    S->>C: ServerHello + Key Share
    Note over C,S: Derive Handshake Traffic Secrets
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Protected application communication
```

TLS 1.3 uses ephemeral Diffie-Hellman key agreement in its ordinary certificate-authenticated full handshake.

It also supports PSK-based handshakes.

# 🗁 Security Improvements in TLS 1.3

TLS 1.3 removes several older cryptographic mechanisms and simplifies protocol negotiation.

Important improvements include:

* Removal of SSL and obsolete TLS cryptographic mechanisms.
* Removal of RSA key transport.
* Removal of static Diffie-Hellman and static ECDH key exchange.
* Mandatory authenticated encryption for record protection.
* A simplified handshake.
* More extensive handshake encryption.
* Improved key derivation using HKDF.
* Better support for forward secrecy through ephemeral key exchange.
* Reduced opportunities for cryptographic downgrade attacks.

TLS 1.3 also supports 0-RTT early data in certain PSK-based configurations.

Early data can be replayed under some circumstances, so applications must not use it for operations that require replay protection, such as financial transactions or other non-idempotent actions.

# 🗁 SSL Certificate vs TLS Certificate

People commonly use the expression *SSL certificate*, but modern web servers use X.509 certificates with TLS.

A certificate is not inherently an SSL or TLS certificate.

It contains identity information and a public key, along with a certificate authority's digital signature.

A typical HTTPS certificate includes:

* Subject Alternative Names.
* Public key information.
* Issuer.
* Validity period.
* Serial number.
* Signature algorithm.
* Certificate authority signature.

The TLS protocol uses the certificate during authentication.

# 🗁 Why SSL Is Still Mentioned

Although SSL is obsolete, the term remains common in technical terminology.

Examples include:

* SSL certificate.
* SSL termination.
* SSL inspection.
* SSL configuration.
* SSL offloading.
* SSL/TLS encryption.

In modern infrastructure, these terms generally refer to TLS-related functionality.

For example, an administrator may configure SSL termination on Nginx or a load balancer even though the actual connection uses TLS 1.2 or TLS 1.3.

# 🗁 Checking Supported TLS Versions

You can inspect a server's supported TLS versions using OpenSSL.

Check TLS 1.3:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_3
```

Check TLS 1.2:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_2
```

The `-servername` option supplies the hostname through Server Name Indication (SNI).

A successful handshake indicates that the server negotiated the requested version from that testing environment.

# 🗁 Configuring TLS Versions in Node.js

Node.js supports TLS version restrictions through its TLS APIs.

Example:

```javascript
import https from "node:https";
import fs from "node:fs";

const server = https.createServer(
  {
    key: fs.readFileSync("./server-key.pem"),
    cert: fs.readFileSync("./server-cert.pem"),
    minVersion: "TLSv1.2",
    maxVersion: "TLSv1.3"
  },
  (req, res) => {
    res.writeHead(200);
    res.end("Secure HTTPS connection");
  }
);

server.listen(8443);
```

This configuration permits TLS 1.2 and TLS 1.3.

For new deployments, prefer TLS 1.3 where client compatibility and infrastructure support allow it.

# 🗁 Common SSL and TLS Misconceptions

| Misconception | Correct Understanding |
|---|---|
| SSL and TLS are identical | TLS is the successor to SSL |
| SSL 3.0 is acceptable for legacy security | SSL 3.0 is obsolete and insecure |
| An SSL certificate is a separate certificate format | Modern HTTPS commonly uses X.509 certificates with TLS |
| TLS 1.2 is always insecure | Properly configured TLS 1.2 remains supported |
| TLS 1.3 uses RSA key transport | TLS 1.3 removed RSA key transport |
| HTTPS means the website is trustworthy | HTTPS protects the connection, not the website's intent |
| A valid certificate encrypts all application data by itself | TLS uses the certificate for authentication and establishes traffic keys through the handshake |

# 🗁 Best Practices

* Never enable SSL 2.0 or SSL 3.0.
* Disable TLS 1.0 and TLS 1.1.
* Prefer TLS 1.3.
* Support TLS 1.2 when compatibility requires it.
* Use modern authenticated-encryption cipher suites.
* Validate certificate chains and hostnames.
* Protect certificate private keys.
* Use ephemeral key exchange.
* Avoid obsolete cryptographic algorithms.
* Test protocol configurations regularly.
* Keep TLS libraries and server software updated.
* Do not disable certificate verification in production.

# 🗁 Final Recommendations

SSL is a historical protocol family and should not be used in modern production systems.

TLS replaced SSL and continues to evolve to provide secure network communication.

For modern application development:

1. Understand the historical relationship between SSL and TLS.
2. Use TLS 1.3 whenever practical.
3. Retain TLS 1.2 only for necessary compatibility.
4. Disable obsolete SSL and TLS versions.
5. Understand the differences between TLS 1.2 and TLS 1.3.
6. Configure certificates and cipher suites correctly.
7. Test actual server protocol support instead of relying on configuration assumptions.

Remember: when someone says *SSL certificate* today, they generally mean an X.509 certificate used to authenticate a modern TLS connection.

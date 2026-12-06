# TLS Versions

TLS (Transport Layer Security) is a cryptographic protocol that protects communication between clients and servers.

TLS has evolved through multiple versions to improve security, performance, and cryptographic capabilities.

Understanding TLS versions is important when configuring web servers, APIs, reverse proxies, load balancers, and other network services.

Modern deployments should prefer TLS 1.3 and support TLS 1.2 when compatibility requires it.

# 🗁 What Are TLS Versions?

TLS versions define the protocol rules used by communicating parties to establish secure connections.

Each version specifies aspects such as:

* Handshake message formats.
* Cryptographic negotiation.
* Key establishment.
* Authentication.
* Encryption and integrity protection.
* Alert handling.
* Session resumption.

The client and server negotiate a mutually supported version during the TLS handshake.

The selected version determines which protocol features and cryptographic mechanisms are available.

# 🗁 Evolution of SSL and TLS

TLS evolved from the earlier Secure Sockets Layer (SSL) protocol.

The major historical versions include:

| Version | Release Year | Status |
|---|---:|---|
| SSL 2.0 | 1995 | Deprecated and insecure |
| SSL 3.0 | 1996 | Deprecated and insecure |
| TLS 1.0 | 1999 | Deprecated |
| TLS 1.1 | 2006 | Deprecated |
| TLS 1.2 | 2008 | Supported and widely deployed |
| TLS 1.3 | 2018 | Recommended modern version |

SSL is obsolete and should not be enabled.

TLS 1.0 and TLS 1.1 are also deprecated and should not be used in modern deployments.

# 🗁 TLS 1.0

TLS 1.0 was introduced in 1999 as the successor to SSL 3.0.

It introduced improvements to the SSL protocol and provided encrypted communication between clients and servers.

However, TLS 1.0 has several security and cryptographic limitations.

Historical characteristics include:

* Support for older cipher suites.
* Older handshake behavior.
* Legacy cryptographic algorithms.
* Compatibility with outdated systems.

TLS 1.0 is deprecated and should be disabled.

# 🗁 TLS 1.1

TLS 1.1 was introduced in 2006 to address some weaknesses in TLS 1.0.

It included changes to CBC-mode cipher handling and additional protocol protections.

However, it retained many legacy design characteristics.

TLS 1.1 is deprecated and should not be enabled in modern systems.

# 🗁 TLS 1.2

TLS 1.2 was introduced in 2008 and remains widely deployed.

It introduced greater cryptographic flexibility and improvements to the handshake and cipher-suite framework.

Important characteristics include:

* Support for modern cipher suites.
* Improved hash and signature algorithm negotiation.
* Authenticated encryption cipher suites.
* Support for ephemeral Diffie-Hellman key exchange.
* Stronger cryptographic flexibility than earlier versions.

TLS 1.2 can provide strong security when configured with modern cipher suites and secure handshake parameters.

Commonly preferred TLS 1.2 cipher suites include:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
```

These examples combine ephemeral elliptic-curve Diffie-Hellman key exchange, certificate-based authentication, and authenticated encryption.

Actual support depends on the TLS implementation and its configuration.

# 🗁 TLS 1.3

TLS 1.3 was standardized in 2018 and provides a more modern protocol design.

It removes several legacy cryptographic mechanisms and simplifies the handshake.

Important characteristics include:

* Reduced handshake latency.
* Modern authenticated encryption algorithms.
* Ephemeral key exchange by default in certificate-authenticated full handshakes.
* Removal of obsolete cipher suites.
* Simplified cipher-suite negotiation.
* Improved handshake privacy.
* Support for PSK-based session resumption.
* Optional 0-RTT early data.

TLS 1.3 commonly uses:

* AES-128-GCM.
* AES-256-GCM.
* ChaCha20-Poly1305.
* HKDF for key derivation.
* X25519 or supported elliptic-curve groups for key agreement.

TLS 1.3 does not support RSA key transport.

RSA can still be used for certificate-based digital signatures, but not for transporting the TLS 1.3 handshake secret.

# 🗁 TLS 1.2 vs TLS 1.3

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Release | 2008 | 2018 |
| Handshake | More negotiation steps | Simplified handshake |
| Cipher Suites | Include key exchange and authentication identifiers | Specify AEAD and hash |
| RSA Key Transport | Supported in legacy configurations | Not supported |
| Ephemeral Key Exchange | Supported | Standard for full certificate-authenticated handshakes |
| Forward Secrecy | Depends on key exchange | Provided by ephemeral key exchange in full handshakes |
| 0-RTT | Not supported | Supported with replay considerations |
| Legacy Algorithms | More flexibility, including obsolete choices | Removed many legacy choices |
| Typical Usage | Modern compatibility | Preferred modern deployment |

# 🗁 TLS Version Negotiation

The client and server negotiate the TLS version during the handshake.

A simplified negotiation process:

```mermaid id="6y3n0p"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello with Supported Versions
    S->>S: Select Compatible Version
    S->>C: ServerHello with Selected Version
    C->>C: Process Negotiated Parameters
    Note over C,S: Continue TLS Handshake
```

For TLS 1.3, the client advertises supported versions using the `supported_versions` extension.

The server selects a mutually supported version.

If there is no acceptable shared version, the connection fails.

# 🗁 TLS 1.3 Handshake Improvements

TLS 1.3 reduces the number of handshake round trips compared with a typical full TLS 1.2 handshake.

A simplified full TLS 1.3 handshake:

```mermaid id="6cz2rp"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello and Key Share
    S->>C: ServerHello and Key Share
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Encrypted Application Data
```

The client and server derive shared cryptographic secrets using the negotiated key agreement mechanism.

The server's CertificateVerify message proves possession of the private signing key and authenticates the handshake transcript.

The Finished messages provide cryptographic confirmation of the handshake state.

# 🗁 TLS 1.3 Cipher Suites

TLS 1.3 uses a simplified cipher-suite naming system.

A TLS 1.3 cipher suite specifies the authenticated encryption algorithm and hash function used in the TLS key schedule.

Examples:

```text
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```

Unlike TLS 1.2 cipher-suite names, TLS 1.3 cipher suites do not specify the key exchange group or certificate authentication algorithm.

Those parameters are negotiated separately.

For example:

```text
Key Exchange Group: X25519
Certificate Signature: ECDSA
Cipher Suite: TLS_AES_128_GCM_SHA256
```

This separation makes TLS 1.3 cryptographic negotiation more flexible.

# 🗁 TLS 1.3 Key Exchange Groups

TLS 1.3 supports modern key agreement mechanisms.

Common examples include:

| Group | Description |
|---|---|
| X25519 | Elliptic-curve Diffie-Hellman using Curve25519 |
| secp256r1 | NIST P-256 elliptic-curve group |
| secp384r1 | NIST P-384 elliptic-curve group |
| X448 | Elliptic-curve Diffie-Hellman using Curve448 |

The client and server negotiate a compatible group.

Ephemeral key agreement helps provide forward secrecy.

# 🗁 Forward Secrecy

Forward secrecy is a security property that protects previously established session keys even if a server's long-term private key is compromised later.

In TLS, forward secrecy is commonly achieved through ephemeral Diffie-Hellman key exchange.

For example:

```mermaid id="p7f4he"
flowchart TD
    A["Long-Term Authentication Key"] --> B["Authenticate Handshake"]
    C["Ephemeral Client Key"] --> D["Ephemeral Key Agreement"]
    E["Ephemeral Server Key"] --> D
    D --> F["Shared Secret"]
    F --> G["Session Key Derivation"]
    G --> H["Encrypted Communication"]
```

Compromising the long-term authentication key does not normally reveal previously established session secrets when ephemeral key agreement was correctly implemented and ephemeral private values were securely discarded.

Forward secrecy is not guaranteed by every possible TLS 1.3 connection mode.

For example, PSK-only resumption without a fresh Diffie-Hellman exchange does not provide forward secrecy for the resumed connection.

# 🗁 TLS 1.3 Session Resumption

TLS session resumption allows a client and server to establish a subsequent connection without repeating the entire certificate-authenticated handshake.

TLS 1.3 commonly uses resumption through Pre-Shared Keys (PSKs) derived from previously established session secrets.

Benefits include:

* Reduced handshake processing.
* Lower connection latency.
* Reduced computational overhead.
* Improved performance for repeated connections.

When supported, a client may use a PSK with fresh Diffie-Hellman key exchange.

This is commonly called PSK-DHE.

PSK-DHE provides forward secrecy for the resumed connection, unlike PSK-only resumption.

# 🗁 TLS 1.3 Zero Round-Trip Time (0-RTT)

TLS 1.3 supports optional early data, commonly called 0-RTT.

A client that has previously established a session can send certain application data with its initial resumption handshake.

This can reduce connection latency.

However, 0-RTT early data has important security limitations.

In particular, early data can be replayed by an attacker under the protocol's replay model.

Therefore:

* Do not use 0-RTT for non-idempotent operations.
* Avoid using it for financial transactions.
* Avoid using it for account changes.
* Avoid using it for operations that must execute exactly once.
* Apply application-level replay protection where appropriate.
* Disable early data when the application cannot safely tolerate replay.

For sensitive applications, ordinary post-handshake application data is often the safer choice.

# 🗁 TLS Downgrade Attacks

A downgrade attack attempts to force two parties to use an older or weaker protocol version than they would otherwise negotiate.

For example, an attacker may attempt to interfere with negotiation so that a client and server select an obsolete TLS version.

Security improvements in modern TLS versions help protect against downgrade attacks.

Defensive measures include:

* Disable SSL and deprecated TLS versions.
* Use modern TLS implementations.
* Keep cryptographic libraries updated.
* Configure secure protocol negotiation.
* Avoid insecure compatibility settings.
* Monitor unexpected legacy protocol usage.

TLS 1.3 includes downgrade protection mechanisms for version negotiation.

# 🗁 Configure TLS Versions in Nginx

Nginx allows administrators to define supported TLS protocol versions.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;

    ssl_protocols TLSv1.2 TLSv1.3;
}
```

This configuration allows TLS 1.2 and TLS 1.3.

It disables older protocol versions.

The supported protocols also depend on the TLS library used to build Nginx.

# 🗁 Configure TLS Versions in Node.js

Node.js uses its underlying TLS implementation, typically OpenSSL, to provide TLS functionality.

An HTTPS server can restrict its supported protocol versions.

Example:

```javascript
import https from "node:https";
import fs from "node:fs";

const server = https.createServer(
  {
    key: fs.readFileSync("./server-key.pem"),
    cert: fs.readFileSync("./server-cert.pem"),
    minVersion: "TLSv1.2",
    maxVersion: "TLSv1.3",
  },
  (req, res) => {
    res.writeHead(200, {
      "Content-Type": "text/plain",
    });

    res.end("Secure connection");
  }
);

server.listen(443, () => {
  console.log("HTTPS server listening on port 443");
});
```

The configuration allows TLS 1.2 and TLS 1.3.

Avoid disabling certificate verification in TLS clients with options such as `rejectUnauthorized: false`.

# 🗁 Check Supported TLS Versions with OpenSSL

OpenSSL can test a server using a specific TLS version.

Test TLS 1.2:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_2
```

Test TLS 1.3:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_3
```

If a server does not support the requested version, the handshake will fail.

The result also depends on the OpenSSL version, local configuration, and server capabilities.

# 🗁 Common TLS Configuration Mistakes

| Mistake | Consequence | Recommended Action |
|---|---|---|
| Enabling SSL 2.0 or SSL 3.0 | Severe protocol weaknesses | Disable SSL entirely |
| Enabling TLS 1.0 or TLS 1.1 | Deprecated protocol exposure | Disable obsolete versions |
| Disabling TLS 1.2 without checking compatibility | Older supported clients may fail | Evaluate client requirements |
| Assuming TLS 1.3 always provides forward secrecy | PSK-only resumption does not provide it | Understand the negotiated key exchange mode |
| Enabling 0-RTT for every request | Replay-sensitive operations may execute more than once | Restrict early data to safe operations |
| Using outdated TLS libraries | Known vulnerabilities may remain exploitable | Maintain supported libraries |
| Ignoring cipher-suite configuration | Weak compatibility settings may remain | Review supported cryptographic parameters |
| Disabling certificate validation | Enables server impersonation | Validate certificates and hostnames |

# 🗁 TLS Version Selection Best Practices

* Prefer TLS 1.3.
* Support TLS 1.2 when compatibility requires it.
* Disable SSL 2.0 and SSL 3.0.
* Disable TLS 1.0 and TLS 1.1.
* Use maintained TLS libraries.
* Prefer modern authenticated encryption algorithms.
* Use secure ephemeral key exchange.
* Understand session resumption behavior.
* Carefully evaluate 0-RTT requirements.
* Validate certificate chains and hostnames.
* Monitor TLS protocol usage.
* Regularly review server and reverse-proxy configuration.

# 🗁 Final Recommendations

TLS version selection directly affects the security and compatibility of encrypted network communication.

For modern application development and infrastructure management:

1. Understand the evolution of SSL and TLS.
2. Learn the differences between TLS 1.2 and TLS 1.3.
3. Understand protocol version negotiation.
4. Learn TLS 1.3 handshake improvements.
5. Understand cipher-suite negotiation.
6. Learn forward secrecy and key exchange.
7. Understand session resumption and 0-RTT.
8. Disable obsolete protocol versions.
9. Configure TLS consistently across application servers and reverse proxies.
10. Test TLS configuration using OpenSSL and appropriate security testing tools.

TLS 1.3 should be the preferred protocol version, while TLS 1.2 remains a strong compatibility option when configured securely.

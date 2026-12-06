# TLS Cipher Suites

A TLS cipher suite is a named combination of cryptographic algorithms used by TLS to protect communication between clients and servers.

Cipher suites define how TLS performs authenticated encryption and, depending on the protocol version, may also identify key exchange and authentication algorithms.

Understanding cipher suites is important when configuring HTTPS servers, reverse proxies, APIs, and other TLS-enabled applications.

# 🗁 What Is a Cipher Suite?

A cipher suite specifies cryptographic algorithms that TLS uses during secure communication.

Depending on the TLS version, a cipher suite may define:

* Key exchange algorithm.
* Authentication algorithm.
* Symmetric encryption algorithm.
* Message authentication mechanism.
* Hash algorithm.

TLS 1.2 and TLS 1.3 use different cipher-suite naming and negotiation models.

# 🗁 Why Cipher Suites Are Important

Cipher suites determine important cryptographic properties of a TLS connection.

They influence:

* Confidentiality.
* Integrity protection.
* Authentication.
* Cryptographic strength.
* Compatibility.
* Handshake security.

An insecure cipher suite may expose communication to cryptographic weaknesses even when the server uses HTTPS.

Modern TLS configurations should use strong authenticated encryption algorithms and disable obsolete cryptographic options.

# 🗁 Components of TLS 1.2 Cipher Suites

A TLS 1.2 cipher suite can identify several cryptographic components.

Consider:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
```

Its components are:

| Component | Meaning |
|---|---|
| TLS | Transport Layer Security |
| ECDHE | Ephemeral Elliptic-Curve Diffie-Hellman key exchange |
| RSA | RSA-based certificate authentication |
| AES_128_GCM | AES-128 authenticated encryption |
| SHA256 | SHA-256 hash used in the TLS 1.2 PRF |

The suite combines key exchange, authentication, and authenticated encryption.

# 🗁 Key Exchange Algorithms

Key exchange establishes shared secret material between communicating parties.

Common historical and modern mechanisms include:

**RSA Key Transport**

The client encrypts a premaster secret using the server's RSA public key.

This mechanism does not provide forward secrecy and is not supported in TLS 1.3.

**DHE (Ephemeral Diffie-Hellman)**

The client and server perform ephemeral finite-field Diffie-Hellman key agreement.

It can provide forward secrecy.

**ECDHE (Elliptic-Curve Diffie-Hellman Ephemeral)**

The client and server use ephemeral elliptic-curve key agreement to establish shared secret material.

It provides forward secrecy when correctly implemented.

Modern TLS 1.2 deployments commonly prefer ECDHE-based cipher suites.

TLS 1.3 negotiates key exchange groups separately from cipher suites.

# 🗁 Authentication Algorithms

Authentication algorithms help establish the identity of the communicating party.

In certificate-authenticated TLS, the server proves possession of the private key corresponding to its certificate.

Common certificate signature algorithms include:

* RSA signatures.
* ECDSA signatures.
* EdDSA signatures where supported by the TLS implementation and certificate ecosystem.

In TLS 1.2 cipher-suite names, the authentication algorithm may appear explicitly.

For example:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
```

Here, RSA identifies the certificate authentication mechanism.

In TLS 1.3, certificate signature algorithms are negotiated separately through handshake extensions.

# 🗁 Symmetric Encryption Algorithms

TLS uses symmetric authenticated encryption to protect application data.

Common modern algorithms include:

**AES-GCM**

AES-GCM is an Authenticated Encryption with Associated Data (AEAD) construction.

It provides:

* Confidentiality.
* Integrity.
* Authentication of encrypted data.

**ChaCha20-Poly1305**

ChaCha20-Poly1305 is another modern AEAD construction.

It provides strong security and can perform particularly well on systems without dedicated AES hardware acceleration.

Both are widely used in modern TLS configurations.

# 🗁 Message Authentication and AEAD

Older TLS cipher suites may combine encryption with a separate Message Authentication Code (MAC).

For example, some CBC-based cipher suites use HMAC to protect message integrity.

Modern AEAD cipher suites integrate encryption and authentication into a single construction.

Examples include:

* AES-GCM.
* ChaCha20-Poly1305.

AEAD protects both encrypted plaintext and optional associated data.

Associated data is authenticated but not encrypted.

# 🗁 Understanding TLS 1.2 Cipher Suite Names

Consider the following cipher suite:

```text
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
```

Its components are:

```text
TLS       = Transport Layer Security
ECDHE     = Ephemeral elliptic-curve key agreement
RSA       = Certificate authentication
AES_256   = AES with a 256-bit key
GCM       = Galois/Counter Mode authenticated encryption
SHA384    = SHA-384 hash used in the TLS 1.2 PRF
```

The suite combines ephemeral key agreement, RSA authentication, and AES-GCM encryption.

The SHA-384 component identifies the hash used by the TLS 1.2 pseudorandom function in this suite. It does not mean that GCM uses SHA-384 to authenticate application records.

# 🗁 TLS 1.3 Cipher Suites

TLS 1.3 simplifies cipher-suite definitions.

A TLS 1.3 cipher suite specifies:

* Authenticated encryption algorithm.
* Hash algorithm used by the TLS key schedule.

Examples:

```text
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```

Unlike TLS 1.2, TLS 1.3 cipher suites do not specify:

* Key exchange algorithm.
* Certificate authentication algorithm.

These are negotiated separately.

For example:

```text
Cipher Suite:
    TLS_AES_128_GCM_SHA256

Key Exchange Group:
    X25519

Certificate Signature:
    ECDSA
```

This separation simplifies cipher-suite negotiation and provides greater flexibility.

# 🗁 TLS 1.2 vs TLS 1.3 Cipher Suites

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Cipher Suite Scope | Key exchange, authentication, encryption, and hash/PRF selection | AEAD algorithm and hash |
| Key Exchange | Included in suite name | Negotiated separately |
| Authentication | Included in suite name | Negotiated separately |
| Encryption | Specified in suite | Specified in suite |
| AEAD Support | Supported | Required for TLS 1.3 suites |
| CBC Suites | Supported by protocol | Not supported |
| RSA Key Transport | Supported by legacy suites | Not supported |
| Configuration | More suite combinations | Smaller, simplified set |

# 🗁 Recommended TLS 1.2 Cipher Suites

Modern TLS 1.2 configurations should prefer authenticated encryption suites with ephemeral key exchange.

Examples:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
```

These suites provide:

* Ephemeral key agreement.
* Certificate-based authentication.
* Authenticated encryption.
* Forward secrecy when ephemeral secrets are correctly handled.

Actual suite availability depends on the TLS library, certificate type, and server configuration.

# 🗁 Recommended TLS 1.3 Cipher Suites

TLS 1.3 defines a small set of modern cipher suites.

Common choices include:

| Cipher Suite | Encryption | Hash |
|---|---|---|
| TLS_AES_128_GCM_SHA256 | AES-128-GCM | SHA-256 |
| TLS_AES_256_GCM_SHA384 | AES-256-GCM | SHA-384 |
| TLS_CHACHA20_POLY1305_SHA256 | ChaCha20-Poly1305 | SHA-256 |

These suites use authenticated encryption and modern key derivation.

The choice between AES-GCM and ChaCha20-Poly1305 can depend on hardware capabilities and performance characteristics.

# 🗁 Weak and Deprecated Cipher Suites

Some older cipher suites should not be used in modern deployments.

Examples include:

**NULL Encryption**

Provides no encryption.

**Export Cipher Suites**

Designed around obsolete export-era cryptographic restrictions and weak key sizes.

**RC4-Based Suites**

Use RC4, a stream cipher with serious security weaknesses.

**DES and 3DES-Based Suites**

Use obsolete or insufficiently secure block-cipher constructions.

**Anonymous Diffie-Hellman Suites**

Do not provide certificate-based peer authentication.

**CBC-Based Suites**

CBC is not inherently broken, but older TLS CBC constructions have a complicated security history and require careful implementation. Modern AEAD suites are preferred.

Avoid obsolete suites rather than attempting to compensate for their weaknesses through unrelated configuration changes.

# 🗁 Cipher Suite Selection Process

During TLS negotiation, the client advertises supported cipher suites and the server selects a compatible option.

```mermaid id="6p4w2q"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello with Supported Cipher Suites
    S->>S: Evaluate Supported Suites
    S->>C: ServerHello with Selected Suite
    C->>C: Process Selected Parameters
    Note over C,S: Continue TLS Handshake
```

For TLS 1.3, the cipher suite is negotiated separately from the key exchange group and certificate signature algorithm.

The handshake fails if the parties cannot agree on compatible cryptographic parameters.

# 🗁 TLS 1.3 Cryptographic Negotiation

TLS 1.3 separates several cryptographic negotiation parameters.

```mermaid id="1swg1v"
flowchart TD
    A["TLS ClientHello"] --> B["Supported Cipher Suites"]
    A --> C["Supported Key Exchange Groups"]
    A --> D["Supported Signature Algorithms"]
    B --> E["Selected AEAD and Hash"]
    C --> F["Selected Key Exchange Group"]
    D --> G["Selected Signature Algorithm"]
    E --> H["TLS Cryptographic Parameters"]
    F --> H
    G --> H
    H --> I["Secure TLS Handshake"]
```

This design avoids combining unrelated algorithm choices into one large collection of cipher-suite names.

# 🗁 Configure Cipher Suites in Nginx

Nginx supports cipher-suite configuration through its TLS settings.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    ssl_ciphers
        ECDHE-RSA-AES128-GCM-SHA256:
        ECDHE-RSA-AES256-GCM-SHA384:
        ECDHE-ECDSA-AES128-GCM-SHA256:
        ECDHE-ECDSA-AES256-GCM-SHA384;

    ssl_prefer_server_ciphers off;
}
```

The `ssl_ciphers` directive configures TLS 1.2 and earlier cipher suites.

TLS 1.3 cipher suites are controlled separately by the TLS library and its supported configuration interfaces.

Always verify the actual negotiated cipher suite rather than assuming that configuration alone guarantees a particular result.

# 🗁 Configure Cipher Suites in Node.js

Node.js uses its underlying TLS implementation to negotiate cipher suites.

The `ciphers` option can configure TLS 1.2 and earlier cipher suites.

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

    ciphers: [
      "ECDHE-RSA-AES128-GCM-SHA256",
      "ECDHE-RSA-AES256-GCM-SHA384",
      "ECDHE-ECDSA-AES128-GCM-SHA256",
      "ECDHE-ECDSA-AES256-GCM-SHA384",
    ].join(":"),
  },
  (req, res) => {
    res.writeHead(200, {
      "Content-Type": "text/plain",
    });

    res.end("Secure HTTPS connection");
  }
);

server.listen(443);
```

This is an illustrative TLS 1.2 cipher configuration.

TLS 1.3 cipher suites are not controlled by this TLS 1.2 cipher-list setting. Their availability and configuration depend on the Node.js and OpenSSL versions.

# 🗁 Inspect Negotiated Cipher Suites with OpenSSL

OpenSSL can display the negotiated TLS protocol and cipher suite.

Example:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

The output includes information similar to:

```text
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_128_GCM_SHA256
```

To test TLS 1.2 specifically:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_2
```

To test TLS 1.3 specifically:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_3
```

The result depends on the server's supported protocols and the local OpenSSL build.

# 🗁 Common Cipher Suite Configuration Mistakes

| Mistake | Security or Operational Impact | Recommended Action |
|---|---|---|
| Enabling RC4 suites | Exposes obsolete cryptographic weaknesses | Disable RC4 |
| Enabling NULL encryption | Removes confidentiality protection | Use authenticated encryption |
| Using RSA key transport | Does not provide forward secrecy | Prefer ephemeral key exchange |
| Enabling anonymous suites | Does not authenticate the peer | Use certificate-based authentication or an appropriate authenticated mode |
| Using obsolete block ciphers | Introduces unnecessary cryptographic risk | Prefer AES-GCM or ChaCha20-Poly1305 |
| Treating TLS 1.3 suites like TLS 1.2 suites | Causes incorrect configuration | Configure protocol-specific parameters |
| Disabling all compatible suites | Causes handshake failures | Test client compatibility |
| Assuming a configured suite is always selected | Misrepresents actual negotiation | Inspect negotiated connection parameters |

# 🗁 TLS Cipher Suite Security Best Practices

* Prefer TLS 1.3.
* Use TLS 1.2 when compatibility requires it.
* Prefer AES-GCM or ChaCha20-Poly1305.
* Use ephemeral key exchange for forward secrecy.
* Disable obsolete cipher suites.
* Avoid NULL, RC4, DES, and 3DES.
* Avoid anonymous cipher suites.
* Use suitable certificate signature algorithms.
* Keep TLS libraries updated.
* Review cryptographic configuration periodically.
* Test real client and server compatibility.
* Inspect the negotiated cipher suite.
* Avoid unnecessary custom cryptographic implementations.

# 🗁 Final Recommendations

Cipher suites determine important cryptographic properties of TLS connections.

For modern application and infrastructure development:

1. Understand the components of TLS 1.2 cipher suites.
2. Learn the simplified TLS 1.3 cipher-suite model.
3. Understand AEAD encryption.
4. Learn the difference between key exchange and authentication.
5. Prefer modern authenticated encryption algorithms.
6. Understand forward secrecy.
7. Disable weak and obsolete suites.
8. Configure TLS parameters correctly in Nginx and Node.js.
9. Inspect negotiated cipher suites with OpenSSL.
10. Regularly review cryptographic configurations.

A secure TLS connection requires more than selecting a strong cipher suite. Certificate validation, key exchange, protocol version, cryptographic implementation, and private-key protection must all work together.

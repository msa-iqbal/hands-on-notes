# TLS Handshake

The TLS handshake is the process through which a client and server establish the security parameters required for protected communication.

During the handshake, the participants negotiate protocol capabilities, establish shared cryptographic secrets, authenticate identities, and derive traffic keys.

Once the handshake completes successfully, both parties can exchange application data through an encrypted and authenticated channel.

Understanding the TLS handshake is essential for developers, network engineers, and security professionals working with HTTPS, APIs, reverse proxies, databases, and distributed systems.

# 🗁 What Is a TLS Handshake?

A TLS handshake is a sequence of protocol messages exchanged between a client and server before normal protected application communication begins.

Its primary responsibilities are:

* Negotiating the TLS version and cryptographic parameters.
* Selecting compatible cipher suites.
* Establishing shared secret material.
* Authenticating the server.
* Optionally authenticating the client.
* Deriving encryption and integrity-protection keys.
* Confirming that both parties have established the same handshake context.

For example, when a browser opens an HTTPS website, the TLS handshake establishes the cryptographic context used to protect subsequent HTTP requests and responses.

# 🗁 TLS Handshake Participants

A typical TLS connection involves two participants.

**Client**

The application initiating the secure connection.

Examples:

* Web browser.
* Mobile application.
* API client.
* Backend service.
* Database client.

**Server**

The application accepting the secure connection.

Examples:

* Web server.
* API server.
* Reverse proxy.
* Database server.
* Application gateway.

```mermaid id="c9v3wp"
flowchart TD
    A["Client Application"] --> B["TLS Handshake"]
    C["Server Application"] --> B
    B --> D["Negotiate Parameters"]
    D --> E["Establish Shared Secrets"]
    E --> F["Authenticate Peers"]
    F --> G["Derive Traffic Keys"]
    G --> H["Secure Communication"]
```

# 🗁 TLS Handshake Objectives

The handshake establishes several important security properties.

| Objective | Description |
|---|---|
| Protocol Negotiation | Selects a mutually supported TLS version |
| Cipher Suite Negotiation | Selects compatible record-protection algorithms and hash functions |
| Key Establishment | Establishes shared cryptographic secret material |
| Authentication | Verifies the server identity and optionally the client identity |
| Key Derivation | Derives separate cryptographic traffic secrets and keys |
| Handshake Integrity | Protects the handshake transcript against unauthorized modification |

# 🗁 TLS 1.3 Handshake Overview

TLS 1.3 simplifies the handshake compared with earlier TLS versions.

A typical full certificate-authenticated handshake follows these steps:

1. Client sends ClientHello.
2. Server responds with ServerHello.
3. Both parties derive handshake secrets.
4. Server sends encrypted handshake parameters.
5. Server sends its certificate.
6. Server proves possession of the corresponding private key.
7. Server sends a Finished message.
8. Client verifies the server authentication.
9. Client sends its Finished message.
10. Protected application communication begins.

```mermaid id="k2v6az"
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
    Note over C: Validate Certificate and Signature
    C->>S: Finished
    Note over C,S: Application Traffic Secrets Available
    C->>S: Encrypted Application Data
    S->>C: Encrypted Application Data
```

This is a simplified full TLS 1.3 handshake. Optional messages and extensions may change the exact message sequence.

# 🗁 Step 1: ClientHello

The client begins the handshake by sending a ClientHello message.

ClientHello communicates the client's capabilities and negotiation parameters.

Common fields and extensions include:

* Supported TLS versions.
* Client random.
* Supported cipher suites.
* Supported signature algorithms.
* Supported groups.
* Key shares.
* Server Name Indication (SNI).
* Application-Layer Protocol Negotiation (ALPN).

Example conceptual structure:

```text
ClientHello
├── Legacy Version Field
├── Random
├── Session ID
├── Cipher Suites
└── Extensions
    ├── Supported Versions
    ├── Supported Groups
    ├── Key Share
    ├── Signature Algorithms
    ├── Server Name Indication
    └── ALPN
```

The legacy version field is retained for compatibility and does not independently determine the negotiated TLS version in TLS 1.3.

# 🗁 ClientHello Example

A client may advertise:

```text
Supported Versions:
    TLS 1.3
    TLS 1.2

Cipher Suites:
    TLS_AES_128_GCM_SHA256
    TLS_AES_256_GCM_SHA384
    TLS_CHACHA20_POLY1305_SHA256

Supported Groups:
    x25519
    secp256r1

Key Share:
    X25519 Public Key
```

These are illustrative values, not a complete wire-format message.

# 🗁 Step 2: ServerHello

After receiving ClientHello, the server selects compatible cryptographic parameters.

It sends a ServerHello message containing the selected parameters and its key share when using a key-agreement mode that requires one.

ServerHello commonly communicates:

* Selected cipher suite.
* Selected TLS version through extensions.
* Server random.
* Server key share.
* Session-related compatibility information.

Both parties can now calculate shared secret material using their respective private key material and the exchanged public key shares.

# 🗁 Step 3: Shared Secret Establishment

TLS 1.3 commonly uses ephemeral Diffie-Hellman key agreement.

For example, using X25519:

1. Client generates an ephemeral private key and public key.
2. Server generates an ephemeral private key and public key.
3. Client sends its public key share.
4. Server sends its public key share.
5. Each participant combines the received public key with its own private key.
6. Both derive matching shared secret material.

```mermaid id="m8p4zn"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>C: Generate Ephemeral Key Pair
    S->>S: Generate Ephemeral Key Pair
    C->>S: Client Public Key Share
    S->>C: Server Public Key Share
    C->>C: Derive Shared Secret
    S->>S: Derive Shared Secret
    Note over C,S: Matching Shared Secret Material
```

The raw shared secret is not used directly as the final application encryption key.

# 🗁 Step 4: TLS Key Derivation

TLS 1.3 uses HKDF to derive cryptographic secrets from the handshake inputs.

The TLS key schedule incorporates:

* Shared secret material.
* Optional pre-shared-key material.
* Transcript hashes.
* Protocol-defined labels.
* Handshake context.

The resulting secrets are used to derive handshake and application traffic keys.

TLS 1.3 derives separate traffic secrets for each communication direction.

```mermaid id="y7d3qk"
flowchart TD
    A["ECDHE Shared Secret"] --> D["TLS 1.3 Key Schedule"]
    B["Optional PSK"] --> D
    C["Handshake Transcript"] --> D
    D --> E["Handshake Traffic Secrets"]
    D --> F["Application Traffic Secrets"]
    E --> G["Handshake Encryption Keys"]
    F --> H["Client Application Keys"]
    F --> I["Server Application Keys"]
```

This is a conceptual representation of the TLS 1.3 key schedule. The actual derivation includes defined intermediate secrets and transcript-dependent operations.

# 🗁 Step 5: EncryptedExtensions

After ServerHello, TLS 1.3 protects subsequent handshake messages using handshake traffic keys.

The server sends EncryptedExtensions to communicate negotiated extensions and other connection parameters.

Examples include:

* Negotiated application protocol.
* Application-level connection parameters.
* Supported extension responses.

The exact contents depend on the negotiated extensions.

# 🗁 Step 6: Server Certificate

For a certificate-authenticated handshake, the server sends its certificate chain.

The certificate provides the server's public key and identity information.

The client validates the certificate chain against its configured trust anchors and checks whether the certificate is appropriate for the requested server identity.

Important validation checks include:

* Certificate signature validity.
* Certificate chain construction.
* Certificate validity period.
* Hostname matching.
* Key usage and extended key usage.
* Acceptable signature algorithms.
* Trust anchor validation.

A certificate alone does not prove that the current server possesses the corresponding private key.

# 🗁 Step 7: CertificateVerify

The server sends CertificateVerify to demonstrate possession of the private key associated with its certificate.

It signs a value derived from the handshake transcript using the appropriate signature algorithm.

The client verifies the signature using the public key in the certificate.

This binds the server's authentication proof to the current handshake.

It helps prevent an attacker from substituting unrelated handshake messages or impersonating the legitimate certificate holder.

# 🗁 Step 8: Finished Message

The Finished message provides cryptographic confirmation that the sender has correctly established the handshake context.

It contains a verification value derived from the handshake transcript and the relevant handshake traffic secret.

The receiving party verifies this value.

Successful verification demonstrates that the handshake messages have not been modified in a way that would go undetected by the protocol.

Both client and server must complete their respective handshake verification before normal application communication is considered established.

# 🗁 Step 9: Application Data

After successful handshake completion, the client and server can exchange protected application data.

TLS uses the negotiated authenticated-encryption algorithm and derived traffic keys.

Examples include:

* HTTP requests and responses.
* API payloads.
* Authentication information.
* Database queries and results.
* WebSocket messages.

```mermaid id="z3v8cx"
flowchart TD
    A["TLS Handshake"] --> B["Authentication"]
    B --> C["Handshake Verification"]
    C --> D["Application Traffic Keys"]
    D --> E["Encrypt Application Data"]
    E --> F["Transmit Protected Records"]
    F --> G["Authenticate and Decrypt"]
    G --> H["Application Processes Data"]
```

# 🗁 TLS 1.2 Handshake

TLS 1.2 uses a different handshake structure.

A typical full handshake using an ephemeral Diffie-Hellman cipher suite follows this sequence:

1. Client sends ClientHello.
2. Server sends ServerHello.
3. Server sends Certificate.
4. Server sends ServerKeyExchange when required by the selected cipher suite.
5. Server sends ServerHelloDone.
6. Client sends ClientKeyExchange.
7. Client may send Certificate and CertificateVerify if client authentication is requested.
8. Both parties send ChangeCipherSpec and Finished messages.
9. Protected application communication begins.

```mermaid id="v8m2kp"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello
    S->>C: ServerHello
    S->>C: Certificate
    S->>C: ServerKeyExchange
    S->>C: ServerHelloDone
    C->>S: ClientKeyExchange
    C->>S: ChangeCipherSpec
    C->>S: Finished
    S->>C: ChangeCipherSpec
    S->>C: Finished
    Note over C,S: Protected Application Communication
```

This represents a common TLS 1.2 ECDHE-style handshake. Other cipher suites and optional authentication messages produce different sequences.

# 🗁 TLS 1.2 vs TLS 1.3 Handshake

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Full handshake latency | Typically two round trips before application data | Typically one round trip before application data |
| Key exchange | Multiple historical options | Ephemeral DH groups or PSK modes |
| RSA key transport | Supported in some configurations | Removed |
| Handshake encryption | More handshake messages may be unencrypted | Most handshake messages after ServerHello are encrypted |
| Key derivation | TLS PRF | HKDF-based key schedule |
| Cipher suite negotiation | Includes several algorithm choices | Primarily specifies AEAD and hash |
| Forward secrecy | Depends on selected key exchange | Supported through ephemeral DH key exchange |
| 0-RTT | Not supported | Supported with PSK-based early data |

# 🗁 TLS 1.3 Resumption and Pre-Shared Keys

TLS 1.3 supports connection resumption using pre-shared keys (PSKs).

A client and server that previously established a secure connection may use resumption information to establish another connection more efficiently.

PSKs may be established through:

* External pre-shared keys.
* Session resumption using tickets.

TLS 1.3 resumption can reduce handshake overhead.

However, the security properties depend on the selected PSK mode.

In particular:

* PSK with ephemeral Diffie-Hellman can provide forward secrecy.
* PSK-only key establishment does not provide the same forward-secrecy property against later PSK compromise.
* Resumption tickets and associated secrets require secure lifecycle management.

# 🗁 TLS 1.3 0-RTT Early Data

TLS 1.3 supports optional 0-RTT early data for certain resumed connections.

It allows a client to send application data before completing the normal handshake.

This can reduce latency, but early data has replay risks.

An attacker may be able to cause the same early-data request to be processed more than once.

Therefore, applications should only permit suitable replay-safe operations through 0-RTT.

Avoid using early data for:

* Financial transactions.
* Password changes.
* Account deletion.
* One-time token consumption.
* Other operations where duplicate execution could cause harm.

0-RTT does not provide the same forward-secrecy properties as ordinary application traffic established after the handshake.

# 🗁 Server Name Indication (SNI)

SNI is a TLS extension that allows a client to indicate the hostname it wants to reach during the TLS handshake.

It is particularly important when multiple HTTPS websites share the same IP address.

For example:

```text
192.0.2.10
├── api.example.com
├── app.example.com
└── admin.example.com
```

The server can use SNI to select the appropriate certificate and TLS configuration.

Traditional SNI is visible in the ClientHello.

Encrypted ClientHello (ECH) is a newer mechanism designed to protect sensitive ClientHello information, including the real server name, in supported deployments.

# 🗁 Application-Layer Protocol Negotiation (ALPN)

ALPN is a TLS extension that allows the client and server to negotiate the application protocol used after the handshake.

Common examples include:

* HTTP/1.1.
* HTTP/2.
* HTTP/3 in QUIC-based connections.

For example, a browser and server may negotiate HTTP/2 over a TLS connection.

ALPN does not replace TLS authentication or encryption. It selects the application protocol carried by the secure connection.

# 🗁 Client Authentication During TLS Handshake

Traditional HTTPS commonly authenticates the server but does not require the client to provide a certificate.

Some systems require both parties to authenticate.

TLS supports client certificate authentication through a CertificateRequest message.

A simplified mutual TLS sequence:

```mermaid id="x5q2ma"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello
    S->>C: ServerHello
    S->>C: CertificateRequest
    S->>C: Server Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>C: Validate Server
    C->>S: Client Certificate
    C->>S: CertificateVerify
    C->>S: Finished
    Note over C,S: Both Parties Authenticated
```

The exact message order depends on the TLS version and authentication configuration.

# 🗁 Common TLS Handshake Failures

TLS handshakes may fail for several reasons.

| Error or Condition | Possible Cause |
|---|---|
| Certificate expired | Server certificate is outside its validity period |
| Certificate hostname mismatch | Requested hostname does not match certificate identities |
| Unknown certificate authority | Client does not trust the certificate chain |
| Protocol version mismatch | Client and server have no compatible TLS version |
| No shared cipher suite | No compatible cipher suite is available |
| Unsupported key exchange group | Client and server cannot agree on a supported group |
| Invalid certificate signature | Certificate or authentication signature validation fails |
| Client certificate required | Server requires client authentication that was not completed |
| Incorrect system time | Certificate validity checks fail because the clock is inaccurate |
| SNI misconfiguration | Server selects an incorrect certificate or virtual host |

# 🗁 Troubleshooting TLS Handshakes

OpenSSL can help inspect TLS handshakes and certificates.

Check a server's TLS 1.3 support:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_3
```

Check TLS 1.2 support:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_2
```

Display certificate information:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null |
openssl x509 -noout -subject -issuer -dates
```

These commands are useful for diagnosing:

* Negotiated TLS versions.
* Certificate-chain issues.
* Hostname and SNI problems.
* Expired certificates.
* Protocol compatibility.

# 🗁 TLS Handshake Security Best Practices

* Prefer TLS 1.3.
* Support TLS 1.2 when required.
* Disable obsolete SSL and TLS versions.
* Use trusted certificates.
* Validate server identity and certificate chains.
* Prefer secure ephemeral key exchange.
* Use modern authenticated-encryption cipher suites.
* Protect certificate private keys.
* Use secure random number generation.
* Keep TLS libraries updated.
* Monitor handshake failures.
* Configure session resumption securely.
* Restrict 0-RTT to suitable replay-safe operations.
* Avoid disabling certificate verification.
* Test configurations regularly.

# 🗁 Final Recommendations

The TLS handshake is responsible for establishing the cryptographic foundation of secure communication.

For modern application development:

1. Understand ClientHello and ServerHello.
2. Learn how key shares establish shared secret material.
3. Understand the TLS key schedule and HKDF.
4. Understand certificate validation and CertificateVerify.
5. Learn the role of Finished messages.
6. Understand the differences between TLS 1.2 and TLS 1.3 handshakes.
7. Understand session resumption and 0-RTT replay risks.
8. Use authenticated TLS connections instead of custom security protocols.
9. Learn to troubleshoot TLS using OpenSSL and application logs.

A secure TLS connection depends on successful negotiation, correct authentication, safe key establishment, and verification of the handshake transcript.

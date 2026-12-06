# TLS Fundamentals

TLS (Transport Layer Security) is a cryptographic protocol designed to secure communication between applications over a network.

It provides confidentiality, integrity, and authentication through a combination of cryptographic algorithms, digital certificates, key establishment, and authenticated encryption.

TLS is one of the most important security technologies used in modern web applications, APIs, cloud infrastructure, and distributed systems.

For example, when a browser connects to an HTTPS website, TLS establishes a secure communication channel between the browser and the server.

# 🗁 What Is TLS?

TLS is a standardized security protocol that protects data exchanged between two communicating endpoints.

It operates above the transport layer and below application protocols such as HTTP.

Without TLS, network communication may be exposed to attackers who can observe or modify transmitted data.

TLS helps prevent these attacks by encrypting application data and authenticating communication endpoints.

Common TLS applications include:

* HTTPS websites.
* REST and GraphQL APIs.
* Secure database connections.
* SMTP, IMAP, and POP3 over TLS.
* Secure WebSocket connections.
* Microservice communication.
* Cloud application communication.

# 🗁 Why TLS Is Important

Consider a user logging into an application without encrypted communication.

The login request may contain sensitive information such as:

* Username.
* Password.
* Session cookies.
* Authentication tokens.
* Personal information.

An attacker positioned on the communication path may be able to inspect or modify unprotected traffic.

TLS establishes a protected channel to reduce these risks.

```mermaid id="q6r9pu"
flowchart TD
    A["Client Application"] --> B["TLS Handshake"]
    B --> C["Authenticate Server"]
    C --> D["Establish Cryptographic Secrets"]
    D --> E["Encrypted Communication"]
    E --> F["Server Application"]
```

TLS protects data in transit. It does not automatically protect information stored on servers, prevent application vulnerabilities, or guarantee that the communicating endpoint itself is trustworthy.

# 🗁 Core Security Properties of TLS

TLS provides three fundamental security properties.

**Confidentiality**

TLS encrypts application data so that unauthorized network observers cannot read its contents.

**Integrity**

TLS detects unauthorized modifications to protected records.

**Authentication**

TLS authenticates the server through certificate-based authentication and cryptographic proof of private-key possession.

Mutual TLS (mTLS) can additionally authenticate the client.

# 🗁 TLS Architecture

TLS is positioned between application protocols and the underlying transport mechanism.

For traditional HTTPS over TCP:

```mermaid id="c5g4sa"
flowchart TD
    A["Application Layer"] --> B["HTTP"]
    B --> C["TLS"]
    C --> D["TCP"]
    D --> E["IP"]
    E --> F["Network Interface"]
```

The application sends data through TLS, which protects it before passing the resulting records to the transport layer.

TLS 1.3 is also used with QUIC, where TLS handshake functionality is integrated into the QUIC transport protocol rather than operating as a separate TLS-over-TCP layer.

# 🗁 Main TLS Components

TLS consists of several important protocol components.

| Component | Responsibility |
|---|---|
| Handshake Protocol | Negotiates security parameters and establishes cryptographic secrets |
| Record Protection | Protects application and protocol data using authenticated encryption |
| Alert Protocol | Communicates protocol errors and connection closure |
| Change Cipher Spec | Legacy compatibility mechanism; its role is limited in TLS 1.3 |

The Handshake Protocol is responsible for establishing the security context.

The record-protection mechanism uses the resulting cryptographic secrets to protect communication.

# 🗁 TLS Handshake Overview

The TLS handshake establishes the cryptographic parameters required for secure communication.

A simplified TLS 1.3 handshake follows this sequence:

1. Client sends a ClientHello containing supported parameters and a key share.
2. Server responds with ServerHello and its key share.
3. Both parties derive shared cryptographic secrets.
4. Server sends encrypted handshake messages.
5. Server provides its certificate and proves possession of its private key.
6. Client validates the server's identity and authentication.
7. Both parties exchange Finished messages.
8. Protected application communication begins.

```mermaid id="h8v2mx"
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello + Key Share
    S->>C: ServerHello + Key Share
    Note over C,S: Derive Handshake Secrets
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Application Traffic Secrets Established
    C->>S: Encrypted Application Data
    S->>C: Encrypted Application Data
```

This illustrates a typical full TLS 1.3 handshake without a HelloRetryRequest or optional client-certificate authentication.

# 🗁 TLS Encryption Model

TLS uses asymmetric cryptography and symmetric cryptography for different purposes.

**Asymmetric Cryptography**

Used for authentication and key establishment.

Examples:

* RSA signatures.
* ECDSA signatures.
* Ed25519 signatures.
* ECDHE key agreement.
* X25519 key agreement.

**Symmetric Cryptography**

Used to protect application data efficiently.

Examples:

* AES-GCM.
* ChaCha20-Poly1305.

The TLS handshake establishes shared secrets, and the TLS key schedule derives traffic keys from them.

```mermaid id="t3n7wp"
flowchart TD
    A["Asymmetric Authentication and Key Agreement"] --> B["Shared Secret Material"]
    B --> C["TLS Key Schedule"]
    C --> D["Client Traffic Keys"]
    C --> E["Server Traffic Keys"]
    D --> F["Authenticated Encryption"]
    E --> F
    F --> G["Protected Application Data"]
```

TLS does not normally use asymmetric encryption to encrypt every application message. Symmetric authenticated encryption is used because it is much more efficient for bulk data protection.

# 🗁 TLS Certificates

A TLS certificate is a digitally signed document that binds a public key to an identity.

For a typical HTTPS server certificate, the identity includes one or more DNS names.

A certificate generally contains:

* Subject information.
* Subject public key.
* Issuer information.
* Validity period.
* Serial number.
* Subject Alternative Name (SAN).
* Signature algorithm information.
* Certificate authority signature.

The client validates the certificate chain and checks that the requested hostname matches an appropriate certificate identity.

A valid certificate alone is not sufficient: the server must also prove possession of the corresponding private key during the handshake.

# 🗁 Certificate Validation

A TLS client should validate the server certificate before trusting the connection.

Important checks include:

* Certificate chain validation.
* Trusted certificate authority.
* Certificate validity period.
* Hostname verification.
* Certificate signature verification.
* Appropriate certificate usage.
* Acceptable cryptographic algorithms.

For example, a certificate issued for `api.example.com` should not automatically be trusted for an unrelated hostname.

Disabling certificate validation removes an important security property and can expose communication to man-in-the-middle attacks.

# 🗁 TLS Key Establishment

TLS establishes cryptographic secrets through key-agreement mechanisms.

Modern TLS configurations commonly use ephemeral Diffie-Hellman key exchange.

Examples include:

* X25519.
* ECDHE with NIST P-256.
* Other supported and appropriately configured elliptic-curve groups.

TLS 1.3 can also support pre-shared-key (PSK) modes.

The resulting shared secret material is processed through the TLS key schedule, which uses HKDF to derive handshake and application traffic secrets.

The derived traffic keys are separate for client-to-server and server-to-client communication.

# 🗁 Forward Secrecy

Forward Secrecy protects previously established session communications against certain later compromises of long-term authentication keys.

TLS commonly achieves this through ephemeral key agreement.

Temporary private key material is generated for the connection and should be discarded after its use.

If the server's long-term certificate private key is compromised later, previously recorded sessions should remain protected under the assumptions of the protocol and implementation.

Forward secrecy does not protect against compromise of the actual endpoint while session secrets are in use.

# 🗁 TLS and HTTPS

HTTPS means HTTP communication protected by TLS.

It provides a secure channel between a client and a server.

The browser typically validates the server certificate before sending sensitive application data.

```mermaid id="w7k2bn"
sequenceDiagram
    participant B as Browser
    participant S as Web Server

    B->>S: TCP Connection
    B->>S: TLS ClientHello
    S->>B: TLS Handshake Response
    Note over B,S: Authenticate Server and Establish Keys
    B->>S: Encrypted HTTP Request
    S->>B: Encrypted HTTP Response
```

HTTPS protects the communication channel, but application security still requires:

* Secure authentication.
* Proper authorization.
* Input validation.
* Output encoding.
* Secure session management.
* CSRF protection where applicable.
* Secure cookie configuration.
* Protection against injection vulnerabilities.

# 🗁 TLS and Application Protocols

TLS can secure multiple application protocols.

| Protocol | Secure Usage | Common Port |
|---|---|---:|
| HTTP | HTTPS | 443 |
| SMTP | SMTP with STARTTLS or implicit TLS | 25, 465, 587 |
| IMAP | IMAPS or STARTTLS | 993, 143 |
| POP3 | POP3S or STARTTLS | 995, 110 |
| LDAP | LDAPS or StartTLS | 636, 389 |
| PostgreSQL | PostgreSQL with TLS | 5432 |
| MQTT | MQTT over TLS | 8883 |
| WebSocket | WSS | 443 |

Port numbers are common defaults, not proof that a connection actually uses TLS. The protocol configuration determines whether communication is protected.

# 🗁 TLS in Node.js

Node.js provides TLS functionality through the `node:tls` module.

Example of a basic TLS server:

```javascript
import tls from "node:tls";
import fs from "node:fs";

const server = tls.createServer(
  {
    key: fs.readFileSync("./server-key.pem"),
    cert: fs.readFileSync("./server-cert.pem"),
    minVersion: "TLSv1.2"
  },
  (socket) => {
    console.log("Secure connection established");

    socket.write("Secure TLS connection\n");

    socket.end();
  }
);

server.listen(8443, () => {
  console.log("TLS server listening on port 8443");
});
```

This example requires a suitable certificate and private key.

For public-facing web applications, TLS is often terminated at a reverse proxy or load balancer rather than directly in the Node.js application.

If TLS terminates at a proxy, the internal connection and forwarded headers must also be secured and configured to prevent spoofing.

# 🗁 TLS in Express Applications

Express applications commonly use HTTPS through Node.js or rely on a reverse proxy.

Example using an HTTPS server:

```javascript
import express from "express";
import https from "node:https";
import fs from "node:fs";

const app = express();

app.get("/", (req, res) => {
  res.send("Secure application connection");
});

const options = {
  key: fs.readFileSync("./server-key.pem"),
  cert: fs.readFileSync("./server-cert.pem"),
  minVersion: "TLSv1.2"
};

https.createServer(options, app).listen(443, () => {
  console.log("HTTPS server running");
});
```

In production:

* Use certificates issued by a trusted CA.
* Keep private keys outside source control.
* Configure TLS at the correct network boundary.
* Use secure reverse-proxy settings.
* Ensure HTTP redirects to HTTPS where appropriate.
* Configure HSTS after confirming HTTPS deployment.
* Avoid trusting arbitrary forwarded headers.

# 🗁 TLS Limitations

TLS provides important transport security, but it does not solve every application security problem.

TLS does not automatically:

* Prevent SQL injection.
* Prevent cross-site scripting.
* Prevent broken access control.
* Protect compromised endpoints.
* Encrypt data stored in a database.
* Guarantee that a website is legitimate or trustworthy.
* Prevent phishing.
* Protect application secrets exposed through logs.
* Replace application authentication and authorization.

TLS should be one layer of a broader defense-in-depth strategy.

# 🗁 TLS Security Best Practices

* Prefer TLS 1.3.
* Support TLS 1.2 only where compatibility requires it.
* Disable SSL and deprecated TLS versions.
* Validate certificate chains and hostnames.
* Protect private keys.
* Use trusted certificate authorities.
* Prefer secure ephemeral key agreement.
* Use modern authenticated encryption.
* Automate certificate renewal.
* Monitor certificate expiration.
* Never disable certificate verification in production.
* Keep TLS libraries and infrastructure updated.
* Secure internal service communication.
* Test deployed TLS configurations regularly.

# 🗁 Final Recommendations

TLS is essential for protecting modern network communication.

For web developers and software architects, understanding TLS helps build secure APIs, websites, databases, and distributed systems.

Focus on these fundamentals:

1. Understand TLS confidentiality, integrity, and authentication.
2. Learn the TLS handshake and key schedule.
3. Understand certificate validation and trust chains.
4. Use modern TLS versions and cryptographic algorithms.
5. Prefer ephemeral key agreement for forward secrecy.
6. Configure HTTPS correctly.
7. Protect private keys and automate certificate management.
8. Remember that transport encryption does not replace application security.

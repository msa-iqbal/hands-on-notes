# TLS Best Practices

TLS (Transport Layer Security) protects data exchanged between clients and servers through encryption, integrity protection, and authentication.

However, simply enabling HTTPS does not guarantee a secure TLS deployment.

A secure implementation requires appropriate protocol versions, strong cryptographic algorithms, correct certificate validation, private-key protection, secure server configuration, and continuous monitoring.

This document covers practical TLS security recommendations for modern web applications, APIs, and infrastructure.

# 🗁 Use Modern TLS Versions

Use modern TLS protocol versions and disable obsolete protocols.

Recommended configuration:

| TLS Version | Recommendation |
|---|---|
| SSL 2.0 | Disable |
| SSL 3.0 | Disable |
| TLS 1.0 | Disable |
| TLS 1.1 | Disable |
| TLS 1.2 | Support when compatibility requires it |
| TLS 1.3 | Prefer |

TLS 1.3 provides a simplified handshake, modern cryptographic mechanisms, and improved security defaults.

TLS 1.2 remains suitable when configured with secure cipher suites and key exchange algorithms.

# 🗁 Use Strong Cipher Suites

Cipher suites determine the cryptographic algorithms used to protect TLS communication.

Prefer modern authenticated encryption algorithms:

* AES-128-GCM.
* AES-256-GCM.
* ChaCha20-Poly1305.

For TLS 1.2, prefer cipher suites using ephemeral Diffie-Hellman key exchange and authenticated encryption.

Examples:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
```

For TLS 1.3, commonly supported suites include:

```text
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```

Avoid obsolete algorithms and cipher suites, including:

* RC4.
* DES.
* 3DES.
* NULL encryption.
* Export-grade cipher suites.
* Anonymous cipher suites.

# 🗁 Enable Forward Secrecy

Forward secrecy protects previously established session keys from later compromise of a server's long-term authentication private key.

Use ephemeral key exchange mechanisms such as:

* ECDHE.
* DHE.

TLS 1.3 uses ephemeral Diffie-Hellman key exchange in its full certificate-authenticated handshake.

Avoid legacy RSA key transport in TLS 1.2 configurations.

Remember that TLS 1.3 PSK-only session resumption does not provide forward secrecy for the resumed connection. PSK-DHE resumption can provide it through fresh ephemeral key agreement.

# 🗁 Use Valid TLS Certificates

A TLS certificate establishes a relationship between an identity and a public key.

Always obtain certificates from an appropriate trusted certificate authority for the intended trust environment.

Certificate security requirements include:

* Use trusted certificate authorities.
* Include the required DNS names in Subject Alternative Name (SAN).
* Verify certificate validity periods.
* Provide the necessary intermediate certificates.
* Use appropriate key sizes and signature algorithms.
* Use suitable Extended Key Usage values.
* Renew certificates before expiration.
* Revoke compromised or incorrectly issued certificates.

Do not assume that a valid certificate signature alone proves that a server is the intended destination.

# 🗁 Validate Certificate Chains and Hostnames

TLS clients must properly validate server certificates.

Important checks include:

1. Certificate chain validation.
2. Trusted certificate authority.
3. Certificate validity period.
4. Requested hostname matching.
5. Appropriate certificate usage.
6. Cryptographic algorithm requirements.
7. Revocation policy where applicable.

Hostname verification should use SAN entries.

Never disable certificate verification merely to make a connection succeed.

For Node.js HTTPS clients, keep certificate verification enabled:

```javascript
import https from "node:https";

const options = {
  hostname: "api.example.com",
  port: 443,
  path: "/health",
  method: "GET",
  rejectUnauthorized: true,
};

const req = https.request(options, (res) => {
  console.log("Status:", res.statusCode);
});

req.on("error", (error) => {
  console.error("TLS request failed:", error.message);
});

req.end();
```

`rejectUnauthorized: true` ensures that the TLS client rejects certificates that fail the configured trust validation.

It is also important to preserve normal hostname verification.

# 🗁 Protect Private Keys

Private keys are among the most sensitive components of a TLS deployment.

If an attacker obtains a server's private key, the attacker may be able to impersonate the server or perform other unauthorized cryptographic operations.

Recommended practices:

* Restrict filesystem permissions.
* Avoid committing private keys to Git repositories.
* Never expose private keys through frontend code.
* Avoid sending private keys through email or chat.
* Use dedicated secret-management systems.
* Consider Hardware Security Modules (HSMs).
* Restrict access to deployment administrators.
* Encrypt private-key backups.
* Rotate keys when compromise is suspected.
* Maintain key-access audit logs.

Example Linux permissions:

```bash
sudo chown root:root /etc/ssl/private/server.key

sudo chmod 600 /etc/ssl/private/server.key
```

Only authorized processes and administrators should be able to access the private key.

# 🗁 Configure HTTPS Everywhere

Applications should consistently use HTTPS instead of exposing sensitive communication through HTTP.

Recommended practices:

* Redirect HTTP requests to HTTPS.
* Serve application content over HTTPS.
* Use HTTPS for API endpoints.
* Load external resources securely.
* Avoid mixed content.
* Secure authentication and session cookies.
* Update internal service communication where appropriate.

Example Nginx HTTP-to-HTTPS redirect:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

The HTTPS server should separately define its TLS configuration.

# 🗁 Enable HTTP Strict Transport Security (HSTS)

HTTP Strict Transport Security (HSTS) instructs browsers to access a website using HTTPS.

It helps prevent certain protocol downgrade and SSL-stripping attacks.

Example:

```http
Strict-Transport-Security: max-age=31536000
```

The `max-age` value specifies how long the browser should remember the HTTPS requirement, in seconds.

An optional configuration includes subdomains:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Only use `includeSubDomains` when all affected subdomains are ready to operate exclusively over HTTPS.

HSTS preload requires additional eligibility and submission steps. Do not enable it without understanding its long-term consequences.

# 🗁 Secure TLS Configuration in Nginx

Nginx provides several directives for configuring HTTPS.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    add_header Strict-Transport-Security
        "max-age=31536000" always;

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This example:

* Enables TLS 1.2 and TLS 1.3.
* Configures the server certificate.
* Configures the private key.
* Enables a shared TLS session cache.
* Adds an HSTS response header.
* Proxies application requests to a backend.

Before enabling HSTS, verify that HTTPS works correctly across all intended hostnames.

# 🗁 Secure TLS Configuration in Node.js

Node.js provides HTTPS functionality through its built-in HTTPS and TLS modules.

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
      "Content-Type": "application/json",
      "Strict-Transport-Security": "max-age=31536000",
    });

    res.end(
      JSON.stringify({
        message: "HTTPS connection successful",
      })
    );
  }
);

server.listen(443, () => {
  console.log("HTTPS server listening on port 443");
});
```

Production deployments should also consider:

* Certificate renewal automation.
* Private-key protection.
* Secure session configuration.
* Reverse-proxy trust boundaries.
* Security header consistency.
* TLS monitoring.
* Application-level authentication and authorization.

# 🗁 Use Secure TLS Session Management

TLS session resumption improves performance by reducing the work required to establish repeated connections.

However, session management must be configured carefully.

Recommended practices:

* Use maintained TLS libraries.
* Protect session ticket encryption keys.
* Rotate session ticket keys according to operational policy.
* Avoid exposing session secrets.
* Understand the security properties of resumed connections.
* Use appropriate session lifetimes.
* Evaluate 0-RTT replay risks.

TLS session resumption does not replace application authentication or application session management.

# 🗁 Handle 0-RTT Early Data Carefully

TLS 1.3 supports optional zero-round-trip-time early data.

It reduces latency by allowing certain data to be sent before the handshake is fully completed.

However, early data may be replayed.

Avoid accepting 0-RTT for operations such as:

* Financial transactions.
* Password changes.
* Account deletion.
* Resource creation that must occur exactly once.
* Other non-idempotent operations.

Use early data only when the application can safely tolerate replay or has appropriate replay protections.

# 🗁 Automate Certificate Renewal

Expired certificates can interrupt HTTPS communication.

Automated certificate renewal reduces operational risk.

ACME-compatible tools such as Certbot can automate certificate issuance and renewal.

Example:

```bash
sudo certbot certificates
```

Test the renewal process:

```bash
sudo certbot renew --dry-run
```

A complete renewal workflow should include:

1. Certificate expiration monitoring.
2. Automatic renewal scheduling.
3. Successful certificate deployment.
4. Web server reload or restart when required.
5. Post-renewal verification.
6. Failure notifications.

Do not assume that automatic renewal is working simply because a renewal tool is installed.

# 🗁 Configure Secure Cookies

HTTPS does not automatically make application cookies secure.

Authentication and session cookies should use appropriate attributes.

Example:

```http
Set-Cookie: sessionId=opaque-session-value; Path=/; Secure; HttpOnly; SameSite=Lax
```

Important attributes:

| Attribute | Purpose |
|---|---|
| Secure | Sends the cookie only over secure connections |
| HttpOnly | Prevents ordinary JavaScript access |
| SameSite | Controls cross-site cookie sending behavior |
| Path | Restricts the URL path scope |
| Domain | Controls the cookie's domain scope |

Avoid unnecessarily broad cookie Domain attributes.

Cookie security should be combined with appropriate CSRF protection and server-side session management.

# 🗁 Secure TLS Termination

TLS termination occurs when an intermediary such as a reverse proxy or load balancer decrypts incoming TLS traffic.

Example:

```mermaid id="m1c9fz"
flowchart TD
    A["Browser"] -->|HTTPS| B["Reverse Proxy"]
    B -->|Internal Connection| C["Application Server"]
    C --> D["Database"]

    B --> E["TLS Certificate and Private Key"]
    B --> F["TLS Validation and Termination"]
```

When TLS terminates at a reverse proxy:

* Protect the proxy's private key.
* Restrict access to the backend.
* Use secure proxy-to-backend communication.
* Overwrite forwarded headers.
* Prevent clients from spoofing trusted proxy metadata.
* Restrict administrative access.
* Monitor TLS configuration.

For sensitive infrastructure, use TLS or mTLS between the proxy and backend as appropriate.

# 🗁 Use TLS for Internal Communication

TLS should not be considered necessary only for public websites.

Internal networks can also contain compromised or unauthorized devices.

Use TLS for sensitive communication between:

* Application servers.
* Microservices.
* API gateways.
* Databases.
* Message brokers.
* Internal management interfaces.
* Infrastructure components.

mTLS can provide additional service identity verification.

Network location alone should not be treated as proof of identity.

# 🗁 Monitor TLS Security

TLS configuration should be monitored continuously.

Important monitoring activities include:

* Certificate expiration monitoring.
* Certificate renewal failure detection.
* TLS handshake failure monitoring.
* Deprecated protocol usage detection.
* Weak cipher-suite detection.
* Certificate chain validation monitoring.
* Unexpected certificate issuance detection.
* Private-key access auditing.
* TLS library vulnerability monitoring.

Example OpenSSL inspection:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -verify_hostname example.com \
  -verify_return_error
```

Inspect the negotiated protocol and cipher suite:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

These commands help investigate certificate validation and negotiated TLS parameters.

# 🗁 Common TLS Security Mistakes

| Mistake | Risk | Recommended Action |
|---|---|---|
| Using obsolete TLS versions | Exposure to deprecated protocol weaknesses | Disable obsolete versions |
| Using weak cipher suites | Reduced cryptographic security | Prefer modern AEAD suites |
| Disabling certificate validation | Server impersonation | Validate certificates and hostnames |
| Exposing private keys | Unauthorized server impersonation | Secure key storage |
| Ignoring certificate expiration | HTTPS failures | Automate renewal |
| Missing intermediate certificates | Certificate-chain validation failures | Configure the correct chain |
| Ignoring internal traffic security | Unauthorized access within networks | Use TLS or mTLS |
| Enabling unsafe 0-RTT operations | Replay of early application data | Restrict early data |
| Trusting forwarded headers from arbitrary clients | Identity and scheme spoofing | Enforce trusted proxy boundaries |
| Treating HTTPS as complete application security | Unprotected application vulnerabilities | Apply application security controls |

# 🗁 TLS Deployment Checklist

Use this checklist when reviewing a production TLS deployment.

* [ ] TLS 1.3 enabled where supported.
* [ ] TLS 1.2 enabled when compatibility requires it.
* [ ] SSL and obsolete TLS versions disabled.
* [ ] Strong AEAD cipher suites configured.
* [ ] Forward-secret key exchange supported.
* [ ] Trusted certificates installed.
* [ ] Certificate SAN entries verified.
* [ ] Certificate chain validated.
* [ ] Private keys securely stored.
* [ ] HTTP redirected to HTTPS.
* [ ] HSTS configured where appropriate.
* [ ] Authentication cookies use Secure and HttpOnly.
* [ ] CSRF protection configured where required.
* [ ] Certificate renewal automated.
* [ ] Certificate expiration monitored.
* [ ] Internal communication protected.
* [ ] TLS termination infrastructure secured.
* [ ] TLS configuration periodically tested.
* [ ] TLS libraries regularly updated.

# 🗁 Final Recommendations

A secure TLS deployment requires correct protocol configuration, certificate validation, cryptographic algorithm selection, and ongoing operational management.

For modern application and infrastructure development:

1. Prefer TLS 1.3 and support TLS 1.2 when needed.
2. Disable SSL and deprecated TLS versions.
3. Use modern AEAD cipher suites.
4. Enable forward-secret key exchange.
5. Validate certificates and hostnames.
6. Protect private keys.
7. Enforce HTTPS and configure HSTS appropriately.
8. Secure cookies and application sessions.
9. Automate certificate issuance and renewal.
10. Secure communication between internal services.
11. Monitor certificate and TLS health.
12. Regularly audit TLS configurations.

TLS is a critical security layer, but it must work alongside secure authentication, authorization, application design, and infrastructure controls.

# SSL and TLS Configuration with Nginx

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols used to secure communication between clients and servers.

Although SSL is the historical name commonly used in web hosting, modern HTTPS connections use TLS. SSL versions are obsolete and should not be enabled.

Nginx can terminate TLS connections, present digital certificates, negotiate secure cryptographic parameters, and forward requests to application servers.

This guide covers HTTPS fundamentals, certificates, private keys, certificate authorities, Nginx TLS configuration, HTTP-to-HTTPS redirection, certificate automation, and troubleshooting.

# 🗁 Understanding SSL and TLS

### 🖆 What Is TLS?

TLS provides secure communication over an untrusted network.

It provides three primary security properties:

* **Confidentiality:** Encrypts data so unauthorized parties cannot read it.
* **Integrity:** Detects unauthorized modification of transmitted data.
* **Authentication:** Verifies the server's identity using digital certificates.

TLS is commonly used with HTTP, producing HTTPS.

### 🖆 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| Encryption | No | Yes |
| Server authentication | No TLS authentication | Certificate-based |
| Data integrity | Not provided by HTTP itself | Provided by TLS |
| URL scheme | `http://` | `https://` |

HTTPS protects communication between the client and the TLS endpoint. If Nginx forwards traffic to an application server over plain HTTP, that internal connection is a separate communication segment and must be secured independently when required.

### 🖆 TLS Communication Flow

A simplified TLS connection follows this process:

1. The client connects to the server.
2. The client and server negotiate TLS parameters.
3. The server presents its certificate.
4. The client validates the certificate.
5. The client and server establish shared session keys.
6. Encrypted application data is exchanged.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Nginx Server

    C->>N: TCP Connection (443)
    C->>N: ClientHello
    N->>C: ServerHello
    N->>C: Certificate
    C->>C: Validate Certificate
    N->>C: Key Exchange / Finished
    C->>N: Finished
    C->>N: Encrypted HTTP Request
    N->>C: Encrypted HTTP Response
```

The exact handshake messages depend on the negotiated TLS version and key-exchange mechanism.

# 🗁 Digital Certificates

### 🖆 What Is a TLS Certificate?

A TLS certificate is a digitally signed document that binds a domain identity to a public key.

It commonly contains:

* Subject information.
* Subject Alternative Names (SANs).
* Public key.
* Issuer information.
* Validity period.
* Certificate serial number.
* Signature algorithm.
* Certificate Authority signature.

For example, a certificate might be valid for:

```text
example.com
www.example.com
api.example.com
```

The certificate must include the hostname requested by the client in its Subject Alternative Name extension.

### 🖆 Certificate Authority

A Certificate Authority (CA) is an organization or service that issues and signs digital certificates.

Common public certificate authorities include:

* Let's Encrypt.
* DigiCert.
* GlobalSign.
* Sectigo.

A browser generally trusts a certificate when it can validate a chain of signatures from the server certificate through intermediate certificates to a trusted root certificate.

### 🖆 Certificate Chain

A typical certificate chain contains:

1. Root certificate.
2. Intermediate certificate.
3. Server certificate.

```mermaid
flowchart TD
    A["Trusted Root CA"] --> B["Intermediate CA"]
    B --> C["Server Certificate"]
    C --> D["example.com"]
```

The server normally sends its certificate and required intermediate certificates. The client's trust store supplies the trusted root certificate.

### 🖆 Public Key and Private Key

TLS certificates contain public keys. The corresponding private key must remain confidential.

| Component | Purpose |
|---|---|
| Public key | Included in the certificate and used in public-key cryptographic operations |
| Private key | Proves possession of the corresponding key |
| Certificate | Binds a public key to an identity |
| CA signature | Allows certificate-chain validation |

A private key should never be included in a public web directory or committed to a source-code repository.

# 🗁 Certificate Types

### 🖆 Domain Validated Certificates

Domain Validated (DV) certificates verify control over a domain.

They are commonly used for websites, APIs, and web applications.

Let's Encrypt provides free DV certificates.

### 🖆 Organization Validated Certificates

Organization Validated (OV) certificates involve additional verification of the organization requesting the certificate.

They can provide verified organizational information in the certificate.

### 🖆 Extended Validation Certificates

Extended Validation (EV) certificates require more extensive organizational verification.

Modern browsers generally do not display a special EV identity indicator in the address bar as older browser designs did.

### 🖆 Wildcard Certificates

A wildcard certificate can cover multiple subdomains at one DNS level.

For example:

```text
*.example.com
```

It can cover:

```text
www.example.com
api.example.com
admin.example.com
```

It does not automatically cover the root domain:

```text
example.com
```

The root domain must be included separately in the certificate's SAN entries if it also needs protection.

# 🗁 Generating Certificates with OpenSSL

### 🖆 Check OpenSSL Installation

Check the installed OpenSSL version:

```bash
openssl version
```

Install OpenSSL on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install openssl
```

### 🖆 Generate a Private Key

Generate an RSA private key:

```bash
openssl genrsa -out server.key 2048
```

For a stronger RSA key:

```bash
openssl genrsa -out server.key 3072
```

Generate an elliptic-curve private key:

```bash
openssl ecparam -genkey -name prime256v1 -out server.key
```

Choose an appropriate key algorithm supported by your clients and operational environment.

### 🖆 Generate a Certificate Signing Request

A Certificate Signing Request (CSR) contains identity information and a public key derived from the private key.

```bash
openssl req -new \
    -key server.key \
    -out server.csr
```

OpenSSL interactively asks for certificate subject information.

For modern certificates, ensure the requested DNS names are included in the SAN extension. A CSR containing only a Common Name is not sufficient for modern hostname validation.

### 🖆 Generate a Self-Signed Certificate

For local development and testing:

```bash
openssl req -x509 -newkey rsa:2048 \
    -keyout server.key \
    -out server.crt \
    -days 365 \
    -nodes \
    -subj "/CN=localhost" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

This creates:

```text
server.key
server.crt
```

The certificate is self-signed, so browsers and clients will not automatically trust it unless the certificate or its issuing CA is explicitly trusted.

Do not use a self-signed certificate as a substitute for a publicly trusted production certificate.

### 🖆 Inspect a Certificate

Display certificate information:

```bash
openssl x509 -in server.crt -text -noout
```

Check its expiration date:

```bash
openssl x509 -in server.crt -noout -dates
```

Display its Subject Alternative Names:

```bash
openssl x509 -in server.crt -noout -ext subjectAltName
```

# 🗁 Configuring HTTPS in Nginx

### 🖆 Basic HTTPS Server Block

Nginx uses the `listen 443 ssl` directive to accept HTTPS connections.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    root /var/www/example;
    index index.html;
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `listen 443 ssl` | Enables TLS on port 443 |
| `server_name` | Defines hostnames handled by the server |
| `ssl_certificate` | Specifies the certificate chain file |
| `ssl_certificate_key` | Specifies the private key |
| `root` | Defines the website document root |
| `index` | Defines default index files |

The certificate file should normally contain the server certificate followed by the necessary intermediate certificates.

### 🖆 Recommended TLS Protocol Versions

Use modern TLS versions:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
```

TLS 1.0 and TLS 1.1 are obsolete and should not be enabled for modern deployments.

### 🖆 Configure TLS Session Settings

Example:

```nginx
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets off;
```

These directives configure TLS session caching and session-ticket behavior.

Session tickets can support resumption, but their security depends on how ticket keys are managed. Disabling them is a conservative configuration when no explicit ticket-key management strategy exists.

### 🖆 Configure Strong Cipher Suites

For TLS 1.2, you can specify an appropriate cipher suite list:

```nginx
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers off;
```

TLS 1.3 cipher-suite configuration is handled separately from the `ssl_ciphers` directive.

Use a maintained security baseline appropriate to your Nginx and OpenSSL versions rather than copying outdated cipher configurations.

# 🗁 Redirecting HTTP to HTTPS

### 🖆 HTTP-to-HTTPS Redirection

A common deployment uses port 80 only to redirect clients to HTTPS.

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

The `301` status indicates a permanent redirect.

For example:

```text
http://example.com/products
```

redirects to:

```text
https://example.com/products
```

The original request URI is preserved.

### 🖆 HTTPS Server Configuration

Combine the redirect with the HTTPS server block:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/example;
    index index.html;
}
```

Ensure the HTTPS endpoint is correctly configured and reachable before redirecting all HTTP traffic.

# 🗁 HTTP Strict Transport Security

### 🖆 What Is HSTS?

HTTP Strict Transport Security (HSTS) is an HTTP response header that instructs browsers to use HTTPS for future requests to a domain.

Example:

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

The `max-age` value is expressed in seconds.

### 🖆 HSTS with Subdomains

You can include subdomains:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

This tells supporting browsers to apply the policy to subdomains as well.

### 🖆 HSTS Preloading

An HSTS header can include the `preload` directive:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

However, adding the directive alone does not place a domain on browser preload lists. Separate submission and eligibility requirements apply.

Enable HSTS only after HTTPS works reliably across the domain and every affected subdomain. Long-lived policies can make HTTP access difficult to restore during certificate or configuration problems.

# 🗁 Automating Certificates with Let's Encrypt

### 🖆 What Is Let's Encrypt?

Let's Encrypt is a public Certificate Authority that provides free TLS certificates through automated domain validation.

It uses the ACME protocol to automate certificate issuance and renewal.

Certbot is a commonly used ACME client.

### 🖆 Install Certbot

On Ubuntu or Debian, installation can be performed using the operating system's supported package source.

For example:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
```

The exact installation method should follow the current Certbot documentation for the operating system.

### 🖆 Obtain a Certificate

Run Certbot with the Nginx plugin:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot can:

* Validate domain ownership.
* Request a certificate.
* Install certificate files.
* Configure Nginx for HTTPS.
* Optionally configure HTTP-to-HTTPS redirection.

For successful HTTP-01 validation, the domain must resolve to the server and the required validation endpoint must be reachable through HTTP.

### 🖆 Certificate File Locations

Certbot commonly stores certificates under:

```text
/etc/letsencrypt/live/example.com/
```

Important files include:

```text
cert.pem
chain.pem
fullchain.pem
privkey.pem
```

Their purposes:

| File | Purpose |
|---|---|
| `cert.pem` | Server certificate |
| `chain.pem` | Intermediate certificates |
| `fullchain.pem` | Server certificate plus intermediate chain |
| `privkey.pem` | Private key |

Nginx normally uses:

```nginx
ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

Protect the private key and ensure the Nginx process can access it through the intended permission model.

### 🖆 Test Automatic Renewal

Check whether renewal is working:

```bash
sudo certbot renew --dry-run
```

A successful dry run verifies the renewal process without replacing the production certificate.

Certbot packages commonly install a systemd timer or another scheduled renewal mechanism. Verify that the mechanism is enabled and running.

# 🗁 TLS Configuration Behind a Reverse Proxy

### 🖆 TLS Termination

TLS termination means that an edge server decrypts incoming HTTPS traffic and processes the resulting HTTP request.

For example:

```text
Client
  |
  | HTTPS
  v
Nginx
  |
  | HTTP
  v
Application Server
```

This is a common deployment architecture.

The internal HTTP connection is not encrypted. On a trusted isolated network this may be an accepted design, but use TLS between services when the network or security requirements demand it.

### 🖆 TLS Between Nginx and an Upstream Server

Nginx can also connect to an upstream application using HTTPS.

```nginx
location /api/ {
    proxy_pass https://backend.example.internal;

    proxy_ssl_server_name on;
    proxy_ssl_name backend.example.internal;

    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;
}
```

Important directives:

* `proxy_ssl_server_name on`: Enables SNI for the upstream TLS connection.
* `proxy_ssl_name`: Defines the name used for upstream TLS verification and SNI.
* `proxy_ssl_verify on`: Enables upstream certificate verification.
* `proxy_ssl_trusted_certificate`: Specifies trusted CA certificates.

Use the actual upstream hostname and appropriate CA trust configuration for your environment.

# 🗁 Testing and Troubleshooting TLS

### 🖆 Validate Nginx Configuration

Check the syntax:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Test HTTPS with curl

Inspect the response:

```bash
curl -I https://example.com
```

Test certificate verification:

```bash
curl -v https://example.com
```

For temporary testing with an untrusted certificate:

```bash
curl -k https://localhost
```

The `-k` option disables certificate verification and should not be used for normal production requests.

### 🖆 Inspect a Remote Certificate

Use OpenSSL to inspect a server certificate:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com
```

To verify the certificate chain and hostname:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com \
    -verify_hostname example.com \
    -verify_return_error
```

### 🖆 Check Certificate Expiration

Inspect a local certificate:

```bash
openssl x509 \
    -in /etc/letsencrypt/live/example.com/cert.pem \
    -noout -dates
```

Check a remote certificate's expiration:

```bash
echo | openssl s_client \
    -connect example.com:443 \
    -servername example.com 2>/dev/null \
    | openssl x509 -noout -dates
```

### 🖆 Common TLS Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Certificate expired | Renewal failed or was not deployed | Renew and reload Nginx |
| Certificate hostname mismatch | Requested hostname is missing from SAN | Issue a certificate containing the correct hostname |
| Incomplete certificate chain | Intermediate certificate missing | Configure the full certificate chain |
| Private key mismatch | Certificate and key belong to different pairs | Install the matching private key |
| Connection refused | Port 443 is not listening or is blocked | Check Nginx and firewall rules |
| TLS handshake failure | Incompatible protocol or cipher configuration | Review TLS versions and supported ciphers |
| Browser reports untrusted certificate | Self-signed or invalid certificate chain | Install a trusted certificate |
| HTTP redirects repeatedly | Incorrect proxy or redirect configuration | Review scheme and forwarded-header handling |

# 🗁 Production TLS Configuration Example

### 🖆 Complete Nginx HTTPS Configuration

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html;

    # Certificate configuration
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # Modern TLS protocols
    ssl_protocols TLSv1.2 TLSv1.3;

    # Session configuration
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    ssl_session_tickets off;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Static website
    location / {
        try_files $uri $uri/ =404;
    }

    # API reverse proxy
    location /api/ {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This example assumes that the certificate files exist and that the upstream application listens on `127.0.0.1:3000`.

HSTS should be enabled only after confirming that HTTPS is correctly deployed for the entire affected hostname scope.

# 🗁 Practical Exercises

### 🖆 Exercise: Generate a Self-Signed Certificate

1. Install OpenSSL.
2. Generate a private key.
3. Generate a self-signed certificate with a SAN for `localhost`.
4. Inspect the certificate.
5. Configure Nginx to use it.
6. Test the HTTPS endpoint.

### 🖆 Exercise: Configure Let's Encrypt

1. Point a domain to a public server.
2. Install Nginx.
3. Install Certbot.
4. Request a certificate.
5. Configure HTTPS.
6. Test HTTP-to-HTTPS redirection.
7. Run a renewal dry run.

### 🖆 Exercise: Enable HSTS

1. Configure HTTPS.
2. Add the HSTS response header.
3. Inspect response headers using `curl -I`.
4. Test browser behavior.
5. Evaluate subdomain requirements before enabling `includeSubDomains`.

### 🖆 Exercise: Secure an Upstream Connection

1. Configure a separate HTTPS-enabled upstream service.
2. Configure Nginx with `proxy_pass https://...`.
3. Enable upstream certificate verification.
4. Configure the trusted CA certificate.
5. Test the connection and inspect Nginx error logs.

# 🗁 Key Takeaways

* HTTPS uses TLS to secure HTTP communication.
* TLS provides confidentiality, integrity, and authentication.
* Certificates bind domain identities to public keys.
* Private keys must remain protected.
* Certificate chains connect server certificates to trusted root CAs.
* Nginx enables HTTPS through `listen 443 ssl`.
* Modern deployments should use TLS 1.2 and TLS 1.3.
* HTTP traffic can be redirected to HTTPS using a permanent redirect.
* HSTS instructs browsers to prefer HTTPS for future connections.
* Let's Encrypt and Certbot automate certificate issuance and renewal.
* Nginx can establish TLS connections to upstream application servers.
* Configuration validation, certificate inspection, and renewal testing are essential operational practices.

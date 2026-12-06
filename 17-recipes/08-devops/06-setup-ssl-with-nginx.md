# Set Up SSL/TLS with NGINX

HTTPS protects communication between clients and web servers by using Transport Layer Security (TLS). It provides encryption, server authentication, and message integrity.

NGINX can terminate TLS connections and forward requests to backend applications over HTTP or HTTPS.

A typical production architecture uses NGINX as the public HTTPS endpoint while backend applications listen on private interfaces or localhost.

This recipe explains how to configure HTTPS with NGINX using Let's Encrypt and Certbot. It also covers certificate management, automatic renewal, TLS configuration, HTTP-to-HTTPS redirection, security headers, troubleshooting, and production best practices.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand SSL and TLS.
* Understand HTTPS and certificate authorities.
* Configure DNS for HTTPS.
* Install NGINX and Certbot.
* Obtain a free TLS certificate from Let's Encrypt.
* Configure NGINX to use TLS certificates.
* Redirect HTTP traffic to HTTPS.
* Configure TLS protocols and cipher suites.
* Configure security-related HTTP headers.
* Renew certificates automatically.
* Verify certificate validity and expiration.
* Troubleshoot common TLS and NGINX problems.
* Maintain a secure HTTPS deployment.

# 🗁 Prerequisites

* Ubuntu Server or another supported Linux distribution.
* Root or sudo access.
* NGINX installed and running.
* A registered domain name.
* DNS records pointing to the NGINX server.
* Public access to the required validation ports.
* Basic knowledge of Linux, DNS, HTTP, and NGINX reverse proxy configuration.

# 🗁 Understand SSL and TLS

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols designed to secure network communication.

SSL is obsolete and should not be enabled in modern deployments. TLS is its successor and is the protocol used by modern HTTPS connections.

TLS provides three important security properties:

| Property | Purpose |
|---|---|
| Confidentiality | Encrypts transmitted information |
| Authentication | Verifies the identity of the server |
| Integrity | Detects unauthorized modification of transmitted data |

Modern web servers should use TLS 1.2 and TLS 1.3, subject to client compatibility requirements.

# 🗁 Understand HTTP and HTTPS

HTTP transmits application data without transport-layer encryption.

HTTPS uses HTTP over TLS.

| Feature | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| Encryption | No TLS encryption | TLS encryption |
| Server authentication | Not provided by TLS | Certificate-based |
| Data integrity | Not provided by TLS | Protected by TLS |
| URL scheme | `http://` | `https://` |

HTTPS protects communication between the client and the TLS endpoint. If NGINX forwards requests to a backend over plain HTTP, that internal connection is not encrypted.

# 🗁 Understand HTTPS Architecture

```mermaid
flowchart TD
    A["Browser / Client"] --> B["DNS Resolution"]
    B --> C["NGINX Server :443"]
    C --> D["TLS Handshake"]
    D --> E["Encrypted HTTPS Connection"]
    E --> F["NGINX Reverse Proxy"]
    F --> G["Backend Application"]
    G --> H["Application Response"]
    H --> F
    F --> E
    E --> A
```

NGINX terminates the public TLS connection, processes the HTTP request, and forwards it to the backend application.

# 🗁 Understand TLS Certificates

A TLS certificate is a digital document that associates a public key with an identity, such as a domain name.

A certificate generally contains:

* Subject information.
* Subject Alternative Names (SANs).
* Public key.
* Issuer information.
* Validity period.
* Serial number.
* Signature algorithm.
* Certificate authority signature.

A browser verifies the certificate chain and checks whether the certificate is valid for the requested hostname.

# 🗁 Understand Certificate Authorities

A Certificate Authority (CA) is an organization trusted to issue digital certificates.

Examples include:

* Let's Encrypt.
* DigiCert.
* GlobalSign.
* Sectigo.

A CA validates domain control or organizational identity according to the certificate validation method before issuing a certificate.

Let's Encrypt is a widely used certificate authority that provides free domain-validated TLS certificates.

# 🗁 Understand the Certificate Chain

A certificate chain connects a website certificate to a trusted root certificate.

```mermaid
flowchart TD
    A["Trusted Root CA"] --> B["Intermediate CA"]
    B --> C["Website TLS Certificate"]
    C --> D["example.com"]
    E["Browser Trust Store"] --> A
```

The server normally presents its website certificate and the required intermediate certificates.

The browser uses its trust store to validate the certificate chain.

# 🗁 Understand Public and Private Keys

TLS certificates use asymmetric cryptography.

* The public key can be shared.
* The private key must remain secret.
* The certificate binds the public key to the domain identity.
* The private key proves possession of the corresponding key during TLS authentication.

Modern TLS connections generally use asymmetric cryptography during the handshake to authenticate the server and establish shared session keys. Symmetric cryptography is then used to encrypt application traffic efficiently.

Never expose or commit private keys to source control.

# 🗁 Understand Let's Encrypt

Let's Encrypt is a free, automated, open certificate authority.

It uses the Automatic Certificate Management Environment (ACME) protocol to automate certificate issuance and renewal.

Certbot is a commonly used ACME client that can obtain and renew certificates and configure NGINX.

Common ACME challenge methods include:

| Challenge | Description |
|---|---|
| HTTP-01 | Proves domain control through an HTTP resource |
| DNS-01 | Proves domain control through a DNS TXT record |
| TLS-ALPN-01 | Proves domain control through a special TLS handshake |

HTTP-01 is convenient for standard web servers. DNS-01 is useful for wildcard certificates and environments where HTTP validation is unavailable.

# 🗁 Understand Domain Validation

Before issuing a certificate, Let's Encrypt must verify that the requester controls the domain.

For HTTP-01 validation, the CA attempts to retrieve a challenge resource from the domain through HTTP.

Typical requirements:

* The domain resolves to the correct public IP address.
* Port 80 is reachable from the internet.
* NGINX can serve the challenge resource.
* The challenge request reaches the correct server.

For DNS-01 validation, the requester creates a specific TXT record under the domain's DNS zone.

# 🗁 Prepare DNS Records

Create DNS records pointing your domain to the NGINX server.

Example:

| Type | Name | Value |
|---|---|---|
| A | `example.com` | `SERVER_PUBLIC_IP` |
| A | `www` | `SERVER_PUBLIC_IP` |
| AAAA | `example.com` | `SERVER_IPV6_ADDRESS` |

Only configure an AAAA record when the server is reachable over IPv6 and NGINX is configured to accept IPv6 traffic.

Verify DNS resolution:

```bash
dig example.com
dig www.example.com
```

Check the IPv4 result:

```bash
dig +short A example.com
```

Check the IPv6 result:

```bash
dig +short AAAA example.com
```

If the domain resolves to an incorrect address, fix DNS before requesting a certificate.

# 🗁 Install NGINX

Update package information:

```bash
sudo apt update
```

Install NGINX:

```bash
sudo apt install nginx -y
```

Enable and start the service:

```bash
sudo systemctl enable --now nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Verify the HTTP endpoint:

```bash
curl -I http://example.com
```

# 🗁 Configure Firewall

Allow HTTP and HTTPS traffic through UFW:

```bash
sudo ufw allow 'Nginx Full'
```

Alternatively:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Verify firewall rules:

```bash
sudo ufw status
```

If the server is hosted by a cloud provider, also configure its security group, network security list, or cloud firewall to permit the required inbound traffic.

# 🗁 Install Certbot

Install Certbot and its NGINX integration package:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Verify the installation:

```bash
certbot --version
```

The NGINX plugin allows Certbot to identify NGINX server blocks, obtain certificates, and update the configuration when requested.

# 🗁 Configure an NGINX Server Block

Create a server block for your domain:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-enabled/example.com
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

Verify that the domain is accessible through HTTP before requesting a certificate.

# 🗁 Obtain a TLS Certificate with Certbot

Run Certbot with the NGINX plugin:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot will:

* Verify domain control.
* Request a certificate from Let's Encrypt.
* Store the certificate and private key.
* Configure NGINX to use the certificate.
* Offer to configure HTTP-to-HTTPS redirection.

Follow the interactive prompts and select the appropriate redirect behavior.

For non-interactive issuance, an email address and agreement to the subscriber terms are required:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com \
  --non-interactive \
  --agree-tos \
  --email admin@example.com \
  --redirect
```

Replace the example domain and email address with your actual values.

# 🗁 Understand Certificate File Locations

Certbot commonly stores certificates under:

```text
/etc/letsencrypt/
├── accounts/
├── archive/
│   └── example.com/
├── live/
│   └── example.com/
├── renewal/
│   └── example.com.conf
└── renewal-hooks/
    ├── deploy/
    ├── post/
    └── pre/
```

Important certificate paths:

| File | Purpose |
|---|---|
| `fullchain.pem` | Website certificate and intermediate certificates |
| `privkey.pem` | Private key |
| `cert.pem` | Website certificate |
| `chain.pem` | Intermediate certificate chain |

The commonly used NGINX directives are:

```nginx
ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

The files inside `live/` are generally symbolic links to versioned files in `archive/`.

Do not modify the generated certificate files manually.

# 🗁 Understand Certbot-Generated NGINX Configuration

Certbot modifies the matching NGINX server block to enable TLS.

A typical HTTPS server block looks like:

```nginx
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The HTTP server block can redirect requests to HTTPS:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

The exact generated configuration may vary depending on the existing NGINX configuration and Certbot version.

# 🗁 Verify HTTPS

Check the HTTPS endpoint:

```bash
curl -I https://example.com
```

Inspect certificate details:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Inspect the certificate dates and identity:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Verify the browser displays a valid HTTPS connection.

# 🗁 Configure HTTP-to-HTTPS Redirection

HTTP-to-HTTPS redirection ensures clients use encrypted connections.

Example:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

A `301` response indicates a permanent redirect.

For temporary redirection, use `302`.

Verify the redirect:

```bash
curl -I http://example.com
```

Expected response includes:

```text
HTTP/1.1 301 Moved Permanently
Location: https://example.com/
```

Use HTTPS redirection after confirming that the certificate is valid and the HTTPS server block works correctly.

# 🗁 Configure TLS Protocol Versions

Modern deployments should disable obsolete TLS protocols.

A common configuration is:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
```

Avoid enabling:

* SSLv2.
* SSLv3.
* TLS 1.0.
* TLS 1.1.

The exact protocol support depends on the NGINX build and linked OpenSSL version.

# 🗁 Configure TLS Cipher Suites

TLS cipher suites define the cryptographic algorithms used for secure communication.

For TLS 1.2 and earlier, the `ssl_ciphers` directive controls the permitted cipher suites.

Example:

```nginx
ssl_ciphers HIGH:!aNULL:!MD5;
ssl_prefer_server_ciphers off;
```

TLS 1.3 cipher suites are configured separately by OpenSSL and are not controlled by the same `ssl_ciphers` setting.

Use current vendor guidance and test client compatibility before changing cipher configuration.

# 🗁 Configure Session Caching

TLS session caching can reduce the cost of repeated handshakes.

Example:

```nginx
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
```

Session caching should be configured in the appropriate HTTP or server context.

Session ticket settings should be reviewed according to the deployment's security requirements and key-management practices.

# 🗁 Configure HSTS

HTTP Strict Transport Security (HSTS) instructs browsers to access a domain using HTTPS.

Configure the header in the HTTPS server block:

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `max-age` | Duration, in seconds, that browsers remember the policy |
| `includeSubDomains` | Applies the policy to subdomains |
| `preload` | Indicates intent to participate in browser preload lists |

A more extensive example is:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

Only enable `includeSubDomains` when every affected subdomain supports HTTPS.

HSTS can make a domain difficult to access over HTTP until the policy expires. Introduce it carefully, and do not use the `preload` directive without understanding the permanent operational implications of browser preload-list enrollment.

# 🗁 Configure Additional Security Headers

Security headers can reduce exposure to common browser-based attacks.

Example:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

Content Security Policy (CSP) requires an application-specific policy:

```nginx
add_header Content-Security-Policy "default-src 'self'; object-src 'none'; frame-ancestors 'self';" always;
```

The example CSP is intentionally restrictive and may require adjustment for applications that load external resources, fonts, images, scripts, or APIs.

Do not deploy a restrictive CSP without testing application functionality.

# 🗁 Configure a Complete HTTPS Reverse Proxy

The following example combines TLS termination, HTTP redirection, security headers, and backend proxying.

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

# 🗁 Configure HTTPS for Multiple Domains

A single NGINX server can serve multiple domains with separate certificates or a certificate containing multiple Subject Alternative Names.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:4000;
    }
}
```

Each certificate must cover the hostname used by its server block.

# 🗁 Configure a Wildcard Certificate

A wildcard certificate can cover multiple first-level subdomains.

For example:

```text
*.example.com
```

It can cover:

* `api.example.com`
* `admin.example.com`
* `shop.example.com`

It does not automatically cover the apex domain `example.com`.

A wildcard certificate from Let's Encrypt requires DNS-01 validation.

Certbot can request a wildcard certificate using:

```bash
sudo certbot certonly \
  --manual \
  --preferred-challenges dns \
  -d example.com \
  -d '*.example.com'
```

Certbot will provide a DNS TXT record that must be created with the domain's DNS provider.

Verify that the TXT record is visible before completing the validation.

For automated production renewal, use a supported DNS provider plugin or another securely managed DNS automation integration. Manual DNS validation generally requires additional manual work for subsequent renewals.

# 🗁 Configure Certificate Renewal

Let's Encrypt certificates are short-lived and must be renewed periodically.

Certbot normally installs a systemd timer or another scheduled renewal mechanism, depending on the installation method.

Check the timer:

```bash
systemctl list-timers | grep certbot
```

Check Certbot renewal configuration:

```bash
sudo certbot certificates
```

Test the renewal process:

```bash
sudo certbot renew --dry-run
```

A successful dry run confirms that the configured renewal process can complete against the staging environment.

Do not repeatedly request production certificates for testing. Let's Encrypt applies rate limits.

# 🗁 Understand Automatic Renewal

Certbot's renewal process checks certificates that are eligible for renewal and attempts to renew them.

A typical automated workflow is:

```mermaid
flowchart TD
    A["Scheduled Certbot Timer"] --> B["Check Certificate Expiration"]
    B --> C{"Renewal Required?"}
    C -->|No| D["Exit"]
    C -->|Yes| E["Perform ACME Validation"]
    E --> F{"Validation Successful?"}
    F -->|No| G["Log Renewal Failure"]
    F -->|Yes| H["Install Renewed Certificate"]
    H --> I["Apply NGINX Configuration"]
    I --> J["Reload NGINX"]
```

The installed Certbot package generally manages the scheduled renewal mechanism.

Verify that the timer or scheduled job is enabled and that renewal tests succeed.

# 🗁 Configure a Renewal Deploy Hook

A deploy hook runs after a certificate has been successfully renewed.

Create a hook directory if necessary:

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
```

Create a hook:

```bash
sudo nano /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
```

Add:

```bash
#!/bin/sh
set -eu

/usr/bin/systemctl reload nginx
```

Make it executable:

```bash
sudo chmod 750 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
```

A deploy hook is useful when a service must reload after renewed certificates are installed.

Test renewal with:

```bash
sudo certbot renew --dry-run
```

Use a suitable test procedure for hooks because behavior during dry runs can depend on the Certbot version and hook type.

# 🗁 Verify Certificate Expiration

List installed certificates:

```bash
sudo certbot certificates
```

Inspect a certificate's validity dates:

```bash
openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout \
  -dates
```

Inspect its subject and issuer:

```bash
openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout \
  -subject \
  -issuer
```

Inspect the certificate's Subject Alternative Names:

```bash
openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout \
  -ext subjectAltName
```

# 🗁 Verify TLS Configuration

Use OpenSSL to inspect the TLS handshake:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Check a specific TLS version:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_2
```

Check TLS 1.3:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  -tls1_3
```

Inspect the negotiated protocol and cipher:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com </dev/null 2>/dev/null \
  | grep -E "Protocol|Cipher"
```

Check the HTTPS response:

```bash
curl -I https://example.com
```

# 🗁 Understand SNI

Server Name Indication (SNI) is a TLS extension that allows a client to specify the hostname it is connecting to during the TLS handshake.

It enables a single server IP address to host multiple HTTPS domains with different certificates.

NGINX uses the requested server name to select the appropriate TLS configuration.

When testing with OpenSSL, specify the hostname:

```bash
openssl s_client \
  -connect SERVER_IP_ADDRESS:443 \
  -servername example.com
```

Without SNI, the server may present a default certificate instead of the certificate for the intended hostname.

# 🗁 Understand TLS Termination and Upstream Encryption

TLS termination means that NGINX decrypts incoming HTTPS traffic and processes the resulting HTTP request.

A common architecture is:

```text
Client -- HTTPS --> NGINX -- HTTP --> Backend
```

This is appropriate when the backend is on the same trusted server and communicates through localhost.

For communication across separate servers or untrusted networks, consider encrypting the upstream connection as well:

```text
Client -- HTTPS --> NGINX -- HTTPS --> Backend
```

Example upstream configuration:

```nginx
location / {
    proxy_pass https://backend.internal.example;

    proxy_ssl_server_name on;
    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The backend certificate must be trusted by the NGINX host and valid for the upstream hostname. Configure the appropriate trusted CA bundle and certificate verification requirements for the environment.

# 🗁 Troubleshoot Common SSL/TLS Problems

**Certificate issuance fails**

Possible causes:

* DNS points to the wrong IP address.
* Port 80 is blocked.
* NGINX is not serving the expected hostname.
* The domain is not publicly reachable.
* Another server or proxy intercepts the ACME challenge.

Check DNS:

```bash
dig +short example.com
```

Check HTTP reachability:

```bash
curl -I http://example.com
```

Check firewall rules:

```bash
sudo ufw status
```

Inspect Certbot output and NGINX logs.

**Certificate name mismatch**

The certificate does not cover the hostname used by the client.

Inspect Subject Alternative Names:

```bash
openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout \
  -ext subjectAltName
```

Request or install a certificate that covers the required hostname.

**Certificate expired**

Check expiration:

```bash
sudo certbot certificates
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

Inspect the Certbot timer and renewal logs.

**NGINX fails to start after TLS configuration**

Check configuration:

```bash
sudo nginx -t
```

Common causes include:

* Incorrect certificate path.
* Missing private key.
* Incorrect file permissions.
* Invalid TLS directives.
* Duplicate or conflicting server blocks.

Inspect service logs:

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

**Browser reports an untrusted certificate**

Possible causes:

* Incomplete certificate chain.
* Self-signed certificate.
* Expired certificate.
* Incorrect hostname.
* Untrusted certificate authority.

Use `fullchain.pem` for the NGINX `ssl_certificate` directive when using a typical Let's Encrypt certificate.

**HTTPS works but HTTP still works**

Check the HTTP server block:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

Validate and reload NGINX.

**Mixed content warnings**

A page loaded over HTTPS may request resources through HTTP.

Update application URLs and configuration so scripts, stylesheets, images, API requests, and other resources use HTTPS.

**Renewal fails**

Inspect the scheduled timer:

```bash
systemctl list-timers | grep certbot
```

Run a dry test:

```bash
sudo certbot renew --dry-run
```

Check DNS, HTTP validation access, DNS plugin credentials, and renewal configuration.

**TLS handshake fails**

Inspect the handshake:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Check supported TLS protocols, certificate validity, SNI configuration, and server logs.

# 🗁 Monitor Certificate and TLS Health

A production deployment should monitor:

* Certificate expiration.
* Renewal success and failure.
* HTTPS endpoint availability.
* TLS handshake failures.
* Certificate hostname coverage.
* NGINX service availability.
* Backend application availability.

Useful commands:

```bash
sudo certbot certificates
sudo systemctl status nginx
sudo journalctl -u certbot.service
sudo journalctl -u nginx.service
```

The exact Certbot log and service names depend on the package and scheduling mechanism.

Certbot logs are commonly stored at:

```text
/var/log/letsencrypt/
```

# 🗁 SSL/TLS Best Practices

**Certificate management**

* Use certificates issued by trusted certificate authorities.
* Monitor certificate expiration.
* Verify automatic renewal.
* Keep private keys secret.
* Restrict access to certificate directories.
* Back up certificate and renewal configuration securely.
* Avoid unnecessary production certificate requests.

**TLS configuration**

* Use TLS 1.2 and TLS 1.3.
* Disable obsolete SSL and TLS versions.
* Use modern cipher configuration.
* Validate certificate chains.
* Configure correct server names.
* Test TLS compatibility with clients.

**Application security**

* Redirect HTTP to HTTPS.
* Use HSTS only after HTTPS is fully operational.
* Configure suitable security headers.
* Avoid mixed content.
* Secure backend communication when it crosses untrusted networks.
* Do not blindly trust forwarded headers.

**Operations**

* Test NGINX configuration before reloading.
* Test certificate renewal periodically.
* Monitor logs and certificate expiration.
* Document DNS and certificate dependencies.
* Keep NGINX, OpenSSL, and Certbot updated.

# 🗁 Verification Checklist

* [ ] Domain DNS resolves to the correct server.
* [ ] NGINX is installed and running.
* [ ] Firewall permits required HTTP and HTTPS traffic.
* [ ] Certbot is installed.
* [ ] The NGINX server block contains the correct domain.
* [ ] Certificate issuance succeeds.
* [ ] Certificate covers all required hostnames.
* [ ] NGINX uses the correct certificate and private key.
* [ ] HTTPS works from a browser.
* [ ] HTTP redirects to HTTPS.
* [ ] TLS 1.2 and TLS 1.3 work as intended.
* [ ] Obsolete SSL and TLS protocols are disabled.
* [ ] Certificate renewal is scheduled.
* [ ] Renewal dry run succeeds.
* [ ] Private key permissions are restricted.
* [ ] Security headers are configured appropriately.
* [ ] Mixed content issues are resolved.
* [ ] Backend proxying works through HTTPS.
* [ ] Certificate expiration is monitored.
* [ ] NGINX configuration passes validation.

# 🗁 Useful References

* [Let's Encrypt](https://letsencrypt.org/)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [Certbot Documentation](https://eff-certbot.readthedocs.io/)
* [Certbot Instructions](https://certbot.eff.org/instructions)
* [NGINX Documentation](https://nginx.org/en/docs/)
* [NGINX SSL Module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
* [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)
* [OpenSSL Documentation](https://docs.openssl.org/)
* [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)

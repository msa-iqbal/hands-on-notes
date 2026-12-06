# Configure HTTPS for a Deployed Application

HTTPS (Hypertext Transfer Protocol Secure) protects communication between a client and a web server using TLS (Transport Layer Security).

It provides:

* **Encryption:** Prevents network intermediaries from reading transmitted data.
* **Authentication:** Allows clients to verify the server's identity through its certificate.
* **Integrity:** Helps detect unauthorized modification of data in transit.

A production website should use HTTPS for login pages, APIs, dashboards, and other application endpoints.

This guide configures HTTPS on an Ubuntu server using Nginx and Let's Encrypt certificates managed by Certbot.

### 🖆 HTTPS Architecture

```mermaid
flowchart TD
    A["Browser"] -->|"HTTPS request :443"| B["Server Firewall"]
    B --> C["Nginx"]
    C --> D["TLS Certificate"]
    C --> E["Reverse Proxy"]
    E --> F["Application"]
    G["Let's Encrypt"] -->|"Certificate issuance"| D
    H["Certbot"] -->|"Renewal and deployment"| D
```

# 🗁 Understand HTTP and HTTPS

HTTP transfers application data without providing transport encryption by itself.

HTTPS uses HTTP over a TLS-protected connection.

| Feature | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| Encryption | No | Yes, using TLS |
| Server authentication | No TLS certificate | TLS certificate |
| Data integrity | No TLS protection | Protected by TLS |
| Browser security indicator | Not secure in modern browsers | Secure connection when correctly configured |

A typical production deployment supports HTTP only to redirect visitors to HTTPS.

# 🗁 Understand TLS Certificates

A TLS certificate associates a public key with a domain identity and is digitally signed by a certificate authority (CA).

A browser validates the certificate chain and checks whether the certificate is valid for the requested hostname.

A certificate normally contains:

* Subject or subject alternative names (SANs).
* Public key.
* Issuer information.
* Validity period.
* Certificate signature.
* Key usage and extended key usage information.

### 🖆 Certificate Validation Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Web Server
    participant C as Certificate Authority
    B->>S: Connect using TLS
    S-->>B: Present certificate and chain
    B->>B: Validate hostname and certificate chain
    B->>B: Check validity and trust
    B-->>S: Complete TLS handshake
    B->>S: Send encrypted HTTP request
```

A certificate does not encrypt traffic by itself. TLS uses the certificate and cryptographic handshake to establish secure session keys.

### 🖆 Certificate Types

| Certificate type | Description |
|---|---|
| Domain Validated (DV) | Validates control over the domain. |
| Organization Validated (OV) | Includes additional organization validation. |
| Extended Validation (EV) | Requires more extensive organization verification. |
| Wildcard | Covers a domain and its first-level subdomains, such as `*.example.com`. |
| Multi-domain | Covers multiple explicitly listed hostnames. |

Let's Encrypt provides free, automated domain-validated certificates.

A wildcard certificate requires DNS-based domain validation.

# 🗁 Prerequisites

Before configuring HTTPS, confirm the following:

* A registered domain name.
* DNS records pointing to the server.
* A publicly reachable Ubuntu server.
* Nginx installed and running.
* A valid Nginx server block.
* Inbound TCP port 80 available for HTTP validation.
* Inbound TCP port 443 available for HTTPS.
* Administrative access through `sudo`.

Example domain configuration:

```text
example.com       → 203.0.113.10
www.example.com   → 203.0.113.10
```

Replace the example domain and IP address with your actual values.

Check DNS:

```bash
dig +short example.com A
dig +short www.example.com A
```

Check Nginx:

```bash
sudo systemctl status nginx
```

Check the web server configuration:

```bash
sudo nginx -t
```

# 🗁 Allow HTTP and HTTPS Traffic

If UFW is enabled, allow the Nginx Full profile:

```bash
sudo ufw allow 'Nginx Full'
```

Verify the firewall rules:

```bash
sudo ufw status verbose
```

The Nginx Full profile normally permits TCP ports 80 and 443.

If the application runs on a cloud server, also allow inbound traffic through its cloud firewall or security group.

Do not expose internal application ports such as 3000 or 8000 publicly when Nginx is acting as the reverse proxy.

# 🗁 Install Certbot

Certbot obtains and manages certificates from Let's Encrypt.

On Ubuntu, the Snap package is a commonly recommended installation method.

Refresh Snap:

```bash
sudo snap install core
sudo snap refresh core
```

Install Certbot:

```bash
sudo snap install --classic certbot
```

Create the standard command symlink:

```bash
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
```

Verify the installation:

```bash
certbot --version
```

If the symlink already exists, inspect it rather than creating another one.

# 🗁 Configure the Nginx Server Block

Create or edit the Nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Use the following initial HTTP configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;
}
```

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-enabled/example.com
```

If the symbolic link already exists, do not recreate it.

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test HTTP access:

```bash
curl -I http://example.com
```

The domain must be reachable for the normal HTTP-01 validation process.

# 🗁 Obtain a Let's Encrypt Certificate

Certbot can automatically obtain a certificate and configure Nginx.

Run:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot will:

* Contact the Let's Encrypt certificate authority.
* Prove control over the requested domain names.
* Obtain the certificate.
* Configure Nginx to use the certificate.
* Offer an HTTP-to-HTTPS redirect option.

Follow the interactive prompts and provide a valid email address for certificate-related notifications.

After successful issuance, Certbot stores certificate files under:

```text
/etc/letsencrypt/live/example.com/
```

Common certificate files:

| File | Purpose |
|---|---|
| `cert.pem` | Server certificate. |
| `chain.pem` | Intermediate certificate chain. |
| `fullchain.pem` | Server certificate and intermediate chain. |
| `privkey.pem` | Private key. |

The private key must remain protected and should never be published or committed to source control.

### 🖆 Verify Certificate Installation

List installed certificates:

```bash
sudo certbot certificates
```

Inspect certificate details:

```bash
sudo openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout -subject -issuer -dates
```

Check Nginx configuration:

```bash
sudo nginx -t
```

Check the service:

```bash
sudo systemctl status nginx
```

# 🗁 Configure HTTPS Manually in Nginx

Certbot's Nginx installer normally modifies the server configuration automatically.

A manually managed configuration can be useful when you need more control over virtual hosts and redirects.

A basic HTTPS server block looks like this:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    ssl_certificate
        /etc/letsencrypt/live/example.com/fullchain.pem;

    ssl_certificate_key
        /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example.com.access.log;
    error_log /var/log/nginx/example.com.error.log;
}
```

Use the certificate paths generated for your actual certificate.

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Do not manually configure a certificate path before the corresponding certificate files exist.

# 🗁 Redirect HTTP to HTTPS

Once HTTPS is working, redirect HTTP requests to the secure endpoint.

Add a separate HTTP server block:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    return 301 https://example.com$request_uri;
}
```

The HTTPS server block should handle the requested hostname and application traffic.

This example redirects both the root and `www` hostnames to the root domain.

For example:

```text
http://example.com/products
    ↓
https://example.com/products

http://www.example.com/products
    ↓
https://example.com/products
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Test the redirect:

```bash
curl -I http://example.com
```

Expected response:

```text
HTTP/1.1 301 Moved Permanently
Location: https://example.com/
```

A permanent redirect helps browsers and search engines use the HTTPS URL.

# 🗁 Configure HTTPS for a Reverse Proxy Application

Many applications run behind Nginx instead of serving public traffic directly.

Example architecture:

```mermaid
flowchart TD
    A["Client"] -->|"HTTPS :443"| B["Nginx"]
    B -->|"HTTP localhost:3000"| C["Node.js Application"]
    C --> D["Database"]
```

The application listens on localhost port 3000.

Configure Nginx:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name example.com;

    ssl_certificate
        /etc/letsencrypt/live/example.com/fullchain.pem;

    ssl_certificate_key
        /etc/letsencrypt/live/example.com/privkey.pem;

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

Configure the HTTP redirect separately:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com;

    return 301 https://example.com$request_uri;
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 🖆 Configure the Application's Trusted Proxy

Applications behind a reverse proxy may need to trust forwarded request information.

For example, an Express application can enable proxy trust when Nginx is its trusted proxy:

```javascript
const express = require("express");

const app = express();

app.set("trust proxy", "loopback");

app.get("/", (req, res) => {
    res.json({
        secure: req.secure,
        protocol: req.protocol,
        hostname: req.hostname
    });
});

app.listen(3000, "127.0.0.1");
```

The trust configuration must match the actual network topology.

Do not blindly trust forwarded headers from arbitrary clients. Restrict the trusted proxy addresses and ensure the reverse proxy overwrites the relevant headers.

# 🗁 Configure HTTPS for Subdomains

Applications often use separate subdomains:

```text
example.com
www.example.com
api.example.com
admin.example.com
```

Each hostname must be included in an appropriate certificate.

For example:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com \
  -d api.example.com
```

Configure separate Nginx server blocks when the subdomains serve different applications.

For example, an API server block:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name api.example.com;

    ssl_certificate
        /etc/letsencrypt/live/example.com/fullchain.pem;

    ssl_certificate_key
        /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The certificate path must match the certificate Certbot actually created. If Certbot created a separate certificate lineage for the API hostname, use that lineage instead.

# 🗁 Configure a Wildcard Certificate

A wildcard certificate can cover multiple first-level subdomains.

Example:

```text
*.example.com
```

It can cover:

```text
api.example.com
admin.example.com
staging.example.com
```

It does not cover the root domain `example.com` unless the root domain is included separately.

Wildcard certificates require DNS-01 validation.

A typical Certbot command is:

```bash
sudo certbot certonly \
  --manual \
  --preferred-challenges dns \
  -d example.com \
  -d '*.example.com'
```

Certbot will request a DNS TXT record under:

```text
_acme-challenge.example.com
```

Add the exact TXT record value requested by Certbot to the authoritative DNS provider.

Verify the TXT record:

```bash
dig TXT _acme-challenge.example.com
```

Continue the Certbot process only after the requested record is visible.

Manual DNS validation is not automatically renewed without repeating the required challenge.

For automated renewal, use a supported DNS provider plugin or an appropriately secured DNS automation mechanism.

# 🗁 Configure TLS Security Settings

Nginx supports TLS configuration options that influence connection security and compatibility.

A basic modern TLS configuration can include:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;

ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;

ssl_session_tickets off;
```

These directives belong in the appropriate Nginx `http` or `server` context.

Keep Nginx and its TLS libraries updated to receive security fixes.

Avoid copying outdated cipher configurations from old tutorials. Use current recommendations appropriate for your Nginx and OpenSSL versions.

### 🖆 Add HSTS Carefully

HTTP Strict Transport Security (HSTS) tells browsers to use HTTPS for future requests to a domain.

Example:

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

This instructs browsers to remember the HTTPS requirement for one year.

Only enable HSTS after HTTPS works reliably across all intended hostnames and services.

The `includeSubDomains` directive extends the policy to subdomains. Use it only when every covered subdomain supports HTTPS.

The `preload` directive has additional operational requirements and should not be enabled casually.

# 🗁 Configure Automatic Certificate Renewal

Let's Encrypt certificates have a limited validity period.

Certbot normally installs a scheduled renewal mechanism with its package.

Check the Snap timer:

```bash
systemctl list-timers | grep snap.certbot
```

Check the Certbot renewal service:

```bash
sudo systemctl status snap.certbot.renew.service
```

Inspect renewal configuration:

```bash
sudo ls -l /etc/letsencrypt/renewal/
```

Test the renewal process:

```bash
sudo certbot renew --dry-run
```

A successful dry run confirms that the renewal process can complete in the test environment.

Certbot's Nginx integration can arrange for Nginx to use renewed certificates. For custom deployment workflows, use a deploy hook.

Example deploy hook:

```bash
sudo mkdir -p /etc/letsencrypt/renewal-hooks/deploy
sudo nano /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Add:

```bash
#!/bin/sh

set -eu

nginx -t
systemctl reload nginx
```

Make it executable:

```bash
sudo chmod 755 \
  /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

The hook runs after successful certificate renewal and validates Nginx before reloading it.

Do not create an additional renewal cron job when Certbot's installed timer already manages renewal.

# 🗁 Verify HTTPS

After certificate installation, verify the application from the command line.

Check response headers:

```bash
curl -I https://example.com
```

Check the complete connection:

```bash
curl -v https://example.com
```

Check the certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

The `-servername` option sends the hostname using Server Name Indication (SNI), which is important when a server hosts multiple TLS-enabled domains.

Inspect certificate dates and identity:

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Check HTTP redirection:

```bash
curl -I http://example.com
```

Follow redirects:

```bash
curl -IL http://example.com
```

Check the browser for:

* A valid certificate.
* The expected hostname.
* No certificate expiration errors.
* No mixed-content warnings.
* Successful application functionality.

# 🗁 Troubleshooting

### 🖆 Certbot Cannot Validate the Domain

Check DNS:

```bash
dig +short example.com
```

Check HTTP access:

```bash
curl -I http://example.com
```

Check whether Nginx is running:

```bash
sudo systemctl status nginx
```

Check port 80:

```bash
sudo ss -tulpn | grep ':80'
```

Possible causes:

* Domain resolves to the wrong IP.
* Port 80 is blocked.
* Nginx is not running.
* The domain's DNS records are incorrect.
* A cloud firewall blocks inbound traffic.
* The challenge path is intercepted by another Nginx rule.
* A proxy or CDN is misconfigured.

### 🖆 Certificate Does Not Match the Domain

Inspect the certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Check the certificate's subject alternative names:

```bash
sudo openssl x509 \
  -in /etc/letsencrypt/live/example.com/fullchain.pem \
  -noout -ext subjectAltName
```

Ensure the certificate includes every hostname served by the corresponding HTTPS server block.

### 🖆 Browser Shows Certificate Expired

Inspect certificate dates:

```bash
sudo certbot certificates
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

Inspect renewal timers:

```bash
systemctl list-timers | grep certbot
```

Check Certbot logs:

```bash
sudo tail -n 100 /var/log/letsencrypt/letsencrypt.log
```

After a successful renewal, verify that Nginx is using the renewed certificate.

### 🖆 Nginx Fails After Certificate Configuration

Test the configuration:

```bash
sudo nginx -t
```

Inspect service logs:

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

Check whether the certificate and private key files exist:

```bash
sudo ls -l /etc/letsencrypt/live/example.com/
```

Verify certificate file paths and Nginx syntax before reloading.

### 🖆 Too Many Redirects

Inspect all HTTP and HTTPS server blocks:

```bash
sudo nginx -T
```

Check whether:

* HTTP redirects to HTTPS.
* HTTPS redirects to HTTP.
* The application generates incorrect absolute URLs.
* A CDN or load balancer terminates TLS before Nginx.
* The application does not correctly interpret forwarded protocol headers.

When TLS terminates at a trusted upstream proxy, configure the application and Nginx according to that topology. Avoid redirect rules that repeatedly send requests between HTTP and HTTPS.

### 🖆 Mixed Content Warnings

Mixed content occurs when an HTTPS page loads resources using HTTP.

Examples include:

* Images.
* JavaScript files.
* CSS files.
* Fonts.
* API requests.
* Embedded resources.

Inspect browser developer tools and update resource URLs to HTTPS.

For application-generated links, update the configured public application URL and trusted proxy settings.

### 🖆 HTTPS Works but the Application Is Unavailable

Check the upstream application:

```bash
curl -I http://127.0.0.1:3000
```

Check its service:

```bash
sudo systemctl status myapp
```

Inspect Nginx error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Verify `proxy_pass`, upstream availability, application listening address, and application logs.

# 🗁 Operational Best Practices

* Use a trusted certificate authority.
* Automate certificate renewal.
* Test renewal periodically with `certbot renew --dry-run`.
* Keep private keys readable only by authorized system processes.
* Never commit private keys or certificate secrets to Git.
* Use modern TLS versions.
* Redirect HTTP to HTTPS after validating HTTPS access.
* Verify every hostname included in a certificate.
* Monitor certificate expiration.
* Keep Nginx, OpenSSL, and Certbot updated.
* Use HSTS only after HTTPS is fully operational.
* Ensure applications correctly handle reverse-proxy headers.
* Avoid exposing backend application ports publicly.
* Document certificate ownership and renewal mechanisms.
* Test certificate renewal and Nginx reload procedures.

# 🗁 Deployment Checklist

* [ ] Domain DNS resolves to the correct server.
* [ ] Nginx is installed and running.
* [ ] Nginx server block is configured.
* [ ] Port 80 is reachable.
* [ ] Port 443 is reachable.
* [ ] Cloud firewall rules permit required traffic.
* [ ] Certbot is installed.
* [ ] Let's Encrypt certificate is issued.
* [ ] Certificate includes all required hostnames.
* [ ] Nginx uses the correct certificate and private key.
* [ ] HTTPS connection succeeds.
* [ ] HTTP redirects to HTTPS.
* [ ] Reverse-proxy headers are configured correctly.
* [ ] Application URLs and callback settings use HTTPS.
* [ ] No mixed-content resources remain.
* [ ] Automatic renewal is configured.
* [ ] Renewal dry run succeeds.
* [ ] Nginx reload after renewal is verified.
* [ ] Certificate expiration monitoring is configured.
* [ ] Private key permissions are restricted.

# 🗁 Official Documentation

* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [Certbot Documentation](https://eff-certbot.readthedocs.io/)
* [Certbot Instructions](https://certbot.eff.org/instructions)
* [Nginx SSL Module Documentation](https://nginx.org/en/docs/http/ngx_http_ssl_module.html)
* [Mozilla SSL Configuration Generator](https://ssl-config.mozilla.org/)
* [OpenSSL Documentation](https://docs.openssl.org/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)

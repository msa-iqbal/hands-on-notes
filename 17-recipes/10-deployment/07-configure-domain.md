# Configure a Domain for a Deployed Application

A domain name provides a human-readable address for accessing an application over the internet.

Instead of accessing a server through an IP address such as `203.0.113.10`, users can access it through a domain such as `example.com`.

Configuring a domain for a deployed application involves:

* Registering a domain name.
* Managing DNS records.
* Connecting the domain to a server or hosting provider.
* Configuring the web server to recognize the domain.
* Supporting both the root domain and `www` subdomain.
* Verifying DNS propagation and application connectivity.
* Preparing the domain for HTTPS.

This guide uses an Ubuntu server with Nginx as an example. The DNS concepts also apply to Apache, cloud hosting, container platforms, and managed application services.

### 🖆 Domain Configuration Architecture

```mermaid
flowchart TD
    A["User enters example.com"] --> B["DNS Resolver"]
    B --> C["Authoritative DNS Provider"]
    C --> D["DNS Records"]
    D --> E["Server Public IP"]
    E --> F["Firewall"]
    F --> G["Nginx Virtual Host"]
    G --> H["Deployed Application"]
```

# 🗁 Understand Domain Name Components

Consider this domain:

```text
www.example.com
```

Its components are:

| Component | Value | Description |
|---|---|---|
| Subdomain | `www` | A hostname under the main domain. |
| Second-level domain | `example` | The registered domain label. |
| Top-level domain | `com` | The domain extension. |
| Fully qualified domain name | `www.example.com` | The complete hostname. |

Other common domain examples:

```text
example.com
api.example.com
admin.example.com
staging.example.com
mail.example.com
```

Each hostname can point to the same server or different infrastructure.

### 🖆 Root Domain and www Subdomain

The root domain is commonly called the apex domain:

```text
example.com
```

The `www` hostname is a subdomain:

```text
www.example.com
```

They are separate DNS names and should be configured intentionally.

A common deployment strategy is:

* Make `example.com` the primary hostname.
* Redirect `www.example.com` to `example.com`.
* Use separate subdomains for APIs or administrative interfaces when needed.

# 🗁 Register a Domain Name

A domain must be registered through an accredited registrar or an authorized domain reseller.

Examples of domain registrars include:

* [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/)
* [Namecheap](https://www.namecheap.com/)
* [Porkbun](https://porkbun.com/)
* [GoDaddy](https://www.godaddy.com/)

Check domain availability before registration.

Choose a domain that is:

* Easy to remember and spell.
* Relevant to the application or organization.
* Short enough to communicate clearly.
* Appropriate for the intended audience.
* Registered under an extension suitable for the project.

### 🖆 Domain Registration Considerations

Before purchasing a domain, review:

* Registration price.
* Renewal price.
* Registration period.
* Domain ownership and account access.
* WHOIS privacy availability where applicable.
* DNS management capabilities.
* Transfer and renewal policies.
* Account security and multi-factor authentication.

Keep registrar account credentials secure. Enable multi-factor authentication and domain transfer protection where available.

# 🗁 Understand DNS

DNS stands for Domain Name System.

It translates domain names into information that computers use to locate services, including IP addresses.

For example:

```text
example.com → 203.0.113.10
```

When a browser requests a domain, its DNS resolver looks up the relevant records and returns the configured answer.

### 🖆 DNS Resolution Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant R as Recursive Resolver
    participant T as DNS Root
    participant D as TLD Nameserver
    participant A as Authoritative DNS
    U->>R: Resolve example.com
    R->>T: Find .com nameservers
    T-->>R: Return TLD nameservers
    R->>D: Find example.com nameservers
    D-->>R: Return authoritative nameservers
    R->>A: Query A record
    A-->>R: Return server IP
    R-->>U: Return DNS answer
    U->>U: Connect to server IP
```

In normal operation, DNS resolvers cache responses. They do not necessarily repeat the complete resolution process for every request.

# 🗁 Understand DNS Record Types

DNS records define how a domain behaves.

| Record | Purpose | Example |
|---|---|---|
| `A` | Maps a hostname to an IPv4 address. | `example.com → 203.0.113.10` |
| `AAAA` | Maps a hostname to an IPv6 address. | `example.com → 2001:db8::10` |
| `CNAME` | Maps one hostname to another hostname. | `www → example.com` |
| `MX` | Specifies mail exchange servers. | `example.com → mail.example.net` |
| `TXT` | Stores text information for verification and policies. | SPF or domain verification. |
| `NS` | Identifies authoritative nameservers. | `ns1.example-dns.com` |
| `CAA` | Specifies which certificate authorities may issue certificates. | Allow a selected CA. |
| `SRV` | Defines the location of specific services. | Service hostname and port. |
| `PTR` | Maps an IP address to a hostname through reverse DNS. | Reverse lookup. |

### 🖆 A Record

An A record points a hostname to an IPv4 address.

Example:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `@` | `203.0.113.10` | 3600 |

The `@` symbol commonly represents the root domain, although DNS provider interfaces may use a blank name or the full domain instead.

### 🖆 AAAA Record

An AAAA record points a hostname to an IPv6 address.

Example:

| Type | Name | Value | TTL |
|---|---|---|---|
| AAAA | `@` | `2001:db8::10` | 3600 |

Only publish an AAAA record when the server and hosting environment are configured to accept IPv6 traffic.

An incorrect AAAA record can cause some users to experience connection failures even when the IPv4 configuration works.

### 🖆 CNAME Record

A CNAME record aliases one hostname to another hostname.

Example:

| Type | Name | Value |
|---|---|---|
| CNAME | `www` | `example.com` |

A CNAME cannot normally coexist with other record types at the same DNS name. The root domain has special DNS requirements, so providers may use ALIAS, ANAME, or CNAME flattening to support similar behavior at the apex.

### 🖆 MX Record

An MX record specifies which mail servers receive email for a domain.

Example:

| Type | Name | Priority | Value |
|---|---|---:|---|
| MX | `@` | 10 | `mail.example.com` |

Do not change existing MX records when configuring website hosting unless you intend to modify email delivery.

### 🖆 TXT Record

TXT records store text-based DNS information.

Common uses include:

* Domain ownership verification.
* SPF email sender policy.
* DKIM public key publication.
* DMARC email authentication policy.
* Cloud platform verification.

Example:

| Type | Name | Value |
|---|---|---|
| TXT | `@` | `v=spf1 include:example.net ~all` |

The value is illustrative. Use the exact value supplied by the email provider or verification service.

# 🗁 Prepare the Server

Before changing DNS, prepare the server so that it can receive traffic for the domain.

You need:

* A publicly reachable server.
* A stable public IP address or provider-supported endpoint.
* A configured web server.
* Application files or a running backend.
* Firewall access for required web traffic.

Check the server's network interfaces:

```bash
ip addr
```

Check the default route:

```bash
ip route
```

Check the public IPv4 address from the server:

```bash
curl -4 https://ifconfig.me
```

Check the public IPv6 address, if available:

```bash
curl -6 https://ifconfig.me
```

The public IP returned by an external service may differ from a private interface address when the server is behind NAT.

For production, use a stable address or a provider-supported load balancer or hostname.

### 🖆 Install Nginx

Update packages:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable and start Nginx:

```bash
sudo systemctl enable --now nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Verify that it responds locally:

```bash
curl -I http://127.0.0.1
```

# 🗁 Configure DNS Records

Open the DNS management interface provided by your domain registrar or DNS hosting provider.

Create records for the root domain and `www` hostname.

Example configuration:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | `@` | `203.0.113.10` | 3600 |
| CNAME | `www` | `example.com` | 3600 |

Replace `203.0.113.10` with the actual public IPv4 address of your server.

If the server supports IPv6 and is correctly configured, add an AAAA record:

| Type | Name | Value | TTL |
|---|---|---|---|
| AAAA | `@` | `2001:db8::10` | 3600 |

Use your actual IPv6 address.

### 🖆 Understand DNS TTL

TTL stands for Time to Live.

It determines how long DNS resolvers may cache a record before querying again.

For example:

```text
TTL = 3600 seconds
```

This represents one hour.

Common TTL values:

| TTL | Duration | Typical use |
|---:|---|---|
| 60 | 1 minute | Short-term testing or planned changes. |
| 300 | 5 minutes | Temporary migration configuration. |
| 1800 | 30 minutes | General DNS configuration. |
| 3600 | 1 hour | Common production setting. |
| 86400 | 24 hours | Stable records that rarely change. |

Reducing TTL before a planned migration can help reduce caching delays, but it does not guarantee immediate global DNS updates.

# 🗁 Configure Nameservers

A domain's authoritative DNS provider is determined by its delegated nameservers.

For example:

```text
ns1.example-dns.com
ns2.example-dns.com
```

You can manage DNS records in the provider currently hosting the authoritative DNS zone.

If changing DNS providers:

* Create the new DNS zone first.
* Recreate all required DNS records.
* Verify website, email, and verification records.
* Change the nameserver delegation at the registrar.
* Monitor resolution through multiple DNS resolvers.

Changing nameservers without migrating existing records can interrupt website access, email delivery, and other domain services.

Check delegated nameservers:

```bash
dig NS example.com
```

Or:

```bash
nslookup -type=NS example.com
```

# 🗁 Configure the Nginx Virtual Host

DNS directs users to the server. Nginx must also know which application should respond to the requested hostname.

Create a server block:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add:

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

Create the document root:

```bash
sudo mkdir -p /var/www/example.com
```

Create a test page:

```bash
sudo nano /var/www/example.com/index.html
```

Add:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Example Domain</title>
</head>
<body>
    <h1>Domain configured successfully</h1>
    <p>Nginx is serving this website.</p>
</body>
</html>
```

Set appropriate ownership and permissions:

```bash
sudo chown -R www-data:www-data /var/www/example.com
sudo find /var/www/example.com -type d -exec chmod 755 {} \;
sudo find /var/www/example.com -type f -exec chmod 644 {} \;
```

Enable the server block:

```bash
sudo ln -s \
  /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-enabled/example.com
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

The default Nginx site may need to be disabled if it conflicts with the intended default-host behavior:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Only remove the default site after confirming it is not required by another application.

# 🗁 Configure the Firewall

Allow web traffic through the server firewall.

If UFW is enabled, check its current rules:

```bash
sudo ufw status verbose
```

Allow Nginx HTTP and HTTPS traffic:

```bash
sudo ufw allow 'Nginx Full'
```

The Nginx Full profile normally permits TCP ports 80 and 443.

If UFW is not enabled and you intend to use it, first ensure that SSH access is allowed:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

Check the rules:

```bash
sudo ufw status numbered
```

If the server is hosted by a cloud provider, also configure the provider's security group, network firewall, or equivalent inbound rules.

Allow only the required ports.

# 🗁 Test DNS Resolution

After saving DNS records, verify that they resolve correctly.

Query the A record:

```bash
dig A example.com
```

Query the AAAA record:

```bash
dig AAAA example.com
```

Query the `www` hostname:

```bash
dig www.example.com
```

Query a specific public resolver:

```bash
dig @1.1.1.1 example.com
```

```bash
dig @8.8.8.8 example.com
```

Display a concise answer:

```bash
dig +short example.com
```

Check DNS resolution using `nslookup`:

```bash
nslookup example.com
```

### 🖆 Verify the Authoritative Answer

Query the authoritative nameserver directly:

```bash
dig NS example.com
```

Then query one of the returned nameservers:

```bash
dig @ns1.example-dns.com example.com A
```

Replace the nameserver with the actual authoritative nameserver.

This helps distinguish an incorrect DNS zone from resolver caching.

### 🖆 Understand DNS Propagation

DNS changes are not necessarily visible everywhere at the same time.

Different resolvers may retain previously cached answers until their TTL expires.

A useful verification process is:

```mermaid
flowchart TD
    A["Update DNS Records"] --> B["Query Authoritative DNS"]
    B --> C{"Correct Answer?"}
    C -->|No| D["Fix DNS Zone"]
    D --> B
    C -->|Yes| E["Query Public Resolvers"]
    E --> F{"Expected IP Returned?"}
    F -->|No| G["Check TTL and Resolver Cache"]
    G --> E
    F -->|Yes| H["Test Server Connectivity"]
    H --> I["Test Domain in Browser"]
```

Avoid assuming that a fixed number of minutes guarantees propagation. The actual delay depends on previous TTL values, resolver behavior, and DNS provider configuration.

# 🗁 Test the Website Before DNS Is Fully Updated

You can test the Nginx virtual host before public DNS has propagated.

Use `curl` with the `Host` header:

```bash
curl -I \
  -H "Host: example.com" \
  http://203.0.113.10
```

Alternatively, use `curl --resolve`:

```bash
curl -I \
  --resolve example.com:80:203.0.113.10 \
  http://example.com
```

This connects to the specified IP while sending the requested hostname.

For browser testing, you can temporarily add a hosts-file entry on your workstation.

Linux:

```bash
sudo nano /etc/hosts
```

Add:

```text
203.0.113.10 example.com www.example.com
```

Windows:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add the same mapping using an administrator editor.

Remove the temporary entry after testing to avoid unexpected future resolution behavior.

# 🗁 Configure a Canonical Domain

A website may be accessible through multiple hostnames:

```text
example.com
www.example.com
```

Search engines and applications benefit from choosing one canonical hostname.

For this example, `example.com` is the primary hostname.

Update the Nginx configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name www.example.com;

    return 301 http://example.com$request_uri;
}

server {
    listen 80;
    listen [::]:80;

    server_name example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

This redirects `www.example.com` to the root domain over HTTP.

When HTTPS is configured, the redirect should use HTTPS. The HTTPS version of the `www` hostname must also have a valid certificate before it can safely redirect visitors.

Update application settings where necessary:

* Public application URL.
* API base URL.
* OAuth callback URLs.
* CORS allowed origins.
* Cookie domain and security settings.
* Email links.
* Webhook endpoints.
* Search engine canonical URLs.

A DNS record alone does not update these application-level settings.

# 🗁 Configure Subdomains

Subdomains allow multiple services to operate under one registered domain.

Example:

```text
example.com
www.example.com
api.example.com
admin.example.com
staging.example.com
```

Create DNS records:

| Type | Name | Value |
|---|---|---|
| A | `@` | `203.0.113.10` |
| CNAME | `www` | `example.com` |
| A | `api` | `203.0.113.20` |
| A | `admin` | `203.0.113.30` |
| A | `staging` | `203.0.113.40` |

The addresses are illustrative.

Configure a separate Nginx server block for an API:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name api.example.com;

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

This configuration assumes the API application listens on localhost port 3000.

Create additional server blocks for other applications as required.

# 🗁 Verify Domain Connectivity

After DNS and web server configuration, test the domain.

Check HTTP response headers:

```bash
curl -I http://example.com
```

Check the full response:

```bash
curl -v http://example.com
```

Test the root domain and `www` hostname:

```bash
curl -I http://example.com
curl -I http://www.example.com
```

Check server-side listeners:

```bash
sudo ss -tulpn
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Inspect Nginx access logs:

```bash
sudo tail -f /var/log/nginx/example.com.access.log
```

Inspect Nginx error logs:

```bash
sudo tail -f /var/log/nginx/example.com.error.log
```

# 🗁 Troubleshooting

### 🖆 Domain Does Not Resolve

Check the A record:

```bash
dig +short example.com A
```

Check authoritative nameservers:

```bash
dig NS example.com
```

Possible causes:

* Missing DNS records.
* Incorrect nameserver delegation.
* Incorrect A or AAAA record.
* DNS changes not visible in the resolver cache.
* Expired domain registration.
* DNS zone configured at the wrong provider.

### 🖆 Domain Resolves to the Wrong IP

Inspect the DNS answer:

```bash
dig example.com A
```

Compare the returned IP with the actual server public IP.

Check the authoritative DNS provider and update the incorrect record.

Also inspect AAAA records if some clients connect over IPv6:

```bash
dig example.com AAAA
```

### 🖆 Nginx Shows the Default Welcome Page

Check enabled server blocks:

```bash
ls -l /etc/nginx/sites-enabled/
```

Inspect the configuration:

```bash
sudo nginx -T
```

Verify that the intended `server_name` matches the requested hostname.

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 🖆 Connection Refused

Check whether Nginx is running:

```bash
sudo systemctl status nginx
```

Check listening ports:

```bash
sudo ss -tulpn | grep -E ':80|:443'
```

Check firewall rules:

```bash
sudo ufw status verbose
```

Also inspect cloud firewall or security group rules.

### 🖆 Connection Times Out

Possible causes:

* Incorrect server IP address.
* Firewall blocking inbound traffic.
* Cloud security group restrictions.
* Incorrect routing.
* Server unavailable.
* Network provider filtering.

Test connectivity to the server:

```bash
ping 203.0.113.10
```

Ping may be blocked, so a failed ping does not by itself prove that HTTP connectivity is unavailable.

Test the HTTP port:

```bash
nc -vz 203.0.113.10 80
```

### 🖆 www Works but Root Domain Does Not

Check both records:

```bash
dig example.com
dig www.example.com
```

Verify that the root domain has a valid A record or supported apex alias.

Check that the Nginx server block includes both hostnames where appropriate.

### 🖆 Website Works on IPv4 but Not IPv6

Check the AAAA record:

```bash
dig example.com AAAA
```

Check IPv6 listeners:

```bash
sudo ss -tulpn -6
```

Ensure the server has working IPv6 connectivity, Nginx listens on IPv6, and the firewall permits the required traffic.

Remove an incorrect AAAA record if the hosting environment does not support IPv6.

# 🗁 Domain Security and Operational Practices

* Enable multi-factor authentication on the domain registrar account.
* Use registrar transfer locks where appropriate.
* Keep domain registration and payment details current.
* Use a stable public IP or managed hosting endpoint.
* Keep DNS records documented.
* Remove obsolete records after migrations.
* Avoid publishing unnecessary internal infrastructure details.
* Restrict DNS management permissions.
* Preserve existing MX and TXT records when changing website DNS.
* Use HTTPS for production websites.
* Configure CAA records when certificate issuance restrictions are required.
* Monitor domain expiration dates.
* Keep DNS changes under version control or in documented change records.
* Use separate subdomains for distinct applications when appropriate.
* Verify DNS and application behavior after every migration.

# 🗁 Deployment Checklist

* [ ] Domain is registered.
* [ ] Registrar account is secured.
* [ ] Authoritative DNS provider is identified.
* [ ] Server has a stable public endpoint.
* [ ] Nginx is installed and running.
* [ ] Root domain A record is configured.
* [ ] IPv6 AAAA record is configured only when supported.
* [ ] `www` hostname is configured.
* [ ] Existing email-related DNS records are preserved.
* [ ] Nginx virtual host is configured.
* [ ] Server firewall permits required traffic.
* [ ] Cloud firewall permits required traffic.
* [ ] DNS answers are verified.
* [ ] Root domain resolves to the expected endpoint.
* [ ] `www` hostname resolves correctly.
* [ ] HTTP connectivity is tested.
* [ ] Canonical hostname behavior is configured.
* [ ] Application URLs and callback settings are updated.
* [ ] Logs and monitoring are checked.
* [ ] Domain renewal and DNS ownership are documented.

# 🗁 Official Documentation

* [ICANN - Domain Name Registration](https://www.icann.org/resources/pages/domain-name-registration-process-2017-06-20-en)
* [Cloudflare DNS Documentation](https://developers.cloudflare.com/dns/)
* [Google Public DNS](https://developers.google.com/speed/public-dns)
* [Google Admin Toolbox - Dig](https://toolbox.googleapps.com/apps/dig/)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)

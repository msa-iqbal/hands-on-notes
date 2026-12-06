# Nginx Security

Nginx is commonly deployed as a web server, reverse proxy, load balancer, and application gateway. Because it often handles public internet traffic, securing its configuration is an important part of infrastructure security.

A secure Nginx deployment should address:

* Access control and request restrictions.
* TLS configuration.
* Security-related HTTP headers.
* Request size and timeout limits.
* Rate limiting and connection limiting.
* Protection of sensitive files.
* Server information disclosure.
* Reverse proxy security.
* Logging and monitoring.
* Secure configuration management.

# 🗁 Nginx Security Fundamentals

### 🖆 Security Objectives

The main security objectives of an Nginx deployment include:

| Objective | Description |
|---|---|
| Confidentiality | Prevent unauthorized access to sensitive information |
| Integrity | Protect requests, responses, and configuration from unauthorized modification |
| Availability | Reduce the impact of excessive traffic and resource exhaustion |
| Authentication | Verify the identity of users and services |
| Authorization | Restrict access to protected resources |
| Visibility | Record and monitor suspicious activity |

### 🖆 Common Nginx Security Risks

Common security problems include:

* Exposing environment files and application configuration.
* Serving sensitive backup files.
* Using outdated TLS protocols.
* Allowing unrestricted HTTP request sizes.
* Accepting excessive requests from a single client.
* Exposing internal application services.
* Trusting spoofed forwarded headers.
* Running Nginx with unnecessary privileges.
* Using insecure file permissions.
* Revealing unnecessary server information.

### 🖆 Security Layers

A secure deployment uses multiple layers rather than relying on one Nginx directive.

```mermaid
flowchart TD
    A["Internet Traffic"] --> B["Network Firewall"]
    B --> C["Nginx TLS Endpoint"]
    C --> D["Request Validation"]
    D --> E["Access and Rate Controls"]
    E --> F["Reverse Proxy"]
    F --> G["Application Server"]
    G --> H["Database and Internal Services"]
    C --> I["Security Logs and Monitoring"]
    F --> I
    G --> I
```

# 🗁 Hiding Server Information

### 🖆 The `server_tokens` Directive

By default, Nginx may include its version in certain error responses and the `Server` response header.

Disable version disclosure:

```nginx
http {
    server_tokens off;
}
```

This reduces unnecessary information exposure.

It does not completely hide the fact that Nginx is being used. The `Server` header may still identify the software.

### 🖆 Custom Server Header

You can control response headers using additional modules or a reverse proxy in front of Nginx.

For example, the third-party headers-more module provides:

```nginx
more_clear_headers Server;
```

This directive is not part of standard Nginx Open Source. Verify module availability before using it.

Removing the server header is a minor hardening measure, not a replacement for patching and secure configuration.

# 🗁 Protecting Sensitive Files

### 🖆 Block Hidden Files

Hidden files commonly contain sensitive information.

Examples:

```text
.env
.git/
.htaccess
.ssh/
```

Block access to hidden files:

```nginx
location ~ /\. {
    deny all;
}
```

This prevents requests for hidden path components.

If a particular hidden resource must be accessible, define a deliberate exception and keep it narrowly scoped.

### 🖆 Block Sensitive File Extensions

Configuration files, logs, database dumps, and backups should not be publicly accessible.

```nginx
location ~* \.(env|ini|log|sql|bak|old|swp|conf)$ {
    deny all;
    return 404;
}
```

A more precise rule may be needed depending on the application's file naming conventions.

### 🖆 Restrict Access to Configuration Directories

Never expose application configuration directories through the public document root.

For example:

```nginx
location ~* ^/(config|storage|private|backup)/ {
    deny all;
}
```

The preferred solution is to keep sensitive files outside the web root entirely.

### 🖆 Protect Source Control Directories

Git metadata should not be publicly accessible.

```nginx
location ~* /\.git {
    deny all;
    return 404;
}
```

Also ensure deployment procedures do not copy unnecessary development files into the production document root.

# 🗁 Access Control

### 🖆 IP-Based Access Restrictions

Nginx can allow or deny requests based on client IP addresses.

```nginx
location /admin/ {
    allow 192.168.1.0/24;
    allow 10.0.0.10;
    deny all;
}
```

This restricts the administrative path to the specified IP addresses.

Use IP restrictions as one security layer, not as the only authentication mechanism.

### 🖆 Restricting an Entire Server

You can apply access rules at the server level:

```nginx
server {
    listen 80;
    server_name internal.example.com;

    allow 10.0.0.0/8;
    deny all;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

### 🖆 HTTP Basic Authentication

Nginx supports HTTP Basic Authentication through the `auth_basic` and `auth_basic_user_file` directives.

Install the password utility on Debian or Ubuntu:

```bash
sudo apt install apache2-utils
```

Create a password file:

```bash
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

Add additional users without overwriting the existing file:

```bash
sudo htpasswd /etc/nginx/.htpasswd developer
```

Configure Nginx:

```nginx
location /admin/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

Basic Authentication credentials are encoded, not encrypted. Always use HTTPS to protect them during transmission.

### 🖆 Disable Authentication for a Specific Location

A nested location can disable inherited authentication:

```nginx
location /admin/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location = /admin/health {
        auth_basic off;
    }
}
```

Use this carefully and ensure the exposed endpoint contains no sensitive information.

# 🗁 HTTP Security Headers

### 🖆 Understanding Security Headers

Security headers communicate browser security policies and help reduce certain classes of client-side attacks.

Nginx can add response headers using `add_header`.

### 🖆 X-Content-Type-Options

This header prevents browsers from MIME-sniffing a response away from its declared content type.

```nginx
add_header X-Content-Type-Options "nosniff" always;
```

It is particularly useful when serving user-uploaded or mixed-content files.

### 🖆 Referrer-Policy

The Referrer-Policy header controls how much referrer information browsers send when navigating between resources.

```nginx
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

This policy sends the origin for cross-origin requests while preserving full referrer information for same-origin requests under normal HTTPS conditions.

### 🖆 Content-Security-Policy

Content Security Policy (CSP) restricts which sources browsers may load or execute.

Example:

```nginx
add_header Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'" always;
```

Important directives:

| Directive | Purpose |
|---|---|
| `default-src` | Default resource source policy |
| `script-src` | Controls JavaScript sources |
| `style-src` | Controls stylesheet sources |
| `img-src` | Controls image sources |
| `font-src` | Controls font sources |
| `connect-src` | Controls fetch, XHR, and WebSocket connections |
| `object-src` | Controls embedded objects |
| `frame-ancestors` | Controls which sites can embed the page |
| `base-uri` | Restricts document base URLs |

A strict CSP may break an existing application if it relies on inline scripts, external services, or dynamically loaded resources. Test policies using report-only mode before enforcement.

### 🖆 Permissions-Policy

Permissions-Policy controls access to selected browser features.

Example:

```nginx
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

This disables those features for the document and its embedded content, subject to browser support.

Only disable capabilities that the application does not need.

### 🖆 HSTS

HTTP Strict Transport Security instructs browsers to use HTTPS for future requests.

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

Only enable HSTS after HTTPS is correctly deployed.

Including `includeSubDomains` or `preload` requires additional care because the policy affects a wider hostname scope.

# 🗁 Rate Limiting

### 🖆 What Is Rate Limiting?

Rate limiting controls how frequently a client can send requests.

It helps protect applications against:

* Excessive automated requests.
* Brute-force login attempts.
* API abuse.
* Request floods.
* Unintentional client traffic spikes.

Nginx provides the `limit_req` module for request-rate limiting.

### 🖆 Define a Rate Limit Zone

Define the zone in the `http` context:

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;
}
```

Explanation:

* `$binary_remote_addr`: Identifies clients using their binary IP address.
* `zone=api_limit:10m`: Allocates shared memory for tracking request states.
* `rate=10r/s`: Defines an average rate of 10 requests per second per key.

### 🖆 Apply Rate Limiting

Use the defined zone inside a location:

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        limit_req zone=api_limit burst=20;

        proxy_pass http://127.0.0.1:3000;
    }
}
```

The `burst` parameter allows temporary request bursts above the configured average rate.

### 🖆 Configure Request Delays

Nginx can delay requests that exceed the configured rate while they remain within the allowed burst.

```nginx
location /api/ {
    limit_req zone=api_limit burst=20 delay=10;

    proxy_pass http://127.0.0.1:3000;
}
```

The `delay` parameter specifies how many excess requests may be processed without delay before additional requests are delayed.

Use `nodelay` when allowed burst requests should be forwarded immediately:

```nginx
limit_req zone=api_limit burst=20 nodelay;
```

### 🖆 Configure Rate Limit Responses

You can define the HTTP status code returned when requests are rejected:

```nginx
limit_req_status 429;
```

HTTP 429 means Too Many Requests.

### 🖆 Different Limits for Different Endpoints

Sensitive endpoints may require stricter limits than ordinary content.

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=general_api:10m
        rate=20r/s;

    limit_req_zone $binary_remote_addr
        zone=login_limit:10m
        rate=5r/m;

    server {
        listen 80;
        server_name example.com;

        location /api/ {
            limit_req zone=general_api burst=30;
            proxy_pass http://127.0.0.1:3000;
        }

        location /login {
            limit_req zone=login_limit burst=5;
            proxy_pass http://127.0.0.1:3000;
        }
    }
}
```

The rate values should be selected according to application behavior and expected client traffic.

# 🗁 Connection Limiting

### 🖆 Understanding Connection Limits

Rate limiting controls request frequency, while connection limiting controls the number of simultaneous connections associated with a client key.

Nginx provides the `limit_conn` module.

### 🖆 Define a Connection Limit Zone

```nginx
http {
    limit_conn_zone $binary_remote_addr
        zone=conn_limit:10m;
}
```

### 🖆 Apply Connection Limits

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        limit_conn conn_limit 10;

        proxy_pass http://127.0.0.1:3000;
    }
}
```

This limits each client key to 10 concurrent connections in the applicable location.

### 🖆 Configure Connection Limit Responses

```nginx
limit_conn_status 429;
```

This returns HTTP 429 when the connection limit is exceeded.

Connection limits and request-rate limits solve different problems and are often used together.

# 🗁 Request Size and Timeout Protection

### 🖆 Limit Request Body Size

Large request bodies can consume memory, storage, and backend resources.

Use `client_max_body_size`:

```nginx
server {
    listen 80;
    server_name example.com;

    client_max_body_size 10m;
}
```

This limits the request body size to 10 MB.

For a dedicated upload endpoint:

```nginx
location /uploads/ {
    client_max_body_size 50m;

    proxy_pass http://127.0.0.1:3000;
}
```

Requests exceeding the configured limit normally receive HTTP 413 Payload Too Large.

### 🖆 Configure Client Timeouts

Nginx provides several timeout directives.

```nginx
http {
    client_header_timeout 15s;
    client_body_timeout 30s;
    send_timeout 30s;
}
```

| Directive | Purpose |
|---|---|
| `client_header_timeout` | Maximum time allowed to receive request headers |
| `client_body_timeout` | Maximum interval between client body reads |
| `send_timeout` | Maximum interval between successive client writes |

These settings help prevent connections from remaining occupied indefinitely.

### 🖆 Configure Upstream Timeouts

For reverse proxy connections:

```nginx
location /api/ {
    proxy_connect_timeout 5s;
    proxy_send_timeout 30s;
    proxy_read_timeout 30s;

    proxy_pass http://127.0.0.1:3000;
}
```

These directives control different stages of communication with the upstream server.

Timeouts should reflect actual application requirements. Very short values can interrupt legitimate long-running operations.

# 🗁 Reverse Proxy Security

### 🖆 Protect Internal Services

Do not expose internal application services unnecessarily.

A typical architecture is:

```text
Internet
   |
   v
Public Nginx :443
   |
   v
Private Application :3000
```

The application server should ideally listen on a loopback interface or private network interface rather than all public interfaces.

For example:

```bash
127.0.0.1:3000
```

Then configure:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
}
```

### 🖆 Set Forwarded Headers Carefully

A reverse proxy commonly forwards client and request information:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

The backend should trust forwarded headers only when they come from known proxy infrastructure.

If Nginx is itself behind another load balancer, configure the real client IP handling using explicitly trusted proxy addresses. Do not trust arbitrary client-supplied `X-Forwarded-For` values.

### 🖆 Restrict Upstream Access

Use network firewall rules to prevent direct public access to internal application ports.

For example, a host-based firewall can allow public access to ports 80 and 443 while restricting port 3000 to local or trusted network traffic.

Nginx configuration alone does not replace network-level access controls.

# 🗁 Restricting HTTP Methods

### 🖆 Allow Only Required Methods

Static websites commonly need only `GET` and `HEAD`.

```nginx
location /assets/ {
    limit_except GET HEAD {
        deny all;
    }
}
```

For an API, the allowed methods should match its application contract.

Example:

```nginx
location /api/ {
    limit_except GET POST PUT PATCH DELETE OPTIONS {
        deny all;
    }

    proxy_pass http://127.0.0.1:3000;
}
```

Do not blindly disable methods required by the application, such as `OPTIONS` for CORS preflight requests.

### 🖆 Return a Specific Status for Disallowed Methods

You can use an explicit response:

```nginx
location /assets/ {
    if ($request_method !~ ^(GET|HEAD)$) {
        return 405;
    }
}
```

For more complex rules, prefer clear location-based configuration and carefully test Nginx rewrite-module behavior.

# 🗁 File Permissions and Process Security

### 🖆 Run Nginx Workers with Least Privilege

Nginx commonly starts a privileged master process and runs worker processes under a less privileged account.

Example:

```nginx
user www-data;
worker_processes auto;
```

The master process needs privileges for operations such as binding to privileged ports. Worker processes should have only the permissions necessary to serve requests.

### 🖆 Protect Private Keys

TLS private keys should not be readable by ordinary users.

Inspect permissions:

```bash
sudo ls -l /etc/letsencrypt/live/example.com/
sudo ls -l /etc/letsencrypt/archive/example.com/
```

Do not place private keys in:

* Public document roots.
* Source control repositories.
* Public container images.
* World-readable directories.

### 🖆 Protect Nginx Configuration Files

Configuration files may contain internal hostnames, paths, authentication settings, and sensitive references.

Use appropriate ownership and permissions:

```bash
sudo chown root:root /etc/nginx/nginx.conf
sudo chmod 644 /etc/nginx/nginx.conf
```

Files containing actual credentials or secrets should use stricter permissions and preferably external secret-management systems.

### 🖆 Keep Nginx Updated

Regularly update:

* Nginx packages.
* OpenSSL libraries.
* Operating system security patches.
* Third-party modules.
* Application dependencies.

Check the installed version:

```bash
nginx -v
```

Check the build configuration:

```bash
nginx -V
```

Use supported package repositories and monitor relevant security advisories.

# 🗁 Logging and Security Monitoring

### 🖆 Access Logs

Access logs record incoming requests.

```nginx
access_log /var/log/nginx/access.log;
```

They can help identify:

* Repeated requests.
* Unusual HTTP methods.
* Suspicious URL paths.
* Excessive client activity.
* Unexpected response codes.

### 🖆 Error Logs

Configure the error log:

```nginx
error_log /var/log/nginx/error.log warn;
```

Common log levels include:

* `debug`
* `info`
* `notice`
* `warn`
* `error`
* `crit`
* `alert`
* `emerg`

The `debug` level requires a compatible Nginx build and should generally be enabled only for troubleshooting.

### 🖆 Custom Security Log Format

Create a custom log format:

```nginx
http {
    log_format security_log
        '$remote_addr '
        '[$time_local] '
        '"$request" '
        'status=$status '
        'bytes=$body_bytes_sent '
        'referer="$http_referer" '
        'agent="$http_user_agent" '
        'request_time=$request_time';

    access_log /var/log/nginx/security-access.log security_log;
}
```

Avoid logging sensitive information such as passwords, access tokens, session identifiers, or complete authorization headers.

### 🖆 Monitor Suspicious Activity

Useful indicators include:

* Repeated HTTP 401 or 403 responses.
* Large numbers of HTTP 404 responses.
* Repeated requests to sensitive paths.
* Excessive HTTP 429 responses.
* Unusual request rates.
* Abnormal upload sizes.
* Unexpected upstream failures.

Security monitoring should combine Nginx logs with application logs, operating system monitoring, and firewall events.

# 🗁 Complete Nginx Security Configuration

### 🖆 Hardened Configuration Example

The following example combines several common security controls.

```nginx
http {
    server_tokens off;

    limit_req_zone $binary_remote_addr
        zone=general_limit:10m
        rate=10r/s;

    limit_req_zone $binary_remote_addr
        zone=login_limit:10m
        rate=5r/m;

    limit_conn_zone $binary_remote_addr
        zone=connection_limit:10m;

    log_format security_log
        '$remote_addr [$time_local] '
        '"$request" status=$status '
        'request_time=$request_time';

    access_log /var/log/nginx/security-access.log security_log;

    server {
        listen 80;
        server_name example.com;

        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name example.com;

        root /var/www/example;
        index index.html;

        ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

        ssl_protocols TLSv1.2 TLSv1.3;

        client_max_body_size 10m;
        client_header_timeout 15s;
        client_body_timeout 30s;
        send_timeout 30s;

        add_header Strict-Transport-Security "max-age=31536000" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header X-Frame-Options "SAMEORIGIN" always;

        location ~ /\. {
            deny all;
            return 404;
        }

        location ~* \.(env|ini|log|sql|bak|old|conf)$ {
            deny all;
            return 404;
        }

        location /admin/ {
            auth_basic "Restricted Area";
            auth_basic_user_file /etc/nginx/.htpasswd;

            allow 192.168.1.0/24;
            deny all;
        }

        location /login {
            limit_req zone=login_limit burst=5;
            limit_req_status 429;

            proxy_pass http://127.0.0.1:3000;
        }

        location /api/ {
            limit_req zone=general_limit burst=20;
            limit_conn connection_limit 10;

            proxy_connect_timeout 5s;
            proxy_read_timeout 30s;

            proxy_pass http://127.0.0.1:3000;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

This is a starting point rather than a universal security policy. Adjust IP restrictions, authentication, rate limits, upload sizes, headers, and upstream settings to the application's requirements.

# 🗁 Security Testing and Troubleshooting

### 🖆 Validate Configuration

Check the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Inspect Security Headers

Use `curl`:

```bash
curl -I https://example.com
```

Check for expected headers:

```text
Strict-Transport-Security
X-Content-Type-Options
Referrer-Policy
X-Frame-Options
```

### 🖆 Test Restricted Files

Try requesting a hidden file:

```bash
curl -I https://example.com/.env
```

Try requesting a backup file:

```bash
curl -I https://example.com/database.sql
```

The requests should not reveal the contents of sensitive files.

### 🖆 Test Rate Limiting

Generate repeated requests:

```bash
for i in $(seq 1 30); do
    curl -s -o /dev/null -w "%{http_code}\n" \
        https://example.com/login
done
```

Observe whether requests exceeding the configured policy receive HTTP 429.

### 🖆 Common Security Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Hidden files accessible | Missing access restriction | Block hidden paths and move secrets outside the web root |
| Excessive requests | No rate limiting | Configure `limit_req` |
| Too many simultaneous connections | No connection control | Configure `limit_conn` |
| Large uploads consume resources | Request size limit too high | Configure `client_max_body_size` |
| Sensitive content cached | Incorrect caching policy | Disable shared caching for private responses |
| Real client IP is incorrect | Incorrect trusted proxy configuration | Configure trusted proxy addresses |
| TLS security issue | Outdated protocol or certificate | Update TLS configuration and certificates |
| Authentication file exposed | Incorrect filesystem placement | Store it outside public document roots |
| Security headers missing | Incorrect `add_header` placement or inheritance | Review header configuration and test responses |

# 🗁 Practical Exercises

### 🖆 Exercise: Protect Sensitive Files

1. Create a test website.
2. Add a `.env` file and a backup file.
3. Configure Nginx restrictions.
4. Test access using `curl`.
5. Confirm that the sensitive content cannot be retrieved.

### 🖆 Exercise: Configure Access Control

1. Create an `/admin/` location.
2. Configure HTTP Basic Authentication.
3. Create an `.htpasswd` file.
4. Restrict access to a trusted IP range.
5. Test authenticated and unauthenticated requests.

### 🖆 Exercise: Implement Rate Limiting

1. Define a request limit zone.
2. Apply it to an API endpoint.
3. Configure a burst allowance.
4. Generate repeated requests.
5. Inspect HTTP 429 responses.

### 🖆 Exercise: Implement Security Headers

1. Configure HSTS for an HTTPS server.
2. Add `X-Content-Type-Options`.
3. Add `Referrer-Policy`.
4. Configure a suitable Content Security Policy.
5. Inspect response headers.
6. Test application behavior in a browser.

### 🖆 Exercise: Audit Nginx Security

1. Review Nginx configuration files.
2. Check TLS protocol settings.
3. Inspect file permissions.
4. Verify that internal services are not publicly exposed.
5. Review access and error logs.
6. Test rate limiting and access restrictions.
7. Document identified risks and corrective actions.

# 🗁 Key Takeaways

* Nginx security requires multiple defensive layers.
* Disable unnecessary server-version disclosure.
* Protect hidden files, configuration files, backups, and source-control directories.
* Use IP restrictions and authentication for administrative endpoints.
* Configure security headers according to application requirements.
* Use rate limiting to control excessive request frequency.
* Use connection limiting to control concurrent connections.
* Restrict request sizes and configure appropriate timeouts.
* Protect internal application services behind the reverse proxy.
* Trust forwarded headers only from known proxies.
* Run worker processes with least privilege.
* Protect TLS private keys and sensitive configuration files.
* Keep Nginx, OpenSSL, and operating system packages updated.
* Monitor logs for suspicious requests and abnormal traffic patterns.

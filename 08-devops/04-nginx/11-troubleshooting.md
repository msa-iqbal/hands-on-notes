# Troubleshooting Nginx

Nginx troubleshooting is the process of identifying, diagnosing, and resolving problems affecting the web server, reverse proxy, load balancer, and related infrastructure.

Common Nginx problems include:

* Service startup failures.
* Configuration syntax errors.
* HTTP 403 and 404 responses.
* HTTP 500 and 502 gateway errors.
* HTTP 503 service unavailable errors.
* SSL/TLS certificate problems.
* Reverse proxy connection failures.
* DNS resolution problems.
* Permission and filesystem errors.
* High CPU, memory, or connection usage.

Effective troubleshooting requires a systematic approach rather than changing configuration randomly.

# 🗁 Nginx Troubleshooting Workflow

### 🖆 General Troubleshooting Process

Follow a consistent process:

1. Identify the affected service or endpoint.
2. Reproduce the problem.
3. Check Nginx service status.
4. Validate the configuration.
5. Inspect access and error logs.
6. Verify network connectivity.
7. Check upstream application health.
8. Apply a controlled correction.
9. Test the configuration.
10. Verify that the problem is resolved.

```mermaid
flowchart TD
    A["Problem Detected"] --> B["Check Nginx Status"]
    B --> C{"Service Running?"}
    C -->|No| D["Inspect Service Logs"]
    C -->|Yes| E["Validate Configuration"]
    D --> F["Identify Root Cause"]
    E --> G{"Configuration Valid?"}
    G -->|No| F
    G -->|Yes| H["Inspect Access and Error Logs"]
    H --> I["Check Network and Upstream"]
    I --> J["Apply Correction"]
    J --> K["Test Configuration"]
    K --> L["Reload or Restart Nginx"]
    L --> M["Verify Resolution"]
```

# 🗁 Check Nginx Service Status

### 🖆 Check Service State

On systemd-based Linux distributions:

```bash
sudo systemctl status nginx
```

Check whether Nginx is active:

```bash
systemctl is-active nginx
```

Check whether Nginx is enabled at startup:

```bash
systemctl is-enabled nginx
```

### 🖆 Start Nginx

```bash
sudo systemctl start nginx
```

### 🖆 Stop Nginx

```bash
sudo systemctl stop nginx
```

### 🖆 Restart Nginx

```bash
sudo systemctl restart nginx
```

A restart stops and starts the service. Existing connections may be interrupted.

### 🖆 Reload Nginx

```bash
sudo systemctl reload nginx
```

A reload applies configuration changes without performing a full service restart.

Before reloading, validate the configuration:

```bash
sudo nginx -t
```

### 🖆 Inspect Service Logs

```bash
sudo journalctl -u nginx -n 100
```

Follow new service events:

```bash
sudo journalctl -u nginx -f
```

These commands are useful when Nginx fails to start or reload.

# 🗁 Configuration Errors

### 🖆 Test Configuration Syntax

One of the most important troubleshooting commands is:

```bash
sudo nginx -t
```

Successful output typically looks like:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### 🖆 Display Effective Configuration

Use:

```bash
sudo nginx -T
```

This displays the main configuration and included configuration files.

It helps identify:

* Duplicate server blocks.
* Incorrect include paths.
* Conflicting directives.
* Unexpected configuration inheritance.
* Incorrect virtual host settings.

The output may contain sensitive configuration information, so handle it appropriately.

### 🖆 Common Configuration Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| `unexpected "}"` | Extra closing brace | Check configuration structure |
| `directive is not allowed here` | Directive in an invalid context | Move it to a supported context |
| `unknown directive` | Typographical error or missing module | Check spelling and module availability |
| `duplicate listen options` | Conflicting listener configuration | Review server blocks |
| `host not found in upstream` | Invalid or unresolved upstream hostname | Verify DNS and upstream configuration |
| `cannot load certificate` | Invalid certificate path or permissions | Verify certificate files |

### 🖆 Configuration Testing Workflow

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx
```

If the test fails, do not reload the invalid configuration.

# 🗁 Nginx Port and Connectivity Problems

### 🖆 Check Listening Ports

Nginx commonly listens on:

* TCP port 80 for HTTP.
* TCP port 443 for HTTPS.

Inspect listening sockets:

```bash
sudo ss -tulpn
```

Filter for HTTP and HTTPS:

```bash
sudo ss -tulpn | grep -E ':80|:443'
```

### 🖆 Port Already in Use

A common startup error is:

```text
bind() to 0.0.0.0:80 failed (98: Address already in use)
```

This means another process is already listening on the requested address and port.

Identify the process:

```bash
sudo ss -ltnp 'sport = :80'
```

Alternatively:

```bash
sudo lsof -i :80
```

Possible causes include:

* Apache already listening on port 80.
* Another Nginx instance.
* A development server.
* A container publishing the same host port.

Resolve the port conflict or configure the services to use different ports.

### 🖆 Test Local HTTP Connectivity

```bash
curl -I http://127.0.0.1
```

Test HTTPS:

```bash
curl -I https://example.com
```

Use verbose output for additional connection information:

```bash
curl -v http://example.com
```

### 🖆 Test a Specific Server Address

```bash
curl -I \
    --resolve example.com:80:127.0.0.1 \
    http://example.com/
```

The `--resolve` option forces the hostname to resolve to the specified IP address for that request.

This is useful for testing a virtual host before changing public DNS.

# 🗁 HTTP Error Troubleshooting

### 🖆 HTTP 400 Bad Request

<badge color="warning">HTTP 400</badge>

A 400 response indicates that the request was rejected because it was invalid or malformed.

Possible causes:

* Invalid HTTP request syntax.
* Malformed headers.
* Request headers exceeding configured limits.
* Invalid request body.
* Incorrect protocol usage.

Useful configuration:

```nginx
server {
    client_header_buffer_size 1k;
    large_client_header_buffers 4 8k;
}
```

Do not increase buffer limits without identifying the actual request problem.

### 🖆 HTTP 401 Unauthorized

<badge color="warning">HTTP 401</badge>

A 401 response indicates that authentication is required or failed.

Possible causes:

* Missing authentication credentials.
* Invalid credentials.
* Incorrect authentication configuration.
* An upstream application rejecting the request.

For Basic Authentication, inspect:

```nginx
location /admin/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

Verify the password file and authentication configuration.

### 🖆 HTTP 403 Forbidden

<badge color="warning">HTTP 403</badge>

A 403 response means access to the requested resource is forbidden.

Common causes:

* Incorrect file permissions.
* Incorrect directory permissions.
* Nginx worker process cannot access files.
* Access restrictions in configuration.
* Directory listing disabled without an index file.
* Filesystem security policies.

Inspect the file:

```bash
ls -lah /var/www/example/
```

Check parent directory permissions:

```bash
namei -l /var/www/example/index.html
```

Inspect the Nginx worker user:

```bash
ps aux | grep '[n]ginx'
```

Example permission adjustment:

```bash
sudo chmod 755 /var/www/example
sudo chmod 644 /var/www/example/index.html
```

Choose ownership and permissions appropriate to the application. Avoid granting unrestricted write access.

### 🖆 HTTP 404 Not Found

<badge color="warning">HTTP 404</badge>

A 404 response means the requested resource could not be found.

Possible causes:

* Incorrect document root.
* Incorrect URI.
* Missing file.
* Incorrect `root` or `alias` configuration.
* Incorrect application routing.
* Missing SPA fallback configuration.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Inspect the requested file:

```bash
ls -lah /var/www/example/
```

Inspect access and error logs:

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

### 🖆 HTTP 405 Method Not Allowed

<badge color="warning">HTTP 405</badge>

A 405 response means the requested HTTP method is not supported for the resource.

Possible causes:

* Incorrect application route.
* Method restrictions.
* Static resource handling.
* Upstream application rejecting the method.

Check the allowed methods and application routing.

Example:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

Do not assume every 405 response originates from Nginx; the upstream application may generate it.

### 🖆 HTTP 413 Content Too Large

<badge color="warning">HTTP 413</badge>

A 413 response indicates that the request body exceeds the configured size limit.

Adjust the client request body limit when the application requires larger uploads:

```nginx
server {
    client_max_body_size 50M;
}
```

The directive can be configured at the `http`, `server`, or `location` context.

Coordinate this limit with application and upstream server limits.

### 🖆 HTTP 429 Too Many Requests

<badge color="warning">HTTP 429</badge>

A 429 response indicates that a client has exceeded a rate limit.

Example:

```nginx
http {
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    server {
        location /api/ {
            limit_req zone=api_limit burst=20 nodelay;

            proxy_pass http://127.0.0.1:3000;
        }
    }
}
```

Inspect the configured rate and burst limits before changing them.

### 🖆 HTTP 500 Internal Server Error

<badge color="danger">HTTP 500</badge>

A 500 response indicates an internal server error.

Possible sources include:

* Nginx configuration or processing problems.
* Upstream application exceptions.
* Application runtime failures.
* Incorrect permissions.
* FastCGI application failures.

Inspect the error log:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

If Nginx proxies requests to an application server, inspect the application logs as well.

### 🖆 HTTP 502 Bad Gateway

<badge color="danger">HTTP 502</badge>

A 502 response generally means Nginx received an invalid response from an upstream server or could not establish a valid upstream connection.

Common causes:

* Application server is stopped.
* Incorrect upstream address.
* Connection refused.
* Upstream returned an invalid response.
* Upstream connection was interrupted.

Example upstream configuration:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Check the application process:

```bash
sudo ss -ltnp | grep ':3000'
```

Test the upstream directly:

```bash
curl -v http://127.0.0.1:3000/
```

Inspect Nginx error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Common error messages include:

```text
connect() failed (111: Connection refused) while connecting to upstream
```

This often indicates that no process is accepting connections at the configured upstream address.

### 🖆 HTTP 503 Service Unavailable

<badge color="danger">HTTP 503</badge>

A 503 response means the service is temporarily unavailable.

Possible causes:

* Application is overloaded.
* All upstream servers are unavailable.
* Maintenance mode is enabled.
* Application capacity has been exhausted.
* An upstream service is temporarily unavailable.

Inspect upstream health and application resource usage.

### 🖆 HTTP 504 Gateway Timeout

<badge color="danger">HTTP 504</badge>

A 504 response indicates that an upstream operation did not complete within the configured timeout.

Example:

```nginx
location /api/ {
    proxy_connect_timeout 5s;
    proxy_send_timeout 30s;
    proxy_read_timeout 60s;

    proxy_pass http://127.0.0.1:3000;
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `proxy_connect_timeout` | Maximum time to establish an upstream connection |
| `proxy_send_timeout` | Timeout between successive writes to the upstream |
| `proxy_read_timeout` | Timeout between successive reads from the upstream |

Increasing timeouts does not fix slow application processing. Investigate the underlying application and database performance.

# 🗁 Reverse Proxy Troubleshooting

### 🖆 Verify Upstream Application

Check whether the application is listening:

```bash
sudo ss -tulpn | grep ':3000'
```

Test the application directly:

```bash
curl -v http://127.0.0.1:3000/
```

If the direct request fails, investigate the application before changing Nginx.

### 🖆 Verify Proxy Headers

A reverse proxy commonly forwards request metadata:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Incorrect forwarding headers can cause:

* Incorrect application redirects.
* Wrong client IP detection.
* Incorrect URL generation.
* HTTP and HTTPS detection problems.

Trust forwarded headers only from known proxy infrastructure.

### 🖆 Trailing Slash in `proxy_pass`

The URI component of `proxy_pass` affects how Nginx constructs the upstream request URI.

Consider:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

A request for `/api/users` is generally forwarded with `/api/users`.

Compare:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000/;
}
```

Here, the matching `/api/` location prefix is replaced by `/`, so `/api/users` is forwarded as `/users`.

This distinction is important when an application expects a specific URL structure.

### 🖆 Verify Upstream DNS

If the upstream is identified by hostname:

```nginx
upstream backend {
    server app.internal:3000;
}
```

Check DNS resolution:

```bash
getent hosts app.internal
```

Verify that the hostname is resolvable from the Nginx server.

Dynamic DNS resolution for upstream servers has additional configuration requirements; do not assume that every upstream hostname is continuously re-resolved automatically.

# 🗁 SSL/TLS Troubleshooting

### 🖆 Certificate File Problems

A common certificate-related error is:

```text
cannot load certificate
```

Check certificate files:

```bash
sudo ls -lah /etc/letsencrypt/live/example.com/
```

Inspect certificate information:

```bash
sudo openssl x509 \
    -in /etc/letsencrypt/live/example.com/fullchain.pem \
    -noout -subject -issuer -dates
```

Verify the certificate and private key are readable by Nginx during startup.

### 🖆 Certificate Expiration

Check certificate expiration:

```bash
sudo openssl x509 \
    -in /etc/letsencrypt/live/example.com/fullchain.pem \
    -noout -enddate
```

Check the certificate using its hostname:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com
```

### 🖆 TLS Handshake Failures

Inspect the TLS connection:

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com \
    -showcerts
```

Common causes include:

* Expired certificates.
* Incorrect certificate chain.
* Hostname mismatch.
* Unsupported TLS versions.
* Cipher-suite incompatibility.
* Incorrect SNI configuration.
* Incorrect system time.

### 🖆 Verify HTTPS with Curl

```bash
curl -Iv https://example.com
```

To inspect the connection without certificate verification:

```bash
curl -kIv https://example.com
```

The `-k` option disables certificate verification. It is useful only for isolating a TLS connectivity issue, not as a production fix.

# 🗁 DNS Troubleshooting

### 🖆 Check DNS Resolution

Use:

```bash
dig example.com
```

Alternatively:

```bash
nslookup example.com
```

Inspect the resolved address:

```bash
getent hosts example.com
```

### 🖆 Check DNS Records

Inspect the A record:

```bash
dig example.com A
```

Inspect the AAAA record:

```bash
dig example.com AAAA
```

Inspect the CNAME record:

```bash
dig www.example.com CNAME
```

### 🖆 Compare DNS and Server IP

Check the server's public IP through your network provider or infrastructure management interface.

Compare it with the DNS response.

Incorrect DNS records can send users to the wrong server even when Nginx itself is functioning correctly.

# 🗁 Permission and Filesystem Troubleshooting

### 🖆 Check Nginx Worker User

Inspect the configuration:

```bash
grep -n '^\s*user' /etc/nginx/nginx.conf
```

Inspect running processes:

```bash
ps aux | grep '[n]ginx'
```

### 🖆 Check Directory Permissions

Use:

```bash
namei -l /var/www/example/index.html
```

Every parent directory must allow the Nginx worker to traverse it.

### 🖆 Check Disk Space

```bash
df -h
```

Check inode availability:

```bash
df -i
```

A filesystem can have free disk capacity but still fail to create files when all inodes are exhausted.

### 🖆 Check File Descriptors

Inspect the Nginx process limits:

```bash
cat /proc/$(cat /run/nginx.pid)/limits
```

Inspect open file descriptors:

```bash
sudo ls /proc/$(cat /run/nginx.pid)/fd | wc -l
```

File descriptor exhaustion can affect connections and file operations.

# 🗁 Performance Troubleshooting

### 🖆 Check CPU and Memory

Inspect system resource usage:

```bash
top
```

Alternatively:

```bash
htop
```

Inspect Nginx processes:

```bash
ps -C nginx -o pid,ppid,%cpu,%mem,cmd
```

### 🖆 Check Network Connections

```bash
sudo ss -s
```

Inspect Nginx-related connections:

```bash
sudo ss -tanp | grep nginx
```

### 🖆 Check Request Processing Time

Configure a performance-oriented access log:

```nginx
log_format performance
    '$remote_addr "$request" '
    'status=$status '
    'request_time=$request_time '
    'upstream_time=$upstream_response_time';

access_log /var/log/nginx/performance.log performance;
```

Compare:

* Total request processing time.
* Upstream response time.
* HTTP status codes.
* Request frequency.

This helps distinguish Nginx-level problems from backend performance issues.

### 🖆 Check Worker Configuration

Inspect the active configuration:

```bash
sudo nginx -T | grep -E 'worker_processes|worker_connections'
```

Typical configuration:

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}
```

The effective connection capacity also depends on operating-system limits, available file descriptors, connection patterns, and whether connections are proxied upstream.

Do not increase worker settings without measuring resource usage and workload requirements.

# 🗁 Common Diagnostic Commands

### 🖆 Service and Configuration Commands

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Check service status |
| `systemctl restart nginx` | Restart service |
| `systemctl reload nginx` | Reload configuration |
| `nginx -t` | Test configuration |
| `nginx -T` | Display effective configuration |
| `nginx -V` | Display build information |

### 🖆 Log Commands

| Command | Purpose |
|---|---|
| `tail -f /var/log/nginx/access.log` | Follow access logs |
| `tail -f /var/log/nginx/error.log` | Follow error logs |
| `grep ' 502 ' access.log` | Find gateway errors |
| `journalctl -u nginx -f` | Follow service journal |
| `logrotate -d /etc/logrotate.d/nginx` | Test logrotate configuration |

### 🖆 Network Commands

| Command | Purpose |
|---|---|
| `ss -tulpn` | Inspect listening sockets |
| `curl -I URL` | Inspect HTTP response headers |
| `curl -v URL` | Inspect HTTP connection details |
| `dig example.com` | Inspect DNS resolution |
| `openssl s_client` | Inspect TLS connections |
| `nc -vz HOST PORT` | Test TCP connectivity |

# 🗁 Troubleshooting Scenarios

### 🖆 Scenario: Nginx Cannot Start

**Symptom:**

```text
Job for nginx.service failed
```

**Investigation:**

```bash
sudo nginx -t
sudo systemctl status nginx
sudo journalctl -u nginx -n 100
sudo ss -tulpn | grep -E ':80|:443'
```

**Possible causes:**

* Invalid configuration.
* Port already in use.
* Missing certificate.
* Incorrect file permissions.
* Missing configuration files.

**Resolution:**

Identify the root cause, correct it, validate the configuration, and start Nginx.

### 🖆 Scenario: Website Returns HTTP 502

**Symptom:**

The website responds with `502 Bad Gateway`.

**Investigation:**

```bash
sudo tail -n 100 /var/log/nginx/error.log
sudo ss -ltnp | grep ':3000'
curl -v http://127.0.0.1:3000/
```

**Possible causes:**

* Application server is stopped.
* Incorrect upstream port.
* Application is listening on another interface.
* Network connection is refused.

**Resolution:**

Restore upstream availability and verify the reverse proxy configuration.

### 🖆 Scenario: Website Returns HTTP 403

**Symptom:**

The website responds with `403 Forbidden`.

**Investigation:**

```bash
sudo tail -n 100 /var/log/nginx/error.log
namei -l /var/www/example/index.html
ps aux | grep '[n]ginx'
```

**Possible causes:**

* Incorrect permissions.
* Missing index file.
* Access restrictions.
* Incorrect document root.

**Resolution:**

Correct the document root, permissions, and access configuration.

### 🖆 Scenario: HTTPS Certificate Error

**Symptom:**

A browser reports that the connection is not secure.

**Investigation:**

```bash
openssl s_client \
    -connect example.com:443 \
    -servername example.com

sudo openssl x509 \
    -in /etc/letsencrypt/live/example.com/fullchain.pem \
    -noout -dates
```

**Possible causes:**

* Expired certificate.
* Incorrect hostname.
* Incomplete certificate chain.
* Incorrect certificate configuration.

**Resolution:**

Install the correct certificate and verify the certificate chain and hostname.

### 🖆 Scenario: Website Is Slow

**Symptom:**

Requests take several seconds to complete.

**Investigation:**

```bash
top
sudo ss -s
sudo tail -n 100 /var/log/nginx/performance.log
```

Compare request time and upstream response time.

**Possible causes:**

* Slow application processing.
* Database latency.
* Network congestion.
* Resource exhaustion.
* Inefficient caching.
* Large response payloads.

**Resolution:**

Identify the slowest component and optimize that component rather than increasing every Nginx timeout.

# 🗁 Troubleshooting Best Practices

### 🖆 Preserve Diagnostic Evidence

Before changing configuration:

* Capture the original error message.
* Record the time of the incident.
* Preserve relevant log entries.
* Record the current configuration.
* Identify the affected hostname and endpoint.

### 🖆 Make Controlled Changes

Avoid changing multiple unrelated settings simultaneously.

Use this sequence:

1. Identify the suspected cause.
2. Change one relevant setting.
3. Run `nginx -t`.
4. Reload Nginx when the test succeeds.
5. Reproduce the original request.
6. Verify the result.
7. Document the correction.

### 🖆 Maintain Configuration Backups

Before modifying important configuration files:

```bash
sudo cp /etc/nginx/nginx.conf \
    /etc/nginx/nginx.conf.backup
```

For virtual-host configurations:

```bash
sudo cp /etc/nginx/sites-available/example \
    /etc/nginx/sites-available/example.backup
```

### 🖆 Use Monitoring and Alerts

Monitor:

* Nginx service availability.
* HTTP 4xx and 5xx response rates.
* Request latency.
* Upstream availability.
* CPU and memory utilization.
* Disk space.
* TLS certificate expiration.
* Connection counts.

Monitoring helps identify problems before they become major incidents.

### 🖆 Document Root Causes

For recurring incidents, maintain a troubleshooting record containing:

* Incident description.
* Detection time.
* Affected services.
* Root cause.
* Diagnostic commands.
* Corrective action.
* Verification results.
* Preventive measures.

This improves operational consistency and reduces repeated investigation.

# 🗁 Practical Exercises

### 🖆 Exercise: Diagnose a Configuration Error

1. Introduce a controlled syntax error in a test configuration.
2. Run `sudo nginx -t`.
3. Identify the reported file and line.
4. Correct the syntax.
5. Validate the configuration again.
6. Reload Nginx.

### 🖆 Exercise: Troubleshoot HTTP 403

1. Configure a test document root.
2. Restrict directory permissions.
3. Request a file through Nginx.
4. Inspect the error log.
5. Use `namei -l` to inspect directory permissions.
6. Correct the permissions.
7. Verify that the resource is accessible.

### 🖆 Exercise: Troubleshoot HTTP 502

1. Configure Nginx as a reverse proxy.
2. Stop the upstream application.
3. Send a request through Nginx.
4. Inspect the response and error log.
5. Restart the upstream application.
6. Verify that the request succeeds.

### 🖆 Exercise: Troubleshoot HTTP 504

1. Create a test upstream that responds slowly.
2. Configure a short `proxy_read_timeout`.
3. Generate a request.
4. Inspect the Nginx error log.
5. Compare the upstream processing time.
6. Investigate why the application is slow.

### 🖆 Exercise: Diagnose Port Conflicts

1. Start a service on port 8080.
2. Configure Nginx to listen on the same port.
3. Test and start the service.
4. Inspect the error output.
5. Identify the process using `ss`.
6. Resolve the conflict.
7. Verify that Nginx starts successfully.

# 🗁 Key Takeaways

* Troubleshooting should follow a systematic diagnostic workflow.
* `systemctl` helps manage and inspect the Nginx service.
* `nginx -t` validates configuration syntax.
* `nginx -T` displays the effective configuration.
* Access and error logs provide essential diagnostic evidence.
* Port conflicts can prevent Nginx from starting.
* HTTP status codes help narrow down the source of failures.
* HTTP 502 and 504 commonly involve upstream communication.
* SSL/TLS problems require certificate and handshake inspection.
* DNS, permissions, disk space, and file descriptors affect availability.
* Performance troubleshooting requires measuring request and upstream latency.
* Controlled configuration changes make incidents easier to diagnose and resolve.

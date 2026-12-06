# Nginx Troubleshooting

Nginx troubleshooting is the process of identifying and resolving problems affecting Nginx configuration, service availability, request handling, reverse proxying, TLS, performance, and application connectivity.

Nginx commonly operates as a web server, reverse proxy, load balancer, or API gateway. A failure can originate in Nginx itself, its configuration, the operating system, the network, or an upstream application.

Effective troubleshooting follows a structured process:

1. Identify the observable symptom.
2. Collect relevant logs and service information.
3. Validate the configuration.
4. Isolate the failing component.
5. Apply the smallest appropriate correction.
6. Verify recovery and monitor for recurrence.

# 🗁 Common Nginx Problems

| Problem | Typical symptom | Possible cause |
|---|---|---|
| Service unavailable | Connection refused | Nginx is stopped or not listening |
| HTTP 400 | Bad Request | Invalid request or host configuration |
| HTTP 403 | Forbidden | File permissions or access restrictions |
| HTTP 404 | Not Found | Incorrect document root or location |
| HTTP 413 | Content Too Large | Request body exceeds configured limit |
| HTTP 500 | Internal Server Error | Application or internal processing failure |
| HTTP 502 | Bad Gateway | Upstream unavailable or connection rejected |
| HTTP 503 | Service Unavailable | Application overloaded or unavailable |
| HTTP 504 | Gateway Timeout | Upstream response timeout |
| TLS errors | Browser certificate warning | Certificate, hostname, or chain problem |
| Slow responses | High latency | Upstream delays, resource pressure, or inefficient configuration |

# 🗁 Initial Diagnostic Commands

Start by checking the Nginx service:

```bash
sudo systemctl status nginx
```

Check whether Nginx is running:

```bash
pgrep -a nginx
```

Check listening ports:

```bash
sudo ss -tulpn | grep nginx
```

Inspect the configuration:

```bash
sudo nginx -t
```

Display the complete effective configuration, including included files:

```bash
sudo nginx -T
```

Check the installed version and build options:

```bash
nginx -V
```

Inspect recent service logs:

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

Follow service logs continuously:

```bash
sudo journalctl -u nginx -f
```

# 🗁 Understanding Nginx Logs

Nginx primarily uses two log types.

**Access log**

Records incoming HTTP requests and their responses.

Typical location:

```text
/var/log/nginx/access.log
```

Example:

```bash
sudo tail -f /var/log/nginx/access.log
```

Useful information includes:

* Client IP address.
* Request timestamp.
* HTTP method and requested URI.
* HTTP response status.
* Response size.
* Referrer.
* User agent.
* Request processing time, if configured.

**Error log**

Records errors encountered while processing requests and managing Nginx.

Typical location:

```text
/var/log/nginx/error.log
```

Inspect recent errors:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Follow errors in real time:

```bash
sudo tail -f /var/log/nginx/error.log
```

Increase error log verbosity temporarily when deeper diagnostics are required:

```nginx
error_log /var/log/nginx/error.log info;
```

Available severity levels include:

* `debug`
* `info`
* `notice`
* `warn`
* `error`
* `crit`
* `alert`
* `emerg`

The default severity is `error`. Debug logging can produce substantial output and may require an Nginx build with debug support.

# 🗁 Troubleshooting Service Startup Failures

If Nginx cannot start, investigate configuration errors, port conflicts, permissions, and missing files.

Check configuration syntax:

```bash
sudo nginx -t
```

Inspect systemd logs:

```bash
sudo journalctl -u nginx -xe
```

Check whether another process occupies ports 80 or 443:

```bash
sudo ss -tulpn | grep -E ':80|:443'
```

Inspect Nginx processes:

```bash
ps aux | grep '[n]ginx'
```

Common startup errors include:

**Address already in use**

Example:

```text
bind() to 0.0.0.0:80 failed (98: Address already in use)
```

Find the process using the port:

```bash
sudo lsof -i :80
```

Resolve the port conflict by correcting the competing service or adjusting the intended listening configuration.

**Configuration syntax error**

Example:

```text
nginx: [emerg] unexpected "}" in /etc/nginx/nginx.conf:25
```

Inspect the reported file and line:

```bash
sudo nano /etc/nginx/nginx.conf
```

Correct the syntax and validate again:

```bash
sudo nginx -t
```

**Missing certificate or configuration file**

Example:

```text
cannot load certificate "/etc/nginx/ssl/server.crt"
```

Verify that the referenced file exists and that Nginx has permission to read it.

# 🗁 Troubleshooting HTTP 403 Forbidden

A 403 response indicates that access to the requested resource is forbidden.

Common causes:

* Incorrect filesystem permissions.
* Incorrect directory ownership.
* Missing index file.
* Directory listing disabled.
* Explicit `deny` directives.
* Mandatory access control restrictions such as SELinux or AppArmor.

Inspect the document root:

```bash
sudo ls -ld /var/www
sudo ls -ld /var/www/html
sudo ls -la /var/www/html
```

Check the permissions of every parent directory:

```bash
namei -l /var/www/html/index.html
```

Nginx needs appropriate read permissions on files and execute permissions on directories.

Example permissions:

```bash
sudo find /var/www/html -type d -exec chmod 755 {} \;
sudo find /var/www/html -type f -exec chmod 644 {} \;
```

Check the configured document root:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/html;
    index index.html index.htm;
}
```

Inspect access restrictions:

```nginx
location /private/ {
    deny all;
}
```

On SELinux-enabled systems, inspect security contexts:

```bash
getenforce
sudo ls -Z /var/www/html
```

Do not blindly change ownership or disable security controls. Identify the actual permission or policy issue first.

# 🗁 Troubleshooting HTTP 404 Not Found

A 404 response means the requested resource could not be found or the configured application returned a not-found response.

Check:

* The requested URL.
* The configured `root` or `alias`.
* The existence of the requested file.
* Location matching rules.
* Trailing slash behavior.
* Reverse proxy routing.
* Application route configuration.

Example document root:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/myapp/public;
    index index.html;
}
```

Check the target file:

```bash
sudo ls -l /var/www/myapp/public/index.html
```

For a single-page application, configure fallback routing:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Understand the distinction between `root` and `alias`.

With `root`, Nginx appends the request URI to the configured root path.

```nginx
location /images/ {
    root /var/www;
}
```

A request for `/images/logo.png` maps to:

```text
/var/www/images/logo.png
```

With `alias`, Nginx replaces the matching location prefix with the configured directory.

```nginx
location /images/ {
    alias /var/www/assets/;
}
```

The same request maps to:

```text
/var/www/assets/logo.png
```

Incorrect combinations of `root`, `alias`, and location paths are frequent sources of unexpected 404 responses.

# 🗁 Troubleshooting HTTP 413 Content Too Large

A 413 response occurs when the request body exceeds the configured maximum size.

For example, a file upload may exceed Nginx's default request body limit.

Configure an appropriate limit:

```nginx
server {
    client_max_body_size 50M;
}
```

It can also be configured at the `http` or `location` level:

```nginx
location /upload/ {
    client_max_body_size 100M;
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The upstream application may have its own request-size limit. Ensure the Nginx and application limits are compatible.

# 🗁 Troubleshooting HTTP 502 Bad Gateway

A 502 response generally means Nginx could not obtain a valid response from its upstream server.

Common causes:

* The application process is stopped.
* The upstream port is incorrect.
* The application listens only on a different interface.
* A Unix socket is unavailable.
* Firewall rules block the connection.
* The upstream closes the connection unexpectedly.
* Nginx and the upstream use incompatible protocols.

Example reverse proxy:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Check the upstream application:

```bash
sudo systemctl status myapp
```

Check the upstream listening port:

```bash
sudo ss -tulpn | grep ':3000'
```

Test connectivity directly:

```bash
curl -v http://127.0.0.1:3000/
```

Inspect Nginx errors:

```bash
sudo tail -f /var/log/nginx/error.log
```

Typical error:

```text
connect() failed (111: Connection refused) while connecting to upstream
```

This usually indicates that no process is accepting connections at the configured upstream address and port.

# 🗁 Troubleshooting HTTP 504 Gateway Timeout

A 504 response indicates that Nginx did not receive a timely response from an upstream server.

Possible causes:

* Slow database queries.
* Long-running application requests.
* Upstream overload.
* Network delays.
* Insufficient application worker capacity.
* Incorrect timeout configuration.

Example timeout configuration:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
}
```

These directives control different phases:

* `proxy_connect_timeout`: Maximum time allowed to establish an upstream connection.
* `proxy_send_timeout`: Timeout between successive writes while sending a request to the upstream.
* `proxy_read_timeout`: Timeout between successive reads from the upstream.

Increasing a timeout may reduce premature failures, but it does not fix an inherently slow application.

Investigate upstream performance, database queries, resource consumption, and application logs before increasing timeout values indiscriminately.

# 🗁 Troubleshooting TLS and SSL

TLS problems commonly involve certificate validity, hostname mismatches, incomplete certificate chains, private key permissions, and incorrect protocol configuration.

Inspect the configured certificate paths:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
}
```

Test the TLS connection:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Inspect certificate details:

```bash
openssl x509 -in /etc/letsencrypt/live/example.com/fullchain.pem -noout -subject -issuer -dates
```

Verify that the certificate is not expired and that its subject alternative names include the requested hostname.

Check the certificate and key files:

```bash
sudo ls -l /etc/letsencrypt/live/example.com/
```

Check certificate and private key correspondence:

```bash
openssl x509 -in certificate.crt -pubkey -noout | openssl sha256
openssl pkey -in private.key -pubout | openssl sha256
```

The resulting hashes should match.

For Let's Encrypt installations, inspect certificate renewal status:

```bash
sudo certbot certificates
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

# 🗁 Troubleshooting DNS and Hostname Issues

When Nginx serves an unexpected website or the domain does not resolve, investigate DNS records and virtual host selection.

Check DNS resolution:

```bash
dig example.com
```

Inspect the returned address:

```bash
dig +short example.com
```

Test Nginx directly using a Host header:

```bash
curl -v -H "Host: example.com" http://127.0.0.1/
```

Inspect configured server blocks:

```bash
sudo nginx -T
```

Example virtual host:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html;
}
```

Important considerations:

* DNS must point to the intended server.
* The `server_name` directive must match the requested hostname.
* The correct server block must listen on the requested address and port.
* The default server may handle unmatched hostnames.

# 🗁 Troubleshooting Reverse Proxy Headers

Applications behind Nginx may receive incorrect client information or generate incorrect absolute URLs if proxy headers are missing.

A common configuration is:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

These headers communicate:

* Original hostname.
* Client IP address.
* Proxy chain information.
* Original request scheme.

Applications must be configured to trust forwarded headers only from known and trusted proxy infrastructure. Otherwise, clients may spoof information such as their original IP address or scheme.

# 🗁 Troubleshooting WebSocket Connections

WebSocket connections require HTTP protocol upgrades. A normal reverse proxy configuration may not forward the necessary upgrade headers automatically.

Example:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name example.com;

    location /ws/ {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;

        proxy_read_timeout 3600s;
    }
}
```

Test the WebSocket endpoint using an appropriate WebSocket client and inspect the Nginx error log for upstream connection failures.

# 🗁 Troubleshooting Performance Problems

Performance problems may result from resource exhaustion, inefficient upstream applications, excessive traffic, slow storage, or unsuitable configuration.

Inspect system resources:

```bash
top
free -h
df -h
```

Check Nginx process information:

```bash
ps -eo pid,ppid,%cpu,%mem,cmd | grep '[n]ginx'
```

Inspect active connections:

```bash
sudo ss -tanp | grep nginx
```

Check connection and request patterns:

```bash
sudo tail -n 100 /var/log/nginx/access.log
```

Useful performance indicators include:

* CPU utilization.
* Memory usage.
* Active connections.
* Request rate.
* Response status distribution.
* Request processing time.
* Upstream response time.
* Network throughput.
* Disk I/O.

For more useful timing information, configure an access log format:

```nginx
log_format performance
    '$remote_addr - $host [$time_local] '
    '"$request" $status $body_bytes_sent '
    'request_time=$request_time '
    'upstream_time=$upstream_response_time';

access_log /var/log/nginx/access.log performance;
```

`$request_time` measures the total time spent processing the request, while `$upstream_response_time` records upstream response timing.

These metrics help distinguish delays introduced by Nginx from delays introduced by upstream services.

# 🗁 Troubleshooting Configuration Reload Failures

Nginx can reload configuration without terminating existing worker processes.

However, an invalid configuration prevents a successful reload.

Always validate first:

```bash
sudo nginx -t
```

Reload only after successful validation:

```bash
sudo systemctl reload nginx
```

Check the service status:

```bash
sudo systemctl status nginx
```

Inspect recent logs:

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

For a configuration change that cannot be applied through a reload, investigate the specific directive and module requirements before restarting the service.

# 🗁 Systematic Troubleshooting Workflow

A repeatable workflow helps reduce recovery time and prevents unnecessary configuration changes.

```mermaid
flowchart TD
    A["Nginx issue reported"] --> B["Identify affected domain and endpoint"]
    B --> C["Check service status"]
    C --> D{"Nginx running?"}
    D -->|No| E["Inspect startup and system logs"]
    E --> F["Fix service or configuration issue"]
    D -->|Yes| G["Validate configuration"]
    G --> H{"Configuration valid?"}
    H -->|No| F
    H -->|Yes| I["Inspect access and error logs"]
    I --> J["Test DNS, ports, and TLS"]
    J --> K["Test upstream connectivity"]
    K --> L{"Upstream healthy?"}
    L -->|No| M["Investigate application or network"]
    L -->|Yes| N["Inspect routing, permissions, and limits"]
    M --> O["Apply targeted correction"]
    N --> O
    F --> O
    O --> P["Validate configuration and reload"]
    P --> Q["Retest affected endpoint"]
    Q --> R{"Issue resolved?"}
    R -->|No| I
    R -->|Yes| S["Monitor and document resolution"]
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: Nginx returns 502 after application deployment**

Investigation:

```bash
sudo systemctl status nginx
sudo systemctl status myapp
sudo ss -tulpn | grep ':3000'
curl -v http://127.0.0.1:3000/
sudo tail -n 50 /var/log/nginx/error.log
```

Potential resolution:

* Start the application service.
* Correct the upstream port.
* Verify the application bind address.
* Correct firewall or socket permissions.

**Scenario 2: Domain works over HTTP but fails over HTTPS**

Investigation:

```bash
sudo ss -tulpn | grep ':443'
sudo nginx -t
openssl s_client -connect example.com:443 -servername example.com
sudo tail -n 50 /var/log/nginx/error.log
```

Potential resolution:

* Ensure port 443 is reachable.
* Correct certificate paths.
* Install the complete certificate chain.
* Verify hostname coverage.
* Correct TLS server block configuration.

**Scenario 3: Static files return 403**

Investigation:

```bash
sudo namei -l /var/www/example/index.html
sudo ls -la /var/www/example/
sudo nginx -T
```

Potential resolution:

* Correct directory traversal permissions.
* Correct file read permissions.
* Verify the document root.
* Check SELinux or AppArmor policies.

**Scenario 4: API requests return 504**

Investigation:

```bash
sudo tail -f /var/log/nginx/error.log
curl -v http://127.0.0.1:3000/api/
```

Potential resolution:

* Investigate slow application operations.
* Inspect database query performance.
* Check application worker capacity.
* Adjust proxy timeouts only when justified.

# 🗁 Nginx Troubleshooting Checklist

* [ ] Confirm the affected domain, endpoint, and HTTP status.
* [ ] Check Nginx service status.
* [ ] Check whether ports 80 and 443 are listening.
* [ ] Validate configuration with `nginx -t`.
* [ ] Inspect the effective configuration with `nginx -T`.
* [ ] Review access and error logs.
* [ ] Verify DNS resolution.
* [ ] Verify virtual host and location matching.
* [ ] Check document root and filesystem permissions.
* [ ] Test upstream application connectivity.
* [ ] Verify TLS certificates and private keys.
* [ ] Check CPU, memory, network, and disk resources.
* [ ] Apply the smallest appropriate correction.
* [ ] Validate and reload Nginx.
* [ ] Retest the affected endpoint.
* [ ] Monitor logs and document the root cause.

# 🗁 Best Practices

* Validate every configuration change before reloading.
* Keep configuration files under version control.
* Maintain separate access and error logs.
* Use meaningful log formats that include request and upstream timing.
* Monitor service availability and response status codes.
* Test upstream services independently of Nginx.
* Avoid increasing timeout values without investigating application latency.
* Keep TLS certificates renewed and monitor expiration.
* Apply least-privilege filesystem permissions.
* Use staged changes and retain a known-good configuration.
* Document recurring incidents and their root causes.
* Avoid exposing internal error details to public clients.

# 🗁 Summary

Nginx troubleshooting requires understanding the complete request path, from DNS resolution and client connections through Nginx configuration, filesystem access, TLS termination, and upstream application processing.

The most useful diagnostic tools include:

* `systemctl` for service management.
* `nginx -t` and `nginx -T` for configuration inspection.
* `journalctl` for system service logs.
* Access and error logs for request-level diagnostics.
* `curl` for HTTP and upstream testing.
* `ss` and `lsof` for network port inspection.
* `openssl` for TLS diagnostics.
* `top`, `free`, and `df` for system resource analysis.

A disciplined diagnostic process helps identify the actual failure point rather than treating every HTTP error as an Nginx configuration problem.

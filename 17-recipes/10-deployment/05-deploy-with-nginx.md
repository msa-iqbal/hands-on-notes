# Deploy an Application with Nginx

Nginx is a high-performance web server commonly used as a reverse proxy in front of application servers. It can receive public HTTP/HTTPS requests, serve static assets, forward dynamic requests to backend applications, terminate TLS connections, and distribute traffic across multiple application instances.

This guide explains how to deploy a production application behind Nginx on an Ubuntu Linux server.

The example architecture uses:

* Ubuntu Server.
* Nginx as the public-facing web server and reverse proxy.
* A Node.js application running locally on port `3000`.
* HTTPS with a TLS certificate.
* `systemd` to manage the application process.
* A domain name pointing to the server.

The same Nginx configuration principles apply to Python, PHP, Java, Go, and other application servers.

### 🖆 Deployment Architecture

```mermaid
flowchart TD
    A["Client / Browser"] -->|"HTTPS :443"| B["Nginx"]
    B -->|"Static files"| C["/var/www/myapp"]
    B -->|"Proxy HTTP"| D["127.0.0.1:3000"]
    D --> E["Node.js Application"]
    E --> F[("Database")]
    G["systemd"] -->|"Manages process"| E
    H["Certbot"] -->|"TLS certificate"| B
```

### 🖆 Request Flow

1. A user opens `https://example.com`.
2. DNS resolves the domain to the server's public IP address.
3. Nginx accepts the HTTPS connection on port `443`.
4. Nginx terminates TLS and processes the HTTP request.
5. Static requests can be served directly from the filesystem.
6. Dynamic requests are forwarded to the application on `127.0.0.1:3000`.
7. The application processes the request and returns a response.
8. Nginx sends the response back to the client.

# 🗁 Prerequisites

Before starting, ensure you have:

* An Ubuntu 22.04 or newer server.
* SSH access with a user who can execute commands through `sudo`.
* A domain name or subdomain.
* A public IP address assigned to the server.
* A deployed application that can run locally.
* A firewall allowing SSH, HTTP, and HTTPS traffic.

Update the package index and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y curl wget git unzip ca-certificates
```

Verify the operating system:

```bash
cat /etc/os-release
```

# 🗁 Configure DNS

Your domain must resolve to the server's public IP address before public HTTPS access can work.

Create an `A` record with your DNS provider:

| Type | Name | Value |
|---|---|---|
| A | `@` | `YOUR_SERVER_PUBLIC_IP` |
| A | `www` | `YOUR_SERVER_PUBLIC_IP` |

For IPv6, create an `AAAA` record only when the server has a working public IPv6 address and Nginx is configured to accept IPv6 traffic.

Check DNS resolution:

```bash
dig +short example.com
dig +short www.example.com
```

If `dig` is unavailable:

```bash
sudo apt install -y dnsutils
```

Both domain names should resolve to the intended server address.

# 🗁 Install Nginx

Install Nginx from the Ubuntu package repository:

```bash
sudo apt update
sudo apt install -y nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it at boot:

```bash
sudo systemctl enable nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Verify the installed version:

```bash
nginx -v
```

Check whether Nginx is listening:

```bash
sudo ss -tulpn | grep nginx
```

Open the server's public IP address in a browser:

```text
http://YOUR_SERVER_PUBLIC_IP
```

The default Nginx welcome page should appear.

# 🗁 Configure the Firewall

If UFW is enabled, allow Nginx traffic.

List available application profiles:

```bash
sudo ufw app list
```

Allow SSH before enabling the firewall remotely:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP and HTTPS:

```bash
sudo ufw allow 'Nginx Full'
```

Enable UFW if it is not already enabled:

```bash
sudo ufw enable
```

Check firewall rules:

```bash
sudo ufw status verbose
```

The `Nginx Full` profile permits:

* TCP port `80` for HTTP.
* TCP port `443` for HTTPS.

Do not expose the application's internal port `3000` publicly. The application should listen on localhost, and Nginx should be its public entry point.

If the server is hosted by a cloud provider, configure the provider's network firewall or security group to permit the same required traffic.

# 🗁 Prepare the Application

Create a dedicated directory for the application:

```bash
sudo mkdir -p /var/www/myapp
```

Assign ownership to the deployment user. Replace `deploy` with the actual Linux username:

```bash
sudo chown -R deploy:deploy /var/www/myapp
```

Set directory permissions:

```bash
sudo chmod 755 /var/www/myapp
```

For this example, assume the application has the following structure:

```text
myapp/
├── package.json
├── package-lock.json
├── server.js
├── .env
└── public/
    ├── index.html
    ├── css/
    └── js/
```

A simple Node.js HTTP server can look like this:

```javascript
const http = require("node:http");

const PORT = Number(process.env.PORT || 3000);
const HOST = process.env.HOST || "127.0.0.1";

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
    return;
  }

  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Application is running behind Nginx");
});

server.listen(PORT, HOST, () => {
  console.log(`Server listening on http://${HOST}:${PORT}`);
});
```

The important configuration is:

```javascript
const HOST = process.env.HOST || "127.0.0.1";
```

Binding the application to localhost prevents direct external access to its application port.

Install the application's dependencies:

```bash
cd /var/www/myapp
npm ci --omit=dev
```

Start it temporarily to verify that it works:

```bash
HOST=127.0.0.1 PORT=3000 node server.js
```

From another SSH session, test the health endpoint:

```bash
curl -i http://127.0.0.1:3000/health
```

Stop the temporary process with `Ctrl+C` after verification.

# 🗁 Run the Application with systemd

Nginx forwards requests to the application, but it does not manage the application's lifecycle. Use `systemd` to start the application at boot and restart it when necessary.

Create a dedicated application service user:

```bash
sudo useradd \
  --system \
  --create-home \
  --home-dir /var/lib/myapp \
  --shell /usr/sbin/nologin \
  myapp
```

Assign application ownership:

```bash
sudo chown -R myapp:myapp /var/www/myapp
```

Create an environment file:

```bash
sudo nano /etc/myapp.env
```

Example:

```ini
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
```

Set restrictive permissions:

```bash
sudo chown root:myapp /etc/myapp.env
sudo chmod 640 /etc/myapp.env
```

Create the systemd service:

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add:

```ini
[Unit]
Description=My Node.js Application
After=network.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/var/www/myapp
EnvironmentFile=/etc/myapp.env
ExecStart=/usr/bin/node /var/www/myapp/server.js
Restart=on-failure
RestartSec=5
KillSignal=SIGTERM
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

Ensure the Node.js executable path is correct:

```bash
which node
```

If it is not `/usr/bin/node`, update `ExecStart` to the actual executable path. Applications installed through a version manager may require special handling because the service environment does not automatically load interactive shell configuration.

Reload the systemd configuration:

```bash
sudo systemctl daemon-reload
```

Enable and start the application:

```bash
sudo systemctl enable --now myapp
```

Check the service:

```bash
sudo systemctl status myapp
```

View application logs:

```bash
sudo journalctl -u myapp -f
```

Verify the application locally:

```bash
curl -i http://127.0.0.1:3000/health
```

# 🗁 Create an Nginx Server Block

An Nginx server block defines how Nginx handles requests for a particular domain.

Create a configuration file:

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Add the following configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    access_log /var/log/nginx/myapp_access.log;
    error_log /var/log/nginx/myapp_error.log;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Replace `example.com` and `www.example.com` with your actual domain names.

### 🖆 Understanding the Configuration

| Directive | Purpose |
|---|---|
| `listen 80` | Accepts IPv4 HTTP traffic. |
| `listen [::]:80` | Accepts IPv6 HTTP traffic. |
| `server_name` | Matches incoming hostnames. |
| `access_log` | Stores request access records. |
| `error_log` | Stores Nginx errors. |
| `location /` | Matches application routes. |
| `proxy_pass` | Forwards requests to the backend. |
| `proxy_http_version 1.1` | Uses HTTP/1.1 for upstream communication. |
| `proxy_set_header Host` | Preserves the original hostname. |
| `X-Real-IP` | Passes the immediate client IP address. |
| `X-Forwarded-For` | Maintains the forwarded client IP chain. |
| `X-Forwarded-Proto` | Identifies the original request protocol. |
| `Upgrade` and `Connection` | Support protocols such as WebSocket upgrades. |

The WebSocket headers are useful when the application supports WebSocket connections. For applications that do not need protocol upgrades, a conditional connection mapping can be used instead.

### 🖆 Enable the Server Block

Create a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/myapp \
  /etc/nginx/sites-enabled/myapp
```

Optionally remove the default site if it is no longer required:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Test the configuration:

```bash
sudo nginx -t
```

Expected result:

```text
syntax is ok
test is successful
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Test the domain over HTTP:

```bash
curl -I http://example.com
```

The response should indicate that Nginx is handling the request.

# 🗁 Configure Static File Serving

Nginx can serve static files directly without forwarding every request to the application server.

This is useful for:

* React production builds.
* Vue and Angular applications.
* Images and downloadable files.
* CSS and JavaScript assets.
* Public documents.

Suppose the frontend build output is located at:

```text
/var/www/myapp/public/
```

A server block can serve those files directly:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/myapp/public;
    index index.html;

    access_log /var/log/nginx/myapp_access.log;
    error_log /var/log/nginx/myapp_error.log;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The `try_files` directive is important for single-page applications. It allows frontend routes such as `/dashboard` to fall back to `index.html` when no corresponding file exists.

The `/api/` location forwards API requests to the backend.

Be aware that the trailing slash on `proxy_pass` changes URI handling. With:

```nginx
proxy_pass http://127.0.0.1:3000;
```

the original URI is generally preserved. With:

```nginx
proxy_pass http://127.0.0.1:3000/;
```

Nginx replaces the matching location prefix when forwarding the request. Choose the form that matches the backend's routing structure.

# 🗁 Configure HTTPS with Let's Encrypt

HTTPS encrypts communication between clients and the server.

Let's Encrypt provides free TLS certificates. Certbot can obtain and renew certificates automatically.

Before requesting a certificate:

* DNS must point to the server.
* Port `80` must be reachable for HTTP validation.
* Nginx must be running.
* The domain names must match the intended server block.

Install Certbot and its Nginx integration:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Request a certificate:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com
```

Follow the prompts to complete certificate issuance and choose whether HTTP requests should redirect to HTTPS.

Certbot can modify the Nginx configuration to add TLS settings and an HTTP-to-HTTPS redirect.

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx if necessary:

```bash
sudo systemctl reload nginx
```

Verify HTTPS:

```bash
curl -I https://example.com
```

Inspect the certificate:

```bash
sudo certbot certificates
```

### 🖆 Test Automatic Renewal

Certbot commonly installs a systemd timer for renewal.

Check the timer:

```bash
systemctl list-timers | grep certbot
```

Run a renewal simulation:

```bash
sudo certbot renew --dry-run
```

A successful dry run confirms that the renewal process can complete under the current configuration.

Do not manually edit Certbot-managed certificate files or assume certificates will renew without checking the renewal mechanism.

# 🗁 Improve the Production Nginx Configuration

A basic reverse proxy is enough for initial deployment, but production applications often need additional settings.

### 🖆 Configure Proxy Timeouts

For applications that perform long-running operations, configure appropriate upstream timeouts:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;

    proxy_http_version 1.1;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Avoid setting excessively large timeouts without a specific requirement. Long-running requests can consume server resources and conceal application performance problems.

### 🖆 Configure Request Size Limits

The default maximum request body size may be too small for applications that accept file uploads.

Configure an appropriate limit:

```nginx
server {
    client_max_body_size 20M;

    # Other server configuration
}
```

The application should enforce its own upload limits as well. Nginx and the application should use compatible limits.

### 🖆 Enable Gzip Compression

Compression reduces the size of suitable HTTP responses.

Add the following configuration inside the `http` context, typically in `/etc/nginx/nginx.conf`:

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 5;
gzip_min_length 1024;

gzip_types
    text/plain
    text/css
    application/json
    application/javascript
    application/xml
    image/svg+xml;
```

Test and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Do not enable compression indiscriminately for already compressed formats such as JPEG, PNG, or most video files.

### 🖆 Configure Security Headers

Security headers can help browsers enforce additional protections.

An example server configuration:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

A Content Security Policy should be designed according to the application's actual scripts, styles, images, and external services. Avoid copying a restrictive policy that breaks legitimate application functionality.

After HTTPS has been verified across all required subdomains, HTTP Strict Transport Security can be considered:

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

Only enable HSTS when HTTPS is reliably available. The `includeSubDomains` and preload options require additional domain-wide planning.

### 🖆 Configure WebSocket Proxying

For applications using WebSockets, define a connection mapping in the `http` context:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

Use it in the appropriate location:

```nginx
location /socket/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_http_version 1.1;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_read_timeout 3600s;
}
```

The application must also support WebSocket connections at the configured path.

# 🗁 Configure Trusted Proxy Headers in the Application

Nginx forwards information about the original request through headers such as:

* `X-Forwarded-For`
* `X-Forwarded-Proto`
* `X-Real-IP`

The application must be configured to trust these headers only when requests come through trusted proxies.

For Express.js:

```javascript
const express = require("express");

const app = express();

app.set("trust proxy", "loopback");
```

This example is appropriate when Nginx connects to the application through localhost.

Incorrect proxy trust settings can allow clients to spoof their IP address or influence security-sensitive behavior based on forwarded headers.

For frameworks with their own proxy-trust settings, configure the equivalent trusted-proxy policy.

# 🗁 Verify the Deployment

Perform checks at each layer rather than relying only on a browser response.

### 🖆 Check the Application

```bash
sudo systemctl status myapp
```

Test its local health endpoint:

```bash
curl -i http://127.0.0.1:3000/health
```

### 🖆 Check Nginx

```bash
sudo systemctl status nginx
```

Validate the complete configuration:

```bash
sudo nginx -t
```

Inspect listening ports:

```bash
sudo ss -tulpn | grep -E ':80|:443|:3000'
```

The application port should not be publicly exposed.

### 🖆 Check HTTP and HTTPS

```bash
curl -I http://example.com
curl -I https://example.com
```

If HTTP redirects to HTTPS, inspect the redirect:

```bash
curl -IL http://example.com
```

### 🖆 Check DNS

```bash
dig +short example.com
```

### 🖆 Check TLS

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Review the certificate chain and hostname validation.

### 🖆 Check Logs

Nginx access log:

```bash
sudo tail -f /var/log/nginx/myapp_access.log
```

Nginx error log:

```bash
sudo tail -f /var/log/nginx/myapp_error.log
```

Application logs:

```bash
sudo journalctl -u myapp -f
```

# 🗁 Understand the Deployment Lifecycle

A production deployment should update the application without unnecessarily interrupting Nginx or exposing incomplete releases.

A typical release process:

```mermaid
flowchart TD
    A["Build Application"] --> B["Create Release Artifact"]
    B --> C["Transfer Artifact to Server"]
    C --> D["Create New Release Directory"]
    D --> E["Install Production Dependencies"]
    E --> F["Validate Release"]
    F --> G{"Validation Passed?"}
    G -->|"No"| H["Discard Failed Release"]
    G -->|"Yes"| I["Update Current Symlink"]
    I --> J["Restart Application Service"]
    J --> K{"Health Check Passed?"}
    K -->|"Yes"| L["Deployment Complete"]
    K -->|"No"| M["Restore Previous Release"]
    M --> N["Restart Previous Application"]
```

### 🖆 Use Release Directories

Instead of replacing the live application directory directly, use a release-based structure:

```text
/var/www/myapp/
├── current -> releases/20261205-120000
├── releases/
│   ├── 20261204-180000/
│   └── 20261205-120000/
└── shared/
    └── .env
```

This provides a clear separation between:

* `releases/`: versioned application deployments.
* `current`: symbolic link to the active release.
* `shared/`: persistent configuration and application data.

The application service can use:

```ini
WorkingDirectory=/var/www/myapp/current
ExecStart=/usr/bin/node /var/www/myapp/current/server.js
```

Keep environment files, uploads, and other persistent data outside individual release directories.

### 🖆 Switch Releases Safely

After preparing and validating a new release:

```bash
sudo ln -sfn \
  /var/www/myapp/releases/20261205-120000 \
  /var/www/myapp/current
```

Restart the application:

```bash
sudo systemctl restart myapp
```

Check service health:

```bash
sudo systemctl is-active myapp
curl -fsS http://127.0.0.1:3000/health
```

A failed health check should trigger a rollback to the previous release.

The symlink switch alone does not guarantee zero downtime. Restart behavior, application startup time, connection handling, and health-check design all affect availability.

# 🗁 Monitor Nginx and Application Performance

Nginx logs provide useful information about request traffic and failures.

Monitor access logs:

```bash
sudo tail -f /var/log/nginx/myapp_access.log
```

Monitor error logs:

```bash
sudo tail -f /var/log/nginx/myapp_error.log
```

Inspect resource usage:

```bash
top
free -h
df -h
```

Check Nginx worker processes:

```bash
ps aux | grep '[n]ginx'
```

Check the application service:

```bash
sudo systemctl status myapp
sudo journalctl -u myapp --since "1 hour ago"
```

For production environments, consider:

* Centralized log collection.
* HTTP response-time metrics.
* Request rate and error-rate monitoring.
* CPU and memory monitoring.
* TLS certificate expiration monitoring.
* Application health checks.
* Disk-space alerts.

Avoid logging credentials, access tokens, session cookies, or sensitive request data.

# 🗁 Troubleshooting

### 🖆 Nginx Returns 502 Bad Gateway

A `502 Bad Gateway` response commonly indicates that Nginx cannot obtain a valid response from the upstream application.

Check whether the application is running:

```bash
sudo systemctl status myapp
```

Check the application port:

```bash
sudo ss -tulpn | grep 3000
```

Test the upstream directly:

```bash
curl -i http://127.0.0.1:3000
```

Review Nginx errors:

```bash
sudo tail -n 100 /var/log/nginx/myapp_error.log
```

Common causes:

* Application process is stopped.
* Incorrect upstream address or port.
* Application listens on a different interface.
* Application startup failed.
* Permission or resource problems.

### 🖆 Nginx Returns 404 Not Found

Check the server block:

```bash
sudo nginx -T
```

Verify:

* The requested domain matches `server_name`.
* The correct site is enabled.
* The `root` directory is correct.
* The requested file exists.
* The application's route handling is correct.

For a single-page application, verify that the configuration includes the appropriate `try_files` fallback.

### 🖆 Nginx Returns 403 Forbidden

Check directory permissions:

```bash
namei -l /var/www/myapp/public/index.html
```

Nginx must have permission to traverse parent directories and read the requested files.

For static content, a common permission arrangement is:

```bash
sudo find /var/www/myapp/public -type d -exec chmod 755 {} \;
sudo find /var/www/myapp/public -type f -exec chmod 644 {} \;
```

Do not apply broad permission changes to application secrets or writable data directories.

### 🖆 Nginx Configuration Test Fails

Run:

```bash
sudo nginx -t
```

Inspect the reported file and line number.

Common mistakes include:

* Missing semicolons.
* Unclosed braces.
* Invalid directives.
* Duplicate conflicting server definitions.
* Incorrect paths to certificates or keys.

Inspect the complete active configuration:

```bash
sudo nginx -T
```

Do not reload Nginx until the configuration test succeeds.

### 🖆 HTTPS Certificate Cannot Be Issued

Verify DNS:

```bash
dig +short example.com
```

Verify HTTP reachability:

```bash
curl -I http://example.com
```

Check that port `80` is permitted by both UFW and the cloud firewall.

Review Certbot output and confirm that the requested domain names match the DNS records and Nginx server block.

### 🖆 Application Redirects Incorrectly

Check whether the application trusts the reverse proxy.

Inspect the forwarded protocol header:

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

Ensure the application uses trusted proxy information correctly. Incorrect proxy-trust configuration can cause HTTPS redirect loops or incorrect URL generation.

### 🖆 WebSocket Connections Fail

Verify that:

* The application supports WebSockets.
* The Nginx location matches the WebSocket path.
* HTTP/1.1 is used for upstream communication.
* `Upgrade` and `Connection` headers are forwarded.
* Proxy read timeouts are appropriate.

Inspect both Nginx and application logs.

# 🗁 Security Best Practices

* Keep Ubuntu and Nginx packages updated.
* Expose only required public ports.
* Keep application ports bound to localhost or a private network.
* Use HTTPS for all public application traffic.
* Store private keys and environment files with restrictive permissions.
* Run applications under dedicated non-root service accounts.
* Trust forwarded headers only from known proxies.
* Configure request-size limits.
* Apply rate limiting where appropriate.
* Avoid exposing internal application errors to public clients.
* Use secure session cookies and appropriate browser security headers.
* Monitor certificate expiration and renewal.
* Rotate credentials when required.
* Keep backups of application configuration and persistent data.
* Test Nginx configuration before every reload.
* Monitor application health after deployment.
* Use release directories and rollback procedures for production releases.

# 🗁 Useful Nginx Commands

| Command | Purpose |
|---|---|
| `sudo systemctl start nginx` | Start Nginx. |
| `sudo systemctl stop nginx` | Stop Nginx. |
| `sudo systemctl restart nginx` | Restart Nginx. |
| `sudo systemctl reload nginx` | Reload configuration without a full restart. |
| `sudo systemctl status nginx` | Check service status. |
| `sudo nginx -t` | Validate configuration. |
| `sudo nginx -T` | Display the complete active configuration. |
| `nginx -v` | Display Nginx version. |
| `sudo tail -f /var/log/nginx/error.log` | Follow the default error log. |
| `sudo tail -f /var/log/nginx/access.log` | Follow the default access log. |
| `sudo ss -tulpn` | Inspect listening ports. |

# 🗁 Cleanup

Remove the application server block:

```bash
sudo rm -f /etc/nginx/sites-enabled/myapp
sudo rm -f /etc/nginx/sites-available/myapp
```

Stop and disable the application:

```bash
sudo systemctl disable --now myapp
```

Remove the service definition:

```bash
sudo rm -f /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
```

Remove the environment file if it is no longer needed:

```bash
sudo rm -f /etc/myapp.env
```

Test and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Remove application files only after confirming that backups and persistent data are no longer required.

If Certbot issued certificates for the domain, inspect them before deciding whether to delete them:

```bash
sudo certbot certificates
```

Do not remove certificates that are still used by another active service.

# 🗁 Deployment Checklist

* [ ] Ubuntu server is updated.
* [ ] DNS records resolve to the correct server.
* [ ] Nginx is installed and enabled.
* [ ] Firewall permits required HTTP and HTTPS traffic.
* [ ] Application runs under a dedicated service account.
* [ ] Application listens on localhost or a private interface.
* [ ] systemd service starts successfully.
* [ ] Nginx server block is configured.
* [ ] Nginx configuration passes validation.
* [ ] Reverse proxy forwards requests correctly.
* [ ] Static files are served from the intended directory.
* [ ] HTTPS certificate is installed.
* [ ] HTTP redirects to HTTPS where required.
* [ ] Automatic certificate renewal is tested.
* [ ] Application health endpoint responds successfully.
* [ ] Logs are accessible and monitored.
* [ ] Secrets and private keys have restrictive permissions.
* [ ] Deployment and rollback procedures are documented.

# 🗁 Official Documentation

* [Nginx Documentation](https://nginx.org/en/docs/)
* [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
* [Nginx Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [Certbot Documentation](https://certbot.eff.org/instructions)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)

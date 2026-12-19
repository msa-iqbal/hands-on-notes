# Set Up NGINX Reverse Proxy

NGINX is a high-performance web server that can also function as a reverse proxy, load balancer, HTTP cache, and API gateway.

A reverse proxy receives client requests and forwards them to one or more backend servers. It then returns the backend response to the client.

Instead of exposing application servers directly to the internet, a reverse proxy provides a centralized entry point for incoming traffic.

NGINX is commonly used to:

* Forward HTTP and HTTPS requests to backend applications.
* Host multiple applications on one server.
* Route requests using domain names and URL paths.
* Distribute traffic across multiple backend servers.
* Terminate TLS connections.
* Apply request and response headers.
* Configure request size and timeout limits.
* Serve static files.
* Cache selected responses.
* Restrict access to internal applications.

This recipe explains how to install NGINX, configure reverse proxying, host multiple applications, configure load balancing, secure upstream communication, and troubleshoot common problems.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand reverse proxy architecture.
* Install and configure NGINX.
* Understand NGINX configuration contexts.
* Configure a basic reverse proxy.
* Forward requests to Node.js and Python applications.
* Host multiple applications using virtual hosts.
* Configure path-based routing.
* Forward client information through HTTP headers.
* Configure WebSocket proxying.
* Configure load balancing.
* Configure health-related upstream behavior.
* Configure proxy timeouts and body-size limits.
* Restrict access to backend services.
* Validate and reload NGINX configuration.
* Troubleshoot reverse proxy problems.

# 🗁 Prerequisites

* Ubuntu or another supported Linux distribution.
* Basic Linux command-line knowledge.
* Basic networking and HTTP knowledge.
* A domain name or server IP address.
* An application running on a backend port.
* Basic knowledge of DNS and firewall configuration.

# 🗁 Understand a Reverse Proxy

A reverse proxy is a server that receives requests from clients and forwards those requests to backend servers.

The client communicates with the reverse proxy rather than directly accessing the application server.

For example:

```text
Client
  |
  v
NGINX Reverse Proxy
  |
  v
Node.js Application
  |
  v
Database
```

The reverse proxy hides backend implementation details from external clients.

# 🗁 Understand Forward Proxy and Reverse Proxy

A forward proxy represents clients when accessing external services.

A reverse proxy represents backend servers when clients access an application.

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Represents | Clients | Backend servers |
| Main position | Between clients and internet | Between clients and application servers |
| Common purpose | Client privacy and outbound access control | Application routing and traffic management |
| Client awareness | Client usually configures it | Client generally does not need to know |
| Example | Corporate outbound proxy | NGINX in front of web applications |

# 🗁 Understand Reverse Proxy Architecture

```mermaid
flowchart TD
    A["Browser / Client"] --> B["DNS Resolution"]
    B --> C["NGINX Reverse Proxy"]
    C --> D{"Routing Decision"}
    D --> E["Node.js Backend"]
    D --> F["Python Backend"]
    D --> G["Static Website"]
    E --> H["Application Response"]
    F --> H
    G --> H
    H --> C
    C --> A
```

NGINX receives the request, evaluates the configured routing rules, forwards the request to the selected backend, and returns the response.

# 🗁 Understand Common Reverse Proxy Use Cases

**Application gateway**

Expose multiple applications through one public IP address and standard HTTP/HTTPS ports.

**Domain-based routing**

Route different hostnames to different backend services.

**Path-based routing**

Route URL paths to different applications.

**TLS termination**

Handle HTTPS connections at NGINX and forward requests to backend services.

**Load balancing**

Distribute incoming requests across multiple backend servers.

**Static file serving**

Serve frontend assets directly without involving the backend application.

**Access control**

Restrict access to selected routes or applications.

# 🗁 Understand NGINX Architecture

NGINX uses a master-worker process architecture.

* The master process reads configuration and manages worker processes.
* Worker processes handle incoming connections and requests.
* Configuration changes can be applied through a reload without completely stopping the service.

```mermaid
flowchart TD
    A["NGINX Master Process"] --> B["Worker Process 1"]
    A --> C["Worker Process 2"]
    A --> D["Worker Process 3"]
    B --> E["Client Connections"]
    C --> F["Client Connections"]
    D --> G["Client Connections"]
    A --> H["Configuration Management"]
```

This event-driven architecture allows NGINX to handle many concurrent connections efficiently.

# 🗁 Install NGINX on Ubuntu

Update package information:

```bash
sudo apt update
```

Install NGINX:

```bash
sudo apt install nginx -y
```

Check the installed version:

```bash
nginx -v
```

Check service status:

```bash
sudo systemctl status nginx
```

Start NGINX:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

Restart NGINX:

```bash
sudo systemctl restart nginx
```

# 🗁 Configure Firewall

If UFW is enabled, allow HTTP and HTTPS traffic.

Check firewall status:

```bash
sudo ufw status
```

List available NGINX profiles:

```bash
sudo ufw app list
```

Allow HTTP and HTTPS:

```bash
sudo ufw allow 'Nginx Full'
```

Alternatively, allow individual ports:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Verify firewall rules:

```bash
sudo ufw status
```

The backend application port should generally remain inaccessible from public networks when NGINX is intended to be the only public entry point.

# 🗁 Verify NGINX Installation

Open a browser and visit:

```text
http://SERVER_IP_ADDRESS
```

Alternatively, use curl:

```bash
curl -I http://localhost
```

A successful installation should return an HTTP response from NGINX.

Check the listening ports:

```bash
sudo ss -lntp
```

# 🗁 Understand NGINX Directory Structure

On Ubuntu, NGINX configuration files are commonly organized as follows:

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
├── sites-available/
│   └── default
├── sites-enabled/
│   └── default
├── snippets/
├── mime.types
└── modules-enabled/

/var/log/nginx/
├── access.log
└── error.log
```

| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main NGINX configuration |
| `/etc/nginx/conf.d/` | Additional configuration files |
| `/etc/nginx/sites-available/` | Available virtual host configurations |
| `/etc/nginx/sites-enabled/` | Enabled virtual host configurations |
| `/etc/nginx/snippets/` | Reusable configuration snippets |
| `/var/log/nginx/access.log` | HTTP access logs |
| `/var/log/nginx/error.log` | Error and diagnostic logs |

Ubuntu commonly uses symbolic links from `sites-enabled` to files in `sites-available`.

# 🗁 Understand NGINX Configuration Contexts

NGINX configuration is organized into hierarchical contexts.

Common contexts include:

| Context | Purpose |
|---|---|
| `main` | Global configuration |
| `events` | Connection processing configuration |
| `http` | HTTP server configuration |
| `server` | Virtual host configuration |
| `location` | Request URI matching |
| `upstream` | Backend server groups |

Example:

```nginx
http {
    upstream backend {
        server 127.0.0.1:3000;
    }

    server {
        listen 80;
        server_name example.com;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

A directive must be placed in a context where it is supported.

# 🗁 Understand NGINX Server Blocks

A server block defines how NGINX handles requests for a particular hostname, port, or combination of listening parameters.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `listen` | Defines the listening address and port |
| `server_name` | Defines matching hostnames |
| `location` | Defines request URI matching rules |
| `root` | Sets the document root |
| `index` | Defines default index files |
| `return` | Returns a redirect or response |
| `proxy_pass` | Forwards requests to an upstream server |

# 🗁 Understand NGINX Location Matching

The `location` directive determines how NGINX handles request URIs.

Common matching types include:

| Syntax | Matching Behavior |
|---|---|
| `location = /path` | Exact match |
| `location ^~ /path/` | Prefix match with priority over regular expressions |
| `location /path/` | Prefix match |
| `location ~ pattern` | Case-sensitive regular expression |
| `location ~* pattern` | Case-insensitive regular expression |

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    location = /health {
        return 200 "OK\n";
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
    }

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

NGINX evaluates location matches according to its location-selection rules. Exact matches take precedence, while regular expressions and prefix locations follow specific precedence rules.

# 🗁 Understand the proxy_pass Directive

The `proxy_pass` directive forwards requests to another HTTP server or upstream group.

Example:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
}
```

The backend receives requests forwarded by NGINX.

The URI behavior of `proxy_pass` depends on whether the directive includes a URI component.

Consider:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

A request for:

```text
/api/users
```

is forwarded with the original URI:

```text
/api/users
```

Compare this configuration:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000/;
}
```

The matching `/api/` prefix is replaced by `/`, so the backend receives:

```text
/users
```

Understanding this difference is important when configuring path-based routing.

# 🗁 Create a Basic Reverse Proxy

Assume a Node.js application runs on:

```text
127.0.0.1:3000
```

Create an NGINX configuration:

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Add:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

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

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/myapp \
  /etc/nginx/sites-enabled/myapp
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

Open:

```text
http://example.com
```

Requests should now be forwarded to the Node.js application.

# 🗁 Configure a Node.js Application

A Node.js application might use Express:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello from Node.js behind NGINX");
});

app.get("/api/health", (req, res) => {
    res.json({
        status: "ok"
    });
});

const PORT = 3000;

app.listen(PORT, "127.0.0.1", () => {
    console.log(`Application listening on ${PORT}`);
});
```

Start the application:

```bash
node app.js
```

Verify the backend directly:

```bash
curl http://127.0.0.1:3000
```

Verify through NGINX:

```bash
curl http://example.com
```

For production, run the application under a process manager or service manager instead of relying on an interactive terminal session.

# 🗁 Configure a Python Application

Assume a Flask application runs on port `8000`.

Example Flask application:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    return "Hello from Python behind NGINX"

@app.route("/api/health")
def health():
    return jsonify(status="ok")

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8000)
```

Run the application:

```bash
python app.py
```

Configure NGINX:

```nginx
server {
    listen 80;
    server_name python.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Verify:

```bash
curl http://python.example.com
```

For production, use a production WSGI server such as Gunicorn or an appropriate ASGI server for asynchronous Python applications.

# 🗁 Configure Multiple Applications with Domain-Based Routing

NGINX can host multiple applications on a single server.

For example:

| Domain | Backend |
|---|---|
| `example.com` | `127.0.0.1:3000` |
| `api.example.com` | `127.0.0.1:4000` |
| `admin.example.com` | `127.0.0.1:5000` |

Create a configuration:

```bash
sudo nano /etc/nginx/sites-available/applications
```

Add:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name admin.example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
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
  /etc/nginx/sites-available/applications \
  /etc/nginx/sites-enabled/applications
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Configure DNS records so that each hostname resolves to the server's public IP address.

# 🗁 Configure Path-Based Routing

Path-based routing sends requests to different applications according to their URL paths.

Example routing:

| URL Path | Backend |
|---|---|
| `/api/` | `127.0.0.1:3000` |
| `/admin/` | `127.0.0.1:4000` |
| `/` | Static frontend |

Configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
    }

    location /admin/ {
        proxy_pass http://127.0.0.1:4000;
    }

    location / {
        root /var/www/frontend;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

The trailing slash in `proxy_pass` affects how the matching URI prefix is forwarded.

For example:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000/;
}
```

A request to `/api/users` is forwarded as `/users`.

Without the trailing URI slash:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

The backend receives `/api/users`.

Choose the form that matches the routing structure expected by the backend application.

# 🗁 Forward Client Information

When NGINX proxies a request, the backend may otherwise see the reverse proxy's address rather than the original client address.

Forward useful request headers:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

| Header | Purpose |
|---|---|
| `Host` | Original request hostname |
| `X-Real-IP` | Client address observed by NGINX |
| `X-Forwarded-For` | Forwarding chain of client addresses |
| `X-Forwarded-Proto` | Original request protocol |
| `X-Forwarded-Host` | Original request hostname |

Backend applications should trust forwarded headers only from known proxy infrastructure.

Do not blindly trust client-supplied forwarding headers when NGINX is directly exposed to untrusted clients. Configure trusted proxy handling appropriately.

# 🗁 Configure WebSocket Proxying

WebSocket applications require HTTP protocol upgrades.

NGINX must forward the appropriate `Upgrade` and `Connection` headers.

Example:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name example.com;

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
}
```

The `map` directive belongs in the `http` context, not inside the `server` or `location` context.

For long-lived WebSocket connections, configure suitable timeouts and application-level heartbeat behavior.

# 🗁 Configure Proxy Timeouts

NGINX provides timeout directives that control communication with upstream servers.

Common directives:

| Directive | Purpose |
|---|---|
| `proxy_connect_timeout` | Maximum time to establish an upstream connection |
| `proxy_send_timeout` | Timeout between successive writes to the upstream |
| `proxy_read_timeout` | Timeout between successive reads from the upstream |

Example:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_connect_timeout 10s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
}
```

Timeout values should match the application's response characteristics.

Increasing timeouts does not fix an unresponsive backend. Investigate slow queries, application bottlenecks, and resource constraints.

# 🗁 Configure Maximum Request Body Size

NGINX limits the size of incoming request bodies.

The `client_max_body_size` directive controls this limit.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

The limit can also be configured in a `location` context.

A suitable value depends on application requirements, upload limits, and storage capacity.

If the limit is exceeded, NGINX typically returns:

```text
413 Request Entity Too Large
```

# 🗁 Configure Proxy Buffering

NGINX can buffer responses from upstream servers.

Buffering can improve performance by allowing NGINX to receive a response from the backend and serve it to the client efficiently.

Example:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_buffering on;
    proxy_buffer_size 16k;
    proxy_buffers 8 16k;
}
```

For applications that stream responses, buffering may need to be disabled:

```nginx
location /events/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_buffering off;
}
```

Choose buffering behavior according to the application's response pattern.

# 🗁 Configure Load Balancing

NGINX can distribute incoming requests across multiple backend servers.

Define an upstream group:

```nginx
upstream backend_servers {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://backend_servers;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

NGINX distributes requests among the available upstream servers using the configured load-balancing method.

```mermaid
flowchart TD
    A["Client Requests"] --> B["NGINX"]
    B --> C{"Load Balancer"}
    C --> D["Backend 1 :3001"]
    C --> E["Backend 2 :3002"]
    C --> F["Backend 3 :3003"]
    D --> G["Application Response"]
    E --> G
    F --> G
    G --> B
    B --> A
```

# 🗁 Understand Load Balancing Methods

NGINX supports several load-balancing methods.

**Round Robin**

Requests are distributed across upstream servers in sequence. This is the default method when no other method is specified.

```nginx
upstream backend_servers {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

**Least Connections**

Requests are directed to the server with the fewest active connections.

```nginx
upstream backend_servers {
    least_conn;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

**IP Hash**

Requests from the same client IP address are directed to the same upstream server when the upstream configuration remains suitable.

```nginx
upstream backend_servers {
    ip_hash;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

IP-based affinity can be affected by NAT, shared client IP addresses, and changing client networks.

# 🗁 Configure Upstream Server Weights

Weights influence how NGINX distributes requests among servers.

Example:

```nginx
upstream backend_servers {
    server 127.0.0.1:3001 weight=3;
    server 127.0.0.1:3002 weight=2;
    server 127.0.0.1:3003 weight=1;
}
```

The configured weights influence the relative share of requests handled by each server under the default load-balancing method.

A server with weight `3` receives a greater proportion of requests than a server with weight `1`.

# 🗁 Configure Backup and Downstream Failure Parameters

NGINX supports upstream server parameters such as:

* `max_fails`
* `fail_timeout`
* `backup`
* `down`
* `weight`

Example:

```nginx
upstream backend_servers {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3003 backup;
}
```

The backup server is used when primary servers are unavailable according to the upstream selection behavior.

The passive failure parameters influence how NGINX temporarily avoids an upstream server after unsuccessful communication.

These parameters are not a substitute for comprehensive application health checks.

# 🗁 Configure Health Check Considerations

Open-source NGINX provides passive upstream failure detection through request outcomes and upstream failure parameters.

Example:

```nginx
upstream backend_servers {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=20s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=20s;
}
```

Active health checks are available through NGINX Plus and other supported monitoring or service-discovery integrations.

For open-source deployments, consider an external health-check system that monitors backend health and updates routing configuration when required.

# 🗁 Configure HTTPS Redirect

When HTTPS is configured, HTTP requests can be redirected to HTTPS.

Example:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

The HTTPS server block must also be configured with a valid TLS certificate and appropriate reverse proxy rules.

Certificate installation and TLS configuration are covered in the next recipe.

# 🗁 Configure Access Restrictions

NGINX can restrict access to selected routes by IP address.

Example:

```nginx
server {
    listen 80;
    server_name admin.example.com;

    location / {
        allow 192.168.1.0/24;
        allow 10.0.0.0/8;
        deny all;

        proxy_pass http://127.0.0.1:4000;
    }
}
```

This example allows clients from the specified private network ranges and denies other addresses.

Access restrictions should be combined with application authentication and authorization.

# 🗁 Configure Basic Authentication

NGINX supports HTTP Basic Authentication through the `auth_basic` and `auth_basic_user_file` directives.

Install the password utility:

```bash
sudo apt install apache2-utils -y
```

Create a password file:

```bash
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

Restrict permissions:

```bash
sudo chown root:www-data /etc/nginx/.htpasswd
sudo chmod 640 /etc/nginx/.htpasswd
```

Configure NGINX:

```nginx
server {
    listen 80;
    server_name admin.example.com;

    location / {
        auth_basic "Restricted Area";
        auth_basic_user_file /etc/nginx/.htpasswd;

        proxy_pass http://127.0.0.1:4000;
    }
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

HTTP Basic Authentication should be used over HTTPS to protect credentials during transmission.

# 🗁 Configure Static Frontend and API Reverse Proxy

A common deployment architecture serves a frontend application directly through NGINX and forwards API requests to a backend.

Example directory:

```text
/var/www/myapp/
├── index.html
├── assets/
│   ├── app.js
│   └── app.css
└── favicon.ico
```

NGINX configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/myapp;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

This configuration supports single-page applications that use client-side routing.

The `/api/` location takes precedence over the general frontend route.

# 🗁 Configure NGINX Logging

NGINX provides access logs and error logs.

Default Ubuntu log locations:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

View access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

View error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Inspect recent errors:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

The access log helps identify incoming requests, response codes, and request patterns.

The error log helps diagnose configuration problems and upstream communication failures.

# 🗁 Configure a Custom Access Log Format

NGINX supports custom access log formats.

The following configuration belongs in the `http` context:

```nginx
log_format upstream_log
    '$remote_addr - $remote_user [$time_local] '
    '"$request" $status $body_bytes_sent '
    '"$http_referer" "$http_user_agent" '
    'upstream=$upstream_addr '
    'upstream_status=$upstream_status '
    'request_time=$request_time '
    'upstream_time=$upstream_response_time';
```

Enable the format in a server block:

```nginx
server {
    listen 80;
    server_name example.com;

    access_log /var/log/nginx/myapp-access.log upstream_log;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

The upstream fields provide useful information when investigating backend performance and availability.

# 🗁 Configure DNS for Reverse Proxy

A domain name must resolve to the server hosting NGINX.

Example DNS records:

| Type | Name | Value |
|---|---|---|
| A | `example.com` | `SERVER_PUBLIC_IP` |
| A | `www` | `SERVER_PUBLIC_IP` |
| A | `api` | `SERVER_PUBLIC_IP` |

For IPv6 deployments, configure appropriate AAAA records.

Verify DNS resolution:

```bash
dig example.com
```

Or:

```bash
nslookup example.com
```

Verify the HTTP endpoint:

```bash
curl -I http://example.com
```

DNS propagation and caching may affect how quickly updated records become visible.

# 🗁 Validate NGINX Configuration

Before applying changes, test the configuration:

```bash
sudo nginx -t
```

A successful validation should report that the syntax is valid and the test is successful.

Inspect the complete loaded configuration:

```bash
sudo nginx -T
```

This is useful when configuration is spread across multiple included files.

Do not reload NGINX when the configuration test fails.

# 🗁 Reload and Restart NGINX

Reload configuration without stopping the service:

```bash
sudo systemctl reload nginx
```

Restart the service:

```bash
sudo systemctl restart nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

Use reload for ordinary configuration updates. Restart when a full service restart is necessary.

# 🗁 Troubleshoot Common NGINX Problems

**502 Bad Gateway**

This usually means NGINX did not receive a valid response from the upstream server.

Possible causes:

* Backend application is stopped.
* Incorrect backend port.
* Incorrect upstream address.
* Backend connection refused.
* Upstream application crashed.
* NGINX cannot access the upstream socket.

Check the backend:

```bash
sudo ss -lntp
```

Test the backend directly:

```bash
curl -i http://127.0.0.1:3000
```

Inspect NGINX errors:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

**504 Gateway Timeout**

This usually indicates that NGINX did not receive a timely response from the upstream server.

Possible causes:

* Slow application response.
* Database query delays.
* Backend resource exhaustion.
* Incorrect timeout configuration.
* Network connectivity problems.

Inspect application logs and backend performance before changing timeout values.

**403 Forbidden**

Possible causes:

* Incorrect file permissions.
* NGINX cannot access the document root.
* Access rules deny the request.
* Directory traversal or filesystem permission problems.

Check:

```bash
ls -ld /var/www/myapp
ls -l /var/www/myapp
```

**404 Not Found**

Possible causes:

* Incorrect document root.
* Missing file.
* Incorrect location matching.
* Wrong proxy URI behavior.
* Backend route does not exist.

Inspect the matching server and location configuration.

**413 Request Entity Too Large**

The request body exceeds the configured limit.

Adjust the limit if the application requires larger uploads:

```nginx
client_max_body_size 50M;
```

**502 with connection refused**

Check whether the backend is running and listening on the expected interface and port.

```bash
sudo systemctl status myapp
sudo ss -lntp
```

**WebSocket connection fails**

Check:

* HTTP version is set to 1.1.
* `Upgrade` header is forwarded.
* `Connection` header is forwarded.
* Backend supports WebSocket connections.
* Proxy timeouts are appropriate.

**NGINX configuration test fails**

Run:

```bash
sudo nginx -t
```

Inspect the reported file and line number. Common causes include missing semicolons, misplaced directives, invalid paths, and unmatched braces.

# 🗁 NGINX Reverse Proxy Best Practices

**Architecture**

* Keep backend applications behind the reverse proxy.
* Use separate server blocks for different domains.
* Use clear path-based routing rules.
* Avoid unnecessary routing complexity.
* Separate public and internal services.

**Security**

* Expose only required public ports.
* Use HTTPS for production traffic.
* Restrict direct access to backend ports.
* Forward client information carefully.
* Apply authentication and authorization.
* Keep NGINX updated.
* Protect configuration files and secrets.

**Performance**

* Configure appropriate worker and connection settings.
* Use suitable proxy timeouts.
* Configure buffering according to application behavior.
* Enable compression when appropriate.
* Use caching only for suitable responses.
* Monitor upstream latency and connection failures.

**Operations**

* Validate configuration before reload.
* Monitor access and error logs.
* Back up configuration files.
* Document routing rules.
* Monitor backend health.
* Test changes before production deployment.

# 🗁 Recommended NGINX Project Structure

For a server hosting multiple applications:

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
├── sites-available/
│   ├── frontend
│   ├── api
│   └── admin
├── sites-enabled/
│   ├── frontend
│   ├── api
│   └── admin
└── snippets/
    ├── proxy-headers.conf
    └── security-headers.conf
```

A reusable proxy header snippet could contain:

```nginx
proxy_http_version 1.1;

proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

Include it in a server or location context:

```nginx
include snippets/proxy-headers.conf;
```

Keep reusable snippets focused and document any assumptions about trusted proxies or application behavior.

# 🗁 Verification Checklist

* [ ] NGINX is installed.
* [ ] NGINX service is running.
* [ ] NGINX starts automatically after reboot.
* [ ] Firewall permits required HTTP and HTTPS traffic.
* [ ] DNS resolves to the correct server.
* [ ] Backend application is running.
* [ ] Backend is not unnecessarily exposed publicly.
* [ ] Reverse proxy configuration is enabled.
* [ ] Domain-based routing works.
* [ ] Path-based routing works where required.
* [ ] Forwarded headers are configured.
* [ ] WebSocket proxying works where required.
* [ ] Upload size limits are appropriate.
* [ ] Proxy timeouts are appropriate.
* [ ] Load balancing works where configured.
* [ ] Access restrictions work as expected.
* [ ] NGINX configuration passes validation.
* [ ] Logs are accessible.
* [ ] Configuration backups are maintained.
* [ ] Backend failures can be diagnosed.

# 🗁 Useful References

* [NGINX Documentation](https://nginx.org/en/docs/)
* [NGINX Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
* [NGINX Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
* [NGINX Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
* [NGINX Proxy Module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
* [NGINX WebSocket Proxying](https://nginx.org/en/docs/http/websocket.html)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)

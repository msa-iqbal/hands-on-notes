# NGINX Reverse Proxy

A reverse proxy is a server that receives requests from clients and forwards them to one or more backend servers. NGINX is widely used as a reverse proxy to provide a centralized entry point for web applications, APIs, and microservices.

Instead of communicating directly with an application server, clients send requests to NGINX. NGINX then selects the appropriate backend, forwards the request, receives the response, and returns it to the client.

Reverse proxying is a fundamental component of modern application architecture because it improves security, scalability, traffic management, and application delivery.

# 🗁 Learning Objectives

By completing this document, you will understand how to:

* Understand forward proxies and reverse proxies.
* Configure NGINX as a reverse proxy.
* Forward HTTP requests to backend applications.
* Configure proxy headers.
* Handle request paths and query strings.
* Configure backend timeouts and buffering.
* Proxy multiple applications using location blocks.
* Configure WebSocket proxying.
* Understand reverse proxy security.
* Troubleshoot common proxy problems.

# 🗁 What Is a Reverse Proxy?

A reverse proxy sits between clients and backend servers.

It accepts client requests and forwards them to internal application servers.

```mermaid id="a9j2fk"
flowchart LR
    A["Client"] --> B["NGINX Reverse Proxy"]
    B --> C["Backend Application"]
    C --> B
    B --> A
```

For example, a Node.js application may run on:

```text
http://127.0.0.1:3000
```

Instead of exposing port `3000` publicly, NGINX listens on HTTP or HTTPS and forwards requests to the application.

The client accesses:

```text
https://example.com
```

NGINX communicates internally with:

```text
http://127.0.0.1:3000
```

# 🗁 Forward Proxy vs Reverse Proxy

Both proxy types forward network requests, but they operate from different perspectives.

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Represents | Clients | Backend servers |
| Position | Between clients and external servers | Between clients and internal servers |
| Main Purpose | Controls outbound client access | Controls inbound application access |
| Client Awareness | Usually configured or explicitly used by clients | Usually transparent to clients |
| Common Use | Corporate internet access | Application delivery |
| Example | Corporate web proxy | NGINX reverse proxy |

Architecture comparison:

```mermaid id="6f9c20"
flowchart TD
    subgraph Forward["Forward Proxy"]
        A["Client"] --> B["Forward Proxy"]
        B --> C["Internet Server"]
    end

    subgraph Reverse["Reverse Proxy"]
        D["Internet Client"] --> E["Reverse Proxy"]
        E --> F["Backend Server"]
    end
```

# 🗁 Why Use NGINX as a Reverse Proxy?

A reverse proxy provides several advantages.

**Security**

* Hides internal application endpoints.
* Centralizes TLS termination.
* Restricts direct backend access.
* Applies request filtering and access controls.

**Performance**

* Buffers upstream responses.
* Supports response caching.
* Serves static files efficiently.
* Reuses backend connections where configured.

**Scalability**

* Distributes requests across multiple backend servers.
* Supports multiple applications.
* Provides a centralized entry point.
* Integrates with containerized applications.

**Operations**

* Centralizes access and error logging.
* Simplifies domain-based routing.
* Provides a consistent external interface.
* Supports gradual application infrastructure changes.

# 🗁 Basic Reverse Proxy Configuration

The `proxy_pass` directive forwards requests to an upstream HTTP server.

Assume a Node.js application is running on port `3000`.

Create a server block:

```nginx
server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

The request flow:

```mermaid id="xg5z4m"
sequenceDiagram
    participant C as Client
    participant N as NGINX
    participant A as Node.js Application

    C->>N: GET /products
    N->>A: GET /products
    A-->>N: HTTP Response
    N-->>C: HTTP Response
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

Test the application:

```bash
curl -I http://example.com
```

The backend application must be running and reachable from NGINX.

# 🗁 Proxy Pass Directive

The `proxy_pass` directive specifies the backend server to which requests are forwarded.

Basic example:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
}
```

The behavior of URI forwarding depends on whether `proxy_pass` includes a URI component.

Consider these configurations:

**Without a URI Component**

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

**With a URI Component**

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000/;
}
```

A request for:

```text
/api/users
```

is forwarded as:

```text
/users
```

The matching location prefix is replaced by the URI specified in `proxy_pass`.

This distinction is important when backend applications expect a particular URL structure.

# 🗁 Configure Proxy Headers

When NGINX forwards requests, the backend application may need information about the original client request.

Important headers include:

| Header | Purpose |
|---|---|
| `Host` | Original hostname requested by the client |
| `X-Real-IP` | Client IP address observed by NGINX |
| `X-Forwarded-For` | Chain of forwarded client IP addresses |
| `X-Forwarded-Proto` | Original request protocol |
| `X-Forwarded-Host` | Original request hostname |
| `X-Forwarded-Port` | Original destination port |

Example:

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

        proxy_set_header X-Forwarded-Host $host;
    }
}
```

These headers allow backend applications to understand the original request context.

**Host**

```nginx
proxy_set_header Host $host;
```

Preserves the hostname requested by the client.

**X-Real-IP**

```nginx
proxy_set_header X-Real-IP $remote_addr;
```

Passes the client IP address as observed by NGINX.

**X-Forwarded-For**

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Appends the current client address to the forwarded address chain.

**X-Forwarded-Proto**

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

Indicates whether the original request used HTTP or HTTPS at the NGINX layer.

Applications must trust forwarded headers only when they are received through trusted proxy infrastructure.

# 🗁 Proxy HTTP Version

The `proxy_http_version` directive controls the HTTP version used when communicating with the upstream server.

Example:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_http_version 1.1;
}
```

This is useful for applications requiring HTTP/1.1 features such as persistent connections and WebSocket upgrades.

The upstream protocol configuration should match the application's requirements.

# 🗁 Reverse Proxy for Multiple Applications

NGINX can route different URL paths to different backend applications.

Assume:

| Application | Backend |
|---|---|
| Frontend | `127.0.0.1:3000` |
| User API | `127.0.0.1:4000` |
| Admin API | `127.0.0.1:5000` |

Configuration:

```nginx
server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }

    location /api/users/ {
        proxy_pass http://127.0.0.1:4000;
    }

    location /api/admin/ {
        proxy_pass http://127.0.0.1:5000;
    }
}
```

Architecture:

```mermaid id="v2z8cw"
flowchart TD
    A["Client"] --> B["NGINX"]
    B -->|" / "| C["Frontend :3000"]
    B -->|"/api/users/"| D["User API :4000"]
    B -->|"/api/admin/"| E["Admin API :5000"]
```

More specific location prefixes are selected according to NGINX location matching rules.

# 🗁 Reverse Proxy Using Subdomains

Applications can also be routed using different hostnames.

Example:

* `example.com` → Frontend.
* `api.example.com` → Backend API.
* `admin.example.com` → Administrative application.

Configuration:

```nginx
server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}

server {
    listen 80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:4000;
    }
}

server {
    listen 80;

    server_name admin.example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}
```

This architecture provides independent public hostnames for different services while keeping their backend ports private.

# 🗁 Configure Proxy Timeouts

Timeout directives control how long NGINX waits for certain upstream operations.

Important directives:

| Directive | Purpose |
|---|---|
| `proxy_connect_timeout` | Maximum time to establish an upstream connection |
| `proxy_send_timeout` | Maximum interval between successive writes to the upstream |
| `proxy_read_timeout` | Maximum interval between successive reads from the upstream |

Example:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_connect_timeout 10s;

    proxy_send_timeout 60s;

    proxy_read_timeout 60s;
}
```

These values should be based on application behavior.

Increasing timeouts does not automatically solve slow backend performance. It may instead cause clients and upstream connections to remain occupied for longer periods.

# 🗁 Proxy Buffering

NGINX can buffer responses received from upstream applications.

Example:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_buffering on;

    proxy_buffer_size 8k;

    proxy_buffers 8 16k;
}
```

Buffering can help NGINX receive an upstream response efficiently and deliver it to slower clients without requiring the backend to remain actively engaged for the entire delivery period.

Important directives:

| Directive | Purpose |
|---|---|
| `proxy_buffering` | Enables or disables response buffering |
| `proxy_buffer_size` | Sets the buffer for the initial response portion |
| `proxy_buffers` | Defines the number and size of buffers |
| `proxy_busy_buffers_size` | Limits the amount of busy buffers |

For streaming applications and Server-Sent Events, buffering may need to be disabled:

```nginx
location /events/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_buffering off;
}
```

# 🗁 Proxy Request Body Configuration

NGINX forwards client request bodies to upstream applications.

The `client_max_body_size` directive controls the maximum accepted request body size.

Example:

```nginx
server {
    listen 80;

    server_name api.example.com;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:4000;
    }
}
```

This is useful for APIs that accept file uploads.

If the request body exceeds the configured limit, NGINX normally returns HTTP `413 Request Entity Too Large`.

The limit should reflect actual application requirements.

# 🗁 WebSocket Proxying

WebSocket applications require special proxy configuration because the connection changes from HTTP to a persistent bidirectional WebSocket connection through an HTTP Upgrade handshake.

Important headers:

* `Upgrade`
* `Connection`

Example:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;

    server_name websocket.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;

        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;

        proxy_read_timeout 3600s;
    }
}
```

The `map` directive belongs in the `http` context.

The connection upgrade allows NGINX to forward WebSocket handshake requests correctly.

The read timeout should be selected according to the application's expected idle connection behavior.

# 🗁 Reverse Proxy with HTTPS Backend

NGINX can communicate with backend servers using HTTPS.

Example:

```nginx
location / {
    proxy_pass https://backend.internal.example;

    proxy_ssl_server_name on;

    proxy_ssl_verify on;

    proxy_ssl_trusted_certificate /etc/nginx/ca/internal-ca.pem;
}
```

Certificate verification requires an appropriate trusted CA certificate and a valid backend certificate.

The backend hostname must also match the certificate identity.

Avoid disabling certificate verification as a permanent solution to backend TLS problems.

# 🗁 Reverse Proxy Security

A reverse proxy is an important security boundary, but it must be configured correctly.

**Protect Backend Ports**

Backend services should generally listen on loopback or private network interfaces rather than being publicly exposed.

Example Node.js binding:

```javascript
app.listen(3000, "127.0.0.1");
```

For containerized environments, use private container networks and appropriate network policies.

**Trust Forwarded Headers Carefully**

Do not blindly trust client-supplied forwarding headers.

Configure the application to trust only known proxy addresses.

**Limit Request Sizes**

```nginx
client_max_body_size 10m;
```

**Restrict Sensitive Endpoints**

```nginx
location /admin/ {
    allow 192.0.2.0/24;
    deny all;

    proxy_pass http://127.0.0.1:3000;
}
```

The CIDR range above is a documentation example.

**Use HTTPS**

Public traffic should use TLS, and backend traffic should use authenticated TLS when crossing networks that are not fully trusted.

# 🗁 Real Client IP Behind Another Proxy

In some architectures, NGINX receives traffic from a CDN, cloud load balancer, or another reverse proxy.

In that situation, `$remote_addr` may represent the address of the upstream proxy instead of the original client.

The Real IP module can restore the original client address when the upstream proxy provides a trusted address header.

Example:

```nginx
set_real_ip_from 192.0.2.10;

real_ip_header X-Forwarded-For;

real_ip_recursive on;
```

The `set_real_ip_from` directive must contain only trusted proxy addresses or networks.

Never trust arbitrary Internet clients to supply the original client IP address.

# 🗁 Common Reverse Proxy Errors

**502 Bad Gateway**

NGINX could not obtain a valid response from the upstream server.

Possible causes:

* Backend application is stopped.
* Incorrect backend address or port.
* Connection refused.
* Backend returned an invalid response.
* Network connectivity failure.

Test the backend directly:

```bash
curl -I http://127.0.0.1:3000
```

Inspect logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

**504 Gateway Timeout**

NGINX did not receive a timely response from the upstream server.

Possible causes:

* Slow application processing.
* Backend database delays.
* Network latency.
* Incorrect timeout settings.
* Backend resource exhaustion.

Investigate backend performance before increasing timeout values.

**404 Not Found**

Possible causes:

* Incorrect `proxy_pass` URI handling.
* Backend route does not exist.
* Incorrect location matching.
* Application expects a different path prefix.

Compare the original request URI with the URI received by the backend.

**Connection Refused**

Possible causes:

* Application is not running.
* Incorrect port.
* Incorrect listening address.
* Firewall restrictions.

Inspect listening sockets:

```bash
sudo ss -lntp
```

**WebSocket Connection Failure**

Possible causes:

* Missing Upgrade header.
* Incorrect Connection header.
* Incorrect HTTP upstream version.
* Backend does not support WebSockets.
* Proxy timeout is too short.

Inspect browser developer tools and NGINX error logs.

# 🗁 Troubleshooting Commands

Check NGINX configuration:

```bash
sudo nginx -t
```

Display the effective configuration:

```bash
sudo nginx -T
```

Check service status:

```bash
sudo systemctl status nginx
```

Inspect NGINX logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

```bash
sudo tail -f /var/log/nginx/error.log
```

Test the backend:

```bash
curl -v http://127.0.0.1:3000
```

Test the public endpoint:

```bash
curl -v http://example.com
```

Inspect listening ports:

```bash
sudo ss -lntp
```

# 🗁 Complete Production Reverse Proxy Example

The following configuration combines frontend delivery, API routing, request forwarding, and basic operational settings.

```nginx
server {
    listen 80;

    server_name example.com;

    access_log /var/log/nginx/example.access.log;

    error_log /var/log/nginx/example.error.log warn;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;

        proxy_read_timeout 60s;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:4000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;

        proxy_read_timeout 60s;
    }
}
```

This example assumes:

* Frontend application listens on port `3000`.
* API application listens on port `4000`.
* Both applications are accessible from the NGINX host.
* The backend applications handle the forwarded request paths correctly.

For a public production deployment, configure HTTPS and ensure that the backend ports are not unnecessarily exposed.

# 🗁 Practical Exercises

**Exercise 1: Basic Reverse Proxy**

Run a Node.js application on port `3000` and configure NGINX to forward requests to it.

**Exercise 2: Configure Proxy Headers**

Forward the Host, X-Real-IP, X-Forwarded-For, and X-Forwarded-Proto headers. Inspect the received headers in the backend application.

**Exercise 3: Route Multiple Applications**

Configure separate URL prefixes for frontend, user API, and admin API services.

**Exercise 4: Route Using Subdomains**

Configure `example.com`, `api.example.com`, and `admin.example.com` to use different backend ports.

**Exercise 5: Configure Timeouts**

Test different upstream timeout values using an application endpoint that intentionally delays its response.

**Exercise 6: Configure WebSockets**

Deploy a WebSocket server and configure NGINX to forward Upgrade and Connection headers.

**Exercise 7: Troubleshoot Gateway Errors**

Stop a backend service and observe the resulting NGINX error. Restore the backend and verify that requests succeed.

**Exercise 8: Protect Backend Services**

Bind a backend application to loopback and verify that clients can access it through NGINX but cannot access its application port remotely.

# 🗁 Key Takeaways

* A reverse proxy forwards client requests to backend servers.
* NGINX provides a centralized entry point for applications.
* `proxy_pass` specifies the upstream destination.
* URI handling changes depending on whether `proxy_pass` includes a URI component.
* Forwarded headers preserve important client request information.
* Proxy timeout and buffering settings affect application behavior.
* WebSocket proxying requires HTTP Upgrade handling.
* HTTPS can be used between NGINX and backend servers.
* Backend services should be protected from unnecessary public exposure.
* HTTP 502 and 504 errors commonly indicate upstream communication problems.
* Reverse proxy configuration is a foundation for load balancing and scalable application infrastructure.

# NGINX

NGINX is a high-performance web server, reverse proxy, load balancer, HTTP cache, and mail proxy. It is widely used in modern application architectures to serve static content, route requests to backend applications, distribute traffic, and improve application performance.

NGINX uses an event-driven, asynchronous architecture that allows it to handle many concurrent connections efficiently with relatively low resource consumption.

This section covers NGINX fundamentals, installation, configuration, server blocks, reverse proxying, load balancing, static file serving, SSL/TLS, caching, security, logging, and troubleshooting.

# 🗁 Learning Objectives

By completing this section, you will understand how to:

* Install and configure NGINX on Linux servers.
* Understand NGINX architecture and request processing.
* Configure server blocks for multiple websites.
* Serve static files and web applications.
* Configure reverse proxies for backend applications.
* Distribute traffic using load-balancing algorithms.
* Configure HTTPS using SSL/TLS certificates.
* Implement caching and compression.
* Secure NGINX against common threats.
* Monitor access and error logs.
* Diagnose common web server problems.
* Deploy NGINX in production environments.

# 🗁 What Is NGINX?

NGINX is an open-source web server originally designed to handle high concurrency and improve the performance of web applications.

It can operate in several roles:

| Role | Description |
|---|---|
| Web Server | Serves static websites and files |
| Reverse Proxy | Forwards client requests to backend servers |
| Load Balancer | Distributes requests across multiple servers |
| HTTP Cache | Stores reusable responses |
| SSL/TLS Terminator | Handles encrypted HTTPS connections |
| API Gateway Component | Routes API traffic to backend services |
| Mail Proxy | Proxies supported mail protocols |

A single NGINX installation can perform several of these functions simultaneously.

# 🗁 NGINX in Modern Application Architecture

A common architecture uses NGINX between clients and backend application servers.

```mermaid
flowchart TD
    A["Browser or API Client"] --> B["Internet"]
    B --> C["NGINX"]
    C --> D["Static Files"]
    C --> E["Backend Application"]
    E --> F["Database"]
    C --> G["Application Server 2"]
    G --> F
```

NGINX can serve static resources directly while forwarding dynamic requests to application servers.

For example:

* `/assets/` serves CSS, JavaScript, and image files.
* `/api/` forwards requests to a Node.js backend.
* `/admin/` forwards requests to an administrative application.
* `/` serves the frontend application.

# 🗁 NGINX vs Traditional Web Servers

NGINX and Apache HTTP Server are both widely used web servers.

| Feature | NGINX | Apache HTTP Server |
|---|---|---|
| Architecture | Event-driven | Process-based and threaded models |
| Concurrency | Efficient event-driven handling | Depends on selected MPM |
| Static Files | Highly optimized | Supports efficient static serving |
| Reverse Proxy | Built-in | Available through modules |
| Configuration | Centralized directives and contexts | Directives, modules, and distributed configuration |
| `.htaccess` | Not supported | Supported when enabled |
| Load Balancing | Built-in upstream module | Available through modules |
| Common Use | Reverse proxy and high-concurrency web serving | General-purpose web hosting and application integration |

The appropriate choice depends on application requirements, deployment architecture, and operational preferences.

# 🗁 NGINX Architecture Overview

NGINX uses a master-worker architecture.

The master process manages configuration and worker processes.

Worker processes handle client connections and process requests using an event-driven model.

```mermaid
flowchart TD
    A["NGINX Master Process"] --> B["Worker Process 1"]
    A --> C["Worker Process 2"]
    A --> D["Worker Process 3"]
    A --> E["Worker Process 4"]
    B --> F["Client Connections"]
    C --> G["Client Connections"]
    D --> H["Client Connections"]
    E --> I["Client Connections"]
```

Important components:

| Component | Responsibility |
|---|---|
| Master Process | Reads configuration and manages workers |
| Worker Process | Handles client connections |
| Worker Connections | Determines connection capacity per worker |
| Event Loop | Processes connection events efficiently |
| Modules | Provide web server and proxy functionality |
| Configuration | Defines server behavior and request handling |

# 🗁 NGINX Request Processing

When a client sends an HTTP request, NGINX processes it according to the configured listening sockets, server blocks, locations, and directives.

A simplified request lifecycle:

```mermaid
flowchart TD
    A["Client Request"] --> B["Accept Connection"]
    B --> C["Select Server Block"]
    C --> D["Match Location"]
    D --> E{"Request Type"}
    E -->|"Static"| F["Read Static File"]
    E -->|"Dynamic"| G["Proxy to Backend"]
    F --> H["Build HTTP Response"]
    G --> H
    H --> I["Send Response"]
    I --> J["Connection Handling"]
```

The actual processing flow includes additional phases such as request parsing, access checks, content handling, filtering, and logging.

# 🗁 NGINX Configuration Overview

NGINX configuration is written using directives and contexts.

Common configuration files:

| File | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main configuration |
| `/etc/nginx/conf.d/` | Additional configuration files |
| `/etc/nginx/sites-available/` | Available site configurations on Debian-based layouts |
| `/etc/nginx/sites-enabled/` | Enabled site configurations on Debian-based layouts |
| `/var/log/nginx/access.log` | Access log |
| `/var/log/nginx/error.log` | Error log |
| `/usr/share/nginx/html/` | Common default document root on some distributions |

The exact file layout depends on the operating system and installation package.

# 🗁 NGINX Configuration Contexts

NGINX configuration consists of nested contexts.

Common contexts include:

| Context | Purpose |
|---|---|
| `main` | Global configuration |
| `events` | Connection processing |
| `http` | HTTP server configuration |
| `server` | Virtual server configuration |
| `location` | Request URI matching |
| `upstream` | Backend server groups |

Example:

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    server {
        listen 80;
        server_name example.com;

        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

Directives are valid only in their permitted contexts.

# 🗁 Important NGINX Features

**Performance**

* Event-driven request handling.
* Efficient static file serving.
* Connection reuse.
* Compression.
* HTTP caching.

**Application delivery**

* Reverse proxying.
* Load balancing.
* Virtual hosting.
* HTTP and HTTPS support.
* WebSocket proxying.

**Security**

* SSL/TLS termination.
* Access control.
* Request restrictions.
* Security headers.
* Rate limiting.

**Operations**

* Access logging.
* Error logging.
* Configuration validation.
* Graceful reloads.
* Health monitoring.

# 🗁 Essential NGINX Commands

Check the installed version:

```bash
nginx -v
```

Display build configuration:

```bash
nginx -V
```

Validate configuration:

```bash
sudo nginx -t
```

Display the complete effective configuration:

```bash
sudo nginx -T
```

Start NGINX:

```bash
sudo systemctl start nginx
```

Stop NGINX:

```bash
sudo systemctl stop nginx
```

Restart NGINX:

```bash
sudo systemctl restart nginx
```

Reload configuration:

```bash
sudo systemctl reload nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

# 🗁 NGINX Installation and Management

NGINX can be installed through operating system package managers or official packages.

On Debian-based systems:

```bash
sudo apt update
sudo apt install nginx
```

On Fedora-based systems:

```bash
sudo dnf install nginx
```

Enable NGINX at startup:

```bash
sudo systemctl enable nginx
```

Enable and start it immediately:

```bash
sudo systemctl enable --now nginx
```

Check whether the service is running:

```bash
sudo systemctl is-active nginx
```

# 🗁 Serving a Website

A basic NGINX website requires:

* A document root.
* An index file.
* A server block.
* A listening port.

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

Create the website directory:

```bash
sudo mkdir -p /var/www/example
```

Create an index file:

```bash
echo "<h1>Hello from NGINX</h1>" \
  | sudo tee /var/www/example/index.html
```

After configuring the server block, validate and reload NGINX.

# 🗁 Reverse Proxy Overview

A reverse proxy receives client requests and forwards them to backend application servers.

Example:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

The browser communicates with NGINX rather than directly accessing the backend application.

Advantages include:

* Hiding internal application endpoints.
* Centralized TLS termination.
* Request routing.
* Load balancing.
* Response buffering.
* Caching.
* Centralized access control.

# 🗁 Load Balancing Overview

NGINX can distribute requests across multiple backend servers.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}

server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

Common load-balancing methods include:

* Round Robin.
* Least Connections.
* IP Hash.
* Weighted distribution.

The appropriate method depends on backend capacity, application state, and traffic patterns.

# 🗁 NGINX in a CI/CD Deployment

NGINX is commonly deployed as part of an automated application delivery pipeline.

A typical workflow:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI Pipeline"]
    B --> C["Build Application"]
    C --> D["Run Tests"]
    D --> E["Create Artifact or Image"]
    E --> F["Deploy Application"]
    F --> G["Update NGINX Configuration"]
    G --> H["Validate Configuration"]
    H --> I["Reload NGINX"]
    I --> J["Verify Application"]
```

A deployment pipeline should validate configuration before reloading the production service.

For containerized deployments, NGINX may run as a container or Kubernetes workload.

# 🗁 NGINX in Docker

NGINX is available as an official container image.

Pull the image:

```bash
docker pull nginx
```

Start a container:

```bash
docker run -d \
  --name nginx-web \
  -p 8080:80 \
  nginx
```

Test the server:

```bash
curl http://localhost:8080
```

Inspect container logs:

```bash
docker logs nginx-web
```

Stop the container:

```bash
docker stop nginx-web
```

Remove the container:

```bash
docker rm nginx-web
```

Container deployments commonly use mounted configuration files, persistent log handling, and health checks.

# 🗁 NGINX in Kubernetes

NGINX can operate inside Kubernetes as:

* A standalone web server Deployment.
* A reverse proxy for application workloads.
* A containerized frontend server.
* An Ingress controller implementation.

A simple Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-web

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx-web

  template:
    metadata:
      labels:
        app: nginx-web

    spec:
      containers:
        - name: nginx
          image: nginx:1.28

          ports:
            - containerPort: 80
```

Expose it internally:

```bash
kubectl expose deployment nginx-web \
  --port=80 \
  --target-port=80
```

Inspect the Deployment:

```bash
kubectl get deployments
```

Inspect its Service:

```bash
kubectl get services
```

# 🗁 Learning Roadmap

The NGINX curriculum follows this sequence:

| Order | File | Topic |
|---|---|---|
| 1 | `01-installation.md` | Installation |
| 2 | `02-configuration.md` | Configuration |
| 3 | `03-server-blocks.md` | Server Blocks |
| 4 | `04-reverse-proxy.md` | Reverse Proxy |
| 5 | `05-load-balancing.md` | Load Balancing |
| 6 | `06-static-files.md` | Static Files |
| 7 | `07-ssl-tls.md` | SSL/TLS |
| 8 | `08-caching.md` | Caching |
| 9 | `09-security.md` | Security |
| 10 | `10-logging.md` | Logging |
| 11 | `11-troubleshooting.md` | Troubleshooting |

# 🗁 Recommended Practice Environment

A useful learning environment consists of:

* Linux server or virtual machine.
* NGINX.
* A domain name or local hostname.
* A frontend website.
* A backend application.
* Docker for containerized experiments.
* `curl` for HTTP testing.
* `openssl` for TLS inspection.
* `systemctl` for service management.

A practical local architecture:

```mermaid
flowchart TD
    A["Browser"] --> B["NGINX :80"]
    B --> C["Frontend :3000"]
    B --> D["API :4000"]
    D --> E["Database :5432"]
```

# 🗁 Key Takeaways

* NGINX is a high-performance web server and reverse proxy.
* Its event-driven architecture supports high concurrency.
* Master and worker processes separate management from request handling.
* Configuration is organized into nested contexts.
* Server blocks support multiple websites.
* Reverse proxying connects clients to backend applications.
* Load balancing distributes traffic across backend servers.
* SSL/TLS enables encrypted HTTPS communication.
* Caching reduces repeated backend processing.
* Access and error logs support monitoring and troubleshooting.
* NGINX integrates naturally with Docker, Kubernetes, and CI/CD workflows.

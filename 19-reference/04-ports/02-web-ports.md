# Web Ports

Web ports are network communication endpoints used by web servers, browsers, APIs, reverse proxies, application servers, and development tools.

They allow clients to connect to web services using protocols such as HTTP and HTTPS. Understanding web ports is essential for deploying websites, configuring web servers, managing reverse proxies, troubleshooting connectivity, and securing web applications.

This document covers standard web ports, alternative HTTP and HTTPS ports, development server ports, proxy ports, application server ports, and practical configuration examples.

# 🗁 What Are Web Ports?

A web port identifies the network endpoint through which a web application or server accepts connections.

For example:

```text
http://example.com:80
https://example.com:443
```

| Component | HTTP Example | HTTPS Example |
|---|---|---|
| Scheme | `http` | `https` |
| Hostname | `example.com` | `example.com` |
| Port | `80` | `443` |
| Transport | TCP | TCP, or UDP with HTTP/3 |
| Encryption | No TLS by default | TLS, or QUIC for HTTP/3 |

When the default port is used, browsers normally omit it from the displayed URL.

```text
http://example.com
```

is equivalent to:

```text
http://example.com:80
```

Similarly:

```text
https://example.com
```

is equivalent to:

```text
https://example.com:443
```

# 🗁 Standard Web Ports

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 80 | TCP | HTTP | Standard unencrypted HTTP |
| 443 | TCP | HTTPS | Standard HTTPS over TCP |
| 443 | UDP | HTTP/3 | HTTP over QUIC |
| 8080 | TCP | Alternative HTTP | Common alternative web server port |
| 8443 | TCP | Alternative HTTPS | Common alternative secure web port |

**Important:** Port `443` is used by HTTPS over TCP and by HTTP/3 over QUIC, which uses UDP. HTTP/3 does not use TCP.

# 🗁 HTTP (Port 80)

HTTP stands for Hypertext Transfer Protocol. It is an application-layer protocol used to transfer resources between clients and web servers.

| Property | Value |
|---|---|
| Default port | `80` |
| Transport | TCP |
| Encryption | No TLS by default |
| Common use | Websites, APIs, redirects |
| URL scheme | `http://` |

Example:

```text
http://example.com
```

**Test HTTP connectivity:**

```bash
# Send an HTTP request
curl -I http://example.com

# Test TCP port 80
nc -vz example.com 80

# Inspect the HTTP response
curl -v http://example.com
```

**Nginx HTTP server example:**

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

HTTP traffic is commonly redirected to HTTPS when a website supports secure connections.

# 🗁 HTTPS (Port 443)

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

It provides encryption, server authentication, and message integrity.

| Property | Value |
|---|---|
| Default port | `443` |
| Transport | TCP for HTTP/1.1 and HTTP/2 |
| HTTP/3 transport | UDP using QUIC |
| Encryption | TLS or QUIC's integrated TLS |
| Common use | Secure websites and APIs |
| URL scheme | `https://` |

Example:

```text
https://example.com
```

**Test HTTPS connectivity:**

```bash
# Send an HTTPS request
curl -I https://example.com

# Test TCP port 443
nc -vz example.com 443

# Inspect TLS certificate information
openssl s_client -connect example.com:443 -servername example.com

# Display detailed HTTP and TLS information
curl -v https://example.com
```

**Nginx HTTPS server example:**

```nginx
server {
    listen 443 ssl;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

A valid certificate and corresponding private key must be configured before the server can establish normal HTTPS connections.

# 🗁 HTTP/1.1, HTTP/2, and HTTP/3

Modern websites use different versions of HTTP.

| Protocol | Common Transport | Typical Port | Description |
|---|---|---:|---|
| HTTP/1.1 | TCP | 80 or 443 | Traditional HTTP protocol |
| HTTP/2 | TCP | 443 | Multiplexed HTTP communication |
| HTTP/3 | QUIC over UDP | 443 | HTTP using QUIC transport |

**Protocol relationship:**

```mermaid
flowchart TD
    A[HTTP Application Protocol] --> B[HTTP/1.1]
    A --> C[HTTP/2]
    A --> D[HTTP/3]
    B --> E[TCP]
    C --> E
    D --> F[QUIC]
    E --> G[IP Network]
    F --> H[UDP]
    H --> G
```

HTTP/2 can also operate over cleartext TCP in certain configurations, although HTTPS is the common browser deployment model.

HTTP/3 uses QUIC, which operates over UDP and incorporates TLS 1.3 security.

# 🗁 Alternative HTTP Ports

Alternative HTTP ports are commonly used for development servers, application servers, internal dashboards, and reverse proxies.

| Port | Common Use | Description |
|---:|---|---|
| 3000 | Node.js, React, Next.js | Common application development port |
| 4000 | Express and custom applications | Alternative application server |
| 4200 | Angular CLI | Angular development server |
| 5000 | Flask and other applications | Common Python development port |
| 5173 | Vite | Default Vite development server port |
| 8000 | Django and Python | Common development server port |
| 8080 | Java, Tomcat, proxies | Alternative HTTP server port |
| 8081 | Application servers | Alternative web application port |
| 8888 | Jupyter Notebook | Notebook development interface |
| 9000 | Application services | Common application-specific port |

These are conventions, not mandatory assignments. An application can be configured to use another available port.

# 🗁 Alternative HTTPS Ports

Alternative HTTPS ports are useful when multiple secure web services run on the same host or when infrastructure uses custom listener configurations.

| Port | Common Use | Description |
|---:|---|---|
| 8443 | Application servers | Alternative HTTPS listener |
| 9443 | Internal dashboards | Common custom HTTPS port |
| 10443 | Custom web services | Alternative secure application port |

These ports are not universal defaults. Their use depends on the application and deployment configuration.

# 🗁 Web Development Ports

Frontend and backend development tools often start local HTTP servers on predefined ports.

| Port | Technology | Typical Purpose |
|---:|---|---|
| 3000 | React tooling and Next.js | Development server |
| 3001 | Node.js applications | Alternative development server |
| 4000 | Express.js | Backend API server |
| 4200 | Angular CLI | Angular development server |
| 5000 | Flask | Python development server |
| 5173 | Vite | Frontend development server |
| 8000 | Django | Python development server |
| 8080 | Spring Boot and Tomcat | Java application server |
| 8888 | Jupyter Notebook | Notebook interface |
| 9229 | Node.js Inspector | Debugging interface |

**Check whether a development port is available:**

```bash
# Check port 3000
sudo ss -ltnp | grep ':3000'

# Check port 5173
sudo ss -ltnp | grep ':5173'

# Check port 8000
sudo ss -ltnp | grep ':8000'
```

**Start a Vite development server:**

```bash
npm run dev
```

A typical Vite development server uses:

```text
http://localhost:5173
```

**Start a Django development server:**

```bash
python manage.py runserver
```

The default address is commonly:

```text
http://127.0.0.1:8000
```

# 🗁 Reverse Proxy and Web Server Ports

Reverse proxies receive client requests and forward them to backend applications.

Common web server and reverse proxy software includes Nginx, Apache HTTP Server, Caddy, and HAProxy.

| Port | Common Service | Description |
|---:|---|---|
| 80 | Nginx / Apache | HTTP listener |
| 443 | Nginx / Apache / Caddy | HTTPS listener |
| 8080 | Backend application | Common internal HTTP service |
| 8081 | Backend application | Alternative internal service |
| 8443 | Backend application | Alternative HTTPS service |
| 9000 | PHP-FPM or custom application | Application-specific service; PHP-FPM may use a Unix socket |

**Reverse proxy architecture:**

```mermaid
flowchart TD
    A[Browser or API Client] --> B[Public DNS]
    B --> C[Reverse Proxy]
    C --> D[HTTP or HTTPS Listener]
    D --> E[Backend Application]
    E --> F[Application Logic]
    F --> G[Database or Other Services]
```

**Nginx reverse proxy example:**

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
```

In this example:

* Nginx receives requests on TCP port `80`.
* The backend application listens on port `3000`.
* Nginx forwards requests to the backend.
* Clients communicate with the reverse proxy rather than directly with the application server.

# 🗁 Common Web Application Server Ports

| Port | Application / Platform | Description |
|---:|---|---|
| 80 | Apache HTTP Server | HTTP |
| 443 | Apache HTTP Server | HTTPS |
| 80 | Nginx | HTTP |
| 443 | Nginx | HTTPS |
| 8080 | Apache Tomcat | Common HTTP connector |
| 8443 | Apache Tomcat | Common HTTPS connector |
| 8080 | Jenkins | Common default HTTP interface |
| 3000 | Grafana | Default web interface |
| 8080 | Spring Boot | Common default application port |
| 8000 | Django | Development server |
| 5000 | Flask | Development server |
| 5173 | Vite | Development server |
| 4200 | Angular CLI | Development server |

Application defaults can change between versions and installations.

# 🗁 Web Ports and Localhost

`localhost` refers to the local machine.

The loopback IP addresses are:

| Address | Description |
|---|---|
| `127.0.0.1` | IPv4 loopback |
| `::1` | IPv6 loopback |

Example:

```text
http://localhost:3000
http://127.0.0.1:5173
http://localhost:8000
```

A development server bound to `127.0.0.1` normally accepts connections only through the local loopback interface.

**Binding to all IPv4 interfaces:**

```bash
# Example: Start a Python development server
python3 -m http.server 8000 --bind 0.0.0.0
```

The server can then accept connections through available IPv4 interfaces, subject to firewall and network configuration.

Avoid exposing development servers to untrusted networks without appropriate access controls.

# 🗁 Check Web Server Listening Ports

Linux provides several utilities for checking whether a web server is listening.

**Using `ss`:**

```bash
# Display all listening TCP ports
sudo ss -ltnp

# Check HTTP
sudo ss -ltnp | grep ':80'

# Check HTTPS
sudo ss -ltnp | grep ':443'

# Check development port
sudo ss -ltnp | grep ':3000'
```

**Using `lsof`:**

```bash
# Check port 80
sudo lsof -i :80

# Check port 443
sudo lsof -i :443

# Check port 8080
sudo lsof -i :8080
```

**Using `netstat`:**

```bash
# Display listening TCP services
sudo netstat -tlnp
```

`netstat` may require installing the `net-tools` package.

# 🗁 Test Web Connectivity

**Using curl:**

```bash
# Check HTTP response headers
curl -I http://example.com

# Check HTTPS response headers
curl -I https://example.com

# Display detailed connection information
curl -v https://example.com

# Follow HTTP redirects
curl -L http://example.com

# Display only the HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```

**Using Netcat:**

```bash
# Test HTTP port
nc -vz example.com 80

# Test HTTPS port
nc -vz example.com 443

# Test alternative HTTP port
nc -vz localhost 8080
```

**Using OpenSSL:**

```bash
# Inspect TLS connection
openssl s_client -connect example.com:443 -servername example.com

# Display certificate information
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

**Using Nmap:**

```bash
# Scan standard web ports
nmap -p 80,443 example.com

# Scan alternative web ports
nmap -p 3000,4200,5000,5173,8000,8080,8443 example.com

# Detect services and versions
nmap -sV -p 80,443,8080 example.com
```

Only test systems and networks you are authorized to assess.

# 🗁 Configure Web Ports with UFW

UFW is a commonly used firewall management tool on Ubuntu.

```bash
# Check firewall status
sudo ufw status verbose

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Allow alternative HTTP
sudo ufw allow 8080/tcp

# Allow a development server
sudo ufw allow 5173/tcp

# Allow HTTP and HTTPS together
sudo ufw allow 80,443/tcp

# Delete a rule
sudo ufw delete allow 8080/tcp

# Display numbered rules
sudo ufw status numbered
```

For a development server that should only be accessible from a trusted local network:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 5173 proto tcp
```

Replace the example network range with the actual trusted network.

# 🗁 Configure Web Ports with Firewalld

Firewalld provides zone-based firewall management.

```bash
# Check firewall state
sudo firewall-cmd --state

# Allow HTTP service permanently
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS service permanently
sudo firewall-cmd --permanent --add-service=https

# Allow custom TCP port 8080
sudo firewall-cmd --permanent --add-port=8080/tcp

# Reload firewall configuration
sudo firewall-cmd --reload

# Display active rules
sudo firewall-cmd --list-all
```

# 🗁 Docker Web Port Mapping

Docker containers can expose application ports to the host using port publishing.

Example:

```bash
# Run Nginx and publish host port 8080 to container port 80
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx
```

Port mapping:

```text
Host Port: 8080
     |
     v
Docker Port Mapping
     |
     v
Container Port: 80
     |
     v
Nginx Web Server
```

Access the containerized web server through:

```text
http://localhost:8080
```

**Inspect published ports:**

```bash
# Display running containers and port mappings
docker ps

# Inspect a container's port configuration
docker port web-server

# Inspect detailed network configuration
docker inspect web-server
```

**Bind a published port to localhost only:**

```bash
docker run -d \
  --name private-web \
  -p 127.0.0.1:8080:80 \
  nginx
```

This publishes the container's port on the host loopback address rather than all host interfaces.

# 🗁 Kubernetes Web Service Ports

Kubernetes Services provide stable network access to application workloads.

| Field | Description |
|---|---|
| `port` | Port exposed by the Kubernetes Service |
| `targetPort` | Port where the application listens inside the Pod |
| `nodePort` | Port exposed on cluster nodes for a NodePort Service |
| `containerPort` | Declared container port in a Pod specification |

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

In this configuration:

* The Service exposes port `80`.
* Traffic is forwarded to port `8080` on matching Pods.
* The Service is accessible within the cluster.

Example NodePort Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

The NodePort range is commonly `30000–32767` by default, although cluster configuration can change it.

# 🗁 HTTP to HTTPS Redirection

Web servers commonly redirect HTTP requests to HTTPS to encourage encrypted communication.

**Nginx example:**

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    return 301 https://$host$request_uri;
}
```

The browser receives a permanent redirect and can reconnect using HTTPS.

**Apache example:**

```apache
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    Redirect permanent / https://example.com/
</VirtualHost>
```

The HTTPS virtual host must also be configured separately with a valid certificate.

# 🗁 Common Web Port Troubleshooting

| Problem | Possible Cause | Recommended Investigation |
|---|---|---|
| Website does not load | Server unavailable or DNS problem | Check DNS and server connectivity |
| Connection refused | No application listening on destination port | Inspect `ss -ltnp` |
| Connection timed out | Firewall or routing issue | Check firewall and network path |
| HTTP works but HTTPS fails | TLS configuration or certificate issue | Inspect TLS handshake and server logs |
| HTTPS works but HTTP fails | Port 80 is not listening or blocked | Check HTTP listener and firewall |
| Port 8080 already in use | Another process owns the port | Inspect with `sudo lsof -i :8080` |
| Local application works but remote access fails | Application bound to loopback | Check the bind address |
| Browser shows certificate warning | Invalid, expired, or mismatched certificate | Inspect certificate details |
| Reverse proxy returns 502 | Backend unavailable or incorrect proxy configuration | Check backend health and proxy logs |
| Reverse proxy returns 504 | Backend response timeout | Inspect backend performance and proxy timeout settings |
| Docker application is inaccessible | Incorrect port mapping or binding | Inspect `docker ps` and `docker port` |
| Kubernetes Service is inaccessible | Selector, endpoints, or port mismatch | Inspect Service and EndpointSlices |

# 🗁 Web Port Security Best Practices

* Use HTTPS for production websites and APIs.
* Configure TLS with trusted certificates.
* Disable obsolete TLS versions and weak cipher configurations.
* Redirect HTTP traffic to HTTPS where appropriate.
* Expose only necessary public web ports.
* Restrict internal application ports to trusted networks.
* Avoid exposing development servers directly to the internet.
* Bind private development services to `127.0.0.1` when remote access is unnecessary.
* Protect administrative dashboards with authentication and network restrictions.
* Keep Nginx, Apache, application servers, and dependencies updated.
* Use reverse proxies to centralize TLS termination and request handling.
* Avoid exposing Docker and Kubernetes management interfaces publicly.
* Monitor access logs, error logs, and unexpected listening ports.
* Use rate limiting and appropriate request filtering for public-facing services.

# 🗁 Quick Reference

| Port | Protocol | Common Service |
|---:|---|---|
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 443 | UDP | HTTP/3 over QUIC |
| 3000 | TCP | Node.js / React / Next.js |
| 3001 | TCP | Alternative development server |
| 4000 | TCP | Express.js |
| 4200 | TCP | Angular CLI |
| 5000 | TCP | Flask |
| 5173 | TCP | Vite |
| 8000 | TCP | Django / Python |
| 8080 | TCP | Alternative HTTP / Tomcat |
| 8081 | TCP | Alternative HTTP |
| 8443 | TCP | Alternative HTTPS |
| 8888 | TCP | Jupyter Notebook |
| 9000 | TCP | Application-specific service |
| 9229 | TCP | Node.js Inspector |
| 9443 | TCP | Custom HTTPS service |

# 🗁 Related Topics

* [Network Ports Reference](./README.md)
* [Common Network Ports](./01-common-ports.md)
* [Database Ports](./03-database-ports.md)
* [SSH and Remote Access Ports](./04-ssh-and-remote-access.md)
* [Mail Ports](./05-mail-ports.md)
* [File Sharing Ports](./06-file-sharing-ports.md)
* [Container and Orchestration Ports](./07-container-and-orchestration-ports.md)
* [Monitoring Ports](./08-monitoring-ports.md)
* [Development Ports](./09-development-ports.md)

# 🗁 References

* [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9112 – HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
* [RFC 9113 – HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [RFC 9114 – HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
* [RFC 9000 – QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
* [Docker Documentation](https://docs.docker.com/)
* [Kubernetes Services Documentation](https://kubernetes.io/docs/concepts/services-networking/service/)

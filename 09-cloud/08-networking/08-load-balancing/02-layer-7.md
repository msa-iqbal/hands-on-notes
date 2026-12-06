# Layer 7 Load Balancing

Layer 7 load balancing distributes application traffic using information available at the application layer of the OSI model.

Unlike Layer 4 load balancing, which primarily uses IP addresses, ports, and transport protocols, Layer 7 load balancing can inspect application-level information to make routing decisions.

For HTTP and HTTPS applications, this information can include:

* Hostnames.
* URL paths.
* HTTP methods.
* HTTP headers.
* Cookies.
* Query parameters.
* Request content types.
* TLS-related information, depending on the termination architecture.

Layer 7 load balancing is commonly used for web applications, REST APIs, microservices, SaaS platforms, and distributed application architectures.

# 🗁 What Is Layer 7 Load Balancing?

A Layer 7 load balancer receives application requests and selects an appropriate backend based on configured application-level rules.

For example, an application may use one public hostname for multiple services:

```mermaid
flowchart TD
    C[Client] --> LB[Layer 7 Load Balancer]
    LB -->|/api/*| API[API Backend]
    LB -->|/admin/*| ADMIN[Admin Backend]
    LB -->|/products/*| PRODUCT[Product Backend]
    LB -->|Other paths| WEB[Web Backend]
```

The load balancer examines the HTTP request and routes it to the appropriate backend.

This allows multiple applications to share a frontend IP address or hostname while maintaining separate backend services.

# 🗁 How Layer 7 Load Balancing Works

A typical Layer 7 load balancing process follows these steps:

1. A client sends an HTTP or HTTPS request.
2. The request reaches the load balancer.
3. The load balancer terminates TLS when configured to do so.
4. It examines the HTTP request information.
5. Routing rules determine the appropriate backend.
6. The load balancer forwards the request.
7. The backend processes the request and returns a response.
8. The load balancer sends the response to the client.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Layer 7 Load Balancer
    participant API as API Backend
    participant WEB as Web Backend

    C->>LB: GET /api/users
    LB->>LB: Inspect hostname and path
    LB->>API: Forward request
    API-->>LB: JSON response
    LB-->>C: HTTP response

    C->>LB: GET /products
    LB->>LB: Evaluate routing rules
    LB->>WEB: Forward request
    WEB-->>LB: HTML response
    LB-->>C: HTTP response
```

The load balancer can make a different backend selection for each HTTP request, even when requests share a client-side connection.

This is especially useful for HTTP/2, where multiple HTTP requests can be multiplexed over a single TCP connection.

# 🗁 Layer 7 Routing Components

Layer 7 load balancing uses several application-level request attributes.

**Hostname-Based Routing**

Routes requests according to the requested hostname.

Example:

| Hostname | Backend |
|---|---|
| `api.example.com` | API service |
| `admin.example.com` | Admin service |
| `shop.example.com` | E-commerce service |

The load balancer examines the HTTP `Host` header or the corresponding authority information in HTTP/2 and HTTP/3.

**Path-Based Routing**

Routes requests according to URL paths.

Example:

| Request path | Backend |
|---|---|
| `/api/*` | API backend |
| `/admin/*` | Admin backend |
| `/images/*` | Image service |
| `/checkout/*` | Checkout service |

**HTTP Method-Based Routing**

Routes requests according to HTTP methods.

Examples:

* `GET` for read operations.
* `POST` for creating resources.
* `PUT` for replacing resources.
* `PATCH` for partial updates.
* `DELETE` for deleting resources.

Method-based routing should be designed carefully because different operations on the same resource commonly belong to the same backend service.

**Header-Based Routing**

Routes requests using HTTP headers.

Example:

```http
X-Application-Version: v2
```

A routing rule can send requests with this header to a newer application version.

Other useful headers include:

* `Accept`.
* `Content-Type`.
* `Authorization`.
* Custom application headers.

**Cookie-Based Routing**

A load balancer can use cookies to maintain session affinity or select a backend.

Example:

```http
Cookie: SESSION_ID=abc123
```

Cookie-based affinity is useful for applications that require a client to remain associated with a backend, although external session storage is generally more scalable.

# 🗁 Reverse Proxy Architecture

Many Layer 7 load balancers operate as reverse proxies.

A reverse proxy receives client requests and forwards them to backend servers.

```mermaid
flowchart LR
    C[Internet Clients] --> RP[Reverse Proxy / Load Balancer]
    RP --> APP1[Application Server 1]
    RP --> APP2[Application Server 2]
    RP --> APP3[Application Server 3]
```

The client communicates with the reverse proxy rather than directly connecting to the application servers.

Benefits include:

* Centralized traffic routing.
* TLS termination.
* Backend isolation.
* Request filtering.
* Application-level health checks.
* Access logging.
* Compression.
* Centralized security policies.
* Multiple application hosting.

A reverse proxy can provide additional capabilities beyond load balancing, depending on its configuration.

# 🗁 TLS Termination and HTTPS

Layer 7 load balancers commonly support TLS termination.

TLS termination means that encrypted client traffic is decrypted at the load balancer before being forwarded to the backend.

```mermaid
flowchart LR
    C[HTTPS Client] -->|Encrypted HTTPS| LB[TLS Terminating Load Balancer]
    LB -->|HTTP or HTTPS| B[Backend Server]
```

The load balancer can inspect HTTP information after decrypting the request.

Common TLS responsibilities include:

* Managing certificates.
* Negotiating TLS connections.
* Selecting certificates using SNI.
* Enforcing minimum TLS versions.
* Supporting approved cipher suites.
* Redirecting HTTP to HTTPS.
* Renewing certificates.

**TLS Re-encryption**

For additional protection, the load balancer can establish a separate encrypted connection to the backend.

```mermaid
flowchart LR
    C[Client] -->|HTTPS| LB[Load Balancer]
    LB -->|HTTPS| B[Backend]
```

This architecture protects traffic across both network segments.

The backend certificate should be validated where supported and configured. Encryption without certificate verification does not provide equivalent server authentication.

**TLS Passthrough**

In TLS passthrough, the load balancer forwards encrypted TLS traffic without terminating the client TLS session.

This preserves end-to-end TLS between the client and backend, but prevents ordinary HTTP path and header inspection at the load balancer.

A passthrough design therefore cannot use normal decrypted HTTP request attributes for routing.

# 🗁 Layer 7 Load Balancing Algorithms

Layer 7 load balancers can use multiple algorithms to distribute requests.

**Round Robin**

Requests are distributed sequentially across available backends.

```text
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A
```

**Weighted Round Robin**

Backends receive different proportions of traffic based on configured weights.

Example:

| Backend | Weight |
|---|---:|
| Server A | 50 |
| Server B | 30 |
| Server C | 20 |

This is useful when servers have different capacities.

**Least Connections**

Requests or new backend connections are assigned according to the current connection load.

The exact interpretation depends on the load balancer. Some implementations track active connections, while others use different request or workload measurements.

**Least Response Time**

Traffic is directed toward backends with favorable response-time and connection-load characteristics.

This can help distribute requests when backend performance differs, provided the implementation has suitable measurements.

**IP Hash**

The client's IP address is used to select a backend.

This can provide affinity but may cause uneven distribution when many clients share the same public IP.

**Consistent Hashing**

A hash of a selected request attribute is used to map traffic to backends.

Possible hash inputs include:

* Client IP.
* Session identifier.
* Request URI.
* Application-specific keys.

Consistent hashing can reduce reassignment when backend membership changes.

# 🗁 Session Persistence

Session persistence, also called session affinity or sticky sessions, attempts to send related requests to the same backend.

Example:

```text
Client A → Server 1
Client A → Server 1
Client A → Server 1

Client B → Server 2
Client B → Server 2
```

Two common approaches are:

**Cookie-Based Affinity**

The load balancer uses a cookie to associate a client with a backend.

Some load balancers generate their own affinity cookie, while others use an existing application cookie.

**Source IP Affinity**

The load balancer uses the source IP address to select a backend.

This approach can be problematic when users share NAT addresses or change networks.

Session affinity should not replace proper distributed session management.

For scalable applications, consider storing session state in:

* Redis.
* Distributed databases.
* Shared session stores.
* Signed client-side tokens where appropriate.

# 🗁 Health Checks and Backend Monitoring

Layer 7 load balancers can use application-aware health checks.

For example, an HTTP health check may request:

```http
GET /health HTTP/1.1
Host: api.example.com
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "healthy"
}
```

Health checks can validate:

* HTTP response status.
* Expected response content.
* Backend response time.
* Application readiness.
* Service availability.

It is useful to distinguish between liveness and readiness.

**Liveness Check**

Determines whether the application process is running and should continue operating.

**Readiness Check**

Determines whether the application is ready to receive production traffic.

A running process may not be ready to serve requests if it is waiting for database connectivity, cache initialization, or other dependencies.

Health checks should avoid expensive operations that unnecessarily overload the application.

# 🗁 Layer 7 Load Balancing in AWS

AWS provides application-aware load balancing through the Application Load Balancer (ALB).

<text>AWS documentation: <Link url="https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html" title="Application Load Balancers"/></text>

An ALB operates at Layer 7 and supports HTTP and HTTPS traffic.

Important features include:

* Host-based routing.
* Path-based routing.
* HTTP header-based routing.
* Query-string routing.
* HTTP method-based routing.
* Redirect actions.
* Fixed-response actions.
* Target groups.
* Health checks.
* TLS termination.
* WebSocket support.
* HTTP/2 support.
* Integration with AWS WAF.

**Example AWS ALB Architecture**

```mermaid
flowchart TD
    C[Clients] --> ALB[Application Load Balancer]
    ALB -->|/api/*| API[API Target Group]
    ALB -->|/admin/*| ADMIN[Admin Target Group]
    ALB -->|/shop/*| SHOP[Shop Target Group]
```

**Create an Application Load Balancer**

Create the ALB:

```bash
aws elbv2 create-load-balancer \
  --name application-alb \
  --type application \
  --scheme internet-facing \
  --subnets subnet-aaaa1111 subnet-bbbb2222 \
  --security-groups sg-12345678
```

Create an API target group:

```bash
aws elbv2 create-target-group \
  --name api-targets \
  --protocol HTTP \
  --port 8080 \
  --vpc-id vpc-12345678 \
  --health-check-protocol HTTP \
  --health-check-path /health
```

Register backend instances:

```bash
aws elbv2 register-targets \
  --target-group-arn TARGET_GROUP_ARN \
  --targets Id=i-11111111111111111 Id=i-22222222222222222
```

Create an HTTP listener:

```bash
aws elbv2 create-listener \
  --load-balancer-arn LOAD_BALANCER_ARN \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=TARGET_GROUP_ARN
```

Create a path-based routing rule:

```bash
aws elbv2 create-rule \
  --listener-arn LISTENER_ARN \
  --priority 10 \
  --conditions Field=path-pattern,Values='/api/*' \
  --actions Type=forward,TargetGroupArn=API_TARGET_GROUP_ARN
```

Check target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn API_TARGET_GROUP_ARN
```

Production HTTPS listeners should use an appropriate certificate from AWS Certificate Manager or another supported certificate source.

# 🗁 Layer 7 Load Balancing in Microsoft Azure

Azure provides Layer 7 load balancing through Azure Application Gateway.

<text>Azure documentation: <Link url="https://learn.microsoft.com/en-us/azure/application-gateway/overview" title="Azure Application Gateway overview"/></text>

Application Gateway is a web traffic load balancer and reverse proxy.

Important features include:

* HTTP and HTTPS routing.
* Host-based routing.
* Path-based routing.
* TLS termination.
* Backend health probes.
* Cookie-based affinity.
* WebSocket support.
* URL redirection.
* Rewrite rules.
* Web application firewall integration through supported SKUs.

**Application Gateway Architecture**

```mermaid
flowchart TD
    C[Internet Clients] --> AGW[Azure Application Gateway]
    AGW -->|/api/*| API[API Backend Pool]
    AGW -->|/admin/*| ADMIN[Admin Backend Pool]
    AGW -->|/web/*| WEB[Web Backend Pool]
```

**Create an Application Gateway**

Create a public IP:

```bash
az network public-ip create \
  --resource-group myResourceGroup \
  --name appGatewayPublicIP \
  --sku Standard \
  --allocation-method Static
```

Create an Application Gateway:

```bash
az network application-gateway create \
  --name myApplicationGateway \
  --location eastus \
  --resource-group myResourceGroup \
  --capacity 2 \
  --sku Standard_v2 \
  --public-ip-address appGatewayPublicIP \
  --vnet-name myVNet \
  --subnet appGatewaySubnet \
  --servers 10.0.2.4 10.0.2.5
```

The gateway requires a dedicated subnet and valid network configuration. Backend pools, listeners, routing rules, probes, and TLS settings should be configured to match the application design.

# 🗁 Layer 7 Load Balancing in Google Cloud

Google Cloud provides application-aware load balancing through its Application Load Balancers.

<text>Google Cloud documentation: <Link url="https://cloud.google.com/load-balancing/docs/https" title="Application Load Balancers"/></text>

Depending on the required scope and architecture, Google Cloud offers different Application Load Balancer configurations.

Common capabilities include:

* HTTP and HTTPS routing.
* Host-based routing.
* Path-based routing.
* URL maps.
* TLS termination.
* Backend services.
* Health checks.
* Global or regional deployment options, depending on product type.
* Integration with Cloud CDN and Cloud Armor where supported.

**Google Cloud Application Load Balancer Architecture**

```mermaid
flowchart TD
    C[Internet Clients] --> LB[Application Load Balancer]
    LB --> URL[URL Map]
    URL -->|/api/*| API[API Backend Service]
    URL -->|/admin/*| ADMIN[Admin Backend Service]
    URL -->|/web/*| WEB[Web Backend Service]
```

A URL map defines how incoming requests are routed to backend services.

Example URL routing:

| Hostname | Path | Backend |
|---|---|---|
| `example.com` | `/api/*` | API service |
| `example.com` | `/admin/*` | Admin service |
| `example.com` | `/web/*` | Web service |

The exact backend types and supported routing features depend on the selected Application Load Balancer configuration.

# 🗁 Layer 7 Load Balancing with NGINX

NGINX is widely used as a reverse proxy and Layer 7 load balancer.

It can distribute HTTP requests across multiple backend servers.

**Install NGINX**

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install nginx -y
```

**Configure the Upstream Backend Pool**

Edit the configuration:

```bash
sudo nano /etc/nginx/conf.d/load-balancer.conf
```

Add:

```nginx
upstream application_backend {
    least_conn;

    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
    server 10.0.1.12:8080;
}
```

**Configure the Reverse Proxy**

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://application_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Validate and Reload**

```bash
sudo nginx -t

sudo systemctl reload nginx
```

**Test the Load Balancer**

```bash
curl -i http://example.com/
```

The `least_conn` directive selects an upstream server based on the number of active connections.

NGINX Open Source supports passive health checks for upstream servers. Active health-check capabilities and other advanced features depend on the NGINX edition or additional components.

# 🗁 Layer 7 Load Balancing with HAProxy

HAProxy supports HTTP-aware routing and advanced traffic distribution.

Example configuration:

```haproxy
frontend web_frontend
    bind *:80
    mode http

    acl api_path path_beg /api/
    acl admin_path path_beg /admin/

    use_backend api_backend if api_path
    use_backend admin_backend if admin_path

    default_backend web_backend

backend api_backend
    mode http
    balance roundrobin

    option httpchk GET /health

    server api1 10.0.1.10:8080 check
    server api2 10.0.1.11:8080 check

backend admin_backend
    mode http
    balance leastconn

    server admin1 10.0.2.10:8080 check
    server admin2 10.0.2.11:8080 check

backend web_backend
    mode http
    balance roundrobin

    server web1 10.0.3.10:8080 check
    server web2 10.0.3.11:8080 check
```

Validate the configuration:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Restart the service:

```bash
sudo systemctl restart haproxy
```

Test the routes:

```bash
curl -i http://LOAD_BALANCER_IP/api/users

curl -i http://LOAD_BALANCER_IP/admin/

curl -i http://LOAD_BALANCER_IP/
```

Each path should be routed to its configured backend.

# 🗁 Microservices and API Gateway Integration

Layer 7 load balancing is particularly useful in microservices architectures.

Different application services can share a public entry point.

```mermaid
flowchart TD
    C[Clients] --> LB[Layer 7 Load Balancer]
    LB --> GW[API Gateway]

    GW --> AUTH[Authentication Service]
    GW --> USER[User Service]
    GW --> ORDER[Order Service]
    GW --> PAYMENT[Payment Service]
    GW --> PRODUCT[Product Service]
```

The load balancer and API gateway have related but distinct responsibilities.

**Load Balancer**

Typically handles:

* Traffic distribution.
* Backend health checks.
* TLS termination.
* Host and path routing.
* Connection management.

**API Gateway**

Typically handles:

* API authentication and authorization.
* API keys.
* Rate limiting.
* Request transformation.
* API version management.
* Request validation.
* API-specific policies.

Some managed products combine these capabilities, but the concepts should remain distinct when designing an architecture.

# 🗁 Canary Deployments and Traffic Splitting

Layer 7 load balancing can support controlled traffic distribution between application versions.

For example, a new application version can receive a small percentage of production traffic.

```mermaid
flowchart TD
    C[Production Clients] --> LB[Layer 7 Load Balancer]
    LB -->|90%| V1[Application Version 1]
    LB -->|10%| V2[Application Version 2]
```

This allows teams to observe the behavior of a new version before increasing its traffic.

Common deployment strategies include:

**Canary Deployment**

Gradually introduces a new version to a small portion of users.

**Blue-Green Deployment**

Maintains two environments and switches traffic from the old environment to the new environment.

**Weighted Traffic Splitting**

Distributes requests according to configured backend weights.

These strategies require compatible application versions, observability, and a rollback process.

# 🗁 Web Application Firewall Integration

A Web Application Firewall (WAF) protects web applications by evaluating HTTP requests against security rules.

A WAF can help detect or block:

* SQL injection attempts.
* Cross-site scripting patterns.
* Malicious request payloads.
* Suspicious HTTP methods.
* Known attack signatures.
* Requests that violate configured policies.

Example architecture:

```mermaid
flowchart TD
    C[Internet Clients] --> WAF[Web Application Firewall]
    WAF --> LB[Layer 7 Load Balancer]
    LB --> APP1[Application Server 1]
    LB --> APP2[Application Server 2]
```

The WAF can be integrated with the load balancer or deployed as a separate service.

A WAF is not a replacement for application input validation, authentication, authorization, or secure coding practices.

# 🗁 Performance Optimization

Layer 7 load balancing introduces application-level processing, so configuration and capacity planning are important.

Useful optimization techniques include:

**Connection Reuse**

Reuse backend connections where supported to reduce connection establishment overhead.

**Compression**

Compress suitable HTTP responses to reduce network transfer size.

**HTTP/2**

Use HTTP/2 where supported and appropriate for the client and backend architecture.

**Caching**

Cache suitable static or reusable responses using an integrated CDN or caching layer.

**Request Timeouts**

Configure connection and request timeouts according to application behavior.

**Backend Capacity Planning**

Monitor CPU, memory, connection pools, and application latency.

**Keep-Alive Configuration**

Use appropriate client and backend keep-alive settings to reduce unnecessary connection creation.

**Avoid Excessive Routing Rules**

Keep routing policies understandable and efficient.

# 🗁 Monitoring and Observability

Layer 7 load balancing should be monitored using application and infrastructure metrics.

Important metrics include:

| Metric | Description |
|---|---|
| Request count | Total requests processed |
| Request rate | Requests per second |
| Response latency | Time taken to respond |
| HTTP 4xx errors | Client-side request errors |
| HTTP 5xx errors | Server-side processing errors |
| Backend health | Availability of backend services |
| Active connections | Current active connections |
| TLS handshake errors | Failed TLS negotiations |
| Bytes processed | Incoming and outgoing traffic |
| Request distribution | Traffic handled by each backend |

Useful observability practices include:

* Centralized access logs.
* Structured application logs.
* Distributed tracing.
* Correlation IDs.
* Backend response-time monitoring.
* Alerting on error-rate increases.
* Synthetic HTTP checks.

A request correlation ID can help trace a request across multiple services.

Example:

```http
X-Request-ID: 7f3a9c2d
```

The same identifier should be propagated through the application when appropriate.

# 🗁 Common Problems and Troubleshooting

**HTTP 502 Bad Gateway**

Possible causes:

* Backend server is unavailable.
* Backend connection is refused.
* Incorrect backend port.
* Backend returns an invalid response.
* TLS configuration mismatch.
* Reverse proxy cannot communicate with the application.

Troubleshooting:

```bash
curl -v http://BACKEND_IP:8080/health

nc -vz BACKEND_IP 8080

sudo systemctl status nginx
```

Inspect the load balancer's backend health and error logs.

**HTTP 503 Service Unavailable**

Possible causes:

* No healthy backend servers.
* All backends are overloaded.
* Health checks are failing.
* Backend pool configuration is incorrect.
* Deployment temporarily removed all available instances.

Check backend health and application readiness.

**HTTP 504 Gateway Timeout**

Possible causes:

* Backend processing takes too long.
* Database queries are slow.
* Network connectivity is unstable.
* Upstream timeout is too short.
* Backend connection pools are exhausted.

Inspect application latency and dependency performance before increasing timeouts.

**Incorrect Backend Routing**

Possible causes:

* Path rules have incorrect priority.
* Hostname does not match.
* URL rewrite rules are incorrect.
* Default backend is configured incorrectly.
* HTTP headers are not forwarded as expected.

Use verbose HTTP requests:

```bash
curl -v \
  -H "Host: api.example.com" \
  http://LOAD_BALANCER_IP/api/users
```

**HTTPS Certificate Errors**

Possible causes:

* Certificate hostname mismatch.
* Expired certificate.
* Missing intermediate certificate.
* Incorrect SNI configuration.
* Unsupported TLS version or cipher suite.

Inspect the certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

**Session Problems**

Possible causes:

* Backend-local session storage.
* Incorrect cookie affinity configuration.
* Cookie domain or path mismatch.
* Client changes source IP.
* Backend pool membership changes.

Prefer centralized session storage where possible.

# 🗁 Practical Lab: Build a Layer 7 Load Balancer

**Objective**

Configure NGINX as a reverse proxy with path-based routing to separate application backends.

**Architecture**

```mermaid
flowchart TD
    C[Client] --> N[NGINX Layer 7 Load Balancer]
    N -->|/api/*| API[API Backend]
    N -->|/web/*| WEB[Web Backend]
```

**Step 1: Prepare Backend Services**

Create two backend services using Python's built-in HTTP server.

On Backend 1:

```bash
mkdir -p ~/api-backend

echo "Response from API Backend" \
  > ~/api-backend/index.html

cd ~/api-backend

python3 -m http.server 8081
```

On Backend 2:

```bash
mkdir -p ~/web-backend

echo "Response from Web Backend" \
  > ~/web-backend/index.html

cd ~/web-backend

python3 -m http.server 8082
```

These development servers are suitable for a controlled lab, not production deployment.

**Step 2: Install NGINX**

On the load balancer machine:

```bash
sudo apt update

sudo apt install nginx -y
```

**Step 3: Configure Path-Based Routing**

Create a configuration file:

```bash
sudo nano /etc/nginx/conf.d/application.conf
```

Add:

```nginx
server {
    listen 80;
    server_name example.local;

    location /api/ {
        proxy_pass http://API_BACKEND_IP:8081/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /web/ {
        proxy_pass http://WEB_BACKEND_IP:8082/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Replace the backend placeholders with reachable backend IP addresses.

The trailing slash in each `proxy_pass` URL means NGINX replaces the matching location prefix when forwarding the request.

**Step 4: Validate the Configuration**

```bash
sudo nginx -t
```

**Step 5: Reload NGINX**

```bash
sudo systemctl reload nginx
```

**Step 6: Test API Routing**

```bash
curl -i http://LOAD_BALANCER_IP/api/
```

Expected response:

```text
Response from API Backend
```

**Step 7: Test Web Routing**

```bash
curl -i http://LOAD_BALANCER_IP/web/
```

Expected response:

```text
Response from Web Backend
```

**Step 8: Inspect Logs**

```bash
sudo tail -f /var/log/nginx/access.log

sudo tail -f /var/log/nginx/error.log
```

**Step 9: Test Backend Failure**

Stop the API backend and send another request:

```bash
curl -i http://LOAD_BALANCER_IP/api/
```

Observe the proxy error.

This basic lab demonstrates routing, but it does not yet implement active backend health checks or automatic failover. Those require additional configuration or a load balancer with the relevant health-check capabilities.

# 🗁 Best Practices

* Use HTTPS for public application traffic.
* Manage certificates through a centralized and automated process.
* Use host-based and path-based routing where appropriate.
* Configure backend readiness checks.
* Keep backend services private whenever possible.
* Apply least-privilege network access rules.
* Use WAF protection for internet-facing applications where appropriate.
* Monitor HTTP 4xx and 5xx responses.
* Track backend latency and request distribution.
* Use distributed tracing for multi-service applications.
* Avoid depending on sticky sessions for application correctness.
* Use external session storage for horizontally scaled services.
* Configure timeouts according to actual application behavior.
* Validate backend TLS certificates when using HTTPS to backends.
* Test canary deployments and rollback procedures.
* Automate configuration and infrastructure management.

# 🗁 Knowledge Check

1. Which OSI layer does Layer 7 load balancing operate at?
2. What is the main difference between Layer 4 and Layer 7 load balancing?
3. How does hostname-based routing work?
4. What is path-based routing?
5. What is the purpose of TLS termination?
6. What is TLS re-encryption?
7. Why does TLS passthrough limit HTTP path inspection?
8. What is the difference between a reverse proxy and a forward proxy?
9. What is session persistence?
10. What is the difference between liveness and readiness checks?
11. Which AWS service provides application-layer load balancing?
12. Which Azure service provides HTTP and HTTPS application routing?
13. What is a URL map in Google Cloud?
14. How can a WAF protect an application?
15. What causes HTTP 502, 503, and 504 responses?
16. What is the purpose of canary deployment?
17. How does an API gateway differ from a load balancer?
18. Why should distributed applications avoid depending on backend-local session state?

# 🗁 Summary

Layer 7 load balancing distributes application traffic using HTTP and other application-level information.

Its capabilities include:

* Hostname-based routing.
* Path-based routing.
* Header and cookie-based routing.
* TLS termination.
* Application-aware health checks.
* Session affinity.
* Reverse proxy functionality.
* Canary traffic distribution.
* WAF integration.
* Application-level monitoring.

AWS Application Load Balancer, Azure Application Gateway, Google Cloud Application Load Balancers, NGINX, and HAProxy are common solutions.

Layer 7 load balancing is especially useful when applications require intelligent request routing, centralized TLS management, and flexible traffic distribution across multiple backend services.

# Layer 7 Load Balancing

Layer 7 load balancing operates at the application layer of the OSI model. It distributes incoming application traffic using information contained in application protocols, such as HTTP and HTTPS.

Unlike Layer 4 load balancing, which primarily uses IP addresses, ports, and transport protocols, Layer 7 load balancing can inspect application-level information to make routing decisions.

It can route requests based on:

* Hostnames.
* URL paths.
* HTTP methods.
* HTTP headers.
* Cookies.
* Query parameters.
* Application content, where supported.

Layer 7 load balancing is widely used in modern web applications, microservices architectures, API platforms, and cloud-native environments.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain Layer 7 load balancing.
* Understand HTTP-aware traffic distribution.
* Configure host-based and path-based routing.
* Understand reverse proxy architecture.
* Explain TLS termination and re-encryption.
* Understand session persistence.
* Configure application-level health checks.
* Compare Layer 4 and Layer 7 load balancing.
* Understand Layer 7 load balancing in major cloud platforms.
* Configure a basic Layer 7 load balancer using Nginx.

# 🗁 What Is Layer 7 Load Balancing?

Layer 7 load balancing operates at the application layer and understands the protocols it processes.

For HTTP applications, it can inspect the request before selecting a backend server.

Consider the following HTTP request:

```http
GET /api/users HTTP/1.1
Host: api.example.com
Accept: application/json
User-Agent: Mozilla/5.0
```

A Layer 7 load balancer can use the hostname and URL path to select a backend.

For example:

```text
api.example.com/users
    -> User API backend

shop.example.com/products
    -> Product application backend

admin.example.com/dashboard
    -> Admin application backend
```

This allows multiple applications to share the same public IP address and listener.

# 🗁 How Layer 7 Load Balancing Works

A Layer 7 load balancer receives an application request, examines its supported attributes, applies routing rules, and forwards it to an appropriate backend.

```mermaid
flowchart TD
    A["Client HTTP or HTTPS Request"] --> B["Layer 7 Load Balancer"]
    B --> C["Terminate or Process TLS"]
    C --> D["Inspect Application Request"]
    D --> E{"Evaluate Routing Rules"}
    E -->|"Host: api.example.com"| F["API Backend"]
    E -->|"Path: /products"| G["Product Backend"]
    E -->|"Path: /admin"| H["Admin Backend"]
    F --> I["Response"]
    G --> I
    H --> I
    I --> B
    B --> A
```

The typical processing sequence is:

1. A client sends an HTTP or HTTPS request.
2. The load balancer receives the request.
3. If HTTPS is used, TLS is processed according to the configured architecture.
4. The load balancer examines supported HTTP attributes.
5. Routing rules determine the backend.
6. The request is forwarded to the selected backend.
7. The backend processes the request.
8. The response is returned through the configured traffic path.

# 🗁 HTTP Request Components

Understanding HTTP request components is essential for Layer 7 routing.

Example:

```http
GET /api/v1/products?id=100 HTTP/1.1
Host: api.example.com
Authorization: Bearer TOKEN
Accept: application/json
User-Agent: Mozilla/5.0
```

Important components:

| Component | Example | Purpose |
|---|---|---|
| Method | GET | Identifies the requested operation |
| Path | /api/v1/products | Identifies the resource path |
| Query String | id=100 | Provides request parameters |
| Host | api.example.com | Identifies the requested hostname |
| Authorization | Bearer TOKEN | Carries authentication credentials |
| Accept | application/json | Describes acceptable response formats |
| User-Agent | Mozilla/5.0 | Identifies the client software |

A load balancer can use selected request attributes for routing and policy enforcement.

It should not automatically be treated as an application authorization system. Authentication and authorization responsibilities must be designed explicitly.

# 🗁 Host-Based Routing

Host-based routing selects a backend according to the HTTP hostname.

For example:

| Hostname | Backend |
|---|---|
| api.example.com | API service |
| shop.example.com | E-commerce service |
| admin.example.com | Administration service |
| docs.example.com | Documentation service |

Architecture:

```mermaid
flowchart TD
    A["Client Requests"] --> B["Layer 7 Load Balancer"]
    B --> C{"Hostname"}
    C -->|"api.example.com"| D["API Service"]
    C -->|"shop.example.com"| E["E-commerce Service"]
    C -->|"admin.example.com"| F["Admin Service"]
    C -->|"docs.example.com"| G["Documentation Service"]
```

Host-based routing allows several applications to share a public IP address and HTTPS listener.

The DNS records for the hostnames must resolve to the appropriate load balancer endpoint.

# 🗁 Path-Based Routing

Path-based routing selects a backend according to the requested URL path.

Example:

| URL Path | Backend |
|---|---|
| /api/* | API service |
| /images/* | Image service |
| /products/* | Product service |
| /admin/* | Admin service |
| /auth/* | Authentication service |

Architecture:

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Layer 7 Load Balancer"]
    B --> C{"URL Path"}
    C -->|"/api/*"| D["API Backend"]
    C -->|"/images/*"| E["Image Backend"]
    C -->|"/products/*"| F["Product Backend"]
    C -->|"/admin/*"| G["Admin Backend"]
```

Path-based routing is useful for microservices architectures because multiple services can be exposed through one domain.

# 🗁 HTTP Method-Based Routing

A Layer 7 load balancer can route traffic according to HTTP methods when its implementation supports method-based rules.

Common methods include:

* GET.
* POST.
* PUT.
* PATCH.
* DELETE.
* OPTIONS.
* HEAD.

Example routing policy:

```text
GET /reports/*
    -> Read-only reporting service

POST /reports/*
    -> Reporting submission service
```

Method-based routing should be used carefully.

Routing GET and POST requests to different services may require consistent application behavior, shared data access, and deliberate API design.

# 🗁 Header-Based Routing

HTTP headers provide additional information about a request.

A Layer 7 load balancer can inspect selected headers and route traffic accordingly.

Example:

```http
GET /api/users HTTP/1.1
Host: api.example.com
X-Application-Version: beta
```

A routing policy might send requests containing:

```text
X-Application-Version: beta
```

to a beta backend.

Other possible uses include:

* API version routing.
* Internal testing.
* Canary releases.
* Tenant-specific routing.
* Device-specific routing.

Header-based routing must account for untrusted client-supplied values. A client should not be able to gain privileged access simply by setting a particular header.

# 🗁 Cookie-Based Routing

Cookies can help maintain session affinity.

A load balancer may use a session cookie to associate a client with a particular backend.

Example:

```http
Cookie: session_id=abc123
```

The load balancer can use a configured cookie or generate its own persistence cookie, depending on the implementation.

Cookie-based persistence can be useful for legacy applications that store session state locally.

However, distributed applications should generally prefer shared session storage or stateless authentication where appropriate.

# 🗁 Reverse Proxy Architecture

A Layer 7 load balancer commonly operates as a reverse proxy.

A reverse proxy accepts requests on behalf of backend servers and forwards them to the appropriate application.

```mermaid
flowchart LR
    A["Internet Clients"] --> B["Reverse Proxy / Layer 7 Load Balancer"]
    B --> C["Application Server 1"]
    B --> D["Application Server 2"]
    B --> E["Application Server 3"]
    C --> B
    D --> B
    E --> B
    B --> A
```

Benefits include:

* Hiding backend infrastructure.
* Centralized routing.
* TLS termination.
* Request filtering.
* Compression.
* Caching, when supported.
* Centralized access logging.
* Traffic distribution.

A reverse proxy can perform load balancing, but not every reverse proxy configuration necessarily distributes traffic across multiple backends.

# 🗁 TLS Termination

TLS termination occurs when the load balancer decrypts incoming HTTPS traffic.

The client establishes an encrypted connection with the load balancer.

The load balancer processes the HTTP request and forwards it to a backend.

```mermaid
flowchart LR
    A["Client"] -->|"HTTPS"| B["Load Balancer"]
    B -->|"HTTP"| C["Backend"]
```

Advantages:

* Centralized certificate management.
* Reduced TLS processing on backend servers.
* HTTP-aware routing.
* Centralized TLS policy configuration.

A security consideration is that traffic between the load balancer and backend is unencrypted in this architecture.

This design may be appropriate only when the backend network and threat model permit it.

# 🗁 TLS Re-Encryption

TLS re-encryption means the load balancer terminates the client's TLS connection and establishes another TLS connection to the backend.

```mermaid
flowchart LR
    A["Client"] -->|"HTTPS Connection 1"| B["Load Balancer"]
    B -->|"HTTPS Connection 2"| C["Backend"]
```

Benefits:

* Encrypted client-to-load-balancer traffic.
* Encrypted load-balancer-to-backend traffic.
* Support for centralized routing.
* Additional backend identity verification through certificate validation.

The two TLS connections are separate sessions.

The load balancer should validate backend certificates where supported and configure appropriate trust settings.

# 🗁 End-to-End TLS

In an end-to-end TLS architecture, TLS encryption remains between the client and the application endpoint.

A load balancer may forward encrypted traffic without decrypting the application payload.

```mermaid
flowchart LR
    A["Client"] -->|"Encrypted TLS"| B["Layer 4 or TLS Passthrough Component"]
    B -->|"Encrypted TLS"| C["Backend TLS Endpoint"]
```

This approach limits application-layer inspection at the forwarding component.

It is important to distinguish true TLS passthrough from TLS termination and re-encryption.

# 🗁 Session Persistence

Session persistence, also called session affinity or sticky sessions, attempts to direct requests from the same client or session to the same backend.

Example:

```mermaid
flowchart TD
    A["Client Session"] --> B["Layer 7 Load Balancer"]
    B --> C["Backend Server 1"]
    A --> D["Subsequent Request"]
    D --> B
    B --> C
```

Common persistence mechanisms include:

* Application cookies.
* Load balancer-generated cookies.
* Source IP affinity.
* Configured session identifiers.

Session persistence can be useful when an application stores session data in local server memory.

However, it introduces several considerations:

* Uneven traffic distribution.
* Reduced flexibility during backend maintenance.
* Session loss when a backend fails.
* Complicated scaling behavior.
* Dependence on cookie and affinity configuration.

For modern distributed systems, shared session storage or stateless session designs are often preferable.

# 🗁 Application Health Checks

Layer 7 health checks can evaluate application-level behavior instead of only checking whether a TCP port is accepting connections.

For example, a load balancer can request:

```http
GET /health HTTP/1.1
Host: api.example.com
```

The backend may respond:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"healthy"}
```

The load balancer can evaluate:

* HTTP status code.
* Response timeout.
* Expected response content, where supported.
* Health endpoint availability.
* Configured response conditions.

Common health endpoints include:

```text
/health
/health/live
/health/ready
/status
```

**Liveness Check**

Determines whether the application process is alive and should continue running.

**Readiness Check**

Determines whether the application is ready to receive production traffic.

A process can be alive but not ready. For example, it may still be initializing or waiting for a required dependency.

# 🗁 Content Switching

Content switching routes requests according to application content or request attributes.

Examples:

```text
/api/*       -> API servers
/static/*    -> Static content servers
/images/*    -> Image processing servers
/admin/*     -> Admin application
```

Content switching can improve application architecture by separating workloads.

It also supports routing policies such as:

* API version selection.
* Tenant routing.
* Canary deployments.
* Regional application routing.
* Mobile versus desktop application routing.

The routing engine's supported conditions vary by product.

# 🗁 Canary and Blue-Green Deployments

Layer 7 load balancers can support controlled application releases.

**Canary Deployment**

A small percentage of traffic is sent to a new application version while most traffic continues to use the stable version.

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Layer 7 Load Balancer"]
    B -->|"90% Traffic"| C["Stable Version"]
    B -->|"10% Traffic"| D["Canary Version"]
```

Traffic distribution can be adjusted as confidence in the new version increases.

**Blue-Green Deployment**

Two application environments are maintained.

* Blue: current production version.
* Green: new application version.

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Layer 7 Load Balancer"]
    B --> C{"Active Environment"}
    C -->|"Before Switch"| D["Blue Environment"]
    C -->|"After Switch"| E["Green Environment"]
```

The routing configuration changes to move production traffic from one environment to the other.

Blue-green deployment can simplify rollback, provided application state and database compatibility are managed correctly.

# 🗁 Layer 7 Load Balancing in AWS

AWS Application Load Balancer (ALB) operates at Layer 7 for HTTP and HTTPS applications.

It supports features such as:

* Host-based routing.
* Path-based routing.
* HTTP header conditions.
* Query string conditions.
* HTTP method conditions.
* Redirect actions.
* Fixed-response actions.
* Target groups.
* Health checks.
* TLS termination.
* WebSocket support.

Example AWS CLI command:

```bash
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[*].[LoadBalancerName,Type,State.Code]'
```

List listener configurations:

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn LOAD_BALANCER_ARN
```

List routing rules:

```bash
aws elbv2 describe-rules \
  --listener-arn LISTENER_ARN
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

An ALB is commonly used for web applications, APIs, and containerized application services.

# 🗁 Layer 7 Load Balancing in Azure

Azure Application Gateway provides application-level web traffic distribution.

It supports features such as:

* HTTP and HTTPS listeners.
* Host-based routing.
* Path-based routing.
* TLS termination.
* Backend pools.
* Health probes.
* URL-based routing.
* Web Application Firewall integration.

Example Azure CLI command:

```bash
az network application-gateway show \
  --resource-group my-resource-group \
  --name my-application-gateway
```

List routing rules:

```bash
az network application-gateway rule list \
  --resource-group my-resource-group \
  --gateway-name my-application-gateway
```

List backend health:

```bash
az network application-gateway show-backend-health \
  --resource-group my-resource-group \
  --name my-application-gateway
```

Azure Front Door is another application delivery service that provides global HTTP and HTTPS routing capabilities. It should be distinguished from regional Application Gateway deployments.

# 🗁 Layer 7 Load Balancing in Google Cloud

Google Cloud provides Application Load Balancers for HTTP and HTTPS traffic.

Common capabilities include:

* Global and regional application delivery options.
* Host and path routing.
* URL maps.
* Backend services.
* TLS termination.
* Health checks.
* Cloud CDN integration in supported configurations.
* Integration with serverless and container backends in supported configurations.

Example commands:

```bash
gcloud compute url-maps list
```

List backend services:

```bash
gcloud compute backend-services list
```

List target HTTPS proxies:

```bash
gcloud compute target-https-proxies list
```

List health checks:

```bash
gcloud compute health-checks list
```

The available features and supported backends depend on the specific Application Load Balancer type and scope.

# 🗁 Nginx as a Layer 7 Load Balancer

Nginx is a widely used web server and reverse proxy.

It can distribute HTTP requests across multiple backend servers.

Example:

```nginx
http {
    upstream application_backend {
        server 10.0.1.10:8080;
        server 10.0.1.11:8080;
        server 10.0.1.12:8080;
    }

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
}
```

The `upstream` block defines the backend server group.

The `proxy_pass` directive forwards requests to that group.

Nginx supports additional load balancing methods and health-related capabilities depending on the edition and configuration.

# 🗁 Forwarded Headers

A reverse proxy often changes the network connection between the client and backend.

The backend may see the proxy's IP address rather than the original client's IP address.

Forwarded headers can communicate original request information.

Common headers include:

```http
X-Real-IP: 192.0.2.50
X-Forwarded-For: 192.0.2.50
X-Forwarded-Proto: https
X-Forwarded-Host: example.com
```

The standardized `Forwarded` header is also defined for communicating proxy-related information.

Example:

```http
Forwarded: for=192.0.2.50;proto=https;host=example.com
```

Applications should trust forwarded headers only when they are supplied by known, trusted proxies.

Otherwise, clients may spoof these headers.

# 🗁 Web Application Firewall Integration

A Web Application Firewall (WAF) inspects HTTP requests for potentially malicious application-layer activity.

It may detect or block:

* SQL injection attempts.
* Cross-site scripting patterns.
* Malformed HTTP requests.
* Suspicious request patterns.
* Known attack signatures.
* Requests violating configured security policies.

A WAF can be integrated with or deployed alongside a Layer 7 load balancer.

A WAF does not replace secure application code, authentication, authorization, or proper input validation.

# 🗁 Caching and Compression

Some Layer 7 reverse proxies can cache responses and compress HTTP content.

**Caching**

Frequently requested content can be served from a cache rather than repeatedly requesting it from backend servers.

Common cache candidates include:

* Static images.
* CSS files.
* JavaScript files.
* Public documentation.
* Public API responses with suitable cache policies.

Personalized or sensitive responses require careful cache-control configuration.

**Compression**

The proxy can compress supported responses before sending them to clients.

Common compression formats include:

* gzip.
* Brotli, where supported.

Caching and compression can reduce backend workload and network transfer, but they must be configured according to application requirements.

# 🗁 Layer 7 Load Balancing vs API Gateway

Layer 7 load balancers and API gateways both operate with application-level traffic, but they have different primary responsibilities.

| Feature | Layer 7 Load Balancer | API Gateway |
|---|---|---|
| Main Purpose | Distribute application traffic | Manage API access and policies |
| Routing | Host and path routing | API and service routing |
| Authentication | Product-dependent | Commonly supported |
| Rate Limiting | Product-dependent | Commonly supported |
| Request Transformation | Product-dependent | Often supported |
| API Versioning | Can route by version | Often provides API lifecycle capabilities |
| Traffic Distribution | Core capability | May integrate with load balancing |
| Developer Portal | Not typically included | Often available |

An API gateway may use load balancing internally or delegate backend traffic distribution to another component.

# 🗁 Layer 7 Security Considerations

Layer 7 load balancers process application requests and therefore require careful security configuration.

Important considerations include:

* Use modern TLS configurations.
* Protect private backend services from direct public access.
* Validate forwarded headers.
* Apply suitable request size limits.
* Configure request and connection timeouts.
* Integrate WAF policies where appropriate.
* Avoid exposing internal server details.
* Protect administrative endpoints.
* Use trusted certificates.
* Restrict backend communication.
* Apply rate limiting where supported.
* Log security-relevant request metadata.
* Avoid logging passwords, tokens, or sensitive personal information.

# 🗁 Troubleshooting Layer 7 Load Balancers

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| HTTP 502 Bad Gateway | Backend connection failure or invalid response | Check backend availability and proxy configuration |
| HTTP 503 Service Unavailable | No healthy backend servers | Inspect health checks and backend status |
| HTTP 504 Gateway Timeout | Backend response exceeds timeout | Inspect application latency and timeout settings |
| Incorrect backend selected | Routing rule mismatch | Verify hostname, path, and rule priority |
| HTTPS certificate error | Invalid, expired, or mismatched certificate | Inspect certificate chain and hostname |
| Redirect loop | Conflicting HTTP/HTTPS redirect settings | Review forwarded protocol and redirect rules |
| Client IP incorrect | Forwarded headers missing or untrusted | Inspect proxy header configuration |
| Session unexpectedly lost | Backend changes or persistence failure | Review session architecture and affinity |
| WebSocket connection fails | Upgrade headers or timeout configuration | Verify WebSocket proxy support |
| Application returns 404 | Incorrect path forwarding or rewrite | Inspect URL map and backend routes |
| Health checks fail | Incorrect path, host, or expected status | Test the health endpoint directly |
| Large requests fail | Request body size restrictions | Review configured limits |

# 🗁 Layer 7 Load Balancing Best Practices

* Use host-based routing for multiple applications sharing a domain endpoint.
* Use path-based routing for microservices.
* Keep routing rules explicit and easy to understand.
* Configure application-level readiness checks.
* Use TLS termination or re-encryption according to security requirements.
* Validate backend certificates when using HTTPS.
* Prefer shared session storage over sticky sessions when possible.
* Configure appropriate request and connection timeouts.
* Preserve client information through trusted forwarding headers.
* Restrict direct public access to backend servers.
* Use WAF integration for suitable web workloads.
* Monitor HTTP status codes and backend latency.
* Test canary and blue-green routing before production changes.
* Avoid caching private or personalized responses unintentionally.
* Document routing rules and deployment dependencies.

# 🗁 Practical Lab: Configure Nginx Layer 7 Load Balancing

This lab demonstrates host-based and path-based routing with Nginx.

**Requirements**

* One Linux server running Nginx.
* Two backend HTTP services.
* Network connectivity between Nginx and the backends.

**Step 1: Install Nginx**

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install nginx -y
```

Verify the service:

```bash
sudo systemctl status nginx
```

**Step 2: Start Backend Services**

On backend server 1:

```bash
python3 -m http.server 8081
```

On backend server 2:

```bash
python3 -m http.server 8082
```

For a distributed lab, execute each command on a different backend machine and configure the appropriate network addresses.

**Step 3: Create an Nginx Configuration**

Create a new configuration file:

```bash
sudo nano /etc/nginx/conf.d/application.conf
```

Add:

```nginx
upstream api_backend {
    server 10.0.1.10:8081;
}

upstream web_backend {
    server 10.0.1.11:8082;
}

server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://api_backend/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://web_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Replace the example backend IP addresses with the actual addresses.

The trailing slash in the `/api/` location's `proxy_pass` URL affects URI forwarding: the matching location prefix is replaced by `/` when forwarding the request.

**Step 4: Validate Nginx Configuration**

```bash
sudo nginx -t
```

**Step 5: Reload Nginx**

```bash
sudo systemctl reload nginx
```

**Step 6: Test the Application**

Test the default route:

```bash
curl -i http://LOAD_BALANCER_IP/
```

Test the API route:

```bash
curl -i http://LOAD_BALANCER_IP/api/
```

**Step 7: Test Host-Based Routing**

If DNS is not configured, use a custom Host header:

```bash
curl -i \
  -H "Host: example.com" \
  http://LOAD_BALANCER_IP/
```

**Step 8: Inspect Logs**

Access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

Error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

**Step 9: Test Backend Failure**

Stop one backend service and send requests again.

Observe the Nginx error logs and the resulting HTTP responses.

This basic lab uses one server per upstream group, so it demonstrates routing rather than multi-server balancing within a group. Add multiple backend servers to an upstream group to test actual distribution.

**Lab Outcome**

You have configured Nginx as a Layer 7 reverse proxy, routed requests by URL path, forwarded client metadata, and tested backend connectivity.

# 🗁 Knowledge Check

1. What is Layer 7 load balancing?
2. Which OSI layer does Layer 7 load balancing operate at?
3. Which application protocols are commonly used?
4. What is host-based routing?
5. What is path-based routing?
6. How can HTTP headers influence routing?
7. What is cookie-based session persistence?
8. What is a reverse proxy?
9. What is TLS termination?
10. What is TLS re-encryption?
11. What is the difference between TLS passthrough and TLS termination?
12. What is the difference between liveness and readiness checks?
13. Why are application-level health checks useful?
14. What is content switching?
15. What is a canary deployment?
16. How does blue-green deployment work?
17. What is AWS Application Load Balancer?
18. What is Azure Application Gateway?
19. What is Google Cloud Application Load Balancing?
20. What are forwarded headers?
21. Why should forwarded headers only be trusted from known proxies?
22. What is the difference between a Layer 7 load balancer and an API gateway?
23. How can a WAF improve application security?
24. What can cause HTTP 502, 503, and 504 errors?
25. Why might shared session storage be preferable to sticky sessions?

# 🗁 Official Documentation

* [AWS Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
* [AWS Listener Rules](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-rules.html)
* [Azure Application Gateway](https://learn.microsoft.com/azure/application-gateway/overview)
* [Google Cloud Application Load Balancing](https://cloud.google.com/load-balancing/docs/https)
* [Nginx HTTP Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
* [Nginx Reverse Proxy](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
* [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9113 - HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

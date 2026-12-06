# Infrastructure Load Balancers

A load balancer distributes incoming network traffic across multiple backend servers or application instances.

It improves application availability, scalability, resource utilization, and fault tolerance by preventing individual servers from becoming overloaded.

Load balancing is widely used in web applications, microservices, cloud infrastructure, Kubernetes clusters, and distributed systems.

# 🗁 What Is a Load Balancer?

A load balancer is a networking component that receives client requests and distributes them across multiple backend servers.

Instead of allowing clients to communicate with a single application server, the load balancer provides a common entry point.

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]
    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]
```

The load balancer selects an appropriate backend according to its configured algorithm, health information, and routing policies.

# 🗁 Why Load Balancing Is Important

Load balancing addresses several infrastructure challenges.

* **Scalability:** Distributes traffic across multiple application instances.
* **Availability:** Avoids depending on a single application server.
* **Performance:** Prevents individual servers from receiving excessive traffic.
* **Fault Tolerance:** Stops sending traffic to unhealthy backends.
* **Resource Utilization:** Distributes workloads more efficiently.
* **Maintenance:** Supports replacing or updating servers without necessarily interrupting service.

Load balancing is especially important for applications with unpredictable or growing traffic.

# 🗁 Load Balancer Architecture

A typical architecture contains clients, a load balancer, backend servers, and supporting infrastructure.

```mermaid
flowchart TD
    U[Users] --> DNS[DNS Resolution]
    DNS --> LB[Load Balancer]
    LB --> W1[Web Server 1]
    LB --> W2[Web Server 2]
    LB --> W3[Web Server 3]
    W1 --> APP[Application Services]
    W2 --> APP
    W3 --> APP
    APP --> DB[(Database)]
```

The load balancer provides a common endpoint while backend servers handle application requests.

In more advanced architectures, multiple load balancers may be deployed for redundancy.

# 🗁 Types of Load Balancers

Load balancers can be classified according to their deployment location, network layer, and implementation.

**Hardware Load Balancers**

Dedicated physical appliances designed to distribute network traffic.

Examples include enterprise application delivery controllers.

Characteristics:

* Dedicated hardware resources.
* Advanced traffic-management features.
* High-performance networking.
* Enterprise-level availability features.

**Software Load Balancers**

Applications that perform load-balancing functions on general-purpose servers.

Examples:

* Nginx.
* HAProxy.
* Envoy.
* Traefik.

Characteristics:

* Flexible configuration.
* Software-based deployment.
* Automation-friendly.
* Suitable for virtualized and cloud environments.

**Cloud Load Balancers**

Managed load-balancing services provided by cloud platforms.

Examples:

* AWS Elastic Load Balancing.
* Azure Load Balancer.
* Google Cloud Load Balancing.

Cloud load balancers integrate with cloud networking, monitoring, security, and autoscaling services.

# 🗁 Layer 4 Load Balancing

Layer 4 load balancing operates at the transport layer of the OSI model.

It commonly uses:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* TCP or UDP protocol.

A Layer 4 load balancer does not need to understand the application-level content of an HTTP request.

```mermaid
flowchart TD
    C[Client TCP Connection] --> L4[Layer 4 Load Balancer]
    L4 --> S1[Backend Server 1]
    L4 --> S2[Backend Server 2]
    L4 --> S3[Backend Server 3]
```

Advantages:

* Efficient packet and connection handling.
* Low processing overhead.
* Suitable for TCP and UDP applications.
* Useful for non-HTTP services.

Common use cases include database connections, TCP services, and general network traffic distribution.

# 🗁 Layer 7 Load Balancing

Layer 7 load balancing operates at the application layer.

It can inspect application-level information such as:

* HTTP hostname.
* URL path.
* HTTP headers.
* Cookies.
* HTTP methods.
* Query parameters.

For example, different URL paths can be routed to different backend services.

```mermaid
flowchart TD
    C[HTTP Client] --> LB[Layer 7 Load Balancer]
    LB -->|/api| API[API Service]
    LB -->|/admin| ADMIN[Admin Service]
    LB -->|/images| IMG[Image Service]
```

Advantages:

* Content-based routing.
* Host-based routing.
* Path-based routing.
* HTTP header inspection.
* TLS termination.
* Application-aware traffic management.

Layer 7 processing generally requires more application-level inspection than Layer 4 forwarding.

# 🗁 Layer 4 vs Layer 7

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI Layer | Transport | Application |
| Protocol Awareness | TCP and UDP | HTTP and other application protocols |
| Routing Information | IP and port | Host, path, headers, and more |
| Content Inspection | Limited | Application-aware |
| Processing Overhead | Generally lower | Generally higher |
| Use Cases | TCP and UDP services | Web applications and APIs |

The appropriate choice depends on application requirements, performance constraints, and routing complexity.

# 🗁 Load-Balancing Algorithms

A load-balancing algorithm determines how requests or connections are distributed across backend servers.

**Round Robin**

Distributes requests sequentially across available servers.

```mermaid
flowchart TD
    LB[Load Balancer]
    LB --> A[Request 1: Server A]
    LB --> B[Request 2: Server B]
    LB --> C[Request 3: Server C]
    LB --> D[Request 4: Server A]
```

This approach is simple and works well when backend servers have similar capabilities and requests have relatively similar processing costs.

**Weighted Round Robin**

Assigns different traffic proportions to servers according to configured weights.

Example:

| Server | Weight |
|---|---:|
| Server A | 5 |
| Server B | 3 |
| Server C | 2 |

Server A receives a larger proportion of traffic than the other servers.

**Least Connections**

Selects the backend with the fewest active connections.

It is useful when requests have different durations and connection counts provide a reasonable indication of workload.

**Weighted Least Connections**

Considers both active connections and backend server weights.

**IP Hash**

Uses a hash of the client IP address to select a backend.

This can provide consistent client-to-server mapping, although it does not guarantee true application-session persistence.

**Least Response Time**

Selects a backend using response-time information and, depending on the implementation, connection load.

**Random Selection**

Selects an available backend randomly.

The algorithm should reflect the application's workload characteristics rather than being selected solely because it is popular.

# 🗁 Health Checks

Health checks determine whether backend servers are capable of receiving traffic.

A load balancer periodically checks backend availability.

Common health-check methods include:

* TCP connection checks.
* HTTP endpoint checks.
* HTTPS endpoint checks.
* Application-specific health endpoints.
* Custom scripts.

Example HTTP health endpoint:

```http
GET /health HTTP/1.1
Host: application.example.com
```

A healthy backend may return:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"healthy"}
```

A simplified health-check process:

```mermaid
flowchart TD
    A[Health Check] --> B{Backend Responds?}
    B -->|Yes| C{Healthy Status?}
    B -->|No| D[Mark Backend Unhealthy]
    C -->|Yes| E[Keep Backend Available]
    C -->|No| D
    D --> F[Stop Sending New Traffic]
    E --> A
```

Health checks should verify meaningful application readiness rather than merely confirming that a process is running.

# 🗁 Active and Passive Health Checks

**Active Health Checks**

The load balancer periodically sends requests to backend servers.

Example:

```text
GET /health
```

Advantages:

* Detects failures independently of user requests.
* Provides regular health information.
* Can identify unavailable backends before users encounter them.

**Passive Health Checks**

The load balancer observes actual traffic and backend responses.

Possible failure indicators include:

* Connection failures.
* Timeouts.
* Unexpected HTTP status codes.
* Repeated communication errors.

Both approaches can complement each other.

# 🗁 Session Persistence

Session persistence, also called session affinity or sticky sessions, attempts to route requests from the same client to the same backend.

Common methods include:

* Cookie-based persistence.
* Source IP affinity.
* Application-generated session identifiers.

Example:

```mermaid
flowchart TD
    C[Client] --> LB[Load Balancer]
    LB -->|Initial Request| A[Server A]
    A --> R[Session Cookie]
    R --> C
    C -->|Subsequent Request| LB
    LB -->|Cookie Affinity| A
```

Session persistence can be useful for applications that maintain session state locally.

However, it introduces limitations:

* Uneven traffic distribution.
* Reduced flexibility during backend failures.
* Increased dependency on specific backend instances.

A more scalable approach is to externalize session state into shared storage, such as Redis or a database, when appropriate.

# 🗁 TLS Termination

TLS termination occurs when the load balancer handles encrypted HTTPS connections from clients.

The load balancer decrypts incoming traffic and forwards requests to backend servers.

```mermaid
flowchart TD
    C[HTTPS Client] -->|Encrypted HTTPS| LB[TLS Termination]
    LB -->|HTTP or HTTPS| A[Backend Server 1]
    LB -->|HTTP or HTTPS| B[Backend Server 2]
```

Benefits include:

* Centralized certificate management.
* Reduced TLS processing on backend servers.
* Simplified certificate renewal.
* Centralized HTTPS configuration.

The connection between the load balancer and backend servers should also be protected when the infrastructure requires end-to-end encryption.

# 🗁 Reverse Proxy and Load Balancing

A reverse proxy receives client requests and forwards them to backend servers.

A reverse proxy can also perform load balancing, but the concepts are not identical.

A reverse proxy provides functions such as:

* Request forwarding.
* URL rewriting.
* TLS termination.
* Header modification.
* Access control.
* Response caching.

Load balancing specifically distributes traffic across multiple backend instances.

```mermaid
flowchart TD
    C[Clients] --> RP[Reverse Proxy]
    RP --> LB[Backend Selection]
    LB --> A[Application Server 1]
    LB --> B[Application Server 2]
    LB --> D[Application Server 3]
```

Nginx and HAProxy can perform both reverse-proxying and load-balancing functions.

# 🗁 Nginx Load Balancing

Nginx supports HTTP load balancing through upstream groups.

Example configuration:

```nginx
http {
    upstream application_backend {
        server 192.168.1.101:8080;
        server 192.168.1.102:8080;
        server 192.168.1.103:8080;
    }

    server {
        listen 80;
        server_name application.example.com;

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

The upstream block defines the backend servers.

Nginx distributes requests among available upstream servers using its configured load-balancing method.

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

# 🗁 Nginx Load-Balancing Methods

Nginx supports several upstream balancing methods.

**Default Round Robin**

```nginx
upstream application_backend {
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
    server 192.168.1.103:8080;
}
```

**Least Connections**

```nginx
upstream application_backend {
    least_conn;

    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
    server 192.168.1.103:8080;
}
```

**IP Hash**

```nginx
upstream application_backend {
    ip_hash;

    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
    server 192.168.1.103:8080;
}
```

**Weighted Servers**

```nginx
upstream application_backend {
    server 192.168.1.101:8080 weight=5;
    server 192.168.1.102:8080 weight=3;
    server 192.168.1.103:8080 weight=2;
}
```

Nginx Open Source and Nginx Plus have different health-check capabilities. Active upstream health checks are an Nginx Plus feature, while Open Source provides passive failure handling through upstream parameters.

# 🗁 HAProxy Load Balancing

HAProxy is a high-performance proxy and load-balancing solution.

It supports TCP and HTTP traffic distribution.

Example configuration:

```haproxy
global
    log stdout format raw local0

defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend application_frontend
    bind *:80
    default_backend application_servers

backend application_servers
    balance roundrobin

    option httpchk GET /health

    server app1 192.168.1.101:8080 check
    server app2 192.168.1.102:8080 check
    server app3 192.168.1.103:8080 check
```

Important HAProxy concepts:

* Global configuration.
* Defaults.
* Frontends.
* Backends.
* Listeners.
* ACLs.
* Health checks.
* Statistics.
* Load-balancing algorithms.

Validate the configuration:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Restart or reload the service according to the operating system's service-management configuration.

# 🗁 Cloud Load Balancers

Cloud providers offer managed load-balancing services.

**AWS Elastic Load Balancing**

Common load-balancer types include:

* Application Load Balancer (ALB).
* Network Load Balancer (NLB).
* Gateway Load Balancer (GWLB).
* Classic Load Balancer (legacy).

**Azure Load Balancing**

Azure provides services such as:

* Azure Load Balancer.
* Application Gateway.
* Front Door.

**Google Cloud Load Balancing**

Google Cloud offers managed global and regional load-balancing capabilities for different traffic types.

Cloud load balancers can integrate with:

* Virtual networks.
* Managed certificates.
* Autoscaling groups.
* Security policies.
* Health checks.
* Monitoring services.

The exact features depend on the selected cloud product and configuration.

# 🗁 Kubernetes Load Balancing

Kubernetes provides several mechanisms for distributing traffic across workloads.

**ClusterIP**

Provides an internal virtual IP address for accessing a Service within the cluster.

**NodePort**

Exposes a Service through a port on cluster nodes.

**LoadBalancer Service**

Integrates with supported infrastructure to provision an external load balancer.

**Ingress**

Provides HTTP and HTTPS routing based on hostnames and URL paths through an Ingress controller.

Example architecture:

```mermaid
flowchart TD
    U[External Users] --> LB[External Load Balancer]
    LB --> ING[Ingress Controller]
    ING --> S1[Frontend Service]
    ING --> S2[API Service]
    S1 --> P1[Frontend Pod 1]
    S1 --> P2[Frontend Pod 2]
    S2 --> P3[API Pod 1]
    S2 --> P4[API Pod 2]
```

Kubernetes Services distribute traffic across eligible endpoints.

Ingress controllers provide additional HTTP routing functionality.

# 🗁 High Availability for Load Balancers

A single load balancer can become a single point of failure.

High-availability designs provide redundant load-balancing instances or managed services.

Common techniques include:

* Active-passive deployment.
* Active-active deployment.
* Virtual IP failover.
* DNS-based failover.
* Multiple availability zones.
* Managed cloud load balancing.

**Active-Passive Architecture**

```mermaid
flowchart TD
    C[Clients] --> VIP[Virtual IP]
    VIP --> A[Active Load Balancer]
    VIP -. Failover .-> B[Passive Load Balancer]
    A --> S[Backend Servers]
    B --> S
```

**Active-Active Architecture**

```mermaid
flowchart TD
    C[Clients] --> L[Traffic Distribution]
    L --> A[Load Balancer 1]
    L --> B[Load Balancer 2]
    A --> S[Backend Pool]
    B --> S
```

The architecture should account for health monitoring, state synchronization where needed, and failure detection.

# 🗁 Connection Draining

Connection draining allows existing connections to complete before a backend server is removed from service.

It is useful during:

* Application deployments.
* Server maintenance.
* Autoscaling operations.
* Backend replacement.
* Planned infrastructure changes.

Example:

```mermaid
flowchart TD
    A[Backend Marked for Removal] --> B[Stop New Connections]
    B --> C[Allow Existing Connections]
    C --> D{Connections Finished?}
    D -->|No| C
    D -->|Yes| E[Remove Backend]
```

A configured drain timeout may eventually terminate connections that do not complete within the allowed period.

# 🗁 Load Balancer Security

Load balancers are important infrastructure entry points and must be secured.

Recommended controls include:

* Use HTTPS for public application traffic.
* Maintain valid TLS certificates.
* Restrict management interfaces.
* Apply firewall rules.
* Validate forwarded headers.
* Configure request-size limits.
* Use appropriate rate limiting.
* Protect against malformed requests.
* Enable access and security logging.
* Keep load-balancer software updated.
* Restrict backend access to trusted network paths.

Applications should not blindly trust client-supplied `X-Forwarded-For` or other proxy headers.

The trusted proxy chain should be explicitly configured so the application can determine the original client address correctly.

# 🗁 Load Balancer Monitoring

Monitoring helps identify traffic imbalance, backend failures, and performance problems.

Important metrics include:

| Metric | Description |
|---|---|
| Request Rate | Incoming requests per second |
| Active Connections | Current connections |
| Backend Health | Number of healthy backends |
| Response Time | Time taken to process requests |
| Error Rate | Failed requests |
| Traffic Distribution | Requests handled by each backend |
| Connection Failures | Failed backend connections |
| TLS Errors | TLS negotiation failures |
| Queue Length | Requests waiting for processing |

Common monitoring tools include:

* Prometheus.
* Grafana.
* HAProxy statistics.
* Nginx metrics exporters.
* Cloud monitoring services.
* OpenTelemetry-compatible observability systems.

Monitoring should include both the load balancer and the backend applications.

# 🗁 Load Balancer Troubleshooting

Common problems include:

| Problem | Possible Cause |
|---|---|
| HTTP 502 | Backend connection failure or invalid upstream response |
| HTTP 503 | No available backend or service unavailable |
| HTTP 504 | Backend response timeout |
| Uneven Traffic | Incorrect algorithm or backend weighting |
| Connection Refused | Backend service not listening |
| TLS Failure | Certificate or TLS configuration issue |
| Repeated Backend Removal | Failed health checks |
| High Latency | Backend overload or network congestion |
| Session Problems | Incorrect persistence configuration |

Useful troubleshooting steps:

**Check Backend Connectivity**

```bash
nc -vz 192.168.1.101 8080
```

**Test Backend HTTP Response**

```bash
curl -i http://192.168.1.101:8080/health
```

**Inspect Nginx Configuration**

```bash
sudo nginx -t
```

**Inspect Nginx Logs**

```bash
sudo tail -f /var/log/nginx/error.log
```

**Inspect HAProxy Configuration**

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

**Inspect Listening Ports**

```bash
sudo ss -tulpn
```

Troubleshooting should examine the client connection, load-balancer configuration, health-check results, backend connectivity, and application response.

# 🗁 Load Balancing Best Practices

* Deploy multiple backend instances for critical applications.
* Select algorithms according to workload characteristics.
* Configure meaningful health checks.
* Use connection draining during maintenance.
* Avoid unnecessary session persistence.
* Use TLS for external application traffic.
* Secure backend communication.
* Monitor backend health and request distribution.
* Configure suitable connection and response timeouts.
* Protect administrative interfaces.
* Design redundant load-balancer infrastructure.
* Test failover and recovery procedures.
* Track configuration changes.
* Review traffic capacity regularly.

# 🗁 Practical Load Balancer Checklist

**Architecture**

* [ ] Load-balancing architecture is documented.
* [ ] Backend servers are registered correctly.
* [ ] Appropriate algorithms are selected.
* [ ] High availability is considered.

**Health and Performance**

* [ ] Health checks are configured.
* [ ] Unhealthy backends are removed from rotation.
* [ ] Timeouts are configured appropriately.
* [ ] Traffic distribution is monitored.
* [ ] Backend performance is monitored.

**Security**

* [ ] TLS certificates are valid.
* [ ] Management access is restricted.
* [ ] Firewall policies are configured.
* [ ] Forwarded headers are handled securely.
* [ ] Software and configurations are maintained.

**Operations**

* [ ] Connection draining is configured where appropriate.
* [ ] Logs are collected.
* [ ] Alerts are configured.
* [ ] Failover is tested.
* [ ] Configuration backups are maintained.

# 🗁 Key Takeaways

* Load balancers distribute traffic across multiple backend servers.
* Layer 4 load balancing operates using transport-level information.
* Layer 7 load balancing supports application-aware routing.
* Round Robin, Least Connections, and IP Hash are common algorithms.
* Health checks prevent traffic from being sent to unhealthy backends.
* Session persistence can maintain client-to-backend affinity.
* Nginx and HAProxy provide software-based load balancing.
* Cloud providers offer managed load-balancing services.
* Kubernetes Services and Ingress controllers distribute application traffic.
* Redundant load balancers improve infrastructure availability.
* Monitoring and troubleshooting are essential for reliable traffic management.

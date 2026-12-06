# Load Balancing

Load balancing is the process of distributing incoming network traffic or workloads across multiple servers, application instances, or computing resources.

Its primary purpose is to prevent individual resources from becoming overloaded while improving system performance, availability, and resource utilization.

Load balancing is a fundamental component of scalable web applications, distributed systems, cloud infrastructure, and microservices architectures.

# 🗁 Understanding Load Balancing

Consider a web application running on a single application server.

When thousands of users access the application simultaneously, the server may experience:

* High CPU utilization.
* Memory pressure.
* Increased response times.
* Too many concurrent connections.
* Request timeouts.
* Service interruptions.

Load balancing distributes incoming requests across multiple application instances.

**Without load balancing:**

```mermaid
flowchart TD
    A[Users] --> B[Application Server]
    B --> C[Database]
```

**With load balancing:**

```mermaid
flowchart TD
    A[Users] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F[Database]
    D --> F
    E --> F
```

The load balancer acts as an entry point and selects an appropriate backend instance for each incoming request.

# 🗁 How Load Balancing Works

A typical load-balancing process involves the following steps:

1. A client sends a request to the application domain.
2. DNS resolves the domain to the load balancer's address.
3. The load balancer receives the connection or request.
4. It selects an available backend server according to its configured algorithm.
5. The selected server processes the request.
6. The response is returned to the client through the load balancer or an appropriate network path.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Load Balancer
    participant S1 as Server 1
    participant S2 as Server 2

    C->>L: HTTP Request
    L->>S1: Forward Request
    S1-->>L: HTTP Response
    L-->>C: Return Response

    C->>L: Another HTTP Request
    L->>S2: Forward Request
    S2-->>L: HTTP Response
    L-->>C: Return Response
```

The exact behavior depends on whether the load balancer operates at the network, transport, or application layer.

# 🗁 Types of Load Balancers

Load balancers can be categorized according to their operating layer and implementation.

Common categories include:

* Layer 4 load balancers.
* Layer 7 load balancers.
* Hardware load balancers.
* Software load balancers.
* Cloud-managed load balancers.
* DNS-based load balancers.

# 🗁 Layer 4 Load Balancing

Layer 4 load balancing operates at the transport layer of the OSI model.

It primarily uses information such as:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol.

It generally does not inspect HTTP paths, headers, or application-level content.

Example:

```mermaid
flowchart TD
    A[Incoming TCP Connection] --> B[Layer 4 Load Balancer]

    B --> C[Backend Server 1]
    B --> D[Backend Server 2]
    B --> E[Backend Server 3]
```

**Advantages:**

* Lower processing overhead in many configurations.
* Suitable for TCP and UDP traffic.
* Useful for high-throughput network services.
* Can operate without understanding application protocols.

**Limitations:**

* Cannot make decisions based on HTTP paths or application content.
* Application-specific routing generally requires another component.

Common use cases include database traffic, TCP services, and high-throughput network applications.

# 🗁 Layer 7 Load Balancing

Layer 7 load balancing operates at the application layer.

It can inspect application-level information such as:

* HTTP methods.
* URL paths.
* Hostnames.
* HTTP headers.
* Cookies.
* Query parameters.

Example:

```mermaid
flowchart TD
    A[HTTP Requests] --> B[Layer 7 Load Balancer]

    B -->|/api| C[API Servers]
    B -->|/admin| D[Admin Servers]
    B -->|/images| E[Image Service]
```

A Layer 7 load balancer can route requests according to application-specific rules.

**Advantages:**

* Content-based routing.
* Host-based routing.
* Path-based routing.
* TLS termination support.
* HTTP header manipulation.
* Application-level health checks in many implementations.

**Limitations:**

* Requires more processing than simple transport-level forwarding.
* Application protocol handling introduces additional complexity.
* Configuration must account for security and header trust.

Layer 7 load balancing is commonly used for modern web applications and API platforms.

# 🗁 Layer 4 vs Layer 7 Load Balancing

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI layer | Transport | Application |
| Common protocols | TCP, UDP | HTTP, HTTPS, gRPC |
| Routing information | IP and port | URL, hostname, headers, cookies |
| Content inspection | Generally no | Yes |
| Processing overhead | Often lower | Often higher |
| Routing flexibility | Network-level | Application-level |
| Common use cases | TCP services, databases | Web applications, APIs |

The appropriate layer depends on the application's protocol requirements, routing behavior, and performance characteristics.

# 🗁 Load Balancing Algorithms

A load-balancing algorithm determines which backend server receives an incoming request or connection.

Common algorithms include:

**Round Robin**

Distributes requests sequentially across available servers.

```text
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1
Request 5 → Server 2
```

It works well when backend servers have similar capacity and requests have relatively similar processing costs.

**Weighted Round Robin**

Assigns different weights to servers according to their capacity.

Example:

```text
Server 1: Weight 5
Server 2: Weight 3
Server 3: Weight 2
```

Server 1 receives a larger proportion of traffic than the other servers.

**Least Connections**

Routes new connections to the server with the fewest active connections.

This is useful when requests have different processing durations.

**Weighted Least Connections**

Considers both active connections and server capacity.

A more powerful server can receive additional connections.

**IP Hash**

Uses a hash of the client's IP address to select a backend.

It can provide consistent routing for a client under stable configuration, but changes in backend membership or hashing configuration may alter the mapping.

**Least Response Time**

Selects a server based on measured response time, often combined with connection or load information.

It can help direct traffic toward responsive backends, but depends on accurate measurements and implementation-specific behavior.

# 🗁 Round Robin Example

Consider three backend servers.

```mermaid
flowchart TD
    A[Incoming Requests] --> B[Round Robin Scheduler]

    B -->|Request 1| C[Server 1]
    B -->|Request 2| D[Server 2]
    B -->|Request 3| E[Server 3]
    B -->|Request 4| C
    B -->|Request 5| D
```

The scheduler cycles through available servers.

If a server becomes unhealthy, a properly configured load balancer should stop assigning it new traffic.

# 🗁 Health Checks

Health checks determine whether backend servers are available to process traffic.

A load balancer can periodically check backend instances and remove unhealthy instances from its active pool.

Common health-check methods include:

**TCP health check**

Attempts to establish a TCP connection to a configured port.

**HTTP health check**

Sends an HTTP request and evaluates the response.

**HTTPS health check**

Checks an HTTPS endpoint.

**Application-aware health check**

Checks a dedicated endpoint that reports whether the application is ready to serve requests.

Example:

```http
GET /health/ready HTTP/1.1
Host: example.com
```

Expected response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "ready"
}
```

Health checks should distinguish between liveness and readiness. A process may be running but not yet ready to receive traffic.

# 🗁 Health Check Architecture

```mermaid
flowchart TD
    A[Load Balancer] --> B[Health Check Scheduler]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F{Healthy?}
    D --> G{Healthy?}
    E --> H{Healthy?}

    F -->|Yes| I[Keep in Backend Pool]
    F -->|No| J[Remove from Backend Pool]

    G -->|Yes| I
    G -->|No| J

    H -->|Yes| I
    H -->|No| J
```

Health-check configuration should include suitable intervals, timeouts, and failure thresholds to avoid removing healthy servers because of temporary network delays.

# 🗁 Reverse Proxy and Load Balancer

A reverse proxy receives client requests and forwards them to backend servers.

A reverse proxy may also perform load balancing, TLS termination, caching, compression, and request filtering.

The two concepts are related but not identical:

* A reverse proxy forwards client requests to backend services.
* A load balancer distributes workloads across multiple available resources.

Many reverse proxies provide built-in load-balancing capabilities.

Examples include:

* Nginx.
* HAProxy.
* Envoy.
* Traefik.
* Caddy.

# 🗁 Nginx Load Balancing

Nginx can distribute HTTP requests across multiple backend servers.

Example configuration:

```nginx
http {
    upstream application_servers {
        server app1:3000;
        server app2:3000;
        server app3:3000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://application_servers;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

The `upstream` block defines the backend server group.

Nginx uses round-robin distribution by default when no other balancing method is configured.

# 🗁 HAProxy Load Balancing

HAProxy is a widely used software load balancer and proxy.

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
    default_backend application_backend

backend application_backend
    balance roundrobin

    option httpchk GET /health/ready

    server app1 app1:3000 check
    server app2 app2:3000 check
    server app3 app3:3000 check
```

The configuration:

* Accepts HTTP traffic on port 80.
* Defines a backend server pool.
* Uses round-robin balancing.
* Checks backend readiness.
* Avoids routing new traffic to servers marked unhealthy.

Production configurations should also consider TLS, logging, connection limits, and trusted client IP handling.

# 🗁 Sticky Sessions

Sticky sessions, also called session affinity, attempt to route requests from a client to the same backend instance.

Example:

```mermaid
flowchart TD
    A[Client A] --> B[Load Balancer]
    C[Client B] --> B

    B --> D[Server 1]
    B --> E[Server 2]

    D --> F[Client A Requests]
    E --> G[Client B Requests]
```

Sticky sessions may be implemented using:

* Cookies.
* Source IP hashing.
* Load-balancer-specific affinity mechanisms.

**Advantages:**

* Can support applications that depend on instance-local session state.
* May improve locality for certain workloads.

**Disadvantages:**

* Can create uneven traffic distribution.
* Makes backend replacement more difficult.
* Can reduce flexibility during scaling.
* Does not guarantee session survival if the assigned server fails.

Externalized session storage is generally preferable for applications designed to scale horizontally.

# 🗁 TLS Termination

TLS termination is the process of decrypting HTTPS traffic at a load balancer or reverse proxy.

The load balancer can then forward requests to backend services.

```mermaid
flowchart TD
    A[Client HTTPS Request] --> B[Load Balancer]
    B --> C[TLS Termination]
    C --> D[Backend Server 1]
    C --> E[Backend Server 2]
```

Benefits include:

* Centralized certificate management.
* Reduced TLS processing on backend instances.
* Simplified HTTPS configuration.
* Centralized security policy enforcement.

The connection between the load balancer and backend servers must also be protected according to the application's security requirements.

For sensitive systems, use TLS or mutual TLS between infrastructure components where appropriate.

# 🗁 Proxy Protocol and Client IP Forwarding

When a load balancer forwards a request, the backend server may see the load balancer's IP address rather than the original client's IP address.

Common forwarding mechanisms include:

* `X-Forwarded-For`.
* `X-Real-IP`.
* `Forwarded` HTTP header.
* PROXY protocol.

Example:

```http
X-Forwarded-For: 203.0.113.10
X-Forwarded-Proto: https
X-Forwarded-Host: example.com
```

Applications should trust forwarding headers only when they originate from known, trusted proxy infrastructure.

Blindly trusting client-supplied forwarding headers can create IP spoofing and security problems.

# 🗁 Global and Local Load Balancing

Load balancing can operate at different geographic and infrastructure levels.

**Local load balancing**

Distributes traffic across instances within a data center, cluster, or region.

**Global load balancing**

Distributes users across multiple regions or data centers.

Example:

```mermaid
flowchart TD
    A[Global DNS or Traffic Manager] --> B[Region 1]
    A --> C[Region 2]
    A --> D[Region 3]

    B --> E[Regional Load Balancer]
    C --> F[Regional Load Balancer]
    D --> G[Regional Load Balancer]

    E --> H[Application Instances]
    F --> I[Application Instances]
    G --> J[Application Instances]
```

Global load balancing may consider:

* Geographic location.
* Network latency.
* Regional capacity.
* Service health.
* Failover policies.
* Data residency requirements.

Geographic distribution can improve user experience, but introduces additional challenges involving data consistency, replication, and regional failure handling.

# 🗁 DNS-Based Load Balancing

DNS-based load balancing distributes traffic by returning different IP addresses for a domain name.

For example:

```text
example.com

DNS Response 1:
  192.0.2.10

DNS Response 2:
  192.0.2.20

DNS Response 3:
  192.0.2.30
```

DNS-based techniques include:

* Round-robin DNS.
* GeoDNS.
* Latency-based DNS routing.
* Weighted DNS responses.

DNS-based load balancing is useful for distributing users across regions or infrastructure endpoints.

However, DNS caching and TTL behavior mean that traffic changes may not take effect immediately for every client.

DNS-based distribution also does not necessarily provide per-request backend health awareness.

# 🗁 Load Balancer High Availability

A load balancer can itself become a single point of failure.

If all application traffic passes through one load-balancing instance and that instance fails, users may lose access even when backend servers remain healthy.

A highly available architecture uses redundant load-balancing infrastructure.

```mermaid
flowchart TD
    A[Clients] --> B[Virtual IP or Managed Entry Point]

    B --> C[Load Balancer 1]
    B --> D[Load Balancer 2]

    C --> E[Application Servers]
    D --> E
```

Common approaches include:

* Active-passive load balancer pairs.
* Active-active load balancers.
* Virtual IP failover.
* Cloud-managed load-balancing services.
* Multi-zone deployments.

The load-balancing layer should be designed to avoid becoming a critical single point of failure.

# 🗁 Load Balancing Metrics

Monitoring helps determine whether a load balancer is distributing traffic effectively.

Important metrics include:

| Metric | Purpose |
|---|---|
| Requests per Second | Measures incoming request volume |
| Active Connections | Tracks concurrent connections |
| Backend Utilization | Measures workload distribution |
| Response Time | Tracks request latency |
| Error Rate | Identifies failed requests |
| Health Check Failures | Detects unhealthy backends |
| Queue Length | Indicates waiting workloads |
| Network Throughput | Measures transferred data |
| Connection Rejections | Identifies capacity or configuration limits |

Monitoring should include both the load balancer and its backend services.

# 🗁 Common Load Balancing Problems

**Uneven traffic distribution**

One backend may receive more requests than others because of incorrect configuration or workload differences.

**Unhealthy backend selection**

Incorrect health checks may route traffic to an instance that cannot process requests.

**Connection exhaustion**

The load balancer may reach its connection or file-descriptor limits.

**Session affinity problems**

Sticky sessions may create uneven distribution or complicate failover.

**TLS configuration errors**

Certificate or TLS configuration problems can prevent clients from establishing secure connections.

**Single point of failure**

A non-redundant load balancer can interrupt the entire application.

**Long-running requests**

Connections may remain occupied for a long time, reducing available capacity.

**Retry amplification**

Aggressive retries may increase traffic during an existing backend failure.

# 🗁 Load Balancing and Horizontal Scaling

Load balancing and horizontal scaling are closely related, but they solve different problems.

Horizontal scaling increases the number of available instances.

Load balancing distributes workloads across those instances.

```mermaid
flowchart TD
    A[Increase Application Capacity] --> B[Horizontal Scaling]
    B --> C[Multiple Application Instances]

    C --> D[Load Balancing]
    D --> E[Distribute Incoming Traffic]
```

Adding servers without an effective traffic-distribution mechanism may leave some instances underutilized.

Similarly, a load balancer cannot increase backend processing capacity by itself.

# 🗁 Practical Example: Node.js Application with Nginx

Consider three Node.js API instances running on different ports.

```text
Application Server 1: 3001
Application Server 2: 3002
Application Server 3: 3003
```

A simplified Node.js application:

```javascript
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Application is running",
    instance: process.env.INSTANCE_NAME
  });
});

app.get("/health/ready", (req, res) => {
  res.status(200).json({
    status: "ready"
  });
});

const port = process.env.PORT || 3000;

app.listen(port, () => {
  console.log(`Server listening on port ${port}`);
});
```

Each instance can use a different port and instance identifier.

Nginx configuration:

```nginx
http {
    upstream node_api {
        least_conn;

        server 127.0.0.1:3001;
        server 127.0.0.1:3002;
        server 127.0.0.1:3003;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://node_api;

            proxy_http_version 1.1;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

The load balancer forwards incoming requests to the configured backend pool using the least-connections algorithm.

For a production deployment, configure suitable health monitoring, TLS, process supervision, graceful shutdown, and trusted proxy handling.

# 🗁 Load Balancing Best Practices

* Select the correct load-balancing layer.
* Choose an algorithm appropriate for the workload.
* Configure meaningful health checks.
* Deploy redundant load-balancing infrastructure.
* Use TLS for external traffic.
* Protect internal traffic according to security requirements.
* Forward client IP information securely.
* Avoid unnecessary sticky sessions.
* Monitor backend utilization and response latency.
* Configure connection and timeout limits.
* Prevent uncontrolled retry behavior.
* Test backend failure and recovery.
* Validate configuration changes before deployment.
* Monitor load-balancer capacity and network limits.

# 🗁 Load Balancing Checklist

* [ ] Backend servers are registered correctly.
* [ ] Traffic distribution algorithm is configured.
* [ ] Health checks are working.
* [ ] Unhealthy backends are removed from service.
* [ ] HTTPS and TLS settings are configured.
* [ ] Client IP forwarding is handled securely.
* [ ] Connection limits are appropriate.
* [ ] Timeout settings are appropriate.
* [ ] Sticky-session requirements have been evaluated.
* [ ] Load balancer redundancy is implemented.
* [ ] Monitoring and alerting are configured.
* [ ] Backend failure scenarios have been tested.
* [ ] Configuration changes can be rolled back.

# 🗁 Summary

Load balancing distributes incoming traffic across multiple backend resources to improve workload distribution, resource utilization, performance, and availability.

Layer 4 load balancing operates using transport-level information, while Layer 7 load balancing can make decisions based on application-level content.

Common algorithms include Round Robin, Weighted Round Robin, Least Connections, IP Hash, and Least Response Time.

A reliable load-balancing architecture requires health checks, appropriate routing policies, secure client information forwarding, monitoring, and redundancy.

Load balancing is an essential building block of horizontally scalable systems, but it does not replace the need for adequate backend capacity or resilient application design.

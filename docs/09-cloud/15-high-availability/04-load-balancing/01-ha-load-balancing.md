# High Availability Load Balancing

High availability load balancing is the practice of distributing application traffic across multiple resources while ensuring that traffic continues to reach healthy resources when individual components fail.

A load balancer acts as an entry point between clients and backend services. It distributes requests, monitors backend health, and avoids sending new traffic to unhealthy instances.

In cloud architectures, highly available load balancing helps eliminate application-server bottlenecks, reduce single points of failure, support horizontal scaling, and maintain service accessibility during infrastructure disruptions.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Explain the role of load balancing in high availability.
* Understand different load-balancing architectures.
* Distinguish Layer 4 and Layer 7 load balancing.
* Understand common load-balancing algorithms.
* Configure health checks and backend pools.
* Understand active-active and active-passive load balancers.
* Identify load-balancer failure scenarios.
* Design highly available load-balancing architectures.

# 🗁 What Is Load Balancing?

Load balancing distributes incoming requests across multiple backend servers or service instances.

Without load balancing, clients may connect directly to one application server.

```mermaid
flowchart TD
    U[Users] --> A[Single Application Server]
    A --> DB[(Database)]
```

This architecture can create a bottleneck and a single point of failure.

A load-balanced architecture distributes requests across multiple application instances.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Application Server A]
    LB --> B[Application Server B]
    LB --> C[Application Server C]

    A --> DB[(Database)]
    B --> DB
    C --> DB
```

If one backend server becomes unhealthy, the load balancer can stop sending new requests to it while continuing to use healthy servers.

# 🗁 Why Load Balancing Is Important

Load balancing supports high availability by:

* Distributing requests across multiple servers.
* Preventing individual servers from receiving excessive traffic.
* Removing unhealthy backend instances from service.
* Supporting horizontal application scaling.
* Improving resource utilization.
* Enabling rolling deployments.
* Supporting traffic distribution across availability zones.
* Providing a consistent application endpoint.

Load balancing alone does not guarantee high availability. The load balancer, its network dependencies, backend services, and data layer must also be designed for resilience.

# 🗁 Load Balancer Components

A typical load-balancing system contains several components.

**Frontend**

The frontend accepts client connections through an IP address, hostname, port, or listener.

**Listener**

A listener defines the protocol and port on which the load balancer accepts traffic.

Examples:

* HTTP on port 80.
* HTTPS on port 443.
* TCP on port 5432.

**Backend Pool**

The backend pool contains the servers or service instances that receive forwarded requests.

**Health Checker**

The health checker evaluates whether backend resources are available and suitable for receiving traffic.

**Routing Rules**

Routing rules determine which backend receives a particular request.

**Load-Balancing Algorithm**

The algorithm determines how traffic is distributed among eligible backend resources.

# 🗁 High Availability Load-Balancing Architecture

A highly available load-balancing architecture distributes traffic across multiple backend instances and avoids dependence on one load-balancer instance.

```mermaid
flowchart TD
    U[Users] --> DNS[DNS]
    DNS --> VIP[Highly Available Load Balancer Endpoint]

    VIP --> LB1[Load Balancer Node A]
    VIP --> LB2[Load Balancer Node B]

    LB1 --> A[Application Instance A]
    LB1 --> B[Application Instance B]
    LB2 --> A
    LB2 --> B
```

In a managed cloud service, the provider may operate the underlying load-balancer infrastructure. In a self-managed environment, administrators may need to configure redundant load-balancer nodes, health monitoring, and a virtual IP or traffic-management mechanism.

# 🗁 Layer 4 Load Balancing

Layer 4 load balancing operates at the transport layer of the OSI model.

It commonly distributes traffic based on:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol.

Common protocols include TCP and UDP.

Example:

```mermaid
flowchart TD
    U[Client TCP Connection] --> LB[Layer 4 Load Balancer]
    LB --> A[TCP Backend A]
    LB --> B[TCP Backend B]
    LB --> C[TCP Backend C]
```

Advantages:

* Efficient connection handling.
* Lower protocol-processing overhead in many implementations.
* Suitable for TCP and UDP services.
* Useful for database and other non-HTTP traffic.

Limitations:

* Limited application-level request inspection.
* Cannot normally route based on HTTP paths or headers.
* Application-specific routing requires additional mechanisms.

# 🗁 Layer 7 Load Balancing

Layer 7 load balancing operates at the application layer.

For HTTP and HTTPS traffic, it can make routing decisions based on:

* Hostname.
* URL path.
* HTTP headers.
* Cookies.
* Query parameters.
* Application-level rules.

Example:

```mermaid
flowchart TD
    U[HTTP Requests] --> LB[Layer 7 Load Balancer]

    LB -->|/api| API[API Backend]
    LB -->|/admin| ADMIN[Admin Backend]
    LB -->|/shop| SHOP[Shop Backend]
```

Advantages:

* Application-aware routing.
* Path-based routing.
* Host-based routing.
* TLS termination in supported configurations.
* Integration with web application security features.

Limitations:

* Requires more application-level processing.
* Configuration can be more complex.
* Encrypted traffic inspection depends on TLS termination and service configuration.

# 🗁 Layer 4 vs Layer 7 Load Balancing

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI layer | Transport | Application |
| Common protocols | TCP, UDP | HTTP, HTTPS |
| Routing information | IP and port | Host, path, headers, cookies |
| Application awareness | Limited | High |
| Processing overhead | Often lower | Often higher |
| Path-based routing | No | Yes |
| Typical use | TCP services, databases | Web applications and APIs |

Both approaches can be used together in the same architecture.

# 🗁 Load-Balancing Algorithms

A load-balancing algorithm determines how requests or connections are distributed.

**Round Robin**

Distributes requests sequentially across available backend servers.

Example:

```mermaid
flowchart TD
    R[Requests] --> LB[Round Robin]
    LB --> A[Server A]
    LB --> B[Server B]
    LB --> C[Server C]
```

Request sequence:

| Request | Selected server |
|---|---|
| 1 | Server A |
| 2 | Server B |
| 3 | Server C |
| 4 | Server A |
| 5 | Server B |

**Weighted Round Robin**

Distributes traffic according to configured server weights.

For example:

| Server | Weight |
|---|---:|
| Server A | 5 |
| Server B | 3 |
| Server C | 2 |

Server A receives a larger share of traffic than Server B or Server C.

**Least Connections**

Directs new connections to the backend with the fewest active connections.

This is useful when connections have different processing durations.

**Weighted Least Connections**

Considers both active connections and backend capacity weights.

**IP Hash**

Uses a client IP-derived value to select a backend server.

This can provide consistent routing for a client, but it does not guarantee session persistence or work correctly for every traffic pattern.

**Random Selection**

Selects a backend from the available pool using a random distribution strategy.

**Least Response Time**

Selects a backend based on response-time and load information where supported.

# 🗁 Session Persistence

Session persistence, also called sticky sessions, attempts to direct repeated requests from a client to the same backend instance.

Common approaches include:

* Cookie-based persistence.
* Source IP affinity.
* Application-generated session identifiers.
* Consistent hashing.

Example:

```mermaid
flowchart TD
    U[Client] --> LB[Load Balancer]
    LB --> A[Application Server A]
    U -->|Next Request| LB
    LB -->|Same Session Affinity| A
```

Session persistence can help legacy applications that store session information locally.

However, it creates dependencies on individual backend instances.

A more resilient approach is often to store session state in a shared external session store and keep application instances stateless.

# 🗁 Health Checks

Health checks determine whether backend resources should receive traffic.

Common health-check types include:

**TCP Health Check**

Attempts to establish a TCP connection to a configured port.

**HTTP Health Check**

Sends an HTTP request and checks the response status.

**HTTPS Health Check**

Performs an HTTPS request to validate endpoint availability.

**Application Health Check**

Checks application functionality and may validate dependencies such as databases or message queues.

Example HTTP health-check configuration:

```yaml
health_check:
  protocol: HTTP
  path: /health
  port: 8080
  interval_seconds: 10
  timeout_seconds: 5
  healthy_threshold: 2
  unhealthy_threshold: 3
```

This is a conceptual example. Actual configuration fields differ between load-balancing platforms.

# 🗁 Readiness and Liveness

Application health endpoints should distinguish between readiness and liveness.

**Readiness**

Indicates whether an application instance is ready to receive traffic.

An instance may be running but not ready because it is still initializing or cannot access a required dependency.

**Liveness**

Indicates whether an application process is functioning and should continue running.

A failed liveness check may trigger a restart in platforms that support that behavior.

The load balancer should generally use a readiness-oriented check to determine whether a backend should receive new traffic.

# 🗁 Backend Pool Management

A backend pool is the collection of service instances eligible to receive traffic.

Backend pool management involves:

* Registering backend instances.
* Removing unhealthy instances.
* Adding newly deployed instances.
* Defining backend ports.
* Configuring health checks.
* Setting connection limits.
* Defining routing policies.
* Monitoring pool capacity.

A healthy backend pool should have enough capacity to handle the expected workload and supported failure scenarios.

# 🗁 TLS Termination

TLS termination occurs when the load balancer handles the encrypted client connection and forwards traffic to backend services.

A common architecture is:

```mermaid
flowchart TD
    U[HTTPS Client] -->|Encrypted HTTPS| LB[TLS Termination]
    LB -->|HTTP or HTTPS| A[Backend A]
    LB -->|HTTP or HTTPS| B[Backend B]
```

TLS termination can simplify certificate management and centralize certain security controls.

However, encryption between the load balancer and backend may still be required, especially across untrusted networks or sensitive infrastructure boundaries.

# 🗁 High Availability Load Balancer Patterns

Several patterns can provide load-balancer availability.

**Managed Load Balancer**

A cloud provider operates the underlying load-balancing infrastructure and provides a managed endpoint.

Advantages:

* Reduced infrastructure administration.
* Provider-managed service infrastructure.
* Integration with cloud networking and monitoring.
* Simplified scaling in supported services.

**Active-Passive Load Balancers**

One load balancer handles traffic while another standby node is ready to take over.

```mermaid
flowchart TD
    U[Users] --> VIP[Virtual IP]
    VIP --> A[Active Load Balancer]
    A -. Failure .-> B[Passive Load Balancer]
    B --> APP[Backend Application Pool]
```

This pattern requires a reliable mechanism for transferring ownership of the frontend endpoint.

**Active-Active Load Balancers**

Multiple load balancers process traffic simultaneously.

```mermaid
flowchart TD
    U[Users] --> DNS[Traffic Distribution]
    DNS --> A[Load Balancer A]
    DNS --> B[Load Balancer B]

    A --> APP[Shared Backend Pool]
    B --> APP
```

This pattern can distribute load across multiple entry points, but it requires careful health monitoring and traffic-management design.

# 🗁 DNS-Based Load Balancing

DNS-based load balancing distributes clients across multiple IP addresses or endpoints.

Common techniques include:

* Multiple A or AAAA records.
* Weighted DNS records.
* Geographic routing.
* Latency-based routing.
* Failover routing policies.

Example:

```mermaid
flowchart TD
    U[Client] --> DNS[DNS Resolver]
    DNS --> A[Region A Endpoint]
    DNS --> B[Region B Endpoint]
```

DNS-based distribution is useful for geographic traffic management and regional failover.

However, DNS caching and TTL values can delay the effect of changes. DNS failover should not be assumed to redirect every client immediately.

# 🗁 Global and Regional Load Balancing

Regional load balancing distributes traffic among resources inside one region.

Global load balancing distributes traffic among multiple regional endpoints.

```mermaid
flowchart TD
    U[Global Users] --> G[Global Load Balancer]

    G --> R1[Region A Load Balancer]
    G --> R2[Region B Load Balancer]

    R1 --> A[Application Cluster A]
    R2 --> B[Application Cluster B]
```

Global traffic management can support:

* Geographic routing.
* Latency-based routing.
* Regional health checks.
* Disaster recovery.
* Regional capacity distribution.

A global load balancer does not automatically make application data consistent across regions. Database replication and application state must be designed separately.

# 🗁 Load Balancing Across Availability Zones

A multi-zone load-balancing architecture distributes traffic across application instances in different availability zones.

```mermaid
flowchart TD
    U[Users] --> LB[Regional Load Balancer]

    LB --> Z1[Availability Zone A]
    LB --> Z2[Availability Zone B]

    Z1 --> A[Application Instance A]
    Z1 --> B[Application Instance B]

    Z2 --> C[Application Instance C]
    Z2 --> D[Application Instance D]
```

If one zone becomes unavailable, the load balancer should direct traffic to healthy resources in the remaining zones.

The remaining zone capacity must be sufficient to handle the redirected workload.

# 🗁 Cloud Load-Balancing Services

Major cloud platforms provide managed load-balancing services.

**Amazon Web Services**

* Application Load Balancer.
* Network Load Balancer.
* Gateway Load Balancer.
* Elastic Load Balancing.
* Route 53 routing policies.

**Microsoft Azure**

* Azure Load Balancer.
* Application Gateway.
* Azure Front Door.
* Traffic Manager.

**Google Cloud Platform**

* Cloud Load Balancing.
* External Application Load Balancer.
* Internal Application Load Balancer.
* Network Load Balancer.

Select a service based on protocol support, traffic direction, geographic requirements, security needs, and application architecture.

# 🗁 Load Balancing with NGINX

NGINX can distribute HTTP traffic across multiple backend servers.

Example configuration:

```nginx
http {
    upstream application_backend {
        least_conn;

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

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

This configuration distributes requests using the least-connections algorithm.

For production high availability, the NGINX instances themselves must also be deployed redundantly, and backend health and failure behavior must be addressed.

# 🗁 Load Balancing with HAProxy

HAProxy is a widely used proxy and load-balancing solution.

Example configuration:

```haproxy
global
    log stdout format raw local0

defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend http_frontend
    bind *:80
    default_backend application_backend

backend application_backend
    balance roundrobin

    option httpchk GET /health

    server app1 10.0.1.10:8080 check
    server app2 10.0.1.11:8080 check
    server app3 10.0.1.12:8080 check
```

Validate the configuration:

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

Restart or reload the service using the appropriate method for the operating system.

For high availability, HAProxy can be deployed with redundant instances and an appropriate traffic-distribution or virtual-IP mechanism.

# 🗁 Load Balancing and Kubernetes

Kubernetes distributes traffic to application pods through Services and related networking components.

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

Useful commands:

```bash
kubectl get services
kubectl get endpoints
kubectl get endpointslices
kubectl describe service web-service
```

For external traffic, Kubernetes environments may use:

* Ingress controllers.
* Gateway API implementations.
* Cloud-provider load balancers.
* Service meshes.

The availability of these components must also be considered when designing the complete traffic path.

# 🗁 Monitoring Load Balancers

Monitor both load-balancer health and backend application behavior.

Important metrics include:

| Metric | Purpose |
|---|---|
| Request count | Measures incoming traffic |
| Request rate | Measures traffic volume over time |
| Response latency | Measures user-facing performance |
| HTTP 4xx errors | Identifies client-side request failures |
| HTTP 5xx errors | Identifies server-side failures |
| Healthy backend count | Measures available backend capacity |
| Unhealthy backend count | Identifies failing instances |
| Active connections | Measures connection load |
| Connection errors | Identifies connection failures |
| TLS errors | Identifies encryption or certificate issues |
| Backend response time | Measures application processing behavior |

Alert when backend capacity drops below expected levels or when user-facing errors increase.

# 🗁 Common Load-Balancing Problems

| Problem | Possible cause | Troubleshooting |
|---|---|---|
| Backend returns 502 | Backend unavailable or invalid response | Check backend health and logs |
| Backend returns 503 | No healthy backend instances | Inspect health checks and backend pool |
| High latency | Overloaded backend or network | Review latency and resource metrics |
| Uneven traffic distribution | Algorithm or connection behavior | Inspect routing policy and active connections |
| Session loss | Local session state | Use shared session storage |
| TLS errors | Certificate or TLS configuration | Validate certificates and protocols |
| Health checks fail | Incorrect path, port, or expected response | Test the endpoint directly |
| Failover does not work | Load balancer or DNS design issue | Test failure detection and traffic redirection |
| Connection resets | Backend restart or timeout | Inspect connection and timeout configuration |

# 🗁 Security Considerations

Load balancers are important security boundaries.

Recommended controls include:

* Use HTTPS for external client traffic.
* Manage certificates securely.
* Restrict backend access to trusted network paths.
* Configure appropriate security groups and firewall rules.
* Apply rate limiting where supported.
* Validate forwarded client headers.
* Avoid exposing internal backend addresses unnecessarily.
* Monitor suspicious traffic and abnormal request patterns.
* Keep load-balancer software and configurations updated.
* Integrate web application firewall capabilities where appropriate.

Forwarded headers such as `X-Forwarded-For` should be trusted only when supplied through known and controlled proxy infrastructure.

# 🗁 Practical Lab: Configure NGINX Load Balancing

Build a small environment containing:

* One NGINX load balancer.
* Three backend web servers.
* A health endpoint on each backend.
* Access logging enabled.

Tasks:

1. Configure an upstream backend pool.
2. Add the three application servers.
3. Test round-robin distribution.
4. Change the algorithm to least connections.
5. Stop one backend server.
6. Observe how traffic behaves.
7. Restore the backend server.
8. Review NGINX access and error logs.

Useful commands:

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx
curl -I http://localhost/
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

# 🗁 Practical Lab: Design a Highly Available Load-Balancing Architecture

Scenario:

An application serves customers across two availability zones.

Requirements:

* Multiple application instances in each zone.
* A highly available load-balancing endpoint.
* Backend health checks.
* HTTPS support.
* Automatic removal of unhealthy instances.
* Monitoring and alerting.
* Sufficient capacity after one zone fails.

Tasks:

1. Draw the architecture using Mermaid.
2. Identify the load-balancing components.
3. Select Layer 4 or Layer 7 for each traffic path.
4. Define the health-check endpoint.
5. Choose a suitable load-balancing algorithm.
6. Explain how traffic is handled after one instance fails.
7. Explain how traffic is handled after one zone fails.
8. Identify any remaining single points of failure.

# 🗁 Best Practices

* Deploy load balancing across an appropriate availability architecture.
* Use multiple backend instances across independent failure domains.
* Configure meaningful readiness and health checks.
* Select an algorithm that matches workload behavior.
* Maintain sufficient backend capacity during failures.
* Prefer stateless application instances where practical.
* Use shared storage or session management for application state.
* Secure client-to-load-balancer and backend communication.
* Monitor backend health and user-facing latency.
* Test instance and availability-zone failure scenarios.
* Review timeout, retry, and connection-draining settings.
* Document traffic-routing and recovery procedures.

# 🗁 Knowledge Check

1. What is load balancing?
2. How does load balancing improve application availability?
3. What is the difference between Layer 4 and Layer 7 load balancing?
4. How does round-robin distribution work?
5. What is least-connections load balancing?
6. What is session persistence?
7. Why are health checks important?
8. What is the difference between readiness and liveness?
9. How does DNS-based load balancing differ from regional load balancing?
10. Why must the load balancer itself be highly available?

# 🗁 Summary

High availability load balancing distributes traffic across multiple healthy application resources and helps maintain service accessibility during component failures.

It combines traffic distribution, health checks, backend pool management, failover, and appropriate network architecture.

A robust design must protect the load-balancing layer itself, distribute backend resources across independent failure domains, maintain sufficient capacity, and monitor the complete request path from client to application.

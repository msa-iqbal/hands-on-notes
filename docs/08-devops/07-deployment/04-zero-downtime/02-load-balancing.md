# Load Balancing

Load balancing is the process of distributing incoming network traffic across multiple servers, application instances, or infrastructure resources.

It improves application availability, scalability, performance, and fault tolerance by preventing a single server from handling all incoming requests.

Load balancing is an important component of zero-downtime deployment because it allows traffic to be distributed between healthy application instances while other instances are being updated, restarted, or maintained.

# 🗁 Why Load Balancing Matters

Without load balancing, a single application server may become a bottleneck or a single point of failure.

For example, an application running on one server may experience:

* High CPU utilization.
* Memory exhaustion.
* Excessive concurrent connections.
* Slow response times.
* Service interruption during maintenance.
* Complete unavailability when the server fails.

Load balancing distributes traffic across multiple instances to reduce these problems.

### 🖆 Main Benefits

**Scalability**

Distribute traffic across additional application instances as demand increases.

**High availability**

Continue serving requests when individual instances become unavailable.

**Performance**

Prevent one server from receiving an excessive share of incoming requests.

**Fault tolerance**

Detect unhealthy instances and route traffic to available alternatives.

**Maintenance**

Update or restart application instances without taking the entire service offline.

**Resource utilization**

Use available infrastructure resources more efficiently.

# 🗁 Load Balancing Architecture

A load balancer receives client requests and forwards them to available backend servers.

### 🖆 Basic Architecture

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]
    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]
    C --> F[Database]
    D --> F
    E --> F
```

In this architecture:

* Clients send requests to a common entry point.
* The load balancer selects a backend server.
* The selected server processes the request.
* The application returns a response to the client.

The load balancer hides the individual backend addresses from external clients.

# 🗁 Types of Load Balancers

Load balancers can operate at different network layers and use different routing mechanisms.

### 🖆 Layer 4 Load Balancer

A Layer 4 load balancer operates at the transport layer.

It distributes traffic using information such as:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* TCP or UDP protocol.

It does not need to inspect HTTP request paths or application-level content.

Example:

```text
Client
  |
  | TCP :443
  |
Layer 4 Load Balancer
  |
  +---- Server 1
  |
  +---- Server 2
  |
  +---- Server 3
```

Common Layer 4 load-balancing technologies include:

* HAProxy in TCP mode.
* Linux IPVS.
* AWS Network Load Balancer.
* TCP proxy configurations.

### 🖆 Layer 7 Load Balancer

A Layer 7 load balancer operates at the application layer.

It can inspect application-level information such as:

* HTTP methods.
* URL paths.
* Hostnames.
* Headers.
* Cookies.
* Query parameters.

Example:

```text
/api/users     -> API Server
/api/products  -> Product Service
/images        -> Static Content Server
/admin         -> Admin Application
```

Layer 7 load balancing is useful for routing traffic based on application requirements.

Common technologies include:

* Nginx.
* HAProxy in HTTP mode.
* Envoy.
* AWS Application Load Balancer.

### 🖆 Layer 4 vs Layer 7

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI layer | Transport | Application |
| Protocol awareness | TCP/UDP | HTTP and other application protocols |
| Routing information | IP and ports | URLs, headers, hostnames |
| Content inspection | No application inspection | Application-level inspection |
| TLS termination | Depends on implementation | Commonly supported |
| Routing flexibility | Lower | Higher |
| Typical use | TCP/UDP distribution | HTTP routing and application traffic |

# 🗁 Load Balancing Algorithms

A load-balancing algorithm determines how incoming requests are distributed across backend servers.

### 🖆 Round Robin

Distributes requests sequentially across available servers.

Example:

```text
Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C
Request 4 -> Server A
Request 5 -> Server B
Request 6 -> Server C
```

This is simple and works well when backend servers have similar capacity and request-processing costs.

### 🖆 Weighted Round Robin

Distributes requests according to assigned server weights.

Example:

```text
Server A: Weight 5
Server B: Weight 3
Server C: Weight 2
```

Approximate distribution:

```text
Server A: 50%
Server B: 30%
Server C: 20%
```

This is useful when backend servers have different processing capacities.

### 🖆 Least Connections

Routes new connections to the server with the fewest active connections.

Example:

```text
Server A: 20 active connections
Server B: 10 active connections
Server C: 15 active connections

New connection -> Server B
```

This is useful when connections have significantly different lifetimes.

### 🖆 Weighted Least Connections

Combines server capacity weights with active connection counts.

Servers with greater capacity can handle proportionally more connections.

### 🖆 IP Hash

Uses the client's IP address to select a backend server.

This can provide a degree of client-to-server consistency.

Example:

```text
Client A -> Server 1
Client B -> Server 2
Client C -> Server 3
```

IP hash does not guarantee permanent session persistence. Changes in backend membership, client addresses, or hashing configuration may change server selection.

### 🖆 Least Response Time

Selects a backend based on response-time measurements, often combined with active connection information.

This can help distribute requests toward servers currently responding more quickly.

### 🖆 Random Selection

Selects an available backend randomly.

Some implementations use power-of-two choices, where two servers are selected and the less-loaded one receives the request.

### 🖆 Algorithm Comparison

| Algorithm | Selection Method | Suitable Scenario |
|---|---|---|
| Round Robin | Sequential | Similar backend capacity |
| Weighted Round Robin | Server weights | Different backend capacities |
| Least Connections | Fewest active connections | Variable connection duration |
| Weighted Least Connections | Connections and weights | Unequal backend capacity |
| IP Hash | Client IP hash | Some session affinity requirements |
| Least Response Time | Response-time measurements | Variable backend performance |
| Random | Random backend selection | Simple distribution |

# 🗁 Load Balancing with Nginx

Nginx can operate as a reverse proxy and HTTP load balancer.

It accepts incoming HTTP requests and distributes them across configured upstream servers.

### 🖆 Basic Nginx Configuration

Create or edit an Nginx configuration:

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

Nginx uses round robin by default when distributing requests across upstream servers.

### 🖆 Configure Weighted Round Robin

```nginx
upstream backend_servers {
    server 127.0.0.1:3001 weight=5;
    server 127.0.0.1:3002 weight=3;
    server 127.0.0.1:3003 weight=2;
}
```

Servers receive traffic according to their configured weights.

### 🖆 Configure Least Connections

```nginx
upstream backend_servers {
    least_conn;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

Nginx selects the eligible backend with the fewest active connections.

### 🖆 Configure IP Hash

```nginx
upstream backend_servers {
    ip_hash;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}
```

Requests from the same client IP are generally mapped consistently while the upstream membership and configuration remain stable.

### 🖆 Configure Backup Servers

```nginx
upstream backend_servers {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;

    server 127.0.0.1:3003 backup;
}
```

A backup server receives traffic when primary servers are unavailable according to Nginx's upstream selection behavior.

### 🖆 Validate and Reload Nginx

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

# 🗁 Load Balancing with HAProxy

HAProxy is a high-performance load balancer and reverse proxy that supports TCP and HTTP traffic.

### 🖆 Basic HAProxy Configuration

Example configuration:

```haproxy
global
    log stdout format raw local0

defaults
    mode http
    log global

    timeout connect 5s
    timeout client 30s
    timeout server 30s

frontend http_front
    bind *:80

    default_backend app_servers

backend app_servers
    balance roundrobin

    server app1 127.0.0.1:3001 check
    server app2 127.0.0.1:3002 check
    server app3 127.0.0.1:3003 check
```

### 🖆 Configure Least Connections

```haproxy
backend app_servers
    balance leastconn

    server app1 127.0.0.1:3001 check
    server app2 127.0.0.1:3002 check
    server app3 127.0.0.1:3003 check
```

### 🖆 Configure HTTP Health Checks

```haproxy
backend app_servers
    option httpchk GET /health

    http-check expect status 200

    server app1 127.0.0.1:3001 check
    server app2 127.0.0.1:3002 check
    server app3 127.0.0.1:3003 check
```

HAProxy periodically checks backend health and can remove failed servers from normal traffic distribution.

# 🗁 Load Balancing in Docker

Dockerized applications can run multiple containers behind a reverse proxy or load balancer.

### 🖆 Multiple Application Containers

Example Compose configuration:

```yaml
services:
  app1:
    image: my-app:latest
    environment:
      INSTANCE_NAME: app1

  app2:
    image: my-app:latest
    environment:
      INSTANCE_NAME: app2

  app3:
    image: my-app:latest
    environment:
      INSTANCE_NAME: app3

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app1
      - app2
      - app3
```

### 🖆 Nginx Upstream for Compose

```nginx
upstream app_backend {
    server app1:3000;
    server app2:3000;
    server app3:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://app_backend;
    }
}
```

Docker Compose provides service-name DNS resolution within its network.

The Nginx configuration uses service names rather than container IP addresses.

For production deployments, ensure the proxy can resolve and track changing backend addresses appropriately. A static upstream configuration may require reloads or additional service-discovery integration when container membership changes.

# 🗁 Load Balancing in Kubernetes

Kubernetes provides service-level traffic distribution and integrates with external load-balancing infrastructure.

### 🖆 Kubernetes Service

A Kubernetes Service provides a stable network endpoint for a group of Pods.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: app-service

spec:
  type: ClusterIP

  selector:
    app: my-app

  ports:
    - name: http
      port: 80
      targetPort: 3000
      protocol: TCP
```

The Service distributes connections among eligible backend Pods through the cluster networking implementation.

### 🖆 Kubernetes LoadBalancer Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: app-loadbalancer

spec:
  type: LoadBalancer

  selector:
    app: my-app

  ports:
    - port: 80
      targetPort: 3000
      protocol: TCP
```

In a supported cloud environment, Kubernetes integrates with the cloud provider to provision an external load balancer.

In local or bare-metal clusters, an additional implementation may be needed to provide external load-balancer functionality.

### 🖆 Kubernetes Ingress

Ingress provides HTTP and HTTPS routing rules for services.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: app-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: example.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: app-service

                port:
                  number: 80
```

An Ingress resource defines routing rules. An Ingress controller must be installed to implement those rules.

### 🖆 Kubernetes Service vs Ingress

| Feature | Service | Ingress |
|---|---|---|
| Main responsibility | Stable service endpoint | HTTP/HTTPS routing |
| Traffic type | TCP/UDP and supported protocols | HTTP/HTTPS |
| Service discovery | Yes | Routes to Services |
| Host-based routing | Not inherently | Yes |
| Path-based routing | Not inherently | Yes |
| External exposure | Depends on Service type | Through an Ingress controller |

# 🗁 Session Persistence

Session persistence, also called sticky sessions, attempts to route requests from a client to the same backend instance.

It is useful when an application stores session state locally on individual servers.

### 🖆 Why Session Persistence Is Needed

Consider an application with three backend servers:

```text
Request 1 -> Server A
Request 2 -> Server A
Request 3 -> Server B
```

If the session exists only in Server A's memory, Server B may not recognize the user's session.

This can result in unexpected logouts or inconsistent application behavior.

### 🖆 Cookie-Based Persistence

A load balancer can use a cookie to identify the backend associated with a session.

Example Nginx Plus configuration:

```nginx
upstream backend {
    zone backend 64k;

    server 127.0.0.1:3001;
    server 127.0.0.1:3002;

    sticky cookie srv_id expires=1h path=/;
}
```

Cookie-based persistence is implementation-specific and is not available in every Nginx edition.

### 🖆 Shared Session Storage

A more scalable architecture stores sessions in a shared external system.

Examples:

* Redis.
* Database-backed sessions.
* Distributed session storage.

```mermaid
flowchart TD
    A[Client] --> B[Load Balancer]
    B --> C[Application 1]
    B --> D[Application 2]
    B --> E[Application 3]
    C --> F[Shared Redis Session Store]
    D --> F
    E --> F
```

Shared session storage allows requests to reach different application instances without losing session state.

Stateless authentication mechanisms, such as appropriately designed signed tokens, can also reduce the need for centralized session storage.

# 🗁 TLS Termination and Load Balancing

A load balancer can terminate TLS connections and forward requests to backend servers.

This reduces the need for every application instance to handle public TLS connections independently.

### 🖆 TLS Termination Architecture

```mermaid
flowchart TD
    A[HTTPS Client] --> B[Load Balancer]
    B --> C[TLS Decryption]
    C --> D[HTTP or HTTPS Backend Connection]
    D --> E[Application Server]
```

### 🖆 Nginx TLS Configuration

```nginx
upstream backend {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 443 ssl;

    server_name example.com;

    ssl_certificate /etc/ssl/certs/example.crt;
    ssl_certificate_key /etc/ssl/private/example.key;

    location / {
        proxy_pass http://backend;

        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

For sensitive environments, encrypt traffic between the load balancer and backend servers as well.

This is commonly called TLS re-encryption or end-to-end TLS.

# 🗁 High Availability for Load Balancers

A load balancer can itself become a single point of failure.

If the only load balancer stops working, clients may lose access to all backend servers even when those servers are healthy.

High-availability architectures address this problem.

### 🖆 Active-Passive Load Balancing

Two load balancers operate in an active-passive configuration.

```mermaid
flowchart TD
    A[Clients] --> B[Virtual IP]
    B --> C[Active Load Balancer]
    B -. Failover .-> D[Passive Load Balancer]
    C --> E[Application Servers]
    D --> E
```

The passive load balancer takes over when the active instance fails.

Technologies such as Keepalived and VRRP can help implement virtual IP failover.

### 🖆 Active-Active Load Balancing

Multiple load balancers handle traffic simultaneously.

```mermaid
flowchart TD
    A[Clients] --> B[DNS or External Load Balancer]
    B --> C[Load Balancer 1]
    B --> D[Load Balancer 2]
    C --> E[Application Cluster]
    D --> E
```

This architecture can provide additional capacity and fault tolerance.

The external entry point must also be highly available.

# 🗁 Load Balancing and Zero-Downtime Deployment

Load balancing is fundamental to deploying application versions without interrupting users.

### 🖆 Rolling Deployment

During a rolling deployment, new instances are introduced gradually.

```mermaid
flowchart TD
    A[Production Traffic] --> B[Load Balancer]
    B --> C[Old Instance 1]
    B --> D[Old Instance 2]
    B --> E[New Instance 1]
    E --> F[Health Check]
    F --> G{Healthy?}
    G -->|Yes| H[Receive Production Traffic]
    G -->|No| I[Exclude from Traffic]
```

The load balancer sends traffic only to eligible instances.

### 🖆 Blue-Green Deployment

Two separate environments run different application versions.

```mermaid
flowchart TD
    A[Users] --> B[Load Balancer]
    B --> C[Blue Environment]
    B -. Traffic Switch .-> D[Green Environment]
    C --> E[Application Version 1]
    D --> F[Application Version 2]
```

The load balancer or traffic-management layer switches requests to the new environment after validation.

The old environment can remain available for rollback.

### 🖆 Graceful Backend Removal

Before terminating an application instance:

1. Mark the instance as unavailable for new traffic.
2. Allow existing requests to finish.
3. Wait for active connections to drain.
4. Stop the application gracefully.
5. Remove the instance from the deployment.

This process is known as connection draining or graceful deregistration.

# 🗁 Load Balancing Best Practices

### 🖆 Choose the Correct Algorithm

Select an algorithm based on application behavior, backend capacity, and connection duration.

### 🖆 Enable Health Checks

Avoid routing traffic to failed or unresponsive backend instances.

### 🖆 Use Multiple Load Balancers

Prevent the load-balancing layer from becoming a single point of failure.

### 🖆 Monitor Backend Performance

Track response times, connection counts, error rates, and resource utilization.

### 🖆 Use Appropriate Timeouts

Configure connection, request, and backend response timeouts according to application requirements.

### 🖆 Preserve Client Information

Forward client IP information using trusted proxy headers when required.

Only trust forwarding headers from known proxies.

### 🖆 Handle Session State Correctly

Prefer stateless application instances or shared session storage when possible.

### 🖆 Configure TLS Properly

Use valid certificates and protect communication between infrastructure components.

### 🖆 Support Graceful Draining

Allow existing requests to finish before terminating backend instances.

### 🖆 Test Failover Behavior

Simulate backend and load-balancer failures to verify recovery mechanisms.

# 🗁 Practical Exercises

### 🖆 Exercise: Nginx Load Balancing

1. Create three Node.js application instances.
2. Run each instance on a different port.
3. Configure Nginx as a reverse proxy.
4. Add all three instances to an upstream group.
5. Test round-robin distribution.
6. Configure weighted round robin.
7. Configure least connections.
8. Stop one backend and observe the behavior.

### 🖆 Exercise: HAProxy Load Balancing

1. Install HAProxy.
2. Create three application backends.
3. Configure an HTTP frontend.
4. Configure round-robin distribution.
5. Enable backend health checks.
6. Stop one backend.
7. Inspect HAProxy backend status.
8. Restore the backend and verify recovery.

### 🖆 Exercise: Docker Compose Load Balancing

1. Create three application services.
2. Configure a shared Docker network.
3. Add Nginx as a reverse proxy.
4. Configure upstream service names.
5. Start the Compose project.
6. Send repeated HTTP requests.
7. Observe which instances process requests.
8. Restart an application container.

### 🖆 Exercise: Kubernetes Load Balancing

1. Create a Deployment with three replicas.
2. Configure a ClusterIP Service.
3. Create an Ingress resource.
4. Install or configure an Ingress controller.
5. Access the application through the Ingress endpoint.
6. Scale the Deployment.
7. Delete one Pod.
8. Verify that traffic continues reaching healthy Pods.

### 🖆 Exercise: Zero-Downtime Deployment

1. Deploy an application with multiple replicas.
2. Place a load balancer in front of the application.
3. Configure readiness checks.
4. Deploy a new application version.
5. Observe backend membership during deployment.
6. Verify that unhealthy instances receive no new traffic.
7. Test graceful connection draining.
8. Confirm that requests continue succeeding during the update.

# 🗁 Key Takeaways

* Load balancing distributes traffic across multiple backend instances.
* Layer 4 load balancing operates at the transport layer.
* Layer 7 load balancing routes traffic using application-level information.
* Round robin, weighted round robin, least connections, and IP hash are common algorithms.
* Nginx and HAProxy provide reverse-proxy and load-balancing capabilities.
* Dockerized applications can use a reverse proxy to distribute traffic between containers.
* Kubernetes Services and Ingress controllers provide different traffic-management capabilities.
* Session persistence can maintain backend affinity, while shared session storage supports stateless distribution.
* TLS termination centralizes certificate handling at the load-balancing layer.
* High-availability load balancers reduce infrastructure single points of failure.
* Connection draining allows existing requests to complete during maintenance.
* Health checks and load balancing work together to support reliable zero-downtime deployments.

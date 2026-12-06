# NGINX Load Balancing

Load balancing distributes incoming client requests across multiple backend servers instead of sending all traffic to a single application instance.

NGINX supports load balancing through the `upstream` context and the `proxy_pass` directive. It can distribute requests using different algorithms, configure backend weights, handle unavailable servers, and maintain application availability across multiple instances.

Load balancing is an important component of scalable infrastructure because it improves resource utilization, supports horizontal scaling, and reduces dependence on individual application servers.

# 🗁 Learning Objectives

By completing this document, you will understand how to:

* Understand load balancing and its architecture.
* Configure NGINX upstream server groups.
* Use round-robin load balancing.
* Configure weighted load balancing.
* Use least-connections distribution.
* Configure IP hash-based distribution.
* Understand backend health and failure handling.
* Configure backup and connection limits.
* Understand session persistence considerations.
* Monitor and troubleshoot load-balanced applications.

# 🗁 What Is Load Balancing?

Load balancing distributes network traffic across multiple backend servers.

Instead of allowing one application server to handle every request, a load balancer distributes requests among several instances.

Example:

```mermaid
flowchart TD
    A["Clients"] --> B["NGINX Load Balancer"]
    B --> C["Application Server 1"]
    B --> D["Application Server 2"]
    B --> E["Application Server 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
```

For example, three Node.js application instances may run on:

| Backend | Address |
|---|---|
| Server 1 | `10.0.0.11:3000` |
| Server 2 | `10.0.0.12:3000` |
| Server 3 | `10.0.0.13:3000` |

NGINX receives requests and forwards them to these backend servers according to the selected load-balancing method.

# 🗁 Why Use Load Balancing?

**Scalability**

* Add more application instances as traffic increases.
* Distribute processing across multiple machines.
* Support horizontal scaling.

**Availability**

* Reduce dependence on a single application instance.
* Continue serving requests when an eligible backend becomes unavailable.
* Support maintenance with reduced service interruption.

**Performance**

* Distribute processing workloads.
* Reduce individual backend pressure.
* Improve resource utilization.

**Operational Flexibility**

* Deploy new application versions gradually.
* Separate application infrastructure from public entry points.
* Support multiple backend environments.

# 🗁 NGINX Upstream Context

The `upstream` context defines a named group of backend servers.

It belongs inside the `http` context.

Example:

```nginx
http {
    upstream backend {
        server 10.0.0.11:3000;
        server 10.0.0.12:3000;
        server 10.0.0.13:3000;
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

Important components:

| Component | Purpose |
|---|---|
| `upstream` | Defines a backend server group |
| `backend` | Name of the upstream group |
| `server` | Defines an individual backend |
| `proxy_pass` | Forwards requests to the upstream group |

The upstream group can be referenced by multiple server blocks or locations.

# 🗁 Round Robin Load Balancing

Round Robin is the default NGINX load-balancing method.

Requests are distributed across available backend servers in sequence.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://backend;
    }
}
```

Simplified request distribution:

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["NGINX"]
    B --> C["Request 1 → Server 1"]
    B --> D["Request 2 → Server 2"]
    B --> E["Request 3 → Server 3"]
    B --> F["Request 4 → Server 1"]
    B --> G["Request 5 → Server 2"]
```

Round Robin works well when backend servers have similar processing capacity.

However, it does not account for the actual number of active requests or differences in server performance.

# 🗁 Weighted Load Balancing

Weighted Round Robin assigns different traffic proportions to backend servers.

Use the `weight` parameter.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000 weight=5;
    server 10.0.0.12:3000 weight=3;
    server 10.0.0.13:3000 weight=2;
}
```

The configured weights represent a distribution ratio of:

| Backend | Weight | Approximate Share |
|---|---:|---:|
| Server 1 | 5 | 50% |
| Server 2 | 3 | 30% |
| Server 3 | 2 | 20% |

The total weight is:

\[
5 + 3 + 2 = 10
\]

The expected share for a server is:

\[
\text{Traffic Share} =
\frac{\text{Server Weight}}{\text{Total Weight}}
\times 100
\]

Weighted distribution is useful when backend servers have different CPU, memory, or processing capacities.

# 🗁 Least Connections Load Balancing

Least Connections distributes new requests to the backend with the fewest active connections.

Enable it using:

```nginx
upstream backend {
    least_conn;

    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}
```

Architecture:

```mermaid
flowchart TD
    A["New Request"] --> B["NGINX"]
    B --> C["Check Active Connections"]
    C --> D["Server 1: 12"]
    C --> E["Server 2: 5"]
    C --> F["Server 3: 9"]
    B --> G["Select Server 2"]
```

This method is useful when requests have different processing durations.

For example:

* One request may finish in 50 milliseconds.
* Another may take 10 seconds.
* Another may remain open for several minutes.

Least Connections considers active connections rather than simply rotating requests.

When server weights are configured, NGINX uses weighted least-connections behavior.

# 🗁 IP Hash Load Balancing

IP Hash attempts to send requests from the same client IP address to the same backend server.

Enable it using:

```nginx
upstream backend {
    ip_hash;

    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}
```

Simplified architecture:

```mermaid
flowchart TD
    A["Client IP: 192.0.2.10"] --> B["NGINX"]
    B --> C["IP Hash"]
    C --> D["Backend Server 2"]
    E["Same Client IP"] --> B
    D --> F["Backend Server 2"]
```

This can provide basic session affinity, but it does not guarantee reliable application-session persistence.

Important considerations:

* Many users may share one public IP through NAT.
* Mobile clients may change IP addresses.
* Backend membership changes can alter mappings.
* Session state stored only in one backend can become unavailable.

For robust session handling, shared session storage is generally preferable.

# 🗁 Generic Hash Load Balancing

NGINX supports hash-based distribution using a selected key.

Example:

```nginx
upstream backend {
    hash $request_uri consistent;

    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000;
}
```

This configuration uses the request URI as the hash key.

The `consistent` parameter enables consistent hashing, which can reduce key remapping when backend membership changes.

Hash-based distribution is useful when requests associated with the same key should generally reach the same backend.

Possible keys include:

* Client IP address.
* Request URI.
* A cookie value.
* An application-specific identifier.

The selected key should match the application's routing and state requirements.

# 🗁 Compare Load Balancing Algorithms

| Algorithm | Distribution Method | Common Use |
|---|---|---|
| Round Robin | Sequential distribution | Similar backend capacity |
| Weighted Round Robin | Distribution according to configured weights | Different backend capacities |
| Least Connections | Fewest active connections | Different request durations |
| IP Hash | Based on client IP | Basic client affinity |
| Generic Hash | Based on a selected key | Key-based routing |

There is no universally best algorithm. The appropriate method depends on backend capacity, workload characteristics, connection duration, and application state.

# 🗁 Configure Backend Server Weights and Parameters

NGINX supports additional parameters for upstream servers.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000 weight=5 max_conns=100;
    server 10.0.0.12:3000 weight=3 max_conns=80;
    server 10.0.0.13:3000 weight=2 max_conns=50;
}
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `weight` | Controls relative traffic distribution |
| `max_conns` | Limits active connections to a server |
| `max_fails` | Defines unsuccessful attempts within a failure window |
| `fail_timeout` | Defines the failure window and temporary unavailable period |
| `backup` | Marks a server as a backup server |
| `down` | Marks a server as unavailable |

The behavior of `max_conns` also depends on worker configuration and shared-memory zone settings.

# 🗁 Backend Failure Handling

NGINX can temporarily avoid upstream servers that repeatedly fail.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.12:3000 max_fails=3 fail_timeout=30s;
    server 10.0.0.13:3000 max_fails=3 fail_timeout=30s;
}
```

This configuration specifies that a server can be considered unavailable for 30 seconds after three unsuccessful attempts within the failure window.

Important directives:

* `max_fails`: Number of unsuccessful attempts.
* `fail_timeout`: Time window for counting failures and the duration the server is considered unavailable.

These mechanisms are passive health checks. NGINX observes failures during normal request processing.

They do not continuously probe every backend independently.

# 🗁 Backup Servers

A backup server receives requests when primary upstream servers are unavailable.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;

    server 10.0.0.13:3000 backup;
}
```

Architecture:

```mermaid
flowchart TD
    A["Incoming Request"] --> B["NGINX"]
    B --> C["Primary Server 1"]
    B --> D["Primary Server 2"]
    C --> E{"Primary Availability"}
    D --> E
    E -->|"Available"| F["Serve Request"]
    E -->|"No Eligible Primary"| G["Backup Server"]
```

Backup servers are useful for:

* Disaster recovery.
* Reduced-capacity service.
* Maintenance scenarios.
* Secondary application infrastructure.

A backup server is not a substitute for a complete high-availability architecture.

# 🗁 Passive Health Checks

Open-source NGINX supports passive upstream failure detection.

It observes connection failures and unsuccessful responses during normal traffic.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000 max_fails=2 fail_timeout=10s;
    server 10.0.0.12:3000 max_fails=2 fail_timeout=10s;
}
```

Possible failure conditions include:

* Connection errors.
* Connection timeouts.
* Invalid upstream responses.
* Selected HTTP response codes when configured through `proxy_next_upstream`.

Example:

```nginx
location / {
    proxy_pass http://backend;

    proxy_next_upstream error timeout http_502 http_503 http_504;
}
```

NGINX can retry eligible requests against another upstream server when the configured failure conditions occur.

Retry behavior depends on the request method, whether a request has already been sent to the upstream, and the configured retry rules.

For non-idempotent requests such as payment submissions, retry behavior requires particular care because the backend may have processed a request even when its response was lost.

# 🗁 Active Health Checks

Active health checks periodically send independent health-check requests to backend servers.

NGINX Plus provides native active upstream health checks.

Example NGINX Plus configuration:

```nginx
upstream backend {
    zone backend 64k;

    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;

        health_check uri=/health;
    }
}
```

The `health_check` directive requires the appropriate NGINX Plus functionality.

Open-source NGINX users can implement external health monitoring or use an orchestration platform to manage backend health and service discovery.

# 🗁 Shared Upstream Memory Zone

The `zone` directive creates shared memory for upstream configuration and runtime state.

Example:

```nginx
upstream backend {
    zone backend 64k;

    server 10.0.0.11:3000 max_conns=100;
    server 10.0.0.12:3000 max_conns=100;
}
```

A shared memory zone allows worker processes to share upstream state.

This is particularly important for certain connection limits and advanced upstream features.

# 🗁 Configure Keepalive Connections

Upstream keepalive connections allow NGINX worker processes to reuse idle connections to backend servers.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;

    keepalive 32;
}
```

Configure the proxy location:

```nginx
location / {
    proxy_pass http://backend;

    proxy_http_version 1.1;

    proxy_set_header Connection "";
}
```

The `keepalive` value controls the maximum number of idle upstream connections retained by each worker process.

It does not set a global maximum for all active backend connections.

Connection reuse can reduce connection establishment overhead, especially for applications receiving frequent requests.

# 🗁 Session Persistence

Session persistence, also called session affinity or sticky sessions, attempts to direct related requests to the same backend.

It can be important when application sessions are stored in local server memory.

Common approaches include:

* IP Hash.
* Cookie-based affinity.
* Consistent hashing.
* Shared session storage.

Example IP Hash configuration:

```nginx
upstream backend {
    ip_hash;

    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
}
```

However, local session storage creates operational dependencies on individual application servers.

A more scalable architecture uses centralized session storage, such as Redis, or stateless authentication mechanisms.

With shared session storage, any healthy backend can process a request without relying on the client returning to the same server.

# 🗁 Load Balancing with HTTPS

NGINX can accept HTTPS traffic and distribute decrypted HTTP requests to backend applications.

Example:

```nginx
upstream backend {
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
}

server {
    listen 443 ssl;

    server_name example.com;

    ssl_certificate /etc/ssl/certs/example.crt;

    ssl_certificate_key /etc/ssl/private/example.key;

    location / {
        proxy_pass http://backend;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This architecture uses TLS between the client and NGINX.

If backend communication crosses an untrusted network, configure TLS between NGINX and the backend servers as well.

# 🗁 Complete Load Balancing Configuration

The following example combines weighted distribution, backend failure handling, upstream keepalive, and proxy headers.

```nginx
upstream application_backend {
    least_conn;

    zone application_backend 64k;

    server 10.0.0.11:3000 weight=3 max_conns=100 max_fails=3 fail_timeout=30s;

    server 10.0.0.12:3000 weight=2 max_conns=80 max_fails=3 fail_timeout=30s;

    server 10.0.0.13:3000 backup;

    keepalive 32;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://application_backend;

        proxy_http_version 1.1;

        proxy_set_header Connection "";

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;

        proxy_send_timeout 60s;

        proxy_read_timeout 60s;

        proxy_next_upstream error timeout http_502 http_503 http_504;
    }
}
```

This configuration assumes that:

* All backend addresses are reachable from NGINX.
* The upstream servers provide compatible application responses.
* The backup server is intended for fallback traffic.
* Backend applications can handle requests independently.
* The NGINX installation supports the configured upstream directives.

# 🗁 Load Balancing in Docker

Docker can run multiple instances of an application.

Example architecture:

```mermaid
flowchart TD
    A["Client"] --> B["NGINX Container"]
    B --> C["Application Container 1"]
    B --> D["Application Container 2"]
    B --> E["Application Container 3"]
    C --> F["Docker Network"]
    D --> F
    E --> F
```

A Docker Compose example:

```yaml
services:
  nginx:
    image: nginx:1.28
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app1
      - app2

  app1:
    image: my-application:latest

  app2:
    image: my-application:latest
```

An upstream configuration can reference service names:

```nginx
events {
    worker_connections 1024;
}

http {
    upstream backend {
        server app1:3000;
        server app2:3000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

Docker Compose provides service-name resolution on its networks.

The application containers must listen on the configured container port and share the network with NGINX.

# 🗁 Load Balancing in Kubernetes

Kubernetes provides built-in Service load balancing for workloads.

A Kubernetes Service distributes traffic across eligible Pods.

Example architecture:

```mermaid
flowchart TD
    A["External Client"] --> B["Ingress Controller"]
    B --> C["Kubernetes Service"]
    C --> D["Pod 1"]
    C --> E["Pod 2"]
    C --> F["Pod 3"]
```

In Kubernetes, application scaling is commonly managed through Deployments:

```bash
kubectl scale deployment web-app --replicas=3
```

Inspect the Pods:

```bash
kubectl get pods -o wide
```

Inspect the Service:

```bash
kubectl get service
```

NGINX can be used as an Ingress controller or as a standalone reverse proxy, depending on the deployment architecture.

Kubernetes Services and NGINX upstream groups solve related but different infrastructure problems.

# 🗁 Monitor Load-Balanced Applications

Monitoring helps identify backend failures and uneven traffic distribution.

Useful commands:

Check NGINX status:

```bash
sudo systemctl status nginx
```

Inspect access logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

Inspect error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Test individual backends:

```bash
curl -I http://10.0.0.11:3000
```

```bash
curl -I http://10.0.0.12:3000
```

Inspect listening connections:

```bash
sudo ss -antp
```

Check backend resource usage:

```bash
top
```

For more advanced monitoring, consider:

* Prometheus metrics.
* Grafana dashboards.
* Centralized access logs.
* Backend health endpoints.
* Application response-time metrics.
* Error-rate monitoring.

NGINX Open Source does not provide every advanced upstream monitoring capability available in NGINX Plus, so external monitoring is commonly used.

# 🗁 Common Load Balancing Problems

**502 Bad Gateway**

Possible causes:

* Backend service is stopped.
* Incorrect backend address or port.
* Connection refused.
* Invalid upstream response.

Test each backend independently.

**504 Gateway Timeout**

Possible causes:

* Slow application processing.
* Backend database delays.
* Network latency.
* Insufficient timeout configuration.

Investigate the backend before changing timeout values.

**One Server Receives Most Requests**

Possible causes:

* Weighted distribution is configured.
* Other backends are unavailable.
* Session affinity is enabled.
* Request distribution is being interpreted from a small sample.

Inspect upstream configuration and backend logs.

**Backend Server Does Not Receive Traffic**

Possible causes:

* Incorrect server address.
* Backend port is not listening.
* Firewall restrictions.
* Incorrect upstream group reference.
* Backend marked as unavailable.

Test backend connectivity from the NGINX host:

```bash
curl -v http://10.0.0.11:3000
```

**Sessions Are Lost Between Requests**

Possible causes:

* Session data exists only in one backend.
* Requests reach different application instances.
* Session affinity is not configured.
* Shared session storage is unavailable.

Use centralized session storage or a suitable session-persistence strategy.

# 🗁 Load Balancing Best Practices

* Use multiple backend instances for critical applications.
* Select algorithms based on workload characteristics.
* Avoid relying on local in-memory sessions.
* Configure appropriate connection and timeout limits.
* Use passive or active health monitoring as appropriate.
* Monitor backend response times and error rates.
* Protect backend servers from direct public access.
* Test failover behavior before production deployment.
* Use shared storage for stateful application data.
* Validate configuration before reloading NGINX.
* Avoid retrying non-idempotent requests without application-level safeguards.
* Maintain enough backend capacity to handle server failures.

# 🗁 Practical Exercises

**Exercise 1: Basic Round Robin**

Create three backend application instances and distribute requests using the default round-robin method.

**Exercise 2: Weighted Distribution**

Configure backend weights of `5`, `3`, and `2`. Observe how traffic is distributed over a sufficiently large sample.

**Exercise 3: Least Connections**

Configure `least_conn` and test with requests that have different response durations.

**Exercise 4: IP Hash**

Configure `ip_hash` and observe how repeated requests from the same client are routed.

**Exercise 5: Backup Server**

Configure two primary servers and one backup server. Stop both primary services and observe fallback behavior.

**Exercise 6: Backend Failure**

Stop one backend and observe how NGINX handles requests and records upstream failures.

**Exercise 7: Docker Load Balancing**

Run two application containers behind NGINX using Docker Compose service discovery.

**Exercise 8: Shared Sessions**

Deploy multiple application instances with Redis-backed sessions and verify that user sessions remain available across backend instances.

# 🗁 Key Takeaways

* Load balancing distributes requests across multiple backend servers.
* NGINX uses the `upstream` context to define backend groups.
* Round Robin is the default load-balancing method.
* Weighted distribution accounts for differences in backend capacity.
* Least Connections considers active backend connections.
* IP Hash provides basic client-based affinity.
* Generic Hash distributes requests using a selected key.
* Passive health checks detect failures during normal request processing.
* Active health checks are available through NGINX Plus.
* Backup servers provide a fallback when primary servers are unavailable.
* Keepalive connections reduce repeated upstream connection overhead.
* Centralized session storage improves horizontal scalability.
* Docker and Kubernetes provide additional service discovery and workload management capabilities.

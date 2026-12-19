# Load Balancing Fundamentals

Load balancing is a technique used to distribute incoming network traffic or application workloads across multiple backend servers, instances, containers, or services.

Instead of sending every request to a single server, a load balancer distributes requests among available backend resources.

This improves application availability, scalability, performance, and fault tolerance.

Load balancing is widely used in cloud architectures, web applications, APIs, microservices, database systems, and enterprise infrastructure.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain load balancing and its purpose.
* Understand load balancer architecture.
* Identify common load balancing components.
* Understand different load balancing algorithms.
* Differentiate Layer 4 and Layer 7 load balancing.
* Understand health checks and backend pools.
* Explain session persistence.
* Understand high availability and failover.
* Compare cloud load balancing services.
* Configure and test a basic load balancing environment.

# 🗁 What Is Load Balancing?

Load balancing distributes incoming traffic across multiple backend resources to prevent a single server from handling all requests.

Consider an application running on one server:

```text
Users
  |
  v
Application Server
```

If traffic increases, the server may become overloaded.

A load-balanced architecture introduces a load balancer:

```mermaid
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Application Server 1"]
    B --> D["Application Server 2"]
    B --> E["Application Server 3"]
```

The load balancer receives incoming requests and forwards them to suitable backend servers.

This distributes workload and helps prevent individual servers from becoming overloaded.

# 🗁 Why Load Balancing Is Important

Load balancing provides several important infrastructure benefits.

**Scalability**

Additional backend servers can be added when application demand increases.

**High Availability**

If one backend server becomes unavailable, traffic can be directed to healthy servers.

**Performance**

Workloads can be distributed across multiple servers instead of overwhelming one server.

**Fault Tolerance**

The application can continue operating when individual backend instances fail, provided sufficient healthy capacity remains.

**Maintenance**

Administrators can remove backend servers from service for maintenance without necessarily making the entire application unavailable.

**Resource Utilization**

Traffic distribution can improve the utilization of available infrastructure.

# 🗁 Load Balancer Architecture

A typical load-balanced application contains several components.

```mermaid
flowchart TD
    A["Clients"] --> B["DNS"]
    B --> C["Load Balancer"]
    C --> D["Backend Pool"]
    D --> E["Server 1"]
    D --> F["Server 2"]
    D --> G["Server 3"]
    E --> H["Application"]
    F --> H
    G --> H
    H --> I["Database"]
```

**Clients**

Users, applications, browsers, or API consumers generating requests.

**DNS**

Resolves an application hostname to the address or endpoint of the load balancing service.

**Load Balancer**

Receives connections or requests and selects an appropriate backend.

**Backend Pool**

Contains the servers or services that can process incoming traffic.

**Health Checks**

Determine whether backend resources are suitable for receiving traffic.

**Application**

Processes requests and returns responses.

**Database**

Stores application data and supports backend application operations.

# 🗁 Main Components of a Load Balancer

**Frontend**

The frontend is the entry point where clients connect.

It may include:

* Public IP address.
* Private IP address.
* DNS hostname.
* Listener.
* Protocol and port configuration.

Example:

```text
Frontend:
    Address: 203.0.113.10
    Protocol: HTTPS
    Port: 443
```

The address above is an example documentation address.

**Listener**

A listener accepts incoming traffic using a configured protocol and port.

Examples:

| Protocol | Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Encrypted web traffic |
| TCP | 3306 | Database connections |
| TCP | 5432 | PostgreSQL connections |
| TCP | 6379 | Redis connections |

A listener may support protocol-specific settings, TLS termination, and routing rules.

**Backend Pool**

A backend pool contains the destinations that receive forwarded traffic.

Example:

```text
Backend Pool:
    10.0.1.10
    10.0.1.11
    10.0.1.12
```

Backend destinations may be virtual machines, IP addresses, instance groups, containers, or managed services.

**Health Check**

A health check determines whether a backend can receive traffic.

For example:

```text
GET /health

Expected response:
HTTP 200 OK
```

An unhealthy backend can be removed from normal traffic distribution until it becomes healthy again.

**Routing Rules**

Routing rules determine how traffic is forwarded.

Examples include:

* Forward all requests to a backend pool.
* Route `/api` requests to an API service.
* Route `/images` requests to an image service.
* Forward requests based on hostname.
* Redirect HTTP requests to HTTPS.

# 🗁 Load Balancing Algorithms

A load balancing algorithm determines how traffic is distributed across backend resources.

Different algorithms are suitable for different workloads.

# 🗁 Round Robin

Round Robin distributes requests sequentially across available backend servers.

Example:

```text
Request 1 -> Server 1
Request 2 -> Server 2
Request 3 -> Server 3
Request 4 -> Server 1
Request 5 -> Server 2
Request 6 -> Server 3
```

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Round Robin Scheduler"]
    B --> C["Server 1"]
    B --> D["Server 2"]
    B --> E["Server 3"]
```

Advantages:

* Simple implementation.
* Predictable distribution.
* Suitable for servers with similar capacity.

Disadvantages:

* Does not consider current server load.
* May distribute expensive and inexpensive requests equally.
* Less suitable for heterogeneous backend servers.

# 🗁 Weighted Round Robin

Weighted Round Robin assigns different traffic proportions according to backend capacity or configured weights.

Example:

| Backend | Weight |
|---|---:|
| Server 1 | 5 |
| Server 2 | 3 |
| Server 3 | 2 |

The scheduler distributes approximately 50%, 30%, and 20% of eligible traffic to the three servers under sustained conditions.

This is useful when backend servers have different processing capabilities.

# 🗁 Least Connections

Least Connections directs a new connection to the backend with the fewest active connections.

Example:

```text
Server 1: 20 active connections
Server 2: 8 active connections
Server 3: 12 active connections

New connection -> Server 2
```

This approach can help when connection duration varies significantly.

However, active connection count does not always represent actual processing load.

# 🗁 Weighted Least Connections

Weighted Least Connections considers both active connections and backend weights.

A server with greater capacity can receive more connections while the algorithm accounts for its configured weight.

This is useful for environments containing servers with different resource capabilities.

# 🗁 IP Hash

IP Hash uses a hash of the client's source IP address to select a backend.

The same client IP will generally map to the same backend while the backend pool and hash configuration remain stable.

Advantages:

* Can provide basic client affinity.
* Useful for applications requiring consistent backend selection.

Disadvantages:

* NAT may cause many users to share one source IP.
* Backend membership changes can alter mappings.
* It does not guarantee application session persistence in every configuration.

# 🗁 Least Response Time

Least Response Time selects a backend using response-time information, often combined with connection or load metrics.

It can help direct traffic toward servers that are responding more quickly.

Its effectiveness depends on how the load balancer measures response time and evaluates backend health.

# 🗁 Random Selection

Random selection chooses an eligible backend randomly.

It is simple and can distribute traffic reasonably well across a sufficiently large number of requests when backend capacities are similar.

However, it does not inherently account for server load or processing capability.

# 🗁 Load Balancing Algorithm Comparison

| Algorithm | Selection Method | Typical Use |
|---|---|---|
| Round Robin | Sequential selection | Similar backend servers |
| Weighted Round Robin | Sequential selection using weights | Different server capacities |
| Least Connections | Fewest active connections | Variable connection duration |
| Weighted Least Connections | Connections adjusted by weight | Heterogeneous servers |
| IP Hash | Client IP-based hashing | Basic client affinity |
| Least Response Time | Response-time-based selection | Latency-sensitive applications |
| Random | Random backend selection | Simple distributed workloads |

No single algorithm is ideal for every application.

# 🗁 Types of Load Balancers

Load balancers can be classified according to the network layer, traffic type, deployment model, and application architecture.

Common categories include:

* Layer 4 load balancers.
* Layer 7 load balancers.
* Hardware load balancers.
* Software load balancers.
* Cloud-managed load balancers.
* Global load balancers.
* Internal load balancers.
* External load balancers.

Layer 4 and Layer 7 load balancing are covered in the following documents.

# 🗁 Internal and External Load Balancing

**External Load Balancer**

An external load balancer accepts traffic from clients outside the private application network.

Example:

```text
Internet
   |
   v
External Load Balancer
   |
   v
Private Application Servers
```

It is commonly used for public websites, APIs, and internet-facing applications.

**Internal Load Balancer**

An internal load balancer distributes traffic within a private network.

Example:

```text
Private Application
        |
        v
Internal Load Balancer
        |
        v
Private Database Services
```

Internal load balancers are commonly used for internal APIs, service-to-service communication, and private application architectures.

# 🗁 Session Persistence

Session persistence, also called session affinity or sticky sessions, attempts to direct requests from the same client or session to the same backend server.

For example:

```text
Client A -> Server 1
Client A -> Server 1
Client A -> Server 1

Client B -> Server 2
Client B -> Server 2
```

Session persistence may use:

* Client IP affinity.
* Cookies.
* Application session identifiers.
* Provider-specific affinity mechanisms.

Sticky sessions can simplify applications that maintain session state locally.

However, they can reduce distribution flexibility and create uneven backend utilization.

A more scalable application architecture often stores session data in shared storage or a distributed session service so requests can be handled by any healthy backend.

# 🗁 TLS Termination

TLS termination occurs when the load balancer decrypts incoming HTTPS traffic.

The client establishes an encrypted connection with the load balancer.

The load balancer may then forward traffic to backend servers using:

* Plain HTTP within a trusted private network.
* HTTPS with a separate TLS connection.
* Another supported encrypted transport configuration.

```mermaid
flowchart TD
    A["Client"] -->|"HTTPS"| B["Load Balancer"]
    B -->|"HTTP or HTTPS"| C["Backend Server"]
    C --> D["Application"]
```

TLS termination can simplify certificate management and reduce cryptographic processing on backend servers.

When traffic is forwarded using HTTP, the network path between the load balancer and backend must be appropriately protected.

# 🗁 High Availability and Load Balancing

A load-balanced application can tolerate individual backend failures when sufficient healthy capacity remains.

However, the load balancer itself must also be highly available.

Cloud-managed load balancers commonly provide redundant infrastructure across multiple failure domains.

A highly available architecture may look like this:

```mermaid
flowchart TD
    A["Clients"] --> B["Managed Load Balancer"]
    B --> C["Availability Zone A"]
    B --> D["Availability Zone B"]
    C --> E["Application Server 1"]
    C --> F["Application Server 2"]
    D --> G["Application Server 3"]
    D --> H["Application Server 4"]
```

Important high availability considerations include:

* Multiple backend instances.
* Multiple availability zones where supported.
* Backend health checks.
* Redundant application dependencies.
* Sufficient remaining capacity after a failure.
* Fault-tolerant data storage.
* Monitoring and alerting.

A load balancer cannot make an application highly available if every backend depends on the same unavailable database or another single point of failure.

# 🗁 Load Balancing and Auto Scaling

Load balancing and auto scaling are complementary cloud capabilities.

Load balancing distributes traffic across available backends.

Auto scaling changes the number of backend resources according to workload demand.

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Load Balancer"]
    B --> C["Backend Instances"]
    C --> D["Monitoring"]
    D --> E["Auto Scaling Policy"]
    E --> F{"Capacity Required?"}
    F -->|Yes| G["Launch Instances"]
    F -->|No| H["Remove Excess Instances"]
    G --> I["Register Healthy Backends"]
    H --> J["Deregister Backends"]
    I --> B
    J --> B
```

For example:

1. Traffic increases.
2. CPU utilization rises.
3. The scaling policy requests additional instances.
4. New instances are created.
5. Health checks verify readiness.
6. Healthy instances become eligible for traffic.
7. Traffic is distributed across the expanded backend pool.

When capacity decreases, instances should be gracefully removed from the backend pool before termination.

# 🗁 Load Balancing in AWS

AWS provides multiple load balancing options through Elastic Load Balancing.

Common types include:

| Load Balancer | Primary Function |
|---|---|
| Application Load Balancer | HTTP and HTTPS application traffic |
| Network Load Balancer | High-performance Layer 4 traffic |
| Gateway Load Balancer | Deploying and scaling network virtual appliances |
| Classic Load Balancer | Earlier-generation load balancing |

**Application Load Balancer**

An Application Load Balancer supports application-level routing features such as:

* Host-based routing.
* Path-based routing.
* HTTP and HTTPS listeners.
* TLS termination.
* Integration with target groups.
* Health checks.

**Network Load Balancer**

A Network Load Balancer operates at the connection and transport level.

It supports high-performance TCP, TLS, UDP, and other supported listener configurations.

**Gateway Load Balancer**

A Gateway Load Balancer helps deploy and scale virtual network appliances such as firewalls and inspection systems.

# 🗁 Load Balancing in Azure

Azure provides Azure Load Balancer and Application Gateway for different traffic distribution requirements.

**Azure Load Balancer**

Azure Load Balancer distributes network traffic using Layer 4 functionality.

It supports:

* TCP traffic.
* UDP traffic.
* Internal load balancing.
* Public load balancing.
* Health probes.
* Load balancing rules.

**Azure Application Gateway**

Application Gateway provides Layer 7 web traffic distribution.

It supports features such as:

* Host-based routing.
* Path-based routing.
* TLS termination.
* Web Application Firewall integration.
* Backend health monitoring.

Azure Front Door provides another option for global HTTP and HTTPS application delivery.

# 🗁 Load Balancing in Google Cloud

Google Cloud provides Cloud Load Balancing for distributing application traffic.

It includes several load balancing products with different traffic types, scopes, and backend compatibility.

Common options include:

* Global external Application Load Balancer.
* Regional external Application Load Balancer.
* Internal Application Load Balancer.
* External proxy Network Load Balancer.
* Internal proxy Network Load Balancer.
* Passthrough Network Load Balancer.

Google Cloud load balancing can integrate with managed instance groups, network endpoint groups, and other supported backend services.

The appropriate load balancer depends on:

* Application protocol.
* Regional or global requirements.
* External or internal traffic.
* Backend type.
* Proxy or passthrough behavior.
* Availability requirements.

# 🗁 Software Load Balancers

Software load balancers run on standard servers or virtual machines.

Common examples include:

**Nginx**

A web server and reverse proxy that supports HTTP load balancing.

**HAProxy**

A widely used load balancer and proxy for TCP and HTTP traffic.

**Envoy Proxy**

A high-performance proxy commonly used in distributed applications and service mesh architectures.

**Traefik**

A dynamic reverse proxy and load balancer commonly used with containers and orchestration platforms.

Software load balancers provide flexibility and control, but administrators are responsible for deployment, configuration, monitoring, and availability.

# 🗁 Load Balancer vs Reverse Proxy

A reverse proxy receives client requests and forwards them to backend servers.

A load balancer distributes traffic across multiple backend destinations.

These responsibilities frequently overlap.

| Feature | Reverse Proxy | Load Balancer |
|---|---|---|
| Main Purpose | Proxy requests to backend services | Distribute traffic across backends |
| TLS Termination | Common | Common |
| Routing | Common | Common |
| Backend Distribution | Optional | Core responsibility |
| Caching | Often supported | Product-dependent |
| Health Checks | Product-dependent | Common |
| Backend Failover | Possible | Common |

Nginx and HAProxy can perform both reverse proxying and load balancing.

# 🗁 Load Balancer Monitoring

Monitoring helps administrators understand whether traffic distribution is working correctly.

Important metrics include:

| Metric | Purpose |
|---|---|
| Request count | Measures incoming traffic |
| Active connections | Tracks current connections |
| Backend response time | Measures backend responsiveness |
| HTTP error rate | Identifies application failures |
| Healthy backend count | Tracks available destinations |
| Unhealthy backend count | Detects failing destinations |
| Network throughput | Measures transferred traffic |
| Connection failures | Identifies connection problems |
| TLS handshake failures | Detects encryption or certificate issues |

Monitoring should include both the load balancer and backend application services.

# 🗁 Common Load Balancing Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Backend receives no traffic | Incorrect backend registration | Verify backend pool configuration |
| Backend marked unhealthy | Health check failure | Inspect health check path, port, and response |
| Uneven traffic distribution | Algorithm or connection behavior | Review balancing method and backend weights |
| Application sessions fail | Incorrect session handling | Use shared session storage or appropriate affinity |
| HTTPS connection fails | TLS certificate or listener configuration | Verify certificate and TLS settings |
| Requests return 502 errors | Backend connection or application failure | Inspect backend logs and connectivity |
| Requests return 503 errors | No eligible healthy backend or service capacity issue | Inspect health status and backend availability |
| High response latency | Backend overload or network delay | Monitor backend and dependency performance |
| Traffic reaches an unhealthy instance | Health check configuration problem | Review health check thresholds and intervals |
| Clients cannot connect | Firewall, DNS, routing, or listener issue | Verify the network path and frontend configuration |

# 🗁 Load Balancing Best Practices

* Deploy multiple backend instances for redundancy.
* Use health checks that represent actual application readiness.
* Distribute backend capacity across availability zones where appropriate.
* Choose a balancing algorithm based on workload behavior.
* Use TLS for sensitive traffic.
* Protect backend services from unauthorized direct access.
* Configure graceful connection draining.
* Avoid relying on local session state where possible.
* Monitor backend health and response latency.
* Configure sufficient capacity for failure scenarios.
* Use auto scaling to adjust backend capacity.
* Test failover and backend recovery.
* Review listener and firewall configurations.
* Avoid exposing internal services unnecessarily.
* Maintain application and load balancer logs.
* Test changes before deploying them to production.

# 🗁 Practical Lab: Configure Nginx Load Balancing

This lab demonstrates basic HTTP load balancing using Nginx as a reverse proxy.

**Requirements**

* One Linux machine for the Nginx load balancer.
* Two Linux backend servers or containers.
* Nginx installed on the load balancer.
* Network connectivity between all machines.

**Step 1: Prepare Backend Server 1**

Create a simple web page:

```bash
mkdir -p ~/backend1
cd ~/backend1

echo "Response from Backend Server 1" > index.html
```

Start a temporary HTTP server:

```bash
python3 -m http.server 8081
```

**Step 2: Prepare Backend Server 2**

Create another web page:

```bash
mkdir -p ~/backend2
cd ~/backend2

echo "Response from Backend Server 2" > index.html
```

Start the second HTTP server:

```bash
python3 -m http.server 8082
```

For separate machines, replace the local port arrangement with the appropriate backend IP addresses and ports.

**Step 3: Install Nginx**

On the load balancer machine running Debian or Ubuntu:

```bash
sudo apt update
sudo apt install nginx -y
```

**Step 4: Configure the Backend Pool**

Create a configuration file:

```bash
sudo nano /etc/nginx/conf.d/load-balancer.conf
```

Add:

```nginx
upstream backend_servers {
    server 192.0.2.10:8081;
    server 192.0.2.11:8082;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend_servers;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Replace the example backend addresses with the actual reachable IP addresses of the backend servers.

**Step 5: Validate Nginx Configuration**

```bash
sudo nginx -t
```

**Step 6: Reload Nginx**

```bash
sudo systemctl reload nginx
```

**Step 7: Test Load Balancing**

Send multiple requests to the load balancer:

```bash
for i in {1..10}; do
    curl http://LOAD_BALANCER_IP/
done
```

With the default Round Robin behavior and both backends available, requests should be distributed between the two servers.

**Step 8: Test Backend Failure**

Stop the HTTP server on one backend.

Send requests again and observe the results.

The basic configuration above does not provide active HTTP health checks for backend availability. Nginx may continue attempting to use a failed backend until its passive failure handling conditions are met.

For production use, configure appropriate health checking through a supported Nginx edition or another load balancing solution.

**Step 9: Inspect Logs**

```bash
sudo tail -f /var/log/nginx/access.log
```

```bash
sudo tail -f /var/log/nginx/error.log
```

**Step 10: Clean Up**

Remove the lab configuration when it is no longer needed:

```bash
sudo rm /etc/nginx/conf.d/load-balancer.conf
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Stop the temporary backend servers.

**Lab Outcome**

You have configured an Nginx reverse proxy, defined a backend pool, distributed HTTP requests across multiple servers, and examined basic backend failure behavior.

# 🗁 Knowledge Check

1. What is load balancing?
2. Why is load balancing important in cloud architecture?
3. What is a frontend in a load balancer?
4. What is a listener?
5. What is a backend pool?
6. What is the purpose of a health check?
7. How does Round Robin distribute requests?
8. What is Weighted Round Robin?
9. How does Least Connections work?
10. What is the purpose of IP Hash?
11. What is session persistence?
12. What is TLS termination?
13. What is the difference between an internal and external load balancer?
14. How does load balancing support high availability?
15. Why should load balancers be combined with auto scaling?
16. What is the difference between a reverse proxy and a load balancer?
17. Which AWS service provides application-level load balancing?
18. What is the purpose of Azure Application Gateway?
19. What is Google Cloud Load Balancing?
20. What is connection draining?
21. Why should backend health checks represent application readiness?
22. What causes a load balancer to return a 503 response?
23. How can administrators monitor load balancer performance?
24. Why should backend services be protected from direct unauthorized access?

# 🗁 Official Documentation

* [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
* [AWS Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
* [AWS Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
* [Azure Load Balancer](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
* [Azure Application Gateway](https://learn.microsoft.com/azure/application-gateway/overview)
* [Google Cloud Load Balancing](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
* [Nginx Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
* [HAProxy Documentation](https://docs.haproxy.org/)
* [Envoy Proxy Documentation](https://www.envoyproxy.io/docs)

# Layer 4 Load Balancing

Layer 4 load balancing distributes network traffic across multiple backend servers using transport-layer information. It primarily operates at the TCP and UDP levels of the OSI model.

A Layer 4 load balancer makes routing decisions using network and transport metadata, such as:

* Source IP address
* Destination IP address
* Source port
* Destination port
* Transport protocol (TCP or UDP)

Unlike Layer 7 load balancing, it does not need to inspect HTTP URLs, headers, cookies, or application payloads to select a backend.

Layer 4 load balancing is commonly used for high-throughput applications, TCP services, UDP-based workloads, and systems that require efficient connection distribution.

# 🗁 What Is Layer 4 Load Balancing?

Layer 4 load balancing distributes incoming connections across multiple backend servers.

For example, an application may have three backend servers:

```mermaid
flowchart TD
    C[Clients] --> LB[Layer 4 Load Balancer]
    LB --> S1[Backend Server 1]
    LB --> S2[Backend Server 2]
    LB --> S3[Backend Server 3]
```

The load balancer receives traffic and selects a backend according to its configured distribution algorithm and connection information.

The client generally connects to the load balancer's frontend address rather than directly connecting to an individual backend.

# 🗁 OSI Layer 4 and Transport Protocols

Layer 4 is the transport layer of the OSI model.

Its primary responsibilities include:

* End-to-end communication between network hosts.
* Transport protocol identification.
* Port-based communication.
* TCP connection management.
* UDP datagram delivery.
* Segmentation and reassembly where supported by the protocol.

The two most common transport protocols are TCP and UDP.

**TCP (Transmission Control Protocol)**

TCP provides connection-oriented communication.

Characteristics:

* Connection establishment through a handshake.
* Reliable, ordered byte-stream delivery.
* Retransmission of lost segments.
* Flow control.
* Congestion control.

Common TCP applications include:

* HTTP and HTTPS.
* SSH.
* Database connections.
* SMTP.
* Remote administration services.

**UDP (User Datagram Protocol)**

UDP provides connectionless datagram delivery.

Characteristics:

* No connection establishment handshake.
* No built-in retransmission.
* No guaranteed delivery.
* No guaranteed ordering.
* Lower protocol overhead than TCP.

Common UDP applications include:

* DNS.
* VoIP.
* Video streaming.
* Online gaming.
* Real-time communication.
* QUIC-based HTTP/3 traffic.

# 🗁 How Layer 4 Load Balancing Works

A typical Layer 4 load balancing process follows these steps:

1. A client sends a TCP connection request or UDP datagram.
2. The traffic reaches the load balancer's frontend address.
3. The load balancer identifies the transport protocol and relevant connection information.
4. Its distribution algorithm selects a backend server.
5. The load balancer forwards traffic to that backend.
6. Response traffic follows the configured return path.
7. For TCP, the load balancer maintains the necessary connection state or forwarding information.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Layer 4 Load Balancer
    participant B as Backend Server

    C->>LB: TCP connection request
    LB->>LB: Select backend
    LB->>B: Forward connection
    B-->>LB: Backend response
    LB-->>C: Return response
    C->>LB: Application data
    LB->>B: Forward application data
```

The exact connection handling and address translation behavior depend on the load balancer implementation and operating mode.

# 🗁 Layer 4 Load Balancing Algorithms

Load balancers use different algorithms to distribute traffic.

**Round Robin**

Round Robin distributes new connections sequentially across available backend servers.

Example:

```text
Connection 1 → Server A
Connection 2 → Server B
Connection 3 → Server C
Connection 4 → Server A
Connection 5 → Server B
```

It is straightforward and works well when backend servers have similar capacity and workloads.

**Weighted Round Robin**

Weighted Round Robin assigns different proportions of traffic to backend servers.

Example:

| Backend | Weight |
|---|---:|
| Server A | 5 |
| Server B | 3 |
| Server C | 2 |

Server A receives a larger share of new connections than the other servers.

This is useful when backend servers have different processing capacities.

**Least Connections**

Least Connections directs new connections toward the backend with the fewest active connections.

Example:

```text
Server A: 120 connections
Server B: 45 connections
Server C: 80 connections

New connection → Server B
```

This can help when connection lifetimes vary significantly.

**Weighted Least Connections**

Weighted Least Connections considers both active connection counts and backend capacity.

A more powerful server can receive a larger share of connections without being treated equally with smaller servers.

**Source IP Hash**

Source IP Hash uses the client's source IP address to select a backend.

The same client IP will generally map to the same backend while the backend pool and hashing configuration remain stable.

This can provide connection affinity, but it is not a substitute for application-level session management.

**Consistent Hashing**

Consistent hashing distributes connections or traffic keys across backend servers while minimizing reassignment when the backend pool changes.

It can be useful for systems that benefit from stable backend selection, such as distributed caches.

# 🗁 Connection-Based Load Balancing

Layer 4 load balancing commonly distributes TCP connections rather than individual HTTP requests.

Consider a client opening one TCP connection to an application:

```mermaid
flowchart TD
    C[Client] --> LB[Layer 4 Load Balancer]
    LB --> S1[Selected Backend]
    S1 --> R[Response]
    R --> LB
    LB --> C
```

The load balancer selects a backend for that connection and normally keeps subsequent packets associated with the same backend.

A single persistent TCP connection may carry many application operations.

For example, HTTP/2 can multiplex multiple HTTP requests over one TCP connection. A Layer 4 load balancer generally sees the connection rather than independently distributing each HTTP request.

This distinction is important when choosing between Layer 4 and Layer 7 load balancing.

# 🗁 TCP Proxy and Network Address Translation

Layer 4 load balancers can use different traffic-handling architectures.

**Network Address Translation (NAT)**

A NAT-based load balancer forwards traffic by modifying network addressing information.

Depending on the implementation, it may modify destination addresses, source addresses, or both.

Common approaches include:

* Destination NAT (DNAT).
* Source NAT (SNAT).
* Direct Server Return (DSR).

**Full Proxy**

A full-proxy load balancer terminates the client-side transport connection and establishes a separate connection to the backend.

```mermaid
flowchart LR
    C[Client] -->|Client Connection| LB[Load Balancer]
    LB -->|Backend Connection| S[Backend Server]
```

The load balancer manages two separate transport connections:

* Client-to-load-balancer.
* Load-balancer-to-backend.

This architecture gives the load balancer greater control over connection handling but requires additional connection and resource management.

**Direct Server Return**

With Direct Server Return, incoming traffic passes through the load balancer, but backend servers can send response traffic directly to clients.

```mermaid
flowchart TD
    C[Client] --> LB[Load Balancer]
    LB --> S[Backend Server]
    S --> C
```

DSR can reduce outbound traffic processing on the load balancer.

However, it requires careful network configuration, routing, and address handling. Not every cloud load balancing service supports DSR in the same way.

# 🗁 Health Checks

A load balancer must determine whether backend servers can receive traffic.

Health checks periodically evaluate backend availability.

Common health-check types include:

* TCP connection checks.
* HTTP health endpoints.
* HTTPS health endpoints.
* UDP-specific health checks where supported.
* Application-specific probes.

A simple TCP health check verifies that a connection can be established to a configured backend port.

An HTTP health check can verify that an application endpoint returns an expected response.

Example health endpoint:

```http
GET /health HTTP/1.1
Host: application.example.com
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "healthy"
}
```

A backend can be considered unhealthy when:

* The health-check connection fails.
* The response times out.
* The configured health-check threshold is exceeded.
* The application returns an unacceptable status.
* The backend fails a required health condition.

When a backend becomes unhealthy, the load balancer generally stops assigning new connections to it.

Existing connection handling depends on the implementation and failure scenario.

# 🗁 Layer 4 Load Balancing in AWS

AWS provides Layer 4 load balancing through the Network Load Balancer (NLB).

<text>AWS documentation: <Link url="https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html" title="Network Load Balancers"/></text>

An NLB operates at the connection level and supports TCP, UDP, TLS, and TCP_UDP listeners where supported by the service configuration.

Important characteristics include:

* High-throughput network traffic handling.
* Low-latency connection distribution.
* Static IP addresses per enabled Availability Zone.
* Elastic IP association options.
* Target groups.
* Health checks.
* Cross-zone load balancing options.
* Integration with private and internet-facing architectures.

**Create an NLB using AWS CLI**

Create a load balancer:

```bash
aws elbv2 create-load-balancer \
  --name application-nlb \
  --type network \
  --scheme internet-facing \
  --subnets subnet-aaaa1111 subnet-bbbb2222
```

Create a TCP target group:

```bash
aws elbv2 create-target-group \
  --name application-targets \
  --protocol TCP \
  --port 8080 \
  --vpc-id vpc-12345678
```

Register backend instances:

```bash
aws elbv2 register-targets \
  --target-group-arn TARGET_GROUP_ARN \
  --targets Id=i-11111111111111111 Id=i-22222222222222222
```

Create a TCP listener:

```bash
aws elbv2 create-listener \
  --load-balancer-arn LOAD_BALANCER_ARN \
  --protocol TCP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=TARGET_GROUP_ARN
```

Check target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

The target group's health-check protocol, port, thresholds, and path should match the backend architecture.

# 🗁 Layer 4 Load Balancing in Microsoft Azure

Azure provides Layer 4 load balancing through Azure Load Balancer.

<text>Azure documentation: <Link url="https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview" title="Azure Load Balancer overview"/></text>

Azure Load Balancer distributes TCP and UDP traffic across backend resources.

Important components include:

* Frontend IP configuration.
* Backend pools.
* Health probes.
* Load-balancing rules.
* Inbound NAT rules.
* Outbound rules.
* Availability Zones, where supported.

Azure Load Balancer supports different deployment scopes:

**Public Load Balancer**

A public Load Balancer uses a public frontend IP address to distribute traffic from external clients.

**Internal Load Balancer**

An internal Load Balancer uses a private frontend IP address to distribute traffic within private network environments.

Example architecture:

```mermaid
flowchart TD
    Internet[Internet Clients] --> PLB[Public Azure Load Balancer]
    PLB --> VM1[Virtual Machine 1]
    PLB --> VM2[Virtual Machine 2]

    Internal[Private Application] --> ILB[Internal Load Balancer]
    ILB --> DB1[Backend Service 1]
    ILB --> DB2[Backend Service 2]
```

**Create an Azure Load Balancer**

Create a public IP:

```bash
az network public-ip create \
  --resource-group myResourceGroup \
  --name myLoadBalancerPublicIP \
  --sku Standard \
  --allocation-method Static
```

Create a Load Balancer:

```bash
az network lb create \
  --resource-group myResourceGroup \
  --name myLoadBalancer \
  --sku Standard \
  --public-ip-address myLoadBalancerPublicIP \
  --frontend-ip-name frontend \
  --backend-pool-name backendPool
```

Create a health probe:

```bash
az network lb probe create \
  --resource-group myResourceGroup \
  --lb-name myLoadBalancer \
  --name healthProbe \
  --protocol Tcp \
  --port 8080
```

Create a load-balancing rule:

```bash
az network lb rule create \
  --resource-group myResourceGroup \
  --lb-name myLoadBalancer \
  --name applicationRule \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 8080 \
  --frontend-ip-name frontend \
  --backend-pool-name backendPool \
  --probe-name healthProbe
```

Actual deployment also requires appropriate backend pool membership, network interface configuration, network security rules, and routing.

# 🗁 Layer 4 Load Balancing in Google Cloud

Google Cloud provides several Layer 4 load balancing options.

<text>Google Cloud documentation: <Link url="https://cloud.google.com/load-balancing/docs" title="Cloud Load Balancing documentation"/></text>

Depending on the required architecture, available services include:

* External passthrough Network Load Balancer.
* Internal passthrough Network Load Balancer.
* External proxy Network Load Balancer.
* Internal proxy Network Load Balancer.

**Passthrough Network Load Balancing**

A passthrough Network Load Balancer distributes traffic without terminating the client transport connection at the load balancer.

It preserves the original packet information and can support workloads that need direct access to client connection details.

**Proxy Network Load Balancing**

A proxy Network Load Balancer terminates the client connection and establishes a separate connection to the backend.

This provides proxy-based connection handling and can support additional networking capabilities depending on the product configuration.

Example architecture:

```mermaid
flowchart TD
    Client[Client] --> LB[Google Cloud Layer 4 Load Balancer]
    LB --> Backend1[Compute Engine VM 1]
    LB --> Backend2[Compute Engine VM 2]
    LB --> Backend3[Compute Engine VM 3]
```

Google Cloud product selection should account for:

* External or internal access.
* Regional or global scope.
* Proxy or passthrough behavior.
* TCP or UDP requirements.
* Backend type.
* Health-check requirements.
* Client IP preservation.
* Availability and protocol limitations.

# 🗁 Layer 4 vs Layer 7 Load Balancing

Layer 4 and Layer 7 load balancing solve related but different problems.

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI layer | Transport | Application |
| Primary protocols | TCP, UDP | HTTP, HTTPS, gRPC |
| Routing information | IP addresses and ports | URLs, headers, cookies, hostnames |
| Payload inspection | Generally no | Yes, depending on configuration |
| HTTP path routing | No | Yes |
| Cookie-based routing | No | Yes |
| TLS termination | Product-dependent | Commonly supported |
| Connection handling | Transport connection-oriented | Application request-aware |
| Typical use | TCP/UDP distribution | Web application routing |

**Choose Layer 4 when:**

* Applications require TCP or UDP distribution.
* High-throughput connection handling is important.
* The load balancer should not inspect application payloads.
* Non-HTTP protocols need load balancing.
* Transport-level forwarding is sufficient.

**Choose Layer 7 when:**

* Routing depends on URL paths.
* Multiple applications share a frontend hostname.
* HTTP headers influence routing.
* Cookie-based session affinity is required.
* Application-aware routing is needed.

A system can use both layers together.

```mermaid
flowchart TD
    Client[Clients] --> L4[Layer 4 Load Balancer]
    L4 --> L7[Layer 7 Load Balancer]
    L7 --> API[API Backend]
    L7 --> WEB[Web Backend]
    L7 --> AUTH[Authentication Backend]
```

# 🗁 Session Persistence and Affinity

Session persistence attempts to direct related connections from the same client to the same backend.

Layer 4 persistence can use source IP hashing or other connection-selection mechanisms.

For example:

```text
Client A → Server 1
Client A → Server 1
Client B → Server 2
Client C → Server 3
```

Persistence may be useful for legacy applications that maintain local session state.

However, source IP-based persistence has limitations:

* Multiple users may share one public IP through NAT.
* A user may change networks and receive a different IP.
* Backend pool changes may alter hash results.
* Failover can move clients to different servers.

For modern distributed applications, external session storage or stateless application design is generally more scalable than depending on a specific backend server.

# 🗁 High Availability and Fault Tolerance

A production Layer 4 load balancing architecture should avoid single points of failure.

Common techniques include:

* Deploying backends across multiple Availability Zones.
* Using redundant load balancing infrastructure.
* Configuring health checks.
* Removing unhealthy backends from new traffic distribution.
* Monitoring backend capacity.
* Using automated recovery mechanisms.
* Maintaining sufficient spare capacity.

Example multi-zone architecture:

```mermaid
flowchart TD
    C[Clients] --> LB[Layer 4 Load Balancer]

    LB --> AZ1[Availability Zone A]
    LB --> AZ2[Availability Zone B]
    LB --> AZ3[Availability Zone C]

    AZ1 --> S1[Backend A1]
    AZ2 --> S2[Backend B1]
    AZ3 --> S3[Backend C1]
```

When one backend fails its health checks, new connections can be directed to healthy backends.

However, load balancing alone does not guarantee application availability. The application, database, storage, and dependent services must also be designed for fault tolerance.

# 🗁 Security Considerations

Layer 4 load balancers operate at the transport layer, but their security configuration must consider the complete network path.

Important security practices include:

**Restrict Backend Access**

Backend servers should accept application traffic only from approved sources.

**Use Network Security Controls**

Configure security groups, network security groups, firewall rules, and subnet-level controls.

**Protect Management Interfaces**

Administrative access should be restricted to trusted networks and authorized identities.

**Use TLS Where Required**

For encrypted application traffic, configure TLS termination or TCP/TLS forwarding according to the application requirements.

**Preserve and Validate Client Identity**

If the architecture requires original client IP information, verify how the selected load balancer preserves or communicates it.

Do not assume that every backend receives the original source IP.

**Prevent Unnecessary Exposure**

Only expose required frontend ports and protocols.

**Monitor Traffic Patterns**

Monitor connection rates, rejected traffic, unusual source addresses, and backend health.

# 🗁 Monitoring and Performance Metrics

Monitoring helps identify connection problems, capacity limits, and backend failures.

Important metrics include:

| Metric | Description |
|---|---|
| Active connections | Current active connections |
| New connections | Newly established connections |
| Connection errors | Failed connection attempts |
| Backend health | Number or percentage of healthy backends |
| Bytes processed | Traffic volume |
| Packets processed | Packet throughput |
| Reset count | TCP connection resets |
| Backend latency | Time taken by backend operations |
| Connection duration | How long connections remain active |

Useful monitoring tools include:

* AWS CloudWatch.
* Azure Monitor.
* Google Cloud Monitoring.
* Prometheus.
* Grafana.
* Network packet analysis tools.

A useful monitoring dashboard should show traffic volume, connection rates, backend health, error rates, and capacity trends.

# 🗁 Common Problems and Troubleshooting

**Backend Servers Are Unhealthy**

Possible causes:

* Application service is stopped.
* Health-check port is incorrect.
* Firewall blocks health-check traffic.
* Backend application is overloaded.
* Health-check timeout is too short.

Troubleshooting:

```bash
systemctl status nginx

ss -lntp

curl -v http://localhost:8080/health

sudo ufw status
```

Verify that the backend listens on the configured port and permits health-check traffic.

**Clients Cannot Connect**

Possible causes:

* Incorrect frontend IP.
* Incorrect listener or load-balancing rule.
* Missing route.
* Firewall restrictions.
* Incorrect backend port.
* Network ACL or security group configuration.

Check connectivity:

```bash
nc -vz LOAD_BALANCER_IP 80

curl -v http://LOAD_BALANCER_IP/
```

For UDP services, use protocol-specific client tests because a successful UDP send does not prove that the application received or processed the datagram.

**Uneven Traffic Distribution**

Possible causes:

* Different backend capacities.
* Long-lived TCP connections.
* Source IP hashing.
* Unequal connection durations.
* Incorrect weight configuration.

Review the selected algorithm and backend connection metrics.

**Connections Are Reset**

Possible causes:

* Backend application crashes.
* Load balancer connection timeout.
* Firewall state expiration.
* Backend replacement.
* TCP reset generated by a network device.

Inspect load balancer logs, backend logs, and packet captures.

**Intermittent Connectivity**

Possible causes:

* Unhealthy backend instances.
* Availability Zone failure.
* Routing inconsistency.
* Asymmetric traffic paths.
* MTU or fragmentation problems.
* Connection tracking exhaustion.

Use packet captures and connection-level metrics to isolate the failure.

# 🗁 Practical Lab: Build a Layer 4 Load Balancer

**Objective**

Build a simple TCP load balancing environment with two backend servers.

**Architecture**

```mermaid
flowchart TD
    Client[Client Machine] --> LB[Layer 4 Load Balancer]
    LB --> S1[Backend Server 1]
    LB --> S2[Backend Server 2]
```

**Step 1: Prepare Backend Servers**

Install NGINX on both backend servers.

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install nginx -y
```

Configure Server 1:

```bash
echo "Response from Backend Server 1" | \
sudo tee /var/www/html/index.html
```

Configure Server 2:

```bash
echo "Response from Backend Server 2" | \
sudo tee /var/www/html/index.html
```

Start and enable NGINX:

```bash
sudo systemctl enable --now nginx
```

**Step 2: Verify Backend Connectivity**

From the machine that will host the load balancer:

```bash
curl http://BACKEND_1_IP/

curl http://BACKEND_2_IP/
```

Both servers should return different responses.

**Step 3: Configure HAProxy**

Install HAProxy on a separate Linux machine:

```bash
sudo apt update
sudo apt install haproxy -y
```

Edit its configuration:

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Add a TCP frontend and backend:

```haproxy
frontend application_frontend
    bind *:8080
    mode tcp
    default_backend application_backends

backend application_backends
    mode tcp
    balance roundrobin

    option tcp-check

    server backend1 BACKEND_1_IP:80 check
    server backend2 BACKEND_2_IP:80 check
```

This configuration performs TCP-level forwarding rather than HTTP request inspection.

**Step 4: Validate the Configuration**

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

**Step 5: Restart HAProxy**

```bash
sudo systemctl restart haproxy

sudo systemctl enable haproxy
```

**Step 6: Test the Load Balancer**

From the client:

```bash
curl http://LOAD_BALANCER_IP:8080/
```

Repeat the request several times.

Because the backend uses Round Robin, new TCP connections should be distributed across the available servers.

**Step 7: Test Backend Failure**

Stop NGINX on Backend Server 1:

```bash
sudo systemctl stop nginx
```

Check the HAProxy logs and statistics to confirm that the backend becomes unavailable.

Test the frontend again:

```bash
curl http://LOAD_BALANCER_IP:8080/
```

New connections should be directed to the healthy backend after health detection.

Restore the backend:

```bash
sudo systemctl start nginx
```

**Step 8: Inspect Connections**

On the load balancer:

```bash
sudo ss -tnp

sudo journalctl -u haproxy -f
```

Review active connections and service logs.

# 🗁 Best Practices

* Distribute backend servers across multiple Availability Zones.
* Select an algorithm appropriate for connection behavior.
* Configure meaningful health checks.
* Use appropriate frontend and backend timeouts.
* Monitor active connections and connection rates.
* Restrict backend access to trusted network sources.
* Avoid relying on source IP persistence for application correctness.
* Use external session storage for horizontally scaled applications.
* Verify client IP preservation behavior.
* Plan capacity for backend failures and traffic spikes.
* Test failure scenarios before production deployment.
* Use Layer 7 load balancing when application-aware routing is required.
* Document listener, target group, backend, and health-check configurations.
* Automate infrastructure provisioning using Terraform or provider-native IaC tools.

# 🗁 Knowledge Check

1. Which OSI layer does Layer 4 load balancing operate at?
2. What information does a Layer 4 load balancer commonly use to select a backend?
3. What is the difference between TCP and UDP?
4. How does Round Robin distribute connections?
5. What is the purpose of a backend health check?
6. What is the difference between a NAT-based load balancer and a full proxy?
7. What is Direct Server Return?
8. Why can long-lived TCP connections cause uneven traffic distribution?
9. Which AWS service provides Layer 4 load balancing?
10. What is the difference between Azure public and internal Load Balancers?
11. What is the difference between passthrough and proxy Network Load Balancing in Google Cloud?
12. Why is Layer 4 load balancing unable to route based on HTTP URL paths?
13. Why should backend servers restrict direct access?
14. How would you troubleshoot an unhealthy backend?
15. When would you choose Layer 4 instead of Layer 7 load balancing?

# 🗁 Summary

Layer 4 load balancing distributes TCP and UDP traffic using transport-layer information, such as IP addresses, ports, and connection metadata.

Its major capabilities include:

* Transport-level traffic distribution.
* Connection management.
* TCP and UDP support.
* Health checks.
* Backend failover.
* High-throughput traffic handling.
* Multi-zone application architectures.

AWS Network Load Balancer, Azure Load Balancer, and Google Cloud Network Load Balancing provide different Layer 4 capabilities.

Understanding connection handling, health checks, routing behavior, and backend availability is essential when designing reliable cloud networking architectures.

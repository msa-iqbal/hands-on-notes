# Layer 4 Load Balancing

Layer 4 load balancing distributes network connections using information from the transport layer of the OSI model.

It primarily operates with TCP and UDP traffic and makes forwarding decisions using network and transport-layer information, such as source and destination IP addresses and port numbers.

Unlike Layer 7 load balancing, Layer 4 load balancing does not need to understand HTTP paths, hostnames, headers, or application payloads to distribute traffic.

It is commonly used for high-performance network services, TCP applications, database connections, and workloads that require efficient connection distribution.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain Layer 4 load balancing.
* Understand the role of TCP and UDP.
* Identify the information used for Layer 4 forwarding.
* Understand connection-based load balancing.
* Differentiate proxy-based and direct server return architectures.
* Understand NAT and connection tracking.
* Compare Layer 4 and Layer 7 load balancing.
* Understand Layer 4 health checks.
* Identify common Layer 4 load balancing solutions.
* Configure a basic TCP load balancer.

# 🗁 What Is Layer 4 Load Balancing?

Layer 4 load balancing operates at the transport layer of the OSI model.

It distributes network connections across backend servers without interpreting application-level content.

The main information used for forwarding includes:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol.
* Connection state, where applicable.

For example, a client connects to a public service:

```text
Client:
    IP: 192.0.2.50
    Source Port: 52000

Load Balancer:
    IP: 198.51.100.10
    Destination Port: 443

Backend:
    IP: 10.0.1.20
    Port: 443
```

The load balancer selects a backend and forwards the connection according to its configured algorithm and connection-handling architecture.

It does not need to inspect the HTTPS request path or HTTP headers.

# 🗁 Layer 4 in the OSI Model

The OSI model contains seven layers.

Layer 4 is the transport layer.

```mermaid id="l4osi01"
flowchart TD
    A["Layer 7 - Application"] --> B["Layer 6 - Presentation"]
    B --> C["Layer 5 - Session"]
    C --> D["Layer 4 - Transport"]
    D --> E["Layer 3 - Network"]
    E --> F["Layer 2 - Data Link"]
    F --> G["Layer 1 - Physical"]
```

Layer 4 load balancing primarily works with transport protocols such as:

* TCP.
* UDP.

It relies on Layer 3 IP addressing and Layer 2 network forwarding to move packets through the network.

# 🗁 How Layer 4 Load Balancing Works

A typical Layer 4 load balancer receives a client connection and selects a backend server.

```mermaid id="l4flow01"
flowchart TD
    A["Client Connection"] --> B["Layer 4 Load Balancer"]
    B --> C["Read IP and Port Information"]
    C --> D["Select Backend"]
    D --> E["Forward Traffic"]
    E --> F["Backend Server"]
    F --> G["Return Traffic"]
    G --> H["Client"]
```

A simplified process is:

1. A client sends a TCP connection request or UDP packet.
2. The load balancer receives the traffic.
3. It identifies the transport protocol and connection information.
4. Its forwarding algorithm selects an eligible backend.
5. The load balancer forwards traffic to that backend.
6. Return traffic follows the architecture's configured forwarding path.
7. The connection or flow is handled according to the load balancer's connection-tracking behavior.

For TCP, the selected backend normally remains associated with the connection for its lifetime.

For UDP, the load balancer may maintain flow state or use a provider-specific distribution mechanism.

# 🗁 TCP-Based Load Balancing

TCP is a connection-oriented transport protocol.

Before application data is exchanged, TCP establishes a connection using the three-way handshake.

```mermaid id="l4tcp01"
sequenceDiagram
    participant C as Client
    participant L as Load Balancer
    participant B as Backend

    C->>L: SYN
    L->>B: Forward or establish backend connection
    B-->>L: SYN-ACK
    L-->>C: SYN-ACK
    C->>L: ACK
    L->>B: Forward connection data
    B-->>L: Application response
    L-->>C: Return response
```

The exact handshake behavior depends on whether the load balancer uses a full proxy, a transparent forwarding architecture, or another implementation.

TCP-based Layer 4 load balancing is commonly used for:

* HTTPS traffic.
* SSH connections.
* Database connections.
* SMTP.
* Message brokers.
* Custom TCP applications.

# 🗁 UDP-Based Load Balancing

UDP is a connectionless transport protocol.

It does not establish a TCP-style connection before sending application data.

A Layer 4 load balancer can distribute UDP traffic using information such as:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* UDP flow information.

Common UDP workloads include:

* DNS.
* VoIP.
* Real-time media.
* Online gaming.
* Streaming protocols.
* Monitoring and telemetry.

UDP load balancing requires careful flow handling because individual datagrams do not provide the same connection state as TCP.

# 🗁 Layer 4 Forwarding Information

A Layer 4 load balancer can use a combination of network and transport information.

Consider the following packet information:

```text
Source IP:       192.0.2.50
Destination IP:  198.51.100.10
Source Port:     52000
Destination Port: 443
Protocol:        TCP
```

The load balancer can use this information to identify the traffic flow and select a backend.

It does not need to inspect application information such as:

```text
HTTP Method: GET
Host: example.com
Path: /api/users
Cookie: session=...
```

Those are application-layer details.

# 🗁 Layer 4 Load Balancing Algorithms

Layer 4 load balancers commonly support several backend-selection algorithms.

**Round Robin**

Distributes new connections sequentially across eligible backend servers.

**Weighted Round Robin**

Distributes connections according to configured backend weights.

**Least Connections**

Selects a backend with fewer active connections.

**Consistent Hashing**

Uses a hash of selected connection attributes to produce a stable backend mapping.

**Source IP Hashing**

Uses the client's source IP address to select a backend.

The available algorithms depend on the load balancing implementation.

Connection distribution does not always represent equal application workload. A long-lived connection may consume significantly more resources than a short-lived one.

# 🗁 Connection Tracking

Connection tracking maintains information about active network flows.

A stateful Layer 4 load balancer may track:

* Source and destination IP addresses.
* Source and destination ports.
* Transport protocol.
* Selected backend.
* Connection state.
* Timeout information.

This allows the load balancer to handle subsequent packets consistently.

For TCP, connection state is particularly important because the protocol maintains connection establishment, data transfer, and termination states.

For UDP, implementations may maintain temporary flow mappings with configurable expiration periods.

# 🗁 NAT-Based Load Balancing

Network Address Translation can be used to forward client traffic to backend servers.

A load balancer may modify destination addresses, source addresses, or both.

Common NAT operations include:

**Destination NAT**

Changes the destination address or port of an incoming packet.

Example:

```text
Before:
Client -> 198.51.100.10:443

After:
Client -> 10.0.1.20:443
```

**Source NAT**

Changes the source address of a packet before forwarding it.

Example:

```text
Before:
192.0.2.50 -> 10.0.1.20:443

After:
10.0.0.5 -> 10.0.1.20:443
```

Source NAT can help ensure that return traffic passes through the load balancer.

However, it can hide the original client IP from backend servers unless the original address is preserved through another mechanism.

# 🗁 Direct Server Return

Direct Server Return (DSR) is a load balancing architecture in which the request passes through the load balancer, but the backend server sends the response directly to the client.

```mermaid id="l4dsr01"
flowchart TD
    A["Client"] -->|"Request"| B["Load Balancer"]
    B -->|"Forward Request"| C["Backend Server"]
    C -->|"Direct Response"| A
```

Advantages:

* Reduces return-path traffic through the load balancer.
* Can improve throughput for response-heavy workloads.
* Reduces load balancer processing requirements for return traffic.

Disadvantages:

* Requires specialized network configuration.
* Backend servers need appropriate network behavior.
* Troubleshooting can be more complex.
* Not every cloud load balancing service supports this architecture.

DSR is commonly associated with high-performance Layer 4 load balancing systems.

# 🗁 Full Proxy vs Direct Forwarding

Layer 4 load balancers can use different traffic-forwarding architectures.

**Full Proxy**

The load balancer terminates the client-side connection and establishes a separate connection to the backend.

```mermaid id="l4proxy01"
flowchart LR
    A["Client"] -->|"Connection 1"| B["Load Balancer"]
    B -->|"Connection 2"| C["Backend"]
    C -->|"Response"| B
    B -->|"Response"| A
```

Benefits:

* Centralized connection management.
* Can hide backend addresses.
* Supports connection-level controls.
* Provides opportunities for traffic inspection and policy enforcement.

**Direct or Transparent Forwarding**

The load balancer forwards packets while preserving more of the original network flow characteristics.

Depending on the implementation, the backend may respond through the load balancer or directly to the client.

Benefits:

* Can reduce processing overhead.
* May support high-throughput network designs.
* Can preserve original client network information.

The precise behavior depends on the forwarding mode and network configuration.

# 🗁 Layer 4 vs Layer 7 Load Balancing

Layer 4 and Layer 7 load balancing operate at different protocol layers.

| Feature | Layer 4 | Layer 7 |
|---|---|---|
| OSI Layer | Transport | Application |
| Common Protocols | TCP and UDP | HTTP and HTTPS |
| Forwarding Information | IP addresses and ports | URLs, headers, hostnames, cookies |
| Application Awareness | Limited | High |
| Path-Based Routing | No | Yes |
| Host-Based Routing | No | Yes |
| TCP Connection Handling | Yes | Yes, depending on implementation |
| Application Content Inspection | No | Supported |
| Typical Use | High-performance network traffic | Web applications and APIs |

Layer 4 is appropriate when efficient transport-level forwarding is required.

Layer 7 is appropriate when routing decisions depend on application information.

Both approaches can be combined in the same infrastructure architecture.

# 🗁 Layer 4 Health Checks

Health checks determine whether a backend should receive new traffic.

Layer 4 health checks commonly verify whether a backend can accept connections on a specific port.

For example:

```text
Backend: 10.0.1.20
Protocol: TCP
Port: 443

Check:
Attempt TCP connection to port 443.

Result:
Successful connection = Healthy
Failed connection = Unhealthy
```

Common health check types include:

* TCP connection checks.
* UDP service-specific checks.
* ICMP reachability checks.
* Application-level HTTP checks, when supported.

A successful TCP connection does not guarantee that the application is functioning correctly.

For example, a web server may accept TCP connections while returning application errors.

A deeper HTTP health check may be more appropriate when application readiness is important.

# 🗁 Health Check Parameters

Important health check settings include:

| Parameter | Description |
|---|---|
| Protocol | TCP, HTTP, HTTPS, or another supported protocol |
| Port | Backend port being checked |
| Interval | Time between health checks |
| Timeout | Maximum time allowed for a response |
| Healthy Threshold | Successful checks required for recovery |
| Unhealthy Threshold | Failed checks required before marking unhealthy |
| Path | Application health endpoint, when applicable |

These settings influence how quickly a load balancer detects backend failures and recovery.

# 🗁 Connection Draining

Connection draining allows existing connections to complete before a backend is removed from service.

It is important during:

* Backend maintenance.
* Instance replacement.
* Auto scaling scale-in.
* Application deployment.
* Planned infrastructure changes.

For example:

```mermaid id="l4drain01"
flowchart TD
    A["Backend Selected for Removal"] --> B["Stop Accepting New Connections"]
    B --> C["Allow Existing Connections"]
    C --> D{"Connections Finished?"}
    D -->|No| C
    D -->|Yes| E["Remove Backend"]
```

Some implementations use a configured draining timeout.

Long-lived connections may need special handling if they exceed that timeout.

# 🗁 Layer 4 Load Balancing in AWS

AWS Network Load Balancer provides Layer 4 load balancing for supported TCP, TLS, and UDP workloads.

It is designed for high-performance network traffic distribution.

Common capabilities include:

* TCP listeners.
* UDP listeners.
* TLS listeners.
* Target groups.
* Health checks.
* Static IP address support.
* Availability Zone integration.
* Connection-level traffic distribution.

A Network Load Balancer can distribute traffic to supported targets such as:

* EC2 instances.
* IP addresses.
* Application Load Balancers, in supported configurations.

Example AWS CLI command to inspect a load balancer:

```bash
aws elbv2 describe-load-balancers
```

Inspect target groups:

```bash
aws elbv2 describe-target-groups
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

# 🗁 Layer 4 Load Balancing in Azure

Azure Load Balancer provides Layer 4 traffic distribution for TCP and UDP workloads.

It supports:

* Public load balancing.
* Internal load balancing.
* Backend pools.
* Health probes.
* Load balancing rules.
* Inbound NAT rules.
* Outbound connectivity configurations.

Example command to inspect a load balancer:

```bash
az network lb show \
  --resource-group my-resource-group \
  --name my-load-balancer
```

Inspect backend pools:

```bash
az network lb address-pool list \
  --resource-group my-resource-group \
  --lb-name my-load-balancer
```

Inspect health probes:

```bash
az network lb probe list \
  --resource-group my-resource-group \
  --lb-name my-load-balancer
```

# 🗁 Layer 4 Load Balancing in Google Cloud

Google Cloud provides Network Load Balancing products for distributing supported transport-level traffic.

The main categories include:

* External passthrough Network Load Balancers.
* Internal passthrough Network Load Balancers.
* Proxy Network Load Balancers.

Passthrough load balancers operate differently from proxy load balancers.

Passthrough designs preserve more of the original packet characteristics and do not terminate client connections in the same way as proxy-based products.

Proxy Network Load Balancers establish proxy connections and provide different traffic-handling capabilities.

Example command to list forwarding rules:

```bash
gcloud compute forwarding-rules list
```

Inspect backend services:

```bash
gcloud compute backend-services list
```

Inspect health checks:

```bash
gcloud compute health-checks list
```

Always select the product based on the required protocol, regional or global scope, and backend compatibility.

# 🗁 Linux IPVS Load Balancing

IP Virtual Server (IPVS) is a Linux kernel technology used to implement transport-level load balancing.

It is commonly used with the Linux Virtual Server (LVS) architecture.

IPVS supports scheduling algorithms such as:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* Weighted Least Connections.
* Destination Hashing.
* Source Hashing.

IPVS can operate with different forwarding methods, including:

* Network Address Translation.
* Direct Routing.
* IP Tunneling.

**Inspect IPVS Status**

```bash
sudo ipvsadm -L -n
```

**List Available IPVS Rules**

```bash
sudo ipvsadm -Ln --stats
```

**Inspect the IPVS Service**

```bash
sudo ipvsadm -Ln --rate
```

IPVS is useful for understanding kernel-level load balancing and high-performance Linux networking.

# 🗁 Common Layer 4 Load Balancing Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| TCP connections fail | Incorrect listener or backend port | Verify listener and backend configuration |
| UDP traffic is lost | Incorrect flow handling or network filtering | Inspect UDP configuration and packet flow |
| Backend is unhealthy | Health check cannot connect | Verify backend service and firewall rules |
| Connections reset unexpectedly | Backend failure or timeout | Inspect TCP connection behavior and logs |
| Uneven connection distribution | Long-lived connections or algorithm selection | Review backend utilization and scheduling method |
| Return traffic fails | Asymmetric routing or incorrect NAT | Verify return path and connection tracking |
| Client IP is hidden | Source NAT or proxy architecture | Configure supported client address preservation |
| New connections fail during maintenance | Backend removed without draining | Configure connection draining |
| High packet loss | Network congestion or capacity limits | Inspect interfaces, packet drops, and network metrics |
| Load balancer bypassed | Incorrect routing or direct backend exposure | Review routes and firewall policies |

# 🗁 Layer 4 Load Balancing Best Practices

* Choose Layer 4 when transport-level forwarding is sufficient.
* Select an appropriate TCP or UDP listener.
* Use health checks that reflect backend availability.
* Configure connection timeouts according to workload behavior.
* Use connection draining for backend maintenance.
* Verify return traffic routing.
* Understand NAT and source address preservation.
* Use multiple availability zones where appropriate.
* Monitor connection counts and network throughput.
* Review backend capacity and connection limits.
* Protect backend services with network security controls.
* Test failover and recovery.
* Account for long-lived connections.
* Validate UDP flow behavior separately from TCP.
* Document forwarding and routing architecture.

# 🗁 Practical Lab: Configure HAProxy for TCP Load Balancing

This lab demonstrates Layer 4 TCP load balancing using HAProxy.

**Requirements**

* One Linux server for HAProxy.
* Two backend Linux servers.
* Network connectivity between the systems.
* HAProxy installed on the load balancer.

**Step 1: Prepare Backend Server 1**

Create a simple TCP service:

```bash
nc -l 8081
```

On systems where the `nc` implementation requires it, use the appropriate listening option, such as `-l -p 8081`.

**Step 2: Prepare Backend Server 2**

Start another service:

```bash
nc -l 8082
```

Run each backend service on its own machine or in separate test environments.

**Step 3: Install HAProxy**

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install haproxy -y
```

**Step 4: Configure HAProxy**

Open the configuration file:

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Add a TCP frontend and backend configuration:

```haproxy
frontend tcp_frontend
    bind *:9000
    mode tcp
    default_backend tcp_backends

backend tcp_backends
    mode tcp
    balance roundrobin

    server backend1 192.0.2.10:8081 check
    server backend2 192.0.2.11:8082 check
```

Replace the example IP addresses with the actual backend addresses.

**Step 5: Validate Configuration**

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

**Step 6: Restart HAProxy**

```bash
sudo systemctl restart haproxy
```

**Step 7: Verify Service Status**

```bash
sudo systemctl status haproxy
```

**Step 8: Test the TCP Listener**

From a client machine:

```bash
nc LOAD_BALANCER_IP 9000
```

Send test data and observe which backend receives the connection.

For a more repeatable test, start backend services that print their identity when accepting connections.

**Step 9: Inspect HAProxy Logs**

```bash
sudo journalctl -u haproxy -f
```

**Step 10: Test Backend Failure**

Stop one backend service and attempt new connections.

Observe whether HAProxy detects the failed backend and directs new connections to the remaining available server.

The basic TCP check verifies connection availability. Production applications may require deeper health checks.

**Lab Outcome**

You have configured HAProxy in TCP mode, created a backend pool, enabled Round Robin distribution, and tested basic backend failure behavior.

# 🗁 Knowledge Check

1. What is Layer 4 load balancing?
2. Which OSI layer does Layer 4 load balancing use?
3. Which transport protocols are commonly supported?
4. What information does a Layer 4 load balancer use to forward traffic?
5. How does TCP establish a connection?
6. How does UDP differ from TCP?
7. Why does Layer 4 load balancing not require HTTP path inspection?
8. What is connection tracking?
9. What is Destination NAT?
10. What is Source NAT?
11. What is Direct Server Return?
12. What is the difference between a full proxy and direct forwarding?
13. How does a Layer 4 health check work?
14. Why does a successful TCP health check not guarantee application readiness?
15. What is connection draining?
16. How does Layer 4 load balancing differ from Layer 7 load balancing?
17. What is AWS Network Load Balancer?
18. What is Azure Load Balancer?
19. What are the main Google Cloud Network Load Balancer categories?
20. What is Linux IPVS?
21. Why can long-lived connections produce uneven traffic distribution?
22. What can cause asymmetric routing?
23. How can source IP preservation be affected by NAT?
24. Why should TCP and UDP workloads be tested separately?

# 🗁 Official Documentation

* [AWS Network Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
* [AWS Target Groups and Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html)
* [Azure Load Balancer Overview](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
* [Google Cloud Network Load Balancing](https://cloud.google.com/load-balancing/docs/network)
* [HAProxy Configuration Manual](https://docs.haproxy.org/)
* [Linux IPVS Documentation](https://docs.kernel.org/networking/ipvs-sysctl.html)
* [Linux Netfilter Connection Tracking](https://www.netfilter.org/documentation/)
* [RFC 9293 - Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
* [RFC 768 - User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)

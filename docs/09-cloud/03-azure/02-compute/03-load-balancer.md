# Azure Load Balancer

Azure Load Balancer is a Layer 4 (Transport Layer) load-balancing service that distributes incoming network traffic across multiple backend resources.

It operates at the TCP and UDP protocol level and distributes connections based on configured load-balancing rules and health probes.

Azure Load Balancer helps applications achieve:

* High availability.
* Improved application scalability.
* Network traffic distribution.
* Backend instance health monitoring.
* Fault tolerance.
* Efficient utilization of compute resources.

# 🗁 What Is Load Balancing?

Load balancing is the process of distributing incoming network requests across multiple servers or application instances.

Without load balancing, a single server may receive all incoming traffic, creating a performance bottleneck and a single point of failure.

With load balancing, traffic can be distributed across multiple healthy backend instances.

```mermaid
flowchart TB
    Clients["Application Clients"]
    LB["Azure Load Balancer"]
    VM1["Backend VM 1"]
    VM2["Backend VM 2"]
    VM3["Backend VM 3"]

    Clients --> LB
    LB --> VM1
    LB --> VM2
    LB --> VM3
```

# 🗁 Azure Load Balancer Architecture

Azure Load Balancer consists of several important components.

* **Frontend IP configuration:** Defines the IP address through which clients access the load balancer.
* **Backend pool:** Contains the network interfaces or supported IP-based backend resources that receive traffic.
* **Health probe:** Checks whether backend instances are healthy.
* **Load-balancing rule:** Defines how traffic is distributed between frontend and backend endpoints.
* **Inbound NAT rule:** Maps a frontend port to a specific backend instance.
* **Outbound rule:** Defines outbound connectivity behavior for backend instances.

```mermaid
flowchart TB
    Client["Client"]
    Frontend["Frontend IP Configuration"]
    Rule["Load-Balancing Rule"]
    Probe["Health Probe"]
    Backend["Backend Pool"]
    VM1["VM 1"]
    VM2["VM 2"]
    VM3["VM 3"]

    Client --> Frontend
    Frontend --> Rule
    Rule --> Backend
    Probe -. "Health Status" .-> Backend
    Backend --> VM1
    Backend --> VM2
    Backend --> VM3
```

# 🗁 Public and Internal Load Balancers

Azure Load Balancer supports two primary deployment types.

**Public Load Balancer**

A public Load Balancer uses a public frontend IP address to distribute traffic from external clients.

Typical use cases:

* Public-facing web applications.
* Internet-accessible APIs.
* Public application endpoints.
* Internet-facing services hosted on virtual machines.

**Internal Load Balancer**

An internal Load Balancer uses a private frontend IP address within an Azure virtual network.

Typical use cases:

* Internal application servers.
* Private APIs.
* Backend services.
* Multi-tier application architectures.
* Internal database or application connectivity where supported.

| Feature | Public Load Balancer | Internal Load Balancer |
|---|---|---|
| Frontend IP | Public IP | Private IP |
| Traffic source | External clients | Private network clients |
| Internet-facing | Yes, through its public frontend | No direct public frontend |
| Typical use | Public applications | Internal services |

# 🗁 Azure Load Balancer SKUs

Azure Load Balancer provides different SKU options.

**Standard Load Balancer**

Standard Load Balancer is designed for production workloads and provides:

* High availability.
* Availability Zone support where available.
* Advanced health probes.
* Outbound rules.
* Integration with virtual networks.
* High-performance Layer 4 load balancing.
* Network security group integration.

**Basic Load Balancer**

The Basic Load Balancer SKU was retired on September 30, 2025. New deployments should use Standard Load Balancer.

# 🗁 Load-Balancing Algorithms

Azure Load Balancer uses a hash-based distribution mechanism to select backend instances.

The default distribution uses a five-tuple hash based on:

* Source IP address.
* Source port.
* Destination IP address.
* Destination port.
* Protocol.

The hash determines which backend instance receives a connection.

Azure also supports alternative distribution modes:

| Distribution mode | Description |
|---|---|
| Default | Uses a five-tuple hash |
| Source IP affinity | Uses source and destination IP addresses |
| Source IP protocol affinity | Uses source IP, destination IP, and protocol |

These options affect connection distribution. They do not provide application-layer session awareness.

# 🗁 Health Probes

Health probes determine whether backend instances are available to receive traffic.

Azure Load Balancer supports probe protocols such as:

* TCP.
* HTTP.
* HTTPS.

A health probe periodically checks a configured endpoint or port.

For example:

```text
Protocol: HTTP
Port: 80
Path: /health
Interval: 5 seconds
Unhealthy threshold: 2
```

If a backend instance fails its health probe, Load Balancer stops directing new connections to that unhealthy instance.

When the instance becomes healthy again, it can receive new connections.

```mermaid
flowchart TD
    Start["Health Probe"]
    Check{"Backend Responds?"}
    Healthy["Mark Backend Healthy"]
    Unhealthy["Mark Backend Unhealthy"]
    Traffic["Receive New Connections"]
    Exclude["Stop Sending New Connections"]

    Start --> Check
    Check -->|Yes| Healthy
    Check -->|No| Unhealthy
    Healthy --> Traffic
    Unhealthy --> Exclude
```

Health probes should verify meaningful service availability rather than merely checking whether a machine is powered on.

# 🗁 Load-Balancing Rules

A load-balancing rule defines how traffic entering the frontend is distributed to the backend pool.

Important properties include:

* Frontend IP configuration.
* Backend pool.
* Protocol.
* Frontend port.
* Backend port.
* Health probe.
* Session persistence mode.
* Idle timeout.
* Floating IP configuration.

Example:

```text
Frontend IP: 20.10.10.10
Frontend Port: 80
Backend Port: 80
Protocol: TCP
Backend Pool: web-backend-pool
Health Probe: HTTP /health
```

Traffic arriving at the frontend on TCP port 80 is distributed to healthy backend instances on port 80.

# 🗁 Inbound NAT Rules

Inbound Network Address Translation (NAT) rules allow administrators to connect to individual backend instances through a Load Balancer frontend.

For example:

```text
Frontend IP: 20.10.10.10
Frontend Port: 50001
Backend VM: vm-web-01
Backend Port: 22
Protocol: TCP
```

This configuration maps an incoming connection to the SSH service of a specific backend VM.

Inbound NAT rules are useful for administrative access and troubleshooting. They should be restricted to trusted source networks.

# 🗁 Outbound Rules

Outbound rules provide explicit control over outbound connectivity from backend instances through a Load Balancer frontend.

They can define:

* Frontend public IP addresses.
* Backend pool.
* Allocated outbound ports.
* Idle timeout.
* TCP reset behavior.

Outbound rules are particularly relevant when multiple backend instances need predictable outbound connectivity.

For new architectures, evaluate whether a NAT Gateway is more appropriate for outbound internet connectivity.

# 🗁 Load Balancer and Virtual Machine Scale Sets

Azure Load Balancer commonly works with Virtual Machine Scale Sets.

The scale set manages backend instances, while the Load Balancer distributes network connections across healthy instances.

```mermaid
flowchart TB
    Users["Internet Users"]
    PublicIP["Public Frontend IP"]
    LB["Azure Load Balancer"]
    VMSS["Virtual Machine Scale Set"]
    VM1["Web VM 1"]
    VM2["Web VM 2"]
    VM3["Web VM 3"]
    Probe["Health Probe"]

    Users --> PublicIP
    PublicIP --> LB
    LB --> VMSS
    VMSS --> VM1
    VMSS --> VM2
    VMSS --> VM3
    Probe -. "Health Checks" .-> VM1
    Probe -. "Health Checks" .-> VM2
    Probe -. "Health Checks" .-> VM3
```

This architecture supports horizontal scaling and distributes connections across available application instances.

# 🗁 Layer 4 vs Layer 7 Load Balancing

Azure provides different load-balancing services for different network layers.

| Feature | Azure Load Balancer | Azure Application Gateway |
|---|---|---|
| OSI layer | Layer 4 | Layer 7 |
| Protocol awareness | TCP and UDP | HTTP and HTTPS |
| URL-based routing | No | Yes |
| Host-based routing | No | Yes |
| TLS termination | No | Yes |
| Web Application Firewall | No | Supported through WAF SKU |
| Typical use | Network traffic distribution | Web application traffic management |

Choose Azure Load Balancer for network-level distribution and Application Gateway for HTTP-aware routing and web application features.

# 🗁 Creating a Resource Group

Authenticate:

```bash
az login
```

Create a resource group:

```bash
az group create \
  --name rg-lb-lab \
  --location eastus
```

# 🗁 Creating a Public Load Balancer

Create a Standard public Load Balancer with a public IP address:

```bash
az network lb create \
  --resource-group rg-lb-lab \
  --name lb-web \
  --sku Standard \
  --public-ip-address lb-web-ip \
  --frontend-ip-name frontend \
  --backend-pool-name backend-pool
```

Inspect the Load Balancer:

```bash
az network lb show \
  --resource-group rg-lb-lab \
  --name lb-web \
  --output json
```

# 🗁 Creating a Health Probe

Create an HTTP health probe:

```bash
az network lb probe create \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --name web-health-probe \
  --protocol Http \
  --port 80 \
  --path /health \
  --interval 5 \
  --probe-threshold 2
```

The backend web application must expose the configured health endpoint.

# 🗁 Creating a Load-Balancing Rule

Create a rule that distributes HTTP traffic:

```bash
az network lb rule create \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --name http-rule \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name frontend \
  --backend-pool-name backend-pool \
  --probe-name web-health-probe
```

This rule distributes TCP connections arriving on frontend port 80 to healthy backend instances on port 80.

# 🗁 Managing the Backend Pool

Inspect backend pools:

```bash
az network lb address-pool list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

Backend membership is configured using the supported network interface or IP-based backend association workflow for the selected Load Balancer configuration.

For a network interface-based backend, use the network interface IP configuration to associate it with the backend pool.

# 🗁 Inspecting Load Balancer Rules

List load-balancing rules:

```bash
az network lb rule list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

List health probes:

```bash
az network lb probe list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

List frontend IP configurations:

```bash
az network lb frontend-ip list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

# 🗁 Monitoring Azure Load Balancer

Azure Monitor provides metrics and diagnostic capabilities for Load Balancer.

Important monitoring areas include:

* Health probe status.
* Data path availability.
* Network traffic volume.
* Backend connection distribution.
* SNAT port utilization where applicable.
* Failed connections.
* Data processed.

Monitoring helps identify unhealthy backends, traffic imbalance, and connectivity problems.

# 🗁 Security Best Practices

* Use Standard Load Balancer for production deployments.
* Apply NSGs to control inbound and outbound traffic.
* Restrict administrative ports.
* Avoid exposing backend VM addresses directly.
* Configure health probes for application availability.
* Use private frontends for internal services.
* Review outbound connectivity requirements.
* Monitor connection and SNAT behavior.
* Deploy across availability zones when appropriate.
* Use Application Gateway with WAF when HTTP-layer protection is required.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Backend receives no traffic | Backend not associated with pool | Inspect backend pool membership |
| Backend is unhealthy | Probe endpoint or port unavailable | Test the health probe configuration |
| Connection timeout | NSG or routing issue | Inspect network security rules |
| Uneven connection distribution | Hash-based connection behavior | Review distribution mode and client connections |
| Outbound connectivity fails | Outbound rule or SNAT issue | Inspect outbound configuration |
| Application returns errors | Application or backend configuration | Test backend directly |

Inspect the Load Balancer configuration:

```bash
az network lb show \
  --resource-group rg-lb-lab \
  --name lb-web \
  --output json
```

Inspect health probes:

```bash
az network lb probe list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output json
```

Review recent resource activity:

```bash
az monitor activity-log list \
  --resource-group rg-lb-lab \
  --max-events 30 \
  --output table
```

# 🗁 Practical Lab

**Objective:** Create a Standard Load Balancer and configure its frontend, backend pool, health probe, and HTTP rule.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-lb-practice \
  --location eastus
```

**Step 2: Create a public Load Balancer**

```bash
az network lb create \
  --resource-group rg-lb-practice \
  --name lb-practice \
  --sku Standard \
  --public-ip-address lb-practice-ip \
  --frontend-ip-name frontend \
  --backend-pool-name backend-pool
```

**Step 3: Create a health probe**

```bash
az network lb probe create \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --name http-probe \
  --protocol Http \
  --port 80 \
  --path /health
```

**Step 4: Create a load-balancing rule**

```bash
az network lb rule create \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --name http-rule \
  --protocol Tcp \
  --frontend-port 80 \
  --backend-port 80 \
  --frontend-ip-name frontend \
  --backend-pool-name backend-pool \
  --probe-name http-probe
```

**Step 5: Inspect the configuration**

```bash
az network lb show \
  --resource-group rg-lb-practice \
  --name lb-practice \
  --output json
```

**Step 6: Delete the lab resources**

```bash
az group delete \
  --name rg-lb-practice \
  --yes \
  --no-wait
```

This lab creates the Load Balancer configuration. A complete traffic-distribution test additionally requires backend VMs or supported backend resources, network connectivity, NSG rules, and a working health endpoint.

# 🗁 Knowledge Check

1. What is Azure Load Balancer?
2. Which OSI layer does Azure Load Balancer operate at?
3. What is the difference between public and internal Load Balancers?
4. What is a backend pool?
5. What is the purpose of a health probe?
6. How does the default five-tuple distribution work?
7. What is an inbound NAT rule?
8. What is the purpose of an outbound rule?
9. How does Azure Load Balancer integrate with VM Scale Sets?
10. When should Azure Application Gateway be selected instead of Azure Load Balancer?

# 🗁 Official Documentation

* [Azure Load Balancer Overview](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
* [Load Balancer Components](https://learn.microsoft.com/azure/load-balancer/components)
* [Load Balancer Health Probes](https://learn.microsoft.com/azure/load-balancer/load-balancer-custom-probe-overview)
* [Load Balancing Rules](https://learn.microsoft.com/azure/load-balancer/load-balancer-rules)
* [Outbound Rules](https://learn.microsoft.com/azure/load-balancer/outbound-rules)
* [Azure Application Gateway](https://learn.microsoft.com/azure/application-gateway/overview)
* [Azure CLI Load Balancer Commands](https://learn.microsoft.com/cli/azure/network/lb)

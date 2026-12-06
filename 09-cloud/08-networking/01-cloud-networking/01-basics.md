# Cloud Networking Fundamentals

Cloud networking fundamentals describe the core concepts, components, communication models, and technologies used to connect resources in cloud environments.

Cloud providers build networking capabilities on software-defined infrastructure. Customers create virtual networks, configure IP addressing, define traffic routes, apply security policies, and connect workloads through managed services.

Understanding these fundamentals is essential for designing secure, scalable, and highly available cloud architectures.

# 🗁 What Is a Cloud Network?

A cloud network is a logically isolated networking environment hosted on a cloud provider's infrastructure.

It enables communication between:

* Virtual machines.
* Containers and Kubernetes clusters.
* Managed databases.
* Serverless applications.
* Object and file storage services.
* Load balancers.
* External networks.
* On-premises data centers.

Cloud networks are created and managed through provider consoles, APIs, command-line tools, and Infrastructure as Code.

# 🗁 Software-Defined Networking

Software-Defined Networking (SDN) separates network control logic from the underlying forwarding infrastructure.

In cloud environments, customers define networking behavior through software interfaces while the cloud provider operates the physical network.

**Traditional networking**

```mermaid
flowchart TD
    Admin["Network Administrator"] --> Router["Physical Router"]
    Admin --> Switch["Physical Switch"]
    Router --> Network["Physical Network"]
    Switch --> Network
```

**Software-defined cloud networking**

```mermaid
flowchart TD
    Admin["Cloud Administrator"] --> API["Cloud Networking API"]
    API --> Controller["Network Control Plane"]
    Controller --> VirtualNetwork["Virtual Network Configuration"]
    VirtualNetwork --> Fabric["Provider Network Fabric"]
    Fabric --> Resources["Cloud Workloads"]
```

The control plane manages configuration and network policies. The data plane forwards packets according to the installed network state.

Customers generally configure logical networking resources rather than managing the provider's physical switches and routers.

# 🗁 Control Plane and Data Plane

Cloud networking has two important operational areas.

**Control plane**

The control plane manages network configuration and decisions.

Examples:

* Creating virtual networks.
* Configuring subnets.
* Defining route tables.
* Managing firewall rules.
* Establishing VPN connections.
* Advertising routes through routing protocols.

**Data plane**

The data plane handles actual network traffic.

Examples:

* Forwarding IP packets.
* Applying network filtering.
* Translating network addresses.
* Distributing traffic to backends.

```mermaid
flowchart TD
    A["Cloud Administrator"] --> B["Control Plane"]
    B --> C["Network Configuration"]
    C --> D["Data Plane"]
    D --> E["Packet Forwarding"]
    E --> F["Cloud Resources"]
```

A control-plane configuration operation can succeed while application connectivity still fails because of incorrect routes, firewall rules, service configuration, or application behavior.

# 🗁 IP Addressing in Cloud Networks

Cloud resources communicate using Internet Protocol addresses.

Two major IP versions are used:

| Version | Address size | Example |
|---|---:|---|
| IPv4 | 32 bits | `10.0.1.10` |
| IPv6 | 128 bits | `2001:db8:1::10` |

Cloud networks commonly use private IPv4 address ranges for internal communication.

The RFC 1918 private IPv4 ranges are:

| CIDR | Address range |
|---|---|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` |

Example cloud network:

```text
VPC: 10.0.0.0/16

Public Subnet:      10.0.1.0/24
Application Subnet: 10.0.2.0/24
Database Subnet:    10.0.3.0/24
```

Each subnet uses a non-overlapping portion of the VPC address range.

# 🗁 CIDR Notation

Classless Inter-Domain Routing (CIDR) represents an IP network and its prefix length.

Example:

```text
10.0.1.0/24
```

The `/24` prefix means that 24 bits represent the network portion.

For IPv4:

* `/16` provides 65,536 total addresses.
* `/24` provides 256 total addresses.
* `/26` provides 64 total addresses.
* `/28` provides 16 total addresses.

Cloud providers may reserve some addresses in each subnet for platform operations. Therefore, usable addresses can be fewer than the mathematical total.

# 🗁 Public and Private IP Addresses

A public IP address is globally routable on the public internet.

A private IP address is used for communication within private networks or through connected networks.

| Characteristic | Public IP | Private IP |
|---|---|---|
| Internet routability | Globally routable | Not globally routable |
| Typical usage | Public-facing services | Internal resources |
| Exposure | Can be directly reachable when permitted | Requires private connectivity or translation |
| Cost | May incur service charges | Depends on provider and resource |
| Security | Requires strict access controls | Still requires access controls |

Examples:

```text
Public IPv4: 203.0.113.10
Private IPv4: 10.0.1.10
```

The public address above is from a documentation-only address range.

A public IP address alone does not guarantee internet accessibility. Routing, firewall rules, listening services, and operating system configuration must also allow the connection.

# 🗁 Network Interfaces

A network interface connects a compute resource to a virtual network.

It provides network attachment and commonly includes:

* Private IP addresses.
* Optional public IP association.
* Security policy associations.
* Subnet membership.
* MAC address information.
* Network-specific configuration.

Cloud providers use different names:

| Provider | Common terminology |
|---|---|
| AWS | Elastic Network Interface (ENI) |
| Google Cloud | Network interface on a VM |
| Azure | Network Interface (NIC) |

A virtual machine may support multiple network interfaces depending on its machine type and platform limits.

# 🗁 Network Ports and Protocols

Network communication commonly uses transport-layer protocols such as TCP and UDP.

| Protocol | Default port | Typical purpose |
|---|---:|---|
| HTTP | TCP 80 | Web traffic |
| HTTPS | TCP 443 | Encrypted web traffic |
| SSH | TCP 22 | Remote administration |
| RDP | TCP 3389 | Windows remote desktop |
| DNS | UDP/TCP 53 | Name resolution |
| PostgreSQL | TCP 5432 | Database connections |
| MySQL | TCP 3306 | Database connections |
| SMTP | TCP 25 | Mail transfer |

Firewall policies can control traffic by protocol, port, source, and destination, depending on the platform.

Opening a port in a cloud firewall does not automatically configure the application or operating system to accept connections.

# 🗁 Network Topology

Network topology describes how network components and resources are connected.

Common cloud network topologies include:

**Three-tier topology**

```mermaid
flowchart TD
    Internet["Internet"] --> Web["Web Tier"]
    Web --> App["Application Tier"]
    App --> DB["Database Tier"]
```

**Hub-and-spoke topology**

```mermaid
flowchart TD
    Hub["Hub Network"] --> A["Application Network"]
    Hub --> B["Development Network"]
    Hub --> C["Shared Services Network"]
    Hub --> D["On-Premises Network"]
```

**Mesh topology**

```mermaid
flowchart TD
    A["Network A"] <--> B["Network B"]
    B <--> C["Network C"]
    C <--> A
```

The choice depends on network scale, connectivity requirements, security boundaries, routing complexity, and operational ownership.

# 🗁 Network Communication Models

Cloud resources communicate through different network paths.

**Same-subnet communication**

Resources in the same subnet can generally communicate using private addresses, subject to applicable security policies.

**Cross-subnet communication**

Resources in different subnets communicate through the virtual network's routing infrastructure.

**Cross-VPC or cross-VNet communication**

Separate virtual networks may communicate through peering, transit networking, VPN, or other supported connectivity services.

**Internet communication**

Resources communicate with public internet destinations through supported public routing and gateway services.

**Private service communication**

Applications access supported cloud services through private connectivity mechanisms.

```mermaid
flowchart TD
    A["Virtual Machine A"] --> B["Same Subnet"]
    C["Virtual Machine B"] --> B
    B --> D["Virtual Network Routing"]
    D --> E["Other Subnet"]
    D --> F["Network Peering"]
    D --> G["Internet Gateway"]
    D --> H["Private Service Endpoint"]
```

# 🗁 Network Latency and Bandwidth

Two important network performance characteristics are latency and bandwidth.

**Latency**

Latency is the time required for data to travel between endpoints.

It is commonly measured in milliseconds.

Factors affecting latency include:

* Physical distance.
* Network congestion.
* Routing paths.
* Processing overhead.
* Encryption and inspection.
* Service architecture.

**Bandwidth**

Bandwidth describes the maximum data transfer capacity of a network connection.

It is commonly expressed in Mbps or Gbps.

High bandwidth does not necessarily mean low latency.

For example, a high-capacity connection between distant regions can still have significant round-trip latency.

# 🗁 Network Throughput

Throughput is the actual rate at which data is successfully transferred.

It can be lower than available bandwidth because of:

* Packet loss.
* Congestion.
* Protocol overhead.
* CPU limitations.
* Disk performance.
* Application constraints.
* Network service limits.

When investigating performance, measure throughput at the application level as well as network-interface metrics.

# 🗁 Packet Flow

When an application sends a network request, data passes through multiple processing stages.

A simplified packet flow:

```mermaid
sequenceDiagram
    participant A as Client
    participant N as Cloud Network
    participant F as Firewall
    participant S as Server
    A->>N: Send packet
    N->>F: Apply network policy
    F->>S: Forward permitted traffic
    S-->>F: Response packet
    F-->>N: Apply return-path policy
    N-->>A: Deliver response
```

Actual processing order and network enforcement mechanisms vary by cloud provider and service.

# 🗁 Stateful and Stateless Networking

**Stateful networking**

A stateful firewall tracks connection state.

For example, when an allowed client initiates a TCP connection, the firewall can permit corresponding response traffic without requiring a separate reverse-direction rule.

**Stateless networking**

A stateless filtering mechanism evaluates packets independently according to configured rules.

Return traffic may require explicit rules.

| Characteristic | Stateful | Stateless |
|---|---|---|
| Connection tracking | Yes | No |
| Return traffic | Commonly handled automatically | May require explicit rules |
| Rule complexity | Often simpler for applications | Requires careful direction-specific rules |
| Typical example | AWS Security Groups | AWS Network ACLs |

Do not assume that every cloud firewall has identical stateful behavior. Verify the semantics of the selected service.

# 🗁 Cloud Network Availability Zones

Cloud providers distribute infrastructure across geographic regions and availability zones.

A region is a geographic deployment area. An availability zone is an isolated infrastructure location within a region, where the provider offers that model.

Applications can use multiple zones to improve availability.

```mermaid
flowchart TD
    VPC["Regional Virtual Network"] --> Z1["Availability Zone A"]
    VPC --> Z2["Availability Zone B"]
    VPC --> Z3["Availability Zone C"]
    Z1 --> A["Application Instance A"]
    Z2 --> B["Application Instance B"]
    Z3 --> C["Application Instance C"]
```

Subnet and resource placement models vary by provider. For example, AWS subnets are associated with a single availability zone, while Google Cloud VPC networks are global resources with regional subnets.

# 🗁 Cloud Networking Responsibilities

Cloud networking follows a shared responsibility model.

| Responsibility | Cloud provider | Customer |
|---|---|---|
| Physical network infrastructure | Responsible | Not responsible |
| Physical routers and switches | Responsible | Not responsible |
| Virtual network configuration | Provides platform | Configures resources |
| IP address planning | Provides capabilities | Designs address plan |
| Firewall policies | Provides services | Defines appropriate rules |
| Application security | Platform protection | Secures application |
| Network monitoring | Provides tools | Configures and reviews monitoring |
| Access management | Provides IAM capabilities | Assigns permissions |

The exact division of responsibility depends on the service and deployment model.

# 🗁 Practical Lab: Explore Cloud Networking Fundamentals

This lab uses AWS CLI to inspect a VPC and its networking resources.

**Prerequisites**

* AWS CLI installed.
* Authenticated AWS credentials.
* Permission to describe EC2 networking resources.

**Step 1: Verify AWS identity**

```bash
aws sts get-caller-identity
```

**Step 2: List VPCs**

```bash
aws ec2 describe-vpcs \
  --query "Vpcs[*].{VpcId:VpcId,CIDR:CidrBlock,State:State}"
```

**Step 3: List subnets**

```bash
aws ec2 describe-subnets \
  --query "Subnets[*].{SubnetId:SubnetId,VpcId:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone}"
```

**Step 4: Inspect route tables**

```bash
aws ec2 describe-route-tables \
  --query "RouteTables[*].{RouteTableId:RouteTableId,VpcId:VpcId,Routes:Routes}"
```

**Step 5: Inspect security groups**

```bash
aws ec2 describe-security-groups \
  --query "SecurityGroups[*].{Name:GroupName,GroupId:GroupId,VpcId:VpcId}"
```

**Step 6: Analyze the network**

Identify:

* VPC address ranges.
* Subnet address ranges.
* Availability zone distribution.
* Route table associations.
* Internet gateway routes.
* Security group ingress and egress policies.

**Step 7: Document the architecture**

Create a Mermaid diagram showing the VPC, subnets, routing, and compute resources.

# 🗁 Troubleshooting Fundamentals

When a cloud resource cannot communicate with another resource, investigate the network path systematically.

| Symptom | Possible cause |
|---|---|
| Connection timeout | Firewall, route, or connectivity issue |
| Connection refused | Service not listening or host-level rejection |
| DNS resolution failure | DNS configuration or resolver issue |
| No internet access | Missing route, gateway, or egress configuration |
| Cross-network communication failure | Missing connectivity or return route |
| Intermittent latency | Congestion, capacity, or application issue |
| Packet loss | Network or endpoint resource constraints |

A useful troubleshooting sequence:

```mermaid
flowchart TD
    A["Connectivity Failure"] --> B["Check DNS Resolution"]
    B --> C["Check Source and Destination IP"]
    C --> D["Check Routes"]
    D --> E["Check Firewall Policies"]
    E --> F["Check Listening Port"]
    F --> G["Check Application"]
    G --> H["Review Logs and Metrics"]
```

# 🗁 Best Practices

* Plan IP address ranges before creating networks.
* Avoid overlapping CIDR ranges.
* Use private addressing for internal workloads.
* Separate workloads by trust boundary.
* Apply least-privilege network policies.
* Prefer managed network services where appropriate.
* Distribute critical workloads across availability zones.
* Monitor latency, throughput, and packet loss.
* Document network paths and dependencies.
* Automate repeatable configurations with IaC.
* Review network permissions and routes regularly.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is software-defined networking?
2. What is the difference between the control plane and data plane?
3. What is CIDR notation?
4. What is the difference between public and private IP addresses?
5. What is a cloud network interface?
6. What is the difference between latency and bandwidth?
7. What is network throughput?
8. What is the difference between stateful and stateless filtering?
9. Why are availability zones important?
10. What are the customer responsibilities in cloud networking?

**Practical Exercises**

1. Calculate the total IPv4 address capacity of a `/24` subnet.
2. Design a three-tier network using private IPv4 ranges.
3. Compare stateful and stateless network filtering.
4. Inspect VPCs, subnets, and route tables using AWS CLI.
5. Draw a hub-and-spoke network architecture.
6. Explain how a request travels from an internet client to a private database.
7. Create a troubleshooting checklist for failed cloud connectivity.

# 🗁 Summary

Cloud networking uses software-defined infrastructure to provide isolated, programmable, and scalable connectivity.

Its fundamentals include IP addressing, network interfaces, routing, packet forwarding, traffic direction, network topology, latency, bandwidth, and availability zones.

The control plane manages configuration, while the data plane forwards network traffic. Stateful and stateless security mechanisms control communication according to different rules.

A strong understanding of these concepts provides the foundation for designing VPCs, subnets, routing architectures, internet connectivity, firewalls, load balancers, and private cloud connectivity.

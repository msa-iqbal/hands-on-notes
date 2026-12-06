# Route Tables

Route tables are fundamental components of cloud networking. They determine how network traffic travels between subnets, virtual networks, gateways, internet destinations, and other connected networks.

Every networked workload depends on routing decisions to reach its destination. Incorrect route configurations can cause connectivity failures, unexpected traffic paths, security exposure, and asymmetric routing.

Cloud platforms use route tables to control traffic forwarding at the virtual network level. Understanding their behavior is essential for designing reliable, secure, and scalable cloud architectures.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand route tables and routing fundamentals.
* Explain how destination-based routing works.
* Understand local, default, static, and dynamic routes.
* Configure routes for public and private subnets.
* Understand route priority and longest-prefix matching.
* Work with route tables in AWS, Azure, and Google Cloud.
* Understand route propagation and route associations.
* Troubleshoot common routing problems.
* Design routing architectures for production environments.

# 🗁 What Is a Route Table?

A route table is a collection of routing rules that determine where network packets should be forwarded based on their destination IP address.

Each route generally contains:

* Destination CIDR: The destination network or address range.
* Next hop: The gateway, interface, appliance, or target used to reach the destination.
* Priority or preference: A platform-specific mechanism for selecting between eligible routes.
* Route type: Static, dynamic, system-generated, or propagated, depending on the provider.

Example:

| Destination | Next hop |
|---|---|
| `10.0.0.0/16` | Local |
| `10.1.0.0/16` | VPC Peering |
| `0.0.0.0/0` | Internet Gateway |
| `172.16.0.0/16` | VPN Gateway |

When a workload sends a packet, the networking platform examines the applicable routes and selects the most appropriate route for the destination.

# 🗁 How Routing Works

Consider a virtual network with the following address ranges:

```text
VPC: 10.0.0.0/16

Subnet A: 10.0.1.0/24
Subnet B: 10.0.2.0/24
Subnet C: 10.0.3.0/24
```

A workload in Subnet A wants to communicate with a destination in Subnet B.

The routing system checks the destination address against available routes. If the destination belongs to the same VPC, the local route handles the traffic.

```mermaid
flowchart TD
    A["Source Workload"] --> B["Generate Packet"]
    B --> C["Inspect Destination IP"]
    C --> D["Evaluate Applicable Routes"]
    D --> E["Select Best Matching Route"]
    E --> F["Forward to Next Hop"]
    F --> G["Destination Network"]
```

For example:

```text
Source IP:      10.0.1.10
Destination IP: 10.0.2.20

Matching route:
10.0.0.0/16 → Local
```

The packet is forwarded within the virtual network rather than through the internet gateway.

# 🗁 Route Table Components

**Destination CIDR**

Defines the network or address range that the route matches.

Examples:

```text
10.0.0.0/16
192.168.1.0/24
172.16.0.0/12
0.0.0.0/0
::/0
```

`0.0.0.0/0` represents all IPv4 destinations, while `::/0` represents all IPv6 destinations.

**Next hop**

Identifies where matching traffic should be sent.

Common next hops include:

* Local network.
* Internet Gateway.
* NAT Gateway.
* VPN Gateway.
* Virtual network peering.
* Transit Gateway.
* Network virtual appliance.
* Cloud Router or provider-managed routing target.

**Route priority**

When multiple routes match a destination, the platform uses its route-selection rules.

Longest-prefix matching is a common principle: a more specific destination prefix takes precedence over a less specific prefix.

For routes with equal prefix lengths, provider-specific route priority, origin, and other attributes determine the selected path.

# 🗁 Longest-Prefix Matching

Longest-prefix matching selects the route with the most specific matching network prefix.

Consider these routes:

| Destination | Next hop |
|---|---|
| `0.0.0.0/0` | Internet Gateway |
| `10.0.0.0/8` | VPN Gateway |
| `10.20.0.0/16` | Transit Gateway |
| `10.20.30.0/24` | Network Appliance |

A packet destined for `10.20.30.50` matches all four routes.

The most specific matching route is:

```text
10.20.30.0/24 → Network Appliance
```

A packet destined for `10.20.40.50` instead matches:

```text
10.20.0.0/16 → Transit Gateway
```

A packet destined for `172.20.1.10` matches:

```text
0.0.0.0/0 → Internet Gateway
```

The following diagram illustrates the selection process.

```mermaid
flowchart TD
    A["Destination: 10.20.30.50"] --> B["Compare Route Prefixes"]
    B --> C["0.0.0.0/0"]
    B --> D["10.0.0.0/8"]
    B --> E["10.20.0.0/16"]
    B --> F["10.20.30.0/24"]
    F --> G["Longest Match"]
    G --> H["Network Appliance"]
```

Longest-prefix matching does not mean that the route with the numerically highest priority always wins. Route-selection behavior also depends on the cloud provider's routing implementation.

# 🗁 Types of Routes

**Local routes**

Local routes provide connectivity within a virtual network.

Example:

```text
Destination: 10.0.0.0/16
Target:      Local
```

They allow subnets within the same network to communicate, subject to security controls.

**Default routes**

Default routes match destinations that do not have a more specific route.

IPv4:

```text
0.0.0.0/0
```

IPv6:

```text
::/0
```

A default route may direct traffic to an internet gateway, NAT device, firewall, or another routing target.

**Static routes**

Static routes are explicitly configured by an administrator or automation system.

Example:

```text
Destination: 192.168.50.0/24
Next hop:    VPN Gateway
```

Static routes are useful for predictable network paths and smaller environments.

**Dynamic routes**

Dynamic routes are learned through routing protocols such as BGP.

They are commonly used in:

* Hybrid cloud networks.
* Site-to-site VPN connections.
* Dedicated network connections.
* Large enterprise environments.
* Multi-cloud connectivity.

**Propagated routes**

Some cloud providers can automatically distribute routes learned from gateways or connected networks into route tables.

Route propagation reduces manual route maintenance but requires careful control over which networks are advertised and accepted.

# 🗁 Public Subnet Route Tables

A public subnet commonly uses a route table containing a route to an Internet Gateway.

Example AWS configuration:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

Architecture:

```mermaid
flowchart TD
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> RT["Public Route Table"]
    RT --> Public["Public Subnet"]
    Public --> Instance["Internet-Facing Resource"]
```

A route to an Internet Gateway alone does not guarantee that a resource is publicly accessible. Appropriate public addressing and security policies are also required.

# 🗁 Private Subnet Route Tables

Private subnets generally avoid direct inbound internet connectivity.

They may use a NAT Gateway or another controlled egress service for outbound internet access.

Example:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | NAT Gateway |

Architecture:

```mermaid
flowchart TD
    Private["Private Subnet"] --> RT["Private Route Table"]
    RT --> NAT["NAT Gateway"]
    NAT --> IGW["Internet Gateway"]
    IGW --> Internet["Internet"]
```

The NAT Gateway allows private workloads to initiate outbound connections without requiring each workload to have a public IPv4 address.

Return traffic for established connections is handled by the NAT service.

# 🗁 Route Table Association

A route table must apply to the network resources whose traffic it is intended to control.

Cloud platforms implement this relationship differently.

In AWS, a route table is associated with one or more subnets. Each subnet uses one associated route table at a time. If no explicit association exists, the VPC's main route table is used.

In Azure, user-defined routes are placed in route tables and associated with subnets.

In Google Cloud, routes are generally defined at the VPC network level, with applicable routes selected for VM traffic according to route priority, destination specificity, and other routing rules. Some routes can be scoped using network tags or supported service-account targeting.

# 🗁 Route Table Design

A production environment should use route tables that reflect workload boundaries and security requirements.

Example:

```text
VPC: 10.50.0.0/16

Public Subnet:
  10.50.1.0/24

Private Application Subnet:
  10.50.11.0/24

Private Database Subnet:
  10.50.21.0/24
```

Example routing policy:

| Destination | Public Subnet | Application Subnet | Database Subnet |
|---|---|---|---|
| `10.50.0.0/16` | Local | Local | Local |
| `0.0.0.0/0` | Internet Gateway | NAT Gateway | No direct internet route |
| Corporate network | VPN Gateway | VPN Gateway | Restricted route where required |

A separate route table for the database subnet can prevent unnecessary internet egress.

The actual security boundary must also include firewall rules, security groups, network ACLs, and workload-level controls.

# 🗁 AWS Route Tables

AWS VPC route tables determine where traffic from associated subnets is directed.

Important concepts:

* Main route table.
* Custom route tables.
* Subnet associations.
* Local routes.
* Internet Gateway routes.
* NAT Gateway routes.
* Transit Gateway routes.
* VPC peering routes.
* Gateway endpoint routes.
* Route propagation from supported gateways.

List route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

Create a route table:

```bash
aws ec2 create-route-table \
  --vpc-id vpc-xxxxxxxx
```

Create a default internet route:

```bash
aws ec2 create-route \
  --route-table-id rtb-xxxxxxxx \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-xxxxxxxx
```

Associate a route table with a subnet:

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx
```

Create a route through a NAT Gateway:

```bash
aws ec2 create-route \
  --route-table-id rtb-private \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-xxxxxxxx
```

Inspect route details:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-xxxxxxxx
```

A route can be in an active or blackhole state. A blackhole route indicates that its target is unavailable or otherwise unusable.

# 🗁 Azure Route Tables

Azure uses system routes, user-defined routes (UDRs), and supported routes learned through virtual network connectivity.

A user-defined route can direct traffic to a specific next-hop type.

Common next-hop types include:

* Virtual network.
* Internet.
* Virtual network gateway.
* Virtual appliance.
* None.

Create an Azure route table:

```bash
az network route-table create \
  --resource-group rg-network \
  --name application-route-table \
  --location eastus
```

Create a route through a virtual appliance:

```bash
az network route-table route create \
  --resource-group rg-network \
  --route-table-name application-route-table \
  --name route-to-firewall \
  --address-prefix 10.20.0.0/16 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.10.1.4
```

Associate the route table with a subnet:

```bash
az network vnet subnet update \
  --resource-group rg-network \
  --vnet-name production-vnet \
  --name application-subnet \
  --route-table application-route-table
```

List routes:

```bash
az network route-table route list \
  --resource-group rg-network \
  --route-table-name application-route-table \
  --output table
```

Azure effective routes show the routes applicable to a network interface and help identify the selected path.

User-defined routes can override certain system routes according to Azure's route-selection rules. Virtual network peering, service endpoints, and gateway route propagation have additional provider-specific behavior.

# 🗁 Google Cloud Routes

Google Cloud VPC networks use routes to direct packets toward their destinations.

Common route types include:

* System-generated subnet routes.
* Static routes.
* Dynamic routes learned through Cloud Router and BGP.
* Policy-based routing configurations where supported.

Create a static route:

```bash
gcloud compute routes create route-to-network \
  --network=production-vpc \
  --destination-range=192.168.50.0/24 \
  --next-hop-gateway=default-internet-gateway \
  --priority=1000
```

List routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Describe a route:

```bash
gcloud compute routes describe route-to-network
```

A route can also direct traffic through a VPN tunnel, instance, or supported gateway target, depending on the network architecture.

Google Cloud uses route priority values in which a lower numerical value represents higher priority when comparing applicable routes with equivalent destination specificity.

The VPC route-selection process also considers destination specificity and other routing rules.

# 🗁 Route Propagation

Route propagation distributes network routes from connected gateways or routing systems into route tables.

It is particularly useful in hybrid and large-scale cloud architectures.

Example:

```mermaid
flowchart TD
    OnPrem["On-Premises Network"] --> Router["Customer Router"]
    Router --> VPN["Cloud VPN"]
    VPN --> BGP["BGP Route Exchange"]
    BGP --> CloudRouter["Cloud Routing Service"]
    CloudRouter --> Routes["Learned Routes"]
    Routes --> Cloud["Cloud Network"]
```

For example, an on-premises network may advertise:

```text
192.168.100.0/24
192.168.200.0/24
172.20.0.0/16
```

The cloud environment can learn these routes through BGP and use them to reach on-premises systems.

Route propagation reduces manual configuration but can introduce unexpected paths if route advertisements are not filtered.

Use route filters, prefix limits, and clear network ownership to control route distribution.

# 🗁 Hybrid Cloud Routing

Hybrid cloud routing connects cloud networks with on-premises infrastructure.

Common connectivity options include:

* Site-to-site VPN.
* Dedicated private connections.
* Partner interconnect services.
* Transit gateways.
* Cloud routers.
* Network virtual appliances.

Example:

```mermaid
flowchart LR
    OnPrem["On-Premises Network"]
    Router["Customer Edge Router"]
    VPN["VPN or Dedicated Link"]
    Cloud["Cloud Gateway"]
    VPC["Cloud VPC"]
    Apps["Cloud Applications"]

    OnPrem --> Router
    Router --> VPN
    VPN --> Cloud
    Cloud --> VPC
    VPC --> Apps
```

A hybrid routing design should consider:

* Non-overlapping IP address ranges.
* Route advertisement policies.
* Redundant connections.
* Failover behavior.
* Routing convergence.
* Network latency.
* Firewall policies.
* Asymmetric traffic paths.

# 🗁 Transit Routing

Transit routing connects multiple networks through a central routing component.

A hub-and-spoke architecture is a common example.

```mermaid
flowchart TD
    Hub["Central Transit Network"]
    Hub --> VPC1["Production VPC"]
    Hub --> VPC2["Development VPC"]
    Hub --> VPC3["Shared Services VPC"]
    Hub --> OnPrem["On-Premises Network"]
    Hub --> Security["Central Firewall"]
```

Benefits include:

* Centralized connectivity management.
* Reduced point-to-point connections.
* Shared network inspection.
* Simplified hybrid connectivity.
* Centralized route control.

AWS Transit Gateway and Azure Virtual WAN are examples of managed connectivity architectures. Google Cloud provides Network Connectivity Center and other networking services for hub-based connectivity.

Transit architectures require explicit route configuration and security controls. Connecting networks to a hub does not automatically guarantee unrestricted communication between every connected network.

# 🗁 Asymmetric Routing

Asymmetric routing occurs when traffic travels through different paths in opposite directions.

Example:

```mermaid
flowchart TD
    A["Client"] --> B["Firewall A"]
    B --> C["Server"]
    C --> D["Firewall B"]
    D --> A
```

This can cause problems for stateful firewalls and network appliances that expect both directions of a connection to pass through the same inspection path.

Potential causes include:

* Multiple gateways.
* Incorrect route priorities.
* Unequal BGP advertisements.
* Inconsistent subnet route tables.
* Multi-region routing configurations.
* Load-balancer and firewall integration errors.

Mitigation strategies include:

* Consistent route design.
* Symmetric routing policies.
* Stateful firewall-aware topology.
* Properly configured BGP attributes.
* Route inspection and packet tracing.

# 🗁 Routing Security

Routing configuration is part of the network security boundary.

Poorly designed routes can bypass security appliances, expose internal networks, or create unintended connectivity.

Recommended controls:

* Restrict route modification permissions.
* Review changes to default routes.
* Use centralized inspection where required.
* Prevent unauthorized route advertisements.
* Avoid overlapping network CIDRs.
* Separate production and development routing domains.
* Monitor route changes.
* Validate infrastructure-as-code changes before deployment.
* Use explicit egress policies.
* Audit gateway and transit attachments.

Route tables control traffic paths, but they do not replace firewall rules or workload authentication.

# 🗁 Troubleshooting Route Tables

When a resource cannot reach a destination, investigate the complete network path.

**Check the destination address**

Confirm the destination IP address and subnet.

**Inspect the route table**

Identify the route that should match the destination.

**Verify the next hop**

Ensure the gateway, tunnel, appliance, or peering connection is operational.

**Check security controls**

Inspect security groups, network ACLs, firewall rules, and operating-system firewalls.

**Inspect effective routes**

Use provider tools to determine which routes actually apply to the workload.

**Check return traffic**

Verify that the destination network has a valid return route.

**Test connectivity**

Use tools such as:

```bash
ip route
```

```bash
ip route get 10.20.30.50
```

```bash
traceroute 10.20.30.50
```

```bash
tracepath 10.20.30.50
```

```bash
ping 10.20.30.50
```

A failed ping does not necessarily prove a routing failure. ICMP may be blocked while application traffic remains available.

Useful provider-specific tools include:

| Provider | Diagnostic capabilities |
|---|---|
| AWS | VPC Reachability Analyzer, VPC Flow Logs, route table inspection |
| Azure | Network Watcher, effective routes, next hop, connection troubleshoot |
| Google Cloud | Network Intelligence Center, Connectivity Tests, VPC Flow Logs |

# 🗁 Common Routing Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| No internet access | Missing default route | Inspect route table |
| Private network unreachable | Missing network route | Check destination CIDR |
| VPN connection established but traffic fails | Missing propagated or static route | Inspect both routing domains |
| Traffic bypasses firewall | Incorrect route priority or association | Inspect effective routes |
| Return packets are missing | Missing reverse route | Check destination-side routing |
| Route is blackhole | Target is unavailable | Inspect gateway or target state |
| Peered networks cannot communicate | Missing route or unsupported transit path | Check peering configuration |
| Intermittent connectivity | Route convergence or failover issues | Inspect routing events and BGP state |

# 🗁 Route Table Best Practices

* Maintain a documented IP address plan.
* Avoid overlapping CIDR ranges.
* Use separate route tables for distinct workload roles when appropriate.
* Keep public and private traffic paths explicit.
* Use centralized routing for large network environments.
* Avoid unnecessary default routes.
* Control route propagation.
* Monitor route changes and gateway health.
* Validate return paths.
* Design redundant network connections.
* Use infrastructure as code for repeatable configuration.
* Restrict permissions to modify routes.
* Test route changes in non-production environments.
* Review effective routes after network changes.
* Document routing dependencies and ownership.

# 🗁 Practical Lab: Configure Cloud Routing

**Scenario**

Design a cloud network with public, application, and database subnets.

Requirements:

* One VPC.
* One public subnet.
* One private application subnet.
* One private database subnet.
* Internet Gateway.
* NAT Gateway.
* Separate route tables.
* Restricted database connectivity.

**Step 1: Define the address plan**

```text
VPC: 10.80.0.0/16

Public Subnet:       10.80.1.0/24
Application Subnet:  10.80.11.0/24
Database Subnet:     10.80.21.0/24
```

**Step 2: Configure the public route table**

```text
Destination       Target
10.80.0.0/16      Local
0.0.0.0/0         Internet Gateway
```

**Step 3: Configure the application route table**

```text
Destination       Target
10.80.0.0/16      Local
0.0.0.0/0         NAT Gateway
```

**Step 4: Configure the database route table**

```text
Destination       Target
10.80.0.0/16      Local
```

Add only the additional routes required by the database architecture.

**Step 5: Associate route tables**

Associate each route table with its corresponding subnet.

**Step 6: Verify connectivity**

Test:

* Public frontend connectivity.
* Application outbound connectivity.
* Application-to-database communication.
* Database isolation from direct internet access.
* Return routing.
* Firewall enforcement.

**Step 7: Draw the final architecture**

```mermaid
flowchart TD
    Internet["Internet"]
    IGW["Internet Gateway"]
    NAT["NAT Gateway"]
    PublicRT["Public Route Table"]
    PrivateRT["Private Route Table"]
    DBRT["Database Route Table"]
    Public["Public Subnet"]
    App["Application Subnet"]
    DB["Database Subnet"]

    Internet --> IGW
    IGW --> PublicRT
    PublicRT --> Public
    Public --> NAT
    NAT --> IGW
    App --> PrivateRT
    PrivateRT --> NAT
    DB --> DBRT
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a route table?
2. What information does a route entry contain?
3. What is a destination CIDR?
4. What is a next hop?
5. How does longest-prefix matching work?
6. What is the difference between static and dynamic routing?
7. What is route propagation?
8. How does a public subnet route table differ from a private subnet route table?
9. What causes asymmetric routing?
10. Why is return-path routing important?
11. How does a transit gateway simplify network connectivity?
12. Why should route changes be monitored?

**Practical Exercises**

1. Create an AWS custom route table.
2. Associate a route table with a subnet.
3. Add an Internet Gateway route.
4. Add a NAT Gateway route.
5. Configure an Azure user-defined route.
6. Inspect Azure effective routes.
7. Create a Google Cloud static route.
8. Compare route-selection behavior across AWS, Azure, and Google Cloud.
9. Design a hybrid cloud routing architecture.
10. Troubleshoot a missing return route.
11. Create a hub-and-spoke routing diagram.
12. Document a production routing policy.

# 🗁 Summary

Route tables determine how cloud network traffic reaches its destination. They use destination prefixes and next-hop targets to direct packets through local networks, gateways, VPNs, NAT services, and network appliances.

Understanding route associations, longest-prefix matching, route propagation, and return paths is essential for building reliable cloud networking architectures.

Well-designed routing separates public and private traffic, supports hybrid connectivity, prevents unintended network paths, and makes cloud infrastructure easier to troubleshoot and operate.

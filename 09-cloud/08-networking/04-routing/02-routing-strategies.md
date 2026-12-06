# Routing Strategies

Routing strategies define how network traffic is directed across cloud networks, data centers, regions, and external environments.

A route table provides the actual forwarding rules, while a routing strategy describes the overall approach used to design, distribute, prioritize, and manage those routes.

Effective routing strategies are essential for cloud scalability, high availability, network security, hybrid connectivity, disaster recovery, and performance optimization.

Cloud architects must consider more than basic connectivity. They must also understand traffic distribution, route selection, failover, network segmentation, routing convergence, and operational complexity.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand common network routing strategies.
* Compare static and dynamic routing.
* Understand default routing and policy-based routing.
* Design hub-and-spoke and full-mesh architectures.
* Understand BGP-based cloud connectivity.
* Design routing for high availability and disaster recovery.
* Understand multi-region routing.
* Identify routing security considerations.
* Select appropriate routing strategies for different workloads.

# 🗁 What Is a Routing Strategy?

A routing strategy is a planned approach for determining how network traffic moves between connected networks and destinations.

It considers:

* Network topology.
* IP address allocation.
* Routing protocols.
* Route selection.
* Traffic priorities.
* Network segmentation.
* Gateway placement.
* Redundancy and failover.
* Security inspection.
* Performance requirements.

For example, an organization may use a hub-and-spoke architecture to connect multiple application networks through a central transit network.

```mermaid
flowchart TD
    Hub["Central Network Hub"]
    Hub --> Prod["Production Network"]
    Hub --> Dev["Development Network"]
    Hub --> Shared["Shared Services"]
    Hub --> OnPrem["On-Premises Network"]
```

This approach centralizes connectivity and makes routing policies easier to manage.

# 🗁 Static Routing

Static routing uses manually configured routes to determine network paths.

An administrator defines the destination network and its next hop.

Example:

```text
Destination: 192.168.100.0/24
Next Hop:    10.0.1.1
```

The route remains configured until an administrator or automation process changes or removes it.

**Advantages**

* Simple to understand.
* Predictable traffic paths.
* No dynamic routing protocol required.
* Useful for small and stable environments.
* Easier to restrict route advertisements.

**Limitations**

* Manual maintenance.
* Limited automatic failover.
* Difficult to manage at large scale.
* Network changes require route updates.
* Incorrect configurations can cause outages.

Static routing is appropriate for small cloud environments, fixed network connections, and simple routing requirements.

# 🗁 Dynamic Routing

Dynamic routing automatically learns and updates network routes through routing protocols.

Instead of manually configuring every destination, routers exchange routing information.

Common dynamic routing protocols include:

* BGP (Border Gateway Protocol).
* OSPF (Open Shortest Path First).
* IS-IS (Intermediate System to Intermediate System).
* RIP (Routing Information Protocol).

BGP is particularly important in cloud and hybrid networking.

Example:

```mermaid
flowchart LR
    A["Cloud Router A"] <-->|"BGP"| B["Cloud Router B"]
    B <-->|"BGP"| C["Customer Router"]
    A --> N1["Cloud Network A"]
    B --> N2["Cloud Network B"]
    C --> N3["On-Premises Network"]
```

Dynamic routing can automatically react to network topology changes by withdrawing unavailable routes and advertising alternative paths.

**Advantages**

* Automatic route learning.
* Better scalability.
* Supports redundant connections.
* Reduces manual route maintenance.
* Enables dynamic hybrid connectivity.

**Limitations**

* More complex configuration.
* Requires routing protocol knowledge.
* Incorrect advertisements can affect many networks.
* Route convergence takes time.
* Routing policy must be carefully controlled.

# 🗁 Static vs Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
|---|---|---|
| Configuration | Manual | Protocol-driven |
| Route discovery | Not automatic | Automatic |
| Scalability | Limited | Higher |
| Failover | Requires manual or external automation | Can react automatically |
| Complexity | Lower | Higher |
| Protocol requirement | None | Routing protocol |
| Maintenance | Manual updates | Protocol-managed updates |
| Common use | Small fixed networks | Hybrid and enterprise networks |

A production architecture may use both approaches.

For example, static routes can direct traffic toward a fixed appliance, while BGP distributes routes between cloud and on-premises networks.

# 🗁 Default Routing

Default routing sends packets to a designated next hop when no more specific route matches the destination.

IPv4 default route:

```text
0.0.0.0/0
```

IPv6 default route:

```text
::/0
```

Example:

```text
Destination       Next Hop
10.0.0.0/16       Local
192.168.0.0/16    VPN Gateway
0.0.0.0/0         Internet Gateway
```

A packet destined for `8.8.8.8` matches the default route because no more specific route is present in this example.

A packet destined for `192.168.10.10` uses the more specific `192.168.0.0/16` route.

Default routes are commonly used for:

* Internet connectivity.
* NAT-based egress.
* Centralized firewall inspection.
* Transit network forwarding.
* Branch office connectivity.

A default route should be configured according to the intended security and connectivity model. Directing all traffic to an internet gateway is not appropriate for every subnet.

# 🗁 Longest-Prefix Routing Strategy

Longest-prefix matching selects the most specific matching destination prefix.

Consider the following routes:

| Destination | Next Hop |
|---|---|
| `0.0.0.0/0` | Internet Gateway |
| `10.0.0.0/8` | VPN Gateway |
| `10.20.0.0/16` | Transit Gateway |
| `10.20.30.0/24` | Firewall |

For destination `10.20.30.50`, the selected route is:

```text
10.20.30.0/24 → Firewall
```

For destination `10.20.40.50`, the selected route is:

```text
10.20.0.0/16 → Transit Gateway
```

For destination `172.16.1.10`, the selected route is:

```text
0.0.0.0/0 → Internet Gateway
```

This strategy allows administrators to define broad routing behavior and override it for more specific destinations.

# 🗁 Policy-Based Routing

Policy-based routing (PBR) selects traffic paths using conditions beyond the destination prefix alone.

Depending on the platform, policies may consider:

* Source IP address.
* Destination IP address.
* Protocol.
* Source port.
* Destination port.
* Network interface.
* Application classification.
* Traffic markings.

Example:

```text
Traffic from 10.0.1.0/24:
  Use Gateway A

Traffic from 10.0.2.0/24:
  Use Gateway B

Traffic to 192.168.50.0/24:
  Use VPN Gateway
```

```mermaid
flowchart TD
    Traffic["Incoming Traffic"] --> Policy["Evaluate Routing Policy"]
    Policy -->|Source 10.0.1.0/24| A["Gateway A"]
    Policy -->|Source 10.0.2.0/24| B["Gateway B"]
    Policy -->|Destination 192.168.50.0/24| VPN["VPN Gateway"]
```

Policy-based routing is useful when different workloads require different network paths.

However, it can increase operational complexity and introduce asymmetric routing if forward and return paths are not designed consistently.

# 🗁 Hub-and-Spoke Routing

Hub-and-spoke routing connects multiple networks through a central hub.

The hub provides shared connectivity services such as:

* Transit routing.
* Firewall inspection.
* VPN connectivity.
* DNS forwarding.
* Shared services.
* Network monitoring.

Example:

```mermaid
flowchart TD
    Hub["Network Hub"]
    Hub --> Prod["Production VPC"]
    Hub --> Dev["Development VPC"]
    Hub --> Test["Testing VPC"]
    Hub --> Shared["Shared Services VPC"]
    Hub --> OnPrem["On-Premises Network"]
    Hub --> Firewall["Central Firewall"]
```

**Advantages**

* Centralized routing management.
* Easier network inspection.
* Reduced point-to-point connections.
* Shared connectivity services.
* Better separation of environments.

**Limitations**

* Hub becomes a critical dependency.
* Requires capacity planning.
* Misconfiguration can affect many connected networks.
* Inter-spoke communication needs explicit routing and security policies.

Cloud services commonly used for hub-based designs include:

* AWS Transit Gateway.
* Azure Virtual WAN.
* Google Cloud Network Connectivity Center.

# 🗁 Full-Mesh Routing

In a full-mesh architecture, every participating network has a direct connection to every other network.

For \(n\) networks, the number of required point-to-point connections is:

\[
\frac{n(n-1)}{2}
\]

For example, five networks require:

\[
\frac{5(5-1)}{2}=10
\]

connections.

```mermaid
flowchart TD
    A["Network A"] --- B["Network B"]
    A --- C["Network C"]
    A --- D["Network D"]
    A --- E["Network E"]
    B --- C
    B --- D
    B --- E
    C --- D
    C --- E
    D --- E
```

**Advantages**

* Direct network paths.
* No central transit hub required.
* Potentially lower latency between connected networks.
* Independent network connectivity.

**Limitations**

* Connection count grows rapidly.
* Route management becomes complex.
* Security policies must be maintained across connections.
* Adding networks requires additional connectivity.

Full mesh can work for a small number of networks but is often difficult to maintain at large scale.

# 🗁 Partial-Mesh Routing

Partial mesh connects selected networks directly while other traffic uses shared transit infrastructure.

This balances direct connectivity with centralized management.

Example:

```mermaid
flowchart TD
    Hub["Transit Hub"]
    Prod["Production"]
    Dev["Development"]
    Shared["Shared Services"]
    Analytics["Analytics"]

    Hub --- Prod
    Hub --- Dev
    Hub --- Shared
    Hub --- Analytics
    Prod --- Shared
```

In this design, production can communicate directly with shared services while other network communication passes through the hub.

Partial mesh is useful when certain workloads require direct connectivity or optimized paths.

# 🗁 Border Gateway Protocol

BGP is a path-vector routing protocol used to exchange routing information between autonomous systems and supported network environments.

It is widely used for:

* Cloud VPN connectivity.
* Dedicated cloud connections.
* Hybrid networking.
* Multi-region connectivity.
* Internet routing.
* Enterprise WAN architectures.

BGP peers establish sessions and exchange network prefixes.

Example:

```mermaid
flowchart LR
    OnPrem["On-Premises Router"] <-->|"BGP Session"| CloudRouter["Cloud Router"]
    CloudRouter --> CloudNetwork["Cloud Network"]
    OnPrem --> Corporate["Corporate Network"]
```

Important BGP concepts include:

**Autonomous System Number (ASN)**

An ASN identifies an autonomous system participating in BGP routing.

**Peer**

A peer is another router with which a BGP session is established.

**Prefix advertisement**

A router advertises the network prefixes it can reach.

**AS path**

The AS path records autonomous systems traversed by a route and is used in route selection and policy.

**Local preference**

A BGP attribute used within an autonomous system to influence preferred outbound paths.

**MED**

Multi-Exit Discriminator can help indicate a preferred entry point into an autonomous system when supported and considered by the receiving network.

**Route filtering**

Controls which prefixes are advertised or accepted.

BGP configuration must use non-overlapping network ranges and carefully controlled advertisements.

# 🗁 Routing Failover Strategies

Routing failover provides an alternative path when the primary path becomes unavailable.

Common approaches include:

* Static backup routes.
* Dynamic routing protocols.
* BGP route withdrawal.
* Gateway health checks.
* Redundant VPN tunnels.
* Multiple transit connections.
* Provider-supported failover mechanisms.

Example:

```mermaid
flowchart TD
    Source["Cloud Network"] --> Primary["Primary Gateway"]
    Source --> Backup["Backup Gateway"]
    Primary --> Destination["Remote Network"]
    Backup --> Destination
    Primary -. "Failure" .-> Backup
```

A failover design should define:

* Failure detection method.
* Health-check intervals.
* Route withdrawal behavior.
* Backup path capacity.
* Routing convergence expectations.
* Recovery behavior.
* Monitoring and alerting.

Redundant connections alone do not guarantee reliable failover. Routing policies and the remote network must also support the alternate path.

# 🗁 Equal-Cost Multi-Path Routing

Equal-Cost Multi-Path (ECMP) routing allows traffic to use multiple paths with equal routing preference and cost.

It can improve bandwidth utilization and provide path redundancy.

Example:

```mermaid
flowchart TD
    Source["Source Network"]
    Source --> A["Path A"]
    Source --> B["Path B"]
    A --> Destination["Destination Network"]
    B --> Destination
```

Depending on the implementation, traffic may be distributed using flow hashing based on packet or connection attributes.

Benefits include:

* Better utilization of parallel links.
* Increased aggregate network capacity.
* Additional path resilience.
* Reduced dependence on a single connection.

ECMP behavior varies by platform. It does not necessarily distribute every packet equally across links, and flow-based hashing can cause uneven utilization.

# 🗁 Multi-Region Routing

Multi-region routing connects cloud networks deployed in different geographic regions.

A common design uses regional networks connected through a transit architecture.

```mermaid
flowchart TD
    Global["Global Routing Layer"]
    Global --> R1["Region A"]
    Global --> R2["Region B"]
    Global --> R3["Region C"]
    R1 --> App1["Regional Application"]
    R2 --> App2["Regional Application"]
    R3 --> App3["Regional Application"]
```

Important design considerations:

* Regional network CIDRs.
* Inter-region connectivity.
* Latency.
* Data residency.
* Regional service availability.
* Failover routing.
* Traffic inspection.
* DNS-based traffic steering.
* Network egress costs.

A multi-region design should avoid overlapping IP ranges and should define how traffic moves during regional failures.

# 🗁 Active-Active Routing

Active-active routing distributes traffic across multiple available paths or regions simultaneously.

Example:

```mermaid
flowchart TD
    Clients["Clients"] --> Global["Global Traffic Distribution"]
    Global --> A["Region A"]
    Global --> B["Region B"]
    A --> AppA["Application A"]
    B --> AppB["Application B"]
```

Advantages:

* Improved resource utilization.
* Regional load distribution.
* Reduced dependence on a single region.
* Potentially better user latency.

Challenges:

* Data consistency.
* Session management.
* Cross-region communication.
* Traffic steering.
* Failure detection.
* Stateful service replication.

Active-active routing requires application and data layers to support concurrent operation across regions.

# 🗁 Active-Passive Routing

Active-passive routing uses one primary network path or region while keeping another available for failover.

```mermaid
flowchart TD
    Clients["Clients"] --> Primary["Primary Region"]
    Primary --> AppA["Active Application"]
    Clients -. "Failover" .-> Secondary["Secondary Region"]
    Secondary --> AppB["Standby Application"]
```

Advantages:

* Simpler traffic management.
* Clear primary operating environment.
* Lower simultaneous resource consumption.
* Useful for disaster recovery.

Challenges:

* Failover delay.
* Standby readiness.
* Data replication lag.
* Recovery validation.
* Potentially unused reserved capacity.

The recovery design should specify recovery time objective (RTO) and recovery point objective (RPO).

# 🗁 Cloud Routing Strategy Comparison

| Strategy | Primary purpose | Typical environment |
|---|---|---|
| Static routing | Explicit route control | Small networks |
| Dynamic routing | Automatic route exchange | Enterprise and hybrid networks |
| Default routing | Handle unmatched destinations | Internet and egress paths |
| Policy-based routing | Select paths by traffic attributes | Advanced network control |
| Hub-and-spoke | Centralized connectivity | Large cloud environments |
| Full mesh | Direct connectivity | Small interconnected environments |
| Partial mesh | Selective direct connectivity | Mixed enterprise architectures |
| BGP routing | Exchange routes dynamically | Hybrid and multi-cloud networks |
| ECMP | Use multiple equal-cost paths | Redundant high-capacity networks |
| Active-active | Concurrent regional operation | Highly available applications |
| Active-passive | Standby connectivity | Disaster recovery |

# 🗁 AWS Routing Strategies

AWS supports several routing approaches through its VPC networking services.

Important components include:

* VPC route tables.
* Internet Gateways.
* NAT Gateways.
* Transit Gateway.
* Virtual Private Gateway.
* AWS Site-to-Site VPN.
* Direct Connect.
* Gateway Load Balancer.
* VPC peering.

Example: inspect Transit Gateway route tables.

```bash
aws ec2 describe-transit-gateway-route-tables
```

Inspect routes:

```bash
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-xxxxxxxx \
  --filters Name=state,Values=active
```

Inspect VPC routes:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

AWS Transit Gateway supports centralized routing between attached VPCs and other supported network connections. Its route tables and attachment associations determine which networks can exchange traffic.

# 🗁 Azure Routing Strategies

Azure supports routing through:

* System routes.
* User-defined routes.
* Virtual network peering.
* VPN Gateway.
* ExpressRoute.
* Azure Virtual WAN.
* Azure Route Server.
* Network virtual appliances.

Create a route table:

```bash
az network route-table create \
  --resource-group rg-network \
  --name transit-route-table \
  --location eastus
```

Create a route through a virtual appliance:

```bash
az network route-table route create \
  --resource-group rg-network \
  --route-table-name transit-route-table \
  --name route-to-hub \
  --address-prefix 10.20.0.0/16 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.10.1.4
```

Inspect effective routes:

```bash
az network nic show-effective-route-table \
  --resource-group rg-network \
  --name application-nic
```

Azure Virtual WAN can provide managed hub-based connectivity across virtual networks, branches, and supported remote networks.

# 🗁 Google Cloud Routing Strategies

Google Cloud supports routing through:

* VPC routes.
* Static routes.
* Dynamic routes.
* Cloud Router.
* Cloud VPN.
* Cloud Interconnect.
* Network Connectivity Center.
* Policy-based routing configurations where supported.

List network routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Inspect Cloud Router:

```bash
gcloud compute routers list \
  --regions=us-central1
```

Inspect BGP peers:

```bash
gcloud compute routers get-status production-router \
  --region=us-central1
```

Cloud Router exchanges dynamic routes using BGP. It is a control-plane service and does not forward application packets itself.

Network Connectivity Center supports hub-based connectivity architectures for supported network resources.

# 🗁 Routing Strategy Selection

Choose a routing strategy according to network scale, connectivity requirements, and operational capabilities.

**Small cloud environment**

Use simple route tables and static routes where appropriate.

**Enterprise cloud environment**

Consider centralized transit routing, network segmentation, and dynamic route exchange.

**Hybrid cloud environment**

Use VPN or dedicated connectivity with BGP where supported and justified.

**Multi-region environment**

Use regional routing boundaries, controlled inter-region connectivity, and documented failover policies.

**Highly available environment**

Design redundant paths, health checks, and tested failover behavior.

**Security-sensitive environment**

Use explicit routing policies, centralized inspection where appropriate, and tightly controlled route advertisements.

# 🗁 Common Routing Strategy Mistakes

| Mistake | Impact | Better approach |
|---|---|---|
| Overlapping CIDR ranges | Ambiguous or impossible routing | Plan address ranges before deployment |
| Unrestricted route propagation | Unexpected connectivity | Apply prefix filters |
| Unnecessary full mesh | Operational complexity | Consider hub-and-spoke |
| Missing backup path | Connectivity outage | Design and test redundancy |
| Incorrect default route | Unintended traffic path | Review subnet-specific routes |
| Asymmetric routing | Stateful inspection failures | Validate both directions |
| Uncontrolled BGP advertisements | Route leaks | Apply routing policies |
| No failover testing | Undetected recovery failures | Perform controlled failover exercises |
| Excessive centralization | Hub bottlenecks | Plan capacity and regional resilience |

# 🗁 Routing Strategy Best Practices

* Design IP addressing before creating network connections.
* Avoid overlapping CIDR ranges.
* Choose routing architecture according to network scale.
* Use dynamic routing where frequent route changes justify it.
* Use static routing for stable, simple destinations.
* Prefer centralized transit where it simplifies network governance.
* Use route filtering with BGP.
* Design redundant connections for critical environments.
* Validate forward and return traffic paths.
* Monitor route changes and routing sessions.
* Test failover and recovery procedures.
* Separate production and non-production routing domains.
* Use infrastructure as code.
* Document routing ownership and dependencies.
* Review routing costs and inter-region traffic paths.

# 🗁 Practical Lab: Design a Hybrid Routing Strategy

**Scenario**

An organization operates:

* One production VPC.
* One development VPC.
* One shared services VPC.
* One on-premises data center.
* Two VPN connections.
* A central network inspection layer.

Design a hub-and-spoke routing architecture.

**Step 1: Define network ranges**

```text
Transit Hub:       10.100.0.0/16
Production VPC:    10.110.0.0/16
Development VPC:   10.120.0.0/16
Shared Services:   10.130.0.0/16
On-Premises:       192.168.0.0/16
```

**Step 2: Define routing requirements**

* Production can access shared services.
* Development can access approved shared services.
* On-premises systems can reach selected cloud workloads.
* Internet-bound traffic uses controlled egress.
* Inter-environment access is restricted.
* Two VPN connections provide redundant connectivity.

**Step 3: Design the topology**

```mermaid
flowchart TD
    OnPrem["On-Premises Data Center"]
    VPN1["VPN Connection A"]
    VPN2["VPN Connection B"]
    Hub["Transit Hub"]
    FW["Central Firewall"]
    Prod["Production VPC"]
    Dev["Development VPC"]
    Shared["Shared Services VPC"]

    OnPrem --> VPN1
    OnPrem --> VPN2
    VPN1 --> Hub
    VPN2 --> Hub
    Hub --> FW
    FW --> Prod
    FW --> Dev
    FW --> Shared
```

**Step 4: Select routing mechanisms**

* Use static routes for fixed destinations where appropriate.
* Use BGP for dynamic exchange between the data center and cloud gateways.
* Use route tables to control connectivity between network attachments.
* Use firewall policies to enforce traffic segmentation.

**Step 5: Define failure behavior**

If VPN Connection A fails, traffic should use VPN Connection B.

The design should account for route withdrawal, convergence, and the capacity of the remaining connection.

**Step 6: Test the architecture**

* Verify BGP peer status.
* Confirm advertised prefixes.
* Test production-to-shared-services connectivity.
* Verify development isolation.
* Test both VPN paths.
* Simulate primary connection failure.
* Inspect return routes.
* Review firewall logs.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a routing strategy?
2. How does static routing differ from dynamic routing?
3. What is the purpose of a default route?
4. How does longest-prefix matching work?
5. What is policy-based routing?
6. What is the difference between hub-and-spoke and full-mesh routing?
7. What is BGP?
8. Why is route filtering important?
9. What is ECMP?
10. How does active-active routing differ from active-passive routing?
11. What causes asymmetric routing?
12. Why is failover testing important?

**Practical Exercises**

1. Design a static routing architecture.
2. Configure a default route for internet egress.
3. Draw a hub-and-spoke network.
4. Calculate the connection count for a full-mesh network with eight networks.
5. Design a BGP-based hybrid network.
6. Compare AWS Transit Gateway, Azure Virtual WAN, and Google Cloud Network Connectivity Center.
7. Design redundant VPN connectivity.
8. Create an active-active multi-region routing diagram.
9. Define route filtering rules for a hybrid network.
10. Document a routing failover test plan.

# 🗁 Summary

Routing strategies determine how network connectivity is organized, controlled, and maintained across cloud and hybrid environments.

Static routing provides predictable manual control, while dynamic routing supports automatic route exchange. Hub-and-spoke architectures simplify centralized connectivity, full mesh provides direct network paths, and BGP supports scalable hybrid routing.

High-availability designs require redundant paths, reliable route selection, controlled advertisements, and tested failover procedures.

A well-designed routing strategy balances connectivity, security, performance, resilience, and operational simplicity.

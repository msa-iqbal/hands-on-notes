# Cloud Routing Troubleshooting

Cloud routing troubleshooting is the process of identifying and resolving problems that prevent network packets from reaching their intended destinations through the expected network paths.

Routing is fundamental to cloud connectivity. Virtual machines, containers, databases, load balancers, private endpoints, VPN gateways, and on-premises networks depend on correctly configured routes.

A routing failure can cause complete connectivity loss, asymmetric traffic, intermittent application failures, or unexpected traffic paths.

This document covers routing fundamentals, route tables, next hops, static and dynamic routing, route propagation, BGP, peering, VPN routing, hybrid connectivity, and provider-specific troubleshooting.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand cloud routing fundamentals.
* Diagnose missing and incorrect routes.
* Troubleshoot route table associations.
* Understand longest-prefix matching.
* Investigate static and dynamic routes.
* Troubleshoot VPC and VNet peering.
* Diagnose VPN and hybrid routing problems.
* Investigate BGP sessions and route advertisements.
* Identify asymmetric routing.
* Use AWS, Azure, and Google Cloud routing tools.
* Design a systematic routing troubleshooting workflow.

# 🗁 Routing Fundamentals

### 🖆 What Is Routing?

Routing is the process of selecting a network path for forwarding packets from a source network to a destination network.

A router examines the destination IP address and uses its routing table to select the appropriate next hop.

Example:

```text
Source:
10.10.1.15

Destination:
10.20.1.25

Selected Route:
10.20.0.0/16 → VPN Gateway
```

The router forwards the packet toward the VPN gateway because the destination belongs to the `10.20.0.0/16` network.

### 🖆 Routing Components

| Component | Description |
|---|---|
| Routing table | Contains destination networks and forwarding information |
| Destination prefix | Network range matched against the destination IP |
| Next hop | Gateway or interface used to forward packets |
| Route priority | Determines preference between eligible routes |
| Static route | Manually configured route |
| Dynamic route | Learned through a routing protocol |
| Default route | Route used when no more-specific route matches |
| Route propagation | Distribution of learned routes |
| Longest-prefix match | Selection of the most-specific matching route |

### 🖆 Basic Routing Architecture

```mermaid
flowchart LR
    A[Source VM]
    RT[Route Table]
    GW[Next Hop Gateway]
    DEST[Destination Network]

    A --> RT
    RT --> GW
    GW --> DEST
```

### 🖆 Routing Table Example

| Destination | Next Hop | Purpose |
|---|---|---|
| 10.10.0.0/16 | Local | Internal network |
| 10.20.0.0/16 | VPN Gateway | On-premises network |
| 172.16.0.0/16 | Peering Connection | Connected VPC |
| 0.0.0.0/0 | NAT Gateway | Outbound internet access |

A route table determines the forwarding path, but security groups, firewalls, network ACLs, and destination availability still affect whether communication succeeds.

# 🗁 Route Selection and Longest-Prefix Matching

### 🖆 Longest-Prefix Matching

Routers generally select the most-specific matching route.

For example:

| Destination Prefix | Next Hop |
|---|---|
| 10.0.0.0/8 | Gateway A |
| 10.10.0.0/16 | Gateway B |
| 10.10.1.0/24 | Gateway C |

For destination `10.10.1.25`, the selected route is:

```text
10.10.1.0/24 → Gateway C
```

The `/24` prefix is more specific than `/16` and `/8`.

### 🖆 Default Route

A default route is used when no more-specific route matches the destination.

IPv4:

```text
0.0.0.0/0
```

IPv6:

```text
::/0
```

Example:

```text
0.0.0.0/0 → Internet Gateway
```

### 🖆 Common Route Selection Problems

* Incorrect destination prefix.
* Unexpected more-specific route.
* Incorrect route priority.
* Overlapping network ranges.
* Missing default route.
* Route pointing to an unavailable gateway.
* Incorrect routing policy.
* Unexpected dynamic route advertisement.

# 🗁 Static Routing Troubleshooting

### 🖆 Static Routes

Static routes are manually configured by administrators or infrastructure automation.

They are commonly used for:

* Small network environments.
* Specific network destinations.
* VPN routing.
* Network appliances.
* Controlled traffic paths.
* Networks without dynamic routing requirements.

### 🖆 Common Static Route Problems

* Incorrect destination CIDR.
* Incorrect next-hop address.
* Wrong gateway identifier.
* Route created in the wrong routing table.
* Route not associated with the intended subnet.
* Route target unavailable.
* Conflicting route.
* Incorrect route priority.

### 🖆 Linux Route Inspection

Display routing table:

```bash
ip route
```

Inspect a destination:

```bash
ip route get 10.20.1.25
```

Display IPv6 routes:

```bash
ip -6 route
```

Inspect routing rules:

```bash
ip rule show
```

### 🖆 Add a Temporary Linux Route

Add a route:

```bash
sudo ip route add 10.20.0.0/16 via 10.10.1.1
```

Inspect the route:

```bash
ip route get 10.20.1.25
```

Remove the route:

```bash
sudo ip route del 10.20.0.0/16
```

These commands generally modify runtime routing configuration. Persistent route configuration depends on the Linux distribution and network manager.

### 🖆 Windows Route Inspection

Display the routing table:

```powershell
route print
```

Inspect IPv4 routes:

```powershell
Get-NetRoute -AddressFamily IPv4
```

Inspect the selected route:

```powershell
Find-NetRoute -RemoteIPAddress 10.20.1.25
```

Add a route:

```powershell
route add 10.20.0.0 mask 255.255.0.0 10.10.1.1
```

Delete a route:

```powershell
route delete 10.20.0.0
```

# 🗁 Route Table Association Problems

### 🖆 Route Table Associations

Cloud subnets are associated with route tables that determine their network paths.

A route can exist in the cloud environment but still be ineffective if the intended subnet uses a different route table.

Common problems:

* Subnet associated with the wrong route table.
* Route table association missing.
* Main route table contains unexpected routes.
* Route added to a route table that is not used.
* Infrastructure automation changed an association.
* Route table configuration differs between availability zones.

### 🖆 Route Table Investigation Checklist

Verify:

1. Source resource subnet.
2. Subnet CIDR.
3. Associated route table.
4. Destination prefix.
5. Route target.
6. Route state.
7. Main route table association.
8. More-specific route entries.
9. Return route.
10. Security policies along the path.

### 🖆 AWS Route Table Inspection

List route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect a route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

List subnets:

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect subnet associations in the route table output.

# 🗁 Internet Gateway and NAT Routing

### 🖆 Internet Gateway Routing

An internet gateway provides a connection between a supported cloud virtual network and the public internet.

A typical public subnet route:

```text
0.0.0.0/0 → Internet Gateway
```

Public connectivity also requires an appropriate public IP configuration and permitted security policies.

### 🖆 Internet Gateway Problems

* Gateway not attached to the VPC.
* Missing default route.
* Incorrect route table association.
* Missing public IP.
* Firewall blocks traffic.
* Incorrect return path.
* Public service listener unavailable.

### 🖆 NAT Gateway Routing

A NAT gateway allows private resources to initiate outbound internet connections without requiring direct public addressing.

Typical routing:

```text
Private subnet:
0.0.0.0/0 → NAT Gateway

Public subnet:
0.0.0.0/0 → Internet Gateway
```

### 🖆 NAT Routing Problems

* NAT gateway unavailable.
* Private subnet points to the wrong NAT gateway.
* NAT gateway is deployed in an incorrect subnet.
* Public subnet lacks an internet gateway route.
* Network ACL blocks return traffic.
* NAT connection or port capacity constraints.
* Incorrect route table association.

### 🖆 NAT Traffic Flow

```mermaid
flowchart TD
    VM[Private VM]
    PRIVATE[Private Route Table]
    NAT[NAT Gateway]
    PUBLIC[Public Route Table]
    IGW[Internet Gateway]
    INTERNET[Internet Service]

    VM --> PRIVATE
    PRIVATE --> NAT
    NAT --> PUBLIC
    PUBLIC --> IGW
    IGW --> INTERNET
```

# 🗁 VPC and VNet Peering Routing

### 🖆 Network Peering

Peering connects two virtual networks so that resources can communicate using private IP addresses.

Examples:

* AWS VPC peering.
* Azure VNet peering.
* Google Cloud VPC Network Peering.

Peering does not automatically guarantee connectivity. Routes and security policies must also permit the traffic.

### 🖆 Common Peering Problems

* Peering connection not active.
* Missing route in the source network.
* Missing return route in the destination network.
* Overlapping CIDR ranges.
* Incorrect peering permissions.
* Firewall restrictions.
* Unsupported transitive routing assumptions.
* DNS resolution problems.

### 🖆 Peering Traffic Flow

```mermaid
flowchart LR
    A[Application VM]
    AR[Source Route Table]
    P[Peering Connection]
    BR[Destination Route Table]
    B[Database VM]

    A --> AR
    AR --> P
    P --> BR
    BR --> B
```

### 🖆 AWS VPC Peering Troubleshooting

List peering connections:

```bash
aws ec2 describe-vpc-peering-connections
```

Inspect a connection:

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-0123456789abcdef0
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-12345678
```

Verify:

* Peering status is active.
* Both VPC CIDR ranges are non-overlapping.
* Source route targets the peering connection.
* Destination has a return route.
* Security groups permit traffic.
* Network ACLs permit both directions.

### 🖆 Azure VNet Peering Troubleshooting

List peerings:

```bash
az network vnet peering list \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  --output table
```

Inspect a peering:

```bash
az network vnet peering show \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  --name my-peering
```

Verify:

* Peering state.
* Virtual network access.
* Forwarded traffic settings.
* Gateway transit settings.
* Remote gateway configuration.
* Effective routes on the VM NIC.

### 🖆 Google Cloud VPC Peering Troubleshooting

List peerings:

```bash
gcloud compute networks peerings list \
  --network=my-vpc
```

Inspect network configuration:

```bash
gcloud compute networks describe my-vpc
```

Verify:

* Peering state.
* Imported and exported custom routes.
* Non-overlapping IP ranges.
* Firewall rules.
* Network association.

# 🗁 VPN Routing Troubleshooting

### 🖆 VPN Routing Fundamentals

VPN routing determines how packets travel between cloud networks and remote private networks through encrypted tunnels.

A healthy VPN tunnel does not guarantee that the required network routes are installed.

### 🖆 Common VPN Routing Problems

* Missing remote network route.
* Missing local network route.
* Incorrect local and remote CIDRs.
* Route propagation disabled.
* BGP session down.
* Incorrect static route.
* Tunnel established but traffic fails.
* Overlapping network ranges.
* Incorrect route priority.
* Asymmetric return path.

### 🖆 VPN Routing Architecture

```mermaid
flowchart LR
    OFFICE[Office Network]
    ROUTER[Office Router]
    VPN[Encrypted VPN Tunnel]
    CLOUDGW[Cloud VPN Gateway]
    ROUTE[Cloud Route Table]
    VM[Cloud VM]

    OFFICE --> ROUTER
    ROUTER <--> VPN
    VPN <--> CLOUDGW
    CLOUDGW <--> ROUTE
    ROUTE --> VM
```

### 🖆 AWS VPN Route Investigation

Inspect VPN connections:

```bash
aws ec2 describe-vpn-connections
```

Inspect VPN gateway configuration:

```bash
aws ec2 describe-vpn-gateways
```

Inspect route propagation:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-12345678
```

For a virtual private gateway or transit gateway architecture, verify the appropriate route propagation and attachment associations.

### 🖆 Azure VPN Route Investigation

Inspect VPN gateways:

```bash
az network vnet-gateway list \
  --resource-group my-resource-group
```

Inspect local network gateways:

```bash
az network local-gateway list \
  --resource-group my-resource-group
```

Inspect gateway configuration:

```bash
az network vnet-gateway show \
  --resource-group my-resource-group \
  --name my-vpn-gateway
```

Verify:

* Gateway connection state.
* Local network prefixes.
* Remote network prefixes.
* BGP settings.
* Effective routes.
* Route propagation.

### 🖆 Google Cloud VPN Route Investigation

List VPN tunnels:

```bash
gcloud compute vpn-tunnels list
```

Inspect a tunnel:

```bash
gcloud compute vpn-tunnels describe TUNNEL_NAME \
  --region=asia-south1
```

Inspect routes:

```bash
gcloud compute routes list
```

Verify tunnel status, route advertisements, next-hop configuration, and return routes.

# 🗁 Dynamic Routing and BGP Troubleshooting

### 🖆 Dynamic Routing

Dynamic routing uses routing protocols to exchange network reachability information between routers.

BGP (Border Gateway Protocol) is widely used in cloud hybrid networking and large network environments.

Dynamic routing can reduce manual route configuration and support automatic adaptation to topology changes.

### 🖆 BGP Fundamentals

A BGP session exchanges network prefixes between neighboring routers.

Important BGP concepts:

| Concept | Description |
|---|---|
| ASN | Autonomous System Number |
| Neighbor | BGP peer |
| Prefix | Advertised destination network |
| Advertisement | Route information sent to a peer |
| AS Path | Sequence of autonomous systems traversed |
| Local Preference | Attribute used to influence route selection |
| MED | Attribute used to suggest preferred entry points |
| Next Hop | Address used to reach the destination |
| Hold Timer | Maximum interval without receiving expected messages |

### 🖆 BGP Session States

Common BGP states include:

* Idle.
* Connect.
* Active.
* OpenSent.
* OpenConfirm.
* Established.

The `Established` state indicates that the BGP session is operational.

### 🖆 BGP Troubleshooting Symptoms

| Symptom | Possible Cause |
|---|---|
| Idle | Configuration or administrative issue |
| Active | Peer unreachable or TCP connection failure |
| OpenSent | Authentication or parameter mismatch |
| OpenConfirm | Negotiation not completed |
| Established but no routes | Prefix filtering or advertisement problem |
| Routes received but not installed | Route selection or policy issue |

### 🖆 BGP Neighbor Investigation

For a device running FRRouting:

```bash
vtysh -c "show ip bgp summary"
```

Inspect BGP routes:

```bash
vtysh -c "show ip bgp"
```

Inspect advertised routes:

```bash
vtysh -c "show ip bgp neighbors"
```

Inspect the routing table:

```bash
vtysh -c "show ip route"
```

### 🖆 Common BGP Configuration Problems

* Incorrect peer IP address.
* Incorrect ASN.
* TCP port 179 blocked.
* Incorrect authentication.
* Incorrect BGP timers.
* Prefix-list filtering.
* Route-map filtering.
* Missing network advertisement.
* Incorrect next-hop reachability.
* MTU or tunnel instability.

### 🖆 BGP Route Exchange

```mermaid
sequenceDiagram
    participant A as Cloud Router
    participant B as On-Premises Router

    A->>B: Establish TCP 179
    B-->>A: TCP Connection Accepted
    A->>B: BGP OPEN
    B-->>A: BGP OPEN
    A->>B: KEEPALIVE
    B-->>A: KEEPALIVE
    A->>B: Advertise Cloud Prefixes
    B-->>A: Advertise On-Premises Prefixes
    A->>B: Exchange Route Updates
```

# 🗁 Route Propagation Troubleshooting

### 🖆 What Is Route Propagation?

Route propagation distributes routes from a connected network component into a routing table or routing domain.

Examples include:

* VPN route propagation.
* Transit gateway route propagation.
* BGP-learned routes.
* Hybrid network route exchange.
* Cloud router advertisements.

### 🖆 Common Propagation Problems

* Propagation disabled.
* Incorrect route table association.
* Missing gateway attachment.
* Route filtering.
* Incorrect BGP advertisement.
* Unsupported route type.
* Route limit reached.
* Conflicting route.
* Route learned but not selected.

### 🖆 Route Propagation Investigation

Check:

1. Route source.
2. Propagation configuration.
3. Gateway attachment.
4. Routing domain association.
5. Advertised prefixes.
6. Received prefixes.
7. Route filtering.
8. Route priority.
9. Installed route.
10. Return path.

### 🖆 AWS Transit Gateway Routing

List transit gateways:

```bash
aws ec2 describe-transit-gateways
```

List attachments:

```bash
aws ec2 describe-transit-gateway-attachments
```

List route tables:

```bash
aws ec2 describe-transit-gateway-route-tables
```

Inspect routes:

```bash
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0123456789abcdef0 \
  --filters Name=state,Values=active
```

Verify:

* Attachment association.
* Route propagation.
* Destination CIDR.
* Route state.
* Blackhole routes.
* Attachment state.

# 🗁 Asymmetric Routing Troubleshooting

### 🖆 What Is Asymmetric Routing?

Asymmetric routing occurs when outbound and return traffic follow different network paths.

Example:

```text
Outbound:
VM A → Firewall 1 → VM B

Return:
VM B → Firewall 2 → VM A
```

This can cause failures when network appliances maintain stateful connection information.

### 🖆 Common Causes

* Multiple internet gateways or NAT paths.
* Incorrect route priorities.
* Different subnet route tables.
* Multiple VPN tunnels.
* BGP route selection differences.
* Firewall inspection paths.
* Multi-region routing.
* Unequal return routes.

### 🖆 Asymmetric Routing Symptoms

* TCP connections establish but then fail.
* Firewall logs show unexpected traffic drops.
* Packet captures show one direction only.
* Connections work intermittently.
* Traffic succeeds from one source but not another.

### 🖆 Troubleshooting Procedure

1. Capture packets at the source.
2. Inspect the forward route.
3. Inspect the destination route.
4. Inspect the return route.
5. Compare firewall and NAT paths.
6. Review BGP route selection.
7. Inspect stateful firewall logs.
8. Correct route symmetry where required.

# 🗁 Route Blackholing and Route Conflicts

### 🖆 Route Blackholing

A blackhole route intentionally or unintentionally discards packets matching a destination prefix.

Common causes:

* Administrative route.
* Failed network attachment.
* Incorrect route target.
* Security architecture policy.
* Stale route configuration.

Investigate route state and next-hop availability.

### 🖆 Route Conflicts

Route conflicts can occur when multiple routes describe overlapping destinations.

Example:

| Destination | Target |
|---|---|
| 10.0.0.0/8 | VPN Gateway |
| 10.10.0.0/16 | Peering |
| 10.10.1.0/24 | Blackhole |

Traffic to `10.10.1.25` matches the `/24` route and is discarded.

### 🖆 Route Conflict Investigation

Inspect:

* Destination prefixes.
* Prefix lengths.
* Route priority.
* Route state.
* Route origin.
* Next-hop availability.
* Propagated routes.
* Administrative routes.

Do not assume the default route is selected when a more-specific route exists.

# 🗁 Azure User-Defined Routes Troubleshooting

### 🖆 User-Defined Routes

Azure user-defined routes (UDRs) allow administrators to control traffic forwarding using route tables.

They can direct traffic toward:

* Virtual network gateways.
* Virtual appliances.
* Internet destinations.
* Virtual network destinations.
* Supported service endpoints.

### 🖆 Common UDR Problems

* Route table not associated with subnet.
* Incorrect next-hop type.
* Incorrect next-hop address.
* Conflicting system and user-defined routes.
* Missing return route.
* Virtual appliance unavailable.
* BGP route propagation configuration.

### 🖆 Inspect Azure Route Tables

List route tables:

```bash
az network route-table list \
  --resource-group my-resource-group \
  --output table
```

Inspect routes:

```bash
az network route-table route list \
  --resource-group my-resource-group \
  --route-table-name my-route-table \
  --output table
```

Inspect route table configuration:

```bash
az network route-table show \
  --resource-group my-resource-group \
  --name my-route-table
```

### 🖆 Effective Routes

Effective routes show the routes available to a network interface after applicable route sources and priorities are evaluated.

Use Azure Network Watcher or supported VM NIC route inspection to investigate the effective routing configuration.

Compare:

* System routes.
* User-defined routes.
* BGP routes.
* Route source.
* Next-hop type.
* Next-hop address.
* Route state.

# 🗁 Google Cloud Route Troubleshooting

### 🖆 Google Cloud Routing

Google Cloud routing includes:

* Subnet routes.
* Static routes.
* Dynamic routes.
* Policy-based routes.
* Peering routes.
* VPN routes.
* Cloud Router advertisements.

### 🖆 Inspect Routes

List routes:

```bash
gcloud compute routes list
```

Inspect a route:

```bash
gcloud compute routes describe ROUTE_NAME
```

Inspect a VPC:

```bash
gcloud compute networks describe my-vpc
```

### 🖆 Inspect Cloud Router

List routers:

```bash
gcloud compute routers list \
  --regions=asia-south1
```

Inspect a router:

```bash
gcloud compute routers describe ROUTER_NAME \
  --region=asia-south1
```

Inspect BGP peers:

```bash
gcloud compute routers get-status ROUTER_NAME \
  --region=asia-south1
```

Verify:

* BGP peer state.
* Advertised routes.
* Learned routes.
* Route priority.
* Network association.
* VPN tunnel association.
* Dynamic routing mode.

# 🗁 Routing Monitoring and Diagnostics

### 🖆 Routing Monitoring

Monitor:

* VPN tunnel status.
* BGP session status.
* Route propagation.
* Gateway availability.
* Packet loss.
* Network latency.
* Traffic volume.
* Dropped packets.
* Transit gateway metrics.
* Network appliance health.

### 🖆 Network Flow Logs

Flow logs help determine whether traffic is observed and whether it is accepted or rejected by supported network logging mechanisms.

They can help identify:

* Source and destination IP.
* Source and destination ports.
* Protocol.
* Traffic direction.
* Allowed or denied status.
* Network interface.
* Traffic volume.

Flow logs do not necessarily reveal the complete forwarding path. Combine them with route table inspection and packet captures.

### 🖆 Traceroute and MTR

Linux:

```bash
traceroute 10.20.1.25
```

```bash
mtr -rw 10.20.1.25
```

Windows:

```powershell
tracert 10.20.1.25
```

For TCP-specific path testing:

```bash
traceroute -T -p 443 example.com
```

Traceroute results can be incomplete because intermediate devices may filter or deprioritize probe responses.

# 🗁 Systematic Routing Troubleshooting Workflow

### 🖆 End-to-End Investigation

```mermaid
flowchart TD
    START[Routing Incident]
    DEFINE[Identify Source and Destination]
    IP[Verify IP and Subnet]
    TABLE[Inspect Associated Route Table]
    MATCH[Find Matching Destination Prefix]
    NEXT[Verify Next Hop]
    GATEWAY[Check Gateway or Attachment]
    SECURITY[Inspect Network Security]
    RETURN[Validate Return Route]
    TEST[Test End-to-End Connectivity]
    ROOT[Identify Root Cause]
    FIX[Apply Corrective Action]
    VERIFY[Verify Traffic Flow]
    DOC[Document Findings]

    START --> DEFINE
    DEFINE --> IP
    IP --> TABLE
    TABLE --> MATCH
    MATCH --> NEXT
    NEXT --> GATEWAY
    GATEWAY --> SECURITY
    SECURITY --> RETURN
    RETURN --> TEST
    TEST --> ROOT
    ROOT --> FIX
    FIX --> VERIFY
    VERIFY --> DOC
```

### 🖆 Routing Troubleshooting Decision Table

| Symptom | Investigation |
|---|---|
| No route to destination | Inspect routing table |
| Unexpected gateway selected | Check longest-prefix matching |
| Public internet unavailable | Check default route and gateway |
| Private subnet cannot reach internet | Inspect NAT route |
| VPC peering traffic fails | Inspect routes on both sides |
| VPN tunnel is up but traffic fails | Inspect advertised and installed routes |
| BGP session is down | Check peer reachability and TCP 179 |
| BGP established but no traffic | Inspect route advertisements and filters |
| Traffic reaches destination but reply fails | Inspect return route |
| Intermittent connectivity | Investigate asymmetric paths and route changes |
| Unexpected traffic drops | Inspect blackhole and conflicting routes |
| Azure VM uses an unexpected path | Inspect effective routes and UDRs |

# 🗁 Practical Labs

### 🖆 Lab: Diagnose a Missing Route

Tasks:

* Deploy two virtual networks with non-overlapping CIDRs.
* Create a network connection between them.
* Deploy a VM in each network.
* Test private IP connectivity.
* Remove one required route.
* Observe the connectivity failure.
* Inspect route tables.
* Restore the missing route.
* Verify communication.

Deliverables:

* Network diagram.
* Route table configuration.
* Connectivity test results.
* Root cause.
* Corrective action.

### 🖆 Lab: Investigate Longest-Prefix Matching

Tasks:

* Configure multiple overlapping test routes in a lab router.
* Add a broad route.
* Add a more-specific route.
* Add an even more-specific route.
* Test destination selection.
* Inspect the active route.
* Remove the most-specific route.
* Compare route selection.

Deliverables:

* Route table.
* Destination test results.
* Prefix matching explanation.

### 🖆 Lab: Troubleshoot VPC or VNet Peering

Tasks:

* Deploy two isolated virtual networks.
* Configure peering.
* Add required routes.
* Test private IP communication.
* Remove a return route.
* Investigate asymmetric connectivity.
* Restore the route.
* Verify end-to-end communication.

Deliverables:

* Peering configuration.
* Route tables.
* Connectivity results.
* Root cause analysis.

### 🖆 Lab: Troubleshoot VPN and BGP

Tasks:

* Create a supported VPN lab environment.
* Configure cloud and remote network prefixes.
* Establish a VPN tunnel.
* Configure BGP if supported.
* Inspect BGP neighbor status.
* Inspect learned routes.
* Introduce an advertisement or filtering problem.
* Restore route exchange.
* Verify connectivity.

Deliverables:

* VPN architecture.
* BGP configuration.
* Learned route information.
* Diagnostic outputs.
* Corrective actions.

### 🖆 Lab: Investigate Asymmetric Routing

Tasks:

* Build a test environment with two possible network paths.
* Capture packets in both directions.
* Compare forward and return routes.
* Introduce a route inconsistency.
* Observe connection behavior.
* Identify the asymmetric path.
* Correct route selection.
* Verify successful communication.

Deliverables:

* Network topology.
* Route comparison.
* Packet capture.
* Root cause.
* Verification results.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is routing?
2. What is a routing table?
3. What is a next hop?
4. What is a default route?
5. What is longest-prefix matching?
6. How does a static route differ from a dynamic route?
7. What happens when a subnet uses the wrong route table?
8. Why must both forward and return routes be verified?
9. What is VPC or VNet peering?
10. Why can a healthy VPN tunnel still fail to carry application traffic?
11. What is route propagation?
12. What is BGP?
13. What does the BGP Established state indicate?
14. What is asymmetric routing?
15. What is a blackhole route?
16. How can overlapping CIDR ranges affect network connectivity?
17. What is the purpose of an Azure user-defined route?
18. How can you inspect Linux routing information?
19. What are effective routes?
20. Why should flow logs be combined with route table inspection?

### 🖆 Practical Assignment

Create a production cloud routing troubleshooting runbook.

Include:

* Network topology.
* IP address inventory.
* Subnet and CIDR mapping.
* Route table inventory.
* Static route configuration.
* Dynamic routing configuration.
* Internet gateway routing.
* NAT gateway routing.
* VPC and VNet peering.
* VPN routing.
* BGP configuration.
* Route propagation.
* Transit gateway routing.
* Azure user-defined routes.
* Google Cloud dynamic routes.
* Asymmetric routing investigation.
* Route monitoring and logging.
* Incident recovery procedures.

For each incident, document:

* Source and destination.
* Expected network path.
* Actual network path.
* Matching destination prefix.
* Selected next hop.
* Route table association.
* Gateway or attachment state.
* Forward and return routes.
* Root cause.
* Corrective action.
* Verification results.
* Preventive measures.

# 🗁 Summary

Cloud routing determines how packets move between networks, subnets, gateways, and external destinations.

Most routing failures involve missing routes, incorrect route table associations, invalid next hops, route propagation problems, overlapping CIDRs, peering misconfiguration, VPN routing, BGP failures, or asymmetric paths.

A reliable investigation starts with the source and destination, identifies the applicable route table, evaluates longest-prefix matching, verifies the next hop, checks security policies, and confirms the return path.

Use cloud route inspection tools, operating system routing commands, flow logs, traceroute, packet captures, and BGP diagnostics to identify the root cause and verify the complete network path.

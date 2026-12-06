# Private Subnets

A private subnet is a network segment designed for resources that should not be directly reachable from the public internet.

Private subnets are fundamental to secure cloud architectures. They allow application servers, databases, internal APIs, background workers, and other workloads to communicate through controlled network paths without exposing their private interfaces directly to internet traffic.

Private subnet design combines IP addressing, routing, network security policies, and controlled egress connectivity.

Although AWS, Azure, and Google Cloud use different networking models, the principle is consistent: restrict unnecessary public exposure and allow only explicitly required communication.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand private subnet architecture.
* Distinguish private addressing from public internet connectivity.
* Design private subnets for application and database workloads.
* Configure private subnet routing.
* Understand NAT-based outbound connectivity.
* Implement private service access.
* Apply subnet-level and workload-level security.
* Design multi-zone private network architectures.
* Troubleshoot private subnet connectivity.

# 🗁 What Is a Private Subnet?

A private subnet is a subnet configured so that its resources do not have direct public internet connectivity.

Typical characteristics include:

* Private IP addressing.
* No direct inbound internet route.
* Restricted inbound and outbound traffic.
* Controlled outbound connectivity when required.
* Access to internal services through private network paths.

Example:

```text id="u3pr9k"
VPC: 10.0.0.0/16

Public Subnet:
  10.0.1.0/24

Private Application Subnet:
  10.0.11.0/24

Private Database Subnet:
  10.0.21.0/24
```

A private subnet is not necessarily isolated from all external networks. It may communicate with other VPCs, on-premises networks, private service endpoints, or the internet through controlled egress services.

# 🗁 Private Subnet Architecture

A common architecture places public-facing components in public subnets and internal workloads in private subnets.

```mermaid id="q7m1tx"
flowchart TD
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> Public["Public Subnet"]
    Public --> LB["Public Load Balancer"]
    LB --> App["Private Application Subnet"]
    App --> DB["Private Database Subnet"]
    App --> NAT["NAT Gateway"]
    NAT --> IGW
```

In this design:

* The public load balancer receives approved internet traffic.
* Application servers communicate with the load balancer through private networking.
* Database resources accept connections from approved application workloads.
* Application servers use controlled outbound connectivity when needed.

The database does not require a public IP address or direct internet route.

# 🗁 Private IP Addressing

Private subnets use private IP address ranges.

Common IPv4 private address ranges are defined by RFC 1918:

| Range | CIDR | Address count |
|---|---|---:|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | 16,777,216 |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | 1,048,576 |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | 65,536 |

Example:

```text id="k7k5t2"
Application subnet: 10.20.11.0/24
Database subnet:    10.20.21.0/24
Management subnet:  10.20.31.0/24
```

Private addresses are not globally routable across the public internet. They can be reused in separate isolated networks, but overlapping ranges create problems when networks need to communicate.

# 🗁 Private Subnet vs Public Subnet

| Feature | Public subnet | Private subnet |
|---|---|---|
| Direct inbound internet access | Possible with appropriate configuration | Not normally available |
| Public IP assignment | Common for selected resources | Usually avoided |
| Default internet route | Internet gateway | Usually absent |
| Outbound internet access | Direct through public connectivity | Through NAT or another egress path |
| Typical workloads | Public load balancers | Applications and databases |
| Exposure | Internet-facing components | Internal components |

A subnet's public or private behavior depends on its routing and addressing configuration, not just its name.

# 🗁 Private Subnet Routing

Routing determines how private subnet resources reach other networks.

A private subnet may use routes such as:

| Destination | Target | Purpose |
|---|---|---|
| VPC CIDR | Local | Internal VPC communication |
| `0.0.0.0/0` | NAT Gateway | Controlled IPv4 internet egress |
| Remote VPC CIDR | Peering or transit gateway | Private network communication |
| On-premises CIDR | VPN or Direct Connect gateway | Hybrid connectivity |
| Supported service prefix | Private endpoint or provider-specific target | Private service access |

A private subnet should not have a direct default route to an internet gateway when the architecture requires no direct internet connectivity.

```mermaid id="m2x4ba"
flowchart TD
    App["Private Application Instance"] --> RT["Private Route Table"]
    RT --> Local["Local VPC Route"]
    RT --> NAT["NAT Gateway"]
    RT --> VPN["VPN Gateway"]
    RT --> Endpoint["Private Service Endpoint"]
    NAT --> IGW["Internet Gateway"]
    VPN --> Office["On-Premises Network"]
    Endpoint --> Service["Cloud Service"]
```

The exact route targets and supported configurations vary by cloud provider.

# 🗁 Outbound Internet Access

Private workloads sometimes need outbound internet connectivity for:

* Operating system updates.
* Package downloads.
* External APIs.
* Software repositories.
* Container image downloads.
* License validation.
* Third-party integrations.

A common architecture uses a NAT service.

A NAT service translates private source addresses into an address that can communicate with external destinations.

```mermaid id="m9p4xw"
flowchart LR
    PrivateVM["Private VM"] --> NAT["NAT Gateway"]
    NAT --> Internet["Internet"]
    Internet --> External["External Service"]
```

The private workload initiates the connection. NAT provides the return path for the established traffic, but does not normally provide unsolicited inbound access to the private resource.

NAT is not a replacement for security groups, firewall rules, or application authorization.

# 🗁 AWS Private Subnets

In AWS, a private subnet commonly has a route table containing:

```text id="n4fj0x"
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

The subnet does not have a direct default route to an Internet Gateway.

A typical design includes:

* Private application subnets across multiple Availability Zones.
* Private database subnets across multiple Availability Zones.
* NAT gateways for required outbound internet access.
* Security groups restricting workload communication.
* VPC endpoints for supported AWS services.

Inspect a subnet's route table:

```bash id="h3w7bn"
aws ec2 describe-route-tables \
  --filters "Name=association.subnet-id,Values=subnet-0123456789abcdef0"
```

Inspect subnet configuration:

```bash id="t1b8ys"
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0
```

AWS does not automatically classify a subnet as private through a dedicated private-subnet property. Routing and addressing determine its connectivity behavior.

# 🗁 Azure Private Subnets

Azure does not provide a general-purpose public/private subnet classification property.

A subnet is commonly considered private when workloads have no direct public IP exposure and their outbound connectivity is controlled.

Private subnet design may use:

* Network Security Groups.
* User-defined routes.
* Azure NAT Gateway.
* Azure Firewall.
* Private Endpoints.
* VPN Gateway.
* ExpressRoute.

Example subnet:

```bash id="k7q8jd"
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name private-app-subnet \
  --address-prefixes 10.10.11.0/24
```

Associate an NSG:

```bash id="j8n5cw"
az network vnet subnet update \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name private-app-subnet \
  --network-security-group app-nsg
```

For workloads requiring outbound internet access, Azure NAT Gateway or another approved egress design can provide controlled connectivity.

# 🗁 Google Cloud Private Subnets

Google Cloud VPC networks use regional subnets.

A VM without an external IP address can still access supported destinations through private connectivity or configured egress services.

Cloud NAT provides outbound connectivity for eligible resources without requiring each VM to have an external IP address.

Example subnet:

```bash id="u1c9ga"
gcloud compute networks subnets create private-app-subnet \
  --network=production-vpc \
  --region=us-central1 \
  --range=10.20.11.0/24
```

List subnet configuration:

```bash id="y8g4vw"
gcloud compute networks subnets list \
  --filter="name=private-app-subnet"
```

To provide internet egress for private VMs, configure Cloud NAT with the appropriate Cloud Router and NAT settings.

# 🗁 Private Subnet Security

Private addressing alone does not provide complete security.

A secure private subnet architecture should combine network controls and workload-level authorization.

Important controls include:

**Network filtering**

Restrict traffic to required protocols, ports, sources, and destinations.

**Least-privilege access**

Allow communication only between workloads that need it.

**No unnecessary public IPs**

Avoid public addresses on internal resources unless explicitly required.

**Private service connectivity**

Use supported private endpoints or service access mechanisms instead of public service paths when appropriate.

**Administrative access**

Use controlled management access, such as a bastion host, managed session service, or private VPN.

**Logging and monitoring**

Record network activity and investigate unexpected communication patterns.

Example policy:

| Source | Destination | Port | Policy |
|---|---|---:|---|
| Web subnet | Application subnet | TCP 8080 | Allow |
| Application subnet | Database subnet | TCP 5432 | Allow |
| Management subnet | Application subnet | Approved SSH/RDP | Allow |
| Internet | Database subnet | Any | Deny |
| Unapproved workload | Database subnet | Any | Deny |

These are logical policy examples. Implement them using the provider's supported network security mechanisms.

# 🗁 Private Subnets and Service Endpoints

Private workloads often need access to cloud services such as object storage, managed databases, secrets managers, and monitoring services.

Common private access mechanisms include:

* AWS Gateway VPC Endpoints.
* AWS Interface VPC Endpoints.
* Azure Private Endpoints.
* Azure Service Endpoints.
* Google Cloud Private Service Connect.
* Google Cloud private access options for supported services.

These mechanisms differ in DNS behavior, routing, security boundaries, and service coverage.

A private endpoint usually provides a private IP-based access path to a supported service. A service endpoint generally extends network identity or access policy without creating a private network interface for the service.

Choose the mechanism based on the required connectivity model rather than treating them as interchangeable.

# 🗁 Private Subnets and Hybrid Connectivity

Private subnets frequently communicate with on-premises networks.

Common connectivity options include:

* Site-to-Site VPN.
* AWS Direct Connect.
* Azure ExpressRoute.
* Google Cloud Cloud Interconnect.
* Transit gateways and network hubs.

Example:

```mermaid id="r8x1sz"
flowchart LR
    Office["On-Premises Network"] --> VPN["VPN or Dedicated Connection"]
    VPN --> Cloud["Cloud Network"]
    Cloud --> App["Private Application Subnet"]
    Cloud --> DB["Private Database Subnet"]
    App --> DB
```

Hybrid connectivity should include non-overlapping address ranges, appropriate route propagation, firewall policies, DNS resolution, and redundant paths where required.

# 🗁 Multi-Zone Private Subnet Architecture

Production workloads should be designed to tolerate infrastructure failures.

A common approach distributes application and database resources across multiple availability zones.

```mermaid id="p8x3nf"
flowchart TD
    VPC["Production VPC"]
    VPC --> AZ1["Availability Zone A"]
    VPC --> AZ2["Availability Zone B"]
    AZ1 --> APP1["Private App Subnet A"]
    AZ1 --> DB1["Private DB Subnet A"]
    AZ2 --> APP2["Private App Subnet B"]
    AZ2 --> DB2["Private DB Subnet B"]
    APP1 --> DB1
    APP2 --> DB2
    APP1 <--> APP2
```

Benefits include:

* Improved availability.
* Better failure isolation.
* Flexible workload placement.
* Support for multi-zone application deployments.

High availability still requires application-level redundancy, database replication or managed database failover, health checks, and tested recovery procedures.

# 🗁 Private Subnet Monitoring

Monitor private subnet behavior to identify connectivity and security problems.

Important signals include:

* Network traffic volume.
* Accepted and rejected connections.
* NAT gateway metrics.
* Private endpoint connectivity.
* Route changes.
* Address utilization.
* Cross-zone traffic.
* Unexpected outbound destinations.

Provider-specific monitoring services include:

| Provider | Monitoring capabilities |
|---|---|
| AWS | VPC Flow Logs, CloudWatch, Reachability Analyzer |
| Azure | Network Watcher, Azure Monitor, Virtual Network Flow Logs |
| Google Cloud | VPC Flow Logs, Cloud Monitoring, Connectivity Tests |

Monitoring data should be retained and reviewed according to operational and security requirements.

# 🗁 Private Subnet Best Practices

* Avoid assigning public IP addresses to internal workloads.
* Separate application, database, and management subnets.
* Use non-overlapping IP address ranges.
* Restrict outbound traffic to required destinations.
* Use NAT or approved egress services where necessary.
* Prefer private endpoints for supported cloud services.
* Restrict database access to approved application sources.
* Distribute critical workloads across availability zones.
* Use dedicated administrative access paths.
* Monitor network traffic and rejected connections.
* Review route tables and effective security rules.
* Plan sufficient subnet address capacity.
* Use infrastructure as code for consistent deployments.
* Test recovery and failover behavior.

# 🗁 Common Private Subnet Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot access internet | Missing NAT or egress route | Inspect route table and NAT configuration |
| Application cannot reach database | Firewall or security group restriction | Review source and destination rules |
| Private endpoint cannot resolve | DNS configuration issue | Inspect private DNS zones and records |
| Hybrid connectivity fails | Missing routes or VPN failure | Inspect gateway and route propagation |
| Address allocation fails | Subnet address exhaustion | Review available IP capacity |
| Package downloads fail | DNS, NAT, firewall, or proxy issue | Test name resolution and outbound connectivity |
| Cross-zone traffic fails | Network policy or routing issue | Inspect effective routes and security controls |

Useful diagnostic commands:

**AWS**

```bash id="x7n4jm"
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-0123456789abcdef0"
```

```bash id="h5w2kr"
aws ec2 describe-network-interfaces \
  --filters "Name=subnet-id,Values=subnet-0123456789abcdef0"
```

**Azure**

```bash id="p2x9vk"
az network vnet subnet show \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name private-app-subnet
```

**Google Cloud**

```bash id="j9c3wq"
gcloud compute networks subnets describe private-app-subnet \
  --region=us-central1
```

# 🗁 Practical Lab: Build a Private Application Network

**Scenario**

Design a private network for an online application.

Requirements:

* Public load balancer.
* Two private application subnets.
* Two private database subnets.
* Controlled outbound internet access.
* No direct database internet connectivity.
* Restricted management access.

**Step 1: Define the IP plan**

```text id="d6t8my"
VPC: 10.60.0.0/16

Public:
  10.60.1.0/24

Application:
  10.60.11.0/24
  10.60.12.0/24

Database:
  10.60.21.0/24
  10.60.22.0/24

Management:
  10.60.31.0/24
```

**Step 2: Define communication rules**

```text id="b3v5nx"
Internet → Public Load Balancer: HTTPS
Public Load Balancer → Application: Application Port
Application → Database: Database Port
Application → Internet: Approved outbound traffic
Management → Private Workloads: Approved administrative access
Internet → Database: Deny
```

**Step 3: Configure routing**

* Public subnet routes internet-bound traffic through the internet gateway.
* Private application subnets use NAT or an approved egress service.
* Database subnets have no direct internet route.
* Private workloads use private routes for internal communication.

**Step 4: Apply security controls**

Create rules that permit only the required traffic between tiers.

**Step 5: Draw the architecture**

```mermaid id="q6h2tw"
flowchart TD
    Internet["Internet"] --> LB["Public Load Balancer"]
    LB --> APP1["Private Application A"]
    LB --> APP2["Private Application B"]
    APP1 --> DB1["Private Database A"]
    APP2 --> DB2["Private Database B"]
    APP1 --> NAT["Controlled Egress"]
    APP2 --> NAT
    NAT --> Internet
    Admin["Management Network"] --> APP1
    Admin --> APP2
    Admin --> DB1
    Admin --> DB2
```

**Step 6: Validate the design**

Verify that:

* Public clients can reach the load balancer.
* Application instances accept traffic only from approved sources.
* Applications can reach databases.
* Databases reject direct internet traffic.
* Private instances can access approved external services.
* Management access is restricted.
* Network logs provide sufficient troubleshooting information.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a private subnet?
2. Does a private subnet always mean complete network isolation?
3. Which IPv4 ranges are defined as private by RFC 1918?
4. What is the purpose of a NAT gateway?
5. Why should databases normally reside in private subnets?
6. How does private subnet routing differ from public subnet routing?
7. What is the difference between a private endpoint and a service endpoint?
8. How can private workloads communicate with on-premises networks?
9. Why should private subnets be distributed across availability zones?
10. Which security controls protect private subnet workloads?

**Practical Exercises**

1. Design a private subnet address plan.
2. Create a private subnet in AWS.
3. Configure outbound NAT connectivity.
4. Create a private Azure subnet with restricted access.
5. Create a Google Cloud subnet for VMs without external IP addresses.
6. Design private connectivity to object storage.
7. Configure application-to-database communication.
8. Create a multi-zone private architecture.
9. Troubleshoot a private VM that cannot download software updates.
10. Document a complete private network architecture using Mermaid.

# 🗁 Summary

Private subnets provide controlled network environments for internal cloud workloads.

They help reduce public exposure, separate application tiers, protect databases, and support secure communication with other cloud services and on-premises networks.

A reliable private subnet architecture combines private IP addressing, deliberate routing, least-privilege security policies, controlled egress, private service connectivity, monitoring, and multi-zone resilience.

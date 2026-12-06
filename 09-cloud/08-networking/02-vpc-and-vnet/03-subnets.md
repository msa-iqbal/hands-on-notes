# Cloud Subnets

A subnet is a logical subdivision of a larger IP network. In cloud networking, subnets organize resources into smaller network segments with distinct addressing, routing, and security requirements.

Subnets are essential for designing secure and scalable cloud architectures. They allow administrators to separate public-facing services from internal application workloads, databases, management systems, and other infrastructure components.

AWS, Azure, and Google Cloud implement subnet functionality differently, but the underlying networking principles are similar.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand subnetting in cloud environments.
* Explain how CIDR notation defines subnet ranges.
* Calculate subnet address capacity.
* Distinguish public, private, and isolated subnets.
* Understand subnet-level routing and security.
* Design subnet layouts for multi-tier applications.
* Understand subnet distribution across availability zones.
* Identify common subnet configuration problems.

# 🗁 What Is a Subnet?

A subnet is a smaller IP network created from a larger network address space.

For example, consider a VPC or VNet with this address range:

```text
10.0.0.0/16
```

It can be divided into multiple smaller networks:

```text
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
10.0.4.0/24
```

Each subnet has its own address range and can be associated with different network configurations.

```mermaid
flowchart TD
    VPC["Cloud Network: 10.0.0.0/16"]
    VPC --> S1["Subnet A: 10.0.1.0/24"]
    VPC --> S2["Subnet B: 10.0.2.0/24"]
    VPC --> S3["Subnet C: 10.0.3.0/24"]
    VPC --> S4["Subnet D: 10.0.4.0/24"]
    S1 --> R1["Web Resources"]
    S2 --> R2["Application Resources"]
    S3 --> R3["Database Resources"]
    S4 --> R4["Management Resources"]
```

Subnets provide logical network organization. They do not automatically guarantee isolation: routing, firewall policies, network security groups, and cloud-specific controls determine actual connectivity.

# 🗁 CIDR and Subnet Masks

Cloud subnet ranges are commonly represented using Classless Inter-Domain Routing (CIDR) notation.

CIDR notation combines a network address with a prefix length.

Example:

```text
192.168.1.0/24
```

The `/24` indicates that the first 24 bits represent the network prefix.

The remaining 8 bits are available for host addressing.

For IPv4:

\[
\text{Total addresses} = 2^{32-\text{prefix length}}
\]

Examples:

| CIDR | Total IPv4 addresses | Traditional usable host addresses |
|---|---:|---:|
| `/16` | 65,536 | 65,534 |
| `/20` | 4,096 | 4,094 |
| `/24` | 256 | 254 |
| `/25` | 128 | 126 |
| `/26` | 64 | 62 |
| `/27` | 32 | 30 |
| `/28` | 16 | 14 |
| `/30` | 4 | 2 |

Traditional usable-host calculations exclude the network and broadcast addresses. Cloud providers may reserve additional addresses or apply different allocation rules, so the actual assignable capacity depends on the provider.

# 🗁 Calculating Subnet Ranges

Consider:

```text
Network: 10.0.1.0/24
```

Its range is:

```text
Network address:   10.0.1.0
First address:     10.0.1.1
Last address:      10.0.1.254
Broadcast address: 10.0.1.255
```

The address range contains 256 total IPv4 addresses.

For a `/26` network:

```text
Network: 10.0.1.0/26
```

The address range is:

```text
10.0.1.0 - 10.0.1.63
```

The next `/26` subnet begins at:

```text
10.0.1.64
```

A `/24` can therefore be divided into four `/26` networks:

```text
10.0.1.0/26
10.0.1.64/26
10.0.1.128/26
10.0.1.192/26
```

# 🗁 Subnet Types

Cloud architectures commonly use three logical subnet categories.

**Public subnet**

A public subnet is configured to support direct internet connectivity for resources that have the necessary public addressing and security configuration.

Typical workloads:

* Public load balancers.
* Bastion hosts.
* Internet-facing web servers.
* Public network appliances.

**Private subnet**

A private subnet is designed for resources that do not require direct inbound internet connectivity.

Typical workloads:

* Application servers.
* Internal APIs.
* Worker nodes.
* Private service workloads.

Private resources may still need outbound internet access through NAT or another approved egress service.

**Isolated subnet**

An isolated subnet has no route to the public internet through an internet gateway or NAT gateway.

Typical workloads:

* Databases.
* Sensitive internal services.
* Restricted processing systems.
* Highly controlled workloads.

An isolated subnet may still communicate with other private networks or supported private services when routing and security rules permit it.

```mermaid
flowchart TD
    Internet["Internet"] --> Public["Public Subnet"]
    Public --> LB["Public Load Balancer"]
    Public --> NAT["NAT Gateway"]
    NAT --> Private["Private Application Subnet"]
    Private --> DB["Isolated Database Subnet"]
    LB --> Private
```

The labels public, private, and isolated describe architectural intent. Actual subnet behavior depends on route tables, gateways, public addressing, security policies, and provider-specific configuration.

# 🗁 Public and Private Subnet Differences

| Feature | Public subnet | Private subnet |
|---|---|---|
| Direct internet route | Usually configured | Usually absent |
| Public IP assignment | Possible | Usually avoided |
| Internet gateway route | Common | Not normally configured |
| NAT-based egress | Usually unnecessary for public IPv4 access | Common when internet egress is required |
| Typical workloads | Public load balancers | Applications and internal services |
| Inbound exposure | Controlled by firewall policies | Usually restricted to private sources |

A subnet is not inherently public simply because an instance has a public IP address.

For example, an instance with a public IP but no route to an internet gateway may not have the expected internet connectivity.

# 🗁 Subnet Segmentation

Subnet segmentation separates workloads according to their function, security requirements, and communication patterns.

A common three-tier architecture uses:

* Web subnet.
* Application subnet.
* Database subnet.

Example address plan:

| Tier | Subnet | CIDR |
|---|---|---|
| Web | `web-subnet` | `10.0.1.0/24` |
| Application | `app-subnet` | `10.0.2.0/24` |
| Database | `db-subnet` | `10.0.3.0/24` |
| Management | `management-subnet` | `10.0.4.0/24` |

Communication policy:

```text
Internet → Web tier
Web tier → Application tier
Application tier → Database tier
Management network → Approved administration endpoints
```

The database tier should not accept unrestricted connections from the internet or unrelated workloads.

```mermaid
flowchart TD
    Internet["Internet"] --> Web["Web Subnet"]
    Web --> App["Application Subnet"]
    App --> DB["Database Subnet"]
    Admin["Management Network"] --> Web
    Admin --> App
    Admin --> DB
```

# 🗁 Subnet Distribution Across Availability Zones

Cloud providers offer availability zones to help deploy workloads across independent infrastructure locations within a region.

A resilient architecture distributes critical workloads across multiple zones.

Example:

```text
VPC: 10.0.0.0/16

Availability Zone A:
  Public Subnet A: 10.0.1.0/24
  App Subnet A:    10.0.11.0/24
  DB Subnet A:     10.0.21.0/24

Availability Zone B:
  Public Subnet B: 10.0.2.0/24
  App Subnet B:    10.0.12.0/24
  DB Subnet B:     10.0.22.0/24
```

```mermaid
flowchart TD
    Region["Cloud Region"]
    Region --> AZA["Availability Zone A"]
    Region --> AZB["Availability Zone B"]
    AZA --> PA["Public Subnet A"]
    AZA --> AA["Application Subnet A"]
    AZA --> DA["Database Subnet A"]
    AZB --> PB["Public Subnet B"]
    AZB --> AB["Application Subnet B"]
    AZB --> DB["Database Subnet B"]
```

The subnet itself belongs to one availability zone in AWS and is zone-independent in Azure. Google Cloud subnets are regional resources that can serve resources across zones in their region.

Do not assume that subnet behavior is identical across providers.

# 🗁 Subnet Routing

Routing determines how traffic leaves a subnet and reaches its destination.

A route table can contain:

| Destination | Next hop |
|---|---|
| Local network CIDR | Local network |
| `0.0.0.0/0` | Internet gateway |
| `10.20.0.0/16` | Peering connection |
| `0.0.0.0/0` | NAT gateway |
| `192.168.0.0/16` | VPN gateway |

The actual route target and configuration depend on the cloud provider.

A subnet may have several possible network paths. Route selection follows the provider's route precedence and longest-prefix matching behavior, with additional provider-specific rules.

# 🗁 Subnet Security

Subnet-level security controls help regulate traffic entering and leaving a network segment.

Common controls include:

**Network ACLs**

Stateless filtering applied at subnet boundaries in AWS.

**Network Security Groups**

Azure security policies associated with subnets or network interfaces.

**VPC Firewall Rules**

Google Cloud VPC firewall rules control traffic to and from supported network resources, using network-level and target-based policy semantics.

**Network Firewalls**

Centralized inspection and traffic filtering using cloud-native firewalls or network virtual appliances.

Security design should follow least privilege.

Example policy:

| Source | Destination | Port | Action |
|---|---|---:|---|
| Internet | Web subnet | TCP 443 | Allow |
| Web subnet | Application subnet | TCP 8080 | Allow |
| Application subnet | Database subnet | TCP 5432 | Allow |
| Internet | Database subnet | Any | Deny |

These are logical policies. Implement them using the appropriate provider-specific security controls.

# 🗁 Subnet Design Across Cloud Providers

The main subnet concepts are shared, but implementation details differ.

| Feature | AWS | Azure | Google Cloud |
|---|---|---|---|
| Main network | VPC | Virtual Network | VPC network |
| Subnet scope | Availability Zone | Regional | Regional |
| Subnet routing | Route table association | System routes and UDRs | VPC routes |
| Security control | Security groups and NACLs | NSGs and Azure Firewall | VPC firewall rules and Cloud NGFW |
| Private service access | VPC endpoints | Private Endpoints and service endpoints | Private Service Connect and private access options |
| Internet egress | Internet Gateway and NAT Gateway | NAT Gateway and other egress services | Cloud NAT and other egress options |

Understanding these differences is important when designing multi-cloud infrastructure or migrating workloads between providers.

# 🗁 AWS Subnet Example

Create a subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-0123456789abcdef0 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a
```

List subnets:

```bash
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=vpc-0123456789abcdef0"
```

Enable automatic public IPv4 assignment when launching instances in a public subnet, if required:

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0123456789abcdef0 \
  --map-public-ip-on-launch
```

Automatic public IPv4 assignment does not itself create an internet route. The subnet also needs appropriate routing and security configuration.

# 🗁 Azure Subnet Example

Create a subnet:

```bash
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name app-subnet \
  --address-prefixes 10.10.2.0/24
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --output table
```

Azure subnets do not have a general-purpose public/private classification property. Their effective connectivity depends on routes, public IP associations, NAT, firewalls, NSGs, and other network configuration.

# 🗁 Google Cloud Subnet Example

Create a VPC subnet:

```bash
gcloud compute networks subnets create app-subnet \
  --network=production-vpc \
  --region=us-central1 \
  --range=10.10.2.0/24
```

List subnets:

```bash
gcloud compute networks subnets list
```

Google Cloud VPC subnets are regional. VM instances in different zones of the same region can use the same subnet.

A subnet does not become public simply because it is configured with an IPv4 range. Internet connectivity also depends on external IP assignment, routes, firewall rules, and applicable egress configuration.

# 🗁 Subnet Planning Best Practices

* Use a documented IP address management plan.
* Avoid overlapping CIDR ranges across connected networks.
* Allocate sufficient address capacity for workload growth.
* Separate workloads according to security and operational boundaries.
* Distribute critical workloads across availability zones.
* Reserve dedicated subnets for services that require delegation or special configuration.
* Avoid unnecessarily large or fragmented address plans.
* Keep database resources in restricted network segments.
* Use explicit route and security policies.
* Monitor available subnet address capacity.
* Document subnet ownership and purpose.
* Automate subnet provisioning using infrastructure as code.
* Review address utilization before expanding workloads.

# 🗁 Common Subnet Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Resource deployment fails | Insufficient available addresses | Inspect subnet capacity |
| Peering cannot be established | Overlapping address ranges | Compare CIDR blocks |
| Internet connectivity fails | Missing route or egress configuration | Inspect effective routes |
| Application cannot reach database | Security policy or route restriction | Inspect firewall and routing |
| Service deployment fails | Required subnet delegation missing | Inspect service requirements |
| IP address exhaustion | Subnet too small | Review allocation and expansion options |
| Cross-zone communication fails | Routing or security restrictions | Check network paths and policies |

# 🗁 Practical Lab: Design a Multi-Tier Subnet Architecture

**Scenario**

Design a network for an online application with:

* Two web subnets.
* Two application subnets.
* Two database subnets.
* Two availability zones.
* Separate management access.
* Controlled outbound internet connectivity.

**Step 1: Define the network range**

```text
VPC: 10.50.0.0/16
```

**Step 2: Allocate subnet ranges**

| Subnet | CIDR | Zone |
|---|---|---|
| Web A | `10.50.1.0/24` | Zone A |
| Web B | `10.50.2.0/24` | Zone B |
| Application A | `10.50.11.0/24` | Zone A |
| Application B | `10.50.12.0/24` | Zone B |
| Database A | `10.50.21.0/24` | Zone A |
| Database B | `10.50.22.0/24` | Zone B |
| Management | `10.50.30.0/24` | Provider-dependent |

**Step 3: Define traffic policies**

```text
Internet → Web: HTTPS only
Web → Application: Application port only
Application → Database: Database port only
Management → Workloads: Approved administrative protocols
Database → Internet: No direct internet access
```

**Step 4: Design the architecture**

```mermaid
flowchart TD
    Internet["Internet"] --> LB["Public Load Balancer"]
    LB --> WA["Web Subnet A"]
    LB --> WB["Web Subnet B"]
    WA --> AA["Application Subnet A"]
    WB --> AB["Application Subnet B"]
    AA --> DA["Database Subnet A"]
    AB --> DB["Database Subnet B"]
    Admin["Management Network"] --> WA
    Admin --> WB
    Admin --> AA
    Admin --> AB
    Admin --> DA
    Admin --> DB
```

**Step 5: Validate the design**

Check:

* CIDR ranges do not overlap.
* Each subnet has sufficient address capacity.
* Availability-zone placement is correct.
* Route tables support intended communication.
* Security policies enforce least privilege.
* Database subnets have no unintended internet route.
* Management access is restricted.
* Monitoring can detect network failures.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a subnet?
2. What does `/24` mean in CIDR notation?
3. How many total IPv4 addresses are in a `/26` subnet?
4. What is the difference between public and private subnets?
5. Why should database workloads use restricted subnets?
6. What is subnet segmentation?
7. Why are workloads distributed across availability zones?
8. How do route tables affect subnet connectivity?
9. Why should connected networks avoid overlapping CIDR ranges?
10. How does subnet implementation differ across AWS, Azure, and Google Cloud?

**Practical Exercises**

1. Divide a `/16` network into multiple `/24` subnets.
2. Calculate the address capacity of `/25`, `/26`, and `/27` networks.
3. Design a three-tier network architecture.
4. Create public and private subnets in AWS.
5. Create equivalent subnet structures in Azure.
6. Create a regional subnet in Google Cloud.
7. Configure routing between application and database subnets.
8. Design a multi-zone subnet architecture.
9. Identify an IP exhaustion scenario and propose a solution.
10. Document a subnet allocation plan using Mermaid.

# 🗁 Summary

Subnets divide cloud networks into smaller address ranges and provide a foundation for workload organization, routing, and security.

A well-designed subnet architecture separates public-facing services, application workloads, databases, and management systems while providing sufficient address capacity and room for expansion.

Although AWS, Azure, and Google Cloud implement subnet behavior differently, sound CIDR planning, controlled routing, and least-privilege network access are essential across all three platforms.

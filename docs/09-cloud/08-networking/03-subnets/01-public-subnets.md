# Public Subnets

A public subnet is a network segment configured to support direct connectivity with the public internet. It commonly hosts internet-facing resources such as load balancers, public web servers, bastion hosts, and network appliances.

Public subnets are an important component of cloud network architecture because they provide controlled entry points between external clients and internal cloud workloads.

A subnet is not public merely because it has a public IP address. Its routing configuration, internet gateway connectivity, address assignment, and security policies determine whether resources can communicate directly with the internet.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand public subnet architecture.
* Explain how public subnets connect to the internet.
* Understand public and private IP addressing.
* Configure internet gateway routes.
* Understand security controls for internet-facing resources.
* Compare public subnet implementations across AWS, Azure, and Google Cloud.
* Design secure public-facing application architectures.
* Troubleshoot public subnet connectivity.

# 🗁 What Is a Public Subnet?

A public subnet is a subnet with a network path to the public internet through an internet gateway or an equivalent provider-managed connectivity mechanism.

Resources generally need an appropriate public IP address or public frontend, as well as permitted security rules, to communicate directly with internet clients.

Typical workloads include:

* Public web servers.
* Internet-facing load balancers.
* Reverse proxies.
* Bastion hosts.
* Public API gateways.
* Network appliances.

Example network:

```text
VPC: 10.0.0.0/16

Public Subnet A: 10.0.1.0/24
Public Subnet B: 10.0.2.0/24

Private Application Subnet: 10.0.11.0/24
Private Database Subnet:    10.0.21.0/24
```

# 🗁 Public Subnet Architecture

A common architecture places internet-facing components in public subnets while application and database workloads remain in private subnets.

```mermaid
flowchart TD
    Internet["Public Internet"] --> IGW["Internet Gateway"]
    IGW --> Public["Public Subnet"]
    Public --> LB["Public Load Balancer"]
    LB --> App["Private Application Subnet"]
    App --> DB["Private Database Subnet"]
    App --> NAT["NAT Gateway"]
    NAT --> IGW
```

The architecture separates external access from internal processing:

* Internet clients connect to a public load balancer.
* The load balancer forwards approved traffic to private application workloads.
* Application workloads communicate with databases over private IP addresses.
* Private workloads use controlled egress connectivity when necessary.

The database does not need a public IP address or direct internet connectivity.

# 🗁 Public IP Addressing

Public IP addresses are globally routable IPv4 or IPv6 addresses, subject to routing and network policy.

A public-facing resource may use:

* A static public IP address.
* A dynamically assigned public IP address.
* A public load balancer frontend.
* A managed public application endpoint.
* An IPv6 address with appropriate internet routing.

Example:

```text
Private IP: 10.0.1.10
Public IP:  203.0.113.10
```

The public IP provides an internet-facing address, while the private IP is used for communication within the cloud network.

The example public address belongs to the documentation range reserved by RFC 5737 and is not a real internet destination.

Public IP assignment alone does not guarantee connectivity. Routing, firewall policies, security groups, and service configuration must also permit traffic.

# 🗁 Internet Gateway

An internet gateway provides connectivity between a cloud network and the public internet.

In AWS, an Internet Gateway is attached to a VPC. A route table associated with a public subnet commonly includes:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

The default route directs IPv4 traffic destined outside the VPC through the Internet Gateway.

```mermaid
flowchart LR
    Client["Internet Client"] --> Internet["Internet"]
    Internet --> IGW["Internet Gateway"]
    IGW --> Route["Public Route Table"]
    Route --> Subnet["Public Subnet"]
    Subnet --> Instance["Public Instance"]
```

An internet gateway does not automatically make every resource publicly reachable. The resource must have suitable public addressing and security configuration.

# 🗁 Public Subnet Routing

Routing determines how traffic leaves a public subnet.

A typical AWS public subnet route table contains:

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | Local | VPC communication |
| `0.0.0.0/0` | Internet Gateway | IPv4 internet connectivity |
| `::/0` | Internet Gateway | IPv6 internet connectivity, when configured |

The local route supports communication within the VPC. The default route provides a path to external IPv4 destinations.

IPv6 routing must be configured separately when IPv6 is enabled.

Other cloud providers implement internet connectivity differently, but the same routing principle applies: the resource needs a valid route to its destination.

# 🗁 Public Subnet Security

Internet-facing workloads require carefully controlled network access.

Common security controls include:

**Security groups**

In AWS, security groups act as stateful virtual firewalls associated with network interfaces or resources.

**Network ACLs**

AWS network ACLs provide stateless filtering at the subnet boundary.

**Network Security Groups**

Azure NSGs filter inbound and outbound traffic at subnet or network-interface scope.

**VPC Firewall Rules**

Google Cloud VPC firewall rules control traffic to and from supported network resources.

**Cloud Firewalls**

Centralized firewalls and network virtual appliances can inspect and filter traffic.

Example security policy:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---:|---|
| Internet | Public Load Balancer | TCP | 443 | Allow |
| Internet | Public Load Balancer | TCP | 80 | Allow for HTTP-to-HTTPS redirect |
| Approved admin CIDR | Bastion | TCP | 22 | Allow |
| Public Subnet | Application Subnet | TCP | 8080 | Allow |
| Internet | Database | Any | Any | Deny |

Avoid exposing administrative ports such as SSH and RDP to unrestricted internet sources.

# 🗁 Public Subnets and Load Balancers

Public load balancers are commonly deployed as the entry point for internet-facing applications.

They distribute client requests across healthy backend resources.

```mermaid
flowchart TD
    Internet["Internet Clients"] --> LB["Public Load Balancer"]
    LB --> WebA["Web Instance A"]
    LB --> WebB["Web Instance B"]
    WebA --> App["Private Application Tier"]
    WebB --> App
    App --> DB["Private Database"]
```

Benefits include:

* Centralized internet entry point.
* Traffic distribution.
* Health-based backend selection.
* TLS termination where supported.
* Improved application availability.
* Reduced direct exposure of backend instances.

The load balancer's public frontend does not require backend instances to have public IP addresses.

# 🗁 Public Subnets Across Availability Zones

Production architectures commonly deploy public subnets across multiple availability zones.

This provides separate network placement for internet-facing resources and supports resilient load-balancer architectures.

Example:

```text
VPC: 10.0.0.0/16

Availability Zone A:
  Public Subnet A: 10.0.1.0/24

Availability Zone B:
  Public Subnet B: 10.0.2.0/24
```

```mermaid
flowchart TD
    Internet["Internet"] --> LB["Public Load Balancer"]
    LB --> AZA["Availability Zone A"]
    LB --> AZB["Availability Zone B"]
    AZA --> PA["Public Subnet A"]
    AZB --> PB["Public Subnet B"]
    PA --> AppA["Public-facing Resource A"]
    PB --> AppB["Public-facing Resource B"]
```

The load balancer and backend resources must support the selected zone configuration. High availability also requires health checks, redundant application instances, and appropriate failover behavior.

# 🗁 AWS Public Subnets

In AWS, a subnet is commonly considered public when its associated route table has a route to an Internet Gateway.

Example route table:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

Create a subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-0123456789abcdef0 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a
```

Create and attach an Internet Gateway:

```bash
aws ec2 create-internet-gateway
```

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-xxxxxxxx \
  --vpc-id vpc-0123456789abcdef0
```

Create a route table:

```bash
aws ec2 create-route-table \
  --vpc-id vpc-0123456789abcdef0
```

Add the default route:

```bash
aws ec2 create-route \
  --route-table-id rtb-xxxxxxxx \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-xxxxxxxx
```

Associate the route table with the subnet:

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-xxxxxxxx \
  --subnet-id subnet-xxxxxxxx
```

Enable automatic public IPv4 assignment if required:

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-xxxxxxxx \
  --map-public-ip-on-launch
```

A resource also needs a public IPv4 address or suitable IPv6 configuration and security rules that allow the intended traffic.

# 🗁 Azure Public Subnets

Azure does not provide a general-purpose public/private classification property for subnets.

An Azure subnet can support internet-facing resources when the architecture includes suitable public IP addresses or public load-balancer frontends, routing, and security policies.

Typical components include:

* Azure Public IP addresses.
* Azure Load Balancer.
* Application Gateway.
* Network Security Groups.
* Azure Firewall.
* NAT Gateway for outbound connectivity.

Create a subnet:

```bash
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name public-web-subnet \
  --address-prefixes 10.10.1.0/24
```

List subnet configuration:

```bash
az network vnet subnet list \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --output table
```

For internet-facing applications, a public load-balancer frontend or Application Gateway frontend can receive external traffic and forward it to backend resources.

NSGs and other security controls should restrict permitted traffic to the required protocols and destinations.

# 🗁 Google Cloud Public Subnets

Google Cloud VPC subnets are regional resources. They do not have a dedicated public-subnet property.

A VM can communicate directly with the internet when it has an external IP address, an applicable route, and firewall policies that permit the traffic.

Google Cloud's default internet gateway is represented by the next-hop target `default-internet-gateway`.

Example:

```bash
gcloud compute networks subnets create public-web-subnet \
  --network=production-vpc \
  --region=us-central1 \
  --range=10.10.1.0/24
```

Inspect the subnet:

```bash
gcloud compute networks subnets describe public-web-subnet \
  --region=us-central1
```

List routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

A common default internet route uses:

```text
Destination: 0.0.0.0/0
Next hop: default-internet-gateway
```

External IP assignment and applicable VPC firewall rules are also required for direct internet communication.

# 🗁 Public Subnets and Private Subnets

Public and private subnets serve different architectural purposes.

| Feature | Public subnet | Private subnet |
|---|---|---|
| Primary purpose | Internet-facing connectivity | Internal workload connectivity |
| Public IPs | Used where required | Usually avoided |
| Internet route | Direct internet path where configured | No direct internet route in typical designs |
| Common workloads | Load balancers, public proxies | Applications, databases |
| Inbound exposure | Controlled internet access | Restricted private access |
| Outbound access | Direct or controlled | NAT or private egress services |

A common architecture uses public subnets only for the components that must communicate directly with internet clients.

# 🗁 Public Subnets and Bastion Hosts

A bastion host provides a controlled administrative entry point to private resources.

Instead of exposing SSH or RDP on every private workload, administrators connect to a hardened bastion host and then access internal systems through private addresses.

```mermaid
flowchart TD
    Admin["Administrator"] --> Internet["Internet"]
    Internet --> Bastion["Public Bastion Host"]
    Bastion --> PrivateVM["Private Virtual Machine"]
    PrivateVM --> DB["Private Database"]
```

A bastion architecture should include:

* Restricted source IP ranges.
* Strong authentication.
* Centralized logging.
* Minimal installed software.
* Regular patching.
* Limited administrative permissions.

Managed alternatives such as AWS Systems Manager Session Manager, Azure Bastion, and other provider-supported access services can reduce the need to expose a traditional bastion host.

# 🗁 Public Subnet Monitoring

Monitor internet-facing resources for availability, performance, and suspicious traffic.

Important signals include:

* Inbound and outbound traffic volume.
* Connection counts.
* Load-balancer health.
* Firewall denies.
* Unusual destination addresses.
* Public IP utilization.
* Network latency.
* Application response times.

Provider tools include:

| Provider | Monitoring tools |
|---|---|
| AWS | VPC Flow Logs, CloudWatch, CloudTrail, ELB metrics |
| Azure | Network Watcher, Azure Monitor, Application Gateway metrics |
| Google Cloud | VPC Flow Logs, Cloud Monitoring, Load Balancing metrics |

Network monitoring should be combined with application logs, security event monitoring, and alerting.

# 🗁 Public Subnet Best Practices

* Expose only resources that require public connectivity.
* Prefer public load balancers over direct public exposure of application servers.
* Keep databases and internal services in private subnets.
* Use HTTPS for public application traffic.
* Restrict administrative access to trusted source networks.
* Apply least-privilege firewall and security rules.
* Use multiple availability zones for resilient deployments.
* Monitor inbound and outbound network activity.
* Use centralized firewall inspection where required.
* Avoid unnecessary public IP allocation.
* Apply regular operating system and application updates.
* Use managed certificates and secure TLS configuration.
* Document public IP addresses and DNS records.
* Automate network configuration using infrastructure as code.

# 🗁 Common Public Subnet Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Public instance cannot reach internet | Missing internet route | Inspect route table |
| Internet cannot reach instance | Missing public IP or firewall rule | Inspect address and security configuration |
| Load balancer reports unhealthy backends | Incorrect health-check port or application failure | Inspect health-check configuration and backend logs |
| SSH connection fails | Port blocked or incorrect source CIDR | Inspect security rules |
| DNS name does not resolve | DNS record or delegation issue | Inspect DNS configuration |
| Public service is unreachable | Incorrect listener or frontend configuration | Inspect load-balancer settings |
| Traffic takes an unexpected path | Route or firewall configuration | Inspect effective routes and network policies |

# 🗁 Practical Lab: Build a Public Web Network

**Scenario**

Create a network for an internet-facing web application.

Requirements:

* One cloud network.
* Two public subnets across availability zones.
* One public load balancer.
* Two web backend instances.
* Private application and database tiers.
* HTTPS access from the internet.
* Restricted administrative access.

**Step 1: Define the address plan**

```text
VPC: 10.70.0.0/16

Public Subnet A: 10.70.1.0/24
Public Subnet B: 10.70.2.0/24

Private Application A: 10.70.11.0/24
Private Application B: 10.70.12.0/24

Private Database A: 10.70.21.0/24
Private Database B: 10.70.22.0/24
```

**Step 2: Configure public routing**

Create an internet gateway and configure the public subnet route tables to direct internet-bound traffic through it, using the provider's networking model.

**Step 3: Deploy public-facing components**

Deploy a public load balancer with an HTTPS listener and appropriate backend health checks.

**Step 4: Configure security**

Allow inbound HTTPS traffic to the public frontend. Restrict backend access to the load balancer and approved internal sources.

**Step 5: Verify connectivity**

Check:

* DNS resolution.
* Public frontend reachability.
* TLS certificate validity.
* Load-balancer health checks.
* Backend communication.
* Private database isolation.
* Administrative access restrictions.

**Step 6: Document the architecture**

```mermaid
flowchart TD
    Users["Internet Users"] --> DNS["Public DNS"]
    DNS --> LB["Public Load Balancer"]
    LB --> WebA["Web Instance A"]
    LB --> WebB["Web Instance B"]
    WebA --> App["Private Application Tier"]
    WebB --> App
    App --> DB["Private Database Tier"]
    Admin["Approved Administrators"] --> Bastion["Controlled Management Access"]
    Bastion --> App
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a public subnet?
2. What makes a subnet internet-accessible?
3. What is the purpose of an Internet Gateway?
4. Does assigning a public IP automatically guarantee internet connectivity?
5. How do route tables affect public subnet behavior?
6. Why should public load balancers be used as application entry points?
7. What is the difference between public and private IP addresses?
8. How can a bastion host improve administrative access security?
9. Why should public subnets be deployed across multiple availability zones?
10. How do AWS, Azure, and Google Cloud differ in public subnet implementation?

**Practical Exercises**

1. Create an AWS public subnet.
2. Attach an Internet Gateway to a VPC.
3. Configure a public route table.
4. Deploy an internet-facing load balancer.
5. Configure a public Azure frontend.
6. Create a Google Cloud VM with an external IP.
7. Restrict inbound access to approved source addresses.
8. Design a public and private three-tier architecture.
9. Troubleshoot an unreachable public web server.
10. Document a multi-zone public network architecture using Mermaid.

# 🗁 Summary

Public subnets provide network segments for workloads that require internet-facing connectivity.

Their implementation depends on routing, public addressing, internet gateways or equivalent services, and appropriate security policies.

A secure architecture exposes only necessary entry points, commonly through public load balancers, while keeping application processing and database workloads in private network segments.

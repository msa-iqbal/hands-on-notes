# Cloud Networking

Cloud networking is the practice of designing, deploying, securing, and operating network infrastructure within cloud computing environments.

It connects cloud resources such as virtual machines, containers, databases, storage services, serverless applications, and external systems.

Cloud networking provides the communication foundation for distributed applications. It determines how resources communicate, how traffic enters and leaves cloud environments, how networks are isolated, and how connectivity is secured.

Unlike traditional data center networking, cloud networking relies heavily on software-defined infrastructure, virtual networks, managed networking services, APIs, and infrastructure as code.

# 🗁 Learning Objectives

By the end of this section, you should be able to:

* Understand cloud networking fundamentals.
* Explain virtual private clouds and virtual networks.
* Design public and private subnets.
* Configure routing and internet connectivity.
* Understand NAT and firewall services.
* Explain Layer 4 and Layer 7 load balancing.
* Configure cloud DNS concepts.
* Understand site-to-site and client VPN connectivity.
* Explain private endpoints and private service connectivity.
* Apply cloud network security and segmentation principles.

# 🗁 What Is Cloud Networking?

Cloud networking provides virtualized networking capabilities through a cloud provider.

It allows organizations to create isolated network environments without purchasing and maintaining all the underlying physical networking equipment.

Typical cloud networking components include:

| Component | Purpose |
|---|---|
| VPC or VNet | Isolated virtual network |
| Subnet | Logical network division |
| Route table | Determines traffic paths |
| Internet gateway | Provides internet connectivity |
| NAT gateway | Provides outbound connectivity for private resources |
| Firewall | Controls network traffic |
| Load balancer | Distributes incoming traffic |
| DNS | Resolves domain names |
| VPN | Establishes encrypted network connectivity |
| Private endpoint | Provides private access to supported services |
| Network peering | Connects separate virtual networks |

# 🗁 Cloud Networking Architecture

A typical cloud application uses multiple network components to provide secure and scalable connectivity.

```mermaid
flowchart TD
    Internet["Internet"] --> DNS["Cloud DNS"]
    DNS --> LB["Public Load Balancer"]
    LB --> PublicSubnet["Public Subnet"]
    PublicSubnet --> App["Application Instances"]
    App --> PrivateSubnet["Private Subnet"]
    PrivateSubnet --> DB["Database"]
    PrivateSubnet --> NAT["NAT Gateway"]
    NAT --> Internet
    VPN["Site-to-Site VPN"] --> VPC["Virtual Private Cloud"]
    VPC --> PublicSubnet
    VPC --> PrivateSubnet
```

In this architecture:

* DNS resolves application domain names.
* The public load balancer receives external requests.
* Application instances process requests.
* Private database resources are not directly exposed to the internet.
* NAT provides controlled outbound connectivity.
* VPN connects an external private network to the cloud environment.

# 🗁 Cloud Networking vs Traditional Networking

| Area | Traditional networking | Cloud networking |
|---|---|---|
| Infrastructure | Physical routers and switches | Virtualized networking services |
| Configuration | CLI and hardware interfaces | APIs, consoles, CLI, IaC |
| Provisioning | Hardware installation | Software-defined provisioning |
| Scaling | Hardware capacity planning | Elastic service capabilities |
| Security | Physical and network appliances | Virtual firewalls, policies, identity controls |
| Connectivity | Physical cables and WAN links | Virtual networks, VPN, private connectivity |
| Management | Device-oriented | Resource and policy-oriented |
| Billing | Hardware and maintenance | Service, bandwidth, and resource charges |

Cloud networking does not eliminate physical networking. Cloud providers operate the underlying physical infrastructure and expose virtual networking capabilities to customers.

# 🗁 Cloud Networking Service Models

Major cloud providers offer networking services with different names and implementation details.

| Networking capability | AWS | Google Cloud | Microsoft Azure |
|---|---|---|---|
| Virtual network | Amazon VPC | VPC network | Azure Virtual Network |
| Subnet | VPC subnet | Subnet | Subnet |
| Internet connectivity | Internet Gateway | External IP and routing | Internet connectivity |
| NAT | NAT Gateway | Cloud NAT | NAT Gateway |
| Firewall | Security Groups and Network ACLs | VPC firewall rules | Network Security Groups and Azure Firewall |
| Load balancing | Elastic Load Balancing | Cloud Load Balancing | Azure Load Balancer and Application Gateway |
| DNS | Route 53 | Cloud DNS | Azure DNS |
| VPN | AWS Site-to-Site VPN | Cloud VPN | Azure VPN Gateway |
| Private service access | AWS PrivateLink | Private Service Connect | Private Link |

The services are conceptually similar but do not have identical capabilities or operational behavior.

# 🗁 Network Isolation

Network isolation separates cloud resources into logical network boundaries.

Common isolation mechanisms include:

* Separate VPCs or VNets.
* Separate subnets.
* Firewall rules.
* Network access control lists.
* Routing restrictions.
* Private endpoints.
* Network segmentation.
* Separate cloud accounts, subscriptions, or projects.

Example:

```mermaid
flowchart TD
    VPC["Production VPC"] --> WEB["Web Subnet"]
    VPC --> APP["Application Subnet"]
    VPC --> DATA["Database Subnet"]
    WEB --> APP
    APP --> DATA
    WEB -. "Restricted" .-> DATA
```

This architecture permits controlled communication between application tiers while restricting direct access to sensitive database resources.

# 🗁 Cloud Network Traffic

Cloud networking commonly handles several traffic directions.

**Ingress traffic**

Traffic entering a cloud network from an external source.

Examples:

* Internet users accessing a web application.
* Remote employees connecting through VPN.
* Another cloud network sending application requests.

**Egress traffic**

Traffic leaving a cloud network.

Examples:

* Applications calling external APIs.
* Virtual machines downloading software updates.
* Workloads sending data to external storage services.

**East-west traffic**

Communication between resources inside a cloud environment.

Examples:

* Web servers communicating with application servers.
* Applications connecting to databases.
* Services communicating across subnets.

**North-south traffic**

Traffic entering or leaving a network boundary.

Examples:

* Internet traffic reaching a public load balancer.
* Internal workloads accessing external services.

# 🗁 Public and Private Cloud Resources

Cloud resources are commonly classified according to their network exposure.

| Resource type | Typical connectivity |
|---|---|
| Public web server | Receives permitted internet traffic |
| Private application server | Accessible through internal network paths |
| Private database | Accessible only through approved application paths |
| Bastion host | Controlled administrative access |
| Private endpoint | Private access to supported cloud services |

A public IP address does not automatically mean that a resource is reachable. Routing, firewall policies, service configuration, and operating system controls must also permit communication.

Similarly, a private IP address does not automatically guarantee security. Internal traffic must still be protected by appropriate access controls.

# 🗁 Cloud Networking Security Principles

A secure cloud network should follow these principles:

* Apply least-privilege network access.
* Avoid exposing databases directly to the internet.
* Use private subnets for internal workloads.
* Restrict inbound and outbound traffic.
* Separate development, testing, and production environments.
* Use encryption for sensitive communication.
* Monitor network flows and security events.
* Avoid unrestricted administrative access.
* Use private connectivity where appropriate.
* Review network policies regularly.

# 🗁 Infrastructure as Code for Networking

Infrastructure as Code (IaC) allows network resources to be defined, reviewed, deployed, and maintained through configuration files.

Common tools include:

* Terraform.
* OpenTofu.
* AWS CloudFormation.
* Azure Bicep.
* Google Cloud Deployment Manager alternatives and infrastructure automation tools.

Example Terraform configuration for an AWS VPC:

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "production-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}
```

This example creates a VPC and a subnet. A subnet is not automatically internet-accessible merely because it is named public or assigns public IP addresses. An internet gateway, route table, appropriate routes, and permitted firewall rules are also required.

# 🗁 Cloud Networking Monitoring

Network monitoring provides visibility into traffic, connectivity, performance, and security.

Common monitoring areas include:

| Area | What to monitor |
|---|---|
| Network traffic | Bytes, packets, throughput |
| Latency | Network response time |
| Packet loss | Dropped packets |
| Firewall | Allowed and denied traffic |
| Connectivity | Reachability and availability |
| Load balancer | Request count and backend health |
| NAT | Connection usage and errors |
| VPN | Tunnel state and throughput |
| DNS | Query volume and resolution errors |
| Flow logs | Network communication metadata |

Cloud providers offer native monitoring and logging services, and these can be integrated with external observability platforms.

# 🗁 Practical Lab: Design a Three-Tier Cloud Network

**Scenario**

Design a cloud network for an e-commerce application with three tiers:

* Web tier.
* Application tier.
* Database tier.

Requirements:

* Internet users can access the web application.
* Application servers are not directly exposed to the internet.
* The database is privately accessible.
* Application servers can reach approved external services.
* Administrative access is controlled.
* Network traffic is monitored.

**Architecture**

```mermaid
flowchart TD
    Internet["Internet Users"] --> LB["Public Load Balancer"]
    LB --> WEB["Web Tier"]
    WEB --> APP["Application Tier"]
    APP --> DB["Private Database"]
    APP --> NAT["NAT Gateway"]
    NAT --> Internet
    Admin["Administrators"] --> VPN["VPN Gateway"]
    VPN --> WEB
    VPN --> APP
    VPN --> DB
    Monitor["Network Monitoring"] -.-> LB
    Monitor -.-> WEB
    Monitor -.-> APP
    Monitor -.-> DB
```

**Implementation tasks**

1. Create a VPC or VNet.
2. Define a private IP address range.
3. Create separate web, application, and database subnets.
4. Configure routing for public and private subnets.
5. Deploy an internet-facing load balancer.
6. Configure application connectivity.
7. Deploy a private database.
8. Configure controlled outbound access.
9. Restrict administrative connectivity.
10. Enable network monitoring and flow logs.

**Validation tasks**

* Verify that internet users can reach the web application.
* Verify that the database has no direct public access.
* Verify that application servers can connect to the database.
* Verify that unauthorized network paths are blocked.
* Verify that administrators can access resources through the approved path.
* Verify that network logs capture relevant traffic.

# 🗁 Best Practices

* Design IP address ranges before deploying cloud networks.
* Avoid overlapping CIDR ranges across connected networks.
* Separate workloads by trust boundary and function.
* Keep databases and internal services private.
* Use managed networking services where appropriate.
* Automate network deployment through IaC.
* Document routing and security dependencies.
* Monitor network traffic and connectivity.
* Review firewall rules and network permissions.
* Plan for multi-zone and multi-region connectivity.
* Account for data transfer and network service costs.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is cloud networking?
2. What is a VPC or VNet?
3. What is the difference between ingress and egress traffic?
4. What is east-west network traffic?
5. Why should databases normally use private network connectivity?
6. What is the purpose of a NAT gateway?
7. What is the difference between a firewall and a route table?
8. Why is network segmentation important?
9. What is Infrastructure as Code?
10. Which network metrics should be monitored?

**Practical Exercises**

1. Design a three-tier cloud network.
2. Create a network architecture diagram using Mermaid.
3. Compare AWS VPC, Google Cloud VPC, and Azure VNet.
4. Define public and private network boundaries.
5. Create a Terraform configuration for a virtual network.
6. Document ingress, egress, and east-west traffic paths.
7. Design a network security policy for a production application.

# 🗁 Summary

Cloud networking provides the virtual network infrastructure required to connect and secure cloud resources.

Its major building blocks include virtual networks, subnets, routing, internet connectivity, NAT, firewalls, load balancers, DNS, VPN, and private connectivity.

A well-designed cloud network separates workloads, restricts unnecessary access, supports application availability, and provides visibility into network activity.

Understanding these fundamentals is essential before designing more advanced cloud networking architectures.

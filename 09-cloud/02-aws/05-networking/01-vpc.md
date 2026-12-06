# Amazon VPC

Amazon Virtual Private Cloud (Amazon VPC) is an AWS networking service that allows you to create logically isolated virtual networks within the AWS Cloud.

A VPC provides control over network configuration, including IP address ranges, subnets, route tables, gateways, and network security.

AWS resources such as Amazon EC2 instances, Amazon RDS databases, and Amazon ElastiCache clusters can be deployed inside a VPC.

VPC is one of the fundamental building blocks of AWS infrastructure because it provides the networking foundation for designing secure, scalable, and highly available cloud architectures.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Amazon VPC is and why it is used.
* How VPC networking works.
* IPv4 and IPv6 addressing in AWS.
* CIDR notation and subnet address allocation.
* Default and custom VPCs.
* Public and private network architectures.
* VPC components and their relationships.
* VPC security fundamentals.
* How to create and configure a VPC.
* How to monitor and troubleshoot VPC connectivity.

# 🗁 VPC Fundamentals

### 🖆 What Is a VPC?

A Virtual Private Cloud is a logically isolated virtual network dedicated to your AWS account in a particular AWS Region.

You define the network configuration and decide how resources communicate with one another and with external networks.

A VPC provides:

* A private IP address range.
* Subnets distributed across Availability Zones.
* Route tables.
* Internet connectivity options.
* Network access controls.
* Private connectivity to AWS services.
* Connectivity to other networks.

Example architecture:

```mermaid
flowchart TD
    A[AWS Region] --> B[Amazon VPC]
    B --> C[Public Subnet]
    B --> D[Private Subnet]
    C --> E[Application Load Balancer]
    D --> F[Application Servers]
    D --> G[Database]
```

### 🖆 Why Use Amazon VPC?

VPC allows organizations to build controlled network environments in AWS.

Important benefits include:

* **Network isolation:** Resources can operate inside logically isolated networks.
* **IP address management:** Administrators define IPv4 and IPv6 addressing.
* **Traffic control:** Route tables and network security controls regulate communication.
* **Flexible connectivity:** Connect VPCs to the internet, on-premises networks, and other VPCs.
* **High availability:** Distribute resources across multiple Availability Zones.
* **AWS service integration:** Connect privately to supported AWS services.

### 🖆 VPC Scope

A VPC belongs to one AWS Region.

It can contain subnets in multiple Availability Zones within that Region.

```mermaid
flowchart TD
    A[AWS Account] --> B[AWS Region]
    B --> C[VPC]
    C --> D[Availability Zone A]
    C --> E[Availability Zone B]
    C --> F[Availability Zone C]
    D --> G[Subnet]
    E --> H[Subnet]
    F --> I[Subnet]
```

A subnet belongs to exactly one Availability Zone.

A VPC can span multiple Availability Zones, but it cannot span multiple AWS Regions.

### 🖆 VPC and Physical Networking

AWS operates the underlying physical networking infrastructure.

Users interact with logical networking resources rather than managing physical routers and switches.

For example:

| Traditional Networking | AWS Networking |
|---|---|
| Physical network | VPC |
| Network segment | Subnet |
| Router | Route table and AWS routing infrastructure |
| Firewall rules | Security groups and network ACLs |
| Internet gateway | Internet Gateway |
| Private connectivity | VPN, Direct Connect, and other supported connectivity services |

These are conceptual comparisons. AWS networking components do not behave identically to their traditional physical counterparts.

# 🗁 VPC Addressing

### 🖆 IP Address Fundamentals

An IP address identifies a network interface or endpoint within an IP network.

AWS VPC supports IPv4 and IPv6 addressing.

There are two major IP addressing versions:

* IPv4
* IPv6

A VPC can be configured for IPv4, IPv6, or dual-stack networking depending on the required architecture.

### 🖆 IPv4 Addressing

IPv4 addresses contain 32 bits.

They are commonly represented using four decimal octets separated by dots.

Example:

```text
10.0.0.10
```

Each octet has a value between 0 and 255.

An IPv4 address contains:

* Network portion.
* Host portion.

The subnet mask or CIDR prefix determines how many bits belong to the network portion.

### 🖆 Private IPv4 Address Ranges

RFC 1918 defines three private IPv4 address ranges.

| Private Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These addresses are commonly used for internal networks.

A VPC can use an appropriate private IPv4 CIDR block from these ranges.

### 🖆 CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

CIDR notation represents an IP network using an IP address and a prefix length.

Example:

```text
10.0.0.0/16
```

The `/16` indicates that the first 16 bits identify the network.

The remaining 16 bits are available for addresses within that network.

Common CIDR examples:

| CIDR | Total IPv4 Addresses |
|---|---:|
| /16 | 65,536 |
| /20 | 4,096 |
| /24 | 256 |
| /25 | 128 |
| /26 | 64 |
| /27 | 32 |
| /28 | 16 |

### 🖆 CIDR Address Calculation

The number of IPv4 addresses in a CIDR block is:

\[
2^{32-p}
\]

Where:

* \(p\) is the prefix length.
* 32 is the total number of IPv4 address bits.

For example:

```text
10.0.1.0/24
```

The number of addresses is:

\[
2^{32-24}=256
\]

In an AWS IPv4 subnet, AWS reserves five addresses from the subnet's IPv4 range, so a `/24` subnet provides 251 assignable IPv4 addresses.

### 🖆 VPC CIDR Blocks

When creating a VPC, you specify its IPv4 CIDR block.

Example:

```text
VPC CIDR: 10.0.0.0/16
```

This gives the VPC a private address space containing 65,536 IPv4 addresses.

A VPC can have additional associated IPv4 CIDR blocks when supported by AWS addressing rules.

Plan CIDR ranges carefully to avoid overlapping address spaces with connected networks.

### 🖆 IPv6 Addressing

IPv6 addresses contain 128 bits.

They are represented using hexadecimal groups separated by colons.

Example:

```text
2001:db8:1234:5678::10
```

IPv6 provides a much larger address space than IPv4.

AWS supports IPv6 addressing for VPCs and subnets.

Unlike IPv4, AWS does not reserve five IPv6 addresses in each subnet.

### 🖆 Dual-Stack Networking

Dual-stack networking allows resources to use both IPv4 and IPv6.

A dual-stack VPC can support:

* IPv4-only clients.
* IPv6-only clients where the architecture supports them.
* Dual-stack applications.
* Gradual IPv6 adoption.

Applications and network security configurations must explicitly support the address families they use.

# 🗁 VPC Types

### 🖆 Default VPC

AWS generally creates a default VPC automatically when an account is provisioned in a Region where default VPC creation is supported and the default VPC has not been removed.

A default VPC typically includes:

* A default IPv4 CIDR block of `172.31.0.0/16`.
* A default subnet in each Availability Zone.
* An internet gateway.
* A main route table.
* A default network ACL.
* A default security group.

Default subnets are configured for public IPv4 connectivity through the default internet gateway route.

Resources may receive public IPv4 addresses automatically depending on subnet settings and launch configuration.

### 🖆 Custom VPC

A custom VPC is created and configured according to application requirements.

You control:

* IPv4 and IPv6 address ranges.
* Subnet allocation.
* Route tables.
* Internet connectivity.
* Security groups.
* Network ACLs.
* Private service connectivity.
* Network segmentation.

Custom VPCs are commonly used for production environments because they provide greater control over network architecture.

### 🖆 Default VPC vs Custom VPC

| Feature | Default VPC | Custom VPC |
|---|---|---|
| Creation | Usually created automatically | Created manually |
| Address range | AWS-defined default range | Administrator-defined |
| Subnets | Default subnets across AZs | Custom subnet design |
| Internet Gateway | Usually attached | Must be configured |
| Route configuration | Default routes | Administrator-defined |
| Security configuration | Default security groups and ACLs | Configured for requirements |
| Typical usage | Initial testing and simple workloads | Production and controlled architectures |

# 🗁 VPC Components Overview

### 🖆 Core Components

A VPC architecture consists of several networking resources.

| Component | Purpose |
|---|---|
| VPC | Logical network boundary |
| Subnet | IP address segment inside a VPC |
| Route table | Controls routing decisions |
| Internet Gateway | Provides internet connectivity for eligible IPv4 and IPv6 traffic |
| NAT Gateway | Allows private IPv4 resources to initiate external connections |
| Security Group | Stateful network traffic filtering |
| Network ACL | Stateless subnet-level traffic filtering |
| Elastic IP | Static public IPv4 address |
| VPC Endpoint | Private connectivity to supported AWS services |
| VPC Peering | Private connectivity between VPCs |
| Transit Gateway | Centralized network connectivity across multiple networks |

### 🖆 VPC Networking Flow

```mermaid
flowchart TD
    A[Application] --> B[VPC]
    B --> C[Subnet]
    C --> D[Route Table]
    D --> E{Destination}
    E -->|Internet| F[Internet Gateway or NAT Gateway]
    E -->|Private Network| G[VPC Peering or Transit Gateway]
    E -->|AWS Service| H[VPC Endpoint]
```

The route table determines where network traffic is directed. Security groups and network ACLs independently control whether traffic is permitted.

# 🗁 Creating a VPC

### 🖆 Prerequisites

Before creating a VPC, decide:

* AWS Region.
* VPC IPv4 CIDR range.
* Whether IPv6 is required.
* Number of Availability Zones.
* Required public and private subnets.
* Connectivity requirements.
* Network security requirements.

A production architecture should use a CIDR plan that can accommodate future growth and connected networks.

### 🖆 Creating a VPC Using AWS Console

Follow these steps:

1. Sign in to the AWS Management Console.
2. Open the Amazon VPC service.
3. Navigate to Your VPCs.
4. Select Create VPC.
5. Choose VPC only when creating the network without automatically creating associated resources.
6. Enter a VPC name.
7. Specify an IPv4 CIDR block.
8. Configure IPv6 options if required.
9. Select the tenancy configuration where applicable.
10. Create the VPC.

Example configuration:

| Setting | Value |
|---|---|
| Name | production-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| IPv6 | Optional |
| Tenancy | Default |

After creation, configure subnets, route tables, gateways, and security controls.

### 🖆 Creating a VPC Using AWS CLI

Create a VPC:

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications \
  'ResourceType=vpc,Tags=[{Key=Name,Value=production-vpc}]'
```

The command returns a VPC ID.

Example:

```text
vpc-0123456789abcdef0
```

Store the returned ID for subsequent commands.

### 🖆 Enable DNS Support

VPC DNS support allows instances to use the Amazon-provided DNS resolver.

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id vpc-0123456789abcdef0 \
  --enable-dns-support Value=true
```

### 🖆 Enable DNS Hostnames

DNS hostnames allow supported instances to receive DNS hostnames.

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id vpc-0123456789abcdef0 \
  --enable-dns-hostnames Value=true
```

These settings are commonly enabled for VPC architectures that use DNS-based service discovery and public DNS hostnames.

### 🖆 Describe VPCs

List VPCs:

```bash
aws ec2 describe-vpcs
```

Describe a specific VPC:

```bash
aws ec2 describe-vpcs \
  --vpc-ids vpc-0123456789abcdef0
```

### 🖆 Delete a VPC

A VPC cannot be deleted while it still contains dependent resources that prevent deletion.

Before deleting it:

1. Remove or detach dependent resources as appropriate.
2. Delete subnets.
3. Remove custom route tables where possible.
4. Detach and delete internet gateways.
5. Remove other dependent networking resources.
6. Delete the VPC.

Example:

```bash
aws ec2 delete-vpc \
  --vpc-id vpc-0123456789abcdef0
```

Always verify that the VPC is no longer required before deleting it.

# 🗁 VPC DNS and DHCP

### 🖆 DNS Resolution

Amazon VPC provides DNS resolution through the Amazon-provided DNS resolver.

Resources can use DNS names to access:

* Other AWS resources.
* Internal services.
* Public internet domains.
* Supported private AWS service endpoints.

DNS behavior depends on VPC attributes, DHCP options, and any additional DNS architecture.

### 🖆 DNS Hostnames

DNS hostnames provide DNS names for eligible resources.

For example, an EC2 instance may receive an AWS-generated public or private DNS hostname depending on its configuration and addressing.

### 🖆 DHCP Option Sets

A DHCP option set provides network configuration information to instances that use DHCP.

It can specify:

* Domain name.
* Domain name servers.
* NTP servers.
* NetBIOS name servers.
* NetBIOS node type.

A VPC uses one DHCP option set at a time.

AWS provides a default DHCP option set, and custom option sets can be created for specific requirements.

### 🖆 Amazon Route 53 Resolver

Amazon Route 53 Resolver provides DNS resolution for VPC resources.

It can support:

* DNS queries for public domains.
* Private hosted zone resolution.
* Forwarding DNS queries to external DNS servers.
* Hybrid DNS architectures.

Route 53 Resolver endpoints can be used to connect DNS resolution between VPCs and on-premises environments.

# 🗁 VPC Security Fundamentals

### 🖆 Security Layers

VPC security uses multiple layers.

Important controls include:

* Security groups.
* Network ACLs.
* Route tables.
* Network firewalls and other supported inspection services.
* IAM permissions for managing network resources.
* Encryption for application traffic.

Network connectivity and network authorization are separate concerns. A valid route does not automatically permit traffic through security controls.

### 🖆 Security Groups

Security groups are stateful virtual firewalls associated with supported network interfaces and resources.

They control inbound and outbound traffic using rules.

For example, an EC2 application server security group may allow:

```text
Inbound:
HTTP  TCP 80   From 0.0.0.0/0
HTTPS TCP 443  From 0.0.0.0/0
SSH   TCP 22   From Approved Admin CIDR
```

For a database server, allow database traffic only from the application security group.

### 🖆 Network ACLs

Network Access Control Lists (network ACLs) are stateless traffic filters associated with subnets.

They support inbound and outbound rules.

Because network ACLs are stateless, response traffic must be allowed explicitly.

### 🖆 Route Tables

Route tables determine where network traffic is directed.

For example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

The first route enables communication within the VPC.

The second route directs IPv4 traffic destined for addresses outside the VPC to an internet gateway.

A route alone does not provide internet connectivity. The subnet, resource addressing, security controls, and gateway configuration must also be correct.

### 🖆 VPC Security Best Practices

* Use private subnets for databases and internal services.
* Restrict inbound security group rules.
* Avoid unnecessary public IP addresses.
* Use separate security groups for different application tiers.
* Restrict administrative access.
* Apply least-privilege IAM permissions.
* Monitor network traffic where required.
* Use encryption for sensitive communications.
* Review network configurations regularly.

# 🗁 VPC Architecture Example

### 🖆 Three-Tier Application Architecture

A common VPC architecture separates an application into three logical tiers:

* Presentation tier.
* Application tier.
* Database tier.

```mermaid
flowchart TD
    A[Internet Users] --> B[Internet Gateway]
    B --> C[Public Subnet]
    C --> D[Application Load Balancer]
    D --> E[Private Application Subnet]
    E --> F[Application Servers]
    F --> G[Private Database Subnet]
    G --> H[Amazon RDS]
```

The public subnet hosts the internet-facing load balancer.

The application servers operate in private subnets.

The database operates in private subnets and accepts connections only from authorized application resources.

### 🖆 Multi-AZ Architecture

For higher availability, distribute resources across multiple Availability Zones.

```mermaid
flowchart TD
    A[Internet] --> B[Internet Gateway]
    B --> C[VPC]
    C --> D[Availability Zone A]
    C --> E[Availability Zone B]
    D --> F[Public Subnet A]
    D --> G[Private Subnet A]
    E --> H[Public Subnet B]
    E --> I[Private Subnet B]
    F --> J[Load Balancer]
    H --> J
    G --> K[Application Instance A]
    I --> L[Application Instance B]
```

Multi-AZ architectures reduce dependency on a single Availability Zone.

# 🗁 VPC Monitoring and Troubleshooting

### 🖆 VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from network interfaces in a VPC, subnet, or supported network interface scope.

They can help investigate:

* Network connectivity problems.
* Unexpected traffic.
* Rejected connections.
* Security group and network ACL behavior.
* Traffic patterns.

Flow Logs can publish data to supported destinations such as Amazon CloudWatch Logs, Amazon S3, and Amazon Data Firehose.

Flow Logs record traffic metadata rather than packet contents.

### 🖆 Reachability Analyzer

VPC Reachability Analyzer helps determine whether a network path exists between supported source and destination resources.

It analyzes network configuration, including:

* Route tables.
* Security groups.
* Network ACLs.
* Gateways.
* Other supported network components.

It is useful for diagnosing configuration-based connectivity problems.

### 🖆 Network Access Analyzer

Network Access Analyzer helps identify network access paths that match defined access requirements.

It can help review whether network resources expose unintended connectivity paths.

### 🖆 Common VPC Troubleshooting Issues

**Instance Cannot Access the Internet**

Possible causes:

* Missing default route.
* Internet gateway not attached.
* Missing public IPv4 address for IPv4 internet access.
* Incorrect security group rules.
* Network ACL restrictions.
* DNS configuration problems.

**Instance Cannot Reach a Private Resource**

Possible causes:

* Incorrect VPC CIDR configuration.
* Missing local or custom route.
* Incorrect security group rules.
* Network ACL restrictions.
* Incorrect DNS resolution.
* Resource unavailable.

**On-Premises Network Cannot Reach VPC**

Possible causes:

* VPN or Direct Connect failure.
* Missing route propagation or static routes.
* Overlapping CIDR ranges.
* Incorrect security group rules.
* Network ACL restrictions.
* Incorrect on-premises routing.

### 🖆 Troubleshooting Workflow

```mermaid
flowchart TD
    A[Connectivity Problem] --> B[Check Resource Status]
    B --> C[Check IP and DNS]
    C --> D[Check Route Tables]
    D --> E[Check Security Groups]
    E --> F[Check Network ACLs]
    F --> G[Check Gateway and Network Connectivity]
    G --> H[Use Flow Logs or Reachability Analyzer]
    H --> I[Resolve and Retest]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Custom VPC

**Objective:** Create a custom VPC using AWS Console or AWS CLI.

Tasks:

1. Open the Amazon VPC console.
2. Create a VPC named `hands-on-vpc`.
3. Assign CIDR `10.0.0.0/16`.
4. Enable DNS resolution.
5. Enable DNS hostnames.
6. Verify the VPC configuration.

**Expected Result:** A custom VPC with the selected IPv4 address range and DNS settings.

### 🖆 Exercise: Inspect VPC Configuration with AWS CLI

**Objective:** Practice inspecting VPC resources.

Commands:

```bash
aws ec2 describe-vpcs

aws ec2 describe-subnets

aws ec2 describe-route-tables

aws ec2 describe-internet-gateways

aws ec2 describe-security-groups
```

Tasks:

1. List available VPCs.
2. Identify the default VPC.
3. Inspect the VPC CIDR.
4. Review associated subnets.
5. Inspect route tables.
6. Identify attached internet gateways.

**Expected Result:** You can inspect the basic networking configuration of an AWS Region.

### 🖆 Exercise: Design a Three-Tier VPC

**Objective:** Design a secure application network.

Requirements:

* One custom VPC.
* Two Availability Zones.
* Public subnets for load balancers.
* Private subnets for application servers.
* Private subnets for databases.
* Appropriate routing.
* Separate security groups for each application tier.

**Expected Result:** A documented three-tier VPC architecture with network segmentation.

### 🖆 Exercise: Investigate Network Connectivity

**Objective:** Understand VPC troubleshooting.

Tasks:

1. Launch an EC2 instance in a test VPC.
2. Inspect its network interface.
3. Review its subnet route table.
4. Inspect its security group.
5. Inspect its subnet network ACL.
6. Test connectivity to an authorized destination.
7. Use Reachability Analyzer where supported.

**Expected Result:** You can identify common causes of network connectivity failures.

# 🗁 Best Practices

### 🖆 Network Design

* Plan CIDR ranges before creating VPCs.
* Avoid overlapping address ranges with connected networks.
* Design subnets according to application requirements.
* Distribute production resources across multiple Availability Zones.
* Separate public-facing and internal workloads.
* Reserve address space for future growth.

### 🖆 Security

* Use private subnets for internal resources.
* Minimize public exposure.
* Apply least-privilege security group rules.
* Configure network ACLs where subnet-level stateless filtering is required.
* Restrict administrative access.
* Use VPC Flow Logs for traffic visibility.
* Review network access regularly.

### 🖆 Operations

* Document VPC and subnet allocations.
* Monitor connectivity and network performance.
* Use Reachability Analyzer for supported network-path investigations.
* Automate repeatable infrastructure deployments.
* Maintain consistent network naming conventions.
* Test network changes before production rollout.
* Review resource dependencies before deleting networking components.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Amazon VPC?
2. Why is VPC important in AWS?
3. Can a VPC span multiple AWS Regions?
4. What is the relationship between a VPC and an Availability Zone?
5. What is a subnet?
6. What is CIDR notation?
7. How many IPv4 addresses exist in a `/24` CIDR block?
8. How many IPv4 addresses does AWS reserve in each IPv4 subnet?
9. What is the difference between a default VPC and a custom VPC?
10. What is the purpose of a route table?
11. What is the purpose of an internet gateway?
12. What is the difference between a security group and a network ACL?
13. What is VPC Flow Logs?
14. What is the purpose of Reachability Analyzer?
15. Why should database resources generally use private subnets?
16. What is dual-stack networking?
17. What is a DHCP option set?
18. Why should overlapping CIDR ranges be avoided?
19. What is a three-tier VPC architecture?
20. Which AWS tools can help troubleshoot VPC connectivity?

### 🖆 Practical Knowledge Check

Design an AWS VPC for a production web application with the following requirements:

* One AWS Region.
* Two Availability Zones.
* Public application load balancers.
* Private application servers.
* Private database servers.
* Controlled outbound internet access.
* Restricted administrative access.
* Network traffic monitoring.

Explain:

* VPC CIDR selection.
* Subnet allocation.
* Route table configuration.
* Internet gateway placement.
* NAT gateway requirements.
* Security group relationships.
* Network ACL considerations.
* Monitoring and troubleshooting tools.

# 🗁 Summary

Amazon VPC provides the logical networking foundation for AWS infrastructure.

Key concepts:

* A VPC is a logically isolated network within an AWS Region.
* A VPC can contain subnets across multiple Availability Zones.
* CIDR defines the network address range.
* IPv4 and IPv6 are supported.
* Default VPCs provide an initial networking environment.
* Custom VPCs provide control over network architecture.
* Route tables determine traffic destinations.
* Internet gateways provide internet connectivity for eligible resources.
* Security groups and network ACLs control network traffic.
* VPC Flow Logs provide network traffic metadata.
* Reachability Analyzer helps investigate network paths.

A well-designed VPC provides the foundation for secure, scalable, and highly available AWS applications.

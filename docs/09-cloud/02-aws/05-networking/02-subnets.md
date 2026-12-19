# Amazon VPC Subnets

A subnet is a logical subdivision of an Amazon Virtual Private Cloud (VPC) that provides a dedicated range of IP addresses for AWS resources.

Subnets allow administrators to organize resources into separate network segments based on application roles, security requirements, and connectivity needs.

For example, a production application may use:

* Public subnets for internet-facing load balancers.
* Private application subnets for application servers.
* Private database subnets for database instances.

Subnets are fundamental to AWS network architecture because they provide network segmentation, availability-zone placement, and routing boundaries.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What AWS subnets are and how they work.
* The relationship between VPCs, subnets, and Availability Zones.
* Public, private, and isolated subnet architectures.
* IPv4 and IPv6 subnet addressing.
* CIDR allocation and subnet planning.
* Route table associations.
* Subnet-level network configuration.
* How to create and manage subnets using AWS Console and CLI.
* Subnet security and troubleshooting.

# 🗁 Subnet Fundamentals

### 🖆 What Is a Subnet?

A subnet is a range of IP addresses within a VPC.

Each subnet belongs to one Availability Zone and uses a CIDR block that must fall within the VPC's associated address range.

Example:

```text
VPC: 10.0.0.0/16

Subnet A: 10.0.1.0/24
Subnet B: 10.0.2.0/24
Subnet C: 10.0.3.0/24
```

Each subnet represents a separate address range within the VPC.

```mermaid
flowchart TD
    A[VPC 10.0.0.0/16] --> B[Subnet A 10.0.1.0/24]
    A --> C[Subnet B 10.0.2.0/24]
    A --> D[Subnet C 10.0.3.0/24]
```

### 🖆 Why Use Subnets?

Subnets help organize and control AWS resources.

Important benefits include:

* **Network segmentation:** Separate application tiers and workloads.
* **Security:** Apply different network ACLs and route configurations.
* **Availability:** Deploy resources across multiple Availability Zones.
* **Routing control:** Associate subnets with appropriate route tables.
* **IP management:** Allocate address ranges to different workloads.
* **Architecture organization:** Separate public-facing and internal resources.

### 🖆 VPC and Subnet Relationship

A VPC can contain multiple subnets.

However, each subnet belongs to exactly one Availability Zone.

```mermaid
flowchart TD
    A[AWS Region] --> B[VPC]
    B --> C[Availability Zone A]
    B --> D[Availability Zone B]
    C --> E[Public Subnet A]
    C --> F[Private Subnet A]
    D --> G[Public Subnet B]
    D --> H[Private Subnet B]
```

A subnet cannot span multiple Availability Zones.

To distribute an application across Availability Zones, create separate subnets in each required zone.

# 🗁 Subnet Types

### 🖆 Public Subnet

A public subnet is a subnet whose associated route table contains a route to an Internet Gateway for internet-bound traffic.

Typical public subnet resources include:

* Internet-facing Application Load Balancers.
* Internet-facing Network Load Balancers.
* Bastion hosts.
* Public-facing proxy servers.
* Other resources that require direct internet connectivity.

Example route table:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

For an IPv6-enabled public subnet, an internet-bound route may also use:

```text
Destination       Target
::/0              igw-xxxxxxxx
```

A route to an Internet Gateway does not automatically make every resource publicly accessible.

For IPv4 internet connectivity, an instance generally needs a public IPv4 address or Elastic IP, along with appropriate routing and security permissions.

For IPv6 internet connectivity, the resource needs a suitable IPv6 address and permitted network traffic.

### 🖆 Private Subnet

A private subnet does not have a direct route to an Internet Gateway for internet access.

Private subnets commonly contain:

* Application servers.
* Internal APIs.
* Backend services.
* Internal load balancers.
* Database clients.
* Cache servers.

Example route table:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

The NAT Gateway allows eligible private IPv4 resources to initiate outbound internet connections without accepting unsolicited inbound internet connections through that NAT Gateway.

A private subnet may also have no default internet route at all.

### 🖆 Isolated Subnet

An isolated subnet has no route to an Internet Gateway or NAT Gateway for general internet access.

It is commonly used for resources that should communicate only with approved private network destinations.

Examples include:

* Sensitive database workloads.
* Internal data-processing systems.
* Restricted backend services.

Example route table:

```text
Destination       Target
10.0.0.0/16       local
```

An isolated subnet can still communicate with resources inside the VPC through the local route and with other destinations through explicitly configured private connectivity.

### 🖆 Public vs Private vs Isolated Subnets

| Feature | Public | Private | Isolated |
|---|---|---|---|
| Internet Gateway route | Yes | No direct IGW route | No |
| NAT Gateway route | Optional | Common for IPv4 egress | No general NAT route |
| Public IPv4 addressing | Common for eligible resources | Usually disabled | Usually disabled |
| Internet-facing resources | Suitable | Not directly exposed | Not suitable |
| Database workloads | Generally avoided | Common | Suitable for strict isolation |
| Outbound internet access | Direct when configured | Through NAT or other egress architecture | No general internet egress |

The subnet's routing configuration determines its classification. Names such as `public-subnet` or `private-subnet` do not themselves change network behavior.

# 🗁 Subnet CIDR Planning

### 🖆 CIDR Notation

CIDR defines the IP address range assigned to a subnet.

Example:

```text
10.0.1.0/24
```

The `/24` prefix means the first 24 bits identify the network.

The remaining 8 bits provide 256 IPv4 addresses.

### 🖆 AWS IPv4 Address Reservations

AWS reserves five IPv4 addresses in every subnet.

For an IPv4 subnet, these include:

* Network address.
* VPC router address.
* DNS address.
* Reserved for future use.
* Network broadcast address.

AWS does not support IPv4 broadcast within a VPC in the traditional network sense, but the corresponding address is still reserved.

Example:

```text
Subnet: 10.0.1.0/24

Total addresses:       256
AWS reserved:            5
Available addresses:   251
```

### 🖆 Common Subnet Sizes

| CIDR | Total IPv4 Addresses | AWS Available IPv4 Addresses |
|---|---:|---:|
| /16 | 65,536 | 65,531 |
| /20 | 4,096 | 4,091 |
| /21 | 2,048 | 2,043 |
| /22 | 1,024 | 1,019 |
| /23 | 512 | 507 |
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |

For standard IPv4 VPC subnets, AWS supports subnet sizes from `/16` through `/28`, subject to the VPC addressing configuration.

### 🖆 Subnet CIDR Allocation Example

Suppose a VPC uses:

```text
VPC CIDR: 10.0.0.0/16
```

A subnet plan could be:

```text
10.0.1.0/24   Public Subnet AZ-A
10.0.2.0/24   Private App Subnet AZ-A
10.0.3.0/24   Private Database Subnet AZ-A

10.0.11.0/24  Public Subnet AZ-B
10.0.12.0/24  Private App Subnet AZ-B
10.0.13.0/24  Private Database Subnet AZ-B
```

These ranges do not overlap and fit inside the VPC CIDR.

### 🖆 Subnet Planning Best Practices

* Avoid overlapping subnet CIDR ranges.
* Reserve address space for future expansion.
* Allocate enough addresses for expected workloads.
* Consider AWS-reserved IPv4 addresses.
* Plan subnets across multiple Availability Zones.
* Keep public, application, and database workloads separated.
* Coordinate VPC CIDRs with on-premises and other VPC networks.

# 🗁 IPv6 Subnets

### 🖆 IPv6 Address Allocation

AWS supports IPv6 addressing for VPCs and subnets.

IPv6 address ranges are substantially larger than IPv4 ranges.

An IPv6-enabled subnet commonly receives a `/64` IPv6 CIDR block.

Example:

```text
VPC IPv6 CIDR:     2001:db8:1234:1000::/56
Subnet IPv6 CIDR:  2001:db8:1234:1000::/64
```

The example uses documentation-only IPv6 address space.

### 🖆 IPv6 Subnet Configuration

IPv6 can be configured alongside IPv4 or in supported IPv6-only architectures.

A subnet may be:

* IPv4-only.
* Dual-stack.
* IPv6-only, where supported by the selected services and configuration.

For dual-stack networking, resources can communicate using both address families.

### 🖆 IPv6 Internet Connectivity

An Internet Gateway can support IPv6 internet connectivity for appropriately configured resources.

A typical IPv6 public subnet route is:

```text
Destination       Target
2001:db8:1234:1000::/56  local
::/0                      igw-xxxxxxxx
```

Unlike IPv4, AWS does not perform NAT for ordinary IPv6 Internet Gateway routing.

For private IPv6 outbound connectivity, AWS provides egress-only internet gateways.

# 🗁 Availability Zone Design

### 🖆 Subnets Across Availability Zones

Subnets are created in individual Availability Zones.

For high availability, create equivalent subnets in multiple Availability Zones.

Example:

```text
VPC: 10.0.0.0/16

Availability Zone A:
  Public:   10.0.1.0/24
  Private:  10.0.2.0/24
  Database: 10.0.3.0/24

Availability Zone B:
  Public:   10.0.11.0/24
  Private:  10.0.12.0/24
  Database: 10.0.13.0/24
```

### 🖆 Multi-AZ Application Architecture

```mermaid
flowchart TD
    A[Internet] --> B[Internet Gateway]
    B --> C[VPC]
    C --> D[Availability Zone A]
    C --> E[Availability Zone B]
    D --> F[Public Subnet A]
    E --> G[Public Subnet B]
    D --> H[Private App Subnet A]
    E --> I[Private App Subnet B]
    F --> J[Application Load Balancer]
    G --> J
    J --> K[Application Instance A]
    J --> L[Application Instance B]
```

This architecture allows traffic to reach application resources in multiple Availability Zones.

### 🖆 Availability Zone Selection

When designing a production VPC:

* Use multiple Availability Zones.
* Create equivalent subnet tiers in each zone.
* Distribute application resources across zones.
* Ensure routing and security configurations are consistent.
* Consider NAT Gateway placement and cross-zone traffic costs.
* Monitor available IP addresses in every subnet.

# 🗁 Subnet Route Table Associations

### 🖆 What Is a Route Table Association?

A subnet must be associated with a route table to determine how traffic is routed.

Each subnet is associated with exactly one route table at a time.

A route table can be associated with multiple subnets.

If a subnet is not explicitly associated with a custom route table, it uses the VPC's main route table.

### 🖆 Main Route Table

Every VPC has a main route table.

The main route table is the default route table association for subnets that do not have an explicit association with another route table.

You can modify the main route table or explicitly associate subnets with custom route tables.

For production architectures, explicit associations make routing intent easier to understand and manage.

### 🖆 Public Subnet Route Table

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

This configuration provides a route to the Internet Gateway for IPv4 destinations outside the VPC.

### 🖆 Private Subnet Route Table

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

This configuration directs external IPv4 traffic through a NAT Gateway.

### 🖆 Isolated Subnet Route Table

Example:

```text
Destination       Target
10.0.0.0/16       local
```

Only VPC-local destinations are reachable through the routes shown.

Additional private routes may be configured when required.

# 🗁 Subnet Settings

### 🖆 Auto-Assign Public IPv4 Address

A subnet can be configured to automatically assign public IPv4 addresses to eligible EC2 instances launched into it.

This setting can be enabled or disabled.

Example AWS CLI command:

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0123456789abcdef0 \
  --map-public-ip-on-launch
```

Disable automatic public IPv4 assignment:

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0123456789abcdef0 \
  --no-map-public-ip-on-launch
```

This setting does not itself make a subnet public or private. Routing and resource addressing must also be configured correctly.

### 🖆 Assign IPv6 Addresses on Launch

For IPv6-enabled subnets, AWS can automatically assign IPv6 addresses to eligible network interfaces when resources are launched.

The behavior depends on subnet and network interface configuration.

### 🖆 Enable Resource-Based DNS

Subnet and VPC DNS configuration affects how supported resources receive and resolve DNS names.

Review DNS settings when building architectures that depend on private DNS, service discovery, or dual-stack connectivity.

# 🗁 Creating Subnets

### 🖆 Prerequisites

Before creating a subnet, prepare:

* An existing VPC.
* A suitable IPv4 CIDR block.
* An Availability Zone.
* An optional IPv6 CIDR allocation.
* A route table design.
* A network security plan.

Ensure the subnet CIDR does not overlap with existing subnet ranges in the VPC.

### 🖆 Create a Subnet Using AWS Console

Follow these steps:

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Subnets.
4. Choose Create subnet.
5. Select the target VPC.
6. Enter a subnet name.
7. Select an Availability Zone.
8. Enter the IPv4 CIDR block.
9. Configure IPv6 settings if required.
10. Create the subnet.

Example configuration:

| Setting | Value |
|---|---|
| Name | public-subnet-a |
| VPC | production-vpc |
| Availability Zone | Availability Zone A |
| IPv4 CIDR | 10.0.1.0/24 |

Repeat the process for additional subnets.

### 🖆 Create a Subnet Using AWS CLI

Create an IPv4 subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-0123456789abcdef0 \
  --cidr-block 10.0.1.0/24 \
  --availability-zone ap-southeast-1a \
  --tag-specifications \
  'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-a}]'
```

The command returns a subnet ID.

Example:

```text
subnet-0123456789abcdef0
```

Use an Availability Zone that is available to your AWS account in the selected Region.

### 🖆 List Subnets

```bash
aws ec2 describe-subnets
```

List subnets belonging to a specific VPC:

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

### 🖆 Describe a Specific Subnet

```bash
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0
```

### 🖆 Modify Subnet Attributes

Enable automatic public IPv4 assignment:

```bash
aws ec2 modify-subnet-attribute \
  --subnet-id subnet-0123456789abcdef0 \
  --map-public-ip-on-launch
```

Subnet attributes can also be managed through the AWS Management Console.

### 🖆 Delete a Subnet

Before deleting a subnet:

1. Identify resources using the subnet.
2. Terminate or relocate dependent resources where appropriate.
3. Remove associated network interfaces where permitted.
4. Verify that no dependent resources prevent deletion.
5. Delete the subnet.

Example:

```bash
aws ec2 delete-subnet \
  --subnet-id subnet-0123456789abcdef0
```

A subnet cannot be deleted while resources or network interfaces still depend on it.

# 🗁 Subnet Security

### 🖆 Security Groups

Security groups control traffic at the resource network-interface level.

They are stateful, meaning return traffic for an allowed connection is automatically permitted.

Example application security group:

```text
Inbound:
TCP 80   From Load Balancer Security Group
TCP 443  From Load Balancer Security Group
```

Example database security group:

```text
Inbound:
TCP 5432 From Application Security Group
```

The source security group reference is preferable to broad network ranges when controlling communication between application tiers.

### 🖆 Network ACLs

Network ACLs provide stateless traffic filtering at the subnet boundary.

They support numbered inbound and outbound rules.

For example, a network ACL may allow:

```text
Inbound:
TCP 443 from approved network ranges

Outbound:
TCP ephemeral ports to approved destinations
```

Because network ACLs are stateless, both request and response traffic must be permitted.

### 🖆 Public Subnet Security

Public subnets should contain only resources that genuinely require public-facing network access.

Recommended practices:

* Use load balancers as public entry points.
* Avoid exposing application servers directly.
* Restrict administrative access.
* Use HTTPS for public application traffic.
* Review security group rules regularly.
* Monitor public-facing resources.

### 🖆 Private Subnet Security

Private subnets should contain internal application and data resources.

Recommended practices:

* Disable automatic public IPv4 assignment where not required.
* Allow only approved application traffic.
* Use private service endpoints where appropriate.
* Restrict outbound access.
* Separate database and application security groups.
* Monitor network access.

# 🗁 Subnet Monitoring and Troubleshooting

### 🖆 Available IP Address Monitoring

Subnet address capacity is important because AWS resources require available addresses.

A subnet with insufficient free addresses may prevent the creation of additional network interfaces or resources.

Monitor:

* Available IPv4 addresses.
* Available IPv6 addresses where relevant.
* Expected resource growth.
* Address consumption by network interfaces.

Plan subnet sizes before deploying large workloads.

### 🖆 VPC Flow Logs

VPC Flow Logs can collect traffic metadata for network interfaces, subnets, or VPCs.

They help investigate:

* Accepted traffic.
* Rejected traffic.
* Unexpected network communication.
* Application connectivity issues.
* Security group and network ACL behavior.

### 🖆 Common Subnet Problems

**Insufficient IP Addresses**

Possible causes:

* Subnet CIDR is too small.
* Many resources use network interfaces.
* AWS-reserved addresses reduce usable IPv4 capacity.
* Resources have not released their network interfaces.

Solutions:

1. Inspect available IPv4 addresses.
2. Identify resources consuming addresses.
3. Remove unused resources where appropriate.
4. Plan larger or additional subnets for future capacity.

**Instance Cannot Access the Internet**

Possible causes:

* Missing Internet Gateway route.
* Missing NAT Gateway route.
* Incorrect public IPv4 configuration.
* Incorrect security group rules.
* Network ACL restrictions.

Solutions:

1. Inspect the subnet route table.
2. Verify gateway configuration.
3. Check instance IP addressing.
4. Inspect security groups.
5. Review network ACL rules.

**Instance Cannot Communicate with Another Subnet**

Possible causes:

* Missing route.
* Incorrect VPC or subnet configuration.
* Security group restrictions.
* Network ACL restrictions.
* Overlapping network ranges in connected environments.

Solutions:

1. Check the destination IP.
2. Verify the local VPC route.
3. Inspect security groups.
4. Review network ACL rules.
5. Use Reachability Analyzer where supported.

**Subnet Cannot Be Deleted**

Possible causes:

* Running EC2 instances.
* Attached network interfaces.
* Load balancers.
* NAT Gateways.
* Other dependent AWS resources.

Solutions:

1. Inspect subnet network interfaces.
2. Identify dependent services.
3. Remove or relocate resources.
4. Retry subnet deletion.

### 🖆 Troubleshooting Workflow

```mermaid
flowchart TD
    A[Subnet Problem] --> B[Check Subnet Status]
    B --> C[Check CIDR and Available IPs]
    C --> D[Check Route Table]
    D --> E[Check Security Groups]
    E --> F[Check Network ACL]
    F --> G[Inspect Network Interfaces]
    G --> H[Review Flow Logs]
    H --> I[Resolve and Retest]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Create Public and Private Subnets

**Objective:** Create subnet segments inside a custom VPC.

Requirements:

```text
VPC: 10.0.0.0/16

Public Subnet A:  10.0.1.0/24
Private Subnet A: 10.0.2.0/24

Public Subnet B:  10.0.11.0/24
Private Subnet B: 10.0.12.0/24
```

Tasks:

1. Create the VPC.
2. Create the four subnets.
3. Assign subnets to two Availability Zones.
4. Configure names and tags.
5. Verify the subnet CIDR ranges.
6. Inspect available IPv4 addresses.

**Expected Result:** Four subnets distributed across two Availability Zones.

### 🖆 Exercise: Configure Subnet Route Associations

**Objective:** Associate public and private subnets with appropriate route tables.

Tasks:

1. Create a public route table.
2. Add the VPC local route.
3. Add an Internet Gateway route.
4. Create a private route table.
5. Add the VPC local route.
6. Associate public subnets with the public route table.
7. Associate private subnets with the private route table.
8. Verify the associations.

**Expected Result:** Public and private subnets use separate route tables.

### 🖆 Exercise: Configure Automatic Public IPv4 Assignment

**Objective:** Understand automatic public IP assignment.

Tasks:

1. Select a test public subnet.
2. Enable automatic public IPv4 assignment.
3. Launch an eligible EC2 instance.
4. Verify its public IPv4 address.
5. Disable automatic public IPv4 assignment.
6. Launch another test instance.
7. Compare the results.

**Expected Result:** You understand how subnet public IPv4 assignment affects EC2 launch behavior.

### 🖆 Exercise: Build a Multi-AZ Subnet Architecture

**Objective:** Design subnet segmentation for a production application.

Requirements:

* Two Availability Zones.
* Public subnets.
* Private application subnets.
* Private database subnets.
* Separate route tables where appropriate.
* Suitable network security controls.

**Expected Result:** A documented multi-AZ subnet architecture.

### 🖆 Exercise: Inspect Subnets Using AWS CLI

**Objective:** Practice subnet management through the CLI.

Commands:

```bash
aws ec2 describe-subnets

aws ec2 describe-route-tables

aws ec2 describe-network-acls

aws ec2 describe-network-interfaces
```

Tasks:

1. List all subnets.
2. Identify subnet CIDR ranges.
3. Identify Availability Zones.
4. Review route table associations.
5. Inspect network ACL associations.
6. Identify available IPv4 addresses.

**Expected Result:** You can inspect subnet configuration and identify basic network dependencies.

# 🗁 Best Practices

### 🖆 Network Design

* Create subnets according to application tiers.
* Distribute production resources across multiple Availability Zones.
* Plan CIDR ranges carefully.
* Reserve sufficient address capacity.
* Avoid overlapping subnet ranges.
* Use consistent naming and tagging conventions.
* Keep public and private resources separated.

### 🖆 Security

* Use public subnets only when required.
* Place internal application and database resources in private subnets.
* Restrict security group rules.
* Configure network ACLs according to subnet requirements.
* Avoid unnecessary public IP assignments.
* Monitor network traffic.
* Review access policies regularly.

### 🖆 Operations

* Monitor available subnet addresses.
* Document subnet allocations.
* Use Infrastructure as Code for repeatable deployments.
* Review route table associations.
* Test connectivity after network changes.
* Plan subnet expansion before address exhaustion.
* Maintain consistent configurations across Availability Zones.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an AWS subnet?
2. Can a subnet span multiple Availability Zones?
3. What is the relationship between a VPC and a subnet?
4. What is a public subnet?
5. What is a private subnet?
6. What is an isolated subnet?
7. What determines whether a subnet is public or private?
8. What is CIDR notation?
9. How many IPv4 addresses are available in an AWS `/24` subnet?
10. Which five IPv4 addresses does AWS reserve in each subnet?
11. Why should subnet CIDR ranges not overlap?
12. What is a subnet route table association?
13. What happens when a subnet has no explicit route table association?
14. What is automatic public IPv4 assignment?
15. What is the difference between security groups and network ACLs?
16. Why are subnets distributed across multiple Availability Zones?
17. How does IPv6 addressing differ from IPv4 subnet addressing in AWS?
18. Why is available subnet IP capacity important?
19. Which AWS tools can help investigate subnet connectivity?
20. What resources can prevent a subnet from being deleted?

### 🖆 Practical Knowledge Check

Design a subnet architecture for a production web application.

Requirements:

* One VPC with CIDR `10.0.0.0/16`.
* Two Availability Zones.
* Public subnets for load balancers.
* Private subnets for application servers.
* Isolated subnets for sensitive database workloads.
* Sufficient IP address capacity.
* Appropriate route table associations.
* Network security controls.

Explain:

* Your subnet CIDR allocation.
* Why each subnet belongs to its selected Availability Zone.
* How public and private routing differ.
* How application servers access the database.
* How private application servers access required external services.
* How you would monitor subnet address capacity.

# 🗁 Summary

AWS subnets divide a VPC into smaller network segments.

Key concepts:

* Each subnet belongs to one Availability Zone.
* Subnet CIDR ranges must fit within the VPC address space.
* AWS reserves five IPv4 addresses in every IPv4 subnet.
* Public subnets use an Internet Gateway route for internet-bound traffic.
* Private subnets can use NAT Gateways for outbound IPv4 internet connectivity.
* Isolated subnets have no general internet route.
* Each subnet is associated with one route table.
* Security groups and network ACLs provide complementary network security controls.
* IPv6 subnets commonly use `/64` address ranges.
* Multi-AZ subnet architectures improve application availability.

Proper subnet planning provides the foundation for secure network segmentation, reliable routing, and scalable AWS infrastructure.

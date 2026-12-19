# AWS Internet Gateway

An Internet Gateway (IGW) is a horizontally scaled, redundant, and highly available VPC component that enables communication between resources in an Amazon Virtual Private Cloud (VPC) and the public internet.

An Internet Gateway performs two important functions:

* Provides a target for routes that direct internet-bound traffic from a VPC.
* Performs IPv4 address translation between a public IPv4 address and an instance's private IPv4 address.

For IPv6, addresses are globally unique, so an Internet Gateway provides connectivity without IPv4-style address translation.

An Internet Gateway is a fundamental component of public subnet architecture in AWS.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What an Internet Gateway is.
* How an Internet Gateway works.
* How to attach and detach an Internet Gateway.
* How route tables use Internet Gateways.
* How IPv4 and IPv6 internet connectivity works.
* How public IP addresses and Elastic IP addresses are used.
* How to configure an Internet Gateway using AWS Console and CLI.
* How to troubleshoot Internet Gateway connectivity.
* Internet Gateway security and architectural best practices.

# 🗁 Internet Gateway Fundamentals

### 🖆 What Is an Internet Gateway?

An Internet Gateway is a VPC-level networking component that allows communication between a VPC and the internet.

An Internet Gateway must be attached to a VPC before it can be used as a route target.

Example:

```text
VPC: 10.0.0.0/16

Internet Gateway:
igw-0123456789abcdef0
```

A route table can then direct internet-bound IPv4 traffic to the Internet Gateway:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-0123456789abcdef0
```

### 🖆 Internet Gateway Characteristics

| Feature | Description |
|---|---|
| Scope | VPC-level resource |
| Availability | Horizontally scaled and redundant |
| Attachment | Attached to one VPC |
| Routing | Used as a route table target |
| IPv4 | Supports public IPv4 connectivity with address translation |
| IPv6 | Supports internet connectivity without IPv4-style NAT |
| Cost | No separate hourly charge for an Internet Gateway |
| Dependency | Requires appropriate route table configuration |

### 🖆 Internet Gateway Architecture

```mermaid
flowchart TD
    A[Internet] <--> B[Internet Gateway]
    B <--> C[VPC]
    C --> D[Public Subnet]
    D --> E[EC2 Instance]
    C --> F[Private Subnet]
```

An Internet Gateway is attached to the VPC, not directly to an individual subnet or EC2 instance.

Route tables determine which subnet traffic is directed through it.

# 🗁 How an Internet Gateway Works

### 🖆 IPv4 Communication

An EC2 instance normally uses a private IPv4 address inside a VPC.

For direct IPv4 internet communication, the instance generally needs a public IPv4 address or Elastic IP address.

The Internet Gateway performs one-to-one address translation between the instance's private IPv4 address and its associated public IPv4 address for internet communication.

Example:

```text
Private IPv4: 10.0.1.10
Public IPv4:  203.0.113.10
```

When the instance communicates with an internet destination:

1. The instance sends traffic using its private IPv4 address.
2. The subnet route table matches the destination.
3. The route table forwards the traffic to the Internet Gateway.
4. The Internet Gateway translates the private address to the associated public address.
5. The traffic travels to the internet.
6. Return traffic is translated back and delivered to the instance if routing and security controls permit it.

### 🖆 IPv4 Traffic Flow

```mermaid
sequenceDiagram
    participant EC2 as EC2 Instance
    participant RT as Route Table
    participant IGW as Internet Gateway
    participant NET as Internet

    EC2->>RT: Send packet to internet
    RT->>IGW: Match 0.0.0.0/0
    IGW->>NET: Translate private IPv4 to public IPv4
    NET-->>IGW: Return packet
    IGW-->>EC2: Translate public IPv4 to private IPv4
```

### 🖆 IPv6 Communication

IPv6 uses globally unique addresses rather than requiring public IPv4 address translation.

An IPv6-enabled EC2 instance can communicate through an Internet Gateway when:

* The VPC has an IPv6 CIDR block.
* The subnet has IPv6 addressing configured.
* The instance has an IPv6 address.
* The route table has an appropriate IPv6 route.
* Security controls permit the traffic.

Example route:

```text
Destination       Target
10.0.0.0/16       local
2001:db8:1234::/56 local
::/0              igw-0123456789abcdef0
```

### 🖆 IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Addressing | Private and public IPv4 | Globally unique IPv6 |
| Translation | Internet Gateway performs public IPv4 translation | No IPv4-style translation |
| Default route | `0.0.0.0/0` | `::/0` |
| Instance address | Public IPv4 or Elastic IP generally required | Publicly routable IPv6 address |
| Internet Gateway | Required for direct internet routing | Required for direct internet routing |

# 🗁 Internet Gateway and Public Subnets

### 🖆 What Makes a Subnet Public?

A subnet is considered public when its associated route table contains a route to an Internet Gateway for the relevant IP address family.

For IPv4:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

For IPv6:

```text
Destination       Target
2001:db8:1234::/56 local
::/0               igw-xxxxxxxx
```

A subnet can have an IPv4 public route, an IPv6 public route, or both.

### 🖆 Public Subnet Architecture

```mermaid
flowchart TD
    A[Internet] <--> B[Internet Gateway]
    B <--> C[VPC]
    C --> D[Public Route Table]
    D --> E[Public Subnet]
    E --> F[EC2 Instance]
    F --> G[Public IPv4 or IPv6 Address]
```

### 🖆 Requirements for Public IPv4 Access

An Internet Gateway route alone does not make an EC2 instance internet-accessible.

The following conditions must be satisfied:

* The Internet Gateway is attached to the VPC.
* The subnet uses a route table with an Internet Gateway route.
* The instance has a public IPv4 address or Elastic IP.
* The security group permits the required traffic.
* Network ACL rules permit the traffic and its return path.
* The destination service is reachable.

### 🖆 Public IP Address Assignment

An EC2 instance can receive a public IPv4 address through automatic public IP assignment when launched into a subnet configured for it.

Alternatively, an Elastic IP can be allocated and associated with an instance or supported network interface.

Example:

```text
Private IPv4: 10.0.1.10
Public IPv4:  203.0.113.10
```

The private IPv4 address remains the instance's internal VPC address.

The Internet Gateway handles the public-to-private IPv4 translation for internet communication.

# 🗁 Internet Gateway and Private Subnets

### 🖆 Can a Private Subnet Use an Internet Gateway?

A private subnet normally does not have a direct default route to an Internet Gateway.

Instead, it can use a NAT Gateway deployed in a public subnet for outbound IPv4 internet access.

Example:

```text
Private Route Table:
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

The NAT Gateway's public subnet has a route to the Internet Gateway.

### 🖆 Private Subnet Internet Access

```mermaid
flowchart TD
    A[Private EC2 Instance] --> B[Private Route Table]
    B --> C[NAT Gateway]
    C --> D[Public Subnet]
    D --> E[Public Route Table]
    E --> F[Internet Gateway]
    F --> G[Internet]
```

The Internet Gateway provides internet connectivity to the NAT Gateway, while the NAT Gateway provides outbound IPv4 connectivity for private instances.

# 🗁 Creating an Internet Gateway

### 🖆 Prerequisites

Before creating an Internet Gateway, prepare:

* An existing VPC.
* A public subnet.
* A route table for the public subnet.
* An EC2 instance or another resource if you plan to test connectivity.
* Appropriate security group and network ACL rules.

### 🖆 Create an Internet Gateway Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Internet gateways.
4. Choose Create internet gateway.
5. Enter a name tag.
6. Choose Create internet gateway.
7. Select the newly created Internet Gateway.
8. Open the Actions menu.
9. Select Attach to a VPC.
10. Select the target VPC.
11. Confirm the attachment.

The Internet Gateway is now attached to the VPC.

### 🖆 Create an Internet Gateway Using AWS CLI

Create an Internet Gateway:

```bash
aws ec2 create-internet-gateway
```

The response includes an Internet Gateway ID.

Example:

```text
igw-0123456789abcdef0
```

### 🖆 Add a Name Tag

```bash
aws ec2 create-tags \
  --resources igw-0123456789abcdef0 \
  --tags Key=Name,Value=production-igw
```

### 🖆 Attach an Internet Gateway to a VPC

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-0123456789abcdef0 \
  --vpc-id vpc-0123456789abcdef0
```

### 🖆 Verify Internet Gateway Attachment

```bash
aws ec2 describe-internet-gateways \
  --internet-gateway-ids igw-0123456789abcdef0
```

Check the attachment information in the response.

# 🗁 Configuring Route Tables for an Internet Gateway

### 🖆 Add an IPv4 Default Route

```bash
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0123456789abcdef0
```

This route sends matching IPv4 traffic through the Internet Gateway.

### 🖆 Add an IPv6 Default Route

```bash
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-ipv6-cidr-block ::/0 \
  --gateway-id igw-0123456789abcdef0
```

The VPC and subnet must have appropriate IPv6 configuration.

### 🖆 Inspect Route Table Configuration

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

Verify:

* The Internet Gateway route exists.
* The route state is active.
* The route table belongs to the intended VPC.
* The intended subnet is associated with the route table.

# 🗁 Internet Gateway Management

### 🖆 List Internet Gateways

```bash
aws ec2 describe-internet-gateways
```

### 🖆 Find Internet Gateways Attached to a VPC

```bash
aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values=vpc-0123456789abcdef0
```

### 🖆 Detach an Internet Gateway

```bash
aws ec2 detach-internet-gateway \
  --internet-gateway-id igw-0123456789abcdef0 \
  --vpc-id vpc-0123456789abcdef0
```

An Internet Gateway must be detached before it can be deleted.

### 🖆 Delete an Internet Gateway

```bash
aws ec2 delete-internet-gateway \
  --internet-gateway-id igw-0123456789abcdef0
```

The Internet Gateway must not be attached to a VPC.

Remove or update routes that depend on the Internet Gateway before completing network cleanup.

# 🗁 Internet Gateway Security

### 🖆 Internet Gateway Is Not a Firewall

An Internet Gateway provides network connectivity. It does not replace security groups or network ACLs.

AWS networking security uses multiple layers:

| Component | Responsibility |
|---|---|
| Internet Gateway | Connects VPC networking to the internet |
| Route table | Determines network paths |
| Security group | Controls allowed inbound and outbound traffic for network interfaces |
| Network ACL | Controls inbound and outbound subnet traffic |
| AWS Network Firewall | Provides managed network traffic inspection and filtering |

### 🖆 Security Group Configuration

For example, an EC2 web server may allow:

```text
Inbound:
TCP 80   0.0.0.0/0
TCP 443  0.0.0.0/0

Outbound:
Required application destinations
```

Administrative access should be restricted to trusted source addresses or managed access paths.

### 🖆 Network ACL Configuration

Network ACLs are stateless.

This means return traffic must be explicitly permitted by the applicable inbound and outbound rules.

For example, a web server network ACL must allow:

* Inbound HTTP or HTTPS traffic.
* Outbound response traffic.
* Required ephemeral ports for return connections.

### 🖆 Security Best Practices

* Expose only resources that require public access.
* Keep databases in private or isolated subnets.
* Restrict administrative access.
* Avoid unnecessary inbound rules.
* Review network ACL rules.
* Use private connectivity for internal services where appropriate.
* Monitor network traffic using VPC Flow Logs.
* Regularly review public IP assignments.

# 🗁 Internet Gateway Troubleshooting

### 🖆 Common Connectivity Problems

**Internet Gateway Is Not Attached**

Symptoms:

* Internet traffic cannot reach the intended gateway.
* The route cannot become operational.

Solution:

1. Inspect Internet Gateway attachment.
2. Verify the target VPC.
3. Attach the Internet Gateway if necessary.

**Missing Internet Gateway Route**

Symptoms:

* Public subnet instances cannot reach the internet.
* The route table has no applicable default route.

Solution:

1. Inspect the subnet's route table.
2. Add `0.0.0.0/0` for IPv4 if required.
3. Add `::/0` for IPv6 if required.
4. Verify the route state.

**Instance Has No Public IPv4 Address**

Symptoms:

* The route table points to an Internet Gateway.
* The instance still cannot communicate directly with the IPv4 internet.

Solution:

1. Inspect the instance's network interface.
2. Check public IPv4 address assignment.
3. Associate an Elastic IP if appropriate.
4. Test connectivity again.

**Security Group Blocks Traffic**

Symptoms:

* The route is correct.
* The instance cannot receive the required inbound connections.

Solution:

1. Inspect inbound security group rules.
2. Verify source CIDRs and protocols.
3. Check outbound rules.
4. Test the application port.

**Network ACL Blocks Traffic**

Symptoms:

* Some traffic is blocked despite correct route configuration.
* Connections may fail because return traffic is not permitted.

Solution:

1. Inspect inbound network ACL rules.
2. Inspect outbound network ACL rules.
3. Verify ephemeral port handling.
4. Check rule order and rule numbers.

**IPv6 Connectivity Failure**

Symptoms:

* IPv4 internet access works.
* IPv6 connectivity fails.

Solution:

1. Verify VPC IPv6 CIDR association.
2. Verify subnet IPv6 configuration.
3. Verify the instance has an IPv6 address.
4. Inspect the `::/0` route.
5. Check IPv6 security group and network ACL rules.

### 🖆 Troubleshooting Commands

Inspect Internet Gateways:

```bash
aws ec2 describe-internet-gateways
```

Inspect VPC route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect an EC2 instance:

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0
```

Inspect network interfaces:

```bash
aws ec2 describe-network-interfaces \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0
```

Inspect security groups:

```bash
aws ec2 describe-security-groups
```

# 🗁 Internet Gateway vs NAT Gateway

### 🖆 Key Differences

| Feature | Internet Gateway | NAT Gateway |
|---|---|---|
| Primary purpose | Direct VPC internet connectivity | Outbound internet connectivity for private IPv4 resources |
| Deployment | Attached to a VPC | Deployed in a subnet |
| Route target | Public route table | Private route table |
| Public IPv4 translation | Yes, for associated public IPv4 addresses | Yes, for outbound IPv4 traffic |
| Unsolicited inbound access | Possible when addressing and security controls permit | Not supported for new inbound connections |
| Typical use | Public subnet | Private subnet |

### 🖆 Combined Architecture

```mermaid
flowchart TD
    A[Internet] <--> B[Internet Gateway]
    B <--> C[Public Subnet]
    C --> D[Public EC2 Instance]
    C --> E[NAT Gateway]
    E --> F[Private Subnet]
    F --> G[Private EC2 Instance]
```

The Internet Gateway and NAT Gateway serve different purposes but commonly work together in a VPC architecture.

# 🗁 Best Practices

### 🖆 Architecture

* Use one Internet Gateway per VPC when direct internet connectivity is required.
* Keep public resources in dedicated public subnets.
* Use private subnets for application servers that do not need direct inbound internet access.
* Place databases in private or isolated subnets.
* Use NAT Gateways for private IPv4 outbound connectivity.
* Plan IPv6 routing independently from IPv4 routing.
* Avoid unnecessary public IP assignments.

### 🖆 Availability

* Internet Gateways are horizontally scaled and redundant.
* Design other network dependencies for high availability.
* Deploy NAT Gateways according to Availability Zone requirements.
* Avoid creating unnecessary dependencies on a single network appliance.
* Test connectivity during failover and recovery exercises.

### 🖆 Security

* Restrict inbound traffic.
* Avoid exposing administrative ports publicly.
* Use security groups and network ACLs appropriately.
* Monitor public-facing resources.
* Prefer private endpoints for supported AWS service connectivity.
* Review public IP assignments regularly.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an Internet Gateway

**Objective:** Attach an Internet Gateway to a VPC.

Tasks:

1. Create a VPC.
2. Create an Internet Gateway.
3. Attach the Internet Gateway to the VPC.
4. Verify the attachment.
5. Add a name tag.
6. Inspect the Internet Gateway using AWS CLI.

**Expected Result:** The Internet Gateway is attached to the intended VPC.

### 🖆 Exercise: Configure Public Internet Access

**Objective:** Enable internet connectivity for an EC2 instance.

Tasks:

1. Create a public subnet.
2. Create a custom route table.
3. Add a local VPC route.
4. Add an IPv4 default route to the Internet Gateway.
5. Associate the public subnet.
6. Launch an EC2 instance with public IPv4 addressing.
7. Configure security group rules.
8. Test outbound internet connectivity.

**Expected Result:** The EC2 instance can access the internet.

### 🖆 Exercise: Configure IPv6 Connectivity

**Objective:** Enable IPv6 internet access.

Tasks:

1. Associate an IPv6 CIDR block with the VPC.
2. Assign an IPv6 CIDR block to a subnet.
3. Enable IPv6 addressing for an EC2 instance.
4. Add an IPv6 default route to the Internet Gateway.
5. Configure IPv6 security group rules.
6. Test IPv6 connectivity.

**Expected Result:** The instance can communicate with reachable IPv6 destinations.

### 🖆 Exercise: Diagnose Internet Connectivity

**Objective:** Identify why an instance cannot access the internet.

Inspect:

1. Internet Gateway attachment.
2. Route table configuration.
3. Subnet association.
4. Public IP address.
5. Security group rules.
6. Network ACL rules.
7. Instance network configuration.

**Expected Result:** Identify the failed component and restore connectivity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an Internet Gateway?
2. Is an Internet Gateway attached to a subnet or a VPC?
3. What is the purpose of an Internet Gateway?
4. What route enables IPv4 internet connectivity?
5. What route enables IPv6 internet connectivity?
6. How does an Internet Gateway handle public IPv4 communication?
7. Does an EC2 instance automatically become internet-accessible when an Internet Gateway is attached?
8. Why does an IPv4 instance generally need a public IPv4 address for direct internet connectivity?
9. How does IPv6 communication differ from IPv4 communication?
10. What is the difference between an Internet Gateway and a NAT Gateway?
11. Can a private subnet use a NAT Gateway to reach the internet?
12. Does an Internet Gateway act as a firewall?
13. What happens if an Internet Gateway is detached?
14. How can you verify Internet Gateway attachment using AWS CLI?
15. Why must security groups and network ACLs be configured?
16. What is the role of a public subnet route table?
17. Can a VPC have multiple Internet Gateways attached simultaneously?
18. Why should database instances generally avoid direct public internet exposure?

### 🖆 Practical Knowledge Check

Design a VPC with the following requirements:

```text
VPC:
10.0.0.0/16

Public Subnet:
10.0.1.0/24

Private Subnet:
10.0.2.0/24

Database Subnet:
10.0.3.0/24
```

Requirements:

* Deploy an Internet Gateway.
* Configure a public route table.
* Configure a private route table.
* Deploy a NAT Gateway in the public subnet.
* Configure outbound IPv4 connectivity for the private subnet.
* Keep the database subnet isolated from general internet access.
* Configure suitable security groups and network ACLs.

Explain how traffic moves between the internet, public resources, private application servers, and database resources.

# 🗁 Summary

An Internet Gateway enables communication between an Amazon VPC and the public internet.

Key concepts:

* An Internet Gateway is attached to a VPC.
* It is horizontally scaled and redundant.
* Route tables use it as a target for internet-bound traffic.
* IPv4 public internet communication uses public IPv4 address translation.
* IPv6 communication does not require IPv4-style address translation.
* A public subnet needs an appropriate Internet Gateway route.
* An EC2 instance generally needs a public IPv4 address for direct IPv4 internet connectivity.
* Security groups and network ACLs control traffic authorization.
* Private subnets commonly use NAT Gateways for outbound IPv4 internet access.
* An Internet Gateway is not a firewall.

Understanding Internet Gateways is essential for designing public-facing AWS workloads and controlling how VPC resources communicate with external networks.

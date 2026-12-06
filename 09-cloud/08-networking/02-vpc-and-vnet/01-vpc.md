# Amazon Virtual Private Cloud (VPC)

Amazon Virtual Private Cloud (VPC) is an isolated virtual network in AWS where you can launch and manage cloud resources.

A VPC provides control over IP addressing, subnets, routing, network gateways, and traffic filtering. It forms the networking foundation for AWS resources such as EC2 instances, RDS databases, load balancers, and container workloads.

A VPC allows organizations to build private network environments in AWS while controlling how resources communicate with each other, the internet, on-premises infrastructure, and other VPCs.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Amazon VPC architecture.
* Create and configure a VPC.
* Understand VPC CIDR blocks and IP addressing.
* Configure subnets and availability zones.
* Understand route tables and gateway associations.
* Explain internet gateways and NAT gateways.
* Understand security groups and network ACLs.
* Configure VPC endpoints.
* Understand VPC peering and transit connectivity.
* Troubleshoot common VPC connectivity problems.

# 🗁 What Is Amazon VPC?

Amazon VPC is a logically isolated virtual network dedicated to an AWS account and deployed in a selected AWS Region.

Within a VPC, you can configure:

* IPv4 and IPv6 address ranges.
* Public and private subnets.
* Route tables.
* Internet gateways.
* NAT gateways.
* Security groups.
* Network access control lists.
* VPC endpoints.
* VPC peering connections.
* VPN and transit connectivity.

A VPC is a regional resource. Its subnets are associated with individual Availability Zones.

```mermaid id="h4p8zc"
flowchart TD
    AWS["AWS Region"] --> VPC["Amazon VPC"]
    VPC --> A["Availability Zone A"]
    VPC --> B["Availability Zone B"]
    A --> S1["Public Subnet"]
    A --> S2["Private Subnet"]
    B --> S3["Public Subnet"]
    B --> S4["Private Subnet"]
```

# 🗁 Amazon VPC Architecture

A typical AWS VPC contains multiple subnets distributed across availability zones.

```mermaid id="n6q4tm"
flowchart TD
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> VPC["Production VPC: 10.0.0.0/16"]
    VPC --> AZ1["Availability Zone A"]
    VPC --> AZ2["Availability Zone B"]
    AZ1 --> PUB1["Public Subnet"]
    AZ1 --> PRIV1["Private Application Subnet"]
    AZ2 --> PUB2["Public Subnet"]
    AZ2 --> PRIV2["Private Database Subnet"]
    PUB1 --> LB["Load Balancer"]
    PRIV1 --> APP["Application Servers"]
    PRIV2 --> DB["Database"]
```

The VPC provides the logical network boundary. Subnets organize resources within that boundary, while route tables and security controls determine permitted communication.

# 🗁 VPC CIDR Blocks

A VPC requires an IPv4 CIDR block when created.

Example:

```text
VPC CIDR: 10.0.0.0/16
```

This provides 65,536 IPv4 addresses in the mathematical address range.

AWS supports IPv4 CIDR blocks with prefix lengths from `/16` through `/28` for VPC primary IPv4 CIDR blocks.

Additional IPv4 CIDR blocks can be associated with a VPC subject to AWS constraints.

Example address plan:

| Network | CIDR |
|---|---|
| VPC | `10.0.0.0/16` |
| Public subnet A | `10.0.1.0/24` |
| Public subnet B | `10.0.2.0/24` |
| Application subnet A | `10.0.11.0/24` |
| Application subnet B | `10.0.12.0/24` |
| Database subnet A | `10.0.21.0/24` |
| Database subnet B | `10.0.22.0/24` |

Plan CIDR ranges carefully to avoid overlap with:

* Other VPCs.
* On-premises networks.
* VPN-connected networks.
* Partner networks.
* Other cloud environments.

# 🗁 AWS Reserved IP Addresses

AWS reserves five IPv4 addresses in every subnet.

For example, in `10.0.1.0/24`:

| Address | Purpose |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | VPC router |
| `10.0.1.2` | DNS-related address |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Reserved broadcast address |

AWS does not support IPv4 broadcast within a VPC, but the final address is still reserved.

A `/24` subnet contains 256 total addresses, of which 251 are available for assignment under this reservation model.

# 🗁 Default VPC and Custom VPC

AWS creates a default VPC in supported Regions when the account is initialized.

**Default VPC**

A default VPC generally includes:

* A default IPv4 CIDR block.
* Default subnets in Availability Zones.
* An internet gateway.
* Main route table.
* Default security group.
* Default network ACL.
* Public IPv4 assignment behavior for default subnets.

It is useful for initial experimentation and simple deployments.

**Custom VPC**

A custom VPC allows administrators to define the network architecture explicitly.

Common configuration decisions include:

* Address ranges.
* Subnet distribution.
* Public and private network boundaries.
* Route tables.
* Internet and NAT gateways.
* Security policies.
* Private connectivity.

Production environments commonly use custom VPC designs to meet isolation, security, and operational requirements.

# 🗁 Creating a VPC Using AWS Console

You can create a VPC through the AWS Management Console.

**Steps**

1. Sign in to the AWS Management Console.
2. Open the VPC service.
3. Select **Your VPCs**.
4. Select **Create VPC**.
5. Choose **VPC only** when creating only the network.
6. Enter a name tag.
7. Enter an IPv4 CIDR block, such as `10.0.0.0/16`.
8. Select the tenancy option supported by your workload.
9. Configure IPv6 if required.
10. Create the VPC.

After creation, configure subnets, route tables, gateways, and security controls.

# 🗁 Creating a VPC Using AWS CLI

First, verify your AWS identity:

```bash
aws sts get-caller-identity
```

Create a VPC:

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications \
  'ResourceType=vpc,Tags=[{Key=Name,Value=production-vpc}]'
```

The response contains the VPC ID.

Example:

```json
{
  "Vpc": {
    "VpcId": "vpc-0123456789abcdef0",
    "CidrBlock": "10.0.0.0/16",
    "State": "pending"
  }
}
```

The example VPC ID is illustrative.

Store the actual VPC ID:

```bash
VPC_ID="vpc-0123456789abcdef0"
```

Wait for the VPC to become available:

```bash
aws ec2 wait vpc-available \
  --vpc-ids "$VPC_ID"
```

Describe the VPC:

```bash
aws ec2 describe-vpcs \
  --vpc-ids "$VPC_ID"
```

# 🗁 Creating Subnets in a VPC

A subnet divides a VPC address range into smaller network segments.

Each AWS subnet belongs to exactly one Availability Zone.

Create a subnet:

```bash
aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications \
  'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-a}]'
```

Create another subnet:

```bash
aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications \
  'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-b}]'
```

List subnets:

```bash
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query "Subnets[*].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone}"
```

# 🗁 DNS Support in VPC

Amazon VPC provides DNS-related attributes that influence name resolution and DNS hostnames.

Two important VPC attributes are:

**enableDnsSupport**

Controls whether DNS resolution using the Amazon-provided DNS resolver is supported in the VPC.

**enableDnsHostnames**

Controls whether instances with public IP addresses receive public DNS hostnames, subject to the applicable VPC configuration and AWS behavior.

Inspect VPC attributes:

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --attribute enableDnsSupport
```

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --attribute enableDnsHostnames
```

Enable DNS support:

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --enable-dns-support Value=true
```

Enable DNS hostnames:

```bash
aws ec2 modify-vpc-attribute \
  --vpc-id "$VPC_ID" \
  --enable-dns-hostnames Value=true
```

# 🗁 Internet Gateway

An Internet Gateway (IGW) enables communication between a VPC and the internet when routing and security conditions are satisfied.

An internet gateway must be attached to the VPC.

Create an internet gateway:

```bash
aws ec2 create-internet-gateway \
  --tag-specifications \
  'ResourceType=internet-gateway,Tags=[{Key=Name,Value=production-igw}]'
```

Attach it:

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-0123456789abcdef0 \
  --vpc-id "$VPC_ID"
```

A subnet requires an appropriate route to the internet gateway to provide IPv4 internet routing.

Example route:

```text
Destination: 0.0.0.0/0
Target: Internet Gateway
```

An instance generally also needs a public IPv4 address or another supported public connectivity arrangement, plus appropriate security controls, to receive direct IPv4 internet connections.

# 🗁 Route Tables

A route table contains rules that determine where network traffic is directed.

A VPC has a main route table, and additional custom route tables can be created.

Create a route table:

```bash
aws ec2 create-route-table \
  --vpc-id "$VPC_ID" \
  --tag-specifications \
  'ResourceType=route-table,Tags=[{Key=Name,Value=public-route-table}]'
```

Create a default internet route:

```bash
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0123456789abcdef0
```

Associate a subnet:

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0
```

The route table determines the destination path. Security groups and network ACLs separately control whether traffic is permitted.

# 🗁 Security Groups

A security group acts as a stateful virtual firewall for associated network interfaces and supported resources.

Security groups contain:

* Inbound rules.
* Outbound rules.

Example policy:

| Direction | Protocol | Port | Source or destination |
|---|---|---:|---|
| Inbound | TCP | 443 | Approved client CIDR |
| Inbound | TCP | 22 | Approved administrative network |
| Outbound | TCP | 5432 | Database security group |

Security groups are stateful. Response traffic for permitted connections is automatically allowed.

Create a security group:

```bash
aws ec2 create-security-group \
  --group-name web-security-group \
  --description "Security group for web servers" \
  --vpc-id "$VPC_ID"
```

Add an HTTPS inbound rule:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 443 \
  --cidr 203.0.113.0/24
```

The example source range is reserved for documentation and should be replaced with an approved real network range.

Avoid unrestricted administrative access such as SSH from `0.0.0.0/0`.

# 🗁 Network Access Control Lists

A Network Access Control List (Network ACL or NACL) is a stateless subnet-level traffic filter.

It supports:

* Inbound rules.
* Outbound rules.
* Rule numbers.
* Allow and deny actions.
* Protocol and port filtering.

Unlike security groups, Network ACLs evaluate inbound and outbound traffic separately.

| Feature | Security group | Network ACL |
|---|---|---|
| Scope | Network interface | Subnet |
| Stateful | Yes | No |
| Rules | Allow rules | Allow and deny rules |
| Rule evaluation | All applicable rules | Numbered rules in order |
| Return traffic | Automatically allowed for tracked connections | Requires appropriate reverse-direction rules |

Security groups and NACLs can work together to enforce network access.

# 🗁 VPC Endpoints

VPC endpoints allow private connectivity to supported AWS services without requiring traffic to traverse the public internet.

Two major endpoint categories are:

**Gateway endpoints**

Used for supported services such as Amazon S3 and DynamoDB.

Gateway endpoints are configured through route tables.

**Interface endpoints**

Use AWS PrivateLink and create endpoint network interfaces in selected subnets for supported services.

They commonly use private DNS to allow service access through private addresses.

Example architecture:

```mermaid id="d4r6vs"
flowchart TD
    EC2["Private EC2 Instance"] --> Endpoint["VPC Endpoint"]
    Endpoint --> S3["Amazon S3"]
    EC2 --> DB["Private Database"]
    EC2 --> API["Other AWS Services"]
```

VPC endpoints can reduce dependence on public internet routing and support tighter network controls.

# 🗁 VPC Peering

VPC peering establishes private IP connectivity between two VPCs.

Peering connections can connect VPCs in the same or different AWS Regions, subject to supported configurations.

```mermaid id="b8m3qw"
flowchart LR
    A["VPC A: 10.0.0.0/16"] <-->|"VPC Peering"| B["VPC B: 10.1.0.0/16"]
```

Important characteristics:

* Peered VPC CIDR ranges must not overlap.
* Routes must be configured on both sides.
* Security policies must allow traffic.
* Peering does not provide transitive routing through another peered VPC.

For larger network environments, AWS Transit Gateway may be more appropriate.

# 🗁 VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from network interfaces, subnets, or VPCs.

They are useful for:

* Network troubleshooting.
* Security investigations.
* Traffic analysis.
* Identifying rejected connections.
* Understanding communication patterns.

Example:

```bash
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids "$VPC_ID" \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/production-flow-logs \
  --deliver-logs-permission-arn arn:aws:iam::123456789012:role/FlowLogsRole
```

This command requires an appropriately configured IAM role, CloudWatch Logs group, and permissions. The account number and role are illustrative.

Flow Logs are not packet captures. They provide network traffic metadata rather than complete packet contents.

# 🗁 VPC Connectivity Options

AWS provides several options for connecting VPCs and external environments.

| Service | Purpose |
|---|---|
| VPC Peering | Private connectivity between two VPCs |
| Transit Gateway | Centralized connectivity across multiple networks |
| Site-to-Site VPN | Encrypted connectivity with external networks |
| AWS Direct Connect | Dedicated network connectivity to AWS |
| PrivateLink | Private access to supported services |
| Internet Gateway | Internet connectivity for a VPC |
| NAT Gateway | Outbound internet access for private resources |

Each service has distinct routing, availability, and pricing characteristics.

# 🗁 VPC Architecture Best Practices

* Use custom VPCs for controlled production environments.
* Plan non-overlapping CIDR ranges.
* Distribute critical subnets across Availability Zones.
* Separate public, application, and database workloads.
* Keep databases in private subnets.
* Use security groups as the primary resource-level firewall.
* Use NACLs when subnet-level stateless filtering is required.
* Prefer VPC endpoints for supported private service access.
* Avoid unnecessary public IP assignments.
* Use centralized connectivity for large network environments.
* Enable and review VPC Flow Logs.
* Manage VPC infrastructure through Terraform or CloudFormation.
* Monitor NAT, load balancer, and cross-AZ traffic costs.
* Test routing and failover behavior.

# 🗁 Practical Lab: Build an AWS VPC

**Scenario**

Create a production VPC with:

* One VPC.
* Two public subnets.
* Two private application subnets.
* Two private database subnets.
* An internet gateway.
* Public and private route tables.
* Security groups for web and database workloads.

**Step 1: Define network ranges**

```text
VPC: 10.0.0.0/16

Public A:      10.0.1.0/24
Public B:      10.0.2.0/24

Application A: 10.0.11.0/24
Application B: 10.0.12.0/24

Database A:    10.0.21.0/24
Database B:    10.0.22.0/24
```

**Step 2: Create the VPC**

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications \
  'ResourceType=vpc,Tags=[{Key=Name,Value=lab-vpc}]'
```

**Step 3: Create subnets**

Create six subnets across at least two Availability Zones using the `create-subnet` command.

**Step 4: Create an internet gateway**

```bash
aws ec2 create-internet-gateway
```

Attach the gateway to the VPC.

**Step 5: Configure route tables**

Create a public route table with:

```text
0.0.0.0/0 → Internet Gateway
```

Associate it with both public subnets.

Create private route tables for the application and database subnets. Add NAT routes later if the architecture requires outbound internet access.

**Step 6: Configure security groups**

Example policy:

```text
Web security group:
  Inbound TCP 443 from approved clients

Application security group:
  Inbound application port from web tier

Database security group:
  Inbound TCP 5432 from application security group
```

**Step 7: Validate connectivity**

Check:

* VPC state.
* Subnet associations.
* Route table entries.
* Internet gateway attachment.
* Security group rules.
* Network ACL rules.
* Instance IP addresses.
* DNS resolution.

**Step 8: Document the architecture**

```mermaid id="y7m2pc"
flowchart TD
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> VPC["Production VPC"]
    VPC --> PUB1["Public Subnet A"]
    VPC --> PUB2["Public Subnet B"]
    VPC --> APP1["Application Subnet A"]
    VPC --> APP2["Application Subnet B"]
    VPC --> DB1["Database Subnet A"]
    VPC --> DB2["Database Subnet B"]
    PUB1 --> LB["Load Balancer"]
    PUB2 --> LB
    LB --> APP1
    LB --> APP2
    APP1 --> DB1
    APP2 --> DB2
```

# 🗁 Common VPC Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Instance cannot access internet | Missing route or NAT configuration | Inspect route table |
| Public instance is unreachable | Missing public IP or security rule | Check IP and security group |
| Private instance cannot download updates | Missing NAT or egress path | Check NAT and private route |
| VPC peering fails | Missing routes or overlapping CIDRs | Inspect both VPCs |
| DNS resolution fails | VPC DNS attributes or resolver issue | Inspect DNS settings |
| Application cannot reach database | Security group or route issue | Check source and destination policies |
| Flow Logs are missing | IAM or logging configuration issue | Inspect delivery permissions |

Useful diagnostic commands:

```bash
aws ec2 describe-vpcs \
  --vpc-ids "$VPC_ID"
```

```bash
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC_ID"
```

```bash
aws ec2 describe-network-acls \
  --filters "Name=vpc-id,Values=$VPC_ID"
```

```bash
aws ec2 describe-security-groups \
  --filters "Name=vpc-id,Values=$VPC_ID"
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is Amazon VPC?
2. Why is a VPC considered a regional resource?
3. What is the difference between a VPC and a subnet?
4. What is the purpose of a VPC CIDR block?
5. How many IPv4 addresses does AWS reserve in each subnet?
6. What is the difference between a security group and a Network ACL?
7. What is an internet gateway?
8. What is the difference between gateway and interface VPC endpoints?
9. What is VPC peering?
10. Why are VPC Flow Logs useful?

**Practical Exercises**

1. Create a custom VPC using AWS CLI.
2. Design an IP address plan for a production environment.
3. Create public and private subnets across two Availability Zones.
4. Attach an internet gateway.
5. Configure public and private route tables.
6. Create web and database security groups.
7. Enable VPC Flow Logs.
8. Design a VPC peering architecture.
9. Compare VPC endpoints and NAT gateways.
10. Document a complete production VPC architecture using Mermaid.

# 🗁 Summary

Amazon VPC provides the isolated virtual networking foundation for AWS workloads.

It supports custom IP addressing, subnets, route tables, internet gateways, NAT gateways, security groups, network ACLs, endpoints, and private network connectivity.

A production VPC should use deliberate IP address planning, subnet segmentation, restrictive security policies, resilient availability-zone placement, and appropriate monitoring.

Understanding VPC architecture is essential before working with more advanced AWS networking services.

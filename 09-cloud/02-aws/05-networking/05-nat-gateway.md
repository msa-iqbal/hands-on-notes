# AWS NAT Gateway

A NAT Gateway (Network Address Translation Gateway) is an AWS-managed networking service that allows resources in a private subnet to initiate connections to external networks without requiring public IPv4 addresses.

It is commonly used to provide outbound internet access to private EC2 instances, application servers, and other workloads.

A NAT Gateway is deployed in a public subnet and uses an Elastic IP address for internet connectivity. Private subnet route tables direct outbound IPv4 traffic to the NAT Gateway, which translates private source addresses into its public address.

NAT Gateways are an important component of secure AWS network architecture because they allow private resources to access external services without exposing those resources directly to inbound internet connections.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What a NAT Gateway is.
* How Network Address Translation works.
* Public and private NAT Gateway configurations.
* Public and private subnet routing.
* NAT Gateway deployment and configuration.
* NAT Gateway availability and scaling.
* NAT Gateway pricing considerations.
* NAT Gateway security characteristics.
* How to configure NAT Gateways using AWS Console and CLI.
* How to troubleshoot NAT Gateway connectivity.

# 🗁 NAT Gateway Fundamentals

### 🖆 What Is a NAT Gateway?

A NAT Gateway is a managed network translation service that enables resources in private networks to communicate with external networks.

NAT stands for Network Address Translation.

For example, a private EC2 instance might have this private IPv4 address:

```text
10.0.2.10
```

When it connects to an external IPv4 destination through a public NAT Gateway, the NAT Gateway translates the source address to its associated Elastic IP address.

Example:

```text
Private EC2:
10.0.2.10

NAT Gateway Elastic IP:
203.0.113.10
```

The external destination sees the NAT Gateway's public IP address rather than the private instance address.

### 🖆 Why Use a NAT Gateway?

A NAT Gateway is useful when private resources need outbound connectivity without direct public internet exposure.

Common use cases include:

* Downloading operating system updates.
* Installing application dependencies.
* Accessing external APIs.
* Connecting to public package repositories.
* Downloading container images from public registries.
* Accessing external software repositories.
* Communicating with public IPv4 services.

### 🖆 NAT Gateway Characteristics

| Feature | Description |
|---|---|
| Service type | Managed networking service |
| Deployment | Subnet-level resource |
| Public NAT | Provides outbound IPv4 connectivity through an Internet Gateway |
| Private NAT | Provides private connectivity through supported network paths |
| Elastic IP | Required for a public NAT Gateway |
| Scaling | AWS-managed scaling |
| Availability | Zonal resource |
| Security | Does not allow unsolicited inbound connections |
| IPv4 | Supports IPv4 address translation |
| IPv6 | NAT Gateway does not provide NAT64 or general IPv6 internet egress |

# 🗁 How NAT Gateway Works

### 🖆 Network Address Translation

Network Address Translation modifies IP address information as packets pass through a network device.

In a public NAT Gateway configuration, private instances use the NAT Gateway as their default route for outbound IPv4 traffic.

Example:

```text
Private EC2:
10.0.2.10

Destination:
198.51.100.20

NAT Gateway Elastic IP:
203.0.113.10
```

The NAT Gateway translates the source address:

```text
Before NAT:
Source:      10.0.2.10
Destination: 198.51.100.20

After NAT:
Source:      203.0.113.10
Destination: 198.51.100.20
```

The NAT Gateway maintains the translation state needed to deliver return traffic to the originating connection.

### 🖆 NAT Gateway Traffic Flow

```mermaid
flowchart TD
    A[Private EC2 Instance] --> B[Private Route Table]
    B --> C[NAT Gateway]
    C --> D[Public Route Table]
    D --> E[Internet Gateway]
    E --> F[Internet]
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

### 🖆 Step-by-Step Packet Flow

1. A private EC2 instance initiates an IPv4 connection.
2. Its subnet route table matches the destination against the NAT Gateway default route.
3. Traffic is forwarded to the NAT Gateway.
4. The NAT Gateway translates the private source address.
5. Traffic is forwarded through the public subnet's route table.
6. The Internet Gateway provides internet connectivity.
7. The external destination receives the request.
8. Return traffic reaches the NAT Gateway.
9. The NAT Gateway translates the destination back to the originating private address.
10. The response is delivered to the private instance.

The connection is initiated from the private instance. The NAT Gateway does not provide direct unsolicited inbound connectivity to private instances.

# 🗁 Public NAT Gateway

### 🖆 What Is a Public NAT Gateway?

A public NAT Gateway allows resources in private subnets to access the public IPv4 internet.

It is deployed in a public subnet and associated with an Elastic IP address.

Its subnet must have a route to an Internet Gateway.

Example architecture:

```text
VPC: 10.0.0.0/16

Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24

NAT Gateway:
Public Subnet
Elastic IP: 203.0.113.10
```

### 🖆 Public NAT Gateway Requirements

* An existing VPC.
* A public subnet.
* An Internet Gateway attached to the VPC.
* A public route table with an Internet Gateway route.
* An Elastic IP address.
* A private subnet.
* A private route table pointing to the NAT Gateway.

### 🖆 Public NAT Gateway Architecture

```mermaid
flowchart TD
    A[Internet] <--> B[Internet Gateway]
    B <--> C[Public Subnet]
    C --> D[NAT Gateway]
    C --> E[Public EC2 Instance]
    D --> F[Private Subnet]
    F --> G[Private EC2 Instance]
```

### 🖆 Public NAT Gateway Routes

Public route table:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

Private route table:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

The private subnet sends outbound IPv4 internet traffic to the NAT Gateway.

The NAT Gateway then uses the public subnet's route table to reach the Internet Gateway.

# 🗁 Private NAT Gateway

### 🖆 What Is a Private NAT Gateway?

A private NAT Gateway allows private resources to communicate with other private networks through supported network connections.

Unlike a public NAT Gateway, it does not use an Elastic IP address for public internet access.

It can be used with:

* Transit Gateway.
* Virtual Private Gateway.
* Other supported private network routing architectures.

### 🖆 Private NAT Gateway Characteristics

* Deployed in a subnet.
* Does not require an Elastic IP address.
* Performs private IPv4 address translation.
* Can provide connectivity to connected private networks.
* Does not provide public internet access through an Internet Gateway.

### 🖆 Private NAT Gateway Architecture

```mermaid
flowchart TD
    A[Private EC2 Instance] --> B[Private Route Table]
    B --> C[Private NAT Gateway]
    C --> D[Transit Gateway]
    D --> E[Connected Private Network]
    E --> F[On-Premises Network]
```

### 🖆 Public vs Private NAT Gateway

| Feature | Public NAT Gateway | Private NAT Gateway |
|---|---|---|
| Primary purpose | Public IPv4 internet egress | Private network connectivity |
| Elastic IP | Required | Not required |
| Internet Gateway | Used for internet connectivity | Not used for public internet access |
| Private network routing | Supported | Supported |
| Internet access | Yes, through an Internet Gateway | No |
| Typical use | Private subnet internet access | Hybrid and private network communication |

# 🗁 NAT Gateway and Route Tables

### 🖆 Private Subnet Route Table

A private subnet needs a route pointing outbound IPv4 traffic to a NAT Gateway.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-0123456789abcdef0
```

This sends IPv4 traffic outside the VPC address range toward the NAT Gateway unless a more specific route matches.

### 🖆 Public Subnet Route Table

The NAT Gateway's subnet needs a route to an Internet Gateway.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-0123456789abcdef0
```

### 🖆 Routing Architecture

```mermaid
flowchart TD
    A[Private EC2] --> B[Private Route Table]
    B -->|0.0.0.0/0| C[NAT Gateway]
    C --> D[Public Route Table]
    D -->|0.0.0.0/0| E[Internet Gateway]
    E --> F[Internet]
```

### 🖆 Route Table Association

A typical VPC may use separate route tables:

| Route Table | Associated Subnet | Default Route |
|---|---|---|
| Public | Public subnet | Internet Gateway |
| Private | Private subnet | NAT Gateway |
| Database | Database subnet | Local route only or approved private destinations |

The database subnet should not receive a general NAT route unless its outbound access is explicitly required.

# 🗁 NAT Gateway Availability and Scaling

### 🖆 Availability Zone Considerations

A NAT Gateway is a zonal resource. It is created in a specific Availability Zone.

If multiple Availability Zones contain private subnets, routing all outbound traffic through a NAT Gateway in one Availability Zone introduces a dependency on that zone and may create cross-zone data transfer charges.

### 🖆 Single NAT Gateway Architecture

```mermaid
flowchart TD
    A[Private Subnet AZ-A] --> C[NAT Gateway AZ-A]
    B[Private Subnet AZ-B] --> C
    C --> D[Internet Gateway]
    D --> E[Internet]
```

This design is simple but creates a single-AZ dependency for outbound connectivity.

### 🖆 Multi-AZ NAT Gateway Architecture

A common production design deploys one NAT Gateway per Availability Zone.

```mermaid
flowchart TD
    A[Private Subnet AZ-A] --> C[NAT Gateway AZ-A]
    B[Private Subnet AZ-B] --> D[NAT Gateway AZ-B]
    C --> E[Internet Gateway]
    D --> E
    E --> F[Internet]
```

Each private subnet uses the NAT Gateway in its own Availability Zone.

### 🖆 Multi-AZ Design Benefits

* Reduces cross-AZ traffic.
* Improves Availability Zone independence.
* Reduces dependency on a single NAT Gateway.
* Supports more resilient outbound connectivity.
* Makes failure isolation easier.

A multi-AZ architecture does not automatically provide failover for every routing failure. Recovery and route changes should be designed and tested.

### 🖆 NAT Gateway Scaling

AWS manages the scaling of NAT Gateways.

A NAT Gateway can support substantial traffic volumes, but workloads should still be designed with capacity and connection limits in mind.

Monitor:

* Bytes in and out.
* Active connections.
* Connection creation rates.
* Connection errors.
* Port allocation errors.
* Packet drop metrics.

CloudWatch metrics help identify performance and capacity issues.

# 🗁 Creating a NAT Gateway

### 🖆 Prerequisites

Prepare:

* An existing VPC.
* A public subnet.
* A private subnet.
* An attached Internet Gateway.
* A public route table.
* An Elastic IP address for a public NAT Gateway.
* A private route table.

The NAT Gateway should be deployed in a public subnet with an Internet Gateway route.

### 🖆 Create a NAT Gateway Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select NAT gateways.
4. Choose Create NAT gateway.
5. Enter a NAT Gateway name.
6. Select the VPC.
7. Select a public subnet.
8. Choose Public as the connectivity type.
9. Allocate or select an Elastic IP address.
10. Choose Create NAT gateway.
11. Wait until the NAT Gateway status becomes Available.

### 🖆 Create an Elastic IP Using AWS CLI

```bash
aws ec2 allocate-address \
  --domain vpc
```

The response contains an allocation ID.

Example:

```text
eipalloc-0123456789abcdef0
```

### 🖆 Create a Public NAT Gateway

```bash
aws ec2 create-nat-gateway \
  --subnet-id subnet-0123456789abcdef0 \
  --allocation-id eipalloc-0123456789abcdef0
```

The response includes the NAT Gateway ID.

Example:

```text
nat-0123456789abcdef0
```

### 🖆 Add a Name Tag

```bash
aws ec2 create-tags \
  --resources nat-0123456789abcdef0 \
  --tags Key=Name,Value=production-nat
```

### 🖆 Check NAT Gateway Status

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-0123456789abcdef0
```

Wait until the state is:

```text
available
```

Possible states include:

* `pending`
* `available`
* `deleting`
* `deleted`
* `failed`

### 🖆 Configure the Public Route Table

```bash
aws ec2 create-route \
  --route-table-id rtb-public123456789 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0123456789abcdef0
```

### 🖆 Configure the Private Route Table

```bash
aws ec2 create-route \
  --route-table-id rtb-private12345678 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-0123456789abcdef0
```

The private route table now sends default IPv4 traffic to the NAT Gateway.

### 🖆 Associate the Private Subnet

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-private12345678 \
  --subnet-id subnet-0123456789abcdef0
```

If the subnet already has an explicit route table association, replace that association instead of creating another one.

# 🗁 NAT Gateway Management

### 🖆 List NAT Gateways

```bash
aws ec2 describe-nat-gateways
```

### 🖆 Filter NAT Gateways by VPC

```bash
aws ec2 describe-nat-gateways \
  --filter Name=vpc-id,Values=vpc-0123456789abcdef0
```

### 🖆 Filter NAT Gateways by Subnet

```bash
aws ec2 describe-nat-gateways \
  --filter Name=subnet-id,Values=subnet-0123456789abcdef0
```

### 🖆 Delete a NAT Gateway

```bash
aws ec2 delete-nat-gateway \
  --nat-gateway-id nat-0123456789abcdef0
```

Deleting a NAT Gateway interrupts traffic that depends on it.

Before deletion:

1. Identify dependent route tables.
2. Update or remove NAT Gateway routes.
3. Confirm replacement routing if required.
4. Delete the NAT Gateway.
5. Release its Elastic IP if it is no longer needed.

### 🖆 Release an Elastic IP

After the NAT Gateway is deleted and the Elastic IP is no longer associated with a resource:

```bash
aws ec2 release-address \
  --allocation-id eipalloc-0123456789abcdef0
```

# 🗁 NAT Gateway Pricing

### 🖆 NAT Gateway Cost Components

NAT Gateway charges generally include:

* NAT Gateway hourly usage.
* Data processing charges per gigabyte.
* Applicable data transfer charges.

Pricing depends on the AWS Region.

### 🖆 Cost Optimization

To control NAT Gateway costs:

* Use gateway endpoints for supported S3 and DynamoDB access.
* Avoid routing unnecessary internal traffic through NAT.
* Keep private subnet routing specific.
* Monitor data processing usage.
* Review cross-AZ traffic.
* Consider whether a workload genuinely needs public internet access.
* Use private connectivity where supported.

### 🖆 Gateway Endpoint Cost Benefit

For supported services, gateway endpoints can reduce the need to process traffic through a NAT Gateway.

Example:

```text
Without Gateway Endpoint:
Private EC2 -> NAT Gateway -> Internet Gateway -> AWS Service

With Gateway Endpoint:
Private EC2 -> Gateway Endpoint -> AWS Service
```

The actual service path depends on the endpoint configuration and applicable route table entries.

# 🗁 NAT Gateway Security

### 🖆 NAT Gateway Is Not a Firewall

A NAT Gateway provides address translation and connectivity. It does not replace network security controls.

Use:

* Security groups.
* Network ACLs.
* AWS Network Firewall when inspection is required.
* Route tables.
* VPC Flow Logs.

### 🖆 Inbound Connectivity

A NAT Gateway does not allow external systems to initiate arbitrary new connections to private instances through it.

It supports response traffic for connections initiated from the private side.

For inbound application access, use appropriate architectures such as:

* Application Load Balancer.
* Network Load Balancer.
* Bastion host where justified.
* AWS Systems Manager Session Manager.
* Private connectivity solutions.

### 🖆 Security Best Practices

* Keep application and database instances in private subnets.
* Do not assign public IP addresses unnecessarily.
* Restrict outbound access when the workload requires it.
* Use security groups to control instance traffic.
* Monitor NAT Gateway traffic.
* Use VPC endpoints for supported AWS services.
* Avoid exposing administrative services directly to the internet.

# 🗁 NAT Gateway Troubleshooting

### 🖆 Common NAT Gateway Problems

**NAT Gateway Is Not Available**

Possible causes:

* NAT Gateway creation is still pending.
* Resource creation failed.
* Subnet configuration problems.
* Elastic IP allocation issues.

Solution:

1. Inspect the NAT Gateway state.
2. Review failure messages.
3. Verify subnet and VPC configuration.
4. Verify Elastic IP allocation.
5. Recreate the NAT Gateway if necessary.

**Private Instance Cannot Access the Internet**

Possible causes:

* Missing private route to NAT Gateway.
* NAT Gateway is unavailable.
* NAT Gateway is deployed in the wrong subnet.
* Public subnet has no Internet Gateway route.
* Internet Gateway is not attached.
* Security group or network ACL restrictions.

Solution:

1. Inspect the private route table.
2. Verify the NAT Gateway target.
3. Confirm NAT Gateway availability.
4. Inspect the public route table.
5. Verify Internet Gateway attachment.
6. Check security rules.
7. Test the external destination.

**NAT Gateway Has No Internet Connectivity**

Possible causes:

* Incorrect public subnet route.
* Missing Internet Gateway.
* Incorrect NAT Gateway connectivity type.
* Invalid route configuration.

Solution:

1. Inspect the NAT Gateway subnet.
2. Inspect its route table.
3. Verify the default route to the Internet Gateway.
4. Verify the Internet Gateway attachment.
5. Check NAT Gateway status.

**Port Allocation Errors**

A NAT Gateway uses connection tracking and source port allocation to support outbound connections.

A workload that creates a very large number of connections to the same destination may encounter port allocation errors.

Possible solutions:

* Reduce unnecessary connection creation.
* Reuse persistent connections.
* Distribute traffic across multiple NAT Gateways where appropriate.
* Monitor connection-related CloudWatch metrics.
* Review application connection pooling.

**Cross-AZ Traffic Costs**

Possible cause:

Private subnets in one Availability Zone route through a NAT Gateway in another Availability Zone.

Solution:

* Deploy NAT Gateways in the required Availability Zones.
* Associate each private subnet with an appropriate same-AZ NAT Gateway.
* Review cross-AZ data transfer patterns.

### 🖆 Troubleshooting Commands

Inspect NAT Gateways:

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-0123456789abcdef0
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect Internet Gateways:

```bash
aws ec2 describe-internet-gateways \
  --filters Name=attachment.vpc-id,Values=vpc-0123456789abcdef0
```

Inspect subnet details:

```bash
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0
```

Inspect Elastic IP addresses:

```bash
aws ec2 describe-addresses
```

# 🗁 NAT Gateway Best Practices

### 🖆 Architecture

* Deploy public NAT Gateways in public subnets.
* Use one NAT Gateway per Availability Zone when AZ-level independence is required.
* Associate private subnets with suitable NAT Gateways.
* Keep database subnets isolated when possible.
* Use gateway endpoints for supported AWS services.
* Avoid routing internal traffic through NAT unnecessarily.
* Design routing before deploying workloads.

### 🖆 Availability

* Consider NAT Gateway placement across Availability Zones.
* Avoid unnecessary cross-AZ dependencies.
* Monitor NAT Gateway health and metrics.
* Plan replacement and recovery procedures.
* Test route changes before production deployment.

### 🖆 Performance

* Reuse application connections.
* Monitor connection creation rates.
* Review data processing metrics.
* Avoid unnecessary internet traffic.
* Distribute traffic when connection capacity becomes a concern.

### 🖆 Security

* Keep private resources without public IP addresses when direct public access is unnecessary.
* Restrict security group egress where appropriate.
* Use VPC endpoints for supported services.
* Monitor outbound traffic.
* Use private connectivity for internal workloads.
* Apply centralized inspection where required.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Public NAT Gateway

**Objective:** Deploy a NAT Gateway for private subnet internet access.

Requirements:

```text
VPC: 10.0.0.0/16

Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24

Internet Gateway: Attached
Elastic IP: Allocated
```

Tasks:

1. Create a public subnet.
2. Create a private subnet.
3. Attach an Internet Gateway.
4. Configure the public route table.
5. Allocate an Elastic IP.
6. Create a public NAT Gateway.
7. Wait until the NAT Gateway becomes available.
8. Create a private route table.
9. Add a default route to the NAT Gateway.
10. Associate the private subnet.
11. Launch an EC2 instance in the private subnet.
12. Test outbound internet connectivity.

**Expected Result:** The private instance can access public IPv4 destinations without a public IPv4 address.

### 🖆 Exercise: Deploy NAT Gateways Across Availability Zones

**Objective:** Build a multi-AZ NAT architecture.

Requirements:

```text
Availability Zone A:
Public Subnet A
Private Subnet A
NAT Gateway A

Availability Zone B:
Public Subnet B
Private Subnet B
NAT Gateway B
```

Tasks:

1. Create two public subnets.
2. Create two private subnets.
3. Deploy one NAT Gateway in each public subnet.
4. Configure public route tables.
5. Configure private route tables.
6. Associate each private subnet with the appropriate route table.
7. Verify outbound connectivity from both Availability Zones.
8. Inspect cross-AZ traffic dependencies.

**Expected Result:** Each private subnet uses a NAT Gateway in its own Availability Zone.

### 🖆 Exercise: Optimize NAT Gateway Costs

**Objective:** Reduce unnecessary NAT Gateway data processing.

Tasks:

1. Identify AWS service traffic passing through NAT.
2. Determine whether the services support gateway endpoints.
3. Create an S3 gateway endpoint.
4. Associate the endpoint with the private route table.
5. Test S3 connectivity.
6. Review NAT Gateway usage metrics.
7. Compare traffic patterns before and after the change.

**Expected Result:** Supported S3 traffic uses the gateway endpoint rather than the NAT Gateway.

### 🖆 Exercise: Troubleshoot NAT Gateway Connectivity

**Objective:** Diagnose a private instance that cannot access the internet.

Investigate:

1. NAT Gateway state.
2. NAT Gateway subnet.
3. Elastic IP association.
4. Public subnet route table.
5. Internet Gateway attachment.
6. Private subnet route table.
7. Security groups.
8. Network ACLs.
9. CloudWatch metrics.

**Expected Result:** Identify the incorrect component and restore outbound connectivity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a NAT Gateway?
2. What does NAT stand for?
3. Why do private subnets use NAT Gateways?
4. Where is a public NAT Gateway deployed?
5. Why does a public NAT Gateway require an Elastic IP?
6. What route is normally added to a private route table?
7. What route is required in the NAT Gateway's public subnet?
8. Does a NAT Gateway allow unsolicited inbound connections?
9. What is the difference between public and private NAT Gateways?
10. Why is a NAT Gateway considered a zonal resource?
11. What is the benefit of deploying one NAT Gateway per Availability Zone?
12. What are the main NAT Gateway pricing components?
13. How can gateway endpoints reduce NAT Gateway costs?
14. What is a NAT Gateway port allocation error?
15. Which CloudWatch metrics help monitor NAT Gateway usage?
16. Does a NAT Gateway provide general IPv6 internet connectivity?
17. Why should a private subnet avoid direct Internet Gateway routing when private IPv4 egress is required?
18. What should be checked when a private instance cannot access the internet?

### 🖆 Practical Knowledge Check

Design an AWS network with:

```text
VPC:
10.0.0.0/16

Availability Zone A:
Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24

Availability Zone B:
Public Subnet:  10.0.11.0/24
Private Subnet: 10.0.12.0/24
```

Requirements:

* One Internet Gateway.
* One public route table per subnet or a shared public route table where appropriate.
* One NAT Gateway in each Availability Zone.
* Private route tables that use the corresponding NAT Gateway.
* Private EC2 instances without public IPv4 addresses.
* An S3 gateway endpoint for private S3 access.

Explain:

* How outbound traffic flows.
* How return traffic reaches private instances.
* Why the NAT Gateways are deployed in separate Availability Zones.
* How the S3 gateway endpoint changes the traffic path.
* How you would troubleshoot a failure in one Availability Zone.

# 🗁 Summary

A NAT Gateway enables resources in private networks to communicate with external networks through network address translation.

Key concepts:

* NAT means Network Address Translation.
* A public NAT Gateway enables outbound IPv4 internet connectivity.
* A public NAT Gateway is deployed in a public subnet and uses an Elastic IP.
* Private subnet route tables direct outbound IPv4 traffic to the NAT Gateway.
* The NAT Gateway uses the public subnet's route to reach the Internet Gateway.
* A NAT Gateway does not permit unsolicited inbound connections.
* Private NAT Gateways support private network connectivity.
* NAT Gateways are zonal resources.
* Deploying NAT Gateways across Availability Zones improves network independence.
* Gateway endpoints can reduce NAT Gateway traffic and processing costs.
* CloudWatch metrics help monitor NAT Gateway performance and usage.

NAT Gateways are essential for providing controlled outbound IPv4 connectivity to private AWS workloads.

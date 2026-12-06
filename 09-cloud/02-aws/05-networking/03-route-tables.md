# AWS Route Tables

Route tables are a fundamental component of Amazon Virtual Private Cloud (VPC) networking. They determine where network traffic from a subnet or gateway is directed.

A route table contains a collection of routing rules called routes. Each route specifies a destination network and a target through which traffic must travel.

For example, a route table can direct:

* Internal VPC traffic through the local VPC route.
* Public internet traffic through an Internet Gateway.
* Private subnet internet traffic through a NAT Gateway.
* Traffic to another VPC through a VPC peering connection.
* On-premises traffic through a virtual private gateway or transit gateway.

Route tables control network paths, but they do not independently authorize traffic. Security groups and network ACLs provide additional traffic filtering.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What AWS route tables are.
* How routes and destination matching work.
* Main and custom route tables.
* Subnet route table associations.
* Public, private, and isolated routing.
* IPv4 and IPv6 routes.
* Route propagation.
* Gateway and endpoint routing.
* How to create and manage route tables using AWS Console and CLI.
* How to troubleshoot routing problems.

# 🗁 Route Table Fundamentals

### 🖆 What Is a Route Table?

A route table is a set of routing rules that determines where network traffic is directed.

Each route contains two important elements:

* **Destination:** The IP address range that the route matches.
* **Target:** The network component that receives matching traffic.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

This route table directs:

* Traffic destined for `10.0.0.0/16` through the local VPC network.
* Other IPv4 traffic through the Internet Gateway.

### 🖆 Route Table Architecture

```mermaid
flowchart TD
    A[Subnet Traffic] --> B[Route Table]
    B --> C{Destination Match}
    C -->|VPC CIDR| D[Local Target]
    C -->|Internet| E[Internet Gateway]
    C -->|Private Egress| F[NAT Gateway]
    C -->|Another VPC| G[VPC Peering]
    C -->|On-Premises| H[VPN or Transit Gateway]
```

The selected route determines the next network destination for the traffic.

### 🖆 Route Table Components

| Component | Description |
|---|---|
| Destination | IP address range matched by the route |
| Target | Network component receiving matching traffic |
| Route origin | How the route was created |
| State | Whether the route is active or blackhole |
| Association | Subnets or gateways using the route table |

### 🖆 Route Table Types

AWS VPC networking primarily uses:

* Main route tables.
* Custom route tables.
* Gateway route tables.

Main and custom route tables are commonly associated with subnets. Gateway route tables can be associated with supported gateways and used for specialized traffic routing.

# 🗁 Main Route Tables

### 🖆 What Is the Main Route Table?

Every VPC automatically has a main route table.

It acts as the default route table for subnets that do not have an explicit association with another route table.

Example:

```text
VPC: 10.0.0.0/16

Main Route Table:
Destination       Target
10.0.0.0/16       local
```

A subnet without an explicit route table association uses this main route table.

### 🖆 Main Route Table Behavior

Important characteristics:

* AWS creates one main route table per VPC.
* It cannot be deleted while it is the main route table.
* Every subnet without an explicit association uses it.
* It can be modified to include additional routes.
* It can be replaced by designating another route table as the main route table.

### 🖆 Main Route Table Best Practices

For production environments:

* Keep the main route table restrictive.
* Avoid accidentally exposing newly created subnets.
* Use explicit route table associations for important subnet tiers.
* Document the intended routing behavior.
* Review changes before modifying the main route table.

A restrictive main route table helps prevent unintended connectivity when new subnets are created.

# 🗁 Custom Route Tables

### 🖆 What Is a Custom Route Table?

A custom route table is created by an administrator to provide specific routing behavior.

It allows different subnet groups to use different network paths.

For example:

```text
Public Route Table:
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx

Private Route Table:
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx

Isolated Route Table:
10.0.0.0/16       local
```

### 🖆 Why Use Custom Route Tables?

Custom route tables allow:

* Separation of public and private routing.
* Controlled internet access.
* Network isolation.
* Private connectivity between networks.
* Different routing policies for different application tiers.

### 🖆 Custom Route Table Associations

A subnet can have only one associated route table at a time.

However, one route table can be associated with multiple subnets.

Example:

```text
Public Route Table
    ├── Public Subnet A
    └── Public Subnet B

Private Route Table
    ├── Private Subnet A
    └── Private Subnet B

Database Route Table
    ├── Database Subnet A
    └── Database Subnet B
```

This makes it possible to apply consistent routing to multiple subnets.

# 🗁 Route Matching and Priority

### 🖆 Destination Matching

When traffic leaves a subnet, AWS evaluates the applicable route table to determine where the traffic should go.

A route matches traffic when its destination address falls within the route's destination CIDR range.

Example:

```text
Destination       Target
10.0.0.0/16       local
10.1.0.0/16       pcx-xxxxxxxx
0.0.0.0/0         igw-xxxxxxxx
```

Traffic is evaluated against the available routes.

### 🖆 Longest Prefix Match

When multiple routes match a destination, AWS generally selects the most specific matching route, known as the longest prefix match.

Example:

```text
Destination       Target
10.0.0.0/16       local
10.0.1.0/24       pcx-xxxxxxxx
0.0.0.0/0         igw-xxxxxxxx
```

For traffic destined for `10.0.1.25`, the `/24` route is more specific than the `/16` route.

Therefore, the traffic uses the VPC peering target, assuming the route is active and applicable.

### 🖆 Default Routes

A default route matches destinations that do not match a more specific route.

IPv4 default route:

```text
0.0.0.0/0
```

IPv6 default route:

```text
::/0
```

Typical targets include:

* Internet Gateway.
* NAT Gateway.
* Egress-only Internet Gateway.
* Transit Gateway.
* Virtual Private Gateway.
* Network interfaces and supported appliances.

### 🖆 Route State

Routes may have different states.

| State | Meaning |
|---|---|
| Active | The route is available for use |
| Blackhole | The target is unavailable or deleted |

A blackhole route cannot successfully forward traffic through its configured target.

Investigate blackhole routes when network connectivity unexpectedly stops working.

# 🗁 Public Subnet Routing

### 🖆 Public Route Table

A public subnet normally uses a route table containing a route to an Internet Gateway.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxxxxx
```

The local route enables communication within the VPC address range.

The default route directs other IPv4 traffic toward the Internet Gateway.

### 🖆 Public Subnet Traffic Flow

```mermaid
flowchart TD
    A[EC2 Instance] --> B[Public Subnet]
    B --> C[Public Route Table]
    C --> D[Internet Gateway]
    D --> E[Internet]
```

For an IPv4 instance to communicate directly with the internet, it generally needs:

* A public IPv4 address or Elastic IP.
* A route to an Internet Gateway.
* Appropriate security group rules.
* Appropriate network ACL rules.

### 🖆 IPv6 Public Routing

An IPv6-enabled public subnet may contain:

```text
Destination       Target
10.0.0.0/16       local
2001:db8:1234::/56 local
::/0              igw-xxxxxxxx
```

A resource also needs an assigned IPv6 address and appropriate security permissions.

# 🗁 Private Subnet Routing

### 🖆 Private Route Table

Private subnets commonly use a route table that sends outbound IPv4 internet traffic through a NAT Gateway.

Example:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-xxxxxxxx
```

The NAT Gateway must be deployed in a suitable public subnet with a route to an Internet Gateway.

### 🖆 Private Subnet Traffic Flow

```mermaid
flowchart TD
    A[Private EC2 Instance] --> B[Private Subnet]
    B --> C[Private Route Table]
    C --> D[NAT Gateway]
    D --> E[Public Subnet]
    E --> F[Internet Gateway]
    F --> G[Internet]
```

The NAT Gateway allows private IPv4 resources to initiate outbound connections.

It does not provide unsolicited inbound internet connectivity to private instances.

### 🖆 IPv6 Private Egress Routing

For outbound-only IPv6 internet connectivity, an egress-only Internet Gateway can be used.

Example:

```text
Destination       Target
2001:db8:1234::/56 local
::/0              eigw-xxxxxxxx
```

An egress-only Internet Gateway allows outbound IPv6 connections while preventing the internet from initiating connections back through that gateway.

# 🗁 Isolated Subnet Routing

### 🖆 Isolated Route Table

An isolated subnet typically uses a route table containing only the local VPC route.

Example:

```text
Destination       Target
10.0.0.0/16       local
```

No general internet route is configured.

### 🖆 Isolated Subnet Architecture

```mermaid
flowchart TD
    A[VPC] --> B[Isolated Subnet]
    B --> C[Database Instance]
    B --> D[Internal Service]
    C --> E[Local VPC Communication]
    D --> E
```

Isolated subnets are useful for resources that should not have general internet connectivity.

Additional routes to approved private destinations or VPC endpoints can be introduced when required.

# 🗁 IPv4 and IPv6 Routes

### 🖆 IPv4 Routes

IPv4 routes use IPv4 CIDR notation.

Examples:

```text
10.0.0.0/16
192.168.1.0/24
0.0.0.0/0
```

The `0.0.0.0/0` destination represents all IPv4 addresses.

### 🖆 IPv6 Routes

IPv6 routes use IPv6 CIDR notation.

Examples:

```text
2001:db8:1234::/56
2001:db8:1234:1::/64
::/0
```

The `::/0` destination represents all IPv6 addresses.

### 🖆 Dual-Stack Routing

A dual-stack VPC supports IPv4 and IPv6 networking.

A route table may contain both address families.

Example:

```text
Destination                 Target
10.0.0.0/16                 local
2001:db8:1234::/56          local
0.0.0.0/0                   igw-xxxxxxxx
::/0                        igw-xxxxxxxx
```

IPv4 and IPv6 routes must be planned separately because their connectivity and address translation mechanisms differ.

# 🗁 Route Propagation

### 🖆 What Is Route Propagation?

Route propagation automatically adds routes learned through supported network connections into an associated route table.

It is commonly used with:

* Virtual Private Gateways.
* Site-to-Site VPN connections.
* AWS Direct Connect through supported gateway architectures.

Instead of manually entering every remote network route, supported routing information can be propagated into a route table.

### 🖆 Route Propagation Example

Suppose a company connects its on-premises network to AWS through a Site-to-Site VPN.

```text
On-Premises Network:
192.168.0.0/16

AWS VPC:
10.0.0.0/16
```

The route table may contain:

```text
Destination       Target
10.0.0.0/16       local
192.168.0.0/16    vgw-xxxxxxxx
```

With supported propagation enabled, the remote network route can be learned and installed automatically.

### 🖆 Static vs Propagated Routes

| Feature | Static Route | Propagated Route |
|---|---|---|
| Configuration | Manually added | Learned through supported connection |
| Management | Administrator controlled | Updated through routing propagation |
| Common use | Fixed network paths | VPN and hybrid connectivity |
| Dependency | Configured target | Routing connection and propagation |

Route propagation is not available for every route target or network connection.

# 🗁 Gateway Route Tables

### 🖆 What Is a Gateway Route Table?

A gateway route table is a route table associated with a supported VPC gateway or gateway endpoint.

It can influence traffic entering or leaving a VPC through supported gateway associations.

Gateway route tables are commonly used for specialized routing scenarios, including directing traffic through network appliances.

### 🖆 Gateway Route Table Use Cases

Examples include:

* Inspecting traffic through security appliances.
* Routing traffic through centralized network controls.
* Applying specific routes to traffic entering through supported gateways.

### 🖆 Gateway Route Table Considerations

Gateway route tables have different association and routing behavior from ordinary subnet route tables.

Before implementing one:

* Verify the supported gateway association.
* Understand the traffic direction.
* Review the applicable route targets.
* Validate appliance availability.
* Test the complete traffic path.

# 🗁 VPC Endpoints and Route Tables

### 🖆 What Is a VPC Endpoint?

A VPC endpoint provides private connectivity between a VPC and supported AWS services without requiring public internet access for that service connection.

There are different endpoint types, including:

* Gateway endpoints.
* Interface endpoints.
* Gateway Load Balancer endpoints.

### 🖆 Gateway Endpoints

Gateway endpoints are available for supported services such as Amazon S3 and DynamoDB.

They use route table associations to direct matching service traffic through the endpoint.

Example:

```text
Destination       Target
10.0.0.0/16       local
S3 Prefix List    vpce-xxxxxxxx
0.0.0.0/0         nat-xxxxxxxx
```

The S3 prefix-list route directs matching S3 traffic through the gateway endpoint.

### 🖆 Interface Endpoints

Interface endpoints use AWS PrivateLink and create endpoint network interfaces in selected subnets.

They do not require the same route-table destination entry used by gateway endpoints.

Instead, private DNS, endpoint security groups, DNS resolution, and network connectivity determine access.

### 🖆 Endpoint Routing Benefits

VPC endpoints can help:

* Reduce dependence on internet gateways.
* Avoid NAT Gateway traffic for supported service access.
* Keep supported AWS service traffic on private network paths.
* Improve network isolation.
* Simplify service connectivity.

# 🗁 Creating Route Tables

### 🖆 Prerequisites

Before creating a route table, prepare:

* An existing VPC.
* One or more subnets.
* An Internet Gateway if public routing is required.
* A NAT Gateway if private IPv4 internet egress is required.
* A routing design.

### 🖆 Create a Route Table Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Route tables.
4. Choose Create route table.
5. Enter a route table name.
6. Select the target VPC.
7. Create the route table.
8. Open the Routes tab.
9. Add the required routes.
10. Open the Subnet associations tab.
11. Associate the intended subnets.

### 🖆 Create a Route Table Using AWS CLI

Create a route table:

```bash
aws ec2 create-route-table \
  --vpc-id vpc-0123456789abcdef0 \
  --tag-specifications \
  'ResourceType=route-table,Tags=[{Key=Name,Value=public-route-table}]'
```

The response contains the route table ID.

Example:

```text
rtb-0123456789abcdef0
```

### 🖆 Add an Internet Gateway Route

```bash
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-0123456789abcdef0
```

The Internet Gateway must already be attached to the VPC.

### 🖆 Add a NAT Gateway Route

```bash
aws ec2 create-route \
  --route-table-id rtb-0123456789abcdef0 \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-0123456789abcdef0
```

The NAT Gateway must be available and correctly configured.

### 🖆 Associate a Subnet

```bash
aws ec2 associate-route-table \
  --route-table-id rtb-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0
```

This explicitly associates the subnet with the selected route table.

### 🖆 Replace a Subnet Route Table Association

```bash
aws ec2 replace-route-table-association \
  --association-id rtbassoc-0123456789abcdef0 \
  --route-table-id rtb-0123456789abcdef0
```

Use the association ID from the existing subnet association.

### 🖆 List Route Tables

```bash
aws ec2 describe-route-tables
```

List route tables belonging to a specific VPC:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

### 🖆 Describe a Specific Route Table

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

### 🖆 Delete a Route Table

```bash
aws ec2 delete-route-table \
  --route-table-id rtb-0123456789abcdef0
```

A route table cannot be deleted while it is the main route table or has active associations that must first be removed or replaced.

# 🗁 Route Table Troubleshooting

### 🖆 Common Routing Problems

**Internet Connectivity Failure**

Possible causes:

* Missing default route.
* Internet Gateway not attached.
* Incorrect route target.
* Incorrect subnet association.
* Missing public IPv4 address.
* Security group or network ACL restrictions.

Solutions:

1. Inspect the subnet's associated route table.
2. Verify the default route.
3. Check Internet Gateway attachment.
4. Verify resource IP addressing.
5. Inspect security group and network ACL rules.

**Private Instance Cannot Access the Internet**

Possible causes:

* Missing NAT Gateway route.
* NAT Gateway unavailable.
* NAT Gateway deployed in an incorrectly configured subnet.
* Public subnet missing an Internet Gateway route.
* Security group or network ACL restrictions.

Solutions:

1. Verify the private subnet route.
2. Check NAT Gateway status.
3. Verify the NAT Gateway's public subnet.
4. Inspect the public subnet route table.
5. Review security rules and return traffic.

**Traffic Cannot Reach Another VPC**

Possible causes:

* Missing VPC peering route.
* Incorrect CIDR configuration.
* Overlapping network ranges.
* VPC peering connection not active.
* Security group restrictions.

Solutions:

1. Verify the peering connection.
2. Inspect both VPC route tables.
3. Confirm that CIDR ranges do not overlap.
4. Check security groups and network ACLs.
5. Test the destination network.

**Blackhole Route**

Possible causes:

* Deleted NAT Gateway.
* Deleted Internet Gateway.
* Deleted peering connection.
* Unavailable route target.

Solutions:

1. Identify the route target.
2. Verify whether the target exists.
3. Restore or replace the target.
4. Remove obsolete routes.
5. Test connectivity again.

### 🖆 Troubleshooting Commands

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

Inspect Internet Gateways:

```bash
aws ec2 describe-internet-gateways
```

Inspect NAT Gateways:

```bash
aws ec2 describe-nat-gateways
```

Inspect subnet associations:

```bash
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0
```

# 🗁 Best Practices

### 🖆 Routing Design

* Use separate route tables for different subnet tiers.
* Keep public and private routing separate.
* Use explicit subnet associations for production networks.
* Keep the main route table restrictive.
* Avoid unnecessary routes.
* Use the most specific appropriate routes.
* Document routing dependencies.
* Review route changes before applying them.

### 🖆 Security

* Avoid unnecessary internet routes.
* Use NAT Gateways for appropriate private IPv4 egress requirements.
* Use VPC endpoints for supported private AWS service connectivity.
* Apply security groups and network ACLs consistently.
* Restrict routes to sensitive network segments.
* Monitor routing changes.

### 🖆 High Availability

* Design routing across multiple Availability Zones.
* Consider NAT Gateway availability and placement.
* Avoid unnecessary cross-zone dependencies.
* Ensure redundant connectivity for critical workloads.
* Monitor gateway and appliance health.

### 🖆 Operations

* Use Infrastructure as Code for repeatable route configurations.
* Monitor blackhole routes.
* Review route propagation settings.
* Maintain route table documentation.
* Test connectivity after routing changes.
* Use VPC Flow Logs and Reachability Analyzer during investigations.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Public Route Table

**Objective:** Configure internet routing for a public subnet.

Requirements:

```text
VPC: 10.0.0.0/16
Public Subnet: 10.0.1.0/24
Internet Gateway: Attached
```

Tasks:

1. Create a custom route table.
2. Add the VPC local route.
3. Add `0.0.0.0/0` pointing to the Internet Gateway.
4. Associate the public subnet.
5. Launch an eligible EC2 instance.
6. Verify internet connectivity.

**Expected Result:** The instance can access the internet when its IP addressing and security configuration permit it.

### 🖆 Exercise: Configure Private Subnet Routing

**Objective:** Configure outbound IPv4 internet access for a private subnet.

Requirements:

```text
Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24
NAT Gateway:    Public Subnet
```

Tasks:

1. Create a NAT Gateway in the public subnet.
2. Allocate and associate an Elastic IP.
3. Configure the public route table.
4. Create a private route table.
5. Add a default route to the NAT Gateway.
6. Associate the private subnet.
7. Launch a private EC2 instance.
8. Test outbound connectivity.

**Expected Result:** The private instance can initiate eligible outbound IPv4 internet connections without requiring a public IPv4 address.

### 🖆 Exercise: Inspect Route Table Associations

**Objective:** Understand how subnets use route tables.

Tasks:

1. List all route tables.
2. Identify the main route table.
3. Identify custom route tables.
4. Inspect subnet associations.
5. Identify routes for each subnet.
6. Document the network paths.

**Expected Result:** You can explain how traffic from each subnet is routed.

### 🖆 Exercise: Configure an S3 Gateway Endpoint

**Objective:** Access Amazon S3 through a gateway endpoint.

Tasks:

1. Open the VPC console.
2. Create an S3 gateway endpoint.
3. Select the VPC.
4. Select the private route table.
5. Configure the endpoint policy.
6. Verify the route table entry.
7. Test access from a suitable private EC2 instance.

**Expected Result:** The selected subnet can reach supported S3 destinations through the gateway endpoint without relying on NAT for that traffic.

### 🖆 Exercise: Analyze a Routing Failure

**Objective:** Diagnose an incorrect route configuration.

Scenario:

A private EC2 instance cannot access the internet.

Investigate:

1. Private subnet route table.
2. NAT Gateway status.
3. NAT Gateway subnet.
4. Public subnet route table.
5. Internet Gateway attachment.
6. Security groups.
7. Network ACLs.

**Expected Result:** Identify the missing or incorrect network configuration and restore connectivity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an AWS route table?
2. What are the two main elements of a route?
3. What is the purpose of the main route table?
4. What is a custom route table?
5. Can multiple subnets use the same route table?
6. Can a subnet use multiple route tables simultaneously?
7. What happens when a subnet has no explicit route table association?
8. What is the longest prefix match?
9. What does `0.0.0.0/0` represent?
10. What does `::/0` represent?
11. How does a public subnet route internet traffic?
12. How does a private subnet route outbound IPv4 traffic through a NAT Gateway?
13. What is an isolated route table?
14. What is route propagation?
15. What is the difference between static and propagated routes?
16. What is a gateway route table?
17. How do gateway endpoints interact with route tables?
18. What does a blackhole route indicate?
19. Why should production subnets use carefully planned route table associations?
20. Which AWS CLI commands help inspect route tables?

### 🖆 Practical Knowledge Check

Design routing for the following VPC:

```text
VPC: 10.0.0.0/16

Public Subnet A:  10.0.1.0/24
Private Subnet A: 10.0.2.0/24
Database Subnet A: 10.0.3.0/24

Public Subnet B:  10.0.11.0/24
Private Subnet B: 10.0.12.0/24
Database Subnet B: 10.0.13.0/24
```

Define:

* Public route table entries.
* Private route table entries.
* Database route table entries.
* Subnet associations.
* Internet Gateway requirements.
* NAT Gateway requirements.
* VPC endpoint requirements.

Explain how traffic moves between the internet, public resources, private application servers, and database resources.

# 🗁 Summary

AWS route tables determine how network traffic is directed within and outside a VPC.

Key concepts:

* A route table contains destination and target entries.
* Every VPC has a main route table.
* Custom route tables support different routing requirements.
* Each subnet uses exactly one route table at a time.
* The longest prefix match selects the most specific applicable route.
* Public subnets commonly use Internet Gateway routes.
* Private subnets commonly use NAT Gateway routes for outbound IPv4 internet connectivity.
* Isolated subnets have no general internet route.
* IPv4 and IPv6 use separate routing entries.
* Route propagation can automatically install routes learned through supported connections.
* VPC gateway endpoints use route table entries.
* Blackhole routes indicate unavailable targets.

Correct route table configuration is essential for connectivity, security, and reliable AWS network architecture.

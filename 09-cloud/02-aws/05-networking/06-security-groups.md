# AWS Security Groups

Security Groups are virtual firewalls that control inbound and outbound network traffic for AWS resources, particularly Elastic Network Interfaces (ENIs) associated with EC2 instances.

They act as stateful traffic filters, allowing administrators to define which network connections are permitted.

Security Groups are one of the primary network security mechanisms in Amazon Virtual Private Cloud (VPC).

For example, a web server might allow HTTP and HTTPS traffic from the internet while restricting SSH access to an administrator's IP address.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What AWS Security Groups are.
* How stateful firewall rules work.
* Inbound and outbound rules.
* Protocols, ports, and source or destination definitions.
* Security Group associations.
* Security Group references.
* Default Security Group behavior.
* Security Group configuration using AWS Console and CLI.
* Security Group best practices.
* How to troubleshoot connectivity problems.

# 🗁 Security Group Fundamentals

### 🖆 What Is a Security Group?

A Security Group is a virtual firewall associated with an Elastic Network Interface (ENI).

It controls which inbound and outbound connections are allowed.

Security Groups operate at the resource network interface level rather than at the subnet level.

Example:

```text
EC2 Instance
    |
    v
Elastic Network Interface
    |
    v
Security Group
    |
    v
Allowed Network Traffic
```

### 🖆 Security Group Characteristics

| Feature | Description |
|---|---|
| Security level | Network interface level |
| Stateful | Yes |
| Default inbound behavior | Deny all inbound traffic |
| Default outbound behavior | Allow all outbound traffic for a newly created default configuration |
| Rule type | Allow rules only |
| Rule evaluation | All applicable rules are evaluated |
| Association | One or more Security Groups can be associated with an ENI |
| Subnet scope | Can protect resources across multiple subnets in a VPC |

### 🖆 Security Group Architecture

```mermaid
flowchart TD
    A[Network Traffic] --> B[Elastic Network Interface]
    B --> C[Security Groups]
    C --> D{Matching Allow Rule?}
    D -->|Yes| E[Allow Traffic]
    D -->|No| F[Reject Traffic]
    E --> G[Application or Service]
```

Security Groups do not have explicit deny rules. Traffic that does not match an applicable allow rule is not permitted.

# 🗁 Stateful Firewall Behavior

### 🖆 What Does Stateful Mean?

A stateful firewall tracks the state of network connections.

When a Security Group allows a connection in one direction, the response traffic for that connection is automatically allowed, regardless of whether there is a separate rule explicitly allowing the response direction.

For example:

An EC2 instance initiates an HTTPS connection to an external server.

```text
Outbound:
EC2 -> Internet Server
TCP 443

Inbound:
Internet Server -> EC2
Response Traffic
```

If outbound HTTPS traffic is allowed, the response traffic for that connection is automatically permitted by the Security Group.

### 🖆 Stateful Traffic Flow

```mermaid
sequenceDiagram
    participant EC2 as EC2 Instance
    participant SG as Security Group
    participant NET as Internet Server

    EC2->>SG: Outbound HTTPS request
    SG->>NET: Allow request
    NET-->>SG: HTTPS response
    SG-->>EC2: Allow tracked response
```

### 🖆 Stateful vs Stateless

| Feature | Security Group | Network ACL |
|---|---|---|
| Firewall behavior | Stateful | Stateless |
| Rule types | Allow only | Allow and deny |
| Evaluation | All applicable allow rules | Rules evaluated in numerical order |
| Association | Network interface | Subnet |
| Return traffic | Automatically permitted for tracked connections | Must be explicitly permitted |
| Default inbound behavior | Deny all | Default ACL allows all; custom ACL behavior depends on configured rules |

Understanding this difference is essential when troubleshooting AWS network connectivity.

# 🗁 Inbound Rules

### 🖆 What Are Inbound Rules?

Inbound rules define which incoming connections are permitted to reach a resource protected by a Security Group.

Each inbound rule specifies:

* Type or protocol.
* Protocol number.
* Port range, where applicable.
* Source.
* Optional description.

Example:

```text
Type       Protocol    Port    Source
HTTP       TCP         80      0.0.0.0/0
HTTPS      TCP         443     0.0.0.0/0
SSH        TCP         22      203.0.113.10/32
```

### 🖆 Common Inbound Rules

| Service | Protocol | Port | Typical Purpose |
|---|---|---:|---|
| HTTP | TCP | 80 | Web traffic |
| HTTPS | TCP | 443 | Secure web traffic |
| SSH | TCP | 22 | Linux administration |
| RDP | TCP | 3389 | Windows administration |
| MySQL | TCP | 3306 | MySQL database |
| PostgreSQL | TCP | 5432 | PostgreSQL database |
| MongoDB | TCP | 27017 | MongoDB database |
| DNS | UDP/TCP | 53 | Domain name resolution |

### 🖆 Allow HTTP Traffic

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

This allows HTTP connections from IPv4 addresses.

### 🖆 Allow HTTPS Traffic

```text
Type: HTTPS
Protocol: TCP
Port: 443
Source: 0.0.0.0/0
```

This allows HTTPS connections from IPv4 addresses.

### 🖆 Restrict SSH Access

```text
Type: SSH
Protocol: TCP
Port: 22
Source: 203.0.113.10/32
```

The `/32` prefix identifies one IPv4 address.

Restricting administrative access is preferable to exposing SSH to every IPv4 address.

### 🖆 IPv6 Inbound Rules

Security Groups can also allow traffic from IPv6 CIDR ranges.

Example:

```text
Type: HTTPS
Protocol: TCP
Port: 443
Source: ::/0
```

This permits HTTPS connections from IPv6 sources.

IPv4 and IPv6 rules must be configured independently.

# 🗁 Outbound Rules

### 🖆 What Are Outbound Rules?

Outbound rules define which connections resources can initiate toward other network destinations.

Example:

```text
Type          Protocol    Port    Destination
All Traffic   All         All     0.0.0.0/0
```

This allows all outbound IPv4 traffic.

### 🖆 Common Outbound Rules

| Service | Protocol | Port | Purpose |
|---|---|---:|---|
| HTTP | TCP | 80 | Access HTTP services |
| HTTPS | TCP | 443 | Access HTTPS services |
| DNS | UDP/TCP | 53 | DNS queries |
| SSH | TCP | 22 | Outbound SSH connections |
| NTP | UDP | 123 | Time synchronization |

### 🖆 Restrict Outbound Traffic

Instead of allowing all outbound traffic, a production environment may restrict destinations to required services.

Example:

```text
Type     Protocol    Port    Destination
HTTPS    TCP         443     10.0.10.0/24
DNS      UDP         53      10.0.0.10/32
```

This allows outbound HTTPS traffic to a specified network and DNS queries to a designated resolver address.

### 🖆 Outbound IPv6 Rules

IPv6 outbound traffic uses IPv6 destinations.

Example:

```text
Type: HTTPS
Protocol: TCP
Port: 443
Destination: ::/0
```

An IPv4 outbound rule does not automatically allow IPv6 traffic.

# 🗁 Security Group Rules

### 🖆 Rule Structure

A Security Group rule contains several properties.

| Property | Description |
|---|---|
| Type | Predefined service or custom protocol |
| Protocol | TCP, UDP, ICMP, or another supported protocol |
| Port range | Destination port or port range |
| Source | Allowed inbound source |
| Destination | Allowed outbound destination |
| Description | Optional explanation |

### 🖆 TCP Rules

TCP is a connection-oriented transport protocol.

Example:

```text
Protocol: TCP
Port: 443
Source: 0.0.0.0/0
```

This permits inbound TCP traffic destined for port 443.

### 🖆 UDP Rules

UDP is a connectionless transport protocol.

Example:

```text
Protocol: UDP
Port: 53
Source: 10.0.0.0/16
```

This permits DNS-related UDP traffic from the VPC CIDR range.

### 🖆 ICMP Rules

ICMP is commonly used for network diagnostics.

Example:

```text
Protocol: ICMP
Type: Echo Request
Source: 10.0.0.0/16
```

This allows ping requests from the specified network.

### 🖆 All Traffic Rules

A rule can allow all protocols and ports.

Example:

```text
Type: All Traffic
Protocol: All
Port: All
Source: 0.0.0.0/0
```

Such a rule is highly permissive and should be used only when justified.

# 🗁 Security Group Associations

### 🖆 Associating Security Groups with Resources

Security Groups are associated with network interfaces.

For EC2 instances, AWS normally manages the primary network interface association through the instance's networking configuration.

A network interface can have multiple Security Groups associated with it.

The effective permissions are the combined allow rules from all associated Security Groups.

### 🖆 Multiple Security Groups

Example:

```text
EC2 Instance
    |
    v
Elastic Network Interface
    |
    +---- Web Security Group
    |
    +---- Monitoring Security Group
    |
    +---- Administration Security Group
```

If any associated Security Group permits a connection, the connection is allowed, subject to other applicable network controls.

Security Groups do not provide explicit deny rules that override another Security Group's allow rule.

### 🖆 Security Group Reuse

A Security Group can be associated with multiple network interfaces within the same VPC.

This allows consistent security policies for groups of resources.

For example:

```text
Web Security Group
    |
    +---- Web Server A
    |
    +---- Web Server B
    |
    +---- Web Server C
```

Changes to the Security Group rules apply to all associated network interfaces.

# 🗁 Security Group References

### 🖆 What Is a Security Group Reference?

A Security Group reference allows a rule to identify another Security Group as its source or destination.

Instead of specifying individual IP addresses, administrators can define communication between application tiers.

Example:

```text
Web Security Group
    |
    | TCP 8080
    v
Application Security Group
    |
    | TCP 5432
    v
Database Security Group
```

### 🖆 Web-to-Application Communication

Suppose:

* Web servers use `sg-web`.
* Application servers use `sg-app`.

The application Security Group can allow:

```text
Inbound:
Protocol: TCP
Port: 8080
Source: sg-web
```

This permits traffic from network interfaces associated with `sg-web`, subject to AWS Security Group reference behavior and the applicable network architecture.

### 🖆 Application-to-Database Communication

The database Security Group can allow:

```text
Inbound:
Protocol: TCP
Port: 5432
Source: sg-app
```

Only application-tier resources associated with the referenced Security Group are permitted by this rule.

### 🖆 Tiered Security Architecture

```mermaid
flowchart TD
    A[Internet] --> B[Load Balancer]
    B --> C[Web Tier]
    C --> D[Application Tier]
    D --> E[Database Tier]

    F[Web Security Group] --> C
    G[Application Security Group] --> D
    H[Database Security Group] --> E
```

Security Group references make application-tier access control easier to maintain as resources change IP addresses.

### 🖆 Cross-VPC Security Group References

Security Group references can also be used in supported cross-VPC connectivity architectures, such as certain VPC peering and Transit Gateway scenarios.

Support depends on the connection type, Region, and rule direction.

Verify the current AWS requirements before designing cross-VPC Security Group references.

# 🗁 Default Security Group

### 🖆 What Is the Default Security Group?

Every VPC automatically has a default Security Group.

It is created when the VPC is created.

The default Security Group has these initial rules:

**Inbound:**

* Allows inbound traffic from network interfaces associated with the same default Security Group.

**Outbound:**

* Allows all outbound IPv4 traffic.
* Allows all outbound IPv6 traffic when IPv6 is configured and the corresponding rule exists.

The default Security Group cannot be deleted.

### 🖆 Default Security Group Behavior

Example:

```text
Default Security Group

Inbound:
All Traffic
Source: Same Security Group

Outbound:
All Traffic
Destination: 0.0.0.0/0
```

Resources associated with the default Security Group can communicate with one another according to the configured rules and other network controls.

### 🖆 Default Security Group Best Practices

* Avoid using the default Security Group for every workload.
* Create dedicated Security Groups for application tiers.
* Review default rules.
* Restrict unnecessary inbound communication.
* Use explicit Security Group associations.
* Document intended communication paths.

# 🗁 Security Groups and Network Architecture

### 🖆 Three-Tier Application Architecture

A typical application architecture separates web, application, and database resources.

Example:

```text
Internet
   |
   v
Load Balancer
   |
   v
Web Tier
   |
   v
Application Tier
   |
   v
Database Tier
```

Each tier should have its own Security Group.

### 🖆 Web Security Group

Example inbound rules:

```text
Type     Protocol    Port    Source
HTTP     TCP         80      0.0.0.0/0
HTTPS    TCP         443     0.0.0.0/0
```

If the web servers receive traffic only through a load balancer, allow inbound application traffic from the load balancer's Security Group instead of exposing the web instances directly.

### 🖆 Application Security Group

Example inbound rule:

```text
Type          Protocol    Port    Source
Custom TCP    TCP         8080    sg-web
```

This permits application traffic from the web tier.

### 🖆 Database Security Group

Example inbound rule:

```text
Type          Protocol    Port    Source
PostgreSQL    TCP         5432    sg-app
```

This allows PostgreSQL connections from the application tier.

### 🖆 Three-Tier Security Rules

| Security Group | Inbound Source | Port | Purpose |
|---|---|---:|---|
| Web | Internet or load balancer SG | 80, 443 | Web access |
| Application | Web SG | 8080 | Application requests |
| Database | Application SG | 5432 | Database connections |

This design follows the principle of least privilege.

# 🗁 Creating Security Groups

### 🖆 Prerequisites

Before creating a Security Group, prepare:

* An existing VPC.
* A list of required services.
* Required inbound source ranges.
* Required outbound destinations.
* Application port requirements.

### 🖆 Create a Security Group Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Security groups.
4. Choose Create security group.
5. Enter a Security Group name.
6. Add a description.
7. Select the target VPC.
8. Configure inbound rules.
9. Configure outbound rules.
10. Choose Create security group.

### 🖆 Create a Security Group Using AWS CLI

```bash
aws ec2 create-security-group \
  --group-name web-security-group \
  --description "Security group for web servers" \
  --vpc-id vpc-0123456789abcdef0
```

The response contains the Security Group ID.

Example:

```text
sg-0123456789abcdef0
```

### 🖆 Add a Name Tag

```bash
aws ec2 create-tags \
  --resources sg-0123456789abcdef0 \
  --tags Key=Name,Value=web-security-group
```

### 🖆 Add an Inbound HTTP Rule

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

### 🖆 Add an Inbound HTTPS Rule

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

### 🖆 Restrict SSH Access

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 22 \
  --cidr 203.0.113.10/32
```

Replace the example address with the trusted administrator's public IP address.

### 🖆 Add a Security Group Reference Rule

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-database123456789 \
  --protocol tcp \
  --port 5432 \
  --source-group sg-application123456
```

The source Security Group must be valid for the applicable VPC and connection architecture.

### 🖆 Inspect Security Groups

```bash
aws ec2 describe-security-groups
```

Inspect one Security Group:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0
```

### 🖆 Revoke an Inbound Rule

```bash
aws ec2 revoke-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

### 🖆 Revoke an Outbound Rule

```bash
aws ec2 revoke-security-group-egress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

### 🖆 Authorize an Outbound Rule

```bash
aws ec2 authorize-security-group-egress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

### 🖆 Delete a Security Group

```bash
aws ec2 delete-security-group \
  --group-id sg-0123456789abcdef0
```

A Security Group cannot be deleted while it is associated with network interfaces or referenced by other Security Groups in ways that prevent deletion.

# 🗁 Security Group Rule Management

### 🖆 Rule Updates

Security Group rules can be modified without stopping associated EC2 instances.

Changes apply to associated network interfaces.

However, connection tracking and existing connection behavior can affect how quickly a rule change influences established traffic.

### 🖆 Rule Descriptions

Use meaningful descriptions for every rule.

Example:

```text
Protocol: TCP
Port: 443
Source: 0.0.0.0/0
Description: Allow public HTTPS traffic
```

Good descriptions help administrators understand why a rule exists.

### 🖆 Rule Auditing

Regularly review:

* Publicly exposed ports.
* Broad CIDR ranges.
* Unused rules.
* Unnecessary outbound access.
* Security Group references.
* Administrative access rules.
* Rules that allow all traffic.

# 🗁 Security Groups vs Network ACLs

### 🖆 Key Differences

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Network interface | Subnet |
| Stateful | Yes | No |
| Rules | Allow only | Allow and deny |
| Rule evaluation | All applicable rules | Numbered order |
| Default inbound behavior | Deny all | Default ACL allows all |
| Default outbound behavior | Allows all for the initial default configuration | Default ACL allows all |
| Association | ENI | Subnet |
| Typical use | Resource-level filtering | Subnet-level filtering |

### 🖆 Layered Security

Security Groups and network ACLs work together.

```mermaid
flowchart TD
    A[Network Traffic] --> B[Subnet Network ACL]
    B --> C[Route Table]
    C --> D[Resource Network Interface]
    D --> E[Security Group]
    E --> F[Application]
```

Traffic must satisfy routing and all applicable security controls to reach its destination.

# 🗁 Security Group Troubleshooting

### 🖆 Common Connectivity Problems

**Application Port Is Not Accessible**

Possible causes:

* Missing inbound Security Group rule.
* Incorrect protocol.
* Incorrect port.
* Incorrect source CIDR.
* Application is not listening on the port.

Solutions:

1. Inspect inbound rules.
2. Verify the destination port.
3. Confirm the source address.
4. Check application listening sockets.
5. Test connectivity again.

**SSH Connection Fails**

Possible causes:

* Port 22 is not allowed.
* Source IP address has changed.
* Network ACL blocks traffic.
* Route table is incorrect.
* Instance is not publicly reachable.
* SSH service is unavailable.

Solutions:

1. Inspect the SSH inbound rule.
2. Verify the administrator's public IP.
3. Check subnet routing.
4. Inspect network ACL rules.
5. Verify the SSH service.

**Database Connection Fails**

Possible causes:

* Database Security Group does not allow the application Security Group.
* Incorrect database port.
* Application uses the wrong endpoint.
* Database is unavailable.
* Network routing is incorrect.

Solutions:

1. Inspect the database Security Group.
2. Verify the source Security Group reference.
3. Check the database port.
4. Verify the database endpoint.
5. Test network connectivity.

**Outbound Connection Fails**

Possible causes:

* Outbound Security Group rule is missing.
* No route to the destination.
* NAT Gateway is unavailable.
* Network ACL blocks return traffic.
* Destination service is unavailable.

Solutions:

1. Inspect outbound rules.
2. Check route table entries.
3. Verify NAT Gateway configuration if required.
4. Inspect network ACL rules.
5. Test the destination service.

### 🖆 Troubleshooting Commands

Inspect Security Groups:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0
```

Inspect EC2 network interfaces:

```bash
aws ec2 describe-network-interfaces \
  --filters Name=group-id,Values=sg-0123456789abcdef0
```

Inspect EC2 instances:

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0
```

Inspect network ACLs:

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect subnet route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

# 🗁 Security Group Best Practices

### 🖆 Least Privilege

* Allow only required ports.
* Restrict source IP ranges.
* Avoid unnecessary public access.
* Restrict outbound destinations when practical.
* Use Security Group references between application tiers.
* Avoid allowing all traffic unless there is a specific requirement.

### 🖆 Application Architecture

* Create separate Security Groups for different application tiers.
* Use load balancer Security Groups as sources for backend rules.
* Restrict database access to application Security Groups.
* Separate administrative access from application traffic.
* Reuse Security Groups when resources share the same security requirements.

### 🖆 Administration

* Use descriptive names and descriptions.
* Document rule purposes.
* Remove unused rules.
* Audit public-facing services.
* Monitor Security Group changes.
* Use Infrastructure as Code for consistent configuration.
* Review Security Group dependencies before deleting groups.

### 🖆 Security Monitoring

Useful AWS services and features include:

* AWS CloudTrail for recording API activity.
* VPC Flow Logs for network traffic visibility.
* AWS Config for resource configuration tracking.
* Amazon CloudWatch for monitoring.
* AWS Security Hub for security posture management.
* VPC Reachability Analyzer for network path analysis.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Web Server Security Group

**Objective:** Allow public web traffic while restricting administrative access.

Requirements:

```text
HTTP:  TCP 80   0.0.0.0/0
HTTPS: TCP 443  0.0.0.0/0
SSH:   TCP 22   Administrator IP only
```

Tasks:

1. Create a Security Group.
2. Select the correct VPC.
3. Add HTTP inbound access.
4. Add HTTPS inbound access.
5. Restrict SSH access to a trusted IP.
6. Launch an EC2 instance using the Security Group.
7. Test web connectivity.
8. Verify administrative access.

**Expected Result:** The web server accepts HTTP and HTTPS traffic while administrative access remains restricted.

### 🖆 Exercise: Configure Three-Tier Security Groups

**Objective:** Implement application-tier isolation.

Create:

```text
Web Security Group
Application Security Group
Database Security Group
```

Requirements:

```text
Web:
Inbound TCP 443 from approved clients

Application:
Inbound TCP 8080 from Web Security Group

Database:
Inbound TCP 5432 from Application Security Group
```

Tasks:

1. Create three Security Groups.
2. Configure their inbound rules.
3. Associate each group with the appropriate resources.
4. Test web-to-application connectivity.
5. Test application-to-database connectivity.
6. Verify that direct web-to-database access is not permitted by the configured rules.

**Expected Result:** Each application tier communicates only through its intended network paths.

### 🖆 Exercise: Restrict Outbound Traffic

**Objective:** Apply controlled outbound access.

Tasks:

1. Create a dedicated Security Group.
2. Remove unnecessary outbound rules.
3. Allow HTTPS to the required destination.
4. Add DNS rules for the required resolver.
5. Test permitted connections.
6. Test connections that are not allowed.

**Expected Result:** The resource can access only the destinations and services permitted by its Security Group rules.

### 🖆 Exercise: Troubleshoot a Database Connection

**Objective:** Diagnose an application server that cannot connect to PostgreSQL.

Investigate:

1. Application Security Group.
2. Database Security Group.
3. Source Security Group reference.
4. Database port.
5. Network ACL rules.
6. Route table configuration.
7. Database availability.

**Expected Result:** Identify the missing or incorrect configuration and restore database connectivity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is an AWS Security Group?
2. At which networking level does a Security Group operate?
3. What does stateful firewall behavior mean?
4. What is the difference between inbound and outbound rules?
5. What is the default inbound behavior of a newly created Security Group?
6. Can Security Groups contain explicit deny rules?
7. Can an ENI have multiple Security Groups?
8. How are the rules from multiple associated Security Groups evaluated?
9. What is a Security Group reference?
10. How can Security Groups isolate application tiers?
11. What is the purpose of the default Security Group?
12. How does a Security Group differ from a network ACL?
13. Why should SSH access be restricted?
14. How do Security Groups handle return traffic?
15. Why should database access use an application Security Group reference?
16. What happens when no applicable allow rule exists?
17. Which AWS services can help audit Security Group configurations?
18. How can VPC Reachability Analyzer help troubleshoot connectivity?

### 🖆 Practical Knowledge Check

Design Security Groups for this application:

```text
Internet
   |
   v
Application Load Balancer
   |
   v
Web Servers
   |
   v
Application Servers
   |
   v
PostgreSQL Database
```

Requirements:

* Public HTTPS access to the load balancer.
* Web servers accept traffic only from the load balancer.
* Application servers accept traffic only from the web tier.
* PostgreSQL accepts traffic only from the application tier.
* Administrative access is restricted.
* Outbound rules are limited to required services.

Document:

* Security Group names.
* Inbound rules.
* Outbound rules.
* Protocols and ports.
* Source or destination references.
* The reason for each rule.

# 🗁 Summary

AWS Security Groups are stateful virtual firewalls that control inbound and outbound traffic for network interfaces.

Key concepts:

* Security Groups operate at the network interface level.
* They use allow rules rather than explicit deny rules.
* Inbound rules control incoming connections.
* Outbound rules control initiated outgoing connections.
* Security Groups are stateful.
* Return traffic for tracked connections is automatically permitted.
* Multiple Security Groups can be associated with a network interface.
* Their applicable allow rules are combined.
* Security Group references support communication between application tiers.
* The default Security Group is created automatically with every VPC.
* Security Groups and network ACLs provide different layers of network protection.
* Least-privilege rules reduce unnecessary network exposure.

Proper Security Group design is essential for protecting AWS workloads and controlling communication between application components.

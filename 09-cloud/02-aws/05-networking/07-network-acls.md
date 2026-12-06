# AWS Network Access Control Lists (Network ACLs)

A Network Access Control List (Network ACL or NACL) is a virtual firewall associated with an AWS VPC subnet. It controls inbound and outbound traffic entering or leaving that subnet.

Network ACLs provide subnet-level network access control. They can allow or deny traffic based on protocol, port range, and source or destination IP address.

Unlike Security Groups, Network ACLs are stateless. This means inbound and outbound traffic must be permitted independently, including return traffic.

Network ACLs provide an additional layer of network security alongside Security Groups and route tables.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Network ACLs are and how they work.
* The difference between Network ACLs and Security Groups.
* Inbound and outbound rules.
* Rule numbering and evaluation order.
* Default and custom Network ACLs.
* Subnet associations.
* Stateless traffic filtering.
* IPv4 and IPv6 rule configuration.
* Network ACL configuration using AWS Console and CLI.
* Network ACL troubleshooting and best practices.

# 🗁 Network ACL Fundamentals

### 🖆 What Is a Network ACL?

A Network ACL is a subnet-level traffic filtering mechanism in Amazon VPC.

It controls traffic entering and leaving an associated subnet.

Every VPC automatically receives a default Network ACL. Administrators can create additional custom Network ACLs and associate them with specific subnets.

Example:

```text
VPC
 |
 +---- Public Subnet
 |       |
 |       +---- Network ACL
 |               |
 |               +---- EC2 Instance
 |
 +---- Private Subnet
         |
         +---- Network ACL
                 |
                 +---- EC2 Instance
```

A Network ACL applies to traffic crossing the subnet boundary. It does not replace the resource-level protection provided by Security Groups.

### 🖆 Network ACL Characteristics

| Feature | Description |
|---|---|
| Security level | Subnet level |
| Firewall behavior | Stateless |
| Rule types | Allow and deny |
| Rule evaluation | Lowest numbered matching rule first |
| Default ACL | Allows all inbound and outbound traffic initially |
| Custom ACL | Initially denies traffic until rules are added |
| Association | One Network ACL per subnet |
| IPv4 | Supported |
| IPv6 | Supported with appropriate rules |

### 🖆 How Network ACLs Work

When traffic enters or leaves an associated subnet, AWS evaluates the applicable Network ACL rules.

```mermaid
flowchart TD
    A[Network Traffic] --> B[Subnet Boundary]
    B --> C[Network ACL]
    C --> D{Matching Rule}
    D -->|Allow| E[Continue Network Processing]
    D -->|Deny| F[Drop Traffic]
    E --> G[Route and Resource Security Controls]
```

If traffic is denied by a Network ACL, it cannot reach its destination through that subnet path.

# 🗁 Stateful vs Stateless Filtering

### 🖆 Stateless Firewall Behavior

Network ACLs are stateless.

They do not automatically remember connections or allow response traffic merely because the original request was permitted.

For example, suppose an EC2 instance receives an inbound HTTPS request.

```text
Inbound:
Client -> EC2
TCP 443
```

The inbound Network ACL must allow TCP port 443.

The EC2 instance sends a response:

```text
Outbound:
EC2 -> Client
TCP Ephemeral Port
```

The outbound Network ACL must also permit the response traffic.

### 🖆 Return Traffic and Ephemeral Ports

TCP clients generally use temporary source ports when establishing connections.

These are called ephemeral ports.

For example:

```text
Client:
203.0.113.10:51500

Server:
10.0.1.10:443
```

The connection can be represented as:

```text
Request:
203.0.113.10:51500 -> 10.0.1.10:443

Response:
10.0.1.10:443 -> 203.0.113.10:51500
```

The Network ACL must permit the response destination port, which is the client's ephemeral port.

The exact ephemeral port range depends on the client operating system and application environment.

### 🖆 Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Network interface | Subnet |
| Stateful | Yes | No |
| Allow rules | Yes | Yes |
| Deny rules | No | Yes |
| Rule evaluation | All applicable allow rules | Lowest numbered matching rule |
| Return traffic | Automatically permitted for tracked connections | Must be explicitly permitted |
| Association | ENI | Subnet |
| Typical purpose | Resource-level protection | Subnet-level traffic filtering |

### 🖆 Combined Security Architecture

```mermaid
flowchart TD
    A[Incoming Traffic] --> B[Network ACL]
    B --> C{Allowed?}
    C -->|No| D[Drop Traffic]
    C -->|Yes| E[Subnet Routing]
    E --> F[Security Group]
    F --> G{Allowed?}
    G -->|No| D
    G -->|Yes| H[Application]
```

Both controls must permit the relevant traffic for a connection to succeed.

# 🗁 Network ACL Rule Evaluation

### 🖆 Rule Numbers

Network ACL rules have numerical priorities.

AWS evaluates rules in ascending numerical order, starting with the lowest number.

For example:

```text
Rule Number    Type       Action
100            HTTP       ALLOW
110            HTTPS      ALLOW
120            SSH        DENY
*              ALL        DENY
```

The first matching rule determines the action.

### 🖆 First-Match Evaluation

Consider these inbound rules:

```text
Rule Number    Source          Port    Action
100            203.0.113.0/24  443     ALLOW
110            0.0.0.0/0       443     DENY
*              ALL             ALL     DENY
```

Traffic from `203.0.113.0/24` to TCP port 443 matches rule 100 and is allowed.

Traffic from another IPv4 range to TCP port 443 matches rule 110 and is denied.

### 🖆 Rule Number Priority

A lower rule number has higher evaluation priority.

Example:

```text
Rule 100: ALLOW HTTPS from 0.0.0.0/0
Rule 200: DENY HTTPS from 203.0.113.10/32
```

The request from `203.0.113.10` matches rule 100 first and is allowed.

The later deny rule is never evaluated for that packet.

To deny the specific address, place the deny rule before the broader allow rule.

```text
Rule 100: DENY HTTPS from 203.0.113.10/32
Rule 200: ALLOW HTTPS from 0.0.0.0/0
```

### 🖆 The Asterisk Rule

The asterisk (`*`) represents the final default rule.

It applies when no numbered rule matches.

For a custom Network ACL, unmatched traffic is denied by the default rule.

The asterisk rule cannot be removed or modified.

# 🗁 Default Network ACL

### 🖆 What Is the Default Network ACL?

Every VPC has a default Network ACL.

When created, it allows all inbound and outbound IPv4 traffic and, where applicable, IPv6 traffic through its corresponding rules.

Example:

**Inbound rules:**

```text
Rule Number    Protocol    Source       Action
100            ALL         0.0.0.0/0    ALLOW
*              ALL         ALL          DENY
```

**Outbound rules:**

```text
Rule Number    Protocol    Destination  Action
100            ALL         0.0.0.0/0     ALLOW
*              ALL         ALL           DENY
```

The default Network ACL also includes corresponding IPv6 allow rules when IPv6 is configured.

### 🖆 Default Network ACL Behavior

* Automatically created with the VPC.
* Associated with subnets unless another Network ACL is explicitly associated.
* Allows all traffic through its initial numbered rules.
* Supports both inbound and outbound filtering.
* Cannot be deleted.

### 🖆 Default Network ACL Best Practices

* Review its rules before production deployment.
* Avoid assuming it provides restrictive filtering.
* Use custom Network ACLs when subnet-level filtering is required.
* Keep Security Groups configured independently.
* Document any changes to default rules.

# 🗁 Custom Network ACL

### 🖆 What Is a Custom Network ACL?

A custom Network ACL is created by an administrator to apply specific subnet-level traffic filtering.

Unlike the default Network ACL, a new custom Network ACL initially denies inbound and outbound traffic until explicit allow rules are added.

Example:

```text
Custom Network ACL

Inbound:
100 - ALLOW HTTPS
110 - ALLOW SSH from approved IP
*   - DENY ALL

Outbound:
100 - ALLOW HTTPS
110 - ALLOW required ephemeral ports
*   - DENY ALL
```

A custom Network ACL can be associated with multiple subnets in the same VPC.

### 🖆 Custom Network ACL Use Cases

* Restricting traffic to database subnets.
* Blocking known unwanted IP ranges.
* Applying subnet-level traffic policies.
* Isolating sensitive application environments.
* Adding broad network restrictions as an additional security layer.

### 🖆 Custom Network ACL Architecture

```mermaid
flowchart TD
    A[VPC] --> B[Public Subnet]
    A --> C[Application Subnet]
    A --> D[Database Subnet]

    B --> E[Public Network ACL]
    C --> F[Application Network ACL]
    D --> G[Database Network ACL]
```

Different subnet types can use different Network ACL policies.

# 🗁 Inbound Rules

### 🖆 What Are Inbound Rules?

Inbound rules control traffic entering a subnet.

Each inbound rule defines:

* Rule number.
* Protocol.
* Port range or ICMP type and code.
* Source CIDR.
* Allow or deny action.

Example:

```text
Rule Number    Protocol    Port    Source          Action
100            TCP         80      0.0.0.0/0       ALLOW
110            TCP         443     0.0.0.0/0       ALLOW
120            TCP         22      203.0.113.10/32 ALLOW
*              ALL         ALL     ALL             DENY
```

### 🖆 Allow HTTP Traffic

```text
Rule Number: 100
Protocol: TCP
Port Range: 80
Source: 0.0.0.0/0
Action: ALLOW
```

### 🖆 Allow HTTPS Traffic

```text
Rule Number: 110
Protocol: TCP
Port Range: 443
Source: 0.0.0.0/0
Action: ALLOW
```

### 🖆 Restrict SSH Access

```text
Rule Number: 120
Protocol: TCP
Port Range: 22
Source: 203.0.113.10/32
Action: ALLOW
```

### 🖆 Deny an IP Address

```text
Rule Number: 90
Protocol: ALL
Port Range: ALL
Source: 198.51.100.25/32
Action: DENY
```

The deny rule must have a lower number than any broader allow rule that would otherwise match the traffic.

# 🗁 Outbound Rules

### 🖆 What Are Outbound Rules?

Outbound rules control traffic leaving a subnet.

Each outbound rule specifies:

* Rule number.
* Protocol.
* Port range or ICMP type and code.
* Destination CIDR.
* Allow or deny action.

Example:

```text
Rule Number    Protocol    Port    Destination     Action
100            TCP         443     0.0.0.0/0       ALLOW
110            UDP         53      10.0.0.10/32    ALLOW
*              ALL         ALL     ALL             DENY
```

### 🖆 Allow HTTPS Outbound Traffic

```text
Rule Number: 100
Protocol: TCP
Port Range: 443
Destination: 0.0.0.0/0
Action: ALLOW
```

### 🖆 Allow DNS Outbound Traffic

```text
Rule Number: 110
Protocol: UDP
Port Range: 53
Destination: 10.0.0.10/32
Action: ALLOW
```

### 🖆 Allow Ephemeral Return Traffic

For a subnet containing servers that receive inbound HTTPS connections, outbound responses need to reach the clients' ephemeral ports.

Example:

```text
Rule Number: 120
Protocol: TCP
Port Range: 1024-65535
Destination: 0.0.0.0/0
Action: ALLOW
```

This is an illustrative broad ephemeral-port range, not a universal requirement. Choose the appropriate range based on the client operating systems and connection architecture.

### 🖆 Ephemeral Ports for Outbound Client Connections

When a resource initiates an outbound TCP connection, its source port is generally ephemeral.

For example:

```text
Private EC2:
10.0.2.10:53000

External Server:
198.51.100.20:443
```

The response arrives at:

```text
198.51.100.20:443
    |
    v
10.0.2.10:53000
```

The inbound Network ACL must allow the relevant ephemeral destination port range for the return traffic.

# 🗁 Network ACL Subnet Associations

### 🖆 What Is a Subnet Association?

A Network ACL must be associated with a subnet to apply its rules.

Each subnet is associated with exactly one Network ACL at a time.

A Network ACL can be associated with multiple subnets in the same VPC.

### 🖆 Association Architecture

```mermaid
flowchart TD
    A[Network ACL] --> B[Public Subnet A]
    A --> C[Public Subnet B]
    D[Database Network ACL] --> E[Database Subnet A]
    D --> F[Database Subnet B]
```

### 🖆 Default Association

When a subnet is created, it is automatically associated with the VPC's default Network ACL unless a different association is configured.

### 🖆 Changing a Subnet Association

A subnet can be moved from one Network ACL to another by replacing its existing association.

The new Network ACL rules immediately become applicable to traffic crossing the subnet boundary.

Before changing an association, verify that the new rules permit all required traffic, including return traffic.

# 🗁 Network ACL and IPv4 and IPv6

### 🖆 IPv4 Rules

IPv4 rules use IPv4 CIDR ranges.

Examples:

```text
0.0.0.0/0
10.0.0.0/16
203.0.113.10/32
```

### 🖆 IPv6 Rules

IPv6 rules use IPv6 CIDR ranges.

Examples:

```text
::/0
2001:db8:1234::/48
2001:db8:1234::10/128
```

### 🖆 IPv4 and IPv6 Rule Independence

IPv4 and IPv6 are separate network protocols.

An IPv4 allow rule does not automatically permit IPv6 traffic.

Likewise, an IPv6 rule does not permit IPv4 traffic.

If a subnet supports both address families, configure the necessary rules for both.

### 🖆 IPv6 Example

Allow inbound HTTPS from any IPv6 address:

```text
Rule Number: 100
Protocol: TCP
Port: 443
Source: ::/0
Action: ALLOW
```

Allow outbound HTTPS to any IPv6 address:

```text
Rule Number: 100
Protocol: TCP
Port: 443
Destination: ::/0
Action: ALLOW
```

Remember to configure the appropriate return-traffic rules because Network ACLs are stateless.

# 🗁 Creating a Network ACL

### 🖆 Prerequisites

Prepare:

* An existing VPC.
* One or more subnets.
* Required inbound traffic policies.
* Required outbound traffic policies.
* IPv4 and IPv6 CIDR ranges where applicable.
* Required ephemeral port ranges.

### 🖆 Create a Network ACL Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Network ACLs.
4. Choose Create network ACL.
5. Enter a name.
6. Select the VPC.
7. Choose Create network ACL.
8. Select the new Network ACL.
9. Add inbound rules.
10. Add outbound rules.
11. Associate the required subnets.

### 🖆 Create a Network ACL Using AWS CLI

```bash
aws ec2 create-network-acl \
  --vpc-id vpc-0123456789abcdef0
```

The response contains a Network ACL ID.

Example:

```text
acl-0123456789abcdef0
```

### 🖆 Add a Name Tag

```bash
aws ec2 create-tags \
  --resources acl-0123456789abcdef0 \
  --tags Key=Name,Value=public-network-acl
```

# 🗁 Configuring Network ACL Rules Using AWS CLI

### 🖆 Add an Inbound HTTP Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --ingress \
  --rule-number 100 \
  --protocol 6 \
  --port-range From=80,To=80 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow
```

Protocol number `6` represents TCP.

### 🖆 Add an Inbound HTTPS Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --ingress \
  --rule-number 110 \
  --protocol 6 \
  --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow
```

### 🖆 Add an Inbound SSH Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --ingress \
  --rule-number 120 \
  --protocol 6 \
  --port-range From=22,To=22 \
  --cidr-block 203.0.113.10/32 \
  --rule-action allow
```

### 🖆 Add an Outbound HTTPS Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --egress \
  --rule-number 100 \
  --protocol 6 \
  --port-range From=443,To=443 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow
```

### 🖆 Add an Outbound Ephemeral Port Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --egress \
  --rule-number 120 \
  --protocol 6 \
  --port-range From=1024,To=65535 \
  --cidr-block 0.0.0.0/0 \
  --rule-action allow
```

This example permits a broad ephemeral-port range for outbound response traffic.

### 🖆 Add a Deny Rule

```bash
aws ec2 create-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --ingress \
  --rule-number 90 \
  --protocol 6 \
  --port-range From=443,To=443 \
  --cidr-block 198.51.100.25/32 \
  --rule-action deny
```

The deny rule must precede any broader matching allow rule.

### 🖆 Inspect Network ACLs

```bash
aws ec2 describe-network-acls
```

Inspect one Network ACL:

```bash
aws ec2 describe-network-acls \
  --network-acl-ids acl-0123456789abcdef0
```

### 🖆 Inspect Network ACL Associations

The `describe-network-acls` response includes subnet associations and their association IDs.

### 🖆 Replace a Network ACL Association

```bash
aws ec2 replace-network-acl-association \
  --association-id aclassoc-0123456789abcdef0 \
  --network-acl-id acl-0123456789abcdef0
```

### 🖆 Delete a Network ACL Entry

```bash
aws ec2 delete-network-acl-entry \
  --network-acl-id acl-0123456789abcdef0 \
  --ingress \
  --rule-number 120
```

For an outbound rule, use `--egress` instead of `--ingress`.

### 🖆 Delete a Network ACL

```bash
aws ec2 delete-network-acl \
  --network-acl-id acl-0123456789abcdef0
```

A Network ACL cannot be deleted while it is associated with subnets. Reassociate those subnets with another Network ACL first. The default Network ACL cannot be deleted.

# 🗁 Network ACL Design Examples

### 🖆 Public Subnet Network ACL

A public subnet may host web servers or load balancers that receive internet traffic.

Illustrative inbound policy:

```text
Rule    Protocol    Port       Source          Action
100     TCP         80         0.0.0.0/0       ALLOW
110     TCP         443        0.0.0.0/0       ALLOW
120     TCP         1024-65535 0.0.0.0/0       ALLOW
*       ALL         ALL        ALL             DENY
```

Illustrative outbound policy:

```text
Rule    Protocol    Port       Destination     Action
100     TCP         80         0.0.0.0/0       ALLOW
110     TCP         443        0.0.0.0/0       ALLOW
120     TCP         1024-65535 0.0.0.0/0       ALLOW
*       ALL         ALL        ALL             DENY
```

These are example rules, not a complete production policy. The required ephemeral-port ranges and other service traffic must be determined from the actual connection flows.

### 🖆 Private Application Subnet Network ACL

A private application subnet might accept application traffic from a web subnet.

Illustrative inbound policy:

```text
Rule    Protocol    Port    Source          Action
100     TCP         8080    10.0.1.0/24     ALLOW
*       ALL         ALL     ALL             DENY
```

Illustrative outbound policy:

```text
Rule    Protocol    Port       Destination     Action
100     TCP         443        0.0.0.0/0       ALLOW
110     TCP         1024-65535 10.0.1.0/24     ALLOW
*       ALL         ALL        ALL             DENY
```

The policy must also permit the required return traffic for connections initiated by the web tier. The example should be extended with appropriate rules for the actual application flow.

### 🖆 Database Subnet Network ACL

A database subnet should accept only required database traffic.

Illustrative inbound policy:

```text
Rule    Protocol    Port    Source          Action
100     TCP         5432    10.0.2.0/24     ALLOW
*       ALL         ALL     ALL             DENY
```

Illustrative outbound policy:

```text
Rule    Protocol    Port       Destination     Action
100     TCP         1024-65535 10.0.2.0/24     ALLOW
*       ALL         ALL        ALL             DENY
```

The outbound rule shown is an example of permitting responses to clients in the application subnet. Additional rules may be needed for DNS, monitoring, backups, and other required services.

# 🗁 Network ACL Troubleshooting

### 🖆 Common Problems

**Inbound Connection Is Blocked**

Possible causes:

* Missing inbound allow rule.
* Incorrect source CIDR.
* Incorrect protocol.
* Incorrect destination port.
* Earlier deny rule matches the traffic.

Solution:

1. Inspect inbound rules.
2. Verify rule numbers.
3. Check the source address.
4. Confirm the protocol and port.
5. Review the first matching rule.

**Response Traffic Is Blocked**

Possible causes:

* Missing outbound ephemeral-port rule.
* Incorrect destination CIDR.
* Missing inbound ephemeral-port rule for outbound-initiated connections.
* Incorrect protocol or port range.

Solution:

1. Identify which side initiated the connection.
2. Inspect the request direction.
3. Identify the response direction.
4. Check the applicable ephemeral-port range.
5. Add the required allow rule.

**Traffic Is Blocked by an Earlier Rule**

Possible cause:

A broad allow rule appears before a more specific deny rule.

Solution:

1. Review rule numbers.
2. Move the specific deny rule to a lower number.
3. Ensure the intended traffic matches the correct rule.
4. Retest the connection.

**IPv6 Connectivity Fails**

Possible causes:

* Missing IPv6 inbound rule.
* Missing IPv6 outbound rule.
* Incorrect IPv6 CIDR.
* IPv4 rules configured without corresponding IPv6 rules.
* Missing IPv6 routing.

Solution:

1. Inspect IPv6 rules.
2. Verify the IPv6 CIDR.
3. Check route tables.
4. Inspect Security Groups.
5. Test IPv6 connectivity separately.

**Subnet Connectivity Fails After Association Change**

Possible causes:

* The new Network ACL has restrictive rules.
* Required ephemeral-port traffic is missing.
* Required application ports are not allowed.
* The wrong subnet association was replaced.

Solution:

1. Verify the subnet's current Network ACL.
2. Inspect inbound and outbound rules.
3. Compare the rules against required traffic flows.
4. Restore the previous association if necessary.
5. Apply corrected rules and retest.

### 🖆 Troubleshooting Commands

List Network ACLs:

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect a subnet:

```bash
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0
```

Inspect Security Groups:

```bash
aws ec2 describe-security-groups \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

### 🖆 VPC Flow Logs

VPC Flow Logs provide information about IP traffic going to and from network interfaces.

They help identify traffic that is accepted or rejected at the network interface level.

Flow Logs can be created for:

* VPCs.
* Subnets.
* Network interfaces.

Use Flow Logs alongside Network ACL rules, Security Groups, and route table configuration when diagnosing network issues.

# 🗁 Network ACL Best Practices

### 🖆 Rule Design

* Use meaningful rule numbers.
* Leave gaps between rule numbers to support future changes.
* Place specific deny rules before broader allow rules.
* Permit only required protocols and ports.
* Configure inbound and outbound rules independently.
* Account for ephemeral ports.
* Configure IPv4 and IPv6 rules separately.

### 🖆 Security

* Apply restrictive policies to sensitive subnets.
* Avoid unnecessary public access.
* Deny known unwanted traffic where appropriate.
* Use Security Groups for resource-level protection.
* Review custom Network ACL rules regularly.
* Document why each rule exists.

### 🖆 Availability

* Validate return traffic before deploying restrictive policies.
* Test rule changes in non-production environments.
* Review subnet associations before replacing them.
* Maintain rollback procedures.
* Monitor rejected traffic.

### 🖆 Administration

* Use consistent naming conventions.
* Maintain separate policies for different subnet roles.
* Use Infrastructure as Code for repeatable configurations.
* Audit configuration changes with CloudTrail.
* Use VPC Flow Logs for traffic visibility.
* Review Network ACL rules periodically.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Custom Network ACL

**Objective:** Create a custom Network ACL for a public subnet.

Requirements:

```text
VPC: 10.0.0.0/16
Public Subnet: 10.0.1.0/24
```

Tasks:

1. Create a custom Network ACL.
2. Add inbound HTTP and HTTPS allow rules.
3. Add the required outbound rules.
4. Associate the Network ACL with the public subnet.
5. Test HTTP connectivity.
6. Test HTTPS connectivity.
7. Verify that unmatched traffic is denied.

**Expected Result:** The subnet permits only the configured traffic.

### 🖆 Exercise: Configure Stateless Return Traffic

**Objective:** Understand how Network ACLs handle return traffic.

Tasks:

1. Allow inbound HTTPS traffic.
2. Configure the corresponding outbound ephemeral-port rule.
3. Associate the Network ACL with a test subnet.
4. Test an HTTPS connection from an external client.
5. Remove the outbound ephemeral-port rule.
6. Test the connection again.
7. Restore the required rule.

**Expected Result:** You should understand why a stateless Network ACL requires explicit return-traffic permissions.

### 🖆 Exercise: Configure Allow and Deny Rules

**Objective:** Understand first-match rule evaluation.

Tasks:

1. Create a custom Network ACL.
2. Add a deny rule for one test IP.
3. Add a broader allow rule.
4. Verify that the specific IP is denied.
5. Change the rule numbers so the allow rule is evaluated first.
6. Test the behavior again.

**Expected Result:** You should observe how rule priority determines the action.

### 🖆 Exercise: Secure a Three-Tier Application

**Objective:** Apply subnet-level filtering to a multi-tier application.

Architecture:

```text
Public Subnet
    |
    v
Application Subnet
    |
    v
Database Subnet
```

Tasks:

1. Create a custom Network ACL for each subnet.
2. Allow required web traffic.
3. Allow required application traffic.
4. Allow database traffic only from the application subnet.
5. Configure return-traffic rules.
6. Associate each Network ACL with its subnet.
7. Test the permitted communication paths.
8. Test blocked communication paths.

**Expected Result:** Each subnet has an appropriate network filtering policy.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a Network ACL?
2. At which networking level does a Network ACL operate?
3. What does stateless filtering mean?
4. How does a Network ACL differ from a Security Group?
5. What is the purpose of inbound rules?
6. What is the purpose of outbound rules?
7. How are Network ACL rules evaluated?
8. What does the asterisk rule represent?
9. What happens when no numbered rule matches?
10. What is the default behavior of a newly created custom Network ACL?
11. How many Network ACLs can be associated with one subnet at a time?
12. Can one Network ACL be associated with multiple subnets?
13. Why are ephemeral ports important?
14. Why must return traffic be explicitly permitted?
15. How do IPv4 and IPv6 rules differ?
16. What happens when a broad allow rule precedes a specific deny rule?
17. How can VPC Flow Logs help troubleshoot Network ACL problems?
18. Why should restrictive Network ACL changes be tested before production deployment?

### 🖆 Practical Knowledge Check

Design a Network ACL policy for this architecture:

```text
VPC: 10.0.0.0/16

Public Subnet:
10.0.1.0/24

Application Subnet:
10.0.2.0/24

Database Subnet:
10.0.3.0/24
```

Requirements:

* Public subnet accepts HTTP and HTTPS.
* Application subnet accepts TCP 8080 from the public subnet.
* Database subnet accepts TCP 5432 from the application subnet.
* Return traffic is explicitly permitted.
* Unmatched traffic is denied.
* IPv4 and IPv6 policies are considered separately.

Document:

* Inbound rules.
* Outbound rules.
* Rule numbers.
* Protocols and ports.
* Source and destination CIDRs.
* Ephemeral-port requirements.
* The purpose of each rule.

# 🗁 Summary

Network ACLs are stateless subnet-level firewalls used to control inbound and outbound traffic in Amazon VPC.

Key concepts:

* Network ACLs are associated with subnets.
* Each subnet has one associated Network ACL at a time.
* A Network ACL can protect multiple subnets.
* Network ACLs support both allow and deny rules.
* Rules are evaluated in ascending numerical order.
* The first matching rule determines the action.
* Unmatched traffic is denied by the final asterisk rule.
* Network ACLs are stateless.
* Return traffic must be explicitly permitted.
* Ephemeral ports are important for connection responses.
* IPv4 and IPv6 rules must be configured independently.
* Security Groups provide an additional stateful, resource-level security layer.
* VPC Flow Logs help investigate network traffic.

Network ACLs provide an additional subnet-level security boundary and work alongside route tables and Security Groups to control VPC traffic.

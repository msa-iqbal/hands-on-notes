# Security Rules

Security rules define which network connections are permitted or denied within a cloud environment.

They form the foundation of network access control by specifying the conditions under which traffic can enter, leave, or move between network resources.

In cloud architecture, security rules are implemented through security groups, network access control lists, network security groups, firewall policies, and centralized security services.

A properly designed security-rule system follows the principle of least privilege: allow only the communication required for legitimate business operations.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand network security rules.
* Identify the components of a security rule.
* Configure ingress and egress rules.
* Understand rule priorities and evaluation.
* Differentiate allow, deny, and reject actions.
* Understand CIDR-based access control.
* Design rules for multi-tier applications.
* Understand cloud-specific security-rule implementations.
* Manage security rules using command-line tools.
* Troubleshoot rule conflicts and connectivity failures.

# 🗁 What Are Security Rules?

A security rule is a policy that defines whether network traffic should be allowed or blocked based on specified conditions.

A rule can evaluate information such as:

* Source IP address or CIDR range.
* Destination IP address or CIDR range.
* Source port.
* Destination port.
* Network protocol.
* Traffic direction.
* Network interface or subnet.
* Application or service identity, where supported.
* Connection state, where supported.
* Rule priority.

Example:

```text
Rule Name: Allow-HTTPS

Direction: Inbound
Source: 0.0.0.0/0
Protocol: TCP
Destination Port: 443
Action: Allow
```

This rule permits HTTPS traffic from IPv4 sources to the protected resource, subject to the remaining network and application controls.

# 🗁 Components of a Security Rule

A security rule commonly contains several fields.

| Component | Description | Example |
|---|---|---|
| Name | Identifies the rule | Allow-HTTPS |
| Direction | Traffic direction | Inbound |
| Source | Origin of traffic | 192.0.2.0/24 |
| Destination | Traffic target | 10.0.2.10 |
| Protocol | Network or transport protocol | TCP |
| Source port | Originating transport port | Any |
| Destination port | Service port | 443 |
| Action | Traffic decision | Allow |
| Priority | Evaluation order or precedence | 100 |
| Description | Business purpose | Public web access |

Not every cloud provider exposes all these fields in every security-rule service.

# 🗁 Ingress Security Rules

Ingress rules control traffic entering a protected resource, network interface, subnet, or network boundary.

Example:

```text
Source: 192.0.2.0/24
Destination: Application Server
Protocol: TCP
Port: 443
Action: Allow
```

Typical ingress requirements include:

* Public HTTPS access to web applications.
* Application traffic from load balancers.
* Database connections from approved application servers.
* Administrative access from trusted networks.
* Health-check traffic from approved monitoring sources.

Example architecture:

```mermaid
flowchart TD
    Internet["Internet Users"]
    Firewall["Ingress Security Rules"]
    LB["Public Load Balancer"]
    App["Private Application Server"]
    DB["Private Database"]

    Internet -->|"TCP 443"| Firewall
    Firewall --> LB
    LB -->|"TCP 8080"| App
    App -->|"TCP 5432"| DB
```

# 🗁 Egress Security Rules

Egress rules control traffic leaving a protected resource or network boundary.

Example:

```text
Source: Application Server
Destination: Approved API Network
Protocol: TCP
Port: 443
Action: Allow
```

Typical egress requirements include:

* HTTPS access to external APIs.
* DNS queries to approved resolvers.
* Application-to-database communication.
* Software repository access.
* Monitoring and logging endpoints.
* Private cloud service communication.

A restrictive egress policy should be designed around documented application dependencies.

Blocking all outbound traffic without identifying those dependencies can break software updates, authentication, monitoring, DNS, and application integrations.

# 🗁 Allow, Deny, and Reject Actions

Security rules commonly support different traffic actions.

**Allow**

Permits traffic that matches the rule.

**Deny or Drop**

Blocks matching traffic, usually without sending an explicit response.

**Reject**

Blocks matching traffic and may send a response indicating that the connection or packet was rejected.

The exact actions and their behavior depend on the firewall implementation.

| Action | Behavior | Common purpose |
|---|---|---|
| Allow | Permits matching traffic | Authorized communication |
| Deny | Silently blocks matching traffic | Restrict unauthorized access |
| Reject | Blocks and returns an explicit response where supported | Explicitly refuse connections |

# 🗁 Protocol Selection

Security rules specify which network protocols are permitted.

Common protocols include:

| Protocol | Number | Common use |
|---|---:|---|
| ICMP | 1 | Network diagnostics |
| TCP | 6 | HTTP, HTTPS, SSH, databases |
| UDP | 17 | DNS, DHCP, real-time communication |
| ICMPv6 | 58 | IPv6 diagnostics and control |

A rule that permits TCP does not automatically permit UDP traffic on the same port number.

Similarly, IPv4 and IPv6 traffic may require separate address ranges and policy configurations.

# 🗁 Common Port-Based Rules

Common application ports include:

| Service | Protocol | Port |
|---|---|---:|
| SSH | TCP | 22 |
| DNS | UDP/TCP | 53 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| SMTP submission | TCP | 587 |
| RDP | TCP | 3389 |
| MySQL | TCP | 3306 |
| PostgreSQL | TCP | 5432 |
| MongoDB | TCP | 27017 |
| Redis | TCP | 6379 |

A port should only be opened when the corresponding service is required.

Opening a port does not guarantee that the service is running or properly secured.

# 🗁 Source and Destination CIDR Rules

CIDR notation allows security rules to represent individual addresses or address ranges.

Examples:

| CIDR | Meaning |
|---|---|
| 192.0.2.10/32 | One IPv4 address |
| 192.0.2.0/24 | IPv4 subnet |
| 10.0.0.0/8 | Large private IPv4 range |
| 0.0.0.0/0 | All IPv4 addresses |
| 2001:db8::1/128 | One IPv6 address |
| 2001:db8::/32 | IPv6 address range |
| ::/0 | All IPv6 addresses |

For administrative services, use a specific trusted source range rather than exposing the service to all internet addresses.

For example:

```text
Preferred:
SSH TCP 22
Source: 192.0.2.10/32

Avoid when unnecessary:
SSH TCP 22
Source: 0.0.0.0/0
```

The example addresses belong to documentation ranges and should be replaced with actual approved network ranges in a real environment.

# 🗁 Rule Priority and Evaluation

Security rules may use priorities to determine which rule takes precedence.

In a priority-based system, a lower numerical value may represent higher priority.

Example:

| Priority | Source | Port | Action |
|---:|---|---:|---|
| 100 | Admin Network | 22 | Allow |
| 200 | Internet | 22 | Deny |
| 300 | Internet | 443 | Allow |
| Default | Any | Any | Deny |

The effective result depends on the provider's rule evaluation model.

Different systems use different mechanisms:

* Priority-based evaluation.
* Ordered access-control lists.
* First-match processing.
* Explicit deny precedence.
* Implicit default rules.
* Hierarchical policy inheritance.

Never assume that rules are evaluated identically across cloud providers.

# 🗁 Default Security Rules

Cloud platforms may create default security rules when a security group or network security group is created.

These rules can include:

* Allow traffic within the same security group.
* Allow traffic within a virtual network.
* Allow outbound internet traffic.
* Deny unmatched inbound traffic.
* Provider-managed platform communication.

Default rules vary by product and configuration.

Always inspect the effective rules instead of assuming that a newly created security group has no permissions.

# 🗁 Stateful Security Rules

Stateful security rules track established connections.

For example:

```text
Application → Database
TCP 5432: Allowed

Database → Application
Established response: Allowed
```

The firewall generally permits the return traffic associated with the approved connection without requiring a separate reverse-direction allow rule.

AWS Security Groups are an example of stateful filtering.

# 🗁 Stateless Security Rules

Stateless security rules evaluate each packet independently.

For example, an outbound connection might require:

```text
Outbound:
Application → External API
TCP 443: Allow
```

The corresponding return traffic may require an explicit inbound rule for the relevant source and destination port ranges.

AWS Network ACLs are an example of stateless filtering.

When configuring stateless rules, consider ephemeral ports used by clients for return traffic.

# 🗁 Security Groups and Network ACLs

Cloud environments may provide both resource-level and subnet-level security controls.

| Feature | Security Group | Network ACL |
|---|---|---|
| Typical scope | Network interface or resource | Subnet |
| Stateful | Commonly yes | Commonly no |
| Rule evaluation | Product-specific | Often ordered |
| Return traffic | Automatically handled for tracked connections | Requires appropriate reverse rules |
| Primary purpose | Resource-level access control | Subnet-level traffic filtering |

In AWS:

* Security Groups are stateful.
* Network ACLs are stateless.
* Both can be used together.
* Traffic must satisfy all applicable network controls.

# 🗁 AWS Security Group Rules

AWS Security Groups control inbound and outbound traffic for supported resources and network interfaces.

**Create a Security Group**

```bash
aws ec2 create-security-group \
  --group-name web-security-group \
  --description "Web application security group" \
  --vpc-id vpc-xxxxxxxx
```

**Add an inbound HTTPS rule**

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

**Allow SSH from an approved address**

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp \
  --port 22 \
  --cidr 192.0.2.10/32
```

**Add an outbound HTTPS rule**

```bash
aws ec2 authorize-security-group-egress \
  --group-id sg-xxxxxxxx \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

**Inspect Security Group rules**

```bash
aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx
```

AWS Security Groups support allow rules rather than explicit deny rules. Unmatched traffic is not permitted by the security group.

When modifying egress permissions, account for the default outbound rules and remove unnecessary permissions where a restrictive policy is required.

# 🗁 AWS Network ACL Rules

Network ACLs provide stateless subnet-level traffic filtering.

Example:

| Rule number | Direction | Protocol | Port | Source | Action |
|---:|---|---|---:|---|---|
| 100 | Inbound | TCP | 443 | 0.0.0.0/0 | Allow |
| 110 | Inbound | TCP | 1024-65535 | 0.0.0.0/0 | Allow |
| 100 | Outbound | TCP | 443 | 0.0.0.0/0 | Allow |
| 110 | Outbound | TCP | 1024-65535 | 0.0.0.0/0 | Allow |
| * | Both | Any | Any | Any | Deny |

These example rules illustrate return-traffic considerations. Production rules should be restricted to the actual client ranges, destination ranges, and connection requirements.

List Network ACLs:

```bash
aws ec2 describe-network-acls
```

Inspect a specific ACL:

```bash
aws ec2 describe-network-acls \
  --network-acl-ids acl-xxxxxxxx
```

# 🗁 Azure Network Security Group Rules

Azure Network Security Groups contain inbound and outbound security rules.

Rules can specify:

* Source.
* Source port range.
* Destination.
* Destination port range.
* Protocol.
* Direction.
* Priority.
* Access action.

**Create an NSG**

```bash
az network nsg create \
  --resource-group rg-network \
  --name application-nsg \
  --location eastus
```

**Create an inbound HTTPS rule**

```bash
az network nsg rule create \
  --resource-group rg-network \
  --nsg-name application-nsg \
  --name Allow-HTTPS \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 443
```

**Create an inbound SSH rule for an administrator**

```bash
az network nsg rule create \
  --resource-group rg-network \
  --nsg-name application-nsg \
  --name Allow-Admin-SSH \
  --priority 110 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes 192.0.2.10/32 \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 22
```

**Inspect rules**

```bash
az network nsg rule list \
  --resource-group rg-network \
  --nsg-name application-nsg \
  --output table
```

Azure NSGs are stateful. Their priority values determine rule precedence, with lower numbers evaluated before higher numbers.

# 🗁 Azure Service Tags

Azure service tags represent groups of IP address prefixes associated with supported Azure services.

Examples include:

* `Internet`
* `VirtualNetwork`
* `AzureLoadBalancer`
* Service-specific tags such as supported storage or management services.

Service tags simplify rule management because administrators do not need to maintain every underlying IP address manually.

Example:

```text
Source: AzureLoadBalancer
Destination Port: Application Health Check Port
Protocol: TCP
Action: Allow
```

Service tag membership is managed by Microsoft and can change over time.

# 🗁 Google Cloud Firewall Rules

Google Cloud VPC firewall rules control ingress and egress traffic.

Rules can contain:

* Direction.
* Priority.
* Action.
* Protocols and ports.
* Source ranges.
* Destination ranges.
* Target tags.
* Supported target service accounts.
* Logging configuration.

**Create an ingress HTTPS rule**

```bash
gcloud compute firewall-rules create allow-https-ingress \
  --network=production-vpc \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

**Create an SSH rule for an administrator**

```bash
gcloud compute firewall-rules create allow-admin-ssh \
  --network=production-vpc \
  --direction=INGRESS \
  --priority=900 \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=192.0.2.10/32 \
  --target-tags=admin-server
```

**Create an egress HTTPS rule**

```bash
gcloud compute firewall-rules create allow-https-egress \
  --network=production-vpc \
  --direction=EGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:443 \
  --destination-ranges=0.0.0.0/0 \
  --target-tags=application-server
```

**List firewall rules**

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Google Cloud firewall rules are stateful. Applicable hierarchical firewall policies and other network security controls can also affect the final traffic decision.

# 🗁 Security Rules for a Three-Tier Application

A three-tier application typically contains:

* Web tier.
* Application tier.
* Database tier.

Each tier should communicate only with its approved dependencies.

Example security policy:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---:|---|
| Internet | Web tier | TCP | 443 | Allow |
| Load balancer | Web tier | TCP | 8080 | Allow |
| Web tier | Application tier | TCP | 8080 | Allow |
| Application tier | Database | TCP | 5432 | Allow |
| Admin network | Management endpoint | TCP | 22 | Allow |
| Internet | Database | TCP | 5432 | Deny |
| Internet | Application tier | Any | Any | Deny |

Architecture:

```mermaid
flowchart TD
    Internet["Internet"]
    WAF["Web Application Firewall"]
    LB["Load Balancer"]
    Web["Web Tier"]
    App["Application Tier"]
    DB["Database Tier"]
    Admin["Admin Network"]

    Internet -->|"HTTPS 443"| WAF
    WAF --> LB
    LB -->|"Approved Backend Port"| Web
    Web -->|"Application Port"| App
    App -->|"Database Port 5432"| DB
    Admin -->|"Restricted SSH or Management"| Web
```

The actual source and destination identities should be implemented using the cloud provider's supported security-group references, service identities, subnet ranges, or other appropriate mechanisms.

# 🗁 Security Rules for Microservices

Microservice architectures require communication between multiple services.

Example:

```mermaid
flowchart TD
    Gateway["API Gateway"]
    Auth["Authentication Service"]
    User["User Service"]
    Order["Order Service"]
    Payment["Payment Service"]
    DB["Database"]

    Gateway -->|"HTTPS"| Auth
    Gateway -->|"HTTPS"| User
    Gateway -->|"HTTPS"| Order
    Order -->|"HTTPS"| Payment
    User -->|"Approved DB Port"| DB
    Order -->|"Approved DB Port"| DB
```

Security-rule design should consider:

* Service-to-service communication.
* Internal API ports.
* Database dependencies.
* Message broker communication.
* Monitoring endpoints.
* Service discovery.
* Administrative access.

Avoid opening all ports between application subnets merely because the services belong to the same environment.

# 🗁 Security Rules and IPv6

IPv6 requires explicit consideration in network security policies.

Common IPv6 ranges include:

* `::1/128` — loopback.
* `fe80::/10` — link-local.
* `fc00::/7` — unique local addresses.
* `2000::/3` — global unicast address space.
* `::/0` — all IPv6 addresses.

An IPv4 rule does not automatically control IPv6 traffic.

For internet-facing services, review both address families and ensure that IPv6 security rules are consistent with the intended policy.

# 🗁 Security Rules and DNS

DNS is a critical dependency for many applications.

A restrictive firewall policy can accidentally block DNS resolution.

Common DNS traffic:

```text
UDP 53
TCP 53
```

DNS over HTTPS commonly uses TCP 443, while DNS over TLS commonly uses TCP 853.

A DNS policy should identify approved resolvers and permitted transport protocols.

Example:

```text
Source: Application Subnet
Destination: Approved DNS Resolver
Protocol: UDP/TCP
Port: 53
Action: Allow
```

Do not assume that allowing HTTPS automatically permits conventional DNS queries.

# 🗁 Security Rules and Ephemeral Ports

Clients typically use temporary source ports when establishing connections to remote services.

For example:

```text
Client:
10.0.1.10:51000

Server:
198.51.100.20:443
```

The client source port may be dynamically allocated.

These ports are commonly called ephemeral ports.

For stateless filtering, return traffic may require a rule that permits the relevant ephemeral destination-port range.

Ephemeral port ranges vary by operating system and application. Use the actual platform requirements rather than assuming one universal range.

# 🗁 Security Rules and Load Balancers

Load balancers introduce additional communication paths.

A secure configuration should account for:

* Client-to-load-balancer traffic.
* Load-balancer-to-backend traffic.
* Health-check traffic.
* Administrative traffic.
* Backend-to-external dependencies.

Example:

```text
Internet → Load Balancer
TCP 443: Allow

Load Balancer → Web Servers
TCP 8080: Allow

Health Checker → Web Servers
Approved Health Check Port: Allow

Internet → Database
Any: Deny
```

Health-check source ranges and backend requirements are provider-specific. Use the current documented ranges or supported service identities.

# 🗁 Rule Management and Documentation

Security rules should have clear ownership and documented business purposes.

Recommended rule metadata:

| Field | Example |
|---|---|
| Rule name | Allow-App-to-Database |
| Application | Order Management |
| Source | Application Security Group |
| Destination | Database Security Group |
| Protocol | TCP |
| Port | 5432 |
| Direction | Inbound |
| Action | Allow |
| Owner | Database Team |
| Purpose | Application database connectivity |
| Review date | 2026-12-01 |
| Status | Active |

A rule should be reviewed when:

* An application is retired.
* A service changes its network dependencies.
* An administrator leaves the organization.
* An environment is migrated.
* A security incident occurs.
* An audit identifies excessive permissions.

# 🗁 Security Rules as Infrastructure as Code

Infrastructure as Code (IaC) allows network security policies to be version-controlled and deployed consistently.

Example Terraform AWS Security Group:

```hcl
resource "aws_security_group" "web" {
  name        = "web-security-group"
  description = "Allow public HTTPS"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTPS access"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Approved outbound HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

For production, consider:

* Separate security modules.
* Reusable policy definitions.
* Code review.
* Automated policy validation.
* Version control.
* Change approval.
* Drift detection.
* Automated deployment testing.

The example is illustrative. A complete production configuration should include all required application dependencies and appropriate provider-specific controls.

# 🗁 Security Rule Validation

Security policies should be tested before and after deployment.

Validation techniques include:

**Configuration inspection**

Review the configured rules and effective security policies.

**Connectivity testing**

Use tools such as `curl`, `nc`, and `openssl s_client`.

**Flow-log analysis**

Inspect accepted and rejected traffic.

**Reachability analysis**

Use provider-supported network analysis tools to evaluate possible traffic paths.

**Policy testing**

Check whether required communication is permitted and unauthorized communication is blocked.

Example connectivity tests:

```bash
nc -vz application.example.com 443
```

```bash
curl -I https://application.example.com
```

```bash
openssl s_client \
  -connect application.example.com:443 \
  -servername application.example.com
```

# 🗁 Common Security Rule Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| HTTPS connection fails | TCP 443 not permitted | Inspect ingress rules |
| SSH access denied | Incorrect administrator CIDR | Verify source range |
| Application cannot connect to database | Database port blocked | Inspect both application and database policies |
| DNS resolution fails | DNS traffic blocked | Check UDP/TCP 53 |
| Return traffic fails | Stateless reverse rule missing | Inspect return path |
| Health checks fail | Health-check source not permitted | Review provider requirements |
| Unexpected access is allowed | Broad CIDR or overlapping rules | Review effective policies |
| New rule has no effect | Incorrect association or higher-precedence rule | Inspect rule attachment and priority |
| IPv6 traffic bypasses intended policy | Missing IPv6 restrictions | Review IPv6 rules |

# 🗁 Security Rule Best Practices

* Follow least-privilege access control.
* Prefer specific source and destination ranges.
* Restrict administrative ports to trusted networks.
* Avoid unrestricted database access.
* Separate rules by application and environment.
* Understand rule priority and evaluation behavior.
* Review default security rules.
* Account for both IPv4 and IPv6.
* Consider stateful and stateless return traffic.
* Permit only required protocols and ports.
* Use security-group or service-identity references where supported.
* Document each rule's purpose and owner.
* Remove unused rules.
* Review broad CIDR permissions regularly.
* Use IaC for repeatable configuration.
* Enable appropriate traffic logging.
* Test policies after every significant change.
* Review access policies periodically.

# 🗁 Practical Lab: Build Security Rules for a Cloud Application

**Scenario**

Create a secure three-tier application network.

Network layout:

```text
VPC: 10.50.0.0/16

Public Subnet:
10.50.1.0/24

Application Subnet:
10.50.2.0/24

Database Subnet:
10.50.3.0/24
```

Requirements:

* Public HTTPS access.
* Restricted administrative access.
* Application-to-database connectivity.
* No direct public database access.
* Controlled outbound access.

**Step 1: Create the web security policy**

Allow:

```text
Source: Internet
Destination: Web Tier
Protocol: TCP
Port: 443
Action: Allow
```

**Step 2: Create the application security policy**

Allow:

```text
Source: Web Tier
Destination: Application Tier
Protocol: TCP
Port: 8080
Action: Allow
```

**Step 3: Create the database security policy**

Allow:

```text
Source: Application Tier
Destination: Database Tier
Protocol: TCP
Port: 5432
Action: Allow
```

**Step 4: Restrict administrative access**

Allow SSH only from the approved administrator network.

**Step 5: Configure outbound rules**

Allow only documented application dependencies, such as approved HTTPS APIs and DNS resolvers.

**Step 6: Test allowed traffic**

Verify:

* HTTPS access to the web tier.
* Web-to-application communication.
* Application-to-database communication.
* Approved administrative access.

**Step 7: Test denied traffic**

Verify:

* Internet-to-database access is blocked.
* Internet-to-private-application access is blocked.
* Unapproved administrative sources cannot connect.
* Unnecessary outbound connections are denied.

**Step 8: Review logs**

Inspect firewall and flow logs to confirm the expected allow and deny decisions.

**Step 9: Document the final architecture**

```mermaid
flowchart TD
    Internet["Internet"]
    WebPolicy["Web Ingress Rules"]
    Web["Web Tier"]
    AppPolicy["Application Access Rules"]
    App["Application Tier"]
    DBPolicy["Database Access Rules"]
    DB["Database Tier"]
    Admin["Approved Admin Network"]

    Internet -->|"HTTPS 443"| WebPolicy
    WebPolicy --> Web
    Web -->|"TCP 8080"| AppPolicy
    AppPolicy --> App
    App -->|"TCP 5432"| DBPolicy
    DBPolicy --> DB
    Admin -->|"Restricted Management"| WebPolicy
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a network security rule?
2. What are the main components of a security rule?
3. How do ingress and egress rules differ?
4. What is the difference between allow, deny, and reject?
5. Why is CIDR notation important for firewall rules?
6. How does rule priority affect traffic evaluation?
7. What is the principle of least privilege?
8. How do stateful and stateless rules differ?
9. Why do stateless firewalls require return-traffic rules?
10. How do AWS Security Groups differ from Network ACLs?
11. What is the purpose of Azure service tags?
12. How do Google Cloud VPC firewall rules target workloads?
13. Why should IPv6 security rules be reviewed separately?
14. Why is DNS access important for application connectivity?
15. What are ephemeral ports?
16. How can IaC improve security-rule management?
17. Why should security rules include ownership and documentation?
18. How can flow logs help identify a blocked connection?

**Practical Exercises**

1. Create an inbound HTTPS rule.
2. Restrict SSH to a trusted CIDR range.
3. Configure application-to-database access.
4. Create an outbound HTTPS policy.
5. Compare stateful and stateless filtering.
6. Configure AWS Security Group rules.
7. Configure AWS Network ACL rules.
8. Create Azure NSG rules with priorities.
9. Configure Google Cloud ingress and egress rules.
10. Design a three-tier application security policy.
11. Test allowed and denied connections.
12. Analyze firewall logs.
13. Write a Terraform security group configuration.
14. Identify and remove unnecessarily broad rules.

# 🗁 Summary

Security rules define the conditions under which network traffic is permitted or blocked.

They control ingress and egress communication using source and destination addresses, protocols, ports, directions, priorities, and actions.

AWS Security Groups, AWS Network ACLs, Azure NSGs, and Google Cloud VPC firewall rules provide different approaches to implementing network security policies.

Effective security-rule management requires least privilege, accurate rule evaluation, documented dependencies, IPv4 and IPv6 coverage, centralized monitoring, and continuous validation.

# Cloud Network Protection

Cloud network protection is the practice of securing communication between cloud resources, applications, users, services, and external networks.

Cloud environments use virtual networks, subnets, routing tables, firewalls, security groups, private endpoints, gateways, and network monitoring services to control connectivity.

A secure cloud network should ensure that:

* Only authorized traffic reaches protected resources.
* Sensitive services are not unnecessarily exposed to the internet.
* Internal workloads communicate through approved paths.
* Network access follows least-privilege principles.
* Suspicious traffic can be detected and investigated.
* Network failures and attacks do not unnecessarily disrupt services.

# 🗁 What Is Cloud Network Protection?

Cloud network protection consists of security controls that prevent unauthorized network access, malicious communication, data exposure, and network-based attacks.

It includes:

* Virtual network security.
* Subnet protection.
* Firewall configuration.
* Security groups.
* Network access control lists.
* Routing security.
* Internet access control.
* Private connectivity.
* VPN protection.
* Web application firewalls.
* DDoS protection.
* Network traffic monitoring.

# 🗁 Cloud Network Security Architecture

A typical secure cloud architecture separates internet-facing services from internal application and database resources.

```mermaid
flowchart TD
    INTERNET["Internet"]
    INTERNET --> WAF["Web Application Firewall"]
    WAF --> LB["Public Load Balancer"]
    LB --> WEB["Public Application Entry"]

    WEB --> APP["Private Application Subnet"]
    APP --> DB["Private Database Subnet"]

    ADMIN["Authorized Administrators"] --> VPN["VPN or Secure Access"]
    VPN --> ADMINNET["Management Network"]
    ADMINNET --> APP

    APP --> NAT["Controlled Outbound Gateway"]
    NAT --> INTERNET

    WEB --> LOG["Network Monitoring"]
    APP --> LOG
    DB --> LOG
```

This architecture provides controlled public access while keeping internal workloads isolated from direct internet exposure.

# 🗁 Virtual Network Security

A virtual network provides an isolated networking environment for cloud resources.

Examples include:

* Amazon Virtual Private Cloud (VPC).
* Azure Virtual Network (VNet).
* Google Cloud Virtual Private Cloud.

Security considerations include:

* IP address planning.
* Subnet isolation.
* Route table configuration.
* Firewall rules.
* Internet gateway access.
* NAT configuration.
* Private service connectivity.
* Network peering.
* Hybrid connectivity.

**Best Practices**

* Use non-overlapping IP address ranges where possible.
* Separate workloads by trust level.
* Avoid unnecessary public IP assignments.
* Restrict routes between sensitive networks.
* Review peering and transit connectivity.
* Use explicit network access policies.
* Monitor network configuration changes.

# 🗁 Subnet Security

A subnet divides a virtual network into smaller network segments.

Subnets can be organized according to workload purpose and security requirements.

Common subnet types include:

| Subnet Type | Purpose | Typical Access |
|---|---|---|
| Public Subnet | Internet-facing entry points | Controlled inbound and outbound |
| Private Application Subnet | Internal application workloads | Approved internal communication |
| Private Database Subnet | Database services | Restricted application access |
| Management Subnet | Administrative services | Authorized administrators |
| Shared Services Subnet | DNS, monitoring, and other shared services | Explicitly permitted workloads |

A subnet is not automatically secure because it is private. Security also depends on routing, firewall rules, identity controls, and service configuration.

# 🗁 Public and Private Network Protection

**Public Network Resources**

Public resources may be reachable from the internet through public IP addresses, gateways, or load balancers.

Examples:

* Public web applications.
* Public API endpoints.
* Public load balancers.
* Internet-facing application gateways.

Protection measures:

* Use a web application firewall where appropriate.
* Restrict exposed ports.
* Apply DDoS protection.
* Enforce TLS.
* Configure authentication and authorization.
* Monitor incoming traffic.
* Avoid exposing administrative interfaces.

**Private Network Resources**

Private resources should generally be accessible only through approved internal network paths.

Examples:

* Internal application services.
* Databases.
* Cache services.
* Internal APIs.
* Management services.

Protection measures:

* Restrict network access.
* Use private endpoints where supported.
* Apply network segmentation.
* Control outbound connectivity.
* Monitor internal traffic.
* Use identity-based access controls.

# 🗁 Firewall Fundamentals

A firewall controls network traffic according to defined security rules.

Firewall rules commonly evaluate:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Protocol.
* Direction.
* Connection state.
* Application identity or other supported context.

Common firewall actions include:

* Allow.
* Deny.
* Reject.
* Log.

A firewall should permit only the communication required by the workload.

# 🗁 Stateful and Stateless Firewalls

**Stateful Firewall**

A stateful firewall tracks connection state and can automatically allow return traffic for an established permitted connection.

Example:

A client initiates an allowed HTTPS connection to a server. The firewall recognizes the response traffic as part of that established connection.

**Stateless Firewall**

A stateless firewall evaluates each packet independently according to its rules.

Return traffic may require separate rules.

| Feature | Stateful Firewall | Stateless Firewall |
|---|---|---|
| Connection tracking | Yes | No |
| Return traffic | Automatically handled for tracked connections | Requires explicit rules |
| Rule evaluation | Uses connection state and packet attributes | Uses packet attributes |
| Common use | Security groups and stateful firewalls | Network ACLs and packet filtering |

Actual behavior depends on the specific cloud networking service.

# 🗁 Security Groups

Security groups are virtual firewall controls associated with cloud resources or network interfaces.

They commonly support:

* Inbound rules.
* Outbound rules.
* Protocol restrictions.
* Port restrictions.
* Source and destination references.
* Stateful connection tracking.

Example security group design:

| Resource | Direction | Protocol | Port | Allowed Source |
|---|---|---|---|---|
| Web Server | Inbound | TCP | 443 | Internet |
| Application Server | Inbound | TCP | 8080 | Web security group |
| Database | Inbound | TCP | 5432 | Application security group |
| Management Server | Inbound | TCP | 22 | Approved administration network |

These ports are illustrative. Configure rules according to the actual application and operational requirements.

**Best Practices**

* Avoid unrestricted administrative access.
* Reference trusted security groups where supported.
* Remove obsolete rules.
* Restrict outbound access where practical.
* Use separate security groups for different workload roles.
* Review rule changes regularly.

# 🗁 Network Access Control Lists

Network Access Control Lists (NACLs) are network-level traffic filtering controls supported by some cloud platforms.

For example, Amazon VPC network ACLs operate at the subnet boundary and are stateless.

NACL rules can control:

* Inbound traffic.
* Outbound traffic.
* Protocols.
* Port ranges.
* Source and destination IP ranges.
* Allow and deny actions.

Security groups and NACLs serve different purposes.

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Resource or network interface | Subnet |
| Stateful | Yes, in common implementations | No, for Amazon VPC NACLs |
| Rule actions | Allow rules | Allow and deny rules |
| Return traffic | Automatically tracked | Must be explicitly permitted |
| Typical purpose | Workload-level filtering | Subnet-level filtering |

Do not assume every cloud provider implements network ACLs identically.

# 🗁 Firewall Rule Design

A firewall rule should have a clear business or technical purpose.

A useful rule review includes:

* Rule owner.
* Source network.
* Destination resource.
* Protocol.
* Port.
* Direction.
* Business justification.
* Expiration or review date.
* Logging requirements.

Example:

| Rule | Source | Destination | Protocol | Port | Action |
|---|---|---|---|---|---|
| HTTPS Access | Approved Internet Traffic | Web Load Balancer | TCP | 443 | Allow |
| Application Access | Web Tier | Application Tier | TCP | 8080 | Allow |
| Database Access | Application Tier | Database Tier | TCP | 5432 | Allow |
| Direct Database Internet Access | Internet | Database Tier | TCP | 5432 | Deny |

# 🗁 Routing Security

Routing determines how packets travel between networks.

Cloud routing controls can influence whether resources communicate through:

* Internet gateways.
* NAT gateways.
* VPN gateways.
* Transit gateways.
* Virtual network peering.
* Private service endpoints.
* On-premises networks.

Security practices:

* Review route tables.
* Avoid unintended internet routes.
* Restrict access to sensitive networks.
* Validate peering configurations.
* Monitor route changes.
* Use controlled transit architectures.
* Prevent unintended traffic paths between environments.

A private subnet with an incorrect route can still have unexpected network exposure.

# 🗁 Internet Gateway Protection

An internet gateway provides connectivity between a cloud virtual network and the public internet.

Security considerations include:

* Public IP assignment.
* Route table entries.
* Firewall rules.
* Public load balancer configuration.
* Application authentication.
* DDoS protection.
* Logging.

An internet gateway does not automatically expose every resource in a virtual network. Exposure also depends on routing, addressing, firewall rules, and service configuration.

# 🗁 NAT Gateway Security

Network Address Translation (NAT) allows resources in private networks to initiate connections to external networks without requiring direct public IP addresses on those resources.

Typical use cases include:

* Downloading operating system updates.
* Accessing external package repositories.
* Connecting to approved external APIs.
* Retrieving software dependencies.

```mermaid
flowchart LR
    PRIVATE["Private Workload"]
    PRIVATE --> ROUTE["Private Route Table"]
    ROUTE --> NAT["NAT Gateway"]
    NAT --> INTERNET["Internet"]
    INTERNET --> RESPONSE["External Service Response"]
    RESPONSE --> NAT
    NAT --> PRIVATE
```

Security considerations:

* Restrict outbound destinations where possible.
* Monitor outbound traffic.
* Avoid unnecessary internet access.
* Use private service endpoints when available.
* Apply egress filtering.
* Monitor unusual data transfers.

NAT is not a complete firewall and does not replace workload-level access controls.

# 🗁 Network Segmentation

Network segmentation divides a network into smaller security zones.

Examples:

* Public application zone.
* Private application zone.
* Database zone.
* Management zone.
* Development environment.
* Production environment.

Segmentation reduces unnecessary communication and limits lateral movement after a compromise.

```mermaid
flowchart TD
    PUBLIC["Public Zone"]
    APP["Application Zone"]
    DATA["Database Zone"]
    MGMT["Management Zone"]

    PUBLIC -->|"Approved HTTPS"| APP
    APP -->|"Approved Database Port"| DATA
    MGMT -->|"Authorized Administration"| APP
    MGMT -->|"Restricted Administration"| DATA
```

Network segmentation is particularly important for production workloads and sensitive information.

# 🗁 Private Connectivity

Private connectivity allows cloud services and workloads to communicate without relying on direct public internet exposure.

Common approaches include:

* Private endpoints.
* Private service connections.
* VPC endpoints.
* Private Link services.
* VPN connectivity.
* Dedicated private network connections.

Benefits include:

* Reduced public exposure.
* More controlled traffic paths.
* Improved network isolation.
* Better integration with internal security policies.

Private connectivity does not eliminate the need for authentication, authorization, and encryption.

# 🗁 VPN Security

A Virtual Private Network (VPN) establishes an encrypted connection over an existing network.

Common cloud VPN use cases include:

**Site-to-Site VPN**

Connects an organization's on-premises network to a cloud virtual network.

**Client-to-Site VPN**

Allows individual users or devices to connect securely to an organizational network.

```mermaid
flowchart LR
    OFFICE["On-Premises Network"]
    OFFICE --> VPN["Encrypted VPN Tunnel"]
    VPN --> CLOUD["Cloud Virtual Network"]
    CLOUD --> PRIVATE["Private Cloud Resources"]

    REMOTE["Remote Administrator"]
    REMOTE --> CLIENTVPN["Client VPN"]
    CLIENTVPN --> CLOUD
```

VPN security best practices:

* Use strong authentication.
* Use modern cryptographic configurations.
* Protect VPN credentials.
* Restrict access after connection.
* Monitor VPN sessions.
* Review connected devices.
* Remove inactive VPN accounts.
* Keep VPN software and gateways updated.

A VPN connection should not automatically grant unrestricted access to every internal resource.

# 🗁 Web Application Firewall

A Web Application Firewall (WAF) protects HTTP-based applications by inspecting web requests and applying application-layer security rules.

A WAF can help detect or block:

* SQL injection attempts.
* Cross-site scripting attempts.
* Malicious request patterns.
* Known attack signatures.
* Suspicious automated traffic.
* Certain application-layer abuse patterns.

```mermaid
flowchart TD
    USER["Internet Client"]
    USER --> WAF["Web Application Firewall"]
    WAF --> RULES["Security Rule Evaluation"]
    RULES --> DECISION{"Request Allowed?"}
    DECISION -->|Yes| APP["Web Application"]
    DECISION -->|No| BLOCK["Block or Challenge"]
    APP --> LOG["Security Logs"]
    BLOCK --> LOG
```

WAF best practices:

* Use managed rule sets where appropriate.
* Customize rules for application behavior.
* Monitor blocked and allowed requests.
* Tune false positives.
* Protect administrative interfaces.
* Combine WAF protection with secure application development.

A WAF cannot fix insecure application logic or replace application-level authorization.

# 🗁 DDoS Protection

Distributed Denial of Service (DDoS) attacks attempt to make a service unavailable by overwhelming network, transport, or application resources.

Common categories include:

**Volumetric Attacks**

Consume bandwidth with large traffic volumes.

**Protocol Attacks**

Exhaust network or transport protocol resources.

**Application-Layer Attacks**

Consume application resources through large numbers of seemingly valid requests.

Protection strategies include:

* Provider-managed DDoS protection.
* Traffic filtering.
* Rate limiting.
* Load balancing.
* Content delivery networks.
* Web application firewalls.
* Autoscaling.
* Traffic anomaly detection.
* Incident response procedures.

```mermaid
flowchart TD
    ATTACK["Distributed Attack Traffic"]
    ATTACK --> EDGE["Cloud Edge Protection"]
    EDGE --> FILTER["Traffic Filtering"]
    FILTER --> RATE["Rate Limiting"]
    RATE --> CLEAN["Legitimate Traffic"]
    CLEAN --> LB["Load Balancer"]
    LB --> APP["Application"]
    FILTER --> BLOCK["Malicious Traffic Blocked"]
```

DDoS protection should be designed according to the application's exposure, availability requirements, and provider capabilities.

# 🗁 DNS Security

Domain Name System (DNS) translates domain names into IP addresses.

DNS is important for application connectivity, service discovery, and network security.

Common DNS security risks include:

* DNS spoofing.
* DNS cache poisoning.
* DNS tunneling.
* Unauthorized DNS changes.
* Malicious domains.
* DNS amplification attacks.

Best practices:

* Restrict DNS administration.
* Monitor DNS configuration changes.
* Use trusted resolvers.
* Protect DNS records.
* Monitor unusual DNS queries.
* Use DNS filtering where appropriate.
* Consider DNSSEC for supported public DNS zones.

DNSSEC provides mechanisms for validating DNS data authenticity and integrity. It does not encrypt DNS queries.

# 🗁 Network Encryption

Network encryption protects data as it moves across network connections.

Important mechanisms include:

* TLS.
* HTTPS.
* IPsec.
* VPN encryption.
* SSH.
* Mutual TLS.

Recommended practices:

* Use current secure protocol configurations.
* Disable obsolete protocol versions.
* Validate server certificates.
* Protect private keys.
* Renew certificates before expiration.
* Use mutual TLS for appropriate service-to-service communication.
* Avoid transmitting credentials over plaintext protocols.

Network encryption should be combined with authentication and authorization.

# 🗁 Cloud Network Monitoring

Network monitoring provides visibility into communication patterns and potential attacks.

Important monitoring sources include:

* Virtual network flow logs.
* Firewall logs.
* WAF logs.
* VPN connection logs.
* DNS query logs.
* Load balancer access logs.
* DDoS protection events.
* Network configuration changes.

Important monitoring activities:

* Detect unusual traffic volume.
* Identify unexpected public connections.
* Monitor rejected traffic.
* Investigate unusual outbound communication.
* Identify unauthorized network changes.
* Detect suspicious port scanning.
* Review cross-network communication.
* Monitor VPN authentication failures.

# 🗁 Network Intrusion Detection and Prevention

Intrusion Detection Systems (IDS) identify suspicious network activity and generate alerts.

Intrusion Prevention Systems (IPS) can additionally block or disrupt detected malicious traffic.

| Feature | IDS | IPS |
|---|---|---|
| Primary purpose | Detect suspicious activity | Detect and prevent suspicious activity |
| Typical action | Alert and log | Block, reject, or reset |
| Deployment | Often passive | Often inline or integrated |
| Operational concern | Detection quality | Prevention accuracy and availability |

Detection systems can produce false positives and false negatives. Findings should be validated and correlated with other security evidence.

# 🗁 Cloud Provider Network Security Services

Major cloud providers offer managed networking and security services.

| Security Area | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Virtual Network | Amazon VPC | Azure Virtual Network | VPC |
| Resource Firewall | Security Groups | Network Security Groups | VPC Firewall Rules |
| Network Filtering | Network ACLs | Network Virtual Appliances and supported filtering controls | VPC Firewall Rules |
| Web Protection | AWS WAF | Azure Web Application Firewall | Google Cloud Armor |
| DDoS Protection | AWS Shield | Azure DDoS Protection | Cloud Armor and Google infrastructure protections |
| Private Service Access | VPC Endpoints / PrivateLink | Private Link | Private Service Connect |
| VPN | AWS Site-to-Site VPN | Azure VPN Gateway | Cloud VPN |
| Traffic Visibility | VPC Flow Logs | Virtual Network Flow Logs | VPC Flow Logs |

Service capabilities, availability, pricing, and configuration requirements vary by provider and region.

# 🗁 AWS Network Protection Example

Amazon VPC provides network isolation and traffic control for AWS workloads.

Important security components include:

* VPC.
* Public and private subnets.
* Route tables.
* Internet gateways.
* NAT gateways.
* Security groups.
* Network ACLs.
* VPC endpoints.
* VPC Flow Logs.
* AWS Network Firewall.
* AWS WAF.
* AWS Shield.

Example security group rules for a three-tier application:

| Resource | Direction | Protocol | Port | Source |
|---|---|---|---|---|
| Load Balancer | Inbound | TCP | 443 | Approved Internet Traffic |
| Application | Inbound | TCP | 8080 | Load Balancer Security Group |
| Database | Inbound | TCP | 5432 | Application Security Group |

The rules should match the application's actual network requirements.

# 🗁 Azure Network Protection Example

Azure Virtual Network provides isolated networking for Azure resources.

Important security components include:

* Virtual Network.
* Subnets.
* Network Security Groups.
* Application Security Groups.
* Azure Firewall.
* Azure DDoS Protection.
* Web Application Firewall.
* Private Link.
* VPN Gateway.
* ExpressRoute.
* Network Watcher.

Network Security Groups control traffic using rules based on properties such as source, destination, port, and protocol.

# 🗁 Google Cloud Network Protection Example

Google Cloud VPC provides networking for cloud workloads.

Important security components include:

* VPC networks.
* Subnets.
* VPC firewall rules.
* Hierarchical firewall policies.
* Cloud Armor.
* Cloud VPN.
* Cloud Interconnect.
* Private Service Connect.
* VPC Flow Logs.
* Cloud NAT.

VPC firewall rules can be applied to supported workloads using network tags or service accounts, depending on configuration.

# 🗁 Practical Lab: Design a Secure Cloud Network

**Objective**

Design a secure three-tier network for a web application.

**Requirements**

* Public web entry point.
* Private application services.
* Private database.
* Restricted administrative access.
* Controlled outbound connectivity.
* Network monitoring.

**Tasks**

1. Create a virtual network.
2. Define public and private subnets.
3. Configure routing.
4. Create security groups or firewall rules.
5. Allow HTTPS traffic to the public entry point.
6. Allow application traffic only from the approved web tier.
7. Allow database traffic only from the application tier.
8. Configure controlled outbound connectivity.
9. Enable network flow logging.
10. Test allowed and denied connections.

**Expected Architecture**

```mermaid
flowchart TD
    INTERNET["Internet"]
    INTERNET --> WAF["WAF"]
    WAF --> LB["Public Load Balancer"]
    LB --> WEB["Web Tier"]
    WEB --> APP["Private Application Tier"]
    APP --> DB["Private Database Tier"]

    ADMIN["Administrator"] --> VPN["VPN"]
    VPN --> MGMT["Management Network"]
    MGMT --> APP

    APP --> NAT["Controlled NAT"]
    NAT --> INTERNET

    WEB --> FLOW["Flow Logs"]
    APP --> FLOW
    DB --> FLOW
```

# 🗁 Practical Lab: Review Firewall Rules

**Objective**

Identify overly permissive firewall rules and improve them.

Review the following example:

| Rule | Source | Destination | Port | Action |
|---|---|---|---|---|
| 1 | Any | Web Server | 443 | Allow |
| 2 | Any | Database | 5432 | Allow |
| 3 | Any | Management Server | 22 | Allow |
| 4 | Application Subnet | Database | 5432 | Allow |
| 5 | Any | Internal API | 8080 | Allow |

**Tasks**

* Identify rules that expose sensitive services.
* Replace broad sources with trusted network references.
* Restrict database access to application workloads.
* Restrict administrative access.
* Document the purpose of each allowed rule.
* Test the revised rules.

# 🗁 Troubleshooting Network Security

**Application Cannot Reach Database**

Possible causes:

* Incorrect firewall rules.
* Incorrect database port.
* Missing route.
* Network ACL blocking traffic.
* Incorrect security group reference.
* Database listening configuration.

Investigation:

1. Verify the database endpoint.
2. Check the application and database subnet routes.
3. Review firewall rules in both directions.
4. Verify the database port.
5. Check network flow logs.
6. Test connectivity from an authorized application host.

**Public Application Is Not Accessible**

Possible causes:

* Missing public route.
* Incorrect public IP configuration.
* Load balancer health check failure.
* Firewall blocking HTTPS.
* DNS misconfiguration.
* WAF rule blocking requests.

Investigation:

1. Verify DNS resolution.
2. Check public routing.
3. Inspect load balancer health.
4. Review firewall rules.
5. Examine WAF logs.
6. Check application health.

**Private Workload Cannot Access External Services**

Possible causes:

* Missing NAT gateway.
* Incorrect route table.
* Outbound firewall restriction.
* DNS resolution failure.
* External service outage.

Investigation:

1. Verify the default route.
2. Check NAT gateway health.
3. Review outbound firewall policies.
4. Test DNS resolution.
5. Check external service connectivity.

**Unexpected Network Traffic**

Possible causes:

* Compromised workload.
* Incorrect routing.
* Excessive firewall permissions.
* Unauthorized application.
* Misconfigured service.

Investigation:

1. Review network flow logs.
2. Identify source and destination.
3. Determine the responsible workload.
4. Correlate traffic with identity and application logs.
5. Restrict suspicious communication where appropriate.
6. Document the investigation.

# 🗁 Common Network Security Mistakes

* Exposing databases directly to the internet.
* Allowing unrestricted SSH or RDP access.
* Using broad firewall rules.
* Assuming private subnets are automatically secure.
* Treating NAT as a complete security firewall.
* Ignoring outbound network traffic.
* Allowing unrestricted communication between application tiers.
* Forgetting return traffic requirements in stateless filtering.
* Disabling network logging.
* Ignoring DNS security.
* Using outdated encryption protocols.
* Failing to review network configuration changes.

# 🗁 Best Practices

* Use network segmentation.
* Separate public, application, database, and management zones.
* Apply least-privilege firewall rules.
* Avoid unnecessary public IP addresses.
* Restrict administrative connectivity.
* Use private endpoints where appropriate.
* Monitor ingress and egress traffic.
* Enable network flow logs.
* Protect internet-facing applications with suitable edge controls.
* Use DDoS protection for exposed services.
* Encrypt network communication.
* Review routing and firewall configuration regularly.
* Maintain documented network architecture.
* Test network access policies.
* Include network security reviews in infrastructure changes.

# 🗁 Knowledge Check

1. What is cloud network protection?
2. What is the purpose of a virtual network?
3. What is the difference between public and private subnets?
4. How does a stateful firewall differ from a stateless firewall?
5. What is a security group?
6. What is a network ACL?
7. Why should firewall rules follow least privilege?
8. What is the purpose of a NAT gateway?
9. What is network segmentation?
10. What is the difference between a site-to-site VPN and a client VPN?
11. What does a WAF protect against?
12. What are the main categories of DDoS attacks?
13. What is the purpose of DNSSEC?
14. What is the difference between IDS and IPS?
15. Why are network flow logs important?

# 🗁 Summary

Cloud network protection secures communication between cloud resources, applications, users, and external networks.

The major network security controls include:

* Virtual network isolation.
* Public and private subnet design.
* Security groups and network ACLs.
* Firewall and routing controls.
* NAT and private connectivity.
* VPN protection.
* Web application firewalls.
* DDoS protection.
* DNS security.
* Network encryption.
* Intrusion detection and prevention.
* Network monitoring.

A secure cloud network uses layered controls, explicit access policies, segmentation, and continuous monitoring to reduce exposure and limit the impact of network-based attacks.

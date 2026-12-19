# Firewall Basics

A firewall is a network security system that monitors and controls incoming and outgoing network traffic according to predefined security policies.

Firewalls protect networks, servers, applications, and other resources by allowing legitimate communication and blocking unauthorized traffic.

In cloud environments, firewalls are essential for controlling access between internet users, virtual networks, subnets, virtual machines, containers, databases, and external services.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand firewall fundamentals.
* Explain how firewalls inspect network traffic.
* Differentiate stateful and stateless firewalls.
* Understand network-layer and application-layer filtering.
* Identify common firewall types.
* Understand ingress and egress firewall policies.
* Explain firewall rules and rule evaluation.
* Understand cloud firewall architectures.
* Compare firewall services across AWS, Azure, and Google Cloud.
* Configure and troubleshoot basic firewall policies.

# 🗁 What Is a Firewall?

A firewall is a security control that evaluates network traffic against configured rules.

A firewall can allow, deny, reject, or inspect traffic depending on its capabilities and policy configuration.

Example:

```text
Internet
   |
   v
Firewall
   |
   | Allowed Traffic
   v
Application Server
   |
   | Restricted Traffic
   v
Database Server
```

Without appropriate network security controls, unauthorized systems may attempt to access exposed services.

A firewall helps enforce which communication paths are permitted.

# 🗁 Why Firewalls Are Important

Firewalls provide several security and operational benefits.

**Access control**

They restrict communication to approved sources, destinations, protocols, and ports.

**Network segmentation**

They help isolate application environments, databases, administrative systems, and sensitive workloads.

**Attack surface reduction**

They prevent unnecessary services from being exposed to untrusted networks.

**Traffic inspection**

Advanced firewalls can inspect application traffic and identify suspicious communication patterns.

**Policy enforcement**

Organizations can apply consistent security rules across infrastructure.

**Compliance support**

Firewall policies and logs can support security audits and regulatory requirements.

Firewalls are one layer of defense. They do not replace application authentication, authorization, encryption, secure coding, or endpoint protection.

# 🗁 How a Firewall Works

A firewall receives or observes network traffic and evaluates it against configured policies.

A simplified decision process:

```mermaid
flowchart TD
    A["Network Packet Arrives"] --> B["Identify Source and Destination"]
    B --> C["Inspect Protocol and Port"]
    C --> D["Evaluate Firewall Rules"]
    D --> E{"Matching Policy?"}
    E -->|"Allow"| F["Permit Traffic"]
    E -->|"Deny"| G["Drop or Reject Traffic"]
    E -->|"No Match"| H["Apply Default Policy"]
    H --> I["Allow or Deny"]
```

Firewall decisions may consider:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Protocol.
* Network interface.
* Connection state.
* Application identity.
* User identity.
* Domain or URL.
* Threat intelligence.
* Geographic or contextual information.

The available criteria depend on the firewall technology.

# 🗁 Firewall Components

A firewall implementation commonly includes the following components.

**Rule Set**

Defines which traffic is allowed or denied.

**Policy Engine**

Evaluates traffic against configured security policies.

**Packet Inspection**

Examines packet headers and, depending on the firewall type, packet payloads.

**Connection Tracking**

Maintains information about active connections in stateful firewalls.

**Logging and Monitoring**

Records traffic decisions and security events.

**Management Interface**

Allows administrators to configure, inspect, and manage firewall policies.

# 🗁 Firewall Rules

A firewall rule defines the conditions under which network traffic is permitted or denied.

Example:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---:|---|
| Internet | Web Server | TCP | 443 | Allow |
| Internet | Web Server | TCP | 22 | Deny |
| App Subnet | Database | TCP | 5432 | Allow |
| Internet | Database | TCP | 5432 | Deny |
| Admin Network | Server | TCP | 22 | Allow |

A rule may also include priority, direction, interface, logging, schedule, or application conditions.

# 🗁 Default Deny Policy

A default deny policy blocks traffic that does not match an explicitly permitted rule.

Example:

```text
Allow:
Internet → Web Server : TCP 443

Allow:
Admin Network → Server : TCP 22

Deny:
Everything else
```

Default deny follows the principle of least privilege.

It is generally safer than permitting all traffic and attempting to block only known malicious connections.

However, the policy must account for legitimate dependencies such as DNS, identity services, monitoring, software repositories, and application communication.

# 🗁 Ingress and Egress Firewall Rules

Firewall policies commonly distinguish between inbound and outbound traffic.

**Ingress Rules**

Ingress rules control traffic entering a protected resource or network boundary.

Example:

```text
Source: 0.0.0.0/0
Destination: Web Server
Protocol: TCP
Port: 443
Action: Allow
```

**Egress Rules**

Egress rules control traffic leaving a protected resource or network boundary.

Example:

```text
Source: Application Server
Destination: Approved API Network
Protocol: TCP
Port: 443
Action: Allow
```

The direction is relative to the resource or boundary being protected.

# 🗁 Stateful Firewall

A stateful firewall tracks the state of network connections.

When a connection is permitted, the firewall remembers information about that connection and generally permits its corresponding response traffic.

Example:

```text
Client → Server
TCP 443: Allowed

Server → Client
Established response: Allowed
```

The administrator usually does not need to create an independent reverse-direction rule for every established connection.

Characteristics:

* Connection tracking.
* Stateful packet filtering.
* Automatic handling of established response traffic.
* Context-aware traffic decisions.
* Simplified bidirectional policy management.

Examples include AWS Security Groups and many enterprise firewall products.

# 🗁 Stateless Firewall

A stateless firewall evaluates packets independently without maintaining connection state.

Each packet is evaluated against the applicable rules.

Example:

```text
Outbound:
10.0.1.10 → 198.51.100.20:443

Return:
198.51.100.20:443 → 10.0.1.10
```

Both traffic directions may require appropriate rules.

Characteristics:

* No connection tracking.
* Independent packet evaluation.
* Explicit inbound and outbound policy management.
* Potentially simpler processing.
* More detailed rule planning for return traffic.

AWS Network ACLs are an example of a stateless network filtering mechanism.

# 🗁 Stateful vs Stateless Firewall

| Feature | Stateful | Stateless |
|---|---|---|
| Connection tracking | Yes | No |
| Evaluates packets | With connection context | Independently |
| Return traffic | Generally handled automatically for tracked connections | Requires explicit rules |
| Policy management | Often simpler | Requires careful bidirectional rules |
| Example | AWS Security Groups | AWS Network ACLs |

A cloud architecture may use both stateful and stateless controls at different network boundaries.

# 🗁 Types of Firewalls

Firewalls can be classified by their architecture and inspection capabilities.

Common types include:

* Packet-filtering firewall.
* Stateful inspection firewall.
* Circuit-level gateway.
* Application-layer firewall.
* Next-Generation Firewall.
* Web Application Firewall.
* Host-based firewall.
* Network-based firewall.

# 🗁 Packet-Filtering Firewall

A packet-filtering firewall evaluates packet headers against predefined rules.

It commonly examines:

* Source IP address.
* Destination IP address.
* Protocol.
* Source port.
* Destination port.

Example:

```text
Allow TCP 443
Deny TCP 23
Allow UDP 53
```

Advantages:

* Relatively simple.
* Efficient for basic traffic filtering.
* Useful for network access control.

Limitations:

* Limited application awareness.
* Cannot reliably identify every malicious payload.
* Basic filtering does not provide full connection context.

# 🗁 Stateful Inspection Firewall

A stateful inspection firewall tracks active network connections and evaluates traffic using connection state.

It can distinguish between:

* New connections.
* Established connections.
* Related traffic.
* Invalid or unexpected packets.

This provides stronger connection awareness than basic stateless packet filtering.

# 🗁 Circuit-Level Gateway

A circuit-level gateway evaluates connection establishment and session behavior rather than deeply inspecting application payloads.

It can validate whether a session is established according to expected transport-layer behavior.

Traditional SOCKS proxy implementations are sometimes discussed in this category.

Circuit-level gateways do not necessarily inspect the application content carried within a session.

# 🗁 Application-Layer Firewall

An application-layer firewall inspects traffic at the application layer.

Depending on the product, it can identify application protocols and apply more detailed policies.

Examples include:

* HTTP filtering.
* Application-aware access control.
* URL filtering.
* Protocol validation.
* Application-specific security policies.

Application-layer inspection can provide more visibility than basic IP and port filtering.

# 🗁 Next-Generation Firewall (NGFW)

A Next-Generation Firewall combines traditional firewall functionality with advanced inspection and security capabilities.

Depending on the product, features may include:

* Deep Packet Inspection.
* Intrusion Prevention System.
* Application identification.
* User-based policies.
* URL filtering.
* Malware detection.
* Threat intelligence integration.
* TLS inspection.
* Advanced logging and analytics.

NGFW capabilities vary between vendors and licensing editions.

# 🗁 Web Application Firewall (WAF)

A Web Application Firewall protects HTTP-based applications by inspecting application requests and responses.

It helps detect and block common web application attacks.

Examples include:

* SQL injection.
* Cross-site scripting.
* Malicious HTTP requests.
* Protocol violations.
* Automated application abuse.
* Known exploit patterns.

A WAF operates at the application layer and complements network firewalls.

```mermaid
flowchart TD
    Internet["Internet Users"]
    NetworkFW["Network Firewall"]
    WAF["Web Application Firewall"]
    LB["Load Balancer"]
    App["Web Application"]
    DB["Database"]

    Internet --> NetworkFW
    NetworkFW --> WAF
    WAF --> LB
    LB --> App
    App --> DB
```

A WAF does not replace network segmentation or database access controls.

# 🗁 Host-Based Firewall

A host-based firewall runs on an individual operating system.

It controls network traffic entering or leaving that specific host.

Examples include:

* Windows Defender Firewall.
* Linux nftables.
* Linux iptables.
* UFW.
* firewalld.

Benefits:

* Workload-level access control.
* Protection independent of some upstream network configurations.
* Support for local application-specific policies.
* Useful defense-in-depth layer.

Example Linux UFW rules:

```bash
sudo ufw allow 443/tcp
sudo ufw allow from 10.0.1.0/24 to any port 5432 proto tcp
sudo ufw deny 23/tcp
sudo ufw status verbose
```

# 🗁 Network-Based Firewall

A network-based firewall protects traffic flowing between network segments or across a network boundary.

It may be implemented as:

* Physical firewall appliances.
* Virtual firewall appliances.
* Cloud-managed firewall services.
* Distributed network security controls.

Network firewalls can protect multiple workloads and provide centralized traffic enforcement.

# 🗁 Firewall Deployment Architectures

Firewalls can be deployed in different network locations.

**Perimeter Firewall**

Protects the boundary between an internal network and external networks.

**Internal Segmentation Firewall**

Controls communication between internal network segments.

**Distributed Firewall**

Applies security policies close to individual workloads or virtual network interfaces.

**Centralized Cloud Firewall**

Inspects traffic from multiple virtual networks through a shared security architecture.

```mermaid
flowchart TD
    Internet["Internet"]
    Perimeter["Perimeter Firewall"]
    Hub["Central Network Hub"]
    FW["Central Cloud Firewall"]

    Web["Web Subnet"]
    App["Application Subnet"]
    DB["Database Subnet"]

    Internet --> Perimeter
    Perimeter --> Hub
    Hub --> FW
    FW --> Web
    FW --> App
    FW --> DB
```

The best architecture depends on network scale, security requirements, latency, routing complexity, and operational responsibilities.

# 🗁 Firewall Rule Evaluation

Firewall rules are evaluated according to the rule-processing model of the particular product.

Different services may use:

* Priority-based evaluation.
* Ordered rule processing.
* First-match behavior.
* Explicit deny rules.
* Implicit default rules.
* Hierarchical policy inheritance.

Example ordered policy:

| Priority | Rule | Action |
|---:|---|---|
| 100 | Allow HTTPS from Internet | Allow |
| 200 | Allow SSH from Admin Network | Allow |
| 300 | Deny database access from Internet | Deny |
| Default | Unmatched traffic | Deny |

Do not assume all firewalls use the same rule evaluation order. Some products use different precedence models, and some evaluate multiple policy layers.

# 🗁 Firewall and Network Segmentation

Network segmentation divides infrastructure into isolated security zones.

Example:

```text
Public Zone
    |
    v
Web Zone
    |
    v
Application Zone
    |
    v
Database Zone
```

A firewall controls communication between these zones.

Example policy:

| Source Zone | Destination Zone | Allowed Traffic |
|---|---|---|
| Internet | Web | HTTPS |
| Web | Application | Application port |
| Application | Database | Database port |
| Database | Internet | Restricted or denied |
| Admin | Servers | Approved management protocols |

Benefits include:

* Reduced lateral movement.
* Better access control.
* Improved incident containment.
* Clearer security boundaries.
* Easier policy auditing.

# 🗁 Firewall Logging

Firewall logs provide visibility into traffic decisions.

Useful log information includes:

* Timestamp.
* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Protocol.
* Action.
* Rule identifier.
* Connection state.
* Application information where supported.

Logs help identify:

* Unauthorized access attempts.
* Misconfigured rules.
* Unexpected outbound connections.
* Port scanning.
* Application connectivity problems.
* Potential security incidents.

Centralize firewall logs and correlate them with operating-system, identity, and application logs.

# 🗁 Firewall vs Router vs NAT

These technologies have different primary responsibilities.

| Technology | Main responsibility |
|---|---|
| Router | Forward packets between networks |
| NAT | Translate network addresses |
| Firewall | Enforce network security policies |
| Load Balancer | Distribute application traffic |
| WAF | Inspect and protect web application traffic |
| Proxy | Mediate requests between clients and destinations |

A single appliance or cloud service may provide multiple functions, but their responsibilities remain conceptually distinct.

# 🗁 Cloud Firewall Services

Major cloud providers offer managed firewall and network security capabilities.

| Provider | Service | Primary role |
|---|---|---|
| AWS | Security Groups | Stateful resource-level filtering |
| AWS | Network ACLs | Stateless subnet-level filtering |
| AWS | AWS Network Firewall | Managed network firewall |
| Azure | Network Security Groups | Stateful network traffic filtering |
| Azure | Azure Firewall | Managed centralized network firewall |
| Azure | Web Application Firewall | Web application protection |
| Google Cloud | VPC Firewall Rules | VPC network traffic filtering |
| Google Cloud | Cloud NGFW | Advanced network firewall capabilities |
| Google Cloud | Cloud Armor | Application and edge security |

These services differ in scope, inspection capabilities, rule evaluation, logging, and pricing.

# 🗁 Firewall Basics in AWS

AWS provides multiple layers of network traffic control.

**Security Groups**

Security Groups are stateful virtual firewalls associated with network interfaces and supported resources.

They control inbound and outbound traffic.

Example:

```text
Inbound:
HTTPS TCP 443
Source: 0.0.0.0/0

SSH TCP 22
Source: Approved Admin CIDR
```

List security groups:

```bash
aws ec2 describe-security-groups
```

**Network ACLs**

Network ACLs are stateless subnet-level traffic filters.

They support inbound and outbound rules.

List network ACLs:

```bash
aws ec2 describe-network-acls
```

**AWS Network Firewall**

AWS Network Firewall provides managed network inspection and filtering for VPC traffic.

It supports capabilities such as stateful inspection, stateless rules, and supported intrusion-prevention features.

# 🗁 Firewall Basics in Azure

Azure provides several firewall-related services.

**Network Security Groups**

NSGs filter inbound and outbound traffic for supported network interfaces and subnets.

List NSGs:

```bash
az network nsg list \
  --resource-group rg-network \
  --output table
```

**Azure Firewall**

Azure Firewall provides managed network security and centralized policy enforcement.

It supports network rules, application rules, and supported threat intelligence capabilities.

**Azure Web Application Firewall**

Azure WAF protects supported web application entry points against common web exploits and malicious HTTP traffic.

# 🗁 Firewall Basics in Google Cloud

Google Cloud provides VPC firewall rules and advanced network security services.

**VPC Firewall Rules**

These rules control ingress and egress traffic for supported VPC network resources.

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a rule:

```bash
gcloud compute firewall-rules describe allow-https
```

**Cloud NGFW**

Cloud Next Generation Firewall provides advanced firewall capabilities, including supported inspection and security features.

**Cloud Armor**

Cloud Armor provides application and edge protection for supported services, including protection against common web attacks and distributed denial-of-service attacks.

# 🗁 Firewall Troubleshooting

Firewall-related connectivity failures can occur at multiple layers.

Common problems:

| Problem | Possible cause | Investigation |
|---|---|---|
| Website unreachable | HTTPS blocked | Inspect inbound rules |
| SSH fails | Admin source not allowed | Verify source CIDR |
| Application cannot access database | Database port blocked | Inspect application-to-database rules |
| DNS resolution fails | DNS traffic blocked | Check UDP/TCP 53 |
| Outbound API request fails | Egress policy denies destination | Inspect egress rules |
| Load balancer health checks fail | Health-check source or port blocked | Verify health-check policy |
| Traffic works in one direction only | Stateless return rule missing | Inspect both directions |
| Unexpected traffic allowed | Overly broad rule or policy precedence | Review effective policies |

**Linux connectivity tools**

Check listening ports:

```bash
sudo ss -tulpen
```

Check local firewall status:

```bash
sudo ufw status verbose
```

Inspect iptables rules:

```bash
sudo iptables -L -n -v
```

Inspect nftables rules:

```bash
sudo nft list ruleset
```

Test a TCP connection:

```bash
nc -vz example.com 443
```

Inspect packets:

```bash
sudo tcpdump -ni any port 443
```

Check the route:

```bash
ip route
```

A failed connection does not automatically indicate a firewall problem. Routing, DNS, service availability, and application configuration should also be investigated.

# 🗁 Firewall Best Practices

* Apply least-privilege access policies.
* Use default deny where appropriate.
* Restrict administrative access to trusted sources.
* Avoid exposing database ports to the public internet.
* Separate public, application, and database zones.
* Use stateful filtering for ordinary connection-oriented workloads where appropriate.
* Understand stateless return-traffic requirements.
* Use WAF protection for internet-facing web applications.
* Centralize firewall logging.
* Review unused and overly broad rules.
* Document rule ownership and business purpose.
* Monitor denied and unusual traffic.
* Use infrastructure as code for repeatable policy deployment.
* Test firewall changes before production rollout.
* Maintain redundant firewall infrastructure for critical services.
* Combine network controls with application authentication and authorization.

# 🗁 Practical Lab: Configure a Linux Firewall

**Scenario**

Configure a Linux server that hosts a web application.

Requirements:

* Allow SSH from an administrator's network.
* Allow HTTP.
* Allow HTTPS.
* Deny unnecessary inbound services.
* Verify firewall behavior.

**Step 1: Inspect existing rules**

```bash
sudo ufw status verbose
```

**Step 2: Set default policies**

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Step 3: Allow SSH from an approved network**

```bash
sudo ufw allow from 192.0.2.0/24 \
  to any port 22 proto tcp
```

**Step 4: Allow HTTP and HTTPS**

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

**Step 5: Enable the firewall**

```bash
sudo ufw enable
```

Before enabling a firewall on a remote server, ensure that the administrative access rule is correct so that the current management connection is not unintentionally blocked.

**Step 6: Inspect rules**

```bash
sudo ufw status numbered
```

**Step 7: Test connectivity**

From an approved network, test SSH.

From a client, test HTTP and HTTPS:

```bash
curl -I http://SERVER_IP
curl -I https://SERVER_IP
```

**Step 8: Verify denied traffic**

Attempt to access a port that has no matching allow rule.

Confirm that the connection is blocked.

**Step 9: Inspect logs**

```bash
sudo journalctl -k
```

Depending on the Linux distribution and firewall logging configuration, firewall events may also be available through system logs.

# 🗁 Practical Architecture Exercise

Design a secure three-tier cloud application.

Requirements:

* Public web tier.
* Private application tier.
* Private database tier.
* Centralized firewall policy.
* Restricted administrative access.
* Web application protection.
* Firewall logging.

```mermaid
flowchart TD
    Internet["Internet"]
    WAF["Web Application Firewall"]
    PublicFW["Network Firewall"]
    LB["Public Load Balancer"]
    Web["Web Tier"]
    AppFW["Internal Firewall Policy"]
    App["Private Application Tier"]
    DBFW["Database Firewall Policy"]
    DB["Private Database Tier"]
    Admin["Approved Admin Network"]

    Internet --> WAF
    WAF --> PublicFW
    PublicFW --> LB
    LB --> Web
    Web --> AppFW
    AppFW --> App
    App --> DBFW
    DBFW --> DB
    Admin --> PublicFW
```

Define the following policies:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---:|---|
| Internet | Web entry point | TCP | 443 | Allow |
| Web tier | Application tier | TCP | 8080 | Allow |
| Application tier | Database | TCP | 5432 | Allow |
| Admin network | Management endpoint | TCP | 22 | Allow |
| Internet | Database | TCP | 5432 | Deny |
| Internet | Application tier | Any | Any | Deny |

Explain how your design prevents unauthorized access between security zones.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a firewall?
2. Why are firewalls important in cloud environments?
3. How does a firewall evaluate network traffic?
4. What is the difference between stateful and stateless filtering?
5. What is a default deny policy?
6. What is the purpose of ingress and egress rules?
7. How does a packet-filtering firewall work?
8. What is a Next-Generation Firewall?
9. How does a WAF differ from a network firewall?
10. What is host-based firewall protection?
11. Why is network segmentation important?
12. What is the difference between a firewall, router, and NAT?
13. Why should firewall logs be centralized?
14. How do AWS Security Groups differ from Network ACLs?
15. What is the purpose of Azure Firewall?
16. How do Google Cloud VPC firewall rules control traffic?

**Practical Exercises**

1. Configure Linux UFW rules.
2. Create an inbound HTTPS firewall rule.
3. Restrict SSH access to an administrator CIDR.
4. Configure outbound firewall policies.
5. Compare stateful and stateless filtering.
6. Inspect Linux firewall rules using nftables.
7. Design firewall policies for a three-tier application.
8. Investigate a blocked database connection.
9. Configure AWS Security Groups.
10. Configure Azure NSGs.
11. Create Google Cloud VPC firewall rules.
12. Draw a centralized cloud firewall architecture using Mermaid.

# 🗁 Summary

A firewall monitors and controls network traffic according to security policies.

Firewalls can operate at different network layers and provide capabilities ranging from basic packet filtering to advanced application inspection and threat prevention.

Cloud environments commonly combine resource-level firewalls, subnet-level controls, centralized firewall services, host-based protection, and web application firewalls.

A strong firewall architecture follows least privilege, uses network segmentation, monitors traffic decisions, and protects both inbound and outbound communication.

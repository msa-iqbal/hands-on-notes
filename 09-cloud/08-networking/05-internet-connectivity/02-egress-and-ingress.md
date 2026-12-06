# Egress and Ingress

Egress and ingress describe the direction of network traffic relative to a network, cloud environment, or security boundary.

Ingress refers to traffic entering a network or resource. Egress refers to traffic leaving a network or resource.

These concepts are fundamental to cloud networking because they determine how applications communicate with users, external services, other cloud networks, and on-premises infrastructure.

Understanding ingress and egress is essential for configuring firewalls, designing secure architectures, controlling network costs, and troubleshooting connectivity.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand ingress and egress traffic.
* Distinguish inbound and outbound network connections.
* Understand ingress and egress firewall rules.
* Configure traffic policies for cloud workloads.
* Understand NAT and internet connectivity.
* Design controlled application ingress and egress.
* Understand network egress costs.
* Compare ingress and egress implementations across cloud providers.
* Troubleshoot traffic-flow problems.

# 🗁 What Is Ingress?

Ingress is network traffic entering a network, system, application, or security boundary.

Examples include:

* Users accessing a public website.
* An API client sending a request.
* An administrator connecting to a virtual machine.
* An application receiving traffic from another service.
* A remote office connecting to a cloud network through a VPN.

Example:

```text id="f5k2qw"
Internet Client
      |
      | HTTPS Request
      v
Public Load Balancer
      |
      v
Application Server
```

Ingress policies determine which external or internal sources are permitted to communicate with a resource.

# 🗁 What Is Egress?

Egress is network traffic leaving a network, system, application, or security boundary.

Examples include:

* A web server responding to a client.
* An application calling an external API.
* A virtual machine downloading software updates.
* A database exporting data.
* A workload sending logs to an external monitoring service.

Example:

```text id="m8r3yt"
Application Server
      |
      | HTTPS Request
      v
External API
```

Egress policies determine which destinations and services a workload can access.

# 🗁 Ingress vs Egress

| Feature | Ingress | Egress |
|---|---|---|
| Direction | Entering | Leaving |
| Common description | Inbound traffic | Outbound traffic |
| Source | External or another network | Local workload or network |
| Destination | Local workload or network | External or another network |
| Security focus | Who can connect to us? | Where can we connect? |
| Example | HTTPS request to a website | API request from an application |
| Typical control | Inbound firewall rule | Outbound firewall rule |

The meaning of ingress and egress is relative to the boundary being examined.

For example, traffic leaving a load balancer and entering an application server is egress from the load balancer but ingress to the application server.

# 🗁 Understanding Traffic Direction

Consider a three-tier cloud application:

```mermaid id="x2d5wq"
flowchart TD
    User["Internet User"]
    LB["Public Load Balancer"]
    App["Private Application"]
    DB["Private Database"]
    API["External API"]

    User -->|"Ingress"| LB
    LB -->|"Egress from LB"| App
    App -->|"Ingress to App"| App
    App -->|"Egress"| DB
    App -->|"Egress"| API
```

Traffic direction must always be evaluated from the perspective of the component or security boundary being discussed.

# 🗁 Ingress Traffic Flow

A typical internet-facing application receives requests through a public endpoint.

```mermaid id="qv7j3h"
sequenceDiagram
    participant Client as Internet Client
    participant LB as Public Load Balancer
    participant App as Application
    participant DB as Database

    Client->>LB: HTTPS Request
    LB->>App: Forward Request
    App->>DB: Database Query
    DB-->>App: Query Result
    App-->>LB: Application Response
    LB-->>Client: HTTPS Response
```

The ingress path includes the public frontend and the permitted connections to backend services.

A secure ingress architecture should:

* Expose only required public endpoints.
* Use HTTPS for sensitive application traffic.
* Restrict backend access to approved sources.
* Validate requests at the application layer.
* Use load balancers and web application firewalls where appropriate.
* Monitor inbound connection patterns.

# 🗁 Egress Traffic Flow

A workload may need to access external services for software updates, APIs, object storage, or other dependencies.

```mermaid id="h8q6wm"
sequenceDiagram
    participant App as Cloud Application
    participant NAT as NAT Gateway
    participant Internet as Public Internet
    participant API as External API

    App->>NAT: Outbound Request
    NAT->>Internet: Forward Translated Traffic
    Internet->>API: Deliver Request
    API-->>Internet: Response
    Internet-->>NAT: Return Traffic
    NAT-->>App: Deliver Response
```

A controlled egress architecture should:

* Restrict unnecessary external destinations.
* Use managed NAT services where appropriate.
* Prefer private service connectivity when available.
* Monitor outbound traffic.
* Protect sensitive data against unauthorized transfer.
* Avoid unrestricted outbound access for sensitive workloads.

# 🗁 Ingress Security Rules

Ingress rules define which incoming connections are allowed or denied.

Example policy:

| Source | Protocol | Port | Action |
|---|---|---:|---|
| Internet | TCP | 443 | Allow |
| Internet | TCP | 80 | Allow for HTTPS redirect |
| Approved admin CIDR | TCP | 22 | Allow |
| Application subnet | TCP | 8080 | Allow |
| Internet | TCP | 3306 | Deny |

Important considerations:

* Use specific source CIDR ranges.
* Expose only required ports.
* Restrict administrative protocols.
* Separate public and private workloads.
* Use application authentication in addition to network controls.
* Review rules regularly.

An ingress rule that permits a connection does not guarantee that an application is listening or that application-level authorization will succeed.

# 🗁 Egress Security Rules

Egress rules define which outbound connections are allowed or denied.

Example policy:

| Destination | Protocol | Port | Action |
|---|---|---:|---|
| Approved DNS resolver | UDP/TCP | 53 | Allow |
| Approved HTTPS APIs | TCP | 443 | Allow |
| Internal database network | TCP | 5432 | Allow |
| Unapproved external destinations | Any | Any | Deny |

Egress restrictions help reduce:

* Unauthorized data transfer.
* Malware command-and-control communication.
* Unnecessary internet exposure.
* Access to untrusted external services.
* Unexpected network consumption.

Some applications require access to package repositories, identity providers, telemetry endpoints, and cloud control-plane services. Their dependencies should be identified before applying restrictive egress policies.

# 🗁 Stateful and Stateless Filtering

Firewall implementations can be stateful or stateless.

**Stateful filtering**

A stateful firewall tracks connection state and generally allows response traffic for permitted connections without requiring a separate reverse-direction rule.

Example:

```text id="3z1w7q"
Outbound:
Application → External API
TCP 443: Allowed

Return:
External API → Application
Established response: Allowed
```

**Stateless filtering**

A stateless firewall evaluates each packet independently.

For a permitted outbound connection, the return traffic may require an explicit inbound rule that allows the relevant response traffic.

| Feature | Stateful | Stateless |
|---|---|---|
| Connection tracking | Yes | No |
| Response traffic | Automatically handled for tracked connections | Requires explicit rules |
| Rule management | Often simpler | Requires careful bidirectional configuration |
| Common example | AWS Security Groups | AWS Network ACLs |

The exact behavior depends on the networking service and its configuration.

# 🗁 Ingress and Egress in AWS

AWS uses multiple networking controls to manage inbound and outbound traffic.

**Security Groups**

Security groups are stateful virtual firewalls associated with network interfaces and supported resources.

Example inbound rule:

```text id="z6j7rw"
Type: HTTPS
Protocol: TCP
Port: 443
Source: 0.0.0.0/0
```

Example outbound rule:

```text id="y4r8nx"
Type: HTTPS
Protocol: TCP
Port: 443
Destination: Approved Network
```

List security groups:

```bash id="3x8zv1"
aws ec2 describe-security-groups
```

Inspect a specific security group:

```bash id="9r2b6d"
aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx
```

**Network ACLs**

Network ACLs are stateless subnet-level traffic filters.

They support inbound and outbound rules and use numbered rule evaluation.

List network ACLs:

```bash id="q5f9tm"
aws ec2 describe-network-acls
```

**VPC Flow Logs**

VPC Flow Logs capture information about IP traffic to and from network interfaces and supported network resources.

They help investigate accepted and rejected traffic.

# 🗁 Ingress and Egress in Azure

Azure uses Network Security Groups (NSGs), Azure Firewall, and other networking services to control traffic.

**Network Security Groups**

NSGs contain inbound and outbound security rules.

Example inbound rule:

```text id="p5j9wa"
Name: Allow-HTTPS
Direction: Inbound
Protocol: TCP
Port: 443
Source: Internet
Action: Allow
```

Example outbound rule:

```text id="v2n6qs"
Name: Allow-Approved-API
Direction: Outbound
Protocol: TCP
Port: 443
Destination: Approved Service
Action: Allow
```

List NSGs:

```bash id="b7c3mk"
az network nsg list \
  --resource-group rg-network \
  --output table
```

Inspect NSG rules:

```bash id="g8x4yp"
az network nsg rule list \
  --resource-group rg-network \
  --nsg-name application-nsg \
  --output table
```

**Azure Firewall**

Azure Firewall provides centralized network filtering and supported application-level traffic controls.

It can be used to enforce outbound access policies and inspect traffic flows according to the configured rules.

**Network Watcher**

Network Watcher provides diagnostic capabilities for investigating connectivity and network behavior.

# 🗁 Ingress and Egress in Google Cloud

Google Cloud uses VPC firewall rules to control traffic to and from supported network resources.

Firewall rules can be configured with:

* Direction.
* Priority.
* Network.
* Source or destination ranges.
* Protocols and ports.
* Target tags or supported service-account selectors.
* Allow or deny action.

Example ingress firewall rule:

```bash id="h3m9vz"
gcloud compute firewall-rules create allow-web-ingress \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

Example egress firewall rule:

```bash id="k7w2qa"
gcloud compute firewall-rules create allow-https-egress \
  --network=production-vpc \
  --direction=EGRESS \
  --action=ALLOW \
  --rules=tcp:443 \
  --destination-ranges=0.0.0.0/0 \
  --target-tags=application-server
```

List firewall rules:

```bash id="d4v8ny"
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Google Cloud VPC firewall rules are stateful. Applicable firewall policies and hierarchical rules can also affect the final traffic decision.

# 🗁 NAT and Egress Connectivity

Private workloads often require outbound internet connectivity without receiving direct public IP addresses.

Network Address Translation (NAT) allows private resources to communicate with external destinations through a managed or self-managed translation point.

Example:

```text id="w8q3zn"
Private VM:
10.0.2.10

NAT Public Address:
203.0.113.20

External API:
198.51.100.50
```

The NAT service translates the private source address for outbound communication.

```mermaid id="p2v6xr"
flowchart TD
    PrivateVM["Private VM"]
    NAT["NAT Gateway"]
    Internet["Public Internet"]
    API["External API"]

    PrivateVM --> NAT
    NAT --> Internet
    Internet --> API
    API --> Internet
    Internet --> NAT
    NAT --> PrivateVM
```

NAT is commonly used for outbound IPv4 connectivity. It does not provide general unsolicited inbound connectivity to private workloads.

# 🗁 Ingress Through Load Balancers

Load balancers provide a controlled entry point for internet-facing applications.

They receive incoming connections and distribute traffic across backend resources.

```mermaid id="j7q3kw"
flowchart TD
    Users["Internet Users"] --> PublicLB["Public Load Balancer"]
    PublicLB --> WebA["Web Server A"]
    PublicLB --> WebB["Web Server B"]
    PublicLB --> WebC["Web Server C"]
    WebA --> App["Private Application Tier"]
    WebB --> App
    WebC --> App
```

Benefits include:

* Centralized traffic entry.
* Backend health checks.
* Traffic distribution.
* TLS termination where supported.
* Reduced direct exposure of backend resources.
* Improved availability.

Load balancer listeners and backend rules should permit only the required traffic.

# 🗁 Egress Through Centralized Firewalls

Large organizations often route outbound traffic through centralized firewall infrastructure.

This provides consistent inspection and policy enforcement across multiple networks.

```mermaid id="y6m3vb"
flowchart TD
    AppA["Production VPC"] --> Hub["Central Network Hub"]
    AppB["Development VPC"] --> Hub
    AppC["Shared Services VPC"] --> Hub
    Hub --> FW["Central Firewall"]
    FW --> NAT["NAT Gateway"]
    NAT --> Internet["Public Internet"]
```

Benefits include:

* Centralized outbound policy.
* Better traffic visibility.
* Consistent filtering.
* Reduced unmanaged internet access.
* Easier compliance monitoring.

The architecture must account for firewall capacity, routing symmetry, availability, and regional connectivity.

# 🗁 Private Service Connectivity

Not every outbound request needs to traverse the public internet.

Cloud providers offer private connectivity options for supported services.

Examples include:

* AWS VPC endpoints and AWS PrivateLink.
* Azure Private Link and service endpoints.
* Google Cloud Private Service Connect and Private Google Access.

Private connectivity can reduce public exposure and, depending on the service and topology, avoid certain internet egress paths.

A private endpoint does not automatically guarantee that every service interaction remains private. DNS, routing, service configuration, and public-access settings must also be reviewed.

# 🗁 Egress Cost Management

Cloud providers commonly charge for some forms of outbound data transfer.

Ingress and egress pricing varies by provider, region, service, destination, and traffic path.

Common egress cost sources include:

* Internet data transfer.
* Cross-region traffic.
* Cross-zone traffic.
* NAT Gateway processing.
* Inter-region replication.
* External API communication.
* Content delivery and origin traffic.

Cost optimization techniques:

* Use a content delivery network for frequently accessed content.
* Keep communicating services close together.
* Use private service connectivity where appropriate.
* Avoid unnecessary cross-region traffic.
* Compress data where practical.
* Cache repeated API responses.
* Monitor NAT processing and data transfer.
* Review architecture-level data movement.

Always evaluate pricing using the provider's current regional pricing model.

# 🗁 Ingress and Egress Monitoring

Monitoring helps identify unusual traffic and operational problems.

Important signals include:

* Inbound connection volume.
* Outbound connection volume.
* Bytes transferred.
* Denied traffic.
* Unexpected external destinations.
* NAT utilization.
* Firewall events.
* Load-balancer health.
* Network latency.
* Application response times.

Provider tools include:

| Provider | Monitoring capabilities |
|---|---|
| AWS | VPC Flow Logs, CloudWatch, CloudTrail, Network Firewall logging |
| Azure | Azure Monitor, Network Watcher, Firewall logs |
| Google Cloud | VPC Flow Logs, Cloud Monitoring, Firewall Rules Logging |

For sensitive environments, centralize network logs and correlate them with identity, application, and security events.

# 🗁 Common Ingress Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Website unreachable | Inbound firewall rule missing | Inspect security rules |
| SSH connection fails | Port 22 blocked | Check source restrictions |
| Load balancer reports unhealthy backend | Backend port or health-check mismatch | Inspect listener and health checks |
| Public IP unreachable | Missing route or incorrect frontend | Inspect routing and public addressing |
| Application receives no requests | Service not listening | Check application process |

# 🗁 Common Egress Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot access internet | Missing default route | Inspect route table |
| Private VM cannot download updates | NAT missing or misconfigured | Inspect NAT configuration |
| External API calls fail | Egress policy blocks destination | Inspect firewall rules |
| DNS requests fail | DNS resolver unreachable | Inspect DNS and UDP/TCP 53 policies |
| Unexpected network costs | Excessive outbound transfer | Review data transfer metrics |
| Traffic bypasses inspection | Incorrect route configuration | Inspect effective routes |

# 🗁 Ingress and Egress Best Practices

* Apply least-privilege network rules.
* Separate inbound and outbound policies.
* Expose only necessary public endpoints.
* Use load balancers for public application entry.
* Restrict administrative access.
* Control outbound destinations for sensitive workloads.
* Use NAT for private IPv4 egress when appropriate.
* Prefer private service connectivity where supported.
* Monitor accepted and rejected traffic.
* Centralize security logging.
* Review network rules regularly.
* Avoid unrestricted egress in sensitive environments.
* Design redundant egress paths for critical applications.
* Monitor data transfer costs.
* Test connectivity after security policy changes.

# 🗁 Practical Lab: Configure Ingress and Egress Policies

**Scenario**

Build a three-tier cloud application with controlled network traffic.

Requirements:

* Public load balancer.
* Private application tier.
* Private database tier.
* HTTPS ingress.
* Restricted application-to-database communication.
* Controlled outbound internet access.
* Centralized traffic monitoring.

**Step 1: Define the network**

```text id="q7m3xa"
VPC: 10.100.0.0/16

Public Subnet:       10.100.1.0/24
Application Subnet:  10.100.2.0/24
Database Subnet:     10.100.3.0/24
```

**Step 2: Configure ingress rules**

Allow:

```text id="n5k2wb"
Internet → Load Balancer
TCP 443
```

Allow:

```text id="v3m8qa"
Load Balancer → Application
TCP 8080
```

**Step 3: Configure database access**

Allow:

```text id="a9r4xy"
Application Subnet → Database
TCP 5432
```

Do not allow direct internet access to the database.

**Step 4: Configure egress rules**

Allow the application tier to access approved external HTTPS services.

Use NAT or a centralized egress firewall according to the architecture.

**Step 5: Configure monitoring**

Enable supported network flow logging and firewall logging.

**Step 6: Test connectivity**

Verify:

* HTTPS ingress works.
* Unauthorized inbound ports are blocked.
* Application-to-database traffic succeeds.
* Direct internet access to the database fails.
* Approved outbound API access works.
* Unapproved destinations are blocked.
* Logs record the expected traffic decisions.

**Step 7: Draw the architecture**

```mermaid id="k9x2wd"
flowchart TD
    Internet["Internet"]
    LB["Public Load Balancer"]
    App["Private Application"]
    DB["Private Database"]
    FW["Egress Firewall"]
    NAT["NAT Gateway"]
    API["Approved External API"]

    Internet -->|"Ingress HTTPS"| LB
    LB -->|"Allowed Backend Traffic"| App
    App -->|"Database Connection"| DB
    App -->|"Controlled Egress"| FW
    FW --> NAT
    NAT --> API
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is ingress traffic?
2. What is egress traffic?
3. Why are ingress and egress relative to a network boundary?
4. How do stateful and stateless firewalls differ?
5. What is the purpose of an egress firewall policy?
6. How does NAT support private workload connectivity?
7. Why are public load balancers useful for ingress?
8. What is centralized egress inspection?
9. How can private service connectivity reduce public exposure?
10. What factors affect cloud network egress costs?
11. Which tools can help monitor cloud network traffic?
12. Why should sensitive workloads restrict outbound connections?

**Practical Exercises**

1. Configure an HTTPS ingress rule.
2. Create an outbound HTTPS security rule.
3. Compare AWS Security Groups and Network ACLs.
4. Configure Azure NSG inbound and outbound rules.
5. Create Google Cloud ingress and egress firewall rules.
6. Design a centralized egress architecture.
7. Configure private workload outbound connectivity through NAT.
8. Design a three-tier application security policy.
9. Analyze network flow logs.
10. Troubleshoot blocked outbound API communication.

# 🗁 Summary

Ingress and egress describe traffic entering and leaving a network or resource boundary.

Ingress controls determine which sources can access workloads, while egress controls determine which destinations workloads can reach.

Secure cloud architectures combine firewall rules, routing, NAT, load balancers, private service connectivity, monitoring, and centralized policy enforcement to control traffic in both directions.

Effective ingress and egress management improves security, operational visibility, reliability, and network cost control.

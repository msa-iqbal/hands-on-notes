# Cloud Network Architecture

Cloud network architecture describes how virtual networks, subnets, routing components, security boundaries, gateways, and connectivity services are organized to support cloud applications.

A well-designed architecture provides secure communication, predictable traffic flow, scalability, availability, and operational visibility.

Network architecture decisions affect application performance, infrastructure costs, security posture, disaster recovery, and the ability to integrate cloud workloads with external environments.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand cloud network architecture principles.
* Design network topologies for different workloads.
* Apply layered network architecture.
* Understand hub-and-spoke and mesh architectures.
* Design multi-tier cloud networks.
* Plan IP address allocation and network segmentation.
* Understand centralized and distributed network services.
* Design multi-zone and multi-region connectivity.
* Identify common architecture trade-offs.
* Document cloud network architecture using Mermaid.

# 🗁 Cloud Network Architecture Principles

Cloud network architecture should follow a set of design principles.

**Isolation**

Separate workloads and environments using virtual networks, subnets, accounts, projects, subscriptions, and security policies.

**Least privilege**

Permit only the network communication required by applications and users.

**Scalability**

Design address ranges, routing, and connectivity so that the network can accommodate future growth.

**High availability**

Avoid unnecessary single points of failure in critical network paths.

**Observability**

Collect network flow records, traffic metrics, connectivity information, and security events.

**Automation**

Use Infrastructure as Code to create repeatable and reviewable network configurations.

**Cost efficiency**

Consider data transfer, gateways, NAT, load balancing, VPN, and cross-region communication costs.

# 🗁 Architectural Layers

A cloud network can be organized into logical layers.

| Layer | Responsibility | Example |
|---|---|---|
| Edge | External traffic entry and exit | CDN, public load balancer |
| Connectivity | Connects networks and external environments | VPN, transit gateway |
| Network | Provides IP connectivity | VPC, VNet, subnet |
| Routing | Determines traffic paths | Route tables, route propagation |
| Security | Controls communication | Firewalls, security groups |
| Application | Hosts application workloads | Web and application servers |
| Data | Hosts persistent data services | Private databases |

A layered design makes responsibilities easier to understand and manage.

```mermaid id="x4j8pa"
flowchart TD
    Internet["Internet and External Networks"] --> Edge["Edge Layer"]
    Edge --> Connectivity["Connectivity Layer"]
    Connectivity --> Network["Virtual Network Layer"]
    Network --> Routing["Routing Layer"]
    Routing --> Security["Security Layer"]
    Security --> Application["Application Layer"]
    Application --> Data["Data Layer"]
```

These are logical responsibilities. A particular cloud provider may implement multiple layers through one managed service.

# 🗁 Three-Tier Network Architecture

A three-tier architecture separates web, application, and database workloads.

**Web tier**

Receives application traffic through an internet-facing load balancer or another approved entry point.

**Application tier**

Processes business logic and communicates with required internal services.

**Database tier**

Stores persistent application data and permits access only from authorized workloads.

```mermaid id="m3g7qz"
flowchart TD
    Internet["Internet"] --> WAF["Web Application Firewall"]
    WAF --> LB["Public Load Balancer"]
    LB --> WEB["Web Subnet"]
    WEB --> APP["Application Subnet"]
    APP --> DB["Private Database Subnet"]
    APP --> CACHE["Private Cache"]
```

**Security boundaries**

| Tier | Inbound traffic | Outbound traffic |
|---|---|---|
| Web | Approved load balancer traffic | Application tier |
| Application | Web tier and approved internal clients | Database, cache, and approved services |
| Database | Application tier only | Required management and backup services |

Actual policies should be based on application requirements, not simply subnet names.

# 🗁 Single-VPC Architecture

A single-VPC architecture places an application environment inside one virtual network.

Example:

```mermaid id="p8d2rf"
flowchart TD
    Internet["Internet"] --> IGW["Internet Gateway"]
    IGW --> VPC["Production VPC"]
    VPC --> Public["Public Subnet"]
    VPC --> Private["Private Application Subnet"]
    VPC --> Database["Private Database Subnet"]
    Public --> LB["Load Balancer"]
    LB --> Private
    Private --> Database
```

**Advantages**

* Simple architecture.
* Centralized network administration.
* Straightforward routing.
* Suitable for small and medium workloads.

**Limitations**

* Shared network boundaries.
* Potentially larger security blast radius.
* More difficult isolation as workloads grow.
* Address planning becomes important.

# 🗁 Multi-VPC Architecture

A multi-VPC architecture uses multiple isolated virtual networks for different applications, environments, teams, or business units.

Example:

```mermaid id="g6r4vt"
flowchart TD
    Shared["Shared Services VPC"] --> Prod["Production VPC"]
    Shared --> Dev["Development VPC"]
    Shared --> Test["Testing VPC"]
    Shared --> Security["Security VPC"]
```

Possible separation models include:

* Environment-based VPCs.
* Application-based VPCs.
* Business-unit VPCs.
* Regulatory-boundary VPCs.
* Shared-services VPCs.

**Advantages**

* Stronger network isolation.
* Independent IP address planning.
* Separate routing and security policies.
* Better organizational boundaries.

**Limitations**

* More complicated connectivity.
* Increased operational overhead.
* Greater need for centralized network management.
* Potentially higher network service costs.

# 🗁 Hub-and-Spoke Architecture

Hub-and-spoke is a network topology in which a central hub provides connectivity for multiple spoke networks.

The hub commonly hosts shared networking services.

Examples:

* Centralized firewall.
* VPN connectivity.
* Network inspection.
* Shared DNS forwarding.
* Transit routing.
* Administrative access.

```mermaid id="h2j7kd"
flowchart TD
    Internet["Internet"] --> Hub["Hub Network"]
    OnPrem["On-Premises Data Center"] --> Hub
    Hub --> Prod["Production Spoke"]
    Hub --> Dev["Development Spoke"]
    Hub --> Test["Testing Spoke"]
    Hub --> Shared["Shared Services Spoke"]
```

**Advantages**

* Centralized security inspection.
* Shared connectivity services.
* Simplified administration at scale.
* Consistent network governance.

**Disadvantages**

* Hub capacity can become a bottleneck.
* Hub failure can affect many spokes.
* Routing configuration can become complex.
* Traffic may take longer paths.

**Important design considerations**

* Provide sufficient hub capacity.
* Plan redundant connectivity.
* Control route propagation.
* Prevent unintended transitive communication.
* Design failure isolation.
* Monitor hub traffic and resource utilization.

# 🗁 Full-Mesh Architecture

A full-mesh topology connects each network directly to every other network.

```mermaid id="w8p4cz"
flowchart TD
    A["Network A"] <--> B["Network B"]
    A <--> C["Network C"]
    A <--> D["Network D"]
    B <--> C
    B <--> D
    C <--> D
```

For \(n\) networks, the number of unique connections in a full mesh is:

\[
\frac{n(n-1)}{2}
\]

For example:

* 3 networks require 3 connections.
* 4 networks require 6 connections.
* 5 networks require 10 connections.
* 10 networks require 45 connections.

**Advantages**

* Direct network connectivity.
* Potentially shorter traffic paths.
* No mandatory central transit network.

**Disadvantages**

* Connection count grows rapidly.
* Routing and policy management become difficult.
* Operational complexity increases.
* Address and route conflicts require careful management.

Full mesh is useful for a limited number of networks with direct connectivity requirements. Large environments commonly use hub-and-spoke or transit architectures.

# 🗁 Transit Network Architecture

A transit network provides centralized connectivity between multiple virtual networks and external environments.

Cloud providers offer different transit services.

| Provider | Common service |
|---|---|
| AWS | AWS Transit Gateway |
| Google Cloud | Network Connectivity Center |
| Microsoft Azure | Virtual WAN |

A transit architecture can simplify connectivity across many networks.

```mermaid id="c9z5nm"
flowchart TD
    Transit["Transit Network"] --> A["Production VPC"]
    Transit --> B["Development VPC"]
    Transit --> C["Shared Services VPC"]
    Transit --> D["On-Premises Network"]
    Transit --> E["Remote Region"]
```

Transit connectivity does not automatically mean every attached network can communicate with every other network. Route tables, segmentation, firewall rules, and service-specific policies determine actual reachability.

# 🗁 Environment-Based Network Architecture

Separating development, testing, staging, and production environments helps reduce accidental access and operational risk.

Example:

```mermaid id="e2x6wv"
flowchart TD
    Organization["Cloud Organization"] --> Development["Development Network"]
    Organization --> Testing["Testing Network"]
    Organization --> Staging["Staging Network"]
    Organization --> Production["Production Network"]
```

Recommended practices:

* Keep production workloads isolated.
* Restrict development-to-production connectivity.
* Use separate administrative permissions.
* Avoid sharing production credentials with non-production systems.
* Apply environment-specific firewall policies.
* Control access to shared services.

The separation may use different VPCs or VNets, different cloud accounts or subscriptions, or a combination of these boundaries.

# 🗁 IP Address Planning Architecture

IP address planning is a foundational network architecture activity.

Poor planning can create overlapping address ranges, routing conflicts, and difficult hybrid connectivity.

Example address plan:

| Network | CIDR |
|---|---|
| Production VPC | `10.10.0.0/16` |
| Development VPC | `10.20.0.0/16` |
| Testing VPC | `10.30.0.0/16` |
| Shared services | `10.40.0.0/16` |
| On-premises network | `10.50.0.0/16` |

Example production subnet allocation:

| Subnet | CIDR |
|---|---|
| Public subnet A | `10.10.1.0/24` |
| Public subnet B | `10.10.2.0/24` |
| Application subnet A | `10.10.11.0/24` |
| Application subnet B | `10.10.12.0/24` |
| Database subnet A | `10.10.21.0/24` |
| Database subnet B | `10.10.22.0/24` |

Before finalizing an address plan, consider:

* Existing data center ranges.
* Other cloud networks.
* VPN-connected networks.
* Partner networks.
* Future expansion.
* IPv6 requirements.
* Provider subnet reservation rules.

# 🗁 Multi-Availability-Zone Architecture

Deploying workloads across multiple availability zones helps protect applications against zone-level failures.

Example:

```mermaid id="t6b4kv"
flowchart TD
    Internet["Internet"] --> LB["Regional Load Balancer"]
    LB --> AZ1["Availability Zone A"]
    LB --> AZ2["Availability Zone B"]
    AZ1 --> APP1["Application Instance A"]
    AZ2 --> APP2["Application Instance B"]
    APP1 --> DB["Highly Available Database"]
    APP2 --> DB
```

Design considerations:

* Deploy redundant application instances.
* Use load balancing with health checks.
* Use supported multi-zone database configurations.
* Avoid zone-specific single points of failure.
* Monitor cross-zone traffic.
* Understand zone-specific resource constraints.

Availability-zone behavior and subnet design differ among providers.

# 🗁 Multi-Region Network Architecture

A multi-region architecture deploys workloads in multiple geographic regions.

It can support disaster recovery, geographic distribution, and regional resilience.

```mermaid id="u8c4yf"
flowchart TD
    Users["Global Users"] --> DNS["Global Traffic Management"]
    DNS --> R1["Region A"]
    DNS --> R2["Region B"]
    R1 --> APP1["Application Cluster A"]
    R2 --> APP2["Application Cluster B"]
    APP1 <--> DATA["Data Replication"]
    DATA <--> APP2
```

Common approaches include:

**Active-active**

Both regions serve production traffic simultaneously.

**Active-passive**

One region serves production traffic while another is maintained as a standby environment.

**Pilot light**

A minimal secondary environment remains available and can be expanded during recovery.

**Warm standby**

A smaller but operational secondary environment is maintained and can scale during a disaster.

Multi-region design introduces additional challenges:

* Cross-region latency.
* Data replication consistency.
* Failover orchestration.
* DNS and traffic management.
* Regional service availability.
* Data residency requirements.
* Inter-region transfer costs.

# 🗁 Centralized Network Services

Centralized network services provide common functionality across multiple workloads.

Typical services include:

* DNS resolution and forwarding.
* Firewall inspection.
* Network monitoring.
* VPN connectivity.
* Transit routing.
* Administrative access.
* Security logging.
* Egress filtering.

Example:

```mermaid id="m5j3qx"
flowchart TD
    Hub["Shared Network Services"]
    Hub --> DNS["Central DNS"]
    Hub --> FW["Central Firewall"]
    Hub --> VPN["VPN Gateway"]
    Hub --> LOG["Network Logging"]
    Hub --> ROUTE["Transit Routing"]
    ROUTE --> A["Application Network"]
    ROUTE --> B["Database Network"]
    ROUTE --> C["Development Network"]
```

Centralization improves consistency but creates dependencies on shared infrastructure. Critical services should be designed for resilience and sufficient capacity.

# 🗁 Distributed Network Services

Distributed network services place network functionality closer to the workloads that use it.

Examples:

* Application-specific firewalls.
* Workload-level security policies.
* Regional NAT gateways.
* Local DNS resolvers.
* Service-specific private endpoints.

**Advantages**

* Reduced dependency on a central network.
* Potentially shorter traffic paths.
* Independent workload administration.
* Better alignment with application ownership.

**Disadvantages**

* Policy duplication.
* More complex governance.
* Inconsistent configurations if poorly managed.
* Greater monitoring requirements.

Many cloud architectures use a hybrid approach: centralized governance with distributed enforcement and connectivity.

# 🗁 Network Security Architecture

Network security architecture defines how communication is protected across network boundaries.

Important controls include:

| Control | Purpose |
|---|---|
| Network segmentation | Separates workloads |
| Security groups | Controls resource-level traffic |
| Network ACLs | Filters subnet-level traffic where supported |
| Cloud firewall | Applies network security policies |
| WAF | Protects web applications |
| DDoS protection | Helps mitigate distributed denial-of-service attacks |
| Private endpoints | Avoids public service paths where supported |
| Flow logs | Records network communication metadata |
| VPN | Encrypts supported network connections |

Example security architecture:

```mermaid id="v4p7nc"
flowchart TD
    Internet["Internet"] --> DDoS["DDoS Protection"]
    DDoS --> WAF["Web Application Firewall"]
    WAF --> LB["Load Balancer"]
    LB --> WEB["Web Tier"]
    WEB --> APP["Application Tier"]
    APP --> DB["Private Database"]
    Admin["Administrators"] --> IAM["Identity and Access Management"]
    IAM --> Bastion["Controlled Admin Access"]
    Bastion --> APP
```

A secure architecture combines network-level controls with identity, application, host, and data security.

# 🗁 Network Architecture Trade-Offs

Architecture choices involve trade-offs.

| Design choice | Benefits | Trade-offs |
|---|---|---|
| Single VPC | Simple administration | Less isolation |
| Multi-VPC | Stronger separation | More connectivity complexity |
| Hub-and-spoke | Central governance | Hub dependency |
| Full mesh | Direct connectivity | Many connections |
| Centralized firewall | Consistent inspection | Potential traffic bottleneck |
| Distributed firewall | Local enforcement | Policy governance complexity |
| Multi-zone | Zone resilience | Additional resource and traffic costs |
| Multi-region | Geographic resilience | Replication and failover complexity |

The best architecture depends on business requirements, application dependencies, operational maturity, and cost constraints.

# 🗁 Practical Lab: Design a Production Cloud Network

**Scenario**

An organization operates an e-commerce platform with:

* Public web application.
* Private application services.
* Private PostgreSQL database.
* Shared monitoring services.
* Development and production environments.
* On-premises connectivity.
* Multi-zone production deployment.

**Requirements**

* Production and development must be isolated.
* Internet users can access the web application.
* Databases must not have direct internet access.
* Application services can access approved external APIs.
* Administrators use a controlled private access path.
* Shared monitoring services collect network information.
* Production workloads are distributed across two availability zones.

**Step 1: Design the network boundaries**

```text
Production VPC: 10.10.0.0/16
Development VPC: 10.20.0.0/16
Shared Services: 10.30.0.0/16
On-Premises:     10.40.0.0/16
```

**Step 2: Define production subnets**

| Subnet | CIDR |
|---|---|
| Public A | `10.10.1.0/24` |
| Public B | `10.10.2.0/24` |
| Application A | `10.10.11.0/24` |
| Application B | `10.10.12.0/24` |
| Database A | `10.10.21.0/24` |
| Database B | `10.10.22.0/24` |

**Step 3: Design the architecture**

```mermaid id="k7d2sx"
flowchart TD
    Internet["Internet"] --> WAF["WAF and DDoS Protection"]
    WAF --> LB["Public Load Balancer"]
    LB --> AZ1["Availability Zone A"]
    LB --> AZ2["Availability Zone B"]
    AZ1 --> APP1["Application A"]
    AZ2 --> APP2["Application B"]
    APP1 --> DB["Private Database"]
    APP2 --> DB
    APP1 --> HUB["Shared Services Hub"]
    APP2 --> HUB
    HUB --> MON["Monitoring"]
    HUB --> VPN["Site-to-Site VPN"]
    VPN --> ONPREM["On-Premises"]
    DEV["Development VPC"] --> HUB
```

**Step 4: Define communication policies**

| Source | Destination | Policy |
|---|---|---|
| Internet | Public load balancer | Allow approved HTTPS |
| Load balancer | Web/application tier | Allow required application ports |
| Application tier | Database | Allow database port |
| Application tier | Approved external APIs | Allow controlled egress |
| Development | Production database | Deny by default |
| Administrators | Production workloads | Allow through approved access path |
| Workloads | Monitoring services | Allow required telemetry |

**Step 5: Define operational controls**

* Enable network flow logging.
* Monitor load balancer health.
* Monitor VPN connectivity.
* Review firewall changes.
* Validate route propagation.
* Track cross-zone and cross-region traffic costs.
* Test zone-level recovery.

**Step 6: Document architecture decisions**

Record:

* Network boundaries.
* Address allocation.
* Routing design.
* Security policies.
* Availability requirements.
* Connectivity dependencies.
* Monitoring strategy.
* Cost considerations.
* Disaster recovery requirements.

**Lab completion criteria**

* A complete architecture diagram exists.
* IP ranges do not overlap.
* Production and development are isolated.
* Database access is restricted.
* Internet ingress and egress paths are documented.
* Multi-zone deployment is represented.
* On-premises connectivity is planned.
* Monitoring and recovery requirements are documented.

# 🗁 Architecture Documentation Template

```markdown
# Cloud Network Architecture

## Business Requirements
- Application requirements:
- Availability objectives:
- Security requirements:
- Compliance requirements:
- Performance requirements:

## Network Boundaries
- Production:
- Development:
- Shared services:
- On-premises:

## IP Address Plan
- VPC/VNet CIDRs:
- Subnet CIDRs:
- IPv6 requirements:
- Future expansion:

## Connectivity
- Internet ingress:
- Internet egress:
- Inter-VPC connectivity:
- On-premises connectivity:
- Private service connectivity:

## Security
- Firewall policies:
- Network segmentation:
- Administrative access:
- Logging and monitoring:

## Availability
- Availability zones:
- Multi-region strategy:
- Failover design:

## Operations
- Infrastructure as Code:
- Monitoring:
- Change management:
- Cost management:
```

# 🗁 Best Practices

* Start with application and business requirements.
* Plan IP addressing before network deployment.
* Use network boundaries that reflect trust and ownership.
* Select hub-and-spoke or transit architectures when centralized connectivity is beneficial.
* Avoid unnecessary full-mesh connectivity.
* Design redundant paths for critical network services.
* Separate production and non-production environments.
* Keep databases and internal services private.
* Monitor network traffic and routing behavior.
* Automate architecture deployment and policy enforcement.
* Document all critical dependencies.
* Test failover and recovery procedures.
* Review network costs as traffic grows.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What are the main layers of cloud network architecture?
2. What is a three-tier network architecture?
3. What is the difference between single-VPC and multi-VPC designs?
4. How does hub-and-spoke networking work?
5. Why does full-mesh complexity grow rapidly?
6. What is a transit network?
7. Why is IP address planning important?
8. What is the difference between centralized and distributed network services?
9. What are the benefits and limitations of multi-region architecture?
10. Which factors should influence cloud network architecture decisions?

**Practical Exercises**

1. Design a three-tier production network.
2. Draw a hub-and-spoke network using Mermaid.
3. Calculate the number of connections required for a full mesh of eight networks.
4. Create an IP address allocation plan for four VPCs.
5. Design a multi-zone application architecture.
6. Compare centralized and distributed firewall designs.
7. Create a network architecture decision record.
8. Document a disaster recovery network design.

# 🗁 Summary

Cloud network architecture organizes virtual networks, routing, security, connectivity, and application resources into a coherent infrastructure design.

Common architectures include single-VPC, multi-VPC, hub-and-spoke, full mesh, transit networking, multi-zone, and multi-region designs.

Each approach offers different trade-offs involving isolation, complexity, availability, performance, cost, and operational control.

A successful cloud network architecture begins with clear requirements, deliberate IP address planning, appropriate network segmentation, secure traffic paths, automation, and continuous monitoring.

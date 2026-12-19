# Network Segmentation

Network segmentation is the practice of dividing a network into smaller, logically or physically isolated sections to control communication and reduce security risks.

Instead of allowing every workload to communicate freely, segmentation establishes boundaries between systems according to their function, sensitivity, ownership, and security requirements.

In cloud environments, segmentation is primarily implemented through:

* Virtual networks.
* Subnets.
* Route tables.
* Security groups.
* Network access control lists.
* Network firewalls.
* Private endpoints.
* Identity-aware access policies.
* Kubernetes network policies.
* Service mesh authorization.

Network segmentation is a fundamental component of defense in depth and Zero Trust architecture.

# 🗁 Why Network Segmentation Matters

Without segmentation, a compromised workload may be able to communicate with many other systems in the same network.

This creates opportunities for lateral movement, unauthorized access, and data exfiltration.

Segmentation helps to:

* Limit lateral movement.
* Isolate sensitive workloads.
* Reduce the attack surface.
* Control communication between application tiers.
* Separate production and non-production environments.
* Restrict access to databases.
* Support regulatory and compliance requirements.
* Contain security incidents.
* Improve network visibility and policy enforcement.

# 🗁 Segmentation Architecture

A common cloud architecture separates workloads into public, application, and database segments.

```mermaid
flowchart TB
    INTERNET["Internet"]
    WAF["Web Application Firewall"]
    LB["Public Load Balancer"]

    subgraph VPC["Cloud Virtual Network"]
        subgraph PUBLIC["Public Segment"]
            WEB["Web Tier"]
        end

        subgraph APPLICATION["Application Segment"]
            API["Application Servers"]
            WORKER["Background Workers"]
        end

        subgraph DATA["Database Segment"]
            DB["Database"]
            CACHE["Private Cache"]
        end
    end

    INTERNET --> WAF
    WAF --> LB
    LB --> WEB
    WEB --> API
    API --> WORKER
    API --> DB
    API --> CACHE
```

The architecture restricts communication to required paths.

For example:

* Internet clients reach the public application entry point.
* The web tier communicates with approved application services.
* Application workloads access databases using specific ports.
* The database tier does not accept direct Internet connections.

# 🗁 Types of Network Segmentation

**Physical Segmentation**

Physical segmentation separates networks using independent physical infrastructure.

Examples:

* Separate switches.
* Dedicated routers.
* Independent network interfaces.
* Physically isolated network environments.

It provides strong infrastructure separation but is less flexible and more expensive than logical segmentation.

**Logical Segmentation**

Logical segmentation creates isolated network environments over shared physical infrastructure.

Examples:

* VLANs.
* Virtual networks.
* Subnets.
* Virtual routing and forwarding.
* Security groups.
* Firewall policies.

Cloud networking primarily relies on logical segmentation.

**Microsegmentation**

Microsegmentation applies fine-grained security policies between individual workloads, services, or application components.

For example, two servers in the same subnet may have different communication permissions.

Microsegmentation reduces reliance on broad subnet-level trust.

# 🗁 VLAN-Based Segmentation

A Virtual Local Area Network (VLAN) divides a Layer 2 network into separate broadcast domains.

Each VLAN represents a logical network segment.

Example:

| VLAN ID | Segment | Network |
|---|---|---|
| 10 | Management | 10.10.10.0/24 |
| 20 | Servers | 10.10.20.0/24 |
| 30 | Users | 10.10.30.0/24 |
| 40 | Guest | 10.10.40.0/24 |

A switch can assign ports to VLANs, while a router or Layer 3 switch provides controlled communication between VLANs.

```mermaid
flowchart TB
    SWITCH["Managed Switch"]

    subgraph VLAN10["VLAN 10 - Management"]
        ADMIN["Admin Workstation"]
    end

    subgraph VLAN20["VLAN 20 - Servers"]
        SERVER["Application Server"]
    end

    subgraph VLAN30["VLAN 30 - Users"]
        USER["User Devices"]
    end

    subgraph VLAN40["VLAN 40 - Guest"]
        GUEST["Guest Devices"]
    end

    ROUTER["Layer 3 Gateway"]

    ADMIN --> SWITCH
    SERVER --> SWITCH
    USER --> SWITCH
    GUEST --> SWITCH

    SWITCH --> ROUTER
```

VLAN separation alone does not provide complete security. Inter-VLAN routing and firewall policies must control communication between VLANs.

# 🗁 Subnet-Based Segmentation

Subnet segmentation divides an IP network into smaller IP address ranges.

Each subnet can represent a separate application tier, environment, or security zone.

Example:

| Subnet | CIDR | Purpose |
|---|---|---|
| Public | 10.10.1.0/24 | Load balancers and public-facing resources |
| Web | 10.10.2.0/24 | Web servers |
| Application | 10.10.3.0/24 | APIs and application services |
| Database | 10.10.4.0/24 | Database systems |
| Management | 10.10.5.0/24 | Administrative services |

Subnets establish address and routing boundaries, but firewall and security policies are needed to enforce access restrictions.

# 🗁 Environment-Based Segmentation

Different application environments should be separated according to their operational and security requirements.

Common environments include:

* Development.
* Testing.
* Staging.
* Production.
* Disaster recovery.

Example:

```mermaid
flowchart TB
    ORGANIZATION["Cloud Organization"]

    ORGANIZATION --> DEV["Development Environment"]
    ORGANIZATION --> TEST["Testing Environment"]
    ORGANIZATION --> STAGING["Staging Environment"]
    ORGANIZATION --> PROD["Production Environment"]

    DEV --> DEVNET["Development Network"]
    TEST --> TESTNET["Testing Network"]
    STAGING --> STAGENET["Staging Network"]
    PROD --> PRODNET["Production Network"]
```

Separate cloud accounts, subscriptions, or projects provide stronger administrative and resource isolation than relying only on subnet separation.

Where environments must communicate, use explicitly controlled network connections and identity policies.

# 🗁 Application-Tier Segmentation

Application-tier segmentation separates workloads based on their role in an application architecture.

A typical three-tier architecture contains:

**Presentation Tier**

Handles user-facing requests.

Examples:

* Web servers.
* Reverse proxies.
* Frontend services.

**Application Tier**

Executes application logic.

Examples:

* API servers.
* Business logic services.
* Background workers.

**Data Tier**

Stores application data.

Examples:

* Relational databases.
* NoSQL databases.
* Cache services.
* Storage systems.

Example security policy:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---|---|
| Internet | Load balancer | TCP | 443 | Allow |
| Load balancer | Web tier | TCP | 8080 | Allow |
| Web tier | API tier | TCP | 8080 | Allow |
| API tier | Database | TCP | 5432 | Allow |
| Web tier | Database | TCP | 5432 | Deny |
| Internet | Database | TCP | 5432 | Deny |

This approach limits direct access to sensitive data systems.

# 🗁 Security Zone Segmentation

A security zone is a network segment with a defined security classification and access policy.

Common zones include:

| Security zone | Purpose |
|---|---|
| Untrusted zone | External networks and Internet traffic |
| DMZ | Public-facing services |
| Internal zone | General internal workloads |
| Restricted zone | Sensitive applications and data |
| Management zone | Administrative infrastructure |
| Monitoring zone | Logging and security monitoring |
| Guest zone | Untrusted visitor devices |

A demilitarized zone (DMZ) provides a controlled boundary between external networks and internal systems.

```mermaid
flowchart LR
    INTERNET["Internet"]
    EDGE["Edge Firewall"]

    subgraph DMZ["DMZ"]
        PROXY["Reverse Proxy"]
        WAF["WAF"]
    end

    INTERNALFW["Internal Firewall"]

    subgraph INTERNAL["Internal Network"]
        APP["Application Services"]
        DB["Database"]
    end

    INTERNET --> EDGE
    EDGE --> WAF
    WAF --> PROXY
    PROXY --> INTERNALFW
    INTERNALFW --> APP
    APP --> DB
```

A DMZ should expose only the services required for external communication.

# 🗁 Microsegmentation

Microsegmentation applies security policies at a more granular level than traditional subnet segmentation.

Instead of trusting every workload within a subnet, it controls communication between individual workloads or application identities.

Example:

* API service can access the database.
* Web service can access the API.
* Background workers can access a message broker.
* Monitoring agents can send telemetry to a monitoring platform.
* Unrelated services cannot communicate.

```mermaid
flowchart TB
    subgraph SERVICES["Application Environment"]
        WEB["Web Service"]
        API["API Service"]
        WORKER["Worker Service"]
        DB["Database"]
        QUEUE["Message Queue"]
    end

    WEB -->|"HTTPS"| API
    API -->|"Database Protocol"| DB
    WORKER -->|"Messaging Protocol"| QUEUE
    API -->|"Publish Messages"| QUEUE
```

Microsegmentation can be implemented using:

* Workload-level firewalls.
* Cloud security groups.
* Kubernetes network policies.
* Service mesh authorization.
* Host-based access controls.
* Identity-aware network policies.

# 🗁 Zero Trust and Microsegmentation

Zero Trust and microsegmentation complement each other.

Zero Trust establishes the principle that access should be explicitly verified.

Microsegmentation provides fine-grained enforcement boundaries.

A service request may be evaluated using:

* Workload identity.
* User identity.
* Device posture.
* Network location.
* Application context.
* Requested resource.
* Security policy.

A workload should not automatically trust another workload simply because both belong to the same private network.

# 🗁 AWS Network Segmentation

AWS supports network segmentation through multiple layers.

**VPCs**

A VPC provides an isolated virtual network.

Separate VPCs can be used for production, development, security, and shared services.

**Subnets**

Subnets divide a VPC into smaller IP address ranges and are associated with individual Availability Zones.

**Security Groups**

Security groups control traffic to and from supported network interfaces using stateful rules.

**Network ACLs**

Network ACLs provide stateless subnet-level traffic filtering.

**AWS Network Firewall**

Provides managed network traffic inspection and filtering capabilities.

**VPC Peering and Transit Gateway**

Provide controlled connectivity between separate VPCs.

Example architecture:

```mermaid
flowchart TB
    INTERNET["Internet"]

    subgraph VPC["AWS Production VPC"]
        PUBLIC["Public Subnets"]
        APP["Application Subnets"]
        DB["Database Subnets"]

        PUBLIC --> APP
        APP --> DB
    end

    INTERNET --> PUBLIC
```

Example security group rule using AWS CLI:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 5432 \
  --source-group sg-0987654321abcdef0
```

This allows traffic from the specified source security group to the database security group on TCP port 5432.

# 🗁 Azure Network Segmentation

Azure supports network segmentation through:

* Virtual Networks.
* Subnets.
* Network Security Groups.
* Application Security Groups.
* Azure Firewall.
* User Defined Routes.
* Virtual Network Peering.
* Private Endpoints.

Application Security Groups help group virtual machine network interfaces by application role, allowing NSG rules to reference those groups.

Example architecture:

```mermaid
flowchart TB
    INTERNET["Internet"]

    subgraph VNET["Azure Virtual Network"]
        WEB["Web Subnet"]
        APP["Application Subnet"]
        DB["Database Subnet"]
    end

    INTERNET --> WEB
    WEB --> APP
    APP --> DB
```

Create an NSG:

```bash
az network nsg create \
  --resource-group my-resource-group \
  --name application-nsg \
  --location eastus
```

Create a rule allowing application traffic:

```bash
az network nsg rule create \
  --resource-group my-resource-group \
  --nsg-name application-nsg \
  --name allow-api \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes 10.10.2.0/24 \
  --source-port-ranges '*' \
  --destination-address-prefixes 10.10.3.0/24 \
  --destination-port-ranges 8080
```

The effective policy also depends on other NSG rules, route configuration, and applicable platform controls.

# 🗁 Google Cloud Network Segmentation

Google Cloud supports network segmentation using:

* VPC networks.
* Subnets.
* VPC firewall rules.
* Hierarchical firewall policies.
* Network tags.
* Secure Tags.
* Cloud NGFW.
* Shared VPC.
* VPC Network Peering.
* Network Connectivity Center.

Google Cloud VPC networks are global resources, while their subnets are regional.

Firewall rules can target workloads using network tags or supported identity-based targeting mechanisms.

Example:

```bash
gcloud compute firewall-rules create allow-api-from-web \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.2.0/24 \
  --target-tags=api-server
```

This rule permits TCP port 8080 from the specified source range to matching target instances.

# 🗁 Kubernetes Network Segmentation

Kubernetes network segmentation controls communication between pods and namespaces.

Namespaces provide logical resource organization, but namespaces alone do not isolate network traffic.

Network policies define which pod communication is permitted when the cluster networking implementation supports enforcement.

Example policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-database
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
```

Apply the policy:

```bash
kubectl apply -f database-network-policy.yaml
```

Inspect policies:

```bash
kubectl get networkpolicies -n production
```

Important considerations:

* NetworkPolicy enforcement depends on the CNI implementation.
* A policy does not provide workload authentication by itself.
* Ingress and egress policies should be designed deliberately.
* DNS access must be preserved when required.
* Namespace selectors and pod selectors have different scopes.
* Default-deny policies should be tested carefully.

# 🗁 Service Mesh Segmentation

A service mesh can enforce communication policies between application services.

Common capabilities include:

* Service identity.
* Mutual TLS.
* Service-to-service authorization.
* Traffic policy.
* Request-level observability.
* Policy enforcement.

For example, a service mesh can permit an API workload to call a payment service only when the request originates from an authenticated workload identity.

Network segmentation controls the communication path, while service mesh policies can enforce identity-aware application communication.

# 🗁 Hub-and-Spoke Segmentation

Hub-and-spoke architecture centralizes shared network services in a hub network while connecting multiple isolated spoke networks.

The hub may contain:

* Network firewalls.
* VPN gateways.
* DNS resolvers.
* Shared monitoring.
* Centralized inspection services.
* Connectivity to on-premises networks.

Spokes may contain independent applications or environments.

```mermaid
flowchart TB
    HUB["Hub Network"]

    FW["Central Firewall"]
    VPN["VPN Gateway"]
    DNS["Shared DNS"]

    HUB --> FW
    HUB --> VPN
    HUB --> DNS

    HUB --- DEV["Development Spoke"]
    HUB --- TEST["Testing Spoke"]
    HUB --- PROD["Production Spoke"]
    HUB --- DATA["Data Services Spoke"]
```

This architecture simplifies centralized policy enforcement, but routing and firewall rules must prevent unintended spoke-to-spoke access.

# 🗁 Segmentation and Routing

Segmentation depends on routing as well as filtering.

A subnet boundary does not automatically prevent communication if routes and security policies permit it.

Important routing controls include:

* Route tables.
* Default routes.
* Network address translation.
* Transit gateways.
* Virtual network peering.
* Firewall insertion.
* Private connectivity.
* Route propagation.

Traffic should follow an explicitly designed path through the intended inspection and enforcement points.

Asymmetric routing can cause stateful firewalls to drop otherwise legitimate connections when forward and return traffic follow different paths.

# 🗁 Segmentation and IP Address Planning

A structured IP address plan makes segmentation easier to operate.

Example:

| Environment | Network range | Purpose |
|---|---|---|
| Development | 10.10.0.0/16 | Development workloads |
| Testing | 10.20.0.0/16 | Testing workloads |
| Staging | 10.30.0.0/16 | Pre-production workloads |
| Production | 10.40.0.0/16 | Production workloads |
| Management | 10.50.0.0/16 | Administrative infrastructure |

Within each environment, smaller subnet ranges can represent application tiers.

Before allocating address ranges, consider:

* Existing on-premises networks.
* Other cloud environments.
* VPN and private connectivity requirements.
* Future expansion.
* Regional deployments.
* Overlapping CIDR restrictions.
* Routing and summarization requirements.

# 🗁 Common Segmentation Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Treating subnet separation as complete security | Uncontrolled traffic may still pass | Add explicit firewall policies |
| Allowing unrestricted internal traffic | Increased lateral movement risk | Restrict communication by workload role |
| Sharing production and development networks | Increased exposure of production resources | Separate environments |
| Using broad CIDR rules | Excessive access | Use specific sources and destinations |
| Forgetting egress controls | Unrestricted outbound communication | Define outbound policies |
| Ignoring DNS dependencies | Service discovery failures | Design private DNS carefully |
| Over-segmenting without documentation | Operational complexity | Use clear security zones and ownership |
| Relying only on IP addresses | Weak identity assurance | Add identity-based controls |
| Ignoring routing paths | Unexpected connectivity | Validate effective routes |
| Applying default-deny without testing | Legitimate services may fail | Test required dependencies first |

# 🗁 Monitoring and Troubleshooting

Segmentation issues may cause connectivity failures or unexpected access.

A structured investigation should identify the source, destination, expected policy, and actual traffic path.

**Inspect network interfaces and addresses**

Linux:

```bash
ip address
```

```bash
ip route
```

**Inspect connectivity**

```bash
nc -vz 10.10.4.20 5432
```

**Inspect DNS**

```bash
dig database.internal.example.com
```

**Inspect listening services**

```bash
ss -lntup
```

**Inspect Kubernetes policies**

```bash
kubectl get networkpolicies --all-namespaces
```

**Inspect Kubernetes pod labels**

```bash
kubectl get pods -n production --show-labels
```

Investigate the following layers:

1. Source and destination IP addressing.
2. DNS resolution.
3. Route tables and next hops.
4. Security groups and firewall rules.
5. Network ACLs.
6. Host firewall configuration.
7. Application listening ports.
8. Identity and authorization policies.
9. Network flow and firewall logs.

A successful network connection does not necessarily mean that application-level authorization is correctly enforced.

# 🗁 Network Segmentation Best Practices

* Separate public-facing and internal workloads.
* Use different networks or accounts for critical environments.
* Segment applications according to trust boundaries.
* Keep databases in restricted network segments.
* Use least-privilege firewall policies.
* Apply ingress and egress controls.
* Use microsegmentation for sensitive workloads.
* Integrate workload identity with network policies.
* Use private connectivity for internal service access.
* Centralize network inspection where appropriate.
* Monitor traffic between security zones.
* Maintain an IP address management plan.
* Document network dependencies.
* Automate network policy deployment.
* Test segmentation after application changes.
* Review rules periodically and remove unused permissions.

# 🗁 Practical Lab: Implement Three-Tier Network Segmentation

**Objective**

Create isolated network segments for a web application, application service, and database.

**Architecture**

```mermaid
flowchart TB
    INTERNET["Internet"]
    LB["Public Load Balancer"]

    subgraph NETWORK["Cloud Network"]
        subgraph WEB["Web Segment"]
            WEB1["Web Server"]
        end

        subgraph APP["Application Segment"]
            API["API Server"]
        end

        subgraph DATA["Database Segment"]
            DB["Database Server"]
        end
    end

    INTERNET --> LB
    LB --> WEB1
    WEB1 --> API
    API --> DB
```

**Step 1: Plan network ranges**

Use the following example:

| Segment | CIDR |
|---|---|
| Web | 10.10.1.0/24 |
| Application | 10.10.2.0/24 |
| Database | 10.10.3.0/24 |

Ensure the ranges do not overlap with existing connected networks.

**Step 2: Create the segments**

Create the three subnets or equivalent network segments using your cloud provider.

**Step 3: Configure security policies**

Implement these rules:

| Source | Destination | Port | Action |
|---|---|---|---|
| Internet | Public Load Balancer | 443 | Allow |
| Load Balancer | Web Server | 8080 | Allow |
| Web Segment | Application Segment | 8080 | Allow |
| Application Segment | Database Segment | 5432 | Allow |
| Web Segment | Database Segment | 5432 | Deny |
| Internet | Database Segment | Any | Deny |

**Step 4: Configure routing**

Ensure that each segment has only the routes required for its role.

Inspect routing and firewall paths to verify that traffic passes through the intended controls.

**Step 5: Deploy workloads**

Deploy:

* A web server in the web segment.
* An API service in the application segment.
* A database in the database segment.

**Step 6: Test permitted communication**

From the web server:

```bash
nc -vz API_PRIVATE_IP 8080
```

From the API server:

```bash
nc -vz DATABASE_PRIVATE_IP 5432
```

**Step 7: Test denied communication**

From the web server:

```bash
nc -vz DATABASE_PRIVATE_IP 5432
```

The connection should fail because the web tier is not authorized to access the database directly.

**Step 8: Review logs**

Inspect firewall and network flow logs to verify that permitted traffic is allowed and unauthorized traffic is denied.

**Step 9: Document the design**

Record:

* Network ranges.
* Subnet names.
* Security zones.
* Firewall rules.
* Routing paths.
* Workload dependencies.
* Monitoring configuration.

# 🗁 Knowledge Check

1. What is network segmentation?
2. Why does segmentation reduce lateral movement?
3. What is the difference between physical and logical segmentation?
4. How does VLAN segmentation work?
5. Why is subnet separation not sufficient by itself?
6. What is microsegmentation?
7. How does a DMZ protect internal workloads?
8. What is the relationship between Zero Trust and microsegmentation?
9. How can Kubernetes NetworkPolicies restrict pod communication?
10. What is the purpose of hub-and-spoke segmentation?
11. Why are egress policies important?
12. How can routing configuration affect segmentation?
13. Why should production and development environments be isolated?

# 🗁 Summary

Network segmentation divides cloud networks into controlled security boundaries.

Its major techniques include:

* VLAN and subnet segmentation.
* Environment and application-tier isolation.
* Security zone architecture.
* Microsegmentation.
* Kubernetes network policies.
* Service mesh authorization.
* Hub-and-spoke architecture.
* Identity-aware access controls.

Effective segmentation requires coordinated routing, firewall policies, identity controls, monitoring, and documentation.

The objective is not simply to create separate networks. It is to ensure that every communication path is explicitly justified and appropriately controlled.

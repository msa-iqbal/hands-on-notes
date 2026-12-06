# Cloud Network Segmentation

Cloud network segmentation is the practice of dividing a cloud network into smaller, isolated security zones. Each zone contains workloads, services, or resources that share similar security requirements.

Segmentation limits unnecessary communication between systems and reduces the potential impact of a compromised workload.

For example, a three-tier application may separate its web, application, and database components into different network segments:

* **Web segment:** Hosts public-facing web servers.
* **Application segment:** Hosts backend services and business logic.
* **Database segment:** Hosts databases that should not be directly accessible from the internet.

The objective is to ensure that each workload communicates only with the systems it needs.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What network segmentation is and why it matters.
* The difference between network isolation and segmentation.
* How subnets, routing tables, and firewall rules support segmentation.
* How to design public, private, and restricted network zones.
* How microsegmentation and Zero Trust relate to cloud networking.
* How to implement segmentation using AWS, Azure, and Google Cloud.
* How to validate and troubleshoot network segmentation.

# 🗁 Network Segmentation Fundamentals

Network segmentation divides a larger network into smaller logical or physical sections.

Each segment can have its own:

* IP address range.
* Routing configuration.
* Firewall policies.
* Access control rules.
* Network monitoring policies.
* Security requirements.

A well-designed segmentation model restricts communication between segments by default and permits only explicitly authorized traffic.

# 🗁 Why Network Segmentation Matters

**Reduce attack surface**

A workload should not automatically have access to every other workload in the network.

**Limit lateral movement**

If an attacker compromises one server, segmentation can prevent unrestricted movement to other systems.

**Protect sensitive resources**

Databases, internal APIs, administrative systems, and management interfaces can be isolated from public-facing services.

**Enforce least privilege**

Network access can be restricted according to application requirements instead of granting broad connectivity.

**Improve compliance**

Segmentation helps organizations separate systems according to data sensitivity, regulatory requirements, and operational responsibilities.

**Simplify monitoring**

Traffic between security zones can be inspected, logged, and analyzed through centralized network controls.

# 🗁 Network Isolation vs Network Segmentation

These concepts are related but not identical.

| Concept | Description |
|---|---|
| Network isolation | Separates resources so that communication is prevented or heavily restricted. |
| Network segmentation | Divides a network into controlled zones with explicitly defined communication paths. |
| Microsegmentation | Applies fine-grained controls to individual workloads, services, or application components. |
| Network perimeter security | Controls traffic entering or leaving a network boundary. |
| Zero Trust networking | Requires access decisions to consider identity, context, and policy rather than trusting network location alone. |

Isolation may be used for highly sensitive or untrusted workloads. Segmentation allows controlled communication between zones.

# 🗁 Common Segmentation Models

# 🗁 Public and Private Network Segmentation

A common cloud architecture separates internet-facing resources from internal workloads.

**Public subnet**

Typically contains resources that require direct internet connectivity, such as:

* Public load balancers.
* Bastion hosts, when required.
* Internet-facing proxy services.

A public subnet generally has a route to an internet gateway. This does not automatically make every resource inside it publicly reachable; public IP assignment and firewall rules also matter.

**Private subnet**

Typically contains:

* Application servers.
* Internal APIs.
* Background workers.
* Internal services.

Private workloads do not normally receive direct inbound connections from the public internet.

**Restricted subnet**

Contains highly sensitive resources such as:

* Production databases.
* Financial systems.
* Key management infrastructure.
* Critical internal services.

Access is restricted to explicitly approved application or administrative paths.

# 🗁 Three-Tier Application Segmentation

A three-tier architecture separates application responsibilities into different network zones.

```mermaid
flowchart TB
    Internet((Internet))
    WAF[Web Application Firewall]
    LB[Public Load Balancer]

    subgraph Public["Public Network Zone"]
        Web[Web Tier]
    end

    subgraph Application["Private Application Zone"]
        API[Application Services]
        Worker[Background Workers]
    end

    subgraph Database["Restricted Data Zone"]
        DB[(Database)]
        Cache[(Internal Cache)]
    end

    Internet --> WAF
    WAF --> LB
    LB --> Web
    Web --> API
    API --> DB
    API --> Cache
    Worker --> DB

    classDef public fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef private fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef restricted fill:#fef3c7,stroke:#d97706,color:#78350f

    class Web,LB public
    class API,Worker private
    class DB,Cache restricted
```

Example communication policy:

| Source | Destination | Port | Policy |
|---|---|---:|---|
| Internet | Load balancer | 443 | Allow |
| Load balancer | Web tier | 8080 | Allow |
| Web tier | Application tier | 8080 | Allow |
| Application tier | Database | 5432 | Allow |
| Web tier | Database | 5432 | Deny |
| Internet | Database | 5432 | Deny |
| Application tier | SSH management | 22 | Deny by default |

The example uses PostgreSQL's default TCP port. Actual ports and application paths should match the deployed architecture.

# 🗁 Environment-Based Segmentation

Organizations often separate workloads according to deployment environment.

Common environments include:

* Development.
* Testing.
* Staging.
* Production.

For example:

```mermaid
flowchart TB
    Root[Cloud Organization]

    Root --> Dev[Development Network]
    Root --> Test[Testing Network]
    Root --> Stage[Staging Network]
    Root --> Prod[Production Network]

    Dev --> DevApp[Development Applications]
    Test --> TestApp[Testing Applications]
    Stage --> StageApp[Staging Applications]
    Prod --> ProdApp[Production Applications]
    Prod --> ProdDB[(Production Database)]
```

Production systems should not automatically trust development or testing networks.

Environment separation can be implemented using separate virtual networks, cloud accounts, subscriptions, projects, or a combination of these controls.

# 🗁 Department-Based Segmentation

Some organizations separate network resources according to business functions.

Examples include:

* Human resources.
* Finance.
* Engineering.
* Operations.
* Administration.

Department-based segmentation can reduce unnecessary access between business units.

However, network location alone should not determine authorization. User identity, workload identity, application permissions, and data-level controls remain important.

# 🗁 Subnet-Based Segmentation

Subnets are one of the most common mechanisms for implementing cloud network segmentation.

A subnet is a logical subdivision of an IP network.

Example network:

```text
VPC: 10.0.0.0/16

Public Subnet:       10.0.1.0/24
Application Subnet:  10.0.2.0/24
Database Subnet:     10.0.3.0/24
Management Subnet:  10.0.4.0/24
```

Each subnet can have different routing and firewall policies.

Example:

| Subnet | CIDR | Purpose |
|---|---|---|
| Public | 10.0.1.0/24 | Public load balancers |
| Application | 10.0.2.0/24 | Backend services |
| Database | 10.0.3.0/24 | Database workloads |
| Management | 10.0.4.0/24 | Administrative services |

Subnets alone do not guarantee isolation. Routing, security groups, network ACLs, and other enforcement mechanisms must be configured correctly.

# 🗁 Firewall-Based Segmentation

Firewalls enforce communication policies between network segments.

Common cloud controls include:

* Security groups.
* Network ACLs.
* Cloud-native firewalls.
* Virtual network appliances.
* Next-generation firewalls.
* Kubernetes network policies.

Example policy:

```text
Source:       10.0.2.0/24
Destination:  10.0.3.0/24
Protocol:     TCP
Port:         5432
Action:       Allow
Description:  Application-to-PostgreSQL access
```

A separate rule should prevent unauthorized access from other segments.

# 🗁 Routing-Based Segmentation

Routing determines where network traffic can travel.

Cloud routing tables can direct traffic between subnets, virtual networks, gateways, and network appliances.

Segmentation can be strengthened by:

* Removing unnecessary routes.
* Avoiding unrestricted peering.
* Restricting access to internet gateways.
* Controlling routes through centralized firewalls.
* Preventing unintended transitive connectivity.
* Separating administrative and application traffic.

A private subnet is not necessarily isolated if its routing table permits communication with other networks.

# 🗁 Microsegmentation

Microsegmentation applies security policies at a more granular level than traditional subnet-based segmentation.

Instead of trusting an entire subnet, policies can control communication between individual workloads or application services.

For example:

```mermaid
flowchart TB
    subgraph Application["Application Environment"]
        Frontend[Frontend Service]
        API[API Service]
        Payment[Payment Service]
        Inventory[Inventory Service]
    end

    subgraph Data["Data Environment"]
        Orders[(Orders Database)]
        Payments[(Payment Database)]
    end

    Frontend --> API
    API --> Payment
    API --> Inventory
    API --> Orders
    Payment --> Payments

    Frontend -. "Direct access denied" .-> Payments
    Inventory -. "Direct access denied" .-> Payments
```

Microsegmentation can use:

* Workload identities.
* Service identities.
* Kubernetes network policies.
* Host-based firewalls.
* Cloud security policies.
* Service mesh authorization policies.

Its primary advantage is that security decisions can be based on workload identity and application relationships rather than IP addresses alone.

# 🗁 Zero Trust and Network Segmentation

Zero Trust is a security model in which access is not automatically trusted because a user or workload is inside a particular network.

It emphasizes:

* Explicit verification.
* Least-privilege access.
* Continuous evaluation.
* Strong identity controls.
* Device and workload context.
* Monitoring and logging.

Network segmentation supports Zero Trust by limiting communication paths and reducing unnecessary connectivity.

```mermaid
flowchart TD
    Request[Access Request]
    Identity[Identity Verification]
    Context[Context Evaluation]
    Policy[Policy Decision]
    Allow[Allow Limited Access]
    Deny[Deny Access]
    Monitor[Continuous Monitoring]

    Request --> Identity
    Identity --> Context
    Context --> Policy
    Policy -->|Authorized| Allow
    Policy -->|Unauthorized| Deny
    Allow --> Monitor
    Monitor --> Context
```

A segmented network is not automatically a Zero Trust architecture. Identity, authorization, device posture, and continuous monitoring are also necessary.

# 🗁 East-West and North-South Traffic

Understanding traffic direction is important when designing segmentation policies.

**North-South traffic**

Traffic entering or leaving a network boundary.

Examples:

* Internet users accessing a web application.
* Applications calling an external API.
* Internal workloads downloading software updates.

**East-West traffic**

Traffic moving between workloads or services inside an environment.

Examples:

* Web servers communicating with APIs.
* APIs accessing databases.
* Microservices communicating with one another.

Traditional perimeter security focuses heavily on North-South traffic. Modern cloud environments also require strong East-West controls because compromised workloads may otherwise communicate with internal systems.

# 🗁 Segmentation in AWS

Amazon Web Services provides several mechanisms for network segmentation.

**Amazon VPC**

A Virtual Private Cloud provides an isolated virtual network for AWS resources.

**Subnets**

Subnets divide a VPC into smaller IP ranges and are associated with Availability Zones.

**Security Groups**

Security groups act as stateful virtual firewalls for supported network interfaces and resources.

**Network ACLs**

Network ACLs provide stateless subnet-level traffic filtering.

**Route Tables**

Route tables control traffic paths between network destinations.

**AWS Network Firewall**

Provides managed network firewall capabilities for inspecting and filtering network traffic.

**AWS Transit Gateway**

Connects multiple VPCs and on-premises networks through a central network hub.

Example architecture:

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]

    subgraph VPC["AWS VPC: 10.0.0.0/16"]
        subgraph Public["Public Subnet"]
            ALB[Application Load Balancer]
        end

        subgraph Private["Private Application Subnet"]
            App[Application EC2]
        end

        subgraph Restricted["Private Database Subnet"]
            RDS[(Amazon RDS)]
        end
    end

    Internet --> IGW
    IGW --> ALB
    ALB --> App
    App --> RDS
```

Example security group policy:

| Security Group | Inbound Source | Protocol | Port |
|---|---|---|---:|
| ALB-SG | Approved internet clients | TCP | 443 |
| App-SG | ALB-SG | TCP | 8080 |
| DB-SG | App-SG | TCP | 5432 |

The database security group should not allow unrestricted internet access.

# 🗁 AWS CLI Examples

Create a VPC:

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16
```

Create a public subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-xxxxxxxx \
  --cidr-block 10.0.1.0/24 \
  --availability-zone <availability-zone>
```

Create a private application subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-xxxxxxxx \
  --cidr-block 10.0.2.0/24 \
  --availability-zone <availability-zone>
```

Create a database subnet:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-xxxxxxxx \
  --cidr-block 10.0.3.0/24 \
  --availability-zone <availability-zone>
```

Inspect VPC subnets:

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

Inspect security groups:

```bash
aws ec2 describe-security-groups \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

These commands demonstrate resource creation and inspection. A complete implementation also requires appropriate route tables, gateways, security group rules, network ACLs, and resource associations.

# 🗁 Segmentation in Microsoft Azure

Azure provides several networking capabilities for segmentation.

**Azure Virtual Network**

Provides an isolated virtual network for Azure resources.

**Subnets**

Divide a virtual network into smaller network segments.

**Network Security Groups**

Apply inbound and outbound traffic filtering rules to supported network interfaces and subnets.

**Azure Firewall**

Provides centralized network traffic filtering and inspection.

**User Defined Routes**

Control traffic paths using custom route tables.

**Virtual Network Peering**

Connects virtual networks while maintaining separate network boundaries.

**Azure Virtual WAN**

Provides centralized network connectivity and routing capabilities.

Example architecture:

```mermaid
flowchart TB
    Internet((Internet))
    Firewall[Azure Firewall]

    subgraph VNet["Azure Virtual Network"]
        Public[Public Subnet]
        App[Application Subnet]
        Data[Database Subnet]

        Public --> App
        App --> Data
    end

    Internet --> Firewall
    Firewall --> Public
```

Example subnet structure:

| Subnet | Address Range | Purpose |
|---|---|---|
| snet-public | 10.1.1.0/24 | Public-facing resources |
| snet-app | 10.1.2.0/24 | Application workloads |
| snet-data | 10.1.3.0/24 | Database workloads |
| AzureFirewallSubnet | 10.1.4.0/26 | Azure Firewall deployment |

Azure Firewall requires a specifically named subnet with provider-defined sizing requirements. Verify current service requirements before deployment.

# 🗁 Azure CLI Examples

Create a resource group:

```bash
az group create \
  --name rg-network-security \
  --location <azure-region>
```

Create a virtual network:

```bash
az network vnet create \
  --resource-group rg-network-security \
  --name vnet-production \
  --address-prefixes 10.1.0.0/16
```

Create an application subnet:

```bash
az network vnet subnet create \
  --resource-group rg-network-security \
  --vnet-name vnet-production \
  --name snet-app \
  --address-prefixes 10.1.2.0/24
```

Create a database subnet:

```bash
az network vnet subnet create \
  --resource-group rg-network-security \
  --vnet-name vnet-production \
  --name snet-data \
  --address-prefixes 10.1.3.0/24
```

List virtual networks:

```bash
az network vnet list \
  --output table
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-network-security \
  --vnet-name vnet-production \
  --output table
```

# 🗁 Segmentation in Google Cloud

Google Cloud provides network segmentation through several services.

**VPC Networks**

Provide virtual networking for Google Cloud resources.

**Subnets**

Divide VPC networks into IP address ranges.

**VPC Firewall Rules**

Control traffic to and from VM instances according to configured rules and targets.

**Hierarchical Firewall Policies**

Apply firewall policies at organization or folder levels.

**Cloud NGFW**

Provides managed firewall capabilities and advanced network security features.

**Cloud Router**

Supports dynamic route exchange through BGP for supported hybrid networking configurations.

**Shared VPC**

Allows multiple projects to use a centrally managed VPC network.

Example architecture:

```mermaid
flowchart TB
    Internet((Internet))
    ExternalLB[External Load Balancer]

    subgraph VPC["Google Cloud VPC"]
        Web[Web Workloads]
        App[Application Workloads]
        DB[(Database Workloads)]

        Web --> App
        App --> DB
    end

    Internet --> ExternalLB
    ExternalLB --> Web
```

Example subnet structure:

| Subnet | CIDR | Purpose |
|---|---|---|
| subnet-public | 10.2.1.0/24 | Public-facing workloads |
| subnet-app | 10.2.2.0/24 | Application workloads |
| subnet-data | 10.2.3.0/24 | Database workloads |

Google Cloud VPC networks are global resources, while subnets are regional resources.

# 🗁 Google Cloud CLI Examples

Create a VPC:

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

Create an application subnet:

```bash
gcloud compute networks subnets create app-subnet \
  --network=production-vpc \
  --region=<region> \
  --range=10.2.2.0/24
```

Create a database subnet:

```bash
gcloud compute networks subnets create data-subnet \
  --network=production-vpc \
  --region=<region> \
  --range=10.2.3.0/24
```

List VPC networks:

```bash
gcloud compute networks list
```

List subnets:

```bash
gcloud compute networks subnets list
```

List firewall rules:

```bash
gcloud compute firewall-rules list
```

# 🗁 Kubernetes Network Segmentation

Kubernetes network segmentation controls communication between pods, namespaces, and services.

A Kubernetes cluster may contain:

* Frontend namespace.
* Backend namespace.
* Database namespace.
* Monitoring namespace.

Kubernetes NetworkPolicy resources can restrict pod-level ingress and egress traffic when the cluster's network plugin supports NetworkPolicy enforcement.

Example:

```mermaid
flowchart TB
    subgraph Cluster["Kubernetes Cluster"]
        subgraph Frontend["Frontend Namespace"]
            FE[Frontend Pods]
        end

        subgraph Backend["Backend Namespace"]
            API[API Pods]
        end

        subgraph Database["Database Namespace"]
            DB[(Database Pods)]
        end
    end

    FE --> API
    API --> DB
```

A frontend workload may communicate with the backend, while direct frontend-to-database access is denied.

Example NetworkPolicy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-to-database
  namespace: database
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: backend
          podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
```

This policy allows traffic to PostgreSQL pods on TCP port 5432 only from API pods in the backend namespace, subject to the network plugin's enforcement.

Important considerations:

* A NetworkPolicy has no effect unless the network plugin enforces it.
* Policies are additive; matching allow rules determine permitted traffic.
* A namespace's default behavior is not changed merely by creating a policy for another namespace.
* DNS access may need explicit permission when egress restrictions are enabled.
* Kubernetes NetworkPolicy does not replace application authentication or authorization.

# 🗁 Segmentation with Service Mesh

A service mesh can provide application-level communication controls between services.

Common capabilities include:

* Mutual TLS.
* Workload identity.
* Service authorization.
* Traffic policies.
* Service-to-service observability.

Examples of service mesh technologies include Istio and Linkerd.

A service mesh can complement subnet and firewall segmentation, but it does not replace network-level security controls.

# 🗁 Hybrid Cloud Segmentation

Hybrid cloud environments connect cloud networks with on-premises infrastructure.

Common connectivity methods include:

* Site-to-site VPN.
* Dedicated private connectivity.
* Transit gateways.
* Virtual WAN.
* Cloud routers.
* Network virtual appliances.

A hybrid network should define clear boundaries between:

* Cloud production networks.
* Cloud development networks.
* Corporate office networks.
* Data center networks.
* Administrative networks.
* Third-party partner networks.

Example:

```mermaid
flowchart TB
    subgraph OnPrem["On-Premises Data Center"]
        Corp[Corporate Network]
        DC[Internal Applications]
    end

    VPN[Site-to-Site VPN or Private Connectivity]

    subgraph Cloud["Cloud Environment"]
        Transit[Central Network Hub]
        Prod[Production VPC]
        Dev[Development VPC]
        Data[(Cloud Database)]
    end

    Corp --> VPN
    DC --> VPN
    VPN --> Transit
    Transit --> Prod
    Transit --> Dev
    Prod --> Data
```

Hybrid connectivity should not automatically grant unrestricted access between every connected network.

# 🗁 Network Segmentation Design Principles

**Default deny**

Deny traffic unless a documented business or technical requirement permits it.

**Least privilege**

Allow only the required source, destination, protocol, and port.

**Separate trust zones**

Place workloads with different security requirements into appropriate segments.

**Minimize connectivity**

Avoid unnecessary network peering, routes, and firewall exceptions.

**Protect management interfaces**

Use controlled administrative access paths rather than exposing SSH, RDP, or management consoles publicly.

**Use identity-aware policies**

Where supported, use workload and user identities alongside network-level controls.

**Centralize visibility**

Collect relevant flow logs, firewall logs, and security events.

**Document communication paths**

Maintain an inventory of permitted application dependencies.

**Review policies regularly**

Remove obsolete rules and investigate broad or unused access permissions.

# 🗁 Segmentation Policy Matrix

A segmentation matrix describes which zones may communicate.

Example:

| Source Zone | Destination Zone | Allowed | Purpose |
|---|---|---|---|
| Internet | Public | Yes | HTTPS application access |
| Internet | Application | No | No direct access |
| Internet | Database | No | No direct access |
| Public | Application | Yes | Backend requests |
| Public | Database | No | Prevent direct database access |
| Application | Database | Yes | Database queries |
| Database | Public | No | No unsolicited access |
| Management | Application | Restricted | Administrative operations |
| Development | Production | No by default | Environment isolation |

This matrix should be translated into enforceable firewall, routing, and identity policies.

# 🗁 Network Flow Logging

Network flow logs help administrators understand communication patterns.

They can provide information such as:

* Source IP address.
* Destination IP address.
* Source and destination ports.
* Protocol.
* Traffic direction.
* Accepted or rejected status, depending on the logging service.
* Traffic volume and timestamps.

Common services include:

* Amazon VPC Flow Logs.
* Azure Network Watcher flow logging capabilities.
* Google Cloud VPC Flow Logs.

Flow logs help identify:

* Unexpected connections.
* Unauthorized access attempts.
* Unused firewall rules.
* Unusual traffic patterns.
* Unexpected communication between segments.

Flow logs are not packet captures. They generally do not provide the full application payload.

# 🗁 Network Segmentation Testing

Segmentation must be tested rather than assumed.

Useful validation activities include:

**Connectivity testing**

Verify that permitted communication works and prohibited communication fails.

**Port testing**

Check whether only approved ports are reachable.

**Route inspection**

Verify that routing tables do not provide unintended paths.

**Firewall validation**

Confirm that security rules match the intended policy.

**Access testing**

Test from representative workloads in each security zone.

**Logging verification**

Confirm that accepted and rejected traffic is visible where logging is configured.

Example Linux connectivity test:

```bash
nc -vz <database-private-ip> 5432
```

Example TCP connection test:

```bash
timeout 5 bash -c '</dev/tcp/<host>/<port>' \
  && echo "Connection successful" \
  || echo "Connection failed"
```

Example route inspection:

```bash
ip route
```

Example DNS lookup:

```bash
nslookup <internal-service-name>
```

A failed connection does not automatically prove that segmentation is correctly configured. The failure could be caused by DNS, routing, service availability, or an application issue.

# 🗁 Common Segmentation Mistakes

**Allowing unrestricted internal traffic**

An internal network should not automatically be trusted.

**Using broad CIDR ranges**

Rules covering an entire VPC or corporate network may grant more access than necessary.

**Exposing databases publicly**

Databases should generally use private connectivity and narrowly scoped access policies.

**Ignoring East-West traffic**

Perimeter firewalls alone cannot prevent unrestricted communication between compromised internal workloads.

**Creating excessive network peering**

Uncontrolled peering can create unintended connectivity paths.

**Assuming subnet separation is sufficient**

Subnets require appropriate routing and traffic filtering controls.

**Ignoring outbound traffic**

Unrestricted egress can allow compromised workloads to communicate with unauthorized external destinations.

**Creating undocumented exceptions**

Temporary firewall exceptions can become permanent security weaknesses.

**Failing to test after changes**

A policy that looks correct in configuration may behave differently because of routing, rule priority, or provider-specific evaluation semantics.

# 🗁 Troubleshooting Network Segmentation

| Problem | Possible Cause | Investigation |
|---|---|---|
| Application cannot reach database | Firewall rule missing | Inspect security group or firewall policy |
| Public service is unreachable | Incorrect route or listener | Check route table and load balancer |
| Private workload has no outbound access | Missing NAT or egress path | Inspect routing and NAT configuration |
| Unexpected cross-subnet access | Broad security rules | Review firewall and routing policies |
| Kubernetes pods cannot communicate | NetworkPolicy restriction | Inspect policies and network plugin |
| Hybrid network cannot reach cloud resources | VPN or route configuration | Inspect tunnel status and route exchange |
| DNS resolution fails | Resolver or DNS egress restriction | Inspect DNS configuration and policies |

Useful AWS investigation commands:

```bash
aws ec2 describe-network-acls
```

```bash
aws ec2 describe-route-tables
```

```bash
aws ec2 describe-security-groups
```

Useful Azure investigation commands:

```bash
az network nsg list \
  --resource-group rg-network-security
```

```bash
az network route-table list \
  --resource-group rg-network-security
```

Useful Google Cloud investigation commands:

```bash
gcloud compute routes list
```

```bash
gcloud compute firewall-rules list
```

Useful Kubernetes commands:

```bash
kubectl get networkpolicies --all-namespaces
```

```bash
kubectl describe networkpolicy \
  allow-backend-to-database \
  -n database
```

# 🗁 Practical Lab: Design a Segmented Cloud Network

**Lab Objective**

Design a three-tier network architecture with separate public, application, and database zones.

**Network Requirements**

| Component | CIDR | Requirement |
|---|---|---|
| VPC | 10.10.0.0/16 | Main network |
| Public subnet | 10.10.1.0/24 | Public load balancer |
| Application subnet | 10.10.2.0/24 | Private application server |
| Database subnet | 10.10.3.0/24 | Private PostgreSQL database |
| Management subnet | 10.10.4.0/24 | Restricted administration |

**Required Security Policies**

* Public users can access the load balancer over HTTPS.
* The load balancer can communicate with the application server.
* The application server can access PostgreSQL.
* Public users cannot access the application server directly.
* Public users cannot access the database.
* Management access is restricted to authorized administrators.
* Application workloads cannot access unrelated management services.

**Architecture**

```mermaid
flowchart TB
    Internet((Internet))
    LB[HTTPS Load Balancer]

    subgraph VPC["VPC: 10.10.0.0/16"]
        subgraph Public["Public: 10.10.1.0/24"]
            Web[Load Balancer]
        end

        subgraph App["Application: 10.10.2.0/24"]
            API[Application Server]
        end

        subgraph Data["Database: 10.10.3.0/24"]
            DB[(PostgreSQL)]
        end

        subgraph Mgmt["Management: 10.10.4.0/24"]
            Admin[Administrative Access]
        end
    end

    Internet --> LB
    LB --> Web
    Web --> API
    API --> DB
    Admin -. "Restricted administration" .-> API
```

**Implementation Tasks**

1. Create the VPC and required subnets.
2. Configure route tables.
3. Configure internet connectivity for the public-facing component.
4. Keep application and database resources private.
5. Create security groups or equivalent firewall policies.
6. Allow only the required application-to-database connection.
7. Restrict management access.
8. Enable network flow logging.
9. Test permitted and prohibited connections.
10. Document the final segmentation matrix.

**Expected Result**

The public entry point should be accessible through the approved HTTPS path. Application and database resources should not be directly exposed to the internet. Only documented communication paths should work.

# 🗁 Practical Lab: Kubernetes Namespace Segmentation

**Objective**

Create isolated application and database namespaces and restrict database access to authorized backend pods.

Create namespaces:

```bash
kubectl create namespace frontend
kubectl create namespace backend
kubectl create namespace database
```

Label the namespaces:

```bash
kubectl label namespace frontend \
  environment=frontend

kubectl label namespace backend \
  environment=backend

kubectl label namespace database \
  environment=database
```

Create a database NetworkPolicy using the earlier `allow-backend-to-database` example.

Inspect the namespaces:

```bash
kubectl get namespaces --show-labels
```

Inspect policies:

```bash
kubectl get networkpolicies --all-namespaces
```

Test communication from authorized and unauthorized pods.

Verify that the cluster network plugin enforces NetworkPolicy before treating the test results as evidence of isolation.

# 🗁 Network Segmentation Security Checklist

* [ ] Public, private, and restricted zones are documented.
* [ ] Subnet address ranges are planned without unintended overlap.
* [ ] Routing tables contain only necessary routes.
* [ ] Firewall rules follow least-privilege principles.
* [ ] Database services are not publicly exposed.
* [ ] Administrative interfaces are restricted.
* [ ] East-West traffic is controlled.
* [ ] Outbound traffic is reviewed.
* [ ] Network peering and hybrid connectivity are controlled.
* [ ] Kubernetes NetworkPolicies are enforced where required.
* [ ] Network flow logging is enabled where appropriate.
* [ ] Security policies are reviewed periodically.
* [ ] Firewall exceptions have owners and expiration or review dates.
* [ ] Segmentation is validated after configuration changes.

# 🗁 Best Practices

* Design network zones before deploying workloads.
* Use separate network segments for workloads with different trust levels.
* Prefer private connectivity for internal application and database services.
* Use identity-aware controls in addition to IP-based filtering.
* Deny unnecessary traffic by default.
* Restrict both ingress and egress traffic.
* Use centralized inspection where it provides operational value.
* Avoid unnecessary network peering and transitive access.
* Apply Kubernetes NetworkPolicies for pod-level isolation where supported.
* Monitor traffic between security zones.
* Automate policy deployment and validation.
* Keep network architecture diagrams and communication matrices updated.
* Review segmentation whenever application dependencies change.

# 🗁 Knowledge Check

**What is the primary purpose of network segmentation?**

To divide a network into controlled zones and limit unnecessary communication.

**Does creating separate subnets automatically guarantee isolation?**

No. Routing, firewall rules, and other network controls must enforce the intended boundaries.

**What is the difference between North-South and East-West traffic?**

North-South traffic crosses a network boundary, while East-West traffic moves between internal workloads.

**Why should databases be placed in restricted network zones?**

To prevent direct public access and limit database connectivity to authorized application or administrative paths.

**What is microsegmentation?**

A fine-grained approach that controls communication between individual workloads, services, or application components.

**Does Zero Trust mean that internal network traffic should always be blocked?**

No. It means access should be explicitly authorized using identity, context, and policy rather than trusted solely because of network location.

**What is the purpose of Kubernetes NetworkPolicy?**

To define pod-level ingress and egress traffic rules when supported and enforced by the cluster network plugin.

**Why are network flow logs useful?**

They help identify communication patterns, investigate rejected traffic, and detect unexpected network activity.

# 🗁 Summary

Cloud network segmentation is a foundational security practice for controlling communication between cloud workloads.

Its major implementation mechanisms include:

* Virtual networks and subnets.
* Routing tables.
* Security groups and firewall policies.
* Network ACLs.
* Network firewalls.
* Kubernetes NetworkPolicies.
* Microsegmentation and identity-aware controls.
* Network flow logging and monitoring.

A strong segmentation architecture uses explicit communication paths, least-privilege access, controlled routing, and continuous validation.

The goal is not simply to divide a network into smaller pieces. It is to ensure that every connection has a defined purpose and an appropriate security policy.

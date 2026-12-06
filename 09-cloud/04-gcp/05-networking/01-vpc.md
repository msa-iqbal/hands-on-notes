# Google Cloud Virtual Private Cloud (VPC)

Google Cloud Virtual Private Cloud (VPC) provides networking infrastructure for connecting and managing cloud resources within Google Cloud.

A VPC network is a logically isolated networking environment that allows virtual machines, containers, serverless services, and other cloud resources to communicate securely.

Google Cloud VPC is a global networking resource. Its subnets are regional, allowing resources in different regions to communicate through the same VPC network when routing and firewall policies permit.

VPC networking is fundamental to building secure, scalable, and highly available cloud architectures.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud VPC networking.
* Explain global VPC architecture.
* Understand subnets, IP ranges, and routes.
* Differentiate auto mode and custom mode networks.
* Create and manage VPC networks.
* Configure firewall rules.
* Understand routing and network connectivity.
* Understand Shared VPC architecture.
* Configure VPC peering.
* Understand Private Google Access.
* Understand Cloud NAT.
* Configure VPC network security.
* Troubleshoot connectivity problems.
* Apply networking best practices.

# 🗁 What Is Google Cloud VPC?

A Virtual Private Cloud is a logically isolated network environment within Google Cloud.

It provides the foundation for communication between cloud resources.

A VPC network defines:

* Network-level configuration.
* Subnet connectivity.
* IP address allocation.
* Routing behavior.
* Firewall policies.
* Network segmentation.
* Connectivity with external networks.
* Connectivity between cloud resources.

Unlike traditional physical networks, Google Cloud VPC networking is implemented through Google's software-defined networking infrastructure.

# 🗁 VPC Architecture

Google Cloud VPC networks are global resources.

A single VPC network can contain subnets in multiple regions.

```mermaid
flowchart TD
    A["Google Cloud VPC Network"]
    A --> B["Region: Asia South 1"]
    A --> C["Region: Europe West 1"]
    A --> D["Region: US Central 1"]
    B --> E["Subnet A"]
    B --> F["Subnet B"]
    C --> G["Subnet C"]
    D --> H["Subnet D"]
    E --> I["Compute Engine VM"]
    G --> J["Application Server"]
    H --> K["Database Server"]
```

The global VPC architecture allows resources in different regions to communicate using internal IP addresses when routing and firewall policies permit.

# 🗁 VPC Components

Important VPC components include:

| Component | Purpose |
|---|---|
| VPC network | Global networking environment |
| Subnet | Regional IP address range |
| IP address | Identifies network interfaces |
| Route | Determines traffic destinations |
| Firewall rule | Controls allowed and denied traffic |
| Cloud Router | Exchanges routes using BGP |
| Cloud NAT | Provides outbound internet connectivity |
| VPC Peering | Connects separate VPC networks |
| Shared VPC | Shares a host network across projects |
| Private Google Access | Enables private access to supported Google APIs and services |

These components work together to provide network connectivity and isolation.

# 🗁 Auto Mode VPC

An auto mode VPC automatically creates one subnet in each Google Cloud region.

The subnet IP ranges are assigned from predefined address ranges.

Characteristics:

* Automatically creates regional subnets.
* Uses predefined subnet ranges.
* Simplifies initial network setup.
* Automatically includes subnets as supported regions are added.
* Provides less control over IP address planning.

Auto mode can be useful for simple environments and initial experimentation.

However, custom mode is generally preferred for production environments requiring deliberate IP address management.

# 🗁 Custom Mode VPC

A custom mode VPC allows administrators to create subnets manually.

You control:

* Subnet names.
* Subnet regions.
* Primary IP ranges.
* Secondary IP ranges.
* Subnet expansion.
* Network segmentation.

Example architecture:

```mermaid
flowchart TD
    A["Custom VPC"]
    A --> B["asia-south1"]
    A --> C["europe-west1"]
    B --> D["Frontend Subnet"]
    B --> E["Backend Subnet"]
    C --> F["Database Subnet"]
```

Custom mode is recommended for most production networking designs because it provides predictable IP address planning.

# 🗁 Auto Mode vs Custom Mode

| Feature | Auto Mode | Custom Mode |
|---|---|---|
| Subnet creation | Automatic | Manual |
| Regional subnet coverage | Automatic | Administrator-defined |
| IP address planning | Predefined | Custom |
| Network segmentation | Limited initial control | Flexible |
| Production suitability | Depends on requirements | Generally preferred |
| Administrative control | Lower | Higher |

A custom mode VPC cannot be converted back into auto mode.

# 🗁 Creating a VPC Network

Google Cloud VPC networks can be created using Google Cloud Console, Google Cloud CLI, APIs, and infrastructure-as-code tools.

Set your project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Create a custom mode VPC:

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

Inspect available networks:

```bash
gcloud compute networks list
```

Describe the network:

```bash
gcloud compute networks describe production-vpc
```

The `--subnet-mode=custom` option creates a custom mode network without automatically creating regional subnets.

# 🗁 Creating an Auto Mode VPC

Create an auto mode network:

```bash
gcloud compute networks create development-vpc \
  --subnet-mode=auto
```

List networks:

```bash
gcloud compute networks list
```

Inspect its subnet configuration:

```bash
gcloud compute networks describe development-vpc
```

Auto mode networks automatically receive regional subnets.

# 🗁 VPC Network Naming

Use meaningful and consistent network names.

Examples:

```text
production-vpc
staging-vpc
development-vpc
shared-services-vpc
management-vpc
```

A consistent naming convention makes network administration easier across multiple projects and environments.

# 🗁 IP Address Planning

IP address planning is an important part of VPC architecture.

Google Cloud VPC uses IPv4 and IPv6 addressing capabilities, subject to network and subnet configuration.

Private IPv4 address ranges commonly used in internal networks include:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Example address plan:

```text
production-vpc
│
├── Frontend
│   └── 10.10.1.0/24
│
├── Backend
│   └── 10.10.2.0/24
│
└── Database
    └── 10.10.3.0/24
```

Avoid overlapping IP address ranges when planning VPC peering, VPN connections, and hybrid networking.

# 🗁 Subnet Overview

A subnet is a regional resource within a VPC network.

Each subnet has a primary IPv4 range and can optionally have secondary IP ranges.

A subnet is not limited to a single availability zone.

Resources in different zones of the same region can use the same subnet when their service configuration supports it.

Example:

```mermaid
flowchart TD
    A["production-vpc"]
    A --> B["asia-south1 Subnet"]
    B --> C["Zone A"]
    B --> D["Zone B"]
    B --> E["Zone C"]
    C --> F["VM 1"]
    D --> G["VM 2"]
    E --> H["VM 3"]
```

# 🗁 Creating a Subnet

Create a regional subnet inside the custom VPC:

```bash
gcloud compute networks subnets create frontend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.1.0/24
```

Create a backend subnet:

```bash
gcloud compute networks subnets create backend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.2.0/24
```

Create a database subnet:

```bash
gcloud compute networks subnets create database-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.3.0/24
```

These subnets provide logical IP address segmentation.

# 🗁 Listing and Inspecting Subnets

List all subnets:

```bash
gcloud compute networks subnets list
```

List subnets in a specific region:

```bash
gcloud compute networks subnets list \
  --regions=asia-south1
```

Describe a subnet:

```bash
gcloud compute networks subnets describe frontend-subnet \
  --region=asia-south1
```

Inspect subnet IP ranges and network association before deploying resources.

# 🗁 Subnet Secondary IP Ranges

Secondary IP ranges provide additional address ranges associated with a subnet.

They are particularly useful for Google Kubernetes Engine alias IP networking.

A secondary range can be created with a subnet:

```bash
gcloud compute networks subnets create gke-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.20.0.0/20 \
  --secondary-range=pods-range=10.30.0.0/16,services-range=10.40.0.0/20
```

Here:

* `10.20.0.0/20` is the primary range.
* `10.30.0.0/16` is the Pod range.
* `10.40.0.0/20` is the Service range.

Secondary ranges are useful for separating workload IP allocation from the primary subnet range.

# 🗁 Subnet Expansion

Google Cloud supports expanding eligible subnet primary IP ranges.

Expansion can be useful when an application requires more addresses.

Example:

```bash
gcloud compute networks subnets expand-ip-range frontend-subnet \
  --region=asia-south1 \
  --prefix-length=23
```

The new range must be valid and must not overlap with conflicting subnet ranges.

Subnet expansion should be planned carefully because address allocation affects connected environments.

# 🗁 VPC Firewall Rules

VPC firewall rules control traffic entering and leaving network interfaces.

They define which network traffic is allowed or denied based on configured criteria.

Firewall rules can evaluate:

* Direction.
* Source IP ranges.
* Destination IP ranges where supported.
* Protocols.
* Ports.
* Network tags.
* Service accounts.
* Priority.
* Enforcement status.

Google Cloud VPC firewall rules are stateful.

When a connection is allowed, corresponding response traffic is automatically permitted by the firewall's connection tracking behavior.

# 🗁 Ingress Firewall Rules

Ingress rules control traffic entering network interfaces.

Example:

```mermaid
flowchart LR
    A["Internet"]
    A --> B["Ingress Firewall"]
    B --> C["Web Server"]
    C --> D["Application"]
```

An ingress rule can allow HTTP traffic:

```bash
gcloud compute firewall-rules create allow-http \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

This permits TCP port 80 traffic to matching VM network interfaces.

# 🗁 Egress Firewall Rules

Egress rules control traffic leaving network interfaces.

Example:

```mermaid
flowchart LR
    A["Application VM"]
    A --> B["Egress Firewall"]
    B --> C["External Destination"]
```

Example rule denying traffic to a specific destination range:

```bash
gcloud compute firewall-rules create deny-restricted-egress \
  --network=production-vpc \
  --direction=EGRESS \
  --priority=900 \
  --action=DENY \
  --rules=all \
  --destination-ranges=192.0.2.0/24
```

The destination range is an example documentation address range.

Firewall rule priority determines which applicable rule takes precedence. Lower numerical values represent higher priority.

# 🗁 Firewall Rule Priorities

Firewall rules use numerical priorities.

The valid priority range is from 0 to 65535.

Example:

| Priority | Rule | Action |
|---|---|---|
| 500 | Allow application traffic | Allow |
| 900 | Deny restricted destination | Deny |
| 1000 | Allow internal traffic | Allow |
| 65534 | Implied deny ingress | Deny |

The effective result depends on the applicable rule, direction, target, and firewall policy hierarchy.

# 🗁 Network Tags

Network tags can be used to target firewall rules to selected VM network interfaces.

Example:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --network=production-vpc \
  --subnet=frontend-subnet \
  --tags=web-server
```

The VM now has the `web-server` network tag.

A firewall rule targeting that tag can apply to the VM.

Tags should be managed consistently because incorrect tagging can expose resources to unintended traffic.

# 🗁 Service Account-Based Firewall Targets

Firewall rules can target VMs based on their associated service accounts.

This approach can provide more identity-oriented targeting than relying exclusively on network tags.

Example:

```bash
gcloud compute firewall-rules create allow-app-service \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.1.0/24 \
  --target-service-accounts=APP_SERVICE_ACCOUNT
```

The service account must be associated with the target VM for the rule to apply.

# 🗁 VPC Routes

Routes determine how traffic travels from a VPC network to its destination.

A route contains:

* Destination IP range.
* Next hop.
* Priority.
* Route type.

Google Cloud automatically creates certain system-generated routes, including subnet routes.

Additional routes can be configured for custom networking requirements.

# 🗁 Default Routes

A default route commonly directs traffic to destinations that are not covered by more specific routes.

The conventional IPv4 default route is:

```text
0.0.0.0/0
```

In a typical VPC network, the default internet gateway route provides a path toward external IPv4 destinations.

However, an external IP address or another supported outbound connectivity mechanism is also required for a VM to access the public internet.

# 🗁 Listing VPC Routes

List routes:

```bash
gcloud compute routes list
```

Filter routes by network:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Describe a route:

```bash
gcloud compute routes describe ROUTE_NAME
```

Route inspection helps troubleshoot connectivity and understand traffic paths.

# 🗁 Custom Static Routes

Custom static routes can direct traffic toward supported next hops.

Example:

```bash
gcloud compute routes create internal-route \
  --network=production-vpc \
  --destination-range=10.50.0.0/16 \
  --next-hop-gateway=default-internet-gateway \
  --priority=1000
```

This example uses the default internet gateway as a next hop, so it is not an appropriate way to route private traffic to another internal network.

For actual private network connectivity, select a supported next hop such as an appropriate VPN tunnel, Cloud Router-related architecture, or internal network appliance.

# 🗁 Default Internet Gateway

The default internet gateway is a special next hop used by VPC routes for internet-bound traffic.

It does not represent a physical gateway appliance managed by the customer.

A route to the default internet gateway provides a forwarding path, but it does not automatically assign external IP addresses to VMs.

Example route inspection:

```bash
gcloud compute routes list \
  --filter="destRange=0.0.0.0/0"
```

# 🗁 VPC Network Connectivity

Resources inside the same VPC can communicate through internal IP addresses when firewall policies permit.

Example:

```mermaid
flowchart TD
    A["Production VPC"]
    A --> B["Frontend Subnet"]
    A --> C["Backend Subnet"]
    A --> D["Database Subnet"]
    B --> E["Web VM"]
    C --> F["Application VM"]
    D --> G["Database VM"]
    E --> F
    F --> G
```

This architecture separates application tiers while keeping them within a shared network.

# 🗁 Private Google Access

Private Google Access allows eligible resources without external IP addresses to reach supported Google APIs and services through Google's network.

It is configured at the subnet level.

Enable Private Google Access:

```bash
gcloud compute networks subnets update backend-subnet \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

Inspect the subnet:

```bash
gcloud compute networks subnets describe backend-subnet \
  --region=asia-south1
```

Private Google Access does not provide general internet connectivity.

Applications may still need Cloud NAT or another supported connectivity solution to access external destinations.

# 🗁 Cloud NAT

Cloud NAT provides outbound internet connectivity for eligible resources without requiring each VM to have an external IP address.

It uses Cloud Router as its control-plane configuration component.

Cloud NAT is primarily used for outbound connections. It does not provide unsolicited inbound internet access to private VMs.

Example architecture:

```mermaid
flowchart TD
    A["Private VM"]
    A --> B["VPC Network"]
    B --> C["Cloud NAT"]
    C --> D["Internet"]
    D --> C
    C --> B
    B --> A
```

Create a Cloud Router:

```bash
gcloud compute routers create production-router \
  --network=production-vpc \
  --region=asia-south1
```

Create Cloud NAT:

```bash
gcloud compute routers nats create production-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

Inspect Cloud NAT configuration:

```bash
gcloud compute routers nats describe production-nat \
  --router=production-router \
  --region=asia-south1
```

# 🗁 VPC Peering

VPC Network Peering connects two VPC networks using internal IP addresses.

It allows resources in separate VPC networks to communicate without requiring public IP addresses.

Peering is useful for:

* Connecting application and shared-services networks.
* Connecting separate project networks.
* Sharing internal services.
* Segmenting infrastructure while enabling controlled connectivity.

Example:

```mermaid
flowchart LR
    A["VPC A"]
    B["VPC B"]
    A <-->|"VPC Peering"| B
    A --> C["Application VM"]
    B --> D["Database VM"]
```

VPC Peering is not transitive.

A peered network does not automatically provide access to another network that is peered with it.

# 🗁 Shared VPC

Shared VPC allows an organization to share a centrally managed network from a host project with service projects.

This architecture separates network administration from application resource administration.

Example:

```mermaid
flowchart TD
    A["Google Cloud Organization"]
    A --> B["Host Project"]
    B --> C["Shared VPC"]
    C --> D["Service Project A"]
    C --> E["Service Project B"]
    C --> F["Service Project C"]
    D --> G["Application Resources"]
    E --> H["Database Resources"]
    F --> I["Development Resources"]
```

The host project owns the VPC network and subnets.

Service projects use the shared network for eligible resources.

Shared VPC is useful in enterprise environments with centralized network governance.

# 🗁 VPC Network Peering vs Shared VPC

| Feature | VPC Peering | Shared VPC |
|---|---|---|
| Primary purpose | Connect separate VPC networks | Share a host project's network |
| Network ownership | Separate projects or organizations | Host project |
| IP connectivity | Between peered networks | Within shared network |
| Network administration | Managed independently | Centrally managed |
| Transitive connectivity | Not supported by default | Shared network architecture |
| Common use | Inter-network communication | Centralized enterprise networking |

Choose the architecture according to administrative ownership and connectivity requirements.

# 🗁 VPC Flow Logs

VPC Flow Logs collect information about network traffic flows for supported network interfaces.

They help administrators understand network communication patterns and investigate connectivity or security issues.

Flow Logs can help identify:

* Source IP addresses.
* Destination IP addresses.
* Protocols.
* Traffic volume.
* Network communication patterns.
* Unexpected connections.

Enable Flow Logs on a subnet:

```bash
gcloud compute networks subnets update backend-subnet \
  --region=asia-south1 \
  --enable-flow-logs
```

Flow Logs can be integrated with Cloud Logging and other analysis tools.

Sampling and aggregation settings affect the volume and detail of collected information.

# 🗁 VPC Network Security

A secure VPC architecture should use multiple layers of protection.

Important controls include:

**Network segmentation**

Separate frontend, backend, database, and management workloads.

**Least-privilege firewall rules**

Allow only required protocols, ports, sources, and destinations.

**Private IP addressing**

Avoid assigning external IP addresses to resources that do not require direct internet access.

**Cloud NAT**

Provide controlled outbound internet connectivity for private workloads.

**IAM controls**

Restrict who can create, modify, and delete network resources.

**VPC Service Controls**

Use supported service perimeters to reduce data exfiltration risks for protected Google Cloud services.

**Flow Logs**

Monitor traffic patterns and investigate suspicious communication.

**Network policy management**

Use hierarchical firewall policies where centralized governance is required.

# 🗁 Hierarchical Firewall Policies

Hierarchical firewall policies provide centralized network traffic control at the organization or folder level.

They allow administrators to define security policies that apply across multiple projects and VPC networks.

They are useful for:

* Organization-wide security requirements.
* Centralized ingress and egress controls.
* Enforcing network governance.
* Reducing inconsistent firewall configurations.

Hierarchical policies interact with network firewall policies and other rule mechanisms according to their evaluation and enforcement behavior.

# 🗁 VPC Network Troubleshooting

Common networking problems include:

* Incorrect subnet configuration.
* Overlapping IP address ranges.
* Missing firewall permissions.
* Incorrect route configuration.
* Missing external IP addresses.
* Cloud NAT misconfiguration.
* VPC peering problems.
* DNS resolution failures.
* Missing IAM permissions.
* Incorrect network tags.

A systematic troubleshooting process should inspect the network, subnet, routes, firewall rules, VM interfaces, and connectivity path.

# 🗁 Troubleshooting Connectivity

For a VM that cannot access an internal service, inspect:

```bash
gcloud compute instances describe VM_NAME \
  --zone=asia-south1-a
```

Inspect firewall rules:

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Inspect routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Inspect subnets:

```bash
gcloud compute networks subnets list
```

Inspect connectivity using Network Intelligence Center tools such as Connectivity Tests where supported.

For connectivity investigations, verify:

1. Source VM network interface.
2. Destination IP address.
3. Subnet and route configuration.
4. Firewall rules and applicable policies.
5. Network tags or service-account targets.
6. Required external or private connectivity.
7. DNS resolution.
8. Service listening port.
9. Operating-system firewall.
10. IAM permissions for administrative operations.

# 🗁 VPC Best Practices

* Prefer custom mode VPCs for controlled production networking.
* Plan IP address ranges before creating subnets.
* Avoid overlapping CIDR ranges.
* Separate application tiers using dedicated subnets where appropriate.
* Use least-privilege firewall rules.
* Avoid unrestricted ingress access.
* Use service-account-based firewall targets where appropriate.
* Avoid unnecessary external IP addresses.
* Use Cloud NAT for controlled outbound connectivity.
* Enable Private Google Access where appropriate.
* Use Shared VPC for centralized enterprise network administration.
* Use VPC Peering only when its non-transitive behavior fits the architecture.
* Enable Flow Logs when network visibility is required.
* Use hierarchical firewall policies for centralized governance.
* Monitor network utilization and traffic patterns.
* Document network topology and address allocation.
* Automate infrastructure deployment with Terraform or other supported tools.
* Review firewall policies and IAM permissions regularly.

# 🗁 Practical Lab: Build a Production VPC

In this lab, you will create a custom VPC, configure regional subnets, create a firewall rule, deploy a VM, and inspect network configuration.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Compute Engine API enabled.
* Appropriate IAM permissions.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create a custom VPC**

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

**Step 4: Create a frontend subnet**

```bash
gcloud compute networks subnets create frontend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.1.0/24
```

**Step 5: Create a backend subnet**

```bash
gcloud compute networks subnets create backend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.2.0/24
```

**Step 6: Create a database subnet**

```bash
gcloud compute networks subnets create database-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.3.0/24
```

**Step 7: Create an HTTP firewall rule**

```bash
gcloud compute firewall-rules create allow-web-http \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

This rule is intended for a basic web-server lab. Production environments should use appropriately restricted source ranges and additional security controls.

**Step 8: Create a web VM**

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-micro \
  --network=production-vpc \
  --subnet=frontend-subnet \
  --tags=web-server \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

**Step 9: Inspect the VM**

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a
```

**Step 10: Inspect firewall rules**

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

**Step 11: Inspect routes**

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

**Step 12: Inspect subnets**

```bash
gcloud compute networks subnets list
```

**Step 13: Clean up lab resources**

Delete the VM:

```bash
gcloud compute instances delete web-server \
  --zone=asia-south1-a
```

Delete the firewall rule:

```bash
gcloud compute firewall-rules delete allow-web-http
```

Delete the subnets:

```bash
gcloud compute networks subnets delete frontend-subnet \
  --region=asia-south1

gcloud compute networks subnets delete backend-subnet \
  --region=asia-south1

gcloud compute networks subnets delete database-subnet \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete production-vpc
```

**Expected Result**

You should have:

* Created a custom mode VPC.
* Created three regional subnets.
* Configured an ingress firewall rule.
* Deployed a Compute Engine VM.
* Inspected routes and firewall rules.
* Cleaned up the networking resources.

# 🗁 Troubleshooting Common VPC Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| VPC creation fails | Invalid configuration or insufficient permissions | Verify project and IAM permissions |
| Subnet creation fails | Overlapping IP range or invalid region | Review CIDR allocation and region |
| VM cannot communicate internally | Firewall rule or routing problem | Inspect routes and firewall policies |
| VM cannot access internet | Missing external IP or Cloud NAT | Configure appropriate outbound connectivity |
| Private VM cannot access Google APIs | Private Google Access disabled or API access issue | Enable Private Google Access and inspect configuration |
| Firewall rule does not apply | Incorrect network tag or service account | Verify target configuration |
| VPC peering is inactive | Missing or mismatched peering configuration | Verify both peering connections |
| Peered network cannot reach another peer | VPC Peering is not transitive | Redesign connectivity architecture |
| Cloud NAT does not work | Incorrect router, subnet, or NAT configuration | Inspect Cloud Router and NAT settings |
| DNS resolution fails | DNS configuration or forwarding problem | Inspect DNS policies and resolver configuration |
| Unexpected traffic is blocked | Higher-priority firewall policy | Review effective firewall policy |
| IP allocation fails | Subnet address range is exhausted | Expand or redesign subnet address allocation |

# 🗁 Knowledge Check

1. What is Google Cloud VPC?
2. Why is a VPC network considered a global resource?
3. What is the difference between a VPC network and a subnet?
4. What is the difference between auto mode and custom mode VPCs?
5. Why is custom mode generally preferred for production?
6. What is CIDR notation?
7. Which private IPv4 address ranges are commonly used?
8. What is a secondary subnet range?
9. What is the purpose of subnet expansion?
10. What are VPC firewall rules?
11. What is the difference between ingress and egress?
12. How does firewall rule priority work?
13. What are network tags?
14. How can service accounts be used as firewall targets?
15. What is a VPC route?
16. What is the default internet gateway?
17. What is Private Google Access?
18. What is Cloud NAT?
19. What is VPC Network Peering?
20. Why is VPC Peering non-transitive?
21. What is Shared VPC?
22. What are VPC Flow Logs?
23. What are hierarchical firewall policies?
24. How can VPC connectivity problems be diagnosed?
25. Which networking controls should be implemented in a production environment?

# 🗁 Official Documentation

* [Google Cloud VPC Documentation](https://cloud.google.com/vpc/docs)
* [VPC Overview](https://cloud.google.com/vpc/docs/vpc)
* [Create and Manage VPC Networks](https://cloud.google.com/vpc/docs/create-modify-vpc-networks)
* [Subnets](https://cloud.google.com/vpc/docs/subnets)
* [IP Addressing](https://cloud.google.com/vpc/docs/ip-addresses)
* [VPC Firewall Rules](https://cloud.google.com/firewall/docs/firewalls)
* [VPC Routes](https://cloud.google.com/vpc/docs/routes)
* [Private Google Access](https://cloud.google.com/vpc/docs/private-google-access)
* [Cloud NAT](https://cloud.google.com/nat/docs/overview)
* [VPC Network Peering](https://cloud.google.com/vpc/docs/vpc-peering)
* [Shared VPC](https://cloud.google.com/vpc/docs/shared-vpc)
* [VPC Flow Logs](https://cloud.google.com/vpc/docs/flow-logs)
* [Hierarchical Firewall Policies](https://cloud.google.com/firewall/docs/firewall-policies)
* [Connectivity Tests](https://cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
* [VPC Pricing](https://cloud.google.com/vpc/pricing)

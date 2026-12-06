# Google Cloud VPC Subnets

Subnets are regional IP address ranges within a Google Cloud Virtual Private Cloud (VPC) network. They provide the address space used by virtual machine network interfaces and other supported cloud resources.

A VPC network can contain multiple subnets across different Google Cloud regions. Each subnet has a primary IPv4 address range and can optionally have secondary IP address ranges.

Subnets are essential for organizing workloads, allocating IP addresses, separating application tiers, and designing scalable cloud network architectures.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud subnet architecture.
* Explain primary and secondary IP ranges.
* Differentiate regional subnets from global VPC networks.
* Design subnet CIDR allocations.
* Create and manage subnets using Google Cloud CLI.
* Configure Private Google Access.
* Enable VPC Flow Logs.
* Expand subnet IP ranges.
* Understand subnet limitations and reservations.
* Plan subnet architecture for production environments.
* Troubleshoot subnet configuration and IP allocation problems.

# 🗁 What Is a Subnet?

A subnet is a regional resource inside a VPC network that defines an IP address range.

It provides IP addresses to network interfaces and supported resources deployed within its region.

For example:

```text
production-vpc
│
├── asia-south1
│   ├── frontend-subnet
│   │   └── 10.10.1.0/24
│   │
│   ├── backend-subnet
│   │   └── 10.10.2.0/24
│   │
│   └── database-subnet
│       └── 10.10.3.0/24
│
└── europe-west1
    ├── frontend-subnet
    │   └── 10.20.1.0/24
    │
    └── backend-subnet
        └── 10.20.2.0/24
```

The VPC network is global, but each subnet belongs to one region.

# 🗁 VPC and Subnet Relationship

A VPC network can contain multiple subnets across multiple regions.

```mermaid
flowchart TD
    A["Global VPC Network"]
    A --> B["asia-south1"]
    A --> C["europe-west1"]
    A --> D["us-central1"]

    B --> E["Frontend Subnet"]
    B --> F["Backend Subnet"]

    C --> G["Application Subnet"]
    C --> H["Database Subnet"]

    D --> I["Management Subnet"]
```

Subnets in the same VPC can communicate through internal IP addresses when routing and firewall policies permit.

# 🗁 Regional Subnet Architecture

Google Cloud subnets are regional resources.

A subnet is associated with a specific region rather than a single availability zone.

This means supported resources in different zones of the same region can use the same subnet.

Example:

```mermaid
flowchart TD
    A["asia-south1"]
    A --> B["Regional Subnet: 10.10.1.0/24"]
    B --> C["asia-south1-a"]
    B --> D["asia-south1-b"]
    B --> E["asia-south1-c"]
    C --> F["VM 1"]
    D --> G["VM 2"]
    E --> H["VM 3"]
```

This architecture supports distributing workloads across zones while using a common regional subnet.

# 🗁 Primary IP Range

Every IPv4 subnet has a primary IP address range.

The primary range is used for allocating internal IPv4 addresses to network interfaces and other supported resources.

Example:

```text
Subnet: frontend-subnet
Region: asia-south1
Primary range: 10.10.1.0/24
```

The `/24` prefix represents 256 total IPv4 addresses.

Google Cloud reserves certain addresses within a subnet, so the number of usable addresses is smaller than the total CIDR capacity.

# 🗁 Secondary IP Ranges

A subnet can have additional IP ranges called secondary IP ranges.

Secondary ranges are commonly used by Google Kubernetes Engine (GKE) for allocating Pod and Service addresses.

Example:

```text
Subnet: gke-subnet

Primary range:
10.20.0.0/20

Secondary ranges:
10.30.0.0/16 → Kubernetes Pods
10.40.0.0/20 → Kubernetes Services
```

Secondary ranges allow different workload categories to use separate address spaces within the same subnet.

# 🗁 Primary vs Secondary IP Ranges

| Feature | Primary Range | Secondary Range |
|---|---|---|
| Purpose | Main subnet address allocation | Additional address allocation |
| Network interfaces | Used for primary internal IPv4 addresses | Not used as the primary interface address |
| GKE Pods | Not normally used for alias IP Pod allocation | Commonly used |
| GKE Services | Not normally used | Commonly used |
| Configuration | Required for IPv4 subnet | Optional |
| Number per subnet | One primary IPv4 range | Multiple secondary ranges |

Secondary ranges must be planned carefully to avoid conflicts with other network address allocations.

# 🗁 Understanding CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

It represents an IP address range using an IP address and a prefix length.

Example:

```text
10.10.1.0/24
```

The components are:

* `10.10.1.0`: Network address.
* `/24`: Network prefix length.
* Remaining bits: Host address space.

IPv4 addresses contain 32 bits.

The number of addresses in a CIDR block is:

\[
2^{32-\text{prefix length}}
\]

Examples:

| CIDR | Total IPv4 Addresses |
|---|---:|
| `/16` | 65,536 |
| `/20` | 4,096 |
| `/21` | 2,048 |
| `/22` | 1,024 |
| `/23` | 512 |
| `/24` | 256 |
| `/25` | 128 |
| `/26` | 64 |
| `/27` | 32 |
| `/28` | 16 |

Google Cloud imposes additional subnet sizing and address reservation requirements. The total CIDR capacity is not the same as the number of addresses available for workload allocation.

# 🗁 Private IPv4 Address Ranges

Private IPv4 addresses are commonly used for internal cloud networking.

The standard private IPv4 ranges are:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Example address allocation:

```text
10.0.0.0/8
│
├── Production
│   └── 10.10.0.0/16
│
├── Staging
│   └── 10.20.0.0/16
│
├── Development
│   └── 10.30.0.0/16
│
└── Shared Services
    └── 10.40.0.0/16
```

A consistent address plan helps prevent overlapping ranges when connecting networks through VPN, VPC Peering, or other hybrid connectivity solutions.

# 🗁 Subnet IP Address Reservations

Google Cloud reserves specific IPv4 addresses in each subnet.

For a typical IPv4 subnet, the following addresses are reserved:

| Address | Purpose |
|---|---|
| First address | Network address |
| Second address | Default gateway |
| Second-to-last address | Reserved by Google Cloud |
| Last address | Broadcast address |

For example, a `10.10.1.0/24` subnet has 256 total addresses.

The first four and last addresses are not available for normal VM allocation under the standard subnet reservation model.

The exact allocation rules should be checked for the specific subnet configuration and resource type.

# 🗁 Creating a Custom VPC Subnet

Before creating a subnet, ensure that the VPC network exists.

Set the project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Create a custom VPC:

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

Create a regional subnet:

```bash
gcloud compute networks subnets create frontend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.1.0/24
```

The subnet is now available for supported resources in the `asia-south1` region.

# 🗁 Creating Multiple Subnets

A production architecture may use multiple subnets for different workload tiers.

Create the backend subnet:

```bash
gcloud compute networks subnets create backend-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.2.0/24
```

Create the database subnet:

```bash
gcloud compute networks subnets create database-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.3.0/24
```

Create a management subnet:

```bash
gcloud compute networks subnets create management-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.4.0/24
```

The resulting architecture:

```mermaid
flowchart TD
    A["production-vpc"]
    A --> B["asia-south1"]
    B --> C["frontend-subnet"]
    B --> D["backend-subnet"]
    B --> E["database-subnet"]
    B --> F["management-subnet"]

    C --> G["Web Servers"]
    D --> H["Application Servers"]
    E --> I["Database Servers"]
    F --> J["Administrative Resources"]
```

# 🗁 Creating a Subnet with Secondary Ranges

Secondary ranges can be created when defining a subnet.

Example:

```bash
gcloud compute networks subnets create gke-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.20.0.0/20 \
  --secondary-range=pods-range=10.30.0.0/16,services-range=10.40.0.0/20
```

This configuration defines:

* Primary range: `10.20.0.0/20`
* Pod range: `10.30.0.0/16`
* Service range: `10.40.0.0/20`

Inspect the subnet:

```bash
gcloud compute networks subnets describe gke-subnet \
  --region=asia-south1
```

# 🗁 Adding a Secondary IP Range

An existing subnet can be updated to add another secondary range.

Example:

```bash
gcloud compute networks subnets update gke-subnet \
  --region=asia-south1 \
  --add-secondary-ranges=additional-pods-range=10.50.0.0/16
```

The new range must not overlap with existing ranges or conflicting address allocations.

Secondary range changes should be planned around the requirements of the services using the subnet.

# 🗁 Removing a Secondary IP Range

A secondary range can be removed when it is no longer required and no dependent resources are using it.

Example:

```bash
gcloud compute networks subnets update gke-subnet \
  --region=asia-south1 \
  --remove-secondary-ranges=additional-pods-range
```

Before removing a range, verify that no workloads, GKE resources, or other dependent configurations require it.

# 🗁 Expanding a Subnet IP Range

Subnet expansion allows an eligible subnet's primary IP range to become larger.

For example:

```text
Before:
10.10.1.0/24

After:
10.10.0.0/23
```

A `/23` contains twice as many IPv4 addresses as a `/24`.

Expand the subnet:

```bash
gcloud compute networks subnets expand-ip-range frontend-subnet \
  --region=asia-south1 \
  --prefix-length=23
```

The requested expanded range must satisfy Google Cloud's subnet expansion rules and must not overlap with conflicting address ranges.

Important considerations:

* Expansion does not automatically reorganize existing resources.
* Existing internal IP addresses are generally retained.
* Connected networks must account for the enlarged address range.
* Routing and security configurations should be reviewed.
* Subnet expansion is not the same as changing the subnet to an arbitrary new address range.

# 🗁 Listing Subnets

List all subnets:

```bash
gcloud compute networks subnets list
```

Filter by VPC:

```bash
gcloud compute networks subnets list \
  --filter="network:production-vpc"
```

List subnets in a specific region:

```bash
gcloud compute networks subnets list \
  --regions=asia-south1
```

Display selected fields:

```bash
gcloud compute networks subnets list \
  --format="table(name,region,network,ipCidrRange)"
```

# 🗁 Describing a Subnet

Inspect a specific subnet:

```bash
gcloud compute networks subnets describe frontend-subnet \
  --region=asia-south1
```

Important fields include:

* `name`
* `network`
* `region`
* `ipCidrRange`
* `secondaryIpRanges`
* `privateIpGoogleAccess`
* `enableFlowLogs`
* `stackType`

These properties help administrators understand how a subnet is configured.

# 🗁 Updating Subnet Configuration

Update subnet settings using the `gcloud compute networks subnets update` command.

For example, enable Private Google Access:

```bash
gcloud compute networks subnets update backend-subnet \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

Disable it when no longer required:

```bash
gcloud compute networks subnets update backend-subnet \
  --region=asia-south1 \
  --no-enable-private-ip-google-access
```

Review the resulting configuration:

```bash
gcloud compute networks subnets describe backend-subnet \
  --region=asia-south1
```

# 🗁 Private Google Access

Private Google Access allows supported resources without external IP addresses to access supported Google APIs and services through Google's network.

It is configured at the subnet level.

Example:

```mermaid
flowchart TD
    A["VM Without External IP"]
    A --> B["VPC Subnet"]
    B --> C["Private Google Access"]
    C --> D["Supported Google APIs"]
```

Enable Private Google Access:

```bash
gcloud compute networks subnets update backend-subnet \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

This feature does not provide unrestricted internet access.

Applications accessing public endpoints or other external destinations may require Cloud NAT or another connectivity mechanism.

# 🗁 VPC Flow Logs

VPC Flow Logs provide information about network traffic associated with supported network interfaces in a subnet.

They help administrators monitor and analyze traffic patterns.

Enable Flow Logs:

```bash
gcloud compute networks subnets update frontend-subnet \
  --region=asia-south1 \
  --enable-flow-logs
```

Inspect the configuration:

```bash
gcloud compute networks subnets describe frontend-subnet \
  --region=asia-south1
```

Flow Logs can be used to investigate:

* Unexpected network connections.
* Communication between application tiers.
* Traffic patterns.
* Network utilization.
* Security-related events.
* Connectivity failures.

Flow Logs are sampled and aggregated. They should not be treated as a packet capture or a complete record of every network packet.

# 🗁 IPv6 Subnet Configuration

Google Cloud supports IPv6 networking for supported VPC configurations and services.

IPv6 enables workloads to use 128-bit addresses rather than IPv4's 32-bit address space.

An IPv6-enabled subnet uses a supported stack type and IPv6 configuration.

Common stack types include:

| Stack Type | Description |
|---|---|
| `IPV4_ONLY` | IPv4 networking only |
| `IPV4_IPV6` | Dual-stack IPv4 and IPv6 networking |
| `IPV6_ONLY` | IPv6-only networking where supported |

Example subnet creation with dual-stack configuration:

```bash
gcloud compute networks subnets create dual-stack-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.60.0.0/24 \
  --stack-type=IPV4_IPV6 \
  --ipv6-access-type=EXTERNAL
```

IPv6 configuration availability and requirements depend on the selected network architecture and supported service capabilities.

# 🗁 Subnet Deletion

A subnet can be deleted when it is no longer needed and dependent resources have been removed or reconfigured.

Delete a subnet:

```bash
gcloud compute networks subnets delete frontend-subnet \
  --region=asia-south1
```

Before deletion, inspect resources using the subnet.

Potential dependencies include:

* Compute Engine VM network interfaces.
* Managed instance groups.
* GKE clusters.
* Private service configurations.
* Other services that use the subnet.

Deleting a subnet can disrupt workloads that depend on it.

# 🗁 Subnet Architecture for Production

A production network should use a predictable address allocation strategy.

Example:

```text
production-vpc
│
├── asia-south1
│   ├── frontend-subnet
│   │   └── 10.10.1.0/24
│   │
│   ├── backend-subnet
│   │   └── 10.10.2.0/24
│   │
│   ├── database-subnet
│   │   └── 10.10.3.0/24
│   │
│   └── management-subnet
│       └── 10.10.4.0/24
│
├── europe-west1
│   ├── frontend-subnet
│   │   └── 10.20.1.0/24
│   │
│   └── backend-subnet
│       └── 10.20.2.0/24
│
└── us-central1
    ├── frontend-subnet
    │   └── 10.30.1.0/24
    │
    └── backend-subnet
        └── 10.30.2.0/24
```

This design separates workloads by region and function.

The architecture can be extended with secondary IP ranges for Kubernetes workloads and additional subnet ranges as the environment grows.

# 🗁 Subnet Design Best Practices

* Use custom mode VPC networks for controlled IP planning.
* Allocate CIDR ranges before deploying workloads.
* Avoid overlapping subnet ranges.
* Reserve address space for future expansion.
* Use regional subnets according to application deployment requirements.
* Separate workload tiers logically.
* Allocate secondary ranges for GKE where appropriate.
* Avoid unnecessarily small subnet ranges.
* Enable Private Google Access for eligible private workloads that need supported Google APIs.
* Enable Flow Logs when network visibility is required.
* Document subnet ownership and purpose.
* Coordinate IP allocations across projects and connected networks.
* Review subnet dependencies before modifying or deleting ranges.
* Use consistent subnet naming conventions.
* Automate subnet configuration through infrastructure-as-code.
* Review regional service availability before selecting a deployment region.

# 🗁 Subnet Naming Conventions

A consistent naming scheme improves infrastructure management.

Example:

```text
<environment>-<region>-<purpose>-subnet
```

Possible names:

```text
prod-asia-frontend-subnet
prod-asia-backend-subnet
prod-asia-database-subnet
staging-asia-frontend-subnet
dev-europe-backend-subnet
shared-asia-management-subnet
```

Names should describe the environment, location, and workload purpose without becoming unnecessarily long.

# 🗁 Troubleshooting Subnet Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Subnet creation fails | Invalid CIDR range | Validate the address range |
| IP range conflicts | Overlapping subnet allocations | Redesign the IP plan |
| VM cannot obtain an internal IP | Address exhaustion or invalid subnet configuration | Inspect subnet capacity and VM configuration |
| Secondary range creation fails | Range overlap or invalid configuration | Review existing ranges |
| Subnet expansion fails | Invalid prefix or conflicting range | Review expansion requirements |
| Private Google Access fails | Disabled subnet setting or API access issue | Enable it and verify API configuration |
| Flow Logs are missing | Logging configuration or permissions | Inspect subnet settings and Cloud Logging |
| VM cannot communicate across regions | Firewall or route configuration | Inspect effective firewall policies and routes |
| IPv6 configuration fails | Unsupported stack configuration | Verify subnet and service requirements |
| Subnet deletion fails | Dependent resources still exist | Identify and remove dependencies |

# 🗁 Practical Lab: Design and Configure Subnets

In this lab, you will create a custom VPC and configure multiple regional subnet ranges.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate network administration permissions.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable the Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create the VPC**

```bash
gcloud compute networks create lab-vpc \
  --subnet-mode=custom
```

**Step 4: Create the frontend subnet**

```bash
gcloud compute networks subnets create lab-frontend \
  --network=lab-vpc \
  --region=asia-south1 \
  --range=10.70.1.0/24
```

**Step 5: Create the backend subnet**

```bash
gcloud compute networks subnets create lab-backend \
  --network=lab-vpc \
  --region=asia-south1 \
  --range=10.70.2.0/24
```

**Step 6: Create the database subnet**

```bash
gcloud compute networks subnets create lab-database \
  --network=lab-vpc \
  --region=asia-south1 \
  --range=10.70.3.0/24
```

**Step 7: Create a subnet with secondary ranges**

```bash
gcloud compute networks subnets create lab-gke \
  --network=lab-vpc \
  --region=asia-south1 \
  --range=10.70.4.0/24 \
  --secondary-range=lab-pods=10.71.0.0/16,lab-services=10.72.0.0/20
```

**Step 8: Enable Private Google Access**

```bash
gcloud compute networks subnets update lab-backend \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

**Step 9: Enable Flow Logs**

```bash
gcloud compute networks subnets update lab-frontend \
  --region=asia-south1 \
  --enable-flow-logs
```

**Step 10: Inspect all subnets**

```bash
gcloud compute networks subnets list \
  --filter="network:lab-vpc"
```

**Step 11: Inspect the GKE subnet**

```bash
gcloud compute networks subnets describe lab-gke \
  --region=asia-south1
```

**Step 12: Clean up the lab**

Delete the subnets:

```bash
gcloud compute networks subnets delete lab-frontend \
  --region=asia-south1

gcloud compute networks subnets delete lab-backend \
  --region=asia-south1

gcloud compute networks subnets delete lab-database \
  --region=asia-south1

gcloud compute networks subnets delete lab-gke \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete lab-vpc
```

**Expected Result**

You should have:

* Created a custom VPC network.
* Created multiple regional subnets.
* Configured primary IP ranges.
* Created secondary IP ranges.
* Enabled Private Google Access.
* Enabled VPC Flow Logs.
* Inspected subnet configuration.
* Removed the lab resources.

# 🗁 Knowledge Check

1. What is a subnet in Google Cloud?
2. Why is a subnet considered a regional resource?
3. Can one VPC contain subnets in multiple regions?
4. What is the difference between a VPC and a subnet?
5. What is a primary IP range?
6. What is a secondary IP range?
7. Why does GKE use secondary IP ranges?
8. What does CIDR notation represent?
9. How many total IPv4 addresses exist in a `/24` range?
10. Which IPv4 ranges are reserved for private networking?
11. Which addresses are reserved within a typical Google Cloud IPv4 subnet?
12. How do you create a custom subnet using `gcloud`?
13. How do you list all subnets?
14. How do you inspect a subnet's configuration?
15. How can you add a secondary IP range?
16. What is subnet expansion?
17. What is Private Google Access?
18. What information can VPC Flow Logs provide?
19. What is the difference between IPv4-only and dual-stack networking?
20. What should be checked before deleting a subnet?
21. Why should overlapping CIDR ranges be avoided?
22. How should subnet ranges be planned for multi-region environments?
23. Why is subnet segmentation useful?
24. What problems can occur when a subnet runs out of addresses?
25. Which subnet design practices are important in production?

# 🗁 Official Documentation

* [Google Cloud VPC Subnets](https://cloud.google.com/vpc/docs/subnets)
* [Create and Manage VPC Networks](https://cloud.google.com/vpc/docs/create-modify-vpc-networks)
* [IP Addresses](https://cloud.google.com/vpc/docs/ip-addresses)
* [Secondary IP Ranges](https://cloud.google.com/vpc/docs/alias-ip)
* [Expand a Subnet's Primary IP Range](https://cloud.google.com/vpc/docs/using-vpc#expand-subnet)
* [Private Google Access](https://cloud.google.com/vpc/docs/private-google-access)
* [VPC Flow Logs](https://cloud.google.com/vpc/docs/flow-logs)
* [IPv6 in Google Cloud](https://cloud.google.com/vpc/docs/ipv6)
* [Google Kubernetes Engine IP Addressing](https://cloud.google.com/kubernetes-engine/docs/concepts/alias-ips)

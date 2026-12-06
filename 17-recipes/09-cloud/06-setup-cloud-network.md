# Set Up a Cloud Network

A cloud network provides the private networking foundation for applications, virtual machines, databases, containers, and other cloud resources.

A properly designed network controls how resources communicate with one another, how traffic reaches the internet, and how external clients access application services.

This guide covers the core concepts and practical setup of a cloud network using **Google Cloud Virtual Private Cloud (VPC)**.

You will configure:

* A custom-mode VPC network.
* Regional subnets with defined IP ranges.
* Firewall rules for controlled traffic.
* Internet access through Cloud NAT.
* Private communication between application and database resources.
* Routes and network connectivity validation.
* Network security and operational practices.

The concepts also apply to AWS VPC, Microsoft Azure Virtual Network, and other cloud networking platforms.

### 🖆 Target Architecture

The example architecture separates public-facing application access from private backend resources.

```mermaid
flowchart TB
    Internet((Internet))
    Users[Application Users]
    Router[Cloud Router]
    NAT[Cloud NAT]
    LB[External Load Balancer]

    subgraph VPC["Custom VPC: production-vpc"]
        subgraph Public["Public-facing Layer"]
            App[Application Service]
        end

        subgraph Private["Private Subnet"]
            VM[Application VM]
            DB[(Private Database)]
        end

        subgraph Egress["Outbound Connectivity"]
            NAT
            Router
        end
    end

    Users --> Internet
    Internet --> LB
    LB --> App
    App --> VM
    VM --> DB
    VM --> NAT
    NAT --> Router
    Router --> Internet
```

The diagram is conceptual. Actual traffic paths depend on the selected compute service, load-balancer configuration, routes, firewall rules, and private-service connectivity.

# 🗁 Prerequisites

Before starting, prepare:

* A Google Cloud project.
* Billing enabled on the project.
* Google Cloud CLI (`gcloud`) installed.
* An authenticated account with appropriate network administration permissions.
* A default region and zone.
* A basic understanding of IPv4 CIDR notation.

Install and initialize the Google Cloud CLI by following the official installation instructions:

<https://cloud.google.com/sdk/docs/install>

Authenticate:

```bash
gcloud auth login
```

Set the active project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Set a default region and zone:

```bash
gcloud config set compute/region asia-south1
gcloud config set compute/zone asia-south1-a
```

Enable the Compute Engine API:

```bash
gcloud services enable compute.googleapis.com
```

Replace the example project ID and region with values appropriate for your environment.

# 🗁 Understand Cloud Networking Fundamentals

### 🖆 VPC Network

A Virtual Private Cloud is a logically isolated network that provides connectivity between cloud resources.

A VPC generally defines:

* Network-level routing.
* Subnet organization.
* Firewall policy.
* Connectivity to other networks.
* Internet and private connectivity options.

In Google Cloud, a VPC network is a global resource. Its subnets are regional resources.

### 🖆 Subnets

A subnet is an IP address range within a VPC network.

For example:

| Subnet | Region | IPv4 CIDR | Purpose |
|---|---|---|---|
| public-subnet | asia-south1 | 10.10.1.0/24 | Public-facing workloads |
| private-app-subnet | asia-south1 | 10.10.2.0/24 | Application servers |
| private-db-subnet | asia-south1 | 10.10.3.0/24 | Database workloads |

These ranges are examples. Select non-overlapping address ranges that do not conflict with existing networks, VPNs, or on-premises infrastructure.

### 🖆 CIDR Notation

CIDR notation defines an IP address range using a prefix length.

For example:

```text
10.10.1.0/24
```

This represents 256 IPv4 addresses in the subnet address block.

Common prefix sizes:

| CIDR | Total IPv4 addresses |
|---|---:|
| /16 | 65,536 |
| /20 | 4,096 |
| /24 | 256 |
| /26 | 64 |
| /28 | 16 |

Cloud platforms may reserve some addresses within a subnet, so the number of usable addresses can be smaller than the total.

### 🖆 Public and Private Resources

A public-facing resource can receive traffic from external networks through an appropriately configured public endpoint or load balancer.

A private resource does not need a public IP address to communicate with other resources in the same VPC.

Private resources can access external services through controlled outbound connectivity such as Cloud NAT.

A private subnet is not inherently isolated. Firewall rules, routes, service configuration, and identity controls determine actual connectivity.

### 🖆 Firewall Rules

Firewall rules control network traffic based on attributes such as:

* Direction: ingress or egress.
* Source or destination IP ranges.
* Protocol.
* Port.
* Target resources or network tags.
* Service account identity, where supported.

Use least-privilege rules instead of allowing unrestricted traffic.

### 🖆 Routes

Routes determine where packets are forwarded.

Common route destinations include:

* Local subnet ranges.
* Other VPC subnet ranges.
* Internet destinations.
* VPN or interconnect destinations.
* Custom network appliances.

Google Cloud automatically creates subnet routes for VPC subnets. Additional routes can be configured when required.

# 🗁 Create a Custom VPC Network

A custom-mode VPC gives you control over subnet address ranges instead of automatically creating predefined subnets.

Create the network:

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom \
  --bgp-routing-mode=regional
```

Inspect the network:

```bash
gcloud compute networks describe production-vpc
```

List available networks:

```bash
gcloud compute networks list
```

### 🖆 Why Use Custom Mode?

Custom-mode VPC networking is useful when:

* Designing multiple environments.
* Separating application and database workloads.
* Connecting cloud resources to office networks.
* Planning multi-region deployments.
* Avoiding overlapping IP ranges.
* Implementing predictable network segmentation.

For production systems, define an IP addressing plan before creating subnets.

# 🗁 Create VPC Subnets

Create the application subnet:

```bash
gcloud compute networks subnets create private-app-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.2.0/24
```

Create the database subnet:

```bash
gcloud compute networks subnets create private-db-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.3.0/24
```

Create an additional subnet for public-facing workloads if your architecture requires directly addressable VM instances:

```bash
gcloud compute networks subnets create public-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.1.0/24
```

List subnets:

```bash
gcloud compute networks subnets list \
  --filter="network:production-vpc"
```

Describe a specific subnet:

```bash
gcloud compute networks subnets describe private-app-subnet \
  --region=asia-south1
```

### 🖆 Enable Private Google Access

Private Google Access allows eligible resources without external IP addresses to access supported Google APIs and services.

Enable it on the application subnet:

```bash
gcloud compute networks subnets update private-app-subnet \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

Enable it on the database subnet if workloads there need access to supported Google APIs:

```bash
gcloud compute networks subnets update private-db-subnet \
  --region=asia-south1 \
  --enable-private-ip-google-access
```

Private Google Access does not provide general internet access. Use Cloud NAT or another approved egress solution when private resources need to reach external internet destinations.

# 🗁 Configure Firewall Rules

Google Cloud VPC firewall rules control traffic to and from VM instances.

Start with a restrictive policy and explicitly allow only required communication.

### 🖆 Allow Internal Application and Database Traffic

For example, allow TCP traffic from the application subnet to the database subnet on PostgreSQL's default port:

```bash
gcloud compute firewall-rules create allow-app-to-postgres \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:5432 \
  --source-ranges=10.10.2.0/24 \
  --target-tags=database
```

Apply the `database` network tag to the database VM instances that should receive this traffic.

This rule permits matching traffic from the application subnet to tagged database VMs. It does not create a database service or configure database authentication.

### 🖆 Allow SSH Administration

Avoid exposing SSH to the entire internet.

If direct SSH access is necessary, restrict the source range to a trusted administrator IP address or an approved management network.

```bash
gcloud compute firewall-rules create allow-admin-ssh \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=YOUR_ADMIN_PUBLIC_IP/32 \
  --target-tags=ssh-admin
```

Replace the placeholder with the actual trusted public IP address.

For production environments, prefer Identity-Aware Proxy (IAP) TCP forwarding or another controlled administrative access method where appropriate.

### 🖆 Allow HTTP and HTTPS

If a VM must receive direct web traffic, an example rule is:

```bash
gcloud compute firewall-rules create allow-web-traffic \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

Only apply this rule to resources that are intentionally designed to receive public traffic. For many production architectures, an external load balancer should be the public entry point rather than exposing application VMs directly.

### 🖆 Inspect Firewall Rules

List firewall rules:

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Describe a rule:

```bash
gcloud compute firewall-rules describe allow-app-to-postgres
```

Delete a rule:

```bash
gcloud compute firewall-rules delete allow-admin-ssh
```

Review rule priority, target selection, source ranges, and direction when troubleshooting unexpected traffic behavior.

# 🗁 Configure Cloud NAT for Private Outbound Access

Cloud NAT provides outbound network address translation for eligible resources without external IP addresses.

It allows private VM instances to initiate connections to external destinations without assigning each VM a public IP address.

Cloud NAT does not provide unsolicited inbound connectivity to those VMs.

### 🖆 Create a Cloud Router

Create a Cloud Router in the same region as the subnet:

```bash
gcloud compute routers create production-router \
  --network=production-vpc \
  --region=asia-south1
```

### 🖆 Create a Cloud NAT Gateway

Create a NAT configuration:

```bash
gcloud compute routers nats create production-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

This example configures NAT for all subnet IP ranges in the router's region.

For a more restrictive deployment, select only the subnet ranges that require outbound connectivity.

Inspect the router:

```bash
gcloud compute routers describe production-router \
  --region=asia-south1
```

Inspect NAT configuration:

```bash
gcloud compute routers get-nat-mapping-info production-router \
  --region=asia-south1
```

### 🖆 Cloud NAT Traffic Flow

```mermaid
sequenceDiagram
    participant VM as Private VM
    participant NAT as Cloud NAT
    participant Internet
    VM->>NAT: Outbound request
    NAT->>Internet: Translated request
    Internet-->>NAT: Response
    NAT-->>VM: Forward response
```

Cloud NAT supports outbound connections and their responses. It is not a general-purpose inbound gateway or a replacement for firewall policies.

# 🗁 Configure Network Tags on VM Instances

Network tags allow firewall rules to target selected VM instances.

When creating a VM, attach the appropriate tag:

```bash
gcloud compute instances create app-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --subnet=private-app-subnet \
  --no-address \
  --tags=app-server
```

For a database VM:

```bash
gcloud compute instances create database-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --subnet=private-db-subnet \
  --no-address \
  --tags=database
```

The `--no-address` option prevents assignment of an external IPv4 address.

These commands create example VMs. Production deployments should also configure appropriate boot disks, service accounts, operating system images, access controls, and application software.

Inspect a VM:

```bash
gcloud compute instances describe app-server \
  --zone=asia-south1-a
```

Network tags are useful for organizing firewall targets, but they are not a substitute for identity-based access control.

# 🗁 Configure Network Routes

A route defines the destination range and next hop for network traffic.

List routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Inspect a route:

```bash
gcloud compute routes describe ROUTE_NAME
```

### 🖆 Default Internet Route

Google Cloud commonly provides a default route for internet-bound traffic in a VPC.

A VM generally needs an external IP address or an appropriate outbound NAT configuration to reach external IPv4 destinations.

Cloud NAT provides outbound access for eligible private VM instances without external IP addresses.

### 🖆 Custom Routes

Custom routes can direct traffic to supported next hops, such as:

* VPN tunnels.
* Cloud Interconnect.
* Network virtual appliances.
* Other supported routing targets.

Before adding custom routes, confirm that the destination CIDR does not conflict with existing subnet ranges or other connected networks.

# 🗁 Connect Cloud Resources Privately

Private communication allows application resources to access backend services without exposing those services to the public internet.

Common examples include:

* Application VMs communicating with database VMs.
* Private services communicating through VPC-native networking.
* Cloud Run services accessing resources in a VPC.
* Cloud SQL instances using private IP connectivity.

### 🖆 Connect an Application VM to a Database VM

For the example network:

```text
Application subnet: 10.10.2.0/24
Database subnet:    10.10.3.0/24
Database port:      5432
```

The application should connect to the database's private IP address.

For example:

```bash
psql \
  --host=10.10.3.10 \
  --port=5432 \
  --username=app_user \
  --dbname=app_database
```

The database must be configured to listen on the appropriate private interface, accept connections from the application network, and authenticate the application user.

The VPC firewall must also permit the required traffic.

Do not assume that a successful VM-to-VM network path means database authentication or application configuration is correct.

### 🖆 Cloud Run and VPC Connectivity

Cloud Run services can access resources in a VPC using supported VPC egress configurations.

Depending on the deployment, configure Direct VPC egress or a Serverless VPC Access connector.

Use the current Google Cloud documentation to select the appropriate method:

<https://cloud.google.com/run/docs/configuring/connecting-vpc>

For a Cloud Run application that needs to access a private database, configure:

* VPC connectivity.
* The correct egress behavior.
* Firewall rules where applicable.
* Database private connectivity.
* Application credentials and database authorization.

# 🗁 Verify Network Connectivity

Network validation should cover addressing, routing, firewall policy, DNS, and application-level connectivity.

### 🖆 Verify VM IP Addresses

List instances:

```bash
gcloud compute instances list
```

Inspect network interfaces:

```bash
gcloud compute instances describe app-server \
  --zone=asia-south1-a \
  --format="get(networkInterfaces)"
```

### 🖆 Test Connectivity Between VMs

Connect to the application VM using an approved administrative method, then test the database port:

```bash
nc -vz 10.10.3.10 5432
```

A successful TCP connection confirms that a connection can be established to the destination port. It does not prove that the database accepts the application's credentials.

### 🖆 Test DNS Resolution

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

DNS resolution problems can occur even when IP-level connectivity works.

### 🖆 Test Outbound Internet Access

From a private VM with Cloud NAT configured:

```bash
curl -I https://example.com
```

If the request fails, inspect:

* Cloud NAT configuration.
* Cloud Router region.
* Subnet selection.
* Firewall egress rules.
* DNS configuration.
* VM operating system routing.
* External destination availability.

### 🖆 Inspect Network Configuration

Useful commands include:

```bash
ip address
ip route
ip route get 8.8.8.8
```

These commands inspect the VM's local network configuration. Cloud-side routing and firewall configuration must be inspected separately.

# 🗁 Monitor and Troubleshoot Network Traffic

### 🖆 VPC Flow Logs

VPC Flow Logs provide information about network flows associated with supported subnet traffic.

They are useful for:

* Investigating connectivity problems.
* Identifying unexpected communication.
* Reviewing traffic patterns.
* Supporting security investigations.
* Understanding network utilization.

Enable flow logs on a subnet:

```bash
gcloud compute networks subnets update private-app-subnet \
  --region=asia-south1 \
  --enable-flow-logs
```

Review the available logging configuration and costs before enabling flow logs broadly.

Official documentation:

<https://cloud.google.com/vpc/docs/flow-logs>

### 🖆 Connectivity Tests

Google Cloud Network Intelligence Center provides connectivity testing capabilities to help analyze whether traffic can reach a destination.

Use it to investigate:

* Firewall rule conflicts.
* Route selection.
* Missing network paths.
* Configuration differences.
* Connectivity between supported resources.

Documentation:

<https://cloud.google.com/network-intelligence-center/docs/connectivity-tests>

### 🖆 Common Network Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot reach another VM | Firewall rule or route issue | Inspect firewall rules and routes |
| Private VM cannot access internet | Cloud NAT missing or misconfigured | Inspect router and NAT configuration |
| Database connection fails | Incorrect private IP, port, or database configuration | Test TCP connectivity and database settings |
| DNS lookup fails | Resolver or DNS configuration issue | Test with `dig` or `nslookup` |
| SSH connection fails | Missing access path or firewall permission | Inspect IAP, SSH configuration, and firewall policy |
| Unexpected public exposure | External IP or overly broad firewall rule | Inspect VM interfaces and ingress rules |
| IP address conflict | Overlapping CIDR ranges | Review all connected network ranges |

# 🗁 Network Security Best Practices

### 🖆 Use Least-Privilege Firewall Rules

* Allow only required protocols and ports.
* Restrict source ranges.
* Target specific VM groups.
* Avoid unrestricted administrative access.
* Review firewall rules regularly.
* Remove unused rules.

### 🖆 Keep Backend Resources Private

* Avoid assigning external IP addresses to database VMs.
* Use private database connectivity.
* Expose applications through controlled entry points.
* Restrict database access to approved application networks.
* Use secure authentication and encrypted connections.

### 🖆 Plan IP Address Allocation

Maintain a documented IP addressing plan.

Consider:

* Development, staging, and production networks.
* Multiple regions.
* VPN and on-premises network ranges.
* Future subnet expansion.
* Shared VPC architecture.
* Private service connectivity requirements.

Avoid overlapping address ranges because they can complicate routing and hybrid connectivity.

### 🖆 Use Centralized Network Logging

Enable appropriate logging and monitoring for important network resources.

Review:

* VPC Flow Logs.
* Firewall rule activity.
* Cloud NAT metrics.
* Connectivity test results.
* Network performance indicators.

Apply retention and access policies appropriate to your operational requirements.

### 🖆 Separate Environments

Use separate networks or carefully controlled network segments for development, staging, and production.

Do not rely solely on naming conventions to enforce environment isolation.

### 🖆 Protect Administrative Access

Use controlled administrative access mechanisms such as IAP where appropriate.

Avoid opening SSH or RDP to `0.0.0.0/0`.

Use dedicated administrative identities, strong authentication, and auditable access procedures.

# 🗁 Clean Up Resources

Delete resources only after confirming that they are not used by other workloads.

Delete Cloud NAT:

```bash
gcloud compute routers nats delete production-nat \
  --router=production-router \
  --region=asia-south1
```

Delete Cloud Router:

```bash
gcloud compute routers delete production-router \
  --region=asia-south1
```

Delete firewall rules created for this example:

```bash
gcloud compute firewall-rules delete allow-app-to-postgres
gcloud compute firewall-rules delete allow-admin-ssh
gcloud compute firewall-rules delete allow-web-traffic
```

Delete example VM instances before deleting their subnets:

```bash
gcloud compute instances delete app-server \
  --zone=asia-south1-a

gcloud compute instances delete database-server \
  --zone=asia-south1-a
```

Delete the subnets:

```bash
gcloud compute networks subnets delete private-app-subnet \
  --region=asia-south1

gcloud compute networks subnets delete private-db-subnet \
  --region=asia-south1

gcloud compute networks subnets delete public-subnet \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete production-vpc
```

If a resource is still in use, Google Cloud may reject its deletion. Remove dependent resources first and verify that shared resources are not affected.

# 🗁 Production Readiness Checklist

* [ ] Custom VPC network created.
* [ ] IP addressing plan documented.
* [ ] Subnets created in the correct regions.
* [ ] CIDR ranges checked for overlap.
* [ ] Private Google Access enabled where required.
* [ ] Firewall rules follow least-privilege principles.
* [ ] Administrative access is restricted.
* [ ] Private workloads do not have unnecessary external IP addresses.
* [ ] Cloud NAT configured for required outbound traffic.
* [ ] Routes reviewed and validated.
* [ ] Private application-to-database connectivity tested.
* [ ] DNS resolution tested.
* [ ] VPC Flow Logs configured where appropriate.
* [ ] Connectivity monitoring and troubleshooting procedures documented.
* [ ] Network changes reviewed and recorded.

# 🗁 Official Documentation

* Google Cloud VPC overview: <https://cloud.google.com/vpc/docs/overview>
* VPC networks: <https://cloud.google.com/vpc/docs/vpc>
* VPC subnets: <https://cloud.google.com/vpc/docs/subnets>
* Firewall rules: <https://cloud.google.com/firewall/docs/firewalls>
* Routes: <https://cloud.google.com/vpc/docs/routes>
* Cloud NAT: <https://cloud.google.com/nat/docs/overview>
* Cloud Router: <https://cloud.google.com/network-connectivity/docs/router>
* Private Google Access: <https://cloud.google.com/vpc/docs/private-google-access>
* VPC Flow Logs: <https://cloud.google.com/vpc/docs/flow-logs>
* Connectivity Tests: <https://cloud.google.com/network-intelligence-center/docs/connectivity-tests>
* Cloud Run VPC connectivity: <https://cloud.google.com/run/docs/configuring/connecting-vpc>

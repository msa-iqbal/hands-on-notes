# NAT Gateway

A NAT Gateway is a managed networking service that allows resources in private networks to establish outbound connections to external networks without requiring each resource to have its own public IP address.

Cloud NAT gateways are commonly used by private virtual machines, application servers, container workloads, and other cloud resources that need internet access for software updates, external APIs, package repositories, and other services.

Instead of deploying and maintaining a NAT virtual machine, organizations can use a managed NAT service provided by their cloud platform.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of a NAT Gateway.
* Explain how private workloads access the internet through NAT.
* Understand NAT Gateway architecture.
* Configure routing for outbound connectivity.
* Compare NAT Gateway implementations across AWS, Azure, and Google Cloud.
* Understand NAT scaling, availability, and address allocation.
* Monitor NAT Gateway traffic and costs.
* Troubleshoot NAT connectivity problems.
* Design secure and highly available outbound connectivity.

# 🗁 What Is a NAT Gateway?

A NAT Gateway is a managed service that performs network address translation for workloads that need outbound connectivity.

A typical cloud architecture contains:

* A public network or internet gateway.
* Private subnets containing application workloads.
* A NAT Gateway.
* Route tables that direct outbound traffic through the NAT service.

Example:

```text
Private Application VM
10.0.2.10
       |
       v
Private Subnet
10.0.2.0/24
       |
       v
NAT Gateway
       |
       v
Internet Gateway
       |
       v
Public Internet
```

The private VM sends traffic to an external destination. The NAT Gateway translates the source address and forwards the traffic through the appropriate internet connectivity path.

The external destination sees the NAT service's public address rather than the private VM's address.

# 🗁 Why Use a NAT Gateway?

A NAT Gateway provides several operational and architectural benefits.

**No public IP required on private workloads**

Private instances can access external services without assigning each instance a public IP address.

**Managed infrastructure**

The cloud provider operates the underlying NAT infrastructure, reducing the need to maintain a custom NAT virtual machine.

**Centralized outbound connectivity**

Multiple private workloads can share a controlled outbound path.

**Scalability**

Managed NAT services can support substantial connection and traffic volumes, subject to provider-specific limits and configuration.

**Operational simplicity**

Organizations can monitor and manage outbound connectivity through cloud networking services.

**Consistent public egress identity**

A configured NAT public IP address can provide a predictable source address for external services that use IP allowlists.

A NAT Gateway does not automatically provide application-layer filtering or comprehensive threat protection. Use suitable firewall and security services for those requirements.

# 🗁 NAT Gateway Architecture

A typical architecture separates public and private resources.

```mermaid
flowchart TD
    Internet["Public Internet"]
    IGW["Internet Gateway"]
    NAT["NAT Gateway"]
    Public["Public Subnet"]
    Private["Private Subnet"]
    VM1["Application VM A"]
    VM2["Application VM B"]
    VM3["Application VM C"]

    Internet <--> IGW
    IGW <--> Public
    Public <--> NAT
    NAT <--> Private
    Private --> VM1
    Private --> VM2
    Private --> VM3
```

The diagram represents logical connectivity. Actual routing and NAT placement differ between cloud providers.

# 🗁 Outbound Traffic Flow

Consider a private application VM accessing an external API.

The application VM has:

```text
Private IP: 10.0.2.10
Destination: 198.51.100.20
Port: 443
Protocol: TCP
```

The NAT Gateway translates the source address using its configured public egress address.

```text
Before NAT:

10.0.2.10:51000
        |
        v
198.51.100.20:443
```

```text
After NAT:

203.0.113.10:62000
        |
        v
198.51.100.20:443
```

The external server sends its response to the translated public address and port.

The NAT service associates the response with the original private connection and forwards it to the application VM.

```mermaid
sequenceDiagram
    participant VM as Private VM
    participant NAT as NAT Gateway
    participant Internet as Internet
    participant API as External API

    VM->>NAT: Outbound HTTPS request
    Note over NAT: Translate private source address
    NAT->>Internet: Forward translated packet
    Internet->>API: Deliver request
    API-->>Internet: HTTPS response
    Internet-->>NAT: Return traffic
    Note over NAT: Match connection translation
    NAT-->>VM: Forward response to private address
```

This is stateful outbound connectivity. The return traffic belongs to a connection initiated by the private workload.

# 🗁 Routing Requirements

A NAT Gateway only works when traffic is routed through the correct network path.

A typical private subnet route table contains:

| Destination | Target |
|---|---|
| Private VPC CIDR | Local network |
| 0.0.0.0/0 | NAT Gateway |

The default route sends IPv4 destinations that do not match more specific routes toward the NAT service.

The NAT service must also have an appropriate upstream connectivity path.

For example, in AWS, the NAT Gateway is placed in a public subnet whose route table provides a route to an Internet Gateway.

```mermaid
flowchart TD
    VM["Private VM"]
    PrivateRT["Private Route Table"]
    NAT["NAT Gateway"]
    PublicRT["Public Route Table"]
    IGW["Internet Gateway"]
    Internet["Internet"]

    VM --> PrivateRT
    PrivateRT -->|"0.0.0.0/0"| NAT
    NAT --> PublicRT
    PublicRT -->|"0.0.0.0/0"| IGW
    IGW --> Internet
```

The exact route requirements depend on the provider and NAT service architecture.

# 🗁 AWS NAT Gateway

AWS NAT Gateway provides managed outbound IPv4 connectivity for resources in private subnets.

AWS supports two NAT Gateway types:

* Public NAT Gateway.
* Private NAT Gateway.

**Public NAT Gateway**

A public NAT Gateway allows resources in private subnets to communicate with destinations outside the VPC through an Internet Gateway.

A public NAT Gateway is created in a public subnet and requires an Elastic IP address.

**Private NAT Gateway**

A private NAT Gateway allows communication with other networks through supported private routing paths, such as a transit gateway or virtual private gateway.

It does not provide direct internet connectivity through an Internet Gateway.

# 🗁 AWS NAT Gateway Architecture

```mermaid
flowchart TD
    Internet["Internet"]
    IGW["Internet Gateway"]
    PublicSubnet["Public Subnet"]
    NAT["Public NAT Gateway"]
    PrivateSubnet["Private Subnet"]
    VM["Private EC2 Instance"]

    Internet <--> IGW
    IGW <--> PublicSubnet
    PublicSubnet --> NAT
    NAT --> PrivateSubnet
    PrivateSubnet --> VM
```

# 🗁 Create an AWS NAT Gateway

First, identify the VPC and public subnet.

```bash
aws ec2 describe-vpcs
```

```bash
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=vpc-xxxxxxxx"
```

Allocate an Elastic IP address:

```bash
aws ec2 allocate-address \
  --domain vpc
```

Create a public NAT Gateway:

```bash
aws ec2 create-nat-gateway \
  --subnet-id subnet-xxxxxxxx \
  --allocation-id eipalloc-xxxxxxxx
```

Check its status:

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-xxxxxxxx
```

Wait until the NAT Gateway reaches the available state before relying on it for workload connectivity.

# 🗁 Configure an AWS Private Route Table

Create or update a route in the private subnet route table:

```bash
aws ec2 create-route \
  --route-table-id rtb-xxxxxxxx \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id nat-xxxxxxxx
```

Verify routes:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-xxxxxxxx
```

The public subnet containing the public NAT Gateway needs a route to the Internet Gateway.

Example:

```text
Destination: 0.0.0.0/0
Target: igw-xxxxxxxx
```

# 🗁 AWS NAT Gateway Availability

AWS NAT Gateways are zonal resources.

For resilient architectures, deploy NAT Gateways in multiple Availability Zones and configure private subnets to use a NAT Gateway in the same Availability Zone.

```mermaid
flowchart TD
    VPC["AWS VPC"]
    AZA["Availability Zone A"]
    AZB["Availability Zone B"]
    NAT_A["NAT Gateway A"]
    NAT_B["NAT Gateway B"]
    APP_A["Private Application A"]
    APP_B["Private Application B"]
    IGW["Internet Gateway"]
    Internet["Internet"]

    VPC --> AZA
    VPC --> AZB
    AZA --> APP_A
    AZA --> NAT_A
    AZB --> APP_B
    AZB --> NAT_B
    APP_A --> NAT_A
    APP_B --> NAT_B
    NAT_A --> IGW
    NAT_B --> IGW
    IGW --> Internet
```

Benefits include:

* Reduced dependency on a single Availability Zone.
* Better availability during zonal failures.
* Reduced cross-zone NAT traffic.
* Independent scaling and cost visibility.

Cross-zone designs are possible, but they introduce additional routing and availability considerations.

# 🗁 AWS NAT Gateway Monitoring

CloudWatch provides NAT Gateway metrics.

Useful metrics include:

* `BytesInFromSource`
* `BytesOutToDestination`
* `BytesInFromDestination`
* `BytesOutToSource`
* `ConnectionAttemptCount`
* `ConnectionEstablishedCount`
* `ErrorPortAllocation`
* `PacketsDropCount`

Metric availability and dimensions should be checked against the current AWS documentation.

Investigate port allocation errors when applications experience intermittent outbound connection failures.

# 🗁 Azure NAT Gateway

Azure NAT Gateway provides managed outbound internet connectivity for resources in supported virtual network subnets.

Azure NAT Gateway is associated with one or more subnets and uses public IP addresses or a public IP prefix for outbound translation.

Important characteristics:

* Subnet-level association.
* Managed source NAT.
* Public IP address or prefix support.
* Automatic return traffic handling.
* No need to maintain a dedicated NAT virtual machine.
* Integration with Azure Virtual Network routing.

Azure NAT Gateway is primarily an outbound connectivity service. It does not provide general unsolicited inbound connectivity.

# 🗁 Azure NAT Gateway Architecture

```mermaid
flowchart TD
    Internet["Public Internet"]
    NAT["Azure NAT Gateway"]
    VNet["Azure Virtual Network"]
    Subnet["Private Application Subnet"]
    VM1["Application VM A"]
    VM2["Application VM B"]

    Internet <--> NAT
    NAT <--> Subnet
    Subnet --> VM1
    Subnet --> VM2
    Subnet --> VNet
```

The diagram illustrates the logical relationship. Actual packet forwarding depends on the effective Azure subnet routes and NAT configuration.

# 🗁 Create an Azure NAT Gateway

Create a NAT Gateway:

```bash
az network nat gateway create \
  --resource-group rg-network \
  --name app-nat-gateway \
  --location eastus \
  --idle-timeout 10
```

Create a public IP address:

```bash
az network public-ip create \
  --resource-group rg-network \
  --name nat-public-ip \
  --sku Standard \
  --allocation-method Static
```

Associate the public IP with the NAT Gateway:

```bash
az network nat gateway update \
  --resource-group rg-network \
  --name app-nat-gateway \
  --public-ip-addresses nat-public-ip
```

Associate the NAT Gateway with a subnet:

```bash
az network vnet subnet update \
  --resource-group rg-network \
  --vnet-name production-vnet \
  --name application-subnet \
  --nat-gateway app-nat-gateway
```

Inspect the NAT Gateway:

```bash
az network nat gateway show \
  --resource-group rg-network \
  --name app-nat-gateway
```

Verify subnet association:

```bash
az network vnet subnet show \
  --resource-group rg-network \
  --vnet-name production-vnet \
  --name application-subnet
```

# 🗁 Azure NAT Gateway Considerations

* NAT Gateway is associated with subnets rather than individual virtual machines.
* Public IP resources or prefixes provide outbound translation addresses.
* NAT Gateway supports automatic return traffic for established outbound connections.
* Network Security Groups continue to control applicable traffic.
* User-defined routes can change the effective outbound traffic path.
* NAT Gateway does not replace Azure Firewall when centralized application-level inspection is required.
* Public IP allocation and NAT processing should be included in cost estimates.

# 🗁 Google Cloud NAT

Google Cloud NAT provides managed network address translation for eligible resources in a VPC network.

Cloud NAT supports outbound connectivity for resources that do not have external IP addresses.

It is configured through Cloud Router.

An important distinction:

Cloud Router exchanges routing information with other networks using supported routing protocols. It does not forward application packets like a conventional router.

Cloud NAT performs the address translation.

# 🗁 Google Cloud NAT Architecture

```mermaid
flowchart TD
    VM["Private Compute Engine VM"]
    VPC["VPC Network"]
    NAT["Cloud NAT"]
    Router["Cloud Router"]
    Internet["Public Internet"]
    API["External API"]

    VM --> VPC
    VPC --> NAT
    Router -. "NAT configuration" .-> NAT
    NAT --> Internet
    Internet --> API
    API --> Internet
    Internet --> NAT
    NAT --> VM
```

Cloud NAT is a distributed managed service rather than a customer-managed VM placed in a subnet.

# 🗁 Create Google Cloud NAT

Create a Cloud Router:

```bash
gcloud compute routers create app-router \
  --network=production-vpc \
  --region=us-central1
```

Create a NAT configuration:

```bash
gcloud compute routers nats create app-nat \
  --router=app-router \
  --region=us-central1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

Inspect the NAT configuration:

```bash
gcloud compute routers nats describe app-nat \
  --router=app-router \
  --region=us-central1
```

List Cloud Routers:

```bash
gcloud compute routers list \
  --regions=us-central1
```

# 🗁 Google Cloud NAT Configuration

Cloud NAT can use automatic or manually allocated external addresses.

Important configuration options include:

* Subnet ranges covered by NAT.
* NAT IP allocation method.
* Minimum and maximum port allocation settings where supported.
* Endpoint-independent mapping behavior.
* NAT logging configuration.
* Timeouts for supported connection types.

Cloud NAT is regional. Its coverage and behavior depend on the configured subnet ranges and NAT settings.

For internet access, private workloads also need an appropriate route to the default internet destination. Firewall policies must permit the required traffic.

# 🗁 NAT Gateway Comparison

| Feature | AWS NAT Gateway | Azure NAT Gateway | Google Cloud NAT |
|---|---|---|---|
| Provider | AWS | Microsoft Azure | Google Cloud |
| Scope | Availability Zone | Regional service associated with subnets | Regional |
| Main use | Outbound IPv4 connectivity | Outbound internet connectivity | Outbound connectivity |
| Configuration | VPC subnet and route table | VNet subnet association | Cloud Router NAT configuration |
| Public IP support | Elastic IP for public NAT | Public IP or prefix | Automatic or manual NAT IP allocation |
| Private workloads | Supported | Supported | Supported |
| General inbound publishing | Not provided by outbound NAT | Not provided by outbound NAT | Not provided by outbound NAT |

Provider capabilities and limits can change. Always verify current service documentation for production architecture decisions.

# 🗁 NAT Gateway vs NAT Instance

A NAT Gateway is a managed service, while a NAT instance is a virtual machine configured to perform NAT.

| Feature | NAT Gateway | NAT Instance |
|---|---|---|
| Management | Cloud managed | Customer managed |
| Operating system | Not customer managed | Customer managed |
| Patching | Provider managed | Customer managed |
| Scaling | Managed within service limits | Depends on instance capacity |
| High availability | Service-specific managed architecture | Requires customer design |
| Custom software | Limited to service features | Full OS-level customization |
| Operational overhead | Lower | Higher |
| Traffic inspection | Requires complementary services | Can be customized with network software |

NAT instances may still be useful when custom network functions or packet-processing behavior is required.

For standard cloud outbound connectivity, managed NAT services generally reduce operational overhead.

# 🗁 NAT Gateway and Firewall Integration

A NAT Gateway handles address translation. A firewall controls which traffic is permitted.

These are separate responsibilities.

Example architecture:

```mermaid
flowchart TD
    App["Private Application"]
    Route["Private Route Table"]
    Firewall["Egress Firewall"]
    NAT["NAT Gateway"]
    Internet["Internet"]

    App --> Route
    Route --> Firewall
    Firewall -->|"Approved Traffic"| NAT
    NAT --> Internet
```

Depending on the provider and architecture, firewall inspection may occur before or after translation.

A centralized design should account for:

* Routing symmetry.
* Firewall state tracking.
* Source and destination address visibility.
* Return traffic paths.
* NAT translation behavior.
* Failure handling.

# 🗁 NAT Gateway and Private Service Connectivity

A NAT Gateway is not always the best route for cloud service access.

When supported, private service connectivity can provide a more direct private path.

Examples:

* AWS VPC endpoints.
* Azure Private Link.
* Google Cloud Private Service Connect.

Private connectivity can reduce public exposure and avoid routing certain service traffic through internet NAT.

However, endpoint DNS, routing, access policies, and service-side public access settings must be configured correctly.

# 🗁 NAT Gateway Scaling

NAT capacity depends on the cloud provider's service design and configured address resources.

Important scaling factors include:

* Concurrent connections.
* Connections per destination.
* Source port allocation.
* Number of public NAT addresses.
* Throughput.
* Packet rate.
* Idle connection timeouts.
* Regional and service quotas.

Applications with large numbers of short-lived outbound connections can generate substantial NAT connection-tracking demand.

Potential optimization strategies:

* Reuse HTTP connections.
* Use connection pooling.
* Avoid unnecessary connection creation.
* Increase NAT address capacity where supported.
* Distribute workloads across appropriate NAT resources.
* Monitor connection and port allocation metrics.
* Use private endpoints for supported services.

# 🗁 NAT Gateway Security Best Practices

* Keep application workloads in private subnets when public addressing is unnecessary.
* Restrict outbound destinations for sensitive workloads.
* Use firewall services for traffic inspection.
* Avoid relying on NAT as the only security control.
* Use private service endpoints when appropriate.
* Monitor unusual outbound traffic.
* Protect NAT configuration through IAM and administrative access controls.
* Review public egress IP allocations.
* Use redundant NAT paths for critical workloads.
* Monitor connection and port utilization.
* Keep network routing and firewall policies documented.

# 🗁 NAT Gateway Cost Management

Managed NAT services can generate costs from multiple sources.

Common cost components include:

* NAT Gateway resource or processing charges.
* Public IP address charges.
* Data processing charges.
* Internet data transfer.
* Cross-zone or cross-region traffic.
* Firewall inspection charges when integrated with a firewall service.

Cost optimization strategies:

* Avoid unnecessary cross-zone traffic.
* Use private service connectivity where suitable.
* Monitor outbound data volume.
* Reuse connections.
* Remove unused NAT resources and public IP allocations.
* Select an appropriate number of NAT gateways based on availability and traffic requirements.
* Review provider-specific pricing and regional differences.

Do not assume that a single NAT Gateway is always the cheapest design. Compare the cost of centralized egress against zonal resilience, data processing, and cross-zone transfer requirements.

# 🗁 NAT Gateway Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Private VM cannot access internet | Missing default route | Inspect subnet route table |
| NAT Gateway unavailable | Provisioning or configuration problem | Inspect resource status |
| Internet traffic fails | Missing upstream internet route | Inspect NAT subnet or provider routing |
| Connections fail intermittently | Port or connection capacity issue | Inspect NAT metrics |
| DNS lookup fails | DNS policy or resolver connectivity issue | Test DNS separately |
| Application cannot reach external API | Egress firewall blocks destination | Review firewall policies |
| Unexpected source IP | Different NAT address or egress path | Inspect public egress IP |
| High NAT costs | Excessive processing or data transfer | Analyze network metrics |

**Linux connectivity checks**

Inspect routes:

```bash
ip route
```

Test an external IP:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
dig example.com
```

Test HTTPS:

```bash
curl -I https://example.com
```

Inspect active connections:

```bash
ss -s
```

Inspect the public egress address using a trusted external IP-check service:

```bash
curl https://checkip.amazonaws.com
```

The returned address should correspond to the expected egress path, subject to any additional proxies or network translation layers.

# 🗁 Practical Lab: Deploy a NAT Gateway

**Scenario**

Deploy private application instances that require outbound internet access but should not have public IP addresses.

Architecture:

```text
VPC: 10.20.0.0/16

Public Subnet:
10.20.1.0/24

Private Subnet:
10.20.2.0/24

NAT Gateway:
Public egress address

Application VM:
10.20.2.10
```

**Step 1: Create a virtual network**

Create a VPC or equivalent virtual network.

**Step 2: Create public and private subnets**

Configure one public subnet for the NAT service where required and one private subnet for application workloads.

**Step 3: Create an Internet Gateway**

For AWS, attach an Internet Gateway to the VPC.

**Step 4: Create a NAT Gateway**

Deploy the NAT Gateway using the provider's recommended configuration.

**Step 5: Configure public routing**

Ensure the public subnet has an appropriate route to the Internet Gateway.

**Step 6: Configure private routing**

Add the default route to the NAT Gateway or configure the provider's equivalent subnet-level outbound connectivity.

**Step 7: Deploy a private VM**

Create a VM in the private subnet without a public IP address.

**Step 8: Test outbound connectivity**

Run:

```bash
curl -I https://example.com
```

Check the public egress address:

```bash
curl https://checkip.amazonaws.com
```

**Step 9: Verify inbound restrictions**

Attempt to connect directly to the private VM from an external network.

The private workload should not be directly reachable through the NAT Gateway's outbound configuration.

**Step 10: Enable monitoring**

Inspect the provider's NAT metrics and logs.

Verify that traffic volume and connection activity increase when the VM accesses external services.

# 🗁 Practical Design Exercise

Design a highly available outbound network for a production application.

Requirements:

* Two Availability Zones or equivalent failure domains.
* Private application subnets.
* Managed NAT connectivity.
* Centralized egress monitoring.
* Restricted outbound access.
* Private connectivity to supported cloud services.
* Resilience against a single-zone failure.

Draw the architecture using Mermaid:

```mermaid
flowchart TD
    VPC["Production Network"]
    AZ1["Failure Domain A"]
    AZ2["Failure Domain B"]
    APP1["Private Application A"]
    APP2["Private Application B"]
    NAT1["NAT Gateway A"]
    NAT2["NAT Gateway B"]
    FW["Central Egress Firewall"]
    Internet["Internet"]
    PrivateSvc["Private Cloud Services"]

    VPC --> AZ1
    VPC --> AZ2
    AZ1 --> APP1
    AZ2 --> APP2
    APP1 --> NAT1
    APP2 --> NAT2
    NAT1 --> FW
    NAT2 --> FW
    FW --> Internet
    APP1 --> PrivateSvc
    APP2 --> PrivateSvc
```

Evaluate:

* Whether each failure domain has independent outbound connectivity.
* Whether traffic is routed through the intended firewall.
* Whether return traffic follows a valid path.
* Whether NAT address capacity is sufficient.
* Whether monitoring can identify failed connections.
* Whether private service traffic avoids unnecessary internet routing.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is a NAT Gateway?
2. Why do private workloads use NAT Gateways?
3. How does a NAT Gateway translate outbound traffic?
4. Why does a NAT Gateway need correct routing?
5. How does AWS public NAT differ from private NAT?
6. How is an Azure NAT Gateway associated with a subnet?
7. What is the relationship between Cloud NAT and Cloud Router?
8. Why is Cloud Router not equivalent to a packet-forwarding router?
9. What is the difference between a NAT Gateway and a NAT instance?
10. Why should critical workloads use redundant NAT connectivity?
11. What causes NAT port exhaustion?
12. How can private service connectivity reduce NAT traffic?
13. Why is NAT not a replacement for a firewall?
14. Which metrics help diagnose NAT connectivity problems?
15. What factors contribute to NAT Gateway costs?

**Practical Exercises**

1. Create an AWS public NAT Gateway.
2. Configure a private subnet default route through NAT.
3. Deploy an Azure NAT Gateway.
4. Associate an Azure NAT Gateway with an application subnet.
5. Create a Google Cloud Router and Cloud NAT configuration.
6. Test outbound connectivity from a private VM.
7. Identify the public egress IP address.
8. Inspect NAT traffic metrics.
9. Troubleshoot a missing default route.
10. Design a multi-zone NAT architecture.

# 🗁 Summary

A NAT Gateway provides managed outbound connectivity for private cloud resources by translating private source addresses into externally routable addresses.

AWS, Azure, and Google Cloud provide managed NAT services with different deployment models, configuration requirements, and availability characteristics.

A reliable NAT architecture requires correct routing, appropriate address capacity, firewall integration, monitoring, and cost management.

For production environments, NAT Gateway design should account for availability zones, traffic volume, connection limits, private service connectivity, and centralized security requirements.

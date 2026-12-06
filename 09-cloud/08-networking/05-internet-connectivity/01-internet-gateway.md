# Internet Gateway

An Internet Gateway is a networking component that enables communication between a cloud network and the public internet.

It provides an internet connectivity path for eligible resources in a virtual network. Depending on the cloud provider, this may involve attaching a gateway to a virtual network, configuring routes, assigning public IP addresses, and applying appropriate security policies.

Internet gateways are fundamental to public-facing cloud architectures. They enable services such as web applications, public APIs, internet-facing load balancers, and other externally accessible workloads.

Understanding Internet Gateways is essential for designing secure public connectivity and controlling how cloud resources communicate with external networks.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Internet Gateway concepts.
* Explain how internet traffic enters and leaves cloud networks.
* Understand public IPv4 and IPv6 connectivity.
* Configure internet gateway routes.
* Distinguish Internet Gateways from NAT Gateways.
* Understand inbound and outbound traffic flows.
* Compare internet connectivity across AWS, Azure, and Google Cloud.
* Troubleshoot common internet connectivity problems.
* Apply security best practices to internet-facing workloads.

# 🗁 What Is an Internet Gateway?

An Internet Gateway is a cloud networking component that provides a connection between a virtual network and the public internet.

It acts as a network-level connectivity mechanism for eligible resources.

A typical internet connectivity architecture contains:

* Virtual Private Cloud (VPC) or Virtual Network (VNet).
* Public subnets or internet-facing network segments.
* Internet Gateway or provider-equivalent service.
* Public IP addresses or public frontends.
* Route tables.
* Firewall and security policies.

Example:

```text id="nrb0ak"
VPC: 10.0.0.0/16

Public Subnet: 10.0.1.0/24

Internet Gateway: igw-example

Route:
0.0.0.0/0 → Internet Gateway
```

A route to an Internet Gateway creates a potential path to the internet. A resource also needs suitable public addressing and permitted security configuration to communicate directly with internet hosts.

# 🗁 How an Internet Gateway Works

When an eligible resource sends traffic to an external destination, the networking platform evaluates the applicable route table.

If the selected route points to an Internet Gateway, traffic can use that gateway to reach the public internet.

For inbound traffic, the internet-facing destination must have a publicly reachable address or frontend, and the relevant routing and security policies must permit the connection.

```mermaid id="qj2c6a"
flowchart TD
    Client["Internet Client"] --> Internet["Public Internet"]
    Internet --> IGW["Internet Gateway"]
    IGW --> RT["Route Table"]
    RT --> Subnet["Public Subnet"]
    Subnet --> Instance["Public Workload"]
    Instance --> Response["Response Traffic"]
    Response --> IGW
    IGW --> Internet
```

The Internet Gateway provides connectivity, but it does not replace security groups, network ACLs, firewalls, or application-level authentication.

# 🗁 Internet Gateway Components

**Virtual Network**

The VPC or VNet provides the private network boundary in which cloud resources communicate.

**Internet Gateway**

The gateway provides the internet connectivity mechanism.

**Route Table**

Routes direct internet-bound traffic toward the gateway.

**Public IP Address**

A public IP address or public frontend provides an externally reachable destination.

**Firewall Rules**

Security groups, network security groups, and firewall policies control which traffic is allowed.

**Network Interface**

The workload's network interface connects it to the virtual network.

# 🗁 Public IPv4 Connectivity

For direct public IPv4 communication, a resource typically requires a public IPv4 address or an internet-facing service frontend.

In AWS, an Internet Gateway supports IPv4 communication using public IPv4 addressing and performs the necessary address translation between the instance's private IPv4 address and its associated public IPv4 address.

Example:

```text id="cwnm9c"
Private IPv4: 10.0.1.10
Public IPv4:  203.0.113.10

Route:
0.0.0.0/0 → Internet Gateway
```

The public address in this example belongs to a documentation-only address range.

A public IPv4 address alone is insufficient. The route table, security rules, and workload configuration must also permit communication.

# 🗁 Public IPv6 Connectivity

IPv6 provides globally unique addresses that can be publicly routable without IPv4-style network address translation.

A cloud workload with an assigned IPv6 address can communicate with the internet when:

* The VPC or VNet has IPv6 addressing configured.
* The subnet has an appropriate IPv6 prefix.
* The resource has an IPv6 address.
* An IPv6 default route exists where required.
* Firewall policies permit the traffic.

Example IPv6 default route:

```text id="9df5w3"
Destination: ::/0
Target:      Internet Gateway
```

IPv6 security policies must be configured independently of IPv4 policies.

Do not assume that blocking IPv4 traffic also blocks IPv6 traffic.

# 🗁 Internet Gateway and Route Tables

Route tables determine whether a subnet has an internet connectivity path.

An AWS public subnet commonly has a route table like this:

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | Local | VPC communication |
| `0.0.0.0/0` | Internet Gateway | IPv4 internet connectivity |
| `::/0` | Internet Gateway | IPv6 internet connectivity |

The default route directs packets for destinations outside the VPC through the Internet Gateway.

A private subnet generally does not use the Internet Gateway as its direct default route. It may use a NAT Gateway or another controlled egress service instead.

```mermaid id="qgv1pf"
flowchart TD
    Internet["Internet"]
    IGW["Internet Gateway"]
    PublicRT["Public Route Table"]
    PrivateRT["Private Route Table"]
    Public["Public Subnet"]
    Private["Private Subnet"]
    NAT["NAT Gateway"]

    Internet --> IGW
    IGW --> PublicRT
    PublicRT --> Public
    PrivateRT --> NAT
    NAT --> IGW
```

# 🗁 Inbound Internet Traffic

Inbound internet traffic originates from an external client and targets an internet-facing cloud resource.

Example: a user opens a web application.

```mermaid id="17jvpo"
sequenceDiagram
    participant User as Internet Client
    participant IGW as Internet Gateway
    participant LB as Public Load Balancer
    participant App as Application Backend

    User->>IGW: HTTPS Request
    IGW->>LB: Forward Public Traffic
    LB->>App: Forward Backend Request
    App-->>LB: Application Response
    LB-->>IGW: HTTPS Response
    IGW-->>User: Return Response
```

Inbound connectivity requires:

* A publicly reachable IP address or frontend.
* A valid network route.
* Appropriate firewall permissions.
* An active listening service.
* Valid application and TLS configuration where applicable.

# 🗁 Outbound Internet Traffic

Outbound traffic originates from a cloud workload and targets an external destination.

For example, a public web server may download software updates from an external repository.

```mermaid id="a8v3nu"
sequenceDiagram
    participant VM as Cloud VM
    participant RT as Route Table
    participant IGW as Internet Gateway
    participant Web as External Server

    VM->>RT: Send Packet
    RT->>IGW: Match Default Route
    IGW->>Web: Forward Traffic
    Web-->>IGW: Response
    IGW-->>VM: Return Traffic
```

For direct IPv4 connectivity through an AWS Internet Gateway, the instance requires a public IPv4 address or Elastic IP association.

A private instance without a public IPv4 address generally needs a NAT Gateway or another supported egress mechanism to access public IPv4 destinations.

# 🗁 Internet Gateway vs NAT Gateway

Internet Gateways and NAT Gateways serve different networking purposes.

| Feature | Internet Gateway | NAT Gateway |
|---|---|---|
| Primary purpose | Connect eligible resources to the internet | Provide outbound internet connectivity for private resources |
| Public IP requirement | Public IPv4 or suitable IPv6 addressing for direct access | Public NAT Gateway uses an Elastic IP for IPv4 internet egress |
| Inbound connectivity | Supports internet-facing communication when configured | Does not provide general unsolicited inbound connectivity |
| Outbound connectivity | Direct connectivity for eligible public resources | Outbound connectivity for private IPv4 resources |
| Common placement | Attached to VPC | Deployed in a subnet |
| Typical use | Public web frontend | Private application egress |

Architecture:

```mermaid id="g59h7q"
flowchart TD
    Internet["Internet"]
    IGW["Internet Gateway"]
    Public["Public Subnet"]
    NAT["NAT Gateway"]
    Private["Private Subnet"]

    Internet <--> IGW
    IGW <--> Public
    Private --> NAT
    NAT --> IGW
```

The Internet Gateway provides the internet connection for the VPC. The NAT Gateway provides address translation and stateful outbound connectivity for private IPv4 workloads.

# 🗁 AWS Internet Gateway

AWS provides Internet Gateways as VPC-level components.

An Internet Gateway must be attached to a VPC before it can be used by resources in that VPC.

Important characteristics:

* Supports internet connectivity for eligible IPv4 resources.
* Supports IPv6 internet connectivity when configured.
* Provides the gateway target used by VPC route tables.
* Performs IPv4 address translation for resources with public IPv4 associations.
* Is horizontally scaled and managed by AWS.
* Does not require customer-managed gateway instances.

**Create an Internet Gateway**

```bash id="b9pm4s"
aws ec2 create-internet-gateway
```

**Attach it to a VPC**

```bash id="jsd9bq"
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-xxxxxxxx \
  --vpc-id vpc-xxxxxxxx
```

**Create a default IPv4 route**

```bash id="c2hd7f"
aws ec2 create-route \
  --route-table-id rtb-xxxxxxxx \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-xxxxxxxx
```

**Inspect Internet Gateways**

```bash id="r8gvvp"
aws ec2 describe-internet-gateways
```

**Inspect VPC route tables**

```bash id="hm0cxs"
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Detach an Internet Gateway**

```bash id="1u8p3n"
aws ec2 detach-internet-gateway \
  --internet-gateway-id igw-xxxxxxxx \
  --vpc-id vpc-xxxxxxxx
```

An Internet Gateway cannot be detached while dependent VPC resources or configurations prevent the operation.

# 🗁 Azure Internet Connectivity

Azure does not require customers to attach a separate Internet Gateway resource to every VNet.

Azure provides default system routing that can direct traffic toward the internet when no more specific route overrides it.

Internet connectivity depends on the resource's addressing, routing, network policies, and applicable platform configuration.

Common Azure internet-facing components include:

* Public IP addresses.
* Azure Load Balancer.
* Azure Application Gateway.
* Azure Front Door.
* Azure Firewall.
* NAT Gateway.

An Azure VM with a public IP address can receive internet traffic when its network security rules and other relevant controls permit it.

Create a public IP address:

```bash id="p8a4uy"
az network public-ip create \
  --resource-group rg-network \
  --name web-public-ip \
  --sku Standard \
  --allocation-method Static
```

Inspect the public IP:

```bash id="c8g4u9"
az network public-ip show \
  --resource-group rg-network \
  --name web-public-ip \
  --output table
```

Azure NAT Gateway is a separate service for outbound internet connectivity. A public IP on a NAT Gateway does not make private virtual machines directly reachable for unsolicited inbound connections.

# 🗁 Google Cloud Internet Connectivity

Google Cloud uses a special next-hop target called `default-internet-gateway` for internet-bound routes.

A common default route is:

```text id="n95l7k"
Destination: 0.0.0.0/0
Next Hop:   default-internet-gateway
```

A VM generally needs an external IP address for direct IPv4 internet connectivity through this route.

A VM without an external IP address can use Cloud NAT for outbound IPv4 connectivity.

Create a default internet route if an appropriate route does not already exist:

```bash id="dyqf5x"
gcloud compute routes create default-internet-route \
  --network=production-vpc \
  --destination-range=0.0.0.0/0 \
  --next-hop-gateway=default-internet-gateway \
  --priority=1000
```

List routes:

```bash id="5r5kjm"
gcloud compute routes list \
  --filter="network:production-vpc"
```

Inspect a route:

```bash id="a4m8uk"
gcloud compute routes describe default-internet-route
```

Google Cloud firewall rules must also permit the intended traffic.

# 🗁 Internet Gateway Security

Internet-facing workloads are exposed to traffic from external networks. Security controls must be designed carefully.

**Restrict inbound ports**

Only allow required application ports.

Example:

```text id="0g7cyg"
TCP 443: Allow
TCP 80:  Allow only if redirecting to HTTPS
TCP 22:  Restrict to approved administrative sources
TCP 3389: Restrict to approved administrative sources
```

**Use least-privilege firewall policies**

Avoid unrestricted inbound rules unless the application genuinely requires public access.

**Prefer load balancers**

Use public load balancers as controlled entry points rather than assigning public IP addresses to every backend.

**Protect administrative access**

Use managed session services, VPNs, bastion hosts, or restricted administrative networks.

**Enable network monitoring**

Monitor traffic patterns, firewall decisions, and unexpected connection attempts.

**Secure application protocols**

Use HTTPS, modern TLS configurations, and appropriate authentication.

# 🗁 Internet Gateway and High Availability

Internet connectivity is a critical dependency for many cloud applications.

A resilient architecture should avoid relying on a single application instance, availability zone, or manually managed network appliance.

Common design practices include:

* Deploying internet-facing resources across multiple availability zones.
* Using managed public load balancers.
* Maintaining healthy backend capacity.
* Using redundant application instances.
* Monitoring gateway and load-balancer health.
* Designing controlled regional failover.
* Avoiding single-instance firewalls or proxies where high availability is required.

AWS Internet Gateways are managed and horizontally scaled services. High availability planning should focus on the application architecture, subnet placement, gateways, firewalls, and other dependencies rather than treating the Internet Gateway as a single VM.

# 🗁 Internet Gateway Monitoring

Monitoring helps identify connectivity problems, unexpected traffic, and potential security incidents.

Important metrics and signals include:

* Inbound traffic volume.
* Outbound traffic volume.
* Connection counts.
* Firewall denies.
* Load-balancer health.
* Public IP utilization.
* Network latency.
* Packet drops where exposed by the provider.
* Unexpected traffic destinations.

Useful provider tools:

| Provider | Monitoring tools |
|---|---|
| AWS | VPC Flow Logs, CloudWatch, CloudTrail, Network Access Analyzer |
| Azure | Azure Monitor, Network Watcher, Firewall logs |
| Google Cloud | Cloud Monitoring, VPC Flow Logs, Network Intelligence Center |

An Internet Gateway itself may not expose conventional VM-style CPU or memory metrics because it is a provider-managed networking service.

# 🗁 Troubleshooting Internet Connectivity

When a workload cannot access the internet, investigate the complete traffic path.

**Verify the route table**

Check whether a suitable default route exists.

**Verify the gateway**

Confirm that the gateway or equivalent provider service is available and correctly configured.

**Check public addressing**

For direct public IPv4 access, confirm that the resource has a public IP address or an appropriate public frontend.

**Inspect firewall rules**

Check security groups, network ACLs, NSGs, VPC firewall rules, and host firewalls.

**Verify subnet configuration**

Confirm that the workload is attached to the expected subnet and route table.

**Check DNS resolution**

Test whether the hostname resolves to the expected address.

**Test application connectivity**

Use tools such as:

```bash id="h5omw4"
ip route
```

```bash id="tyu0fo"
ping 1.1.1.1
```

```bash id="2gq1op"
curl -I https://example.com
```

```bash id="8n0t3k"
nslookup example.com
```

```bash id="6j6l3z"
traceroute 1.1.1.1
```

On Linux systems, `traceroute` may require installation. Some networks block ICMP or traceroute probes, so interpret their results alongside TCP connectivity tests and provider diagnostics.

# 🗁 Common Internet Gateway Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Instance cannot access internet | Missing default route | Inspect route table |
| Public IP cannot be reached | Firewall blocks inbound traffic | Inspect security policies |
| Instance has private IP only | No direct public IPv4 addressing | Use NAT or an appropriate public frontend |
| DNS name fails | DNS configuration issue | Test DNS resolution |
| IPv6 connectivity fails | Missing IPv6 route or firewall permission | Inspect IPv6 configuration |
| Application is unreachable | Service not listening | Inspect application and host firewall |
| NAT egress fails | Incorrect NAT configuration or route | Inspect NAT and subnet routing |
| Internet traffic uses wrong path | More-specific route or route priority | Inspect effective routes |

# 🗁 Internet Gateway Best Practices

* Expose only resources that require internet access.
* Use public load balancers for internet-facing applications.
* Keep databases and internal services in private subnets.
* Use NAT services for private IPv4 egress.
* Apply least-privilege inbound and outbound firewall rules.
* Restrict administrative access.
* Configure IPv4 and IPv6 policies independently.
* Use HTTPS for public applications.
* Monitor network traffic and security events.
* Deploy internet-facing components across multiple availability zones where supported.
* Use managed gateway services instead of unnecessary self-managed network appliances.
* Document public IP addresses and routing dependencies.
* Review public exposure regularly.
* Automate network configuration using infrastructure as code.

# 🗁 Practical Lab: Configure Internet Connectivity

**Scenario**

Create a cloud network with a public web server and a private application server.

Requirements:

* One VPC.
* One Internet Gateway.
* One public subnet.
* One private subnet.
* One public web server.
* One private application server.
* A public route table.
* A private route table.
* Controlled outbound access for the private workload.

**Step 1: Define the network**

```text id="k5w0at"
VPC: 10.90.0.0/16

Public Subnet:  10.90.1.0/24
Private Subnet: 10.90.2.0/24
```

**Step 2: Create the Internet Gateway**

Create an Internet Gateway and attach it to the VPC.

**Step 3: Configure public routing**

```text id="0g0hqd"
Destination       Target
10.90.0.0/16      Local
0.0.0.0/0         Internet Gateway
```

**Step 4: Configure private routing**

For outbound IPv4 internet access, configure a NAT Gateway in a suitable public subnet.

```text id="t1j5fg"
Destination       Target
10.90.0.0/16      Local
0.0.0.0/0         NAT Gateway
```

**Step 5: Configure security**

* Allow HTTPS traffic to the public web frontend.
* Restrict SSH to approved administrative sources.
* Allow the web tier to reach the private application tier on its required application port.
* Prevent direct public access to the private application server.

**Step 6: Verify connectivity**

Test:

* Public web frontend reachability.
* DNS resolution.
* Private application communication.
* Private server outbound connectivity through NAT.
* Inbound isolation of the private server.
* Firewall policy enforcement.

**Step 7: Draw the final architecture**

```mermaid id="h0kkvg"
flowchart TD
    Internet["Public Internet"] --> IGW["Internet Gateway"]
    IGW --> PublicRT["Public Route Table"]
    PublicRT --> Public["Public Subnet"]
    Public --> Web["Public Web Server"]
    Web --> Private["Private Application Subnet"]
    Private --> App["Private Application Server"]
    Private --> NAT["NAT Gateway"]
    NAT --> IGW
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is an Internet Gateway?
2. What is the purpose of an Internet Gateway in cloud networking?
3. How does an Internet Gateway differ from a NAT Gateway?
4. Why does a public subnet need an internet route?
5. What is required for direct public IPv4 connectivity?
6. How does IPv6 internet connectivity differ from IPv4?
7. Why does a route to an Internet Gateway not automatically make every resource publicly accessible?
8. How does AWS implement Internet Gateways?
9. How does Azure provide internet connectivity without a generic Internet Gateway resource?
10. What is the Google Cloud `default-internet-gateway` next-hop target?
11. Which security controls should protect internet-facing workloads?
12. How can you troubleshoot a workload that cannot reach the internet?

**Practical Exercises**

1. Create an AWS Internet Gateway.
2. Attach an Internet Gateway to a VPC.
3. Configure a public route table.
4. Deploy a public web server.
5. Configure an Azure public IP address.
6. Inspect Google Cloud default internet routes.
7. Compare AWS, Azure, and Google Cloud internet connectivity.
8. Design a private subnet with controlled outbound connectivity.
9. Configure separate IPv4 and IPv6 security policies.
10. Troubleshoot an unreachable public application.

# 🗁 Summary

An Internet Gateway provides the connectivity mechanism between cloud networks and the public internet.

Internet access depends on routing, addressing, firewall policies, and workload configuration. Public IPv4 and IPv6 connectivity have different addressing requirements, and private workloads commonly use NAT or managed egress services instead of direct public addressing.

A secure architecture exposes only necessary public entry points, protects internal workloads, and monitors internet traffic continuously.

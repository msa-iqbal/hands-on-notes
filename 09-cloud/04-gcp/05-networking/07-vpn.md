# Google Cloud VPN

Google Cloud VPN provides secure connectivity between Google Cloud Virtual Private Cloud (VPC) networks and external networks through encrypted IPsec VPN tunnels.

It is commonly used to connect Google Cloud infrastructure with:

* On-premises data centers.
* Corporate office networks.
* Remote cloud environments.
* Other VPC networks.
* Hybrid cloud infrastructure.

Cloud VPN establishes encrypted network connections over the internet, allowing private IP traffic to travel between connected networks.

It is an important component of hybrid cloud architecture because organizations can extend their existing private networks into Google Cloud without exposing internal application traffic directly to the public internet.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand VPN fundamentals.
* Explain how IPsec VPN tunnels work.
* Understand Google Cloud VPN architecture.
* Differentiate HA VPN and Classic VPN.
* Understand Cloud Router integration.
* Explain BGP dynamic routing.
* Understand VPN gateways and tunnels.
* Configure HA VPN connectivity.
* Understand routing and firewall requirements.
* Monitor VPN tunnels.
* Troubleshoot VPN connectivity problems.
* Apply hybrid network security best practices.

# 🗁 What Is a VPN?

VPN stands for Virtual Private Network.

A VPN establishes a protected network connection over an existing network, commonly the public internet.

It uses encryption and authentication to protect traffic between connected networks or devices.

Example:

```mermaid
flowchart LR
    A["On-Premises Network"]
    A --> B["VPN Gateway"]
    B --> C["Encrypted IPsec Tunnel"]
    C --> D["Google Cloud VPN Gateway"]
    D --> E["Google Cloud VPC"]
```

The VPN tunnel allows private network communication between two environments.

# 🗁 Why VPN Is Important

VPN connectivity provides several benefits.

**Secure communication**

IPsec encrypts traffic between VPN endpoints.

**Hybrid cloud connectivity**

Organizations can connect existing infrastructure to Google Cloud.

**Private network access**

Applications can communicate using private IP addresses across connected networks.

**Cost flexibility**

VPN connectivity can be useful when dedicated private connectivity is unnecessary or unavailable.

**Network integration**

Existing corporate routing and security architectures can be extended into Google Cloud.

**Disaster recovery**

VPN tunnels can provide connectivity to backup infrastructure and recovery environments.

# 🗁 VPN Fundamentals

Several networking concepts are important when working with Cloud VPN.

| Concept | Description |
|---|---|
| VPN gateway | Endpoint that establishes VPN connectivity |
| VPN tunnel | Logical encrypted connection between gateways |
| IPsec | Protocol suite used to secure IP traffic |
| IKE | Protocol used to establish and manage IPsec security associations |
| Peer gateway | Remote VPN gateway |
| Shared secret | Secret used for tunnel authentication |
| BGP | Dynamic routing protocol used to exchange network routes |
| Cloud Router | Google Cloud service that manages dynamic routing |
| CIDR | Notation used to represent IP network ranges |

# 🗁 What Is IPsec?

IPsec stands for Internet Protocol Security.

It is a collection of protocols that provide security for IP communications.

IPsec can provide:

* Data encryption.
* Data integrity.
* Peer authentication.
* Protection against replay attacks.
* Secure key management.

Google Cloud VPN uses IPsec to protect traffic between VPN gateways.

# 🗁 IKE Protocol

IKE stands for Internet Key Exchange.

It establishes and manages security associations between VPN endpoints.

Google Cloud VPN supports IKEv1 and IKEv2 according to the selected VPN configuration and peer compatibility.

IKEv2 is generally preferred for modern VPN deployments when supported by both endpoints.

The IKE process negotiates authentication and cryptographic parameters before IPsec traffic protection is established.

# 🗁 VPN Tunnel

A VPN tunnel is a logical encrypted connection between two VPN gateways.

A tunnel typically includes:

* Local VPN gateway.
* Remote VPN gateway.
* Public endpoint addresses.
* IPsec configuration.
* Authentication credentials.
* Encryption parameters.
* Routing configuration.

Example:

```mermaid
flowchart TD
    A["Local Network"]
    A --> B["Local VPN Gateway"]
    B --> C["IPsec VPN Tunnel"]
    C --> D["Remote VPN Gateway"]
    D --> E["Remote Network"]
```

A VPN tunnel can carry traffic between multiple private IP networks when the routing configuration allows it.

# 🗁 Google Cloud VPN

Google Cloud VPN is a managed service that provides IPsec connectivity between Google Cloud VPC networks and external VPN peers.

Google Cloud manages the VPN gateway infrastructure, while administrators configure the gateway, tunnels, routing, and peer connectivity.

Cloud VPN supports two major deployment models:

* HA VPN.
* Classic VPN.

HA VPN is the recommended option for most new deployments.

# 🗁 HA VPN

HA VPN stands for High Availability VPN.

It provides highly available IPsec connectivity between Google Cloud and an external peer gateway.

An HA VPN gateway uses two interfaces, each with its own external IP address.

A typical HA VPN deployment uses two tunnels to provide redundant connectivity.

```mermaid
flowchart TD
    A["Google Cloud VPC"]
    A --> B["HA VPN Gateway"]
    B --> C["Interface 0"]
    B --> D["Interface 1"]
    C --> E["VPN Tunnel 1"]
    D --> F["VPN Tunnel 2"]
    E --> G["Peer VPN Gateway"]
    F --> G
    G --> H["On-Premises Network"]
```

If one tunnel becomes unavailable, routing can use the remaining healthy tunnel when the topology and routing configuration support failover.

# 🗁 HA VPN Features

Important HA VPN capabilities include:

* Redundant VPN interfaces.
* Multiple VPN tunnels.
* Dynamic routing with BGP.
* Cloud Router integration.
* External peer gateway support.
* Site-to-site IPsec connectivity.
* Support for high-availability architectures.

HA VPN availability depends on the complete deployment design, including peer gateway redundancy, tunnel configuration, routing, and physical network diversity.

# 🗁 HA VPN Availability Design

A highly available deployment should avoid relying on a single failure point.

A typical design uses:

* Two Google Cloud VPN gateway interfaces.
* Two VPN tunnels.
* A compatible peer gateway with redundant connectivity.
* BGP sessions for route exchange.
* Independent network paths where possible.

Example:

```mermaid
flowchart LR
    subgraph GCP["Google Cloud"]
        A["VPC Network"]
        B["HA VPN Gateway"]
        A --> B
        B --> C["Tunnel 1"]
        B --> D["Tunnel 2"]
    end

    subgraph OnPrem["On-Premises"]
        E["VPN Gateway 1"]
        F["VPN Gateway 2"]
        E --> G["Corporate Network"]
        F --> G
    end

    C --> E
    D --> F
```

For maximum resilience, the external network should also avoid a single physical gateway, ISP, or power failure point.

# 🗁 Classic VPN

Classic VPN is an older Google Cloud VPN deployment model.

It provides IPsec connectivity between Google Cloud and an external peer gateway.

Classic VPN generally uses a single external IP address and supports static routing or dynamic routing, depending on configuration.

It does not provide the same redundant gateway-interface architecture as HA VPN.

Classic VPN is primarily relevant when maintaining existing deployments or working with older network architectures.

For new deployments, HA VPN is generally preferred.

# 🗁 HA VPN vs Classic VPN

| Feature | HA VPN | Classic VPN |
|---|---|---|
| Architecture | High-availability gateway | Legacy gateway model |
| Gateway interfaces | Two | One |
| External IP addresses | Two | One |
| Routing | Dynamic BGP | Static or dynamic, depending on configuration |
| Redundancy | Designed for redundant tunnels | More limited |
| New deployments | Recommended | Generally not preferred |
| Cloud Router | Required for dynamic BGP routing | Used for dynamic routing |

The exact routing capabilities depend on the selected configuration.

# 🗁 Cloud Router

Cloud Router is a managed Google Cloud service that dynamically exchanges routes using the Border Gateway Protocol (BGP).

It is commonly used with HA VPN.

Cloud Router does not forward application packets. It manages route exchange and communicates routing information between Google Cloud and external networks.

Important responsibilities include:

* Establishing BGP sessions.
* Advertising VPC subnet routes.
* Learning remote network routes.
* Managing dynamic route updates.
* Supporting hybrid network connectivity.

Example:

```mermaid
flowchart TD
    A["Google Cloud VPC"]
    A --> B["Cloud Router"]
    B --> C["BGP Session"]
    C --> D["VPN Tunnel"]
    D --> E["Peer Router"]
    E --> F["Remote Network"]
```

# 🗁 Border Gateway Protocol

BGP stands for Border Gateway Protocol.

It is a routing protocol used to exchange routing information between networks.

Cloud Router uses BGP to exchange routes with an external peer router.

For example:

```text
Google Cloud:
    10.10.0.0/16

On-Premises:
    192.168.10.0/24
```

Through BGP, the Google Cloud network can learn the on-premises route, while the on-premises router can learn the Google Cloud route.

This allows both environments to route traffic through the VPN connection.

# 🗁 Dynamic Routing

Dynamic routing automatically exchanges network routes between connected routers.

When a new route becomes available, BGP can advertise it to the other side.

When a route is withdrawn, the peer can update its routing table.

Benefits include:

* Automatic route exchange.
* Reduced manual route configuration.
* Better support for changing network topologies.
* Route failover.
* Easier hybrid network management.

Dynamic routing is especially useful when multiple subnets or VPN tunnels are involved.

# 🗁 Static Routing

Static routing uses manually configured routes.

Administrators specify the destination network and the next-hop or gateway information.

Example:

```text
Destination:
    192.168.10.0/24

Next Hop:
    VPN Tunnel
```

Static routing can be suitable for smaller or relatively stable network environments.

However, administrators must maintain route information when the network changes.

# 🗁 Static vs Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
|---|---|---|
| Configuration | Manually configured | Automatically exchanged |
| Route updates | Manual | Protocol-based |
| Complexity | Simple for small networks | Requires routing protocol configuration |
| Scalability | Limited for large environments | Better for changing networks |
| Failover | Depends on configured routes and design | Can react to routing changes |
| Common use | Small stable networks | Hybrid and larger networks |

# 🗁 VPN Gateway Components

A Google Cloud VPN deployment includes several important resources.

| Component | Purpose |
|---|---|
| HA VPN gateway | Provides Google Cloud VPN endpoints |
| External VPN gateway | Represents the remote VPN device or service |
| VPN tunnel | Establishes IPsec connectivity |
| Cloud Router | Exchanges routes using BGP |
| BGP peer | Represents the remote routing neighbor |
| VPC network | Hosts Google Cloud resources |
| Firewall rules | Control permitted application traffic |

Understanding these resources makes VPN deployment and troubleshooting easier.

# 🗁 VPN Gateway Interfaces

An HA VPN gateway has two interfaces.

Each interface has an external IP address.

The interfaces are designed to support redundant VPN tunnel connections.

Example:

```text
HA VPN Gateway

Interface 0:
    External IP 1

Interface 1:
    External IP 2
```

A peer gateway must be configured with the appropriate endpoint addresses and compatible tunnel configuration.

# 🗁 External VPN Gateway

An external VPN gateway represents the remote VPN device or service.

It can represent:

* An on-premises VPN appliance.
* A physical firewall.
* A router supporting IPsec.
* Another cloud provider's VPN gateway.

For a remote gateway with multiple interfaces, configure the external gateway representation to match its actual redundancy and interface architecture.

# 🗁 VPN Authentication

VPN peers must authenticate each other before establishing a secure tunnel.

Cloud VPN supports pre-shared-key authentication for IPsec tunnel configuration.

A pre-shared key must:

* Be sufficiently strong.
* Be unique to the tunnel.
* Be stored securely.
* Match on both VPN endpoints.
* Be rotated according to security requirements.

Never store VPN secrets in publicly accessible source code repositories.

# 🗁 VPN Encryption

IPsec protects traffic using negotiated cryptographic algorithms.

The supported algorithms and parameters depend on the Cloud VPN service and peer gateway compatibility.

Common cryptographic concepts include:

* Encryption algorithms.
* Integrity algorithms.
* Diffie-Hellman groups.
* IKE security associations.
* IPsec security associations.
* Perfect Forward Secrecy.

For production environments, use modern cryptographic settings supported by both endpoints and follow Google's current interoperability recommendations.

# 🗁 VPN Routing Architecture

Routing determines which traffic travels through the VPN tunnel.

Example network ranges:

```text
Google Cloud VPC:
    10.10.0.0/16

On-Premises:
    192.168.10.0/24
```

Traffic flow:

```mermaid
flowchart LR
    A["Google Cloud VM"]
    A --> B["VPC Route"]
    B --> C["VPN Tunnel"]
    C --> D["On-Premises Router"]
    D --> E["Corporate Server"]
```

For successful communication:

* Google Cloud must have a route to the remote network.
* The remote network must have a route to the Google Cloud network.
* Firewall rules must permit the application traffic.
* IPsec tunnel connectivity must be established.
* The remote gateway must accept and route the advertised prefixes.

# 🗁 Firewall Requirements

A VPN tunnel can be healthy while application traffic is still blocked.

This happens because VPN connectivity and application firewall permissions are separate concerns.

For example:

```text
Source:
    192.168.10.0/24

Destination:
    10.10.0.0/16

Protocol:
    TCP

Port:
    443
```

Google Cloud VPC firewall rules must allow the required traffic.

The remote network must also have appropriate firewall permissions.

Depending on the architecture, the following protocols may be relevant:

* UDP 500 for IKE.
* UDP 4500 for IPsec NAT traversal.
* ESP, IP protocol 50, where applicable.

These are VPN transport requirements, not application firewall rules.

# 🗁 Creating an HA VPN Deployment

The following example illustrates a Google Cloud HA VPN deployment using a Cloud Router and a remote peer gateway.

The example uses:

```text
Project:
    YOUR_PROJECT_ID

Region:
    asia-south1

VPC:
    production-vpc

Google Cloud ASN:
    64514

Remote ASN:
    64515

Remote Network:
    192.168.10.0/24
```

The example assumes that the remote gateway supports compatible IPsec and BGP configuration.

The actual remote gateway IP addresses, BGP addresses, and peer configuration must come from the network administrator.

# 🗁 Step 1: Set the Project

```bash
gcloud config set project YOUR_PROJECT_ID
```

# 🗁 Step 2: Enable Required APIs

```bash
gcloud services enable compute.googleapis.com
```

# 🗁 Step 3: Create a VPC Network

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

# 🗁 Step 4: Create a Subnet

```bash
gcloud compute networks subnets create production-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.0.0/16
```

# 🗁 Step 5: Create a Cloud Router

```bash
gcloud compute routers create production-router \
  --network=production-vpc \
  --region=asia-south1 \
  --asn=64514
```

The ASN is the Autonomous System Number used for BGP.

Choose an ASN that does not conflict with the remote routing architecture.

# 🗁 Step 6: Create an HA VPN Gateway

```bash
gcloud compute vpn-gateways create production-ha-vpn \
  --network=production-vpc \
  --region=asia-south1
```

Inspect the gateway:

```bash
gcloud compute vpn-gateways describe production-ha-vpn \
  --region=asia-south1
```

The gateway receives two external IP addresses, one for each interface.

# 🗁 Step 7: Create an External VPN Gateway

For a remote gateway with two public interfaces:

```bash
gcloud compute external-vpn-gateways create remote-vpn-gateway \
  --interfaces=0=REMOTE_PUBLIC_IP_1,1=REMOTE_PUBLIC_IP_2 \
  --redundancy-type=two-ip-addresses
```

Replace the example values with the actual public addresses of the remote VPN gateway.

The external gateway resource represents the remote peer. It does not create or configure the remote physical VPN device.

# 🗁 Step 8: Create the First VPN Tunnel

```bash
gcloud compute vpn-tunnels create production-tunnel-0 \
  --vpn-gateway=production-ha-vpn \
  --interface=0 \
  --peer-external-gateway=remote-vpn-gateway \
  --peer-external-gateway-interface=0 \
  --router=production-router \
  --ike-version=2 \
  --shared-secret="REPLACE_WITH_SECURE_SECRET" \
  --region=asia-south1
```

Use a secure secret and configure the same value on the remote peer.

# 🗁 Step 9: Create the Second VPN Tunnel

```bash
gcloud compute vpn-tunnels create production-tunnel-1 \
  --vpn-gateway=production-ha-vpn \
  --interface=1 \
  --peer-external-gateway=remote-vpn-gateway \
  --peer-external-gateway-interface=1 \
  --router=production-router \
  --ike-version=2 \
  --shared-secret="REPLACE_WITH_ANOTHER_SECURE_SECRET" \
  --region=asia-south1
```

Each tunnel should use a secure, independently managed secret.

The remote gateway must be configured with matching IPsec parameters.

# 🗁 Step 10: Configure BGP Sessions

Each tunnel requires a BGP session with its corresponding peer configuration.

For this example, the BGP link-local addresses and peer ASNs are placeholders.

First tunnel:

```bash
gcloud compute routers add-interface production-router \
  --interface-name=production-bgp-interface-0 \
  --vpn-tunnel=production-tunnel-0 \
  --ip-address=169.254.10.1 \
  --mask-length=30 \
  --region=asia-south1
```

Add its BGP peer:

```bash
gcloud compute routers add-bgp-peer production-router \
  --peer-name=production-bgp-peer-0 \
  --interface=production-bgp-interface-0 \
  --peer-ip-address=169.254.10.2 \
  --peer-asn=64515 \
  --region=asia-south1
```

Second tunnel:

```bash
gcloud compute routers add-interface production-router \
  --interface-name=production-bgp-interface-1 \
  --vpn-tunnel=production-tunnel-1 \
  --ip-address=169.254.20.1 \
  --mask-length=30 \
  --region=asia-south1
```

Add its BGP peer:

```bash
gcloud compute routers add-bgp-peer production-router \
  --peer-name=production-bgp-peer-1 \
  --interface=production-bgp-interface-1 \
  --peer-ip-address=169.254.20.2 \
  --peer-asn=64515 \
  --region=asia-south1
```

The remote gateway must use the corresponding BGP addresses and establish its own BGP sessions.

The example link-local addresses must be unique within the applicable routing environment and coordinated with the remote network administrator.

# 🗁 Step 11: Inspect VPN Tunnels

```bash
gcloud compute vpn-tunnels list \
  --region=asia-south1
```

Inspect the first tunnel:

```bash
gcloud compute vpn-tunnels describe production-tunnel-0 \
  --region=asia-south1
```

Inspect the second tunnel:

```bash
gcloud compute vpn-tunnels describe production-tunnel-1 \
  --region=asia-south1
```

# 🗁 Step 12: Inspect Cloud Router

```bash
gcloud compute routers describe production-router \
  --region=asia-south1
```

Inspect learned routes and BGP status:

```bash
gcloud compute routers get-status production-router \
  --region=asia-south1
```

A healthy BGP session should reach the established state.

# 🗁 Step 13: Verify Network Routes

List VPC routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

Confirm that the required remote network prefixes are available through the VPN routing configuration.

# 🗁 Step 14: Test Connectivity

From a Google Cloud VM in the VPC:

```bash
ping 192.168.10.10
```

Test an application port:

```bash
nc -vz 192.168.10.10 443
```

The remote host must be configured to respond, and the necessary firewall rules must permit the traffic.

A successful VPN tunnel does not automatically guarantee that ping or application connections will succeed.

# 🗁 Monitoring VPN Connectivity

Google Cloud provides monitoring and diagnostic information for VPN gateways and tunnels.

Important monitoring areas include:

* Tunnel status.
* Incoming traffic.
* Outgoing traffic.
* Packet drops.
* Tunnel uptime.
* BGP session status.
* Learned routes.
* Gateway availability.

Monitoring helps detect tunnel failures and routing problems.

# 🗁 Inspecting VPN Status

List VPN tunnels:

```bash
gcloud compute vpn-tunnels list \
  --region=asia-south1
```

Inspect a tunnel:

```bash
gcloud compute vpn-tunnels describe production-tunnel-0 \
  --region=asia-south1
```

Inspect Cloud Router status:

```bash
gcloud compute routers get-status production-router \
  --region=asia-south1
```

These commands help identify whether IPsec tunnels and BGP sessions are operational.

# 🗁 VPN Logging and Monitoring

Cloud Monitoring provides metrics for supported Cloud VPN resources.

Useful monitoring areas include:

* Tunnel state.
* Sent bytes.
* Received bytes.
* Sent packets.
* Received packets.
* Packet drops.
* BGP session status.

Cloud Logging and diagnostic tools can help investigate connectivity and configuration problems.

Create monitoring alerts for:

* VPN tunnel state changes.
* BGP session failures.
* Unexpected traffic drops.
* Sudden traffic interruptions.
* Connectivity degradation.

# 🗁 VPN Troubleshooting

When a VPN tunnel does not establish, inspect the configuration systematically.

Important checks include:

1. Confirm that the Google Cloud VPN gateway exists.
2. Verify the external VPN gateway addresses.
3. Check that the peer gateway is reachable.
4. Verify the shared secret.
5. Confirm that both sides use compatible IKE versions.
6. Check IPsec encryption and integrity parameters.
7. Verify UDP 500 and UDP 4500 connectivity where required.
8. Confirm that the remote gateway permits VPN traffic.
9. Inspect the tunnel status.
10. Verify BGP interface configuration.
11. Check BGP peer IP addresses.
12. Verify both ASNs.
13. Inspect learned routes.
14. Check VPC firewall rules.
15. Inspect remote firewall rules.
16. Confirm that network ranges do not overlap.
17. Verify that both networks have return routes.
18. Check whether the remote gateway is advertising the expected prefixes.

# 🗁 Common VPN Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Tunnel does not establish | Incorrect shared secret | Verify the secret on both peers |
| IKE negotiation fails | Incompatible IKE configuration | Check IKE versions and parameters |
| IPsec tunnel is down | Peer gateway unavailable | Inspect peer connectivity |
| Tunnel is established but BGP is down | Incorrect BGP configuration | Verify peer IP and ASN |
| Remote routes are missing | Peer is not advertising prefixes | Inspect remote BGP configuration |
| Traffic cannot reach remote network | Missing route | Check Cloud Router and remote routing tables |
| Ping fails | Firewall or ICMP restriction | Inspect both network firewalls |
| Application connection fails | Port blocked or service unavailable | Test application port and service |
| Intermittent connectivity | Unstable peer or routing path | Inspect tunnel and BGP status |
| Failover does not work | Missing redundant tunnel or incorrect routing | Validate redundancy and route exchange |

# 🗁 Network Range Overlap

VPN-connected networks should use non-overlapping IP address ranges wherever possible.

Example of a problematic configuration:

```text
Google Cloud VPC:
    10.10.0.0/16

On-Premises:
    10.10.0.0/16
```

Both networks use the same address range.

This creates routing ambiguity because the same destination addresses exist in both environments.

A better configuration:

```text
Google Cloud VPC:
    10.10.0.0/16

On-Premises:
    192.168.10.0/24
```

Unique address ranges make routing and network management easier.

# 🗁 VPN Failover

Failover allows traffic to use an alternate tunnel or network path when the primary path becomes unavailable.

Example:

```mermaid
flowchart TD
    A["Google Cloud VPC"]
    A --> B["Cloud Router"]
    B --> C["Primary VPN Tunnel"]
    B --> D["Backup VPN Tunnel"]
    C --> E["Remote Network"]
    D --> E
    C --> F["Tunnel Failure"]
    F --> D
```

BGP route exchange helps Cloud Router and the remote router adapt to changes in tunnel availability.

Failover behavior depends on the routing configuration, peer gateway behavior, and route selection policies.

# 🗁 VPN and Cloud Interconnect

Google Cloud offers both VPN and Cloud Interconnect for hybrid connectivity.

| Feature | Cloud VPN | Cloud Interconnect |
|---|---|---|
| Connectivity | Encrypted IPsec over internet | Dedicated or partner-provided connectivity |
| Encryption | IPsec encryption | Not encrypted by default |
| Deployment | Generally simpler | Requires more connectivity planning |
| Typical use | Hybrid connectivity and backup | High-bandwidth enterprise connectivity |
| Routing | Static or dynamic, depending on VPN type | Dynamic routing with Cloud Router |
| Performance | Depends on internet path and gateway capacity | More predictable connectivity characteristics |

Cloud VPN can also be used with Cloud Interconnect through supported architectures to provide IPsec encryption over an interconnect connection.

This requires the appropriate supported topology and configuration.

# 🗁 VPN Security Best Practices

* Prefer HA VPN for new deployments.
* Use IKEv2 when supported by both peers.
* Use strong, unique pre-shared keys.
* Store VPN secrets in a secure secrets-management system.
* Rotate credentials according to security policy.
* Use non-overlapping network ranges.
* Apply least-privilege firewall rules.
* Advertise only required network prefixes.
* Monitor tunnel and BGP health.
* Configure redundant tunnels for important workloads.
* Use independent network paths where possible.
* Restrict administrative access to VPN resources.
* Review routing changes regularly.
* Test failover procedures.
* Document peer gateway configuration.
* Use modern cryptographic settings supported by both endpoints.

# 🗁 Practical Lab: Build a Hybrid VPN Architecture

This lab focuses on designing and configuring the Google Cloud side of a hybrid VPN deployment.

A complete site-to-site VPN requires a second VPN endpoint. This can be a physical VPN appliance, a supported cloud VPN gateway, or a compatible virtual network appliance.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate IAM permissions.
* An external VPN peer with a public IP address.
* A remote network administrator or compatible VPN appliance.
* Non-overlapping network ranges.

**Step 1: Define the network architecture**

```text
Google Cloud VPC:
    10.20.0.0/16

Google Cloud Region:
    asia-south1

Remote Network:
    192.168.20.0/24

Google Cloud ASN:
    64520

Remote ASN:
    64521
```

**Step 2: Create the VPC**

```bash
gcloud compute networks create hybrid-vpc \
  --subnet-mode=custom
```

**Step 3: Create a subnet**

```bash
gcloud compute networks subnets create hybrid-subnet \
  --network=hybrid-vpc \
  --region=asia-south1 \
  --range=10.20.0.0/16
```

**Step 4: Create a Cloud Router**

```bash
gcloud compute routers create hybrid-router \
  --network=hybrid-vpc \
  --region=asia-south1 \
  --asn=64520
```

**Step 5: Create an HA VPN gateway**

```bash
gcloud compute vpn-gateways create hybrid-ha-vpn \
  --network=hybrid-vpc \
  --region=asia-south1
```

**Step 6: Inspect the gateway**

```bash
gcloud compute vpn-gateways describe hybrid-ha-vpn \
  --region=asia-south1
```

Record both external interface addresses.

**Step 7: Create the external VPN gateway**

```bash
gcloud compute external-vpn-gateways create hybrid-peer \
  --interfaces=0=REMOTE_PUBLIC_IP_1,1=REMOTE_PUBLIC_IP_2 \
  --redundancy-type=two-ip-addresses
```

Replace the placeholders with actual remote gateway addresses.

**Step 8: Create two VPN tunnels**

Create the first tunnel:

```bash
gcloud compute vpn-tunnels create hybrid-tunnel-0 \
  --vpn-gateway=hybrid-ha-vpn \
  --interface=0 \
  --peer-external-gateway=hybrid-peer \
  --peer-external-gateway-interface=0 \
  --router=hybrid-router \
  --ike-version=2 \
  --shared-secret="REPLACE_WITH_SECRET_1" \
  --region=asia-south1
```

Create the second tunnel:

```bash
gcloud compute vpn-tunnels create hybrid-tunnel-1 \
  --vpn-gateway=hybrid-ha-vpn \
  --interface=1 \
  --peer-external-gateway=hybrid-peer \
  --peer-external-gateway-interface=1 \
  --router=hybrid-router \
  --ike-version=2 \
  --shared-secret="REPLACE_WITH_SECRET_2" \
  --region=asia-south1
```

**Step 9: Configure BGP interfaces**

Use the link-local addresses agreed upon with the remote administrator.

First tunnel:

```bash
gcloud compute routers add-interface hybrid-router \
  --interface-name=hybrid-interface-0 \
  --vpn-tunnel=hybrid-tunnel-0 \
  --ip-address=169.254.30.1 \
  --mask-length=30 \
  --region=asia-south1
```

Second tunnel:

```bash
gcloud compute routers add-interface hybrid-router \
  --interface-name=hybrid-interface-1 \
  --vpn-tunnel=hybrid-tunnel-1 \
  --ip-address=169.254.40.1 \
  --mask-length=30 \
  --region=asia-south1
```

**Step 10: Configure BGP peers**

First tunnel:

```bash
gcloud compute routers add-bgp-peer hybrid-router \
  --peer-name=hybrid-peer-0 \
  --interface=hybrid-interface-0 \
  --peer-ip-address=169.254.30.2 \
  --peer-asn=64521 \
  --region=asia-south1
```

Second tunnel:

```bash
gcloud compute routers add-bgp-peer hybrid-router \
  --peer-name=hybrid-peer-1 \
  --interface=hybrid-interface-1 \
  --peer-ip-address=169.254.40.2 \
  --peer-asn=64521 \
  --region=asia-south1
```

**Step 11: Configure the remote VPN gateway**

On the remote VPN appliance, configure:

* Google Cloud VPN gateway interface addresses.
* Matching IPsec pre-shared keys.
* Compatible IKE and IPsec parameters.
* Corresponding BGP link-local addresses.
* Google Cloud ASN.
* Remote ASN.
* Remote network prefixes.
* Routing and firewall policies.

The remote configuration is specific to the VPN appliance or cloud provider.

**Step 12: Verify tunnel status**

```bash
gcloud compute vpn-tunnels list \
  --region=asia-south1
```

**Step 13: Verify BGP status**

```bash
gcloud compute routers get-status hybrid-router \
  --region=asia-south1
```

**Step 14: Verify route exchange**

```bash
gcloud compute routes list \
  --filter="network:hybrid-vpc"
```

Confirm that the remote network prefix is learned and that the remote router has learned the Google Cloud subnet.

**Step 15: Test connectivity**

From a Google Cloud VM:

```bash
ping 192.168.20.10
```

Test an application port:

```bash
nc -vz 192.168.20.10 443
```

The remote host must exist and permit the test traffic.

**Step 16: Test failover**

After confirming both tunnels work:

1. Check that both BGP sessions are established.
2. Record the active routes.
3. Temporarily disable one remote VPN tunnel.
4. Observe the tunnel and BGP state.
5. Verify that the remaining tunnel carries traffic.
6. Restore the disabled tunnel.
7. Confirm that routing returns to the intended state.

Perform this test only in a controlled environment.

**Step 17: Clean up Google Cloud resources**

Remove BGP peers:

```bash
gcloud compute routers remove-bgp-peer hybrid-router \
  --peer-name=hybrid-peer-0 \
  --region=asia-south1

gcloud compute routers remove-bgp-peer hybrid-router \
  --peer-name=hybrid-peer-1 \
  --region=asia-south1
```

Remove router interfaces:

```bash
gcloud compute routers remove-interface hybrid-router \
  --interface-name=hybrid-interface-0 \
  --region=asia-south1

gcloud compute routers remove-interface hybrid-router \
  --interface-name=hybrid-interface-1 \
  --region=asia-south1
```

Delete the VPN tunnels:

```bash
gcloud compute vpn-tunnels delete hybrid-tunnel-0 \
  --region=asia-south1

gcloud compute vpn-tunnels delete hybrid-tunnel-1 \
  --region=asia-south1
```

Delete the external gateway:

```bash
gcloud compute external-vpn-gateways delete hybrid-peer
```

Delete the HA VPN gateway:

```bash
gcloud compute vpn-gateways delete hybrid-ha-vpn \
  --region=asia-south1
```

Delete the Cloud Router:

```bash
gcloud compute routers delete hybrid-router \
  --region=asia-south1
```

Delete the subnet:

```bash
gcloud compute networks subnets delete hybrid-subnet \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete hybrid-vpc
```

**Expected Result**

You should have:

* Designed a hybrid network architecture.
* Created a VPC network and subnet.
* Created a Cloud Router.
* Created an HA VPN gateway.
* Configured an external VPN gateway.
* Created two VPN tunnels.
* Configured BGP interfaces and peers.
* Verified tunnel and routing status.
* Tested connectivity and failover.
* Cleaned up Google Cloud resources.

# 🗁 Knowledge Check

1. What is a VPN?
2. What is Google Cloud VPN?
3. What is IPsec?
4. What is IKE?
5. What is a VPN tunnel?
6. What is HA VPN?
7. What is Classic VPN?
8. Why is HA VPN recommended for new deployments?
9. What are the two interfaces of an HA VPN gateway?
10. What is an external VPN gateway?
11. What is Cloud Router?
12. Does Cloud Router forward application packets?
13. What is BGP?
14. How does dynamic routing work?
15. What is the difference between static and dynamic routing?
16. What is a BGP ASN?
17. Why are two VPN tunnels useful?
18. How does VPN failover work?
19. What is a pre-shared key?
20. Why should network ranges not overlap?
21. What firewall rules are required for VPN traffic?
22. Why can a healthy tunnel still have application connectivity problems?
23. How can you inspect VPN tunnel status?
24. How can you inspect Cloud Router BGP status?
25. What is the difference between Cloud VPN and Cloud Interconnect?
26. How can Cloud VPN support disaster recovery?
27. What is the purpose of BGP route advertisements?
28. Why should VPN tunnels use redundant network paths?
29. What should you monitor in a production VPN deployment?
30. Which security practices are important for hybrid VPN connectivity?

# 🗁 Official Documentation

* [Google Cloud VPN Documentation](https://cloud.google.com/network-connectivity/docs/vpn)
* [Cloud VPN Overview](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview)
* [HA VPN Overview](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview#ha-vpn)
* [Classic VPN Overview](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview#classic-vpn)
* [HA VPN Topologies](https://cloud.google.com/network-connectivity/docs/vpn/concepts/topologies)
* [Create an HA VPN Gateway](https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-ha-vpn)
* [Create VPN Tunnels](https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-ha-vpn)
* [Cloud Router Documentation](https://cloud.google.com/network-connectivity/docs/router)
* [BGP Configuration](https://cloud.google.com/network-connectivity/docs/router/concepts/overview)
* [Cloud VPN Troubleshooting](https://cloud.google.com/network-connectivity/docs/vpn/support/troubleshooting)
* [Cloud VPN Monitoring](https://cloud.google.com/network-connectivity/docs/vpn/how-to/monitoring)
* [Cloud Interconnect Documentation](https://cloud.google.com/network-connectivity/docs/interconnect)

# Site-to-Site VPN

A Site-to-Site Virtual Private Network (VPN) securely connects two or more networks through an encrypted communication tunnel over an untrusted network, typically the public internet.

Organizations use Site-to-Site VPNs to connect:

* On-premises data centers to cloud networks.
* Corporate offices to headquarters.
* Multiple cloud environments.
* Production networks across geographic regions.
* Remote branch offices to centralized infrastructure.

For example, an organization may host its application servers in AWS while maintaining databases in an on-premises data center. A Site-to-Site VPN allows these private networks to communicate securely without exposing internal services directly to the public internet.

# 🗁 What Is a Site-to-Site VPN?

A Site-to-Site VPN establishes encrypted connectivity between network gateways.

Each gateway represents a network boundary and manages VPN tunnel establishment, encryption, and packet forwarding.

Example:

```text
On-Premises Network
      |
      | VPN Gateway
      |
   Encrypted Tunnel
      |
      | VPN Gateway
      |
Cloud VPC / VNet
```

A Site-to-Site VPN typically uses IPsec to protect traffic between the gateways.

```mermaid
flowchart LR
    subgraph ONPREM["On-Premises Network"]
        A[Application Servers]
        B[VPN Gateway]
        A --> B
    end

    subgraph CLOUD["Cloud Network"]
        C[Cloud VPN Gateway]
        D[Private Cloud Resources]
        C --> D
    end

    B <-->|Encrypted IPsec Tunnel| C
```

The connected networks retain their private IP addressing. VPN gateways encrypt traffic before sending it across the public network and decrypt it at the receiving gateway.

# 🗁 Site-to-Site VPN Architecture

A typical architecture includes the following components:

**Customer Gateway**

Represents the on-premises VPN endpoint.

It may be:

* A physical firewall.
* A dedicated VPN appliance.
* A software-based VPN gateway.
* A router supporting IPsec.

**Cloud VPN Gateway**

The cloud-side endpoint responsible for establishing and maintaining VPN tunnels.

**VPN Tunnel**

An encrypted logical connection between VPN gateways.

**Public Endpoint**

The publicly reachable IP address used by each VPN gateway to establish connectivity.

**Private Networks**

The internal networks communicating through the VPN.

**Routing Configuration**

Defines which destination prefixes should use the VPN tunnel.

```mermaid
flowchart TD
    subgraph OFFICE["Corporate Data Center"]
        LAN1[Private LAN]
        CGW[Customer VPN Gateway]
        LAN1 --> CGW
    end

    INTERNET[Public Internet]

    subgraph CLOUD["Cloud Environment"]
        VGW[Cloud VPN Gateway]
        VPC[Private Cloud Network]
        VGW --> VPC
    end

    CGW <-->|IPsec Tunnel| INTERNET
    INTERNET <-->|IPsec Tunnel| VGW
```

# 🗁 IPsec Fundamentals

Internet Protocol Security (IPsec) is a collection of protocols used to secure IP communication.

IPsec provides:

* Confidentiality through encryption.
* Integrity verification.
* Data-origin authentication.
* Replay protection.
* Secure key negotiation.

IPsec is commonly used for Site-to-Site VPN connections.

**Authentication Header (AH)**

AH provides integrity and authentication but does not provide encryption.

It is uncommon in modern Site-to-Site VPN deployments because ESP generally provides the required security capabilities.

**Encapsulating Security Payload (ESP)**

ESP provides encryption and can also provide integrity and authentication.

ESP is the primary IPsec protocol used in modern VPN deployments.

**Security Association (SA)**

A Security Association defines the security parameters used to protect traffic.

It includes information such as:

* Encryption algorithm.
* Integrity algorithm.
* Authentication method.
* Cryptographic keys.
* Security parameter index.
* Lifetime.

IPsec generally uses separate unidirectional Security Associations for protected traffic in each direction.

# 🗁 IKE and IPsec Negotiation

Internet Key Exchange (IKE) establishes and manages IPsec security associations.

IKE negotiates the parameters required to create secure VPN communication.

Modern deployments commonly use IKEv2.

**IKEv2**

IKEv2 is a protocol used to establish authenticated and encrypted communication between VPN peers.

It provides:

* Peer authentication.
* Cryptographic negotiation.
* Key exchange.
* Security Association management.
* Rekeying.
* Dead Peer Detection support.

**IKEv2 Establishment Process**

```mermaid
sequenceDiagram
    participant A as Gateway A
    participant B as Gateway B

    A->>B: IKE_SA_INIT
    B-->>A: IKE_SA_INIT Response
    A->>B: IKE_AUTH
    B-->>A: IKE_AUTH Response
    Note over A,B: IKE Security Association Established
    A->>B: Create Child SA
    B-->>A: Child SA Established
    Note over A,B: Protected IPsec Traffic
```

**IKEv2 Negotiation Stages**

* IKE_SA_INIT negotiates cryptographic parameters and performs key exchange.
* IKE_AUTH authenticates the peers and establishes the initial IKE security association.
* Child SAs protect application traffic.
* Rekeying replaces expiring security associations.

# 🗁 IKEv1 vs IKEv2

| Feature | IKEv1 | IKEv2 |
|---|---|---|
| Version | Older protocol | Modern protocol |
| Negotiation | Main Mode / Aggressive Mode | IKE_SA_INIT / IKE_AUTH |
| NAT traversal | Supported through extensions | Integrated support |
| Mobility support | Limited | Better support through MOBIKE |
| Reliability | Older negotiation model | Improved negotiation design |
| Current recommendation | Legacy compatibility | Preferred for new deployments |

IKEv2 should generally be preferred when supported by both VPN endpoints.

# 🗁 IPsec Tunnel Mode

IPsec supports two major operating modes.

**Transport Mode**

Transport mode protects the payload of an IP packet while retaining the original IP header.

It is commonly associated with host-to-host communication.

```text
Original IP Header
      |
Encrypted Transport Payload
```

**Tunnel Mode**

Tunnel mode encapsulates the original IP packet inside a new IP packet.

It is commonly used for Site-to-Site VPNs.

```text
New Outer IP Header
      |
IPsec Header
      |
Encrypted Original IP Packet
```

```mermaid
flowchart TD
    A[Original Private IP Packet] --> B[IPsec Tunnel Encapsulation]
    B --> C[New Outer IP Header]
    C --> D[Encrypted Original Packet]
    D --> E[Public Network Transmission]
    E --> F[IPsec Decapsulation]
    F --> G[Original Private IP Packet]
```

Tunnel mode protects the original packet while allowing gateways to transport it between public VPN endpoints.

# 🗁 VPN Ports and Protocols

Site-to-Site IPsec deployments commonly use these protocols and ports:

| Protocol | Port / Identifier | Purpose |
|---|---|---|
| IKE | UDP 500 | Security negotiation |
| NAT-T | UDP 4500 | IPsec through NAT |
| ESP | IP protocol 50 | Encrypted IPsec traffic |
| AH | IP protocol 51 | IPsec authentication without encryption |

Important considerations:

* ESP is an IP protocol, not a TCP or UDP port.
* AH is also an IP protocol, not a TCP or UDP port.
* NAT Traversal encapsulates IPsec traffic in UDP when necessary.
* Firewalls must permit the required traffic between VPN peers.

# 🗁 VPN Encryption and Authentication

VPN security depends on selecting compatible cryptographic algorithms and authentication methods.

**Encryption Algorithms**

Common examples include:

* AES-128.
* AES-192.
* AES-256.
* AES-GCM.

AES-GCM provides authenticated encryption, combining confidentiality and integrity protection.

**Integrity Algorithms**

Depending on the negotiated configuration, deployments may use:

* SHA-256.
* SHA-384.
* SHA-512.

**Authentication Methods**

VPN peers commonly authenticate using:

* Pre-shared keys (PSK).
* Digital certificates.

**Diffie-Hellman Groups**

Diffie-Hellman key exchange enables peers to establish shared cryptographic secrets over an untrusted network.

The supported groups depend on the VPN implementation and security policy.

**Perfect Forward Secrecy**

Perfect Forward Secrecy (PFS) uses fresh key-exchange material during key establishment or rekeying so that compromise of a long-term authentication secret does not automatically expose previously protected sessions.

Use modern algorithms and mutually compatible cryptographic proposals.

# 🗁 Static Routing vs Dynamic Routing

Site-to-Site VPNs need routing information to determine which networks should use the VPN tunnel.

Two common approaches are static routing and dynamic routing.

**Static Routing**

Administrators manually configure destination prefixes and their next hops.

Example:

```text
Cloud Network:       10.0.0.0/16
On-Premises Network: 192.168.10.0/24
VPN Next Hop:        VPN Gateway
```

Advantages:

* Simple configuration.
* Predictable behavior.
* Suitable for small networks.
* No routing protocol required.

Disadvantages:

* Manual updates.
* Limited scalability.
* More difficult failover management.
* Risk of inconsistent route configuration.

**Dynamic Routing**

Dynamic routing automatically exchanges network prefixes between VPN peers.

Border Gateway Protocol (BGP) is commonly used for cloud Site-to-Site VPN connectivity.

Advantages:

* Automatic route exchange.
* Better scalability.
* Improved failover capabilities.
* Easier integration with multiple networks.

Disadvantages:

* More complex configuration.
* Requires BGP knowledge.
* Requires autonomous system numbers and peer configuration.
* Routing policies must be carefully controlled.

```mermaid
flowchart TD
    A[On-Premises Network] --> B[Customer VPN Gateway]
    B <-->|IPsec + BGP| C[Cloud VPN Gateway]
    C --> D[Cloud Network]
    B --> E[Advertised On-Premises Prefixes]
    C --> F[Advertised Cloud Prefixes]
```

IPsec provides the encrypted transport. BGP exchanges routing information over the established VPN connectivity.

# 🗁 Network Address Planning

Correct IP addressing is essential for Site-to-Site VPN connectivity.

Example:

| Network | CIDR |
|---|---|
| On-premises LAN | `192.168.10.0/24` |
| Cloud VPC | `10.0.0.0/16` |
| Application subnet | `10.0.1.0/24` |
| Database subnet | `10.0.2.0/24` |

The networks should use non-overlapping address ranges.

Overlapping prefixes can cause ambiguous routing and prevent communication between intended networks.

Before deployment:

* Review existing corporate IP ranges.
* Review cloud VPC or VNet address spaces.
* Reserve address ranges for future growth.
* Plan connectivity with other cloud environments.
* Document route advertisements.
* Avoid unnecessary broad route propagation.

# 🗁 Site-to-Site VPN in AWS

AWS Site-to-Site VPN provides encrypted connectivity between an AWS VPC and an external network.

The main components include:

**Virtual Private Gateway (VGW)**

A VPN gateway attached to a VPC.

It is commonly used for connecting a VPC to an on-premises network.

**Transit Gateway (TGW)**

A regional network transit hub that can connect multiple VPCs and external networks.

It supports centralized network architectures.

**Customer Gateway**

An AWS resource representing the external VPN device.

It includes information such as the device's public IP address and routing configuration.

**VPN Connection**

Represents the Site-to-Site VPN relationship between the AWS-side gateway and the customer gateway.

<text>Official documentation: <Link url="https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html" title="AWS Site-to-Site VPN documentation"/></text>

**AWS VPN Architecture**

```mermaid
flowchart TD
    subgraph ONPREM["On-Premises Environment"]
        LAN[Corporate Network]
        CGW[Customer Gateway Device]
        LAN --> CGW
    end

    subgraph AWS["AWS"]
        VPC[Amazon VPC]
        VGW[Virtual Private Gateway]
        VPC <--> VGW
    end

    CGW <-->|VPN Tunnel 1| VGW
    CGW <-->|VPN Tunnel 2| VGW
```

AWS Site-to-Site VPN connections generally provide two tunnels for redundancy.

Both tunnels should be configured and monitored according to the availability requirements.

**Create a Customer Gateway**

```bash
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip 198.51.100.10 \
  --bgp-asn 65010
```

**Create a Virtual Private Gateway**

```bash
aws ec2 create-vpn-gateway \
  --type ipsec.1
```

**Attach the Virtual Private Gateway**

```bash
aws ec2 attach-vpn-gateway \
  --vpn-gateway-id vgw-12345678 \
  --vpc-id vpc-12345678
```

**Create a VPN Connection**

```bash
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id cgw-12345678 \
  --vpn-gateway-id vgw-12345678 \
  --options '{"StaticRoutesOnly":false}'
```

These commands illustrate a BGP-based VPN setup. The customer gateway device must also be configured with compatible IKE, IPsec, and BGP parameters.

**Download VPN Configuration**

```bash
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-12345678
```

AWS provides device configuration information for supported customer gateway platforms.

**Important AWS Routing Requirements**

* Attach the virtual private gateway to the VPC.
* Configure the VPC route tables.
* Enable route propagation when appropriate.
* Configure security groups.
* Configure network ACLs where applicable.
* Advertise the required network prefixes.
* Verify both VPN tunnels.

# 🗁 Site-to-Site VPN in Microsoft Azure

Azure VPN Gateway provides encrypted connectivity between Azure virtual networks and external networks.

Common deployment types include:

* Site-to-Site VPN.
* Point-to-Site VPN.
* VNet-to-VNet VPN.
* ExpressRoute coexistence with VPN Gateway.

A Site-to-Site connection typically uses IPsec/IKE between an Azure VPN Gateway and an on-premises VPN device.

<text>Official documentation: <Link url="https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways" title="Azure VPN Gateway overview"/></text>

**Azure VPN Architecture**

```mermaid
flowchart LR
    subgraph OFFICE["On-Premises"]
        LAN[Corporate LAN]
        VPN[VPN Device]
        LAN --> VPN
    end

    subgraph AZURE["Microsoft Azure"]
        GW[Azure VPN Gateway]
        VNET[Azure Virtual Network]
        GW --> VNET
    end

    VPN <-->|IPsec Tunnel| GW
```

**Create a Virtual Network**

```bash
az network vnet create \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name GatewaySubnet \
  --subnet-prefix 10.0.255.0/27
```

For production deployments, create an appropriately sized `GatewaySubnet` according to the selected gateway SKU and Azure recommendations.

**Create a Public IP**

```bash
az network public-ip create \
  --resource-group myResourceGroup \
  --name myVpnPublicIP \
  --allocation-method Static \
  --sku Standard
```

**Create a VPN Gateway**

```bash
az network vnet-gateway create \
  --resource-group myResourceGroup \
  --name myVpnGateway \
  --vnet myVNet \
  --public-ip-address myVpnPublicIP \
  --gateway-type Vpn \
  --vpn-type RouteBased \
  --sku VpnGw1 \
  --no-wait
```

**Create a Local Network Gateway**

```bash
az network local-gateway create \
  --resource-group myResourceGroup \
  --name myLocalGateway \
  --gateway-ip-address 198.51.100.10 \
  --local-address-prefixes 192.168.10.0/24
```

**Create a Site-to-Site Connection**

```bash
az network vpn-connection create \
  --resource-group myResourceGroup \
  --name mySiteToSiteConnection \
  --vnet-gateway1 myVpnGateway \
  --local-gateway2 myLocalGateway \
  --shared-key "REPLACE_WITH_SECURE_SECRET"
```

Use a secure secret-management mechanism rather than storing production shared keys in scripts or source control.

**Azure Routing Considerations**

* Configure the correct address prefixes.
* Configure compatible IPsec/IKE policies.
* Verify gateway SKU capabilities.
* Configure BGP where required.
* Review effective routes.
* Validate Network Security Group rules.
* Confirm on-premises firewall configuration.

# 🗁 Site-to-Site VPN in Google Cloud

Google Cloud provides Cloud VPN for encrypted connectivity between Google Cloud VPC networks and external networks.

Two major Cloud VPN types are available.

**HA VPN**

HA VPN provides high availability through redundant interfaces and VPN tunnels.

It is the recommended option for most new production deployments.

**Classic VPN**

Classic VPN is a legacy option with a different availability model. New deployments should generally prefer HA VPN unless a specific compatibility requirement applies.

<text>Official documentation: <Link url="https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview" title="Google Cloud VPN overview"/></text>

**Google Cloud HA VPN Architecture**

```mermaid
flowchart TD
    subgraph ONPREM["On-Premises"]
        LAN[Corporate Network]
        R[Customer Router]
        LAN --> R
    end

    subgraph GCP["Google Cloud"]
        CR[Cloud Router]
        HAGW[HA VPN Gateway]
        VPC[VPC Network]
        HAGW --> VPC
        CR -.-> HAGW
    end

    R <-->|IPsec Tunnel 1| HAGW
    R <-->|IPsec Tunnel 2| HAGW
    CR <-->|BGP Sessions| R
```

Cloud Router is a managed control-plane service that exchanges routes using BGP.

It does not forward application packets as a customer-managed router would.

**Create an HA VPN Gateway**

```bash
gcloud compute vpn-gateways create my-ha-vpn \
  --network=production-vpc \
  --region=us-central1
```

**Create a Cloud Router**

```bash
gcloud compute routers create my-cloud-router \
  --network=production-vpc \
  --region=us-central1 \
  --asn=64514
```

**Create an External VPN Gateway**

```bash
gcloud compute external-vpn-gateways create onprem-gateway \
  --interfaces=0=198.51.100.10
```

**Create an HA VPN Tunnel**

```bash
gcloud compute vpn-tunnels create tunnel-1 \
  --peer-external-gateway=onprem-gateway \
  --peer-external-gateway-interface=0 \
  --region=us-central1 \
  --vpn-gateway=my-ha-vpn \
  --interface=0 \
  --router=my-cloud-router \
  --ike-version=2 \
  --shared-secret='REPLACE_WITH_SECURE_SECRET'
```

This is an illustrative tunnel command. A production HA VPN deployment requires compatible peer configuration, interface mapping, BGP sessions, and the required redundant tunnel design.

**Google Cloud Routing Considerations**

* Configure the HA VPN gateway.
* Configure the external VPN gateway.
* Create the required VPN tunnels.
* Configure Cloud Router.
* Establish BGP sessions.
* Advertise the correct prefixes.
* Verify route propagation.
* Configure firewall rules.
* Monitor tunnel availability.

# 🗁 Cloud VPN Provider Comparison

| Feature | AWS | Azure | Google Cloud |
|---|---|---|---|
| Managed VPN service | Site-to-Site VPN | VPN Gateway | Cloud VPN |
| Common IPsec support | Yes | Yes | Yes |
| IKEv2 | Supported | Supported | Supported |
| Dynamic routing | BGP | BGP | BGP |
| High availability options | Two tunnels | Gateway redundancy options | HA VPN |
| Network integration | VPC | VNet | VPC |
| Centralized transit | Transit Gateway | Virtual WAN | Network Connectivity Center |

The exact tunnel limits, routing behavior, redundancy model, supported algorithms, and gateway capabilities depend on provider configuration and service tier.

# 🗁 High Availability and Redundancy

A production VPN should avoid relying on a single tunnel or a single gateway when connectivity is business-critical.

A redundant design can include:

* Multiple VPN tunnels.
* Redundant customer gateway devices.
* Redundant internet connections.
* Multiple cloud gateway interfaces.
* Dynamic routing.
* Independent power and network paths.

Example:

```mermaid
flowchart TD
    subgraph OFFICE["On-Premises"]
        R1[Router A]
        R2[Router B]
        LAN[Corporate LAN]
        LAN --> R1
        LAN --> R2
    end

    subgraph CLOUD["Cloud"]
        G1[VPN Gateway Path A]
        G2[VPN Gateway Path B]
        VPC[Private Cloud Network]
        G1 --> VPC
        G2 --> VPC
    end

    R1 <-->|Tunnel A| G1
    R2 <-->|Tunnel B| G2
```

Redundancy should cover more than the encrypted tunnel itself.

For example, two tunnels that share the same customer router and internet circuit may still have a common failure point.

# 🗁 VPN Routing and Route Propagation

VPN connectivity requires correct routing on both sides.

Consider the following networks:

```text
On-Premises:
192.168.10.0/24

Cloud:
10.0.0.0/16
```

On-premises routing must direct cloud-bound traffic through the VPN gateway.

Cloud routing must direct traffic for the on-premises network through the VPN gateway.

Example:

```text
Destination: 10.0.0.0/16
Next Hop: On-Premises VPN Gateway

Destination: 192.168.10.0/24
Next Hop: Cloud VPN Gateway
```

**Static Routing**

Manually configure destination prefixes on both gateways.

**BGP Routing**

Exchange prefixes automatically over established BGP sessions.

**Route Propagation**

Cloud routing systems may learn routes from VPN connections and make them available to selected route tables or networks.

Administrators should validate:

* Advertised prefixes.
* Learned prefixes.
* Route priorities.
* Route propagation.
* Longest-prefix matching.
* Route filtering.
* Asymmetric routing.

# 🗁 VPN MTU and Fragmentation

VPN encapsulation adds headers to packets.

This reduces the space available for the original application payload within the underlying network's Maximum Transmission Unit (MTU).

For example, an Ethernet path commonly has an MTU of 1500 bytes, but IPsec encapsulation consumes additional space.

If packets exceed the effective path MTU, fragmentation or packet loss may occur.

Symptoms include:

* Small requests succeed but large transfers fail.
* HTTPS connections stall.
* File transfers become unreliable.
* Some applications experience intermittent timeouts.

Possible solutions include:

* Adjusting tunnel MTU.
* Configuring TCP Maximum Segment Size (MSS) clamping.
* Allowing required ICMP messages for Path MTU Discovery.
* Avoiding unnecessary encapsulation.
* Testing packet sizes across the tunnel.

Example Linux test:

```bash
ping -M do -s 1400 10.0.1.10
```

The appropriate packet size depends on the complete network path and encapsulation overhead.

# 🗁 VPN Monitoring

VPN monitoring helps identify tunnel failures, routing problems, and performance degradation.

Important metrics include:

| Metric | Description |
|---|---|
| Tunnel status | Whether the tunnel is established |
| Tunnel uptime | Duration of active connectivity |
| Bytes in | Incoming traffic volume |
| Bytes out | Outgoing traffic volume |
| Packet loss | Percentage of lost packets |
| Latency | Round-trip communication delay |
| Jitter | Variation in packet delay |
| BGP status | Dynamic routing session health |
| Advertised routes | Prefixes sent to the peer |
| Learned routes | Prefixes received from the peer |

Common monitoring services:

* Amazon CloudWatch.
* Azure Monitor.
* Google Cloud Monitoring.
* Firewall and router monitoring systems.
* SNMP monitoring platforms.
* Network flow logs.

Monitoring should include the customer gateway and cloud-side tunnel endpoints.

# 🗁 Common VPN Problems and Troubleshooting

**Tunnel Does Not Establish**

Possible causes:

* Incorrect peer public IP address.
* Incorrect pre-shared key.
* IKE version mismatch.
* Unsupported cryptographic proposals.
* UDP 500 or UDP 4500 blocked.
* ESP traffic blocked.
* NAT-T configuration issues.
* Incorrect peer authentication.

Troubleshooting:

1. Verify both gateway public IP addresses.
2. Confirm the pre-shared key or certificate configuration.
3. Compare IKE and IPsec proposals.
4. Check firewall rules.
5. Inspect IKE negotiation logs.
6. Confirm NAT Traversal requirements.

**Tunnel Is Established but Traffic Does Not Pass**

Possible causes:

* Missing routes.
* Incorrect route propagation.
* Firewall restrictions.
* Security group restrictions.
* Network ACL restrictions.
* Overlapping IP ranges.
* Incorrect traffic selectors.

Check routing:

```bash
ip route
```

Test connectivity:

```bash
ping 10.0.1.10
```

Inspect the network path:

```bash
traceroute 10.0.1.10
```

A failed ping alone does not prove that the VPN is broken. ICMP may be blocked while application traffic remains functional.

**BGP Session Is Down**

Possible causes:

* Incorrect BGP peer IP.
* Incorrect ASN.
* TCP port 179 blocked.
* Tunnel connectivity failure.
* Incorrect BGP neighbor configuration.
* Authentication mismatch where configured.

Verify:

* BGP neighbor address.
* Local ASN.
* Remote ASN.
* Tunnel interface status.
* Advertised network prefixes.
* Routing policy.

**Intermittent Connectivity**

Possible causes:

* Unstable internet connectivity.
* Tunnel rekeying problems.
* Packet loss.
* MTU mismatch.
* Asymmetric routing.
* Overloaded gateway devices.
* Routing convergence delays.

Monitor tunnel metrics and inspect gateway logs during failures.

**Only Some Applications Work**

Possible causes:

* Application-specific firewall restrictions.
* MTU or MSS problems.
* Missing application subnet routes.
* DNS resolution differences.
* Incorrect protocol handling.

Test individual application ports:

```bash
nc -vz 10.0.1.10 443
```

# 🗁 Site-to-Site VPN Security Best Practices

* Prefer IKEv2 for new deployments.
* Use strong cryptographic algorithms.
* Use secure pre-shared keys or certificates.
* Rotate authentication secrets according to policy.
* Restrict VPN traffic to required network prefixes.
* Avoid broad access between connected networks.
* Use firewall rules to control inter-network communication.
* Monitor tunnel and BGP status.
* Configure redundant VPN tunnels.
* Protect VPN gateway administration.
* Audit VPN configuration changes.
* Avoid overlapping private network ranges.
* Validate failover and recovery procedures.
* Keep VPN gateway software and firmware updated.
* Use centralized logging and alerting.
* Review cryptographic compatibility periodically.

# 🗁 Practical Lab: Connect an On-Premises Network to a Cloud VPC

**Objective**

Build a Site-to-Site VPN architecture connecting an on-premises network to a cloud network.

**Architecture**

```mermaid
flowchart LR
    subgraph ONPREM["On-Premises Lab"]
        PC[Private Client]
        CGW[Customer VPN Gateway]
        PC --> CGW
    end

    subgraph CLOUD["Cloud Environment"]
        VPN[Cloud VPN Gateway]
        VPC[Private VPC]
        VM[Private Virtual Machine]
        VPN --> VPC
        VPC --> VM
    end

    CGW <-->|IPsec Tunnel| VPN
```

**Step 1: Plan the IP Address Ranges**

Use non-overlapping private networks.

```text
On-Premises Network:
192.168.10.0/24

Cloud VPC:
10.0.0.0/16

Cloud Application Subnet:
10.0.1.0/24
```

**Step 2: Prepare the Cloud Network**

Create a VPC or VNet.

Deploy a private virtual machine in the application subnet.

Do not expose the private application server directly to the public internet.

**Step 3: Prepare the Customer Gateway**

Use a supported VPN appliance or a Linux-based IPsec implementation.

Configure its public endpoint and internal network.

**Step 4: Create the Cloud VPN Gateway**

Create the managed VPN gateway for your selected cloud provider.

**Step 5: Configure IPsec**

Use compatible parameters on both peers:

```text
IKE Version: IKEv2
Encryption: AES-256-GCM
Authentication: Pre-shared key or certificates
Tunnel Mode: IPsec Tunnel Mode
NAT Traversal: Enabled when required
```

The actual supported proposal combinations depend on the provider and customer gateway implementation. Configure the exact compatible parameters provided by the cloud service.

**Step 6: Configure Routing**

On-premises:

```text
10.0.0.0/16 → VPN Gateway
```

Cloud:

```text
192.168.10.0/24 → VPN Gateway
```

Use static routes or BGP according to the deployment design.

**Step 7: Configure Firewall Rules**

Allow only the required application traffic.

Example:

```text
Source: 192.168.10.0/24
Destination: 10.0.1.0/24
Protocol: TCP
Port: 443
Action: Allow
```

Configure the reverse-direction policy where required.

Also permit the necessary VPN negotiation and tunnel traffic between the public gateway endpoints.

**Step 8: Establish the Tunnel**

Verify that the VPN tunnel is established.

For a Linux strongSwan gateway:

```bash
sudo swanctl --list-sas
```

For an alternative strongSwan configuration:

```bash
sudo ipsec statusall
```

**Step 9: Test Private Connectivity**

From the on-premises client:

```bash
ping 10.0.1.10
```

Test the application:

```bash
curl -v https://10.0.1.10/
```

Use the actual private IP and service endpoint from the lab.

**Step 10: Verify Routing**

Inspect local routes:

```bash
ip route
```

Check cloud route tables and learned routes.

**Step 11: Test Failover**

If the design includes redundant tunnels:

* Disable one tunnel in a controlled environment.
* Observe routing convergence.
* Verify application connectivity through the remaining tunnel.
* Restore the tunnel.
* Confirm normal routing behavior.

**Step 12: Document the Deployment**

Record:

* VPN gateway public IP addresses.
* Private network prefixes.
* IKE and IPsec proposals.
* Authentication method.
* Tunnel status.
* Routing configuration.
* BGP parameters, if used.
* Firewall rules.
* Monitoring alerts.
* Failover results.

# 🗁 Knowledge Check

1. What is a Site-to-Site VPN?
2. How does a Site-to-Site VPN differ from a Client VPN?
3. What is IPsec?
4. What is the purpose of ESP?
5. What is the difference between AH and ESP?
6. What is IKEv2?
7. What happens during IKE_SA_INIT?
8. What is an IPsec Security Association?
9. What is the difference between tunnel mode and transport mode?
10. Which UDP ports are commonly used by IKE and NAT Traversal?
11. Is ESP a TCP or UDP port?
12. What is the difference between static routing and BGP?
13. Why should connected private networks use non-overlapping address ranges?
14. What is a customer gateway?
15. What is an AWS Virtual Private Gateway?
16. What is an Azure VPN Gateway?
17. What is Google Cloud HA VPN?
18. What is the role of Cloud Router?
19. Why are multiple VPN tunnels useful?
20. How can MTU problems affect VPN applications?
21. What is NAT Traversal?
22. How would you troubleshoot an established tunnel that cannot pass application traffic?
23. What metrics should be monitored for a production VPN?
24. How would you design a highly available VPN connection between a corporate data center and multiple cloud regions?

# 🗁 Summary

Site-to-Site VPN securely connects private networks across untrusted networks using encrypted tunnels.

Core concepts include:

* IPsec and ESP.
* IKEv2 negotiation.
* Tunnel mode.
* Encryption and authentication.
* Static routing and BGP.
* Network address planning.
* Redundant VPN tunnels.
* MTU and fragmentation.
* VPN monitoring and troubleshooting.

AWS Site-to-Site VPN, Azure VPN Gateway, and Google Cloud VPN provide managed connectivity between cloud networks and external environments.

A production VPN should combine strong cryptography, non-overlapping address spaces, controlled routing, redundant connectivity, least-privilege firewall policies, and continuous monitoring.

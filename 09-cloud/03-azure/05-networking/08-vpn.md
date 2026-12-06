# Azure VPN

Azure Virtual Network VPN provides encrypted network connectivity between Azure virtual networks, remote users, and on-premises infrastructure.

A Virtual Private Network (VPN) establishes a secure communication tunnel over an existing IP network, typically the public internet.

Azure VPN services are commonly used to:

* Connect on-premises networks to Azure virtual networks.
* Connect multiple Azure virtual networks.
* Provide secure remote access to Azure resources.
* Support hybrid cloud architectures.
* Connect branch offices to cloud infrastructure.
* Encrypt traffic between geographically separated networks.

# 🗁 What Is a VPN?

A Virtual Private Network creates a protected communication path between network endpoints.

VPN traffic is encapsulated and encrypted so that data can travel securely over an untrusted network.

Example:

```text
Office Network
      |
      v
VPN Gateway
      |
      v
Encrypted VPN Tunnel
      |
      v
Azure VPN Gateway
      |
      v
Azure Virtual Network
```

Without a VPN, organizations may need to expose internal services directly to public networks or use other private connectivity solutions.

A VPN provides encrypted connectivity while preserving network-level communication between connected environments.

# 🗁 How VPN Works

A VPN establishes a tunnel between two endpoints.

The endpoints negotiate security parameters, authenticate each other, establish encryption keys, and exchange encrypted network traffic.

Azure VPN Gateway commonly uses IPsec and Internet Key Exchange (IKE) for site-to-site and point-to-site VPN connectivity.

```mermaid
sequenceDiagram
    participant Client as VPN Client
    participant Internet
    participant Gateway as Azure VPN Gateway
    participant VNet as Azure Virtual Network

    Client->>Gateway: Initiate VPN connection
    Gateway->>Client: Negotiate IKE parameters
    Client->>Gateway: Authenticate and establish security association
    Gateway->>Client: Confirm encrypted tunnel
    Client->>Gateway: Send encrypted network traffic
    Gateway->>VNet: Forward decrypted traffic
    VNet-->>Gateway: Return traffic
    Gateway-->>Client: Encrypted response
```

The exact negotiation process depends on the VPN type, protocol, authentication method, and configuration.

# 🗁 Azure VPN Gateway

Azure VPN Gateway is a managed Azure networking service that provides encrypted connectivity between Azure virtual networks and external networks.

It is deployed into a dedicated subnet named `GatewaySubnet` inside an Azure virtual network.

The gateway manages VPN connections and tunnel termination.

Common capabilities include:

* Site-to-site VPN.
* Point-to-site VPN.
* Virtual network-to-virtual network VPN.
* IPsec and IKE-based connectivity.
* Route-based VPN.
* Border Gateway Protocol support on supported configurations.
* Active-active gateway configurations.
* Multiple tunnels and connections, depending on SKU and configuration.

Azure VPN Gateway is different from Azure ExpressRoute.

VPN Gateway normally provides connectivity over the public internet using encrypted tunnels, whereas ExpressRoute provides private connectivity through an ExpressRoute connectivity provider.

# 🗁 VPN Gateway Architecture

A typical Azure VPN architecture contains:

* Azure virtual network.
* GatewaySubnet.
* Azure VPN Gateway.
* Local network gateway.
* VPN connection.
* On-premises VPN device.
* Encrypted tunnel.

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises Network"]
        LAN["Office Network"]
        Device["VPN Device"]
    end

    Internet["Public Internet"]

    subgraph Azure["Azure"]
        GatewaySubnet["GatewaySubnet"]
        VPNGateway["Azure VPN Gateway"]
        VNet["Azure Virtual Network"]
        VM["Application VM"]
    end

    LAN --> Device
    Device <-->|"IPsec VPN Tunnel"| Internet
    Internet <-->|"IPsec VPN Tunnel"| VPNGateway
    GatewaySubnet --> VPNGateway
    VPNGateway --> VNet
    VNet --> VM
```

# 🗁 VPN Gateway Types

Azure supports different VPN connection models.

| VPN type | Description | Common use |
|---|---|---|
| Site-to-Site | Connects an entire external network to Azure | Office-to-cloud connectivity |
| Point-to-Site | Connects individual remote clients to Azure | Remote employee access |
| VNet-to-VNet | Connects Azure virtual networks | Azure network communication |

These connection models address different connectivity requirements.

# 🗁 Site-to-Site VPN

A Site-to-Site (S2S) VPN connects an on-premises network to an Azure virtual network through an IPsec/IKE VPN tunnel.

It is commonly used by organizations that need to connect office infrastructure to cloud resources.

Example:

```text
Office Network:
192.168.10.0/24

Azure VNet:
10.100.0.0/16
```

The VPN tunnel allows authorized resources in both networks to communicate using their private IP addresses.

```mermaid
flowchart LR
    subgraph Office["Office Network"]
        PC["Office Computers"]
        Router["On-Premises VPN Router"]
    end

    Internet["Internet"]

    subgraph Azure["Azure"]
        VPN["Azure VPN Gateway"]
        VNet["Virtual Network"]
        VM["Private Virtual Machine"]
    end

    PC --> Router
    Router <-->|"Encrypted IPsec Tunnel"| Internet
    Internet <-->|"Encrypted IPsec Tunnel"| VPN
    VPN --> VNet
    VNet --> VM
```

**Important components**

* Azure VPN Gateway: Terminates the Azure side of the VPN tunnel.
* Local Network Gateway: Represents the on-premises VPN device and network addressing information.
* Connection resource: Defines the VPN connection between the two gateways.
* Shared key: A pre-shared secret used for authentication when configured with a PSK-based connection.

The on-premises VPN device must be configured with compatible tunnel parameters.

# 🗁 Point-to-Site VPN

A Point-to-Site (P2S) VPN connects an individual computer or remote client to an Azure virtual network.

It is useful when employees need secure access to internal cloud resources from remote locations.

Example:

```text
Remote Developer
       |
       v
VPN Client
       |
       v
Internet
       |
       v
Azure VPN Gateway
       |
       v
Azure Virtual Network
       |
       v
Private Application
```

Common P2S authentication options include:

* Microsoft Entra ID authentication.
* Certificate-based authentication.
* RADIUS authentication.

Supported authentication methods depend on the VPN configuration, gateway SKU, and client platform.

P2S VPN can use supported tunnel protocols such as OpenVPN, IKEv2, and SSTP, subject to platform and gateway compatibility.

# 🗁 Virtual Network-to-Virtual Network VPN

A VNet-to-VNet VPN connects two Azure virtual networks through VPN gateways.

It is useful when workloads are deployed in separate virtual networks and require encrypted connectivity.

Example:

```text
VNet A:
10.100.0.0/16

VNet B:
10.200.0.0/16
```

```mermaid
flowchart LR
    subgraph NetworkA["Azure VNet A"]
        VMA["Application A"]
        GW_A["VPN Gateway A"]
    end

    Internet["Azure Network / Internet Path"]

    subgraph NetworkB["Azure VNet B"]
        GW_B["VPN Gateway B"]
        VMB["Application B"]
    end

    VMA --> GW_A
    GW_A <-->|"VPN Tunnel"| Internet
    Internet <-->|"VPN Tunnel"| GW_B
    GW_B --> VMB
```

The address spaces must be planned so that routing is unambiguous and non-overlapping for the intended connectivity.

VNet peering is another option for connecting Azure virtual networks. It provides private network connectivity without requiring VPN gateways for the peering path.

# 🗁 Local Network Gateway

A Local Network Gateway is an Azure resource that represents an external network endpoint.

For a typical Site-to-Site connection, it stores information about:

* Public IP address of the on-premises VPN device.
* On-premises address prefixes.
* Optional BGP configuration.

Example:

```text
Name:
lng-office

Public IP:
198.51.100.20

Address Prefix:
192.168.10.0/24
```

The Local Network Gateway does not itself create a VPN tunnel. It provides the external network configuration used by the Azure VPN connection.

# 🗁 GatewaySubnet

`GatewaySubnet` is a dedicated subnet required by Azure VPN Gateway and other supported virtual network gateway deployments.

Example:

```text
Virtual Network:
10.100.0.0/16

Subnets:
10.100.1.0/24     snet-app
10.100.2.0/24     snet-database
10.100.255.0/27   GatewaySubnet
```

The subnet must be named exactly:

```text
GatewaySubnet
```

Important considerations:

* Use a sufficiently large subnet for the selected gateway configuration.
* Avoid deploying application workloads into GatewaySubnet.
* Do not associate an NSG with GatewaySubnet unless the required gateway configuration explicitly supports it.
* Avoid applying route table configurations that disrupt gateway operation.
* Reserve the subnet for virtual network gateway resources.

A `/27` is a commonly used starting size for many deployments, but the appropriate size depends on gateway type, scale, and future requirements.

# 🗁 VPN Gateway SKUs

Azure VPN Gateway offers multiple SKUs with different performance, feature, and scale characteristics.

SKU availability and capabilities can change, so select a currently supported SKU based on the official Azure gateway documentation.

Important selection factors include:

* Required throughput.
* Number of site-to-site connections.
* Number of point-to-site users.
* Tunnel type.
* Availability requirements.
* Active-active requirements.
* BGP support.
* Zone-redundancy requirements.

Do not select a gateway based only on its advertised throughput. Real-world performance also depends on encryption, packet size, network conditions, and workload characteristics.

# 🗁 Route-Based VPN

A route-based VPN uses routing decisions to determine which traffic is sent through a VPN tunnel.

It is the recommended model for most modern Azure VPN Gateway deployments.

Characteristics include:

* Uses IPsec tunnel interfaces.
* Supports dynamic routing with BGP on supported configurations.
* Supports multiple site-to-site connections.
* Supports VNet-to-VNet connectivity.
* Supports point-to-site VPN configurations.
* Provides greater flexibility for complex network architectures.

Route-based VPN is suitable for hybrid cloud networks and multi-site connectivity.

# 🗁 Policy-Based VPN

A policy-based VPN uses explicitly configured traffic selectors to determine which traffic is protected by the VPN tunnel.

It is generally associated with older VPN architectures and more restrictive interoperability requirements.

Characteristics include:

* Uses configured address and traffic selectors.
* Has more limited flexibility than route-based VPN.
* May be required for compatibility with certain external VPN devices.

Use policy-based VPN only when required by the external device or a specific interoperability scenario.

# 🗁 IPsec and IKE

IPsec is a suite of protocols that provides authentication, integrity, and encryption for IP network traffic.

IKE negotiates security associations and cryptographic parameters between VPN endpoints.

Common concepts include:

| Component | Purpose |
|---|---|
| IKE | Negotiates VPN security associations |
| IPsec | Protects network traffic |
| Encryption | Protects confidentiality |
| Integrity | Detects packet modification |
| Authentication | Verifies VPN peers |
| Security Association | Defines negotiated security parameters |
| Pre-shared key | Shared secret used for peer authentication |

Azure VPN Gateway supports IKE versions and cryptographic configurations according to the gateway and connection type.

Use secure, mutually compatible cryptographic settings.

# 🗁 Pre-Shared Keys

A pre-shared key (PSK) is a secret configured on both VPN endpoints.

It is used to authenticate VPN peers during tunnel establishment.

Example:

```text
Azure VPN Gateway:
  Shared Key = <strong-random-secret>

On-Premises VPN Device:
  Shared Key = <same-secret>
```

Both endpoints must use the same key.

Recommended practices:

* Generate a strong random secret.
* Store it in a secure secrets-management system.
* Avoid committing it to source control.
* Restrict access to the secret.
* Rotate it according to organizational policy.
* Never expose it in diagnostic logs or public documentation.

# 🗁 Border Gateway Protocol

Border Gateway Protocol (BGP) is a dynamic routing protocol that exchanges network reachability information between routing peers.

Azure VPN Gateway supports BGP on supported gateway configurations.

BGP is useful for:

* Advertising on-premises network prefixes.
* Learning Azure network routes.
* Supporting multiple branch offices.
* Handling route changes.
* Reducing manual route maintenance.
* Supporting complex hybrid architectures.

Example:

```text
On-Premises BGP Peer:
  192.168.10.1

Azure VPN Gateway BGP Peer:
  10.100.255.30

ASN:
  On-Premises: 65010
  Azure:       65515
```

These are illustrative values. Actual BGP peer addresses and autonomous system numbers depend on the deployed gateway configuration.

```mermaid
flowchart LR
    subgraph Office["On-Premises"]
        Router["BGP Router"]
        LAN["192.168.10.0/24"]
    end

    subgraph Azure["Azure"]
        Gateway["VPN Gateway"]
        VNet["10.100.0.0/16"]
    end

    Router <-->|"BGP Route Exchange over VPN"| Gateway
    LAN --> Router
    Gateway --> VNet
```

BGP exchanges routes; it does not replace IPsec encryption.

# 🗁 Active-Active VPN Gateway

An active-active VPN gateway configuration uses two gateway instances with separate public IP addresses.

Both instances can establish tunnels to supported external VPN devices.

Benefits include:

* Improved gateway availability.
* Redundant tunnel paths.
* Better resilience against individual instance failure.
* Support for redundant on-premises VPN devices.

```mermaid
flowchart TD
    Office["On-Premises Network"]
    Device1["VPN Device 1"]
    Device2["VPN Device 2"]

    subgraph Azure["Azure"]
        Gateway1["Gateway Instance 1"]
        Gateway2["Gateway Instance 2"]
        VNet["Virtual Network"]
    end

    Office --> Device1
    Office --> Device2
    Device1 <-->|"Tunnel 1"| Gateway1
    Device2 <-->|"Tunnel 2"| Gateway2
    Gateway1 --> VNet
    Gateway2 --> VNet
```

The external VPN devices must support the required redundant tunnel configuration.

Active-active deployment does not automatically guarantee application-level high availability. Workloads and routing must also tolerate connection failures.

# 🗁 Azure VPN Gateway vs ExpressRoute

Both services provide connectivity between external networks and Azure, but their connectivity models differ.

| Feature | VPN Gateway | ExpressRoute |
|---|---|---|
| Connectivity | Encrypted VPN tunnels | Private connectivity through a provider |
| Typical transport | Public internet | Provider network |
| Encryption | IPsec for supported VPN connections | Private transport; additional encryption can be configured where required |
| Setup | VPN device and gateway configuration | Provider circuit and connectivity configuration |
| Common use | Hybrid connectivity and remote access | Enterprise private connectivity |
| Internet dependency | Normally uses internet connectivity | Does not use public internet for the ExpressRoute private circuit |
| Predictability | Depends on internet conditions | Depends on provider circuit and service configuration |

A VPN Gateway and ExpressRoute can coexist in the same virtual network gateway architecture when supported and appropriately configured.

# 🗁 Creating a VPN Gateway Using Azure CLI

This lab creates the Azure-side infrastructure for a Site-to-Site VPN.

The example uses:

```text
Resource Group: rg-vpn-lab
Location: eastus
VNet: vnet-vpn
VNet Address: 10.100.0.0/16
GatewaySubnet: 10.100.255.0/27
```

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-vpn-lab \
  --location eastus
```

**Step 3: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-vpn-lab \
  --name vnet-vpn \
  --location eastus \
  --address-prefixes 10.100.0.0/16 \
  --subnet-name snet-app \
  --subnet-prefixes 10.100.1.0/24
```

**Step 4: Create GatewaySubnet**

```bash
az network vnet subnet create \
  --resource-group rg-vpn-lab \
  --vnet-name vnet-vpn \
  --name GatewaySubnet \
  --address-prefixes 10.100.255.0/27
```

**Step 5: Create a public IP address**

```bash
az network public-ip create \
  --resource-group rg-vpn-lab \
  --name pip-vpn-gateway \
  --location eastus \
  --allocation-method Static \
  --sku Standard
```

**Step 6: Create the VPN Gateway**

```bash
az network vnet-gateway create \
  --resource-group rg-vpn-lab \
  --name vng-vpn \
  --location eastus \
  --vnet vnet-vpn \
  --public-ip-addresses pip-vpn-gateway \
  --gateway-type Vpn \
  --vpn-type RouteBased \
  --sku VpnGw1 \
  --no-wait
```

Gateway deployment can take considerable time. Check its provisioning state before creating dependent resources.

```bash
az network vnet-gateway show \
  --resource-group rg-vpn-lab \
  --name vng-vpn \
  --query provisioningState \
  --output tsv
```

# 🗁 Creating a Local Network Gateway

A Local Network Gateway represents the external VPN endpoint.

For this example:

```text
On-Premises VPN Public IP:
198.51.100.20

On-Premises Address Prefix:
192.168.10.0/24
```

Create the resource:

```bash
az network local-gateway create \
  --resource-group rg-vpn-lab \
  --name lng-office \
  --location eastus \
  --gateway-ip-address 198.51.100.20 \
  --local-address-prefixes 192.168.10.0/24
```

The public IP address is illustrative. Replace it with the actual public IP address of the on-premises VPN device.

# 🗁 Creating a Site-to-Site VPN Connection

Create a VPN connection between the Azure VPN Gateway and Local Network Gateway.

```bash
az network vpn-connection create \
  --resource-group rg-vpn-lab \
  --name conn-office \
  --vnet-gateway1 vng-vpn \
  --local-gateway2 lng-office \
  --connection-type IPsec \
  --shared-key "<strong-random-secret>"
```

The same shared key must be configured on the external VPN device.

The external device must also use compatible IPsec and IKE settings.

# 🗁 Checking VPN Connection Status

Inspect the connection:

```bash
az network vpn-connection show \
  --resource-group rg-vpn-lab \
  --name conn-office \
  --output json
```

Check the connection status:

```bash
az network vpn-connection show \
  --resource-group rg-vpn-lab \
  --name conn-office \
  --query connectionStatus \
  --output tsv
```

Possible connection states include:

* Connected.
* Connecting.
* NotConnected.
* Unknown.

A connected state indicates that the VPN connection is established. It does not necessarily prove that every application route, firewall rule, or DNS configuration is correct.

# 🗁 Configuring Point-to-Site VPN

A Point-to-Site VPN requires additional gateway configuration.

Typical configuration elements include:

* VPN client address pool.
* Tunnel protocol.
* Authentication type.
* Root certificate or identity provider configuration.
* Client profile configuration.

Example address pool:

```text
172.20.0.0/24
```

The VPN client address pool must not overlap with the Azure virtual network, on-premises networks, or other connected address spaces.

A typical P2S configuration workflow is:

1. Deploy an Azure VPN Gateway.
2. Configure the P2S address pool.
3. Select a supported tunnel protocol.
4. Configure authentication.
5. Configure the required certificate or identity settings.
6. Save the gateway configuration.
7. Generate or download the VPN client profile.
8. Install and configure the VPN client.
9. Connect and verify access to Azure resources.

Example configuration command for a certificate-based P2S setup:

```bash
az network vnet-gateway update \
  --resource-group rg-vpn-lab \
  --name vng-vpn \
  --set vpnClientConfiguration.vpnClientAddressPool.addressPrefixes='["172.20.0.0/24"]'
```

This command sets the client address pool only. A complete P2S deployment also requires the appropriate authentication and tunnel configuration.

# 🗁 VPN Routing

Routing determines which traffic travels through the VPN tunnel.

For example:

```text
Azure VNet:
10.100.0.0/16

Office Network:
192.168.10.0/24
```

A route to `192.168.10.0/24` must direct traffic through the VPN gateway.

For Site-to-Site VPN, routes can be learned or configured using:

* Local Network Gateway address prefixes.
* User-defined routes where appropriate.
* BGP route advertisements.

For Point-to-Site VPN, the client must receive appropriate routes for the networks it should access.

# 🗁 VPN Security

VPN security protects network communication and restricts unauthorized access.

Important security controls include:

* Strong IKE and IPsec cryptographic settings.
* Secure authentication.
* Strong pre-shared keys where used.
* Certificate lifecycle management.
* Restricted VPN client address pools.
* Network Security Groups for workload access control.
* Least-privilege access to VPN resources.
* Monitoring of connection state and tunnel activity.
* Regular review of connected network prefixes.

VPN connectivity should not be treated as unrestricted authorization to access every resource in a connected network.

Use network segmentation and workload-level access controls to restrict communication.

# 🗁 VPN Monitoring

VPN Gateway monitoring helps operators identify connectivity failures and performance problems.

Useful monitoring information includes:

* Tunnel connection status.
* Gateway availability.
* Tunnel bandwidth.
* Packet throughput.
* Ingress and egress traffic.
* BGP route information.
* Diagnostic logs.
* Connection health.

Azure Network Watcher and Azure Monitor provide tools for network diagnostics and monitoring.

Enable diagnostic settings for supported VPN Gateway log categories and send them to an appropriate destination, such as Log Analytics.

# 🗁 VPN Troubleshooting

Common VPN problems include:

| Problem | Possible cause | Investigation |
|---|---|---|
| Tunnel does not connect | Incorrect public IP or peer configuration | Verify VPN endpoint configuration |
| Authentication fails | Incorrect shared key or certificate | Validate authentication settings |
| Tunnel connects but traffic fails | Missing route or firewall rule | Inspect routes and NSGs |
| Only one direction works | Asymmetric routing | Review route tables and return paths |
| Intermittent connectivity | Internet instability or tunnel negotiation issues | Inspect gateway and device logs |
| BGP routes missing | BGP peer configuration problem | Check ASN, peer IP, and BGP status |
| Remote client cannot connect | Client profile or authentication issue | Regenerate and inspect client configuration |
| DNS names do not resolve | DNS forwarding or resolver configuration | Test DNS separately |
| Address conflicts | Overlapping network prefixes | Review all connected address spaces |

# 🗁 Useful Troubleshooting Commands

Inspect VPN Gateway:

```bash
az network vnet-gateway show \
  --resource-group rg-vpn-lab \
  --name vng-vpn \
  --output json
```

Inspect VPN connections:

```bash
az network vpn-connection list \
  --resource-group rg-vpn-lab \
  --output table
```

Inspect a specific VPN connection:

```bash
az network vpn-connection show \
  --resource-group rg-vpn-lab \
  --name conn-office \
  --output json
```

Retrieve VPN connection statistics:

```bash
az network vpn-connection show \
  --resource-group rg-vpn-lab \
  --name conn-office \
  --query connectionStatus \
  --output tsv
```

Inspect learned routes on a supported gateway:

```bash
az network vnet-gateway list-learned-routes \
  --resource-group rg-vpn-lab \
  --name vng-vpn
```

Inspect BGP peer status where BGP is configured:

```bash
az network vnet-gateway list-bgp-peer-status \
  --resource-group rg-vpn-lab \
  --name vng-vpn
```

The gateway must support the relevant BGP functionality for these commands to provide useful information.

# 🗁 Best Practices

Recommended Azure VPN practices:

* Plan network address spaces before creating VPN connections.
* Avoid overlapping address prefixes.
* Use route-based VPN for modern deployments unless compatibility requires otherwise.
* Deploy an appropriately sized GatewaySubnet.
* Select a gateway SKU according to throughput and connection requirements.
* Use strong cryptographic configurations.
* Protect pre-shared keys and certificates.
* Use BGP where dynamic routing is beneficial.
* Configure redundant connectivity for critical environments.
* Monitor tunnel status and gateway metrics.
* Use NSGs to restrict workload access.
* Validate both forward and return routing paths.
* Test failover behavior.
* Document VPN endpoints and network prefixes.
* Keep VPN client profiles and device configurations updated.
* Separate VPN connectivity from application authorization.
* Review gateway and connection diagnostic logs regularly.

# 🗁 Practical Lab

**Objective:** Deploy an Azure VPN Gateway and configure the Azure-side resources for a Site-to-Site connection.

**Step 1: Create the resource group**

```bash
az group create \
  --name rg-vpn-practice \
  --location eastus
```

**Step 2: Create the virtual network**

```bash
az network vnet create \
  --resource-group rg-vpn-practice \
  --name vnet-practice \
  --location eastus \
  --address-prefixes 10.120.0.0/16 \
  --subnet-name snet-app \
  --subnet-prefixes 10.120.1.0/24
```

**Step 3: Create GatewaySubnet**

```bash
az network vnet subnet create \
  --resource-group rg-vpn-practice \
  --vnet-name vnet-practice \
  --name GatewaySubnet \
  --address-prefixes 10.120.255.0/27
```

**Step 4: Create a public IP**

```bash
az network public-ip create \
  --resource-group rg-vpn-practice \
  --name pip-practice-vpn \
  --location eastus \
  --allocation-method Static \
  --sku Standard
```

**Step 5: Deploy the VPN Gateway**

```bash
az network vnet-gateway create \
  --resource-group rg-vpn-practice \
  --name vng-practice \
  --location eastus \
  --vnet vnet-practice \
  --public-ip-addresses pip-practice-vpn \
  --gateway-type Vpn \
  --vpn-type RouteBased \
  --sku VpnGw1 \
  --no-wait
```

**Step 6: Check gateway deployment**

```bash
az network vnet-gateway show \
  --resource-group rg-vpn-practice \
  --name vng-practice \
  --query provisioningState \
  --output tsv
```

**Step 7: Create a Local Network Gateway**

Use an actual external VPN device public IP and network prefix in a real deployment.

```bash
az network local-gateway create \
  --resource-group rg-vpn-practice \
  --name lng-practice \
  --location eastus \
  --gateway-ip-address 198.51.100.25 \
  --local-address-prefixes 192.168.20.0/24
```

**Step 8: Create a VPN connection**

```bash
az network vpn-connection create \
  --resource-group rg-vpn-practice \
  --name conn-practice \
  --vnet-gateway1 vng-practice \
  --local-gateway2 lng-practice \
  --connection-type IPsec \
  --shared-key "<strong-random-secret>"
```

The connection will not become operational until the external VPN device is configured with matching parameters and a reachable public endpoint.

**Step 9: Inspect the connection**

```bash
az network vpn-connection show \
  --resource-group rg-vpn-practice \
  --name conn-practice \
  --output json
```

**Step 10: Clean up**

```bash
az group delete \
  --name rg-vpn-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is a Virtual Private Network?
2. How does a VPN tunnel protect network traffic?
3. What is Azure VPN Gateway?
4. What is the purpose of GatewaySubnet?
5. What is a Site-to-Site VPN?
6. What is a Point-to-Site VPN?
7. What is a VNet-to-VNet VPN?
8. What is a Local Network Gateway?
9. What is the difference between route-based and policy-based VPN?
10. What are IPsec and IKE?
11. What is a pre-shared key?
12. What is BGP?
13. What is an active-active VPN Gateway?
14. How does Azure VPN Gateway differ from ExpressRoute?
15. Why should connected network address spaces not overlap?
16. How does Azure VPN Gateway learn external routes?
17. What information is required to configure a Site-to-Site VPN?
18. How can a VPN connection be monitored?
19. What can cause a tunnel to connect while application traffic still fails?
20. How would you troubleshoot missing BGP routes?
21. Why is network segmentation important for VPN-connected environments?
22. How would you design redundant connectivity for a critical hybrid cloud environment?

# 🗁 Official Documentation

* [Azure VPN Gateway Overview](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
* [Site-to-Site VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/tutorial-site-to-site-portal)
* [Point-to-Site VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/point-to-site-about)
* [VNet-to-VNet VPN](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-howto-vnet-vnet-cli)
* [VPN Gateway SKUs](https://learn.microsoft.com/azure/vpn-gateway/about-gateway-skus)
* [VPN Gateway Configuration Settings](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)
* [VPN Gateway BGP](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-bgp-overview)
* [VPN Gateway Active-Active](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-activeactive-rm-powershell)
* [VPN Gateway Troubleshooting](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-troubleshoot-site-to-site-cannot-connect)
* [Azure VPN Gateway CLI Reference](https://learn.microsoft.com/cli/azure/network/vnet-gateway)
* [Azure VPN Connection CLI Reference](https://learn.microsoft.com/cli/azure/network/vpn-connection)

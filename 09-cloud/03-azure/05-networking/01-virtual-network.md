# Azure Virtual Network

Azure Virtual Network (VNet) is the fundamental networking service in Microsoft Azure. It enables Azure resources to communicate with one another, with on-premises infrastructure, and with external networks through controlled connectivity.

A VNet provides an isolated network environment in Azure. It allows administrators and architects to design network topologies, assign private IP address ranges, divide networks into subnets, configure routing, and apply network security policies.

Azure Virtual Networks are commonly used for:

* Connecting virtual machines.
* Hosting multi-tier applications.
* Connecting application services to private resources.
* Deploying database servers with private connectivity.
* Building hub-and-spoke network architectures.
* Connecting on-premises networks to Azure.
* Implementing network segmentation.
* Establishing hybrid cloud environments.

# 🗁 What Is an Azure Virtual Network?

An Azure Virtual Network is a logically isolated network within an Azure subscription.

It provides private IP address space using CIDR notation.

For example:

```text
VNet Name: vnet-production
Address Space: 10.0.0.0/16
```

The address space can be divided into smaller subnetworks:

```text
VNet: 10.0.0.0/16

├── Application Subnet: 10.0.1.0/24
├── Database Subnet:    10.0.2.0/24
└── Management Subnet:  10.0.3.0/24
```

Each subnet provides a logical network segment for organizing Azure resources.

```mermaid
flowchart TD
    VNet["Azure Virtual Network<br/>10.0.0.0/16"]

    AppSubnet["Application Subnet<br/>10.0.1.0/24"]
    DBSubnet["Database Subnet<br/>10.0.2.0/24"]
    MgmtSubnet["Management Subnet<br/>10.0.3.0/24"]

    AppVM["Application VM"]
    DBVM["Database VM"]
    AdminVM["Management VM"]

    VNet --> AppSubnet
    VNet --> DBSubnet
    VNet --> MgmtSubnet

    AppSubnet --> AppVM
    DBSubnet --> DBVM
    MgmtSubnet --> AdminVM
```

# 🗁 Virtual Network Characteristics

Important characteristics of Azure Virtual Networks include:

**Isolation**

A VNet provides an isolated networking environment for Azure resources.

**Private IP Addressing**

Resources can communicate using private IP addresses assigned from the VNet address space.

**Subnetting**

A VNet can be divided into multiple subnets for network segmentation.

**Routing**

Azure automatically provides system routes. Custom route tables can override or supplement routing behavior.

**Network Security**

Network Security Groups (NSGs) can control inbound and outbound traffic.

**Connectivity**

VNets can connect to other VNets and on-premises networks through supported networking services.

**Regional Scope**

A standard VNet is associated with one Azure region. Global VNet peering and other connectivity services allow communication across regions.

# 🗁 VNet Architecture

A typical Azure network architecture contains several components.

| Component | Purpose |
|---|---|
| Virtual Network | Provides an isolated network |
| Address Space | Defines the private IP address range |
| Subnet | Divides the VNet into smaller network segments |
| Network Interface | Connects a virtual machine to a network |
| Private IP | Provides internal addressing |
| Public IP | Provides public-facing addressing when configured |
| Network Security Group | Filters network traffic |
| Route Table | Controls custom network routing |
| Virtual Network Gateway | Provides VPN or ExpressRoute connectivity |

A simplified architecture:

```mermaid
flowchart TD
    Internet["Internet"]
    PublicIP["Public IP"]
    VNet["Azure Virtual Network"]
    NSG["Network Security Group"]

    AppSubnet["Application Subnet"]
    DBSubnet["Database Subnet"]

    AppVM["Application Virtual Machine"]
    DBVM["Database Virtual Machine"]

    Internet --> PublicIP
    PublicIP --> NSG
    NSG --> AppSubnet

    VNet --> AppSubnet
    VNet --> DBSubnet

    AppSubnet --> AppVM
    DBSubnet --> DBVM

    AppVM -->|Private communication| DBVM
```

# 🗁 Address Space

An address space defines the IP address ranges available inside a VNet.

Azure supports IPv4 and, for supported configurations, IPv6 addressing.

An IPv4 address range is commonly expressed using CIDR notation.

Example:

```text
10.0.0.0/16
```

The `/16` prefix indicates that the first 16 bits represent the network portion.

This address space contains 65,536 IPv4 addresses before subnet-specific reservations and allocation constraints are considered.

Other private IPv4 address ranges commonly used in Azure include:

| Private range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These ranges are defined for private network use.

# 🗁 CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

It represents an IP network using an address and a prefix length.

Examples:

| CIDR | Total IPv4 addresses |
|---|---:|
| 10.0.0.0/8 | 16,777,216 |
| 10.0.0.0/16 | 65,536 |
| 10.0.0.0/24 | 256 |
| 10.0.0.0/25 | 128 |
| 10.0.0.0/26 | 64 |
| 10.0.0.0/27 | 32 |

A smaller prefix number represents a larger address range.

For example:

```text
10.0.0.0/16
```

contains more addresses than:

```text
10.0.0.0/24
```

# 🗁 IP Address Planning

Careful IP address planning is essential when designing Azure networks.

Consider the following design:

```text
Production VNet: 10.10.0.0/16

Application:     10.10.1.0/24
Database:        10.10.2.0/24
Management:      10.10.3.0/24
Private Endpoints: 10.10.4.0/24
```

A good address plan should:

* Avoid overlapping address ranges.
* Reserve sufficient space for future subnets.
* Account for on-premises network ranges.
* Account for peered VNets.
* Consider VPN and ExpressRoute connectivity.
* Reserve dedicated address ranges for specialized services.
* Document all allocated prefixes.

Overlapping address spaces can prevent straightforward VNet peering and create routing conflicts in hybrid networks.

# 🗁 Creating a Virtual Network Using Azure Portal

The Azure Portal provides a graphical interface for creating and configuring VNets.

Procedure:

1. Sign in to the Azure Portal.
2. Open **Virtual Networks**.
3. Select **Create**.
4. Choose the Azure subscription.
5. Select a resource group.
6. Enter the VNet name.
7. Select an Azure region.
8. Configure the IPv4 address space.
9. Add one or more subnets.
10. Review the configuration.
11. Select **Create**.

Example configuration:

| Setting | Value |
|---|---|
| Name | `vnet-production` |
| Resource Group | `rg-networking` |
| Region | `East US` |
| Address Space | `10.10.0.0/16` |
| Application Subnet | `10.10.1.0/24` |
| Database Subnet | `10.10.2.0/24` |

The VNet and its subnets become available after deployment completes.

# 🗁 Creating a Virtual Network Using Azure CLI

Azure CLI can create and manage VNets from a terminal.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Select a subscription**

```bash
az account list --output table
```

```bash
az account set \
  --subscription "YOUR-SUBSCRIPTION-ID"
```

**Step 3: Create a resource group**

```bash
az group create \
  --name rg-networking \
  --location eastus
```

**Step 4: Create a VNet**

```bash
az network vnet create \
  --resource-group rg-networking \
  --name vnet-production \
  --location eastus \
  --address-prefixes 10.10.0.0/16
```

**Step 5: Inspect the VNet**

```bash
az network vnet show \
  --resource-group rg-networking \
  --name vnet-production \
  --output table
```

**Step 6: List VNets**

```bash
az network vnet list \
  --resource-group rg-networking \
  --output table
```

# 🗁 Creating Subnets

A subnet divides a VNet address space into smaller logical networks.

For example:

```text
VNet: 10.10.0.0/16

Application Subnet: 10.10.1.0/24
Database Subnet:    10.10.2.0/24
Management Subnet:  10.10.3.0/24
```

Create an application subnet:

```bash
az network vnet subnet create \
  --resource-group rg-networking \
  --vnet-name vnet-production \
  --name snet-application \
  --address-prefixes 10.10.1.0/24
```

Create a database subnet:

```bash
az network vnet subnet create \
  --resource-group rg-networking \
  --vnet-name vnet-production \
  --name snet-database \
  --address-prefixes 10.10.2.0/24
```

Create a management subnet:

```bash
az network vnet subnet create \
  --resource-group rg-networking \
  --vnet-name vnet-production \
  --name snet-management \
  --address-prefixes 10.10.3.0/24
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-networking \
  --vnet-name vnet-production \
  --output table
```

# 🗁 Virtual Network Communication

Resources within the same VNet can communicate using private IP addresses, subject to applicable network security rules and routing configuration.

For example:

```mermaid
flowchart LR
    App["Application VM<br/>10.10.1.4"]
    DB["Database VM<br/>10.10.2.4"]
    Admin["Management VM<br/>10.10.3.4"]

    App <-->|Private IP| DB
    Admin <-->|Private IP| App
    Admin <-->|Private IP| DB
```

Communication is controlled by:

* Network Security Groups.
* User-defined routes.
* Network virtual appliances.
* Guest operating system firewalls.
* Application-level access controls.

Being in the same VNet does not mean every connection is automatically permitted by every security layer.

# 🗁 Virtual Network Peering

VNet peering connects two Azure Virtual Networks through Microsoft's private network infrastructure.

Peered VNets can communicate using private IP addresses.

Common use cases include:

* Connecting application and shared-services VNets.
* Connecting development and testing environments.
* Connecting networks across subscriptions.
* Connecting VNets across Azure regions.

```mermaid
flowchart TD
    VNetA["VNet A<br/>10.10.0.0/16"]
    VNetB["VNet B<br/>10.20.0.0/16"]
    Peering["VNet Peering"]

    VNetA <-->|Private connectivity| Peering
    Peering <-->|Private connectivity| VNetB
```

VNet peering has important characteristics:

* Peering is not transitive by default.
* Peered VNets must have non-overlapping address spaces.
* Peering can connect VNets in the same or different Azure regions.
* Network security rules still apply.
* Gateway transit can be configured for supported hub-and-spoke scenarios.

# 🗁 Global Virtual Network Peering

Global VNet peering connects VNets located in different Azure regions.

Example:

```mermaid
flowchart TD
    East["East US VNet<br/>10.10.0.0/16"]
    West["West Europe VNet<br/>10.20.0.0/16"]

    East <-->|Global VNet Peering| West
```

It enables private connectivity between regional network environments.

Typical scenarios include:

* Multi-region applications.
* Cross-region shared services.
* Regional application deployments.
* Distributed development environments.

# 🗁 Network Security Integration

A VNet can use Network Security Groups to control inbound and outbound traffic.

An NSG contains security rules that evaluate traffic based on properties such as:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Protocol.
* Direction.
* Priority.
* Allow or deny action.

Example security design:

```mermaid
flowchart TD
    Internet["Internet"]
    AppSubnet["Application Subnet"]
    DBSubnet["Database Subnet"]
    NSGApp["Application NSG"]
    NSGDB["Database NSG"]
    App["Application VM"]
    DB["Database VM"]

    Internet --> NSGApp
    NSGApp --> AppSubnet
    AppSubnet --> App

    App -->|TCP 3306| NSGDB
    NSGDB --> DBSubnet
    DBSubnet --> DB
```

The application subnet might allow HTTPS traffic from approved sources, while the database subnet permits database traffic only from the application subnet.

# 🗁 Custom DNS Configuration

Azure VNets provide Azure-provided DNS by default.

You can configure a VNet to use custom DNS servers when applications require:

* On-premises DNS resolution.
* Internal DNS zones.
* Custom domain resolution.
* Centralized DNS infrastructure.

Custom DNS settings can be configured at the VNet level.

When DNS server settings change, affected virtual machines may need to renew their DHCP leases or restart to receive the updated configuration.

Private DNS Zones can also be linked to VNets to provide private name resolution for supported Azure services and resources.

# 🗁 VNet Integration with Azure Services

Several Azure services integrate with Virtual Networks.

Examples include:

| Azure service | Networking integration |
|---|---|
| Azure Virtual Machines | Direct VNet connectivity |
| Azure Database for MySQL | Private networking options |
| Azure Database for PostgreSQL | Private networking options |
| Azure SQL Database | Private endpoints and supported VNet connectivity features |
| Azure App Service | VNet integration and private endpoints |
| Azure Functions | Supported VNet integration options |
| Azure Kubernetes Service | VNet-integrated cluster networking |
| Azure Storage | Private endpoints and network access controls |

The exact integration model differs by service. VNet integration, private endpoints, and subnet delegation are distinct networking mechanisms.

# 🗁 Hybrid Connectivity

Azure Virtual Networks can connect to on-premises networks.

Common connectivity technologies include:

**Site-to-Site VPN**

Creates an encrypted connection between an on-premises VPN device and an Azure Virtual Network Gateway.

**Point-to-Site VPN**

Allows individual client devices to connect to an Azure virtual network.

**ExpressRoute**

Provides private connectivity between on-premises infrastructure and Microsoft cloud services through an ExpressRoute provider.

```mermaid
flowchart TD
    OnPrem["On-Premises Network"]
    VPN["VPN Gateway or ExpressRoute"]
    Azure["Azure Virtual Network"]
    App["Azure Application"]
    DB["Azure Database"]

    OnPrem --> VPN
    VPN --> Azure
    Azure --> App
    Azure --> DB
```

The appropriate connectivity method depends on security requirements, throughput, availability, latency, and operational complexity.

# 🗁 Hub-and-Spoke Architecture

Hub-and-spoke is a common Azure network topology.

The hub VNet contains shared networking services, while spoke VNets host individual workloads.

Hub services may include:

* Azure Firewall.
* VPN Gateway.
* ExpressRoute Gateway.
* DNS infrastructure.
* Network virtual appliances.
* Shared management services.

Spoke VNets may contain:

* Application environments.
* Database environments.
* Development workloads.
* Testing workloads.
* Production workloads.

```mermaid
flowchart TD
    Hub["Hub VNet"]
    Firewall["Azure Firewall"]
    Gateway["VPN / ExpressRoute Gateway"]

    Spoke1["Production Spoke"]
    Spoke2["Development Spoke"]
    Spoke3["Shared Services Spoke"]

    App1["Production Applications"]
    App2["Development Applications"]
    Shared["Shared Infrastructure"]

    Hub --> Firewall
    Hub --> Gateway

    Hub <-->|Peering| Spoke1
    Hub <-->|Peering| Spoke2
    Hub <-->|Peering| Spoke3

    Spoke1 --> App1
    Spoke2 --> App2
    Spoke3 --> Shared
```

VNet peering is not transitive. If spoke-to-spoke communication must pass through a hub, configure appropriate routing and network appliances.

# 🗁 Network Monitoring

Azure provides networking diagnostics and monitoring capabilities.

Useful tools include:

* Network Watcher.
* Connection Monitor.
* IP Flow Verify.
* Next Hop.
* Effective Security Rules.
* Network topology.
* NSG diagnostics.
* Azure Monitor metrics.

These tools help investigate connectivity and routing issues.

For example, Network Watcher can help determine whether a network security rule blocks a connection or which next hop Azure selects for a destination.

# 🗁 Inspecting Effective Routes

Effective routes show the routes applied to a virtual machine's network interface.

Use Azure CLI to inspect the routes:

```bash
az network nic show-effective-route-table \
  --resource-group rg-networking \
  --name nic-application-vm \
  --output table
```

This helps diagnose:

* Missing routes.
* Incorrect user-defined routes.
* Unexpected next hops.
* Route propagation issues.
* Connectivity failures.

The network interface name must match an existing NIC.

# 🗁 Modifying a Virtual Network

Additional address prefixes can be added to an existing VNet when the network design requires expansion.

Example:

```bash
az network vnet update \
  --resource-group rg-networking \
  --name vnet-production \
  --address-prefixes 10.10.0.0/16 10.11.0.0/16
```

When modifying address spaces, ensure that the change does not conflict with existing subnets, peer networks, VPN-connected networks, or other connected address ranges.

# 🗁 Deleting a Virtual Network

A VNet cannot be deleted while dependent resources or configurations prevent deletion.

Before removing a VNet, review:

* Attached network interfaces.
* Virtual machines.
* Subnets.
* Private endpoints.
* Peering connections.
* VPN gateways.
* Network virtual appliances.
* Other dependent resources.

Delete the VNet:

```bash
az network vnet delete \
  --resource-group rg-networking \
  --name vnet-production
```

Deleting a VNet removes its network configuration. It does not automatically delete every resource that was previously connected to it.

# 🗁 Troubleshooting Virtual Networks

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot reach another VM | NSG or route configuration | Inspect effective security rules and routes |
| VNet peering fails | Address-space overlap | Review both VNet address spaces |
| DNS resolution fails | Incorrect DNS configuration | Check DNS server settings and name resolution |
| On-premises network cannot reach Azure | VPN or routing problem | Inspect gateway, connection, and route configuration |
| Application cannot access a private database | DNS or private network configuration | Verify private DNS, subnet, and connectivity |
| Internet connectivity fails | Egress routing or security configuration | Inspect effective routes and outbound rules |
| Unexpected network path | User-defined route | Inspect the effective route table |
| Subnet creation fails | Invalid or overlapping prefix | Review VNet and subnet CIDR ranges |
| Peered resources cannot communicate | Peering or security configuration | Check peering status, NSGs, and routes |

A systematic troubleshooting sequence is:

```mermaid
flowchart TD
    Start["Connectivity Problem"]
    DNS["Check DNS Resolution"]
    IP["Check Source and Destination IPs"]
    Routes["Inspect Effective Routes"]
    NSG["Inspect Effective Security Rules"]
    Firewall["Check Guest and Network Firewalls"]
    Test["Test Connectivity"]
    Resolve["Identify and Correct the Cause"]

    Start --> DNS
    DNS --> IP
    IP --> Routes
    Routes --> NSG
    NSG --> Firewall
    Firewall --> Test
    Test --> Resolve
```

# 🗁 Best Practices

Recommended Azure Virtual Network practices include:

* Plan IP address ranges before deployment.
* Avoid overlapping CIDR ranges.
* Separate workloads into logical subnets.
* Apply least-privilege network security rules.
* Use private connectivity for sensitive services.
* Document subnet allocations.
* Design hub-and-spoke networks for centralized connectivity when appropriate.
* Monitor network performance and connectivity.
* Review effective routes and security rules during troubleshooting.
* Use private DNS for private service name resolution.
* Plan for future network expansion.
* Restrict administrative access.
* Use Network Watcher for network diagnostics.
* Review peering and gateway configuration regularly.

# 🗁 Practical Lab

**Objective:** Create an Azure Virtual Network with multiple subnets and inspect its configuration using Azure CLI.

**Step 1: Sign in to Azure**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-vnet-lab \
  --location eastus
```

**Step 3: Create the VNet**

```bash
az network vnet create \
  --resource-group rg-vnet-lab \
  --name vnet-lab \
  --location eastus \
  --address-prefixes 10.50.0.0/16
```

**Step 4: Create the application subnet**

```bash
az network vnet subnet create \
  --resource-group rg-vnet-lab \
  --vnet-name vnet-lab \
  --name snet-app \
  --address-prefixes 10.50.1.0/24
```

**Step 5: Create the database subnet**

```bash
az network vnet subnet create \
  --resource-group rg-vnet-lab \
  --vnet-name vnet-lab \
  --name snet-db \
  --address-prefixes 10.50.2.0/24
```

**Step 6: Create the management subnet**

```bash
az network vnet subnet create \
  --resource-group rg-vnet-lab \
  --vnet-name vnet-lab \
  --name snet-management \
  --address-prefixes 10.50.3.0/24
```

**Step 7: List the subnets**

```bash
az network vnet subnet list \
  --resource-group rg-vnet-lab \
  --vnet-name vnet-lab \
  --output table
```

**Step 8: Inspect the VNet address space**

```bash
az network vnet show \
  --resource-group rg-vnet-lab \
  --name vnet-lab \
  --query "{name:name,addressSpace:addressSpace.addressPrefixes,subnets:subnets[].name}" \
  --output json
```

**Step 9: Add another address prefix**

```bash
az network vnet update \
  --resource-group rg-vnet-lab \
  --name vnet-lab \
  --address-prefixes 10.50.0.0/16 10.51.0.0/16
```

**Step 10: Verify the address space**

```bash
az network vnet show \
  --resource-group rg-vnet-lab \
  --name vnet-lab \
  --query addressSpace.addressPrefixes \
  --output table
```

**Step 11: Clean up**

```bash
az group delete \
  --name rg-vnet-lab \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure Virtual Network?
2. Why is a VNet considered logically isolated?
3. What is an address space?
4. What does CIDR notation represent?
5. What is the difference between a VNet and a subnet?
6. Why should IP address ranges be planned before deployment?
7. What happens when two peered VNets have overlapping address spaces?
8. What is VNet peering?
9. What is the difference between regional and global VNet peering?
10. Why is VNet peering not considered transitive?
11. What is a Network Security Group?
12. What is the purpose of a custom route table?
13. What is the difference between public and private IP addressing?
14. What is Azure-provided DNS?
15. When should custom DNS servers be configured?
16. What is the purpose of a Virtual Network Gateway?
17. What is the difference between Site-to-Site VPN and Point-to-Site VPN?
18. What is ExpressRoute?
19. How does a hub-and-spoke architecture organize Azure networks?
20. Which Network Watcher tools can help diagnose connectivity problems?

# 🗁 Official Documentation

* [Azure Virtual Network Overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)
* [Create a Virtual Network](https://learn.microsoft.com/azure/virtual-network/quick-create-portal)
* [Azure CLI Virtual Network Reference](https://learn.microsoft.com/cli/azure/network/vnet)
* [Azure CLI Subnet Reference](https://learn.microsoft.com/cli/azure/network/vnet/subnet)
* [Virtual Network Address Spaces](https://learn.microsoft.com/azure/virtual-network/manage-virtual-network)
* [Virtual Network Peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
* [Global VNet Peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
* [Network Security Groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
* [Azure Virtual Network Routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
* [Azure DNS](https://learn.microsoft.com/azure/dns/dns-overview)
* [Private DNS Zones](https://learn.microsoft.com/azure/dns/private-dns-overview)
* [VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
* [ExpressRoute](https://learn.microsoft.com/azure/expressroute/expressroute-introduction)
* [Hub-and-Spoke Network Topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke)
* [Azure Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)

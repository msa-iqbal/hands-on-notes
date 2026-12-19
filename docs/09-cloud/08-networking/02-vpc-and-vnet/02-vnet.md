# Azure Virtual Network (VNet)

Azure Virtual Network (VNet) is the fundamental private networking service in Microsoft Azure. It enables Azure resources to communicate securely with one another, the internet, and on-premises networks.

A VNet provides an isolated network boundary with configurable IP address spaces, subnets, routing, DNS settings, and network security controls.

It serves as the networking foundation for Azure Virtual Machines, App Services with VNet integration, Azure Kubernetes Service, databases, private endpoints, and other Azure services.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Azure Virtual Network architecture.
* Create and configure a VNet.
* Design IPv4 and IPv6 address spaces.
* Understand VNet subnets and delegation.
* Configure VNet peering.
* Understand network security groups.
* Configure custom DNS settings.
* Understand service endpoints and private endpoints.
* Connect Azure networks to on-premises infrastructure.
* Troubleshoot common VNet connectivity problems.

# 🗁 What Is an Azure Virtual Network?

An Azure Virtual Network is a logically isolated network in Azure that allows resources to communicate using private IP addresses.

A VNet provides:

* Private IP address spaces.
* Subnet segmentation.
* Network security groups.
* User-defined routes.
* DNS configuration.
* VNet peering.
* Service endpoints.
* Private endpoints.
* VPN and ExpressRoute connectivity.

A VNet is scoped to an Azure subscription and region. It can span Availability Zones within its region, but it does not directly span multiple Azure regions. Global VNet connectivity can be established through VNet peering or other connectivity services.

```mermaid
flowchart TD
    Azure["Azure Subscription"] --> Region["Azure Region"]
    Region --> VNet["Virtual Network"]
    VNet --> S1["Web Subnet"]
    VNet --> S2["Application Subnet"]
    VNet --> S3["Database Subnet"]
    S1 --> Web["Web VMs"]
    S2 --> App["Application Services"]
    S3 --> DB["Database Services"]
```

# 🗁 Azure VNet Architecture

A typical Azure architecture separates workloads into dedicated subnets.

```mermaid
flowchart TD
    Internet["Internet"] --> Gateway["Application Gateway"]
    Gateway --> VNet["Azure Virtual Network"]
    VNet --> WebSubnet["Web Subnet"]
    VNet --> AppSubnet["Application Subnet"]
    VNet --> DBSubnet["Database Subnet"]
    WebSubnet --> WebVM["Web Virtual Machines"]
    AppSubnet --> AppVM["Application Virtual Machines"]
    DBSubnet --> DB["Private Database"]
    AppVM --> DB
```

The VNet provides the private network boundary. Subnets divide the address space, while routing and security policies control communication.

# 🗁 VNet Address Spaces

Every VNet requires an address space.

Example:

```text
VNet: 10.10.0.0/16
```

This address space contains 65,536 IPv4 addresses.

You can configure multiple address prefixes within a VNet when necessary, subject to Azure constraints.

Example network plan:

| Network | CIDR |
|---|---|
| VNet | `10.10.0.0/16` |
| Web subnet | `10.10.1.0/24` |
| Application subnet | `10.10.2.0/24` |
| Database subnet | `10.10.3.0/24` |
| Management subnet | `10.10.4.0/24` |

Address planning should account for:

* Existing Azure VNets.
* On-premises networks.
* VPN-connected networks.
* ExpressRoute-connected networks.
* Peered VNets.
* Future network expansion.

Overlapping address spaces can prevent or complicate private network connectivity, particularly with peering and hybrid connectivity.

# 🗁 Azure Reserved IP Addresses

Azure reserves five IPv4 addresses in each subnet.

For example, in `10.10.1.0/24`:

| Address | Purpose |
|---|---|
| `10.10.1.0` | Network address |
| `10.10.1.1` | Reserved by Azure for the default gateway |
| `10.10.1.2` | Reserved by Azure for mapping to Azure DNS |
| `10.10.1.3` | Reserved by Azure for mapping to Azure DNS |
| `10.10.1.255` | Reserved broadcast address |

Azure does not support IPv4 broadcast within a VNet, but the final address is reserved.

A `/24` subnet therefore has 251 addresses available for resource assignment under this reservation model.

# 🗁 Creating a VNet Using Azure Portal

You can create a VNet through the Azure Portal.

**Steps**

1. Sign in to the Azure Portal.
2. Search for **Virtual networks**.
3. Select **Create**.
4. Choose the subscription.
5. Select or create a resource group.
6. Enter a VNet name.
7. Select an Azure region.
8. Configure the IPv4 address space.
9. Add one or more subnets.
10. Configure optional security and connectivity settings.
11. Review the configuration.
12. Select **Create**.

Example configuration:

```text
Resource Group: rg-network-lab
VNet Name: production-vnet
Region: East US
Address Space: 10.10.0.0/16

Subnets:
  web-subnet: 10.10.1.0/24
  app-subnet: 10.10.2.0/24
  db-subnet: 10.10.3.0/24
```

# 🗁 Creating a VNet Using Azure CLI

First, sign in:

```bash
az login
```

List available subscriptions:

```bash
az account list --output table
```

Select a subscription:

```bash
az account set \
  --subscription "<SUBSCRIPTION_ID>"
```

Create a resource group:

```bash
az group create \
  --name rg-network-lab \
  --location eastus
```

Create a VNet:

```bash
az network vnet create \
  --resource-group rg-network-lab \
  --name production-vnet \
  --location eastus \
  --address-prefixes 10.10.0.0/16
```

Create a subnet:

```bash
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name web-subnet \
  --address-prefixes 10.10.1.0/24
```

Create additional subnets:

```bash
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name app-subnet \
  --address-prefixes 10.10.2.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name db-subnet \
  --address-prefixes 10.10.3.0/24
```

List VNets:

```bash
az network vnet list \
  --output table
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --output table
```

# 🗁 VNet Subnets

A subnet divides a VNet address space into smaller network segments.

Subnets provide logical organization and allow security policies, route tables, and service-specific configurations to be applied at subnet scope.

Example:

```text
production-vnet: 10.10.0.0/16

web-subnet: 10.10.1.0/24
app-subnet: 10.10.2.0/24
db-subnet: 10.10.3.0/24
```

Azure resources are deployed into subnets according to the requirements of each service.

Some Azure services require dedicated subnets or subnet delegation.

# 🗁 Subnet Delegation

Subnet delegation allows a specific Azure service to create service-specific resources within a subnet and apply required network configuration.

Examples include:

* Azure App Service regional VNet integration.
* Azure Container Instances.
* Azure Database services that support delegated subnet deployment.

Delegation is not the same as subnet isolation. It grants a service permission to manage certain network configurations associated with that subnet.

A delegated subnet may have service-specific requirements, including restrictions on which other resources can share it.

# 🗁 VNet DNS Configuration

Azure VNets support two primary DNS configuration options:

**Azure-provided DNS**

Azure provides name resolution for supported Azure resources using its internal DNS infrastructure.

**Custom DNS servers**

You can configure custom DNS server addresses at VNet scope.

Examples include:

* Domain controllers.
* Private DNS forwarding servers.
* DNS appliances.
* Centralized enterprise DNS services.

Configure DNS servers using Azure CLI:

```bash
az network vnet update \
  --resource-group rg-network-lab \
  --name production-vnet \
  --dns-servers 10.10.0.10 10.10.0.11
```

To use Azure-provided DNS again, clear the custom DNS server configuration:

```bash
az network vnet update \
  --resource-group rg-network-lab \
  --name production-vnet \
  --dns-servers
```

Existing virtual machines may need to renew their network configuration or restart to use updated DNS settings.

# 🗁 VNet Peering

VNet peering connects two Azure VNets using Microsoft's backbone network.

Peered VNets can communicate using private IP addresses without requiring a VPN gateway for the peering connection.

Peering supports:

* Same-region VNet connectivity.
* Global VNet peering across supported regions.
* Communication between different subscriptions.
* Communication between different tenants, subject to permissions and configuration.

Example:

```mermaid
flowchart LR
    VNetA["VNet A<br/>10.10.0.0/16"] <-->|"VNet Peering"| VNetB["VNet B<br/>10.20.0.0/16"]
```

Important characteristics:

* VNet address spaces must not overlap.
* Peering must be configured on both VNets.
* Network security rules must permit traffic.
* Peering is not automatically transitive.
* Gateway transit can be configured for supported hub-and-spoke architectures.

Create a peering connection using Azure CLI:

```bash
az network vnet peering create \
  --resource-group rg-network-lab \
  --name vnet-a-to-vnet-b \
  --vnet-name vnet-a \
  --remote-vnet "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>/providers/Microsoft.Network/virtualNetworks/vnet-b" \
  --allow-vnet-access
```

Create the reverse peering from VNet B to VNet A as well.

# 🗁 Network Security Groups

A Network Security Group (NSG) filters inbound and outbound network traffic.

NSGs contain security rules with properties such as:

* Priority.
* Direction.
* Protocol.
* Source address or service tag.
* Source port.
* Destination address.
* Destination port.
* Allow or deny action.

NSGs can be associated with subnets or network interfaces.

Example policy:

| Direction | Protocol | Port | Source | Action |
|---|---|---:|---|---|
| Inbound | TCP | 443 | Internet | Allow |
| Inbound | TCP | 22 | Administrative CIDR | Allow |
| Inbound | TCP | 5432 | Application subnet | Allow |
| Inbound | Any | Any | Any | Deny |

The table is illustrative. Effective traffic permissions depend on the complete rule set, including default rules and any other applicable network controls.

Create an NSG:

```bash
az network nsg create \
  --resource-group rg-network-lab \
  --name web-nsg \
  --location eastus
```

Create an HTTPS rule:

```bash
az network nsg rule create \
  --resource-group rg-network-lab \
  --nsg-name web-nsg \
  --name allow-https \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 443
```

Associate the NSG with a subnet:

```bash
az network vnet subnet update \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name web-subnet \
  --network-security-group web-nsg
```

# 🗁 User-Defined Routes

Azure automatically provides system routes for traffic within a VNet and for certain platform destinations.

User-defined routes (UDRs) allow administrators to override or extend routing behavior.

Common route targets include:

* Virtual appliance.
* Virtual network gateway.
* Virtual network.
* Internet.
* None.

Example:

```text
Destination: 0.0.0.0/0
Next hop type: Virtual appliance
Next hop address: 10.10.0.100
```

This configuration can direct outbound traffic through a network virtual appliance.

Create a route table:

```bash
az network route-table create \
  --resource-group rg-network-lab \
  --name production-route-table \
  --location eastus
```

Add a route:

```bash
az network route-table route create \
  --resource-group rg-network-lab \
  --route-table-name production-route-table \
  --name default-through-firewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.10.0.100
```

Associate the route table with a subnet:

```bash
az network vnet subnet update \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --name app-subnet \
  --route-table production-route-table
```

# 🗁 Service Endpoints

VNet service endpoints extend VNet identity to supported Azure services over the Azure backbone network.

They allow supported services to identify traffic originating from a configured subnet and apply network access restrictions.

Examples include supported configurations for:

* Azure Storage.
* Azure SQL Database.
* Azure Key Vault.

Service endpoints do not create private IP addresses for the service inside the VNet. They also do not provide the same connectivity model as Private Link.

# 🗁 Private Endpoints

Azure Private Endpoint provides private connectivity to a supported service using a private IP address from a VNet subnet.

It uses Azure Private Link.

Example:

```mermaid
flowchart TD
    VM["Private Virtual Machine"] --> VNet["Azure VNet"]
    VNet --> PE["Private Endpoint"]
    PE --> Service["Azure Storage Account"]
    Internet["Public Internet"] -.-> Service
```

Benefits include:

* Private IP-based service access.
* Reduced exposure to public network paths.
* Private DNS integration.
* Fine-grained service access architecture.

A private endpoint does not automatically disable public network access to the target service. Public access restrictions must be configured separately when required.

# 🗁 VNet Connectivity Options

Azure offers several ways to connect networks and services.

| Service | Purpose |
|---|---|
| VNet Peering | Private connectivity between VNets |
| VPN Gateway | Encrypted connectivity over the internet |
| ExpressRoute | Private connectivity through a connectivity provider |
| Azure Virtual WAN | Centralized network connectivity and routing |
| Private Link | Private access to supported services |
| Service Endpoints | VNet identity for supported Azure services |
| NAT Gateway | Managed outbound internet connectivity |

Select a connectivity service based on network scale, security requirements, routing needs, availability, and cost.

# 🗁 Hybrid Network Connectivity

Azure VNets can connect to on-premises infrastructure.

Common approaches include:

**Site-to-Site VPN**

Creates an encrypted connection between an on-premises VPN device and an Azure VPN Gateway.

**Point-to-Site VPN**

Allows individual client devices to connect securely to an Azure VNet.

**ExpressRoute**

Provides private connectivity between on-premises networks and Microsoft cloud services through a connectivity provider.

Example hybrid architecture:

```mermaid
flowchart LR
    Office["On-Premises Network"] --> VPN["VPN Gateway"]
    VPN --> Azure["Azure VNet"]
    Azure --> VM["Azure Virtual Machines"]
    Azure --> DB["Private Database"]
```

# 🗁 VNet Monitoring and Diagnostics

Azure provides several tools for diagnosing and monitoring virtual network connectivity.

**Network Watcher**

Supports network diagnostics, including:

* Connection troubleshoot.
* IP flow verify.
* Next hop.
* Effective security rules.
* Packet capture.
* Network topology.

**NSG Flow Logs**

Historically used for recording network traffic information associated with NSGs. Microsoft has announced their retirement, so new monitoring designs should use supported alternatives such as Virtual Network Flow Logs where applicable.

**Azure Monitor**

Collects metrics and diagnostic information from supported networking resources.

Useful Azure CLI commands:

List VNets:

```bash
az network vnet list \
  --output table
```

Show a VNet:

```bash
az network vnet show \
  --resource-group rg-network-lab \
  --name production-vnet
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-network-lab \
  --vnet-name production-vnet \
  --output table
```

List NSGs:

```bash
az network nsg list \
  --resource-group rg-network-lab \
  --output table
```

List route tables:

```bash
az network route-table list \
  --resource-group rg-network-lab \
  --output table
```

# 🗁 VNet Architecture Best Practices

* Use non-overlapping address spaces.
* Design subnets around workload boundaries.
* Distribute critical resources across Availability Zones where supported.
* Separate application and database workloads.
* Use NSGs to enforce least-privilege network access.
* Use Azure Firewall or supported network virtual appliances for centralized inspection when required.
* Prefer Private Endpoints for private access to supported platform services.
* Use custom DNS only when there is a clear operational requirement.
* Avoid unnecessary public IP addresses.
* Use VNet peering or Virtual WAN for appropriate multi-network designs.
* Monitor effective routes and security rules.
* Manage network infrastructure using Terraform, Bicep, or ARM templates.
* Document network address allocations.
* Review outbound connectivity and egress costs.

# 🗁 Practical Lab: Build an Azure VNet

**Scenario**

Create an Azure network with:

* One resource group.
* One VNet.
* Two web subnets.
* Two application subnets.
* Two database subnets.
* One NSG for web workloads.
* One NSG for database workloads.
* Custom route table.

**Step 1: Create the resource group**

```bash
az group create \
  --name rg-production-network \
  --location eastus
```

**Step 2: Create the VNet**

```bash
az network vnet create \
  --resource-group rg-production-network \
  --name production-vnet \
  --location eastus \
  --address-prefixes 10.20.0.0/16
```

**Step 3: Create subnets**

```bash
az network vnet subnet create \
  --resource-group rg-production-network \
  --vnet-name production-vnet \
  --name web-subnet \
  --address-prefixes 10.20.1.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-production-network \
  --vnet-name production-vnet \
  --name app-subnet \
  --address-prefixes 10.20.2.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-production-network \
  --vnet-name production-vnet \
  --name db-subnet \
  --address-prefixes 10.20.3.0/24
```

**Step 4: Create an NSG**

```bash
az network nsg create \
  --resource-group rg-production-network \
  --name web-nsg \
  --location eastus
```

**Step 5: Add an HTTPS rule**

```bash
az network nsg rule create \
  --resource-group rg-production-network \
  --nsg-name web-nsg \
  --name allow-https \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges "*" \
  --destination-address-prefixes "*" \
  --destination-port-ranges 443
```

**Step 6: Associate the NSG**

```bash
az network vnet subnet update \
  --resource-group rg-production-network \
  --vnet-name production-vnet \
  --name web-subnet \
  --network-security-group web-nsg
```

**Step 7: Verify the configuration**

```bash
az network vnet show \
  --resource-group rg-production-network \
  --name production-vnet
```

**Step 8: Draw the network architecture**

```mermaid
flowchart TD
    Internet["Internet"] --> WebNSG["Web NSG"]
    WebNSG --> WebSubnet["Web Subnet"]
    WebSubnet --> WebVM["Web Virtual Machines"]
    WebVM --> AppSubnet["Application Subnet"]
    AppSubnet --> AppVM["Application Services"]
    AppVM --> DBSubnet["Database Subnet"]
    DBSubnet --> DB["Private Database"]
```

# 🗁 Common VNet Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot communicate with another VM | NSG or route restriction | Check effective routes and security rules |
| VNet peering is disconnected | Missing reverse peering or configuration issue | Inspect both peering objects |
| DNS resolution fails | Incorrect DNS server configuration | Verify VNet DNS settings |
| Private Endpoint cannot resolve | Private DNS zone or link issue | Inspect DNS zone configuration |
| VPN connection fails | Gateway, tunnel, or routing issue | Inspect VPN diagnostics |
| Internet connectivity fails | Missing route or outbound connectivity configuration | Inspect routes and NAT configuration |
| Traffic reaches wrong destination | UDR or system route precedence | Use Network Watcher Next hop |

Useful diagnostic commands:

```bash
az network vnet show \
  --resource-group rg-production-network \
  --name production-vnet
```

```bash
az network vnet peering list \
  --resource-group rg-production-network \
  --vnet-name production-vnet \
  --output table
```

```bash
az network nsg list \
  --resource-group rg-production-network \
  --output table
```

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is an Azure Virtual Network?
2. What is the difference between a VNet and a subnet?
3. Why should VNet address spaces not overlap?
4. How many IPv4 addresses does Azure reserve in each subnet?
5. What is subnet delegation?
6. What is the difference between service endpoints and private endpoints?
7. How does VNet peering work?
8. What is the purpose of a Network Security Group?
9. What is a user-defined route?
10. What is the difference between VPN Gateway and ExpressRoute?

**Practical Exercises**

1. Create a VNet using Azure CLI.
2. Design an IP address plan for a production environment.
3. Create web, application, and database subnets.
4. Configure a custom DNS server.
5. Create and associate an NSG.
6. Configure a user-defined route.
7. Create VNet peering between two VNets.
8. Design private connectivity to Azure Storage.
9. Investigate a simulated routing failure.
10. Document a complete Azure VNet architecture using Mermaid.

# 🗁 Summary

Azure Virtual Network provides the private networking foundation for Azure workloads.

It supports IP address planning, subnet segmentation, routing, DNS, NSGs, VNet peering, private endpoints, and hybrid connectivity.

A well-designed VNet uses non-overlapping address spaces, clear subnet boundaries, restrictive security rules, and appropriate connectivity services.

Understanding Azure VNet architecture is essential for designing secure, scalable, and maintainable cloud infrastructure.

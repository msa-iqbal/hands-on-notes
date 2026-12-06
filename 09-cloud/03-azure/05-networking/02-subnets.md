# Azure Subnets

A subnet is a logical division of an Azure Virtual Network (VNet). It divides a larger network address space into smaller network segments, allowing resources to be organized, isolated, secured, and managed independently.

Subnets are essential for designing scalable Azure network architectures. They help separate application workloads, databases, management systems, private endpoints, and other infrastructure components.

For example, a production VNet might contain:

```text
VNet: 10.10.0.0/16

├── snet-web          10.10.1.0/24
├── snet-application  10.10.2.0/24
├── snet-database     10.10.3.0/24
├── snet-management   10.10.4.0/24
└── snet-private      10.10.5.0/24
```

Each subnet has its own address prefix and can have specific network configurations, such as Network Security Groups, route tables, and service delegations.

# 🗁 What Is a Subnet?

A subnet is a smaller IP network created from a VNet address space.

Suppose a VNet uses:

```text
10.20.0.0/16
```

You can divide it into smaller subnet address ranges:

```text
10.20.1.0/24
10.20.2.0/24
10.20.3.0/24
10.20.4.0/24
```

Each subnet belongs to its parent VNet and uses a non-overlapping address range within the VNet address space.

```mermaid
flowchart TD
    VNet["Azure VNet<br/>10.20.0.0/16"]

    Web["Web Subnet<br/>10.20.1.0/24"]
    App["Application Subnet<br/>10.20.2.0/24"]
    DB["Database Subnet<br/>10.20.3.0/24"]
    Mgmt["Management Subnet<br/>10.20.4.0/24"]

    VNet --> Web
    VNet --> App
    VNet --> DB
    VNet --> Mgmt
```

# 🗁 Why Subnets Are Important

Subnets provide several networking and operational benefits.

**Network Segmentation**

Different workloads can be placed in separate network segments.

**Security Boundaries**

Network Security Groups can be associated with subnets to control traffic.

**Traffic Management**

Route tables can be associated with subnets to influence traffic paths.

**Service Integration**

Some Azure services require dedicated subnets or subnet delegation.

**Operational Organization**

Resources can be grouped according to application roles, environments, or security requirements.

**Scalability**

A well-planned subnet structure provides room for additional workloads.

# 🗁 Subnet Addressing and CIDR

Subnets use CIDR notation to define their IP address ranges.

For example:

```text
10.20.1.0/24
```

This subnet contains 256 IPv4 addresses in its mathematical address range.

However, Azure reserves five IP addresses in each IPv4 subnet:

* The first address is reserved for the network identifier.
* The second address is reserved for the default gateway.
* The third and fourth addresses are reserved for Azure DNS mapping.
* The last address is reserved for broadcast purposes, even though Azure does not support broadcast.

Therefore, a `/24` subnet provides 251 addresses for Azure allocation.

| Prefix | Total IPv4 addresses | Azure-usable addresses |
|---|---:|---:|
| `/24` | 256 | 251 |
| `/25` | 128 | 123 |
| `/26` | 64 | 59 |
| `/27` | 32 | 27 |
| `/28` | 16 | 11 |
| `/29` | 8 | 3 |

The minimum supported IPv4 subnet size depends on the Azure service and configuration. A `/29` is the smallest general-purpose IPv4 subnet size, but many services require larger dedicated subnets.

# 🗁 Subnet Address Planning

Subnet planning should be performed before deploying network resources.

Consider a production environment:

| Subnet | Address prefix | Purpose |
|---|---|---|
| `snet-web` | `10.30.1.0/24` | Web servers |
| `snet-app` | `10.30.2.0/24` | Application servers |
| `snet-db` | `10.30.3.0/24` | Database servers |
| `snet-management` | `10.30.4.0/24` | Administrative resources |
| `snet-private-endpoints` | `10.30.5.0/24` | Private endpoints |

Parent VNet:

```text
10.30.0.0/16
```

The subnet ranges must:

* Be contained within the VNet address space.
* Not overlap with other subnets in the VNet.
* Avoid conflicts with connected networks.
* Provide sufficient capacity for expected workloads.
* Account for Azure service-specific subnet requirements.

# 🗁 Subnet Types by Workload

Subnets are generally designed around workload requirements rather than fixed Azure subnet categories.

Common organizational patterns include:

| Subnet pattern | Typical workload |
|---|---|
| Web subnet | Web servers and frontend services |
| Application subnet | Backend application servers |
| Database subnet | Database infrastructure |
| Management subnet | Administrative and management resources |
| Gateway subnet | Virtual Network Gateway |
| Firewall subnet | Azure Firewall |
| Private endpoint subnet | Private endpoint network interfaces |
| Container subnet | Container and Kubernetes networking |

Some Azure services require specific subnet names or dedicated subnet configurations.

For example:

* Virtual Network Gateway requires a subnet named `GatewaySubnet`.
* Azure Firewall requires a subnet named `AzureFirewallSubnet`.
* Azure Bastion uses a subnet named `AzureBastionSubnet`.
* Azure services using subnet delegation require an appropriate delegated subnet.

Always follow the documented requirements of the service being deployed.

# 🗁 Subnet-Level Network Security

A Network Security Group (NSG) can be associated with a subnet to filter inbound and outbound traffic.

For example:

```mermaid
flowchart TD
    Internet["Internet"]
    WebNSG["Web NSG"]
    WebSubnet["Web Subnet"]
    AppNSG["Application NSG"]
    AppSubnet["Application Subnet"]
    DBNSG["Database NSG"]
    DBSubnet["Database Subnet"]

    Internet --> WebNSG
    WebNSG --> WebSubnet
    WebSubnet --> AppNSG
    AppNSG --> AppSubnet
    AppSubnet --> DBNSG
    DBNSG --> DBSubnet
```

A possible security policy:

| Source | Destination | Port | Action |
|---|---|---:|---|
| Internet | Web subnet | TCP 443 | Allow |
| Web subnet | Application subnet | TCP 8080 | Allow |
| Application subnet | Database subnet | TCP 5432 | Allow |
| Internet | Database subnet | Any | Deny |

These are illustrative rules. Actual NSG priorities, source ranges, destination ranges, protocols, and application requirements must be configured explicitly.

An NSG can be associated with a subnet, a network interface, or both. When both apply, traffic must satisfy the applicable security rules at both levels.

# 🗁 Subnet-Level Routing

A route table can be associated with a subnet to control how traffic is routed.

For example, an application subnet might send internet-bound traffic through a centralized Azure Firewall.

```mermaid
flowchart TD
    App["Application VM"]
    Subnet["Application Subnet"]
    RouteTable["Route Table"]
    Firewall["Azure Firewall"]
    Internet["Internet"]

    App --> Subnet
    Subnet --> RouteTable
    RouteTable -->|Default route| Firewall
    Firewall --> Internet
```

A user-defined route can specify:

* Address prefix.
* Next-hop type.
* Next-hop IP address when required.

Common next-hop types include:

* `VirtualNetworkGateway`
* `VnetLocal`
* `Internet`
* `VirtualAppliance`
* `None`

A route table can be associated with multiple subnets, but a subnet can have only one associated route table at a time.

# 🗁 Creating a Subnet Using Azure Portal

To create a subnet through the Azure Portal:

1. Sign in to the Azure Portal.
2. Open **Virtual Networks**.
3. Select the target VNet.
4. Open **Subnets** under Settings.
5. Select **+ Subnet**.
6. Enter the subnet name.
7. Specify the subnet address range.
8. Configure optional NSG, route table, and delegation settings.
9. Review the configuration.
10. Select **Save**.

Example:

| Setting | Value |
|---|---|
| VNet | `vnet-production` |
| Subnet name | `snet-application` |
| Address range | `10.30.2.0/24` |
| NSG | `nsg-application` |
| Route table | `rt-application` |

# 🗁 Creating a Subnet Using Azure CLI

Azure CLI provides commands for creating and managing subnets.

**Create a resource group**

```bash
az group create \
  --name rg-subnet-lab \
  --location eastus
```

**Create a VNet**

```bash
az network vnet create \
  --resource-group rg-subnet-lab \
  --name vnet-subnet-lab \
  --location eastus \
  --address-prefixes 10.40.0.0/16
```

**Create a web subnet**

```bash
az network vnet subnet create \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-web \
  --address-prefixes 10.40.1.0/24
```

**Create an application subnet**

```bash
az network vnet subnet create \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --address-prefixes 10.40.2.0/24
```

**Create a database subnet**

```bash
az network vnet subnet create \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-db \
  --address-prefixes 10.40.3.0/24
```

**List all subnets**

```bash
az network vnet subnet list \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --output table
```

# 🗁 Inspecting Subnet Configuration

Use `az network vnet subnet show` to inspect an individual subnet.

```bash
az network vnet subnet show \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --output json
```

Display selected properties:

```bash
az network vnet subnet show \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --query "{name:name,prefix:addressPrefix,nsg:networkSecurityGroup.id,routeTable:routeTable.id}" \
  --output json
```

# 🗁 Updating a Subnet Address Range

A subnet's address prefix can be changed when the new range is valid and does not conflict with existing allocations or dependencies.

Example:

```bash
az network vnet subnet update \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --address-prefixes 10.40.20.0/24
```

Before changing a subnet prefix, verify:

* Existing network interface configurations.
* Allocated private IP addresses.
* Private endpoints.
* Service-specific subnet requirements.
* Connected network routes.
* Address range availability.

A subnet address change can require coordination with resources using addresses from the existing prefix.

# 🗁 Associating a Network Security Group

An NSG can be associated with a subnet to enforce subnet-level traffic filtering.

Create an NSG:

```bash
az network nsg create \
  --resource-group rg-subnet-lab \
  --name nsg-app \
  --location eastus
```

Associate it with the application subnet:

```bash
az network vnet subnet update \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --network-security-group nsg-app
```

Verify the association:

```bash
az network vnet subnet show \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --query networkSecurityGroup.id \
  --output tsv
```

# 🗁 Associating a Route Table

A route table can be associated with a subnet to apply custom routing policies.

Create a route table:

```bash
az network route-table create \
  --resource-group rg-subnet-lab \
  --name rt-app \
  --location eastus
```

Associate it with the application subnet:

```bash
az network vnet subnet update \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --route-table rt-app
```

Verify the association:

```bash
az network vnet subnet show \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --query routeTable.id \
  --output tsv
```

# 🗁 Service Delegation

Subnet delegation allows an Azure service to deploy resources into a designated subnet and configure service-specific networking behavior.

Examples include supported configurations for:

* Azure App Service.
* Azure Container Instances.
* Azure Database services.
* Other Azure services that support subnet delegation.

Delegation is configured by selecting the service's supported delegation identifier.

Example for an App Service integration:

```bash
az network vnet subnet update \
  --resource-group rg-subnet-lab \
  --vnet-name vnet-subnet-lab \
  --name snet-app \
  --delegations Microsoft.Web/serverFarms
```

Delegation requirements vary by service. A delegated subnet may have restrictions on which other resources can be placed inside it.

# 🗁 Private Endpoint Subnets

A private endpoint uses a network interface with a private IP address from a VNet subnet.

It provides private connectivity to supported Azure services.

For example:

```mermaid
flowchart TD
    Client["Application VM"]
    VNet["Azure Virtual Network"]
    Subnet["Private Endpoint Subnet"]
    PE["Private Endpoint<br/>10.40.5.4"]
    Storage["Azure Storage Account"]

    Client --> VNet
    VNet --> Subnet
    Subnet --> PE
    PE -->|Private connectivity| Storage
```

Private endpoint network policies can be configured at the subnet level. Their settings affect how supported network security groups and route tables interact with private endpoints.

Private DNS configuration is also important because clients should resolve the service hostname to the private endpoint address when private connectivity is intended.

# 🗁 Special-Purpose Subnets

Some Azure services require dedicated subnets with specific names or configuration rules.

| Subnet name | Service |
|---|---|
| `GatewaySubnet` | Azure Virtual Network Gateway |
| `AzureFirewallSubnet` | Azure Firewall |
| `AzureBastionSubnet` | Azure Bastion |
| `RouteServerSubnet` | Azure Route Server |
| `AzureFirewallManagementSubnet` | Azure Firewall management scenarios |

These subnets have service-specific sizing and configuration requirements.

For example, `GatewaySubnet` must use its reserved name. Gateway subnet sizing should be planned according to the VPN Gateway or ExpressRoute Gateway requirements.

Do not use these dedicated subnets for unrelated virtual machines or application workloads.

# 🗁 Subnet Delegation vs Private Endpoint

Subnet delegation and private endpoints serve different networking purposes.

| Feature | Subnet delegation | Private endpoint |
|---|---|---|
| Main purpose | Allows a service to use a subnet for its deployment | Provides private access to a service |
| Network interface | Depends on the service | Creates a private endpoint network interface |
| Configuration | Delegation identifier | Private endpoint resource |
| Typical use | Service-specific network integration | Private access to Azure services |
| DNS considerations | Depends on service | Often requires private DNS configuration |

Understanding this distinction helps avoid incorrect subnet designs.

# 🗁 Troubleshooting Subnet Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Subnet creation fails | Address range overlaps another subnet | Check existing subnet prefixes |
| Subnet creation fails | Prefix is outside the VNet address space | Review VNet address space |
| VM deployment fails | Insufficient available addresses | Check subnet capacity |
| Resource deployment fails | Missing subnet delegation | Review service requirements |
| Private endpoint deployment fails | Incorrect subnet configuration | Check private endpoint network policies and service requirements |
| Traffic is blocked | NSG rule denies traffic | Inspect effective security rules |
| Traffic follows an unexpected path | Incorrect route table | Inspect effective routes |
| Gateway deployment fails | Incorrect gateway subnet configuration | Check subnet name, size, and address range |
| DNS resolution fails | Missing or incorrect private DNS configuration | Verify DNS zone links and records |

A practical troubleshooting workflow:

```mermaid
flowchart TD
    Start["Subnet Deployment or Connectivity Issue"]
    Prefix["Check VNet and Subnet Address Prefixes"]
    Capacity["Check Available IP Addresses"]
    NSG["Inspect NSG Associations and Rules"]
    Route["Inspect Route Table and Effective Routes"]
    Delegation["Check Delegation and Service Requirements"]
    DNS["Check DNS Configuration"]
    Test["Retest Connectivity or Deployment"]

    Start --> Prefix
    Prefix --> Capacity
    Capacity --> NSG
    NSG --> Route
    Route --> Delegation
    Delegation --> DNS
    DNS --> Test
```

# 🗁 Best Practices

Follow these practices when designing Azure subnets:

* Plan subnet ranges before deploying workloads.
* Avoid overlapping address spaces.
* Reserve address capacity for future expansion.
* Separate workloads according to security and operational requirements.
* Use NSGs to enforce least-privilege traffic access.
* Associate route tables only when custom routing is required.
* Follow Azure service-specific subnet requirements.
* Use dedicated subnets for services that require them.
* Avoid placing unrelated resources in service-delegated subnets.
* Monitor subnet IP utilization.
* Document subnet ownership and purpose.
* Review private endpoint and DNS configuration together.
* Consider hybrid connectivity before finalizing address ranges.

# 🗁 Practical Lab

**Objective:** Create a VNet with multiple subnets, associate an NSG and route table, and inspect the resulting configuration.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-subnet-practice \
  --location eastus
```

**Step 2: Create a VNet**

```bash
az network vnet create \
  --resource-group rg-subnet-practice \
  --name vnet-practice \
  --location eastus \
  --address-prefixes 10.60.0.0/16
```

**Step 3: Create three subnets**

```bash
az network vnet subnet create \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-web \
  --address-prefixes 10.60.1.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-app \
  --address-prefixes 10.60.2.0/24
```

```bash
az network vnet subnet create \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-db \
  --address-prefixes 10.60.3.0/24
```

**Step 4: Create an NSG**

```bash
az network nsg create \
  --resource-group rg-subnet-practice \
  --name nsg-web \
  --location eastus
```

**Step 5: Create an inbound HTTPS rule**

```bash
az network nsg rule create \
  --resource-group rg-subnet-practice \
  --nsg-name nsg-web \
  --name Allow-HTTPS \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 443
```

**Step 6: Associate the NSG with the web subnet**

```bash
az network vnet subnet update \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-web \
  --network-security-group nsg-web
```

**Step 7: Create a route table**

```bash
az network route-table create \
  --resource-group rg-subnet-practice \
  --name rt-app \
  --location eastus
```

**Step 8: Associate the route table with the application subnet**

```bash
az network vnet subnet update \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-app \
  --route-table rt-app
```

**Step 9: Inspect subnet configuration**

```bash
az network vnet subnet list \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --output table
```

**Step 10: Verify NSG and route table associations**

```bash
az network vnet subnet show \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-web \
  --query "{subnet:name,nsg:networkSecurityGroup.id}" \
  --output json
```

```bash
az network vnet subnet show \
  --resource-group rg-subnet-practice \
  --vnet-name vnet-practice \
  --name snet-app \
  --query "{subnet:name,routeTable:routeTable.id}" \
  --output json
```

**Step 11: Clean up**

```bash
az group delete \
  --name rg-subnet-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure subnet?
2. Why are subnets created inside a VNet?
3. What is the relationship between a VNet address space and its subnet address prefixes?
4. What does CIDR notation represent?
5. Why does Azure reserve five IPv4 addresses in each subnet?
6. How many usable IPv4 addresses are available in a `/24` subnet?
7. Can two subnets in the same VNet use overlapping address ranges?
8. What is the purpose of subnet-level NSG association?
9. How does a route table influence subnet traffic?
10. What is subnet delegation?
11. What is the purpose of a private endpoint subnet?
12. What is the difference between subnet delegation and private endpoints?
13. Why does Azure require a subnet named `GatewaySubnet`?
14. Can one subnet have multiple associated route tables?
15. What happens when a subnet does not have enough available IP addresses?
16. Why should subnet ranges account for future growth?
17. What is the purpose of `AzureBastionSubnet`?
18. How can Azure CLI inspect a subnet's configuration?
19. What should be checked before changing a subnet's address prefix?
20. How can Network Watcher help diagnose subnet connectivity problems?

# 🗁 Official Documentation

* [Virtual Network Subnets](https://learn.microsoft.com/azure/virtual-network/virtual-network-manage-subnet)
* [Create, Change, or Delete a Virtual Network Subnet](https://learn.microsoft.com/azure/virtual-network/virtual-network-manage-subnet)
* [Azure CLI Subnet Commands](https://learn.microsoft.com/cli/azure/network/vnet/subnet)
* [Network Security Groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
* [User-Defined Routes](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
* [Subnet Delegation](https://learn.microsoft.com/azure/virtual-network/subnet-delegation-overview)
* [Private Endpoint Overview](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)
* [Private Endpoint Network Policies](https://learn.microsoft.com/azure/private-link/disable-private-endpoint-network-policy)
* [VPN Gateway Infrastructure](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)
* [Azure Bastion Overview](https://learn.microsoft.com/azure/bastion/bastion-overview)
* [Azure Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)

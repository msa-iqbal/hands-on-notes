# Azure Route Tables

Azure Route Tables provide custom routing control for traffic flowing through an Azure Virtual Network (VNet). They allow network administrators and architects to define how packets are forwarded between subnets, virtual networks, on-premises networks, network virtual appliances, and the internet.

Azure automatically creates system routes for every subnet. In many architectures, these default routes are sufficient. However, enterprise environments often require custom routing to centralize traffic inspection, enforce network segmentation, connect hybrid networks, or direct traffic through firewalls.

Azure Route Tables implement custom routing through **User-Defined Routes (UDRs)**.

Common use cases include:

* Routing outbound internet traffic through Azure Firewall.
* Directing traffic through a network virtual appliance.
* Controlling communication between application tiers.
* Connecting workloads to on-premises networks.
* Implementing hub-and-spoke network architectures.
* Preventing direct communication between network segments.
* Controlling traffic paths for security and compliance.

# 🗁 What Is an Azure Route Table?

A route table is an Azure networking resource that contains a collection of custom routes.

Each route defines:

* A destination address prefix.
* A next-hop type.
* A next-hop IP address when required.

A route table is associated with one or more subnets. Routes in the associated table influence traffic leaving resources in those subnets.

Example:

```text
Route Table: rt-application

Destination       Next Hop Type       Next Hop
0.0.0.0/0         VirtualAppliance     10.10.10.4
10.20.0.0/16      VirtualNetwork       -
```

The first route sends default traffic through a network virtual appliance at `10.10.10.4`.

The second route directs traffic for `10.20.0.0/16` toward the virtual network.

```mermaid
flowchart TD
    VM["Application VM"]
    Subnet["Application Subnet"]
    RT["Route Table"]
    Firewall["Network Virtual Appliance"]
    Internet["Internet"]
    Internal["Internal Network"]

    VM --> Subnet
    Subnet --> RT
    RT -->|0.0.0.0/0| Firewall
    Firewall --> Internet
    RT -->|10.20.0.0/16| Internal
```

# 🗁 Why Route Tables Are Important

Route tables provide control over network traffic paths.

**Traffic Inspection**

Traffic can be routed through firewalls and network virtual appliances for inspection.

**Centralized Egress**

Multiple subnets can use a centralized firewall for outbound internet connectivity.

**Network Segmentation**

Routing policies can restrict or control communication between network segments.

**Hybrid Connectivity**

Custom routes can direct traffic toward VPN gateways, ExpressRoute gateways, or other network appliances.

**Hub-and-Spoke Networking**

Route tables help direct spoke traffic through shared networking infrastructure in the hub.

**Compliance**

Organizations can enforce approved network paths for sensitive workloads.

# 🗁 System Routes

Azure automatically creates system routes for each subnet.

These routes provide connectivity for common network destinations without requiring administrators to create custom routes.

Important system route categories include:

| Address prefix | Next-hop type | Purpose |
|---|---|---|
| VNet address space | Virtual network | Communication within the VNet |
| `0.0.0.0/0` | Internet | Default internet routing when no more specific route applies |
| `10.0.0.0/8` | None or platform-defined behavior depending on applicable routes | Special platform routing considerations |
| `100.64.0.0/10` | None | Platform-reserved address range |
| `168.63.129.16/32` | Platform virtual IP | Azure platform services |

The exact effective route set depends on the VNet, subnet, gateway configuration, and Azure platform behavior.

System routes cannot be deleted, but custom routes can override them when route-selection rules permit.

# 🗁 User-Defined Routes

User-Defined Routes (UDRs) are custom routes created by administrators.

They are stored in Azure Route Tables and associated with subnets.

A UDR typically contains:

| Property | Description |
|---|---|
| Name | Route identifier |
| Address prefix | Destination network |
| Next-hop type | Routing destination category |
| Next-hop IP address | Required for applicable next-hop types |

Example:

```text
Route Name: route-to-firewall

Address Prefix: 0.0.0.0/0
Next Hop Type: VirtualAppliance
Next Hop IP: 10.10.10.4
```

This route directs default IPv4 traffic toward a firewall or other network virtual appliance.

# 🗁 Next-Hop Types

Azure supports several next-hop types for user-defined routes.

| Next-hop type | Purpose |
|---|---|
| `VirtualNetwork` | Routes traffic within the virtual network |
| `VirtualNetworkGateway` | Routes traffic toward a virtual network gateway |
| `Internet` | Routes traffic directly toward the internet |
| `VirtualAppliance` | Routes traffic through a network virtual appliance |
| `None` | Drops traffic |

The selected next-hop type determines how Azure forwards matching traffic.

# 🗁 Virtual Network Next Hop

`VirtualNetwork` directs traffic toward a destination within the virtual network.

This next-hop type is useful when defining routes for internal network destinations.

Example:

```text
Destination: 10.10.5.0/24
Next Hop: VirtualNetwork
```

The destination must be reachable through the virtual network's routing configuration.

# 🗁 Virtual Network Gateway Next Hop

`VirtualNetworkGateway` directs traffic toward a Virtual Network Gateway.

This is commonly used for routing traffic through a VPN gateway or ExpressRoute gateway.

Example:

```text
Destination: 192.168.10.0/24
Next Hop: VirtualNetworkGateway
```

This can support communication with an on-premises network when the gateway and route configuration are correctly established.

# 🗁 Internet Next Hop

`Internet` directs traffic toward the internet.

Example:

```text
Destination: 0.0.0.0/0
Next Hop: Internet
```

This route can explicitly direct matching traffic toward the internet.

The actual availability of outbound connectivity also depends on the subnet's security configuration, public IP configuration, NAT Gateway, load balancer, firewall, and Azure's applicable outbound connectivity model.

# 🗁 Virtual Appliance Next Hop

`VirtualAppliance` directs traffic to a network virtual appliance (NVA), such as:

* Azure Firewall.
* Third-party firewall appliances.
* Routing appliances.
* Network inspection appliances.
* Custom virtual machines configured for routing.

Example:

```text
Destination: 0.0.0.0/0
Next Hop: VirtualAppliance
Next Hop IP: 10.10.10.4
```

The next-hop IP must identify an appropriate appliance interface reachable through the network.

```mermaid
flowchart TD
    VM["Application VM"]
    Subnet["Application Subnet"]
    RT["Route Table"]
    NVA["Network Virtual Appliance"]
    Internet["Internet"]

    VM --> Subnet
    Subnet --> RT
    RT -->|VirtualAppliance| NVA
    NVA --> Internet
```

# 🗁 None Next Hop

`None` drops traffic matching the route.

This can be used to explicitly block routing to a destination.

Example:

```text
Destination: 10.50.0.0/16
Next Hop: None
```

A route using `None` can help prevent traffic from reaching a particular destination prefix through normal forwarding.

Network security groups should still be used for access-control enforcement. Routing and security filtering solve different problems.

# 🗁 Longest Prefix Match

Azure selects routes using the longest prefix match principle.

When multiple routes match a destination, the most specific matching address prefix generally wins.

For example:

| Destination prefix | Next hop |
|---|---|
| `0.0.0.0/0` | Internet |
| `10.20.0.0/16` | VirtualNetwork |
| `10.20.5.0/24` | VirtualAppliance |

For destination `10.20.5.10`, the `/24` route is more specific than the `/16` and `/0` routes.

Therefore, the route to `10.20.5.0/24` is selected.

```mermaid
flowchart TD
    Packet["Destination: 10.20.5.10"]
    Default["0.0.0.0/0<br/>Internet"]
    Network["10.20.0.0/16<br/>VirtualNetwork"]
    Specific["10.20.5.0/24<br/>VirtualAppliance"]
    Result["Selected Route<br/>10.20.5.0/24"]

    Packet --> Default
    Packet --> Network
    Packet --> Specific
    Specific --> Result
```

# 🗁 Route Selection and Priority

Azure route selection considers route specificity and route source.

When multiple routes have the same destination prefix, route source preference is relevant.

The general preference for routes with identical prefixes is:

1. User-defined routes.
2. BGP routes.
3. System routes.

A more specific route can win even when it comes from a lower-preference route source.

For example, a BGP route with a `/24` prefix can take precedence over a UDR with a `/16` prefix because longest prefix match is evaluated first.

This distinction is important when troubleshooting hybrid routing.

# 🗁 Route Table Association

A route table must be associated with a subnet before its routes influence traffic from that subnet.

One route table can be associated with multiple subnets.

A subnet can have only one associated route table at a time.

```mermaid
flowchart TD
    RT["Route Table: rt-shared"]
    SubnetA["Application Subnet"]
    SubnetB["Management Subnet"]
    SubnetC["Integration Subnet"]

    RT --> SubnetA
    RT --> SubnetB
    RT --> SubnetC
```

The same routes are applied to all subnets associated with that route table.

# 🗁 Creating a Route Table Using Azure Portal

To create a route table through the Azure Portal:

1. Sign in to the Azure Portal.
2. Search for **Route Tables**.
3. Select **Create**.
4. Choose the subscription.
5. Select the resource group.
6. Enter a route table name.
7. Select the Azure region.
8. Configure optional BGP route propagation settings.
9. Review the configuration.
10. Select **Create**.

Example:

| Setting | Value |
|---|---|
| Name | `rt-application` |
| Resource Group | `rg-networking` |
| Region | `East US` |
| Disable BGP route propagation | No |

After deployment, open the route table and add custom routes under **Routes**.

# 🗁 Creating a Route Table Using Azure CLI

Azure CLI can create and manage route tables.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-routing-lab \
  --location eastus
```

**Step 3: Create a VNet**

```bash
az network vnet create \
  --resource-group rg-routing-lab \
  --name vnet-routing \
  --location eastus \
  --address-prefixes 10.70.0.0/16
```

**Step 4: Create a subnet**

```bash
az network vnet subnet create \
  --resource-group rg-routing-lab \
  --vnet-name vnet-routing \
  --name snet-app \
  --address-prefixes 10.70.1.0/24
```

**Step 5: Create a route table**

```bash
az network route-table create \
  --resource-group rg-routing-lab \
  --name rt-application \
  --location eastus
```

**Step 6: Inspect the route table**

```bash
az network route-table show \
  --resource-group rg-routing-lab \
  --name rt-application \
  --output json
```

# 🗁 Creating a User-Defined Route

Use `az network route-table route create` to add a custom route.

Example: direct default traffic to a network virtual appliance.

```bash
az network route-table route create \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --name route-default-to-firewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.70.10.4
```

The example assumes that a suitable appliance exists at `10.70.10.4` and is reachable from the subnet.

Creating the route does not create the firewall or appliance.

# 🗁 Creating a Route to an On-Premises Network

Suppose an organization has an on-premises network:

```text
On-Premises Network: 192.168.50.0/24
Azure VNet:          10.70.0.0/16
```

A route can direct traffic to the on-premises network through a Virtual Network Gateway.

```bash
az network route-table route create \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --name route-onprem \
  --address-prefix 192.168.50.0/24 \
  --next-hop-type VirtualNetworkGateway
```

This route assumes a properly configured gateway and connectivity to the on-premises network.

The on-premises environment must also have a valid return route to the Azure address space.

# 🗁 Associating a Route Table with a Subnet

After creating a route table and its routes, associate it with the intended subnet.

```bash
az network vnet subnet update \
  --resource-group rg-routing-lab \
  --vnet-name vnet-routing \
  --name snet-app \
  --route-table rt-application
```

Verify the association:

```bash
az network vnet subnet show \
  --resource-group rg-routing-lab \
  --vnet-name vnet-routing \
  --name snet-app \
  --query routeTable.id \
  --output tsv
```

# 🗁 Inspecting Routes

List all route tables:

```bash
az network route-table list \
  --resource-group rg-routing-lab \
  --output table
```

List routes in a route table:

```bash
az network route-table route list \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --output table
```

Inspect one route:

```bash
az network route-table route show \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --name route-default-to-firewall \
  --output json
```

# 🗁 Modifying a Route

A route can be updated when its destination or next-hop configuration changes.

Example:

```bash
az network route-table route update \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --name route-default-to-firewall \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.70.10.5
```

Before modifying a route, verify:

* The destination prefix.
* The next-hop type.
* The next-hop IP address.
* The appliance's availability.
* The subnet association.
* The return traffic path.

Incorrect route changes can interrupt application connectivity.

# 🗁 Removing a Route

Delete a route when it is no longer required.

```bash
az network route-table route delete \
  --resource-group rg-routing-lab \
  --route-table-name rt-application \
  --name route-default-to-firewall
```

The route table remains available after the route is removed.

# 🗁 Removing a Route Table Association

A route table can be detached from a subnet by removing its association.

```bash
az network vnet subnet update \
  --resource-group rg-routing-lab \
  --vnet-name vnet-routing \
  --name snet-app \
  --remove routeTable
```

After the association is removed, the subnet no longer uses that route table's user-defined routes.

Azure system routes and other applicable routing information remain in effect.

# 🗁 Deleting a Route Table

Delete a route table when it is no longer needed.

```bash
az network route-table delete \
  --resource-group rg-routing-lab \
  --name rt-application
```

Before deleting it, review subnet associations and application dependencies.

# 🗁 BGP Route Propagation

Border Gateway Protocol (BGP) is used by Azure VPN Gateway and ExpressRoute Gateway to exchange network routes with connected networks.

BGP route propagation allows learned routes to be added to the effective routing information of applicable subnets.

A route table can disable BGP route propagation:

```bash
az network route-table update \
  --resource-group rg-routing-lab \
  --name rt-application \
  --disable-bgp-route-propagation true
```

To enable propagation again:

```bash
az network route-table update \
  --resource-group rg-routing-lab \
  --name rt-application \
  --disable-bgp-route-propagation false
```

Disabling BGP propagation can affect hybrid connectivity. It should be used only when the routing design requires it.

# 🗁 Forced Tunneling

Forced tunneling is a network design in which traffic destined for external networks is routed through a designated network gateway or appliance instead of using a direct internet path.

A common enterprise scenario is routing internet-bound traffic through an on-premises security infrastructure or centralized Azure Firewall.

Example:

```mermaid
flowchart TD
    VM["Azure Application VM"]
    Subnet["Application Subnet"]
    RT["Route Table"]
    Hub["Hub Network"]
    Firewall["Central Firewall"]
    OnPrem["On-Premises Network"]
    Internet["Internet"]

    VM --> Subnet
    Subnet --> RT
    RT --> Hub
    Hub --> Firewall
    Firewall --> OnPrem
    Firewall --> Internet
```

Forced tunneling requires careful configuration of routes, gateways, firewall policies, and return paths.

# 🗁 Hub-and-Spoke Routing

Hub-and-spoke architectures commonly use UDRs to direct traffic from spoke VNets through centralized networking services.

For example:

* Spoke subnets send internet-bound traffic to the hub firewall.
* Spoke-to-spoke traffic can be inspected by a central network appliance.
* On-premises traffic can be routed through the hub gateway.
* Shared services can be accessed through controlled network paths.

```mermaid
flowchart TD
    Spoke1["Production Spoke"]
    Spoke2["Development Spoke"]
    Hub["Hub VNet"]
    RT1["Production Route Table"]
    RT2["Development Route Table"]
    Firewall["Azure Firewall"]
    Gateway["VPN / ExpressRoute Gateway"]
    OnPrem["On-Premises Network"]
    Internet["Internet"]

    Spoke1 --> RT1
    Spoke2 --> RT2

    RT1 --> Hub
    RT2 --> Hub

    Hub --> Firewall
    Hub --> Gateway

    Firewall --> Internet
    Gateway --> OnPrem
```

VNet peering does not automatically provide transitive routing. Hub-and-spoke traffic forwarding must be explicitly configured, including gateway transit or network appliance routing where appropriate.

# 🗁 Route Tables and Network Security Groups

Route tables and Network Security Groups perform different functions.

| Feature | Route Table | Network Security Group |
|---|---|---|
| Main purpose | Determines traffic path | Filters network traffic |
| Configuration | Destination prefix and next hop | Source, destination, port, protocol, direction |
| Controls | Routing | Allow or deny |
| Association | Subnet | Subnet or network interface |
| Example | Send traffic through firewall | Allow TCP 443 |
| Primary concern | Where traffic goes | Whether traffic is permitted |

Both can be used together to implement network security.

A route can direct traffic through a firewall, while NSGs restrict which connections are permitted.

# 🗁 Effective Routes

Effective routes represent the routes available to a network interface after applicable system routes, user-defined routes, and BGP routes are considered.

They are useful for understanding the actual forwarding behavior of a virtual machine.

Use Azure CLI:

```bash
az network nic show-effective-route-table \
  --resource-group rg-routing-lab \
  --name nic-application \
  --output table
```

The NIC must exist and belong to the specified resource group.

Effective routes help identify:

* Unexpected next hops.
* Missing routes.
* Overlapping route prefixes.
* Incorrect UDR associations.
* Unexpected BGP propagation.
* Routing conflicts.

# 🗁 Troubleshooting Route Tables

| Problem | Possible cause | Investigation |
|---|---|---|
| VM cannot reach the internet | Incorrect default route | Inspect effective routes |
| Traffic bypasses firewall | Missing or incorrect UDR | Check subnet route table association |
| On-premises network is unreachable | Missing gateway route | Verify gateway and BGP configuration |
| Traffic reaches the wrong network | Incorrect destination prefix | Review longest prefix match |
| Appliance cannot receive traffic | Incorrect next-hop IP | Verify appliance interface and routing |
| Return traffic fails | Asymmetric routing | Review forward and return routes |
| Routes are not propagated | BGP propagation disabled or unavailable | Inspect gateway and route table settings |
| Route is ignored | More specific route exists | Inspect effective routes |
| Subnet does not use custom routes | Route table not associated | Verify subnet configuration |

A practical troubleshooting process:

```mermaid
flowchart TD
    Start["Routing Problem"]
    Association["Verify Route Table Association"]
    Routes["Inspect User-Defined Routes"]
    Effective["Inspect Effective Routes"]
    NextHop["Verify Next-Hop Availability"]
    NSG["Check Network Security Groups"]
    Return["Check Return Routing"]
    Test["Test Connectivity"]

    Start --> Association
    Association --> Routes
    Routes --> Effective
    Effective --> NextHop
    NextHop --> NSG
    NSG --> Return
    Return --> Test
```

# 🗁 Best Practices

Recommended practices for Azure Route Tables:

* Design routing before deploying production workloads.
* Use clear route table and route names.
* Apply UDRs only where required.
* Use centralized firewalls for controlled egress when appropriate.
* Verify appliance next-hop addresses before applying routes.
* Review effective routes after routing changes.
* Avoid conflicting and unnecessary routes.
* Understand longest prefix match.
* Plan return routes for hybrid connectivity.
* Consider BGP propagation when using VPN or ExpressRoute.
* Test routing changes in non-production environments.
* Monitor network appliances and gateway availability.
* Document routing dependencies.
* Combine routing controls with NSGs and firewall policies.

# 🗁 Practical Lab

**Objective:** Create an Azure VNet, a subnet, a route table, and a custom route. Associate the route table with the subnet and inspect the configuration.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-route-table-lab \
  --location eastus
```

**Step 2: Create a VNet**

```bash
az network vnet create \
  --resource-group rg-route-table-lab \
  --name vnet-route-lab \
  --location eastus \
  --address-prefixes 10.80.0.0/16
```

**Step 3: Create a subnet**

```bash
az network vnet subnet create \
  --resource-group rg-route-table-lab \
  --vnet-name vnet-route-lab \
  --name snet-application \
  --address-prefixes 10.80.1.0/24
```

**Step 4: Create a route table**

```bash
az network route-table create \
  --resource-group rg-route-table-lab \
  --name rt-application \
  --location eastus
```

**Step 5: Create a route**

```bash
az network route-table route create \
  --resource-group rg-route-table-lab \
  --route-table-name rt-application \
  --name route-to-internet \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type Internet
```

This route explicitly directs matching traffic toward the internet. It does not by itself guarantee outbound connectivity.

**Step 6: Create a route that drops a destination range**

```bash
az network route-table route create \
  --resource-group rg-route-table-lab \
  --route-table-name rt-application \
  --name block-test-network \
  --address-prefix 10.90.0.0/16 \
  --next-hop-type None
```

**Step 7: Associate the route table**

```bash
az network vnet subnet update \
  --resource-group rg-route-table-lab \
  --vnet-name vnet-route-lab \
  --name snet-application \
  --route-table rt-application
```

**Step 8: List the routes**

```bash
az network route-table route list \
  --resource-group rg-route-table-lab \
  --route-table-name rt-application \
  --output table
```

**Step 9: Inspect the subnet association**

```bash
az network vnet subnet show \
  --resource-group rg-route-table-lab \
  --vnet-name vnet-route-lab \
  --name snet-application \
  --query routeTable.id \
  --output tsv
```

**Step 10: Clean up**

```bash
az group delete \
  --name rg-route-table-lab \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure Route Table?
2. What is a User-Defined Route?
3. What is the difference between system routes and UDRs?
4. What information does a route contain?
5. What is a next-hop type?
6. What is the purpose of the `VirtualAppliance` next-hop type?
7. When would you use `VirtualNetworkGateway`?
8. What does the `None` next-hop type do?
9. What is longest prefix match?
10. How does Azure select between routes with the same prefix?
11. Can one route table be associated with multiple subnets?
12. Can one subnet have multiple associated route tables?
13. What is BGP route propagation?
14. What is forced tunneling?
15. How are route tables used in hub-and-spoke architectures?
16. What is the difference between a route table and an NSG?
17. What are effective routes?
18. How can you inspect effective routes using Azure CLI?
19. Why is return routing important in hybrid networks?
20. Why should routing changes be tested before production deployment?

# 🗁 Official Documentation

* [Azure Virtual Network Traffic Routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
* [Manage Route Tables](https://learn.microsoft.com/azure/virtual-network/manage-route-tables)
* [Azure CLI Route Table Commands](https://learn.microsoft.com/cli/azure/network/route-table)
* [Azure CLI Route Commands](https://learn.microsoft.com/cli/azure/network/route-table/route)
* [System Routes](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview#system-routes)
* [Network Virtual Appliances](https://learn.microsoft.com/azure/virtual-network/virtual-network-scenario-udr-gw-nva)
* [Azure Virtual Network Gateway](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-about-vpngateways)
* [BGP and Azure VPN Gateway](https://learn.microsoft.com/azure/vpn-gateway/vpn-gateway-bgp-overview)
* [Azure Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)
* [Hub-and-Spoke Network Topology](https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke)

# Azure Network Security Groups

Network Security Groups (NSGs) are Azure networking resources that control inbound and outbound network traffic to Azure resources.

An NSG contains security rules that allow or deny network traffic based on conditions such as:

* Source IP address or address range.
* Destination IP address or address range.
* Source port.
* Destination port.
* Network protocol.
* Traffic direction.
* Rule priority.

NSGs provide network-level traffic filtering for Azure Virtual Networks. They are commonly used to protect virtual machines, application tiers, database servers, and other network-connected resources.

Common use cases include:

* Allowing HTTP and HTTPS traffic to web servers.
* Restricting SSH and RDP access to trusted administrative networks.
* Allowing application servers to communicate with database servers.
* Blocking unnecessary inbound traffic.
* Separating development, testing, and production environments.
* Restricting outbound traffic to approved destinations.
* Implementing network segmentation.

# 🗁 What Is a Network Security Group?

A Network Security Group is a collection of security rules that filter network traffic.

An NSG can be associated with:

* A subnet.
* A network interface of a virtual machine.

When an NSG is associated with a subnet, its rules apply to network interfaces within that subnet.

When an NSG is associated with a network interface, its rules apply to that specific interface.

```mermaid
flowchart TD
    Internet["Internet"]
    SubnetNSG["Subnet NSG"]
    Subnet["Application Subnet"]
    NICNSG["Network Interface NSG"]
    NIC["Virtual Machine NIC"]
    VM["Virtual Machine"]

    Internet --> SubnetNSG
    SubnetNSG --> Subnet
    Subnet --> NICNSG
    NICNSG --> NIC
    NIC --> VM
```

An NSG does not replace Azure Firewall, a Web Application Firewall, or host-based firewall software. Each provides a different layer of network security.

# 🗁 Why Network Security Groups Are Important

NSGs provide an important security boundary for Azure network resources.

**Traffic Filtering**

Allow or deny network connections based on defined security rules.

**Network Segmentation**

Separate application tiers and restrict unnecessary communication between them.

**Administrative Access Control**

Limit management access to trusted IP addresses and networks.

**Application Protection**

Expose only the ports and protocols required by an application.

**Outbound Traffic Control**

Restrict workloads from communicating with unauthorized external destinations.

**Defense in Depth**

Combine NSGs with Azure Firewall, application gateways, identity controls, and operating-system firewalls.

# 🗁 Inbound and Outbound Rules

NSG rules are divided into two traffic directions.

**Inbound Rules**

Control traffic entering a subnet or network interface.

Examples:

* Allow HTTPS traffic to a web server.
* Allow SSH from an administrative network.
* Deny unwanted inbound connections.

**Outbound Rules**

Control traffic leaving a subnet or network interface.

Examples:

* Allow application servers to access database services.
* Allow approved internet destinations.
* Deny unnecessary outbound communication.

```mermaid
flowchart TD
    External["External Network"]
    Inbound["Inbound Security Rules"]
    VM["Azure Virtual Machine"]
    Outbound["Outbound Security Rules"]
    Destination["Destination Network"]

    External --> Inbound
    Inbound --> VM
    VM --> Outbound
    Outbound --> Destination
```

# 🗁 Security Rule Components

Every NSG security rule contains several properties.

| Property | Description |
|---|---|
| Name | Security rule name |
| Priority | Rule evaluation order |
| Direction | Inbound or outbound |
| Access | Allow or deny |
| Protocol | TCP, UDP, ICMP, or Any |
| Source | Source address or service tag |
| Source port ranges | Source ports |
| Destination | Destination address or service tag |
| Destination port ranges | Destination ports |

Example rule:

| Property | Value |
|---|---|
| Name | `allow-https` |
| Priority | `100` |
| Direction | Inbound |
| Access | Allow |
| Protocol | TCP |
| Source | Internet |
| Source port | `*` |
| Destination | Any |
| Destination port | `443` |

This rule allows inbound TCP traffic targeting port `443`.

# 🗁 Security Rule Priority

Each NSG security rule has a priority between `100` and `4096`.

Azure evaluates rules in ascending priority order.

A lower numerical value represents a higher priority.

For example:

| Priority | Rule | Access |
|---:|---|---|
| 100 | Allow HTTPS | Allow |
| 200 | Allow SSH from Admin Network | Allow |
| 300 | Deny SSH from Other Sources | Deny |
| 4096 | Custom Default Rule | Deny |

When a rule matches the traffic, its action determines whether the traffic is allowed or denied.

Rule priorities must be unique within the same NSG and direction.

```mermaid
flowchart TD
    Start["Incoming Packet"]
    Rule100["Evaluate Priority 100"]
    Rule200["Evaluate Priority 200"]
    Rule300["Evaluate Priority 300"]
    Default["Default Security Rules"]
    Allow["Allow Traffic"]
    Deny["Deny Traffic"]

    Start --> Rule100
    Rule100 -->|Match| Allow
    Rule100 -->|No Match| Rule200
    Rule200 -->|Match| Allow
    Rule200 -->|No Match| Rule300
    Rule300 -->|Match| Deny
    Rule300 -->|No Match| Default
    Default --> Allow
    Default --> Deny
```

# 🗁 Default Security Rules

Azure automatically creates default security rules in every NSG.

These rules cannot be deleted, but custom rules with higher priority can override them when their conditions match.

Important default inbound rules include:

| Priority | Name | Access |
|---:|---|---|
| 65000 | AllowVNetInBound | Allow |
| 65001 | AllowAzureLoadBalancerInBound | Allow |
| 65500 | DenyAllInBound | Deny |

Important default outbound rules include:

| Priority | Name | Access |
|---:|---|---|
| 65000 | AllowVnetOutBound | Allow |
| 65001 | AllowInternetOutBound | Allow |
| 65500 | DenyAllOutBound | Deny |

These are simplified representations of the default rules. Their source and destination conditions are also important when evaluating traffic.

# 🗁 Service Tags

Service tags represent groups of Azure IP address prefixes associated with specific services or network scopes.

They simplify security rule management because administrators do not need to maintain individual IP ranges manually.

Common service tags include:

| Service tag | Purpose |
|---|---|
| `VirtualNetwork` | Addresses within the virtual network scope |
| `Internet` | Addresses outside the virtual network scope |
| `AzureLoadBalancer` | Azure platform load balancer traffic |
| `Storage` | Azure Storage service |
| `AzureCloud` | Azure public cloud address ranges |
| `AzureMonitor` | Azure Monitor service traffic |
| `VirtualNetworkGateway` | Virtual network gateway-related traffic |

Example:

Allow inbound HTTPS traffic from the internet:

```text
Source: Internet
Destination: Any
Protocol: TCP
Destination Port: 443
Access: Allow
```

Service tags are maintained by Microsoft and can simplify rules for services whose address ranges change over time.

# 🗁 Application Security Groups

Application Security Groups (ASGs) allow administrators to group virtual machine network interfaces logically.

Instead of defining security rules using individual IP addresses, administrators can reference application security groups.

For example:

* `asg-web`
* `asg-api`
* `asg-database`

An NSG rule can allow traffic from the API group to the database group.

```mermaid
flowchart TD
    Internet["Internet"]
    Web["Web Tier<br/>asg-web"]
    API["API Tier<br/>asg-api"]
    DB["Database Tier<br/>asg-database"]

    Internet -->|HTTPS 443| Web
    Web -->|API Port| API
    API -->|Database Port| DB
```

ASGs simplify security policy management when virtual machines are added, removed, or assigned new IP addresses.

ASGs are supported for network interfaces in the same virtual network and must be used within their applicable Azure networking constraints.

# 🗁 Subnet-Level NSG Association

An NSG can be associated with a subnet.

Every network interface in that subnet is subject to the subnet-level NSG rules.

Example:

```text
VNet: vnet-production

Subnet: snet-web
NSG: nsg-web

Subnet: snet-api
NSG: nsg-api

Subnet: snet-database
NSG: nsg-database
```

This approach is useful for applying consistent security policies to entire application tiers.

# 🗁 Network Interface-Level NSG Association

An NSG can also be associated with an individual network interface.

This provides more granular control over a specific virtual machine.

Example:

```text
Virtual Machine: vm-admin
Network Interface: nic-admin
NSG: nsg-admin
```

This is useful when a particular machine requires additional security restrictions beyond its subnet-level policy.

# 🗁 Combining Subnet and NIC NSGs

A subnet and a network interface can both have an associated NSG.

For inbound traffic, applicable subnet-level and NIC-level rules are both evaluated. For outbound traffic, both levels are also evaluated.

Traffic must be allowed by both applicable NSGs.

```mermaid
flowchart TD
    External["Incoming Traffic"]
    SubnetNSG["Subnet NSG"]
    NICNSG["NIC NSG"]
    VM["Virtual Machine"]

    External --> SubnetNSG
    SubnetNSG -->|Allowed| NICNSG
    SubnetNSG -->|Denied| Drop1["Dropped"]
    NICNSG -->|Allowed| VM
    NICNSG -->|Denied| Drop2["Dropped"]
```

An allow rule at one level does not override a deny rule at the other level.

# 🗁 Creating an NSG Using Azure Portal

To create an NSG:

1. Sign in to the Azure Portal.
2. Search for **Network Security Groups**.
3. Select **Create**.
4. Choose the subscription.
5. Select the resource group.
6. Enter the NSG name.
7. Select the Azure region.
8. Review the configuration.
9. Select **Create**.

Example:

| Setting | Value |
|---|---|
| Name | `nsg-web` |
| Resource Group | `rg-networking` |
| Region | `East US` |

After deployment, open the NSG and configure inbound and outbound security rules.

# 🗁 Creating an NSG Using Azure CLI

Azure CLI provides commands for creating and managing NSGs.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-nsg-lab \
  --location eastus
```

**Step 3: Create an NSG**

```bash
az network nsg create \
  --resource-group rg-nsg-lab \
  --name nsg-web \
  --location eastus
```

**Step 4: Inspect the NSG**

```bash
az network nsg show \
  --resource-group rg-nsg-lab \
  --name nsg-web \
  --output json
```

# 🗁 Creating an Inbound Security Rule

Suppose a web server must accept HTTPS traffic from the internet.

Create an inbound rule:

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-https \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 443
```

This permits inbound TCP traffic to destination port `443`.

The virtual machine must also have a functioning web service and a valid network path.

# 🗁 Restricting SSH Access

SSH normally uses TCP port `22`.

Instead of allowing SSH from the entire internet, restrict it to a trusted administrative IP address.

Example:

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-ssh-admin \
  --priority 200 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes 203.0.113.10/32 \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 22
```

Replace `203.0.113.10/32` with the actual trusted administrative public IP prefix.

# 🗁 Restricting RDP Access

Remote Desktop Protocol normally uses TCP port `3389`.

Restrict RDP access to a trusted management network.

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-rdp-admin \
  --priority 210 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes 203.0.113.20/32 \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 3389
```

The example address is illustrative. Use an approved management address range.

# 🗁 Creating a Deny Rule

A custom deny rule can block traffic matching a specific condition.

Example: deny inbound Telnet traffic.

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name deny-telnet \
  --priority 300 \
  --direction Inbound \
  --access Deny \
  --protocol Tcp \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 23
```

The rule blocks matching inbound TCP connections to destination port `23`.

# 🗁 Creating an Outbound Security Rule

Suppose application servers need outbound HTTPS access.

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-outbound-https \
  --priority 100 \
  --direction Outbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes Internet \
  --destination-port-ranges 443
```

This creates an outbound allow rule for TCP port `443`.

Remember that outbound connectivity also depends on effective routing and the applicable Azure outbound connectivity configuration.

# 🗁 Associating an NSG with a Subnet

Create a VNet:

```bash
az network vnet create \
  --resource-group rg-nsg-lab \
  --name vnet-security \
  --location eastus \
  --address-prefixes 10.90.0.0/16
```

Create a subnet:

```bash
az network vnet subnet create \
  --resource-group rg-nsg-lab \
  --vnet-name vnet-security \
  --name snet-web \
  --address-prefixes 10.90.1.0/24
```

Associate the NSG:

```bash
az network vnet subnet update \
  --resource-group rg-nsg-lab \
  --vnet-name vnet-security \
  --name snet-web \
  --network-security-group nsg-web
```

Verify the association:

```bash
az network vnet subnet show \
  --resource-group rg-nsg-lab \
  --vnet-name vnet-security \
  --name snet-web \
  --query networkSecurityGroup.id \
  --output tsv
```

# 🗁 Associating an NSG with a Network Interface

An NSG can be associated with an existing network interface.

```bash
az network nic update \
  --resource-group rg-nsg-lab \
  --name nic-web \
  --network-security-group nsg-web
```

Verify the association:

```bash
az network nic show \
  --resource-group rg-nsg-lab \
  --name nic-web \
  --query networkSecurityGroup.id \
  --output tsv
```

The network interface must exist in the specified resource group.

# 🗁 Managing NSG Rules

List all rules:

```bash
az network nsg rule list \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --output table
```

Inspect a specific rule:

```bash
az network nsg rule show \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-https \
  --output json
```

Update a rule:

```bash
az network nsg rule update \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-https \
  --destination-port-ranges 443 8443
```

Delete a rule:

```bash
az network nsg rule delete \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-web \
  --name allow-https
```

# 🗁 Creating Application Security Groups

Create an ASG:

```bash
az network asg create \
  --resource-group rg-nsg-lab \
  --name asg-web \
  --location eastus
```

Create additional application groups:

```bash
az network asg create \
  --resource-group rg-nsg-lab \
  --name asg-api \
  --location eastus

az network asg create \
  --resource-group rg-nsg-lab \
  --name asg-database \
  --location eastus
```

ASGs can then be associated with supported network interfaces and referenced in NSG rules.

# 🗁 NSG Rule Using Application Security Groups

Example: allow API-tier traffic to the database tier over TCP port `5432`.

```bash
az network nsg rule create \
  --resource-group rg-nsg-lab \
  --nsg-name nsg-database \
  --name allow-api-postgresql \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-asgs asg-api \
  --source-port-ranges '*' \
  --destination-asgs asg-database \
  --destination-port-ranges 5432
```

This rule assumes that both ASGs exist and the relevant network interfaces are members of those groups.

# 🗁 Inspecting Effective Security Rules

Effective security rules show the combined security policy applied to a network interface.

Use Azure CLI:

```bash
az network nic list-effective-nsg \
  --resource-group rg-nsg-lab \
  --name nic-web \
  --output json
```

This command helps identify the security rules affecting a particular network interface.

Effective rules are especially useful when both subnet-level and NIC-level NSGs are configured.

# 🗁 Network Watcher IP Flow Verify

Network Watcher IP Flow Verify helps determine whether a particular packet is allowed or denied by the effective security rules.

It evaluates a flow using parameters such as:

* Virtual machine.
* Network interface.
* Local IP address.
* Local port.
* Remote IP address.
* Remote port.
* Protocol.
* Direction.

Example:

```bash
az network watcher test-ip-flow \
  --resource-group rg-nsg-lab \
  --vm vm-web \
  --nic nic-web \
  --direction Inbound \
  --protocol TCP \
  --local 10.90.1.4:443 \
  --remote 203.0.113.10:50000
```

The example assumes that the specified virtual machine and network interface exist and are in the relevant resource group.

IP Flow Verify identifies the NSG rule responsible for the allow or deny result.

# 🗁 NSG Flow Logs

NSG Flow Logs record information about IP traffic flowing through supported network resources.

They can help administrators investigate:

* Allowed traffic.
* Denied traffic.
* Unexpected connection attempts.
* Network communication patterns.
* Security policy effectiveness.

NSG Flow Logs are being retired on September 30, 2027. For new monitoring designs, use Virtual Network Flow Logs where appropriate.

# 🗁 NSGs and Azure Firewall

NSGs and Azure Firewall provide different levels of network security.

| Feature | NSG | Azure Firewall |
|---|---|---|
| Security layer | Network filtering | Centralized managed network security |
| Traffic filtering | IP, port, protocol | Network and application rules |
| Deployment | Subnet or NIC association | Dedicated firewall deployment |
| Centralized policy | Limited to associated NSGs | Centralized policy management |
| Threat intelligence | Not a firewall inspection feature | Supported through Azure Firewall capabilities |
| Typical use | Workload segmentation | Centralized traffic inspection and control |

An NSG is commonly used for workload-level filtering, while Azure Firewall provides centralized network security controls.

# 🗁 NSGs and Azure Application Gateway

Azure Application Gateway operates at the application delivery layer and can provide HTTP and HTTPS traffic management.

An NSG can restrict access to the Application Gateway subnet and backend workloads.

Example architecture:

```mermaid
flowchart TD
    Internet["Internet"]
    NSG["Application Gateway Subnet NSG"]
    Gateway["Application Gateway"]
    WebNSG["Web Subnet NSG"]
    Web["Web Application"]
    APINSG["API Subnet NSG"]
    API["API Service"]
    DBNSG["Database Subnet NSG"]
    DB["Database"]

    Internet --> NSG
    NSG --> Gateway
    Gateway --> WebNSG
    WebNSG --> Web
    Web --> APINSG
    APINSG --> API
    API --> DBNSG
    DBNSG --> DB
```

The NSG rules must permit the required communication, including the platform and health-probe traffic needed by the deployed services.

# 🗁 Troubleshooting Network Security Groups

| Problem | Possible cause | Investigation |
|---|---|---|
| VM is unreachable | Inbound traffic denied | Inspect effective security rules |
| SSH connection fails | Port 22 blocked | Check inbound TCP rules |
| RDP connection fails | Port 3389 blocked | Check management access rules |
| HTTPS unavailable | Port 443 blocked | Inspect inbound rules and application listener |
| Database connection fails | Database port denied | Verify source, destination, and port |
| Outbound requests fail | Outbound traffic denied | Inspect outbound rules |
| Expected allow rule has no effect | Higher-priority deny rule | Review rule priority |
| Traffic is unexpectedly denied | Subnet or NIC NSG restriction | Inspect both associations |
| Application Gateway health probe fails | Required probe traffic blocked | Review service-specific NSG requirements |
| Rules do not match expected traffic | Incorrect source or destination | Verify actual packet addresses and ports |

A systematic troubleshooting workflow:

```mermaid
flowchart TD
    Start["Connectivity Problem"]
    Association["Check NSG Associations"]
    Rules["Review Inbound and Outbound Rules"]
    Priority["Check Rule Priorities"]
    Effective["Inspect Effective Security Rules"]
    Flow["Run IP Flow Verify"]
    Routing["Inspect Effective Routes"]
    Host["Check OS Firewall and Service"]
    Result["Confirm Connectivity"]

    Start --> Association
    Association --> Rules
    Rules --> Priority
    Priority --> Effective
    Effective --> Flow
    Flow --> Routing
    Routing --> Host
    Host --> Result
```

# 🗁 Best Practices

Recommended NSG security practices:

* Follow the principle of least privilege.
* Allow only required ports and protocols.
* Restrict SSH and RDP to trusted administrative networks.
* Avoid unrestricted inbound management access.
* Use separate NSGs for distinct application tiers.
* Use Application Security Groups for logical workload grouping.
* Use meaningful rule names.
* Maintain a documented priority convention.
* Review both inbound and outbound rules.
* Understand the default security rules.
* Inspect effective security rules when troubleshooting.
* Use service tags where appropriate.
* Combine NSGs with Azure Firewall for centralized inspection.
* Monitor security events and network traffic.
* Remove obsolete rules.
* Test security changes before production deployment.

# 🗁 Practical Lab

**Objective:** Create an NSG, configure inbound and outbound rules, associate it with a subnet, and inspect the resulting configuration.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-nsg-practice \
  --location eastus
```

**Step 2: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-nsg-practice \
  --name vnet-practice \
  --location eastus \
  --address-prefixes 10.100.0.0/16
```

**Step 3: Create a subnet**

```bash
az network vnet subnet create \
  --resource-group rg-nsg-practice \
  --vnet-name vnet-practice \
  --name snet-web \
  --address-prefixes 10.100.1.0/24
```

**Step 4: Create an NSG**

```bash
az network nsg create \
  --resource-group rg-nsg-practice \
  --name nsg-web \
  --location eastus
```

**Step 5: Allow inbound HTTPS**

```bash
az network nsg rule create \
  --resource-group rg-nsg-practice \
  --nsg-name nsg-web \
  --name allow-https \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 443
```

**Step 6: Allow SSH from a trusted address**

```bash
az network nsg rule create \
  --resource-group rg-nsg-practice \
  --nsg-name nsg-web \
  --name allow-ssh-admin \
  --priority 200 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes 203.0.113.10/32 \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 22
```

Replace the example address with an approved administrative IP address.

**Step 7: Add an outbound HTTPS rule**

```bash
az network nsg rule create \
  --resource-group rg-nsg-practice \
  --nsg-name nsg-web \
  --name allow-outbound-https \
  --priority 100 \
  --direction Outbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes Internet \
  --destination-port-ranges 443
```

**Step 8: Associate the NSG with the subnet**

```bash
az network vnet subnet update \
  --resource-group rg-nsg-practice \
  --vnet-name vnet-practice \
  --name snet-web \
  --network-security-group nsg-web
```

**Step 9: Inspect security rules**

```bash
az network nsg rule list \
  --resource-group rg-nsg-practice \
  --nsg-name nsg-web \
  --output table
```

**Step 10: Inspect the NSG**

```bash
az network nsg show \
  --resource-group rg-nsg-practice \
  --name nsg-web \
  --output json
```

**Step 11: Clean up**

```bash
az group delete \
  --name rg-nsg-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure Network Security Group?
2. What is the difference between inbound and outbound rules?
3. Which properties define an NSG security rule?
4. How does Azure evaluate rule priorities?
5. What is the purpose of default security rules?
6. What are service tags?
7. What is an Application Security Group?
8. What is the difference between subnet-level and NIC-level NSGs?
9. Can a subnet and NIC both have associated NSGs?
10. How are rules evaluated when both NSGs apply?
11. What is the purpose of the `VirtualNetwork` service tag?
12. How can you restrict SSH access to a trusted IP?
13. How can you allow HTTPS traffic?
14. What is the purpose of IP Flow Verify?
15. How can you inspect effective security rules?
16. What is the difference between an NSG and Azure Firewall?
17. Why is least-privilege network access important?
18. How can NSGs support application-tier segmentation?
19. What can cause an allow rule to be ineffective?
20. Why should outbound security rules be reviewed?

# 🗁 Official Documentation

* [Network Security Groups Overview](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
* [Create, Change, or Delete a Network Security Group](https://learn.microsoft.com/azure/virtual-network/manage-network-security-group)
* [Azure CLI Network Security Groups](https://learn.microsoft.com/cli/azure/network/nsg)
* [Azure CLI Network Security Rules](https://learn.microsoft.com/cli/azure/network/nsg/rule)
* [Application Security Groups](https://learn.microsoft.com/azure/virtual-network/application-security-groups)
* [Azure Virtual Network Service Tags](https://learn.microsoft.com/azure/virtual-network/service-tags-overview)
* [Network Watcher IP Flow Verify](https://learn.microsoft.com/azure/network-watcher/network-watcher-ip-flow-verify-overview)
* [Virtual Network Flow Logs](https://learn.microsoft.com/azure/network-watcher/vnet-flow-logs-overview)
* [Azure Firewall Overview](https://learn.microsoft.com/azure/firewall/overview)
* [Application Gateway Infrastructure Configuration](https://learn.microsoft.com/azure/application-gateway/configuration-infrastructure)

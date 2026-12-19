# Azure DNS

Azure DNS is a domain name system hosting service that provides DNS resolution using Microsoft's global Azure infrastructure.

DNS translates human-readable domain names into IP addresses and other resource records that applications and network clients use to locate services.

For example:

```text
www.example.com
       |
       v
DNS Resolution
       |
       v
203.0.113.10
```

Azure DNS allows organizations to host and manage DNS zones and records using Azure Resource Manager, Azure Portal, Azure CLI, and automation tools.

Azure DNS supports public DNS zones and private DNS zones.

Common use cases include:

* Hosting public domain DNS records.
* Managing private DNS names inside Azure virtual networks.
* Resolving internal application endpoints.
* Managing DNS records through infrastructure as code.
* Connecting private endpoints to private DNS zones.
* Supporting hybrid DNS architectures.
* Automating DNS record management.

# 🗁 What Is DNS?

Domain Name System (DNS) is a distributed hierarchical naming system that translates domain names into information required to locate network resources.

Applications generally use domain names rather than requiring users to remember IP addresses.

Example:

```text
Domain: api.example.com
IPv4:   203.0.113.20
IPv6:   2001:db8::20
```

When a client requests `api.example.com`, a DNS resolver searches for the corresponding DNS records and returns the required information.

```mermaid
flowchart TD
    Client["Client Application"]
    Resolver["DNS Resolver"]
    Root["Root DNS Server"]
    TLD["TLD DNS Server"]
    Authoritative["Authoritative DNS Server"]
    Answer["DNS Answer"]
    
    Client --> Resolver
    Resolver --> Root
    Root --> TLD
    TLD --> Authoritative
    Authoritative --> Answer
    Answer --> Client
```

DNS can provide more than IP addresses. It also supports records for mail routing, aliases, service discovery, and domain verification.

# 🗁 What Is Azure DNS?

Azure DNS is a DNS hosting service that manages DNS zones and DNS records.

It provides authoritative DNS hosting for domains and private DNS resolution within Azure virtual networks.

Azure DNS supports two main zone types:

| Zone type | Purpose | Visibility |
|---|---|---|
| Public DNS zone | Resolves publicly accessible domain names | Public DNS infrastructure |
| Private DNS zone | Resolves internal domain names | Linked virtual networks |

Azure DNS is a DNS hosting service. It does not automatically register domain names or replace every DNS resolver in an organization's network.

# 🗁 Public DNS Zones

A public DNS zone hosts DNS records for a domain that must be resolvable through public DNS.

Example:

```text
Domain: example.com

A       example.com             203.0.113.10
A       www.example.com         203.0.113.10
A       api.example.com         203.0.113.20
CNAME   shop.example.com        www.example.com
MX      example.com             mail.example.com
TXT     example.com             "v=spf1 ..."
```

Public DNS zones are commonly used for:

* Websites.
* Public APIs.
* Email infrastructure.
* Domain verification.
* Public application endpoints.
* Service discovery.

A public DNS zone becomes authoritative for a domain when the domain's registrar or parent DNS configuration delegates the domain to the Azure DNS name servers.

# 🗁 Private DNS Zones

Azure Private DNS provides DNS resolution for internal resources.

A private DNS zone is not publicly resolvable through the public DNS hierarchy.

Example:

```text
Private Zone: internal.example.com

A   api.internal.example.com       10.150.1.10
A   db.internal.example.com        10.150.2.10
A   cache.internal.example.com     10.150.3.10
```

Applications running in linked virtual networks can resolve these names using Azure-provided DNS resolution.

Common use cases include:

* Internal APIs.
* Private databases.
* Private application services.
* Virtual machine hostnames.
* Private endpoint name resolution.
* Internal service discovery.

```mermaid
flowchart TD
    VNet1["Virtual Network 1"]
    VNet2["Virtual Network 2"]
    PrivateDNS["Azure Private DNS Zone"]
    API["api.internal.example.com"]
    DB["db.internal.example.com"]

    VNet1 --> PrivateDNS
    VNet2 --> PrivateDNS
    PrivateDNS --> API
    PrivateDNS --> DB
```

Virtual networks must be linked to the private DNS zone for the intended resolution behavior.

# 🗁 Public DNS vs Private DNS

| Feature | Public DNS | Private DNS |
|---|---|---|
| DNS visibility | Public | Private |
| Typical domain | `example.com` | `internal.example.com` |
| Public internet resolution | Yes, when delegated and configured | No |
| Virtual network linking | Not required | Required for Azure private resolution |
| Common use | Public websites and APIs | Internal services |
| Management | DNS zone and record sets | DNS zone, record sets, and virtual network links |

Choose the zone type according to the intended visibility and network architecture.

# 🗁 DNS Zones

A DNS zone is an administrative container for DNS records belonging to a DNS namespace.

For example:

```text
Zone: example.com

Records:
  example.com
  www.example.com
  api.example.com
  mail.example.com
  ftp.example.com
```

A zone can contain different record types.

Azure DNS manages DNS zones as Azure resources, allowing them to be controlled using role-based access control and deployment automation.

# 🗁 DNS Record Types

DNS records contain information used by DNS resolvers and applications.

| Record | Purpose | Example |
|---|---|---|
| A | Maps a hostname to an IPv4 address | `www → 203.0.113.10` |
| AAAA | Maps a hostname to an IPv6 address | `www → 2001:db8::10` |
| CNAME | Maps a hostname to another hostname | `shop → www.example.com` |
| MX | Specifies mail exchange servers | `mail.example.com` |
| TXT | Stores text data | Domain verification |
| NS | Specifies authoritative name servers | Azure DNS name servers |
| SOA | Contains zone authority information | Zone metadata |
| SRV | Specifies service location and port | Application service discovery |
| PTR | Supports reverse DNS lookup | IP address to hostname |

# 🗁 A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
Name: www
Type: A
Value: 203.0.113.10
TTL: 3600
```

The resulting DNS name is:

```text
www.example.com
```

A records are commonly used for websites, virtual machines, and public application endpoints.

# 🗁 AAAA Record

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
Name: www
Type: AAAA
Value: 2001:db8::10
TTL: 3600
```

It allows clients with IPv6 connectivity to resolve the domain to an IPv6 address.

# 🗁 CNAME Record

A CNAME record maps one hostname to another hostname.

Example:

```text
Name: shop
Type: CNAME
Value: www.example.com
```

The resulting DNS name is:

```text
shop.example.com
```

A CNAME record is useful when multiple hostnames should resolve through a common canonical hostname.

A CNAME cannot coexist with other record types at the same owner name. The zone apex also has special restrictions because it must contain SOA and NS records.

# 🗁 MX Record

An MX record specifies the mail servers responsible for receiving email for a domain.

Example:

```text
Domain: example.com

Priority: 10
Mail Server: mail.example.com
```

Lower numerical priority values represent higher preference.

MX records are commonly used with email services such as Microsoft 365 and other mail hosting providers.

# 🗁 TXT Record

TXT records store arbitrary text data associated with a DNS name.

Common uses include:

* Domain ownership verification.
* SPF configuration.
* DKIM-related DNS data.
* DMARC policies.
* Application verification.

Example:

```text
Name: example.com
Type: TXT
Value: "v=spf1 include:example.net -all"
```

TXT records do not directly map hostnames to IP addresses.

# 🗁 NS Record

NS records identify the authoritative name servers for a DNS zone or delegated subdomain.

Example:

```text
example.com NS ns1-01.azure-dns.com
example.com NS ns2-01.azure-dns.net
```

Azure DNS provides authoritative name servers when a public DNS zone is created.

The domain's registrar or parent zone must delegate the domain to the assigned Azure name servers.

# 🗁 SOA Record

The Start of Authority (SOA) record contains administrative information about a DNS zone.

It includes information such as:

* Primary name server.
* Responsible party.
* Serial number.
* Refresh interval.
* Retry interval.
* Expiration interval.
* Negative caching parameters.

Azure DNS manages the SOA record for its hosted zones.

# 🗁 TTL

Time to Live (TTL) defines how long DNS resolvers may cache a record.

TTL is measured in seconds.

Example:

```text
Record: www.example.com
TTL: 300
```

A resolver can cache the record for up to 300 seconds before it needs to refresh it.

Common TTL examples:

| TTL | Duration | Typical use |
|---|---|---|
| 60 | 1 minute | Frequently changing records |
| 300 | 5 minutes | Planned migrations |
| 3600 | 1 hour | General application records |
| 86400 | 24 hours | Stable records |

Lower TTL values can improve the speed at which clients observe DNS changes, but they can increase DNS query volume.

Changing a record's TTL does not immediately remove copies already cached under its previous TTL.

# 🗁 DNS Resolution in Azure

Azure virtual machines use DNS resolution to locate resources and services.

By default, Azure virtual networks use Azure-provided DNS.

A virtual network can also be configured to use custom DNS servers.

The DNS configuration affects virtual machines and other resources using the virtual network's DNS settings.

```mermaid
flowchart TD
    VM["Azure Virtual Machine"]
    VNet["Virtual Network DNS Configuration"]
    AzureDNS["Azure-Provided DNS"]
    CustomDNS["Custom DNS Server"]
    Answer["DNS Resolution Result"]

    VM --> VNet
    VNet --> AzureDNS
    VNet --> CustomDNS
    AzureDNS --> Answer
    CustomDNS --> Answer
```

Custom DNS servers are useful for hybrid environments and centralized DNS management.

# 🗁 Azure Private DNS Virtual Network Links

A virtual network link connects an Azure virtual network to an Azure Private DNS zone.

This allows resources in the linked network to resolve records from the private zone.

Important properties include:

* Virtual network.
* Private DNS zone.
* Registration setting.
* Link configuration.

Example:

```text
Private DNS Zone:
  internal.example.com

Virtual Network:
  vnet-production

Registration:
  Disabled
```

A virtual network link can also enable automatic registration for supported virtual machine scenarios.

# 🗁 Automatic DNS Registration

Azure Private DNS supports automatic registration of virtual machine records for linked virtual networks when registration is enabled.

When a supported virtual machine is created, Azure can automatically register its hostname and private IP address in the linked private DNS zone.

Example:

```text
VM Name: vm-app-01
Private IP: 10.150.1.10

Private DNS Record:
vm-app-01.internal.example.com
    -> 10.150.1.10
```

Automatic registration is useful for dynamic environments where virtual machines are frequently created and removed.

A private DNS zone supports one registration virtual network link, while additional networks can be linked for resolution without registration.

# 🗁 Azure DNS Private Resolver

Azure DNS Private Resolver provides managed DNS forwarding between Azure virtual networks and external DNS infrastructure.

It supports hybrid DNS architectures without requiring organizations to deploy and maintain their own DNS forwarding virtual machines.

It provides:

* Inbound endpoints.
* Outbound endpoints.
* DNS forwarding rulesets.
* Virtual network links.

**Inbound Endpoint**

Allows external DNS clients or on-premises DNS servers to forward DNS queries into Azure for resolution.

**Outbound Endpoint**

Allows DNS queries from linked Azure virtual networks to be forwarded to external DNS servers through configured forwarding rules.

```mermaid
flowchart TD
    OnPrem["On-Premises Network"]
    OnPremDNS["On-Premises DNS"]
    Inbound["Resolver Inbound Endpoint"]
    AzureVNet["Azure Virtual Network"]
    PrivateDNS["Azure Private DNS Zone"]
    Outbound["Resolver Outbound Endpoint"]
    ExternalDNS["External DNS Server"]

    OnPrem --> OnPremDNS
    OnPremDNS --> Inbound
    Inbound --> AzureVNet
    AzureVNet --> PrivateDNS

    AzureVNet --> Outbound
    Outbound --> ExternalDNS
```

# 🗁 DNS Forwarding

DNS forwarding allows one DNS server to forward queries to another DNS server.

It is useful when a network needs to resolve names hosted in another DNS environment.

Example:

```text
Azure Virtual Network
        |
        v
Azure DNS Private Resolver
        |
        v
On-Premises DNS Server
        |
        v
internal.company.local
```

Forwarding rules can specify which DNS namespace should be forwarded and which DNS servers should receive the queries.

# 🗁 Hybrid DNS Architecture

Hybrid DNS connects on-premises DNS infrastructure with Azure DNS services.

A typical enterprise architecture may require:

* On-premises clients resolving Azure private resources.
* Azure virtual machines resolving on-premises resources.
* Shared internal DNS namespaces.
* Private endpoint name resolution.
* Centralized DNS forwarding.

```mermaid
flowchart TD
    OnPrem["On-Premises Network"]
    OnPremDNS["On-Premises DNS Server"]
    VPN["VPN or ExpressRoute"]
    Resolver["Azure DNS Private Resolver"]
    AzureVNet["Azure Virtual Network"]
    PrivateZone["Azure Private DNS Zone"]
    PrivateVM["Private Azure Resources"]

    OnPrem --> OnPremDNS
    OnPremDNS --> VPN
    VPN --> Resolver
    Resolver --> AzureVNet
    AzureVNet --> PrivateZone
    PrivateZone --> PrivateVM
```

The VPN or ExpressRoute connection provides network connectivity; DNS forwarding provides name resolution.

These are separate functions and both must be configured correctly.

# 🗁 Azure DNS and Private Endpoints

Azure Private Endpoints provide private IP connectivity to supported Azure services through Azure Private Link.

Private DNS zones are commonly used to resolve service hostnames to private endpoint IP addresses.

Example:

```text
Storage Account:
  mystorageaccount

Private Endpoint IP:
  10.150.4.10

Private DNS Zone:
  privatelink.blob.core.windows.net
```

A client accessing the storage account hostname can follow a DNS alias chain that ultimately resolves to the private endpoint IP address.

```mermaid
flowchart TD
    Client["Application Client"]
    Hostname["mystorageaccount.blob.core.windows.net"]
    Alias["Private Link DNS Alias"]
    PrivateZone["Private DNS Zone"]
    PrivateIP["Private Endpoint IP"]
    Storage["Azure Storage"]

    Client --> Hostname
    Hostname --> Alias
    Alias --> PrivateZone
    PrivateZone --> PrivateIP
    PrivateIP --> Storage
```

The exact private DNS zone depends on the Azure service and endpoint subresource.

# 🗁 Creating a Public DNS Zone Using Azure Portal

To create a public DNS zone:

1. Sign in to the Azure Portal.
2. Search for **DNS Zones**.
3. Select **Create**.
4. Choose the subscription.
5. Select a resource group.
6. Enter the domain name.
7. Select the resource group location.
8. Review the configuration.
9. Create the DNS zone.

Example:

| Setting | Value |
|---|---|
| Name | `example.com` |
| Resource Group | `rg-dns-lab` |
| Zone Type | Public DNS |

After creation, Azure assigns authoritative name servers to the zone.

Update the domain's delegation at the registrar to use those name servers.

# 🗁 Creating a Public DNS Zone Using Azure CLI

Azure CLI supports DNS zone management.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-dns-lab \
  --location eastus
```

**Step 3: Create a public DNS zone**

```bash
az network dns zone create \
  --resource-group rg-dns-lab \
  --name example.com
```

**Step 4: Inspect the zone**

```bash
az network dns zone show \
  --resource-group rg-dns-lab \
  --name example.com \
  --output json
```

**Step 5: Retrieve the authoritative name servers**

```bash
az network dns zone show \
  --resource-group rg-dns-lab \
  --name example.com \
  --query nameServers \
  --output tsv
```

Configure these name servers at the domain registrar or parent DNS provider to delegate the domain to Azure DNS.

# 🗁 Creating DNS Records Using Azure CLI

Create an A record:

```bash
az network dns record-set a add-record \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 203.0.113.10
```

Create another A record:

```bash
az network dns record-set a add-record \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --record-set-name api \
  --ipv4-address 203.0.113.20
```

Create a CNAME record:

```bash
az network dns record-set cname set-record \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --record-set-name shop \
  --cname www.example.com
```

Create a TXT record:

```bash
az network dns record-set txt add-record \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --record-set-name verification \
  --value "azure-dns-verification"
```

The TXT record will be available at:

```text
verification.example.com
```

# 🗁 Listing DNS Records

List all record sets in a zone:

```bash
az network dns record-set list \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --output table
```

Show an A record:

```bash
az network dns record-set a show \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --name www \
  --output json
```

Show a CNAME record:

```bash
az network dns record-set cname show \
  --resource-group rg-dns-lab \
  --zone-name example.com \
  --name shop \
  --output json
```

# 🗁 Creating a Private DNS Zone Using Azure CLI

Create a private DNS zone:

```bash
az network private-dns zone create \
  --resource-group rg-dns-lab \
  --name internal.example.com
```

Create an A record:

```bash
az network private-dns record-set a add-record \
  --resource-group rg-dns-lab \
  --zone-name internal.example.com \
  --record-set-name api \
  --ipv4-address 10.150.1.10
```

The resulting hostname is:

```text
api.internal.example.com
```

# 🗁 Linking a Virtual Network to a Private DNS Zone

Create a virtual network:

```bash
az network vnet create \
  --resource-group rg-dns-lab \
  --name vnet-dns \
  --location eastus \
  --address-prefixes 10.150.0.0/16 \
  --subnet-name snet-app \
  --subnet-prefixes 10.150.1.0/24
```

Create the virtual network link:

```bash
az network private-dns link vnet create \
  --resource-group rg-dns-lab \
  --zone-name internal.example.com \
  --name link-vnet-dns \
  --virtual-network vnet-dns \
  --registration-enabled false
```

This enables the linked virtual network to resolve records in the private DNS zone.

# 🗁 Configuring Automatic Registration

Create a registration-enabled virtual network link:

```bash
az network private-dns link vnet create \
  --resource-group rg-dns-lab \
  --zone-name internal.example.com \
  --name link-vnet-registration \
  --virtual-network vnet-dns \
  --registration-enabled true
```

Automatic registration is intended for supported virtual machine DNS records.

Use a separate registration-enabled virtual network link according to the zone's registration requirements.

# 🗁 Listing Private DNS Zones and Links

List private DNS zones:

```bash
az network private-dns zone list \
  --resource-group rg-dns-lab \
  --output table
```

List virtual network links:

```bash
az network private-dns link vnet list \
  --resource-group rg-dns-lab \
  --zone-name internal.example.com \
  --output table
```

Inspect a virtual network link:

```bash
az network private-dns link vnet show \
  --resource-group rg-dns-lab \
  --zone-name internal.example.com \
  --name link-vnet-dns \
  --output json
```

# 🗁 DNS Troubleshooting

DNS problems can cause applications to fail even when the underlying network connection is working.

Common symptoms include:

* Domain names cannot be resolved.
* Applications connect to an incorrect IP address.
* Private endpoints resolve to public addresses.
* Virtual machines cannot resolve internal hostnames.
* DNS changes are not visible immediately.
* Hybrid DNS forwarding fails.

| Problem | Possible cause | Investigation |
|---|---|---|
| Domain does not resolve | Missing DNS record | Inspect the zone |
| Public domain returns wrong IP | Incorrect A or AAAA record | Check record values |
| Public domain is not authoritative | Incorrect delegation | Verify registrar name servers |
| Private hostname does not resolve | Missing VNet link | Inspect private DNS links |
| Private endpoint resolves publicly | Incorrect private DNS configuration | Inspect private zone and alias chain |
| DNS changes appear delayed | Cached record | Check TTL and resolver cache |
| On-premises cannot resolve Azure names | Missing forwarding or connectivity | Check resolver and VPN or ExpressRoute |
| Azure cannot resolve on-premises names | Missing outbound forwarding configuration | Inspect forwarding rules |
| VM cannot resolve custom DNS names | Incorrect VNet DNS settings | Inspect virtual network DNS configuration |

# 🗁 Useful DNS Troubleshooting Commands

**nslookup**

```bash
nslookup example.com
```

Query a specific DNS server:

```bash
nslookup example.com 8.8.8.8
```

**dig**

```bash
dig example.com
```

Inspect an A record:

```bash
dig example.com A
```

Inspect an MX record:

```bash
dig example.com MX
```

Inspect authoritative name servers:

```bash
dig example.com NS
```

Inspect the DNS resolution path:

```bash
dig +trace example.com
```

**Windows PowerShell**

```powershell
Resolve-DnsName example.com
```

Inspect a specific record type:

```powershell
Resolve-DnsName example.com -Type MX
```

Inspect the DNS client configuration:

```powershell
Get-DnsClientServerAddress
```

**Linux**

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Test DNS resolution:

```bash
getent hosts example.com
```

Flush the local systemd-resolved cache when that service is in use:

```bash
sudo resolvectl flush-caches
```

# 🗁 Best Practices

Recommended Azure DNS practices:

* Separate public and private DNS namespaces where appropriate.
* Use private DNS zones for internal service discovery.
* Use descriptive and consistent DNS naming conventions.
* Configure appropriate TTL values.
* Keep public DNS records synchronized with application endpoint changes.
* Use Azure RBAC to control DNS zone management.
* Use automation for repeatable DNS deployments.
* Validate domain delegation after creating public DNS zones.
* Monitor DNS resolution and forwarding behavior.
* Avoid exposing internal service records through public DNS.
* Use Azure DNS Private Resolver for managed hybrid DNS forwarding.
* Use service-specific private DNS zones for private endpoints.
* Review private DNS virtual network links.
* Avoid conflicting DNS records across linked private zones.
* Plan DNS forwarding rules to prevent forwarding loops.
* Test DNS resolution from both Azure and on-premises networks.
* Document DNS ownership, delegation, and record dependencies.

# 🗁 Practical Lab

**Objective:** Create a public DNS zone, add records, create a private DNS zone, and link a virtual network.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-dns-practice \
  --location eastus
```

**Step 2: Create a public DNS zone**

```bash
az network dns zone create \
  --resource-group rg-dns-practice \
  --name example.com
```

**Step 3: Create an A record**

```bash
az network dns record-set a add-record \
  --resource-group rg-dns-practice \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 203.0.113.50
```

**Step 4: Create a CNAME record**

```bash
az network dns record-set cname set-record \
  --resource-group rg-dns-practice \
  --zone-name example.com \
  --record-set-name app \
  --cname www.example.com
```

**Step 5: Inspect the public records**

```bash
az network dns record-set list \
  --resource-group rg-dns-practice \
  --zone-name example.com \
  --output table
```

**Step 6: Create a private DNS zone**

```bash
az network private-dns zone create \
  --resource-group rg-dns-practice \
  --name internal.example.com
```

**Step 7: Create a private A record**

```bash
az network private-dns record-set a add-record \
  --resource-group rg-dns-practice \
  --zone-name internal.example.com \
  --record-set-name api \
  --ipv4-address 10.160.1.10
```

**Step 8: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-dns-practice \
  --name vnet-dns-practice \
  --location eastus \
  --address-prefixes 10.160.0.0/16 \
  --subnet-name snet-app \
  --subnet-prefixes 10.160.1.0/24
```

**Step 9: Link the virtual network**

```bash
az network private-dns link vnet create \
  --resource-group rg-dns-practice \
  --zone-name internal.example.com \
  --name link-practice \
  --virtual-network vnet-dns-practice \
  --registration-enabled false
```

**Step 10: Inspect the private DNS link**

```bash
az network private-dns link vnet list \
  --resource-group rg-dns-practice \
  --zone-name internal.example.com \
  --output table
```

**Step 11: Clean up**

```bash
az group delete \
  --name rg-dns-practice \
  --yes \
  --no-wait
```

The public DNS lab uses an illustrative IP address. The private DNS lab demonstrates zone and link configuration; verify resolution from a virtual machine connected to the linked virtual network.

# 🗁 Knowledge Check

1. What is DNS?
2. What is Azure DNS?
3. What is the difference between public and private DNS zones?
4. What is a DNS zone?
5. What is an A record?
6. What is an AAAA record?
7. What is a CNAME record?
8. What is an MX record?
9. What is a TXT record?
10. What is an NS record?
11. What is an SOA record?
12. What is TTL?
13. How does Azure-provided DNS work?
14. What is an Azure Private DNS virtual network link?
15. What is automatic DNS registration?
16. What is Azure DNS Private Resolver?
17. What is the difference between inbound and outbound DNS endpoints?
18. How does DNS forwarding work?
19. How do private DNS zones support Azure Private Endpoints?
20. Why is DNS delegation required for public DNS zones?
21. How can you inspect DNS records using Azure CLI?
22. How would you troubleshoot a private hostname that does not resolve?
23. How would you connect on-premises DNS infrastructure to Azure private DNS?
24. Why should DNS TTL values be planned before an application migration?

# 🗁 Official Documentation

* [Azure DNS Overview](https://learn.microsoft.com/azure/dns/dns-overview)
* [Azure DNS Public Zones](https://learn.microsoft.com/azure/dns/dns-delegate-domain-azure-dns)
* [Azure DNS Private Zones](https://learn.microsoft.com/azure/dns/private-dns-overview)
* [Azure DNS Record Sets and Records](https://learn.microsoft.com/azure/dns/dns-zones-records)
* [Azure Private DNS Virtual Network Links](https://learn.microsoft.com/azure/dns/private-dns-virtual-network-links)
* [Azure Private DNS Automatic Registration](https://learn.microsoft.com/azure/dns/private-dns-autoregistration)
* [Azure DNS Private Resolver Overview](https://learn.microsoft.com/azure/dns/dns-private-resolver-overview)
* [Azure DNS Private Resolver Architecture](https://learn.microsoft.com/azure/dns/private-resolver-architecture)
* [Azure Private Endpoint DNS Configuration](https://learn.microsoft.com/azure/private-link/private-endpoint-dns)
* [Azure DNS CLI Reference](https://learn.microsoft.com/cli/azure/network/dns)
* [Azure Private DNS CLI Reference](https://learn.microsoft.com/cli/azure/network/private-dns)

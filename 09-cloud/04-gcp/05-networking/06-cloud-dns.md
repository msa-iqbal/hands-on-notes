# Google Cloud DNS

Google Cloud DNS is a scalable, managed Domain Name System (DNS) service that translates domain names into IP addresses and provides DNS hosting for internet-facing and private applications.

DNS allows users and applications to access services through human-readable domain names instead of remembering numerical IP addresses.

For example:

```text
www.example.com → 203.0.113.10
```

Google Cloud DNS provides authoritative DNS hosting, private DNS zones, DNS forwarding, DNS peering, and DNS policies.

It integrates with Google Cloud networking services and supports hybrid cloud environments.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand DNS fundamentals.
* Explain how DNS resolution works.
* Understand authoritative and recursive DNS servers.
* Differentiate public and private DNS zones.
* Understand DNS records and record types.
* Create and manage Cloud DNS zones.
* Configure DNS records using the Google Cloud CLI.
* Understand DNS forwarding and peering.
* Configure DNS for private networks.
* Understand DNS policies and forwarding.
* Troubleshoot DNS resolution problems.
* Apply DNS security and operational best practices.

# 🗁 What Is DNS?

DNS stands for Domain Name System.

It is a distributed naming system that maps domain names to information such as IP addresses, mail servers, and other service records.

Applications use DNS to discover the network endpoints associated with a domain.

Example:

```text
Domain:
    example.com

DNS Resolution:
    example.com → 203.0.113.10

Connection:
    Client → 203.0.113.10
```

DNS does not normally carry the application traffic itself. It provides the information needed to locate the destination.

# 🗁 Why DNS Is Important

DNS provides several important capabilities.

**Human-readable addressing**

Users can access services through domain names instead of memorizing IP addresses.

**Service discovery**

Applications can discover servers and services through DNS records.

**Infrastructure flexibility**

IP addresses can change while the public domain name remains the same.

**Load distribution**

DNS can return multiple addresses or use routing policies to influence endpoint selection.

**Private networking**

Organizations can resolve internal service names without exposing those names to the public internet.

**Hybrid connectivity**

DNS forwarding and peering allow workloads in different networks to resolve each other's names.

# 🗁 How DNS Resolution Works

When a client accesses a domain, it typically performs DNS resolution through a configured recursive resolver.

A simplified resolution process:

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive Resolver
    participant Root as Root DNS
    participant TLD as TLD DNS
    participant A as Authoritative DNS

    C->>R: Resolve www.example.com
    R->>Root: Find .com nameservers
    Root-->>R: TLD nameserver information
    R->>TLD: Find example.com nameservers
    TLD-->>R: Authoritative nameserver information
    R->>A: Query www.example.com
    A-->>R: Return IP address
    R-->>C: Return DNS response
```

This is a simplified recursive-resolution example. Real DNS resolution may use cached responses, DNS forwarding, or other resolver mechanisms.

# 🗁 DNS Components

| Component | Description |
|---|---|
| Domain name | Human-readable name such as `example.com` |
| DNS resolver | Resolves DNS queries for clients |
| Root nameserver | Provides delegation information for top-level domains |
| TLD nameserver | Provides delegation information for domains under a top-level domain |
| Authoritative nameserver | Stores and serves DNS records for a DNS zone |
| DNS zone | Administrative portion of the DNS namespace |
| DNS record | Information associated with a DNS name |

# 🗁 DNS Hierarchy

DNS uses a hierarchical namespace.

```mermaid
flowchart TD
    A["Root Domain (.)"]
    A --> B["com"]
    A --> C["org"]
    A --> D["net"]
    B --> E["example.com"]
    E --> F["www.example.com"]
    E --> G["mail.example.com"]
    E --> H["api.example.com"]
```

The hierarchy begins at the root domain and continues through top-level domains and individual domain names.

# 🗁 Public DNS vs Private DNS

Google Cloud DNS supports public and private managed zones.

| Feature | Public DNS Zone | Private DNS Zone |
|---|---|---|
| Visibility | Public DNS infrastructure | Authorized VPC networks |
| Resolution | Publicly accessible records | Private network clients |
| Typical use | Public websites and APIs | Internal services |
| Network requirement | Public DNS delegation | Authorized VPC association |
| Exposure | Public DNS records | Restricted DNS visibility |

Public and private zones can use the same domain suffix, allowing split-horizon DNS configurations.

# 🗁 Public DNS Zones

A public DNS zone contains records that are available through public DNS resolution.

Example:

```text
example.com
    A      → 203.0.113.10
    AAAA   → 2001:db8::10
    MX     → mail.example.com
    TXT    → Verification information
```

Public zones are useful for:

* Websites.
* Public APIs.
* Email services.
* Domain verification.
* Public application endpoints.

Creating a public managed zone in Google Cloud does not automatically make the domain use that zone.

You must configure the domain registrar or parent DNS provider to delegate the domain to the Cloud DNS nameservers.

# 🗁 Private DNS Zones

A private DNS zone provides DNS records that can be resolved by authorized VPC networks.

Example:

```text
internal.example.com

api.internal.example.com  → 10.10.1.10
db.internal.example.com   → 10.10.2.10
cache.internal.example.com → 10.10.3.10
```

Private DNS zones are useful for:

* Internal APIs.
* Private databases.
* Application service discovery.
* Private infrastructure.
* Hybrid cloud environments.

Private DNS records are not automatically published to public DNS.

# 🗁 DNS Record Types

DNS records define information associated with a domain name.

Important record types include:

| Record | Purpose | Example |
|---|---|---|
| A | Maps a hostname to an IPv4 address | `example.com → 203.0.113.10` |
| AAAA | Maps a hostname to an IPv6 address | `example.com → 2001:db8::10` |
| CNAME | Creates an alias to another hostname | `www → example.com` |
| MX | Defines mail exchange servers | `example.com → mail.example.com` |
| TXT | Stores text information | Domain verification |
| NS | Identifies authoritative nameservers | `ns-cloud-*.googledomains.com` |
| SOA | Contains zone authority information | Primary zone metadata |
| SRV | Defines service location information | `_sip._tcp.example.com` |
| PTR | Maps an IP address to a hostname | Reverse DNS lookup |
| CAA | Specifies authorized certificate authorities | `example.com → CA policy` |

The record types supported by Cloud DNS depend on DNS standards and service capabilities.

# 🗁 A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
example.com.    A    203.0.113.10
```

A records are commonly used for websites and public application endpoints.

# 🗁 AAAA Record

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
example.com.    AAAA    2001:db8::10
```

It enables IPv6-based name resolution.

# 🗁 CNAME Record

A CNAME record creates an alias from one hostname to another canonical hostname.

Example:

```text
www.example.com.    CNAME    example.com.
```

A CNAME record cannot coexist with other ordinary record data at the same owner name.

The DNS zone apex generally cannot be configured as a conventional CNAME because it must contain essential records such as SOA and NS.

# 🗁 MX Record

An MX record specifies the mail servers responsible for receiving email for a domain.

Example:

```text
example.com.    MX    10 mail.example.com.
```

The numerical value represents the mail server preference. Lower values indicate higher preference.

# 🗁 TXT Record

TXT records store text-based information associated with a DNS name.

Common uses include:

* SPF information.
* Domain ownership verification.
* DKIM-related public keys.
* DMARC policy publication.
* Service verification.

Example:

```text
example.com.    TXT    "v=spf1 include:_spf.example.net ~all"
```

TXT record syntax and values depend on the application or service using them.

# 🗁 TTL

TTL stands for Time To Live.

It defines how long a DNS record can remain cached by resolvers.

For example:

```text
example.com.    300    A    203.0.113.10
```

A TTL of 300 seconds allows a resolver to cache the record for up to five minutes, subject to resolver behavior.

Lower TTL values can help changes propagate through caches more quickly, while higher values can reduce DNS query volume.

# 🗁 What Is Google Cloud DNS?

Google Cloud DNS is a managed authoritative DNS service.

It allows administrators to create DNS zones and manage DNS records without operating their own authoritative DNS server infrastructure.

Important capabilities include:

* Public managed zones.
* Private managed zones.
* DNS forwarding zones.
* DNS peering zones.
* DNS policies.
* DNSSEC for supported public zones.
* Managed DNS record sets.
* Integration with VPC networks.

Cloud DNS is an authoritative DNS hosting service. It should not be confused with a general-purpose recursive DNS resolver for arbitrary internet domains.

# 🗁 Cloud DNS Architecture

A typical public DNS architecture:

```mermaid
flowchart TD
    A["Internet Client"]
    A --> B["Recursive DNS Resolver"]
    B --> C["Google Cloud DNS"]
    C --> D["Public Managed Zone"]
    D --> E["DNS Records"]
    B --> F["Application IP Address"]
    F --> G["Public Application"]
```

A private DNS architecture:

```mermaid
flowchart TD
    A["Compute Engine VM"]
    A --> B["VPC DNS Resolution"]
    B --> C["Cloud DNS Private Zone"]
    C --> D["Private DNS Records"]
    D --> E["Internal Service IP"]
```

# 🗁 Cloud DNS Managed Zones

A managed zone is an administrative container for DNS records.

A zone includes:

* DNS name.
* Visibility configuration.
* DNS records.
* DNSSEC configuration where supported.
* Associated VPC networks for private zones.

The zone name is a unique identifier within the Cloud DNS managed-zone collection of a project.

The DNS name identifies the namespace managed by the zone.

Example:

```text
Managed Zone Name:
    production-zone

DNS Name:
    example.com.

Visibility:
    Public
```

# 🗁 Creating a Public Managed Zone

Before creating a public zone, make sure you have selected the correct Google Cloud project and enabled the Cloud DNS API.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Cloud DNS API**

```bash
gcloud services enable dns.googleapis.com
```

**Step 3: Create a public managed zone**

```bash
gcloud dns managed-zones create production-zone \
  --dns-name=example.com. \
  --description="Production public DNS zone" \
  --visibility=public
```

**Step 4: Inspect the zone**

```bash
gcloud dns managed-zones describe production-zone
```

**Step 5: List managed zones**

```bash
gcloud dns managed-zones list
```

The created zone is authoritative within Google Cloud, but external DNS resolution requires correct domain delegation.

# 🗁 Creating a Public A Record

Create an A record:

```bash
gcloud dns record-sets create www.example.com. \
  --zone=production-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=203.0.113.10
```

Inspect the record:

```bash
gcloud dns record-sets list \
  --zone=production-zone
```

The example address `203.0.113.10` is reserved for documentation and is not a real public application endpoint.

Replace it with the actual public IP address of your application.

# 🗁 Creating an AAAA Record

Create an IPv6 record:

```bash
gcloud dns record-sets create www.example.com. \
  --zone=production-zone \
  --type=AAAA \
  --ttl=300 \
  --rrdatas=2001:db8::10
```

The example IPv6 address is reserved for documentation.

# 🗁 Creating a CNAME Record

Create an alias:

```bash
gcloud dns record-sets create app.example.com. \
  --zone=production-zone \
  --type=CNAME \
  --ttl=300 \
  --rrdatas=www.example.com.
```

Verify it:

```bash
gcloud dns record-sets list \
  --zone=production-zone
```

# 🗁 Updating DNS Records

Cloud DNS record sets are managed as complete record sets.

To update a record, delete the existing record set and create the replacement.

Example:

```bash
gcloud dns record-sets delete www.example.com. \
  --zone=production-zone \
  --type=A
```

Create the replacement:

```bash
gcloud dns record-sets create www.example.com. \
  --zone=production-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=203.0.113.20
```

For production automation, use transactional changes when multiple record modifications must be applied together.

# 🗁 DNS Record Transactions

Cloud DNS supports transactional DNS changes.

Transactions allow multiple record-set changes to be submitted together.

Start a transaction:

```bash
gcloud dns record-sets transaction start \
  --zone=production-zone
```

Add a deletion:

```bash
gcloud dns record-sets transaction remove www.example.com. \
  --zone=production-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=203.0.113.10
```

Add a replacement:

```bash
gcloud dns record-sets transaction add www.example.com. \
  --zone=production-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=203.0.113.20
```

Execute the transaction:

```bash
gcloud dns record-sets transaction execute \
  --zone=production-zone
```

The record changes are submitted as one DNS change operation.

# 🗁 Creating a Private DNS Zone

Private DNS zones provide name resolution inside authorized VPC networks.

**Step 1: Identify the VPC network**

```bash
gcloud compute networks list
```

**Step 2: Create a private managed zone**

```bash
gcloud dns managed-zones create internal-zone \
  --dns-name=internal.example.com. \
  --description="Private internal DNS zone" \
  --visibility=private \
  --networks=default
```

The `default` network must exist in the selected project.

**Step 3: Inspect the private zone**

```bash
gcloud dns managed-zones describe internal-zone
```

**Step 4: Create an internal A record**

```bash
gcloud dns record-sets create api.internal.example.com. \
  --zone=internal-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=10.10.1.10
```

**Step 5: Test resolution from an authorized VPC client**

```bash
dig api.internal.example.com
```

The client must use the VPC's supported DNS resolution path and have network connectivity to the destination service.

# 🗁 DNS Forwarding

DNS forwarding allows queries to be sent to DNS servers outside the Cloud DNS private-zone namespace.

It is particularly useful for hybrid environments where private DNS records are hosted in an on-premises network.

Example:

```mermaid
flowchart TD
    A["Google Cloud VM"]
    A --> B["Cloud DNS"]
    B --> C["Forwarding Zone"]
    C --> D["On-Premises DNS Server"]
    D --> E["Private DNS Response"]
    E --> B
    B --> A
```

Common use cases include:

* Resolving on-premises domain names.
* Accessing corporate DNS namespaces.
* Hybrid cloud service discovery.
* Integrating existing DNS infrastructure.

# 🗁 Creating a Forwarding Zone

A forwarding zone directs queries for a particular DNS suffix to configured target DNS servers.

Example:

```bash
gcloud dns managed-zones create corporate-forwarding-zone \
  --dns-name=corp.example.com. \
  --description="Forward corporate DNS queries" \
  --visibility=private \
  --networks=default \
  --forwarding-targets=10.20.0.10
```

The forwarding target must be reachable through the supported network architecture.

For production hybrid environments, configure the required Cloud VPN or Cloud Interconnect connectivity and firewall permissions.

# 🗁 DNS Peering

DNS peering allows one VPC network to resolve DNS names using the DNS configuration of another VPC network.

It is useful when separate projects or networks need controlled access to private DNS namespaces.

Example:

```mermaid
flowchart TD
    A["Application VPC"]
    A --> B["Cloud DNS Peering Zone"]
    B --> C["Target VPC"]
    C --> D["Private DNS Zone"]
    D --> E["DNS Records"]
```

DNS peering provides DNS resolution relationships. It does not automatically establish IP routing or network connectivity between the VPC networks.

# 🗁 Creating a DNS Peering Zone

A peering zone references a target VPC network.

Example:

```bash
gcloud dns managed-zones create peer-zone \
  --dns-name=services.internal.example.com. \
  --description="DNS peering to services VPC" \
  --visibility=private \
  --networks=application-vpc \
  --target-network=projects/TARGET_PROJECT_ID/global/networks/services-vpc
```

The target network must exist and the required permissions and connectivity must be configured.

# 🗁 DNS Policies

Cloud DNS policies control DNS behavior for VPC networks.

Depending on configuration, policies can support:

* Inbound DNS forwarding.
* Outbound DNS forwarding.
* Alternative DNS server configuration.
* Hybrid DNS resolution architectures.

DNS policies help organizations integrate Google Cloud DNS with external DNS infrastructure.

# 🗁 Inbound DNS Forwarding

Inbound DNS forwarding allows clients outside Google Cloud to query DNS names associated with a VPC network through designated forwarding entry points.

A typical use case is allowing on-premises clients to resolve private Google Cloud DNS records.

```mermaid
flowchart TD
    A["On-Premises Client"]
    A --> B["On-Premises DNS Server"]
    B --> C["Cloud DNS Inbound Forwarding"]
    C --> D["Private DNS Zone"]
    D --> E["Private DNS Response"]
```

Inbound forwarding requires appropriate DNS policy configuration and network connectivity.

# 🗁 Outbound DNS Forwarding

Outbound DNS forwarding allows VPC DNS queries to be forwarded to configured external DNS servers.

Typical use cases include:

* Corporate DNS resolution.
* On-premises DNS integration.
* Custom DNS infrastructure.
* Hybrid application environments.

```mermaid
flowchart TD
    A["Google Cloud VM"]
    A --> B["Cloud DNS"]
    B --> C["Outbound DNS Policy"]
    C --> D["External DNS Server"]
    D --> E["DNS Response"]
```

# 🗁 DNSSEC

DNSSEC stands for Domain Name System Security Extensions.

It adds cryptographic authentication to DNS data, helping resolvers verify that DNS responses are authentic and have not been modified.

DNSSEC uses digital signatures and a chain of trust.

Important DNSSEC concepts include:

* DNSKEY records.
* RRSIG records.
* DS records.
* Trust anchors.
* Key signing and zone signing.

Google Cloud DNS supports DNSSEC for public managed zones.

DNSSEC does not encrypt DNS queries or hide DNS records. It provides data authenticity and integrity verification.

# 🗁 Enabling DNSSEC

Enable DNSSEC on a supported public managed zone:

```bash
gcloud dns managed-zones update production-zone \
  --dnssec-state=on
```

Inspect DNSSEC configuration:

```bash
gcloud dns managed-zones describe production-zone
```

When enabling DNSSEC for a domain, follow the required registrar or parent-zone DS-record delegation procedure.

Incorrect DS-record configuration can make a domain fail DNS validation.

# 🗁 DNS Caching

DNS resolvers cache DNS responses to reduce repeated queries.

Caching behavior is influenced by TTL values and resolver policies.

Example:

```text
DNS Record:
    www.example.com → 203.0.113.10

TTL:
    300 seconds
```

A resolver may reuse the cached response during the TTL period.

DNS caching helps:

* Reduce DNS query volume.
* Improve lookup performance.
* Reduce authoritative DNS server load.
* Improve application responsiveness.

However, cached responses can delay the visibility of DNS changes.

# 🗁 Split-Horizon DNS

Split-horizon DNS provides different DNS answers depending on the client's network or DNS resolution path.

For example:

```text
Public DNS:
    app.example.com → 203.0.113.10

Private DNS:
    app.example.com → 10.10.1.10
```

Public clients resolve the public endpoint, while authorized VPC clients resolve the private endpoint.

This architecture is useful for applications that support both public and private access.

# 🗁 Cloud DNS and Cloud Load Balancing

Cloud DNS can map domain names to load-balancer frontend IP addresses.

Example:

```text
www.example.com → Global Load Balancer IP
api.example.com → API Load Balancer IP
```

A typical architecture:

```mermaid
flowchart TD
    A["Client"]
    A --> B["DNS Resolver"]
    B --> C["Cloud DNS"]
    C --> D["Load Balancer IP"]
    D --> E["Google Cloud Load Balancer"]
    E --> F["Backend Services"]
```

When a load balancer's frontend IP changes, its DNS records may need updating unless the application uses a stable reserved address.

# 🗁 Cloud DNS and VPC Networks

Cloud DNS integrates with VPC networks.

Important considerations include:

* Private zones must be authorized for the relevant VPC networks.
* DNS peering and forwarding have different purposes.
* VPC network connectivity is separate from DNS resolution.
* DNS policies can change resolver behavior.
* Firewall rules must permit required application traffic after resolution.
* DNS resolution does not guarantee that the destination service is reachable.

# 🗁 Inspecting Cloud DNS Resources

List managed zones:

```bash
gcloud dns managed-zones list
```

Inspect a zone:

```bash
gcloud dns managed-zones describe production-zone
```

List DNS records:

```bash
gcloud dns record-sets list \
  --zone=production-zone
```

Inspect DNS changes:

```bash
gcloud dns record-sets changes list \
  --zone=production-zone
```

Inspect a specific change:

```bash
gcloud dns record-sets changes describe CHANGE_ID \
  --zone=production-zone
```

These commands help administrators review zone configuration and record-set changes.

# 🗁 DNS Troubleshooting Tools

Several command-line tools help diagnose DNS problems.

**dig**

```bash
dig example.com
```

Query a specific record type:

```bash
dig example.com A
```

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

Inspect authoritative nameservers:

```bash
dig example.com NS
```

Inspect mail records:

```bash
dig example.com MX
```

**nslookup**

```bash
nslookup example.com
```

Query a specific DNS server:

```bash
nslookup example.com 8.8.8.8
```

**host**

```bash
host example.com
```

These tools help distinguish DNS resolution problems from application connectivity problems.

# 🗁 Common DNS Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Domain does not resolve | Missing DNS record | Create the required record |
| Public domain returns incorrect IP | Incorrect record or stale cache | Inspect records and TTL |
| Public zone is not reachable | Missing domain delegation | Update registrar nameservers |
| Private name does not resolve | VPC not authorized for private zone | Configure zone visibility |
| Forwarding query fails | Target DNS server unreachable | Check routing and firewall |
| DNS peering fails | Incorrect target network or permissions | Verify peering configuration |
| HTTPS domain validation fails | Incorrect DNS or certificate configuration | Inspect certificate and DNS records |
| DNSSEC validation fails | Incorrect DS or DNSKEY configuration | Verify the chain of trust |
| Internal service resolves but cannot connect | Network or application problem | Inspect firewall and backend service |

# 🗁 DNS Security Best Practices

* Use private DNS zones for internal infrastructure.
* Avoid exposing sensitive internal hostnames through public DNS.
* Apply least-privilege IAM permissions to DNS administration.
* Enable DNSSEC for suitable public zones.
* Monitor DNS configuration changes.
* Maintain accurate DNS records.
* Use appropriate TTL values.
* Restrict access to DNS forwarding infrastructure.
* Validate domain ownership before changing delegation.
* Protect registrar accounts with strong authentication.
* Review DNS forwarding targets regularly.
* Avoid unnecessary wildcard records.
* Use separate DNS zones for distinct environments when appropriate.
* Document DNS ownership and operational procedures.
* Test DNS changes before production rollout.

# 🗁 Practical Lab: Configure Public and Private DNS

In this lab, you will create a public DNS zone, add a DNS record, create a private DNS zone, and test private name resolution.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API.
* Cloud DNS API.
* Appropriate IAM permissions.
* An existing VPC network for private DNS testing.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Cloud DNS API**

```bash
gcloud services enable dns.googleapis.com
```

**Step 3: Create a public DNS zone**

Use a domain that you own:

```bash
gcloud dns managed-zones create lab-public-zone \
  --dns-name=YOUR_DOMAIN. \
  --description="Public DNS learning lab" \
  --visibility=public
```

**Step 4: Inspect the zone**

```bash
gcloud dns managed-zones describe lab-public-zone
```

**Step 5: Create a public A record**

Replace the example IP with an actual public application IP:

```bash
gcloud dns record-sets create www.YOUR_DOMAIN. \
  --zone=lab-public-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=YOUR_PUBLIC_IP
```

**Step 6: Verify the record**

```bash
gcloud dns record-sets list \
  --zone=lab-public-zone
```

**Step 7: Create a private DNS zone**

```bash
gcloud dns managed-zones create lab-private-zone \
  --dns-name=lab.internal. \
  --description="Private DNS learning lab" \
  --visibility=private \
  --networks=default
```

**Step 8: Add a private A record**

```bash
gcloud dns record-sets create api.lab.internal. \
  --zone=lab-private-zone \
  --type=A \
  --ttl=300 \
  --rrdatas=10.10.1.10
```

**Step 9: Create a test VM if needed**

```bash
gcloud compute instances create dns-test-vm \
  --zone=asia-south1-a \
  --machine-type=e2-micro \
  --network=default \
  --subnet=default \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

**Step 10: Connect to the VM**

```bash
gcloud compute ssh dns-test-vm \
  --zone=asia-south1-a
```

**Step 11: Test private DNS resolution**

Inside the VM:

```bash
dig api.lab.internal
```

Expected DNS answer:

```text
api.lab.internal.    300    IN    A    10.10.1.10
```

The record should resolve through the authorized VPC's DNS resolution path.

**Step 12: Test public DNS resolution**

```bash
dig www.YOUR_DOMAIN
```

This requires correct public DNS delegation and a valid public DNS record.

**Step 13: Clean up the lab**

Delete the private record:

```bash
gcloud dns record-sets delete api.lab.internal. \
  --zone=lab-private-zone \
  --type=A
```

Delete the private zone:

```bash
gcloud dns managed-zones delete lab-private-zone
```

Delete the public record:

```bash
gcloud dns record-sets delete www.YOUR_DOMAIN. \
  --zone=lab-public-zone \
  --type=A
```

Delete the public zone:

```bash
gcloud dns managed-zones delete lab-public-zone
```

Delete the test VM if you created one:

```bash
gcloud compute instances delete dns-test-vm \
  --zone=asia-south1-a
```

**Expected Result**

You should have:

* Created a public managed DNS zone.
* Added a public A record.
* Created a private managed DNS zone.
* Added an internal DNS record.
* Tested DNS resolution from a VPC client.
* Inspected DNS records.
* Cleaned up the lab resources.

# 🗁 Knowledge Check

1. What is DNS?
2. Why do applications use DNS?
3. What is an authoritative DNS server?
4. What is a recursive DNS resolver?
5. Explain the DNS resolution process.
6. What is a DNS zone?
7. What is the difference between public and private DNS zones?
8. What is an A record?
9. What is an AAAA record?
10. What is a CNAME record?
11. What is an MX record?
12. What is a TXT record?
13. What is TTL?
14. What is Google Cloud DNS?
15. What is a managed zone?
16. How do you create a public managed zone?
17. How do you create a private managed zone?
18. What is DNS forwarding?
19. What is DNS peering?
20. What is the difference between DNS forwarding and DNS peering?
21. What is a DNS policy?
22. What is inbound DNS forwarding?
23. What is outbound DNS forwarding?
24. What is DNSSEC?
25. Does DNSSEC encrypt DNS queries?
26. What is split-horizon DNS?
27. How does Cloud DNS integrate with load balancers?
28. How can you troubleshoot DNS resolution problems?
29. Why does a public DNS zone require domain delegation?
30. Why does DNS resolution not guarantee application connectivity?

# 🗁 Official Documentation

* [Google Cloud DNS Documentation](https://cloud.google.com/dns/docs)
* [Cloud DNS Overview](https://cloud.google.com/dns/docs/overview)
* [Public DNS Zones](https://cloud.google.com/dns/docs/zones)
* [Private DNS Zones](https://cloud.google.com/dns/docs/zones/zones-overview)
* [DNS Records](https://cloud.google.com/dns/docs/records)
* [DNS Forwarding](https://cloud.google.com/dns/docs/zones/zones-overview#forwarding_zones)
* [DNS Peering](https://cloud.google.com/dns/docs/zones/zones-overview#peering_zones)
* [DNS Policies](https://cloud.google.com/dns/docs/policies)
* [DNSSEC](https://cloud.google.com/dns/docs/dnssec)
* [Cloud DNS Best Practices](https://cloud.google.com/dns/docs/best-practices)
* [Google Cloud CLI DNS Commands](https://cloud.google.com/sdk/gcloud/reference/dns)

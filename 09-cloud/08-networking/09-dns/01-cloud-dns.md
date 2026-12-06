# Cloud DNS

Domain Name System (DNS) is a fundamental component of cloud networking. It translates human-readable domain names into IP addresses and provides service discovery, traffic distribution, and application connectivity.

For example, users access an application through:

```text
www.example.com
```

DNS resolves the hostname to an IP address that clients can use to establish a network connection.

Cloud DNS services provide managed DNS hosting, automated record management, private DNS resolution, health-aware routing integrations, and connectivity across cloud environments.

Major cloud providers offer managed DNS services:

* AWS Route 53.
* Azure DNS.
* Google Cloud DNS.

# 🗁 What Is DNS?

DNS is a distributed hierarchical naming system used to locate network resources.

Applications typically use DNS before establishing a connection to a service.

Example:

```text
www.example.com → 203.0.113.10
```

The DNS resolver finds the address associated with the requested hostname and returns the result to the client.

```mermaid
flowchart TD
    C[Client] --> R[DNS Resolver]
    R --> H[DNS Hierarchy]
    H --> A[Authoritative DNS Server]
    A --> IP[IP Address Response]
    IP --> C
    C --> S[Application Server]
```

DNS is not limited to IP address resolution. It also supports:

* Mail server discovery.
* Service discovery.
* Domain ownership verification.
* Reverse IP lookups.
* Certificate validation workflows.
* Traffic routing policies.
* Private application name resolution.

# 🗁 DNS Hierarchy

DNS uses a hierarchical namespace.

Its major levels include:

**Root Domain**

The DNS root is represented by a dot (`.`).

Root name servers direct resolvers toward the appropriate top-level domain servers.

**Top-Level Domain (TLD)**

A TLD is the final label of a domain name.

Examples:

* `.com`
* `.org`
* `.net`
* `.edu`
* `.bd`
* `.io`

**Second-Level Domain**

This is the domain registered under a TLD.

Example:

```text
example.com
```

**Subdomain**

A subdomain is created beneath another domain.

Examples:

```text
www.example.com
api.example.com
mail.example.com
dev.example.com
```

DNS hierarchy:

```mermaid
flowchart TD
    ROOT["Root (.)"] --> COM[".com"]
    ROOT --> ORG[".org"]
    ROOT --> BD[".bd"]

    COM --> EX["example.com"]
    EX --> WWW["www.example.com"]
    EX --> API["api.example.com"]
    EX --> MAIL["mail.example.com"]
```

# 🗁 DNS Resolution Process

DNS resolution converts a hostname into the information required to locate a network service.

Consider a client requesting:

```text
api.example.com
```

A typical recursive resolution process works as follows:

1. The client checks its local DNS cache and configured resolver.
2. The recursive resolver checks its own cache.
3. If no valid cached answer exists, it queries a root server.
4. The root server directs it toward the appropriate TLD servers.
5. The resolver queries the TLD server.
6. The TLD server identifies the domain's authoritative name servers.
7. The resolver queries an authoritative name server.
8. The authoritative server returns the requested DNS record.
9. The resolver caches the answer according to its TTL.
10. The client receives the result.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive Resolver
    participant Root as Root Server
    participant TLD as TLD Server
    participant A as Authoritative Server

    C->>R: Query api.example.com
    R->>Root: Find .com servers
    Root-->>R: .com name servers
    R->>TLD: Find example.com servers
    TLD-->>R: Authoritative name servers
    R->>A: Query api.example.com
    A-->>R: DNS record
    R-->>C: Resolved answer
```

In practice, cached responses can eliminate some or all external DNS queries.

# 🗁 DNS Record Types

DNS records define how domain names and services are resolved.

**A Record**

Maps a hostname to an IPv4 address.

Example:

```dns
www.example.com. IN A 203.0.113.10
```

**AAAA Record**

Maps a hostname to an IPv6 address.

Example:

```dns
www.example.com. IN AAAA 2001:db8::10
```

**CNAME Record**

Creates an alias from one hostname to another hostname.

Example:

```dns
www.example.com. IN CNAME example.com.
```

A CNAME cannot coexist with other ordinary record types at the same owner name. DNS providers may offer special alias or flattening features that provide similar behavior at a zone apex.

**MX Record**

Specifies mail exchange servers for a domain.

Example:

```dns
example.com. IN MX 10 mail.example.com.
```

Lower numerical preference values indicate higher priority.

**TXT Record**

Stores text information associated with a domain.

Common uses include:

* SPF.
* Domain verification.
* DKIM-related configuration.
* DMARC.
* Service verification.

Example:

```dns
example.com. IN TXT "v=spf1 include:_spf.example.net ~all"
```

**NS Record**

Identifies authoritative name servers for a DNS zone.

Example:

```dns
example.com. IN NS ns1.example.net.
example.com. IN NS ns2.example.net.
```

**PTR Record**

Maps an IP address to a hostname through reverse DNS.

Example:

```dns
10.113.0.203.in-addr.arpa. IN PTR www.example.com.
```

**SRV Record**

Specifies the hostname and port of a service.

Example:

```dns
_service._tcp.example.com. IN SRV 10 5 5060 sip.example.com.
```

**CAA Record**

Specifies which certificate authorities are authorized to issue certificates for a domain.

Example:

```dns
example.com. IN CAA 0 issue "letsencrypt.org"
```

# 🗁 DNS Zones and Zone Files

A DNS zone is an administrative portion of the DNS namespace managed by an authoritative DNS service.

A zone contains records describing domain names and services.

Example zone:

```dns
$ORIGIN example.com.
$TTL 3600

@ IN SOA ns1.example.net. admin.example.com. (
    2026120101
    3600
    900
    1209600
    300
)

@       IN NS     ns1.example.net.
@       IN NS     ns2.example.net.

@       IN A      203.0.113.10
www     IN CNAME  example.com.
api     IN A      203.0.113.20
mail    IN A      203.0.113.30
@       IN MX     10 mail.example.com.
```

Important SOA fields include:

* Primary authoritative server.
* Responsible party's mailbox representation.
* Serial number.
* Refresh interval.
* Retry interval.
* Expire interval.
* Negative caching TTL.

The SOA serial number helps secondary DNS servers determine whether the zone has changed.

# 🗁 Public DNS Zones

A public DNS zone contains records intended to be resolvable through the public DNS hierarchy.

Example:

```text
example.com
├── www.example.com
├── api.example.com
├── mail.example.com
└── shop.example.com
```

Public DNS is commonly used for:

* Public websites.
* Internet-facing APIs.
* Email infrastructure.
* Public application endpoints.
* Domain verification.
* Public service discovery.

To make a hosted public zone authoritative, the domain's parent DNS delegation must direct resolvers to the zone's authoritative name servers.

Creating a hosted zone alone does not automatically update the domain registrar's delegation.

# 🗁 Private DNS Zones

Private DNS zones resolve names within authorized private networks.

They are commonly used for internal applications and cloud infrastructure.

Example:

```text
internal.example.com
├── api.internal.example.com
├── database.internal.example.com
├── redis.internal.example.com
└── monitoring.internal.example.com
```

Private DNS provides several advantages:

* Internal hostname resolution.
* Reduced dependence on public DNS.
* Private service discovery.
* Environment-specific naming.
* Internal application connectivity.
* Simplified infrastructure management.

```mermaid
flowchart TD
    VPC1[Production VPC] --> DNS[Private DNS Zone]
    VPC2[Development VPC] --> DNS
    DNS --> API[api.internal.example.com]
    DNS --> DB[database.internal.example.com]
```

Private DNS visibility and network association must be configured explicitly.

A private DNS record does not create network connectivity. Routes, firewall rules, security policies, and service availability must also permit communication.

# 🗁 DNS Caching and TTL

DNS caching stores previously resolved records to reduce lookup latency and authoritative DNS query volume.

Time To Live (TTL) defines how long a DNS response can be cached.

Example:

```dns
api.example.com. 300 IN A 203.0.113.20
```

The TTL is 300 seconds.

After receiving this response, a compliant resolver can cache the record for up to five minutes.

**High TTL**

Advantages:

* Reduced DNS query volume.
* Better cache reuse.
* Reduced dependency on authoritative DNS availability.

Disadvantages:

* DNS changes may take longer to appear.
* Endpoint changes can take longer to propagate through caches.

**Low TTL**

Advantages:

* Faster adaptation to DNS changes.
* More frequent refresh of cached records.

Disadvantages:

* Increased DNS query volume.
* Greater dependence on DNS infrastructure.

TTL should be selected according to the application's availability and change-management requirements.

Reducing TTL shortly before a planned migration can help, but previously cached records may retain their original TTL until expiration.

# 🗁 Recursive and Authoritative DNS

These are two different DNS server roles.

**Recursive Resolver**

A recursive resolver performs DNS lookups on behalf of clients.

Its responsibilities include:

* Accepting client queries.
* Checking cached responses.
* Querying other DNS servers.
* Returning the final result.
* Caching eligible responses.

Examples include:

* Cloudflare DNS.
* Google Public DNS.
* ISP-provided resolvers.
* Enterprise DNS resolvers.

**Authoritative DNS Server**

An authoritative DNS server provides DNS records for zones it manages.

Its responsibilities include:

* Hosting DNS zones.
* Publishing resource records.
* Answering authoritative queries.
* Supporting zone updates.
* Providing delegation information.

Managed cloud DNS services generally provide authoritative DNS hosting. They should not automatically be treated as general-purpose recursive resolvers.

# 🗁 DNS over UDP and TCP

DNS commonly uses port 53.

**UDP Port 53**

Traditional DNS queries commonly use UDP because it has relatively low overhead.

**TCP Port 53**

DNS also uses TCP.

TCP is important for:

* Zone transfers.
* Responses that require TCP fallback.
* Larger DNS messages.
* DNSSEC-related responses that exceed transport limits.
* Other DNS operations requiring reliable stream transport.

Firewalls should not assume that DNS uses UDP exclusively.

Other encrypted DNS protocols include:

* DNS over TLS (DoT).
* DNS over HTTPS (DoH).
* DNS over QUIC (DoQ).

These protocols protect DNS transport between supported clients and resolvers. They do not replace authoritative DNS hosting or automatically encrypt all DNS traffic in an organization.

# 🗁 DNSSEC

DNS Security Extensions (DNSSEC) add cryptographic authentication to DNS data.

DNSSEC helps resolvers validate that DNS responses originate from the expected DNS zone and have not been modified.

Important DNSSEC record types include:

* DNSKEY.
* RRSIG.
* DS.
* NSEC.
* NSEC3.

Simplified DNSSEC validation:

```mermaid
flowchart TD
    R[Recursive Resolver] --> Q[DNS Query]
    Q --> A[Authoritative DNS]
    A --> D[DNS Records and Signatures]
    D --> V[Cryptographic Validation]
    V -->|Valid| OK[Return Validated Answer]
    V -->|Invalid| FAIL[Reject or Mark as Bogus]
```

DNSSEC provides data-origin authentication and integrity protection.

It does not encrypt DNS queries or hide the requested domain names.

DNSSEC deployment requires correct signing and parent-zone delegation through DS records.

# 🗁 DNS in AWS Route 53

Amazon Route 53 is AWS's managed DNS service.

It provides:

* Public hosted zones.
* Private hosted zones.
* DNS record management.
* Health checks.
* Routing policies.
* Domain registration.
* DNSSEC signing for supported configurations.

<text>Official documentation: <Link url="https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html" title="Amazon Route 53 Developer Guide"/></text>

**Hosted Zone Types**

Public hosted zone:

* Resolves records through public DNS.
* Requires appropriate domain delegation.
* Supports public application endpoints.

Private hosted zone:

* Resolves records within associated VPCs.
* Supports internal application names.
* Can be associated with multiple VPCs, subject to account and Region configuration.

**Create a Public Hosted Zone**

```bash
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference example-zone-001
```

**Create an A Record**

Prepare a record change file:

```json
{
  "Comment": "Create application record",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.10"
          }
        ]
      }
    }
  ]
}
```

Apply the record:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE \
  --change-batch file://record.json
```

**List DNS Records**

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE
```

**Create a Private Hosted Zone**

```bash
aws route53 create-hosted-zone \
  --name internal.example.com \
  --vpc VPCRegion=us-east-1,VPCId=vpc-12345678 \
  --caller-reference internal-zone-001
```

The VPC must satisfy Route 53 private hosted zone association requirements.

# 🗁 DNS in Microsoft Azure

Azure DNS provides managed authoritative DNS hosting.

It supports:

* Public DNS zones.
* Private DNS zones.
* DNS record sets.
* Virtual network integration.
* Alias records for supported Azure resources.
* Private application name resolution.

<text>Official documentation: <Link url="https://learn.microsoft.com/en-us/azure/dns/dns-overview" title="Azure DNS overview"/></text>

**Create a Public DNS Zone**

```bash
az network dns zone create \
  --resource-group myResourceGroup \
  --name example.com
```

**Create an A Record**

```bash
az network dns record-set a create \
  --resource-group myResourceGroup \
  --zone-name example.com \
  --name www

az network dns record-set a add-record \
  --resource-group myResourceGroup \
  --zone-name example.com \
  --record-set-name www \
  --ipv4-address 203.0.113.10
```

**Create a Private DNS Zone**

```bash
az network private-dns zone create \
  --resource-group myResourceGroup \
  --name internal.example.com
```

**Link a Private DNS Zone to a Virtual Network**

```bash
az network private-dns link vnet create \
  --resource-group myResourceGroup \
  --zone-name internal.example.com \
  --name production-vnet-link \
  --virtual-network myVNet \
  --registration-enabled false
```

Automatic registration can be enabled when appropriate for the workload and supported configuration.

Private DNS zone linking establishes name-resolution visibility. It does not establish network peering or routing.

# 🗁 DNS in Google Cloud

Cloud DNS is Google Cloud's managed DNS service.

It provides authoritative DNS hosting for public and private zones.

Major capabilities include:

* Public DNS zones.
* Private DNS zones.
* DNS forwarding.
* DNS peering.
* Managed DNSSEC.
* Record management.
* Integration with Google Cloud networking.

<text>Official documentation: <Link url="https://cloud.google.com/dns/docs/overview" title="Cloud DNS overview"/></text>

**Create a Public DNS Zone**

```bash
gcloud dns managed-zones create example-zone \
  --dns-name="example.com." \
  --description="Public DNS zone"
```

**Create an A Record**

```bash
gcloud dns record-sets transaction start \
  --zone=example-zone
```

```bash
gcloud dns record-sets transaction add 203.0.113.10 \
  --name="www.example.com." \
  --ttl=300 \
  --type=A \
  --zone=example-zone
```

Execute the transaction:

```bash
gcloud dns record-sets transaction execute \
  --zone=example-zone
```

**Create a Private DNS Zone**

```bash
gcloud dns managed-zones create internal-zone \
  --dns-name="internal.example.com." \
  --description="Private internal DNS zone" \
  --visibility=private \
  --networks=production-vpc
```

The VPC network must exist and be accessible to the account performing the operation.

# 🗁 Cloud DNS Comparison

| Capability | AWS Route 53 | Azure DNS | Google Cloud DNS |
|---|---|---|---|
| Public DNS hosting | Yes | Yes | Yes |
| Private DNS hosting | Yes | Yes | Yes |
| DNS record management | Yes | Yes | Yes |
| Health-aware routing integration | Yes | Product-dependent integrations | Product-dependent integrations |
| DNS routing policies | Yes | Different service-specific capabilities | Different service-specific capabilities |
| DNSSEC | Supported configurations | Supported configurations | Supported configurations |
| CLI management | AWS CLI | Azure CLI | gcloud CLI |

The providers implement different DNS architectures and feature sets. A similarly named capability does not necessarily behave identically across providers.

# 🗁 DNS Troubleshooting Tools

DNS troubleshooting requires checking both DNS configuration and network connectivity.

**nslookup**

Performs DNS queries.

```bash
nslookup example.com
```

Query a specific resolver:

```bash
nslookup example.com 8.8.8.8
```

**dig**

Provides detailed DNS query information.

```bash
dig example.com
```

Query an A record:

```bash
dig example.com A
```

Query an MX record:

```bash
dig example.com MX
```

Query authoritative name servers:

```bash
dig example.com NS
```

Trace DNS resolution:

```bash
dig +trace example.com
```

**host**

Performs simple DNS lookups.

```bash
host example.com
```

**Check Reverse DNS**

```bash
dig -x 203.0.113.10
```

**Check DNS over TCP**

```bash
dig +tcp example.com
```

**Check DNSSEC Validation**

```bash
dig example.com +dnssec
```

The presence of DNSSEC-related records does not by itself prove that the complete validation chain is valid. Use a validating resolver and inspect the validation result.

# 🗁 Common DNS Problems

**DNS Name Does Not Resolve**

Possible causes:

* Missing DNS record.
* Incorrect hostname.
* Incorrect authoritative name server.
* Expired domain registration.
* Broken delegation.
* Resolver connectivity failure.

Useful commands:

```bash
dig example.com
dig example.com NS
dig +trace example.com
```

**DNS Returns an Incorrect IP Address**

Possible causes:

* Incorrect A or AAAA record.
* Stale resolver cache.
* Incorrect split-horizon DNS configuration.
* Incorrect private zone association.
* DNS record change not fully propagated through caches.

Check authoritative and recursive responses separately.

**Private DNS Does Not Resolve**

Possible causes:

* Private zone not associated with the network.
* Incorrect VPC or VNet configuration.
* Resolver forwarding configuration is missing.
* Conditional forwarding rules are incorrect.
* DNS server is unreachable.

Remember that private DNS visibility does not imply network connectivity to the destination.

**DNS Changes Are Not Visible**

Possible causes:

* Cached records.
* High TTL.
* Incorrect authoritative server.
* Incorrect registrar delegation.
* Secondary DNS zone not updated.

Check the TTL and authoritative record values.

**MX Records Are Not Working**

Possible causes:

* Incorrect MX hostname.
* Missing A or AAAA records for the mail host.
* Incorrect MX priority.
* Mail server firewall restrictions.
* Missing reverse DNS configuration.

**DNSSEC Validation Failure**

Possible causes:

* Incorrect DS record at the parent zone.
* Expired or invalid signatures.
* DNSKEY mismatch.
* Incorrect signing configuration.
* Inconsistent DNSSEC chain.

Inspect the DNSSEC chain and signing configuration.

# 🗁 DNS Security Best Practices

* Use least-privilege permissions for DNS administration.
* Protect DNS management accounts with strong authentication.
* Use DNSSEC for appropriate public DNS zones.
* Restrict private DNS visibility to required networks.
* Avoid exposing internal hostnames through public zones unnecessarily.
* Monitor DNS record changes.
* Audit DNS administration activity.
* Use appropriate TTL values.
* Keep authoritative DNS configurations backed up.
* Use redundant authoritative name servers.
* Protect recursive resolvers against abuse.
* Apply appropriate response-rate limiting where supported.
* Validate DNS forwarding and peering configurations.
* Monitor unexpected query patterns.
* Use encrypted DNS transport where organizational requirements justify it.

# 🗁 Practical Lab: Configure a Cloud DNS Zone

**Objective**

Create a public DNS zone and an internal private DNS zone.

**Step 1: Choose a Domain**

Use a domain you control for public DNS testing.

Example:

```text
example.com
```

For a private lab, use a reserved internal namespace such as:

```text
internal.example.com
```

**Step 2: Create a Public DNS Zone**

Choose one cloud provider.

AWS:

```bash
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference lab-public-001
```

Azure:

```bash
az network dns zone create \
  --resource-group myResourceGroup \
  --name example.com
```

Google Cloud:

```bash
gcloud dns managed-zones create lab-public-zone \
  --dns-name="example.com." \
  --description="DNS practical lab"
```

**Step 3: Add an Application Record**

Create:

```text
www.example.com → 203.0.113.10
```

Use the DNS record management commands for your selected provider.

The documentation IP address above is reserved for examples and should be replaced with a real reachable endpoint for an operational deployment.

**Step 4: Configure Domain Delegation**

If using a real public domain, configure its registrar to delegate the domain to the authoritative name servers assigned to the hosted zone.

Without correct delegation, public resolvers may continue using the previous authoritative servers.

**Step 5: Verify the Record**

```bash
dig www.example.com A

nslookup www.example.com
```

Compare the answer with the configured authoritative record.

**Step 6: Create a Private DNS Zone**

Create:

```text
internal.example.com
```

Associate it with the required private network.

**Step 7: Add an Internal Record**

Example:

```text
api.internal.example.com → 10.0.1.10
```

**Step 8: Verify Private Resolution**

From a machine inside the authorized network:

```bash
dig api.internal.example.com
```

The query should resolve to the configured private address.

**Step 9: Test Connectivity Separately**

```bash
nc -vz 10.0.1.10 8080
```

DNS resolution and network connectivity are separate checks. A successful DNS lookup does not prove that the destination service is reachable.

**Step 10: Document the Configuration**

Record:

* Hosted zone name.
* Zone type.
* Authoritative name servers.
* DNS records.
* TTL values.
* Network associations.
* Domain delegation.
* Access permissions.
* Monitoring configuration.

# 🗁 Best Practices

* Maintain a consistent domain naming strategy.
* Separate public and private DNS namespaces where appropriate.
* Use private DNS for internal service discovery.
* Configure authoritative delegation correctly.
* Select TTL values according to application requirements.
* Automate DNS management using infrastructure as code.
* Use DNSSEC for suitable public zones.
* Monitor record changes and query behavior.
* Configure appropriate health-aware routing when required.
* Test DNS resolution from every relevant network.
* Keep DNS records synchronized with infrastructure lifecycle changes.
* Avoid treating DNS resolution as proof of service connectivity.
* Document forwarding, peering, and resolver dependencies.

# 🗁 Knowledge Check

1. What is DNS?
2. What is the difference between a recursive resolver and an authoritative DNS server?
3. Explain the DNS hierarchy.
4. What is the purpose of an A record?
5. What is the difference between A and AAAA records?
6. What is the purpose of an MX record?
7. What is a CNAME record?
8. What is a DNS zone?
9. What is the difference between public and private DNS zones?
10. What is TTL?
11. Why does DNS use both UDP and TCP?
12. What is DNSSEC?
13. Does DNSSEC encrypt DNS queries?
14. Why must a public hosted zone be correctly delegated?
15. What is the difference between DNS resolution and network connectivity?
16. Which AWS service provides managed authoritative DNS?
17. Which Azure service provides public and private DNS zones?
18. What is Google Cloud DNS?
19. Which command can trace DNS resolution from the root servers?
20. How would you troubleshoot an internal hostname that does not resolve?

# 🗁 Summary

Cloud DNS provides managed authoritative DNS hosting and supports public and private name resolution.

Core DNS concepts include:

* DNS hierarchy.
* Recursive and authoritative resolution.
* Resource records.
* Public and private zones.
* DNS caching and TTL.
* DNSSEC.
* Domain delegation.
* Private network name resolution.

AWS Route 53, Azure DNS, and Google Cloud DNS provide managed DNS capabilities for cloud environments.

A reliable cloud DNS architecture requires correct zone delegation, appropriate record configuration, secure administration, controlled private visibility, and continuous monitoring.

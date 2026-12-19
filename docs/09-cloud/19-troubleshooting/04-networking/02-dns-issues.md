# Cloud DNS Troubleshooting

DNS (Domain Name System) troubleshooting is the process of identifying and resolving problems that prevent domain names and service hostnames from resolving to the correct IP addresses.

Cloud applications depend on DNS for communication between virtual machines, containers, databases, load balancers, APIs, private endpoints, and external services.

A DNS failure can make a healthy application appear unavailable even when its servers and network infrastructure are operating correctly.

This document covers DNS resolution, cloud DNS services, private DNS, DNS forwarding, record management, troubleshooting commands, and provider-specific diagnostics.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand DNS resolution and its components.
* Diagnose DNS resolution failures.
* Troubleshoot A, AAAA, CNAME, MX, TXT, and PTR records.
* Investigate DNS caching and TTL problems.
* Troubleshoot private DNS zones.
* Diagnose DNS forwarding and resolver problems.
* Investigate DNS issues in hybrid cloud environments.
* Use Linux and Windows DNS diagnostic commands.
* Troubleshoot AWS Route 53, Azure DNS, and Google Cloud DNS.
* Design a systematic DNS troubleshooting workflow.

# 🗁 DNS Fundamentals

### 🖆 What Is DNS?

DNS translates human-readable domain names into IP addresses.

For example:

```text
Application:
https://api.example.com

DNS Resolution:
api.example.com → 203.0.113.20

Connection:
Client → 203.0.113.20:443
```

Without DNS, users and applications would need to know the IP address of every service they access.

### 🖆 DNS Resolution Process

A typical DNS resolution process involves:

1. Application requests a hostname.
2. Operating system checks its local DNS cache.
3. DNS resolver receives the query.
4. Resolver checks its cache.
5. If necessary, resolver queries DNS hierarchy.
6. Authoritative DNS server returns the requested record.
7. Resolver returns the answer to the client.
8. Client connects to the resolved IP address.

```mermaid
sequenceDiagram
    participant C as Client
    participant OS as Operating System
    participant R as Recursive Resolver
    participant ROOT as Root DNS
    participant TLD as TLD DNS
    participant AUTH as Authoritative DNS

    C->>OS: Resolve api.example.com
    OS->>OS: Check local cache
    OS->>R: DNS query
    R->>R: Check resolver cache
    R->>ROOT: Query root
    ROOT-->>R: .com name servers
    R->>TLD: Query .com
    TLD-->>R: example.com name servers
    R->>AUTH: Query api.example.com
    AUTH-->>R: A record
    R-->>OS: IP address
    OS-->>C: Resolution result
```

### 🖆 DNS Components

| Component | Description |
|---|---|
| DNS client | Application or operating system requesting resolution |
| Stub resolver | Client-side DNS component |
| Recursive resolver | Performs resolution on behalf of clients |
| Root DNS server | Provides delegation to top-level domains |
| TLD DNS server | Provides delegation to domain authoritative servers |
| Authoritative DNS server | Stores and serves DNS records |
| DNS zone | Administrative portion of the DNS namespace |
| DNS cache | Stores previously resolved records |
| DNS forwarder | Sends queries to another DNS resolver |

### 🖆 DNS Ports and Protocols

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Common DNS queries |
| TCP | 53 | Large responses and zone transfers |
| DoT | 853 | DNS over TLS |
| DoH | 443 | DNS over HTTPS |

DNS commonly uses UDP port 53, but TCP port 53 is also essential for certain DNS operations.

Blocking TCP port 53 can cause failures even when ordinary DNS queries appear to work.

# 🗁 DNS Record Types

### 🖆 Common DNS Records

| Record | Purpose | Example |
|---|---|---|
| A | Maps hostname to IPv4 | `api.example.com → 203.0.113.20` |
| AAAA | Maps hostname to IPv6 | `api.example.com → 2001:db8::20` |
| CNAME | Maps one hostname to another | `www.example.com → example.com` |
| MX | Defines mail servers | `example.com → mail.example.com` |
| TXT | Stores text information | SPF and verification records |
| NS | Identifies authoritative name servers | `example.com → ns1.example.net` |
| PTR | Reverse IP-to-name lookup | `203.0.113.20 → api.example.com` |
| SRV | Defines service location | Service host and port |
| SOA | Contains zone authority information | Primary server and serial number |
| CAA | Specifies permitted certificate authorities | `example.com → letsencrypt.org` |

### 🖆 A Record Problems

An incorrect A record can direct clients to:

* An old server.
* An incorrect load balancer.
* An unavailable public IP.
* An unintended environment.
* A private IP that is unreachable from external clients.

Check the record:

```bash
dig A api.example.com
```

### 🖆 AAAA Record Problems

An incorrect IPv6 record can cause clients to prefer an unreachable IPv6 destination.

Investigate:

```bash
dig AAAA api.example.com
```

Compare IPv4 and IPv6 connectivity:

```bash
curl -4 -I https://api.example.com
```

```bash
curl -6 -I https://api.example.com
```

If IPv4 works but IPv6 fails, inspect the IPv6 record, routing, firewall rules, and service listener.

### 🖆 CNAME Problems

CNAME records create aliases between hostnames.

Example:

```text
www.example.com CNAME example.com
```

Common issues:

* CNAME points to an outdated hostname.
* Target hostname does not resolve.
* CNAME conflicts with another record at the same name.
* Alias target is misconfigured.
* DNS provider-specific alias behavior is misunderstood.

### 🖆 MX and TXT Record Problems

Email delivery and domain verification depend on correct MX and TXT records.

Inspect them:

```bash
dig MX example.com
```

```bash
dig TXT example.com
```

Check for:

* Incorrect mail server hostname.
* Missing MX records.
* Incorrect SPF policy.
* Missing DKIM records.
* Incorrect DMARC record.
* Domain verification records that have not propagated.

# 🗁 DNS Troubleshooting Symptoms

### 🖆 Common DNS Errors

| Error | Possible Cause |
|---|---|
| NXDOMAIN | Domain name does not exist |
| SERVFAIL | Resolver or authoritative DNS failure |
| REFUSED | DNS server refuses the query |
| NOERROR with no answer | Record does not exist at the queried name or type |
| DNS timeout | Resolver unavailable or traffic blocked |
| Temporary failure in name resolution | Local resolver or network issue |
| Too many redirects | Application or reverse proxy behavior, not necessarily DNS |
| Stale IP address | DNS cache or record update issue |

### 🖆 NXDOMAIN

NXDOMAIN indicates that the queried name does not exist according to the responding DNS server.

Investigate:

* Typographical errors.
* Missing DNS records.
* Incorrect hosted zone.
* Incorrect DNS delegation.
* Wrong private DNS zone.
* Missing record in the authoritative zone.

### 🖆 SERVFAIL

SERVFAIL indicates that the DNS server could not successfully complete the query.

Possible causes:

* DNSSEC validation failure.
* Unavailable authoritative servers.
* Broken delegation.
* Resolver forwarding failure.
* DNS server misconfiguration.
* Temporary infrastructure problems.

### 🖆 DNS Timeout

A timeout occurs when the client does not receive a response within the expected period.

Investigate:

* Resolver availability.
* UDP and TCP port 53 access.
* Firewall restrictions.
* Network routing.
* Resolver capacity.
* DNS forwarding configuration.
* Network packet loss.

# 🗁 DNS Diagnostic Commands

### 🖆 nslookup

`nslookup` queries DNS servers and displays resolution information.

Basic lookup:

```bash
nslookup example.com
```

Query a specific DNS server:

```bash
nslookup example.com 8.8.8.8
```

Query a specific record type:

```bash
nslookup -type=MX example.com
```

Query an AAAA record:

```bash
nslookup -type=AAAA example.com
```

### 🖆 dig

`dig` provides detailed DNS query information.

Basic lookup:

```bash
dig example.com
```

Query an A record:

```bash
dig A example.com
```

Query an AAAA record:

```bash
dig AAAA example.com
```

Query a specific resolver:

```bash
dig @8.8.8.8 example.com
```

Query MX records:

```bash
dig MX example.com
```

Query TXT records:

```bash
dig TXT example.com
```

Query authoritative name servers:

```bash
dig NS example.com
```

Trace the DNS resolution hierarchy:

```bash
dig +trace example.com
```

Display only the answer:

```bash
dig +short example.com
```

Query using TCP:

```bash
dig +tcp example.com
```

### 🖆 host

The `host` command provides a simple DNS lookup.

```bash
host example.com
```

Query a specific record:

```bash
host -t MX example.com
```

Reverse DNS lookup:

```bash
host 203.0.113.20
```

### 🖆 Linux Resolver Configuration

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Inspect systemd-resolved status:

```bash
resolvectl status
```

Query through systemd-resolved:

```bash
resolvectl query example.com
```

Inspect DNS-related service status:

```bash
systemctl status systemd-resolved
```

### 🖆 Windows DNS Diagnostics

Display configured DNS servers:

```powershell
ipconfig /all
```

Query a hostname:

```powershell
nslookup example.com
```

Query a specific DNS server:

```powershell
nslookup example.com 8.8.8.8
```

Use PowerShell DNS resolution:

```powershell
Resolve-DnsName example.com
```

Query a specific record:

```powershell
Resolve-DnsName example.com -Type MX
```

Query using a particular DNS server:

```powershell
Resolve-DnsName example.com -Server 8.8.8.8
```

# 🗁 DNS Cache Troubleshooting

### 🖆 DNS Caching

DNS resolvers cache answers to reduce query volume and improve performance.

The TTL (Time to Live) specifies how long a DNS answer can remain cached.

For example:

```text
api.example.com
Type: A
Value: 203.0.113.20
TTL: 300 seconds
```

A resolver can generally reuse the cached answer for up to 300 seconds.

### 🖆 Common Cache Problems

* Clients continue using an old IP address.
* DNS changes appear inconsistent.
* Different resolvers return different answers.
* Application containers retain stale DNS results.
* Operating system cache differs from recursive resolver cache.
* Application runtime maintains its own DNS cache.

### 🖆 Linux DNS Cache Management

For systems using systemd-resolved:

```bash
sudo resolvectl flush-caches
```

Inspect cache statistics:

```bash
resolvectl statistics
```

Not every Linux distribution runs a local DNS caching service. Identify the active resolver before attempting cache operations.

### 🖆 Windows DNS Cache Management

Display the DNS cache:

```powershell
ipconfig /displaydns
```

Flush the cache:

```powershell
ipconfig /flushdns
```

Re-register DNS records where applicable:

```powershell
ipconfig /registerdns
```

### 🖆 Verify DNS Propagation

Query multiple resolvers:

```bash
dig @1.1.1.1 api.example.com
```

```bash
dig @8.8.8.8 api.example.com
```

```bash
dig @9.9.9.9 api.example.com
```

Compare:

* Returned IP addresses.
* TTL values.
* Response codes.
* Authoritative server information.

DNS propagation is not a single global event. Different resolvers may return different cached answers until their respective TTLs expire.

# 🗁 Private DNS Troubleshooting

### 🖆 Private DNS Fundamentals

Private DNS provides hostname resolution inside a private network or a connected set of networks.

Example:

```text
database.internal.example.com
    ↓
10.10.2.15
```

The private hostname should resolve for authorized clients in the associated network environment.

### 🖆 Common Private DNS Problems

* Private DNS zone is not associated with the VPC or VNet.
* Incorrect private DNS record.
* Resolver cannot access the private zone.
* Missing DNS forwarding rule.
* Incorrect conditional forwarding.
* Overlapping private DNS namespaces.
* Private endpoint hostname resolves to a public address.
* Client uses an unexpected resolver.

### 🖆 Private DNS Resolution Flow

```mermaid
flowchart TD
    CLIENT[Cloud Application]
    RESOLVER[Cloud DNS Resolver]
    PRIVATE[Private DNS Zone]
    RECORD[Private DNS Record]
    IP[Private Service IP]

    CLIENT --> RESOLVER
    RESOLVER --> PRIVATE
    PRIVATE --> RECORD
    RECORD --> IP
    IP --> CLIENT
```

### 🖆 AWS Route 53 Private Hosted Zones

List hosted zones:

```bash
aws route53 list-hosted-zones
```

Inspect a hosted zone:

```bash
aws route53 get-hosted-zone \
  --id HOSTED_ZONE_ID
```

List records:

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id HOSTED_ZONE_ID
```

Verify:

* Hosted zone type.
* VPC associations.
* Record values.
* Record names.
* DNS support and hostnames settings.
* Resolver rules.
* Resolver endpoint configuration.

### 🖆 Azure Private DNS Zones

List private DNS zones:

```bash
az network private-dns zone list \
  --resource-group my-resource-group \
  --output table
```

Inspect a private DNS zone:

```bash
az network private-dns zone show \
  --resource-group my-resource-group \
  --name internal.example.com
```

List records:

```bash
az network private-dns record-set list \
  --resource-group my-resource-group \
  --zone-name internal.example.com
```

Inspect virtual network links:

```bash
az network private-dns link vnet list \
  --resource-group my-resource-group \
  --zone-name internal.example.com
```

Verify:

* Virtual network links.
* Auto-registration settings.
* DNS records.
* Private endpoint DNS integration.
* Resolver configuration.

### 🖆 Google Cloud Cloud DNS

List DNS managed zones:

```bash
gcloud dns managed-zones list
```

Inspect a managed zone:

```bash
gcloud dns managed-zones describe ZONE_NAME
```

List records:

```bash
gcloud dns record-sets list \
  --zone=ZONE_NAME
```

Inspect the VPC association and visibility configuration for private zones.

# 🗁 DNS Forwarding and Hybrid DNS

### 🖆 DNS Forwarding

DNS forwarding sends queries from one resolver to another DNS server.

It is commonly used when cloud resources need to resolve on-premises domain names.

Example:

```text
Cloud Application
       |
Cloud DNS Resolver
       |
Conditional Forwarding Rule
       |
VPN or Dedicated Connection
       |
On-Premises DNS Server
```

### 🖆 Conditional Forwarding

A conditional forwarding rule forwards queries for a specific domain to designated DNS servers.

Example:

```text
Domain:
corp.example.local

Forward to:
10.50.0.10
10.50.0.11
```

Common problems:

* Incorrect forwarding target.
* DNS server unreachable.
* Missing VPN route.
* Firewall blocking TCP or UDP port 53.
* Incorrect domain matching.
* Forwarding loops.
* DNS server not authoritative for the requested zone.

### 🖆 Hybrid DNS Architecture

```mermaid
flowchart TD
    CLOUD[Cloud Workload]
    CLOUDDNS[Cloud DNS Resolver]
    FORWARD[Conditional Forwarding]
    VPN[VPN or Dedicated Connection]
    ONPREM[On-Premises DNS]
    ZONE[Corporate DNS Zone]

    CLOUD --> CLOUDDNS
    CLOUDDNS --> FORWARD
    FORWARD --> VPN
    VPN --> ONPREM
    ONPREM --> ZONE
    ZONE --> ONPREM
```

### 🖆 Hybrid DNS Troubleshooting

Test from a cloud VM:

```bash
dig @10.50.0.10 server.corp.example.local
```

Check DNS server reachability:

```bash
nc -vz 10.50.0.10 53
```

For UDP diagnostics, use DNS query tools and packet capture rather than relying only on a TCP connection test.

Inspect packet traffic:

```bash
sudo tcpdump -ni any port 53
```

Verify:

* Cloud resolver rules.
* Forwarding targets.
* VPN or dedicated connection.
* Routes to DNS servers.
* Firewall permissions.
* Authoritative zone configuration.
* Return traffic.

# 🗁 DNS Security and DNSSEC Troubleshooting

### 🖆 DNSSEC Fundamentals

DNSSEC adds cryptographic validation to DNS responses.

It helps clients verify that DNS data has not been modified and that responses originate from the expected DNS hierarchy.

DNSSEC uses records such as:

* DNSKEY.
* DS.
* RRSIG.
* NSEC.
* NSEC3.

### 🖆 DNSSEC Failure Symptoms

A DNSSEC validation failure may produce:

```text
SERVFAIL
```

Investigate:

* Incorrect DS record at the parent zone.
* Expired RRSIG signatures.
* Incorrect DNSKEY records.
* Failed signing process.
* Incorrect DNSSEC delegation.
* Resolver validation problems.

Compare normal resolution with DNSSEC validation disabled for diagnosis only:

```bash
dig example.com
```

```bash
dig +cd example.com
```

The `+cd` option requests checking-disabled behavior from a supporting resolver. It is a diagnostic comparison, not a production fix.

### 🖆 DNS Security Best Practices

* Restrict access to DNS management.
* Use strong authentication.
* Protect DNS API credentials.
* Enable DNSSEC where appropriate.
* Monitor DNS query patterns.
* Audit DNS record changes.
* Use trusted recursive resolvers.
* Prevent unauthorized zone transfers.
* Avoid exposing private DNS records publicly.
* Review DNS forwarding rules regularly.

# 🗁 AWS Route 53 Troubleshooting

### 🖆 Route 53 Components

Amazon Route 53 provides:

* Public hosted zones.
* Private hosted zones.
* DNS record management.
* Health checks.
* Routing policies.
* Resolver endpoints.
* Resolver forwarding rules.
* Domain registration.

### 🖆 Hosted Zone Problems

Investigate:

* Incorrect hosted zone.
* Missing record.
* Incorrect record type.
* Incorrect record value.
* Incorrect name server delegation.
* Conflicting public and private zones.
* Incorrect private hosted zone association.

Inspect hosted zones:

```bash
aws route53 list-hosted-zones
```

Inspect record sets:

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id HOSTED_ZONE_ID
```

### 🖆 Route 53 Health Check Problems

Inspect health checks:

```bash
aws route53 list-health-checks
```

Inspect a health check:

```bash
aws route53 get-health-check \
  --health-check-id HEALTH_CHECK_ID
```

Investigate:

* Endpoint availability.
* Health check protocol.
* Port and path.
* Expected response.
* Firewall access.
* Health check region and configuration.

### 🖆 Route 53 Resolver Problems

Inspect resolver endpoints:

```bash
aws route53resolver list-resolver-endpoints
```

Inspect forwarding rules:

```bash
aws route53resolver list-resolver-rules
```

Inspect rule associations:

```bash
aws route53resolver list-resolver-rule-associations
```

Verify endpoint subnets, security groups, forwarding targets, and VPC associations.

# 🗁 Azure DNS Troubleshooting

### 🖆 Azure DNS Components

Azure provides:

* Public DNS zones.
* Private DNS zones.
* Azure-provided DNS resolution.
* Azure DNS Private Resolver.
* Private endpoint DNS integration.

### 🖆 Public DNS Problems

Investigate:

* Missing records.
* Incorrect record sets.
* Domain delegation.
* Name server configuration.
* TTL and caching.
* DNSSEC configuration where applicable.

List public DNS zones:

```bash
az network dns zone list \
  --resource-group my-resource-group
```

List records:

```bash
az network dns record-set list \
  --resource-group my-resource-group \
  --zone-name example.com
```

### 🖆 Azure Private DNS Resolver Problems

Investigate:

* Inbound endpoint configuration.
* Outbound endpoint configuration.
* DNS forwarding rulesets.
* Virtual network links.
* Conditional forwarding.
* Network security rules.
* DNS server reachability.

A correctly configured private DNS zone may still fail to resolve if the querying virtual network is not linked to it.

# 🗁 Google Cloud DNS Troubleshooting

### 🖆 Cloud DNS Components

Google Cloud DNS provides:

* Public managed zones.
* Private managed zones.
* Forwarding zones.
* Peering zones.
* DNS policies.
* DNS server policies.

### 🖆 Managed Zone Problems

List managed zones:

```bash
gcloud dns managed-zones list
```

Inspect a zone:

```bash
gcloud dns managed-zones describe ZONE_NAME
```

List record sets:

```bash
gcloud dns record-sets list \
  --zone=ZONE_NAME
```

Verify:

* Zone visibility.
* DNS record configuration.
* Network association.
* Delegation.
* Forwarding configuration.
* DNS policy.
* Resolver behavior.

### 🖆 DNS Policy Problems

Investigate:

* Policy association with the correct VPC.
* Inbound forwarding configuration.
* Outbound forwarding targets.
* DNS server policy.
* Firewall access.
* Reachability of forwarding destinations.

# 🗁 DNS Monitoring and Logging

### 🖆 DNS Monitoring Metrics

Monitor:

* Query volume.
* Query latency.
* NXDOMAIN response rate.
* SERVFAIL response rate.
* Timeout frequency.
* Resolver availability.
* Forwarding failures.
* DNS record changes.
* Health check status.

### 🖆 DNS Logging

DNS logs can help identify:

* Client source addresses.
* Queried hostnames.
* Record types.
* Response codes.
* Resolver behavior.
* Unexpected external domains.
* Suspicious query patterns.

Enable query logging where supported and send logs to a centralized logging platform.

### 🖆 DNS Incident Indicators

| Indicator | Possible Problem |
|---|---|
| Sudden NXDOMAIN increase | Missing or incorrect records |
| SERVFAIL increase | Resolver, delegation, or DNSSEC issue |
| High query latency | Resolver overload or network latency |
| High timeout count | Network or resolver availability |
| Unexpected external queries | Application configuration or security issue |
| Frequent record changes | Automation or unauthorized modification |

# 🗁 Systematic DNS Troubleshooting Workflow

### 🖆 End-to-End Investigation

```mermaid
flowchart TD
    START[DNS Resolution Failure]
    HOST[Verify Hostname]
    CLIENT[Inspect Client DNS Configuration]
    LOCAL[Check Local DNS Cache]
    QUERY[Query Configured Resolver]
    PUBLIC[Compare with Authoritative DNS]
    PRIVATE[Inspect Private DNS Zone]
    NETWORK[Check Resolver Network Access]
    FORWARD[Inspect DNS Forwarding]
    RECORD[Validate DNS Records and TTL]
    SECURITY[Check DNSSEC and Security]
    ROOT[Identify Root Cause]
    FIX[Apply Corrective Action]
    VERIFY[Verify Resolution]
    END[Document Findings]

    START --> HOST
    HOST --> CLIENT
    CLIENT --> LOCAL
    LOCAL --> QUERY
    QUERY --> PUBLIC
    PUBLIC --> PRIVATE
    PRIVATE --> NETWORK
    NETWORK --> FORWARD
    FORWARD --> RECORD
    RECORD --> SECURITY
    SECURITY --> ROOT
    ROOT --> FIX
    FIX --> VERIFY
    VERIFY --> END
```

### 🖆 Troubleshooting Decision Table

| Symptom | Investigation |
|---|---|
| Domain returns NXDOMAIN | Verify domain, zone, and record |
| Domain returns SERVFAIL | Inspect authoritative DNS and DNSSEC |
| DNS query times out | Check resolver and port 53 access |
| Public DNS works, private DNS fails | Inspect private zone association |
| Private DNS works in one VPC but not another | Check network links and resolver rules |
| Old IP continues appearing | Inspect TTL and DNS caches |
| IPv4 works but IPv6 fails | Inspect AAAA records and IPv6 connectivity |
| Internal hostname fails across VPN | Inspect conditional forwarding and VPN routing |
| DNS works from VM but not container | Inspect container resolver configuration |
| TCP queries fail but UDP queries work | Inspect TCP port 53 filtering |

# 🗁 Practical Labs

### 🖆 Lab: Diagnose DNS Resolution Failure

Tasks:

* Deploy a Linux VM.
* Configure a DNS hostname.
* Query the hostname with `dig`.
* Remove or modify the DNS record.
* Observe the resolution error.
* Inspect authoritative records.
* Correct the record.
* Verify resolution.

Deliverables:

* DNS query output.
* Record configuration.
* Error symptoms.
* Root cause.
* Corrective action.

### 🖆 Lab: Investigate DNS Caching

Tasks:

* Create a DNS A record.
* Query the record and inspect its TTL.
* Change the record value.
* Query multiple recursive resolvers.
* Inspect cached responses.
* Flush the local DNS cache.
* Compare the results.
* Document how TTL affects visibility.

Deliverables:

* Before-and-after DNS records.
* TTL observations.
* Resolver comparison.
* Cache troubleshooting results.

### 🖆 Lab: Configure Private DNS

Tasks:

* Create a private DNS zone.
* Associate it with a cloud virtual network.
* Create a private A record.
* Deploy a VM in the associated network.
* Test hostname resolution.
* Deploy another VM in an unassociated network.
* Compare the resolution results.
* Correct the association if necessary.

Deliverables:

* Private DNS architecture.
* Zone configuration.
* Network associations.
* DNS query results.

### 🖆 Lab: Troubleshoot Hybrid DNS

Tasks:

* Configure a cloud DNS forwarding environment.
* Create or use an on-premises DNS test zone.
* Configure conditional forwarding.
* Query an internal hostname from a cloud VM.
* Introduce a forwarding or network error.
* Capture DNS traffic.
* Diagnose and correct the problem.
* Verify successful resolution.

Deliverables:

* DNS forwarding architecture.
* Resolver configuration.
* Packet capture.
* Root cause.
* Recovery verification.

### 🖆 Lab: Investigate DNSSEC

Tasks:

* Select a DNSSEC-enabled test domain.
* Query its DNSKEY and DS records.
* Inspect DNSSEC signatures.
* Compare validating and checking-disabled query behavior.
* Document how DNSSEC validation affects resolution.

Deliverables:

* DNS query outputs.
* DNSSEC record analysis.
* Validation findings.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is DNS?
2. What is the difference between a recursive resolver and an authoritative DNS server?
3. What is the purpose of an A record?
4. What is the difference between A and AAAA records?
5. What is a CNAME record?
6. What does an NXDOMAIN response mean?
7. What does SERVFAIL indicate?
8. Why does DNS use both UDP and TCP port 53?
9. What is DNS TTL?
10. Why might different DNS resolvers return different IP addresses?
11. How do you query a specific DNS server using `dig`?
12. How do you inspect MX records?
13. What is a private DNS zone?
14. What is conditional DNS forwarding?
15. How can a VPN problem cause DNS resolution failure?
16. What is DNSSEC?
17. How can an incorrect AAAA record affect application availability?
18. What is the purpose of reverse DNS?
19. How can DNS query logs help with troubleshooting?
20. Why should DNS resolution be tested from the same environment as the affected application?

### 🖆 Practical Assignment

Create a production DNS troubleshooting runbook.

Include:

* DNS architecture.
* Public and private DNS zones.
* DNS record inventory.
* Resolver configuration.
* DNS caching and TTL.
* DNS forwarding.
* Hybrid DNS connectivity.
* DNSSEC validation.
* Private endpoint resolution.
* AWS Route 53 troubleshooting.
* Azure DNS troubleshooting.
* Google Cloud DNS troubleshooting.
* DNS query logging.
* Monitoring and alerting.
* Incident response procedures.

For each scenario, document:

* Affected hostname.
* Record type.
* Expected DNS response.
* Actual DNS response.
* Resolver used.
* Diagnostic commands.
* Root cause.
* Corrective action.
* Verification results.
* Preventive measures.

# 🗁 Summary

DNS is a critical dependency of cloud infrastructure. Incorrect records, resolver failures, stale caches, private zone associations, forwarding errors, and DNSSEC problems can prevent applications from communicating even when the underlying infrastructure is healthy.

A systematic DNS investigation should verify the hostname, client resolver configuration, DNS cache, recursive resolver, authoritative records, private DNS associations, forwarding paths, and network access.

Use `dig`, `nslookup`, `Resolve-DnsName`, cloud DNS management tools, and DNS query logs to identify the failure and verify the correction.

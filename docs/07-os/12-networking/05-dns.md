# DNS

DNS (Domain Name System) is a hierarchical and distributed naming system that translates human-readable domain names into IP addresses.

Computers communicate across IP networks using addresses, but people generally find domain names easier to remember.

For example:

```text
Domain name: example.com
IPv4 address: 93.184.216.34
```

DNS allows users to access network services using domain names instead of memorizing IP addresses.

# 🗁 Why DNS Is Needed

Without DNS, users would need to remember the IP address of every website or network service they want to access.

DNS provides several benefits:

* Converts domain names into IP addresses.
* Supports IPv4 and IPv6 address resolution.
* Allows services to use memorable names.
* Supports email routing.
* Provides service discovery through DNS records.
* Allows infrastructure changes without requiring users to remember new IP addresses.

# 🗁 How DNS Works

When a user enters a domain name into a browser, the operating system and browser attempt to resolve that name into an IP address.

If the answer is not already available in a cache, a DNS query is sent to a configured DNS resolver.

A simplified DNS resolution process:

```mermaid
flowchart TD
    A["User enters example.com"] --> B["Browser and OS check caches"]
    B --> C{"Cached answer available?"}
    C -->|Yes| D["Return cached IP address"]
    C -->|No| E["Query DNS Resolver"]
    E --> F["Resolver contacts Root DNS"]
    F --> G["Root refers to .com TLD DNS"]
    G --> H["TLD refers to Authoritative DNS"]
    H --> I["Authoritative DNS returns IP address"]
    I --> J["Resolver caches and returns answer"]
    J --> K["Browser connects to destination"]
```

The resolver may perform recursive resolution by contacting other DNS servers on behalf of the client.

# 🗁 DNS Hierarchy

DNS uses a hierarchical namespace.

The hierarchy begins at the root and branches into top-level domains, second-level domains, and lower-level names.

```mermaid
flowchart TD
    A["Root Domain (.)"] --> B[".com"]
    A --> C[".org"]
    A --> D[".net"]
    A --> E[".bd"]
    B --> F["example.com"]
    F --> G["www.example.com"]
    F --> H["mail.example.com"]
```

Important DNS hierarchy components:

| Component | Description | Example |
|---|---|---|
| Root domain | Top of the DNS hierarchy | `.` |
| Top-Level Domain | Domain directly below root | `.com`, `.org`, `.bd` |
| Second-Level Domain | Name registered under a TLD | `example.com` |
| Subdomain | Name created under another domain | `www.example.com` |
| Fully Qualified Domain Name | Complete domain name in the DNS hierarchy | `www.example.com.` |

The trailing dot in a fully qualified domain name represents the root of the DNS hierarchy. It is often omitted in everyday usage.

# 🗁 DNS Servers

Different DNS server roles participate in name resolution.

**DNS Resolver**

A DNS resolver receives queries from clients and obtains answers.

It may:

* Return cached records.
* Perform recursive resolution.
* Contact root, TLD, and authoritative servers.
* Return the final answer to the client.

Examples of public DNS resolver services include:

* Google Public DNS
* Cloudflare DNS
* Quad9

**Root DNS Server**

Root DNS servers provide referrals to the appropriate top-level domain servers.

They do not normally provide the final IP address for an ordinary domain lookup.

**TLD DNS Server**

A top-level domain server provides information about authoritative name servers for domains under its TLD.

For example, `.com` TLD servers provide referrals for domains registered under `.com`.

**Authoritative DNS Server**

An authoritative DNS server stores or serves DNS records for a domain.

It provides authoritative answers for the zones it manages.

# 🗁 Recursive and Iterative Queries

DNS supports different query behaviors.

**Recursive Query**

In a recursive query, the client asks a DNS resolver to obtain a complete answer.

The resolver is responsible for finding the answer or returning an error.

Example:

```text
Client → DNS Resolver
```

The client expects the resolver to provide the requested result rather than a referral to another DNS server.

**Iterative Query**

In an iterative query, a DNS server returns the best information it has available.

If it does not know the final answer, it can return a referral to another DNS server.

A resolver can follow these referrals until it reaches an authoritative answer.

Example:

```text
Resolver → Root Server
Resolver ← TLD Referral

Resolver → TLD Server
Resolver ← Authoritative Server Referral

Resolver → Authoritative Server
Resolver ← Final DNS Answer
```

# 🗁 DNS Records

DNS records store information associated with domain names.

Common DNS record types include:

| Record | Purpose | Example |
|---|---|---|
| A | Maps a name to an IPv4 address | `example.com → 93.184.216.34` |
| AAAA | Maps a name to an IPv6 address | `example.com → IPv6 address` |
| CNAME | Creates an alias for another domain name | `www → example.com` |
| MX | Specifies mail servers | `example.com → mail server` |
| NS | Identifies authoritative name servers | `example.com → ns1.example.net` |
| TXT | Stores text information | SPF and domain verification |
| PTR | Maps an IP address to a domain name | Reverse DNS |
| SOA | Stores zone authority information | Primary server and serial number |
| SRV | Identifies services and their connection details | Service host and port |
| CAA | Specifies authorized certificate authorities | Certificate issuance policy |

# 🗁 A Record

An A record maps a domain name to an IPv4 address.

Example:

```text
example.com.    IN    A    93.184.216.34
```

When a client requests the IPv4 address of `example.com`, the DNS resolver can return this record.

# 🗁 AAAA Record

An AAAA record maps a domain name to an IPv6 address.

Example:

```text
example.com.    IN    AAAA    2001:db8::10
```

AAAA records allow applications to discover IPv6 addresses associated with domain names.

# 🗁 CNAME Record

A CNAME record creates an alias pointing to another domain name.

Example:

```text
www.example.com.    IN    CNAME    example.com.
```

When resolving `www.example.com`, the DNS resolver follows the alias to obtain the canonical name's address.

A CNAME record cannot normally coexist with other record types at the same owner name in a standard DNS zone.

# 🗁 MX Record

An MX record specifies which mail servers receive email for a domain.

Example:

```text
example.com.    IN    MX    10 mail.example.com.
```

The preference value determines priority among multiple mail servers. Lower preference values indicate higher priority.

Example with multiple mail servers:

```text
example.com.    IN    MX    10 mail1.example.com.
example.com.    IN    MX    20 mail2.example.com.
```

The server with preference `10` is preferred over the server with preference `20`.

# 🗁 NS Record

An NS record identifies the authoritative name servers for a DNS zone.

Example:

```text
example.com.    IN    NS    ns1.example.net.
example.com.    IN    NS    ns2.example.net.
```

These name servers provide authoritative DNS information for the domain.

# 🗁 TXT Record

A TXT record stores text associated with a domain.

It is commonly used for:

* SPF email authentication policies.
* Domain ownership verification.
* DKIM public key information.
* DMARC policies.
* Service-specific configuration.

Example:

```text
example.com.    IN    TXT    "v=spf1 include:mail.example.net -all"
```

A TXT record can contain different types of information depending on the application using it.

# 🗁 PTR Record

A PTR record supports reverse DNS resolution.

It maps an IP address to a domain name.

For IPv4, reverse DNS uses the special `in-addr.arpa` namespace.

Example:

```text
34.216.184.93.in-addr.arpa.    IN    PTR    example.com.
```

For IPv6, reverse DNS uses the `ip6.arpa` namespace.

Reverse DNS is commonly used in mail-server validation, network diagnostics, and logging.

# 🗁 SOA Record

The Start of Authority record contains administrative information about a DNS zone.

Example:

```text
example.com. IN SOA ns1.example.com. admin.example.com. (
    2026112901
    3600
    1800
    1209600
    300
)
```

Important SOA fields:

| Field | Description |
|---|---|
| Primary name server | Primary authoritative server for the zone |
| Responsible party | Administrative contact represented in DNS format |
| Serial | Zone version identifier |
| Refresh | Interval at which secondary servers check for updates |
| Retry | Retry interval after a failed refresh |
| Expire | Time after which a secondary may stop serving stale zone data |
| Minimum | Historically the minimum TTL; commonly used as the negative-cache TTL |

The SOA serial number should be updated when zone data changes so secondary servers can detect newer versions.

# 🗁 SRV Record

An SRV record identifies a service's target host and port.

Example:

```text
_sip._tcp.example.com. IN SRV 10 60 5060 sipserver.example.com.
```

SRV record fields include:

* Priority
* Weight
* Port
* Target hostname

SRV records are used by applications that support DNS-based service discovery.

# 🗁 DNS Ports and Protocols

DNS primarily uses UDP and TCP on port 53.

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Common DNS queries and responses |
| TCP | 53 | DNS responses requiring TCP and zone transfers |

Traditional DNS commonly uses UDP for queries because it has low overhead.

TCP is used when:

* A DNS response is too large for the available UDP exchange.
* A client retries using TCP after a truncated response.
* DNS zone transfers are performed.
* A DNS implementation or application requires TCP.

DNS over HTTPS (DoH) and DNS over TLS (DoT) provide encrypted DNS transport through different protocols and ports.

# 🗁 DNS Caching and TTL

DNS caching temporarily stores DNS answers to reduce repeated queries.

TTL (Time to Live) specifies how long a DNS record can be cached.

Example:

```text
example.com.    3600    IN    A    93.184.216.34
```

The TTL is `3600` seconds, or one hour.

Caching provides several benefits:

* Reduces DNS query traffic.
* Improves response time.
* Reduces load on authoritative servers.
* Helps resolvers answer repeated queries efficiently.

When a cached record expires, the resolver must obtain a fresh answer.

A DNS record change does not necessarily become visible everywhere immediately because different resolvers may still have cached answers.

# 🗁 DNS Zones

A DNS zone is an administratively managed portion of the DNS namespace.

A zone contains DNS records for the names it manages.

For example, an organization may manage:

```text
example.com
```

Its zone may contain:

```text
example.com
www.example.com
mail.example.com
api.example.com
```

A delegated subdomain can be managed as a separate zone.

For example:

```text
example.com
dev.example.com
```

The `dev.example.com` zone may be administered independently from the parent zone.

# 🗁 Primary and Secondary DNS Servers

DNS zones can be served by primary and secondary authoritative servers.

**Primary DNS Server**

The primary server contains the editable source of zone data.

Administrators normally make zone changes on the primary server.

**Secondary DNS Server**

A secondary server obtains zone data from another authoritative server through DNS zone transfers.

It serves authoritative answers and provides redundancy.

Zone transfers commonly use:

* AXFR for full zone transfers.
* IXFR for incremental zone transfers.

Secondary servers improve availability and distribute DNS query load.

# 🗁 DNS Propagation

DNS propagation commonly refers to the time required for DNS changes to become visible through different resolvers and caches.

For example, an administrator changes an A record:

```text
Old IP: 192.0.2.10
New IP: 192.0.2.20
```

Resolvers that still have the old answer cached may continue returning it until its TTL expires.

Propagation depends on factors such as:

* Previous record TTL.
* Resolver cache behavior.
* Negative caching.
* Authoritative server updates.
* Zone transfer timing.

Changing a record does not force every DNS resolver to discard its existing cache immediately.

# 🗁 Split-Horizon DNS

Split-horizon DNS provides different DNS answers depending on where the query originates or which DNS view receives it.

Example:

```text
Internal DNS:
app.example.com → 192.168.1.50

External DNS:
app.example.com → 203.0.113.50
```

Internal users reach a private address, while external users receive a public address.

Split-horizon DNS is useful for:

* Internal applications.
* Private network services.
* Hybrid infrastructure.
* Reducing unnecessary traffic through public network paths.

# 🗁 Reverse DNS

Reverse DNS resolves an IP address into a domain name using PTR records.

Forward lookup:

```text
example.com → 93.184.216.34
```

Reverse lookup:

```text
93.184.216.34 → example.com
```

Reverse DNS is not guaranteed to return the original hostname. It depends on the PTR records configured by the IP address administrator.

# 🗁 DNS Security

DNS security protects name resolution from manipulation, unauthorized changes, and information exposure.

Common threats include:

**DNS Spoofing**

An attacker provides forged DNS responses to redirect users to an unintended destination.

**DNS Cache Poisoning**

An attacker attempts to insert false DNS information into a resolver's cache.

**DNS Hijacking**

An attacker changes DNS settings or infrastructure so queries are redirected to malicious resolvers or destinations.

**DNS Amplification**

An attacker abuses DNS servers to generate larger responses toward a victim, commonly as part of a distributed denial-of-service attack.

**DNS Tunneling**

An attacker encodes data inside DNS queries and responses to create a covert communication channel.

# 🗁 DNSSEC

DNSSEC (Domain Name System Security Extensions) adds cryptographic authentication to DNS data.

It helps resolvers verify that DNS responses are authentic and have not been modified.

Important DNSSEC record types include:

| Record | Purpose |
|---|---|
| DNSKEY | Publishes a zone's DNSSEC public keys |
| RRSIG | Contains a digital signature for a DNS record set |
| DS | Establishes a chain of trust between parent and child zones |
| NSEC | Provides authenticated proof that a name or record does not exist |
| NSEC3 | Provides hashed authenticated denial-of-existence information |

DNSSEC provides data-origin authentication and integrity protection.

It does not encrypt DNS queries or hide the domain names being requested.

# 🗁 Encrypted DNS

Traditional DNS queries are generally not encrypted at the transport layer.

Encrypted DNS protocols protect DNS communication between a client and resolver.

**DNS over TLS (DoT)**

DoT sends DNS queries through TLS encryption, commonly using TCP port `853`.

**DNS over HTTPS (DoH)**

DoH sends DNS queries through HTTPS, commonly using TCP port `443`.

These protocols help protect DNS traffic from being read or modified by intermediaries between the client and resolver.

# 🗁 DNS in Operating Systems

Operating systems provide DNS configuration and resolution services.

Applications usually rely on system resolver interfaces rather than implementing the complete DNS resolution process themselves.

On Linux, DNS configuration may involve:

* `/etc/resolv.conf`
* `/etc/nsswitch.conf`
* `systemd-resolved`
* NetworkManager
* Local DNS caching services

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Inspect name-service lookup configuration:

```bash
cat /etc/nsswitch.conf
```

Check systemd-resolved status:

```bash
resolvectl status
```

Display DNS information for a specific interface:

```bash
resolvectl dns
```

The exact configuration depends on the Linux distribution and network management system.

# 🗁 DNS Lookup Tools

Several command-line tools help inspect DNS records and troubleshoot resolution.

**nslookup**

Perform a basic DNS lookup:

```bash
nslookup example.com
```

Query a specific DNS resolver:

```bash
nslookup example.com 8.8.8.8
```

Query an MX record:

```bash
nslookup -type=MX example.com
```

**dig**

The `dig` command provides detailed DNS query information.

Query an A record:

```bash
dig example.com A
```

Query an AAAA record:

```bash
dig example.com AAAA
```

Query an MX record:

```bash
dig example.com MX
```

Query an NS record:

```bash
dig example.com NS
```

Query a specific DNS resolver:

```bash
dig @8.8.8.8 example.com
```

Perform a reverse lookup:

```bash
dig -x 8.8.8.8
```

Display a simplified answer:

```bash
dig +short example.com
```

Trace DNS delegation:

```bash
dig +trace example.com
```

**host**

The `host` command provides concise DNS lookup results.

```bash
host example.com
```

Query MX records:

```bash
host -t MX example.com
```

Query NS records:

```bash
host -t NS example.com
```

# 🗁 DNS Troubleshooting

DNS problems can make network services appear unavailable even when the underlying network connection is working.

Common problems include:

| Problem | Possible Cause |
|---|---|
| Domain cannot be resolved | Missing or incorrect DNS record |
| DNS query times out | Resolver unavailable or traffic blocked |
| Old IP address returned | Cached DNS answer |
| Some domains fail | Incorrect resolver configuration |
| Internal name fails externally | Private DNS zone or split-horizon configuration |
| Mail delivery fails | Incorrect MX records |
| Reverse lookup fails | Missing PTR record |
| DNSSEC validation fails | Invalid signatures or broken trust chain |

A systematic troubleshooting process:

1. Verify network connectivity.
2. Inspect DNS resolver configuration.
3. Query the configured resolver.
4. Query an alternative trusted resolver.
5. Inspect the relevant DNS record type.
6. Check authoritative name servers.
7. Inspect TTL and cached answers.
8. Check DNSSEC validation when applicable.
9. Verify firewall rules and DNS transport connectivity.

Useful commands:

```bash
ip route
cat /etc/resolv.conf
resolvectl status
dig example.com
dig @8.8.8.8 example.com
dig +trace example.com
nslookup example.com
```

# 🗁 Practical Exercises

**Exercise: Inspect DNS Records**

Use `dig` to inspect these record types for a domain:

* A
* AAAA
* MX
* NS
* TXT
* SOA

Record the answers and explain what each record provides.

**Exercise: Compare DNS Resolvers**

1. Query a domain using the configured resolver.
2. Query the same domain using another resolver.
3. Compare the returned answers.
4. Compare response times.
5. Investigate differences in cached data.

Example:

```bash
dig example.com
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com
```

**Exercise: Trace DNS Resolution**

Run:

```bash
dig +trace example.com
```

Identify:

* Root DNS servers.
* TLD DNS servers.
* Authoritative DNS servers.
* Final DNS response.

**Exercise: Reverse DNS Lookup**

Run:

```bash
dig -x 8.8.8.8
```

Inspect the PTR response and explain how reverse DNS differs from forward DNS.

**Exercise: Investigate DNS Caching**

1. Query a domain.
2. Record the TTL.
3. Query it again.
4. Observe how the remaining TTL changes.
5. Explain why a resolver may continue returning an older address after a DNS record change.

# 🗁 Key Takeaways

* DNS translates domain names into IP addresses.
* DNS uses a hierarchical and distributed namespace.
* Root, TLD, and authoritative servers participate in DNS resolution.
* Recursive resolvers perform lookups on behalf of clients.
* DNS records provide address, mail, alias, service, and administrative information.
* A and AAAA records map names to IPv4 and IPv6 addresses.
* MX records identify mail servers.
* NS records identify authoritative name servers.
* PTR records support reverse DNS.
* TTL controls how long DNS answers can be cached.
* DNS zones can be served by primary and secondary authoritative servers.
* DNSSEC authenticates DNS data but does not encrypt DNS queries.
* DoT and DoH provide encrypted DNS transport.
* Linux provides tools such as `dig`, `nslookup`, `host`, and `resolvectl` for DNS administration and troubleshooting.

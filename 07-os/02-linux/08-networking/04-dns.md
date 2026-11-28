# DNS Configuration and Management in Linux

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses that computers use to communicate over networks.

For example:

```text
example.com → 93.184.216.34
```

Without DNS, users would need to remember IP addresses instead of domain names.

DNS is an essential part of Internet connectivity and Linux network administration.

Linux systems use DNS for:

* Resolving domain names.
* Connecting to remote servers.
* Discovering mail servers.
* Locating network services.
* Resolving internal hostnames.
* Supporting application and infrastructure communication.

# 🗁 Understand How DNS Works

### 🖆 DNS Resolution Process

When an application requests an IP address for a domain, the system follows a resolution process.

A simplified process:

1. An application requests a domain name.
2. The operating system checks its local name-resolution sources.
3. If necessary, the configured DNS resolver receives the query.
4. The resolver finds the answer through its cache or queries other DNS servers.
5. The answer is returned to the client.
6. The application connects to the destination IP address.

### 🖆 Example DNS Lookup

Suppose a user opens:

```text
https://example.com
```

The system needs to resolve:

```text
example.com
```

A DNS resolver returns an address such as:

```text
93.184.216.34
```

The browser can then establish a connection to the destination.

The actual connection may use IPv4 or IPv6, depending on available records and application behavior.

### 🖆 Understand DNS Components

| Component | Responsibility |
|---|---|
| DNS client | Sends DNS queries |
| Stub resolver | Handles local DNS resolution requests |
| Recursive resolver | Resolves queries on behalf of clients |
| Root DNS server | Directs queries toward top-level domains |
| TLD DNS server | Provides delegation information for a top-level domain |
| Authoritative DNS server | Provides records for a DNS zone |
| DNS cache | Stores previously resolved information |

### 🖆 Recursive and Iterative Queries

A recursive DNS query asks a resolver to return the final answer or an error.

An iterative DNS query allows the responding server to provide the best information it has, often referring the requester to another DNS server.

A typical client uses a recursive resolver, which performs the necessary iterative queries when an answer is not already available.

# 🗁 Understand DNS Hierarchy

DNS uses a hierarchical namespace.

Example:

```text
www.example.com
```

Its components are:

* `.` — root of the DNS hierarchy.
* `com` — top-level domain.
* `example` — second-level domain.
* `www` — subdomain or host label.

### 🖆 Root DNS Servers

Root DNS servers are at the top of the DNS hierarchy.

They help resolvers discover the authoritative name servers responsible for top-level domains.

Root servers do not normally provide the final IP address for every domain.

### 🖆 Top-Level Domains

A top-level domain (TLD) is the final domain label.

Examples:

```text
.com
.org
.net
.edu
.bd
```

TLD name servers provide delegation information for domains under their responsibility.

### 🖆 Authoritative DNS Servers

An authoritative DNS server stores DNS records for a zone.

For example, an authoritative server for `example.com` can provide records for:

```text
example.com
www.example.com
mail.example.com
```

The server's response is based on the records configured in its zone.

# 🗁 Understand DNS Record Types

DNS records define information associated with domain names.

### 🖆 A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
example.com → 93.184.216.34
```

Query:

```bash
dig A example.com
```

### 🖆 AAAA Record

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
example.com → 2001:db8::10
```

Query:

```bash
dig AAAA example.com
```

### 🖆 CNAME Record

A CNAME record creates an alias pointing to another domain name.

Example:

```text
www.example.com → example.com
```

Query:

```bash
dig CNAME www.example.com
```

A CNAME cannot normally coexist with other ordinary record data at the same owner name.

### 🖆 MX Record

An MX record identifies mail servers responsible for receiving email for a domain.

Example:

```text
example.com → mail.example.com
```

Query:

```bash
dig MX example.com
```

MX records contain priority values. Lower numeric values indicate higher preference.

### 🖆 NS Record

An NS record identifies authoritative name servers for a DNS zone.

Example:

```text
example.com → ns1.example.net
```

Query:

```bash
dig NS example.com
```

### 🖆 TXT Record

TXT records store text information associated with a domain.

Common uses include:

* SPF email policies.
* Domain verification.
* DKIM-related information.
* DMARC policies.
* Service verification.

Query:

```bash
dig TXT example.com
```

### 🖆 PTR Record

A PTR record provides reverse DNS information.

It maps an IP address to a hostname through the appropriate reverse DNS namespace.

Query:

```bash
dig -x 8.8.8.8
```

### 🖆 SRV Record

An SRV record identifies the hostname and port for a particular service.

It can include:

* Service name.
* Protocol.
* Priority.
* Weight.
* Port.
* Target hostname.

Query:

```bash
dig SRV _sip._tcp.example.com
```

### 🖆 SOA Record

A Start of Authority (SOA) record contains administrative information about a DNS zone.

It includes:

* Primary authoritative server.
* Responsible party's mailbox representation.
* Serial number.
* Refresh interval.
* Retry interval.
* Expiration interval.
* Negative caching parameters.

Query:

```bash
dig SOA example.com
```

# 🗁 Configure DNS in Linux

Linux DNS configuration depends on the distribution and network management service.

Common components include:

* `/etc/resolv.conf`
* systemd-resolved
* NetworkManager
* Netplan
* systemd-networkd
* Local DNS caching services

### 🖆 Inspect `/etc/resolv.conf`

The `/etc/resolv.conf` file contains resolver configuration.

Inspect it:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
search example.local
```

Explanation:

| Entry | Meaning |
|---|---|
| `nameserver` | DNS server address |
| `search` | Search domain appended to certain unqualified names |

Modern Linux distributions may manage this file automatically.

It may also be a symbolic link to a file managed by systemd-resolved or another service.

Inspect the file type:

```bash
ls -l /etc/resolv.conf
```

Inspect its resolved destination:

```bash
readlink -f /etc/resolv.conf
```

### 🖆 Understand the `nameserver` Directive

Example:

```text
nameserver 1.1.1.1
```

This configures a DNS server for resolver queries.

Multiple `nameserver` entries can be configured:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Resolver behavior and failover depend on the system's resolver implementation.

# 🗁 Manage DNS with systemd-resolved

`systemd-resolved` is a system service that provides DNS name resolution and related network name-resolution functionality.

It can provide:

* DNS caching.
* DNS server selection.
* Per-interface DNS configuration.
* Search domains.
* DNS-over-TLS support.
* Integration with the system's name-service switch configuration.

### 🖆 Check systemd-resolved Status

```bash
systemctl status systemd-resolved
```

### 🖆 Start the Service

```bash
sudo systemctl start systemd-resolved
```

### 🖆 Enable the Service at Boot

```bash
sudo systemctl enable systemd-resolved
```

### 🖆 Restart the Service

```bash
sudo systemctl restart systemd-resolved
```

### 🖆 Inspect DNS Configuration

```bash
resolvectl status
```

This displays:

* Global DNS configuration.
* Per-interface DNS servers.
* Search domains.
* DNS protocol information.
* Resolver settings.

### 🖆 Query a Domain

```bash
resolvectl query example.com
```

### 🖆 Query an IPv4 Address

```bash
resolvectl query -4 example.com
```

### 🖆 Query an IPv6 Address

```bash
resolvectl query -6 example.com
```

### 🖆 Flush DNS Caches

```bash
sudo resolvectl flush-caches
```

Inspect cache statistics where supported:

```bash
resolvectl statistics
```

Cache availability and statistics depend on the systemd-resolved version and configuration.

# 🗁 Configure DNS with NetworkManager

NetworkManager manages network connections and can configure DNS settings for each connection profile.

### 🖆 Inspect Available Connections

```bash
nmcli connection show
```

### 🖆 Inspect Active Connections

```bash
nmcli connection show --active
```

### 🖆 Inspect Device DNS Settings

```bash
nmcli device show
```

Look for fields such as:

```text
IP4.DNS
IP6.DNS
```

### 🖆 Configure Custom IPv4 DNS Servers

Example:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

This configures Cloudflare and Google public DNS addresses for the connection profile.

### 🖆 Ignore Automatically Supplied DNS

To prevent automatically supplied IPv4 DNS servers from being used:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns yes
```

This is useful when a connection should use only manually configured IPv4 DNS servers.

### 🖆 Apply DNS Configuration

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Verify DNS Configuration

```bash
nmcli device show
resolvectl status
```

### 🖆 Restore Automatic DNS

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns no \
  ipv4.dns ""
```

Reactivate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

# 🗁 Configure DNS with Netplan

Ubuntu commonly uses Netplan to configure DNS servers through its networking backend.

### 🖆 Inspect Netplan Configuration

```bash
ls -l /etc/netplan/
```

Read existing configuration:

```bash
sudo cat /etc/netplan/*.yaml
```

### 🖆 Configure Static DNS Servers

Example:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
        search:
          - example.local
```

This configuration defines:

* Static IPv4 addressing.
* Default gateway.
* DNS server addresses.
* A DNS search domain.

### 🖆 Validate the Configuration

```bash
sudo netplan generate
```

### 🖆 Test the Configuration

```bash
sudo netplan try
```

Confirm the configuration if connectivity works correctly.

### 🖆 Apply the Configuration

```bash
sudo netplan apply
```

### 🖆 Verify DNS Settings

```bash
resolvectl status
```

DNS settings may be applied through systemd-networkd and systemd-resolved, depending on the configured backend.

# 🗁 Configure DNS for a Single Query

DNS tools allow administrators to specify which server should receive a particular query.

This is useful for testing public DNS servers or checking whether an internal resolver has updated records.

### 🖆 Query a Public DNS Server with dig

```bash
dig @1.1.1.1 example.com
```

Query Google DNS:

```bash
dig @8.8.8.8 example.com
```

### 🖆 Query a Specific Record Type

```bash
dig @1.1.1.1 A example.com
dig @1.1.1.1 AAAA example.com
dig @1.1.1.1 MX example.com
```

### 🖆 Query an Internal DNS Server

```bash
dig @192.168.1.10 server.example.local
```

Replace the address and domain with the actual internal DNS server and hostname.

# 🗁 Understand DNS Resolution Tools

Linux provides several utilities for testing DNS resolution.

### 🖆 dig

`dig` stands for Domain Information Groper.

It is commonly used for detailed DNS queries.

Install on Ubuntu:

```bash
sudo apt update
sudo apt install dnsutils
```

On some Ubuntu releases, the `dig` utility is provided by the `bind9-dnsutils` package.

Basic query:

```bash
dig example.com
```

Query IPv4:

```bash
dig A example.com
```

Query IPv6:

```bash
dig AAAA example.com
```

Query MX records:

```bash
dig MX example.com
```

Display a concise answer:

```bash
dig +short example.com
```

Query a particular DNS server:

```bash
dig @1.1.1.1 example.com
```

### 🖆 nslookup

`nslookup` is a DNS query utility.

Basic query:

```bash
nslookup example.com
```

Query a specific DNS server:

```bash
nslookup example.com 1.1.1.1
```

Query a particular record type:

```bash
nslookup -type=MX example.com
```

### 🖆 host

The `host` command provides a simple interface for DNS lookups.

Basic query:

```bash
host example.com
```

Query an MX record:

```bash
host -t MX example.com
```

Reverse lookup:

```bash
host 8.8.8.8
```

### 🖆 getent

`getent` queries databases configured through the Name Service Switch (NSS).

It can test the same general name-resolution path used by many applications.

Example:

```bash
getent hosts example.com
```

Inspect configured NSS sources:

```bash
cat /etc/nsswitch.conf
```

Look for the `hosts` entry.

Example:

```text
hosts: files dns
```

The actual entry may also include `resolve`, `myhostname`, `mdns`, or other modules.

### 🖆 resolvectl

`resolvectl` communicates with systemd-resolved.

Basic query:

```bash
resolvectl query example.com
```

Inspect DNS configuration:

```bash
resolvectl status
```

Flush cache:

```bash
sudo resolvectl flush-caches
```

Use `resolvectl` when systemd-resolved is the active resolver service.

# 🗁 Understand Reverse DNS

Reverse DNS resolves an IP address into a domain name using PTR records.

### 🖆 IPv4 Reverse DNS

IPv4 reverse DNS uses the `in-addr.arpa` namespace.

For example:

```text
8.8.8.8
```

The reverse lookup name is:

```text
8.8.8.8.in-addr.arpa
```

The octets are reversed in the reverse DNS name.

Query:

```bash
dig -x 8.8.8.8
```

### 🖆 IPv6 Reverse DNS

IPv6 reverse DNS uses the `ip6.arpa` namespace.

The address is represented as individual hexadecimal nibbles in reverse order.

Query:

```bash
dig -x 2001:4860:4860::8888
```

### 🖆 Understand Common Reverse DNS Uses

Reverse DNS is commonly used for:

* Mail server reputation checks.
* Network diagnostics.
* Log analysis.
* Infrastructure identification.
* Service verification.

A reverse DNS record does not prove that a hostname is trustworthy or that forward DNS points back to the same address.

# 🗁 Understand DNS Caching

DNS caching stores previously resolved records to reduce lookup time and DNS traffic.

Caching can occur at multiple levels:

* Browser.
* Operating system.
* Local DNS resolver.
* Recursive DNS resolver.
* Intermediate network infrastructure.

### 🖆 Understand DNS TTL

TTL stands for Time to Live.

DNS records contain a TTL value indicating how long a resolver may cache the record.

Example:

```text
example.com.  300  IN  A  93.184.216.34
```

The TTL is `300` seconds.

After the cache entry expires, the resolver may need to query DNS again.

### 🖆 Inspect DNS TTL

```bash
dig example.com
```

Look at the answer section.

Example:

```text
;; ANSWER SECTION:
example.com.  300  IN  A  93.184.216.34
```

### 🖆 Flush the systemd-resolved Cache

```bash
sudo resolvectl flush-caches
```

### 🖆 Understand Cache Limitations

Flushing a local DNS cache does not necessarily clear caches maintained by:

* Browsers.
* Routers.
* Recursive DNS providers.
* Applications.
* Other DNS resolvers.

DNS changes may take time to become visible depending on TTL values and resolver behavior.

# 🗁 Understand the Hosts File

The `/etc/hosts` file provides static hostname-to-address mappings.

It can be used for local testing and internal hostname resolution.

### 🖆 Inspect the Hosts File

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
127.0.1.1 ubuntu-server
192.168.1.20 fileserver
192.168.1.30 database
```

### 🖆 Add a Custom Hostname

Open the file:

```bash
sudo nano /etc/hosts
```

Add:

```text
192.168.1.50 dev-server.example.local
```

Save the file.

### 🖆 Test the Hostname

```bash
getent hosts dev-server.example.local
```

### 🖆 Understand Hosts File Priority

The order in which local files and DNS are consulted is controlled by `/etc/nsswitch.conf`.

Inspect:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

If `files` appears before `dns`, entries in `/etc/hosts` are generally checked before DNS.

This makes the hosts file useful for local overrides.

# 🗁 Understand DNS Search Domains

A search domain allows the resolver to complete certain unqualified hostnames.

Example:

```text
search example.local
```

A query for:

```text
fileserver
```

may be expanded to:

```text
fileserver.example.local
```

The exact behavior depends on resolver configuration and search rules.

### 🖆 Inspect Search Domains

```bash
resolvectl status
```

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

### 🖆 Configure a Search Domain with NetworkManager

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns-search "example.local"
```

Apply:

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Configure a Search Domain with Netplan

```yaml
nameservers:
  search:
    - example.local
```

Apply the configuration through Netplan.

# 🗁 Understand DNS over TLS and DNS over HTTPS

Traditional DNS commonly uses UDP port 53 and can also use TCP port 53.

DNS queries sent without encryption may be visible to network intermediaries.

Encrypted DNS protocols provide additional privacy for DNS communication.

### 🖆 DNS over TLS

DNS over TLS (DoT) transports DNS queries over TLS.

Its standard port is:

```text
853/tcp
```

systemd-resolved supports DNS-over-TLS when appropriately configured and supported by the selected DNS provider.

Inspect available configuration:

```bash
man resolved.conf
```

### 🖆 DNS over HTTPS

DNS over HTTPS (DoH) sends DNS queries through HTTPS connections.

It commonly uses:

```text
443/tcp
```

DoH can be configured through compatible browsers, applications, or DNS proxy services.

### 🖆 Compare DNS Protocols

| Protocol | Common transport | Default port |
|---|---|---:|
| Traditional DNS | UDP/TCP | 53 |
| DNS over TLS | TLS over TCP | 853 |
| DNS over HTTPS | HTTPS | 443 |

Encrypted DNS protects DNS queries in transit to the selected resolver, but does not automatically encrypt all other network traffic.

# 🗁 Troubleshoot DNS Problems

### 🖆 Problem: Domain Name Cannot Be Resolved

Test:

```bash
getent hosts example.com
```

Query DNS directly:

```bash
dig example.com
```

Inspect DNS configuration:

```bash
resolvectl status
```

Check:

* Configured DNS server.
* Network connectivity.
* Resolver service status.
* Search domain settings.
* Firewall restrictions.

### 🖆 Problem: IP Connectivity Works but DNS Fails

Test a public IP:

```bash
ping -c 4 1.1.1.1
```

Test domain resolution:

```bash
getent hosts example.com
```

If IP connectivity works but DNS queries fail, investigate:

* Incorrect DNS server.
* DNS service unavailable.
* UDP or TCP port 53 blocked.
* Incorrect resolver configuration.
* DNS filtering or network policies.

A failed ping alone does not prove DNS is the problem because some networks block ICMP.

### 🖆 Problem: DNS Server Is Not Responding

Query a known resolver directly:

```bash
dig @1.1.1.1 example.com
```

Try another resolver:

```bash
dig @8.8.8.8 example.com
```

If direct queries work but normal lookups fail, inspect the system's resolver configuration and local DNS services.

### 🖆 Problem: DNS Changes Are Not Visible

Inspect the record and TTL:

```bash
dig example.com
```

Query a specific resolver:

```bash
dig @1.1.1.1 example.com
```

Compare the response from another resolver:

```bash
dig @8.8.8.8 example.com
```

Flush the local systemd-resolved cache if applicable:

```bash
sudo resolvectl flush-caches
```

Remember that recursive resolver caches may retain records until their TTL expires.

### 🖆 Problem: `/etc/resolv.conf` Keeps Changing

Inspect:

```bash
ls -l /etc/resolv.conf
readlink -f /etc/resolv.conf
```

Check active network management services:

```bash
systemctl status systemd-resolved
systemctl status NetworkManager
```

Inspect NetworkManager connection settings:

```bash
nmcli connection show
```

Modify DNS settings through the service managing the connection rather than repeatedly editing a generated resolver file.

### 🖆 Problem: Internal Hostnames Do Not Resolve

Test:

```bash
getent hosts fileserver.example.local
```

Inspect:

```bash
resolvectl status
cat /etc/nsswitch.conf
cat /etc/hosts
```

Check:

* Internal DNS server availability.
* Correct search domain.
* Hostname spelling.
* VPN connection.
* Internal DNS zone configuration.
* Split-DNS settings.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect DNS Configuration

Run:

```bash
cat /etc/resolv.conf
resolvectl status
nmcli device show
```

Record:

1. Configured DNS servers.
2. DNS servers associated with each interface.
3. Search domains.
4. Whether systemd-resolved is active.
5. Whether the resolver configuration is managed automatically.

### 🖆 Exercise: Perform DNS Queries

Run:

```bash
dig example.com
dig A example.com
dig AAAA example.com
dig MX example.com
dig NS example.com
dig TXT example.com
```

Identify the record type and answer for each query.

### 🖆 Exercise: Compare DNS Providers

Run:

```bash
dig @1.1.1.1 example.com
dig @8.8.8.8 example.com
```

Compare:

* Returned addresses.
* Query time.
* TTL values.
* Response status.

Differences may occur because of caching, geographic routing, DNS filtering, or record configuration.

### 🖆 Exercise: Configure a Local Hostname

Edit:

```bash
sudo nano /etc/hosts
```

Add a documentation or lab hostname:

```text
192.168.1.50 lab-server.example.local
```

Test:

```bash
getent hosts lab-server.example.local
```

Remove the entry when the exercise is complete.

### 🖆 Exercise: Flush the DNS Cache

If systemd-resolved is active:

```bash
sudo resolvectl flush-caches
```

Check statistics:

```bash
resolvectl statistics
```

Compare query behavior before and after flushing.

### 🖆 Exercise: Troubleshoot a DNS Failure

Assume the system can reach public IP addresses but cannot resolve domain names.

Use:

```bash
ip route
ping -c 4 1.1.1.1
resolvectl status
dig example.com
dig @1.1.1.1 example.com
getent hosts example.com
```

Determine whether the issue is caused by:

* Missing default route.
* Unreachable DNS server.
* Incorrect local resolver configuration.
* DNS filtering.
* Local name-service configuration.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does DNS stand for?
2. What is the purpose of DNS?
3. What is a recursive DNS resolver?
4. What is an authoritative DNS server?
5. What is a root DNS server?
6. What is the purpose of an A record?
7. What is the difference between A and AAAA records?
8. What is a CNAME record?
9. What information does an MX record provide?
10. What is the purpose of a PTR record?
11. What is a DNS TTL?
12. What is the purpose of `/etc/resolv.conf`?
13. What does systemd-resolved do?
14. Which command displays DNS configuration managed by systemd-resolved?
15. How do you query a specific DNS server with `dig`?
16. What is the purpose of `/etc/hosts`?
17. What does `/etc/nsswitch.conf` control?
18. What is the difference between DNS over TLS and DNS over HTTPS?
19. Why might a system reach public IP addresses but fail to resolve domain names?
20. Why should manually editing a managed `/etc/resolv.conf` file be avoided?

# 🗁 Key Takeaways

* DNS translates domain names into IP addresses and other resource information.
* DNS uses a hierarchical namespace.
* Recursive resolvers retrieve answers on behalf of clients.
* Authoritative DNS servers provide records for their zones.
* A, AAAA, CNAME, MX, NS, TXT, PTR, SRV, and SOA are important DNS record types.
* `/etc/resolv.conf` contains resolver configuration.
* systemd-resolved provides DNS resolution and caching on supported Linux systems.
* NetworkManager and Netplan can configure DNS settings.
* `dig`, `nslookup`, `host`, `getent`, and `resolvectl` are useful diagnostic tools.
* `/etc/hosts` provides static local hostname mappings.
* DNS TTL controls how long records may be cached.
* Encrypted DNS protocols include DNS over TLS and DNS over HTTPS.
* Effective troubleshooting separates DNS failures from IP addressing and routing failures.

# 🗁 Further Reading

* systemd-resolved documentation: <https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html>
* systemd-resolved configuration: <https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html>
* NetworkManager documentation: <https://networkmanager.dev/>
* Netplan documentation: <https://netplan.readthedocs.io/>
* BIND DNS documentation: <https://bind9.readthedocs.io/>
* RFC 1034 — Domain Names: Concepts and Facilities: <https://www.rfc-editor.org/rfc/rfc1034>
* RFC 1035 — Domain Names: Implementation and Specification: <https://www.rfc-editor.org/rfc/rfc1035>
* RFC 2181 — Clarifications to the DNS Specification: <https://www.rfc-editor.org/rfc/rfc2181>
* RFC 7858 — DNS over TLS: <https://www.rfc-editor.org/rfc/rfc7858>
* RFC 8484 — DNS Queries over HTTPS: <https://www.rfc-editor.org/rfc/rfc8484>

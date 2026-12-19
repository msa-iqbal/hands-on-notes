# DNS on macOS

The Domain Name System (DNS) translates human-readable domain names into IP addresses and provides other types of information about network services.

For example, when a user opens:

```text
https://example.com
```

The system needs to resolve `example.com` to an IP address before establishing the network connection.

macOS provides DNS resolution through its system networking infrastructure and supports multiple DNS resolvers, scoped DNS configurations, search domains, and encrypted DNS through compatible applications or network configurations.

DNS administration and troubleshooting are important for:

* Diagnosing websites that fail to load.
* Configuring custom DNS servers.
* Managing enterprise network environments.
* Troubleshooting domain resolution.
* Inspecting DNS records.
* Understanding local and remote name resolution.
* Diagnosing VPN-related DNS problems.

# 🗁 How DNS Resolution Works

A typical DNS resolution process:

```text
+-------------------------+
| Application requests    |
| example.com             |
+-------------------------+
             |
             v
+-------------------------+
| macOS DNS Resolver      |
+-------------------------+
             |
             v
+-------------------------+
| DNS Cache / Resolver    |
| Selection               |
+-------------------------+
             |
             v
+-------------------------+
| Configured DNS Server   |
+-------------------------+
             |
             v
+-------------------------+
| DNS Response            |
| 93.184.216.34           |
+-------------------------+
             |
             v
+-------------------------+
| Application connects    |
| to destination IP       |
+-------------------------+
```

The actual resolution path depends on the requested name, available caches, configured resolvers, search domains, and network configuration.

# 🗁 DNS Components

| Component | Description |
|---|---|
| DNS Client | Requests name resolution |
| Stub Resolver | Sends queries to configured resolvers |
| Recursive Resolver | Performs DNS lookups on behalf of clients |
| Root Server | Directs queries toward authoritative TLD servers |
| TLD Server | Provides information about a top-level domain |
| Authoritative Server | Provides authoritative records for a domain |
| DNS Cache | Stores previously obtained DNS answers |

macOS applications generally use the system resolver, although applications can implement their own DNS resolution behavior.

# 🗁 DNS Record Types

DNS stores different types of resource records.

| Record | Purpose | Example |
|---|---|---|
| A | Maps a name to an IPv4 address | `192.0.2.10` |
| AAAA | Maps a name to an IPv6 address | `2001:db8::10` |
| CNAME | Defines an alias | `www.example.com` |
| MX | Specifies mail servers | `mail.example.com` |
| NS | Identifies authoritative name servers | `ns1.example.com` |
| TXT | Stores text information | SPF verification |
| PTR | Provides reverse DNS mapping | IP to hostname |
| SRV | Identifies service endpoints | SIP or LDAP |
| SOA | Contains zone authority information | Primary DNS server |

# 🗁 DNS Configuration in System Settings

macOS allows DNS servers to be configured through System Settings.

Steps:

1. Open System Settings.
2. Select Network.
3. Choose the active network service.
4. Open Details.
5. Select DNS.
6. Add or remove DNS server addresses.
7. Apply the changes.

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["Network Settings"]
    B --> C["Network Details"]
    C --> D["DNS Configuration"]

    D --> E["DNS Servers"]
    D --> F["Search Domains"]

    E --> G["Add or Remove DNS Server"]
    F --> H["Add or Remove Search Domain"]

    G --> I["DNS Resolver"]
    H --> I

    I --> J["Translate Domain Names into IP Addresses"]
    J --> K["Network Communication"]
```

DNS servers can be configured separately for different network services.

For example:

* Wi-Fi may use DNS servers provided by DHCP.
* Ethernet may use manually configured DNS servers.
* A VPN may install its own DNS configuration.

The active resolver selection depends on macOS network configuration and resolver matching rules.

# 🗁 Public DNS Servers

Several public DNS services are commonly used.

| Provider | IPv4 Primary | IPv4 Secondary |
|---|---|---|
| Cloudflare | `1.1.1.1` | `1.0.0.1` |
| Google | `8.8.8.8` | `8.8.4.4` |
| Quad9 | `9.9.9.9` | `149.112.112.112` |
| OpenDNS | `208.67.222.222` | `208.67.220.220` |

Different providers offer different filtering, privacy, security, and availability characteristics.

# 🗁 Inspecting DNS Configuration with scutil

The `scutil` command displays DNS configuration maintained by macOS.

Display DNS resolver information:

```zsh
scutil --dns
```

The output may include:

* Resolver domain.
* Nameserver addresses.
* Search domains.
* Resolver options.
* Interface scope.
* Resolver order.
* Supplemental resolver configuration.

Example:

```text
resolver #1
  nameserver[0] : 192.168.1.1
  if_index : 14
  flags    : Request A records
  reach    : Reachable
```

The actual output depends on the network configuration.

# 🗁 DNS Resolver Selection

macOS supports multiple DNS resolvers.

Different resolvers may be associated with:

* Default network configuration.
* VPN connections.
* Specific DNS domains.
* Interface-specific network services.
* Supplemental resolver settings.

For example:

```text
Default resolver:
  1.1.1.1

Corporate resolver:
  10.10.0.53

Corporate search domain:
  internal.example.com
```

A query for `www.example.com` may use the default resolver, while a query for `server.internal.example.com` may use the corporate resolver.

This behavior is important when diagnosing VPN and enterprise DNS problems.

# 🗁 DNS Search Domains

Search domains allow short hostnames to be resolved by appending configured domain suffixes.

Suppose the search domain is:

```text
internal.example.com
```

A lookup for:

```text
database
```

may be attempted as:

```text
database.internal.example.com
```

Search domains are useful in private networks where administrators use short hostnames.

Inspect search-domain configuration:

```zsh
scutil --dns
```

Search domains can be configured in the DNS section of a network service.

# 🗁 DNS Lookup with dig

The `dig` command is a detailed DNS query utility.

Query a domain:

```zsh
dig example.com
```

Query an IPv4 address record:

```zsh
dig example.com A
```

Query an IPv6 address record:

```zsh
dig example.com AAAA
```

Query mail servers:

```zsh
dig example.com MX
```

Query authoritative name servers:

```zsh
dig example.com NS
```

Display only the answer section:

```zsh
dig example.com +noall +answer
```

Display only the resolved IP addresses:

```zsh
dig +short example.com
```

# 🗁 Querying a Specific DNS Server

To compare DNS resolvers, send the same query to different servers.

Query Cloudflare:

```zsh
dig @1.1.1.1 example.com
```

Query Google:

```zsh
dig @8.8.8.8 example.com
```

Query the local router:

```zsh
dig @192.168.1.1 example.com
```

Compare:

* Returned records.
* Response codes.
* Query times.
* TTL values.
* Answer sections.

This helps identify whether a resolution problem is specific to one DNS resolver.

# 🗁 Understanding dig Output

Example:

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR

;; QUESTION SECTION:
;example.com.        IN    A

;; ANSWER SECTION:
example.com.  300    IN    A    93.184.216.34

;; Query time: 15 msec
;; SERVER: 1.1.1.1#53
```

Important fields:

| Field | Meaning |
|---|---|
| `status` | DNS response status |
| `QUESTION SECTION` | Requested DNS record |
| `ANSWER SECTION` | Returned DNS records |
| `AUTHORITY SECTION` | Authority information |
| `ADDITIONAL SECTION` | Additional related records |
| `TTL` | Cache lifetime in seconds |
| `SERVER` | DNS server that answered |
| `Query time` | Time taken to receive the response |

Common DNS response codes:

| Response | Meaning |
|---|---|
| `NOERROR` | Query completed successfully |
| `NXDOMAIN` | Requested domain name does not exist |
| `SERVFAIL` | Server failed to complete the query |
| `REFUSED` | Server refused the query |
| `FORMERR` | Query format error |

# 🗁 Reverse DNS Lookup

Reverse DNS maps an IP address to a hostname using PTR records.

For IPv4:

```zsh
dig -x 8.8.8.8
```

For IPv6:

```zsh
dig -x 2001:4860:4860::8888
```

Reverse DNS is commonly used in:

* Mail server configuration.
* Network diagnostics.
* Logging systems.
* Infrastructure monitoring.
* Security investigations.

Reverse DNS records are controlled by the organization responsible for the relevant IP address allocation.

# 🗁 DNS Lookup with nslookup

The `nslookup` utility provides an alternative way to query DNS.

Basic lookup:

```zsh
nslookup example.com
```

Query a specific resolver:

```zsh
nslookup example.com 1.1.1.1
```

Query MX records:

```zsh
nslookup -type=MX example.com
```

Query NS records:

```zsh
nslookup -type=NS example.com
```

Use `dig` when detailed response sections and DNS troubleshooting information are required.

# 🗁 DNS Lookup with host

The `host` utility provides concise DNS lookup output.

Basic lookup:

```zsh
host example.com
```

Query IPv4 records:

```zsh
host -t A example.com
```

Query IPv6 records:

```zsh
host -t AAAA example.com
```

Query mail servers:

```zsh
host -t MX example.com
```

Reverse lookup:

```zsh
host 8.8.8.8
```

# 🗁 DNS Caching on macOS

DNS caching stores previously resolved DNS information to reduce repeated lookup operations.

Benefits include:

* Faster repeated lookups.
* Reduced DNS traffic.
* Improved application response time.
* Reduced resolver workload.

macOS manages DNS caching as part of its system networking infrastructure.

Applications and other networking components may also maintain their own caches.

A DNS cache can sometimes cause confusion after a DNS record changes.

# 🗁 Flushing the DNS Cache

On modern macOS releases, the following commands are commonly used to clear system DNS caches:

```zsh
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

The commands perform different operations:

* `dscacheutil -flushcache` requests cache flushing through the directory services cache utility.
* `killall -HUP mDNSResponder` sends a hangup signal to the DNS and multicast DNS responder process, prompting it to reload or refresh its state.

No success message is normally printed.

Verify resolution afterward:

```zsh
dig example.com
```

Flushing a local cache does not remove cached records from remote DNS resolvers.

# 🗁 Understanding mDNSResponder

`mDNSResponder` is an important macOS system networking process.

It participates in:

* Multicast DNS.
* DNS resolution support.
* Local network name discovery.
* Service discovery.
* DNS-related system operations.

Inspect the process:

```zsh
pgrep -fl mDNSResponder
```

Inspect its open network sockets:

```zsh
sudo lsof -nP -i | grep mDNSResponder
```

Do not routinely terminate or disable this system process. Use the supported cache-refresh procedure when DNS cache troubleshooting is necessary.

# 🗁 Multicast DNS

Multicast DNS (mDNS) allows devices to discover names and services on a local network without requiring a conventional unicast DNS server.

It commonly uses:

```text
.local
```

Example:

```text
printer.local
```

mDNS is used by technologies such as Bonjour.

Common use cases include:

* Discovering network printers.
* Finding local development devices.
* Discovering shared services.
* Connecting to local network devices.
* Apple device and service discovery.

mDNS commonly uses UDP port `5353` and multicast address `224.0.0.251` for IPv4.

For IPv6, it uses `ff02::fb`.

# 🗁 Bonjour Service Discovery

Bonjour is Apple's implementation of zero-configuration networking technologies.

It supports:

* Multicast DNS.
* DNS Service Discovery (DNS-SD).
* Local hostname resolution.
* Service discovery.

For example, a printer can advertise its printing service on a local network.

A device can discover the service without manually configuring its IP address.

# 🗁 Discovering Local Services

The `dns-sd` utility can browse DNS-SD services.

Browse HTTP services:

```zsh
dns-sd -B _http._tcp
```

Browse SSH services:

```zsh
dns-sd -B _ssh._tcp
```

Browse printer services:

```zsh
dns-sd -B _ipp._tcp
```

Resolve a discovered service using its service type and instance name:

```zsh
dns-sd -L "Service Name" _http._tcp local.
```

The command may continue running while listening for service announcements. Press `Ctrl+C` to stop it.

# 🗁 DNS over HTTPS and DNS over TLS

Traditional DNS commonly uses UDP or TCP port `53`.

DNS over HTTPS (DoH) sends DNS queries through HTTPS.

DNS over TLS (DoT) encrypts DNS communication using TLS.

| Technology | Typical Transport |
|---|---|
| Traditional DNS | UDP/TCP 53 |
| DNS over TLS | TCP 853 |
| DNS over HTTPS | HTTPS, commonly TCP 443 |

Encrypted DNS can help protect DNS queries from observation or modification by intermediate network devices.

macOS does not provide a universal graphical switch for every DoH or DoT provider. Support depends on the operating-system version, configuration profiles, network extensions, and compatible applications.

# 🗁 DNS and VPN Connections

VPN connections may install DNS settings that are intended to resolve private network names.

Example:

```text
VPN DNS:
10.10.0.53

Search domain:
company.internal
```

When connected to the VPN, the Mac may resolve internal names through the corporate DNS resolver.

Potential problems include:

* Incorrect DNS resolver selection.
* Missing search domains.
* DNS traffic bypassing the VPN.
* Unreachable corporate DNS servers.
* Conflicting DNS configurations.

Inspect resolver configuration while connected and disconnected:

```zsh
scutil --dns
```

Compare the results to identify changes introduced by the VPN.

# 🗁 DNS Troubleshooting Workflow

When domain resolution fails, follow a structured diagnostic process.

**Check the network interface:**

```zsh
ifconfig
```

**Check the default gateway:**

```zsh
route -n get default
```

**Test connectivity to the DNS server:**

```zsh
ping -c 4 1.1.1.1
```

ICMP filtering may prevent ping replies, so use other tests when necessary.

**Inspect configured DNS resolvers:**

```zsh
scutil --dns
```

**Test the system's normal DNS resolution path:**

```zsh
dscacheutil -q host -a name example.com
```

**Query a specific resolver directly:**

```zsh
dig @1.1.1.1 example.com
```

**Inspect the DNS response:**

```zsh
dig example.com
```

**Flush the local DNS cache if stale data is suspected:**

```zsh
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

This workflow helps distinguish between general network connectivity, resolver configuration, DNS server availability, and cached data.

# 🗁 Common DNS Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Domain does not resolve | Incorrect DNS configuration | `scutil --dns` |
| `NXDOMAIN` response | Name does not exist | `dig` |
| `SERVFAIL` response | Resolver or authoritative DNS failure | Query another resolver |
| Internal hostname fails | Missing search domain or VPN DNS | `scutil --dns` |
| Old IP address returned | Cached or stale DNS record | Compare resolvers |
| Some domains fail | Resolver-specific issue | `dig @server` |
| Local device name fails | mDNS or Bonjour issue | `dns-sd` |
| DNS works outside VPN only | VPN resolver or routing problem | Compare DNS configurations |

# 🗁 Practical Exercises

1. Display the DNS configuration using `scutil --dns`.
2. Identify the DNS servers assigned to Wi-Fi.
3. Query an A record using `dig`.
4. Query an AAAA record.
5. Query MX and NS records.
6. Compare results from Cloudflare and Google DNS.
7. Perform a reverse DNS lookup.
8. Inspect DNS response codes.
9. Display only DNS answer records.
10. Query a specific DNS server directly.
11. Inspect configured search domains.
12. Discover local HTTP services using `dns-sd`.
13. Identify the role of `mDNSResponder`.
14. Flush the local DNS cache.
15. Test a domain through the system resolver.
16. Compare DNS behavior before and after connecting to a VPN.
17. Investigate an `NXDOMAIN` response.
18. Investigate a `SERVFAIL` response.
19. Document a complete DNS troubleshooting procedure.

# 🗁 Summary

DNS is essential to macOS networking because it enables applications to locate services through domain names.

Important concepts include:

* DNS records and resolvers.
* DNS server configuration.
* Resolver selection.
* Search domains.
* DNS caching.
* Multicast DNS.
* Bonjour service discovery.
* DNS over HTTPS and DNS over TLS.
* VPN-related DNS configuration.

Important commands:

| Command | Purpose |
|---|---|
| `scutil --dns` | Inspect system DNS configuration |
| `dig` | Perform detailed DNS queries |
| `nslookup` | Query DNS records |
| `host` | Perform concise DNS lookups |
| `dscacheutil` | Inspect directory-service cache information and query hosts |
| `dns-sd` | Discover local network services |
| `networksetup` | Inspect and configure network service DNS |

Understanding DNS on macOS is valuable for network administration, application development, infrastructure troubleshooting, and managing local and enterprise network environments.

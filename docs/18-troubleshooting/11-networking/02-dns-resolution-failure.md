# DNS Resolution Failure

DNS (Domain Name System) resolution failure occurs when a device cannot successfully translate a domain name into the network information required to reach its destination.

DNS is a fundamental component of network communication. Applications commonly use domain names such as `example.com` instead of requiring users to remember IP addresses.

When DNS resolution fails, users may experience:

* Websites cannot be opened using domain names.
* Applications cannot connect to backend services.
* Email clients cannot locate mail servers.
* Internal company services cannot be accessed by hostname.
* API requests fail because service names cannot be resolved.
* Browsers display errors such as `DNS_PROBE_FINISHED_NXDOMAIN`.
* Terminal commands report `Temporary failure in name resolution`.
* Domain names resolve to incorrect IP addresses.
* DNS queries time out.
* Some websites work while others fail.
* Internet connectivity works through IP addresses but not hostnames.

DNS problems can originate from client-side configuration, DNS cache, resolver services, DNS servers, network connectivity, firewall rules, domain records, or authoritative DNS infrastructure.

The objective is to identify where the DNS resolution process fails, correct the underlying issue, and verify that applications can resolve and access the intended destinations.

# 🗁 Understand DNS Resolution

DNS translates human-readable domain names into resource records, including IP addresses.

For example:

```text
Domain Name: example.com
IPv4 Address: 93.184.216.34
```

When a user enters a domain name into a browser, the operating system or application typically requests DNS information from a configured resolver.

A simplified resolution process:

```mermaid
flowchart TD
    A["User Requests example.com"] --> B["Browser or Application"]
    B --> C["Operating System DNS Resolver"]
    C --> D{"Cached DNS Record Available?"}
    D -->|Yes| E["Return Cached Result"]
    D -->|No| F["Query Configured DNS Resolver"]
    F --> G["Resolver Performs DNS Lookup"]
    G --> H["Return DNS Response"]
    H --> I["Application Connects to Destination"]
    E --> I
```

The actual process can vary depending on browser DNS caching, operating system configuration, DNS forwarding, recursive resolvers, and encrypted DNS services.

# 🗁 Understand the DNS Hierarchy

The public DNS namespace is organized hierarchically.

A typical DNS lookup may involve:

1. Root DNS servers.
2. Top-level domain (TLD) servers.
3. Authoritative DNS servers.

```mermaid
flowchart TD
    A["Client Device"] --> B["Recursive DNS Resolver"]
    B --> C["Root DNS Server"]
    C --> D["TLD DNS Server"]
    D --> E["Authoritative DNS Server"]
    E --> F["DNS Resource Record"]
    F --> G["Resolver Returns Answer"]
    G --> H["Client Uses Resolved Address"]
```

A recursive resolver may already have the required record in its cache. If so, it can return the answer without querying the entire hierarchy.

# 🗁 Common DNS Resource Records

Different DNS record types provide different information.

| Record | Purpose | Example |
|---|---|---|
| A | Maps a hostname to an IPv4 address | `example.com → 93.184.216.34` |
| AAAA | Maps a hostname to an IPv6 address | `example.com → 2001:db8::1` |
| CNAME | Creates an alias for another hostname | `www.example.com → example.com` |
| MX | Identifies mail servers | `example.com → mail.example.com` |
| NS | Identifies authoritative name servers | `example.com → ns1.example.net` |
| TXT | Stores text-based information | SPF, verification, and policy records |
| PTR | Maps an IP address to a hostname | Reverse DNS |
| SOA | Provides authoritative zone information | Zone serial and administrative parameters |
| SRV | Identifies services and their connection details | Service discovery |
| CAA | Specifies authorized certificate authorities | Certificate issuance policy |

A DNS problem may affect only one record type. For example, website access may work while email delivery fails because the MX records are missing or incorrect.

# 🗁 Common DNS Resolution Errors

| Error | Meaning | Possible Cause |
|---|---|---|
| `NXDOMAIN` | Requested domain name does not exist according to the responding DNS server | Incorrect hostname or missing DNS record |
| `SERVFAIL` | Resolver could not successfully complete the lookup | DNSSEC validation, authoritative server, or resolver problem |
| `REFUSED` | DNS server refused the query | Access policy or server configuration |
| `NOERROR` with no answer | Query succeeded, but no requested record was returned | Missing record or record-type mismatch |
| `TIMEOUT` | No usable response arrived within the expected time | Network failure, firewall, or DNS server unavailable |
| `Temporary failure in name resolution` | Local resolver could not complete name resolution | Resolver or network problem |
| `Name or service not known` | Hostname could not be resolved | Invalid hostname or DNS lookup failure |
| `DNS_PROBE_FINISHED_NXDOMAIN` | Browser received a response indicating the domain does not exist | Incorrect domain or DNS record problem |
| `DNS_PROBE_FINISHED_BAD_CONFIG` | Browser detected a DNS configuration problem | Incorrect DNS settings or resolver issue |

Do not treat every DNS error as an incorrect DNS record. Identify the responding resolver and inspect the actual DNS response.

# 🗁 Step 1: Confirm the DNS Problem

First, determine whether the problem is specifically related to DNS resolution.

Try accessing the destination using its hostname:

```bash
curl -I https://example.com
```

Then test DNS resolution:

```bash
nslookup example.com
```

If the destination IP address is already known and access is permitted, test the application directly using that address.

For HTTPS, preserve the hostname for TLS and HTTP routing:

```bash
curl -I --resolve example.com:443:93.184.216.34 https://example.com
```

This temporarily overrides DNS resolution for that curl request.

Interpret the results:

| Observation | Possible Diagnosis |
|---|---|
| Domain lookup fails, but direct destination access works | DNS resolution problem |
| Domain lookup succeeds, but application access fails | Routing, firewall, TLS, or application problem |
| Only one domain fails | Domain record, authoritative DNS, or domain-specific filtering |
| All domain lookups fail | Local resolver, DNS server, or network problem |
| Internal hostnames fail but public domains work | Internal DNS or search-domain problem |
| Public domains work but internal hostnames fail | Internal DNS configuration or VPN issue |

A successful connection to an IP address does not always guarantee that a hostname-based application will work. HTTPS certificates, virtual hosting, and application routing depend on the hostname.

# 🗁 Step 2: Inspect DNS Configuration

Verify which DNS servers the device is using.

**Windows**

Display complete network configuration:

```powershell
ipconfig /all
```

Inspect DNS server addresses:

```powershell
Get-DnsClientServerAddress
```

Inspect DNS client settings:

```powershell
Get-DnsClient
```

Inspect the active network configuration:

```powershell
Get-NetIPConfiguration
```

**Linux**

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

On systemd-resolved systems:

```bash
resolvectl status
```

Inspect active NetworkManager connections:

```bash
nmcli connection show --active
```

Display DNS information for active connections:

```bash
nmcli device show | grep -i DNS
```

**macOS**

Inspect DNS configuration:

```bash
scutil --dns
```

Display configured DNS servers:

```bash
networksetup -getdnsservers Wi-Fi
```

For Ethernet, identify the configured network service and replace `Wi-Fi` with its actual name.

Verify that:

* DNS server addresses are correct.
* DNS servers are reachable.
* The device uses the intended network interface.
* VPN DNS settings are appropriate.
* Internal DNS servers are configured when required.
* No obsolete DNS addresses remain configured.

# 🗁 Step 3: Test DNS Resolution Using nslookup

`nslookup` is a command-line utility for querying DNS servers.

Perform a basic lookup:

```bash
nslookup example.com
```

Example output:

```text
Server:     192.168.1.1
Address:    192.168.1.1#53

Non-authoritative answer:
Name:       example.com
Address:    93.184.216.34
```

The output identifies:

* DNS server used for the query.
* Resolved hostname.
* Returned address.
* Whether the response is authoritative or non-authoritative.

Query a specific DNS server:

```bash
nslookup example.com 8.8.8.8
```

Query an IPv4 record:

```bash
nslookup -type=A example.com
```

Query an IPv6 record:

```bash
nslookup -type=AAAA example.com
```

Query MX records:

```bash
nslookup -type=MX example.com
```

Query TXT records:

```bash
nslookup -type=TXT example.com
```

If the default resolver fails but a permitted alternative resolver succeeds, investigate the configured DNS server and its forwarding or upstream connectivity.

# 🗁 Step 4: Use dig for Detailed DNS Diagnostics

`dig` provides detailed DNS query and response information.

It is available on most Linux systems and macOS installations with appropriate DNS utilities. On Ubuntu, install it through the `dnsutils` package if necessary:

```bash
sudo apt update
sudo apt install dnsutils
```

Perform a basic lookup:

```bash
dig example.com
```

Return only the answer section:

```bash
dig +short example.com
```

Query a specific resolver:

```bash
dig @8.8.8.8 example.com
```

Query an IPv4 record:

```bash
dig example.com A
```

Query an IPv6 record:

```bash
dig example.com AAAA
```

Query MX records:

```bash
dig example.com MX
```

Query TXT records:

```bash
dig example.com TXT
```

Query NS records:

```bash
dig example.com NS
```

Query the SOA record:

```bash
dig example.com SOA
```

Query using TCP:

```bash
dig +tcp example.com
```

Display the complete DNS trace:

```bash
dig +trace example.com
```

The trace helps identify which stage of the DNS hierarchy is failing.

# 🗁 Step 5: Interpret DNS Response Codes

A DNS response contains a status code indicating the outcome of the query.

Use:

```bash
dig example.com
```

Inspect the `status` field.

Common responses:

**NOERROR**

The DNS query completed successfully.

This does not necessarily mean the requested record exists. Inspect the answer section.

**NXDOMAIN**

The responding DNS server reports that the requested domain name does not exist.

Possible causes:

* Typographical error.
* Incorrect domain.
* Missing DNS record.
* Incorrect authoritative zone.
* Stale negative DNS cache.

**SERVFAIL**

The resolver could not successfully complete the query.

Possible causes:

* Authoritative DNS server failure.
* DNSSEC validation failure.
* Broken delegation.
* DNS forwarding problem.
* Resolver configuration issue.

**REFUSED**

The DNS server refuses to process the request.

Possible causes:

* Access control policy.
* Query restrictions.
* Resolver configuration.
* Network security policy.

**TIMEOUT**

The client did not receive a usable DNS response within the expected time.

Possible causes:

* DNS server unavailable.
* Network connectivity failure.
* Firewall blocking DNS traffic.
* Incorrect routing.
* Packet loss.

# 🗁 Step 6: Check DNS Server Availability

Verify that the configured DNS server is reachable.

For example:

```bash
ping -c 4 192.168.1.1
```

Replace the address with the actual DNS server address.

A DNS server may be reachable through IP connectivity while its DNS service is unavailable.

Test DNS over UDP using `dig`:

```bash
dig @192.168.1.1 example.com
```

Test DNS over TCP:

```bash
dig +tcp @192.168.1.1 example.com
```

Test whether TCP port 53 is reachable:

```bash
nc -vz 192.168.1.1 53
```

On Windows:

```powershell
Test-NetConnection 192.168.1.1 -Port 53
```

Important considerations:

* Traditional DNS primarily uses UDP port 53.
* TCP port 53 is also required for certain DNS operations and larger responses.
* A successful TCP port test does not prove UDP DNS connectivity.
* A failed ping does not prove that the DNS service is unavailable.

If the resolver is unavailable, investigate its service status, network interface, firewall rules, and upstream DNS configuration.

# 🗁 Step 7: Flush the DNS Cache

Operating systems and applications may cache DNS responses to reduce lookup time.

An outdated or incorrect cached response can cause resolution problems.

**Windows**

Display cached DNS entries:

```powershell
ipconfig /displaydns
```

Flush the DNS resolver cache:

```powershell
ipconfig /flushdns
```

**Linux with systemd-resolved**

Flush cached DNS entries:

```bash
sudo resolvectl flush-caches
```

Inspect resolver statistics:

```bash
resolvectl statistics
```

Restart systemd-resolved only when necessary:

```bash
sudo systemctl restart systemd-resolved
```

**Linux with dnsmasq**

Restart the service if it is responsible for local DNS caching:

```bash
sudo systemctl restart dnsmasq
```

**macOS**

Flush the DNS cache:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

After clearing the cache, repeat the original DNS lookup.

Browser DNS caches may be separate from the operating system cache. If only one browser is affected, inspect its internal DNS configuration and cache.

# 🗁 Step 8: Inspect the Hosts File

The hosts file allows local hostname-to-IP mappings without querying DNS.

An incorrect entry can override normal DNS resolution.

**Windows**

Location:

```text
C:\Windows\System32\drivers\etc\hosts
```

Open with administrator privileges:

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

**Linux and macOS**

Location:

```text
/etc/hosts
```

Inspect:

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
192.168.1.50 internal-server.local
```

Check for:

* Incorrect IP addresses.
* Duplicate hostname entries.
* Obsolete development mappings.
* Unexpected domain redirection.
* Entries added by applications or configuration tools.

Remove or correct only entries that are confirmed to be incorrect.

Do not delete legitimate system entries.

# 🗁 Step 9: Compare Different DNS Resolvers

A DNS problem may be limited to one resolver.

Query the configured DNS server:

```bash
dig @192.168.1.1 example.com
```

Query another approved resolver:

```bash
dig @8.8.8.8 example.com
```

Compare:

* Response status.
* Answer records.
* Returned IP addresses.
* TTL values.
* Query time.
* Authority section.
* Additional section.

Example:

```text
Configured Resolver: 192.168.1.1
Result: SERVFAIL

Alternative Resolver: 8.8.8.8
Result: NOERROR
```

This suggests that the configured resolver may have a problem, although differences in filtering, DNS views, or network policies should also be considered.

Common public DNS resolver addresses include:

| Provider | IPv4 Primary | IPv4 Secondary |
|---|---|---|
| Google Public DNS | `8.8.8.8` | `8.8.4.4` |
| Cloudflare DNS | `1.1.1.1` | `1.0.0.1` |
| Quad9 | `9.9.9.9` | `149.112.112.112` |

Use alternative resolvers only when allowed by organizational policy.

Corporate networks may require internal DNS servers to resolve private hostnames and enforce security policies.

# 🗁 Step 10: Inspect DNS Service Status on Linux

Linux systems may use different DNS resolver services.

Identify the active resolver architecture before making changes.

**systemd-resolved**

Check service status:

```bash
systemctl status systemd-resolved
```

Inspect resolver configuration:

```bash
resolvectl status
```

Restart the service if it is malfunctioning:

```bash
sudo systemctl restart systemd-resolved
```

**dnsmasq**

Check service status:

```bash
systemctl status dnsmasq
```

Inspect recent logs:

```bash
journalctl -u dnsmasq -n 100 --no-pager
```

**BIND**

Check the named service:

```bash
systemctl status named
```

On Ubuntu and Debian systems, the service may be named `bind9`:

```bash
systemctl status bind9
```

Validate BIND configuration:

```bash
sudo named-checkconf
```

Inspect service logs:

```bash
journalctl -u named -n 100 --no-pager
```

The correct service depends on the distribution and DNS architecture.

# 🗁 Step 11: Inspect DNS Service Status on Windows

Windows DNS Client service supports DNS resolution and caching.

Check the service:

```powershell
Get-Service -Name Dnscache
```

Inspect DNS client configuration:

```powershell
Get-DnsClient
```

Check configured DNS servers:

```powershell
Get-DnsClientServerAddress
```

Inspect the DNS Client event log:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-DNS-Client/Operational" -MaxEvents 50
```

If Windows Server is providing DNS services, inspect the DNS Server service:

```powershell
Get-Service -Name DNS
```

Check DNS server event logs and zone configuration.

For Active Directory environments, DNS is particularly important because domain controllers rely on DNS records for service discovery and authentication-related operations.

# 🗁 Step 12: Check DNS Records on the Authoritative Server

If a domain cannot be resolved correctly, inspect its authoritative DNS records.

Find the authoritative name servers:

```bash
dig example.com NS
```

Query a specific authoritative server:

```bash
dig @ns1.example.net example.com A
```

Check the SOA record:

```bash
dig @ns1.example.net example.com SOA
```

Inspect the DNS delegation chain:

```bash
dig +trace example.com
```

Verify:

* The domain is registered and active.
* Authoritative name servers are correctly configured.
* Required A and AAAA records exist.
* CNAME records point to valid destinations.
* MX records identify the intended mail servers.
* DNS zone configuration is correct.
* Name server delegation is valid.
* DNS changes have been published successfully.

A missing or incorrect record must be corrected at the appropriate DNS management provider.

# 🗁 Step 13: Check DNS Propagation and TTL

DNS records are cached by recursive resolvers according to their Time To Live (TTL).

A DNS change may not appear immediately everywhere.

Inspect a record's TTL:

```bash
dig example.com A
```

Example:

```text
example.com. 300 IN A 93.184.216.34
```

Here, `300` represents a TTL of 300 seconds.

A lower TTL generally allows cached records to expire sooner, while a higher TTL can reduce repeated DNS queries.

When DNS records change:

* Check the authoritative DNS response.
* Compare results from multiple recursive resolvers.
* Inspect TTL values.
* Consider negative caching.
* Allow existing cached responses to expire.
* Verify that all authoritative name servers serve the expected records.

DNS propagation is not a single centralized process. Different recursive resolvers may return different cached results until their respective cache entries expire.

# 🗁 Step 14: Check DNSSEC Validation

DNSSEC adds cryptographic validation to DNS responses.

A DNSSEC validation failure can cause resolvers to return `SERVFAIL`, even when the domain's records appear correct.

Check the DNSSEC-related response:

```bash
dig example.com +dnssec
```

Test validation behavior:

```bash
delv example.com
```

`delv` is available with BIND DNS utilities.

Investigate:

* Incorrect DS records at the parent zone.
* Expired or incorrect DNSKEY records.
* Invalid RRSIG signatures.
* Incorrect signing configuration.
* Mismatched DNSSEC key information.
* Incorrect system time affecting validation.
* Resolver validation configuration.

For a domain administrator, inspect the DNSSEC configuration at both the registrar and authoritative DNS provider.

Do not disable DNSSEC validation as a routine fix. Identify and correct the signing or delegation problem.

# 🗁 Step 15: Check Internal DNS and Split-Horizon DNS

Organizations often use internal DNS servers to resolve private hostnames.

For example:

```text
Internal Hostname: app.company.local
Internal Address:  192.168.10.50
```

A public DNS resolver may not know about this private hostname.

Split-horizon DNS allows the same domain name to return different answers depending on the requesting network or DNS view.

Example:

| Client Location | DNS Answer |
|---|---|
| Internal office network | `192.168.10.50` |
| External public network | `203.0.113.50` |

If internal services cannot be resolved, inspect:

* Internal DNS server configuration.
* DNS forwarders.
* Conditional forwarders.
* DNS search domains.
* VPN DNS configuration.
* Active Directory DNS zones.
* Client network location.
* DNS view or split-horizon policies.

On Linux, inspect search domains:

```bash
resolvectl status
```

On Windows:

```powershell
Get-DnsClientGlobalSetting
```

Verify that the device uses the appropriate internal resolver when connected to the office network or VPN.

# 🗁 Step 16: Check DNS Search Domains

A DNS search domain allows a client to resolve short hostnames using configured domain suffixes.

For example, a user requests:

```text
app01
```

The resolver may attempt:

```text
app01.company.local
```

Inspect DNS suffix configuration.

Windows:

```powershell
Get-DnsClientGlobalSetting
```

Linux:

```bash
resolvectl status
```

Inspect `/etc/resolv.conf` when applicable:

```bash
cat /etc/resolv.conf
```

Look for search-domain configuration such as:

```text
search company.local
```

Incorrect search domains may cause internal hostnames to resolve incorrectly or not resolve at all.

# 🗁 Step 17: Inspect Firewall and Network Filtering

DNS traffic may be blocked by host firewalls, network firewalls, routers, or security gateways.

Traditional DNS uses:

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Most standard DNS queries |
| TCP | 53 | DNS over TCP, including large responses and zone transfers |

Check whether DNS requests can reach the configured resolver.

Linux:

```bash
sudo tcpdump -i any 'port 53'
```

Inspect UFW:

```bash
sudo ufw status verbose
```

Inspect nftables:

```bash
sudo nft list ruleset
```

Windows:

```powershell
Get-NetFirewallProfile
```

Inspect enabled firewall rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Investigate:

* Outbound DNS restrictions.
* Inbound DNS restrictions on DNS servers.
* UDP filtering.
* TCP filtering.
* DNS proxy configuration.
* DNS security policies.
* Network ACLs.
* VPN traffic restrictions.

Do not open DNS access broadly without understanding the network's security requirements.

# 🗁 Step 18: Check Encrypted DNS Configuration

Some applications and operating systems use encrypted DNS instead of traditional DNS.

Common technologies include:

* DNS over HTTPS (DoH).
* DNS over TLS (DoT).

These can use different network paths and resolver configurations from traditional DNS.

DNS over HTTPS commonly uses TCP port 443.

DNS over TLS commonly uses TCP port 853.

Inspect:

* Browser secure DNS settings.
* Operating system encrypted DNS settings.
* Enterprise DNS policies.
* VPN DNS configuration.
* Firewall restrictions.
* Configured encrypted DNS providers.

A browser may successfully resolve domains through DoH while command-line tools use the operating system resolver, or the reverse.

This can produce different results between browsers, applications, and terminal commands.

For consistent troubleshooting, identify which resolver each application actually uses.

# 🗁 Step 19: Inspect Browser DNS Settings

If DNS resolution fails only in a browser, inspect browser-specific configuration.

Check:

* Secure DNS settings.
* Browser DNS cache.
* Proxy configuration.
* Browser extensions.
* VPN extensions.
* Hostname redirection.
* Browser-specific security policies.

For Chromium-based browsers, the internal DNS diagnostic page may be available at:

```text
chrome://net-internals/#dns
```

Use the available DNS cache controls where supported.

Also test the hostname from a terminal:

```bash
nslookup example.com
```

If terminal resolution succeeds but the browser fails, investigate browser-specific DNS, proxy, security, and connection settings rather than changing system-wide DNS configuration immediately.

# 🗁 Step 20: Check DNS Problems in Docker Containers

Containers may use DNS configuration inherited from the Docker environment.

A host may resolve a domain successfully while a container cannot.

Inspect container DNS configuration:

```bash
docker exec -it my-container cat /etc/resolv.conf
```

Test resolution inside the container:

```bash
docker exec -it my-container getent hosts example.com
```

If the container has `nslookup` installed:

```bash
docker exec -it my-container nslookup example.com
```

Inspect Docker daemon DNS settings and network configuration.

Check:

* Docker embedded DNS.
* Container network connectivity.
* Host DNS configuration.
* Custom DNS server addresses.
* Container network mode.
* Firewall rules.
* Upstream resolver availability.

For Docker Compose, DNS configuration can be specified at the service level:

```yaml
services:
  app:
    image: nginx:latest
    dns:
      - 1.1.1.1
      - 8.8.8.8
```

Use only DNS servers appropriate for the environment. Internal containers may require private DNS resolvers to access internal service names.

# 🗁 Step 21: Check DNS Problems in Kubernetes

Kubernetes uses cluster DNS to resolve service names and other DNS records.

A DNS failure can prevent pods from accessing:

* Kubernetes Services.
* Other pods through configured DNS names.
* External domains.
* Internal infrastructure services.

Check CoreDNS pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Inspect the CoreDNS service:

```bash
kubectl get service -n kube-system kube-dns
```

Inspect CoreDNS logs:

```bash
kubectl logs -n kube-system -l k8s-app=kube-dns
```

Inspect pod DNS configuration:

```bash
kubectl exec -it my-pod -- cat /etc/resolv.conf
```

Test DNS resolution inside a pod:

```bash
kubectl exec -it my-pod -- nslookup kubernetes.default
```

Inspect the pod's DNS policy:

```bash
kubectl get pod my-pod -o yaml
```

Investigate:

* CoreDNS availability.
* CoreDNS configuration.
* Kubernetes DNS Service IP.
* Pod DNS policy.
* Network policies.
* Node-level network connectivity.
* Upstream DNS forwarding.
* Cluster domain configuration.

A successful DNS lookup on the node does not guarantee that DNS works inside Kubernetes pods.

# 🗁 Step 22: Analyze DNS Traffic with tcpdump

Packet capture can identify whether DNS requests leave the client and whether responses return.

Capture DNS traffic:

```bash
sudo tcpdump -i any -nn port 53
```

Capture only UDP DNS traffic:

```bash
sudo tcpdump -i any -nn udp port 53
```

Capture only TCP DNS traffic:

```bash
sudo tcpdump -i any -nn tcp port 53
```

Capture traffic to a specific DNS server:

```bash
sudo tcpdump -i any -nn host 192.168.1.1 and port 53
```

Save the capture:

```bash
sudo tcpdump -i any -w dns-capture.pcap port 53
```

Inspect the capture in Wireshark.

Look for:

* DNS queries without responses.
* Repeated query retransmissions.
* `NXDOMAIN` responses.
* `SERVFAIL` responses.
* `REFUSED` responses.
* Unexpected DNS server addresses.
* Truncated DNS responses.
* TCP fallback behavior.
* Incorrect query names.

Typical diagnostic interpretations:

| Packet Observation | Possible Cause |
|---|---|
| No DNS request leaves the client | Local resolver or application configuration |
| Request leaves but no response returns | Network filtering, routing, or server failure |
| Server responds with NXDOMAIN | Name does not exist in the responding DNS view |
| Server responds with SERVFAIL | Resolver or authoritative lookup failure |
| Response arrives with incorrect records | DNS zone, cache, or DNS view problem |
| UDP query fails but TCP succeeds | UDP filtering or transport-specific issue |

Packet analysis helps distinguish client-side, network-side, and server-side failures.

# 🗁 Step 23: Verify DNS Resolution After Correction

After applying the corrective action, repeat the original lookup.

Basic lookup:

```bash
dig example.com
```

Test the configured resolver:

```bash
dig @192.168.1.1 example.com
```

Test IPv4 resolution:

```bash
dig example.com A
```

Test IPv6 resolution:

```bash
dig example.com AAAA
```

Test application connectivity:

```bash
curl -I --connect-timeout 10 https://example.com
```

On Windows:

```powershell
nslookup example.com
Test-NetConnection example.com -Port 443
```

Confirm that:

* The correct resolver is being used.
* The expected DNS records are returned.
* The response status is appropriate.
* Internal and external names resolve as expected.
* Applications can connect using hostnames.
* DNS queries work after reconnecting or restarting the affected service.
* No recurring resolver errors appear in system logs.

# 🗁 Common DNS Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| All domains fail to resolve | DNS server unavailable | Check resolver connectivity and service status |
| One domain returns NXDOMAIN | Incorrect or missing record | Verify domain spelling and authoritative records |
| DNS requests time out | Firewall, routing, or server problem | Inspect DNS traffic and network policies |
| External names work but internal names fail | Internal DNS unavailable | Verify internal resolver and VPN configuration |
| Internal names work but public names fail | Forwarding or upstream resolver issue | Inspect DNS forwarders |
| Old IP address returned | Cached DNS record | Check TTL and clear relevant caches |
| SERVFAIL returned | DNSSEC or authoritative lookup failure | Inspect resolver and DNSSEC configuration |
| Only browser resolution fails | Browser secure DNS or cache | Inspect browser DNS settings |
| Containers cannot resolve names | Container DNS configuration | Inspect Docker DNS and container networking |
| Kubernetes services cannot resolve | CoreDNS or cluster DNS problem | Inspect CoreDNS and pod DNS configuration |
| MX records missing | Incorrect mail DNS configuration | Correct authoritative MX records |
| Different resolvers return different answers | Caching, DNS views, or inconsistent authoritative servers | Compare TTLs and authoritative responses |
| DNS works over TCP but not UDP | UDP filtering or transport issue | Inspect firewall and network policies |
| DNS changes are not visible everywhere | Cached records or delegation issue | Inspect authoritative records and TTL |

# 🗁 Prevention and Best Practices

**DNS infrastructure**

* Use reliable recursive DNS resolvers.
* Maintain redundant DNS servers.
* Monitor DNS service availability.
* Maintain accurate authoritative records.
* Back up DNS zone configurations.
* Monitor DNS query failures.
* Validate zone changes before deployment.

**Client configuration**

* Use the correct DNS servers.
* Avoid unnecessary static DNS configuration.
* Maintain correct DNS search domains.
* Keep VPN DNS settings consistent.
* Remove obsolete DNS configuration.
* Monitor resolver service health.

**Security**

* Restrict access to DNS infrastructure appropriately.
* Monitor suspicious DNS queries.
* Use DNSSEC validation where supported and required.
* Protect authoritative DNS administration.
* Apply appropriate DNS filtering policies.
* Monitor unexpected DNS configuration changes.

**Operational practices**

* Document DNS server addresses.
* Record internal DNS zones.
* Monitor TTL values before planned migrations.
* Verify DNS changes from multiple resolvers.
* Maintain clear ownership of DNS records.
* Test application connectivity after DNS changes.
* Document recurring resolution failures and their root causes.

# 🗁 Troubleshooting Checklist

Use this checklist when a hostname cannot be resolved.

* [ ] Confirm the exact hostname and record type.
* [ ] Determine whether the problem affects one domain or all domains.
* [ ] Compare browser and terminal behavior.
* [ ] Inspect DNS server configuration.
* [ ] Check network interface and connectivity.
* [ ] Test DNS resolution with `nslookup`.
* [ ] Perform detailed queries with `dig`.
* [ ] Inspect DNS response codes.
* [ ] Test the configured DNS server directly.
* [ ] Compare results with another approved resolver.
* [ ] Check DNS cache.
* [ ] Inspect the hosts file.
* [ ] Verify DNS service status.
* [ ] Check authoritative DNS records.
* [ ] Inspect DNS delegation and TTL.
* [ ] Check DNSSEC validation where applicable.
* [ ] Verify internal DNS and split-horizon configuration.
* [ ] Inspect DNS search domains.
* [ ] Review firewall and network filtering.
* [ ] Check encrypted DNS settings.
* [ ] Inspect container or Kubernetes DNS if applicable.
* [ ] Capture DNS packets when necessary.
* [ ] Apply the appropriate corrective action.
* [ ] Repeat DNS and application connectivity tests.
* [ ] Document the root cause and resolution.

# 🗁 Summary

DNS resolution failure occurs when a device or application cannot obtain the required DNS information for a hostname.

The problem may originate from incorrect client configuration, unavailable DNS servers, stale caches, missing records, DNSSEC validation, broken delegation, firewall restrictions, or internal DNS configuration.

Start by confirming the affected hostname and identifying whether the failure is isolated or widespread. Inspect the configured resolver, query the domain using `nslookup` and `dig`, compare responses from approved DNS servers, and examine the authoritative DNS records when necessary.

For complex environments, investigate DNS forwarding, split-horizon DNS, encrypted DNS, Docker, Kubernetes, and packet-level traffic.

After correcting the underlying problem, verify that DNS records resolve correctly and that applications can successfully connect using their intended hostnames.

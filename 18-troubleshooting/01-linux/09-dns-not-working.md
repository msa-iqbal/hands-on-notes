# Linux DNS Not Working

The Domain Name System (DNS) translates human-readable domain names into IP addresses. Linux systems rely on DNS to access websites, connect to remote servers, resolve internal hostnames, and communicate with network services.

For example, when an application connects to `example.com`, DNS resolves the hostname into an IP address before the application establishes its connection.

DNS failures can occur even when the network connection itself is working correctly. A system may successfully reach public IP addresses but fail to access websites using domain names.

This guide explains how to diagnose, troubleshoot, and resolve DNS problems on Linux systems.

# 🗁 Common Symptoms

* Websites cannot be accessed using domain names.
* Internet connectivity works through IP addresses but not hostnames.
* Applications report temporary name-resolution failures.
* `ping` reports `Name or service not known`.
* `curl` reports that the hostname could not be resolved.
* DNS queries time out.
* Internal network hostnames cannot be resolved.
* DNS resolution works intermittently.
* Different applications resolve the same hostname differently.
* DNS stops working after changing network settings.
* DNS resolution fails after connecting to a VPN.
* `/etc/resolv.conf` contains incorrect or unexpected nameservers.

# 🗁 Understanding DNS Resolution in Linux

A typical Linux DNS resolution process involves several components:

1. Application requests resolution of a hostname.
2. The system name-service switch configuration determines the lookup sources.
3. The resolver library checks configured sources, including DNS.
4. The configured DNS resolver receives the query.
5. The resolver obtains the requested record or returns an error.
6. The application receives the resolved address.

Linux systems may use different DNS management components:

| Component | Purpose |
|---|---|
| `/etc/resolv.conf` | Traditional resolver configuration file |
| `/etc/nsswitch.conf` | Controls name-service lookup order |
| `systemd-resolved` | Local DNS stub resolver and DNS management service |
| NetworkManager | Manages DNS settings for network connections |
| `systemd-networkd` | Manages network interfaces and DNS settings |
| `dnsmasq` | DNS forwarding and caching service |
| `unbound` | Recursive DNS resolver |
| `glibc` resolver | Provides DNS lookup functionality to many applications |

The active configuration depends on the Linux distribution and network-management setup.

# 🗁 DNS Resolution Workflow

```mermaid
flowchart TD
    A["Application requests hostname"] --> B["System resolver"]
    B --> C["Check /etc/nsswitch.conf"]
    C --> D["Check local sources"]
    D --> E{"Hostname resolved locally?"}
    E -->|Yes| F["Return IP address"]
    E -->|No| G["Query configured DNS resolver"]
    G --> H{"DNS response received?"}
    H -->|No| I["Check DNS server and network"]
    H -->|Yes| J{"Valid DNS record?"}
    J -->|Yes| F
    J -->|No| K["Inspect DNS record and response"]
```

# 🗁 Step 1: Confirm Basic Network Connectivity

Before troubleshooting DNS, verify that the system has working IP connectivity.

Check network interfaces:

```bash
ip -br addr
```

Check the routing table:

```bash
ip route
```

Test the default gateway:

```bash
ping -c 4 192.168.1.1
```

Replace the example gateway with the actual gateway address.

Test external IP connectivity:

```bash
ping -c 4 1.1.1.1
```

Test HTTPS connectivity using a known hostname:

```bash
curl -I --connect-timeout 10 https://example.com
```

Interpretation:

| Result | Possible cause |
|---|---|
| Gateway unreachable | Local network problem |
| Gateway reachable, external IP unreachable | Routing or upstream connectivity problem |
| External IP reachable, hostname resolution fails | DNS problem |
| DNS resolves but HTTPS fails | Firewall, routing, TLS, proxy, or application problem |

A failed ping does not necessarily mean a destination is unavailable because ICMP traffic may be filtered.

# 🗁 Step 2: Test DNS Resolution

Use `getent` to test hostname resolution through the system's configured name-service sources.

```bash
getent hosts example.com
```

For IPv4 resolution:

```bash
getent ahostsv4 example.com
```

For IPv6 resolution:

```bash
getent ahostsv6 example.com
```

A successful lookup may return output similar to:

```text
93.184.216.34 STREAM example.com
93.184.216.34 DGRAM
93.184.216.34 RAW
```

The returned IP address may differ depending on DNS records, geographic location, CDN configuration, and resolver behavior.

If the command returns no result, continue investigating the resolver configuration and DNS server.

# 🗁 Step 3: Inspect `/etc/resolv.conf`

The `/etc/resolv.conf` file contains resolver configuration used by many Linux applications.

Display its contents:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 127.0.0.53
options edns0 trust-ad
search example.local
```

The address `127.0.0.53` commonly represents the local DNS stub listener provided by `systemd-resolved`.

Another configuration might contain public DNS servers:

```text
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Check whether the file is a symbolic link:

```bash
ls -l /etc/resolv.conf
```

Inspect its actual target:

```bash
readlink -f /etc/resolv.conf
```

Check file permissions:

```bash
stat /etc/resolv.conf
```

Important considerations:

* NetworkManager may generate resolver configuration.
* `systemd-resolved` may manage the file through a symbolic link.
* DHCP clients may update DNS settings automatically.
* VPN software may replace DNS configuration.
* Manually editing a generated file may cause changes to disappear after reconnecting or rebooting.

Identify which service manages DNS before modifying the file.

# 🗁 Step 4: Check `systemd-resolved`

Many Ubuntu and other systemd-based Linux installations use `systemd-resolved`.

Check service status:

```bash
systemctl status systemd-resolved
```

Check whether the service is active:

```bash
systemctl is-active systemd-resolved
```

Inspect DNS configuration:

```bash
resolvectl status
```

Display DNS servers and search domains:

```bash
resolvectl dns
resolvectl domain
```

Check the DNS configuration for a particular interface:

```bash
resolvectl status enp3s0
```

Replace `enp3s0` with the actual network interface.

Test resolution through `systemd-resolved`:

```bash
resolvectl query example.com
```

If the service is inactive when the system is configured to use it, inspect its logs:

```bash
journalctl -u systemd-resolved -b
```

Restart the resolver:

```bash
sudo systemctl restart systemd-resolved
```

Check its status again:

```bash
systemctl status systemd-resolved
```

Restarting the service may temporarily interrupt DNS resolution.

# 🗁 Step 5: Check Configured DNS Servers

Inspect the DNS servers currently configured for the system:

```bash
resolvectl status
```

For NetworkManager-managed systems:

```bash
nmcli device show
```

Display DNS information for a specific interface:

```bash
nmcli device show enp3s0 | grep -i dns
```

Inspect active connection profiles:

```bash
nmcli connection show --active
```

Display the DNS configuration stored in a connection profile:

```bash
nmcli connection show "Wired connection 1" | grep -i dns
```

Check whether the DNS server addresses are:

* Correct for the local network.
* Reachable from the system.
* Allowed by the firewall.
* Accessible through the active VPN or routing configuration.
* Appropriate for internal domain resolution.

A DNS server may be reachable through one interface but unavailable through another because of routing, firewall, or VPN policies.

# 🗁 Step 6: Query DNS Servers Directly

Use `dig` to test DNS servers independently of the system's normal resolver configuration.

Install DNS utilities on Ubuntu:

```bash
sudo apt update
sudo apt install dnsutils
```

Query a hostname using the default DNS server:

```bash
dig example.com
```

Query Cloudflare DNS directly:

```bash
dig @1.1.1.1 example.com
```

Query Google Public DNS:

```bash
dig @8.8.8.8 example.com
```

Request only the answer section:

```bash
dig +short example.com
```

Request an IPv4 record:

```bash
dig example.com A
```

Request an IPv6 record:

```bash
dig example.com AAAA
```

Request mail-exchange records:

```bash
dig example.com MX
```

Request name-server records:

```bash
dig example.com NS
```

Request the start-of-authority record:

```bash
dig example.com SOA
```

Inspect the response status:

```bash
dig example.com
```

Common DNS response codes:

| Response code | Meaning |
|---|---|
| `NOERROR` | Query completed successfully |
| `NXDOMAIN` | Requested domain name does not exist |
| `SERVFAIL` | DNS server could not complete the query |
| `REFUSED` | DNS server refused the query |
| `FORMERR` | DNS query format error |
| `NOTIMP` | Requested operation is not implemented |

If a direct DNS query succeeds but normal system resolution fails, investigate the local resolver configuration, NSS configuration, or resolver service.

If direct queries also fail, investigate DNS server availability, network reachability, firewall rules, and routing.

# 🗁 Step 7: Check DNS Port Connectivity

Traditional DNS primarily uses:

* UDP port 53 for ordinary DNS queries.
* TCP port 53 for larger responses, fallback, and other DNS operations.

Test whether a DNS server responds over UDP:

```bash
dig @1.1.1.1 example.com
```

Test DNS over TCP:

```bash
dig +tcp @1.1.1.1 example.com
```

Check TCP port 53 connectivity:

```bash
nc -vz -w 5 1.1.1.1 53
```

Install Netcat if necessary:

```bash
sudo apt install netcat-openbsd
```

A successful TCP connection does not prove that UDP DNS traffic is working. Likewise, a failed TCP connection does not necessarily mean ordinary UDP DNS queries are unavailable.

Check firewall rules if DNS traffic is blocked.

# 🗁 Step 8: Restart DNS Services and Flush Caches

Cached DNS records can sometimes cause resolution problems after DNS changes.

For systems using `systemd-resolved`, flush the cache:

```bash
sudo resolvectl flush-caches
```

Inspect cache statistics:

```bash
resolvectl statistics
```

Restart the resolver:

```bash
sudo systemctl restart systemd-resolved
```

If NetworkManager manages the network connection, restart it only when necessary:

```bash
sudo systemctl restart NetworkManager
```

Check service status:

```bash
systemctl status systemd-resolved
systemctl status NetworkManager
```

Not every Linux system runs a local DNS caching service. Do not assume that flushing the `systemd-resolved` cache affects every DNS cache on the system.

# 🗁 Step 9: Configure DNS with NetworkManager

NetworkManager can configure DNS servers for individual network connections.

Display available connection profiles:

```bash
nmcli connection show
```

Inspect the active profile:

```bash
nmcli connection show "Wired connection 1"
```

Configure custom DNS servers:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Prevent automatically received IPv4 DNS servers from being used:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns yes
```

Apply the connection configuration:

```bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

Verify the effective DNS configuration:

```bash
resolvectl status
```

For IPv6 DNS configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv6.dns "2606:4700:4700::1111 2001:4860:4860::8888"
```

Reapply the connection and verify the resulting configuration.

To restore automatic IPv4 DNS configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns no
```

Remove manually configured IPv4 DNS servers:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns ""
```

Connection-profile changes persist across reboots and reconnections.

# 🗁 Step 10: Configure DNS with Netplan

Ubuntu installations using Netplan can configure DNS through YAML network configuration files.

List Netplan configuration files:

```bash
ls -l /etc/netplan/
```

Inspect the configuration:

```bash
sudo cat /etc/netplan/*.yaml
```

Example DHCP configuration with custom DNS servers:

```yaml
network:
  version: 2
  ethernets:
    enp3s0:
      dhcp4: true
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

Example static IP configuration:

```yaml
network:
  version: 2
  ethernets:
    enp3s0:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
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

Replace the example interface, IP address, gateway, DNS servers, and search domain with the actual network configuration.

Validate the configuration:

```bash
sudo netplan generate
```

Apply the configuration:

```bash
sudo netplan apply
```

For remote systems, consider using:

```bash
sudo netplan try
```

This provides an opportunity to confirm the new configuration before it is permanently accepted.

Verify DNS:

```bash
resolvectl status
getent hosts example.com
```

# 🗁 Step 11: Check `/etc/nsswitch.conf`

The Name Service Switch configuration determines how Linux resolves different types of information.

Inspect the hosts configuration:

```bash
grep '^hosts:' /etc/nsswitch.conf
```

A common configuration is:

```text
hosts: files mdns4_minimal [NOTFOUND=return] dns
```

This configuration determines the order in which local files, multicast DNS, and DNS are consulted.

The `files` source typically refers to `/etc/hosts`.

Inspect the complete configuration:

```bash
cat /etc/nsswitch.conf
```

If the DNS source is missing or the lookup order is incorrect, hostname resolution may fail even when a DNS server is reachable.

Do not replace the entire `hosts` line blindly. Preserve distribution-specific sources such as `myhostname`, `resolve`, or multicast DNS when they are required.

# 🗁 Step 12: Check the `/etc/hosts` File

The `/etc/hosts` file provides static hostname-to-IP mappings.

Display its contents:

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
127.0.1.1 ubuntu-desktop
192.168.1.20 fileserver.example.local fileserver
```

A stale or incorrect entry can override DNS resolution for a hostname.

Search for a specific hostname:

```bash
grep -n 'example.com' /etc/hosts
```

Edit the file:

```bash
sudo nano /etc/hosts
```

Remove or correct only the problematic entry.

Test resolution:

```bash
getent hosts example.com
```

Remember that `/etc/hosts` is a local static mapping. It does not correct DNS records on a DNS server.

# 🗁 Step 13: Troubleshoot VPN-Related DNS Problems

VPN software may install its own DNS servers and search domains.

This is common in corporate environments where internal hostnames must resolve through company DNS servers.

Inspect the resolver configuration:

```bash
resolvectl status
```

Inspect active network connections:

```bash
nmcli connection show --active
```

Inspect DNS information for each interface:

```bash
resolvectl dns
resolvectl domain
```

Check whether the VPN connection provides:

* Internal DNS server addresses.
* Search domains.
* Routing rules for internal networks.
* Split-DNS configuration.

Test an internal hostname:

```bash
getent hosts fileserver.example.local
```

Query the corporate DNS server directly:

```bash
dig @192.168.10.10 fileserver.example.local
```

Replace the example DNS server with the actual corporate DNS address.

Common VPN-related problems include:

* VPN DNS server unavailable.
* Incorrect DNS priority.
* Missing search domains.
* Split-DNS routing errors.
* VPN disconnected while stale DNS configuration remains.
* Public DNS servers being used for internal hostnames.

Do not replace corporate DNS settings with public DNS servers without checking the organization's network requirements.

# 🗁 Step 14: Check DNS Search Domains

Search domains allow applications and resolver utilities to resolve short hostnames using configured domain suffixes.

Inspect the current configuration:

```bash
resolvectl status
```

Example:

```text
DNS Domain: example.local
```

A short hostname such as:

```text
fileserver
```

may be resolved as:

```text
fileserver.example.local
```

Test the fully qualified domain name:

```bash
getent hosts fileserver.example.local
```

Test the short hostname:

```bash
getent hosts fileserver
```

If the fully qualified hostname works but the short hostname does not, inspect the search-domain configuration.

With NetworkManager:

```bash
nmcli connection show "Wired connection 1" | grep -i domain
```

Configure a search domain:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.dns-search "example.local"
```

Reconnect the profile and verify the effective resolver configuration.

# 🗁 Step 15: Investigate DNSSEC Problems

DNSSEC provides cryptographic validation of DNS data.

A DNSSEC validation failure can cause a resolver to reject DNS responses even when the domain has DNS records.

Inspect the resolver configuration:

```bash
resolvectl status
```

Query a DNS server directly:

```bash
dig example.com
```

Inspect DNSSEC-related response information:

```bash
dig +dnssec example.com
```

Check the answer and authority sections for DNSSEC records such as:

* DNSKEY
* DS
* RRSIG
* NSEC
* NSEC3

Check resolver logs:

```bash
journalctl -u systemd-resolved -b
```

Potential causes include:

* Incorrect system time.
* Broken DNSSEC signatures.
* Incorrect DS records at the parent zone.
* DNSSEC validation failures at the recursive resolver.
* Misconfigured DNS forwarding.

Verify the system clock:

```bash
timedatectl status
```

Do not disable DNSSEC validation as a general solution. Identify the validation failure and correct the underlying issue.

# 🗁 Step 16: Inspect DNS Traffic with tcpdump

Packet capture can help determine whether DNS queries leave the system and whether responses return.

Install `tcpdump`:

```bash
sudo apt update
sudo apt install tcpdump
```

Capture DNS traffic on all interfaces:

```bash
sudo tcpdump -i any -n port 53
```

Capture DNS traffic on a specific interface:

```bash
sudo tcpdump -i enp3s0 -n port 53
```

Capture only DNS queries:

```bash
sudo tcpdump -i any -n 'udp dst port 53 or tcp dst port 53'
```

Capture DNS responses:

```bash
sudo tcpdump -i any -n 'udp src port 53 or tcp src port 53'
```

Save captured traffic:

```bash
sudo tcpdump -i any -n port 53 -w dns-troubleshooting.pcap
```

Stop the capture with `Ctrl+C`.

Open the capture in Wireshark:

```bash
wireshark dns-troubleshooting.pcap
```

Packet capture interpretation:

| Observation | Possible explanation |
|---|---|
| No DNS query appears | Application or local resolver issue |
| Query leaves but no response returns | DNS server, firewall, routing, or network issue |
| Query receives `NXDOMAIN` | Requested name does not exist |
| Query receives `SERVFAIL` | Resolver or upstream DNS failure |
| Repeated queries without response | Timeout or packet loss |
| Response arrives but application still fails | Local resolver, NSS, or application-specific issue |

DNS over HTTPS and DNS over TLS use encrypted transport, so ordinary port 53 packet captures will not reveal their DNS query contents.

# 🗁 Step 17: Check DNS over HTTPS and DNS over TLS

Some browsers and applications use encrypted DNS instead of the operating system's conventional DNS resolver.

Common protocols include:

| Protocol | Default port |
|---|---|
| Traditional DNS over UDP | 53 |
| Traditional DNS over TCP | 53 |
| DNS over TLS | 853 |
| DNS over HTTPS | 443 |
| DNS over QUIC | 853 |

A browser may successfully resolve hostnames while terminal applications fail, or the reverse, because they use different DNS resolution mechanisms.

Check:

* Browser secure DNS settings.
* VPN DNS configuration.
* Local DNS proxy configuration.
* Application-specific DNS settings.
* Firewall rules affecting encrypted DNS connections.

Test system resolver behavior separately from browser behavior:

```bash
getent hosts example.com
```

```bash
resolvectl query example.com
```

```bash
curl -I https://example.com
```

If only one application experiences DNS problems, investigate its resolver settings before changing the system-wide DNS configuration.

# 🗁 Step 18: Diagnose Local DNS Caching Services

Some Linux systems use additional DNS caching or forwarding services.

Common examples include:

* `dnsmasq`
* `unbound`
* BIND
* Local DNS proxies

Check listening DNS sockets:

```bash
sudo ss -lntup | grep ':53'
```

Check service status for a possible local DNS service:

```bash
systemctl status dnsmasq
systemctl status unbound
systemctl status named
```

A service that is not installed may return an error. This is not necessarily a problem.

Inspect logs for an installed service:

```bash
journalctl -u dnsmasq -b
```

```bash
journalctl -u unbound -b
```

```bash
journalctl -u named -b
```

Check whether the local resolver is listening on the expected address and port.

For example:

```bash
dig @127.0.0.1 example.com
```

If a local DNS forwarding service is configured but unavailable, applications may fail to resolve hostnames even though external DNS servers are reachable.

# 🗁 Step 19: Verify Time Synchronization

Incorrect system time can interfere with DNSSEC validation and secure connections.

Check system time:

```bash
timedatectl status
```

Check synchronization status:

```bash
timedatectl show -p NTPSynchronized
```

Enable system time synchronization if required:

```bash
sudo timedatectl set-ntp true
```

Check the time synchronization service:

```bash
systemctl status systemd-timesyncd
```

Verify that the displayed date and time are correct.

# 🗁 Common DNS Errors and Solutions

| Error | Possible cause | Recommended action |
|---|---|---|
| `Temporary failure in name resolution` | DNS server unavailable or resolver problem | Inspect DNS servers and resolver logs |
| `Name or service not known` | Hostname cannot be resolved | Test with `getent` and `dig` |
| `Could not resolve host` | DNS lookup failed | Check resolver configuration |
| `NXDOMAIN` | Domain name does not exist | Verify hostname and DNS records |
| `SERVFAIL` | Resolver cannot complete query | Inspect upstream DNS and DNSSEC |
| `Connection timed out` | DNS server not responding | Check routing and firewall |
| `Connection refused` | DNS service not listening or refusing queries | Verify DNS service and port |
| Internal hostname unavailable | Missing internal DNS or search domain | Inspect VPN and corporate DNS |
| DNS works in browser only | Browser uses a separate resolver | Check secure DNS settings |
| DNS fails after VPN connection | VPN DNS configuration problem | Inspect per-interface DNS and routing |
| DNS works intermittently | Unstable resolver or network | Compare DNS servers and inspect packet loss |

# 🗁 Practical Troubleshooting Example

Consider an Ubuntu desktop that can access the internet through a public IP address but cannot open websites using domain names.

First, confirm IP connectivity:

```bash
ping -c 4 1.1.1.1
```

Assume the test succeeds.

Check system DNS resolution:

```bash
getent hosts google.com
```

Assume the command returns no result.

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

Check `systemd-resolved`:

```bash
systemctl status systemd-resolved
```

Inspect DNS servers:

```bash
resolvectl status
```

Query a public DNS server directly:

```bash
dig @1.1.1.1 google.com
```

Suppose the direct query succeeds, but normal hostname resolution still fails.

This indicates that external DNS connectivity is available, but the local resolver configuration or service may be incorrect.

Restart the resolver:

```bash
sudo systemctl restart systemd-resolved
```

Flush its cache:

```bash
sudo resolvectl flush-caches
```

Test resolution again:

```bash
resolvectl query google.com
getent hosts google.com
```

Finally, test HTTPS:

```bash
curl -I https://google.com
```

If resolution still fails, inspect `/etc/resolv.conf`, NetworkManager DNS settings, and `/etc/nsswitch.conf` to identify the actual configuration problem.

# 🗁 Recommended DNS Diagnostic Command Reference

| Command | Purpose |
|---|---|
| `cat /etc/resolv.conf` | Inspect resolver configuration |
| `ls -l /etc/resolv.conf` | Check resolver file or symbolic link |
| `readlink -f /etc/resolv.conf` | Identify the actual file target |
| `cat /etc/nsswitch.conf` | Inspect name-service lookup order |
| `cat /etc/hosts` | Inspect local hostname mappings |
| `getent hosts example.com` | Test system hostname resolution |
| `resolvectl status` | Inspect systemd-resolved configuration |
| `resolvectl query example.com` | Query through systemd-resolved |
| `resolvectl flush-caches` | Flush systemd-resolved cache |
| `nmcli device show` | Inspect NetworkManager device configuration |
| `nmcli connection show` | Inspect network connection profiles |
| `dig example.com` | Perform DNS query |
| `dig @1.1.1.1 example.com` | Query a specific DNS server |
| `dig +tcp example.com` | Test DNS over TCP |
| `nslookup example.com` | Perform a basic DNS lookup |
| `host example.com` | Perform a hostname lookup |
| `ss -lntup` | Inspect listening sockets |
| `tcpdump -i any port 53` | Capture conventional DNS traffic |
| `journalctl -u systemd-resolved -b` | Inspect resolver logs |
| `timedatectl status` | Inspect system time and synchronization |

# 🗁 Best Practices

* Verify basic IP connectivity before troubleshooting DNS.
* Identify the active DNS management service before editing configuration.
* Use `getent` to test system-level hostname resolution.
* Use `dig` to isolate DNS server behavior.
* Keep `/etc/resolv.conf` under the control of the intended network manager.
* Avoid manually editing generated resolver configuration files.
* Preserve corporate DNS settings when using internal networks or VPNs.
* Use separate tests for IPv4 and IPv6 resolution.
* Investigate DNSSEC failures instead of disabling validation.
* Check system time when secure DNS validation fails.
* Use packet captures to distinguish missing queries from missing responses.
* Document DNS server addresses, search domains, and network-specific settings.
* Verify that DNS works after rebooting or reconnecting to the network.

# 🗁 Troubleshooting Checklist

* [ ] Basic network connectivity verified.
* [ ] Default gateway reachable.
* [ ] External IP connectivity tested.
* [ ] System hostname resolution tested.
* [ ] `/etc/resolv.conf` inspected.
* [ ] Resolver symbolic link verified.
* [ ] Active DNS management service identified.
* [ ] `systemd-resolved` status checked when applicable.
* [ ] Configured DNS servers verified.
* [ ] DNS queries tested with `dig`.
* [ ] UDP and TCP DNS connectivity investigated.
* [ ] `/etc/nsswitch.conf` inspected.
* [ ] `/etc/hosts` checked for incorrect entries.
* [ ] VPN and search-domain configuration checked.
* [ ] DNS cache flushed when appropriate.
* [ ] DNS-related firewall rules inspected.
* [ ] DNS service logs reviewed.
* [ ] System time and synchronization verified.
* [ ] Corrective action applied.
* [ ] DNS resolution and application connectivity verified.

# 🗁 Conclusion

Linux DNS troubleshooting requires distinguishing between general network connectivity, local resolver configuration, DNS server availability, and application-specific DNS behavior.

Tools such as `getent`, `dig`, `resolvectl`, `nmcli`, `tcpdump`, and `journalctl` help isolate failures at each stage of the resolution process.

The most reliable approach is to test system resolution and direct DNS queries separately, identify the component responsible for managing DNS, and correct the underlying configuration rather than making unrelated network changes.

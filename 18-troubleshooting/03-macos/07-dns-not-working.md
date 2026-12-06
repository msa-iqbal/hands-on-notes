# macOS DNS Not Working

The Domain Name System (DNS) translates human-readable domain names into IP addresses that computers use to communicate over networks.

For example:

```text
www.apple.com → IP address
```

When DNS is not working correctly, a Mac may have an active Wi-Fi or Ethernet connection but still be unable to access websites, connect to remote servers, or use applications that depend on domain names.

DNS problems can originate from:

* Incorrect DNS server configuration.
* Unavailable DNS servers.
* Router or ISP DNS failures.
* VPN-provided DNS settings.
* Proxy or security software.
* Corrupted or stale DNS cache.
* Incorrect search domains.
* DNS over HTTPS or encrypted DNS configuration.
* Network configuration conflicts.
* Firewall restrictions.

This guide explains how to diagnose and resolve DNS problems on macOS using System Settings, Terminal, network utilities, and system logs.

# 🗁 Common Symptoms

| Symptom | Possible cause |
|---|---|
| Websites do not open by domain name | DNS resolution failure |
| Websites open using IP addresses but not domain names | DNS server or resolver problem |
| Some websites work while others fail | Partial DNS failure, stale records, or domain-specific issue |
| DNS lookup takes a long time | Slow or unreachable DNS server |
| DNS works without VPN but fails with VPN | VPN DNS or routing configuration |
| DNS works on one network but not another | Router, ISP, or network-specific DNS configuration |
| Applications cannot resolve hostnames | System resolver or application-specific DNS configuration |
| DNS failures occur intermittently | Unstable DNS server, network interruptions, or resolver configuration changes |

# 🗁 Understand DNS Resolution on macOS

macOS uses a system resolver that coordinates DNS configuration from network services and other sources.

The resolution process typically involves:

1. An application requests an IP address for a hostname.
2. macOS checks applicable local resolver information and caches.
3. The system selects an appropriate DNS resolver.
4. A DNS query is sent to the configured DNS server.
5. The DNS server returns a response or an error.
6. The application uses the returned address to establish a connection.

```mermaid
flowchart TD
    A["Application Requests Hostname"] --> B["macOS System Resolver"]
    B --> C{"Cached or Local Result Available?"}
    C -->|Yes| D["Return Resolved Address"]
    C -->|No| E["Select Applicable DNS Resolver"]
    E --> F["Send DNS Query"]
    F --> G["DNS Server"]
    G --> H{"Valid DNS Response?"}
    H -->|Yes| I["Return IP Address"]
    H -->|No| J["Return Error or Timeout"]
    I --> D
    D --> K["Application Connects to Destination"]
```

DNS resolution is separate from IP routing. A Mac can have working network connectivity while DNS queries fail.

# 🗁 Initial Diagnosis

Before modifying DNS settings, confirm that the underlying network connection works.

### 🖆 Check Network Connectivity

Inspect the default route:

```bash
route -n get default
```

Check the assigned IP address:

```bash
ipconfig getifaddr en0
```

Replace `en0` with the actual interface.

Identify interfaces:

```bash
networksetup -listallhardwareports
```

Test connectivity to a known external IP address:

```bash
ping -c 4 1.1.1.1
```

A successful response indicates that IP connectivity to that destination is available.

Some networks block ICMP traffic, so a failed ping alone does not prove that the network is unavailable.

### 🖆 Compare IP Connectivity and DNS Resolution

Test a hostname:

```bash
ping -c 4 apple.com
```

Compare the result with the external IP test.

| Result | Interpretation |
|---|---|
| IP connectivity works, hostname fails | Likely DNS problem |
| Both IP and hostname fail | Investigate network connectivity and routing first |
| Hostname resolves but connection fails | Investigate routing, firewall, TLS, proxy, or destination service |
| Only one domain fails | Investigate that domain's DNS records or filtering |

The ping command performs both hostname resolution and ICMP testing. A failed ping does not always mean DNS resolution failed. Check the displayed error and use `dig` or `nslookup` for direct DNS testing.

# 🗁 Inspect DNS Configuration

### 🖆 Check DNS Servers in System Settings

Open:

**System Settings → Network → Wi-Fi → Details → DNS**

For Ethernet:

**System Settings → Network → Ethernet → Details → DNS**

Review:

* Configured DNS server addresses.
* Whether the addresses are correct.
* Whether the DNS configuration is manually assigned.
* Whether the network supplies DNS automatically.

If the Mac uses DHCP, the router may provide DNS server addresses automatically.

Do not replace organization-managed DNS servers without understanding the network requirements.

### 🖆 Check DNS Servers Using Terminal

For Wi-Fi:

```bash
networksetup -getdnsservers Wi-Fi
```

For Ethernet:

```bash
networksetup -getdnsservers Ethernet
```

The service name must match the configured macOS network service.

If the output indicates that no DNS servers are configured, the service may be receiving DNS information through DHCP or another configuration mechanism.

### 🖆 Inspect the System Resolver Configuration

Run:

```bash
scutil --dns
```

This displays the DNS resolver configuration currently known to macOS.

Review:

* Resolver entries.
* Nameserver addresses.
* Search domains.
* Resolver flags.
* Interface-specific resolver information.
* Supplemental resolver configurations.

macOS can maintain multiple resolvers for different domains and network services. The output may therefore contain more than one resolver.

Do not assume that the first nameserver shown is necessarily used for every DNS query.

### 🖆 Inspect the Traditional Resolver File

Run:

```bash
cat /etc/resolv.conf
```

This file may contain nameserver and search-domain information.

However, macOS uses its system resolver architecture, and `/etc/resolv.conf` should not be treated as the complete or authoritative representation of every active resolver configuration.

Avoid manually editing this generated file.

# 🗁 Test DNS Resolution

### 🖆 Use `dig`

The `dig` command provides detailed DNS query information.

Test a domain:

```bash
dig apple.com
```

Display only the answer section:

```bash
dig +short apple.com
```

Query a specific record type:

```bash
dig apple.com A
```

For IPv6:

```bash
dig apple.com AAAA
```

For mail records:

```bash
dig apple.com MX
```

For name server records:

```bash
dig apple.com NS
```

Inspect the output for:

* `status`.
* Answer records.
* Query time.
* Server address.
* Response flags.

A successful DNS response commonly contains:

```text
status: NOERROR
```

A response with `NXDOMAIN` indicates that the queried name does not exist according to the responding DNS server.

`SERVFAIL` indicates that the server could not complete the query successfully.

A timeout may indicate an unreachable server, filtering, or a network problem.

### 🖆 Use `nslookup`

Run:

```bash
nslookup apple.com
```

Query a specific DNS server:

```bash
nslookup apple.com 1.1.1.1
```

Example output:

```text
Server:         1.1.1.1
Address:        1.1.1.1#53

Non-authoritative answer:
Name:           apple.com
Address:        17.x.x.x
```

The returned IP addresses may vary.

### 🖆 Compare Multiple DNS Servers

Test the configured DNS server first, then compare with an approved alternative.

Example:

```bash
dig @1.1.1.1 apple.com
```

Another public resolver:

```bash
dig @8.8.8.8 apple.com
```

These examples use Cloudflare and Google Public DNS.

If an alternative resolver works but the configured resolver does not, investigate the configured DNS server or the network path to it.

Public DNS services may be blocked or prohibited on managed networks. Use only resolvers permitted by the network administrator.

### 🖆 Test DNS Over TCP

DNS normally uses UDP, but it can also use TCP.

Run:

```bash
dig +tcp apple.com
```

If UDP queries fail but TCP queries succeed, investigate network filtering, firewall rules, or DNS transport handling.

# 🗁 Fix Incorrect DNS Server Configuration

An incorrect DNS server address can prevent hostname resolution.

### 🖆 Configure DNS Through System Settings

1. Open **System Settings → Network**.
2. Select the affected network service.
3. Open **Details**.
4. Select **DNS**.
5. Review the configured DNS servers.
6. Remove an incorrect manual entry if appropriate.
7. Add an approved DNS server if required.
8. Select **OK** or **Apply**.

For a managed network, use the DNS servers provided by the administrator.

### 🖆 Configure DNS Using Terminal

You can configure DNS servers with `networksetup`.

Example for Wi-Fi:

```bash
sudo networksetup -setdnsservers Wi-Fi 1.1.1.1 8.8.8.8
```

For Ethernet:

```bash
sudo networksetup -setdnsservers Ethernet 1.1.1.1 8.8.8.8
```

Replace the service name and addresses with the correct values for the environment.

To restore automatic DNS configuration for a service:

```bash
sudo networksetup -setdnsservers Wi-Fi Empty
```

This removes manually configured DNS servers for that service, allowing DNS configuration to be supplied through the applicable network configuration.

It does not guarantee that a working DNS server will be provided.

### 🖆 Verify the New Configuration

Run:

```bash
networksetup -getdnsservers Wi-Fi
```

Then test:

```bash
dig apple.com
```

Finally, test normal browsing and application connectivity.

# 🗁 Flush the macOS DNS Cache

macOS maintains DNS-related caches to reduce repeated lookups.

Stale or incorrect cached information can occasionally cause resolution problems.

### 🖆 Flush the DNS Cache

On supported modern macOS releases, run:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

Enter the administrator password when prompted.

The commands:

* Flush the directory service cache.
* Signal the mDNSResponder process to reload or refresh its DNS-related state.

The command may produce no visible output when successful.

### 🖆 Verify DNS After Flushing

Run:

```bash
dig apple.com
```

Then test the affected application or website again.

Flushing the cache does not repair an unavailable DNS server or incorrect network configuration.

# 🗁 Troubleshoot VPN DNS Problems

VPN clients often install their own DNS configuration to resolve internal hostnames and route queries through an organizational network.

A VPN may cause DNS problems when:

* The VPN DNS server is unavailable.
* The tunnel is disconnected unexpectedly.
* Split DNS is configured incorrectly.
* The VPN does not provide a valid resolver.
* DNS traffic is blocked outside the tunnel.
* The VPN client conflicts with another network service.

### 🖆 Compare DNS With and Without VPN

1. Record the current DNS configuration.
2. Disconnect the VPN.
3. Test a public hostname.
4. Reconnect the VPN.
5. Test the same hostname.
6. Compare the resolver configuration.

Inspect active resolver information:

```bash
scutil --dns
```

Inspect VPN connections:

```bash
scutil --nc list
```

If DNS works without the VPN but fails while connected, investigate the VPN configuration rather than replacing the system DNS settings with public resolvers.

### 🖆 Check Internal Domain Resolution

For a company hostname:

```bash
dig server.example.internal
```

Use the actual internal domain.

If internal hostnames fail only when the VPN is connected, verify:

* Internal DNS server reachability.
* Split DNS rules.
* VPN route configuration.
* Search domain configuration.
* Access policies.

Do not expose internal hostnames or DNS server addresses in public troubleshooting reports.

# 🗁 Troubleshoot Router and ISP DNS Problems

A router commonly provides DNS server information to clients through DHCP.

If multiple devices experience the same DNS problem, the issue may be upstream of the Mac.

### 🖆 Check Router DNS Settings

Access the router's administration interface using its configured management address.

Review:

* WAN DNS configuration.
* LAN DHCP DNS settings.
* DNS forwarding configuration.
* Parental control and filtering rules.
* DNS security settings.
* Firmware version.

The exact menu names depend on the router manufacturer.

### 🖆 Restart DNS-Related Network Services

If the router provides DNS forwarding or caching, a controlled router restart may resolve a temporary service failure.

For business networks, coordinate the restart with the network administrator.

### 🖆 Compare Devices

Test DNS resolution from another device connected to the same network.

If all devices fail, investigate:

* Router DNS forwarding.
* ISP DNS availability.
* Upstream connectivity.
* Network-wide filtering.
* DHCP-provided DNS addresses.

If only the Mac fails, focus on its resolver configuration, VPN, security software, and local network services.

# 🗁 Check Search Domains

Search domains allow short hostnames to be resolved using configured domain suffixes.

For example:

```text
hostname
```

may be expanded to:

```text
hostname.example.internal
```

Inspect search domains:

```bash
scutil --dns
```

Check the service configuration in:

**System Settings → Network → Wi-Fi → Details → DNS**

Review the Search Domains section when available.

An incorrect search domain can cause internal hostname lookups to fail or resolve to an unintended destination.

For a direct test, use the fully qualified domain name:

```bash
dig server.example.internal
```

This helps distinguish a search-domain issue from a DNS server problem.

# 🗁 Check Local DNS Overrides

The `/etc/hosts` file can override DNS resolution for specific hostnames.

Inspect it:

```bash
cat /etc/hosts
```

Example:

```text
127.0.0.1 localhost
::1 localhost
```

An incorrect entry can cause one or more hostnames to resolve to an unintended address.

If a custom entry is no longer required, edit the file carefully:

```bash
sudo nano /etc/hosts
```

Remove only the incorrect custom entry.

Preserve required system entries.

Save the file and test the hostname again.

The hosts file is not a replacement for normal DNS configuration.

# 🗁 Check DNS Filtering and Security Software

Security applications may intercept or filter DNS requests.

Examples include:

* Endpoint security software.
* DNS filtering clients.
* Parental control applications.
* VPN clients.
* Network monitoring tools.
* Content filtering agents.
* Third-party firewalls.

Investigate whether these applications:

* Replace DNS server settings.
* Install local DNS proxies.
* Block specific domains.
* Enforce encrypted DNS.
* Apply network-wide policies.
* Restrict DNS traffic on port 53.

Check application logs and policy settings.

Do not permanently disable security software to resolve DNS problems. Use an approved diagnostic procedure and restore the original security configuration after testing.

# 🗁 Check DNS Over HTTPS and Encrypted DNS

Some applications and security products use DNS over HTTPS (DoH) or other encrypted DNS mechanisms.

This can create differences between:

* DNS queries made by macOS applications using the system resolver.
* DNS queries made directly by a browser or application.
* DNS queries routed through a VPN or filtering service.

If a browser resolves a domain successfully but a Terminal command fails, or the reverse, investigate application-specific DNS configuration.

Review:

* Browser secure DNS settings.
* VPN DNS configuration.
* Security application settings.
* Managed device policies.
* Network restrictions on encrypted DNS endpoints.

Do not assume that changing the macOS DNS server will override every application's private DNS configuration.

# 🗁 Check DNS Port Connectivity

DNS generally uses port 53 over UDP and TCP.

Check whether a DNS server responds:

```bash
dig @1.1.1.1 apple.com
```

Use TCP:

```bash
dig +tcp @1.1.1.1 apple.com
```

If both queries time out, investigate:

* DNS server availability.
* Firewall rules.
* Router filtering.
* VPN routing.
* ISP restrictions.
* Network security policies.

A successful ping to a DNS server does not prove that DNS traffic on port 53 is permitted.

# 🗁 Inspect DNS Logs

macOS provides unified logging for system processes involved in network and name resolution.

### 🖆 Search Recent DNS-Related Logs

Run:

```bash
log show --last 10m --style compact --predicate 'process == "mDNSResponder"'
```

Search for DNS-related messages:

```bash
log show --last 10m --style compact --predicate 'eventMessage CONTAINS[c] "DNS"'
```

### 🖆 Follow Live DNS Logs

Run:

```bash
log stream --style compact --predicate 'process == "mDNSResponder"'
```

Reproduce the DNS problem while monitoring the output.

Press `Control + C` to stop.

Log visibility and message detail vary by macOS release and privacy settings.

Review logs before sharing them because they may contain hostnames, IP addresses, and other sensitive network information.

# 🗁 Advanced DNS Diagnostics

### 🖆 Inspect Resolver Selection

Run:

```bash
scutil --dns
```

macOS may use different resolvers for different domains or interfaces.

For example, internal domains may be sent to a corporate DNS server while public domains use another resolver.

This behavior is important when diagnosing VPN and split DNS problems.

### 🖆 Inspect DNS Query Timing

Run:

```bash
dig apple.com
```

Review the query time:

```text
Query time: 25 msec
```

High response times may indicate:

* Slow DNS server response.
* Network latency.
* Packet loss.
* DNS forwarding delays.
* Resolver overload.

Compare results against another approved DNS server.

### 🖆 Query Specific Record Types

Different services rely on different DNS record types.

A record:

```bash
dig example.com A
```

AAAA record:

```bash
dig example.com AAAA
```

MX record:

```bash
dig example.com MX
```

TXT record:

```bash
dig example.com TXT
```

SRV record:

```bash
dig _service._tcp.example.com SRV
```

This is useful when only a particular service or application is affected.

### 🖆 Check Reverse DNS

Reverse DNS maps an IP address to a hostname using PTR records.

Run:

```bash
dig -x 1.1.1.1
```

A missing reverse DNS record does not necessarily indicate that normal forward DNS resolution is broken.

### 🖆 Inspect DNS Response Codes

Common DNS response codes include:

| Response | Meaning |
|---|---|
| NOERROR | Query completed successfully |
| NXDOMAIN | Requested domain name does not exist |
| SERVFAIL | DNS server could not complete the query |
| REFUSED | DNS server refused the request |
| FORMERR | DNS query format error |
| Timeout | No response received within the expected time |

Use the response code to guide further investigation instead of changing DNS settings without evidence.

# 🗁 Common Mistakes

| Mistake | Better approach |
|---|---|
| Changing DNS before testing IP connectivity | Verify network connectivity first |
| Assuming a failed ping proves DNS is broken | Use `dig` or `nslookup` |
| Editing `/etc/resolv.conf` manually | Configure DNS through System Settings or `networksetup` |
| Flushing DNS cache repeatedly | Check the resolver and DNS server configuration |
| Replacing corporate DNS with public DNS | Preserve internal DNS and organizational policies |
| Ignoring VPN-provided DNS settings | Compare resolver configuration with and without VPN |
| Assuming all applications use the system resolver | Check browser and application-specific DNS settings |
| Treating NXDOMAIN as a server timeout | Investigate the queried hostname and its DNS records |
| Disabling security software permanently | Inspect filtering policies and logs |
| Assuming one DNS server works for every domain | Check split DNS and domain-specific resolvers |

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["DNS Not Working"] --> B["Check Network Connectivity"]
    B --> C{"External IP Reachable?"}
    C -->|No| D["Troubleshoot Network and Routing"]
    C -->|Yes| E["Inspect macOS DNS Configuration"]
    E --> F["Run dig and nslookup"]
    F --> G{"DNS Query Successful?"}
    G -->|Yes| H["Check Application and Browser DNS Settings"]
    G -->|No| I["Test Configured DNS Server"]
    I --> J{"Configured DNS Responds?"}
    J -->|No| K["Test Approved Alternative DNS Server"]
    J -->|Yes| L["Inspect Records, Search Domains, and Local Overrides"]
    K --> M{"Alternative DNS Works?"}
    M -->|Yes| N["Correct DNS Server Configuration"]
    M -->|No| O["Inspect Firewall, VPN, Router, and ISP"]
    N --> P["Flush DNS Cache"]
    L --> P
    H --> P
    O --> P
    P --> Q["Retest DNS Resolution"]
    Q --> R{"DNS Stable?"}
    R -->|Yes| S["Document and Verify the Fix"]
    R -->|No| T["Collect Logs and Advanced Diagnostics"]
```

# 🗁 Verification Checklist

After applying a fix, verify the following:

* [ ] Wi-Fi or Ethernet connectivity is stable.
* [ ] The Mac has a valid IP address.
* [ ] The default gateway is correct.
* [ ] DNS server addresses are correct.
* [ ] `scutil --dns` shows the expected resolver configuration.
* [ ] `dig` successfully resolves public domain names.
* [ ] Required internal domain names resolve correctly.
* [ ] DNS response times are acceptable.
* [ ] VPN DNS resolution works when connected.
* [ ] Browser and application-specific DNS settings are correct.
* [ ] Local hosts entries are valid.
* [ ] DNS filtering and security policies work as expected.
* [ ] Connectivity remains stable after reconnecting to the network.
* [ ] Custom DNS and search-domain configuration has been preserved.

# 🗁 Best Practices

* Diagnose network connectivity before troubleshooting DNS.
* Use `dig` and `nslookup` to test DNS independently of browser behavior.
* Keep a record of approved DNS server addresses.
* Preserve internal DNS configuration on managed networks.
* Avoid unnecessary changes to system resolver files.
* Check VPN and split DNS behavior when internal hostnames fail.
* Use DNS cache flushing only when stale cached data is suspected.
* Monitor DNS response times and error codes.
* Keep network and security software updated.
* Protect DNS logs and packet captures because they may expose private network information.

# 🗁 Summary

DNS problems on macOS can originate from incorrect resolver configuration, unavailable DNS servers, stale cached data, VPN routing, search domains, local hosts entries, or network security software.

A reliable troubleshooting process is:

1. Confirm that IP connectivity works.
2. Inspect the active DNS resolver configuration.
3. Test hostname resolution with `dig` and `nslookup`.
4. Compare the configured DNS server with an approved alternative.
5. Review VPN, proxy, and DNS filtering settings.
6. Flush the DNS cache when appropriate.
7. Inspect logs and advanced resolver behavior.
8. Verify public and internal hostname resolution.

Correctly identifying the failing DNS layer prevents unnecessary network resets and preserves important macOS and organizational network settings.

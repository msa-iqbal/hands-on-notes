# Windows DNS Not Working

DNS (Domain Name System) translates human-readable domain names into IP addresses that computers use to communicate over networks.

For example:

```text
example.com → 93.184.216.34
```

When DNS fails, Windows may have an active network connection but cannot resolve domain names.

Common symptoms include:

* Websites fail to open using domain names.
* Websites work when accessed through an IP address but not through their domain names.
* Applications report that the server cannot be found.
* `nslookup` returns DNS timeout or resolution errors.
* Internal company services cannot be accessed by hostname.
* Domain-joined computers experience problems locating domain controllers.
* DNS resolution works intermittently.

DNS problems can originate from incorrect DNS server configuration, unavailable DNS servers, cached records, firewall restrictions, VPN configuration, router problems, or incorrect DNS records.

# 🗁 Understanding Windows DNS Resolution

Windows uses configured DNS servers to resolve domain names.

A simplified DNS resolution process:

```mermaid
flowchart TD
    A["Application Requests Domain"] --> B["Windows DNS Client"]
    B --> C{"Valid Cached Record?"}
    C -->|Yes| D["Return Cached IP Address"]
    C -->|No| E["Query Configured DNS Server"]
    E --> F{"DNS Server Responds?"}
    F -->|No| G["DNS Resolution Failure"]
    F -->|Yes| H["DNS Server Resolves Domain"]
    H --> I["Return IP Address"]
    I --> J["Application Connects to Destination"]
```

Windows may use several DNS-related mechanisms, including:

* DNS Client cache.
* Hosts file.
* Configured DNS servers.
* DNS suffix search lists.
* NRPT policies for namespace-specific resolution.
* VPN-provided DNS configuration.

# 🗁 Common DNS Failure Symptoms

| Symptom | Possible Cause |
|---|---|
| DNS server not responding | DNS server unavailable or unreachable |
| Domain name cannot be resolved | Incorrect DNS configuration or missing record |
| Websites work by IP but not hostname | DNS resolution failure |
| Internal hostname fails | Missing internal DNS record or incorrect suffix |
| External domains resolve but internal domains fail | Incorrect corporate DNS or VPN configuration |
| DNS works intermittently | Unstable DNS server or network connectivity |
| DNS timeout | Firewall, routing, or server availability problem |
| Incorrect IP returned | Stale cache or incorrect DNS record |
| Only one application fails | Application-specific DNS or proxy configuration |

# 🗁 Initial DNS Diagnostics

Start by confirming that the computer has valid network connectivity.

Display complete network configuration:

```powershell
ipconfig /all
```

Check the following fields:

| Field | What to Verify |
|---|---|
| IPv4 Address | Correct address for the network |
| Default Gateway | Correct gateway address |
| DHCP Enabled | Expected DHCP configuration |
| DHCP Server | Correct DHCP server |
| DNS Servers | Expected DNS resolver addresses |
| Connection-specific DNS Suffix | Correct internal DNS suffix |

Example:

```text
Ethernet adapter Ethernet:

   IPv4 Address. . . . . . . . . . : 192.168.1.100
   Subnet Mask . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . : 192.168.1.1
   DNS Servers . . . . . . . . . . : 192.168.1.1
```

The addresses above are examples. Actual values depend on the network configuration.

# 🗁 Test DNS Resolution

Use several tools to determine whether DNS resolution is functioning.

### 🖆 Using nslookup

```powershell
nslookup example.com
```

A successful result may look like:

```text
Server:  router.local
Address: 192.168.1.1

Non-authoritative answer:
Name:    example.com
Address: 93.184.216.34
```

If the query times out, investigate DNS server reachability and availability.

### 🖆 Query a Specific DNS Server

```powershell
nslookup example.com 1.1.1.1
```

This sends the query to the specified DNS server.

Another example:

```powershell
nslookup example.com 8.8.8.8
```

Public resolvers can be used for controlled diagnostics where organizational policy permits.

### 🖆 Using Resolve-DnsName

PowerShell provides a native DNS query command:

```powershell
Resolve-DnsName example.com
```

Query a specific DNS server:

```powershell
Resolve-DnsName example.com -Server 1.1.1.1
```

Query only IPv4 records:

```powershell
Resolve-DnsName example.com -Type A
```

Query IPv6 records:

```powershell
Resolve-DnsName example.com -Type AAAA
```

Query mail exchanger records:

```powershell
Resolve-DnsName example.com -Type MX
```

Query name server records:

```powershell
Resolve-DnsName example.com -Type NS
```

# 🗁 Verify DNS Server Connectivity

A DNS server may be configured correctly but unreachable.

Test its IP connectivity:

```powershell
ping 192.168.1.1
```

Replace the example address with the configured DNS server.

A failed ping does not conclusively prove that the DNS server is unavailable because ICMP traffic may be blocked.

Test DNS over UDP port 53:

```powershell
Test-NetConnection 192.168.1.1 -Port 53
```

This command tests TCP connectivity, not UDP DNS directly. A failed TCP test does not establish that UDP DNS is unavailable.

For a more accurate DNS query test, use:

```powershell
nslookup example.com 192.168.1.1
```

DNS primarily uses UDP port 53 for ordinary queries and may use TCP port 53 for larger responses, retries, and other operations.

# 🗁 Flush Windows DNS Cache

Windows stores previously resolved DNS records in its DNS Client cache.

Incorrect or outdated cached records can cause resolution problems.

Display cached DNS records:

```powershell
ipconfig /displaydns
```

Flush the DNS cache:

```powershell
ipconfig /flushdns
```

Expected output:

```text
Windows IP Configuration

Successfully flushed the DNS Resolver Cache.
```

Test DNS resolution again:

```powershell
nslookup example.com
```

Flushing the cache removes locally cached resolver entries. It does not repair incorrect records on the DNS server.

# 🗁 Restart DNS Client Service

The Windows DNS Client service supports DNS caching and name-resolution functionality.

Check its status:

```powershell
Get-Service Dnscache
```

Inspect its configuration:

```powershell
sc.exe qc Dnscache
```

The DNS Client service is a Windows-managed component and may have service-control restrictions. Do not force a service restart or change its startup configuration as a routine DNS fix.

Use DNS cache flushing first. If the service reports an error, investigate the Windows service configuration and system event logs.

# 🗁 Configure DNS Servers

Incorrect DNS server addresses can prevent Windows from resolving domain names.

### 🖆 Using Windows Settings

1. Open **Settings**.
2. Select **Network & internet**.
3. Select **Ethernet** or **Wi-Fi**.
4. Locate **DNS server assignment**.
5. Select **Edit**.
6. Choose Automatic (DHCP) or Manual according to the network requirements.
7. Enter the approved DNS server addresses.
8. Save the configuration.

### 🖆 Using Network Connections

Open:

```powershell
ncpa.cpl
```

Then:

1. Right-click the active network adapter.
2. Select **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)**.
4. Select **Properties**.
5. Review the DNS server configuration.
6. Apply the correct settings.

For IPv6, inspect **Internet Protocol Version 6 (TCP/IPv6)** separately.

### 🖆 Using PowerShell

Display configured DNS servers:

```powershell
Get-DnsClientServerAddress
```

Configure IPv4 DNS servers:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses ("1.1.1.1","8.8.8.8")
```

Replace the example addresses with the approved DNS servers.

Restore DNS assignment through DHCP:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ResetServerAddresses
```

These commands require appropriate administrative privileges.

**Important:** Do not replace corporate DNS servers with public DNS servers on domain-joined computers without authorization. Internal DNS is often required for Active Directory, internal applications, file servers, and other organizational services.

# 🗁 Renew DHCP Configuration

When DNS servers are supplied through DHCP, an incorrect DHCP lease may provide invalid DNS configuration.

Release the current lease:

```powershell
ipconfig /release
```

Request a new lease:

```powershell
ipconfig /renew
```

Flush the DNS cache:

```powershell
ipconfig /flushdns
```

Verify the new DNS configuration:

```powershell
ipconfig /all
```

If incorrect DNS addresses continue to appear, investigate DHCP scope options and network configuration.

# 🗁 Check the Windows Hosts File

The Windows Hosts file can override normal DNS resolution for specific hostnames.

Default location:

```text
C:\Windows\System32\drivers\etc\hosts
```

Open Notepad as Administrator and inspect the file.

Example:

```text
127.0.0.1 localhost
192.168.1.50 internal-server.local
```

An incorrect entry can redirect a domain to an unexpected IP address.

To inspect the file using PowerShell:

```powershell
Get-Content "$env:SystemRoot\System32\drivers\etc\hosts"
```

Remove or correct only entries confirmed to be incorrect.

Do not delete legitimate system or application entries without understanding their purpose.

# 🗁 Check DNS Suffix Configuration

Internal networks often use DNS suffixes to resolve short hostnames.

For example:

```text
Hostname: fileserver
DNS suffix: company.local
FQDN: fileserver.company.local
```

Display DNS client configuration:

```powershell
Get-DnsClient
```

Display configured DNS suffix search lists:

```powershell
Get-DnsClientGlobalSetting
```

Inspect the connection-specific DNS suffix:

```powershell
ipconfig /all
```

Test the fully qualified hostname:

```powershell
nslookup fileserver.company.local
```

If the fully qualified hostname works but the short hostname does not, investigate DNS suffix configuration.

# 🗁 Check DNS Records

Different DNS record types provide different information.

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Provides an alias for another hostname |
| MX | Identifies mail exchange servers |
| NS | Identifies authoritative name servers |
| PTR | Maps an IP address to a hostname |
| TXT | Stores text-based DNS information |
| SRV | Identifies services and their network locations |

Query an A record:

```powershell
Resolve-DnsName example.com -Type A
```

Query a CNAME record:

```powershell
Resolve-DnsName www.example.com -Type CNAME
```

Query an MX record:

```powershell
Resolve-DnsName example.com -Type MX
```

For reverse DNS lookup:

```powershell
Resolve-DnsName 192.168.1.100 -Type PTR
```

If a record is missing or incorrect, the responsible DNS administrator must investigate the authoritative DNS zone.

# 🗁 Troubleshoot VPN DNS Problems

VPN clients may provide different DNS servers and suffixes when a tunnel is connected.

Common symptoms:

* Public websites resolve, but internal applications do not.
* Internal hostnames work only when VPN is connected.
* DNS resolution changes after connecting to a VPN.
* Internal DNS queries time out.
* Split-tunnel applications fail to resolve internal domains.

Inspect DNS server assignments:

```powershell
Get-DnsClientServerAddress
```

Inspect DNS interface configuration:

```powershell
Get-DnsClient
```

Inspect routing:

```powershell
route print
```

Check namespace-specific DNS policies:

```powershell
Get-DnsClientNrptPolicy
```

Investigate:

* VPN-assigned DNS servers.
* DNS suffix search lists.
* Split-tunnel settings.
* NRPT policies.
* Internal DNS server reachability.
* VPN client configuration.

Do not remove VPN DNS policies or modify enterprise VPN settings without authorization.

# 🗁 Check Windows Firewall and Network Security

DNS traffic may be blocked by Windows Defender Firewall, endpoint security software, network firewalls, or upstream security devices.

Relevant DNS ports:

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 53 | Standard DNS queries |
| TCP | 53 | DNS over TCP |
| TCP | 853 | DNS over TLS, when configured |

Inspect Windows Firewall profiles:

```powershell
Get-NetFirewallProfile
```

Review enabled firewall rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Investigate whether outbound DNS traffic is permitted to the configured resolver.

Do not disable the firewall globally to test DNS. Identify the specific blocked traffic and apply a narrowly scoped correction.

# 🗁 Check Browser DNS Behavior

Modern browsers may use DNS-over-HTTPS (DoH), which can change how browser DNS requests are handled.

This can create situations where:

* A browser resolves a domain successfully but Windows commands fail.
* Windows resolves a domain but a browser fails.
* Browser DNS behavior differs from the operating system's configured resolver.

Check browser-specific secure DNS settings.

Also test resolution independently of the browser:

```powershell
nslookup example.com
Resolve-DnsName example.com
```

If operating-system DNS works but a particular browser does not, investigate browser DNS settings, extensions, proxy configuration, and cached browser data.

# 🗁 Reset Windows Networking Components

If DNS problems are associated with broader TCP/IP or Winsock corruption, consider resetting the relevant networking components.

Run Command Prompt as Administrator:

```powershell
netsh winsock reset
netsh int ip reset
```

Flush DNS cache:

```powershell
ipconfig /flushdns
```

Restart Windows and test again.

These commands can affect custom network configurations and third-party networking software. Record important settings before applying them.

# 🗁 Diagnose DNS Problems with Event Viewer

Windows event logs can provide useful information about DNS Client failures.

Open Event Viewer:

```powershell
eventvwr.msc
```

Navigate to:

**Applications and Services Logs → Microsoft → Windows → DNS Client Events**

Also inspect:

**Windows Logs → System**

Look for:

* DNS query failures.
* DNS server timeouts.
* Network adapter disconnections.
* DHCP configuration errors.
* Service failures.
* VPN connectivity errors.

Use timestamps to correlate DNS failures with network disconnects and system events.

# 🗁 DNS Troubleshooting Decision Flow

```mermaid
flowchart TD
    A["DNS Not Working"] --> B["Check Network Connectivity"]
    B --> C{"Valid IP Configuration?"}
    C -->|No| D["Troubleshoot DHCP and Adapter"]
    C -->|Yes| E["Inspect Configured DNS Servers"]
    E --> F["Query DNS Server"]
    F --> G{"DNS Query Successful?"}
    G -->|Yes| H["Check Hosts File, Cache and Application"]
    G -->|No| I["Test Another Approved DNS Resolver"]
    I --> J{"Alternative Resolver Works?"}
    J -->|Yes| K["Investigate Original DNS Server"]
    J -->|No| L["Investigate Routing, Firewall and Network"]
    H --> M["Validate Domain Resolution"]
    K --> M
    L --> M
```

# 🗁 Common DNS Problems and Solutions

| Problem | Recommended Action |
|---|---|
| DNS server not responding | Check server availability and network path |
| Incorrect DNS server | Configure approved resolver addresses |
| Stale DNS cache | Run `ipconfig /flushdns` |
| DHCP provides wrong DNS | Correct DHCP scope configuration |
| Internal hostname fails | Check internal DNS records and suffixes |
| Hosts file overrides DNS | Inspect and correct invalid entries |
| VPN DNS failure | Inspect VPN DNS servers and policies |
| DNS traffic blocked | Investigate firewall rules |
| Incorrect DNS record | Correct the authoritative DNS zone |
| Browser-only resolution issue | Inspect browser DoH and proxy settings |
| Intermittent DNS timeout | Investigate resolver load and network stability |

# 🗁 Practical Troubleshooting Workflow

Follow this sequence when a Windows computer cannot resolve domain names.

**Step 1: Confirm Network Connectivity**

```powershell
ipconfig /all
```

Verify the IP address, gateway, and DNS servers.

**Step 2: Test Gateway Connectivity**

```powershell
ping <gateway-ip-address>
```

Investigate local network connectivity if the gateway cannot be reached.

**Step 3: Query the Configured DNS Server**

```powershell
nslookup example.com
```

Record the DNS server address and query result.

**Step 4: Compare with Another Resolver**

```powershell
nslookup example.com 1.1.1.1
```

Use an approved external resolver for testing where policy permits.

**Step 5: Flush the DNS Cache**

```powershell
ipconfig /flushdns
```

**Step 6: Inspect Hosts and DNS Suffixes**

Review the Hosts file and configured DNS suffixes.

**Step 7: Inspect VPN, Firewall, and Proxy Settings**

Check whether DNS requests are being redirected or blocked.

**Step 8: Apply the Corrective Action**

Correct the actual source of the failure instead of changing unrelated network settings.

**Step 9: Validate Resolution**

```powershell
Resolve-DnsName example.com
nslookup example.com
```

**Step 10: Document the Result**

Record the cause, corrective action, and validation results.

# 🗁 Best Practices

* Use approved DNS resolvers.
* Maintain accurate internal DNS records.
* Configure DHCP scopes with the correct DNS servers.
* Monitor DNS server availability and response times.
* Maintain proper DNS suffix configuration.
* Avoid unnecessary DNS server changes on domain-joined computers.
* Use DNS cache flushing for local cache-related problems.
* Review VPN DNS behavior when internal resources are inaccessible.
* Monitor DNS Client events when failures recur.
* Keep network infrastructure documentation current.
* Investigate intermittent DNS failures instead of relying on repeated restarts.

# 🗁 Quick Troubleshooting Checklist

* [ ] Confirm that the computer has network connectivity.
* [ ] Run `ipconfig /all`.
* [ ] Verify configured DNS server addresses.
* [ ] Test default gateway connectivity.
* [ ] Run `nslookup example.com`.
* [ ] Test DNS using `Resolve-DnsName`.
* [ ] Query another approved DNS resolver.
* [ ] Flush the Windows DNS cache.
* [ ] Inspect the Windows Hosts file.
* [ ] Verify DNS suffix configuration.
* [ ] Check DHCP-provided DNS settings.
* [ ] Inspect VPN DNS configuration.
* [ ] Review firewall and security rules.
* [ ] Check DNS Client event logs.
* [ ] Apply the appropriate corrective action.
* [ ] Verify internal and external hostname resolution.
* [ ] Document the root cause and resolution.

# 🗁 Conclusion

Windows DNS troubleshooting requires separating general network connectivity problems from name-resolution failures.

Start by verifying IP configuration and connectivity, then test the configured DNS resolver, inspect cached records, and investigate DNS suffixes, Hosts file entries, VPN policies, and firewall restrictions.

A structured diagnostic process helps identify whether the failure originates from the Windows computer, DNS server, or wider network infrastructure.

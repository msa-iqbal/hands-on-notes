# DNS in Windows

DNS (Domain Name System) translates human-readable domain names into IP addresses. Windows uses DNS to locate websites, servers, network services, and domain resources.

# 🗁 How DNS Works

When an application accesses a domain such as `example.com`, Windows typically performs these steps:

1. Checks its local DNS cache.
2. Checks the local hosts file.
3. Sends a DNS query to a configured DNS server if no local result is available.
4. Receives the DNS response.
5. Caches the result according to its TTL (Time to Live).

```text
Application
    |
    v
Windows DNS Client
    |
    v
DNS Cache
    |
    +---- Cache Hit ----> IP Address
    |
    +---- Cache Miss
              |
              v
        Configured DNS Server
              |
              v
          DNS Response
              |
              v
          IP Address
```

# 🗁 DNS Configuration

Windows obtains DNS server addresses through DHCP or uses manually configured addresses.

### 🖆 View DNS Configuration

```powershell
ipconfig /all
```

Find the `DNS Servers` field under the relevant network adapter.

### 🖆 View DNS Servers with PowerShell

```powershell
Get-DnsClientServerAddress
```

Display DNS server addresses for IPv4:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

### 🖆 Configure DNS Servers

Open PowerShell as Administrator:

```powershell
Set-DnsClientServerAddress `
  -InterfaceAlias "Ethernet" `
  -ServerAddresses ("1.1.1.1", "8.8.8.8")
```

Replace `Ethernet` with the actual network interface name.

To restore DNS configuration through DHCP:

```powershell
Set-DnsClientServerAddress `
  -InterfaceAlias "Ethernet" `
  -ResetServerAddresses
```

# 🗁 DNS Cache Management

Windows maintains a local DNS resolver cache to reduce repeated DNS queries.

### 🖆 Display DNS Cache

```powershell
ipconfig /displaydns
```

### 🖆 Clear DNS Cache

```powershell
ipconfig /flushdns
```

### 🖆 Register DNS Records

```powershell
ipconfig /registerdns
```

This requests registration of the computer's DNS records with its configured DNS server, commonly in Windows domain environments.

# 🗁 DNS Lookup Commands

### 🖆 nslookup

`nslookup` queries DNS servers to retrieve DNS information.

Look up a domain:

```powershell
nslookup example.com
```

Query a specific DNS server:

```powershell
nslookup example.com 8.8.8.8
```

Query an IPv4 address record:

```powershell
nslookup -type=A example.com
```

Query an IPv6 address record:

```powershell
nslookup -type=AAAA example.com
```

Query mail exchange records:

```powershell
nslookup -type=MX example.com
```

Query name server records:

```powershell
nslookup -type=NS example.com
```

### 🖆 Resolve-DnsName

PowerShell provides `Resolve-DnsName` for DNS queries.

```powershell
Resolve-DnsName example.com
```

Query a specific record type:

```powershell
Resolve-DnsName example.com -Type A
```

Query using a specific DNS server:

```powershell
Resolve-DnsName example.com -Server 1.1.1.1
```

Query mail exchange records:

```powershell
Resolve-DnsName example.com -Type MX
```

Query name server records:

```powershell
Resolve-DnsName example.com -Type NS
```

# 🗁 Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates an alias for another hostname |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification |
| PTR | Maps an IP address to a hostname |
| SRV | Identifies services and their connection details |
| SOA | Contains authoritative zone information |

# 🗁 Hosts File

Windows provides a local hosts file that maps hostnames to IP addresses without requiring a DNS query.

Location:

```text
C:\Windows\System32\drivers\etc\hosts
```

Open the file using Notepad with administrative privileges:

```powershell
Start-Process notepad.exe `
  -ArgumentList "C:\Windows\System32\drivers\etc\hosts" `
  -Verb RunAs
```

Example entries:

```text
127.0.0.1       localhost
192.168.1.10    server.local
192.168.1.20    development.local
```

After modifying the hosts file, clear the DNS cache:

```powershell
ipconfig /flushdns
```

# 🗁 DNS Troubleshooting

### 🖆 Check DNS Resolution

```powershell
nslookup example.com
```

Or:

```powershell
Resolve-DnsName example.com
```

### 🖆 Check Network Connectivity

```powershell
ping 8.8.8.8
```

This tests IP connectivity independently of DNS resolution.

### 🖆 Check DNS Server Connectivity

```powershell
Test-NetConnection 8.8.8.8 -Port 53
```

This tests TCP connectivity to port 53. DNS can also use UDP port 53.

### 🖆 Clear DNS Cache

```powershell
ipconfig /flushdns
```

### 🖆 Renew Network Configuration

```powershell
ipconfig /release
ipconfig /renew
```

### 🖆 Restart DNS Client Service

```powershell
Restart-Service Dnscache
```

Service restart behavior may depend on Windows version and service dependencies.

# 🗁 Common DNS Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Domain cannot be resolved | DNS server unavailable | Check DNS server configuration |
| Incorrect IP address returned | Stale DNS cache or incorrect record | Flush cache and verify DNS records |
| Websites fail but IP connectivity works | DNS resolution failure | Test with `nslookup` |
| Internal server cannot be resolved | Missing internal DNS record | Check internal DNS configuration |
| Slow name resolution | Unresponsive DNS server | Test an alternative DNS server |
| DNS configuration disappears | DHCP configuration changes | Review adapter and DHCP settings |

# 🗁 Practical Examples

### 🖆 Find the IP Address of a Domain

```powershell
Resolve-DnsName google.com -Type A
```

### 🖆 Find the Mail Server of a Domain

```powershell
Resolve-DnsName gmail.com -Type MX
```

### 🖆 Compare DNS Servers

```powershell
nslookup example.com 1.1.1.1
nslookup example.com 8.8.8.8
```

### 🖆 Inspect DNS Cache for a Domain

```powershell
Get-DnsClientCache |
  Where-Object Entry -Like "*example.com*"
```

### 🖆 Display DNS Configuration for All Adapters

```powershell
Get-DnsClientServerAddress |
  Format-Table InterfaceAlias, AddressFamily, ServerAddresses -AutoSize
```

# 🗁 Best Practices

* Use reliable DNS servers appropriate for the network environment.
* Use internal DNS servers for Active Directory environments.
* Avoid changing DNS settings without understanding DHCP and network policies.
* Clear the DNS cache when troubleshooting stale name resolution.
* Verify DNS records before changing production DNS configurations.
* Use `Resolve-DnsName` and `nslookup` to investigate DNS resolution problems.
* Keep the hosts file limited to necessary local mappings.

# Windows Network Not Working

Windows network connectivity problems occur when a computer cannot communicate with other devices, local network resources, or the internet.

A network failure may affect:

* Wired Ethernet connections.
* Wireless Wi-Fi connections.
* Local network communication.
* Internet access.
* VPN connectivity.
* Domain and Active Directory communication.
* Network printers and shared folders.

The objective of troubleshooting is to identify whether the problem originates from the physical connection, network adapter, IP configuration, DHCP, routing, DNS, firewall, proxy, or upstream network infrastructure.

# 🗁 Understanding Windows Network Connectivity

A typical Windows network connection follows this path:

```mermaid
flowchart TD
    A["Windows Application"] --> B["Windows TCP/IP Stack"]
    B --> C["Network Adapter"]
    C --> D["Switch or Wireless Access Point"]
    D --> E["Router or Gateway"]
    E --> F["Internet Service Provider"]
    F --> G["Internet Destination"]
```

Each layer must work correctly for successful communication.

# 🗁 Common Symptoms

| Symptom | Possible Cause |
|---|---|
| No network connection | Adapter disabled or disconnected |
| Ethernet cable unplugged | Cable, connector, or switch port issue |
| Wi-Fi cannot connect | Incorrect password, authentication, or driver issue |
| Connected but no internet | Gateway, routing, or ISP problem |
| Limited connectivity | DHCP or IP configuration issue |
| Self-assigned IP address | DHCP server unavailable |
| Local network works but internet does not | Gateway or upstream connectivity problem |
| Network disconnects repeatedly | Driver, power management, cable, or hardware issue |
| Shared folders inaccessible | SMB, firewall, permissions, or network profile |
| Domain resources unavailable | DNS, domain controller, or connectivity issue |

# 🗁 Initial Network Checks

Start with basic checks before changing Windows network settings.

### 🖆 Check Physical Connectivity

For Ethernet:

1. Verify that the Ethernet cable is connected securely.
2. Check link indicators on the computer and switch.
3. Test another known-working Ethernet cable.
4. Test another switch port.
5. Inspect the computer's Ethernet port for physical damage.

For Wi-Fi:

1. Confirm that Wi-Fi is enabled.
2. Verify that Airplane Mode is disabled.
3. Confirm the correct wireless network is selected.
4. Check whether other devices can connect to the same network.
5. Restart the wireless access point if necessary and authorized.

### 🖆 Check Network Adapter Status

Open Device Manager:

1. Press `Win + X`.
2. Select **Device Manager**.
3. Expand **Network adapters**.
4. Locate the Ethernet or Wi-Fi adapter.
5. Check for warning icons or disabled devices.

Alternatively, open Network Connections:

```powershell
ncpa.cpl
```

Verify that the required adapter is enabled.

# 🗁 Inspect Network Configuration

Use Command Prompt or PowerShell to inspect the current network configuration.

### 🖆 Display IP Configuration

```powershell
ipconfig
```

Display complete configuration:

```powershell
ipconfig /all
```

Important fields include:

| Field | Description |
|---|---|
| IPv4 Address | Assigned IPv4 address |
| Subnet Mask | Defines the local IPv4 network |
| Default Gateway | Router used for external networks |
| DHCP Enabled | Indicates whether DHCP is enabled |
| DHCP Server | DHCP server address |
| DNS Servers | Configured DNS resolver addresses |
| Physical Address | Network adapter MAC address |

### 🖆 Identify Common IP Configuration Problems

**Automatic Private IP Addressing (APIPA)**

An address in the `169.254.0.0/16` range usually indicates that Windows could not obtain an IPv4 address from DHCP.

Example:

```text
IPv4 Address: 169.254.25.10
Subnet Mask: 255.255.0.0
Default Gateway:
```

Possible causes:

* DHCP server unavailable.
* Network cable disconnected.
* Switch port problem.
* Wireless authentication failure.
* DHCP traffic blocked.
* Incorrect VLAN assignment.

**Missing Default Gateway**

A missing default gateway can prevent communication with external networks even when local network communication works.

**Incorrect Static IP Configuration**

A manually configured IP address may conflict with another device or belong to a different subnet.

# 🗁 Test Network Connectivity

Use a structured sequence to identify where communication fails.

### 🖆 Test the Local TCP/IP Stack

```powershell
ping 127.0.0.1
```

This tests the local IPv4 loopback interface.

### 🖆 Test the Computer's Assigned IP

```powershell
ipconfig
ping <your-ip-address>
```

This helps verify local TCP/IP configuration, although a successful ping alone does not prove that the physical adapter is functioning correctly.

### 🖆 Test the Default Gateway

```powershell
ping <gateway-ip-address>
```

Example:

```powershell
ping 192.168.1.1
```

If the gateway does not respond, investigate:

* Local network connectivity.
* VLAN configuration.
* Gateway availability.
* Firewall or ICMP filtering.

A failed ping does not always mean the gateway is unreachable because ICMP may be blocked.

### 🖆 Test Internet Connectivity by IP

```powershell
ping 1.1.1.1
```

If the gateway responds but an external IP address does not, investigate routing, upstream connectivity, or firewall restrictions.

### 🖆 Test DNS Resolution

```powershell
nslookup example.com
```

If IP connectivity works but DNS resolution fails, investigate DNS configuration.

### 🖆 Test an Application Port

```powershell
Test-NetConnection example.com -Port 443
```

This checks TCP connectivity to port 443.

A successful TCP test does not guarantee that the application or website is functioning correctly.

# 🗁 Network Troubleshooting Decision Flow

```mermaid
flowchart TD
    A["Network Not Working"] --> B["Check Cable or Wi-Fi"]
    B --> C{"Adapter Connected?"}
    C -->|No| D["Check Adapter, Driver and Physical Connection"]
    C -->|Yes| E["Run ipconfig /all"]
    E --> F{"Valid IP Configuration?"}
    F -->|No| G["Investigate DHCP or Static IP"]
    F -->|Yes| H["Test Default Gateway"]
    H --> I{"Gateway Reachable?"}
    I -->|No| J["Investigate Local Network and Routing"]
    I -->|Yes| K["Test External IP"]
    K --> L{"External IP Reachable?"}
    L -->|No| M["Investigate Router, Firewall and ISP"]
    L -->|Yes| N["Test DNS Resolution"]
    N --> O{"DNS Working?"}
    O -->|No| P["Troubleshoot DNS"]
    O -->|Yes| Q["Check Application, Proxy and Firewall"]
```

# 🗁 Restart Network Adapters

A network adapter may become unresponsive because of driver problems, power-state issues, or temporary configuration errors.

### 🖆 Using Network Connections

Open:

```powershell
ncpa.cpl
```

Then:

1. Right-click the affected adapter.
2. Select **Disable**.
3. Wait a few seconds.
4. Right-click it again.
5. Select **Enable**.

### 🖆 Using PowerShell

Run PowerShell as Administrator.

List adapters:

```powershell
Get-NetAdapter
```

Disable an adapter:

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Enable it again:

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

For Wi-Fi, use the actual adapter name displayed by `Get-NetAdapter`.

Disabling an adapter temporarily disconnects its network traffic. Avoid doing this through a remote session that depends on the same adapter.

# 🗁 Renew DHCP Configuration

When a computer receives an invalid or missing DHCP configuration, renew its lease.

Release the current DHCP lease:

```powershell
ipconfig /release
```

Request a new lease:

```powershell
ipconfig /renew
```

Refresh DNS cache:

```powershell
ipconfig /flushdns
```

Display the new configuration:

```powershell
ipconfig /all
```

If renewal fails, investigate DHCP server availability, VLAN assignment, relay configuration, and network connectivity.

# 🗁 Reset TCP/IP and Winsock

Windows networking may become unstable because of corrupted TCP/IP settings or Winsock catalog entries.

Open Command Prompt as Administrator.

Reset TCP/IP:

```powershell
netsh int ip reset
```

Reset Winsock:

```powershell
netsh winsock reset
```

Restart the computer after executing the commands.

These operations can affect custom network settings and third-party network software. Record important static IP, VPN, proxy, and network configurations before resetting.

# 🗁 Troubleshoot Network Drivers

A faulty, outdated, incompatible, or corrupted network driver can cause connectivity problems.

### 🖆 Update Network Driver

1. Open Device Manager.
2. Expand **Network adapters**.
3. Right-click the affected adapter.
4. Select **Update driver**.
5. Choose an available driver search option.

For business systems, prefer the driver supplied by the computer manufacturer or network adapter manufacturer.

### 🖆 Reinstall Network Driver

1. Download the correct driver package before removing the existing driver.
2. Open Device Manager.
3. Right-click the affected network adapter.
4. Select **Uninstall device**.
5. Confirm the removal.
6. Restart Windows.
7. Install the downloaded driver if Windows does not restore a suitable driver automatically.

Do not remove the driver package unless you have verified that a compatible replacement is available.

### 🖆 Roll Back a Driver

If connectivity stopped working immediately after a driver update:

1. Open Device Manager.
2. Open the adapter's Properties.
3. Select the **Driver** tab.
4. Choose **Roll Back Driver**, if available.
5. Restart the computer.

# 🗁 Check Network Services

Some Windows networking features depend on background services.

Open the Services console:

```powershell
services.msc
```

Check relevant services according to the affected feature:

| Service | Purpose |
|---|---|
| DHCP Client | Obtains and maintains DHCP configuration |
| DNS Client | Maintains DNS client functionality and cache |
| Network Connections | Manages network connections |
| Network Location Awareness | Identifies network configuration and location |
| WLAN AutoConfig | Manages Wi-Fi connections |
| Network List Service | Identifies connected networks |

Inspect service status using PowerShell:

```powershell
Get-Service Dhcp,Dnscache,NlaSvc,WlanSvc,netprofm
```

Not every service is required for every connection type. Do not change service startup settings without understanding the dependencies and Windows configuration.

# 🗁 Check Windows Firewall

Windows Defender Firewall can block network communication.

Display firewall profiles:

```powershell
Get-NetFirewallProfile
```

Check firewall rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Check whether a specific application or port is blocked.

Do not disable the firewall as a routine troubleshooting step. Instead, identify the relevant rule and create a narrowly scoped exception when justified.

# 🗁 Check Network Profile

Windows classifies network connections into profiles such as:

* DomainAuthenticated
* Private
* Public

Display the active network profile:

```powershell
Get-NetConnectionProfile
```

A restrictive Public profile may block discovery or file sharing that is permitted under an approved Private or Domain policy.

Change a network category only when the network is trusted and the change is authorized.

Example:

```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

Do not mark an untrusted public network as Private.

# 🗁 Check Proxy Configuration

Incorrect proxy settings can prevent applications from accessing the internet even when basic network connectivity works.

Display WinHTTP proxy configuration:

```powershell
netsh winhttp show proxy
```

Reset the WinHTTP proxy only when the existing configuration is confirmed to be incorrect and no organizational proxy is required:

```powershell
netsh winhttp reset proxy
```

Also inspect:

**Settings → Network & internet → Proxy**

Check:

* Automatically detect settings.
* Use setup script.
* Use a proxy server.

Do not remove organization-managed proxy settings without authorization.

# 🗁 Check VPN Interference

A VPN client can modify routing tables, DNS settings, firewall rules, and network adapter configuration.

Display active network routes:

```powershell
route print
```

Display active connections:

```powershell
Get-NetIPConfiguration
```

Investigate:

* VPN connection status.
* VPN-assigned IP addresses.
* DNS servers supplied by the VPN.
* Default route changes.
* Split-tunnel configuration.
* VPN client errors.
* Conflicting local and remote subnets.

Disconnect the VPN temporarily only when permitted and when doing so will not interrupt required organizational access.

# 🗁 Reset Network Settings Through Windows Settings

Windows provides a Network Reset feature that reinstalls network adapters and restores many networking components to their default configuration.

Open:

**Settings → Network & internet → Advanced network settings → Network reset**

Then:

1. Review the reset information.
2. Select **Reset now**.
3. Confirm the operation.
4. Allow Windows to restart.
5. Reconnect to Wi-Fi if necessary.
6. Reconfigure VPN and other required network software.

Network Reset can remove or alter VPN clients, virtual adapters, custom IP configurations, and other network settings.

Use it after targeted troubleshooting rather than as the first step.

# 🗁 Advanced Network Diagnostics

### 🖆 Display Adapter Configuration

```powershell
Get-NetIPConfiguration
```

### 🖆 Display IP Addresses

```powershell
Get-NetIPAddress
```

### 🖆 Display DNS Server Configuration

```powershell
Get-DnsClientServerAddress
```

### 🖆 Display Routing Table

```powershell
route print
```

### 🖆 Display ARP Cache

```powershell
arp -a
```

### 🖆 Display Active TCP Connections

```powershell
Get-NetTCPConnection
```

### 🖆 Test DNS Resolution

```powershell
Resolve-DnsName example.com
```

### 🖆 Test Gateway Connectivity

```powershell
Test-NetConnection 192.168.1.1
```

Replace the example gateway address with the actual default gateway.

# 🗁 Windows Network Diagnostic Tools

| Tool | Purpose |
|---|---|
| `ipconfig` | Inspect and manage IP configuration |
| `ping` | Test ICMP connectivity |
| `tracert` | Trace the route to a destination |
| `pathping` | Analyze route latency and packet loss |
| `nslookup` | Diagnose DNS resolution |
| `Resolve-DnsName` | Perform DNS queries through PowerShell |
| `Test-NetConnection` | Test network and TCP connectivity |
| `netstat` | Display network connections and listening ports |
| `route` | Inspect and manage routing |
| `arp` | Inspect the IPv4 neighbor cache |
| `netsh` | Configure and diagnose Windows networking |
| `Get-NetAdapter` | Inspect network adapters |

# 🗁 Troubleshooting Workflow

Follow this workflow when diagnosing a Windows network failure.

### 🖆 Step 1: Identify the Scope

Determine whether the problem affects:

* One application.
* One Windows computer.
* Multiple computers.
* One network segment.
* The entire office network.
* Internet connectivity only.
* Local network connectivity only.

Compare the affected computer with a known-working computer on the same network.

### 🖆 Step 2: Inspect Physical Connectivity

Check:

* Ethernet cable.
* Switch port.
* Wi-Fi signal.
* Adapter status.
* Network link indicators.
* Physical adapter condition.

### 🖆 Step 3: Inspect IP Configuration

Run:

```powershell
ipconfig /all
```

Verify the IP address, subnet mask, default gateway, DHCP status, and DNS servers.

### 🖆 Step 4: Test Network Layers

Run:

```powershell
ping 127.0.0.1
ping <gateway-ip>
ping 1.1.1.1
nslookup example.com
```

Interpret the results to isolate the failure.

### 🖆 Step 5: Investigate Windows Configuration

Check:

* Network adapter driver.
* DHCP Client service.
* DNS Client service.
* Firewall profile and rules.
* Proxy configuration.
* VPN configuration.
* Network profile.

### 🖆 Step 6: Apply a Targeted Fix

Change only the configuration related to the identified problem.

Avoid performing multiple resets simultaneously because doing so makes it difficult to identify the actual cause.

### 🖆 Step 7: Validate Connectivity

Repeat the original failed tests.

Confirm:

* The computer receives the expected IP configuration.
* The default gateway is reachable.
* DNS resolution works.
* Required application ports are accessible.
* Local network resources work.
* Internet access is restored.

### 🖆 Step 8: Document the Incident

Record:

* Reported symptoms.
* Affected computer and user.
* Network adapter details.
* IP configuration.
* Diagnostic results.
* Root cause.
* Corrective actions.
* Final validation results.

# 🗁 Common Problems and Solutions

| Problem | Recommended Investigation |
|---|---|
| Ethernet disconnected | Inspect cable, switch port, and adapter |
| Wi-Fi authentication failure | Verify credentials, security mode, and access point |
| APIPA address | Investigate DHCP connectivity |
| Duplicate IP address | Identify conflicting static or DHCP assignments |
| Gateway unreachable | Check local network, VLAN, and gateway |
| Internet unavailable | Test upstream routing and ISP connectivity |
| DNS failure | Check DNS servers and resolver connectivity |
| Slow network | Investigate signal strength, bandwidth, latency, and packet loss |
| Frequent disconnections | Inspect cable, adapter driver, power management, and hardware |
| VPN breaks connectivity | Inspect routes, DNS, and VPN configuration |
| Shared folders inaccessible | Check SMB connectivity, firewall, and permissions |
| Network works after restart | Investigate driver, power-state, and service issues |

# 🗁 Best Practices

* Maintain approved and up-to-date network drivers.
* Keep Windows updated through the organization's patch-management process.
* Use DHCP reservations or documented static IP assignments where appropriate.
* Maintain accurate network and VLAN documentation.
* Monitor DHCP and DNS server availability.
* Document gateway and DNS configuration.
* Avoid unnecessary network resets.
* Do not disable Windows Firewall to solve connectivity problems.
* Keep VPN and proxy configurations consistent with organizational policies.
* Maintain spare Ethernet cables and compatible network adapters.
* Investigate recurring disconnections rather than repeatedly restarting the computer.
* Record diagnostic results before making configuration changes.

# 🗁 Quick Troubleshooting Checklist

* [ ] Confirm the affected network connection type.
* [ ] Inspect Ethernet or Wi-Fi connectivity.
* [ ] Verify the network adapter is enabled.
* [ ] Check Device Manager for driver problems.
* [ ] Run `ipconfig /all`.
* [ ] Verify IP address and subnet mask.
* [ ] Verify default gateway and DNS servers.
* [ ] Test the local TCP/IP stack.
* [ ] Test default gateway connectivity.
* [ ] Test external IP connectivity.
* [ ] Test DNS resolution.
* [ ] Inspect DHCP and network services.
* [ ] Check firewall and network profile.
* [ ] Inspect proxy and VPN settings.
* [ ] Apply a targeted corrective action.
* [ ] Restart Windows if required.
* [ ] Verify local network and internet access.
* [ ] Document the root cause and resolution.

# 🗁 Conclusion

Windows network troubleshooting should follow a structured, layer-by-layer approach. Begin with physical connectivity, inspect adapter and IP configuration, test the gateway and external connectivity, and then investigate DNS, firewall, proxy, VPN, and Windows networking components.

A systematic process reduces unnecessary configuration changes and helps identify the actual source of connectivity failures.

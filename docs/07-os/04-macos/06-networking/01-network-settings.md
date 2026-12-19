# macOS Network Settings

macOS provides built-in networking capabilities for connecting to wired, wireless, and virtual networks.

Network settings control how a Mac communicates with other devices and accesses local networks and the internet.

Network configuration includes:

* Wi-Fi connections.
* Ethernet connections.
* IP addressing.
* Subnet masks and network prefixes.
* Default gateways.
* DNS resolvers.
* DHCP configuration.
* Proxy settings.
* VPN connections.
* Network service ordering.
* Firewall and network security settings.

macOS provides graphical network configuration through System Settings and command-line management through utilities such as `networksetup`, `scutil`, `ifconfig`, and `ipconfig`.

# 🗁 macOS Network Architecture

macOS uses a networking stack built on the XNU kernel and BSD networking components.

A simplified architecture:

```text
+--------------------------------------+
|           Applications               |
|                                      |
|  Browsers | SSH | Email | Services   |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|        User-Space Networking         |
|                                      |
|  Network Framework                   |
|  System Configuration                |
|  DNS Resolution                      |
|  Network Extensions                  |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          XNU Kernel                   |
|                                      |
|  BSD Networking                      |
|  TCP/IP                              |
|  Routing                             |
|  Network Interfaces                  |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          Network Hardware            |
|                                      |
|  Wi-Fi | Ethernet | Bluetooth        |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|       Local Network / Internet       |
+--------------------------------------+
```

# 🗁 Opening Network Settings

Network settings are managed through System Settings.

To open them:

1. Open the Apple menu.
2. Select System Settings.
3. Select Network.

The exact appearance and navigation may differ between macOS versions.

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["Network Settings"]

    B --> C["Wi-Fi"]
    B --> D["Ethernet"]
    B --> E["VPN"]
    B --> F["Firewall"]

    C --> G["Wireless Network Configuration"]
    D --> H["Wired Network Configuration"]
    E --> I["VPN Connection Management"]
    F --> J["Network Traffic Protection"]

    G --> K["IP Address and DNS"]
    H --> K
    I --> L["Secure Network Connection"]
    J --> M["Control Incoming Connections"]

    K --> N["Network Connectivity"]
    L --> N
    M --> N
```

The Network interface provides access to available network services and their configuration.

# 🗁 Network Services

A network service represents a configured network connection method.

Common network services include:

* Wi-Fi.
* Ethernet.
* USB Ethernet adapters.
* Thunderbolt network adapters.
* VPN connections.
* Other supported network interfaces.

A service combines an interface with its network configuration.

For example, a Wi-Fi service may use DHCP to obtain an IP address automatically.

An Ethernet service may use a manually configured static IP address.

# 🗁 Wi-Fi Configuration

Wi-Fi allows a Mac to connect to wireless networks using IEEE 802.11 standards.

To connect:

1. Open System Settings.
2. Select Wi-Fi.
3. Enable Wi-Fi.
4. Select an available wireless network.
5. Enter its password when required.

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["Wi-Fi Settings"]

    B --> C["Available Wi-Fi Networks"]
    C --> D["Select Network"]

    D --> E{"Network Security"}

    E -->|Secured| F["Enter Wi-Fi Password"]
    E -->|Open| G["Connect to Network"]

    F --> H["Authenticate"]
    H --> G

    G --> I["Obtain IP Address"]
    I --> J["Establish Network Connection"]
    J --> K["Internet Access"]
```

Wi-Fi configuration commonly includes:

| Setting | Description |
|---|---|
| Network Name | Wireless network SSID |
| Security | Authentication and encryption method |
| Password | Network authentication credential |
| IP Address | Address assigned to the Mac |
| Router | Default gateway |
| DNS | Domain name resolution servers |

The actual options depend on the wireless network and macOS version.

# 🗁 Wi-Fi Security

Modern wireless networks commonly use WPA2 or WPA3 security.

| Security Standard | Description |
|---|---|
| WPA2-Personal | Uses a pre-shared password |
| WPA3-Personal | Provides stronger password-based authentication |
| WPA2-Enterprise | Uses enterprise authentication mechanisms |
| WPA3-Enterprise | Provides enterprise-grade wireless security |

Avoid connecting to unknown or untrusted wireless networks when handling sensitive information.

# 🗁 Ethernet Configuration

Ethernet provides a wired network connection.

macOS supports built-in Ethernet ports on some models and external adapters on others.

Common Ethernet connection methods include:

* USB Ethernet.
* USB-C Ethernet.
* Thunderbolt Ethernet.
* Docking station Ethernet adapters.

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["Network Settings"]
    B --> C["Ethernet"]

    C --> D["Configure IPv4"]
    C --> E["Configure IPv6"]
    C --> F["DNS Settings"]
    C --> G["Proxy Settings"]

    D --> H["DHCP or Manual IP Address"]
    E --> I["Automatic or Manual IPv6"]
    F --> J["DNS Server Addresses"]
    G --> K["HTTP, HTTPS and SOCKS Proxies"]

    H --> L["Ethernet Connection"]
    I --> L
    J --> L
    K --> L

    L --> M["Network Connectivity"]
```

Ethernet generally provides a stable connection and can offer lower latency than wireless connections.

# 🗁 IP Address Configuration

An IP address identifies a device on an IP network.

macOS supports IPv4 and IPv6 addressing.

Example IPv4 address:

```text
192.168.1.100
```

Example IPv6 address:

```text
2001:db8:1234::100
```

An IP configuration normally includes:

| Parameter | Purpose |
|---|---|
| IP Address | Identifies the network interface |
| Subnet Mask | Defines the IPv4 network boundary |
| Router | Default gateway |
| DNS Servers | Resolve domain names |
| Search Domains | Provide DNS search suffixes |

# 🗁 DHCP Configuration

Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration to clients.

A DHCP server can assign:

* IP address.
* Subnet mask.
* Default gateway.
* DNS servers.
* Lease duration.

The typical DHCP process uses four messages:

```text
+------------------+
| DHCP Discover    |
+------------------+
         |
         v
+------------------+
| DHCP Offer       |
+------------------+
         |
         v
+------------------+
| DHCP Request     |
+------------------+
         |
         v
+------------------+
| DHCP Acknowledge |
+------------------+
```

This process is commonly called DORA.

Using DHCP is appropriate for most home and office networks.

# 🗁 Automatic and Manual IP Configuration

macOS supports automatic and manual IP configuration.

**Automatic configuration**

The interface obtains its network settings through DHCP.

Advantages:

* Minimal manual configuration.
* Centralized address management.
* Reduced configuration errors.
* Easier network administration.

**Manual configuration**

An administrator specifies the IP address and related parameters.

Example:

```text
IP Address:      192.168.1.50
Subnet Mask:     255.255.255.0
Router:          192.168.1.1
DNS Server:      1.1.1.1
```

Manual configuration is useful for servers, infrastructure devices, and environments requiring predictable addressing.

Avoid assigning an address already used by another device.

# 🗁 Configuring IPv4

In System Settings:

1. Open Network.
2. Select the network service.
3. Open its Details.
4. Select TCP/IP.
5. Choose the appropriate IPv4 configuration method.

Common configuration methods include:

| Method | Description |
|---|---|
| Using DHCP | Obtains configuration automatically |
| Using DHCP with manual address | Uses DHCP-related settings with a specified address |
| Manually | Configures network parameters directly |

The available options depend on the selected network service and macOS version.

# 🗁 Configuring IPv6

IPv6 provides a larger address space and additional networking capabilities.

Example IPv6 configuration:

```text
Address: 2001:db8:1234::100
Prefix:  64
Router:  fe80::1
```

IPv6 configuration may use:

* Automatic configuration.
* DHCPv6.
* Manual addressing.

IPv6 supports Stateless Address Autoconfiguration (SLAAC), allowing devices to configure addresses using router advertisements.

Inspect IPv6 addresses:

```zsh
ifconfig
```

Look for `inet6` entries.

# 🗁 Default Gateway

A default gateway is the router used to reach destinations outside the local network.

For example:

```text
Mac:
192.168.1.100

Gateway:
192.168.1.1

Remote Destination:
8.8.8.8
```

If the destination is outside the local subnet, the Mac forwards traffic through its configured route.

Inspect the IPv4 default route:

```zsh
route -n get default
```

Display the routing table:

```zsh
netstat -rn
```

# 🗁 DNS Configuration

Domain Name System (DNS) translates domain names into IP addresses.

For example:

```text
example.com
      |
      v
DNS Resolver
      |
      v
93.184.216.34
```

macOS can obtain DNS configuration through DHCP or use manually configured DNS servers.

Common public DNS resolvers include:

| Provider | IPv4 Address |
|---|---|
| Cloudflare | `1.1.1.1` |
| Google | `8.8.8.8` |
| Quad9 | `9.9.9.9` |

Configure DNS through:

1. System Settings.
2. Network.
3. Select the network service.
4. Open Details.
5. Select DNS.

DNS configuration can also be inspected using:

```zsh
scutil --dns
```

# 🗁 DNS Search Domains

DNS search domains allow short hostnames to be resolved using configured domain suffixes.

For example, if the search domain is:

```text
example.local
```

A lookup for:

```text
server01
```

may be attempted as:

```text
server01.example.local
```

Search domains are useful in managed enterprise networks.

macOS may use multiple DNS resolvers and scoped DNS configurations.

# 🗁 Proxy Configuration

A proxy server acts as an intermediary between a client and another network destination.

macOS supports several proxy configuration methods.

| Proxy Type | Purpose |
|---|---|
| HTTP Proxy | Handles HTTP traffic |
| HTTPS Proxy | Handles HTTPS proxy connections |
| SOCKS Proxy | Provides general-purpose proxy transport |
| Automatic Proxy Configuration | Uses a PAC configuration file |
| Automatic Proxy Discovery | Discovers proxy settings automatically |

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["Network Settings"]
    B --> C["Network Details"]
    C --> D["Proxies Configuration"]

    D --> E["Web Proxy (HTTP)"]
    D --> F["Secure Web Proxy (HTTPS)"]
    D --> G["SOCKS Proxy"]
    D --> H["Automatic Proxy Configuration"]
    D --> I["Automatic Proxy Discovery"]

    E --> J["Proxy Server Address and Port"]
    F --> J
    G --> J
    H --> K["Proxy Configuration URL"]
    I --> L["Discover Proxy Automatically"]

    J --> M["Apply Proxy Settings"]
    K --> M
    L --> M

    M --> N["Route Network Traffic Through Proxy"]
```

Proxy settings are configured under the network service's Details and Proxies options.

# 🗁 Proxy Auto-Configuration

A Proxy Auto-Configuration (PAC) file contains JavaScript logic that determines which proxy should be used for a requested URL.

Example PAC function:

```javascript
function FindProxyForURL(url, host) {
    if (isPlainHostName(host)) {
        return "DIRECT";
    }

    return "PROXY proxy.example.com:8080";
}
```

This example sends requests for plain hostnames directly and routes other requests through a proxy.

PAC files are commonly used in corporate environments.

# 🗁 VPN Configuration

A Virtual Private Network (VPN) creates a protected network connection through another network.

VPNs are used for:

* Remote access.
* Secure communication.
* Accessing private company resources.
* Connecting remote offices.
* Protecting traffic on untrusted networks.

macOS supports VPN configurations through built-in networking capabilities and compatible third-party applications.

Available VPN technologies depend on the macOS version and VPN provider.

Common VPN technologies include:

* IKEv2/IPsec.
* L2TP/IPsec on supported legacy configurations.
* WireGuard through compatible software.
* OpenVPN through compatible software.

# 🗁 Network Service Order

A Mac can have multiple network services configured simultaneously.

For example:

* Wi-Fi.
* Ethernet.
* VPN.
* Thunderbolt networking.

Service order determines the preferred network service when multiple services are available.

This can affect which connection macOS uses to reach a destination.

Service ordering is particularly relevant when:

* Ethernet and Wi-Fi are connected simultaneously.
* A VPN is active.
* Multiple network interfaces have valid routes.
* Different interfaces provide access to separate networks.

The exact routing decision also depends on the routing table and network configuration.

# 🗁 Network Locations

Network locations allow different network configurations to be maintained for different environments.

For example:

| Location | Typical Configuration |
|---|---|
| Office | Corporate Ethernet, DNS, proxy |
| Home | Private Wi-Fi and DHCP |
| Laboratory | Static IP configuration |
| Travel | Wireless and VPN configuration |

Network location management is available through the network configuration interface and `networksetup`, depending on the macOS version.

# 🗁 Inspecting Network Interfaces

The `ifconfig` command displays network interface information.

```zsh
ifconfig
```

Display a specific interface:

```zsh
ifconfig en0
```

A typical interface may contain:

```text
en0:
    inet 192.168.1.100
    netmask 0xffffff00
    broadcast 192.168.1.255
    ether aa:bb:cc:dd:ee:ff
    status: active
```

The interface name depends on the hardware and system configuration.

Common interface names include:

| Interface | Typical Purpose |
|---|---|
| `en0` | Often Wi-Fi or Ethernet |
| `en1` | Additional network interface |
| `lo0` | Loopback interface |
| `bridge0` | Network bridge |
| `utun0` | Commonly used by tunnel interfaces |

Do not assume that `en0` is always Wi-Fi. Identify interfaces by inspecting their configuration and hardware association.

# 🗁 Displaying IP Configuration

Use `ipconfig` to inspect DHCP-related information.

Display the IPv4 address for an interface:

```zsh
ipconfig getifaddr en0
```

Display the DHCP packet associated with an interface:

```zsh
ipconfig getpacket en0
```

Inspect interface-related information:

```zsh
ipconfig
```

The `ipconfig` utility is not the same command as the Linux `ip` utility.

# 🗁 Inspecting Network Configuration with scutil

`scutil` provides access to macOS system configuration information.

Display DNS configuration:

```zsh
scutil --dns
```

Display proxy configuration:

```zsh
scutil --proxy
```

Display system configuration information:

```zsh
scutil
```

The interactive mode can be used to inspect configuration keys.

For example:

```text
show State:/Network/Global/IPv4
```

This can reveal global IPv4 network configuration maintained by the System Configuration framework.

# 🗁 Managing Network Services with networksetup

`networksetup` is a command-line utility for configuring macOS network services.

List network services:

```zsh
networksetup -listallnetworkservices
```

List available network hardware ports:

```zsh
networksetup -listallhardwareports
```

Display Wi-Fi information:

```zsh
networksetup -getairportnetwork en0
```

Display a network service's DNS servers:

```zsh
networksetup -getdnsservers Wi-Fi
```

Display a service's IPv4 configuration:

```zsh
networksetup -getinfo Wi-Fi
```

The service name must match the name shown by `networksetup -listallnetworkservices`.

Some operations require administrator privileges.

# 🗁 Changing DNS with networksetup

Display DNS configuration:

```zsh
networksetup -getdnsservers Wi-Fi
```

Set Cloudflare DNS:

```zsh
sudo networksetup -setdnsservers Wi-Fi 1.1.1.1 1.0.0.1
```

Set Google DNS:

```zsh
sudo networksetup -setdnsservers Wi-Fi 8.8.8.8 8.8.4.4
```

Use DHCP-provided DNS servers again:

```zsh
sudo networksetup -setdnsservers Wi-Fi Empty
```

Replace `Wi-Fi` with the actual network service name if it differs.

# 🗁 Changing IPv4 Configuration with networksetup

Set a static IPv4 address:

```zsh
sudo networksetup -setmanual \
  "Wi-Fi" \
  192.168.1.50 \
  255.255.255.0 \
  192.168.1.1
```

Return to DHCP:

```zsh
sudo networksetup -setdhcp "Wi-Fi"
```

Inspect the resulting configuration:

```zsh
networksetup -getinfo "Wi-Fi"
```

Make sure the static address is valid for the network and does not conflict with another device.

# 🗁 Wi-Fi Information from Terminal

macOS includes command-line utilities for inspecting wireless configuration.

Display the current Wi-Fi network:

```zsh
networksetup -getairportnetwork en0
```

List available Wi-Fi networks using the macOS Wi-Fi command-line utility:

```zsh
/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -s
```

The `airport` utility is deprecated on modern macOS versions and may be unavailable or restricted.

For current wireless diagnostics, prefer System Settings and supported diagnostic tools available in the installed macOS version.

# 🗁 Network Configuration Troubleshooting

When a Mac cannot access the network, troubleshoot the connection layer by layer.

**Step 1: Check the interface**

```zsh
ifconfig
```

Confirm that the expected interface exists and is active.

**Step 2: Check the IP address**

```zsh
ipconfig getifaddr en0
```

Confirm that the interface has a valid address.

**Step 3: Check the default gateway**

```zsh
route -n get default
```

Verify the configured gateway.

**Step 4: Test local network connectivity**

```zsh
ping -c 4 192.168.1.1
```

Replace the address with the actual gateway.

**Step 5: Test external IP connectivity**

```zsh
ping -c 4 1.1.1.1
```

**Step 6: Test DNS resolution**

```zsh
dig example.com
```

**Step 7: Inspect DNS configuration**

```zsh
scutil --dns
```

**Step 8: Inspect proxy configuration**

```zsh
scutil --proxy
```

This workflow helps distinguish between interface, addressing, routing, DNS, and proxy problems.

# 🗁 Common Network Problems

| Problem | Possible Cause |
|---|---|
| Wi-Fi cannot connect | Incorrect password or wireless authentication issue |
| No IP address | DHCP failure |
| Self-assigned IPv4 address | DHCP server unavailable |
| Local devices unreachable | Incorrect subnet or local routing |
| Internet inaccessible | Gateway or upstream connectivity failure |
| Domain names fail | DNS configuration problem |
| Some websites fail | Proxy, DNS, MTU, or routing issue |
| VPN cannot connect | Authentication or tunnel configuration problem |
| Ethernet unavailable | Adapter, cable, switch port, or driver issue |

A self-assigned IPv4 address in the `169.254.0.0/16` range commonly indicates that the interface did not obtain a DHCP lease.

# 🗁 Network Security Settings

Network security protects the Mac and its communications.

Important security mechanisms include:

* Firewall.
* VPN.
* Secure wireless authentication.
* DNS configuration.
* Proxy configuration.
* Application network permissions.
* Network extension controls.

macOS provides a built-in application firewall and additional network security capabilities.

Firewall configuration is managed separately from basic network interface settings.

# 🗁 Practical Exercises

1. Open System Settings and inspect Network.
2. Identify the active Wi-Fi or Ethernet service.
3. Display all network services using `networksetup`.
4. List available hardware ports.
5. Inspect network interfaces with `ifconfig`.
6. Find the IPv4 address of the active interface.
7. Identify the default gateway.
8. Inspect DHCP information.
9. Display DNS resolver configuration.
10. Inspect proxy settings.
11. Configure a test DNS resolver.
12. Restore DHCP-provided DNS configuration.
13. Switch a test network service between DHCP and manual IPv4 configuration.
14. Test connectivity to the local gateway.
15. Test connectivity to an external IP address.
16. Investigate a DNS resolution failure.
17. Compare Wi-Fi and Ethernet network services.
18. Inspect how a VPN changes the routing configuration.

# 🗁 Summary

macOS network settings control how a Mac connects to local networks and the internet.

Important configuration areas include:

* Wi-Fi and Ethernet.
* IPv4 and IPv6.
* DHCP and static addressing.
* Default gateways.
* DNS resolvers.
* Proxy configuration.
* VPN connections.
* Network services and locations.

Important command-line utilities include:

| Command | Purpose |
|---|---|
| `ifconfig` | Inspect network interfaces |
| `ipconfig` | Inspect IP and DHCP information |
| `networksetup` | Manage network services |
| `scutil` | Inspect system network configuration |
| `route` | Inspect and manage routing information |
| `netstat` | Display network statistics and routes |
| `ping` | Test network reachability |
| `dig` | Query DNS records |

Understanding macOS network settings is essential for configuring connections, diagnosing connectivity problems, and managing network access in home, office, and development environments.

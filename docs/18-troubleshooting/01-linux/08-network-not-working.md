# Linux Network Not Working

Linux network connectivity problems can prevent a system from accessing local network resources, communicating with other devices, or reaching the internet.

Network failures may originate from physical connectivity, network interface configuration, IP addressing, routing, DNS resolution, firewall rules, NetworkManager, or kernel-level driver problems.

This guide provides a systematic approach to diagnosing and resolving Linux network connectivity issues.

# 🗁 Common Symptoms

* No internet access despite an active network connection.
* Ethernet or Wi-Fi interface is unavailable.
* Network interface shows as disconnected.
* System cannot obtain an IP address through DHCP.
* Local network devices cannot communicate.
* Internet access works through an IP address but not domain names.
* Network connection repeatedly disconnects.
* NetworkManager fails to establish a connection.
* Network interface is detected but cannot transmit or receive packets.
* Connectivity disappears after reboot or system updates.

# 🗁 Understanding the Linux Network Stack

A typical Linux network connection involves several layers:

1. Physical connectivity: Ethernet cable, Wi-Fi radio, switch, or access point.
2. Network interface: Kernel driver and network device.
3. Link configuration: Interface state and link status.
4. IP configuration: IP address, subnet mask, and gateway.
5. Routing: Selecting the correct path for outgoing packets.
6. DNS resolution: Translating domain names into IP addresses.
7. Firewall: Allowing or blocking network traffic.
8. Application layer: Browser, SSH, package manager, and other applications.

A failure at any layer can affect network connectivity.

# 🗁 Network Troubleshooting Workflow

```mermaid
flowchart TD
    A["Network is not working"] --> B["Check physical connectivity"]
    B --> C["Check network interfaces"]
    C --> D{"Interface available?"}
    D -->|No| E["Check driver and hardware"]
    D -->|Yes| F["Check interface state"]
    F --> G["Check IP configuration"]
    G --> H{"Valid IP address?"}
    H -->|No| I["Troubleshoot DHCP or static IP"]
    H -->|Yes| J["Test default gateway"]
    J --> K{"Gateway reachable?"}
    K -->|No| L["Check subnet and routing"]
    K -->|Yes| M["Test external IP connectivity"]
    M --> N{"External IP reachable?"}
    N -->|No| O["Check router, firewall and upstream network"]
    N -->|Yes| P["Test DNS resolution"]
    P --> Q{"DNS working?"}
    Q -->|No| R["Troubleshoot DNS configuration"]
    Q -->|Yes| S["Check application and firewall"]
```

# 🗁 Step 1: Check Physical Connectivity

Before modifying Linux configuration, verify the physical network connection.

For Ethernet:

* Check whether the network cable is connected.
* Inspect Ethernet port link indicators.
* Try another known-good cable.
* Check the switch or router port.
* Confirm that the switch port is enabled.

For Wi-Fi:

* Confirm that Wi-Fi is enabled.
* Check airplane mode.
* Verify that the correct wireless network is selected.
* Confirm that the access point is operational.
* Check whether other devices can connect.

Inspect network interfaces:

```bash
ip link show
```

Check Ethernet link status:

```bash
sudo ethtool enp3s0
```

Replace `enp3s0` with the actual interface name.

Look for:

```text
Link detected: yes
```

If the output reports `Link detected: no`, investigate the cable, switch port, network adapter, or physical connection.

Install `ethtool` if necessary:

```bash
sudo apt update
sudo apt install ethtool
```

# 🗁 Step 2: Identify Network Interfaces

Linux uses predictable network interface names on most modern distributions.

Common names include:

| Interface | Description |
|---|---|
| `lo` | Loopback interface |
| `eth0` | Traditional Ethernet naming |
| `enp3s0` | PCI Ethernet interface |
| `ens33` | Predictable Ethernet interface |
| `wlan0` | Traditional wireless naming |
| `wlp2s0` | Predictable wireless interface |

Display network interfaces:

```bash
ip link show
```

Display interface addresses:

```bash
ip addr show
```

Display a concise interface overview:

```bash
ip -br link
ip -br addr
```

Example:

```text
lo       UNKNOWN   127.0.0.1/8
enp3s0   UP        192.168.1.105/24
wlp2s0   DOWN
```

This output indicates that the Ethernet interface has an IP address, while the wireless interface is down.

# 🗁 Step 3: Check Interface Status

An interface must be administratively enabled before it can normally communicate.

Check interface status:

```bash
ip link show enp3s0
```

Bring an interface up:

```bash
sudo ip link set enp3s0 up
```

Bring an interface down:

```bash
sudo ip link set enp3s0 down
```

Check its status again:

```bash
ip link show enp3s0
```

The `UP` flag indicates that the interface is administratively enabled. It does not necessarily mean that the physical link or network connectivity is working.

# 🗁 Step 4: Check IP Configuration

An incorrect or missing IP configuration can prevent network communication.

Display assigned IP addresses:

```bash
ip addr show
```

Check the address of a specific interface:

```bash
ip -4 addr show dev enp3s0
```

A typical private IPv4 address looks like:

```text
inet 192.168.1.105/24
```

Common private IPv4 ranges:

| Range | Network |
|---|---|
| `10.0.0.0/8` | Private |
| `172.16.0.0/12` | Private |
| `192.168.0.0/16` | Private |

An address in the `169.254.0.0/16` range is link-local IPv4. It commonly appears when a DHCP client cannot obtain a usable lease.

### 🖆 Check the Default Gateway

Display the routing table:

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev enp3s0
192.168.1.0/24 dev enp3s0 proto kernel scope link
```

The default gateway is `192.168.1.1`.

Test gateway connectivity:

```bash
ping -c 4 192.168.1.1
```

If the gateway is unreachable, investigate:

* Incorrect IP address.
* Incorrect subnet prefix.
* Missing or incorrect gateway.
* VLAN mismatch.
* Cable or Wi-Fi connectivity.
* Router or firewall configuration.

A failed ping alone does not prove that the gateway is unavailable because ICMP traffic may be filtered.

# 🗁 Step 5: Troubleshoot DHCP Problems

DHCP automatically assigns network configuration, including:

* IP address.
* Subnet mask or prefix.
* Default gateway.
* DNS servers.
* Lease duration.

Check whether the interface received an address:

```bash
ip addr show enp3s0
```

Inspect NetworkManager connection status:

```bash
nmcli device status
```

Reconnect through NetworkManager:

```bash
nmcli connection show
```

Identify the appropriate connection profile, then bring it up:

```bash
sudo nmcli connection up "Wired connection 1"
```

For systems using the ISC DHCP client, a lease can be requested with:

```bash
sudo dhclient -v enp3s0
```

Check the DHCP client availability before using this command:

```bash
command -v dhclient
```

Some distributions use NetworkManager or systemd-networkd instead of a standalone DHCP client. Avoid running competing DHCP clients on the same interface.

Inspect DHCP-related logs:

```bash
journalctl -b | grep -i dhcp
```

Common DHCP problems include:

* DHCP server unavailable.
* DHCP address pool exhausted.
* VLAN mismatch.
* Incorrect DHCP relay configuration.
* MAC address filtering.
* NetworkManager connection profile problems.

# 🗁 Step 6: Check Routing Configuration

A system may have a valid IP address but still be unable to access external networks because its routing table is incorrect.

Display routes:

```bash
ip route
```

Inspect IPv4 routes:

```bash
ip -4 route
```

Inspect IPv6 routes:

```bash
ip -6 route
```

Check which route Linux selects for an external destination:

```bash
ip route get 1.1.1.1
```

A default route can be added temporarily for troubleshooting:

```bash
sudo ip route add default via 192.168.1.1 dev enp3s0
```

Replace the gateway and interface with the correct values.

Remove an incorrect default route:

```bash
sudo ip route del default
```

These commands modify runtime routing configuration. Persistent routing should be configured through the network manager used by the distribution.

# 🗁 Step 7: Test Internet Connectivity

Test connectivity using a public IP address:

```bash
ping -c 4 1.1.1.1
```

Another test:

```bash
ping -c 4 8.8.8.8
```

Interpret the results:

| Result | Possible cause |
|---|---|
| Gateway unreachable | Local network or routing problem |
| Gateway reachable, external IP unreachable | Router, upstream network, or firewall issue |
| External IP reachable, domain unavailable | DNS problem |
| Ping fails but other services work | ICMP filtering or destination policy |

Use `curl` to test HTTPS connectivity:

```bash
curl -I --connect-timeout 10 https://example.com
```

This helps distinguish general IP connectivity from ICMP-specific problems.

# 🗁 Step 8: Troubleshoot DNS Problems

DNS translates domain names into IP addresses.

Check DNS configuration:

```bash
resolvectl status
```

Check the resolver configuration:

```bash
cat /etc/resolv.conf
```

Test DNS resolution:

```bash
getent hosts example.com
```

Use `dig` for detailed DNS queries:

```bash
dig example.com
```

Query a specific DNS server:

```bash
dig @1.1.1.1 example.com
```

Install DNS diagnostic utilities if necessary:

```bash
sudo apt update
sudo apt install dnsutils
```

For systems using systemd-resolved, restart the resolver:

```bash
sudo systemctl restart systemd-resolved
```

Flush the DNS cache:

```bash
sudo resolvectl flush-caches
```

If DNS servers are incorrect, inspect the active network manager configuration rather than permanently editing a generated `/etc/resolv.conf` file.

# 🗁 Step 9: Check NetworkManager

NetworkManager manages network connections on many desktop Linux distributions.

Check service status:

```bash
systemctl status NetworkManager
```

Start the service:

```bash
sudo systemctl start NetworkManager
```

Enable it at boot:

```bash
sudo systemctl enable NetworkManager
```

Restart the service:

```bash
sudo systemctl restart NetworkManager
```

Inspect devices:

```bash
nmcli device status
```

Inspect connection profiles:

```bash
nmcli connection show
```

Show active connections:

```bash
nmcli connection show --active
```

Check NetworkManager logs:

```bash
journalctl -u NetworkManager -b
```

### 🖆 Enable Wi-Fi

Check Wi-Fi radio status:

```bash
nmcli radio wifi
```

Enable Wi-Fi:

```bash
nmcli radio wifi on
```

List available wireless networks:

```bash
nmcli device wifi list
```

Connect to a wireless network:

```bash
nmcli device wifi connect "WiFi-SSID" password "your-password"
```

Replace the example SSID and password with the actual credentials. Avoid exposing real passwords in shell history or shared diagnostic output.

# 🗁 Step 10: Check Wireless Hardware and Drivers

If a wireless adapter is missing or unavailable, inspect the hardware and driver state.

List wireless devices:

```bash
iw dev
```

Check wireless radio blocking:

```bash
rfkill list
```

Unblock Wi-Fi:

```bash
sudo rfkill unblock wifi
```

Check PCI network devices:

```bash
lspci -nnk | grep -A3 -i network
```

Check USB network adapters:

```bash
lsusb
```

Inspect kernel messages:

```bash
sudo dmesg | grep -iE 'wifi|wlan|wireless|firmware'
```

Check loaded kernel modules:

```bash
lsmod
```

Identify the kernel driver in use:

```bash
sudo lshw -C network
```

A missing firmware file, unsupported chipset, or incompatible kernel module can prevent a network adapter from working.

Inspect firmware-related messages:

```bash
journalctl -k -b | grep -i firmware
```

Install the appropriate firmware package for the distribution and adapter. Package names depend on the hardware vendor and Linux release.

# 🗁 Step 11: Check Firewall Rules

Firewall rules may block outbound connections, DNS, DHCP, or other network traffic.

Check UFW status:

```bash
sudo ufw status verbose
```

Inspect nftables rules:

```bash
sudo nft list ruleset
```

For systems using iptables:

```bash
sudo iptables -L -n -v
```

Check whether a specific service or port is reachable:

```bash
nc -vz example.com 443
```

Install Netcat if necessary:

```bash
sudo apt install netcat-openbsd
```

Do not disable the firewall indiscriminately. Identify the rule responsible for blocking traffic and make the smallest necessary change.

# 🗁 Step 12: Inspect Network Configuration

Different Linux distributions use different network configuration systems.

Common network managers include:

* NetworkManager.
* systemd-networkd.
* Netplan.
* ifupdown.

Check which services are running:

```bash
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
```

Inspect Netplan configuration:

```bash
ls -l /etc/netplan/
```

Display configuration files:

```bash
sudo cat /etc/netplan/*.yaml
```

Validate Netplan configuration:

```bash
sudo netplan generate
```

Apply Netplan configuration:

```bash
sudo netplan apply
```

For remote systems, use a recovery method such as `netplan try` when supported, so an incorrect configuration does not permanently disconnect the system.

Example DHCP configuration:

```yaml
network:
  version: 2
  ethernets:
    enp3s0:
      dhcp4: true
```

Example static IPv4 configuration:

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
```

Replace the example interface, IP address, gateway, and DNS servers with values appropriate for the network.

# 🗁 Step 13: Inspect Kernel and Network Logs

Kernel messages can reveal network adapter failures, driver problems, firmware errors, and link-state changes.

Display recent kernel messages:

```bash
sudo dmesg | tail -n 100
```

Search for network-related messages:

```bash
sudo dmesg | grep -iE 'network|ethernet|wifi|wlan|firmware|link'
```

Inspect system logs:

```bash
journalctl -b -p warning
```

Inspect NetworkManager logs:

```bash
journalctl -u NetworkManager -b --no-pager
```

Follow kernel messages in real time:

```bash
sudo journalctl -kf
```

Useful diagnostic messages include:

* Link is down.
* Firmware failed to load.
* DHCP request timed out.
* Network interface reset.
* Device disconnected.
* Carrier lost.

# 🗁 Step 14: Diagnose Packet Loss and Connectivity

Packet loss can cause slow connections, intermittent disconnections, and application timeouts.

Test packet loss:

```bash
ping -c 20 192.168.1.1
```

Test an external destination:

```bash
ping -c 20 1.1.1.1
```

Trace the network path:

```bash
tracepath example.com
```

Alternatively:

```bash
traceroute example.com
```

Install the required tools if missing:

```bash
sudo apt install iputils-tracepath traceroute
```

Interpretation:

* Loss to the gateway suggests a local network issue.
* Loss beyond the gateway may indicate upstream congestion or routing problems.
* A traceroute hop that does not respond does not necessarily indicate a broken route; routers may filter or deprioritize diagnostic packets.

# 🗁 Step 15: Restart Network Services

After identifying and correcting configuration problems, restart the relevant network service.

For NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

For systemd-networkd:

```bash
sudo systemctl restart systemd-networkd
```

For systemd-resolved:

```bash
sudo systemctl restart systemd-resolved
```

Restart only the service responsible for the affected component. Avoid restarting multiple competing network managers without understanding which one controls the interface.

# 🗁 Common Problems and Solutions

| Problem | Likely cause | Recommended action |
|---|---|---|
| No network interface | Driver or hardware issue | Inspect `lspci`, `lsusb`, and kernel logs |
| Interface is DOWN | Interface disabled | Bring it up with `ip link` |
| No IP address | DHCP failure | Inspect DHCP client and network manager |
| `169.254.x.x` address | DHCP lease unavailable | Check DHCP server and VLAN |
| Gateway unreachable | Local network configuration | Check subnet, cable, gateway, and VLAN |
| Internet IP unreachable | Routing or upstream problem | Inspect routes and router connectivity |
| IP works but domains fail | DNS issue | Inspect resolver configuration |
| Wi-Fi unavailable | Radio blocked or driver issue | Check `rfkill`, firmware, and drivers |
| Frequent disconnections | Signal, cable, driver, or power issue | Inspect logs and physical connectivity |
| Applications cannot connect | Firewall or application configuration | Inspect firewall rules and service ports |

# 🗁 Practical Troubleshooting Example

Consider a Linux desktop that has an active Ethernet connection but cannot access the internet.

Start by identifying the interface:

```bash
ip -br addr
```

Check the routing table:

```bash
ip route
```

Assume the interface is `enp3s0` and the gateway is `192.168.1.1`.

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

Test external IP connectivity:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
getent hosts google.com
```

Suppose the gateway and external IP are reachable, but DNS resolution fails.

Inspect DNS configuration:

```bash
resolvectl status
```

If the configured DNS server is incorrect or unavailable, correct the DNS settings through NetworkManager or the active network configuration system.

Finally, test again:

```bash
getent hosts google.com
curl -I https://example.com
```

This process isolates the issue without unnecessarily changing unrelated network settings.

# 🗁 Recommended Diagnostic Command Reference

| Command | Purpose |
|---|---|
| `ip link` | Display network interfaces |
| `ip addr` | Display IP addresses |
| `ip route` | Display routing table |
| `ip route get 1.1.1.1` | Show selected route |
| `ping` | Test IP connectivity |
| `ip neigh` | Display neighbor cache |
| `nmcli` | Manage NetworkManager |
| `resolvectl` | Inspect DNS resolver |
| `getent hosts` | Test name resolution |
| `dig` | Perform DNS queries |
| `ss -tulpen` | Inspect listening sockets |
| `ethtool` | Inspect Ethernet link settings |
| `iw` | Inspect wireless interfaces |
| `rfkill` | Inspect radio blocking |
| `lspci` | Identify PCI hardware |
| `lsusb` | Identify USB hardware |
| `dmesg` | Inspect kernel messages |
| `journalctl` | Inspect system logs |
| `nft` | Inspect nftables rules |
| `tcpdump` | Capture network packets |
| `tracepath` | Trace network paths |

# 🗁 Best Practices

* Start troubleshooting from the physical layer and proceed upward.
* Record the original network configuration before changing it.
* Identify the active network manager before modifying configuration files.
* Avoid running multiple network managers on the same interface.
* Use `ip` and `nmcli` for structured diagnostics.
* Check DHCP leases and routing information before changing DNS.
* Do not permanently modify generated configuration files.
* Avoid disabling firewall protection as a general troubleshooting method.
* Use packet captures when ordinary diagnostics cannot identify the problem.
* Verify connectivity after each configuration change.
* Keep network adapter drivers and firmware compatible with the installed kernel.
* Document the root cause and final corrective action.

# 🗁 Troubleshooting Checklist

* [ ] Physical Ethernet or Wi-Fi connection checked.
* [ ] Network interface detected.
* [ ] Interface administratively enabled.
* [ ] Driver and firmware verified.
* [ ] Valid IP address assigned.
* [ ] Subnet configuration verified.
* [ ] Default gateway configured.
* [ ] Gateway connectivity tested.
* [ ] External IP connectivity tested.
* [ ] DNS resolution tested.
* [ ] NetworkManager or systemd-networkd checked.
* [ ] Firewall rules inspected.
* [ ] Kernel and system logs reviewed.
* [ ] Corrective action applied.
* [ ] Network connectivity verified.

# 🗁 Conclusion

Linux network troubleshooting should follow a structured, layer-by-layer diagnostic process.

Begin with physical connectivity and interface detection, then verify IP addressing, DHCP, routing, DNS, firewall rules, and network services.

Using tools such as `ip`, `nmcli`, `ping`, `dig`, `ethtool`, `journalctl`, and `tcpdump` makes it possible to identify the actual failure instead of applying random configuration changes.

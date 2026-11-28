# Linux Network Interfaces

A network interface is a hardware or software component that allows a Linux system to communicate with other devices over a network.

Network interfaces provide connectivity through technologies such as:

* Ethernet.
* Wi-Fi.
* Loopback.
* Virtual Ethernet.
* VPN tunnels.
* Bridge interfaces.
* VLAN interfaces.

Linux represents network interfaces as devices that can be inspected and configured using command-line tools.

Understanding network interfaces is essential for configuring IP addresses, troubleshooting connectivity, managing routes, and administering Linux servers.

# 🗁 Types of Network Interfaces

### 🖆 Ethernet Interfaces

Ethernet interfaces provide wired network connectivity.

Examples:

```text
eth0
enp3s0
ens33
eno1
```

Modern Linux distributions commonly use predictable network interface names instead of traditional names such as `eth0`.

### 🖆 Wireless Interfaces

Wireless interfaces provide Wi-Fi connectivity.

Examples:

```text
wlan0
wlp2s0
wlo1
```

These interfaces connect to wireless access points.

### 🖆 Loopback Interface

The loopback interface allows a system to communicate with itself.

Its standard name is:

```text
lo
```

Its commonly used IPv4 address is:

```text
127.0.0.1
```

The IPv6 loopback address is:

```text
::1
```

The loopback interface is important for local services, application testing, and inter-process communication over network sockets.

### 🖆 Virtual Network Interfaces

Linux supports virtual interfaces created by software.

Common examples include:

| Interface | Purpose |
|---|---|
| `lo` | Loopback communication |
| `docker0` | Docker bridge networking |
| `veth*` | Virtual Ethernet pairs |
| `br0` | Network bridge |
| `tun0` | Layer 3 tunnel |
| `tap0` | Layer 2 tunnel |
| `wg0` | WireGuard interface |
| `virbr0` | Virtualization bridge |

These interfaces are commonly used by containers, virtual machines, VPNs, and software-defined networks.

# 🗁 Understand Network Interface Names

Linux network interface names can follow predictable naming conventions.

### 🖆 Traditional Interface Names

Older Linux systems commonly used:

```text
eth0
eth1
wlan0
wlan1
```

The names were often assigned according to the order in which devices were detected.

This could cause interface names to change when hardware configuration changed.

### 🖆 Predictable Network Interface Names

Modern Linux distributions commonly use names such as:

```text
enp3s0
ens33
eno1
wlp2s0
```

Common prefixes:

| Prefix | Meaning |
|---|---|
| `en` | Ethernet |
| `wl` | Wireless LAN |
| `ww` | Wireless WAN |
| `ib` | InfiniBand |

The remaining characters can describe hardware location or device information.

Examples:

* `enp3s0`: Ethernet device associated with PCI bus 3, slot 0.
* `ens33`: Ethernet device using a firmware-provided or slot-based identifier.
* `wlp2s0`: Wireless device associated with PCI bus 2, slot 0.

Exact naming depends on the device and system configuration.

# 🗁 List Network Interfaces

Linux provides several commands for inspecting network interfaces.

### 🖆 Using ip link

The `ip` command is part of the modern Linux networking utility suite.

List all network interfaces:

```bash
ip link
```

Display detailed interface information:

```bash
ip -details link show
```

List only interface names:

```bash
ip -brief link
```

Example:

```text
lo               UNKNOWN
enp3s0           UP
wlp2s0           DOWN
docker0          DOWN
```

The interface state provides information about its administrative and operational status.

### 🖆 Using ip address

Display IP addresses assigned to interfaces:

```bash
ip address
```

Short form:

```bash
ip addr
```

Display addresses in a compact format:

```bash
ip -brief address
```

Example:

```text
lo       UNKNOWN  127.0.0.1/8 ::1/128
enp3s0   UP       192.168.1.20/24
wlp2s0   DOWN
```

### 🖆 Using Network Interface Information in sysfs

Linux exposes network device information through the `/sys` filesystem.

List available interfaces:

```bash
ls /sys/class/net/
```

Inspect a specific interface:

```bash
ls /sys/class/net/enp3s0/
```

Read its MAC address:

```bash
cat /sys/class/net/enp3s0/address
```

Read its operational state:

```bash
cat /sys/class/net/enp3s0/operstate
```

Replace `enp3s0` with the actual interface name.

### 🖆 Using nmcli

On systems managed by NetworkManager, use `nmcli`.

Display network devices:

```bash
nmcli device status
```

Display device details:

```bash
nmcli device show
```

Display only connected devices:

```bash
nmcli -t -f DEVICE,TYPE,STATE device status
```

`nmcli` is especially useful on Ubuntu Desktop and other distributions using NetworkManager.

# 🗁 Understand Interface States

Network interfaces have administrative and operational states.

### 🖆 Administrative State

The administrative state indicates whether an interface has been enabled or disabled through configuration.

An interface can be:

* UP — administratively enabled.
* DOWN — administratively disabled.

Inspect an interface:

```bash
ip link show enp3s0
```

### 🖆 Operational State

The operational state provides information about whether the interface is operational.

Common states include:

| State | Meaning |
|---|---|
| `up` | Interface is operational |
| `down` | Interface is not operational |
| `unknown` | Operational state cannot be determined reliably |
| `dormant` | Waiting for an external event |
| `lowerlayerdown` | A lower-level interface is unavailable |

An interface marked `UP` administratively does not always mean that a physical network connection is working.

For example, an Ethernet interface can be enabled while its cable is disconnected.

### 🖆 Inspect Administrative and Operational State

```bash
ip -details link show enp3s0
```

For a physical Ethernet interface, check carrier status:

```bash
cat /sys/class/net/enp3s0/carrier
```

Typical values:

* `1` — Physical carrier detected.
* `0` — No physical carrier detected.

This file may not provide meaningful information for virtual interfaces.

# 🗁 Enable and Disable Network Interfaces

The `ip link` command can change the administrative state of an interface.

### 🖆 Enable an Interface

```bash
sudo ip link set enp3s0 up
```

### 🖆 Disable an Interface

```bash
sudo ip link set enp3s0 down
```

### 🖆 Verify Interface State

```bash
ip link show enp3s0
```

These changes are generally temporary and may be overwritten by a network management service or system restart.

Changing the interface used by your active SSH session can disconnect you from the server.

# 🗁 Inspect MAC Addresses

A MAC address is a link-layer identifier assigned to a network interface.

An Ethernet MAC address commonly contains six hexadecimal octets.

Example:

```text
00:1A:2B:3C:4D:5E
```

### 🖆 Display MAC Addresses

```bash
ip link
```

Display a specific interface:

```bash
ip link show enp3s0
```

Read the address from sysfs:

```bash
cat /sys/class/net/enp3s0/address
```

### 🖆 Display MAC Addresses with nmcli

```bash
nmcli -f GENERAL.DEVICE,GENERAL.HWADDR device show
```

### 🖆 Understand MAC Address Types

A MAC address can be:

* Universally administered — assigned by a manufacturer or administrator.
* Locally administered — configured locally, often for virtualization, privacy, or network testing.

A locally administered MAC address does not necessarily identify the original physical hardware.

# 🗁 Inspect Ethernet Link Information

The `ethtool` utility provides detailed information about supported Ethernet devices.

### 🖆 Install ethtool

Ubuntu and Debian:

```bash
sudo apt update
sudo apt install ethtool
```

Fedora:

```bash
sudo dnf install ethtool
```

Arch Linux:

```bash
sudo pacman -S ethtool
```

### 🖆 Display Ethernet Link Information

```bash
sudo ethtool enp3s0
```

Important fields include:

| Field | Description |
|---|---|
| Speed | Negotiated link speed |
| Duplex | Half or full duplex |
| Auto-negotiation | Whether automatic negotiation is enabled |
| Link detected | Whether a physical link is detected |

Example:

```text
Speed: 1000Mb/s
Duplex: Full
Auto-negotiation: on
Link detected: yes
```

The output depends on hardware and driver support.

### 🖆 Display Driver Information

```bash
sudo ethtool -i enp3s0
```

This displays information such as:

* Driver name.
* Driver version.
* Firmware version.
* Bus information.

### 🖆 Display Supported Link Modes

```bash
sudo ethtool enp3s0
```

Look for the `Supported link modes` and `Advertised link modes` sections.

These indicate which speeds and duplex modes the interface and its configuration support.

# 🗁 Understand Network Interface Statistics

Linux tracks network interface traffic and errors.

### 🖆 Display Interface Statistics

```bash
ip -s link
```

Display statistics for a specific interface:

```bash
ip -s link show enp3s0
```

Important counters include:

* RX — received packets.
* TX — transmitted packets.
* Errors — packets with errors.
* Dropped — packets discarded.
* Overrun — packets lost because of buffer limitations.

### 🖆 Inspect Detailed Statistics

```bash
ip -s -s link show enp3s0
```

The additional `-s` option displays more detailed statistics when supported.

### 🖆 Read Statistics from sysfs

```bash
cat /sys/class/net/enp3s0/statistics/rx_bytes
```

Received bytes:

```bash
cat /sys/class/net/enp3s0/statistics/rx_packets
```

Received packets:

```bash
cat /sys/class/net/enp3s0/statistics/tx_bytes
```

Transmitted bytes:

```bash
cat /sys/class/net/enp3s0/statistics/tx_packets
```

These counters are useful for monitoring network activity and diagnosing connectivity problems.

# 🗁 Configure Network Interfaces with NetworkManager

NetworkManager manages network devices and connection profiles.

It is commonly used on desktop Linux distributions.

### 🖆 Check NetworkManager Status

```bash
systemctl status NetworkManager
```

Start NetworkManager:

```bash
sudo systemctl start NetworkManager
```

Enable it at boot:

```bash
sudo systemctl enable NetworkManager
```

### 🖆 List Network Devices

```bash
nmcli device status
```

### 🖆 List Connection Profiles

```bash
nmcli connection show
```

### 🖆 Display Connection Details

```bash
nmcli connection show "Wired connection 1"
```

Replace the connection name with the actual profile name.

### 🖆 Bring a Connection Up

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Bring a Connection Down

```bash
sudo nmcli connection down "Wired connection 1"
```

These commands manage NetworkManager connection profiles rather than directly changing the underlying hardware configuration.

# 🗁 Configure Network Interfaces with systemd-networkd

`systemd-networkd` is another Linux network management service.

It is commonly used on servers and minimal Linux installations.

### 🖆 Check Service Status

```bash
systemctl status systemd-networkd
```

Start the service:

```bash
sudo systemctl start systemd-networkd
```

Enable it at boot:

```bash
sudo systemctl enable systemd-networkd
```

### 🖆 Understand Configuration Files

Network configuration files are commonly stored in:

```text
/etc/systemd/network/
```

Example configuration filename:

```text
10-ethernet.network
```

Example DHCP configuration:

```ini
[Match]
Name=enp3s0

[Network]
DHCP=yes
```

This configuration matches the `enp3s0` interface and enables DHCP.

Apply changes:

```bash
sudo systemctl restart systemd-networkd
```

Check the service logs:

```bash
journalctl -u systemd-networkd
```

Only one network management system should control a given interface at a time. Avoid configuring NetworkManager and systemd-networkd to manage the same interface simultaneously.

# 🗁 Configure Network Interfaces on Ubuntu

Ubuntu commonly uses Netplan as a configuration layer.

Netplan can generate configuration for NetworkManager or systemd-networkd.

### 🖆 Inspect Netplan Configuration

```bash
ls /etc/netplan/
```

Display configuration files:

```bash
sudo cat /etc/netplan/*.yaml
```

### 🖆 Understand DHCP Configuration

Example:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: true
```

This configuration enables IPv4 DHCP for `enp3s0`.

### 🖆 Apply Netplan Configuration

Validate and test the configuration:

```bash
sudo netplan try
```

Apply configuration:

```bash
sudo netplan apply
```

The `netplan try` command provides an opportunity to confirm a configuration before it is permanently accepted.

For remote servers, preserve a working recovery path before changing network settings.

# 🗁 Troubleshoot Network Interfaces

### 🖆 Problem: No Network Interface Is Visible

Inspect available interfaces:

```bash
ip link
```

Check kernel messages:

```bash
sudo dmesg | grep -i -E 'network|ethernet|wireless|firmware'
```

Check PCI network hardware:

```bash
lspci -nnk | grep -A 3 -i network
```

For USB network adapters:

```bash
lsusb
```

Possible causes:

* Missing drivers.
* Missing firmware.
* Hardware detection problems.
* Disabled devices.
* Unsupported hardware.

### 🖆 Problem: Ethernet Interface Is DOWN

Check:

```bash
ip link show enp3s0
```

Enable it if appropriate:

```bash
sudo ip link set enp3s0 up
```

Check physical carrier:

```bash
cat /sys/class/net/enp3s0/carrier
```

Inspect Ethernet information:

```bash
sudo ethtool enp3s0
```

Possible causes include:

* Disconnected cable.
* Faulty cable.
* Switch port problems.
* Disabled interface.
* Driver issues.

### 🖆 Problem: Interface Has No IP Address

Inspect assigned addresses:

```bash
ip -brief address
```

Check DHCP and connection status:

```bash
nmcli device status
nmcli connection show --active
```

If NetworkManager manages the interface, reconnect its profile:

```bash
sudo nmcli connection up "Wired connection 1"
```

If using a different network manager, investigate its configuration and logs instead.

### 🖆 Problem: Network Interface Has High Packet Errors

Inspect counters:

```bash
ip -s link show enp3s0
```

Inspect Ethernet details:

```bash
sudo ethtool enp3s0
```

Possible causes:

* Damaged network cable.
* Faulty switch port.
* Duplex mismatch.
* Hardware problems.
* Driver issues.

### 🖆 Problem: Wireless Interface Is Unavailable

Check wireless devices:

```bash
iw dev
```

Check NetworkManager:

```bash
nmcli radio
nmcli device status
```

Check whether Wi-Fi is disabled:

```bash
rfkill list
```

Enable Wi-Fi through NetworkManager:

```bash
nmcli radio wifi on
```

If the device is blocked by a hardware or software radio switch, investigate the block before attempting further configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Network Interfaces

Run:

```bash
ip link
ip address
ip -brief address
```

Identify:

1. The loopback interface.
2. The Ethernet interface.
3. The wireless interface, if present.
4. Any virtual interfaces.
5. The IPv4 and IPv6 addresses.

### 🖆 Exercise: Inspect MAC Addresses

Run:

```bash
ip link
```

Record the MAC address of each physical interface.

Compare the results with:

```bash
ls /sys/class/net/
```

### 🖆 Exercise: Inspect Interface Statistics

Run:

```bash
ip -s link
```

Generate network traffic by accessing a website or downloading a file.

Run the command again and compare RX and TX counters.

### 🖆 Exercise: Inspect Ethernet Link Information

If an Ethernet interface is available:

```bash
sudo ethtool enp3s0
```

Identify:

* Link speed.
* Duplex mode.
* Auto-negotiation status.
* Link detection status.

Replace `enp3s0` with the actual interface name.

### 🖆 Exercise: Inspect NetworkManager

If NetworkManager is installed:

```bash
nmcli device status
nmcli connection show
nmcli connection show --active
```

Identify which connection profile manages your active network interface.

### 🖆 Exercise: Inspect Kernel Network Information

Run:

```bash
sudo dmesg | grep -i -E 'network|ethernet|wireless'
```

Identify messages related to network device initialization and drivers.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a network interface?
2. What is the purpose of the loopback interface?
3. What does the `en` prefix represent in interface names?
4. Why do modern Linux systems use predictable network interface names?
5. Which command displays all network interfaces?
6. How can you display interface names in a compact format?
7. What is the difference between administrative and operational interface states?
8. What does a MAC address identify?
9. Which command displays Ethernet link speed and duplex information?
10. How can you inspect RX and TX packet counters?
11. What is NetworkManager?
12. What is systemd-networkd?
13. What is the purpose of Netplan on Ubuntu?
14. How can you determine whether an Ethernet cable has a physical link?
15. Why should two network management services not independently manage the same interface?

### 🖆 Practical Challenge

You are administering a Linux server with an Ethernet interface that cannot access the network.

Develop a diagnostic procedure using:

```bash
ip link
ip address
ip -s link
lsblk
nmcli device status
sudo ethtool enp3s0
cat /sys/class/net/enp3s0/carrier
```

Your procedure should:

1. Identify the correct network interface.
2. Determine whether it is administratively enabled.
3. Check its physical link state.
4. Verify whether it has an IP address.
5. Inspect packet errors and dropped packets.
6. Identify the network management service.
7. Determine the next troubleshooting step.

# 🗁 Key Takeaways

* Network interfaces connect Linux systems to networks.
* `ip link` displays interface states and link information.
* `ip address` displays assigned IP addresses.
* `ip -s link` displays network traffic statistics.
* `/sys/class/net/` exposes interface information through sysfs.
* `ethtool` provides Ethernet link and driver details.
* NetworkManager and systemd-networkd manage network connectivity.
* Netplan provides declarative network configuration on Ubuntu.
* Physical link state and administrative state are different.
* Interface inspection is an essential first step in Linux network troubleshooting.

# 🗁 Further Reading

* Linux `ip` manual — `man ip`
* Linux `ip-link` manual — `man ip-link`
* Linux `ip-address` manual — `man ip-address`
* Linux `ethtool` manual — `man ethtool`
* NetworkManager documentation — <https://networkmanager.dev/>
* systemd-networkd documentation — <https://www.freedesktop.org/software/systemd/man/latest/systemd-networkd.html>
* Netplan documentation — <https://netplan.readthedocs.io/>
* Linux kernel networking documentation — <https://docs.kernel.org/networking/>

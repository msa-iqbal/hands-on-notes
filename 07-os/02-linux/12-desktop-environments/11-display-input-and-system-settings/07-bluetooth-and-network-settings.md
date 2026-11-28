# Bluetooth and Network Settings in Linux

Linux provides integrated networking and Bluetooth management through desktop environments, NetworkManager, BlueZ, and supporting system services.

GNOME provides graphical interfaces for configuring:

* Wi-Fi connections.
* Wired Ethernet connections.
* Bluetooth devices.
* Mobile broadband connections.
* VPN connections.
* Network proxies.
* Connection-specific settings.
* Network device availability.

Understanding these components helps you configure connectivity, troubleshoot network problems, connect wireless peripherals, and manage devices from both graphical and command-line environments.

This guide focuses on Ubuntu and GNOME.

# 🗁 Understanding Linux Network Management

### 🖆 NetworkManager

NetworkManager is a system service responsible for managing network connections and devices.

It supports:

* Ethernet.
* Wi-Fi.
* Mobile broadband.
* VPN connections.
* Network connection profiles.
* DNS configuration.
* IP addressing.
* Routing.
* Connection sharing.

NetworkManager is commonly used by Ubuntu desktop installations.

### 🖆 NetworkManager Architecture

```text
+------------------------------+
|       GNOME Settings         |
|    Graphical Configuration  |
+------------------------------+
               |
               v
+------------------------------+
|       NetworkManager         |
|  Connection and Device Mgmt  |
+------------------------------+
               |
       +-------+-------+
       |               |
       v               v
+-------------+  +-------------+
|    Wi-Fi    |  |  Ethernet   |
|   Driver    |  |   Driver    |
+-------------+  +-------------+
       |               |
       +-------+-------+
               |
               v
+------------------------------+
|       Network Hardware       |
| Wireless Adapter / Ethernet  |
+------------------------------+
```

GNOME Settings communicates with NetworkManager through system interfaces, while NetworkManager manages network devices and connection profiles.

### 🖆 Checking NetworkManager Status

Run:

```bash
systemctl status NetworkManager
```

Check whether it is enabled:

```bash
systemctl is-enabled NetworkManager
```

Check its current state:

```bash
nmcli general status
```

### 🖆 Restarting NetworkManager

Restart the service:

```bash
sudo systemctl restart NetworkManager
```

Inspect its status:

```bash
systemctl status NetworkManager
```

Restarting NetworkManager can temporarily disconnect active network connections.

# 🗁 Configuring Network Settings in GNOME

### 🖆 Opening Network Settings

Open the GNOME network configuration panel:

```bash
gnome-control-center network
```

Alternatively:

1. Open **Settings**.
2. Select **Network**.

The available options depend on the installed network hardware and software.

### 🖆 Understanding Network Sections

GNOME Network Settings may display:

| Section | Purpose |
|---|---|
| Wired | Configure Ethernet connections |
| Wi-Fi | Manage wireless networks |
| VPN | Configure virtual private networks |
| Network Proxy | Configure proxy settings |
| Network Details | Inspect connection information |

Bluetooth is configured separately through the Bluetooth panel.

# 🗁 Configuring Ethernet Connections

### 🖆 Understanding Ethernet

Ethernet provides wired network connectivity through a physical network interface.

Common Ethernet connections include:

* Desktop computers connected to switches.
* Laptops connected through Ethernet adapters.
* Servers connected to network switches.
* Routers connected to modems or upstream networks.

Ethernet generally provides stable connectivity and predictable performance.

### 🖆 Connecting an Ethernet Cable

1. Connect the Ethernet cable to the computer.
2. Connect the other end to a router, switch, or network outlet.
3. Wait for NetworkManager to detect the connection.
4. Open **Settings → Network**.
5. Inspect the wired connection status.

A successful connection usually receives an IP configuration automatically when DHCP is available.

### 🖆 Inspecting Ethernet Devices

Use:

```bash
nmcli device status
```

Example output:

```text
DEVICE   TYPE      STATE         CONNECTION
enp3s0   ethernet  connected     Wired connection 1
wlp2s0   wifi      disconnected  --
lo       loopback  connected     lo
```

Interface names vary depending on the hardware and operating system.

### 🖆 Inspecting Ethernet Connection Details

```bash
nmcli connection show
```

Inspect a particular connection:

```bash
nmcli connection show "Wired connection 1"
```

### 🖆 Configuring Ethernet with DHCP

A DHCP connection automatically receives network configuration from a DHCP server.

Inspect the current connection:

```bash
nmcli connection show
```

Configure an existing connection to use automatic IPv4 configuration:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
```

Reconnect:

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Configuring a Static IPv4 Address

A static IP address can be useful for servers, infrastructure devices, and systems requiring predictable addressing.

Example configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

Replace the example addresses with values appropriate for your network.

Before applying a static address, ensure it does not conflict with another device or DHCP allocation.

### 🖆 Returning to DHCP

To restore automatic IPv4 configuration:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method auto \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns ""
```

Reconnect:

```bash
sudo nmcli connection up "Wired connection 1"
```

# 🗁 Configuring Wi-Fi Connections

### 🖆 Understanding Wi-Fi

Wi-Fi provides wireless network connectivity through IEEE 802.11 standards.

Linux supports Wi-Fi adapters using compatible kernel drivers and firmware.

Common Wi-Fi configurations include:

* WPA2-Personal.
* WPA3-Personal.
* Enterprise Wi-Fi.
* Hidden wireless networks.
* 2.4 GHz networks.
* 5 GHz networks.
* 6 GHz networks when supported.

Actual capabilities depend on the wireless adapter, driver, access point, and regulatory configuration.

### 🖆 Enabling Wi-Fi

Open **Settings → Wi-Fi** and enable wireless networking.

You can also use the terminal:

```bash
nmcli radio wifi on
```

Disable Wi-Fi:

```bash
nmcli radio wifi off
```

Check its status:

```bash
nmcli radio wifi
```

### 🖆 Scanning Available Wi-Fi Networks

Run:

```bash
nmcli device wifi list
```

The output includes information such as:

* Network name (SSID).
* Signal strength.
* Security type.
* Frequency.
* Wireless channel.

### 🖆 Connecting to a Wi-Fi Network

Use:

```bash
nmcli device wifi connect "NETWORK_NAME" password "PASSWORD"
```

Replace the placeholders with the actual SSID and password.

NetworkManager normally creates and activates a connection profile automatically.

For networks that do not require a password:

```bash
nmcli device wifi connect "NETWORK_NAME"
```

### 🖆 Connecting to a Hidden Wi-Fi Network

A hidden network does not broadcast its SSID in ordinary wireless scans.

Connect using:

```bash
nmcli device wifi connect "NETWORK_NAME" password "PASSWORD" hidden yes
```

### 🖆 Disconnecting from Wi-Fi

Identify the wireless interface:

```bash
nmcli device status
```

Disconnect it:

```bash
nmcli device disconnect wlp2s0
```

Replace `wlp2s0` with your actual interface name.

### 🖆 Reconnecting to a Saved Network

List connection profiles:

```bash
nmcli connection show
```

Activate the required profile:

```bash
nmcli connection up "NETWORK_NAME"
```

### 🖆 Forgetting a Saved Wi-Fi Network

List saved connections:

```bash
nmcli connection show
```

Delete the required connection profile:

```bash
nmcli connection delete "NETWORK_NAME"
```

This removes the saved connection configuration.

# 🗁 Managing Network Connections with nmcli

### 🖆 Understanding nmcli

`nmcli` is the command-line interface for NetworkManager.

It allows administrators and developers to manage network connections without using the graphical interface.

Common tasks include:

* Inspecting network devices.
* Listing connection profiles.
* Connecting and disconnecting.
* Configuring IP addresses.
* Managing DNS.
* Enabling and disabling networking.
* Inspecting connection state.

### 🖆 Checking General Network Status

```bash
nmcli general status
```

### 🖆 Listing Network Devices

```bash
nmcli device status
```

### 🖆 Listing Connection Profiles

```bash
nmcli connection show
```

### 🖆 Showing Active Connections

```bash
nmcli connection show --active
```

### 🖆 Inspecting a Network Device

```bash
nmcli device show
```

Inspect one interface:

```bash
nmcli device show enp3s0
```

### 🖆 Disconnecting a Device

```bash
nmcli device disconnect enp3s0
```

### 🖆 Reconnecting a Device

```bash
nmcli device connect enp3s0
```

### 🖆 Enabling Networking

```bash
nmcli networking on
```

Disable networking:

```bash
nmcli networking off
```

Disabling networking affects managed network connections, including Wi-Fi and Ethernet.

### 🖆 Deleting a Connection Profile

```bash
sudo nmcli connection delete "CONNECTION_NAME"
```

This removes the profile from NetworkManager.

# 🗁 Understanding IP Address Configuration

### 🖆 IPv4 Addressing

IPv4 uses 32-bit addresses.

Example:

```text
192.168.1.100
```

A subnet prefix determines the network portion of an address.

For example:

```text
192.168.1.100/24
```

The `/24` prefix corresponds to the subnet mask `255.255.255.0`.

### 🖆 IPv6 Addressing

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8:1234::100
```

IPv6 supports a substantially larger address space than IPv4.

Linux can configure IPv6 through:

* Automatic address configuration.
* DHCPv6.
* Static addressing.
* Router advertisements.

### 🖆 Inspecting IP Addresses

Run:

```bash
ip address
```

A shorter form:

```bash
ip -br address
```

### 🖆 Inspecting Routing Information

Run:

```bash
ip route
```

For IPv6 routes:

```bash
ip -6 route
```

### 🖆 Inspecting DNS Configuration

Run:

```bash
resolvectl status
```

On systems using systemd-resolved, this displays DNS configuration and per-link resolver information.

You can also inspect:

```bash
cat /etc/resolv.conf
```

The file may contain a local resolver address or be managed through a symbolic link.

# 🗁 Configuring DNS Settings

### 🖆 Understanding DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses.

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

DNS allows applications to use human-readable domain names instead of requiring users to remember IP addresses.

### 🖆 Configuring DNS Through GNOME

1. Open **Settings → Network**.
2. Select the active connection.
3. Open its settings.
4. Locate the IPv4 or IPv6 configuration.
5. Change DNS settings when manual configuration is required.
6. Save and reconnect.

The exact interface depends on the GNOME and Ubuntu versions.

### 🖆 Configuring DNS with nmcli

Configure DNS for an existing connection:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns yes \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Activate the connection:

```bash
sudo nmcli connection up "Wired connection 1"
```

The example uses public DNS resolvers. Use resolvers appropriate for your environment.

### 🖆 Returning DNS to Automatic Configuration

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.ignore-auto-dns no \
  ipv4.dns ""
```

Reconnect:

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Testing DNS Resolution

Use:

```bash
resolvectl query example.com
```

Alternatively:

```bash
getent hosts example.com
```

You can also use:

```bash
nslookup example.com
```

The `nslookup` command may require the `dnsutils` package.

# 🗁 Configuring Bluetooth in GNOME

### 🖆 Understanding Bluetooth

Bluetooth is a short-range wireless communication technology.

Linux supports Bluetooth through the BlueZ stack.

Common Bluetooth devices include:

* Wireless headphones.
* Bluetooth speakers.
* Keyboards.
* Mice.
* Game controllers.
* Smartphones.
* Serial adapters.

### 🖆 Understanding BlueZ

BlueZ is the official Bluetooth protocol stack for Linux.

It provides:

* Bluetooth device discovery.
* Pairing.
* Authentication.
* Connection management.
* Bluetooth profiles.
* Device communication.

GNOME provides graphical controls that interact with the Bluetooth system.

### 🖆 Opening Bluetooth Settings

Open:

```bash
gnome-control-center bluetooth
```

Alternatively:

1. Open **Settings**.
2. Select **Bluetooth**.
3. Enable Bluetooth.

### 🖆 Enabling Bluetooth

Use:

```bash
bluetoothctl power on
```

Disable it:

```bash
bluetoothctl power off
```

Check Bluetooth adapter status:

```bash
bluetoothctl show
```

### 🖆 Scanning for Bluetooth Devices

Start the Bluetooth command-line utility:

```bash
bluetoothctl
```

Enable scanning:

```text
scan on
```

Wait for nearby devices to appear.

Stop scanning:

```text
scan off
```

Exit:

```text
exit
```

### 🖆 Pairing a Bluetooth Device

Start the utility:

```bash
bluetoothctl
```

Enable the adapter:

```text
power on
```

Enable the agent:

```text
agent on
```

Set the default agent:

```text
default-agent
```

Scan for devices:

```text
scan on
```

Pair with the device:

```text
pair AA:BB:CC:DD:EE:FF
```

Trust the device if automatic reconnection is desired:

```text
trust AA:BB:CC:DD:EE:FF
```

Connect:

```text
connect AA:BB:CC:DD:EE:FF
```

Replace the example address with the actual Bluetooth device address.

### 🖆 Disconnecting a Bluetooth Device

```bash
bluetoothctl disconnect AA:BB:CC:DD:EE:FF
```

### 🖆 Removing a Paired Bluetooth Device

```bash
bluetoothctl remove AA:BB:CC:DD:EE:FF
```

This removes the pairing information.

### 🖆 Checking Bluetooth Service Status

```bash
systemctl status bluetooth
```

Restart the service:

```bash
sudo systemctl restart bluetooth
```

Restarting Bluetooth can disconnect currently connected devices.

# 🗁 Managing Bluetooth with Graphical Tools

### 🖆 GNOME Bluetooth Settings

GNOME Bluetooth Settings supports:

* Enabling and disabling Bluetooth.
* Discovering devices.
* Pairing devices.
* Connecting and disconnecting.
* Removing paired devices.
* Inspecting device availability.

### 🖆 Bluetooth Device Permissions

Some Bluetooth devices expose different capabilities.

For example:

* A keyboard provides input events.
* A mouse provides pointing events.
* A headset provides audio input and output.
* A smartphone may expose file-transfer or networking profiles.

Available functionality depends on the device and supported Bluetooth profiles.

### 🖆 Bluetooth Troubleshooting

If a device does not appear:

1. Confirm that Bluetooth is enabled.
2. Put the device into pairing mode.
3. Check whether the device is already connected elsewhere.
4. Restart Bluetooth if necessary.
5. Inspect adapter status.
6. Check kernel and service logs.

Useful commands:

```bash
bluetoothctl show
```

```bash
systemctl status bluetooth
```

```bash
journalctl -u bluetooth -n 100 --no-pager
```

# 🗁 Configuring VPN Connections

### 🖆 Understanding VPN

VPN stands for Virtual Private Network.

A VPN creates a logical connection between a device and a remote network or VPN gateway.

Common uses include:

* Remote access to company networks.
* Secure access to internal services.
* Connecting multiple private networks.
* Encrypting traffic between a device and a VPN endpoint.

### 🖆 GNOME VPN Settings

Open:

1. **Settings → Network**.
2. Locate the VPN section.
3. Select the option to add a VPN connection.
4. Choose an available VPN type or import a configuration.
5. Enter the required connection information.
6. Save and connect.

Available VPN types depend on installed NetworkManager plugins.

### 🖆 Installing VPN Support

For OpenVPN support:

```bash
sudo apt update
sudo apt install network-manager-openvpn network-manager-openvpn-gnome
```

For WireGuard support:

```bash
sudo apt install wireguard
```

Package availability and required components can vary by Ubuntu release.

### 🖆 Managing VPN Connections with nmcli

List connection profiles:

```bash
nmcli connection show
```

Activate a VPN profile:

```bash
nmcli connection up "VPN_NAME"
```

Disconnect:

```bash
nmcli connection down "VPN_NAME"
```

Inspect active connections:

```bash
nmcli connection show --active
```

# 🗁 Configuring Network Proxy Settings

### 🖆 Understanding Network Proxies

A proxy server acts as an intermediary between a client application and a destination server.

Common proxy types include:

* HTTP proxy.
* HTTPS proxy.
* SOCKS proxy.
* Transparent proxy.
* Reverse proxy.

Desktop proxy settings can affect applications that respect the GNOME proxy configuration.

### 🖆 Opening Proxy Settings

Open:

**Settings → Network → Network Proxy**

Depending on the GNOME version, available configuration modes may include:

* Disabled.
* Manual.
* Automatic.

### 🖆 Configuring a Manual Proxy

A manual configuration may require:

* HTTP proxy hostname.
* HTTPS proxy hostname.
* SOCKS proxy hostname.
* Proxy port.
* Proxy bypass rules.

For example:

```text
HTTP Proxy:  192.168.1.10
HTTP Port:   8080
HTTPS Proxy: 192.168.1.10
HTTPS Port:  8080
```

These are illustrative values.

### 🖆 Configuring an Automatic Proxy

Automatic proxy configuration commonly uses a PAC file.

A PAC file contains JavaScript logic that determines which proxy should be used for a particular URL.

The exact support depends on the desktop environment and applications.

### 🖆 Understanding Application Proxy Behavior

Not every Linux application uses GNOME's proxy settings.

Some applications use:

* Environment variables.
* Application-specific configuration.
* Command-line proxy options.
* Their own network libraries.

Therefore, a desktop proxy configuration does not guarantee that every application uses the proxy.

# 🗁 Managing Network Services and Diagnostics

### 🖆 Checking Network Interfaces

```bash
ip link show
```

Display a compact interface list:

```bash
ip -br link
```

### 🖆 Checking Connectivity

Test connectivity to a gateway or another known host:

```bash
ping -c 4 192.168.1.1
```

Test an external IP address:

```bash
ping -c 4 1.1.1.1
```

Test DNS-based connectivity:

```bash
ping -c 4 example.com
```

A failed ping does not necessarily mean the network is unavailable because some networks block ICMP traffic.

### 🖆 Inspecting the Routing Table

```bash
ip route
```

The default route identifies the next hop used for destinations that do not match a more specific route.

### 🖆 Inspecting the Default Gateway

```bash
ip route show default
```

### 🖆 Inspecting NetworkManager Logs

```bash
journalctl -u NetworkManager -n 100 --no-pager
```

Follow new log entries:

```bash
journalctl -u NetworkManager -f
```

### 🖆 Inspecting Bluetooth Logs

```bash
journalctl -u bluetooth -n 100 --no-pager
```

# 🗁 Network Troubleshooting

### 🖆 Ethernet Connected but No Internet

Check:

1. Physical cable connection.
2. Ethernet link status.
3. IP address assignment.
4. Default gateway.
5. DNS resolution.
6. Router or upstream connectivity.

Useful commands:

```bash
ip -br address
```

```bash
ip route
```

```bash
resolvectl status
```

```bash
nmcli device status
```

### 🖆 Wi-Fi Network Not Appearing

Possible causes include:

* Wireless adapter disabled.
* Airplane mode enabled.
* Incorrect wireless regulatory settings.
* Unsupported frequency band.
* Driver or firmware problems.
* Access point not broadcasting its SSID.

Inspect wireless status:

```bash
nmcli radio wifi
```

List wireless devices:

```bash
nmcli device status
```

Inspect wireless hardware:

```bash
lspci -nnk | grep -A3 -i network
```

For USB wireless adapters:

```bash
lsusb
```

### 🖆 Wi-Fi Connected but No Internet

Check the IP address:

```bash
ip address
```

Check the default route:

```bash
ip route
```

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

Test an external IP address:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
resolvectl query example.com
```

These tests help isolate whether the problem is related to local connectivity, routing, or DNS.

### 🖆 Bluetooth Adapter Not Available

Inspect the Bluetooth service:

```bash
systemctl status bluetooth
```

Inspect the adapter:

```bash
bluetoothctl list
```

Inspect USB and PCI hardware where applicable:

```bash
lsusb
```

```bash
lspci -nnk
```

### 🖆 Bluetooth Pairing Fails

Try:

1. Remove the existing pairing from both devices.
2. Restart Bluetooth.
3. Put the device into pairing mode.
4. Start a new scan.
5. Pair again.
6. Confirm any authentication prompt.

Inspect service logs:

```bash
journalctl -u bluetooth -n 100 --no-pager
```

### 🖆 NetworkManager Does Not Manage a Device

Inspect the device:

```bash
nmcli device status
```

Check NetworkManager configuration and device-management settings.

Inspect the service log:

```bash
journalctl -u NetworkManager -n 100 --no-pager
```

A device can be marked unmanaged because of configuration, another network-management service, or distribution-specific settings.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Network Devices

Run:

```bash
nmcli device status
```

Identify:

* Ethernet interfaces.
* Wi-Fi interfaces.
* Loopback interface.
* Connected devices.
* Disconnected devices.

### 🖆 Exercise: Connect to Wi-Fi

Scan for networks:

```bash
nmcli device wifi list
```

Connect to your own wireless network:

```bash
nmcli device wifi connect "NETWORK_NAME" password "PASSWORD"
```

Verify the connection:

```bash
nmcli connection show --active
```

### 🖆 Exercise: Inspect IP and Routing Information

Run:

```bash
ip -br address
```

Then:

```bash
ip route
```

Identify:

* Local IPv4 address.
* IPv6 address, if configured.
* Network interface.
* Default gateway.
* Connected network routes.

### 🖆 Exercise: Configure a Static IP Address

Use an existing test connection or a network where you are authorized to change the configuration.

Set an example static address:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1
```

Activate it:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the result:

```bash
ip address
```

Restore DHCP when finished:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Exercise: Pair a Bluetooth Device

Start:

```bash
bluetoothctl
```

Then execute:

```text
power on
agent on
default-agent
scan on
```

Pair with a discovered device:

```text
pair AA:BB:CC:DD:EE:FF
```

Connect:

```text
connect AA:BB:CC:DD:EE:FF
```

Verify the connection:

```text
info AA:BB:CC:DD:EE:FF
```

### 🖆 Exercise: Diagnose DNS Resolution

Run:

```bash
resolvectl status
```

Resolve a domain:

```bash
resolvectl query example.com
```

Compare with:

```bash
getent hosts example.com
```

Explain how DNS resolution differs from basic IP connectivity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is NetworkManager?
2. What is the purpose of `nmcli`?
3. What is the difference between a network device and a connection profile?
4. What is DHCP?
5. What is a static IP address?
6. What does DNS do?
7. What is BlueZ?
8. Which command lists available Wi-Fi networks?
9. How can you inspect Bluetooth adapter information?
10. What is the purpose of a VPN?
11. What is the difference between a proxy and a VPN?
12. Which command displays the default gateway?
13. How can you inspect active NetworkManager connections?
14. Why might a Wi-Fi connection be active without internet connectivity?

### 🖆 Answers

1. NetworkManager manages network devices and connection profiles.
2. `nmcli` is the command-line interface for NetworkManager.
3. A device represents network hardware or an interface; a connection profile stores configuration used to establish a connection.
4. DHCP automatically assigns network configuration such as IP addresses, gateways, and DNS servers.
5. A static IP address is manually configured rather than dynamically assigned.
6. DNS translates domain names into IP addresses.
7. BlueZ is the Linux Bluetooth protocol stack.
8. `nmcli device wifi list`.
9. Use `bluetoothctl show`.
10. A VPN creates a logical connection to a remote network or gateway.
11. A VPN establishes a network tunnel, while a proxy intermediates traffic for particular applications or protocols.
12. `ip route show default`.
13. `nmcli connection show --active`.
14. The device may have a local connection but lack a valid route, upstream connectivity, or working DNS resolution.

# 🗁 Key Takeaways

* NetworkManager is a central component of many Linux desktop networking configurations.
* GNOME provides graphical controls for Ethernet, Wi-Fi, VPN, and proxy settings.
* `nmcli` allows network configuration from the terminal.
* DHCP automatically provides network configuration, while static addressing uses manually assigned values.
* DNS translates domain names into IP addresses.
* BlueZ provides Linux Bluetooth support.
* `bluetoothctl` manages Bluetooth devices through the command line.
* VPN connections provide access to remote networks through a logical tunnel.
* Proxy settings can vary between the desktop environment and individual applications.
* Network troubleshooting should examine interfaces, IP configuration, routes, DNS, and service logs.

# 🗁 Further Reading

* [NetworkManager Documentation](https://networkmanager.dev/docs/)
* [NetworkManager nmcli Reference](https://networkmanager.dev/docs/api/latest/nmcli.html)
* [BlueZ Project](http://www.bluez.org/)
* [Bluetooth Documentation](https://www.bluetooth.com/)
* [GNOME Help](https://help.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [iproute2 Documentation](https://wiki.linuxfoundation.org/networking/iproute2)

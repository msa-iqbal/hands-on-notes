# Internet and Modem Configuration in Linux

Linux supports several types of internet connections, including Ethernet, Wi-Fi, USB modems, and mobile broadband.

An internet connection generally depends on several components:

* **Network interface:** Connects the computer to a network.
* **Modem:** Establishes communication with an internet service provider (ISP).
* **Router:** Connects local devices and forwards traffic to external networks.
* **IP configuration:** Assigns an IP address, subnet, gateway, and DNS servers.
* **Default route:** Determines where traffic for external networks is sent.
* **DNS:** Resolves domain names into IP addresses.

Understanding these components makes it easier to configure and troubleshoot internet connections from the Linux terminal.

# 🗁 Understanding Modems and Internet Connections

### 🖆 What Is a Modem?

A modem (modulator-demodulator) is a device that establishes a connection between a local network and an ISP.

Common modem technologies include:

| Modem Type | Connection Technology |
|---|---|
| DSL modem | Telephone lines |
| Cable modem | Coaxial cable |
| Fiber ONT | Optical fiber |
| USB modem | USB-connected mobile broadband |
| 4G modem | LTE cellular network |
| 5G modem | 5G cellular network |

A modem may provide only internet connectivity, or it may combine modem, router, Wi-Fi, and firewall functionality in one device.

### 🖆 Modem vs Router

| Feature | Modem | Router |
|---|---|---|
| Main purpose | Connects to ISP | Connects local networks |
| ISP connection | Usually | Through modem or integrated WAN |
| Local device management | Not always | Yes |
| DHCP server | Depends on device | Commonly |
| Wi-Fi | Depends on device | Commonly |

A home gateway often combines both devices.

### 🖆 Common Connection Types

**Ethernet connection**

```text
Computer → Ethernet Cable → Router → Modem/ONT → ISP
```

**Wi-Fi connection**

```text
Computer → Wi-Fi → Router → Modem/ONT → ISP
```

**USB mobile broadband**

```text
Computer → USB Modem → Mobile Network → ISP
```

# 🗁 Identify Network Devices

### 🖆 List Network Interfaces

Use `ip` to display available network interfaces:

```bash
ip link show
```

Example:

```text
1: lo: <LOOPBACK,UP,LOWER_UP>
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
3: wlp2s0: <BROADCAST,MULTICAST>
```

Common interface names:

| Interface | Description |
|---|---|
| `lo` | Loopback interface |
| `enp3s0` | Ethernet interface |
| `eth0` | Traditional Ethernet naming |
| `wlp2s0` | Wi-Fi interface |
| `wwan0` | Wireless wide-area network interface |
| `usb0` | USB network interface |

### 🖆 Display IP Configuration

```bash
ip address show
```

Short form:

```bash
ip a
```

Display IPv4 configuration for a particular interface:

```bash
ip -4 address show dev enp3s0
```

### 🖆 Display Routing Information

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev enp3s0
192.168.1.0/24 dev enp3s0 proto kernel scope link
```

The default route identifies the gateway used for destinations outside the directly connected network.

### 🖆 Identify USB Modems

List connected USB devices:

```bash
lsusb
```

Display USB device details:

```bash
sudo lsusb -v
```

Inspect USB-related kernel messages:

```bash
sudo dmesg | grep -iE 'usb|modem|wwan|cdc|qmi|mbim'
```

# 🗁 Check Internet Connectivity

### 🖆 Test the Local Network Gateway

First, identify the default gateway:

```bash
ip route
```

Then test connectivity to it:

```bash
ping -c 4 192.168.1.1
```

Replace `192.168.1.1` with your actual gateway address.

If this test fails, investigate the local network connection, interface state, IP configuration, or router.

### 🖆 Test Internet Connectivity Using an IP Address

```bash
ping -c 4 1.1.1.1
```

You can also test Google's public DNS IP:

```bash
ping -c 4 8.8.8.8
```

If an external IP responds but domain names do not resolve, investigate DNS configuration.

### 🖆 Test DNS Resolution

```bash
getent hosts google.com
```

Alternatively:

```bash
nslookup google.com
```

If `nslookup` is unavailable:

```bash
sudo apt install dnsutils
```

### 🖆 Test HTTPS Connectivity

Use `curl`:

```bash
curl -I https://example.com
```

Display connection details:

```bash
curl -v https://example.com
```

This helps identify DNS, TLS, proxy, and HTTP connectivity problems.

### 🖆 Understand the Connectivity Test Sequence

A useful troubleshooting sequence is:

```text
1. Check network interface
2. Check IP address
3. Check default gateway
4. Ping local gateway
5. Ping external IP
6. Resolve a domain name
7. Test HTTPS connectivity
```

Each test helps isolate a different part of the connection.

# 🗁 Manage Internet Connections with NetworkManager

NetworkManager is a commonly used Linux service for managing Ethernet, Wi-Fi, and mobile broadband connections.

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

Restart it:

```bash
sudo systemctl restart NetworkManager
```

### 🖆 Display Network Devices

```bash
nmcli device status
```

Example:

```text
DEVICE   TYPE      STATE         CONNECTION
enp3s0   ethernet  connected     Wired connection 1
wlp2s0   wifi      disconnected  --
lo       loopback  connected     lo
```

### 🖆 Display Available Connections

```bash
nmcli connection show
```

Display active connections:

```bash
nmcli connection show --active
```

### 🖆 Connect an Ethernet Interface

Bring an interface up:

```bash
sudo ip link set enp3s0 up
```

Ask NetworkManager to connect it:

```bash
nmcli device connect enp3s0
```

### 🖆 Disconnect an Ethernet Interface

```bash
nmcli device disconnect enp3s0
```

Reconnect it:

```bash
nmcli device connect enp3s0
```

### 🖆 Restart a Network Connection

Find the connection name:

```bash
nmcli connection show
```

Bring it down:

```bash
sudo nmcli connection down "Wired connection 1"
```

Bring it up:

```bash
sudo nmcli connection up "Wired connection 1"
```

Use the actual connection name displayed on your system.

# 🗁 Configure a Static IP Address

A static IP address can be useful for servers, network appliances, and devices that need a predictable address.

### 🖆 Create a Static IPv4 Connection

Create a NetworkManager connection:

```bash
sudo nmcli connection add \
  type ethernet \
  ifname enp3s0 \
  con-name static-lan \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "1.1.1.1 8.8.8.8"
```

Adjust the interface, address, subnet, gateway, and DNS servers to match your network.

### 🖆 Activate the Static Connection

```bash
sudo nmcli connection up static-lan
```

Verify the configuration:

```bash
ip address show dev enp3s0
ip route
```

### 🖆 Switch Back to DHCP

To obtain network settings automatically:

```bash
sudo nmcli connection modify static-lan ipv4.method auto
```

Activate the updated configuration:

```bash
sudo nmcli connection up static-lan
```

DHCP is commonly used by home routers to assign IP addresses automatically.

# 🗁 Connect to Wi-Fi

### 🖆 Check Wi-Fi Device Status

```bash
nmcli radio wifi
```

Enable Wi-Fi:

```bash
nmcli radio wifi on
```

Disable Wi-Fi:

```bash
nmcli radio wifi off
```

### 🖆 Scan for Available Networks

```bash
nmcli device wifi list
```

This displays nearby wireless networks, including their SSIDs and signal information.

### 🖆 Connect to a Wi-Fi Network

```bash
nmcli device wifi connect "MyWiFi" password "MyPassword"
```

Replace the SSID and password with the actual network credentials.

For a hidden SSID:

```bash
nmcli device wifi connect "MyWiFi" password "MyPassword" hidden yes
```

### 🖆 Verify the Wi-Fi Connection

```bash
nmcli device status
```

Check the IP address:

```bash
ip address show
```

Display the active Wi-Fi connection:

```bash
nmcli connection show --active
```

### 🖆 Disconnect from Wi-Fi

```bash
nmcli device disconnect wlp2s0
```

Replace `wlp2s0` with your actual Wi-Fi interface.

# 🗁 Configure USB Mobile Broadband Modems

USB mobile broadband modems provide internet access through cellular networks.

Depending on the device, Linux may recognize it as:

* A USB network interface.
* A serial modem.
* A QMI modem.
* An MBIM modem.
* A device managed by ModemManager.

### 🖆 Install ModemManager

On Ubuntu and Debian:

```bash
sudo apt update
sudo apt install modemmanager
```

Start and enable the service:

```bash
sudo systemctl enable --now ModemManager
```

Check its status:

```bash
systemctl status ModemManager
```

### 🖆 List Detected Modems

```bash
mmcli -L
```

Example:

```text
/org/freedesktop/ModemManager1/Modem/0
```

If no modem is listed, inspect USB detection, kernel messages, device compatibility, and the ModemManager service.

### 🖆 Display Modem Information

```bash
mmcli -m 0
```

The output can contain:

* Manufacturer and model.
* Hardware and firmware information.
* Device state.
* Supported technologies.
* Signal quality.
* SIM information.
* Registration status.

The modem index may differ on your system.

### 🖆 Check SIM Information

```bash
mmcli -i 0
```

The SIM index is not necessarily the same as the modem index. Use the SIM path or index shown in the modem information.

### 🖆 Check Signal Quality

```bash
mmcli -m 0 --signal-get
```

Some modems require signal polling to be enabled before signal measurements become available:

```bash
mmcli -m 0 --signal-setup=10
```

This requests periodic signal updates at a ten-second interval.

### 🖆 Check Network Registration

```bash
mmcli -m 0
```

Look for the modem's registration state. A modem may be detected but not registered with the mobile network.

Possible reasons include:

* SIM card not detected.
* Incorrect or missing SIM PIN.
* Weak cellular signal.
* Unsupported network technology.
* SIM or account restrictions.
* Incorrect APN configuration.

# 🗁 GP Modem Installation

Some GP (Grameenphone) USB modems use a vendor-provided installation package.

### 🖆 Installation

1. Copy `PCL_BengalGP.tar.gz` to your Home directory.
2. Open Terminal.
3. Navigate to your Home directory:

```bash
cd ~
```

1. Extract the archive:

```bash
tar -xzf PCL_BengalGP.tar.gz
```

1. Open the extracted directory:

```bash
cd PCL_BengalGP
```

If the extracted directory has a different name, use its actual name.

1. Run the installation script:

```bash
sudo ./install.sh
```

The installation script may install the modem's required drivers, utilities, or connection-management software.

### 🖆 GP Modem Web Interface

After connecting the modem, open the following address in your web browser:

```text
http://192.168.0.1/
```

The modem's web interface may provide:

* Mobile network connection management.
* Network signal information.
* SIM and operator information.
* Data usage information.
* Device configuration.

The availability of these features depends on the modem model and firmware.

### 🖆 Troubleshooting GP Modem Installation

If the installation script cannot run, verify that it exists:

```bash
ls -l install.sh
```

If necessary, make the script executable:

```bash
chmod +x install.sh
```

Run it again:

```bash
sudo ./install.sh
```

If the web interface does not open, check whether the modem is detected and whether it has established a connection:

```bash
lsusb
ip address
ip route
```

Check whether the modem's gateway is reachable:

```bash
ping -c 4 192.168.0.1
```

If the address is unreachable, verify the modem's actual management IP address, connection mode, and network interface configuration.

# 🗁 Connect a Mobile Broadband Modem

### 🖆 Create a Mobile Broadband Connection

NetworkManager can manage supported mobile broadband devices.

First, inspect available devices:

```bash
nmcli device status
```

Check available connection profiles:

```bash
nmcli connection show
```

Some systems automatically create a mobile broadband profile when a modem is detected.

### 🖆 Configure an APN

An APN (Access Point Name) identifies the mobile network gateway used for data connectivity.

For example, create a mobile broadband connection:

```bash
sudo nmcli connection add \
  type gsm \
  ifname "*" \
  con-name mobile-internet \
  gsm.apn "your-apn"
```

Replace `your-apn` with the APN provided by your mobile operator.

### 🖆 Configure Mobile Broadband Credentials

If your carrier requires authentication:

```bash
sudo nmcli connection modify mobile-internet \
  gsm.username "your-username" \
  gsm.password "your-password"
```

Not every carrier requires a username or password.

### 🖆 Activate the Mobile Connection

```bash
sudo nmcli connection up mobile-internet
```

Verify the active connection:

```bash
nmcli connection show --active
```

Check the assigned IP address and routing table:

```bash
ip address
ip route
```

### 🖆 Disconnect Mobile Broadband

```bash
sudo nmcli connection down mobile-internet
```

The exact connection profile and supported settings depend on the modem, carrier, and Linux driver.

# 🗁 Understand QMI and MBIM Modems

Modern USB cellular modems often use QMI or MBIM protocols.

### 🖆 QMI

QMI (Qualcomm MSM Interface) is a protocol used by many Qualcomm-based cellular devices.

Linux commonly exposes QMI devices through interfaces such as:

```text
/dev/cdc-wdm0
```

A related network interface may appear as:

```text
wwan0
```

### 🖆 MBIM

MBIM (Mobile Broadband Interface Model) is a standardized protocol for mobile broadband devices.

It is commonly used by LTE and 5G modems.

A device may expose:

```text
/dev/cdc-wdm0
```

The exact interface and control-device names depend on the driver and hardware.

### 🖆 Inspect Modem-Related Interfaces

```bash
ip link show
```

Inspect device files:

```bash
ls -l /dev/cdc-wdm*
```

Check kernel messages:

```bash
sudo dmesg | grep -iE 'qmi|mbim|wwan|cdc'
```

### 🖆 Install Supporting Utilities

On Ubuntu and Debian:

```bash
sudo apt install libqmi-utils libmbim-utils
```

These packages provide command-line utilities for supported QMI and MBIM devices.

ModemManager generally provides a higher-level management interface, so direct QMI or MBIM commands are not necessary for every modem.

# 🗁 Diagnose Modem and Internet Problems

### 🖆 Problem: Modem Is Not Detected

Check USB devices:

```bash
lsusb
```

Inspect kernel messages:

```bash
sudo dmesg | tail -n 50
```

Check ModemManager:

```bash
systemctl status ModemManager
```

Restart ModemManager:

```bash
sudo systemctl restart ModemManager
```

If the modem is still missing, investigate its USB mode, supported drivers, firmware, and hardware compatibility.

### 🖆 Problem: SIM Card Is Not Detected

Check modem information:

```bash
mmcli -m 0
```

Inspect SIM details if a SIM object is available:

```bash
mmcli -i 0
```

Possible causes:

* SIM card inserted incorrectly.
* Damaged SIM card.
* Modem firmware issue.
* Unsupported SIM format.
* Device hardware problem.

### 🖆 Problem: SIM PIN Is Required

Check the modem state:

```bash
mmcli -m 0
```

If a PIN is required, unlock it using the appropriate PIN:

```bash
sudo mmcli -i 0 --pin=YOUR_PIN
```

Use the actual SIM index and PIN. Avoid repeatedly guessing the PIN because the SIM may become locked and require its PUK.

### 🖆 Problem: Modem Is Connected but Internet Is Unavailable

Check the modem state:

```bash
mmcli -m 0
```

Check the assigned IP address:

```bash
ip address
```

Check the default route:

```bash
ip route
```

Test an external IP:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
getent hosts example.com
```

If the modem is registered but no data connection is established, investigate the APN, carrier subscription, connection profile, and modem data-session state.

### 🖆 Problem: DNS Is Not Working

Check DNS resolution:

```bash
getent hosts google.com
```

Inspect resolver configuration:

```bash
resolvectl status
```

On systems using systemd-resolved, flush the DNS cache:

```bash
sudo resolvectl flush-caches
```

If the system does not use systemd-resolved, inspect its configured DNS management mechanism instead.

### 🖆 Problem: NetworkManager Is Not Managing the Interface

Check the device state:

```bash
nmcli device status
```

Check NetworkManager's logs:

```bash
journalctl -u NetworkManager -n 100 --no-pager
```

Some systems intentionally configure certain interfaces outside NetworkManager. Check the system's network configuration before changing management settings.

# 🗁 Useful Network and Modem Commands

| Command | Purpose |
|---|---|
| `ip link show` | List network interfaces |
| `ip address` | Display IP addresses |
| `ip route` | Display routing information |
| `nmcli device status` | Show NetworkManager devices |
| `nmcli connection show` | List saved connections |
| `nmcli device wifi list` | Scan Wi-Fi networks |
| `lsusb` | List USB devices |
| `dmesg` | Display kernel messages |
| `mmcli -L` | List detected modems |
| `mmcli -m 0` | Display modem information |
| `mmcli -i 0` | Display SIM information |
| `ping` | Test network reachability |
| `curl -I` | Test HTTP or HTTPS connectivity |
| `getent hosts` | Test hostname resolution |
| `resolvectl status` | Display systemd-resolved status |
| `journalctl` | Inspect service logs |

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Your Internet Connection

Run the following commands:

```bash
ip link show
ip address
ip route
nmcli device status
```

Identify:

* Your Ethernet interface.
* Your Wi-Fi interface.
* Your current IP address.
* Your default gateway.
* Your active connection.

### 🖆 Exercise: Diagnose an Internet Connection

Execute the following tests:

```bash
ping -c 4 192.168.1.1
ping -c 4 1.1.1.1
getent hosts google.com
curl -I https://example.com
```

Replace the gateway address with your actual router address.

Record which tests succeed and which fail.

### 🖆 Exercise: Inspect a USB Modem

Connect a compatible USB modem and run:

```bash
lsusb
sudo dmesg | tail -n 50
mmcli -L
```

If a modem is detected:

```bash
mmcli -m 0
```

Identify its manufacturer, model, connection technology, signal information, and registration state.

### 🖆 Exercise: Install a GP Modem

Using the `PCL_BengalGP.tar.gz` installation package:

1. Copy the archive to your Home directory.
2. Extract the archive.
3. Open the extracted directory.
4. Run the installation script.
5. Connect the GP modem.
6. Open `http://192.168.0.1/` in a browser.
7. Inspect the modem's connection and network information.

### 🖆 Exercise: Configure a Mobile Broadband Connection

Using a supported modem and a valid SIM:

1. Install ModemManager.
2. Verify that Linux detects the modem.
3. Inspect SIM status.
4. Identify the carrier's APN.
5. Create a mobile broadband profile.
6. Activate the connection.
7. Verify the assigned IP address.
8. Test internet connectivity.

# 🗁 Knowledge Check

1. What is the primary purpose of a modem?
2. What is the difference between a modem and a router?
3. Which command displays available network interfaces?
4. What does the default route represent?
5. What is NetworkManager used for?
6. Which command lists detected mobile broadband modems?
7. What is an APN?
8. What is the difference between QMI and MBIM?
9. How can you determine whether an internet problem is related to DNS?
10. Which service commonly manages supported USB mobile broadband modems?
11. Which archive is used in the GP modem installation procedure?
12. Which command executes the GP modem installation script?
13. What is the GP modem web interface address?

# 🗁 Key Takeaways

* Linux supports Ethernet, Wi-Fi, USB modem, and mobile broadband connectivity.
* `ip` provides essential interface, address, and routing information.
* NetworkManager simplifies network configuration through `nmcli`.
* ModemManager manages many supported cellular modems.
* APN settings are important for mobile broadband connectivity.
* QMI and MBIM are common protocols used by modern cellular modems.
* GP modem installation may require a vendor-provided package and installation script.
* Troubleshooting should proceed from the local interface to the gateway, external IP connectivity, DNS, and application-level connectivity.
* Kernel messages and service logs are valuable when hardware is not detected or a connection fails.

# 🗁 Further Reading

* [NetworkManager Documentation](https://networkmanager.dev/docs/)
* [NetworkManager nmcli Manual](https://networkmanager.dev/docs/api/latest/nmcli.html)
* [ModemManager Documentation](https://modemmanager.org/docs/)
* [Linux IP Command Manual](https://man7.org/linux/man-pages/man8/ip.8.html)
* [systemd-resolved Manual](https://www.freedesktop.org/software/systemd/man/latest/resolved.service.html)
* [Linux Wireless Documentation](https://wireless.docs.kernel.org/)

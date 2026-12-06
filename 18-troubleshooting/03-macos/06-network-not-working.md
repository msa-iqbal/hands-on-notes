# macOS Network Not Working

Network connectivity problems in macOS can affect Wi-Fi, Ethernet, Bluetooth-based networking, VPN connections, proxy configurations, and access to local or internet resources.

A Mac may appear connected to Wi-Fi while applications cannot access the internet. Alternatively, it may fail to join a wireless network, obtain an IP address, communicate with the local gateway, or maintain a stable connection.

Effective troubleshooting requires identifying which layer is failing rather than immediately resetting network settings.

This guide covers:

* Wi-Fi connection failures
* Ethernet connectivity problems
* Incorrect IP configuration
* DHCP and gateway problems
* Network interface failures
* VPN and proxy interference
* Firewall and security software issues
* Network configuration corruption
* macOS network diagnostics
* Advanced command-line troubleshooting

# 🗁 Common Symptoms

| Symptom | Possible cause |
|---|---|
| Wi-Fi cannot connect | Incorrect password, authentication failure, router issue |
| Wi-Fi connected but no internet | Gateway, DHCP, DNS, routing, or ISP problem |
| Self-assigned IP address | DHCP server unavailable or DHCP negotiation failure |
| Ethernet not working | Cable, adapter, switch port, or interface issue |
| Internet disconnects frequently | Weak signal, interference, roaming, or router instability |
| Only one application cannot connect | Application permissions, proxy, VPN, or application-specific configuration |
| Local devices inaccessible | Subnet, routing, firewall, or network isolation |
| VPN prevents internet access | VPN routing, DNS, or tunnel configuration |
| Network works after restart | Temporary interface, DHCP, or software issue |

# 🗁 Understand the macOS Network Stack

Network communication involves several layers. Identifying the failing layer helps narrow down the problem.

```mermaid
flowchart TD
    A["Application"] --> B["Application Network APIs"]
    B --> C["DNS Resolution"]
    C --> D["Transport Layer: TCP / UDP"]
    D --> E["IP Routing"]
    E --> F["Network Interface"]
    F --> G["Wi-Fi / Ethernet"]
    G --> H["Router / Gateway"]
    H --> I["Internet / Remote Server"]
```

A failure at one layer can produce symptoms that appear to originate elsewhere.

For example, a working Wi-Fi connection does not guarantee successful DNS resolution or internet access.

# 🗁 Initial Diagnosis

Before changing configurations, identify the scope of the problem.

### 🖆 Determine Whether the Problem Is Local or Network-Wide

Check whether:

* Other devices can access the same network.
* The Mac can access other Wi-Fi networks.
* Ethernet works when Wi-Fi is disabled.
* Local network devices are reachable.
* Only internet access is affected.
* Only a specific application is affected.

Use this comparison:

| Test result | Likely area |
|---|---|
| All devices lose internet | Router, modem, ISP, or upstream network |
| Only this Mac has problems | macOS configuration, interface, or software |
| Mac works on another network | Original router or network configuration |
| Wi-Fi works but Ethernet fails | Ethernet adapter, cable, or interface |
| Ethernet works but Wi-Fi fails | Wireless interface, signal, or authentication |
| Local IP works but domain names fail | DNS configuration |
| IP connectivity also fails | Routing, gateway, firewall, or upstream connectivity |

### 🖆 Check macOS Network Settings

Open:

**System Settings → Network**

Review the available network services.

For Wi-Fi:

1. Select Wi-Fi.
2. Confirm Wi-Fi is enabled.
3. Check the connection status.
4. Verify the connected network name.
5. Disconnect and reconnect if necessary.

For Ethernet:

1. Connect the Ethernet cable.
2. Select Ethernet in Network settings.
3. Confirm that the interface reports a connected state.
4. Check whether an IP address has been assigned.

On older macOS versions, these options may be located under:

**System Preferences → Network**

# 🗁 Fix Wi-Fi Connection Problems

### 🖆 Toggle Wi-Fi

A temporary wireless interface problem may be resolved by reconnecting.

1. Open Control Center or System Settings.
2. Turn Wi-Fi off.
3. Wait several seconds.
4. Turn Wi-Fi on.
5. Reconnect to the required network.

### 🖆 Forget and Rejoin the Wi-Fi Network

Incorrect or outdated saved credentials can prevent authentication.

1. Open **System Settings → Wi-Fi**.
2. Locate the connected or saved network.
3. Open its network details.
4. Choose **Forget This Network** when available.
5. Reconnect using the correct password.

For managed networks, confirm the required authentication method and certificates before removing saved configuration.

### 🖆 Check Wi-Fi Signal Strength

Weak wireless signals can cause packet loss, slow connections, and frequent disconnections.

Check:

* Distance from the access point.
* Physical obstacles.
* Nearby wireless interference.
* Whether the problem occurs on both 2.4 GHz and 5 GHz bands.
* Whether other devices experience similar problems.

Move closer to the access point and test again.

### 🖆 Check Wireless Diagnostics

macOS includes Wireless Diagnostics for investigating Wi-Fi problems.

1. Hold the Option key.
2. Click the Wi-Fi menu icon.
3. Select **Open Wireless Diagnostics**.
4. Follow the diagnostic assistant.
5. Review any generated diagnostic information.

Wireless Diagnostics can collect useful information about signal quality, wireless connectivity, and network behavior.

It does not automatically repair every router or ISP problem.

### 🖆 Check Wi-Fi Interface Information

Open Terminal:

```bash
networksetup -listallhardwareports
```

Example output:

```text
Hardware Port: Wi-Fi
Device: en0
Ethernet Address: aa:bb:cc:dd:ee:ff

Hardware Port: Ethernet
Device: en5
Ethernet Address: 11:22:33:44:55:66
```

The interface name can vary by Mac model and configuration.

Check the Wi-Fi interface:

```bash
ifconfig en0
```

Replace `en0` with the actual Wi-Fi device identified on the system.

Look for:

* Interface state.
* Assigned IP address.
* MAC address.
* Interface flags.

Do not assume Wi-Fi is always `en0`.

# 🗁 Fix Ethernet Connection Problems

### 🖆 Check Physical Connectivity

For wired network problems, inspect the complete physical connection.

* Verify the Ethernet cable.
* Test another known-working cable.
* Test another router or switch port.
* Check the USB-C or Thunderbolt Ethernet adapter.
* Confirm that the adapter is supported by the Mac.
* Check the Ethernet interface status in Network settings.

If an adapter is used, disconnect and reconnect it after checking the cable.

### 🖆 Verify Ethernet Interface Status

Run:

```bash
networksetup -listallhardwareports
```

Identify the Ethernet device and inspect it:

```bash
ifconfig en5
```

Replace `en5` with the actual device name.

An interface may be administratively enabled but still lack a working physical connection.

### 🖆 Check Link Status

Use:

```bash
ifconfig en5
```

Inspect the interface flags and media information when available.

You can also inspect hardware information through:

**Apple menu → About This Mac → More Info → System Report → Network**

The exact navigation varies by macOS version.

### 🖆 Test Another Adapter

Some USB-C and Thunderbolt Ethernet adapters require compatible drivers or firmware.

If Ethernet fails:

1. Test the adapter on another compatible computer.
2. Test another adapter on the Mac.
3. Check macOS compatibility.
4. Check for firmware or driver updates from the manufacturer.

Avoid installing unverified third-party network drivers.

# 🗁 Diagnose IP Address and DHCP Problems

An incorrect or missing IP configuration can prevent communication with the local network.

### 🖆 Check the Assigned IP Address

Run:

```bash
ipconfig getifaddr en0
```

Replace `en0` with the relevant interface.

Display all network interface information:

```bash
ifconfig
```

A typical private IPv4 address may look like:

```text
192.168.1.25
```

A self-assigned IPv4 address in the `169.254.0.0/16` range generally indicates that the device did not obtain a normal IPv4 address through DHCP.

This can happen when:

* The DHCP server is unavailable.
* The router is not responding.
* The wireless connection is unstable.
* The DHCP address pool is exhausted.
* Network authentication is incomplete.

### 🖆 Renew the DHCP Lease

Open:

**System Settings → Network → Wi-Fi → Details → TCP/IP**

Select:

**Renew DHCP Lease**

For Ethernet, select the Ethernet service and access its TCP/IP settings.

You can also renew the lease from Terminal:

```bash
sudo ipconfig set en0 DHCP
```

Replace `en0` with the correct network interface.

This requests a new DHCP configuration. It does not repair a DHCP server that is unavailable or misconfigured.

### 🖆 Inspect the DHCP Configuration

Run:

```bash
ipconfig getpacket en0
```

This displays information from the DHCP packet associated with the interface, when available.

Look for:

* DHCP server identifier.
* Assigned IP address.
* Subnet mask.
* Router information.
* Lease duration.

### 🖆 Check the Default Gateway

Run:

```bash
route -n get default
```

Example output:

```text
destination: default
gateway: 192.168.1.1
interface: en0
```

The gateway should normally be the router or another configured next-hop device.

Test connectivity to it:

```bash
ping -c 4 192.168.1.1
```

Replace the address with the actual gateway.

If the gateway does not respond, verify the local network configuration and router behavior. Some networks block ICMP, so a failed ping alone does not prove that the gateway is unavailable.

# 🗁 Diagnose Network Connectivity

Use a sequence of tests to determine where communication fails.

### 🖆 Test the Local Interface

Check the loopback interface:

```bash
ping -c 4 127.0.0.1
```

This verifies basic local TCP/IP loopback functionality.

It does not verify the physical network connection.

### 🖆 Test the Default Gateway

```bash
route -n get default
```

Then test the returned gateway:

```bash
ping -c 4 192.168.1.1
```

### 🖆 Test External IP Connectivity

```bash
ping -c 4 1.1.1.1
```

You can also test another known external IP address.

If external IP connectivity works but domain names do not resolve, investigate DNS.

If it fails, investigate routing, firewall rules, VPN configuration, and upstream connectivity.

### 🖆 Test HTTPS Connectivity

Use:

```bash
curl -I https://www.apple.com
```

A successful response indicates that the Mac can establish an HTTPS connection to the destination.

An HTTP response such as `200`, `301`, or `403` still demonstrates that an HTTP exchange occurred. The exact status depends on the destination.

A connection timeout or name-resolution error requires further investigation.

### 🖆 Test the Network Path

Run:

```bash
traceroute 1.1.1.1
```

This helps identify where packets stop receiving responses along the route.

Some routers and networks filter traceroute traffic, so incomplete output does not necessarily indicate a network failure.

# 🗁 Check DNS Configuration

DNS problems are covered in detail in the next document:

`07-dns-not-working.md`

For initial network diagnosis, inspect DNS servers:

```bash
networksetup -getdnsservers Wi-Fi
```

For Ethernet:

```bash
networksetup -getdnsservers Ethernet
```

The service names must match the names configured in macOS.

Inspect DNS resolution:

```bash
scutil --dns
```

Test a hostname:

```bash
nslookup apple.com
```

If IP connectivity works but hostname resolution fails, focus on DNS rather than resetting the entire network configuration.

# 🗁 Check VPN and Proxy Configuration

VPN clients and proxy settings can change routing, DNS resolution, and network access.

### 🖆 Disconnect VPN Temporarily

If a VPN is active:

1. Open the VPN application.
2. Disconnect the VPN.
3. Test local and internet connectivity.
4. Reconnect the VPN.
5. Compare the results.

If connectivity returns after disconnecting the VPN, investigate:

* VPN gateway availability.
* Tunnel configuration.
* Split tunneling rules.
* VPN-provided DNS servers.
* Routing conflicts.
* Endpoint security policies.

For managed devices, follow organizational VPN policies.

### 🖆 Inspect Proxy Settings

Open:

**System Settings → Network → Wi-Fi → Details → Proxies**

Review:

* Auto Proxy Discovery.
* Automatic Proxy Configuration.
* Web Proxy (HTTP).
* Secure Web Proxy (HTTPS).
* SOCKS Proxy.

An incorrect proxy address or unavailable proxy server can prevent applications from accessing the internet.

Do not remove organization-managed proxy settings without authorization.

### 🖆 Inspect VPN and Network Services

Run:

```bash
scutil --nc list
```

This displays configured network connection services.

Review the output for VPN connections and their states.

# 🗁 Check Firewall and Security Software

Network traffic can be blocked by local security controls.

### 🖆 Inspect macOS Firewall

Open:

**System Settings → Network → Firewall**

Review whether the firewall is enabled and whether application-specific rules are affecting connectivity.

The macOS application firewall primarily controls incoming connections. It should not automatically be assumed to be the cause of all outbound connectivity failures.

### 🖆 Check Third-Party Security Software

Temporarily investigate whether the following software affects network access:

* Endpoint protection.
* Network filtering applications.
* VPN clients.
* DNS filtering applications.
* Content filtering tools.
* Third-party firewalls.

Check their logs and policy configuration.

Avoid disabling security controls permanently. If a temporary test is necessary, perform it under an approved troubleshooting procedure and restore the original configuration afterward.

# 🗁 Inspect macOS Network Services

macOS allows multiple network services and interfaces to coexist.

Examples include:

* Wi-Fi.
* Ethernet.
* Thunderbolt Bridge.
* VPN.
* USB Ethernet adapters.

### 🖆 List Network Services

Run:

```bash
networksetup -listallnetworkservices
```

Example:

```text
An asterisk (*) denotes that a network service is disabled.

Wi-Fi
Ethernet
Thunderbolt Bridge
```

### 🖆 List Hardware Ports

Run:

```bash
networksetup -listallhardwareports
```

This identifies the relationship between hardware ports and device names.

### 🖆 Inspect Network Service Order

Run:

```bash
networksetup -listnetworkserviceorder
```

A Mac may have multiple active network services. Their order and routing behavior can affect which connection is preferred.

Review the service order in:

**System Settings → Network → More (...) → Set Service Order**

The exact interface varies by macOS version.

### 🖆 Check Network Interface Configuration

Run:

```bash
ifconfig
```

Review:

* Interface names.
* Interface state.
* IPv4 and IPv6 addresses.
* Hardware addresses.
* Network interface flags.

Do not delete or modify interface configuration files manually as an initial troubleshooting step.

# 🗁 Restart Network Equipment

If several devices experience connectivity problems, investigate the network equipment.

Recommended sequence:

1. Check whether the modem or ONT reports a service fault.
2. Check router status and internet connectivity.
3. Check switch status and uplink connections.
4. Restart the router if appropriate.
5. Restart the modem or ONT according to the ISP's instructions.
6. Allow the equipment to reconnect fully.
7. Test the Mac again.

For business networks, coordinate restarts with the network administrator because they can interrupt other users and services.

# 🗁 Remove and Recreate a Network Service

If a specific network service appears corrupted, recreating it may help.

Before proceeding:

* Record the existing IP configuration.
* Record DNS server addresses.
* Record proxy settings.
* Record any required static routes.
* Confirm whether the device is managed by an organization.

To recreate a Wi-Fi service:

1. Open **System Settings → Network**.
2. Select Wi-Fi.
3. Use the service actions menu if available.
4. Remove the service only if macOS permits it.
5. Add the service again.
6. Reconnect to the required wireless network.
7. Restore any required custom configuration.

Some macOS versions do not allow removal of built-in services such as Wi-Fi. In that case, use the available reset or diagnostic options rather than attempting to force removal.

# 🗁 Reset Network Configuration

A network reset should be considered only after simpler checks have failed.

It can remove or alter custom configuration, including:

* Static IP addresses.
* DNS servers.
* Proxy settings.
* VPN-related configuration.
* Custom network services.
* Preferred wireless network information.

### 🖆 Before Resetting

Record the current settings:

```bash
networksetup -listallnetworkservices
```

```bash
networksetup -listallhardwareports
```

```bash
networksetup -listnetworkserviceorder
```

```bash
scutil --dns
```

Also record custom TCP/IP and proxy configuration through System Settings.

### 🖆 Use macOS Settings First

Prefer the built-in interface to remove and recreate an affected service or restore its configuration.

Avoid blindly deleting files from:

```text
/Library/Preferences/SystemConfiguration/
```

This directory contains system network configuration data. Removing files manually can disrupt networking and other system settings.

If a full reset is necessary, use an Apple-supported procedure appropriate to the installed macOS version and maintain a backup of the original configuration.

Restart the Mac after the reset and reconfigure network services as required.

# 🗁 Check Network Logs

Logs can help identify authentication failures, interface resets, DHCP problems, and connection interruptions.

### 🖆 Open Console

1. Open **Applications → Utilities → Console**.
2. Select the Mac in the sidebar.
3. Search for relevant terms.
4. Reproduce the network problem.
5. Review events around the failure time.

Useful search terms include:

```text
Wi-Fi
airportd
DHCP
networkd
configd
wifid
```

Available process names and log details vary across macOS releases.

### 🖆 Use the Unified Logging System

Inspect recent network-related events:

```bash
log show --last 10m --style compact --predicate 'process == "airportd"'
```

Inspect DHCP-related messages:

```bash
log show --last 10m --style compact --predicate 'eventMessage CONTAINS[c] "DHCP"'
```

Follow live logs:

```bash
log stream --style compact --predicate 'process == "airportd"'
```

Press `Control + C` to stop the live stream.

Unified logs may contain network identifiers and other sensitive information. Review them before sharing diagnostic output.

# 🗁 Update macOS

Network compatibility problems can result from outdated system software, firmware, or third-party drivers.

Open:

**System Settings → General → Software Update**

Then:

1. Check for available updates.
2. Review the update details.
3. Install the appropriate update.
4. Restart the Mac if required.
5. Test the network connection again.

Also check for compatible updates to:

* Router firmware.
* USB-C Ethernet adapter firmware.
* VPN applications.
* Network security software.

Use trusted vendor sources for third-party updates.

# 🗁 Advanced Troubleshooting

### 🖆 Inspect Routing Table

Run:

```bash
netstat -rn
```

This displays the routing table.

Look for:

* Default routes.
* Interface assignments.
* Local subnet routes.
* Unexpected VPN routes.
* Duplicate or conflicting routes.

An incorrect default route can cause traffic to leave through the wrong interface.

### 🖆 Inspect Active Network Connections

Run:

```bash
netstat -an
```

For active TCP connections:

```bash
netstat -an | grep ESTABLISHED
```

This can help determine whether applications are establishing network connections.

### 🖆 Inspect Listening Services

Run:

```bash
sudo lsof -i -P -n
```

This lists processes using network sockets.

To inspect a specific port:

```bash
sudo lsof -i :8080
```

Replace `8080` with the required port.

### 🖆 Check IPv6 Configuration

Some networks have IPv6 configuration problems even when IPv4 works.

Inspect interface addresses:

```bash
ifconfig
```

Inspect IPv6 routes:

```bash
netstat -rn -f inet6
```

Check whether the router and network provide working IPv6 connectivity.

Do not disable IPv6 globally as a default troubleshooting measure. Identify the actual IPv6 issue and apply a targeted correction.

### 🖆 Capture Network Packets

For advanced diagnosis, `tcpdump` can capture packets from a network interface.

Example:

```bash
sudo tcpdump -i en0
```

Capture DNS traffic:

```bash
sudo tcpdump -i en0 port 53
```

Capture traffic to or from a particular host:

```bash
sudo tcpdump -i en0 host 1.1.1.1
```

Replace `en0` with the correct interface.

Stop the capture with `Control + C`.

Packet captures may contain sensitive network information, including hostnames and unencrypted application data. Handle and share them carefully.

# 🗁 Common Mistakes

| Mistake | Better approach |
|---|---|
| Resetting all network settings immediately | Identify the failing network layer first |
| Assuming Wi-Fi connection means internet access | Test gateway and external connectivity |
| Changing DNS when no IP address exists | Diagnose DHCP and interface configuration first |
| Disabling the firewall permanently | Inspect specific rules and blocked traffic |
| Deleting system configuration files manually | Use supported macOS network settings |
| Assuming every Mac uses `en0` for Wi-Fi | Identify interfaces using `networksetup` |
| Repeatedly restarting the router | Determine whether the issue affects one device or the entire network |
| Ignoring VPN configuration | Compare connectivity with and without the VPN |
| Disabling IPv6 without diagnosis | Inspect IPv6 routes and network support |
| Sharing packet captures without review | Check for sensitive information before sharing |

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Network Not Working"] --> B["Check Wi-Fi or Ethernet Status"]
    B --> C{"Physical or Wireless Link Available?"}
    C -->|No| D["Check Cable, Adapter, Signal, and Router"]
    D --> B
    C -->|Yes| E["Check Assigned IP Address"]
    E --> F{"Valid IP Configuration?"}
    F -->|No| G["Inspect DHCP and Renew Lease"]
    G --> E
    F -->|Yes| H["Check Default Gateway"]
    H --> I{"Gateway Reachable?"}
    I -->|No| J["Inspect Local Network and Routing"]
    I -->|Yes| K["Test External IP Connectivity"]
    K --> L{"External IP Reachable?"}
    L -->|No| M["Inspect VPN, Firewall, Router, and ISP"]
    L -->|Yes| N["Test Domain Name Resolution"]
    N --> O{"DNS Working?"}
    O -->|No| P["Investigate DNS Configuration"]
    O -->|Yes| Q["Test Application Connectivity"]
    Q --> R{"Application Works?"}
    R -->|No| S["Inspect Application, Proxy, and Security Rules"]
    R -->|Yes| T["Monitor and Verify Stability"]
    J --> U["Retest Connectivity"]
    M --> U
    P --> U
    S --> U
    U --> B
```

# 🗁 Verification Checklist

After applying a fix, verify the following:

* [ ] Wi-Fi or Ethernet interface is enabled.
* [ ] The Mac connects to the correct network.
* [ ] The interface receives a valid IP address.
* [ ] The subnet mask and gateway are correct.
* [ ] The default route points to the expected gateway.
* [ ] The Mac can communicate with the local gateway.
* [ ] External IP connectivity works.
* [ ] DNS resolution works.
* [ ] HTTPS connections work.
* [ ] Required applications can access the network.
* [ ] VPN and proxy settings work as expected.
* [ ] The connection remains stable after restarting the Mac.
* [ ] Custom network configuration has been preserved or restored.

# 🗁 Best Practices

* Diagnose physical connectivity before changing software configuration.
* Test local gateway connectivity before testing external services.
* Separate IP connectivity problems from DNS resolution problems.
* Keep macOS and network-related software updated.
* Use reliable Wi-Fi access points and properly configured routers.
* Document static IP, DNS, proxy, and VPN settings before modifying them.
* Avoid unnecessary network configuration resets.
* Use packet captures and system logs when ordinary diagnostics are insufficient.
* Keep sensitive diagnostic information private.
* Test connectivity after every significant configuration change.

# 🗁 Summary

macOS network problems can originate from physical connections, wireless interference, DHCP, IP addressing, routing, DNS, VPNs, proxies, firewalls, or application-specific configuration.

A structured troubleshooting sequence helps isolate the cause:

1. Verify the physical or wireless connection.
2. Inspect the network interface.
3. Check IP addressing and DHCP.
4. Test the default gateway.
5. Test external IP connectivity.
6. Verify DNS resolution.
7. Investigate VPN, proxy, and security software.
8. Review system logs and advanced network diagnostics.
9. Apply a targeted fix and verify stability.

The next troubleshooting document covers DNS-specific failures in macOS.

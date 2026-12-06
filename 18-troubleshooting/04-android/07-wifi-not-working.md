# Android Wi-Fi Not Working

Android Wi-Fi problems occur when a device cannot discover wireless networks, connect to an access point, obtain an IP address, communicate with the local network, or access the internet.

Common symptoms include:

* Wi-Fi cannot be enabled.
* Available wireless networks do not appear.
* The device cannot connect to a known network.
* Wi-Fi repeatedly disconnects.
* The device displays "Connected, no internet."
* The device connects but cannot access websites.
* Wi-Fi works on other devices but not on the affected device.
* Connection becomes unstable when moving between access points.
* Wi-Fi works after restarting but fails again later.
* Applications report network errors despite an active Wi-Fi connection.

This guide explains how to diagnose Android Wi-Fi connectivity problems, identify whether the issue is device-related or network-related, and restore wireless connectivity.

# 🗁 Understand Android Wi-Fi Connectivity

### 🖆 Wi-Fi Connection Architecture

An Android device connects to a wireless access point using IEEE 802.11.

A typical connection involves several stages:

1. Wi-Fi radio initialization.
2. Wireless network discovery.
3. Authentication.
4. Association with the access point.
5. DHCP address assignment.
6. Default gateway configuration.
7. DNS configuration.
8. Internet connectivity.

A failure at any stage can prevent normal network access.

### 🖆 Wi-Fi Network Components

| Component | Function |
|---|---|
| Wi-Fi adapter | Provides wireless connectivity |
| Access point | Provides wireless network access |
| SSID | Identifies the wireless network |
| BSSID | Identifies a specific access point radio |
| WPA2/WPA3 | Provides wireless security |
| DHCP server | Assigns IP configuration |
| Default gateway | Routes traffic to other networks |
| DNS resolver | Resolves domain names |
| Router | Connects local networks to other networks and the internet |

### 🖆 Understand Wi-Fi Frequency Bands

| Band | Characteristics |
|---|---|
| 2.4 GHz | Longer range, more interference, generally lower throughput |
| 5 GHz | Higher throughput, shorter range, more available channels |
| 6 GHz | Additional spectrum and capacity with compatible devices and access points |

Not every Android device supports every frequency band.

Support also depends on regional regulations and access point configuration.

### 🖆 Understand Wi-Fi Security

Common wireless security standards include:

* WPA2-Personal.
* WPA3-Personal.
* WPA2/WPA3 transition mode.
* Enterprise authentication such as WPA2-Enterprise.

Older devices may not support newer security configurations.

Use compatible and secure wireless settings rather than weakening network security unnecessarily.

# 🗁 Identify the Wi-Fi Problem

### 🖆 Collect Basic Device Information

Record:

* Device manufacturer.
* Device model.
* Android version.
* Build number.
* Wi-Fi network name.
* Router or access point model.
* Whether other devices can connect.
* Whether the problem affects one network or all networks.
* Whether the issue occurs on 2.4 GHz, 5 GHz, or 6 GHz.
* Exact error messages.
* When the problem started.

### 🖆 Determine the Scope

Check whether:

* Only one Android device is affected.
* Multiple Android devices are affected.
* All devices are affected.
* The problem occurs only on one SSID.
* The problem occurs on different wireless networks.
* The issue occurs only in one location.

This helps distinguish device-specific problems from access point or ISP problems.

### 🖆 Test Another Wi-Fi Network

Connect the device to another trusted network.

For example:

* A different home network.
* An office wireless network.
* A trusted mobile hotspot.

Interpret the result:

| Test result | Possible cause |
|---|---|
| Works on another network | Original router or network configuration |
| Fails on every network | Android device or Wi-Fi hardware |
| Connects but cannot access internet | Gateway, DNS, router, or upstream connectivity |
| Only one frequency band fails | Band compatibility or access point configuration |
| Disconnects at a specific location | Weak signal or interference |

### 🖆 Test Other Devices

Connect another device to the same Wi-Fi network.

If other devices also fail, investigate the router, DHCP server, DNS, and internet connection.

If only one Android device fails, focus on Android network settings, application behavior, and Wi-Fi hardware.

# 🗁 Basic Android Wi-Fi Troubleshooting

### 🖆 Verify Wi-Fi Is Enabled

Open:

**Settings > Network & Internet > Internet**

On some devices:

**Settings > Connections > Wi-Fi**

Confirm that Wi-Fi is enabled.

If the Wi-Fi switch cannot be enabled or immediately turns off, investigate device-level software or hardware problems.

### 🖆 Toggle Airplane Mode

1. Open Quick Settings.
2. Enable Airplane mode.
3. Wait several seconds.
4. Disable Airplane mode.
5. Enable Wi-Fi.
6. Test the connection.

Airplane mode temporarily changes wireless radio states and can help recover a stuck connection.

### 🖆 Toggle Wi-Fi

1. Open Settings.
2. Disable Wi-Fi.
3. Wait approximately 10 seconds.
4. Enable Wi-Fi.
5. Wait for network discovery.
6. Connect to the required SSID.

### 🖆 Restart the Android Device

Restarting can recover temporary network service or driver problems.

1. Save important work.
2. Restart the device.
3. Wait for Android to complete startup.
4. Enable Wi-Fi.
5. Connect to the network.
6. Test internet access.

### 🖆 Restart the Router

If multiple devices experience the same problem:

1. Check router power and indicator lights.
2. Restart the router using its normal procedure.
3. Allow it to finish initialization.
4. Reconnect the Android device.
5. Test connectivity.

Avoid repeatedly restarting network equipment when the issue is clearly isolated to one device.

# 🗁 Troubleshoot Wi-Fi Network Discovery

### 🖆 Check Available Networks

Open:

**Settings > Wi-Fi**

Review the list of available networks.

Confirm that the required SSID appears.

### 🖆 Check SSID Visibility

Some access points disable SSID broadcasting.

If the network is hidden, use the option to add a network manually.

Enter:

* Network name (SSID).
* Security type.
* Password.
* Additional authentication information if required.

Hidden SSIDs are not a meaningful security control by themselves.

### 🖆 Check Frequency Band Compatibility

Verify that the Android device supports the access point's configured frequency band.

For example, a device that does not support 5 GHz cannot connect to a network operating exclusively on that band.

If necessary, test a compatible 2.4 GHz network.

### 🖆 Check Wireless Channel Configuration

Some devices have limited support for particular channels or regional channel configurations.

Check:

* 2.4 GHz channel.
* 5 GHz channel.
* 6 GHz availability.
* Regulatory domain.
* Access point compatibility.

Use channels permitted in the operating region.

### 🖆 Check Signal Strength

Move closer to the access point.

Observe whether the network appears or becomes more stable.

Weak signals may result from:

* Distance.
* Walls and physical obstructions.
* Metal structures.
* Interference.
* Access point placement.
* Antenna problems.

### 🖆 Check Access Point Configuration

Review:

* SSID broadcasting.
* Wireless radio status.
* Supported frequency bands.
* Channel configuration.
* Security mode.
* Client limits.
* MAC filtering.
* Access control rules.

Do not change multiple router settings simultaneously. Make one controlled change and test again.

# 🗁 Troubleshoot Wi-Fi Authentication Failure

### 🖆 Verify the Wi-Fi Password

Confirm that the password is correct.

Check:

* Uppercase and lowercase characters.
* Special characters.
* Accidental spaces.
* Keyboard language.
* Password changes on the router.

### 🖆 Forget and Reconnect to the Network

1. Open Wi-Fi settings.
2. Select the affected network.
3. Choose Forget.
4. Scan for available networks.
5. Select the same SSID.
6. Enter the correct password.
7. Connect again.

This removes the saved network configuration and creates a fresh connection profile.

### 🖆 Check Security Compatibility

Verify that the device supports the router's security mode.

For example:

* Older devices may not support WPA3-only networks.
* Enterprise networks may require certificates or credentials.
* WPA2/WPA3 transition configurations may behave differently across devices.

Use a compatible security configuration while retaining appropriate protection.

### 🖆 Check Enterprise Authentication

For WPA2-Enterprise or WPA3-Enterprise networks, verify:

* EAP method.
* Identity.
* Anonymous identity, if required.
* CA certificate.
* Domain validation.
* Client certificate.
* Username and password.
* Authentication server availability.

Contact the network administrator when enterprise credentials or certificates are managed centrally.

### 🖆 Check MAC Address Filtering

Android may use a randomized MAC address for individual Wi-Fi networks.

If the router uses MAC filtering, verify whether the allowed address matches the address currently used by Android.

Review the network's privacy or MAC address settings.

Do not disable MAC randomization unnecessarily. Prefer updating the network's approved device registration.

# 🗁 Troubleshoot IP Address and DHCP Problems

### 🖆 Understand DHCP

Dynamic Host Configuration Protocol (DHCP) assigns network configuration to connected devices.

Typical configuration includes:

* IPv4 address.
* Subnet mask.
* Default gateway.
* DNS servers.
* Lease duration.

If DHCP fails, Android may connect to the access point but fail to communicate properly with the local network.

### 🖆 Check IP Configuration

Open the connected network's details in Wi-Fi settings.

Review the assigned IP address and gateway where available.

A typical private IPv4 address may look like:

```text
192.168.1.105
```

A link-local IPv4 address in the `169.254.0.0/16` range may indicate that normal DHCP configuration was not obtained.

### 🖆 Check DHCP Server Availability

If multiple devices cannot obtain IP addresses, investigate the router's DHCP service.

Review:

* DHCP server status.
* Address pool.
* Available leases.
* Lease exhaustion.
* Duplicate IP addresses.
* VLAN configuration.
* DHCP reservations.

### 🖆 Renew the Connection

Forget the Wi-Fi network and reconnect.

This requests a new network configuration.

If the issue persists, restart the router's DHCP service using its supported management interface.

### 🖆 Check Static IP Configuration

Android may have a manually configured IP address.

Open the network's advanced settings.

Check whether IP settings are configured as:

* DHCP.
* Static.

For normal troubleshooting, use DHCP unless the network administrator requires a static configuration.

An incorrect static IP, subnet mask, gateway, or DNS server can prevent connectivity.

# 🗁 Troubleshoot Connected but No Internet

### 🖆 Understand the Difference Between Wi-Fi and Internet Access

A successful Wi-Fi association does not guarantee internet access.

The device may be connected to the access point while:

* The router has no upstream connection.
* DHCP configuration is incorrect.
* DNS resolution fails.
* A captive portal requires authentication.
* A firewall blocks traffic.
* The ISP connection is unavailable.

### 🖆 Test the Local Gateway

Using ADB, inspect the routing table:

```bash
adb shell ip route
```

Identify the default gateway.

Example:

```text
default via 192.168.1.1 dev wlan0
```

Test the gateway:

```bash
adb shell ping -c 4 192.168.1.1
```

Replace the address with the actual gateway.

If the gateway is unreachable, investigate local Wi-Fi association, IP configuration, or router behavior.

Some routers block ICMP responses, so a failed ping is not conclusive by itself.

### 🖆 Test Internet Connectivity

Test a public IP address:

```bash
adb shell ping -c 4 1.1.1.1
```

If the gateway responds but public IP connectivity fails, investigate:

* Router WAN connectivity.
* ISP service.
* Routing.
* Firewall rules.
* Network restrictions.

ICMP may be blocked by some networks. Use an additional connectivity test before concluding that internet access is unavailable.

### 🖆 Test DNS Resolution

Run:

```bash
adb shell ping -c 4 example.com
```

If an IP address is reachable but domain names cannot be resolved, investigate DNS configuration.

Additional diagnostics are covered in the DNS troubleshooting section of the documentation.

### 🖆 Check Captive Portal Authentication

Public Wi-Fi networks may require browser-based authentication.

Examples include:

* Hotel networks.
* Airports.
* Cafes.
* Universities.
* Office guest networks.

Open a browser and check whether a sign-in page appears.

Complete the required authentication and retest internet access.

### 🖆 Check VPN and Proxy Settings

VPN applications and proxy configurations may affect network connectivity.

Temporarily disconnect the VPN for diagnostic purposes when permitted.

Review:

**Settings > Network & Internet > VPN**

Also inspect the connected Wi-Fi network's proxy configuration.

Restore the original configuration after testing.

# 🗁 Troubleshoot Wi-Fi Disconnections

### 🖆 Identify Disconnection Patterns

Determine whether disconnections occur:

* Immediately after connecting.
* After the screen turns off.
* When moving between rooms.
* During video streaming.
* During large downloads.
* At regular intervals.
* Only on one access point.

The pattern helps identify power management, signal, roaming, or router problems.

### 🖆 Check Wi-Fi Signal Quality

Move closer to the access point.

If connectivity improves, investigate signal coverage and interference.

Check whether the problem occurs in specific areas.

### 🖆 Review Battery and Background Restrictions

Some manufacturer-specific power management features can affect background network activity.

Review:

**Settings > Apps > Select application > App battery usage**

Also check:

**Settings > Battery > Battery Saver**

Battery Saver may restrict background activity, but it should not normally require disabling Wi-Fi entirely.

### 🖆 Check Router Client Limits

Some routers impose limits on the number of connected devices.

Inspect the router's client list and connection limits.

Remove obsolete or unauthorized entries according to network policy.

### 🖆 Investigate Roaming Between Access Points

In networks with multiple access points, the Android device may move between BSSIDs under the same SSID.

Problems can occur because of:

* Weak coverage overlap.
* Incorrect roaming configuration.
* Authentication delays.
* Incompatible access point settings.
* Interference.
* Faulty mesh or controller configuration.

Test the device near each access point and compare behavior.

### 🖆 Check Wi-Fi Calling and Network Interactions

Wi-Fi calling and carrier-specific network services may interact with Wi-Fi connectivity.

If problems occur only during calls, check:

* Wi-Fi calling settings.
* Carrier support.
* Router configuration.
* VPN behavior.
* Network quality.

# 🗁 Check Android Network Configuration

### 🖆 Review Private DNS

Open:

**Settings > Network & Internet > Private DNS**

Depending on Android version, options may include:

* Off.
* Automatic.
* Private DNS provider hostname.

An incorrect provider hostname can cause domain resolution failures.

For diagnosis, compare behavior using Automatic mode where appropriate.

Restore the intended configuration after testing.

### 🖆 Review Proxy Configuration

Open the connected Wi-Fi network's advanced settings.

Check the proxy configuration.

Possible settings include:

* None.
* Manual.
* Proxy Auto-Configuration (PAC).

An incorrect proxy address or port can prevent application traffic from reaching its destination.

### 🖆 Review VPN Configuration

Check active VPN connections.

Some VPN applications use:

* Always-on VPN.
* Block connections without VPN.
* Per-app routing.
* Custom DNS.
* Firewall rules.

A misconfigured VPN can make a working Wi-Fi connection appear unusable.

### 🖆 Review Data and Network Restrictions

Check:

* Data Saver.
* Background data restrictions.
* Application network permissions.
* Manufacturer network-management tools.
* Parental or enterprise restrictions.

These controls may affect individual applications even when general Wi-Fi connectivity works.

# 🗁 Diagnose Wi-Fi Using ADB

### 🖆 Verify ADB Connection

Run:

```bash
adb version
```

Connect the Android device using USB debugging.

Check:

```bash
adb devices
```

Authorize the debugging computer on the device.

### 🖆 Inspect Wi-Fi Service Information

Run:

```bash
adb shell dumpsys wifi
```

This displays available Wi-Fi service diagnostics.

Depending on Android version and manufacturer, information may include:

* Wi-Fi state.
* Current network.
* Connection details.
* Scan results.
* Roaming information.
* Signal information.
* Network configuration.
* Connection history.

The output can be extensive and may contain sensitive network information.

### 🖆 Inspect Network Interfaces

Run:

```bash
adb shell ip link
```

Inspect IP addresses:

```bash
adb shell ip addr
```

Inspect routes:

```bash
adb shell ip route
```

The Wi-Fi interface is commonly named `wlan0`, but interface names can vary.

### 🖆 Inspect DNS Configuration

Run:

```bash
adb shell dumpsys connectivity
```

This provides connectivity service information.

Depending on Android version, it may include active network capabilities, link properties, DNS servers, and routing information.

### 🖆 Test Gateway Connectivity

Run:

```bash
adb shell ping -c 4 GATEWAY_IP
```

Example:

```bash
adb shell ping -c 4 192.168.1.1
```

### 🖆 Test Public IP Connectivity

Run:

```bash
adb shell ping -c 4 1.1.1.1
```

### 🖆 Test Domain Resolution

Run:

```bash
adb shell ping -c 4 example.com
```

If the ping utility is unavailable or restricted, use an appropriate network diagnostic application or browser-based test.

### 🖆 Capture Wi-Fi Logs

Clear existing logs:

```bash
adb logcat -c
```

Reproduce the issue.

Capture logs:

```bash
adb logcat -d -v threadtime > android-wifi-log.txt
```

Search for relevant messages:

```bash
grep -i -E "Wifi|wlan|DHCP|Supplicant|ConnectivityService|NetworkMonitor" android-wifi-log.txt
```

Log messages and component names vary across Android releases.

### 🖆 Generate a Bug Report

Run:

```bash
adb bugreport android-wifi-bugreport.zip
```

A bug report may contain detailed device diagnostics and sensitive information.

Store it securely and share it only with authorized support personnel.

# 🗁 Investigate Wi-Fi Driver and Hardware Problems

### 🖆 Identify Possible Driver Problems

Possible symptoms include:

* Wi-Fi cannot be enabled.
* Wi-Fi repeatedly turns off.
* Wireless networks cannot be discovered.
* Connection fails after a firmware update.
* Device freezes when Wi-Fi is enabled.
* Wi-Fi works inconsistently across reboots.

Check for available Android system updates and manufacturer firmware updates.

### 🖆 Test Multiple Wireless Networks

Try connecting to different trusted access points.

If the device fails across multiple independent networks, the problem may be related to Android software or Wi-Fi hardware.

### 🖆 Check for Physical Damage

Investigate whether the device has experienced:

* Liquid exposure.
* Physical impact.
* Recent repair.
* Board-level damage.
* Antenna disconnection.

Wi-Fi antenna or radio problems may require professional hardware inspection.

### 🖆 Use Safe Mode

Safe Mode temporarily disables most third-party applications.

The entry procedure varies by manufacturer.

General procedure on many devices:

1. Open the power menu.
2. Press and hold Power off.
3. Select Safe mode when prompted.
4. Allow the device to restart.
5. Test Wi-Fi connectivity.

If Wi-Fi works normally in Safe Mode, investigate third-party applications that manage VPNs, firewalls, DNS, or network traffic.

Restart normally to exit Safe Mode.

# 🗁 Reset Android Network Settings

### 🖆 Understand Network Reset

Android provides a network reset function on many devices.

It may reset:

* Saved Wi-Fi networks.
* Bluetooth pairings.
* Mobile network configuration.
* Other network preferences.

The exact behavior depends on the manufacturer and Android version.

### 🖆 Perform a Network Reset

A typical path is:

**Settings > System > Reset options > Reset Wi-Fi, mobile & Bluetooth**

On some devices:

**Settings > General management > Reset > Reset network settings**

Confirm the operation.

### 🖆 Reconfigure Network Connections

After resetting:

1. Enable Wi-Fi.
2. Scan for networks.
3. Select the required SSID.
4. Enter the password.
5. Reconfigure VPN settings if necessary.
6. Restore approved proxy or DNS settings.
7. Test connectivity.

Network reset may remove saved credentials and Bluetooth pairings, so ensure required information is available beforehand.

# 🗁 Troubleshoot Wi-Fi After Android Updates

### 🖆 Identify Update-Related Problems

Wi-Fi problems may begin after:

* Android version upgrades.
* Security updates.
* Firmware updates.
* Google Play system updates.
* Router firmware changes.

Record the update date and build number.

### 🖆 Check Known Compatibility Issues

Review manufacturer support information for:

* Wi-Fi driver defects.
* Router compatibility.
* Security mode changes.
* Firmware regressions.
* Known connectivity issues.

### 🖆 Apply Available Updates

Install supported Android and application updates.

If the problem started after a router firmware update, review the router manufacturer's release notes and compatibility guidance.

Do not install unofficial firmware as a routine troubleshooting step.

# 🗁 When to Escalate

Escalate the issue when:

* Wi-Fi cannot be enabled.
* The device cannot discover networks after basic troubleshooting.
* Wi-Fi fails across multiple independent networks.
* The device repeatedly disconnects despite strong signal.
* Multiple devices experience the same network failure.
* DHCP configuration cannot be obtained.
* Router authentication repeatedly fails.
* Wi-Fi stops working after a firmware update.
* Hardware damage is suspected.
* Network reset does not resolve the problem.

Provide:

* Device manufacturer and model.
* Android version and build number.
* Router and access point model.
* SSID and frequency band.
* Signal conditions.
* IP address and gateway information.
* Whether other devices can connect.
* Whether other networks work.
* Exact error messages.
* `dumpsys wifi` output.
* Relevant Logcat messages.
* Bug report, if appropriate.
* Troubleshooting steps already performed.

Remove passwords and other sensitive information before sharing diagnostic logs.

# 🗁 Android Wi-Fi Troubleshooting Workflow

```mermaid
flowchart TD
    A["Android Wi-Fi not working"] --> B["Collect device and network information"]
    B --> C{"Can Wi-Fi be enabled?"}
    C -->|No| D["Restart device and investigate software or hardware"]
    C -->|Yes| E{"Can the required SSID be discovered?"}
    E -->|No| F["Check signal, band, channel, and SSID settings"]
    E -->|Yes| G{"Can the device authenticate and connect?"}
    G -->|No| H["Verify password, security, certificates, and access controls"]
    G -->|Yes| I{"Does Android obtain an IP address?"}
    I -->|No| J["Investigate DHCP and IP configuration"]
    I -->|Yes| K["Test gateway connectivity"]
    K --> L{"Can the gateway be reached?"}
    L -->|No| M["Investigate local wireless and router connectivity"]
    L -->|Yes| N["Test public IP and DNS resolution"]
    N --> O{"Internet access works?"}
    O -->|Yes| P["Verify application connectivity"]
    O -->|No| Q["Investigate DNS, VPN, proxy, firewall, and ISP"]
    D --> R["Collect diagnostics and escalate if unresolved"]
    F --> R
    H --> R
    J --> R
    M --> R
    Q --> R
    P --> S["Document root cause and resolution"]
```

# 🗁 Best Practices

* Keep Android updated.
* Use compatible Wi-Fi security settings.
* Use strong wireless passwords.
* Keep router firmware updated.
* Place access points for adequate coverage.
* Avoid unnecessary changes to router configuration.
* Use DHCP unless static addressing is required.
* Review VPN and Private DNS configuration.
* Forget and reconnect to corrupted saved network profiles.
* Use ADB for advanced connectivity diagnostics.
* Compare behavior across multiple networks.
* Preserve diagnostic logs before resetting network settings.
* Protect bug reports because they may contain sensitive information.
* Document recurring wireless problems.

# 🗁 Common Mistakes

| Mistake | Why it is a problem |
|---|---|
| Assuming Wi-Fi connection means internet access | Local association and internet connectivity are separate |
| Repeatedly entering the same incorrect password | Does not resolve authentication configuration problems |
| Changing multiple router settings simultaneously | Makes root-cause identification difficult |
| Assuming DNS is responsible for every connection failure | DHCP, routing, authentication, and upstream connectivity may also fail |
| Using a static IP without verifying the network | Can create address conflicts or incorrect routing |
| Disabling wireless security | Exposes the network unnecessarily |
| Resetting all device settings immediately | Removes useful configuration and diagnostic information |
| Installing unknown Wi-Fi repair applications | May introduce security and privacy risks |
| Ignoring signal strength | Weak coverage can cause intermittent connectivity |
| Assuming a failed ping proves complete network failure | ICMP traffic may be blocked |
| Ignoring VPN and Private DNS settings | These can affect application connectivity |
| Sharing unrestricted bug reports | Diagnostic reports may contain sensitive information |

# 🗁 Troubleshooting Checklist

* [ ] Record device manufacturer and model.
* [ ] Record Android version and build number.
* [ ] Identify the affected SSID.
* [ ] Check whether Wi-Fi can be enabled.
* [ ] Check whether the SSID is visible.
* [ ] Verify signal strength.
* [ ] Check frequency band compatibility.
* [ ] Verify the Wi-Fi password.
* [ ] Forget and reconnect to the network.
* [ ] Test another trusted Wi-Fi network.
* [ ] Test another device on the same network.
* [ ] Restart the Android device.
* [ ] Restart the router when appropriate.
* [ ] Check DHCP and IP configuration.
* [ ] Verify the default gateway.
* [ ] Test gateway connectivity.
* [ ] Test public IP connectivity.
* [ ] Check DNS resolution.
* [ ] Review Private DNS settings.
* [ ] Review VPN and proxy configuration.
* [ ] Check captive portal authentication.
* [ ] Inspect router access controls.
* [ ] Capture ADB Wi-Fi diagnostics.
* [ ] Review relevant Logcat messages.
* [ ] Test in Safe Mode when appropriate.
* [ ] Reset network settings if necessary.
* [ ] Verify connectivity after troubleshooting.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Android Wi-Fi failures can occur during network discovery, authentication, association, DHCP configuration, routing, DNS resolution, or internet access.

Begin by determining whether the issue affects one device or the entire network. Test another Wi-Fi network and inspect the connection stage where the failure occurs.

Use Android Settings for basic troubleshooting and ADB commands such as `dumpsys wifi`, `ip addr`, `ip route`, and `logcat` for deeper diagnostics.

Apply targeted corrections, verify connectivity at each network layer, and document the final resolution.

# Android Mobile Data Not Working

Mobile data problems occur when an Android device cannot establish or maintain an internet connection through a cellular network.

Unlike Wi-Fi connectivity, mobile data depends on the SIM or eSIM, cellular radio, mobile network registration, APN configuration, carrier provisioning, and the operator's packet data network.

Common symptoms include:

* Mobile data cannot be enabled.
* The device displays No Service or Emergency Calls Only.
* The device detects the SIM but cannot register on the network.
* Mobile data is enabled but there is no internet access.
* The 4G, LTE, 5G, or other network indicator does not appear.
* Mobile data works intermittently.
* Calls and SMS work, but mobile internet does not.
* Internet works only on 2G or 3G.
* Mobile data stops working after changing SIM cards.
* Internet works with one SIM but not another.
* Mobile data stops working after an Android or carrier configuration update.

This guide explains how to diagnose mobile data failures, identify SIM and carrier problems, inspect APN configuration, and restore cellular internet connectivity.

# 🗁 Understand Android Mobile Data Architecture

### 🖆 Cellular Connectivity Overview

A typical Android mobile data connection involves several components:

1. SIM or eSIM identification.
2. Cellular radio initialization.
3. Mobile network discovery.
4. Network registration.
5. Radio access technology selection.
6. Packet data session establishment.
7. APN configuration.
8. IP address assignment.
9. DNS and routing configuration.
10. Internet connectivity.

A failure at any stage can prevent mobile internet access.

### 🖆 Mobile Network Components

| Component | Function |
|---|---|
| SIM/eSIM | Identifies the subscriber |
| Modem/baseband | Handles cellular radio communication |
| Mobile network | Provides cellular coverage and connectivity |
| BTS/eNodeB/gNodeB | Provides radio access, depending on network generation |
| RAN | Radio Access Network |
| Core network | Handles subscriber sessions and network services |
| APN | Identifies the packet data network and associated connection settings |
| DHCP or carrier IP allocation | Provides IP configuration through the mobile network |
| DNS | Resolves domain names |
| ISP/carrier gateway | Provides access to external networks |

### 🖆 Understand Mobile Network Generations

| Technology | Description |
|---|---|
| 2G | GSM-based cellular connectivity |
| 3G | UMTS/WCDMA-based cellular connectivity |
| 4G | LTE-based broadband connectivity |
| 5G | NR-based cellular connectivity |

The available technologies depend on:

* Device modem capabilities.
* Carrier support.
* SIM provisioning.
* Local network coverage.
* Frequency band compatibility.
* Network operator deployment.

Older network technologies may be unavailable in some regions because operators have shut down or are retiring them.

### 🖆 Understand Mobile Data Indicators

Common status bar indicators include:

* G.
* E.
* 3G.
* H or H+.
* 4G.
* LTE.
* LTE+.
* 5G.

These indicators represent the connected or available cellular technology according to the device and carrier.

The presence of a 4G or 5G indicator does not guarantee successful internet connectivity.

### 🖆 Understand APN

Access Point Name (APN) identifies the packet data network that a mobile device uses to connect through a carrier.

An APN profile may contain:

* Name.
* APN.
* Proxy.
* Port.
* Username.
* Password.
* Server.
* MMSC.
* MMS proxy.
* MMS port.
* MCC.
* MNC.
* Authentication type.
* APN type.
* APN protocol.
* Roaming protocol.
* Bearer.
* MVNO type and value.

Incorrect APN settings can prevent mobile data from working even when the SIM is registered successfully.

# 🗁 Identify the Mobile Data Problem

### 🖆 Collect Basic Device Information

Record:

* Device manufacturer.
* Device model.
* Android version.
* Build number.
* SIM operator.
* SIM slot.
* SIM or eSIM status.
* Network mode.
* Current network indicator.
* Signal strength.
* APN configuration.
* Whether calls work.
* Whether SMS works.
* Whether mobile data works in another device.
* Whether the problem started after an update or configuration change.

### 🖆 Determine the Scope

Check whether:

* Only one Android device is affected.
* Multiple devices using the same carrier are affected.
* Only one SIM is affected.
* All SIM cards are affected.
* The problem occurs in one location.
* The problem occurs everywhere.
* The problem affects all applications or only specific applications.

### 🖆 Test Another Location

Move to an area with known cellular coverage.

Check whether mobile data works there.

If connectivity improves, investigate:

* Weak signal.
* Indoor coverage.
* Network congestion.
* Local tower problems.
* Carrier coverage limitations.

### 🖆 Test the SIM in Another Device

If possible, insert the affected SIM into another compatible device.

Interpret the result:

| Test result | Possible cause |
|---|---|
| SIM works in another device | Original Android device or configuration |
| SIM fails in another device | SIM, carrier account, or network problem |
| Another SIM works in the affected device | Original SIM or carrier provisioning |
| All SIMs fail in the affected device | Device configuration, modem, or hardware |
| Data works in some locations only | Coverage or network congestion |

Ensure the test device supports the carrier's network bands and services.

# 🗁 Basic Mobile Data Troubleshooting

### 🖆 Verify Mobile Data Is Enabled

Open:

**Settings > Network & Internet > SIMs**

On some devices:

**Settings > Connections > SIM manager > Mobile data**

Confirm:

* The correct SIM is selected for mobile data.
* Mobile data is enabled.
* The SIM is active.
* The device is not configured to use another SIM for data.

Dual-SIM devices may provide separate settings for calls, SMS, and mobile data.

### 🖆 Check Airplane Mode

1. Open Quick Settings.
2. Enable Airplane mode.
3. Wait several seconds.
4. Disable Airplane mode.
5. Wait for cellular registration.
6. Enable mobile data.
7. Test internet access.

This can recover temporary radio or registration problems.

### 🖆 Restart the Android Device

1. Save important work.
2. Restart the device.
3. Wait for Android to finish startup.
4. Allow the modem to register on the cellular network.
5. Enable mobile data.
6. Test connectivity.

### 🖆 Check the Default Data SIM

On dual-SIM devices, mobile data may be assigned to the wrong SIM.

Open SIM settings and verify the default mobile data SIM.

If necessary, select the intended SIM and test again.

### 🖆 Check Data Usage Limits

Open:

**Settings > Network & Internet > SIMs > App data usage**

The exact path varies by manufacturer.

Review:

* Data warning.
* Data limit.
* Billing cycle.
* Mobile data usage.
* Background data restrictions.

If a data limit has been reached, Android may restrict mobile data depending on device configuration.

### 🖆 Check Data Saver

Open:

**Settings > Network & Internet > Data Saver**

Data Saver can restrict background data usage for applications.

Temporarily disable it for diagnosis if appropriate.

Data Saver generally does not prevent every foreground connection, so investigate other causes if all internet access fails.

# 🗁 Troubleshoot SIM and Network Registration

### 🖆 Check SIM Detection

Open:

**Settings > Network & Internet > SIMs**

Confirm that Android detects the SIM.

Possible states include:

* SIM ready.
* No SIM.
* SIM disabled.
* SIM locked.
* Emergency calls only.

If the SIM is not detected:

1. Power off the device.
2. Remove the SIM tray if applicable.
3. Inspect the SIM and tray.
4. Reinsert the SIM correctly.
5. Restart the device.
6. Check whether the SIM is detected.

For eSIM devices, verify that the relevant eSIM profile is installed and enabled.

### 🖆 Check SIM PIN and PUK Status

A SIM may require a PIN after restarting.

If the PIN is entered incorrectly multiple times, the SIM may become PUK-locked.

Use the correct PUK provided by the carrier.

Do not guess PIN or PUK values.

### 🖆 Check Network Registration

Open:

**Settings > Network & Internet > SIMs > Network**

On some devices:

**Settings > Connections > Mobile networks > Network operators**

Check whether the device is registered on the expected carrier.

If automatic selection fails, search for available networks and select the correct operator when permitted.

Manual network selection may not be supported by every carrier or device.

### 🖆 Check Network Operator Availability

If the device displays No Service or Emergency Calls Only, investigate:

* Cellular coverage.
* SIM activation.
* Carrier account status.
* Network outage.
* Roaming restrictions.
* Device compatibility.
* SIM provisioning.

A mobile data configuration change cannot fix a SIM that is not registered on the carrier network.

### 🖆 Check Carrier Account Status

Verify with the carrier that:

* The SIM is active.
* The subscription is valid.
* The data package is active.
* The account has not been suspended.
* Data service is provisioned.
* No data restrictions are applied.
* The SIM is permitted to use the required network technology.

For prepaid services, check the available data balance and package validity.

# 🗁 Troubleshoot APN Configuration

### 🖆 Open APN Settings

A typical path is:

**Settings > Network & Internet > SIMs > Access Point Names**

On some devices:

**Settings > Connections > Mobile networks > Access Point Names**

Select the SIM whose mobile data connection is failing.

### 🖆 Verify the APN Profile

Compare the configured APN with the carrier's official APN settings.

Check:

* APN name.
* APN value.
* MCC.
* MNC.
* APN type.
* Authentication type.
* APN protocol.
* Roaming protocol.
* Carrier-specific requirements.

Do not copy APN values from unrelated operators or outdated online instructions.

### 🖆 Create a New APN Profile

If the carrier provides manual configuration:

1. Open APN settings.
2. Select Add or New APN.
3. Enter the carrier-provided values.
4. Save the profile.
5. Select the newly created APN.
6. Toggle mobile data.
7. Test internet access.

Leave fields blank when the carrier does not specify a value.

### 🖆 Check APN Type

The APN type determines the services associated with a profile.

Common values include:

| APN type | Purpose |
|---|---|
| `default` | General internet connectivity |
| `mms` | Multimedia messaging |
| `supl` | Assisted GPS services |
| `dun` | Dial-up networking or tethering, where supported |
| `ims` | IP Multimedia Subsystem services |

Carrier-specific APN types may also exist.

Do not modify IMS or other carrier-managed profiles unless instructed by the operator.

### 🖆 Check APN Protocol

Common APN protocol settings include:

* IPv4.
* IPv6.
* IPv4/IPv6.

The correct setting depends on carrier support.

An incompatible protocol configuration may prevent a data session from working correctly.

### 🖆 Reset APN Settings

Many Android devices provide a reset option inside APN settings.

Typical procedure:

1. Open Access Point Names.
2. Open the menu.
3. Select Reset to default.
4. Wait for the carrier's default APN profiles to return.
5. Select the appropriate profile.
6. Toggle mobile data.
7. Test connectivity.

This is generally preferable to manually entering guessed APN values.

# 🗁 Troubleshoot Mobile Network Mode

### 🖆 Check Preferred Network Type

Open:

**Settings > Network & Internet > SIMs > Preferred network type**

Depending on the device, options may include:

* 2G.
* 3G.
* 4G/LTE.
* 5G.
* 5G/LTE/3G/2G automatic.

Select a mode supported by the device and carrier.

For normal operation, use the carrier-recommended automatic network selection.

### 🖆 Test LTE or 4G Connectivity

If mobile data does not work on 5G:

1. Open preferred network settings.
2. Select an available LTE/4G-compatible mode.
3. Wait for network registration.
4. Test mobile data.

If LTE works but 5G does not, investigate:

* 5G coverage.
* Device band support.
* SIM provisioning.
* Carrier 5G activation.
* Network configuration.

### 🖆 Check VoLTE Support

Voice over LTE (VoLTE) enables voice calls over an LTE network.

If calls or mobile data behave differently when a call is active, check:

* VoLTE support.
* Carrier provisioning.
* Device compatibility.
* SIM configuration.
* Preferred network mode.

The availability and settings of VoLTE depend on the carrier and device.

### 🖆 Check 5G Compatibility

Verify:

* Device supports the carrier's 5G bands.
* Carrier supports the device model.
* SIM or eSIM is provisioned for 5G.
* 5G coverage is available.
* 5G service is enabled on the account.

A 5G-capable device does not automatically guarantee 5G service.

# 🗁 Troubleshoot Data Roaming

### 🖆 Understand Data Roaming

Data roaming allows a device to access mobile data through another operator's network when outside its home network.

Roaming may require:

* Carrier authorization.
* An active roaming package.
* Supported partner networks.
* Correct APN configuration.
* Data roaming enabled on Android.

### 🖆 Check Data Roaming Settings

Open:

**Settings > Network & Internet > SIMs > Roaming**

Enable data roaming only when the carrier plan permits it.

### 🖆 Check Roaming Availability

If roaming is enabled but data does not work, verify:

* The carrier permits roaming.
* A roaming agreement exists.
* The destination network is supported.
* The SIM is registered on a partner network.
* The roaming data package is active.
* The device supports the partner network's frequency bands.

# 🗁 Troubleshoot Mobile Data but No Internet

### 🖆 Confirm Cellular Registration

Check that the device has registered on the mobile network.

Review:

* Signal indicator.
* Carrier name.
* Network type.
* SIM status.

A visible signal indicator does not necessarily mean packet data is available.

### 🖆 Check the Assigned IP Address

With USB debugging enabled, run:

```bash
adb shell ip addr
```

Inspect available network interfaces.

The cellular data interface is commonly named `rmnet_data0`, `ccmni0`, or another manufacturer-specific name.

Names vary across devices.

A valid cellular IP configuration should be assigned when a data session is established.

### 🖆 Inspect the Routing Table

Run:

```bash
adb shell ip route
```

Inspect the active default route.

Android may use policy-based routing and multiple routing tables, so the main routing table alone may not show every network path.

### 🖆 Test Public IP Connectivity

Run:

```bash
adb shell ping -c 4 1.1.1.1
```

If public IP connectivity fails, investigate:

* Carrier packet data session.
* APN.
* Routing.
* Carrier restrictions.
* Firewall or VPN configuration.
* Upstream carrier network.

Some mobile networks block or limit ICMP. Use another connectivity test before concluding that the data connection is unavailable.

### 🖆 Test DNS Resolution

Run:

```bash
adb shell ping -c 4 example.com
```

If public IP connectivity works but domain names fail, investigate DNS configuration.

### 🖆 Check Private DNS

Open:

**Settings > Network & Internet > Private DNS**

Check whether a custom provider hostname is configured.

An unavailable or incorrectly configured Private DNS provider can prevent domain resolution.

For diagnosis, compare behavior with Automatic mode where appropriate.

Restore the intended setting after testing.

### 🖆 Check VPN and Proxy Settings

VPN applications may change:

* Default routing.
* DNS servers.
* Per-application routing.
* Firewall behavior.
* Always-on VPN policies.

Temporarily disconnect the VPN for diagnosis when permitted.

Also check whether a proxy is configured for applications or network traffic.

# 🗁 Check Application-Specific Mobile Data Problems

### 🖆 Verify Application Data Permissions

If mobile data works in some applications but not others, check application-specific network restrictions.

Open:

**Settings > Apps > Select application > Mobile data & Wi-Fi**

Depending on the device, review:

* Background data.
* Unrestricted data usage.
* Data Saver restrictions.

### 🖆 Check Data Saver Restrictions

Data Saver may prevent applications from using background mobile data.

Allow unrestricted data access for applications that require it.

### 🖆 Check Application Updates

An application may have a separate network problem.

Check:

* Application version.
* Application permissions.
* VPN configuration.
* Proxy settings.
* Server availability.
* Application-specific network restrictions.

Test another browser or application to determine whether the problem is system-wide.

### 🖆 Clear Application Cache

If only one application fails:

1. Open Settings.
2. Select Apps.
3. Select the affected application.
4. Open Storage.
5. Select Clear cache.
6. Restart the application.
7. Test mobile data.

Avoid clearing application data unless necessary because it may remove local settings or stored information.

# 🗁 Diagnose Mobile Data Using ADB

### 🖆 Verify ADB Connection

Run:

```bash
adb version
```

Connect the Android device through USB debugging.

Check:

```bash
adb devices
```

Authorize the debugging computer on the device.

### 🖆 Inspect Telephony Information

Run:

```bash
adb shell dumpsys telephony.registry
```

Depending on Android version and permissions, this may expose:

* Service state.
* Signal information.
* Network registration state.
* Data connection state.
* Data activity.
* Radio technology information.

Some fields may be unavailable or restricted.

### 🖆 Inspect Connectivity Service

Run:

```bash
adb shell dumpsys connectivity
```

Review:

* Active networks.
* Network capabilities.
* Link properties.
* DNS servers.
* Routing information.
* Network validation status.

### 🖆 Inspect Mobile Network Interfaces

Run:

```bash
adb shell ip link
```

Inspect addresses:

```bash
adb shell ip addr
```

Inspect routes:

```bash
adb shell ip route
```

Identify the cellular data interface using the actual device output.

### 🖆 Inspect Data Usage

Run:

```bash
adb shell dumpsys netstats
```

This provides network statistics and traffic accounting information.

The output may contain extensive historical and interface-specific information.

### 🖆 Inspect APN Configuration

APN details may be restricted by Android permissions and manufacturer implementation.

Try:

```bash
adb shell dumpsys telephony.registry
```

For APN management, Android Settings is generally the most reliable user-facing interface.

Do not assume that a particular content provider or database path is accessible on production devices.

### 🖆 Capture Mobile Network Logs

Clear existing logs:

```bash
adb logcat -c
```

Reproduce the mobile data problem.

Capture logs:

```bash
adb logcat -d -v threadtime > android-mobile-data-log.txt
```

Search for relevant messages:

```bash
grep -i -E "Telephony|DataNetwork|DataConnection|DcTracker|ConnectivityService|NetworkMonitor|APN" android-mobile-data-log.txt
```

Exact component names vary by Android release and manufacturer.

### 🖆 Generate an Android Bug Report

Run:

```bash
adb bugreport android-mobile-data-bugreport.zip
```

A bug report may contain:

* Telephony diagnostics.
* Network state.
* Radio information.
* Connectivity events.
* System logs.
* Application and device information.

Store diagnostic reports securely and remove sensitive information before sharing them.

# 🗁 Troubleshoot Mobile Data After Android Updates

### 🖆 Identify Update-Related Problems

Mobile data issues may begin after:

* Android version upgrades.
* Security updates.
* Baseband or modem firmware updates.
* Carrier configuration updates.
* SIM replacement.
* APN changes.

Record the update date and build number.

### 🖆 Check Carrier Configuration

Carrier configuration controls network-specific behavior.

It may affect:

* APN selection.
* Network registration.
* VoLTE.
* 5G.
* Roaming.
* Data services.

Check for supported system updates and carrier-provided configuration updates.

### 🖆 Check Manufacturer Support

Review official support information for:

* Known modem problems.
* Network compatibility issues.
* Carrier-specific firmware updates.
* Device-specific mobile data defects.

Do not install unofficial modem firmware or attempt unsupported baseband modifications as a routine troubleshooting measure.

# 🗁 Reset Android Network Settings

### 🖆 Understand Network Reset

Android provides a network reset function on many devices.

It may reset:

* Saved Wi-Fi networks.
* Bluetooth pairings.
* Mobile network preferences.
* Other network settings.

The exact behavior varies by manufacturer and Android version.

### 🖆 Perform a Network Reset

A typical path is:

**Settings > System > Reset options > Reset Wi-Fi, mobile & Bluetooth**

On some devices:

**Settings > General management > Reset > Reset network settings**

Confirm the operation.

### 🖆 Reconfigure Mobile Data

After resetting:

1. Verify the correct SIM is enabled.
2. Select the intended default data SIM.
3. Enable mobile data.
4. Confirm the preferred network type.
5. Check APN settings.
6. Restore approved roaming settings.
7. Reconfigure VPN and Private DNS if necessary.
8. Test internet connectivity.

# 🗁 Investigate SIM and Hardware Problems

### 🖆 Inspect the SIM Card

Check for:

* Physical damage.
* Scratches or corrosion.
* Incorrect placement.
* Damaged SIM tray.
* Loose SIM contacts.

If the SIM is damaged, request a replacement from the carrier.

### 🖆 Inspect the SIM Slot

If multiple known-working SIM cards fail in one slot, investigate:

* SIM reader contacts.
* SIM tray alignment.
* Board-level connectivity.
* Device firmware.
* Modem functionality.

### 🖆 Investigate Modem or Baseband Problems

Possible symptoms include:

* Unknown baseband version.
* SIM not detected.
* Persistent No Service.
* Cellular radio repeatedly restarting.
* Network registration failure across multiple carriers.
* Mobile data failing despite valid SIM provisioning.

Check:

**Settings > About phone > Software information**

Review baseband version where available.

If the baseband information is missing or the modem is not functioning, escalate to the manufacturer or an authorized repair service.

### 🖆 Check Antenna and Radio Hardware

Possible hardware causes include:

* Damaged cellular antenna.
* Loose antenna connector.
* Liquid damage.
* Physical impact.
* Modem failure.
* Mainboard damage.

Hardware inspection may be required when software and carrier checks do not identify the problem.

# 🗁 When to Escalate

Escalate the issue when:

* The SIM is not detected.
* The device cannot register on any supported network.
* Multiple known-working SIM cards fail.
* Mobile data fails in multiple locations.
* APN settings are correct but no data session is established.
* The carrier confirms that the account and network are operational.
* The modem or baseband appears unavailable.
* The device repeatedly loses cellular service.
* Network reset does not resolve the problem.
* Hardware damage is suspected.

Provide:

* Device manufacturer and model.
* Android version and build number.
* SIM operator.
* SIM or eSIM status.
* Network registration state.
* Signal strength.
* Network technology.
* APN profile details.
* Whether calls and SMS work.
* Whether the SIM works in another device.
* Whether another SIM works in the affected device.
* ADB diagnostic output.
* Relevant Logcat messages.
* Bug report, if appropriate.
* Troubleshooting steps already performed.

Do not share SIM PINs, PUKs, account passwords, or other sensitive credentials in support reports.

# 🗁 Android Mobile Data Troubleshooting Workflow

```mermaid
flowchart TD
    A["Android mobile data not working"] --> B["Collect device, SIM, and carrier information"]
    B --> C{"Is the SIM detected?"}
    C -->|No| D["Inspect SIM, tray, or eSIM profile"]
    C -->|Yes| E{"Is the device registered on a mobile network?"}
    E -->|No| F["Check coverage, SIM activation, and carrier registration"]
    E -->|Yes| G{"Is mobile data enabled on the correct SIM?"}
    G -->|No| H["Select the correct data SIM and enable mobile data"]
    G -->|Yes| I{"Is a data session established?"}
    I -->|No| J["Verify APN, carrier provisioning, and network mode"]
    I -->|Yes| K["Inspect IP address, routing, and DNS"]
    K --> L{"Can public internet access be reached?"}
    L -->|No| M["Investigate carrier network, routing, VPN, and firewall"]
    L -->|Yes| N{"Do all applications work?"}
    N -->|No| O["Check application permissions and data restrictions"]
    N -->|Yes| P["Document the successful resolution"]
    D --> Q["Collect diagnostics and escalate if unresolved"]
    F --> Q
    H --> Q
    J --> Q
    M --> Q
    O --> Q
```

# 🗁 Best Practices

* Keep Android and carrier-supported firmware updated.
* Use carrier-provided APN settings.
* Verify the correct default data SIM.
* Check data package validity and balance.
* Use automatic network selection unless manual selection is required.
* Keep preferred network mode compatible with the carrier.
* Review data usage limits and Data Saver settings.
* Check Private DNS and VPN configuration.
* Test SIM cards in compatible devices when diagnosing faults.
* Compare connectivity in multiple locations.
* Avoid modifying carrier-managed APN profiles unnecessarily.
* Use ADB for advanced telephony and connectivity diagnostics.
* Preserve logs before resetting network settings.
* Document recurring mobile data problems.

# 🗁 Common Mistakes

| Mistake | Why it is a problem |
|---|---|
| Assuming signal bars guarantee internet access | Signal strength does not confirm a working data session |
| Using an APN from another carrier | APN configuration is operator-specific |
| Selecting an unsupported network mode | The device may fail to register or establish data service |
| Ignoring the default data SIM | Dual-SIM devices may use the wrong subscription |
| Enabling roaming without checking the carrier plan | Roaming service may be restricted or unavailable |
| Resetting the device before checking APN settings | Removes useful configuration without identifying the cause |
| Assuming calls working means mobile data must work | Voice and packet data services can fail independently |
| Ignoring carrier provisioning | The account or SIM may not be authorized for data |
| Disabling VPN or security controls permanently | Removes protections without establishing the root cause |
| Sharing unrestricted diagnostic logs | Logs may contain sensitive device and network information |
| Installing unofficial modem firmware | Can introduce serious device and connectivity problems |
| Assuming every failed ping indicates no internet | Cellular networks may restrict ICMP traffic |

# 🗁 Troubleshooting Checklist

* [ ] Record device manufacturer and model.
* [ ] Record Android version and build number.
* [ ] Identify the SIM operator.
* [ ] Confirm SIM or eSIM detection.
* [ ] Check whether the SIM is active.
* [ ] Verify mobile data is enabled.
* [ ] Verify the correct default data SIM.
* [ ] Check Airplane mode.
* [ ] Check signal strength and network registration.
* [ ] Verify the preferred network type.
* [ ] Check data package validity and balance.
* [ ] Review data usage limits.
* [ ] Check Data Saver restrictions.
* [ ] Test another location.
* [ ] Test the SIM in another compatible device.
* [ ] Test another SIM in the affected device.
* [ ] Verify carrier provisioning.
* [ ] Inspect APN configuration.
* [ ] Reset APN settings if necessary.
* [ ] Check data roaming settings where applicable.
* [ ] Inspect assigned IP addresses.
* [ ] Inspect routing configuration.
* [ ] Test public IP connectivity.
* [ ] Check DNS resolution.
* [ ] Review VPN and Private DNS settings.
* [ ] Capture ADB telephony diagnostics.
* [ ] Review relevant Logcat messages.
* [ ] Reset network settings if necessary.
* [ ] Verify mobile data after troubleshooting.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Android mobile data failures can originate from the SIM, cellular radio, network registration, carrier provisioning, APN configuration, data session establishment, routing, or DNS.

Begin by confirming SIM detection and mobile network registration. Then verify the default data SIM, mobile data status, network mode, and APN configuration.

Use ADB commands such as `dumpsys telephony.registry`, `dumpsys connectivity`, `ip addr`, `ip route`, and `logcat` for advanced diagnostics.

Compare the affected SIM and device with known-working alternatives to isolate the problem. Apply targeted corrections and document the final resolution.

# iOS Mobile Data Not Working

Mobile data problems on iPhones and iPads can prevent users from accessing the internet when they are away from Wi-Fi networks.

The issue may originate from cellular coverage, SIM or eSIM configuration, carrier provisioning, APN settings, network selection, roaming restrictions, device configuration, or carrier infrastructure.

Common mobile data problems include:

* Mobile data cannot be enabled.
* Cellular signal is unavailable.
* Device displays No Service or Searching.
* LTE, 4G, or 5G appears, but internet access does not work.
* Mobile data disconnects frequently.
* Internet works on Wi-Fi but not on cellular data.
* Some applications cannot use mobile data.
* Mobile data works locally but fails while roaming.
* Cellular data stops working after an iOS update.
* Data connectivity fails after changing a SIM or eSIM.

This guide explains how to diagnose and resolve mobile data connectivity problems on iPhones and iPads.

# 🗁 Common Symptoms

Typical symptoms include:

* No cellular signal bars.
* No Service or SOS Only appears.
* Searching remains visible for an extended period.
* LTE, 4G, or 5G does not appear.
* Cellular data is enabled, but websites cannot load.
* Calls and SMS work, but mobile internet does not.
* Mobile internet works intermittently.
* Only selected applications cannot access cellular data.
* Data roaming does not work outside the home network.
* The device cannot activate a newly installed SIM or eSIM.

# 🗁 Understand iOS Mobile Data Connectivity

Mobile data requires several components to work together.

```mermaid
flowchart TD
    A["iPhone or iPad"] --> B["SIM or eSIM"]
    B --> C["Carrier Authentication"]
    C --> D["Cellular Network Registration"]
    D --> E["Mobile Data Session"]
    E --> F["Carrier APN and IP Configuration"]
    F --> G["Carrier Network"]
    G --> H["Internet Connectivity"]
    H --> I["Applications and Websites"]
```

A failure at any stage may interrupt mobile data.

For example:

* SIM authentication failure prevents network registration.
* Weak coverage may prevent a stable cellular connection.
* Incorrect carrier provisioning may prevent data sessions.
* Incorrect APN configuration may prevent internet access.
* Carrier outages may affect multiple devices.
* Application-specific restrictions may block cellular access for individual applications.

# 🗁 Initial Diagnosis

Before changing network settings, identify the scope of the problem.

### 🖆 Collect Diagnostic Information

Record:

* iPhone or iPad model.
* Installed iOS or iPadOS version.
* Mobile network operator.
* SIM or eSIM configuration.
* Cellular signal strength.
* Current network technology.
* Whether voice calls work.
* Whether SMS works.
* Whether mobile data works on other devices using the same carrier.
* Whether Wi-Fi internet access works.
* Whether the problem occurs in one location or multiple locations.
* Whether data roaming is required.
* Whether the issue started after a software or carrier setting change.

### 🖆 Identify the Failure Pattern

| Symptom | Possible Cause |
|---|---|
| No Service | Coverage, SIM, carrier registration, or hardware issue |
| SOS Only | Normal carrier registration unavailable |
| Signal available but no internet | Data provisioning, APN, or carrier issue |
| Calls work but data does not | Mobile data configuration or carrier data service |
| Only one application fails | Application cellular permission |
| Data fails in one location | Poor coverage or local network outage |
| Data fails while roaming | Roaming restrictions or partner network issue |
| Data stopped after SIM replacement | SIM or eSIM activation problem |

# 🗁 Verify Mobile Data Is Enabled

Start by checking the device's cellular data configuration.

### 🖆 Enable Cellular Data

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**, depending on iOS version and region.
3. Locate **Cellular Data**.
4. Enable the switch.
5. Wait for the cellular connection to initialize.
6. Test internet access using Safari.

If the device has multiple SIMs, verify that the correct line is selected for cellular data.

### 🖆 Check the Active Data Line

On devices with Dual SIM:

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Open **Cellular Data**.
4. Select the intended SIM or eSIM line.
5. Confirm that the selected line is active.

Selecting the wrong line can cause mobile data to fail even when another SIM has a working connection.

# 🗁 Check Airplane Mode

Airplane Mode disables cellular connectivity and may interrupt network registration.

### 🖆 Disable Airplane Mode

1. Open Control Center.
2. Locate Airplane Mode.
3. Disable it if enabled.
4. Wait for the cellular network to reconnect.
5. Check the signal indicator.

Alternatively, open **Settings** and verify that Airplane Mode is disabled.

### 🖆 Refresh Cellular Registration

If the device has lost network registration:

1. Enable Airplane Mode.
2. Wait approximately 15 seconds.
3. Disable Airplane Mode.
4. Allow the device to reconnect.
5. Test mobile data.

This can refresh the cellular connection without resetting the device's network configuration.

# 🗁 Check Cellular Signal and Coverage

Mobile data depends on the availability and quality of the carrier's radio network.

### 🖆 Identify Coverage Problems

Common indicators include:

* Weak or fluctuating signal bars.
* No Service or Searching.
* Connectivity changes between buildings and outdoor locations.
* Mobile data works in some areas but not others.
* Calls and data disconnect in locations with poor reception.

### 🖆 Recommended Actions

1. Move to an area with better cellular reception.
2. Move closer to a window or open space.
3. Test connectivity outdoors.
4. Check whether nearby users of the same carrier experience similar problems.
5. Verify the carrier's coverage information.
6. Contact the carrier if the issue persists.

Signal bars are only an approximate indication of radio conditions. They do not guarantee usable internet connectivity.

# 🗁 Check SIM Card Configuration

A physical SIM or eSIM must be active and correctly provisioned by the carrier.

### 🖆 Check Physical SIM

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Verify that the SIM line appears.
4. Check whether the line is enabled.
5. Inspect any SIM-related error message.

If a physical SIM is suspected:

1. Power off the device.
2. Remove the SIM using the appropriate SIM eject tool.
3. Check the SIM for visible damage.
4. Reinsert it correctly.
5. Restart the device.
6. Check network registration.

Handle the SIM carefully and avoid damaging the tray or connector.

### 🖆 Test the SIM in Another Compatible Device

When permitted by the carrier:

1. Test the SIM in another compatible unlocked device.
2. Check whether cellular registration works.
3. Test voice and mobile data.
4. Compare the results.

Interpretation:

| Test Result | Likely Investigation |
|---|---|
| SIM fails in multiple devices | SIM or carrier provisioning |
| SIM works in another device | Original iPhone configuration or hardware |
| Another SIM works in the iPhone | Original SIM or carrier account |
| No SIM works in the iPhone | Device configuration or hardware |

Some SIMs are restricted by carrier, device compatibility, or account configuration.

### 🖆 Check eSIM Configuration

For an eSIM:

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Review the available cellular plans.
4. Confirm that the intended eSIM line is enabled.
5. Check for activation or provisioning errors.

Do not delete an eSIM profile as an initial troubleshooting step. Reinstallation may require a new activation process or carrier assistance.

# 🗁 Check Carrier Settings Updates

Carrier settings contain configuration information required for cellular connectivity.

An outdated carrier configuration may cause compatibility or network-related problems.

### 🖆 Check for Carrier Settings Updates

1. Connect the device to Wi-Fi.
2. Open **Settings**.
3. Select **General**.
4. Open **About**.
5. Wait briefly for an update notification.
6. Install a carrier settings update if prompted.

The device may not display a notification when no update is available.

### 🖆 Verify Carrier Information

The About screen may display:

* Carrier name.
* Carrier settings version.
* Network information.
* SIM details.

Record the carrier settings version when reporting persistent connectivity problems.

# 🗁 Check Cellular Network Selection

The device may fail to register with an appropriate carrier network.

### 🖆 Verify Automatic Network Selection

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Select the relevant SIM line.
4. Open **Network Selection**.
5. Enable **Automatic** when available.

Automatic selection allows the device to choose an appropriate available network according to carrier configuration.

Manual network selection should generally be used only when directed by the carrier or network administrator.

# 🗁 Check Voice and Data Network Mode

The selected cellular network mode may affect compatibility and connectivity.

### 🖆 Review Voice and Data Settings

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Select the relevant SIM line.
4. Open **Voice & Data**.
5. Review the available network options.

Depending on device and carrier support, options may include:

* 5G Auto.
* 5G On.
* LTE.
* 4G or other supported network modes.

The exact options vary by device, region, and carrier.

### 🖆 Test an Alternative Supported Mode

If mobile data is unreliable:

1. Record the current network mode.
2. Select another supported mode temporarily.
3. Wait for network registration.
4. Test internet access.
5. Restore the preferred setting if there is no improvement.

For example, testing LTE may help determine whether a problem is specific to 5G coverage or network compatibility.

Do not assume that every device or carrier supports every network mode.

# 🗁 Check Data Roaming

When using a cellular network outside the home carrier's coverage area, data roaming may be required.

### 🖆 Enable Data Roaming

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Select the relevant SIM line.
4. Locate **Data Roaming**.
5. Enable it when permitted by the carrier plan.
6. Test internet access.

### 🖆 Check Roaming Restrictions

Before troubleshooting further, verify:

* International roaming is enabled on the account.
* The carrier supports roaming in the destination country.
* The selected partner network is supported.
* The mobile plan includes data roaming.
* The account has not exceeded its roaming allowance.

Roaming may involve additional charges depending on the mobile plan.

# 🗁 Check Cellular Data Permissions

iOS allows users to control which applications can access mobile data.

An application may fail to connect even when cellular internet works normally.

### 🖆 Review Application Permissions

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Scroll through the application list.
4. Locate the affected application.
5. Enable its cellular data permission.

### 🖆 Identify Application-Specific Problems

| Observation | Possible Cause |
|---|---|
| All applications fail | Cellular connection or carrier issue |
| One application fails | Application permission or application defect |
| Browser works but another app fails | Application-specific configuration |
| Application works on Wi-Fi only | Cellular data permission or application policy |

After changing permissions, close and reopen the affected application and test again.

# 🗁 Check Low Data Mode

Low Data Mode reduces selected background network activities.

It is not normally responsible for complete cellular connectivity failure, but it may affect synchronization and application behavior.

### 🖆 Review Low Data Mode

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Select the active SIM line.
4. Open **Data Mode**.
5. Review the selected option.

Depending on the carrier and network technology, available options may include:

* Allow More Data on 5G.
* Standard.
* Low Data Mode.

For troubleshooting, temporarily test the Standard mode when background data restrictions may be involved.

# 🗁 Check APN Configuration

Access Point Name (APN) settings define how the device connects to the carrier's mobile data network.

Incorrect APN settings may prevent internet access even when cellular signal is available.

### 🖆 Review APN Settings

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Select the relevant SIM line.
4. Locate **Cellular Data Network**, if available.
5. Review the APN configuration.

The availability of manual APN settings depends on the carrier and device configuration.

### 🖆 Correct APN Configuration

If the carrier allows manual configuration:

1. Obtain the correct APN values from the mobile operator.
2. Enter the approved APN information.
3. Verify any required username or password.
4. Save the configuration if required.
5. Restart cellular connectivity.
6. Test internet access.

Do not guess APN values. Incorrect settings may prevent data connectivity.

Some carriers configure APN settings automatically and do not expose editable fields.

# 🗁 Check VPN and Network Filtering

VPN applications, security software, and configuration profiles may interfere with cellular internet access.

### 🖆 Temporarily Test Without VPN

1. Open **Settings**.
2. Locate **VPN** or the relevant VPN configuration.
3. Disconnect the VPN.
4. Test internet access using cellular data.
5. Reconnect the VPN after testing if required.

### 🖆 Review Device Management Profiles

1. Open **Settings**.
2. Select **General**.
3. Open **VPN & Device Management**.
4. Review installed profiles.
5. Identify VPN, DNS, proxy, and network-filtering configurations.

Do not remove organization-managed profiles without authorization.

# 🗁 Check Cellular Data Limits and Carrier Account

Mobile data may stop working when the carrier account has restrictions or the available data allowance is exhausted.

### 🖆 Review Carrier Account Status

Check the carrier's official application, customer portal, or support channel for:

* Active mobile data package.
* Remaining data allowance.
* Package expiration.
* Account balance.
* Service activation status.
* Data usage restrictions.
* Fair usage policy restrictions.
* Roaming eligibility.
* Account suspension or provisioning problems.

### 🖆 Compare Device and Carrier Usage

iOS displays cellular data usage information, but its statistics may not match the carrier's billing cycle exactly.

To review usage:

1. Open **Settings**.
2. Select **Cellular** or **Mobile Service**.
3. Review Current Period usage.
4. Inspect individual application consumption.
5. Compare the information with the carrier's usage records.

Reset cellular usage statistics when starting a new monitoring period if required.

# 🗁 Check Personal Hotspot

If Personal Hotspot does not work, distinguish between a mobile data failure and a hotspot configuration problem.

### 🖆 Review Personal Hotspot

1. Open **Settings**.
2. Select **Personal Hotspot**.
3. Enable **Allow Others to Join**.
4. Review the Wi-Fi password.
5. Connect another compatible device.
6. Test internet access.

The carrier plan must support Personal Hotspot.

If the iPhone itself cannot access mobile data, investigate cellular connectivity before troubleshooting hotspot sharing.

# 🗁 Restart the iPhone or iPad

Temporary system processes or cellular registration problems may interrupt mobile data.

### 🖆 Restart Procedure

1. Restart the device normally.
2. Wait for iOS to complete startup.
3. Allow cellular registration to finish.
4. Verify the signal indicator.
5. Enable Cellular Data.
6. Test internet access.

A restart does not normally erase personal information or remove an active SIM profile.

# 🗁 Update iOS

An outdated iOS version may contain cellular connectivity defects or compatibility problems.

### 🖆 Check for Updates

1. Connect to a reliable Wi-Fi network.
2. Open **Settings**.
3. Select **General**.
4. Open **Software Update**.
5. Check for available updates.
6. Back up important information.
7. Install an appropriate update.

After updating:

1. Check for carrier settings updates.
2. Verify the active SIM.
3. Confirm Cellular Data is enabled.
4. Test mobile connectivity.

# 🗁 Reset Network Settings

If mobile data continues to fail after basic troubleshooting, resetting network settings may resolve corrupted or inconsistent network configuration.

### 🖆 Reset Procedure

1. Open **Settings**.
2. Select **General**.
3. Open **Transfer or Reset iPhone**.
4. Select **Reset**.
5. Choose **Reset Network Settings**.
6. Authenticate if requested.
7. Confirm the operation.
8. Wait for the device to restart if required.
9. Reconnect to required networks.
10. Test mobile data again.

This operation resets network-related configuration, including:

* Saved Wi-Fi networks and passwords.
* Cellular network settings.
* VPN configurations that are not managed through configuration profiles.
* Previously used network settings.

It does not normally erase personal photos, applications, or documents.

Ensure required Wi-Fi credentials and VPN configuration information are available before resetting.

# 🗁 Advanced Troubleshooting

### 🖆 Compare Multiple Locations

Test mobile data in more than one location.

| Result | Interpretation |
|---|---|
| Data works in another location | Local coverage or carrier infrastructure issue |
| Data fails everywhere | SIM, account, configuration, or device issue |
| Other users on the same carrier also fail | Carrier outage or network problem |
| Other carriers work normally | Original carrier or SIM issue |

### 🖆 Test Another Compatible SIM

If permitted by the carrier:

1. Use another known-working compatible SIM.
2. Confirm that the SIM is active.
3. Insert it into the affected device.
4. Check network registration.
5. Test mobile data.

Interpretation:

| Result | Possible Cause |
|---|---|
| Another SIM works | Original SIM or account provisioning |
| Another SIM also fails | Device configuration or hardware |
| Original SIM works elsewhere | Original device configuration or hardware |
| Both SIMs fail across multiple devices | Carrier or regional network issue |

For eSIM devices, coordinate testing with the carrier rather than deleting or transferring profiles unnecessarily.

### 🖆 Review Carrier Outages

Check the mobile operator's official service-status information or contact support.

Ask the carrier to verify:

* Local cellular outages.
* SIM activation.
* Data service provisioning.
* Account restrictions.
* APN requirements.
* Roaming configuration.
* Network compatibility.
* SIM or eSIM replacement requirements.

### 🖆 Check for Hardware Problems

Hardware-related problems may be suspected when:

* No SIM can register on supported networks.
* Cellular service repeatedly disappears.
* The device cannot detect a valid SIM.
* Connectivity fails across multiple known-working locations.
* Problems continue after software troubleshooting.
* The device has suffered physical or liquid damage.

Hardware diagnosis should be performed by Apple Support or an authorized service provider.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["iOS Mobile Data Not Working"] --> B["Check Airplane Mode and Cellular Data"]
    B --> C{"Cellular signal available?"}
    C -->|No| D["Check coverage, SIM and carrier registration"]
    D --> E{"SIM active and detected?"}
    E -->|No| F["Contact carrier or investigate SIM"]
    E -->|Yes| G["Test another location and refresh registration"]
    C -->|Yes| H["Verify correct data SIM is selected"]
    G --> H
    H --> I["Test internet access"]
    I --> J{"Internet working?"}
    J -->|Yes| K["Monitor connection stability"]
    J -->|No| L["Check account, data allowance and APN"]
    L --> M["Review roaming, VPN and application permissions"]
    M --> N["Check carrier settings and iOS updates"]
    N --> O["Reset network settings if necessary"]
    O --> P{"Problem resolved?"}
    P -->|Yes| K
    P -->|No| Q["Test another SIM and contact carrier"]
    Q --> R["Escalate suspected hardware problems"]
```

# 🗁 Prevention and Best Practices

To maintain reliable mobile data connectivity:

* Keep iOS updated.
* Install carrier settings updates when available.
* Maintain an active mobile data plan.
* Monitor data usage and package expiration.
* Use the correct SIM or eSIM for cellular data.
* Keep carrier APN configuration unchanged unless instructed.
* Enable data roaming only when required and supported.
* Maintain accurate VPN and network profile configurations.
* Monitor cellular coverage in frequently used locations.
* Use supported network modes.
* Protect physical SIM cards from damage.
* Keep eSIM activation information available.
* Contact the carrier when service provisioning changes.

For enterprise devices, document SIM assignments, carrier details, data plans, roaming policies, and device management configurations.

# 🗁 Common Mistakes

Avoid these troubleshooting mistakes:

* Assuming a cellular signal guarantees internet access.
* Changing APN values without carrier confirmation.
* Deleting an eSIM before arranging reactivation.
* Ignoring mobile data restrictions for individual applications.
* Confusing Wi-Fi connectivity with cellular connectivity.
* Disabling VPN or security profiles without authorization.
* Enabling roaming without checking the mobile plan.
* Repeatedly changing network modes without recording the original configuration.
* Assuming the problem is hardware-related before testing another SIM.
* Resetting network settings before checking carrier service status.
* Ignoring expired data packages or account restrictions.

# 🗁 Verification Checklist

After applying corrective actions, verify the following:

* [ ] Airplane Mode is disabled.
* [ ] Cellular Data is enabled.
* [ ] The correct SIM or eSIM is selected.
* [ ] The SIM is active and detected.
* [ ] Cellular network registration succeeds.
* [ ] Signal coverage is sufficient.
* [ ] LTE, 4G, or 5G is available as supported.
* [ ] Mobile data package and account status are valid.
* [ ] APN configuration is correct.
* [ ] Data roaming is configured appropriately.
* [ ] Application cellular permissions are enabled.
* [ ] VPN and filtering settings have been reviewed.
* [ ] Carrier settings are current.
* [ ] Websites load through cellular data.
* [ ] Applications can access mobile internet.
* [ ] Connectivity remains stable across normal usage.

# 🗁 Escalation

If mobile data problems continue, escalate the issue to the appropriate support team.

| Issue | Escalation Target |
|---|---|
| SIM activation failure | Mobile network operator |
| eSIM provisioning problem | Mobile network operator |
| No cellular coverage | Mobile network operator |
| Mobile data package or account issue | Mobile network operator |
| APN configuration problem | Mobile network operator |
| Enterprise cellular profile issue | Organization's IT administrator |
| VPN connectivity problem | VPN administrator |
| Cellular connectivity failure across multiple SIMs | Apple Support or authorized service provider |
| Suspected cellular hardware failure | Apple Support or authorized service provider |

Provide the following information during escalation:

* Device model.
* Installed iOS version.
* Carrier name.
* SIM or eSIM type.
* Signal status.
* Network technology.
* Whether voice calls and SMS work.
* Whether mobile data works in other locations.
* Whether another SIM works in the device.
* APN configuration, when available.
* Carrier account and package status.
* Screenshots of relevant error messages.
* Troubleshooting steps already completed.

# 🗁 Summary

iOS mobile data problems can originate from weak cellular coverage, SIM or eSIM configuration, carrier provisioning, APN settings, account restrictions, roaming, VPN configuration, software defects, or hardware failure.

A structured troubleshooting process should:

1. Confirm Airplane Mode is disabled.
2. Verify Cellular Data is enabled.
3. Check the active SIM or eSIM.
4. Evaluate cellular coverage and network registration.
5. Verify carrier account and data package status.
6. Review APN and roaming configuration.
7. Check application permissions and VPN settings.
8. Install carrier settings and iOS updates.
9. Test another location or compatible SIM.
10. Escalate persistent carrier or hardware problems.

The key diagnostic principle is to distinguish cellular registration failure from a successful network connection without internet access. These conditions require different troubleshooting approaches.

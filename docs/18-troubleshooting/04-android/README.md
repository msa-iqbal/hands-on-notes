# Android Troubleshooting

Android troubleshooting is the systematic process of identifying, diagnosing, and resolving problems affecting Android devices, applications, connectivity, storage, performance, and system services.

Android runs across a wide range of devices and manufacturers. Although the Android platform provides common troubleshooting tools, available settings and recovery procedures may differ between Samsung, Google Pixel, Xiaomi, OnePlus, Motorola, and other manufacturers.

This section provides practical troubleshooting procedures for common Android problems.

# 🗁 Scope of This Section

The Android troubleshooting documentation covers the following topics in the defined order:

| File | Topic | Description |
|---|---|---|
| `01-app-crash.md` | Application Crash | Diagnose applications that unexpectedly close, freeze, or stop responding |
| `02-app-not-installing.md` | Application Not Installing | Resolve installation failures from Google Play and other supported sources |
| `03-app-not-updating.md` | Application Not Updating | Troubleshoot Google Play update failures and application update problems |
| `04-battery-drain.md` | Battery Drain | Identify excessive battery consumption and improve battery life |
| `05-high-memory-usage.md` | High Memory Usage | Investigate memory pressure, background applications, and performance problems |
| `06-storage-full.md` | Storage Full | Identify storage consumption and safely reclaim device storage |
| `07-wifi-not-working.md` | Wi-Fi Not Working | Diagnose Wi-Fi connection, authentication, and network problems |
| `08-mobile-data-not-working.md` | Mobile Data Not Working | Troubleshoot cellular data connectivity and carrier configuration |
| `09-bluetooth-not-working.md` | Bluetooth Not Working | Diagnose pairing, connection, and Bluetooth service problems |
| `10-usb-not-detected.md` | USB Not Detected | Resolve USB connection, file transfer, and device recognition failures |
| `11-adb-not-working.md` | ADB Not Working | Troubleshoot Android Debug Bridge installation, authorization, and connectivity |
| `12-notification-not-working.md` | Notification Not Working | Diagnose missing, delayed, or blocked application notifications |

# 🗁 General Android Troubleshooting Methodology

### 🖆 Step 1: Identify the Device

Collect basic device information before changing settings.

Record:

* Manufacturer.
* Device model.
* Android version.
* Build number.
* Security patch level.
* Available storage.
* Available RAM, if exposed by the manufacturer.
* Network connection type.
* Application version, when relevant.

Find Android version information through:

**Settings > About phone > Android version**

The exact menu location varies by manufacturer.

For additional device information, use:

**Settings > About phone**

### 🖆 Step 2: Identify the Problem

Determine the exact symptoms.

Examples:

* Application crashes immediately after opening.
* Application installation remains pending.
* Battery drains unusually quickly.
* Device reports insufficient storage.
* Wi-Fi connects but internet access is unavailable.
* Mobile data does not work.
* Bluetooth devices cannot pair.
* USB devices are not detected.
* ADB cannot recognize the connected device.
* Notifications do not appear.

Record when the issue started and whether it affects one application, multiple applications, or the entire device.

### 🖆 Step 3: Check Recent Changes

Identify changes that may have triggered the problem.

Examples:

* Android system update.
* Application update.
* Newly installed application.
* Changed network configuration.
* VPN or proxy installation.
* Permission changes.
* Battery optimization settings.
* Storage cleanup.
* Developer options changes.
* USB debugging configuration changes.

Recent changes can help narrow down the root cause.

### 🖆 Step 4: Perform Basic Checks

Start with non-destructive troubleshooting:

1. Restart the affected application.
2. Restart the Android device.
3. Check internet connectivity when relevant.
4. Verify available storage.
5. Check application permissions.
6. Install available application updates.
7. Check for Android system updates.
8. Test the problem under normal operating conditions.

Avoid factory resetting the device before completing basic diagnostics and protecting important data.

### 🖆 Step 5: Collect Diagnostic Information

Use Android's built-in tools and supported diagnostic interfaces.

Common tools include:

| Tool | Purpose |
|---|---|
| Settings | Inspect device configuration and system status |
| App Info | Review application permissions, storage, and battery usage |
| Battery Usage | Identify applications consuming excessive battery |
| Storage | Identify storage consumption |
| Developer Options | Access advanced development and diagnostic settings |
| Logcat | Inspect Android system and application logs |
| ADB | Communicate with Android devices from a computer |
| Safe Mode | Investigate problems caused by third-party applications |
| Recovery Mode | Access supported device recovery operations |

Tool availability depends on the Android version, manufacturer, and device configuration.

# 🗁 Useful Android Diagnostic Tools

### 🖆 Android Settings

The Settings application is the primary interface for device configuration and troubleshooting.

Frequently used sections include:

* Network and Internet.
* Connected Devices.
* Apps.
* Notifications.
* Battery.
* Storage.
* Security and Privacy.
* System.
* About Phone.

Menu names and locations may differ between manufacturers.

### 🖆 Safe Mode

Safe Mode starts Android with most third-party applications disabled.

It helps determine whether a problem is caused by a downloaded application.

Typical symptoms that may justify testing Safe Mode include:

* Unexpected device restarts.
* Excessive battery consumption.
* Application conflicts.
* System instability.
* Unusual background activity.

The entry procedure differs between devices.

Consult the manufacturer's instructions for the exact Safe Mode procedure.

### 🖆 Android Debug Bridge

Android Debug Bridge (ADB) is a command-line tool that communicates with Android devices.

It is useful for:

* Collecting application logs.
* Inspecting connected devices.
* Installing application packages.
* Debugging applications.
* Accessing supported shell commands.
* Investigating USB and wireless debugging problems.

Check whether ADB is installed:

```bash
adb version
```

List connected devices:

```bash
adb devices
```

Open an Android shell:

```bash
adb shell
```

ADB requires appropriate device authorization and debugging configuration.

### 🖆 Logcat

Logcat provides Android system and application log messages.

Display logs:

```bash
adb logcat
```

Clear the existing log buffer:

```bash
adb logcat -c
```

Capture logs to a file:

```bash
adb logcat -d > android-log.txt
```

Filter messages by priority:

```bash
adb logcat *:E
```

Common log priorities include:

| Priority | Meaning |
|---|---|
| V | Verbose |
| D | Debug |
| I | Information |
| W | Warning |
| E | Error |
| F | Fatal |
| S | Silent |

Logcat output may contain sensitive information. Review and sanitize logs before sharing them.

### 🖆 Android Bug Reports

Android can generate bug reports containing diagnostic information.

Depending on the device, use:

**Developer Options > Take bug report**

A bug report may include:

* System logs.
* Device information.
* Running process information.
* Battery statistics.
* System service information.
* Diagnostic data.

Bug reports can contain sensitive information. Store and share them carefully.

# 🗁 Common Android Troubleshooting Commands

### 🖆 Device Information

Get the Android release version:

```bash
adb shell getprop ro.build.version.release
```

Get the SDK version:

```bash
adb shell getprop ro.build.version.sdk
```

Get the device model:

```bash
adb shell getprop ro.product.model
```

Get the manufacturer:

```bash
adb shell getprop ro.product.manufacturer
```

Get the device build identifier:

```bash
adb shell getprop ro.build.display.id
```

### 🖆 Application Information

List installed packages:

```bash
adb shell pm list packages
```

Search for a package:

```bash
adb shell pm list packages | grep -i PACKAGE_NAME
```

Inspect package information:

```bash
adb shell dumpsys package PACKAGE_NAME
```

Force-stop an application:

```bash
adb shell am force-stop PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the application's actual package identifier.

### 🖆 Storage Information

Check filesystem usage:

```bash
adb shell df -h
```

Inspect storage-related system information:

```bash
adb shell dumpsys diskstats
```

The exact output and supported commands depend on the Android version.

### 🖆 Battery Information

Inspect battery status:

```bash
adb shell dumpsys battery
```

Inspect battery-related system statistics:

```bash
adb shell dumpsys batterystats
```

Reset battery statistics:

```bash
adb shell dumpsys batterystats --reset
```

Resetting batterystats clears collected diagnostic history; it does not repair battery problems or physically recalibrate the battery.

# 🗁 Android Troubleshooting Workflow

```mermaid
flowchart TD
    A["Android problem reported"] --> B["Identify device and Android version"]
    B --> C["Describe symptoms and scope"]
    C --> D["Check recent changes"]
    D --> E["Perform basic troubleshooting"]
    E --> F{"Problem resolved?"}
    F -->|Yes| G["Verify normal operation"]
    F -->|No| H["Collect diagnostic information"]
    H --> I["Use Settings, Safe Mode, ADB, or Logcat"]
    I --> J["Identify likely root cause"]
    J --> K["Apply targeted corrective action"]
    K --> L["Retest the affected functionality"]
    L --> M{"Problem resolved?"}
    M -->|Yes| N["Document resolution"]
    M -->|No| O["Escalate for advanced diagnosis"]
```

# 🗁 Important Troubleshooting Practices

### 🖆 Protect User Data

Before performing significant troubleshooting operations:

* Back up important files.
* Verify photo and video backups.
* Confirm contacts are synchronized or exported.
* Preserve application-specific data.
* Record important device configuration.
* Protect authentication and recovery information.

Do not clear application data or factory reset a device without understanding the data-loss consequences.

### 🖆 Avoid Unnecessary System Changes

Do not change multiple settings simultaneously.

Use a controlled troubleshooting approach:

1. Record the current configuration.
2. Change one relevant setting.
3. Test the affected functionality.
4. Compare the result.
5. Restore the original setting if the change does not help.

This makes root-cause identification more reliable.

### 🖆 Consider Manufacturer Differences

Android manufacturers may customize:

* Battery management.
* Background application restrictions.
* Permission controls.
* Network settings.
* Recovery procedures.
* Storage management.
* System update mechanisms.

Use device-specific instructions when a procedure depends on manufacturer features.

### 🖆 Document the Resolution

For each troubleshooting incident, record:

* Device model.
* Android version.
* Problem description.
* Error messages.
* Diagnostic commands used.
* Root cause.
* Corrective action.
* Verification result.
* Remaining issues.

This documentation helps identify recurring problems and improves future troubleshooting.

# 🗁 Best Practices

* Confirm the device model and Android version before applying device-specific procedures.
* Start with non-destructive troubleshooting.
* Use Safe Mode to investigate third-party application conflicts.
* Use ADB and Logcat for advanced diagnostics.
* Keep Android applications and system software updated.
* Check battery, storage, and network usage regularly.
* Review application permissions and background activity.
* Protect user data before performing recovery operations.
* Avoid installing applications from untrusted sources.
* Document diagnostic findings and corrective actions.

# 🗁 Summary

Android troubleshooting requires a structured approach that considers device configuration, operating-system behavior, application activity, hardware capabilities, and network conditions.

Start by identifying the device and symptoms. Perform basic checks before using advanced diagnostic tools such as Safe Mode, ADB, and Logcat.

Apply targeted corrections, verify the result, and preserve user data throughout the process.

The following documents cover each Android troubleshooting topic individually, in the exact order defined by the authoritative document tree.

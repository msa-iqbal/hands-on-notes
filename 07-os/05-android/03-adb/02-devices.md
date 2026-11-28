# Android Device Management with ADB

ADB provides commands for discovering, identifying, inspecting, and managing connected Android devices.

Device management is an important part of Android development because developers frequently work with physical devices, emulators, and multiple Android environments.

Using ADB, developers can inspect device properties, monitor connection states, select target devices, reboot devices, and manage debugging connections.

# 🗁 ADB Device Discovery

ADB discovers Android devices connected through USB or supported network connections.

### 🖆 List connected devices

```bash
adb devices
```

Example output:

```text
List of devices attached
R58M123456A    device
emulator-5554  device
```

Each device has an identifier that ADB uses to route commands.

### 🖆 Display detailed device information

```bash
adb devices -l
```

Example output:

```text
List of devices attached
R58M123456A device product:example model:Example_Phone device:example transport_id:1
emulator-5554 device product:sdk_gphone64_x86_64 model:sdk_gphone64_x86_64 device:emu64xa transport_id:2
```

The exact fields depend on the device and Android version.

### 🖆 Device discovery workflow

```mermaid
flowchart TD
    A[Execute adb devices] --> B[ADB Server]
    B --> C[Discover Available Connections]
    C --> D[USB Devices]
    C --> E[Network Devices]
    C --> F[Emulators]
    D --> G[Display Device List]
    E --> G
    F --> G
```

# 🗁 Understanding ADB Device States

ADB reports a state for each discovered device.

These states help developers identify connection and authorization problems.

### 🖆 Device states

| State | Meaning |
|---|---|
| `device` | Device is connected and ready for ADB commands |
| `unauthorized` | Computer authorization has not been approved |
| `offline` | Device is detected but cannot currently communicate properly |
| `no permissions` | Host operating system prevents ADB from accessing the device |
| No entry | No available device connection was discovered |

### 🖆 Device state examples

Authorized device:

```text
List of devices attached
R58M123456A    device
```

Unauthorized device:

```text
List of devices attached
R58M123456A    unauthorized
```

Offline device:

```text
List of devices attached
R58M123456A    offline
```

### 🖆 Troubleshooting device states

```mermaid
flowchart TD
    A[Run adb devices] --> B{Device Listed?}
    B -->|No| C[Check Cable, USB Port, Drivers and Debugging]
    B -->|Yes| D{Device State}
    D -->|device| E[Ready for Commands]
    D -->|unauthorized| F[Approve RSA Authorization]
    D -->|offline| G[Reconnect or Restart ADB]
    D -->|no permissions| H[Fix Host USB Permissions]
```

# 🗁 Selecting a Specific Device

When multiple Android devices are connected, ADB needs a target device.

The `-s` option selects a device by its serial number.

### 🖆 Select by serial number

```bash
adb -s R58M123456A shell
```

### 🖆 Execute a command on a selected device

```bash
adb -s R58M123456A shell getprop ro.product.model
```

### 🖆 Select a USB device

```bash
adb -d shell
```

### 🖆 Select an emulator

```bash
adb -e shell
```

### 🖆 Device selection options

| Option | Description |
|---|---|
| `-s SERIAL` | Select a device using its serial number |
| `-d` | Target a connected USB device |
| `-e` | Target a connected emulator |

If multiple devices match a selection option, ADB may require an explicit serial number.

# 🗁 Inspecting Device Information

Android exposes device information through system properties.

ADB can retrieve these properties using `getprop`.

### 🖆 Display all system properties

```bash
adb shell getprop
```

### 🖆 Inspect Android version

```bash
adb shell getprop ro.build.version.release
```

### 🖆 Inspect Android API level

```bash
adb shell getprop ro.build.version.sdk
```

### 🖆 Inspect device model

```bash
adb shell getprop ro.product.model
```

### 🖆 Inspect manufacturer

```bash
adb shell getprop ro.product.manufacturer
```

### 🖆 Inspect device brand

```bash
adb shell getprop ro.product.brand
```

### 🖆 Inspect device name

```bash
adb shell getprop ro.product.device
```

### 🖆 Inspect build fingerprint

```bash
adb shell getprop ro.build.fingerprint
```

### 🖆 Inspect CPU architecture

```bash
adb shell getprop ro.product.cpu.abi
```

### 🖆 Device information reference

| Property | Information |
|---|---|
| `ro.build.version.release` | Android release version |
| `ro.build.version.sdk` | Android API level |
| `ro.product.model` | Device model |
| `ro.product.manufacturer` | Manufacturer |
| `ro.product.brand` | Device brand |
| `ro.product.device` | Device identifier |
| `ro.build.fingerprint` | Build identification string |
| `ro.product.cpu.abi` | Primary CPU application binary interface |

Property values can differ between product, vendor, and system configurations.

# 🗁 Inspecting Hardware Information

ADB can inspect several hardware characteristics exposed by Android and the Linux kernel.

### 🖆 CPU information

```bash
adb shell cat /proc/cpuinfo
```

### 🖆 Memory information

```bash
adb shell cat /proc/meminfo
```

### 🖆 Storage information

```bash
adb shell df -h
```

### 🖆 Display information

```bash
adb shell wm size
```

### 🖆 Display density

```bash
adb shell wm density
```

### 🖆 Battery information

```bash
adb shell dumpsys battery
```

### 🖆 Hardware inspection workflow

```mermaid
flowchart TD
    A[Android Device] --> B[ADB Shell]
    B --> C[CPU Information]
    B --> D[Memory Information]
    B --> E[Storage Information]
    B --> F[Display Information]
    B --> G[Battery Information]
```

# 🗁 Inspecting Running Device Processes

ADB provides access to process information exposed by Android.

### 🖆 List running processes

```bash
adb shell ps
```

### 🖆 Display detailed process information

```bash
adb shell ps -A
```

### 🖆 Display process user and security context

```bash
adb shell ps -AZ
```

### 🖆 Search for a process

On devices where `grep` is available:

```bash
adb shell ps -A | grep system_server
```

### 🖆 Inspect a process

```bash
adb shell dumpsys activity processes
```

The available process details depend on Android version and shell privileges.

# 🗁 Inspecting Installed Applications

ADB provides commands for discovering and inspecting installed application packages.

### 🖆 List all installed packages

```bash
adb shell pm list packages
```

### 🖆 List system packages

```bash
adb shell pm list packages -s
```

### 🖆 List third-party packages

```bash
adb shell pm list packages -3
```

### 🖆 Search for a package

```bash
adb shell pm list packages | grep example
```

### 🖆 Display package information

```bash
adb shell dumpsys package com.example.app
```

### 🖆 List packages with UIDs

```bash
adb shell pm list packages -U
```

### 🖆 Package inspection options

| Command | Purpose |
|---|---|
| `pm list packages` | List installed packages |
| `pm list packages -s` | List system packages |
| `pm list packages -3` | List third-party packages |
| `pm list packages -U` | Include package UIDs |
| `dumpsys package` | Inspect package configuration and state |

# 🗁 Rebooting Android Devices

ADB can request device reboots.

### 🖆 Normal reboot

```bash
adb reboot
```

### 🖆 Reboot into recovery

```bash
adb reboot recovery
```

### 🖆 Reboot into bootloader

```bash
adb reboot bootloader
```

### 🖆 Reboot into fastbootd

On supported devices:

```bash
adb reboot fastboot
```

Fastbootd is a userspace fastboot mode used by supported Android devices for certain partition-management operations.

### 🖆 Reboot modes

| Command | Destination |
|---|---|
| `adb reboot` | Normal Android startup |
| `adb reboot recovery` | Recovery environment |
| `adb reboot bootloader` | Bootloader interface |
| `adb reboot fastboot` | Userspace fastboot mode, when supported |

### 🖆 Reboot workflow

```mermaid
flowchart TD
    A[ADB Reboot Command] --> B[Android Receives Request]
    B --> C{Requested Mode}
    C -->|Normal| D[Android System Boot]
    C -->|Recovery| E[Recovery Environment]
    C -->|Bootloader| F[Bootloader Mode]
    C -->|Fastboot| G[Fastbootd Mode]
```

# 🗁 Managing Device Connections

ADB supports commands for connecting and disconnecting devices.

### 🖆 Connect to a network device

```bash
adb connect 192.168.1.100:5555
```

Replace the example address and port with the actual debugging endpoint.

### 🖆 Disconnect a network device

```bash
adb disconnect 192.168.1.100:5555
```

### 🖆 Disconnect all network devices

```bash
adb disconnect
```

### 🖆 Reconnect devices

```bash
adb reconnect
```

### 🖆 Reconnect offline devices

```bash
adb reconnect offline
```

### 🖆 Connection management reference

| Command | Purpose |
|---|---|
| `adb connect` | Establish a network connection |
| `adb disconnect` | Disconnect network devices |
| `adb reconnect` | Reconnect device transports |
| `adb reconnect offline` | Reconnect offline transports |

# 🗁 Android Emulator Management

Android Emulator is a virtual Android device used for application development and testing.

ADB communicates with emulators similarly to physical devices.

### 🖆 List connected emulators

```bash
adb devices
```

Example:

```text
List of devices attached
emulator-5554 device
emulator-5556 device
```

### 🖆 Select an emulator

```bash
adb -s emulator-5554 shell
```

### 🖆 Inspect emulator properties

```bash
adb -s emulator-5554 shell getprop ro.product.model
```

### 🖆 List available Android Virtual Devices

Using the Android SDK emulator command-line tool:

```bash
emulator -list-avds
```

### 🖆 Start an emulator

```bash
emulator -avd Pixel_8_API_35
```

The AVD name must match an installed virtual device.

### 🖆 Emulator architecture

```mermaid
flowchart TD
    A[Development Computer] --> B[Android Emulator]
    B --> C[Virtual Android Hardware]
    C --> D[Android Operating System]
    D --> E[ADB Daemon]
    E --> F[ADB Server]
    F --> G[ADB Client]
```

# 🗁 Inspecting Device Storage

ADB can inspect device storage capacity and mounted filesystems.

### 🖆 Display filesystem usage

```bash
adb shell df -h
```

### 🖆 List storage directories

```bash
adb shell ls -la /storage
```

### 🖆 Inspect emulated storage

```bash
adb shell ls -la /storage/emulated/0
```

### 🖆 Inspect mounted filesystems

```bash
adb shell cat /proc/mounts
```

### 🖆 Inspect storage statistics

```bash
adb shell dumpsys diskstats
```

These commands help identify storage capacity, mount points, and storage-related system information.

# 🗁 Device Configuration and System Properties

Android system properties expose configuration values used by system components and device manufacturers.

### 🖆 Read a property

```bash
adb shell getprop ro.build.version.release
```

### 🖆 List properties

```bash
adb shell getprop
```

### 🖆 Read boot-related properties

```bash
adb shell getprop ro.boot.hardware
```

### 🖆 Inspect verified boot state

```bash
adb shell getprop ro.boot.verifiedbootstate
```

### 🖆 Inspect bootloader lock state

```bash
adb shell getprop ro.boot.flash.locked
```

The availability and interpretation of these properties depend on device implementation.

`getprop` is primarily an inspection mechanism. Modifying protected properties is restricted and is not equivalent to changing a device's supported configuration.

# 🗁 Device Administration with ADB

ADB provides several commands useful for application testing and device administration.

### 🖆 Install an APK

```bash
adb install app.apk
```

### 🖆 Uninstall an application

```bash
adb uninstall com.example.app
```

### 🖆 Clear application data

```bash
adb shell pm clear com.example.app
```

### 🖆 Force-stop an application

```bash
adb shell am force-stop com.example.app
```

### 🖆 Launch an application activity

```bash
adb shell am start -n com.example.app/.MainActivity
```

The activity name must match the application's declared component.

### 🖆 Administration workflow

```mermaid
flowchart TD
    A[Connected Android Device] --> B[ADB Client]
    B --> C{Administration Task}
    C --> D[Install Application]
    C --> E[Uninstall Application]
    C --> F[Clear Application Data]
    C --> G[Force-Stop Application]
    C --> H[Launch Activity]
```

# 🗁 Device Troubleshooting

ADB provides useful information when a device cannot connect or behave as expected.

### 🖆 Device is not detected

Check the following:

* USB cable supports data transfer.
* USB port is functioning.
* USB debugging is enabled.
* Android USB authorization is approved.
* Host USB drivers or permissions are configured correctly.

Run:

```bash
adb devices -l
```

### 🖆 Device is unauthorized

Reconnect the device and approve the RSA authorization request.

If authorization remains unavailable, revoke debugging authorizations from Developer Options and reconnect.

### 🖆 Device is offline

Restart the ADB server:

```bash
adb kill-server
adb start-server
adb devices
```

### 🖆 Device shell is unavailable

Check the connection state:

```bash
adb devices
```

Select the device explicitly if multiple devices are connected:

```bash
adb -s DEVICE_SERIAL shell
```

### 🖆 Device is running slowly

Inspect system information:

```bash
adb shell top
adb shell cat /proc/meminfo
adb shell df -h
```

### 🖆 Troubleshooting workflow

```mermaid
flowchart TD
    A[Device Problem] --> B[Check ADB Connection]
    B --> C[Inspect Device State]
    C --> D[Inspect System Properties]
    D --> E[Inspect Processes and Resources]
    E --> F[Review Logcat]
    F --> G[Identify Root Cause]
    G --> H[Apply Corrective Action]
```

# 🗁 Practical Exercises

### 🖆 Exercise: Discover connected devices

1. Connect an Android phone using USB.
2. Enable USB debugging.
3. Run `adb devices`.
4. Run `adb devices -l`.
5. Record the serial number and device state.
6. Connect an emulator and compare the output.

### 🖆 Exercise: Inspect Android device information

Run:

```bash
adb shell getprop ro.product.model
adb shell getprop ro.product.manufacturer
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abi
```

Record the device model, manufacturer, Android version, API level, and CPU ABI.

### 🖆 Exercise: Inspect hardware resources

Run:

```bash
adb shell cat /proc/cpuinfo
adb shell cat /proc/meminfo
adb shell df -h
adb shell dumpsys battery
adb shell wm size
adb shell wm density
```

Compare the CPU, memory, storage, battery, and display information.

### 🖆 Exercise: Manage multiple devices

1. Connect two Android devices or one device and one emulator.
2. Run `adb devices`.
3. Select one device using `-s`.
4. Execute a command on the selected device.
5. Repeat for the second device.
6. Compare the returned system properties.

### 🖆 Exercise: Reboot into different modes

On a test device or emulator:

1. Execute a normal reboot.
2. Reconnect using ADB.
3. Explore the recovery reboot option.
4. Explore the bootloader reboot option.
5. Identify the difference between bootloader mode and fastbootd.

### 🖆 Exercise: Inspect installed applications

Run:

```bash
adb shell pm list packages
adb shell pm list packages -3
adb shell pm list packages -U
adb shell dumpsys package com.example.app
```

Identify a third-party application and inspect its package information.

# 🗁 Key Takeaways

* ADB can discover and manage physical Android devices and emulators.
* `adb devices` lists available connections and their states.
* `adb devices -l` provides additional device information.
* `-s`, `-d`, and `-e` select specific device targets.
* `getprop` exposes Android system properties.
* ADB can inspect hardware, processes, installed applications, and storage.
* ADB supports normal, recovery, bootloader, and supported fastbootd reboot modes.
* Network connections can be managed through ADB.
* ADB supports common application administration operations.
* Device troubleshooting combines connection inspection, system information, resource monitoring, and logs.

# 🗁 Knowledge Check

1. Which command lists connected Android devices?
2. What is the difference between `adb devices` and `adb devices -l`?
3. What does the `unauthorized` device state indicate?
4. How can ADB select a specific device?
5. Which command displays the Android API level?
6. How can you inspect a device's CPU architecture?
7. Which command displays battery information?
8. How can you list third-party installed applications?
9. What is the difference between bootloader mode and fastbootd?
10. Which command reconnects offline ADB devices?
11. How can you inspect device storage capacity?
12. How can you force-stop an application through ADB?

**You are ready to move on when:** you can discover and select Android devices, inspect hardware and system properties, manage device connections, administer applications, reboot devices into supported modes, and troubleshoot common ADB connection problems.

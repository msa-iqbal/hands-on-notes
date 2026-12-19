# Android ADB Not Working

Android Debug Bridge (ADB) is a command-line tool that allows a computer to communicate with an Android device or emulator.

ADB is commonly used for:

* Installing and uninstalling applications.
* Debugging Android applications.
* Accessing Android shell commands.
* Viewing system and application logs.
* Transferring files.
* Managing application packages.
* Capturing screenshots and screen recordings.
* Inspecting system services.
* Troubleshooting Android connectivity.
* Automating development and testing workflows.

ADB problems occur when the computer cannot detect an Android device, the connection remains unauthorized, commands fail, or the ADB server stops responding.

Common symptoms include:

* `adb devices` displays an empty list.
* A device appears as `unauthorized`.
* A device appears as `offline`.
* ADB cannot connect to the daemon.
* The ADB server fails to start.
* USB debugging is unavailable.
* Wireless debugging cannot establish a connection.
* ADB commands return permission errors.
* File transfer through ADB fails.
* ADB works on one computer but not another.
* ADB stops working after an Android update.
* Multiple ADB installations conflict.

This guide explains ADB architecture, installation, USB and wireless debugging, authorization, server troubleshooting, command failures, platform-specific configuration, and advanced diagnostics.

# 🗁 Understand ADB Architecture

### 🖆 ADB Components

ADB uses a client-server architecture.

| Component | Location | Function |
|---|---|---|
| ADB client | Development computer | Executes commands such as `adb devices` |
| ADB server | Development computer | Manages communication with connected devices |
| ADB daemon (`adbd`) | Android device or emulator | Receives and executes ADB requests |

The default ADB server port is TCP port `5037` on the development computer.

### 🖆 ADB Communication Flow

```mermaid
flowchart TD
    A["Developer runs adb command"] --> B["ADB client"]
    B --> C["ADB server on computer"]
    C --> D["USB or wireless transport"]
    D --> E["adbd on Android"]
    E --> F["Android shell or debugging service"]
    F --> G["Command result returned"]
    G --> B
```

### 🖆 Understand ADB Device States

Run:

```bash
adb devices -l
```

Common device states include:

| State | Meaning |
|---|---|
| `device` | ADB connection is available and authorized |
| `unauthorized` | Android has not authorized the computer |
| `offline` | The device is detected but ADB communication is unavailable |
| No device listed | The ADB server cannot detect a usable device |
| `recovery` | Device is connected in recovery mode |
| `sideload` | Device is in ADB sideload mode |
| `bootloader` | Device is communicating through the bootloader interface |

Not every state supports normal Android shell commands.

### 🖆 Understand USB Debugging

USB debugging enables ADB communication through a USB connection.

It is generally enabled through Developer options.

Typical path:

**Settings > About phone > Build number**

Tap Build number several times until Android confirms that developer mode is enabled.

Then open:

**Settings > System > Developer options > USB debugging**

The exact menu location varies by manufacturer.

### 🖆 Understand ADB Authorization

Modern Android devices use RSA-based authorization to establish trust between a computer and the device.

When a new computer connects:

1. ADB initiates communication.
2. Android displays an authorization prompt.
3. The user reviews the computer's RSA fingerprint.
4. The user accepts the connection.
5. Android remembers the authorized computer when permitted.

Without authorization, the device may appear as `unauthorized`.

# 🗁 Identify the ADB Problem

### 🖆 Collect Basic Information

Record:

* Android manufacturer and model.
* Android version.
* Build number.
* Computer operating system.
* ADB Platform Tools version.
* USB cable type.
* USB port used.
* USB debugging status.
* USB connection mode.
* Whether the device was previously authorized.
* Whether USB or wireless debugging is being used.
* Exact error message.
* Whether another Android device works with the same computer.

### 🖆 Verify ADB Installation

Run:

```bash
adb version
```

Expected output contains the Android Debug Bridge version and installation information.

If the command is not found, ADB is either not installed or not available through the system's executable search path.

### 🖆 Check the ADB Executable Location

Linux:

```bash
which adb
```

macOS:

```bash
which adb
```

Windows Command Prompt:

```cmd
where adb
```

If multiple executable paths appear, different ADB installations may be conflicting.

### 🖆 Check Connected Devices

Run:

```bash
adb devices -l
```

Interpret the result before changing configuration.

An empty list, unauthorized state, and offline state have different causes and require different troubleshooting steps.

# 🗁 Install and Configure ADB

### 🖆 Install Android SDK Platform Tools

Download Android SDK Platform Tools from the official Android developer website:

<https://developer.android.com/tools/releases/platform-tools>

Extract the downloaded archive to a suitable directory.

The directory should contain executables such as:

* `adb`
* `fastboot`

### 🖆 Configure PATH on Linux

If Platform Tools are extracted to:

```text
~/Android/platform-tools/
```

Add the directory to the shell configuration.

For Bash:

```bash
echo 'export PATH="$HOME/Android/platform-tools:$PATH"' >> ~/.bashrc
```

Reload the configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
adb version
```

For Zsh, update `~/.zshrc` instead.

### 🖆 Configure PATH on Windows

1. Extract Platform Tools to a permanent directory.
2. Open Windows Environment Variables.
3. Select the user or system `Path` variable.
4. Add the Platform Tools directory.
5. Save the changes.
6. Open a new terminal.

Verify:

```cmd
adb version
```

### 🖆 Configure PATH on macOS

For a directory such as:

```text
~/Android/platform-tools/
```

Add:

```bash
export PATH="$HOME/Android/platform-tools:$PATH"
```

to the appropriate shell configuration file.

For Zsh:

```bash
echo 'export PATH="$HOME/Android/platform-tools:$PATH"' >> ~/.zshrc
```

Reload:

```bash
source ~/.zshrc
```

Verify:

```bash
adb version
```

### 🖆 Avoid Multiple ADB Installations

Multiple ADB versions can create inconsistent behavior.

Check the executable path:

```bash
which adb
```

On Windows:

```cmd
where adb
```

Prefer one maintained Platform Tools installation.

Update IDE-managed Platform Tools when necessary and ensure that terminal commands use the intended executable.

# 🗁 Troubleshoot ADB Device Not Detected

### 🖆 Enable USB Debugging

On Android:

1. Open Settings.
2. Open About phone.
3. Locate Build number.
4. Tap it repeatedly until Developer options are enabled.
5. Return to Settings.
6. Open Developer options.
7. Enable USB debugging.

Some manufacturers use different menu paths.

### 🖆 Unlock Android

Unlock the screen after connecting the USB cable.

Check whether Android displays an RSA authorization prompt.

Keep the device unlocked while establishing the initial connection.

### 🖆 Use a Data-Capable USB Cable

ADB requires a working USB data connection.

A charging-only cable cannot establish normal USB ADB communication.

Test another known-working data cable.

### 🖆 Change the USB Port

Try:

* Another computer USB port.
* A direct motherboard USB port.
* Another USB cable.
* Another computer.

Avoid USB hubs during initial diagnosis.

### 🖆 Check USB Connection Mode

Select a compatible USB connection mode if Android exposes one.

File Transfer (MTP) is often useful for establishing a normal USB data connection, although ADB transport and MTP are separate functions.

Do not assume that selecting MTP alone enables USB debugging.

### 🖆 Restart the ADB Server

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

This restarts the computer-side ADB server and refreshes device detection.

### 🖆 Test Another Android Device

Connect another Android device to the same computer.

Interpretation:

| Result | Possible cause |
|---|---|
| Second device works | Original device configuration, cable, or hardware |
| Neither device works | Computer configuration, ADB installation, or USB driver |
| Both devices work intermittently | USB controller, cable, or connection stability |

# 🗁 Troubleshoot Unauthorized ADB Devices

### 🖆 Understand Unauthorized State

An unauthorized device indicates that the ADB transport is detected but Android has not accepted the computer's RSA key.

Example:

```text
List of devices attached
ABC123456789    unauthorized
```

### 🖆 Accept the RSA Authorization Prompt

1. Connect Android to the computer.
2. Unlock the device.
3. Look for the Allow USB debugging prompt.
4. Review the computer's RSA fingerprint.
5. Select Allow.
6. Optionally select Always allow from this computer when appropriate.
7. Run `adb devices` again.

Only authorize computers you trust.

### 🖆 Revoke USB Debugging Authorizations

If the authorization state is inconsistent:

1. Open Developer options.
2. Select Revoke USB debugging authorizations.
3. Confirm the action.
4. Disconnect the USB cable.
5. Reconnect the device.
6. Accept the new RSA prompt.

This removes previously trusted debugging computers.

### 🖆 Check RSA Key Files on the Computer

ADB commonly stores its RSA key pair in:

```text
~/.android/adbkey
~/.android/adbkey.pub
```

On Windows, the files are generally stored under the current user's `.android` directory.

Inspect the files without sharing their private contents.

If the key pair is damaged or missing, restarting the ADB server may generate a new one.

Deleting ADB keys should be a last resort because it invalidates existing computer authorizations.

### 🖆 Restart After Authorization Changes

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

Reconnect Android if necessary.

# 🗁 Troubleshoot Offline ADB Devices

### 🖆 Understand Offline State

An offline device means the computer can identify a device transport but cannot complete normal ADB communication.

Possible causes include:

* Interrupted USB communication.
* ADB daemon failure.
* Authorization state problems.
* Multiple ADB server instances.
* Unstable USB cable.
* Device-side debugging service problems.
* Emulator or wireless transport failure.

### 🖆 Restart the ADB Server

Run:

```bash
adb kill-server
adb start-server
```

Then:

```bash
adb devices -l
```

### 🖆 Reconnect the USB Cable

1. Disconnect the USB cable.
2. Wait several seconds.
3. Reconnect it.
4. Unlock Android.
5. Check the authorization prompt.
6. Run `adb devices -l`.

### 🖆 Restart Android

If the device remains offline:

1. Disconnect the cable.
2. Restart Android.
3. Wait until startup completes.
4. Enable USB debugging.
5. Reconnect the computer.
6. Check ADB again.

### 🖆 Check for Conflicting ADB Processes

Linux and macOS:

```bash
ps aux | grep '[a]db'
```

Windows:

```cmd
tasklist | findstr adb
```

Multiple processes or tools may interfere with the expected ADB server instance.

Close unnecessary Android debugging tools and restart the intended ADB server.

# 🗁 Troubleshoot ADB Server Problems

### 🖆 ADB Server Failed to Start

Common messages include:

```text
* daemon not running; starting now at tcp:5037
* failed to start daemon
```

Possible causes:

* Port 5037 is already occupied.
* Another ADB server is running.
* Permission restrictions.
* Conflicting ADB versions.
* Firewall or endpoint security restrictions.
* Damaged Platform Tools installation.

### 🖆 Check Port 5037 on Linux

Run:

```bash
sudo ss -ltnp | grep 5037
```

Identify the process listening on the ADB server port.

### 🖆 Check Port 5037 on macOS

Run:

```bash
lsof -iTCP:5037 -sTCP:LISTEN
```

Review the process information.

### 🖆 Check Port 5037 on Windows

Run:

```cmd
netstat -ano | findstr :5037
```

Identify the process ID.

Then:

```cmd
tasklist /FI "PID eq 1234"
```

Replace `1234` with the actual process ID.

Do not terminate unrelated processes without identifying them.

### 🖆 Restart ADB on the Computer

Run:

```bash
adb kill-server
adb start-server
```

If another process owns port 5037, close or reconfigure the conflicting application before restarting ADB.

### 🖆 Check Firewall and Security Software

Review whether local security software blocks ADB communication.

The default ADB server uses localhost TCP port 5037.

Avoid creating broad network firewall exceptions.

ADB server access should remain limited to trusted local processes and debugging workflows.

# 🗁 Troubleshoot ADB Command Not Found

### 🖆 Check Installation

Run:

```bash
adb version
```

If the shell cannot locate the command, verify that Platform Tools are installed.

### 🖆 Run ADB from Its Installation Directory

Linux or macOS:

```bash
cd ~/Android/platform-tools
./adb version
```

Windows:

```cmd
cd C:\Android\platform-tools
adb.exe version
```

If this works, the problem is probably the PATH configuration.

### 🖆 Verify PATH

Linux or macOS:

```bash
echo "$PATH"
```

Windows Command Prompt:

```cmd
echo %PATH%
```

Check that the Platform Tools directory is included.

Open a new terminal after changing environment variables.

# 🗁 Troubleshoot USB Drivers on Windows

### 🖆 Check Device Manager

Open:

**Device Manager**

Connect Android and inspect:

* Android Device.
* Android Composite ADB Interface.
* Universal Serial Bus devices.
* Other devices.
* Unknown device entries.

### 🖆 Install Manufacturer USB Drivers

Some Android manufacturers provide dedicated USB drivers.

Install the driver package from the official manufacturer support website when required.

Generic Windows MTP support does not always provide the ADB interface.

### 🖆 Update the ADB Interface Driver

If the device is detected but the ADB interface is missing or incorrect:

1. Open Device Manager.
2. Locate the Android device.
3. Open Properties.
4. Review the Device status.
5. Update the driver.
6. Select the appropriate manufacturer-supported ADB interface driver when available.

Avoid forcing an incompatible driver onto the device.

### 🖆 Reconnect After Driver Installation

After installing or updating the driver:

1. Disconnect Android.
2. Wait several seconds.
3. Reconnect the device.
4. Unlock the screen.
5. Accept the debugging authorization prompt.
6. Run `adb devices -l`.

# 🗁 Troubleshoot ADB on Linux

### 🖆 Check USB Device Detection

Run:

```bash
lsusb
```

Confirm that the Android device appears.

If it does not, investigate the cable, connector, USB port, and device-side USB configuration before changing ADB permissions.

### 🖆 Check ADB Installation

On Ubuntu or Debian-based distributions:

```bash
sudo apt update
sudo apt install android-tools-adb android-sdk-platform-tools-common
```

Package availability and versions vary by distribution.

### 🖆 Check Udev Rules

Linux may require appropriate udev rules to grant access to Android USB interfaces.

Check whether the relevant device vendor ID is covered by installed rules.

List USB devices:

```bash
lsusb
```

Inspect vendor and product identifiers.

Reload udev rules after changing them:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Reconnect Android and test:

```bash
adb devices -l
```

### 🖆 Avoid Running ADB with Sudo as a Permanent Fix

Running:

```bash
sudo adb devices
```

may appear to solve permission problems, but it can create separate ADB server processes and root-owned configuration files.

Prefer correctly configured udev rules and normal user access.

### 🖆 Inspect Device Permissions

Check the device node:

```bash
ls -l /dev/bus/usb/
```

The exact device path depends on the USB bus and device number.

Review udev rules and group permissions rather than applying broad permissions to all USB devices.

# 🗁 Troubleshoot ADB on macOS

### 🖆 Check USB Detection

Use:

```bash
system_profiler SPUSBDataType
```

Confirm whether macOS recognizes the connected Android device at the USB hardware level.

### 🖆 Check ADB Installation

Run:

```bash
which adb
adb version
```

Confirm that the intended Platform Tools installation is being used.

### 🖆 Restart the ADB Server

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

### 🖆 Check USB Accessory and Cable

Test another data-capable cable and USB port.

If the device appears in System Information but not in ADB, investigate Platform Tools, USB debugging, and authorization.

# 🗁 Troubleshoot Wireless ADB

### 🖆 Understand Wireless Debugging

Modern Android versions support wireless debugging through a network connection.

The process generally involves:

1. Enabling Developer options.
2. Enabling Wireless debugging.
3. Pairing the computer with Android.
4. Establishing an ADB connection.
5. Running commands over the wireless transport.

Wireless debugging is not the same as USB debugging over a network tunnel.

### 🖆 Enable Wireless Debugging

On supported Android versions:

1. Open Settings.
2. Open Developer options.
3. Enable Wireless debugging.
4. Confirm the prompt.
5. Open the Wireless debugging settings page.

The device and computer should normally be connected to the same trusted local network.

### 🖆 Pair the Computer

Select Pair device with pairing code on Android.

Android displays a pairing address, port, and pairing code.

Run the following on the computer using the displayed address and port:

```bash
adb pair 192.168.1.100:37123
```

Enter the pairing code when prompted.

The address and port above are examples. Use the values displayed by the Android device.

### 🖆 Connect After Pairing

Use the connection address and port displayed in Wireless debugging:

```bash
adb connect 192.168.1.100:42117
```

Verify:

```bash
adb devices -l
```

Pairing and connecting may use different ports.

### 🖆 Troubleshoot Wireless Pairing

Check:

* Wireless debugging is enabled.
* Both devices are on the intended network.
* The pairing code is entered before expiration.
* The pairing port is correct.
* The network does not isolate wireless clients.
* A firewall does not block required local communication.
* Android has not disabled wireless debugging.

### 🖆 Troubleshoot Wireless Disconnection

Wireless debugging can disconnect when:

* The network changes.
* Android changes IP addresses.
* The phone leaves the Wi-Fi network.
* Wireless debugging is disabled.
* The access point isolates clients.
* The device enters a restricted power state.
* The connection times out.

Reconnect using the current address and port shown by Android.

### 🖆 Disconnect Wireless ADB

Run:

```bash
adb disconnect
```

To disconnect a specific device:

```bash
adb disconnect 192.168.1.100:42117
```

To remove a saved wireless debugging pairing, use the corresponding Android Wireless debugging settings.

# 🗁 Troubleshoot ADB over TCP/IP

### 🖆 Understand TCP/IP Debugging

ADB can communicate over TCP/IP.

A common workflow uses an initial USB connection to configure the device.

On supported devices and configurations:

```bash
adb tcpip 5555
```

Then connect using the device's network address:

```bash
adb connect 192.168.1.100:5555
```

The IP address is an example. Use the Android device's actual address.

### 🖆 Verify the Connection

Run:

```bash
adb devices -l
```

The device should appear as an authorized network connection.

### 🖆 Return to USB Transport

Run:

```bash
adb usb
```

This requests a return to USB transport where supported.

### 🖆 Understand Security Implications

ADB over TCP/IP exposes a debugging service over a network interface.

Use it only on trusted networks and disable temporary network debugging when it is no longer required.

Prefer modern Wireless debugging with pairing authentication when supported.

# 🗁 Troubleshoot Common ADB Commands

### 🖆 `adb devices` Shows No Device

Check:

* USB debugging.
* USB cable data support.
* USB port.
* Android authorization prompt.
* Computer-side driver.
* ADB server status.

Run:

```bash
adb kill-server
adb start-server
adb devices -l
```

### 🖆 `adb shell` Fails

Run:

```bash
adb devices -l
```

Confirm that the device is in the `device` state.

Then:

```bash
adb shell
```

If shell access fails, inspect device authorization, connection state, and Android build restrictions.

### 🖆 `adb install` Fails

Check:

* APK file path.
* Package compatibility.
* Android version requirements.
* CPU architecture.
* Available storage.
* Application signing.
* Existing package conflicts.
* Installation restrictions.

Example:

```bash
adb install app.apk
```

For an existing application:

```bash
adb install -r app.apk
```

The `-r` option requests reinstalling while retaining application data where supported.

### 🖆 `adb push` Fails

Example:

```bash
adb push document.txt /sdcard/Download/
```

Check:

* Source file exists.
* Destination path is valid.
* Device is authorized.
* Destination storage is accessible.
* Available storage is sufficient.
* Android access restrictions permit the operation.

### 🖆 `adb pull` Fails

Example:

```bash
adb pull /sdcard/Download/document.txt .
```

Check:

* Source path exists.
* Device is online.
* File permissions allow access.
* Android storage access restrictions.
* Destination directory permissions.

### 🖆 `adb logcat` Shows No Useful Output

Run:

```bash
adb logcat
```

Filter by priority:

```bash
adb logcat *:E
```

Search for a specific tag:

```bash
adb logcat -s ActivityManager
```

On some shells, quote the filter expression:

```bash
adb logcat '*:E'
```

Application and system log visibility depends on Android version, build type, permissions, and logging configuration.

### 🖆 `adb reboot` Does Not Work

Run:

```bash
adb devices -l
```

Confirm that the device is online and authorized.

Then:

```bash
adb reboot
```

If the device is offline or disconnected, the command cannot be delivered normally.

# 🗁 Diagnose ADB Using Logs

### 🖆 Enable ADB Server Debug Logging

Stop the existing ADB server:

```bash
adb kill-server
```

Start it with debug output:

```bash
ADB_TRACE=all adb server nodaemon
```

This command runs the server in the foreground and produces detailed diagnostic output.

Use another terminal to execute ADB commands.

To stop the foreground process, use the terminal interruption command.

### 🖆 Capture ADB Client Information

Run:

```bash
adb devices -l
```

For detailed client-side diagnostics, use:

```bash
ADB_TRACE=all adb devices -l
```

The output may include transport and connection details.

### 🖆 Inspect Android Logcat

Capture device logs:

```bash
adb logcat -d -v threadtime > android-adb-log.txt
```

Search for debugging-related messages:

```bash
grep -i -E "adbd|ADB|UsbDeviceManager|UsbService|USB" android-adb-log.txt
```

Exact log tags vary across Android versions.

### 🖆 Generate a Bug Report

Run:

```bash
adb bugreport android-adb-bugreport.zip
```

A bug report may include device configuration, service information, system logs, and debugging diagnostics.

Protect the report because it can contain sensitive device information.

# 🗁 Advanced ADB Troubleshooting

### 🖆 Check ADB Server Version

Run:

```bash
adb version
```

Verify that the intended Platform Tools version is installed.

Update Platform Tools when using an outdated release.

### 🖆 Check Device Enumeration

ADB relies on the operating system detecting the USB device before the ADB transport can operate.

Linux:

```bash
lsusb
```

macOS:

```bash
system_profiler SPUSBDataType
```

Windows:

```cmd
devmgmt.msc
```

If the operating system cannot detect the USB device at all, troubleshoot the physical USB connection before investigating ADB commands.

### 🖆 Check Multiple Devices

When several Android devices are connected, ADB commands may require an explicit device serial.

List devices:

```bash
adb devices -l
```

Target a specific device:

```bash
adb -s DEVICE_SERIAL shell
```

Replace `DEVICE_SERIAL` with the actual serial shown by ADB.

### 🖆 Check Emulator Connections

List available devices:

```bash
adb devices -l
```

Emulators generally appear with identifiers such as:

```text
emulator-5554
```

Target a specific emulator:

```bash
adb -s emulator-5554 shell
```

If an emulator is missing, inspect the emulator process, Android Virtual Device configuration, and ADB server state.

### 🖆 Check ADB Server Port Conflicts

The ADB server normally listens on TCP port 5037.

A second ADB server instance or another process may interfere with the connection.

Inspect the port using the operating-system-specific commands described earlier.

Do not expose the ADB server port to untrusted networks.

# 🗁 ADB Troubleshooting Workflow

```mermaid
flowchart TD
    A["ADB is not working"] --> B["Verify Platform Tools installation"]
    B --> C{"Does adb version work?"}
    C -->|No| D["Install Platform Tools and configure PATH"]
    C -->|Yes| E["Enable USB or Wireless debugging"]
    E --> F["Connect Android device"]
    F --> G["Run adb devices -l"]
    G --> H{"What is the device state?"}
    H -->|No device| I["Check cable, USB port, drivers, and host detection"]
    H -->|Unauthorized| J["Unlock Android and accept RSA authorization"]
    H -->|Offline| K["Restart ADB server and reconnect device"]
    H -->|Device| L["Test required ADB command"]
    L --> M{"Does the command work?"}
    M -->|Yes| N["Document successful resolution"]
    M -->|No| O["Inspect command syntax, permissions, and logs"]
    D --> P["Verify ADB connection"]
    I --> P
    J --> P
    K --> P
    O --> P
    P --> G
```

# 🗁 Best Practices

* Download Platform Tools from the official Android developer website.
* Keep ADB updated.
* Use one consistent ADB installation.
* Enable USB debugging only when required.
* Authorize only trusted computers.
* Verify RSA fingerprints before accepting authorization.
* Use known-working data cables.
* Configure Linux udev rules correctly.
* Install manufacturer-supported Windows drivers when needed.
* Prefer authenticated Wireless debugging.
* Avoid exposing ADB over untrusted networks.
* Use explicit serial numbers when multiple devices are connected.
* Capture logs before changing system configuration.
* Protect ADB bug reports and diagnostic logs.
* Disable debugging access when the development or troubleshooting task is complete.

# 🗁 Common Mistakes

| Mistake | Why it is a problem |
|---|---|
| Installing ADB but not configuring PATH | The shell cannot locate the executable |
| Using a charging-only cable | USB data communication cannot be established |
| Forgetting USB debugging | Android does not expose normal USB ADB access |
| Ignoring the RSA authorization prompt | The computer remains unauthorized |
| Running multiple ADB installations | Different clients and servers may conflict |
| Assuming MTP and ADB are identical | They provide separate USB functions |
| Running ADB permanently with sudo | Can create conflicting server and key ownership |
| Using incorrect udev permissions | Linux may block access to the USB interface |
| Confusing pairing and connection ports | Wireless ADB uses separate pairing and connection details |
| Ignoring port 5037 conflicts | The ADB server may fail to start |
| Using `adb tcpip` on an untrusted network | Exposes debugging access to unnecessary network risk |
| Deleting RSA keys unnecessarily | Existing computer authorizations are invalidated |
| Assuming every command works in recovery mode | Recovery and sideload environments expose different capabilities |
| Sharing unrestricted bug reports | Diagnostic files may contain sensitive information |

# 🗁 Troubleshooting Checklist

* [ ] Record Android model and Android version.
* [ ] Record computer operating system.
* [ ] Record ADB Platform Tools version.
* [ ] Verify `adb version`.
* [ ] Check ADB executable location.
* [ ] Confirm PATH configuration.
* [ ] Check for multiple ADB installations.
* [ ] Enable Developer options.
* [ ] Enable USB debugging.
* [ ] Use a known-working data cable.
* [ ] Test another USB port.
* [ ] Unlock Android.
* [ ] Accept the RSA authorization prompt.
* [ ] Run `adb devices -l`.
* [ ] Identify whether the device is missing, unauthorized, offline, or online.
* [ ] Restart the ADB server.
* [ ] Inspect Windows Device Manager or Linux/macOS USB detection.
* [ ] Check Linux udev permissions if applicable.
* [ ] Check Windows ADB drivers if applicable.
* [ ] Inspect port 5037 if the server fails.
* [ ] Test another Android device.
* [ ] Test wireless debugging if supported.
* [ ] Verify command syntax and device permissions.
* [ ] Capture ADB diagnostic output.
* [ ] Review Android Logcat.
* [ ] Generate a bug report if necessary.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

ADB failures can originate from incorrect installation, PATH configuration, USB cables, device drivers, USB debugging settings, RSA authorization, server conflicts, wireless network configuration, or Android-side restrictions.

Begin by verifying Platform Tools installation and running `adb devices -l`. Identify the exact device state before changing configuration.

For USB problems, check the physical connection, operating-system device detection, and drivers. For authorization problems, accept or reset the RSA trust relationship. For offline devices, restart the ADB server and reconnect. For wireless debugging, verify pairing and connection addresses separately.

Use ADB tracing, Android Logcat, and bug reports to investigate advanced failures. Once communication is restored, verify the required command and document the resolution.

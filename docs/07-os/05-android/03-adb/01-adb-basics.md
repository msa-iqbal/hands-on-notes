# Android Debug Bridge (ADB) Basics

Android Debug Bridge (ADB) is a command-line tool that allows developers to communicate with Android devices, emulators, and Android system processes.

ADB is part of the Android SDK Platform-Tools package and provides an interface for application development, debugging, testing, and device administration.

With ADB, developers can:

* Connect to Android devices.
* Install and uninstall applications.
* Launch Android shell sessions.
* Transfer files.
* Inspect application processes.
* Collect system logs.
* Debug application failures.
* Execute Android system commands.
* Manage emulators and connected devices.

# 🗁 ADB Architecture

ADB uses a client-server architecture to manage communication between development computers and Android devices.

The main components are:

* **ADB Client:** Runs on the development computer and sends commands.
* **ADB Server:** Runs on the development computer and manages device connections.
* **ADB Daemon (adbd):** Runs on the Android device and receives commands.

### 🖆 ADB architecture

```mermaid
flowchart TD
    A[Developer] --> B[ADB Client]
    B --> C[ADB Server]
    C --> D[USB or TCP/IP]
    D --> E[ADB Daemon adbd]
    E --> F[Android Device]
    F --> G[Android Shell]
    F --> H[System Services]
    F --> I[Application Processes]
```

### 🖆 ADB client

The ADB client is the command-line interface used by developers.

Examples:

```bash
adb devices
adb install app.apk
adb shell
```

When a command is executed, the client communicates with the ADB server.

### 🖆 ADB server

The ADB server runs on the development computer.

Its responsibilities include:

* Managing connected Android devices.
* Maintaining communication channels.
* Forwarding commands.
* Managing device connection states.
* Coordinating ADB client requests.

The server normally listens on TCP port `5037` on the development computer.

### 🖆 ADB daemon

The ADB daemon, `adbd`, runs on the Android device.

Its responsibilities include:

* Receiving commands from the ADB server.
* Providing shell access.
* Supporting file transfers.
* Forwarding communication.
* Executing authorized debugging operations.

# 🗁 Installing ADB

ADB is distributed through Android SDK Platform-Tools.

Platform-Tools also includes utilities such as Fastboot.

### 🖆 Download Platform-Tools

Official download page:

<https://developer.android.com/tools/releases/platform-tools>

Select the package for your operating system:

* Windows.
* Linux.
* macOS.

### 🖆 Verify installation

After extracting the package, open a terminal in the Platform-Tools directory.

Run:

```bash
adb version
```

Example output:

```text
Android Debug Bridge version 1.0.41
Version 35.0.2-12147458
Installed as /path/to/platform-tools/adb
```

The displayed version depends on the installed Platform-Tools release.

### 🖆 Add ADB to PATH

Adding Platform-Tools to the system PATH allows ADB commands to run from any terminal directory.

Linux example:

```bash
export PATH="$PATH:$HOME/Android/Sdk/platform-tools"
```

To make the configuration persistent, add the export command to the appropriate shell configuration file, such as `.bashrc` or `.zshrc`.

Windows example:

1. Open Environment Variables.
2. Select the `Path` variable.
3. Add the Platform-Tools directory.
4. Save the changes.
5. Open a new terminal.

Verify:

```bash
adb version
```

# 🗁 Enabling USB Debugging

USB debugging allows an Android device to communicate with ADB through a USB connection.

It is a Developer Options feature.

### 🖆 Enable Developer Options

1. Open Android Settings.
2. Navigate to About Phone.
3. Locate Build Number.
4. Tap Build Number repeatedly until Developer Options are enabled.
5. Authenticate if requested.

The exact navigation may vary by manufacturer and Android version.

### 🖆 Enable USB debugging

1. Open Settings.
2. Navigate to Developer Options.
3. Find USB Debugging.
4. Enable the option.
5. Confirm the prompt.

### 🖆 USB debugging workflow

```mermaid
flowchart TD
    A[Open Android Settings] --> B[Enable Developer Options]
    B --> C[Open Developer Options]
    C --> D[Enable USB Debugging]
    D --> E[Connect USB Cable]
    E --> F[Accept RSA Authorization]
    F --> G[ADB Connection Available]
```

# 🗁 Connecting an Android Device

ADB supports USB and TCP/IP connections.

### 🖆 USB connection

Connect the Android device to the development computer using a USB cable that supports data transfer.

Check connected devices:

```bash
adb devices
```

Example output:

```text
List of devices attached
R58M123456A    device
```

The device identifier depends on the connected hardware.

### 🖆 ADB authorization

The first time a computer connects to an Android device, Android may display an RSA authorization prompt.

The user must approve the computer's debugging key.

The device may appear in different states:

| State | Meaning |
|---|---|
| `device` | Connected and authorized |
| `unauthorized` | Authorization has not been approved |
| `offline` | Device is detected but not ready for communication |
| No device listed | No available ADB connection |

### 🖆 Troubleshooting unauthorized devices

1. Unlock the Android device.
2. Check the USB debugging authorization prompt.
3. Approve the computer's RSA key.
4. Run `adb devices` again.

If necessary, use Developer Options to revoke USB debugging authorizations and reconnect.

# 🗁 ADB Server Management

The ADB server manages communication between the client and connected devices.

### 🖆 Start the ADB server

```bash
adb start-server
```

### 🖆 Stop the ADB server

```bash
adb kill-server
```

### 🖆 Restart the ADB server

```bash
adb kill-server
adb start-server
```

### 🖆 Check server communication

```bash
adb devices
```

ADB automatically starts the server when a client command requires it.

### 🖆 Server management workflow

```mermaid
flowchart TD
    A[ADB Command Executed] --> B{ADB Server Running?}
    B -->|Yes| C[Connect to Server]
    B -->|No| D[Start ADB Server]
    D --> C
    C --> E[Discover Devices]
    E --> F[Execute Requested Operation]
```

# 🗁 Essential ADB Commands

ADB provides many commands for common development and debugging tasks.

### 🖆 Display ADB version

```bash
adb version
```

### 🖆 Display connected devices

```bash
adb devices
```

### 🖆 Display detailed device information

```bash
adb devices -l
```

### 🖆 Restart ADB server

```bash
adb kill-server
adb start-server
```

### 🖆 Open Android shell

```bash
adb shell
```

### 🖆 Execute a shell command directly

```bash
adb shell pwd
```

### 🖆 Display Android properties

```bash
adb shell getprop
```

### 🖆 Display Android version

```bash
adb shell getprop ro.build.version.release
```

### 🖆 Display device model

```bash
adb shell getprop ro.product.model
```

### 🖆 Display device manufacturer

```bash
adb shell getprop ro.product.manufacturer
```

# 🗁 Selecting a Target Device

When multiple devices are connected, ADB needs to know which device should receive a command.

### 🖆 List available devices

```bash
adb devices -l
```

### 🖆 Target a device by serial number

```bash
adb -s R58M123456A shell
```

Replace the example serial number with the identifier returned by `adb devices`.

### 🖆 Target the only connected USB device

```bash
adb -d shell
```

### 🖆 Target the only connected emulator

```bash
adb -e shell
```

### 🖆 Device selection options

| Option | Purpose |
|---|---|
| `-s SERIAL` | Select a device by serial number |
| `-d` | Select a connected USB device |
| `-e` | Select a connected emulator |

When multiple devices match a selection option, ADB may report an error requiring an explicit serial number.

# 🗁 Opening the Android Shell

ADB provides shell access to the Android operating system.

### 🖆 Start an interactive shell

```bash
adb shell
```

The command opens a shell session on the Android device.

### 🖆 Execute a single command

```bash
adb shell ls /
```

### 🖆 Display the current directory

```bash
adb shell pwd
```

### 🖆 Display the current user

```bash
adb shell id
```

### 🖆 List root directories

```bash
adb shell ls -la /
```

### 🖆 Exit the shell

```bash
exit
```

### 🖆 Shell execution model

```mermaid
flowchart TD
    A[Development Terminal] --> B[ADB Client]
    B --> C[ADB Server]
    C --> D[Android adbd]
    D --> E[Android Shell]
    E --> F[Execute Command]
    F --> G[Return Output]
```

The shell normally runs with limited privileges. ADB shell access does not automatically provide root access.

# 🗁 ADB Over TCP/IP

ADB can communicate with Android devices over a network.

This is useful when USB connectivity is inconvenient.

Modern Android versions support Wireless Debugging, which uses a pairing workflow.

### 🖆 Traditional TCP/IP connection

On supported devices and configurations, a USB connection can be used to enable TCP/IP debugging.

```bash
adb tcpip 5555
```

Find the device IP address, then connect:

```bash
adb connect 192.168.1.100:5555
```

The IP address is an example and must be replaced with the device's actual network address.

### 🖆 Disconnect a network device

```bash
adb disconnect 192.168.1.100:5555
```

### 🖆 Wireless Debugging

On supported Android versions:

1. Enable Developer Options.
2. Open Developer Options.
3. Enable Wireless Debugging.
4. Select Pair device with pairing code.
5. Run the pairing command displayed by Android.
6. Enter the displayed pairing code.
7. Connect using the connection address shown in Wireless Debugging.

Example:

```bash
adb pair 192.168.1.100:37123
```

Then connect to the debugging endpoint:

```bash
adb connect 192.168.1.100:42567
```

The pairing and connection ports are examples. Android displays the actual values.

### 🖆 Wireless ADB architecture

```mermaid
flowchart TD
    A[Development Computer] --> B[ADB Client]
    B --> C[Wi-Fi Network]
    C --> D[Android Device]
    D --> E[ADB Daemon]
    E --> F[Android Shell and Debugging]
```

Wireless debugging should only be enabled on trusted networks and paired with computers that are authorized to access the device.

# 🗁 ADB Help and Documentation

ADB includes built-in help for discovering available commands and options.

### 🖆 Display general help

```bash
adb help
```

### 🖆 Display command-specific help

```bash
adb install --help
```

### 🖆 Official documentation

* ADB documentation: <https://developer.android.com/tools/adb>
* Platform-Tools: <https://developer.android.com/tools/releases/platform-tools>

# 🗁 Common ADB Problems

### 🖆 ADB command not found

Possible causes:

* Platform-Tools is not installed.
* ADB is missing from PATH.
* The terminal is using an outdated environment configuration.

Check:

```bash
adb version
```

### 🖆 No devices found

Possible causes:

* USB cable supports charging but not data transfer.
* USB debugging is disabled.
* USB drivers are missing on Windows.
* The device is not authorized.
* USB connection mode or port configuration is incorrect.

Check:

```bash
adb devices -l
```

### 🖆 Device unauthorized

Possible causes:

* The RSA authorization prompt was not accepted.
* The device is locked.
* The computer's debugging authorization has been revoked.

Reconnect the device and approve the authorization prompt.

### 🖆 ADB server connection failure

Restart the server:

```bash
adb kill-server
adb start-server
adb devices
```

### 🖆 Multiple devices error

Select the target explicitly:

```bash
adb -s DEVICE_SERIAL shell
```

### 🖆 Wireless connection failure

Check:

* Both devices are on a reachable network.
* Wireless Debugging is enabled.
* The correct pairing and connection ports are used.
* The computer and Android device can communicate.
* The connection has not been revoked or expired.

# 🗁 Practical Exercises

### 🖆 Exercise: Install and verify ADB

1. Download Android SDK Platform-Tools.
2. Extract the package.
3. Open a terminal in the extracted directory.
4. Run `adb version`.
5. Add Platform-Tools to PATH.
6. Run ADB from another directory.

### 🖆 Exercise: Connect an Android device

1. Enable Developer Options.
2. Enable USB Debugging.
3. Connect the device using a USB data cable.
4. Run `adb devices`.
5. Approve the RSA authorization prompt.
6. Confirm the device appears as `device`.

### 🖆 Exercise: Explore Android using ADB

Run these commands:

```bash
adb shell pwd
adb shell id
adb shell ls /
adb shell getprop ro.build.version.release
adb shell getprop ro.product.model
adb shell df -h
```

Record the device model, Android version, current shell identity, and available storage.

### 🖆 Exercise: Manage the ADB server

1. Stop the ADB server.
2. Start the server.
3. List connected devices.
4. Open an Android shell.
5. Execute a command.
6. Exit the shell.

```bash
adb kill-server
adb start-server
adb devices
adb shell
```

### 🖆 Exercise: Connect through Wireless Debugging

1. Enable Wireless Debugging.
2. Pair the development computer.
3. Connect using the displayed connection address.
4. Run `adb devices`.
5. Execute a shell command.
6. Disconnect the device.

# 🗁 Key Takeaways

* ADB is a command-line interface for communicating with Android devices.
* ADB uses a client-server-daemon architecture.
* The ADB client runs on the development computer.
* The ADB server manages device connections.
* The ADB daemon (`adbd`) runs on the Android device.
* Android SDK Platform-Tools provides the ADB executable.
* USB debugging enables USB-based development communication.
* RSA authorization controls which computers can debug a device.
* `adb devices` displays connected devices and their states.
* `adb shell` provides access to the Android command-line environment.
* ADB supports USB and network-based communication.
* Wireless Debugging provides a pairing-based network connection.

# 🗁 Knowledge Check

1. What is Android Debug Bridge?
2. What are the three main components of ADB?
3. What is the responsibility of the ADB server?
4. Which package provides the ADB executable?
5. What is USB debugging?
6. Why does Android display an RSA authorization prompt?
7. What does the `device` state indicate in `adb devices`?
8. What is the difference between `adb shell` and `adb shell command`?
9. How can you select a particular device when multiple devices are connected?
10. What is the purpose of `adb kill-server`?
11. How does Wireless Debugging establish an ADB connection?
12. Does ADB shell access automatically provide root privileges?

**You are ready to move on when:** you can install ADB, connect and authorize Android devices, manage the ADB server, select target devices, execute shell commands, and establish USB or wireless debugging connections.

# Android Debug Bridge Shell

The Android Debug Bridge (ADB) shell provides command-line access to an Android device's operating system environment.

Through the shell, developers can execute Linux commands, inspect system resources, manage files, examine processes, interact with Android services, and troubleshoot application behavior.

ADB shell access is particularly useful for understanding how Android operates internally because Android is built on a modified Linux kernel with its own userspace framework and system services.

# 🗁 Accessing the Android Shell

### 🖆 Open an interactive shell

```bash
adb shell
```

This opens a remote shell session on the selected Android device.

Example:

```text
generic_x86_64:/ $
```

The prompt indicates that commands are being executed on the Android device rather than the development computer.

### 🖆 Execute a single command

You can execute a command without opening an interactive shell.

```bash
adb shell ls /
```

### 🖆 Execute commands on a specific device

```bash
adb -s DEVICE_SERIAL shell
```

For example:

```bash
adb -s emulator-5554 shell
```

### 🖆 Exit the shell

```bash
exit
```

### 🖆 Shell execution workflow

```mermaid
flowchart TD
    A[Development Computer] --> B[ADB Client]
    B --> C[ADB Server]
    C --> D[Android ADB Daemon]
    D --> E[Android Shell]
    E --> F[Execute Shell Commands]
    F --> G[Return Command Output]
```

# 🗁 Understanding the Android Shell Environment

Android provides a command-line environment with utilities for system administration and application development.

The available commands depend on the Android version, device manufacturer, installed tools, and shell permissions.

### 🖆 Identify the current user

```bash
whoami
```

### 🖆 Display the current user ID

```bash
id
```

### 🖆 Display the current directory

```bash
pwd
```

### 🖆 Display the system hostname

```bash
hostname
```

### 🖆 Display the shell environment

```bash
echo $SHELL
```

### 🖆 Display environment variables

```bash
env
```

### 🖆 Display the command search path

```bash
echo $PATH
```

### 🖆 Display the operating system kernel information

```bash
uname -a
```

### 🖆 Inspect the kernel release

```bash
uname -r
```

These commands help identify the shell environment, user identity, command paths, and underlying kernel.

# 🗁 Working with Files and Directories

Android provides common Linux filesystem commands through its shell.

### 🖆 List directory contents

```bash
ls
```

### 🖆 List detailed directory information

```bash
ls -l
```

### 🖆 Include hidden files

```bash
ls -la
```

### 🖆 Display the current directory

```bash
pwd
```

### 🖆 Change directories

```bash
cd /storage/emulated/0
```

### 🖆 Move to the parent directory

```bash
cd ..
```

### 🖆 Create a directory

```bash
mkdir test-directory
```

### 🖆 Create nested directories

```bash
mkdir -p projects/android/demo
```

### 🖆 Create an empty file

```bash
touch example.txt
```

### 🖆 Copy a file

```bash
cp source.txt destination.txt
```

### 🖆 Move or rename a file

```bash
mv old-name.txt new-name.txt
```

### 🖆 Remove a file

```bash
rm example.txt
```

### 🖆 Remove an empty directory

```bash
rmdir test-directory
```

### 🖆 Remove a directory and its contents

```bash
rm -r test-directory
```

File operations are subject to Android filesystem permissions and security restrictions.

# 🗁 Inspecting Android Filesystem Paths

Android uses a structured filesystem containing system, vendor, application, runtime, and user-data directories.

### 🖆 Inspect the root directory

```bash
ls -la /
```

Common directories include:

| Directory | Purpose |
|---|---|
| `/system` | Android system components and framework files |
| `/system_ext` | System extensions |
| `/vendor` | Hardware-specific vendor components |
| `/product` | Product-specific system components |
| `/data` | Application data and mutable system data |
| `/storage` | Shared and external storage access points |
| `/apex` | APEX packages and mounted runtime components |
| `/proc` | Kernel and process information |
| `/sys` | Kernel device and subsystem interfaces |
| `/dev` | Device nodes |
| `/metadata` | Metadata partition mount point on supported devices |

The actual mount structure varies by Android release and device architecture.

### 🖆 Inspect system directories

```bash
ls -la /system
```

### 🖆 Inspect application data

```bash
ls -la /data
```

Access to private application data is restricted for ordinary shell users.

### 🖆 Inspect shared storage

```bash
ls -la /storage/emulated/0
```

This location commonly represents the primary user's shared internal storage.

# 🗁 Inspecting System Properties

Android exposes system configuration through property services.

The `getprop` command retrieves property values.

### 🖆 Display all properties

```bash
getprop
```

### 🖆 Read Android version

```bash
getprop ro.build.version.release
```

### 🖆 Read API level

```bash
getprop ro.build.version.sdk
```

### 🖆 Read device model

```bash
getprop ro.product.model
```

### 🖆 Read manufacturer

```bash
getprop ro.product.manufacturer
```

### 🖆 Read device architecture

```bash
getprop ro.product.cpu.abi
```

### 🖆 Inspect boot properties

```bash
getprop | grep ro.boot
```

### 🖆 Inspect build properties

```bash
getprop | grep ro.build
```

Property names and values depend on the device's Android build.

# 🗁 Managing Processes

Android runs Linux processes for applications, system services, and native components.

The shell provides commands for inspecting these processes.

### 🖆 List processes

```bash
ps
```

### 🖆 Display all processes

```bash
ps -A
```

### 🖆 Display detailed process information

```bash
ps -ef
```

The supported `ps` options vary across Android versions and implementations.

### 🖆 Search for a process

```bash
ps -A | grep system_server
```

### 🖆 Inspect process information

```bash
cat /proc/PID/status
```

Replace `PID` with the process ID.

### 🖆 Display CPU activity

```bash
top
```

### 🖆 Display memory information

```bash
cat /proc/meminfo
```

### 🖆 Display CPU information

```bash
cat /proc/cpuinfo
```

### 🖆 Process inspection workflow

```mermaid
flowchart TD
    A[ADB Shell] --> B[Execute ps]
    B --> C[Identify Process]
    C --> D[Obtain Process ID]
    D --> E[Inspect /proc/PID]
    E --> F[Analyze Process Information]
```

# 🗁 Working with Android Packages

Android provides package-management commands through the Package Manager shell interface.

The `pm` command allows developers to inspect and manage installed packages.

### 🖆 List installed packages

```bash
pm list packages
```

### 🖆 List system packages

```bash
pm list packages -s
```

### 🖆 List third-party packages

```bash
pm list packages -3
```

### 🖆 Search for a package

```bash
pm list packages | grep example
```

### 🖆 Display package details

```bash
dumpsys package com.example.app
```

### 🖆 Display package paths

```bash
pm path com.example.app
```

### 🖆 Clear application data

```bash
pm clear com.example.app
```

### 🖆 Disable a package for the current user

```bash
pm disable-user --user 0 com.example.app
```

### 🖆 Enable a package

```bash
pm enable com.example.app
```

Package-management operations can be restricted by package type, Android version, and system permissions.

# 🗁 Interacting with Android Activities

The Activity Manager shell interface provides commands for interacting with application components.

The `am` command is commonly used for launching activities, broadcasting intents, and controlling application processes.

### 🖆 Launch an activity

```bash
am start -n com.example.app/.MainActivity
```

### 🖆 Launch an application using its launcher intent

```bash
monkey -p com.example.app 1
```

### 🖆 Force-stop an application

```bash
am force-stop com.example.app
```

### 🖆 Display activity information

```bash
dumpsys activity activities
```

### 🖆 Display running application processes

```bash
dumpsys activity processes
```

### 🖆 Start an activity using an action

```bash
am start -a android.intent.action.VIEW
```

### 🖆 Start an activity with a URI

```bash
am start -a android.intent.action.VIEW -d https://example.com
```

The target application must be capable of handling the requested intent.

# 🗁 Working with Android Services

Android system services provide core operating-system functionality.

The `dumpsys` utility communicates with Android system services and displays diagnostic information.

### 🖆 List available services

```bash
dumpsys -l
```

### 🖆 Inspect the activity service

```bash
dumpsys activity
```

### 🖆 Inspect the package service

```bash
dumpsys package
```

### 🖆 Inspect the window service

```bash
dumpsys window
```

### 🖆 Inspect the power service

```bash
dumpsys power
```

### 🖆 Inspect the battery service

```bash
dumpsys battery
```

### 🖆 Inspect the connectivity service

```bash
dumpsys connectivity
```

### 🖆 Inspect the notification service

```bash
dumpsys notification
```

### 🖆 Inspect a service using a filtered command

```bash
dumpsys activity | grep Resumed
```

Output formats vary across Android releases.

# 🗁 Monitoring Logs from the Shell

Android provides logging facilities that developers can access through `logcat`.

### 🖆 Display system logs

```bash
logcat
```

### 🖆 Display recent logs

```bash
logcat -d
```

### 🖆 Clear log buffers

```bash
logcat -c
```

### 🖆 Display logs with timestamps

```bash
logcat -v time
```

### 🖆 Filter logs by tag

```bash
logcat -s ActivityManager
```

### 🖆 Filter error messages

```bash
logcat *:E
```

### 🖆 Display logs for a specific process

First identify the process ID:

```bash
pidof com.example.app
```

Then filter the logs:

```bash
logcat --pid=12345
```

Replace the example PID with the actual process ID.

### 🖆 Log monitoring workflow

```mermaid
flowchart TD
    A[Android Applications and Services] --> B[Android Logging System]
    B --> C[Log Buffers]
    C --> D[logcat]
    D --> E[Filter by Tag or Priority]
    E --> F[Analyze Events and Errors]
```

# 🗁 Inspecting Network Configuration

Android shell commands can inspect network interfaces, addresses, routes, and DNS configuration.

### 🖆 Display network interfaces

```bash
ip addr
```

### 🖆 Display routing table

```bash
ip route
```

### 🖆 Display network statistics

```bash
ip -s link
```

### 🖆 Inspect DNS properties

```bash
getprop | grep dns
```

### 🖆 Test network connectivity

```bash
ping -c 4 8.8.8.8
```

### 🖆 Inspect active network sockets

```bash
ss -tuln
```

Some network utilities may be unavailable or restricted depending on the Android build.

# 🗁 Inspecting Storage and Mount Information

Android uses Linux filesystem and mount mechanisms to manage storage.

### 🖆 Display mounted filesystems

```bash
mount
```

### 🖆 Inspect filesystem usage

```bash
df -h
```

### 🖆 Inspect block devices

```bash
ls -l /dev/block
```

Access to some block-device information may be restricted.

### 🖆 Inspect mount information

```bash
cat /proc/mounts
```

### 🖆 Inspect storage statistics

```bash
dumpsys diskstats
```

### 🖆 Display directory sizes

```bash
du -h -d 1 /storage/emulated/0
```

The supported `du` options depend on the Android shell utilities.

# 🗁 Understanding Android Shell Permissions

Android uses Linux user IDs, groups, filesystem permissions, and additional security mechanisms to isolate applications and protect system resources.

The ordinary ADB shell usually operates under the `shell` user rather than the root user.

### 🖆 Inspect current identity

```bash
id
```

### 🖆 Inspect file permissions

```bash
ls -l /data
```

### 🖆 Inspect SELinux status

```bash
getenforce
```

Typical output:

```text
Enforcing
```

### 🖆 Inspect SELinux security context

```bash
id -Z
```

### 🖆 Check whether root access is available

```bash
id
```

A root-enabled development build may allow:

```bash
adb root
```

This restarts the ADB daemon with root privileges only when the device build supports it.

On production devices, `adb root` is generally unavailable.

### 🖆 Android security model

```mermaid
flowchart TD
    A[ADB Client] --> B[ADB Daemon]
    B --> C[Shell User]
    C --> D[Linux User and Group Permissions]
    D --> E[SELinux Access Control]
    E --> F[Resource Access Decision]
```

# 🗁 Shell Scripting on Android

Shell scripts can automate repetitive operations on Android devices.

Android commonly includes a system shell based on `mksh`, although available interpreters and utilities can vary.

### 🖆 Create a shell script

Create a file named `device-info.sh`:

```bash
#!/system/bin/sh

echo "Android Device Information"

echo "Model:"
getprop ro.product.model

echo "Android Version:"
getprop ro.build.version.release

echo "API Level:"
getprop ro.build.version.sdk

echo "Kernel:"
uname -r

echo "Storage:"
df -h
```

### 🖆 Transfer the script to the device

From the development computer:

```bash
adb push device-info.sh /data/local/tmp/
```

### 🖆 Execute the script

```bash
adb shell sh /data/local/tmp/device-info.sh
```

### 🖆 Make the script executable

```bash
adb shell chmod +x /data/local/tmp/device-info.sh
```

### 🖆 Execute directly

```bash
adb shell /data/local/tmp/device-info.sh
```

Execution permissions and filesystem mount options may affect whether direct execution is supported.

### 🖆 Script execution workflow

```mermaid
flowchart TD
    A[Create Shell Script] --> B[Transfer with adb push]
    B --> C[Store in Device Directory]
    C --> D[Set Execute Permission]
    D --> E[Execute Script]
    E --> F[Collect Command Output]
```

# 🗁 Useful Android Shell Commands

| Command | Purpose |
|---|---|
| `whoami` | Display current user |
| `id` | Display user and group identifiers |
| `pwd` | Display current directory |
| `uname -a` | Display kernel information |
| `getprop` | Inspect Android properties |
| `setprop` | Request a system property change |
| `ls` | List directory contents |
| `cat` | Display file contents |
| `grep` | Search text |
| `find` | Search filesystem paths |
| `ps` | Inspect processes |
| `top` | Monitor process activity |
| `df` | Inspect filesystem capacity |
| `du` | Inspect directory usage |
| `ip` | Inspect network configuration |
| `pm` | Manage application packages |
| `am` | Interact with application components |
| `dumpsys` | Inspect Android system services |
| `logcat` | Read Android logs |
| `svc` | Interact with selected system services |
| `settings` | Inspect and modify Android settings |
| `wm` | Interact with window and display configuration |

The availability and permitted operations of these commands depend on the device and Android version.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore the Android shell

1. Connect an Android device using ADB.
2. Open an interactive shell.
3. Run `whoami` and `id`.
4. Inspect the shell environment using `env`.
5. Display kernel information using `uname -a`.
6. Navigate through the root filesystem.
7. Exit the shell.

### 🖆 Exercise: Inspect Android system properties

Run:

```bash
getprop ro.product.model
getprop ro.product.manufacturer
getprop ro.build.version.release
getprop ro.build.version.sdk
getprop ro.product.cpu.abi
getprop ro.build.fingerprint
```

Record the output and identify the Android device configuration.

### 🖆 Exercise: Inspect processes and memory

Run:

```bash
ps -A
top
cat /proc/meminfo
cat /proc/cpuinfo
```

Identify the Android system processes and inspect available memory.

### 🖆 Exercise: Explore Android services

Run:

```bash
dumpsys -l
dumpsys activity
dumpsys window
dumpsys power
dumpsys battery
```

Identify the information exposed by each system service.

### 🖆 Exercise: Manage application packages

Run:

```bash
pm list packages -3
pm path com.example.app
dumpsys package com.example.app
```

Replace the example package name with an installed application.

### 🖆 Exercise: Create a device information script

1. Create `device-info.sh` on your development computer.
2. Add commands for inspecting device properties.
3. Transfer the script using `adb push`.
4. Execute it through `adb shell`.
5. Review the output.

# 🗁 Key Takeaways

* `adb shell` opens a command-line session on an Android device.
* `adb shell COMMAND` executes individual commands remotely.
* Android provides Linux-style commands for filesystem, process, memory, and network inspection.
* `getprop` retrieves Android system properties.
* `pm` manages application packages.
* `am` interacts with application components and activities.
* `dumpsys` exposes diagnostic information from Android system services.
* `logcat` provides access to Android system and application logs.
* Android shell operations are governed by Linux permissions and SELinux.
* Shell scripts can automate device inspection and development tasks.

# 🗁 Knowledge Check

1. What is the difference between `adb shell` and `adb shell COMMAND`?
2. Which command displays the current shell user?
3. How can you inspect Android system properties?
4. What is the purpose of the `pm` command?
5. What is the difference between `pm` and `am`?
6. How can you inspect Android system services?
7. Which command displays Android logs?
8. How can you inspect the device's routing table?
9. What is the purpose of SELinux in Android?
10. Why does ordinary ADB shell access not automatically provide root privileges?
11. How can you transfer and execute a shell script on an Android device?
12. Which command displays mounted filesystems?

**You are ready to move on when:** you can navigate the Android shell, inspect system properties and processes, interact with Android services, manage application packages, analyze logs, and automate device inspection with shell scripts.

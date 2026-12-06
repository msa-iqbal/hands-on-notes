# System Initialization

System initialization is the process through which an operating system prepares its environment after the kernel has completed its initial startup.

During this stage, the kernel transitions from early boot operations to normal userspace execution. Essential services, device management, filesystems, networking, and other system components are initialized.

On Linux systems, the first userspace process is commonly `systemd`, although other initialization systems are also available.

# 🗁 System Initialization Fundamentals

### 🖆 What Is System Initialization?

System initialization is the sequence of operations that prepares an operating system for normal use.

Its responsibilities include:

* Starting the first userspace process.
* Mounting required filesystems.
* Initializing device management.
* Starting system services.
* Configuring networking.
* Preparing login environments.
* Establishing system targets or runlevels.

### 🖆 Position in the Boot Process

```mermaid
flowchart TD
    A["Power On"] --> B["BIOS or UEFI"]
    B --> C["Bootloader"]
    C --> D["Kernel Loading"]
    D --> E["Kernel Initialization"]
    E --> F["Root Filesystem Preparation"]
    F --> G["First Userspace Process"]
    G --> H["System Initialization"]
    H --> I["System Services"]
    I --> J["Login Manager"]
    J --> K["User Session"]
```

### 🖆 Kernel Space to User Space Transition

After kernel initialization, the kernel starts the first userspace process.

This process becomes the foundation of the normal userspace environment.

On many Linux distributions, the first process is `systemd`, with process ID 1.

Inspect it using:

```bash
ps -p 1 -o pid,ppid,comm,args
```

Example output:

```text
PID  PPID  COMMAND  COMMAND
1    0     systemd  /sbin/init
```

The exact command path and displayed name depend on the distribution.

# 🗁 The Init Process

### 🖆 What Is Init?

Init is the first userspace process started by the Linux kernel.

It is responsible for coordinating system startup and managing the userspace environment.

Traditionally, Linux systems used SysV init. Modern distributions commonly use systemd.

### 🖆 PID 1

PID 1 identifies the first userspace process.

It has special responsibilities, including:

* Adopting orphaned processes.
* Coordinating system initialization.
* Managing shutdown and reboot.
* Starting essential userspace services.

Inspect PID 1:

```bash
ps -p 1 -f
```

Inspect the executable:

```bash
readlink -f /proc/1/exe
```

### 🖆 Init Systems

Common Linux initialization systems include:

| Init system | Description |
|---|---|
| systemd | Modern service and system manager |
| SysVinit | Traditional runlevel-based initialization |
| OpenRC | Dependency-based service manager |
| runit | Lightweight service supervision system |
| s6 | Service supervision and process management framework |

Different distributions choose different initialization systems.

# 🗁 systemd Initialization

### 🖆 What Is systemd?

systemd is a system and service manager used by many Linux distributions.

It manages system startup, services, dependencies, logging integration, mounting, and other system resources.

Its main responsibilities include:

* Starting system services.
* Managing service dependencies.
* Handling system targets.
* Managing mount units.
* Managing socket activation.
* Coordinating shutdown.
* Integrating with other system components.

### 🖆 systemd Architecture

```mermaid
flowchart TD
    A["Linux Kernel"] --> B["systemd - PID 1"]
    B --> C["Basic System Initialization"]
    B --> D["Device Management"]
    B --> E["Mount Units"]
    B --> F["Service Units"]
    B --> G["Socket Units"]
    C --> H["System Target"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Login Services"]
    I --> J["User Session"]
```

### 🖆 Inspect systemd Version

```bash
systemctl --version
```

### 🖆 Inspect systemd Status

```bash
systemctl status
```

This displays an overview of the current system state.

### 🖆 Inspect the Default Target

```bash
systemctl get-default
```

The default target determines the system state that systemd attempts to reach during normal startup.

# 🗁 systemd Targets

### 🖆 What Is a Target?

A systemd target is a unit used to group other units and represent a particular system state.

Targets help coordinate system startup and organize service dependencies.

Examples include:

| Target | Purpose |
|---|---|
| `poweroff.target` | System shutdown |
| `rescue.target` | Rescue environment |
| `multi-user.target` | Multi-user non-graphical environment |
| `graphical.target` | Graphical login environment |
| `reboot.target` | System reboot |
| `emergency.target` | Minimal emergency environment |

### 🖆 Target Dependencies

Targets can depend on other units.

When systemd activates a target, it activates the units required by its dependency relationships.

A simplified example:

```mermaid
flowchart TD
    A["default.target"] --> B["multi-user.target"]
    B --> C["basic.target"]
    B --> D["network.target"]
    B --> E["sshd.service"]
    B --> F["cron.service"]
    A --> G["graphical.target"]
```

This is a conceptual illustration. Actual dependencies depend on the installed units and configuration.

### 🖆 List Available Targets

```bash
systemctl list-units --type=target
```

List installed target files:

```bash
systemctl list-unit-files --type=target
```

### 🖆 Change the Default Target

Set the system to boot into a non-graphical multi-user environment:

```bash
sudo systemctl set-default multi-user.target
```

Set the system to boot into a graphical environment:

```bash
sudo systemctl set-default graphical.target
```

Inspect the configured default:

```bash
systemctl get-default
```

# 🗁 System Services Initialization

### 🖆 What Are System Services?

System services are background programs that provide operating system functionality.

Examples include:

* SSH server.
* Network manager.
* Time synchronization.
* Scheduled task services.
* Logging services.
* Device management services.

### 🖆 Service Dependencies

Some services depend on other system components.

For example, a network-dependent application may require networking to be configured before it can operate correctly.

systemd uses dependency relationships and ordering directives to coordinate startup.

### 🖆 Inspect Service Startup

List active services:

```bash
systemctl list-units --type=service --state=running
```

List failed services:

```bash
systemctl --failed
```

Inspect an individual service:

```bash
systemctl status ssh
```

The service name may vary by distribution.

### 🖆 Start and Enable Services

Start a service immediately:

```bash
sudo systemctl start ssh
```

Enable a service at startup:

```bash
sudo systemctl enable ssh
```

Start and enable it together:

```bash
sudo systemctl enable --now ssh
```

# 🗁 Device Initialization

### 🖆 Device Detection

During startup, the kernel discovers hardware and initializes available device drivers.

Detected devices are represented through the kernel device model.

Examples include:

* Storage devices.
* Network interfaces.
* USB devices.
* Input devices.
* Display adapters.
* Audio devices.

### 🖆 udev Device Management

udev is the userspace device manager commonly used on Linux systems.

It receives device events from the kernel and manages device nodes and related rules.

Typical responsibilities include:

* Creating device nodes.
* Applying device permissions.
* Managing device naming.
* Triggering device-related rules.
* Creating symbolic links.

### 🖆 Inspect Device Events

Display block devices:

```bash
lsblk
```

Display PCI devices:

```bash
lspci
```

Display USB devices:

```bash
lsusb
```

Display kernel device information:

```bash
udevadm info --query=all --name=/dev/sda
```

The example device path must be replaced with an existing device.

# 🗁 Filesystem Initialization

### 🖆 Filesystem Mounting

The operating system mounts required filesystems during startup.

Common filesystems and mount points include:

| Mount point | Purpose |
|---|---|
| `/` | Root filesystem |
| `/boot` | Boot files |
| `/boot/efi` | EFI System Partition |
| `/home` | User data |
| `/var` | Variable system data |
| `/tmp` | Temporary files |

Not every system uses separate partitions for all these directories.

### 🖆 Filesystem Configuration

Linux uses `/etc/fstab` to define filesystems that should be mounted automatically.

Inspect the configuration:

```bash
cat /etc/fstab
```

Inspect currently mounted filesystems:

```bash
findmnt
```

### 🖆 Filesystem Check

Some filesystems may require consistency checks during startup.

The specific checking behavior depends on the filesystem, mount configuration, and distribution.

A filesystem check can identify and sometimes repair filesystem inconsistencies.

# 🗁 Network Initialization

### 🖆 Network Configuration

During system initialization, network management components configure available network interfaces.

Typical operations include:

* Detecting network interfaces.
* Activating interfaces.
* Configuring IP addresses.
* Configuring routing.
* Setting DNS resolvers.
* Establishing network connectivity.

### 🖆 Network Management Services

Common Linux network management components include:

| Component | Purpose |
|---|---|
| NetworkManager | Manages network connections |
| systemd-networkd | Provides network configuration |
| networking service | Traditional interface configuration on some distributions |
| systemd-resolved | Provides DNS resolution services |

The installed components depend on the Linux distribution.

### 🖆 Inspect Network Interfaces

```bash
ip link
```

Display IP addresses:

```bash
ip address
```

Display routing information:

```bash
ip route
```

Inspect NetworkManager:

```bash
systemctl status NetworkManager
```

# 🗁 Login Initialization

### 🖆 Console Login

A Linux system can provide text-based login terminals through getty services.

A getty process prepares a terminal and displays a login prompt.

After successful authentication, the system starts the user's shell or configured session.

### 🖆 Graphical Login

A graphical environment commonly uses a display manager.

Examples include:

* GDM.
* SDDM.
* LightDM.

The display manager provides graphical authentication and starts desktop sessions.

### 🖆 Login Process

```mermaid
flowchart TD
    A["System Initialization"] --> B["Login Service"]
    B --> C["Authentication"]
    C --> D{"Credentials Valid?"}
    D -->|Yes| E["Create User Session"]
    D -->|No| F["Return to Login"]
    E --> G["Start Shell or Desktop"]
```

# 🗁 Legacy SysV Initialization

### 🖆 What Is SysVinit?

SysVinit is a traditional Linux initialization system based on runlevels and startup scripts.

It uses scripts to start and stop system services in a defined sequence.

### 🖆 SysVinit Runlevels

Traditional SysVinit systems use runlevels to represent different operating modes.

| Runlevel | Traditional meaning |
|---|---|
| 0 | Halt |
| 1 | Single-user mode |
| 2 | Multi-user mode, distribution-dependent |
| 3 | Multi-user text mode |
| 4 | Usually unused or custom |
| 5 | Graphical multi-user mode |
| 6 | Reboot |

Runlevel meanings can vary between distributions.

### 🖆 SysVinit Startup Scripts

Common locations include:

```text
/etc/init.d/
/etc/rc0.d/
/etc/rc1.d/
/etc/rc2.d/
/etc/rc3.d/
/etc/rc4.d/
/etc/rc5.d/
/etc/rc6.d/
```

The `/etc/init.d/` directory contains service scripts on many SysVinit systems.

The `rc` directories contain links used to determine which scripts run at different runlevels.

### 🖆 systemd and SysVinit Comparison

| Feature | systemd | SysVinit |
|---|---|---|
| Startup model | Unit-based | Script-based |
| Configuration | Unit files | Init scripts |
| Dependency management | Explicit unit dependencies | Primarily script ordering |
| Parallel startup | Supported | More limited |
| Service supervision | Integrated | Usually external or script-based |
| System states | Targets | Runlevels |

# 🗁 System Initialization Troubleshooting

### 🖆 Failed Services

Inspect failed units:

```bash
systemctl --failed
```

Inspect a particular service:

```bash
systemctl status service_name
```

Read service logs:

```bash
journalctl -u service_name
```

### 🖆 Boot Logs

Inspect logs from the current boot:

```bash
journalctl -b
```

Inspect kernel messages:

```bash
journalctl -k -b
```

Inspect logs from the previous boot:

```bash
journalctl -b -1
```

Previous boot logs are available only when the system has retained them.

### 🖆 Analyze Boot Performance

systemd provides tools for analyzing startup time.

Display total startup time:

```bash
systemd-analyze
```

Display service startup durations:

```bash
systemd-analyze blame
```

Display the critical startup chain:

```bash
systemd-analyze critical-chain
```

Generate a boot timeline:

```bash
systemd-analyze plot > boot.svg
```

The generated SVG can be opened in a browser or image viewer.

### 🖆 Emergency and Rescue Modes

Rescue mode provides a limited environment for system maintenance.

Emergency mode provides an even more minimal environment.

These modes can help investigate:

* Filesystem mounting failures.
* Incorrect system configuration.
* Broken service dependencies.
* Failed startup services.
* Authentication or system access problems.

# 🗁 Practical System Initialization Investigation

### 🖆 Inspect the Init Process

```bash
ps -p 1 -o pid,ppid,comm,args
```

### 🖆 Inspect the Default Target

```bash
systemctl get-default
```

### 🖆 Inspect Failed Services

```bash
systemctl --failed
```

### 🖆 Inspect Boot Performance

```bash
systemd-analyze
```

```bash
systemd-analyze blame
```

### 🖆 Inspect Startup Logs

```bash
journalctl -b
```

### 🖆 Inspect Current System State

```bash
systemctl status
```

These commands provide a practical starting point for understanding system startup and diagnosing initialization problems.

# 🗁 Summary

System initialization prepares Linux for normal operation after kernel startup.

The major stages include:

* Starting the first userspace process.
* Managing system initialization through an init system.
* Activating system targets.
* Starting essential services.
* Initializing devices.
* Mounting filesystems.
* Configuring networking.
* Preparing login environments.

Modern Linux distributions commonly use systemd, while other systems may use SysVinit, OpenRC, runit, or s6.

Understanding system initialization is essential for service management, boot troubleshooting, performance analysis, and Linux system administration.

# 🗁 Further Learning

* [systemd Documentation](https://systemd.io/)
* [systemd Manual Pages](https://www.freedesktop.org/software/systemd/man/latest/)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [udev Documentation](https://www.freedesktop.org/software/systemd/man/latest/udev.html)
* [journalctl Manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

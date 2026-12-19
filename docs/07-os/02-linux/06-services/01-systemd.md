# systemd — Linux Service and System Manager

`systemd` is a system and service manager used by many modern Linux distributions.

It is responsible for initializing the system during boot, managing system services, tracking processes, coordinating system resources, and maintaining system state.

On systems that use systemd, it normally runs as the first userspace process with PID 1.

```bash
ps -p 1 -o pid,comm,args
```

Typical output:

```text
PID  COMMAND  COMMAND
1    systemd  /sbin/init
```

`systemd` provides a centralized framework for managing services and other system resources.

# 🗁 Understand What systemd Does

systemd performs several important operating system tasks:

* Initializes userspace during system startup.
* Starts and stops system services.
* Manages service dependencies.
* Monitors service processes.
* Handles system shutdown and reboot.
* Manages mount points and swap devices.
* Coordinates sockets and timers.
* Maintains system logs through `journald`.
* Manages resource allocation through control groups.
* Provides service activation and supervision.

For example, a Linux server may use systemd to manage:

* SSH server.
* Web server.
* Database server.
* Network services.
* Scheduled background tasks.
* System logging.

# 🗁 Understand the History of systemd

Traditional Unix-like systems commonly used SysVinit for initialization and service management.

SysVinit relied heavily on shell scripts and runlevels.

systemd introduced a more integrated approach with:

* Unit-based configuration.
* Dependency management.
* Parallel service startup.
* Process supervision.
* Socket activation.
* Centralized logging integration.
* Resource management integration.

Many modern distributions adopted systemd as their default initialization and service-management framework.

# 🗁 Understand PID 1

PID 1 is the first userspace process started by the Linux kernel.

On a systemd-based Linux distribution, PID 1 is normally systemd.

Inspect PID 1:

```bash
ps -p 1 -f
```

Inspect its executable:

```bash
readlink -f /proc/1/exe
```

Inspect its command line:

```bash
cat /proc/1/cmdline | tr '\0' ' '
```

PID 1 has special responsibilities:

* Initializes the userspace environment.
* Starts system services.
* Adopts orphaned processes.
* Reaps terminated child processes.
* Coordinates system shutdown.

Unlike ordinary processes, PID 1 has special signal-handling behavior.

# 🗁 Understand systemd Architecture

systemd is built around several cooperating components.

| Component | Responsibility |
|---|---|
| systemd | System and service manager |
| systemd-journald | System logging |
| systemd-logind | User sessions and seats |
| systemd-networkd | Network configuration |
| systemd-resolved | DNS resolution |
| systemd-timesyncd | Network time synchronization |
| systemd-udevd | Device event management |
| systemd-tmpfiles | Temporary and volatile file management |
| systemd-oomd | Userspace out-of-memory management |

Not every Linux distribution enables every component.

Some distributions use alternative networking, DNS, logging, or session-management services.

# 🗁 Understand the Unit Concept

systemd manages resources through objects called **units**.

A unit represents a resource or task that systemd can manage.

Examples include:

* Services.
* Mount points.
* Devices.
* Sockets.
* Timers.
* Swap devices.
* Targets.
* Automount points.
* Paths.

Each unit generally has a corresponding configuration file.

For example:

```text
nginx.service
```

represents an Nginx service.

Another example:

```text
home.mount
```

represents a mount point.

Unit files describe how resources should be configured, started, stopped, and related to other units.

# 🗁 Understand systemd Service Management

systemd provides the `systemctl` command to control the system manager and its units.

Check systemd status:

```bash
systemctl status
```

Display systemd version:

```bash
systemctl --version
```

Check whether systemd is running as PID 1:

```bash
ps -p 1 -o pid,comm
```

List running services:

```bash
systemctl list-units --type=service
```

List all installed service unit files:

```bash
systemctl list-unit-files --type=service
```

The distinction between loaded units and installed unit files is important:

* `list-units` displays units currently loaded into systemd's manager.
* `list-unit-files` displays installed unit definitions and their enablement state.

# 🗁 Understand Unit Types

systemd supports different unit types.

| Unit Extension | Purpose |
|---|---|
| `.service` | Service or process |
| `.socket` | IPC or network socket |
| `.target` | Group of units or synchronization point |
| `.mount` | Filesystem mount |
| `.automount` | Automount point |
| `.swap` | Swap device or file |
| `.timer` | Timer-based activation |
| `.path` | Path-based activation |
| `.device` | Kernel device |
| `.slice` | Resource-management group |
| `.scope` | Externally created process group |

Examples:

```text
ssh.service
sshd.socket
multi-user.target
home.mount
backup.timer
```

The actual names depend on the installed system configuration.

# 🗁 Understand Service Units

A `.service` unit describes a service process or task.

For example:

```text
nginx.service
```

A service unit can define:

* How the service starts.
* How the service stops.
* Which user executes it.
* Which dependencies it requires.
* Whether it starts automatically.
* How systemd tracks its process.
* What happens when it fails.

Inspect a service:

```bash
systemctl status nginx
```

Display its unit configuration:

```bash
systemctl cat nginx.service
```

View its complete unit properties:

```bash
systemctl show nginx.service
```

# 🗁 Understand Unit Dependencies

systemd uses dependency relationships to determine which units must be started, stopped, or activated together.

Important dependency directives include:

| Directive | Meaning |
|---|---|
| `Requires=` | Strong requirement dependency |
| `Wants=` | Weaker requirement dependency |
| `Requisite=` | Requires another unit to already be active |
| `BindsTo=` | Strong lifecycle binding |
| `PartOf=` | Propagates stop and restart operations |
| `Before=` | Ordering relationship |
| `After=` | Ordering relationship |
| `Conflicts=` | Declares conflicting units |

Dependencies and ordering are different concepts.

For example:

```ini
[Unit]
Requires=network.target
After=network.target
```

This expresses both a requirement and an ordering relationship.

`After=` alone does not cause the referenced unit to be started.

# 🗁 Understand systemd Targets

A target is a logical grouping and synchronization point for other units.

Targets are commonly used to represent system states.

Examples:

| Target | Purpose |
|---|---|
| `basic.target` | Basic system initialization |
| `multi-user.target` | Multi-user system environment |
| `graphical.target` | Graphical user environment |
| `network.target` | Network-related synchronization point |
| `network-online.target` | Network considered online |
| `rescue.target` | Rescue environment |
| `emergency.target` | Emergency environment |
| `shutdown.target` | Shutdown synchronization point |

Inspect the default target:

```bash
systemctl get-default
```

Set the default target:

```bash
sudo systemctl set-default multi-user.target
```

Set a graphical default:

```bash
sudo systemctl set-default graphical.target
```

Switch to another target immediately:

```bash
sudo systemctl isolate multi-user.target
```

Changing targets can affect running services and the graphical session.

# 🗁 Understand Service Activation

systemd can start services through different activation mechanisms.

**Direct activation**

A service starts during boot or when explicitly requested.

**Socket activation**

A socket unit listens for incoming connections and activates a corresponding service when needed.

**Timer activation**

A timer unit activates a service at a configured time or interval.

**Path activation**

A path unit monitors filesystem paths and activates a service when a configured condition occurs.

These mechanisms can reduce unnecessary background activity and improve service coordination.

# 🗁 Understand systemd Process Supervision

systemd tracks processes belonging to managed services.

It can monitor service state, apply restart policies, and terminate service processes when required.

For example:

```ini
[Service]
ExecStart=/usr/local/bin/application
Restart=on-failure
RestartSec=5
```

This configuration requests that systemd restart the service after certain failures, waiting five seconds before attempting another start.

systemd can use cgroups to track the processes associated with a service.

This allows it to manage an entire service process group rather than relying only on one PID.

# 🗁 Understand Service Restart Policies

A service can define what happens when its process exits.

Common `Restart=` values include:

| Value | Behavior |
|---|---|
| `no` | Do not automatically restart |
| `always` | Restart after process termination, subject to service-manager rules |
| `on-success` | Restart after successful exit |
| `on-failure` | Restart after failure |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort` | Restart after an uncaught signal |
| `on-watchdog` | Restart after watchdog expiration |

Example:

```ini
[Service]
ExecStart=/usr/local/bin/worker
Restart=on-failure
RestartSec=3
```

Restart behavior also depends on service type, exit status, start limits, and other unit settings.

# 🗁 Understand systemd and cgroups

systemd uses Linux control groups to organize and manage service processes.

Control groups can help control:

* CPU usage.
* Memory consumption.
* I/O resource usage.
* Process counts.
* Task grouping.

Inspect the cgroup hierarchy:

```bash
systemd-cgls
```

Inspect resource information for a service:

```bash
systemctl status nginx.service
```

Inspect a service's control-group properties:

```bash
systemctl show nginx.service -p ControlGroup
```

On cgroup v2 systems, the unified hierarchy is commonly mounted at:

```text
/sys/fs/cgroup
```

# 🗁 Understand systemd Boot Integration

During startup, the Linux kernel initializes hardware and kernel subsystems before executing the first userspace process.

On a systemd-based distribution, systemd becomes PID 1 and begins activating units.

A simplified startup sequence is:

1. Firmware initializes hardware.
2. Bootloader loads the Linux kernel.
3. Kernel initializes core subsystems.
4. Kernel starts the initial userspace process.
5. systemd starts as PID 1.
6. systemd activates required units and targets.
7. The system reaches its configured operating state.

Inspect boot timing:

```bash
systemd-analyze
```

Inspect service startup time:

```bash
systemd-analyze blame
```

Display the critical startup chain:

```bash
systemd-analyze critical-chain
```

Generate a boot performance plot:

```bash
systemd-analyze plot > boot.svg
```

# 🗁 Understand systemd Shutdown and Reboot

systemd coordinates system shutdown.

During shutdown, it stops services and processes, handles mount and swap units, and performs the requested system transition.

Reboot:

```bash
sudo systemctl reboot
```

Power off:

```bash
sudo systemctl poweroff
```

Halt:

```bash
sudo systemctl halt
```

Schedule a shutdown:

```bash
sudo shutdown -h +10
```

Cancel a scheduled shutdown:

```bash
sudo shutdown -c
```

These commands request system transitions through the operating system's shutdown mechanisms.

# 🗁 Understand systemd User Instances

systemd can manage both system-level and user-level services.

**System manager**

Manages system-wide services and resources.

Examples:

```bash
systemctl status ssh.service
```

**User manager**

Manages services belonging to an individual user session.

Examples:

```bash
systemctl --user status
```

List user services:

```bash
systemctl --user list-units --type=service
```

User service unit files are commonly stored in locations such as:

```text
~/.config/systemd/user/
```

System-level unit files are commonly stored in:

```text
/etc/systemd/system/
/usr/lib/systemd/system/
```

The exact vendor unit directory varies by distribution.

# 🗁 Understand systemd Configuration Locations

systemd loads unit definitions from several locations.

Common locations include:

| Directory | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-managed system units and overrides |
| `/run/systemd/system/` | Runtime unit configuration |
| `/usr/lib/systemd/system/` | Vendor-provided unit files on many distributions |
| `/lib/systemd/system/` | Vendor unit files on some distributions |
| `~/.config/systemd/user/` | User-specific unit files |

Administrator configuration normally takes precedence over vendor-provided configuration.

Inspect unit search paths:

```bash
systemd-analyze unit-paths
```

# 🗁 Understand systemd and Journald

systemd integrates with `systemd-journald`, which collects and stores system logs.

Inspect recent logs:

```bash
journalctl
```

Display logs from the current boot:

```bash
journalctl -b
```

Display logs for a specific service:

```bash
journalctl -u nginx.service
```

Follow logs continuously:

```bash
journalctl -f
```

`journalctl` is the command-line interface for querying the systemd journal.

Detailed logging concepts and journal management are covered in the journald documentation.

# 🗁 Understand systemd Troubleshooting

When a service fails to start, inspect its status first.

```bash
systemctl status nginx.service
```

Inspect detailed logs:

```bash
journalctl -u nginx.service -b
```

Validate unit files:

```bash
systemd-analyze verify /etc/systemd/system/example.service
```

Inspect dependency relationships:

```bash
systemctl list-dependencies nginx.service
```

Inspect service properties:

```bash
systemctl show nginx.service
```

Common problems include:

* Incorrect executable paths.
* Missing dependencies.
* Invalid unit-file syntax.
* Permission errors.
* Port conflicts.
* Incorrect user or group configuration.
* Missing environment variables.
* Application startup failures.

# 🗁 Understand systemd Alternatives

Although systemd is widely used, it is not the only Linux initialization and service-management system.

| System | Description |
|---|---|
| SysVinit | Traditional Unix-style initialization system |
| OpenRC | Dependency-based service manager |
| runit | Lightweight service supervision system |
| s6 | Process supervision and service management suite |
| dinit | Service manager and initialization system |

Different distributions select different approaches based on their design goals.

# 🗁 Practical Exercises

**Exercise: Identify PID 1**

```bash
ps -p 1 -o pid,comm,args
```

**Exercise: Check systemd version**

```bash
systemctl --version
```

**Exercise: Inspect system status**

```bash
systemctl status
```

**Exercise: List service units**

```bash
systemctl list-units --type=service
```

**Exercise: List installed service definitions**

```bash
systemctl list-unit-files --type=service
```

**Exercise: Inspect a service**

```bash
systemctl status ssh.service
```

**Exercise: Inspect a unit file**

```bash
systemctl cat ssh.service
```

**Exercise: Inspect unit properties**

```bash
systemctl show ssh.service
```

**Exercise: Inspect the default target**

```bash
systemctl get-default
```

**Exercise: Inspect system dependencies**

```bash
systemctl list-dependencies multi-user.target
```

**Exercise: Analyze boot performance**

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

**Exercise: Inspect system logs**

```bash
journalctl -b
```

**Exercise: Inspect the systemd cgroup hierarchy**

```bash
systemd-cgls
```

**Exercise: Inspect systemd unit search paths**

```bash
systemd-analyze unit-paths
```

# 🗁 Knowledge Check

1. What is systemd?
2. What is the responsibility of PID 1?
3. Why is systemd commonly used as the Linux init system?
4. What is a systemd unit?
5. What is the purpose of a `.service` unit?
6. What is the difference between `list-units` and `list-unit-files`?
7. What is a systemd target?
8. What is the difference between `Requires=` and `Wants=`?
9. What is the purpose of `After=`?
10. Does `After=` automatically start another unit?
11. What is socket activation?
12. What is timer activation?
13. How does systemd supervise service processes?
14. What is the purpose of `Restart=on-failure`?
15. How does systemd use cgroups?
16. What is the difference between system and user service managers?
17. Where are administrator-managed unit files commonly stored?
18. What is the purpose of `systemd-analyze`?
19. Which command displays logs for a specific service?
20. What is the difference between systemd and SysVinit?

# 🗁 Key Takeaways

* systemd is a system and service manager used by many modern Linux distributions.
* It normally runs as PID 1 on systemd-based systems.
* It manages services, targets, sockets, timers, mounts, and other units.
* Unit files define how systemd manages system resources.
* `systemctl` is the primary command-line interface for managing units.
* Targets represent logical system states and synchronization points.
* Dependency relationships determine service activation and ordering.
* systemd supervises processes and integrates with Linux cgroups.
* `systemd-journald` provides centralized system logging.
* systemd supports system-level and user-level service management.
* `systemd-analyze` helps investigate startup performance.
* systemd coordinates service shutdown and system power transitions.

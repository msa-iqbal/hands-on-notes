# Service Startup

Service startup is the process of initializing and launching background services when an operating system starts or when a service is explicitly requested.

Services provide essential operating-system and application functionality, including networking, authentication, logging, database access, remote connectivity, and application hosting.

Understanding service startup helps administrators control boot behavior, configure automatic execution, resolve startup failures, and improve system performance.

# 🗁 Service Startup Fundamentals

### 🖆 What Is Service Startup?

Service startup is the sequence of operations required to transition a service from an inactive state to an operational state.

It may involve:

* Reading service configuration.
* Checking dependencies.
* Creating a process.
* Allocating resources.
* Initializing application components.
* Establishing network connections.
* Opening communication interfaces.
* Reporting readiness to the service manager.

### 🖆 Automatic Versus Manual Startup

Services can start automatically or through explicit administrative requests.

| Startup Method | Description |
|---|---|
| Automatic startup | Starts according to configured boot or activation rules |
| Manual startup | Starts when an administrator or application requests it |
| On-demand startup | Starts when a request or event requires it |
| Scheduled startup | Starts according to a predefined schedule |
| Dependency-based startup | Starts as part of another service's dependency requirements |

### 🖆 Service Startup Responsibilities

The operating system or service manager is responsible for coordinating service startup.

Typical responsibilities include:

* Reading service definitions.
* Resolving dependencies.
* Determining startup order.
* Creating service processes.
* Monitoring startup completion.
* Recording startup failures.
* Applying restart policies.

# 🗁 Operating System Boot and Service Startup

### 🖆 Boot Sequence Overview

Service startup is part of the broader operating-system boot process.

A simplified Linux boot sequence is:

```mermaid
flowchart TD
    A["Power On"] --> B["Firmware Initialization"]
    B --> C["Bootloader"]
    C --> D["Linux Kernel"]
    D --> E["Init System"]
    E --> F["System Initialization"]
    F --> G["Start Required Services"]
    G --> H["User Login or System Ready"]
```

The exact sequence depends on the operating system, firmware configuration, and initialization system.

### 🖆 Linux Initialization

On modern Linux distributions using systemd, PID 1 is normally systemd.

It manages system initialization and coordinates the startup of services and other units.

Inspect PID 1:

```bash
ps -p 1 -o pid,comm,args
```

Inspect the default systemd target:

```bash
systemctl get-default
```

### 🖆 Windows Initialization

Windows uses the Service Control Manager (SCM) to manage Windows services.

During system startup, Windows initializes core components and starts services according to their configured startup types and dependencies.

### 🖆 macOS Initialization

macOS uses `launchd` to manage system and user processes.

It loads service definitions from property-list files and launches jobs according to their configuration and activation conditions.

# 🗁 Linux Service Startup Configuration

### 🖆 systemd Unit Files

systemd uses unit files to define how services and other managed resources behave.

Service unit files commonly contain sections such as:

* `[Unit]`
* `[Service]`
* `[Install]`

Example:

```ini
[Unit]
Description=Example Application Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/example-app
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 🖆 Unit File Locations

Common systemd unit file locations include:

| Directory | Purpose |
|---|---|
| `/usr/lib/systemd/system/` | Vendor-provided unit files on many distributions |
| `/lib/systemd/system/` | Vendor-provided unit files on some distributions |
| `/etc/systemd/system/` | Administrator-managed unit files and overrides |
| `~/.config/systemd/user/` | User-specific unit files |

The exact vendor directory depends on the distribution.

### 🖆 Enable a Service at Boot

Enabling a service configures its startup relationships according to its unit installation settings.

Example:

```bash
sudo systemctl enable nginx
```

Enable and start it immediately:

```bash
sudo systemctl enable --now nginx
```

### 🖆 Disable Automatic Startup

Disable automatic startup:

```bash
sudo systemctl disable nginx
```

Disable automatic startup and stop the running service:

```bash
sudo systemctl disable --now nginx
```

Disabling a service does not necessarily prevent it from being started manually or activated through another mechanism.

### 🖆 Inspect Startup Configuration

Check whether a service is enabled:

```bash
systemctl is-enabled nginx
```

Inspect its unit definition:

```bash
systemctl cat nginx
```

Inspect selected properties:

```bash
systemctl show nginx -p UnitFileState -p ActiveState -p SubState
```

# 🗁 systemd Startup Targets

### 🖆 What Is a Target?

A systemd target is a logical grouping of units used to coordinate system states and startup requirements.

Targets help organize service startup according to the desired system configuration.

Common targets include:

| Target | Purpose |
|---|---|
| `poweroff.target` | Shuts down the system |
| `rescue.target` | Provides a rescue environment |
| `multi-user.target` | Provides a non-graphical multi-user system |
| `graphical.target` | Provides a graphical login environment |
| `reboot.target` | Reboots the system |
| `default.target` | Represents the configured default target |

### 🖆 Default Target

Inspect the default target:

```bash
systemctl get-default
```

Set the default target:

```bash
sudo systemctl set-default multi-user.target
```

Set a graphical default target:

```bash
sudo systemctl set-default graphical.target
```

The selected target determines which units are pulled into the normal startup process.

### 🖆 Target Dependencies

Targets can include other targets and services through dependency relationships.

Inspect the multi-user target dependencies:

```bash
systemctl list-dependencies multi-user.target
```

Inspect the graphical target dependencies:

```bash
systemctl list-dependencies graphical.target
```

# 🗁 Service Startup Types

### 🖆 Simple Services

A simple service starts a process directly through `ExecStart=`.

Example:

```ini
[Service]
Type=simple
ExecStart=/usr/local/bin/example-app
```

The service manager considers the process started once the execution has been initiated.

### 🖆 Forking Services

A forking service starts a process that creates a child process and exits.

Example:

```ini
[Service]
Type=forking
ExecStart=/usr/local/bin/example-daemon
PIDFile=/run/example-daemon.pid
```

The service manager can use the PID file to identify the main daemon process.

### 🖆 Notify Services

A notify service communicates startup readiness to systemd through its notification mechanism.

Example:

```ini
[Service]
Type=notify
ExecStart=/usr/local/bin/example-app
NotifyAccess=main
```

The application must implement systemd notification support.

### 🖆 One-Shot Services

A one-shot service performs a task and exits.

Example:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/initialize-system
RemainAfterExit=yes
```

One-shot services are useful for initialization tasks and administrative operations.

### 🖆 Idle Services

An idle service delays execution until other active jobs have been dispatched.

Example:

```ini
[Service]
Type=idle
ExecStart=/usr/local/bin/example-task
```

This type is intended for specific ordering situations rather than general application startup.

# 🗁 Service Startup Ordering

### 🖆 Startup Dependencies

Services may depend on other services or system resources.

For example, a web application may require a database to be started first.

```ini
[Unit]
Description=Example Web Application
Requires=postgresql.service
After=postgresql.service

[Service]
Type=simple
ExecStart=/usr/local/bin/web-app
```

`Requires=` establishes a dependency, while `After=` establishes startup ordering.

They serve different purposes and are often used together.

### 🖆 Wants Versus Requires

systemd provides different dependency strengths.

| Directive | Behavior |
|---|---|
| `Wants=` | Adds a weaker dependency |
| `Requires=` | Establishes a stronger dependency |
| `After=` | Starts the unit after another unit |
| `Before=` | Starts the unit before another unit |
| `Conflicts=` | Defines units that cannot be active together |

An ordering relationship alone does not automatically pull another service into the startup transaction.

### 🖆 Parallel Startup

systemd can start independent services in parallel when their dependencies and ordering constraints allow it.

This can reduce overall boot time.

```mermaid
flowchart TD
    A["System Initialization"] --> B["Network Service"]
    A --> C["Logging Service"]
    A --> D["Device Management"]
    B --> E["Network Application"]
    C --> F["Application Monitoring"]
    D --> G["Device-Dependent Service"]
```

The diagram represents possible parallel execution. Actual startup behavior depends on unit dependencies and ordering.

# 🗁 On-Demand Service Startup

### 🖆 Socket Activation

Socket activation allows systemd to create a listening socket before launching the associated service.

The service starts when a connection arrives.

Benefits include:

* Reduced idle resource usage.
* Deferred process initialization.
* Early socket availability.
* Simplified coordination between dependent components.

### 🖆 Socket Unit Example

A simplified socket unit:

```ini
[Unit]
Description=Example Application Socket

[Socket]
ListenStream=8080

[Install]
WantedBy=sockets.target
```

Associated service unit:

```ini
[Unit]
Description=Example Application Service

[Service]
ExecStart=/usr/local/bin/example-app
```

The service must support systemd socket activation and use the socket passed to it.

### 🖆 Path Activation

A path unit can activate a service when a specified file or directory changes.

Example:

```ini
[Unit]
Description=Watch Example Directory

[Path]
PathModified=/var/lib/example/data.json
Unit=example-worker.service

[Install]
WantedBy=multi-user.target
```

Path activation is useful for file-driven workflows.

### 🖆 Timer Activation

systemd timers can activate services according to time-based schedules.

Example:

```ini
[Unit]
Description=Example Scheduled Task

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

The timer normally activates a corresponding service unit with the same base name.

# 🗁 Windows Service Startup

### 🖆 Windows Startup Types

Windows services support several startup configurations.

| Startup Type | Description |
|---|---|
| Automatic | Starts during system startup |
| Automatic (Delayed Start) | Starts after other automatic services have been initialized |
| Manual | Starts when requested or activated |
| Disabled | Cannot normally be started until reconfigured |

Exact available options depend on the Windows version and service configuration.

### 🖆 Inspect Service Startup Configuration

PowerShell:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode
```

Inspect one service:

```powershell
Get-CimInstance Win32_Service `
    -Filter "Name='Spooler'" |
    Select-Object Name, State, StartMode, StartName
```

### 🖆 Configure Automatic Startup

Using PowerShell:

```powershell
Set-Service -Name Spooler -StartupType Automatic
```

Configure manual startup:

```powershell
Set-Service -Name Spooler -StartupType Manual
```

Disable startup:

```powershell
Set-Service -Name Spooler -StartupType Disabled
```

### 🖆 Start a Windows Service

```powershell
Start-Service -Name Spooler
```

Inspect its status:

```powershell
Get-Service -Name Spooler
```

# 🗁 macOS Service Startup

### 🖆 launchd

macOS uses `launchd` to initialize system services and manage background jobs.

It supports:

* System daemons.
* User agents.
* Scheduled jobs.
* Socket-based activation.
* File-system event activation.

### 🖆 Launch Agent

A Launch Agent generally runs within a user's login session.

Common location:

```text
~/Library/LaunchAgents/
```

### 🖆 Launch Daemon

A Launch Daemon is generally used for system-level background tasks.

Common location:

```text
/Library/LaunchDaemons/
```

Apple-provided system service definitions are also stored in system-managed locations.

### 🖆 Inspect launchd Jobs

List loaded jobs:

```bash
launchctl list
```

Inspect a job:

```bash
launchctl print gui/$(id -u)
```

Load a user Launch Agent:

```bash
launchctl bootstrap gui/$(id -u) \
    ~/Library/LaunchAgents/com.example.agent.plist
```

# 🗁 Startup Performance

### 🖆 Why Startup Performance Matters

Service startup contributes to total operating-system boot time.

A system with many unnecessary services may take longer to become fully operational.

Startup performance also affects application availability after a reboot.

### 🖆 Boot Analysis

systemd provides tools for analyzing boot performance.

Display total boot duration:

```bash
systemd-analyze
```

Display service startup times:

```bash
systemd-analyze blame
```

Display critical startup chains:

```bash
systemd-analyze critical-chain
```

Generate a boot process visualization:

```bash
systemd-analyze plot > boot-analysis.svg
```

### 🖆 Improving Startup Performance

Common optimization techniques include:

* Disabling unnecessary services.
* Using on-demand activation.
* Removing unnecessary dependencies.
* Parallelizing independent startup tasks.
* Reducing application initialization work.
* Avoiding excessive synchronous operations.
* Optimizing database initialization.
* Investigating slow network timeouts.

Service startup should be optimized without removing required system functionality.

# 🗁 Troubleshooting Startup Problems

### 🖆 Service Fails to Start

Inspect the service:

```bash
systemctl status nginx
```

Read startup logs:

```bash
sudo journalctl -u nginx -b
```

Validate its configuration using the application's own configuration-test command when available.

For Nginx:

```bash
sudo nginx -t
```

### 🖆 Dependency Failure

Inspect dependencies:

```bash
systemctl list-dependencies nginx
```

Check failed services:

```bash
systemctl --failed
```

Investigate the required service before attempting repeated restarts.

### 🖆 Port Conflict

Check listening sockets:

```bash
sudo ss -lntup
```

Identify whether another process already uses the required port.

### 🖆 Permission Problems

Inspect the service definition:

```bash
systemctl cat nginx
```

Check the executable and configuration permissions:

```bash
ls -l /usr/sbin/nginx
ls -l /etc/nginx/nginx.conf
```

Also inspect directory permissions and the service's configured execution identity.

### 🖆 Startup Timeout

Inspect timeout-related settings:

```bash
systemctl show nginx -p TimeoutStartUSec
```

Investigate whether the service is waiting for:

* Network connectivity.
* Database availability.
* External APIs.
* Storage devices.
* Application initialization.

Increasing the timeout without addressing the underlying problem may only delay failure detection.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Enabled Services

List enabled system services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Choose five services and document:

* Service name.
* Description.
* Startup configuration.
* Current state.
* Dependencies.

### 🖆 Exercise: Configure Automatic Startup

Choose a non-critical test service.

Enable it:

```bash
sudo systemctl enable nginx
```

Verify its startup configuration:

```bash
systemctl is-enabled nginx
```

Disable it afterward if the original configuration should be preserved.

### 🖆 Exercise: Analyze Boot Performance

Run:

```bash
systemd-analyze
```

Then inspect:

```bash
systemd-analyze blame
```

Identify the services that take the longest to initialize.

Investigate whether their startup time affects the critical boot path.

### 🖆 Exercise: Create a Custom Startup Service

Create a unit file:

```ini
[Unit]
Description=Hands-on-Notes Startup Example
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/logger "Hands-on-Notes startup task executed"

[Install]
WantedBy=multi-user.target
```

Save it as:

```text
/etc/systemd/system/hands-on-startup.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start the service:

```bash
sudo systemctl start hands-on-startup.service
```

Verify its log:

```bash
journalctl -t logger
```

Clean up the test unit:

```bash
sudo systemctl disable --now hands-on-startup.service
sudo rm /etc/systemd/system/hands-on-startup.service
sudo systemctl daemon-reload
```

# 🗁 Key Takeaways

* Service startup initializes and launches background services.
* Service startup is part of the operating-system boot process.
* systemd uses unit files and targets to coordinate Linux service startup.
* Enabling a service configures automatic startup but does not necessarily start it immediately.
* Dependency directives control startup requirements and ordering.
* systemd supports simple, forking, notify, oneshot, and idle service types.
* Socket, path, and timer activation allow services to start on demand.
* Windows uses the Service Control Manager to manage service startup.
* macOS uses launchd to manage system and user background jobs.
* Boot analysis tools help identify startup bottlenecks.
* Proper startup configuration improves availability, performance, and operational reliability.

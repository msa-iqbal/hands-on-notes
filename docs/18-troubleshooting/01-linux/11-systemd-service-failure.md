# Systemd Service Failure in Linux

Systemd is the service and system manager used by most modern Linux distributions. It initializes the system during boot, manages background services, handles dependencies, monitors processes, and controls system states.

A systemd service failure occurs when a service cannot start, unexpectedly terminates, fails a dependency, exceeds a timeout, or enters a failed state.

This guide explains how to diagnose systemd service failures, investigate unit configurations, interpret logs, resolve dependency problems, and restore services safely.

# 🗁 Understanding Systemd

Systemd is responsible for managing system initialization and services.

Its primary responsibilities include:

* Starting services during system boot.
* Managing service dependencies and startup ordering.
* Monitoring service processes.
* Restarting services according to configured policies.
* Managing system targets.
* Mounting filesystems.
* Managing sockets, timers, devices, and other system resources.
* Collecting service logs through the systemd journal.

Check the systemd version:

```bash
systemctl --version
```

Check whether systemd is the active init system:

```bash
ps -p 1 -o comm=
```

On a typical systemd-based Linux distribution, the output is:

```text
systemd
```

# 🗁 Understanding Systemd Architecture

Systemd manages several types of units. Each unit represents a system resource or object.

Common unit types include:

| Unit type | Extension | Purpose |
|---|---|---|
| Service | `.service` | Manages background processes |
| Socket | `.socket` | Manages socket-based activation |
| Target | `.target` | Groups units into system states |
| Mount | `.mount` | Manages filesystem mount points |
| Automount | `.automount` | Manages on-demand filesystem mounting |
| Timer | `.timer` | Schedules activation of units |
| Path | `.path` | Monitors filesystem paths |
| Device | `.device` | Represents kernel devices |
| Slice | `.slice` | Organizes processes into resource groups |
| Scope | `.scope` | Represents externally created process groups |

A simplified systemd architecture:

```mermaid
flowchart TD
    A["Linux Kernel"] --> B["PID 1: systemd"]
    B --> C["Unit Manager"]
    C --> D["Service Units"]
    C --> E["Target Units"]
    C --> F["Socket Units"]
    C --> G["Mount Units"]
    C --> H["Timer Units"]
    C --> I["Device Units"]
    B --> J["Journal"]
    B --> K["Dependency Management"]
    B --> L["Process and Resource Management"]
```

# 🗁 Understand Systemd Service States

A service can have different states depending on its current execution status.

| State | Meaning |
|---|---|
| `active (running)` | Service process is running |
| `active (exited)` | Service completed successfully without a persistent process |
| `active (waiting)` | Service is active and waiting for an event |
| `inactive (dead)` | Service is not running |
| `activating` | Service is starting |
| `deactivating` | Service is stopping |
| `failed` | Service encountered an error |
| `maintenance` | Service requires maintenance or intervention |

Check a service state:

```bash
systemctl is-active nginx.service
```

Check whether it is enabled:

```bash
systemctl is-enabled nginx.service
```

These commands report different information:

* `is-active` checks the current runtime state.
* `is-enabled` checks whether the unit is configured for automatic activation.

A service can be active but disabled, or inactive but enabled.

# 🗁 Locate Systemd Unit Files

Systemd loads unit files from several directories.

Common locations include:

| Directory | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created and overridden units |
| `/run/systemd/system/` | Runtime-generated units |
| `/usr/lib/systemd/system/` | Distribution and package-provided units on many distributions |
| `/lib/systemd/system/` | Package-provided units on some Debian-based systems |

List installed service units:

```bash
systemctl list-unit-files --type=service
```

Locate a particular service:

```bash
systemctl show nginx.service -p FragmentPath
```

Display the complete unit definition and applicable drop-ins:

```bash
systemctl cat nginx.service
```

Inspect the unit search path:

```bash
systemd-analyze unit-paths
```

The exact unit directories depend on the distribution and its filesystem layout.

# 🗁 Inspect a Failed Systemd Service

When a service fails, begin with its status.

```bash
systemctl status nginx.service
```

For detailed output:

```bash
systemctl status nginx.service --full --no-pager
```

Inspect the service's current state:

```bash
systemctl show nginx.service -p ActiveState -p SubState -p Result
```

Inspect the main process:

```bash
systemctl show nginx.service -p MainPID -p ExecMainPID -p ExecMainStatus
```

Important properties:

| Property | Description |
|---|---|
| `ActiveState` | Overall service state |
| `SubState` | More specific runtime state |
| `Result` | Result of the most recent service execution |
| `MainPID` | Main process ID |
| `ExecMainStatus` | Exit status of the main process |
| `ExecMainCode` | Process termination information |
| `FragmentPath` | Main unit-file location |

These properties help distinguish startup failures from application crashes and unsuccessful shutdowns.

# 🗁 Inspect Systemd Journal Logs

The systemd journal collects logs from services, the kernel, and other system components.

Inspect logs for a service:

```bash
sudo journalctl -u nginx.service
```

Display the latest entries:

```bash
sudo journalctl -u nginx.service -n 100
```

Display logs from the current boot:

```bash
sudo journalctl -b -u nginx.service
```

Display logs from the previous boot:

```bash
sudo journalctl -b -1 -u nginx.service
```

Follow logs continuously:

```bash
sudo journalctl -u nginx.service -f
```

Display only error-priority messages:

```bash
sudo journalctl -u nginx.service -p err
```

Display logs with detailed timestamps:

```bash
sudo journalctl -u nginx.service -o short-iso
```

Display all logs from the current boot with high-priority messages:

```bash
sudo journalctl -b -p warning
```

Useful journal priority levels:

| Priority | Name | Meaning |
|---|---|---|
| 0 | emerg | System is unusable |
| 1 | alert | Immediate action required |
| 2 | crit | Critical condition |
| 3 | err | Error condition |
| 4 | warning | Warning condition |
| 5 | notice | Normal but significant event |
| 6 | info | Informational message |
| 7 | debug | Debugging information |

When investigating a failed service, correlate the systemd messages with application logs. The first failure message is often more useful than the final generic failure notification.

# 🗁 Understand Systemd Unit Dependencies

Systemd uses dependencies to determine which units must be activated and in what order.

Important dependency directives:

| Directive | Purpose |
|---|---|
| `Requires=` | Pulls in required units |
| `Wants=` | Pulls in recommended units without strict failure propagation |
| `Requisite=` | Requires another unit to already be active |
| `BindsTo=` | Establishes a stronger dependency relationship |
| `PartOf=` | Propagates stop and restart operations |
| `After=` | Defines startup ordering |
| `Before=` | Defines reverse startup ordering |
| `Conflicts=` | Defines mutually exclusive units |

Inspect dependencies:

```bash
systemctl list-dependencies nginx.service
```

Inspect reverse dependencies:

```bash
systemctl list-dependencies --reverse nginx.service
```

Inspect selected dependency properties:

```bash
systemctl show nginx.service -p Requires -p Wants -p After -p Before
```

An important distinction:

* `After=` controls ordering. It does not automatically start the referenced unit.
* `Requires=` pulls in another unit but does not independently guarantee ordering.
* Combining `Requires=` and `After=` can express both dependency and startup-order requirements.

Example:

```ini
[Unit]
Description=Example Web Application
Requires=network.target
After=network.target
```

This declares a requirement on `network.target` and ensures the application is ordered after it.

# 🗁 Troubleshoot Failed Dependencies

A service may fail because another required unit cannot start.

Inspect the service status:

```bash
systemctl status example.service
```

Look for messages indicating dependency failures.

Inspect the dependency tree:

```bash
systemctl list-dependencies example.service
```

Check the suspected dependency:

```bash
systemctl status network.target
```

Inspect its journal:

```bash
sudo journalctl -b -u network.target
```

Check failed units across the system:

```bash
systemctl --failed
```

Display failed service units:

```bash
systemctl --failed --type=service
```

Investigate the original failed dependency before attempting to restart the dependent service.

# 🗁 Understand Systemd Targets

Targets group related units and represent system states or operational milestones.

Common targets:

| Target | Purpose |
|---|---|
| `default.target` | Default system startup target |
| `multi-user.target` | Multi-user system with services |
| `graphical.target` | Graphical user environment |
| `rescue.target` | Basic rescue environment |
| `emergency.target` | Minimal emergency environment |
| `network.target` | Network stack startup milestone |
| `network-online.target` | Network readiness milestone |
| `basic.target` | Basic system initialization |
| `local-fs.target` | Local filesystem mounting milestone |
| `remote-fs.target` | Remote filesystem mounting milestone |

Display the default target:

```bash
systemctl get-default
```

Change the default target when intentionally modifying the system's boot mode:

```bash
sudo systemctl set-default multi-user.target
```

Restore graphical startup when required:

```bash
sudo systemctl set-default graphical.target
```

Switch to another target immediately:

```bash
sudo systemctl isolate multi-user.target
```

Changing or isolating targets can stop other services and alter the current system environment. Use these commands only when the operational impact is understood.

# 🗁 Understand Systemd Service Types

The `Type=` directive defines how systemd determines whether a service has started successfully.

Common types:

| Type | Description |
|---|---|
| `simple` | Main process starts directly |
| `exec` | Startup succeeds after the executable is invoked successfully |
| `forking` | Parent process forks and exits |
| `oneshot` | Runs a command that completes |
| `notify` | Application sends a readiness notification |
| `idle` | Delays execution until other jobs have been dispatched |

Example using `simple`:

```ini
[Service]
Type=simple
ExecStart=/usr/local/bin/example-server
```

Example using `oneshot`:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/prepare-application
RemainAfterExit=yes
```

Example using `notify`:

```ini
[Service]
Type=notify
ExecStart=/usr/local/bin/example-server
NotifyAccess=main
```

The application must support systemd notification for `Type=notify` to work correctly.

An incorrect service type can produce misleading startup behavior, unexpected timeouts, or failed states.

# 🗁 Troubleshoot ExecStart Failures

The `ExecStart=` directive specifies the command systemd executes to start the service.

Inspect the configured startup command:

```bash
systemctl show example.service -p ExecStart
```

Display the unit definition:

```bash
systemctl cat example.service
```

Verify that the executable exists:

```bash
ls -l /usr/local/bin/example-server
```

Check executable permissions:

```bash
test -x /usr/local/bin/example-server && echo "Executable" || echo "Not executable"
```

Inspect the executable format and architecture:

```bash
file /usr/local/bin/example-server
```

Common `ExecStart` failures include:

* Executable does not exist.
* Executable lacks execute permission.
* Invalid command-line arguments.
* Incorrect interpreter path in a script.
* Missing shared libraries.
* Incorrect working directory.
* Missing environment variables.

Check shared library dependencies for an appropriate dynamically linked executable:

```bash
ldd /usr/local/bin/example-server
```

Do not run `ldd` on untrusted executables. For untrusted binaries, inspect dependencies using safer static inspection tools such as `readelf`.

Correct the actual startup problem before restarting the service.

# 🗁 Understand ExecStartPre and ExecStartPost

Systemd supports commands that execute before and after the primary service command.

| Directive | Purpose |
|---|---|
| `ExecStartPre=` | Runs before the main startup command |
| `ExecStart=` | Starts the main service |
| `ExecStartPost=` | Runs after the main startup command |
| `ExecReload=` | Defines the reload operation |
| `ExecStop=` | Defines the stop operation |
| `ExecStopPost=` | Runs after stopping |

Example:

```ini
[Service]
Type=simple
ExecStartPre=/usr/local/bin/check-configuration
ExecStart=/usr/local/bin/example-server
ExecStartPost=/usr/local/bin/register-service
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/bin/kill -TERM $MAINPID
```

A failure in a required pre-start command can prevent the main service from starting.

Inspect the journal for the specific command that failed.

# 🗁 Understand Restart Policies

Systemd can automatically restart services based on their configured restart policy.

Common `Restart=` values:

| Value | Behavior |
|---|---|
| `no` | Never automatically restart |
| `on-success` | Restart after successful termination |
| `on-failure` | Restart after unsuccessful termination |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort` | Restart after an unhandled signal |
| `on-watchdog` | Restart after watchdog timeout |
| `always` | Restart after termination, subject to systemd rules and limits |

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5s
```

This configures a restart attempt after an unsuccessful service termination, with a five-second delay.

Inspect restart properties:

```bash
systemctl show example.service -p Restart -p RestartUSec
```

Automatic restarts can improve service availability, but they do not repair configuration errors, missing dependencies, or persistent application failures.

# 🗁 Troubleshoot Start Rate Limits

Systemd limits repeated startup attempts to prevent services from entering endless restart loops.

Relevant settings include:

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=5
```

These settings limit how many start attempts are accepted during a configured interval.

Inspect the current service state:

```bash
systemctl status example.service
```

Inspect relevant properties:

```bash
systemctl show example.service -p StartLimitIntervalUSec -p StartLimitBurst
```

A common error is:

```text
Start request repeated too quickly.
```

After identifying and correcting the underlying problem, clear the recorded failed state:

```bash
sudo systemctl reset-failed example.service
```

Retry the service:

```bash
sudo systemctl start example.service
```

Increasing start limits without resolving the underlying failure can create repeated crashes and excessive log entries.

# 🗁 Understand Service Timeouts

Systemd monitors service startup and shutdown operations.

Relevant timeout directives:

| Directive | Purpose |
|---|---|
| `TimeoutStartSec=` | Maximum startup time |
| `TimeoutStopSec=` | Maximum shutdown time |
| `TimeoutAbortSec=` | Maximum time for abort handling |
| `RuntimeMaxSec=` | Maximum allowed service runtime |

Example:

```ini
[Service]
TimeoutStartSec=90s
TimeoutStopSec=30s
```

Inspect timeout properties:

```bash
systemctl show example.service -p TimeoutStartUSec -p TimeoutStopUSec
```

A timeout failure can result from:

* Slow initialization.
* Unavailable databases.
* Remote network dependencies.
* Application deadlocks.
* Incorrect service type.
* Resource exhaustion.

Investigate the startup process before increasing timeout values.

# 🗁 Understand Systemd Drop-In Overrides

A drop-in file allows administrators to modify selected unit settings without editing the original package-provided unit file.

Create an override:

```bash
sudo systemctl edit nginx.service
```

Systemd opens an editor for the override configuration.

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5s
```

Save and exit the editor.

Inspect the resulting configuration:

```bash
systemctl cat nginx.service
```

Reload unit definitions:

```bash
sudo systemctl daemon-reload
```

Restart the service:

```bash
sudo systemctl restart nginx.service
```

Drop-in files are normally stored under a directory such as:

```text
/etc/systemd/system/nginx.service.d/
```

Advantages of drop-in overrides:

* Preserve package-provided unit files.
* Reduce configuration conflicts during upgrades.
* Allow focused changes.
* Make administrator modifications easier to audit.

To remove an override, inspect its directory and remove only the intended drop-in file, then reload systemd.

# 🗁 Understand Systemd Daemon Reloading

Systemd maintains an internal representation of loaded unit definitions.

When a unit file changes, systemd may continue using the previously loaded configuration until it is instructed to reload the definitions.

Execute:

```bash
sudo systemctl daemon-reload
```

This command:

* Rereads systemd unit files.
* Reprocesses unit dependencies.
* Updates the manager's loaded configuration.

It does not restart every service.

After reloading, restart only the services that require the updated configuration:

```bash
sudo systemctl restart example.service
```

Inspect the loaded configuration:

```bash
systemctl cat example.service
```

# 🗁 Understand Service Masking

A masked service is prevented from being started through normal systemd activation.

Check its state:

```bash
systemctl is-enabled example.service
```

Inspect the unit location:

```bash
systemctl show example.service -p FragmentPath
```

Unmask a service only when there is a legitimate reason to restore its activation:

```bash
sudo systemctl unmask example.service
```

Start it:

```bash
sudo systemctl start example.service
```

Masking is stronger than disabling:

* `disable` removes automatic startup links.
* `mask` prevents normal activation by linking the unit to `/dev/null`.

Do not unmask intentionally restricted services without understanding the system's security and operational requirements.

# 🗁 Troubleshoot Systemd Socket Activation

Systemd can start a service automatically when an application receives a connection through a configured socket.

Inspect socket units:

```bash
systemctl list-units --type=socket
```

Check a particular socket:

```bash
systemctl status example.socket
```

Inspect socket configuration:

```bash
systemctl cat example.socket
```

A simple socket unit:

```ini
[Unit]
Description=Example Application Socket

[Socket]
ListenStream=9000
Accept=no

[Install]
WantedBy=sockets.target
```

A corresponding service unit can be activated when a connection arrives.

Common socket activation problems include:

* Port already in use.
* Incorrect socket path.
* Invalid socket permissions.
* Missing associated service.
* Incorrect `Accept=` configuration.
* Application not supporting socket activation.

Inspect listening sockets:

```bash
sudo ss -tulpn
```

Inspect socket logs:

```bash
sudo journalctl -u example.socket
```

# 🗁 Troubleshoot Systemd Timers

Systemd timers provide scheduled activation of services.

List timer units:

```bash
systemctl list-timers --all
```

Inspect a timer:

```bash
systemctl status example.timer
```

Display its unit configuration:

```bash
systemctl cat example.timer
```

Example timer:

```ini
[Unit]
Description=Run Example Maintenance Periodically

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
Unit=example.service

[Install]
WantedBy=timers.target
```

A corresponding service:

```ini
[Unit]
Description=Example Maintenance Task

[Service]
Type=oneshot
ExecStart=/usr/local/bin/example-maintenance
```

Enable and start the timer:

```bash
sudo systemctl enable --now example.timer
```

Inspect the next scheduled execution:

```bash
systemctl list-timers example.timer
```

Check execution logs:

```bash
sudo journalctl -u example.service
```

A timer may be active while its associated service fails. Always inspect both units.

# 🗁 Troubleshoot Systemd Mount Units

Systemd can manage filesystems through `.mount` and `.automount` units.

List mount units:

```bash
systemctl list-units --type=mount
```

Inspect a failed mount:

```bash
systemctl status data.mount
```

Inspect the mount definition:

```bash
systemctl cat data.mount
```

Common causes of mount-unit failures include:

* Missing disk partitions.
* Incorrect device identifiers.
* Filesystem errors.
* Missing mount directories.
* Incorrect filesystem types.
* Invalid mount options.
* Unavailable network storage.

Inspect block devices:

```bash
lsblk -f
```

Inspect filesystem identifiers:

```bash
sudo blkid
```

Inspect the mount table:

```bash
findmnt
```

Check relevant boot logs:

```bash
sudo journalctl -b | grep -i mount
```

Correct the underlying device or filesystem problem before repeatedly attempting to mount it.

# 🗁 Check Systemd Security Restrictions

Systemd supports service-level security controls that restrict access to system resources.

Examples include:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=` | Prevents gaining additional privileges through execution |
| `PrivateTmp=` | Provides a private temporary directory |
| `ProtectSystem=` | Restricts filesystem write access |
| `ProtectHome=` | Restricts access to home directories |
| `ReadOnlyPaths=` | Makes specified paths read-only |
| `ReadWritePaths=` | Defines permitted writable paths |
| `PrivateDevices=` | Restricts access to device nodes |
| `RestrictAddressFamilies=` | Limits allowed socket address families |

Example:

```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/example
```

An overly restrictive security configuration can prevent an application from accessing required files or resources.

Inspect the effective unit configuration:

```bash
systemctl cat example.service
```

Inspect journal messages for access-denied errors:

```bash
sudo journalctl -u example.service -b
```

Adjust restrictions carefully. Preserve security controls while granting only the access the application actually needs.

# 🗁 Analyze Systemd Startup Performance

Systemd provides tools for investigating startup performance and service ordering.

Display the total boot time:

```bash
systemd-analyze
```

Display services that took the longest to initialize:

```bash
systemd-analyze blame
```

Display the critical startup chain:

```bash
systemd-analyze critical-chain
```

Generate a boot timeline:

```bash
systemd-analyze plot > boot-analysis.svg
```

Inspect service verification issues:

```bash
systemd-analyze verify /etc/systemd/system/example.service
```

These tools help identify:

* Slow-starting services.
* Long-running initialization tasks.
* Dependency chains delaying startup.
* Unit configuration problems.
* Services contributing to boot delays.

A slow service is not necessarily a failed service. Use status and journal information to distinguish performance issues from actual failures.

# 🗁 Understand Systemd Emergency and Rescue Modes

Linux provides special systemd targets for recovering a system when normal startup fails.

**Rescue mode**

Rescue mode starts a minimal system environment with basic services and a maintenance shell.

```bash
sudo systemctl isolate rescue.target
```

**Emergency mode**

Emergency mode provides a more minimal environment for serious system recovery.

```bash
sudo systemctl isolate emergency.target
```

These commands change the current system state and may stop other services.

They are useful when:

* A critical filesystem cannot mount.
* A service prevents normal system operation.
* Boot configuration needs repair.
* System maintenance must be performed with minimal running services.

For remote systems, changing targets can terminate network services and disconnect administrative sessions. Prefer a recovery console or out-of-band access when possible.

# 🗁 Practical Example: Fix a Custom Systemd Service Failure

Suppose a custom application service fails to start.

The unit file is:

```ini
[Unit]
Description=Example Web Application
After=network.target

[Service]
Type=simple
User=example
WorkingDirectory=/opt/example
ExecStart=/opt/example/server
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Check its status:

```bash
systemctl status example.service
```

Inspect the logs:

```bash
sudo journalctl -u example.service -n 50
```

Suppose the journal reports:

```text
Failed at step CHDIR spawning /opt/example/server:
No such file or directory
```

The service cannot change into its configured working directory.

Inspect the directory:

```bash
ls -ld /opt/example
```

If the application was moved to `/srv/example`, the unit file contains an outdated path.

Edit the service:

```bash
sudo systemctl edit --full example.service
```

Update the working directory and executable path:

```ini
[Service]
Type=simple
User=example
WorkingDirectory=/srv/example
ExecStart=/srv/example/server
Restart=on-failure
```

Verify the new paths:

```bash
ls -ld /srv/example
ls -l /srv/example/server
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start the service:

```bash
sudo systemctl start example.service
```

Verify the result:

```bash
systemctl status example.service
```

Inspect the latest logs:

```bash
sudo journalctl -u example.service -n 30
```

This example demonstrates how a specific systemd error can reveal a configuration problem that is corrected by updating the actual service definition.

# 🗁 Systemd Troubleshooting Workflow

Follow a structured process when diagnosing systemd failures.

```mermaid
flowchart TD
    A["Systemd service problem"] --> B["Check systemctl status"]
    B --> C["Inspect failed units"]
    C --> D["Read journal logs"]
    D --> E["Identify failure category"]
    E --> F{"Unit configuration issue?"}
    F -->|Yes| G["Verify unit and executable paths"]
    F -->|No| H{"Dependency failure?"}
    H -->|Yes| I["Inspect and repair dependency"]
    H -->|No| J{"Resource or permission issue?"}
    J -->|Yes| K["Check resources and access controls"]
    J -->|No| L["Inspect application-specific errors"]
    G --> M["Reload unit definitions if changed"]
    I --> M
    K --> M
    L --> M
    M --> N["Start or restart service"]
    N --> O{"Service operational?"}
    O -->|Yes| P["Verify application and boot behavior"]
    O -->|No| D
```

# 🗁 Common Systemd Errors and Solutions

| Error | Possible cause | Investigation |
|---|---|---|
| `Unit not found` | Missing or incorrectly named unit | Check installed unit files |
| `Failed to start` | General startup failure | Inspect journal logs |
| `Dependency failed` | Required unit is unavailable | Inspect dependency tree |
| `Start request repeated too quickly` | Start-rate limit reached | Correct root cause and reset failed state |
| `Failed at step EXEC` | Missing or inaccessible executable | Inspect `ExecStart` |
| `Failed at step CHDIR` | Invalid working directory | Verify `WorkingDirectory` |
| `Timed out` | Startup or shutdown exceeded timeout | Inspect application behavior |
| `Address already in use` | Port conflict | Inspect listening sockets |
| `Permission denied` | Access-control problem | Check permissions and security policies |
| `Main process exited` | Application terminated | Inspect exit status and application logs |
| `Unit is masked` | Activation explicitly blocked | Investigate why it was masked |
| `Failed to reload` | Reload operation unsupported or failed | Inspect `ExecReload` and service documentation |

# 🗁 Useful Systemd Commands

| Command | Purpose |
|---|---|
| `systemctl status SERVICE` | Inspect service status |
| `systemctl start SERVICE` | Start a service |
| `systemctl stop SERVICE` | Stop a service |
| `systemctl restart SERVICE` | Restart a service |
| `systemctl reload SERVICE` | Reload application configuration |
| `systemctl enable SERVICE` | Enable automatic startup |
| `systemctl disable SERVICE` | Disable automatic startup |
| `systemctl enable --now SERVICE` | Enable and start a service |
| `systemctl is-active SERVICE` | Check runtime state |
| `systemctl is-enabled SERVICE` | Check enablement state |
| `systemctl cat SERVICE` | Display unit configuration |
| `systemctl show SERVICE` | Display unit properties |
| `systemctl list-units` | List loaded units |
| `systemctl list-unit-files` | List installed unit files |
| `systemctl --failed` | List failed units |
| `systemctl list-dependencies SERVICE` | Inspect dependencies |
| `systemctl reset-failed SERVICE` | Clear failed state |
| `systemctl daemon-reload` | Reload systemd unit definitions |
| `journalctl -u SERVICE` | Inspect service logs |
| `journalctl -b` | Inspect current boot logs |
| `systemd-analyze blame` | Inspect startup durations |
| `systemd-analyze critical-chain` | Inspect critical boot chain |
| `systemd-analyze verify FILE` | Verify a unit file |

Replace `SERVICE` and `FILE` with the actual service name and unit-file path.

# 🗁 Best Practices

* Identify the exact failed unit before making changes.
* Inspect `systemctl status` and journal logs together.
* Investigate the first meaningful error instead of repeatedly restarting a failed service.
* Understand the difference between service dependencies and startup ordering.
* Use drop-in overrides for administrator-specific modifications.
* Run `systemctl daemon-reload` after modifying unit files.
* Validate unit definitions before deploying changes.
* Use dedicated service accounts and minimum required permissions.
* Configure restart policies according to application behavior.
* Avoid excessive restart attempts when an application has a persistent fault.
* Monitor disk space, memory, process limits, and network availability.
* Preserve system security restrictions.
* Test service recovery after configuration changes.
* Verify application functionality rather than relying only on the active state.
* Document changes to production service configurations.

# 🗁 Troubleshooting Checklist

* [ ] Identify the exact systemd unit.
* [ ] Check the current service state.
* [ ] Inspect failed units with `systemctl --failed`.
* [ ] Review the service journal.
* [ ] Identify the first meaningful failure message.
* [ ] Verify the unit-file location and configuration.
* [ ] Check `ExecStart` and related startup commands.
* [ ] Verify service dependencies and startup ordering.
* [ ] Check the service type.
* [ ] Inspect environment variables and working directories.
* [ ] Check permissions and security restrictions.
* [ ] Investigate restart limits and timeout settings.
* [ ] Inspect socket or timer units if applicable.
* [ ] Check system resources and port conflicts.
* [ ] Correct the underlying problem.
* [ ] Reload systemd after unit-file changes.
* [ ] Restart or start the affected service.
* [ ] Verify the service state and application functionality.
* [ ] Confirm automatic startup if required.

# 🗁 Key Takeaways

Systemd failures can originate from unit-file errors, failed dependencies, invalid startup commands, resource constraints, access restrictions, timeout conditions, or application crashes.

Effective troubleshooting requires understanding both systemd's service-management behavior and the application being managed.

Start with `systemctl status`, inspect the journal, identify the root cause, and apply the smallest appropriate correction.

After making changes, reload unit definitions when necessary, start the service, and verify its actual functionality.

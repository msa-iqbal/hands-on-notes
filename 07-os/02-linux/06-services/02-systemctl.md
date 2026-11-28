# systemctl — Managing Linux Services and Units

`systemctl` is the primary command-line utility for interacting with the systemd service and system manager.

It allows administrators to start, stop, restart, reload, enable, disable, inspect, and troubleshoot systemd units.

It is commonly used for managing:

* System services.
* User services.
* Targets.
* Sockets.
* Timers.
* Mount points.
* Swap units.
* Other systemd-managed resources.

For example, a Linux administrator can use `systemctl` to manage SSH, Nginx, Apache, PostgreSQL, and other services.

# 🗁 Understand the systemctl Command

The general syntax is:

```bash
systemctl [OPTIONS] COMMAND [UNIT]
```

Examples:

```bash
systemctl status ssh.service
```

```bash
sudo systemctl start nginx.service
```

```bash
sudo systemctl stop nginx.service
```

```bash
sudo systemctl restart nginx.service
```

The `systemctl` command communicates with the systemd manager to perform the requested operation.

System-level operations generally require administrative privileges.

# 🗁 Check systemctl Version

Display the installed systemd version:

```bash
systemctl --version
```

Example output:

```text
systemd 255
+PAM +AUDIT +APPARMOR +IMA +SECCOMP
```

The exact version and compiled features depend on the Linux distribution.

# 🗁 Check system Manager Status

Display the overall system manager status:

```bash
systemctl status
```

This provides information about:

* System state.
* Running tasks.
* Failed units.
* Memory usage.
* Manager process information.

Check whether the system is operational:

```bash
systemctl is-system-running
```

Possible results include:

| State | Meaning |
|---|---|
| `running` | System is operating normally |
| `degraded` | Some units have failed |
| `starting` | System startup is in progress |
| `maintenance` | System is in a maintenance state |
| `offline` | Manager is not running |

The actual output depends on the current system state.

# 🗁 Check a Service Status

Use `status` to inspect a service.

```bash
systemctl status nginx.service
```

Example output:

```text
● nginx.service - A high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service)
     Active: active (running)
       Main PID: 1200 (nginx)
        Tasks: 5
       Memory: 8.5M
```

Important fields:

| Field | Meaning |
|---|---|
| Loaded | Whether the unit file is loaded |
| Active | Current activation state |
| Main PID | Main process ID |
| Tasks | Number of tasks in the service cgroup |
| Memory | Memory consumption |
| Description | Human-readable unit description |

Check whether a service is active:

```bash
systemctl is-active nginx.service
```

Check whether a service has failed:

```bash
systemctl is-failed nginx.service
```

Check whether a service unit is enabled:

```bash
systemctl is-enabled nginx.service
```

These commands provide concise state information suitable for shell scripts.

# 🗁 Start a Service

Use `start` to activate a service immediately.

```bash
sudo systemctl start nginx.service
```

Verify:

```bash
systemctl status nginx.service
```

Another example:

```bash
sudo systemctl start ssh.service
```

Starting a service does not automatically configure it to start during future system boots.

# 🗁 Stop a Service

Use `stop` to deactivate a running service.

```bash
sudo systemctl stop nginx.service
```

Verify:

```bash
systemctl status nginx.service
```

Stopping a service affects its current runtime state.

It does not necessarily prevent the service from starting again during the next boot.

# 🗁 Restart a Service

Use `restart` to stop and start a service.

```bash
sudo systemctl restart nginx.service
```

This is commonly used after changing application configuration.

For example:

```bash
sudo systemctl restart ssh.service
```

A restart may interrupt active connections or requests.

For production services, consider whether a reload is more appropriate.

# 🗁 Reload a Service

Use `reload` to request that a service reload its configuration without performing a complete restart.

```bash
sudo systemctl reload nginx.service
```

Not every service supports reload operations.

Check the unit configuration or application documentation to determine whether reload is supported.

For Nginx, a configuration test can be performed first:

```bash
sudo nginx -t
```

Then reload:

```bash
sudo systemctl reload nginx.service
```

This allows Nginx to apply configuration changes without a full service restart when supported.

# 🗁 Understand reload-or-restart

Use `reload-or-restart` to request a reload when supported, otherwise restart the service.

```bash
sudo systemctl reload-or-restart nginx.service
```

This is useful when the administrator wants systemd to select an available reload or restart operation.

Unlike `reload`, this command can still work when a service does not implement configuration reload.

# 🗁 Enable a Service

Use `enable` to configure a service to start automatically through its configured installation relationships.

```bash
sudo systemctl enable nginx.service
```

Verify:

```bash
systemctl is-enabled nginx.service
```

Enabling a service does not normally start it immediately.

Enable and start it in one operation:

```bash
sudo systemctl enable --now nginx.service
```

This is a common command during service installation and configuration.

# 🗁 Disable a Service

Use `disable` to remove the service's enablement links.

```bash
sudo systemctl disable nginx.service
```

Disable and stop it immediately:

```bash
sudo systemctl disable --now nginx.service
```

Disabling a service prevents its normal automatic activation through the removed enablement relationships.

It does not guarantee that the service cannot be started manually or activated through another dependency or mechanism.

# 🗁 Understand Enablement States

A service can have several enablement states.

| State | Meaning |
|---|---|
| enabled | Configured for automatic activation through installation links |
| disabled | Not enabled through those installation links |
| static | Has no normal installation configuration |
| indirect | Enablement is provided indirectly |
| masked | Unit is linked to `/dev/null` to prevent activation |
| generated | Created dynamically by a generator |
| transient | Created dynamically at runtime |
| alias | An alternative unit name |

Check the state:

```bash
systemctl is-enabled nginx.service
```

List service unit files:

```bash
systemctl list-unit-files --type=service
```

A disabled service can still be active.

An enabled service does not necessarily have to be running at the current moment.

# 🗁 Mask a Service

Masking prevents a unit from being started through systemd's normal unit activation mechanisms.

```bash
sudo systemctl mask nginx.service
```

Try to start it:

```bash
sudo systemctl start nginx.service
```

The operation should fail because the unit is masked.

Mask and stop a service:

```bash
sudo systemctl mask --now nginx.service
```

Masking is stronger than disabling.

Use it when a service must not be activated accidentally through normal systemd operations.

# 🗁 Unmask a Service

Use `unmask` to remove a systemd mask.

```bash
sudo systemctl unmask nginx.service
```

Verify:

```bash
systemctl is-enabled nginx.service
```

Unmasking does not automatically enable or start the service.

Start it when needed:

```bash
sudo systemctl start nginx.service
```

# 🗁 List Running Units

Display currently loaded active units:

```bash
systemctl list-units
```

Display active services:

```bash
systemctl list-units --type=service
```

Display inactive and active loaded services:

```bash
systemctl list-units --type=service --all
```

Display failed units:

```bash
systemctl --failed
```

Display only active units:

```bash
systemctl list-units --state=active
```

These commands are useful for identifying services that are running, stopped, or experiencing failures.

# 🗁 List Installed Service Unit Files

Display installed service definitions:

```bash
systemctl list-unit-files --type=service
```

Display only enabled service definitions:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Display disabled service definitions:

```bash
systemctl list-unit-files --type=service --state=disabled
```

This command examines installed unit files and their enablement states rather than only currently loaded units.

# 🗁 Inspect Unit Configuration

Use `cat` to display the main unit file and its drop-in configuration files.

```bash
systemctl cat nginx.service
```

This helps identify:

* Service executable paths.
* Startup configuration.
* Dependencies.
* Environment variables.
* Restart policies.
* Administrator overrides.

Inspect individual properties:

```bash
systemctl show nginx.service
```

Display selected properties:

```bash
systemctl show nginx.service -p ActiveState -p SubState -p MainPID
```

Display the unit description:

```bash
systemctl show nginx.service -p Description
```

# 🗁 Understand Unit Dependencies

Display the dependencies of a unit:

```bash
systemctl list-dependencies nginx.service
```

Display reverse dependencies:

```bash
systemctl list-dependencies --reverse nginx.service
```

Inspect dependencies recursively:

```bash
systemctl list-dependencies --all nginx.service
```

These commands help identify which units are required by a service and which units depend on it.

# 🗁 Manage System Targets

A systemd target groups units into a logical system state.

Display the default target:

```bash
systemctl get-default
```

Set the default target:

```bash
sudo systemctl set-default multi-user.target
```

Set graphical startup:

```bash
sudo systemctl set-default graphical.target
```

Switch immediately to a target:

```bash
sudo systemctl isolate multi-user.target
```

Inspect target dependencies:

```bash
systemctl list-dependencies graphical.target
```

Changing the active target can stop services that are not required by the new target.

# 🗁 Manage System Shutdown and Reboot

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

Enter rescue mode:

```bash
sudo systemctl rescue
```

Enter emergency mode:

```bash
sudo systemctl emergency
```

These operations affect the entire system and should be used with appropriate administrative planning.

# 🗁 Manage User Services

systemctl can also manage services belonging to the current user.

Display user manager status:

```bash
systemctl --user status
```

List user services:

```bash
systemctl --user list-units --type=service
```

Start a user service:

```bash
systemctl --user start example.service
```

Enable a user service:

```bash
systemctl --user enable example.service
```

Restart a user service:

```bash
systemctl --user restart example.service
```

User-level services are commonly defined in:

```text
~/.config/systemd/user/
```

The `--user` option communicates with the current user's systemd manager instead of the system manager.

# 🗁 Understand Daemon Reload

When a unit file changes, systemd may need to reload its configuration.

Use:

```bash
sudo systemctl daemon-reload
```

This instructs systemd to reread unit files and rebuild its configuration state.

For example:

```bash
sudo nano /etc/systemd/system/example.service
```

After saving the changes:

```bash
sudo systemctl daemon-reload
```

Then start or restart the service:

```bash
sudo systemctl restart example.service
```

`daemon-reload` does not restart every running service. It reloads the manager's unit configuration.

# 🗁 Understand Service Reload Versus Daemon Reload

These commands perform different operations.

| Command | Purpose |
|---|---|
| `systemctl reload nginx` | Requests that Nginx reload its application configuration |
| `systemctl daemon-reload` | Requests that systemd reread unit configuration files |

For example, after modifying an Nginx configuration file:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

After modifying a systemd service unit:

```bash
sudo systemctl daemon-reload
sudo systemctl restart example.service
```

Confusing these commands can lead to configuration changes not being applied as intended.

# 🗁 Manage Failed Units

List failed units:

```bash
systemctl --failed
```

Inspect a failed service:

```bash
systemctl status example.service
```

Inspect its logs:

```bash
journalctl -u example.service -b
```

After correcting the problem, restart the service:

```bash
sudo systemctl restart example.service
```

Reset the failed state when appropriate:

```bash
sudo systemctl reset-failed example.service
```

Reset all failed-unit states:

```bash
sudo systemctl reset-failed
```

Resetting the failed state does not repair the underlying problem. Investigate the failure before clearing its status.

# 🗁 Understand systemctl Command Options

Some frequently used options include:

| Option | Purpose |
|---|---|
| `--user` | Manage user-level units |
| `--system` | Manage system-level units |
| `--all` | Include inactive units in applicable listings |
| `--failed` | Display failed units |
| `--type=` | Filter by unit type |
| `--state=` | Filter by unit state |
| `--now` | Combine enable/disable operations with start/stop |
| `--no-pager` | Avoid opening output in a pager |
| `--no-block` | Return without waiting for an operation to complete |
| `--no-legend` | Omit column headings and explanatory legends |

Examples:

```bash
systemctl --no-pager status nginx.service
```

```bash
systemctl list-units --type=service --no-pager
```

```bash
systemctl list-units --type=service --state=running
```

# 🗁 Use systemctl in Shell Scripts

`systemctl` can be used in automation scripts to inspect service state and control services.

Example:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is running."
else
    echo "$SERVICE is not running."
fi
```

Save as:

```text
check-service.sh
```

Execute:

```bash
chmod +x check-service.sh
./check-service.sh
```

Another example:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if ! systemctl is-active --quiet "$SERVICE"; then
    echo "Starting $SERVICE..."
    sudo systemctl start "$SERVICE"
else
    echo "$SERVICE is already running."
fi
```

The `--quiet` option suppresses normal command output, allowing scripts to use the exit status for conditional logic.

# 🗁 Understand systemctl Exit Status

Many `systemctl` commands return exit statuses that are useful in automation.

For example:

```bash
systemctl is-active --quiet nginx.service
echo $?
```

Common meanings:

| Exit Status | Meaning |
|---:|---|
| 0 | Requested condition is satisfied |
| Nonzero | Requested condition is not satisfied or an error occurred |

For state-checking commands, the exact exit-status semantics depend on the command being used.

Use shell conditionals instead of relying on displayed text:

```bash
if systemctl is-enabled --quiet nginx.service; then
    echo "Service is enabled."
else
    echo "Service is not enabled."
fi
```

# 🗁 Troubleshoot systemctl Operations

When a command fails, inspect the unit state and logs.

**Service fails to start**

```bash
sudo systemctl start nginx.service
systemctl status nginx.service
```

**Inspect recent logs**

```bash
journalctl -u nginx.service -n 50
```

**Inspect logs from the current boot**

```bash
journalctl -u nginx.service -b
```

**Check unit syntax**

```bash
systemd-analyze verify /etc/systemd/system/example.service
```

**Check dependencies**

```bash
systemctl list-dependencies example.service
```

**Reload unit configuration**

```bash
sudo systemctl daemon-reload
```

**Inspect failed units**

```bash
systemctl --failed
```

Common causes include invalid unit definitions, missing executable files, incorrect permissions, unavailable dependencies, and application-level startup errors.

# 🗁 Practical Exercises

**Exercise: Inspect the system manager**

```bash
systemctl status
systemctl --version
systemctl is-system-running
```

**Exercise: Inspect an installed service**

```bash
systemctl status ssh.service
systemctl is-active ssh.service
systemctl is-enabled ssh.service
```

**Exercise: List services**

```bash
systemctl list-units --type=service
systemctl list-unit-files --type=service
```

**Exercise: Start and stop a test service**

Use a service installed on your machine:

```bash
sudo systemctl start nginx.service
sudo systemctl status nginx.service
sudo systemctl stop nginx.service
```

**Exercise: Enable a service**

```bash
sudo systemctl enable nginx.service
systemctl is-enabled nginx.service
```

**Exercise: Disable a service**

```bash
sudo systemctl disable nginx.service
```

**Exercise: Inspect unit configuration**

```bash
systemctl cat nginx.service
systemctl show nginx.service
```

**Exercise: Inspect service dependencies**

```bash
systemctl list-dependencies nginx.service
```

**Exercise: Inspect failed units**

```bash
systemctl --failed
```

**Exercise: Inspect service logs**

```bash
journalctl -u nginx.service -b
```

**Exercise: Inspect the default target**

```bash
systemctl get-default
```

**Exercise: Inspect boot performance**

```bash
systemd-analyze
systemd-analyze blame
```

# 🗁 Knowledge Check

1. What is the purpose of `systemctl`?
2. What is the difference between `start` and `enable`?
3. What is the difference between `stop` and `disable`?
4. What does `restart` do?
5. When should `reload` be used?
6. What is the difference between `reload` and `daemon-reload`?
7. What does `enable --now` do?
8. What is the difference between a disabled and a masked service?
9. How do you unmask a service?
10. Which command displays failed units?
11. How do you inspect a service's unit configuration?
12. What does `systemctl show` display?
13. How do you inspect a unit's dependencies?
14. What is the purpose of `systemctl get-default`?
15. How do you switch to another system target?
16. What does `systemctl --user` manage?
17. Why is `daemon-reload` necessary after modifying a unit file?
18. How can you check whether a service is active in a shell script?
19. Which command displays service logs?
20. Why does resetting a failed unit not necessarily solve its underlying problem?

# 🗁 Key Takeaways

* `systemctl` is the primary command-line interface for systemd management.
* `status` displays unit state and useful diagnostic information.
* `start`, `stop`, and `restart` control runtime service state.
* `reload` requests application configuration reloading when supported.
* `enable` and `disable` control automatic activation relationships.
* `mask` prevents normal activation, while `unmask` removes that restriction.
* `list-units` displays loaded units, while `list-unit-files` displays installed unit definitions.
* `daemon-reload` makes systemd reread unit configuration files.
* `list-dependencies` displays unit relationships.
* `systemctl --user` manages user-level services.
* `systemctl --failed` helps identify service failures.
* `journalctl` provides detailed service and system logs.
* `systemctl` can be used in shell scripts for service monitoring and automation.

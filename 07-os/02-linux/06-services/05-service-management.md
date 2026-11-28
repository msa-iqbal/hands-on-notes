# Linux Service Management — Managing and Troubleshooting Services

Linux service management is the process of controlling background services, monitoring their health, configuring startup behavior, and troubleshooting service failures.

A service is a program or system component that performs tasks in the background without requiring continuous user interaction.

Examples include:

* SSH for remote access.
* Nginx and Apache for web hosting.
* PostgreSQL and MySQL for database management.
* Docker for container management.
* Cron for scheduled tasks.
* NetworkManager for network connectivity.

Modern Linux distributions commonly use systemd as their service manager.

The primary command-line utility is:

```bash
systemctl
```

Understanding service management is essential for Linux administration, server maintenance, application deployment, and production troubleshooting.

# 🗁 Understand Linux Services

A Linux service typically runs in the background and provides functionality to the operating system or other applications.

Examples:

| Service | Purpose |
|---|---|
| `ssh.service` | Remote SSH access |
| `nginx.service` | Web server |
| `apache2.service` | Apache web server |
| `postgresql.service` | PostgreSQL database |
| `docker.service` | Docker daemon |
| `cron.service` | Scheduled task execution |
| `NetworkManager.service` | Network connection management |
| `systemd-journald.service` | System journal logging |

A service can run continuously, execute a specific task, or start only when another component requires it.

# 🗁 Understand Service Lifecycle

A typical service lifecycle includes several states.

```text
             Start
               │
               ▼
          Activating
               │
               ▼
             Active
               │
          ┌────┴────┐
          │         │
        Stop      Failure
          │         │
          ▼         ▼
      Inactive    Failed
```

Common service states include:

| State | Meaning |
|---|---|
| `active` | Unit is active |
| `inactive` | Unit is not active |
| `activating` | Unit is starting |
| `deactivating` | Unit is stopping |
| `failed` | Unit entered a failed state |
| `reloading` | Unit is reloading configuration |

A service can also be active while its application is unhealthy. Service state alone does not guarantee that the application is functioning correctly.

# 🗁 Check Service Status

Use `systemctl status` to inspect a service.

```bash
systemctl status ssh.service
```

Check Nginx:

```bash
systemctl status nginx.service
```

Check PostgreSQL:

```bash
systemctl status postgresql.service
```

Example output:

```text
● nginx.service - A high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service)
     Active: active (running)
       Docs: man:nginx(8)
   Main PID: 1234 (nginx)
      Tasks: 5
     Memory: 12.5M
        CPU: 120ms
```

Important fields:

| Field | Meaning |
|---|---|
| `Loaded` | Unit file loading information |
| `Active` | Current service state |
| `Main PID` | Main process identifier |
| `Tasks` | Number of tasks associated with the service |
| `Memory` | Reported memory usage |
| `CPU` | Reported CPU time |

For a concise state check:

```bash
systemctl is-active nginx.service
```

Check whether a service is enabled:

```bash
systemctl is-enabled nginx.service
```

Check whether a service has failed:

```bash
systemctl is-failed nginx.service
```

These commands are useful in scripts and monitoring workflows.

# 🗁 Start and Stop Services

Start a service:

```bash
sudo systemctl start nginx.service
```

Stop a service:

```bash
sudo systemctl stop nginx.service
```

Restart a service:

```bash
sudo systemctl restart nginx.service
```

Restarting stops and starts the service. It can interrupt existing connections and active operations.

Reload service configuration:

```bash
sudo systemctl reload nginx.service
```

A reload asks the service to apply configuration changes without performing a full restart, if the service supports it.

Reload or restart after validating application configuration.

For example, validate Nginx configuration:

```bash
sudo nginx -t
```

Then reload:

```bash
sudo systemctl reload nginx.service
```

# 🗁 Enable and Disable Services

Enabling a service configures it to start automatically through its installation relationships.

Enable a service:

```bash
sudo systemctl enable nginx.service
```

Enable and start it immediately:

```bash
sudo systemctl enable --now nginx.service
```

Disable automatic startup:

```bash
sudo systemctl disable nginx.service
```

Disable and stop it immediately:

```bash
sudo systemctl disable --now nginx.service
```

Important distinction:

* `start` controls the current runtime state.
* `enable` configures automatic startup.
* `stop` stops the current service.
* `disable` removes its automatic enablement links.

A disabled service can still be started manually or through another dependency.

# 🗁 Understand Service Dependencies

Services can depend on other systemd units.

For example, a web application might require a database.

Inspect dependencies:

```bash
systemctl list-dependencies example-app.service
```

Inspect reverse dependencies:

```bash
systemctl list-dependencies --reverse postgresql.service
```

Display the dependency tree:

```bash
systemctl list-dependencies --all example-app.service
```

Common dependency directives include:

| Directive | Purpose |
|---|---|
| `Requires=` | Strong dependency |
| `Wants=` | Weak dependency |
| `After=` | Ordering after another unit |
| `Before=` | Ordering before another unit |
| `BindsTo=` | Strong lifecycle relationship |
| `PartOf=` | Propagates selected stop and restart operations |
| `Conflicts=` | Defines units that cannot be active together |

Remember that dependency and ordering relationships are different.

For example:

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

This requests the network-online target and orders the service after it.

`After=` alone does not start the referenced unit.

# 🗁 List Running Services

List active service units:

```bash
systemctl list-units --type=service
```

List all service units, including inactive units known to systemd:

```bash
systemctl list-units --type=service --all
```

List service unit files:

```bash
systemctl list-unit-files --type=service
```

Filter active services:

```bash
systemctl list-units --type=service --state=active
```

Filter failed services:

```bash
systemctl --failed
```

Display failed service units only:

```bash
systemctl list-units --type=service --state=failed
```

These commands are useful for identifying services that are running, disabled, inactive, or failing.

# 🗁 Manage Failed Services

When a service fails, first inspect its state.

```bash
systemctl status example.service
```

Read recent logs:

```bash
sudo journalctl -u example.service -n 100
```

Display only error-level messages:

```bash
sudo journalctl -u example.service -p err
```

Inspect the current boot's logs:

```bash
sudo journalctl -u example.service -b
```

After identifying and correcting the underlying problem, restart the service:

```bash
sudo systemctl restart example.service
```

If systemd has recorded a failed state or a start-rate limit has been reached, reset the failure counter when appropriate:

```bash
sudo systemctl reset-failed example.service
```

Then start the service:

```bash
sudo systemctl start example.service
```

Do not repeatedly restart a failing service without investigating the cause.

# 🗁 Understand Service Startup at Boot

Systemd uses targets to organize system startup.

A common multi-user server target is:

```text
multi-user.target
```

A graphical workstation commonly uses:

```text
graphical.target
```

Inspect the default target:

```bash
systemctl get-default
```

List available targets:

```bash
systemctl list-units --type=target
```

Inspect the multi-user target:

```bash
systemctl status multi-user.target
```

Inspect services associated with it:

```bash
systemctl list-dependencies multi-user.target
```

Enable a service for automatic startup:

```bash
sudo systemctl enable nginx.service
```

A service's `[Install]` section commonly contains:

```ini
[Install]
WantedBy=multi-user.target
```

This creates the appropriate enablement relationship.

# 🗁 Understand Service Masking

Masking prevents a unit from being started manually or through dependencies.

Mask a service:

```bash
sudo systemctl mask nginx.service
```

Mask and stop it:

```bash
sudo systemctl mask --now nginx.service
```

Attempting to start a masked service normally fails.

Unmask it:

```bash
sudo systemctl unmask nginx.service
```

Check whether it is masked:

```bash
systemctl is-enabled nginx.service
```

The result can be:

```text
masked
```

Masking is stronger than disabling.

| Operation | Effect |
|---|---|
| Disable | Removes automatic enablement links |
| Stop | Stops the running service |
| Mask | Prevents normal activation |

Masking is useful when a service must remain unavailable until an administrator explicitly restores it.

# 🗁 Understand Service Reloading

Services often support configuration reloads without stopping the application.

For example, after modifying an Nginx configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx.service
```

A reload is different from restarting.

| Operation | Behavior |
|---|---|
| Reload | Asks the application to reload configuration |
| Restart | Stops and starts the service |
| Daemon reload | Makes systemd reread unit definitions |

When changing a systemd service file, use:

```bash
sudo systemctl daemon-reload
```

When changing an application's configuration, use its supported reload or restart operation.

For example:

```bash
sudo systemctl restart nginx.service
```

A service must support reload behavior for `systemctl reload` to work.

# 🗁 Manage Services with Runtime Overrides

Sometimes administrators need to customize a service without editing its original unit file.

Create an override:

```bash
sudo systemctl edit nginx.service
```

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5
```

Reload systemd if necessary:

```bash
sudo systemctl daemon-reload
```

Restart the service if the modified settings require it:

```bash
sudo systemctl restart nginx.service
```

Inspect the effective unit configuration:

```bash
systemctl cat nginx.service
```

This approach preserves vendor-provided unit files and makes local customization easier to maintain.

# 🗁 Manage User Services

Systemd can manage services for individual user sessions.

List user services:

```bash
systemctl --user list-units --type=service
```

Check a user service:

```bash
systemctl --user status example.service
```

Start a user service:

```bash
systemctl --user start example.service
```

Enable a user service:

```bash
systemctl --user enable example.service
```

User unit files are commonly stored in:

```text
~/.config/systemd/user/
```

Reload the user's systemd manager after modifying user unit definitions:

```bash
systemctl --user daemon-reload
```

User services normally run within the user's session lifecycle. Lingering can allow a user's systemd manager to remain active after logout.

Enable lingering for a user:

```bash
sudo loginctl enable-linger username
```

Disable lingering:

```bash
sudo loginctl disable-linger username
```

# 🗁 Manage Services with Dependencies and Ordering

Consider an application that requires PostgreSQL.

A service unit could contain:

```ini
[Unit]
Description=Example Application
Requires=postgresql.service
After=postgresql.service

[Service]
Type=exec
User=appuser
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node server.js
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

This configuration establishes a dependency and ordering relationship.

Inspect the application dependencies:

```bash
systemctl list-dependencies example-app.service
```

Inspect the reverse dependency tree:

```bash
systemctl list-dependencies --reverse postgresql.service
```

For applications that need the network to be configured before startup, consider `network-online.target` and ensure an appropriate network wait-online service is enabled for the active network manager.

# 🗁 Understand Service Resource Management

Systemd can control the resources available to a service.

Inspect service resource information:

```bash
systemctl status nginx.service
```

Example resource controls:

```ini
[Service]
CPUQuota=50%
MemoryMax=512M
TasksMax=100
```

These settings can restrict CPU allocation, memory consumption, and task counts.

Inspect service properties:

```bash
systemctl show nginx.service
```

Display a particular property:

```bash
systemctl show nginx.service -p MemoryCurrent
```

Available resource properties depend on systemd, kernel, and cgroup support.

# 🗁 Inspect Service Properties

`systemctl show` displays machine-readable unit properties.

Display all available properties:

```bash
systemctl show nginx.service
```

Display the main process ID:

```bash
systemctl show nginx.service -p MainPID
```

Display the active state:

```bash
systemctl show nginx.service -p ActiveState
```

Display the substate:

```bash
systemctl show nginx.service -p SubState
```

Display the unit file location:

```bash
systemctl show nginx.service -p FragmentPath
```

These properties are useful in automation and diagnostic scripts.

# 🗁 Automate Service Checks

Shell scripts can inspect service state and respond accordingly.

Example:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is running"
else
    echo "$SERVICE is not running"
fi
```

Check whether a service is enabled:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if systemctl is-enabled --quiet "$SERVICE"; then
    echo "$SERVICE is enabled"
else
    echo "$SERVICE is disabled"
fi
```

Check several services:

```bash
#!/usr/bin/env bash

SERVICES=(
    nginx.service
    ssh.service
    postgresql.service
)

for SERVICE in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$SERVICE"; then
        printf '%s: ACTIVE\n' "$SERVICE"
    else
        printf '%s: NOT ACTIVE\n' "$SERVICE"
    fi
done
```

These scripts can be incorporated into administrative checks and monitoring workflows.

# 🗁 Troubleshoot Common Service Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Service fails to start | Invalid configuration | Check application configuration and journal |
| Service is inactive | Not started or intentionally stopped | Inspect service status |
| Service is masked | Unit activation is blocked | Inspect masking configuration |
| Service is disabled | Automatic startup is not configured | Inspect enablement state |
| Service repeatedly restarts | Application crashes | Inspect logs and restart policy |
| Permission denied | Incorrect ownership or access permissions | Inspect service user and file permissions |
| Address already in use | Another process owns the port | Inspect listening sockets |
| Dependency failed | Required unit could not start | Inspect dependency status |
| Configuration changes are ignored | Wrong reload or restart operation | Reload systemd or the application as appropriate |
| Service starts but application is unavailable | Application-level problem | Check application health and network connectivity |

Useful diagnostic commands:

```bash
systemctl status example.service
```

```bash
sudo journalctl -u example.service -n 100
```

```bash
sudo journalctl -u example.service -p err
```

```bash
systemctl list-dependencies example.service
```

```bash
systemctl show example.service
```

# 🗁 Diagnose Port Conflicts

A service may fail because another process is already listening on its required port.

Inspect listening TCP and UDP sockets:

```bash
sudo ss -tulpn
```

Check a particular port:

```bash
sudo ss -tulpn | grep ':80'
```

Inspect port 443:

```bash
sudo ss -tulpn | grep ':443'
```

Identify the process using a port:

```bash
sudo lsof -i :3000
```

If the application cannot bind to its required port, determine whether another service is using it and resolve the conflict before restarting the application.

# 🗁 Diagnose Service Startup Delays

Some services take a long time to start because of dependencies, network availability, or application initialization.

Display startup time information:

```bash
systemd-analyze blame
```

Display the critical startup chain:

```bash
systemd-analyze critical-chain
```

Inspect a particular service:

```bash
systemd-analyze critical-chain nginx.service
```

These commands help identify startup bottlenecks and dependencies that delay system initialization.

# 🗁 Understand Service Management Best Practices

Follow these practices when managing production services:

* Use dedicated service accounts instead of running applications as root.
* Enable only services that are actually required.
* Validate application configuration before reloading or restarting.
* Inspect logs when services fail.
* Use restart policies appropriate to application behavior.
* Configure service dependencies carefully.
* Apply resource limits when necessary.
* Use systemd drop-ins for local customizations.
* Restrict service permissions and filesystem access.
* Monitor application health separately from systemd service state.
* Avoid unnecessary service restarts on production systems.
* Maintain backups of important custom unit files.

# 🗁 Practical Exercises

**Exercise: Inspect essential services**

```bash
systemctl status ssh.service
systemctl status systemd-journald.service
systemctl status cron.service
```

Record their active states and main process identifiers.

**Exercise: List active services**

```bash
systemctl list-units --type=service --state=active
```

Identify which services are necessary for your system.

**Exercise: Enable and start a service**

Choose a suitable installed service:

```bash
sudo systemctl enable --now nginx.service
```

Check its status:

```bash
systemctl status nginx.service
```

**Exercise: Inspect failed services**

```bash
systemctl --failed
```

Investigate any failed units using their journal logs.

**Exercise: Practice service recovery**

Stop a test service:

```bash
sudo systemctl stop nginx.service
```

Start it again:

```bash
sudo systemctl start nginx.service
```

Verify that it is active:

```bash
systemctl is-active nginx.service
```

**Exercise: Inspect dependencies**

```bash
systemctl list-dependencies nginx.service
```

Identify its dependency relationships.

**Exercise: Inspect service properties**

```bash
systemctl show nginx.service -p MainPID
systemctl show nginx.service -p ActiveState
systemctl show nginx.service -p FragmentPath
```

**Exercise: Create a service monitoring script**

Write a Bash script that checks SSH, Nginx, and PostgreSQL and prints their states.

**Exercise: Investigate a failed service**

Use a test service or a controlled lab environment.

Inspect:

```bash
systemctl status example.service
journalctl -u example.service -n 100
systemctl show example.service
```

Identify the cause of failure and document the recovery steps.

# 🗁 Knowledge Check

1. What is a Linux service?
2. What is the role of systemd in service management?
3. Which command displays the current state of a service?
4. What is the difference between starting and enabling a service?
5. What is the difference between stopping and disabling a service?
6. How can you list active services?
7. How can you list failed services?
8. What is the difference between reload and restart?
9. What does `systemctl daemon-reload` do?
10. What is a systemd target?
11. What is the purpose of `multi-user.target`?
12. What is the difference between disabling and masking a service?
13. How can you inspect a service's dependencies?
14. How can you inspect the reverse dependencies of a service?
15. What is the purpose of `systemctl reset-failed`?
16. How can you inspect service journal entries?
17. What is the difference between system services and user services?
18. What does `systemctl enable --now` do?
19. How can you identify a process using a network port?
20. Why should application health be monitored separately from service state?

# 🗁 Key Takeaways

* Linux services provide background functionality.
* Systemd is the service manager used by many modern Linux distributions.
* `systemctl` is the primary service management utility.
* Services can be started, stopped, restarted, reloaded, enabled, disabled, and masked.
* Service states include active, inactive, activating, deactivating, and failed.
* Service dependencies determine relationships between units.
* Targets organize system startup and service activation.
* Journalctl provides service logs for troubleshooting.
* Systemd supports user services and system services.
* Resource controls help limit service CPU, memory, and task consumption.
* Service failures should be investigated before repeated restart attempts.

* Production services should use appropriate privileges, monitoring, and recovery policies.# 🗁 Linux Service Management — Managing and Troubleshooting Services

Linux service management is the process of controlling background services, monitoring their health, configuring startup behavior, and troubleshooting service failures.

A service is a program or system component that performs tasks in the background without requiring continuous user interaction.

Examples include:

* SSH for remote access.
* Nginx and Apache for web hosting.
* PostgreSQL and MySQL for database management.
* Docker for container management.
* Cron for scheduled tasks.
* NetworkManager for network connectivity.

Modern Linux distributions commonly use systemd as their service manager.

The primary command-line utility is:

```bash
systemctl
```

Understanding service management is essential for Linux administration, server maintenance, application deployment, and production troubleshooting.

# 🗁 Understand Linux Services

A Linux service typically runs in the background and provides functionality to the operating system or other applications.

Examples:

| Service | Purpose |
|---|---|
| `ssh.service` | Remote SSH access |
| `nginx.service` | Web server |
| `apache2.service` | Apache web server |
| `postgresql.service` | PostgreSQL database |
| `docker.service` | Docker daemon |
| `cron.service` | Scheduled task execution |
| `NetworkManager.service` | Network connection management |
| `systemd-journald.service` | System journal logging |

A service can run continuously, execute a specific task, or start only when another component requires it.

# 🗁 Understand Service Lifecycle

A typical service lifecycle includes several states.

```text
             Start
               │
               ▼
          Activating
               │
               ▼
             Active
               │
          ┌────┴────┐
          │         │
        Stop      Failure
          │         │
          ▼         ▼
      Inactive    Failed
```

Common service states include:

| State | Meaning |
|---|---|
| `active` | Unit is active |
| `inactive` | Unit is not active |
| `activating` | Unit is starting |
| `deactivating` | Unit is stopping |
| `failed` | Unit entered a failed state |
| `reloading` | Unit is reloading configuration |

A service can also be active while its application is unhealthy. Service state alone does not guarantee that the application is functioning correctly.

# 🗁 Check Service Status

Use `systemctl status` to inspect a service.

```bash
systemctl status ssh.service
```

Check Nginx:

```bash
systemctl status nginx.service
```

Check PostgreSQL:

```bash
systemctl status postgresql.service
```

Example output:

```text
● nginx.service - A high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service)
     Active: active (running)
       Docs: man:nginx(8)
   Main PID: 1234 (nginx)
      Tasks: 5
     Memory: 12.5M
        CPU: 120ms
```

Important fields:

| Field | Meaning |
|---|---|
| `Loaded` | Unit file loading information |
| `Active` | Current service state |
| `Main PID` | Main process identifier |
| `Tasks` | Number of tasks associated with the service |
| `Memory` | Reported memory usage |
| `CPU` | Reported CPU time |

For a concise state check:

```bash
systemctl is-active nginx.service
```

Check whether a service is enabled:

```bash
systemctl is-enabled nginx.service
```

Check whether a service has failed:

```bash
systemctl is-failed nginx.service
```

These commands are useful in scripts and monitoring workflows.

# 🗁 Start and Stop Services

Start a service:

```bash
sudo systemctl start nginx.service
```

Stop a service:

```bash
sudo systemctl stop nginx.service
```

Restart a service:

```bash
sudo systemctl restart nginx.service
```

Restarting stops and starts the service. It can interrupt existing connections and active operations.

Reload service configuration:

```bash
sudo systemctl reload nginx.service
```

A reload asks the service to apply configuration changes without performing a full restart, if the service supports it.

Reload or restart after validating application configuration.

For example, validate Nginx configuration:

```bash
sudo nginx -t
```

Then reload:

```bash
sudo systemctl reload nginx.service
```

# 🗁 Enable and Disable Services

Enabling a service configures it to start automatically through its installation relationships.

Enable a service:

```bash
sudo systemctl enable nginx.service
```

Enable and start it immediately:

```bash
sudo systemctl enable --now nginx.service
```

Disable automatic startup:

```bash
sudo systemctl disable nginx.service
```

Disable and stop it immediately:

```bash
sudo systemctl disable --now nginx.service
```

Important distinction:

* `start` controls the current runtime state.
* `enable` configures automatic startup.
* `stop` stops the current service.
* `disable` removes its automatic enablement links.

A disabled service can still be started manually or through another dependency.

# 🗁 Understand Service Dependencies

Services can depend on other systemd units.

For example, a web application might require a database.

Inspect dependencies:

```bash
systemctl list-dependencies example-app.service
```

Inspect reverse dependencies:

```bash
systemctl list-dependencies --reverse postgresql.service
```

Display the dependency tree:

```bash
systemctl list-dependencies --all example-app.service
```

Common dependency directives include:

| Directive | Purpose |
|---|---|
| `Requires=` | Strong dependency |
| `Wants=` | Weak dependency |
| `After=` | Ordering after another unit |
| `Before=` | Ordering before another unit |
| `BindsTo=` | Strong lifecycle relationship |
| `PartOf=` | Propagates selected stop and restart operations |
| `Conflicts=` | Defines units that cannot be active together |

Remember that dependency and ordering relationships are different.

For example:

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

This requests the network-online target and orders the service after it.

`After=` alone does not start the referenced unit.

# 🗁 List Running Services

List active service units:

```bash
systemctl list-units --type=service
```

List all service units, including inactive units known to systemd:

```bash
systemctl list-units --type=service --all
```

List service unit files:

```bash
systemctl list-unit-files --type=service
```

Filter active services:

```bash
systemctl list-units --type=service --state=active
```

Filter failed services:

```bash
systemctl --failed
```

Display failed service units only:

```bash
systemctl list-units --type=service --state=failed
```

These commands are useful for identifying services that are running, disabled, inactive, or failing.

# 🗁 Manage Failed Services

When a service fails, first inspect its state.

```bash
systemctl status example.service
```

Read recent logs:

```bash
sudo journalctl -u example.service -n 100
```

Display only error-level messages:

```bash
sudo journalctl -u example.service -p err
```

Inspect the current boot's logs:

```bash
sudo journalctl -u example.service -b
```

After identifying and correcting the underlying problem, restart the service:

```bash
sudo systemctl restart example.service
```

If systemd has recorded a failed state or a start-rate limit has been reached, reset the failure counter when appropriate:

```bash
sudo systemctl reset-failed example.service
```

Then start the service:

```bash
sudo systemctl start example.service
```

Do not repeatedly restart a failing service without investigating the cause.

# 🗁 Understand Service Startup at Boot

Systemd uses targets to organize system startup.

A common multi-user server target is:

```text
multi-user.target
```

A graphical workstation commonly uses:

```text
graphical.target
```

Inspect the default target:

```bash
systemctl get-default
```

List available targets:

```bash
systemctl list-units --type=target
```

Inspect the multi-user target:

```bash
systemctl status multi-user.target
```

Inspect services associated with it:

```bash
systemctl list-dependencies multi-user.target
```

Enable a service for automatic startup:

```bash
sudo systemctl enable nginx.service
```

A service's `[Install]` section commonly contains:

```ini
[Install]
WantedBy=multi-user.target
```

This creates the appropriate enablement relationship.

# 🗁 Understand Service Masking

Masking prevents a unit from being started manually or through dependencies.

Mask a service:

```bash
sudo systemctl mask nginx.service
```

Mask and stop it:

```bash
sudo systemctl mask --now nginx.service
```

Attempting to start a masked service normally fails.

Unmask it:

```bash
sudo systemctl unmask nginx.service
```

Check whether it is masked:

```bash
systemctl is-enabled nginx.service
```

The result can be:

```text
masked
```

Masking is stronger than disabling.

| Operation | Effect |
|---|---|
| Disable | Removes automatic enablement links |
| Stop | Stops the running service |
| Mask | Prevents normal activation |

Masking is useful when a service must remain unavailable until an administrator explicitly restores it.

# 🗁 Understand Service Reloading

Services often support configuration reloads without stopping the application.

For example, after modifying an Nginx configuration:

```bash
sudo nginx -t
sudo systemctl reload nginx.service
```

A reload is different from restarting.

| Operation | Behavior |
|---|---|
| Reload | Asks the application to reload configuration |
| Restart | Stops and starts the service |
| Daemon reload | Makes systemd reread unit definitions |

When changing a systemd service file, use:

```bash
sudo systemctl daemon-reload
```

When changing an application's configuration, use its supported reload or restart operation.

For example:

```bash
sudo systemctl restart nginx.service
```

A service must support reload behavior for `systemctl reload` to work.

# 🗁 Manage Services with Runtime Overrides

Sometimes administrators need to customize a service without editing its original unit file.

Create an override:

```bash
sudo systemctl edit nginx.service
```

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5
```

Reload systemd if necessary:

```bash
sudo systemctl daemon-reload
```

Restart the service if the modified settings require it:

```bash
sudo systemctl restart nginx.service
```

Inspect the effective unit configuration:

```bash
systemctl cat nginx.service
```

This approach preserves vendor-provided unit files and makes local customization easier to maintain.

# 🗁 Manage User Services

Systemd can manage services for individual user sessions.

List user services:

```bash
systemctl --user list-units --type=service
```

Check a user service:

```bash
systemctl --user status example.service
```

Start a user service:

```bash
systemctl --user start example.service
```

Enable a user service:

```bash
systemctl --user enable example.service
```

User unit files are commonly stored in:

```text
~/.config/systemd/user/
```

Reload the user's systemd manager after modifying user unit definitions:

```bash
systemctl --user daemon-reload
```

User services normally run within the user's session lifecycle. Lingering can allow a user's systemd manager to remain active after logout.

Enable lingering for a user:

```bash
sudo loginctl enable-linger username
```

Disable lingering:

```bash
sudo loginctl disable-linger username
```

# 🗁 Manage Services with Dependencies and Ordering

Consider an application that requires PostgreSQL.

A service unit could contain:

```ini
[Unit]
Description=Example Application
Requires=postgresql.service
After=postgresql.service

[Service]
Type=exec
User=appuser
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node server.js
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

This configuration establishes a dependency and ordering relationship.

Inspect the application dependencies:

```bash
systemctl list-dependencies example-app.service
```

Inspect the reverse dependency tree:

```bash
systemctl list-dependencies --reverse postgresql.service
```

For applications that need the network to be configured before startup, consider `network-online.target` and ensure an appropriate network wait-online service is enabled for the active network manager.

# 🗁 Understand Service Resource Management

Systemd can control the resources available to a service.

Inspect service resource information:

```bash
systemctl status nginx.service
```

Example resource controls:

```ini
[Service]
CPUQuota=50%
MemoryMax=512M
TasksMax=100
```

These settings can restrict CPU allocation, memory consumption, and task counts.

Inspect service properties:

```bash
systemctl show nginx.service
```

Display a particular property:

```bash
systemctl show nginx.service -p MemoryCurrent
```

Available resource properties depend on systemd, kernel, and cgroup support.

# 🗁 Inspect Service Properties

`systemctl show` displays machine-readable unit properties.

Display all available properties:

```bash
systemctl show nginx.service
```

Display the main process ID:

```bash
systemctl show nginx.service -p MainPID
```

Display the active state:

```bash
systemctl show nginx.service -p ActiveState
```

Display the substate:

```bash
systemctl show nginx.service -p SubState
```

Display the unit file location:

```bash
systemctl show nginx.service -p FragmentPath
```

These properties are useful in automation and diagnostic scripts.

# 🗁 Automate Service Checks

Shell scripts can inspect service state and respond accordingly.

Example:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is running"
else
    echo "$SERVICE is not running"
fi
```

Check whether a service is enabled:

```bash
#!/usr/bin/env bash

SERVICE="nginx.service"

if systemctl is-enabled --quiet "$SERVICE"; then
    echo "$SERVICE is enabled"
else
    echo "$SERVICE is disabled"
fi
```

Check several services:

```bash
#!/usr/bin/env bash

SERVICES=(
    nginx.service
    ssh.service
    postgresql.service
)

for SERVICE in "${SERVICES[@]}"; do
    if systemctl is-active --quiet "$SERVICE"; then
        printf '%s: ACTIVE\n' "$SERVICE"
    else
        printf '%s: NOT ACTIVE\n' "$SERVICE"
    fi
done
```

These scripts can be incorporated into administrative checks and monitoring workflows.

# 🗁 Troubleshoot Common Service Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Service fails to start | Invalid configuration | Check application configuration and journal |
| Service is inactive | Not started or intentionally stopped | Inspect service status |
| Service is masked | Unit activation is blocked | Inspect masking configuration |
| Service is disabled | Automatic startup is not configured | Inspect enablement state |
| Service repeatedly restarts | Application crashes | Inspect logs and restart policy |
| Permission denied | Incorrect ownership or access permissions | Inspect service user and file permissions |
| Address already in use | Another process owns the port | Inspect listening sockets |
| Dependency failed | Required unit could not start | Inspect dependency status |
| Configuration changes are ignored | Wrong reload or restart operation | Reload systemd or the application as appropriate |
| Service starts but application is unavailable | Application-level problem | Check application health and network connectivity |

Useful diagnostic commands:

```bash
systemctl status example.service
```

```bash
sudo journalctl -u example.service -n 100
```

```bash
sudo journalctl -u example.service -p err
```

```bash
systemctl list-dependencies example.service
```

```bash
systemctl show example.service
```

# 🗁 Diagnose Port Conflicts

A service may fail because another process is already listening on its required port.

Inspect listening TCP and UDP sockets:

```bash
sudo ss -tulpn
```

Check a particular port:

```bash
sudo ss -tulpn | grep ':80'
```

Inspect port 443:

```bash
sudo ss -tulpn | grep ':443'
```

Identify the process using a port:

```bash
sudo lsof -i :3000
```

If the application cannot bind to its required port, determine whether another service is using it and resolve the conflict before restarting the application.

# 🗁 Diagnose Service Startup Delays

Some services take a long time to start because of dependencies, network availability, or application initialization.

Display startup time information:

```bash
systemd-analyze blame
```

Display the critical startup chain:

```bash
systemd-analyze critical-chain
```

Inspect a particular service:

```bash
systemd-analyze critical-chain nginx.service
```

These commands help identify startup bottlenecks and dependencies that delay system initialization.

# 🗁 Understand Service Management Best Practices

Follow these practices when managing production services:

* Use dedicated service accounts instead of running applications as root.
* Enable only services that are actually required.
* Validate application configuration before reloading or restarting.
* Inspect logs when services fail.
* Use restart policies appropriate to application behavior.
* Configure service dependencies carefully.
* Apply resource limits when necessary.
* Use systemd drop-ins for local customizations.
* Restrict service permissions and filesystem access.
* Monitor application health separately from systemd service state.
* Avoid unnecessary service restarts on production systems.
* Maintain backups of important custom unit files.

# 🗁 Practical Exercises

**Exercise: Inspect essential services**

```bash
systemctl status ssh.service
systemctl status systemd-journald.service
systemctl status cron.service
```

Record their active states and main process identifiers.

**Exercise: List active services**

```bash
systemctl list-units --type=service --state=active
```

Identify which services are necessary for your system.

**Exercise: Enable and start a service**

Choose a suitable installed service:

```bash
sudo systemctl enable --now nginx.service
```

Check its status:

```bash
systemctl status nginx.service
```

**Exercise: Inspect failed services**

```bash
systemctl --failed
```

Investigate any failed units using their journal logs.

**Exercise: Practice service recovery**

Stop a test service:

```bash
sudo systemctl stop nginx.service
```

Start it again:

```bash
sudo systemctl start nginx.service
```

Verify that it is active:

```bash
systemctl is-active nginx.service
```

**Exercise: Inspect dependencies**

```bash
systemctl list-dependencies nginx.service
```

Identify its dependency relationships.

**Exercise: Inspect service properties**

```bash
systemctl show nginx.service -p MainPID
systemctl show nginx.service -p ActiveState
systemctl show nginx.service -p FragmentPath
```

**Exercise: Create a service monitoring script**

Write a Bash script that checks SSH, Nginx, and PostgreSQL and prints their states.

**Exercise: Investigate a failed service**

Use a test service or a controlled lab environment.

Inspect:

```bash
systemctl status example.service
journalctl -u example.service -n 100
systemctl show example.service
```

Identify the cause of failure and document the recovery steps.

# 🗁 Knowledge Check

1. What is a Linux service?
2. What is the role of systemd in service management?
3. Which command displays the current state of a service?
4. What is the difference between starting and enabling a service?
5. What is the difference between stopping and disabling a service?
6. How can you list active services?
7. How can you list failed services?
8. What is the difference between reload and restart?
9. What does `systemctl daemon-reload` do?
10. What is a systemd target?
11. What is the purpose of `multi-user.target`?
12. What is the difference between disabling and masking a service?
13. How can you inspect a service's dependencies?
14. How can you inspect the reverse dependencies of a service?
15. What is the purpose of `systemctl reset-failed`?
16. How can you inspect service journal entries?
17. What is the difference between system services and user services?
18. What does `systemctl enable --now` do?
19. How can you identify a process using a network port?
20. Why should application health be monitored separately from service state?

# 🗁 Key Takeaways

* Linux services provide background functionality.
* Systemd is the service manager used by many modern Linux distributions.
* `systemctl` is the primary service management utility.
* Services can be started, stopped, restarted, reloaded, enabled, disabled, and masked.
* Service states include active, inactive, activating, deactivating, and failed.
* Service dependencies determine relationships between units.
* Targets organize system startup and service activation.
* Journalctl provides service logs for troubleshooting.
* Systemd supports user services and system services.
* Resource controls help limit service CPU, memory, and task consumption.
* Service failures should be investigated before repeated restart attempts.
* Production services should use appropriate privileges, monitoring, and recovery policies.

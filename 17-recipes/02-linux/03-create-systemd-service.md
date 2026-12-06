# Create and Manage a systemd Service in Linux

`systemd` is a system and service manager used by many modern Linux distributions, including Ubuntu, Debian, Fedora, and Red Hat Enterprise Linux.

It manages system initialization, background services, processes, sockets, timers, mount points, and other system resources.

A custom systemd service allows an application, script, or background process to run under system management. Services can start automatically during boot, restart after failures, run under dedicated user accounts, and produce logs that can be inspected with `journalctl`.

This recipe explains how to create, configure, start, enable, monitor, troubleshoot, and secure a custom systemd service.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand systemd and service units.
* Locate systemd service configuration directories.
* Create a custom service unit.
* Configure service execution and dependencies.
* Start, stop, restart, and reload services.
* Enable and disable automatic startup.
* Inspect service status and logs.
* Configure restart policies and execution limits.
* Troubleshoot common service failures.
* Apply security and operational best practices.

# 🗁 Prerequisites

* A Linux system using systemd.
* An account with `sudo` privileges.
* Basic Linux command-line knowledge.
* Familiarity with shell scripts and Linux file permissions.
* An application or script that should run as a background service.

Check whether systemd is running:

```bash
ps -p 1 -o comm=
```

Expected output on a systemd-based system:

```text
systemd
```

Check the systemd version:

```bash
systemctl --version
```

# 🗁 Understand systemd

`systemd` is responsible for initializing the operating system and managing system services.

A *unit* is a resource that systemd knows how to manage. Different unit types represent different resources.

Common unit types include:

| Unit type | Purpose |
|---|---|
| `.service` | Manage system services and processes |
| `.target` | Group units into system states |
| `.socket` | Manage socket-based activation |
| `.timer` | Schedule units to run at specific times |
| `.mount` | Manage filesystem mount points |
| `.automount` | Manage on-demand filesystem mounting |
| `.path` | Activate units when filesystem paths change |
| `.device` | Represent kernel devices |

A service unit describes how systemd should execute and manage a process.

# 🗁 systemd Service Architecture

```mermaid
flowchart TD
    A["System Boot or Manual Request"] --> B["systemd Manager"]
    B --> C["Load Service Unit"]
    C --> D["Resolve Dependencies"]
    D --> E["Prepare Execution Environment"]
    E --> F["Start Application Process"]
    F --> G["Monitor Service"]
    G --> H{"Service State"}
    H -->|Running| G
    H -->|Failed| I["Apply Restart Policy"]
    I --> F
    H -->|Stopped| J["Service Inactive"]
```

# 🗁 systemd Service Locations

Systemd service files are stored in several locations.

| Directory | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-created and locally managed unit files |
| `/run/systemd/system/` | Runtime unit files |
| `/usr/lib/systemd/system/` | Distribution or package-provided unit files on many distributions |
| `/lib/systemd/system/` | Package-provided unit files on distributions using this location |

For custom system services, use:

```text
/etc/systemd/system/
```

This keeps administrator-managed configuration separate from package-managed service files.

List available services:

```bash
systemctl list-unit-files --type=service
```

List currently loaded service units:

```bash
systemctl list-units --type=service
```

# 🗁 Step 1: Create an Application Directory

For this example, create a simple background application that writes a timestamp to a log file.

Create an application directory:

```bash
sudo mkdir -p /opt/myapp
```

Create a log directory:

```bash
sudo mkdir -p /var/log/myapp
```

For simplicity, the example will use a dedicated service account.

Create a system user:

```bash
sudo useradd \
  --system \
  --no-create-home \
  --shell /usr/sbin/nologin \
  myapp
```

Assign ownership of the application and log directories:

```bash
sudo chown -R myapp:myapp /opt/myapp
sudo chown -R myapp:myapp /var/log/myapp
```

# 🗁 Step 2: Create a Background Script

Create the application script:

```bash
sudo nano /opt/myapp/app.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

set -euo pipefail

LOG_FILE="/var/log/myapp/app.log"

while true; do
    printf '%s - My application is running\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" >> "$LOG_FILE"

    sleep 30
done
```

The script:

* Uses Bash as its interpreter.
* Enables stricter shell error handling.
* Writes a timestamp to a log file.
* Repeats the operation every 30 seconds.
* Runs continuously until stopped.

Make the script executable:

```bash
sudo chmod 755 /opt/myapp/app.sh
```

Verify its permissions:

```bash
ls -l /opt/myapp/app.sh
```

The service account must have write access to the log directory.

# 🗁 Step 3: Create the systemd Service File

Create a service unit:

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add the following configuration:

```ini
[Unit]
Description=My Custom Background Application
Documentation=man:systemd.service(5)
After=network.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/app.sh
Restart=on-failure
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Save the file.

# 🗁 Step 4: Understand the Service Unit Sections

A systemd service file commonly contains three sections:

* `[Unit]`
* `[Service]`
* `[Install]`

Each section defines a different aspect of service management.

# 🗁 Unit Section

The `[Unit]` section describes the service and its relationships with other units.

| Directive | Description |
|---|---|
| `Description` | Human-readable service description |
| `Documentation` | References to documentation |
| `After` | Starts this unit after specified units |
| `Before` | Starts this unit before specified units |
| `Requires` | Declares required units |
| `Wants` | Declares optional dependencies |
| `Conflicts` | Declares units that cannot run alongside this unit |
| `ConditionPathExists` | Starts the unit only when a specified path exists |

Example:

```ini
[Unit]
Description=My Custom Background Application
After=network.target
```

`After=network.target` establishes ordering. It does not independently require the network target to be started.

For stronger dependency relationships, use directives such as `Wants=` or `Requires=` where appropriate.

# 🗁 Service Section

The `[Service]` section defines how the application is executed and managed.

| Directive | Description |
|---|---|
| `Type` | Defines how systemd determines service startup completion |
| `User` | Specifies the account used to run the service |
| `Group` | Specifies the primary group |
| `WorkingDirectory` | Sets the process working directory |
| `ExecStart` | Defines the command that starts the service |
| `ExecStartPre` | Defines commands executed before startup |
| `ExecStartPost` | Defines commands executed after startup |
| `ExecStop` | Defines a command used to stop the service |
| `ExecReload` | Defines a command used to reload service configuration |
| `Restart` | Controls automatic restart behavior |
| `RestartSec` | Sets the delay before restarting |
| `Environment` | Defines environment variables |
| `EnvironmentFile` | Loads environment variables from a file |
| `StandardOutput` | Controls standard output handling |
| `StandardError` | Controls standard error handling |

# 🗁 Install Section

The `[Install]` section defines how a service is integrated into system startup.

| Directive | Description |
|---|---|
| `WantedBy` | Defines the target that wants this service |
| `RequiredBy` | Defines the target that requires this service |
| `Alias` | Defines alternative unit names |
| `Also` | Specifies additional units to enable or disable |

Example:

```ini
[Install]
WantedBy=multi-user.target
```

This allows the service to be enabled for the `multi-user.target` startup state.

# 🗁 Step 5: Reload systemd Configuration

After creating or modifying a service file, reload the systemd manager configuration:

```bash
sudo systemctl daemon-reload
```

This tells systemd to reread unit files and update its configuration.

If the service unit contains syntax errors, inspect it before starting the service.

# 🗁 Step 6: Validate the Service File

Use `systemd-analyze verify` to check the unit file:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service
```

Inspect the parsed unit configuration:

```bash
systemctl cat myapp.service
```

Check whether systemd recognizes the unit:

```bash
systemctl status myapp.service
```

A service may be recognized but inactive because it has not yet been started.

# 🗁 Step 7: Start the Service

Start the service:

```bash
sudo systemctl start myapp.service
```

Check its status:

```bash
sudo systemctl status myapp.service
```

A successful service should display:

```text
Active: active (running)
```

The status output also includes:

* Service description.
* Main process identifier.
* Service state.
* Recent log messages.
* Startup and execution information.

# 🗁 Step 8: Enable Automatic Startup

Starting a service manually does not automatically configure it to start after reboot.

Enable the service:

```bash
sudo systemctl enable myapp.service
```

Enable and start it in one command:

```bash
sudo systemctl enable --now myapp.service
```

Verify whether it is enabled:

```bash
systemctl is-enabled myapp.service
```

Expected output:

```text
enabled
```

The service is now configured to start when its associated target is activated during boot.

# 🗁 Step 9: Monitor Service Logs

Systemd integrates with the system journal.

Display service logs:

```bash
sudo journalctl -u myapp.service
```

Display recent logs:

```bash
sudo journalctl -u myapp.service -n 50
```

Follow logs in real time:

```bash
sudo journalctl -u myapp.service -f
```

Display logs from the current boot:

```bash
sudo journalctl -u myapp.service -b
```

Display logs from the previous boot:

```bash
sudo journalctl -u myapp.service -b -1
```

Display timestamps in a readable format:

```bash
sudo journalctl -u myapp.service -o short-iso
```

The application script writes to `/var/log/myapp/app.log`, while systemd also captures its standard output and standard error.

Read the application log:

```bash
sudo tail -f /var/log/myapp/app.log
```

# 🗁 Step 10: Stop, Restart, and Reload the Service

Stop the service:

```bash
sudo systemctl stop myapp.service
```

Restart the service:

```bash
sudo systemctl restart myapp.service
```

Reload service configuration:

```bash
sudo systemctl reload myapp.service
```

The `reload` operation requires the service to implement a reload mechanism through `ExecReload=` or another supported reload interface.

If no reload operation is configured, use `restart` when a process restart is required.

Reload the systemd manager configuration after changing unit files:

```bash
sudo systemctl daemon-reload
```

These operations are different:

| Command | Purpose |
|---|---|
| `systemctl reload service` | Ask the running service to reload its own configuration |
| `systemctl restart service` | Stop and start the service process |
| `systemctl daemon-reload` | Reload unit files into the systemd manager |

# 🗁 Step 11: Configure Restart Policies

Systemd can automatically restart a service when its process exits.

The `Restart=` directive controls this behavior.

Common values:

| Value | Behavior |
|---|---|
| `no` | Never automatically restart |
| `always` | Restart whenever the service process exits, subject to systemd restrictions |
| `on-success` | Restart after successful exit |
| `on-failure` | Restart after unsuccessful exit |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort` | Restart after an uncaught signal |
| `on-watchdog` | Restart after a watchdog timeout |

For a long-running application:

```ini
[Service]
Type=simple
Restart=on-failure
RestartSec=5
```

This configuration restarts the application after a failure and waits five seconds before attempting the restart.

Systemd applies restart limits to avoid uncontrolled restart loops.

Configure start limits:

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=5
```

This example limits repeated start attempts within the configured interval.

After modifying the service file:

```bash
sudo systemctl daemon-reload
sudo systemctl restart myapp.service
```

# 🗁 Step 12: Configure Environment Variables

Applications often require environment variables for configuration.

You can define them directly inside the service unit:

```ini
[Service]
Environment="APP_ENV=production"
Environment="APP_PORT=3000"
Environment="LOG_LEVEL=info"
```

For multiple variables, use an environment file.

Create a configuration directory:

```bash
sudo mkdir -p /etc/myapp
```

Create the environment file:

```bash
sudo nano /etc/myapp/myapp.env
```

Example content:

```text
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
```

Update the service file:

```ini
[Service]
EnvironmentFile=/etc/myapp/myapp.env
```

Protect the configuration file:

```bash
sudo chown root:myapp /etc/myapp/myapp.env
sudo chmod 640 /etc/myapp/myapp.env
```

Restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart myapp.service
```

Do not store passwords, API keys, or other sensitive credentials in ordinary environment files unless the security implications are understood. For sensitive service credentials, consider systemd credential mechanisms such as `LoadCredential=`.

# 🗁 Step 13: Configure Service Dependencies

A service may depend on other services or system resources.

For example, an application that requires a database might use:

```ini
[Unit]
Description=My Application
Wants=network-online.target
After=network-online.target
Requires=postgresql.service
After=postgresql.service
```

Important dependency directives:

| Directive | Behavior |
|---|---|
| `Wants=` | Pulls in another unit without making it a hard requirement |
| `Requires=` | Pulls in another unit as a required dependency |
| `After=` | Establishes startup ordering |
| `Before=` | Establishes ordering before another unit |
| `BindsTo=` | Creates a stronger lifecycle relationship with another unit |
| `PartOf=` | Propagates certain stop and restart operations |

Dependency and ordering directives serve different purposes.

For example:

* `After=postgresql.service` controls startup ordering.
* `Requires=postgresql.service` creates a requirement relationship.
* Using both expresses that the database should be started as a dependency before the application.

# 🗁 Step 14: Run a Service Under a Dedicated User

Running services as root unnecessarily increases the impact of a security compromise.

Use a dedicated account:

```ini
[Service]
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/app.sh
```

Verify the service process identity:

```bash
ps -eo user,pid,cmd | grep '[a]pp.sh'
```

Verify directory permissions:

```bash
sudo -u myapp test -x /opt/myapp/app.sh
echo $?
```

An exit code of `0` indicates that the service account can execute the script.

Ensure that the service account has access only to the files and resources it needs.

# 🗁 Step 15: Apply systemd Security Restrictions

Systemd provides service-level security controls that can reduce access to the host system.

Example configuration:

```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
RestrictSUIDSGID=true
LockPersonality=true
```

These directives provide different restrictions:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges` | Prevents the process from gaining additional privileges through execution |
| `PrivateTmp` | Gives the service private temporary directories |
| `ProtectSystem=strict` | Makes most of the filesystem read-only to the service |
| `ProtectHome` | Restricts access to home directories |
| `ProtectKernelTunables` | Restricts access to kernel tunable settings |
| `ProtectKernelModules` | Restricts kernel module operations |
| `ProtectControlGroups` | Restricts modification of control groups |
| `RestrictSUIDSGID` | Restricts creation of set-user-ID and set-group-ID files |
| `LockPersonality` | Restricts process personality changes |

If the application needs to write to `/var/log/myapp`, explicitly allow that path:

```ini
[Service]
ReadWritePaths=/var/log/myapp
```

Security restrictions can prevent an application from accessing files or resources it requires. Test each restriction with the actual workload before deploying it to production.

# 🗁 Step 16: Inspect Service Dependencies and Startup

Display the dependencies of a service:

```bash
systemctl list-dependencies myapp.service
```

Display reverse dependencies:

```bash
systemctl list-dependencies --reverse myapp.service
```

Inspect the service's startup configuration:

```bash
systemctl show myapp.service
```

Display selected properties:

```bash
systemctl show myapp.service \
  -p ActiveState \
  -p SubState \
  -p MainPID \
  -p User \
  -p Restart
```

Inspect startup time information:

```bash
systemd-analyze blame
```

This command helps identify units that took significant time during boot.

# 🗁 Step 17: Disable and Remove a Service

Disable automatic startup:

```bash
sudo systemctl disable myapp.service
```

Stop and disable the service:

```bash
sudo systemctl disable --now myapp.service
```

Check the enabled state:

```bash
systemctl is-enabled myapp.service
```

Remove the custom unit file:

```bash
sudo rm /etc/systemd/system/myapp.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Reset failed service state if necessary:

```bash
sudo systemctl reset-failed myapp.service
```

Remove application files only when they are no longer required:

```bash
sudo rm -rf /opt/myapp
```

Do not remove service files or application directories belonging to operating-system packages unless the associated package-management procedure requires it.

# 🗁 Troubleshooting Common Problems

# 🗁 Service Fails to Start

**Symptom:**

```text
Active: failed (Result: exit-code)
```

Check service status:

```bash
sudo systemctl status myapp.service
```

Inspect logs:

```bash
sudo journalctl -u myapp.service -n 100 --no-pager
```

Common causes:

* Incorrect `ExecStart` path.
* Missing executable permissions.
* Invalid shell script syntax.
* Missing dependencies.
* Incorrect working directory.
* Permission denied.
* Invalid unit configuration.

Check script syntax:

```bash
bash -n /opt/myapp/app.sh
```

Check whether the executable exists:

```bash
ls -l /opt/myapp/app.sh
```

# 🗁 Unit File Changes Are Not Applied

**Symptom:**

The service continues using an older configuration.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Restart the service:

```bash
sudo systemctl restart myapp.service
```

Inspect the active unit definition:

```bash
systemctl cat myapp.service
```

# 🗁 Permission Denied

**Symptom:**

```text
Permission denied
```

Check the service account:

```bash
systemctl show myapp.service -p User -p Group
```

Inspect application permissions:

```bash
ls -ld /opt/myapp
ls -l /opt/myapp/app.sh
ls -ld /var/log/myapp
```

Test access as the service user:

```bash
sudo -u myapp /opt/myapp/app.sh
```

For a continuously running script, stop the manual test with `Ctrl+C`.

Correct directory ownership and permissions rather than running the service as root without a genuine requirement.

# 🗁 Service Enters a Restart Loop

**Symptom:**

The service repeatedly starts and stops.

Inspect recent logs:

```bash
sudo journalctl -u myapp.service -n 100
```

Inspect restart configuration:

```bash
systemctl show myapp.service -p Restart -p NRestarts
```

Common causes:

* The application exits immediately.
* Required configuration is missing.
* The application cannot access a required resource.
* The restart policy is inappropriate.
* The application has an internal error.

Correct the underlying failure and adjust restart behavior where necessary.

# 🗁 Service Is Enabled but Not Running

Check its state:

```bash
systemctl status myapp.service
```

Check whether it is enabled:

```bash
systemctl is-enabled myapp.service
```

Check whether it failed:

```bash
systemctl is-failed myapp.service
```

Enable and start it:

```bash
sudo systemctl enable --now myapp.service
```

An enabled service is configured for startup; that does not guarantee that its process is currently running.

# 🗁 Service Cannot Find an Executable

**Symptom:**

```text
Failed at step EXEC spawning
```

Check the executable path:

```bash
command -v bash
ls -l /opt/myapp/app.sh
```

Use absolute paths in `ExecStart=` and verify that the executable and its interpreter exist.

# 🗁 Useful systemctl Commands

| Command | Purpose |
|---|---|
| `systemctl status service` | Display service status |
| `systemctl start service` | Start a service |
| `systemctl stop service` | Stop a service |
| `systemctl restart service` | Restart a service |
| `systemctl reload service` | Reload application configuration |
| `systemctl enable service` | Enable automatic startup |
| `systemctl disable service` | Disable automatic startup |
| `systemctl enable --now service` | Enable and start a service |
| `systemctl disable --now service` | Disable and stop a service |
| `systemctl is-active service` | Check whether a service is active |
| `systemctl is-enabled service` | Check whether a service is enabled |
| `systemctl is-failed service` | Check whether a service has failed |
| `systemctl list-units --type=service` | List loaded service units |
| `systemctl list-unit-files --type=service` | List installed service unit files |
| `systemctl daemon-reload` | Reload systemd unit configuration |
| `systemctl reset-failed service` | Reset a service's failed state |
| `systemctl cat service` | Display a unit definition |

# 🗁 Best Practices

* Store custom system service files in `/etc/systemd/system/`.
* Use descriptive service names and descriptions.
* Run services under dedicated, non-root accounts whenever possible.
* Use absolute paths in `ExecStart=`.
* Define an appropriate working directory.
* Configure restart behavior according to application requirements.
* Use systemd's journal for centralized service logging.
* Validate unit files before starting services.
* Reload systemd after changing unit definitions.
* Configure service dependencies explicitly.
* Protect configuration files and credentials.
* Apply security restrictions incrementally and test application compatibility.
* Monitor service health and restart counts.
* Avoid uncontrolled restart loops.
* Document custom service dependencies and operational procedures.

# 🗁 Completion Checklist

* [ ] Verify that systemd is running.
* [ ] Create an application directory.
* [ ] Create a dedicated service account.
* [ ] Create a background application script.
* [ ] Set executable permissions.
* [ ] Create a `.service` unit file.
* [ ] Configure service execution and dependencies.
* [ ] Reload systemd configuration.
* [ ] Validate the unit file.
* [ ] Start and inspect the service.
* [ ] Enable automatic startup.
* [ ] Monitor logs with `journalctl`.
* [ ] Test stop, restart, and disable operations.
* [ ] Review service permissions and security restrictions.

# 🗁 Summary

A custom systemd service allows Linux applications and scripts to run as managed background processes.

The essential workflow is:

```bash
# Create the service unit
sudo nano /etc/systemd/system/myapp.service

# Reload systemd configuration
sudo systemctl daemon-reload

# Validate the unit file
sudo systemd-analyze verify /etc/systemd/system/myapp.service

# Start and enable the service
sudo systemctl enable --now myapp.service

# Inspect service status
sudo systemctl status myapp.service

# Monitor service logs
sudo journalctl -u myapp.service -f

# Restart the service
sudo systemctl restart myapp.service

# Stop and disable the service
sudo systemctl disable --now myapp.service
```

Systemd provides reliable process supervision, startup integration, dependency management, logging, and security controls.

The next recipe explains how to create and manage Linux user accounts, groups, and account permissions.

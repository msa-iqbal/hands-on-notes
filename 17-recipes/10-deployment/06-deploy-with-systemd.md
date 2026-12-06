# Deploy and Manage Applications with systemd

`systemd` is the standard service and system manager used by most modern Linux distributions, including Ubuntu. It manages background processes, starts services during boot, monitors process state, handles dependencies, and provides centralized logging through the journal.

For application deployment, systemd provides a reliable way to run backend applications without keeping an SSH terminal open.

This guide explains how to deploy a production application as a systemd service on Ubuntu.

The examples use a Node.js application, but the same principles apply to Python, PHP, Java, Go, and other applications.

### 🖆 What You Will Configure

* A dedicated Linux service account.
* An application directory and environment file.
* A systemd unit file.
* Automatic startup at boot.
* Automatic restart after failures.
* Application logging with `journalctl`.
* Service dependencies and resource controls.
* Secure permissions and operational practices.
* Deployment updates and rollback procedures.

### 🖆 Service Architecture

```mermaid
flowchart TD
    A["Ubuntu Server Boots"] --> B["systemd"]
    B --> C["myapp.service"]
    C --> D["Node.js Application"]
    D --> E[("Database")]
    F["Nginx"] -->|"HTTP Proxy"| D
    G["journalctl"] -->|"Reads logs"| H["systemd Journal"]
    D --> H
    B -->|"Restart policy"| D
```

# 🗁 Understand systemd Components

### 🖆 systemd

The system and service manager responsible for initializing the operating system and managing system services.

### 🖆 Unit

A unit is a configuration object managed by systemd. Common unit types include:

| Unit type | Purpose | Example |
|---|---|---|
| `.service` | Manages a process or service | `nginx.service` |
| `.socket` | Manages socket activation | `docker.socket` |
| `.target` | Groups units into a synchronization point | `multi-user.target` |
| `.timer` | Schedules time-based activation | `backup.timer` |
| `.mount` | Manages filesystem mounts | `data.mount` |
| `.path` | Watches filesystem paths | `watcher.path` |
| `.automount` | Manages automount behavior | `home.automount` |

For application deployment, the most important unit type is `.service`.

### 🖆 Service States

A service can have several states:

| State | Meaning |
|---|---|
| `active (running)` | The service is running. |
| `active (exited)` | The service completed successfully or remains active without a running process, depending on its type. |
| `inactive (dead)` | The service is not running. |
| `failed` | The service encountered an error. |
| `activating` | The service is starting. |
| `deactivating` | The service is stopping. |

Inspect the current state:

```bash
systemctl status myapp
```

# 🗁 Prepare the Ubuntu Server

Update installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install useful utilities:

```bash
sudo apt install -y curl git ca-certificates
```

Check the systemd version:

```bash
systemctl --version
```

Check the current system state:

```bash
systemctl is-system-running
```

# 🗁 Prepare the Application

This example deploys a Node.js application.

Install Node.js using your organization's approved installation method. Verify that Node.js and npm are available:

```bash
node --version
npm --version
```

Check the executable path:

```bash
which node
which npm
```

Create the application directory:

```bash
sudo mkdir -p /opt/myapp
```

Create a deployment account if one does not already exist:

```bash
sudo useradd \
  --system \
  --create-home \
  --home-dir /var/lib/myapp \
  --shell /usr/sbin/nologin \
  myapp
```

The dedicated account prevents the application from running as root.

### 🖆 Create a Sample Application

Create the application entry point:

```bash
sudo nano /opt/myapp/server.js
```

Add:

```javascript
const http = require("node:http");

const HOST = process.env.HOST || "127.0.0.1";
const PORT = Number(process.env.PORT || 3000);

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, {
      "Content-Type": "application/json"
    });

    res.end(JSON.stringify({
      status: "ok",
      service: "myapp"
    }));

    return;
  }

  res.writeHead(200, {
    "Content-Type": "text/plain"
  });

  res.end("Application managed by systemd");
});

server.listen(PORT, HOST, () => {
  console.log(`Listening on http://${HOST}:${PORT}`);
});
```

Create a package manifest:

```bash
cd /opt/myapp
sudo npm init -y
```

If the application has dependencies, install them and commit the resulting lockfile:

```bash
sudo npm install express
```

For production deployments, install dependencies from the lockfile using `npm ci --omit=dev` after transferring the application package.

Set application ownership:

```bash
sudo chown -R myapp:myapp /opt/myapp
```

Set appropriate directory and file permissions:

```bash
sudo find /opt/myapp -type d -exec chmod 755 {} \;
sudo find /opt/myapp -type f -exec chmod 644 {} \;
```

If the application contains executable scripts, set executable permissions on those scripts explicitly.

# 🗁 Configure Environment Variables

Applications commonly need configuration values such as:

* Runtime environment.
* Application port.
* Database connection information.
* API endpoints.
* External service credentials.

Keep environment-specific configuration outside the application source directory.

Create an environment file:

```bash
sudo nano /etc/myapp.env
```

Example:

```ini
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
APP_NAME=myapp
```

Set ownership and permissions:

```bash
sudo chown root:myapp /etc/myapp.env
sudo chmod 640 /etc/myapp.env
```

This allows root to manage the file while members of the application's group can read it.

Do not commit production secrets to Git or place them in publicly accessible application directories.

### 🖆 Environment File Syntax

Systemd environment files use simple `KEY=VALUE` assignments.

For example:

```ini
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

Avoid assuming that systemd environment files support every feature of shell scripts. They are not executed as shell programs.

Do not write commands such as:

```bash
export PORT=3000
```

Use:

```ini
PORT=3000
```

# 🗁 Create a systemd Service Unit

Create the service unit:

```bash
sudo nano /etc/systemd/system/myapp.service
```

Add:

```ini
[Unit]
Description=My Node.js Application
Documentation=https://example.com/docs
Wants=network-online.target
After=network-online.target

[Service]
Type=simple

User=myapp
Group=myapp

WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp.env

ExecStart=/usr/bin/node /opt/myapp/server.js

Restart=on-failure
RestartSec=5

KillSignal=SIGTERM
TimeoutStopSec=30

StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Ensure the Node.js path matches the output of `which node`. If Node.js is installed in another location, update `ExecStart`.

### 🖆 Understand the Unit Sections

**[Unit]**

Contains general service information and dependencies.

| Directive | Purpose |
|---|---|
| `Description` | Human-readable service description. |
| `Documentation` | Reference documentation URL. |
| `Wants` | Weak dependency on another unit. |
| `After` | Controls startup ordering. |

`After=network-online.target` controls ordering; it does not by itself guarantee that network connectivity is available. `Wants=network-online.target` requests that target as a dependency.

**[Service]**

Defines how the application process runs.

| Directive | Purpose |
|---|---|
| `Type=simple` | Treats the process started by `ExecStart` as the main service process. |
| `User` | Linux account used to run the process. |
| `Group` | Primary group used by the process. |
| `WorkingDirectory` | Application working directory. |
| `EnvironmentFile` | Loads environment variables. |
| `ExecStart` | Command used to start the application. |
| `Restart` | Defines restart behavior. |
| `RestartSec` | Delay before restarting. |
| `KillSignal` | Signal sent when stopping the service. |
| `TimeoutStopSec` | Maximum time allowed for stopping. |
| `StandardOutput` | Controls standard output destination. |
| `StandardError` | Controls standard error destination. |

**[Install]**

Defines how the service is enabled.

| Directive | Purpose |
|---|---|
| `WantedBy=multi-user.target` | Allows the service to be enabled for normal multi-user system startup. |

# 🗁 Understand systemd Service Types

The `Type` directive determines how systemd considers a service to have started.

| Type | Behavior | Typical use |
|---|---|---|
| `simple` | Main process starts immediately after execution begins. | Node.js, Python, and foreground applications. |
| `exec` | Startup is considered successful after the executable has been invoked successfully. | Applications requiring stronger execution validation. |
| `forking` | Main process forks and the parent exits. | Traditional daemon applications. |
| `oneshot` | Runs a task that may finish before the unit becomes active. | Initialization and maintenance scripts. |
| `notify` | Application notifies systemd when startup is complete. | Applications supporting systemd notification. |
| `idle` | Delays execution until other jobs are dispatched. | Specialized startup tasks. |

For most modern application servers, `simple` or `exec` is appropriate.

Do not use `forking` for a normal foreground Node.js or Python process.

# 🗁 Start and Enable the Service

After creating or modifying a unit file, reload systemd:

```bash
sudo systemctl daemon-reload
```

Start the application:

```bash
sudo systemctl start myapp
```

Check its status:

```bash
sudo systemctl status myapp
```

Enable automatic startup during boot:

```bash
sudo systemctl enable myapp
```

Enable and start in one command:

```bash
sudo systemctl enable --now myapp
```

Check whether the service is enabled:

```bash
systemctl is-enabled myapp
```

Check whether it is active:

```bash
systemctl is-active myapp
```

Test the application:

```bash
curl -i http://127.0.0.1:3000/health
```

# 🗁 Manage the Service Lifecycle

### 🖆 Start a Service

```bash
sudo systemctl start myapp
```

### 🖆 Stop a Service

```bash
sudo systemctl stop myapp
```

### 🖆 Restart a Service

```bash
sudo systemctl restart myapp
```

Restarting stops and starts the service.

### 🖆 Reload a Service

```bash
sudo systemctl reload myapp
```

This works only if the application unit defines a reload operation or supports the appropriate reload mechanism.

For an application that does not support configuration reloads, use:

```bash
sudo systemctl restart myapp
```

### 🖆 Reload systemd Configuration

After changing a unit file:

```bash
sudo systemctl daemon-reload
```

This reloads systemd's unit definitions. It does not automatically restart the application.

### 🖆 Disable Automatic Startup

```bash
sudo systemctl disable myapp
```

### 🖆 Stop and Disable a Service

```bash
sudo systemctl disable --now myapp
```

### 🖆 Mask and Unmask a Service

Masking prevents a service from being started manually or as a dependency:

```bash
sudo systemctl mask myapp
```

Undo masking:

```bash
sudo systemctl unmask myapp
```

Use masking when a service must be prevented from starting, not as a routine replacement for disabling it.

# 🗁 Configure Automatic Restart

A production application should recover from unexpected process failures.

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5
```

Common restart policies:

| Policy | Behavior |
|---|---|
| `no` | Never automatically restart. |
| `on-success` | Restart after successful exit. |
| `on-failure` | Restart after unsuccessful exit or certain abnormal terminations. |
| `on-abnormal` | Restart after abnormal termination. |
| `on-abort` | Restart after an uncaught signal. |
| `always` | Restart regardless of exit status, subject to systemd's restart limits. |

For a typical backend application:

```ini
Restart=on-failure
RestartSec=5
```

Systemd also applies restart rate limits. If a process repeatedly fails, it may eventually enter a failed state rather than restarting indefinitely.

Inspect and reset a failed service when appropriate:

```bash
sudo systemctl reset-failed myapp
sudo systemctl start myapp
```

Restart policies are not a substitute for application-level error handling, health checks, or monitoring.

# 🗁 Configure Service Dependencies

Applications may depend on other services, such as:

* Network availability.
* PostgreSQL.
* MySQL.
* Redis.
* A mounted filesystem.

Example service configuration:

```ini
[Unit]
Description=My Application
Requires=postgresql.service
After=postgresql.service
```

`Requires=` establishes a stronger dependency relationship. If the required unit is stopped or fails in certain circumstances, systemd may stop the dependent service as well.

`After=` controls ordering. It does not start the referenced service by itself.

For a dependency that should be requested but should not necessarily cause the application to fail when unavailable:

```ini
[Unit]
Wants=redis.service
After=redis.service
```

Choose dependencies according to the application's actual startup requirements.

For applications that can reconnect to databases after startup, application-level retry and connection recovery are often more reliable than depending exclusively on service startup ordering.

# 🗁 Configure Service Security

Systemd provides service-level security controls that reduce the application's access to the operating system.

A hardened service example:

```ini
[Service]
User=myapp
Group=myapp

WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp.env

ExecStart=/usr/bin/node /opt/myapp/server.js

Restart=on-failure
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true

ReadWritePaths=/var/lib/myapp
```

### 🖆 Understand Security Directives

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=true` | Prevents the process and its children from gaining additional privileges through mechanisms such as setuid. |
| `PrivateTmp=true` | Gives the service a private temporary directory. |
| `ProtectSystem=strict` | Makes most of the filesystem read-only for the service. |
| `ProtectHome=true` | Restricts access to user home directories. |
| `ReadWritePaths` | Explicitly permits writes to specified paths when filesystem protections are active. |

Security directives can affect applications that need to write files, access devices, or use particular system resources.

Test hardened configurations carefully before production rollout.

### 🖆 Store Application Data Outside the Code Directory

Use a dedicated writable data directory:

```bash
sudo mkdir -p /var/lib/myapp
sudo chown myapp:myapp /var/lib/myapp
sudo chmod 750 /var/lib/myapp
```

If the application needs this directory, configure:

```ini
ReadWritePaths=/var/lib/myapp
```

Keep application code read-only to the runtime account wherever practical.

# 🗁 Configure Resource Limits

Systemd can constrain CPU, memory, and process usage.

Example:

```ini
[Service]
MemoryMax=512M
CPUQuota=100%
TasksMax=100
```

| Directive | Purpose |
|---|---|
| `MemoryMax` | Sets the maximum memory limit for the service and its control group. |
| `CPUQuota` | Limits CPU time available to the service. |
| `TasksMax` | Limits the number of tasks in the service control group. |

These limits should reflect actual application requirements and server capacity.

Check service resource usage:

```bash
systemctl status myapp
```

Inspect control group details:

```bash
systemd-cgtop
```

Use realistic limits and monitor the application after applying them. A limit that is too restrictive can cause unexpected application failures.

# 🗁 Manage Application Logs with journalctl

Systemd captures service output in the journal.

View all available logs for the service:

```bash
sudo journalctl -u myapp
```

Follow logs in real time:

```bash
sudo journalctl -u myapp -f
```

Show recent logs:

```bash
sudo journalctl -u myapp -n 100
```

Show logs from the current boot:

```bash
sudo journalctl -u myapp -b
```

Show logs since a specific time:

```bash
sudo journalctl -u myapp --since "2026-12-05 08:00:00"
```

Show logs from the previous boot:

```bash
sudo journalctl -u myapp -b -1
```

Show only errors:

```bash
sudo journalctl -u myapp -p err
```

Display timestamps in UTC:

```bash
sudo journalctl -u myapp --utc
```

Check journal disk usage:

```bash
sudo journalctl --disk-usage
```

The journal may be configured as volatile or persistent depending on the system's journald configuration. For long-term operational retention, configure log persistence and retention policies according to infrastructure requirements.

# 🗁 Update an Application Deployment

A typical deployment update involves:

* Preparing a new application release.
* Installing dependencies.
* Updating configuration if required.
* Restarting the service.
* Verifying service health.
* Keeping the previous release available for rollback.

### 🖆 Example Application Update

Stop the service if the deployment strategy requires it:

```bash
sudo systemctl stop myapp
```

Update application files:

```bash
cd /opt/myapp
sudo git pull --ff-only
```

Install production dependencies:

```bash
sudo npm ci --omit=dev
```

Ensure ownership is correct:

```bash
sudo chown -R myapp:myapp /opt/myapp
```

Start the service:

```bash
sudo systemctl start myapp
```

Verify:

```bash
sudo systemctl status myapp
curl -fsS http://127.0.0.1:3000/health
```

For production systems, prefer immutable release directories rather than modifying the active application directory in place.

# 🗁 Use Release Directories and Rollback

A release-based structure makes it easier to deploy and restore application versions.

Example:

```text
/opt/myapp/
├── current -> releases/20261205-120000
├── releases/
│   ├── 20261204-180000/
│   └── 20261205-120000/
└── shared/
    └── config/
```

Configure the service to use the current release:

```ini
[Service]
WorkingDirectory=/opt/myapp/current
ExecStart=/usr/bin/node /opt/myapp/current/server.js
```

After preparing a new release, update the symbolic link:

```bash
sudo ln -sfn \
  /opt/myapp/releases/20261205-120000 \
  /opt/myapp/current
```

Restart the application:

```bash
sudo systemctl restart myapp
```

Verify the service:

```bash
sudo systemctl is-active myapp
curl -fsS http://127.0.0.1:3000/health
```

### 🖆 Roll Back to the Previous Release

If the new release fails, point the symbolic link to the previous release:

```bash
sudo ln -sfn \
  /opt/myapp/releases/20261204-180000 \
  /opt/myapp/current
```

Restart the service:

```bash
sudo systemctl restart myapp
```

Verify application health:

```bash
curl -fsS http://127.0.0.1:3000/health
```

A rollback of application files does not automatically reverse database schema changes. Use backward-compatible database migrations and maintain a separate database recovery strategy.

# 🗁 Create a systemd Timer

Systemd timers provide scheduled execution without requiring a traditional cron entry.

For example, create a backup task.

Create a script:

```bash
sudo nano /usr/local/bin/myapp-backup.sh
```

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_DIR="/var/backups/myapp"

mkdir -p "$BACKUP_DIR"

tar -czf "$BACKUP_DIR/myapp-$(date +%F-%H%M%S).tar.gz" \
  /var/lib/myapp
```

Set executable permissions:

```bash
sudo chmod 750 /usr/local/bin/myapp-backup.sh
```

Create a service unit:

```bash
sudo nano /etc/systemd/system/myapp-backup.service
```

Add:

```ini
[Unit]
Description=My Application Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/myapp-backup.sh
```

Create a timer unit:

```bash
sudo nano /etc/systemd/system/myapp-backup.timer
```

Add:

```ini
[Unit]
Description=Daily My Application Backup

[Timer]
OnCalendar=daily
Persistent=true
Unit=myapp-backup.service

[Install]
WantedBy=timers.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start the timer:

```bash
sudo systemctl enable --now myapp-backup.timer
```

List active timers:

```bash
systemctl list-timers
```

Run the backup service manually:

```bash
sudo systemctl start myapp-backup.service
```

Inspect backup logs:

```bash
sudo journalctl -u myapp-backup.service
```

The example script is a basic filesystem backup. Production backups should also account for database consistency, retention, off-site storage, encryption, and restore testing.

# 🗁 Troubleshooting

### 🖆 Service Fails to Start

Check service status:

```bash
sudo systemctl status myapp
```

Inspect recent logs:

```bash
sudo journalctl -u myapp -n 100 --no-pager
```

Validate the unit file:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service
```

Common causes:

* Incorrect executable path.
* Missing application files.
* Invalid environment file.
* Permission errors.
* Port already in use.
* Missing dependencies.
* Invalid systemd directives.

### 🖆 Permission Denied

Inspect application ownership:

```bash
ls -la /opt/myapp
```

Check the service identity:

```bash
systemctl show myapp -p User -p Group
```

Check access to the application directory:

```bash
namei -l /opt/myapp/server.js
```

Ensure the service user can read the application files and access its required directories.

### 🖆 Service Enters a Restart Loop

Inspect the logs:

```bash
sudo journalctl -u myapp -f
```

Check the restart policy:

```bash
systemctl show myapp -p Restart -p RestartUSec
```

Check whether systemd has applied a restart rate limit:

```bash
sudo systemctl status myapp
```

Correct the underlying application error before resetting the failed state:

```bash
sudo systemctl reset-failed myapp
sudo systemctl start myapp
```

### 🖆 Port Already in Use

Inspect the port:

```bash
sudo ss -tulpn | grep ':3000'
```

Identify the process:

```bash
sudo lsof -i :3000
```

If `lsof` is not installed:

```bash
sudo apt install -y lsof
```

Update the application port or stop the conflicting process after confirming that it is safe to do so.

### 🖆 Environment Variables Are Missing

Inspect the unit configuration:

```bash
sudo systemctl cat myapp
```

Check the environment file:

```bash
sudo ls -l /etc/myapp.env
```

Inspect environment variables visible to the service:

```bash
sudo systemctl show myapp -p Environment
```

Do not expose secrets in terminal output, logs, or support reports.

After changing the environment file, restart the service:

```bash
sudo systemctl restart myapp
```

### 🖆 Unit File Changes Are Not Applied

Reload the unit definitions:

```bash
sudo systemctl daemon-reload
```

Restart the service:

```bash
sudo systemctl restart myapp
```

Check the effective configuration:

```bash
sudo systemctl cat myapp
```

# 🗁 Useful systemd Commands

| Command | Purpose |
|---|---|
| `systemctl status myapp` | Display service status. |
| `sudo systemctl start myapp` | Start a service. |
| `sudo systemctl stop myapp` | Stop a service. |
| `sudo systemctl restart myapp` | Restart a service. |
| `sudo systemctl reload myapp` | Reload application configuration when supported. |
| `sudo systemctl enable myapp` | Enable automatic startup. |
| `sudo systemctl disable myapp` | Disable automatic startup. |
| `sudo systemctl enable --now myapp` | Enable and start a service. |
| `sudo systemctl daemon-reload` | Reload systemd unit definitions. |
| `sudo systemctl reset-failed myapp` | Clear the failed state and restart counters. |
| `sudo systemctl mask myapp` | Prevent the service from being started. |
| `sudo systemctl unmask myapp` | Remove a service mask. |
| `sudo journalctl -u myapp` | Display service logs. |
| `systemctl list-units --type=service` | List loaded service units. |
| `systemctl list-unit-files --type=service` | List installed service unit files. |
| `systemd-analyze verify myapp.service` | Verify a unit file. |

# 🗁 Production Best Practices

* Run applications under dedicated non-root accounts.
* Keep application source code separate from runtime data.
* Store secrets outside the application repository.
* Use absolute executable paths in unit files.
* Use `Restart=on-failure` for long-running services where appropriate.
* Configure graceful shutdown and suitable stop timeouts.
* Use health checks to verify application availability.
* Configure resource limits based on measured requirements.
* Apply systemd security restrictions and test compatibility.
* Keep logs accessible through journald or centralized logging.
* Monitor restart counts and service failures.
* Use release directories for production updates.
* Keep previous releases available for rollback.
* Make database migrations backward-compatible where possible.
* Test backup restoration instead of only checking backup creation.
* Validate unit files before deploying changes.
* Avoid running application processes as root.
* Document service dependencies and operational procedures.

# 🗁 Deployment Checklist

* [ ] Ubuntu server is updated.
* [ ] Application runtime is installed.
* [ ] Dedicated service user exists.
* [ ] Application files are deployed.
* [ ] Application ownership and permissions are correct.
* [ ] Environment variables are configured securely.
* [ ] systemd unit file is created.
* [ ] Executable paths are correct.
* [ ] Unit file passes validation.
* [ ] systemd configuration is reloaded.
* [ ] Service starts successfully.
* [ ] Automatic startup is enabled.
* [ ] Application health endpoint responds.
* [ ] Logs are accessible through `journalctl`.
* [ ] Restart behavior is tested.
* [ ] Service dependencies are configured appropriately.
* [ ] Resource and security settings are reviewed.
* [ ] Deployment and rollback procedures are documented.

# 🗁 Official Documentation

* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
* [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
* [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)
* [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
* [systemd.resource-control](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)
* [systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
* [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)

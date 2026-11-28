# systemd Service Files — Creating and Configuring Units

A systemd service file is a unit configuration file that defines how systemd manages a service.

It describes how to start, stop, reload, and supervise a service, along with its dependencies, execution environment, and runtime behavior.

Service files commonly use the `.service` extension.

Examples include:

```text
ssh.service
nginx.service
postgresql.service
docker.service
```

Administrators can use service files to manage existing applications or create custom services for their own applications and scripts.

# 🗁 Understand the Structure of a Service File

A systemd service file consists of several configuration sections.

The most common sections are:

| Section | Purpose |
|---|---|
| `[Unit]` | Description and dependencies |
| `[Service]` | Execution and service behavior |
| `[Install]` | Enablement and installation relationships |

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

Each section defines a different aspect of service management.

# 🗁 Understand the Unit Section

The `[Unit]` section describes the service and its relationships with other units.

Common directives include:

| Directive | Purpose |
|---|---|
| `Description=` | Human-readable service description |
| `Documentation=` | Documentation references |
| `After=` | Ordering relationship |
| `Before=` | Reverse ordering relationship |
| `Requires=` | Strong dependency relationship |
| `Wants=` | Weak dependency relationship |
| `Conflicts=` | Units that cannot run alongside this unit |
| `PartOf=` | Propagates certain stop and restart operations |

Example:

```ini
[Unit]
Description=Custom Web Application
Documentation=https://example.com/docs
After=network.target
Wants=network-online.target
```

**Important:** `After=` controls ordering. It does not automatically create a dependency or start the referenced unit.

For example:

```ini
After=network.target
```

means the service is ordered after `network.target` when both units are part of the same transaction.

# 🗁 Understand Service Dependencies

Systemd provides several dependency directives.

**Requires**

Creates a strong dependency relationship.

```ini
[Unit]
Requires=postgresql.service
After=postgresql.service
```

This configuration requires PostgreSQL as a dependency and orders the application after it.

**Wants**

Creates a weaker dependency relationship.

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

The referenced unit is pulled into the transaction, but its failure does not normally prevent the requesting unit from starting.

**BindsTo**

Creates a stronger relationship than `Requires` in certain lifecycle situations.

```ini
[Unit]
BindsTo=example-device.service
After=example-device.service
```

If the bound unit unexpectedly becomes inactive, systemd can stop the dependent service.

**Conflicts**

Defines units that cannot be active together.

```ini
[Unit]
Conflicts=maintenance-mode.service
```

**PartOf**

Propagates stop and restart operations from the specified parent unit.

```ini
[Unit]
PartOf=application-stack.target
```

Dependency behavior depends on the relationship type and transaction ordering. Use the systemd unit documentation when designing complex dependencies.

# 🗁 Understand the Service Section

The `[Service]` section defines how systemd executes and manages the application.

Important directives include:

| Directive | Purpose |
|---|---|
| `Type=` | Defines service startup behavior |
| `ExecStart=` | Main startup command |
| `ExecStartPre=` | Command executed before startup |
| `ExecStartPost=` | Command executed after startup |
| `ExecStop=` | Command used to stop the service |
| `ExecReload=` | Command used to reload configuration |
| `Restart=` | Automatic restart policy |
| `RestartSec=` | Delay before restarting |
| `User=` | Account used to run the service |
| `Group=` | Group used to run the service |
| `WorkingDirectory=` | Service working directory |
| `Environment=` | Environment variables |
| `EnvironmentFile=` | External environment file |
| `StandardOutput=` | Standard output destination |
| `StandardError=` | Standard error destination |

Example:

```ini
[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node /opt/example-app/server.js
Restart=on-failure
RestartSec=5
```

This service runs a Node.js application under a dedicated account.

# 🗁 Understand Service Types

The `Type=` directive determines how systemd interprets service startup.

| Type | Description |
|---|---|
| `simple` | Service process starts directly |
| `exec` | systemd waits until the configured executable has been successfully executed |
| `forking` | Main process forks and the original process exits |
| `oneshot` | Performs a short-lived operation |
| `notify` | Service signals readiness through systemd notification |
| `dbus` | Service becomes ready after acquiring its configured D-Bus name |

**Simple service**

```ini
[Service]
Type=simple
ExecStart=/usr/bin/example-app
```

Suitable for applications that remain in the foreground.

**Exec service**

```ini
[Service]
Type=exec
ExecStart=/usr/bin/example-app
```

Useful when successful execution of the configured program should be distinguished from merely starting the service process.

**Forking service**

```ini
[Service]
Type=forking
ExecStart=/usr/sbin/example-daemon
PIDFile=/run/example-daemon.pid
```

Used by traditional daemons that fork into the background.

**Oneshot service**

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

Suitable for tasks that execute and then exit.

A oneshot service can remain in the active state after its command completes when configured with:

```ini
RemainAfterExit=yes
```

**Notify service**

```ini
[Service]
Type=notify
ExecStart=/usr/bin/example-app
```

The application must support systemd's notification protocol and signal readiness appropriately.

**DBus service**

```ini
[Service]
Type=dbus
BusName=com.example.Application
ExecStart=/usr/bin/example-app
```

Used by services that acquire a configured D-Bus name.

# 🗁 Configure ExecStart

`ExecStart=` specifies the command systemd executes to start the service.

Example:

```ini
[Service]
ExecStart=/usr/bin/python3 /opt/example-app/app.py
```

Another example:

```ini
[Service]
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Use absolute executable paths for predictable service execution.

Systemd does not automatically interpret `ExecStart=` as a shell command.

For example, this is not equivalent to running a command through Bash:

```ini
ExecStart=echo "Hello" && echo "World"
```

If shell syntax is required, explicitly invoke a shell:

```ini
ExecStart=/bin/bash -c 'echo "Hello" && echo "World"'
```

For complex application startup logic, a dedicated executable script is often easier to maintain.

# 🗁 Configure Startup and Shutdown Commands

Systemd supports several execution directives.

**ExecStartPre**

Runs before the main startup command.

```ini
[Service]
ExecStartPre=/usr/bin/mkdir -p /var/lib/example-app
ExecStart=/usr/bin/example-app
```

**ExecStartPost**

Runs after the main startup command has been started.

```ini
[Service]
ExecStart=/usr/bin/example-app
ExecStartPost=/usr/local/bin/notify-start.sh
```

For services that require readiness signaling, `ExecStartPost=` ordering and completion behavior should be considered carefully.

**ExecStop**

Defines a command for stopping the service.

```ini
[Service]
ExecStart=/usr/bin/example-app
ExecStop=/usr/local/bin/stop-example.sh
```

Systemd normally manages process termination itself, so a custom stop command is only necessary when the application requires special shutdown handling.

**ExecReload**

Defines how the service reloads its configuration.

```ini
[Service]
ExecStart=/usr/sbin/nginx -g 'daemon off;'
ExecReload=/usr/sbin/nginx -s reload
```

The reload command should be appropriate for the application and its execution environment.

# 🗁 Configure Restart Policies

The `Restart=` directive controls automatic service restart behavior.

Common values include:

| Value | Behavior |
|---|---|
| `no` | Never automatically restart |
| `always` | Restart regardless of exit status, subject to systemd's restart rules |
| `on-success` | Restart after successful exit |
| `on-failure` | Restart after failure |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort` | Restart after an uncaught signal |
| `on-watchdog` | Restart after watchdog timeout |

Example:

```ini
[Service]
Type=simple
ExecStart=/usr/bin/example-app
Restart=on-failure
RestartSec=5
```

This configuration asks systemd to restart the service after a failure, with a five-second delay.

Restart policies are affected by systemd's restart limits and the type of service.

# 🗁 Configure Restart Limits

Repeated failures can cause a service to enter a failed state.

Use restart-limit directives to control restart attempts.

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Restart=on-failure
RestartSec=5
```

In this example:

* The restart limit is evaluated over a 60-second interval.
* Five start attempts are permitted within that interval.
* Further attempts can be refused until the limit is reset or its interval expires.

After correcting the underlying issue, inspect and reset the failed state when appropriate:

```bash
sudo systemctl reset-failed example.service
```

# 🗁 Configure User and Group

Services should generally run with only the privileges they require.

Use `User=` and `Group=` to select the execution account.

```ini
[Service]
User=appuser
Group=appgroup
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Create a dedicated system account:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser
```

Create an application directory:

```bash
sudo mkdir -p /opt/example-app
```

Assign ownership:

```bash
sudo chown -R appuser:appgroup /opt/example-app
```

A dedicated service account reduces unnecessary access to the operating system.

# 🗁 Configure the Working Directory

`WorkingDirectory=` defines the working directory used by the service.

```ini
[Service]
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node server.js
```

This is useful when an application expects to load configuration files or other resources relative to its project directory.

For example:

```text
/opt/example-app/
├── server.js
├── package.json
├── config/
└── logs/
```

If the directory does not exist or is inaccessible, service startup can fail.

# 🗁 Configure Environment Variables

Use `Environment=` to define environment variables.

```ini
[Service]
Environment=NODE_ENV=production
Environment=PORT=3000
Environment=LOG_LEVEL=info
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Multiple environment variables can be defined using separate directives.

Use `EnvironmentFile=` to load variables from an external file.

```ini
[Service]
EnvironmentFile=/etc/example-app/environment
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Example environment file:

```text
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

An optional environment file can be specified with a leading hyphen:

```ini
EnvironmentFile=-/etc/example-app/environment
```

The leading hyphen tells systemd not to treat a missing file as a fatal error.

Avoid storing sensitive credentials directly in ordinary unit files. Use an appropriate protected credential-management mechanism when secrets are required.

# 🗁 Configure Standard Output and Error

Systemd can direct application output to different destinations.

Example:

```ini
[Service]
StandardOutput=journal
StandardError=journal
```

This sends standard output and standard error to the systemd journal.

Inspect the logs:

```bash
journalctl -u example.service
```

Other supported destinations include:

```ini
StandardOutput=null
StandardOutput=inherit
StandardError=inherit
```

The exact supported options depend on the systemd version.

# 🗁 Configure Service Security

Systemd provides directives that help restrict a service's access to the operating system.

Examples include:

```ini
[Service]
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
```

Their purposes include:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=` | Prevents gaining additional privileges through execution |
| `PrivateTmp=` | Provides a private temporary directory |
| `ProtectSystem=` | Restricts write access to system directories |
| `ProtectHome=` | Restricts access to user home directories |
| `ReadOnlyPaths=` | Makes specified paths read-only |
| `ReadWritePaths=` | Defines paths where writing is permitted |
| `PrivateDevices=` | Provides restricted device access |
| `ProtectKernelTunables=` | Restricts modification of kernel tunables |
| `ProtectKernelModules=` | Restricts kernel module operations |
| `RestrictAddressFamilies=` | Restricts permitted socket address families |

Example:

```ini
[Service]
User=appuser
Group=appgroup
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/example-app
```

Security restrictions must match the application's actual requirements.

A service may fail if it needs access to a directory, device, or system resource that the restrictions prohibit.

# 🗁 Configure Resource Limits

Systemd can apply resource controls to services.

Examples:

```ini
[Service]
MemoryMax=512M
CPUQuota=50%
TasksMax=100
```

These settings can help limit resource consumption.

| Directive | Purpose |
|---|---|
| `MemoryMax=` | Limits memory consumption |
| `MemoryHigh=` | Applies memory pressure control |
| `CPUQuota=` | Limits CPU time allocation |
| `CPUWeight=` | Controls relative CPU scheduling weight |
| `TasksMax=` | Limits the number of tasks |
| `LimitNOFILE=` | Sets the maximum number of open file descriptors |

Resource control behavior depends on the available kernel and cgroup configuration.

# 🗁 Understand the Install Section

The `[Install]` section defines how a unit participates in installation operations such as `systemctl enable`.

Common directives include:

| Directive | Purpose |
|---|---|
| `WantedBy=` | Creates a relationship with a target through a `.wants/` directory |
| `RequiredBy=` | Creates a relationship through a `.requires/` directory |
| `Alias=` | Defines additional unit names |
| `Also=` | Includes additional units in enable or disable operations |

Example:

```ini
[Install]
WantedBy=multi-user.target
```

This allows the service to be enabled for the multi-user target.

For example:

```bash
sudo systemctl enable example.service
```

Systemd creates the appropriate enablement links based on the unit's installation configuration.

The `[Install]` section is not used to determine the service's runtime startup behavior directly. It provides information for installation and enablement operations.

# 🗁 Create a Custom systemd Service

Consider a Node.js application:

```text
/opt/example-app/
├── server.js
├── package.json
└── node_modules/
```

The application starts with:

```bash
node /opt/example-app/server.js
```

Instead of starting it manually, create a systemd service.

**Step 1: Create a service account**

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser
```

**Step 2: Create the application directory**

```bash
sudo mkdir -p /opt/example-app
```

Place the application files in this directory.

**Step 3: Set directory ownership**

```bash
sudo chown -R appuser:appuser /opt/example-app
```

**Step 4: Create the service file**

```bash
sudo nano /etc/systemd/system/example-app.service
```

Add:

```ini
[Unit]
Description=Example Node.js Application
After=network.target

[Service]
Type=exec
User=appuser
Group=appuser
WorkingDirectory=/opt/example-app
Environment=NODE_ENV=production
Environment=PORT=3000
ExecStart=/usr/bin/node /opt/example-app/server.js
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Step 5: Reload systemd**

```bash
sudo systemctl daemon-reload
```

**Step 6: Enable and start the service**

```bash
sudo systemctl enable --now example-app.service
```

**Step 7: Check the service**

```bash
systemctl status example-app.service
```

**Step 8: Inspect application logs**

```bash
journalctl -u example-app.service -f
```

The `-f` option follows new log entries as they are generated.

# 🗁 Understand Service File Locations

Systemd searches different locations for unit files.

Important system-level locations include:

| Location | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-managed unit files and overrides |
| `/run/systemd/system/` | Runtime-generated or temporary unit files |
| `/usr/lib/systemd/system/` | Vendor-provided unit files on many distributions |
| `/lib/systemd/system/` | Vendor-provided unit files on some distributions |

The exact vendor directory depends on the Linux distribution and filesystem layout.

For custom administrator-managed services, use:

```text
/etc/systemd/system/
```

For example:

```text
/etc/systemd/system/example.service
```

Avoid modifying vendor-provided unit files directly. Use administrator overrides or drop-in configurations instead.

# 🗁 Understand Unit File Overrides

Systemd supports drop-in configuration files.

A drop-in allows administrators to override selected unit settings without replacing the complete vendor unit file.

For example:

```text
/etc/systemd/system/nginx.service.d/override.conf
```

Create or edit an override using:

```bash
sudo systemctl edit nginx.service
```

Example:

```ini
[Service]
Restart=on-failure
RestartSec=10
```

Save the file and reload the configuration when necessary:

```bash
sudo systemctl daemon-reload
```

Restart the service if the changes require it:

```bash
sudo systemctl restart nginx.service
```

Inspect the effective configuration:

```bash
systemctl cat nginx.service
```

Drop-in files are particularly useful when customizing vendor-managed services.

# 🗁 Reset Service Overrides

Remove administrator-created overrides using:

```bash
sudo systemctl revert nginx.service
```

This removes applicable administrator-created drop-ins and replacement unit files for the specified unit.

Inspect the resulting configuration:

```bash
systemctl cat nginx.service
```

Use this command carefully because it removes local customizations.

# 🗁 Validate Service Files

Before deploying a custom service, validate its unit definition.

Use:

```bash
systemd-analyze verify /etc/systemd/system/example-app.service
```

This checks unit files for various configuration problems.

After modifying a service file:

```bash
sudo systemctl daemon-reload
```

Then attempt to start the service:

```bash
sudo systemctl start example-app.service
```

Inspect the result:

```bash
systemctl status example-app.service
```

Review logs:

```bash
journalctl -u example-app.service -n 50
```

# 🗁 Common Service File Mistakes

| Problem | Possible cause | Solution |
|---|---|---|
| Service cannot start | Incorrect `ExecStart=` path | Verify executable location |
| Permission denied | Incorrect user or file permissions | Check ownership and permissions |
| Application cannot find files | Incorrect working directory | Configure `WorkingDirectory=` |
| Environment variables missing | Incorrect environment configuration | Inspect `Environment=` and `EnvironmentFile=` |
| Changes are not applied | systemd has not reloaded unit definitions | Run `daemon-reload` |
| Service repeatedly restarts | Application crashes or restart policy is too aggressive | Inspect logs and fix the application |
| Service starts too early | Incorrect dependency or ordering configuration | Review `After=`, `Wants=`, and `Requires=` |
| Service cannot write files | Directory permissions or sandbox restrictions | Review ownership and security directives |
| Service cannot reload | Missing or incorrect `ExecReload=` | Configure an application-supported reload command |

# 🗁 Practical Exercises

**Exercise: Inspect an existing service file**

```bash
systemctl cat ssh.service
```

**Exercise: Find service unit directories**

```bash
systemd-analyze unit-paths
```

**Exercise: Create a simple oneshot service**

Create a script:

```bash
sudo nano /usr/local/bin/example-task.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Task executed at $(date)" >> /var/log/example-task.log
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/example-task.sh
```

Create the service:

```bash
sudo nano /etc/systemd/system/example-task.service
```

Add:

```ini
[Unit]
Description=Example One-shot Task

[Service]
Type=oneshot
ExecStart=/usr/local/bin/example-task.sh
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Execute the task:

```bash
sudo systemctl start example-task.service
```

Check the output:

```bash
cat /var/log/example-task.log
```

**Exercise: Create a restartable application service**

Create a service file for a simple long-running application.

Include:

* A meaningful description.
* A dedicated execution user.
* A working directory.
* An absolute executable path.
* A restart policy.
* A suitable startup target.

**Exercise: Customize an existing service**

```bash
sudo systemctl edit ssh.service
```

Add an appropriate override, then inspect it:

```bash
systemctl cat ssh.service
```

**Exercise: Validate a unit file**

```bash
systemd-analyze verify /etc/systemd/system/example-app.service
```

**Exercise: Inspect service dependencies**

```bash
systemctl list-dependencies example-app.service
```

# 🗁 Knowledge Check

1. What is a systemd service file?
2. Which sections are commonly used in a service unit?
3. What is the purpose of the `[Unit]` section?
4. What is the difference between `After=` and `Requires=`?
5. What does `Wants=` do?
6. What is the purpose of the `[Service]` section?
7. What is the difference between `Type=simple` and `Type=oneshot`?
8. When should `Type=notify` be used?
9. What does `ExecStart=` define?
10. Why does systemd not automatically interpret `ExecStart=` as a shell command?
11. What is the purpose of `Restart=on-failure`?
12. How do `User=` and `Group=` improve service isolation?
13. What is the purpose of `WorkingDirectory=`?
14. How can environment variables be supplied to a service?
15. What does `WantedBy=multi-user.target` mean?
16. What is the difference between a vendor unit file and an administrator override?
17. Where should custom system-level service files normally be stored?
18. What is a systemd drop-in configuration?
19. How can a service file be validated?
20. Why is `systemctl daemon-reload` needed after changing unit definitions?

# 🗁 Key Takeaways

* A systemd service file defines how a service is started and managed.
* `.service` files commonly contain `[Unit]`, `[Service]`, and `[Install]` sections.
* `[Unit]` defines descriptions, dependencies, and ordering.
* `[Service]` defines execution behavior, users, environment, and restart policies.
* `[Install]` defines relationships used by enablement operations.
* `Type=` controls how systemd interprets service startup.
* `ExecStart=` defines the main executable.
* `Restart=` controls automatic restart behavior.
* Dedicated service accounts help reduce unnecessary privileges.
* Environment variables and working directories make application execution more predictable.
* Systemd security directives can restrict service access.
* Resource controls help limit CPU, memory, and task consumption.
* Administrator-managed service files belong in `/etc/systemd/system/`.
* Drop-in files allow targeted customization without replacing vendor unit files.
* `systemd-analyze verify` helps validate unit definitions.

* `systemctl daemon-reload` makes systemd reread modified unit configuration.# 🗁 systemd Service Files — Creating and Configuring Units

A systemd service file is a unit configuration file that defines how systemd manages a service.

It describes how to start, stop, reload, and supervise a service, along with its dependencies, execution environment, and runtime behavior.

Service files commonly use the `.service` extension.

Examples include:

```text
ssh.service
nginx.service
postgresql.service
docker.service
```

Administrators can use service files to manage existing applications or create custom services for their own applications and scripts.

# 🗁 Understand the Structure of a Service File

A systemd service file consists of several configuration sections.

The most common sections are:

| Section | Purpose |
|---|---|
| `[Unit]` | Description and dependencies |
| `[Service]` | Execution and service behavior |
| `[Install]` | Enablement and installation relationships |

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

Each section defines a different aspect of service management.

# 🗁 Understand the Unit Section

The `[Unit]` section describes the service and its relationships with other units.

Common directives include:

| Directive | Purpose |
|---|---|
| `Description=` | Human-readable service description |
| `Documentation=` | Documentation references |
| `After=` | Ordering relationship |
| `Before=` | Reverse ordering relationship |
| `Requires=` | Strong dependency relationship |
| `Wants=` | Weak dependency relationship |
| `Conflicts=` | Units that cannot run alongside this unit |
| `PartOf=` | Propagates certain stop and restart operations |

Example:

```ini
[Unit]
Description=Custom Web Application
Documentation=https://example.com/docs
After=network.target
Wants=network-online.target
```

**Important:** `After=` controls ordering. It does not automatically create a dependency or start the referenced unit.

For example:

```ini
After=network.target
```

means the service is ordered after `network.target` when both units are part of the same transaction.

# 🗁 Understand Service Dependencies

Systemd provides several dependency directives.

**Requires**

Creates a strong dependency relationship.

```ini
[Unit]
Requires=postgresql.service
After=postgresql.service
```

This configuration requires PostgreSQL as a dependency and orders the application after it.

**Wants**

Creates a weaker dependency relationship.

```ini
[Unit]
Wants=network-online.target
After=network-online.target
```

The referenced unit is pulled into the transaction, but its failure does not normally prevent the requesting unit from starting.

**BindsTo**

Creates a stronger relationship than `Requires` in certain lifecycle situations.

```ini
[Unit]
BindsTo=example-device.service
After=example-device.service
```

If the bound unit unexpectedly becomes inactive, systemd can stop the dependent service.

**Conflicts**

Defines units that cannot be active together.

```ini
[Unit]
Conflicts=maintenance-mode.service
```

**PartOf**

Propagates stop and restart operations from the specified parent unit.

```ini
[Unit]
PartOf=application-stack.target
```

Dependency behavior depends on the relationship type and transaction ordering. Use the systemd unit documentation when designing complex dependencies.

# 🗁 Understand the Service Section

The `[Service]` section defines how systemd executes and manages the application.

Important directives include:

| Directive | Purpose |
|---|---|
| `Type=` | Defines service startup behavior |
| `ExecStart=` | Main startup command |
| `ExecStartPre=` | Command executed before startup |
| `ExecStartPost=` | Command executed after startup |
| `ExecStop=` | Command used to stop the service |
| `ExecReload=` | Command used to reload configuration |
| `Restart=` | Automatic restart policy |
| `RestartSec=` | Delay before restarting |
| `User=` | Account used to run the service |
| `Group=` | Group used to run the service |
| `WorkingDirectory=` | Service working directory |
| `Environment=` | Environment variables |
| `EnvironmentFile=` | External environment file |
| `StandardOutput=` | Standard output destination |
| `StandardError=` | Standard error destination |

Example:

```ini
[Service]
Type=simple
User=appuser
Group=appgroup
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node /opt/example-app/server.js
Restart=on-failure
RestartSec=5
```

This service runs a Node.js application under a dedicated account.

# 🗁 Understand Service Types

The `Type=` directive determines how systemd interprets service startup.

| Type | Description |
|---|---|
| `simple` | Service process starts directly |
| `exec` | systemd waits until the configured executable has been successfully executed |
| `forking` | Main process forks and the original process exits |
| `oneshot` | Performs a short-lived operation |
| `notify` | Service signals readiness through systemd notification |
| `dbus` | Service becomes ready after acquiring its configured D-Bus name |

**Simple service**

```ini
[Service]
Type=simple
ExecStart=/usr/bin/example-app
```

Suitable for applications that remain in the foreground.

**Exec service**

```ini
[Service]
Type=exec
ExecStart=/usr/bin/example-app
```

Useful when successful execution of the configured program should be distinguished from merely starting the service process.

**Forking service**

```ini
[Service]
Type=forking
ExecStart=/usr/sbin/example-daemon
PIDFile=/run/example-daemon.pid
```

Used by traditional daemons that fork into the background.

**Oneshot service**

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

Suitable for tasks that execute and then exit.

A oneshot service can remain in the active state after its command completes when configured with:

```ini
RemainAfterExit=yes
```

**Notify service**

```ini
[Service]
Type=notify
ExecStart=/usr/bin/example-app
```

The application must support systemd's notification protocol and signal readiness appropriately.

**DBus service**

```ini
[Service]
Type=dbus
BusName=com.example.Application
ExecStart=/usr/bin/example-app
```

Used by services that acquire a configured D-Bus name.

# 🗁 Configure ExecStart

`ExecStart=` specifies the command systemd executes to start the service.

Example:

```ini
[Service]
ExecStart=/usr/bin/python3 /opt/example-app/app.py
```

Another example:

```ini
[Service]
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Use absolute executable paths for predictable service execution.

Systemd does not automatically interpret `ExecStart=` as a shell command.

For example, this is not equivalent to running a command through Bash:

```ini
ExecStart=echo "Hello" && echo "World"
```

If shell syntax is required, explicitly invoke a shell:

```ini
ExecStart=/bin/bash -c 'echo "Hello" && echo "World"'
```

For complex application startup logic, a dedicated executable script is often easier to maintain.

# 🗁 Configure Startup and Shutdown Commands

Systemd supports several execution directives.

**ExecStartPre**

Runs before the main startup command.

```ini
[Service]
ExecStartPre=/usr/bin/mkdir -p /var/lib/example-app
ExecStart=/usr/bin/example-app
```

**ExecStartPost**

Runs after the main startup command has been started.

```ini
[Service]
ExecStart=/usr/bin/example-app
ExecStartPost=/usr/local/bin/notify-start.sh
```

For services that require readiness signaling, `ExecStartPost=` ordering and completion behavior should be considered carefully.

**ExecStop**

Defines a command for stopping the service.

```ini
[Service]
ExecStart=/usr/bin/example-app
ExecStop=/usr/local/bin/stop-example.sh
```

Systemd normally manages process termination itself, so a custom stop command is only necessary when the application requires special shutdown handling.

**ExecReload**

Defines how the service reloads its configuration.

```ini
[Service]
ExecStart=/usr/sbin/nginx -g 'daemon off;'
ExecReload=/usr/sbin/nginx -s reload
```

The reload command should be appropriate for the application and its execution environment.

# 🗁 Configure Restart Policies

The `Restart=` directive controls automatic service restart behavior.

Common values include:

| Value | Behavior |
|---|---|
| `no` | Never automatically restart |
| `always` | Restart regardless of exit status, subject to systemd's restart rules |
| `on-success` | Restart after successful exit |
| `on-failure` | Restart after failure |
| `on-abnormal` | Restart after abnormal termination |
| `on-abort` | Restart after an uncaught signal |
| `on-watchdog` | Restart after watchdog timeout |

Example:

```ini
[Service]
Type=simple
ExecStart=/usr/bin/example-app
Restart=on-failure
RestartSec=5
```

This configuration asks systemd to restart the service after a failure, with a five-second delay.

Restart policies are affected by systemd's restart limits and the type of service.

# 🗁 Configure Restart Limits

Repeated failures can cause a service to enter a failed state.

Use restart-limit directives to control restart attempts.

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Restart=on-failure
RestartSec=5
```

In this example:

* The restart limit is evaluated over a 60-second interval.
* Five start attempts are permitted within that interval.
* Further attempts can be refused until the limit is reset or its interval expires.

After correcting the underlying issue, inspect and reset the failed state when appropriate:

```bash
sudo systemctl reset-failed example.service
```

# 🗁 Configure User and Group

Services should generally run with only the privileges they require.

Use `User=` and `Group=` to select the execution account.

```ini
[Service]
User=appuser
Group=appgroup
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Create a dedicated system account:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser
```

Create an application directory:

```bash
sudo mkdir -p /opt/example-app
```

Assign ownership:

```bash
sudo chown -R appuser:appgroup /opt/example-app
```

A dedicated service account reduces unnecessary access to the operating system.

# 🗁 Configure the Working Directory

`WorkingDirectory=` defines the working directory used by the service.

```ini
[Service]
WorkingDirectory=/opt/example-app
ExecStart=/usr/bin/node server.js
```

This is useful when an application expects to load configuration files or other resources relative to its project directory.

For example:

```text
/opt/example-app/
├── server.js
├── package.json
├── config/
└── logs/
```

If the directory does not exist or is inaccessible, service startup can fail.

# 🗁 Configure Environment Variables

Use `Environment=` to define environment variables.

```ini
[Service]
Environment=NODE_ENV=production
Environment=PORT=3000
Environment=LOG_LEVEL=info
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Multiple environment variables can be defined using separate directives.

Use `EnvironmentFile=` to load variables from an external file.

```ini
[Service]
EnvironmentFile=/etc/example-app/environment
ExecStart=/usr/bin/node /opt/example-app/server.js
```

Example environment file:

```text
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

An optional environment file can be specified with a leading hyphen:

```ini
EnvironmentFile=-/etc/example-app/environment
```

The leading hyphen tells systemd not to treat a missing file as a fatal error.

Avoid storing sensitive credentials directly in ordinary unit files. Use an appropriate protected credential-management mechanism when secrets are required.

# 🗁 Configure Standard Output and Error

Systemd can direct application output to different destinations.

Example:

```ini
[Service]
StandardOutput=journal
StandardError=journal
```

This sends standard output and standard error to the systemd journal.

Inspect the logs:

```bash
journalctl -u example.service
```

Other supported destinations include:

```ini
StandardOutput=null
StandardOutput=inherit
StandardError=inherit
```

The exact supported options depend on the systemd version.

# 🗁 Configure Service Security

Systemd provides directives that help restrict a service's access to the operating system.

Examples include:

```ini
[Service]
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
```

Their purposes include:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=` | Prevents gaining additional privileges through execution |
| `PrivateTmp=` | Provides a private temporary directory |
| `ProtectSystem=` | Restricts write access to system directories |
| `ProtectHome=` | Restricts access to user home directories |
| `ReadOnlyPaths=` | Makes specified paths read-only |
| `ReadWritePaths=` | Defines paths where writing is permitted |
| `PrivateDevices=` | Provides restricted device access |
| `ProtectKernelTunables=` | Restricts modification of kernel tunables |
| `ProtectKernelModules=` | Restricts kernel module operations |
| `RestrictAddressFamilies=` | Restricts permitted socket address families |

Example:

```ini
[Service]
User=appuser
Group=appgroup
NoNewPrivileges=yes
PrivateTmp=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/example-app
```

Security restrictions must match the application's actual requirements.

A service may fail if it needs access to a directory, device, or system resource that the restrictions prohibit.

# 🗁 Configure Resource Limits

Systemd can apply resource controls to services.

Examples:

```ini
[Service]
MemoryMax=512M
CPUQuota=50%
TasksMax=100
```

These settings can help limit resource consumption.

| Directive | Purpose |
|---|---|
| `MemoryMax=` | Limits memory consumption |
| `MemoryHigh=` | Applies memory pressure control |
| `CPUQuota=` | Limits CPU time allocation |
| `CPUWeight=` | Controls relative CPU scheduling weight |
| `TasksMax=` | Limits the number of tasks |
| `LimitNOFILE=` | Sets the maximum number of open file descriptors |

Resource control behavior depends on the available kernel and cgroup configuration.

# 🗁 Understand the Install Section

The `[Install]` section defines how a unit participates in installation operations such as `systemctl enable`.

Common directives include:

| Directive | Purpose |
|---|---|
| `WantedBy=` | Creates a relationship with a target through a `.wants/` directory |
| `RequiredBy=` | Creates a relationship through a `.requires/` directory |
| `Alias=` | Defines additional unit names |
| `Also=` | Includes additional units in enable or disable operations |

Example:

```ini
[Install]
WantedBy=multi-user.target
```

This allows the service to be enabled for the multi-user target.

For example:

```bash
sudo systemctl enable example.service
```

Systemd creates the appropriate enablement links based on the unit's installation configuration.

The `[Install]` section is not used to determine the service's runtime startup behavior directly. It provides information for installation and enablement operations.

# 🗁 Create a Custom systemd Service

Consider a Node.js application:

```text
/opt/example-app/
├── server.js
├── package.json
└── node_modules/
```

The application starts with:

```bash
node /opt/example-app/server.js
```

Instead of starting it manually, create a systemd service.

**Step 1: Create a service account**

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appuser
```

**Step 2: Create the application directory**

```bash
sudo mkdir -p /opt/example-app
```

Place the application files in this directory.

**Step 3: Set directory ownership**

```bash
sudo chown -R appuser:appuser /opt/example-app
```

**Step 4: Create the service file**

```bash
sudo nano /etc/systemd/system/example-app.service
```

Add:

```ini
[Unit]
Description=Example Node.js Application
After=network.target

[Service]
Type=exec
User=appuser
Group=appuser
WorkingDirectory=/opt/example-app
Environment=NODE_ENV=production
Environment=PORT=3000
ExecStart=/usr/bin/node /opt/example-app/server.js
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Step 5: Reload systemd**

```bash
sudo systemctl daemon-reload
```

**Step 6: Enable and start the service**

```bash
sudo systemctl enable --now example-app.service
```

**Step 7: Check the service**

```bash
systemctl status example-app.service
```

**Step 8: Inspect application logs**

```bash
journalctl -u example-app.service -f
```

The `-f` option follows new log entries as they are generated.

# 🗁 Understand Service File Locations

Systemd searches different locations for unit files.

Important system-level locations include:

| Location | Purpose |
|---|---|
| `/etc/systemd/system/` | Administrator-managed unit files and overrides |
| `/run/systemd/system/` | Runtime-generated or temporary unit files |
| `/usr/lib/systemd/system/` | Vendor-provided unit files on many distributions |
| `/lib/systemd/system/` | Vendor-provided unit files on some distributions |

The exact vendor directory depends on the Linux distribution and filesystem layout.

For custom administrator-managed services, use:

```text
/etc/systemd/system/
```

For example:

```text
/etc/systemd/system/example.service
```

Avoid modifying vendor-provided unit files directly. Use administrator overrides or drop-in configurations instead.

# 🗁 Understand Unit File Overrides

Systemd supports drop-in configuration files.

A drop-in allows administrators to override selected unit settings without replacing the complete vendor unit file.

For example:

```text
/etc/systemd/system/nginx.service.d/override.conf
```

Create or edit an override using:

```bash
sudo systemctl edit nginx.service
```

Example:

```ini
[Service]
Restart=on-failure
RestartSec=10
```

Save the file and reload the configuration when necessary:

```bash
sudo systemctl daemon-reload
```

Restart the service if the changes require it:

```bash
sudo systemctl restart nginx.service
```

Inspect the effective configuration:

```bash
systemctl cat nginx.service
```

Drop-in files are particularly useful when customizing vendor-managed services.

# 🗁 Reset Service Overrides

Remove administrator-created overrides using:

```bash
sudo systemctl revert nginx.service
```

This removes applicable administrator-created drop-ins and replacement unit files for the specified unit.

Inspect the resulting configuration:

```bash
systemctl cat nginx.service
```

Use this command carefully because it removes local customizations.

# 🗁 Validate Service Files

Before deploying a custom service, validate its unit definition.

Use:

```bash
systemd-analyze verify /etc/systemd/system/example-app.service
```

This checks unit files for various configuration problems.

After modifying a service file:

```bash
sudo systemctl daemon-reload
```

Then attempt to start the service:

```bash
sudo systemctl start example-app.service
```

Inspect the result:

```bash
systemctl status example-app.service
```

Review logs:

```bash
journalctl -u example-app.service -n 50
```

# 🗁 Common Service File Mistakes

| Problem | Possible cause | Solution |
|---|---|---|
| Service cannot start | Incorrect `ExecStart=` path | Verify executable location |
| Permission denied | Incorrect user or file permissions | Check ownership and permissions |
| Application cannot find files | Incorrect working directory | Configure `WorkingDirectory=` |
| Environment variables missing | Incorrect environment configuration | Inspect `Environment=` and `EnvironmentFile=` |
| Changes are not applied | systemd has not reloaded unit definitions | Run `daemon-reload` |
| Service repeatedly restarts | Application crashes or restart policy is too aggressive | Inspect logs and fix the application |
| Service starts too early | Incorrect dependency or ordering configuration | Review `After=`, `Wants=`, and `Requires=` |
| Service cannot write files | Directory permissions or sandbox restrictions | Review ownership and security directives |
| Service cannot reload | Missing or incorrect `ExecReload=` | Configure an application-supported reload command |

# 🗁 Practical Exercises

**Exercise: Inspect an existing service file**

```bash
systemctl cat ssh.service
```

**Exercise: Find service unit directories**

```bash
systemd-analyze unit-paths
```

**Exercise: Create a simple oneshot service**

Create a script:

```bash
sudo nano /usr/local/bin/example-task.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Task executed at $(date)" >> /var/log/example-task.log
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/example-task.sh
```

Create the service:

```bash
sudo nano /etc/systemd/system/example-task.service
```

Add:

```ini
[Unit]
Description=Example One-shot Task

[Service]
Type=oneshot
ExecStart=/usr/local/bin/example-task.sh
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Execute the task:

```bash
sudo systemctl start example-task.service
```

Check the output:

```bash
cat /var/log/example-task.log
```

**Exercise: Create a restartable application service**

Create a service file for a simple long-running application.

Include:

* A meaningful description.
* A dedicated execution user.
* A working directory.
* An absolute executable path.
* A restart policy.
* A suitable startup target.

**Exercise: Customize an existing service**

```bash
sudo systemctl edit ssh.service
```

Add an appropriate override, then inspect it:

```bash
systemctl cat ssh.service
```

**Exercise: Validate a unit file**

```bash
systemd-analyze verify /etc/systemd/system/example-app.service
```

**Exercise: Inspect service dependencies**

```bash
systemctl list-dependencies example-app.service
```

# 🗁 Knowledge Check

1. What is a systemd service file?
2. Which sections are commonly used in a service unit?
3. What is the purpose of the `[Unit]` section?
4. What is the difference between `After=` and `Requires=`?
5. What does `Wants=` do?
6. What is the purpose of the `[Service]` section?
7. What is the difference between `Type=simple` and `Type=oneshot`?
8. When should `Type=notify` be used?
9. What does `ExecStart=` define?
10. Why does systemd not automatically interpret `ExecStart=` as a shell command?
11. What is the purpose of `Restart=on-failure`?
12. How do `User=` and `Group=` improve service isolation?
13. What is the purpose of `WorkingDirectory=`?
14. How can environment variables be supplied to a service?
15. What does `WantedBy=multi-user.target` mean?
16. What is the difference between a vendor unit file and an administrator override?
17. Where should custom system-level service files normally be stored?
18. What is a systemd drop-in configuration?
19. How can a service file be validated?
20. Why is `systemctl daemon-reload` needed after changing unit definitions?

# 🗁 Key Takeaways

* A systemd service file defines how a service is started and managed.
* `.service` files commonly contain `[Unit]`, `[Service]`, and `[Install]` sections.
* `[Unit]` defines descriptions, dependencies, and ordering.
* `[Service]` defines execution behavior, users, environment, and restart policies.
* `[Install]` defines relationships used by enablement operations.
* `Type=` controls how systemd interprets service startup.
* `ExecStart=` defines the main executable.
* `Restart=` controls automatic restart behavior.
* Dedicated service accounts help reduce unnecessary privileges.
* Environment variables and working directories make application execution more predictable.
* Systemd security directives can restrict service access.
* Resource controls help limit CPU, memory, and task consumption.
* Administrator-managed service files belong in `/etc/systemd/system/`.
* Drop-in files allow targeted customization without replacing vendor unit files.
* `systemd-analyze verify` helps validate unit definitions.
* `systemctl daemon-reload` makes systemd reread modified unit configuration.

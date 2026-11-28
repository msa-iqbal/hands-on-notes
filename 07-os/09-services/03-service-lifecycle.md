# Service Lifecycle

The service lifecycle describes the stages a service passes through from its initial configuration and startup to normal operation, shutdown, and recovery.

Operating systems use service managers to coordinate these stages, manage dependencies, monitor processes, and maintain service availability.

Understanding the service lifecycle is essential for system administration, application deployment, troubleshooting, and infrastructure reliability.

# 🗁 Service Lifecycle Fundamentals

### 🖆 What Is a Service Lifecycle?

A service lifecycle is the sequence of states and transitions that describe a service's operational existence.

A typical lifecycle includes:

* Configuration.
* Initialization.
* Startup.
* Running.
* Reloading.
* Stopping.
* Termination.
* Recovery or restart.

Not every service uses every stage. The exact lifecycle depends on the operating system, service manager, and application implementation.

### 🖆 Lifecycle Management

Service lifecycle management is the process of controlling and monitoring service execution.

Common responsibilities include:

* Starting and stopping services.
* Restarting failed services.
* Managing dependencies.
* Applying configuration changes.
* Monitoring service health.
* Controlling automatic startup.
* Collecting service logs.
* Enforcing resource limits.

# 🗁 Service Lifecycle States

### 🖆 Common Service States

A service manager tracks service states to determine its current operational condition.

| State | Description |
|---|---|
| Inactive | Service is not currently running |
| Active | Service is operating or considered active |
| Starting | Service is being initialized |
| Stopping | Service is shutting down |
| Failed | Service encountered an error |
| Reloading | Service is applying configuration changes |
| Activating | Service is being started or activated |
| Deactivating | Service is being stopped or deactivated |

These are conceptual states. Exact state names and meanings vary across service managers.

### 🖆 Service State Diagram

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Starting: Start request
    Starting --> Active: Startup successful
    Starting --> Failed: Startup error
    Active --> Reloading: Reload request
    Reloading --> Active: Reload successful
    Reloading --> Failed: Reload error
    Active --> Stopping: Stop request
    Stopping --> Inactive: Shutdown complete
    Stopping --> Failed: Shutdown error
    Failed --> Starting: Restart request
    Inactive --> [*]
```

### 🖆 Active Versus Enabled

Active and enabled describe different service properties.

* **Active:** Indicates that a service is currently running or otherwise active according to the service manager.
* **Enabled:** Indicates that a service is configured to start automatically through the applicable startup mechanism.

A service can be active but disabled, or enabled but inactive.

For example, a service may be started manually without being configured for automatic startup.

# 🗁 Service Initialization

### 🖆 Configuration Loading

Before performing its primary responsibility, a service may load configuration from files, environment variables, command-line arguments, or other configuration sources.

Configuration commonly defines:

* Listening addresses and ports.
* Authentication settings.
* Resource limits.
* File-system locations.
* Logging behavior.
* Runtime dependencies.

Invalid configuration can prevent successful startup.

### 🖆 Resource Initialization

A service may initialize several resources:

* Memory allocations.
* Network sockets.
* Database connections.
* File handles.
* Worker threads.
* Internal caches.
* Inter-process communication channels.

If required resources cannot be acquired, initialization may fail.

### 🖆 Dependency Initialization

Some services require other services or system resources before they can start.

Examples:

* An application server may require a database.
* A network application may require network connectivity.
* A logging component may require access to a logging service.
* A web application may require a configuration or secrets provider.

Service managers can use dependency definitions to coordinate startup order.

# 🗁 Service Startup

### 🖆 Startup Process

A typical service startup process follows these stages:

1. Receive a startup request.
2. Verify required dependencies.
3. Create the service process.
4. Load configuration.
5. Initialize resources.
6. Start internal workers or event loops.
7. Establish communication interfaces.
8. Report startup status.

The service manager may consider startup complete only after the service reaches a defined readiness condition.

### 🖆 Startup Commands in Linux

Start a service using systemd:

```bash
sudo systemctl start nginx
```

Check its status:

```bash
systemctl status nginx
```

Configure automatic startup:

```bash
sudo systemctl enable nginx
```

Enable and start the service together:

```bash
sudo systemctl enable --now nginx
```

### 🖆 Startup Failure

A service can fail during startup because of:

* Invalid configuration.
* Missing dependencies.
* Permission errors.
* Port conflicts.
* Missing executable files.
* Insufficient resources.
* Database connection failures.
* Incorrect environment variables.

Inspect service logs:

```bash
sudo journalctl -u nginx -b
```

Inspect recent service-manager events:

```bash
systemctl status nginx
```

# 🗁 Service Runtime

### 🖆 Running State

During normal operation, a service performs its assigned tasks and communicates with clients or other system components.

Runtime activities may include:

* Receiving requests.
* Processing background jobs.
* Maintaining network connections.
* Updating application state.
* Writing logs.
* Monitoring internal conditions.
* Managing worker processes.

### 🖆 Readiness and Health

A running process is not necessarily ready to provide its service.

For example, a web application may start its main process before establishing a database connection.

Two important concepts are:

* **Liveness:** Indicates whether the application process is still functioning.
* **Readiness:** Indicates whether the service can accept and process requests.

These checks are particularly important in distributed systems and container orchestration environments.

### 🖆 Runtime Monitoring

Service managers and monitoring systems can observe:

* Process existence.
* Exit codes.
* CPU utilization.
* Memory consumption.
* Resource limits.
* Restart frequency.
* Service-specific health endpoints.

Monitoring helps detect failures before they significantly affect dependent applications.

# 🗁 Service Reloading

### 🖆 What Is Reloading?

Reloading applies configuration changes without necessarily terminating the service process.

A daemon may reload configuration by:

* Receiving a signal.
* Processing a control command.
* Handling a service-manager request.
* Reinitializing selected internal components.

### 🖆 Reload Versus Restart

| Operation | Behavior |
|---|---|
| Reload | Applies configuration changes while keeping the service process running when supported |
| Restart | Stops and starts the service again |
| Stop | Terminates service execution |
| Start | Initiates service execution |

Reloading is generally less disruptive, but not every configuration change can be applied without a restart.

### 🖆 Reloading with systemd

Request a configuration reload:

```bash
sudo systemctl reload nginx
```

Reload service-manager unit definitions:

```bash
sudo systemctl daemon-reload
```

These commands perform different operations:

* `systemctl reload nginx` asks the service itself to reload its configuration.
* `systemctl daemon-reload` makes systemd reread unit files and rebuild its dependency configuration.

# 🗁 Service Shutdown

### 🖆 Graceful Shutdown

A graceful shutdown allows a service to finish or safely abandon ongoing operations before terminating.

Typical shutdown activities include:

1. Stop accepting new requests.
2. Notify worker processes.
3. Finish active operations when possible.
4. Flush pending writes.
5. Close network connections.
6. Release resources.
7. Exit with an appropriate status.

### 🖆 Forced Termination

Forced termination stops a process without allowing its normal shutdown procedure to complete.

On Linux, `SIGKILL` cannot be caught or handled by the target process.

Example:

```bash
sudo kill -KILL PID
```

Forced termination can cause interrupted operations and inconsistent application state.

It should not replace normal service shutdown procedures.

### 🖆 Shutdown Commands

Stop a service:

```bash
sudo systemctl stop nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Check whether it is still active:

```bash
systemctl is-active nginx
```

# 🗁 Service Failure and Recovery

### 🖆 Failure Conditions

A service failure occurs when the service cannot continue operating as expected.

Common failure conditions include:

* Process crashes.
* Unhandled exceptions.
* Resource exhaustion.
* Hardware failures.
* Network interruptions.
* Dependency failures.
* Configuration errors.
* Unexpected termination.

### 🖆 Automatic Restart

A service manager can automatically restart a failed service according to its restart policy.

In a systemd unit:

```ini
[Service]
ExecStart=/usr/local/bin/my-service
Restart=on-failure
RestartSec=5
```

Common systemd restart policies include:

| Policy | Behavior |
|---|---|
| `no` | Does not automatically restart |
| `on-success` | Restarts after successful termination |
| `on-failure` | Restarts after unsuccessful termination |
| `on-abnormal` | Restarts after abnormal termination |
| `always` | Restarts regardless of exit status, subject to systemd's restart rules |

Automatic restart policies should include appropriate limits and monitoring to avoid uncontrolled restart loops.

### 🖆 Restart Limits

Repeated failures can cause a service manager to stop attempting automatic recovery.

For example, systemd provides controls such as:

```ini
[Unit]
StartLimitIntervalSec=60
StartLimitBurst=5
```

These settings limit how frequently a service can be started within a defined interval.

### 🖆 Failure Recovery Workflow

```mermaid
flowchart TD
    A["Service Running"] --> B["Failure Detected"]
    B --> C["Record Failure Information"]
    C --> D{"Restart Policy Allows Recovery?"}
    D -->|Yes| E["Restart Service"]
    E --> F{"Startup Successful?"}
    F -->|Yes| G["Return to Normal Operation"]
    F -->|No| B
    D -->|No| H["Remain Failed"]
    H --> I["Administrator Investigation"]
```

# 🗁 Service Dependencies

### 🖆 Dependency Relationships

A service may require another service to be available before it can perform its work.

For example:

```mermaid
flowchart TD
    A["Network Service"] --> B["Database Service"]
    B --> C["Application Service"]
    C --> D["Web API"]
```

The diagram represents a simplified dependency chain. Actual startup ordering and failure propagation depend on the service manager and application design.

### 🖆 Dependency Types

Common dependency relationships include:

* **Required dependency:** A service needs another component to function.
* **Optional dependency:** A service can operate with reduced functionality if another component is unavailable.
* **Ordering dependency:** Defines which service should start or stop first.
* **Conflict relationship:** Prevents incompatible services from running together.

### 🖆 Linux systemd Dependencies

systemd provides dependency directives such as:

| Directive | Purpose |
|---|---|
| `Requires=` | Establishes a required dependency |
| `Wants=` | Establishes a weaker dependency |
| `After=` | Defines startup ordering |
| `Before=` | Defines reverse startup ordering |
| `Conflicts=` | Defines conflicting units |
| `PartOf=` | Propagates certain stop and restart operations |

Dependency requirements and ordering are separate concepts. For example, `After=` does not by itself require the referenced service to start.

# 🗁 Service Lifecycle Across Operating Systems

### 🖆 Linux

Linux systems commonly use systemd, although other service-management systems exist.

Common commands:

```bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx
systemctl enable nginx
systemctl disable nginx
systemctl status nginx
```

### 🖆 Windows

Windows uses the Service Control Manager (SCM) to manage Windows services.

PowerShell commands:

```powershell
Get-Service
Start-Service -Name Spooler
Stop-Service -Name Spooler
Restart-Service -Name Spooler
```

Service startup configuration can be inspected with:

```powershell
Get-CimInstance Win32_Service
```

### 🖆 macOS

macOS uses `launchd` to manage system and user services.

Service definitions are commonly stored in property-list files.

Inspect loaded services:

```bash
launchctl list
```

Load a service definition:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.agent.plist
```

Unload a service:

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.example.agent.plist
```

The appropriate launch domain depends on whether the service belongs to a user session or the system.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore a Service Lifecycle

Choose an installed Linux service, such as SSH or Nginx.

Inspect its state:

```bash
systemctl status nginx
```

Stop the service:

```bash
sudo systemctl stop nginx
```

Verify its state:

```bash
systemctl is-active nginx
```

Start it again:

```bash
sudo systemctl start nginx
```

Record each state transition.

### 🖆 Exercise: Compare Active and Enabled States

Run:

```bash
systemctl is-active nginx
systemctl is-enabled nginx
```

Explain why these commands can return different results.

### 🖆 Exercise: Inspect Service Dependencies

Display dependencies:

```bash
systemctl list-dependencies nginx
```

Inspect ordering and dependency information:

```bash
systemctl show nginx -p Requires -p Wants -p After -p Before
```

Identify which components are required and which are only ordering relationships.

### 🖆 Exercise: Investigate a Failed Service

Inspect a service's failure information:

```bash
systemctl --failed
```

Review its logs:

```bash
sudo journalctl -u nginx -n 100
```

Identify the failure cause and document a recovery procedure.

### 🖆 Exercise: Create a Simple Test Service

Create a test service unit:

```ini
[Unit]
Description=Hands-on-Notes Test Service

[Service]
Type=simple
ExecStart=/usr/bin/sleep infinity
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Save it as:

```text
/etc/systemd/system/hands-on-test.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start the service:

```bash
sudo systemctl start hands-on-test.service
```

Inspect its state:

```bash
systemctl status hands-on-test.service
```

Stop the service:

```bash
sudo systemctl stop hands-on-test.service
```

Remove the test unit after completing the exercise:

```bash
sudo rm /etc/systemd/system/hands-on-test.service
sudo systemctl daemon-reload
```

# 🗁 Key Takeaways

* The service lifecycle describes how a service is initialized, started, operated, stopped, and recovered.
* Service managers control lifecycle operations and monitor service states.
* Active and enabled represent different service properties.
* Initialization includes configuration loading, resource acquisition, and dependency handling.
* Readiness and liveness checks help distinguish a running process from a functioning service.
* Reloading applies configuration changes when supported, while restarting recreates the service process.
* Graceful shutdown helps protect active operations and release resources.
* Automatic restart policies support service recovery.
* Dependency relationships determine how services interact during startup and shutdown.
* Linux, Windows, and macOS use different service-management mechanisms.

# macOS Service Management

Service management in macOS involves configuring, starting, stopping, inspecting, and maintaining background services.

macOS uses `launchd` as its primary service-management system. It manages system daemons, user agents, scheduled jobs, and on-demand processes.

Service management is important for:

* Managing background services.
* Controlling application startup behavior.
* Configuring automated tasks.
* Monitoring service health.
* Troubleshooting failed services.
* Managing third-party background applications.
* Controlling system resource consumption.

The primary command-line utility for service management is `launchctl`.

# 🗁 Service Management Architecture

macOS service management involves several components.

```text
+--------------------------------------+
|              macOS                   |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|              launchd                 |
|                                      |
|  System Domain                       |
|  User Domain                         |
|  GUI Domain                          |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          Service Definitions         |
|                                      |
|  LaunchDaemons                       |
|  LaunchAgents                        |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          Managed Services            |
|                                      |
|  Daemons                             |
|  Agents                              |
|  Background Tasks                    |
+--------------------------------------+
```

# 🗁 Service Types

macOS supports different categories of background services.

| Service Type | Description | Typical Scope |
|---|---|---|
| System Daemon | Provides system-wide functionality | System |
| User Agent | Provides user-specific background functionality | User |
| Login Agent | Runs as part of a user login session | User |
| Scheduled Job | Executes according to configured timing | System or User |
| On-Demand Job | Starts when an activation condition occurs | System or User |

The appropriate service type depends on the required execution context and permissions.

# 🗁 Service Configuration Locations

Service definitions are commonly stored in property list files.

| Directory | Purpose |
|---|---|
| `/System/Library/LaunchDaemons/` | Apple-provided system daemons |
| `/System/Library/LaunchAgents/` | Apple-provided agents |
| `/Library/LaunchDaemons/` | Administrator-installed system daemons |
| `/Library/LaunchAgents/` | System-wide third-party agents |
| `~/Library/LaunchAgents/` | User-specific agents |

Inspect the directories:

```zsh
ls /System/Library/LaunchDaemons/
ls /System/Library/LaunchAgents/
ls /Library/LaunchDaemons/
ls /Library/LaunchAgents/
ls ~/Library/LaunchAgents/
```

The directories have different ownership and management requirements.

Avoid modifying Apple-managed files under `/System/Library/`.

# 🗁 Understanding launchctl

`launchctl` is the command-line interface for communicating with the launchd service manager.

It provides commands for:

* Loading jobs.
* Unloading jobs.
* Starting services.
* Stopping services.
* Enabling jobs.
* Disabling jobs.
* Inspecting service states.
* Managing launchd domains.

Display available command help:

```zsh
launchctl help
```

Display help for a specific command:

```zsh
launchctl help bootstrap
```

Modern macOS uses domain-based service management.

# 🗁 Understanding launchd Domains

A launchd domain defines the management scope of jobs.

Common domains include:

| Domain | Description |
|---|---|
| `system` | System-wide jobs |
| `user/UID` | User-level jobs |
| `gui/UID` | Jobs associated with a graphical user session |
| `pid/PID` | Jobs associated with a process context |

Find the current user's UID:

```zsh
id -u
```

Display the current graphical session:

```zsh
launchctl print "gui/$(id -u)"
```

Inspect the system domain:

```zsh
sudo launchctl print system
```

The actual domain and available jobs depend on the current login and system state.

# 🗁 Loading a Service

The `bootstrap` command loads a job into a launchd domain.

Load a user agent:

```zsh
launchctl bootstrap "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/com.example.service.plist"
```

Load a system daemon:

```zsh
sudo launchctl bootstrap system \
  /Library/LaunchDaemons/com.example.service.plist
```

The property list must be valid, and the executable and configuration must satisfy the required permissions.

Loading a job registers it with launchd. It does not necessarily mean the process is currently running.

# 🗁 Unloading a Service

The `bootout` command removes a job from its launchd domain.

Unload a user agent:

```zsh
launchctl bootout "gui/$(id -u)/com.example.service"
```

Unload a system daemon:

```zsh
sudo launchctl bootout system/com.example.service
```

A job can also be unloaded using its configuration file path:

```zsh
launchctl bootout "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/com.example.service.plist"
```

Unloading a job does not automatically delete its property list file.

# 🗁 Inspecting Services

Use `launchctl print` to inspect a domain or individual job.

Inspect a user-level service:

```zsh
launchctl print "gui/$(id -u)/com.example.service"
```

Inspect a system service:

```zsh
sudo launchctl print system/com.example.service
```

Display all jobs in the graphical user domain:

```zsh
launchctl print "gui/$(id -u)"
```

The output can include:

* Job label.
* Execution state.
* Process identifier.
* Program configuration.
* Scheduling information.
* Last exit status.
* Runtime information.

A loaded service may be waiting for an activation condition rather than running continuously.

# 🗁 Listing Services

The legacy `launchctl list` command remains useful for displaying jobs.

List jobs in the current launchd context:

```zsh
launchctl list
```

Filter the output:

```zsh
launchctl list | grep -i example
```

List system jobs where supported by the current command context:

```zsh
sudo launchctl list
```

For detailed inspection, prefer domain-oriented commands such as `launchctl print`.

# 🗁 Starting a Service

Use `kickstart` to request that a loaded job start.

Start a user-level service:

```zsh
launchctl kickstart "gui/$(id -u)/com.example.service"
```

Start a system service:

```zsh
sudo launchctl kickstart system/com.example.service
```

To terminate an existing instance before starting it again:

```zsh
launchctl kickstart -k \
  "gui/$(id -u)/com.example.service"
```

The `-k` option requests termination of an existing process before the job is started.

Use it carefully when the service is processing important data.

# 🗁 Stopping a Service

A service can be stopped by terminating its process or removing its job from the launchd domain.

For a known process:

```zsh
kill -TERM 1234
```

For a managed job, use `bootout` when the intention is to unload the job:

```zsh
launchctl bootout "gui/$(id -u)/com.example.service"
```

These operations are different:

* Sending SIGTERM requests process termination.
* `bootout` removes the job from its launchd domain.
* A job configured for automatic restart may be started again if it remains managed.

For managed services, use the launchd interface rather than relying only on process termination.

# 🗁 Enabling Services

The `enable` command enables a job in a particular domain.

Enable a user service:

```zsh
launchctl enable "gui/$(id -u)/com.example.service"
```

Enable a system service:

```zsh
sudo launchctl enable system/com.example.service
```

Enabling a service does not necessarily start it immediately.

The job still depends on its loading and activation conditions.

# 🗁 Disabling Services

The `disable` command disables a job in a launchd domain.

Disable a user service:

```zsh
launchctl disable "gui/$(id -u)/com.example.service"
```

Disable a system service:

```zsh
sudo launchctl disable system/com.example.service
```

Disabling a service prevents normal launchd activation of that job in the specified domain.

The property list file may remain on disk.

Avoid disabling unfamiliar Apple system services because other operating system components may depend on them.

# 🗁 Service State and Process State

A service's launchd state is not always identical to its process state.

For example:

| Situation | Possible Interpretation |
|---|---|
| Job loaded, process running | Service is actively executing |
| Job loaded, process absent | Job may be waiting for activation |
| Job disabled | Normal activation is prevented |
| Job unloaded | Job is no longer registered in that domain |
| Job repeatedly exits | Application failure or restart behavior |
| Job waiting for a condition | Activation requirements are not yet satisfied |

Inspect the job with `launchctl print` and inspect its process separately with `ps`.

```zsh
ps -p 1234 -o pid,ppid,user,stat,command
```

# 🗁 Creating a Service Configuration

Create a simple user-level service for demonstration.

Create a script:

```zsh
mkdir -p "$HOME/scripts"

cat > "$HOME/scripts/service-demo.sh" <<'EOF'
#!/bin/zsh

echo "Service executed at $(date)" >> "$HOME/service-demo.log"
EOF
```

Make it executable:

```zsh
chmod +x "$HOME/scripts/service-demo.sh"
```

Create the LaunchAgents directory if necessary:

```zsh
mkdir -p "$HOME/Library/LaunchAgents"
```

Create the property list:

```zsh
cat > "$HOME/Library/LaunchAgents/com.example.service-demo.plist" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.service-demo</string>

    <key>ProgramArguments</key>
    <array>
        <string>$HOME/scripts/service-demo.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>StartInterval</key>
    <integer>300</integer>

    <key>StandardOutPath</key>
    <string>$HOME/service-demo-output.log</string>

    <key>StandardErrorPath</key>
    <string>$HOME/service-demo-error.log</string>
</dict>
</plist>
EOF
```

Validate the configuration:

```zsh
plutil -lint "$HOME/Library/LaunchAgents/com.example.service-demo.plist"
```

Expected output:

```text
...: OK
```

# 🗁 Loading and Testing the Service

Load the service:

```zsh
launchctl bootstrap "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/com.example.service-demo.plist"
```

Because `RunAtLoad` is enabled, the script should execute when the job is loaded.

Inspect the log:

```zsh
cat "$HOME/service-demo.log"
```

Inspect the service:

```zsh
launchctl print "gui/$(id -u)/com.example.service-demo"
```

Request another execution:

```zsh
launchctl kickstart "gui/$(id -u)/com.example.service-demo"
```

Verify that another timestamp has been appended:

```zsh
cat "$HOME/service-demo.log"
```

# 🗁 Managing Service Startup Behavior

The startup behavior of a service depends on its configuration.

| Configuration | Behavior |
|---|---|
| `RunAtLoad` | Requests execution when the job is loaded |
| `KeepAlive` | Defines conditions for keeping a job running |
| `StartInterval` | Requests recurring execution |
| `StartCalendarInterval` | Defines calendar-based execution |
| On-demand activation | Starts a job when a configured condition occurs |

Choose the configuration according to the service's purpose.

For example:

* A monitoring service may need to remain active.
* A backup script may execute periodically.
* A notification helper may start with the user session.
* A network service may be activated only when required.

# 🗁 Scheduled Service Management

A recurring task can use `StartInterval`.

Example:

```xml
<key>StartInterval</key>
<integer>600</integer>
```

This requests execution every 600 seconds.

A calendar-based job can use `StartCalendarInterval`.

Example:

```xml
<key>StartCalendarInterval</key>
<dict>
    <key>Hour</key>
    <integer>3</integer>

    <key>Minute</key>
    <integer>0</integer>
</dict>
```

This requests execution at 3:00 AM local time.

Execution may be delayed by system availability and scheduling conditions.

# 🗁 Monitoring Service Logs

Service logs are important for diagnosing startup failures and runtime errors.

Use the unified logging system:

```zsh
log show --last 15m --style compact
```

Filter by process:

```zsh
log show --last 15m \
  --predicate 'process == "service_process"'
```

Stream new entries:

```zsh
log stream --style compact
```

For jobs using explicit output paths:

```zsh
tail -f "$HOME/service-demo-output.log"
```

Inspect error output:

```zsh
cat "$HOME/service-demo-error.log"
```

# 🗁 Service Resource Monitoring

A background service consumes system resources like any other process.

Monitor processes:

```zsh
top -o cpu
```

Inspect a particular process:

```zsh
ps -p 1234 -o pid,user,%cpu,%mem,stat,command
```

Inspect open files:

```zsh
lsof -p 1234
```

Inspect network connections:

```zsh
lsof -nP -a -p 1234 -i
```

Activity Monitor can also be used to inspect CPU, memory, energy, disk, and network consumption.

# 🗁 Troubleshooting Service Failures

A service may fail to start or execute correctly for several reasons.

| Problem | Possible Cause |
|---|---|
| Job cannot load | Invalid property list |
| Executable not found | Incorrect program path |
| Permission denied | Incorrect ownership or file permissions |
| Job exits immediately | Application or script error |
| Service repeatedly restarts | Incorrect `KeepAlive` behavior |
| Service cannot be inspected | Incorrect label or domain |
| Scheduled task does not execute | Invalid schedule or system availability |
| Logs are empty | Incorrect output configuration |
| Port is unavailable | Another process is using the port |

A structured troubleshooting process:

**Step 1: Validate the property list**

```zsh
plutil -lint /path/to/service.plist
```

**Step 2: Inspect the job**

```zsh
launchctl print "gui/$(id -u)/com.example.service"
```

**Step 3: Check executable permissions**

```zsh
ls -l /path/to/service-script.sh
```

**Step 4: Verify the executable path**

```zsh
which zsh
```

**Step 5: Review logs**

```zsh
log show --last 10m --style compact
```

**Step 6: Inspect process resources**

Use `ps`, `top`, and `lsof`.

**Step 7: Correct the configuration**

Apply the smallest necessary change and reload the job when appropriate.

# 🗁 Removing a Custom Service

After testing, unload the demonstration service:

```zsh
launchctl bootout "gui/$(id -u)/com.example.service-demo"
```

Remove its property list:

```zsh
rm "$HOME/Library/LaunchAgents/com.example.service-demo.plist"
```

Remove the script:

```zsh
rm "$HOME/scripts/service-demo.sh"
```

Remove its log files:

```zsh
rm -f "$HOME/service-demo.log"
rm -f "$HOME/service-demo-output.log"
rm -f "$HOME/service-demo-error.log"
```

If the job was previously disabled, its disabled state may remain stored in launchd's configuration.

For the demonstration job, remove that state if necessary:

```zsh
launchctl enable "gui/$(id -u)/com.example.service-demo"
```

# 🗁 Legacy Service Management

Older macOS documentation frequently uses:

```zsh
launchctl load
launchctl unload
launchctl list
```

Modern macOS service management generally uses:

| Operation | Modern Command |
|---|---|
| Load a job | `launchctl bootstrap` |
| Unload a job | `launchctl bootout` |
| Inspect a domain | `launchctl print` |
| Start a job | `launchctl kickstart` |
| Enable a job | `launchctl enable` |
| Disable a job | `launchctl disable` |

Legacy commands may remain available for compatibility, but domain-based commands are preferred for modern workflows.

# 🗁 Security and Administrative Practices

Service management can affect critical operating system components.

Follow these practices:

* Prefer user-level services when system-level access is unnecessary.
* Avoid modifying Apple-managed service definitions.
* Verify a service's executable and configuration paths.
* Restrict write access to service scripts.
* Use administrative privileges only when required.
* Review third-party services before enabling them.
* Avoid disabling unfamiliar system services.
* Protect credentials and sensitive environment variables.
* Monitor service logs and resource consumption.
* Remove obsolete service configurations carefully.

# 🗁 Practical Exercises

1. Display the current user's UID.
2. Inspect the graphical user launchd domain.
3. Inspect the system launchd domain.
4. List available LaunchAgents and LaunchDaemons.
5. Validate an existing property list.
6. Create a simple user-level service.
7. Load the service using `bootstrap`.
8. Inspect the job using `launchctl print`.
9. Start the service using `kickstart`.
10. Disable and enable the service.
11. Unload the service using `bootout`.
12. Inspect service logs using `log`.
13. Monitor service resource usage with Activity Monitor.
14. Investigate a service with an invalid executable path.
15. Remove the demonstration service and its files.

# 🗁 Summary

macOS service management provides mechanisms for controlling background jobs and services.

The main management components include:

* `launchd` for service supervision.
* `launchctl` for service administration.
* Property lists for job configuration.
* LaunchDaemons for system-level jobs.
* LaunchAgents for user-level jobs.
* Unified logging for troubleshooting.

Important commands include:

| Command | Purpose |
|---|---|
| `launchctl bootstrap` | Load a job |
| `launchctl bootout` | Unload a job |
| `launchctl print` | Inspect a job or domain |
| `launchctl kickstart` | Start a loaded job |
| `launchctl enable` | Enable a job |
| `launchctl disable` | Disable a job |
| `plutil -lint` | Validate a property list |
| `log show` | Inspect system logs |
| `log stream` | Monitor live logs |

Understanding service management makes it possible to configure, monitor, troubleshoot, and maintain background services effectively on macOS.

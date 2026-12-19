# macOS Daemons

A daemon is a background process that performs system or application tasks without requiring direct interaction from a user.

macOS uses daemons to provide essential operating system functionality and support application services.

Examples include:

* Network management.
* System logging.
* Time synchronization.
* Software updates.
* Device management.
* Background maintenance.
* Scheduled operations.
* Application support services.

Daemons normally operate independently of an interactive terminal session.

# 🗁 What Is a Daemon?

A daemon is a long-running or background process that provides a service or performs automated work.

Unlike an interactive application, a daemon typically does not require a graphical interface.

A simplified example:

```text
+-----------------------------+
|          macOS              |
+-----------------------------+
              |
              v
+-----------------------------+
|          launchd            |
+-----------------------------+
              |
              v
+-----------------------------+
|           Daemon            |
|                             |
|  Background Service         |
|  Network Management         |
|  System Monitoring          |
+-----------------------------+
              |
              v
+-----------------------------+
|       Operating System      |
|                             |
|  CPU | Memory | Network     |
+-----------------------------+
```

Daemons can run continuously, execute periodically, or start only when requested.

# 🗁 Daemons vs Agents

macOS distinguishes between system-level daemons and user-level agents.

| Feature | Daemon | Agent |
|---|---|---|
| Typical scope | System-wide | User session |
| Execution context | Often system account | User account |
| Graphical interaction | Usually none | May interact with user session |
| Startup management | launchd | launchd |
| Configuration directory | LaunchDaemons | LaunchAgents |
| Typical purpose | System services | User-specific services |

The distinction is based on execution context and management scope, not simply whether a process has a graphical interface.

# 🗁 System Daemons

System daemons provide operating system services.

They commonly start during system boot or when a service is required.

Examples of system-level responsibilities include:

* Network configuration.
* System logging.
* Security-related operations.
* Storage management.
* Device communication.
* Background maintenance.

System daemon configuration files commonly reside in:

```text
/System/Library/LaunchDaemons/
```

Third-party or administrator-installed system daemon definitions commonly reside in:

```text
/Library/LaunchDaemons/
```

These directories contain property list files used by `launchd`.

# 🗁 User Agents

User agents operate within a user session.

They provide background functionality associated with a particular user.

Examples include:

* Menu bar utilities.
* Cloud synchronization clients.
* User-specific automation.
* Application update helpers.
* Background notification services.

User-specific agent configuration files commonly reside in:

```text
~/Library/LaunchAgents/
```

System-wide agent definitions commonly reside in:

```text
/Library/LaunchAgents/
```

Apple-provided agent definitions commonly reside in:

```text
/System/Library/LaunchAgents/
```

# 🗁 Daemon Lifecycle

A daemon's lifecycle depends on its configuration and activation conditions.

A typical lifecycle:

```text
+-------------------------+
|       System Boot       |
+-------------------------+
             |
             v
+-------------------------+
|         launchd         |
+-------------------------+
             |
             v
+-------------------------+
|   Load Job Definition   |
+-------------------------+
             |
             v
+-------------------------+
|   Evaluate Conditions   |
+-------------------------+
             |
             v
+-------------------------+
|    Start Daemon         |
+-------------------------+
             |
             v
+-------------------------+
|    Execute Service      |
+-------------------------+
             |
             v
+-------------------------+
|  Continue or Terminate  |
+-------------------------+
```

A daemon may:

* Remain running continuously.
* Exit after completing a task.
* Start when a resource becomes available.
* Run according to a schedule.
* Restart when configured conditions are met.

# 🗁 Daemon Configuration

Daemon configuration is commonly defined using property list files.

A property list contains the instructions needed by `launchd` to manage a job.

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.monitor</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/monitor.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <false/>

    <key>StandardOutPath</key>
    <string>/var/log/example-monitor.log</string>

    <key>StandardErrorPath</key>
    <string>/var/log/example-monitor-error.log</string>
</dict>
</plist>
```

The example describes a job that runs a monitoring script when loaded.

The configured executable must exist and have suitable permissions.

The job's execution identity and access to log paths depend on its launchd domain and security configuration.

# 🗁 Common Daemon Configuration Keys

| Key | Purpose |
|---|---|
| `Label` | Identifies the job |
| `Program` | Specifies the executable |
| `ProgramArguments` | Specifies executable arguments |
| `RunAtLoad` | Requests execution when loaded |
| `KeepAlive` | Defines conditions for maintaining a running job |
| `StartInterval` | Configures recurring execution |
| `StartCalendarInterval` | Configures calendar-based execution |
| `WorkingDirectory` | Specifies the working directory |
| `EnvironmentVariables` | Defines environment variables |
| `StandardOutPath` | Defines standard output destination |
| `StandardErrorPath` | Defines standard error destination |
| `UserName` | Specifies a supported execution user |
| `GroupName` | Specifies a supported execution group |

These keys are interpreted according to the job type and launchd configuration rules.

# 🗁 On-Demand Daemons

Not every daemon needs to run continuously.

An on-demand daemon starts when a configured activation condition occurs.

Examples include:

* A service receiving a connection.
* A job being explicitly started.
* A configured resource becoming available.
* A scheduled execution condition being met.

On-demand execution can reduce unnecessary resource consumption.

The exact activation mechanism depends on the service configuration and supported launchd capabilities.

# 🗁 Background Maintenance

macOS runs background maintenance operations to maintain system functionality.

Examples include:

* Indexing files for Spotlight.
* Managing system logs.
* Cleaning temporary data.
* Updating system databases.
* Performing software maintenance.
* Managing background synchronization.

These operations may temporarily increase CPU, disk, or network utilization.

High resource usage during legitimate maintenance does not automatically indicate a system problem.

# 🗁 Identifying Running Daemons

Use `ps` to inspect processes.

Display processes running as root:

```zsh
ps -U root -o pid,ppid,user,stat,command
```

Search for a particular daemon:

```zsh
pgrep -fl daemon_name
```

Display processes with parent-child relationships:

```zsh
ps -axo pid,ppid,user,stat,command
```

Inspect PID 1:

```zsh
ps -p 1 -o pid,ppid,user,stat,command
```

The process list can contain many system services, so identify a daemon by its executable, PID, parent process, and launchd configuration rather than relying only on its name.

# 🗁 Inspecting Daemon Definitions

List system daemon definitions:

```zsh
ls /System/Library/LaunchDaemons/
```

List administrator-installed definitions:

```zsh
ls /Library/LaunchDaemons/
```

List system-wide agent definitions:

```zsh
ls /Library/LaunchAgents/
```

Inspect a property list:

```zsh
plutil -p /Library/LaunchDaemons/com.example.service.plist
```

Validate a property list:

```zsh
plutil -lint /Library/LaunchDaemons/com.example.service.plist
```

The presence of a property list file does not necessarily mean its job is currently loaded or running.

# 🗁 Inspecting Daemons with launchctl

The `launchctl` command provides access to launchd domains and jobs.

Inspect the system domain:

```zsh
sudo launchctl print system
```

Inspect a particular system job:

```zsh
sudo launchctl print system/com.example.service
```

List jobs in the current graphical user domain:

```zsh
launchctl print "gui/$(id -u)"
```

Inspect a user-level job:

```zsh
launchctl print "gui/$(id -u)/com.example.agent
```

These commands inspect job configuration and runtime state.

A loaded job is not necessarily an actively running process.

# 🗁 Daemon Logs

Logs provide important information about daemon execution.

macOS uses the unified logging system.

Inspect recent system logs:

```zsh
log show --last 10m --style compact
```

Filter logs by process name:

```zsh
log show --last 10m \
  --predicate 'process == "process_name"'
```

Stream new log entries:

```zsh
log stream --style compact
```

Filter a stream by process:

```zsh
log stream \
  --predicate 'process == "process_name"'
```

For jobs configured with `StandardOutPath` and `StandardErrorPath`, inspect those files as well.

```zsh
tail -f /var/log/example-monitor.log
```

Log visibility can depend on permissions, retention, privacy controls, and the logging configuration.

# 🗁 Daemon Resource Monitoring

Daemons consume system resources like other processes.

Monitor CPU and memory:

```zsh
top -o cpu
```

Inspect a particular daemon:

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

Useful monitoring metrics include:

| Metric | What to Investigate |
|---|---|
| CPU | Continuous or unexpected processor consumption |
| Memory | Unusual memory growth |
| Disk I/O | Excessive reading and writing |
| Network | Unexpected external communication |
| Open files | Unusually large resource usage |
| Restart frequency | Repeated crashes or restart loops |

# 🗁 Daemon Security

Daemons may operate with elevated privileges and access sensitive system resources.

A poorly secured daemon can expose the entire system to significant risks.

Important security practices include:

* Run services with the least privileges necessary.
* Avoid unnecessary root execution.
* Restrict write access to executable files.
* Protect configuration files from unauthorized modification.
* Validate external input.
* Avoid storing secrets in property lists.
* Limit network exposure.
* Monitor service logs.
* Review third-party background services.
* Keep software and dependencies updated.

# 🗁 Launch Daemon vs User Agent

Consider two examples.

**Example: System monitoring service**

A system monitoring service may need to operate independently of any logged-in user.

It is generally configured as a system daemon.

Typical location:

```text
/Library/LaunchDaemons/
```

**Example: User notification helper**

A notification helper may need access to a user's graphical session.

It is generally configured as a user agent.

Typical location:

```text
~/Library/LaunchAgents/
```

Choosing the correct scope improves security, reliability, and service behavior.

# 🗁 Common Daemon Problems

| Problem | Possible Cause |
|---|---|
| Daemon does not start | Invalid property list or executable path |
| Permission denied | Incorrect ownership or permissions |
| Daemon exits immediately | Application error or missing dependency |
| Repeated restarts | Incorrect `KeepAlive` configuration |
| High CPU usage | Inefficient processing or execution loop |
| High memory usage | Excessive allocation or memory leak |
| Unexpected network traffic | Misconfigured or compromised service |
| Job cannot be found | Incorrect label or launchd domain |
| Logs are missing | Incorrect log destination or permissions |

# 🗁 Practical Troubleshooting Workflow

Use a systematic approach when investigating a problematic daemon.

**Step 1: Identify the process**

```zsh
pgrep -fl daemon_name
```

**Step 2: Inspect process details**

```zsh
ps -p 1234 -o pid,ppid,user,stat,%cpu,%mem,command
```

**Step 3: Find its configuration**

Inspect the relevant LaunchDaemons or LaunchAgents directory.

**Step 4: Validate the property list**

```zsh
plutil -lint /path/to/service.plist
```

**Step 5: Inspect the launchd job**

```zsh
sudo launchctl print system/com.example.service
```

**Step 6: Review logs**

```zsh
log show --last 10m \
  --predicate 'process == "daemon_name"'
```

**Step 7: Inspect resource usage**

Use Activity Monitor, `top`, and `lsof`.

**Step 8: Apply a controlled correction**

Correct the configuration or application problem and verify the service behavior.

# 🗁 Practical Exercises

1. List the files in `/System/Library/LaunchDaemons/`.
2. Inspect third-party daemon definitions in `/Library/LaunchDaemons/`.
3. Identify processes running as root.
4. Find the PID of a known background service.
5. Inspect its parent process.
6. Examine its property list.
7. Validate a property list using `plutil`.
8. Inspect system launchd jobs.
9. Explore the unified logging system.
10. Monitor a daemon's CPU and memory usage.
11. Identify a process listening on a network port.
12. Compare a system daemon with a user agent.
13. Investigate a test daemon with an invalid executable path.
14. Explain why a loaded job may not have an active process.

# 🗁 Summary

Daemons are background processes that provide system-wide or application-level services on macOS.

The main concepts include:

* System daemons.
* User agents.
* Daemon lifecycle.
* Property list configuration.
* On-demand execution.
* Background maintenance.
* Process monitoring.
* Unified logging.
* Service security.

`launchd` manages daemon and agent jobs, while tools such as `ps`, `top`, `lsof`, `launchctl`, and `log` help administrators inspect and troubleshoot them.

Understanding daemons is essential for managing macOS background services and diagnosing system-level behavior.

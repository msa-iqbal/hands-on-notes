# macOS launchd

`launchd` is the primary service and job-management system in macOS. It is responsible for starting, supervising, and managing background jobs and services.

It is one of the first user-space processes started during macOS boot and acts as the central manager for system and user-level processes.

`launchd` manages different types of jobs, including:

* System daemons.
* User agents.
* Background services.
* Scheduled tasks.
* On-demand processes.
* Application helper processes.

Unlike manually starting a background process from Terminal, `launchd` can manage jobs independently of an interactive shell session.

# 🗁 Role of launchd

`launchd` provides a unified mechanism for managing background jobs.

Its responsibilities include:

* Starting services during system startup.
* Starting user agents during login.
* Launching jobs when specific conditions occur.
* Managing scheduled jobs.
* Restarting jobs according to configured policies.
* Managing service dependencies and execution conditions.
* Handling standard input and output for managed jobs.

A simplified architecture:

```text
+--------------------------------------+
|              macOS                   |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|              launchd                 |
|                                      |
|  System Jobs                         |
|  User Jobs                           |
|  Scheduled Jobs                      |
|  On-Demand Jobs                      |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          Managed Processes           |
|                                      |
|  Daemons                             |
|  Agents                               |
|  Background Services                 |
|  Helper Applications                 |
+--------------------------------------+
```

# 🗁 launchd and Process Hierarchy

The first `launchd` process has PID 1.

It is responsible for managing system-level startup and service execution.

Inspect it:

```zsh
ps -p 1 -o pid,ppid,user,stat,command
```

Example output:

```text
PID  PPID  USER  STAT  COMMAND
1    0     root  Ss    /sbin/launchd
```

The exact displayed command and process state may vary across macOS versions.

User sessions also have their own `launchd` instances that manage user-level jobs.

Inspect launchd processes:

```zsh
pgrep -fl launchd
```

# 🗁 Types of launchd Jobs

macOS uses different job scopes.

| Job Type | Description |
|---|---|
| System Daemon | System-wide background service |
| User Agent | Background process associated with a user session |
| Login Agent | User-level job started as part of login |
| On-Demand Job | Job started when a configured condition occurs |
| Scheduled Job | Job triggered according to a time-based schedule |

The distinction between a daemon and an agent primarily concerns the execution context and scope.

# 🗁 launchd Configuration Files

`launchd` jobs are commonly defined using property list files with the `.plist` extension.

These files contain job configuration in XML or binary property list format.

Important locations include:

| Directory | Purpose |
|---|---|
| `/System/Library/LaunchDaemons/` | Apple-provided system daemon definitions |
| `/System/Library/LaunchAgents/` | Apple-provided system-wide agent definitions |
| `/Library/LaunchDaemons/` | Third-party or administrator-installed system daemons |
| `/Library/LaunchAgents/` | Third-party or administrator-installed agents |
| `~/Library/LaunchAgents/` | User-specific agent definitions |

The locations represent different management scopes.

System-provided configuration files are generally managed by macOS and should not be modified manually.

# 🗁 Property List Structure

A `launchd` job is described by a property list dictionary.

A basic example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.backup</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/touch</string>
        <string>/tmp/launchd-test.txt</string>
    </array>

    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

The example defines a job that executes `/usr/bin/touch` when loaded.

The `Label` identifies the job within its launchd domain.

# 🗁 Important launchd Keys

A property list can contain many configuration keys.

Common keys include:

| Key | Purpose |
|---|---|
| `Label` | Unique job identifier |
| `Program` | Executable path |
| `ProgramArguments` | Executable and command-line arguments |
| `RunAtLoad` | Start the job when it is loaded |
| `KeepAlive` | Define conditions for keeping a job running |
| `StartInterval` | Run at a recurring interval |
| `StartCalendarInterval` | Schedule execution using calendar values |
| `WorkingDirectory` | Set the working directory |
| `EnvironmentVariables` | Define environment variables |
| `StandardOutPath` | Redirect standard output |
| `StandardErrorPath` | Redirect standard error |
| `UserName` | Specify the user for a supported system job |
| `GroupName` | Specify the group for a supported system job |
| `ProcessType` | Provide process-type information for scheduling |
| `ThrottleInterval` | Control restart throttling behavior |

Not every key is valid in every job context.

# 🗁 Label

The `Label` key provides the job's identifier.

Example:

```xml
<key>Label</key>
<string>com.example.backup</string>
```

Use a reverse-domain naming convention to reduce naming conflicts.

Examples:

```text
com.example.backup
com.company.monitoring
org.project.cleanup
```

The label is used when inspecting and managing a job with `launchctl`.

# 🗁 Program and ProgramArguments

The `Program` key specifies the executable path.

The `ProgramArguments` key provides the executable and its arguments as an array.

Example:

```xml
<key>Program</key>
<string>/usr/bin/python3</string>

<key>ProgramArguments</key>
<array>
    <string>/usr/bin/python3</string>
    <string>/Users/example/scripts/backup.py</string>
</array>
```

When `ProgramArguments` is used without `Program`, its first element normally identifies the executable.

Using an absolute executable path and explicit arguments makes job configuration more predictable.

# 🗁 RunAtLoad

`RunAtLoad` controls whether a job should run when it is loaded.

Example:

```xml
<key>RunAtLoad</key>
<true/>
```

When the job is loaded, `launchd` starts it according to its configuration.

A job that completes normally does not automatically become a permanently running service just because `RunAtLoad` is enabled.

# 🗁 KeepAlive

`KeepAlive` controls conditions under which `launchd` keeps a job running.

Example:

```xml
<key>KeepAlive</key>
<true/>
```

This configuration requests that the job remain running.

A dictionary can define more specific conditions:

```xml
<key>KeepAlive</key>
<dict>
    <key>SuccessfulExit</key>
    <false/>
</dict>
```

This example requests that the job be restarted when it exits unsuccessfully.

Other supported conditions include network availability and path-related conditions, depending on the configuration and macOS version.

Use `KeepAlive` carefully. A job that repeatedly fails may enter a restart cycle.

# 🗁 Scheduled Execution

`launchd` supports time-based job execution.

The `StartInterval` key defines a recurring interval in seconds.

Example:

```xml
<key>StartInterval</key>
<integer>3600</integer>
```

This requests execution at an interval of 3,600 seconds.

The `StartCalendarInterval` key supports calendar-based scheduling.

Example:

```xml
<key>StartCalendarInterval</key>
<dict>
    <key>Hour</key>
    <integer>2</integer>

    <key>Minute</key>
    <integer>30</integer>
</dict>
```

This requests execution at 2:30 AM according to the system's local time.

A calendar schedule does not guarantee execution at an exact instant if the machine is asleep or unavailable. `launchd` scheduling is subject to system conditions.

# 🗁 Environment Variables

Jobs can receive environment variables through their configuration.

Example:

```xml
<key>EnvironmentVariables</key>
<dict>
    <key>APP_ENV</key>
    <string>production</string>

    <key>LOG_LEVEL</key>
    <string>info</string>
</dict>
```

These variables become part of the launched process environment.

Do not place passwords, API keys, or other sensitive credentials directly in property list files.

# 🗁 Working Directory

The `WorkingDirectory` key specifies the directory in which the job should execute.

Example:

```xml
<key>WorkingDirectory</key>
<string>/Users/example/application</string>
```

This is useful when a program expects relative paths or accesses files from a particular project directory.

For predictable execution, use absolute paths for executables and important file locations.

# 🗁 Standard Output and Error

A job can redirect its output to log files.

Example:

```xml
<key>StandardOutPath</key>
<string>/tmp/example-output.log</string>

<key>StandardErrorPath</key>
<string>/tmp/example-error.log</string>
```

This makes it easier to investigate application output and errors.

Ensure the job has permission to write to the configured locations.

# 🗁 Creating a Custom launchd Agent

A user-level agent is useful for running a background task within a logged-in user's session.

For this example, create a script that writes a timestamp to a log file.

Create a directory:

```zsh
mkdir -p "$HOME/scripts"
```

Create the script:

```zsh
cat > "$HOME/scripts/launchd-demo.sh" <<'EOF'
#!/bin/zsh

echo "Job executed at $(date)" >> "$HOME/launchd-demo.log"
EOF
```

Make it executable:

```zsh
chmod +x "$HOME/scripts/launchd-demo.sh"
```

Create the agent directory if it does not exist:

```zsh
mkdir -p "$HOME/Library/LaunchAgents"
```

Create the property list:

```zsh
cat > "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.launchd-demo</string>

    <key>ProgramArguments</key>
    <array>
        <string>$HOME/scripts/launchd-demo.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>StartInterval</key>
    <integer>300</integer>

    <key>StandardOutPath</key>
    <string>$HOME/launchd-demo-output.log</string>

    <key>StandardErrorPath</key>
    <string>$HOME/launchd-demo-error.log</string>
</dict>
</plist>
EOF
```

Validate the property list:

```zsh
plutil -lint "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist"
```

The expected result is:

```text
...: OK
```

The example uses the current shell's home-directory path when creating the property list.

# 🗁 Understanding launchd Domains

Modern `launchctl` commands operate on domains.

A domain identifies the scope in which jobs are managed.

Common domains include:

| Domain | Description |
|---|---|
| `system` | System-wide services |
| `user/UID` | User-level services |
| `gui/UID` | Services associated with a graphical user session |
| `pid/PID` | Jobs associated with a particular process context |

Find the current user's UID:

```zsh
id -u
```

For a logged-in graphical user session, the domain commonly takes this form:

```text
gui/501
```

The UID is system-dependent. Do not assume that every account uses `501`.

# 🗁 Loading a User Agent

Modern macOS versions use `bootstrap` to load jobs into a launchd domain.

Load the example agent into the current graphical user session:

```zsh
launchctl bootstrap "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist"
```

Because the example uses `RunAtLoad`, loading it should trigger execution.

Check the log:

```zsh
cat "$HOME/launchd-demo.log"
```

The script should append a timestamp.

# 🗁 Inspecting a Loaded Job

Use `launchctl print` to inspect a job.

Example:

```zsh
launchctl print "gui/$(id -u)/com.example.launchd-demo"
```

This provides information about the job's state and configuration.

List jobs in the current graphical session:

```zsh
launchctl print "gui/$(id -u)"
```

The output can be extensive. Search for a particular label:

```zsh
launchctl print "gui/$(id -u)" | grep -i launchd-demo
```

A job can be loaded without currently having an active process. This is normal for jobs that run periodically or on demand.

# 🗁 Starting a Loaded Job

Use `kickstart` to request that a loaded job start.

Example:

```zsh
launchctl kickstart "gui/$(id -u)/com.example.launchd-demo"
```

To request a restart by terminating an existing instance first:

```zsh
launchctl kickstart -k "gui/$(id -u)/com.example.launchd-demo"
```

The `-k` option can terminate an existing process before starting the job again.

Use it carefully when the managed application is performing important work.

# 🗁 Disabling and Enabling Jobs

`launchctl disable` disables a job in a domain.

Example:

```zsh
launchctl disable "gui/$(id -u)/com.example.launchd-demo"
```

Re-enable it:

```zsh
launchctl enable "gui/$(id -u)/com.example.launchd-demo"
```

Disabling a job prevents it from being started through its normal launchd activation mechanisms.

The job's configuration file may remain present.

# 🗁 Unloading a Job

Use `bootout` to remove a loaded job from its domain.

Example:

```zsh
launchctl bootout "gui/$(id -u)/com.example.launchd-demo"
```

This removes the loaded job from the specified domain.

It does not automatically delete the property list file.

To load it again:

```zsh
launchctl bootstrap "gui/$(id -u)" \
  "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist"
```

# 🗁 Removing the Custom Agent

After completing the experiment, unload the job:

```zsh
launchctl bootout "gui/$(id -u)/com.example.launchd-demo"
```

Remove its configuration file:

```zsh
rm "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist"
```

Remove the test script:

```zsh
rm "$HOME/scripts/launchd-demo.sh"
```

Remove its test logs:

```zsh
rm -f "$HOME/launchd-demo.log"
rm -f "$HOME/launchd-demo-output.log"
rm -f "$HOME/launchd-demo-error.log"
```

The example does not require `sudo` because it runs as a user-level agent.

# 🗁 System-Level Daemons

System daemons are managed in the system domain.

Their configuration files commonly reside in:

```text
/Library/LaunchDaemons/
```

Apple-provided system daemon definitions commonly reside in:

```text
/System/Library/LaunchDaemons/
```

Inspect the system domain:

```zsh
sudo launchctl print system
```

System-level job management requires appropriate administrative privileges.

Avoid modifying Apple-managed configuration files or unloading critical system services.

# 🗁 Legacy launchctl Commands

Older macOS versions and older documentation commonly use commands such as:

```zsh
launchctl load
launchctl unload
launchctl list
```

Modern service management generally uses domain-oriented commands:

| Older Command | Modern Approach |
|---|---|
| `launchctl load` | `launchctl bootstrap` |
| `launchctl unload` | `launchctl bootout` |
| `launchctl list` | `launchctl print` |
| Manual restart patterns | `launchctl kickstart` |

Some legacy commands remain available for compatibility, but modern workflows should prefer the domain-based interface.

# 🗁 launchd Troubleshooting

If a job does not start, investigate its configuration and execution environment.

**Validate the property list:**

```zsh
plutil -lint "$HOME/Library/LaunchAgents/com.example.launchd-demo.plist"
```

**Inspect the job:**

```zsh
launchctl print "gui/$(id -u)/com.example.launchd-demo"
```

**Check whether the script is executable:**

```zsh
ls -l "$HOME/scripts/launchd-demo.sh"
```

**Verify the executable path:**

```zsh
which zsh
```

**Inspect the job's logs:**

```zsh
cat "$HOME/launchd-demo-output.log"
cat "$HOME/launchd-demo-error.log"
```

**Inspect system logs:**

```zsh
log show --last 10m --style compact \
  --predicate 'process == "launchd"'
```

Common problems include:

| Problem | Possible Cause |
|---|---|
| Invalid property list | Malformed XML or incorrect data types |
| Job fails to load | Incorrect domain or configuration path |
| Program does not execute | Invalid executable path |
| Permission denied | Incorrect file or directory permissions |
| Job exits immediately | Script failure or missing dependency |
| Job repeatedly restarts | Incorrect `KeepAlive` configuration |
| Logs are empty | Output redirection or execution problem |
| Job is not found | Incorrect label or domain |

# 🗁 launchd Security Considerations

A launchd job can execute with significant privileges depending on its domain and configuration.

Follow these practices:

* Use user-level agents when system-level privileges are unnecessary.
* Avoid running scripts as root without a clear requirement.
* Protect scripts and property list files from unauthorized modification.
* Use absolute executable paths.
* Avoid embedding credentials in property lists.
* Validate all input handled by background scripts.
* Restrict access to log files containing sensitive information.
* Review third-party agents and daemons.
* Avoid disabling unfamiliar system services.

A malicious or improperly configured privileged daemon can create serious security risks.

# 🗁 launchd vs nohup

Both `launchd` and `nohup` can be used to run processes independently of normal terminal interaction, but they serve different purposes.

| Feature | launchd | nohup |
|---|---|---|
| Job configuration | Property list | Shell command |
| Startup management | Supported | Not provided |
| Scheduled execution | Supported | Not provided |
| Automatic restart | Supported through job configuration | Not provided |
| Service supervision | Supported | Not provided |
| User and system scopes | Supported | Inherits execution context |
| Long-term service management | Designed for it | Limited |

Use `nohup` for simple detached commands and `launchd` for managed macOS background jobs.

# 🗁 Practical Exercises

1. Inspect PID 1 using `ps`.
2. Find all running `launchd` processes.
3. Explore the system and user launch configuration directories.
4. Inspect an existing property list using `plutil`.
5. Create a simple shell script that writes a timestamp to a log file.
6. Create a user-level launch agent.
7. Validate its property list.
8. Load it into the graphical user domain.
9. Inspect the job using `launchctl print`.
10. Start the job using `launchctl kickstart`.
11. Check its execution logs.
12. Disable and re-enable the job.
13. Unload the job using `launchctl bootout`.
14. Remove the test configuration and script.
15. Investigate a deliberately invalid property list and correct it.

# 🗁 Summary

`launchd` is the central job and service-management system in macOS.

It manages:

* System daemons.
* User agents.
* Background services.
* Scheduled jobs.
* On-demand processes.
* Application helper processes.

Its configuration is commonly defined through `.plist` files.

Important commands include:

| Command | Purpose |
|---|---|
| `launchctl bootstrap` | Load jobs into a domain |
| `launchctl bootout` | Remove jobs from a domain |
| `launchctl print` | Inspect domains and jobs |
| `launchctl kickstart` | Start a loaded job |
| `launchctl enable` | Enable a job |
| `launchctl disable` | Disable a job |
| `plutil -lint` | Validate property list files |
| `log show` | Inspect system logs |

Understanding `launchd` is fundamental to managing background services, startup tasks, and automated processes on macOS.

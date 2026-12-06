# macOS Service Not Starting

macOS uses background services and processes to provide essential operating system functionality and application features.

These services handle tasks such as:

* Network connectivity.
* File sharing.
* Printing.
* Bluetooth communication.
* Time synchronization.
* Application background operations.
* System monitoring.
* Scheduled tasks.
* Database and application dependencies.

A service that fails to start can cause applications to malfunction, system features to become unavailable, or dependent services to fail.

macOS manages many background services through `launchd`, its system and service management framework.

This guide explains how to diagnose and resolve service startup failures using `launchctl`, system logs, configuration files, permissions, and macOS recovery tools.

# 🗁 Common Symptoms

| Symptom | Possible cause |
|---|---|
| Application reports that a required service is unavailable | Background service failed to start |
| Service repeatedly exits | Configuration error, missing dependency, or application crash |
| Service does not start after reboot | Incorrect launch configuration or disabled service |
| Service starts manually but not automatically | Launch daemon or agent configuration problem |
| Service reports permission denied | Incorrect ownership, permissions, or privacy restrictions |
| Service cannot locate an executable | Missing or invalid executable path |
| Service fails after a macOS update | Compatibility or configuration issue |
| Service consumes excessive CPU | Service malfunction or repeated restart |
| System feature becomes unavailable | Related system service is not running |

# 🗁 Understand macOS Service Architecture

macOS uses `launchd` as its primary service manager.

It manages system daemons, user agents, and other background processes.

### 🖆 Main Service Types

| Type | Location | Purpose |
|---|---|---|
| System Launch Daemons | `/System/Library/LaunchDaemons/` | Apple-managed system services |
| Third-party Launch Daemons | `/Library/LaunchDaemons/` | System-wide background services installed by applications |
| System Launch Agents | `/System/Library/LaunchAgents/` | Apple-managed user-session services |
| Third-party Launch Agents | `/Library/LaunchAgents/` | Background services available to user sessions |
| User Launch Agents | `~/Library/LaunchAgents/` | Services configured for an individual user |

The exact service behavior depends on its launch configuration and macOS version.

### 🖆 Service Startup Flow

```mermaid
flowchart TD
    A["macOS Starts"] --> B["launchd Initializes"]
    B --> C["Loads Applicable Service Configuration"]
    C --> D["Evaluates Startup Conditions"]
    D --> E{"Service Eligible to Start?"}
    E -->|No| F["Service Remains Inactive"]
    E -->|Yes| G["Launch Service Process"]
    G --> H{"Process Starts Successfully?"}
    H -->|Yes| I["Service Running"]
    H -->|No| J["Record Failure in Logs"]
    J --> K{"Restart Policy Applies?"}
    K -->|Yes| G
    K -->|No| L["Service Remains Stopped"]
```

# 🗁 Initial Diagnosis

Before modifying service configuration, identify the affected service and determine whether the failure is isolated or system-wide.

### 🖆 Identify the Service

Collect:

* Service or application name.
* Expected functionality.
* Error message.
* Time when the failure started.
* Whether the problem occurs after reboot or login.
* Whether the service is Apple-managed or third-party.
* Whether the issue started after a software update.

Determine whether the service belongs to:

* macOS itself.
* A user-installed application.
* An endpoint security product.
* A VPN or network utility.
* A development tool.
* A scheduled background task.

Avoid changing Apple-managed services when the problem originates from a third-party application.

### 🖆 Restart the Related Application

If a service belongs to an application:

1. Quit the application.
2. Check whether its background process has stopped.
3. Reopen the application.
4. Test the affected functionality.

Some applications automatically start their background services when opened.

### 🖆 Restart the Mac

A restart can resolve temporary service state problems.

Use:

**Apple menu → Restart**

After restarting, verify whether the service starts automatically.

If the service repeatedly fails, investigate the underlying cause instead of relying on repeated restarts.

# 🗁 Inspect Running Services with launchctl

`launchctl` is the primary command-line interface for interacting with the macOS service management system.

### 🖆 List Services

Inspect services in the current user domain:

```bash
launchctl list
```

Inspect system services:

```bash
sudo launchctl list
```

The output commonly includes:

* PID.
* Last exit status.
* Service label.

A missing PID does not always indicate a configuration error. Some services are loaded but remain inactive until triggered.

### 🖆 Search for a Specific Service

Example:

```bash
launchctl list | grep -i example
```

For system services:

```bash
sudo launchctl list | grep -i example
```

Replace `example` with a relevant service name or label.

### 🖆 Inspect a Service

Use:

```bash
launchctl print gui/$(id -u)/com.example.service
```

For a system service:

```bash
sudo launchctl print system/com.example.service
```

Replace `com.example.service` with the actual service label.

The output may show:

* Service state.
* Program or executable.
* Arguments.
* Environment variables.
* Last exit status.
* Run conditions.
* Process information.
* Resource limits.

A service may be configured but not currently running because its activation conditions have not been met.

### 🖆 Inspect the User Domain

Run:

```bash
launchctl print gui/$(id -u)
```

This displays information about the current graphical user session's service domain.

### 🖆 Inspect the System Domain

Run:

```bash
sudo launchctl print system
```

This provides information about services managed in the system domain.

The output can be extensive. Use targeted service inspection whenever possible.

# 🗁 Check Launch Configuration Files

macOS services commonly use property list files with the `.plist` extension.

These files describe how `launchd` should manage a service.

### 🖆 Locate Launch Configuration Files

Inspect system daemons:

```bash
ls /System/Library/LaunchDaemons/
```

Inspect third-party daemons:

```bash
ls /Library/LaunchDaemons/
```

Inspect system agents:

```bash
ls /System/Library/LaunchAgents/
```

Inspect third-party agents:

```bash
ls /Library/LaunchAgents/
```

Inspect user agents:

```bash
ls ~/Library/LaunchAgents/
```

### 🖆 Inspect a Property List

Example:

```bash
plutil -lint /Library/LaunchDaemons/com.example.service.plist
```

This checks whether the property list is syntactically valid.

Display its contents:

```bash
plutil -p /Library/LaunchDaemons/com.example.service.plist
```

Alternatively:

```bash
cat /Library/LaunchDaemons/com.example.service.plist
```

The `plutil` output is generally easier to inspect for structured property lists.

### 🖆 Important launchd Keys

| Key | Purpose |
|---|---|
| `Label` | Unique service identifier |
| `Program` | Executable path |
| `ProgramArguments` | Executable and command-line arguments |
| `RunAtLoad` | Requests startup when the job is loaded |
| `KeepAlive` | Defines conditions under which the service remains active or restarts |
| `StartInterval` | Schedules execution at a recurring interval |
| `StartCalendarInterval` | Defines calendar-based execution |
| `StandardOutPath` | Redirects standard output |
| `StandardErrorPath` | Redirects standard error |
| `WorkingDirectory` | Sets the process working directory |
| `UserName` | Specifies the user identity for applicable system jobs |
| `GroupName` | Specifies the group identity for applicable system jobs |

Not every key is valid or meaningful in every service context.

### 🖆 Example Launch Daemon Configuration

The following is a simplified example of a third-party system daemon:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
 "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.service</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/example-service</string>
        <string>--foreground</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

This configuration is illustrative. The executable must exist, be compatible with the Mac, and support the specified arguments.

Do not copy this example over an existing production service configuration without understanding the application's requirements.

# 🗁 Validate Executable Paths

A service may fail because its configured executable no longer exists.

Inspect the `Program` or `ProgramArguments` values in its property list.

Check the executable:

```bash
ls -l /usr/local/bin/example-service
```

Check whether it is executable:

```bash
test -x /usr/local/bin/example-service && echo "Executable" || echo "Not executable"
```

Check the file type:

```bash
file /usr/local/bin/example-service
```

Potential problems include:

* Executable deleted during an application update.
* Incorrect path in the property list.
* Application installed in a different directory.
* Architecture incompatibility.
* Missing dependent libraries.
* Invalid command-line arguments.

If an application update changed the executable path, reinstall or repair the application using its supported installation procedure.

# 🗁 Check File Permissions and Ownership

Incorrect permissions can prevent `launchd` from loading a service or executing its program.

### 🖆 Inspect the Property List

Run:

```bash
ls -l /Library/LaunchDaemons/com.example.service.plist
```

Third-party system Launch Daemons commonly require ownership by `root` and the `wheel` group, with permissions that prevent unprivileged users from modifying the configuration.

A typical configuration is:

```text
-rw-r--r--  root  wheel
```

Verify the actual requirements for the service and macOS version.

### 🖆 Correct Ownership When Appropriate

For a third-party Launch Daemon whose installer is expected to create a root-owned configuration:

```bash
sudo chown root:wheel /Library/LaunchDaemons/com.example.service.plist
```

Set appropriate permissions if required:

```bash
sudo chmod 644 /Library/LaunchDaemons/com.example.service.plist
```

Do not apply these ownership settings blindly to user Launch Agents.

### 🖆 Check Executable Permissions

Inspect the executable:

```bash
ls -l /usr/local/bin/example-service
```

If the file should be executable but lacks executable permissions, correct it according to the application's installation requirements.

For example:

```bash
sudo chmod 755 /usr/local/bin/example-service
```

Do not change permissions on Apple-managed system files.

# 🗁 Load, Bootstrap, and Restart Services

Modern macOS versions use the `launchctl bootstrap` and `launchctl bootout` commands for service management.

The older `load` and `unload` commands are deprecated for modern service-management workflows.

### 🖆 Bootstrap a System Daemon

For a valid third-party Launch Daemon:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/com.example.service.plist
```

This attempts to register the service in the system domain.

### 🖆 Bootstrap a User Agent

For a user Launch Agent:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.agent.plist
```

Run this command in the intended user's logged-in graphical session.

### 🖆 Remove a Service from Its Domain

For a system daemon:

```bash
sudo launchctl bootout system/com.example.service
```

For a user agent:

```bash
launchctl bootout gui/$(id -u)/com.example.agent
```

Use the exact service label and domain.

### 🖆 Restart a Service

For an already registered service:

```bash
sudo launchctl kickstart -k system/com.example.service
```

For a user agent:

```bash
launchctl kickstart -k gui/$(id -u)/com.example.agent
```

The `-k` option requests termination of an existing instance before starting it again.

A restart may fail if the underlying configuration, executable, permissions, or dependencies are incorrect.

### 🖆 Verify the Service

Inspect the service:

```bash
sudo launchctl print system/com.example.service
```

Check whether the process is running:

```bash
pgrep -fl example-service
```

A process may exit quickly after performing its task. Confirm the expected behavior rather than assuming every successful job must remain running.

# 🗁 Diagnose Service Dependencies

Some services require other services, network connections, mounted volumes, or application resources.

Examples include:

* Database applications requiring a database server.
* Network utilities requiring an active interface.
* File synchronization tools requiring mounted storage.
* Applications requiring a user login session.
* Development services requiring runtime dependencies.

### 🖆 Check Required Processes

Run:

```bash
ps aux
```

Search for a relevant process:

```bash
ps aux | grep -i example
```

### 🖆 Check Required Files and Directories

Verify that required configuration files and working directories exist.

Example:

```bash
ls -ld /Library/Application\ Support/Example
```

Check whether required storage volumes are mounted:

```bash
mount
```

### 🖆 Check Network Dependencies

If a service depends on a remote endpoint, test connectivity to that endpoint.

For example:

```bash
nc -vz example.com 443
```

Replace the hostname and port with the actual service dependency.

A service may start correctly but fail during initialization because a remote dependency is unavailable.

# 🗁 Inspect Service Logs

Logs are essential for identifying why a service failed.

### 🖆 Open Console

1. Open **Applications → Utilities → Console**.
2. Select the Mac in the sidebar.
3. Search for the service label or process name.
4. Reproduce the problem.
5. Review messages around the failure time.

Look for:

* Executable not found.
* Permission denied.
* Invalid property list.
* Failed dependency.
* Process exit status.
* Repeated restart attempts.
* Resource allocation failures.

### 🖆 Use the Unified Logging System

Inspect recent messages from `launchd`:

```bash
log show --last 10m --style compact --predicate 'process == "launchd"'
```

Search for a service name:

```bash
log show --last 10m --style compact --predicate 'eventMessage CONTAINS[c] "com.example.service"'
```

Follow live logs:

```bash
log stream --style compact --predicate 'eventMessage CONTAINS[c] "com.example.service"'
```

Press `Control + C` to stop live monitoring.

The unified logging system may redact sensitive values. Not every service writes useful messages to the same process or subsystem.

### 🖆 Check Application-Specific Logs

Some applications maintain their own logs.

Common locations include:

```text
~/Library/Logs/
```

```text
/Library/Logs/
```

Application support directories may also contain diagnostic logs.

Use the application's documentation to identify its actual log location.

# 🗁 Check Service Exit Codes

A service may start and then terminate because of an internal error.

Inspect its status:

```bash
sudo launchctl print system/com.example.service
```

Review the last exit status and other available runtime information.

Common causes include:

* Invalid command-line arguments.
* Missing configuration.
* Unsupported runtime version.
* Port already in use.
* Permission errors.
* Missing dependencies.
* Application-level exceptions.

For an executable that supports foreground operation, running it manually in a controlled test environment may reveal errors that are not obvious from the service logs.

Example:

```bash
/usr/local/bin/example-service --foreground
```

Only use this approach when the application's documentation supports foreground execution.

Avoid launching a second instance if the service is already active.

# 🗁 Check Port Conflicts

A service may fail to start because another process is already using its required network port.

Inspect a port:

```bash
sudo lsof -i :8080
```

Replace `8080` with the service's configured port.

Inspect listening TCP ports:

```bash
sudo lsof -nP -iTCP -sTCP:LISTEN
```

Identify the process using the port and determine whether it is:

* Another instance of the same application.
* An unrelated application.
* A stale process.
* A legitimate system service.

Do not terminate an unfamiliar process without understanding its role.

If a port conflict exists, change the service configuration or resolve the conflicting application through its supported management procedure.

# 🗁 Check macOS Security Restrictions

macOS security features may prevent an executable or service from running.

### 🖆 Gatekeeper and Code Signing

Inspect an application's code signature:

```bash
codesign --verify --deep --strict --verbose=2 /Applications/Example.app
```

Display signing information:

```bash
codesign -dv --verbose=4 /Applications/Example.app
```

Inspect Gatekeeper assessment:

```bash
spctl --assess --type execute --verbose /Applications/Example.app
```

An application may be blocked because:

* Its signature is invalid.
* Its executable was modified.
* Its developer identity is not trusted.
* Its notarization status is unacceptable.
* The application is incompatible with the installed macOS release.

Use a trusted installation package from the developer to repair the application.

### 🖆 System Integrity Protection

System Integrity Protection (SIP) protects critical macOS components from unauthorized modification.

Check SIP status:

```bash
csrutil status
```

Do not disable SIP as a routine service troubleshooting step.

If an Apple-managed service cannot start, investigate supported system repair procedures rather than modifying protected system components.

### 🖆 Privacy and Background Execution

Some applications require user approval for privacy-sensitive operations.

Review:

**System Settings → Privacy & Security**

Relevant permissions may include:

* Full Disk Access.
* Files and Folders.
* Accessibility.
* Automation.
* Location Services.

Also inspect:

**System Settings → General → Login Items & Extensions**

Review background items and application permissions.

A service may be running successfully while a particular operation remains blocked by privacy controls.

# 🗁 Check Background Items and Login Items

Some application services are managed through background item controls rather than being started manually.

Open:

**System Settings → General → Login Items & Extensions**

Review:

* Open at Login.
* Allow in the Background.
* Application-specific extensions.
* Background services.

If a required application background item is disabled, enable it when appropriate.

The available controls vary by macOS version and application type.

For managed devices, background execution may be controlled by configuration profiles or organizational policy.

# 🗁 Check Application Compatibility

A service may stop working after a macOS upgrade or application update.

Investigate:

* Supported macOS versions.
* Apple silicon compatibility.
* Intel-only binaries.
* Rosetta 2 requirements.
* Deprecated system APIs.
* Updated security requirements.
* Third-party driver compatibility.

Inspect the executable architecture:

```bash
file /usr/local/bin/example-service
```

For an application bundle:

```bash
file /Applications/Example.app/Contents/MacOS/Example
```

On Apple silicon, an Intel application may require Rosetta 2.

Install Rosetta only when the application requires it and the installation is appropriate for the system.

# 🗁 Repair or Reinstall the Application

If a third-party service remains broken after configuration and dependency checks, repair its application installation.

Recommended procedure:

1. Identify the application vendor and installed version.
2. Review the vendor's repair or uninstall instructions.
3. Stop the affected service using its supported procedure.
4. Back up application data and configuration.
5. Remove the application using its official uninstaller when available.
6. Restart the Mac if required.
7. Install a compatible version from the trusted vendor.
8. Confirm that the service configuration is recreated.
9. Verify that the service starts automatically when expected.

Avoid manually deleting launch configuration files without understanding whether they belong to the application or another component.

# 🗁 Check Scheduled and On-Demand Services

Not every macOS service is designed to run continuously.

Some jobs start only when:

* A particular application is opened.
* A user logs in.
* A network connection becomes available.
* A scheduled interval is reached.
* A file or directory changes.
* Another service requests activation.

A service that does not appear as a running process may still be configured correctly.

Inspect its launch configuration and runtime state before treating it as failed.

For example, a job configured with `StartInterval` may run periodically rather than remain active.

# 🗁 Advanced Troubleshooting

### 🖆 Inspect Launch Configuration Syntax

Run:

```bash
plutil -lint /Library/LaunchDaemons/com.example.service.plist
```

If the file is invalid, reinstalling the application or restoring a known-good configuration is generally safer than reconstructing a complex service definition without vendor documentation.

### 🖆 Inspect File Metadata

Run:

```bash
stat /Library/LaunchDaemons/com.example.service.plist
```

Inspect the executable:

```bash
stat /usr/local/bin/example-service
```

This helps identify unexpected ownership, permissions, or modification times.

### 🖆 Inspect Process Information

Find the process:

```bash
pgrep -fl example-service
```

Inspect a process:

```bash
ps -p 1234 -o pid,ppid,user,stat,etime,command
```

Replace `1234` with the actual process ID.

This can help determine:

* Which user owns the process.
* Its parent process.
* Its current state.
* How long it has been running.
* The command used to start it.

### 🖆 Inspect Open Files and Resources

For a running process:

```bash
sudo lsof -p 1234
```

Replace `1234` with the process ID.

This can reveal:

* Missing or unexpected file access.
* Open configuration files.
* Active network sockets.
* Resource usage.
* Locked files.

### 🖆 Collect a System Diagnostic

If the problem affects an Apple-managed service or persists after normal troubleshooting, collect diagnostic information.

Open:

**Applications → Utilities → Activity Monitor**

Inspect the affected process and use the available diagnostic options when appropriate.

For broader problems, use:

**System Settings → General → Transfer or Reset → Diagnostics**

The exact diagnostic options vary by macOS version.

Apple Support or an authorized service provider may request additional diagnostic information.

# 🗁 Common Mistakes

| Mistake | Better approach |
|---|---|
| Restarting services without checking logs | Identify the actual startup failure first |
| Using deprecated `launchctl load` commands by default | Use modern `bootstrap`, `bootout`, and `kickstart` workflows |
| Editing Apple-managed service files | Repair the affected component through supported system procedures |
| Applying root ownership to user Launch Agents | Follow the ownership requirements for the specific service domain |
| Deleting every plist in a launch directory | Identify the exact configuration file and its owner |
| Assuming every service must remain running | Check whether the job is on-demand or scheduled |
| Disabling SIP to start a service | Investigate code signing, permissions, and supported repair methods |
| Killing processes without identifying them | Inspect the process and its dependencies first |
| Reinstalling macOS for a third-party service issue | Repair the application and its configuration first |
| Ignoring port conflicts | Identify which process owns the required port |

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Service Not Starting"] --> B["Identify Service and Expected Behavior"]
    B --> C["Determine Service Type"]
    C --> D["Inspect launchctl Status"]
    D --> E{"Service Registered?"}
    E -->|No| F["Inspect Launch Configuration"]
    E -->|Yes| G["Inspect Runtime State and Exit Status"]
    F --> H["Validate plist and Executable Path"]
    H --> I{"Configuration Valid?"}
    I -->|No| J["Repair or Reinstall Configuration"]
    I -->|Yes| K["Check Permissions and Dependencies"]
    G --> K
    K --> L{"Dependencies Available?"}
    L -->|No| M["Resolve Missing Dependency"]
    L -->|Yes| N["Inspect Logs and Security Restrictions"]
    N --> O{"Root Cause Identified?"}
    O -->|No| P["Collect Advanced Diagnostics"]
    O -->|Yes| Q["Apply Targeted Fix"]
    J --> R["Bootstrap or Restart Service"]
    M --> R
    P --> R
    Q --> R
    R --> S["Verify Service Behavior"]
    S --> T{"Service Works as Expected?"}
    T -->|Yes| U["Document Resolution"]
    T -->|No| P
```

# 🗁 Verification Checklist

After resolving a service startup problem, verify the following:

* [ ] The correct service has been identified.
* [ ] The service configuration file is valid.
* [ ] The executable path exists.
* [ ] The executable has appropriate permissions.
* [ ] The service has the expected ownership.
* [ ] Required dependencies are available.
* [ ] Required network ports are available.
* [ ] macOS security controls permit the required operation.
* [ ] The service is registered in the correct launchd domain.
* [ ] The service starts successfully.
* [ ] The expected functionality works.
* [ ] Logs no longer show repeated startup failures.
* [ ] The service behaves correctly after logout or restart, when applicable.
* [ ] Application configuration and user data remain intact.

# 🗁 Best Practices

* Identify whether a service is system-wide, user-specific, or application-managed.
* Use `launchctl` to inspect service state before changing configuration.
* Validate property lists with `plutil`.
* Preserve original service configuration before making changes.
* Use supported application installers and uninstallers.
* Keep third-party applications compatible with the installed macOS version.
* Review logs before repeatedly restarting a failed service.
* Avoid modifying Apple-managed services and protected system files.
* Verify the service's expected activation behavior.
* Document service changes and recovery steps.

# 🗁 Summary

macOS service startup failures can originate from invalid launch configuration, missing executables, incorrect permissions, unavailable dependencies, security restrictions, port conflicts, or application compatibility problems.

A structured troubleshooting process is:

1. Identify the affected service and its expected behavior.
2. Inspect the service using `launchctl`.
3. Validate its property list and executable path.
4. Check ownership, permissions, and dependencies.
5. Review logs and exit status.
6. Investigate security restrictions and application compatibility.
7. Restart or reinstall the service using supported procedures.
8. Verify its behavior after startup and login.

Understanding `launchd` and the service's execution context makes it possible to resolve startup failures without unnecessarily modifying macOS system components.

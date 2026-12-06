# Linux Application Crash Troubleshooting

An application crash occurs when a program terminates unexpectedly, stops responding, or exits before completing its intended operation.

Application crashes can affect desktop applications, command-line tools, background processes, databases, web servers, and other system services.

Common causes include:

* Application bugs and programming errors.
* Missing or incompatible shared libraries.
* Invalid configuration files.
* Insufficient memory.
* Segmentation faults.
* Unhandled exceptions.
* Permission problems.
* Corrupted application data.
* Incompatible software versions.
* Kernel or device-driver problems.
* Resource limits.
* Filesystem or storage errors.

This guide explains how to identify application crashes, inspect logs, analyze core dumps, troubleshoot dependencies, diagnose memory problems, and restore application functionality.

### 🖆 Symptoms of Application Crashes

Common symptoms include:

* An application closes unexpectedly.
* A graphical application disappears without an error message.
* A command-line program exits with a nonzero status.
* A service repeatedly stops or restarts.
* A process terminates with `Segmentation fault`.
* An application displays an unhandled exception.
* A database or web server becomes unavailable.
* An application freezes and stops responding.
* The system reports that an application has crashed.
* A core dump is generated.

### 🖆 Application Crash Categories

| Crash Category | Description |
|---|---|
| Segmentation fault | Process accesses invalid memory |
| Bus error | Process performs an invalid memory access at the hardware or alignment level |
| Abort | Application deliberately terminates, commonly after a failed assertion or fatal condition |
| Unhandled exception | Runtime exception is not handled correctly |
| Out-of-memory termination | Process is terminated because of memory exhaustion |
| Dependency failure | Required library or runtime cannot be loaded |
| Configuration error | Invalid settings prevent normal application operation |
| Permission failure | Application cannot access a required resource |
| Resource exhaustion | File descriptors, processes, memory, or other limits are exceeded |
| Deadlock or hang | Application stops making progress without necessarily terminating |

# 🗁 Identify an Application Crash

### 🖆 Check the Exit Status

Linux commands return an exit status when they finish.

A status of `0` usually indicates success. A nonzero status generally indicates an error.

Run an application:

```bash
./application
```

Display its exit status immediately afterward:

```bash
echo $?
```

Example:

```text
Segmentation fault (core dumped)
139
```

The value `139` commonly represents termination by signal 11 (`SIGSEGV`), because shells conventionally report signal termination as `128 + signal number`.

Other common signal-related exit statuses include:

| Exit Status | Signal | Meaning |
|---|---|---|
| 129 | SIGHUP | Hangup |
| 130 | SIGINT | Interrupt |
| 131 | SIGQUIT | Quit |
| 134 | SIGABRT | Abort |
| 137 | SIGKILL | Killed |
| 139 | SIGSEGV | Segmentation fault |
| 143 | SIGTERM | Terminated |

These values are common shell conventions, not universal application-specific error codes.

### 🖆 Check Running Processes

Find a running application:

```bash
pgrep -a application
```

Search using a partial process name:

```bash
ps aux | grep '[a]pplication'
```

Inspect a specific process:

```bash
ps -p 1234 -o pid,ppid,user,stat,%cpu,%mem,cmd
```

Replace `1234` with the actual process ID.

If the application is no longer running, investigate its logs and crash records.

### 🖆 Check Application Logs

Applications may write errors to:

* The system journal.
* Application-specific log files.
* User-specific configuration directories.
* Standard error output.
* Container logs.
* Crash-reporting services.

Inspect recent system messages:

```bash
journalctl -n 100 --no-pager
```

Follow new messages:

```bash
journalctl -f
```

Search for messages related to an application:

```bash
journalctl --no-pager | grep -i application
```

Application logs often contain the first useful indication of the underlying problem.

# 🗁 Inspect System Logs

### 🖆 Using journalctl

`journalctl` displays logs collected by systemd-journald.

Display recent errors:

```bash
journalctl -p err -n 100 --no-pager
```

Display messages from the current boot:

```bash
journalctl -b
```

Display errors from the current boot:

```bash
journalctl -b -p err
```

Search for a specific process:

```bash
journalctl _COMM=application
```

Search using a process ID:

```bash
journalctl _PID=1234
```

Display logs from a particular time range:

```bash
journalctl --since "2026-12-06 08:00:00" \
           --until "2026-12-06 09:00:00"
```

Replace the example dates and times with the actual incident window.

### 🖆 Inspect Kernel Messages

Kernel messages can reveal crashes caused by memory faults, device drivers, hardware problems, and OOM events.

Display recent kernel messages:

```bash
sudo dmesg -T | tail -n 100
```

Search for application-related failures:

```bash
sudo dmesg -T | grep -iE 'segfault|general protection fault|oom|killed process'
```

Inspect kernel logs through the journal:

```bash
sudo journalctl -k -b
```

A segmentation-fault message may contain:

* Process name.
* Process ID.
* Faulting instruction address.
* Memory address involved.
* CPU architecture information.

These details can help identify whether the failure is application-specific or associated with a system component.

### 🖆 Inspect Traditional Log Files

Some applications maintain their own log files.

Common locations include:

| Location | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on systems using this log |
| `/var/log/messages` | General system messages on some distributions |
| `/var/log/kern.log` | Kernel-related messages where configured |
| `/var/log/auth.log` | Authentication and authorization events on Debian-based systems |
| `/var/log/application/` | Application-specific logs |
| `~/.local/share/` | User application data and some application logs |
| `~/.cache/` | User application cache data |

Check whether a log file exists:

```bash
sudo ls -lah /var/log/
```

Read a log:

```bash
sudo less /var/log/syslog
```

Follow a log:

```bash
sudo tail -f /var/log/syslog
```

Log locations depend on the distribution and logging configuration.

# 🗁 Diagnose Segmentation Faults

### 🖆 What Is a Segmentation Fault?

A segmentation fault occurs when a process attempts to access memory in an invalid or unauthorized way.

Common programming causes include:

* Dereferencing a null pointer.
* Accessing memory outside an allocated buffer.
* Using memory after it has been freed.
* Writing to read-only memory.
* Accessing invalid pointer addresses.
* Stack overflow.
* Memory corruption.

The Linux kernel normally sends the process `SIGSEGV` when it detects an invalid memory access.

### 🖆 Reproduce the Crash

Run the application directly:

```bash
./application
```

Capture standard output and standard error:

```bash
./application > application.log 2>&1
```

Inspect the log:

```bash
cat application.log
```

If the application crashes only under a particular workload, reproduce that workload in a controlled environment.

Record:

* Application version.
* Operating-system version.
* Input data.
* Configuration.
* Environment variables.
* Steps required to reproduce the failure.

### 🖆 Inspect Core Dump Availability

A core dump is a snapshot of a process's memory and execution state at the time of a crash.

Check the current shell's core dump limit:

```bash
ulimit -c
```

A value of `0` generally means core dumps are disabled for processes launched from that shell.

Temporarily enable core dumps for the current shell:

```bash
ulimit -c unlimited
```

Run the application again:

```bash
./application
```

Check whether a core file was generated.

Core dump generation also depends on system configuration, storage availability, permissions, and core-pattern settings.

### 🖆 Inspect Core Dump Configuration

Display the kernel core pattern:

```bash
cat /proc/sys/kernel/core_pattern
```

Inspect the systemd-coredump service:

```bash
systemctl status systemd-coredump.socket
```

Check whether systemd-coredump is available:

```bash
coredumpctl --help
```

On systems using systemd-coredump, core dumps may be stored and managed by the systemd core dump service rather than appearing as ordinary files in the application's working directory.

### 🖆 List Available Core Dumps

Display recorded core dumps:

```bash
coredumpctl list
```

Inspect a specific process:

```bash
coredumpctl info application
```

Inspect a particular process ID:

```bash
coredumpctl info 1234
```

The available records depend on system configuration and retention policies.

### 🖆 Analyze a Core Dump with GDB

Install GDB:

```bash
sudo apt update
sudo apt install gdb
```

Open the core dump:

```bash
coredumpctl debug 1234
```

Replace `1234` with the relevant process ID.

Alternatively, export a core dump:

```bash
coredumpctl dump 1234 -o application.core
```

Open it with the corresponding executable:

```bash
gdb ./application application.core
```

Inside GDB, useful commands include:

```gdb
bt
```

Display the backtrace.

```gdb
bt full
```

Display the backtrace with local variable information where available.

```gdb
info registers
```

Display CPU registers.

```gdb
info threads
```

Display application threads.

```gdb
thread apply all bt
```

Display backtraces for all threads.

```gdb
quit
```

Exit GDB.

A useful backtrace can identify the function or library where the crash occurred.

Accurate source-level analysis generally requires matching debug symbols and the exact executable and library versions involved in the crash.

# 🗁 Troubleshoot Application Dependencies

### 🖆 Check Shared Library Dependencies

Linux applications may depend on shared libraries such as:

* `libc`
* `libstdc++`
* `libssl`
* `libcrypto`
* `libcurl`
* `libgtk`
* `libQt`

Inspect shared-library dependencies:

```bash
ldd ./application
```

Look for missing libraries:

```bash
ldd ./application | grep 'not found'
```

Example:

```text
libexample.so.1 => not found
```

This indicates that the dynamic linker cannot locate the required library.

Use `ldd` only with trusted executables. For untrusted binaries, inspect dependencies with safer static inspection tools such as `readelf -d`.

### 🖆 Find a Missing Library

Search installed library files:

```bash
sudo find /usr/lib /lib -name 'libexample.so*' 2>/dev/null
```

Search package metadata:

```bash
apt search example
```

If the required package is known, inspect it:

```bash
apt show package-name
```

Install the appropriate package:

```bash
sudo apt install package-name
```

Use the correct package for the distribution release and architecture.

### 🖆 Inspect the Dynamic Linker Cache

The dynamic linker uses configured library directories and its cache to locate shared libraries.

Display the linker cache:

```bash
ldconfig -p
```

Search for a library:

```bash
ldconfig -p | grep libexample
```

After installing a library manually into an appropriate linker directory, the cache may need to be refreshed:

```bash
sudo ldconfig
```

Do not copy arbitrary shared libraries into system directories to resolve dependency errors. Use distribution packages or the application's supported installation method.

### 🖆 Inspect Runtime and Version Compatibility

Check application version:

```bash
./application --version
```

Check the operating-system release:

```bash
cat /etc/os-release
```

Inspect architecture:

```bash
uname -m
```

Inspect binary architecture:

```bash
file ./application
```

An application may fail because of:

* Unsupported CPU architecture.
* Incompatible runtime version.
* Incorrect library ABI.
* Unsupported operating-system release.
* Conflicting library versions.
* Missing runtime components.

Use a version of the application built for the target system.

# 🗁 Troubleshoot Configuration Errors

### 🖆 Locate Application Configuration

Common configuration locations include:

| Location | Description |
|---|---|
| `/etc/application/` | System-wide configuration |
| `~/.config/application/` | User-specific configuration |
| `~/.applicationrc` | User configuration file |
| `/usr/local/etc/` | Locally installed software configuration |
| Application installation directory | Application-specific configuration |

Locate relevant files:

```bash
find ~/.config -iname '*application*' 2>/dev/null
```

Inspect a configuration file:

```bash
less ~/.config/application/config
```

### 🖆 Validate Configuration Syntax

Configuration syntax errors can prevent an application from starting or cause it to terminate unexpectedly.

Use the application's validation command when available.

Examples:

```bash
nginx -t
```

```bash
sshd -t
```

```bash
apachectl configtest
```

These commands validate configuration for the corresponding applications.

Do not assume that every application provides a configuration test command.

### 🖆 Reset User Configuration

If an application crashes because of corrupted user configuration, test with a clean configuration.

For a desktop application, first close it.

Back up the existing configuration:

```bash
cp -a ~/.config/application ~/.config/application.backup
```

Rename the configuration directory:

```bash
mv ~/.config/application ~/.config/application.old
```

Start the application again.

If it works, investigate the old configuration and restore required settings selectively.

Do not delete configuration directories before making a backup.

### 🖆 Inspect Environment Variables

Applications may depend on environment variables for library paths, runtime settings, display configuration, and other behavior.

Inspect the environment:

```bash
env
```

Inspect selected variables:

```bash
echo "$PATH"
echo "$LD_LIBRARY_PATH"
echo "$HOME"
echo "$DISPLAY"
```

Run the application with a controlled environment:

```bash
env -i HOME="$HOME" PATH=/usr/bin:/bin ./application
```

This can help identify environment-related problems.

Some applications require additional environment variables, so a minimal environment may prevent them from starting normally.

# 🗁 Diagnose Memory-Related Crashes

### 🖆 Inspect Memory Availability

Check available memory:

```bash
free -h
```

Inspect memory-consuming processes:

```bash
ps aux --sort=-%mem | head -n 15
```

Monitor system activity:

```bash
vmstat 1 5
```

If memory is exhausted, the kernel may terminate processes through the OOM killer.

### 🖆 Inspect OOM Events

Search kernel messages:

```bash
sudo journalctl -k | grep -iE 'oom|out of memory|killed process'
```

Inspect the current boot:

```bash
sudo journalctl -k -b
```

An application that disappears without producing a normal error may have been terminated by the kernel rather than crashing internally.

### 🖆 Inspect Process Memory Limits

Check the current shell's resource limits:

```bash
ulimit -a
```

Inspect a running process's limits:

```bash
cat /proc/1234/limits
```

Relevant limits include:

* Maximum address space.
* Maximum resident set size where supported.
* Maximum number of processes.
* Maximum number of open files.
* Maximum stack size.

For systemd-managed applications, inspect service-level resource settings:

```bash
systemctl show application.service \
    -p MemoryMax \
    -p MemoryHigh \
    -p TasksMax \
    -p LimitNOFILE
```

A process may fail because it reaches a configured resource limit even when the host still has available resources.

# 🗁 Troubleshoot Permission Problems

### 🖆 Inspect File Permissions

An application may crash or fail during initialization because it cannot access required files.

Inspect the application:

```bash
ls -l ./application
```

Inspect configuration permissions:

```bash
ls -lah ~/.config/application/
```

Inspect directory ownership:

```bash
stat ~/.config/application
```

Check the current user:

```bash
id
```

### 🖆 Verify File Access

Check whether the current user can read a file:

```bash
test -r /path/to/file && echo "Readable" || echo "Not readable"
```

Check write access:

```bash
test -w /path/to/file && echo "Writable" || echo "Not writable"
```

Check directory traversal:

```bash
namei -l /path/to/file
```

Every parent directory must permit the required traversal access.

### 🖆 Correct Ownership and Permissions

If a user-owned configuration directory has incorrect ownership, correct it carefully:

```bash
sudo chown -R "$USER":"$(id -gn)" ~/.config/application
```

Apply appropriate directory permissions:

```bash
chmod 700 ~/.config/application
```

Apply appropriate permissions to individual files according to the application's requirements.

Avoid using `chmod -R 777` or running ordinary desktop applications with `sudo` as a general troubleshooting solution.

# 🗁 Troubleshoot Desktop Application Crashes

### 🖆 Inspect Desktop Session Information

Graphical applications depend on the desktop session, display server, graphics stack, and related libraries.

Inspect session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Inspect desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Inspect display variables:

```bash
echo "$DISPLAY"
echo "$WAYLAND_DISPLAY"
```

A desktop application may behave differently under X11 and Wayland.

### 🖆 Inspect Graphics Information

Install diagnostic utilities when needed:

```bash
sudo apt install mesa-utils
```

Inspect OpenGL information:

```bash
glxinfo -B
```

Inspect PCI display devices:

```bash
lspci -nnk | grep -A 3 -Ei 'VGA|3D|Display'
```

Look for:

* Incorrect graphics drivers.
* Missing OpenGL support.
* GPU driver crashes.
* Unsupported rendering features.
* Hardware acceleration problems.

### 🖆 Test Software Rendering

For applications using Mesa-compatible graphics libraries, software rendering can help determine whether a problem is associated with GPU acceleration.

Example:

```bash
LIBGL_ALWAYS_SOFTWARE=1 application
```

This test is not applicable to every graphics application or rendering stack.

If the application works only with software rendering, investigate the graphics driver, GPU support, and application rendering configuration.

### 🖆 Inspect Desktop Crash Reports

Some desktop environments collect crash information through their crash-reporting tools.

On Ubuntu systems, inspect available reports:

```bash
ls -lah /var/crash/
```

Check application-specific user data:

```bash
ls -lah ~/.local/share/
```

Review relevant journal entries:

```bash
journalctl --user -b -p err
```

Crash-reporting behavior depends on the desktop environment and installed reporting services.

# 🗁 Troubleshoot systemd Service Crashes

### 🖆 Check Service Status

Inspect a service:

```bash
sudo systemctl status application.service
```

Look for:

* `failed` state.
* Nonzero exit code.
* Signal termination.
* Restart attempts.
* Start-limit errors.

### 🖆 Inspect Service Logs

Display recent service logs:

```bash
sudo journalctl -u application.service -n 100 --no-pager
```

Follow logs:

```bash
sudo journalctl -u application.service -f
```

Inspect logs from the current boot:

```bash
sudo journalctl -u application.service -b
```

### 🖆 Inspect Service Restart Configuration

Display restart settings:

```bash
systemctl show application.service \
    -p Restart \
    -p RestartSec \
    -p NRestarts \
    -p StartLimitBurst \
    -p StartLimitIntervalUSec
```

A service that repeatedly crashes may enter a restart loop.

Inspect the actual application failure before increasing restart limits.

### 🖆 Inspect the Service Unit

Display the unit definition:

```bash
systemctl cat application.service
```

Check its executable:

```bash
systemctl show application.service -p ExecStart
```

Inspect its working directory:

```bash
systemctl show application.service -p WorkingDirectory
```

Check its execution user:

```bash
systemctl show application.service -p User
```

These settings help identify incorrect paths, missing files, permissions, and environment differences between interactive and service execution.

### 🖆 Validate and Restart the Service

After correcting the problem:

```bash
sudo systemctl daemon-reload
sudo systemctl restart application.service
```

Verify:

```bash
sudo systemctl status application.service
```

Review new logs:

```bash
sudo journalctl -u application.service -n 50 --no-pager
```

# 🗁 Debug Applications with Diagnostic Tools

### 🖆 Using strace

`strace` traces system calls and signals made by a process.

Install:

```bash
sudo apt install strace
```

Trace an application:

```bash
strace ./application
```

Save trace output:

```bash
strace -o application.strace ./application
```

Trace file-related system calls:

```bash
strace -e trace=file ./application
```

Trace process and signal-related activity:

```bash
strace -e trace=process,signal ./application
```

Attach to an existing process:

```bash
sudo strace -p 1234
```

Inspect the final system calls before a crash:

```bash
tail -n 50 application.strace
```

`strace` can reveal missing files, permission failures, unsuccessful system calls, and signals.

Tracing may change application timing and performance, so use it carefully in production.

### 🖆 Using ltrace

`ltrace` traces calls to dynamically linked library functions.

Install:

```bash
sudo apt install ltrace
```

Run:

```bash
ltrace ./application
```

Save output:

```bash
ltrace -o application.ltrace ./application
```

This can help investigate problems involving library calls, although not all applications or library mechanisms are fully visible to `ltrace`.

### 🖆 Using GDB Directly

Start an application under GDB:

```bash
gdb --args ./application --config config.conf
```

Inside GDB:

```gdb
run
```

If the application crashes:

```gdb
bt
```

Display all thread backtraces:

```gdb
thread apply all bt
```

Inspect local variables where debug information is available:

```gdb
info locals
```

Inspect the current source location:

```gdb
list
```

GDB is particularly useful when the application can be reproduced reliably.

### 🖆 Using Valgrind

Valgrind can detect several classes of memory-management problems in supported applications.

Install:

```bash
sudo apt install valgrind
```

Run a memory-checking session:

```bash
valgrind --leak-check=full ./application
```

Show reachable and definite leak details:

```bash
valgrind --leak-check=full \
         --show-leak-kinds=all \
         ./application
```

Valgrind can identify:

* Invalid memory reads.
* Invalid memory writes.
* Use-after-free errors.
* Uninitialized memory access.
* Memory leaks.

Valgrind significantly slows many applications and is generally more suitable for development and testing than production workloads.

### 🖆 Use AddressSanitizer

AddressSanitizer is a compiler instrumentation tool for detecting memory errors in supported C and C++ programs.

Compile a test program with:

```bash
gcc -g -O1 -fsanitize=address \
    -fno-omit-frame-pointer \
    application.c -o application
```

Run:

```bash
./application
```

AddressSanitizer can detect errors such as:

* Heap buffer overflows.
* Stack buffer overflows.
* Use-after-free.
* Use-after-return in supported configurations.
* Double-free.

The program must be built with the relevant instrumentation for AddressSanitizer to provide useful results.

# 🗁 Reinstall or Repair an Application

### 🖆 Check Package Integrity

For Debian and Ubuntu systems, inspect the installed package:

```bash
dpkg -l | grep application
```

Check package metadata:

```bash
apt show package-name
```

Verify package-managed files where supported:

```bash
sudo dpkg -V package-name
```

The verification output depends on available package metadata and checksums. Not every file is necessarily covered.

### 🖆 Repair Package Dependencies

Update package metadata:

```bash
sudo apt update
```

Repair incomplete package configurations:

```bash
sudo dpkg --configure -a
```

Resolve broken dependencies:

```bash
sudo apt --fix-broken install
```

### 🖆 Reinstall the Application

Reinstall a package:

```bash
sudo apt install --reinstall package-name
```

Check its version:

```bash
apt policy package-name
```

Reinstallation may replace damaged package-managed files, but it does not necessarily remove corrupted user configuration or application data.

Back up important data before removing or reinstalling applications.

# 🗁 Recover Application Data

### 🖆 Back Up Important Data

Before resetting an application or reinstalling it, identify its data locations.

Common locations include:

```text
~/.config/application/
~/.local/share/application/
~/.cache/application/
```

Create a backup directory:

```bash
mkdir -p ~/application-backups
```

Back up configuration:

```bash
cp -a ~/.config/application \
      ~/application-backups/
```

Back up application data:

```bash
cp -a ~/.local/share/application \
      ~/application-backups/
```

Not every application uses these directories. Consult the application's documentation to identify its actual data locations.

### 🖆 Restore from Backup

If a configuration change causes a new failure, close the application and restore its original configuration.

Example:

```bash
mv ~/.config/application \
   ~/.config/application.failed
```

Restore the backup:

```bash
cp -a ~/application-backups/application \
      ~/.config/
```

Verify the directory ownership and permissions before starting the application.

### 🖆 Database and Stateful Application Recovery

For database applications, do not treat a process crash as permission to delete database files or recreate the data directory.

Instead:

* Inspect database logs.
* Check storage availability.
* Verify filesystem health.
* Review database recovery messages.
* Follow the database vendor's recovery procedure.
* Confirm that backups are available.
* Test restoration when required.

Database recovery must preserve data integrity.

# 🗁 Troubleshooting Workflow

### 🖆 Diagnostic Flowchart

```mermaid
flowchart TD
    A["Application Crashes"] --> B["Reproduce the Failure"]
    B --> C["Check Exit Status and Logs"]
    C --> D{"Crash Type Identified?"}

    D -->|Segmentation Fault| E["Inspect Core Dump with GDB"]
    D -->|Memory Exhaustion| F["Inspect Memory and OOM Logs"]
    D -->|Dependency Error| G["Check Shared Libraries and Runtime"]
    D -->|Configuration Error| H["Validate Application Configuration"]
    D -->|Permission Error| I["Inspect Ownership and Access"]
    D -->|Unknown| J["Trace with strace or GDB"]

    E --> K["Identify Root Cause"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L["Apply Corrective Action"]
    L --> M["Restart or Rerun Application"]
    M --> N{"Application Stable?"}

    N -->|Yes| O["Monitor and Document"]
    N -->|No| P["Collect More Diagnostic Evidence"]
    P --> C
```

### 🖆 Step-by-Step Diagnostic Procedure

**Step 1: Reproduce the problem**

Run the application using the same command, user, configuration, and workload that caused the failure.

**Step 2: Capture the exit status**

```bash
./application
echo $?
```

Record the exit status and any terminal output.

**Step 3: Inspect logs**

```bash
journalctl -b -p err
```

Review application-specific logs and kernel messages.

**Step 4: Identify the crash category**

Determine whether the failure involves:

* Segmentation fault.
* Unhandled exception.
* Missing dependency.
* Invalid configuration.
* Permission failure.
* Memory exhaustion.
* Resource limits.

**Step 5: Collect diagnostic information**

Depending on the failure, use:

```bash
coredumpctl list
```

```bash
ldd ./application
```

```bash
free -h
```

```bash
strace ./application
```

```bash
gdb ./application
```

**Step 6: Correct the underlying problem**

Apply the appropriate fix:

* Install a missing dependency.
* Repair application configuration.
* Correct permissions.
* Update incompatible software.
* Fix memory-management defects.
* Adjust justified resource limits.
* Resolve driver or hardware problems.

**Step 7: Test the application**

Run the same workload that previously caused the crash.

Confirm that the application completes the operation successfully.

**Step 8: Monitor stability**

Inspect logs and process behavior after recovery.

For services:

```bash
sudo systemctl status application.service
```

**Step 9: Document the incident**

Record the symptoms, root cause, corrective action, and verification results.

# 🗁 Common Troubleshooting Mistakes

### 🖆 Reinstalling Without Investigating

Reinstallation may not fix corrupted user configuration, incompatible dependencies, or programming defects.

Inspect logs and identify the failure category first.

### 🖆 Deleting Application Data

Removing configuration and application data can cause permanent data loss.

Create backups before resetting application directories.

### 🖆 Ignoring Core Dumps

Core dumps can provide valuable information about the application's state at the time of a crash.

Preserve relevant dumps and analyze them with the matching executable and debug symbols.

### 🖆 Running Applications with sudo

Running a desktop or user application as root can introduce permission problems and security risks.

Use the intended application user and correct file ownership instead.

### 🖆 Installing Random Shared Libraries

Downloading arbitrary shared libraries can introduce ABI incompatibilities and security problems.

Use trusted distribution repositories or the application's official installation method.

### 🖆 Ignoring Kernel Logs

Application crashes may originate from OOM events, driver failures, or hardware problems.

Always correlate application logs with kernel messages.

### 🖆 Restarting a Crashing Service Repeatedly

Repeated restarts may hide the underlying problem and create service instability.

Investigate the initial failure before modifying restart policies.

# 🗁 Linux Application Stability Best Practices

### 🖆 Keep Applications Updated

Apply security and stability updates according to the organization's maintenance policy.

Check available package updates:

```bash
sudo apt update
apt list --upgradable
```

### 🖆 Monitor Application Logs

Collect logs consistently and configure appropriate retention.

Monitor:

* Fatal errors.
* Unhandled exceptions.
* Repeated restarts.
* Segmentation faults.
* Dependency failures.
* Resource exhaustion.

### 🖆 Monitor Resource Consumption

Track:

* CPU utilization.
* Memory consumption.
* Swap activity.
* Open file descriptors.
* Process and thread counts.
* Disk usage.
* Disk I/O.
* Network connections.

### 🖆 Use Controlled Deployment

Test application updates in a staging environment before deploying them to production.

Maintain:

* Known-good application versions.
* Configuration backups.
* Deployment records.
* Rollback procedures.
* Database backup and recovery plans.

### 🖆 Configure Service Recovery

For systemd-managed services, configure restart behavior based on the application's failure characteristics.

Example:

```ini
[Service]
Restart=on-failure
RestartSec=5s
```

Restart policies can improve service availability, but they do not correct application defects.

Configure appropriate start limits and alerting to prevent endless restart loops.

### 🖆 Maintain Debugging Information

For internally developed applications, preserve:

* Matching executable builds.
* Debug symbols.
* Source revisions.
* Build configuration.
* Dependency versions.
* Crash reports.
* Relevant application logs.

These records make post-crash analysis significantly easier.

### 🖆 Establish an Incident Record

For recurring application failures, document:

* Application name and version.
* Operating-system version.
* Incident date and time.
* User or service affected.
* Error messages.
* Exit status or terminating signal.
* Relevant core dump information.
* Root cause.
* Corrective action.
* Verification results.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify an Application Failure

1. Select a non-critical test application.
2. Run it from the terminal.
3. Record its output.
4. Capture its exit status.
5. Inspect relevant system logs.
6. Identify the likely failure category.
7. Prepare a short incident report.

### 🖆 Exercise: Inspect Shared Libraries

1. Select a trusted executable.
2. Run `file` to inspect its architecture.
3. Run `ldd` to inspect its dependencies.
4. Identify missing shared libraries.
5. Search installed libraries with `ldconfig -p`.
6. Identify the package providing a missing dependency.
7. Verify the application after installing the correct package.

### 🖆 Exercise: Analyze a Core Dump

1. Install GDB.
2. Enable core dumps in a controlled test shell.
3. Use a test program that intentionally crashes.
4. Locate the generated core dump.
5. Open it with GDB.
6. Inspect the backtrace.
7. Identify the function associated with the failure.

### 🖆 Exercise: Trace System Calls

1. Install `strace`.
2. Select a non-critical application.
3. Run it through `strace`.
4. Save the trace to a file.
5. Inspect failed system calls.
6. Identify missing files or permission errors.
7. Document the findings.

### 🖆 Exercise: Investigate a Memory Error

1. Create a small C test application.
2. Compile it with AddressSanitizer.
3. Execute it in a controlled environment.
4. Inspect the reported memory error.
5. Identify the problematic operation.
6. Correct the source code.
7. Rebuild and verify the application.

### 🖆 Exercise: Diagnose a systemd Service Crash

1. Select a non-critical test service.
2. Inspect its systemd unit.
3. Check its service status.
4. Review service logs.
5. Inspect its restart configuration.
6. Identify the cause of failure.
7. Correct the configuration or application issue.
8. Restart and verify the service.

### 🖆 Exercise: Create an Application Incident Report

Prepare a report containing:

* Application name.
* Application version.
* Operating-system version.
* Incident timestamp.
* Observed symptoms.
* Error messages.
* Exit status.
* Relevant logs.
* Core dump availability.
* Root cause.
* Corrective action.
* Recovery verification.

# 🗁 Key Takeaways

* Application crashes can originate from programming errors, dependencies, configuration, permissions, memory exhaustion, or system problems.
* Exit statuses, process information, and system logs provide the first diagnostic evidence.
* `journalctl` and `dmesg` help identify application and kernel-related failures.
* Core dumps preserve process state and can be analyzed with GDB.
* `ldd`, `ldconfig`, and `file` help investigate executable dependencies and compatibility.
* `strace` reveals system calls and signals, while GDB provides interactive debugging.
* Valgrind and AddressSanitizer help detect memory-management defects.
* OOM events and resource limits can terminate applications without an ordinary application-level crash.
* systemd logs and service settings help diagnose background service failures.
* Backups, controlled deployments, monitoring, and incident documentation improve application reliability.

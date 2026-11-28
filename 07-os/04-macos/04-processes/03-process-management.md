# macOS Process Management

Process management is the operating system function responsible for creating, scheduling, monitoring, controlling, and terminating running processes.

macOS manages processes through its XNU hybrid kernel, which combines components from Mach and BSD.

Process management is essential for:

* Starting and stopping applications.
* Managing background processes.
* Controlling process execution.
* Monitoring CPU and memory consumption.
* Sending signals to processes.
* Managing process priorities.
* Investigating unresponsive applications.
* Automating process-related operations.

macOS provides graphical tools such as Activity Monitor and command-line utilities such as `ps`, `top`, `kill`, `pgrep`, and `pkill`.

# 🗁 Process Management Architecture

macOS process management involves several operating system components.

| Component | Responsibility |
|---|---|
| XNU Kernel | Core operating system functionality |
| Mach | Low-level process, thread, scheduling, and memory mechanisms |
| BSD Layer | POSIX process interfaces, credentials, and signals |
| launchd | System and user service management |
| libSystem | User-space system interfaces |
| Activity Monitor | Graphical process monitoring and control |

A simplified architecture:

```text
+--------------------------------------+
|             Applications             |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|          macOS User Space             |
|                                      |
|  Shells       launchd       Tools     |
|  Applications  Libraries              |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|             XNU Kernel                |
|                                      |
|  Mach              BSD               |
|  - Threads         - Processes       |
|  - Scheduling      - Signals         |
|  - Memory          - Credentials     |
+--------------------------------------+
                  |
                  v
+--------------------------------------+
|              Hardware                |
|       CPU | Memory | Storage         |
+--------------------------------------+
```

# 🗁 Process Identification

Every running process has a Process Identifier (PID).

A PID is a numeric identifier assigned by the operating system.

Example:

```zsh
ps -p 1 -o pid,ppid,user,stat,command
```

Common process identification fields:

| Field | Description |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| UID | User identifier |
| GID | Group identifier |
| STAT | Process state |
| COMMAND | Command or executable name |

The PID is used by process-management utilities to inspect and control a process.

# 🗁 Viewing Running Processes

The `ps` command displays process information.

Display processes associated with the current terminal:

```zsh
ps
```

Display all processes:

```zsh
ps aux
```

Display processes in a hierarchical format:

```zsh
ps -axo pid,ppid,stat,user,command
```

Display a specific process:

```zsh
ps -p 1234
```

Display process information using selected columns:

```zsh
ps -p 1234 -o pid,ppid,user,%cpu,%mem,stat,command
```

Replace `1234` with the actual PID.

# 🗁 Monitoring Processes with top

The `top` command provides continuously updated process information.

Start the monitor:

```zsh
top
```

Display selected processes:

```zsh
top -pid 1234
```

Display processes for a particular user:

```zsh
top -user username
```

Useful information includes:

* CPU utilization.
* Memory usage.
* Process identifiers.
* Process states.
* Thread counts.
* System load averages.

Press `q` to exit the interactive monitor.

# 🗁 Finding Processes by Name

The `pgrep` command searches for processes using a name or pattern.

Find processes matching Safari:

```zsh
pgrep Safari
```

Display process names with their PIDs:

```zsh
pgrep -fl Safari
```

Search using an exact process name:

```zsh
pgrep -x Finder
```

Find processes owned by a particular user:

```zsh
pgrep -u username
```

The `pgrep` utility is useful when a process identifier is unknown.

# 🗁 Finding Processes with pkill

The `pkill` command sends signals to processes matching a name or pattern.

Terminate processes matching a name:

```zsh
pkill process_name
```

Send a specific signal:

```zsh
pkill -TERM process_name
```

Force termination:

```zsh
pkill -KILL process_name
```

Target processes owned by a user:

```zsh
pkill -u username process_name
```

Use specific patterns and verify the target processes before sending signals.

# 🗁 Process Signals

Signals are notifications delivered to processes to request or indicate particular actions.

macOS supports POSIX signals.

Common signals include:

| Signal | Number | Description |
|---|---:|---|
| SIGHUP | 1 | Hangup |
| SIGINT | 2 | Interrupt |
| SIGQUIT | 3 | Quit |
| SIGKILL | 9 | Force termination |
| SIGTERM | 15 | Request termination |
| SIGSTOP | 17 or platform-dependent | Stop process execution |
| SIGCONT | 19 or platform-dependent | Continue stopped process |

Signal numbers can vary across Unix-like operating systems. Prefer signal names in scripts for portability.

# 🗁 Sending Signals with kill

The `kill` command sends a signal to a process.

Request normal termination:

```zsh
kill 1234
```

Explicitly send SIGTERM:

```zsh
kill -TERM 1234
```

Send SIGINT:

```zsh
kill -INT 1234
```

Force termination:

```zsh
kill -KILL 1234
```

Send SIGSTOP:

```zsh
kill -STOP 1234
```

Resume a stopped process:

```zsh
kill -CONT 1234
```

The default signal is SIGTERM.

# 🗁 SIGTERM vs SIGKILL

SIGTERM and SIGKILL have different termination behavior.

| Feature | SIGTERM | SIGKILL |
|---|---|---|
| Signal number | 15 | 9 |
| Purpose | Request termination | Force termination |
| Can be caught | Yes | No |
| Can be ignored | Yes | No |
| Cleanup opportunity | Application can perform cleanup | No application-level cleanup handler |
| Recommended use | Normal process termination | Last-resort termination |

A preferred termination sequence is:

```text
1. Identify the process
        |
        v
2. Send SIGTERM
        |
        v
3. Wait for termination
        |
        v
4. Check whether it is still running
        |
        v
5. Send SIGKILL only if necessary
```

SIGKILL should not be the default method for terminating applications because the process cannot perform its normal cleanup routines.

# 🗁 Checking Whether a Process Exists

Use `kill -0` to check whether a process exists and whether the current user has permission to signal it.

```zsh
kill -0 1234
```

This does not send a termination signal.

A successful result generally means the process exists and the caller has permission to signal it.

A failed result can mean the process does not exist or the caller lacks permission.

You can also check using `ps`:

```zsh
ps -p 1234
```

# 🗁 Process Ownership and Permissions

Every process executes with associated user and group credentials.

These credentials determine which resources and processes it can access or control.

Display process ownership:

```zsh
ps -p 1234 -o pid,user,uid,group,gid,command
```

A normal user can generally control processes owned by that user.

Processes owned by other users or privileged system accounts may require elevated permissions.

Use `sudo` when administrative privileges are genuinely required:

```zsh
sudo kill -TERM 1234
```

Administrative privileges should be used carefully because they allow control over processes outside the current user's normal permission boundary.

# 🗁 Process Priority

Process priority influences how the operating system schedules CPU resources.

macOS uses kernel scheduling mechanisms to manage CPU allocation across runnable threads.

The `nice` and `renice` utilities allow users to influence scheduling priority through the nice value.

Display a process's nice value:

```zsh
ps -p 1234 -o pid,ni,command
```

Start a command with a modified nice value:

```zsh
nice -n 10 ./script.sh
```

Change the nice value of an existing process:

```zsh
renice 10 -p 1234
```

On traditional Unix-like systems, higher nice values generally indicate lower scheduling priority.

Important considerations:

* Nice values are not direct CPU allocation percentages.
* The kernel scheduler makes the final scheduling decisions.
* Changing nice values does not guarantee a particular execution speed.
* Increasing priority may require administrative privileges.
* macOS has additional scheduling and quality-of-service mechanisms beyond traditional nice values.

# 🗁 Background Processes

A background process runs without occupying the shell's foreground job control.

Start a command in the background:

```zsh
./script.sh &
```

The shell returns a job identifier and usually the process identifier.

Example:

```text
[1] 4821
```

Here:

* `1` is the shell job number.
* `4821` is the process ID.

List shell jobs:

```zsh
jobs
```

Display detailed job information:

```zsh
jobs -l
```

Bring a background job to the foreground:

```zsh
fg %1
```

Resume a stopped job in the background:

```zsh
bg %1
```

Shell job control is different from system-wide process management. A background job remains associated with the shell's job-control environment.

# 🗁 Detaching Processes from the Shell

A process started from a terminal may be affected when the terminal session ends.

For simple cases, `nohup` can make a command ignore the SIGHUP signal.

Example:

```zsh
nohup ./script.sh > output.log 2>&1 &
```

This command:

* Starts the script.
* Redirects standard output to `output.log`.
* Redirects standard error to the same file.
* Runs the process in the background.
* Makes it ignore SIGHUP.

Check the process:

```zsh
pgrep -fl script.sh
```

`nohup` does not provide service supervision, automatic restarting, or dependency management.

For persistent macOS background services, use `launchd`.

# 🗁 launchd and Process Management

`launchd` is the primary service and job-management system in macOS.

It manages system and user-level jobs, including:

* Background services.
* Scheduled jobs.
* Agents.
* Daemons.
* On-demand tasks.

A simplified relationship:

```text
+--------------------------+
|        launchd           |
+--------------------------+
             |
             v
+--------------------------+
|     Managed Job          |
|                          |
|  Program                 |
|  Arguments               |
|  Environment             |
|  Execution Conditions    |
+--------------------------+
             |
             v
+--------------------------+
|        Process           |
+--------------------------+
```

Unlike manually starting a process from a shell, a `launchd` job can be managed independently of a particular terminal session.

Detailed service configuration and management are covered in the macOS Services section.

# 🗁 Identifying Open Files and Connections

Processes can hold files, sockets, and other resources open while running.

The `lsof` utility displays open files and related resources.

Display open files belonging to a process:

```zsh
lsof -p 1234
```

Display network connections:

```zsh
lsof -i -n -P
```

Display TCP connections:

```zsh
lsof -iTCP -n -P
```

Display processes using a particular port:

```zsh
lsof -i :8080
```

This is useful when investigating:

* Applications holding files open.
* Ports occupied by unexpected processes.
* Development servers that fail to start.
* Processes maintaining network connections.

# 🗁 Finding the Process Using a Port

Suppose a development server cannot start because port `3000` is already in use.

Find the process:

```zsh
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

Example output:

```text
COMMAND   PID   USER   FD   TYPE             NAME
node     4821   user   22u  IPv4             TCP *:3000 (LISTEN)
```

The output identifies:

* `node` as the process name.
* `4821` as the PID.
* `3000` as the listening port.

Inspect the process:

```zsh
ps -p 4821 -o pid,ppid,user,stat,command
```

Request termination:

```zsh
kill -TERM 4821
```

Verify that the port is no longer occupied:

```zsh
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

# 🗁 Process Resource Consumption

A process can consume different system resources.

| Resource | Description | Monitoring Tool |
|---|---|---|
| CPU | Processor execution time | `top`, `ps` |
| Memory | Physical and virtual memory usage | Activity Monitor, `top` |
| Disk I/O | Storage read and write activity | Activity Monitor |
| Network | Network communication | Activity Monitor, `lsof` |
| Threads | Concurrent execution units | `ps`, Activity Monitor |
| File descriptors | Open files and other resources | `lsof` |

Monitoring multiple resource categories helps identify the actual cause of performance problems.

# 🗁 Detecting Zombie Processes

A zombie process is a terminated process whose exit status has not yet been collected by its parent process.

On Unix-like systems, a zombie has completed execution but remains represented in the process table until its parent collects its status.

Display process states:

```zsh
ps -axo pid,ppid,stat,command
```

A process state containing `Z` indicates a zombie.

A zombie process no longer executes and does not consume CPU time like a running process.

The usual solution is to investigate the parent process and its handling of child-process termination.

Sending SIGKILL to a zombie does not solve the problem because the process has already terminated.

# 🗁 Unresponsive Processes

An application can become unresponsive because of:

* Infinite loops.
* Deadlocks.
* Resource exhaustion.
* Blocked I/O operations.
* Faulty application logic.
* Unresponsive external dependencies.

A practical investigation sequence:

1. Identify the application process.
2. Check CPU utilization.
3. Check memory usage.
4. Inspect related child processes.
5. Review open files and network connections.
6. Examine application logs.
7. Attempt normal termination.
8. Use force termination only when necessary.

Activity Monitor provides a graphical way to inspect and terminate unresponsive applications.

# 🗁 Process Termination Workflow

A reliable process termination workflow minimizes data loss and unintended system impact.

```zsh
# Find the process
pgrep -fl application_name

# Inspect its details
ps -p 1234 -o pid,ppid,user,stat,command

# Inspect open resources
lsof -p 1234

# Request termination
kill -TERM 1234

# Check whether it is still running
ps -p 1234

# Force termination only if necessary
kill -KILL 1234
```

Replace `1234` with the actual process identifier.

Always verify the target before terminating it.

# 🗁 Automating Process Checks

Shell scripts can automate basic process monitoring.

Example:

```zsh
#!/bin/zsh

PROCESS_NAME="node"

if pgrep -x "$PROCESS_NAME" > /dev/null; then
    echo "$PROCESS_NAME is running."
else
    echo "$PROCESS_NAME is not running."
fi
```

Save the script as:

```text
check-process.sh
```

Make it executable:

```zsh
chmod +x check-process.sh
```

Run it:

```zsh
./check-process.sh
```

A process check can be extended to monitor application health, write logs, and notify an administrator.

However, checking whether a process exists does not establish that the application is functioning correctly. A process can be running while its application is unhealthy.

# 🗁 Safe Process Management Practices

Follow these practices when managing macOS processes:

* Identify a process before terminating it.
* Prefer SIGTERM over SIGKILL.
* Avoid terminating unfamiliar system processes.
* Do not assume high CPU usage always indicates a fault.
* Inspect parent and child processes when investigating application behavior.
* Use administrative privileges only when necessary.
* Avoid indiscriminate process termination with broad patterns.
* Monitor resource usage before and after making changes.
* Use `launchd` for persistent background services.
* Keep important application data saved before terminating an application.

# 🗁 Practical Exercises

1. Display all running processes using `ps aux`.
2. Display PID, PPID, user, and command for running processes.
3. Monitor CPU usage using `top`.
4. Find a process by name using `pgrep`.
5. Inspect a process using its PID.
6. Check process ownership and user credentials.
7. Start a test shell command in the background.
8. List background jobs using `jobs`.
9. Move a background job to the foreground.
10. Send SIGTERM to a test process.
11. Observe the difference between SIGTERM and SIGKILL.
12. Display open files belonging to a process.
13. Find the process listening on port `3000`.
14. Inspect the process using `lsof` and `ps`.
15. Modify the nice value of a test process.
16. Create a shell script that checks whether a process is running.
17. Investigate a high-resource process using Activity Monitor and Terminal.

# 🗁 Summary

macOS process management provides mechanisms for controlling application execution, managing background tasks, monitoring resource usage, and handling process termination.

Important tools include:

| Command | Purpose |
|---|---|
| `ps` | Display process information |
| `top` | Monitor running processes |
| `pgrep` | Find processes by name |
| `pkill` | Send signals to matching processes |
| `kill` | Send signals to processes |
| `nice` | Start a command with a modified nice value |
| `renice` | Change the nice value of an existing process |
| `jobs` | Display shell jobs |
| `fg` | Bring a job to the foreground |
| `bg` | Resume a job in the background |
| `nohup` | Ignore SIGHUP for a command |
| `lsof` | Inspect open files and network resources |

Understanding these tools makes it possible to diagnose application problems, manage resource consumption, and control processes effectively on macOS.

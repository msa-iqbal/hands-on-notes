# Daemons

A daemon is a background process that provides services or performs system tasks without requiring direct user interaction.

Daemons are commonly used in Unix-like operating systems, including Linux and macOS. They support essential operating-system functionality such as networking, logging, scheduling, remote access, device management, and application hosting.

Understanding daemons helps system administrators and software engineers manage background processes, troubleshoot system behavior, and design reliable services.

# 🗁 Understanding Daemons

### 🖆 What Is a Daemon?

A daemon is a background process that runs independently of an interactive terminal session and performs a specific task.

Daemons commonly:

* Start during system boot.
* Run continuously or activate when needed.
* Wait for requests, events, or scheduled tasks.
* Operate without a graphical interface.
* Provide functionality to users and applications.
* Use system resources while performing their responsibilities.

Examples include:

| Daemon | Responsibility |
|---|---|
| `sshd` | Provides SSH remote access |
| `cron` | Executes scheduled tasks |
| `systemd-journald` | Collects system logs |
| `cupsd` | Manages printing |
| `NetworkManager` | Manages network connections |
| `rsyslogd` | Processes system logs |
| `nginx` | Provides web server functionality |

### 🖆 Why Are They Called Daemons?

The term daemon comes from Unix computing terminology. It describes a background process that performs work independently of an interactive user.

The term is commonly associated with processes that provide system or network services.

### 🖆 Daemon Naming Conventions

Many Unix-like systems use the letter `d` at the end of daemon executable names.

Examples:

* `sshd`
* `httpd`
* `crond`
* `syslogd`
* `cupsd`

This is a naming convention, not a technical requirement. Not every daemon follows it, and not every executable ending in `d` is necessarily a daemon.

# 🗁 Daemon Architecture

### 🖆 Basic Daemon Architecture

A daemon operates in the background and communicates with clients, the operating system, or other processes.

```mermaid
flowchart TD
    A["System Boot or Activation"] --> B["Service Manager"]
    B --> C["Daemon Process"]
    C --> D["Initialize Configuration"]
    D --> E["Acquire Resources"]
    E --> F["Wait for Requests or Events"]
    F --> G["Process Work"]
    G --> H["Return Result or Update State"]
    H --> F
```

### 🖆 Daemon Components

A typical daemon may include:

* **Initialization:** Loads configuration and prepares runtime resources.
* **Process management:** Maintains its execution lifecycle.
* **Event handling:** Waits for signals, requests, or system events.
* **Request processing:** Performs the daemon's primary responsibility.
* **Logging:** Records operational information and failures.
* **Resource management:** Manages memory, files, sockets, and other resources.
* **Shutdown handling:** Releases resources and terminates cleanly.

The exact architecture depends on the daemon's purpose and implementation.

# 🗁 Daemon Lifecycle

### 🖆 Starting a Daemon

A daemon can start through several mechanisms:

* System boot.
* A service manager.
* Manual administrative commands.
* Socket activation.
* Scheduled execution.
* An application-specific launcher.

On a system using systemd:

```bash
sudo systemctl start ssh
```

Some distributions use `sshd` as the service name:

```bash
sudo systemctl start sshd
```

### 🖆 Running in the Background

A daemon typically continues running without an interactive terminal.

Its process can be inspected using:

```bash
ps aux
```

Or:

```bash
pgrep -a sshd
```

### 🖆 Stopping a Daemon

A daemon can be stopped through its service manager:

```bash
sudo systemctl stop ssh
```

Alternatively, a process can receive a termination signal:

```bash
sudo kill -TERM PID
```

The service manager is generally preferable because it can coordinate dependencies and lifecycle operations.

### 🖆 Restarting a Daemon

Restarting a daemon stops and starts it again.

```bash
sudo systemctl restart ssh
```

Some daemons support configuration reload without a complete restart:

```bash
sudo systemctl reload nginx
```

A reload is only available when the daemon implements that functionality and its service configuration supports it.

# 🗁 Daemonization

### 🖆 What Is Daemonization?

Daemonization is the process of transforming a program into a background daemon.

Traditional Unix daemonization commonly involves:

1. Creating a child process using `fork()`.
2. Exiting the original parent process.
3. Creating a new session using `setsid()`.
4. Optionally changing the working directory.
5. Setting an appropriate file creation mask using `umask()`.
6. Closing or redirecting inherited file descriptors.
7. Redirecting standard input, output, and error streams.
8. Initializing daemon-specific resources.

These steps help detach a process from its original terminal and execution environment.

### 🖆 Traditional Daemonization Flow

```mermaid
flowchart TD
    A["Start Program"] --> B["Fork Process"]
    B --> C["Parent Exits"]
    B --> D["Child Continues"]
    D --> E["Create New Session"]
    E --> F["Configure Working Directory"]
    F --> G["Configure File Descriptors"]
    G --> H["Initialize Daemon"]
    H --> I["Run Background Tasks"]
```

### 🖆 Modern Service Managers

Modern Linux systems commonly use service managers such as systemd to manage background processes.

In this model, a program does not necessarily need to daemonize itself.

A foreground process can be supervised directly by the service manager.

Benefits include:

* Centralized process management.
* Automatic restart policies.
* Standardized logging.
* Dependency management.
* Resource controls.
* Better process tracking.

For many modern applications, remaining in the foreground under service-manager supervision is the recommended approach.

# 🗁 Daemon Process Management

### 🖆 Inspecting Daemon Processes

List running processes:

```bash
ps aux
```

Search for a specific daemon:

```bash
pgrep -a nginx
```

Display process information:

```bash
ps -p PID -o pid,ppid,user,stat,cmd
```

### 🖆 Process Relationships

Traditional daemonization can change a process's parent process relationship.

Historically, daemon processes were often reparented to the `init` process.

On modern Linux systems, systemd commonly acts as PID 1 and manages system processes.

Inspect the process hierarchy:

```bash
pstree -p
```

Inspect the parent process ID:

```bash
ps -o pid,ppid,cmd -p PID
```

### 🖆 Process Signals

Daemons can receive signals to control their behavior.

Common signals include:

| Signal | Purpose |
|---|---|
| `SIGTERM` | Requests graceful termination |
| `SIGKILL` | Immediately terminates a process |
| `SIGHUP` | Traditionally requests configuration reload or terminal hangup handling |
| `SIGINT` | Interrupts a process |
| `SIGUSR1` | Application-defined signal |
| `SIGUSR2` | Application-defined signal |

Example:

```bash
sudo kill -HUP PID
```

The actual effect of a signal depends on how the daemon handles it.

# 🗁 Daemon Communication

### 🖆 Network Sockets

Network daemons commonly listen on TCP or UDP ports.

Examples:

* SSH daemon listens for remote access connections.
* HTTP daemons handle web requests.
* DNS daemons process name-resolution queries.

Inspect listening sockets:

```bash
sudo ss -lntup
```

### 🖆 Unix Domain Sockets

A daemon can communicate with local processes through Unix domain sockets.

Example:

```bash
ss -lx
```

Unix domain sockets provide local inter-process communication without requiring a network IP address.

### 🖆 Signals

Signals allow processes to notify daemons about events or request specific actions.

They are commonly used for:

* Graceful shutdown.
* Configuration reload.
* Runtime state changes.
* Diagnostic operations.

### 🖆 Inter-Process Communication

Depending on the operating system and application architecture, daemons may use:

* Pipes.
* Named pipes.
* Shared memory.
* Message queues.
* Unix domain sockets.
* D-Bus.
* Remote procedure calls.

# 🗁 Daemon Logging

### 🖆 Why Daemon Logging Matters

Daemons usually operate without an interactive terminal, so logging is essential for understanding their behavior.

Logs can help identify:

* Startup failures.
* Configuration errors.
* Authentication failures.
* Network problems.
* Resource exhaustion.
* Unexpected termination.
* Application-level errors.

### 🖆 Systemd Journal

On Linux systems using systemd, daemon logs can be inspected with `journalctl`.

Example:

```bash
sudo journalctl -u ssh
```

Follow new log entries:

```bash
sudo journalctl -u ssh -f
```

Display logs from the current boot:

```bash
sudo journalctl -b
```

### 🖆 Traditional Log Files

Some daemons write logs to files under `/var/log`.

Examples:

```bash
ls -lah /var/log
```

Inspect a log file:

```bash
sudo tail -f /var/log/syslog
```

Log locations depend on the Linux distribution and daemon configuration.

# 🗁 Daemon Security

### 🖆 Dedicated User Accounts

Daemons should run with restricted user identities whenever possible.

For example, a web server may run under a dedicated account such as `www-data`.

This limits access to unrelated system resources.

### 🖆 File Permissions

Configuration files, executable files, sockets, and data directories should have appropriate ownership and permissions.

Inspect file permissions:

```bash
ls -l /etc/ssh/sshd_config
```

### 🖆 Network Restrictions

Network-facing daemons should expose only the interfaces and ports they require.

Useful practices include:

* Binding to specific network addresses.
* Applying firewall rules.
* Disabling unused protocols.
* Enforcing authentication.
* Using encrypted communication.

### 🖆 Privilege Separation

Privilege separation divides sensitive operations from less-privileged processing.

Some daemons use multiple processes or restricted execution environments to reduce the impact of a security vulnerability.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Running Daemons

List processes:

```bash
ps aux
```

Identify five background processes and document:

* Process name.
* Process ID.
* Parent process ID.
* Running user.
* Main responsibility.

### 🖆 Exercise: Inspect SSH Daemon

Check the SSH service:

```bash
systemctl status ssh
```

Find its process:

```bash
pgrep -a sshd
```

Inspect its listening port:

```bash
sudo ss -lntp | grep ssh
```

### 🖆 Exercise: Inspect Daemon Logs

Read SSH service logs:

```bash
sudo journalctl -u ssh -n 50
```

Observe recent startup, authentication, or connection-related events.

### 🖆 Exercise: Send a Signal

Find a test daemon process:

```bash
pgrep -a nginx
```

If you have a non-production test environment, send a termination request to the appropriate process:

```bash
sudo kill -TERM PID
```

Observe how the service manager handles the process afterward.

### 🖆 Exercise: Compare Foreground and Background Execution

Run a simple command in the foreground:

```bash
sleep 300
```

Open another terminal and inspect it:

```bash
pgrep -a sleep
```

Terminate the test process:

```bash
pkill -TERM -x sleep
```

Compare this behavior with a service managed by systemd.

# 🗁 Key Takeaways

* A daemon is a background process that performs system or application tasks.
* Daemons commonly provide networking, logging, scheduling, authentication, and application functionality.
* Traditional daemonization detaches a process from its original terminal session.
* Modern service managers can supervise foreground processes without requiring traditional daemonization.
* Daemons communicate through network sockets, Unix domain sockets, signals, and other IPC mechanisms.
* Process tools help inspect daemon execution and relationships.
* Centralized logging makes background processes easier to troubleshoot.
* Dedicated identities, restricted permissions, and network controls improve daemon security.
* Daemons are fundamental components of Unix-like operating systems.

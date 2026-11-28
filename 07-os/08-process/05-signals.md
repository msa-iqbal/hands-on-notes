# Signals

Signals are asynchronous notifications used by Unix-like operating systems to notify processes or threads about events that require attention.

A signal can indicate that a process should terminate, stop execution, continue execution, handle an exceptional condition, or respond to a system event.

Signals are an important part of process management, interprocess communication, job control, and system administration.

# 🗁 Signal Fundamentals

### 🖆 What Is a Signal?

A signal is a software notification delivered to a process or thread.

Signals can originate from:

* The operating system kernel.
* Another process.
* A terminal.
* Hardware-related exceptions.
* Timers.
* Application-generated events.

A signal notifies the target that an event has occurred. Depending on the signal and its handling configuration, the target may terminate, stop, continue, or execute a signal handler.

### 🖆 Why Signals Matter

Signals allow operating systems and applications to:

* Notify processes about exceptional conditions.
* Request graceful termination.
* Control foreground and background jobs.
* Handle terminal events.
* Notify processes about child-process state changes.
* Implement timeout mechanisms.
* Coordinate application shutdown.
* Support basic interprocess communication.

### 🖆 Signal Delivery Overview

```mermaid id="x7f3ra"
flowchart TD
    A["Signal Source"] --> B["Generate Signal"]
    B --> C["Kernel Signal Handling"]
    C --> D["Pending Signal"]
    D --> E["Signal Delivery"]
    E --> F{"Signal Disposition"}
    F -->|"Default Action"| G["Default Behavior"]
    F -->|"Custom Handler"| H["Execute Handler"]
    F -->|"Ignored"| I["Continue Execution"]
```

# 🗁 Common Unix Signals

### 🖆 Signal Identification

Unix-like operating systems define standard signals with symbolic names.

Signals are commonly identified using names such as `SIGTERM`, `SIGKILL`, and `SIGINT`.

The numeric values may differ between operating systems and architectures.

### 🖆 Common Signal Reference

| Signal | Common Number on Linux | Default Action | Purpose |
|---|---:|---|---|
| `SIGHUP` | 1 | Terminate | Terminal hangup or configuration-reload convention |
| `SIGINT` | 2 | Terminate | Interrupt from terminal |
| `SIGQUIT` | 3 | Core dump | Quit request |
| `SIGILL` | 4 | Core dump | Illegal instruction |
| `SIGTRAP` | 5 | Core dump | Trace or breakpoint trap |
| `SIGABRT` | 6 | Core dump | Abnormal termination |
| `SIGBUS` | 7 | Core dump | Bus error |
| `SIGFPE` | 8 | Core dump | Erroneous arithmetic operation |
| `SIGKILL` | 9 | Terminate | Unconditional termination |
| `SIGSEGV` | 11 | Core dump | Invalid memory access |
| `SIGPIPE` | 13 | Terminate | Write to a pipe or socket without a reader |
| `SIGALRM` | 14 | Terminate | Alarm timer expiration |
| `SIGTERM` | 15 | Terminate | Termination request |
| `SIGCHLD` | 17 | Ignore | Child process state change |
| `SIGCONT` | 18 | Continue | Resume stopped process |
| `SIGSTOP` | 19 | Stop | Unconditional stop |
| `SIGTSTP` | 20 | Stop | Terminal stop request |
| `SIGTTIN` | 21 | Stop | Background process attempts terminal input |
| `SIGTTOU` | 22 | Stop | Background process attempts terminal output |

The table uses common Linux signal numbers. Signal numbering and some default actions vary across Unix-like platforms.

### 🖆 SIGINT

`SIGINT` interrupts a process.

It is commonly generated when a user presses `Ctrl+C` in a terminal.

Example:

```bash id="j3o5lc"
sleep 300
```

Press:

```text
Ctrl+C
```

The terminal typically sends `SIGINT` to the foreground process group.

### 🖆 SIGTERM

`SIGTERM` requests process termination.

It gives the target process an opportunity to perform cleanup before exiting.

Example:

```bash id="z9p2wq"
kill -TERM 1234
```

Equivalent shorthand:

```bash id="p8w1vf"
kill 1234
```

### 🖆 SIGKILL

`SIGKILL` requests immediate termination by the kernel.

It cannot be caught, blocked, or ignored by the target process.

Example:

```bash id="d5r7mx"
kill -KILL 1234
```

Equivalent shorthand:

```bash id="m4k2yj"
kill -9 1234
```

Because the process cannot handle `SIGKILL`, it cannot perform its normal application-level cleanup.

### 🖆 SIGSTOP

`SIGSTOP` stops a process.

It cannot be caught, blocked, or ignored.

Example:

```bash id="b7n4ks"
kill -STOP 1234
```

### 🖆 SIGCONT

`SIGCONT` resumes a stopped process.

Example:

```bash id="f2c8hv"
kill -CONT 1234
```

### 🖆 SIGHUP

`SIGHUP` traditionally indicates that a controlling terminal has disconnected.

Many server applications also use it as a convention to reload configuration.

Example:

```bash id="q5m8vz"
kill -HUP 1234
```

The actual behavior depends on the application's signal handler.

# 🗁 Signal Dispositions

### 🖆 Default Signal Action

Every standard signal has a default action defined by the operating-system interface.

Common default action categories include:

* Terminate the process.
* Terminate and generate a core dump.
* Stop the process.
* Continue the process.
* Ignore the signal.

The default action depends on the particular signal.

### 🖆 Signal Handler

A signal handler is a function executed when a process receives a signal for which it has registered a handler.

Applications use handlers to implement custom signal behavior.

Example in C:

```c id="h8v3qt"
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void handle_signal(int signal_number) {
    printf("Received signal: %d\n", signal_number);
}

int main(void) {
    signal(SIGINT, handle_signal);

    printf("Press Ctrl+C to send SIGINT.\n");

    while (1) {
        pause();
    }

    return 0;
}
```

This example demonstrates signal handling, but `printf()` is not async-signal-safe. Production signal handlers should use only async-signal-safe operations.

### 🖆 Ignoring a Signal

A process can configure certain signals to be ignored.

Example:

```c id="x4w6pj"
#include <signal.h>
#include <unistd.h>

int main(void) {
    signal(SIGINT, SIG_IGN);

    while (1) {
        pause();
    }

    return 0;
}
```

`SIGKILL` and `SIGSTOP` cannot be ignored.

### 🖆 Signal Disposition Comparison

| Disposition | Description |
|---|---|
| Default | Apply the signal's default action |
| Handler | Execute a registered signal-handling function |
| Ignore | Discard the signal |

# 🗁 Signal Generation

### 🖆 Terminal-Generated Signals

A terminal can generate signals through keyboard shortcuts.

| Shortcut | Common Signal |
|---|---|
| `Ctrl+C` | `SIGINT` |
| `Ctrl+Z` | `SIGTSTP` |
| `Ctrl+\` | `SIGQUIT` |

These shortcuts are subject to terminal configuration and foreground process-group behavior.

### 🖆 Process-Generated Signals

A process can send a signal to another process using system calls such as:

* `kill()`.
* `raise()`.
* `sigqueue()`.

Example:

```c id="q1n7vc"
#include <signal.h>
#include <unistd.h>

int main(void) {
    raise(SIGTERM);

    return 0;
}
```

`raise()` sends the signal to the calling process.

### 🖆 Kernel-Generated Signals

The kernel may generate signals in response to events such as:

* Invalid memory access.
* Illegal instructions.
* Arithmetic exceptions.
* Broken pipe operations.
* Child-process state changes.

For example, an invalid memory access may cause `SIGSEGV`.

# 🗁 Signal Handling in C

### 🖆 The signal() Function

The `signal()` function provides a basic interface for configuring signal dispositions.

```c
#include <signal.h>

void handler(int signal_number) {
    /* Signal handling */
}

int main(void) {
    signal(SIGINT, handler);

    return 0;
}
```

For more precise and portable signal-handling behavior, POSIX applications should generally use `sigaction()`.

### 🖆 The sigaction() Function

`sigaction()` provides detailed control over signal handling.

Example:

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

static volatile sig_atomic_t received = 0;

void handle_sigint(int signal_number) {
    received = signal_number;
}

int main(void) {
    struct sigaction action = {0};

    action.sa_handler = handle_sigint;
    sigemptyset(&action.sa_mask);
    action.sa_flags = 0;

    if (sigaction(SIGINT, &action, NULL) == -1) {
        perror("sigaction");
        return 1;
    }

    while (!received) {
        pause();
    }

    write(STDOUT_FILENO, "SIGINT received\n", 16);

    return 0;
}
```

The handler only updates a `volatile sig_atomic_t` variable. The main execution flow performs the output operation after signal delivery.

### 🖆 Signal Masking

A signal mask determines which signals are temporarily blocked from delivery to a thread.

POSIX provides functions such as:

* `sigemptyset()`.
* `sigfillset()`.
* `sigaddset()`.
* `sigdelset()`.
* `sigprocmask()`.
* `pthread_sigmask()`.

Example:

```c
#include <signal.h>

int main(void) {
    sigset_t set;

    sigemptyset(&set);
    sigaddset(&set, SIGINT);

    sigprocmask(SIG_BLOCK, &set, NULL);

    /* SIGINT is blocked for the calling thread. */

    sigprocmask(SIG_UNBLOCK, &set, NULL);

    return 0;
}
```

In multithreaded programs, `pthread_sigmask()` is the appropriate interface for managing the calling thread's signal mask.

### 🖆 Pending Signals

A signal is pending when it has been generated but has not yet been delivered.

A process or thread can inspect pending signals using `sigpending()`.

Signals may be pending because:

* The signal is blocked.
* The target thread is not currently able to receive it.
* Signal delivery is deferred by execution conditions.

Standard signals generally do not queue multiple independent instances of the same signal while one is already pending.

Real-time signals provide queuing behavior.

# 🗁 Signal Safety

### 🖆 Asynchronous Signal Handling

A signal handler may interrupt normal program execution at almost any point.

This creates restrictions on which functions are safe to call from the handler.

### 🖆 Async-Signal-Safe Functions

POSIX defines a set of functions that are safe to call from signal handlers.

Examples include:

* `write()`.
* `_exit()`.
* `kill()`.
* `sigaction()`.
* `sigprocmask()`.

Functions such as `printf()`, `malloc()`, and many standard-library operations are not generally async-signal-safe.

### 🖆 Safe Signal Handler Design

A reliable signal handler should:

* Perform minimal work.
* Avoid dynamic memory allocation.
* Avoid standard I/O functions.
* Avoid acquiring ordinary mutexes.
* Avoid calling non-async-signal-safe functions.
* Set a `volatile sig_atomic_t` flag when appropriate.
* Delegate complex cleanup to the main application flow.

### 🖆 Graceful Shutdown Pattern

A common design is to receive a termination signal, record the request, and perform cleanup in the normal execution flow.

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static volatile sig_atomic_t shutdown_requested = 0;

void handle_termination(int signal_number) {
    shutdown_requested = 1;
}

int main(void) {
    struct sigaction action = {0};

    action.sa_handler = handle_termination;
    sigemptyset(&action.sa_mask);

    sigaction(SIGTERM, &action, NULL);
    sigaction(SIGINT, &action, NULL);

    while (!shutdown_requested) {
        pause();
    }

    printf("Performing graceful shutdown...\n");

    /* Release application resources here. */

    return 0;
}
```

For production event loops, use a synchronization design that avoids lost wakeups, such as `pselect()`, `sigwaitinfo()`, or an appropriate self-pipe or event mechanism.

# 🗁 Signal Handling in Linux

### 🖆 List Available Signals

```bash
kill -l
```

This displays signal names and their platform-specific identifiers.

### 🖆 Send a Signal

```bash
kill -TERM 1234
```

Send `SIGINT`:

```bash
kill -INT 1234
```

Send `SIGKILL`:

```bash
kill -KILL 1234
```

### 🖆 Find a Process Before Sending a Signal

```bash
pgrep -a nginx
```

Send a termination request by process name:

```bash
pkill -TERM nginx
```

### 🖆 Monitor Signal-Related System Calls

Use `strace` to inspect signal-related behavior:

```bash
strace -e trace=signal -p 1234
```

### 🖆 Send a Signal Using Python

```python
import os
import signal

pid = 1234

os.kill(pid, signal.SIGTERM)
```

The target process must be accessible under the current user's permissions or the caller's privileges.

# 🗁 Signal Handling in macOS

### 🖆 Inspect Signals

```bash
kill -l
```

### 🖆 Send a Signal

```bash
kill -TERM 1234
```

### 🖆 Find a Process

```bash
pgrep -fl application-name
```

### 🖆 Terminate a Process by Name

```bash
pkill -TERM application-name
```

macOS supports common POSIX signal interfaces, including `sigaction()`, `kill()`, and signal masking.

# 🗁 Windows Process Notifications

### 🖆 Windows Console Control Events

Windows does not implement Unix signals as its native process-notification mechanism.

Console applications instead use console control events such as:

* `CTRL_C_EVENT`.
* `CTRL_BREAK_EVENT`.
* `CTRL_CLOSE_EVENT`.
* `CTRL_LOGOFF_EVENT`.
* `CTRL_SHUTDOWN_EVENT`.

Applications can register a console control handler using `SetConsoleCtrlHandler()`.

### 🖆 Windows Process Termination

Windows provides process-management APIs such as:

* `TerminateProcess()`.
* `ExitProcess()`.
* `GenerateConsoleCtrlEvent()`.
* `SetConsoleCtrlHandler()`.

PowerShell can request process termination:

```powershell
Stop-Process -Id 1234
```

### 🖆 Windows vs Unix Signals

| Unix-Like Systems | Windows |
|---|---|
| POSIX signals | Console control events and other notification mechanisms |
| `SIGTERM` | No exact universal equivalent |
| `SIGINT` | `CTRL_C_EVENT` for console applications |
| `SIGKILL` | `TerminateProcess()` is a forced-termination API |
| `sigaction()` | `SetConsoleCtrlHandler()` for console control handling |

Windows and Unix signal mechanisms have different semantics and should not be treated as directly interchangeable.

# 🗁 Real-Time Signals

### 🖆 What Are Real-Time Signals?

POSIX real-time signals provide extended signal-delivery functionality.

Compared with traditional standard signals, real-time signals support:

* Queuing multiple instances.
* Preserving signal order within the same signal number.
* Carrying an associated value.
* Defined ordering behavior for real-time signal delivery.

### 🖆 Real-Time Signal Range

POSIX provides a range of real-time signals.

On Linux, the available range can be inspected using:

```bash
kill -l
```

The actual signal numbers are implementation-dependent.

### 🖆 Sending a Queued Signal

The `sigqueue()` function allows an application to send a signal with an associated value.

Example:

```c
#include <signal.h>
#include <unistd.h>

int main(void) {
    union sigval value;

    value.sival_int = 100;

    sigqueue(getpid(), SIGRTMIN, value);

    return 0;
}
```

This example sends a real-time signal to the calling process. A production application should also configure an appropriate handler or synchronous signal-waiting mechanism.

# 🗁 Signals and Interprocess Communication

### 🖆 Signals as IPC

Signals provide a lightweight notification mechanism between processes.

A process can notify another process that an event occurred.

Examples include:

* Requesting termination.
* Notifying a child-process state change.
* Triggering a reload operation.
* Notifying a timer event.
* Interrupting an operation.

### 🖆 Signals vs Other IPC Mechanisms

| Mechanism | Primary Purpose |
|---|---|
| Signals | Event notification |
| Pipes | Byte-stream communication |
| Named pipes | Communication through a filesystem-visible endpoint |
| Message queues | Structured message exchange |
| Shared memory | High-speed shared data access |
| Sockets | Local or network communication |

Signals are not generally suitable for transferring large amounts of application data.

# 🗁 Signal Troubleshooting

### 🖆 Process Does Not Terminate with SIGTERM

Possible causes:

* The process has installed a custom handler.
* The application is performing cleanup.
* The process is blocked in an operation.
* The signal is blocked.
* The sender lacks permission.

Inspect the process:

```bash
ps -p 1234 -o pid,ppid,state,comm
```

Review application logs and signal-handling behavior.

### 🖆 Process Remains After SIGKILL

`SIGKILL` cannot be caught, blocked, or ignored.

If a process remains visible after receiving it, investigate whether it is stuck in an uninterruptible kernel wait or whether process cleanup is delayed.

Inspect its state:

```bash
ps -p 1234 -o pid,state,wchan:32,comm
```

### 🖆 Unexpected SIGPIPE

A process may receive `SIGPIPE` when writing to a pipe or socket whose reading endpoint has been closed.

Investigate:

* Pipe lifecycle.
* Socket connection state.
* Reader-process termination.
* Error handling for write operations.

### 🖆 Application Crashes from SIGSEGV

`SIGSEGV` commonly indicates an invalid memory access.

Possible causes:

* Dereferencing a null pointer.
* Accessing freed memory.
* Writing outside allocated memory.
* Invalid pointer arithmetic.
* Accessing protected memory.

Use debugging tools and core dumps to investigate the underlying memory error.

# 🗁 Best Practices

### 🖆 Signal Management

* Prefer `SIGTERM` for graceful process termination.
* Use `SIGKILL` only when normal termination cannot complete.
* Install handlers using `sigaction()` in POSIX applications.
* Keep signal handlers short and predictable.
* Use only async-signal-safe functions inside handlers.
* Use `volatile sig_atomic_t` for simple handler-to-main-flow flags.
* Understand signal masking in multithreaded applications.
* Handle child-process notifications correctly.
* Avoid treating signals as a general-purpose data transport.
* Implement graceful shutdown and resource cleanup.
* Test signal behavior under realistic execution conditions.

# 🗁 Practical Exercises

### 🖆 Exercise: Send Common Signals

1. Start a long-running process.
2. Identify its PID.
3. Send `SIGTERM`.
4. Observe the process termination.
5. Start another process.
6. Send `SIGSTOP`.
7. Inspect its state.
8. Send `SIGCONT`.
9. Observe resumed execution.

Example:

```bash
sleep 300 &
PID=$!

kill -STOP "$PID"
ps -p "$PID" -o pid,state,comm

kill -CONT "$PID"

kill -TERM "$PID"
wait "$PID"
```

### 🖆 Exercise: Handle SIGINT in C

1. Create a C program.
2. Register a `SIGINT` handler using `sigaction()`.
3. Start the program.
4. Press `Ctrl+C`.
5. Observe the notification.
6. Implement a graceful shutdown flag.

### 🖆 Exercise: Handle SIGTERM

1. Create a long-running application.
2. Register a `SIGTERM` handler.
3. Start the application in the background.
4. Send `SIGTERM`.
5. Perform cleanup in the normal execution flow.
6. Verify that the process exits.

### 🖆 Exercise: Inspect Signal Delivery

1. Start a test process.
2. Attach `strace` to the process.
3. Send different signals.
4. Observe signal-related system calls and delivery.
5. Compare default and custom signal behavior.

# 🗁 Key Takeaways

* Signals are asynchronous notifications used by Unix-like operating systems.
* Signals can originate from the kernel, other processes, terminals, or hardware-related exceptions.
* `SIGINT` commonly represents a terminal interrupt.
* `SIGTERM` requests graceful termination.
* `SIGKILL` forces termination and cannot be handled.
* `SIGSTOP` stops a process, while `SIGCONT` resumes it.
* Signal dispositions include default actions, custom handlers, and ignored signals.
* `sigaction()` provides precise POSIX signal-handling control.
* Signal handlers must follow async-signal-safety rules.
* Real-time signals support queued delivery and associated values.
* Windows uses different native process-notification mechanisms.
* Proper signal handling supports reliable process supervision and graceful application shutdown.

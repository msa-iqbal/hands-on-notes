# Linux Process Signals and Signal Handling

Signals are software notifications used by the Linux kernel and processes to communicate events and request specific actions.

A signal can notify a process that:

* Another process requested termination.
* A user interrupted a foreground command.
* A child process changed its execution state.
* An illegal memory access occurred.
* A terminal session ended.
* A timer expired.
* An application-specific event occurred.

Signals are an essential part of Linux process management, inter-process communication, and operating system behavior.

# 🗁 Understand What a Signal Is

A signal is an asynchronous notification delivered to a process or thread.

When a process receives a signal, the kernel determines how it should be handled.

A signal can have one of several dispositions:

1. **Default action:** The kernel performs the signal's default behavior.
2. **Ignored:** The signal is discarded.
3. **Caught:** The process executes a registered signal handler.

For example, when a user presses `Ctrl + C` in a terminal, the terminal driver normally sends `SIGINT` to the foreground process group.

The process may terminate, handle the interruption, or ignore it depending on its signal disposition.

# 🗁 Understand Common Linux Signals

Linux defines several standard signals.

| Signal | Typical Number | Default Action | Purpose |
|---|---:|---|---|
| `SIGHUP` | 1 | Terminate | Terminal hangup notification |
| `SIGINT` | 2 | Terminate | Interrupt from keyboard |
| `SIGQUIT` | 3 | Core dump | Quit request |
| `SIGILL` | 4 | Core dump | Illegal instruction |
| `SIGTRAP` | 5 | Core dump | Trace or breakpoint trap |
| `SIGABRT` | 6 | Core dump | Abnormal termination |
| `SIGBUS` | 7 | Core dump | Bus error |
| `SIGFPE` | 8 | Core dump | Erroneous arithmetic operation |
| `SIGKILL` | 9 | Terminate | Unconditional termination |
| `SIGUSR1` | 10 | Terminate | User-defined signal |
| `SIGSEGV` | 11 | Core dump | Invalid memory reference |
| `SIGUSR2` | 12 | Terminate | User-defined signal |
| `SIGPIPE` | 13 | Terminate | Broken pipe |
| `SIGALRM` | 14 | Terminate | Alarm timer expiration |
| `SIGTERM` | 15 | Terminate | Termination request |
| `SIGCHLD` | 17 | Ignore | Child process state change |
| `SIGCONT` | 18 | Continue | Resume stopped process |
| `SIGSTOP` | 19 | Stop | Unconditional stop |
| `SIGTSTP` | 20 | Stop | Terminal stop request |
| `SIGTTIN` | 21 | Stop | Background terminal input |
| `SIGTTOU` | 22 | Stop | Background terminal output |

Signal numbers shown above are common on x86 and many other Linux architectures, but some architectures use different numbers.

The default action is not necessarily the action a particular process performs because processes can catch or ignore many signals.

# 🗁 List Available Signals

Use the `kill` command:

```bash
kill -l
```

Display a particular signal name:

```bash
kill -l 15
```

Convert a signal name to its number:

```bash
kill -l TERM
```

You can also inspect signal documentation:

```bash
man 7 signal
```

The manual describes signal behavior, signal dispositions, and signal-related concepts.

# 🗁 Understand Default Signal Actions

Each signal has a default action defined by the operating system.

Common categories include:

| Default Action | Description |
|---|---|
| Terminate | Terminate the process |
| Core dump | Terminate and potentially generate a core dump |
| Stop | Suspend process execution |
| Continue | Resume a stopped process |
| Ignore | Discard the signal |

For example:

* `SIGTERM` normally terminates a process.
* `SIGKILL` terminates a process immediately.
* `SIGSTOP` suspends a process.
* `SIGCONT` resumes a stopped process.
* `SIGCHLD` normally has an ignore default disposition, but its delivery can still be useful for child-process management.

# 🗁 Understand Signal Dispositions

A signal disposition determines what happens when a process receives a signal.

There are three important dispositions:

**Default disposition**

The process uses the operating system's default action.

**Ignored disposition**

The process ignores the signal.

**Caught disposition**

The process executes a custom signal handler.

For example, a server may catch `SIGTERM` to stop accepting new connections and finish active requests before exiting.

`SIGKILL` and `SIGSTOP` are special: their dispositions cannot be changed to caught or ignored.

# 🗁 Understand Signal Generation and Delivery

Signals can originate from different sources.

**Terminal input**

A user presses `Ctrl + C`.

The terminal driver generates `SIGINT` for the foreground process group.

**Another process**

A process sends a signal using a system call such as `kill()`.

**The kernel**

The kernel generates signals for events such as invalid memory access or arithmetic exceptions.

**Timers**

A process can receive a signal when a configured timer expires.

**Asynchronous I/O**

Certain asynchronous I/O mechanisms can notify a process through signals.

The kernel manages signal generation, pending state, and delivery to eligible processes or threads.

# 🗁 Send a Signal with the kill Command

The `kill` command sends signals to processes.

Syntax:

```bash
kill -SIGNAL PID
```

Request graceful termination:

```bash
kill -TERM 2450
```

Force termination:

```bash
kill -KILL 2450
```

Send an interrupt:

```bash
kill -INT 2450
```

Send a user-defined signal:

```bash
kill -USR1 2450
```

The `kill` command is a user-space interface for requesting signal delivery. It does not directly execute the signal handler.

# 🗁 Understand the kill System Call

Linux provides a system call named `kill()` for sending signals.

Its conceptual interface is:

```c
int kill(pid_t pid, int sig);
```

The arguments are:

* `pid`: Target process or process group, depending on its value.
* `sig`: Signal number to send.

A C example:

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    pid_t target_pid = 1234;

    if (kill(target_pid, SIGTERM) == -1) {
        perror("kill");
        return 1;
    }

    printf("SIGTERM sent successfully.\n");

    return 0;
}
```

Compile:

```bash
gcc signal_sender.c -o signal_sender
```

Run:

```bash
./signal_sender
```

Replace `1234` with the PID of a process you are authorized to signal.

The system call returns `0` when signal delivery is accepted and `-1` when an error occurs. A successful return does not guarantee that the target has already handled the signal.

# 🗁 Understand Process and Thread Signal Handling

Linux supports signals directed at processes and signals directed at individual threads.

A process can contain multiple threads, and each thread has its own signal mask.

There are two important categories:

**Process-directed signals**

These target a process as a whole.

Examples include signals sent using:

```c
kill(pid, SIGTERM);
```

The kernel may deliver a process-directed signal to an eligible thread in the process.

**Thread-directed signals**

These target a particular thread.

Linux provides the `tgkill()` system call for this purpose.

The distinction matters when designing multithreaded applications.

# 🗁 Understand Signal Masks

A signal mask specifies which signals are currently blocked for a thread.

Blocking a signal does not necessarily discard it. A generated blocked signal may remain pending until it becomes unblocked.

Applications commonly use signal masks to control when signals can be delivered.

A process can inspect and modify its signal mask using functions such as:

* `sigprocmask()`
* `pthread_sigmask()`

For multithreaded programs, `pthread_sigmask()` is the appropriate interface for managing the calling thread's signal mask.

# 🗁 Understand Pending Signals

A pending signal has been generated but has not yet been delivered.

This can happen when:

* The signal is blocked.
* The target thread is not currently eligible to receive it.
* The process has not yet reached a point where the signal can be handled.

Linux provides the `sigpending()` function to inspect pending blocked signals.

Example:

```c
#include <signal.h>
#include <stdio.h>

int main(void)
{
    sigset_t pending;

    if (sigpending(&pending) == -1) {
        perror("sigpending");
        return 1;
    }

    if (sigismember(&pending, SIGTERM)) {
        printf("SIGTERM is pending.\n");
    } else {
        printf("SIGTERM is not pending.\n");
    }

    return 0;
}
```

A pending signal is not necessarily a signal that has already executed a handler.

Standard signals generally do not queue multiple independent instances of the same signal while pending. Real-time signals provide queued delivery semantics.

# 🗁 Understand Signal Handlers

A signal handler is a function executed when a process receives a signal for which it has registered a handler.

C applications can register handlers using `sigaction()`.

Example:

```c
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static volatile sig_atomic_t running = 1;

void handle_sigint(int signal_number)
{
    running = 0;
}

int main(void)
{
    struct sigaction action = {0};

    action.sa_handler = handle_sigint;
    sigemptyset(&action.sa_mask);

    if (sigaction(SIGINT, &action, NULL) == -1) {
        perror("sigaction");
        return 1;
    }

    printf("Press Ctrl+C to request shutdown.\n");

    while (running) {
        pause();
    }

    printf("Shutdown requested.\n");

    return 0;
}
```

Compile:

```bash
gcc signal_handler.c -o signal_handler
```

Run:

```bash
./signal_handler
```

Press `Ctrl + C`.

Instead of immediately terminating through the default `SIGINT` action, the application receives the signal and exits its loop.

`volatile sig_atomic_t` is useful for simple communication between a signal handler and the main execution flow.

Signal handlers must be designed carefully. Many library functions are not async-signal-safe and must not be called from a signal handler.

# 🗁 Understand sigaction()

`sigaction()` is the preferred POSIX interface for installing signal handlers.

Conceptual syntax:

```c
int sigaction(
    int signum,
    const struct sigaction *act,
    struct sigaction *oldact
);
```

Important members of `struct sigaction` include:

| Member | Purpose |
|---|---|
| `sa_handler` | Simple signal handler |
| `sa_sigaction` | Extended handler with additional information |
| `sa_mask` | Additional signals blocked during handler execution |
| `sa_flags` | Handler behavior options |
| `sa_restorer` | Internal or architecture-specific implementation detail |

Common flags include:

* `SA_RESTART`: Requests restarting certain interrupted system calls where supported.
* `SA_SIGINFO`: Uses the extended signal-handler interface.
* `SA_NOCLDWAIT`: Changes child-process termination and zombie handling behavior for `SIGCHLD`.

The actual behavior of interrupted system calls depends on the operation and interface.

# 🗁 Understand Standard and Real-Time Signals

Linux supports standard signals and real-time signals.

**Standard signals**

Examples:

* `SIGTERM`
* `SIGINT`
* `SIGHUP`
* `SIGUSR1`

Standard signals generally do not queue multiple instances of the same signal while one is already pending.

**Real-time signals**

Real-time signals provide additional capabilities:

* Multiple instances can be queued.
* Queued signals preserve delivery order within the same signal number.
* They can carry an associated value.
* They support application-defined communication.

Real-time signals occupy a range beginning at `SIGRTMIN` and ending at `SIGRTMAX`.

The exact numeric range depends on the platform and runtime environment.

Inspect the range in C:

```c
#include <signal.h>
#include <stdio.h>

int main(void)
{
    printf("SIGRTMIN = %d\n", SIGRTMIN);
    printf("SIGRTMAX = %d\n", SIGRTMAX);

    return 0;
}
```

Compile:

```bash
gcc realtime_signals.c -o realtime_signals
```

# 🗁 Understand SIGCHLD

`SIGCHLD` is generated when a child process changes state, such as terminating or stopping.

It is important for parent processes that manage child processes.

Example:

```c
#include <signal.h>
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void)
{
    pid_t pid = fork();

    if (pid == -1) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("Child process running.\n");
        _exit(0);
    }

    wait(NULL);

    printf("Parent collected child status.\n");

    return 0;
}
```

The parent uses `wait()` to collect the child's termination status.

Without proper child-process handling, terminated children can remain as zombies until their status is collected.

For more advanced process management, applications can use `sigaction()` and `waitpid()`.

# 🗁 Understand SIGPIPE

`SIGPIPE` can occur when a process writes to a pipe or socket whose reading endpoint has been closed.

Example:

```bash
yes | head -n 5
```

The `head` command exits after reading five lines. The `yes` command may then attempt to write to a pipe with no remaining reader.

This can generate `SIGPIPE` for `yes`, causing its normal termination.

Applications can handle or ignore `SIGPIPE` and inspect the resulting write error where appropriate.

# 🗁 Understand SIGSEGV

`SIGSEGV` indicates an invalid memory reference.

It commonly occurs when a program:

* Dereferences an invalid pointer.
* Accesses memory outside an allowed region.
* Writes to protected memory.
* Uses a pointer after its memory has been released.

Example:

```c
#include <stdio.h>

int main(void)
{
    int *pointer = NULL;

    *pointer = 100;

    return 0;
}
```

Compile and run:

```bash
gcc segfault.c -o segfault
./segfault
```

The program will typically terminate with a segmentation fault.

Debugging tools such as `gdb`, AddressSanitizer, and core dumps can help investigate the underlying problem.

# 🗁 Understand SIGFPE

`SIGFPE` represents an erroneous arithmetic operation or floating-point exception.

It may be generated by integer arithmetic errors such as division by zero.

Example:

```c
#include <stdio.h>

int main(void)
{
    int a = 10;
    int b = 0;

    printf("%d\n", a / b);

    return 0;
}
```

Compile and run:

```bash
gcc arithmetic_error.c -o arithmetic_error
./arithmetic_error
```

The result depends on compiler and execution behavior, but integer division by zero on Linux commonly results in `SIGFPE`.

# 🗁 Understand Signals and Terminal Control

The terminal driver uses signals to support interactive process control.

Common keyboard shortcuts:

| Shortcut | Typical Signal | Purpose |
|---|---|---|
| `Ctrl + C` | `SIGINT` | Interrupt foreground process group |
| `Ctrl + Z` | `SIGTSTP` | Suspend foreground process group |
| `Ctrl + \` | `SIGQUIT` | Request quit and possible core dump |

These signals are normally directed to the foreground process group rather than necessarily to one individual process.

Terminal behavior can be changed through terminal configuration.

# 🗁 Understand Signals and Shell Job Control

Shell job control uses signals to manage foreground and background jobs.

For example:

```bash
sleep 300
```

Press `Ctrl + Z` to suspend the foreground job.

Inspect jobs:

```bash
jobs
```

Resume it in the background:

```bash
bg
```

Bring it back to the foreground:

```bash
fg
```

Terminate the job:

```bash
kill %1
```

The `%1` notation refers to job number 1 in the current shell.

Job control is closely related to process groups, sessions, and terminal-generated signals.

# 🗁 Inspect Signal Information Through /proc

Linux exposes signal-related process information through the `/proc` filesystem.

Inspect a process:

```bash
cat /proc/PID/status
```

Look for fields such as:

```text
SigPnd:
ShdPnd:
SigBlk:
SigIgn:
SigCgt:
```

These fields represent:

| Field | Meaning |
|---|---|
| `SigPnd` | Thread-pending signals |
| `ShdPnd` | Process-shared pending signals |
| `SigBlk` | Blocked signals |
| `SigIgn` | Ignored signals |
| `SigCgt` | Caught signals |

The values are hexadecimal bitmasks representing signal numbers.

Inspect the status of a running process:

```bash
cat /proc/$$/status
```

Here, `$$` expands to the PID of the current shell.

# 🗁 Understand Signal Security and Permissions

Signal delivery is controlled by Linux permission checks.

Generally, a process can signal another process when:

* Both processes have compatible user identities.
* The sender has the required administrative capability.
* The operation is otherwise permitted by the system's security configuration.

For example:

```bash
kill -TERM 2450
```

A process owned by another user may require:

```bash
sudo kill -TERM 2450
```

Linux also provides `pidfd_send_signal()` for signaling a process through a process file descriptor.

This interface can help avoid certain PID-reuse races in applications that manage process lifecycles.

# 🗁 Practical Exercises

**Exercise: List available signals**

```bash
kill -l
```

Identify the names and numbers of `SIGTERM`, `SIGKILL`, `SIGINT`, and `SIGSTOP`.

**Exercise: Create a test process**

```bash
sleep 300 &
PID=$!

echo "$PID"
```

**Exercise: Send SIGTERM**

```bash
kill -TERM "$PID"
```

Verify:

```bash
ps -p "$PID"
```

**Exercise: Suspend a process**

```bash
sleep 300 &
PID=$!

kill -STOP "$PID"
```

Inspect:

```bash
ps -p "$PID" -o pid,stat,comm
```

**Exercise: Resume the process**

```bash
kill -CONT "$PID"
```

**Exercise: Send SIGUSR1**

Start another test process:

```bash
sleep 300 &
PID=$!
```

Send the signal:

```bash
kill -USR1 "$PID"
```

Observe the process state:

```bash
ps -p "$PID" -o pid,stat,comm
```

The default action for `SIGUSR1` is termination. Applications can instead register a custom handler.

**Exercise: Inspect signal masks**

```bash
cat /proc/$$/status | grep -E '^Sig(Pnd|Blk|Ign|Cgt):'
```

**Exercise: Observe terminal signals**

Run:

```bash
sleep 300
```

Press `Ctrl + Z`.

Inspect:

```bash
jobs
```

Resume:

```bash
fg
```

Press `Ctrl + C` to interrupt it.

**Exercise: Explore signal documentation**

```bash
man 7 signal
```

Then inspect:

```bash
man 2 sigaction
```

And:

```bash
man 2 kill
```

# 🗁 Knowledge Check

1. What is a Linux signal?
2. What are the three main signal dispositions?
3. What is the difference between a caught and ignored signal?
4. Which signals cannot be caught or ignored?
5. What is the default action of `SIGTERM`?
6. What happens when a process receives `SIGKILL`?
7. What is the difference between standard and real-time signals?
8. What is a pending signal?
9. What does a signal mask control?
10. What is a signal handler?
11. Why is `sigaction()` preferred over older signal-handling interfaces?
12. What does `SIGCHLD` indicate?
13. Why is `waitpid()` important for child-process management?
14. What causes `SIGPIPE`?
15. What causes `SIGSEGV`?
16. What is the typical purpose of `SIGUSR1` and `SIGUSR2`?
17. What signal is normally generated by pressing `Ctrl + C`?
18. What signal is normally generated by pressing `Ctrl + Z`?
19. What information can be found in `/proc/PID/status`?
20. Why should signal handlers avoid unsafe library functions?

# 🗁 Key Takeaways

* Signals are asynchronous notifications used for process communication and control.
* Signals can be generated by the kernel, terminal, timers, and other processes.
* Processes can use default actions, ignore signals, or install custom handlers.
* `SIGTERM` requests graceful termination.
* `SIGKILL` forces termination and cannot be caught or ignored.
* `SIGSTOP` suspends a process, while `SIGCONT` resumes it.
* `SIGINT` is commonly generated by `Ctrl + C`.
* `SIGTSTP` is commonly generated by `Ctrl + Z`.
* `SIGCHLD` helps parents detect child-process state changes.
* Standard signals generally do not queue multiple identical pending instances.
* Real-time signals support queued delivery and additional information.
* `sigaction()` provides a robust interface for installing signal handlers.
* Signal masks control which signals are blocked for a thread.
* `/proc/PID/status` exposes signal-related process information.
* Understanding signals is essential for Linux process management and application development.

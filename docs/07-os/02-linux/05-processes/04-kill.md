# kill — Terminating and Managing Linux Processes

The `kill` command sends signals to processes in Linux. Although its name suggests that it only terminates processes, its primary purpose is to send signals that control process behavior.

Signals are notifications delivered to processes by the operating system or other processes.

The `kill` command is commonly used to:

* Request graceful process termination.
* Forcefully terminate unresponsive processes.
* Suspend and resume processes.
* Send specific signals using signal names or numbers.
* Manage processes by PID.
* Troubleshoot applications that stop responding.

# 🗁 Understand the kill Command

The basic syntax is:

```bash
kill [OPTIONS] PID
```

For example:

```bash
kill 2450
```

By default, `kill` sends `SIGTERM` (signal 15) to the specified process.

`SIGTERM` requests that the process terminate gracefully.

A process may handle this signal to perform cleanup operations before exiting.

# 🗁 Understand Process IDs

Every Linux process has a process identifier (PID).

Find process IDs using:

```bash
ps aux
```

Search for a process:

```bash
pgrep -a nginx
```

Example output:

```text
1250 nginx: master process
1251 nginx: worker process
```

Inspect a particular process:

```bash
ps -p 1250 -o pid,ppid,user,stat,comm
```

Once you identify the correct PID, you can send it a signal.

```bash
kill 1250
```

Always verify that the PID belongs to the intended process before sending a signal.

# 🗁 Send SIGTERM for Graceful Termination

`SIGTERM` is the default signal sent by `kill`.

```bash
kill 2450
```

You can explicitly specify it:

```bash
kill -TERM 2450
```

Or use its numeric value:

```bash
kill -15 2450
```

When a process receives `SIGTERM`, it can:

* Stop accepting new requests.
* Finish ongoing operations.
* Close open files.
* Release application resources.
* Save application state.
* Exit cleanly.

The process can catch, handle, or ignore `SIGTERM`.

This makes it preferable to `SIGKILL` when graceful shutdown is possible.

# 🗁 Send SIGKILL for Forceful Termination

`SIGKILL` immediately terminates a process through the kernel.

```bash
kill -KILL 2450
```

Or:

```bash
kill -9 2450
```

Unlike `SIGTERM`, `SIGKILL` cannot be caught, blocked, or ignored by the target process.

Use it when a process does not respond to a graceful termination request.

A forcefully terminated process cannot perform its own cleanup routines. Its parent process must still handle its termination status.

**Recommended termination sequence:**

```bash
kill -TERM 2450
```

Check whether it is still running:

```bash
ps -p 2450
```

If it remains unresponsive and is still the intended target:

```bash
kill -KILL 2450
```

Do not use `SIGKILL` as the default termination method.

# 🗁 List Available Signals

Use:

```bash
kill -l
```

This displays the signal names supported by the system.

Common signals include:

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Hangup; often used to request configuration reload |
| `SIGINT` | 2 | Interrupt |
| `SIGQUIT` | 3 | Quit and normally generate a core dump |
| `SIGKILL` | 9 | Forceful termination |
| `SIGTERM` | 15 | Graceful termination request |
| `SIGCONT` | 18 | Continue a stopped process |
| `SIGSTOP` | 19 | Stop a process |
| `SIGTSTP` | 20 | Terminal stop request |
| `SIGUSR1` | 10 | Application-defined signal |
| `SIGUSR2` | 12 | Application-defined signal |
| `SIGCHLD` | 17 | Child process state change notification |

Signal numbers can vary across architectures. Prefer signal names in scripts when portability matters.

# 🗁 Send Signals Using Names

You can specify a signal by its name.

Examples:

```bash
kill -TERM 2450
```

```bash
kill -KILL 2450
```

```bash
kill -HUP 2450
```

The `-s` option provides another syntax:

```bash
kill -s TERM 2450
```

```bash
kill -s KILL 2450
```

Signal names are conventionally written without the `SIG` prefix when passed to `kill`.

For example, use `TERM` rather than `SIGTERM`.

# 🗁 Send Signals Using Numbers

Signals can also be specified numerically.

```bash
kill -15 2450
```

```bash
kill -9 2450
```

```bash
kill -1 2450
```

Numeric values are compact, but signal names are generally easier to understand in scripts.

# 🗁 Send a Signal to Multiple Processes

You can provide multiple PIDs in one command.

Example:

```bash
kill -TERM 2450 2451 2452
```

This sends `SIGTERM` to each specified process.

Forcefully terminate multiple processes:

```bash
kill -KILL 2450 2451
```

If a signal cannot be delivered to one process, the command may report an error for that target while processing the others.

# 🗁 Suspend a Process with SIGSTOP

`SIGSTOP` suspends a process.

```bash
kill -STOP 2450
```

A stopped process does not continue executing until it receives an appropriate continuation signal.

Check its state:

```bash
ps -p 2450 -o pid,stat,comm
```

The process state commonly contains `T` while stopped.

`SIGSTOP` cannot be caught or ignored.

# 🗁 Resume a Process with SIGCONT

Use `SIGCONT` to resume a stopped process.

```bash
kill -CONT 2450
```

This allows the process to continue executing.

Inspect its state:

```bash
ps -p 2450 -o pid,stat,comm
```

The process may not immediately appear as running because it could return to a sleeping state while waiting for work.

# 🗁 Understand SIGTSTP and SIGSTOP

Both signals can stop a process, but they behave differently.

| Feature | SIGSTOP | SIGTSTP |
|---|---|---|
| Purpose | Stop a process | Request terminal-related suspension |
| Can be caught | No | Yes |
| Can be ignored | No | Yes |
| Common use | Administrative process suspension | Terminal job control |
| Resume signal | SIGCONT | SIGCONT |

Pressing `Ctrl + Z` in a terminal normally sends `SIGTSTP` to the foreground process group.

`SIGSTOP` is a stronger suspension mechanism because the process cannot handle or ignore it.

# 🗁 Send SIGHUP to a Process

`SIGHUP` originally represented a terminal hangup.

Some server applications also use it to request configuration reloads or other application-specific actions.

Example:

```bash
kill -HUP 2450
```

For example, some daemons support reloading their configuration after receiving `SIGHUP`.

However, signal behavior depends on the application. `SIGHUP` does not universally mean reload.

Before sending it, check the application's documentation.

# 🗁 Understand Process Ownership and Permissions

A normal user can generally send signals to processes owned by that user.

Sending signals to processes owned by other users usually requires elevated privileges.

Example:

```bash
kill -TERM 2450
```

If permission is denied and the process legitimately requires administrative management:

```bash
sudo kill -TERM 2450
```

Inspect the process owner:

```bash
ps -p 2450 -o pid,user,comm
```

Avoid using `sudo` unnecessarily.

# 🗁 Understand kill Exit Status

The `kill` command reports whether it could send the requested signal.

Example:

```bash
kill -TERM 2450
echo $?
```

A successful exit status is normally:

```text
0
```

A nonzero exit status indicates an error, such as:

* The specified PID does not exist.
* The user lacks permission.
* The signal name or option is invalid.
* The target could not be signaled.

A successful `kill` command does not necessarily mean that the process has terminated. For example, sending `SIGTERM` only requests termination.

Verify the process separately:

```bash
ps -p 2450
```

# 🗁 Use kill with Command Substitution

You can combine process lookup and signal delivery.

Example:

```bash
kill -TERM "$(pgrep -x nginx)"
```

However, if multiple processes match, this may produce multiple PIDs as separate arguments.

For a safer and more explicit workflow, inspect the matches first:

```bash
pgrep -a -x nginx
```

Then select the intended PID.

# 🗁 Understand kill and Process Groups

Linux supports sending signals to process groups.

A negative PID argument can identify a process group.

For example:

```bash
kill -TERM -- -1234
```

This sends `SIGTERM` to the process group whose PGID is `1234`.

The `--` separates command options from the negative process-group identifier.

Inspect process group information:

```bash
ps -eo pid,ppid,pgid,sid,stat,comm
```

Important fields:

| Field | Meaning |
|---|---|
| `PID` | Process identifier |
| `PPID` | Parent process identifier |
| `PGID` | Process group identifier |
| `SID` | Session identifier |

Signal delivery to a process group is useful when managing related processes that belong to the same job.

Be careful: signaling a process group can affect several processes at once.

# 🗁 Understand kill and Shell Built-ins

In Bash, `kill` is normally available as a shell built-in.

Check which implementation is used:

```bash
type kill
```

Display Bash's built-in help:

```bash
help kill
```

You can also inspect the external command, if installed:

```bash
/usr/bin/kill --help
```

The shell built-in and external implementation provide similar core functionality, but their supported options may differ.

# 🗁 Understand the Difference Between kill, pkill, and killall

Linux provides several commands for sending signals to processes.

| Command | Selection method | Example |
|---|---|---|
| `kill` | PID or process group | `kill -TERM 2450` |
| `pkill` | Process name and other matching criteria | `pkill -TERM nginx` |
| `killall` | Process name | `killall nginx` |

`kill` is useful when you know the exact PID.

`pkill` is useful when you want to select processes by name or other attributes.

`killall` selects processes by name, but its behavior can vary across operating systems.

On Linux, `pkill` and `killall` are commonly provided by the `procps` and `psmisc` packages respectively.

# 🗁 Understand Why SIGKILL Does Not Always Solve a Problem

A process may remain visible even after receiving `SIGKILL`.

One example is a process in uninterruptible sleep, commonly shown as `D` in process listings.

Inspect its state:

```bash
ps -p 2450 -o pid,ppid,stat,wchan:32,comm
```

A process waiting for certain kernel operations may not complete termination until the underlying condition changes.

Investigate the relevant storage device, filesystem, network filesystem, or kernel operation rather than repeatedly sending signals.

Another possibility is that the process terminated but its parent has not yet collected its exit status. In that case, it may appear as a zombie.

A zombie has already terminated and cannot be killed again.

# 🗁 Troubleshoot Common kill Problems

**Operation not permitted**

Example:

```text
kill: (2450): Operation not permitted
```

Inspect ownership:

```bash
ps -p 2450 -o pid,user,comm
```

If administrative permission is appropriate:

```bash
sudo kill -TERM 2450
```

**No such process**

Example:

```text
kill: (2450): No such process
```

The process may have already terminated, or the PID may be incorrect.

Check:

```bash
ps -p 2450
```

**Process does not terminate after SIGTERM**

Inspect it:

```bash
ps -p 2450 -o pid,stat,etime,comm
```

Check its application logs and resource activity.

If it remains unresponsive, consider `SIGKILL` after confirming the correct target:

```bash
kill -KILL 2450
```

**Process remains in D state**

Inspect:

```bash
ps -p 2450 -o pid,stat,wchan:32,comm
```

Investigate the underlying I/O or kernel operation.

**Process becomes a zombie**

Inspect its parent:

```bash
ps -p 2450 -o pid,ppid,stat,comm
```

A zombie must be reaped by its parent. Sending additional termination signals to the zombie itself does not solve the problem.

# 🗁 Practical Exercises

**Create a test process**

Start a process in the background:

```bash
sleep 300 &
```

Capture its PID:

```bash
PID=$!
echo "$PID"
```

**Inspect the process**

```bash
ps -p "$PID" -o pid,ppid,user,stat,comm
```

**Send SIGTERM**

```bash
kill -TERM "$PID"
```

Verify:

```bash
ps -p "$PID"
```

**Create another test process**

```bash
sleep 300 &
PID=$!
```

**Suspend it**

```bash
kill -STOP "$PID"
```

Inspect its state:

```bash
ps -p "$PID" -o pid,stat,comm
```

**Resume it**

```bash
kill -CONT "$PID"
```

Inspect again:

```bash
ps -p "$PID" -o pid,stat,comm
```

**Terminate it gracefully**

```bash
kill -TERM "$PID"
```

**Test forceful termination**

Create another process:

```bash
sleep 300 &
PID=$!
```

Send `SIGKILL`:

```bash
kill -KILL "$PID"
```

Verify:

```bash
ps -p "$PID"
```

**Inspect available signals**

```bash
kill -l
```

**Inspect process ownership**

```bash
ps -p "$PID" -o pid,user,comm
```

**Inspect process groups**

```bash
ps -eo pid,ppid,pgid,sid,comm
```

# 🗁 Knowledge Check

1. What is the primary purpose of the `kill` command?
2. What signal does `kill PID` send by default?
3. What is the difference between `SIGTERM` and `SIGKILL`?
4. Why should graceful termination normally be attempted first?
5. Can a process catch or ignore `SIGKILL`?
6. How can you list available signals?
7. How can you send a signal using its name?
8. How can you send a signal using its number?
9. What does `SIGSTOP` do?
10. What does `SIGCONT` do?
11. What is the difference between `SIGSTOP` and `SIGTSTP`?
12. What is `SIGHUP` commonly used for?
13. Why might a successful `kill` command not mean that the process has terminated?
14. What permissions are required to signal another user's process?
15. How can you send a signal to multiple PIDs?
16. What does a negative PID represent when used with `kill`?
17. What is the difference between `kill`, `pkill`, and `killall`?
18. Why can a process remain visible after receiving `SIGKILL`?
19. Can a zombie process be terminated using another signal?
20. How can you verify that a process has stopped?

# 🗁 Key Takeaways

* `kill` sends signals to processes rather than exclusively terminating them.
* `kill PID` sends `SIGTERM` by default.
* `SIGTERM` requests graceful termination.
* `SIGKILL` forcefully terminates a process and cannot be handled or ignored.
* `SIGSTOP` suspends a process.
* `SIGCONT` resumes a stopped process.
* `SIGHUP` may request application-specific actions such as configuration reload.
* `kill -l` lists available signals.
* Signal delivery depends on process ownership and permissions.
* Negative PID arguments can target process groups.
* `pkill` and `killall` provide name-based process selection.
* A successful signal delivery does not guarantee that the target has completed termination.
* Process state inspection with `ps` helps diagnose signal-related problems.

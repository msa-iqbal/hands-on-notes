# Linux Processes

A process is an instance of a running program. When you execute an application or command in Linux, the operating system creates and manages a process to perform its work.

Processes are fundamental to Linux because they allow multiple applications, services, and system tasks to run concurrently.

For example, when you open a terminal and execute:

```bash
firefox
```

Linux starts a Firefox process. When you execute:

```bash
sudo systemctl start nginx
```

Linux performs the requested service operation through processes involved in command execution and service management.

Understanding processes is essential for:

* Linux system administration.
* Application development.
* Server management.
* Performance monitoring.
* Troubleshooting unresponsive applications.
* Managing background tasks.
* Understanding CPU and memory usage.
* Managing application lifecycle and resource consumption.

# 🗁 Understand a Process

A process is a running instance of a program.

A program is a collection of instructions stored on disk, while a process represents an executing instance of those instructions.

For example:

```bash
nano file.txt
```

The `nano` executable is a program. When you run it, Linux creates a process that executes the editor.

You can execute the same program multiple times:

```bash
nano file1.txt
nano file2.txt
```

Depending on how the application is implemented, this may create separate processes or reuse an existing application process.

# 🗁 Understand Program vs Process

| Program | Process |
|---|---|
| Passive executable or application code | Active execution instance |
| Stored on storage | Managed in memory |
| Does not require a PID | Has a process identifier |
| Contains instructions | Executes instructions |
| Can exist without running | Exists while executing or remaining in a process state |

Example:

```bash
/usr/bin/sleep 300
```

The `sleep` executable is the program. The running `sleep 300` instance is the process.

# 🗁 Understand Process Identification

Linux identifies each process using a Process ID (PID).

A PID is a numeric identifier assigned to a process by the kernel.

Example:

```bash
sleep 300 &
```

Possible output:

```text
[1] 2458
```

Here:

* `1` is the shell job number.
* `2458` is the process ID.

Inspect the process:

```bash
ps -p 2458
```

Example:

```text
    PID TTY          TIME CMD
   2458 pts/0    00:00:00 sleep
```

PIDs are unique among currently existing processes, but they can be reused after a process terminates.

# 🗁 Understand Parent and Child Processes

Linux processes can create other processes.

A process that creates another process is called the parent process. The newly created process is called the child process.

For example, when you execute a command in Bash:

```bash
ls -l
```

The shell normally creates a child process to execute the external command.

The relationship can be represented as:

```text
Terminal
   |
   └── Bash Shell
         |
         ├── ls
         ├── pwd
         └── sleep
```

The shell is the parent of these command processes in this simplified example.

Each process has:

* PID: its own process identifier.
* PPID: its parent process identifier.

Inspect a process:

```bash
ps -o pid,ppid,comm -p $$
```

The `$$` variable contains the PID of the current Bash shell.

Inspect the parent process ID:

```bash
echo $PPID
```

# 🗁 Understand Process Creation

Linux provides system calls that allow processes to create and execute other programs.

Two important system-call families are:

* `fork()` — creates a child process.
* `exec()` — replaces the current process image with another program.

A common process-creation sequence is:

1. A parent process calls `fork()`.
2. The kernel creates a child process.
3. The child may call an `exec()` function to execute another program.
4. The parent may wait for the child or continue working.

Conceptual example:

```c
pid_t pid = fork();

if (pid == 0) {
    execlp("ls", "ls", "-l", NULL);
} else {
    wait(NULL);
}
```

This example illustrates the general process creation pattern:

* The parent creates a child.
* The child executes `ls`.
* The parent waits for the child to finish.

The actual implementation should handle errors from `fork()`, `exec()`, and `wait()`.

# 🗁 Understand Process States

A process does not remain in one execution state throughout its lifetime.

The Linux kernel tracks process states to manage scheduling, execution, waiting, and termination.

Common process states include:

| State | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped or traced |
| `Z` | Zombie |
| `I` | Idle kernel thread |

A process can move between states depending on its activity and system events.

# 🗁 Running or Runnable State

The `R` state represents a process that is running on a CPU or ready to run.

Example:

```bash
yes > /dev/null &
```

The `yes` command continuously produces output, while redirection discards it.

Inspect:

```bash
ps -o pid,stat,comm -C yes
```

Possible output:

```text
    PID STAT COMMAND
   2501 R    yes
```

A process marked `R` is not necessarily executing at the exact moment of observation. It may simply be waiting in the scheduler's runnable queue.

Stop the test process:

```bash
pkill yes
```

# 🗁 Interruptible Sleep State

The `S` state indicates that a process is sleeping while waiting for an event.

A process in interruptible sleep can normally be awakened by signals.

Example:

```bash
sleep 300 &
```

Inspect:

```bash
ps -o pid,stat,comm -C sleep
```

Possible output:

```text
    PID STAT COMMAND
   2510 S    sleep
```

The process is waiting for its timer to expire.

This is a normal state for many applications and background services.

# 🗁 Uninterruptible Sleep State

The `D` state indicates that a process is waiting in uninterruptible sleep, commonly while waiting for certain kernel operations such as I/O.

Examples of possible causes include:

* Storage device delays.
* Network filesystem operations.
* Kernel-level I/O waits.
* Certain driver operations.

Inspect process states:

```bash
ps -eo pid,stat,comm
```

A process in `D` state generally cannot be terminated immediately by ordinary signals while it remains in that state.

If a process stays in `D` state for a long time, investigate the underlying resource or kernel operation.

# 🗁 Stopped State

The `T` state indicates that a process has been stopped, often through a job-control signal or debugger.

Example:

```bash
sleep 300
```

Press:

```text
Ctrl + Z
```

The shell suspends the foreground job.

Inspect:

```bash
jobs
```

The process is stopped rather than terminated.

Resume it in the foreground:

```bash
fg
```

Or resume it in the background:

```bash
bg
```

# 🗁 Zombie State

A zombie process is a process that has terminated but still has an entry in the process table because its parent has not yet collected its exit status.

The process has completed execution, but the kernel retains a small amount of information about it.

A zombie commonly appears with the `Z` state.

Example process listing:

```text
PID    PPID   STAT   COMMAND
2601   2400   Z      example
```

A zombie:

* Is no longer executing.
* Does not consume CPU time as a running process.
* Retains a process-table entry.
* Remains until its parent collects its exit status or the parent exits and the child is adopted and reaped.

Zombies are usually a process-management issue rather than an indication that a program is still consuming significant resources.

# 🗁 Understand Process Termination

A process terminates when it finishes execution or is stopped through an appropriate termination mechanism.

Common causes include:

* Normal program completion.
* An error or crash.
* Receiving a terminating signal.
* Being killed by the kernel under certain conditions.
* An explicit termination request.

When a process terminates, it provides an exit status to its parent.

Conventionally:

* Exit status `0` indicates success.
* A nonzero exit status generally indicates an error or another condition.

Example:

```bash
true
echo $?
```

Output:

```text
0
```

Another example:

```bash
false
echo $?
```

Output:

```text
1
```

The shell variable `$?` contains the exit status of the most recently completed foreground command.

# 🗁 Understand Process Credentials

Linux uses process credentials to determine which resources a process can access.

Important identity attributes include:

* Real User ID (RUID).
* Effective User ID (EUID).
* Saved User ID (SUID).
* Real Group ID (RGID).
* Effective Group ID (EGID).
* Supplementary groups.

These credentials help the kernel enforce access control.

Inspect process identity:

```bash
ps -o pid,ppid,user,uid,group,gid,comm -p $$
```

For a more detailed view:

```bash
cat /proc/$$/status
```

Look for entries such as:

```text
Uid:
Gid:
Groups:
```

The effective user and group credentials are particularly important when determining access to protected resources.

# 🗁 Understand Process Memory

Each process has its own virtual address space.

The operating system provides a virtual memory abstraction that allows processes to use memory independently of physical memory layout.

A process's memory commonly includes:

| Memory area | Purpose |
|---|---|
| Text segment | Executable instructions |
| Data segment | Initialized global and static variables |
| BSS | Uninitialized or zero-initialized global and static variables |
| Heap | Dynamically allocated memory |
| Stack | Function calls, local variables, and execution context |
| Memory mappings | Shared libraries, mapped files, and other regions |

The exact memory layout depends on the architecture, executable format, runtime, and operating system configuration.

Inspect process memory information:

```bash
ps -p PID -o pid,rss,vsz,comm
```

Replace `PID` with the process identifier.

Alternatively:

```bash
cat /proc/PID/status
```

Important memory fields include:

* `VmSize`: virtual memory size.
* `VmRSS`: resident memory size.
* `VmData`: data segment size.
* `VmStk`: stack size.

# 🗁 Understand Virtual Memory

Virtual memory allows each process to operate with its own address space.

A process uses virtual addresses, which the processor's memory-management unit and kernel translate into physical memory locations when required.

Benefits include:

* Process isolation.
* Memory protection.
* Efficient memory allocation.
* Shared memory mappings.
* Demand paging.
* Support for memory overcommit policies.

Two processes can use the same virtual address without necessarily accessing the same physical memory.

This isolation is a major foundation of Linux process security.

# 🗁 Understand CPU Scheduling

The Linux kernel scheduler determines which runnable process or thread receives CPU time.

Modern Linux systems use scheduling mechanisms designed to balance fairness, responsiveness, and workload requirements.

The scheduler considers factors such as:

* Process scheduling policy.
* Scheduling priority.
* CPU availability.
* Runnable tasks.
* CPU affinity.
* Real-time scheduling requirements.

A process can be runnable without currently executing because other tasks may be scheduled first.

Inspect process scheduling information:

```bash
ps -o pid,ni,pri,cls,stat,comm -p PID
```

Important fields:

| Field | Meaning |
|---|---|
| `NI` | Nice value |
| `PRI` | Kernel scheduling priority representation |
| `CLS` | Scheduling class |
| `STAT` | Process state |

# 🗁 Understand Process vs Thread

A process is an execution environment with its own virtual address space and resources.

A thread is an execution unit within a process.

Threads in the same process generally share:

* Virtual address space.
* Heap memory.
* Global variables.
* Open file descriptors.
* Process-level resources.

Each thread has its own:

* Execution context.
* Stack.
* CPU register state.
* Thread identifier.

Example:

```text
Application Process
       |
       ├── Main Thread
       ├── Worker Thread 1
       ├── Worker Thread 2
       └── Worker Thread 3
```

Linux represents threads as schedulable tasks internally.

A multithreaded application can therefore contain multiple kernel-managed execution units associated with one process.

# 🗁 Understand Process Trees

Processes form a hierarchy through parent-child relationships.

The first userspace process in a typical Linux boot sequence is commonly `systemd`, which runs as PID `1`.

A simplified process tree:

```text
systemd (PID 1)
    |
    ├── system services
    |      |
    |      └── application workers
    |
    ├── login manager
    |      |
    |      └── user session
    |             |
    |             └── bash
    |                    |
    |                    └── application
    |
    └── background services
```

The exact tree depends on the Linux distribution, boot configuration, and running applications.

Inspect the process hierarchy:

```bash
pstree
```

Display process IDs:

```bash
pstree -p
```

If `pstree` is unavailable on Ubuntu:

```bash
sudo apt install psmisc
```

# 🗁 Understand the /proc Filesystem

Linux exposes process and kernel information through the virtual `/proc` filesystem.

It is not a conventional directory containing ordinary files stored on disk.

Each running process normally has a directory named after its PID.

Example:

```text
/proc/
    1/
    2/
    1000/
    2458/
    cpuinfo
    meminfo
    mounts
    uptime
```

Inspect a process:

```bash
ls /proc/2458
```

Important process information files include:

| Path | Information |
|---|---|
| `/proc/PID/status` | Process status and credentials |
| `/proc/PID/cmdline` | Command-line arguments |
| `/proc/PID/comm` | Process command name |
| `/proc/PID/exe` | Executable path |
| `/proc/PID/cwd` | Current working directory |
| `/proc/PID/fd/` | Open file descriptors |
| `/proc/PID/maps` | Memory mappings |
| `/proc/PID/stat` | Process statistics |
| `/proc/PID/environ` | Process environment |

Example:

```bash
cat /proc/2458/status
```

Inspect the command line:

```bash
tr '\0' ' ' < /proc/2458/cmdline
```

Inspect the executable:

```bash
readlink /proc/2458/exe
```

Some process information is restricted by permissions and kernel security settings.

# 🗁 Understand Process File Descriptors

A file descriptor is a small integer used by a process to reference an open file or another I/O resource.

The three standard file descriptors are:

| Descriptor | Name | Typical purpose |
|---|---|---|
| `0` | stdin | Standard input |
| `1` | stdout | Standard output |
| `2` | stderr | Standard error |

Inspect the open file descriptors of a process:

```bash
ls -l /proc/PID/fd/
```

For example:

```bash
sleep 300 &
PID=$!
ls -l /proc/$PID/fd/
```

The `$!` shell variable contains the PID of the most recently started background job.

File descriptors can reference:

* Regular files.
* Directories.
* Pipes.
* Sockets.
* Devices.
* Other kernel-managed resources.

# 🗁 Understand Environment Variables in Processes

Processes inherit environment variables from their parent when they are created.

For example:

```bash
export APP_ENV=development
sleep 300 &
```

The child process inherits `APP_ENV` at startup.

Inspect the environment of the current shell:

```bash
printenv
```

Inspect a running process's environment, if permitted:

```bash
tr '\0' '\n' < /proc/PID/environ
```

Environment variables are commonly used for:

* Application configuration.
* Runtime settings.
* Executable search paths.
* Database connection configuration.
* Development and production environments.

Changes to a parent shell's environment do not automatically update the environment of already-running child processes.

# 🗁 Understand Process Resource Usage

Processes consume system resources.

Important resource categories include:

* CPU time.
* Physical memory.
* Virtual memory.
* Open file descriptors.
* Network sockets.
* Storage I/O.
* Kernel-managed resources.

Inspect resource information:

```bash
ps -eo pid,ppid,%cpu,%mem,rss,vsz,stat,comm
```

Useful fields:

| Field | Meaning |
|---|---|
| `%CPU` | CPU usage percentage |
| `%MEM` | Percentage of physical memory |
| `RSS` | Resident memory size |
| `VSZ` | Virtual memory size |
| `STAT` | Process state |
| `PID` | Process identifier |
| `PPID` | Parent process identifier |

For continuous monitoring, tools such as `top` and `htop` provide interactive views of system activity.

# 🗁 Understand Foreground and Background Processes

A foreground process runs interactively in the current terminal session.

Example:

```bash
sleep 60
```

The shell waits for the command to finish before accepting another command.

A background process runs without occupying the shell's foreground job slot.

Example:

```bash
sleep 60 &
```

The shell returns control to the user while the process continues running.

Inspect shell jobs:

```bash
jobs
```

Bring a background job to the foreground:

```bash
fg
```

Send a foreground job to the background:

1. Press `Ctrl + Z` to suspend it.
2. Run:

```bash
bg
```

Background jobs started this way are still associated with the shell session. They are not automatically equivalent to independently managed system services.

# 🗁 Understand Process Lifecycle

A simplified process lifecycle:

```text
       Process Creation
              |
              v
          Runnable
              |
              v
           Running
          /   |    \
         /    |     \
        v     v      v
     Sleeping Stopped Waiting
        |       |      |
        v       v      |
     Runnable Runnable |
        |       |      |
        +-------+------+
                |
                v
            Terminated
                |
                v
          Exit Status
          Collected
```

The kernel controls process scheduling and state transitions.

A process may repeatedly move between runnable, running, and sleeping states before termination.

The diagram is conceptual: actual Linux state transitions and wait conditions are more detailed.

# 🗁 Understand Important Process-Related Commands

| Command | Purpose |
|---|---|
| `ps` | Display process information |
| `top` | Monitor processes interactively |
| `htop` | Enhanced interactive process monitor |
| `pstree` | Display process hierarchy |
| `pgrep` | Find processes by name or attributes |
| `pidof` | Find PIDs for a program |
| `kill` | Send a signal to a process |
| `pkill` | Send a signal to matching processes |
| `killall` | Signal processes by command name |
| `nice` | Start a process with a selected nice value |
| `renice` | Change a process's nice value |
| `jobs` | Display shell background jobs |
| `fg` | Bring a job to the foreground |
| `bg` | Resume a job in the background |

These commands are covered in greater detail in the following process-management documents.

# 🗁 Understand Process Monitoring Through /proc

Linux exposes live process information that can be inspected without installing a separate monitoring application.

Create a background process:

```bash
sleep 300 &
PID=$!
```

Inspect its status:

```bash
cat /proc/$PID/status
```

Inspect its command:

```bash
cat /proc/$PID/comm
```

Inspect its executable:

```bash
readlink /proc/$PID/exe
```

Inspect its working directory:

```bash
readlink /proc/$PID/cwd
```

Inspect its file descriptors:

```bash
ls -l /proc/$PID/fd
```

Terminate the test process:

```bash
kill "$PID"
```

This exercise demonstrates how Linux exposes process information through the proc filesystem.

# 🗁 Troubleshoot Common Process Problems

**A process is consuming excessive CPU**

Inspect:

```bash
ps -eo pid,ppid,%cpu,%mem,stat,comm --sort=-%cpu | head
```

Identify the process and investigate its workload.

Possible causes include:

* Infinite loops.
* Excessive computation.
* Uncontrolled background jobs.
* Application bugs.
* Unexpected workloads.

**A process is consuming excessive memory**

Inspect:

```bash
ps -eo pid,ppid,%mem,rss,vsz,comm --sort=-%mem | head
```

Investigate memory usage and application behavior.

Possible causes include:

* Memory leaks.
* Large in-memory datasets.
* Excessive caching.
* Unbounded queues.
* Unexpected application workload.

**A process becomes a zombie**

Inspect:

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
```

Find its parent PID:

```bash
ps -o pid,ppid,stat,comm -p ZOMBIE_PID
```

Replace `ZOMBIE_PID` with the actual zombie process ID.

Investigate the parent application's child-process handling. A zombie cannot be removed by sending it a termination signal because it has already exited.

**A process remains in uninterruptible sleep**

Inspect:

```bash
ps -eo pid,stat,wchan:32,comm
```

Investigate the underlying storage, network filesystem, device, or kernel operation.

**An application is unresponsive**

Identify its PID:

```bash
pgrep -a application-name
```

Inspect:

```bash
ps -p PID -o pid,ppid,stat,%cpu,%mem,etime,comm
```

Determine whether it is consuming CPU, waiting for I/O, or stopped before deciding how to manage it.

# 🗁 Practical Exercises

Create a process lab:

```bash
mkdir -p ~/process-lab
cd ~/process-lab
```

Start a background process:

```bash
sleep 300 &
```

Capture its PID:

```bash
PID=$!
echo "$PID"
```

Inspect it:

```bash
ps -p "$PID" -o pid,ppid,stat,etime,comm
```

Inspect its parent:

```bash
ps -o pid,ppid,comm -p "$PID"
```

Inspect its process status:

```bash
cat "/proc/$PID/status"
```

Inspect its command line:

```bash
tr '\0' ' ' < "/proc/$PID/cmdline"
echo
```

Inspect its file descriptors:

```bash
ls -l "/proc/$PID/fd/"
```

Inspect its process hierarchy:

```bash
pstree -sp "$PID"
```

Stop the process:

```bash
kill "$PID"
```

Verify termination:

```bash
ps -p "$PID"
```

Try a CPU-consuming process:

```bash
yes > /dev/null &
CPU_PID=$!
```

Inspect:

```bash
ps -p "$CPU_PID" -o pid,stat,%cpu,comm
```

Terminate:

```bash
kill "$CPU_PID"
```

Finally, inspect your current shell:

```bash
echo "Shell PID: $$"
echo "Parent PID: $PPID"

ps -p $$ -o pid,ppid,stat,comm
```

# 🗁 Knowledge Check

1. What is a Linux process?
2. What is the difference between a program and a process?
3. What does PID represent?
4. What is the difference between PID and PPID?
5. What are parent and child processes?
6. What are `fork()` and `exec()` used for?
7. What does the `R` process state represent?
8. What is the difference between interruptible and uninterruptible sleep?
9. What is a zombie process?
10. Why does a zombie process remain in the process table?
11. What is the purpose of virtual memory?
12. What is the difference between a process and a thread?
13. What is the purpose of `/proc`?
14. What are the three standard file descriptors?
15. What is the difference between foreground and background execution?
16. What is the purpose of CPU scheduling?
17. How can you inspect the memory usage of a process?
18. Why can a child process have environment variables different from its parent later in the parent's lifetime?

# 🗁 Key Takeaways

* A process is an executing instance of a program.
* Every process has a PID and normally has a parent identified by a PPID.
* Linux creates processes and manages their execution through kernel mechanisms.
* Processes transition through states such as running, sleeping, stopped, and zombie.
* A zombie has terminated but has not yet had its exit status collected by its parent.
* Linux provides process isolation through virtual memory and access-control mechanisms.
* The scheduler manages which runnable tasks receive CPU time.
* Threads are execution units that share many resources within a process.
* The `/proc` filesystem exposes process and kernel information.
* File descriptors represent open files and other I/O resources.
* Environment variables are inherited when processes are created.
* Commands such as `ps`, `top`, `pstree`, and `pgrep` help inspect and manage processes.

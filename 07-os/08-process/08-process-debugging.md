# Process Debugging

Process debugging is the systematic investigation of running or terminated processes to identify errors, abnormal behavior, crashes, performance problems, and resource-management issues.

Operating systems provide debugging interfaces and diagnostic tools that allow developers and administrators to inspect process execution, memory, system calls, threads, signals, and resource usage.

# 🗁 Debugging Fundamentals

### 🖆 What Is Process Debugging?

Process debugging is the process of examining application execution to determine why a process behaves unexpectedly.

Common debugging targets include:

* Application crashes.
* Segmentation faults.
* Memory corruption.
* Deadlocks.
* Race conditions.
* Infinite loops.
* Unresponsive processes.
* Unexpected process termination.
* Resource exhaustion.
* System-call failures.

### 🖆 Why Process Debugging Matters

Process debugging helps developers and administrators:

* Identify the root cause of application failures.
* Understand unexpected process behavior.
* Investigate memory-access errors.
* Detect synchronization problems.
* Analyze system-call interactions.
* Diagnose resource leaks.
* Investigate performance bottlenecks.
* Improve application reliability.

### 🖆 Process Debugging Workflow

```mermaid
flowchart TD
    A["Identify the Problem"] --> B["Collect Process Information"]
    B --> C["Reproduce the Failure"]
    C --> D["Attach Debugging Tools"]
    D --> E["Inspect Execution"]
    E --> F["Identify Root Cause"]
    F --> G["Apply Correction"]
    G --> H["Test and Verify"]
```

# 🗁 Debugging Process Information

### 🖆 Identify the Process

Find a process by name:

```bash
pgrep -a nginx
```

Display process information:

```bash
ps -p 1234 -f
```

Inspect its state and resource usage:

```bash
ps -p 1234 -o pid,ppid,stat,%cpu,%mem,comm
```

### 🖆 Inspect the Process Hierarchy

```bash
pstree -p 1234
```

The process hierarchy helps identify parent-child relationships and unexpected process creation.

### 🖆 Inspect Process Details

Linux exposes detailed process information through `/proc`.

```bash
ls /proc/1234
```

Inspect process status:

```bash
cat /proc/1234/status
```

Inspect command-line arguments:

```bash
tr '\0' ' ' < /proc/1234/cmdline
```

Inspect environment variables:

```bash
tr '\0' '\n' < /proc/1234/environ
```

Inspect memory mappings:

```bash
cat /proc/1234/maps
```

# 🗁 GDB Debugging

### 🖆 What Is GDB?

GDB (GNU Debugger) is a debugging tool used to inspect and control program execution.

It supports:

* Breakpoints.
* Step-by-step execution.
* Variable inspection.
* Stack-trace analysis.
* Thread inspection.
* Core-dump debugging.
* Running-process attachment.

Install GDB on Debian or Ubuntu:

```bash
sudo apt install gdb
```

### 🖆 Compile a Debuggable Program

Compile a C program with debugging symbols:

```bash
gcc -g -O0 main.c -o application
```

The `-g` option includes debugging information.

The `-O0` option disables compiler optimization, which can make debugging easier.

### 🖆 Start GDB

```bash
gdb ./application
```

Run the program:

```gdb
run
```

Set a breakpoint:

```gdb
break main
```

Continue execution:

```gdb
continue
```

Step through source code:

```gdb
next
```

Step into a function:

```gdb
step
```

Inspect a variable:

```gdb
print variable_name
```

Display the call stack:

```gdb
backtrace
```

Exit GDB:

```gdb
quit
```

### 🖆 Common GDB Commands

| Command | Purpose |
|---|---|
| `run` | Start the program |
| `break` | Set a breakpoint |
| `delete` | Delete breakpoints |
| `continue` | Resume execution |
| `next` | Execute the next source line |
| `step` | Step into a function |
| `finish` | Run until the current function returns |
| `print` | Display an expression |
| `display` | Automatically display an expression |
| `info locals` | Display local variables |
| `info registers` | Display CPU registers |
| `backtrace` | Display the call stack |
| `frame` | Select a stack frame |
| `info threads` | Display threads |
| `thread` | Select a thread |
| `quit` | Exit GDB |

### 🖆 Debugging a Running Process

Attach GDB to an existing process:

```bash
gdb -p 1234
```

After attaching, inspect the call stack:

```gdb
backtrace
```

Inspect threads:

```gdb
info threads
```

Detach without terminating the process:

```gdb
detach
```

# 🗁 System Call Debugging

### 🖆 What Is System Call Tracing?

System-call tracing records interactions between a process and the operating-system kernel.

It helps identify:

* Failed system calls.
* File-access problems.
* Permission errors.
* Unexpected system calls.
* Blocking operations.
* Network communication failures.
* Resource-management problems.

### 🖆 Using strace

`strace` traces system calls and signals on Linux.

Run a command under tracing:

```bash
strace ls -la
```

Save trace output:

```bash
strace -o trace.log ls -la
```

Attach to a running process:

```bash
strace -p 1234
```

Trace file-related operations:

```bash
strace -e trace=file ./application
```

Trace network-related operations:

```bash
strace -e trace=network ./application
```

Trace process-related operations:

```bash
strace -e trace=process ./application
```

Trace memory-management operations:

```bash
strace -e trace=memory ./application
```

### 🖆 Follow Child Processes

Trace a process and its descendants:

```bash
strace -f ./application
```

This is useful when an application creates child processes using `fork()`, `vfork()`, or related mechanisms.

### 🖆 Trace System Calls with Timestamps

```bash
strace -tt -T -p 1234
```

The options provide:

* `-tt`: Timestamp each system call.
* `-T`: Display time spent in each system call.

Long system-call durations can help identify blocking operations.

# 🗁 Memory Debugging

### 🖆 Common Memory Problems

Memory-related process failures include:

* Memory leaks.
* Invalid pointer access.
* Buffer overflows.
* Use-after-free errors.
* Double-free errors.
* Stack overflows.
* Heap corruption.
* Uninitialized memory access.

### 🖆 AddressSanitizer

AddressSanitizer is a compiler-based memory error detector.

Compile a C program:

```bash
gcc -g -O1 -fsanitize=address -fno-omit-frame-pointer main.c -o application
```

Run it:

```bash
./application
```

AddressSanitizer can detect errors such as:

* Heap buffer overflows.
* Stack buffer overflows.
* Use-after-free.
* Double-free.
* Some memory leaks, depending on platform support and configuration.

### 🖆 UndefinedBehaviorSanitizer

UndefinedBehaviorSanitizer detects several categories of undefined behavior in C and C++ programs.

Compile:

```bash
gcc -g -O1 -fsanitize=undefined main.c -o application
```

Run:

```bash
./application
```

It can help detect issues such as invalid shifts, signed integer overflow, and certain invalid pointer operations.

### 🖆 Valgrind

Valgrind provides dynamic analysis tools, including Memcheck.

Install:

```bash
sudo apt install valgrind
```

Run memory analysis:

```bash
valgrind --leak-check=full ./application
```

Show additional leak information:

```bash
valgrind --leak-check=full --show-leak-kinds=all ./application
```

Valgrind can detect:

* Invalid memory reads.
* Invalid memory writes.
* Uninitialized memory usage.
* Memory leaks.
* Invalid memory deallocation.

### 🖆 Inspect Process Memory

```bash
cat /proc/1234/status
```

Inspect selected memory fields:

```bash
grep -E 'VmSize|VmRSS|VmData|VmSwap' /proc/1234/status
```

Inspect mapped memory regions:

```bash
pmap -x 1234
```

# 🗁 Core Dump Debugging

### 🖆 What Is a Core Dump?

A core dump is a snapshot of a process's memory and execution state created when the process terminates abnormally or when a dump is explicitly requested.

Core dumps help developers investigate failures after the original process has exited.

They may contain:

* Process memory.
* Register values.
* Thread states.
* Stack information.
* Memory mappings.
* Other debugging metadata.

### 🖆 Enable Core Dumps

Inspect the current core-dump size limit:

```bash
ulimit -c
```

Allow core dumps for the current shell session:

```bash
ulimit -c unlimited
```

### 🖆 Generate a Core Dump

Run an application that crashes:

```bash
./application
```

The location and naming of the generated core file depend on system configuration.

### 🖆 Inspect Core Dump Configuration

```bash
cat /proc/sys/kernel/core_pattern
```

The value determines how Linux handles core-dump naming and, on configured systems, whether dumps are passed to a helper program.

### 🖆 Analyze a Core Dump with GDB

```bash
gdb ./application core
```

Display the backtrace:

```gdb
backtrace
```

Inspect the current frame:

```gdb
frame 0
```

Inspect variables:

```gdb
info locals
```

### 🖆 systemd-coredump

On Linux systems using systemd, `systemd-coredump` may collect and manage core dumps.

List recorded dumps:

```bash
coredumpctl list
```

Inspect a particular process dump:

```bash
coredumpctl info 1234
```

Open a dump in GDB:

```bash
coredumpctl debug 1234
```

# 🗁 Process Crash Debugging

### 🖆 Common Crash Signals

| Signal | Typical Cause |
|---|---|
| `SIGSEGV` | Invalid memory access |
| `SIGABRT` | Abnormal application termination |
| `SIGBUS` | Invalid or unsupported memory access |
| `SIGFPE` | Erroneous arithmetic operation |
| `SIGILL` | Illegal instruction |
| `SIGTRAP` | Debugging trap or breakpoint |

### 🖆 Investigate a Segmentation Fault

Start with the program's output and exit status:

```bash
./application
echo $?
```

Run it under GDB:

```bash
gdb ./application
```

Inside GDB:

```gdb
run
backtrace
frame 0
info locals
```

Inspect the source code around the failing instruction and identify the invalid memory operation.

### 🖆 Investigate Unexpected Termination

Check:

* Application logs.
* Exit status.
* Termination signal.
* Parent-process behavior.
* Operating-system logs.
* Out-of-memory events.
* Core dumps.

On Linux, inspect recent kernel messages:

```bash
dmesg -T | tail -n 50
```

Inspect system journal messages:

```bash
journalctl -k -n 100
```

# 🗁 Thread Debugging

### 🖆 Inspect Process Threads

List threads:

```bash
ps -T -p 1234
```

Inspect thread-specific information:

```bash
ls /proc/1234/task
```

### 🖆 Debug Threads with GDB

Attach to a running process:

```bash
gdb -p 1234
```

List threads:

```gdb
info threads
```

Select a thread:

```gdb
thread 2
```

Display the selected thread's stack:

```gdb
thread apply 2 backtrace
```

Display all thread backtraces:

```gdb
thread apply all backtrace
```

### 🖆 Deadlock Investigation

A deadlock occurs when threads or processes wait indefinitely for resources held by one another.

Useful investigation steps:

1. Identify blocked threads.
2. Collect stack traces.
3. Inspect lock acquisition paths.
4. Identify circular dependencies.
5. Examine synchronization logic.
6. Review lock ordering.
7. Reproduce the failure under debugging.

# 🗁 Process Performance Debugging

### 🖆 Identify CPU Bottlenecks

Inspect CPU usage:

```bash
top -p 1234
```

Collect CPU statistics:

```bash
pidstat -u -p 1234 1
```

Use Linux performance tools:

```bash
sudo perf stat -p 1234
```

### 🖆 Profile Application Execution

Record a performance profile:

```bash
sudo perf record -g -p 1234
```

Inspect the profile:

```bash
sudo perf report
```

Call-graph information can help identify functions consuming significant CPU time.

### 🖆 Investigate I/O Bottlenecks

Inspect process I/O statistics:

```bash
pidstat -d -p 1234 1
```

Trace file operations:

```bash
strace -e trace=file -p 1234
```

Inspect open files:

```bash
lsof -p 1234
```

### 🖆 Investigate Unresponsive Processes

An unresponsive process may be:

* Waiting for I/O.
* Blocked on a lock.
* Waiting for a child process.
* Stuck in an infinite loop.
* Consuming excessive CPU.
* Waiting for network activity.

Collect process state, resource usage, and thread backtraces before attempting to terminate it.

# 🗁 Linux Kernel-Level Debugging

### 🖆 Kernel Messages

Inspect kernel messages:

```bash
dmesg -T
```

Display recent messages:

```bash
dmesg -T | tail -n 100
```

Search for process-related errors:

```bash
dmesg -T | grep -iE 'killed process|segfault|oom'
```

### 🖆 Out-of-Memory Killer Investigation

Linux may invoke the Out-Of-Memory (OOM) killer when memory pressure becomes severe.

Inspect relevant kernel messages:

```bash
journalctl -k | grep -i oom
```

Look for messages mentioning:

* Out-of-memory conditions.
* Killed processes.
* Memory allocation failures.
* Memory pressure.

### 🖆 Kernel Tracepoints

Linux exposes tracing facilities through tracefs and related interfaces.

Inspect available trace events:

```bash
sudo find /sys/kernel/tracing/events -maxdepth 2 -type d
```

On systems where tracefs is mounted elsewhere, the available path may differ.

Tools such as `trace-cmd` and `bpftrace` can provide deeper kernel-level tracing.

# 🗁 Windows Process Debugging

### 🖆 Task Manager

Task Manager helps identify:

* Unresponsive applications.
* High CPU utilization.
* High memory consumption.
* Excessive disk activity.
* Application crashes.

Launch:

```powershell
taskmgr
```

### 🖆 PowerShell Process Inspection

List processes:

```powershell
Get-Process
```

Inspect a process:

```powershell
Get-Process -Id 1234 | Format-List *
```

Display processes sorted by memory consumption:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 ProcessName, Id, WorkingSet64
```

### 🖆 Windows Event Logs

Inspect recent application errors:

```powershell
Get-WinEvent -LogName Application -MaxEvents 50
```

Filter for error-level events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Application'
    Level = 2
} -MaxEvents 20
```

### 🖆 Windows Debugging Tools

Windows debugging tools include:

* WinDbg.
* Visual Studio Debugger.
* Process Monitor.
* Process Explorer.
* Windows Performance Recorder.
* Windows Performance Analyzer.

These tools support crash-dump analysis, thread inspection, system activity tracing, and performance investigations.

# 🗁 macOS Process Debugging

### 🖆 Activity Monitor

Open Activity Monitor:

```bash
open -a "Activity Monitor"
```

Use it to inspect resource usage and identify unresponsive applications.

### 🖆 Sample a Process

macOS provides the `sample` utility for collecting process stack samples.

```bash
sample 1234 10 -file process-sample.txt
```

This collects samples from the specified process over the requested interval.

### 🖆 Inspect Process System Calls

Use `dtruss` where supported and permitted:

```bash
sudo dtruss -p 1234
```

System Integrity Protection and other security controls may restrict tracing.

### 🖆 Inspect System Logs

Use the unified logging system:

```bash
log show --last 10m --style compact
```

Filter messages by process:

```bash
log show --last 10m --style compact --predicate 'process == "application"'
```

# 🗁 Debugging Best Practices

### 🖆 Investigation Strategy

* Reproduce the problem consistently.
* Collect logs before changing system state.
* Record process IDs and relevant timestamps.
* Inspect resource consumption.
* Use debugging symbols for native applications.
* Prefer targeted tracing over unnecessarily broad tracing.
* Analyze core dumps when available.
* Capture all thread backtraces for concurrency problems.
* Compare failing and successful executions.
* Verify fixes using repeatable tests.

### 🖆 Production Debugging

When debugging production processes:

* Minimize application disruption.
* Avoid unnecessary process restarts.
* Preserve diagnostic information.
* Use appropriate access permissions.
* Consider the performance overhead of tracing.
* Protect sensitive data in memory dumps and logs.
* Coordinate debugging with service availability requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: GDB Basics

1. Write a small C application.
2. Compile it with `-g`.
3. Start GDB.
4. Set a breakpoint at `main`.
5. Run the application.
6. Step through the source code.
7. Inspect local variables.
8. Examine the call stack.

### 🖆 Exercise: Memory Error Detection

1. Write a C program containing an invalid memory access.
2. Compile it with AddressSanitizer.
3. Execute the program.
4. Analyze the diagnostic report.
5. Correct the memory error.
6. Execute it again.

### 🖆 Exercise: System Call Tracing

1. Select a command-line application.
2. Run it under `strace`.
3. Save the trace to a file.
4. Identify file-related system calls.
5. Find failed system calls.
6. Investigate their error codes.

### 🖆 Exercise: Core Dump Analysis

1. Configure core dumps.
2. Create a test program that crashes.
3. Generate a core dump.
4. Open it using GDB.
5. Inspect the backtrace.
6. Identify the failing function.
7. Correct the program.

### 🖆 Exercise: Thread Debugging

1. Create a multithreaded application.
2. Start it under GDB.
3. Inspect its threads.
4. Display all thread backtraces.
5. Investigate thread synchronization.
6. Identify and correct any deadlock.

### 🖆 Exercise: Process Performance Investigation

1. Start a CPU-intensive application.
2. Measure its CPU utilization.
3. Collect a `perf` profile.
4. Inspect the performance report.
5. Identify expensive functions.
6. Optimize the application.
7. Compare the results.

# 🗁 Key Takeaways

* Process debugging identifies execution errors and abnormal behavior.
* GDB provides interactive debugging for native applications.
* `strace` reveals system calls and signal activity.
* AddressSanitizer and Valgrind help detect memory errors.
* Core dumps preserve process state for post-mortem analysis.
* Thread backtraces help investigate deadlocks and synchronization problems.
* `perf` supports performance profiling and CPU analysis.
* Linux provides process and kernel diagnostics through `/proc`, `dmesg`, and `journalctl`.
* Windows and macOS provide platform-specific debugging and diagnostic tools.
* A structured debugging workflow improves root-cause analysis and application reliability.

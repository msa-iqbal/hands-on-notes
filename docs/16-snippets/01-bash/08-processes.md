# Bash Processes

A process is an instance of a running program. In Linux, every process has a unique Process ID (PID), and the operating system manages its execution, resources, permissions, and lifecycle.

Bash provides several mechanisms for creating, monitoring, controlling, and terminating processes. Understanding process management is essential for shell scripting, automation, system administration, background jobs, and troubleshooting.

This document covers process fundamentals, foreground and background execution, job control, signals, process substitution, command execution, and practical process-management scripts.

# 🗁 Understanding Processes

A process is a running instance of a program.

Examples of processes include:

* A running Bash shell.
* A web server.
* A database server.
* A text editor.
* A scheduled backup script.
* A command-line utility.

Each process has a unique Process ID.

Display the current shell's process ID:

```bash
echo "$$"
```

Display the parent process ID:

```bash
echo "$PPID"
```

Display the process ID of the most recent background command:

```bash
echo "$!"
```

Common process-related identifiers:

| Identifier | Description |
|---|---|
| PID | Process ID |
| PPID | Parent Process ID |
| PGID | Process Group ID |
| SID | Session ID |
| UID | User ID associated with the process |

A process may create child processes. The process that creates another process is its parent.

# 🗁 Process Hierarchy

Linux organizes processes into a parent-child relationship.

For example:

```text
systemd (PID 1)
└── sshd
    └── bash
        ├── python
        └── grep
```

Inspect the process hierarchy:

```bash
pstree
```

Display process hierarchy with process IDs:

```bash
pstree -p
```

Display processes in tree format:

```bash
ps -ef --forest
```

The first userspace process is commonly `systemd` on modern Linux distributions, although other initialization systems can be used.

# 🗁 Viewing Running Processes

Use `ps` to display process information.

Display processes associated with the current terminal:

```bash
ps
```

Display all processes:

```bash
ps -e
```

Display detailed information:

```bash
ps -ef
```

Display processes in BSD-style format:

```bash
ps aux
```

Display a process tree:

```bash
ps -ef --forest
```

Display processes belonging to a specific user:

```bash
ps -u "$USER"
```

Display a specific process:

```bash
ps -p 1234 -f
```

Common `ps` options:

| Option | Description |
|---|---|
| `-e` | Select all processes |
| `-f` | Display full-format listing |
| `-u` | Select processes by effective user |
| `-p` | Select processes by PID |
| `-o` | Customize displayed columns |
| `-H` | Display process hierarchy |
| `aux` | BSD-style listing of processes |

Display selected process information:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,comm
```

Display processes sorted by CPU usage:

```bash
ps -eo pid,comm,%cpu --sort=-%cpu
```

Display processes sorted by memory usage:

```bash
ps -eo pid,comm,%mem --sort=-%mem
```

# 🗁 Understanding Process States

Linux processes can exist in different states.

Common process states:

| State | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep, commonly waiting for I/O |
| `T` | Stopped by a job-control signal |
| `t` | Stopped during tracing |
| `Z` | Zombie process |
| `I` | Idle kernel thread |

Display process states:

```bash
ps -eo pid,stat,comm
```

A process state may include additional modifiers.

For example:

```text
PID   STAT  COMMAND
1201  S     bash
1202  R     python
1203  T     sleep
1204  Z     worker
```

A zombie process is a process that has terminated but whose parent has not yet collected its exit status.

# 🗁 Foreground Processes

A foreground process runs attached to the current terminal session.

Example:

```bash
sleep 10
```

The shell waits until the command finishes before accepting another command.

Run a script in the foreground:

```bash
./backup.sh
```

The foreground process normally receives terminal input and can display output directly.

Press `Ctrl+C` to send an interrupt signal to the foreground process group in a typical interactive terminal.

# 🗁 Background Processes

A background process runs without blocking the shell's prompt.

Append `&` to a command:

```bash
sleep 60 &
```

The shell immediately returns control to the user.

Start a script in the background:

```bash
./backup.sh &
```

Run multiple background commands:

```bash
sleep 30 &
sleep 60 &
sleep 90 &
```

Display the most recent background process ID:

```bash
echo "$!"
```

The shell may display a job number and PID:

```text
[1] 2458
```

Here:

* `1` is the shell job number.
* `2458` is the process ID.

# 🗁 Managing Shell Jobs

Bash provides built-in commands for managing jobs started from the current interactive shell.

List active jobs:

```bash
jobs
```

Display process IDs:

```bash
jobs -l
```

Display running jobs:

```bash
jobs -r
```

Display stopped jobs:

```bash
jobs -s
```

Example:

```bash
sleep 100 &
sleep 200 &
jobs
```

Possible output:

```text
[1]-  Running    sleep 100 &
[2]+  Running    sleep 200 &
```

Job references:

| Reference | Meaning |
|---|---|
| `%1` | Job number 1 |
| `%2` | Job number 2 |
| `%+` | Current job |
| `%-` | Previous job |
| `%string` | Job whose command begins with the specified string |

# 🗁 Bringing Background Jobs to the Foreground

Use `fg` to bring a background job into the foreground.

Bring the current job forward:

```bash
fg
```

Bring a specific job forward:

```bash
fg %1
```

The shell resumes the job and attaches it to the terminal.

# 🗁 Sending Jobs to the Background

Use `bg` to resume a stopped job in the background.

First, start a foreground process:

```bash
sleep 300
```

Press `Ctrl+Z` to suspend it.

Resume it in the background:

```bash
bg
```

Resume a specific job:

```bash
bg %1
```

The job continues executing without occupying the foreground terminal.

# 🗁 Suspending Processes

Press `Ctrl+Z` in an interactive terminal to send the `SIGTSTP` signal to the foreground process group.

Example:

```bash
sleep 300
```

Press:

```text
Ctrl+Z
```

The shell reports that the job has been stopped.

Inspect stopped jobs:

```bash
jobs
```

Resume the job in the foreground:

```bash
fg
```

Resume it in the background:

```bash
bg
```

Suspending a process is different from terminating it.

# 🗁 Waiting for Processes

Use `wait` to wait for background processes to finish.

Start a background task:

```bash
sleep 5 &
```

Wait for all background jobs:

```bash
wait
```

Wait for a specific process:

```bash
sleep 10 &
pid=$!

wait "$pid"

echo "Process completed"
```

Capture the exit status:

```bash
sleep 2 &
pid=$!

if wait "$pid"; then
    echo "Task completed successfully"
else
    echo "Task failed"
fi
```

Wait for multiple processes:

```bash
sleep 3 &
pid1=$!

sleep 5 &
pid2=$!

wait "$pid1"
status1=$?

wait "$pid2"
status2=$?

printf 'Task 1 status: %s\n' "$status1"
printf 'Task 2 status: %s\n' "$status2"
```

`wait` is a Bash built-in that can wait for child processes started by the current shell.

# 🗁 Running Commands Asynchronously

The `&` operator starts a command asynchronously.

Example:

```bash
command1 &
command2 &
command3 &
```

All three commands can execute concurrently.

Run independent tasks concurrently and wait for completion:

```bash
#!/usr/bin/env bash

set -euo pipefail

task1 &
pid1=$!

task2 &
pid2=$!

wait "$pid1"
wait "$pid2"

echo "All tasks completed"
```

For more controlled error handling, capture each task's exit status separately:

```bash
#!/usr/bin/env bash

task1 &
pid1=$!

task2 &
pid2=$!

status1=0
status2=0

wait "$pid1" || status1=$?
wait "$pid2" || status2=$?

if [[ "$status1" -eq 0 && "$status2" -eq 0 ]]; then
    echo "All tasks completed successfully"
else
    echo "At least one task failed" >&2
    exit 1
fi
```

# 🗁 Understanding Signals

A signal is a software notification sent to a process to request or indicate an event.

Signals are commonly used to interrupt, terminate, suspend, or control processes.

List available signals:

```bash
kill -l
```

Common signals:

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Hangup; often used to request configuration reload |
| `SIGINT` | 2 | Interrupt from terminal |
| `SIGQUIT` | 3 | Quit and potentially generate a core dump |
| `SIGKILL` | 9 | Forcefully terminate a process |
| `SIGTERM` | 15 | Request process termination |
| `SIGSTOP` | 19 on common Linux architectures | Stop a process |
| `SIGCONT` | 18 on common Linux architectures | Resume a stopped process |
| `SIGTSTP` | 20 on common Linux architectures | Terminal stop request |
| `SIGUSR1` | Platform-dependent | User-defined signal |
| `SIGUSR2` | Platform-dependent | User-defined signal |
| `SIGCHLD` | Platform-dependent | Child process state changed |

Signal numbers can vary across operating systems and architectures. Prefer signal names when portability matters.

# 🗁 Sending Signals with kill

Use `kill` to send a signal to a process.

Send the default termination signal:

```bash
kill 1234
```

Explicitly send `SIGTERM`:

```bash
kill -TERM 1234
```

Send `SIGINT`:

```bash
kill -INT 1234
```

Forcefully terminate a process:

```bash
kill -KILL 1234
```

Stop a process:

```bash
kill -STOP 1234
```

Resume a stopped process:

```bash
kill -CONT 1234
```

Send a signal using its number:

```bash
kill -9 1234
```

`SIGTERM` should generally be preferred because it allows a process to perform cleanup before exiting.

`SIGKILL` cannot be caught, blocked, or ignored by the target process.

# 🗁 Finding Processes by Name

Use `pgrep` to search for processes by name or pattern.

Find a process:

```bash
pgrep nginx
```

Display process IDs and names:

```bash
pgrep -a nginx
```

Search for processes owned by the current user:

```bash
pgrep -u "$USER" bash
```

Match the complete process name:

```bash
pgrep -x nginx
```

Use `pkill` to send a signal to matching processes:

```bash
pkill -TERM nginx
```

Terminate processes matching a full process name:

```bash
pkill -x nginx
```

Send a signal to processes belonging to a user:

```bash
pkill -u iqbal process-name
```

Check the matching processes before using `pkill` to avoid terminating unintended processes.

# 🗁 Using killall

`killall` sends signals to processes by name.

Terminate processes named `sleep`:

```bash
killall sleep
```

Send a specific signal:

```bash
killall -TERM nginx
```

Force termination:

```bash
killall -KILL process-name
```

On Linux, `killall` generally matches process names. Its behavior and available options can differ between operating systems.

# 🗁 Monitoring Processes with top

`top` provides a real-time view of system processes.

Start the monitor:

```bash
top
```

Display processes for a specific user:

```bash
top -u "$USER"
```

Display a specific process:

```bash
top -p 1234
```

Common interactive keys:

| Key | Action |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `T` | Sort by running time |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `1` | Toggle individual CPU information |
| `h` | Display help |

Use batch mode to capture process information:

```bash
top -b -n 1
```

Save a snapshot:

```bash
top -b -n 1 > process-report.txt
```

# 🗁 Monitoring Processes with htop

`htop` is an interactive process viewer with a more user-friendly interface.

Start it:

```bash
htop
```

Install it on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install htop
```

Features include:

* Interactive process selection.
* CPU and memory monitoring.
* Process tree visualization.
* Process termination.
* Process priority adjustment.
* Filtering and searching.

`htop` is an optional utility and may not be installed by default.

# 🗁 Checking Process Information Through /proc

Linux exposes process and kernel information through the virtual `/proc` filesystem.

Each process typically has a directory named after its PID.

Inspect the current shell process:

```bash
ls "/proc/$$"
```

Read process status information:

```bash
cat "/proc/$$/status"
```

Read the command line:

```bash
tr '\0' ' ' < "/proc/$$/cmdline"
```

Read the executable path:

```bash
readlink "/proc/$$/exe"
```

Read the working directory:

```bash
readlink "/proc/$$/cwd"
```

Inspect open file descriptors:

```bash
ls -l "/proc/$$/fd"
```

The `/proc` filesystem is virtual. Its contents are generated by the Linux kernel rather than stored as ordinary files on disk.

# 🗁 Understanding Process Priority

Linux uses scheduling priorities to determine how CPU time is allocated.

The `nice` value influences the scheduling priority of ordinary processes.

Common nice values range from:

* `-20`: Higher scheduling priority.
* `0`: Default nice value.
* `19`: Lower scheduling priority.

Run a command with a lower scheduling priority:

```bash
nice -n 10 ./background-task.sh
```

Run a command with a higher scheduling priority, where permitted:

```bash
sudo nice -n -10 ./important-task.sh
```

Inspect process priority:

```bash
ps -o pid,ni,pri,comm -p 1234
```

Change the nice value of a running process:

```bash
renice 10 -p 1234
```

Increase scheduling priority:

```bash
sudo renice -10 -p 1234
```

Ordinary users can generally increase the nice value of their own processes but need appropriate privileges to decrease it.

# 🗁 Running Long-Running Processes with nohup

`nohup` runs a command with hangup-signal immunity.

It is useful when a command should continue running after the terminal session closes.

Example:

```bash
nohup ./backup.sh &
```

By default, output is written to `nohup.out` when terminal output cannot be used.

Specify an output file:

```bash
nohup ./backup.sh > backup.log 2>&1 &
```

Capture the process ID:

```bash
nohup ./backup.sh > backup.log 2>&1 &
pid=$!

echo "Backup PID: $pid"
```

Check whether the process is running:

```bash
ps -p "$pid"
```

`nohup` does not provide full process supervision. For production services, a service manager such as `systemd` is generally more appropriate.

# 🗁 Running Commands with disown

`disown` is a Bash built-in used to remove jobs from the shell's job table or prevent them from receiving a hangup signal when the shell exits.

Start a background command:

```bash
./long-task.sh &
```

Remove the most recent job from the job table:

```bash
disown
```

Disown a specific job:

```bash
disown %1
```

Prevent a job from receiving `SIGHUP` when the shell exits:

```bash
disown -h %1
```

Start a command, then disown it:

```bash
./long-task.sh > task.log 2>&1 &
disown
```

The command continues independently of the shell's job table. Redirecting output is important because the process should not depend on a terminal that is closing.

# 🗁 Understanding Subshells

A subshell is a child shell process created to execute commands in a separate shell environment.

Use parentheses to execute commands in a subshell:

```bash
(
    cd /tmp
    echo "Current directory: $PWD"
)
```

The parent shell's working directory remains unchanged.

Compare with the current shell:

```bash
cd /tmp

echo "$PWD"
```

A subshell inherits much of its parent's environment but changes to shell variables and working directory generally do not affect the parent.

Check the current shell PID:

```bash
echo "$$"
```

Check the subshell PID:

```bash
(
    echo "Shell PID: $$"
    echo "BASHPID: $BASHPID"
)
```

In Bash, `$$` refers to the PID of the original shell, even inside a subshell. `BASHPID` identifies the current Bash process.

# 🗁 Running Commands in Command Substitution

Command substitution captures the standard output of a command.

Use the modern syntax:

```bash
current_date=$(date)
echo "$current_date"
```

Another example:

```bash
file_count=$(find . -maxdepth 1 -type f | wc -l)

echo "Files: $file_count"
```

Command substitution removes trailing newline characters from the captured output.

Avoid the older backtick syntax when possible:

```bash
current_date=`date`
```

Prefer:

```bash
current_date=$(date)
```

The modern syntax is easier to read and supports nesting more clearly.

# 🗁 Process Substitution

Process substitution allows the output or input of a command to be used like a filename.

Output process substitution:

```bash
diff <(sort file1.txt) <(sort file2.txt)
```

The shell provides temporary path-like references to the command outputs.

Input process substitution:

```bash
while IFS= read -r line; do
    echo "$line"
done < <(find . -type f)
```

Compare command outputs:

```bash
diff <(ps -ef | sort) <(ps -ef | sort -r)
```

Process substitution is particularly useful when commands expect filenames but the data comes from another command.

# 🗁 Understanding Command Execution

Bash executes external commands by searching directories listed in the `PATH` environment variable.

Display the search path:

```bash
echo "$PATH"
```

Find the location of a command:

```bash
command -v python
```

Display the executable path:

```bash
which bash
```

Inspect command type:

```bash
type cd
type ls
type grep
```

Bash can execute:

* Shell built-ins.
* Functions.
* External executable programs.
* Aliases in interactive contexts.

Display all available definitions for a command:

```bash
type -a python
```

# 🗁 Understanding Command Exit Status

Every command returns an exit status.

Conventionally:

* `0` indicates success.
* A nonzero value indicates failure or a specific condition.

Display the exit status of the previous command:

```bash
echo "$?"
```

Example:

```bash
mkdir test-directory

echo "$?"
```

Use exit status in conditions:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors found"
else
    echo "No errors found"
fi
```

Use `&&` to execute the next command only when the previous command succeeds:

```bash
mkdir project && cd project
```

Use `||` to execute the next command when the previous command fails:

```bash
mkdir project || echo "Directory creation failed"
```

# 🗁 Managing Multiple Processes in Bash

Bash can start multiple independent tasks and wait for their completion.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Starting tasks..."

task1 &
pid1=$!

task2 &
pid2=$!

task3 &
pid3=$!

wait "$pid1"
wait "$pid2"
wait "$pid3"

echo "All tasks completed."
```

This pattern is useful when tasks are independent and can execute concurrently.

For larger workloads, consider limiting concurrency instead of starting an unlimited number of background processes.

# 🗁 Limiting Background Process Concurrency

The following example processes a collection of files while limiting the number of simultaneous background jobs.

```bash
#!/usr/bin/env bash

set -euo pipefail

max_jobs=3

process_file() {
    local file="$1"

    printf 'Processing: %s\n' "$file"

    sleep 2

    printf 'Completed: %s\n' "$file"
}

for file in ./*.txt; do
    [[ -f "$file" ]] || continue

    process_file "$file" &

    while (( $(jobs -rp | wc -l) >= max_jobs )); do
        wait -n
    done
done

wait

echo "All files processed."
```

The script:

* Processes matching text files.
* Starts background jobs.
* Limits concurrent jobs to three.
* Waits for available capacity.
* Waits for remaining jobs before exiting.

`wait -n` waits for at least one eligible child process to finish. It is available in Bash 4.3 and later.

For scripts where every individual task's failure must be reported, track child PIDs and collect their exit statuses explicitly.

# 🗁 Handling Signals with trap

The `trap` command allows a Bash script to execute commands when it receives specified signals or shell events.

Basic syntax:

```bash
trap 'COMMANDS' SIGNAL
```

Handle an interrupt:

```bash
#!/usr/bin/env bash

trap 'echo "Interrupt received"; exit 1' INT

while true; do
    echo "Running..."
    sleep 1
done
```

Handle termination:

```bash
#!/usr/bin/env bash

cleanup() {
    echo "Cleaning up resources..."
}

trap cleanup EXIT
trap 'exit 143' TERM

while true; do
    sleep 1
done
```

Handle multiple signals:

```bash
trap 'echo "Signal received"; exit 1' INT TERM
```

Remove a trap:

```bash
trap - INT
```

Display configured traps:

```bash
trap -p
```

`SIGKILL` and `SIGSTOP` cannot be caught or handled using `trap`.

# 🗁 Practical Example: Background Backup Process

This script runs a backup operation in the background and waits for completion.

```bash
#!/usr/bin/env bash

set -euo pipefail

source_dir="${1:-}"
backup_dir="${2:-./backups}"

if [[ -z "$source_dir" || ! -d "$source_dir" ]]; then
    echo "Usage: $0 <source-directory> [backup-directory]" >&2
    exit 1
fi

mkdir -p -- "$backup_dir"

timestamp=$(date +%Y%m%d_%H%M%S)
archive="$backup_dir/backup_$timestamp.tar.gz"

tar -czf "$archive" -C "$(dirname -- "$source_dir")" \
    "$(basename -- "$source_dir")" &

backup_pid=$!

echo "Backup started with PID: $backup_pid"

if wait "$backup_pid"; then
    echo "Backup completed successfully: $archive"
else
    echo "Backup failed." >&2
    exit 1
fi
```

The script:

* Validates the source directory.
* Creates the backup directory.
* Generates a timestamped archive name.
* Starts the backup in the background.
* Captures the process ID.
* Waits for completion.
* Checks the exit status.

# 🗁 Practical Example: Process Monitoring Script

This script checks whether a process is running.

```bash
#!/usr/bin/env bash

set -euo pipefail

process_name="${1:-}"

if [[ -z "$process_name" ]]; then
    echo "Usage: $0 <process-name>" >&2
    exit 1
fi

if pgrep -x "$process_name" > /dev/null; then
    echo "$process_name is running."
else
    echo "$process_name is not running."
fi
```

Usage:

```bash
./check-process.sh nginx
```

For applications where multiple instances are expected, the script reports whether at least one matching process exists.

# 🗁 Practical Example: Graceful Process Termination

This script attempts to terminate a process gracefully before using a forceful signal.

```bash
#!/usr/bin/env bash

set -euo pipefail

pid="${1:-}"
timeout_seconds=10

if [[ ! "$pid" =~ ^[1-9][0-9]*$ ]]; then
    echo "Usage: $0 <PID>" >&2
    exit 1
fi

if ! kill -0 "$pid" 2>/dev/null; then
    echo "Process does not exist or cannot be accessed."
    exit 1
fi

echo "Sending SIGTERM to process $pid"

kill -TERM "$pid"

for ((i = 0; i < timeout_seconds; i++)); do
    if ! kill -0 "$pid" 2>/dev/null; then
        echo "Process terminated gracefully."
        exit 0
    fi

    sleep 1
done

echo "Process did not terminate in time."

echo "Sending SIGKILL..."
kill -KILL "$pid"

echo "Termination signal sent."
```

`kill -0` checks whether a process exists and whether the caller has permission to signal it. It does not send a termination signal.

A PID can be reused after a process exits. For robust long-running process management, use a service manager or a mechanism that tracks process identity rather than relying only on a saved PID.

# 🗁 Practical Example: Run a Command and Capture Its Output

This script runs a command, saves its output, and records its exit status.

```bash
#!/usr/bin/env bash

set -u

output_file="command-output.log"
error_file="command-errors.log"

if command_to_run > "$output_file" 2> "$error_file"; then
    echo "Command completed successfully."
else
    status=$?

    echo "Command failed with exit code: $status" >&2
    exit "$status"
fi
```

Replace `command_to_run` with the actual command.

# 🗁 Practical Example: Run Tasks in Parallel

The following script executes three independent tasks concurrently and reports individual results.

```bash
#!/usr/bin/env bash

set -u

task_one() {
    echo "Task one started"
    sleep 2
    echo "Task one completed"
}

task_two() {
    echo "Task two started"
    sleep 3
    echo "Task two completed"
}

task_three() {
    echo "Task three started"
    sleep 1
    echo "Task three completed"
}

task_one &
pid1=$!

task_two &
pid2=$!

task_three &
pid3=$!

status1=0
status2=0
status3=0

wait "$pid1" || status1=$?
wait "$pid2" || status2=$?
wait "$pid3" || status3=$?

printf 'Task one exit status: %s\n' "$status1"
printf 'Task two exit status: %s\n' "$status2"
printf 'Task three exit status: %s\n' "$status3"

if (( status1 != 0 || status2 != 0 || status3 != 0 )); then
    echo "One or more tasks failed." >&2
    exit 1
fi

echo "All tasks completed successfully."
```

This pattern is useful for independent deployment steps, data processing, and automation tasks.

# 🗁 Common Process Management Mistakes

**Using `kill -9` as the first option**

Prefer graceful termination:

```bash
kill -TERM "$pid"
```

Use `SIGKILL` only when the process does not terminate normally and forceful termination is appropriate.

**Forgetting to wait for background processes**

Background tasks may still be running when the parent script exits.

Use:

```bash
command &
pid=$!

wait "$pid"
```

**Assuming `$!` always identifies the intended process**

`$!` identifies the PID of the most recently started asynchronous job. Capture it immediately after launching the relevant background command.

**Confusing job numbers with process IDs**

A job number belongs to the current shell's job table. A PID identifies a system process.

```bash
jobs
ps -p 1234
```

**Using jobs from a different shell**

The `jobs`, `fg`, `bg`, and `disown` commands manage jobs known to the current shell. They cannot directly manage another shell's job table.

**Ignoring background command output**

Redirect output when running long-running tasks:

```bash
./script.sh > script.log 2>&1 &
```

**Assuming nohup creates a permanent service**

`nohup` only changes how a command handles hangup signals. It does not provide automatic restart, health checks, dependency management, or reliable service supervision.

**Terminating processes by an overly broad name**

Commands such as `pkill` and `killall` may match multiple processes. Inspect matching processes before sending signals.

**Ignoring process exit statuses**

Capture and inspect the result of `wait` to detect background task failures.

**Starting unlimited background jobs**

Uncontrolled concurrency can exhaust CPU, memory, file descriptors, or disk I/O resources. Use a concurrency limit for large workloads.

# 🗁 Best Practices

* Capture background process IDs immediately using `$!`.
* Use `wait` to synchronize background tasks.
* Check exit statuses when task success matters.
* Prefer `SIGTERM` over `SIGKILL` for graceful shutdown.
* Use `trap` to clean up temporary resources.
* Redirect output and error streams for long-running tasks.
* Use `ps`, `pgrep`, and `top` to inspect running processes.
* Use `nice` and `renice` carefully when adjusting scheduling priority.
* Use `nohup` for simple terminal-independent execution.
* Use `systemd` or another process supervisor for production services.
* Avoid terminating processes based only on an unverified name.
* Limit the number of concurrent background tasks.
* Do not assume that a process ID remains associated with the same process forever.
* Use `set -o pipefail` when pipeline failures must be detected.
* Prefer Bash job-control commands for interactive job management.
* Test signal handling and cleanup logic before deploying automation scripts.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Current shell PID | `echo "$$"` |
| Parent process PID | `echo "$PPID"` |
| Last background PID | `echo "$!"` |
| Display processes | `ps -ef` |
| Display process tree | `pstree -p` |
| Display process by PID | `ps -p 1234 -f` |
| Find process | `pgrep nginx` |
| Find process with command | `pgrep -a nginx` |
| Monitor processes | `top` |
| Interactive process monitor | `htop` |
| Start background process | `command &` |
| List jobs | `jobs` |
| List jobs with PIDs | `jobs -l` |
| Bring job to foreground | `fg %1` |
| Resume job in background | `bg %1` |
| Suspend foreground job | `Ctrl+Z` |
| Interrupt foreground job | `Ctrl+C` |
| Wait for all jobs | `wait` |
| Wait for specific process | `wait "$pid"` |
| Send termination signal | `kill -TERM "$pid"` |
| Force termination | `kill -KILL "$pid"` |
| Check process existence | `kill -0 "$pid"` |
| Send signal by name | `pkill -TERM nginx` |
| Terminate processes by name | `killall nginx` |
| Run with lower priority | `nice -n 10 command` |
| Change process priority | `renice 10 -p 1234` |
| Ignore hangup signal | `nohup command &` |
| Detach shell job | `disown %1` |
| View process information | `cat /proc/PID/status` |
| Display available signals | `kill -l` |
| Configure signal handler | `trap 'cleanup' EXIT` |
| Execute in subshell | `( commands )` |
| Capture command output | `result=$(command)` |
| Process substitution | `diff <(cmd1) <(cmd2)` |

# 🗁 Related Topics

* [Bash Variables](./01-variables.md)
* [Bash Conditions](./02-conditions.md)
* [Bash Loops](./03-loops.md)
* [Bash Functions](./04-functions.md)
* [Bash Arrays](./05-arrays.md)
* [Bash Files and Directories](./06-files-and-directories.md)
* [Bash Text Processing](./07-text-processing.md)
* [Bash Networking](./09-networking.md)

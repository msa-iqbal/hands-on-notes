# Linux Shell Job Control

Job control is a feature of Linux shells that allows users to manage multiple processes and commands within a single terminal session.

It provides the ability to:

* Run commands in the foreground.
* Run commands in the background.
* Suspend running jobs.
* Resume suspended jobs.
* Move jobs between foreground and background execution.
* Monitor and terminate jobs.

Job control is especially useful when working with long-running commands, development servers, scripts, builds, and system administration tasks.

# 🗁 Understand Processes and Jobs

A **process** is an instance of a running program managed by the operating system.

A **job** is a command or pipeline managed by a shell's job-control mechanism.

A job may contain one or multiple processes.

For example:

```bash
sleep 300
```

This starts one process and creates one shell job.

A pipeline can contain multiple processes but still be managed as one job:

```bash
cat access.log | grep "ERROR" | sort
```

The shell tracks jobs using job numbers, process groups, and process identifiers.

# 🗁 Understand Foreground Jobs

A foreground job runs interactively and receives input from the terminal.

Example:

```bash
sleep 300
```

The shell waits for the command to finish or change state before presenting another prompt.

You can interrupt a foreground job using:

* `Ctrl + C` to send `SIGINT`.
* `Ctrl + Z` to send `SIGTSTP`.

A foreground job normally belongs to the terminal's foreground process group.

# 🗁 Understand Background Jobs

A background job runs without occupying the shell's foreground interaction.

Use `&` at the end of a command:

```bash
sleep 300 &
```

The shell starts the command in the background and normally returns a prompt immediately.

Example output:

```text
[1] 2450
```

The output contains:

* `1`: Shell job number.
* `2450`: Process ID of the job's initial process.

Run multiple background jobs:

```bash
sleep 300 &
sleep 400 &
sleep 500 &
```

The shell assigns separate job numbers.

Background jobs are useful for tasks that do not require continuous terminal interaction.

# 🗁 List Current Jobs

Use the `jobs` command to display jobs managed by the current shell.

```bash
jobs
```

Example:

```text
[1]-  Running    sleep 300 &
[2]+  Running    sleep 400 &
[3]   Stopped    sleep 500
```

Common job states include:

| State | Meaning |
|---|---|
| Running | Job is executing |
| Stopped | Job has been suspended |
| Done | Job has completed |
| Terminated | Job has ended due to a signal or failure |

Display process IDs:

```bash
jobs -l
```

Example:

```text
[1]- 2450 Running    sleep 300 &
[2]+ 2451 Running    sleep 400 &
```

Display only process-group IDs:

```bash
jobs -p
```

Display only running jobs:

```bash
jobs -r
```

Display only stopped jobs:

```bash
jobs -s
```

Job information is maintained by the shell. It is not a system-wide process listing.

# 🗁 Understand Job Identifiers

The shell assigns each job a job specification.

Common forms include:

| Job Identifier | Meaning |
|---|---|
| `%1` | Job number 1 |
| `%2` | Job number 2 |
| `%+` | Current job |
| `%%` | Current job |
| `%-` | Previous job |
| `%string` | Job whose command begins with the specified string |
| `%?string` | Job whose command contains the specified string |

Example:

```bash
sleep 300 &
sleep 400 &
```

List jobs:

```bash
jobs
```

Refer to the first job:

```bash
kill %1
```

Refer to the current job:

```bash
kill %%
```

The current and previous job designations are useful when switching between multiple suspended or background jobs.

# 🗁 Understand the Current and Previous Jobs

Shell job control maintains special references to jobs.

* The **current job** is generally the most recently stopped or backgrounded job.
* The **previous job** is generally the job immediately preceding the current job.

Inspect them:

```bash
jobs
```

Example:

```text
[1]-  Stopped    nano notes.txt
[2]+  Stopped    vim config.txt
```

Here, job 2 is the current job and job 1 is the previous job.

These references can change as jobs start, stop, and finish.

# 🗁 Suspend a Foreground Job

Press `Ctrl + Z` while a foreground job is running.

Example:

```bash
sleep 300
```

Press:

```text
Ctrl + Z
```

The shell normally reports:

```text
[1]+  Stopped    sleep 300
```

The terminal driver sends `SIGTSTP` to the foreground process group.

The process is suspended rather than terminated.

Inspect:

```bash
jobs
```

A suspended job remains available for later resumption.

# 🗁 Resume a Job in the Background

Use the `bg` command to resume a stopped job in the background.

```bash
bg
```

This resumes the current job.

Specify a particular job:

```bash
bg %1
```

The shell typically sends `SIGCONT` to the job's process group.

Example:

```bash
sleep 300
```

Press `Ctrl + Z`, then execute:

```bash
bg
```

Verify:

```bash
jobs
```

Example:

```text
[1]+  Running    sleep 300 &
```

The job continues executing while the shell accepts additional commands.

# 🗁 Bring a Background Job to the Foreground

Use `fg` to bring a background or suspended job into the foreground.

```bash
fg
```

Bring a specific job to the foreground:

```bash
fg %1
```

The shell:

1. Assigns the job's process group as the terminal's foreground process group.
2. Resumes the job if it is stopped.
3. Waits for the job to finish or change state.

Example:

```bash
sleep 300 &
fg %1
```

The command becomes an interactive foreground job.

You can interrupt it using `Ctrl + C` or suspend it using `Ctrl + Z`.

# 🗁 Start a Command Directly in the Background

Use `&` to launch a command in the background without first running it in the foreground.

Example:

```bash
python3 -m http.server 8000 &
```

The shell returns a prompt while the HTTP server continues running.

Inspect:

```bash
jobs -l
```

Check the listening port separately:

```bash
ss -ltnp
```

Terminate the job:

```bash
kill %1
```

This is useful for temporary development servers and long-running commands.

# 🗁 Understand Job Control and Process Groups

A process group is a collection of related processes identified by a process group ID (PGID).

Shell job control uses process groups to manage pipelines and terminal signals.

For example:

```bash
sleep 300 | cat &
```

This pipeline is one shell job containing multiple processes.

The processes normally share a process group.

Inspect process and group identifiers:

```bash
ps -o pid,ppid,pgid,sid,stat,cmd -p PID
```

Inspect all processes in a process group:

```bash
ps -o pid,ppid,pgid,sid,stat,cmd --pgroup PGID
```

Important identifiers:

| Identifier | Meaning |
|---|---|
| PID | Process ID |
| PPID | Parent process ID |
| PGID | Process group ID |
| SID | Session ID |

A shell can send job-control signals to the entire process group rather than handling each pipeline process individually.

# 🗁 Understand Terminal Foreground Process Groups

A controlling terminal maintains a foreground process group.

The foreground process group receives terminal-generated signals and normally has access to interactive terminal input.

Inspect terminal-related process information:

```bash
ps -o pid,pgid,sid,tpgid,tty,stat,cmd -p PID
```

The `TPGID` field represents the terminal's foreground process group ID.

When a shell moves a job into the foreground, it updates the terminal's foreground process group.

When the job finishes or stops, the shell normally restores itself as the terminal's foreground process group.

# 🗁 Understand Background Terminal Input

A background process group generally cannot read from its controlling terminal.

If a background job attempts to read from the terminal, the terminal driver normally sends `SIGTTIN` to the process group.

Example:

```bash
cat &
```

If `cat` attempts to read from the terminal, it may be stopped.

Inspect:

```bash
jobs
```

Example:

```text
[1]+  Stopped    cat
```

Bring it to the foreground:

```bash
fg %1
```

Now `cat` can receive terminal input.

# 🗁 Understand Background Terminal Output

Background terminal output is normally permitted.

However, terminal settings can restrict background output.

If the terminal's `TOSTOP` setting is enabled, background processes attempting to write to the terminal can receive `SIGTTOU`.

Inspect terminal settings:

```bash
stty -a
```

Look for:

```text
-tostop
```

Enable the restriction:

```bash
stty tostop
```

Disable it:

```bash
stty -tostop
```

This setting affects background terminal output behavior.

# 🗁 Understand the nohup Command

The `nohup` command runs a command with the `SIGHUP` signal ignored.

It is commonly used when a command should continue running after a terminal session ends.

Example:

```bash
nohup python3 server.py &
```

Output is normally redirected to:

```text
nohup.out
```

Specify output files:

```bash
nohup python3 server.py > server.log 2>&1 &
```

Here:

* `>` redirects standard output.
* `2>&1` redirects standard error to the same destination.
* `&` starts the command in the background.

Inspect the process:

```bash
ps aux | grep '[s]erver.py'
```

`nohup` does not provide complete service management. For persistent production services, use a service manager such as systemd.

# 🗁 Understand the disown Command

The `disown` command removes a job from the current shell's job table.

Example:

```bash
sleep 300 &
disown
```

The job is no longer tracked as a normal job by the current shell.

Remove a specific job:

```bash
disown %1
```

Remove a job and mark it to avoid receiving `SIGHUP` from the shell:

```bash
disown -h %1
```

Remove all jobs from the shell's job table:

```bash
disown -a
```

The exact behavior depends on the shell implementation.

`disown` is commonly available in Bash and Zsh, but it is not a standalone Linux process-management utility.

# 🗁 Understand the Difference Between nohup, disown, and &

These mechanisms solve related but different problems.

| Feature | `&` | `nohup` | `disown` |
|---|---|---|---|
| Starts command in background | Yes | No, unless combined with `&` | No |
| Ignores `SIGHUP` | No | Yes | With `-h` |
| Removes job from shell tracking | No | No | Yes |
| Can help survive terminal closure | Not by itself | Yes | Depending on usage |
| Shell-specific | Shell syntax | External command | Yes |

Examples:

```bash
sleep 300 &
```

```bash
nohup sleep 300 &
```

```bash
sleep 300 &
disown %1
```

For robust long-running services, use systemd or another process supervisor.

# 🗁 Understand Job Termination

Use the `kill` command to terminate a job.

Terminate the current job:

```bash
kill %%
```

Terminate job 1:

```bash
kill %1
```

Send a specific signal:

```bash
kill -TERM %1
```

Force termination:

```bash
kill -KILL %1
```

A shell job can contain multiple processes. Job-control operations and signal delivery may therefore affect the entire job's process group.

Inspect the job before terminating it:

```bash
jobs -l
```

# 🗁 Understand Job Completion Notifications

When a background job finishes, the shell can display a notification.

Example:

```bash
sleep 5 &
```

Possible output:

```text
[1] 2450
[1]+  Done    sleep 5
```

The notification indicates that the job has completed.

Use:

```bash
jobs
```

to inspect jobs that the shell still tracks.

A completed job may remain in the shell's job table until its status is reported or the shell updates its job information.

# 🗁 Understand Job Control in Bash

Bash provides built-in commands for job management.

| Command | Purpose |
|---|---|
| `jobs` | List shell jobs |
| `bg` | Resume a job in the background |
| `fg` | Bring a job to the foreground |
| `wait` | Wait for jobs or processes |
| `kill` | Send signals |
| `disown` | Remove jobs from shell tracking |

Inspect job-control configuration:

```bash
set -o
```

Enable job control:

```bash
set -m
```

Disable job control:

```bash
set +m
```

Job control is normally enabled in interactive Bash shells.

Non-interactive shells generally do not provide normal interactive job control unless explicitly configured.

# 🗁 Understand the wait Command

The `wait` command allows the shell to wait for background processes or jobs to complete.

Example:

```bash
sleep 5 &
PID=$!

wait "$PID"

echo "Background process finished."
```

The special variable `$!` contains the PID of the most recently started asynchronous command.

Wait for a particular job:

```bash
wait %1
```

Wait for all currently known background jobs:

```bash
wait
```

Check the exit status:

```bash
sleep 2 &
PID=$!

wait "$PID"
STATUS=$?

echo "Exit status: $STATUS"
```

A successful command normally returns exit status `0`.

`wait` is particularly useful in shell scripts that execute multiple background tasks and need to coordinate their completion.

# 🗁 Understand Job Control in Shell Scripts

Shell scripts can run multiple commands concurrently using background execution.

Example:

```bash
#!/usr/bin/env bash

sleep 3 &
PID1=$!

sleep 5 &
PID2=$!

wait "$PID1"
STATUS1=$?

wait "$PID2"
STATUS2=$?

echo "First process status: $STATUS1"
echo "Second process status: $STATUS2"

echo "All processes completed."
```

Save as:

```text
parallel-tasks.sh
```

Execute:

```bash
chmod +x parallel-tasks.sh
./parallel-tasks.sh
```

Both sleep commands execute concurrently.

The script waits for each process before completing.

For more advanced scripts, use arrays of PIDs, explicit signal handling, and cleanup logic.

# 🗁 Understand Job Control Limitations

Shell job control has several important limitations.

* Job numbers are local to a particular shell.
* Another terminal cannot normally use the first terminal's job numbers.
* A process can outlive the shell that started it.
* Background processes may still depend on terminal input or output.
* Closing a terminal can affect processes depending on their session and signal handling.
* Job control does not automatically restart failed processes.
* Job control is not a replacement for service supervision.

Use `systemd`, `tmux`, `screen`, or dedicated process supervisors when more persistent management is required.

# 🗁 Practical Exercises

**Exercise: Create three background jobs**

```bash
sleep 300 &
sleep 400 &
sleep 500 &
```

List them:

```bash
jobs -l
```

**Exercise: Suspend a foreground process**

```bash
sleep 300
```

Press `Ctrl + Z`.

Inspect:

```bash
jobs
```

**Exercise: Resume a suspended job**

```bash
bg %1
```

Verify:

```bash
jobs
```

**Exercise: Bring a background job to the foreground**

```bash
fg %1
```

**Exercise: Terminate a specific job**

```bash
kill %2
```

**Exercise: Wait for a background process**

```bash
sleep 5 &
PID=$!

wait "$PID"

echo "Task completed."
```

**Exercise: Run multiple commands concurrently**

```bash
sleep 3 &
sleep 4 &
sleep 5 &

wait

echo "All tasks finished."
```

**Exercise: Inspect process groups**

```bash
sleep 300 | cat &
```

Inspect:

```bash
jobs -l
ps -eo pid,ppid,pgid,sid,stat,cmd
```

**Exercise: Test nohup**

```bash
nohup sleep 300 > sleep.log 2>&1 &
```

Inspect:

```bash
jobs -l
```

**Exercise: Explore shell job-control commands**

```bash
help jobs
help bg
help fg
help wait
help disown
```

Clean up any remaining test processes:

```bash
jobs -l
```

Terminate the test jobs using their job identifiers.

# 🗁 Knowledge Check

1. What is the difference between a process and a shell job?
2. What does the `&` operator do?
3. How do you list active shell jobs?
4. What does `Ctrl + Z` do?
5. Which command resumes a stopped job in the background?
6. Which command brings a job into the foreground?
7. What does `%1` represent?
8. What is the current job?
9. What is a process group?
10. What is the purpose of a terminal foreground process group?
11. What happens when a background process attempts to read from its controlling terminal?
12. What is the purpose of `SIGTTIN`?
13. What is the purpose of `SIGTTOU`?
14. What does the `nohup` command do?
15. What is the difference between `nohup` and `disown`?
16. What does the `wait` command do?
17. What does the `$!` shell variable contain?
18. Why are job numbers local to a shell?
19. Why is shell job control not a replacement for systemd?
20. How can multiple background tasks be coordinated in a shell script?

# 🗁 Key Takeaways

* Job control allows a shell to manage foreground and background jobs.
* A job can contain one process or multiple processes.
* The `&` operator starts a command asynchronously.
* `jobs` lists jobs managed by the current shell.
* `Ctrl + Z` normally suspends a foreground job using `SIGTSTP`.
* `bg` resumes a stopped job in the background.
* `fg` brings a job into the foreground.
* `%1` identifies shell job number 1.
* Process groups allow signals and terminal control to operate on related processes.
* `nohup` helps a process survive terminal hangup signals.
* `disown` removes jobs from the shell's job tracking.
* `wait` synchronizes shell scripts with background processes.
* Shell job control is useful for interactive process management, while systemd is better suited to persistent system services.

# Schedule Automated Tasks with Cron on Linux

Cron is a time-based job scheduler available on Unix-like operating systems. It allows administrators and users to execute commands, scripts, and maintenance tasks automatically at predefined times or recurring intervals.

This guide explains how to configure cron jobs, manage crontab files, schedule recurring tasks, redirect output, troubleshoot execution problems, and apply best practices for reliable automation.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Understand cron and the cron daemon.
* Install and manage cron services.
* Create and edit crontab files.
* Understand cron scheduling syntax.
* Schedule one-time and recurring tasks.
* Execute scripts automatically.
* Redirect cron output and errors.
* Manage environment variables.
* Restrict cron access.
* Troubleshoot failed cron jobs.
* Apply reliable scheduling practices.

# 🗁 Understand Cron

Cron is a scheduler that executes commands according to schedules defined in crontab files.

A cron job consists of:

* A schedule defining when the task runs.
* A command or script to execute.
* An execution context, including the user and environment.
* Optional output and error-handling configuration.

Common use cases include:

* Database backups.
* Log rotation and cleanup.
* Temporary-file removal.
* Application maintenance.
* System monitoring.
* Synchronizing files.
* Generating scheduled reports.
* Running periodic scripts.

# 🗁 Cron Architecture

The cron daemon continuously checks configured schedules and launches commands when their scheduled times arrive.

```mermaid
flowchart TD
    A[System Starts] --> B[Cron Daemon]
    B --> C[Read Crontab Entries]
    C --> D[Check Current Time]
    D --> E{Job Due?}
    E -->|No| D
    E -->|Yes| F[Launch Scheduled Command]
    F --> G[Execute Under Configured User]
    G --> H[Capture Output and Errors]
    H --> I[Finish Job]
    I --> D
```

Important components:

| Component | Description |
|---|---|
| `cron` | Background scheduler daemon |
| `crontab` | Command-line utility for managing cron schedules |
| `/etc/crontab` | System-wide crontab file |
| `/etc/cron.d/` | Directory containing additional system cron schedules |
| `/etc/cron.hourly/` | Scripts scheduled through hourly system mechanisms |
| `/etc/cron.daily/` | Daily system maintenance scripts |
| `/etc/cron.weekly/` | Weekly system maintenance scripts |
| `/etc/cron.monthly/` | Monthly system maintenance scripts |
| `/var/spool/cron/crontabs/` | Common location for per-user crontab files on Debian-based systems |

# 🗁 Install Cron

On Ubuntu or Debian-based systems, update the package index:

```bash
sudo apt update
```

Install cron:

```bash
sudo apt install cron
```

Check the installed version:

```bash
cron --version
```

Depending on the distribution, the version option may not be supported. You can also inspect the package:

```bash
apt show cron
```

# 🗁 Start and Enable the Cron Service

Start cron:

```bash
sudo systemctl start cron
```

Enable it at system startup:

```bash
sudo systemctl enable cron
```

Check service status:

```bash
sudo systemctl status cron
```

Enable and start it in one command:

```bash
sudo systemctl enable --now cron
```

On some Linux distributions, the service is named `crond` instead of `cron`.

For example, on many RHEL-based systems:

```bash
sudo systemctl status crond
```

# 🗁 Understand Crontab

A crontab is a file containing scheduled cron entries.

Each standard user can maintain an individual crontab. The cron daemon executes these entries using the privileges of the user who owns the crontab.

Edit the current user's crontab:

```bash
crontab -e
```

Display the current user's crontab:

```bash
crontab -l
```

Remove the current user's crontab:

```bash
crontab -r
```

Remove the crontab after confirmation:

```bash
crontab -i -r
```

Edit another user's crontab as an administrator:

```bash
sudo crontab -u alice -e
```

List another user's crontab:

```bash
sudo crontab -u alice -l
```

A user's crontab should normally be managed through the `crontab` command rather than edited directly in the spool directory.

# 🗁 Understand Cron Scheduling Syntax

A standard user crontab entry contains five scheduling fields followed by a command.

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week
│ │ │ └──── Month
│ │ └────── Day of month
│ └──────── Hour
└────────── Minute
```

The five fields are:

| Field | Allowed values | Meaning |
|---|---|---|
| Minute | `0–59` | Minute of the hour |
| Hour | `0–23` | Hour of the day |
| Day of month | `1–31` | Calendar day |
| Month | `1–12` | Month of the year |
| Day of week | `0–7` | Day of the week; both `0` and `7` represent Sunday |

Example:

```cron
30 2 * * * /usr/local/bin/backup.sh
```

This executes `backup.sh` every day at 2:30 AM.

# 🗁 Understand Cron Operators

Cron supports several scheduling operators.

| Operator | Meaning | Example |
|---|---|---|
| `*` | Every permitted value | `* * * * *` |
| `,` | Multiple values | `0 9,17 * * *` |
| `-` | Range of values | `0 9-17 * * *` |
| `/` | Step interval | `*/15 * * * *` |

Examples:

Run every minute:

```cron
* * * * * /usr/local/bin/task.sh
```

Run every five minutes:

```cron
*/5 * * * * /usr/local/bin/task.sh
```

Run at minute 0 and minute 30:

```cron
0,30 * * * * /usr/local/bin/task.sh
```

Run every hour between 9 AM and 5 PM:

```cron
0 9-17 * * * /usr/local/bin/task.sh
```

Run every three hours:

```cron
0 */3 * * * /usr/local/bin/task.sh
```

# 🗁 Schedule Common Cron Jobs

Run a script every day at midnight:

```cron
0 0 * * * /usr/local/bin/daily-task.sh
```

Run every day at 6 AM:

```cron
0 6 * * * /usr/local/bin/morning-task.sh
```

Run every Sunday at 3 AM:

```cron
0 3 * * 0 /usr/local/bin/weekly-task.sh
```

Run on the first day of every month:

```cron
0 0 1 * * /usr/local/bin/monthly-task.sh
```

Run every weekday at 9 AM:

```cron
0 9 * * 1-5 /usr/local/bin/workday-task.sh
```

Run every 15 minutes:

```cron
*/15 * * * * /usr/local/bin/check-service.sh
```

Run every 10 minutes between 8 AM and 6 PM:

```cron
*/10 8-18 * * * /usr/local/bin/monitor.sh
```

# 🗁 Use Special Cron Strings

Some cron implementations support predefined scheduling strings.

| Expression | Equivalent schedule | Description |
|---|---|---|
| `@reboot` | System startup | Run when the cron daemon starts |
| `@yearly` | `0 0 1 1 *` | Once a year |
| `@annually` | `0 0 1 1 *` | Once a year |
| `@monthly` | `0 0 1 * *` | Once a month |
| `@weekly` | `0 0 * * 0` | Once a week |
| `@daily` | `0 0 * * *` | Once a day |
| `@midnight` | `0 0 * * *` | Once a day at midnight |
| `@hourly` | `0 * * * *` | Once an hour |

Example:

```cron
@reboot /usr/local/bin/startup-task.sh
```

This runs the command when the cron daemon starts. It does not necessarily mean that all network services or application dependencies are ready.

# 🗁 Create a Shell Script for Cron

Create a directory for administrative scripts:

```bash
sudo mkdir -p /usr/local/bin
```

Create a backup script:

```bash
sudo nano /usr/local/bin/backup-example.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE_DIR="/var/www/html"
BACKUP_DIR="/var/backups/example"
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/website-${TIMESTAMP}.tar.gz"

mkdir -p "$BACKUP_DIR"

tar -czf "$BACKUP_FILE" -C "$(dirname "$SOURCE_DIR")" "$(basename "$SOURCE_DIR")"

echo "Backup created: $BACKUP_FILE"
```

Save the file and make it executable:

```bash
sudo chmod 750 /usr/local/bin/backup-example.sh
```

Execute it manually:

```bash
sudo /usr/local/bin/backup-example.sh
```

Check the generated backup:

```bash
sudo ls -lh /var/backups/example/
```

Test scripts manually before scheduling them. This helps identify missing permissions, invalid paths, and command errors.

# 🗁 Schedule a Script with Cron

Edit the appropriate user's crontab:

```bash
sudo crontab -e
```

Add:

```cron
30 2 * * * /usr/local/bin/backup-example.sh
```

The backup script will run daily at 2:30 AM under the root user's privileges.

Verify the entry:

```bash
sudo crontab -l
```

For routine application tasks, prefer a dedicated service account with only the permissions it needs rather than scheduling everything as root.

# 🗁 Redirect Cron Output

Cron commands may produce standard output and error output.

By default, cron implementations may send command output through the system's local mail mechanism. If mail delivery is not configured, output may be difficult to discover.

Redirect output to a log file:

```cron
0 2 * * * /usr/local/bin/backup-example.sh >> /var/log/backup.log 2>&1
```

Explanation:

| Operator | Purpose |
|---|---|
| `>` | Overwrite output file |
| `>>` | Append output to file |
| `2>` | Redirect standard error |
| `2>&1` | Redirect standard error to the current standard output destination |
| `/dev/null` | Discard output |

Discard all output:

```cron
0 2 * * * /usr/local/bin/backup-example.sh >/dev/null 2>&1
```

Log standard output and standard error separately:

```cron
0 2 * * * /usr/local/bin/backup-example.sh >> /var/log/backup-output.log 2>> /var/log/backup-error.log
```

Ensure the cron user has permission to write to the selected log files.

# 🗁 Configure Cron Environment Variables

Cron runs commands in a limited environment. Variables available in an interactive shell may not exist in cron.

Define environment variables directly in the crontab:

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=admin@example.com

0 2 * * * /usr/local/bin/backup-example.sh
```

Common variables:

| Variable | Purpose |
|---|---|
| `SHELL` | Shell used to execute commands |
| `PATH` | Directories searched for executable commands |
| `HOME` | Home directory of the crontab owner |
| `MAILTO` | Recipient for cron output mail |

If `MAILTO` is empty, mail notifications are disabled for that crontab:

```cron
MAILTO=""
```

For predictable execution, use absolute paths for commands, scripts, configuration files, and output destinations.

# 🗁 Understand System-Wide Cron Configuration

Linux supports several system-wide scheduling mechanisms.

**User crontab**

Managed with:

```bash
sudo crontab -e
```

This crontab has five schedule fields followed by a command.

**System crontab**

The main system crontab is:

```text
/etc/crontab
```

Unlike user crontabs, system crontab entries include an additional username field.

Example:

```cron
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

30 2 * * * root /usr/local/bin/backup-example.sh
```

The fields are:

```text
minute hour day-of-month month day-of-week user command
```

**Cron drop-in directory**

Additional system schedules can be placed in:

```text
/etc/cron.d/
```

Example:

```bash
sudo nano /etc/cron.d/application-backup
```

Add:

```cron
30 2 * * * root /usr/local/bin/backup-example.sh
```

Files in `/etc/cron.d/` follow system crontab syntax and include a username field.

Use appropriate file ownership and permissions, and follow the distribution's filename requirements.

# 🗁 Use Periodic Cron Directories

Many Debian-based systems provide directories for periodic tasks:

```text
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

For example, create a daily maintenance script:

```bash
sudo nano /etc/cron.daily/application-cleanup
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

find /var/tmp -type f -mtime +7 -delete
```

Set executable permissions:

```bash
sudo chmod 755 /etc/cron.daily/application-cleanup
```

These directories are commonly processed by `run-parts`, often through `anacron` on systems where it is installed.

Execution timing depends on the distribution's configuration. A script in `/etc/cron.daily/` should not be assumed to execute at precisely midnight.

# 🗁 Restrict Cron Access

Linux can control which users are allowed to use cron.

Two configuration files are commonly used:

```text
/etc/cron.allow
/etc/cron.deny
```

When `/etc/cron.allow` exists, only users listed in it are permitted to use cron.

Example:

```bash
sudo nano /etc/cron.allow
```

Add:

```text
root
alice
admin
```

If `/etc/cron.allow` does not exist, `/etc/cron.deny` may be used to deny selected users.

Example:

```bash
sudo nano /etc/cron.deny
```

Add:

```text
guest
temporary
```

The exact behavior depends on the cron implementation and distribution.

# 🗁 Prevent Overlapping Cron Jobs

A scheduled task may take longer than its scheduling interval.

For example, a script scheduled every five minutes may still be running when the next execution is due.

Use `flock` to prevent concurrent executions:

```cron
*/5 * * * * /usr/bin/flock -n /run/lock/application-job.lock /usr/local/bin/application-job.sh
```

Explanation:

* `flock` obtains a file lock.
* `-n` requests a non-blocking lock.
* If another instance already holds the lock, the new execution exits instead of waiting.
* The lock is released when the process exits and closes its file descriptor.

This approach is useful for backup scripts, report generation, synchronization tasks, and maintenance jobs.

Ensure the lock-file location is writable by the cron user. For a non-root account, use an appropriate directory such as a dedicated directory under `/run/user/` or another controlled location.

# 🗁 Understand Time Zones and Daylight Saving Time

Cron schedules depend on the time configuration used by the cron implementation.

Check the system time:

```bash
date
```

Check the configured time zone:

```bash
timedatectl
```

Set a system time zone when required:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

A time-zone change affects scheduled jobs that use the system's local time.

Daylight saving time can introduce skipped or repeated local times in regions that observe it. The exact handling depends on the cron implementation.

For tasks that must run at a precise interval independent of local clock changes, consider whether a systemd timer or an application-level scheduler is more appropriate.

# 🗁 Understand Cron and Systemd Timers

Cron is not the only scheduling mechanism available on Linux. Systemd provides timers that can activate services according to calendar schedules or elapsed time.

| Feature | Cron | Systemd Timer |
|---|---|---|
| Scheduling | Calendar expressions | Calendar and monotonic timers |
| Execution | Commands or scripts | Usually activates a systemd service |
| Logging | Depends on redirection and mail setup | Integrated with journald |
| Dependencies | Limited | Supports service dependencies |
| Missed execution handling | Depends on cron and system configuration | Can use `Persistent=true` for supported calendar timers |
| Resource controls | External configuration | Integrated systemd resource controls |

Use cron for straightforward recurring tasks. Consider systemd timers when you need service dependencies, structured logging, resource management, or missed-run handling.

# 🗁 Create a Systemd Timer Alternative

Create a service file:

```bash
sudo nano /etc/systemd/system/backup-example.service
```

Add:

```ini
[Unit]
Description=Run Example Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-example.sh
```

Create the timer file:

```bash
sudo nano /etc/systemd/system/backup-example.timer
```

Add:

```ini
[Unit]
Description=Run Example Backup Daily

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true
Unit=backup-example.service

[Install]
WantedBy=timers.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start the timer:

```bash
sudo systemctl enable --now backup-example.timer
```

Check the timer:

```bash
systemctl list-timers --all
```

Inspect execution logs:

```bash
sudo journalctl -u backup-example.service
```

`Persistent=true` allows a calendar timer to trigger a missed activation after the system becomes active again, subject to systemd's timer behavior.

# 🗁 Troubleshoot Cron Jobs

**Cron service is not running**

Check the service:

```bash
sudo systemctl status cron
```

Start it:

```bash
sudo systemctl start cron
```

Check recent logs:

```bash
sudo journalctl -u cron -n 100
```

**Cron job does not execute**

Verify the crontab:

```bash
crontab -l
```

Check:

* The schedule expression.
* The executable path.
* The script's permissions.
* The cron service status.
* The user account's permissions.
* The environment variables.
* The system time and time zone.

**Command works manually but fails in cron**

Cron uses a limited environment.

Use absolute command paths:

```bash
/usr/bin/python3 /opt/application/task.py
```

Define required environment variables in the crontab or script.

Set a predictable working directory:

```bash
cd /opt/application && /usr/bin/python3 task.py
```

For scripts, define the working directory explicitly:

```bash
#!/usr/bin/env bash

set -euo pipefail

cd /opt/application
/usr/bin/python3 task.py
```

**Cron job runs but produces no output**

Check the configured log file:

```bash
sudo tail -n 100 /var/log/backup.log
```

Check service logs:

```bash
sudo journalctl -u cron
```

Check whether the system's mail service is configured if you rely on cron email notifications.

**Permission denied**

Inspect the script:

```bash
ls -l /usr/local/bin/backup-example.sh
```

Make it executable:

```bash
sudo chmod 750 /usr/local/bin/backup-example.sh
```

Verify that the executing user has access to all required files and directories.

**Cron job executes more than once**

Check whether the same task has been configured in multiple locations:

```bash
crontab -l
sudo crontab -l
sudo cat /etc/crontab
sudo ls -la /etc/cron.d/
```

Also check whether a systemd timer or application scheduler is executing the same task.

**Job did not run while the server was powered off**

Traditional cron does not automatically guarantee that missed jobs will run after shutdown.

Consider `anacron` for periodic jobs that should catch up after downtime, or use a systemd timer with `Persistent=true` for supported calendar-based schedules.

# 🗁 Useful Cron Command Reference

| Command | Description |
|---|---|
| `crontab -e` | Edit current user's crontab |
| `crontab -l` | List current user's cron entries |
| `crontab -r` | Remove current user's crontab |
| `crontab -u alice -e` | Edit another user's crontab |
| `sudo systemctl status cron` | Check cron service status |
| `sudo systemctl restart cron` | Restart cron service |
| `sudo systemctl enable --now cron` | Enable and start cron |
| `sudo journalctl -u cron` | View cron service logs |
| `date` | Display current system date and time |
| `timedatectl` | Display time and time-zone configuration |
| `systemctl list-timers --all` | List systemd timers |
| `flock -n /path/to/lock command` | Prevent concurrent command execution |

# 🗁 Security and Reliability Best Practices

* Use dedicated service accounts for scheduled application tasks.
* Avoid running every cron job as root.
* Use absolute paths for commands and files.
* Set the required `PATH` explicitly.
* Make scripts executable only by appropriate users.
* Validate scripts manually before scheduling them.
* Redirect output and errors to monitored log files.
* Rotate logs to prevent unlimited disk growth.
* Use `flock` for tasks that must not overlap.
* Avoid storing passwords directly in crontab entries.
* Restrict cron access with the appropriate allow and deny files.
* Monitor failed jobs and verify that scheduled tasks actually complete.
* Consider systemd timers when dependency management and missed-run handling are important.
* Document the purpose, owner, schedule, and expected execution time of every important job.
* Review cron entries regularly and remove obsolete schedules.

# 🗁 Final Checklist

* [ ] Cron is installed.
* [ ] The cron service is running and enabled.
* [ ] The correct user account owns the scheduled task.
* [ ] The crontab syntax is correct.
* [ ] The schedule matches the intended execution time.
* [ ] Commands and scripts use absolute paths.
* [ ] Scripts have appropriate permissions.
* [ ] Required environment variables are configured.
* [ ] Output and errors are logged.
* [ ] Concurrent execution is controlled where necessary.
* [ ] Time zone and system time are correct.
* [ ] Cron access is appropriately restricted.
* [ ] Jobs have been tested manually.
* [ ] Logs and execution results are monitored.
* [ ] Missed-run requirements have been considered.

# 🗁 Summary

Cron provides a simple and effective way to automate recurring tasks on Linux systems. By defining schedules in crontab files, administrators can automate backups, maintenance, monitoring, and application operations.

Reliable cron automation requires more than a correct schedule. Execution permissions, environment variables, absolute paths, logging, concurrency control, and monitoring are equally important.

For more advanced scheduling requirements, systemd timers provide additional capabilities such as service dependencies, integrated logging, and persistent calendar-based execution.

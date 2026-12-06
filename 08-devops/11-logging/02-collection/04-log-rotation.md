# Log Rotation

Log rotation is the process of managing log files by periodically creating new files, renaming existing files, compressing older files, and removing files that exceed defined retention limits.

Applications and infrastructure continuously generate logs. Without rotation, log files can grow indefinitely, consuming disk space and potentially causing service failures.

Log rotation helps maintain predictable storage usage while preserving historical records for troubleshooting, auditing, and monitoring.

# 🗁 Why Log Rotation Is Important

Consider an application that writes all events into one file:

```text
/var/log/myapp/application.log
```

If the application generates 500 MB of logs daily, the file may grow to approximately 15 GB in 30 days.

This can create several problems:

* Disk space exhaustion.
* Increased backup sizes.
* Slower log processing.
* Difficult log management.
* Application failures caused by insufficient storage.
* Increased operational costs.

Log rotation controls file growth by moving older records into separate files.

# 🗁 How Log Rotation Works

A typical rotation process follows these steps:

1. Detect that a log file has reached a configured size or time limit.
2. Rename the current log file.
3. Create a new active log file.
4. Optionally compress the previous file.
5. Retain older files according to a retention policy.
6. Delete expired files.

Example:

```text
Before Rotation:

application.log
```

After rotation:

```text
application.log
application.log.1
application.log.2.gz
application.log.3.gz
```

The active application log continues receiving new records while older files are retained separately.

# 🗁 Log Rotation Strategies

**Time-Based Rotation**

Rotate logs at regular intervals.

Common intervals include:

* Hourly.
* Daily.
* Weekly.
* Monthly.

Example:

```text
application.log
application.log-2026-11-27
application.log-2026-11-28
application.log-2026-11-29
```

Time-based rotation is useful when predictable retention periods are required.

**Size-Based Rotation**

Rotate logs when they reach a configured size.

Example:

```text
Rotate when file size reaches 100 MB.
```

This is useful for applications with unpredictable traffic volumes.

**Time and Size-Based Rotation**

Combine time and size conditions.

For example:

```text
Rotate daily or when the file reaches 100 MB.
```

This prevents logs from becoming excessively large during traffic spikes while maintaining regular rotation intervals.

# 🗁 Log Rotation Lifecycle

```mermaid
flowchart TD
    A["Application Writes Logs"] --> B["Check Rotation Conditions"]
    B --> C{"Time or Size Limit Reached?"}
    C -->|No| A
    C -->|Yes| D["Rotate Active Log"]
    D --> E["Create New Log File"]
    E --> F["Compress Older Logs"]
    F --> G["Apply Retention Policy"]
    G --> H["Delete Expired Logs"]
    H --> A
```

# 🗁 Log Rotation with Logrotate

Logrotate is a standard Linux utility for managing log files.

It supports:

* Daily, weekly, and monthly rotation.
* Size-based rotation.
* Compression.
* Retention limits.
* Custom scripts.
* Ownership and permission settings.
* Conditional rotation.

Check the installed version:

```bash
logrotate --version
```

Inspect the main configuration:

```bash
cat /etc/logrotate.conf
```

Inspect application-specific configurations:

```bash
ls -lah /etc/logrotate.d/
```

Common configuration locations:

| Path | Purpose |
|---|---|
| `/etc/logrotate.conf` | Global configuration |
| `/etc/logrotate.d/` | Application-specific configurations |
| `/var/lib/logrotate/status` | Rotation state information |

The exact paths and scheduling mechanisms can vary across Linux distributions.

# 🗁 Basic Logrotate Configuration

Create a configuration file:

```bash
sudo nano /etc/logrotate.d/myapp
```

Add:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 0640 www-data adm
}
```

Explanation:

| Directive | Description |
|---|---|
| `daily` | Rotate logs daily |
| `rotate 7` | Retain seven rotated files |
| `compress` | Compress older rotated logs |
| `delaycompress` | Delay compression until the next rotation cycle |
| `missingok` | Do not report an error if the log file is missing |
| `notifempty` | Do not rotate empty log files |
| `create 0640 www-data adm` | Create a new log file with specified permissions and ownership |

The `create` directive applies to the new active log file after rotation.

The specified user and group must exist, and the application must be able to write to the new file.

# 🗁 Time-Based Rotation Configuration

Rotate logs weekly and retain four rotated files:

```text
/var/log/myapp/*.log {
    weekly
    rotate 4
    compress
    missingok
    notifempty
}
```

This configuration retains up to four rotated files per matching log file.

The exact calendar schedule depends on when logrotate runs and its state tracking.

# 🗁 Size-Based Rotation Configuration

Rotate a log when it reaches 100 MB:

```text
/var/log/myapp/application.log {
    size 100M
    rotate 5
    compress
    missingok
    notifempty
}
```

Logrotate supports size units such as:

* `k` for kilobytes.
* `M` for megabytes.
* `G` for gigabytes.

For example:

```text
size 500M
```

The `size` directive can override a time-based interval when both are configured. Use `minsize` or `maxsize` when a specific combination of time and size behavior is required.

# 🗁 Combining Time and Size Conditions

To rotate logs daily only when they have reached at least 100 MB:

```text
/var/log/myapp/application.log {
    daily
    minsize 100M
    rotate 7
    compress
    missingok
    notifempty
}
```

To rotate logs daily or whenever they exceed 500 MB:

```text
/var/log/myapp/application.log {
    daily
    maxsize 500M
    rotate 7
    compress
    missingok
    notifempty
}
```

These conditions are evaluated when logrotate runs. A size threshold does not trigger an immediate rotation by itself.

# 🗁 Important Logrotate Directives

| Directive | Purpose |
|---|---|
| `daily` | Rotate daily |
| `weekly` | Rotate weekly |
| `monthly` | Rotate monthly |
| `hourly` | Rotate hourly when invoked hourly |
| `size` | Rotate when size exceeds threshold |
| `minsize` | Require both the time interval and minimum size |
| `maxsize` | Rotate when the maximum size is exceeded |
| `rotate N` | Retain N rotated files |
| `compress` | Compress rotated files |
| `delaycompress` | Delay compression by one rotation cycle |
| `nocompress` | Disable compression |
| `missingok` | Ignore missing log files |
| `notifempty` | Skip empty files |
| `ifempty` | Rotate even if the file is empty |
| `copytruncate` | Copy the log and truncate the original |
| `create` | Create a new active log file |
| `dateext` | Use dates in rotated filenames |
| `dateformat` | Customize date suffix format |
| `olddir` | Store rotated files in another directory |
| `sharedscripts` | Run scripts once for the entire matching group |
| `prerotate` | Execute a script before rotation |
| `postrotate` | Execute a script after rotation |
| `su` | Run rotation using a specified user and group |

# 🗁 Compression

Compression reduces the disk space required for historical log files.

For example:

```text
application.log.1
application.log.2.gz
application.log.3.gz
```

The `.gz` extension indicates gzip compression.

Inspect a compressed file:

```bash
zcat application.log.2.gz
```

Search compressed logs:

```bash
zgrep "ERROR" application.log.2.gz
```

Read a compressed file interactively:

```bash
zless application.log.2.gz
```

Compression is particularly useful when retaining logs for several weeks or months.

# 🗁 Date-Based Filenames

By default, logrotate often uses numeric suffixes.

Enable date-based filenames:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    dateext
    compress
    missingok
    notifempty
}
```

Example resulting filenames:

```text
application.log
application.log-20261128.gz
application.log-20261127.gz
```

Customize the date format:

```text
dateformat -%Y-%m-%d
```

The exact date suffix depends on the configured format and rotation date.

# 🗁 Copytruncate

Some applications keep an open file descriptor for their log file and cannot easily reopen it after rotation.

The `copytruncate` directive provides an alternative.

Example:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
    copytruncate
}
```

It works by:

1. Copying the current log file.
2. Truncating the original file.
3. Allowing the application to continue writing to the same file descriptor.

Advantages:

* The application does not need to reopen the log file.
* Useful for applications without log-reopen support.

Disadvantages:

* A small window exists between copying and truncation during which records may be lost.
* Copying large files can consume additional I/O and storage.
* It is not a perfect replacement for native log reopening.

When possible, prefer renaming the active log and instructing the application to reopen its log file.

# 🗁 Post-Rotation Scripts

Some applications must be instructed to reopen their log files after rotation.

Logrotate supports `postrotate` scripts.

Example:

```text
/var/log/myapp/application.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    create 0640 www-data adm

    postrotate
        systemctl kill -s HUP myapp.service
    endscript
}
```

The signal must match the application's documented log-reopen behavior.

For applications that do not support `SIGHUP`, use their appropriate control command or service-specific reload mechanism.

A `prerotate` script can also run before rotation:

```text
/var/log/myapp/application.log {
    daily
    rotate 7

    prerotate
        echo "Starting log rotation"
    endscript

    postrotate
        echo "Log rotation completed"
    endscript
}
```

Use `sharedscripts` when a script should run once for a group of matching log files rather than once for each file.

# 🗁 Testing Logrotate Configuration

Before applying a configuration, test it.

**Check Configuration Syntax**

```bash
sudo logrotate --debug /etc/logrotate.d/myapp
```

Debug mode displays what logrotate would do without changing log files or updating its state file.

**Force Rotation**

```bash
sudo logrotate --force /etc/logrotate.d/myapp
```

This forces rotation for testing.

Use it carefully on production systems because it can rotate active logs immediately.

**Run Verbose Mode**

```bash
sudo logrotate --verbose /etc/logrotate.d/myapp
```

Verbose mode displays processing information.

**Inspect Rotation State**

```bash
sudo cat /var/lib/logrotate/status
```

The state file records the last rotation dates for managed logs.

# 🗁 Scheduling Log Rotation

Logrotate is commonly scheduled through systemd timers or cron.

Inspect the systemd timer:

```bash
systemctl status logrotate.timer
```

Inspect its schedule:

```bash
systemctl list-timers logrotate.timer
```

On systems using cron:

```bash
ls -lah /etc/cron.daily/
```

Some distributions use systemd timers instead of traditional cron jobs.

For hourly rotation, configuring `hourly` alone is not sufficient. The logrotate process must also be invoked hourly.

# 🗁 Log Rotation for Docker Containers

Docker containers can generate large amounts of output through standard output and standard error.

Docker's `json-file` logging driver can use built-in rotation options.

Example:

```bash
docker run -d \
  --name web-app \
  --log-driver=json-file \
  --log-opt max-size=10m \
  --log-opt max-file=5 \
  nginx
```

Explanation:

* `max-size=10m` limits the size of an individual log file to approximately 10 MB.
* `max-file=5` retains up to five log files, including the active file.

A daemon-wide configuration can be defined in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

Restart Docker after changing daemon configuration:

```bash
sudo systemctl restart docker
```

Changing the default logging configuration does not automatically update existing containers. Recreate containers to apply the new logging configuration.

Docker's `local` logging driver also provides automatic log rotation and is another useful option for local container logging.

# 🗁 Log Rotation for Kubernetes

Kubernetes manages container log rotation through the container runtime and kubelet.

Important kubelet settings include:

| Setting | Purpose |
|---|---|
| `containerLogMaxSize` | Maximum size of a container log file before rotation |
| `containerLogMaxFiles` | Maximum number of container log files retained |
| `containerLogMonitorInterval` | Interval for checking container log files for rotation |

Example kubelet configuration:

```yaml
containerLogMaxSize: 10Mi
containerLogMaxFiles: 5
containerLogMonitorInterval: 10s
```

These settings are configured at the node level and depend on the Kubernetes distribution and kubelet configuration management.

Kubernetes log rotation is distinct from application-level log rotation. Applications writing directly to custom files inside containers may require their own rotation strategy.

# 🗁 Log Retention Policies

Log rotation and log retention work together.

Rotation creates separate historical files, while retention determines how long those files remain available.

Example:

| Log Type | Rotation | Retention |
|---|---|---|
| Application Logs | Daily | 14 days |
| Nginx Access Logs | Daily | 30 days |
| Debug Logs | Daily | 3 days |
| Security Logs | Daily | 90 days |
| Audit Logs | Policy-based | According to compliance requirements |

Retention decisions should consider:

* Disk capacity.
* Troubleshooting requirements.
* Security investigations.
* Legal and compliance obligations.
* Backup requirements.
* Data sensitivity.

Retention periods should be explicitly documented and enforced.

# 🗁 Common Log Rotation Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Logs are not rotating | Scheduler is not running | Check cron or systemd timer |
| Rotation happens too frequently | Incorrect size or time condition | Review configuration |
| Disk usage remains high | Too many retained files | Adjust retention policy |
| Application stops logging | Application still writes to an old file descriptor | Configure log reopening |
| Missing log records | Race condition with `copytruncate` | Use native log reopening |
| Permission errors | Incorrect ownership or permissions | Review `create` and `su` |
| Compressed logs are missing | Compression or script failure | Inspect logrotate output |
| Wrong files are rotated | Incorrect wildcard pattern | Verify file matching |
| Container logs grow indefinitely | Rotation settings are missing | Configure the Docker logging driver |

# 🗁 Log Rotation Best Practices

* Configure rotation for every actively growing log file.
* Use size-based limits for high-volume applications.
* Use time-based rotation for predictable retention.
* Combine time and size conditions where appropriate.
* Compress older logs to reduce storage usage.
* Define explicit retention policies.
* Prefer application-supported log reopening over `copytruncate`.
* Verify ownership and permissions after rotation.
* Test configurations before deploying them.
* Monitor disk usage and rotation failures.
* Configure Docker and Kubernetes log rotation separately from application-managed files.
* Ensure important logs are backed up or forwarded before local deletion.
* Avoid retaining sensitive information longer than necessary.

# 🗁 Key Takeaways

* Log rotation prevents log files from growing indefinitely.
* Logrotate is a common Linux utility for automated rotation.
* Rotation can be based on time, size, or both.
* Compression reduces historical log storage requirements.
* Retention policies control how many old files remain.
* Applications may need to reopen log files after rotation.
* Docker and Kubernetes provide separate mechanisms for container log rotation.
* Scheduling, permissions, and monitoring are essential for reliable log management.

# Journald

Journald is the logging system provided by `systemd` on many Linux distributions. It collects, stores, and manages log messages from the Linux kernel, system services, applications, and other system components.

Its primary command-line interface is `journalctl`, which allows administrators and developers to inspect, filter, search, and analyze system logs.

Unlike traditional logging systems that primarily write plain-text messages into individual files, journald can store logs in a structured binary journal format with metadata attached to each entry.

# 🗁 What Is systemd-journald?

`systemd-journald` is a system service responsible for collecting and managing journal records.

It receives messages from several sources:

* Linux kernel messages.
* System services managed by systemd.
* Applications using the systemd journal API.
* Standard output and standard error streams of systemd services.
* Syslog-compatible messages.
* Audit-related records when supported and configured.

The service collects these records and stores them in the system journal.

```text
Linux Kernel ──────────┐
System Services ───────┤
Applications ──────────┤
Standard Output ───────┼──> systemd-journald
Syslog Messages ───────┘          |
                                  v
                           Journal Storage
                                  |
                                  v
                              journalctl
```

# 🗁 Journald Architecture

Journald is integrated with the systemd service manager.

When a systemd-managed service writes messages to standard output or standard error, systemd can connect those streams to journald.

```mermaid
flowchart TD
    A["Linux Kernel"] --> E["systemd-journald"]
    B["System Services"] --> E
    C["Applications"] --> E
    D["Syslog Interface"] --> E
    E --> F["Journal Storage"]
    F --> G["journalctl"]
    G --> H["System Administrator"]
```

The journal stores structured records containing both the log message and associated metadata.

# 🗁 Journald vs. Traditional Logging

Traditional Linux logging often relies on text files managed by tools such as rsyslog.

Journald uses a structured journal format.

| Feature | Journald | Traditional Text Logging |
|---|---|---|
| Storage Format | Binary journal | Plain text |
| Metadata | Structured fields | Often embedded in text |
| Search | Field-based filtering | Text search tools |
| Service Integration | Native systemd integration | Usually syslog-based |
| Persistence | Configurable | Usually file-based |
| Rotation | Built-in journal management | Often logrotate |
| Main Tool | `journalctl` | `grep`, `less`, `tail` |

Both approaches can coexist. For example, rsyslog can receive messages from journald and write them into traditional log files.

# 🗁 Checking Journald Status

Check whether the journald service is running:

```bash
systemctl status systemd-journald
```

Check whether it is enabled:

```bash
systemctl is-enabled systemd-journald
```

Inspect recent service messages:

```bash
journalctl -u systemd-journald
```

Display journal disk usage:

```bash
journalctl --disk-usage
```

# 🗁 Introduction to journalctl

`journalctl` is the primary command-line utility for reading journal records.

Display all available journal entries:

```bash
journalctl
```

Display the most recent entries:

```bash
journalctl -n 20
```

Follow new log messages in real time:

```bash
journalctl -f
```

Display logs in reverse chronological order:

```bash
journalctl -r
```

Display messages without pagination:

```bash
journalctl --no-pager
```

Display only the latest 50 entries:

```bash
journalctl -n 50 --no-pager
```

# 🗁 Viewing Logs by Time

Journald supports filtering records by time.

Display logs from the current boot:

```bash
journalctl -b
```

Display logs from the previous boot:

```bash
journalctl -b -1
```

Display logs from the last hour:

```bash
journalctl --since "1 hour ago"
```

Display logs from today:

```bash
journalctl --since today
```

Display logs from a specific time:

```bash
journalctl --since "2026-11-29 08:00:00"
```

Display logs within a time range:

```bash
journalctl \
  --since "2026-11-29 08:00:00" \
  --until "2026-11-29 12:00:00"
```

These filters use the system's local time unless a timezone is explicitly specified.

# 🗁 Viewing Logs by Service

The `-u` option filters records by systemd unit.

Display Nginx logs:

```bash
journalctl -u nginx
```

Display Docker logs:

```bash
journalctl -u docker
```

Display PostgreSQL logs:

```bash
journalctl -u postgresql
```

Follow a service's logs:

```bash
journalctl -u nginx -f
```

Display service logs from the current boot:

```bash
journalctl -u nginx -b
```

Filter a service by time:

```bash
journalctl -u nginx --since "30 minutes ago"
```

A unit name must match the actual service or unit installed on the system.

# 🗁 Viewing Logs by Priority

Journald supports standard syslog severity levels.

| Priority | Name | Meaning |
|---|---|---|
| 0 | Emergency | System is unusable |
| 1 | Alert | Immediate action required |
| 2 | Critical | Critical condition |
| 3 | Error | Error condition |
| 4 | Warning | Warning condition |
| 5 | Notice | Normal but significant condition |
| 6 | Informational | Informational message |
| 7 | Debug | Debugging information |

Display error messages and more severe priorities:

```bash
journalctl -p err
```

Display warnings and more severe priorities:

```bash
journalctl -p warning
```

Display only critical messages:

```bash
journalctl -p crit
```

Display informational messages:

```bash
journalctl -p info
```

Priority filters include the selected priority and more severe levels.

# 🗁 Kernel Logs

Journald can collect Linux kernel messages.

Display kernel logs:

```bash
journalctl -k
```

Display kernel messages from the current boot:

```bash
journalctl -k -b
```

Follow kernel logs:

```bash
journalctl -k -f
```

This is useful for investigating:

* Hardware errors.
* Driver problems.
* Memory-related messages.
* Storage device failures.
* Network interface issues.
* Kernel warnings.

Traditional kernel log inspection can also use `dmesg`.

# 🗁 Structured Journal Fields

Journal records contain structured metadata in addition to the message text.

Common fields include:

| Field | Description |
|---|---|
| `MESSAGE` | Log message content |
| `PRIORITY` | Severity level |
| `SYSLOG_IDENTIFIER` | Application or process identifier |
| `_SYSTEMD_UNIT` | Systemd unit associated with the record |
| `_PID` | Process ID |
| `_UID` | User ID |
| `_GID` | Group ID |
| `_HOSTNAME` | Hostname |
| `_BOOT_ID` | Identifier of the system boot |
| `__REALTIME_TIMESTAMP` | Timestamp in realtime clock representation |

Fields beginning with an underscore are generally trusted metadata added by journald or the system. Other fields may be supplied by applications.

Structured fields make it possible to filter records without searching only their message text.

# 🗁 Filtering by Journal Fields

Display logs for a particular systemd unit:

```bash
journalctl _SYSTEMD_UNIT=nginx.service
```

Display logs from a specific process ID:

```bash
journalctl _PID=1234
```

Display logs for a particular executable:

```bash
journalctl _EXE=/usr/sbin/nginx
```

Display logs for a particular user ID:

```bash
journalctl _UID=1000
```

Combine filters:

```bash
journalctl \
  _SYSTEMD_UNIT=nginx.service \
  PRIORITY=3
```

Multiple different field matches are generally combined using logical AND. Repeated matches for the same field can be combined using logical OR.

# 🗁 Searching Log Messages

Use `grep` with journal output when searching message content.

Search for an error:

```bash
journalctl | grep -i "error"
```

Search within a service:

```bash
journalctl -u nginx | grep -i "failed"
```

Search recent application logs:

```bash
journalctl -u myapp -n 200 | grep "database"
```

For field-based filtering, use journalctl options rather than relying exclusively on text matching.

# 🗁 Output Formats

Journald supports several output formats.

Default human-readable output:

```bash
journalctl
```

Short output:

```bash
journalctl -o short
```

Verbose output with journal metadata:

```bash
journalctl -o verbose
```

JSON output:

```bash
journalctl -o json
```

Pretty JSON output:

```bash
journalctl -o json-pretty
```

Export format:

```bash
journalctl -o export
```

The JSON output is useful for integrating journal records with scripts and external log processing tools.

Example:

```bash
journalctl -u nginx -o json-pretty -n 1
```

# 🗁 Persistent and Volatile Storage

Journald can store records in persistent or volatile storage.

**Persistent Storage**

Persistent journals are stored under:

```text
/var/log/journal/
```

They can survive system reboots.

**Volatile Storage**

Volatile journals are stored under:

```text
/run/log/journal/
```

They are generally lost when the system reboots because `/run` is temporary runtime storage.

The storage mode is controlled through journald configuration.

Inspect the configuration:

```bash
cat /etc/systemd/journald.conf
```

Example:

```ini
[Journal]
Storage=persistent
```

Common `Storage` values:

| Value | Behavior |
|---|---|
| `volatile` | Store journals in `/run/log/journal/` |
| `persistent` | Store journals under `/var/log/journal/`, with runtime fallback when needed |
| `auto` | Use persistent storage when the persistent journal directory exists; otherwise use volatile storage |
| `none` | Do not store journal records |

For persistent storage, create the directory if necessary:

```bash
sudo mkdir -p /var/log/journal
```

Apply directory ownership and permissions using the systemd utility:

```bash
sudo systemd-tmpfiles --create --prefix /var/log/journal
```

Restart journald after configuration changes:

```bash
sudo systemctl restart systemd-journald
```

Verify disk usage:

```bash
journalctl --disk-usage
```

# 🗁 Journald Storage Management

Journal storage can grow over time.

Journald provides options for limiting disk usage.

Example configuration:

```ini
[Journal]
SystemMaxUse=1G
SystemKeepFree=2G
SystemMaxFileSize=100M
MaxRetentionSec=30day
```

Explanation:

| Setting | Purpose |
|---|---|
| `SystemMaxUse` | Maximum disk space for persistent journal files |
| `SystemKeepFree` | Minimum free disk space journald attempts to preserve |
| `SystemMaxFileSize` | Maximum size of an individual persistent journal file |
| `MaxRetentionSec` | Maximum time to retain journal records |

These settings have corresponding runtime-journal variants such as `RuntimeMaxUse` and `RuntimeKeepFree`.

Actual usage is also affected by journal rotation, available disk space, and the interaction between configured limits.

# 🗁 Vacuuming Old Journal Records

Journald provides vacuum commands for removing archived journal files.

Remove archived journals older than 30 days:

```bash
sudo journalctl --vacuum-time=30d
```

Limit archived journal storage to 500 MB:

```bash
sudo journalctl --vacuum-size=500M
```

Keep a limited number of archived journal files:

```bash
sudo journalctl --vacuum-files=10
```

These commands remove archived journal files. Active journal files are not necessarily reduced by vacuuming alone.

Use storage configuration settings to control ongoing journal growth.

# 🗁 Troubleshooting with Journald

Journald is especially useful when diagnosing Linux service and infrastructure failures.

**Service Failed to Start**

```bash
journalctl -u nginx -b
```

Inspect the latest service errors.

**System Rebooted Unexpectedly**

```bash
journalctl -b -1
```

Inspect messages from the previous boot, provided the journal was retained persistently.

**Disk Space Problems**

```bash
journalctl --disk-usage
```

Check journal storage consumption.

**Kernel Hardware Errors**

```bash
journalctl -k -p err
```

Inspect kernel error messages.

**Application Crashes**

```bash
journalctl -u myapp --since "1 hour ago"
```

Review recent application service logs.

# 🗁 Integrating Journald with Rsyslog

Some environments use journald for collection and rsyslog for traditional log-file management or remote forwarding.

A common architecture is:

```text
Applications
     |
     v
systemd-journald
     |
     v
   rsyslog
     |
     +----> /var/log/syslog
     |
     +----> Remote Syslog Server
```

Rsyslog can receive messages through its journal input module when configured appropriately.

Example rsyslog configuration:

```text
module(load="imjournal" StateFile="imjournal.state")

*.* action(
    type="omfwd"
    target="192.168.1.100"
    port="514"
    protocol="tcp"
)
```

This example reads journal messages and forwards them to a remote syslog receiver over TCP.

The receiver must be configured to accept the selected protocol and port. Avoid configuring multiple overlapping ingestion paths that forward the same records twice.

# 🗁 Journald in Docker and Kubernetes

Journald can also participate in container logging architectures.

Docker supports the `journald` logging driver.

Example:

```bash
docker run -d \
  --name web-app \
  --log-driver=journald \
  nginx
```

Inspect container logs:

```bash
journalctl CONTAINER_NAME=web-app
```

The available container metadata fields depend on Docker and its logging integration.

In Kubernetes environments, systemd-based nodes may use journald for system and kubelet logs, while container application logs are often collected from runtime log files.

A node-level logging agent can collect both sources and forward them to a centralized logging platform.

# 🗁 Security and Access Control

Journal records can contain sensitive information, including application details, user identifiers, and operational metadata.

Important security practices include:

* Restrict access to journal records.
* Use appropriate Linux group permissions.
* Avoid logging passwords and authentication tokens.
* Protect persistent journal directories.
* Limit retention according to data policies.
* Forward sensitive logs over encrypted connections.
* Review access to administrative journal commands.

Check journal-related group membership:

```bash
getent group systemd-journal
```

Users with appropriate permissions or membership in configured journal access groups may be able to read system logs.

# 🗁 Journald Best Practices

* Enable persistent storage when logs must survive reboots.
* Configure journal size and retention limits.
* Use `journalctl -u` for service-specific troubleshooting.
* Use `journalctl -b` to investigate boot-related problems.
* Filter by priority and structured fields.
* Use JSON output when integrating journal data with automation.
* Monitor journal disk usage.
* Restrict access to sensitive log records.
* Avoid duplicate forwarding through multiple ingestion paths.
* Integrate journald with centralized logging where infrastructure-wide analysis is required.
* Verify journal persistence and recovery behavior during system maintenance.

# 🗁 Key Takeaways

* Journald is the structured logging system integrated with systemd.
* `systemd-journald` collects messages from the kernel, services, and applications.
* `journalctl` is the primary command-line interface for inspecting logs.
* Journal records contain structured metadata that supports field-based filtering.
* Persistent storage preserves journal records across reboots.
* Journald provides built-in storage limits and vacuum operations.
* It can integrate with rsyslog and centralized logging systems.
* Proper retention, access control, and storage configuration are essential for reliable Linux logging.

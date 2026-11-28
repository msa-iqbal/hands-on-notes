# Linux Variable Data Directory (`/var`)

The `/var` directory contains variable data that changes during normal system operation. Unlike `/etc`, which primarily stores configuration, `/var` stores operational data generated and maintained by the operating system, services, and applications.

Examples include:

* System and application logs.
* Package manager databases.
* Application caches.
* Mail queues.
* Print queues.
* Temporary runtime data.
* Service databases and persistent state.
* Website content and application data.

Understanding `/var` is essential for Linux system administration, troubleshooting, monitoring, and storage management.

# 🗁 Understanding `/var`

### 🖆 What Is `/var`?

`/var` is a standard Linux directory for variable data.

Its contents frequently change while the system is running.

Typical structure:

```text
/var/
├── cache/
├── lib/
├── local/
├── lock/
├── log/
├── mail/
├── opt/
├── run/
├── spool/
├── tmp/
└── www/
```

The exact directory structure depends on the Linux distribution and installed applications.

### 🖆 Why Is `/var` Important?

Linux services continuously generate and update operational data.

For example:

| Activity | Typical location |
|---|---|
| System logging | `/var/log/` |
| Package manager state | `/var/lib/` |
| Downloaded package cache | `/var/cache/` |
| Scheduled task output | `/var/spool/` |
| Website content | `/var/www/` |
| Temporary application data | `/var/tmp/` |
| Runtime state | `/run/` or historically `/var/run/` |

If `/var` runs out of disk space, important services may fail, logging may stop, package operations may become unavailable, and applications may malfunction.

### 🖆 `/var` vs `/etc`

| Characteristic | `/etc` | `/var` |
|---|---|---|
| Primary purpose | Configuration | Variable operational data |
| Typical contents | Configuration files | Logs, caches, state |
| Change frequency | Usually lower | Often high |
| Examples | `/etc/ssh/` | `/var/log/` |
| Main concern | Configuration correctness | Storage and data management |

### 🖆 Persistent vs Temporary Data

Not all data under `/var` has the same lifetime.

**Persistent variable data:**

* Application databases.
* Package manager state.
* System logs.
* Mail queues.

**Regenerable or temporary data:**

* Application caches.
* Temporary files.
* Some runtime information.

The directory name alone does not determine whether data can safely be deleted. Its purpose and the application managing it must be understood first.

# 🗁 Important Directories Under `/var`

### 🖆 `/var/log/` — System and Application Logs

The `/var/log/` directory stores system and application log files.

Typical structure:

```text
/var/log/
├── auth.log
├── syslog
├── kern.log
├── boot.log
├── dpkg.log
├── alternatives.log
├── nginx/
├── apache2/
└── journal/
```

The actual filenames vary by distribution and logging configuration.

Common logs:

| File or directory | Purpose |
|---|---|
| `syslog` | General system messages on systems using traditional syslog |
| `auth.log` | Authentication and authorization events on some distributions |
| `kern.log` | Kernel-related messages on some distributions |
| `boot.log` | Boot-related messages |
| `dpkg.log` | Debian package management activity |
| `nginx/` | Nginx application logs |
| `apache2/` | Apache HTTP Server logs |
| `journal/` | Persistent systemd journal data, when configured |

Inspect log files:

```bash
sudo ls -lah /var/log/
```

Read a log:

```bash
sudo less /var/log/syslog
```

Display recent lines:

```bash
sudo tail -n 50 /var/log/syslog
```

Follow a log in real time:

```bash
sudo tail -f /var/log/syslog
```

Some systems primarily use the systemd journal instead of traditional text log files.

Inspect journal entries:

```bash
sudo journalctl
```

Show recent messages:

```bash
sudo journalctl -n 50
```

Follow new messages:

```bash
sudo journalctl -f
```

Inspect logs from a particular service:

```bash
sudo journalctl -u nginx
```

### 🖆 `/var/lib/` — Application State

The `/var/lib/` directory stores persistent state information used by applications and services.

Typical structure:

```text
/var/lib/
├── apt/
├── dpkg/
├── systemd/
├── docker/
├── mysql/
├── postgresql/
└── nginx/
```

Examples:

| Directory | Purpose |
|---|---|
| `/var/lib/apt/` | APT package manager state |
| `/var/lib/dpkg/` | Debian package database |
| `/var/lib/systemd/` | systemd-managed persistent state |
| `/var/lib/docker/` | Docker-managed data |
| `/var/lib/mysql/` | MySQL database files on applicable installations |
| `/var/lib/postgresql/` | PostgreSQL database cluster data on applicable installations |

Inspect application state:

```bash
sudo ls -lah /var/lib/
```

Check the size of individual directories:

```bash
sudo du -sh /var/lib/*
```

**Important:** Application state can contain databases and other critical information. Do not delete files from `/var/lib` without understanding the application that owns them.

### 🖆 `/var/cache/` — Application Cache

The `/var/cache/` directory stores cached data that applications can regenerate or retrieve again.

Typical examples:

```text
/var/cache/
├── apt/
├── fontconfig/
├── man/
└── application/
```

Inspect cache usage:

```bash
sudo du -sh /var/cache/*
```

On Debian-based distributions, inspect APT cache usage:

```bash
sudo du -sh /var/cache/apt/
```

Remove downloaded package archives through APT:

```bash
sudo apt clean
```

Remove obsolete package archives:

```bash
sudo apt autoclean
```

Use application-specific cleanup commands whenever available instead of manually deleting cache directories.

### 🖆 `/var/spool/` — Queued Work and Spool Data

The `/var/spool/` directory stores data waiting to be processed by services.

Examples include:

* Print jobs.
* Mail queues.
* Scheduled task data.
* Other queued service operations.

Typical structure:

```text
/var/spool/
├── cron/
├── cups/
├── mail/
├── postfix/
└── at/
```

The actual directories depend on installed services.

Inspect spool directories:

```bash
sudo ls -lah /var/spool/
```

Spool data may represent work that has not yet completed. Removing it indiscriminately can interrupt printing, mail delivery, or scheduled operations.

### 🖆 `/var/tmp/` — Temporary Files

The `/var/tmp/` directory stores temporary files that are generally expected to survive longer than files in `/tmp`.

Inspect it:

```bash
ls -lah /var/tmp/
```

Compare the two locations:

| Directory | Typical lifetime |
|---|---|
| `/tmp/` | Temporary files, often cleaned during boot or by periodic cleanup |
| `/var/tmp/` | Temporary files generally preserved across reboots |

Actual cleanup behavior depends on distribution configuration and system policies.

### 🖆 `/var/www/` — Website Content

The `/var/www/` directory is commonly used to store web server document roots and website files.

Example:

```text
/var/www/
├── html/
│   └── index.html
├── example.com/
│   └── public/
└── application/
```

Inspect website files:

```bash
sudo ls -lah /var/www/
```

Create a simple test page:

```bash
sudo mkdir -p /var/www/example
sudo nano /var/www/example/index.html
```

Example HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Linux Web Server</title>
</head>
<body>
    <h1>Welcome to My Linux Server</h1>
</body>
</html>
```

The web server must be configured to serve the relevant directory.

The directory `/var/www/` is a common convention, not a mandatory location for every web application.

### 🖆 `/var/mail/` — Local Mail Storage

The `/var/mail/` directory commonly stores local user mailbox files.

Example:

```text
/var/mail/
├── root
├── alice
└── bob
```

Inspect it:

```bash
sudo ls -lah /var/mail/
```

Mail storage format and location depend on the mail delivery system and its configuration.

### 🖆 `/var/local/` — Variable Data for Locally Installed Software

The `/var/local/` directory is intended for variable data associated with software installed locally by the system administrator.

Inspect it:

```bash
ls -lah /var/local/
```

It is less commonly populated on modern desktop and server installations.

### 🖆 `/var/opt/` — Variable Data for Optional Software

The `/var/opt/` directory is intended for variable data associated with software under `/opt`.

For example:

```text
/opt/vendor/application/
/var/opt/vendor/application/
```

The software files and operational data are kept separate.

### 🖆 `/var/run/` — Runtime State Compatibility Path

Historically, `/var/run/` stored runtime information such as:

* Process ID files.
* Service state files.
* Runtime sockets.
* Other temporary service information.

On modern systemd-based Linux systems, `/var/run/` is commonly a symbolic link to `/run/`.

Inspect it:

```bash
ls -ld /var/run
readlink -f /var/run
```

Modern applications should generally use `/run/` for runtime state.

# 🗁 Runtime Data and `/run`

### 🖆 Understanding `/run/`

`/run/` is a top-level Linux directory used for volatile runtime data.

Typical structure:

```text
/run/
├── lock/
├── systemd/
├── user/
├── nginx/
├── sshd.pid
└── application/
```

It commonly contains:

* PID files.
* Unix domain sockets.
* Service runtime directories.
* Lock files.
* Runtime state information.

Inspect runtime data:

```bash
ls -lah /run/
```

### 🖆 `/run` vs `/var/run`

On many modern distributions:

```text
/var/run -> /run
```

Verify:

```bash
ls -ld /var/run
```

The distinction is primarily historical and compatibility-related.

### 🖆 Runtime Data vs Persistent State

| Location | Data type | Expected lifetime |
|---|---|---|
| `/run/` | Runtime state | Usually until reboot |
| `/var/lib/` | Persistent application state | Across reboots |
| `/var/log/` | Logs | Depends on retention policy |
| `/var/cache/` | Cache | Until application cleanup or regeneration |

For example, a running service may keep its PID file under `/run/`, while its database remains under `/var/lib/`.

# 🗁 Managing `/var` Storage

### 🖆 Check Filesystem Usage

Check overall filesystem usage:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Inode exhaustion can prevent file creation even when disk capacity remains available.

### 🖆 Identify Large Directories

Find the largest directories under `/var`:

```bash
sudo du -h --max-depth=1 /var | sort -hr
```

Inspect a specific directory:

```bash
sudo du -sh /var/log/
sudo du -sh /var/lib/
sudo du -sh /var/cache/
```

### 🖆 Find Large Files

Find files larger than 100 MB:

```bash
sudo find /var -type f -size +100M -print
```

Display their sizes:

```bash
sudo find /var -type f -size +100M -exec du -h {} \;
```

### 🖆 Find Old Files

Find files in `/var/tmp` that have not been modified for 30 days:

```bash
sudo find /var/tmp -type f -mtime +30 -print
```

Review the results before removing anything.

### 🖆 Clean APT Package Cache

On Debian-based distributions:

```bash
sudo apt clean
```

Remove package archives that are no longer downloadable or useful:

```bash
sudo apt autoclean
```

Remove automatically installed packages that are no longer required:

```bash
sudo apt autoremove
```

Review package removal proposals before confirming.

### 🖆 Manage systemd Journal Storage

Inspect journal disk usage:

```bash
sudo journalctl --disk-usage
```

Remove archived journal entries older than 30 days:

```bash
sudo journalctl --vacuum-time=30d
```

Limit archived journal storage:

```bash
sudo journalctl --vacuum-size=500M
```

These commands manage journal retention; they do not replace a complete logging and retention policy.

### 🖆 Configure Log Rotation

`logrotate` manages log rotation, compression, and retention.

Common locations:

```text
/etc/logrotate.conf
/etc/logrotate.d/
```

Inspect the main configuration:

```bash
cat /etc/logrotate.conf
```

Inspect application-specific rules:

```bash
ls -lah /etc/logrotate.d/
```

Test configuration without making changes:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation when appropriate:

```bash
sudo logrotate -f /etc/logrotate.conf
```

Forced rotation should be used carefully because it can affect active log files and service behavior.

# 🗁 Troubleshooting `/var`

### 🖆 Disk Space Exhaustion

A full `/var` filesystem can cause:

* Logging failures.
* Database write failures.
* Package installation errors.
* Service startup failures.
* Application instability.

Check filesystem usage:

```bash
df -h /var
```

Find large directories:

```bash
sudo du -h --max-depth=1 /var | sort -hr
```

Investigate the largest consumers before cleanup.

### 🖆 Inode Exhaustion

A filesystem can run out of inodes while still having free disk space.

Check inode usage:

```bash
df -i /var
```

Find directories containing many files:

```bash
sudo find /var -xdev -type f -printf '%h\n' |
    sort |
    uniq -c |
    sort -nr |
    head -20
```

This helps identify directories with unusually large file counts.

### 🖆 Logs Growing Too Quickly

Inspect large log files:

```bash
sudo find /var/log -type f -exec du -h {} + |
    sort -hr |
    head -20
```

Check journal usage:

```bash
sudo journalctl --disk-usage
```

Investigate repeated errors, excessive debug logging, or incorrect log rotation configuration.

### 🖆 Service Cannot Write to `/var`

Inspect ownership and permissions:

```bash
sudo ls -ld /var/lib/application
sudo ls -lah /var/lib/application/
```

Check the service identity:

```bash
systemctl show application.service -p User -p Group
```

Check logs:

```bash
sudo journalctl -u application.service -n 100
```

A service may fail because of incorrect ownership, insufficient permissions, filesystem restrictions, or a full filesystem.

### 🖆 Deleted Files Still Consume Disk Space

A process can continue holding a deleted file open.

The file disappears from its directory, but its disk space may not be released until the process closes the file.

Find open deleted files:

```bash
sudo lsof +L1
```

Identify the responsible process and determine an appropriate way to restart or reload it.

### 🖆 Database Storage Problems

Database files under `/var/lib/` may consume substantial storage.

Inspect database storage:

```bash
sudo du -sh /var/lib/mysql/
sudo du -sh /var/lib/postgresql/
```

These paths are examples and may not exist on the system.

Use database-specific backup, maintenance, and cleanup tools. Never remove database files directly to free space.

# 🗁 `/var` in Software Development and Server Architecture

### 🖆 Web Application Deployment

A Linux server may separate an application's components like this:

```text
/opt/myapp/                 Application installation
/etc/myapp/                 Configuration
/var/lib/myapp/             Persistent application state
/var/log/myapp/             Application logs
/run/myapp/                 Runtime files
/var/cache/myapp/           Cache
```

This layout separates application binaries, configuration, persistent state, logs, and temporary runtime information.

### 🖆 Database Server Storage

Database servers often store their data under `/var/lib/`.

For example:

```text
/var/lib/postgresql/
/var/lib/mysql/
```

Database storage should be managed through database administration tools and appropriate backup procedures.

### 🖆 Container Storage

Container engines may store images, writable layers, volumes, and metadata under `/var/lib/`.

For Docker, a common location is:

```text
/var/lib/docker/
```

Inspect Docker disk usage:

```bash
docker system df
```

Inspect volumes:

```bash
docker volume ls
```

Inspect container storage configuration:

```bash
docker info --format '{{.DockerRootDir}}'
```

Do not manually delete Docker-managed storage files. Use Docker commands to manage images, containers, and volumes.

### 🖆 Application Logging Strategy

Applications should produce logs that can be managed by the operating system or their logging platform.

A good logging strategy includes:

* Appropriate log levels.
* Structured logging where useful.
* Log rotation.
* Retention policies.
* Centralized log collection.
* Monitoring and alerting.
* Protection of sensitive information.

Application logs should not grow without limits.

### 🖆 Backup Strategy for `/var`

Not every directory under `/var` requires the same backup strategy.

| Directory | Backup consideration |
|---|---|
| `/var/lib/` | Often critical; use application-aware backups |
| `/var/log/` | Retain according to audit and troubleshooting requirements |
| `/var/cache/` | Usually regenerable |
| `/var/spool/` | Depends on queued work and service requirements |
| `/var/www/` | Back up website content and deployment assets |
| `/var/tmp/` | Usually excluded unless application requirements demand it |

Database backups should use database-aware methods rather than relying exclusively on copying live database files.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/var`

Run:

```bash
ls -lah /var
find /var -maxdepth 1 -type d
```

Identify the purpose of at least eight directories.

### 🖆 Exercise: Inspect Log Files

Run:

```bash
sudo ls -lah /var/log/
sudo du -sh /var/log/
sudo journalctl -n 20
```

Identify which logging mechanisms are available on your distribution.

### 🖆 Exercise: Analyze Disk Usage

Run:

```bash
df -h
df -i
sudo du -h --max-depth=1 /var | sort -hr
```

Record the largest directory and explain why it may be consuming storage.

### 🖆 Exercise: Inspect Application State

Run:

```bash
sudo ls -lah /var/lib/
sudo du -sh /var/lib/*
```

Identify the directories belonging to installed services.

### 🖆 Exercise: Inspect Cache Usage

Run:

```bash
sudo du -sh /var/cache/*
```

On Debian-based systems, inspect APT cache usage:

```bash
sudo apt clean
sudo du -sh /var/cache/apt/
```

Compare the reported size before and after cleanup.

### 🖆 Exercise: Inspect Runtime Data

Run:

```bash
ls -lah /run/
ls -ld /var/run
readlink -f /var/run
```

Explain the difference between runtime information and persistent application state.

### 🖆 Exercise: Inspect Log Rotation

Run:

```bash
cat /etc/logrotate.conf
ls -lah /etc/logrotate.d/
sudo logrotate -d /etc/logrotate.conf
```

Identify at least three log rotation directives.

### 🖆 Exercise: Create a `/var` Storage Report

Create `var-report.sh`:

```bash
#!/usr/bin/env bash

echo "Linux /var Storage Report"
echo "========================="

echo
echo "Filesystem Usage:"
df -h /var

echo
echo "Inode Usage:"
df -i /var

echo
echo "Directory Sizes:"
sudo du -h --max-depth=1 /var | sort -hr

echo
echo "Largest Log Files:"
sudo find /var/log -type f -exec du -h {} + 2>/dev/null |
    sort -hr |
    head -10
```

Make it executable:

```bash
chmod +x var-report.sh
```

Run it:

```bash
./var-report.sh
```

Review the report and identify potential storage concerns.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of `/var`?
2. What is the difference between `/etc` and `/var`?
3. What kind of information is stored under `/var/log/`?
4. What is the purpose of `/var/lib/`?
5. How is `/var/cache/` different from `/var/lib/`?
6. What is stored under `/var/spool/`?
7. What is the difference between `/tmp/` and `/var/tmp/`?
8. Why is `/var/www/` commonly used?
9. What is the purpose of `/var/run/`?
10. What is the relationship between `/var/run/` and `/run/`?
11. Which command displays filesystem usage?
12. How can you identify large directories under `/var`?
13. What is inode exhaustion?
14. How does `logrotate` help manage logs?
15. How can you inspect systemd journal disk usage?
16. Why should files under `/var/lib/` not be deleted indiscriminately?
17. Why might deleted files continue consuming disk space?
18. How can you identify open deleted files?
19. Why should database storage be backed up using database-aware tools?
20. Which `/var` directories are commonly important in a web application deployment?

# 🗁 Key Takeaways

* `/var` stores variable data generated and maintained by the operating system and applications.
* `/var/log/` contains system and application logs.
* `/var/lib/` stores persistent application state.
* `/var/cache/` stores regenerable cached data.
* `/var/spool/` stores queued work.
* `/var/tmp/` stores temporary files generally expected to survive longer than `/tmp/`.
* `/var/www/` commonly stores website content.
* `/var/run/` is commonly a compatibility link to `/run/`.
* `/run/` stores volatile runtime information.
* `df`, `du`, `find`, and `lsof` are useful for diagnosing storage problems.
* `logrotate` and `journalctl` help manage log storage.
* Database and container storage must be managed using their respective administration tools.
* Monitoring `/var` capacity and inode usage helps prevent service interruptions.
* Backup policies should distinguish persistent state from regenerable data.

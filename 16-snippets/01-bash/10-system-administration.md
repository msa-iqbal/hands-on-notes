# Bash System Administration

Bash is widely used for Linux system administration, automation, maintenance, monitoring, and troubleshooting.

System administrators use Bash scripts to inspect system resources, manage users and permissions, control services, monitor processes, manage storage, review logs, and automate routine maintenance tasks.

This document covers practical Bash commands and reusable scripts for common Linux system administration tasks.

# 🗁 System Information

Use standard Linux commands to inspect the operating system and hardware.

**Display kernel information:**

```bash
uname -a
```

**Display the kernel version:**

```bash
uname -r
```

**Display operating system information:**

```bash
cat /etc/os-release
```

**Display system hostname:**

```bash
hostnamectl
```

**Display system architecture:**

```bash
uname -m
```

**Display system uptime:**

```bash
uptime
```

**Display the current date and time:**

```bash
date
```

**Display the system's boot time:**

```bash
who -b
```

**Display logged-in users:**

```bash
who
```

**Display detailed login information:**

```bash
w
```

# 🗁 Check CPU Information

The `/proc/cpuinfo` file contains information about available processors.

**Display CPU information:**

```bash
lscpu
```

**Display processor details:**

```bash
cat /proc/cpuinfo
```

**Display the number of logical processors:**

```bash
nproc
```

**Display CPU load averages:**

```bash
uptime
```

The three load-average values represent average system load over approximately 1, 5, and 15 minutes.

# 🗁 Monitor Memory Usage

Use `free` to inspect physical memory and swap usage.

**Display memory usage:**

```bash
free -h
```

**Display memory statistics:**

```bash
cat /proc/meminfo
```

**Display memory usage periodically:**

```bash
watch -n 2 free -h
```

**Display only memory and swap information:**

```bash
free -m
```

The `available` memory field is generally more useful than simply calculating unused memory because it estimates how much memory can be allocated without swapping.

# 🗁 Monitor Disk Usage

Use `df` to inspect filesystem capacity.

**Display filesystem usage:**

```bash
df -h
```

**Display filesystem types:**

```bash
df -Th
```

**Check a specific filesystem:**

```bash
df -h /
```

**Display directory sizes:**

```bash
du -sh /var/log
```

**Display sizes of directories in the current location:**

```bash
du -sh */
```

**Find the largest directories:**

```bash
du -h --max-depth=1 /var 2>/dev/null | sort -hr | head -10
```

**Find large files:**

```bash
find /var -type f -size +100M -exec ls -lh {} \; 2>/dev/null
```

The `-size +100M` option finds files larger than 100 MB.

# 🗁 Inspect Block Devices and Storage

Use `lsblk` and `blkid` to inspect disks, partitions, and filesystem identifiers.

**Display block devices:**

```bash
lsblk
```

**Display filesystem information:**

```bash
lsblk -f
```

**Display partition information:**

```bash
sudo fdisk -l
```

**Display filesystem UUIDs:**

```bash
sudo blkid
```

**Display mounted filesystems:**

```bash
findmnt
```

**Display mount information for the root filesystem:**

```bash
findmnt /
```

These commands are useful when diagnosing storage problems, checking USB drives, and identifying mounted partitions.

# 🗁 Manage Files and Directories

Bash scripts frequently use filesystem commands for administrative tasks.

**Create a directory:**

```bash
mkdir -p /opt/myapp/logs
```

**Copy files recursively:**

```bash
cp -a /source/directory /destination/
```

**Move a file:**

```bash
mv application.log application.log.old
```

**Remove a file:**

```bash
rm application.log
```

**Find files modified within the last day:**

```bash
find /var/log -type f -mtime -1
```

**Find empty files:**

```bash
find /tmp -type f -empty
```

**Find files owned by a specific user:**

```bash
find /var/www -user www-data
```

Use destructive commands carefully, particularly when running scripts with elevated privileges.

# 🗁 Manage File Permissions

Linux permissions control access to files and directories.

**Display file permissions:**

```bash
ls -l
```

**Make a script executable:**

```bash
chmod +x script.sh
```

**Set permissions to owner read/write/execute, group read/execute, and others read/execute:**

```bash
chmod 755 script.sh
```

**Change file ownership:**

```bash
sudo chown user:group application.conf
```

**Change ownership recursively:**

```bash
sudo chown -R user:group /var/www/myapp
```

**Set a directory's group ownership:**

```bash
sudo chgrp developers /opt/project
```

**Display numeric permissions:**

```bash
stat -c '%a %n' script.sh
```

Avoid applying broad permissions such as `777` to system directories or application files.

# 🗁 Manage Users and Groups

Use Linux account-management commands to inspect and administer users.

**Display the current username:**

```bash
whoami
```

**Display user and group IDs:**

```bash
id
```

**Display information about a user:**

```bash
id username
```

**List currently logged-in users:**

```bash
users
```

**Create a user:**

```bash
sudo useradd -m username
```

**Set a user's password:**

```bash
sudo passwd username
```

**Create a group:**

```bash
sudo groupadd developers
```

**Add a user to a supplementary group:**

```bash
sudo usermod -aG developers username
```

**Display group membership:**

```bash
groups username
```

**Delete a user while retaining their home directory:**

```bash
sudo userdel username
```

**Delete a user and their home directory:**

```bash
sudo userdel -r username
```

The `-a` option in `usermod -aG` preserves existing supplementary group memberships.

# 🗁 Manage System Services

On systems using systemd, `systemctl` controls system services.

**Display service status:**

```bash
systemctl status nginx
```

**Start a service:**

```bash
sudo systemctl start nginx
```

**Stop a service:**

```bash
sudo systemctl stop nginx
```

**Restart a service:**

```bash
sudo systemctl restart nginx
```

**Reload service configuration:**

```bash
sudo systemctl reload nginx
```

**Enable a service at boot:**

```bash
sudo systemctl enable nginx
```

**Disable automatic startup:**

```bash
sudo systemctl disable nginx
```

**Check whether a service is active:**

```bash
systemctl is-active nginx
```

**Check whether a service is enabled:**

```bash
systemctl is-enabled nginx
```

**List failed services:**

```bash
systemctl --failed
```

# 🗁 Manage Processes

Use process-management commands to inspect and control running applications.

**Display running processes:**

```bash
ps aux
```

**Display processes in a tree:**

```bash
pstree
```

**Find a process by name:**

```bash
pgrep -a nginx
```

**Display process details:**

```bash
ps -p 1234 -o pid,ppid,user,%cpu,%mem,stat,cmd
```

**Terminate a process gracefully:**

```bash
kill 1234
```

**Forcefully terminate a process:**

```bash
kill -9 1234
```

**Find and terminate processes by name:**

```bash
pkill nginx
```

Prefer graceful termination with `SIGTERM` before using `SIGKILL`.

# 🗁 Manage Scheduled Tasks

Use `cron` to automate recurring administrative operations.

**Edit the current user's crontab:**

```bash
crontab -e
```

**Display scheduled tasks:**

```bash
crontab -l
```

**Remove the current user's crontab:**

```bash
crontab -r
```

**Example: Run a backup script every day at 2:00 AM:**

```cron
0 2 * * * /usr/local/bin/backup.sh
```

**Example: Run a maintenance script every 15 minutes:**

```cron
*/15 * * * * /usr/local/bin/maintenance.sh
```

**Example: Save script output to a log:**

```cron
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

Cron uses the system's configured timezone unless otherwise configured.

# 🗁 Manage System Logs

System logs help administrators diagnose service failures, authentication problems, and other system events.

**Display recent system journal entries:**

```bash
journalctl -n 50
```

**Display logs from the current boot:**

```bash
journalctl -b
```

**Follow logs in real time:**

```bash
journalctl -f
```

**Display logs for a specific service:**

```bash
journalctl -u nginx
```

**Display logs for a service since the current day:**

```bash
journalctl -u nginx --since today
```

**Display recent authentication-related logs:**

```bash
sudo journalctl -u ssh
```

**Inspect traditional system log files:**

```bash
sudo tail -f /var/log/syslog
```

**Search logs for errors:**

```bash
sudo grep -i "error" /var/log/syslog
```

Log file locations vary across Linux distributions. Some systems primarily use the systemd journal.

# 🗁 Manage Packages

Package-management commands depend on the Linux distribution.

**Debian and Ubuntu:**

Update package indexes:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

Search for a package:

```bash
apt search nginx
```

**Fedora and RHEL-based systems:**

Update packages:

```bash
sudo dnf upgrade
```

Install a package:

```bash
sudo dnf install nginx
```

Remove a package:

```bash
sudo dnf remove nginx
```

Search for a package:

```bash
dnf search nginx
```

**Arch Linux:**

Update the system:

```bash
sudo pacman -Syu
```

Install a package:

```bash
sudo pacman -S nginx
```

Remove a package:

```bash
sudo pacman -R nginx
```

# 🗁 Manage Firewall Rules

Firewall tools control network traffic entering and leaving a system.

**Check UFW status:**

```bash
sudo ufw status verbose
```

**Enable UFW:**

```bash
sudo ufw enable
```

**Allow SSH connections:**

```bash
sudo ufw allow OpenSSH
```

**Allow HTTP traffic:**

```bash
sudo ufw allow 80/tcp
```

**Allow HTTPS traffic:**

```bash
sudo ufw allow 443/tcp
```

**Delete a firewall rule:**

```bash
sudo ufw delete allow 80/tcp
```

**Disable UFW:**

```bash
sudo ufw disable
```

Before enabling a firewall on a remote server, ensure that the required remote-access port is allowed.

# 🗁 Check System Health

Combine several system commands to obtain a quick overview of system health.

**Check uptime:**

```bash
uptime
```

**Check memory usage:**

```bash
free -h
```

**Check disk usage:**

```bash
df -h
```

**Check failed systemd services:**

```bash
systemctl --failed
```

**Check filesystem mounts:**

```bash
findmnt
```

**Check recent critical logs:**

```bash
sudo journalctl -p err -n 30
```

**Check system resource usage interactively:**

```bash
top
```

If installed, `htop` provides an alternative interactive process monitor.

```bash
htop
```

# 🗁 Check Command Availability

Administrative scripts often depend on external commands. Check whether a required utility exists before using it.

**Check a command:**

```bash
if command -v curl >/dev/null 2>&1; then
    echo "curl is installed"
else
    echo "curl is not installed"
fi
```

**Create a reusable command-check function:**

```bash
command_exists() {
    command -v "$1" >/dev/null 2>&1
}

if command_exists rsync; then
    echo "rsync is available"
else
    echo "Please install rsync"
fi
```

**Check multiple dependencies:**

```bash
#!/usr/bin/env bash

REQUIRED_COMMANDS=(tar gzip rsync)

for command_name in "${REQUIRED_COMMANDS[@]}"; do
    if command -v "$command_name" >/dev/null 2>&1; then
        echo "[OK] $command_name"
    else
        echo "[MISSING] $command_name"
    fi
done
```

# 🗁 Use Root Privileges Safely

Use `sudo` to execute administrative commands with elevated privileges.

**Execute a single administrative command:**

```bash
sudo systemctl restart nginx
```

**Run a script with elevated privileges:**

```bash
sudo ./maintenance.sh
```

**Check whether the current user has root privileges:**

```bash
if [[ "$EUID" -eq 0 ]]; then
    echo "Running as root"
else
    echo "Not running as root"
fi
```

**Require root privileges in a script:**

```bash
#!/usr/bin/env bash

if [[ "$EUID" -ne 0 ]]; then
    echo "This script must be run as root or with sudo."
    exit 1
fi

echo "Administrative operation started."
```

Use the least privilege necessary. Avoid running an entire script as root when only a few operations require elevated permissions.

# 🗁 Bash System Information Script

Create a reusable script to display basic system information.

```bash
#!/usr/bin/env bash

set -u

echo "================================"
echo "       SYSTEM INFORMATION"
echo "================================"

echo "Hostname: $(hostname)"
echo "Kernel: $(uname -r)"
echo "Architecture: $(uname -m)"
echo "Uptime: $(uptime -p)"
echo "Date: $(date)"

echo
echo "Operating System:"
if [[ -f /etc/os-release ]]; then
    . /etc/os-release
    echo "${PRETTY_NAME:-Unknown}"
fi

echo
echo "CPU Information:"
lscpu | grep -E 'Model name|CPU\(s\):' | head -2

echo
echo "Memory Usage:"
free -h

echo
echo "Disk Usage:"
df -h /

echo
echo "================================"
```

Run:

```bash
chmod +x system-info.sh
./system-info.sh
```

# 🗁 Bash Disk Usage Monitoring Script

Monitor filesystem usage and report when a configured threshold is exceeded.

```bash
#!/usr/bin/env bash

set -u

THRESHOLD=80
FILESYSTEM="/"

USAGE=$(df -P "$FILESYSTEM" | awk 'NR==2 {gsub("%", "", $5); print $5}')

if [[ ! "$USAGE" =~ ^[0-9]+$ ]]; then
    echo "Unable to determine disk usage."
    exit 1
fi

echo "Filesystem: $FILESYSTEM"
echo "Disk usage: ${USAGE}%"

if (( USAGE >= THRESHOLD )); then
    echo "WARNING: Disk usage has reached the configured threshold."
else
    echo "Disk usage is within the configured limit."
fi
```

Run:

```bash
chmod +x disk-monitor.sh
./disk-monitor.sh
```

The threshold is configurable through the `THRESHOLD` variable.

# 🗁 Bash Memory Monitoring Script

Monitor available memory and report low-memory conditions.

```bash
#!/usr/bin/env bash

set -u

TOTAL_MEMORY=$(awk '/MemTotal/ {print $2}' /proc/meminfo)
AVAILABLE_MEMORY=$(awk '/MemAvailable/ {print $2}' /proc/meminfo)

if [[ ! "$TOTAL_MEMORY" =~ ^[0-9]+$ ]] ||
   [[ ! "$AVAILABLE_MEMORY" =~ ^[0-9]+$ ]] ||
   (( TOTAL_MEMORY == 0 )); then
    echo "Unable to read memory information."
    exit 1
fi

USED_MEMORY=$((TOTAL_MEMORY - AVAILABLE_MEMORY))
USAGE_PERCENT=$((USED_MEMORY * 100 / TOTAL_MEMORY))

echo "Memory usage: ${USAGE_PERCENT}%"
echo "Available memory: $((AVAILABLE_MEMORY / 1024)) MB"

if (( USAGE_PERCENT >= 90 )); then
    echo "WARNING: Memory usage is high."
else
    echo "Memory usage is normal."
fi
```

This script uses `MemAvailable`, which provides a more useful estimate of memory available for new applications than `MemFree` alone.

# 🗁 Bash Backup Script

Automate backups of important directories using `tar`.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SOURCE="/var/www"
BACKUP_DIR="/var/backups"
TIMESTAMP=$(date '+%Y%m%d-%H%M%S')
BACKUP_FILE="$BACKUP_DIR/www-$TIMESTAMP.tar.gz"

mkdir -p "$BACKUP_DIR"

if [[ ! -d "$SOURCE" ]]; then
    echo "Source directory does not exist: $SOURCE" >&2
    exit 1
fi

tar -czf "$BACKUP_FILE" -C "$(dirname "$SOURCE")" "$(basename "$SOURCE")"

echo "Backup completed: $BACKUP_FILE"
```

Run:

```bash
chmod +x backup.sh
sudo ./backup.sh
```

**Verify the archive:**

```bash
tar -tzf /var/backups/www-YYYYMMDD-HHMMSS.tar.gz
```

**Restore an archive:**

```bash
sudo tar -xzf /var/backups/www-YYYYMMDD-HHMMSS.tar.gz -C /restore/location
```

Test backups and restoration procedures regularly. A successful archive creation does not guarantee that every file can be restored correctly.

# 🗁 Bash Temporary File Management

Use `mktemp` to create temporary files and directories safely.

**Create a temporary file:**

```bash
TEMP_FILE=$(mktemp)
```

**Create a temporary directory:**

```bash
TEMP_DIR=$(mktemp -d)
```

**Remove a temporary file:**

```bash
rm -f "$TEMP_FILE"
```

**Use a cleanup trap:**

```bash
#!/usr/bin/env bash

set -euo pipefail

TEMP_FILE=$(mktemp)

cleanup() {
    rm -f "$TEMP_FILE"
}

trap cleanup EXIT

echo "Temporary data" > "$TEMP_FILE"

cat "$TEMP_FILE"
```

The `EXIT` trap runs when the script exits, helping prevent temporary files from being left behind.

# 🗁 Bash Administrative Logging

Record administrative operations with timestamps.

```bash
#!/usr/bin/env bash

set -u

LOG_FILE="/var/log/system-maintenance.log"

log_message() {
    local LEVEL="$1"
    shift

    printf '[%s] [%s] %s\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$LEVEL" \
        "$*" >> "$LOG_FILE"
}

log_message INFO "Maintenance started"
log_message INFO "Checking disk usage"
log_message WARNING "Disk usage is approaching the configured threshold"
log_message INFO "Maintenance completed"
```

Run with permissions that allow writing to the selected log file.

**Example log output:**

```text
[2026-12-05 09:00:00] [INFO] Maintenance started
[2026-12-05 09:00:01] [INFO] Checking disk usage
[2026-12-05 09:00:02] [WARNING] Disk usage is approaching the configured threshold
[2026-12-05 09:00:03] [INFO] Maintenance completed
```

# 🗁 Bash System Maintenance Script

Combine common maintenance checks into one reusable script.

```bash
#!/usr/bin/env bash

set -u

echo "================================"
echo "       SYSTEM MAINTENANCE"
echo "================================"

echo
echo "[1] System Information"
hostname
uname -r
uptime

echo
echo "[2] Memory Usage"
free -h

echo
echo "[3] Disk Usage"
df -h

echo
echo "[4] Failed Services"
systemctl --failed --no-pager

echo
echo "[5] Recent System Errors"
journalctl -p err -n 10 --no-pager 2>/dev/null || true

echo
echo "Maintenance checks completed."
```

Run:

```bash
chmod +x maintenance.sh
./maintenance.sh
```

This script performs read-only checks. Package upgrades, cleanup operations, service restarts, and other state-changing maintenance tasks should be implemented as separate, explicitly controlled operations.

# 🗁 Error Handling in Administrative Scripts

Administrative scripts should detect failures and report meaningful errors.

**Use strict shell options:**

```bash
#!/usr/bin/env bash

set -Eeuo pipefail
```

* `-e`: Exit when an unhandled command fails.
* `-E`: Inherit error traps in functions and subshells.
* `-u`: Treat unset variables as errors.
* `-o pipefail`: Return a failure status when a command in a pipeline fails.

**Handle errors with a trap:**

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

error_handler() {
    local EXIT_CODE=$?
    echo "Script failed with exit code: $EXIT_CODE" >&2
}

trap error_handler ERR

echo "Starting maintenance"

cp /nonexistent/file /tmp/

echo "This line will not execute"
```

Strict mode improves error detection, but it does not replace explicit validation. Commands used in conditional tests, pipelines, and other special contexts can have different failure behavior.

# 🗁 Administrative Script Execution

Use the following workflow when creating and running administrative scripts.

```mermaid
flowchart TD
    A["Start Administrative Task"] --> B["Define Requirements"]
    B --> C["Check Required Commands"]
    C --> D["Validate Arguments and Paths"]
    D --> E["Check Required Permissions"]
    E --> F["Execute Administrative Operation"]
    F --> G{"Operation Successful?"}
    G -->|Yes| H["Record Success in Logs"]
    G -->|No| I["Capture Error Details"]
    I --> J["Perform Cleanup"]
    J --> K["Exit with Failure Status"]
    H --> L["Verify System State"]
    L --> M["Complete Task"]
```

Recommended practices:

1. Define the exact administrative operation.
2. Validate paths, filenames, and user-provided arguments.
3. Check that required commands are available.
4. Verify permissions before performing privileged operations.
5. Use explicit error handling.
6. Record important actions and failures.
7. Clean up temporary resources.
8. Verify the resulting system state.

# 🗁 Common System Administration Commands Reference

| Command | Purpose |
|---|---|
| `uname -a` | Display kernel and system information |
| `hostnamectl` | Display hostname and operating system details |
| `uptime` | Display system uptime and load averages |
| `lscpu` | Display CPU information |
| `free -h` | Display memory usage |
| `df -h` | Display filesystem usage |
| `du -sh` | Display directory size |
| `lsblk` | Display block devices |
| `findmnt` | Display mounted filesystems |
| `ls -l` | Display file permissions |
| `chmod` | Change file permissions |
| `chown` | Change file ownership |
| `id` | Display user and group IDs |
| `useradd` | Create a user |
| `usermod` | Modify a user account |
| `groupadd` | Create a group |
| `systemctl` | Manage systemd services |
| `journalctl` | Inspect systemd journal logs |
| `ps aux` | Display running processes |
| `kill` | Send a signal to a process |
| `crontab` | Manage scheduled tasks |
| `apt` | Manage Debian-based packages |
| `dnf` | Manage Fedora and RHEL-based packages |
| `pacman` | Manage Arch Linux packages |
| `ufw` | Manage uncomplicated firewall rules |
| `mktemp` | Create temporary files and directories |
| `tar` | Create and extract archives |

# 🗁 Best Practices

* Use `#!/usr/bin/env bash` as the interpreter declaration for portable Bash scripts.
* Use `set -Eeuo pipefail` where appropriate and handle expected failures explicitly.
* Quote variable expansions to prevent unintended word splitting and pathname expansion.
* Validate user input before using it in administrative commands.
* Use absolute paths for important scripts, logs, and backup locations.
* Prefer `sudo` for individual privileged operations instead of running every script as root.
* Avoid unnecessary recursive permission and ownership changes.
* Use `mktemp` for temporary resources and clean them up with traps.
* Keep logs timestamped and sufficiently detailed for troubleshooting.
* Verify backups by testing archive integrity and restoration.
* Monitor disk, memory, CPU, and service health regularly.
* Separate read-only monitoring from state-changing maintenance operations.
* Test scripts in a non-production environment before deploying them.
* Make administrative scripts idempotent where practical, so repeated execution does not cause unintended changes.
* Keep credentials and secrets out of scripts, logs, and command-line arguments.
* Document required privileges, dependencies, configuration variables, and expected behavior.

# 🗁 Related Topics

* [Bash Networking](./09-networking.md)
* [Bash Processes](./08-processes.md)
* [Bash Files and Directories](./06-files-and-directories.md)
* [Bash Functions](./04-functions.md)
* [Bash Variables](./01-variables.md)

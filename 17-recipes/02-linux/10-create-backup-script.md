# Create a Linux Backup Script

Backups are essential for protecting Linux systems against accidental deletion, hardware failures, filesystem corruption, ransomware, and application errors.

A backup script automates the process of copying important files and directories to a separate storage location. It can also create compressed archives, maintain backup history, remove expired backups, log execution results, and run automatically through cron or systemd timers.

This guide explains how to create a practical Linux backup script using Bash, `rsync`, `tar`, and standard Linux utilities.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Understand Linux backup strategies.
* Identify important files and directories to back up.
* Choose an appropriate backup destination.
* Create automated backups using Bash.
* Use `rsync` for incremental file synchronization.
* Create compressed backups using `tar`.
* Implement backup retention policies.
* Log backup activities.
* Validate backup integrity.
* Restore files from backups.
* Schedule automated backups.
* Apply security and reliability best practices.

# 🗁 Understand Backup Fundamentals

A backup is a separate copy of important data that can be used to recover information after data loss or system failure.

Common backup categories include:

| Backup Type | Description |
|---|---|
| Full backup | Copies all selected data |
| Incremental backup | Copies changes since the most recent backup |
| Differential backup | Copies changes since the last full backup |
| Snapshot | Captures a point-in-time filesystem or storage state |
| Remote backup | Stores backup data on another machine or remote storage |

# 🗁 Understand the 3-2-1 Backup Strategy

The 3-2-1 strategy provides a practical foundation for backup planning:

* Maintain at least three copies of important data.
* Store copies on at least two different types of storage.
* Keep at least one copy off-site.

Example:

```mermaid
flowchart TD
    A[Production Data] --> B[Primary Storage]
    A --> C[Local Backup]
    A --> D[Remote Backup]
    C --> E[External Storage]
    D --> F[Off-site Storage]
```

This strategy reduces the risk of losing all copies because of a single hardware failure, local disaster, or security incident.

A backup stored on the same disk as the original data does not provide sufficient protection against disk failure.

# 🗁 Identify Important Data to Back Up

Before creating a backup script, identify which data must be protected.

Common Linux backup targets include:

| Path | Typical Contents |
|---|---|
| `/home` | User files and personal documents |
| `/etc` | System and application configuration |
| `/var/www` | Website and web application files |
| `/var/lib/mysql` | MySQL database files |
| `/var/lib/postgresql` | PostgreSQL database files |
| `/opt` | Optional application installations |
| `/srv` | Service data |
| `/root` | Root user's files and scripts |
| `/var/spool/cron` | Cron-related spool data |

Not every directory should be copied directly.

For example:

* Databases should generally be backed up using database-native backup tools.
* Runtime directories such as `/proc`, `/sys`, and `/dev` should not be treated as ordinary file data.
* Temporary files may not need backup.
* Application-generated caches may be excluded.
* Active application data may require a consistent snapshot or application-specific backup procedure.

# 🗁 Choose a Backup Destination

Create a dedicated backup directory:

```bash
sudo mkdir -p /backup/linux
```

Set ownership and permissions:

```bash
sudo chown root:root /backup/linux
sudo chmod 700 /backup/linux
```

Verify the directory:

```bash
sudo ls -ld /backup/linux
```

Check available storage:

```bash
df -h /backup
```

For production environments, use a separate storage device, network share, backup server, or remote object storage.

Example backup destination:

```text
/backup/
└── linux/
    ├── 2026-12-05_020000/
    ├── 2026-12-06_020000/
    └── 2026-12-07_020000/
```

The actual backup destination should be mounted and available before the backup script runs.

# 🗁 Install Required Utilities

Update the package index:

```bash
sudo apt update
```

Install the required tools:

```bash
sudo apt install rsync tar gzip coreutils
```

Verify the installations:

```bash
rsync --version
tar --version
gzip --version
```

The examples in this guide use Ubuntu and Debian package-management commands. Other Linux distributions use their respective package managers.

# 🗁 Create a Basic Backup Script

Create a script:

```bash
sudo nano /usr/local/bin/backup.sh
```

Add the following implementation:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

SOURCE="/home"
DESTINATION="/backup/linux"
TIMESTAMP="$(date +%Y-%m-%d_%H%M%S)"
BACKUP_DIR="${DESTINATION}/${TIMESTAMP}"
LOG_FILE="/var/log/backup.log"

mkdir -p "$BACKUP_DIR"

rsync -a --delete "$SOURCE/" "$BACKUP_DIR/home/"

echo "Backup completed: ${TIMESTAMP}" >> "$LOG_FILE"
```

This script:

1. Enables strict Bash error handling.
2. Defines the source directory.
3. Defines the backup destination.
4. Generates a timestamp.
5. Creates a timestamped backup directory.
6. Copies files using `rsync`.
7. Records a completion message.

The `--delete` option makes the destination mirror the source by removing destination files that no longer exist in the source. This option is unnecessary for a new, timestamped destination and can be dangerous if used with an incorrectly configured destination. It is omitted from the more complete implementation below.

# 🗁 Make the Script Executable

Set executable permissions:

```bash
sudo chmod 750 /usr/local/bin/backup.sh
```

Verify permissions:

```bash
ls -l /usr/local/bin/backup.sh
```

Run the script as root:

```bash
sudo /usr/local/bin/backup.sh
```

Inspect the backup directory:

```bash
sudo ls -lah /backup/linux
```

Inspect the log:

```bash
sudo cat /var/log/backup.log
```

# 🗁 Understand rsync Backup Options

`rsync` efficiently copies files and directories between storage locations.

Common options:

| Option | Description |
|---|---|
| `-a` | Archive mode; preserves common file metadata and recursively copies directories |
| `-v` | Verbose output |
| `-h` | Human-readable output |
| `-z` | Compress data during transfer |
| `--delete` | Remove destination files absent from the source |
| `--exclude` | Exclude matching files or directories |
| `--dry-run` | Preview operations without applying changes |
| `--numeric-ids` | Preserve numeric user and group IDs |
| `--info=progress2` | Display overall transfer progress |

Example:

```bash
sudo rsync -avh /home/ /backup/linux/home/
```

Exclude cache directories:

```bash
sudo rsync -avh \
    --exclude='.cache/' \
    --exclude='node_modules/' \
    /home/ /backup/linux/home/
```

Preview a synchronization:

```bash
sudo rsync -avhn /home/ /backup/linux/home/
```

The trailing slash on the source path matters:

* `/home/` copies the contents of the directory.
* `/home` copies the directory itself into the destination.

# 🗁 Create a Compressed Backup with tar

`tar` can package files into a single archive.

Create a compressed archive of `/etc`:

```bash
sudo tar -czf /backup/etc-backup.tar.gz /etc
```

Options:

| Option | Description |
|---|---|
| `-c` | Create an archive |
| `-z` | Compress using gzip |
| `-f` | Specify the archive filename |
| `-v` | Display processed files |
| `-x` | Extract an archive |
| `-t` | List archive contents |

Create an archive with a timestamp:

```bash
sudo tar -czf "/backup/etc-$(date +%Y-%m-%d).tar.gz" /etc
```

List archive contents:

```bash
tar -tzf /backup/etc-backup.tar.gz
```

Extract an archive:

```bash
sudo tar -xzf /backup/etc-backup.tar.gz -C /
```

Inspect archive integrity:

```bash
gzip -t /backup/etc-backup.tar.gz
```

A successful compression test checks the gzip stream, but it does not prove that the files can be restored correctly.

# 🗁 Create a Complete Automated Backup Script

The following script creates timestamped backups using `rsync`, records execution logs, checks the destination, and removes expired backups according to a retention policy.

Create the script:

```bash
sudo nano /usr/local/bin/system-backup.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

# --------------------------------------------------
# Configuration
# --------------------------------------------------

BACKUP_ROOT="/backup/linux"
RETENTION_DAYS=14

TIMESTAMP="$(date +%Y-%m-%d_%H%M%S)"
BACKUP_DIR="${BACKUP_ROOT}/${TIMESTAMP}"

LOG_FILE="/var/log/system-backup.log"

SOURCES=(
    "/etc"
    "/home"
    "/var/www"
    "/opt"
)

EXCLUDES=(
    "--exclude=.cache/"
    "--exclude=node_modules/"
    "--exclude=.local/share/Trash/"
)

# --------------------------------------------------
# Logging
# --------------------------------------------------

log() {
    local message="$1"

    printf '[%s] %s\n' \
        "$(date '+%Y-%m-%d %H:%M:%S')" \
        "$message" | tee -a "$LOG_FILE"
}

# --------------------------------------------------
# Error Handling
# --------------------------------------------------

on_error() {
    local exit_code="$1"
    local line_number="$2"

    log "ERROR: Backup failed at line ${line_number}. Exit code: ${exit_code}"

    exit "$exit_code"
}

trap 'on_error "$?" "$LINENO"' ERR

# --------------------------------------------------
# Validate Environment
# --------------------------------------------------

if [[ "$EUID" -ne 0 ]]; then
    echo "Run this script with sudo or as root."
    exit 1
fi

if ! command -v rsync >/dev/null 2>&1; then
    echo "ERROR: rsync is not installed."
    exit 1
fi

if ! command -v findmnt >/dev/null 2>&1; then
    echo "ERROR: findmnt is not available."
    exit 1
fi

if ! mountpoint -q "$BACKUP_ROOT"; then
    echo "ERROR: Backup destination is not a mounted filesystem."
    exit 1
fi

if [[ ! -d "$BACKUP_ROOT" ]]; then
    echo "ERROR: Backup destination does not exist."
    exit 1
fi

# --------------------------------------------------
# Create Backup Directory
# --------------------------------------------------

mkdir -p "$BACKUP_DIR"

chmod 700 "$BACKUP_DIR"

log "Starting system backup."
log "Destination: ${BACKUP_DIR}"

# --------------------------------------------------
# Backup Sources
# --------------------------------------------------

for SOURCE in "${SOURCES[@]}"; do

    if [[ ! -d "$SOURCE" ]]; then
        log "WARNING: Source directory does not exist: ${SOURCE}"
        continue
    fi

    DIRECTORY_NAME="$(basename "$SOURCE")"

    DEST="${BACKUP_DIR}/${DIRECTORY_NAME}"

    mkdir -p "$DEST"

    log "Backing up: ${SOURCE}"

    rsync -aHAX --numeric-ids \
        "${EXCLUDES[@]}" \
        "$SOURCE/" \
        "$DEST/"

    log "Completed: ${SOURCE}"

done

# --------------------------------------------------
# Create Backup Metadata
# --------------------------------------------------

cat > "${BACKUP_DIR}/backup-info.txt" <<EOF
Backup Timestamp: ${TIMESTAMP}
Hostname: $(hostname)
Backup Destination: ${BACKUP_DIR}
Backup Sources:
$(printf '%s\n' "${SOURCES[@]}")
EOF

# --------------------------------------------------
# Retention Policy
# --------------------------------------------------

log "Removing backups older than ${RETENTION_DAYS} days."

find "$BACKUP_ROOT" \
    -mindepth 1 \
    -maxdepth 1 \
    -type d \
    -name '20*' \
    -mtime "+${RETENTION_DAYS}" \
    -print0 |
while IFS= read -r -d '' OLD_BACKUP; do

    log "Removing expired backup: ${OLD_BACKUP}"

    rm -rf -- "$OLD_BACKUP"

done

# --------------------------------------------------
# Completion
# --------------------------------------------------

log "System backup completed successfully."
log "Backup location: ${BACKUP_DIR}"
```

Make it executable:

```bash
sudo chmod 750 /usr/local/bin/system-backup.sh
```

Create the log file:

```bash
sudo touch /var/log/system-backup.log
sudo chmod 600 /var/log/system-backup.log
```

Run the script:

```bash
sudo /usr/local/bin/system-backup.sh
```

Inspect the backup:

```bash
sudo ls -lah /backup/linux
```

Review execution logs:

```bash
sudo tail -n 50 /var/log/system-backup.log
```

Important implementation notes:

* The script requires `/backup/linux` to be a mounted filesystem. This prevents accidentally writing backups to an ordinary directory on the root filesystem when the expected backup disk is unavailable.
* The `-aHAX` options preserve archive metadata, hard links, access control lists, and extended attributes where supported.
* The `--numeric-ids` option preserves numeric ownership IDs rather than translating account names.
* The script creates separate timestamped directories, so it does not overwrite earlier backups.
* Retention is based on the directory modification time, which can change when backup contents are modified.
* The example is a file-level backup, not a complete bootable system image.
* The script does not provide application-consistent database backups. Database-specific backup commands should be integrated separately.
* The retention cleanup assumes that timestamped backup directories are stored directly under the configured destination. Review the naming convention and retention rules before using it in production.

# 🗁 Understand Backup Consistency

Copying files from an actively changing system can produce inconsistent backups.

For example:

* A database may change while its data files are being copied.
* An application may modify configuration files during backup.
* A user may edit documents while `rsync` is running.
* A service may rotate or replace log files.

For consistent backups, consider:

* Database-native backup tools.
* Application-specific export mechanisms.
* Filesystem snapshots.
* LVM snapshots.
* Btrfs snapshots.
* ZFS snapshots.
* Application maintenance windows.

A filesystem snapshot can provide a stable point-in-time view, but application-level consistency may still require coordination or database quiescing.

# 🗁 Back Up MySQL Databases

For MySQL or compatible MariaDB systems, use a database-native backup rather than copying active database files directly.

Create a database backup:

```bash
sudo mysqldump \
    --single-transaction \
    --all-databases \
    --routines \
    --events \
    > /backup/mysql-all-databases.sql
```

Compress the backup:

```bash
gzip /backup/mysql-all-databases.sql
```

Inspect the file:

```bash
ls -lh /backup/mysql-all-databases.sql.gz
```

The `--single-transaction` option provides a consistent snapshot for transactional tables such as InnoDB. It does not guarantee consistency for nontransactional tables, and concurrent schema changes can affect dump consistency.

For larger databases, consider MySQL-specific physical backup solutions.

# 🗁 Back Up PostgreSQL Databases

Use PostgreSQL's native tools.

Back up all databases:

```bash
sudo -u postgres pg_dumpall \
    > /backup/postgresql-all-databases.sql
```

Compress the backup:

```bash
gzip /backup/postgresql-all-databases.sql
```

Alternatively, back up one database:

```bash
sudo -u postgres pg_dump \
    -Fc my_database \
    -f /backup/my_database.dump
```

The custom archive format supports selective restoration using `pg_restore`.

Inspect a custom-format archive:

```bash
pg_restore -l /backup/my_database.dump
```

Database backup procedures should also account for roles, permissions, extensions, and other cluster-level requirements.

# 🗁 Back Up a Website

For a website hosted under `/var/www`, create a timestamped archive:

```bash
sudo tar -czf \
    "/backup/website-$(date +%Y-%m-%d).tar.gz" \
    /var/www
```

Alternatively, use `rsync`:

```bash
sudo rsync -avh \
    /var/www/ \
    /backup/website/
```

Include other required components where applicable:

* Application configuration.
* Environment files.
* Uploaded media.
* Database contents.
* SSL certificate and key material.
* Deployment configuration.

Protect environment files and private keys because they may contain credentials.

# 🗁 Restore Files from an rsync Backup

List available backups:

```bash
sudo ls -lah /backup/linux
```

Inspect a selected backup:

```bash
sudo ls -lah /backup/linux/2026-12-05_020000/
```

Restore a directory:

```bash
sudo rsync -aHAX \
    /backup/linux/2026-12-05_020000/home/ \
    /home/
```

Restore configuration files:

```bash
sudo rsync -aHAX \
    /backup/linux/2026-12-05_020000/etc/ \
    /etc/
```

Restoring directly into `/etc` can overwrite current configuration. For critical systems, first restore into a temporary directory and review the files before applying them.

Example:

```bash
sudo mkdir -p /restore-review/etc

sudo rsync -aHAX \
    /backup/linux/2026-12-05_020000/etc/ \
    /restore-review/etc/
```

Compare selected files before restoring them to the original location.

# 🗁 Restore Files from a tar Archive

List archive contents:

```bash
tar -tzf /backup/etc-backup.tar.gz
```

Extract into a temporary directory:

```bash
sudo mkdir -p /restore-review

sudo tar -xzf /backup/etc-backup.tar.gz \
    -C /restore-review
```

Review the restored files:

```bash
sudo ls -lah /restore-review
```

Restore only the required files after verifying their paths and ownership.

# 🗁 Verify Backup Integrity

A backup is useful only if it can be read and restored.

For a compressed tar archive:

```bash
gzip -t /backup/etc-backup.tar.gz
```

For an `rsync` backup, compare the source and destination without changing either:

```bash
sudo rsync -aHAXnci \
    /home/ \
    /backup/linux/2026-12-05_020000/home/
```

The `-n` option performs a dry run, and `-c` compares file contents using checksums instead of relying only on size and modification time.

For critical backups, perform a test restoration into an isolated directory or environment.

A successful backup command alone does not establish that the backup is recoverable.

# 🗁 Generate Backup Checksums

Checksums can help detect accidental corruption or unexpected changes.

Generate a SHA-256 checksum:

```bash
sha256sum /backup/etc-backup.tar.gz \
    > /backup/etc-backup.tar.gz.sha256
```

Verify the archive:

```bash
sha256sum -c /backup/etc-backup.tar.gz.sha256
```

For a directory backup, generate a checksum manifest:

```bash
cd /backup/linux/2026-12-05_020000

sudo find . -type f -print0 |
    sort -z |
    xargs -0 sha256sum \
    > SHA256SUMS
```

Verify the files:

```bash
cd /backup/linux/2026-12-05_020000

sha256sum -c SHA256SUMS
```

A checksum manifest should be protected from unauthorized modification. Store a trusted copy separately from the backup when integrity verification is important.

# 🗁 Schedule Automated Backups with Cron

Cron can execute backup scripts automatically.

Edit the root user's crontab:

```bash
sudo crontab -e
```

Run the backup every day at 2:00 AM:

```cron
0 2 * * * /usr/local/bin/system-backup.sh
```

Run the backup every Sunday at 3:00 AM:

```cron
0 3 * * 0 /usr/local/bin/system-backup.sh
```

Run the backup on the first day of every month:

```cron
0 2 1 * * /usr/local/bin/system-backup.sh
```

Check the root crontab:

```bash
sudo crontab -l
```

Cron executes commands with a limited environment. Use absolute paths in scripts and ensure that the backup destination is mounted before the scheduled execution.

# 🗁 Schedule Backups with a systemd Service

For systems managed by systemd, a service and timer provide another scheduling method.

Create a service unit:

```bash
sudo nano /etc/systemd/system/system-backup.service
```

Add:

```ini
[Unit]
Description=Automated Linux System Backup
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/system-backup.sh
User=root
Group=root
```

Create a timer unit:

```bash
sudo nano /etc/systemd/system/system-backup.timer
```

Add:

```ini
[Unit]
Description=Daily Linux System Backup Timer

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
Unit=system-backup.service

[Install]
WantedBy=timers.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the timer:

```bash
sudo systemctl enable --now system-backup.timer
```

Check timer status:

```bash
systemctl status system-backup.timer
```

List scheduled timers:

```bash
systemctl list-timers --all
```

Run the service manually:

```bash
sudo systemctl start system-backup.service
```

Inspect service logs:

```bash
sudo journalctl -u system-backup.service
```

`Persistent=true` allows a missed calendar-based execution to run after the timer becomes active again, subject to systemd timer behavior.

# 🗁 Secure Backup Storage

Backup data may contain sensitive information such as:

* User documents.
* Database records.
* Application credentials.
* SSH private keys.
* SSL certificates.
* Environment variables.
* System configuration.

Apply appropriate protections:

* Restrict backup directory permissions.
* Use dedicated backup accounts where practical.
* Encrypt backups containing sensitive information.
* Use encrypted transport for remote transfers.
* Separate backup credentials from production credentials.
* Protect backup repositories against unauthorized deletion.
* Maintain offline or immutable backup copies.
* Monitor backup access and execution logs.
* Test recovery procedures regularly.

For example, create a restricted backup directory:

```bash
sudo chown root:root /backup/linux
sudo chmod 700 /backup/linux
```

For remote backups, use SSH-based transfer with a dedicated account and restricted permissions.

# 🗁 Common Backup Problems

**Backup destination is unavailable**

Check whether the destination is mounted:

```bash
findmnt /backup
```

Check available storage:

```bash
df -h /backup
```

Check directory permissions:

```bash
ls -ld /backup/linux
```

Do not allow automated backup jobs to silently write to the root filesystem when a dedicated backup disk is expected.

**Permission denied**

Check the script's execution identity:

```bash
whoami
```

Inspect source and destination permissions:

```bash
ls -ld /home /backup/linux
```

Run the script with appropriate privileges:

```bash
sudo /usr/local/bin/system-backup.sh
```

**Backup runs out of storage**

Check destination capacity:

```bash
df -h /backup
```

Inspect backup directory sizes:

```bash
sudo du -sh /backup/linux/*
```

Review retention settings and identify unusually large data.

Do not delete the only known-good backup merely to make space. Confirm that another verified recovery copy exists first.

**Cron job does not execute**

Check the crontab:

```bash
sudo crontab -l
```

Check cron service status:

```bash
sudo systemctl status cron
```

Review system logs:

```bash
sudo journalctl -u cron
```

Verify script permissions and absolute command paths.

**Backup is incomplete**

Inspect the execution log:

```bash
sudo tail -n 100 /var/log/system-backup.log
```

Check whether the source directories exist and whether the backup process encountered permission or storage errors.

Review the script's exit status and investigate the failed operation.

**Restored files have incorrect ownership**

Preserve metadata when creating and restoring backups:

```bash
sudo rsync -aHAX --numeric-ids \
    /backup/source/ \
    /restore/destination/
```

Ensure the destination filesystem supports the metadata being restored.

# 🗁 Backup Maintenance Best Practices

* Define recovery objectives before selecting a backup schedule.
* Use separate storage for backups.
* Follow the 3-2-1 backup strategy.
* Keep multiple recovery points.
* Implement a documented retention policy.
* Encrypt sensitive backup data.
* Preserve ownership, permissions, ACLs, and extended attributes where required.
* Use database-native backup mechanisms.
* Validate backup files after creation.
* Perform regular test restorations.
* Monitor backup failures and available destination space.
* Protect backup credentials.
* Use absolute paths in automation scripts.
* Avoid destructive synchronization without testing.
* Keep at least one backup copy isolated from the production environment.
* Document recovery procedures and responsible administrators.

# 🗁 Useful Backup Command Reference

| Command | Description |
|---|---|
| `rsync -avh SOURCE/ DEST/` | Copy files with archive metadata |
| `rsync -avhn SOURCE/ DEST/` | Preview synchronization |
| `rsync -aHAX SOURCE/ DEST/` | Preserve extended filesystem metadata where supported |
| `tar -czf archive.tar.gz DIRECTORY` | Create a compressed archive |
| `tar -tzf archive.tar.gz` | List archive contents |
| `tar -xzf archive.tar.gz` | Extract a compressed archive |
| `gzip -t archive.tar.gz` | Test gzip integrity |
| `sha256sum FILE` | Generate a SHA-256 checksum |
| `sha256sum -c CHECKSUMS` | Verify checksums |
| `df -h` | Check filesystem capacity |
| `du -sh DIRECTORY` | Check directory size |
| `findmnt` | Inspect mounted filesystems |
| `crontab -e` | Edit scheduled jobs |
| `systemctl list-timers` | List systemd timers |
| `journalctl -u SERVICE` | Inspect service logs |

# 🗁 Final Checklist

* [ ] Important data and backup sources have been identified.
* [ ] A dedicated backup destination has been configured.
* [ ] Required backup utilities have been installed.
* [ ] The backup script has been created.
* [ ] Script ownership and permissions have been configured.
* [ ] Backup execution has been tested.
* [ ] Backup logs are being generated.
* [ ] Retention policies have been configured.
* [ ] Database backups use appropriate database-native tools.
* [ ] Backup integrity checks have been implemented.
* [ ] Automated scheduling has been configured.
* [ ] Backup storage is protected from unauthorized access.
* [ ] At least one backup copy is stored separately from production.
* [ ] A test restoration has been completed.
* [ ] Recovery procedures have been documented.

# 🗁 Summary

Automated Linux backups protect important files and configuration against accidental deletion, system failures, and other data-loss events.

Bash scripts combined with `rsync` and `tar` provide flexible backup automation. Retention policies, execution logs, integrity checks, and scheduled jobs make the process more manageable and reliable.

A complete backup strategy must also consider database consistency, secure storage, off-site copies, and tested restoration procedures. A backup should never be considered reliable until its recovery process has been successfully tested.

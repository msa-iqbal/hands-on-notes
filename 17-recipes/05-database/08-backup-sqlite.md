# Backup SQLite

SQLite is a lightweight, embedded relational database engine that stores an entire database in a file. Unlike client-server database systems, SQLite does not require a separate database server process.

A SQLite database is commonly stored as a single `.db` or `.sqlite` file. However, active databases may also use additional files for transaction journaling and write-ahead logging (WAL).

A reliable backup strategy must account for:

* Database consistency during concurrent reads and writes.
* SQLite journal and WAL files.
* Backup retention and storage capacity.
* Database integrity verification.
* Recovery testing.
* Secure storage and transfer of backup files.

This guide covers SQLite backup methods using the SQLite command-line interface, SQL commands, Python, shell scripts, scheduled jobs, and production backup practices.

# 🗁 Understand SQLite Database Files

A typical SQLite database may look like this:

```text
application/
├── database/
│   └── application.db
├── src/
└── ...
```

SQLite may create additional files depending on the journal mode.

**Rollback journal mode**

```text
application.db
application.db-journal
```

The journal file records information required to roll back an incomplete transaction.

**Write-ahead logging mode**

```text
application.db
application.db-wal
application.db-shm
```

The WAL file contains committed changes that have not necessarily been checkpointed into the main database file. The shared-memory file coordinates access between database connections.

When using WAL mode, copying only the main `.db` file while the database is active can produce an incomplete or outdated backup.

# 🗁 Install SQLite

Check whether SQLite is installed:

```bash
sqlite3 --version
```

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install sqlite3
```

Verify the installation:

```bash
sqlite3 --version
```

Check the SQLite command-line help:

```bash
sqlite3 --help
```

# 🗁 Locate the Database File

Find SQLite database files in a project directory:

```bash
find /var/www/application \
  -type f \
  \( -name "*.db" -o -name "*.sqlite" -o -name "*.sqlite3" \)
```

Inspect a database file:

```bash
ls -lh /var/www/application/database/application.db
```

Identify the database format:

```bash
file /var/www/application/database/application.db
```

For an application using SQLite, confirm the actual database path from its configuration rather than assuming that every `.db` file is actively used.

# 🗁 Create a Backup Directory

Create a dedicated directory for backups:

```bash
sudo mkdir -p /var/backups/sqlite
```

Assign ownership to the account that runs the backup process:

```bash
sudo chown "$USER":"$(id -gn)" /var/backups/sqlite
```

Restrict directory access:

```bash
chmod 700 /var/backups/sqlite
```

Define the database and backup paths:

```bash
DB_FILE="/var/www/application/database/application.db"
BACKUP_DIR="/var/backups/sqlite"
```

# 🗁 Back Up SQLite Using the SQLite CLI

The SQLite command-line interface provides the `.backup` command.

Run:

```bash
sqlite3 /var/www/application/database/application.db \
  ".backup '/var/backups/sqlite/application-backup.db'"
```

This creates a consistent database backup using SQLite's backup API.

The backup API is designed to handle active database connections and provides a safer approach than simply copying an active database file.

Check the resulting backup:

```bash
ls -lh /var/backups/sqlite/application-backup.db
```

# 🗁 Create a Timestamped Backup

Use a timestamp to prevent backup files from overwriting one another:

```bash
DATE="$(date +%F_%H-%M-%S)"

sqlite3 /var/www/application/database/application.db \
  ".backup '/var/backups/sqlite/application-$DATE.db'"
```

Example output:

```text
/var/backups/sqlite/
├── application-2026-12-05_02-00-00.db
├── application-2026-12-06_02-00-00.db
└── application-2026-12-07_02-00-00.db
```

Timestamped backups make it easier to identify recovery points and implement retention policies.

# 🗁 Use the SQLite Online Backup API

SQLite provides an Online Backup API that copies a database while it is being accessed.

The CLI `.backup` command uses this API.

Applications can also use the API directly through SQLite libraries.

For Python, the `sqlite3` module provides the `Connection.backup()` method:

```python
import sqlite3

source = sqlite3.connect(
    "/var/www/application/database/application.db"
)

destination = sqlite3.connect(
    "/var/backups/sqlite/application-backup.db"
)

try:
    source.backup(destination)
    print("SQLite backup completed successfully.")
finally:
    destination.close()
    source.close()
```

The backup API supports copying an active database without requiring the application to stop all database activity.

For large databases, the backup can be performed incrementally by specifying the number of pages copied per step.

```python
import sqlite3
import time

source = sqlite3.connect(
    "/var/www/application/database/application.db"
)

destination = sqlite3.connect(
    "/var/backups/sqlite/application-backup.db"
)

try:
    source.backup(
        destination,
        pages=100,
        sleep=0.1
    )

    print("Incremental backup completed.")
finally:
    destination.close()
    source.close()
```

The `pages` argument controls how many database pages are copied per step. The `sleep` argument specifies the delay between steps when additional work is needed.

# 🗁 Back Up SQLite Using SQL

SQLite supports the `VACUUM INTO` SQL statement, which creates a copy of the database.

Open the database:

```bash
sqlite3 /var/www/application/database/application.db
```

Execute:

```sql
VACUUM INTO '/var/backups/sqlite/application-vacuum-backup.db';
```

Exit the SQLite shell:

```sql
.quit
```

`VACUUM INTO` creates a compact database copy and removes unused pages from the copied database.

Important considerations:

* The destination file must not already exist.
* The destination directory must be writable.
* The operation may require additional disk space.
* It can take time for large databases.
* It is not a replacement for a complete backup retention strategy.

# 🗁 Back Up SQLite with Python

Python includes the `sqlite3` module in its standard library.

Create a backup script:

```bash
nano sqlite-backup.py
```

Add:

```python
import sqlite3
from pathlib import Path
from datetime import datetime

DB_FILE = Path(
    "/var/www/application/database/application.db"
)

BACKUP_DIR = Path("/var/backups/sqlite")

BACKUP_DIR.mkdir(
    parents=True,
    exist_ok=True
)

timestamp = datetime.now().strftime(
    "%Y-%m-%d_%H-%M-%S"
)

backup_file = BACKUP_DIR / (
    f"application-{timestamp}.db"
)

if not DB_FILE.is_file():
    raise FileNotFoundError(
        f"Database not found: {DB_FILE}"
    )

source = sqlite3.connect(str(DB_FILE))
destination = sqlite3.connect(str(backup_file))

try:
    source.backup(destination)
    print(f"Backup completed: {backup_file}")
finally:
    destination.close()
    source.close()
```

Run the script:

```bash
python3 sqlite-backup.py
```

Check the generated backup:

```bash
ls -lh /var/backups/sqlite/
```

# 🗁 Create a Compressed SQLite Backup

SQLite backup files can be compressed to reduce storage consumption.

Use gzip:

```bash
gzip -k /var/backups/sqlite/application-backup.db
```

The `-k` option keeps the original file.

The resulting files are:

```text
application-backup.db
application-backup.db.gz
```

For a timestamped backup:

```bash
DATE="$(date +%F_%H-%M-%S)"

sqlite3 /var/www/application/database/application.db \
  ".backup '/var/backups/sqlite/application-$DATE.db'"

gzip "/var/backups/sqlite/application-$DATE.db"
```

Inspect the compressed file:

```bash
ls -lh /var/backups/sqlite/
```

# 🗁 Create a Backup Using SQLite Dump

The `.dump` command exports database contents as SQL statements.

Create a SQL backup:

```bash
sqlite3 /var/www/application/database/application.db \
  ".dump" \
  > /var/backups/sqlite/application-backup.sql
```

The output contains SQL statements that can recreate the database schema and data.

Example output:

```sql
PRAGMA foreign_keys=OFF;
BEGIN TRANSACTION;

CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);

INSERT INTO users VALUES(
    1,
    'Alice',
    'alice@example.com'
);

COMMIT;
```

The actual output depends on the database schema and contents.

SQL dump files are useful for:

* Inspecting database structure.
* Moving data between SQLite versions.
* Reviewing schema changes.
* Version-controlling small database fixtures.
* Creating portable logical exports.

A SQL dump is generally larger than a binary database backup and may take longer to restore.

# 🗁 Compress a SQL Dump

Create and compress a SQL dump:

```bash
sqlite3 /var/www/application/database/application.db \
  ".dump" \
  | gzip > /var/backups/sqlite/application-backup.sql.gz
```

Inspect the file:

```bash
ls -lh /var/backups/sqlite/application-backup.sql.gz
```

Check the gzip archive:

```bash
gzip -t /var/backups/sqlite/application-backup.sql.gz
```

A successful gzip integrity check confirms that the compressed stream is readable. It does not independently prove that the SQL dump can recreate a valid application database.

# 🗁 Back Up a SQLite Database in WAL Mode

Check the journal mode:

```bash
sqlite3 /var/www/application/database/application.db \
  "PRAGMA journal_mode;"
```

Possible output:

```text
wal
```

When WAL mode is enabled, committed changes may exist in the `-wal` file until checkpointing occurs.

Use the SQLite backup API instead of copying only the main database file.

Example:

```bash
sqlite3 /var/www/application/database/application.db \
  ".backup '/var/backups/sqlite/application-wal-backup.db'"
```

Alternatively, use Python:

```python
import sqlite3

with sqlite3.connect(
    "/var/www/application/database/application.db"
) as source:
    with sqlite3.connect(
        "/var/backups/sqlite/application-wal-backup.db"
    ) as destination:
        source.backup(destination)
```

The backup API includes committed data visible to the source connection.

Do not assume that manually copying the `.db` file while SQLite is active captures all committed data.

# 🗁 Inspect SQLite Journal Mode

Check the database journal mode:

```bash
sqlite3 /var/www/application/database/application.db \
  "PRAGMA journal_mode;"
```

Change to WAL mode when appropriate:

```bash
sqlite3 /var/www/application/database/application.db \
  "PRAGMA journal_mode=WAL;"
```

WAL mode can improve read/write concurrency for many workloads, but it changes how database files are managed.

Use the backup API regardless of journal mode when creating an online backup.

# 🗁 Verify SQLite Backup Integrity

Run SQLite's integrity check against the backup:

```bash
sqlite3 /var/backups/sqlite/application-backup.db \
  "PRAGMA integrity_check;"
```

Expected output:

```text
ok
```

Check foreign-key consistency:

```bash
sqlite3 /var/backups/sqlite/application-backup.db \
  "PRAGMA foreign_key_check;"
```

No returned rows indicate that the check found no foreign-key violations.

Inspect database tables:

```bash
sqlite3 /var/backups/sqlite/application-backup.db \
  ".tables"
```

Inspect the schema:

```bash
sqlite3 /var/backups/sqlite/application-backup.db \
  ".schema"
```

Check the database file size:

```bash
du -h /var/backups/sqlite/application-backup.db
```

# 🗁 Create an Automated SQLite Backup Script

Create the script:

```bash
sudo nano /usr/local/bin/sqlite-backup.sh
```

Add:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

DB_FILE="/var/www/application/database/application.db"
BACKUP_DIR="/var/backups/sqlite"
DATE="$(date +%F_%H-%M-%S)"
BACKUP_FILE="$BACKUP_DIR/application-$DATE.db"
LOG_FILE="/var/log/sqlite-backup.log"

log() {
    echo "[$(date '+%F %T')] $*" | tee -a "$LOG_FILE"
}

if [[ ! -f "$DB_FILE" ]]; then
    log "ERROR: Database file not found: $DB_FILE"
    exit 1
fi

mkdir -p "$BACKUP_DIR"

log "Starting SQLite backup."

if sqlite3 "$DB_FILE" ".backup '$BACKUP_FILE'" \
    >>"$LOG_FILE" 2>&1
then
    log "Backup command completed."
else
    log "ERROR: SQLite backup failed."
    rm -f "$BACKUP_FILE"
    exit 1
fi

if [[ ! -s "$BACKUP_FILE" ]]; then
    log "ERROR: Backup file is missing or empty."
    exit 1
fi

if [[ "$(sqlite3 "$BACKUP_FILE" 'PRAGMA integrity_check;')" != "ok" ]]; then
    log "ERROR: SQLite integrity check failed."
    exit 1
fi

log "Backup verified: $BACKUP_FILE"

gzip "$BACKUP_FILE"

log "Compressed backup created."

# Remove compressed backups older than 30 days.
find "$BACKUP_DIR" \
    -type f \
    -name 'application-*.db.gz' \
    -mtime +30 \
    -delete

log "SQLite backup process completed."
```

Make the script executable:

```bash
sudo chmod 750 /usr/local/bin/sqlite-backup.sh
```

Run it:

```bash
sudo /usr/local/bin/sqlite-backup.sh
```

Review the generated files:

```bash
sudo ls -lh /var/backups/sqlite/
```

Review the log:

```bash
sudo tail -n 50 /var/log/sqlite-backup.log
```

The script performs a logical SQLite backup, verifies the database integrity, compresses the backup, and removes matching compressed backups older than 30 days.

Ensure that the account executing the script can read the source database, write to the backup directory, and write to the log file.

# 🗁 Schedule Automatic Backups with Cron

Open the root user's crontab:

```bash
sudo crontab -e
```

Add a daily backup at 2:00 AM:

```cron
0 2 * * * /usr/local/bin/sqlite-backup.sh
```

For a backup every six hours:

```cron
0 */6 * * * /usr/local/bin/sqlite-backup.sh
```

Verify the scheduled jobs:

```bash
sudo crontab -l
```

Cron executes jobs in a limited environment. Use absolute paths and ensure the backup script has the correct permissions.

# 🗁 Store SQLite Backups Remotely

A backup stored on the same disk as the original database may be lost if the disk fails.

Copy backups to a separate server:

```bash
scp \
  /var/backups/sqlite/application-2026-12-05_02-00-00.db.gz \
  backup-user@backup-server:/srv/backups/sqlite/
```

Use `rsync` for repeated synchronization:

```bash
rsync -av \
  /var/backups/sqlite/ \
  backup-user@backup-server:/srv/backups/sqlite/
```

For cloud storage, use an approved provider's CLI or backup integration.

Remote backup storage should support:

* Encryption in transit.
* Encryption at rest.
* Restricted access.
* Retention policies.
* Versioning or immutability where appropriate.
* Monitoring and transfer verification.

# 🗁 Create a Backup Manifest

A manifest records useful information about each backup.

Create a SHA-256 checksum:

```bash
sha256sum /var/backups/sqlite/application-backup.db \
  > /var/backups/sqlite/application-backup.db.sha256
```

Verify the checksum later:

```bash
sha256sum -c /var/backups/sqlite/application-backup.db.sha256
```

Example manifest:

```text
Backup file: application-backup.db
Database: application.db
Backup method: SQLite Online Backup API
Backup date: 2026-12-05
SQLite version: 3.x
Checksum algorithm: SHA-256
```

A checksum helps detect accidental modification or corruption during storage and transfer. It does not replace a restore test.

# 🗁 Backup Workflow

The following workflow summarizes an automated SQLite backup process:

```mermaid
flowchart TD
    A["Start backup job"] --> B["Check source database"]
    B --> C{"Database available?"}
    C -->|No| D["Log failure and exit"]
    C -->|Yes| E["Create timestamped backup"]
    E --> F["Verify backup file"]
    F --> G["Run integrity check"]
    G --> H{"Integrity valid?"}
    H -->|No| I["Log error and investigate"]
    H -->|Yes| J["Compress backup"]
    J --> K["Transfer to remote storage"]
    K --> L["Apply retention policy"]
    L --> M["Log completion"]
```

# 🗁 Common SQLite Backup Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Database is locked | Concurrent transactions or locking conflict | Use the SQLite backup API and review transaction activity |
| Backup is outdated | Only the main database file was copied while WAL was active | Use `.backup` or the Online Backup API |
| Permission denied | Backup process lacks filesystem permissions | Correct directory and file permissions |
| Disk full | Insufficient backup storage | Free space or use remote storage |
| Backup file is empty | Backup command failed | Check exit status and logs |
| Integrity check fails | Corrupt or incomplete database copy | Preserve the original and investigate the source and backup |
| WAL-related issues | Incorrect handling of WAL files | Use SQLite-managed backup procedures |
| Cron backup did not run | Incorrect paths or execution permissions | Check crontab, service logs, and script permissions |
| Compression failed | Insufficient space or invalid input | Check storage capacity and backup file |
| Restore test fails | Incomplete backup or incompatible application assumptions | Validate backups in a staging environment |

# 🗁 SQLite Backup Best Practices

**Use the Online Backup API**

Prefer `.backup` or an SQLite library's backup method for live databases.

**Do not copy only the main file during active WAL operation**

Committed data may still reside in the WAL file.

**Keep multiple backup copies**

Store independent backup copies across separate storage systems.

**Follow the 3-2-1 backup principle**

* Keep at least three copies of important data.
* Store copies on at least two different storage types or systems.
* Keep at least one copy off-site.

**Verify database integrity**

Run `PRAGMA integrity_check` against generated backups.

**Protect backup files**

Apply restrictive permissions and encryption when backups contain sensitive information.

**Automate backup monitoring**

Monitor command exit codes, backup age, file sizes, available disk space, and transfer status.

**Test restoration**

Periodically restore backups into a separate environment and validate application functionality.

**Define retention policies**

Keep daily, weekly, and monthly backups according to recovery requirements.

# 🗁 Production Backup Checklist

* [ ] Identify the active SQLite database file.
* [ ] Determine the current journal mode.
* [ ] Use the SQLite Online Backup API for active databases.
* [ ] Create timestamped backup files.
* [ ] Verify backup file existence and size.
* [ ] Run `PRAGMA integrity_check`.
* [ ] Run `PRAGMA foreign_key_check` where appropriate.
* [ ] Compress backup files when beneficial.
* [ ] Generate checksums.
* [ ] Store backups on remote storage.
* [ ] Configure encryption and access permissions.
* [ ] Schedule automatic backups.
* [ ] Configure retention and cleanup policies.
* [ ] Monitor backup failures and storage capacity.
* [ ] Perform periodic restoration tests.
* [ ] Document the recovery procedure.

# 🗁 Official Documentation

* SQLite Backup API: <https://www.sqlite.org/backup.html>
* SQLite Command-Line Interface: <https://www.sqlite.org/cli.html>
* SQLite Online Backup API: <https://www.sqlite.org/c3ref/backup_finish.html>
* SQLite WAL Mode: <https://www.sqlite.org/wal.html>
* SQLite VACUUM: <https://www.sqlite.org/lang_vacuum.html>
* SQLite PRAGMA Statements: <https://www.sqlite.org/pragma.html>
* Python SQLite Interface: <https://docs.python.org/3/library/sqlite3.html>

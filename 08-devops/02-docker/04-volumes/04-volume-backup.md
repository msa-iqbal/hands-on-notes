# Docker Volume Backup and Recovery

Docker volumes store persistent application data independently of container lifecycles. However, persistent storage alone does not protect data against accidental deletion, corruption, hardware failure, or application errors.

Volume backup and recovery provide a way to preserve application data and restore it when necessary.

A reliable backup strategy should include:

* Regular backups.
* Consistent backup procedures.
* Secure backup storage.
* Data integrity verification.
* Documented recovery procedures.
* Periodic restoration testing.

This topic focuses on backing up and restoring Docker volumes using Docker containers and standard Linux utilities.

# 🗁 Why Volume Backups Are Important

Docker volumes may contain critical application information, including:

* Database files.
* User-uploaded files.
* Application documents.
* Configuration data.
* Generated reports.
* Persistent application state.

Without backups, deleting a volume can permanently destroy its data.

For example:

```bash
docker volume rm postgres-data
```

Once a volume is removed, its contents are no longer available through Docker.

Backups provide an independent copy that can be restored into a new volume.

# 🗁 Volume Backup Architecture

A common backup strategy uses a temporary container to access the volume and archive its contents.

```mermaid
flowchart TD
    A[Application Container] --> B[Docker Volume]
    B --> C[Backup Container]
    C --> D[Archive Data]
    D --> E[Backup File]
    E --> F[External Backup Storage]
```

The backup container mounts:

* The source volume containing application data.
* A host directory or another storage destination for the backup archive.

This approach avoids depending on the internal structure of the running application container.

# 🗁 Preparing a Backup Environment

Create a named volume:

```bash
docker volume create app-data
```

Create sample data:

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/data \
  alpine:latest \
  sh -c "mkdir -p /data/documents && echo 'Important application data' > /data/documents/file.txt"
```

Verify the data:

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/data,readonly \
  alpine:latest \
  cat /data/documents/file.txt
```

Expected output:

```text
Important application data
```

Create a backup directory on the host:

```bash
mkdir -p backups
```

# 🗁 Backing Up a Docker Volume with tar

The `tar` utility creates an archive containing files and directories.

A temporary Alpine container can mount the volume and create the archive.

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/source,readonly \
  --mount type=bind,source="$(pwd)/backups",target=/backup \
  alpine:latest \
  tar -czf /backup/app-data.tar.gz -C /source .
```

Explanation:

| Option | Description |
|---|---|
| `--rm` | Removes the temporary container after execution |
| `--mount type=volume` | Mounts the source volume |
| `readonly` | Prevents modifications to the source volume |
| `--mount type=bind` | Mounts the host backup directory |
| `tar` | Creates an archive |
| `-c` | Creates a new archive |
| `-z` | Compresses using gzip |
| `-f` | Specifies the archive filename |
| `-C` | Changes directory before archiving |
| `.` | Includes the current directory contents |

The resulting archive is:

```text
backups/
└── app-data.tar.gz
```

The original volume remains unchanged.

# 🗁 Creating Timestamped Backups

Timestamped filenames help distinguish backup versions.

```bash
BACKUP_DIR="$(pwd)/backups"
BACKUP_FILE="app-data-$(date +%Y%m%d-%H%M%S).tar.gz"

mkdir -p "$BACKUP_DIR"

docker run --rm \
  --mount type=volume,source=app-data,target=/source,readonly \
  --mount type=bind,source="$BACKUP_DIR",target=/backup \
  alpine:latest \
  tar -czf "/backup/$BACKUP_FILE" -C /source .
```

Example filename:

```text
app-data-20261129-123000.tar.gz
```

The timestamp makes it easier to identify when a backup was created.

# 🗁 Verifying a Backup Archive

List the backup files:

```bash
ls -lh backups/
```

Inspect archive contents:

```bash
tar -tzf backups/app-data.tar.gz
```

Expected output:

```text
./
./documents/
./documents/file.txt
```

Verify the archive integrity:

```bash
gzip -t backups/app-data.tar.gz
```

A successful command produces no output and exits with status code `0`.

For stronger integrity verification, calculate a checksum:

```bash
sha256sum backups/app-data.tar.gz
```

Save the checksum alongside the backup:

```bash
sha256sum backups/app-data.tar.gz \
  > backups/app-data.tar.gz.sha256
```

Verify it later:

```bash
sha256sum -c backups/app-data.tar.gz.sha256
```

Expected output:

```text
backups/app-data.tar.gz: OK
```

# 🗁 Restoring a Docker Volume

Restoration extracts a backup archive into a Docker volume.

First, create a destination volume:

```bash
docker volume create app-data-restored
```

Restore the archive:

```bash
docker run --rm \
  --mount type=volume,source=app-data-restored,target=/restore \
  --mount type=bind,source="$(pwd)/backups",target=/backup,readonly \
  alpine:latest \
  tar -xzf /backup/app-data.tar.gz -C /restore
```

Explanation:

* `app-data-restored` is the destination volume.
* `/restore` is its mount point.
* `/backup` contains the archive.
* `tar -xzf` extracts the compressed archive.
* `-C /restore` extracts files into the destination volume.

Verify the restored data:

```bash
docker run --rm \
  --mount type=volume,source=app-data-restored,target=/data,readonly \
  alpine:latest \
  cat /data/documents/file.txt
```

Expected output:

```text
Important application data
```

# 🗁 Restoring into an Existing Volume

A backup can also be restored into an existing volume.

However, extracting an archive into a non-empty directory does not automatically remove files that are absent from the archive.

If an exact replacement is required, use a controlled restore procedure:

1. Stop the application using the volume.
2. Preserve the current volume or take a separate backup.
3. Remove or clear the destination data.
4. Extract the archive.
5. Verify ownership and permissions.
6. Start the application.
7. Validate application behavior.

For example, after stopping the application, clear the destination volume:

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/data \
  alpine:latest \
  sh -c "find /data -mindepth 1 -maxdepth 1 -exec rm -rf -- {} +"
```

Then restore:

```bash
docker run --rm \
  --mount type=volume,source=app-data,target=/restore \
  --mount type=bind,source="$(pwd)/backups",target=/backup,readonly \
  alpine:latest \
  tar -xzf /backup/app-data.tar.gz -C /restore
```

The clearing operation is destructive. Confirm the target volume before executing it.

# 🗁 Backing Up Multiple Volumes

Multiple volumes can be backed up individually.

Create volumes:

```bash
docker volume create app-data
docker volume create uploads-data
docker volume create database-data
```

Create a backup script:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_DIR="$(pwd)/backups"

mkdir -p "$BACKUP_DIR"

VOLUMES=(
  app-data
  uploads-data
  database-data
)

TIMESTAMP="$(date +%Y%m%d-%H%M%S)"

for VOLUME in "${VOLUMES[@]}"; do
  echo "Backing up: $VOLUME"

  docker run --rm \
    --mount type=volume,source="$VOLUME",target=/source,readonly \
    --mount type=bind,source="$BACKUP_DIR",target=/backup \
    alpine:latest \
    tar -czf "/backup/${VOLUME}-${TIMESTAMP}.tar.gz" -C /source .

  echo "Completed: $VOLUME"
done

echo "All volume backups completed."
```

Save it as:

```text
backup-volumes.sh
```

Make it executable:

```bash
chmod +x backup-volumes.sh
```

Run it:

```bash
./backup-volumes.sh
```

The resulting directory may look like:

```text
backups/
├── app-data-20261129-123000.tar.gz
├── uploads-data-20261129-123000.tar.gz
└── database-data-20261129-123000.tar.gz
```

# 🗁 Backing Up Database Volumes

Database volumes require special attention because database files may change while the database is running.

A filesystem archive of a live database volume is not automatically a transactionally consistent database backup.

For production databases, use database-native backup mechanisms whenever possible.

For PostgreSQL, a logical backup can be created using `pg_dump`:

```bash
docker exec postgres-db \
  pg_dump -U admin -d appdb \
  > backups/appdb.sql
```

Restore into a database:

```bash
cat backups/appdb.sql | docker exec -i postgres-db \
  psql -U admin -d appdb
```

For MySQL, use `mysqldump`:

```bash
docker exec mysql-db \
  mysqldump -u root -psecret company \
  > backups/company.sql
```

Restore:

```bash
docker exec -i mysql-db \
  mysql -u root -psecret company \
  < backups/company.sql
```

For database-native backups, consider:

* Transaction consistency.
* Database permissions.
* Character encoding.
* Database version compatibility.
* Large database performance.
* Recovery point requirements.
* Recovery time requirements.

Filesystem-level backups of database volumes generally require the database to be stopped or a database-supported snapshot procedure to be used.

# 🗁 Automating Volume Backups

A backup script can be scheduled with cron on a Linux host.

Edit the crontab:

```bash
crontab -e
```

Run a backup every day at 2:00 AM:

```cron
0 2 * * * /opt/docker-backups/backup-volumes.sh >> /var/log/docker-backup.log 2>&1
```

The script should use absolute paths because cron does not necessarily start with the same working directory or environment as an interactive shell.

For production automation, also implement:

* Backup retention.
* Failure notifications.
* Backup integrity checks.
* Monitoring.
* Secure off-host storage.
* Recovery testing.

# 🗁 Backup Retention

Keeping every backup forever can consume significant storage.

A retention policy defines how long backup versions are preserved.

An example policy:

| Backup Type | Retention |
|---|---|
| Daily | 7 days |
| Weekly | 4 weeks |
| Monthly | 12 months |
| Annual | Based on compliance requirements |

A simple cleanup command that deletes backup files older than 30 days:

```bash
find /opt/docker-backups \
  -type f \
  -name '*.tar.gz' \
  -mtime +30 \
  -delete
```

Test the matching files before deletion:

```bash
find /opt/docker-backups \
  -type f \
  -name '*.tar.gz' \
  -mtime +30 \
  -print
```

Retention should account for recovery requirements and regulatory obligations.

# 🗁 Backup Security

Backups may contain sensitive application information.

Protect them by:

* Restricting filesystem permissions.
* Encrypting backup archives.
* Storing copies outside the Docker host.
* Using authenticated remote storage.
* Protecting backup credentials.
* Avoiding public storage locations.
* Verifying backup integrity.
* Monitoring backup access.

Example: encrypt an archive with GPG using symmetric encryption:

```bash
gpg --symmetric --cipher-algo AES256 \
  backups/app-data.tar.gz
```

Decrypt it:

```bash
gpg --output backups/app-data-restored.tar.gz \
  --decrypt backups/app-data.tar.gz.gpg
```

Store encryption keys separately from the backup files.

# 🗁 Backup and Recovery Best Practices

* Back up important volumes regularly.
* Use database-native backup tools for databases.
* Prefer application-consistent backups over uncoordinated filesystem copies.
* Stop or quiesce applications when filesystem consistency requires it.
* Use timestamped backup filenames.
* Verify archive integrity and checksums.
* Store backups on independent storage.
* Encrypt sensitive backup files.
* Implement retention policies.
* Test restoration procedures regularly.
* Document recovery commands and dependencies.
* Monitor backup failures.
* Define Recovery Point Objective (RPO) and Recovery Time Objective (RTO).

# 🗁 Practical Example: Complete Volume Backup and Restore

Create a source volume:

```bash
docker volume create project-data
```

Add sample data:

```bash
docker run --rm \
  --mount type=volume,source=project-data,target=/data \
  alpine:latest \
  sh -c "mkdir -p /data/files && echo 'Project backup test' > /data/files/test.txt"
```

Create a backup directory:

```bash
mkdir -p backups
```

Create a compressed backup:

```bash
docker run --rm \
  --mount type=volume,source=project-data,target=/source,readonly \
  --mount type=bind,source="$(pwd)/backups",target=/backup \
  alpine:latest \
  tar -czf /backup/project-data.tar.gz -C /source .
```

Verify the archive:

```bash
tar -tzf backups/project-data.tar.gz
gzip -t backups/project-data.tar.gz
```

Remove the original volume after confirming that the backup is valid:

```bash
docker volume rm project-data
```

Create a replacement volume:

```bash
docker volume create project-data-restored
```

Restore the archive:

```bash
docker run --rm \
  --mount type=volume,source=project-data-restored,target=/restore \
  --mount type=bind,source="$(pwd)/backups",target=/backup,readonly \
  alpine:latest \
  tar -xzf /backup/project-data.tar.gz -C /restore
```

Verify the restored file:

```bash
docker run --rm \
  --mount type=volume,source=project-data-restored,target=/data,readonly \
  alpine:latest \
  cat /data/files/test.txt
```

Expected output:

```text
Project backup test
```

The backup has successfully restored the data into a new Docker volume.

# 🗁 Summary

Docker volume backup and recovery protect persistent application data against deletion, corruption, and infrastructure failures.

Key concepts:

* Temporary containers can access volumes for backup operations.
* `tar` can create compressed volume archives.
* Backups can be restored into new or existing volumes.
* Checksums help verify archive integrity.
* Database-native tools provide appropriate database backup mechanisms.
* Cron can automate scheduled backups.
* Retention policies control backup storage growth.
* Encryption and off-host storage improve backup security.
* Restoration testing validates recovery procedures.

A backup strategy is only reliable when the stored backups can be successfully restored.

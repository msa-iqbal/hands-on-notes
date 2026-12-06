# Database Not Starting

A database startup failure occurs when a database server cannot initialize or start its database service.

The database service may fail immediately, remain stuck during initialization, repeatedly restart, or terminate after reporting an error.

Database startup failures can affect applications, APIs, background workers, reporting systems, and other services that depend on database availability.

Common symptoms include:

* Database service fails to start.
* Database service repeatedly restarts.
* Database process exits immediately after startup.
* Database remains stuck during initialization.
* Applications report that the database server is unavailable.
* Database logs contain fatal startup errors.
* Database cannot access its data directory.
* Database reports corrupted files or invalid configuration.
* Database fails after a system reboot.
* Database fails after an upgrade or configuration change.

Common causes include:

* Incorrect database configuration.
* Insufficient disk space.
* Incorrect data directory permissions.
* Database port already in use.
* Corrupted database files.
* Missing database directories or files.
* Invalid database version or incompatible data files.
* Memory exhaustion.
* Filesystem errors.
* Incorrect environment variables.
* Failed database recovery.
* Storage device unavailable.
* Operating system resource limits.
* Security policy restrictions.

The correct troubleshooting approach is to identify the startup failure from service status and database logs before modifying database files or configuration.

# 🗁 Understand the Database Startup Process

A database server performs several initialization tasks before accepting client connections.

Typical startup operations include:

1. Load database configuration.
2. Initialize the database process.
3. Check data directory availability.
4. Verify file ownership and permissions.
5. Allocate memory and internal resources.
6. Initialize storage engines.
7. Perform crash recovery when required.
8. Initialize background processes.
9. Bind to the configured network address and port.
10. Start accepting client connections.

```mermaid
flowchart TD
    A["Start Database Service"] --> B["Load Configuration"]
    B --> C["Validate Data Directory"]
    C --> D["Initialize Memory and Storage"]
    D --> E["Perform Recovery if Required"]
    E --> F["Initialize Background Processes"]
    F --> G["Bind Network Port"]
    G --> H{"Startup Successful?"}
    H -->|Yes| I["Accept Client Connections"]
    H -->|No| J["Write Error Logs"]
    J --> K["Service Startup Failure"]
```

A failure at any initialization stage can prevent the database from becoming available.

# 🗁 Check Database Service Status

On Linux systems using systemd, begin by checking the database service status.

PostgreSQL:

```bash
sudo systemctl status postgresql
```

MySQL:

```bash
sudo systemctl status mysql
```

MariaDB:

```bash
sudo systemctl status mariadb
```

Check whether the service is enabled:

```bash
sudo systemctl is-enabled postgresql
```

Replace `postgresql` with the appropriate service name.

Common service states:

| State | Meaning |
|---|---|
| `active (running)` | Service is running |
| `inactive (dead)` | Service is stopped |
| `failed` | Service failed to start or terminated |
| `activating` | Service is starting |
| `deactivating` | Service is stopping |
| `active (exited)` | Service completed its startup command; inspect the actual database process and cluster state |

A service showing `active (running)` does not necessarily guarantee that the database is accepting connections. Verify database readiness separately.

# 🗁 Inspect Database Startup Logs

Logs are usually the most useful source of information when diagnosing startup failures.

PostgreSQL:

```bash
sudo journalctl -u postgresql -n 200 --no-pager
```

MySQL:

```bash
sudo journalctl -u mysql -n 200 --no-pager
```

MariaDB:

```bash
sudo journalctl -u mariadb -n 200 --no-pager
```

Inspect recent logs:

```bash
sudo journalctl -u postgresql --since "30 minutes ago"
```

Follow logs in real time:

```bash
sudo journalctl -u postgresql -f
```

Look for messages containing:

* `FATAL`
* `PANIC`
* `ERROR`
* `Permission denied`
* `No space left on device`
* `Address already in use`
* `Cannot open file`
* `Invalid configuration`
* `Database system was interrupted`
* `Recovery`
* `Out of memory`

Depending on the database installation, application logs may be stored outside the systemd journal.

PostgreSQL log configuration can be inspected with:

```sql
SHOW log_directory;
SHOW log_filename;
SHOW logging_collector;
```

For MySQL:

```sql
SHOW VARIABLES LIKE 'log_error';
```

For MariaDB, inspect the configured error log location:

```sql
SHOW VARIABLES LIKE 'log_error';
```

Do not repeatedly restart the database without examining the first meaningful startup error.

# 🗁 Check Whether the Database Port Is Already in Use

A database cannot bind to a TCP port already occupied by another process.

Common default ports:

| Database | Default port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| MongoDB | 27017 |
| Microsoft SQL Server | 1433 |

Check whether PostgreSQL's default port is occupied:

```bash
sudo ss -ltnp | grep ':5432'
```

Check MySQL:

```bash
sudo ss -ltnp | grep ':3306'
```

Check MongoDB:

```bash
sudo ss -ltnp | grep ':27017'
```

Identify the process:

```bash
sudo lsof -i :5432
```

Possible causes:

* Another database instance is already running.
* A previous database process did not terminate.
* Another application uses the same port.
* A second database cluster is configured to use the same port.
* A container publishes the same host port.

Inspect running database processes:

```bash
ps aux | grep -E '[p]ostgres|[m]ysqld|[m]ariadbd|[m]ongod'
```

Resolve the port conflict by identifying which process should own the port.

If another database instance is legitimately using it, configure a different port for the intended instance and update dependent applications.

Do not terminate an unknown process simply because it occupies the database port.

# 🗁 Check Available Disk Space

Insufficient disk space can prevent database initialization, transaction log creation, temporary file generation, and recovery operations.

Check filesystem usage:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Inspect database directory sizes:

```bash
sudo du -sh /var/lib/postgresql
```

For MySQL or MariaDB:

```bash
sudo du -sh /var/lib/mysql
```

Common disk-space problems include:

* Database data directory is full.
* Transaction logs consume available space.
* Binary logs accumulate without retention management.
* PostgreSQL WAL files consume excessive storage.
* Temporary files fill the filesystem.
* System logs consume available disk space.
* Backup files are stored on the same filesystem as the database.

Find large directories:

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
```

Find large files:

```bash
sudo find /var/lib -xdev -type f -size +1G -print
```

If storage is full:

1. Identify the filesystem with insufficient space.
2. Identify which files are consuming it.
3. Determine whether the files are safe to remove or archive.
4. Expand storage or relocate suitable data when necessary.
5. Recheck available space.
6. Review database logs before restarting the service.

Never manually delete active database files, transaction logs, WAL segments, or InnoDB files to free space.

Use database-supported retention, backup, and log-management procedures.

# 🗁 Check Database Data Directory Permissions

Database services require appropriate ownership and permissions for their data directories.

PostgreSQL:

```bash
sudo ls -ld /var/lib/postgresql
```

MySQL or MariaDB:

```bash
sudo ls -ld /var/lib/mysql
```

Inspect files:

```bash
sudo ls -lah /var/lib/mysql
```

Check the database service account:

```bash
ps -eo user,group,pid,cmd | grep -E '[p]ostgres|[m]ysqld|[m]ariadbd'
```

Typical service accounts include:

* `postgres` for PostgreSQL.
* `mysql` for MySQL.
* `mysql` for MariaDB.

A MySQL data directory may normally be owned by `mysql:mysql`.

If the directory ownership is incorrect and the configured data directory is confirmed, restore ownership using the appropriate service account:

```bash
sudo chown -R mysql:mysql /var/lib/mysql
```

For PostgreSQL, ownership must match the actual PostgreSQL service account and cluster directory.

Do not blindly run recursive ownership changes against an unknown directory.

Before changing permissions:

* Confirm the active data directory.
* Confirm the database service account.
* Inspect the existing ownership.
* Check whether the directory contains mounted storage.
* Preserve required restrictive permissions.

Incorrect permission changes can create additional security and startup problems.

# 🗁 Fix PostgreSQL Startup Failure

PostgreSQL may fail to start because of invalid configuration, unavailable storage, port conflicts, permissions, or recovery errors.

Check the service:

```bash
sudo systemctl status postgresql
```

List PostgreSQL clusters on Debian-based systems:

```bash
pg_lsclusters
```

Example output:

```text
Ver Cluster Port Status Owner    Data directory
16  main    5432 down   postgres /var/lib/postgresql/16/main
```

This command helps identify:

* PostgreSQL version.
* Cluster name.
* Configured port.
* Cluster status.
* Database owner.
* Data directory.

Inspect the cluster configuration:

```bash
sudo pg_ctlcluster 16 main status
```

Check the cluster logs:

```bash
sudo journalctl -u postgresql -n 200 --no-pager
```

Inspect the PostgreSQL configuration:

```bash
sudo -u postgres psql -c "SHOW config_file;"
```

This SQL command requires a running PostgreSQL server. If the server cannot start, inspect the configuration path reported by the cluster information or package configuration.

Common PostgreSQL configuration files include:

```text
postgresql.conf
pg_hba.conf
pg_ident.conf
```

Check configuration syntax where possible:

```bash
sudo -u postgres postgres \
  -D /var/lib/postgresql/16/main \
  -C config_file
```

Use the actual cluster data directory and the correct PostgreSQL version.

After correcting a confirmed configuration or resource problem, start the cluster:

```bash
sudo pg_ctlcluster 16 main start
```

Alternatively:

```bash
sudo systemctl start postgresql
```

Verify:

```bash
pg_lsclusters
```

Test database readiness:

```bash
pg_isready -h localhost -p 5432
```

Expected successful output resembles:

```text
localhost:5432 - accepting connections
```

Do not initialize a new PostgreSQL cluster over an existing data directory to resolve a startup failure.

# 🗁 PostgreSQL Recovery and WAL Problems

PostgreSQL performs crash recovery after an unexpected shutdown.

During recovery, it uses Write-Ahead Log (WAL) records to restore database consistency.

Inspect startup logs for messages related to:

* Database system was interrupted.
* Automatic recovery.
* Redo starts at.
* Redo done.
* Invalid checkpoint record.
* Could not locate a valid checkpoint record.
* WAL segment missing.
* Requested WAL segment has already been removed.

A normal crash-recovery process may take time, particularly for large databases.

Do not interrupt recovery simply because startup appears slower than usual.

If PostgreSQL reports missing or corrupted WAL files:

1. Preserve the database directory.
2. Record the exact recovery error.
3. Verify available backups and WAL archives.
4. Determine whether the server uses replication or point-in-time recovery.
5. Identify the correct recovery procedure.
6. Restore from a consistent backup when required.

Do not delete WAL files or manually modify recovery configuration without understanding the recovery state.

`pg_resetwal` is an advanced last-resort utility for specific WAL-control problems. It can result in database inconsistency or data loss and should not be used as a routine startup repair command.

# 🗁 Fix MySQL Startup Failure

MySQL may fail to start because of InnoDB initialization errors, invalid configuration, disk-space problems, permissions, or port conflicts.

Check service status:

```bash
sudo systemctl status mysql
```

Inspect logs:

```bash
sudo journalctl -u mysql -n 200 --no-pager
```

Inspect the configured error log:

```bash
sudo mysql -e "SHOW VARIABLES LIKE 'log_error';"
```

If the server cannot start, inspect the MySQL configuration files directly.

Common configuration locations include:

```text
/etc/mysql/my.cnf
/etc/mysql/mysql.conf.d/mysqld.cnf
/etc/my.cnf
```

Inspect the configuration:

```bash
sudo grep -RniE 'datadir|port|socket|innodb|log_error' /etc/mysql/
```

Check the data directory:

```bash
sudo ls -lah /var/lib/mysql
```

Check ownership:

```bash
sudo stat /var/lib/mysql
```

Check disk space:

```bash
df -h
```

Check port usage:

```bash
sudo ss -ltnp | grep ':3306'
```

After identifying and correcting the actual issue, start MySQL:

```bash
sudo systemctl start mysql
```

Check status:

```bash
sudo systemctl status mysql
```

Test readiness:

```bash
mysqladmin ping -h localhost
```

A successful response indicates that the server is responding to the ping request. It does not establish that application authentication and database permissions are correct.

# 🗁 Troubleshoot MySQL InnoDB Initialization Errors

InnoDB is the default transactional storage engine for many MySQL installations.

Startup failures may involve:

* InnoDB system tablespace.
* Redo logs.
* Undo tablespaces.
* Data dictionary.
* File corruption.
* Insufficient disk space.
* Storage device failures.

Inspect the MySQL error log for messages mentioning:

```text
InnoDB
ibdata
ib_logfile
redo log
data dictionary
corruption
```

Check the storage directory:

```bash
sudo ls -lah /var/lib/mysql
```

Check filesystem health and available storage.

If the logs indicate InnoDB corruption:

1. Stop repeated restart attempts.
2. Preserve a copy of the database files where possible.
3. Record the complete error messages.
4. Identify the affected MySQL version.
5. Check available backups.
6. Follow the documented InnoDB recovery procedure for that version.

InnoDB forced recovery settings should only be used as a controlled data-recovery measure.

If `innodb_force_recovery` is necessary, begin with the lowest possible recovery level and increase it only when required by a documented recovery procedure.

The purpose is generally to obtain a logical dump of recoverable data, not to resume normal production operation.

After recovery, rebuild or restore the database using a verified consistent backup or recovered logical dump.

Never delete `ibdata1`, redo logs, or other InnoDB files as a generic startup fix.

# 🗁 Fix MariaDB Startup Failure

MariaDB uses many MySQL-compatible configuration and administration concepts, but version-specific behavior must be considered.

Check the service:

```bash
sudo systemctl status mariadb
```

Inspect logs:

```bash
sudo journalctl -u mariadb -n 200 --no-pager
```

Inspect the data directory:

```bash
sudo ls -lah /var/lib/mysql
```

Check the configuration:

```bash
sudo grep -RniE 'datadir|port|socket|innodb|log_error' /etc/mysql/
```

Validate the configured storage path and service ownership.

After resolving the underlying problem:

```bash
sudo systemctl start mariadb
```

Verify:

```bash
sudo systemctl status mariadb
```

Test readiness:

```bash
mariadb-admin ping
```

For InnoDB or Aria storage errors, preserve the database files and follow the recovery process appropriate to the installed MariaDB version.

Do not apply MySQL recovery commands or configuration assumptions without confirming compatibility with the MariaDB release.

# 🗁 Fix MongoDB Startup Failure

MongoDB may fail to start because of an unavailable database path, incorrect permissions, invalid configuration, port conflicts, or storage-engine problems.

Check the service:

```bash
sudo systemctl status mongod
```

Inspect logs:

```bash
sudo journalctl -u mongod -n 200 --no-pager
```

Inspect MongoDB configuration:

```bash
sudo nano /etc/mongod.conf
```

Check the configured database path:

```yaml
storage:
  dbPath: /var/lib/mongodb
```

Check directory ownership:

```bash
sudo ls -ld /var/lib/mongodb
```

Check disk space:

```bash
df -h
```

Check the default port:

```bash
sudo ss -ltnp | grep ':27017'
```

Check MongoDB's configured log path:

```yaml
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
```

If the configuration and data directory are valid, start the service:

```bash
sudo systemctl start mongod
```

Verify:

```bash
sudo systemctl status mongod
```

Test readiness:

```bash
mongosh --eval "db.adminCommand({ ping: 1 })"
```

If the storage engine reports corruption or recovery problems, preserve the database files and follow the MongoDB recovery procedure for the installed version.

Do not remove the MongoDB data directory or its journal files to force startup.

# 🗁 Check Database Configuration Errors

A database may fail to start after an incorrect configuration change.

Common examples include:

* Invalid configuration syntax.
* Unsupported configuration options.
* Invalid file paths.
* Incorrect port values.
* Invalid memory settings.
* Duplicate configuration directives.
* Incorrect socket configuration.
* Invalid TLS certificate paths.
* Unsupported authentication settings.

For PostgreSQL, inspect configuration files:

```bash
sudo grep -nEv '^[[:space:]]*(#|$)' \
  /etc/postgresql/16/main/postgresql.conf
```

For MySQL or MariaDB:

```bash
sudo mysqld --validate-config
```

For MongoDB, inspect:

```bash
sudo mongod --config /etc/mongod.conf --outputConfig
```

The exact validation options and behavior depend on the database version.

Before modifying configuration:

1. Back up the current configuration file.
2. Identify the setting mentioned in the startup log.
3. Compare it with the installed database version.
4. Correct only the confirmed problem.
5. Validate the configuration.
6. Restart the service.
7. Check logs and readiness.

# 🗁 Check Memory and Operating System Resource Limits

Database startup may fail when the operating system cannot allocate required memory or other resources.

Inspect memory:

```bash
free -h
```

Inspect memory pressure:

```bash
vmstat 1 5
```

Inspect system-wide resource limits:

```bash
ulimit -a
```

Inspect kernel messages:

```bash
sudo dmesg -T | grep -iE 'out of memory|oom|killed process'
```

Inspect systemd resource restrictions:

```bash
sudo systemctl show postgresql \
  --property=MemoryMax \
  --property=TasksMax
```

Replace the service name as required.

Possible causes include:

* Insufficient available RAM.
* Excessive database memory configuration.
* Operating system OOM termination.
* Process or task limits.
* File descriptor limits.
* Container memory restrictions.

For containerized databases, inspect the container's memory limit and resource usage:

```bash
docker stats
```

Do not increase memory limits blindly. First identify whether the database configuration or the operating system resource allocation is responsible.

# 🗁 Check Filesystem and Storage Availability

A database may fail to start when its underlying storage device is missing, read-only, or reporting filesystem errors.

Inspect mounted filesystems:

```bash
findmnt
```

Inspect the database directory's mount:

```bash
findmnt /var/lib/postgresql
```

Use the actual data directory for the installed database.

Check filesystem status:

```bash
lsblk -f
```

Check kernel storage messages:

```bash
sudo dmesg -T | grep -iE 'I/O error|filesystem|ext4|xfs|nvme|ata'
```

Potential problems include:

* Storage volume not mounted.
* Filesystem mounted read-only.
* Disk or controller errors.
* Missing network storage.
* Incorrect mount configuration.
* Filesystem corruption.
* Insufficient storage capacity.

If the database directory resides on a separate volume, confirm that the volume is mounted before starting the database.

Do not run filesystem repair tools against a mounted, active filesystem.

Use the appropriate filesystem-specific repair procedure, generally from a maintenance or recovery environment.

# 🗁 Fix Database Startup After System Reboot

A database may work normally but fail after a server restart.

Common reasons include:

* Database service is not enabled.
* Database storage mounts too late.
* Required environment files are unavailable.
* Dependency services have not started.
* Network-mounted storage is unavailable.
* Incorrect service ordering.
* Startup timeout.

Check whether the service is enabled:

```bash
sudo systemctl is-enabled postgresql
```

Enable it when automatic startup is required:

```bash
sudo systemctl enable postgresql
```

Inspect service dependencies:

```bash
systemctl list-dependencies postgresql
```

Inspect startup logs from the current boot:

```bash
sudo journalctl -u postgresql -b --no-pager
```

If the database uses a separate mounted data volume, ensure the service starts only after that volume is available.

For systemd-managed services, review the unit's mount dependencies and startup ordering.

Avoid adding arbitrary startup delays as a substitute for correcting missing service dependencies.

# 🗁 Fix Database Startup in Docker

A database container may fail because of invalid environment variables, incorrect volume permissions, missing storage, port conflicts, or corrupted data.

List containers:

```bash
docker ps -a
```

Inspect the database container:

```bash
docker inspect database
```

Inspect logs:

```bash
docker logs database
```

For Docker Compose:

```bash
docker compose ps
```

```bash
docker compose logs database
```

Inspect the resolved Compose configuration:

```bash
docker compose config
```

Be careful: resolved configuration output may contain sensitive values.

Check volume mappings:

```bash
docker inspect database \
  --format '{{json .Mounts}}'
```

Check whether the host directory exists:

```bash
ls -ld /path/to/database-data
```

Common container startup problems:

| Problem | Investigation |
|---|---|
| Container exits immediately | Inspect container logs |
| Permission denied | Verify mounted directory ownership |
| Port conflict | Check host port usage |
| Data directory missing | Verify volume mapping |
| Configuration invalid | Inspect database configuration |
| Environment variable invalid | Check supported image variables |
| Disk full | Check host filesystem capacity |

Restart the container only after correcting the underlying problem:

```bash
docker compose up -d database
```

Verify:

```bash
docker compose ps
```

Inspect logs again:

```bash
docker compose logs --tail=100 database
```

Avoid deleting named volumes or running `docker compose down -v` as a routine troubleshooting step. These actions can permanently remove database data.

# 🗁 Fix Database Startup in Kubernetes

A database Pod may fail because of storage attachment problems, incorrect configuration, insufficient resources, or database initialization errors.

List Pods:

```bash
kubectl get pods -A
```

Inspect the database Pod:

```bash
kubectl describe pod database-0 -n production
```

Inspect logs:

```bash
kubectl logs database-0 -n production
```

If the container restarted, inspect its previous logs:

```bash
kubectl logs database-0 -n production --previous
```

Check StatefulSets:

```bash
kubectl get statefulsets -n production
```

Inspect persistent volume claims:

```bash
kubectl get pvc -n production
```

Inspect persistent volumes:

```bash
kubectl get pv
```

Check recent events:

```bash
kubectl get events -n production \
  --sort-by=.metadata.creationTimestamp
```

Common problems:

* Persistent volume claim is pending.
* Volume cannot attach to the node.
* Storage mount permissions are incorrect.
* Database container runs out of memory.
* Invalid Secret or ConfigMap.
* Database image version is incompatible with existing data.
* Startup probe fails.
* Database initialization script fails.

Do not delete a database PVC or StatefulSet merely to resolve a startup failure.

Preserve persistent storage and investigate the database logs before making changes.

# 🗁 Verify Database Readiness

A database service can be running without being ready to accept client connections.

Use database-specific readiness checks.

PostgreSQL:

```bash
pg_isready -h localhost -p 5432
```

MySQL:

```bash
mysqladmin ping -h localhost
```

MariaDB:

```bash
mariadb-admin ping -h localhost
```

MongoDB:

```bash
mongosh --eval "db.adminCommand({ ping: 1 })"
```

Check listening ports:

```bash
sudo ss -ltnp
```

For PostgreSQL, inspect readiness using SQL after the server accepts connections:

```sql
SELECT
    version(),
    current_database(),
    current_user;
```

For MySQL:

```sql
SELECT
    VERSION(),
    DATABASE(),
    CURRENT_USER();
```

For MongoDB:

```javascript
db.adminCommand({ ping: 1 })
```

Verify that the application can connect after the database becomes ready.

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Database Does Not Start"] --> B["Check Service Status"]
    B --> C["Inspect Startup Logs"]
    C --> D{"Configuration Error?"}
    D -->|Yes| E["Validate and Correct Configuration"]
    D -->|No| F{"Disk or Storage Problem?"}
    F -->|Yes| G["Restore Storage Availability or Capacity"]
    F -->|No| H{"Permission Problem?"}
    H -->|Yes| I["Correct Data Directory Ownership and Permissions"]
    H -->|No| J{"Port Conflict?"}
    J -->|Yes| K["Resolve Port Conflict"]
    J -->|No| L{"Recovery or Data Corruption?"}
    L -->|Yes| M["Preserve Data and Follow Recovery Procedure"]
    L -->|No| N{"Memory or Resource Limit?"}
    N -->|Yes| O["Correct Resource Allocation"]
    N -->|No| P["Investigate Database-Specific Startup Errors"]
    E --> Q["Start Database Service"]
    G --> Q
    I --> Q
    K --> Q
    M --> Q
    O --> Q
    P --> Q
    Q --> R{"Database Ready?"}
    R -->|Yes| S["Test Application Connectivity"]
    R -->|No| C
```

# 🗁 Prevent Database Startup Failures

* Monitor available disk space and inode usage.
* Maintain sufficient memory and CPU resources.
* Monitor database service health.
* Maintain regular database backups.
* Test database restoration procedures.
* Validate configuration changes before deployment.
* Keep database software and extensions compatible.
* Monitor storage device health.
* Ensure database data directories have correct ownership.
* Use dedicated database service accounts.
* Configure systemd startup dependencies correctly.
* Maintain appropriate database log retention.
* Monitor PostgreSQL WAL and MySQL binary log growth.
* Use reliable storage for database files.
* Avoid manual modification of database internal files.
* Maintain documented database recovery procedures.
* Test upgrades in a staging environment.
* Monitor container and Kubernetes storage resources.
* Use database-specific readiness checks.
* Maintain sufficient free space for crash recovery and maintenance operations.

# 🗁 Verification Checklist

After resolving a database startup failure, verify:

* [ ] Database service starts successfully.
* [ ] Service remains active without repeated restarts.
* [ ] Startup logs no longer report fatal errors.
* [ ] Database configuration is valid.
* [ ] Data directory is accessible.
* [ ] Ownership and permissions are correct.
* [ ] Required storage volumes are mounted.
* [ ] Sufficient disk space and inodes are available.
* [ ] Database port is available.
* [ ] Memory and process limits are sufficient.
* [ ] Database recovery completes successfully.
* [ ] Database accepts local connections.
* [ ] Database accepts authorized remote connections.
* [ ] Application connectivity is restored.
* [ ] Database data and tables are accessible.
* [ ] Backup and recovery procedures remain intact.
* [ ] Monitoring reports the database as healthy.

# 🗁 Summary

A database startup failure can result from configuration errors, insufficient storage, incorrect permissions, port conflicts, resource exhaustion, or database recovery problems.

The most effective troubleshooting process is to:

1. Check the database service status.
2. Inspect startup logs for the first meaningful error.
3. Verify disk space, memory, and storage availability.
4. Check database configuration and data directory permissions.
5. Identify port conflicts.
6. Investigate database-specific recovery or storage-engine errors.
7. Correct the underlying problem without modifying internal database files unnecessarily.
8. Start the database service.
9. Verify readiness using database-specific tools.
10. Test application connectivity and monitor the service.

Always preserve database files before performing recovery operations. A successful service restart is not sufficient by itself; verify that the database is ready and that application data remains accessible.

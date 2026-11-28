# PostgreSQL pg_restore

`pg_restore` is a PostgreSQL command-line utility used to restore database objects and data from backup archives created by `pg_dump`.

It supports three archive formats:

* Custom format.
* Directory format.
* Tar format.

Unlike plain SQL backups, these archive formats contain a structured table of contents that allows selective restoration and flexible execution.

`pg_restore` is particularly useful for:

* Restoring complete databases.
* Restoring selected tables or schemas.
* Restoring database objects individually.
* Restoring backups in parallel.
* Restoring into an existing database.
* Migrating databases between PostgreSQL servers.

# 🗁 How pg_restore Works

A typical restoration workflow looks like this:

```text
       PostgreSQL Backup
              |
              v
         pg_restore
              |
              v
       Read Archive Contents
              |
              v
       Select Objects to Restore
              |
              v
       Execute Restoration
              |
              v
        Target Database
```

`pg_restore` reads the archive and executes the required SQL commands to recreate database objects and restore data.

It can restore objects in dependency-aware order and supports different restoration strategies.

# 🗁 Supported Backup Formats

`pg_restore` supports archive formats produced by `pg_dump`.

| Format | Description | Supported |
| --- | --- | --- |
| Custom | Single structured archive file | Yes |
| Directory | Directory containing archive files | Yes |
| Tar | Tar archive | Yes |
| Plain SQL | Text-based SQL script | No |

Plain SQL backups must be restored using `psql`.

Example of creating supported archives:

```bash
pg_dump -F c -d company_db -f company.backup

pg_dump -F d -d company_db -f company_backup

pg_dump -F t -d company_db -f company.tar
```

# 🗁 Basic Syntax

The general syntax is:

```bash
pg_restore [OPTIONS] [ARCHIVE_FILE]
```

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    company.backup
```

Important options:

| Option | Description |
| --- | --- |
| `-h` | PostgreSQL server hostname |
| `-p` | PostgreSQL server port |
| `-U` | Database username |
| `-d` | Destination database |
| `-j` | Number of parallel jobs |
| `-v` | Verbose output |
| `-f` | Output file instead of executing against a database |
| `-c` | Clean or drop objects before recreating them |
| `-C` | Create the target database |
| `-t` | Restore selected table |
| `-n` | Restore selected schema |
| `-l` | List archive contents |
| `-L` | Restore using a specified table-of-contents list |
| `-a` | Restore data only |
| `-s` | Restore schema only |
| `-e` | Exit on an error |
| `-j` | Parallel restoration |
| `--no-owner` | Skip ownership restoration |
| `--no-acl` | Skip privilege restoration |
| `--if-exists` | Use IF EXISTS with clean operations |

# 🗁 Create a Destination Database

Before restoring an archive, create the destination database if it does not already exist.

Example:

```bash
createdb -U postgres company_db_restore
```

Alternatively, use SQL:

```sql
CREATE DATABASE company_db_restore;
```

Connect to the destination database and verify it:

```bash
psql -U postgres -d company_db_restore
```

# 🗁 Basic Database Restoration

Restore a custom-format archive:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    company.backup
```

Restore a directory-format archive:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    company_backup
```

Restore a tar-format archive:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    company.tar
```

The destination database must have appropriate permissions and compatible prerequisites.

# 🗁 Restore with Verbose Output

Use `-v` to display detailed restoration information.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -v \
    company.backup
```

Verbose output helps identify:

* Objects being restored.
* SQL commands being executed.
* Restoration progress.
* Errors encountered during restoration.

This is particularly useful when troubleshooting large backups.

# 🗁 Restore Using Parallel Jobs

Parallel restoration allows multiple archive objects to be restored concurrently.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -j 4 \
    company.backup
```

Here:

* `-j 4` specifies four parallel jobs.
* PostgreSQL can restore eligible objects concurrently.
* The archive must be in custom or directory format.

Parallel restoration can significantly reduce recovery time for suitable databases.

However, the actual speed depends on:

* CPU availability.
* Disk performance.
* Database size.
* Object dependencies.
* Available database connections.
* Server workload.

Tar archives do not support parallel restoration.

# 🗁 Clean Existing Objects Before Restoration

Use `--clean` or `-c` to drop objects before recreating them.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --clean \
    company.backup
```

This is useful when restoring into a database that already contains objects from an earlier restoration.

However, dropping objects can remove existing data.

Use `--if-exists` with `--clean` to avoid errors when an object does not exist:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --clean \
    --if-exists \
    company.backup
```

`--clean` does not automatically guarantee that the destination database becomes an exact copy of the source. Objects not represented in the archive may remain.

For a clean replacement, a separately created empty database is often a simpler approach.

# 🗁 Create the Database During Restoration

Use `-C` or `--create` to request that `pg_restore` create the database.

Example:

```bash
pg_restore \
    -U postgres \
    -C \
    -d postgres \
    company.backup
```

When using `--create`, the database specified with `-d` is the initial connection database.

The archive's database name is used as the target database name.

If the original database name should not be used, create the desired destination database separately and restore without `-C`.

# 🗁 Restore Schema Only

Use `-s` or `--schema-only` to restore object definitions without table data.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --schema-only \
    company.backup
```

This can restore:

* Tables.
* Indexes.
* Constraints.
* Views.
* Functions.
* Sequences.
* Triggers.
* Other database definitions.

This is useful when creating a development database structure without restoring production records.

# 🗁 Restore Data Only

Use `-a` or `--data-only` to restore table data without schema definitions.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --data-only \
    company.backup
```

The destination must contain compatible tables and required database objects.

Data-only restoration may also include sequence values and other data-related archive entries.

# 🗁 Restore a Specific Table

Use `-t` or `--table` to select a table.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -t employees \
    company.backup
```

Specify a schema-qualified table when appropriate:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -t public.employees \
    company.backup
```

Restore multiple tables:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -t public.employees \
    -t public.departments \
    company.backup
```

Selective restoration does not automatically restore every dependency.

For example, a table may reference another table through a foreign key.

The referenced table and required types or functions may need to be restored separately.

# 🗁 Restore a Specific Schema

Use `-n` or `--schema` to restore objects belonging to a schema.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -n public \
    company.backup
```

Restore multiple schemas:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -n public \
    -n reporting \
    company.backup
```

Schema selection is useful when migrating or recovering a specific application area.

# 🗁 Exclude a Schema

Use `-N` or `--exclude-schema` to exclude objects from a schema.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -N audit \
    company.backup
```

This is useful when the destination does not require certain schemas.

# 🗁 Inspect Archive Contents

Use `-l` or `--list` to display the archive table of contents.

Example:

```bash
pg_restore --list company.backup
```

The output contains entries describing objects available for restoration.

A simplified example:

```text
;
; Archive created at ...
;     dbname: company_db
;     TOC Entries: ...
;
;
; Selected TOC Entries:
;
123; 1259 16385 TABLE public employees postgres
124; 1259 16386 SEQUENCE public employees_id_seq postgres
125; 0 0 SEQUENCE OWNED BY public employees_id_seq postgres
126; 2606 16390 CONSTRAINT public employees employees_pkey postgres
```

The actual archive contents and identifiers depend on the database.

Archive inspection helps determine which objects should be restored.

# 🗁 Restore Selected Archive Entries

The archive table of contents can be saved to a file:

```bash
pg_restore --list company.backup > restore_list.txt
```

Edit `restore_list.txt` and comment out entries that should not be restored by placing a semicolon at the beginning of the corresponding line.

Then restore using the modified list:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -L restore_list.txt \
    company.backup
```

This provides more precise control over restoration than selecting only a table or schema.

The selected entries must still have their required dependencies.

# 🗁 Restore Without Ownership

A backup may contain ownership information for roles that do not exist on the destination server.

Use `--no-owner` to skip restoring original ownership.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --no-owner \
    company.backup
```

Objects will be owned according to the role executing the restoration unless ownership is changed separately.

This is useful for moving a database between environments with different role configurations.

# 🗁 Restore Without Privileges

Use `--no-acl` or `--no-privileges` to skip restoring GRANT and REVOKE statements.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --no-acl \
    company.backup
```

This is useful when restoring into development or staging environments with different permission requirements.

# 🗁 Stop Restoration on Errors

Use `-e` or `--exit-on-error` to stop restoration when an error occurs.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --exit-on-error \
    company.backup
```

This is useful when a successful restoration must not silently continue after an error.

Without this option, `pg_restore` can report errors and continue processing other archive entries.

A successful process exit status should still be checked before considering the recovery complete.

# 🗁 Generate SQL Without Executing It

Use `-f` to write the SQL commands to a file instead of executing them directly against a database.

Example:

```bash
pg_restore \
    -f restored_database.sql \
    company.backup
```

The generated SQL can be inspected before execution.

Restore the generated script using `psql`:

```bash
psql \
    -U postgres \
    -d company_db_restore \
    -f restored_database.sql
```

This option is useful for reviewing archive restoration commands and troubleshooting.

# 🗁 Restore a Database with a Script

A simple shell script can automate a restoration process.

```bash
#!/usr/bin/env bash

set -euo pipefail

DB_NAME="company_db_restore"
DB_USER="postgres"
BACKUP_FILE="company.backup"

createdb -U "$DB_USER" "$DB_NAME"

pg_restore \
    -U "$DB_USER" \
    -d "$DB_NAME" \
    --exit-on-error \
    --verbose \
    "$BACKUP_FILE"

echo "Database restoration completed."
```

The script:

* Stops if a command fails.
* Creates the destination database.
* Restores the archive.
* Exits when an error occurs.
* Reports successful completion.

For production use, also implement logging, monitoring, secure credential handling, validation, and recovery documentation.

# 🗁 Common pg_restore Errors

**Database Does Not Exist**

Example:

```text
pg_restore: error: connection to database failed
```

Possible causes:

* Destination database does not exist.
* Incorrect database name.
* Incorrect connection parameters.

Solution:

Create the database before restoration or use the appropriate `--create` workflow.

**Role Does Not Exist**

Example:

```text
ERROR: role "old_user" does not exist
```

Possible solution:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --no-owner \
    --no-acl \
    company.backup
```

Alternatively, recreate the required roles and memberships before restoration.

**Permission Denied**

Possible causes:

* Insufficient database privileges.
* Missing schema creation permissions.
* Insufficient ownership privileges.
* Missing privileges on related objects.

**Duplicate Object**

Example:

```text
ERROR: relation "employees" already exists
```

Possible solutions:

* Restore into a clean database.
* Use `--clean` where appropriate.
* Remove conflicting objects manually after reviewing dependencies.

**Unsupported Archive Format**

Possible causes:

* The file is not a supported `pg_dump` archive.
* The file is corrupted.
* The file was created using an incompatible utility version.

Verify that the file is a valid custom, directory, or tar archive.

# 🗁 pg_dump vs pg_restore

| Feature | pg_dump | pg_restore |
| --- | --- | --- |
| Main purpose | Create logical backups | Restore logical archives |
| Plain SQL export | Yes | Can generate SQL from supported archives |
| Custom format | Yes | Yes |
| Directory format | Yes | Yes |
| Tar format | Yes | Yes |
| Selective backup | Yes | Not applicable |
| Selective restoration | No | Yes |
| Parallel dumping | Directory format | Not applicable |
| Parallel restoration | Not applicable | Custom and directory formats |

`pg_dump` creates the backup.

`pg_restore` restores archive-format backups.

# 🗁 Important Restoration Considerations

* Use `psql` for plain SQL dumps.
* Use `pg_restore` for custom, directory, and tar archives.
* Create the destination database when necessary.
* Check archive contents before selective restoration.
* Use parallel jobs only with supported formats.
* Restore global objects separately when required.
* Handle ownership and privileges intentionally.
* Use `--exit-on-error` when errors must stop the restoration.
* Validate restored data and database objects.
* Test recovery procedures before relying on them in production.

# 🗁 Practical Exercises

**Exercise: Restore a Custom Archive**

* Create a custom-format backup using `pg_dump`.
* Create an empty destination database.
* Restore the archive using `pg_restore`.
* Verify that tables, indexes, and records exist.

**Exercise: Restore a Directory Archive**

* Create a directory-format backup.
* Restore it using `pg_restore`.
* Use four parallel jobs.
* Compare the restoration time with a single-job restoration.

**Exercise: Restore Selected Objects**

* Inspect an archive using `pg_restore --list`.
* Restore one table.
* Restore one schema.
* Explain which dependencies are required.

**Exercise: Restore Schema Only**

* Create a backup containing schema and data.
* Restore only the schema.
* Verify that the database objects exist.
* Confirm that the table data was not restored.

**Exercise: Restore Without Ownership**

* Create a backup containing ownership information.
* Restore it into an environment without the original roles.
* Use `--no-owner` and `--no-acl`.
* Verify the resulting ownership and permissions.

**Exercise: Restore with Clean Options**

* Create an existing destination database.
* Restore an archive using `--clean`.
* Observe how existing objects are replaced.
* Repeat using a fresh destination database.
* Compare the outcomes.

**Exercise: Build a Recovery Script**

* Write a restoration script.
* Add error handling.
* Add verbose output.
* Capture logs.
* Validate the restored database.
* Document the recovery procedure.

# 🗁 Knowledge Check

* What is `pg_restore`?
* Which backup formats does it support?
* Why can it not directly restore a plain SQL dump?
* What is the purpose of `-d`?
* What does `-j` do?
* Which formats support parallel restoration?
* What is the purpose of `--clean`?
* What does `--if-exists` do?
* What is the difference between `--create` and restoring into an existing database?
* How do you restore only schema definitions?
* How do you restore only table data?
* How do you restore a specific table?
* What does `pg_restore --list` provide?
* How can you restore selected archive entries?
* What does `--no-owner` do?
* What does `--no-acl` do?
* Why is `--exit-on-error` useful?
* How can you generate SQL without executing it?
* Why should restored data be validated?

# 🗁 Key Takeaways

* `pg_restore` restores archive-format backups created by `pg_dump`.
* It supports custom, directory, and tar formats.
* Plain SQL backups must be restored using `psql`.
* It supports selective restoration of database objects.
* Custom and directory formats support parallel restoration.
* `--clean` drops existing objects before recreating them.
* `--create` allows database creation during restoration.
* `--no-owner` and `--no-acl` help handle environment differences.
* Archive contents can be inspected using `--list`.
* `--exit-on-error` stops restoration after an error.
* Successful restoration must be followed by validation and recovery testing.

# 🗁 Further Reading

* [PostgreSQL pg_restore Documentation](https://www.postgresql.org/docs/current/app-pgrestore.html)
* [PostgreSQL pg_dump Documentation](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [PostgreSQL createdb Documentation](https://www.postgresql.org/docs/current/app-createdb.html)
* [PostgreSQL psql Documentation](https://www.postgresql.org/docs/current/app-psql.html)

# Database Recipes

This section contains practical, step-by-step database administration and development recipes for backing up, restoring, migrating, and maintaining common database systems.

The recipes focus on repeatable operations that can be applied in development, staging, and production environments. They include command-line workflows, configuration examples, verification procedures, and operational best practices.

Database administration requires careful handling of data integrity, availability, access permissions, and recovery procedures. Every operation should be performed with a clear understanding of its impact on the database and dependent applications.

# 🗁 Learning Objectives

By completing this section, you will learn how to:

* Back up and restore PostgreSQL databases.
* Migrate PostgreSQL databases between environments.
* Back up and restore MySQL databases.
* Back up and restore MongoDB databases.
* Back up SQLite database files.
* Migrate databases between database systems or environments.
* Verify backup integrity and restoration results.
* Manage database credentials and connection settings.
* Plan database maintenance and recovery procedures.
* Apply safe database administration practices.

# 🗁 Database Technologies Covered

| Technology | Database Type | Primary Use |
|---|---|---|
| PostgreSQL | Relational database | Applications requiring advanced SQL and transactional consistency |
| MySQL | Relational database | Web applications and transactional systems |
| MongoDB | Document database | Applications using flexible JSON-like documents |
| SQLite | Embedded relational database | Local applications, lightweight services, and embedded storage |

# 🗁 Folder Structure

```text
05-database/
├── README.md
├── 01-backup-postgresql.md
├── 02-restore-postgresql.md
├── 03-migrate-postgresql.md
├── 04-backup-mysql.md
├── 05-restore-mysql.md
├── 06-backup-mongodb.md
├── 07-restore-mongodb.md
├── 08-backup-sqlite.md
└── 09-migrate-database.md
```

# 🗁 Recipe Overview

| File | Topic | Description |
|---|---|---|
| `01-backup-postgresql.md` | PostgreSQL Backup | Create logical backups using PostgreSQL utilities and understand backup formats |
| `02-restore-postgresql.md` | PostgreSQL Restore | Restore PostgreSQL databases from SQL and custom-format backups |
| `03-migrate-postgresql.md` | PostgreSQL Migration | Move PostgreSQL databases between servers and environments |
| `04-backup-mysql.md` | MySQL Backup | Create MySQL database backups using standard backup utilities |
| `05-restore-mysql.md` | MySQL Restore | Restore MySQL databases from backup files |
| `06-backup-mongodb.md` | MongoDB Backup | Back up MongoDB databases and collections |
| `07-restore-mongodb.md` | MongoDB Restore | Restore MongoDB data using database and collection-level procedures |
| `08-backup-sqlite.md` | SQLite Backup | Back up SQLite database files safely |
| `09-migrate-database.md` | Database Migration | Plan and execute migrations between database systems or environments |

# 🗁 Recommended Tools

| Tool | Purpose |
|---|---|
| `pg_dump` | Create PostgreSQL logical backups |
| `pg_dumpall` | Export PostgreSQL cluster-wide objects and databases |
| `pg_restore` | Restore PostgreSQL archive-format backups |
| `psql` | Execute PostgreSQL SQL commands and restore plain SQL dumps |
| `mysqldump` | Create MySQL logical backups |
| `mysql` | Execute MySQL SQL commands and import SQL dumps |
| `mongodump` | Create MongoDB binary backups |
| `mongorestore` | Restore MongoDB binary backups |
| `sqlite3` | Inspect and manage SQLite databases |
| `rsync` | Transfer backup files between systems |
| `ssh` | Securely connect to remote database servers |

Tool availability and command options depend on the installed database version. Check the relevant utility documentation when using version-specific features.

# 🗁 General Backup and Recovery Workflow

A reliable database backup process should include backup creation, secure storage, validation, and periodic restoration testing.

```mermaid
flowchart TD
    A["Identify Database"] --> B["Choose Backup Strategy"]
    B --> C["Prepare Backup Environment"]
    C --> D["Create Database Backup"]
    D --> E["Verify Backup File"]
    E --> F["Store Backup Securely"]
    F --> G["Schedule Retention and Rotation"]
    G --> H["Perform Restore Test"]
    H --> I["Verify Restored Database"]
    I --> J["Document Recovery Procedure"]
```

# 🗁 Backup Strategy Considerations

Before creating a backup, consider the following factors:

| Consideration | Description |
|---|---|
| Backup type | Logical, physical, or file-level backup |
| Consistency | Ensure the backup represents a consistent database state |
| Database size | Select an appropriate backup method for the data volume |
| Downtime | Determine whether the operation requires service interruption |
| Storage | Choose reliable local or remote backup storage |
| Security | Protect backup files containing sensitive information |
| Retention | Define how long backups should be preserved |
| Recovery objectives | Establish acceptable recovery time and data-loss limits |
| Verification | Confirm that backups can actually be restored |

# 🗁 Important Database Backup Concepts

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example, an RPO of one hour means the recovery strategy should limit data loss to approximately one hour of changes.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore a service after an incident.

For example, an RTO of two hours means the database recovery process should restore service within two hours.

**Logical Backup**

A logical backup contains database objects and data represented through SQL statements or a database-specific archive format.

Examples include:

* PostgreSQL `pg_dump`.
* MySQL `mysqldump`.
* MongoDB `mongodump`.

**Physical Backup**

A physical backup copies database storage files and related database structures.

Physical backups are often useful for large databases and recovery strategies that require faster restoration or point-in-time recovery.

**Point-in-Time Recovery (PITR)**

PITR allows a database to be restored to a specific point in time using a suitable base backup and transaction logs or equivalent database recovery information.

Not every logical backup workflow provides PITR capabilities.

# 🗁 Database Security Best Practices

* Use dedicated database accounts for backup and restore operations.
* Grant only the permissions required for each operation.
* Avoid embedding plaintext passwords in scripts or source control.
* Protect backup files with appropriate filesystem permissions.
* Encrypt backups when they contain sensitive information.
* Transfer backups over secure connections.
* Store backup copies separately from the primary database server.
* Define and enforce backup retention policies.
* Keep database software and client utilities maintained.
* Record backup execution results and failures.
* Test restoration procedures regularly.
* Never assume that a successful backup command guarantees recoverability.

# 🗁 Backup File Organization

A consistent naming convention makes backups easier to identify and manage.

Example:

```text
backups/
├── postgresql/
│   ├── app_db_2026-12-01_020000.dump
│   └── app_db_2026-12-02_020000.dump
├── mysql/
│   └── app_db_2026-12-02_030000.sql
├── mongodb/
│   └── app_db_2026-12-02_040000/
│       ├── collection_a.bson
│       └── collection_b.bson
└── sqlite/
    └── app_db_2026-12-02_050000.db
```

Use timestamps and database identifiers in backup filenames.

For automated backups, consider including:

* Database name.
* Backup date and time.
* Database technology.
* Backup format.
* Environment identifier, such as development, staging, or production.

# 🗁 Practical Workflow

Follow this sequence when working through the recipes:

1. Identify the database technology and version.
2. Confirm database connectivity and permissions.
3. Determine the backup or migration requirements.
4. Prepare a secure destination for backup files.
5. Execute the appropriate database utility.
6. Check the command exit status and generated files.
7. Validate the backup.
8. Perform restoration or migration in a suitable test environment.
9. Verify database objects and application connectivity.
10. Document the procedure and retain the required recovery information.

# 🗁 Common Mistakes to Avoid

* Creating backups without testing restoration.
* Saving backup files only on the database server.
* Using insufficient database permissions.
* Assuming SQL dumps are interchangeable across database engines.
* Restoring production data into an environment without considering sensitive information.
* Overwriting an existing database without verifying the target.
* Ignoring character encoding and collation differences during migration.
* Running migrations without an application compatibility plan.
* Removing old backups before confirming newer backups are valid.
* Storing database passwords directly in shell scripts.
* Failing to account for large objects, indexes, extensions, or database-specific features.
* Treating a file copy of an active database as automatically consistent.

# 🗁 Completion Checklist

Use this checklist when completing the database recipes:

* [ ] Understand the backup and recovery requirements.
* [ ] Create PostgreSQL backups.
* [ ] Restore PostgreSQL databases.
* [ ] Migrate PostgreSQL databases.
* [ ] Create MySQL backups.
* [ ] Restore MySQL databases.
* [ ] Create MongoDB backups.
* [ ] Restore MongoDB databases.
* [ ] Back up SQLite databases.
* [ ] Understand database migration workflows.
* [ ] Validate backup files and restored data.
* [ ] Apply appropriate backup security and retention policies.
* [ ] Document and test recovery procedures.

# 🗁 Next Steps

Start with PostgreSQL backup procedures:

`01-backup-postgresql.md`

This recipe introduces PostgreSQL logical backups, backup formats, command-line options, and practical backup workflows.

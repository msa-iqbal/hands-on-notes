# Database File Extensions

Database file extensions identify files used to store structured data, database tables, indexes, transaction logs, backups, exports, and database engine metadata.

Different database management systems use different storage formats. Some use a single file, while others maintain multiple files for data, indexes, transaction logs, and configuration.

Understanding these extensions helps developers, database administrators, and system engineers identify database files, manage backups, migrate data, and troubleshoot storage-related issues.

# 🗁 Common Database File Extensions

| Extension | Format / Technology | Description |
|---|---|---|
| `.db` | Generic Database | Common extension for database files; the actual format depends on the application |
| `.sqlite` | SQLite | SQLite database file |
| `.sqlite3` | SQLite 3 | SQLite database file, commonly used with SQLite 3 |
| `.db3` | SQLite 3 | Alternative extension used for SQLite databases |
| `.mdb` | Microsoft Access | Legacy Microsoft Access database |
| `.accdb` | Microsoft Access | Modern Microsoft Access database |
| `.mdf` | SQL Server | Primary SQL Server database data file |
| `.ndf` | SQL Server | Secondary SQL Server database data file |
| `.ldf` | SQL Server | SQL Server transaction log file |
| `.bak` | Database Backup | Common backup extension, often used by SQL Server and other applications |
| `.sql` | SQL Script | SQL statements used to create, modify, or query databases |
| `.dump` | Database Dump | Generic database dump or export file |
| `.dbf` | dBASE / FoxPro | Database table file used by dBASE and related systems |
| `.ibd` | InnoDB | MySQL or MariaDB InnoDB tablespace file |
| `.ibdata` | InnoDB | InnoDB system tablespace file; commonly named `ibdata1` |
| `.MYD` | MyISAM | MySQL MyISAM table data file |
| `.MYI` | MyISAM | MySQL MyISAM index file |
| `.frm` | MySQL | Legacy MySQL table definition file |
| `.wal` | Write-Ahead Log | Transaction log used by SQLite and other database systems |
| `.journal` | SQLite | SQLite rollback journal file |
| `.rdb` | Redis | Redis database snapshot file |
| `.aof` | Redis | Redis append-only persistence file |
| `.sst` | RocksDB / LevelDB | Sorted String Table storage file |
| `.ldb` | LevelDB / RocksDB | Legacy or implementation-specific database storage file |
| `.parquet` | Apache Parquet | Column-oriented analytical data file |
| `.orc` | Apache ORC | Optimized columnar analytical storage file |
| `.avro` | Apache Avro | Row-oriented data serialization format commonly used in data pipelines |

# 🗁 SQLite File Extensions

SQLite is a lightweight, embedded relational database engine. It stores a complete database in a single file and can create additional files for transaction management.

| Extension | Purpose |
|---|---|
| `.db` | Generic SQLite database filename |
| `.sqlite` | SQLite database |
| `.sqlite3` | SQLite 3 database |
| `.db3` | Alternative SQLite database extension |
| `.wal` | Write-ahead log containing pending database changes |
| `.shm` | Shared-memory coordination file used in WAL mode |
| `.journal` | Rollback journal used by SQLite |
| `.backup` | Commonly used filename extension for a database backup |

Example:

```text
application/
├── database.sqlite3
├── database.sqlite3-wal
├── database.sqlite3-shm
└── database.sqlite3-journal
```

The sidecar files are generally created and managed by SQLite when required. Their presence depends on the database journal mode and current operations.

**Useful SQLite commands:**

```bash
# Open a database
sqlite3 database.sqlite3

# Display database tables
sqlite3 database.sqlite3 ".tables"

# Display database schema
sqlite3 database.sqlite3 ".schema"

# Check database integrity
sqlite3 database.sqlite3 "PRAGMA integrity_check;"

# Create a SQL dump
sqlite3 database.sqlite3 ".dump" > backup.sql

# Restore a database from a SQL dump
sqlite3 restored.sqlite3 < backup.sql
```

**Important:** Do not manually delete active `.wal`, `.shm`, or journal files. SQLite uses these files to maintain transaction consistency and coordinate database access.

# 🗁 Microsoft SQL Server File Extensions

Microsoft SQL Server uses different files for database data, transaction logs, and backups.

| Extension | File Type | Description |
|---|---|---|
| `.mdf` | Primary Data File | Contains primary database data and database metadata |
| `.ndf` | Secondary Data File | Contains additional database data |
| `.ldf` | Transaction Log File | Stores transaction log records |
| `.bak` | Backup File | Common extension for database backups |
| `.trn` | Transaction Log Backup | Common extension for transaction log backups |
| `.dif` | Differential Backup | Common extension for differential backups |
| `.sql` | SQL Script | Contains SQL statements |
| `.bacpac` | BACPAC Package | Logical database export containing schema and data |
| `.dacpac` | DAC Package | Database schema deployment package |

Example:

```text
CompanyDB/
├── CompanyDB.mdf
├── CompanyDB_Secondary.ndf
└── CompanyDB_log.ldf
```

Example backup files:

```text
backups/
├── CompanyDB_Full.bak
├── CompanyDB_Differential.bak
└── CompanyDB_Log.trn
```

**Important distinctions:**

* `.mdf` is normally the primary data file.
* `.ndf` files are optional secondary data files.
* `.ldf` stores transaction log information.
* `.bak` and `.trn` are common naming conventions, not mandatory file extensions enforced by SQL Server.
* `.bacpac` is a logical export package, whereas a native SQL Server backup is a different backup mechanism.
* `.dacpac` primarily represents a database schema model and is used for deployment and comparison workflows.

# 🗁 MySQL and MariaDB File Extensions

MySQL and MariaDB use different storage files depending on the storage engine and database configuration.

### 🖆 InnoDB

| Extension / Filename | Purpose |
|---|---|
| `.ibd` | File-per-table InnoDB tablespace |
| `.ibdata` | Common naming pattern for the InnoDB system tablespace |
| `.ib_logfile0` | Legacy InnoDB redo log filename |
| `.ib_logfile1` | Additional legacy InnoDB redo log filename |
| `.ib_redo` | Redo log-related file naming used by some newer MySQL versions |
| `.ib_buffer_pool` | Buffer pool dump file |

### 🖆 MyISAM

| Extension | Purpose |
|---|---|
| `.MYD` | MyISAM table data |
| `.MYI` | MyISAM table indexes |
| `.frm` | Legacy table definition file in older MySQL versions |

Example:

```text
mysql-data/
└── company_db/
    ├── employees.ibd
    ├── departments.ibd
    ├── customers.MYD
    └── customers.MYI
```

**Important:**

* InnoDB is the default storage engine in modern MySQL versions.
* MyISAM is a legacy storage engine and has different transaction and recovery characteristics.
* Modern MySQL versions use a data dictionary rather than relying on `.frm` files for table definitions.
* Internal storage filenames and layouts vary by database version and configuration.
* Do not copy individual live database files as a substitute for a consistent backup.

# 🗁 PostgreSQL File Extensions

PostgreSQL organizes its physical database storage into internal directories and files. Its storage files do not generally use descriptive extensions such as `.mdf` or `.ibd`.

| Extension / Filename | Purpose |
|---|---|
| `.sql` | SQL script or logical database dump |
| `.dump` | Common custom-format PostgreSQL dump filename |
| `.backup` | Common backup filename convention |
| `.tar` | TAR-format PostgreSQL archive dump |
| `.conf` | PostgreSQL configuration file |
| `.auto.conf` | Automatically managed configuration settings |
| `.history` | Timeline history file in applicable recovery configurations |
| `.partial` | Indicates an incomplete WAL segment filename |
| `.ready` | WAL archive status marker |
| `.done` | WAL archive completion marker |

Example PostgreSQL directory structure:

```text
postgresql/
├── data/
│   ├── base/
│   ├── global/
│   ├── pg_wal/
│   ├── pg_tblspc/
│   ├── pg_multixact/
│   ├── pg_stat/
│   ├── pg_subtrans/
│   ├── postgresql.conf
│   ├── pg_hba.conf
│   └── postgresql.auto.conf
└── backups/
    ├── company_db.sql
    ├── company_db.dump
    └── company_db.tar
```

**Common PostgreSQL backup commands:**

```bash
# Export a database as plain SQL
pg_dump -U postgres -d company_db > company_db.sql

# Export using PostgreSQL custom format
pg_dump -U postgres -Fc -d company_db -f company_db.dump

# Export using TAR format
pg_dump -U postgres -Ft -d company_db -f company_db.tar

# Restore a plain SQL dump
psql -U postgres -d restored_db < company_db.sql

# Restore a custom-format dump
pg_restore -U postgres -d restored_db company_db.dump

# Restore a TAR-format dump
pg_restore -U postgres -d restored_db company_db.tar
```

**Important:** PostgreSQL physical data directories and WAL files must be handled using PostgreSQL-supported backup and recovery procedures. A directory copy taken while the server is running is not automatically a consistent backup.

# 🗁 Redis File Extensions

Redis supports persistence through snapshots and append-only files.

| Extension | Purpose |
|---|---|
| `.rdb` | Redis snapshot file |
| `.aof` | Redis append-only persistence file |
| `.manifest` | Manifest used by multipart AOF persistence |
| `.tmp` | Temporary file used during certain persistence operations |

Example:

```text
redis/
├── dump.rdb
├── appendonly.aof
└── appendonlydir/
    ├── appendonly.aof.manifest
    ├── appendonly.aof.1.base.rdb
    └── appendonly.aof.1.incr.aof
```

**RDB vs AOF:**

| Feature | RDB | AOF |
|---|---|---|
| Storage method | Point-in-time snapshots | Records write operations |
| File extension | `.rdb` | `.aof` |
| Recovery | Loads snapshot | Replays recorded operations |
| File size | Often more compact | Can be larger |
| Durability | Depends on snapshot frequency | Depends on fsync policy |
| Typical use | Periodic snapshots | More granular persistence |

# 🗁 Microsoft Access File Extensions

Microsoft Access uses database files that contain tables, queries, forms, reports, and other database objects.

| Extension | Format | Description |
|---|---|---|
| `.mdb` | Access Database | Legacy Access database format |
| `.accdb` | Access Database | Modern Access database format |
| `.accde` | Compiled Access Database | Compiled database with design changes restricted |
| `.mde` | Compiled Access Database | Legacy compiled Access database |
| `.laccdb` | Lock File | Locking information for an open `.accdb` database |
| `.ldb` | Lock File | Locking information for an open `.mdb` database |

Example:

```text
access-project/
├── inventory.accdb
├── inventory.laccdb
├── legacy_database.mdb
└── compiled_application.accde
```

**Important:** Lock files are normally created and removed by Access as users open and close databases. They are not database backups.

# 🗁 dBASE and FoxPro File Extensions

dBASE and Visual FoxPro use file-based database formats.

| Extension | Purpose |
|---|---|
| `.dbf` | Table data file |
| `.dbt` | Memo field data used by certain dBASE formats |
| `.fpt` | Memo field data used by FoxPro and Visual FoxPro |
| `.cdx` | Compound index file |
| `.idx` | Index file |
| `.dbc` | Visual FoxPro database container |
| `.dct` | Visual FoxPro database container memo file |
| `.dcx` | Visual FoxPro database container index file |

Example:

```text
legacy-database/
├── employees.dbf
├── employees.fpt
├── employees.cdx
├── departments.dbf
└── company.dbc
```

**Important:** A `.dbf` file may depend on separate memo or index files. Copying only the `.dbf` file may result in missing data or indexes.

# 🗁 NoSQL and Embedded Database Extensions

Several NoSQL and embedded database systems use specialized file formats.

| Extension | Database / Technology | Purpose |
|---|---|---|
| `.bson` | MongoDB | Binary JSON document representation |
| `.wt` | WiredTiger | WiredTiger storage engine data file |
| `.turtle` | RDF | Turtle RDF serialization |
| `.ttl` | RDF | Turtle RDF serialization |
| `.rdf` | RDF | Resource Description Framework data |
| `.json` | Document Database Export | JSON document data or export |
| `.sst` | RocksDB / LevelDB | Sorted String Table file |
| `.ldb` | LevelDB / RocksDB | Database storage file used by certain implementations |
| `.sqlite` | SQLite | Embedded relational database |
| `.db` | Embedded Databases | Generic embedded database filename |

**Important:** Extensions such as `.json`, `.bson`, `.rdf`, and `.ttl` represent data serialization formats, not necessarily native database storage files.

# 🗁 Analytical and Data Warehouse File Extensions

Analytical database systems and data platforms commonly use columnar and serialization formats.

| Extension | Format | Description |
|---|---|---|
| `.parquet` | Apache Parquet | Columnar storage format optimized for analytical queries |
| `.orc` | Apache ORC | Columnar storage format designed for large-scale analytics |
| `.avro` | Apache Avro | Row-oriented data serialization format |
| `.arrow` | Apache Arrow | Columnar in-memory and interchange format |
| `.feather` | Apache Arrow Feather | File format for efficient data exchange |
| `.csv` | CSV | Comma-separated tabular data |
| `.tsv` | TSV | Tab-separated tabular data |
| `.jsonl` | JSON Lines | One JSON object per line |
| `.ndjson` | Newline-Delimited JSON | Newline-delimited JSON records |

Example data lake:

```text
data-lake/
├── raw/
│   ├── customers.jsonl
│   └── transactions.csv
├── processed/
│   ├── customers.parquet
│   └── transactions.parquet
└── analytics/
    ├── sales.orc
    └── events.avro
```

**Important distinctions:**

* Parquet and ORC are columnar storage formats.
* Avro is primarily a row-oriented serialization format.
* Arrow is designed for efficient columnar data interchange and in-memory processing.
* CSV and TSV are plain-text tabular formats, not native relational database files.
* JSON Lines stores multiple independent JSON records separated by newline characters.

# 🗁 Database Backup and Export Extensions

Database backup files may use native database formats, logical SQL dumps, or generic archive formats.

| Extension | Common Use | Description |
|---|---|---|
| `.sql` | PostgreSQL, MySQL, SQL Server | SQL statements for database reconstruction or data manipulation |
| `.dump` | PostgreSQL | Common filename for custom-format or other database dumps |
| `.backup` | Multiple Systems | Generic backup filename convention |
| `.bak` | SQL Server and Others | Common backup filename |
| `.trn` | SQL Server | Common transaction log backup filename |
| `.bacpac` | SQL Server / Azure SQL | Logical database export package |
| `.dacpac` | SQL Server / Azure SQL | Database schema deployment package |
| `.tar` | PostgreSQL | PostgreSQL TAR-format dump or general TAR archive |
| `.gz` | Multiple Systems | GZIP-compressed file |
| `.zip` | Multiple Systems | ZIP archive |
| `.7z` | Multiple Systems | 7-Zip archive |

Example:

```text
database-backups/
├── mysql/
│   ├── company.sql
│   └── company.sql.gz
├── postgresql/
│   ├── company.dump
│   └── company.tar
└── sql-server/
    ├── company.bak
    ├── company.trn
    └── company.bacpac
```

A file extension alone does not guarantee that a file contains a valid backup. Always identify the database engine, backup format, version compatibility, and restoration procedure.

# 🗁 Database File Lifecycle

A database file may pass through several stages, including creation, modification, backup, restoration, and archival.

```mermaid
flowchart TD
    A["Database Creation"] --> B["Data Storage"]
    B --> C["Transactions and Updates"]
    C --> D["Database Backup"]
    D --> E["Backup Validation"]
    E --> F["Offsite or Secure Storage"]
    F --> G["Restore When Required"]
    G --> H["Database Verification"]
```

# 🗁 Identifying Database File Types

Do not rely exclusively on filename extensions to identify database files. File signatures, metadata, and database-specific utilities can provide stronger evidence.

### 🖆 Linux

```bash
# Identify file type
file database.db

# Inspect file metadata
stat database.db

# Display initial bytes in hexadecimal
xxd -l 32 database.db

# Search for readable strings
strings database.db | head

# Identify SQLite databases
sqlite3 database.db ".tables"
```

### 🖆 Windows PowerShell

```powershell
# Display file information
Get-Item .\database.db

# Inspect file extension
[System.IO.Path]::GetExtension("database.db")

# Read the first 16 bytes
$bytes = Get-Content .\database.db -Encoding Byte -TotalCount 16
$bytes | ForEach-Object { "{0:X2}" -f $_ }
```

### 🖆 Python

```python
from pathlib import Path

file_path = Path("database.db")

if file_path.exists() and file_path.is_file():
    print("Filename:", file_path.name)
    print("Extension:", file_path.suffix)
    print("Size:", file_path.stat().st_size, "bytes")

    with file_path.open("rb") as file:
        signature = file.read(32)

    print("Header:", signature.hex())
else:
    print("File does not exist.")
```

**SQLite file signature:**

A standard SQLite database begins with the following 16-byte header:

```text
SQLite format 3\0
```

This signature is a useful identification clue, although a database may be encrypted, damaged, or otherwise modified.

# 🗁 Database File Management Best Practices

* **Use database-native backup tools:** Prefer tools such as `pg_dump`, `mysqldump`, SQL Server backup commands, and SQLite backup facilities over arbitrary filesystem copies.
* **Maintain consistent backups:** Ensure that backups represent a transactionally consistent database state.
* **Test restoration:** A backup is not proven usable until it has been successfully restored and verified.
* **Protect sensitive information:** Encrypt database backups and restrict access to files containing confidential or personal information.
* **Preserve related files:** Some database formats depend on associated data, index, memo, journal, or transaction-log files.
* **Avoid deleting active files:** Never remove database files, transaction logs, journals, or lock files while the database engine may still be using them.
* **Use version-compatible tools:** Database storage formats and backup utilities may change between software versions.
* **Monitor disk usage:** Transaction logs, write-ahead logs, snapshots, and temporary files can consume substantial storage.
* **Apply retention policies:** Define backup frequency, retention periods, and secure archival procedures.
* **Document database ownership:** Record the database engine, version, file location, backup format, and restoration instructions.

# 🗁 Database File Extension Quick Reference

| Extension | Database / Technology | Category |
|---|---|---|
| `.db` | Generic / SQLite | Database |
| `.sqlite` | SQLite | Database |
| `.sqlite3` | SQLite 3 | Database |
| `.db3` | SQLite 3 | Database |
| `.mdf` | SQL Server | Data |
| `.ndf` | SQL Server | Data |
| `.ldf` | SQL Server | Transaction Log |
| `.bak` | SQL Server / Others | Backup |
| `.trn` | SQL Server | Transaction Log Backup |
| `.bacpac` | SQL Server / Azure SQL | Logical Export |
| `.dacpac` | SQL Server / Azure SQL | Schema Package |
| `.ibd` | MySQL / MariaDB | Tablespace |
| `.MYD` | MySQL MyISAM | Table Data |
| `.MYI` | MySQL MyISAM | Index |
| `.frm` | Legacy MySQL | Table Definition |
| `.sql` | Multiple Databases | SQL Script / Dump |
| `.dump` | PostgreSQL / Others | Database Dump |
| `.wal` | SQLite / Others | Write-Ahead Log |
| `.journal` | SQLite | Rollback Journal |
| `.rdb` | Redis | Snapshot |
| `.aof` | Redis | Append-Only Log |
| `.mdb` | Microsoft Access | Database |
| `.accdb` | Microsoft Access | Database |
| `.dbf` | dBASE / FoxPro | Table Data |
| `.dbt` | dBASE | Memo Data |
| `.fpt` | FoxPro | Memo Data |
| `.cdx` | FoxPro | Index |
| `.sst` | RocksDB / LevelDB | Storage |
| `.parquet` | Apache Parquet | Analytical Data |
| `.orc` | Apache ORC | Analytical Data |
| `.avro` | Apache Avro | Serialization |
| `.bson` | MongoDB | Document Serialization |
| `.arrow` | Apache Arrow | Columnar Data |

# 🗁 Key Takeaways

* Database extensions identify common database storage, backup, log, and export formats.
* `.mdf`, `.ndf`, and `.ldf` are associated with Microsoft SQL Server.
* `.sqlite`, `.sqlite3`, and `.db` are commonly used for SQLite databases.
* `.ibd`, `.MYD`, and `.MYI` are associated with MySQL or MariaDB storage engines.
* PostgreSQL uses internal storage files without relying on descriptive extensions for its physical database objects.
* `.rdb` and `.aof` are associated with Redis persistence.
* `.parquet`, `.orc`, and `.avro` are widely used in analytical data processing.
* Extensions are naming conventions, not definitive proof of file contents.
* Database backups should always be validated through restoration testing.

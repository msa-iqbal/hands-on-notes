# PostgreSQL Configuration

PostgreSQL configuration controls how the database server operates, manages connections, authenticates users, allocates resources, and handles database operations.

Proper configuration is important for database security, performance, reliability, and maintainability.

PostgreSQL provides configuration files and runtime settings that allow administrators to customize server behavior according to application requirements.

# 🗁 PostgreSQL Configuration Overview

PostgreSQL uses several configuration files to control different aspects of the database server.

The most important configuration files are:

| File | Purpose |
| --- | --- |
| `postgresql.conf` | Main server configuration |
| `pg_hba.conf` | Client authentication rules |
| `pg_ident.conf` | Operating-system username mapping |

These files are usually located inside the PostgreSQL data directory.

You can find the actual file locations by executing:

```sql
SHOW config_file;
SHOW hba_file;
SHOW ident_file;
```

The exact paths depend on the operating system and installation method.

# 🗁 postgresql.conf — Main Configuration File

`postgresql.conf` is the primary PostgreSQL server configuration file.

It controls settings such as:

* Network connections
* Server port
* Memory allocation
* Query execution
* Logging
* WAL configuration
* Background processes
* Resource management
* Replication

Example configuration:

```ini
# Connection Settings
listen_addresses = 'localhost'
port = 5432
max_connections = 100

# Memory Settings
shared_buffers = 128MB
work_mem = 4MB
maintenance_work_mem = 64MB

# Logging Settings
logging_collector = on
log_min_duration_statement = 1000

# Write-Ahead Logging
wal_level = replica
```

These values are illustrative defaults or examples, not universal recommendations for every production server.

# 🗁 Connection Configuration

Connection settings determine how clients connect to PostgreSQL.

**listen_addresses**

Controls the network interfaces on which PostgreSQL listens for incoming connections.

```ini
listen_addresses = 'localhost'
```

This allows connections through the local machine.

To listen on all available network interfaces:

```ini
listen_addresses = '*'
```

Listening on all interfaces does not automatically grant access. Authentication rules and network security controls still apply.

**port**

Specifies the TCP port used by PostgreSQL.

```ini
port = 5432
```

The default port is `5432`.

**max_connections**

Controls the maximum number of concurrent client connections.

```ini
max_connections = 100
```

Increasing this value can increase memory and process resource requirements.

For applications with many concurrent users, connection pooling can be more efficient than simply increasing the connection limit.

# 🗁 Memory Configuration

PostgreSQL uses memory for caching, query execution, maintenance operations, and internal processing.

Important memory settings include:

**shared_buffers**

Controls the amount of memory PostgreSQL uses for shared buffer caching.

```ini
shared_buffers = 128MB
```

PostgreSQL uses shared buffers to cache database pages and reduce disk reads.

**work_mem**

Controls the base amount of memory available for certain query operations, such as sorting and hash-based operations, before they may need temporary disk storage.

```ini
work_mem = 4MB
```

This setting can be used by multiple operations within a query and across concurrent sessions. Its total memory consumption can therefore be much higher than the configured value.

**maintenance_work_mem**

Controls memory available for certain maintenance operations.

```ini
maintenance_work_mem = 64MB
```

It can affect operations such as:

* Creating indexes
* Running VACUUM
* Adding foreign keys

**effective_cache_size**

Provides the query planner with an estimate of the memory available for caching database data by PostgreSQL and the operating system.

```ini
effective_cache_size = 4GB
```

This is a planner estimate, not a memory allocation.

# 🗁 Authentication Configuration

PostgreSQL controls client authentication primarily through `pg_hba.conf`.

This file determines which clients can connect, which databases they can access, which database users they can authenticate as, and which authentication methods are allowed.

Example:

```ini
# TYPE  DATABASE  USER      ADDRESS         METHOD

local   all       all                       peer

host    all       all       127.0.0.1/32    scram-sha-256

host    all       all       ::1/128         scram-sha-256
```

Common authentication methods:

| Method | Description |
| --- | --- |
| `trust` | Allows connections without password authentication |
| `reject` | Rejects matching connections |
| `peer` | Uses operating-system identity for local connections |
| `scram-sha-256` | Password authentication using SCRAM-SHA-256 |
| `md5` | Legacy MD5-based password authentication |
| `cert` | Uses client certificate authentication |
| `ldap` | Uses LDAP authentication |
| `radius` | Uses RADIUS authentication |

**Important:** PostgreSQL processes `pg_hba.conf` rules in order. The first matching rule determines the authentication method.

A broad rule placed before a more restrictive rule can produce unintended access behavior.

# 🗁 pg_ident.conf — User Mapping

`pg_ident.conf` defines mappings between operating-system usernames and PostgreSQL role names.

It is primarily used with authentication methods that support identity mapping, such as `peer` and certificate authentication.

Example:

```ini
# MAPNAME       SYSTEM-USERNAME       DATABASE-USERNAME

admin_map       linux_admin           postgres
app_map         application_user      app_user
```

The mapping name can then be referenced in `pg_hba.conf`.

Example:

```ini
local   all   postgres   peer map=admin_map
```

This allows the specified operating-system identity to map to the PostgreSQL role according to the configured mapping.

# 🗁 Inspecting Configuration Settings

PostgreSQL provides SQL commands for inspecting configuration settings.

**Show a specific setting:**

```sql
SHOW port;
```

**Show the server listening addresses:**

```sql
SHOW listen_addresses;
```

**Show the maximum number of connections:**

```sql
SHOW max_connections;
```

**Show memory configuration:**

```sql
SHOW shared_buffers;
SHOW work_mem;
SHOW maintenance_work_mem;
```

**Show all configuration parameters:**

```sql
SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
ORDER BY name;
```

The `pg_settings` system view provides information about PostgreSQL runtime configuration parameters.

You can inspect whether a setting requires a restart:

```sql
SELECT
    name,
    setting,
    context,
    pending_restart
FROM pg_settings
WHERE pending_restart = true;
```

# 🗁 Changing Configuration Settings

PostgreSQL settings can be changed through configuration files or SQL commands, depending on the parameter and the user's permissions.

**Method: Edit postgresql.conf**

Open the configuration file and modify the required parameter.

Example:

```ini
max_connections = 150
```

Save the file.

Some settings require a server restart, while others can be reloaded dynamically.

**Method: ALTER SYSTEM**

PostgreSQL provides `ALTER SYSTEM` to change server-wide configuration settings.

Example:

```sql
ALTER SYSTEM SET work_mem = '8MB';
```

This writes the setting into `postgresql.auto.conf`.

Reload the configuration:

```sql
SELECT pg_reload_conf();
```

Check the result:

```sql
SHOW work_mem;
```

`ALTER SYSTEM` is useful when you want to manage configuration through SQL instead of manually editing `postgresql.conf`.

**Method: SET**

`SET` changes a configuration parameter for the current session.

Example:

```sql
SET work_mem = '16MB';

SHOW work_mem;
```

The change applies only to the current session unless another mechanism establishes a different scope.

**Method: SET LOCAL**

`SET LOCAL` changes a setting only for the duration of the current transaction.

Example:

```sql
BEGIN;

SET LOCAL work_mem = '32MB';

SHOW work_mem;

COMMIT;
```

After the transaction ends, the previous session setting is restored.

# 🗁 Configuration Scope and Precedence

PostgreSQL settings can be applied at different levels.

Common configuration scopes include:

| Scope | Description |
| --- | --- |
| Server | Applies to the database server |
| Database | Applies to connections using a specific database |
| Role | Applies to a specific PostgreSQL role |
| Session | Applies to the current connection |
| Transaction | Applies within the current transaction |

For example, a database-specific setting can be configured with:

```sql
ALTER DATABASE my_database
SET work_mem = '8MB';
```

A role-specific setting can be configured with:

```sql
ALTER ROLE app_user
SET work_mem = '4MB';
```

A role setting can also be restricted to a particular database:

```sql
ALTER ROLE app_user
IN DATABASE my_database
SET work_mem = '8MB';
```

These settings establish defaults for new sessions. They do not retroactively change the configuration of existing connections.

PostgreSQL configuration precedence depends on the setting source and context. Session-level settings can override applicable defaults, while settings that require a server restart cannot be changed immediately through a session command.

# 🗁 Reloading and Restarting PostgreSQL

Configuration changes do not all take effect in the same way.

There are two important operations:

**Reload configuration**

A reload causes PostgreSQL to reread configuration files without restarting the server.

SQL:

```sql
SELECT pg_reload_conf();
```

Linux service command:

```bash
sudo systemctl reload postgresql
```

Reloading is sufficient for many settings, including many authentication and logging changes.

**Restart PostgreSQL**

Some configuration settings require a complete server restart.

Linux service command:

```bash
sudo systemctl restart postgresql
```

Windows:

Restart the PostgreSQL service through Windows Services or an appropriate service-management command.

macOS with Homebrew:

```bash
brew services restart postgresql@18
```

Check whether a setting requires a restart:

```sql
SELECT
    name,
    setting,
    context,
    pending_restart
FROM pg_settings
WHERE name = 'max_connections';
```

A successful reload does not mean every configuration change has taken effect.

# 🗁 Logging Configuration

PostgreSQL provides logging settings that help administrators monitor database activity and investigate problems.

Important settings include:

**logging_collector**

Enables PostgreSQL's logging collector process.

```ini
logging_collector = on
```

**log_destination**

Specifies where log messages are sent.

```ini
log_destination = 'stderr'
```

Other supported destinations depend on the operating system and PostgreSQL version.

**log_directory**

Specifies the directory used for collected log files.

```ini
log_directory = 'log'
```

**log_filename**

Defines the log filename pattern.

```ini
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
```

**log_min_duration_statement**

Logs statements that take at least the specified number of milliseconds to complete.

```ini
log_min_duration_statement = 1000
```

This example logs statements that take at least one second.

Logging should be configured carefully because excessive logging can consume disk space and affect performance.

# 🗁 Configuration Best Practices

* Keep the original configuration files backed up before making changes.
* Understand the impact of each parameter before modifying it.
* Avoid increasing memory settings without considering concurrent workload.
* Use restrictive authentication rules.
* Prefer modern password authentication such as `scram-sha-256`.
* Avoid exposing PostgreSQL to untrusted networks.
* Use connection pooling for applications with high connection counts.
* Monitor logs after configuration changes.
* Understand whether a setting requires reload or restart.
* Document configuration changes.
* Review settings after PostgreSQL upgrades.

# 🗁 Practical Exercises

**Exercise: Inspect PostgreSQL Configuration**

Connect to PostgreSQL and execute:

```sql
SHOW config_file;
SHOW hba_file;
SHOW ident_file;

SHOW port;
SHOW listen_addresses;
SHOW max_connections;

SHOW shared_buffers;
SHOW work_mem;
SHOW maintenance_work_mem;
```

Identify the purpose of each setting.

**Exercise: Inspect Runtime Settings**

Execute:

```sql
SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
WHERE name IN (
    'port',
    'max_connections',
    'shared_buffers',
    'work_mem',
    'maintenance_work_mem'
);
```

Observe the current values and their sources.

**Exercise: Change a Session Setting**

Execute:

```sql
SET work_mem = '16MB';

SHOW work_mem;
```

Open another database session and compare the value.

Understand why the change does not automatically apply to every connection.

**Exercise: Change a Database-Level Setting**

Execute:

```sql
ALTER DATABASE postgres
SET work_mem = '8MB';
```

Reconnect to the database and verify:

```sql
SHOW work_mem;
```

Reset the setting:

```sql
ALTER DATABASE postgres
RESET work_mem;
```

**Exercise: Inspect Pending Restart Settings**

Execute:

```sql
SELECT
    name,
    setting,
    context,
    pending_restart
FROM pg_settings
WHERE pending_restart = true;
```

Understand which settings require a server restart.

# 🗁 Knowledge Check

* What is the purpose of `postgresql.conf`?
* What is the difference between `pg_hba.conf` and `pg_ident.conf`?
* What does `listen_addresses` control?
* What is the default PostgreSQL port?
* What does `shared_buffers` configure?
* Why can increasing `work_mem` consume significant memory?
* What is the purpose of `ALTER SYSTEM`?
* What is the difference between `SET` and `SET LOCAL`?
* What is the difference between reloading and restarting PostgreSQL?
* How can you determine whether a setting requires a restart?
* Why should authentication rules be configured carefully?

# 🗁 Key Takeaways

* PostgreSQL configuration controls server behavior, security, and resource usage.
* `postgresql.conf` contains the primary server settings.
* `pg_hba.conf` controls client authentication.
* `pg_ident.conf` manages operating-system username mappings.
* `pg_settings` provides information about runtime configuration.
* `ALTER SYSTEM` changes server-wide configuration.
* `SET` changes session-level settings.
* `SET LOCAL` applies a setting within a transaction.
* Some configuration changes require a reload, while others require a restart.
* Configuration should be adjusted according to workload and security requirements.

# 🗁 Further Reading

* [PostgreSQL Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html)
* [PostgreSQL Connection and Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
* [PostgreSQL Configuration File](https://www.postgresql.org/docs/current/config-setting.html)
* [PostgreSQL ALTER SYSTEM](https://www.postgresql.org/docs/current/sql-altersystem.html)
* [PostgreSQL pg_settings](https://www.postgresql.org/docs/current/view-pg-settings.html)
* [PostgreSQL Logging Configuration](https://www.postgresql.org/docs/current/runtime-config-logging.html)

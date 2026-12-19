# PostgreSQL Configuration

PostgreSQL provides several configuration mechanisms that control how the database server operates.

Configuration determines server behavior, including:

* Network connectivity
* Authentication
* Memory allocation
* Query execution
* Connection management
* Logging
* Background processes
* Transaction behavior
* Performance
* Security

Understanding PostgreSQL configuration is essential for database administration, performance tuning, troubleshooting, and production deployment.

# 🗁 PostgreSQL Configuration Files

PostgreSQL primarily uses three configuration files:

| File | Purpose |
| --- | --- |
| `postgresql.conf` | Main server configuration |
| `pg_hba.conf` | Client authentication rules |
| `pg_ident.conf` | Operating-system user to PostgreSQL role mappings |

Each file has a different responsibility.

**postgresql.conf**

Controls server-wide settings such as:

* Port number
* Listening addresses
* Memory configuration
* Connection limits
* Logging
* Query planner behavior
* Autovacuum
* Replication

**pg_hba.conf**

Controls which clients can connect, which databases and roles they can access, and which authentication methods they must use.

**pg_ident.conf**

Defines mappings between operating-system usernames and PostgreSQL role names for authentication methods that support user maps.

# 🗁 Locate Configuration Files

Use SHOW to inspect the active configuration file paths:

```sql
SHOW config_file;
```

Inspect the authentication configuration:

```sql
SHOW hba_file;
```

Inspect the user mapping configuration:

```sql
SHOW ident_file;
```

You can also inspect the PostgreSQL data directory:

```sql
SHOW data_directory;
```

The configuration files are commonly stored in the PostgreSQL data directory, but their locations can be customized.

# 🗁 Inspect Configuration Settings

PostgreSQL exposes active configuration settings through `pg_settings`.

Display all settings:

```sql
SELECT
    name,
    setting,
    unit,
    category
FROM pg_settings
ORDER BY name;
```

Inspect a specific setting:

```sql
SELECT
    name,
    setting,
    unit,
    source,
    context
FROM pg_settings
WHERE name = 'max_connections';
```

Important columns:

| Column | Description |
| --- | --- |
| `name` | Configuration parameter |
| `setting` | Current effective value |
| `unit` | Measurement unit, when applicable |
| `source` | Origin of the current setting |
| `context` | When and how the setting can be changed |
| `boot_val` | Compiled-in default value |
| `reset_val` | Value that would be restored by resetting the setting |
| `pending_restart` | Whether a restart is required to apply the changed setting |

Inspect settings that require a restart:

```sql
SELECT
    name,
    setting,
    pending_restart
FROM pg_settings
WHERE pending_restart = TRUE;
```

# 🗁 Configuration Contexts

The `context` column in `pg_settings` indicates when a configuration parameter can be changed.

Common contexts include:

| Context | Meaning |
| --- | --- |
| `internal` | Internal parameter; cannot be changed directly |
| `postmaster` | Requires a server restart |
| `sighup` | Can be changed through configuration reload |
| `backend` | Set when a backend process starts |
| `superuser-backend` | Requires superuser authority and applies to new backend sessions |
| `user` | Can be changed by individual sessions when permitted |
| `superuser` | Requires superuser authority to change |

These contexts help determine whether a configuration change needs a restart, reload, or session-level operation.

# 🗁 postgresql.conf

The main PostgreSQL configuration file is `postgresql.conf`.

Example configuration:

```conf
# Connection Settings

listen_addresses = 'localhost'
port = 5432
max_connections = 100

# Memory Settings

shared_buffers = 256MB
work_mem = 16MB
maintenance_work_mem = 128MB

# Logging Settings

logging_collector = on
log_min_duration_statement = 1000

# Query Planner

random_page_cost = 4.0
effective_cache_size = 1GB
```

These values are examples, not universal production recommendations.

The correct settings depend on available hardware, workload, PostgreSQL version, and operating environment.

# 🗁 Connection Configuration

PostgreSQL connection settings determine how clients connect to the server.

**listen_addresses**

Controls the network interfaces on which PostgreSQL listens.

```conf
listen_addresses = 'localhost'
```

Listen on all available IPv4 and IPv6 interfaces:

```conf
listen_addresses = '*'
```

Listening on all interfaces does not automatically authorize remote clients. Authentication rules and network firewall policies still apply.

**port**

Controls the TCP port used by PostgreSQL.

```conf
port = 5432
```

The commonly used default port is `5432`.

**max_connections**

Controls the maximum number of concurrent connections.

```conf
max_connections = 100
```

Increasing this value can increase memory consumption and operating-system resource usage.

Connection pooling is often preferable to allowing an excessively large number of direct application connections.

**superuser_reserved_connections**

Reserves connection slots for superusers.

```conf
superuser_reserved_connections = 3
```

The exact available connection capacity depends on the configured connection limits and PostgreSQL version.

# 🗁 Memory Configuration

PostgreSQL provides several memory-related settings.

**shared_buffers**

Controls the amount of memory PostgreSQL uses for shared buffer caching.

```conf
shared_buffers = 256MB
```

Shared buffers are used to cache database pages shared across PostgreSQL processes.

**work_mem**

Controls the approximate amount of memory available to an individual query operation, such as a sort or hash operation, before temporary disk files may be needed.

```conf
work_mem = 16MB
```

A single query can perform multiple memory-consuming operations. Multiple concurrent queries can therefore consume significantly more memory than the configured work_mem value.

**maintenance_work_mem**

Controls memory available for certain maintenance operations.

```conf
maintenance_work_mem = 128MB
```

It can affect operations such as VACUUM and CREATE INDEX.

**effective_cache_size**

Provides the query planner with an estimate of the total memory available for caching database pages through PostgreSQL shared buffers and the operating-system cache.

```conf
effective_cache_size = 1GB
```

This is a planner estimate, not a memory allocation.

# 🗁 Query Planner Configuration

PostgreSQL uses a cost-based query planner to select execution plans.

Several configuration parameters influence planner decisions.

**random_page_cost**

Estimates the cost of a nonsequential page read relative to sequential access.

```conf
random_page_cost = 4.0
```

Lower values can make index-based access paths more attractive.

**seq_page_cost**

Estimates the cost of sequential page access.

```conf
seq_page_cost = 1.0
```

**effective_cache_size**

Provides an estimate of cache availability for planner calculations.

**default_statistics_target**

Controls the default statistics target used by the planner.

```conf
default_statistics_target = 100
```

Higher statistics targets can improve estimates for some data distributions, at the cost of additional analysis work and catalog storage.

These parameters should be adjusted based on measured workload behavior rather than assumptions.

# 🗁 Logging Configuration

PostgreSQL provides logging settings for monitoring and troubleshooting.

**logging_collector**

Enables PostgreSQL's logging collector process.

```conf
logging_collector = on
```

**log_destination**

Controls the logging destination.

```conf
log_destination = 'stderr'
```

Supported destinations depend on the operating system and PostgreSQL build. Common options include `stderr`, `csvlog`, and `jsonlog` where supported.

**log_directory**

Specifies the directory used by the logging collector.

```conf
log_directory = 'log'
```

**log_filename**

Controls the log filename pattern.

```conf
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
```

**log_min_duration_statement**

Logs statements whose execution duration meets or exceeds the configured threshold.

```conf
log_min_duration_statement = 1000
```

The value is expressed in milliseconds.

**log_statement**

Controls which SQL statements are logged.

```conf
log_statement = 'ddl'
```

Common values:

* `none`: No statement logging through this setting.
* `ddl`: Log data definition statements.
* `mod`: Log data modification statements and DDL.
* `all`: Log all statements.

Statement logging can produce substantial log volume and may expose sensitive query information.

# 🗁 Authentication Configuration

PostgreSQL authentication is primarily configured through `pg_hba.conf`.

Example:

```conf
# TYPE  DATABASE      USER       ADDRESS          METHOD

local   all           all                         peer

host    all           all        127.0.0.1/32     scram-sha-256

host    all           all        ::1/128          scram-sha-256
```

Each rule specifies:

* Connection type
* Database
* PostgreSQL role
* Client address, where applicable
* Authentication method

Common authentication methods include:

| Method | Purpose |
| --- | --- |
| `trust` | Allows connections without password authentication |
| `reject` | Rejects matching connections |
| `scram-sha-256` | Password authentication using SCRAM-SHA-256 |
| `md5` | Legacy MD5 password authentication |
| `peer` | Uses operating-system identity for local connections |
| `ident` | Uses an ident server for client identity mapping |
| `cert` | Uses client TLS certificates |
| `ldap` | Authenticates against an LDAP server |
| `gss` | Uses GSSAPI authentication |
| `sspi` | Uses SSPI authentication on supported Windows systems |

The first matching rule is used. PostgreSQL does not continue searching later rules when authentication under that rule fails.

# 🗁 pg_ident.conf

The `pg_ident.conf` file defines user mappings for authentication methods that support identity maps.

Example:

```conf
# MAPNAME       SYSTEM-USERNAME       PG-USERNAME

admin_map       linux_admin           postgres
developer_map   linux_dev             app_user
```

A corresponding `pg_hba.conf` rule can reference the mapping:

```conf
local all all peer map=admin_map
```

This example illustrates the mapping mechanism. The rule and map should be designed to match the intended operating-system and PostgreSQL identities.

Inspect the mapping file path:

```sql
SHOW ident_file;
```

# 🗁 Modify Configuration Through ALTER SYSTEM

PostgreSQL supports ALTER SYSTEM for changing persistent server configuration.

Example:

```sql
ALTER SYSTEM
SET max_connections = '200';
```

Change shared buffer configuration:

```sql
ALTER SYSTEM
SET shared_buffers = '512MB';
```

Reset a setting changed through ALTER SYSTEM:

```sql
ALTER SYSTEM
RESET shared_buffers;
```

Reset all settings stored through ALTER SYSTEM:

```sql
ALTER SYSTEM
RESET ALL;
```

ALTER SYSTEM writes settings to `postgresql.auto.conf`.

This file is read alongside `postgresql.conf`, and its settings take precedence over corresponding settings from the main configuration file.

ALTER SYSTEM requires sufficient administrative authority and cannot be used inside a transaction block.

Not every parameter can be changed through ALTER SYSTEM.

# 🗁 Change Settings with SET

SET changes a configuration parameter for the current session when the parameter permits session-level modification.

Example:

```sql
SET work_mem = '32MB';
```

Change the statement timeout:

```sql
SET statement_timeout = '30s';
```

Inspect the current value:

```sql
SHOW work_mem;
```

Reset a setting to its default session value:

```sql
RESET work_mem;
```

Reset all session settings:

```sql
RESET ALL;
```

SET changes the current session. It does not automatically modify the persistent server configuration.

# 🗁 SET LOCAL

SET LOCAL changes a configuration parameter only for the current transaction.

Example:

```sql
BEGIN;

SET LOCAL statement_timeout = '5s';

SELECT *
FROM employees;

COMMIT;
```

The setting automatically returns to its previous value when the transaction ends.

SET LOCAL is useful when a particular transaction requires different execution settings.

Important differences:

| SET | SET LOCAL |
| --- | --- |
| Applies to the current session | Applies to the current transaction |
| Remains active until reset or session end | Automatically ends with the transaction |
| Can be used outside a transaction | Requires a transaction to have the intended local effect |

# 🗁 ALTER ROLE Configuration

PostgreSQL allows configuration defaults to be assigned to individual roles.

Example:

```sql
ALTER ROLE app_user
SET statement_timeout = '30s';
```

Configure the timezone:

```sql
ALTER ROLE app_user
SET timezone = 'UTC';
```

These settings are applied when a new session is established by the role.

Reset a role-specific setting:

```sql
ALTER ROLE app_user
RESET statement_timeout;
```

Role-specific settings are useful when different applications require different defaults.

# 🗁 Database-Specific Configuration

A role can have different settings depending on the database it connects to.

Example:

```sql
ALTER ROLE app_user
IN DATABASE company_db
SET search_path = app, public;
```

Configure a timeout for a reporting database:

```sql
ALTER ROLE reporting_user
IN DATABASE analytics_db
SET statement_timeout = '60s';
```

This allows configuration to be scoped to a particular role and database combination.

# 🗁 Configuration Precedence

PostgreSQL can obtain settings from several sources.

Common sources include:

* Compiled-in defaults
* Configuration files
* `postgresql.auto.conf`
* Command-line server options
* Database-specific settings
* Role-specific settings
* Role-and-database-specific settings
* Session-level SET commands
* Transaction-local SET LOCAL commands

The effective setting depends on the source's precedence and the parameter's context.

For example:

```sql
ALTER SYSTEM
SET work_mem = '32MB';
```

A user session can override that value:

```sql
SET work_mem = '64MB';
```

The session now uses its session-level value.

Inspect the effective value and its source:

```sql
SELECT
    name,
    setting,
    source,
    sourcefile,
    sourceline,
    context,
    pending_restart
FROM pg_settings
WHERE name = 'work_mem';
```

Some source-file details may be restricted to sufficiently privileged users.

# 🗁 Reload Configuration

Many PostgreSQL settings can be applied without restarting the server.

A configuration reload causes PostgreSQL to reread applicable configuration files.

Use:

```sql
SELECT pg_reload_conf();
```

Alternatively, use the operating-system utility:

```bash
pg_ctl reload -D /path/to/data_directory
```

Or send a SIGHUP signal to the PostgreSQL server process on supported Unix-like systems.

A successful reload request does not guarantee that every configuration change has taken effect. Some parameters require a restart.

Inspect configuration-file errors:

```sql
SELECT
    sourcefile,
    sourceline,
    name,
    setting,
    applied,
    error
FROM pg_file_settings
WHERE error IS NOT NULL
   OR applied = FALSE;
```

This view helps identify invalid settings and configuration entries that were not applied.

# 🗁 Restart PostgreSQL

Some parameters require a full server restart.

For example, `max_connections` and `shared_buffers` are startup parameters.

After changing them, restart PostgreSQL using the appropriate service manager.

On systems using systemd:

```bash
sudo systemctl restart postgresql
```

On installations with a version-specific service:

```bash
sudo systemctl restart postgresql@16-main
```

The exact service name depends on the operating system and installation.

For manually managed clusters:

```bash
pg_ctl restart -D /path/to/data_directory
```

Before restarting a production database, consider active sessions, application availability, replication, and failover arrangements.

# 🗁 Reload vs Restart

| Operation | Purpose | Typical use |
| --- | --- | --- |
| Reload | Rereads applicable configuration files | Logging settings, authentication rules, reloadable server settings |
| Restart | Stops and starts the PostgreSQL server | Startup-only settings such as shared_buffers |

A reload does not apply settings whose context requires a restart.

PostgreSQL exposes this through `pg_settings.pending_restart`.

Example:

```sql
SELECT
    name,
    setting,
    pending_restart
FROM pg_settings
WHERE pending_restart;
```

# 🗁 pg_settings vs pg_file_settings

These views provide different information.

**pg_settings**

Displays the active configuration values and related metadata.

```sql
SELECT
    name,
    setting,
    source,
    context
FROM pg_settings;
```

**pg_file_settings**

Displays configuration entries found in the configuration files and whether they were successfully applied.

```sql
SELECT
    sourcefile,
    sourceline,
    name,
    setting,
    applied,
    error
FROM pg_file_settings;
```

Use `pg_settings` to inspect effective settings and `pg_file_settings` to investigate configuration-file contents and parsing problems.

# 🗁 Environment Variables and Server Startup Options

PostgreSQL can receive configuration through environment variables and command-line options.

Example environment variables:

```bash
export PGHOST=localhost
export PGPORT=5432
export PGDATABASE=company_db
export PGUSER=app_user
```

These variables are commonly used by PostgreSQL client applications.

Server startup options can also override configuration settings.

Example:

```bash
postgres -D /var/lib/postgresql/data -c max_connections=200
```

This starts PostgreSQL with a command-line configuration override.

Server startup options and client connection environment variables serve different purposes.

# 🗁 Configuration Management Best Practices

* Keep a documented record of configuration changes.
* Understand the parameter context before changing a setting.
* Prefer measured performance tuning over arbitrary values.
* Avoid exposing PostgreSQL unnecessarily through public network interfaces.
* Use strong authentication methods.
* Keep `pg_hba.conf` rules specific and ordered carefully.
* Avoid broad `trust` authentication rules.
* Monitor connection counts and memory consumption.
* Review logging volume and retention.
* Use ALTER SYSTEM selectively rather than treating it as a replacement for configuration management.
* Keep production configuration under version control where appropriate.
* Test changes in a staging environment.
* Check `pending_restart` after modifying startup-only settings.
* Review `pg_file_settings` after configuration changes.
* Document the reason, expected effect, and rollback procedure for important changes.

# 🗁 Practical Exercises

**Exercise: Explore Configuration Files**

* Connect to PostgreSQL using PSQL.
* Display `config_file`.
* Display `hba_file`.
* Display `ident_file`.
* Display `data_directory`.
* Record their locations.

**Exercise: Inspect Server Settings**

* Query `pg_settings`.
* Inspect `max_connections`.
* Inspect `shared_buffers`.
* Inspect `work_mem`.
* Inspect `listen_addresses`.
* Identify the context and source of each setting.

**Exercise: Modify Session Settings**

* Change work_mem using SET.
* Inspect the new value.
* Use RESET.
* Confirm the original session value.

**Exercise: Transaction-Local Settings**

* Begin a transaction.
* Set statement_timeout using SET LOCAL.
* Inspect the setting.
* Commit the transaction.
* Verify that the local override has ended.

**Exercise: Persistent Configuration**

* Change a reloadable setting using ALTER SYSTEM in a test environment.
* Inspect `postgresql.auto.conf`.
* Reload the server configuration.
* Verify the effective value.
* Reset the setting.

**Exercise: Role-Specific Configuration**

* Assign a timezone to an application role.
* Open a new session using that role.
* Inspect the timezone.
* Configure a database-specific statement timeout.
* Verify the behavior.

**Exercise: Authentication Configuration**

* Inspect `pg_hba.conf`.
* Identify local and TCP connection rules.
* Review rule ordering.
* Identify authentication methods.
* Inspect `pg_ident.conf` if user mapping is configured.

**Exercise: Reload vs Restart**

* Inspect `pending_restart`.
* Change a reloadable setting.
* Reload PostgreSQL.
* Change a startup-only setting in a test environment.
* Confirm that a restart is required.

# 🗁 Knowledge Check

* What are the three primary PostgreSQL configuration files?
* What is the purpose of `postgresql.conf`?
* What does `pg_hba.conf` control?
* What is the purpose of `pg_ident.conf`?
* How can you inspect the active configuration file paths?
* What is `pg_settings`?
* What does the context column represent?
* What is the difference between shared_buffers and work_mem?
* What does effective_cache_size control?
* What is the purpose of ALTER SYSTEM?
* Where does ALTER SYSTEM store its changes?
* What is the difference between SET and SET LOCAL?
* How can role-specific configuration be assigned?
* What does pg_reload_conf() do?
* Which settings require a server restart?
* What is the purpose of pending_restart?
* What is the difference between pg_settings and pg_file_settings?
* Why does the order of pg_hba.conf rules matter?
* Does listening on all interfaces automatically permit remote access?
* Why should configuration changes be tested before production deployment?

# 🗁 Key Takeaways

* PostgreSQL configuration controls server behavior and database operations.
* `postgresql.conf` manages general server settings.
* `pg_hba.conf` defines client authentication rules.
* `pg_ident.conf` maps external operating-system identities to PostgreSQL roles.
* `pg_settings` provides information about effective configuration.
* ALTER SYSTEM stores persistent overrides in `postgresql.auto.conf`.
* SET changes session configuration, while SET LOCAL applies within a transaction.
* Role-specific settings provide application-level configuration control.
* Reload applies eligible configuration changes without restarting the server.
* Startup-only parameters require a server restart.
* Configuration should be managed carefully and validated through measurement.

# 🗁 Further Reading

* [PostgreSQL Server Configuration](https://www.postgresql.org/docs/current/runtime-config.html)
* [PostgreSQL Configuration File](https://www.postgresql.org/docs/current/config-setting.html)
* [PostgreSQL File Locations](https://www.postgresql.org/docs/current/runtime-config-file-locations.html)
* [PostgreSQL Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
* [PostgreSQL Authentication Methods](https://www.postgresql.org/docs/current/auth-methods.html)
* [PostgreSQL ALTER SYSTEM](https://www.postgresql.org/docs/current/sql-altersystem.html)
* [PostgreSQL SET](https://www.postgresql.org/docs/current/sql-set.html)
* [PostgreSQL System Information Functions](https://www.postgresql.org/docs/current/functions-info.html)

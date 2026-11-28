# PostgreSQL Installation

PostgreSQL installation is the process of setting up the PostgreSQL database server and its supporting tools on an operating system.

After installation, you can create databases, execute SQL queries, manage users, and connect applications to PostgreSQL.

This guide covers installation on Windows, Linux, and macOS, along with initial verification and basic setup.

# 🗁 PostgreSQL Components

A typical PostgreSQL installation includes several components.

| Component | Description |
| --- | --- |
| PostgreSQL Server | The database server that manages databases and processes queries |
| PSQL | Command-line client for interacting with PostgreSQL |
| pgAdmin | Graphical administration and management tool |
| pg_dump | Utility for creating logical database backups |
| pg_restore | Utility for restoring archives created by `pg_dump` |
| createdb | Command-line utility for creating databases |
| createuser | Command-line utility for creating database users |
| PostgreSQL Service | Operating-system service that manages the server process |

You do not necessarily need every graphical tool. The PostgreSQL server and command-line utilities are sufficient for many development workflows.

# 🗁 Check System Requirements

Before installing PostgreSQL, make sure your system has:

* A supported operating system.
* Sufficient disk space for installation and database storage.
* Adequate memory for your expected workload.
* Administrative privileges when required.
* Network access if you are downloading the installer or packages.

For development, a typical personal computer is generally sufficient.

# 🗁 Install PostgreSQL on Windows

The official PostgreSQL Windows installer is distributed through the PostgreSQL website and provided by EDB.

**Download PostgreSQL:**

Visit:

[PostgreSQL Windows Downloads](https://www.postgresql.org/download/windows/)

Follow these steps:

* Open the PostgreSQL download page.
* Select the Windows download option.
* Download the installer for your desired PostgreSQL version.
* Run the downloaded installer.

<text> <escape> </escape> </text>

**Choose installation components:**

The installer typically provides several selectable components:

* PostgreSQL Server
* pgAdmin 4
* Command Line Tools
* Stack Builder

For a standard development environment, PostgreSQL Server, pgAdmin 4, and Command Line Tools are useful choices.

**Select the installation directory:**

Choose where PostgreSQL should be installed.

Example:

```text
C:\Program Files\PostgreSQL\18\
```

The version number in the path depends on the version being installed.

**Select the data directory:**

PostgreSQL stores database files in its data directory.

Example:

```text
C:\Program Files\PostgreSQL\18\data\
```

You can choose another directory if you prefer to keep database files separate from application files.

**Set the database superuser password:**

The installer asks you to configure a password for the initial PostgreSQL administrative account, commonly named `postgres`.

Choose a strong password and keep it available for future database administration.

**Configure the port:**

The default PostgreSQL port is:

```text
5432
```

Keep the default port unless another PostgreSQL instance or service is already using it.

**Select the locale:**

Choose the appropriate locale for your environment or use the installer default.

Locale settings can affect sorting, character classification, and text comparisons.

**Complete installation:**

Review the installation settings and start the installation.

After installation, PostgreSQL is generally configured as a Windows service and starts automatically.

# 🗁 Verify PostgreSQL Installation on Windows

Open PowerShell or Command Prompt.

Check the PostgreSQL client version:

```bash
psql --version
```

Example output:

```text
psql (PostgreSQL) 18.x
```

The exact version depends on your installation.

If Windows cannot find `psql`, add PostgreSQL's `bin` directory to your system PATH.

Example:

```text
C:\Program Files\PostgreSQL\18\bin
```

Connect to the default PostgreSQL server:

```bash
psql -U postgres -h localhost -p 5432
```

Enter the password configured during installation.

If the connection succeeds, you should see a PostgreSQL prompt similar to:

```text
postgres=#
```

# 🗁 Install PostgreSQL on Ubuntu / Debian

PostgreSQL can be installed using the APT package manager.

Update package information:

```bash
sudo apt update
```

Install PostgreSQL:

```bash
sudo apt install postgresql postgresql-contrib
```

The package manager installs the PostgreSQL server and supporting utilities available through the configured repositories.

Check the PostgreSQL service:

```bash
sudo systemctl status postgresql
```

Start PostgreSQL if it is not running:

```bash
sudo systemctl start postgresql
```

Enable PostgreSQL to start automatically at system boot:

```bash
sudo systemctl enable postgresql
```

# 🗁 Verify PostgreSQL Installation on Linux

Check the installed client version:

```bash
psql --version
```

Switch to the PostgreSQL operating-system account:

```bash
sudo -i -u postgres
```

Open the PostgreSQL interactive terminal:

```bash
psql
```

You should see a prompt similar to:

```text
postgres=#
```

Exit PSQL:

```sql
\q
```

Return to your previous operating-system user:

```bash
exit
```

# 🗁 Install PostgreSQL on macOS

There are several ways to install PostgreSQL on macOS. Homebrew is a common option for development environments.

First, check whether Homebrew is installed:

```bash
brew --version
```

If Homebrew is not installed, follow its official installation instructions:

[Homebrew Official Website](https://brew.sh/)

Update Homebrew:

```bash
brew update
```

Install PostgreSQL:

```bash
brew install postgresql@18
```

The versioned package name may change as PostgreSQL releases new major versions.

Start PostgreSQL as a background service:

```bash
brew services start postgresql@18
```

Check the installed version:

```bash
psql --version
```

If the `psql` command is unavailable, configure your shell PATH according to Homebrew's installation instructions.

# 🗁 Verify the Database Server

Installing the client utility does not necessarily mean the database server is running.

You should verify both the client and server.

**Check the client:**

```bash
psql --version
```

**Check server readiness on Linux:**

```bash
pg_isready
```

Example output:

```text
localhost:5432 - accepting connections
```

**Check server readiness on Windows:**

```bash
pg_isready -h localhost -p 5432
```

**Check server readiness on macOS:**

```bash
pg_isready
```

A successful readiness check indicates that PostgreSQL is accepting connection attempts at the specified address and port.

# 🗁 Connect to PostgreSQL

Use the following command to connect to a local PostgreSQL server:

```bash
psql -U postgres -h localhost -p 5432
```

Arguments:

| Argument | Meaning |
| --- | --- |
| `-U postgres` | Specifies the database username |
| `-h localhost` | Specifies the database server host |
| `-p 5432` | Specifies the server port |

You can also specify a database:

```bash
psql -U postgres -h localhost -p 5432 -d postgres
```

The `-d` option specifies the database name.

# 🗁 Run Your First SQL Query

After connecting to PostgreSQL, execute:

```sql
SELECT version();
```

This returns the PostgreSQL server version and additional build information.

Check the current database:

```sql
SELECT current_database();
```

Check the current database user:

```sql
SELECT current_user;
```

Check the current server time:

```sql
SELECT NOW();
```

List available databases:

```sql
\l
```

List database users and roles:

```sql
\du
```

Exit the PSQL terminal:

```sql
\q
```

# 🗁 Understanding the PostgreSQL Data Directory

PostgreSQL stores database files, configuration files, transaction logs, and other internal information in its data directory.

The data directory is commonly referred to as `PGDATA`.

Typical examples:

**Windows:**

```text
C:\Program Files\PostgreSQL\18\data\
```

**Linux:**

```text
/var/lib/postgresql/18/main/
```

**macOS with Homebrew:**

The location depends on the Homebrew installation and PostgreSQL package configuration.

The data directory generally contains:

| Item | Purpose |
| --- | --- |
| `base/` | Database-specific storage files |
| `global/` | Cluster-wide system catalogs |
| `pg_wal/` | Write-Ahead Log files |
| `pg_tblspc/` | Tablespace symbolic links |
| `postgresql.conf` | Main server configuration |
| `pg_hba.conf` | Client authentication configuration |
| `pg_ident.conf` | User name mapping configuration |
| `PG_VERSION` | PostgreSQL major version identifier |

Do not manually modify or delete internal database files. PostgreSQL manages these files itself.

# 🗁 Common Installation Problems

**Port 5432 is already in use**

Another PostgreSQL instance or application may already be using the default port.

Check whether the port is occupied.

Linux:

```bash
sudo ss -ltnp | grep 5432
```

Windows:

```powershell
netstat -ano | findstr :5432
```

macOS:

```bash
lsof -i :5432
```

You can stop the conflicting service or configure PostgreSQL to use another available port.

**Connection refused**

Possible causes:

* PostgreSQL server is not running.
* Incorrect hostname or port.
* Server is listening on a different network interface.
* Firewall or network configuration is blocking the connection.

Check server status and verify the connection parameters.

**Password authentication failed**

Possible causes:

* Incorrect username.
* Incorrect password.
* Authentication rules do not permit the requested connection method.

Check the credentials and authentication configuration.

**PSQL command not found**

The PostgreSQL command-line tools may not be installed or their executable directory may not be included in PATH.

Verify the installation and configure PATH.

**PostgreSQL service fails to start**

Possible causes:

* Invalid configuration.
* Incorrect data directory permissions.
* Insufficient disk space.
* Port conflict.
* Incompatible data directory version.

Inspect PostgreSQL logs and service status to identify the underlying problem.

# 🗁 Installation Best Practices

* Install PostgreSQL from official or trusted package sources.
* Choose a supported PostgreSQL major version.
* Use a strong password for administrative accounts.
* Keep the database data directory in an appropriate storage location.
* Avoid exposing the database server publicly without proper security configuration.
* Keep PostgreSQL and its supporting tools updated.
* Understand the difference between database users and operating-system users.
* Configure backups before storing important data.
* Use a dedicated application database user instead of the superuser for normal application connections.

# 🗁 Practical Exercises

**Exercise: Verify Your Installation**

* Install PostgreSQL on your operating system.
* Open a terminal.
* Check the PostgreSQL client version.
* Verify that the server is running.
* Connect using the `postgres` account.
* Execute `SELECT version();`.
* Check the current database and user.
* List available databases.
* Exit the PSQL terminal.

**Exercise: Diagnose a Connection Problem**

Intentionally use an incorrect port when connecting:

```bash
psql -U postgres -h localhost -p 9999
```

Observe the error.

Then connect using the correct port:

```bash
psql -U postgres -h localhost -p 5432
```

Compare the results and understand how connection parameters affect database connectivity.

# 🗁 Knowledge Check

* What is the purpose of the PostgreSQL server?
* What is PSQL?
* Which port does PostgreSQL use by default?
* What is the purpose of the `postgres` account?
* How do you check the PostgreSQL client version?
* How do you verify that the database server is accepting connections?
* What is the purpose of the PostgreSQL data directory?
* What is the difference between a PostgreSQL client and server?
* Why should applications avoid connecting with a superuser account?

# 🗁 Key Takeaways

* PostgreSQL is available for Windows, Linux, and macOS.
* PostgreSQL Server manages database operations.
* PSQL provides command-line access to PostgreSQL.
* The default PostgreSQL port is `5432`.
* The initial administrative account is commonly named `postgres`.
* `psql --version` checks the installed client version.
* `pg_isready` checks server connection readiness.
* `SELECT version();` displays server version information.
* PostgreSQL stores database files in its data directory.

# 🗁 Further Reading

* [PostgreSQL Official Downloads](https://www.postgresql.org/download/)
* [PostgreSQL Installation Documentation](https://www.postgresql.org/docs/current/installation.html)
* [PostgreSQL Windows Installation](https://www.postgresql.org/download/windows/)
* [PostgreSQL APT Repository](https://www.postgresql.org/download/linux/ubuntu/)
* [Homebrew PostgreSQL Formula](https://formulae.brew.sh/formula/postgresql@18)
* [PostgreSQL PSQL Documentation](https://www.postgresql.org/docs/current/app-psql.html)

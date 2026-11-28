# PSQL Basics

PSQL is PostgreSQL's official interactive command-line client. It allows developers and database administrators to connect to PostgreSQL servers, execute SQL statements, inspect database objects, and perform database operations directly from a terminal.

Unlike graphical database tools, PSQL provides a lightweight terminal-based environment that is particularly useful for development, administration, automation, and troubleshooting.

# 🗁 What Is PSQL?

PSQL is a command-line program that communicates with a PostgreSQL database server.

It provides two primary ways to interact with PostgreSQL:

* **SQL statements:** Standard SQL commands used to create, read, update, and delete database objects and records.
* **Meta-commands:** Special PSQL commands used to manage connections, inspect database objects, execute scripts, and control the interactive terminal.

Example SQL statement:

```sql
SELECT version();
```

Example PSQL meta-command:

```sql
\l
```

SQL statements are processed by the PostgreSQL server, whereas PSQL meta-commands are interpreted by the PSQL client itself.

# 🗁 Check PSQL Installation

Before using PSQL, verify that the PostgreSQL command-line client is installed.

```bash
psql --version
```

Example output:

```text
psql (PostgreSQL) 18.x
```

The actual version depends on your installation.

If the command is not recognized, verify that PostgreSQL's `bin` directory is included in your system PATH.

# 🗁 Connect to PostgreSQL

The basic PSQL connection syntax is:

```bash
psql -U username -h hostname -p port -d database_name
```

Arguments:

| Argument | Description |
| --- | --- |
| `-U` | Database username |
| `-h` | Database server hostname or IP address |
| `-p` | Database server port |
| `-d` | Database name |

Connect to a local PostgreSQL server:

```bash
psql -U postgres -h localhost -p 5432 -d postgres
```

PSQL prompts for a password when required by the authentication configuration.

You can also connect using a shorter command:

```bash
psql -U postgres
```

When connection parameters are omitted, PSQL uses applicable defaults and environment variables.

# 🗁 Connect Without Specifying a Database

If you omit the database name, PSQL normally attempts to connect to a database with the same name as the specified user.

Example:

```bash
psql -U postgres
```

This commonly connects to the `postgres` database when the username is `postgres`.

However, the target database must exist and authentication must permit the connection.

# 🗁 Understanding the PSQL Prompt

After connecting successfully, PSQL displays an interactive prompt.

Example:

```text
postgres=#
```

The prompt provides information about the current connection and execution state.

Common prompt indicators:

| Prompt | Meaning |
| --- | --- |
| `postgres=#` | Connected as a role with superuser privileges |
| `postgres=>` | Connected as a regular database role |
| `postgres-#` | Continuing a multiline SQL command |
| `postgres-'>` | Inside an unfinished single-quoted string |
| `postgres-">` | Inside an unfinished double-quoted identifier |
| `postgres-!>` | An error occurred during command processing |

The prompt name is normally the current database name.

You can customize the PSQL prompt using the `PROMPT1`, `PROMPT2`, and `PROMPT3` settings.

# 🗁 Execute SQL Statements

Once connected, you can execute SQL statements directly inside PSQL.

Example:

```sql
SELECT version();
```

Get the current database:

```sql
SELECT current_database();
```

Get the current user:

```sql
SELECT current_user;
```

Get the current timestamp:

```sql
SELECT NOW();
```

SQL statements generally end with a semicolon (`;`).

If you do not include a semicolon, PSQL waits for the remainder of the statement.

Example:

```sql
SELECT
    current_database(),
    current_user;
```

# 🗁 Create a Database

You can create a database using SQL.

```sql
CREATE DATABASE company_db;
```

Connect to the newly created database:

```sql
\c company_db
```

The `\c` command is a PSQL meta-command that switches the current connection to another database.

Verify the connection:

```sql
SELECT current_database();
```

# 🗁 Create a Table

After connecting to `company_db`, create a table.

```sql
CREATE TABLE employees (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    salary NUMERIC(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

This creates an `employees` table with:

* An automatically generated primary key.
* A required employee name.
* A unique email address.
* A numeric salary.
* A timestamp indicating record creation.

# 🗁 Insert Records

Insert some sample records:

```sql
INSERT INTO employees (name, email, salary)
VALUES
    ('Alice', 'alice@example.com', 5000.00),
    ('Bob', 'bob@example.com', 6000.00),
    ('Charlie', 'charlie@example.com', 5500.00);
```

PostgreSQL generates the `id` and `created_at` values automatically.

# 🗁 Retrieve Records

Use `SELECT` to retrieve records.

```sql
SELECT * FROM employees;
```

Retrieve selected columns:

```sql
SELECT
    id,
    name,
    email,
    salary
FROM employees;
```

Filter records:

```sql
SELECT *
FROM employees
WHERE salary > 5000;
```

Sort records:

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

PSQL displays the query results in a formatted terminal table.

# 🗁 Update Records

Use `UPDATE` to modify existing records.

```sql
UPDATE employees
SET salary = 6500.00
WHERE id = 1;
```

Verify the update:

```sql
SELECT *
FROM employees
WHERE id = 1;
```

Always consider the `WHERE` condition carefully. Without it, the statement updates every row in the table.

# 🗁 Delete Records

Use `DELETE` to remove records.

```sql
DELETE FROM employees
WHERE id = 3;
```

Verify the remaining records:

```sql
SELECT * FROM employees;
```

Without a `WHERE` condition, `DELETE` removes all rows from the table.

# 🗁 List Databases

PSQL provides a meta-command for listing databases.

```sql
\l
```

You can also use:

```sql
\list
```

These commands display available databases and information such as owners, encoding, and access privileges.

# 🗁 Connect to Another Database

Use `\c` or `\connect` to switch databases.

```sql
\c company_db
```

The full form:

```sql
\connect company_db
```

You can also specify a different username and host:

```sql
\connect company_db postgres localhost 5432
```

PSQL establishes a new connection using the specified parameters.

# 🗁 Display Tables

List tables in the current schema search path:

```sql
\dt
```

List tables across all schemas:

```sql
\dt *.*
```

Display additional information:

```sql
\dt+
```

These commands are especially useful when exploring unfamiliar databases.

# 🗁 Describe a Table

Use `\d` to inspect a database object.

Describe the employees table:

```sql
\d employees
```

Display additional information:

```sql
\d+ employees
```

The output includes information such as:

* Column names
* Data types
* Nullable constraints
* Default values
* Indexes
* Primary keys
* Foreign keys

# 🗁 List Database Roles

Display PostgreSQL roles:

```sql
\du
```

Display additional role information:

```sql
\du+
```

This is useful for inspecting database users and their privileges.

# 🗁 View Current Connection Information

Use:

```sql
\conninfo
```

This displays information about the current database connection, including the database, user, host, and port where applicable.

# 🗁 Execute SQL Files

PSQL can execute SQL scripts stored in files.

Example file: `setup.sql`

```sql
CREATE DATABASE training_db;
```

Execute the file from your operating-system terminal:

```bash
psql -U postgres -f setup.sql
```

To execute a script against a specific database:

```bash
psql -U postgres -d company_db -f setup.sql
```

You can also execute a script from inside an active PSQL session:

```sql
\i setup.sql
```

The `\i` command executes the contents of the specified file.

# 🗁 Execute SQL Without Entering Interactive Mode

The `-c` option executes a command directly from the operating-system terminal.

Example:

```bash
psql -U postgres -d company_db -c "SELECT * FROM employees;"
```

Execute multiple commands:

```bash
psql -U postgres -d company_db -c "SELECT current_database();" -c "SELECT current_user;"
```

This is useful for shell scripts and automated workflows.

# 🗁 Exit PSQL

Use:

```sql
\q
```

This closes the interactive PSQL session.

You can also press `Ctrl + D` in a terminal on systems that support this input behavior.

Exiting PSQL disconnects the client but does not stop the PostgreSQL server.

# 🗁 Useful PSQL Variables and Environment Settings

PSQL supports environment variables that influence connection defaults and client behavior.

| Variable | Purpose |
| --- | --- |
| `PGHOST` | Default database host |
| `PGPORT` | Default database port |
| `PGDATABASE` | Default database name |
| `PGUSER` | Default database username |
| `PGPASSWORD` | Supplies a password through the environment |
| `PGSSLMODE` | Controls SSL connection behavior |
| `PGSERVICE` | Selects a connection service definition |

Example on Linux:

```bash
export PGHOST=localhost
export PGPORT=5432
export PGDATABASE=company_db
export PGUSER=postgres
```

Now you can connect with:

```bash
psql
```

For password management, prefer a properly secured password file or another supported authentication mechanism instead of storing passwords in shell history or scripts.

# 🗁 PSQL Configuration File

PSQL supports a user-specific configuration file named `.psqlrc`.

It is loaded when an interactive PSQL session starts.

Typical locations:

**Linux / macOS:**

```text
~/.psqlrc
```

**Windows:**

```text
%APPDATA%\postgresql\psqlrc.conf
```

You can use this file to configure:

* Display formatting
* Query timing
* Prompt appearance
* Output behavior
* Frequently used client settings

Example:

```text
\set ON_ERROR_STOP on
\timing on
\x auto
```

These settings enable error-stop behavior for script execution, display query execution time, and automatically select expanded output when appropriate.

# 🗁 PSQL Output Formatting

PSQL supports several output modes.

**Default table output:**

```sql
SELECT * FROM employees;
```

**Expanded output:**

```sql
\x
SELECT * FROM employees;
```

Expanded output displays each row as a vertical list of column values.

Toggle expanded output:

```sql
\x
```

**CSV output:**

```sql
\copy employees TO 'employees.csv' WITH (FORMAT CSV, HEADER);
```

This exports table data into a CSV file using the client machine's filesystem.

**Unaligned output:**

```sql
\pset format unaligned
```

Return to aligned output:

```sql
\pset format aligned
```

# 🗁 Common PSQL Errors

**Connection refused**

Possible causes:

* PostgreSQL server is not running.
* Incorrect hostname or port.
* Network connection is unavailable.
* Server is listening on a different interface.

**Password authentication failed**

Possible causes:

* Incorrect password.
* Incorrect username.
* Authentication rules do not permit the requested connection.

**Database does not exist**

The requested database may not have been created or the database name may be incorrect.

List databases:

```sql
\l
```

**Relation does not exist**

A table or other relation may not exist in the current schema search path.

Inspect available tables:

```sql
\dt *.*
```

**Syntax error**

Possible causes:

* Missing semicolon.
* Incorrect SQL syntax.
* Misspelled identifiers.
* Unclosed quotes or parentheses.

When PSQL displays a continuation prompt, inspect the unfinished statement before submitting additional commands.

# 🗁 Practical Exercises

**Exercise: Connect to PostgreSQL**

* Open your terminal.
* Check the PSQL version.
* Connect to the local PostgreSQL server.
* Display the current database.
* Display the current user.
* Display the connection information.
* Exit PSQL.

**Exercise: Create a Practice Database**

Create a database:

```sql
CREATE DATABASE psql_lab;
```

Connect to it:

```sql
\c psql_lab
```

Create a table:

```sql
CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    age INTEGER
);
```

Insert records:

```sql
INSERT INTO students (name, email, age)
VALUES
    ('Alice', 'alice@example.com', 22),
    ('Bob', 'bob@example.com', 24),
    ('Charlie', 'charlie@example.com', 21);
```

Retrieve records:

```sql
SELECT * FROM students;
```

**Exercise: Explore Database Objects**

Execute:

```sql
\l
\dt
\d students
\du
\conninfo
```

Observe the output and understand what each command displays.

**Exercise: Export Table Data**

Export students to a CSV file:

```sql
\copy students TO 'students.csv' WITH (FORMAT CSV, HEADER);
```

Verify that the file exists on the machine running PSQL.

**Exercise: Execute an External SQL Script**

Create a file named `practice.sql`:

```sql
SELECT current_database();

SELECT COUNT(*)
FROM students;

SELECT *
FROM students
ORDER BY age;
```

Execute it inside PSQL:

```sql
\i practice.sql
```

# 🗁 Knowledge Check

* What is PSQL?
* What is the difference between SQL statements and PSQL meta-commands?
* How do you connect to a PostgreSQL database?
* What does the `-U` option specify?
* What does the `\l` command display?
* What is the purpose of `\c`?
* How do you describe a table?
* How do you list database roles?
* What is the difference between `\i` and the `-f` option?
* What does `\q` do?
* What is the purpose of the `.psqlrc` file?
* Why is PSQL useful for database automation?

# 🗁 Key Takeaways

* PSQL is PostgreSQL's official interactive command-line client.
* SQL statements are executed by the database server.
* PSQL meta-commands are interpreted by the client.
* `\l` lists databases.
* `\c` switches databases.
* `\dt` lists tables.
* `\d` describes database objects.
* `\du` lists roles.
* `\i` executes a SQL file from an interactive session.
* The `-c` option executes SQL directly from a terminal.
* `\q` exits PSQL without stopping the database server.

# 🗁 Further Reading

* [PostgreSQL PSQL Documentation](https://www.postgresql.org/docs/current/app-psql.html)
* [PSQL Command Reference](https://www.postgresql.org/docs/current/app-psql.html#APP-PSQL-META-COMMANDS)
* [PostgreSQL Client Applications](https://www.postgresql.org/docs/current/reference-client.html)
* [PostgreSQL Environment Variables](https://www.postgresql.org/docs/current/libpq-envars.html)
* [PostgreSQL SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)

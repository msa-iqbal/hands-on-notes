# PSQL Meta-Commands

PSQL meta-commands are special commands provided by PostgreSQL's interactive command-line client.

They allow developers and database administrators to inspect database objects, manage connections, control terminal output, execute SQL files, and perform other client-side operations.

Unlike SQL statements, PSQL meta-commands are interpreted by the PSQL client rather than sent to the PostgreSQL server as SQL queries.

# 🗁 What Are PSQL Meta-Commands?

A meta-command is a special instruction that begins with a backslash (`\`).

Example:

```sql
\l
```

This command lists available databases.

Another example:

```sql
\dt
```

This command lists tables in the current schema search path.

Compare a SQL statement with a PSQL meta-command:

**SQL statement:**

```sql
SELECT current_database();
```

**PSQL meta-command:**

```sql
\conninfo
```

The SQL statement is executed by PostgreSQL, while the meta-command is handled by PSQL.

# 🗁 Meta-Command Syntax

The general syntax is:

```text
\command [arguments]
```

Examples:

```sql
\l
\c company_db
\dt
\d employees
\du
```

Important characteristics:

* Meta-commands begin with `\`.
* They generally do not require a semicolon.
* They are interpreted by the PSQL client.
* Many meta-commands accept additional arguments.
* Some commands can execute SQL queries or external programs.

# 🗁 Database Management Commands

These commands help inspect and switch between databases.

**\l — List Databases**

Lists available databases.

```sql
\l
```

Equivalent command:

```sql
\list
```

Display additional information:

```sql
\l+
```

**\c — Connect to a Database**

Switches the current connection to another database.

```sql
\c company_db
```

Equivalent command:

```sql
\connect company_db
```

Connect using another username:

```sql
\c company_db postgres
```

Specify connection parameters:

```sql
\c company_db postgres localhost 5432
```

**\conninfo — Display Connection Information**

Displays information about the current database connection.

```sql
\conninfo
```

The output can include the database, user, host, and port.

# 🗁 Schema and Table Commands

These commands help inspect schemas, tables, and other database objects.

**\dn — List Schemas**

```sql
\dn
```

Display additional information:

```sql
\dn+
```

**\dt — List Tables**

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

**\dv — List Views**

```sql
\dv
```

**\dm — List Materialized Views**

```sql
\dm
```

**\ds — List Sequences**

```sql
\ds
```

**\di — List Indexes**

```sql
\di
```

**\df — List Functions**

```sql
\df
```

Display additional function information:

```sql
\df+
```

**\dtS — List System Tables**

```sql
\dtS
```

This includes system catalog tables that match the command's selection criteria.

# 🗁 Object Inspection Commands

These commands provide structural information about database objects.

**\d — Describe an Object**

```sql
\d employees
```

Displays the structure of a table or other supported relation.

**\d+ — Describe with Additional Details**

```sql
\d+ employees
```

Provides additional information, such as storage details and descriptions where available.

**\dT — List Data Types**

```sql
\dT
```

Display additional information:

```sql
\dT+
```

**\dF — List Text Search Configurations**

```sql
\dF
```

**\dFp — List Text Search Parsers**

```sql
\dFp
```

These commands are useful when exploring PostgreSQL-specific objects and full-text search configuration.

# 🗁 User and Role Commands

These commands help inspect PostgreSQL roles.

**\du — List Roles**

```sql
\du
```

Display additional information:

```sql
\du+
```

The output can include role attributes such as:

* Superuser
* Create role
* Create database
* Login
* Replication
* Bypass row-level security

**\dg — List Database Roles**

```sql
\dg
```

This is an alternative command for listing roles.

# 🗁 Query Execution Commands

PSQL provides commands for executing and managing SQL statements.

**\g — Execute the Current Query Buffer**

```sql
SELECT * FROM employees
\g
```

The `\g` command sends the current query buffer to PostgreSQL for execution.

It can be used instead of a semicolon to execute a statement.

**\gset — Store Query Results in Variables**

```sql
SELECT current_database() AS db_name
\gset
```

The returned column value is stored in a PSQL variable named:

```text
db_name
```

You can display the variable:

```sql
\echo :db_name
```

**\gx — Execute Query with Expanded Output**

```sql
SELECT * FROM employees
\gx
```

This executes the current query using expanded output formatting.

**\watch — Execute a Query Repeatedly**

```sql
SELECT NOW()
\watch 2
```

This repeatedly executes the query every two seconds until interrupted.

Press `Ctrl + C` to stop the operation.

# 🗁 SQL File Commands

PSQL supports commands for executing SQL scripts.

**\i — Execute a SQL File**

```sql
\i setup.sql
```

Executes SQL statements from the specified file.

You can specify an absolute path:

```sql
\i /home/user/scripts/setup.sql
```

Windows example:

```sql
\i 'C:/Users/pc_user/scripts/setup.sql'
```

**\ir — Execute a Relative SQL File**

```sql
\ir setup.sql
```

Unlike `\i`, `\ir` resolves relative paths from the directory containing the currently executing script rather than the current working directory.

This is particularly useful for scripts that include other scripts.

# 🗁 Output and Display Commands

These commands control how PSQL displays query results.

**\x — Toggle Expanded Output**

```sql
\x
```

Expanded output displays each row as a vertical list of column values.

You can also specify an explicit mode:

```sql
\x on
```

```sql
\x off
```

**\pset — Configure Output Formatting**

Display the current output settings:

```sql
\pset
```

Set the output format:

```sql
\pset format aligned
```

Other available formats include:

```sql
\pset format unaligned
```

```sql
\pset format csv
```

**\t — Toggle Tuple-Only Output**

```sql
\t
```

This toggles the display of column headers and row-count footers.

Explicitly enable or disable it:

```sql
\t on
```

```sql
\t off
```

**\a — Toggle Aligned Output**

```sql
\a
```

Switches between aligned and unaligned output formatting.

**\H — Toggle HTML Output**

```sql
\H
```

Switches between HTML and non-HTML output formatting.

# 🗁 Query Timing Commands

**\timing — Display Query Execution Time**

Enable timing:

```sql
\timing on
```

Execute a query:

```sql
SELECT * FROM employees;
```

Example output:

```text
 id | name  | salary
----+-------+--------
  1 | Alice | 5000.00
  2 | Bob   | 6000.00

Time: 2.145 ms
```

Disable timing:

```sql
\timing off
```

This is useful for observing query execution duration during development and basic performance investigations.

# 🗁 Variable Management Commands

PSQL supports variables that can be used inside SQL statements and meta-commands.

**\set — Create or Update a Variable**

```sql
\set username 'Alice'
```

Display the variable:

```sql
\echo :username
```

**Use a Variable in SQL**

```sql
SELECT :'username' AS name;
```

The colon and quoted variable syntax safely quotes the value as an SQL literal.

**\unset — Remove a Variable**

```sql
\unset username
```

**\echo — Display Text or Variable Values**

```sql
\echo Hello PostgreSQL
```

Display a variable:

```sql
\echo :username
```

These features are useful for writing reusable PSQL scripts.

# 🗁 Transaction Commands

PSQL provides shortcuts for common transaction operations.

**\begin — Start a Transaction**

```sql
\begin
```

**\commit — Commit a Transaction**

```sql
\commit
```

**\rollback — Roll Back a Transaction**

```sql
\rollback
```

These commands send the corresponding transaction statements to PostgreSQL.

Equivalent SQL statements include:

```sql
BEGIN;
COMMIT;
ROLLBACK;
```

# 🗁 Help and Documentation Commands

**\? — Display PSQL Help**

```sql
\?
```

Displays available PSQL meta-commands and their descriptions.

**\h — Display SQL Command Help**

```sql
\h
```

Displays help for SQL commands.

Get help for a specific SQL command:

```sql
\h CREATE TABLE
```

Another example:

```sql
\h SELECT
```

These commands are useful when you need to discover syntax without leaving the terminal.

# 🗁 Shell and External Command Execution

PSQL can execute operating-system commands.

**\! — Execute a Shell Command**

Linux / macOS:

```sql
\! ls
```

Windows:

```sql
\! dir
```

This executes the command through the operating-system shell.

**\cd — Change the Working Directory**

```sql
\cd /home/user/scripts
```

Windows example:

```sql
\cd 'C:/Users/pc_user/scripts'
```

The working directory determines where PSQL resolves many relative file paths.

**\o — Redirect Query Output to a File**

```sql
\o query-results.txt

SELECT * FROM employees;

\o
```

The query output is written to the specified file instead of the terminal.

Calling `\o` without a filename restores normal terminal output.

# 🗁 Copy and Import Data

PSQL provides `\copy` for importing and exporting data through the client.

**Export Table Data**

```sql
\copy employees TO 'employees.csv' WITH (FORMAT CSV, HEADER);
```

**Import CSV Data**

```sql
\copy employees(name, email, salary)
FROM 'employees.csv'
WITH (FORMAT CSV, HEADER);
```

The file path is interpreted on the machine running the PSQL client.

This differs from SQL `COPY`, which reads or writes files from the PostgreSQL server's environment and requires appropriate server-side permissions.

# 🗁 Command-Line Options and Meta-Commands

It is important to distinguish PSQL command-line options from interactive meta-commands.

| Command | Type | Purpose |
| --- | --- | --- |
| `psql -U postgres` | CLI option | Specifies the database user |
| `psql -d company_db` | CLI option | Specifies the database |
| `psql -c "SELECT 1"` | CLI option | Executes SQL directly |
| `\l` | Meta-command | Lists databases |
| `\dt` | Meta-command | Lists tables |
| `\d employees` | Meta-command | Describes an object |
| `\q` | Meta-command | Exits PSQL |

Command-line options are supplied when launching PSQL from the operating-system terminal. Meta-commands are normally entered after opening an interactive PSQL session.

# 🗁 Commonly Used Meta-Commands Reference

| Command | Purpose |
| --- | --- |
| `\l` | List databases |
| `\c` | Connect to another database |
| `\conninfo` | Show connection information |
| `\dn` | List schemas |
| `\dt` | List tables |
| `\dv` | List views |
| `\dm` | List materialized views |
| `\ds` | List sequences |
| `\di` | List indexes |
| `\df` | List functions |
| `\du` | List roles |
| `\d` | Describe database objects |
| `\i` | Execute a SQL file |
| `\ir` | Execute a relative SQL file |
| `\g` | Execute the current query |
| `\gx` | Execute with expanded output |
| `\watch` | Repeatedly execute a query |
| `\timing` | Toggle query timing |
| `\x` | Toggle expanded output |
| `\pset` | Configure output formatting |
| `\set` | Set a PSQL variable |
| `\unset` | Remove a PSQL variable |
| `\echo` | Display text or variable values |
| `\copy` | Import or export client-side data |
| `\o` | Redirect query output |
| `\!` | Execute a shell command |
| `\cd` | Change working directory |
| `\?` | Display PSQL command help |
| `\h` | Display SQL command help |
| `\q` | Exit PSQL |

# 🗁 Practical Exercises

**Exercise: Explore Database Objects**

Connect to your PostgreSQL server and execute:

```sql
\l
\c postgres
\conninfo
\dn
\dt
\du
```

Observe the output of each command.

**Exercise: Create a Practice Database**

```sql
CREATE DATABASE meta_lab;
```

Connect to it:

```sql
\c meta_lab
```

Create a table:

```sql
CREATE TABLE products (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(10, 2)
);
```

Insert sample records:

```sql
INSERT INTO products (name, price)
VALUES
    ('Keyboard', 45.50),
    ('Mouse', 20.00),
    ('Monitor', 250.00);
```

Inspect the table:

```sql
\dt
\d products
```

**Exercise: Practice Output Formatting**

```sql
\timing on

SELECT * FROM products;

\x on

SELECT * FROM products;

\x off
```

Compare the different output formats.

**Exercise: Practice PSQL Variables**

```sql
\set product_name 'Keyboard'

SELECT :'product_name' AS selected_product;

\echo :product_name
```

Remove the variable:

```sql
\unset product_name
```

**Exercise: Export and Import Data**

Export:

```sql
\copy products TO 'products.csv' WITH (FORMAT CSV, HEADER);
```

Import into another table:

```sql
CREATE TABLE products_backup (
    id INTEGER,
    name VARCHAR(100),
    price NUMERIC(10, 2)
);
```

```sql
\copy products_backup FROM 'products.csv' WITH (FORMAT CSV, HEADER);
```

Verify:

```sql
SELECT * FROM products_backup;
```

# 🗁 Knowledge Check

* What are PSQL meta-commands?
* How are meta-commands different from SQL statements?
* What does `\l` do?
* How do you switch databases?
* Which command lists schemas?
* What is the difference between `\d` and `\d+`?
* What is the purpose of `\g`?
* How does `\watch` work?
* What is the difference between `\i` and `\ir`?
* How can you redirect query output to a file?
* What is the purpose of `\set` and `\unset`?
* What is the difference between `COPY` and `\copy`?
* How can you execute an operating-system command from PSQL?

# 🗁 Key Takeaways

* PSQL meta-commands begin with a backslash.
* Meta-commands are interpreted by the PSQL client.
* `\l`, `\dt`, `\dn`, and `\du` help inspect database objects.
* `\d` describes database objects.
* `\i` and `\ir` execute SQL files.
* `\g` executes the current query buffer.
* `\timing` displays query execution duration.
* `\pset` controls query output formatting.
* `\set` and `\unset` manage PSQL variables.
* `\copy` imports and exports data through the client.
* `\?` and `\h` provide built-in help.

# 🗁 Further Reading

* [PSQL Documentation](https://www.postgresql.org/docs/current/app-psql.html)
* [PSQL Meta-Commands Reference](https://www.postgresql.org/docs/current/app-psql.html#APP-PSQL-META-COMMANDS)
* [PSQL Variables](https://www.postgresql.org/docs/current/app-psql.html#APP-PSQL-INTERPOLATION)
* [PostgreSQL COPY](https://www.postgresql.org/docs/current/sql-copy.html)

# SQL

SQL (Structured Query Language) is the standard language used to communicate with relational database management systems (RDBMS). It allows developers to define database structures, insert records, retrieve information, update existing data, and manage relational data efficiently.

This section provides practical SQL examples and reusable query patterns for everyday database development.

# 🗁 What Is SQL?

SQL is a declarative language. You describe the data you want or the operation you need, and the database engine determines how to execute the request.

SQL is commonly used with relational database systems such as:

* PostgreSQL
* MySQL
* Microsoft SQL Server
* SQLite
* Oracle Database
* MariaDB

Although these systems share standard SQL syntax, they also provide database-specific features and syntax extensions.

# 🗁 What Can SQL Do?

SQL supports several major database operations:

| Operation | Purpose | Common Commands |
|---|---|---|
| Data Querying | Retrieve records | `SELECT` |
| Data Insertion | Add records | `INSERT` |
| Data Modification | Update records | `UPDATE` |
| Data Removal | Delete records | `DELETE` |
| Structure Definition | Create and modify database objects | `CREATE`, `ALTER`, `DROP` |
| Access Control | Manage database permissions | `GRANT`, `REVOKE` |
| Transaction Management | Control database transactions | `COMMIT`, `ROLLBACK` |

# 🗁 SQL Command Categories

SQL commands are commonly grouped into several categories.

# 🗁 Data Query Language (DQL)

DQL retrieves data from database tables.

```sql
SELECT id, name, email
FROM users;
```

# 🗁 Data Definition Language (DDL)

DDL defines and modifies database structures.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(255)
);
```

Common DDL commands:

* `CREATE`
* `ALTER`
* `DROP`
* `TRUNCATE`

# 🗁 Data Manipulation Language (DML)

DML inserts, updates, and deletes table records.

```sql
INSERT INTO users (id, name, email)
VALUES (1, 'Muhammad', 'muhammad@example.com');
```

Common DML commands:

* `INSERT`
* `UPDATE`
* `DELETE`

# 🗁 Data Control Language (DCL)

DCL manages database access permissions.

```sql
GRANT SELECT ON users TO reporting_user;
```

Common DCL commands:

* `GRANT`
* `REVOKE`

Exact permission syntax varies between database systems.

# 🗁 Transaction Control Language (TCL)

TCL controls database transactions.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

Common transaction commands:

* `BEGIN`
* `COMMIT`
* `ROLLBACK`
* `SAVEPOINT`

# 🗁 Relational Database Concepts

Understanding relational database concepts makes SQL easier to learn and use.

**Database**

A database is an organized collection of data.

**Table**

A table stores related records in rows and columns.

**Row**

A row represents one record in a table.

**Column**

A column represents an attribute of the stored data.

**Primary Key**

A primary key uniquely identifies each row in a table.

**Foreign Key**

A foreign key establishes a relationship between tables by referencing a key in another table.

**Constraint**

A constraint enforces rules on database data.

Common constraints include:

* `PRIMARY KEY`
* `FOREIGN KEY`
* `UNIQUE`
* `NOT NULL`
* `CHECK`
* `DEFAULT`

# 🗁 Example Database Structure

The following example uses a simple employee management database.

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : contains
    EMPLOYEES ||--o{ ORDERS : places

    DEPARTMENTS {
        int id PK
        varchar name
    }

    EMPLOYEES {
        int id PK
        varchar name
        varchar email
        int department_id FK
    }

    ORDERS {
        int id PK
        int employee_id FK
        decimal total
        date order_date
    }
```

The relationships demonstrate:

* One department can contain multiple employees.
* Each employee belongs to a department in this example.
* One employee can place multiple orders.

# 🗁 Sample Database

The following sample tables will be used throughout this section.

**Departments**

```sql
CREATE TABLE departments (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

**Employees**

```sql
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    salary DECIMAL(10, 2),
    department_id INTEGER,
    hire_date DATE,
    FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

**Sample records**

```sql
INSERT INTO departments (id, name)
VALUES
    (1, 'IT'),
    (2, 'HR'),
    (3, 'Finance');

INSERT INTO employees (
    id,
    name,
    email,
    salary,
    department_id,
    hire_date
)
VALUES
    (
        1,
        'Muhammad',
        'muhammad@example.com',
        50000.00,
        1,
        '2024-01-15'
    ),
    (
        2,
        'Ali',
        'ali@example.com',
        40000.00,
        2,
        '2023-06-10'
    ),
    (
        3,
        'Hasan',
        'hasan@example.com',
        45000.00,
        1,
        '2022-09-20'
    );
```

# 🗁 SQL Query Execution Overview

A database engine processes a query through several internal stages. The exact implementation depends on the database system.

```mermaid
flowchart TD
    A[SQL Query] --> B[Parsing]
    B --> C[Validation and Analysis]
    C --> D[Query Optimization]
    D --> E[Execution Plan]
    E --> F[Query Execution]
    F --> G[Result Set]
```

The optimizer chooses an execution strategy based on factors such as available indexes, table statistics, query structure, and estimated execution costs.

# 🗁 SQL Learning Roadmap

Follow the files in the exact sequence below.

| File | Topic | Coverage |
|---|---|---|
| `01-select.md` | SELECT | Retrieve data, filtering, sorting, limiting, and aliases |
| `02-insert.md` | INSERT | Insert records, multiple rows, and insert from queries |
| `03-update.md` | UPDATE | Modify records, conditions, and safe update practices |
| `04-delete.md` | DELETE | Remove records, conditional deletion, and safe deletion |
| `05-joins.md` | JOINs | INNER, LEFT, RIGHT, FULL, CROSS, and self joins |
| `06-aggregation.md` | Aggregation | Aggregate functions, GROUP BY, and HAVING |
| `07-subqueries.md` | Subqueries | Nested queries, correlated queries, and EXISTS |
| `08-cte.md` | Common Table Expressions | CTEs, multiple CTEs, and recursive CTEs |
| `09-window-functions.md` | Window Functions | Ranking, partitioning, analytical calculations, and frames |
| `10-common-tasks.md` | Common Tasks | Practical SQL queries and reusable patterns |

# 🗁 Recommended Learning Order

```mermaid
flowchart TD
    A[SQL Fundamentals] --> B[SELECT]
    B --> C[INSERT]
    C --> D[UPDATE]
    D --> E[DELETE]
    E --> F[JOINs]
    F --> G[Aggregation]
    G --> H[Subqueries]
    H --> I[CTEs]
    I --> J[Window Functions]
    J --> K[Common Tasks]
```

# 🗁 SQL Best Practices

* Use meaningful table and column names.
* Define primary keys for tables.
* Use foreign keys to enforce relationships.
* Choose appropriate data types.
* Apply `NOT NULL`, `UNIQUE`, and `CHECK` constraints where appropriate.
* Avoid retrieving unnecessary columns with `SELECT *` in production queries.
* Always use appropriate conditions when updating or deleting records.
* Use parameterized queries instead of string concatenation for application input.
* Use transactions for related database operations.
* Create indexes for frequently queried columns when justified by query patterns.
* Review query execution plans when optimizing performance.
* Avoid storing sensitive information in plain text.
* Use database migrations to manage schema changes.
* Test queries against representative data before production use.
* Understand the SQL dialect supported by your database system.

# 🗁 SQL Security

SQL injection occurs when untrusted input is incorporated into SQL statements as executable query text.

Avoid unsafe query construction:

```javascript
const query =
    `SELECT * FROM users WHERE email = '${email}'`;
```

Use parameterized queries instead:

```javascript
const query =
    "SELECT * FROM users WHERE email = ?";

db.execute(query, [email]);
```

The placeholder syntax depends on the database driver. PostgreSQL drivers commonly use `$1`, `$2`, and subsequent positional parameters.

Parameterized queries separate SQL instructions from user-supplied values.

# 🗁 Database Compatibility

SQL syntax and behavior can differ across database systems.

| Feature | PostgreSQL | MySQL | SQLite | SQL Server |
|---|---|---|---|---|
| Limit rows | `LIMIT` | `LIMIT` | `LIMIT` | `TOP` or `OFFSET/FETCH` |
| Auto-generated integer key | `IDENTITY` or identity column | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` | `IDENTITY` |
| String concatenation | `\|\|` or `CONCAT()` | `CONCAT()` | `\|\|` | `+` or `CONCAT()` |
| Current date | `CURRENT_DATE` | `CURRENT_DATE` | `CURRENT_DATE` | `CAST(GETDATE() AS DATE)` |
| Current timestamp | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP` |

This table provides common examples, not a complete compatibility specification. Check the documentation for the target database before using database-specific features.

# 🗁 Official Documentation

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MySQL Documentation](https://dev.mysql.com/doc/)
* [Microsoft SQL Server Documentation](https://learn.microsoft.com/en-us/sql/)
* [SQLite Documentation](https://www.sqlite.org/docs.html)
* [MariaDB Documentation](https://mariadb.com/kb/en/)
* [Oracle Database Documentation](https://docs.oracle.com/en/database/)

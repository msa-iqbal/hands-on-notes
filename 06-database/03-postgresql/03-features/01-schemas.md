# PostgreSQL Schemas

A **schema** in PostgreSQL is a logical namespace inside a database that organizes database objects such as tables, views, indexes, sequences, functions, and types.

Schemas help organize large databases, separate application modules, control object names, and manage permissions.

A PostgreSQL database can contain multiple schemas, and each schema can contain multiple database objects.

# 🗁 What Is a Schema?

Think of a PostgreSQL database as a container and schemas as folders inside that container.

Each schema organizes related database objects.

For example, an application might organize its database like this:

```text
company_db
│
├── public
│   ├── employees
│   └── departments
│
├── sales
│   ├── orders
│   ├── customers
│   └── invoices
│
├── inventory
│   ├── products
│   ├── warehouses
│   └── stock_movements
│
└── accounting
    ├── transactions
    └── financial_reports
```

Here:

* `company_db` is the database.
* `public`, `sales`, `inventory`, and `accounting` are schemas.
* The objects inside each schema belong to that schema.

Schemas provide logical organization without requiring separate databases.

# 🗁 Database vs Schema vs Table

These three concepts have different responsibilities.

| Concept | Purpose | Example |
| --- | --- | --- |
| Database | Contains schemas and database objects | `company_db` |
| Schema | Organizes and namespaces objects | `sales` |
| Table | Stores structured records | `orders` |

A table belongs to a schema, and a schema belongs to a database.

PostgreSQL connections operate within one database at a time. Schemas provide namespaces inside that database.

# 🗁 The Default Public Schema

PostgreSQL creates a schema named `public` when a database is initialized using the standard default database setup.

For example:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);
```

If no schema is specified, PostgreSQL resolves the table name using the current `search_path`.

In a standard configuration, the `public` schema is commonly included in this path.

You can explicitly create a table inside `public`:

```sql
CREATE TABLE public.employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

The `public.employees` notation means the `employees` table inside the `public` schema.

**Important:** The `public` schema is not inherently required for PostgreSQL applications. You can create and use your own schemas instead.

# 🗁 Create a Schema

Use `CREATE SCHEMA` to create a new schema.

```sql
CREATE SCHEMA sales;
```

Create another schema:

```sql
CREATE SCHEMA inventory;
```

Create a schema with a specific owner:

```sql
CREATE SCHEMA accounting
AUTHORIZATION postgres;
```

The owner is the database role that owns the schema.

To avoid an error when a schema already exists:

```sql
CREATE SCHEMA IF NOT EXISTS sales;
```

The `IF NOT EXISTS` clause prevents an error if the schema already exists. It does not change the existing schema's owner or configuration.

# 🗁 List Existing Schemas

You can inspect schemas using PSQL or SQL.

**Using PSQL:**

```sql
\dn
```

Display additional information:

```sql
\dn+
```

**Using SQL:**

```sql
SELECT
    schema_name
FROM information_schema.schemata
ORDER BY schema_name;
```

Inspect schema ownership:

```sql
SELECT
    nspname AS schema_name,
    pg_get_userbyid(nspowner) AS schema_owner
FROM pg_namespace
ORDER BY nspname;
```

`pg_namespace` is a PostgreSQL system catalog that stores schema metadata.

# 🗁 Create Tables Inside Schemas

You can create tables inside a particular schema by qualifying the table name.

```sql
CREATE TABLE sales.customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);
```

Create an orders table:

```sql
CREATE TABLE sales.orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES sales.customers(id)
);
```

Create an inventory table:

```sql
CREATE TABLE inventory.products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);
```

The schema-qualified names make object ownership explicit.

# 🗁 Schema-Qualified Names

A schema-qualified name identifies an object using its schema and object name.

Syntax:

```sql
schema_name.object_name
```

Examples:

```sql
SELECT * FROM sales.customers;

SELECT * FROM sales.orders;

SELECT * FROM inventory.products;
```

You can also use qualified names in other SQL statements.

**Insert:**

```sql
INSERT INTO sales.customers (name, email)
VALUES ('Alice', 'alice@example.com');
```

**Update:**

```sql
UPDATE sales.customers
SET name = 'Alice Smith'
WHERE id = 1;
```

**Delete:**

```sql
DELETE FROM sales.customers
WHERE id = 1;
```

Schema qualification makes SQL statements easier to understand and avoids ambiguity when multiple schemas contain objects with the same name.

# 🗁 The Search Path

The `search_path` is a PostgreSQL configuration setting that determines the order in which schemas are searched when resolving unqualified object names.

Inspect the current search path:

```sql
SHOW search_path;
```

A common default is:

```text
"$user", public
```

This means PostgreSQL searches for a schema matching the current user name first, followed by `public`, subject to schema existence and access rules.

Set the search path for the current session:

```sql
SET search_path TO sales, public;
```

Now an unqualified query such as:

```sql
SELECT * FROM customers;
```

can resolve to:

```sql
sales.customers
```

If the object does not exist in `sales`, PostgreSQL continues searching the remaining schemas in the path.

You can also set the path for a single transaction:

```sql
BEGIN;

SET LOCAL search_path TO inventory, public;

SELECT * FROM products;

COMMIT;
```

`SET LOCAL` applies only until the current transaction ends.

**Important considerations:**

* The first schema in the path is also the default target for unqualified object creation.
* Schemas must exist and be accessible for their objects to be used.
* Objects in different schemas can have identical names.
* Explicit schema qualification reduces ambiguity and improves predictability.

# 🗁 Change the Search Path for a Role

You can configure a default search path for a database role.

```sql
ALTER ROLE app_user
SET search_path TO sales, public;
```

This setting applies to new sessions created by that role.

To configure a role for a particular database:

```sql
ALTER ROLE app_user
IN DATABASE company_db
SET search_path TO sales, public;
```

Inspect role-specific settings:

```sql
SELECT
    rolname,
    rolconfig
FROM pg_roles
WHERE rolname = 'app_user';
```

Existing sessions do not automatically adopt role settings changed after those sessions were established.

# 🗁 Change the Owner of a Schema

Use `ALTER SCHEMA` to change schema ownership.

```sql
ALTER SCHEMA sales
OWNER TO app_user;
```

The new owner must be an eligible role, and the operation requires appropriate privileges.

Changing a schema's owner does not automatically change the ownership of every object inside it.

# 🗁 Rename a Schema

Use `ALTER SCHEMA ... RENAME TO`.

```sql
ALTER SCHEMA sales
RENAME TO sales_management;
```

After renaming, update references in application code and database scripts that use the previous schema name.

# 🗁 Move Objects Between Schemas

Use `ALTER TABLE ... SET SCHEMA` to move a table.

```sql
ALTER TABLE public.employees
SET SCHEMA hr;
```

Move a view:

```sql
ALTER VIEW public.employee_summary
SET SCHEMA hr;
```

Move a sequence:

```sql
ALTER SEQUENCE public.employee_id_seq
SET SCHEMA hr;
```

Moving an object changes its schema namespace. It does not simply create a copy.

When moving objects, consider dependencies, permissions, application references, and migration requirements.

# 🗁 Drop a Schema

Use `DROP SCHEMA` to remove a schema.

```sql
DROP SCHEMA inventory;
```

This succeeds only when the schema is empty.

Use `CASCADE` to remove the schema and its contained objects:

```sql
DROP SCHEMA inventory CASCADE;
```

Use `IF EXISTS` to avoid an error when the schema does not exist:

```sql
DROP SCHEMA IF EXISTS inventory;
```

**Important:** `CASCADE` can remove dependent objects beyond the objects directly contained in the schema. Review dependencies before using it.

# 🗁 Schema Permissions

PostgreSQL uses privileges to control access to schemas.

The most important schema privileges are:

| Privilege | Purpose |
| --- | --- |
| `USAGE` | Allows access to objects in the schema, subject to the object's own privileges |
| `CREATE` | Allows creation of objects inside the schema |

Grant schema access:

```sql
GRANT USAGE ON SCHEMA sales
TO app_user;
```

Allow object creation:

```sql
GRANT CREATE ON SCHEMA sales
TO app_user;
```

Grant both privileges:

```sql
GRANT USAGE, CREATE ON SCHEMA sales
TO app_user;
```

Remove schema creation permission:

```sql
REVOKE CREATE ON SCHEMA sales
FROM app_user;
```

**Important:** Schema privileges alone do not grant access to tables, views, sequences, or functions. Object-level privileges must also be granted as needed.

For example:

```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA sales
TO app_user;
```

Grant usage on sequences:

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA sales
TO app_user;
```

These statements affect existing objects. Default privileges can be configured separately for future objects.

# 🗁 Default Privileges in a Schema

Default privileges determine permissions granted automatically to objects created in the future by a particular role.

For example:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE postgres
IN SCHEMA sales
GRANT SELECT, INSERT, UPDATE
ON TABLES TO app_user;
```

Grant future sequence privileges:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE postgres
IN SCHEMA sales
GRANT USAGE, SELECT
ON SEQUENCES TO app_user;
```

**Important:** Default privileges apply to objects subsequently created by the specified role. They do not automatically apply to objects created by every role or modify existing objects.

# 🗁 Schema Isolation and Security

Schemas can help separate application components and control database access.

For example:

```text
company_db
│
├── app
│   ├── users
│   ├── profiles
│   └── sessions
│
├── sales
│   ├── customers
│   └── orders
│
└── reporting
    ├── monthly_sales
    └── revenue_summary
```

Possible access strategy:

| Role | Schema | Access |
| --- | --- | --- |
| `app_user` | `app` | Read and write |
| `sales_user` | `sales` | Read and write |
| `report_user` | `reporting` | Read only |

This approach provides logical separation and helps implement least-privilege access.

However, schemas are not independent security boundaries by themselves. Proper access control requires schema privileges, object privileges, role management, and careful `search_path` configuration.

Avoid placing untrusted schemas before trusted schemas in a search path. A user with `CREATE` privileges in an earlier schema could create objects that interfere with unqualified name resolution.

For security-sensitive operations, explicitly qualify object names whenever practical.

# 🗁 When Should You Use Multiple Schemas?

Multiple schemas are useful when:

* An application contains several logical modules.
* Different teams manage different database objects.
* You need to separate application and reporting objects.
* You want to organize database objects by business domain.
* You need different access privileges for different groups.
* You want to avoid naming conflicts between objects.

For example, an e-commerce application could use:

```text
ecommerce_db
│
├── auth
│   ├── users
│   ├── roles
│   └── sessions
│
├── catalog
│   ├── products
│   └── categories
│
├── orders
│   ├── orders
│   └── order_items
│
├── payments
│   ├── transactions
│   └── payment_methods
│
└── reporting
    ├── sales_summary
    └── revenue_summary
```

This structure makes database organization easier as the application grows.

# 🗁 Practical Example: Organizing an Application Database

Create a database:

```sql
CREATE DATABASE company_db;
```

Connect to it:

```sql
\c company_db
```

Create schemas:

```sql
CREATE SCHEMA hr;

CREATE SCHEMA finance;

CREATE SCHEMA reporting;
```

Create an employee table:

```sql
CREATE TABLE hr.employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2) NOT NULL
);
```

Create a financial transaction table:

```sql
CREATE TABLE finance.transactions (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_id BIGINT NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    transaction_date DATE NOT NULL DEFAULT CURRENT_DATE
);
```

Insert sample records:

```sql
INSERT INTO hr.employees (name, department, salary)
VALUES
    ('Alice', 'Engineering', 7000),
    ('Bob', 'Marketing', 5500),
    ('Charlie', 'Finance', 6000);
```

Query employees:

```sql
SELECT *
FROM hr.employees;
```

Inspect schemas:

```sql
\dn
```

Inspect tables:

```sql
\dt hr.*
```

Configure the search path:

```sql
SET search_path TO hr, public;
```

Now this query can omit the schema name:

```sql
SELECT *
FROM employees;
```

The database now has separate schemas for human resources, finance, and reporting.

# 🗁 Practical Exercises

**Exercise: Create and Inspect Schemas**

* Create a database named `learning_db`.
* Connect to the database.
* Create `students`, `courses`, and `results` schemas.
* List all schemas using PSQL.
* Inspect schema ownership using `pg_namespace`.

**Exercise: Organize Database Objects**

* Create a `students` table inside the `students` schema.
* Create a `courses` table inside the `courses` schema.
* Create a `results` table inside the `results` schema.
* Insert sample records.
* Query each table using schema-qualified names.

**Exercise: Work with Search Paths**

* Display the current search path.
* Change the search path to `students, public`.
* Query the `students` table without specifying its schema.
* Use `SET LOCAL` inside a transaction.
* Verify that the session search path returns to its previous value after the transaction ends.

**Exercise: Manage Schema Permissions**

* Create a role named `student_app`.
* Grant `USAGE` on the `students` schema.
* Grant `SELECT` on the existing students table.
* Verify that the role can read the table.
* Revoke the table privilege and test access again.

**Exercise: Schema Maintenance**

* Rename the `results` schema to `examination`.
* Move a table between schemas.
* Inspect the updated object names.
* Drop an empty test schema.
* Experiment with `CASCADE` inside a disposable test database.

# 🗁 Knowledge Check

* What is a PostgreSQL schema?
* What is the difference between a database and a schema?
* What is the purpose of the `public` schema?
* How do you create a schema?
* How do you list existing schemas in PSQL?
* What is a schema-qualified name?
* What is the purpose of `search_path`?
* What is the difference between `SET` and `SET LOCAL`?
* How do you change the owner of a schema?
* How do you move a table into another schema?
* What is the difference between `USAGE` and `CREATE` schema privileges?
* Do schema privileges automatically grant table access?
* What are default privileges?
* Why can an unsafe `search_path` configuration create security problems?

# 🗁 Key Takeaways

* A schema is a logical namespace inside a PostgreSQL database.
* Schemas organize tables, views, indexes, functions, sequences, and other database objects.
* `public` is a commonly available default schema, but applications can use custom schemas.
* Schema-qualified names explicitly identify database objects.
* `search_path` controls how PostgreSQL resolves unqualified object names.
* `CREATE SCHEMA` creates a schema.
* `ALTER SCHEMA` changes schema ownership or its name.
* `ALTER TABLE ... SET SCHEMA` moves a table between schemas.
* `DROP SCHEMA` removes a schema.
* `USAGE` and `CREATE` control access to a schema, while object privileges control access to individual objects.
* Default privileges configure permissions for future objects.
* Proper schema organization improves maintainability, access control, and application architecture.

# 🗁 Further Reading

* [PostgreSQL Schemas Documentation](https://www.postgresql.org/docs/current/ddl-schemas.html)
* [PostgreSQL CREATE SCHEMA](https://www.postgresql.org/docs/current/sql-createschema.html)
* [PostgreSQL ALTER SCHEMA](https://www.postgresql.org/docs/current/sql-alterschema.html)
* [PostgreSQL DROP SCHEMA](https://www.postgresql.org/docs/current/sql-dropschema.html)
* [PostgreSQL Schema Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
* [PostgreSQL Search Path Configuration](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-SEARCH-PATH)

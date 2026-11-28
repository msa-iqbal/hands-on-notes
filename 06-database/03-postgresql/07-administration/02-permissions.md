# PostgreSQL Permissions

PostgreSQL permissions control what database users and roles can access and which operations they can perform.

Roles define database identities, while privileges determine what those identities are allowed to do.

PostgreSQL provides a flexible privilege system for controlling access to:

* Databases
* Schemas
* Tables and views
* Columns
* Sequences
* Functions and procedures
* Types
* Large objects
* Other database objects

Understanding privileges is essential for implementing database security and enforcing the principle of least privilege.

# 🗁 Authentication vs Authorization

Authentication and authorization are two different security concepts.

**Authentication**

Determines whether a user can establish a database connection.

Examples:

* Password authentication
* SCRAM-SHA-256 authentication
* Certificate authentication
* Operating-system-based authentication

Authentication is primarily configured through `pg_hba.conf` and the PostgreSQL connection process.

**Authorization**

Determines what an authenticated role can do.

Examples:

* Connect to a database.
* Access a schema.
* Read a table.
* Insert records.
* Execute a function.
* Create database objects.

Authorization is primarily controlled through PostgreSQL privileges and ownership.

A successful database connection does not automatically grant permission to read or modify data.

# 🗁 Understanding PostgreSQL Privileges

PostgreSQL uses privileges to control access to database objects.

Common privileges include:

| Privilege | Purpose |
| --- | --- |
| `SELECT` | Read data |
| `INSERT` | Insert rows |
| `UPDATE` | Modify existing rows |
| `DELETE` | Delete rows |
| `TRUNCATE` | Remove all rows from a table |
| `REFERENCES` | Create foreign keys referencing a table |
| `TRIGGER` | Create triggers on a table |
| `CREATE` | Create objects in a schema or database |
| `CONNECT` | Connect to a database |
| `TEMPORARY` | Create temporary tables in a database |
| `USAGE` | Use certain database objects, such as schemas and sequences |
| `EXECUTE` | Execute functions and procedures |

The available privileges depend on the object type.

# 🗁 GRANT

GRANT assigns privileges to a role.

Basic syntax:

```sql
GRANT privilege_name
ON object_name
TO role_name;
```

Example:

```sql
GRANT SELECT
ON employees
TO reporting_user;
```

The reporting user can now read the employees table, subject to other applicable security rules.

Grant multiple privileges:

```sql
GRANT SELECT, INSERT, UPDATE
ON employees
TO app_user;
```

Grant privileges to multiple roles:

```sql
GRANT SELECT
ON employees
TO reporting_user, analyst;
```

# 🗁 REVOKE

REVOKE removes previously granted privileges.

Basic syntax:

```sql
REVOKE privilege_name
ON object_name
FROM role_name;
```

Example:

```sql
REVOKE INSERT
ON employees
FROM app_user;
```

Remove multiple privileges:

```sql
REVOKE INSERT, UPDATE, DELETE
ON employees
FROM app_user;
```

Remove all table privileges granted to a role:

```sql
REVOKE ALL PRIVILEGES
ON employees
FROM app_user;
```

REVOKE removes the specified grant. It does not necessarily remove privileges that the role receives through another membership, another grant, or ownership.

# 🗁 Database Privileges

Database privileges control access to the database itself.

Important database privileges:

* `CONNECT`: Allows connecting to the database.
* `CREATE`: Allows creating schemas in the database.
* `TEMPORARY`: Allows creating temporary tables.

Grant database connection access:

```sql
GRANT CONNECT
ON DATABASE company_db
TO app_user;
```

Allow schema creation:

```sql
GRANT CREATE
ON DATABASE company_db
TO developer;
```

Allow temporary tables:

```sql
GRANT TEMPORARY
ON DATABASE company_db
TO app_user;
```

Grant multiple database privileges:

```sql
GRANT CONNECT, TEMPORARY
ON DATABASE company_db
TO app_user;
```

Remove database privileges:

```sql
REVOKE CREATE
ON DATABASE company_db
FROM developer;
```

A role generally needs CONNECT permission, an applicable authentication rule, and a valid login identity to establish a connection.

# 🗁 Schema Privileges

A schema is a namespace that contains database objects.

The most important schema privileges are:

* `USAGE`: Allows access to objects in the schema, subject to privileges on those objects.
* `CREATE`: Allows creating objects in the schema.

Grant schema access:

```sql
GRANT USAGE
ON SCHEMA public
TO app_user;
```

Allow creating objects:

```sql
GRANT CREATE
ON SCHEMA public
TO developer;
```

Grant both:

```sql
GRANT USAGE, CREATE
ON SCHEMA app
TO developer;
```

Remove schema creation permission:

```sql
REVOKE CREATE
ON SCHEMA public
FROM app_user;
```

Having USAGE on a schema does not automatically grant SELECT or other privileges on its tables.

Likewise, having SELECT on a table does not automatically provide USAGE on its containing schema.

# 🗁 Table Privileges

Table privileges control which operations a role can perform on a table.

Grant read access:

```sql
GRANT SELECT
ON TABLE employees
TO reporting_user;
```

Grant insert access:

```sql
GRANT INSERT
ON TABLE employees
TO app_user;
```

Grant update access:

```sql
GRANT UPDATE
ON TABLE employees
TO app_user;
```

Grant delete access:

```sql
GRANT DELETE
ON TABLE employees
TO app_user;
```

Grant multiple privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE employees
TO app_user;
```

Grant all applicable table privileges:

```sql
GRANT ALL PRIVILEGES
ON TABLE employees
TO database_admin;
```

`ALL PRIVILEGES` means all privileges applicable to that object type. It does not make the recipient a superuser or automatically grant ownership.

# 🗁 Column-Level Privileges

PostgreSQL supports privileges on individual table columns.

This is useful when a role needs access to only specific fields.

Grant SELECT on selected columns:

```sql
GRANT SELECT (id, name, email)
ON employees
TO reporting_user;
```

The role can read the permitted columns but cannot automatically read other columns.

Grant UPDATE on selected columns:

```sql
GRANT UPDATE (name, email)
ON employees
TO app_user;
```

The role can update the specified columns.

Revoke column privileges:

```sql
REVOKE UPDATE (email)
ON employees
FROM app_user;
```

Column-level privileges are useful for limiting exposure of sensitive fields.

However, table-level privileges and other access paths must also be considered.

# 🗁 Sequence Privileges

Sequences generate values, commonly for auto-incrementing identifiers.

PostgreSQL provides three sequence privileges:

| Privilege | Purpose |
| --- | --- |
| `USAGE` | Allows operations such as `nextval` and `currval` |
| `SELECT` | Allows reading sequence values |
| `UPDATE` | Allows operations such as `nextval` and `setval` |

Grant sequence access:

```sql
GRANT USAGE
ON SEQUENCE employees_id_seq
TO app_user;
```

Grant multiple privileges:

```sql
GRANT USAGE, SELECT
ON SEQUENCE employees_id_seq
TO app_user;
```

Grant all sequence privileges:

```sql
GRANT ALL PRIVILEGES
ON SEQUENCE employees_id_seq
TO app_user;
```

A role may have INSERT permission on a table but still lack the sequence privilege needed to generate a default identifier.

This is a common source of permission errors.

# 🗁 Function and Procedure Privileges

Functions and procedures have their own EXECUTE privilege.

Grant permission to execute a function:

```sql
GRANT EXECUTE
ON FUNCTION calculate_salary(INTEGER)
TO app_user;
```

The function signature identifies the function and its argument types.

Grant permission to execute a procedure:

```sql
GRANT EXECUTE
ON PROCEDURE process_payroll(INTEGER)
TO app_user;
```

Revoke execution permission:

```sql
REVOKE EXECUTE
ON FUNCTION calculate_salary(INTEGER)
FROM app_user;
```

Functions and procedures are different PostgreSQL object types. Use the appropriate object keyword when granting privileges.

# 🗁 Type Privileges

PostgreSQL supports USAGE privileges on types and domains.

Example:

```sql
GRANT USAGE
ON TYPE employment_status
TO app_user;
```

This allows the role to use the type in contexts where the privilege is required.

# 🗁 Large Object Privileges

PostgreSQL large objects have their own access privileges.

The available privileges include:

* `SELECT`: Read a large object.
* `UPDATE`: Modify a large object.

Example:

```sql
GRANT SELECT, UPDATE
ON LARGE OBJECT 12345
TO app_user;
```

Large object permissions are separate from ordinary table privileges.

# 🗁 Privileges on Existing Tables

Granting privileges on one table does not automatically grant them on every table in a schema.

You can grant privileges on all currently existing tables in a schema:

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO reporting_user;
```

Grant multiple privileges:

```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA app
TO app_user;
```

This applies to existing tables and other applicable table-like relations, such as views and foreign tables.

It does not automatically grant privileges on future objects.

# 🗁 Default Privileges

PostgreSQL supports ALTER DEFAULT PRIVILEGES to configure privileges for objects created in the future.

Example:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT
ON TABLES
TO reporting_user;
```

Grant multiple privileges for future tables:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA app
GRANT SELECT, INSERT, UPDATE
ON TABLES
TO app_user;
```

Configure future sequence privileges:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA app
GRANT USAGE, SELECT
ON SEQUENCES
TO app_user;
```

Configure future function privileges:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA app
GRANT EXECUTE
ON FUNCTIONS
TO app_user;
```

Important considerations:

* Default privileges apply only to future objects.
* They do not modify existing objects.
* They are associated with the role that creates the objects.
* They can be configured for a particular schema.
* A role's membership does not automatically cause another role's default privileges to apply when creating objects.

To configure privileges for objects created by a specific owner:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA app
GRANT SELECT
ON TABLES
TO reporting_user;
```

# 🗁 Ownership vs Privileges

Ownership and privileges are related but different concepts.

**Ownership**

The role that owns a database object has inherent control over that object, including the ability to alter or drop it and manage its privileges.

**Privileges**

Privileges grant specific capabilities to other roles without transferring ownership.

Example:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL
);
```

If `app_owner` creates this table, `app_owner` becomes its owner.

Grant another role access:

```sql
GRANT SELECT
ON employees
TO reporting_user;
```

The reporting user can read the table but does not become its owner.

To transfer ownership:

```sql
ALTER TABLE employees
OWNER TO new_owner;
```

A role that merely receives ALL PRIVILEGES does not become the owner.

# 🗁 Role Membership and Privileges

Privileges can be assigned to group roles instead of individual login roles.

Example:

```sql
CREATE ROLE app_readonly NOLOGIN;

CREATE ROLE app_user LOGIN
PASSWORD 'strong_password';

GRANT app_readonly TO app_user;
```

Assign privileges to the group role:

```sql
GRANT USAGE
ON SCHEMA app
TO app_readonly;

GRANT SELECT
ON ALL TABLES IN SCHEMA app
TO app_readonly;
```

The login role can use these privileges according to the membership's inheritance and SET options.

This approach reduces duplicated permission assignments.

# 🗁 PUBLIC Role

PostgreSQL provides a predefined role named PUBLIC.

Every role is automatically considered a member of PUBLIC.

Privileges granted to PUBLIC are available to all roles, subject to the relevant object and security rules.

Example:

```sql
GRANT CONNECT
ON DATABASE company_db
TO PUBLIC;
```

This allows all roles to connect to the database, provided authentication and other requirements are satisfied.

Revoke the privilege:

```sql
REVOKE CONNECT
ON DATABASE company_db
FROM PUBLIC;
```

You can also revoke PUBLIC access to a schema:

```sql
REVOKE ALL
ON SCHEMA public
FROM PUBLIC;
```

Be careful when changing PUBLIC privileges because existing applications may depend on default access.

# 🗁 Inspect Table Privileges

PostgreSQL provides information schema views for inspecting grants.

Example:

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type,
    is_grantable
FROM information_schema.role_table_grants
ORDER BY
    table_schema,
    table_name,
    grantee;
```

Inspect column privileges:

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    column_name,
    privilege_type
FROM information_schema.column_privileges
ORDER BY
    table_schema,
    table_name,
    column_name;
```

Inspect schema privileges:

```sql
SELECT
    grantee,
    schema_name,
    privilege_type
FROM information_schema.schema_privileges
ORDER BY schema_name, grantee;
```

Information schema views are subject to visibility rules. They do not necessarily expose every privilege in the cluster to every user.

# 🗁 Inspect Privileges with PSQL

PSQL provides useful commands for inspecting access permissions.

Display database privileges:

```sql
\l
```

Display schemas and their privileges:

```sql
\dn+
```

Display table privileges:

```sql
\dp
```

Display table privileges for a specific table:

```sql
\dp employees
```

Display table details:

```sql
\d+ employees
```

Display role information:

```sql
\du
```

These commands are PSQL client meta-commands, not SQL statements.

# 🗁 Privilege Inquiry Functions

PostgreSQL provides functions for checking effective privileges.

Check whether a role can read a table:

```sql
SELECT has_table_privilege(
    'app_user',
    'employees',
    'SELECT'
);
```

Check schema access:

```sql
SELECT has_schema_privilege(
    'app_user',
    'public',
    'USAGE'
);
```

Check database connection permission:

```sql
SELECT has_database_privilege(
    'app_user',
    'company_db',
    'CONNECT'
);
```

Check column privileges:

```sql
SELECT has_column_privilege(
    'app_user',
    'employees',
    'salary',
    'SELECT'
);
```

Check sequence privileges:

```sql
SELECT has_sequence_privilege(
    'app_user',
    'employees_id_seq',
    'USAGE'
);
```

Check function execution permission:

```sql
SELECT has_function_privilege(
    'app_user',
    'calculate_salary(INTEGER)',
    'EXECUTE'
);
```

These functions are useful for diagnosing authorization problems.

# 🗁 GRANT OPTION

PostgreSQL supports WITH GRANT OPTION.

It allows a recipient to grant the received privilege to other roles.

Example:

```sql
GRANT SELECT
ON employees
TO team_lead
WITH GRANT OPTION;
```

The team lead can now grant SELECT on the employees table to another role, subject to the applicable grant authority.

Example:

```sql
GRANT SELECT
ON employees
TO analyst;
```

Remove the grant option while retaining the underlying privilege:

```sql
REVOKE GRANT OPTION FOR SELECT
ON employees
FROM team_lead;
```

The exact effects of revocation can depend on dependent grants and the CASCADE or RESTRICT behavior.

# 🗁 CASCADE and RESTRICT

PostgreSQL supports CASCADE and RESTRICT when revoking privileges.

**RESTRICT**

Prevents revocation if dependent privileges would prevent the operation.

```sql
REVOKE SELECT
ON employees
FROM team_lead
RESTRICT;
```

**CASCADE**

Revokes dependent privileges that were granted through the affected grant authority.

```sql
REVOKE SELECT
ON employees
FROM team_lead
CASCADE;
```

CASCADE can affect other roles that received privileges through the original grant.

Use it carefully in production environments.

# 🗁 Common Permission Errors

**Permission denied for table**

Example:

```text
ERROR: permission denied for table employees
```

Possible causes:

* Missing SELECT, INSERT, UPDATE, or DELETE privilege.
* The role is not a member of the intended privilege role.
* Membership inheritance does not provide the required privilege.
* A row-level security policy restricts access.

Inspect:

```sql
SELECT has_table_privilege(
    CURRENT_USER,
    'employees',
    'SELECT'
);
```

**Permission denied for schema**

Example:

```text
ERROR: permission denied for schema app
```

Grant schema access:

```sql
GRANT USAGE
ON SCHEMA app
TO app_user;
```

**Permission denied for sequence**

Example:

```text
ERROR: permission denied for sequence employees_id_seq
```

Grant the required sequence privilege:

```sql
GRANT USAGE
ON SEQUENCE employees_id_seq
TO app_user;
```

**Permission denied for database**

Example:

```text
FATAL: permission denied for database "company_db"
```

Grant connection permission:

```sql
GRANT CONNECT
ON DATABASE company_db
TO app_user;
```

Also verify the applicable authentication configuration.

**Permission denied for function**

Grant execution permission:

```sql
GRANT EXECUTE
ON FUNCTION calculate_salary(INTEGER)
TO app_user;
```

# 🗁 Row-Level Security and Privileges

Ordinary table privileges control access to an entire table or particular columns.

Row-Level Security (RLS) adds another layer by controlling which rows a role can access.

Enable RLS:

```sql
ALTER TABLE employees
ENABLE ROW LEVEL SECURITY;
```

Create a policy:

```sql
CREATE POLICY employee_read_policy
ON employees
FOR SELECT
TO app_user
USING (department_id = 10);
```

Grant the table privilege:

```sql
GRANT SELECT
ON employees
TO app_user;
```

The user now needs both the required table privilege and a policy that permits access to the requested rows.

Important considerations:

* RLS policies do not replace ordinary table privileges.
* Table owners normally bypass RLS unless FORCE ROW LEVEL SECURITY is enabled.
* Superusers and roles with BYPASSRLS bypass RLS.
* Multiple permissive policies are generally combined with OR.
* Restrictive policies are combined with AND with the applicable permissive policies.

RLS is especially useful for multi-tenant applications and user-specific data access.

# 🗁 Practical Permission Design

A common application design separates ownership, runtime access, and reporting access.

Example roles:

```sql
CREATE ROLE app_owner NOLOGIN;

CREATE ROLE app_runtime NOLOGIN;

CREATE ROLE app_readonly NOLOGIN;

CREATE ROLE app_user LOGIN
PASSWORD 'application_password';

CREATE ROLE reporting_user LOGIN
PASSWORD 'reporting_password';
```

Assign memberships:

```sql
GRANT app_runtime TO app_user;

GRANT app_readonly TO reporting_user;
```

Grant database access:

```sql
GRANT CONNECT
ON DATABASE company_db
TO app_runtime, app_readonly;
```

Grant schema access:

```sql
GRANT USAGE
ON SCHEMA app
TO app_runtime, app_readonly;
```

Grant runtime privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA app
TO app_runtime;
```

Grant reporting privileges:

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA app
TO app_readonly;
```

Grant sequence access:

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA app
TO app_runtime;
```

Configure future table privileges:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA app
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES
TO app_runtime;
```

Configure future reporting privileges:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA app
GRANT SELECT
ON TABLES
TO app_readonly;
```

Configure future sequence privileges:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA app
GRANT USAGE, SELECT
ON SEQUENCES
TO app_runtime;
```

For this design to work as intended, the migrations or object-creation process must create objects as `app_owner`. Default privileges are tied to the actual creating role.

# 🗁 Security Best Practices

* Follow the principle of least privilege.
* Grant only the privileges required for a role's responsibilities.
* Use group roles to centralize permission management.
* Separate application runtime and reporting identities.
* Avoid granting ALL PRIVILEGES without a specific reason.
* Avoid granting unnecessary access to PUBLIC.
* Review default privileges regularly.
* Understand the difference between object ownership and granted privileges.
* Grant sequence privileges when required by application inserts.
* Use column-level privileges when access to specific fields must be restricted.
* Combine ordinary privileges with RLS when row-level isolation is required.
* Audit grants with catalog views and privilege inquiry functions.
* Review GRANT OPTION assignments carefully.
* Test permission changes using the actual application role.

# 🗁 Practical Exercises

**Exercise: Database Access**

* Create a login role named `app_user`.
* Create a database named `company_db`.
* Grant CONNECT to `app_user`.
* Revoke CONNECT.
* Verify access using `has_database_privilege`.

**Exercise: Schema Access**

* Create a schema named `app`.
* Grant USAGE to `app_user`.
* Grant CREATE to a developer role.
* Verify the privileges.
* Revoke CREATE while retaining USAGE.

**Exercise: Table Access**

* Create an employees table.
* Grant SELECT to a reporting role.
* Grant INSERT and UPDATE to an application role.
* Verify each privilege.
* Revoke UPDATE and test again.

**Exercise: Column-Level Security**

* Create a table containing public and sensitive fields.
* Grant SELECT only on the public columns.
* Attempt to query the sensitive column.
* Verify the access restriction.

**Exercise: Sequence Access**

* Create a table using an identity or sequence-backed identifier.
* Grant INSERT on the table.
* Test insertion.
* Inspect and grant required sequence privileges when applicable.

**Exercise: Default Privileges**

* Create an object owner role.
* Configure default table privileges.
* Create a new table as that owner.
* Inspect the resulting privileges.
* Create a table as another role and compare the results.

**Exercise: Permission Auditing**

* Inspect database privileges.
* Inspect schema privileges.
* Inspect table and column privileges.
* Inspect role memberships.
* Use `has_table_privilege` and `has_schema_privilege`.
* Document any excessive permissions.

# 🗁 Knowledge Check

* What is the difference between authentication and authorization?
* What does GRANT do?
* What does REVOKE do?
* What is the purpose of CONNECT?
* What is the difference between schema USAGE and CREATE?
* Which privileges control table access?
* What are column-level privileges?
* Why might an application need sequence privileges?
* How do function and procedure privileges differ?
* What does GRANT ALL PRIVILEGES mean?
* What is the difference between ownership and privileges?
* How can privileges be granted on all existing tables in a schema?
* What does ALTER DEFAULT PRIVILEGES do?
* Why are default privileges associated with the object-creating role?
* What is the PUBLIC role?
* What does WITH GRANT OPTION permit?
* What is the difference between CASCADE and RESTRICT?
* How can you inspect effective privileges?
* How do ordinary table privileges interact with RLS?
* Why should application roles follow least privilege?

# 🗁 Key Takeaways

* PostgreSQL authorization is based on privileges and ownership.
* GRANT assigns privileges, while REVOKE removes grants.
* Database, schema, table, column, sequence, and function privileges serve different purposes.
* Schema USAGE does not grant access to every object inside the schema.
* Existing-object privileges and default privileges are configured separately.
* Ownership provides more control than ordinary granted privileges.
* Group roles make permission management easier.
* PUBLIC privileges affect every role.
* RLS adds row-level restrictions on top of ordinary privileges.
* Least-privilege design reduces the impact of compromised database accounts.

# 🗁 Further Reading

* [PostgreSQL Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
* [PostgreSQL GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
* [PostgreSQL REVOKE](https://www.postgresql.org/docs/current/sql-revoke.html)
* [PostgreSQL ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
* [PostgreSQL Privilege Inquiry Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [PostgreSQL Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
* [PostgreSQL Information Schema](https://www.postgresql.org/docs/current/information-schema.html)

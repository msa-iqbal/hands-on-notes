# Database Permissions

Database permissions define which operations users and roles can perform on database resources.

They are a core part of database authorization and access control. Even when a user successfully authenticates, the database must determine whether that identity is allowed to execute a particular operation.

For example, an application may need permission to read and insert customer records but should not be allowed to drop tables, create database users, or modify database configuration.

A well-designed permission model limits access to the minimum capabilities required by each identity.

### 🖆 What You Will Learn

* Understand database permissions and privileges.
* Differentiate privileges, roles, and ownership.
* Understand permission scopes.
* Grant and revoke database privileges.
* Manage database, schema, table, column, and function permissions.
* Understand permission inheritance and delegation.
* Configure default privileges.
* Explore PostgreSQL, MySQL, MongoDB, and Redis access controls.
* Inspect effective permissions.
* Troubleshoot permission errors.

# 🗁 Permission Fundamentals

### 🖆 What Is a Database Permission?

A database permission is an authorization granted to a user or role to perform a specific operation on a database resource.

Examples:

* Read records.
* Insert records.
* Update records.
* Delete records.
* Create tables.
* Modify schemas.
* Execute functions.
* Connect to databases.
* Create temporary tables.
* Manage database objects.

Permissions are also commonly called privileges.

### 🖆 Permission vs Role

A permission describes an allowed operation.

A role groups permissions and identities.

Example:

```text
Role: reporting_role
|
+-- SELECT on customers
+-- SELECT on orders
+-- SELECT on invoices
```

A user assigned to `reporting_role` receives the applicable privileges through that membership.

### 🖆 Permission vs Ownership

Ownership is different from ordinary permissions.

An object owner has inherent authority over the object, including the ability to alter or drop it.

Granting `SELECT` on a table does not make the recipient its owner.

For example:

```sql
GRANT SELECT
ON users
TO reporting_user;
```

This allows the role to read permitted rows and columns, subject to other applicable security controls.

It does not allow the role to change the table definition.

### 🖆 Common Permission Types

| Permission | Purpose |
| --- | --- |
| SELECT | Read records |
| INSERT | Insert records |
| UPDATE | Modify records |
| DELETE | Delete records |
| TRUNCATE | Remove all rows from a table |
| REFERENCES | Create foreign key references |
| TRIGGER | Create triggers |
| CREATE | Create database objects within an applicable scope |
| USAGE | Use certain database objects or namespaces |
| CONNECT | Connect to a database |
| EXECUTE | Execute functions or procedures |
| ALTER | Modify objects in systems that expose this privilege |
| DROP | Remove objects in systems that expose this privilege |

Available privileges and their meanings vary between database systems.

# 🗁 Permission Scopes

### 🖆 Database-Level Permissions

Database-level privileges control access to an entire database.

Examples:

* Connect to a database.
* Create schemas.
* Create temporary tables.

PostgreSQL example:

```sql
GRANT CONNECT
ON DATABASE app_db
TO app_user;
```

Grant temporary table creation:

```sql
GRANT TEMPORARY
ON DATABASE app_db
TO app_user;
```

Grant schema creation:

```sql
GRANT CREATE
ON DATABASE app_db
TO database_developer;
```

These permissions do not automatically grant access to every table inside the database.

### 🖆 Schema-Level Permissions

A schema is a namespace that contains database objects.

Schema privileges determine whether a role can access objects through a schema or create objects within it.

PostgreSQL example:

```sql
GRANT USAGE
ON SCHEMA application
TO app_user;
```

Grant object creation:

```sql
GRANT CREATE
ON SCHEMA application
TO migration_user;
```

`USAGE` allows the role to access objects in the schema when it also has the necessary object privileges.

It does not automatically grant permission to read every table.

### 🖆 Table-Level Permissions

Table privileges control operations on individual tables.

Example:

```sql
GRANT SELECT, INSERT, UPDATE
ON TABLE users
TO app_user;
```

Grant read-only access:

```sql
GRANT SELECT
ON TABLE users
TO reporting_user;
```

Grant delete permission:

```sql
GRANT DELETE
ON TABLE users
TO cleanup_user;
```

Table-level privileges are commonly used to separate application responsibilities.

### 🖆 Column-Level Permissions

Some database systems support permissions on individual columns.

PostgreSQL example:

```sql
GRANT SELECT (id, name, email)
ON users
TO reporting_user;
```

This permits reading only the specified columns through that grant.

Column-level permissions are useful when a table contains sensitive attributes.

For example:

```text
users
|
+-- id
+-- name
+-- email
+-- password_hash
+-- recovery_token
+-- salary
```

A reporting role may need `id`, `name`, and `email` without requiring access to password hashes, recovery tokens, or salary information.

### 🖆 Sequence-Level Permissions

PostgreSQL sequences are database objects used to generate values.

They have their own privileges.

Example:

```sql
GRANT USAGE
ON SEQUENCE users_id_seq
TO app_user;
```

Common sequence privileges include:

* `USAGE`: Use sequence functions such as `nextval`.
* `SELECT`: Read the current sequence value using permitted operations.
* `UPDATE`: Use operations such as `nextval` and `setval`, according to the privilege model.

A table's INSERT permission does not automatically grant all required sequence permissions for an identity column or sequence-backed default.

### 🖆 Function-Level Permissions

PostgreSQL functions and procedures have executable privileges.

Example:

```sql
GRANT EXECUTE
ON FUNCTION calculate_tax(NUMERIC)
TO app_user;
```

Function permissions are especially important when database functions perform privileged operations.

Review function security settings, ownership, and `SECURITY DEFINER` behavior carefully.

# 🗁 PostgreSQL Permissions

### 🖆 PostgreSQL Privilege Model

PostgreSQL uses privileges to control access to database objects.

Privileges can be assigned to:

* Individual roles.
* Permission group roles.
* `PUBLIC`, which represents all roles.

Privileges can also be inherited through role membership, depending on membership settings.

PostgreSQL provides commands such as:

```sql
GRANT
REVOKE
```

These commands manage object privileges and certain administrative rights.

### 🖆 Grant Database Permissions

Allow a role to connect:

```sql
GRANT CONNECT
ON DATABASE app_db
TO app_user;
```

Allow temporary tables:

```sql
GRANT TEMPORARY
ON DATABASE app_db
TO app_user;
```

Allow schema creation:

```sql
GRANT CREATE
ON DATABASE app_db
TO database_developer;
```

### 🖆 Grant Schema Permissions

Allow schema usage:

```sql
GRANT USAGE
ON SCHEMA application
TO app_user;
```

Allow schema object creation:

```sql
GRANT CREATE
ON SCHEMA application
TO migration_user;
```

Grant both:

```sql
GRANT USAGE, CREATE
ON SCHEMA application
TO developer_user;
```

### 🖆 Grant Table Permissions

Grant read access:

```sql
GRANT SELECT
ON TABLE application.users
TO reporting_user;
```

Grant read and write access:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLE application.users
TO app_user;
```

Grant all applicable table privileges:

```sql
GRANT ALL PRIVILEGES
ON TABLE application.users
TO table_admin;
```

`ALL PRIVILEGES` means all privileges applicable to that object type. It does not grant ownership or every administrative capability.

### 🖆 Grant Permissions on Multiple Tables

```sql
GRANT SELECT
ON TABLE
    application.users,
    application.orders,
    application.products
TO reporting_user;
```

### 🖆 Grant Permissions on All Existing Tables

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA application
TO reporting_user;
```

This applies to tables existing when the statement executes.

It does not automatically cover tables created later.

### 🖆 Grant Permissions on Future Tables

Use default privileges:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
GRANT SELECT
ON TABLES
TO reporting_user;
```

Default privileges apply to future objects created by the specified owner role, within the applicable database.

They do not retroactively modify existing objects.

### 🖆 Grant Sequence Permissions

```sql
GRANT USAGE
ON ALL SEQUENCES IN SCHEMA application
TO app_user;
```

Configure default privileges for future sequences:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
GRANT USAGE
ON SEQUENCES
TO app_user;
```

### 🖆 Grant Function Permissions

```sql
GRANT EXECUTE
ON ALL FUNCTIONS IN SCHEMA application
TO app_user;
```

Default privileges for future functions:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
GRANT EXECUTE
ON FUNCTIONS
TO app_user;
```

PostgreSQL grants `EXECUTE` on newly created functions and procedures to `PUBLIC` by default unless those default privileges are changed.

For sensitive functions, review and restrict this default behavior.

### 🖆 Revoke Permissions

Remove table read access:

```sql
REVOKE SELECT
ON TABLE application.users
FROM reporting_user;
```

Remove write access:

```sql
REVOKE INSERT, UPDATE, DELETE
ON TABLE application.users
FROM app_user;
```

Remove schema creation:

```sql
REVOKE CREATE
ON SCHEMA application
FROM migration_user;
```

Remove database connection permission:

```sql
REVOKE CONNECT
ON DATABASE app_db
FROM app_user;
```

### 🖆 Permission Delegation with GRANT OPTION

PostgreSQL supports permission delegation through `WITH GRANT OPTION`.

Example:

```sql
GRANT SELECT
ON TABLE application.users
TO team_lead
WITH GRANT OPTION;
```

The recipient can grant the privilege to other roles.

Remove the delegated privilege:

```sql
REVOKE SELECT
ON TABLE application.users
FROM team_lead
CASCADE;
```

`CASCADE` also revokes dependent privileges granted through that delegation where applicable.

Use delegation carefully because it expands the administrative impact of a permission grant.

### 🖆 RESTRICT and CASCADE

PostgreSQL supports two important revocation behaviors.

**RESTRICT**

Prevents revocation when dependent grants exist.

```sql
REVOKE SELECT
ON TABLE application.users
FROM team_lead
RESTRICT;
```

**CASCADE**

Revokes dependent grants.

```sql
REVOKE SELECT
ON TABLE application.users
FROM team_lead
CASCADE;
```

`RESTRICT` is the default behavior.

# 🗁 PostgreSQL Permission Inheritance

### 🖆 Role-Based Privilege Inheritance

Users can receive permissions through role membership.

Example:

```sql
CREATE ROLE app_readonly NOLOGIN;

GRANT SELECT
ON ALL TABLES IN SCHEMA application
TO app_readonly;

CREATE ROLE analyst_user
LOGIN
INHERIT
PASSWORD 'managed-secret';

GRANT app_readonly
TO analyst_user;
```

The user can use inherited privileges when the membership configuration allows it.

### 🖆 PUBLIC Privileges

`PUBLIC` represents all roles.

Example:

```sql
GRANT CONNECT
ON DATABASE app_db
TO PUBLIC;
```

This allows every role to connect, subject to other connection controls.

To remove a public privilege:

```sql
REVOKE CONNECT
ON DATABASE app_db
FROM PUBLIC;
```

Public grants should be reviewed carefully because they affect all applicable users.

### 🖆 Effective Permissions

A user's effective permissions may come from multiple sources:

* Direct grants.
* Role membership.
* Inherited role privileges.
* `PUBLIC` privileges.
* Ownership.
* Superuser privileges.
* Other database-specific security mechanisms.

Therefore, checking only direct grants may not reveal the user's actual access.

### 🖆 Inspect Table Permissions

PostgreSQL:

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type,
    is_grantable
FROM information_schema.table_privileges
WHERE table_schema = 'application'
ORDER BY
    grantee,
    table_name,
    privilege_type;
```

### 🖆 Inspect Schema Permissions

```sql
SELECT
    nspname AS schema_name,
    has_schema_privilege(
        'app_user',
        oid,
        'USAGE'
    ) AS can_use,
    has_schema_privilege(
        'app_user',
        oid,
        'CREATE'
    ) AS can_create
FROM pg_namespace
WHERE nspname = 'application';
```

### 🖆 Inspect Database Permissions

```sql
SELECT
    datname,
    has_database_privilege(
        'app_user',
        datname,
        'CONNECT'
    ) AS can_connect,
    has_database_privilege(
        'app_user',
        datname,
        'CREATE'
    ) AS can_create
FROM pg_database;
```

### 🖆 Inspect Table Permissions for a User

```sql
SELECT
    has_table_privilege(
        'app_user',
        'application.users',
        'SELECT'
    ) AS can_select,

    has_table_privilege(
        'app_user',
        'application.users',
        'INSERT'
    ) AS can_insert,

    has_table_privilege(
        'app_user',
        'application.users',
        'UPDATE'
    ) AS can_update,

    has_table_privilege(
        'app_user',
        'application.users',
        'DELETE'
    ) AS can_delete;
```

These functions are useful for testing effective privileges rather than merely listing grants.

# 🗁 MySQL Permissions

### 🖆 MySQL Privilege Model

MySQL supports privileges at several scopes:

* Global.
* Database.
* Table.
* Column.
* Routine.
* Proxy.

Privileges can be granted directly to users or through roles.

### 🖆 Grant Global Permissions

Example:

```sql
GRANT PROCESS
ON *.*
TO 'monitor_user'@'localhost';
```

Global privileges affect the entire MySQL server.

They should be granted sparingly.

### 🖆 Grant Database Permissions

```sql
GRANT SELECT, INSERT, UPDATE
ON app_db.*
TO 'app_user'@'localhost';
```

This grants privileges across applicable objects in the database.

### 🖆 Grant Table Permissions

```sql
GRANT SELECT, INSERT
ON app_db.users
TO 'app_user'@'localhost';
```

### 🖆 Grant Column Permissions

```sql
GRANT SELECT (id, name, email)
ON app_db.users
TO 'reporting_user'@'localhost';
```

### 🖆 Grant Routine Permissions

```sql
GRANT EXECUTE
ON PROCEDURE app_db.create_order
TO 'app_user'@'localhost';
```

### 🖆 Grant Permissions Through a Role

```sql
CREATE ROLE 'app_readonly';

GRANT SELECT
ON app_db.*
TO 'app_readonly';

GRANT 'app_readonly'
TO 'reporting_user'@'localhost';
```

Set the default role:

```sql
SET DEFAULT ROLE 'app_readonly'
TO 'reporting_user'@'localhost';
```

### 🖆 Revoke MySQL Permissions

```sql
REVOKE INSERT, UPDATE, DELETE
ON app_db.*
FROM 'app_user'@'localhost';
```

Remove a role:

```sql
REVOKE 'app_readonly'
FROM 'reporting_user'@'localhost';
```

### 🖆 Inspect MySQL Permissions

```sql
SHOW GRANTS
FOR 'app_user'@'localhost';
```

Inspect active roles:

```sql
SELECT CURRENT_ROLE();
```

### 🖆 MySQL Important Considerations

* User accounts include a host component.
* Global privileges have a broader scope than database privileges.
* Roles must be active to provide their privileges.
* Default role configuration affects which roles become active at login.
* `GRANT OPTION` allows privilege delegation.
* `ALL PRIVILEGES` does not automatically grant every administrative privilege.

# 🗁 MongoDB Permissions

### 🖆 MongoDB Privilege Model

MongoDB authorization uses role-based access control.

A role contains privileges, and a privilege consists of:

* A resource.
* One or more actions.

Resources can include:

* A database.
* A collection.
* A cluster.
* Specific database objects.
* Certain administrative resources.

Actions define the permitted operations.

Examples:

* `find`
* `insert`
* `update`
* `remove`
* `createIndex`
* `dropCollection`
* `collStats`

### 🖆 Built-In Role Permissions

Common MongoDB built-in roles include:

| Role | Typical Capabilities |
| --- | --- |
| `read` | Read database data |
| `readWrite` | Read and modify database data |
| `dbAdmin` | Perform database administration operations |
| `userAdmin` | Manage users and roles |
| `dbOwner` | Broad database-level administrative privileges |
| `readAnyDatabase` | Read data across databases |
| `root` | Broad administrative authority |

### 🖆 Create a Custom Role

```javascript
use app_db

db.createRole({
  role: "user_reader",
  privileges: [
    {
      resource: {
        db: "app_db",
        collection: "users"
      },
      actions: [
        "find"
      ]
    }
  ],
  roles: []
});
```

This role permits document queries on the `users` collection.

### 🖆 Grant Additional Privileges

```javascript
db.grantPrivilegesToRole(
  "user_reader",
  [
    {
      resource: {
        db: "app_db",
        collection: "users"
      },
      actions: [
        "find",
        "collStats"
      ]
    }
  ]
);
```

### 🖆 Inspect Role Privileges

```javascript
db.getRole(
  "user_reader",
  {
    showPrivileges: true,
    showBuiltinRoles: false
  }
);
```

### 🖆 Assign a Role

```javascript
use admin

db.grantRolesToUser(
  "app_user",
  [
    {
      role: "user_reader",
      db: "app_db"
    }
  ]
);
```

### 🖆 Revoke a Role

```javascript
db.revokeRolesFromUser(
  "app_user",
  [
    {
      role: "user_reader",
      db: "app_db"
    }
  ]
);
```

MongoDB custom roles should be scoped to the resources and actions required by the application.

# 🗁 Redis Permissions

### 🖆 Redis ACL Permission Model

Redis uses ACLs to restrict user access.

ACL rules control:

* Whether a user is enabled.
* Which passwords or authentication mechanisms are accepted.
* Which commands are allowed.
* Which keys can be accessed.
* Which Pub/Sub channels can be accessed.

### 🖆 Allow Read-Only Commands

```redis
ACL SETUSER reporting_user on >strong-secret \
  ~app:* \
  +get +mget +exists +ttl
```

This creates an enabled user with access to matching keys and the listed commands.

### 🖆 Allow Read and Write Operations

```redis
ACL SETUSER app_user on >strong-secret \
  ~app:* \
  +get +set +del +exists +expire
```

### 🖆 Restrict Key Patterns

```redis
ACL SETUSER app_user resetkeys ~app:*
```

The user is restricted to matching key patterns.

### 🖆 Restrict Pub/Sub Channels

```redis
ACL SETUSER notification_user resetchannels &notifications:* +subscribe +publish
```

Channel access is restricted to matching patterns.

### 🖆 Inspect ACL Permissions

```redis
ACL GETUSER app_user
```

Check command access:

```redis
ACL CAT read
```

Check whether a user can execute a command:

```redis
ACL DRYRUN app_user GET app:profile
```

`ACL DRYRUN` evaluates whether a specified operation would be allowed without executing it.

### 🖆 Redis Permission Best Practices

* Avoid unrestricted administrative users for applications.
* Restrict key patterns.
* Allow only necessary commands.
* Restrict Pub/Sub channels.
* Review ACL changes.
* Test permissions before deployment.

# 🗁 Default Privileges and Future Objects

### 🖆 Why Default Privileges Matter

Granting permissions on existing tables does not necessarily grant access to tables created in the future.

For example:

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA application
TO reporting_user;
```

A table created later by another role may not inherit that permission.

This can cause application and reporting failures after schema migrations.

### 🖆 PostgreSQL Default Privileges

Configure privileges for future tables:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
GRANT SELECT
ON TABLES
TO reporting_user;
```

Configure future sequence permissions:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
GRANT USAGE
ON SEQUENCES
TO app_user;
```

### 🖆 Default Privileges Are Owner-Specific

PostgreSQL default privileges apply to objects created by the specified owner role.

If migrations create tables under a different role, the configuration for `app_owner` will not automatically apply.

The migration process should therefore use a consistent object ownership strategy.

### 🖆 Revoke Default Privileges

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA application
REVOKE SELECT
ON TABLES
FROM reporting_user;
```

This changes the default privileges for future objects. It does not revoke SELECT from existing tables.

# 🗁 Permission Troubleshooting

### 🖆 Permission Denied

Example PostgreSQL error:

```text
ERROR: permission denied for table users
```

Possible causes:

* Missing table privileges.
* Missing schema `USAGE`.
* Missing database `CONNECT`.
* Incorrect role membership.
* Role inheritance disabled.
* Connection using a different database identity.
* Row-Level Security policy filtering or rejecting access.

Troubleshooting steps:

1. Confirm the connected user.
2. Inspect role memberships.
3. Verify database connection privileges.
4. Verify schema privileges.
5. Verify table privileges.
6. Check column-level permissions.
7. Inspect Row-Level Security policies.
8. Review object ownership and security settings.

### 🖆 PostgreSQL Permission Inspection

Check current identity:

```sql
SELECT
    current_user,
    session_user;
```

Check schema access:

```sql
SELECT has_schema_privilege(
    current_user,
    'application',
    'USAGE'
);
```

Check table access:

```sql
SELECT has_table_privilege(
    current_user,
    'application.users',
    'SELECT'
);
```

### 🖆 Permission Exists but Query Still Fails

A privilege may exist while another restriction prevents the operation.

Examples:

* RLS policies restrict visible rows.
* A column-level permission does not include a requested column.
* A sequence permission is missing.
* A function lacks the required EXECUTE privilege.
* A referenced object is inaccessible.
* The query executes under a different effective role.

### 🖆 Unexpected Permission Access

If a user can perform an operation that should be denied, inspect:

* Direct grants.
* Role memberships.
* Inherited privileges.
* `PUBLIC` privileges.
* Ownership.
* Superuser status.
* Administrative bypass attributes.
* Database-specific authorization behavior.

Revoking one direct grant does not remove the same privilege when it is available through another role or ownership.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a PostgreSQL Permission Model

Create these roles:

```text
app_owner
app_readonly
app_readwrite
reporting_user
api_user
```

Requirements:

* `app_owner` owns the application schema.
* `app_readonly` receives SELECT permissions.
* `app_readwrite` receives SELECT, INSERT, UPDATE, and DELETE.
* `reporting_user` receives `app_readonly`.
* `api_user` receives `app_readwrite`.
* Neither application login should have object ownership.

Test every permission.

### 🖆 Exercise: Configure Future Table Permissions

1. Create a non-login owner role.
2. Configure default privileges.
3. Create a table as the owner.
4. Inspect the reporting role's permissions.
5. Create another table under a different owner.
6. Compare the permissions.
7. Correct the ownership or default privilege configuration.

### 🖆 Exercise: Column-Level Security

1. Create a `customers` table.
2. Add public and sensitive columns.
3. Grant SELECT on only the required columns.
4. Query the permitted columns.
5. Attempt to read a restricted column.
6. Inspect the resulting permission error.

### 🖆 Exercise: Permission Auditing

1. Create a test role.
2. Grant several permissions.
3. Assign the role to another user.
4. Inspect direct and inherited privileges.
5. Revoke one privilege.
6. Verify whether other role memberships still provide it.
7. Remove obsolete grants.

### 🖆 Exercise: Cross-Database Comparison

Perform similar permission-management tasks in:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.

Compare how each database represents identities, roles, privileges, and resource scopes.

# 🗁 Knowledge Check

1. What is a database permission?
2. What is the difference between a role and a privilege?
3. What is the difference between ownership and an ordinary privilege?
4. What are database-level privileges?
5. What is schema-level `USAGE`?
6. What is the difference between table-level and column-level permissions?
7. What is the purpose of PostgreSQL `GRANT`?
8. What does `REVOKE` do?
9. What is `WITH GRANT OPTION`?
10. What is the difference between `CASCADE` and `RESTRICT` during revocation?
11. What does PostgreSQL `PUBLIC` represent?
12. Why are default privileges important?
13. Why are PostgreSQL default privileges owner-specific?
14. How does MySQL manage privileges at different scopes?
15. How does MongoDB represent custom privileges?
16. What is a Redis ACL?
17. How can effective PostgreSQL privileges be inspected?
18. Why might a user have SELECT permission but still see no rows?
19. Why does revoking a direct privilege not necessarily remove effective access?
20. How should permission errors be investigated?

# 🗁 Key Takeaways

* Permissions determine which database operations an identity can perform.
* Privileges can apply at different resource scopes.
* PostgreSQL uses `GRANT` and `REVOKE` to manage access.
* Role memberships can provide privileges indirectly.
* Object ownership provides authority beyond ordinary grants.
* Column-level permissions help restrict sensitive information.
* PostgreSQL default privileges apply to future objects created by specified owners.
* MySQL supports global, database, table, column, and routine privileges.
* MongoDB roles combine resources and permitted actions.
* Redis ACLs restrict commands, keys, and Pub/Sub channels.
* Effective access must be evaluated across all grants, roles, and ownership relationships.
* Permission models should be reviewed and tested regularly.

# 🗁 Further Reading

* [PostgreSQL Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
* [PostgreSQL GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
* [PostgreSQL REVOKE](https://www.postgresql.org/docs/current/sql-revoke.html)
* [PostgreSQL ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
* [PostgreSQL Privilege Inquiry Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [MySQL Access Control and Account Management](https://dev.mysql.com/doc/refman/8.4/en/access-control.html)
* [MongoDB Authorization](https://www.mongodb.com/docs/manual/core/authorization/)
* [MongoDB Privilege Actions](https://www.mongodb.com/docs/manual/reference/privilege-actions/)
* [Redis ACL Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)

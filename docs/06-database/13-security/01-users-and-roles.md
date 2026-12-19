# Database Users and Roles

Database users and roles are fundamental components of database identity and access management.

They determine which identities can connect to a database, what operations they can perform, and which database objects they can access.

A well-designed user and role structure helps prevent unauthorized access, reduces operational mistakes, and simplifies permission management.

Instead of granting permissions independently to every account, database administrators can organize privileges into reusable roles and assign those roles to users.

### 🖆 What You Will Learn

* Understand database users and roles.
* Differentiate users, roles, groups, and ownership.
* Understand login and non-login roles.
* Create, modify, and delete database users.
* Create reusable permission roles.
* Assign roles to users.
* Understand role inheritance and membership.
* Manage database ownership.
* Explore PostgreSQL, MySQL, MongoDB, and Redis user management.
* Apply practical user and role management strategies.

# 🗁 User and Role Fundamentals

### 🖆 What Is a Database User?

A database user is an identity used by a person, application, service, or automated process to interact with a database.

A user may authenticate using:

* Username and password.
* Client certificates.
* Operating system identity.
* LDAP or directory services.
* Kerberos.
* Other supported authentication mechanisms.

A database user typically has permissions that determine what operations it can perform.

Example users:

```text
admin_user
application_user
reporting_user
backup_user
migration_user
monitoring_user
```

Each account should have a clearly defined responsibility.

### 🖆 What Is a Database Role?

A database role is a security identity or permission grouping used to organize database access.

Depending on the database system, a role can:

* Represent a login identity.
* Group permissions.
* Own database objects.
* Inherit permissions from other roles.
* Receive privileges from other roles.
* Be assigned to other users.

Roles make permission management more consistent and maintainable.

### 🖆 User vs Role

The distinction depends on the database system.

In PostgreSQL, users and roles are implemented through the same role mechanism.

A role with the `LOGIN` attribute can authenticate directly.

A role without `LOGIN` is commonly used as a permission group.

In MySQL, users and roles are distinct account concepts. Users authenticate, while roles package privileges that can be granted to users or other roles.

| Concept | Purpose |
| --- | --- |
| User | Represents an account or identity |
| Role | Represents an identity or reusable permission group |
| Login role | Can authenticate to the database |
| Group role | Organizes permissions for multiple users |
| Ownership | Controls ownership-related authority over database objects |

### 🖆 Why Use Roles?

Without roles, an administrator might grant permissions individually:

```text
alice  -> SELECT
alice  -> INSERT
alice  -> UPDATE

bob    -> SELECT
bob    -> INSERT
bob    -> UPDATE

carol  -> SELECT
carol  -> INSERT
carol  -> UPDATE
```

This creates duplicated permission management.

Using roles:

```text
application_readwrite
        |
        +-- SELECT
        +-- INSERT
        +-- UPDATE
        +-- DELETE
        |
        +-- alice
        +-- bob

reporting_readonly
        |
        +-- SELECT
        |
        +-- carol
```

Advantages:

* Reusable permission definitions.
* Easier onboarding and offboarding.
* Consistent access policies.
* Reduced administrative complexity.
* Better permission auditing.
* Easier separation of responsibilities.

# 🗁 Database Identity Architecture

### 🖆 Identity Hierarchy

A typical database identity architecture contains several layers:

```text
                 Database
                     |
                     v
              Authentication
                     |
                     v
               Database User
                     |
                     v
              Assigned Roles
                     |
                     v
               Permissions
                     |
                     v
             Database Objects
```

The user authenticates, receives applicable role privileges, and accesses permitted objects.

The exact evaluation of role membership, inheritance, ownership, and permissions varies by database engine.

### 🖆 Common Database Account Types

**Administrative account**

Used for database administration.

Responsibilities:

* Managing database configuration.
* Managing users and roles.
* Creating databases.
* Managing permissions.
* Performing administrative operations.

**Application account**

Used by an application to access its database.

Responsibilities:

* Reading application records.
* Inserting application data.
* Updating application data.
* Deleting records where required.

**Read-only account**

Used for reporting, inspection, and analytics.

Responsibilities:

* Reading approved database objects.
* Running reporting queries.
* Accessing permitted views.

**Migration account**

Used by deployment or migration processes.

Responsibilities:

* Applying schema changes.
* Creating tables and indexes.
* Modifying constraints.
* Executing migration scripts.

**Backup account**

Used by backup systems.

Responsibilities:

* Accessing the information required for backups.
* Executing approved backup operations.
* Writing backup output to protected storage.

**Monitoring account**

Used by monitoring systems.

Responsibilities:

* Reading database statistics.
* Inspecting connection information.
* Collecting performance metrics.
* Checking service health.

Separate accounts allow permissions to reflect actual responsibilities.

# 🗁 PostgreSQL Users and Roles

### 🖆 PostgreSQL Role Model

PostgreSQL uses roles as its central identity and access management mechanism.

A role can:

* Log in.
* Own database objects.
* Receive privileges.
* Grant privileges.
* Inherit permissions from other roles.
* Become a member of other roles.

A PostgreSQL role is not necessarily a human user.

It can represent an application, service, permission group, or administrator.

### 🖆 Create a Login Role

Use `CREATE ROLE` with the `LOGIN` attribute:

```sql
CREATE ROLE app_user
WITH
    LOGIN
    PASSWORD 'managed-secret';
```

This creates a role that can authenticate to PostgreSQL.

Equivalent shorthand:

```sql
CREATE USER app_user
WITH PASSWORD 'managed-secret';
```

In PostgreSQL, `CREATE USER` is essentially an alias for creating a role with `LOGIN`.

### 🖆 Create a Non-Login Role

Non-login roles are useful for grouping privileges.

```sql
CREATE ROLE app_readonly
NOLOGIN;
```

Another permission group:

```sql
CREATE ROLE app_readwrite
NOLOGIN;
```

These roles cannot directly establish database sessions.

They can receive permissions and be granted to login roles.

### 🖆 Create an Administrative Role

```sql
CREATE ROLE database_admin
WITH
    LOGIN
    CREATEDB
    CREATEROLE
    PASSWORD 'managed-secret';
```

This role can create databases and manage roles, subject to PostgreSQL's specific privilege rules.

It is not automatically a superuser.

Avoid granting `SUPERUSER` unless full administrative authority is genuinely required.

### 🖆 List Existing Roles

Using the PostgreSQL catalog:

```sql
SELECT
    rolname,
    rolcanlogin,
    rolsuper,
    rolcreatedb,
    rolcreaterole,
    rolinherit
FROM pg_roles
ORDER BY rolname;
```

Using the `psql` command-line client:

```text
\du
```

For more detail:

```text
\du+
```

### 🖆 Modify a Role

Change a password:

```sql
ALTER ROLE app_user
WITH PASSWORD 'new-managed-secret';
```

Disable login:

```sql
ALTER ROLE app_user
NOLOGIN;
```

Enable login:

```sql
ALTER ROLE app_user
LOGIN;
```

Set a connection limit:

```sql
ALTER ROLE app_user
CONNECTION LIMIT 20;
```

Set a default search path:

```sql
ALTER ROLE app_user
SET search_path = application, public;
```

Role settings are applied to new sessions for that role.

### 🖆 Delete a Role

```sql
DROP ROLE app_user;
```

PostgreSQL will reject deletion when the role still owns objects or has dependencies that must be addressed.

Inspect and resolve dependencies before deleting a production role.

For a role that owns objects in a database:

```sql
REASSIGN OWNED BY old_user TO new_owner;

DROP OWNED BY old_user;

DROP ROLE old_user;
```

These commands require careful review.

`DROP OWNED` can remove privileges and drop objects owned by the role in the current database. It should not be executed blindly.

# 🗁 PostgreSQL Role Membership

### 🖆 Grant a Role to a User

Create permission roles:

```sql
CREATE ROLE reporting_role NOLOGIN;

CREATE ROLE application_role NOLOGIN;
```

Create login identities:

```sql
CREATE ROLE analyst_user
LOGIN
PASSWORD 'managed-secret';

CREATE ROLE api_user
LOGIN
PASSWORD 'managed-secret';
```

Assign memberships:

```sql
GRANT reporting_role
TO analyst_user;

GRANT application_role
TO api_user;
```

The login roles can receive privileges through their assigned roles.

### 🖆 Inspect Role Membership

Use PostgreSQL system catalogs:

```sql
SELECT
    member.rolname AS member,
    granted.rolname AS granted_role
FROM pg_auth_members AS membership
JOIN pg_roles AS member
    ON member.oid = membership.member
JOIN pg_roles AS granted
    ON granted.oid = membership.roleid
ORDER BY member.rolname, granted.rolname;
```

In `psql`:

```text
\du
```

### 🖆 Role Inheritance

PostgreSQL roles have an `INHERIT` or `NOINHERIT` attribute.

Example:

```sql
CREATE ROLE app_readonly
NOLOGIN;

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO app_readonly;

CREATE ROLE analyst_user
LOGIN
INHERIT
PASSWORD 'managed-secret';

GRANT app_readonly
TO analyst_user;
```

With inheritance enabled, the member role can use privileges inherited from the granted role according to PostgreSQL's role membership rules.

A role created with `NOINHERIT` does not automatically use privileges from roles of which it is a member.

It may explicitly activate an eligible granted role:

```sql
SET ROLE app_readonly;
```

Return to the original session identity:

```sql
RESET ROLE;
```

### 🖆 PostgreSQL Role Membership Options

Modern PostgreSQL role memberships support options such as:

* `INHERIT`: Determines whether privileges are automatically inherited.
* `SET`: Determines whether a member can use `SET ROLE`.
* `ADMIN`: Determines whether a member can grant membership to others.

Example:

```sql
GRANT reporting_role
TO analyst_user
WITH
    INHERIT TRUE
    SET TRUE
    ADMIN FALSE;
```

The exact membership options should be selected according to the intended delegation and privilege model.

### 🖆 Role Hierarchies

Roles can be organized into a hierarchy.

```text
                 database_access
                         |
              +----------+----------+
              |                     |
              v                     v
        application_access    reporting_access
              |                     |
              v                     v
           api_user             analyst_user
```

A hierarchy can simplify administration, but deeply nested role structures can make effective permissions harder to understand.

Keep role membership understandable and regularly audit inherited privileges.

# 🗁 PostgreSQL Object Ownership

### 🖆 What Is Object Ownership?

Every PostgreSQL database object has an owner.

Examples include:

* Databases.
* Schemas.
* Tables.
* Sequences.
* Functions.
* Views.
* Materialized views.

The owner has inherent authority over the object, including the ability to alter or drop it.

Object ownership is different from ordinary object privileges.

Granting `SELECT` does not make a user the owner of a table.

### 🖆 Create a Database with an Owner

```sql
CREATE ROLE app_owner
NOLOGIN;

CREATE DATABASE app_db
OWNER app_owner;
```

The non-login owner role can own database objects without being used for direct application connections.

### 🖆 Change Database Ownership

```sql
ALTER DATABASE app_db
OWNER TO app_owner;
```

### 🖆 Change Table Ownership

```sql
ALTER TABLE users
OWNER TO app_owner;
```

### 🖆 Change Schema Ownership

```sql
ALTER SCHEMA application
OWNER TO app_owner;
```

### 🖆 Ownership Strategy

A useful production pattern separates object ownership from application access.

```text
app_owner
   |
   +-- Owns application schema and objects

api_user
   |
   +-- Performs approved application operations

reporting_user
   |
   +-- Reads approved reporting objects

migration_user
   |
   +-- Executes approved schema migrations
```

The application account should not own every table simply because it needs to insert and update data.

# 🗁 PostgreSQL Role Attributes

### 🖆 LOGIN

Allows a role to authenticate and establish database sessions.

```sql
CREATE ROLE app_user
LOGIN;
```

### 🖆 NOLOGIN

Prevents direct authentication.

```sql
CREATE ROLE app_permissions
NOLOGIN;
```

### 🖆 SUPERUSER

Grants extremely broad administrative authority.

```sql
ALTER ROLE admin_user
SUPERUSER;
```

A superuser bypasses many normal permission checks.

Use superuser access only for essential administrative operations.

### 🖆 CREATEDB

Allows a role to create databases.

```sql
ALTER ROLE database_admin
CREATEDB;
```

### 🖆 CREATEROLE

Allows a role to create, alter, and manage other roles within the applicable privilege boundaries.

```sql
ALTER ROLE role_manager
CREATEROLE;
```

This privilege should be tightly controlled.

### 🖆 REPLICATION

Allows a role to initiate replication-related connections and operations that require the replication attribute.

```sql
CREATE ROLE replication_user
WITH
    LOGIN
    REPLICATION
    PASSWORD 'managed-secret';
```

### 🖆 BYPASSRLS

Allows a role to bypass row-level security policies.

```sql
ALTER ROLE reporting_admin
BYPASSRLS;
```

This is a powerful attribute and should be restricted.

### 🖆 CONNECTION LIMIT

Controls the maximum number of concurrent connections for a role.

```sql
ALTER ROLE app_user
CONNECTION LIMIT 30;
```

A connection limit of `-1` means no role-specific connection limit.

The server's global connection limits and other resource controls still apply.

# 🗁 MySQL Users and Roles

### 🖆 MySQL Account Model

MySQL identifies accounts using a username and host combination.

For example:

```text
'app_user'@'localhost'
'app_user'@'10.0.0.%'
```

These are distinct account definitions.

The host component determines which client hosts can match the account.

### 🖆 Create a MySQL User

```sql
CREATE USER 'app_user'@'localhost'
IDENTIFIED BY 'managed-secret';
```

### 🖆 Create a Read-Only Role

```sql
CREATE ROLE 'app_readonly';
```

Grant privileges:

```sql
GRANT SELECT
ON app_db.*
TO 'app_readonly';
```

### 🖆 Create a Read-Write Role

```sql
CREATE ROLE 'app_readwrite';
```

Grant privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON app_db.*
TO 'app_readwrite';
```

### 🖆 Assign a Role to a User

```sql
GRANT 'app_readonly'
TO 'reporting_user'@'localhost';
```

Configure the default role:

```sql
SET DEFAULT ROLE 'app_readonly'
TO 'reporting_user'@'localhost';
```

Default roles are activated when the user connects.

The exact active-role behavior depends on the session configuration.

### 🖆 Activate a Role

```sql
SET ROLE 'app_readonly';
```

Activate all granted roles:

```sql
SET ROLE ALL;
```

### 🖆 Inspect Users and Roles

```sql
SELECT
    user,
    host,
    account_locked
FROM mysql.user;
```

List grants:

```sql
SHOW GRANTS
FOR 'app_user'@'localhost';
```

Inspect role definitions:

```sql
SELECT *
FROM mysql.roles_mapping;
```

Access to system tables and views depends on administrative privileges.

### 🖆 Modify a MySQL User

Change a password:

```sql
ALTER USER 'app_user'@'localhost'
IDENTIFIED BY 'new-managed-secret';
```

Lock an account:

```sql
ALTER USER 'app_user'@'localhost'
ACCOUNT LOCK;
```

Unlock an account:

```sql
ALTER USER 'app_user'@'localhost'
ACCOUNT UNLOCK;
```

### 🖆 Delete a MySQL User

```sql
DROP USER 'app_user'@'localhost';
```

Delete a role:

```sql
DROP ROLE 'app_readonly';
```

MySQL role membership and privilege dependencies should be reviewed before removing a role.

# 🗁 MongoDB Users and Roles

### 🖆 MongoDB User Model

MongoDB uses users and roles to control access to database resources.

A user can be assigned one or more roles.

Roles define privileges such as:

* Reading data.
* Writing data.
* Managing collections.
* Managing indexes.
* Managing users.
* Performing administrative operations.

MongoDB roles can be built-in or custom.

### 🖆 Create a MongoDB User

Example:

```javascript
use admin

db.createUser({
  user: "app_user",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "readWrite",
      db: "app_db"
    }
  ]
});
```

The `passwordPrompt()` helper allows the password to be entered interactively in supported MongoDB Shell workflows.

### 🖆 Built-In MongoDB Roles

Common built-in roles include:

| Role | Purpose |
| --- | --- |
| `read` | Read data from a database |
| `readWrite` | Read and modify data |
| `dbAdmin` | Perform database administration operations |
| `userAdmin` | Manage users and roles |
| `dbOwner` | Database ownership privileges |
| `readAnyDatabase` | Read data across databases, subject to role behavior |
| `readWriteAnyDatabase` | Read and write across databases |
| `clusterAdmin` | Perform cluster administration |
| `root` | Broad administrative privileges |

The scope and capabilities of built-in roles should be checked against the MongoDB version and deployment configuration.

### 🖆 Create a Custom MongoDB Role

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

This role grants the `find` action on the `users` collection in `app_db`.

### 🖆 Assign a Custom Role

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

### 🖆 Inspect MongoDB Users

```javascript
use admin

db.getUsers();
```

Inspect roles:

```javascript
db.getRoles({
  showPrivileges: true
});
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

### 🖆 Delete a MongoDB User

```javascript
db.dropUser("app_user");
```

User management commands must be executed against the appropriate authentication database and with sufficient privileges.

# 🗁 Redis Users and Roles

### 🖆 Redis ACL Model

Redis uses Access Control Lists (ACLs) to manage users and their permissions.

An ACL user can have restrictions on:

* Authentication.
* Commands.
* Key patterns.
* Pub/Sub channel patterns.
* Command categories.

Redis ACLs allow more granular access control than a single shared password.

### 🖆 Inspect Redis Users

```redis
ACL USERS
```

Inspect a user's configuration:

```redis
ACL GETUSER default
```

### 🖆 Create a Redis User

```redis
ACL SETUSER app_user on >strong-secret
```

This enables the user and configures a password.

### 🖆 Restrict Key Access

```redis
ACL SETUSER app_user ~app:*
```

The user can access keys matching the configured pattern, subject to command permissions.

### 🖆 Grant Command Permissions

```redis
ACL SETUSER app_user +@read +@write
```

This grants command categories.

For a more restricted application, explicitly allow only required commands:

```redis
ACL SETUSER app_user reset on >strong-secret \
  ~app:* \
  +get +set +del +exists +expire
```

The `reset` option clears previous ACL settings for that user before applying the new rules.

### 🖆 Remove Command Permissions

```redis
ACL SETUSER app_user -@dangerous
```

Redis ACL command categories can contain commands that are not needed by a particular application.

Review the effective user permissions rather than relying only on broad categories.

### 🖆 Disable a Redis User

```redis
ACL SETUSER app_user off
```

### 🖆 Delete a Redis User

```redis
ACL DELUSER app_user
```

### 🖆 Save ACL Configuration

Depending on the Redis configuration:

```redis
ACL SAVE
```

This saves ACL changes to the configured ACL file.

Redis users and ACL rules should be managed carefully, particularly in clustered or replicated environments.

# 🗁 User and Role Management Best Practices

### 🖆 Use Dedicated Accounts

Avoid using a single database account for every application and operational activity.

Prefer:

```text
api_user
reporting_user
migration_user
backup_user
monitoring_user
```

Each identity should have a defined responsibility.

### 🖆 Separate Login and Permission Roles

Where supported, separate login identities from reusable permission groups.

Example PostgreSQL structure:

```text
                 app_readonly
                      |
                      v
                reporting_user

                 app_readwrite
                      |
                      v
                   api_user

                  app_owner
                      |
                      v
              application objects
```

This separation makes permissions easier to maintain.

### 🖆 Avoid Shared Administrative Accounts

Individual accounts improve accountability.

Avoid sharing a single administrator username across multiple people or automated systems.

### 🖆 Restrict Privileged Attributes

Limit access to capabilities such as:

* SUPERUSER.
* CREATEDB.
* CREATEROLE.
* REPLICATION.
* BYPASSRLS.
* MySQL administrative privileges.
* MongoDB cluster administration roles.
* Redis administrative commands.

Grant these capabilities only when required.

### 🖆 Review Role Membership Regularly

A role membership can indirectly provide significant privileges.

Review:

* Direct role grants.
* Nested memberships.
* Inherited privileges.
* Administrative delegation.
* Default role activation.
* Ownership relationships.

Removing a direct permission is not sufficient if the same privilege is inherited through another role.

### 🖆 Use Account Lifecycle Management

Database accounts should follow a controlled lifecycle:

```text
Account Creation
       |
       v
Permission Assignment
       |
       v
Active Usage
       |
       v
Periodic Review
       |
       v
Access Modification
       |
       v
Account Deactivation
       |
       v
Account Removal
```

Remove obsolete accounts and revoke unused permissions.

### 🖆 Separate Development and Production Accounts

Do not reuse development database credentials in production.

Production accounts should have independently managed credentials, permissions, and access policies.

# 🗁 Practical Exercises

### 🖆 Exercise: PostgreSQL Role Architecture

Create the following roles:

```text
app_owner
app_readonly
app_readwrite
api_user
reporting_user
migration_user
```

Requirements:

* `app_owner` must not allow direct login.
* `app_readonly` must be a permission group.
* `app_readwrite` must be a permission group.
* `api_user` must receive application read-write permissions.
* `reporting_user` must receive read-only permissions.
* `migration_user` must be a separate deployment identity.

Create the appropriate memberships and verify the effective privileges.

### 🖆 Exercise: Inspect PostgreSQL Memberships

Run:

```sql
SELECT
    member.rolname AS member,
    granted.rolname AS granted_role,
    membership.admin_option
FROM pg_auth_members AS membership
JOIN pg_roles AS member
    ON member.oid = membership.member
JOIN pg_roles AS granted
    ON granted.oid = membership.roleid;
```

Identify which roles have access through membership.

### 🖆 Exercise: MySQL Role Management

1. Create a user named `reporting_user`.
2. Create a role named `reporting_role`.
3. Grant SELECT permissions on a reporting database.
4. Assign the role to the user.
5. Configure the role as the default role.
6. Connect using the user.
7. Verify that SELECT succeeds.
8. Verify that UPDATE is denied.

### 🖆 Exercise: MongoDB User Management

1. Create a user with read-only access to one database.
2. Create a custom role with access to one collection.
3. Assign the custom role to a user.
4. Inspect effective role privileges.
5. Revoke the custom role.
6. Verify that the restricted access is no longer available.

### 🖆 Exercise: Redis ACL Management

1. Create an application user.
2. Restrict access to `app:*` keys.
3. Allow only the required commands.
4. Test permitted operations.
5. Test a command that should be denied.
6. Disable the user.
7. Verify the user's ACL configuration.

# 🗁 Knowledge Check

1. What is a database user?
2. What is a database role?
3. How does PostgreSQL represent users and roles?
4. What is the difference between a login role and a non-login role?
5. Why are permission groups useful?
6. What is role inheritance?
7. What is the purpose of `GRANT`?
8. What is the purpose of `REVOKE`?
9. What is the difference between ownership and ordinary object privileges?
10. What does PostgreSQL `NOLOGIN` mean?
11. What does PostgreSQL `CREATEDB` allow?
12. Why should `SUPERUSER` be restricted?
13. How does MySQL identify an account?
14. What is a MySQL default role?
15. What are MongoDB built-in roles?
16. What is a MongoDB custom role?
17. What are Redis ACLs?
18. How can Redis restrict access to key patterns?
19. Why should applications use dedicated database accounts?
20. Why should role memberships be reviewed regularly?

# 🗁 Key Takeaways

* Database users represent identities that access database systems.
* Roles organize identities and permissions.
* PostgreSQL implements users and roles through a unified role system.
* MySQL separates user accounts from permission roles.
* MongoDB uses built-in and custom roles to manage privileges.
* Redis uses ACL users with command, key, and channel restrictions.
* Role membership can provide privileges indirectly.
* Object ownership is different from ordinary access permissions.
* Administrative attributes should be restricted.
* Applications should use dedicated accounts with narrowly scoped privileges.
* Account creation, review, deactivation, and removal should follow a controlled lifecycle.

# 🗁 Further Reading

* [PostgreSQL Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
* [PostgreSQL CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html)
* [PostgreSQL GRANT](https://www.postgresql.org/docs/current/sql-grant.html)
* [PostgreSQL Role Membership](https://www.postgresql.org/docs/current/role-membership.html)
* [MySQL Account Management](https://dev.mysql.com/doc/refman/8.4/en/user-account-management.html)
* [MySQL Roles](https://dev.mysql.com/doc/refman/8.4/en/roles.html)
* [MongoDB User Management](https://www.mongodb.com/docs/manual/core/security-users/)
* [MongoDB Role-Based Access Control](https://www.mongodb.com/docs/manual/core/authorization/)
* [Redis ACL Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)

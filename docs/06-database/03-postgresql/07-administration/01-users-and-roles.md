# PostgreSQL Users and Roles

PostgreSQL uses a role-based authentication and authorization system to manage database access.

A **role** represents an identity that can own database objects, receive privileges, and connect to a PostgreSQL server when configured with the appropriate attributes.

PostgreSQL uses roles for both individual users and groups.

Unlike some database systems, PostgreSQL does not maintain completely separate concepts for users and groups. Both are implemented using roles.

Understanding users and roles is essential for database security, access management, application isolation, and administration.

# 🗁 What Is a PostgreSQL Role?

A role is a database-level identity that can have different attributes and permissions.

A role can:

* Connect to a database.
* Own databases and other database objects.
* Create schemas and tables.
* Read and modify data.
* Create other roles when granted the appropriate authority.
* Grant privileges to other roles.
* Inherit privileges from other roles.
* Act as another role when permitted.

Roles are managed at the PostgreSQL cluster level.

This means a role created in one database is available across databases within the same PostgreSQL cluster.

# 🗁 Users vs Groups vs Roles

PostgreSQL represents users and groups using the same role system.

**User Role**

A role with the LOGIN attribute can authenticate and establish a database connection.

**Group Role**

A role without LOGIN can be used to organize privileges and membership.

**Role**

The general PostgreSQL identity that supports ownership, permissions, authentication attributes, and membership.

Example:

```sql
CREATE ROLE app_user LOGIN PASSWORD 'strong_password';

CREATE ROLE developers NOLOGIN;
```

Here:

* `app_user` is a login role.
* `developers` is a group-style role.

PostgreSQL does not require a special GROUP keyword to create a group role.

# 🗁 Inspect Existing Roles

Use the PostgreSQL catalog view:

```sql
SELECT
    rolname,
    rolsuper,
    rolinherit,
    rolcreaterole,
    rolcreatedb,
    rolcanlogin,
    rolreplication,
    rolbypassrls
FROM pg_roles
ORDER BY rolname;
```

Important columns:

| Column | Description |
|---|---|
| `rolname` | Role name |
| `rolsuper` | Superuser privilege |
| `rolinherit` | Whether privileges are inherited automatically |
| `rolcreaterole` | Permission to create and manage roles |
| `rolcreatedb` | Permission to create databases |
| `rolcanlogin` | Whether the role can log in |
| `rolreplication` | Permission to initiate replication connections and operations |
| `rolbypassrls` | Whether the role bypasses row-level security |

You can also inspect roles through the PSQL meta-command:

```sql
\du
```

Display additional role information:

```sql
\du+
```

# 🗁 Create a Role

Use CREATE ROLE to create a new role.

Basic syntax:

```sql
CREATE ROLE role_name;
```

Example:

```sql
CREATE ROLE developer;
```

This creates a role without login permission.

To create a login role:

```sql
CREATE ROLE developer
LOGIN;
```

To create a login role with a password:

```sql
CREATE ROLE developer
LOGIN
PASSWORD 'strong_password';
```

A password configured in PostgreSQL is used for password authentication when the applicable authentication configuration permits it.

Creating a password does not automatically guarantee that the role can connect. Database connection privileges and `pg_hba.conf` authentication rules must also permit the connection.

# 🗁 CREATE USER

PostgreSQL supports CREATE USER as a convenient alternative to CREATE ROLE.

Example:

```sql
CREATE USER app_user
WITH PASSWORD 'strong_password';
```

CREATE USER automatically gives the role LOGIN.

The following statements are effectively equivalent:

```sql
CREATE USER app_user
PASSWORD 'strong_password';
```

```sql
CREATE ROLE app_user
LOGIN
PASSWORD 'strong_password';
```

CREATE USER is convenient when creating individual login identities.

CREATE ROLE is more general and supports both login and non-login roles.

# 🗁 Create a Group Role

A group-style role is generally created without LOGIN.

Example:

```sql
CREATE ROLE read_only;
```

Another example:

```sql
CREATE ROLE developers;
```

These roles can receive privileges and membership from other roles.

Users can then become members of these group roles.

This makes permission management easier because privileges can be assigned to groups rather than individually to every user.

# 🗁 Role Attributes

PostgreSQL supports several important role attributes.

**LOGIN**

Allows a role to authenticate and establish a connection.

```sql
CREATE ROLE app_user LOGIN;
```

**NOLOGIN**

Prevents the role from logging in.

```sql
CREATE ROLE developers NOLOGIN;
```

**SUPERUSER**

Grants unrestricted administrative privileges.

```sql
CREATE ROLE database_admin SUPERUSER LOGIN;
```

A superuser bypasses nearly all database permission checks.

Use this attribute only for trusted administrative identities.

**NOSUPERUSER**

Creates a role without superuser privileges.

```sql
CREATE ROLE app_user NOSUPERUSER;
```

**CREATEDB**

Allows a role to create databases.

```sql
CREATE ROLE database_creator CREATEDB;
```

**NOCREATEDB**

Prevents database creation.

```sql
CREATE ROLE app_user NOCREATEDB;
```

**CREATEROLE**

Allows a role to create, alter, and drop roles within the authority granted to it.

```sql
CREATE ROLE role_manager CREATEROLE;
```

CREATEROLE does not make a role equivalent to a superuser. The ability to administer other roles is subject to PostgreSQL's role-management restrictions and granted membership options.

**NOCREATEROLE**

Prevents role administration through the CREATEROLE attribute.

```sql
CREATE ROLE app_user NOCREATEROLE;
```

**REPLICATION**

Allows a role to initiate replication-related connections and operations.

```sql
CREATE ROLE replication_user
LOGIN
REPLICATION
PASSWORD 'replication_password';
```

**NOREPLICATION**

Disables the replication attribute.

```sql
CREATE ROLE app_user NOREPLICATION;
```

**BYPASSRLS**

Allows a role to bypass row-level security policies.

```sql
CREATE ROLE reporting_admin BYPASSRLS;
```

This is a powerful attribute and should be assigned carefully.

**NOBYPASSRLS**

Prevents bypassing row-level security through this attribute.

```sql
CREATE ROLE app_user NOBYPASSRLS;
```

**INHERIT and NOINHERIT**

These attributes influence how role membership privileges are inherited.

```sql
CREATE ROLE developer INHERIT;
```

```sql
CREATE ROLE developer NOINHERIT;
```

Modern PostgreSQL also supports inheritance behavior configured on individual role memberships using membership options.

The role-level INHERIT attribute controls the default inheritance behavior for memberships without an explicit membership setting.

# 🗁 Inspect Role Attributes

Use `pg_roles`:

```sql
SELECT
    rolname,
    rolsuper,
    rolinherit,
    rolcreaterole,
    rolcreatedb,
    rolcanlogin,
    rolreplication,
    rolbypassrls,
    rolconnlimit,
    rolvaliduntil
FROM pg_roles;
```

This is useful when auditing role configuration.

# 🗁 Role Passwords

Create a role with a password:

```sql
CREATE ROLE app_user
LOGIN
PASSWORD 'strong_password';
```

Change an existing role's password:

```sql
ALTER ROLE app_user
PASSWORD 'new_strong_password';
```

Remove the password:

```sql
ALTER ROLE app_user
PASSWORD NULL;
```

A role without a password may still authenticate through other configured methods, depending on `pg_hba.conf`.

Inspect password expiration:

```sql
SELECT
    rolname,
    rolvaliduntil
FROM pg_roles;
```

Set password expiration:

```sql
ALTER ROLE app_user
VALID UNTIL '2027-12-31';
```

Remove password expiration:

```sql
ALTER ROLE app_user
VALID UNTIL 'infinity';
```

Password expiration controls password validity for password-based authentication. It does not independently disable every possible authentication method.

# 🗁 Password Encryption

PostgreSQL supports password storage using authentication-compatible password verifiers.

Inspect the current password encryption setting:

```sql
SHOW password_encryption;
```

A common configuration is:

```text
scram-sha-256
```

SCRAM-SHA-256 is PostgreSQL's recommended password authentication mechanism over the older MD5 method.

Example:

```sql
SET password_encryption = 'scram-sha-256';

ALTER ROLE app_user
PASSWORD 'new_strong_password';
```

The password verifier is generated according to the active password encryption setting when the password is assigned.

Changing the configuration does not automatically convert previously stored password verifiers.

# 🗁 Connection Limits

PostgreSQL supports connection limits for individual roles.

Example:

```sql
CREATE ROLE app_user
LOGIN
CONNECTION LIMIT 10;
```

This limits the number of concurrent connections permitted for the role.

Update an existing role:

```sql
ALTER ROLE app_user
CONNECTION LIMIT 20;
```

Remove the role-specific limit:

```sql
ALTER ROLE app_user
CONNECTION LIMIT -1;
```

A connection limit of `-1` means no role-specific connection limit.

The PostgreSQL server's overall connection configuration still applies.

# 🗁 ALTER ROLE

ALTER ROLE modifies an existing role's attributes.

Basic syntax:

```sql
ALTER ROLE role_name
WITH role_options;
```

Enable login:

```sql
ALTER ROLE developer
LOGIN;
```

Disable login:

```sql
ALTER ROLE developer
NOLOGIN;
```

Grant database creation capability:

```sql
ALTER ROLE developer
CREATEDB;
```

Remove database creation capability:

```sql
ALTER ROLE developer
NOCREATEDB;
```

Change a password:

```sql
ALTER ROLE developer
PASSWORD 'new_password';
```

Set multiple attributes:

```sql
ALTER ROLE developer
LOGIN
NOCREATEDB
NOCREATEROLE
NOSUPERUSER;
```

# 🗁 ALTER USER

ALTER USER is another PostgreSQL command for modifying roles.

Example:

```sql
ALTER USER app_user
PASSWORD 'new_password';
```

ALTER USER is effectively an alternative spelling of ALTER ROLE for this purpose.

Use ALTER ROLE when working with general PostgreSQL role management.

# 🗁 Role Membership

Role membership allows one role to receive privileges associated with another role.

Example:

```sql
CREATE ROLE developers NOLOGIN;

CREATE ROLE alice LOGIN
PASSWORD 'strong_password';

GRANT developers TO alice;
```

Alice is now a member of the developers role.

The developers role can receive privileges:

```sql
GRANT CONNECT ON DATABASE company_db
TO developers;
```

```sql
GRANT USAGE ON SCHEMA public
TO developers;
```

```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA public
TO developers;
```

Alice can receive these privileges through the developers membership when the membership inheritance behavior permits it.

# 🗁 Membership Options

PostgreSQL supports options on role memberships.

**INHERIT**

Allows the member to automatically use privileges of the granted role.

```sql
GRANT developers TO alice
WITH INHERIT TRUE;
```

**SET**

Allows the member to use SET ROLE to assume the granted role.

```sql
GRANT developers TO alice
WITH SET TRUE;
```

**ADMIN**

Allows the member to grant membership in the role to other roles, subject to applicable restrictions.

```sql
GRANT developers TO alice
WITH ADMIN TRUE;
```

These membership options are distinct.

For example, a membership can permit SET ROLE without automatically inheriting privileges.

The available syntax and membership behavior depend on the PostgreSQL version. PostgreSQL 16 introduced the modern per-membership INHERIT, SET, and ADMIN options.

# 🗁 SET ROLE

SET ROLE changes the current effective role for the current session.

Example:

```sql
SET ROLE developers;
```

Inspect the current effective role:

```sql
SELECT CURRENT_ROLE;
```

Return to the original session role:

```sql
RESET ROLE;
```

SET ROLE is useful when an administrator or application needs to operate with a specific role's permissions.

A role must have the appropriate membership and SET option to assume another role.

# 🗁 CURRENT_USER and SESSION_USER

PostgreSQL provides two important identity functions.

**CURRENT_USER**

Returns the current effective database role.

```sql
SELECT CURRENT_USER;
```

**SESSION_USER**

Returns the original authenticated session role.

```sql
SELECT SESSION_USER;
```

Example:

```sql
SELECT
    SESSION_USER,
    CURRENT_USER;
```

After SET ROLE, the values can differ.

This distinction is important for auditing and permission-sensitive application logic.

# 🗁 Role Membership Inspection

Inspect membership relationships:

```sql
SELECT
    member_role.rolname AS member,
    granted_role.rolname AS granted_role
FROM pg_auth_members AS m
JOIN pg_roles AS member_role
    ON member_role.oid = m.member
JOIN pg_roles AS granted_role
    ON granted_role.oid = m.roleid
ORDER BY member, granted_role;
```

This shows which roles are members of other roles.

Inspect membership details:

```sql
SELECT
    member_role.rolname AS member,
    granted_role.rolname AS granted_role,
    m.admin_option,
    m.inherit_option,
    m.set_option
FROM pg_auth_members AS m
JOIN pg_roles AS member_role
    ON member_role.oid = m.member
JOIN pg_roles AS granted_role
    ON granted_role.oid = m.roleid
ORDER BY member, granted_role;
```

The `inherit_option` and `set_option` columns are available in modern PostgreSQL versions.

# 🗁 Role Settings

PostgreSQL allows configuration settings to be assigned to individual roles.

Example:

```sql
ALTER ROLE app_user
SET statement_timeout = '30s';
```

This sets a default statement timeout for new sessions established by the role.

Assign multiple settings:

```sql
ALTER ROLE app_user
SET work_mem = '16MB';

ALTER ROLE app_user
SET timezone = 'UTC';
```

Inspect role-specific settings:

```sql
SELECT
    rolname,
    rolconfig
FROM pg_roles
WHERE rolconfig IS NOT NULL;
```

Remove a role-specific setting:

```sql
ALTER ROLE app_user
RESET statement_timeout;
```

Remove all role-specific settings:

```sql
ALTER ROLE app_user
RESET ALL;
```

Role-specific settings are applied when a new session starts. Changing them does not automatically modify already established sessions.

# 🗁 Database-Specific Role Settings

You can configure settings for a role only when it connects to a particular database.

Example:

```sql
ALTER ROLE app_user
IN DATABASE company_db
SET search_path = app, public;
```

Another example:

```sql
ALTER ROLE reporting_user
IN DATABASE analytics_db
SET statement_timeout = '60s';
```

Inspect database-specific settings:

```sql
SELECT
    d.datname,
    r.rolname,
    s.setconfig
FROM pg_db_role_setting AS s
LEFT JOIN pg_database AS d
    ON d.oid = s.setdatabase
LEFT JOIN pg_roles AS r
    ON r.oid = s.setrole;
```

This is useful when the same role connects to multiple databases with different configuration requirements.

# 🗁 Rename a Role

Use ALTER ROLE to change a role name.

Example:

```sql
ALTER ROLE old_developer
RENAME TO new_developer;
```

Renaming a role does not automatically change unrelated application configuration, connection strings, or external authentication systems.

# 🗁 DROP ROLE

Remove a role:

```sql
DROP ROLE developer;
```

A role cannot normally be dropped while it still owns database objects or has privileges that prevent removal.

Before deleting a role, inspect its ownership and dependencies.

For example:

```sql
REASSIGN OWNED BY old_user TO new_owner;
```

This reassigns objects owned by the specified role in the current database.

Then:

```sql
DROP OWNED BY old_user;
```

This removes privileges and objects owned by the specified role in the current database, subject to the command's behavior and dependencies.

Finally:

```sql
DROP ROLE old_user;
```

Ownership and privileges may exist in multiple databases. Administrative cleanup must account for each relevant database before the role can be removed.

# 🗁 DROP OWNED vs REASSIGN OWNED

These commands have different responsibilities.

**REASSIGN OWNED**

```sql
REASSIGN OWNED BY old_user TO new_owner;
```

Transfers ownership of objects owned by the old role in the current database and applicable shared objects.

**DROP OWNED**

```sql
DROP OWNED BY old_user;
```

Drops objects owned by the role in the current database and revokes privileges granted by the role on objects in that database.

It can also revoke privileges granted to the role on objects owned by others.

Use these commands carefully because DROP OWNED can remove database objects.

# 🗁 PostgreSQL Role Naming and Design

A practical role structure separates application login identities from privilege groups.

Example:

```text
company_db
    |
    +-- app_runtime
    |       |
    |       +-- app_user
    |       +-- background_worker
    |
    +-- app_readonly
    |       |
    |       +-- reporting_user
    |
    +-- database_admin
            |
            +-- db_operator
```

Create group roles:

```sql
CREATE ROLE app_runtime NOLOGIN;
CREATE ROLE app_readonly NOLOGIN;
```

Create login roles:

```sql
CREATE ROLE app_user
LOGIN
PASSWORD 'application_password';

CREATE ROLE reporting_user
LOGIN
PASSWORD 'reporting_password';
```

Assign memberships:

```sql
GRANT app_runtime TO app_user;

GRANT app_readonly TO reporting_user;
```

Then grant privileges to the group roles rather than repeating the same privileges for every login.

This structure makes access management more maintainable.

# 🗁 Role Security Best Practices

* Create separate login roles for applications and individual administrators.
* Use NOLOGIN roles to organize privileges.
* Avoid granting SUPERUSER to application accounts.
* Follow the principle of least privilege.
* Use SCRAM-SHA-256 for password authentication.
* Use strong, unique passwords.
* Avoid sharing database login credentials between unrelated services.
* Configure connection permissions separately from object privileges.
* Review role memberships regularly.
* Restrict CREATEROLE and CREATEDB.
* Grant BYPASSRLS only when explicitly required.
* Use connection pooling for applications with many clients.
* Monitor inactive and unexpected database sessions.
* Remove obsolete roles after carefully handling ownership and grants.
* Use role-specific settings when different applications need different defaults.
* Keep database roles and external identity management systems synchronized.

# 🗁 Practical Exercises

**Exercise: Create Users and Group Roles**

* Create a `developers` NOLOGIN role.
* Create two login roles.
* Add both users to the developers role.
* Inspect membership using `pg_auth_members`.
* Verify the users' login attributes.

**Exercise: Role Attributes**

* Create a role with LOGIN.
* Create a role with CREATEDB.
* Create a role with CREATEROLE.
* Inspect all attributes using `pg_roles`.
* Modify attributes using ALTER ROLE.

**Exercise: Password Management**

* Create a login role with a password.
* Inspect the `password_encryption` setting.
* Change the password.
* Configure password expiration.
* Verify the role configuration.

**Exercise: Role Membership**

* Create a read-only group role.
* Grant SELECT privileges to it.
* Create a reporting login role.
* Grant membership.
* Verify that the user receives the expected privileges.
* Test SET ROLE and RESET ROLE.

**Exercise: Role Settings**

* Assign a statement timeout to a role.
* Configure a role-specific search_path.
* Open a new database session.
* Inspect the applied settings.
* Remove the custom settings.

**Exercise: Role Cleanup**

* Create a test role.
* Make it the owner of a test table.
* Attempt to drop the role.
* Reassign ownership.
* Remove remaining grants.
* Drop the role successfully.

**Exercise: Role Security Audit**

* List all login roles.
* Identify superusers.
* Identify roles with CREATEDB or CREATEROLE.
* Review BYPASSRLS permissions.
* Inspect role memberships.
* Identify roles that no longer need access.

# 🗁 Knowledge Check

* What is a PostgreSQL role?
* How are users and groups represented in PostgreSQL?
* What is the difference between LOGIN and NOLOGIN?
* What does SUPERUSER allow?
* What is the purpose of CREATEDB?
* What does CREATEROLE permit?
* What is the REPLICATION attribute?
* What does BYPASSRLS do?
* What is the difference between CREATE USER and CREATE ROLE?
* How can you inspect existing roles?
* How can you change a role's password?
* What does VALID UNTIL control?
* What is role membership?
* What is the purpose of INHERIT?
* What does SET ROLE do?
* What is the difference between CURRENT_USER and SESSION_USER?
* What are INHERIT, SET, and ADMIN membership options?
* How can role-specific configuration settings be assigned?
* What is the difference between REASSIGN OWNED and DROP OWNED?
* Why should application accounts avoid SUPERUSER privileges?

# 🗁 Key Takeaways

* PostgreSQL uses one unified role system for users and groups.
* LOGIN determines whether a role can establish a database connection.
* NOLOGIN roles are useful for organizing shared privileges.
* Role attributes control administrative capabilities.
* Membership allows privileges to be organized and reused.
* INHERIT and SET control different aspects of role membership.
* CURRENT_USER and SESSION_USER identify effective and original session identities.
* Roles can have individual and database-specific configuration settings.
* Removing a role requires handling its ownership and privilege dependencies.
* A well-designed role structure improves security and maintainability.

# 🗁 Further Reading

* [PostgreSQL Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
* [PostgreSQL CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html)
* [PostgreSQL ALTER ROLE](https://www.postgresql.org/docs/current/sql-alterrole.html)
* [PostgreSQL DROP ROLE](https://www.postgresql.org/docs/current/sql-droprole.html)
* [PostgreSQL Role Membership](https://www.postgresql.org/docs/current/role-membership.html)
* [PostgreSQL Password Authentication](https://www.postgresql.org/docs/current/auth-password.html)
* [PostgreSQL System Catalogs](https://www.postgresql.org/docs/current/catalogs.html)

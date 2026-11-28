# Least Privilege

The **principle of least privilege (PoLP)** is a security principle that requires every user, application, service, and process to receive only the permissions necessary to perform its assigned responsibilities.

In database systems, least privilege means limiting access to databases, schemas, tables, rows, columns, stored procedures, and administrative operations according to actual application requirements.

The objective is to reduce the impact of compromised credentials, application vulnerabilities, accidental operations, and malicious activity.

# 🗁 Why Least Privilege Matters

Consider an application that only needs to retrieve customer records.

If its database account has full administrative privileges, a compromised application could potentially:

* Delete entire tables.
* Modify database schemas.
* Create privileged users.
* Access unrelated databases.
* Export sensitive information.
* Disable security controls.

If the application account has only the required `SELECT` permission, its potential impact is significantly reduced.

Least privilege provides several security benefits:

* **Reduced attack surface:** Fewer available operations mean fewer opportunities for abuse.
* **Limited damage:** Compromised credentials have restricted capabilities.
* **Better accountability:** Permissions reflect specific responsibilities.
* **Regulatory compliance:** Supports access-control requirements.
* **Safer development:** Prevents applications from performing unnecessary administrative operations.

# 🗁 Core Principles

**Grant only necessary permissions**

Do not grant privileges simply because they might be useful later.

**Use separate accounts for separate responsibilities**

An application should not share credentials with database administrators, developers, or reporting services.

**Prefer role-based access control**

Assign permissions to roles and associate users with appropriate roles rather than granting privileges individually.

**Avoid administrative accounts in applications**

Applications should never normally connect using database superuser or root accounts.

**Review permissions regularly**

Remove privileges when they are no longer required.

**Separate human and machine identities**

Developers, administrators, background workers, APIs, and reporting services should have distinct database identities where practical.

# 🗁 Permission Design by Responsibility

A typical application may require several different database roles.

| Role | Typical permissions |
| --- | --- |
| Application runtime | Required SELECT, INSERT, UPDATE, DELETE |
| Reporting service | SELECT on reporting data |
| Migration account | CREATE, ALTER, DROP and migration-related privileges |
| Database administrator | Administrative operations |
| Backup service | Required backup and replication privileges |
| Read-only analyst | SELECT on approved datasets |

The important distinction is that application runtime permissions should not automatically include migration or administrative privileges.

# 🗁 PostgreSQL Least Privilege

PostgreSQL supports granular privileges through roles, schemas, tables, sequences, functions, and other database objects.

**Create dedicated roles**

```sql
CREATE ROLE app_runtime
    LOGIN
    PASSWORD 'replace-with-secret';

CREATE ROLE app_readonly
    LOGIN
    PASSWORD 'replace-with-secret';

CREATE ROLE app_migrator
    LOGIN
    PASSWORD 'replace-with-secret';
```

For production environments, use securely managed credentials rather than embedding passwords in SQL scripts.

**Grant database connection access**

```sql
GRANT CONNECT ON DATABASE app_db TO app_runtime;
GRANT CONNECT ON DATABASE app_db TO app_readonly;
GRANT CONNECT ON DATABASE app_db TO app_migrator;
```

**Restrict schema access**

```sql
GRANT USAGE ON SCHEMA public TO app_runtime;
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT USAGE, CREATE ON SCHEMA public TO app_migrator;
```

The runtime role receives schema usage but not permission to create objects.

**Grant table permissions**

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_runtime;

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO app_readonly;
```

The migration role should receive only the ownership or object-management capabilities required by the migration process. PostgreSQL object ownership is distinct from ordinary object privileges.

**Grant sequence permissions**

PostgreSQL sequences are separate database objects.

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO app_runtime;
```

This allows common sequence operations used by identity and serial-backed columns.

**Configure privileges for future objects**

Existing-object grants do not automatically apply to newly created objects.

For example, if `app_migrator` creates future tables:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_migrator
IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO app_runtime;
```

For future sequences:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_migrator
IN SCHEMA public
GRANT USAGE, SELECT
ON SEQUENCES TO app_runtime;
```

Default privileges apply to objects subsequently created by the specified owner role. They do not automatically apply to objects created by other roles.

**Inspect granted privileges**

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type
FROM information_schema.role_table_grants
WHERE table_schema = 'public'
ORDER BY grantee, table_name;
```

Inspect role attributes:

```sql
SELECT
    rolname,
    rolsuper,
    rolcreatedb,
    rolcreaterole,
    rolreplication,
    rolcanlogin
FROM pg_roles
ORDER BY rolname;
```

# 🗁 PostgreSQL Row-Level Security

Sometimes table-level permissions are not sufficiently granular.

For example, a multi-tenant application may allow each tenant to access only its own records.

PostgreSQL Row-Level Security (RLS) provides policies that control which rows a database role can read or modify.

**Enable RLS**

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
```

**Create a tenant isolation policy**

Assume the application sets a transaction-local tenant identifier:

```sql
CREATE POLICY tenant_orders_policy
ON orders
USING (
    tenant_id =
    current_setting('app.tenant_id', true)::uuid
)
WITH CHECK (
    tenant_id =
    current_setting('app.tenant_id', true)::uuid
);
```

Set the tenant context inside a transaction:

```sql
BEGIN;

SET LOCAL app.tenant_id =
    '11111111-1111-1111-1111-111111111111';

SELECT *
FROM orders;

COMMIT;
```

Important considerations:

* `USING` controls which existing rows can be accessed or targeted.
* `WITH CHECK` controls which rows can be inserted or produced by updates.
* When RLS is enabled and no applicable policy permits access, ordinary roles are denied access by default.
* Table owners normally bypass RLS unless `FORCE ROW LEVEL SECURITY` is enabled.
* Superusers and roles with `BYPASSRLS` bypass RLS.
* A tenant identifier supplied by an untrusted client must not be treated as trustworthy authorization context.

RLS is an additional database enforcement layer, not a replacement for application authentication and authorization.

# 🗁 MySQL Least Privilege

MySQL supports account-level and database-object-level privileges.

**Create dedicated accounts**

```sql
CREATE USER 'app_runtime'@'10.%'
IDENTIFIED BY 'replace-with-secret';

CREATE USER 'app_readonly'@'10.%'
IDENTIFIED BY 'replace-with-secret';

CREATE USER 'app_migrator'@'10.%'
IDENTIFIED BY 'replace-with-secret';
```

The host component should match the actual application network and connection requirements.

**Grant runtime permissions**

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON app_db.*
TO 'app_runtime'@'10.%';
```

**Grant reporting permissions**

```sql
GRANT SELECT
ON app_db.*
TO 'app_readonly'@'10.%';
```

**Grant migration permissions**

```sql
GRANT CREATE, ALTER, DROP, INDEX
ON app_db.*
TO 'app_migrator'@'10.%';
```

These grants are examples. A migration account may require additional privileges depending on the migration framework and schema operations.

**Inspect account privileges**

```sql
SHOW GRANTS FOR 'app_runtime'@'10.%';
```

**Remove unnecessary privileges**

```sql
REVOKE DELETE
ON app_db.*
FROM 'app_runtime'@'10.%';
```

MySQL privileges can be granted at global, database, table, column, and routine levels. Prefer the narrowest scope that supports the required operation.

# 🗁 MongoDB Least Privilege

MongoDB uses role-based access control.

A user can receive built-in roles or custom roles with specific privileges.

**Create a read-only application user**

```javascript
use admin

db.createUser({
  user: "reporting_user",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "read",
      db: "app_db"
    }
  ]
});
```

**Create a restricted application role**

```javascript
use app_db

db.createRole({
  role: "orderReader",
  privileges: [
    {
      resource: {
        db: "app_db",
        collection: "orders"
      },
      actions: ["find"]
    }
  ],
  roles: []
});
```

Create a user with that role:

```javascript
use admin

db.createUser({
  user: "order_service",
  pwd: passwordPrompt(),
  roles: [
    {
      role: "orderReader",
      db: "app_db"
    }
  ]
});
```

This custom role grants the `find` action on the `orders` collection in `app_db`.

**Inspect user privileges**

```javascript
use admin

db.getUser("order_service", {
  showPrivileges: true
});
```

MongoDB privileges can be scoped to databases, collections, or cluster resources depending on the action.

# 🗁 Redis Least Privilege

Redis ACLs support restrictions on commands, key patterns, and Pub/Sub channels.

A service that only needs to access cache keys under `cache:*` should not receive unrestricted access to every Redis key.

**Create a restricted user**

```redis
ACL SETUSER cache_reader reset on >replace-with-secret ~cache:* +get +mget +exists
```

This example allows the user to:

* Authenticate with a password.
* Access keys matching `cache:*`.
* Execute `GET`, `MGET`, and `EXISTS`.

A service that writes cache entries might require additional commands:

```redis
ACL SETUSER cache_writer +set +del +expire +ttl
```

The second command modifies the existing user's command permissions.

Redis ACL rules are cumulative unless reset. A complete production ACL should be designed around the actual commands, key patterns, channels, and connection behavior used by the service.

Inspect a user's ACL:

```redis
ACL GETUSER cache_reader
```

Test command permissions:

```redis
ACL DRYRUN cache_reader GET cache:customer:101
```

# 🗁 Application Architecture and Least Privilege

Least privilege should be reflected in application architecture, not just database configuration.

Consider an application with the following services:

```text
                    Application
                         |
          +--------------+--------------+
          |              |              |
       REST API      Background       Reports
                      Worker
          |              |              |
          v              v              v
     app_runtime     job_runtime    report_reader
          |              |              |
          v              v              v
       Database       Database        Database
```

Each service uses its own database identity.

For example:

| Service | Database access |
| --- | --- |
| REST API | Read and modify application records |
| Background worker | Access job-related tables |
| Reporting service | Read approved reporting views |
| Migration pipeline | Perform schema changes |

This separation prevents a vulnerability in one service from automatically providing access to every database operation.

# 🗁 Separate Runtime and Migration Credentials

A common mistake is using the same database account for application runtime and schema migrations.

This creates unnecessary privileges in the production application.

A better deployment model separates the two operations.

**Runtime configuration**

```env
DATABASE_URL=postgresql://app_runtime:secret@db:5432/app_db
```

**Migration configuration**

```env
MIGRATION_DATABASE_URL=postgresql://app_migrator:secret@db:5432/app_db
```

The migration credential should be available only to the deployment or migration process that needs it.

The application runtime process should not be able to retrieve the migration credential.

# 🗁 Avoid Shared Database Accounts

Sharing a database account across multiple applications or services creates several problems:

* Difficult attribution of database activity.
* Larger impact when credentials are compromised.
* Difficult permission management.
* Risky credential rotation.
* Unclear ownership of database access.

Use separate identities for independently deployed services whenever practical.

A useful naming convention is:

```text
api_runtime
worker_runtime
reporting_readonly
migration_service
backup_service
```

The names should identify responsibility rather than an individual developer or deployment machine.

# 🗁 Permission Auditing

Least privilege is not a one-time configuration task. Permissions should be reviewed continuously.

A permission audit should identify:

* Users with unnecessary administrative privileges.
* Application accounts with schema modification permissions.
* Unused database accounts.
* Broad wildcard grants.
* Unnecessary access to sensitive tables.
* Stale role memberships.
* Accounts that allow unexpected remote connections.
* Credentials shared across unrelated services.

**PostgreSQL audit examples**

List login roles:

```sql
SELECT
    rolname,
    rolsuper,
    rolcreaterole,
    rolcreatedb,
    rolcanlogin
FROM pg_roles
WHERE rolcanlogin = true;
```

Inspect database privileges:

```sql
SELECT
    datname,
    datacl
FROM pg_database
ORDER BY datname;
```

Inspect role memberships:

```sql
SELECT
    member.rolname AS member,
    granted.rolname AS granted_role
FROM pg_auth_members m
JOIN pg_roles member
    ON member.oid = m.member
JOIN pg_roles granted
    ON granted.oid = m.roleid;
```

# 🗁 Common Least Privilege Mistakes

**Using superuser credentials in applications**

Application accounts should not receive superuser privileges merely to avoid permission errors.

**Granting ALL PRIVILEGES**

Broad grants can give an application more control than it needs.

**Using one account for every service**

A shared identity makes auditing and access isolation difficult.

**Ignoring future objects**

PostgreSQL default privileges and other database-specific mechanisms must be considered when new tables, sequences, or routines are created.

**Granting privileges at overly broad scopes**

A permission on an entire database or server may be unnecessary when a table-level or schema-level grant is sufficient.

**Forgetting role inheritance**

Membership in another role can provide indirect privileges. Audits must account for inherited permissions, not just direct grants.

**Treating read-only access as harmless**

Read access can expose confidential information. Restrict sensitive columns, rows, and datasets as necessary.

**Failing to test permission boundaries**

A role should be tested for both permitted and prohibited operations.

# 🗁 Testing Least Privilege

A good permission test verifies that a service can perform its required operations while being denied unrelated operations.

For example, test a PostgreSQL runtime role:

```sql
SET ROLE app_runtime;

-- Expected: success
SELECT *
FROM customers
LIMIT 5;

-- Expected: success if INSERT was granted
INSERT INTO customers (name)
VALUES ('Example Customer');

-- Expected: failure if CREATE was not granted
CREATE TABLE unauthorized_table (
    id integer
);

RESET ROLE;
```

Run permission tests in a controlled test environment or transaction that can be rolled back.

Example using a transaction:

```sql
BEGIN;

SET LOCAL ROLE app_runtime;

SELECT *
FROM customers
LIMIT 5;

INSERT INTO customers (name)
VALUES ('Temporary Customer');

ROLLBACK;
```

A failed permission test is not necessarily a problem. It may demonstrate that the security boundary is working as intended.

# 🗁 Practical Exercise

Build a least-privilege permission model for an e-commerce application.

Assume the system contains:

```text
users
products
orders
order_items
payments
audit_logs
```

Create the following identities:

* `api_runtime`: manages normal application records.
* `reporting_readonly`: reads approved reporting data.
* `migration_service`: manages schema changes.
* `payment_service`: accesses payment-related records only.

Your tasks:

* Define each role's responsibilities.
* Grant the minimum required permissions.
* Prevent the reporting service from modifying records.
* Restrict the payment service from accessing unrelated customer data.
* Separate migration credentials from runtime credentials.
* Test both allowed and denied operations.
* Document how permissions will be reviewed and revoked.

# 🗁 Knowledge Check

1. What is the principle of least privilege?
2. Why should an application avoid database superuser credentials?
3. What is the difference between a runtime account and a migration account?
4. Why should independent services use separate database identities?
5. What is the purpose of PostgreSQL default privileges?
6. How does PostgreSQL Row-Level Security restrict data access?
7. Why must inherited role privileges be included in permission audits?
8. Why is read-only database access still a security concern?
9. How can Redis ACLs restrict commands and key patterns?
10. How can you test that a database role cannot perform unauthorized operations?

# 🗁 Key Takeaways

* Least privilege means granting only the permissions necessary for a specific responsibility.
* Database users should have separate identities based on application and operational responsibilities.
* Application runtime accounts should not normally have schema-management or administrative permissions.
* Role-based access control simplifies permission management.
* PostgreSQL RLS provides additional row-level access control.
* MySQL, MongoDB, and Redis offer different mechanisms for restricting database access.
* Permission audits must account for inherited privileges and indirect access.
* Access controls should be tested continuously and reviewed whenever application responsibilities change.

# 🗁 Further Reading

* PostgreSQL: <https://www.postgresql.org/docs/current/user-manag.html>
* PostgreSQL Privileges: <https://www.postgresql.org/docs/current/ddl-priv.html>
* PostgreSQL Row Security: <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
* MySQL Access Control: <https://dev.mysql.com/doc/refman/8.4/en/access-control.html>
* MongoDB Authorization: <https://www.mongodb.com/docs/manual/core/authorization/>
* Redis ACL: <https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/>

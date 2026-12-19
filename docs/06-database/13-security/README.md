# Database Security

Practical, structured notes for securing **databases, database access, credentials, data, and application-to-database communication**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Users & Roles|Database users, roles, role hierarchy, authentication, service accounts, and account management|
|02|Permissions|Privileges, grants, roles, object permissions, schema permissions, and access control|
|03|Least Privilege|Least-privilege principles, permission minimization, role design, service accounts, and access reviews|
|04|SQL Injection|SQL injection fundamentals, attack vectors, parameterized queries, prepared statements, input handling, and prevention|
|05|Secrets|Database passwords, credentials, API keys, secret storage, environment variables, rotation, and secret management|
|06|Encryption|Encryption at rest, encryption in transit, TLS, key management, encrypted backups, and sensitive data protection|
|07|Database Security Checklist|Database hardening, access control, authentication, encryption, secrets, auditing, backups, monitoring, and security review|

# 🗁 Structure

The notes progress from **users and roles → permissions → least privilege → SQL injection prevention → secrets and encryption → database security practices**.

The early topics focus on controlling who can access database resources and what they are allowed to do. Later topics address application-level threats, credential protection, encryption, and broader database hardening.

The security checklist brings these concepts together into a practical review process for evaluating database security.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Security

Database security is the collection of policies, technologies, configurations, and operational practices used to protect databases from unauthorized access, data exposure, modification, destruction, and service disruption.

Databases frequently contain sensitive information such as user accounts, personal information, financial records, business data, application credentials, and operational records.

A database security strategy protects these resources throughout their lifecycle, from initial database design to deployment, operation, backup, and eventual disposal.

### 🖆 What You Will Learn

* Understand database security fundamentals.
* Identify common database security threats.
* Understand authentication and authorization.
* Explore database users, roles, and permissions.
* Apply the principle of least privilege.
* Understand SQL injection and other application-level threats.
* Protect database credentials and secrets.
* Understand encryption at rest and in transit.
* Learn database auditing and monitoring.
* Build a practical database security checklist.

# 🗁 Database Security Fundamentals

Database security focuses on protecting database systems and their information against unauthorized or harmful activities.

It includes multiple security layers:

* Identity management.
* Authentication.
* Authorization.
* Network security.
* Encryption.
* Query security.
* Auditing.
* Backup protection.
* Vulnerability management.
* Operational monitoring.

Database security is not limited to configuring a password. It requires coordinated protection across the database server, application, infrastructure, and development workflow.

### 🖆 Objectives of Database Security

The primary objectives are confidentiality, integrity, and availability.

These objectives are commonly represented by the CIA triad.

### 🖆 Confidentiality

Confidentiality ensures that information is accessible only to authorized users and systems.

Examples:

* Prevent unauthorized users from reading customer records.
* Restrict financial information to approved roles.
* Encrypt sensitive information.
* Prevent database credentials from being exposed.

### 🖆 Integrity

Integrity ensures that database information remains accurate, consistent, and protected against unauthorized modification.

Examples:

* Enforce primary key constraints.
* Use foreign key constraints.
* Restrict unauthorized updates.
* Validate input data.
* Use transactions for critical operations.
* Maintain audit records.

### 🖆 Availability

Availability ensures that authorized users and applications can access database services when required.

Examples:

* Database replication.
* Backup and recovery.
* High availability configurations.
* Resource monitoring.
* Protection against denial-of-service attacks.
* Disaster recovery planning.

### 🖆 CIA Triad

| Security Objective | Primary Concern | Example |
| --- | --- | --- |
| Confidentiality | Unauthorized disclosure | Restrict access to customer data |
| Integrity | Unauthorized or incorrect modification | Enforce constraints and permissions |
| Availability | Service interruption | Replication and recovery |

A secure database system must address all three objectives.

# 🗁 Database Security Architecture

### 🖆 Defense in Depth

Defense in depth means applying multiple independent security controls instead of relying on a single protective mechanism.

A typical database security architecture includes:

```text
+----------------------------------+
|          Application             |
|                                  |
| Input Validation                 |
| Parameterized Queries            |
| Authentication                   |
+----------------+-----------------+
                 |
                 |
+----------------v-----------------+
|          Application Layer       |
|                                  |
| Authorization                    |
| Connection Pooling                |
| Secret Management                |
+----------------+-----------------+
                 |
                 |
+----------------v-----------------+
|          Network Layer           |
|                                  |
| Firewall                         |
| Private Network                  |
| TLS Encryption                   |
+----------------+-----------------+
                 |
                 |
+----------------v-----------------+
|          Database Layer          |
|                                  |
| Authentication                   |
| Roles and Permissions             |
| Constraints                      |
| Encryption                       |
| Auditing                         |
+----------------+-----------------+
                 |
                 |
+----------------v-----------------+
|          Storage Layer           |
|                                  |
| Encrypted Storage                |
| Protected Backups                |
| Recovery                         |
+----------------------------------+
```

Each layer reduces the impact of failures in other layers.

### 🖆 Security Boundaries

A security boundary separates components with different trust levels.

Examples:

* Public internet and private application network.
* Application servers and database servers.
* Development and production environments.
* Regular application users and database administrators.
* Database storage and backup storage.

Security boundaries should be explicit and enforced through network controls, identity policies, and permissions.

### 🖆 Database Exposure

A database should generally not be directly accessible from the public internet unless a specific architecture requires it and appropriate controls are implemented.

A common architecture is:

```text
Internet
   |
   v
Load Balancer
   |
   v
Application Server
   |
   v
Private Network
   |
   v
Database Server
```

The application server communicates with the database over a controlled network connection.

Administrative access can use a VPN, bastion host, or another approved access mechanism.

# 🗁 Common Database Security Threats

### 🖆 Unauthorized Access

Unauthorized access occurs when an individual or system accesses a database without appropriate permission.

Common causes:

* Weak passwords.
* Shared accounts.
* Exposed credentials.
* Excessive permissions.
* Missing authentication controls.
* Publicly accessible database ports.

Mitigation:

* Use strong authentication.
* Apply least privilege.
* Restrict network access.
* Use individual accounts.
* Monitor authentication activity.

### 🖆 SQL Injection

SQL injection occurs when untrusted input changes the structure or meaning of an SQL statement.

Vulnerable example:

```javascript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

If an attacker supplies specially crafted input, the resulting SQL statement may behave differently from what the application intended.

Mitigation:

* Use parameterized queries.
* Avoid dynamic SQL built through string concatenation.
* Validate input.
* Restrict database permissions.
* Review raw SQL execution paths.

### 🖆 Privilege Escalation

Privilege escalation occurs when a user obtains permissions beyond those intended.

Possible causes:

* Overly broad role memberships.
* Unsafe administrative functions.
* Incorrect permission inheritance.
* Vulnerable application logic.
* Misconfigured database ownership.

Mitigation:

* Separate administrative and application roles.
* Review role memberships.
* Restrict elevated privileges.
* Audit permission changes.

### 🖆 Data Leakage

Data leakage occurs when sensitive information is exposed to unauthorized parties.

Common causes:

* Public database backups.
* Exposed environment files.
* Incorrect API authorization.
* Unprotected exports.
* Excessive query permissions.
* Logging sensitive values.

Mitigation:

* Encrypt sensitive data.
* Protect backup storage.
* Restrict data access.
* Redact sensitive logs.
* Apply appropriate retention policies.

### 🖆 Denial of Service

A denial-of-service attack attempts to make database services unavailable.

Possible causes:

* Excessive connections.
* Expensive queries.
* Resource exhaustion.
* Connection flooding.
* Large transactions.
* Uncontrolled application requests.

Mitigation:

* Configure connection limits.
* Use connection pooling.
* Apply query timeouts.
* Monitor resource usage.
* Control application request rates.
* Use appropriate network protections.

### 🖆 Insider Threats

Insider threats involve misuse of legitimate access by employees, contractors, administrators, or compromised internal accounts.

Mitigation:

* Use individual accounts.
* Apply role-based permissions.
* Audit sensitive operations.
* Review privileged access.
* Separate operational responsibilities.
* Protect administrative credentials.

### 🖆 Misconfiguration

Misconfiguration is one of the most common sources of database exposure.

Examples:

* Publicly accessible database ports.
* Default administrative credentials.
* Disabled TLS.
* Excessive privileges.
* Unrestricted network access.
* Unprotected backup files.
* Outdated database software.

Security configuration should be reviewed regularly.

# 🗁 Database Authentication

### 🖆 What Is Authentication?

Authentication is the process of verifying the identity of a user, application, or service attempting to access a database.

It answers:

**Who are you?**

Common authentication methods include:

* Username and password.
* Certificate-based authentication.
* Operating system authentication.
* LDAP integration.
* Kerberos.
* Cloud identity mechanisms.
* Multi-factor authentication through supported authentication infrastructure.

Authentication does not determine what an authenticated identity is allowed to do. That responsibility belongs to authorization.

### 🖆 Authentication vs Authorization

| Authentication | Authorization |
| --- | --- |
| Verifies identity | Determines permitted actions |
| Answers who you are | Answers what you can do |
| Uses credentials or identity mechanisms | Uses roles and permissions |
| Example: Validate database password | Example: Allow SELECT but deny DELETE |

Both are required for effective database access control.

### 🖆 Password-Based Authentication

A database account may authenticate using a username and password.

Example PostgreSQL role:

```sql
CREATE ROLE app_user
LOGIN
PASSWORD 'use-a-managed-secret';
```

A database system should store passwords using appropriate password hashing mechanisms rather than storing plaintext passwords.

Applications should not hardcode database passwords.

### 🖆 Certificate-Based Authentication

Certificate-based authentication uses digital certificates to verify identities.

Depending on the database system, certificates can be used for:

* Server identity verification.
* Client identity verification.
* Mutual TLS authentication.
* Encrypted communication.

Mutual TLS verifies both the server and client when configured appropriately.

### 🖆 PostgreSQL Authentication

PostgreSQL uses `pg_hba.conf` to configure client authentication rules.

Example:

```text
# TYPE   DATABASE   USER       ADDRESS          METHOD

host     app_db     app_user   10.0.0.0/24      scram-sha-256
```

This rule allows matching connections from the specified network to authenticate using SCRAM-SHA-256.

PostgreSQL supports authentication methods such as:

* `scram-sha-256`
* `md5` in applicable compatibility scenarios
* `cert`
* `peer`
* `trust`
* `ldap`
* `gss`
* `sspi`, depending on platform

Avoid using `trust` for untrusted network access because it allows matching connections without password authentication.

### 🖆 MySQL Authentication

MySQL supports authentication plugins.

A common account creation example:

```sql
CREATE USER 'app_user'@'localhost'
IDENTIFIED BY 'use-a-managed-secret';
```

The actual authentication mechanism depends on the configured account plugin and MySQL version.

### 🖆 MongoDB Authentication

MongoDB supports authentication mechanisms such as:

* SCRAM-SHA-256.
* SCRAM-SHA-1 in applicable deployments.
* X.509 certificate authentication.
* LDAP and Kerberos integrations in supported configurations.

Example user creation:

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

### 🖆 Redis Authentication

Redis supports password authentication and ACL-based users.

Example:

```redis
ACL SETUSER app_user on >strong-secret ~app:* +@read +@write
```

This example enables a user with access limited to matching keys and selected command categories.

Production ACL rules should be reviewed carefully because command categories can include more capabilities than a particular application requires.

# 🗁 Database Authorization

### 🖆 What Is Authorization?

Authorization determines which operations an authenticated identity can perform.

Typical database permissions include:

* CONNECT.
* SELECT.
* INSERT.
* UPDATE.
* DELETE.
* CREATE.
* ALTER.
* DROP.
* EXECUTE.
* USAGE.
* REFERENCES.

Permissions vary between database systems.

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions to roles rather than individually configuring every user.

Example:

```text
Users
  |
  +-- reporting_user
  |
  +-- application_user
  |
  +-- developer_user
          |
          v
         Roles
          |
          +-- reporting_role
          |
          +-- application_role
          |
          +-- developer_role
```

Benefits:

* Centralized permission management.
* Consistent access policies.
* Easier user administration.
* Reduced permission duplication.
* Better auditing.

### 🖆 PostgreSQL Role Example

Create roles:

```sql
CREATE ROLE app_readonly;

CREATE ROLE app_readwrite;

CREATE ROLE app_admin;
```

Create users:

```sql
CREATE ROLE reporting_user
LOGIN
PASSWORD 'managed-secret';

CREATE ROLE application_user
LOGIN
PASSWORD 'managed-secret';
```

Assign roles:

```sql
GRANT app_readonly
TO reporting_user;

GRANT app_readwrite
TO application_user;
```

Grant object permissions:

```sql
GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO app_readonly;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_readwrite;
```

Role membership and object privileges are separate concepts. Granting a role gives access to privileges associated with that role according to the database's role-membership rules.

### 🖆 Object-Level Permissions

Database permissions can be granted at different scopes.

Examples:

* Database-level permissions.
* Schema-level permissions.
* Table-level permissions.
* Column-level permissions.
* Function-level permissions.

Example PostgreSQL column-level permission:

```sql
GRANT SELECT (id, name, email)
ON users
TO reporting_user;
```

This allows the role to read only the specified columns through that grant.

### 🖆 Row-Level Security

Row-Level Security (RLS) restricts which rows a database user can access.

PostgreSQL example:

```sql
ALTER TABLE documents
ENABLE ROW LEVEL SECURITY;
```

Create a policy:

```sql
CREATE POLICY document_owner_policy
ON documents
FOR SELECT
USING (
  owner_id = current_setting('app.user_id')::uuid
);
```

The application must set the relevant session context securely for each request or transaction.

For example:

```sql
BEGIN;

SET LOCAL app.user_id = '00000000-0000-0000-0000-000000000101';

SELECT *
FROM documents;

COMMIT;
```

Important considerations:

* Application-supplied identity values must be trusted only after proper authentication and authorization.
* Connection pools must prevent session context from leaking between requests.
* Table owners typically bypass RLS unless `FORCE ROW LEVEL SECURITY` is enabled.
* Superusers and roles with `BYPASSRLS` bypass ordinary RLS policies.

RLS is an additional enforcement layer, not a replacement for application authorization.

# 🗁 Database Auditing

### 🖆 What Is Database Auditing?

Database auditing records activities performed against a database.

It helps answer:

* Who accessed the database?
* When did an operation occur?
* Which database object was affected?
* What operation was performed?
* Did an operation fail?
* Which account executed the operation?

### 🖆 Common Audit Events

* Successful authentication.
* Failed authentication.
* Role creation.
* Permission changes.
* Schema modifications.
* Sensitive data access.
* Data modification.
* Administrative operations.

### 🖆 Audit Logging

Database systems provide different logging capabilities.

PostgreSQL supports configuration options such as:

```text
log_connections = on
log_disconnections = on
log_statement = 'ddl'
```

The exact configuration should be selected based on operational and compliance requirements.

Logging every SQL statement may create significant overhead and expose sensitive values.

### 🖆 PostgreSQL Audit Extension

The `pgAudit` extension provides more detailed PostgreSQL auditing capabilities.

It can record categories of operations such as:

* Read operations.
* Write operations.
* DDL operations.
* Role and privilege management.
* Administrative operations.

Official project: [pgAudit](https://github.com/pgaudit/pgaudit)

### 🖆 Audit Log Protection

Audit logs should be protected against unauthorized modification and deletion.

Good practices:

* Restrict log access.
* Centralize logs where appropriate.
* Synchronize system clocks.
* Define retention policies.
* Monitor suspicious activity.
* Avoid storing unnecessary sensitive values.
* Protect logs independently from the database they monitor.

# 🗁 Database Network Security

### 🖆 Network Isolation

Database servers should operate within controlled network boundaries.

Common approaches include:

* Private subnets.
* Firewall rules.
* Security groups.
* Virtual private networks.
* Network access control lists.
* Bastion hosts.
* Private service endpoints.

### 🖆 Restricting Database Ports

Only approved systems should be able to reach database ports.

Example Linux firewall rule using UFW:

```bash
sudo ufw allow from 10.0.0.0/24 to any port 5432 proto tcp
```

This permits PostgreSQL TCP connections from the specified subnet.

The exact firewall configuration depends on the infrastructure and network architecture.

### 🖆 TLS Encryption

TLS protects communication between database clients and servers.

It helps prevent:

* Credential interception.
* Query interception.
* Result interception.
* Unauthorized modification of network traffic.

For PostgreSQL, client configuration can require certificate verification:

```text
sslmode=verify-full
```

For MySQL, clients can be configured to verify the server certificate.

Encryption should be combined with proper certificate validation. Encryption without server identity verification may not provide the intended protection against impersonation.

### 🖆 SSH Tunneling

SSH tunneling can provide a secure route to a database that is not directly exposed.

Example:

```bash
ssh -L 5433:127.0.0.1:5432 user@database-host
```

The local client can then connect to:

```text
localhost:5433
```

The connection is forwarded through the SSH session to the database host.

SSH tunneling is useful for controlled administrative access, but it does not replace database authentication and authorization.

# 🗁 Database Backup Security

### 🖆 Protecting Database Backups

Backups can contain the entire contents of a database, including sensitive information.

A backup must be protected with security controls comparable to those applied to the live database.

Important practices:

* Encrypt backups.
* Restrict backup access.
* Store backups in protected locations.
* Use separate backup credentials.
* Protect encryption keys.
* Monitor backup operations.
* Define retention periods.
* Test recovery procedures.
* Maintain isolated or immutable backup copies where appropriate.

### 🖆 Backup Access Control

A database administrator should not automatically have unrestricted access to every backup storage system.

Separating database administration and backup administration can reduce the impact of compromised credentials.

### 🖆 Backup Encryption

Backup files can be encrypted before storage.

For example, OpenSSL can encrypt a backup using authenticated encryption:

```bash
openssl enc -aes-256-cbc -pbkdf2 \
  -salt \
  -in backup.sql \
  -out backup.sql.enc
```

For production backup systems, use an approved encryption workflow with appropriate integrity protection, key management, access control, and recovery testing. Prefer managed backup encryption or authenticated encryption mechanisms where available.

### 🖆 Backup Recovery Testing

A backup is useful only when it can be restored successfully.

Regularly test:

* Backup integrity.
* Decryption.
* Restore procedures.
* Recovery time.
* Data consistency.
* Access permissions.

A successful backup job does not prove that the database can be recovered.

# 🗁 Database Security Monitoring

### 🖆 Security Monitoring

Database security monitoring detects unusual or unauthorized behavior.

Useful signals include:

* Failed authentication attempts.
* Unexpected administrative connections.
* New database accounts.
* Unexpected permission changes.
* Unusual query volume.
* Abnormal data exports.
* Unusual access times.
* Unexpected database connections.
* Repeated query failures.

### 🖆 PostgreSQL Monitoring

Useful PostgreSQL system views include:

```sql
SELECT *
FROM pg_stat_activity;
```

Inspect active connections:

```sql
SELECT
    pid,
    usename,
    datname,
    client_addr,
    state,
    query_start
FROM pg_stat_activity;
```

Inspect database roles:

```sql
SELECT
    rolname,
    rolsuper,
    rolcreaterole,
    rolcreatedb,
    rolcanlogin
FROM pg_roles;
```

Inspect table privileges:

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type
FROM information_schema.table_privileges
WHERE table_schema = 'public';
```

### 🖆 Monitoring Principles

* Establish normal activity baselines.
* Alert on unusual behavior.
* Monitor privileged accounts.
* Review failed authentication events.
* Track permission changes.
* Protect monitoring infrastructure.
* Retain security events according to policy.

Monitoring should support investigation and response rather than merely collecting large amounts of unreviewed log data.

# 🗁 Database Security in Application Development

### 🖆 Secure Database Access

Applications should use dedicated database identities.

For example:

```text
Application
    |
    v
Database Connection Pool
    |
    v
Application Database User
    |
    v
Restricted Database Permissions
```

The application user should have only the permissions required for its responsibilities.

### 🖆 Parameterized Queries

Parameterized queries separate SQL instructions from user-supplied values.

Example using Node.js and PostgreSQL:

```javascript
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE email = $1
  `,
  [email]
);
```

The database driver sends the parameter separately from the SQL structure.

This prevents the supplied email value from being interpreted as SQL syntax.

### 🖆 Input Validation

Input validation checks whether supplied values meet application requirements.

Example:

```javascript
function validateEmail(email) {
  if (typeof email !== "string") {
    throw new Error("Email must be a string");
  }

  if (email.length > 254) {
    throw new Error("Email is too long");
  }

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    throw new Error("Invalid email address");
  }

  return email;
}
```

Validation improves application correctness, but it does not replace parameterized queries.

### 🖆 Dynamic SQL

Sometimes applications must construct SQL dynamically, such as when selecting a sort column.

SQL parameters generally cannot represent table names, column names, or SQL keywords.

Use an allowlist:

```javascript
const allowedSortColumns = {
  name: "name",
  createdAt: "created_at",
  email: "email"
};

const sortColumn =
  allowedSortColumns[requestedSort] ?? "created_at";

const query = `
  SELECT id, name, email
  FROM users
  ORDER BY ${sortColumn}
`;
```

The interpolated identifier comes from a fixed allowlist rather than directly from untrusted input.

### 🖆 Sensitive Data Handling

Applications should avoid exposing sensitive database information unnecessarily.

Examples:

* Do not return password hashes in API responses.
* Do not log authentication tokens.
* Avoid returning full payment information when only a status is required.
* Restrict access to personally identifiable information.
* Mask sensitive values in administrative interfaces.
* Apply retention and deletion policies.

### 🖆 Error Handling

Avoid exposing internal database details to external users.

Instead of returning raw database errors:

```json
{
  "error": "Database error: relation users does not exist"
}
```

Return a controlled application-level response:

```json
{
  "error": "An internal error occurred"
}
```

Record the detailed diagnostic information in appropriately protected logs.

# 🗁 Database Security Best Practices

### 🖆 Identity and Access Management

* Use individual database accounts.
* Avoid shared administrative credentials.
* Apply least privilege.
* Review role memberships.
* Remove unused accounts.
* Separate application and administrative identities.
* Use strong authentication mechanisms.

### 🖆 Network Protection

* Keep databases on private networks where practical.
* Restrict inbound database connections.
* Use TLS for network communication.
* Avoid unnecessary public database exposure.
* Secure administrative access.
* Monitor network access.

### 🖆 Application Security

* Use parameterized queries.
* Validate application inputs.
* Use allowlists for dynamic identifiers.
* Avoid unnecessary database privileges.
* Handle errors safely.
* Keep database drivers and dependencies updated.

### 🖆 Data Protection

* Encrypt sensitive data where appropriate.
* Protect backups.
* Restrict exports.
* Apply data retention policies.
* Avoid logging sensitive information.
* Manage encryption keys securely.

### 🖆 Operational Security

* Apply database security updates.
* Monitor authentication activity.
* Review database logs.
* Audit permission changes.
* Test backups and restores.
* Maintain an incident response procedure.
* Regularly review security configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Design Database Roles

Create the following PostgreSQL roles:

* `app_readonly`
* `app_readwrite`
* `app_admin`

Create individual login users and assign them appropriate roles.

Verify which operations each account can perform.

### 🖆 Exercise: Configure Restricted Access

1. Create a database named `security_lab`.
2. Create a schema named `application`.
3. Create a table named `users`.
4. Create a read-only role.
5. Grant access only to the required schema and table.
6. Test SELECT, INSERT, UPDATE, and DELETE permissions.
7. Revoke unnecessary privileges.

### 🖆 Exercise: Investigate SQL Injection

1. Create a sample login endpoint.
2. Implement an unsafe SQL query using string concatenation.
3. Observe how untrusted input can change query behavior in a controlled local environment.
4. Replace the query with a parameterized query.
5. Compare the two implementations.
6. Review database permissions to limit potential damage.

### 🖆 Exercise: Configure PostgreSQL Network Security

1. Inspect the PostgreSQL listening configuration.
2. Review `pg_hba.conf`.
3. Restrict access to an approved subnet.
4. Test connections from an approved client.
5. Test connections from an unauthorized network.
6. Review PostgreSQL authentication logs.

### 🖆 Exercise: Implement Database Auditing

1. Enable appropriate connection logging.
2. Create a test database user.
3. Perform several database operations.
4. Inspect the resulting logs.
5. Identify authentication events and schema modifications.
6. Review log retention and access permissions.

# 🗁 Knowledge Check

1. What is database security?
2. What are the three objectives of the CIA triad?
3. What is defense in depth?
4. What is the difference between authentication and authorization?
5. What is Role-Based Access Control?
6. What is the principle of least privilege?
7. What is SQL injection?
8. Why are parameterized queries important?
9. What is privilege escalation?
10. Why should database servers generally be isolated from public networks?
11. What is TLS?
12. What is certificate verification?
13. What is database auditing?
14. What is the purpose of PostgreSQL `pg_hba.conf`?
15. What is PostgreSQL Row-Level Security?
16. Why must database backups be encrypted and protected?
17. What is the difference between database encryption at rest and encryption in transit?
18. Why should application database accounts have restricted permissions?
19. What types of events should database security monitoring detect?
20. Why should backup restoration procedures be tested regularly?

# 🗁 Key Takeaways

* Database security protects data confidentiality, integrity, and availability.
* Defense in depth uses multiple security controls across the infrastructure.
* Authentication verifies identity; authorization controls access.
* Roles simplify database permission management.
* Least privilege limits the impact of compromised accounts.
* SQL injection is prevented primarily through parameterized queries and safe SQL construction.
* Database auditing records important database activities.
* Network isolation and TLS protect database communication.
* Backups require encryption, access control, and recovery testing.
* Applications should use dedicated database identities.
* Database security requires continuous monitoring, maintenance, and review.

# 🗁 Further Reading

* [OWASP Database Security Cheat Sheet](https://cheatsheetseries.owasp.org/)
* [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
* [PostgreSQL Security Documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
* [PostgreSQL Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
* [MySQL Security Documentation](https://dev.mysql.com/doc/refman/8.4/en/security.html)
* [MongoDB Security Documentation](https://www.mongodb.com/docs/manual/security/)
* [Redis Security Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
* [CIS Critical Security Controls](https://www.cisecurity.org/controls)

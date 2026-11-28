# Database Security Checklist

Database security is the collection of practices, technologies, configurations, and operational procedures used to protect database systems against unauthorized access, data exposure, modification, destruction, and service disruption.

A database security checklist provides a systematic way to evaluate whether a database environment follows essential security practices.

It helps developers, database administrators, security engineers, and infrastructure teams identify weaknesses before they become security incidents.

This document consolidates the security principles covered throughout the database security section into a practical assessment framework.

# 🗁 Database Security Objectives

A secure database environment should protect three fundamental security properties.

**Confidentiality**

Only authorized users and services should access sensitive information.

Examples:

* Restricting access to customer records.
* Encrypting sensitive information.
* Protecting database credentials.
* Preventing unauthorized data exports.

**Integrity**

Database information should remain accurate, consistent, and protected against unauthorized modification.

Examples:

* Enforcing database constraints.
* Restricting update and delete permissions.
* Using transactions.
* Maintaining audit records.

**Availability**

Database services and information should remain accessible to authorized users when required.

Examples:

* Maintaining reliable backups.
* Monitoring database health.
* Preventing resource exhaustion.
* Implementing replication and disaster recovery.

Together, these properties are commonly known as the CIA triad: Confidentiality, Integrity, and Availability.

# 🗁 Security Assessment Categories

A comprehensive database security assessment should cover:

* Database installation and configuration.
* Authentication.
* Authorization and permissions.
* Least privilege.
* Network security.
* SQL injection prevention.
* Secrets management.
* Encryption.
* Auditing and monitoring.
* Backup and recovery.
* Patch management.
* Operational security.
* Incident response.

# 🗁 Installation and Configuration Security

A secure database deployment starts with a properly configured database server.

**Installation checklist**

* [ ] Install the database from an official or trusted distribution source.
* [ ] Use a supported database version.
* [ ] Remove unnecessary database components and extensions.
* [ ] Avoid running database services as the operating-system root or administrator account.
* [ ] Use a dedicated operating-system service account.
* [ ] Disable unused database services.
* [ ] Remove unnecessary sample databases and test accounts.
* [ ] Change or remove default credentials.
* [ ] Review configuration files for insecure defaults.
* [ ] Restrict access to database configuration files.
* [ ] Document the database version and configuration.

**PostgreSQL configuration example**

```ini
# postgresql.conf

listen_addresses = '10.0.0.10'

password_encryption = 'scram-sha-256'

ssl = on

log_connections = on
log_disconnections = on
```

The configuration should reflect the actual network topology and operational requirements.

**MySQL configuration example**

```ini
[mysqld]

bind-address = 10.0.0.10

require_secure_transport = ON

local_infile = OFF
```

The `local_infile` setting should be enabled only when the application requires it.

**MongoDB configuration example**

```yaml
net:
  bindIp: 127.0.0.1,10.0.0.10
  port: 27017

security:
  authorization: enabled
```

**Redis configuration example**

```redis
bind 127.0.0.1 10.0.0.10

protected-mode yes

aclfile /etc/redis/users.acl
```

Configuration syntax and supported options depend on the installed database version.

# 🗁 Authentication Security

Authentication determines whether an identity is allowed to establish a database session.

**Authentication checklist**

* [ ] Every application and human user has an appropriate database identity.
* [ ] Default or unused accounts are removed or disabled.
* [ ] Strong authentication mechanisms are configured.
* [ ] Passwords are not stored in plaintext.
* [ ] Passwords are not hardcoded in source code.
* [ ] Administrative accounts are separately controlled.
* [ ] Shared accounts are avoided where practical.
* [ ] Credentials are rotated according to security requirements.
* [ ] Unused accounts are disabled.
* [ ] Authentication failures are monitored.
* [ ] Multi-factor authentication is used where supported and appropriate.
* [ ] Service identities are separated from human identities.

**PostgreSQL authentication example**

PostgreSQL supports SCRAM-SHA-256 password authentication.

An example `pg_hba.conf` entry:

```conf
hostssl app_db app_runtime 10.0.0.0/24 scram-sha-256
```

This requires an SSL connection and SCRAM-SHA-256 authentication for the specified database, role, and client network.

Use more restrictive network ranges where possible.

# 🗁 Authorization and Permissions

Authorization determines what an authenticated identity can do.

**Permission checklist**

* [ ] Use role-based access control where appropriate.
* [ ] Grant only required database permissions.
* [ ] Restrict schema access.
* [ ] Restrict table-level access.
* [ ] Restrict access to sensitive columns.
* [ ] Restrict access to administrative functions.
* [ ] Review inherited role memberships.
* [ ] Review default privileges for future objects.
* [ ] Remove unnecessary grants.
* [ ] Audit permissions periodically.
* [ ] Restrict access to database extensions and privileged functions.
* [ ] Document ownership of database objects.

**PostgreSQL permission audit**

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type
FROM information_schema.role_table_grants
ORDER BY grantee, table_schema, table_name;
```

Inspect privileged roles:

```sql
SELECT
    rolname,
    rolsuper,
    rolcreatedb,
    rolcreaterole,
    rolreplication,
    rolbypassrls
FROM pg_roles
ORDER BY rolname;
```

# 🗁 Least Privilege

Least privilege ensures that users and services receive only the permissions necessary for their responsibilities.

**Least privilege checklist**

* [ ] Application accounts do not use database superuser credentials.
* [ ] Runtime accounts cannot modify database schemas unnecessarily.
* [ ] Migration accounts are separate from runtime accounts.
* [ ] Reporting accounts have read-only access where possible.
* [ ] Background workers have access only to required resources.
* [ ] Backup accounts have restricted backup-related privileges.
* [ ] Database administrators use dedicated privileged identities.
* [ ] Unused permissions are revoked.
* [ ] Service accounts are reviewed when responsibilities change.
* [ ] Privilege escalation paths are reviewed.

A typical account separation model:

| Account | Responsibility |
| --- | --- |
| `app_runtime` | Normal application operations |
| `reporting_readonly` | Read approved reporting data |
| `migration_service` | Database schema migrations |
| `backup_service` | Backup operations |
| `db_admin` | Database administration |

# 🗁 Row-Level and Column-Level Security

Table-level permissions alone may not be sufficient for applications that store information belonging to different users or tenants.

**Access-control checklist**

* [ ] Restrict access to tenant-specific records.
* [ ] Use Row-Level Security where appropriate.
* [ ] Validate authorization in application services.
* [ ] Restrict sensitive columns.
* [ ] Prevent users from modifying another user's records.
* [ ] Test policies using actual application roles.
* [ ] Review table-owner and privileged-role bypass behavior.
* [ ] Avoid trusting client-supplied tenant identifiers.

**PostgreSQL RLS example**

```sql
ALTER TABLE orders
ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_policy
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

RLS policies should be tested with the actual runtime role rather than only with a database administrator account.

# 🗁 Network Security

Database servers should not be exposed unnecessarily to public networks.

**Network security checklist**

* [ ] Bind database services to required network interfaces.
* [ ] Restrict inbound database traffic.
* [ ] Allow connections only from trusted application networks.
* [ ] Avoid exposing database ports directly to the public internet.
* [ ] Use firewalls or security groups.
* [ ] Use TLS for remote database connections.
* [ ] Verify server certificates.
* [ ] Restrict administrative access through controlled networks.
* [ ] Use VPN or private networking where appropriate.
* [ ] Monitor unexpected connection attempts.
* [ ] Restrict outbound network access from database servers when possible.

**Common database ports**

| Database | Default port |
| --- | ---: |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MongoDB | 27017 |
| Redis | 6379 |
| Microsoft SQL Server | 1433 |
| Oracle Database | 1521 |

These are default ports, not security boundaries. Changing a database port does not replace network access controls.

# 🗁 SQL Injection Prevention

SQL injection allows untrusted input to change the intended structure or behavior of SQL statements.

**SQL injection checklist**

* [ ] Use parameterized queries.
* [ ] Avoid SQL string concatenation with untrusted input.
* [ ] Use allowlists for dynamic table and column names.
* [ ] Validate input formats and business rules.
* [ ] Review raw SQL execution in ORM applications.
* [ ] Review dynamic SQL inside stored procedures.
* [ ] Treat database-stored values as potentially untrusted.
* [ ] Avoid exposing detailed database errors.
* [ ] Include SQL injection tests in security testing.
* [ ] Restrict application database privileges.

**Unsafe example**

```javascript
const query = `
    SELECT *
    FROM users
    WHERE email = '${email}'
`;
```

**Secure example**

```javascript
const result = await db.query(
    `
        SELECT *
        FROM users
        WHERE email = $1
    `,
    [email]
);
```

Parameterized queries separate SQL instructions from user-supplied values.

# 🗁 Secrets Management

Database credentials and encryption keys must be protected throughout their lifecycle.

**Secrets checklist**

* [ ] Do not hardcode database passwords.
* [ ] Do not commit `.env` files containing secrets.
* [ ] Store production credentials in an approved secrets manager or secure deployment facility.
* [ ] Use separate credentials for development, staging, and production.
* [ ] Restrict secret access by identity and environment.
* [ ] Avoid exposing credentials in logs.
* [ ] Avoid embedding credentials in Docker images.
* [ ] Rotate exposed or compromised credentials immediately.
* [ ] Document credential revocation procedures.
* [ ] Audit secret access.
* [ ] Use short-lived credentials where practical.
* [ ] Protect backup and replication credentials.

**Example environment configuration**

```env
DB_HOST=database.internal
DB_PORT=5432
DB_USER=app_runtime
DB_PASSWORD=managed-secret
DB_NAME=app_db
```

The example illustrates configuration structure. Production values should be injected through an approved secret-delivery mechanism.

# 🗁 Encryption Security

Encryption protects information in transit and at rest.

**Encryption checklist**

* [ ] Use TLS for remote database connections.
* [ ] Verify database server certificates.
* [ ] Encrypt database storage where required.
* [ ] Encrypt backup files.
* [ ] Protect transaction logs and archived logs.
* [ ] Encrypt sensitive application fields when appropriate.
* [ ] Use suitable modern cryptographic algorithms.
* [ ] Store encryption keys separately from encrypted data.
* [ ] Restrict access to encryption keys.
* [ ] Document key-rotation procedures.
* [ ] Maintain access to old key versions during migrations.
* [ ] Test encrypted backup restoration.
* [ ] Use password hashing rather than reversible encryption for passwords.

**Encryption layers**

| Layer | Protection |
| --- | --- |
| TLS | Data in transit |
| Disk or volume encryption | Stored database files |
| TDE | Database storage |
| Application-level encryption | Selected sensitive fields |
| Backup encryption | Exported and archived data |

These layers can complement each other.

# 🗁 Backup and Recovery Security

Backups are critical security assets because they often contain complete copies of sensitive database information.

**Backup checklist**

* [ ] Perform regular database backups.
* [ ] Encrypt backup files.
* [ ] Restrict backup storage access.
* [ ] Store backups separately from primary database infrastructure.
* [ ] Protect backup credentials.
* [ ] Monitor backup job failures.
* [ ] Retain backups according to policy.
* [ ] Test restoration regularly.
* [ ] Document recovery procedures.
* [ ] Protect transaction logs and WAL archives.
* [ ] Maintain an appropriate recovery point objective.
* [ ] Maintain an appropriate recovery time objective.
* [ ] Protect backups against accidental or malicious deletion.
* [ ] Keep encryption keys available for authorized recovery.

**Recovery terminology**

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

For example, an RPO of 15 minutes means the organization aims to recover to a point no more than 15 minutes before the disruption.

**Recovery Time Objective (RTO)**

The target maximum time required to restore a service after disruption.

For example, an RTO of 2 hours means the organization aims to restore the database service within 2 hours.

**Example backup strategy**

```text
Primary Database
       |
       v
Daily Full Backup
       |
       v
Encrypted Backup Storage

Primary Database
       |
       v
Continuous WAL Archiving
       |
       v
Point-in-Time Recovery
```

Replication improves availability but does not replace independent backups.

# 🗁 Auditing and Monitoring

Database monitoring helps detect unusual activity, performance problems, and potential security incidents.

**Monitoring checklist**

* [ ] Monitor database connection activity.
* [ ] Monitor authentication failures.
* [ ] Monitor privileged operations.
* [ ] Monitor changes to users and roles.
* [ ] Monitor permission changes.
* [ ] Monitor schema modifications.
* [ ] Monitor unusual data exports.
* [ ] Monitor unexpected query patterns.
* [ ] Monitor resource consumption.
* [ ] Monitor database availability.
* [ ] Protect audit logs from unauthorized modification.
* [ ] Establish log retention policies.
* [ ] Avoid logging plaintext passwords and sensitive values.

**PostgreSQL logging example**

```ini
log_connections = on
log_disconnections = on
log_lock_waits = on
log_temp_files = 0
```

For environments requiring detailed database activity auditing, PostgreSQL deployments may use the `pgAudit` extension.

Example configuration:

```ini
shared_preload_libraries = 'pgaudit'

pgaudit.log = 'ddl,role'
```

The extension must be installed and configured correctly. Audit logging can generate substantial log volume, so choose categories and retention settings deliberately.

# 🗁 Patch Management

Outdated database servers and drivers may contain known security vulnerabilities.

**Patch management checklist**

* [ ] Maintain an inventory of database versions.
* [ ] Subscribe to security announcements.
* [ ] Apply security patches in a timely manner.
* [ ] Test upgrades in non-production environments.
* [ ] Update database drivers and ORM dependencies.
* [ ] Remove unsupported database versions.
* [ ] Review extension compatibility.
* [ ] Maintain rollback or recovery procedures.
* [ ] Document maintenance windows.
* [ ] Verify database health after upgrades.

A patching process should consider the database engine, operating system, extensions, drivers, and deployment platform.

# 🗁 Application and API Security

Database security also depends on how applications access and expose database information.

**Application security checklist**

* [ ] Authenticate users before accessing protected resources.
* [ ] Authorize every sensitive operation.
* [ ] Use parameterized database queries.
* [ ] Validate request data.
* [ ] Prevent mass assignment vulnerabilities.
* [ ] Avoid exposing internal database errors.
* [ ] Apply rate limiting to sensitive endpoints.
* [ ] Restrict bulk data exports.
* [ ] Protect administrative endpoints.
* [ ] Use secure session management.
* [ ] Avoid exposing database credentials to frontend applications.
* [ ] Avoid returning unnecessary database fields in API responses.

**Example API data restriction**

Instead of returning every database column:

```sql
SELECT *
FROM users;
```

Select only the fields required by the API:

```sql
SELECT
    id,
    name,
    email
FROM users;
```

This reduces unnecessary exposure and makes data handling easier to control.

# 🗁 Database-Specific Security Checklist

Different database engines provide different security features.

**PostgreSQL**

* [ ] Configure `pg_hba.conf` correctly.
* [ ] Prefer SCRAM-SHA-256 authentication.
* [ ] Enable TLS where required.
* [ ] Review role memberships and attributes.
* [ ] Restrict schema and object privileges.
* [ ] Review default privileges.
* [ ] Configure Row-Level Security where appropriate.
* [ ] Audit privileged operations.
* [ ] Review installed extensions.
* [ ] Protect WAL archives and backups.

**MySQL**

* [ ] Remove unnecessary accounts.
* [ ] Configure account host restrictions.
* [ ] Require secure transport where appropriate.
* [ ] Review global and object-level privileges.
* [ ] Use appropriate password authentication mechanisms.
* [ ] Configure account locking and expiration policies where required.
* [ ] Review plugin and component security.
* [ ] Configure audit logging where required.
* [ ] Protect InnoDB encryption keys.
* [ ] Secure binary logs and backups.

**MongoDB**

* [ ] Enable authorization.
* [ ] Configure authentication mechanisms.
* [ ] Create restricted custom roles.
* [ ] Restrict network access.
* [ ] Enable TLS.
* [ ] Review cluster and administrative privileges.
* [ ] Configure encryption at rest where required.
* [ ] Use Client-Side Field Level Encryption for selected sensitive fields where appropriate.
* [ ] Audit database activity.
* [ ] Secure replica sets and backups.

**Redis**

* [ ] Enable ACL-based authentication.
* [ ] Create dedicated Redis users.
* [ ] Restrict allowed commands.
* [ ] Restrict accessible key patterns.
* [ ] Restrict Pub/Sub channels where necessary.
* [ ] Bind Redis to trusted interfaces.
* [ ] Configure protected mode appropriately.
* [ ] Enable TLS for remote connections.
* [ ] Restrict administrative commands.
* [ ] Protect RDB and AOF files.
* [ ] Monitor memory usage and client connections.

# 🗁 Security Testing

Security configurations should be tested rather than assumed to be correct.

**Security testing checklist**

* [ ] Test authentication requirements.
* [ ] Test unauthorized database connections.
* [ ] Test role and permission boundaries.
* [ ] Test SQL injection defenses.
* [ ] Test tenant isolation.
* [ ] Test encryption and certificate validation.
* [ ] Test credential rotation.
* [ ] Test backup restoration.
* [ ] Test recovery procedures.
* [ ] Review database configuration.
* [ ] Scan application dependencies.
* [ ] Scan repositories for exposed secrets.
* [ ] Conduct periodic security assessments.

**Useful security tools**

* <Entity value="OWASP ZAP" category="software" disambig="Web application security testing tool"/>.
* <Entity value="Burp Suite" category="software" disambig="Web application security testing platform"/>.
* <Entity value="Gitleaks" category="software" disambig="Secret scanning tool"/>.
* <Entity value="Trivy" category="software" disambig="Vulnerability and configuration scanning tool"/>.
* <Entity value="Nmap" category="software" disambig="Network discovery and security auditing tool"/>.
* <Entity value="Nessus" category="software" disambig="Vulnerability assessment platform"/>.

Use security testing tools only within authorized environments and according to the organization's testing policy.

# 🗁 Incident Response

A database security incident may involve credential theft, unauthorized access, data leakage, destructive operations, or ransomware.

An incident response process should define:

**Preparation**

* Maintain an incident response plan.
* Identify responsible personnel.
* Maintain secure backups.
* Document database dependencies.
* Prepare credential revocation procedures.

**Detection and analysis**

* Investigate suspicious authentication activity.
* Review database audit logs.
* Identify affected accounts and resources.
* Determine the incident's scope and timeline.

**Containment**

* Disable compromised accounts.
* Revoke exposed credentials.
* Restrict affected network connections.
* Isolate compromised systems where appropriate.

**Eradication**

* Remove unauthorized access.
* Correct vulnerable configurations.
* Patch affected software.
* Rotate compromised secrets.

**Recovery**

* Restore affected data when necessary.
* Verify database integrity.
* Re-establish secure application connections.
* Monitor systems closely after restoration.

**Lessons learned**

* Document the incident.
* Identify the root cause.
* Improve preventive controls.
* Update operational procedures.
* Test corrective actions.

# 🗁 Database Security Risk Matrix

A risk matrix helps prioritize security issues according to their likelihood and impact.

| Risk | Likelihood | Impact | Priority |
| --- | --- | --- | --- |
| Public database exposure | Medium | Critical | Critical |
| Weak database credentials | High | High | Critical |
| SQL injection | Medium | Critical | Critical |
| Unencrypted backups | Medium | High | High |
| Excessive application privileges | High | High | Critical |
| Missing audit logs | Medium | Medium | Medium |
| Unsupported database version | Medium | High | High |
| Missing restore testing | Medium | Critical | High |

Actual risk ratings should be based on the organization's threat model, exposure, data sensitivity, and operational environment.

# 🗁 Security Review Schedule

A security checklist should be part of an ongoing maintenance process.

| Frequency | Recommended activity |
| --- | --- |
| Daily | Review critical alerts, backup failures, and availability |
| Weekly | Review authentication anomalies and security events |
| Monthly | Review permissions, accounts, and configuration changes |
| Quarterly | Conduct a broader access and security assessment |
| Annually | Review architecture, incident response, and disaster recovery |
| After an incident | Perform immediate investigation and corrective review |
| After major changes | Reassess permissions, network exposure, and encryption |

The schedule should be adapted to the sensitivity and criticality of the database environment.

# 🗁 Practical Security Assessment

Use the following assessment template when reviewing a database deployment.

**Assessment information**

```text
Database System:
Database Version:
Environment:
Assessment Date:
Responsible Team:
Database Owner:
Application Owner:
```

**Security findings**

| Finding | Risk | Recommended action | Status |
| --- | --- | --- | --- |
| Example: Shared application account | High | Create separate service accounts | Open |
| Example: Unencrypted backup storage | High | Enable backup encryption | Open |
| Example: Excessive database privileges | Medium | Apply least privilege | In progress |

**Suggested status values**

```text
Not Started
In Progress
Implemented
Verified
Accepted Risk
```

A security control should be marked `Verified` only after its implementation has been tested.

# 🗁 Final Database Security Checklist

Use this condensed checklist during a final security review.

**Infrastructure**

* [ ] Supported database version.
* [ ] Secure installation and configuration.
* [ ] Restricted network exposure.
* [ ] Dedicated service account.
* [ ] Firewall and private network controls.

**Identity and access**

* [ ] Strong authentication.
* [ ] Individual database identities.
* [ ] Role-based access control.
* [ ] Least privilege.
* [ ] Regular permission audits.
* [ ] Restricted administrative access.

**Application security**

* [ ] Parameterized queries.
* [ ] Input validation.
* [ ] Secure ORM usage.
* [ ] Row-level authorization where required.
* [ ] Secure API responses.
* [ ] No exposed database credentials.

**Secrets and encryption**

* [ ] Secure secrets storage.
* [ ] Credential rotation.
* [ ] TLS for network connections.
* [ ] Encryption at rest where required.
* [ ] Encryption of sensitive fields where appropriate.
* [ ] Secure encryption-key management.

**Operations**

* [ ] Database auditing.
* [ ] Security monitoring.
* [ ] Patch management.
* [ ] Encrypted backups.
* [ ] Tested restore procedures.
* [ ] Documented incident response.
* [ ] Periodic security assessments.

# 🗁 Knowledge Check

1. What are the three properties of the CIA triad?
2. Why should database services not be exposed directly to the public internet?
3. What is the difference between authentication and authorization?
4. How does least privilege reduce database security risks?
5. Why should applications use parameterized SQL queries?
6. What is the purpose of Row-Level Security?
7. Why should database backups be encrypted?
8. What is the difference between encryption in transit and encryption at rest?
9. Why should database credentials be stored in a secrets manager?
10. What is the purpose of database audit logging?
11. Why is replication not a replacement for backup?
12. What are RPO and RTO?
13. Why should database permissions be reviewed periodically?
14. What steps should be taken after a database credential is compromised?
15. Why should security controls be tested after implementation?

# 🗁 Key Takeaways

* Database security requires multiple layers of protection.
* Authentication establishes identity, while authorization controls permitted operations.
* Least privilege reduces the potential impact of compromised accounts.
* Parameterized queries are the primary defense against SQL injection.
* TLS, storage encryption, and backup encryption protect different parts of the data lifecycle.
* Secrets management and key management are essential security responsibilities.
* Auditing and monitoring help detect suspicious activity.
* Regular patching reduces exposure to known vulnerabilities.
* Backups must be protected and restoration procedures tested.
* Incident response should include detection, containment, recovery, and lessons learned.
* Security is an ongoing operational process rather than a one-time configuration task.

# 🗁 Further Reading

* OWASP Database Security Cheat Sheet: <https://cheatsheetseries.owasp.org/>
* OWASP SQL Injection Prevention: <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>
* OWASP Secrets Management: <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
* OWASP Cryptographic Storage: <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
* PostgreSQL Security Documentation: <https://www.postgresql.org/docs/current/security.html>
* MySQL Security Documentation: <https://dev.mysql.com/doc/refman/8.4/en/security.html>
* MongoDB Security Checklist: <https://www.mongodb.com/docs/manual/administration/security-checklist/>
* Redis Security: <https://redis.io/docs/latest/operate/oss_and_stack/management/security/>
* NIST Cybersecurity Framework: <https://www.nist.gov/cyberframework>
* CIS Benchmarks: <https://www.cisecurity.org/cis-benchmarks>

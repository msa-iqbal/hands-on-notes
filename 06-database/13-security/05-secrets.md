# Database Secrets Management

Database secrets management is the process of securely creating, storing, distributing, accessing, rotating, and revoking sensitive credentials used by database systems and applications.

Database secrets include:

* Database usernames and passwords.
* Connection strings containing credentials.
* Database administrator credentials.
* API keys used by database services.
* TLS private keys and certificates.
* Encryption keys.
* Cloud database access tokens.
* Backup encryption credentials.
* Replication authentication credentials.

Poor secrets management can expose an entire database infrastructure, even when database permissions and application queries are correctly configured.

# 🗁 Why Secrets Management Matters

Consider a web application connecting to PostgreSQL.

```javascript
const pool = new Pool({
    host: "localhost",
    user: "postgres",
    password: "admin123",
    database: "app_db"
});
```

This example has several security problems:

* Credentials are hardcoded in application source code.
* The application connects using an administrative account.
* Credentials may accidentally enter version control.
* Developers and deployment systems may gain unnecessary access.
* Rotating credentials requires modifying application code.

A secure implementation separates credentials from source code and retrieves them through an appropriate secrets-management mechanism.

# 🗁 Types of Database Secrets

| Secret | Purpose |
| --- | --- |
| Database password | Authenticates a database user |
| Connection string | Contains database connection information and potentially credentials |
| API key | Authenticates access to an external service |
| TLS private key | Supports secure communication |
| Encryption key | Encrypts or decrypts sensitive data |
| Backup credential | Authorizes access to backup storage |
| Cloud access token | Authenticates access to managed database services |
| Replication credential | Authenticates replication connections |

Not every configuration value is a secret.

For example, a database hostname or port may be ordinary configuration, while a connection string containing a password is sensitive.

# 🗁 Common Secrets Management Mistakes

**Hardcoding credentials**

Putting passwords directly in source code makes accidental exposure more likely.

**Committing `.env` files**

Environment files may contain production database credentials and must not be committed to version control.

**Using default credentials**

Default usernames and passwords are frequently known and should be replaced.

**Sharing credentials**

Using the same database account across developers, applications, and services makes accountability and revocation difficult.

**Using excessive privileges**

A secret that authenticates as a database superuser creates unnecessary risk when exposed.

**Never rotating credentials**

Long-lived credentials increase the potential impact of accidental exposure.

**Logging secrets**

Debug logs, error messages, and monitoring systems may unintentionally capture passwords or tokens.

**Keeping secrets in container images**

Credentials embedded in Dockerfiles or image layers can be extracted by anyone with access to the image.

# 🗁 Environment Variables

Environment variables provide a common mechanism for supplying configuration and secrets to applications.

Instead of hardcoding a database password:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT ?? 5432),
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});
```

Provide the configuration through the runtime environment:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=app_runtime
DB_PASSWORD=replace-with-secret
DB_NAME=app_db
```

The application reads these values without embedding credentials in source code.

**Important environment-variable practices:**

* Keep local `.env` files out of version control.
* Restrict access to deployment environments.
* Avoid printing environment variables in logs.
* Do not expose secrets through frontend build variables.
* Use separate credentials for development, staging, and production.
* Prefer a dedicated secrets manager for production environments.

A `.gitignore` entry can prevent accidental commits:

```gitignore
.env
.env.*
!.env.example
```

The example file should contain placeholders rather than actual secrets.

```env
DB_HOST=
DB_PORT=5432
DB_USER=
DB_PASSWORD=
DB_NAME=
```

Environment variables are a delivery mechanism, not a complete secrets-management system. Their values may be visible to privileged processes, debugging tools, process inspection mechanisms, or crash-reporting systems depending on the operating environment.

# 🗁 Secrets Managers

A secrets manager is a dedicated service for securely storing and controlling access to sensitive credentials.

Examples include:

* <Entity value="HashiCorp Vault" category="software" disambig="Secrets management and identity-based access platform"/>.
* <Entity value="AWS Secrets Manager" category="software" disambig="Amazon Web Services secrets storage and rotation service"/>.
* <Entity value="Azure Key Vault" category="software" disambig="Microsoft cloud service for secrets, keys, and certificates"/>.
* <Entity value="Google Secret Manager" category="software" disambig="Google Cloud secrets storage service"/>.
* <Entity value="Doppler" category="software" disambig="Developer secrets and configuration management platform"/>.

Common capabilities include:

* Encrypted secret storage.
* Access-control policies.
* Secret versioning.
* Credential rotation.
* Audit logs.
* Temporary credential generation.
* Integration with deployment systems.
* Controlled secret distribution.

# 🗁 HashiCorp Vault

Vault provides centralized secrets management, access control, and secret lifecycle capabilities.

It supports multiple secrets engines, including database-related integrations.

**Typical workflow**

```text
Application
    |
    v
Authenticate with Vault
    |
    v
Request database credentials
    |
    v
Vault Database Secrets Engine
    |
    v
Generate or retrieve credentials
    |
    v
Application connects to database
```

Vault can generate dynamic database credentials with limited lifetimes when configured with an appropriate database secrets engine and database role.

For example, an application can request credentials for a particular database role instead of using a permanently shared password.

# 🗁 Dynamic Database Credentials

Dynamic credentials are generated when requested and can have a limited lifetime.

Unlike static credentials, they are not necessarily created manually and reused indefinitely.

A database secrets manager may:

* Generate a database username.
* Assign the username a restricted role.
* Set an expiration period.
* Return the credentials to an authorized application.
* Revoke the credentials after their lease expires.

Example conceptual workflow:

```text
Application
    |
    v
Secrets Manager
    |
    v
Generate temporary database identity
    |
    v
Grant restricted database privileges
    |
    v
Return temporary credentials
    |
    v
Application uses credentials
    |
    v
Lease expires or is revoked
```

Benefits include:

* Reduced dependence on long-lived credentials.
* Smaller exposure window after credential leakage.
* Better attribution of database access.
* Automated credential lifecycle management.

Dynamic credentials require careful connection-pool management. When a credential expires or is revoked, existing and new database connections must be handled appropriately.

# 🗁 Database Connection Strings

A database connection string describes how an application connects to a database.

PostgreSQL example:

```text
postgresql://app_runtime:password@localhost:5432/app_db
```

MySQL example:

```text
mysql://app_runtime:password@localhost:3306/app_db
```

MongoDB example:

```text
mongodb://app_runtime:password@localhost:27017/app_db
```

Connection strings may contain:

* Username.
* Password.
* Hostname.
* Port.
* Database name.
* Connection parameters.
* TLS configuration.

Treat a connection string as a secret whenever it contains credentials or sensitive connection information.

**Avoid exposing connection strings through:**

* Application logs.
* Error responses.
* Browser JavaScript.
* Public repositories.
* CI/CD build output.
* Monitoring dashboards.
* Unrestricted configuration endpoints.

# 🗁 Secrets in Node.js Applications

A Node.js application can load secrets through environment variables or a secrets manager.

**Install dotenv for local development**

```bash
npm install dotenv
```

**Create a local environment file**

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=app_runtime
DB_PASSWORD=local-development-secret
DB_NAME=app_db
```

**Load the configuration**

```javascript
import "dotenv/config";

import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});
```

**Validate required configuration**

```javascript
const requiredVariables = [
    "DB_HOST",
    "DB_USER",
    "DB_PASSWORD",
    "DB_NAME"
];

for (const variable of requiredVariables) {
    if (!process.env[variable]) {
        throw new Error(
            `Missing required configuration: ${variable}`
        );
    }
}
```

Avoid including secret values in validation error messages.

For production, inject secrets through the deployment platform or a secrets manager rather than relying on a manually maintained `.env` file.

# 🗁 Secrets in Docker

Docker applications often need database credentials at runtime.

A common mistake is embedding secrets in a Dockerfile.

**Unsafe Dockerfile**

```dockerfile
ENV DB_PASSWORD=production-password
```

This can expose credentials through image configuration and related build artifacts.

**Better approach**

Pass configuration when running the container:

```bash
docker run \
  -e DB_HOST=postgres \
  -e DB_USER=app_runtime \
  -e DB_PASSWORD="$DB_PASSWORD" \
  -e DB_NAME=app_db \
  my-application
```

For production workloads, prefer an orchestrator or secrets-management integration.

Docker Compose supports secrets for services:

```yaml
services:
  app:
    image: my-application
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

The application must read the mounted secret file:

```javascript
import fs from "node:fs";

const password = fs.readFileSync(
    "/run/secrets/db_password",
    "utf8"
).trim();
```

This example uses a local file-backed Compose secret. Its storage and protection depend on the deployment environment; it should not be confused with a fully managed production secrets vault.

# 🗁 Secrets in CI/CD Pipelines

Continuous Integration and Continuous Deployment systems often need credentials to:

* Run database migrations.
* Deploy applications.
* Execute automated tests.
* Connect to staging environments.
* Perform backup operations.

Use the CI/CD platform's protected secret-storage facility or an external secrets manager.

A secure deployment workflow:

```text
Code Repository
      |
      v
CI/CD Pipeline
      |
      v
Authenticate to Secrets Manager
      |
      v
Retrieve authorized credentials
      |
      v
Run database migration
      |
      v
Deploy application
```

Recommended practices:

* Use protected variables.
* Restrict secrets to trusted branches and environments.
* Separate deployment and runtime identities.
* Avoid printing secrets in pipeline output.
* Restrict access to pipeline configuration.
* Prefer short-lived identity-based authentication where supported.
* Audit who can modify deployment workflows.

A pull request from an untrusted contributor should not automatically receive production credentials.

# 🗁 Credential Rotation

Credential rotation means replacing existing credentials with new credentials on a planned schedule or in response to a security event.

Rotation may be necessary when:

* An employee leaves an organization.
* A credential is accidentally committed.
* A secret is exposed in logs.
* A third-party service is compromised.
* A credential reaches its configured expiration.
* Security policy requires periodic replacement.

**Basic rotation process**

```text
Create new credential
        |
        v
Grant required permissions
        |
        v
Update secret in secret manager
        |
        v
Deploy or refresh application configuration
        |
        v
Verify new connections
        |
        v
Revoke old credential
```

For databases that support multiple simultaneous users, create a new identity, migrate consumers, and revoke the old identity after verification.

Avoid changing a single shared password without considering application connection pools and dependent services.

# 🗁 Zero-Downtime Credential Rotation

Applications often maintain long-lived database connections through connection pools.

Changing a password does not necessarily terminate already authenticated database sessions, but new connections using the old password may fail.

A safer rotation strategy is to use overlapping credentials.

Example:

```text
Old credential: active
New credential: created
        |
        v
Update secret manager
        |
        v
Restart or refresh application connections
        |
        v
Verify new credential usage
        |
        v
Revoke old credential
```

This approach requires separate database identities or another mechanism that permits overlapping credentials.

For PostgreSQL, one possible design is to maintain two login roles with access to the same restricted application role.

```sql
CREATE ROLE app_permissions NOLOGIN;

GRANT CONNECT ON DATABASE app_db
TO app_permissions;

GRANT USAGE ON SCHEMA public
TO app_permissions;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_permissions;

CREATE ROLE app_runtime_v1 LOGIN
PASSWORD 'old-secret';

CREATE ROLE app_runtime_v2 LOGIN
PASSWORD 'new-secret';

GRANT app_permissions TO app_runtime_v1;
GRANT app_permissions TO app_runtime_v2;
```

After moving the application to `app_runtime_v2` and verifying that old connections are no longer needed:

```sql
ALTER ROLE app_runtime_v1 NOLOGIN;
```

Then terminate or allow existing sessions to drain according to the rotation procedure, and revoke the old role membership or remove the obsolete role.

```sql
REVOKE app_permissions FROM app_runtime_v1;

DROP ROLE app_runtime_v1;
```

Object ownership, default privileges, and role membership options should be considered before removing any database role.

# 🗁 Secret Revocation

Revocation removes or disables access provided by a credential.

Examples:

**PostgreSQL**

```sql
ALTER ROLE app_runtime NOLOGIN;
```

**MySQL**

```sql
ALTER USER 'app_runtime'@'10.%' ACCOUNT LOCK;
```

**MongoDB**

```javascript
use admin

db.updateUser("app_runtime", {
  roles: []
});
```

**Redis**

```redis
ACL SETUSER app_runtime off
```

Revocation procedures differ between database systems.

Disabling a login account may not immediately terminate already authenticated sessions. Where necessary, terminate existing sessions and verify that new connections are denied.

# 🗁 Secrets in Source Control

Secrets should never be committed to public or private source repositories.

A `.gitignore` file can prevent common accidental additions:

```gitignore
.env
.env.local
.env.production
secrets/
*.pem
*.key
```

However, `.gitignore` only prevents untracked matching files from being added by normal Git operations. It does not remove files that are already tracked.

If a secret is committed:

* Revoke or rotate the exposed credential immediately.
* Remove the secret from the current source where appropriate.
* Review repository history and access logs.
* Assess whether other systems were affected.
* Clean repository history when necessary.
* Notify relevant security personnel.

Removing a secret from the latest commit does not make the old credential safe. Existing clones, forks, caches, and repository history may still contain it.

# 🗁 Secret Scanning

Secret scanning tools detect potentially exposed credentials in source code and repository history.

Examples include:

* <Entity value="Gitleaks" category="software" disambig="Open-source secret detection tool"/>.
* <Entity value="TruffleHog" category="software" disambig="Credential and secret scanning tool"/>.
* <Entity value="GitHub Secret Scanning" category="software" disambig="GitHub repository credential detection feature"/>.
* <Entity value="GitGuardian" category="software" disambig="Secrets detection and remediation platform"/>.

Example using Gitleaks:

```bash
gitleaks detect --source . --verbose
```

To scan a Git repository's history, use an appropriate Gitleaks scanning mode and configuration for the installed version.

Secret scanning should be part of the development workflow, not only a manual cleanup activity.

# 🗁 Logging and Secret Redaction

Applications should never log sensitive credentials.

**Unsafe logging**

```javascript
console.log("Database configuration:", {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD
});
```

**Safer logging**

```javascript
console.log("Database configuration loaded:", {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    database: process.env.DB_NAME
});
```

Even non-password connection details may be sensitive in some environments.

Redact credentials from:

* Application logs.
* HTTP request logs.
* Database connection errors.
* Exception reports.
* Monitoring events.
* Debugging output.
* Support tickets.

Use structured logging with explicit field selection rather than logging entire request or configuration objects.

# 🗁 Encryption and Secret Storage

Secrets managers generally encrypt stored secrets and control access through identity and authorization policies.

Important concepts include:

**Encryption at rest**

Protects secret data stored on disks or persistent storage.

**Encryption in transit**

Protects secrets while moving between applications and secret-management services.

**Access control**

Restricts which identities can retrieve or modify secrets.

**Audit logging**

Records secret access and management operations.

**Key management**

Controls encryption keys used to protect secret data.

Encryption alone is insufficient. A system must also control who can decrypt and retrieve the information.

# 🗁 Database Credentials vs Encryption Keys

Database passwords and encryption keys are both sensitive, but they serve different purposes.

| Property | Database password | Encryption key |
| --- | --- | --- |
| Primary purpose | Authenticate an identity | Encrypt or decrypt data |
| Typical use | Database login | Data protection |
| Rotation impact | Connection authentication | Data accessibility and cryptographic operations |
| Storage | Secrets manager | Key-management system or protected key store |
| Exposure impact | Unauthorized database access | Potential disclosure or loss of protected data |

Encryption keys should not be stored alongside the data they protect without an appropriate separation-of-duties design.

Key rotation also requires a strategy for decrypting data encrypted with previous key versions.

# 🗁 Production Secrets Management Checklist

**Secret storage**

* [ ] No production passwords are hardcoded.
* [ ] `.env` files are excluded from Git.
* [ ] Production secrets are stored in an approved secrets manager or secure platform.
* [ ] Container images do not contain credentials.
* [ ] Backup credentials are protected separately.

**Access control**

* [ ] Applications use dedicated database accounts.
* [ ] Database accounts follow least privilege.
* [ ] Secret retrieval is restricted by identity and environment.
* [ ] Developers do not automatically have production secret access.
* [ ] Administrative credentials are separately controlled.

**Rotation and revocation**

* [ ] Rotation procedures are documented.
* [ ] Exposed credentials can be revoked quickly.
* [ ] Applications can refresh credentials safely.
* [ ] Old credentials are revoked after migration.
* [ ] Secret access is periodically reviewed.

**Monitoring**

* [ ] Secret access is audited.
* [ ] Logs redact sensitive information.
* [ ] Repository secret scanning is enabled.
* [ ] Unexpected access triggers investigation.
* [ ] Security incidents have a credential-revocation procedure.

# 🗁 Practical Exercise

Build a secure database configuration system for a Node.js application.

Assume the application uses PostgreSQL and runs in three environments:

```text
development
staging
production
```

Implement the following:

* Load local development credentials from `.env`.
* Exclude local secret files from Git.
* Use different database identities for each environment.
* Ensure the application runtime account has no schema-management permissions.
* Validate required configuration at startup.
* Prevent credentials from appearing in application logs.
* Configure CI/CD to retrieve deployment credentials securely.
* Document a credential rotation procedure.
* Simulate credential revocation.
* Verify that the application can recover using replacement credentials.

For an advanced exercise, integrate a secrets manager and investigate dynamic database credentials.

# 🗁 Knowledge Check

1. What is database secrets management?
2. Why are hardcoded database credentials dangerous?
3. What is the purpose of environment variables?
4. Why are environment variables not a complete secrets-management solution?
5. What is a secrets manager?
6. What are dynamic database credentials?
7. What is credential rotation?
8. How can applications rotate credentials without unnecessary downtime?
9. Why should production credentials never be committed to Git?
10. What is the difference between credential revocation and credential rotation?
11. Why should secrets be redacted from application logs?
12. How do database passwords differ from encryption keys?

# 🗁 Key Takeaways

* Database secrets include passwords, connection strings, access tokens, certificates, and encryption keys.
* Secrets must never be hardcoded in application source code or committed to version control.
* Environment variables are useful for configuration delivery, but production systems benefit from dedicated secrets managers.
* Applications should use restricted database identities rather than administrative credentials.
* Dynamic credentials can reduce dependence on long-lived shared passwords.
* Credential rotation should account for active connections and application connection pools.
* Revoking a credential may require terminating existing sessions.
* Secret scanning, audit logging, and redaction help detect and reduce accidental exposure.
* Encryption, access control, and secure key management must work together.

# 🗁 Further Reading

* OWASP Secrets Management Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html>
* HashiCorp Vault Documentation: <https://developer.hashicorp.com/vault/docs>
* AWS Secrets Manager: <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html>
* Azure Key Vault: <https://learn.microsoft.com/en-us/azure/key-vault/general/overview>
* Google Secret Manager: <https://cloud.google.com/secret-manager/docs/overview>
* Docker Secrets: <https://docs.docker.com/engine/swarm/secrets/>
* Gitleaks: <https://github.com/gitleaks/gitleaks>
* TruffleHog: <https://github.com/trufflesecurity/trufflehog>

# Database Authentication Failure

A database authentication failure occurs when a database server cannot verify the identity of a client attempting to connect.

Authentication establishes whether a user, application, or service is permitted to log in using the supplied credentials and authentication method.

Unlike a network connection failure, an authentication failure generally means the client has already reached the database server. The server rejected the login attempt because of invalid credentials, an unsupported authentication method, account restrictions, or related configuration problems.

Common symptoms include:

* Application reports invalid database credentials.
* Database clients return an access-denied error.
* A database user cannot log in despite the service running.
* Authentication works locally but fails remotely.
* An application cannot authenticate after a password change.
* Database connections fail after a migration or deployment.
* Authentication works interactively but fails from an application.
* A database user has been locked, expired, or disabled.
* Authentication fails because of TLS or certificate requirements.

Common causes include:

* Incorrect username or password.
* Wrong database name or connection configuration.
* Database user does not exist.
* User is not permitted to connect from the client's host.
* Password has expired or account is locked.
* Authentication method mismatch.
* Incorrect PostgreSQL `pg_hba.conf` rules.
* MySQL user host-matching problems.
* Application uses outdated credentials.
* Secret-management configuration is incorrect.
* Authentication plugin incompatibility.
* TLS or certificate configuration problems.

# 🗁 Understand Authentication and Authorization

Authentication and authorization are related but different security processes.

* **Authentication:** Verifies the identity of the connecting user.
* **Authorization:** Determines what the authenticated user is allowed to do.

For example, a user may successfully authenticate to PostgreSQL but receive a permission error when attempting to read a table.

```mermaid
flowchart TD
    A["Client Requests Database Access"] --> B["Database Receives Connection"]
    B --> C["Identify Database User"]
    C --> D["Verify Authentication Method"]
    D --> E{"Credentials Valid?"}
    E -->|No| F["Authentication Failure"]
    E -->|Yes| G["Create Database Session"]
    G --> H["Check Database Permissions"]
    H --> I{"Operation Authorized?"}
    I -->|No| J["Authorization Failure"]
    I -->|Yes| K["Execute Database Operation"]
```

# 🗁 Identify the Authentication Error

Start by collecting the exact error message from the application, database client, or database logs.

Common PostgreSQL errors:

```text
FATAL: password authentication failed for user "appuser"
```

```text
FATAL: role "appuser" does not exist
```

```text
FATAL: no pg_hba.conf entry for host
```

```text
FATAL: role "appuser" is not permitted to log in
```

Common MySQL and MariaDB errors:

```text
ERROR 1045 (28000): Access denied for user
```

```text
ERROR 1130 (HY000): Host is not allowed to connect
```

```text
ERROR 1524 (HY000): Plugin is not loaded
```

Common MongoDB errors:

```text
MongoServerError: Authentication failed
```

Interpret the error before changing configuration.

| Error | Possible cause |
|---|---|
| Password authentication failed | Incorrect password or incompatible authentication configuration |
| User does not exist | Incorrect username or missing database account |
| Access denied | Invalid credentials or account host restrictions |
| No `pg_hba.conf` entry | PostgreSQL client authentication rule does not match |
| Host is not allowed | MySQL account does not permit the client's source host |
| Authentication plugin error | Unsupported or unavailable authentication plugin |
| Account locked | User account is administratively locked |
| Database authentication failed | Incorrect authentication database or connection configuration |

# 🗁 Verify the Database Username

Check the username configured in the application.

Example environment configuration:

```env
DB_HOST=db.example.com
DB_PORT=5432
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=your_password
```

Verify:

* Username spelling.
* Letter casing where relevant.
* Database connection configuration.
* Environment-specific credentials.
* Secret or configuration source.
* Whether the application is using the expected database account.

Avoid assuming that a successful connection using an administrator account proves that the application account is configured correctly.

# 🗁 Verify the Database Password

An incorrect or outdated password is one of the most common authentication problems.

Check whether:

* The password was recently changed.
* The application still uses an old password.
* The password contains special characters.
* Environment variables are loaded correctly.
* The deployment system has the latest secret.
* The application uses the correct configuration file.
* A password rotation process updated all dependent services.

Test PostgreSQL authentication:

```bash
psql \
  -h db.example.com \
  -p 5432 \
  -U appuser \
  -d appdb \
  -W
```

Test MySQL authentication:

```bash
mysql \
  -h db.example.com \
  -P 3306 \
  -u appuser \
  -p \
  appdb
```

The `-p` option prompts for the password instead of requiring it in the command line.

Do not put production passwords directly into shell commands, scripts, or shared configuration examples.

# 🗁 Fix PostgreSQL Password Authentication Failure

PostgreSQL stores database roles and their authentication information internally.

Connect using an authorized administrative account:

```bash
sudo -u postgres psql
```

List database roles:

```sql
\du
```

Check whether the application role exists:

```sql
SELECT
    rolname,
    rolcanlogin,
    rolsuper,
    rolvaliduntil
FROM pg_roles
WHERE rolname = 'appuser';
```

If the role exists but its password is incorrect or unknown, reset it using an authorized administrative session:

```sql
\password appuser
```

The command prompts for the new password without requiring the password to appear in SQL command history.

Alternatively, use:

```sql
ALTER ROLE appuser WITH PASSWORD 'new_secure_password';
```

The second method places the password directly in the SQL statement. Avoid using it where command history, audit logs, or query logging could expose credentials.

Test the updated credentials:

```bash
psql \
  -h localhost \
  -U appuser \
  -d appdb \
  -W
```

Update the application's secret or environment configuration with the new password.

Restart or reload the application when required so that it uses the updated credentials.

# 🗁 Verify PostgreSQL Role Login Permission

A PostgreSQL role may exist but be unable to log in.

Inspect the role:

```sql
SELECT
    rolname,
    rolcanlogin
FROM pg_roles
WHERE rolname = 'appuser';
```

If login permission is disabled, an authorized administrator can enable it:

```sql
ALTER ROLE appuser WITH LOGIN;
```

Verify:

```sql
SELECT rolcanlogin
FROM pg_roles
WHERE rolname = 'appuser';
```

The role should have login permission when it is intended to be used as a database login account.

Do not grant login permission to roles that are deliberately designed only for privilege grouping.

# 🗁 Check PostgreSQL Password Expiration

PostgreSQL roles can have password validity restrictions.

Inspect the role:

```sql
SELECT
    rolname,
    rolvaliduntil
FROM pg_roles
WHERE rolname = 'appuser';
```

If the password has expired, an authorized administrator can update its validity period according to the organization's password policy.

Example:

```sql
ALTER ROLE appuser
VALID UNTIL 'infinity';
```

This removes the role's password-expiration deadline. Use it only when permanent validity is consistent with the organization's security requirements.

For time-limited credentials, configure an appropriate expiration date instead.

# 🗁 Fix PostgreSQL `pg_hba.conf` Authentication Problems

PostgreSQL uses `pg_hba.conf` to determine which clients can connect, which databases and users they can access, and which authentication methods are permitted.

A common error is:

```text
FATAL: no pg_hba.conf entry for host "192.168.1.50", user "appuser", database "appdb"
```

Find the active configuration file:

```sql
SHOW hba_file;
```

Open the reported file:

```bash
sudo nano /path/to/pg_hba.conf
```

Example rule for a specific application server:

```conf
host    appdb    appuser    192.168.1.50/32    scram-sha-256
```

Example rule for an approved application subnet:

```conf
host    appdb    appuser    192.168.1.0/24    scram-sha-256
```

The rule specifies:

* Connection type: `host`.
* Database: `appdb`.
* User: `appuser`.
* Client network: `192.168.1.0/24`.
* Authentication method: `scram-sha-256`.

Check for configuration errors:

```sql
SELECT *
FROM pg_hba_file_rules
WHERE error IS NOT NULL;
```

Reload PostgreSQL:

```sql
SELECT pg_reload_conf();
```

Alternatively:

```bash
sudo systemctl reload postgresql
```

Important considerations:

* PostgreSQL uses the first matching authentication rule.
* A later rule does not override an earlier matching rule.
* The client source IP must match the configured address range.
* Database and username matching must be correct.
* Authentication methods must be compatible with the role's password configuration.
* Avoid unrestricted network access.

Do not solve an authentication problem by changing every client rule to `trust`.

# 🗁 Understand PostgreSQL Authentication Methods

PostgreSQL supports several authentication methods.

| Method | Purpose |
|---|---|
| `scram-sha-256` | Secure password authentication using SCRAM-SHA-256 |
| `md5` | Legacy password authentication method |
| `peer` | Uses the operating system user identity for local connections |
| `ident` | Uses an ident service to identify the client |
| `trust` | Allows matching connections without password authentication |
| `reject` | Explicitly rejects matching connections |
| `cert` | Uses client TLS certificates for authentication |

For most password-based application connections, `scram-sha-256` is a suitable choice when supported by the PostgreSQL version and client drivers.

Inspect the active authentication rules rather than changing the authentication method without understanding the existing configuration.

# 🗁 Fix MySQL Access Denied Errors

MySQL and MariaDB identify accounts using both username and host information.

For example:

```text
'appuser'@'localhost'
```

and:

```text
'appuser'@'192.168.1.50'
```

are distinct account identities.

Connect using an authorized administrative account:

```bash
sudo mysql
```

List database users:

```sql
SELECT
    User,
    Host,
    plugin
FROM mysql.user;
```

Check whether the expected account exists:

```sql
SELECT
    User,
    Host,
    plugin
FROM mysql.user
WHERE User = 'appuser';
```

An application connecting remotely may require an account matching its source host.

Create a dedicated account for a specific application server:

```sql
CREATE USER 'appuser'@'192.168.1.50'
IDENTIFIED BY 'new_secure_password';
```

Grant only the required privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON appdb.*
TO 'appuser'@'192.168.1.50';
```

Inspect the grants:

```sql
SHOW GRANTS FOR 'appuser'@'192.168.1.50';
```

If the account already exists, reset its password:

```sql
ALTER USER 'appuser'@'192.168.1.50'
IDENTIFIED BY 'new_secure_password';
```

Test the connection from the application server:

```bash
mysql \
  -h db.example.com \
  -P 3306 \
  -u appuser \
  -p \
  appdb
```

Avoid creating unrestricted accounts such as `'appuser'@'%'` unless broad host access is explicitly required and protected by additional network controls.

# 🗁 Understand MySQL User Host Matching

MySQL account identity includes the username and host component.

Examples:

```text
'appuser'@'localhost'
'appuser'@'192.168.1.50'
'appuser'@'192.168.1.%'
'appuser'@'%'
```

These account definitions do not represent the same access scope.

Inspect available accounts:

```sql
SELECT
    User,
    Host
FROM mysql.user
ORDER BY User, Host;
```

Inspect the account used for the current session:

```sql
SELECT
    USER(),
    CURRENT_USER();
```

* `USER()` reports the username and client host presented by the connection.
* `CURRENT_USER()` identifies the MySQL account used for privilege checking.

If a connection uses an unexpected account definition, review the host-matching rules and create or update the appropriate account.

# 🗁 Fix MySQL Authentication Plugin Problems

MySQL accounts use authentication plugins to verify credentials.

Inspect the configured plugin:

```sql
SELECT
    User,
    Host,
    plugin
FROM mysql.user
WHERE User = 'appuser';
```

Common authentication plugins include:

* `caching_sha2_password`
* `mysql_native_password`
* `auth_socket`

A client library may not support the authentication plugin configured for an account.

Check:

* MySQL server version.
* Database driver version.
* Client library compatibility.
* Authentication plugin availability.
* TLS configuration.
* Application runtime compatibility.

For supported MySQL clients, prefer modern authentication mechanisms such as `caching_sha2_password` when appropriate.

Do not switch to an older authentication plugin merely to hide a client compatibility problem. Upgrade or configure the client where possible.

# 🗁 Fix MySQL Account Locking and Password Expiration

MySQL accounts may be locked or subject to password-expiration policies.

Inspect account status:

```sql
SELECT
    User,
    Host,
    account_locked,
    password_expired
FROM mysql.user
WHERE User = 'appuser';
```

If an account is intentionally locked and must be restored, an authorized administrator can unlock it:

```sql
ALTER USER 'appuser'@'192.168.1.50' ACCOUNT UNLOCK;
```

If the password has expired, reset it according to the organization's credential policy:

```sql
ALTER USER 'appuser'@'192.168.1.50'
IDENTIFIED BY 'new_secure_password';
```

Verify the account state again after the change.

Do not automatically unlock accounts when a lock is part of a security incident or account-protection policy.

# 🗁 Fix MongoDB Authentication Failures

MongoDB authentication depends on the configured username, password, authentication mechanism, and authentication database.

A common issue occurs when the user is authenticated against the wrong database.

Example connection:

```bash
mongosh \
  "mongodb://db.example.com:27017/appdb" \
  --username appuser \
  --password \
  --authenticationDatabase admin
```

The `--password` option without a value prompts for the password.

The authentication database is not necessarily the same as the database used by the application.

Check:

* Username.
* Password.
* Authentication database.
* Authentication mechanism.
* Database user roles.
* Connection string.
* TLS requirements.

Inspect users from an authorized MongoDB administrative session:

```javascript
use admin

db.getUsers()
```

Inspect a user's assigned roles:

```javascript
db.getUser("appuser")
```

If the user belongs to another authentication database, inspect the account there instead.

Update the application connection string with the correct authentication database and credentials.

# 🗁 Fix Authentication Problems in Docker

Applications running in Docker may continue using outdated credentials after a password change.

Inspect Compose configuration:

```bash
docker compose config
```

This command can display resolved configuration values, including sensitive environment variables. Avoid sharing its output publicly.

Inspect running containers:

```bash
docker compose ps
```

Inspect application logs:

```bash
docker compose logs app
```

Inspect database logs:

```bash
docker compose logs database
```

Check the application's environment configuration:

```bash
docker compose exec app printenv DB_USER
```

Avoid printing password variables in shared terminal sessions or logs.

If the application configuration or secrets have changed, recreate the affected application container:

```bash
docker compose up -d --force-recreate app
```

Verify that:

* Application credentials match the database account.
* The database user exists.
* The account permits connections from the application.
* Docker secrets or environment variables are correctly mounted.
* The application has been recreated when necessary.

Important: Updating a Compose environment variable does not automatically update the password stored inside an existing database account.

Both sides must use matching credentials.

# 🗁 Fix Authentication Problems in Kubernetes

Kubernetes applications commonly retrieve database credentials from Secrets.

Inspect application resources:

```bash
kubectl get deployments
```

List Secrets:

```bash
kubectl get secrets
```

Inspect Secret metadata:

```bash
kubectl describe secret database-credentials
```

Do not use commands that print decoded passwords in shared terminal output.

Inspect the application deployment:

```bash
kubectl describe deployment app
```

Check application logs:

```bash
kubectl logs deployment/app
```

Inspect the environment variable references:

```bash
kubectl get deployment app -o yaml
```

Verify:

* Secret name.
* Secret key names.
* Environment variable references.
* Namespace.
* Secret mounting configuration.
* Application deployment version.
* Database account credentials.

After updating a Secret, applications consuming it through environment variables generally need to be restarted to receive the new values.

Restart the deployment when appropriate:

```bash
kubectl rollout restart deployment/app
```

Monitor the rollout:

```bash
kubectl rollout status deployment/app
```

Updating a Kubernetes Secret does not automatically change the corresponding database user's password. Coordinate the credential update on both sides.

# 🗁 Fix Environment Variable and Secret Problems

An application may authenticate successfully from a terminal but fail when launched through a service manager, container, or deployment pipeline.

This often happens because different execution environments load different credentials.

Check environment variables:

```bash
printenv | grep '^DB_'
```

For a specific variable:

```bash
printenv DB_USER
```

Inspect application service configuration:

```bash
sudo systemctl cat myapp
```

Inspect systemd environment files referenced by the service:

```bash
sudo systemctl show myapp --property=EnvironmentFiles
```

Verify:

* Correct environment file.
* Correct deployment environment.
* Secret version.
* Variable names.
* File permissions.
* Application process restart.
* Configuration precedence.

Do not print or expose password values while debugging.

Use a secret manager or protected environment configuration instead of storing production passwords in source control.

# 🗁 Fix Authentication After Password Rotation

Password rotation can cause application outages when the database password changes but dependent applications continue using the previous value.

A coordinated rotation process should:

1. Identify all applications using the database account.
2. Generate a new secure credential.
3. Update the database account password.
4. Update the corresponding application secret.
5. Restart or refresh affected application processes.
6. Verify database authentication.
7. Monitor application logs.
8. Confirm that no service continues using the previous credential.

For systems requiring zero-downtime rotation, consider using separate application accounts or a carefully designed credential-transition procedure.

Do not assume that restarting the database is necessary after changing a user's password. The application usually needs to reload its credentials.

# 🗁 Inspect Database Authentication Logs

Database logs can identify whether the failure is caused by invalid passwords, missing users, host restrictions, or authentication configuration.

PostgreSQL:

```bash
sudo journalctl -u postgresql -n 200 --no-pager
```

MySQL:

```bash
sudo journalctl -u mysql -n 200 --no-pager
```

MariaDB:

```bash
sudo journalctl -u mariadb -n 200 --no-pager
```

Depending on the database installation, logs may also be stored in dedicated log files.

Search PostgreSQL logs for authentication failures:

```bash
sudo journalctl -u postgresql --no-pager | grep -i authentication
```

Search MySQL logs:

```bash
sudo journalctl -u mysql --no-pager | grep -i access
```

Look for:

* Failed usernames.
* Client source addresses.
* Authentication method errors.
* Missing database roles.
* Host restrictions.
* Account lock events.
* Password expiration.
* TLS errors.

Avoid enabling verbose authentication logging without considering credential exposure and log retention.

# 🗁 Security Best Practices

* Use unique database accounts for individual applications.
* Apply least-privilege access.
* Use strong, randomly generated passwords.
* Store credentials in a secret manager.
* Rotate credentials according to organizational policy.
* Restrict database accounts by source host or network.
* Prefer secure authentication mechanisms.
* Require encrypted connections where appropriate.
* Avoid unrestricted host access.
* Never commit production credentials to Git repositories.
* Do not place passwords in command-line arguments.
* Avoid logging passwords or complete connection strings.
* Monitor repeated authentication failures.
* Review database account permissions regularly.
* Disable unused database accounts.
* Investigate unexpected account lockouts.
* Use separate administrative and application accounts.
* Keep database drivers and authentication libraries updated.

# 🗁 Authentication Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Database Authentication Failure"] --> B["Collect Exact Error"]
    B --> C{"Database User Exists?"}
    C -->|No| D["Create or Correct Database Account"]
    C -->|Yes| E["Verify Username and Password"]
    E --> F{"Credentials Valid?"}
    F -->|No| G["Reset Password and Update Application Secret"]
    F -->|Yes| H["Check Account Login and Lock Status"]
    H --> I{"Account Can Authenticate?"}
    I -->|No| J["Correct Account State"]
    I -->|Yes| K["Check Host and Authentication Rules"]
    K --> L{"Client Matches Rules?"}
    L -->|No| M["Correct Host Restrictions or pg_hba.conf"]
    L -->|Yes| N["Check Authentication Plugin and TLS"]
    N --> O{"Authentication Compatible?"}
    O -->|No| P["Fix Client, Plugin or Certificate Configuration"]
    O -->|Yes| Q["Test Application Connection"]
    Q --> R["Monitor Logs and Verify Recovery"]
```

# 🗁 Verification Checklist

After resolving a database authentication failure, verify:

* [ ] Correct database server and port are configured.
* [ ] Database username is correct.
* [ ] Database password is valid.
* [ ] Database account exists.
* [ ] Account is permitted to log in.
* [ ] Account is not unexpectedly locked.
* [ ] Password validity is appropriate.
* [ ] PostgreSQL `pg_hba.conf` rules match the client.
* [ ] MySQL host restrictions match the client source.
* [ ] Authentication plugin is supported by the client.
* [ ] TLS configuration is valid when required.
* [ ] Application secrets contain the current credentials.
* [ ] Containers or application processes have loaded updated credentials.
* [ ] Database privileges are appropriate for the application.
* [ ] Direct database login succeeds.
* [ ] Application can authenticate successfully.
* [ ] Authentication failures no longer appear in logs.
* [ ] Credentials are not exposed in source code or logs.

# 🗁 Summary

Database authentication failures occur when a database cannot verify a client's identity or accept its configured authentication method.

The most effective troubleshooting approach is to:

1. Identify the exact authentication error.
2. Verify the database username and password.
3. Confirm that the database account exists and can log in.
4. Inspect account restrictions and password expiration.
5. Check PostgreSQL authentication rules or MySQL host matching.
6. Verify authentication plugin and TLS compatibility.
7. Update application secrets after credential changes.
8. Restart affected application processes when required.
9. Test authentication directly with a database client.
10. Monitor logs to confirm that authentication failures have stopped.

A successful authentication test confirms that the client can establish a database session. Database permissions must still be checked separately to ensure the application can perform its required operations.

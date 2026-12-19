# Secret Rotation

Secret rotation is the process of replacing an existing secret with a new value to reduce the risk of unauthorized access.

Secrets include database passwords, API keys, access tokens, SSH keys, TLS certificates, encryption keys, and cloud credentials.

Over time, credentials may become exposed, shared with too many systems, or retained longer than necessary. Rotation limits how long a compromised or outdated credential remains useful.

In DevOps, secret rotation is an important part of infrastructure security, application deployment, and credential lifecycle management.

# 🗁 What Is Secret Rotation?

Secret rotation replaces an existing credential with a new credential and updates the systems that depend on it.

For example:

```text
Existing Database Password
          |
          v
Generate New Password
          |
          v
Update Database Credential
          |
          v
Update Application Configuration
          |
          v
Verify Application Connectivity
          |
          v
Revoke Old Password
```

A successful rotation ensures that authorized applications continue working with the new credential while the old credential becomes invalid.

# 🗁 Why Secret Rotation Matters

Secret rotation reduces the security risks associated with long-lived credentials.

Its primary benefits include:

* Limiting the useful lifetime of exposed credentials.
* Reducing the impact of credential theft.
* Replacing weak or outdated passwords.
* Supporting security and compliance requirements.
* Improving access control.
* Removing credentials from former employees or services.
* Maintaining a controlled credential lifecycle.
* Reducing dependence on permanent access tokens.

Rotation is especially important for credentials that provide access to production databases, cloud infrastructure, deployment systems, and external APIs.

# 🗁 Types of Secret Rotation

Different secret types require different rotation procedures.

| Secret Type | Rotation Method |
|---|---|
| Database Password | Generate and apply a new database password |
| API Key | Create a replacement key and revoke the old key |
| OAuth Client Secret | Generate a new client secret and update applications |
| SSH Key | Generate a replacement key and update authorized keys |
| TLS Certificate | Issue and deploy a replacement certificate |
| Cloud Credentials | Replace static credentials or use temporary identity credentials |
| Encryption Key | Introduce a new key and manage data re-encryption where necessary |
| Signing Key | Introduce a new signing key and manage verification compatibility |

Not every secret can be rotated in the same way. Some credentials support multiple active versions, while others require carefully coordinated changes.

# 🗁 Manual Secret Rotation

Manual rotation is performed by an administrator or authorized operator.

Example database password rotation:

1. Generate a new password.
2. Update the database account.
3. Update the application's secret configuration.
4. Restart or reload affected services if necessary.
5. Verify database connectivity.
6. Revoke or invalidate the previous password.
7. Record the rotation event.

Example password generation:

```bash
openssl rand -base64 32
```

The generated value should be transferred through an approved secret-management mechanism rather than pasted into source code or shared through unsecured communication channels.

Manual rotation can work for small environments but becomes difficult when many applications depend on the same credential.

# 🗁 Automated Secret Rotation

Automated rotation uses scripts, secret managers, cloud services, or infrastructure automation to replace credentials.

A typical workflow:

```text
Rotation Scheduler
        |
        v
Generate New Credential
        |
        v
Update Target Service
        |
        v
Store New Secret Version
        |
        v
Update Application Access
        |
        v
Verify Connectivity
        |
        v
Revoke Previous Credential
        |
        v
Record Audit Event
```

Automation reduces repetitive work and improves consistency.

However, automated rotation must include failure handling, validation, rollback planning, and monitoring.

# 🗁 Secret Rotation Strategies

There are several approaches to rotating secrets.

**Immediate Rotation**

The old credential is replaced immediately.

```text
Old Credential: Active
          |
          v
Replace Credential
          |
          v
Old Credential: Revoked
New Credential: Active
```

This approach is appropriate when a credential is compromised and immediate invalidation is necessary.

It may cause service interruption if dependent applications are not updated before the old credential becomes invalid.

**Overlapping Rotation**

The old and new credentials remain valid temporarily.

```text
Old Credential: Active
New Credential: Created
          |
          v
Both Credentials Active
          |
          v
Applications Move to New Credential
          |
          v
Old Credential Revoked
```

This approach supports gradual migration and reduces downtime.

It requires systems that support multiple simultaneously valid credentials.

**Rolling Rotation**

Credentials are updated incrementally across multiple application instances.

```text
Application Instances
        |
        +---- Instance 1: New Credential
        |
        +---- Instance 2: Old Credential
        |
        +---- Instance 3: Old Credential
                 |
                 v
          Continue Rotation
                 |
                 v
        All Instances Updated
```

Rolling rotation is useful in distributed systems where applications must remain available during updates.

**Scheduled Rotation**

Credentials are replaced according to a predefined schedule.

Examples include:

* Every 30 days.
* Every 60 days.
* Every 90 days.
* According to an organization-specific security policy.

Rotation frequency should reflect credential risk, exposure, usage, and applicable security requirements. Frequent rotation without reliable automation can introduce operational failures.

# 🗁 Zero-Downtime Secret Rotation

Zero-downtime rotation aims to replace credentials without interrupting application availability.

A common approach uses overlapping credentials.

Example:

```text
Step 1: Existing Credential
        |
        v
Step 2: Create Replacement Credential
        |
        v
Step 3: Allow Both Credentials
        |
        v
Step 4: Update Application Instances
        |
        v
Step 5: Verify All Instances
        |
        v
Step 6: Revoke Existing Credential
```

This method requires the target service to support multiple credentials or accounts.

For database systems, a separate application account can be created with equivalent permissions. Applications can migrate to the new account before the old account is disabled.

Zero-downtime rotation depends on application architecture, credential compatibility, and the ability to maintain overlapping access.

# 🗁 Database Password Rotation

Database credentials are among the most important secrets in application infrastructure.

Consider a PostgreSQL application account.

Create a replacement account:

```sql
CREATE ROLE app_user_v2
WITH LOGIN PASSWORD 'replacement-password';
```

Grant the required permissions:

```sql
GRANT CONNECT ON DATABASE application_db
TO app_user_v2;
```

Connect to the application database and grant appropriate schema permissions:

```sql
GRANT USAGE ON SCHEMA public
TO app_user_v2;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user_v2;
```

Grant appropriate sequence permissions if required:

```sql
GRANT USAGE, SELECT, UPDATE
ON ALL SEQUENCES IN SCHEMA public
TO app_user_v2;
```

Update the application to use the replacement account:

```env
DATABASE_USER=app_user_v2
DATABASE_PASSWORD=replacement-password
```

Verify application connectivity and database operations.

After all application instances have migrated, revoke access from the old account:

```sql
ALTER ROLE app_user NOLOGIN;
```

After confirming that the old account is no longer required, it can be removed:

```sql
DROP ROLE app_user;
```

Production database rotation requires reviewing ownership, privileges, connection pools, background jobs, migrations, and other dependent workloads before removing the old account.

# 🗁 API Key Rotation

API keys commonly authenticate applications to external services.

A safe rotation process usually follows these steps:

1. Create a replacement API key through the provider.
2. Store the new key in the secret manager.
3. Update the application configuration.
4. Deploy or reload the application.
5. Verify successful API requests.
6. Monitor authentication failures.
7. Revoke the previous API key.

Example:

```text
Payment Provider
      |
      +---- API Key V1: Active
      |
      +---- API Key V2: Created
                    |
                    v
             Update Application
                    |
                    v
             Verify API Requests
                    |
                    v
             Revoke API Key V1
```

If the provider supports multiple active keys, overlapping rotation can reduce downtime.

If a key has been exposed, revoke it according to the incident response procedure rather than waiting for the next scheduled rotation.

# 🗁 SSH Key Rotation

SSH keys authenticate users and automation systems to remote servers.

A new key pair can be generated:

```bash
ssh-keygen -t ed25519 -C "deployment-key-2026"
```

This creates a private key and a corresponding public key.

Install the new public key on the target server:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@server.example.com
```

Test authentication with the new key:

```bash
ssh -i ~/.ssh/id_ed25519 deploy@server.example.com
```

After confirming access, remove the old public key from the appropriate `authorized_keys` file.

For automated deployment systems, update the CI/CD secret store before removing the old key.

Never copy the private key into a public repository or expose it through deployment logs.

# 🗁 TLS Certificate Rotation

TLS certificates have validity periods and must be renewed or replaced before expiration.

A typical certificate rotation process:

```text
Existing Certificate
        |
        v
Generate New Private Key or CSR
        |
        v
Obtain New Certificate
        |
        v
Install Certificate and Chain
        |
        v
Validate TLS Configuration
        |
        v
Reload Web Server
        |
        v
Verify HTTPS Connectivity
```

For Nginx, validate configuration before reloading:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Inspect the certificate presented by a server:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Certificate rotation should include monitoring for expiration, chain errors, hostname mismatches, and private-key handling issues.

# 🗁 Encryption Key Rotation

Encryption key rotation replaces cryptographic keys used to protect data.

It is more complex than changing an ordinary password because existing data may have been encrypted using the previous key.

A common approach is envelope encryption.

```text
Encrypted Data
      |
      v
Encrypted Data Encryption Key
      |
      v
Key Encryption Key
      |
      v
Key Management Service
```

When rotating the Key Encryption Key, a system may re-encrypt the Data Encryption Key without decrypting and re-encrypting all application data.

When rotating the Data Encryption Key, existing encrypted data may require re-encryption or a controlled migration strategy.

Key rotation must preserve the ability to decrypt historical data for as long as that data remains required.

Old encryption keys should not be destroyed until all required data, backups, and recovery processes have been addressed.

# 🗁 Secret Rotation in HashiCorp Vault

HashiCorp Vault supports multiple secret-management workflows, including dynamic credentials and secret versioning.

For a Key-Value version 2 secret engine, a new secret version can be written:

```bash
vault kv put secret/application \
  database_password="new-password"
```

Read the latest version:

```bash
vault kv get secret/application
```

List secret metadata and versions:

```bash
vault kv metadata get secret/application
```

For dynamic database credentials, Vault can issue temporary credentials with a defined lease duration.

Example configuration concept:

```text
Application
    |
    v
Vault Database Secret Engine
    |
    v
Generate Temporary Database Credential
    |
    v
Application Uses Credential
    |
    v
Lease Expires or Is Revoked
```

Dynamic credential generation reduces the need to manually distribute permanent database passwords.

Vault policies, authentication methods, database roles, lease settings, and revocation behavior must be configured correctly.

# 🗁 Secret Rotation in AWS Secrets Manager

AWS Secrets Manager supports secret versioning and rotation workflows.

A secret can be created with:

```bash
aws secretsmanager create-secret \
  --name production/database \
  --secret-string '{"username":"app_user","password":"initial-password"}'
```

A new version can be stored:

```bash
aws secretsmanager put-secret-value \
  --secret-id production/database \
  --secret-string '{"username":"app_user","password":"replacement-password"}'
```

AWS Secrets Manager uses staging labels to identify versions, including `AWSCURRENT` and `AWSPREVIOUS`.

Applications should retrieve the intended version through the approved secret-management integration.

For automated rotation, Secrets Manager can invoke a configured rotation function. The function coordinates credential changes with the target service.

A typical rotation sequence includes:

* Create a pending secret version.
* Apply the replacement credential to the target system.
* Verify that the replacement credential works.
* Promote the pending version to the current version.
* Complete the rotation workflow.

The exact implementation depends on the target database or service.

# 🗁 Secret Rotation in Kubernetes

Kubernetes workloads can receive secrets through environment variables or mounted volumes.

When a Secret is updated, the behavior depends on how the workload consumes it.

**Environment Variables**

Environment variables are established when a container starts. Updating the underlying Kubernetes Secret does not automatically change the environment of an already-running process.

A rollout restart can recreate Pods:

```bash
kubectl rollout restart deployment/application
```

Check rollout status:

```bash
kubectl rollout status deployment/application
```

**Mounted Secret Volumes**

Kubernetes can update projected Secret volume content eventually after a Secret changes.

However, the application must be able to detect and reload the updated file. A `subPath` mount does not receive automatic updates.

**External Secret Managers**

External secret-management integrations can synchronize or deliver secrets from systems such as Vault and cloud secret managers.

The rotation design should account for:

* Secret synchronization delay.
* Pod restart requirements.
* Application credential reload behavior.
* Rollout health.
* Old credential revocation timing.

# 🗁 Secret Rotation in Docker

Docker Swarm secrets are immutable. A new secret must be created when the value changes.

Create a replacement secret:

```bash
printf '%s' 'replacement-password' | \
  docker secret create database_password_v2 -
```

Update the service to use the new secret:

```bash
docker service update \
  --secret-add database_password_v2 \
  --secret-rm database_password \
  application
```

Verify service status:

```bash
docker service ps application
```

After confirming the service uses the replacement secret, remove the old secret if no services still reference it:

```bash
docker secret rm database_password
```

Docker Compose file-based secrets require a separate update and deployment workflow. Do not assume that updating a local file automatically updates an already-running container's mounted secret.

# 🗁 Secret Rotation in CI/CD Pipelines

CI/CD credentials should be rotated without unnecessarily interrupting deployment workflows.

Example GitHub Actions workflow:

```yaml
name: Deploy Application

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: ./deploy.sh
```

A controlled rotation process can be:

1. Generate a replacement deployment token.
2. Store it in the appropriate GitHub Actions secret.
3. Run a deployment using the new token.
4. Verify successful deployment.
5. Revoke the old token.
6. Audit the change.

Where supported, short-lived credentials obtained through workload identity federation are preferable to long-lived static deployment tokens.

# 🗁 Secret Rotation Scheduling

A rotation schedule defines when credentials should be replaced.

Example policy:

| Secret | Rotation Approach |
|---|---|
| Production Database Credential | Scheduled or automated rotation |
| Payment API Key | Provider-supported rotation |
| SSH Deployment Key | Periodic review and replacement |
| TLS Certificate | Automated renewal before expiration |
| Cloud Static Credential | Replace with short-lived identity where possible |
| Encryption Key | Cryptographic key-management policy |
| Temporary Access Token | Expiration and renewal |

A rotation policy should consider:

* Credential sensitivity.
* Potential exposure.
* Provider capabilities.
* Application availability.
* Operational complexity.
* Compliance requirements.
* Recovery and rollback procedures.

Rotation intervals should be based on risk and organizational policy rather than applying one arbitrary interval to every secret.

# 🗁 Rotation Failure Handling

Secret rotation can fail because of incorrect credentials, unavailable services, permission problems, deployment failures, or application incompatibility.

A robust rotation workflow should:

* Track each rotation stage.
* Verify the new credential before revoking the old one.
* Preserve a safe recovery path.
* Report failed rotation attempts.
* Alert responsible operators.
* Avoid repeatedly applying partially completed changes.
* Record the active secret version.
* Prevent unauthorized rollback to compromised credentials.

Example workflow:

```mermaid
flowchart TD
    A["Start Rotation"] --> B["Generate New Secret"]
    B --> C["Apply to Target Service"]
    C --> D["Update Application"]
    D --> E["Verify New Credential"]
    E --> F{"Verification Successful?"}
    F -->|Yes| G["Revoke Old Credential"]
    F -->|No| H["Keep Old Credential if Safe"]
    H --> I["Investigate and Retry"]
    G --> J["Record Rotation"]
    J --> K["Complete"]
```

If the old credential is known to be compromised, keeping it active may be unacceptable. Incident response requirements take precedence over ordinary availability-oriented rotation procedures.

# 🗁 Secret Rotation Monitoring

Rotation should be observable.

Useful monitoring metrics and events include:

* Last successful rotation timestamp.
* Next scheduled rotation.
* Rotation failure count.
* Secret expiration date.
* Credential authentication failures.
* Number of workloads using an old version.
* Number of secrets approaching expiration.
* Failed secret retrieval requests.

Example operational record:

```json
{
  "secret_name": "production/database",
  "rotation_status": "successful",
  "previous_version": "version-4",
  "current_version": "version-5",
  "rotated_at": "2026-11-29T10:30:00Z",
  "verified": true
}
```

Never include the actual secret value in monitoring records or logs.

# 🗁 Common Secret Rotation Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Revoking the old secret too early | Application outage | Verify the replacement first |
| Forgetting dependent services | Authentication failures | Maintain a dependency inventory |
| Updating only one application instance | Inconsistent behavior | Use controlled rolling updates |
| No automated rotation monitoring | Expired credentials go unnoticed | Monitor rotation status |
| Reusing old credentials | Compromised access remains possible | Generate unique replacements |
| Ignoring background workers | Partial application failures | Include all dependent workloads |
| No recovery plan | Difficult incident recovery | Define failure and rollback procedures |
| Logging new credentials | Secret exposure | Redact sensitive output |
| Destroying old encryption keys prematurely | Historical data becomes unreadable | Preserve required decryption capability |
| Rotating without testing | Production failures | Validate credentials before cutover |

# 🗁 Secret Rotation Best Practices

* Maintain an inventory of secrets and their owners.
* Classify secrets according to sensitivity and risk.
* Prefer short-lived credentials where supported.
* Automate repeatable rotation workflows.
* Use overlapping credentials when supported and appropriate.
* Verify replacement credentials before revoking old ones.
* Include every dependent application and background worker.
* Use separate credentials for each environment.
* Monitor expiration and rotation failures.
* Record secret version changes without logging secret values.
* Protect encryption-key history and recovery processes.
* Revoke exposed credentials immediately according to incident procedures.
* Test rotation workflows outside production before deployment.
* Document recovery procedures and operational ownership.

# 🗁 Practical Secret Rotation Checklist

Before rotation:

* [ ] Identify the secret and its owner.
* [ ] Identify all applications and services that use it.
* [ ] Check whether multiple credentials can remain active.
* [ ] Generate or request a replacement credential.
* [ ] Confirm access to the secret-management system.
* [ ] Prepare validation and recovery procedures.

During rotation:

* [ ] Store the replacement securely.
* [ ] Update the target service.
* [ ] Deploy or reload dependent applications.
* [ ] Verify authentication and application functionality.
* [ ] Monitor errors and service health.

After rotation:

* [ ] Revoke the previous credential when safe.
* [ ] Confirm all workloads use the replacement.
* [ ] Update rotation metadata.
* [ ] Record the audit event.
* [ ] Verify monitoring and expiration tracking.
* [ ] Close the rotation task.

# 🗁 Key Takeaways

* Secret rotation replaces existing credentials with new values.
* It reduces the exposure period of long-lived credentials.
* Rotation can be manual, automated, scheduled, immediate, or rolling.
* Overlapping credentials can support zero-downtime rotation.
* Database passwords, API keys, SSH keys, TLS certificates, and encryption keys require different rotation strategies.
* Secret managers can automate credential generation, storage, versioning, and rotation.
* Kubernetes and Docker workloads may require restarts or controlled updates to consume replacement secrets.
* New credentials should be verified before old credentials are revoked when the security situation permits.
* Rotation failures require monitoring, recovery procedures, and clear ownership.
* A reliable rotation process is an essential part of production secret management.

# Secret Rotation

Secret rotation is the process of replacing an existing secret with a newly generated or newly issued secret while maintaining the security and availability of the systems that depend on it.

Secrets include database passwords, API keys, OAuth client secrets, access tokens, private keys, encryption keys, and service-account credentials.

Over time, secrets may become exposed, outdated, overprivileged, or difficult to track. Rotation reduces the period during which a compromised or outdated credential can be used.

A secure rotation strategy must coordinate secret generation, distribution, application updates, validation, revocation, and auditing.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What secret rotation is and why it matters.
* Different secret rotation strategies.
* Manual and automated rotation.
* Rotation intervals and risk-based policies.
* Zero-downtime credential rotation.
* Database and API key rotation.
* Encryption key rotation.
* Dynamic secrets and short-lived credentials.
* Rotation using secret managers.
* Rotation in Node.js applications.
* Failure handling and rollback.
* Secret rotation monitoring and best practices.

# 🗁 What Is Secret Rotation?

Secret rotation replaces an existing credential or cryptographic secret with a new one.

For example, an application may currently use:

```env
DATABASE_PASSWORD=old-database-password
```

After rotation:

```env
DATABASE_PASSWORD=new-database-password
```

The application must be updated to use the replacement credential, and the old credential must eventually become invalid.

Rotation is not simply changing a string in a configuration file. It is a coordinated lifecycle operation involving every system that depends on the secret.

# 🗁 Why Secret Rotation Matters

Secret rotation helps reduce the impact of:

* Exposed credentials.
* Stolen API keys.
* Compromised service accounts.
* Leaked database passwords.
* Unauthorized access.
* Employee or contractor departures.
* Long-lived credentials.
* Outdated cryptographic keys.
* Third-party security incidents.

For example, if a production API key is accidentally committed to a public repository, deleting the commit does not guarantee that the credential is no longer accessible.

The exposed key must be revoked or replaced.

# 🗁 Secret Rotation Lifecycle

A typical rotation process includes several stages.

```mermaid id="0u6jof"
flowchart TD
    A[Identify Secret] --> B[Generate Replacement]
    B --> C[Store New Version]
    C --> D[Distribute to Consumers]
    D --> E[Update Applications]
    E --> F[Validate New Credential]
    F --> G{Successful?}
    G -->|Yes| H[Revoke Old Credential]
    G -->|No| I[Investigate Failure]
    I --> J[Retry or Roll Back]
    J --> D
    H --> K[Audit Rotation]
```

A successful rotation ensures that:

1. The replacement credential is valid.
2. Authorized consumers can use it.
3. The previous credential is invalidated when appropriate.
4. The rotation event is recorded.

# 🗁 Types of Secret Rotation

**Manual rotation**

An administrator manually generates and distributes a replacement secret.

Typical use cases:

* Small applications.
* Development environments.
* Services without rotation automation.
* Emergency credential replacement.

Manual rotation requires careful coordination and documentation.

**Scheduled rotation**

A secret is rotated according to a predefined schedule.

Example:

```text
Database password:
    Rotation interval: 90 days

Third-party API key:
    Rotation interval: Provider-dependent

TLS certificate:
    Rotation: Before expiration

Compromised credential:
    Rotation: Immediate
```

These are illustrative policies, not universal mandatory intervals.

**Automated rotation**

A secret manager or automation workflow performs rotation without requiring routine manual intervention.

Typical steps:

* Generate a replacement credential.
* Update the authoritative secret.
* Update the target service.
* Verify authentication.
* Retire the old credential.
* Record the rotation event.

**Event-driven rotation**

Rotation occurs in response to a security or operational event.

Examples:

* Suspected credential compromise.
* Employee departure.
* Unauthorized access detection.
* Third-party provider security incident.
* Privilege changes.

# 🗁 Rotation vs Expiration vs Revocation

These concepts are related but have different meanings.

| Concept | Meaning |
|---|---|
| Rotation | Replacing an existing secret |
| Expiration | Secret becomes invalid after a defined time |
| Revocation | Explicitly invalidating a secret |
| Renewal | Extending or obtaining a new validity period |
| Deletion | Removing a secret from storage |

For example, an API key may be rotated before expiration. A compromised API key may need immediate revocation without waiting for its scheduled rotation date.

# 🗁 Rotation Strategies

The correct strategy depends on whether the system supports multiple simultaneously valid credentials.

**Single-credential rotation**

The old credential is replaced directly.

```mermaid id="v1d7ca"
flowchart TD
    A[Old Credential Active] --> B[Replace Credential]
    B --> C[Application Uses New Credential]
    C --> D[Verify Connectivity]
```

This strategy is simple but may cause downtime if the application and target service cannot be updated atomically.

**Overlapping credential rotation**

The system temporarily accepts both old and new credentials.

```mermaid id="j19p2c"
flowchart TD
    A[Old Credential Active] --> B[Create New Credential]
    B --> C[Old and New Both Active]
    C --> D[Update Application]
    D --> E[Verify New Credential]
    E --> F[Revoke Old Credential]
    F --> G[New Credential Active]
```

This approach is useful for database accounts, API keys, and other credentials that support overlapping validity.

**Blue-green credential rotation**

Two credential versions are maintained during a controlled transition.

```mermaid id="n2m8wp"
flowchart TD
    A[Blue Credential Active] --> B[Create Green Credential]
    B --> C[Deploy Consumers with Green]
    C --> D[Validate Green]
    D --> E[Switch Traffic or Workloads]
    E --> F[Revoke Blue]
    F --> G[Green Credential Active]
```

This strategy can help minimize disruption during production deployments.

# 🗁 Rotate Database Passwords

Database credentials are among the most important secrets to rotate because they often provide direct access to application data.

A practical process is:

1. Identify the database account.
2. Determine which applications use it.
3. Generate a replacement password.
4. Update the database account.
5. Update the secret manager.
6. Restart or refresh application connections.
7. Verify database access.
8. Revoke the previous credential.

However, a database account that supports only one password cannot always provide an overlap period.

For PostgreSQL, one approach is to create a second application role with equivalent, narrowly scoped privileges.

Example:

```sql
CREATE ROLE app_runtime_v2
WITH LOGIN
PASSWORD 'replace-through-secure-provisioning';
```

Grant the required privileges:

```sql
GRANT CONNECT
ON DATABASE application_db
TO app_runtime_v2;

GRANT USAGE
ON SCHEMA public
TO app_runtime_v2;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_runtime_v2;
```

After deploying the new credentials and verifying connectivity, disable the previous role:

```sql
ALTER ROLE app_runtime NOLOGIN;
```

Revoke or remove the old role after confirming that no dependent workloads still require it.

Review ownership, default privileges, sequences, and other database-specific permissions before using this approach.

# 🗁 Rotate API Keys

API key rotation should account for all applications and integrations that use the credential.

A typical process:

```mermaid id="j91a3k"
sequenceDiagram
    participant A as Administrator
    participant P as API Provider
    participant S as Secret Manager
    participant C as Client Application

    A->>P: Generate New API Key
    P-->>A: Return New Credential
    A->>S: Store New Credential
    C->>S: Retrieve New Version
    S-->>C: Return New Credential
    C->>P: Authenticate with New Key
    P-->>C: Successful Response
    A->>P: Revoke Old API Key
```

Recommended practices:

* Generate a replacement key before removing the old one when supported.
* Update every authorized consumer.
* Confirm that the replacement key has the correct permissions.
* Monitor usage of the old key.
* Revoke the old key after successful migration.
* Record the rotation event.

If a key is compromised, revoke it immediately rather than preserving it for a normal migration window.

# 🗁 Rotate OAuth Client Secrets

OAuth confidential clients may use client secrets to authenticate to an authorization server.

Rotation should coordinate the authorization server and every application instance using the secret.

A typical sequence:

1. Register or generate a replacement client secret.
2. Store the new value in the secret manager.
3. Update the client application.
4. Verify client authentication.
5. Revoke the previous secret.

Some identity providers support multiple valid client secrets during migration. Others require a coordinated replacement.

Do not confuse OAuth client-secret rotation with access-token or refresh-token rotation. They are separate credential lifecycles.

# 🗁 Rotate Encryption Keys

Encryption key rotation replaces a cryptographic key used to encrypt or decrypt protected information.

Encryption-key rotation is more complicated than changing an API password because existing data may already have been encrypted with the old key.

A common strategy is envelope encryption.

```mermaid id="f1gq26"
flowchart TD
    A[Plaintext Data] --> B[Generate Data Encryption Key]
    B --> C[Encrypt Data]
    B --> D[Key Encryption Key]
    D --> E[Encrypt Data Encryption Key]
    C --> F[Encrypted Data]
    E --> G[Encrypted Data Key]
    F --> H[Protected Storage]
    G --> H
```

In envelope encryption:

* A Data Encryption Key (DEK) encrypts the application data.
* A Key Encryption Key (KEK) protects the DEK.
* The encrypted data and encrypted DEK are stored separately or together according to the design.

When rotating the KEK, the system can often re-encrypt the DEKs without decrypting and re-encrypting all application data.

When rotating the DEK, existing data generally needs to be re-encrypted or managed through a migration strategy that preserves access to older versions.

Never destroy an old encryption key while data still depends on it.

# 🗁 Rotate TLS Certificates and Private Keys

TLS certificates and their associated private keys also require lifecycle management.

A certificate rotation process generally includes:

1. Generate or obtain a replacement private key.
2. Create a certificate signing request.
3. Obtain a replacement certificate.
4. Validate the certificate chain and hostname.
5. Deploy the certificate.
6. Verify the TLS connection.
7. Retire the previous certificate and key according to policy.

Automated certificate management can reduce the risk of expiration-related outages.

Keep certificate rotation separate from the rotation of unrelated application credentials.

# 🗁 Dynamic Secrets and Short-Lived Credentials

Dynamic secrets are generated when requested and generally have a limited validity period.

For example, a secret manager may issue a temporary database account.

```text
Application requests credentials
          |
          v
Secret manager creates database account
          |
          v
Application receives credentials
          |
          v
Application uses temporary account
          |
          v
Lease expires
          |
          v
Credential is revoked
```

Benefits include:

* Reduced lifetime of credentials.
* Reduced dependence on permanent passwords.
* Better workload isolation.
* Easier attribution of access.
* Automated expiration and revocation.

Dynamic credentials require applications to handle renewal and expiration correctly.

For example, a database connection pool may need to be refreshed before its credentials expire.

# 🗁 Automated Rotation with a Secret Manager

A secret manager can automate much of the rotation lifecycle.

A general architecture:

```mermaid id="j5h60p"
flowchart TD
    A[Rotation Scheduler] --> B[Secret Manager]
    B --> C[Generate New Credential]
    C --> D[Update Target Service]
    D --> E[Create New Secret Version]
    E --> F[Notify Consumers]
    F --> G[Application Refresh]
    G --> H[Validate Authentication]
    H --> I[Revoke Previous Credential]
    I --> J[Audit Event]
```

Actual execution order depends on the secret type and provider.

For some systems, the target service must be updated before publishing the new secret. For others, overlapping credentials allow the replacement to be published first.

A rotation workflow must be designed around the target system's authentication behavior.

# 🗁 Implement Secret Versioning

Secret managers often maintain multiple versions of a secret.

Example:

```text
production/database/password

Version 1: Previous password
Version 2: Current password
Version 3: Replacement password
```

Applications should retrieve the intended active version through the provider's supported mechanism.

Versioning helps with:

* Controlled deployments.
* Rotation tracking.
* Migration between credentials.
* Recovery from failed updates.
* Auditing.

Rollback should not restore a known-compromised credential. In that situation, issue another replacement instead.

# 🗁 Implement Rotation-Aware Node.js Applications

Applications should be designed to retrieve updated credentials without exposing them.

A simple provider abstraction:

```typescript
export interface SecretProvider {
  getSecret(name: string): Promise<string>;
}
```

A database connection factory:

```typescript
import { Pool } from "pg";

export async function createDatabasePool(
  secrets: SecretProvider
): Promise<Pool> {
  const password = await secrets.getSecret(
    "production/database/password"
  );

  if (!password) {
    throw new Error(
      "Database password is unavailable"
    );
  }

  return new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT ?? 5432),
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password,
    ssl: {
      rejectUnauthorized: true,
    },
  });
}
```

This example retrieves a credential during pool creation.

It does not automatically rotate an existing pool when the secret changes.

A production implementation needs a refresh strategy that:

* Detects a new secret version.
* Creates or refreshes connections.
* Verifies successful authentication.
* Stops new work from using old connections.
* Closes obsolete connections safely.
* Handles temporary secret-manager failures.

# 🗁 Rotation Failure Handling

Rotation can fail because of:

* Secret-manager unavailability.
* Incorrect permissions.
* Invalid replacement credentials.
* Database connectivity problems.
* Application deployment failures.
* Network interruptions.
* Incomplete consumer updates.
* Expired dynamic credentials.

A secure rotation workflow should have clear failure behavior.

```mermaid id="q0h38k"
flowchart TD
    A[Start Rotation] --> B[Generate Replacement]
    B --> C[Update Target Service]
    C --> D[Update Secret Manager]
    D --> E[Validate Consumers]
    E --> F{Validation Passed?}
    F -->|Yes| G[Revoke Old Credential]
    F -->|No| H[Stop Rotation]
    H --> I[Investigate Failure]
    I --> J{Old Credential Still Valid?}
    J -->|Yes| K[Restore Previous Configuration]
    J -->|No| L[Issue Another Replacement]
    K --> M[Retry Later]
    L --> M
```

Important considerations:

* Do not revoke the old credential before confirming that consumers can use the new one, unless immediate revocation is required due to compromise.
* Avoid silently continuing with an expired credential.
* Alert operators when rotation fails.
* Keep rotation operations idempotent where possible.
* Record the state of partially completed rotations.
* Avoid logging secret values during troubleshooting.

# 🗁 Rotation Scheduling

Rotation schedules should be based on risk, provider capabilities, credential lifetime, and operational requirements.

Factors include:

| Factor | Rotation consideration |
|---|---|
| Credential sensitivity | More sensitive credentials require stronger lifecycle controls |
| Exposure history | Suspected exposure requires immediate action |
| Credential lifetime | Long-lived credentials need additional controls |
| Provider support | Some providers support automated rotation |
| Business availability | Rotation must avoid unnecessary outages |
| Consumer count | Shared credentials require coordinated migration |
| Compliance requirements | Organizational policies may define rotation intervals |

Avoid treating one fixed interval as appropriate for every secret.

Prefer short-lived credentials where supported and rotate static credentials according to documented risk-based policies.

# 🗁 Monitor Secret Rotation

Monitor both successful and unsuccessful rotation events.

Useful metrics include:

* Rotation success rate.
* Rotation failure count.
* Time since last successful rotation.
* Number of active secret versions.
* Number of expired credentials.
* Number of credentials approaching expiration.
* Number of failed authentication attempts after rotation.
* Number of applications still using an old credential.

Useful alerts include:

* Rotation failed.
* Credential expired.
* Secret version changed unexpectedly.
* Old credential is still being used.
* Rotation has not occurred within policy.
* Secret manager is unavailable.
* Unauthorized rotation attempted.

Audit records should identify the secret, operation, actor, timestamp, and outcome without recording the secret value.

# 🗁 Emergency Secret Rotation

Emergency rotation is required when a secret is suspected to be compromised.

Examples:

* A production credential appears in a public repository.
* An employee reports unauthorized credential access.
* A third-party provider reports a security incident.
* Unusual authentication activity is detected.

Emergency procedure:

1. Identify the compromised credential.
2. Determine the affected systems.
3. Revoke the credential as quickly as practical.
4. Generate a replacement.
5. Update authorized consumers.
6. Verify application connectivity.
7. Investigate unauthorized activity.
8. Review access logs.
9. Remove exposed copies where possible.
10. Document the incident.

Prioritize containment over maintaining an ordinary rotation schedule.

# 🗁 Common Secret Rotation Vulnerabilities

| Vulnerability | Impact | Mitigation |
|---|---|---|
| Old credentials remain active | Compromised credentials remain usable | Revoke previous versions |
| Rotation without consumer updates | Application outages | Coordinate all consumers |
| Rotation without validation | Invalid credentials reach production | Validate before retirement |
| Shared credentials | Difficult migration and attribution | Use individual identities |
| Hardcoded secrets | Replacement requires source changes | Use secret managers |
| Missing expiration handling | Unexpected authentication failures | Monitor and renew credentials |
| Incomplete key migration | Permanent data loss | Preserve required decryption keys |
| Rotation logs contain secrets | Credential exposure | Redact sensitive values |
| No rotation failure alerts | Prolonged insecure state | Monitor and alert |
| Unsafe rollback | Compromised credentials become valid again | Issue a new replacement |

# 🗁 Secret Rotation Best Practices

**Planning**

* Inventory all secrets and their consumers.
* Assign ownership to each secret.
* Define risk-based rotation policies.
* Identify provider-specific rotation capabilities.
* Plan migration and rollback procedures.

**Implementation**

* Prefer automated rotation where practical.
* Use overlapping credentials when supported.
* Use short-lived credentials when possible.
* Store replacement secrets in an approved secret manager.
* Validate new credentials before retiring old ones.
* Preserve old encryption keys while dependent data exists.

**Monitoring**

* Record rotation events.
* Monitor rotation failures.
* Alert on expired credentials.
* Detect unexpected use of old credentials.
* Track the last successful rotation.

**Incident response**

* Revoke compromised credentials immediately.
* Investigate unauthorized access.
* Replace exposed credentials.
* Update all affected consumers.
* Verify that old credentials are no longer accepted.

# 🗁 Secret Rotation Checklist

* [ ] Inventory application and infrastructure secrets.
* [ ] Identify all consumers of each secret.
* [ ] Assign an owner and rotation policy.
* [ ] Select the appropriate rotation strategy.
* [ ] Generate replacement credentials securely.
* [ ] Store replacement values securely.
* [ ] Update applications and services.
* [ ] Validate authentication after rotation.
* [ ] Revoke previous credentials when safe.
* [ ] Preserve encryption keys required by existing data.
* [ ] Monitor rotation success and failure.
* [ ] Record rotation history.
* [ ] Test emergency rotation procedures.

# 🗁 Summary

Secret rotation reduces the lifetime and potential impact of exposed or outdated credentials.

A reliable rotation strategy coordinates secret generation, secure storage, distribution, application updates, validation, and revocation.

Automated secret managers, dynamic credentials, short-lived tokens, and overlapping credential support can simplify rotation while reducing downtime.

A mature implementation must also handle failures, monitor rotation activity, preserve necessary encryption keys, and provide immediate revocation for compromised credentials.

# 🗁 References

* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html)
* [HashiCorp Vault — Dynamic Secrets](https://developer.hashicorp.com/vault/docs/concepts/dynamic-secrets)
* [AWS Secrets Manager — Rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
* [Azure Key Vault — Rotation](https://learn.microsoft.com/azure/key-vault/keys/how-to-configure-key-rotation)
* [Google Cloud Secret Manager — Secret Rotation](https://cloud.google.com/secret-manager/docs/rotation-recommendations)
* [NIST SP 800-57 — Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
* [PostgreSQL — Database Roles](https://www.postgresql.org/docs/current/user-manag.html)

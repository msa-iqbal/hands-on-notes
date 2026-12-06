# Secret Storage

Secret storage is the practice of securely storing, protecting, retrieving, and managing sensitive information used by applications, infrastructure, and services.

Secrets include API keys, database passwords, private keys, OAuth client secrets, access tokens, encryption keys, and other credentials that must remain confidential.

A secure secret-storage system ensures that authorized applications can access the secrets they need without exposing those secrets to unauthorized users, processes, or systems.

Secret storage is a fundamental part of application security, infrastructure security, and DevSecOps.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What secret storage is and why it matters.
* Different types of secret-storage mechanisms.
* Secret managers and vault architectures.
* Secure secret retrieval and delivery.
* Encryption at rest and in transit.
* Access control and least privilege.
* Secret storage in Node.js applications.
* Docker and Kubernetes secret storage.
* Cloud secret-management services.
* Secret versioning, auditing, and availability.
* Common secret-storage vulnerabilities and best practices.

# 🗁 What Is Secret Storage?

Secret storage is a security mechanism for protecting sensitive values throughout their lifecycle.

Examples include:

```text
DATABASE_PASSWORD
API_SECRET_KEY
JWT_SIGNING_KEY
OAUTH_CLIENT_SECRET
SMTP_PASSWORD
AWS_SECRET_ACCESS_KEY
ENCRYPTION_MASTER_KEY
```

These values should not be exposed through source code, public repositories, application responses, logs, or unauthorized configuration access.

A secret-storage solution generally provides:

* Secure secret persistence.
* Encryption at rest.
* Secure retrieval.
* Authentication and authorization.
* Access auditing.
* Secret versioning.
* Rotation support.
* Revocation or deletion.
* Availability and recovery mechanisms.

# 🗁 Why Secret Storage Matters

Applications often need credentials to communicate with databases, APIs, cloud platforms, and other services.

If these credentials are stored insecurely, an attacker who gains access to a repository, container image, configuration file, or backup may obtain access to the connected systems.

Consider this architecture:

```mermaid
flowchart TD
    A[Application Source Code] --> B[Deployment Pipeline]
    B --> C[Application Runtime]
    C --> D[Secret Storage]
    D --> E[Database Credentials]
    D --> F[API Credentials]
    D --> G[Encryption Keys]
    C --> H[Protected Services]
```

The application retrieves only the secrets required for its operation.

This separates sensitive credentials from ordinary application source code and reduces accidental exposure.

# 🗁 Types of Secrets

Different secrets have different security requirements.

| Secret type | Example | Common protection |
|---|---|---|
| Database password | PostgreSQL password | Secret manager |
| API key | Third-party API credential | Secret manager |
| Private key | SSH or signing key | Restricted key storage |
| JWT signing key | Token signing secret | Secret manager or KMS |
| OAuth client secret | OAuth application credential | Secret manager |
| Encryption key | Data encryption key | KMS or HSM |
| TLS private key | Server certificate private key | Protected certificate storage |
| Refresh token | Long-lived authorization credential | Encrypted protected storage |

Not every secret should be managed identically.

For example, an encryption master key may require hardware-backed protection, while a database password may be stored in a managed secret service with strict access policies.

# 🗁 Secret Storage Architecture

A typical secret-management architecture separates the application, identity provider, secret manager, and protected resources.

```mermaid
flowchart TD
    A[Application Workload] --> B[Workload Identity]
    B --> C[Authentication]
    C --> D[Secret Manager]
    D --> E[Authorization Policy]
    E --> F[Encrypted Secret Storage]
    F --> D
    D --> A
    A --> G[Database or External API]
    D --> H[Audit Logs]
```

The application authenticates using an approved identity mechanism.

The secret manager evaluates the application's permissions before returning the requested secret.

The application then uses the secret to communicate with the target service.

# 🗁 Types of Secret Storage Solutions

**Environment variables**

Environment variables provide a common way to inject secrets into application processes.

Example:

```env
DATABASE_PASSWORD=example-secret
```

Advantages:

* Simple integration.
* Supported by most programming languages.
* Convenient for containers and deployment platforms.
* Keeps values out of application source files when configured correctly.

Limitations:

* May be exposed through process inspection or debugging.
* Can leak through diagnostic output.
* May be inherited by child processes.
* Do not inherently provide secret versioning or auditing.

Environment variables are a delivery mechanism, not a complete secret-management solution.

**Encrypted configuration files**

Secrets can be stored in encrypted files and decrypted at runtime.

Advantages:

* Suitable for offline deployments.
* Can be version-controlled in encrypted form.
* Useful for infrastructure automation.

Limitations:

* Decryption keys must be protected separately.
* File permissions must be controlled.
* Key distribution and rotation require careful management.

**Operating-system credential stores**

Operating systems provide protected storage mechanisms for credentials.

Examples:

* Windows Credential Manager.
* macOS Keychain.
* Linux Secret Service implementations.

These mechanisms can be useful for desktop applications and local developer environments.

**Dedicated secret managers**

Dedicated secret managers provide centralized storage and access control.

Examples include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.

They commonly support versioning, auditing, access policies, and rotation integrations.

**Hardware Security Modules**

An HSM is a dedicated hardware device that protects cryptographic keys and performs cryptographic operations.

HSMs are useful when private-key protection, controlled cryptographic operations, and strong key-isolation requirements are important.

# 🗁 Secret Manager vs Environment Variables

These mechanisms solve related but different problems.

| Feature | Environment variables | Secret manager |
|---|---|---|
| Secret persistence | Depends on deployment platform | Centralized |
| Access control | Runtime and platform controls | Dedicated policies |
| Encryption at rest | Platform-dependent | Usually supported |
| Versioning | Not inherent | Commonly supported |
| Auditing | External implementation | Commonly supported |
| Rotation | Application or deployment process | Often supported or integrated |
| Runtime retrieval | Direct process environment | API, agent, or integration |
| Centralized management | Limited | Yes |

A secret manager can deliver secrets through environment variables, mounted files, or application APIs.

The important distinction is that secret management includes the controls around the secret, not merely the location where its value is stored.

# 🗁 Encryption at Rest

Encryption at rest protects stored secrets from unauthorized access to storage media, databases, backups, or snapshots.

A common architecture uses authenticated encryption:

```mermaid
flowchart TD
    A[Plaintext Secret] --> B[Encryption Service]
    C[Encryption Key] --> B
    B --> D[Encrypted Secret]
    D --> E[Protected Storage]
    E --> F[Retrieve Ciphertext]
    F --> G[Decryption Service]
    C --> G
    G --> H[Plaintext Secret]
```

AES-GCM is a commonly used authenticated encryption mode.

Encryption at rest should be combined with:

* Strong key management.
* Access control.
* Secure backups.
* Key rotation.
* Audit logging.
* Separation of encryption keys and encrypted data.

Encryption does not replace authorization. An attacker who can access both ciphertext and the required decryption key may still recover the secret.

# 🗁 Encryption in Transit

Secrets must be protected while moving between applications, secret managers, databases, and infrastructure components.

Use TLS to protect network communication.

Examples include:

* Application-to-secret-manager communication.
* Secret-manager-to-database communication.
* Deployment-agent-to-cloud communication.
* Service-to-service credential delivery.

Always validate TLS certificates and avoid disabling certificate verification to resolve connectivity problems.

# 🗁 Access Control and Least Privilege

Only authorized identities should retrieve secrets.

A secret manager should support identity-based authorization and narrowly scoped access policies.

For example:

| Identity | Permitted secret |
|---|---|
| API service | API database credentials |
| Background worker | Worker database credentials |
| Deployment pipeline | Deployment-specific credentials |
| Monitoring service | Monitoring credentials |
| Administrator | Explicitly approved administrative secrets |

Avoid granting every application access to every secret.

A compromised service should not automatically expose credentials belonging to unrelated services.

# 🗁 Secret Access Policies

A policy defines which identity can access which secret and what operations it can perform.

Example conceptual policy:

```json
{
  "identity": "service:inventory-api",
  "resources": [
    "secret:production/inventory/database"
  ],
  "actions": [
    "read"
  ]
}
```

This is an illustrative policy structure, not a universal secret-manager configuration format.

A secure policy should define:

* Identity.
* Resource scope.
* Permitted actions.
* Environment boundaries.
* Conditions where applicable.
* Audit requirements.

Prefer explicit permissions over broad wildcard access.

# 🗁 Secret Storage in Node.js Applications

A Node.js application can retrieve secrets from a dedicated secret manager during initialization.

For example, using a provider abstraction:

```typescript
interface SecretProvider {
  getSecret(name: string): Promise<string>;
}

async function initializeApplication(
  secrets: SecretProvider
) {
  const databasePassword =
    await secrets.getSecret(
      "production/database/password"
    );

  if (!databasePassword) {
    throw new Error(
      "Database password is unavailable"
    );
  }

  return {
    databasePassword,
  };
}
```

This abstraction separates application logic from the specific secret-management provider.

Different implementations can retrieve values from:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* HashiCorp Vault.
* A protected local development environment.

Do not log the returned secret.

# 🗁 Secret Retrieval During Application Startup

A common approach is to retrieve essential secrets before accepting application traffic.

```mermaid
sequenceDiagram
    participant A as Application
    participant I as Identity Provider
    participant S as Secret Manager
    participant D as Database

    A->>I: Authenticate Workload
    I-->>A: Workload Identity
    A->>S: Request Database Secret
    S->>S: Evaluate Access Policy
    S-->>A: Return Secret
    A->>D: Establish Database Connection
    D-->>A: Connection Established
    A->>A: Start HTTP Server
```

This prevents an application from appearing healthy while its required credentials are unavailable.

For applications that can tolerate temporary secret-manager outages, a carefully designed caching and recovery strategy may be appropriate.

# 🗁 Cache Secrets Safely

Fetching a secret from a remote manager for every application request introduces unnecessary latency and availability dependencies.

Applications may cache retrieved secrets in memory.

Consider:

* Cache expiration.
* Rotation awareness.
* Maximum cache lifetime.
* Concurrent refresh requests.
* Failure handling.
* Process restart behavior.

Avoid writing cached plaintext secrets to persistent local files unless there is a specific, protected design requirement.

When a secret rotates, the application must eventually retrieve and use the new version.

# 🗁 Secret Storage in Docker

Docker deployments commonly require runtime credentials.

Do not embed secrets directly in a Dockerfile.

Unsafe example:

```dockerfile
FROM node:22

ENV DATABASE_PASSWORD=production-secret
```

This exposes the secret through image configuration and potentially through image distribution.

A better approach is to inject secrets through a protected runtime mechanism.

For Docker Swarm, Docker Secrets provides a dedicated mechanism for distributing secrets to authorized services.

Example:

```bash
printf '%s' 'replace-with-managed-secret' \
  | docker secret create database_password -
```

Reference the secret in a service definition:

```yaml
services:
  api:
    image: example-api:latest
    secrets:
      - database_password

secrets:
  database_password:
    external: true
```

The application can read the mounted secret file:

```typescript
import { readFile } from "node:fs/promises";

const databasePassword = (
  await readFile(
    "/run/secrets/database_password",
    "utf8"
  )
).trim();
```

Avoid printing the file contents during troubleshooting.

# 🗁 Secret Storage in Kubernetes

Kubernetes provides Secret objects for storing sensitive configuration.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: application-secrets
type: Opaque
stringData:
  DATABASE_PASSWORD: replace-with-managed-secret
```

A Pod can expose the value as an environment variable:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
spec:
  containers:
    - name: api
      image: example-api:latest
      env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: application-secrets
              key: DATABASE_PASSWORD
```

Kubernetes Secrets require additional protection:

* Configure encryption at rest for the cluster's data store.
* Restrict access through RBAC.
* Avoid granting unnecessary `get`, `list`, or `watch` permissions.
* Restrict access to mounted secret volumes.
* Prevent secrets from appearing in manifests committed to source control.
* Consider external secret-manager integrations.

Base64 encoding is not encryption.

# 🗁 Cloud Secret Managers

Cloud providers offer managed services for centralized secret storage.

**AWS Secrets Manager**

<text color="secondary" size="sm">Managed secret storage, access policies, auditing integrations, and rotation capabilities.</text>

Typical use cases:

* RDS database credentials.
* Third-party API keys.
* Application credentials.
* Automated secret rotation.

Documentation: <https://docs.aws.amazon.com/secretsmanager/>

**Azure Key Vault**

<text color="secondary" size="sm">Managed storage for secrets, cryptographic keys, and certificates.</text>

Typical use cases:

* Application credentials.
* Certificate management.
* Key management.
* Azure workload integration.

Documentation: <https://learn.microsoft.com/azure/key-vault/>

**Google Cloud Secret Manager**

<text color="secondary" size="sm">Centralized secret storage with versioning, access control, and audit integration.</text>

Typical use cases:

* Database passwords.
* API keys.
* Application configuration secrets.
* Service credentials.

Documentation: <https://cloud.google.com/secret-manager/docs>

**HashiCorp Vault**

<text color="secondary" size="sm">A centralized secrets platform supporting static and dynamic secrets, policies, and integrations.</text>

Typical use cases:

* Database credentials.
* Dynamic cloud credentials.
* PKI and certificates.
* Encryption services.
* Application secrets.

Documentation: <https://developer.hashicorp.com/vault/docs>

# 🗁 Static vs Dynamic Secrets

Secret managers may provide static or dynamically generated credentials.

**Static secrets**

A static secret remains valid until it is rotated, revoked, or expires.

Examples:

* A fixed database password.
* A third-party API key.
* A manually provisioned service credential.

**Dynamic secrets**

Dynamic secrets are generated on demand and generally have a limited lifetime.

For example, a secret manager may generate a database username and password with a predefined expiration.

```mermaid
sequenceDiagram
    participant A as Application
    participant V as Secret Manager
    participant D as Database

    A->>V: Request Database Credentials
    V->>D: Create Temporary Database User
    D-->>V: User Created
    V-->>A: Temporary Credentials
    A->>D: Connect Using Credentials
    Note over A,D: Credentials Valid During Lease
    V->>D: Revoke Expired User
```

Dynamic credentials can reduce the exposure window of long-lived credentials.

They require careful handling of connection pools, lease expiration, and credential renewal.

# 🗁 Secret Versioning

Secret versioning maintains multiple versions of a secret.

Example:

```text
database-password
    version-1: previous credential
    version-2: current credential
    version-3: replacement credential
```

Versioning supports:

* Controlled rotation.
* Rollback when appropriate.
* Application migration.
* Historical auditing.
* Staged deployment.

However, old versions should not remain accessible indefinitely.

Disable or revoke obsolete versions according to the application's security and recovery requirements.

# 🗁 Audit Secret Access

Secret managers should record relevant access and administrative events.

Useful events include:

| Event | Purpose |
|---|---|
| Secret created | Track provisioning |
| Secret retrieved | Identify consumers |
| Secret updated | Track changes |
| Secret rotated | Verify lifecycle management |
| Secret revoked | Record invalidation |
| Access denied | Detect unauthorized attempts |
| Policy modified | Track permission changes |
| Secret deleted | Maintain administrative history |

Audit logs should identify the requesting workload or user without recording plaintext secret values.

Protect audit records against unauthorized modification and deletion.

# 🗁 Secret Backup and Recovery

Secret storage must account for availability and recovery.

Consider:

* Backup encryption.
* Access-controlled recovery procedures.
* Regional availability.
* Replication where supported.
* Recovery of encryption keys.
* Version retention.
* Disaster-recovery testing.

A backup of encrypted secrets is not useful if the required decryption keys are permanently unavailable.

Conversely, an attacker who gains access to both the backup and its decryption material may compromise all stored secrets.

Treat encryption-key backups and secret backups as separate but coordinated security responsibilities.

# 🗁 Common Secret Storage Vulnerabilities

| Vulnerability | Impact | Mitigation |
|---|---|---|
| Secrets committed to Git | Repository exposure | Use secret managers and scanning |
| Plaintext secret files | Direct credential theft | Encrypt and restrict access |
| Weak access policies | Unauthorized retrieval | Apply least privilege |
| Unencrypted backups | Secret exposure | Encrypt backups |
| Base64 treated as encryption | False security | Use authenticated encryption |
| Secrets in container images | Exposure through image distribution | Runtime injection |
| Excessive secret caching | Extended exposure window | Limit cache lifetime |
| Missing audit logs | Poor incident visibility | Enable access auditing |
| Unprotected encryption keys | Decryption of stored secrets | Use KMS or HSM-backed controls |
| Stale secret versions | Continued access with obsolete credentials | Revoke old versions |
| Single point of failure | Application outage | Design availability and recovery |

# 🗁 Secret Storage Best Practices

**Architecture**

* Use a dedicated secret manager for production workloads.
* Separate secrets from application source code.
* Separate secrets by environment and application.
* Prefer workload identities over embedded credentials.
* Use dynamic credentials where practical.

**Protection**

* Encrypt secrets at rest and in transit.
* Restrict access using identity-based policies.
* Apply least privilege.
* Protect encryption keys separately.
* Restrict secret-manager administrative access.
* Avoid exposing secrets in logs and diagnostics.

**Operations**

* Enable audit logging.
* Support versioning and rotation.
* Revoke obsolete credentials.
* Define backup and recovery procedures.
* Monitor unauthorized access attempts.
* Test secret-manager availability and recovery.

**Development**

* Use separate development credentials.
* Never commit production secrets.
* Avoid hardcoded credentials in tests.
* Use mock secret providers where appropriate.
* Scan repositories and deployment artifacts for exposed secrets.

# 🗁 Secret Storage Checklist

* [ ] Identify all secrets used by the application.
* [ ] Assign an owner to each secret.
* [ ] Select an appropriate secret-storage mechanism.
* [ ] Enable encryption at rest.
* [ ] Enforce TLS for secret retrieval.
* [ ] Configure identity-based access control.
* [ ] Apply least-privilege policies.
* [ ] Separate development, staging, and production secrets.
* [ ] Implement secure runtime retrieval.
* [ ] Define caching and refresh behavior.
* [ ] Enable audit logging.
* [ ] Implement rotation and revocation.
* [ ] Protect backups and recovery keys.
* [ ] Test access failures and recovery procedures.

# 🗁 Summary

Secret storage provides a controlled mechanism for protecting sensitive credentials throughout their lifecycle.

Environment variables and configuration files can deliver secrets to applications, but they do not replace centralized secret management.

Production systems should use dedicated secret managers, workload identities, encryption, access policies, audit logging, versioning, and controlled rotation.

A well-designed secret-storage architecture ensures that applications retrieve only the credentials they need, use them securely, and cannot expose unrelated secrets if compromised.

# 🗁 References

* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
* [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
* [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/)
* [Azure Key Vault Documentation](https://learn.microsoft.com/azure/key-vault/)
* [Google Cloud Secret Manager Documentation](https://cloud.google.com/secret-manager/docs)
* [Kubernetes Secrets Documentation](https://kubernetes.io/docs/concepts/configuration/secret/)
* [Docker Secrets Documentation](https://docs.docker.com/engine/swarm/secrets/)
* [NIST SP 800-57 — Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)

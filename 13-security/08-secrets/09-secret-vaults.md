# Secret Vaults

Secret vaults are centralized systems designed to securely store, manage, distribute, and control access to sensitive information such as passwords, API keys, database credentials, encryption keys, certificates, and access tokens.

Instead of embedding secrets in application source code or configuration files, applications retrieve them from a dedicated secret-management system when needed.

Secret vaults are an important part of modern application security, cloud infrastructure, and DevSecOps.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What a secret vault is.
* Why centralized secret management matters.
* How secret vaults work.
* Secret vault architecture and components.
* Authentication and authorization.
* Static and dynamic secrets.
* Secret versioning and rotation.
* Encryption at rest and in transit.
* Secret vault integration with applications.
* Popular secret-management solutions.
* HashiCorp Vault fundamentals.
* Cloud-native secret vaults.
* Kubernetes integration.
* Operational security and best practices.

# 🗁 What Is a Secret Vault?

A secret vault is a secure service that stores sensitive credentials and provides controlled access to authorized applications, services, and users.

Examples of information stored in a secret vault:

* Database usernames and passwords.
* API keys.
* OAuth client secrets.
* SSH credentials.
* TLS certificates and private keys.
* Encryption keys.
* Cloud credentials.
* Third-party service tokens.

A secret vault provides a centralized location for managing these values throughout their lifecycle.

# 🗁 Why Use a Secret Vault?

Without a dedicated vault, teams may store secrets in:

* Source-code repositories.
* `.env` files.
* Configuration files.
* CI/CD variables.
* Deployment scripts.
* Container images.
* Developer machines.

These approaches can create security and operational problems.

A secret vault helps provide:

**Centralized management**

Secrets are managed from a controlled system rather than scattered across multiple applications and environments.

**Access control**

Only authorized identities can retrieve specific secrets.

**Encryption**

Secrets are protected during storage and transmission.

**Auditability**

Access to secrets can be recorded and reviewed.

**Rotation**

Credentials can be updated without manually modifying every application configuration.

**Dynamic credentials**

Some vaults can generate temporary credentials for specific applications and services.

**Versioning**

Supported secret engines can retain previous versions for recovery and controlled updates.

# 🗁 Secret Vault Architecture

A typical secret vault architecture includes clients, authentication, authorization, secret storage, and audit logging.

```mermaid
flowchart TD
    A[Application or Developer] --> B[Authentication]
    B --> C[Identity Validation]
    C --> D[Authorization Policy]
    D --> E[Secret Vault API]
    E --> F[Secret Storage]
    E --> G[Secret Generation]
    E --> H[Audit Logging]
    F --> I[Encrypted Secret Data]
    G --> J[Dynamic Credentials]
    H --> K[Security Monitoring]
    I --> E
    J --> E
    E --> A
```

The application authenticates to the vault, receives permission according to its identity and policy, and retrieves only the secrets it is authorized to access.

# 🗁 Core Components of a Secret Vault

**Secret storage**

The storage layer maintains encrypted secret data and associated metadata.

**Authentication methods**

Authentication establishes the identity of a user, application, or workload.

Common methods include:

* Username and password.
* Client certificates.
* Cloud workload identity.
* Kubernetes service-account identity.
* AppRole-style authentication.
* OIDC-based authentication.

**Authorization policies**

Policies define which identities can access particular secrets and operations.

For example:

An application may read its database password but must not modify another application's secrets.

**Encryption service**

The vault protects secret data using encryption mechanisms and managed encryption keys.

**Secret engines**

Secret engines provide different capabilities, such as:

* Key-value secret storage.
* Database credential generation.
* PKI certificate issuance.
* Encryption as a service.
* Cloud credential generation.

**Audit system**

Audit logs record security-relevant operations such as authentication attempts, secret reads, and administrative changes.

**Lease management**

Dynamic secrets may have expiration times. Lease management tracks their validity and supports renewal or revocation.

# 🗁 How Secret Retrieval Works

A typical application secret-retrieval process:

```mermaid
sequenceDiagram
    participant App as Application
    participant Vault as Secret Vault
    participant Auth as Authentication
    participant Store as Secret Storage

    App->>Vault: Request authentication
    Vault->>Auth: Validate identity
    Auth-->>Vault: Identity confirmed
    Vault->>Vault: Evaluate authorization policy
    Vault->>Store: Retrieve permitted secret
    Store-->>Vault: Encrypted secret data
    Vault->>Vault: Decrypt for authorized response
    Vault-->>App: Return secret over secure connection
    App->>App: Use secret securely
```

The exact implementation varies between vault products.

Applications should authenticate using workload identity or another secure mechanism instead of embedding a long-lived vault credential inside application code.

# 🗁 Static Secrets

Static secrets are credentials that remain unchanged until they are manually or automatically updated.

Examples:

* Database passwords.
* API keys.
* OAuth client secrets.
* Long-lived service credentials.

A key-value secret engine commonly stores this type of information.

Example conceptual secret:

```json
{
  "database": {
    "username": "application_user",
    "password": "managed-secret"
  }
}
```

Applications retrieve the current version through an authenticated vault API.

Static secrets require an explicit rotation strategy because they do not automatically expire merely because they are stored in a vault.

# 🗁 Dynamic Secrets

Dynamic secrets are generated when requested and generally have a limited lifetime.

Examples:

* Temporary database accounts.
* Short-lived cloud credentials.
* Temporary service access tokens.
* Time-limited infrastructure credentials.

A typical workflow:

```mermaid
sequenceDiagram
    participant App as Application
    participant Vault as Secret Vault
    participant DB as Database

    App->>Vault: Request database credentials
    Vault->>DB: Create temporary database user
    DB-->>Vault: Temporary username and password
    Vault-->>App: Credentials with lease information
    App->>DB: Connect using temporary credentials
    App->>Vault: Renew lease if supported
    Note over Vault,DB: Lease expires or is revoked
    Vault->>DB: Revoke temporary database user
```

Dynamic secrets reduce reliance on permanent shared credentials.

However, applications must handle expiration, renewal, connection replacement, and revocation correctly.

# 🗁 Secret Versioning

Secret versioning maintains multiple revisions of a secret.

For example:

| Version | Password | Status |
|---|---|---|
| Version 1 | Previous credential | Retired |
| Version 2 | Current credential | Active |
| Version 3 | Prepared credential | Pending |

Versioning supports:

* Controlled updates.
* Rollback when appropriate.
* Audit history.
* Deployment coordination.
* Recovery from accidental changes.

A previous version should not remain usable indefinitely after a credential has been compromised.

# 🗁 Secret Rotation in Vaults

Secret rotation changes a credential to reduce the risk associated with long-lived secrets.

A typical rotation process:

```mermaid
flowchart TD
    A[Rotation Scheduled] --> B[Generate New Credential]
    B --> C[Update Target Service]
    C --> D[Validate New Credential]
    D --> E[Update Application Consumers]
    E --> F[Verify Application Connectivity]
    F --> G[Revoke Old Credential]
    G --> H[Record Rotation Event]
```

Rotation should be coordinated with application deployments and dependent services.

For highly available systems, overlapping credentials may allow a transition period where both old and new credentials are accepted.

# 🗁 Encryption in Secret Vaults

A secret vault should protect sensitive information both at rest and in transit.

**Encryption at rest**

Secret data is encrypted before being stored on persistent storage.

**Encryption in transit**

Communication between clients and the vault should use authenticated TLS connections.

**Encryption key management**

Encryption keys should be protected separately from the encrypted data they protect.

Some systems use envelope encryption:

1. Generate or obtain a data encryption key.
2. Encrypt the secret using the data encryption key.
3. Encrypt the data encryption key using a key-encryption key.
4. Store encrypted data and the wrapped data key.
5. Decrypt through an authorized key-management process.

This design separates data encryption from key-encryption responsibilities.

# 🗁 HashiCorp Vault Fundamentals

<text> <escape>HashiCorp Vault</escape> </text> is a widely used secret-management platform that provides centralized secret storage, identity-based access control, dynamic credentials, and encryption services.

Official documentation:

<https://developer.hashicorp.com/vault/docs>

Important Vault concepts include:

| Concept | Purpose |
|---|---|
| Secrets engines | Store or generate secrets |
| Authentication methods | Establish client identity |
| Policies | Define permitted operations |
| Tokens | Represent authenticated access |
| Leases | Track temporary secret lifetimes |
| Audit devices | Record security events |
| Seal and unseal | Control access to protected vault data |
| Namespaces | Provide administrative isolation in supported editions |

# 🗁 HashiCorp Vault Installation

Vault can be installed on supported operating systems or deployed through containers and orchestration platforms.

Official installation instructions:

<https://developer.hashicorp.com/vault/install>

Verify installation:

```bash
vault version
```

Configure the Vault server address:

```bash
export VAULT_ADDR="https://vault.example.com:8200"
```

Production deployments should use a trusted TLS certificate and an appropriately secured server configuration.

# 🗁 Start a Development Vault

For local learning, Vault provides a development server mode.

```bash
vault server -dev
```

Development mode is intended for testing and experimentation, not production deployment.

It uses temporary development configuration and an automatically generated root token.

Keep the development server isolated and never reuse its development credentials in production.

# 🗁 Authenticate with Vault

Vault supports several authentication methods.

After configuring an appropriate authentication method, a client can authenticate and receive a Vault token.

For example, a user may authenticate using a configured user-based method:

```bash
vault login
```

For applications, prefer workload-oriented authentication methods such as cloud identity, Kubernetes authentication, or an appropriately configured AppRole workflow.

Avoid placing privileged root tokens in application configuration.

# 🗁 Enable a Key-Value Secrets Engine

Vault provides a key-value secrets engine for storing static secrets.

Enable a KV version 2 engine:

```bash
vault secrets enable -path=secret kv-v2
```

Write a secret:

```bash
vault kv put secret/application \
  username="app_user" \
  password="example-placeholder"
```

Read the secret:

```bash
vault kv get secret/application
```

Retrieve only a specific field:

```bash
vault kv get -field=username secret/application
```

In real environments, do not place actual production credentials directly into shell commands because command history, process inspection, and terminal logs may expose them.

# 🗁 Configure Vault Policies

Vault policies define which paths and operations an identity can access.

Example policy:

```hcl
path "secret/data/application" {
  capabilities = ["read"]
}
```

This policy permits reading the specified KV version 2 secret path.

It does not automatically grant permission to list or modify other secrets.

Save the policy as:

```text
application-read.hcl
```

Load the policy:

```bash
vault policy write application-read application-read.hcl
```

Attach the policy through an appropriate authentication role or identity configuration.

Follow least-privilege principles and avoid giving applications broad administrative policies.

# 🗁 Secret Vaults in Cloud Platforms

Major cloud providers offer managed secret-management services.

**AWS Secrets Manager**

<text color="secondary" size="xs">AWS</text>

<text> <Entity value="AWS Secrets Manager" category="software" disambig="Cloud secret management service"/> </text> stores, retrieves, and rotates supported secrets.

Common use cases:

* Database credentials.
* Application API credentials.
* Third-party service secrets.
* Automated rotation integrations.

Documentation:

<https://docs.aws.amazon.com/secretsmanager/>

**Azure Key Vault**

<text color="secondary" size="xs">Microsoft Azure</text>

<text> <Entity value="Azure Key Vault" category="software" disambig="Cloud key, secret, and certificate management service"/> </text> provides centralized management of secrets, cryptographic keys, and certificates.

Common use cases:

* Application secrets.
* Encryption keys.
* TLS certificates.
* Managed identity integration.

Documentation:

<https://learn.microsoft.com/en-us/azure/key-vault/>

**Google Cloud Secret Manager**

<text color="secondary" size="xs">Google Cloud</text>

<text> <Entity value="Google Cloud Secret Manager" category="software" disambig="Google Cloud managed secret storage service"/> </text> provides secure storage, versioning, and controlled access to application secrets.

Common use cases:

* API credentials.
* Database passwords.
* Service configuration secrets.
* Workload identity integration.

Documentation:

<https://cloud.google.com/secret-manager/docs>

# 🗁 Kubernetes Secret Vault Integration

Kubernetes applications often require access to database credentials, API keys, and certificates.

Kubernetes Secrets provide a native mechanism for storing sensitive configuration, but they should not automatically be treated as a complete external secret-management solution.

External secret-management systems can provide additional capabilities, including centralized access control, auditing, and rotation.

Common integration approaches include:

* External Secrets Operator.
* Secrets Store CSI Driver.
* Vault Agent Injector.
* Application-level vault API integration.

Example conceptual architecture:

```mermaid
flowchart TD
    A[External Secret Vault] --> B[Secret Integration Component]
    B --> C[Kubernetes Workload]
    C --> D[Application Process]
    D --> E[Database or External API]
```

An external integration retrieves authorized secrets and makes them available to workloads through supported mechanisms.

Protect Kubernetes service-account permissions and restrict which workloads can access specific secrets.

# 🗁 Node.js Integration Pattern

A Node.js application should retrieve secrets through a dedicated provider abstraction.

This avoids tightly coupling application business logic to a particular vault vendor.

Example:

```typescript
export interface SecretProvider {
  getSecret(name: string): Promise<string>;
}
```

A service can depend on this abstraction:

```typescript
export class DatabaseConfigService {
  constructor(
    private readonly secrets: SecretProvider
  ) {}

  async getDatabasePassword(): Promise<string> {
    return this.secrets.getSecret(
      "database/password"
    );
  }
}
```

A vault-specific implementation can provide the actual retrieval mechanism:

```typescript
export class VaultSecretProvider
  implements SecretProvider
{
  constructor(
    private readonly client: {
      readSecret(
        name: string
      ): Promise<string | undefined>;
    }
  ) {}

  async getSecret(name: string): Promise<string> {
    const value = await this.client.readSecret(name);

    if (!value) {
      throw new Error(
        `Required secret is unavailable: ${name}`
      );
    }

    return value;
  }
}
```

The `client` in this example represents an adapter around a maintained vault SDK or API client.

The implementation should authenticate securely, validate responses, handle timeouts, and avoid logging secret values.

# 🗁 Secret Caching

Applications sometimes cache retrieved secrets to reduce vault requests and improve availability.

Caching introduces security and consistency trade-offs.

Benefits:

* Lower network overhead.
* Reduced vault request volume.
* Faster application startup and access.
* Improved resilience during temporary service interruptions.

Risks:

* Cached credentials may become outdated.
* Revoked secrets may remain in memory.
* Compromised application memory may expose cached values.
* Long cache lifetimes can delay rotation.

Recommended practices:

* Use short, controlled cache lifetimes.
* Support secret refresh.
* Handle credential revocation.
* Avoid unnecessary copies of secret values.
* Define behavior when the vault becomes unavailable.
* Never log cached secret contents.

# 🗁 Vault Availability and Disaster Recovery

A secret vault may become unavailable because of:

* Network failures.
* Storage failures.
* Configuration errors.
* Authentication-service outages.
* Infrastructure failures.
* Regional outages.

Production vault deployments should define:

* High-availability architecture.
* Backup and restore procedures.
* Recovery objectives.
* Monitoring and alerting.
* Access recovery procedures.
* Key-management dependencies.
* Emergency credential procedures.

Applications should have an explicit strategy for vault outages.

For example, an application may continue using a securely cached credential for a limited period, provided the security requirements permit it.

It should not silently fall back to hardcoded credentials.

# 🗁 Common Secret Vault Security Risks

| Risk | Description | Mitigation |
|---|---|---|
| Excessive permissions | Identity can access unrelated secrets | Least-privilege policies |
| Root-token exposure | Administrative access is compromised | Restrict and protect root credentials |
| Weak authentication | Unauthorized clients access the vault | Strong workload identity |
| Unprotected transport | Credentials exposed in transit | TLS with certificate validation |
| Audit gaps | Secret access cannot be investigated | Enable protected audit logging |
| Poor rotation | Old credentials remain active | Automated rotation and revocation |
| Vault outage | Applications cannot retrieve credentials | HA and recovery planning |
| Secret leakage in logs | Retrieved values are exposed | Redaction and logging controls |
| Misconfigured caching | Stale credentials remain in use | Controlled expiration and refresh |
| Backup exposure | Stored secret data is compromised | Encrypt and restrict backups |

# 🗁 Secret Vault Best Practices

**Architecture**

* Use a centralized secret-management platform.
* Separate development, staging, and production environments.
* Use high-availability deployment where required.
* Protect the vault's encryption keys.
* Maintain tested backup and recovery procedures.

**Authentication and authorization**

* Prefer workload identity.
* Apply least-privilege policies.
* Separate administrative and application identities.
* Avoid long-lived root tokens.
* Restrict access by secret path and operation.

**Secret lifecycle**

* Rotate credentials regularly according to risk.
* Revoke compromised credentials immediately.
* Use dynamic secrets where appropriate.
* Monitor expiration and lease renewal.
* Maintain controlled secret versions.

**Operations**

* Enable audit logging.
* Monitor unusual secret access.
* Protect logs and backups.
* Monitor vault availability.
* Test recovery procedures.
* Avoid exposing secret values in application logs.

# 🗁 Secret Vault Security Checklist

* [ ] Select an appropriate secret-management platform.
* [ ] Configure secure authentication.
* [ ] Define least-privilege policies.
* [ ] Separate application and administrative identities.
* [ ] Enable encryption at rest.
* [ ] Enforce TLS for client communication.
* [ ] Enable audit logging.
* [ ] Configure secret rotation.
* [ ] Use dynamic credentials where appropriate.
* [ ] Protect root and administrative tokens.
* [ ] Configure secret versioning.
* [ ] Define application caching behavior.
* [ ] Configure high availability where required.
* [ ] Encrypt backups and restrict access.
* [ ] Test disaster recovery.
* [ ] Monitor access and operational health.

# 🗁 Summary

Secret vaults provide centralized storage, access control, encryption, auditing, and lifecycle management for sensitive application credentials.

They reduce the risks associated with embedding secrets in source code, configuration files, and deployment artifacts.

Static secrets are stored and updated through controlled processes, while dynamic secrets can be generated for limited periods and revoked when no longer needed.

A secure vault deployment requires strong workload authentication, least-privilege policies, protected encryption keys, reliable auditing, rotation, high availability, and tested recovery procedures.

A secret vault is not secure simply because it stores encrypted credentials. Its authentication, authorization, operational configuration, and application integration must also be designed securely.

# 🗁 References

* [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
* [HashiCorp Vault Secrets Engines](https://developer.hashicorp.com/vault/docs/secrets)
* [HashiCorp Vault Authentication](https://developer.hashicorp.com/vault/docs/auth)
* [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/)
* [Azure Key Vault Documentation](https://learn.microsoft.com/en-us/azure/key-vault/)
* [Google Cloud Secret Manager](https://cloud.google.com/secret-manager/docs)
* [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* [External Secrets Operator](https://external-secrets.io/)
* [Secrets Store CSI Driver](https://secrets-store-csi-driver.sigs.k8s.io/)
* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

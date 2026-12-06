# Secrets Security

Secrets security focuses on protecting sensitive authentication and authorization information used by applications, infrastructure, developers, and automated systems.

Secrets provide access to valuable resources. If an attacker obtains a valid secret, they may gain unauthorized access without exploiting a software vulnerability.

In DevOps environments, secrets are used throughout development, CI/CD pipelines, container platforms, cloud infrastructure, and production applications.

Effective secrets security requires secure generation, storage, distribution, access control, rotation, monitoring, and revocation.

# 🗁 Understanding Secrets

A secret is sensitive information that must be protected from unauthorized disclosure or use.

Common examples include:

| Secret Type | Example |
|---|---|
| Password | Database password |
| API Key | Third-party service API key |
| Access Token | Cloud access token |
| Refresh Token | OAuth refresh token |
| SSH Private Key | Server authentication key |
| TLS Private Key | HTTPS certificate private key |
| Database Credential | Database username and password |
| Signing Key | Software artifact signing key |
| Encryption Key | Data encryption key |
| Webhook Secret | Webhook signature verification secret |

Secrets differ from ordinary configuration values.

For example:

```env
APP_ENV=production
APP_PORT=3000
DATABASE_HOST=database.internal
DATABASE_PASSWORD=REPLACE_WITH_SECRET
API_KEY=REPLACE_WITH_SECRET
```

The environment name, port, and database hostname are generally configuration values. Database passwords and API keys are secrets.

Some configuration values can still be sensitive depending on the system and its threat model.

# 🗁 Why Secrets Security Matters

Exposed secrets can enable attackers to:

* Access private databases.
* Modify cloud infrastructure.
* Deploy malicious applications.
* Access private source repositories.
* Download confidential information.
* Impersonate applications and services.
* Access production environments.
* Sign unauthorized software artifacts.
* Move laterally between systems.

A single exposed administrative credential can create a much larger security incident.

Secrets should therefore be treated as high-value assets throughout their lifecycle.

# 🗁 Secrets Lifecycle

Secrets management covers the entire lifecycle of a secret.

```mermaid id="w7m3qx"
flowchart TD
    G[Generate Secret] --> S[Secure Storage]
    S --> D[Secure Distribution]
    D --> A[Authorized Access]
    A --> M[Monitoring and Auditing]
    M --> R[Rotation]
    R --> S
    M --> V[Revocation]
    V --> X[Secure Retirement]
```

The main lifecycle stages are:

**Generation**

Create a strong, unpredictable secret using an appropriate cryptographic mechanism.

**Storage**

Store the secret in a protected secret-management system.

**Distribution**

Deliver the secret securely to authorized applications or users.

**Access**

Allow only authorized identities to retrieve or use the secret.

**Monitoring**

Record and investigate suspicious access.

**Rotation**

Replace an existing secret with a new value.

**Revocation**

Invalidate a secret that is compromised or no longer required.

**Retirement**

Remove obsolete secret material from active systems and storage according to retention requirements.

# 🗁 Secret Generation

Secrets should be generated using cryptographically secure random-number generators.

Avoid predictable values such as:

* Company names.
* Usernames.
* Current timestamps.
* Sequential numbers.
* Common passwords.
* Repeated strings.

For Linux systems, a random value can be generated using:

```bash
openssl rand -hex 32
```

This produces 32 random bytes represented as 64 hexadecimal characters.

For a URL-safe token:

```bash
openssl rand -base64 32
```

The generation method should match the secret's intended use and the requirements of the consuming system.

For passwords, use an appropriate password-generation policy and store passwords using a dedicated password-hashing algorithm rather than reversible encryption.

# 🗁 Secret Storage

Secrets should not be stored in ordinary source files, public repositories, or unrestricted configuration directories.

Recommended storage options include:

* Dedicated secret managers.
* Cloud secret-management services.
* Encrypted credential stores.
* Hardware security modules for suitable high-value keys.
* Protected operating-system credential stores.
* Platform-managed CI/CD secrets.

Examples of secret-management technologies include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Kubernetes Secrets with appropriate encryption and access controls.

The storage system should provide:

* Authentication.
* Authorization.
* Encryption.
* Audit logging.
* Access policies.
* Secret versioning where appropriate.
* Rotation support.
* Availability and recovery mechanisms.

# 🗁 Secret Distribution

Secret distribution is the process of delivering a secret to an application, service, or authorized user.

Secrets should be delivered through secure and controlled channels.

Preferred approaches include:

* Workload identity.
* Secret-manager APIs.
* Short-lived credentials.
* Protected secret files.
* Platform-managed secret injection.

Avoid distributing secrets through:

* Email attachments.
* Public messaging channels.
* Unencrypted files.
* Source-code repositories.
* Unrestricted shared folders.
* Build logs.

The distribution mechanism should ensure that only the intended workload or identity can access the secret.

# 🗁 Environment Variables and Secrets

Environment variables are commonly used to provide runtime configuration to applications.

Example:

```bash
export DATABASE_PASSWORD='REPLACE_WITH_SECRET'
```

An application can read the value from its environment.

Node.js example:

```javascript
const databasePassword = process.env.DATABASE_PASSWORD;

if (!databasePassword) {
  throw new Error("DATABASE_PASSWORD is required");
}
```

Environment variables are convenient, but they are not a dedicated secret-management system.

Depending on the operating system, runtime, and configuration, environment values may be exposed through:

* Process inspection.
* Debugging tools.
* Crash reports.
* Diagnostic output.
* Application logs.
* Child processes.
* Container metadata or inspection interfaces.

Use environment variables when appropriate, but restrict process access and avoid printing their values.

For higher-security workloads, consider short-lived credentials, workload identity, or protected secret-file delivery.

# 🗁 Secrets in Source Code

Hardcoding secrets creates long-term exposure risks.

Example of insecure code:

```javascript
const config = {
  database: {
    host: "database.internal",
    username: "admin",
    password: "SuperSecretPassword123"
  }
};
```

A safer approach is to retrieve the secret from a controlled runtime source:

```javascript
const config = {
  database: {
    host: process.env.DATABASE_HOST,
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD
  }
};
```

The secret must still be delivered securely to the runtime environment.

Removing a secret from the latest source-code revision does not remove it from previous commits or repository history.

If a real secret has been committed, revoke or rotate it immediately and investigate its exposure.

# 🗁 Git Secret Protection

Git repositories can accidentally retain secrets in:

* Source files.
* Configuration files.
* Commit history.
* Branches.
* Tags.
* Pull requests.
* Build artifacts.

Useful protection mechanisms include:

**`.gitignore`**

Prevent selected files from being added to new commits.

Example:

```gitignore
.env
.env.*
!.env.example

secrets/
*.pem
*.key
```

A `.gitignore` rule does not remove files that are already tracked.

**Secret Scanning**

Detect credentials in source files and repository history.

Common tools include:

* Gitleaks.
* TruffleHog.
* GitHub Secret Scanning.
* GitLab Secret Detection.

Example:

```bash
gitleaks detect --source . --verbose
```

**Pre-Commit Scanning**

Scan changes before they enter repository history.

Example:

```bash
gitleaks protect --staged --verbose
```

Use the current supported command and configuration for the installed Gitleaks version.

Pre-commit scanning provides an additional layer of protection, but server-side scanning and CI checks are still important because local hooks can be bypassed.

# 🗁 Secret Scanning in CI/CD

Secret scanning should be integrated into automated development workflows.

A typical process:

```mermaid id="h3p8vm"
flowchart TD
    C[Code Commit] --> S[Secret Scanner]
    S --> D{Secret Found?}
    D -->|No| B[Continue Build]
    D -->|Yes| F[Fail Pipeline]
    F --> R[Report Finding]
    R --> X[Revoke or Rotate Secret]
    X --> Q[Remove Exposure]
```

Example GitHub Actions workflow:

```yaml
name: Secret Scanning

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  secret-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Gitleaks
        uses: gitleaks/gitleaks-action@FULL_40_CHARACTER_COMMIT_SHA
```

Replace the action reference with a verified full commit SHA from the official repository.

Secret scanning should cover the relevant repository history and changes, not just the latest working tree.

# 🗁 Secret Masking

Secret masking attempts to hide sensitive values in logs and terminal output.

For example:

```text
Deploying application...
DATABASE_PASSWORD=********
Deployment completed.
```

Masking is useful, but it is not a guarantee that secrets cannot leak.

Secrets can appear in:

* Encoded output.
* Transformed values.
* Partial strings.
* Error messages.
* External service requests.
* Debugging information.

The strongest approach is to prevent secrets from being printed in the first place.

# 🗁 Secret Access Control

Secrets should be accessible only to identities that require them.

Access-control practices include:

* Apply least privilege.
* Restrict secret access by application and environment.
* Use separate credentials for separate services.
* Avoid shared administrative credentials.
* Require strong authentication for management operations.
* Audit secret retrieval.
* Restrict secret-management administration.
* Review permissions regularly.

For example:

| Identity | Development Secret | Production Secret |
|---|---|---|
| Developer | Authorized | Restricted |
| CI Build Job | Limited | Restricted |
| Staging Deployment | Restricted | Restricted |
| Production Deployment | Restricted | Authorized |
| Security Administrator | Policy-dependent | Policy-dependent |

A development pipeline should not automatically receive access to production database credentials.

# 🗁 Secret Rotation

Secret rotation replaces an existing credential with a new one.

Rotation helps reduce the impact of:

* Accidental disclosure.
* Credential theft.
* Employee departure.
* Long-lived credentials.
* Third-party compromise.
* Security policy violations.

A safe rotation process generally involves:

1. Generate a replacement secret.
2. Store the replacement securely.
3. Update authorized consumers.
4. Verify that consumers can authenticate.
5. Revoke the previous secret.
6. Monitor for authentication failures.
7. Record the rotation event.

```mermaid id="d2x6kp"
sequenceDiagram
    participant A as Administrator
    participant S as Secret Manager
    participant P as Application
    A->>S: Create New Secret Version
    S-->>A: New Version Available
    P->>S: Retrieve New Secret
    S-->>P: Return New Secret
    P->>P: Validate Authentication
    A->>S: Revoke Previous Secret
```

Where supported, overlapping credential validity can prevent service interruptions during rotation.

# 🗁 Zero-Downtime Secret Rotation

Some services cannot switch credentials instantly.

A staged rotation strategy can reduce disruption.

For example, a database may support multiple valid credentials during a transition.

```mermaid id="y8w4qn"
flowchart TD
    A[Old Credential Active] --> B[Create New Credential]
    B --> C[Allow Both Credentials]
    C --> D[Update Application]
    D --> E[Verify New Credential]
    E --> F[Revoke Old Credential]
    F --> G[New Credential Active]
```

The exact procedure depends on whether the target service supports multiple credentials, credential versions, or overlapping validity periods.

For systems that support only one active credential, coordinate application updates and service changes carefully.

# 🗁 Short-Lived Secrets

Short-lived credentials automatically expire after a limited period.

Examples include:

* Temporary cloud credentials.
* Short-lived access tokens.
* Dynamic database credentials.
* Temporary SSH certificates.
* Workload identity tokens.

Benefits include:

* Reduced exposure windows.
* Less reliance on manual rotation.
* Lower impact from credential theft.
* Better control over access duration.

Short-lived credentials should have appropriate expiration times, scopes, and renewal mechanisms.

# 🗁 Dynamic Secrets

Dynamic secrets are generated on demand for a specific identity or application.

Unlike static credentials, dynamic secrets can be created with a defined lifetime.

For example, HashiCorp Vault can generate database credentials through a configured database secrets engine.

A simplified workflow:

```mermaid id="q5v8mx"
sequenceDiagram
    participant A as Application
    participant V as Vault
    participant D as Database
    A->>V: Request Database Credentials
    V->>D: Create Temporary Database User
    D-->>V: Credentials Created
    V-->>A: Temporary Credentials
    A->>D: Connect to Database
    Note over V,D: Credentials expire or are revoked
```

Dynamic secrets help reduce credential reuse and long-term exposure.

They require reliable connectivity to the secret manager and appropriate renewal or recovery behavior.

# 🗁 Secret Revocation

Revocation invalidates a secret so it can no longer authorize access.

Revocation is required when:

* A secret is exposed publicly.
* A credential is suspected to be compromised.
* An employee or contractor leaves.
* A service is retired.
* A credential is no longer needed.
* An unauthorized access event occurs.

Revocation actions depend on the secret type.

Examples:

* Disable an API key.
* Revoke an access token.
* Remove an SSH public key from authorized access.
* Disable a database user.
* Rotate a TLS private key and replace the certificate.
* Revoke a cloud service credential.

Removing a secret from a configuration file is not equivalent to revoking it at the system that accepts the credential.

# 🗁 Secret Encryption

Secrets should be protected using appropriate cryptographic mechanisms.

Two important concepts are:

**Encryption at Rest**

Protects secrets while stored in databases, files, disks, backups, or secret-management systems.

**Encryption in Transit**

Protects secrets while transmitted between applications, secret managers, and infrastructure.

Common technologies include:

* AES-based encryption.
* TLS.
* Envelope encryption.
* Hardware security modules.
* Cloud key-management services.

Encryption keys must be protected separately from the encrypted data.

Storing an encryption key alongside the encrypted secrets without appropriate separation weakens the protection.

# 🗁 Envelope Encryption

Envelope encryption protects data using multiple levels of encryption keys.

A data encryption key (DEK) encrypts the actual secret or data.

A key encryption key (KEK) protects the DEK.

```mermaid id="m4v7zk"
flowchart TD
    S[Plaintext Secret] --> E[Encrypt Using DEK]
    D[Data Encryption Key] --> E
    E --> C[Encrypted Secret]
    D --> W[Wrap DEK Using KEK]
    K[Key Encryption Key] --> W
    W --> WD[Encrypted DEK]
    C --> ST[Secure Storage]
    WD --> ST
```

This architecture allows data encryption keys to be protected and managed through a dedicated key-management service.

It also supports key rotation without necessarily re-encrypting every stored data item, depending on the implementation.

# 🗁 Hashing Versus Encryption

Hashing and encryption solve different problems.

| Property | Hashing | Encryption |
|---|---|---|
| Main Purpose | One-way transformation | Confidentiality |
| Reversible | No practical reversal | Yes, with the key |
| Key Required | Usually no | Yes |
| Common Use | Password verification | Protect stored secrets |
| Examples | SHA-256, Argon2id | AES-GCM, ChaCha20-Poly1305 |

Passwords should generally be stored using dedicated password-hashing algorithms such as Argon2id, scrypt, or bcrypt.

Ordinary API credentials and private keys may require secure storage or encryption because applications often need to retrieve their original values.

# 🗁 Kubernetes Secrets Security

Kubernetes Secrets store sensitive information as API resources.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
type: Opaque
stringData:
  username: app-user
  password: REPLACE_WITH_SECRET
```

The `stringData` field accepts readable values and is converted into the Secret's encoded `data` representation when processed by Kubernetes.

Base64 encoding is not encryption.

Kubernetes Secrets require additional protection.

Important practices include:

* Enable encryption at rest for Secret data in etcd.
* Restrict access using RBAC.
* Limit secret exposure to required containers.
* Avoid unnecessary secret mounts.
* Restrict access to etcd backups.
* Avoid committing real Secret manifests to public repositories.
* Consider an external secret-management integration.
* Audit Secret access.

# 🗁 Docker Secrets Security

Docker Swarm provides a secrets mechanism for delivering sensitive values to authorized services.

Example:

```bash
printf '%s' 'REPLACE_WITH_SECRET' | docker secret create database_password -
```

Reference the secret in a Swarm service:

```bash
docker service create \
  --name application \
  --secret database_password \
  my-app:1.0
```

The service receives the secret as a file, typically under:

```text
/run/secrets/database_password
```

Docker Swarm secrets provide controlled secret distribution for Swarm services.

Do not confuse Swarm secrets with ordinary Docker environment variables or local Compose file-backed secrets. Their security properties and deployment requirements differ.

# 🗁 Cloud Secret Management

Cloud platforms provide managed secret-management services.

Examples include:

| Platform | Service |
|---|---|
| AWS | AWS Secrets Manager |
| Microsoft Azure | Azure Key Vault |
| Google Cloud | Secret Manager |
| HashiCorp | Vault |

Common capabilities include:

* Encrypted storage.
* Access policies.
* Identity integration.
* Version management.
* Audit logging.
* Automated rotation integrations.
* Secret retrieval APIs.

Prefer workload identities and temporary credentials when supported instead of embedding permanent cloud access keys into applications.

# 🗁 HashiCorp Vault Fundamentals

HashiCorp Vault is a secrets-management platform that provides secure storage, dynamic credentials, encryption services, and access-control mechanisms.

Important Vault concepts include:

**Secrets Engines**

Generate, store, or manage secrets.

Examples:

* KV secrets engine.
* Database secrets engine.
* AWS secrets engine.
* PKI secrets engine.

**Authentication Methods**

Verify the identity of users and applications.

Examples:

* Userpass.
* AppRole.
* Kubernetes authentication.
* Cloud authentication.
* OIDC.

**Policies**

Define what authenticated identities are allowed to access.

**Leases**

Define the lifetime of certain dynamic secrets and credentials.

**Audit Devices**

Record Vault requests and responses for auditing, with sensitive values appropriately protected or redacted.

Vault should be configured with strong authentication, restricted policies, TLS, protected storage, and appropriate availability controls.

# 🗁 Secrets in Application Architecture

Applications should separate secret retrieval from business logic.

A common architecture is:

```mermaid id="r6x2cn"
flowchart TD
    A[Application] --> I[Workload Identity]
    I --> S[Secret Manager]
    S --> P[Access Policy Validation]
    P --> D[Authorized Secret]
    D --> A
    A --> DB[Database]
    A --> API[External API]
```

The application authenticates using its workload identity, retrieves only the required secret, and uses it to communicate with dependent services.

This reduces the need to distribute permanent credentials through source code and deployment files.

# 🗁 Secret Leakage Prevention

Secret leakage prevention should be implemented across the complete software lifecycle.

Important controls include:

* Pre-commit secret scanning.
* Repository secret scanning.
* CI/CD secret scanning.
* Secure logging practices.
* Protected artifact storage.
* Restricted access to build outputs.
* Secret masking.
* Dependency and configuration reviews.
* Runtime monitoring.
* Credential rotation procedures.

Avoid exposing secrets through exception messages, debugging output, HTTP responses, telemetry attributes, and application traces.

# 🗁 Incident Response for Exposed Secrets

When a secret is exposed, the priority is to prevent unauthorized use.

A practical response process:

1. Identify the exposed secret and its owner.
2. Determine which systems accept the credential.
3. Revoke or rotate the secret immediately.
4. Review authentication and audit logs.
5. Identify potentially affected resources.
6. Remove the secret from active configurations and exposed locations.
7. Investigate repository history and build artifacts.
8. Check for unauthorized access or modifications.
9. Issue replacement credentials securely.
10. Document the incident and improve preventive controls.

```mermaid id="v8q2ms"
flowchart TD
    A[Secret Exposure Detected] --> B[Identify Credential]
    B --> C[Assess Scope]
    C --> D[Revoke or Rotate]
    D --> E[Investigate Access Logs]
    E --> F[Remove Remaining Exposure]
    F --> G[Issue Replacement]
    G --> H[Verify Recovery]
    H --> I[Improve Controls]
```

Do not rely solely on deleting the exposed value from a repository or message. The original credential must be invalidated at the system that accepts it.

# 🗁 Secrets Security Best Practices

* Use cryptographically secure secret generation.
* Store secrets in dedicated secret managers.
* Avoid hardcoding credentials.
* Never commit real secrets to source repositories.
* Use `.gitignore` for local secret files.
* Enable automated secret scanning.
* Apply least-privilege access policies.
* Separate credentials across environments.
* Prefer short-lived and dynamic credentials.
* Use workload identity where appropriate.
* Encrypt secrets at rest and in transit.
* Rotate credentials according to risk and policy.
* Revoke exposed credentials immediately.
* Avoid printing secrets in logs.
* Audit secret retrieval and administrative operations.
* Protect backups and secret-management infrastructure.
* Test secret recovery and incident-response procedures.

# 🗁 Practical Secrets Security Checklist

**Generation and Storage**

* [ ] Secrets are generated securely.
* [ ] Secrets are stored in protected systems.
* [ ] Encryption is enabled where appropriate.
* [ ] Secret-management access is restricted.
* [ ] Backup access is controlled.

**Application Integration**

* [ ] Applications retrieve secrets securely.
* [ ] Hardcoded credentials are removed.
* [ ] Secrets are not exposed through logs.
* [ ] Applications use separate credentials.
* [ ] Workload identity is used where practical.

**CI/CD**

* [ ] Secret scanning is enabled.
* [ ] Production secrets are restricted.
* [ ] Untrusted workflows cannot access privileged credentials.
* [ ] Secrets are not printed during pipeline execution.
* [ ] Deployment credentials are scoped appropriately.

**Lifecycle Management**

* [ ] Rotation procedures are documented.
* [ ] Exposed credentials can be revoked quickly.
* [ ] Short-lived credentials are used where supported.
* [ ] Unused secrets are retired.
* [ ] Access is periodically reviewed.

**Monitoring and Incident Response**

* [ ] Secret access is audited.
* [ ] Suspicious access is investigated.
* [ ] Secret exposure alerts are configured.
* [ ] Credential revocation procedures are tested.
* [ ] Incident-response responsibilities are documented.

# 🗁 Key Takeaways

* Secrets include passwords, API keys, access tokens, private keys, and encryption keys.
* Exposed credentials can provide direct access to sensitive infrastructure and data.
* Secrets management covers generation, storage, distribution, access, rotation, revocation, and retirement.
* Environment variables are convenient but are not automatically secure secret storage.
* Hardcoded credentials and committed secret files create persistent exposure risks.
* Git secret scanning helps detect accidental credential disclosure.
* Least-privilege access limits the impact of compromised credentials.
* Short-lived and dynamic credentials reduce long-term exposure.
* Rotation replaces existing credentials, while revocation invalidates them.
* Envelope encryption separates data encryption keys from key-encryption keys.
* Kubernetes and Docker provide different secret-delivery mechanisms.
* Cloud secret managers and Vault centralize credential management.
* Workload identity reduces reliance on long-lived credentials.
* Secret exposure requires credential invalidation, investigation, and controlled replacement.
* Secrets security must be enforced throughout the application and infrastructure lifecycle.

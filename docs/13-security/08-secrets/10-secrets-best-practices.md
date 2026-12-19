# Secrets Best Practices

Secrets management is a critical part of application security. Applications, infrastructure, and automated workflows frequently depend on sensitive credentials such as passwords, API keys, database credentials, access tokens, private keys, and certificates.

Poor secret-handling practices can expose entire systems, compromise user data, and provide attackers with unauthorized access to infrastructure.

Effective secrets management requires more than hiding credentials in environment variables. It involves secure generation, storage, access control, distribution, rotation, monitoring, and revocation throughout the secret lifecycle.

# 🗁 Learning Objectives

After completing this document, you should understand:

* Fundamental secrets-management principles.
* Secure secret generation and storage.
* Environment-variable security.
* Centralized secret management.
* Authentication and authorization.
* Secret rotation and revocation.
* Secure application integration.
* CI/CD and container security.
* Secret scanning and incident response.
* Common secrets-management mistakes.
* Practical Node.js and TypeScript security patterns.

# 🗁 Core Secrets Management Principles

A secure secrets-management strategy should follow these principles.

**Confidentiality**

Only authorized users, applications, and services should access secrets.

**Least privilege**

Every identity should receive only the permissions required for its responsibilities.

**Centralization**

Use a dedicated secret-management system instead of distributing credentials across source repositories and configuration files.

**Short-lived credentials**

Prefer temporary credentials over permanent credentials whenever supported.

**Encryption**

Protect secrets during storage and transmission.

**Auditability**

Record who accessed or modified secrets, when the operation occurred, and whether it succeeded.

**Lifecycle management**

Manage secrets from creation through distribution, rotation, expiration, and revocation.

**Separation of duties**

Separate secret administration, application access, and infrastructure responsibilities where appropriate.

# 🗁 Use a Dedicated Secret Manager

Avoid storing production secrets directly in application source code or ordinary configuration files.

Use a dedicated secret-management platform such as:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.

A secret manager can provide centralized access control, encryption, audit logging, versioning, and rotation capabilities.

Example architecture:

```mermaid
flowchart TD
    A[Developer or CI/CD Pipeline] --> B[Secret Manager]
    C[Application Workload] --> B
    D[Infrastructure Service] --> B
    B --> E[Authentication]
    E --> F[Authorization Policies]
    F --> G[Encrypted Secret Storage]
    B --> H[Audit Logging]
    H --> I[Security Monitoring]
```

Applications should authenticate using workload identity or another secure authentication mechanism rather than relying on embedded administrative credentials.

# 🗁 Never Hardcode Secrets

Hardcoding means placing sensitive values directly inside source code.

Avoid:

```typescript
const databasePassword = "production-password";
const apiKey = "secret-api-key";
```

This creates several risks:

* Credentials become part of source history.
* Developers may unintentionally expose secrets.
* Logs and debugging output may reveal values.
* Credentials may be copied into build artifacts.
* Rotation requires code changes and redeployment.

Prefer retrieving secrets through a secure configuration or secret-provider abstraction.

```typescript
interface SecretProvider {
  getSecret(name: string): Promise<string>;
}

class ApplicationConfig {
  constructor(
    private readonly secrets: SecretProvider
  ) {}

  async getApiKey(): Promise<string> {
    return this.secrets.getSecret("external-api/key");
  }
}
```

The provider should retrieve the value from an approved secret-management system.

# 🗁 Protect Environment Variables

Environment variables are commonly used to deliver configuration and secrets to applications.

Example:

```bash
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application
DATABASE_USER=app_user
```

Environment variables are useful, but they are not a complete secret-management solution.

Potential exposure paths include:

* Process inspection.
* Diagnostic reports.
* Debugging output.
* Container configuration.
* Deployment configuration.
* Accidentally printed environment dumps.

Best practices:

* Never commit production credentials to `.env` files.
* Restrict access to deployment configuration.
* Avoid printing environment variables.
* Use secure secret injection mechanisms.
* Separate environment-specific credentials.
* Rotate credentials when exposure is suspected.
* Avoid passing secrets through command-line arguments.

# 🗁 Secure `.env` File Handling

For local development, `.env` files can provide a convenient way to configure applications.

Example:

```dotenv
DATABASE_URL=postgresql://app_user:placeholder@localhost:5432/appdb
API_KEY=development-placeholder
```

Add local secret files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

The example file should contain placeholders rather than actual credentials.

Example `.env.example`:

```dotenv
DATABASE_URL=
API_KEY=
JWT_SECRET=
```

Use `.env` files only as a local development delivery mechanism, not as a replacement for production secret management.

# 🗁 Generate Strong Secrets

Secrets should be generated using cryptographically secure random number generators.

Avoid:

* Predictable strings.
* Sequential numbers.
* Usernames and dates.
* Reused passwords.
* Ordinary pseudorandom generators for security credentials.

Node.js provides the built-in `crypto` module.

Generate a random secret:

```typescript
import { randomBytes } from "node:crypto";

const secret = randomBytes(32).toString("hex");

console.log(secret);
```

This generates 32 random bytes, represented as 64 hexadecimal characters.

For URL-safe tokens:

```typescript
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("base64url");
```

Use an appropriate length and encoding for the intended credential format.

# 🗁 Separate Secrets by Environment

Development, staging, and production environments should not share the same credentials.

Example:

```text
Development
  database credentials
  development API keys
  test signing keys

Staging
  staging database credentials
  staging API keys
  staging signing keys

Production
  production database credentials
  production API keys
  production signing keys
```

Benefits:

* Limits the impact of credential exposure.
* Prevents accidental production access from development systems.
* Allows independent rotation.
* Supports environment-specific access policies.

Use separate secret paths, identities, policies, or cloud accounts where appropriate.

# 🗁 Apply Least Privilege

Applications should access only the secrets necessary for their operations.

For example:

| Application | Permitted access |
|---|---|
| Authentication service | Authentication database credentials |
| Payment service | Payment-provider credentials |
| Reporting service | Read-only reporting database credentials |
| Notification service | Email-provider credentials |

Avoid giving every service access to a shared collection of production secrets.

A policy-based secret manager can enforce these restrictions.

```hcl
path "secret/data/payment-service/*" {
  capabilities = ["read"]
}
```

This is an illustrative HashiCorp Vault KV version 2 policy path.

Authorization should also consider environment, workload identity, secret purpose, and operational requirements.

# 🗁 Prefer Short-Lived Credentials

Long-lived credentials increase the period during which an exposed secret can be abused.

Where supported, prefer:

* Temporary cloud credentials.
* Dynamic database credentials.
* Short-lived access tokens.
* Automatically renewed certificates.
* Workload identity federation.

Example:

```mermaid
flowchart TD
    A[Application Starts] --> B[Authenticate Workload]
    B --> C[Request Temporary Credential]
    C --> D[Receive Credential and Expiration]
    D --> E[Use Credential]
    E --> F{Credential Near Expiration?}
    F -->|Yes| G[Renew or Request New Credential]
    G --> E
    F -->|No| H[Continue Application]
```

Applications must handle expiration and renewal correctly.

Short-lived credentials should not be replaced with permanent credentials simply to avoid implementing renewal logic.

# 🗁 Implement Secret Rotation

Secret rotation replaces existing credentials with new credentials.

A rotation policy should define:

* Which secrets require rotation.
* Rotation frequency or triggering conditions.
* Responsible teams or automated systems.
* Consumer update procedures.
* Validation requirements.
* Old credential revocation.
* Recovery procedures.

A safe rotation workflow:

```mermaid
flowchart TD
    A[Rotation Trigger] --> B[Generate New Credential]
    B --> C[Update Target Service]
    C --> D[Validate New Credential]
    D --> E[Update Application Consumers]
    E --> F[Verify Application Operation]
    F --> G[Revoke Old Credential]
    G --> H[Record Rotation]
```

Where possible, support overlapping credentials during the transition.

Do not assume that changing a secret in a vault automatically updates every application using the previous value.

# 🗁 Revoke Compromised Secrets Immediately

If a credential is exposed, deleting the visible value from source code is not sufficient.

The credential may still exist in:

* Git history.
* Build artifacts.
* CI/CD logs.
* Container images.
* Backups.
* Developer machines.
* Monitoring systems.

A proper response should include:

1. Identify the exposed credential.
2. Determine which systems use it.
3. Revoke or disable the credential.
4. Generate a replacement.
5. Update authorized consumers.
6. Investigate potential unauthorized access.
7. Remove exposed copies where possible.
8. Review the exposure source.
9. Add preventive controls.

Revocation and replacement are more important than simply deleting the leaked text.

# 🗁 Never Log Secret Values

Application logs should never contain:

* Passwords.
* API keys.
* Access tokens.
* Refresh tokens.
* Database connection strings containing credentials.
* Private keys.
* Session identifiers where they enable session takeover.

Avoid:

```typescript
console.log("API key:", apiKey);
console.log("Database URL:", databaseUrl);
```

Prefer:

```typescript
console.log("External API configuration loaded");
console.log("Database connection initialized");
```

For structured logging, explicitly redact sensitive fields.

Example:

```typescript
const sensitiveFields = [
  "password",
  "apiKey",
  "accessToken",
  "refreshToken",
  "authorization"
];

function redact(
  data: Record<string, unknown>
): Record<string, unknown> {
  return Object.fromEntries(
    Object.entries(data).map(([key, value]) => [
      key,
      sensitiveFields.includes(key)
        ? "[REDACTED]"
        : value
    ])
  );
}
```

A production redaction implementation should handle nested objects, case variations, headers, arrays, and serialized payloads.

# 🗁 Protect Secrets in CI/CD Pipelines

CI/CD pipelines frequently require credentials for:

* Source-code repositories.
* Container registries.
* Cloud platforms.
* Deployment environments.
* Package registries.
* Infrastructure automation.

Recommended practices:

* Use the CI/CD platform's protected secret store or an external secret manager.
* Prefer OIDC-based workload federation where supported.
* Avoid permanent cloud access keys.
* Restrict secrets to trusted branches and deployment environments.
* Require approval for production deployments where appropriate.
* Prevent secrets from appearing in pipeline output.
* Restrict access to pipeline configuration.
* Audit secret access and deployment activity.

Example:

```mermaid
flowchart TD
    A[CI/CD Workflow] --> B[Workload Identity]
    B --> C[Cloud Identity Provider]
    C --> D[Temporary Access Token]
    D --> E[Secret Manager]
    E --> F[Retrieve Deployment Secret]
    F --> G[Deploy Application]
```

Do not assume that a masked CI/CD variable is impossible to expose. Encoded, transformed, or partially printed values may bypass simplistic masking.

# 🗁 Protect Secrets in Docker

Avoid placing secrets inside Dockerfiles.

Incorrect:

```dockerfile
ENV API_KEY="production-secret"
```

Also avoid copying `.env` files into production images.

Use `.dockerignore`:

```dockerignore
.env
.env.*
*.pem
*.key
secrets/
```

For production, use an appropriate secret-delivery mechanism.

Docker Swarm provides a dedicated secrets feature. For other container deployments, use the platform's supported secret manager or workload integration rather than assuming that a generic Compose environment variable provides equivalent protection.

# 🗁 Protect Secrets in Kubernetes

Kubernetes Secrets provide a native mechanism for delivering sensitive configuration to workloads.

However, Kubernetes Secrets are Base64-encoded by default, not encrypted by Base64 itself.

Security measures include:

* Configure encryption at rest for the Kubernetes datastore.
* Apply restrictive RBAC policies.
* Restrict access to service-account tokens.
* Avoid exposing secret values in manifests and logs.
* Use external secret-management integrations where appropriate.
* Separate secrets by namespace and application.
* Restrict access to the Kubernetes API.

For more advanced requirements, consider:

* External Secrets Operator.
* Secrets Store CSI Driver.
* HashiCorp Vault integrations.
* Cloud-provider secret-management integrations.

# 🗁 Secure Private Keys and Certificates

Private keys require especially strong protection because they may enable identity impersonation, data decryption, or unauthorized signing.

Best practices:

* Restrict private-key access.
* Use managed key services or HSMs where appropriate.
* Avoid committing private keys to repositories.
* Use secure key generation.
* Protect backups.
* Monitor certificate expiration.
* Rotate compromised keys and certificates.
* Maintain certificate renewal procedures.

Never treat a public certificate as secret information, but always protect its associated private key.

# 🗁 Secure Secret Backups

Secret backups may contain sensitive information and should receive protection equivalent to or stronger than the original storage system.

Recommended controls:

* Encrypt backups.
* Restrict backup access.
* Store backup encryption keys separately.
* Maintain integrity checks.
* Define retention policies.
* Test restoration.
* Audit backup access.
* Protect recovery credentials.

For systems that use envelope encryption, preserve the key-management dependencies required to decrypt restored data.

Do not destroy encryption keys while existing backups or stored data still depend on them.

# 🗁 Secret Scanning

Secret scanning identifies potentially exposed credentials in source code, repositories, configuration files, and other artifacts.

Common tools include:

* Gitleaks.
* TruffleHog.
* GitHub secret scanning.
* GitLab secret detection.

A secure development workflow can include:

```mermaid
flowchart TD
    A[Developer Writes Code] --> B[Local Secret Scanner]
    B --> C[Commit Changes]
    C --> D[Repository Secret Scanning]
    D --> E[CI/CD Security Scanning]
    E --> F{Secret Detected?}
    F -->|No| G[Continue Build]
    F -->|Yes| H[Block or Flag Build]
    H --> I[Investigate Finding]
    I --> J[Revoke and Rotate if Exposed]
    J --> K[Remove Secret Exposure]
```

Scanning tools may produce false positives and cannot guarantee that every secret is detected.

Confirmed exposed credentials must be revoked or rotated, even if the source file is later corrected.

# 🗁 Secure Application Configuration

Applications should load configuration through a controlled configuration layer.

Example:

```typescript
interface AppConfig {
  databaseUrl: string;
  externalApiKey: string;
}

function loadConfig(): AppConfig {
  const databaseUrl = process.env.DATABASE_URL;
  const externalApiKey = process.env.EXTERNAL_API_KEY;

  if (!databaseUrl || !externalApiKey) {
    throw new Error(
      "Required application configuration is missing"
    );
  }

  return {
    databaseUrl,
    externalApiKey
  };
}
```

This example validates required configuration values.

For production applications, the deployment platform should inject these values from an approved secret-management mechanism.

Avoid printing the returned configuration object because it contains sensitive values.

# 🗁 Handle Secret Access Failures Securely

Applications should handle secret-management failures without exposing credentials or silently weakening security.

Common failures include:

* Authentication failure.
* Authorization denial.
* Network timeout.
* Secret not found.
* Secret version unavailable.
* Expired credentials.
* Vault service unavailable.

Recommended behavior:

* Fail closed when required credentials cannot be obtained.
* Use bounded retries with exponential backoff and jitter.
* Avoid logging secret values.
* Emit sanitized operational errors.
* Alert on repeated authentication failures.
* Define controlled behavior for temporary outages.

Example:

```typescript
async function loadRequiredSecret(
  provider: SecretProvider,
  name: string
): Promise<string> {
  try {
    return await provider.getSecret(name);
  } catch {
    throw new Error(
      `Unable to load required secret: ${name}`
    );
  }
}
```

The underlying error should be handled through secure observability mechanisms when diagnostic details are required.

# 🗁 Common Secrets Management Mistakes

| Mistake | Consequence | Better Practice |
|---|---|---|
| Hardcoding credentials | Repository exposure | Centralized secret management |
| Committing `.env` files | Credential leakage | Git ignore and secret scanning |
| Sharing credentials | Difficult accountability | Individual workload identities |
| Excessive permissions | Larger attack surface | Least privilege |
| Long-lived API keys | Extended exposure window | Short-lived credentials |
| Logging tokens | Session or service compromise | Redaction |
| Weak rotation procedures | Stale credentials | Automated lifecycle management |
| Base64 treated as encryption | Readable secret data | Proper encryption |
| Only deleting leaked secrets | Credential remains valid | Revoke and replace |
| Unprotected backups | Secondary exposure path | Encrypted backups |
| Shared environments | Cross-environment compromise | Environment isolation |
| Blind retry loops | Service instability | Bounded retry and backoff |

# 🗁 Secrets Management Maturity Model

A practical maturity model helps teams evaluate their current security practices.

| Level | Characteristics |
|---|---|
| Level 1 — Ad hoc | Secrets manually stored in source or local files |
| Level 2 — Basic | Environment-specific configuration and access restrictions |
| Level 3 — Centralized | Dedicated secret manager and access policies |
| Level 4 — Automated | Rotation, scanning, and audit monitoring |
| Level 5 — Advanced | Workload identity, dynamic credentials, automated response, and continuous governance |

Organizations should improve their maturity according to application risk, operational requirements, and available infrastructure.

# 🗁 Practical Implementation Checklist

**Secret creation**

* [ ] Generate secrets using cryptographically secure randomness.
* [ ] Use sufficient entropy.
* [ ] Avoid predictable or reused credentials.
* [ ] Separate credentials by environment.

**Secret storage**

* [ ] Use an approved secret manager.
* [ ] Encrypt secrets at rest.
* [ ] Protect backups.
* [ ] Restrict access to secret storage.

**Access management**

* [ ] Use workload identity where supported.
* [ ] Apply least-privilege permissions.
* [ ] Separate application and administrative identities.
* [ ] Audit secret access.

**Application integration**

* [ ] Never hardcode production secrets.
* [ ] Avoid logging secret values.
* [ ] Validate required configuration.
* [ ] Handle secret retrieval failures.
* [ ] Implement appropriate caching and refresh behavior.

**Lifecycle management**

* [ ] Define rotation policies.
* [ ] Support credential revocation.
* [ ] Monitor expiration.
* [ ] Prefer dynamic credentials when appropriate.
* [ ] Test credential replacement procedures.

**Development and deployment**

* [ ] Enable repository secret scanning.
* [ ] Protect CI/CD secret storage.
* [ ] Avoid secrets in Docker images.
* [ ] Configure Kubernetes secret protection.
* [ ] Review deployment permissions.

**Incident response**

* [ ] Maintain a credential-exposure response procedure.
* [ ] Revoke exposed credentials immediately.
* [ ] Investigate potential unauthorized access.
* [ ] Rotate affected credentials.
* [ ] Review and improve preventive controls.

# 🗁 Summary

Secrets management protects the credentials and cryptographic material that applications and infrastructure depend on.

A strong implementation uses centralized storage, secure generation, workload identity, least-privilege authorization, encryption, audit logging, rotation, and reliable revocation procedures.

Environment variables and configuration files are delivery mechanisms, not complete secret-management systems.

Secret scanning helps identify accidental exposure, but confirmed compromised credentials must be revoked and replaced.

The ultimate objective is to ensure that every secret is securely generated, stored, accessed, monitored, rotated, and retired throughout its lifecycle.

# 🗁 References

* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
* [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
* [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/)
* [Google Cloud Secret Manager](https://cloud.google.com/secret-manager/docs)
* [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
* [Gitleaks](https://github.com/gitleaks/gitleaks)
* [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html)

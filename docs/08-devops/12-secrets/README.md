# Secrets Management

Secrets management is the process of securely creating, storing, accessing, distributing, rotating, and revoking sensitive information used by applications, infrastructure, and automated systems.

Modern applications depend on credentials and cryptographic material to communicate with databases, external APIs, cloud platforms, message brokers, and other services.

These sensitive values are commonly called secrets.

A secrets management strategy ensures that only authorized users and services can access the credentials they need.

# 🗁 What Are Secrets?

Secrets are sensitive values that provide access to systems, services, data, or cryptographic operations.

Common examples include:

| Secret Type | Example |
|---|---|
| Passwords | Database passwords |
| API Keys | Third-party service API keys |
| Access Tokens | OAuth access tokens |
| Database Credentials | Database usernames and passwords |
| SSH Private Keys | Private keys used for SSH authentication |
| TLS Private Keys | Private keys used for HTTPS |
| Cloud Credentials | Cloud provider access credentials |
| Signing Keys | Keys used to sign software or tokens |
| Encryption Keys | Keys used to encrypt and decrypt data |
| Certificates | Sensitive certificate-related private material |

A secret should be protected against unauthorized disclosure, modification, and misuse.

# 🗁 Why Secrets Management Matters

Applications frequently require credentials to communicate with other systems.

For example:

```text
Application
    |
    +---- Database Credentials
    |
    +---- Payment API Key
    |
    +---- Cloud Access Token
    |
    +---- SMTP Password
    |
    +---- SSH Private Key
```

If these credentials are exposed, attackers may gain unauthorized access to databases, cloud resources, application services, or sensitive business information.

Secrets management helps organizations:

* Prevent credential exposure.
* Centralize sensitive configuration.
* Control access to credentials.
* Rotate compromised or aging secrets.
* Revoke unnecessary credentials.
* Audit secret access.
* Reduce hardcoded credentials.
* Improve deployment security.
* Support automated infrastructure operations.

# 🗁 Secrets vs. Configuration

Configuration describes how an application behaves. Secrets are sensitive values that require additional protection.

| Configuration | Secrets |
|---|---|
| Application port | Database password |
| Log level | API key |
| Feature flag | Access token |
| Database hostname | Database credential |
| Service endpoint | TLS private key |
| Environment name | Cloud access credential |

Example configuration:

```env
APP_PORT=3000
APP_ENV=production
LOG_LEVEL=info
DATABASE_HOST=db.internal
DATABASE_PASSWORD=replace-with-secret
```

The password should be obtained from an appropriate secret-management mechanism rather than committed to source control.

# 🗁 Common Secrets Management Approaches

Several approaches are used to manage application secrets.

**Environment Variables**

Secrets are injected into application processes through environment variables.

**Secret Files**

Sensitive values are mounted or delivered as files with restricted permissions.

**Dedicated Secret Managers**

Credentials are stored in centralized systems designed for secret lifecycle management.

**Cloud Secret Services**

Cloud providers offer managed services for storing and distributing secrets.

**Orchestrator Secret Systems**

Platforms such as Kubernetes provide mechanisms for delivering sensitive configuration to workloads.

The appropriate approach depends on infrastructure, security requirements, deployment architecture, and operational maturity.

# 🗁 Centralized Secrets Management

Centralized secrets management stores sensitive values in a dedicated system rather than distributing credentials across source repositories, configuration files, and deployment scripts.

Example architecture:

```mermaid
flowchart TD
    A["Developer or Administrator"] --> B["Secret Management Platform"]
    B --> C["Encrypted Secret Storage"]
    D["Application"] --> E["Authentication"]
    E --> B
    B --> F["Access Policy Evaluation"]
    F --> G["Authorized Secret Delivery"]
    G --> D
    B --> H["Audit Logs"]
```

Benefits include:

* Centralized access control.
* Consistent secret policies.
* Automated rotation.
* Improved auditability.
* Reduced credential duplication.
* Better integration with deployment pipelines.

# 🗁 Secret Lifecycle

A secret has a lifecycle that begins when it is created and ends when it is revoked or permanently retired.

```mermaid
flowchart TD
    A["Secret Generation"] --> B["Secure Storage"]
    B --> C["Access Authorization"]
    C --> D["Secret Distribution"]
    D --> E["Application Usage"]
    E --> F["Rotation"]
    F --> E
    E --> G["Revocation"]
    G --> H["Secure Retirement"]
```

The main lifecycle stages are:

1. Generate a secret using an appropriate secure mechanism.
2. Store it in an approved secret-management system.
3. Define access permissions.
4. Deliver it to authorized applications or users.
5. Monitor access and usage.
6. Rotate it according to policy or security events.
7. Revoke it when no longer required.
8. Retire the secret and associated copies securely.

# 🗁 Secret Generation

Secrets should be generated using cryptographically secure random number generators.

For example, generate a random value using OpenSSL:

```bash
openssl rand -hex 32
```

Generate a URL-safe random value using Python:

```python
import secrets

token = secrets.token_urlsafe(32)

print(token)
```

Generate a random value using Node.js:

```javascript
import { randomBytes } from "node:crypto";

const secret = randomBytes(32).toString("hex");

console.log(secret);
```

The required entropy and format depend on the secret's purpose and the system consuming it.

Do not generate production credentials using predictable values, timestamps, ordinary random-number functions, or manually constructed strings.

# 🗁 Secret Storage

Secrets should be stored in systems that provide appropriate security controls.

Common storage options include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Kubernetes Secrets.
* Docker Swarm Secrets.
* Encrypted secret stores integrated with deployment platforms.

Important storage characteristics include:

* Encryption at rest.
* Encryption in transit.
* Authentication.
* Authorization.
* Audit logging.
* Version management.
* Rotation support.
* Backup and recovery.
* Access revocation.

The storage mechanism should match the sensitivity of the secret and the organization's security requirements.

# 🗁 Secret Access Control

Not every user or service should have access to every secret.

Access should follow the principle of least privilege.

Example:

| Identity | Required Access |
|---|---|
| Payment Service | Payment API credential |
| Order Service | Order database credential |
| Deployment Pipeline | Deployment-specific credentials |
| Database Administrator | Authorized database administration credentials |
| Developer | Development environment secrets |
| Monitoring Service | Specific monitoring credentials |

A payment service should not automatically receive access to unrelated database or infrastructure credentials.

# 🗁 Authentication and Authorization

Secret-management systems need to verify the identity of users and services before granting access.

Authentication answers:

**Who or what is requesting access?**

Authorization answers:

**What is that identity allowed to access?**

Common authentication mechanisms include:

* Username and password.
* Multi-factor authentication.
* Client certificates.
* Cloud workload identity.
* Service accounts.
* Machine identity.
* Kubernetes authentication.
* Short-lived authentication tokens.

Authorization may be implemented through role-based access control, policies, or attribute-based access control.

# 🗁 Static and Dynamic Secrets

Secrets can be classified according to how they are generated and managed.

**Static Secrets**

Static secrets are manually created or generated and remain valid until they are explicitly changed or revoked.

Examples:

* Database passwords.
* API keys.
* SSH credentials.

**Dynamic Secrets**

Dynamic secrets are generated on demand and usually have a limited lifetime.

Examples:

* Temporary database credentials.
* Short-lived cloud access credentials.
* Time-limited service credentials.

| Feature | Static Secrets | Dynamic Secrets |
|---|---|---|
| Generation | Usually created in advance | Generated when requested |
| Lifetime | Often long-lived | Usually limited |
| Rotation | Scheduled or manual | Often automated |
| Revocation | Requires explicit management | May expire automatically |
| Exposure Window | Potentially longer | Can be shorter |
| Operational Complexity | Relatively simple | Requires supporting infrastructure |

Dynamic credentials can reduce the impact of credential exposure when they are properly configured.

# 🗁 Secret Rotation

Secret rotation replaces an existing secret with a new value.

Rotation is important when:

* A credential is compromised.
* An employee or contractor leaves.
* A credential reaches its expiration date.
* A security policy requires periodic replacement.
* A service account's access requirements change.

A basic rotation workflow:

```text
Existing Secret
      |
      v
Generate New Secret
      |
      v
Update Secret Store
      |
      v
Update Application Consumers
      |
      v
Verify Successful Authentication
      |
      v
Revoke Old Secret
```

For services that support overlapping credentials, the new credential can be deployed and verified before the old one is revoked.

This reduces downtime during rotation.

# 🗁 Secret Revocation

Revocation disables a secret so that it can no longer authorize access.

Examples include:

* Disabling a compromised API key.
* Revoking an access token.
* Removing an obsolete service account.
* Replacing a leaked SSH key.
* Revoking a TLS certificate.

Revocation should include all relevant copies and consumers, not just deletion from the secret store.

For example, removing an API key from a repository does not invalidate the key itself. The provider must revoke or replace it.

# 🗁 Secrets in Development Environments

Development applications often require database credentials and API keys.

A local `.env` file is a common way to provide development configuration.

Example:

```env
APP_ENV=development
APP_PORT=3000

DATABASE_URL=postgresql://dev_user:password@localhost:5432/app
PAYMENT_API_KEY=development-key
```

Add sensitive environment files to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create a safe template:

```env
APP_ENV=
APP_PORT=
DATABASE_URL=
PAYMENT_API_KEY=
```

The template should document required variable names without containing real credentials.

Development credentials should be separate from production credentials.

# 🗁 Secrets in CI/CD Pipelines

CI/CD pipelines often require credentials to:

* Publish container images.
* Deploy applications.
* Access cloud resources.
* Download private dependencies.
* Run integration tests.
* Connect to deployment environments.

Example GitHub Actions workflow:

```yaml
name: Deploy Application

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          ./scripts/deploy.sh
```

The secret is referenced through the platform's secret mechanism instead of being written directly into the workflow.

Important practices:

* Use environment-specific secrets.
* Restrict deployment permissions.
* Prefer short-lived credentials where supported.
* Avoid printing secret values.
* Protect production environments.
* Audit secret usage.
* Rotate exposed credentials immediately.

# 🗁 Secrets in Docker

Docker applications commonly receive secrets through environment variables, mounted files, or orchestrator-managed secret mechanisms.

Environment variable example:

```bash
docker run \
  -e DATABASE_PASSWORD \
  -e PAYMENT_API_KEY \
  my-application:latest
```

This uses values already present in the host environment.

Environment variables are convenient, but they may be exposed through process inspection, debugging tools, application diagnostics, or container configuration metadata.

For sensitive production workloads, consider dedicated secret delivery mechanisms.

Docker Swarm supports managed secrets.

Create a secret:

```bash
printf "database-password" | docker secret create db_password -
```

List secrets:

```bash
docker secret ls
```

Inspect secret metadata:

```bash
docker secret inspect db_password
```

Swarm secrets are made available to authorized services as files, normally under `/run/secrets/`.

Example service configuration:

```yaml
services:
  app:
    image: my-application:latest
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

Docker Swarm secrets are different from ordinary environment variables and are designed for controlled delivery to Swarm services.

# 🗁 Secrets in Kubernetes

Kubernetes provides Secret objects for storing sensitive configuration.

Create a secret from literal values:

```bash
kubectl create secret generic app-secrets \
  --from-literal=database-password='replace-me' \
  --from-literal=api-key='replace-me'
```

List secrets:

```bash
kubectl get secrets
```

Inspect secret metadata:

```bash
kubectl describe secret app-secrets
```

Reference a secret in a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
spec:
  containers:
    - name: app
      image: my-application:latest
      env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-password
```

Kubernetes Secret values are base64-encoded in their serialized representation. Base64 is encoding, not encryption.

Production environments should configure encryption at rest for the Kubernetes datastore and apply restrictive RBAC permissions.

External secret-management integrations can provide centralized storage and controlled delivery.

# 🗁 Secrets in Terraform

Terraform configurations often require sensitive values for cloud infrastructure and service integrations.

Example variable declaration:

```hcl
variable "database_password" {
  description = "Database administrator password"
  type        = string
  sensitive   = true
}
```

Use the variable:

```hcl
resource "example_database" "main" {
  name     = "application-db"
  password = var.database_password
}
```

The `sensitive` setting controls how Terraform displays sensitive values in normal output.

It does not automatically encrypt every occurrence of the value in Terraform state or prevent all exposure.

Terraform state must therefore be stored in a protected backend with appropriate access controls and encryption.

Where supported, use ephemeral values and write-only resource arguments to reduce sensitive-value persistence.

# 🗁 HashiCorp Vault

HashiCorp Vault is a secrets-management platform designed to securely store, access, and manage sensitive information.

```mermaid
flowchart TD
    A["Applications and Users"] --> B["HashiCorp Vault"]

    B --> C["Authentication"]
    C --> D["Identity Verification"]
    D --> E["Authorization Policies"]

    E --> F["Secrets Management"]

    F --> G["Static Secrets"]
    F --> H["Dynamic Secrets"]
    F --> I["Encryption as a Service"]
    F --> J["PKI Certificates"]

    G --> K["Secure Secret Storage"]
    H --> L["Generate Temporary Credentials"]
    I --> M["Encrypt and Decrypt Data"]
    J --> N["Issue and Manage Certificates"]

    K --> O["Auditing and Access Control"]
    L --> O
    M --> O
    N --> O

    O --> P["Secure Application Infrastructure"]
```

Important Vault capabilities include:

* Secure secret storage.
* Dynamic secret generation.
* Authentication methods.
* Fine-grained access policies.
* Secret leasing and expiration.
* Credential rotation workflows.
* Audit logging.
* Encryption services.

Vault supports different secret engines for different use cases.

Examples include:

| Secret Engine | Purpose |
|---|---|
| KV | Store key-value secrets |
| Database | Generate database credentials |
| AWS | Generate or manage AWS credentials |
| PKI | Issue certificates |
| Transit | Provide encryption operations |

Vault can integrate with applications, infrastructure automation, and container orchestration platforms.

# 🗁 Cloud Secret Management Services

Cloud providers offer managed secret-management services.

AWS Secrets Manager

```mermaid
flowchart TD
    A["Applications and Services"] --> B["AWS Secrets Manager"]

    B --> C["Create and Store Secrets"]
    B --> D["Retrieve Secrets"]
    B --> E["Rotate Secrets"]
    B --> F["Control Access"]

    C --> G["Database Credentials"]
    C --> H["API Keys"]
    C --> I["Application Passwords"]

    D --> J["AWS SDK or API"]
    E --> K["Automatic or Lambda-Based Rotation"]
    F --> L["IAM Policies"]

    G --> M["Encrypted Secret Storage"]
    H --> M
    I --> M

    J --> N["Secure Application Access"]
    K --> M
    L --> M
```

Provides centralized secret storage, retrieval, versioning, and rotation integrations.

Azure Key Vault

```mermaid
flowchart TD
    A["Applications and Azure Services"] --> B["Azure Key Vault"]

    B --> C["Secrets"]
    B --> D["Cryptographic Keys"]
    B --> E["Digital Certificates"]

    C --> F["Store Passwords and API Keys"]
    D --> G["Encryption and Decryption"]
    E --> H["Certificate Lifecycle Management"]

    B --> I["Microsoft Entra ID Authentication"]
    I --> J["Azure RBAC and Access Policies"]

    J --> K["Access Control"]
    F --> L["Secure Cloud Resources"]
    G --> L
    H --> L
    K --> L
```

Provides secure management of secrets, keys, and certificates.

Google Cloud Secret Manager

```mermaid
flowchart TD
    A["Applications and Google Cloud Services"] --> B["Google Cloud Secret Manager"]

    B --> C["Create Secrets"]
    B --> D["Store Secret Versions"]
    B --> E["Access Secrets"]
    B --> F["Manage Secret Lifecycle"]

    C --> G["API Keys"]
    C --> H["Database Credentials"]
    C --> I["Application Passwords"]

    G --> J["Encrypted Secret Storage"]
    H --> J
    I --> J

    D --> K["Version Management"]
    E --> L["IAM Access Control"]
    F --> M["Expiration and Rotation"]

    J --> N["Secure Application Configuration"]
    K --> N
    L --> N
    M --> N
```

Provides centralized secret storage, version management, access control, and auditing.

These services reduce the operational burden of maintaining a dedicated secret-storage infrastructure.

# 🗁 Secret Management vs. Encryption

Secrets management and encryption are related but different security concepts.

| Secrets Management | Encryption |
|---|---|
| Manages sensitive credentials and values | Protects data through cryptographic transformations |
| Controls access and distribution | Protects confidentiality |
| Handles rotation and revocation | Uses cryptographic keys |
| Provides secret lifecycle management | Provides encryption and decryption operations |
| Example: Database password management | Example: AES data encryption |

A secret manager may use encryption to protect stored secrets, but encryption alone does not provide a complete secret lifecycle-management system.

# 🗁 Common Secrets Management Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Hardcoding credentials | Secrets exposed in source code | Use secret injection or a secret manager |
| Committing `.env` files | Credentials enter version history | Use `.gitignore` and secure local configuration |
| Reusing credentials | One compromise affects multiple systems | Use unique credentials |
| Excessive permissions | Larger security impact | Apply least privilege |
| Never rotating secrets | Long-lived exposure | Establish rotation policies |
| Logging credentials | Secrets appear in log platforms | Redact sensitive values |
| Sharing production secrets with developers | Unnecessary production access | Use separate environments |
| Using static cloud credentials everywhere | Increased credential-management burden | Prefer workload identity and short-lived credentials |
| Treating Base64 as encryption | Sensitive values remain recoverable | Use actual encryption and access controls |
| Ignoring backups | Secret copies may remain exposed | Protect backups and define expiration policies |

# 🗁 Secrets Scanning

Secrets scanning detects sensitive values in source repositories, configuration files, and development workflows.

It can identify:

* API keys.
* Cloud access credentials.
* Private keys.
* Database passwords.
* Authentication tokens.
* Other credential patterns.

Scanning should occur at multiple stages:

```text
Developer Workstation
        |
        v
Pre-Commit Scanning
        |
        v
Repository Scanning
        |
        v
CI/CD Pipeline Scanning
        |
        v
Periodic Repository Auditing
```

Examples of secrets-scanning tools include:

* Gitleaks.
* TruffleHog.
* GitHub Secret Scanning.
* GitLab Secret Detection.

If a real secret is detected, remove it from exposed locations and revoke or rotate the credential. Deleting the visible value alone does not invalidate it.

# 🗁 Secrets Management Best Practices

* Never hardcode production credentials.
* Use centralized secret-management systems.
* Generate secrets with cryptographically secure methods.
* Apply least-privilege access policies.
* Use separate credentials for different environments.
* Prefer short-lived credentials where practical.
* Rotate credentials according to risk and policy.
* Revoke compromised or unnecessary secrets immediately.
* Encrypt secrets at rest and in transit.
* Avoid exposing secrets in logs and error messages.
* Protect CI/CD pipeline credentials.
* Scan repositories for accidentally committed secrets.
* Audit secret access and administrative changes.
* Secure backups and exported secret data.
* Document secret ownership and lifecycle procedures.

# 🗁 Practical Secrets Management Workflow

A typical production application can follow this process:

```mermaid
flowchart TD
    A["Application Requires Credential"] --> B["Authenticate Workload"]
    B --> C["Request Secret"]
    C --> D["Evaluate Access Policy"]
    D --> E{"Authorized?"}
    E -->|No| F["Reject Access"]
    E -->|Yes| G["Retrieve Secret"]
    G --> H["Deliver Securely"]
    H --> I["Application Uses Credential"]
    I --> J["Audit Access"]
    J --> K["Rotate or Revoke When Required"]
```

A mature implementation integrates secret management with identity systems, deployment automation, auditing, and incident-response procedures.

# 🗁 Key Takeaways

* Secrets are sensitive credentials and cryptographic values.
* Secrets management covers generation, storage, access, rotation, and revocation.
* Centralized secret managers improve access control and auditability.
* Static and dynamic secrets have different lifecycle characteristics.
* Applications should retrieve secrets through secure delivery mechanisms.
* CI/CD pipelines, Docker, Kubernetes, and Terraform require careful secret handling.
* HashiCorp Vault and cloud secret services provide dedicated management capabilities.
* Base64 encoding does not provide encryption.
* Secrets scanning helps identify accidental credential exposure.
* Least privilege, rotation, auditing, and secure deletion are essential security practices.

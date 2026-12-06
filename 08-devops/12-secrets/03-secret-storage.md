# Secret Storage

Secret storage is the practice of securely storing, managing, accessing, and protecting sensitive information used by applications and infrastructure.

Secrets include credentials and confidential values that must not be exposed to unauthorized users or systems.

Examples include:

* Database passwords
* API keys
* Access tokens
* SSH private keys
* TLS private keys
* Cloud provider credentials
* OAuth client secrets
* Encryption keys
* Signing keys
* Service account credentials

Secret storage is a critical part of DevOps security because modern applications depend on credentials to communicate with databases, cloud platforms, APIs, and other services.

# 🗁 What Is Secret Storage?

Secret storage provides a controlled location for sensitive information instead of embedding secrets directly into application code or configuration files.

Without centralized secret storage:

```text
Application Source Code
        |
        v
Hardcoded Credentials
        |
        v
Git Repository
        |
        v
Potential Credential Exposure
```

With dedicated secret storage:

```text
Secret Manager
      |
      | Authorized Access
      v
Application Runtime
      |
      v
Database / API / Service
```

The application retrieves the required secret through an authorized mechanism.

# 🗁 Why Secret Storage Matters

Poor secret management can expose critical infrastructure to unauthorized access.

Secret storage helps organizations:

* Prevent credentials from being committed to source control.
* Centralize sensitive configuration.
* Control which applications and users can access secrets.
* Audit secret access.
* Rotate credentials without changing application source code.
* Separate credentials across environments.
* Reduce the impact of credential leakage.
* Support automated deployment workflows.
* Apply consistent security policies.

# 🗁 Types of Secrets

Different secrets serve different security purposes.

| Secret Type | Purpose | Example |
|---|---|---|
| Database Credentials | Authenticate to databases | PostgreSQL password |
| API Keys | Authenticate API requests | Payment API key |
| Access Tokens | Authorize access to services | OAuth access token |
| Refresh Tokens | Obtain new access tokens | OAuth refresh token |
| SSH Private Keys | Authenticate SSH connections | Deployment private key |
| TLS Private Keys | Support encrypted communication | HTTPS private key |
| Encryption Keys | Encrypt and decrypt data | AES key |
| Signing Keys | Sign data or software artifacts | Private signing key |
| Cloud Credentials | Access cloud resources | Service account credential |
| Webhook Secrets | Verify webhook authenticity | HMAC signing secret |

Each secret should have an owner, purpose, access policy, and lifecycle.

# 🗁 Secret Storage Approaches

Secrets can be stored through several mechanisms.

| Approach | Description | Typical Use |
|---|---|---|
| Environment Variables | Inject secrets into process environments | Application runtime |
| Protected Configuration Files | Store secrets in restricted files | Servers and local development |
| CI/CD Secret Stores | Store credentials in deployment platforms | Build and deployment workflows |
| Cloud Secret Managers | Centrally manage encrypted secrets | Cloud applications |
| Dedicated Secret Management Systems | Provide advanced secret lifecycle management | Large infrastructure environments |
| Hardware Security Modules | Protect cryptographic keys in hardware | High-security systems |

The appropriate approach depends on the infrastructure, threat model, operational requirements, and compliance obligations.

# 🗁 Local Secret Storage

During development, applications often need local credentials.

A common approach is to use a `.env` file.

Example:

```env
DATABASE_URL=postgresql://localhost:5432/app
DATABASE_PASSWORD=local-development-password
API_KEY=local-development-api-key
```

Protect the file:

```bash
chmod 600 .env
```

This restricts access to the file owner on Unix-like systems.

Add the file to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Use a template to document required configuration:

```env
DATABASE_URL=
DATABASE_PASSWORD=
API_KEY=
```

Local secret files are convenient for development, but production environments should generally use managed secret-delivery mechanisms.

# 🗁 Protected Configuration Files

Some applications and infrastructure services require secrets in configuration files.

For example:

```text
/etc/myapp/
├── application.conf
└── credentials.conf
```

A Linux secret file can be restricted:

```bash
sudo chown root:myapp /etc/myapp/credentials.conf
sudo chmod 640 /etc/myapp/credentials.conf
```

This allows the root user and members of the `myapp` group to read the file.

Applications should run with dedicated service accounts and only receive access to the files they require.

Avoid storing plaintext credentials in broadly accessible configuration directories.

# 🗁 Secret Storage in CI/CD Platforms

CI/CD systems frequently require credentials to publish packages, access repositories, deploy infrastructure, or communicate with external services.

A secure CI/CD platform generally provides protected secret storage.

For example, a GitHub Actions workflow can retrieve a repository or environment secret:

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
        run: ./deploy.sh
```

The secret is supplied to the deployment process through the workflow environment.

Important practices:

* Restrict secret access to authorized workflows.
* Use environment protection rules for production deployments.
* Avoid printing secret values.
* Limit the lifetime and permissions of deployment tokens.
* Prefer short-lived credentials where supported.
* Audit changes to secret configuration.
* Avoid exposing secrets to untrusted pull-request workflows.

A CI/CD secret store reduces accidental exposure, but workflow permissions and execution context must also be secured.

# 🗁 Cloud Secret Managers

Cloud providers offer managed secret-storage services.

Common examples include:

* AWS Secrets Manager
* AWS Systems Manager Parameter Store
* Azure Key Vault
* Google Cloud Secret Manager

These services typically provide encryption, access policies, audit capabilities, versioning, and integration with cloud identity systems.

<text> </text>

# 🗁 AWS Secrets Manager

<text> </text>

<text> </text>

AWS Secrets Manager stores and manages sensitive values such as database credentials, API keys, and service credentials.

Typical capabilities include:

* Encrypted secret storage.
* Fine-grained IAM access policies.
* Secret versioning.
* Automatic rotation integrations.
* Audit integration with AWS CloudTrail.
* Integration with AWS services.

Example CLI command to create a secret:

```bash
aws secretsmanager create-secret \
  --name production/database \
  --secret-string '{"username":"app_user","password":"example-secret"}'
```

Retrieve a secret:

```bash
aws secretsmanager get-secret-value \
  --secret-id production/database
```

Applications should use an IAM role or another approved identity mechanism to access secrets instead of embedding long-lived AWS credentials.

# 🗁 AWS Systems Manager Parameter Store

AWS Systems Manager Parameter Store stores configuration values and secrets as parameters.

It supports parameter types such as:

* `String`
* `StringList`
* `SecureString`

Example:

```bash
aws ssm put-parameter \
  --name "/production/database/password" \
  --value "example-secret" \
  --type SecureString
```

Retrieve a decrypted secure parameter:

```bash
aws ssm get-parameter \
  --name "/production/database/password" \
  --with-decryption
```

`SecureString` uses AWS Key Management Service for encryption.

Parameter Store is useful for hierarchical configuration management, while Secrets Manager provides additional secret lifecycle and rotation capabilities.

# 🗁 Azure Key Vault

Azure Key Vault provides secure storage for:

* Secrets
* Cryptographic keys
* Certificates

Create a secret:

```bash
az keyvault secret set \
  --vault-name my-key-vault \
  --name database-password \
  --value "example-secret"
```

Retrieve a secret:

```bash
az keyvault secret show \
  --vault-name my-key-vault \
  --name database-password
```

Applications can authenticate using Microsoft Entra ID identities and receive only the permissions they need.

# 🗁 Google Cloud Secret Manager

Google Cloud Secret Manager provides centralized secret storage with access control, versioning, and auditing.

Create a secret:

```bash
gcloud secrets create database-password \
  --replication-policy="automatic"
```

Add a secret version:

```bash
printf '%s' 'example-secret' | \
  gcloud secrets versions add database-password \
  --data-file=-
```

Access the latest version:

```bash
gcloud secrets versions access latest \
  --secret=database-password
```

Applications should use appropriate Google Cloud identities and IAM permissions to retrieve secrets.

# 🗁 HashiCorp Vault

HashiCorp Vault is a dedicated secrets-management platform that provides centralized secret storage and access control.

It supports capabilities such as:

* Secure secret storage.
* Dynamic secrets.
* Authentication methods.
* Access policies.
* Secret versioning through supported engines.
* Credential rotation and revocation.
* Audit logging.
* Encryption services.

Vault can generate temporary database credentials instead of requiring applications to share permanent database passwords.

A typical architecture:

```text
Application
    |
    | Authenticate
    v
HashiCorp Vault
    |
    | Validate Identity and Policy
    v
Secret Engine
    |
    | Issue Secret
    v
Application Receives Credential
```

Vault is especially useful in environments with multiple applications, infrastructure platforms, and secret providers.

# 🗁 Kubernetes Secret Storage

Kubernetes provides a Secret resource for storing sensitive configuration.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-secret
type: Opaque
stringData:
  username: app_user
  password: example-secret
```

Apply the resource:

```bash
kubectl apply -f database-secret.yaml
```

Reference the Secret from a Pod:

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
        - name: DATABASE_USERNAME
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: username
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: password
```

Kubernetes Secret values are not automatically protected by encryption at rest in every cluster configuration. Base64 encoding is not encryption.

Important controls include:

* Enable encryption at rest for Secret data in etcd.
* Restrict access through RBAC.
* Avoid exposing secrets through Pod logs or diagnostic endpoints.
* Limit which containers can access a Secret.
* Use external secret-management integrations where appropriate.
* Restrict access to etcd backups and cluster administration interfaces.

# 🗁 Docker Secret Storage

Docker Swarm provides a secrets mechanism for securely delivering sensitive values to services.

Create a secret:

```bash
printf '%s' 'example-secret' | \
  docker secret create database_password -
```

List secrets:

```bash
docker secret ls
```

Use a secret in a Swarm service:

```bash
docker service create \
  --name application \
  --secret database_password \
  my-application:latest
```

The secret is made available to authorized service tasks as a file, typically under:

```text
/run/secrets/database_password
```

Docker Compose also supports secrets declarations. However, local Compose file-based secrets do not provide the same encrypted storage and distribution guarantees as Docker Swarm secrets.

Choose the mechanism based on the deployment mode and its security requirements.

# 🗁 Secret Storage Encryption

Secret storage systems commonly use encryption to protect data at rest.

Encryption at rest protects stored secret values against unauthorized access to underlying storage.

A common architecture uses envelope encryption:

```text
Application Secret
       |
       v
Data Encryption Key (DEK)
       |
       v
Encrypted Secret
       |
       v
Key Encryption Key (KEK)
       |
       v
Key Management Service
```

The Data Encryption Key encrypts the secret. A Key Encryption Key protects the Data Encryption Key.

This design allows key management systems to control access to encryption material without requiring every application to manage master encryption keys directly.

Encryption at rest should be combined with access control, auditing, and secure delivery.

# 🗁 Secret Access Control

Not every user, service, or application should have access to every secret.

Access control determines:

* Who can retrieve a secret.
* Which secret can be accessed.
* Which operations are permitted.
* Under what conditions access is allowed.
* Whether access is temporary or persistent.

Example access matrix:

| Identity | Database Password | Payment API Key | Deployment Token |
|---|---|---|---|
| Development Application | Development only | Test only | No access |
| Production Application | Production only | Production only | No access |
| CI/CD Deployment Job | No access | No access | Limited access |
| Infrastructure Administrator | Controlled access | Controlled access | Controlled access |

Use least privilege: grant only the permissions necessary for each identity.

# 🗁 Secret Delivery Patterns

Secrets can be delivered to applications through several patterns.

**Environment Variable Injection**

```text
Secret Manager
      |
      v
Deployment Platform
      |
      v
Application Environment
```

This is convenient for many applications, although environment values may be visible through process inspection or diagnostic tools.

**File-Based Delivery**

```text
Secret Manager
      |
      v
Secure Volume or File
      |
      v
Application Reads Secret
```

This approach is useful for applications that expect credentials in files.

**Direct API Retrieval**

```text
Application
      |
      | Authenticated API Request
      v
Secret Manager
      |
      v
Secret Response
```

Direct retrieval allows applications to request secrets when needed and can support centralized authorization and auditing.

**Sidecar or Agent Delivery**

```text
Application Container
        |
        | Read Shared Secret File
        v
Secret Agent
        |
        v
Secret Manager
```

An agent retrieves secrets and makes them available to the application through a controlled interface or shared filesystem.

Each delivery pattern has different operational and security characteristics.

# 🗁 Dynamic Secrets

Dynamic secrets are generated on demand and generally have a limited lifetime.

For example, an application may request a temporary database credential.

```text
Application
    |
    v
Secret Manager
    |
    v
Database Secret Engine
    |
    v
Temporary Database Account
    |
    v
Application
```

Dynamic secrets provide several benefits:

* Reduced reliance on permanent credentials.
* Limited credential lifetime.
* Individual credentials for different workloads.
* Easier revocation.
* Improved access auditing.

When a lease expires or is revoked, the associated credential can be invalidated according to the secret engine's behavior.

Dynamic secrets are particularly useful for database access and cloud infrastructure automation.

# 🗁 Secret Versioning

Secret versioning maintains multiple versions of a secret.

For example:

```text
Database Password
    |
    +---- Version 1
    |
    +---- Version 2
    |
    +---- Version 3 (Current)
```

Versioning supports:

* Credential rotation.
* Controlled rollouts.
* Rollback to a previous version when appropriate.
* Tracking configuration changes.
* Auditing secret updates.

A version history should not become a reason to retain compromised credentials indefinitely. Exposed credentials should be revoked or invalidated.

# 🗁 Secret Storage in Development, Staging, and Production

Secrets should be isolated by environment.

Example:

```text
Secret Manager
    |
    +---- Development
    |       |
    |       +---- Development Database Password
    |       +---- Test API Key
    |
    +---- Staging
    |       |
    |       +---- Staging Database Password
    |       +---- Staging API Key
    |
    +---- Production
            |
            +---- Production Database Password
            +---- Production API Key
```

Recommended practices:

* Use separate credentials for every environment.
* Prevent development workloads from accessing production secrets.
* Restrict production secret access to approved identities.
* Avoid copying production secrets into local development environments.
* Apply separate policies and audit controls.
* Use environment-specific rotation schedules.

# 🗁 Secret Access Auditing

Secret access should be recorded so organizations can investigate suspicious activity.

Useful audit information includes:

* Identity requesting the secret.
* Secret identifier.
* Access timestamp.
* Requested operation.
* Request result.
* Source workload or service.
* Relevant authentication context.

Example audit event:

```json
{
  "event": "secret_access",
  "secret": "production/database",
  "identity": "application-service",
  "operation": "read",
  "result": "success",
  "timestamp": "2026-11-29T10:30:00Z"
}
```

Never include the actual secret value in audit logs.

Audit records should be protected against unauthorized modification and retained according to operational and compliance requirements.

# 🗁 Secret Storage Best Practices

* Use dedicated secret-management systems for production credentials.
* Never hardcode secrets in application source code.
* Never commit real credentials to Git repositories.
* Encrypt sensitive values at rest.
* Use secure transport when retrieving secrets.
* Apply least-privilege access policies.
* Prefer workload identity over long-lived static credentials.
* Separate secrets across development, staging, and production.
* Enable secret access auditing.
* Rotate credentials regularly and after suspected exposure.
* Use short-lived credentials when supported.
* Restrict access to secret-management administration.
* Protect secret backups and recovery mechanisms.
* Avoid exposing secret values through logs, command output, or monitoring systems.
* Review access policies periodically.

# 🗁 Practical Secret Storage Architecture

A production application can use a centralized secret manager with workload identity.

```mermaid
flowchart TD
    A["Application Workload"] --> B["Workload Identity"]
    B --> C["Secret Manager"]
    C --> D["Authentication and Authorization"]
    D --> E{"Access Allowed?"}
    E -->|No| F["Reject Request"]
    E -->|Yes| G["Retrieve Secret"]
    G --> H["Secure Delivery"]
    H --> I["Application Uses Credential"]
    I --> J["Audit Access"]
```

This architecture avoids embedding long-lived secret-management credentials inside application source code.

# 🗁 Common Secret Storage Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Hardcoding credentials | Credentials may leak through source code | Use secret-management systems |
| Committing `.env` files | Secrets become part of repository history | Ignore local secret files |
| Using one password everywhere | One compromise affects multiple systems | Use unique credentials |
| Excessive permissions | Unauthorized workloads can access secrets | Apply least privilege |
| Base64 treated as encryption | Secret values remain recoverable | Use encryption at rest |
| Logging secret values | Credentials may leak into log systems | Redact sensitive data |
| Permanent credentials | Increased exposure window | Prefer short-lived credentials |
| No audit records | Difficult incident investigation | Enable access auditing |
| Unprotected backups | Secrets may leak through recovery copies | Secure backup storage |
| Shared production credentials | Poor accountability and difficult revocation | Use individual workload identities |

# 🗁 Key Takeaways

* Secret storage protects credentials and sensitive configuration.
* Secrets should be separated from application source code.
* Local `.env` files are useful for development but are not a production secret-management platform.
* CI/CD systems and cloud providers offer dedicated secret stores.
* Kubernetes and Docker provide secret-delivery mechanisms with different security properties.
* Encryption, authentication, authorization, and auditing are essential controls.
* Dynamic secrets reduce dependence on long-lived credentials.
* Secret versioning supports controlled updates and rotation.
* Production, staging, and development secrets should remain isolated.
* Least privilege and secure delivery are fundamental to reliable secret management.

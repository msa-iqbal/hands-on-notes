# Cloud Secrets Management

Cloud secrets management is the process of securely creating, storing, accessing, rotating, auditing, and deleting sensitive information used by applications and infrastructure.

Secrets are confidential values that grant access to systems, services, data, or cryptographic operations.

Common examples include:

* Database passwords.
* API keys.
* Access tokens.
* OAuth client secrets.
* SSH private keys.
* TLS private keys.
* Application credentials.
* Service account credentials.
* Webhook signing secrets.
* Encryption-related credentials.

Applications need secrets to communicate with databases, external APIs, cloud services, and other infrastructure components.

Storing these values directly in source code, configuration files, container images, or deployment scripts creates security risks.

Cloud secret management services provide centralized storage, controlled access, auditing, and lifecycle management for sensitive credentials.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What cloud secrets management means.
* Different types of secrets.
* Why secrets require centralized management.
* The difference between secrets and encryption keys.
* How cloud secret managers work.
* How applications retrieve secrets securely.
* Secret rotation and versioning.
* Secret access control and auditing.
* Dynamic secrets and temporary credentials.
* Secret injection in containers and Kubernetes.
* CI/CD secrets management.
* AWS Secrets Manager and Systems Manager Parameter Store.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Common secrets management mistakes.
* How to implement and verify secure secret handling.

# 🗁 What Is a Secret?

A secret is sensitive information that must remain confidential because unauthorized access may allow someone to impersonate an identity, access a protected resource, or perform privileged operations.

Example:

```text
Database Host: db.example.internal
Database Name: application_db
Database Username: app_user
Database Password: ********
```

The hostname and database name may not be confidential in every environment, but the password must be protected.

Another example:

```text
API_KEY=sk_live_example
```

An API key may allow an application to access an external service. If exposed, an unauthorized user may consume resources or access protected data.

# 🗁 Common Types of Secrets

| Secret Type | Example | Purpose |
|---|---|---|
| Database password | PostgreSQL password | Database authentication |
| API key | Third-party API key | External service access |
| Access token | OAuth access token | API authorization |
| Refresh token | OAuth refresh token | Obtain new access tokens |
| Client secret | OAuth client secret | Application authentication |
| SSH private key | SSH key material | Secure remote access |
| TLS private key | Server private key | TLS authentication |
| Webhook secret | Signing secret | Verify webhook authenticity |
| Service credential | Application credential | Workload authentication |
| Signing key | Application signing key | Sign data or tokens |

Not every configuration value is a secret. Public application settings, feature flags, and non-sensitive identifiers may be stored in ordinary configuration systems.

# 🗁 Why Secrets Management Matters

**Prevent credential exposure**

Secrets embedded in source code can leak through repositories, logs, screenshots, build artifacts, and developer workstations.

**Centralize secret storage**

A dedicated secret manager provides a controlled location for sensitive credentials.

**Control access**

Access policies can restrict which users, applications, and workloads may retrieve specific secrets.

**Support rotation**

Secrets can be replaced periodically or after suspected exposure.

**Improve auditing**

Secret access and management operations can be recorded for investigation and compliance.

**Reduce operational complexity**

Applications can retrieve credentials from a centralized service rather than maintaining separate copies across multiple systems.

**Support temporary credentials**

Dynamic credentials can reduce dependence on long-lived passwords and static access keys.

# 🗁 Secrets vs Configuration

Not every configuration value needs secret storage.

| Configuration | Example | Usually Secret? |
|---|---|---|
| Application port | 3000 | No |
| Database hostname | db.internal | Depends on environment |
| Database name | application_db | Usually no |
| Database password | Password value | Yes |
| API endpoint | <https://api.example.com> | Usually no |
| API key | Service access key | Yes |
| Debug mode | false | No |
| TLS private key | Private key material | Yes |

A useful rule is to classify values according to the damage that could occur if an unauthorized person obtained them.

# 🗁 Secrets vs Encryption Keys

Secrets and encryption keys are related but are not identical.

| Feature | Secret | Encryption Key |
|---|---|---|
| Purpose | Authentication or confidential configuration | Cryptographic operations |
| Examples | Password, API token | AES key, RSA private key |
| Storage | Secret manager | Key management service or HSM |
| Usage | Authenticate to a service | Encrypt, decrypt, sign, or verify |
| Lifecycle | Rotation and revocation | Rotation, versioning, disabling, destruction |

Some platforms store both secrets and key material, but dedicated key management services provide additional cryptographic controls.

For example, AWS Secrets Manager stores application secrets, while AWS KMS manages cryptographic keys and key operations.

# 🗁 Secrets Management Architecture

A typical cloud secrets management architecture includes:

* Application or workload.
* Workload identity.
* Secrets management service.
* Access policy.
* Secret storage.
* Audit logging.

```mermaid id="q6h2sz"
flowchart TD
    App[Application]
    Identity[Workload Identity]
    Policy[Access Policy]
    Manager[Cloud Secrets Manager]
    Secret[(Encrypted Secret Storage)]
    Audit[Audit Logs]

    App --> Identity
    Identity --> Policy
    Policy --> Manager
    Manager --> Secret
    Manager --> Audit
    Manager --> App
```

The application authenticates using an approved identity and retrieves only the secrets it is authorized to access.

# 🗁 How Secrets Managers Work

A cloud secrets manager provides an API through which authorized identities can manage and retrieve secrets.

A typical workflow:

1. An administrator creates a secret.
2. The secret manager stores the secret securely.
3. An access policy grants permission to an approved identity.
4. An application authenticates using its workload identity.
5. The application requests the required secret.
6. The service verifies authorization.
7. The secret manager returns the secret.
8. The application uses the value without exposing it unnecessarily.
9. Access and management events are recorded.

```mermaid id="v7c1mp"
sequenceDiagram
    participant App as Application
    participant IAM as Identity Service
    participant SM as Secrets Manager
    participant Audit as Audit Logging

    App->>IAM: Authenticate workload
    IAM-->>App: Temporary identity credentials
    App->>SM: Request secret
    SM->>IAM: Verify permissions
    IAM-->>SM: Authorization result
    SM-->>App: Return authorized secret
    SM->>Audit: Record access event
    App->>App: Use secret securely
```

The exact authentication and authorization flow depends on the cloud provider and integration.

# 🗁 Centralized Secret Storage

Centralized secret storage reduces the number of unmanaged secret copies.

Instead of storing credentials separately in multiple application configuration files, applications retrieve them from a managed service.

Example architecture:

```mermaid id="a3d9vx"
flowchart TD
    SecretManager[Central Secrets Manager]
    AppA[Application A]
    AppB[Application B]
    Worker[Background Worker]
    CI[Deployment Pipeline]

    SecretManager --> AppA
    SecretManager --> AppB
    SecretManager --> Worker
    SecretManager --> CI
```

Each consumer should have a separate identity and receive only the permissions it requires.

Avoid granting every application access to every secret.

# 🗁 Secret Naming and Organization

A consistent naming strategy makes secrets easier to manage.

Example:

```text
production/payments/database
production/payments/stripe-api
production/orders/database
staging/orders/database
development/orders/database
```

Useful naming dimensions include:

* Environment.
* Application.
* Team or department.
* Service.
* Credential purpose.
* Region, when necessary.

Avoid including actual secret values in secret names or descriptions.

# 🗁 Access Control and Least Privilege

Secrets should only be accessible to identities that require them.

Common access control requirements include:

* Application-specific permissions.
* Environment-specific permissions.
* Restricted administrative access.
* Separation of duties.
* Workload identity authentication.
* Audited emergency access.
* Periodic access reviews.

Example access matrix:

| Identity | Development Secrets | Production Secrets |
|---|---|---|
| Developer | Approved access | Normally no direct access |
| Development application | Required development secrets | No access |
| Production application | No access | Required production secrets |
| Security administrator | Controlled administrative access | Controlled administrative access |
| Auditor | Audit metadata | Audit metadata |

Production applications should use dedicated workload identities rather than developer credentials.

# 🗁 Workload Identity

Workload identity allows an application, virtual machine, container, or managed service to authenticate without embedding a long-lived credential in its configuration.

Examples include:

* AWS IAM roles for workloads.
* Azure managed identities.
* Google Cloud service accounts and workload identity federation.
* Kubernetes service account identity integrations.

The application obtains temporary credentials or tokens through its environment and uses them to access authorized services.

This reduces the need to distribute static cloud access keys.

# 🗁 Static vs Dynamic Secrets

**Static secrets**

Static secrets remain valid until they are manually or automatically replaced, revoked, or expired.

Examples:

* Database passwords.
* Long-lived API keys.
* Fixed service credentials.

**Dynamic secrets**

Dynamic secrets are generated on demand and typically have a limited lifetime.

Examples:

* Temporary database credentials.
* Short-lived access tokens.
* Temporary cloud credentials.

| Feature | Static Secrets | Dynamic Secrets |
|---|---|---|
| Lifetime | Often long-lived | Usually limited |
| Creation | Usually predefined | Generated when requested |
| Rotation | Periodic or event-driven | Often tied to expiration |
| Exposure impact | May remain useful until revoked | Limited by expiration and revocation |
| Management | Requires lifecycle controls | Requires issuance and renewal controls |

Dynamic secrets can reduce credential exposure windows, but the application must handle expiration, renewal, and connection replacement correctly.

# 🗁 Secret Rotation

Secret rotation replaces an existing credential with a new value.

Rotation may be:

* Automatic.
* Manual.
* Scheduled.
* Triggered by suspected compromise.
* Triggered by personnel or access changes.

A typical database password rotation workflow:

1. Generate a new password.
2. Update the database credential.
3. Update the secret manager.
4. Ensure applications can retrieve the new value.
5. Reconnect or refresh application connections.
6. Verify successful authentication.
7. Revoke the old password when safe.

The order of operations depends on whether the database or application supports overlapping credentials and version-based rotation.

```mermaid id="m6u1fk"
flowchart TD
    Current[Current Credential]
    Generate[Generate New Credential]
    UpdateDB[Update Database]
    UpdateSM[Update Secrets Manager]
    Refresh[Refresh Application Connections]
    Verify[Verify Authentication]
    Revoke[Revoke Old Credential]

    Current --> Generate
    Generate --> UpdateDB
    UpdateDB --> UpdateSM
    UpdateSM --> Refresh
    Refresh --> Verify
    Verify --> Revoke
```

Production rotation should include rollback and failure recovery procedures.

# 🗁 Secret Versioning

Secret versioning preserves multiple versions of a secret.

Example:

```text
database-password
    version-1
    version-2
    version-3
```

Versioning can support:

* Controlled rotation.
* Rollback.
* Deployment coordination.
* Auditing.
* Application migration.

Version retention and recovery behavior vary by provider.

Avoid allowing obsolete secret versions to remain accessible indefinitely without a documented reason.

# 🗁 Secret Expiration and Revocation

Expiration limits how long a credential remains valid.

Revocation invalidates a credential before its expected expiration.

Common reasons include:

* Credential exposure.
* Employee departure.
* Application retirement.
* Access policy changes.
* Security incident response.
* Vendor integration changes.

Deleting a secret from a secret manager does not necessarily revoke the credential at the system that issued it.

For example, deleting a database password from secret storage does not automatically invalidate that password in PostgreSQL.

Credential revocation must be performed at the issuing system when required.

# 🗁 Secret Caching

Applications may cache retrieved secrets to reduce latency and API usage.

Caching introduces a trade-off:

* Longer cache periods reduce requests.
* Shorter cache periods improve responsiveness to rotation and revocation.

Recommended practices:

* Use a bounded cache lifetime.
* Refresh credentials before expiration.
* Handle authentication failures after rotation.
* Avoid logging cached secret values.
* Protect in-memory secret handling.
* Define behavior when the secret manager is temporarily unavailable.

Do not assume that changing a secret automatically updates every running application instance.

# 🗁 Environment Variables and Secrets

Environment variables are commonly used to pass configuration to applications.

Example:

```bash
DATABASE_HOST=db.example.internal
DATABASE_USER=app_user
DATABASE_PASSWORD=<secret-value>
```

Environment variables can be convenient, but they are not a secret management system.

Depending on the runtime and operating system, values may be exposed through:

* Process inspection.
* Diagnostic output.
* Crash reports.
* Container configuration.
* Deployment metadata.
* Debugging tools.

Use environment variables only with an appropriate threat model and runtime controls. Prefer supported secret integrations or secure file-based delivery when they provide better protection.

# 🗁 Secrets in Source Code

Never hardcode production credentials in source code.

Bad example:

```javascript
const database = {
    host: "db.example.internal",
    user: "admin",
    password: "production-password"
};
```

Better approach:

```javascript
const database = {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD
};
```

The environment values must still be supplied securely by the deployment platform or a secrets integration.

Using environment variables does not automatically make a secret secure.

# 🗁 Secrets in Git Repositories

Secrets accidentally committed to Git can remain in:

* Current files.
* Previous commits.
* Branches.
* Tags.
* Forks.
* Pull request references.
* Build artifacts.

Removing a secret from the latest commit does not guarantee that it has disappeared from repository history.

If a secret is exposed:

1. Revoke or rotate the credential.
2. Investigate possible unauthorized usage.
3. Remove the exposed value from active source files.
4. Review repository history and distribution.
5. Notify relevant security stakeholders.
6. Add secret scanning and prevention controls.

Credential rotation is more important than relying solely on rewriting Git history.

# 🗁 Secret Scanning

Secret scanning detects potentially exposed credentials in repositories and other development assets.

Useful approaches include:

* GitHub secret scanning.
* GitLab secret detection.
* Gitleaks.
* TruffleHog.
* Pre-commit scanning.
* CI/CD secret scanning.
* Repository push protection.

Example using Gitleaks:

```bash
gitleaks detect \
  --source . \
  --redact
```

Run a scan against the working directory before publishing changes.

Secret scanning may produce false positives and cannot guarantee detection of every exposed credential.

# 🗁 Secrets in CI/CD Pipelines

CI/CD pipelines require access to deployment credentials and external services.

Examples include:

* Container registry credentials.
* Cloud deployment identities.
* Package registry tokens.
* Signing credentials.
* Database migration credentials.
* Deployment API keys.

Recommended practices:

* Use the CI/CD platform's protected secret storage.
* Prefer workload identity federation or short-lived credentials.
* Restrict secrets to approved repositories and environments.
* Protect production deployment environments.
* Mask secret values in logs where supported.
* Avoid printing environment variables.
* Limit pipeline permissions.
* Separate development and production credentials.
* Rotate exposed credentials immediately.

# 🗁 CI/CD Secret Injection Architecture

```mermaid id="c8u3qw"
flowchart TD
    Developer[Developer]
    Repository[Source Repository]
    Pipeline[CI/CD Pipeline]
    Identity[Workload Identity]
    SecretManager[Cloud Secrets Manager]
    Deploy[Deployment Target]

    Developer --> Repository
    Repository --> Pipeline
    Pipeline --> Identity
    Identity --> SecretManager
    SecretManager --> Pipeline
    Pipeline --> Deploy
```

The pipeline should retrieve only the credentials needed for its specific deployment operation.

# 🗁 Secrets in Docker

Container images should not contain production secrets.

Avoid:

* Hardcoded passwords in Dockerfiles.
* Credentials copied into image layers.
* Secrets committed to image build contexts.
* Permanent credentials embedded in container environment defaults.

Bad example:

```dockerfile
ENV DATABASE_PASSWORD=production-password
```

A better approach is to supply secrets at runtime through the container platform's approved secret integration.

Docker BuildKit supports build-time secret mounts:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:latest

RUN --mount=type=secret,id=registry_token \
    token="$(cat /run/secrets/registry_token)" && \
    echo "Authenticated build step completed"
```

Build command:

```bash
docker build \
  --secret id=registry_token,src=./registry-token.txt \
  -t secure-build .
```

The example demonstrates secret mounting during a build. The build process must still avoid printing or persisting the secret through generated files, command output, or build artifacts.

# 🗁 Secrets in Kubernetes

Kubernetes provides Secret objects for storing sensitive configuration.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-credentials
  namespace: production
type: Opaque
stringData:
  username: app_user
  password: replace-with-secret
```

Apply the resource:

```bash
kubectl apply -f database-secret.yaml
```

Reference it from a Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
  namespace: production
spec:
  containers:
    - name: application
      image: example/application:latest
      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-credentials
              key: password
```

Important considerations:

* Kubernetes Secret data is base64-encoded, not automatically encrypted by base64.
* Configure encryption at rest for Kubernetes API data.
* Restrict access using RBAC.
* Protect etcd backups.
* Avoid committing plaintext secret manifests.
* Consider external secret management integrations.
* Restrict access to privileged nodes and workloads.

# 🗁 External Secrets Management for Kubernetes

External secret management systems allow Kubernetes workloads to consume secrets stored outside the cluster.

Examples include:

* External Secrets Operator.
* Secrets Store CSI Driver.
* Cloud provider secret manager integrations.
* Vault integrations.

Typical architecture:

```mermaid id="l3z7nm"
flowchart TD
    CloudSM[Cloud Secret Manager]
    Identity[Workload Identity]
    Operator[External Secrets Operator]
    K8sSecret[Kubernetes Secret]
    Pod[Application Pod]

    Pod --> Identity
    Identity --> CloudSM
    CloudSM --> Operator
    Operator --> K8sSecret
    K8sSecret --> Pod
```

The integration should use workload identity and narrowly scoped permissions.

External secret integrations do not automatically eliminate all local copies. Depending on the integration, secret values may still be synchronized into Kubernetes Secret objects or mounted into workloads.

# 🗁 AWS Secrets Manager

AWS Secrets Manager is a managed service for storing, retrieving, rotating, and auditing application secrets.

Common use cases include:

* Database credentials.
* API credentials.
* Application passwords.
* Third-party service credentials.

Features include:

* Secret versioning.
* Encryption using AWS KMS.
* Fine-grained IAM permissions.
* Rotation integration for supported services.
* Audit events through AWS CloudTrail.
* Programmatic retrieval through AWS SDKs and APIs.

# 🗁 Create an AWS Secret

Create a secret:

```bash
aws secretsmanager create-secret \
  --name production/database \
  --description "Production database credentials" \
  --secret-string '{
    "username": "app_user",
    "password": "<replace-with-secure-value>"
  }'
```

For production use, provide secret values through an appropriately protected deployment or administration workflow rather than exposing them in shell history or process arguments.

Retrieve a secret:

```bash
aws secretsmanager get-secret-value \
  --secret-id production/database
```

Inspect secret metadata:

```bash
aws secretsmanager describe-secret \
  --secret-id production/database
```

List secrets:

```bash
aws secretsmanager list-secrets
```

# 🗁 AWS Secret Versioning

AWS Secrets Manager uses versions and staging labels.

Common staging labels include:

* `AWSCURRENT`
* `AWSPREVIOUS`
* `AWSPENDING`

Retrieve the current version:

```bash
aws secretsmanager get-secret-value \
  --secret-id production/database \
  --version-stage AWSCURRENT
```

These labels support rotation workflows and version transitions.

# 🗁 AWS Secret Rotation

AWS Secrets Manager supports rotation for supported secret types and configurations.

Enable rotation:

```bash
aws secretsmanager rotate-secret \
  --secret-id production/database \
  --rotation-lambda-arn <rotation-lambda-arn> \
  --rotation-rules '{"AutomaticallyAfterDays":30}'
```

Rotation requires a compatible rotation implementation, suitable permissions, and an operationally valid credential update process.

Inspect rotation configuration:

```bash
aws secretsmanager describe-secret \
  --secret-id production/database \
  --query '{RotationEnabled:RotationEnabled,Rules:RotationRules}'
```

# 🗁 AWS Parameter Store

AWS Systems Manager Parameter Store stores configuration data and secrets as parameters.

Parameter types include:

* String.
* StringList.
* SecureString.

`SecureString` uses AWS KMS to protect sensitive parameter values.

Create a secure parameter:

```bash
aws ssm put-parameter \
  --name "/production/database/password" \
  --type SecureString \
  --value "<secret-value>"
```

Retrieve a decrypted value:

```bash
aws ssm get-parameter \
  --name "/production/database/password" \
  --with-decryption
```

List parameters:

```bash
aws ssm describe-parameters
```

# 🗁 Secrets Manager vs Parameter Store

| Feature | AWS Secrets Manager | Parameter Store |
|---|---|---|
| Primary purpose | Secret lifecycle management | Configuration and parameter storage |
| Secret rotation | Built-in rotation workflows for supported integrations | Rotation must be implemented separately |
| Versioning | Supported | Supported |
| Secure storage | KMS-backed encryption | SecureString with KMS |
| Typical use | Application credentials | Configuration and protected parameters |
| Integration | AWS services and applications | Systems Manager and applications |

Choose the service according to lifecycle, integration, operational, and cost requirements.

# 🗁 Azure Key Vault

Azure Key Vault provides centralized management for:

* Secrets.
* Cryptographic keys.
* Certificates.

Common use cases include:

* Application passwords.
* API credentials.
* Database connection credentials.
* TLS certificates.
* Cryptographic key operations.

Azure Key Vault integrates with Azure services and applications through identity-based access.

# 🗁 Create an Azure Secret

Create a Key Vault:

```bash
az keyvault create \
  --name <vault-name> \
  --resource-group <resource-group> \
  --location <azure-region>
```

Create a secret:

```bash
az keyvault secret set \
  --vault-name <vault-name> \
  --name database-password \
  --value "<secret-value>"
```

Retrieve a secret:

```bash
az keyvault secret show \
  --vault-name <vault-name> \
  --name database-password
```

Inspect secret metadata:

```bash
az keyvault secret list \
  --vault-name <vault-name>
```

# 🗁 Azure Key Vault Secret Versioning

Azure Key Vault maintains versions when a secret is updated.

Set a new value:

```bash
az keyvault secret set \
  --vault-name <vault-name> \
  --name database-password \
  --value "<new-secret-value>"
```

Retrieve a specific version:

```bash
az keyvault secret show \
  --vault-name <vault-name> \
  --name database-password \
  --version <secret-version>
```

Versioning supports controlled updates and rollback planning.

# 🗁 Azure Managed Identity

Managed identities allow supported Azure workloads to authenticate to services without storing application credentials.

Common examples include:

* Virtual machines.
* App Service.
* Azure Functions.
* Azure Container Apps.
* Other supported Azure workloads.

A workload with an authorized managed identity can retrieve a Key Vault secret.

Example:

```bash
az webapp identity assign \
  --name <app-name> \
  --resource-group <resource-group>
```

Grant the identity the required Key Vault secret access through the configured authorization model.

Azure Key Vault supports Azure RBAC and access policies, depending on the vault configuration. Use the appropriate model consistently.

# 🗁 Google Cloud Secret Manager

Google Cloud Secret Manager provides centralized secret storage and lifecycle management.

Common use cases include:

* Database credentials.
* API keys.
* Application configuration secrets.
* Signing credentials.
* Service integration tokens.

Features include:

* Secret versioning.
* IAM access control.
* Encryption at rest.
* Audit logging integration.
* Replication configuration.
* Integration with Google Cloud workloads.

# 🗁 Create a Google Cloud Secret

Create a secret:

```bash
gcloud secrets create database-password \
  --replication-policy="automatic"
```

Add a secret version:

```bash
printf '%s' '<secret-value>' | \
gcloud secrets versions add database-password \
  --data-file=-
```

Access a secret version:

```bash
gcloud secrets versions access latest \
  --secret=database-password
```

Describe a secret:

```bash
gcloud secrets describe database-password
```

List secrets:

```bash
gcloud secrets list
```

# 🗁 Google Cloud Secret Versioning

Google Cloud Secret Manager stores secret payloads in versions.

Common version states include:

* Enabled.
* Disabled.
* Destroyed.

A new version can be added without replacing the entire secret resource.

Disable a version:

```bash
gcloud secrets versions disable <version-id> \
  --secret=database-password
```

Destroy a version:

```bash
gcloud secrets versions destroy <version-id> \
  --secret=database-password
```

Destruction can be irreversible according to the service's lifecycle and recovery configuration. Verify retention and recovery requirements before destroying versions.

# 🗁 Cloud Secret Manager Comparison

| Capability | AWS Secrets Manager | Azure Key Vault | Google Cloud Secret Manager |
|---|---|---|---|
| Secret storage | Yes | Yes | Yes |
| Versioning | Yes | Yes | Yes |
| Identity integration | IAM | Microsoft Entra ID | IAM |
| Audit integration | CloudTrail | Azure monitoring and diagnostic logging | Cloud Audit Logs |
| Key management | AWS KMS integration | Key Vault keys | Cloud KMS integration |
| Rotation | Supported workflows for selected integrations | Application or integration-dependent | Application or integration-dependent |
| Workload access | IAM roles and temporary credentials | Managed identities | Service accounts and workload identity |

Provider features and service behavior can change. Select the implementation based on current service documentation and the organization's requirements.

# 🗁 Secret Access Auditing

Secrets access should be monitored and reviewed.

Important events include:

* Secret creation.
* Secret retrieval.
* Secret updates.
* Version creation.
* Rotation attempts.
* Access denied events.
* Secret deletion.
* Permission changes.
* Identity changes.

Audit records should identify the principal, operation, resource, timestamp, and result where supported.

Do not record secret values in audit logs.

# 🗁 Secret Exposure Detection

Secret exposure can occur through several channels:

* Source repositories.
* CI/CD logs.
* Application logs.
* Container images.
* Configuration backups.
* Developer workstations.
* Error reports.
* Public storage.
* Monitoring dashboards.

Detection strategies include:

* Automated repository scanning.
* Runtime secret scanning.
* Cloud audit monitoring.
* Credential usage anomaly detection.
* Public exposure detection.
* Access reviews.
* Incident response procedures.

When a secret is suspected to be compromised, revoke or rotate it at the issuing system and investigate its use.

# 🗁 Handling Secrets in Application Code

Applications should retrieve secrets through secure interfaces.

Example using Python and AWS Secrets Manager:

```python
import json
import boto3

client = boto3.client("secretsmanager")

response = client.get_secret_value(
    SecretId="production/database"
)

credentials = json.loads(response["SecretString"])

username = credentials["username"]
password = credentials["password"]
```

The application should authenticate using an IAM role or another approved identity mechanism.

Avoid printing the retrieved values.

Example using Python and Google Cloud Secret Manager:

```python
from google.cloud import secretmanager

client = secretmanager.SecretManagerServiceClient()

name = (
    "projects/<project-id>/secrets/"
    "database-password/versions/latest"
)

response = client.access_secret_version(
    request={"name": name}
)

password = response.payload.data.decode("UTF-8")
```

The application should use an authorized workload identity rather than embedding a service account key in its source code.

# 🗁 Secret Handling in Node.js

Example using the AWS SDK for JavaScript:

```javascript
import {
    SecretsManagerClient,
    GetSecretValueCommand
} from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({
    region: process.env.AWS_REGION
});

const response = await client.send(
    new GetSecretValueCommand({
        SecretId: "production/database"
    })
);

const credentials = JSON.parse(response.SecretString);

const username = credentials.username;
const password = credentials.password;
```

Use the application's workload identity for AWS authentication.

Do not expose the retrieved values through logs, API responses, or error messages.

# 🗁 Secret Management in Serverless Applications

Serverless functions often need access to credentials for databases, APIs, and other cloud services.

Recommended practices:

* Use the function's execution identity.
* Grant access only to required secrets.
* Retrieve secrets through supported integrations.
* Cache values with a defined lifetime.
* Handle secret rotation.
* Avoid embedding credentials in deployment packages.
* Monitor secret access.
* Keep production and development secrets separate.

Function environments should not receive broad access to every secret in an account or project.

# 🗁 Secrets in Infrastructure as Code

Infrastructure as Code tools can accidentally expose secrets through:

* Configuration files.
* State files.
* Plan output.
* Logs.
* Generated templates.
* Deployment artifacts.

For Terraform, mark sensitive variables:

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

The `sensitive` setting helps suppress some display of values, but it does not automatically prevent the value from being stored in Terraform state.

Protect state files using:

* Encrypted remote storage.
* Strict access policies.
* Secure state locking.
* Restricted CI/CD access.
* Appropriate backup retention.

Prefer retrieving secrets from a secret manager or using short-lived workload credentials when supported by the deployment design.

# 🗁 Incident Response for Exposed Secrets

A secret exposure incident should be handled quickly and systematically.

Recommended response:

1. Identify the exposed credential.
2. Determine the affected systems and identities.
3. Revoke or rotate the credential.
4. Review access and usage logs.
5. Identify unauthorized activity.
6. Remove exposed copies where practical.
7. Update dependent applications.
8. Verify normal operation.
9. Document the incident.
10. Improve preventive controls.

```mermaid id="a7f5pk"
flowchart TD
    Detect[Detect Secret Exposure]
    Identify[Identify Affected Credential]
    Revoke[Revoke or Rotate Credential]
    Investigate[Investigate Usage]
    Contain[Contain Unauthorized Access]
    Update[Update Dependent Applications]
    Verify[Verify Recovery]
    Improve[Improve Controls]

    Detect --> Identify
    Identify --> Revoke
    Revoke --> Investigate
    Investigate --> Contain
    Contain --> Update
    Update --> Verify
    Verify --> Improve
```

The priority is to invalidate the exposed credential and prevent further unauthorized access.

# 🗁 Common Secrets Management Mistakes

**Hardcoding credentials**

Credentials are committed directly to source code or configuration files.

**Using one credential everywhere**

A single leaked credential can affect multiple environments and applications.

**Granting broad access**

Applications receive access to secrets they do not need.

**Logging secret values**

Passwords and tokens appear in application logs or debugging output.

**Ignoring rotation**

Long-lived credentials remain active without a defined lifecycle.

**Assuming deletion means revocation**

Removing a secret from storage does not necessarily invalidate the credential at its issuing service.

**Using base64 as encryption**

Base64 is an encoding mechanism, not a confidentiality control.

**Storing secrets in container images**

Credentials can remain in image layers and registries.

**Exposing CI/CD secrets**

Untrusted pipeline code may access credentials with excessive permissions.

**Failing to protect backups**

Secret manager exports, application configuration backups, and infrastructure state files may contain sensitive values.

# 🗁 Troubleshooting Secrets Management

| Problem | Possible Cause | Investigation |
|---|---|---|
| Application cannot retrieve secret | Missing permission | Review identity and access policy |
| Secret manager returns access denied | Incorrect workload identity | Inspect authentication and IAM |
| Application uses old password | Cached secret value | Review cache lifetime and refresh behavior |
| Database authentication fails after rotation | Application still uses old credentials | Refresh connections and verify rotation sequence |
| Secret version unavailable | Disabled or destroyed version | Inspect secret version state |
| CI/CD deployment fails | Missing pipeline permission | Review pipeline identity and environment access |
| Kubernetes Pod cannot access secret | Incorrect namespace, reference, or RBAC | Inspect Pod configuration and Secret resource |
| Cloud secret retrieval fails | Network or endpoint issue | Inspect DNS, routing, firewall, and service endpoint |
| Secret appears in logs | Unsafe logging or debugging | Review logging and redaction controls |

# 🗁 Practical Lab: AWS Secrets Manager

**Objective**

Create, retrieve, and inspect a cloud secret.

**Tasks**

1. Create an AWS Secrets Manager secret.
2. Store test database credentials.
3. Create or select a test IAM role.
4. Grant access to the specific secret.
5. Retrieve the secret through AWS CLI.
6. Retrieve the secret through an SDK.
7. Inspect secret version metadata.
8. Review CloudTrail events.
9. Test access using an identity without permission.

**Expected Result**

The authorized identity should retrieve the secret. The unauthorized identity should receive an access-denied response.

# 🗁 Practical Lab: Azure Key Vault

**Objective**

Store and retrieve an application secret.

**Tasks**

1. Create a test Key Vault.
2. Create a secret.
3. Configure an approved managed identity.
4. Grant the identity the necessary secret permission.
5. Retrieve the secret using Azure CLI.
6. Create a new secret version.
7. Inspect secret metadata.
8. Review diagnostic and audit records.

**Expected Result**

The authorized workload should retrieve the secret without embedding a Key Vault credential in the application.

# 🗁 Practical Lab: Google Cloud Secret Manager

**Objective**

Create and manage a versioned secret.

**Tasks**

1. Create a Google Cloud secret.
2. Add a test secret version.
3. Configure workload identity permissions.
4. Retrieve the secret version.
5. Add a new version.
6. Disable the previous version.
7. Inspect secret access logs.
8. Test access using an unauthorized identity.

**Expected Result**

The application should retrieve an enabled secret version when authorized and fail when permissions or version state prevent access.

# 🗁 Practical Lab: Remove Hardcoded Secrets

**Objective**

Improve a sample application's secret handling.

**Tasks**

1. Create a test application containing a hardcoded database password.
2. Identify the hardcoded credential.
3. Remove the credential from application source code.
4. Store the credential in a cloud secret manager.
5. Configure workload identity.
6. Retrieve the credential at runtime.
7. Ensure application logs do not expose the value.
8. Run a repository secret scan.
9. Document the rotation and revocation process.

**Expected Result**

The application should access the database using a securely retrieved credential without storing the production password in source code.

# 🗁 Cloud Secrets Management Checklist

* [ ] Secrets are stored in an approved secret management system.
* [ ] Production and development credentials are separated.
* [ ] Applications use workload identities where possible.
* [ ] Access policies follow least privilege.
* [ ] Secret values are not hardcoded.
* [ ] Repository secret scanning is enabled.
* [ ] CI/CD secrets are protected.
* [ ] Container images contain no production credentials.
* [ ] Kubernetes secrets are protected appropriately.
* [ ] Secret rotation requirements are documented.
* [ ] Expiration and revocation procedures exist.
* [ ] Secret versions are managed securely.
* [ ] Application secret caching has a defined policy.
* [ ] Secret access is audited.
* [ ] Secret values are excluded from logs.
* [ ] Exposed credentials can be revoked quickly.
* [ ] Backup and recovery procedures account for secret dependencies.

# 🗁 Best Practices

* Use a dedicated cloud secret manager.
* Prefer workload identities over static cloud credentials.
* Apply least privilege to every secret consumer.
* Separate secrets by application and environment.
* Rotate credentials according to risk and policy.
* Use dynamic credentials where supported.
* Avoid hardcoding secrets in source code.
* Protect CI/CD pipeline credentials.
* Prevent secrets from entering container images.
* Secure Kubernetes Secret access and encryption.
* Avoid logging secret values.
* Monitor secret retrieval and administrative operations.
* Revoke exposed credentials immediately.
* Test secret rotation before production rollout.
* Document secret ownership and lifecycle responsibilities.
* Protect infrastructure state and deployment artifacts.
* Review secret permissions periodically.

# 🗁 Knowledge Check

**What is cloud secrets management?**

The secure lifecycle management of sensitive credentials and values used by applications and infrastructure.

**What is a secret?**

Confidential information such as a password, API key, token, or private key that can grant access or perform sensitive operations.

**Why should secrets not be hardcoded?**

Hardcoded secrets can leak through source repositories, build artifacts, logs, and deployment systems.

**What is a workload identity?**

An identity assigned to an application or workload that allows it to authenticate without embedding long-lived credentials.

**What is a dynamic secret?**

A credential generated on demand and usually associated with a limited lifetime.

**What is secret rotation?**

The process of replacing an existing credential with a new credential.

**Does deleting a secret from a manager revoke the original credential?**

Not necessarily. The credential must also be invalidated at the system that issued it.

**What is the difference between AWS Secrets Manager and Parameter Store?**

Secrets Manager focuses on secret lifecycle management and supported rotation workflows, while Parameter Store provides configuration and parameter storage, including encrypted SecureString values.

**What is Azure Key Vault?**

A managed service for storing secrets, managing cryptographic keys, and managing certificates.

**What is Google Cloud Secret Manager?**

A managed service for storing, versioning, accessing, and managing application secrets.

**Is Kubernetes base64 encoding encryption?**

No. Base64 is encoding, not encryption. Kubernetes Secret protection requires appropriate encryption at rest and access control.

**Why is secret access auditing important?**

It helps identify unauthorized access, investigate incidents, and demonstrate compliance with security requirements.

# 🗁 Summary

Cloud secrets management protects credentials and sensitive configuration used by applications, workloads, and infrastructure.

Its major components include:

* Centralized secret storage.
* Workload identity and access control.
* Static and dynamic credentials.
* Secret rotation and versioning.
* CI/CD and container secret handling.
* Kubernetes secret integrations.
* AWS Secrets Manager and Parameter Store.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Secret auditing and incident response.

A secure implementation combines centralized storage, identity-based access, controlled rotation, auditing, and careful application integration.

The central principle is to keep credentials out of source code and unmanaged configuration while ensuring that only authorized workloads can retrieve and use the secrets they need.

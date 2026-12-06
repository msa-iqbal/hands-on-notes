# Secrets in CI/CD

Secrets management in CI/CD pipelines is the process of securely storing, accessing, and using sensitive information during automated software development and deployment workflows.

CI/CD pipelines frequently require credentials to interact with external systems, such as:

* Source code repositories.
* Container registries.
* Cloud providers.
* Deployment servers.
* Databases.
* Package registries.
* Third-party APIs.

These credentials are called secrets.

A secret is any sensitive value that should not be publicly exposed or unnecessarily accessible.

# 🗁 Understanding Secrets

### 🖆 What Are Secrets?

Secrets are confidential values used to authenticate systems, authorize operations, or protect sensitive resources.

Common examples include:

| Secret Type | Example |
|---|---|
| API keys | Third-party service credentials |
| Access tokens | Git hosting or cloud access tokens |
| SSH private keys | Server authentication |
| Database credentials | Database username and password |
| Cloud credentials | AWS access keys |
| Certificates | TLS certificates and private keys |
| Signing keys | Software or artifact signing credentials |
| Webhook secrets | Request signature verification |

Example:

```env
DATABASE_URL=postgresql://app:password@localhost:5432/mydb
API_KEY=secret-api-key
DEPLOY_TOKEN=secret-deployment-token
```

These values should never be committed to a public repository.

### 🖆 Why Secrets Management Matters

Poor secrets management can result in:

* Unauthorized access.
* Data breaches.
* Cloud resource abuse.
* Production system compromise.
* Financial losses.
* Supply-chain attacks.
* Unauthorized software deployments.

A compromised deployment credential can provide attackers with direct access to production infrastructure.

### 🖆 Secrets Management Lifecycle

```mermaid
flowchart TD
    A["Create Secret"] --> B["Secure Storage"]
    B --> C["Authorize Access"]
    C --> D["Inject into CI/CD"]
    D --> E["Execute Pipeline"]
    E --> F["Prevent Exposure"]
    F --> G["Rotate or Revoke"]
    G --> H["Audit and Review"]
```

# 🗁 Secrets in CI/CD Pipelines

### 🖆 Where Secrets Are Used

Secrets may be required at different pipeline stages.

| Pipeline Stage | Secret Usage |
|---|---|
| Source | Repository access token |
| Build | Private package registry token |
| Test | Test database credentials |
| Package | Container registry credentials |
| Deploy | Cloud or server credentials |
| Release | Signing credentials |

Each stage should receive only the credentials it actually needs.

### 🖆 Environment Variables

Environment variables are a common way to provide secrets to pipeline processes.

Example:

```bash
export DATABASE_PASSWORD="$DATABASE_PASSWORD"
export API_TOKEN="$API_TOKEN"

npm run deploy
```

The values should come from a secure secret store or CI/CD platform rather than being hardcoded.

Environment variables are convenient, but they can still leak through process inspection, debugging output, crash reports, or poorly configured logging.

### 🖆 Secret Injection

A pipeline should retrieve secrets securely and expose them only to the process that requires them.

```mermaid
flowchart TD
    A["CI/CD Platform"] --> B["Secret Store"]
    B --> C["Authorized Pipeline Job"]
    C --> D["Temporary Environment"]
    D --> E["Deployment Process"]
    E --> F["Cleanup"]
```

Avoid passing secrets between unrelated jobs or persisting them in artifacts.

# 🗁 Secure Secret Storage

### 🖆 CI/CD Platform Secret Storage

Most CI/CD platforms provide encrypted secret storage.

Examples include:

* GitHub Actions Secrets.
* GitLab CI/CD Variables.
* Jenkins Credentials.
* Azure DevOps Variable Groups.
* CircleCI Contexts.

These systems allow administrators to store credentials outside the source code repository.

### 🖆 Dedicated Secrets Managers

Dedicated secrets management systems provide centralized credential storage, access control, auditing, and rotation capabilities.

Examples include:

* <Entity value="HashiCorp Vault" category="software" disambig="Secrets management and identity-based security platform"/>.
* <Entity value="AWS Secrets Manager" category="software" disambig="Amazon Web Services managed secrets service"/>.
* <Entity value="Azure Key Vault" category="software" disambig="Microsoft Azure cloud secrets and key management service"/>.
* <Entity value="Google Secret Manager" category="software" disambig="Google Cloud secrets management service"/>.

A dedicated secrets manager is useful when multiple applications and deployment pipelines need centralized credential management.

### 🖆 Secret Storage Comparison

| Storage Method | Typical Use |
|---|---|
| CI/CD encrypted secrets | Pipeline-specific credentials |
| Dedicated secrets manager | Centralized application and infrastructure secrets |
| Environment variables | Runtime secret injection |
| Encrypted configuration | Controlled configuration distribution |
| Hardware security module | High-value cryptographic key protection |

# 🗁 GitHub Actions Secrets

GitHub Actions supports encrypted secrets that can be used inside workflow jobs.

### 🖆 Types of GitHub Secrets

GitHub provides several secret scopes:

* Repository secrets.
* Environment secrets.
* Organization secrets.

Repository secrets belong to an individual repository.

Environment secrets can be associated with deployment environments and protection rules.

Organization secrets can be shared with selected repositories.

### 🖆 Creating Repository Secrets

1. Open the GitHub repository.
2. Navigate to **Settings**.
3. Open **Secrets and variables**.
4. Select **Actions**.
5. Select **New repository secret**.
6. Enter the secret name.
7. Enter the secret value.
8. Save the secret.

Example secret names:

```text
DOCKER_USERNAME
DOCKER_PASSWORD
DEPLOY_SSH_KEY
DATABASE_URL
```

### 🖆 Accessing Secrets in a Workflow

Use the `secrets` context.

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
          ./deploy.sh
```

The secret is provided to the deployment step through an environment variable.

Avoid placing secret values directly in command-line arguments or workflow files.

### 🖆 Passing Secrets to Docker Login

Example:

```yaml
name: Docker Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Image
        run: docker build -t myapp:latest .
```

The Docker login action handles registry authentication without embedding credentials in the Dockerfile.

### 🖆 Using Environment Secrets

Environment secrets can protect production deployments.

```yaml
name: Production Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.PRODUCTION_DEPLOY_TOKEN }}
        run: ./deploy.sh
```

The `production` environment must exist in the repository settings.

Environment protection rules can require approvals or restrict deployment branches before a job receives access to environment secrets.

# 🗁 GitLab CI/CD Variables

GitLab supports CI/CD variables for storing credentials and configuration values.

### 🖆 Creating CI/CD Variables

1. Open the GitLab project.
2. Navigate to **Settings**.
3. Open **CI/CD**.
4. Expand **Variables**.
5. Select **Add variable**.
6. Enter the variable key.
7. Enter the value.
8. Configure protection and visibility settings.
9. Save the variable.

Example variable names:

```text
DEPLOY_TOKEN
DOCKER_PASSWORD
DATABASE_PASSWORD
```

### 🖆 Using Variables in `.gitlab-ci.yml`

```yaml
stages:
  - deploy

deploy:
  stage: deploy

  script:
    - ./deploy.sh

  variables:
    DEPLOY_ENV: production
```

A project-level secret variable such as `DEPLOY_TOKEN` can be accessed as an environment variable inside the job:

```bash
echo "Starting deployment"

./deploy.sh
```

The deployment script can read `DEPLOY_TOKEN` from its environment.

Do not print the variable value.

### 🖆 Protected Variables

Protected variables can be restricted to protected branches or tags.

This reduces the risk of exposing production credentials to untrusted branches.

Masked variables can help prevent accidental disclosure in job logs, but masking is not a substitute for avoiding secret output.

# 🗁 Jenkins Credentials

Jenkins provides a credentials system for storing sensitive values.

### 🖆 Supported Credential Types

Common credential types include:

* Username and password.
* Secret text.
* SSH username and private key.
* Certificates.
* Secret files.

### 🖆 Creating Jenkins Credentials

1. Open the Jenkins dashboard.
2. Navigate to **Manage Jenkins**.
3. Open **Credentials**.
4. Select an appropriate credentials store and domain.
5. Select **Add Credentials**.
6. Choose the credential type.
7. Enter the secret information.
8. Assign a credential ID.
9. Save.

Example credential ID:

```text
production-deploy-token
```

### 🖆 Using Credentials in a Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Deploy') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'production-deploy-token',
                        variable: 'DEPLOY_TOKEN'
                    )
                ]) {
                    sh './deploy.sh'
                }
            }
        }
    }
}
```

The `withCredentials` block makes the credential available only within its scope.

Jenkins masking can reduce accidental log exposure, but scripts must still avoid printing or otherwise leaking credentials.

# 🗁 Cloud Credentials in CI/CD

Deployment pipelines frequently need permission to access cloud infrastructure.

Static cloud access keys can create significant security risks when stored or distributed improperly.

### 🖆 Static Credentials

A traditional approach uses long-lived credentials.

Example:

```env
AWS_ACCESS_KEY_ID=example-access-key
AWS_SECRET_ACCESS_KEY=example-secret-key
```

These values should be stored in an appropriate secret manager if static credentials are unavoidable.

They should never be committed to source control.

### 🖆 Short-Lived Credentials

Short-lived credentials are issued temporarily and expire automatically.

Advantages include:

* Reduced credential exposure time.
* Less dependence on long-lived secrets.
* Easier credential lifecycle management.
* Better integration with identity-based access control.

### 🖆 OpenID Connect (OIDC)

OIDC allows a CI/CD platform to authenticate with a cloud provider using an identity token.

Instead of storing permanent cloud credentials, the pipeline requests temporary credentials through a trusted identity relationship.

```mermaid
sequenceDiagram
    participant CI as CI/CD Platform
    participant ID as Identity Provider
    participant Cloud as Cloud Provider

    CI->>ID: Request OIDC Identity Token
    ID-->>CI: Signed Identity Token
    CI->>Cloud: Exchange Token
    Cloud->>Cloud: Validate Trust Policy
    Cloud-->>CI: Temporary Credentials
    CI->>Cloud: Deploy Resources
```

The cloud provider validates the token's identity claims and trust policy before issuing temporary credentials.

### 🖆 GitHub Actions with AWS OIDC

Example:

```yaml
name: Deploy to AWS

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubDeploymentRole
          aws-region: ap-south-1

      - name: Deploy
        run: |
          aws sts get-caller-identity
          ./deploy.sh
```

The workflow requires an appropriately configured IAM role and OIDC trust relationship.

The role should restrict access to the expected repository, branch, environment, and other relevant identity claims.

The account number and role ARN above are illustrative values.

# 🗁 Secret Exposure Risks

### 🖆 Hardcoded Secrets

Bad practice:

```javascript
const API_KEY = "my-secret-api-key";
```

Secrets committed to Git may remain accessible in repository history even after the latest file is corrected.

Removing the secret from the current file does not invalidate the exposed credential.

Rotate or revoke compromised credentials immediately.

### 🖆 Logging Secrets

Bad practice:

```bash
echo "$DATABASE_PASSWORD"
```

Logs may be retained, indexed, downloaded, or shared with other users.

Never print secrets to pipeline output.

### 🖆 Exposing Secrets in Artifacts

Avoid placing credentials in:

* Build artifacts.
* Container image layers.
* Debug archives.
* Test reports.
* Deployment packages.
* Generated configuration files.

Artifacts should be inspected before publishing or distributing them.

### 🖆 Pull Request Risks

Untrusted pull request code can attempt to access credentials available to a workflow.

Use restricted permissions and avoid exposing sensitive secrets to workflows that execute untrusted code.

For GitHub Actions, carefully review the security implications of `pull_request_target`, especially when checking out or executing code from an untrusted pull request.

### 🖆 Excessive Secret Access

Giving every pipeline job access to every production credential increases the potential impact of compromise.

Use least-privilege access and scope credentials to specific jobs, environments, and deployment operations.

# 🗁 Secret Rotation and Revocation

Secrets should be rotated periodically and whenever compromise is suspected.

### 🖆 Secret Rotation Process

```mermaid
flowchart TD
    A["Generate New Credential"] --> B["Store Securely"]
    B --> C["Update Authorized Consumers"]
    C --> D["Validate New Credential"]
    D --> E["Revoke Old Credential"]
    E --> F["Audit Rotation"]
```

A safe rotation process avoids unnecessary application downtime.

### 🖆 Rotation Best Practices

* Maintain an inventory of secrets.
* Assign owners to credentials.
* Use automated rotation where supported.
* Prefer short-lived credentials.
* Avoid sharing credentials between unrelated services.
* Revoke unused credentials.
* Record rotation events.
* Test the application after rotation.

### 🖆 Emergency Revocation

If a credential is exposed:

1. Identify the compromised credential.
2. Revoke or disable it immediately.
3. Generate a replacement credential.
4. Update authorized systems.
5. Validate application functionality.
6. Review access logs.
7. Investigate the exposure source.
8. Remove the secret from affected systems and history where appropriate.

Revocation is more important than merely deleting the visible secret from a file.

# 🗁 Secrets Management Best Practices

### 🖆 Apply Least Privilege

Give each pipeline job only the permissions it requires.

### 🖆 Prefer Short-Lived Credentials

Use OIDC, workload identity, or temporary credentials where supported.

### 🖆 Separate Environments

Maintain separate credentials for development, staging, and production.

### 🖆 Restrict Production Access

Use protected branches, environment approvals, and restricted deployment permissions.

### 🖆 Avoid Secret Exposure

Never commit, print, or unnecessarily copy secrets.

### 🖆 Audit Secret Usage

Review which workflows, applications, and users can access each credential.

### 🖆 Rotate Credentials

Establish a rotation policy based on credential sensitivity and operational requirements.

### 🖆 Scan Repositories

Use secret scanning tools to identify accidentally committed credentials.

Examples include:

* GitHub Secret Scanning.
* Gitleaks.
* TruffleHog.

Scanning helps detect exposures, but it does not replace credential revocation and rotation.

# 🗁 Practical Exercises

### 🖆 Exercise: GitHub Actions Secrets

1. Create a GitHub repository.
2. Add a repository secret.
3. Create a GitHub Actions workflow.
4. Access the secret through the `secrets` context.
5. Pass it to a deployment script.
6. Verify that the workflow does not expose the value.

### 🖆 Exercise: Environment Protection

1. Create a GitHub environment named `production`.
2. Add a production-specific secret.
3. Configure deployment protection rules.
4. Create a deployment workflow.
5. Restrict deployment to the intended branch.
6. Verify that production credentials are available only to the protected deployment job.

### 🖆 Exercise: Secret Scanning

1. Create a test repository.
2. Install Gitleaks.
3. Add a dummy credential to a test file.
4. Run a secret scan.
5. Inspect the findings.
6. Remove the test credential.
7. Revoke any real credential if one was accidentally exposed.

### 🖆 Exercise: OIDC Authentication

1. Configure an identity provider in a cloud account.
2. Create a restricted deployment role.
3. Configure the repository's OIDC trust relationship.
4. Add the required workflow permissions.
5. Request temporary cloud credentials.
6. Verify the identity.
7. Deploy a test resource.
8. Confirm that no permanent cloud access keys are stored in the repository.

### 🖆 Exercise: Secret Rotation

1. Create a test API credential.
2. Store it in a CI/CD secret manager.
3. Configure an application to use it.
4. Generate a replacement credential.
5. Update the stored secret.
6. Validate application functionality.
7. Revoke the old credential.

# 🗁 Key Takeaways

* Secrets are sensitive credentials used by applications and CI/CD pipelines.
* Never hardcode secrets in source code or workflow files.
* Use encrypted CI/CD secret storage or dedicated secrets managers.
* Expose secrets only to the jobs and processes that need them.
* GitHub Actions, GitLab, and Jenkins provide integrated secret management capabilities.
* Prefer OIDC and short-lived credentials over long-lived cloud access keys.
* Protect production credentials with least privilege and environment restrictions.
* Avoid leaking secrets through logs, artifacts, container images, and untrusted workflows.
* Rotate and revoke credentials when necessary.
* Secret scanning helps identify accidental exposures, but exposed credentials must still be invalidated.

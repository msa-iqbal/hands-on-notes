# GitHub Actions Secrets

GitHub Actions Secrets provide a secure mechanism for storing sensitive information used by automated workflows.

CI/CD pipelines frequently require credentials to interact with external systems, including:

* Cloud providers.
* Container registries.
* Deployment servers.
* Package registries.
* Databases.
* External APIs.
* Private repositories.
* Third-party services.

Storing these credentials directly inside workflow files creates security risks. GitHub Secrets allow sensitive values to be stored separately and accessed by authorized workflows when needed.

# 🗁 Secrets Fundamentals

### 🖆 What Is a Secret?

A secret is a sensitive value stored securely in GitHub and made available to workflows through the `secrets` context.

Examples include:

```text
DATABASE_PASSWORD
API_TOKEN
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
DOCKER_PASSWORD
DEPLOYMENT_SSH_KEY
```

A workflow can reference a secret using:

```yaml
${{ secrets.SECRET_NAME }}
```

Example:

```yaml
steps:
  - name: Deploy Application
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      ./deploy.sh
```

The secret is supplied through an environment variable instead of being hardcoded into the workflow.

### 🖆 Why Use Secrets?

Secrets help protect sensitive credentials by:

* Separating credentials from source code.
* Restricting access through repository and environment settings.
* Masking recognized secret values in workflow logs.
* Supporting centralized credential management.
* Enabling credential rotation.
* Reducing accidental exposure in configuration files.

Secret masking is a protective mechanism, not a guarantee that every transformed or indirectly exposed value will be hidden.

### 🖆 Secrets vs Environment Variables

Secrets and environment variables serve different purposes.

| Feature | Secrets | Environment Variables |
|---|---|---|
| Purpose | Sensitive information | Configuration values |
| Storage | GitHub encrypted secret storage | Workflow or runtime configuration |
| Examples | Passwords, tokens, private keys | Port, environment name, build mode |
| Access | Through `secrets` context | Through `env` or process environment |
| Security | Designed for sensitive values | Depends on how values are managed |

An environment variable is not automatically a secret. A sensitive value should be stored as a secret before being passed into an environment variable.

# 🗁 Types of GitHub Secrets

GitHub supports three primary secret scopes.

### 🖆 Repository Secrets

Repository secrets belong to an individual repository.

They are suitable for credentials used by workflows in that repository.

Examples:

```text
NPM_TOKEN
DOCKER_PASSWORD
API_TOKEN
DEPLOYMENT_KEY
```

To configure repository secrets:

1. Open the repository.
2. Navigate to Settings.
3. Select Secrets and variables.
4. Open Actions.
5. Select New repository secret.
6. Enter the secret name.
7. Enter its value.
8. Save the secret.

Repository secrets are available to eligible workflows in that repository, subject to the applicable access restrictions.

### 🖆 Environment Secrets

Environment secrets are associated with a GitHub environment.

They are useful for managing credentials separately for:

* Development.
* Staging.
* Production.

Example environment structure:

```text
GitHub Repository
│
├── Development
│   └── DEV_API_TOKEN
│
├── Staging
│   └── STAGING_API_TOKEN
│
└── Production
    └── PROD_API_TOKEN
```

To configure environment secrets:

1. Open repository Settings.
2. Select Environments.
3. Create or select an environment.
4. Open its configuration.
5. Add environment secrets.
6. Configure protection rules if required.

A job must reference the environment before its environment secrets become available.

Example:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy Application
        env:
          API_TOKEN: ${{ secrets.PROD_API_TOKEN }}
        run: ./deploy.sh
```

Environment protection rules can require approvals or restrict deployments to selected branches and tags, depending on the repository's configuration and plan.

### 🖆 Organization Secrets

Organization secrets belong to a GitHub organization.

They can be shared with selected repositories according to their configured access policy.

They are useful when multiple repositories need access to common credentials.

Example:

```text
Organization
│
├── Repository A
├── Repository B
├── Repository C
│
└── Organization Secrets
    ├── SHARED_API_TOKEN
    └── SHARED_PACKAGE_TOKEN
```

Organization owners can control which repositories are permitted to access each secret.

### 🖆 Secret Scope Comparison

| Scope | Availability | Typical Use |
|---|---|---|
| Repository | Individual repository | Repository-specific credentials |
| Environment | Jobs referencing the environment | Deployment credentials |
| Organization | Authorized repositories | Shared credentials |

When the same secret name exists at multiple scopes, the more specific scope takes precedence for the corresponding workflow context.

# 🗁 Creating and Managing Secrets

### 🖆 Creating a Repository Secret

Navigate to:

```text
Repository
  → Settings
  → Secrets and variables
  → Actions
  → New repository secret
```

Example:

```text
Name: API_TOKEN
Secret: your-sensitive-token
```

The value should be entered directly into GitHub's secret configuration interface.

Do not commit the actual credential to the repository.

### 🖆 Naming Conventions

Use clear and consistent names.

Recommended examples:

```text
DATABASE_URL
DATABASE_PASSWORD
JWT_SECRET
API_TOKEN
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
DOCKER_USERNAME
DOCKER_PASSWORD
SSH_PRIVATE_KEY
```

For environment-specific credentials:

```text
DEV_API_TOKEN
STAGING_API_TOKEN
PROD_API_TOKEN
```

Use uppercase letters and underscores for readability.

### 🖆 Updating Secrets

GitHub allows an existing secret to be updated.

A typical update process:

1. Open the secret configuration.
2. Select the secret to update.
3. Enter its new value.
4. Save the updated secret.

The existing secret value cannot simply be retrieved through the normal settings interface.

Maintain the authoritative credential in an appropriate secure credential-management system.

### 🖆 Deleting Secrets

A secret that is no longer needed should be removed.

Before deletion:

* Identify workflows using it.
* Update dependent deployment processes.
* Revoke or rotate the underlying credential.
* Verify that no remaining automation depends on it.

Deleting a GitHub secret does not automatically revoke the credential at its external provider.

# 🗁 Accessing Secrets in Workflows

### 🖆 secrets Context

GitHub provides the `secrets` context for accessing configured secrets.

Syntax:

```yaml
${{ secrets.SECRET_NAME }}
```

Example:

```yaml
steps:
  - name: Use API Token
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      ./scripts/call-api.sh
```

The expression retrieves the configured secret value when the workflow is evaluated.

### 🖆 Using Secrets with Environment Variables

Passing a secret through an environment variable is a common pattern.

```yaml
steps:
  - name: Authenticate Application
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      ./scripts/authenticate.sh
```

The application can access the value through its process environment.

For example, in Node.js:

```javascript
const token = process.env.API_TOKEN;

if (!token) {
  throw new Error("API_TOKEN is missing");
}

console.log("Authentication configuration loaded");
```

Avoid printing the token itself.

### 🖆 Using Secrets with Action Inputs

Some actions accept credentials through their input parameters.

```yaml
steps:
  - name: Login to Container Registry
    uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKER_USERNAME }}
      password: ${{ secrets.DOCKER_PASSWORD }}
```

Always inspect the action documentation to understand how credentials are handled.

### 🖆 Using Secrets in Multiple Steps

Secrets can be supplied separately to multiple steps.

```yaml
steps:
  - name: Authenticate
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: ./scripts/authenticate.sh

  - name: Deploy
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: ./scripts/deploy.sh
```

Avoid exposing a secret to steps that do not need it.

### 🖆 Job-Level Secrets

A secret can be exposed to all steps in a job through job-level environment variables.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}

    steps:
      - name: Authenticate
        run: ./scripts/authenticate.sh

      - name: Deploy
        run: ./scripts/deploy.sh
```

This is convenient but increases the number of steps that can access the credential.

Prefer step-level exposure when practical.

# 🗁 Secret Masking and Log Protection

### 🖆 Automatic Secret Masking

GitHub attempts to redact configured secret values from workflow logs.

For example:

```yaml
steps:
  - name: Display Token
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      echo "$API_TOKEN"
```

If the value matches a registered secret, GitHub normally masks it in the logs.

The output may resemble:

```text
***
```

However, automatic masking has limitations.

### 🖆 Masking Limitations

Masking is not a substitute for secure handling.

Potential exposure scenarios include:

* Base64-encoded secrets.
* Reversed or transformed values.
* Partial secret values.
* Derived credentials.
* Secrets written to files or artifacts.
* Secrets transmitted to external systems.
* Debugging output that reveals sensitive data.

Never intentionally print secrets, even when masking is enabled.

### 🖆 Adding Custom Masked Values

The workflow command `add-mask` can register additional sensitive values for log masking.

Example:

```yaml
steps:
  - name: Register Sensitive Value
    env:
      GENERATED_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      echo "::add-mask::$GENERATED_TOKEN"
```

This can be useful for generated credentials that are not already registered as GitHub secrets.

Masking does not prevent a process from transmitting or storing the value elsewhere.

### 🖆 Avoid Secret Leakage

Do not use:

```yaml
steps:
  - name: Debug Credentials
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      echo "$API_TOKEN"
      env
      printenv
```

Commands that display all environment variables can accidentally expose sensitive information.

Prefer targeted diagnostics that exclude credentials.

# 🗁 Secret Security Restrictions

### 🖆 Pull Requests from Forks

Workflows triggered by pull requests from forks generally do not receive repository secrets.

This restriction helps protect credentials from untrusted contributor code.

Example:

```yaml
on:
  pull_request:
```

Do not design a workflow that depends on repository secrets being available to untrusted fork pull requests.

### 🖆 Dependabot Events

Workflows triggered by Dependabot events have restricted access to ordinary repository secrets.

Dependabot-specific secrets can be configured separately where supported.

Review GitHub's event and secret-access documentation before designing automation around Dependabot.

### 🖆 GITHUB_TOKEN

GitHub provides a special automatically generated token called `GITHUB_TOKEN`.

It allows workflows to interact with the current repository and selected GitHub resources.

Example:

```yaml
steps:
  - name: Display Token Availability
    env:
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: |
      if [ -n "$GH_TOKEN" ]; then
        echo "GitHub token is available"
      fi
```

The token's permissions are controlled through the workflow or job `permissions` configuration.

Example:

```yaml
permissions:
  contents: read
```

Grant only the permissions required by the workflow.

### 🖆 Avoid Excessive Token Permissions

Do not automatically grant broad repository access.

For example, avoid using:

```yaml
permissions: write-all
```

unless the workflow genuinely requires extensive write permissions.

Prefer explicit permission declarations:

```yaml
permissions:
  contents: read
  packages: write
```

### 🖆 Untrusted Workflow Data

Never treat contributor-controlled data as trusted merely because it appears inside a GitHub Actions expression.

Examples of untrusted values include:

* Pull request titles.
* Branch names.
* Commit messages.
* Issue comments.
* User-submitted workflow inputs.

Avoid direct interpolation into shell scripts.

Unsafe:

```yaml
- name: Process Pull Request
  run: |
    echo "${{ github.event.pull_request.title }}"
```

Safer:

```yaml
- name: Process Pull Request
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    printf '%s\n' "$PR_TITLE"
```

Passing the value through an environment variable reduces shell-code injection risk, but the value should still be validated before use in other commands.

# 🗁 Environment-Specific Secrets

### 🖆 Development Secrets

Development environments may require credentials for test services.

Example:

```text
DEV_API_TOKEN
DEV_DATABASE_URL
DEV_DATABASE_PASSWORD
```

These credentials should be isolated from production credentials.

### 🖆 Staging Secrets

Staging credentials should provide access to pre-production infrastructure.

Example:

```text
STAGING_API_TOKEN
STAGING_DATABASE_URL
STAGING_DEPLOY_KEY
```

Staging should resemble production while maintaining separate credentials and resources.

### 🖆 Production Secrets

Production secrets grant access to live infrastructure.

Example:

```text
PROD_API_TOKEN
PROD_DATABASE_PASSWORD
PROD_DEPLOY_KEY
```

Protect production environments with appropriate deployment restrictions and approval requirements.

### 🖆 Using GitHub Environments

```yaml
name: Environment Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy-staging:
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Staging
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          ./scripts/deploy.sh staging

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Production
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: |
          ./scripts/deploy.sh production
```

The two environments can define different secrets using the same name.

The appropriate environment secret is made available to its associated job.

# 🗁 External Secret Management

### 🖆 Why Use External Secret Managers?

GitHub Secrets work well for many CI/CD credentials.

However, larger infrastructure environments may require centralized secret management.

External secret managers provide capabilities such as:

* Centralized credential storage.
* Dynamic secret generation.
* Automatic expiration.
* Access auditing.
* Credential rotation.
* Fine-grained access policies.
* Integration with cloud identity systems.

### 🖆 HashiCorp Vault

HashiCorp Vault provides centralized secret storage and access management.

It can be integrated with GitHub Actions to retrieve credentials during workflow execution.

Typical architecture:

```mermaid
flowchart TD
    A["GitHub Actions Workflow"] --> B["Authenticate to Vault"]
    B --> C["Vault Identity Verification"]
    C --> D["Access Policy Evaluation"]
    D --> E["Retrieve Secret"]
    E --> F["Deploy Application"]
```

Vault authentication should use an appropriate short-lived identity mechanism rather than long-lived credentials wherever possible.

### 🖆 Cloud Secret Managers

Cloud providers offer managed secret storage services.

Examples include:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.

These services can provide centralized access policies, auditing, and secret rotation.

# 🗁 OpenID Connect (OIDC)

### 🖆 What Is OIDC?

OpenID Connect allows GitHub Actions workflows to authenticate with supported external identity providers using short-lived credentials.

Instead of storing a long-lived cloud access key as a GitHub secret, a workflow requests an OIDC identity token and exchanges it for temporary credentials.

This reduces the need to maintain static cloud credentials.

### 🖆 OIDC Authentication Flow

```mermaid
sequenceDiagram
    participant W as GitHub Workflow
    participant G as GitHub OIDC Provider
    participant C as Cloud Identity Provider
    participant R as Cloud Resource

    W->>G: Request OIDC Token
    G-->>W: Signed Identity Token
    W->>C: Present Identity Token
    C->>C: Validate Identity and Trust Policy
    C-->>W: Temporary Credentials
    W->>R: Access Authorized Resource
    R-->>W: Operation Result
```

The external provider validates the token's identity claims and configured trust policy before issuing credentials.

### 🖆 OIDC Workflow Permissions

A workflow generally needs the `id-token: write` permission to request an OIDC token.

Example:

```yaml
permissions:
  contents: read
  id-token: write
```

This permission allows the workflow to request an OIDC identity token. It does not independently grant access to cloud resources.

### 🖆 AWS OIDC Example

```yaml
name: AWS Deployment

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Verify AWS Identity
        run: aws sts get-caller-identity
```

The AWS IAM role must trust the GitHub OIDC provider and restrict which repository, branch, tag, or environment can assume it.

The role ARN and region are configuration values rather than secrets.

### 🖆 OIDC vs Static Secrets

| Feature | Static Credentials | OIDC |
|---|---|---|
| Credential lifetime | Often long-lived | Short-lived |
| Storage | GitHub Secrets | External identity exchange |
| Rotation | Must be managed | Temporary credentials expire |
| Exposure risk | Persistent credential risk | Reduced long-lived credential exposure |
| Configuration | Relatively simple | Requires identity trust configuration |
| Best use | Services without suitable federation | Supported cloud identity providers |

OIDC is generally preferable when the target platform supports secure workload identity federation.

# 🗁 Secret Rotation

### 🖆 What Is Secret Rotation?

Secret rotation is the process of replacing existing credentials with new credentials.

It reduces the impact of compromised or outdated credentials.

Rotation should be planned for:

* API tokens.
* Database passwords.
* SSH keys.
* Cloud credentials.
* Deployment credentials.
* Signing keys.

### 🖆 Manual Secret Rotation

A typical process:

1. Generate a new credential.
2. Configure the new credential at the external service.
3. Update the corresponding GitHub secret.
4. Verify workflow execution.
5. Revoke the old credential.
6. Audit the rotation.

When supported, maintain an overlap period so existing workflows can continue during migration.

### 🖆 Automated Secret Rotation

External secret-management systems can automate credential rotation.

A common architecture:

```mermaid
flowchart TD
    A["Rotation Schedule"] --> B["Generate New Credential"]
    B --> C["Update External Service"]
    C --> D["Update Secret Store"]
    D --> E["Validate Workflow"]
    E --> F["Revoke Old Credential"]
    F --> G["Audit Rotation"]
```

Automated rotation reduces manual maintenance but requires reliable validation and rollback procedures.

# 🗁 Complete CI/CD Secrets Example

### 🖆 Docker Registry Authentication

```yaml
name: Docker Build and Push

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Login to Registry
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and Push Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: example/application:latest
```

This example assumes the credentials and registry configuration have been correctly established.

For GitHub Container Registry, consider using the workflow's `GITHUB_TOKEN` with appropriate package permissions instead of maintaining separate credentials when suitable.

### 🖆 Production Deployment with Environment Secrets

```yaml
name: Production Deployment

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Configure Deployment
        env:
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
          DEPLOY_USER: ${{ vars.DEPLOY_USER }}
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
        run: |
          install -m 700 -d "$HOME/.ssh"

          printf '%s\n' "$DEPLOY_KEY" > "$HOME/.ssh/deploy_key"

          chmod 600 "$HOME/.ssh/deploy_key"

          ssh \
            -i "$HOME/.ssh/deploy_key" \
            -o StrictHostKeyChecking=yes \
            "$DEPLOY_USER@$DEPLOY_HOST" \
            "echo Deployment connection successful"

      - name: Deploy Application
        run: |
          ./scripts/deploy.sh production
```

The SSH host must already have a trusted host key configured. The deployment key should be removed from the runner after use, and the deployment script must independently use the intended authentication configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Repository Secrets

1. Create a repository secret named `API_TOKEN`.
2. Reference it inside a workflow.
3. Pass it through a step-level environment variable.
4. Verify that the application can access it.
5. Confirm that workflow logs do not expose it.

### 🖆 Exercise: Environment Secrets

1. Create `development`.
2. Create `staging`.
3. Create `production`.
4. Configure a separate API token for each.
5. Reference the corresponding environment in each deployment job.

### 🖆 Exercise: Organization Secrets

1. Create an organization secret.
2. Restrict access to selected repositories.
3. Reference it from an authorized repository.
4. Verify that unauthorized repositories cannot access it.

### 🖆 Exercise: Docker Authentication

1. Configure registry credentials.
2. Store credentials as GitHub Secrets.
3. Authenticate using `docker/login-action`.
4. Build a container image.
5. Push it to a registry.
6. Review the workflow permissions.

### 🖆 Exercise: OIDC Authentication

1. Configure a cloud identity provider.
2. Register GitHub as an OIDC provider.
3. Create a restricted trust policy.
4. Configure `id-token: write`.
5. Authenticate through the cloud provider's official action.
6. Verify temporary credentials.

### 🖆 Exercise: Secret Rotation

1. Identify an existing test credential.
2. Generate a replacement.
3. Update the external service.
4. Update the GitHub secret.
5. Execute the workflow.
6. Revoke the previous credential.

# 🗁 Best Practices

### 🖆 Store Sensitive Values Securely

Never commit passwords, tokens, private keys, or other sensitive values to source control.

### 🖆 Apply Least Privilege

Give workflows access only to the credentials and permissions required for their tasks.

### 🖆 Prefer Environment Secrets for Deployments

Separate development, staging, and production credentials.

### 🖆 Use OIDC Where Supported

Prefer short-lived identity federation over long-lived cloud access keys.

### 🖆 Avoid Exposing Secrets Unnecessarily

Use step-level environment variables and avoid passing secrets to unrelated actions.

### 🖆 Pin Third-Party Actions

Use verified full commit SHAs for security-sensitive third-party actions.

### 🖆 Rotate Credentials

Establish a credential rotation schedule and revoke compromised or obsolete credentials promptly.

### 🖆 Protect Deployment Environments

Use environment protection rules, required approvals, and branch restrictions for sensitive deployment workflows.

### 🖆 Audit Secret Usage

Review which repositories, workflows, and environments can access sensitive credentials.

### 🖆 Never Depend on Log Masking Alone

Prevent secret exposure at the source rather than relying on GitHub's automatic masking.

# 🗁 Key Takeaways

* GitHub Secrets store sensitive workflow credentials.
* Repository secrets belong to individual repositories.
* Environment secrets are associated with deployment environments.
* Organization secrets can be shared with authorized repositories.
* The `secrets` context provides access to configured secrets.
* Environment variables can pass secrets securely to individual processes when handled correctly.
* GitHub masks recognized secret values in workflow logs, but masking is not complete protection.
* `GITHUB_TOKEN` provides workflow-specific GitHub authentication.
* Least-privilege permissions reduce unnecessary access.
* Untrusted pull request workflows require special handling.
* External secret managers provide centralized credential management.
* OIDC enables short-lived credentials without storing long-lived cloud keys.
* Secret rotation reduces the impact of compromised credentials.
* Secure CI/CD pipelines require careful secret storage, access control, and credential lifecycle management.

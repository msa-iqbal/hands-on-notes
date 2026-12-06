# GitHub Actions Environments

GitHub Actions Environments provide a way to manage deployment targets, environment-specific configuration, secrets, and deployment protection rules.

They help organizations control how applications move through different stages of the software delivery lifecycle.

Common deployment environments include:

* Development.
* Testing.
* Staging.
* Production.

Each environment can have its own configuration, credentials, deployment restrictions, and approval requirements.

# 🗁 Environment Fundamentals

### 🖆 What Is an Environment?

An environment represents a deployment target or stage in an application's delivery process.

For example:

```text
Application
│
├── Development
│   ├── Development API
│   └── Development Database
│
├── Staging
│   ├── Staging API
│   └── Staging Database
│
└── Production
    ├── Production API
    └── Production Database
```

Each environment can have independent settings and credentials.

### 🖆 Why Use Environments?

GitHub Actions Environments provide:

* Environment-specific secrets.
* Environment-specific variables.
* Deployment protection rules.
* Required reviewer approvals.
* Branch and tag restrictions.
* Deployment history.
* Controlled production releases.

They help prevent accidental deployments and separate sensitive infrastructure access from ordinary CI operations.

### 🖆 Environment Architecture

```mermaid
flowchart TD
    A["Git Push or Manual Trigger"] --> B["CI Pipeline"]
    B --> C["Build Application"]
    C --> D["Run Tests"]
    D --> E["Deploy Development"]
    E --> F["Deploy Staging"]
    F --> G["Approval Gate"]
    G --> H["Deploy Production"]
```

The workflow moves an application through controlled deployment stages.

# 🗁 Creating GitHub Environments

### 🖆 Environment Configuration

To create an environment:

1. Open the repository.
2. Navigate to Settings.
3. Select Environments.
4. Select New environment.
5. Enter an environment name.
6. Save the environment.
7. Configure its protection rules and variables.

Example environment names:

```text
development
testing
staging
production
```

Environment names are referenced from workflow jobs.

### 🖆 Environment Directory Concept

Environments are configured through GitHub repository settings rather than directories in the source repository.

A conceptual environment structure looks like:

```text
GitHub Repository
│
├── Workflows
│   └── deploy.yml
│
└── Environments
    ├── development
    ├── staging
    └── production
```

### 🖆 Using an Environment in a Job

Use the `environment` property inside a job.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy Application
        run: echo "Deploying production"
```

When the job references `production`, GitHub associates it with that environment.

If the environment does not already exist, GitHub can create it automatically when the workflow runs. Configure it in repository settings beforehand when protection rules and environment-specific settings are required.

### 🖆 Environment Name

An environment name can also be defined dynamically using expressions.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: staging

    steps:
      - name: Display Environment
        run: echo "Deploying to staging"
```

The expanded object syntax supports additional configuration, including a deployment URL.

# 🗁 Environment Variables

### 🖆 What Are Environment Variables?

Environment variables store non-sensitive configuration values associated with an environment.

Examples:

```text
API_URL
APP_ENV
DEPLOY_HOST
REGION
SERVICE_NAME
```

Development and production environments often require different configuration values.

### 🖆 Creating Environment Variables

Navigate to:

```text
Repository
  → Settings
  → Environments
  → Select Environment
  → Environment Variables
  → Add Variable
```

Example:

| Variable | Development | Production |
|---|---|---|
| `APP_ENV` | development | production |
| `API_URL` | dev.example.com | api.example.com |
| `LOG_LEVEL` | debug | error |
| `REGION` | test-region | production-region |

### 🖆 Accessing Environment Variables

Use the `vars` context.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Display Configuration
        env:
          APP_ENV: ${{ vars.APP_ENV }}
          API_URL: ${{ vars.API_URL }}

        run: |
          echo "Environment: $APP_ENV"
          echo "API URL: $API_URL"
```

The `vars` context can access configuration variables defined at supported levels, including repository, organization, and environment scopes.

### 🖆 Environment Variable Scope

GitHub Actions supports configuration variables at different scopes.

| Scope | Availability |
|---|---|
| Organization | Authorized repositories |
| Repository | Workflows in the repository |
| Environment | Jobs referencing the environment |

Environment-level values are available to jobs that reference the corresponding environment.

### 🖆 Variables vs Secrets

| Feature | Variables | Secrets |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive credentials |
| Context | `vars` | `secrets` |
| Examples | API URL, region, environment name | Password, API token, private key |
| Log masking | Not automatically secret-masked | Recognized secret values are masked |
| Storage | Configuration variable storage | Encrypted secret storage |

Never store passwords, private keys, or access tokens in ordinary configuration variables.

# 🗁 Environment Secrets

### 🖆 Environment-Specific Credentials

Each environment can maintain its own secrets.

Example:

```text
development
├── API_TOKEN
└── DATABASE_PASSWORD

staging
├── API_TOKEN
└── DATABASE_PASSWORD

production
├── API_TOKEN
└── DATABASE_PASSWORD
```

The same secret names can represent different credentials in different environments.

### 🖆 Accessing Environment Secrets

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy Application
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          DATABASE_PASSWORD: ${{ secrets.DATABASE_PASSWORD }}

        run: |
          ./scripts/deploy.sh
```

The job receives the secrets configured for the production environment, subject to applicable access restrictions.

### 🖆 Secret Precedence

When the same secret name is available at multiple scopes, the more specific scope takes precedence.

For example:

```text
Organization Secret:
API_TOKEN = organization-token

Repository Secret:
API_TOKEN = repository-token

Environment Secret:
API_TOKEN = production-token
```

A job referencing the production environment receives the environment-level value.

This allows shared defaults while supporting environment-specific credentials.

# 🗁 Deployment Protection Rules

### 🖆 What Are Protection Rules?

Deployment protection rules control whether a job can deploy to an environment.

They can help enforce:

* Manual approval.
* Branch restrictions.
* Tag restrictions.
* Deployment timing.
* Custom deployment policies.

Protection rules are particularly important for production environments.

### 🖆 Required Reviewers

Required reviewers allow designated people or teams to approve deployments before the job proceeds.

Example workflow:

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: production

    steps:
      - name: Deploy Production
        run: ./scripts/deploy.sh
```

When the production environment requires approval, the job waits until the configured protection requirements are satisfied.

The workflow does not proceed to the deployment step until the required approval is granted.

### 🖆 Reviewer Configuration

A typical configuration:

```text
Environment: production

Protection Rules:
- Required reviewers: Release Team
- Prevent self-review: Enabled
- Deployment branches: main
```

The exact available options depend on GitHub's current product and plan configuration.

### 🖆 Prevent Self-Review

The prevent-self-review option prevents the person who initiated a deployment from approving their own deployment when the feature is available and configured.

This provides an additional separation-of-duties control.

### 🖆 Branch Restrictions

Branch restrictions determine which branches or tags are permitted to deploy to an environment.

Example:

```text
Environment: production

Allowed Branches:
- main
- release/*
```

This helps prevent accidental deployment from feature branches.

### 🖆 Deployment Wait Timer

A wait timer can delay deployment for a configured period before the job continues.

This is useful when an organization needs a controlled release window.

### 🖆 Custom Protection Rules

GitHub supports custom deployment protection integrations for organizations that need external policy evaluation.

These can integrate with systems such as:

* Change management platforms.
* Deployment policy services.
* Security approval systems.
* External release management tools.

Custom protection rules require the appropriate GitHub application integration and configuration.

# 🗁 Environment Deployment URLs

### 🖆 What Is a Deployment URL?

An environment can display a URL associated with its deployment.

Examples:

```text
Development:
https://dev.example.com

Staging:
https://staging.example.com

Production:
https://example.com
```

These URLs help users navigate directly to deployed applications.

### 🖆 Configuring a Static URL

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    environment:
      name: staging
      url: https://staging.example.com

    steps:
      - name: Deploy Application
        run: ./scripts/deploy.sh
```

### 🖆 Dynamic Deployment URL

A deployment URL can be generated during workflow execution and exposed through a step output.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy Preview
        id: deployment
        run: |
          echo "url=https://preview.example.com" >> "$GITHUB_OUTPUT"

    environment:
      name: preview
      url: ${{ steps.deployment.outputs.url }}
```

The environment URL can reference the output of a step in the same job.

In production, replace the example URL with the actual URL returned by the deployment platform.

# 🗁 Environment Deployment History

### 🖆 What Is Deployment History?

GitHub tracks deployments associated with environments.

Deployment records can provide information such as:

* Environment name.
* Deployment status.
* Associated commit.
* Workflow execution.
* Deployment creator.
* Deployment time.

This helps teams understand what was deployed and when.

### 🖆 Viewing Deployment History

Navigate to:

```text
Repository
  → Environments
  → Select Environment
  → Deployment History
```

The deployment history helps investigate:

* Failed deployments.
* Previous releases.
* Unexpected production changes.
* Deployment frequency.
* Release ownership.

### 🖆 Deployment Status

Common deployment states include:

| Status | Meaning |
|---|---|
| Queued | Waiting to execute |
| In progress | Deployment is running |
| Success | Deployment completed successfully |
| Failure | Deployment failed |
| Inactive | Deployment is no longer active |

The exact status presentation depends on the deployment integration and GitHub interface.

# 🗁 Multi-Environment Workflows

### 🖆 Development Deployment

Development deployments are commonly triggered by pushes to a development branch.

```yaml
name: Development Deployment

on:
  push:
    branches:
      - development

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: development

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Development
        run: ./scripts/deploy.sh development
```

### 🖆 Staging Deployment

Staging is commonly used for pre-production validation.

```yaml
name: Staging Deployment

on:
  push:
    branches:
      - staging

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Staging
        run: ./scripts/deploy.sh staging
```

### 🖆 Production Deployment

Production deployments should use stronger protection controls.

```yaml
name: Production Deployment

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Production
        run: ./scripts/deploy.sh production
```

The production environment can require manual approval before the deployment executes.

# 🗁 Complete Multi-Environment CI/CD Pipeline

### 🖆 Pipeline Architecture

```mermaid
flowchart TD
    A["Push to Main"] --> B["Build Application"]
    B --> C["Run Tests"]
    C --> D["Deploy Development"]
    D --> E["Integration Tests"]
    E --> F["Deploy Staging"]
    F --> G["Approval Required"]
    G --> H["Deploy Production"]
    H --> I["Verify Production"]
```

### 🖆 Complete Workflow

Create:

```text
.github/workflows/deploy.yml
```

```yaml
name: Multi Environment Deployment

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    name: Build Application
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build

      - name: Upload Build
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

  development:
    name: Deploy Development
    needs: build
    runs-on: ubuntu-latest

    environment: development

    steps:
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Development
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
        run: |
          ./scripts/deploy.sh development

  staging:
    name: Deploy Staging
    needs: development
    runs-on: ubuntu-latest

    environment: staging

    steps:
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Staging
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
        run: |
          ./scripts/deploy.sh staging

  production:
    name: Deploy Production
    needs: staging
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Production
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
          DEPLOY_HOST: ${{ vars.DEPLOY_HOST }}
        run: |
          ./scripts/deploy.sh production
```

The workflow:

1. Checks out the repository.
2. Configures Node.js.
3. Installs dependencies.
4. Runs tests.
5. Builds the application.
6. Uploads the build artifact.
7. Deploys development.
8. Deploys staging.
9. Waits for production environment protection requirements when configured.
10. Deploys production.

The build artifact is reused across environments, ensuring that the same build output is promoted through the deployment pipeline rather than rebuilding independently for each environment.

The deployment scripts and their infrastructure configuration must be provided by the project.

# 🗁 Environment Security Best Practices

### 🖆 Separate Environment Credentials

Do not reuse production credentials in development or staging.

Each environment should have independent credentials and access policies.

### 🖆 Protect Production

Configure production with:

* Required reviewers.
* Restricted deployment branches.
* Appropriate environment secrets.
* Limited deployment permissions.
* Auditable release procedures.

### 🖆 Use Least-Privilege Access

Only workflows and users that require access should be permitted to deploy to sensitive environments.

### 🖆 Separate Configuration from Secrets

Use `vars` for non-sensitive configuration and `secrets` for sensitive credentials.

### 🖆 Avoid Unnecessary Secret Exposure

Expose environment secrets only to the steps that require them.

### 🖆 Promote the Same Build

Build once and promote the same artifact through development, staging, and production.

This improves release consistency and reduces differences between environments.

### 🖆 Audit Deployments

Review deployment history and monitor unexpected or unauthorized production deployments.

### 🖆 Use Environment Protection Rules

Do not rely solely on branch naming or workflow conditions to protect production.

Configure environment-level protection rules for sensitive deployment targets.

# 🗁 Troubleshooting Environments

### 🖆 Environment Not Found

Possible causes:

* Incorrect environment name.
* Typographical errors.
* Incorrect dynamic environment expression.
* Environment configuration not created.

Check the environment name in the workflow and repository settings.

### 🖆 Environment Secret Is Empty

Possible causes:

* Job does not reference the environment.
* Incorrect secret name.
* Secret configured at a different scope.
* Workflow event has restricted secret access.
* Deployment protection requirements have not been satisfied.

Verify the environment association and secret configuration.

### 🖆 Deployment Waiting for Approval

Possible causes:

* Required reviewer approval is pending.
* Branch restrictions are not satisfied.
* A protection rule is evaluating the deployment.

Inspect the environment's protection configuration and deployment status.

### 🖆 Deployment Rejected

Possible causes:

* Reviewer rejected the deployment.
* Branch or tag restrictions prevented deployment.
* A custom protection rule rejected the request.

Review the environment's protection rules and workflow logs.

### 🖆 Incorrect Environment Configuration

If a deployment uses the wrong API endpoint or credentials:

1. Inspect the job's `environment` property.
2. Verify the environment name.
3. Check environment variables.
4. Check environment secrets.
5. Inspect configuration precedence.
6. Confirm the deployment script uses the expected values.

### 🖆 Deployment URL Missing

Possible causes:

* URL not configured.
* Dynamic URL output is empty.
* Incorrect step output reference.
* Deployment action did not expose the expected output.

Verify the environment URL configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Create Environments

1. Create development.
2. Create staging.
3. Create production.
4. Add environment-specific variables.
5. Add environment-specific secrets.
6. Configure different deployment URLs.

### 🖆 Exercise: Environment Variables

1. Configure `APP_ENV`.
2. Configure `API_URL`.
3. Configure `LOG_LEVEL`.
4. Reference them using `vars`.
5. Compare values across environments.

### 🖆 Exercise: Environment Secrets

1. Create an `API_TOKEN` secret in each environment.
2. Use the same secret name across environments.
3. Reference each environment in a separate job.
4. Verify that each job receives the appropriate credential.

### 🖆 Exercise: Production Approval

1. Configure a production environment.
2. Add required reviewers.
3. Restrict deployment branches.
4. Trigger a deployment.
5. Observe the approval requirement.
6. Approve and complete the deployment.

### 🖆 Exercise: Multi-Stage Deployment

1. Build an application.
2. Upload the build artifact.
3. Deploy to development.
4. Deploy to staging.
5. Configure production approval.
6. Promote the same artifact to production.

### 🖆 Exercise: Deployment History

1. Execute a development deployment.
2. Execute a staging deployment.
3. Execute a production deployment.
4. Inspect deployment history.
5. Compare deployment statuses and associated commits.

# 🗁 Key Takeaways

* GitHub Actions Environments represent deployment targets.
* Environments separate development, staging, and production configuration.
* The `environment` property associates a job with an environment.
* Environment variables are accessed through the `vars` context.
* Environment secrets are accessed through the `secrets` context.
* Environment protection rules control deployment access.
* Required reviewers provide manual approval gates.
* Branch restrictions limit which branches and tags can deploy.
* Deployment URLs connect environment records to application instances.
* GitHub tracks deployment history.
* Multi-environment pipelines support controlled application promotion.
* Building once and promoting the same artifact improves release consistency.
* Production environments should use strict access controls and approval requirements.

# GitHub Actions Deployment

GitHub Actions Deployment automates the process of delivering application code and build artifacts to target environments.

It connects continuous integration workflows with deployment infrastructure, enabling applications to be released consistently and reliably.

GitHub Actions can deploy applications to:

* Virtual machines.
* Cloud platforms.
* Container registries.
* Kubernetes clusters.
* Static hosting platforms.
* Serverless environments.
* On-premises infrastructure.

A deployment workflow can include building, testing, packaging, transferring, releasing, and verifying an application.

# 🗁 Deployment Fundamentals

### 🖆 What Is Deployment?

Deployment is the process of making an application available in a target environment.

A typical deployment process includes:

1. Obtain application source code.
2. Install dependencies.
3. Build the application.
4. Run automated tests.
5. Package the application.
6. Transfer deployment artifacts.
7. Update the target environment.
8. Verify application health.

### 🖆 Deployment Architecture

```mermaid
flowchart TD
    A["Developer Push"] --> B["GitHub Repository"]
    B --> C["GitHub Actions Workflow"]
    C --> D["Build Application"]
    D --> E["Run Tests"]
    E --> F["Package Artifact"]
    F --> G["Deployment Job"]
    G --> H["Target Infrastructure"]
    H --> I["Health Verification"]
    I --> J["Application Available"]
```

### 🖆 Deployment vs Release

Deployment and release are related but different concepts.

| Concept | Meaning |
|---|---|
| Deployment | Installing or updating software in an environment |
| Release | Making a version available to users |
| Rollback | Returning to a previously working version |
| Promotion | Moving an existing build to another environment |

An application can be deployed without being immediately released to all users.

For example, a new application version may be deployed behind a feature flag while the existing version remains visible to users.

# 🗁 Deployment Triggers

### 🖆 Push-Based Deployment

A deployment can start when code is pushed to a specific branch.

```yaml
name: Production Deployment

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Application
        run: echo "Deploying production"
```

This approach is commonly used for automated deployments after code is merged into the production branch.

### 🖆 Pull Request Deployment

Pull request workflows can deploy preview environments.

```yaml
name: Preview Deployment

on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened

permissions:
  contents: read

jobs:
  deploy-preview:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Preview
        run: echo "Deploying preview environment"
```

Preview deployments allow reviewers to inspect changes before merging.

For deployments involving untrusted pull requests, avoid exposing production secrets or privileged credentials.

### 🖆 Manual Deployment

Use `workflow_dispatch` to start a deployment manually.

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Target environment
        required: true
        type: choice
        options:
          - staging
          - production

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: ${{ inputs.environment }}

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Application
        run: |
          echo "Deploying to ${{ inputs.environment }}"
```

Manual deployment is useful for controlled releases and operational maintenance.

### 🖆 Scheduled Deployment

GitHub Actions supports scheduled workflow execution through cron expressions.

```yaml
name: Scheduled Deployment

on:
  schedule:
    - cron: "0 2 * * 1"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Application
        run: echo "Scheduled deployment"
```

Scheduled workflows use UTC time.

They are useful for maintenance tasks, scheduled releases, and periodic deployments.

# 🗁 Deployment Jobs

### 🖆 Separating Build and Deployment

A good deployment workflow separates application building from deployment.

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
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

      - name: Build Application
        run: npm run build

      - name: Upload Build
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Application
        run: ./scripts/deploy.sh
```

The deployment job starts only after the build job succeeds.

### 🖆 Deployment Dependencies

The `needs` property establishes dependencies between jobs.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: npm run build

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying application"
```

The execution sequence is:

```text
Build
  ↓
Test
  ↓
Deploy
```

This prevents deployment when required upstream jobs fail.

# 🗁 Deployment to Virtual Machines

### 🖆 SSH-Based Deployment

SSH is commonly used to deploy applications to Linux servers.

A typical deployment process involves:

1. Configure an SSH private key as a GitHub secret.
2. Configure the target server address.
3. Establish an SSH connection.
4. Transfer the deployment package.
5. Execute deployment commands remotely.
6. Restart or reload the application.
7. Verify application health.

### 🖆 Required Secrets

Example GitHub repository or environment secrets:

```text
SSH_HOST
SSH_USER
SSH_PRIVATE_KEY
SSH_PORT
```

These values should be configured as secrets rather than committed to the repository.

### 🖆 SSH Deployment Workflow

```yaml
name: Deploy to Linux Server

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

      - name: Setup SSH
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh

          printf '%s\n' "$SSH_PRIVATE_KEY" \
            > ~/.ssh/deploy_key

          chmod 600 ~/.ssh/deploy_key

      - name: Add Server Host Key
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_PORT: ${{ secrets.SSH_PORT }}
        run: |
          ssh-keyscan \
            -p "$SSH_PORT" \
            -H "$SSH_HOST" \
            >> ~/.ssh/known_hosts

      - name: Deploy Application
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
          SSH_PORT: ${{ secrets.SSH_PORT }}
        run: |
          ssh \
            -i ~/.ssh/deploy_key \
            -p "$SSH_PORT" \
            "$SSH_USER@$SSH_HOST" \
            "cd /var/www/application && ./deploy.sh"
```

For production systems, verify the server's SSH host key against a trusted fingerprint instead of trusting an unverified `ssh-keyscan` result.

### 🖆 Copying Files with SCP

SCP transfers files over SSH.

```yaml
- name: Copy Build Files
  env:
    SSH_HOST: ${{ secrets.SSH_HOST }}
    SSH_USER: ${{ secrets.SSH_USER }}
    SSH_PORT: ${{ secrets.SSH_PORT }}
  run: |
    scp \
      -i ~/.ssh/deploy_key \
      -P "$SSH_PORT" \
      -r dist/ \
      "$SSH_USER@$SSH_HOST:/var/www/application/"
```

### 🖆 Remote Deployment Commands

Remote commands can restart an application after deployment.

```bash
cd /var/www/application

npm ci --omit=dev

pm2 reload ecosystem.config.js --update-env
```

The exact commands depend on the application's runtime and process manager.

# 🗁 Deployment to Cloud Platforms

### 🖆 Cloud Deployment Architecture

GitHub Actions can deploy to cloud infrastructure through provider-specific authentication and deployment tools.

Typical components include:

* Cloud identity and access management.
* Short-lived deployment credentials.
* Provider-specific CLI tools.
* Infrastructure configuration.
* Application artifacts.
* Deployment health checks.

### 🖆 Cloud Authentication

Prefer OpenID Connect (OIDC) federation when supported by the cloud provider.

OIDC allows GitHub Actions to obtain short-lived credentials without storing long-lived cloud access keys in repository secrets.

A typical flow is:

```mermaid
sequenceDiagram
    participant G as GitHub Actions
    participant O as OIDC Provider
    participant C as Cloud IAM
    participant R as Cloud Resource

    G->>O: Request OIDC Token
    O-->>G: Signed Identity Token
    G->>C: Exchange Token
    C-->>G: Temporary Credentials
    G->>R: Deploy Application
    R-->>G: Deployment Result
```

The cloud identity provider must trust the intended repository, branch, environment, or workflow identity.

### 🖆 OIDC Permissions

A workflow requesting an OIDC token generally requires:

```yaml
permissions:
  contents: read
  id-token: write
```

`id-token: write` allows the workflow to request an OIDC token. It does not independently grant access to cloud resources.

The cloud provider must separately authorize the resulting identity.

### 🖆 AWS Authentication Example

The AWS credentials action supports GitHub OIDC authentication.

```yaml
name: Deploy to AWS

on:
  workflow_dispatch:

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
          role-to-assume: arn:aws:iam::123456789012:role/github-deployment
          aws-region: us-east-1

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: Deploy Application
        run: ./scripts/deploy-aws.sh
```

The example role ARN and region must be replaced with the actual AWS configuration.

### 🖆 Azure Authentication Example

Azure supports workload identity federation for GitHub Actions.

```yaml
name: Deploy to Azure

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Deploy Application
        run: ./scripts/deploy-azure.sh
```

The Azure application registration must have a configured federated credential and appropriate resource permissions.

### 🖆 Google Cloud Authentication Example

Google Cloud supports Workload Identity Federation for GitHub Actions.

```yaml
name: Deploy to Google Cloud

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
          service_account: github-deployer@example-project.iam.gserviceaccount.com

      - name: Deploy Application
        run: ./scripts/deploy-gcp.sh
```

The provider and service account values must match the configured Google Cloud identity federation resources.

# 🗁 Container Deployment

### 🖆 Container Deployment Workflow

Container-based deployment commonly includes:

1. Build a Docker image.
2. Tag the image.
3. Authenticate with a container registry.
4. Push the image.
5. Deploy the image to the target platform.
6. Verify the running container.

```mermaid
flowchart TD
    A["Source Code"] --> B["Docker Build"]
    B --> C["Tag Image"]
    C --> D["Authenticate Registry"]
    D --> E["Push Image"]
    E --> F["Deploy Container"]
    F --> G["Health Check"]
```

### 🖆 Building and Pushing a Docker Image

```yaml
name: Docker Deployment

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

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

The `packages: write` permission allows the workflow token to publish packages when repository and package access policies permit it.

### 🖆 Immutable Image Tags

Using `latest` alone is not ideal for production deployments.

Prefer unique tags such as:

```text
ghcr.io/organization/application:1.4.0
ghcr.io/organization/application:abc1234
```

A commit SHA or release version makes deployments easier to identify and roll back.

For stronger deployment reproducibility, deploy by image digest.

Example:

```text
ghcr.io/organization/application@sha256:...
```

### 🖆 Deploying a Container to a Server

After pushing the image, a deployment script can update the remote host.

```bash
docker pull ghcr.io/organization/application:latest

docker stop application || true

docker rm application || true

docker run -d \
  --name application \
  --restart unless-stopped \
  -p 3000:3000 \
  ghcr.io/organization/application:latest
```

For production deployments, use immutable image references, health checks, and a controlled replacement strategy instead of relying solely on a mutable `latest` tag.

# 🗁 Kubernetes Deployment

### 🖆 Kubernetes Deployment Architecture

GitHub Actions can deploy container images to Kubernetes clusters using tools such as:

* `kubectl`.
* Helm.
* Cloud-provider Kubernetes authentication tools.
* Deployment automation actions.

A typical deployment process:

```mermaid
flowchart TD
    A["GitHub Actions"] --> B["Build Container"]
    B --> C["Push Registry Image"]
    C --> D["Authenticate Cluster"]
    D --> E["Update Kubernetes Deployment"]
    E --> F["Wait for Rollout"]
    F --> G["Verify Application"]
```

### 🖆 Deploying with kubectl

```yaml
name: Kubernetes Deployment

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

      - name: Configure Kubernetes
        env:
          KUBE_CONFIG: ${{ secrets.KUBE_CONFIG }}
        run: |
          mkdir -p ~/.kube
          printf '%s\n' "$KUBE_CONFIG" > ~/.kube/config
          chmod 600 ~/.kube/config

      - name: Update Deployment Image
        run: |
          kubectl set image \
            deployment/application \
            application=ghcr.io/organization/application:1.4.0 \
            --namespace production

      - name: Wait for Rollout
        run: |
          kubectl rollout status \
            deployment/application \
            --namespace production \
            --timeout=180s
```

The example assumes the runner already has `kubectl` available and the Kubernetes configuration contains appropriate credentials.

In production, prefer short-lived cluster credentials and narrowly scoped RBAC permissions.

### 🖆 Deploying with Helm

Helm provides a package-management mechanism for Kubernetes applications.

```yaml
- name: Deploy with Helm
  run: |
    helm upgrade --install application ./helm/application \
      --namespace production \
      --create-namespace \
      --set image.repository=ghcr.io/organization/application \
      --set image.tag=1.4.0
```

Helm supports versioned application configuration and repeatable deployments.

# 🗁 Deployment to Static Hosting

### 🖆 Static Application Deployment

Static applications include:

* HTML websites.
* CSS and JavaScript applications.
* React production builds.
* Vue production builds.
* Angular production builds.
* Generated documentation.

A static deployment usually consists of building the application and publishing its output directory to a hosting platform.

### 🖆 GitHub Pages Deployment

GitHub Pages can host static websites.

Example:

```yaml
name: Deploy GitHub Pages

on:
  push:
    branches:
      - main

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Upload Pages Artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest

    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

The repository must have GitHub Pages configured to use GitHub Actions as its deployment source.

# 🗁 Deployment Environments

### 🖆 Development, Staging, and Production

A mature deployment pipeline separates application environments.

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

Each environment should have independent:

* Configuration.
* Credentials.
* Infrastructure access.
* Deployment permissions.
* Monitoring requirements.

### 🖆 Using GitHub Environments

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging

    steps:
      - name: Deploy Staging
        run: ./scripts/deploy.sh staging

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy Production
        run: ./scripts/deploy.sh production
```

Production can require manual approval through environment protection rules.

### 🖆 Environment-Specific Variables

Use the `vars` context for non-sensitive configuration.

```yaml
- name: Deploy
  env:
    API_URL: ${{ vars.API_URL }}
    REGION: ${{ vars.REGION }}
  run: ./scripts/deploy.sh
```

Use the `secrets` context for sensitive values.

```yaml
- name: Authenticate
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: ./scripts/authenticate.sh
```

# 🗁 Deployment Strategies

### 🖆 Recreate Deployment

A recreate deployment stops the existing application before starting the replacement version.

```text
Version A Running
       ↓
Stop Version A
       ↓
Start Version B
       ↓
Version B Running
```

This approach is simple but can cause downtime.

### 🖆 Rolling Deployment

A rolling deployment gradually replaces application instances.

```text
Instance 1: Version A → Version B
Instance 2: Version A → Version B
Instance 3: Version A → Version B
```

This reduces downtime when capacity and health checks are configured properly.

### 🖆 Blue-Green Deployment

Blue-green deployment maintains two production environments.

```text
Blue Environment: Version A
Green Environment: Version B
```

After validating the green environment, traffic is switched from blue to green.

### 🖆 Canary Deployment

A canary deployment sends a small percentage of production traffic to the new version.

```text
Production Traffic
       │
       ├── 95% → Version A
       │
       └── 5% → Version B
```

Traffic is increased gradually if monitoring confirms that the new version is healthy.

### 🖆 Choosing a Deployment Strategy

| Strategy | Downtime | Complexity | Typical Use |
|---|---|---|---|
| Recreate | Possible | Low | Small applications |
| Rolling | Usually minimal | Medium | Web services |
| Blue-green | Minimal during switch | High | Critical applications |
| Canary | Usually minimal | High | High-traffic systems |

# 🗁 Deployment Verification

### 🖆 Why Verify Deployments?

A successful workflow execution does not automatically prove that an application is functioning correctly.

A deployment can complete while the application remains unavailable or incorrectly configured.

Verification should check the deployed application itself.

### 🖆 HTTP Health Check

```yaml
- name: Verify Application
  env:
    APP_URL: ${{ vars.APP_URL }}
  run: |
    for attempt in $(seq 1 12); do
      if curl --fail --silent "$APP_URL/health"; then
        echo "Application is healthy"
        exit 0
      fi

      sleep 5
    done

    echo "Application health check failed"
    exit 1
```

The endpoint should return a successful HTTP response when the application is ready.

### 🖆 Kubernetes Rollout Verification

```bash
kubectl rollout status deployment/application \
  --namespace production \
  --timeout=180s
```

This checks whether the Kubernetes deployment completes successfully.

### 🖆 Post-Deployment Checks

Useful verification steps include:

* HTTP response validation.
* Application health endpoints.
* Database connectivity.
* Service availability.
* Error-rate monitoring.
* Deployment version verification.
* Critical user-flow testing.

# 🗁 Deployment Rollback

### 🖆 What Is Rollback?

Rollback restores a previously working application version when a deployment causes problems.

Possible rollback triggers include:

* Application crashes.
* Failed health checks.
* Increased error rates.
* Database compatibility issues.
* Performance degradation.
* Failed smoke tests.

### 🖆 Kubernetes Rollback

Kubernetes supports deployment rollback through `kubectl rollout undo`.

```yaml
- name: Rollback Deployment
  if: failure()
  run: |
    kubectl rollout undo \
      deployment/application \
      --namespace production
```

This example should be part of a carefully designed deployment workflow. A failure in a later verification step does not always mean an automatic rollback is safe or appropriate.

### 🖆 Manual Rollback Workflow

```yaml
name: Manual Rollback

on:
  workflow_dispatch:
    inputs:
      revision:
        description: Deployment revision
        required: true
        type: string

jobs:
  rollback:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Rollback Deployment
        env:
          REVISION: ${{ inputs.revision }}
        run: |
          kubectl rollout undo \
            deployment/application \
            --to-revision="$REVISION" \
            --namespace production
```

The workflow must authenticate to the cluster before executing the rollback command.

### 🖆 Rollback Considerations

Rollback planning should account for:

* Previous artifact availability.
* Database schema compatibility.
* Configuration changes.
* Infrastructure changes.
* Persistent data modifications.
* Traffic routing.
* Application health.

Database migrations are particularly important because rolling back application code does not automatically reverse database changes.

# 🗁 Deployment Concurrency

### 🖆 Why Use Concurrency?

Concurrent deployments can interfere with each other.

For example, two workflow runs may attempt to deploy different versions to production simultaneously.

Use workflow concurrency controls to prevent conflicting deployments.

```yaml
name: Production Deployment

on:
  push:
    branches:
      - main

concurrency:
  group: production-deployment
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Deploy Application
        run: ./scripts/deploy.sh
```

This ensures that deployment runs in the same concurrency group do not execute simultaneously.

GitHub concurrency groups are not a guaranteed FIFO deployment queue. Pending runs can be replaced by newer pending runs in the same group.

Choose cancellation behavior carefully, particularly for production deployments.

# 🗁 Deployment Security

### 🖆 Protect Deployment Credentials

Store credentials in GitHub Secrets or use short-lived identity federation.

Never commit credentials to source control.

### 🖆 Use OpenID Connect

Prefer OIDC authentication for cloud deployments when supported.

It reduces dependence on long-lived cloud access keys.

### 🖆 Apply Least Privilege

Deployment identities should have only the permissions needed for their specific target environment.

### 🖆 Protect Production Environments

Use:

* Required reviewers.
* Branch restrictions.
* Environment-specific secrets.
* Restricted deployment permissions.
* Deployment history and auditing.

### 🖆 Pin Third-Party Actions

Pin actions to reviewed full commit SHAs for stronger supply-chain security.

### 🖆 Protect Deployment Artifacts

Use trusted build workflows and immutable artifact references.

Verify that production deployment workflows do not execute untrusted artifacts.

### 🖆 Separate Build and Deploy Permissions

Build jobs usually require fewer permissions than deployment jobs.

Give each job only the permissions necessary for its responsibility.

# 🗁 Practical Exercises

### 🖆 Exercise: Deploy to a Linux Server

1. Create a Linux virtual machine.
2. Configure an SSH deployment account.
3. Generate a dedicated SSH key pair.
4. Store the private key in GitHub Secrets.
5. Create a deployment workflow.
6. Transfer application files using SCP.
7. Execute remote deployment commands.
8. Verify the running application.

### 🖆 Exercise: Docker Deployment

1. Create a Dockerfile.
2. Build an application image.
3. Authenticate with GitHub Container Registry.
4. Push the image.
5. Connect to a deployment server.
6. Update the running container.
7. Verify application health.

### 🖆 Exercise: Kubernetes Deployment

1. Create a Kubernetes deployment.
2. Configure a container registry.
3. Build and push an application image.
4. Authenticate GitHub Actions with the cluster.
5. Update the deployment image.
6. Wait for rollout completion.
7. Verify the application service.

### 🖆 Exercise: Production Approval

1. Create staging and production environments.
2. Configure separate credentials.
3. Require production approval.
4. Deploy to staging.
5. Validate the application.
6. Approve production deployment.
7. Inspect deployment history.

### 🖆 Exercise: Rollback Automation

1. Deploy an initial application version.
2. Deploy a new version.
3. Introduce a controlled deployment failure.
4. Detect the failed health check.
5. Execute a rollback procedure.
6. Verify the previous version is healthy.

### 🖆 Exercise: Cloud OIDC Deployment

1. Configure a cloud identity provider.
2. Create a workload identity federation relationship.
3. Restrict the trusted GitHub repository and environment.
4. Add `id-token: write` permission.
5. Authenticate through OIDC.
6. Deploy a test application.
7. Verify that no long-lived cloud credentials are stored in GitHub Secrets.

# 🗁 Key Takeaways

* GitHub Actions automates application deployment.
* Deployment workflows can target servers, cloud platforms, containers, Kubernetes, and static hosting.
* Build and deployment jobs should be separated.
* Artifacts allow deployment jobs to reuse build outputs.
* GitHub Environments support deployment protection and configuration.
* SSH and SCP support deployment to Linux servers.
* OIDC provides short-lived cloud authentication.
* Container deployments commonly involve building, tagging, pushing, and running images.
* Kubernetes deployments can be managed using `kubectl` or Helm.
* Recreate, rolling, blue-green, and canary strategies control release behavior.
* Health checks verify application availability after deployment.
* Rollback procedures restore previous application versions.
* Concurrency controls help prevent conflicting deployment executions.
* Least-privilege permissions and protected credentials improve deployment security.
* Reliable deployments require verification, monitoring, and recovery planning.

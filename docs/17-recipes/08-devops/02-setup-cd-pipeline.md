# Set Up a CD Pipeline

Continuous Delivery (CD) is a software development practice in which validated application changes are automatically prepared for deployment to a production environment. It extends Continuous Integration (CI) by automating the release preparation and deployment process.

A CD pipeline takes application code that has passed CI checks, packages the application, and deploys it to one or more environments.

Continuous Deployment is a related practice in which every change that passes the required automated checks is automatically deployed to production without a manual release approval.

The distinction is important:

| Practice | Description |
|---|---|
| Continuous Integration (CI) | Automatically validates code changes through builds and tests |
| Continuous Delivery | Automatically prepares releases and supports production deployment, usually with a manual approval |
| Continuous Deployment | Automatically deploys every successfully validated change to production |

This recipe demonstrates how to create a deployment pipeline using GitHub Actions, an Ubuntu server, SSH, and `rsync`.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand Continuous Delivery and Continuous Deployment.
* Design a multi-stage deployment pipeline.
* Configure staging and production environments.
* Deploy an application to a Linux server using SSH.
* Transfer application files using `rsync`.
* Manage deployment credentials using GitHub Secrets.
* Configure manual production approval.
* Implement deployment health checks.
* Understand rollback strategies.
* Apply deployment security and reliability practices.

# 🗁 Prerequisites

* A GitHub repository containing an application.
* A working CI pipeline.
* Basic knowledge of GitHub Actions.
* An Ubuntu server accessible through SSH.
* A deployment user on the target server.
* Basic Linux administration knowledge.
* Familiarity with environment variables and secrets.
* A domain name or server IP address for application access, if required.

The example uses a Node.js application. The deployment principles also apply to other application stacks.

# 🗁 Understand the CD Pipeline

A CD pipeline automates the process of moving validated application changes through deployment environments.

A typical pipeline includes:

* Source retrieval.
* CI validation.
* Application build.
* Artifact generation.
* Staging deployment.
* Deployment verification.
* Production approval.
* Production deployment.
* Post-deployment health checks.

```mermaid
flowchart TD
    A["Code Changes"] --> B["Push to Repository"]
    B --> C["CI Pipeline"]
    C --> D{"CI Successful?"}
    D -->|No| E["Stop Pipeline"]
    D -->|Yes| F["Build Release Artifact"]
    F --> G["Deploy to Staging"]
    G --> H["Run Deployment Tests"]
    H --> I{"Staging Healthy?"}
    I -->|No| J["Stop and Investigate"]
    I -->|Yes| K["Production Approval"]
    K --> L["Deploy to Production"]
    L --> M["Production Health Check"]
    M --> N{"Deployment Healthy?"}
    N -->|Yes| O["Release Completed"]
    N -->|No| P["Rollback or Recover"]
```

# 🗁 Understand Deployment Environments

Applications are commonly deployed to multiple environments before reaching production.

| Environment | Purpose |
|---|---|
| Development | Supports active development and debugging |
| Testing | Validates application behavior |
| Staging | Simulates production conditions before release |
| Production | Serves real users and business traffic |

Each environment may have different:

* Application configuration.
* Database connections.
* API endpoints.
* Environment variables.
* Credentials.
* Infrastructure resources.
* Deployment permissions.

Avoid using production credentials or production data in development and testing environments unless a specific, controlled requirement exists.

# 🗁 Understand Deployment Strategies

Different deployment strategies control how application versions are released.

**Direct deployment**

The new application version replaces the existing version on the same server.

Advantages:

* Simple to implement.
* Requires limited infrastructure.
* Suitable for small applications.

Limitations:

* May introduce downtime.
* Rollback can require manual recovery.
* Deployment failures can affect active users.

**Rolling deployment**

Application instances are updated gradually.

Advantages:

* Reduces deployment disruption.
* Allows old and new instances to coexist temporarily.
* Supports controlled rollout.

Limitations:

* Requires multiple instances.
* Application versions must remain compatible during the transition.

**Blue-green deployment**

Two production environments are maintained. One serves live traffic while the other receives the new version.

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Load Balancer"]
    B --> C["Blue Environment"]
    B -. "Switch after validation" .-> D["Green Environment"]
    E["Deploy New Version"] --> D
    D --> F["Health Checks"]
    F --> G{"Healthy?"}
    G -->|Yes| H["Switch Traffic to Green"]
    G -->|No| I["Keep Blue Active"]
```

Advantages:

* Fast traffic switching.
* Straightforward rollback by switching traffic back.
* Allows validation before release.

Limitations:

* Requires additional infrastructure.
* Database changes must support compatibility between versions.
* Shared resources need careful coordination.

**Canary deployment**

A new version is initially exposed to a small portion of users. Traffic is gradually increased after successful monitoring.

Advantages:

* Limits the impact of defective releases.
* Supports real-world validation.
* Allows gradual rollout.

Limitations:

* Requires traffic routing and monitoring.
* Makes release management more complex.

# 🗁 Prepare the Deployment Server

The following example assumes an Ubuntu server.

Connect to the server:

```bash
ssh administrator@SERVER_IP
```

Update the package index:

```bash
sudo apt update
```

Install required packages:

```bash
sudo apt install -y openssh-server rsync curl
```

Verify SSH:

```bash
sudo systemctl status ssh
```

Verify `rsync`:

```bash
rsync --version
```

# 🗁 Create a Deployment User

Avoid deploying applications through the root account.

Create a dedicated deployment user:

```bash
sudo adduser deploy
```

Create an application directory:

```bash
sudo mkdir -p /var/www/my-app
```

Set directory ownership:

```bash
sudo chown -R deploy:deploy /var/www/my-app
```

Create a release directory:

```bash
sudo -u deploy mkdir -p /var/www/my-app/releases
```

Create a shared directory for persistent files:

```bash
sudo -u deploy mkdir -p /var/www/my-app/shared
```

Example directory structure:

```text
/var/www/my-app/
├── releases/
│   ├── release-001/
│   └── release-002/
└── shared/
    ├── .env
    └── uploads/
```

The release directory contains versioned application deployments. The shared directory contains files that should survive application releases.

For a production application, ensure the application process runs under an appropriately restricted service account and that its permissions are separated from deployment credentials where practical.

# 🗁 Configure SSH Authentication

GitHub Actions needs a secure method to authenticate with the deployment server.

SSH key authentication is preferable to storing a server account password in the workflow.

Generate a dedicated deployment key pair on a trusted workstation:

```bash
ssh-keygen -t ed25519 -C "github-actions-deployment" -f github-actions-deploy
```

This creates:

```text
github-actions-deploy
github-actions-deploy.pub
```

The private key must remain secret. The public key can be installed on the server.

Create the deployment user's SSH directory:

```bash
sudo -u deploy mkdir -p /home/deploy/.ssh
```

Set its permissions:

```bash
sudo chmod 700 /home/deploy/.ssh
```

Append the public key to `authorized_keys`:

```bash
sudo tee -a /home/deploy/.ssh/authorized_keys < github-actions-deploy.pub
```

Set ownership and permissions:

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

Test authentication from the workstation:

```bash
ssh -i github-actions-deploy deploy@SERVER_IP
```

For stronger security, restrict the deployment key's privileges, consider a forced command or dedicated deployment mechanism, and prevent unnecessary interactive access.

# 🗁 Configure GitHub Secrets

The deployment workflow requires connection details and authentication credentials.

Open the GitHub repository:

1. Navigate to Settings.
2. Open Secrets and variables.
3. Select Actions.
4. Create the required repository or environment secrets.

Example secret names:

| Secret | Purpose |
|---|---|
| `STAGING_HOST` | Staging server address |
| `STAGING_USER` | Staging deployment username |
| `STAGING_SSH_KEY` | Staging SSH private key |
| `STAGING_SSH_KNOWN_HOSTS` | Verified staging SSH host key |
| `PRODUCTION_HOST` | Production server address |
| `PRODUCTION_USER` | Production deployment username |
| `PRODUCTION_SSH_KEY` | Production SSH private key |
| `PRODUCTION_SSH_KNOWN_HOSTS` | Verified production SSH host key |

For each private key secret, store the complete private key content, including its header and footer.

Do not store private keys in the repository.

# 🗁 Configure SSH Host Verification

SSH host verification protects against connecting to an unexpected server.

Retrieve the server's host key from a trusted network or administrator-controlled source.

A command such as the following can collect host-key information:

```bash
ssh-keyscan -H SERVER_IP
```

However, `ssh-keyscan` output must be independently verified against a trusted fingerprint before it is used for authentication.

Store the verified host-key entry in the appropriate GitHub secret, such as:

```text
STAGING_SSH_KNOWN_HOSTS
```

During deployment, configure SSH to use the verified host key:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts

chmod 600 ~/.ssh/known_hosts
```

Avoid disabling host-key checking with `StrictHostKeyChecking=no`. Doing so weakens SSH server authentication.

# 🗁 Prepare the Application for Deployment

The deployment pipeline should work with a predictable application structure.

Example:

```text
my-node-app/
├── src/
├── tests/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── package.json
├── package-lock.json
└── README.md
```

A Node.js production deployment may require:

* Application source files.
* `package.json`.
* `package-lock.json`.
* Runtime configuration.
* Production dependencies.
* Build output, if the application uses a build process.

Avoid deploying unnecessary files:

* `.git/`
* `node_modules/` from a development workstation.
* Test fixtures.
* Local cache files.
* Development environment secrets.
* Local `.env` files.
* Temporary files.

# 🗁 Create a Deployment Script

A deployment script makes server-side deployment behavior easier to maintain and test.

Create `deploy.sh` on the server:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/var/www/my-app"
RELEASE_ID="${1:?Release ID is required}"
RELEASE_DIR="$APP_DIR/releases/$RELEASE_ID"

if [[ ! -d "$RELEASE_DIR" ]]; then
  echo "Release directory does not exist: $RELEASE_DIR"
  exit 1
fi

if [[ ! -f "$RELEASE_DIR/package.json" ]]; then
  echo "package.json is missing"
  exit 1
fi

cd "$RELEASE_DIR"

npm ci --omit=dev

ln -sfn "$RELEASE_DIR" "$APP_DIR/current"

echo "Release activated: $RELEASE_ID"
```

Make the script executable:

```bash
chmod +x deploy.sh
```

This example assumes the application can run directly from the deployed files and that the required runtime dependencies are installed on the server.

The deployment script should be adapted to the application's process manager, service configuration, and build requirements.

# 🗁 Configure Persistent Application Data

Application releases should not overwrite persistent data.

Examples include:

* Uploaded files.
* User-generated content.
* Runtime configuration.
* Application-generated documents.
* Persistent logs, when required by the application design.

Create shared directories:

```bash
mkdir -p /var/www/my-app/shared/uploads
```

Keep production environment configuration outside the release directory:

```text
/var/www/my-app/shared/.env
```

Connect shared resources to each release:

```bash
ln -sfn /var/www/my-app/shared/.env \
  /var/www/my-app/current/.env
```

For uploads:

```bash
ln -sfn /var/www/my-app/shared/uploads \
  /var/www/my-app/current/uploads
```

The application must be configured to read these paths correctly.

Do not delete or replace shared directories during routine release cleanup.

# 🗁 Create the CD Workflow

Create the workflow file:

```bash
mkdir -p .github/workflows

touch .github/workflows/cd.yml
```

The following example builds a Node.js application, deploys it to staging, verifies the staging deployment, and then waits for production approval before deployment.

Create `.github/workflows/cd.yml`:

```yaml
name: Continuous Delivery

on:
  workflow_dispatch:

  push:
    tags:
      - "v*"

permissions:
  contents: read

concurrency:
  group: deployment-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build:
    name: Build Release
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

      - name: Create deployment package
        run: |
          mkdir -p release
          cp -r dist release/
          cp package.json package-lock.json release/

      - name: Upload release artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-release
          path: release/
          if-no-files-found: error
          retention-days: 7

  deploy-staging:
    name: Deploy to Staging
    needs: build
    runs-on: ubuntu-latest
    environment: staging

    steps:
      - name: Download release artifact
        uses: actions/download-artifact@v4
        with:
          name: application-release
          path: release/

      - name: Configure SSH
        env:
          SSH_PRIVATE_KEY: ${{ secrets.STAGING_SSH_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.STAGING_SSH_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh

          printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key

          printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 600 ~/.ssh/known_hosts

      - name: Transfer release
        env:
          DEPLOY_HOST: ${{ secrets.STAGING_HOST }}
          DEPLOY_USER: ${{ secrets.STAGING_USER }}
        run: |
          RELEASE_ID="${GITHUB_SHA}"

          ssh -i ~/.ssh/deploy_key \
            "$DEPLOY_USER@$DEPLOY_HOST" \
            "mkdir -p /var/www/my-app/releases/$RELEASE_ID"

          rsync -az --delete \
            -e "ssh -i ~/.ssh/deploy_key" \
            release/ \
            "$DEPLOY_USER@$DEPLOY_HOST:/var/www/my-app/releases/$RELEASE_ID/"

      - name: Activate staging release
        env:
          DEPLOY_HOST: ${{ secrets.STAGING_HOST }}
          DEPLOY_USER: ${{ secrets.STAGING_USER }}
        run: |
          ssh -i ~/.ssh/deploy_key \
            "$DEPLOY_USER@$DEPLOY_HOST" \
            "/var/www/my-app/deploy.sh $GITHUB_SHA"

      - name: Verify staging
        env:
          STAGING_URL: ${{ vars.STAGING_URL }}
        run: |
          curl --fail --silent --show-error \
            --retry 10 \
            --retry-delay 5 \
            --retry-connrefused \
            "$STAGING_URL/health"

  deploy-production:
    name: Deploy to Production
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Download release artifact
        uses: actions/download-artifact@v4
        with:
          name: application-release
          path: release/

      - name: Configure SSH
        env:
          SSH_PRIVATE_KEY: ${{ secrets.PRODUCTION_SSH_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.PRODUCTION_SSH_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh

          printf '%s\n' "$SSH_PRIVATE_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key

          printf '%s\n' "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 600 ~/.ssh/known_hosts

      - name: Transfer release
        env:
          DEPLOY_HOST: ${{ secrets.PRODUCTION_HOST }}
          DEPLOY_USER: ${{ secrets.PRODUCTION_USER }}
        run: |
          RELEASE_ID="${GITHUB_SHA}"

          ssh -i ~/.ssh/deploy_key \
            "$DEPLOY_USER@$DEPLOY_HOST" \
            "mkdir -p /var/www/my-app/releases/$RELEASE_ID"

          rsync -az --delete \
            -e "ssh -i ~/.ssh/deploy_key" \
            release/ \
            "$DEPLOY_USER@$DEPLOY_HOST:/var/www/my-app/releases/$RELEASE_ID/"

      - name: Activate production release
        env:
          DEPLOY_HOST: ${{ secrets.PRODUCTION_HOST }}
          DEPLOY_USER: ${{ secrets.PRODUCTION_USER }}
        run: |
          ssh -i ~/.ssh/deploy_key \
            "$DEPLOY_USER@$DEPLOY_HOST" \
            "/var/www/my-app/deploy.sh $GITHUB_SHA"

      - name: Verify production
        env:
          PRODUCTION_URL: ${{ vars.PRODUCTION_URL }}
        run: |
          curl --fail --silent --show-error \
            --retry 10 \
            --retry-delay 5 \
            --retry-connrefused \
            "$PRODUCTION_URL/health"
```

Important implementation notes:

* This example assumes the application build generates a `dist/` directory.
* The server must have the deployment script and required runtime installed.
* The staging and production environments must have their corresponding secrets and variables configured.
* The application must expose a health endpoint at `/health`.
* The workflow uses the commit SHA as the release identifier.
* The production environment must be configured with required reviewers if manual approval is desired.
* The example uses the same release artifact for staging and production, avoiding differences caused by rebuilding between environments.

For a direct Node.js application without a build output directory, adjust the packaging step to include the necessary source files instead.

# 🗁 Understand GitHub Environments

GitHub Environments provide environment-specific configuration and deployment protection.

Create two environments in repository settings:

```text
staging
production
```

Configure the staging environment:

* Add staging-specific secrets.
* Add the staging URL as a variable.
* Restrict deployment branches if appropriate.

Configure the production environment:

* Add production-specific secrets.
* Add the production URL as a variable.
* Configure required reviewers.
* Restrict deployment branches.
* Apply any required environment protection rules.

Example variables:

| Environment | Variable | Example |
|---|---|---|
| Staging | `STAGING_URL` | `https://staging.example.com` |
| Production | `PRODUCTION_URL` | `https://example.com` |

Environment secrets are available to jobs that reference the corresponding environment.

# 🗁 Configure Manual Production Approval

Continuous Delivery commonly requires a human approval before production deployment.

In GitHub:

1. Open repository Settings.
2. Select Environments.
3. Open the `production` environment.
4. Configure required reviewers.
5. Add authorized reviewers.
6. Save the protection rules.

The workflow job referencing:

```yaml
environment: production
```

will wait for the required approval before proceeding.

This creates a controlled release process:

```mermaid
flowchart TD
    A["Build Release"] --> B["Deploy to Staging"]
    B --> C["Run Staging Health Checks"]
    C --> D{"Staging Passed?"}
    D -->|No| E["Stop Deployment"]
    D -->|Yes| F["Request Production Approval"]
    F --> G{"Approved?"}
    G -->|No| H["Deployment Rejected"]
    G -->|Yes| I["Deploy Production"]
    I --> J["Production Health Check"]
    J --> K["Release Completed"]
```

# 🗁 Configure Application Health Checks

A deployment should not be considered successful merely because files were copied to the server.

The application must start and respond correctly.

For an Express application, a simple health endpoint might look like:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
});
```

For a production application, health checks should validate the components that matter to application availability.

Examples:

* HTTP server availability.
* Database connectivity.
* Required external service connectivity.
* Critical application dependencies.

A health check should be fast and reliable. Avoid making it perform expensive operations on every request.

Example deployment verification:

```bash
curl --fail --silent --show-error \
  --retry 10 \
  --retry-delay 5 \
  --retry-connrefused \
  https://example.com/health
```

The command fails if the endpoint does not return a successful HTTP status.

# 🗁 Configure a Systemd Application Service

A Node.js application can run as a systemd service.

Create:

```bash
sudo nano /etc/systemd/system/my-app.service
```

Example configuration:

```ini
[Unit]
Description=My Node.js Application
After=network.target

[Service]
Type=simple
User=app
Group=app
WorkingDirectory=/var/www/my-app/current
EnvironmentFile=/var/www/my-app/shared/.env
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Adjust the executable path, application entry point, user, and directories to match the server.

Create the application user if it does not already exist:

```bash
sudo useradd \
  --system \
  --create-home \
  --shell /usr/sbin/nologin \
  app
```

Grant the application user appropriate read and execute permissions for the release directory and required access to shared writable directories.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service:

```bash
sudo systemctl enable my-app
```

Start the service:

```bash
sudo systemctl start my-app
```

Check the service:

```bash
sudo systemctl status my-app
```

View logs:

```bash
sudo journalctl -u my-app -f
```

The deployment process must reload or restart the application after activating a new release.

For example, a server-side activation script could include:

```bash
sudo systemctl restart my-app
```

The deployment user should receive only the specific privileges required to perform this operation. Avoid granting unrestricted passwordless sudo access.

# 🗁 Understand Release Management

A release is a specific, identifiable version of an application.

Use unique release identifiers rather than overwriting the existing application directory.

Example:

```text
/var/www/my-app/
├── releases/
│   ├── 7f1a2b3/
│   ├── 8c4d5e6/
│   └── a9b8c7d/
├── shared/
│   ├── .env
│   └── uploads/
└── current -> releases/a9b8c7d/
```

The `current` symbolic link points to the active release.

This approach provides several benefits:

* Previous releases remain available.
* Rollback is easier.
* Deployments are traceable.
* Application files are isolated by version.
* Persistent data can be shared between releases.

Keep only a controlled number of previous releases to prevent unnecessary disk consumption.

# 🗁 Configure Rollback

Rollback restores a previously working application version when a new deployment fails.

For a release-based deployment, rollback can be performed by changing the `current` symbolic link.

Example:

```bash
APP_DIR="/var/www/my-app"
PREVIOUS_RELEASE="8c4d5e6"

ln -sfn \
  "$APP_DIR/releases/$PREVIOUS_RELEASE" \
  "$APP_DIR/current"

sudo systemctl restart my-app
```

Verify the application:

```bash
curl --fail https://example.com/health
```

For safer operation, use a dedicated rollback script that validates the target release, changes the symbolic link, restarts the service, and verifies application health.

Rollback considerations:

* Keep previous release directories available.
* Preserve shared application data.
* Verify the previous release before switching.
* Check database compatibility.
* Monitor application health after rollback.
* Record the reason for the rollback.

Application rollback does not automatically reverse database schema changes or external side effects. Database migrations should use backward-compatible changes and have a separate recovery strategy.

# 🗁 Configure Automated Rollback Considerations

A failed production health check should trigger an incident or recovery process.

A simplified recovery flow:

```mermaid
flowchart TD
    A["Deploy New Release"] --> B["Restart Application"]
    B --> C["Run Health Check"]
    C --> D{"Healthy?"}
    D -->|Yes| E["Mark Deployment Successful"]
    D -->|No| F["Collect Failure Information"]
    F --> G["Restore Previous Release"]
    G --> H["Restart Application"]
    H --> I["Verify Previous Release"]
    I --> J["Notify Operations Team"]
```

Automated rollback should be implemented carefully.

Before enabling it, determine:

* Which failures justify rollback.
* How the previous release is selected.
* Whether database changes are backward compatible.
* How rollback is verified.
* How operators are notified.
* What happens if rollback itself fails.

Do not automatically roll back based on a single transient health-check failure without an appropriate retry and verification policy.

# 🗁 Test the CD Pipeline

Push the workflow file:

```bash
git add .github/workflows/cd.yml
git commit -m "Add continuous delivery pipeline"
git push origin main
```

Trigger the workflow manually from the GitHub Actions interface or create a version tag:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
```

The workflow should:

* Build the application.
* Run automated tests.
* Generate the deployment artifact.
* Deploy the artifact to staging.
* Verify staging health.
* Wait for production approval.
* Deploy to production after approval.
* Verify production health.

Inspect the Actions tab to review job execution and deployment logs.

# 🗁 Troubleshoot Common CD Problems

**SSH authentication fails**

Possible causes:

* Incorrect private key.
* Incorrect deployment username.
* Public key missing from `authorized_keys`.
* Incorrect SSH file permissions.
* Incorrect server address.

Check the deployment user's SSH configuration and verify that the correct private key is stored in GitHub Secrets.

**SSH host verification fails**

Possible causes:

* Missing known-host entry.
* Incorrect host key.
* Server host key changed.
* Host key was collected from an untrusted source.

Verify the server's host-key fingerprint through a trusted channel and update the relevant secret only after verification.

**File transfer fails**

Possible causes:

* Insufficient directory permissions.
* Incorrect destination path.
* Missing `rsync`.
* Network connectivity problems.

Verify:

```bash
rsync --version

ls -ld /var/www/my-app/releases
```

Ensure the deployment user can write to the release directory.

**Application fails to start**

Possible causes:

* Missing dependencies.
* Incorrect runtime version.
* Invalid environment variables.
* Incorrect entry point.
* File permission problems.
* Port conflicts.

Inspect the service:

```bash
sudo systemctl status my-app
sudo journalctl -u my-app -n 100
```

**Health check fails**

Possible causes:

* Application is not running.
* Application startup takes longer than expected.
* Incorrect health endpoint.
* Reverse proxy configuration is incorrect.
* Database or external dependencies are unavailable.

Verify the application service, logs, endpoint, and dependencies.

**Production deployment waits indefinitely**

Possible causes:

* Required reviewer approval is pending.
* Deployment branch restrictions are not satisfied.
* Environment protection rules prevent deployment.

Inspect the production environment settings and workflow run status.

**Rollback fails**

Possible causes:

* Previous release directory is missing.
* Incorrect symbolic link.
* Service restart failure.
* Previous version is incompatible with current database changes.

Keep previous releases available and test rollback procedures regularly.

# 🗁 CD Security Best Practices

* Use dedicated deployment accounts.
* Prefer SSH key authentication.
* Verify SSH host keys.
* Store private keys in GitHub Secrets or environment secrets.
* Restrict deployment credentials to the required environment.
* Use least-privilege workflow token permissions.
* Protect production environments with approval rules.
* Restrict production deployment branches.
* Never deploy directly from untrusted pull request code.
* Keep application secrets outside release directories.
* Avoid logging credentials or sensitive configuration.
* Review third-party GitHub Actions before using them.
* Pin third-party actions to verified full commit SHAs where appropriate.
* Audit deployment access and release history.
* Use separate staging and production credentials.

# 🗁 CD Reliability Best Practices

* Deploy immutable, identifiable release artifacts.
* Promote the same validated artifact from staging to production.
* Keep persistent data outside release directories.
* Perform health checks after deployment.
* Retain previous working releases.
* Use backward-compatible database migrations.
* Monitor application logs and metrics.
* Define a rollback strategy before production deployment.
* Avoid overlapping deployments to the same environment.
* Use controlled production approvals.
* Test deployment and recovery procedures regularly.
* Keep deployment scripts version-controlled and reviewed.

# 🗁 Verification Checklist

* [ ] CI pipeline is working.
* [ ] Staging and production environments are identified.
* [ ] Deployment server is accessible.
* [ ] Dedicated deployment user is created.
* [ ] SSH key authentication is configured.
* [ ] SSH host keys are verified.
* [ ] GitHub Secrets are configured.
* [ ] GitHub environment variables are configured.
* [ ] Application deployment directory exists.
* [ ] Persistent data directories are configured.
* [ ] Deployment script is available.
* [ ] Application service is configured.
* [ ] CD workflow is created.
* [ ] Build artifact is generated.
* [ ] Staging deployment succeeds.
* [ ] Staging health check succeeds.
* [ ] Production approval is configured.
* [ ] Production deployment succeeds.
* [ ] Production health check succeeds.
* [ ] Previous releases are retained.
* [ ] Rollback procedure is documented and tested.
* [ ] Deployment logs and access permissions are reviewed.

# 🗁 Useful References

* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [GitHub Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
* [GitHub Deployment Protection Rules](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
* [GitHub Actions Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
* [GitHub Actions Artifacts](https://docs.github.com/en/actions/tutorials/store-and-share-data)
* [OpenSSH Documentation](https://www.openssh.com/manual.html)
* [rsync Documentation](https://rsync.samba.org/documentation.html)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)

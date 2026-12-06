# Docker Registry Authentication Failure

Docker registry authentication failures occur when Docker cannot authenticate with a container registry to pull, push, or access private container images.

A Docker registry stores and distributes container images. Registries may be public or private and can require authentication before allowing access to repositories.

Common registries include:

* Docker Hub.
* GitHub Container Registry (GHCR).
* Amazon Elastic Container Registry (ECR).
* Google Artifact Registry.
* Azure Container Registry (ACR).
* Self-hosted Docker Registry.

Common symptoms include:

* `docker login` fails.
* Docker cannot pull a private image.
* Docker cannot push an image.
* Authentication credentials are rejected.
* Access is denied despite successful login.
* Docker Compose cannot pull private images.
* Registry tokens expire.
* CI/CD pipelines fail during image operations.

Common causes include:

* Incorrect username or password.
* Expired access tokens.
* Missing personal access token permissions.
* Incorrect registry hostname.
* Missing repository permissions.
* Invalid credential-helper configuration.
* Expired cloud registry credentials.
* Incorrect CI/CD secrets.
* Network or proxy restrictions.
* Registry-side authorization policies.

This document explains how to diagnose and resolve Docker registry authentication failures securely.

# 🗁 Understand Docker Registry Authentication

Docker uses registry authentication to verify whether a user or service is allowed to access container images.

A typical authentication workflow is:

```mermaid
flowchart TD
    A["Docker Client"] --> B["docker login"]
    B --> C["Registry Authentication"]
    C --> D{"Credentials Valid?"}
    D -->|No| E["Authentication Failure"]
    D -->|Yes| F["Registry Issues Authentication Token"]
    F --> G["Docker Stores or Uses Credentials"]
    G --> H["Pull or Push Image"]
    H --> I{"Repository Access Allowed?"}
    I -->|No| J["Authorization Failure"]
    I -->|Yes| K["Image Operation Successful"]
```

Authentication and authorization are different:

* **Authentication:** Confirms the identity of the user or service.
* **Authorization:** Determines whether that identity has permission to access a repository or perform an operation.

A successful login does not necessarily mean that the account can pull or push every repository.

# 🗁 Identify the Registry

Before troubleshooting, identify which registry hosts the image.

Examples:

| Registry | Example image reference |
|---|---|
| Docker Hub | `nginx:latest` |
| Docker Hub namespace | `username/my-app:latest` |
| GitHub Container Registry | `ghcr.io/username/my-app:latest` |
| Amazon ECR | `123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest` |
| Google Artifact Registry | `us-docker.pkg.dev/project-id/repository/my-app:latest` |
| Azure Container Registry | `myregistry.azurecr.io/my-app:latest` |
| Self-hosted registry | `registry.example.com/my-app:latest` |

Inspect the image reference:

```bash
docker image inspect nginx:latest
```

For an image that is not available locally, inspect the Compose file or deployment configuration.

Example:

```yaml
services:
  app:
    image: ghcr.io/example-org/my-app:latest
```

The registry hostname is `ghcr.io`.

For Docker Hub images, the registry hostname is commonly omitted from the image reference.

# 🗁 Diagnose Docker Login Failures

A common error is:

```text
Error response from daemon:
Get "https://registry-1.docker.io/v2/":
unauthorized: authentication required
```

First, identify the registry:

```bash
docker login
```

For a specific registry:

```bash
docker login registry.example.com
```

Use the username prompt and enter the appropriate credential when requested.

For automation or non-interactive authentication, use standard input:

```bash
echo "$REGISTRY_TOKEN" | docker login registry.example.com \
  --username "$REGISTRY_USERNAME" \
  --password-stdin
```

This avoids placing the token directly in the command-line arguments.

Verify the login result before attempting the image operation.

Do not assume that a successful login grants access to every repository.

# 🗁 Fix Incorrect Username or Password

Authentication can fail when the username or password is incorrect.

Verify:

* The account username.
* The registry hostname.
* Whether the account uses a password or access token.
* Whether the credential has expired.
* Whether the account requires additional authentication.
* Whether the account is allowed to access the registry.

For Docker Hub, an access token may be required or preferable, particularly when two-factor authentication is enabled.

For other registries, follow their supported authentication mechanism.

Retry authentication:

```bash
docker logout registry.example.com
docker login registry.example.com
```

For Docker Hub:

```bash
docker logout
docker login
```

Use the correct credential for the registry being accessed.

# 🗁 Fix Docker Hub Authentication Problems

Docker Hub supports authentication through Docker credentials and access tokens.

Common causes include:

* Incorrect Docker Hub username.
* Invalid password.
* Expired or revoked access token.
* Two-factor authentication requirements.
* Account restrictions.
* Repository access limitations.
* Docker Hub rate limits.

Log in:

```bash
docker login
```

Use a Docker Hub personal access token when required.

For scripted authentication:

```bash
echo "$DOCKERHUB_TOKEN" | docker login \
  --username "$DOCKERHUB_USERNAME" \
  --password-stdin
```

Pull an image:

```bash
docker pull username/my-app:latest
```

Check the exact repository name and tag.

For public images, authentication may not be required for basic pulls, but Docker Hub can still enforce rate limits.

# 🗁 Fix GitHub Container Registry Authentication

GitHub Container Registry uses the `ghcr.io` hostname.

Example image:

```text
ghcr.io/username/my-app:latest
```

Authenticate using a GitHub personal access token with the required package permissions.

For pulling private packages, the token generally needs package read permission.

For publishing packages, the token needs package write permission and any additional required repository permissions.

Log in:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io \
  --username "$GITHUB_USERNAME" \
  --password-stdin
```

Pull an image:

```bash
docker pull ghcr.io/username/my-app:latest
```

Push an image:

```bash
docker push ghcr.io/username/my-app:latest
```

Check:

* Token validity.
* Token expiration.
* Package visibility.
* Package permissions.
* Repository access.
* Organization policies.
* Whether the package is linked to a repository with appropriate access.

A valid GitHub account token does not automatically grant access to every private container package.

# 🗁 Fix Amazon ECR Authentication

Amazon Elastic Container Registry (ECR) uses AWS credentials and registry-specific authentication tokens.

First, verify AWS CLI installation:

```bash
aws --version
```

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

Verify the AWS region and account ID.

Authenticate Docker with ECR:

```bash
aws ecr get-login-password --region us-east-1 |
docker login \
  --username AWS \
  --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com
```

Replace the example region and account ID with the actual registry details.

Pull an image:

```bash
docker pull \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
```

Push an image:

```bash
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
```

Common ECR permission requirements include:

* Permission to obtain an authorization token.
* Permission to download image layers.
* Permission to upload image layers.
* Permission to publish image manifests.
* Access to the target repository.

ECR authentication tokens are temporary. Authenticate again when the token expires.

# 🗁 Fix Google Artifact Registry Authentication

Google Artifact Registry supports Docker authentication through Google Cloud credentials.

Verify Google Cloud CLI:

```bash
gcloud --version
```

Check the active account:

```bash
gcloud auth list
```

Authenticate Docker for the required registry hostname:

```bash
gcloud auth configure-docker us-docker.pkg.dev
```

The command configures Docker to use the appropriate Google Cloud credential helper.

Pull an image:

```bash
docker pull \
  us-docker.pkg.dev/project-id/repository/my-app:latest
```

Push an image:

```bash
docker push \
  us-docker.pkg.dev/project-id/repository/my-app:latest
```

Check:

* Active Google Cloud account.
* Project ID.
* Repository name.
* Registry hostname.
* Required IAM permissions.
* Artifact Registry repository access.
* Credential-helper configuration.

The account needs the appropriate repository-level permissions for the intended operation.

# 🗁 Fix Azure Container Registry Authentication

Azure Container Registry (ACR) uses Azure identity and registry credentials.

Verify Azure CLI:

```bash
az --version
```

Check the active account:

```bash
az account show
```

Log in to Azure:

```bash
az login
```

Authenticate with the registry:

```bash
az acr login --name myregistry
```

The registry name is generally the name without the `.azurecr.io` suffix.

Pull an image:

```bash
docker pull myregistry.azurecr.io/my-app:latest
```

Push an image:

```bash
docker push myregistry.azurecr.io/my-app:latest
```

Check:

* Active Azure subscription.
* Registry name.
* Registry permissions.
* Entra ID or service-principal access.
* Network restrictions.
* Registry authentication configuration.

For production workloads, prefer an appropriately scoped managed identity or service principal rather than sharing administrator credentials.

# 🗁 Fix Private Registry Authentication

Private registries often require explicit authentication before image operations.

Authenticate:

```bash
docker login registry.example.com
```

Check the stored authentication configuration:

```bash
cat ~/.docker/config.json
```

This file may contain encoded credentials or references to credential helpers. Do not publish its contents or share it in diagnostic reports.

Inspect the registry configuration without exposing secrets:

```bash
docker info
```

Check:

* Registry hostname.
* TLS certificate validity.
* Username and credential.
* Repository permissions.
* Credential-helper configuration.
* Network connectivity.
* Registry availability.

Test the registry endpoint:

```bash
curl -I https://registry.example.com/v2/
```

A registry may return `401 Unauthorized` for an unauthenticated request. This can be normal behavior for a private registry and does not by itself indicate that the registry is unavailable.

# 🗁 Fix Authentication and Authorization Errors

Authentication and authorization errors require different troubleshooting approaches.

Common HTTP status codes:

| Status code | Meaning | Typical cause |
|---|---|---|
| `200` | Successful request | Access allowed |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Authenticated identity lacks permission |
| `404` | Not found | Repository or resource unavailable, or access is concealed |
| `429` | Too many requests | Registry rate limit |

When receiving `401 Unauthorized`:

1. Verify the registry hostname.
2. Check whether login is required.
3. Verify the username and token.
4. Check token expiration.
5. Authenticate again.

When receiving `403 Forbidden`:

1. Confirm the account identity.
2. Verify repository permissions.
3. Check token scopes.
4. Review organization or registry policies.
5. Confirm that the requested operation is permitted.

When receiving `404 Not Found`:

1. Verify the repository name.
2. Verify the image tag.
3. Confirm repository existence.
4. Check whether private repository access is available.

Do not interpret every `404` as proof that an image does not exist. Some registries conceal private resources from unauthorized users.

# 🗁 Fix Docker Credential Helper Problems

Docker can use credential helpers to store and retrieve registry credentials.

Inspect Docker configuration:

```bash
cat ~/.docker/config.json
```

Example configuration:

```json
{
  "credsStore": "secretservice"
}
```

A registry-specific credential helper may also be configured:

```json
{
  "credHelpers": {
    "registry.example.com": "secretservice"
  }
}
```

Common problems include:

* Credential helper is not installed.
* Helper executable is missing from `PATH`.
* Desktop credential storage is unavailable.
* Incorrect helper configuration.
* Credentials were removed from the operating-system keyring.
* Docker cannot access the configured secret store.

Check available helpers:

```bash
command -v docker-credential-secretservice
```

List Docker configuration files:

```bash
ls -la ~/.docker/
```

If a configured helper is unavailable, install and configure the appropriate helper for the operating system.

Avoid manually editing or deleting credential configuration unless the consequences are understood.

For a controlled reauthentication test:

```bash
docker logout registry.example.com
docker login registry.example.com
```

If the problem persists, inspect the helper and operating-system credential store.

# 🗁 Fix Expired Registry Tokens

Many registries issue temporary authentication tokens.

An expired token can cause image operations to fail even if the initial login was successful.

Typical symptoms include:

```text
unauthorized: authentication required
```

or:

```text
authentication token has expired
```

Resolution:

1. Identify the registry authentication mechanism.
2. Check the token's validity period.
3. Obtain a new token.
4. Authenticate again.
5. Retry the image operation.

Example for ECR:

```bash
aws ecr get-login-password --region us-east-1 |
docker login \
  --username AWS \
  --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com
```

Example for Docker Hub:

```bash
echo "$DOCKERHUB_TOKEN" | docker login \
  --username "$DOCKERHUB_USERNAME" \
  --password-stdin
```

For automated deployments, implement token renewal as part of the deployment workflow.

# 🗁 Fix Docker Compose Private Image Authentication

Docker Compose uses Docker's registry authentication configuration when pulling private images.

Example:

```yaml
services:
  app:
    image: registry.example.com/team/my-app:latest
```

Authenticate first:

```bash
docker login registry.example.com
```

Pull the image:

```bash
docker compose pull
```

Start the application:

```bash
docker compose up -d
```

If the pull fails, inspect the image reference:

```bash
docker compose config
```

Check:

* Registry hostname.
* Repository path.
* Image tag.
* Current Docker identity.
* Repository permissions.
* Token validity.
* Credential-helper availability.

Docker Compose does not automatically authenticate using arbitrary application environment variables. Registry authentication should be configured through Docker's supported credential mechanisms.

# 🗁 Fix Authentication in CI/CD Pipelines

CI/CD pipelines commonly fail when registry credentials are unavailable or incorrectly configured.

Common causes include:

* Missing pipeline secrets.
* Incorrect secret names.
* Expired tokens.
* Insufficient token permissions.
* Incorrect registry hostname.
* Authentication running after the pull or push operation.
* Credentials unavailable to the build job.
* Organization restrictions on token usage.

A generic shell-based pipeline example:

```bash
echo "$REGISTRY_TOKEN" | docker login registry.example.com \
  --username "$REGISTRY_USERNAME" \
  --password-stdin

docker build -t registry.example.com/team/my-app:latest .

docker push registry.example.com/team/my-app:latest
```

Configure the required values as protected CI/CD secrets:

```text
REGISTRY_USERNAME
REGISTRY_TOKEN
```

Do not hardcode credentials in pipeline YAML files or source code.

For GitHub Actions, an example workflow using the official login action is:

```yaml
name: Build and Push Image

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build image
        run: |
          docker build \
            -t ghcr.io/${{ github.repository }}/my-app:latest .

      - name: Push image
        run: |
          docker push \
            ghcr.io/${{ github.repository }}/my-app:latest
```

The workflow needs appropriate package permissions and registry access.

For production pipelines, review action versions, token permissions, package visibility, and repository policies.

# 🗁 Fix TLS Certificate Problems

Private registries may use TLS certificates issued by an internal certificate authority.

A common error is:

```text
x509: certificate signed by unknown authority
```

This indicates that Docker does not trust the certificate chain presented by the registry.

Check the registry certificate:

```bash
openssl s_client \
  -connect registry.example.com:443 \
  -servername registry.example.com
```

Check the system certificate store:

```bash
ls -l /etc/ssl/certs/
```

For Docker Engine on Linux, registry-specific certificates can be placed under:

```text
/etc/docker/certs.d/registry.example.com/
```

For example:

```text
/etc/docker/certs.d/registry.example.com/
└── ca.crt
```

Create the directory:

```bash
sudo mkdir -p /etc/docker/certs.d/registry.example.com
```

Copy the trusted CA certificate:

```bash
sudo cp company-ca.crt \
  /etc/docker/certs.d/registry.example.com/ca.crt
```

Restart Docker when required:

```bash
sudo systemctl restart docker
```

Retry authentication:

```bash
docker login registry.example.com
```

The certificate must be issued by a trusted authority and match the registry hostname.

Do not disable TLS verification as a routine workaround. Correct the certificate trust configuration instead.

# 🗁 Fix Registry Network Connectivity

Authentication may fail when Docker cannot reach the registry.

Test DNS resolution:

```bash
getent hosts registry.example.com
```

Test HTTPS connectivity:

```bash
curl -I https://registry.example.com/v2/
```

Check routing:

```bash
ip route
```

Check proxy configuration:

```bash
env | grep -i proxy
```

Inspect Docker daemon configuration:

```bash
sudo systemctl show docker --property=Environment
```

Check:

* DNS resolution.
* Firewall rules.
* Outbound HTTPS connectivity.
* Proxy configuration.
* TLS inspection by corporate network devices.
* Registry availability.
* Registry-specific network restrictions.

If Docker runs behind a corporate proxy, configure the Docker daemon's proxy settings separately from the shell's proxy environment.

# 🗁 Fix Docker Registry Rate Limits

A registry may reject requests when the client exceeds its request or pull limits.

Example:

```text
toomanyrequests: You have reached your unauthenticated pull rate limit
```

Possible causes:

* Too many unauthenticated image pulls.
* Shared network address used by multiple users.
* Repeated CI/CD image downloads.
* Excessive image-pull operations.

Resolution:

1. Authenticate with the registry.
2. Verify the applicable account limits.
3. Avoid unnecessary image pulls.
4. Use appropriate image caching.
5. Configure registry mirrors where supported.
6. Review CI/CD build frequency.

Example:

```bash
docker login
docker pull nginx:latest
```

Authentication may provide different limits depending on the registry's policies and account type.

# 🗁 Inspect Docker Authentication Configuration

Docker stores registry authentication settings in its client configuration directory.

Default configuration:

```text
~/.docker/config.json
```

Inspect the file:

```bash
ls -l ~/.docker/config.json
```

Read the configuration carefully:

```bash
cat ~/.docker/config.json
```

Possible configuration:

```json
{
  "auths": {
    "registry.example.com": {}
  },
  "credsStore": "secretservice"
}
```

An empty registry entry does not necessarily mean authentication is missing. Credentials may be stored externally through a credential helper.

Important considerations:

* Do not assume credentials are stored directly in `config.json`.
* Do not publish the file.
* Do not copy credentials into source control.
* Do not expose registry tokens in logs.
* Use the correct operating-system user when running Docker commands.

Running `docker login` as one user does not necessarily authenticate Docker commands executed by another user.

For example, credentials stored under a normal user's home directory may not be available when running Docker commands under `sudo`.

# 🗁 Troubleshooting Command Reference

| Command | Purpose |
|---|---|
| `docker login` | Authenticate with Docker Hub |
| `docker login registry.example.com` | Authenticate with a specific registry |
| `docker logout` | Remove Docker Hub credentials |
| `docker logout registry.example.com` | Remove credentials for a specific registry |
| `docker info` | Inspect Docker client and daemon information |
| `docker pull IMAGE` | Download an image |
| `docker push IMAGE` | Upload an image |
| `docker image ls` | List local images |
| `docker compose pull` | Pull Compose service images |
| `docker compose config` | Inspect resolved Compose configuration |
| `aws sts get-caller-identity` | Verify AWS identity |
| `gcloud auth list` | Inspect Google Cloud accounts |
| `az account show` | Inspect the active Azure account |
| `curl -I URL` | Test HTTP response headers |
| `getent hosts HOST` | Test hostname resolution |

# 🗁 Docker Registry Authentication Troubleshooting Workflow

```mermaid
flowchart TD
    A["Registry Operation Fails"] --> B["Identify Registry"]
    B --> C["Check Registry Hostname and Image"]
    C --> D["Run Docker Login"]
    D --> E{"Authentication Successful?"}
    E -->|No| F["Verify Username, Token and Expiration"]
    F --> G["Check Credential Helper and Network"]
    G --> D
    E -->|Yes| H["Retry Pull or Push"]
    H --> I{"Operation Successful?"}
    I -->|Yes| J["Verify Image and Deployment"]
    I -->|No| K["Inspect Registry Error"]
    K --> L{"Authentication or Authorization?"}
    L -->|Authentication| F
    L -->|Authorization| M["Check Repository Permissions and Token Scopes"]
    L -->|Network or TLS| N["Check DNS, Proxy and Certificates"]
    M --> H
    N --> H
```

# 🗁 Best Practices

* Use access tokens instead of account passwords where supported.
* Grant tokens only the permissions required for the task.
* Use short-lived credentials for automated deployments when possible.
* Prefer cloud-native identity mechanisms for cloud registries.
* Use Docker credential helpers to protect stored credentials.
* Never commit registry credentials to source control.
* Use `--password-stdin` for non-interactive authentication.
* Verify registry hostnames and image references.
* Rotate and revoke credentials according to organizational policy.
* Monitor token expiration.
* Configure CI/CD secrets securely.
* Avoid exposing credentials in build logs.
* Use trusted TLS certificates.
* Keep registry permissions separate for reading and publishing images.
* Use image tags and immutable digests for reliable deployments.
* Review registry audit logs when access failures remain unresolved.

# 🗁 Verification Checklist

After resolving a registry authentication failure, verify:

* [ ] The correct registry hostname is configured.
* [ ] The image repository and tag are correct.
* [ ] The registry account is valid.
* [ ] The access token or credential is valid.
* [ ] The required token permissions are present.
* [ ] Repository access is granted.
* [ ] Docker authentication succeeds.
* [ ] Credential helpers work correctly.
* [ ] TLS certificates are trusted.
* [ ] Registry network connectivity is available.
* [ ] Docker can pull the required image.
* [ ] Docker can push the required image when publishing.
* [ ] Docker Compose can access private images.
* [ ] CI/CD authentication works when applicable.
* [ ] Credentials are not exposed in configuration or logs.

# 🗁 Summary

Docker registry authentication failures occur when Docker cannot establish an authenticated and authorized connection to a container registry.

A reliable troubleshooting process is:

1. Identify the registry and verify the image reference.
2. Check Docker login status and credentials.
3. Verify token validity and permissions.
4. Distinguish authentication errors from authorization errors.
5. Inspect credential-helper configuration.
6. Verify TLS certificates and network connectivity.
7. Refresh temporary cloud registry tokens.
8. Correct CI/CD secret and permission configuration.
9. Retry the image pull or push operation.
10. Verify that the required image is available.

Secure registry authentication is essential for reliable container deployments, controlled image distribution, and automated CI/CD workflows.

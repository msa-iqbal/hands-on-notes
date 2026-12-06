# Build and Push Docker Images

Docker images package applications and their dependencies into portable, reusable artifacts. Once an image is built, it can be stored in a container registry and pulled by developers, CI/CD pipelines, or production servers.

A typical image delivery workflow includes:

* Preparing the application and its Dockerfile.
* Building an image with Docker.
* Applying meaningful image tags.
* Testing the image locally.
* Authenticating with a container registry.
* Pushing the image to the registry.
* Pulling and running the published image.

This guide explains how to build, tag, inspect, test, and publish Docker images using Docker CLI and Docker Compose.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Build Docker images from Dockerfiles.
* Use build contexts and `.dockerignore`.
* Apply image tags and version identifiers.
* Build images for different platforms.
* Inspect and test images locally.
* Authenticate with Docker Hub and private registries.
* Push and pull images.
* Configure registry authentication securely.
* Build and push images using Docker Compose.
* Automate image publishing in CI/CD pipelines.

# 🗁 Prerequisites

You should have:

* Docker Engine installed and running.
* Basic knowledge of Dockerfiles.
* An application that can be containerized.
* A Docker Hub account or access to another container registry.
* Basic knowledge of Git and terminal commands.

Check the Docker installation:

```bash
docker --version
docker info
```

# 🗁 Understand the Image Build Process

Docker builds images using a Dockerfile and a build context.

The Dockerfile contains instructions for constructing the image. The build context contains the files that Docker can access during the build.

```mermaid
flowchart TD
    A["Application Source Code"] --> B["Build Context"]
    C["Dockerfile"] --> D["Docker Build"]
    B --> D
    D --> E["Docker Image"]
    E --> F["Local Testing"]
    F --> G["Tag Image"]
    G --> H["Authenticate with Registry"]
    H --> I["Push Image"]
    I --> J["Container Registry"]
    J --> K["Pull Image"]
    K --> L["Run Container"]
```

The basic command is:

```bash
docker build -t image-name:tag .
```

Here:

* `docker build` starts the image build process.
* `-t` assigns a name and tag.
* `image-name:tag` identifies the resulting image.
* `.` specifies the current directory as the build context.

# 🗁 Prepare an Application

Create a sample Node.js application:

```bash
mkdir docker-image-demo
cd docker-image-demo
```

Initialize the project:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

Create `server.js`:

```javascript
const express = require("express");

const app = express();
const port = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    message: "Docker image is running successfully",
    environment: process.env.NODE_ENV || "development",
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy",
  });
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

Update `package.json` to define a start script:

```json
{
  "name": "docker-image-demo",
  "version": "1.0.0",
  "description": "Docker image build and push example",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

The dependency version shown is illustrative. The generated lockfile should be committed so the build uses a reproducible dependency resolution.

# 🗁 Create a Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY server.js ./

ENV NODE_ENV=production

EXPOSE 3000

CMD ["npm", "start"]
```

This Dockerfile:

* Uses a Node.js Alpine base image.
* Sets `/app` as the working directory.
* Copies dependency manifests first.
* Installs production dependencies using `npm ci`.
* Copies the application source.
* Sets the production environment.
* Documents the application port.
* Starts the application.

Make sure `package-lock.json` exists before running `npm ci`.

Generate it if necessary:

```bash
npm install
```

# 🗁 Create a .dockerignore File

Create `.dockerignore`:

```dockerignore
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
!.env.example
coverage
dist
Dockerfile*
compose*.yaml
README.md
```

The `.dockerignore` file prevents unnecessary files from entering the build context.

This helps:

* Reduce build context size.
* Improve build performance.
* Avoid copying local dependencies.
* Prevent accidental inclusion of credentials.
* Reduce unnecessary image contents.

Never rely on `.dockerignore` as the only protection for secrets. Avoid passing credentials into image builds or committing sensitive files to source control.

# 🗁 Build a Docker Image

Build the application image:

```bash
docker build -t docker-image-demo:1.0.0 .
```

The image is created locally.

List available images:

```bash
docker images
```

Or use:

```bash
docker image ls
```

Inspect the image:

```bash
docker image inspect docker-image-demo:1.0.0
```

The inspection output includes:

* Image ID.
* Repository tags.
* Image creation metadata.
* Operating system and architecture.
* Environment variables.
* Exposed ports.
* Entrypoint and command.
* Layer and configuration metadata.

# 🗁 Understand Build Context

The build context is the set of files available to Docker during an image build.

For example:

```bash
docker build -t my-app:1.0.0 .
```

The final `.` means the current directory is the build context.

You can specify another directory:

```bash
docker build -t my-app:1.0.0 ./application
```

You can also specify a different Dockerfile:

```bash
docker build \
  -f docker/production.Dockerfile \
  -t my-app:1.0.0 \
  .
```

The Dockerfile path and build context are separate concepts.

The build context determines which files can be accessed by `COPY` and `ADD` instructions.

# 🗁 Use Docker Build Cache

Docker caches build steps to avoid repeating unchanged work.

Consider:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

CMD ["npm", "start"]
```

Dependency installation is placed before application source copying.

When only application source files change, Docker can reuse the dependency installation layer.

This reduces build time.

Avoid placing frequently changing files before expensive build steps unless necessary.

# 🗁 Build with a Specific Tag

An image tag identifies a particular image reference.

Build an image with a version tag:

```bash
docker build -t my-app:1.0.0 .
```

Build another tag:

```bash
docker build -t my-app:latest .
```

List the image tags:

```bash
docker image ls my-app
```

The `latest` tag is only a conventional tag name. Docker does not automatically guarantee that it represents the newest version.

Use explicit version tags for deployment and reproducibility.

# 🗁 Tag an Existing Image

You do not need to rebuild an image to assign another tag.

Use `docker image tag`:

```bash
docker image tag \
  docker-image-demo:1.0.0 \
  my-app:1.0.0
```

Create a latest tag:

```bash
docker image tag \
  docker-image-demo:1.0.0 \
  my-app:latest
```

Verify the tags:

```bash
docker image ls
```

Multiple tags can refer to the same underlying image ID.

# 🗁 Understand Registry Image Naming

A registry image reference generally follows this structure:

```text
REGISTRY/USERNAME/IMAGE_NAME:TAG
```

For example:

```text
docker.io/myusername/my-app:1.0.0
```

Components:

| Component | Example | Description |
|---|---|---|
| Registry | `docker.io` | Registry hostname |
| Namespace | `myusername` | User or organization |
| Image name | `my-app` | Repository name |
| Tag | `1.0.0` | Image version identifier |

For Docker Hub, the registry hostname can be omitted in common references:

```text
myusername/my-app:1.0.0
```

For other registries, include the appropriate hostname:

```text
ghcr.io/myorganization/my-app:1.0.0
```

```text
registry.example.com/team/my-app:1.0.0
```

# 🗁 Authenticate with Docker Hub

Authenticate:

```bash
docker login
```

Docker prompts for credentials or uses the configured authentication flow.

For automated environments, use a Docker Hub access token rather than an account password.

You can authenticate with a username and token:

```bash
echo "$DOCKERHUB_TOKEN" | docker login \
  --username "$DOCKERHUB_USERNAME" \
  --password-stdin
```

Store the credentials in a secure secret manager or CI/CD secret store.

Do not place tokens directly in scripts, Dockerfiles, Git repositories, or command history.

# 🗁 Tag an Image for Docker Hub

Suppose your Docker Hub username is `myusername`.

Build the image with its registry-qualified name:

```bash
docker build \
  -t myusername/my-app:1.0.0 \
  .
```

Alternatively, tag an existing image:

```bash
docker image tag \
  docker-image-demo:1.0.0 \
  myusername/my-app:1.0.0
```

Create a latest tag if your release policy uses one:

```bash
docker image tag \
  myusername/my-app:1.0.0 \
  myusername/my-app:latest
```

Verify:

```bash
docker image ls myusername/my-app
```

# 🗁 Push an Image to Docker Hub

Push the versioned image:

```bash
docker push myusername/my-app:1.0.0
```

Push the latest tag:

```bash
docker push myusername/my-app:latest
```

Docker uploads the image layers and manifest to Docker Hub.

The repository must exist or the authenticated account must have permission to create it, depending on the registry's behavior and account configuration.

# 🗁 Pull an Image from Docker Hub

Pull the published image:

```bash
docker pull myusername/my-app:1.0.0
```

List local images:

```bash
docker image ls
```

Run the image:

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  myusername/my-app:1.0.0
```

Test the application:

```bash
curl http://localhost:3000
```

Check the health endpoint:

```bash
curl http://localhost:3000/health
```

Check container logs:

```bash
docker logs my-app
```

# 🗁 Build and Push in One Workflow

The following commands represent a complete local publishing workflow.

Set variables:

```bash
DOCKERHUB_USERNAME="myusername"
IMAGE_NAME="my-app"
IMAGE_TAG="1.0.0"
```

Build:

```bash
docker build \
  -t "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG" \
  .
```

Authenticate:

```bash
docker login
```

Push:

```bash
docker push "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
```

Pull:

```bash
docker pull "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
```

Run:

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  "$DOCKERHUB_USERNAME/$IMAGE_NAME:$IMAGE_TAG"
```

For production automation, use a script that validates required variables and obtains credentials from a secure environment.

# 🗁 Push Images to GitHub Container Registry

GitHub Container Registry (GHCR) hosts container images under GitHub accounts and organizations.

Its hostname is:

```text
ghcr.io
```

Authenticate with a GitHub token that has the required package permissions:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io \
  --username "$GITHUB_USERNAME" \
  --password-stdin
```

Build an image:

```bash
docker build \
  -t ghcr.io/myorganization/my-app:1.0.0 \
  .
```

Push:

```bash
docker push ghcr.io/myorganization/my-app:1.0.0
```

Pull:

```bash
docker pull ghcr.io/myorganization/my-app:1.0.0
```

The token must have appropriate package permissions. For private packages, users and automation also need the corresponding access rights.

# 🗁 Push Images to a Private Registry

A private registry stores images for internal applications or restricted distribution.

Assume the registry is available at:

```text
registry.example.com
```

Authenticate:

```bash
docker login registry.example.com
```

Build the image:

```bash
docker build \
  -t registry.example.com/team/my-app:1.0.0 \
  .
```

Push:

```bash
docker push registry.example.com/team/my-app:1.0.0
```

Pull:

```bash
docker pull registry.example.com/team/my-app:1.0.0
```

Run:

```bash
docker run -d \
  --name private-app \
  -p 3000:3000 \
  registry.example.com/team/my-app:1.0.0
```

The registry must be reachable from the Docker client, and the user must have the appropriate repository permissions.

Use TLS for registry communication. Avoid configuring insecure registries except in controlled development environments where the risks are understood.

# 🗁 Build Multi-Platform Images

A Docker image built on one architecture may not run natively on another architecture.

For example:

* `linux/amd64` is commonly used on x86-64 servers.
* `linux/arm64` is commonly used on ARM64 systems.

Docker Buildx supports multi-platform builds.

Inspect available builders:

```bash
docker buildx ls
```

Create and use a builder if necessary:

```bash
docker buildx create \
  --name multiarch-builder \
  --use
```

Inspect the builder:

```bash
docker buildx inspect --bootstrap
```

Build and push a multi-platform image:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myusername/my-app:1.0.0 \
  --push \
  .
```

The `--push` option publishes the resulting multi-platform image directly to the registry.

A multi-platform build does not necessarily produce a locally runnable image in the classic Docker image store. To load a single-platform result locally, use `--load` where supported.

Build only for the current platform:

```bash
docker buildx build \
  --platform linux/amd64 \
  -t my-app:1.0.0 \
  --load \
  .
```

# 🗁 Use Docker Compose to Build an Image

Docker Compose can build images from a Dockerfile.

Create `compose.yaml`:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: my-app:1.0.0
    ports:
      - "3000:3000"
```

Build the image:

```bash
docker compose build
```

Build and start the application:

```bash
docker compose up -d --build
```

List the services:

```bash
docker compose ps
```

Inspect local images:

```bash
docker image ls my-app
```

# 🗁 Push Images with Docker Compose

Compose can push images that have registry-qualified image names.

Example `compose.yaml`:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: myusername/my-app:1.0.0
    ports:
      - "3000:3000"
```

Authenticate with the registry:

```bash
docker login
```

Build the image:

```bash
docker compose build
```

Push it:

```bash
docker compose push
```

The `image` field must identify the target registry and repository correctly.

For GHCR or a private registry, use the corresponding fully qualified image name and authentication flow.

# 🗁 Use Docker Build Arguments

Build arguments provide values during image construction.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

ARG APP_VERSION=development

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY server.js ./

LABEL org.opencontainers.image.version=$APP_VERSION

EXPOSE 3000

CMD ["npm", "start"]
```

Build with a custom argument:

```bash
docker build \
  --build-arg APP_VERSION=1.0.0 \
  -t my-app:1.0.0 \
  .
```

Build arguments are useful for non-sensitive build-time configuration.

Do not pass passwords, API tokens, private keys, or other secrets through build arguments. Build arguments can be exposed through build metadata, logs, or image history.

Use BuildKit secret mounts for sensitive build-time data.

# 🗁 Use BuildKit Secrets

BuildKit supports temporary secret mounts during image builds.

Example Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci --omit=dev

COPY server.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

Build using a local secret file:

```bash
docker build \
  --secret id=npmrc,src="$HOME/.npmrc" \
  -t my-app:1.0.0 \
  .
```

The secret is mounted for the relevant build instruction rather than copied into a normal image layer.

Use this approach when a build needs access to private package registries or other sensitive resources.

# 🗁 Generate Image Metadata Labels

OCI image labels provide metadata about the image.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

LABEL org.opencontainers.image.title="My Application"
LABEL org.opencontainers.image.description="Node.js application"
LABEL org.opencontainers.image.version="1.0.0"
LABEL org.opencontainers.image.source="https://github.com/myorganization/my-app"
LABEL org.opencontainers.image.licenses="MIT"

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY server.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

Inspect image labels:

```bash
docker image inspect \
  --format '{{json .Config.Labels}}' \
  my-app:1.0.0
```

Labels help identify image ownership, source code, version, and other metadata.

# 🗁 Verify Image Integrity with Digests

Image tags are mutable references. A registry digest identifies a specific image manifest or index by content.

Inspect repository digests:

```bash
docker image inspect \
  --format '{{json .RepoDigests}}' \
  myusername/my-app:1.0.0
```

Inspect a remote image manifest:

```bash
docker manifest inspect \
  myusername/my-app:1.0.0
```

A digest reference looks like:

```text
myusername/my-app@sha256:IMAGE_DIGEST
```

Pull by digest:

```bash
docker pull \
  myusername/my-app@sha256:IMAGE_DIGEST
```

Use the actual digest returned by the registry.

Digest pinning is useful when deployments must reference an exact image artifact rather than a mutable tag.

# 🗁 Automate Build and Push with GitHub Actions

A CI/CD pipeline can build and publish an image whenever code is pushed to the main branch.

Create:

```text
.github/workflows/docker-publish.yml
```

Example workflow:

```yaml
name: Build and Push Docker Image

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
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract image metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

This workflow:

* Checks out the repository.
* Configures Docker Buildx.
* Authenticates with GHCR.
* Generates image tags and metadata.
* Builds and pushes the image.

The repository's GitHub Actions permissions and package visibility settings must allow the workflow to publish the package.

For production pipelines, review third-party action versions, pin actions to verified commit SHAs where required by organizational policy, and use protected environments for sensitive releases.

# 🗁 Tagging Strategies

A consistent image-tagging strategy improves deployment reliability and traceability.

Common strategies include:

| Tag Strategy | Example | Purpose |
|---|---|---|
| Semantic version | `1.2.0` | Application release |
| Major version | `1` | Track compatible major releases |
| Git commit | `a1b2c3d` | Identify exact source revision |
| Branch | `main` | Identify a branch build |
| Environment | `staging` | Identify an environment-specific image |
| Latest | `latest` | Conventional default reference |

A production image can use multiple tags:

```bash
docker build \
  -t myusername/my-app:1.2.0 \
  -t myusername/my-app:latest \
  .
```

Push both:

```bash
docker push myusername/my-app:1.2.0

docker push myusername/my-app:latest
```

For deployment automation, prefer immutable release identifiers such as semantic versions combined with commit identifiers or registry digests.

Avoid relying exclusively on `latest` for production deployments.

# 🗁 Troubleshoot Image Build and Push Problems

**1. Docker cannot find the Dockerfile**

Example error:

```text
failed to read dockerfile: open Dockerfile: no such file or directory
```

Check the current directory:

```bash
pwd
ls -la
```

Specify the Dockerfile path:

```bash
docker build \
  -f docker/Dockerfile \
  -t my-app:1.0.0 \
  .
```

**2. Build context is too large**

Possible causes:

* `node_modules` is included.
* Git history is included.
* Build artifacts are included.
* Large local files are included unnecessarily.

Create or update `.dockerignore`.

Inspect the build output and reduce the context to the files actually required.

**3. Authentication failed**

Example:

```text
unauthorized: authentication required
```

Check registry authentication:

```bash
docker login
```

For Docker Hub, use the correct username and access token.

For GHCR, verify the token's package permissions and repository access.

**4. Repository permission denied**

Example:

```text
denied: requested access to the resource is denied
```

Check:

* Registry hostname.
* Namespace or organization.
* Repository name.
* User permissions.
* Package permissions.
* Repository visibility and policy.

Verify the full image reference before pushing.

**5. Image tag does not exist**

Example:

```text
An image does not exist locally with the tag
```

List local images:

```bash
docker image ls
```

Create the required tag:

```bash
docker image tag \
  docker-image-demo:1.0.0 \
  myusername/my-app:1.0.0
```

Push again:

```bash
docker push myusername/my-app:1.0.0
```

**6. Push fails because the registry cannot be reached**

Check network connectivity:

```bash
curl -I https://registry-1.docker.io
```

For a private registry:

```bash
curl -I https://registry.example.com
```

Investigate DNS, proxy, firewall, TLS, and registry availability.

**7. Platform mismatch**

Example:

```text
no matching manifest for linux/arm64
```

Inspect the available platforms:

```bash
docker buildx imagetools inspect myusername/my-app:1.0.0
```

Build and publish the required platform:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myusername/my-app:1.0.0 \
  --push \
  .
```

**8. Image build succeeds but container exits**

Inspect container status:

```bash
docker ps -a
```

Read logs:

```bash
docker logs my-app
```

Inspect the image configuration:

```bash
docker image inspect myusername/my-app:1.0.0
```

Verify:

* The application start command.
* Required environment variables.
* Runtime dependencies.
* Application listening address.
* File permissions.
* Required external services.

# 🗁 Image Management Commands

Build an image:

```bash
docker build -t my-app:1.0.0 .
```

Build without using the cache:

```bash
docker build --no-cache -t my-app:1.0.0 .
```

List images:

```bash
docker image ls
```

Inspect an image:

```bash
docker image inspect my-app:1.0.0
```

Tag an image:

```bash
docker image tag my-app:1.0.0 myusername/my-app:1.0.0
```

Log in to a registry:

```bash
docker login
```

Push an image:

```bash
docker push myusername/my-app:1.0.0
```

Pull an image:

```bash
docker pull myusername/my-app:1.0.0
```

Remove a local image:

```bash
docker image rm my-app:1.0.0
```

Inspect a remote manifest:

```bash
docker manifest inspect myusername/my-app:1.0.0
```

Inspect multi-platform image metadata:

```bash
docker buildx imagetools inspect myusername/my-app:1.0.0
```

# 🗁 Best Practices

* Use small and appropriate base images.
* Prefer trusted and maintained base images.
* Pin base image versions instead of relying on floating tags.
* Use `.dockerignore` to reduce the build context.
* Copy dependency manifests before frequently changing source files.
* Use lockfiles and reproducible dependency installation.
* Run applications as non-root users when practical.
* Avoid embedding credentials in Dockerfiles or image layers.
* Use BuildKit secret mounts for sensitive build-time data.
* Tag images with explicit release versions.
* Include source and version metadata labels.
* Test images before publishing them.
* Scan images for known vulnerabilities.
* Publish only to registries where the account has appropriate permissions.
* Use TLS for registry communication.
* Prefer immutable image references for production deployment.
* Use multi-platform builds when supporting multiple architectures.
* Automate image publishing through CI/CD.
* Protect registry credentials using secret management.
* Keep a consistent image retention and cleanup policy.

# 🗁 Complete Build and Push Workflow

```mermaid
flowchart TD
    A["Commit Application Code"] --> B["Prepare Dockerfile"]
    B --> C["Prepare .dockerignore"]
    C --> D["Build Docker Image"]
    D --> E["Inspect Image"]
    E --> F["Run Local Tests"]
    F --> G{"Tests Passed?"}
    G -->|No| H["Fix Application or Dockerfile"]
    H --> D
    G -->|Yes| I["Apply Release Tags"]
    I --> J["Authenticate with Registry"]
    J --> K["Push Image"]
    K --> L["Verify Registry Manifest"]
    L --> M["Pull Published Image"]
    M --> N["Deploy Image"]
```

# 🗁 Summary

Docker image publishing turns application source code into a distributable artifact that can be reused across development, testing, and production environments.

The process begins with a Dockerfile and build context. Docker creates an image, which can be inspected and tested locally before being tagged with a registry-qualified name.

After authenticating with Docker Hub, GHCR, or a private registry, the image can be pushed and made available to other systems.

For reliable production workflows, use reproducible builds, explicit version tags, secure credential management, image verification, and automated CI/CD pipelines.

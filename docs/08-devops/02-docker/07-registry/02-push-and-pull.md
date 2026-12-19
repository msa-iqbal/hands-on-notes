# Pushing and Pulling Container Images

Docker provides commands for uploading container images to registries and downloading images from them.

The two fundamental operations are:

* **Push:** Upload a local image to a container registry.
* **Pull:** Download an image from a container registry to a local environment.

These operations connect development environments, CI/CD pipelines, and production servers.

# 🗁 Understanding Image Distribution

A typical image distribution workflow looks like this:

```mermaid
flowchart TD
    A["Application Source Code"] --> B["Build Docker Image"]
    B --> C["Tag Image"]
    C --> D["Push to Registry"]
    D --> E["Registry Repository"]
    E --> F["Pull Image"]
    F --> G["Run Container"]
```

For example, a developer builds an application image, publishes it to a private registry, and a production server pulls that image to deploy the application.

# 🗁 Building an Image Before Pushing

Before pushing an image, build it locally.

Example project:

```text
my-app/
├── Dockerfile
├── package.json
└── src/
    └── server.js
```

Build the image:

```bash
docker build -t my-app:1.0.0 .
```

Verify that the image exists:

```bash
docker images
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID       SIZE
my-app       1.0.0     a1b2c3d4e5f6   180MB
```

The image is now available locally but has not yet been uploaded to a registry.

# 🗁 Understanding Image Tags

An image tag identifies a particular image reference within a repository.

Example:

```text
my-app:1.0.0
```

Components:

* `my-app`: Repository name.
* `1.0.0`: Image tag.

A registry-qualified image reference includes the registry hostname and usually a namespace:

```text
docker.io/myusername/my-app:1.0.0
```

A production image might use:

```text
registry.example.com/company/my-app:1.0.0
```

Tags make it easier to organize application releases.

Common tagging conventions include:

| Tag | Purpose |
|---|---|
| `1.0.0` | Specific release |
| `1.1.0` | New minor release |
| `2.0.0` | Major release |
| `latest` | Conventional default tag |
| `staging` | Staging deployment |
| `production` | Production deployment |
| `2026.11.29` | Date-based release |

The `latest` tag is not automatically the newest image. It is simply a tag that can be assigned to any image.

For reproducible production deployments, use explicit version tags or image digests.

# 🗁 Tagging an Image for a Registry

Docker requires the image reference to include the target registry repository before it can be pushed.

Suppose the local image is:

```text
my-app:1.0.0
```

Create a registry-qualified tag:

```bash
docker tag \
  my-app:1.0.0 \
  docker.io/myusername/my-app:1.0.0
```

The command does not rebuild the image or duplicate its underlying layers. It creates another local reference to the same image content.

Verify the tags:

```bash
docker images
```

Example output:

```text
REPOSITORY                  TAG       IMAGE ID
my-app                      1.0.0     a1b2c3d4e5f6
myusername/my-app           1.0.0     a1b2c3d4e5f6
```

The same image now has two references.

# 🗁 Logging In to a Registry

Private registries require authentication before pushing or pulling protected images.

Log in to Docker Hub:

```bash
docker login
```

Log in to a specific registry:

```bash
docker login registry.example.com
```

Specify a username:

```bash
docker login \
  --username myusername \
  registry.example.com
```

Docker prompts for the password or access token.

For CI/CD automation, use a registry access token or another supported non-interactive credential mechanism rather than embedding passwords in scripts.

Log out when necessary:

```bash
docker logout
```

For a specific registry:

```bash
docker logout registry.example.com
```

# 🗁 Pushing an Image

The `docker push` command uploads a local image to a registry.

General syntax:

```bash
docker push REGISTRY/NAMESPACE/REPOSITORY:TAG
```

Example:

```bash
docker push docker.io/myusername/my-app:1.0.0
```

For a private registry:

```bash
docker push registry.example.com/company/my-app:1.0.0
```

Docker uploads the image manifest and required image layers.

If some layers already exist in the target repository, Docker can reuse them instead of uploading identical content again.

Example output:

```text
The push refers to repository [docker.io/myusername/my-app]
a1b2c3d4e5f6: Pushed
b2c3d4e5f6a1: Pushed
c3d4e5f6a1b2: Layer already exists
1.0.0: digest: sha256:... size: ...
```

The resulting digest identifies the published image manifest.

# 🗁 Pushing Multiple Tags

A single image can be published with multiple tags.

Create additional tags:

```bash
docker tag \
  my-app:1.0.0 \
  docker.io/myusername/my-app:latest
```

Push the versioned image:

```bash
docker push docker.io/myusername/my-app:1.0.0
```

Push the latest tag:

```bash
docker push docker.io/myusername/my-app:latest
```

Both tags can point to the same image content.

For release management, version-specific tags should remain the primary references used by deployment systems.

# 🗁 Pulling an Image

The `docker pull` command downloads an image from a registry.

General syntax:

```bash
docker pull IMAGE_NAME:TAG
```

Pull an image from Docker Hub:

```bash
docker pull nginx:1.27
```

Pull a private application image:

```bash
docker pull docker.io/myusername/my-app:1.0.0
```

Pull from a private registry:

```bash
docker pull registry.example.com/company/my-app:1.0.0
```

After pulling, verify the image:

```bash
docker images
```

Docker downloads the image manifest and any missing layers required by the local image store.

# 🗁 Running a Pulled Image

After downloading an image, create a container from it.

Example:

```bash
docker run -d \
  --name my-app \
  -p 3000:3000 \
  docker.io/myusername/my-app:1.0.0
```

Inspect the container:

```bash
docker ps
```

View application logs:

```bash
docker logs my-app
```

Stop the container:

```bash
docker stop my-app
```

Remove the container:

```bash
docker rm my-app
```

The pulled image remains available locally unless it is explicitly removed.

# 🗁 Pulling a Specific Image Digest

Tags are mutable references. A tag can be reassigned to a different image.

A digest provides a content-addressed reference to a specific manifest.

Example:

```bash
docker pull \
  nginx@sha256:REPLACE_WITH_ACTUAL_DIGEST
```

The digest must be a real digest published by the registry.

Inspect image digests:

```bash
docker images --digests
```

A digest-based reference is useful when deployments must use an exact image artifact.

# 🗁 Pulling the Latest Image

To pull the image associated with the `latest` tag:

```bash
docker pull nginx:latest
```

If the tag is omitted:

```bash
docker pull nginx
```

Docker normally treats the omitted tag as `latest`.

However, `latest` does not guarantee that an image is the newest release. It only identifies whichever image the registry currently associates with that tag.

For production, explicit version tags or digests provide better deployment predictability.

# 🗁 Image Inspection

The `docker inspect` command displays detailed image metadata.

Example:

```bash
docker image inspect nginx:1.27
```

Display selected information:

```bash
docker image inspect \
  --format='{{.Id}}' \
  nginx:1.27
```

Display repository tags:

```bash
docker image inspect \
  --format='{{json .RepoTags}}' \
  nginx:1.27
```

Display repository digests:

```bash
docker image inspect \
  --format='{{json .RepoDigests}}' \
  nginx:1.27
```

These commands help verify which image was downloaded and how it is referenced.

# 🗁 Removing Local Images

The `docker rmi` command removes local image references.

Example:

```bash
docker rmi my-app:1.0.0
```

Remove a registry-qualified reference:

```bash
docker rmi docker.io/myusername/my-app:1.0.0
```

Remove an image by ID:

```bash
docker rmi a1b2c3d4e5f6
```

An image cannot normally be removed while it is referenced by an existing container unless the container is removed or other conditions are addressed.

Removing a local image does not delete the corresponding image from the remote registry.

# 🗁 Push and Pull in CI/CD Pipelines

CI/CD pipelines commonly automate image publishing and deployment.

A simplified workflow:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI Pipeline Starts"]
    B --> C["Build Docker Image"]
    C --> D["Run Tests"]
    D --> E{"Tests Passed?"}
    E -->|No| F["Fail Pipeline"]
    E -->|Yes| G["Tag Image"]
    G --> H["Authenticate Registry"]
    H --> I["Push Image"]
    I --> J["Deployment Pipeline"]
    J --> K["Pull Image"]
    K --> L["Deploy Container"]
```

Example shell commands:

```bash
# Build
docker build -t my-app:1.0.0 .

# Tag
docker tag \
  my-app:1.0.0 \
  registry.example.com/company/my-app:1.0.0

# Authenticate
docker login registry.example.com

# Push
docker push \
  registry.example.com/company/my-app:1.0.0
```

A deployment environment can then execute:

```bash
docker pull registry.example.com/company/my-app:1.0.0
```

In a real CI/CD pipeline, credentials should be provided through the platform's protected secret or workload identity mechanism.

# 🗁 Using Docker Compose with Registry Images

Docker Compose can pull images directly from a registry.

Example:

```yaml
services:
  app:
    image: registry.example.com/company/my-app:1.0.0
    restart: unless-stopped
    ports:
      - "3000:3000"
```

Pull the configured image:

```bash
docker compose pull
```

Start the services:

```bash
docker compose up -d
```

Alternatively, pull and start in one operation:

```bash
docker compose up -d --pull always
```

The `--pull always` option instructs Compose to attempt to pull the configured image before starting the service.

For deployment environments, use explicit image versions or digests so that updates are intentional and traceable.

# 🗁 Common Push and Pull Errors

**Denied: requested access to the resource is denied**

Possible causes:

* Incorrect registry username.
* Missing repository permissions.
* Incorrect image namespace.
* Authentication failure.

Solutions:

```bash
docker login
docker image ls
docker push docker.io/myusername/my-app:1.0.0
```

Verify that the account has permission to publish to the target repository.

**Repository does not exist**

Possible causes:

* Incorrect repository name.
* Incorrect namespace.
* Repository has not been created.
* Registry-specific repository creation requirements.

Verify the image reference and registry configuration.

**No basic auth credentials**

Possible causes:

* Docker is not authenticated.
* Credentials were not configured in the CI/CD environment.
* The wrong registry hostname was used during login.

Authenticate against the exact registry hostname used in the image reference.

**Manifest unknown**

Possible causes:

* The requested tag does not exist.
* The image was not pushed successfully.
* The repository or image reference is incorrect.

Verify the available tags in the registry.

**Network timeout**

Possible causes:

* DNS resolution problems.
* Registry connectivity problems.
* Firewall restrictions.
* Proxy configuration problems.

Check network connectivity and registry availability.

# 🗁 Practical Example: Publishing a Node.js Application

Assume a Node.js application has the following Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "src/server.js"]
```

Build the image:

```bash
docker build -t node-api:1.0.0 .
```

Tag it for Docker Hub:

```bash
docker tag \
  node-api:1.0.0 \
  docker.io/myusername/node-api:1.0.0
```

Authenticate:

```bash
docker login
```

Push the image:

```bash
docker push docker.io/myusername/node-api:1.0.0
```

On the production server, pull the image:

```bash
docker pull docker.io/myusername/node-api:1.0.0
```

Run the application:

```bash
docker run -d \
  --name node-api \
  --restart unless-stopped \
  -p 3000:3000 \
  docker.io/myusername/node-api:1.0.0
```

Verify the deployment:

```bash
docker ps
docker logs node-api
```

This workflow demonstrates how an image built on one machine can be distributed and executed on another machine through a container registry.

# 🗁 Best Practices

* Use meaningful repository names.
* Tag images with explicit application versions.
* Avoid relying on `latest` for production deployments.
* Authenticate before accessing private repositories.
* Use access tokens or short-lived credentials for automation.
* Never expose registry credentials in pipeline logs.
* Scan images before publishing them.
* Use image digests when exact artifact identity is required.
* Keep production and development images appropriately separated.
* Remove obsolete local images to manage storage.
* Configure registry retention and cleanup policies.
* Verify published images before deploying them.

# 🗁 Summary

Pushing and pulling are fundamental container image distribution operations.

Important commands:

| Command | Purpose |
|---|---|
| `docker build` | Build an image |
| `docker tag` | Create another image reference |
| `docker login` | Authenticate with a registry |
| `docker push` | Upload an image |
| `docker pull` | Download an image |
| `docker images` | List local images |
| `docker image inspect` | Inspect image metadata |
| `docker rmi` | Remove a local image reference |
| `docker logout` | Remove registry login credentials |

A complete container deployment workflow builds an image, assigns a versioned registry reference, publishes it, and pulls the same artifact into the target environment.

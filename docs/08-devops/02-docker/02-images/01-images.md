# Docker Images

A Docker image is a read-only, immutable template used to create Docker containers.

It contains everything required to run an application, including:

* Application source code.
* Runtime environment.
* System libraries.
* Application dependencies.
* Configuration files.
* Startup instructions.
* Filesystem layers.

Docker images make application deployment consistent across development, testing, staging, and production environments.

For example, a Node.js application can be packaged into an image and executed on different machines without manually installing Node.js and its dependencies on each machine.

# 🗁 What Is a Docker Image?

A Docker image is a packaged filesystem and configuration definition used to create containers.

An image does not normally run by itself. Docker creates a container from the image, then starts the container's configured process.

Example:

```bash
docker pull nginx:latest
```

This downloads the NGINX image from the configured registry.

Create a container from the image:

```bash
docker run -d --name web-server nginx:latest
```

The image provides the application filesystem and startup configuration. The container provides the running instance.

### 🖆 Image vs Container

| Feature | Docker Image | Docker Container |
|---|---|---|
| Nature | Read-only template | Running or stopped instance |
| Filesystem | Immutable image layers | Image layers plus writable container layer |
| Execution | Does not execute by itself | Executes application processes when started |
| Storage | Stored in image storage | Uses image layers and container-specific data |
| Lifecycle | Pulled, built, tagged, and removed | Created, started, stopped, and removed |
| Reusability | Can create multiple containers | Represents an individual instance |

One image can create multiple containers.

```mermaid
flowchart TD
    A["Docker Image"] --> B["Container 1"]
    A --> C["Container 2"]
    A --> D["Container 3"]
```

# 🗁 Docker Image Naming Convention

Docker images use a structured naming format.

```text
[REGISTRY/] [NAMESPACE/] REPOSITORY [:TAG]
```

A more compact representation is:

```text
registry/namespace/repository:tag
```

Example:

```text
docker.io/library/nginx:1.27
```

Components:

| Component | Example | Description |
|---|---|---|
| Registry | `docker.io` | Registry hosting the image |
| Namespace | `library` | Image owner or namespace |
| Repository | `nginx` | Image repository name |
| Tag | `1.27` | Image version identifier |

### 🖆 Registry

A registry stores and distributes Docker images.

Examples:

* `docker.io` — Docker Hub.
* `ghcr.io` — GitHub Container Registry.
* `public.ecr.aws` — Amazon Elastic Container Registry public registry.
* Private organizational registries.

When the registry is omitted, Docker uses its configured default registry behavior, commonly Docker Hub.

### 🖆 Namespace

A namespace identifies an account, organization, or repository grouping.

Examples:

```text
library/nginx
username/my-app
organization/backend-api
```

Official Docker Hub images commonly use the `library` namespace.

### 🖆 Repository

The repository identifies the image collection.

Examples:

```text
nginx
redis
postgres
node
python
```

A repository can contain multiple image versions.

### 🖆 Tag

A tag identifies a particular image reference within a repository.

Examples:

```text
nginx:latest
nginx:1.27
nginx:1.27-alpine
node:22
postgres:17
```

The `latest` tag is a conventional tag name, not a guarantee that the image is the newest version or suitable for production.

# 🗁 Docker Image Types

Docker images can be classified according to their purpose and contents.

### 🖆 Base Images

A base image provides the initial filesystem and environment for another image.

Examples:

```dockerfile
FROM ubuntu:24.04
```

```dockerfile
FROM alpine:3.21
```

```dockerfile
FROM node:22-alpine
```

A base image can provide:

* Operating-system userspace.
* Runtime binaries.
* System libraries.
* Package managers.
* Application runtime environments.

### 🖆 Parent Images

A parent image is the image specified by a Dockerfile's `FROM` instruction.

Example:

```dockerfile
FROM node:22-alpine
```

Here, `node:22-alpine` is the parent image.

The resulting image extends the parent image with additional instructions.

### 🖆 Minimal Images

Minimal images contain only the components needed to execute an application.

Examples include:

* Alpine-based images.
* Distroless images.
* Minimal Debian-based images.
* Purpose-built runtime images.

Minimal images can reduce image size and attack surface, but they may not include interactive debugging utilities or package managers.

### 🖆 Official Images

Official images are maintained and published through Docker's official image publishing program.

Examples include:

```text
nginx
postgres
redis
python
node
```

Always verify the image publisher, supported tags, and maintenance status before using an image in production.

### 🖆 Custom Images

Custom images are created for specific applications or environments.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

Build the image:

```bash
docker build -t my-node-app:1.0 .
```

# 🗁 Docker Image Layers

Docker images are composed of filesystem layers.

Each filesystem layer represents changes to the image filesystem.

Layers are generally immutable and can be reused by multiple images.

### 🖆 How Layers Work

Consider this Dockerfile:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y curl

COPY app.sh /usr/local/bin/app.sh

CMD ["bash", "/usr/local/bin/app.sh"]
```

Conceptually, its filesystem can include:

1. Ubuntu base filesystem.
2. Package metadata changes.
3. Installed curl files.
4. Application script.

The final image combines these layers with image configuration metadata.

```mermaid
flowchart BT
    A["Ubuntu Base Layer"] --> B["Package Metadata Layer"]
    B --> C["Curl Installation Layer"]
    C --> D["Application Files Layer"]
    D --> E["Final Image"]
```

Not every Dockerfile instruction creates a filesystem layer. Instructions such as `CMD`, `ENTRYPOINT`, and `ENV` primarily contribute image configuration metadata.

### 🖆 Shared Layers

Docker can reuse identical image layers across different images.

For example:

```text
Image A
├── Ubuntu Base Layer
├── Node.js Runtime Layer
└── Application A Layer

Image B
├── Ubuntu Base Layer
├── Node.js Runtime Layer
└── Application B Layer
```

The shared layers do not need to be stored independently for each image.

This improves storage efficiency and can reduce image download time.

### 🖆 Copy-on-Write

Docker uses a copy-on-write approach for container filesystem changes.

The image layers remain read-only.

When a container modifies an existing file, the storage driver may copy that file into the container's writable layer before applying the modification.

The original image layer remains unchanged.

# 🗁 Docker Image Storage

Docker stores images locally so they can be reused without downloading them again.

On conventional Linux installations using Docker Engine, image data is commonly stored under:

```text
/var/lib/docker/
```

The exact storage layout depends on Docker configuration, storage driver, and image-store implementation.

### 🖆 Inspect Docker Storage Information

```bash
docker info
```

Look for storage-related information such as:

* Storage Driver.
* Docker Root Dir.
* Containerd-related information.
* Image store details, where available.

### 🖆 Docker Storage Drivers

Storage drivers implement the filesystem-layer behavior used by Docker.

Common Linux storage drivers include:

| Driver | Description |
|---|---|
| overlay2 | Traditional OverlayFS-based storage driver |
| btrfs | Uses Btrfs filesystem features |
| zfs | Uses ZFS filesystem features |
| devicemapper | Uses device-mapper storage technology |
| vfs | Copies complete filesystem trees; useful in some testing environments |

The available drivers depend on the host operating system, kernel, filesystem, and Docker configuration.

Modern Docker installations commonly use OverlayFS-based storage.

# 🗁 Listing Docker Images

Use the following command to list locally available images:

```bash
docker images
```

An equivalent command is:

```bash
docker image ls
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        latest    a1b2c3d4e5f6   2 weeks ago   190MB
redis        7         b2c3d4e5f6a1   3 weeks ago   117MB
postgres     17        c3d4e5f6a1b2   1 month ago   430MB
```

The values above are illustrative.

### 🖆 List All Images

```bash
docker image ls -a
```

This includes intermediate images that may not be visible in the default listing.

### 🖆 Filter Images

List images from a particular repository:

```bash
docker image ls nginx
```

List dangling images:

```bash
docker image ls --filter dangling=true
```

List images with a specific reference:

```bash
docker image ls --filter reference='nginx:*'
```

### 🖆 Display Image IDs

```bash
docker image ls -q
```

This is useful when combining Docker commands.

For example:

```bash
docker image rm $(docker image ls -q)
```

This attempts to remove all listed images and can fail when images are still referenced by containers.

# 🗁 Pulling Docker Images

Pulling means downloading an image from a registry to the local Docker environment.

### 🖆 Basic Pull Command

```bash
docker pull nginx
```

When no tag is specified, Docker uses the `latest` tag by default.

### 🖆 Pull a Specific Version

```bash
docker pull nginx:1.27
```

### 🖆 Pull an Alpine Image

```bash
docker pull nginx:alpine
```

### 🖆 Pull from a Different Registry

```bash
docker pull ghcr.io/organization/my-app:1.0
```

### 🖆 Pull a Specific Platform

```bash
docker pull --platform linux/amd64 nginx:latest
```

Other examples:

```bash
docker pull --platform linux/arm64 nginx:latest
```

Platform selection is useful when working with multi-platform images.

# 🗁 Inspecting Docker Images

The `docker image inspect` command displays detailed image metadata.

```bash
docker image inspect nginx
```

It can show:

* Image ID.
* Repository tags.
* Repository digests.
* Creation time.
* Architecture.
* Operating system.
* Image configuration.
* Environment variables.
* Entrypoint.
* Default command.
* Exposed ports.
* Filesystem layer metadata.

### 🖆 Inspect Specific Properties

Display image architecture:

```bash
docker image inspect nginx --format '{{.Architecture}}'
```

Display operating system:

```bash
docker image inspect nginx --format '{{.Os}}'
```

Display image ID:

```bash
docker image inspect nginx --format '{{.Id}}'
```

Display image entrypoint:

```bash
docker image inspect nginx --format '{{json .Config.Entrypoint}}'
```

Display image command:

```bash
docker image inspect nginx --format '{{json .Config.Cmd}}'
```

### 🖆 Inspect Image History

```bash
docker image history nginx
```

This displays the image's recorded build history.

Use the following command for a more detailed output:

```bash
docker image history --no-trunc nginx
```

Image history is useful for understanding how an image was constructed, although it does not necessarily expose every detail of the original Dockerfile.

# 🗁 Tagging Docker Images

Tagging assigns an additional name to an existing image.

It does not necessarily duplicate the image data.

### 🖆 Basic Syntax

```bash
docker image tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

### 🖆 Example

```bash
docker image tag nginx:latest my-nginx:1.0
```

Verify the new tag:

```bash
docker image ls
```

### 🖆 Tag for Docker Hub

```bash
docker image tag my-app:1.0 username/my-app:1.0
```

The target reference now identifies the image under the intended registry namespace.

### 🖆 Tag for GitHub Container Registry

```bash
docker image tag my-app:1.0 ghcr.io/organization/my-app:1.0
```

The image can then be pushed to that registry after authentication.

# 🗁 Removing Docker Images

Images can be removed when they are no longer needed.

### 🖆 Remove an Image

```bash
docker image rm nginx
```

Short form:

```bash
docker rmi nginx
```

### 🖆 Remove an Image by ID

```bash
docker image rm a1b2c3d4e5f6
```

### 🖆 Remove Multiple Images

```bash
docker image rm nginx redis postgres
```

### 🖆 Remove Dangling Images

```bash
docker image prune
```

This removes dangling images that are not referenced by a repository tag and are not otherwise protected by Docker's image-use constraints.

### 🖆 Remove All Unused Images

```bash
docker image prune -a
```

This removes images not referenced by existing containers.

### 🖆 Force Removal

```bash
docker image rm -f nginx
```

Forced removal can remove an image reference even when containers still reference that image. Existing containers do not automatically become independent of their original image.

# 🗁 Docker Image Digests

A digest is a content-addressable identifier for an image manifest or image index.

Unlike a tag, a digest identifies content using a cryptographic hash.

Example:

```text
nginx@sha256:0123456789abcdef...
```

The abbreviated value above is illustrative, not a valid complete digest.

### 🖆 Tag vs Digest

| Feature | Tag | Digest |
|---|---|---|
| Identification | Human-readable name | Content-addressed identifier |
| Mutability | Can be reassigned | Identifies specific content |
| Use | Convenient version references | Reproducible image references |
| Production deployment | Requires tag management | Provides stronger content pinning |

### 🖆 Pull by Digest

```bash
docker pull nginx@sha256:FULL_DIGEST
```

Replace `FULL_DIGEST` with the actual digest.

### 🖆 Display Repository Digests

```bash
docker image ls --digests
```

Digests are particularly useful for reproducible deployments and software supply-chain controls.

# 🗁 Multi-Platform Docker Images

A multi-platform image supports multiple operating-system and CPU architecture combinations.

For example, an image can support:

* Linux AMD64.
* Linux ARM64.
* Linux ARM v7.

A registry can store an image index that references separate platform-specific image manifests.

```mermaid
flowchart TD
    A["Multi-Platform Image Index"] --> B["Linux AMD64 Manifest"]
    A --> C["Linux ARM64 Manifest"]
    A --> D["Linux ARM v7 Manifest"]
    B --> E["AMD64 Image Layers"]
    C --> F["ARM64 Image Layers"]
    D --> G["ARM v7 Image Layers"]
```

### 🖆 Why Multi-Platform Images Matter

Different machines use different processor architectures.

For example:

* Many traditional servers use AMD64.
* Apple Silicon machines use ARM64.
* ARM-based cloud instances use ARM64.

Multi-platform images allow the same image reference to work across supported architectures.

### 🖆 Inspect Supported Platforms

```bash
docker buildx imagetools inspect nginx:latest
```

### 🖆 Pull for a Specific Platform

```bash
docker pull --platform linux/arm64 nginx:latest
```

### 🖆 Build for Multiple Platforms

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/my-app:1.0 \
  --push .
```

The `--push` option publishes the resulting multi-platform image to the registry.

# 🗁 Docker Image Optimization

Optimizing images improves deployment speed, storage efficiency, and security.

### 🖆 Use Small Base Images

Choose a suitable base image.

For example:

```dockerfile
FROM node:22-alpine
```

However, image size should not be the only selection criterion. Runtime compatibility, security updates, and operational requirements are also important.

### 🖆 Use Multi-Stage Builds

Separate build-time dependencies from runtime dependencies.

Example:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

CMD ["node", "dist/server.js"]
```

This example assumes the application generates a `dist` directory and has a compatible production startup command.

### 🖆 Use a .dockerignore File

A `.dockerignore` file excludes unnecessary files from the build context.

Example:

```text
node_modules
.git
.env
coverage
dist
*.log
```

Exclude only files that are not needed by the build.

For example, if a Dockerfile expects to copy an existing `dist` directory, excluding it would cause the build to fail.

### 🖆 Minimize Unnecessary Layers

Combine related commands where appropriate.

Example:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

This reduces unnecessary intermediate filesystem data in the resulting image.

### 🖆 Use Specific Image Versions

Prefer controlled versions:

```dockerfile
FROM node:22.11-alpine
```

For stronger reproducibility, pin images by digest.

Avoid relying on a mutable `latest` tag for critical production builds.

# 🗁 Docker Image Security

Images are part of the application supply chain and should be managed securely.

### 🖆 Use Trusted Base Images

Use official or verified publisher images where appropriate.

Review:

* Publisher identity.
* Image maintenance status.
* Security updates.
* Supported architecture.
* Included software.
* Image provenance.

### 🖆 Scan Images for Vulnerabilities

Docker Scout can analyze image security information.

Example:

```bash
docker scout quickview nginx:latest
```

Other image scanning tools include:

* Trivy.
* Grype.
* Snyk Container.
* Clair.

### 🖆 Avoid Secrets in Images

Do not place credentials directly in Dockerfiles.

Incorrect:

```dockerfile
ENV DATABASE_PASSWORD=secret123
```

Also avoid copying sensitive files into image layers.

Use appropriate secret-management mechanisms during image builds and container execution.

### 🖆 Use Non-Root Runtime Users

Where possible, configure application images to run as a non-root user.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

The application files and runtime permissions must be compatible with the selected user.

# 🗁 Useful Docker Image Commands

| Command | Purpose |
|---|---|
| `docker image ls` | List local images |
| `docker image pull nginx` | Download an image |
| `docker image inspect nginx` | Inspect image metadata |
| `docker image history nginx` | Display image history |
| `docker image tag nginx my-nginx` | Create another image reference |
| `docker image rm nginx` | Remove an image |
| `docker image prune` | Remove dangling images |
| `docker image prune -a` | Remove unused images |
| `docker image save nginx -o nginx.tar` | Export an image to an archive |
| `docker image load -i nginx.tar` | Import an image archive |
| `docker image ls --digests` | Display image digests |
| `docker system df` | Display Docker disk usage |

# 🗁 Practical Example

Create and manage a custom NGINX image.

### 🖆 Step 1: Create a Project Directory

```bash
mkdir docker-image-demo

cd docker-image-demo
```

### 🖆 Step 2: Create an HTML File

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Docker Image Demo</title>
</head>
<body>
    <h1>Hello from Docker!</h1>
    <p>This application runs inside a Docker container.</p>
</body>
</html>
```

### 🖆 Step 3: Create a Dockerfile

Create `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
```

### 🖆 Step 4: Build the Image

```bash
docker build -t docker-image-demo:1.0 .
```

### 🖆 Step 5: List the Image

```bash
docker image ls docker-image-demo
```

### 🖆 Step 6: Inspect the Image

```bash
docker image inspect docker-image-demo:1.0
```

### 🖆 Step 7: Run a Container

```bash
docker run -d \
  --name image-demo \
  -p 8080:80 \
  docker-image-demo:1.0
```

### 🖆 Step 8: Test the Application

Open:

```text
http://localhost:8080
```

Or use:

```bash
curl http://localhost:8080
```

### 🖆 Step 9: View the Container

```bash
docker ps
```

### 🖆 Step 10: Remove the Container

```bash
docker rm -f image-demo
```

The image remains available locally:

```bash
docker image ls docker-image-demo
```

### 🖆 Step 11: Remove the Image

```bash
docker image rm docker-image-demo:1.0
```

# 🗁 Key Takeaways

* Docker images are immutable templates used to create containers.
* One image can create multiple containers.
* Images are identified through registry, namespace, repository, and tag references.
* Docker images consist of reusable filesystem layers and configuration metadata.
* Docker can reuse shared layers to reduce storage consumption.
* Image tags are mutable references, while digests identify specific content.
* Multi-platform images support different CPU architectures.
* Multi-stage builds can reduce final image size.
* `.dockerignore` reduces unnecessary build-context files.
* Image security requires trusted sources, vulnerability scanning, and secret protection.
* Docker image commands support listing, pulling, inspecting, tagging, exporting, importing, and removing images.

# 🗁 Practice Exercises

1. Explain the difference between a Docker image and a container.
2. Describe the components of `docker.io/library/nginx:1.27`.
3. Pull the NGINX, Redis, and PostgreSQL images.
4. List all locally available images.
5. Inspect an image's operating system and architecture.
6. Display the build history of an image.
7. Create a new tag for an existing image.
8. Explain the difference between image tags and digests.
9. Identify shared layers between two images.
10. Pull an image for a specific platform.
11. Explain how multi-platform image indexes work.
12. Remove dangling images.
13. Build a custom NGINX image.
14. Run a container from the custom image.
15. Optimize a Dockerfile using a small base image and `.dockerignore`.
16. Scan a container image for vulnerabilities.
17. Explain why credentials should not be stored inside Docker images.

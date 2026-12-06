# Docker Image Tagging

Docker image tagging is the process of assigning human-readable identifiers to container images.

Tags help developers and operations teams identify application versions, organize releases, and control which image is deployed in a particular environment.

A well-designed tagging strategy makes container deployments more predictable, traceable, and manageable.

# 🗁 What Is an Image Tag?

An image tag is a named reference associated with a container image.

General syntax:

```text
IMAGE_NAME:TAG
```

Example:

```text
nginx:1.27
```

Components:

* `nginx`: Image repository.
* `1.27`: Image tag.

Another example:

```text
registry.example.com/company/backend-api:2.5.0
```

Components:

| Component | Value |
|---|---|
| Registry | `registry.example.com` |
| Namespace | `company` |
| Repository | `backend-api` |
| Tag | `2.5.0` |

Tags make it easier to reference specific image releases without remembering image IDs or digests.

# 🗁 Default Image Tag

When no tag is specified, Docker normally assumes the `latest` tag.

For example:

```bash
docker pull nginx
```

This is equivalent to:

```bash
docker pull nginx:latest
```

The `latest` tag is a conventional name, not a guarantee that the image contains the newest software release.

A registry administrator or publishing pipeline can assign `latest` to any image.

For production deployments, explicit version tags or digests are generally more reliable.

# 🗁 Creating an Image Tag

The `docker tag` command creates another reference to an existing local image.

General syntax:

```bash
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

Example:

```bash
docker build -t my-app:1.0.0 .
```

Create another tag:

```bash
docker tag my-app:1.0.0 my-app:latest
```

Create a registry-qualified tag:

```bash
docker tag \
  my-app:1.0.0 \
  registry.example.com/company/my-app:1.0.0
```

List available image references:

```bash
docker images
```

Multiple tags can reference the same underlying image.

Tagging does not rebuild the image or change its contents.

# 🗁 Semantic Versioning for Images

Semantic Versioning is a common approach for identifying application releases.

The standard format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

Components:

| Component | Meaning |
|---|---|
| MAJOR | Incompatible or breaking changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Example release progression:

```text
1.0.0
1.0.1
1.1.0
2.0.0
```

Typical interpretation:

* `1.0.0`: Initial stable release.
* `1.0.1`: Bug fix.
* `1.1.0`: New backward-compatible functionality.
* `2.0.0`: Breaking changes.

Semantic Versioning helps development and operations teams understand the relationship between application releases.

# 🗁 Environment-Based Tags

Some teams use tags to identify the deployment environment.

Examples:

```text
my-app:development
my-app:staging
my-app:production
```

These tags can simplify deployment workflows, but they are mutable references.

For example, the `production` tag may point to version `1.0.0` today and version `1.1.0` tomorrow.

This creates a potential reproducibility problem if a deployment configuration relies only on the environment tag.

A better approach is to deploy a specific version and use environment metadata separately.

# 🗁 Build-Based Tags

Build metadata can be included in image tags to identify the exact CI/CD build.

Examples:

```text
my-app:build-105
my-app:build-106
my-app:2026.11.29-105
```

Build identifiers are useful for:

* Tracking CI/CD executions.
* Connecting images to source revisions.
* Identifying deployment artifacts.
* Investigating production incidents.
* Supporting automated rollback.

A build tag should be unique enough to identify a specific build.

# 🗁 Git-Based Image Tags

Git commit identifiers can be used to associate images with source code revisions.

Example:

```text
my-app:git-a1b2c3d
```

A CI/CD pipeline can generate this tag from the current Git commit.

Example:

```bash
GIT_SHA=$(git rev-parse --short HEAD)

docker build \
  -t registry.example.com/company/my-app:$GIT_SHA \
  .
```

Push the image:

```bash
docker push \
  registry.example.com/company/my-app:$GIT_SHA
```

This creates a direct relationship between the image and the source revision used to build it.

For stronger traceability, store the full commit SHA as build metadata or an OCI image label.

Example Dockerfile:

```dockerfile
ARG GIT_COMMIT=unknown

LABEL org.opencontainers.image.revision=$GIT_COMMIT
```

Build:

```bash
docker build \
  --build-arg GIT_COMMIT="$(git rev-parse HEAD)" \
  -t registry.example.com/company/my-app:git-a1b2c3d \
  .
```

OCI image annotations and labels provide additional metadata about the artifact.

# 🗁 Date-Based Image Tags

Date-based tags identify images using a release or build date.

Examples:

```text
my-app:2026.11.29
my-app:2026.11.29-1
my-app:2026.11.29-2
```

Advantages:

* Easy identification of release dates.
* Useful for scheduled builds.
* Convenient for operational tracking.
* Simple integration with automated pipelines.

Date-based tags should include an additional sequence or build identifier when multiple images may be published on the same day.

# 🗁 Combining Tagging Strategies

A production image can have multiple tags.

For example:

```text
registry.example.com/company/my-app:2.4.1
registry.example.com/company/my-app:git-a1b2c3d
registry.example.com/company/my-app:2026.11.29-105
```

All three references may point to the same image.

This allows teams to identify an image through:

* Its application release.
* Its source code revision.
* Its CI/CD build.

Example commands:

```bash
docker build -t my-app:2.4.1 .

docker tag \
  my-app:2.4.1 \
  registry.example.com/company/my-app:2.4.1

docker tag \
  my-app:2.4.1 \
  registry.example.com/company/my-app:git-a1b2c3d

docker push registry.example.com/company/my-app:2.4.1

docker push registry.example.com/company/my-app:git-a1b2c3d
```

# 🗁 Immutable and Mutable Tags

Tags can be categorized by whether their references are allowed to change.

**Mutable Tags**

A mutable tag can be reassigned to another image.

Examples:

```text
latest
development
staging
production
```

Mutable tags are convenient for workflows that always deploy the image currently associated with a particular environment.

However, they can make deployments difficult to reproduce.

**Immutable Tags**

An immutable tag is protected by registry policy or publishing conventions so that it cannot be reassigned after publication.

Examples:

```text
1.0.0
1.1.0
build-105
git-a1b2c3d
```

The tag format alone does not make a tag immutable. Registry-side enforcement or disciplined publishing policies are required.

Immutable tags are useful for:

* Reproducible deployments.
* Release auditing.
* Rollback procedures.
* CI/CD artifact management.
* Supply-chain traceability.

# 🗁 Image Digests vs. Tags

A tag is a human-readable reference. A digest identifies image content using a cryptographic hash.

Example tag reference:

```text
nginx:1.27
```

Example digest reference:

```text
nginx@sha256:REPLACE_WITH_ACTUAL_DIGEST
```

Important differences:

| Feature | Tag | Digest |
|---|---|---|
| Human-readable | Yes | Usually no |
| Mutable reference | Possible | No |
| Identifies exact manifest content | Not guaranteed | Yes |
| Suitable for reproducible deployment | With immutability controls | Yes |
| Can be reassigned | Yes | No |

Pull an image using a digest:

```bash
docker pull \
  nginx@sha256:REPLACE_WITH_ACTUAL_DIGEST
```

Inspect local image digests:

```bash
docker images --digests
```

A digest identifies a particular manifest or image index. Multi-platform image indexes may reference different platform-specific manifests.

For production deployments, digest-based references provide strong artifact identity.

# 🗁 Multi-Platform Image Tags

A container image may support multiple CPU architectures.

Common platforms include:

* `linux/amd64`
* `linux/arm64`
* `linux/arm/v7`

A multi-platform image can be published under a single tag.

For example:

```text
registry.example.com/company/my-app:2.4.1
```

The registry may associate that tag with an OCI image index containing references to multiple platform-specific images.

Docker selects the appropriate platform when pulling the image, based on the target environment.

Inspect image metadata:

```bash
docker buildx imagetools inspect \
  registry.example.com/company/my-app:2.4.1
```

This is useful when the same application must run on different CPU architectures.

# 🗁 Tagging Multi-Platform Images

Docker Buildx can build and publish images for multiple platforms.

Example:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/company/my-app:2.4.1 \
  --push \
  .
```

The `--push` option publishes the resulting multi-platform image to the registry.

A multi-platform build is particularly useful for applications deployed across cloud servers, ARM-based systems, and developer machines.

# 🗁 Automated Image Tagging in CI/CD

CI/CD pipelines can generate tags automatically from Git metadata and build identifiers.

Example shell script:

```bash
#!/usr/bin/env bash

set -euo pipefail

REGISTRY="registry.example.com"
NAMESPACE="company"
APP="my-app"

VERSION="2.4.1"
GIT_SHA="$(git rev-parse --short HEAD)"
IMAGE="$REGISTRY/$NAMESPACE/$APP"

docker build \
  -t "$IMAGE:$VERSION" \
  -t "$IMAGE:git-$GIT_SHA" \
  .

docker push "$IMAGE:$VERSION"
docker push "$IMAGE:git-$GIT_SHA"
```

This approach creates versioned and source-linked image references.

In production pipelines, the version should come from an authoritative release process rather than being manually duplicated in multiple scripts.

# 🗁 Example GitHub Actions Image Tagging

The Docker ecosystem provides official GitHub Actions for building and publishing container images.

Example workflow:

```yaml
name: Build and Publish Image

on:
  push:
    branches:
      - main
    tags:
      - "v*"

jobs:
  build:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=ref,event=branch
            type=ref,event=tag
            type=sha,format=short

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

This workflow demonstrates automated tagging using branch names, Git tags, and commit identifiers.

For production use, pin third-party actions to verified full commit SHAs and review workflow permissions.

# 🗁 Removing or Replacing Tags

A tag can be removed from the local Docker image store:

```bash
docker rmi my-app:1.0.0
```

This removes the local reference when it is no longer required.

It does not necessarily remove the image's underlying content if other local references or containers still use it.

Remote tag deletion is registry-specific.

Some registries provide tag deletion through their user interface, API, or management tools. Other registries enforce retention policies or do not support direct tag deletion.

Avoid assuming that removing a local image deletes its remote registry version.

# 🗁 Recommended Image Tagging Strategy

A practical production strategy combines immutable release tags with source revision metadata.

Example:

```text
registry.example.com/company/backend-api:2.4.1
registry.example.com/company/backend-api:git-a1b2c3d
registry.example.com/company/backend-api:2026.11.29-105
```

Recommended practices:

1. Use Semantic Versioning for application releases.
2. Generate unique build identifiers.
3. Include Git revision metadata.
4. Avoid relying exclusively on mutable environment tags.
5. Protect release tags from accidental reassignment.
6. Use image digests for deployments requiring exact artifact identity.
7. Apply consistent naming conventions across repositories.
8. Automate tagging through CI/CD.
9. Keep release metadata available for auditing.
10. Document the relationship between image tags and application releases.

# 🗁 Practical Tagging Workflow

```mermaid id="8bqf3r"
flowchart TD
    A["Source Code Commit"] --> B["CI Pipeline"]
    B --> C["Determine Release Version"]
    C --> D["Build Container Image"]
    D --> E["Add Version Tag"]
    E --> F["Add Git Commit Tag"]
    F --> G["Push Tags to Registry"]
    G --> H["Capture Image Digest"]
    H --> I["Deploy by Digest"]
    I --> J["Record Deployment Metadata"]
```

This workflow provides traceability from source code to the deployed container image.

# 🗁 Summary

Docker image tagging is essential for organizing, identifying, and distributing container image versions.

Important concepts include:

* Image tags and naming conventions.
* Semantic Versioning.
* Environment-based and build-based tags.
* Git commit and date-based tags.
* Mutable and immutable references.
* Image tags versus digests.
* Multi-platform image references.
* Automated CI/CD tagging.
* Registry-specific tag management.

A reliable tagging strategy ensures that every deployment can be traced to a known application release and a specific container image artifact.

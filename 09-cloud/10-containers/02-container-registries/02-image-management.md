# Container Image Management

Container image management is the process of building, tagging, storing, versioning, securing, distributing, and maintaining container images throughout the application lifecycle.

A container image is the deployable artifact used to create containers. Managing these images properly is essential for reliable application deployment, consistent environments, security, and efficient resource utilization.

In cloud environments, container images are commonly stored in managed registries such as Amazon ECR, Azure Container Registry, and Google Artifact Registry.

This document covers practical image management techniques, including image construction, tagging, optimization, scanning, signing, version control, and lifecycle management.

# 🗁 Container Image Lifecycle

A container image passes through several stages before and after deployment.

```mermaid id="6q8t3m"
flowchart TD
    A["Application Source Code"] --> B["Create Dockerfile"]
    B --> C["Build Image"]
    C --> D["Test Image"]
    D --> E["Scan Image"]
    E --> F["Tag Image"]
    F --> G["Push to Registry"]
    G --> H["Deploy Image"]
    H --> I["Monitor Application"]
    I --> J["Update or Retire Image"]
```

Each stage should be controlled through a repeatable process.

# 🗁 Container Image Fundamentals

A container image is an immutable package containing the filesystem layers, configuration, and metadata required to run an application.

An image commonly includes:

* Base operating system filesystem layers.
* Application runtime.
* Application dependencies.
* Application source code or compiled artifacts.
* Startup command.
* Environment configuration metadata.
* Exposed port metadata.
* User and working-directory settings.

A container image is not the same as a running container. A container is an execution instance created from an image.

# 🗁 Image Layers

Container images are generally constructed from multiple filesystem layers.

Each Dockerfile instruction that changes the image filesystem may create a new layer.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

The resulting image contains layers representing the base image, application dependencies, and application files.

Layer reuse can reduce storage consumption and build time.

# 🗁 Image Naming and Tagging

A container image reference identifies a specific image repository and version.

General format:

```text
registry-host/namespace/repository:tag
```

Example:

```text
registry.example.com/backend/api:1.2.0
```

Image tags help identify different application versions.

Common tagging strategies include:

**Semantic Versioning**

```text
api:1.0.0
api:1.1.0
api:2.0.0
```

**Git Commit References**

```text
api:commit-a1b2c3d
api:commit-f4e5d6a
```

**Build Identifiers**

```text
api:build-1042
api:build-1043
```

**Environment Tags**

```text
api:development
api:staging
api:production
```

Tags are mutable references. A tag can be moved to point to another image.

For reliable production deployments, record and deploy the image digest when immutable identification is required.

# 🗁 Image Digests

A digest is a content-derived identifier for an image manifest or image index.

Example:

```text
registry.example.com/backend/api@sha256:abcdef1234567890...
```

Unlike a mutable tag, a digest identifies specific image content.

Benefits include:

* Reproducible deployments.
* Reliable rollback references.
* Verification of deployed artifacts.
* Reduced ambiguity between image versions.
* Better supply-chain traceability.

A deployment system should record the digest of the image actually deployed.

# 🗁 Building Container Images

Container images can be built using Docker or other compatible image-building tools.

Example:

```bash
docker build -t backend-api:1.0.0 .
```

Run the image locally:

```bash
docker run -d \
  --name backend-api \
  -p 3000:3000 \
  backend-api:1.0.0
```

Inspect running containers:

```bash
docker ps
```

Inspect the image:

```bash
docker image inspect backend-api:1.0.0
```

List local images:

```bash
docker images
```

# 🗁 Multi-Stage Builds

Multi-stage builds separate build-time dependencies from the final runtime image.

This helps reduce image size and excludes unnecessary build tools from production images.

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

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

The final image contains the application build output and production dependencies rather than the entire build environment.

The exact commands depend on the application framework and build process.

# 🗁 Image Optimization

Smaller and more efficient images can improve deployment performance and reduce storage and transfer requirements.

Optimization techniques include:

**Use Minimal Base Images**

Choose an appropriate maintained base image with only the required components.

**Use Multi-Stage Builds**

Exclude compilers, build tools, and development dependencies from the final image.

**Reduce Unnecessary Files**

Avoid copying documentation, local caches, test output, and temporary files into production images.

**Use Dependency Caching**

Arrange Dockerfile instructions to improve build-cache reuse.

**Combine Related Operations Carefully**

Avoid creating unnecessary filesystem layers while maintaining readable and maintainable Dockerfiles.

**Pin Important Dependencies**

Use controlled base-image references and dependency versions to improve reproducibility.

# 🗁 Docker Build Context

The build context is the set of files made available to the image builder.

An unnecessarily large build context can increase build time and expose files that should not be included.

Use a `.dockerignore` file.

Example:

```text
node_modules
.git
.env
.env.*
coverage
dist
*.log
.DS_Store
```

The exact exclusions should match the application's build process. Do not exclude files required by the Dockerfile.

# 🗁 Image Version Management

Image version management ensures that application releases can be identified and deployed consistently.

A useful versioning strategy may combine:

* Semantic application versions.
* Source-control commit identifiers.
* Build numbers.
* Image digests.
* Release metadata.

Example release mapping:

| Application Version | Build | Image Tag |
|---|---|---|
| 1.0.0 | 101 | `api:1.0.0` |
| 1.1.0 | 102 | `api:1.1.0` |
| 1.2.0 | 103 | `api:1.2.0` |

The registry should retain the image versions needed for active deployments and supported rollback procedures.

# 🗁 Image Promotion Across Environments

A tested image should be promoted through environments instead of rebuilding different images for each environment.

```mermaid id="j7k2wb"
flowchart TD
    A["Build Image Once"] --> B["Development"]
    B --> C["Automated Tests"]
    C --> D["Staging"]
    D --> E["Approval"]
    E --> F["Production"]
    F --> G["Monitor Release"]
```

The same immutable image digest should be used across environments where practical.

Environment-specific configuration should be supplied separately through deployment configuration and secret-management services.

# 🗁 Image Pull and Push Operations

Container images are transferred between local environments, registries, and deployment platforms.

Build an image:

```bash
docker build -t backend-api:1.0.0 .
```

Tag the image:

```bash
docker tag backend-api:1.0.0 \
  registry.example.com/backend/api:1.0.0
```

Push the image:

```bash
docker push registry.example.com/backend/api:1.0.0
```

Pull the image:

```bash
docker pull registry.example.com/backend/api:1.0.0
```

Inspect the image:

```bash
docker image inspect \
  registry.example.com/backend/api:1.0.0
```

Authentication must be configured before accessing a private registry.

# 🗁 Image Management in AWS

Amazon ECR provides repository and image-management capabilities.

Typical operations include:

* Creating repositories.
* Authenticating Docker clients.
* Pushing images.
* Pulling images.
* Inspecting image metadata.
* Configuring lifecycle policies.
* Reviewing image scanning findings.

Example repository creation:

```bash
aws ecr create-repository \
  --repository-name backend-api \
  --region us-east-1
```

Authenticate Docker with ECR:

```bash
aws ecr get-login-password \
  --region us-east-1 \
  | docker login \
      --username AWS \
      --password-stdin \
      123456789012.dkr.ecr.us-east-1.amazonaws.com
```

Tag an image:

```bash
docker tag backend-api:1.0.0 \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/backend-api:1.0.0
```

Push the image:

```bash
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/backend-api:1.0.0
```

The IAM identity must have the required ECR permissions.

# 🗁 Image Management in Azure

Azure Container Registry supports image storage and distribution.

Authenticate:

```bash
az login
```

Sign in to a registry:

```bash
az acr login --name myregistry
```

Tag an image:

```bash
docker tag backend-api:1.0.0 \
  myregistry.azurecr.io/backend-api:1.0.0
```

Push an image:

```bash
docker push \
  myregistry.azurecr.io/backend-api:1.0.0
```

List repositories:

```bash
az acr repository list \
  --name myregistry \
  --output table
```

List tags:

```bash
az acr repository show-tags \
  --name myregistry \
  --repository backend-api \
  --output table
```

# 🗁 Image Management in Google Cloud

Google Artifact Registry supports Docker-compatible repositories.

Authenticate Docker with the selected regional registry host:

```bash
gcloud auth configure-docker \
  us-central1-docker.pkg.dev
```

Tag an image:

```bash
docker tag backend-api:1.0.0 \
  us-central1-docker.pkg.dev/my-project/my-repository/backend-api:1.0.0
```

Push the image:

```bash
docker push \
  us-central1-docker.pkg.dev/my-project/my-repository/backend-api:1.0.0
```

List repositories:

```bash
gcloud artifacts repositories list \
  --location=us-central1
```

List image versions:

```bash
gcloud artifacts docker images list \
  us-central1-docker.pkg.dev/my-project/my-repository/backend-api
```

The identity performing these operations must have the required Artifact Registry permissions.

# 🗁 Image Vulnerability Management

Container images may contain vulnerable operating system packages or application dependencies.

A vulnerability-management process should include:

1. Select trusted base images.
2. Build the application image.
3. Scan operating system packages.
4. Scan application dependencies.
5. Evaluate vulnerability severity.
6. Update affected packages.
7. Rebuild the image.
8. Scan the new image.
9. Approve the artifact for deployment.
10. Monitor newly disclosed vulnerabilities.

Vulnerability scanning results are based on available vulnerability databases and scanner capabilities. A clean scan does not prove that an image is completely secure.

# 🗁 Image Signing and Provenance

Image signing helps establish the integrity and origin of container artifacts.

A signed image can provide evidence that the image was produced or approved by a trusted identity.

Image provenance describes how an artifact was built, including information such as:

* Source repository.
* Source revision.
* Build process.
* Build environment.
* Dependencies.
* Build identity.

Common supply-chain security tools and approaches include:

* Sigstore Cosign.
* Notation.
* Software Bill of Materials (SBOM).
* SLSA provenance.
* Registry-supported artifact attestations.

A secure deployment pipeline can verify image signatures and provenance before allowing production deployment.

# 🗁 Software Bill of Materials

A Software Bill of Materials (SBOM) describes the components included in an application artifact.

It may identify:

* Operating system packages.
* Application libraries.
* Frameworks.
* Runtime dependencies.
* Component versions.
* Package relationships.

SBOMs support vulnerability analysis, software supply-chain transparency, and dependency management.

Common SBOM formats include:

* SPDX.
* CycloneDX.

Generate and retain SBOMs as part of the build and release process where appropriate.

# 🗁 Image Lifecycle Management

A registry can accumulate many image versions over time.

Lifecycle management determines which images should be retained, archived, or removed.

A practical retention policy might include:

| Image Category | Example Retention Policy |
|---|---|
| Production Releases | Retain supported releases |
| Recent Development Builds | Retain the latest 20 |
| Temporary Test Images | Remove after 7 days |
| Failed Build Images | Remove after investigation |
| Deprecated Images | Retain according to rollback requirements |

Before deleting an image, verify that it is not required by a running workload, rollback procedure, or deployment process.

# 🗁 Image Cleanup

Docker can help identify and remove unused local images.

List images:

```bash
docker images
```

Remove a specific image:

```bash
docker rmi backend-api:1.0.0
```

Remove dangling images:

```bash
docker image prune
```

Remove unused images more broadly:

```bash
docker image prune -a
```

The broader cleanup command can remove images that are not currently used by containers, including images that may be useful for future deployments.

Review the cleanup scope before running destructive operations.

# 🗁 Image Management in CI/CD

Image management should be integrated into the automated software delivery pipeline.

```mermaid id="8w2b1f"
flowchart TD
    A["Source Commit"] --> B["CI Pipeline"]
    B --> C["Build Image"]
    C --> D["Unit and Integration Tests"]
    D --> E["Generate SBOM"]
    E --> F["Scan and Sign Image"]
    F --> G["Push to Registry"]
    G --> H["Record Image Digest"]
    H --> I["Deploy to Staging"]
    I --> J["Approval"]
    J --> K["Deploy to Production"]
    K --> L["Monitor and Retain"]
```

Important pipeline practices:

* Build images from controlled source revisions.
* Avoid embedding secrets in build arguments or image layers.
* Use reproducible build processes where practical.
* Scan images before release.
* Record image digests.
* Retain deployment metadata.
* Verify image signatures where required.
* Promote the same artifact across environments.

# 🗁 Container Image Security Best Practices

* Use maintained and trusted base images.
* Prefer minimal production images.
* Avoid running containers as root where possible.
* Exclude secrets from the build context.
* Use `.dockerignore`.
* Scan application and operating system dependencies.
* Pin base images by digest when reproducibility is important.
* Generate SBOMs.
* Sign important release images.
* Verify image provenance where supported.
* Restrict registry publishing permissions.
* Use immutable deployment references.
* Remove vulnerable or unsupported image versions.
* Review image changes before production deployment.

# 🗁 Hands-On Lab: Manage a Container Image

**Objective:** Build, optimize, tag, scan, and publish a container image.

**Prerequisites:**

* Docker or a compatible image builder.
* A simple application.
* Access to a container registry.
* Basic knowledge of Git.
* A cloud CLI if using a managed registry.

**Tasks:**

1. Create a simple web application.
2. Write a Dockerfile.
3. Build the container image.
4. Run the image locally.
5. Inspect the image layers and metadata.
6. Create a `.dockerignore` file.
7. Convert the Dockerfile to a multi-stage build where appropriate.
8. Rebuild and compare image sizes.
9. Tag the image using semantic versioning.
10. Record its digest.
11. Scan the image for vulnerabilities.
12. Generate an SBOM.
13. Authenticate to a managed registry.
14. Push the image.
15. Pull the image into another environment.
16. Deploy using the image digest.
17. Configure an appropriate image retention policy.

**Expected Result:**

A versioned, optimized, scanned, and registry-hosted container image that can be deployed consistently across environments.

# 🗁 Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Build fails | Invalid Dockerfile or missing files | Review build output |
| Image is too large | Unnecessary dependencies or build artifacts | Inspect image layers |
| Push is denied | Registry authentication or permission failure | Verify identity and access |
| Pull fails | Incorrect reference or missing permissions | Inspect image name and registry access |
| Vulnerability detected | Outdated base image or dependency | Update affected components |
| Unexpected production version | Mutable tag changed | Verify deployed digest |
| Build cache is ineffective | Dockerfile instruction ordering | Review layer dependencies |
| Cleanup removes needed image | Overly broad pruning or retention policy | Review image usage and retention rules |

# 🗁 Knowledge Check

1. What is container image management?
2. What is the difference between a container image and a running container?
3. How do image layers work?
4. What is the difference between an image tag and a digest?
5. Why are multi-stage builds useful?
6. What is the purpose of a `.dockerignore` file?
7. Why should the same image artifact be promoted across environments?
8. What is image vulnerability scanning?
9. What is container image signing?
10. What information does an SBOM provide?
11. Why should production deployments record image digests?
12. What should be considered before deleting an image from a registry?

# 🗁 Summary

Container image management ensures that application images are built, versioned, stored, distributed, secured, and maintained consistently.

A strong image-management process includes optimized builds, controlled tagging, immutable deployment references, vulnerability scanning, image signing, provenance tracking, SBOM generation, and lifecycle policies.

These practices improve deployment reliability, software supply-chain security, and operational consistency across cloud environments.

# Container Registries

A container registry is a centralized service for storing, managing, distributing, and retrieving container images.

Docker images are built during development or CI/CD pipelines and stored in registries so that deployment environments can pull and run them.

Registries are an essential part of container-based workflows because they separate image creation from image deployment.

# 🗁 What Is a Container Registry?

A container registry stores container images and makes them available to developers, CI/CD systems, and production servers.

A typical workflow looks like this:

```mermaid
flowchart LR
    A["Source Code"] --> B["Docker Build"]
    B --> C["Container Image"]
    C --> D["Container Registry"]
    D --> E["Production Server"]
    E --> F["Docker Container"]
```

For example:

1. A developer writes application code.
2. Docker builds an image.
3. The image is tagged with a version.
4. The image is pushed to a registry.
5. A production server pulls the image.
6. Docker creates a container from that image.

The registry acts as the distribution point between image producers and image consumers.

# 🗁 Registry vs. Repository vs. Image

These terms describe different parts of the container image distribution system.

| Term | Meaning | Example |
|---|---|---|
| Registry | Service that stores repositories | Docker Hub |
| Repository | Collection of related images | `nginx` |
| Image | A specific container image | `nginx:1.27` |
| Tag | Human-readable image reference | `1.27` |
| Digest | Immutable content identifier | `sha256:...` |

Example image reference:

```text
docker.io/library/nginx:1.27
```

Its components are:

* `docker.io`: registry hostname.
* `library`: repository namespace.
* `nginx`: repository name.
* `1.27`: image tag.

A registry can contain many repositories, and each repository can contain multiple image versions.

# 🗁 Types of Container Registries

Container registries can be categorized by access model and deployment architecture.

# 🗁 Public Registries

Public registries allow users to access publicly available container images.

Common examples include:

* Docker Hub.
* GitHub Container Registry.
* Quay.io.
* Public repositories on cloud provider registries.

Public registries are useful for:

* Downloading official base images.
* Sharing open-source applications.
* Publishing publicly available software.
* Using third-party container images.

# 🗁 Private Registries

Private registries restrict access to authorized users and systems.

They are commonly used for storing:

* Internal application images.
* Proprietary software.
* Company-specific base images.
* Production release artifacts.
* Images containing private dependencies.

Authentication and authorization determine who can push, pull, or manage images.

# 🗁 Self-Hosted Registries

A self-hosted registry runs on infrastructure controlled by an organization.

For example, Docker Distribution can be deployed as a registry service.

Advantages include:

* Control over image storage.
* Custom authentication integration.
* Internal network access.
* Organization-specific retention policies.
* Reduced dependency on external registry services.

However, the organization becomes responsible for security updates, storage, backups, availability, and monitoring.

# 🗁 Major Container Registry Services

<escape>**Docker Hub**</escape>

<escape>Docker Hub</escape> is a widely used hosted registry for storing and distributing Docker and OCI container images.

Typical uses:

* Downloading official images.
* Publishing public images.
* Hosting private repositories.
* Sharing images across development environments.

Website: <https://hub.docker.com/>

**GitHub Container Registry**

GitHub Container Registry, commonly called GHCR, stores container images alongside GitHub projects and workflows.

Typical uses:

* Publishing images from GitHub Actions.
* Managing packages associated with repositories.
* Integrating container publishing with GitHub permissions.

Registry hostname:

```text
ghcr.io
```

Website: <https://github.com/features/packages>

**Amazon Elastic Container Registry**

Amazon Elastic Container Registry (ECR) is a managed container registry service integrated with AWS infrastructure.

Typical uses:

* Hosting application images for Amazon ECS.
* Distributing images to Amazon EKS.
* Integrating image publishing with AWS CI/CD services.
* Managing private container repositories.

Website: <https://aws.amazon.com/ecr/>

**Google Artifact Registry**

Google Artifact Registry is a managed artifact repository service that supports container images and other package formats.

Typical uses:

* Hosting images for Google Kubernetes Engine.
* Integrating with Google Cloud Build.
* Managing private container artifacts.
* Controlling access through Google Cloud IAM.

Website: <https://cloud.google.com/artifact-registry>

**Azure Container Registry**

Azure Container Registry (ACR) is Microsoft's managed container registry service.

Typical uses:

* Hosting images for Azure Kubernetes Service.
* Integrating with Azure DevOps.
* Managing private container repositories.
* Distributing images within Azure environments.

Website: <https://azure.microsoft.com/products/container-registry>

# 🗁 Container Registry Architecture

A registry generally contains several logical components.

```mermaid
flowchart TD
    A["Docker Client / CI Pipeline"] --> B["Registry API"]
    B --> C["Authentication and Authorization"]
    B --> D["Image Manifest Storage"]
    B --> E["Image Blob Storage"]
    B --> F["Repository Metadata"]
    D --> G["Image Layers"]
    E --> G
    H["Deployment Server"] --> B
```

**Registry API**

The API handles image upload, download, and repository operations.

**Authentication and Authorization**

Authentication verifies the identity of a client, while authorization determines which operations that client is permitted to perform.

**Manifest Storage**

An image manifest describes the image configuration and references the layers required to construct it.

**Blob Storage**

Blob storage holds image layers and related binary content.

**Repository Metadata**

Metadata organizes images, tags, manifests, and repository information.

# 🗁 Container Image Naming Convention

Container images use a structured naming convention.

General format:

```text
[REGISTRY_HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]
```

Example:

```text
registry.example.com:5000/company/backend-api:2.1.0
```

Components:

| Component | Value |
|---|---|
| Registry | `registry.example.com:5000` |
| Namespace | `company` |
| Repository | `backend-api` |
| Tag | `2.1.0` |

A registry hostname and namespace may be omitted when Docker uses its default registry and repository conventions.

For example:

```bash
docker pull nginx
```

This normally resolves to the `library/nginx` repository on Docker Hub.

# 🗁 OCI Image Specification

The Open Container Initiative (OCI) defines open specifications for container image formats and runtime behavior.

The OCI Image Specification describes how container images are represented and distributed.

Important concepts include:

* Image manifests.
* Image indexes.
* Image configurations.
* Filesystem layers.
* Content digests.

OCI compatibility makes it possible for different container tools and registries to exchange images using standardized formats.

Related specifications:

* OCI Image Specification: <https://github.com/opencontainers/image-spec>
* OCI Distribution Specification: <https://github.com/opencontainers/distribution-spec>
* OCI Runtime Specification: <https://github.com/opencontainers/runtime-spec>

# 🗁 Registry Authentication

Private registries require authentication before users or automation systems can access protected repositories.

Docker supports registry authentication through the `docker login` command.

Example:

```bash
docker login
```

Log in to a specific registry:

```bash
docker login registry.example.com
```

Supply a username:

```bash
docker login \
  --username myuser \
  registry.example.com
```

Docker prompts for a password or access token.

For automated environments, prefer access tokens or short-lived credentials over personal passwords.

Authentication credentials are normally stored in Docker's configured credential store. Without an appropriate credential helper, Docker may store encoded credentials in its configuration file.

Avoid printing credentials in terminal logs or exposing them in CI/CD output.

# 🗁 Registry Security

Container registries are critical infrastructure because compromised images can introduce vulnerabilities into every environment that deploys them.

Important security practices include:

* Use authenticated private repositories for internal images.
* Apply least-privilege access permissions.
* Use short-lived credentials where supported.
* Scan images for known vulnerabilities.
* Protect CI/CD publishing credentials.
* Enable image signing and verification where appropriate.
* Use immutable image references for production deployments.
* Monitor image publishing and access activity.
* Remove obsolete images according to retention policies.
* Prefer trusted base images.

An image should be treated as a deployable software artifact and protected accordingly.

# 🗁 When to Use Each Registry Type

| Requirement | Suitable registry |
|---|---|
| Public open-source images | Public registry |
| Internal company applications | Private registry |
| Full infrastructure control | Self-hosted registry |
| AWS-based infrastructure | Amazon ECR |
| Google Cloud infrastructure | Google Artifact Registry |
| Azure infrastructure | Azure Container Registry |
| GitHub Actions integration | GitHub Container Registry |

The best registry depends on deployment infrastructure, access requirements, cost, availability, compliance, and existing CI/CD integrations.

# 🗁 Summary

Container registries provide centralized storage and distribution for container images.

Important concepts include:

* Public, private, and self-hosted registries.
* Registry, repository, image, tag, and digest.
* Image naming conventions.
* Registry authentication and authorization.
* OCI image and distribution specifications.
* Image security and access control.
* Integration with CI/CD and cloud infrastructure.

Understanding container registries is essential before learning how to push and pull images between development, CI/CD, and production environments.

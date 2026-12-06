# Managed Container Registries

A container registry is a service that stores, manages, and distributes container images.

When developers build a containerized application, they create an image containing the application, its runtime, dependencies, and configuration requirements. The image must be stored somewhere accessible to the systems that deploy and run it.

Container registries provide this storage and distribution capability.

Cloud providers offer managed container registries that integrate with their container execution platforms, identity systems, security services, and CI/CD pipelines.

Examples include:

* Amazon Elastic Container Registry (ECR).
* Azure Container Registry (ACR).
* Google Artifact Registry.

# 🗁 What Is a Container Registry?

A container registry is a centralized repository for storing and distributing container images.

It provides a location where developers and deployment systems can push and pull images.

```mermaid
flowchart TD
    A["Developer"] --> B["Build Container Image"]
    B --> C["Container Registry"]
    C --> D["Development Environment"]
    C --> E["Testing Environment"]
    C --> F["Production Environment"]
```

Instead of building the same image separately in every environment, teams can promote a tested image through different deployment stages.

# 🗁 Why Container Registries Are Important

Container registries provide several important capabilities.

**Centralized Storage**

Store application images in a managed location.

**Image Distribution**

Allow container platforms to retrieve images when deploying workloads.

**Version Management**

Maintain multiple versions of application images.

**Access Control**

Control which users and services can upload, download, or manage images.

**Security Integration**

Support image scanning and integrations with vulnerability management systems.

**CI/CD Integration**

Allow automated pipelines to build, publish, and deploy container images.

**Image Lifecycle Management**

Apply retention and cleanup policies to manage storage.

# 🗁 Container Registry Architecture

```mermaid
flowchart TD
    A["Source Code"] --> B["CI/CD Pipeline"]
    B --> C["Build Container Image"]
    C --> D["Image Validation and Scanning"]
    D --> E["Container Registry"]
    E --> F["Container Platform"]
    F --> G["Running Container"]
    E --> H["Image Lifecycle Policies"]
    E --> I["Access Control"]
```

The registry acts as the distribution point between the image-building process and the container execution environment.

# 🗁 Container Image Structure

A container image consists of multiple layers.

Each layer represents filesystem changes or other image metadata required to construct the final image.

```mermaid
flowchart TD
    A["Application Image"] --> B["Application Layer"]
    A --> C["Dependency Layer"]
    A --> D["Runtime Layer"]
    A --> E["Base Image Layer"]
    A --> F["Image Configuration and Metadata"]
```

Image layers can be reused between images when they share compatible content.

This improves storage efficiency and reduces the amount of data that must be transferred.

# 🗁 Image Names and References

A container image reference identifies an image in a registry.

A typical reference contains:

```text
registry-host/namespace/repository:tag
```

Example:

```text
registry.example.com/my-team/backend-api:1.0.0
```

Components:

| Component | Description |
|---|---|
| Registry Host | Registry endpoint |
| Namespace | Organization or project grouping |
| Repository | Image repository name |
| Tag | Human-readable image identifier |

A registry reference may also identify an image using a digest.

Example:

```text
registry.example.com/my-team/backend-api@sha256:abcdef123456...
```

A digest identifies image content and is useful for immutable deployment references.

# 🗁 Image Tags

Tags provide human-readable names for image versions.

Examples:

```text
backend-api:latest
backend-api:1.0.0
backend-api:1.1.0
backend-api:2.0.0
backend-api:production
backend-api:staging
```

Common tagging strategies include:

**Semantic Versioning**

```text
backend-api:1.0.0
backend-api:1.1.0
backend-api:2.0.0
```

**Git Commit Reference**

```text
backend-api:commit-a1b2c3d
```

**Environment Labels**

```text
backend-api:staging
backend-api:production
```

Avoid relying on mutable tags such as `latest` as the only production deployment reference. The same tag can point to different image content over time.

# 🗁 Public and Private Registries

Container registries can be public or private.

**Public Registry**

Images can be downloaded by users without repository-specific private access.

Examples include public repositories hosted on Docker Hub and public cloud registry repositories.

**Private Registry**

Access is restricted to authorized users and services.

Private registries are commonly used for:

* Internal application images.
* Proprietary software.
* Production workloads.
* Organization-specific base images.
* Controlled deployment pipelines.

Private registries require appropriate authentication and authorization.

# 🗁 Managed Container Registries

Managed container registries provide cloud-hosted image storage and distribution.

| Cloud Provider | Registry Service |
|---|---|
| AWS | Amazon Elastic Container Registry |
| Microsoft Azure | Azure Container Registry |
| Google Cloud | Artifact Registry |

These services integrate with their respective identity and container execution platforms.

# 🗁 Amazon Elastic Container Registry

Amazon Elastic Container Registry (ECR) is AWS's managed container registry.

It supports storing and distributing container images for workloads running on services such as:

* Amazon ECS.
* Amazon EKS.
* AWS Fargate.
* Other compatible container environments.

Important ECR capabilities include:

* Private repositories.
* Public repositories through Amazon ECR Public.
* IAM-based access control.
* Image tags and digests.
* Image scanning capabilities.
* Lifecycle policies.
* Cross-account access configurations.
* Replication options.

**Example image reference:**

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/backend-api:1.0.0
```

# 🗁 Azure Container Registry

Azure Container Registry (ACR) is Microsoft's managed container registry service.

It stores and manages container images and related artifacts.

Common integrations include:

* Azure Container Apps.
* Azure Kubernetes Service.
* Azure Container Instances.
* Azure Pipelines.
* Other container-compatible deployment systems.

Important capabilities include:

* Private repositories.
* Authentication and authorization.
* Managed identity integration.
* Image versioning.
* Geo-replication options in supported tiers.
* Image management and retention.
* Integration with build and deployment pipelines.

**Example image reference:**

```text
myregistry.azurecr.io/backend-api:1.0.0
```

# 🗁 Google Artifact Registry

Google Artifact Registry is a managed artifact storage service that supports container images and other package formats.

It integrates with Google Cloud services such as:

* Google Kubernetes Engine.
* Cloud Run.
* Cloud Build.
* Google Cloud IAM.
* Google Cloud deployment pipelines.

Important capabilities include:

* Docker-compatible repositories.
* Regional and multi-regional repository options.
* IAM-based access control.
* Image versioning and digests.
* Artifact management.
* Integration with CI/CD workflows.

**Example image reference:**

```text
us-central1-docker.pkg.dev/my-project/my-repository/backend-api:1.0.0
```

# 🗁 Registry Architecture Across Cloud Providers

```mermaid
flowchart TD
    A["Developer"] --> B["CI/CD Pipeline"]
    B --> C["Build and Validate Image"]
    C --> D["Managed Registry"]
    D --> E["AWS Container Services"]
    D --> F["Azure Container Services"]
    D --> G["Google Cloud Container Services"]
```

In practice, each cloud provider has its own registry endpoints, authentication methods, permissions, and integration mechanisms.

Cross-cloud image distribution may require additional authentication and transfer configuration.

# 🗁 Registry Authentication

Container platforms and deployment pipelines must authenticate before accessing private images.

Authentication mechanisms vary by registry.

Common approaches include:

* IAM-based authorization.
* Service principals.
* Managed identities.
* Service accounts.
* Short-lived access tokens.
* Registry-specific credentials.

Prefer short-lived credentials and workload identities where supported.

Avoid storing long-lived registry passwords in source code or container images.

# 🗁 Registry Authorization

Authentication establishes identity. Authorization determines what that identity can do.

Typical registry permissions include:

| Permission | Description |
|---|---|
| Pull | Download images |
| Push | Upload images |
| List | View repositories or image metadata |
| Delete | Remove images |
| Manage | Configure repositories and registry settings |

Apply least-privilege permissions.

For example, a production runtime usually needs permission to pull approved images but does not need permission to delete repositories or publish new versions.

# 🗁 Image Pull and Push Workflow

A typical developer workflow includes building an image, authenticating to the registry, tagging the image, and pushing it.

```mermaid
sequenceDiagram
    participant D as Developer
    participant R as Registry
    participant P as Deployment Platform

    D->>D: Build Image
    D->>R: Authenticate
    D->>R: Push Image
    R-->>D: Image Stored
    P->>R: Authenticate
    P->>R: Pull Image
    R-->>P: Image Layers
    P->>P: Start Container
```

The registry distributes image content, while the container platform handles execution.

# 🗁 Image Scanning

Container image scanning identifies known vulnerabilities and potentially unsafe components.

Scanning may examine:

* Operating system packages.
* Application dependencies.
* Known CVEs.
* Outdated libraries.
* Vulnerable base images.
* Image configuration issues.

Scanning results should be evaluated according to vulnerability severity, exploitability, and application exposure.

A useful image security workflow is:

```mermaid
flowchart TD
    A["Build Image"] --> B["Scan Image"]
    B --> C{"Acceptable Risk?"}
    C -->|Yes| D["Publish Image"]
    C -->|No| E["Fix Vulnerabilities"]
    E --> F["Rebuild Image"]
    F --> B
    D --> G["Deploy"]
```

Registry scanning capabilities and scan timing vary by provider and service configuration.

# 🗁 Image Lifecycle Management

Container registries can accumulate large numbers of unused image versions.

Lifecycle policies help control storage consumption.

Typical cleanup targets include:

* Old development images.
* Unused build artifacts.
* Superseded image versions.
* Temporary test images.
* Images older than a retention period.

Example lifecycle policy:

```text
Repository: backend-api

Keep:
- Latest 10 production versions
- Images currently deployed
- Approved release versions

Expire:
- Unused development images older than 30 days
- Temporary test images older than 7 days
```

Retention policies must account for rollback requirements and deployed image references.

# 🗁 Registry Replication

Registry replication copies images between repositories or geographic locations.

It can help with:

* Multi-region deployments.
* Disaster recovery.
* Geographic distribution.
* Cross-account or cross-project image access.
* Reducing image distribution latency.

Replication capabilities and supported configurations differ between registry providers.

# 🗁 Container Registry in CI/CD

A container registry is an important component of a container CI/CD pipeline.

```mermaid
flowchart TD
    A["Git Repository"] --> B["CI Pipeline"]
    B --> C["Build Image"]
    C --> D["Run Tests"]
    D --> E["Scan Image"]
    E --> F["Push to Registry"]
    F --> G["Deployment Pipeline"]
    G --> H["Pull Approved Image"]
    H --> I["Deploy Application"]
    I --> J["Verify Deployment"]
```

The registry provides a consistent artifact source between build and deployment stages.

A good pipeline should build an image once and promote that same image artifact through testing and production.

# 🗁 Registry Security Best Practices

* Use private repositories for internal application images.
* Apply least-privilege registry permissions.
* Prefer workload identity and short-lived credentials.
* Enable supported vulnerability scanning.
* Use trusted base images.
* Pin production images by digest where practical.
* Protect registry access with appropriate network controls.
* Avoid storing secrets in image layers.
* Apply image retention policies.
* Monitor image publishing and deletion activities.
* Review third-party images before using them.
* Separate production and development publishing permissions.

# 🗁 Hands-On Lab: Create a Managed Container Registry

**Objective:** Create a private container registry and publish a container image.

**Prerequisites:**

* A cloud account.
* Docker or another compatible container build tool.
* A simple application.
* Access to the selected cloud provider's CLI.

**Tasks:**

1. Select AWS, Azure, or Google Cloud.
2. Create a private container registry.
3. Configure authentication.
4. Create a simple web application.
5. Write a Dockerfile.
6. Build the image locally.
7. Test the image.
8. Tag the image using the registry's naming format.
9. Push the image to the private registry.
10. Verify that the image appears in the repository.
11. Inspect its tags and digest.
12. Review available security scanning options.
13. Configure an image retention policy.
14. Deploy the image to a compatible container platform.

**Expected Result:**

A private managed container registry containing a versioned application image that can be retrieved by an authorized deployment platform.

# 🗁 Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Authentication fails | Invalid credentials or expired token | Verify registry login |
| Push is denied | Missing repository permissions | Review push authorization |
| Image pull fails | Incorrect image reference | Verify registry, repository, and tag |
| Image not found | Incorrect tag or repository | Inspect available image versions |
| Slow image pull | Large image or network latency | Inspect image layers and network path |
| Vulnerability detected | Vulnerable base image or dependency | Review scan findings |
| Storage usage increases | Old images are retained | Review lifecycle policies |
| Deployment uses unexpected image | Mutable tag was updated | Verify the deployed digest |

# 🗁 Knowledge Check

1. What is a container registry?
2. Why are container registries important in cloud deployments?
3. What is the difference between an image tag and an image digest?
4. What is the difference between a public and private registry?
5. What is Amazon ECR?
6. What is Azure Container Registry?
7. What is Google Artifact Registry?
8. Why should registry authentication use short-lived credentials where possible?
9. What is the purpose of image scanning?
10. How do lifecycle policies help manage registry storage?
11. Why is image replication useful?
12. Why should a production deployment use an immutable image reference where practical?

# 🗁 Summary

Managed container registries provide centralized storage, distribution, access control, and lifecycle management for container images.

Amazon ECR, Azure Container Registry, and Google Artifact Registry integrate container image management with their respective cloud ecosystems.

A reliable registry workflow includes secure authentication, controlled image publishing, vulnerability scanning, version management, retention policies, and integration with automated deployment pipelines.

The next topic explores container image management in greater detail, including image tagging, versioning, optimization, security, and lifecycle practices.

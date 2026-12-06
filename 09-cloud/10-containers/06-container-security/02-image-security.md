# Container Image Security

Container image security is the practice of protecting container images throughout their lifecycle, from development and building to storage, distribution, deployment, and retirement.

A container image contains the application code, runtime, libraries, dependencies, configuration, and filesystem layers required to run a container.

If an image contains vulnerable packages, malicious software, exposed credentials, or insecure configuration, every container created from that image may inherit those weaknesses.

Image security therefore plays a critical role in container security and software supply chain protection.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Container image security fundamentals.
* Image layers and attack surfaces.
* Secure base image selection.
* Image vulnerability scanning.
* Dockerfile security.
* Image minimization.
* Multi-stage builds.
* Image signing and verification.
* Software Bill of Materials.
* Image provenance and attestations.
* Registry security.
* Image access control.
* Image lifecycle management.
* CI/CD image security.
* Container image security tools.

# 🗁 Container Image Security Lifecycle

Container image security must be maintained throughout the image lifecycle.

```mermaid
flowchart TD
    SOURCE["Application Source Code"] --> BUILD["Secure Image Build"]
    BUILD --> SCAN["Vulnerability Scanning"]
    SCAN --> POLICY{"Security Policy Passed?"}
    POLICY -->|No| FIX["Remediate Vulnerabilities"]
    FIX --> BUILD
    POLICY -->|Yes| SIGN["Sign Image"]
    SIGN --> REGISTRY["Trusted Registry"]
    REGISTRY --> VERIFY["Verify Image Before Deployment"]
    VERIFY --> DEPLOY["Deploy Container"]
    DEPLOY --> MONITOR["Monitor and Update"]
```

The lifecycle should include automated security checks, artifact verification, controlled deployment, and continuous maintenance.

# 🗁 Understanding Container Image Layers

Container images are generally composed of multiple filesystem layers.

Each instruction in a Dockerfile may create an image layer, depending on the build instruction and builder behavior.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

CMD ["node", "server.js"]
```

The resulting image contains:

* Base operating system filesystem.
* Node.js runtime.
* Installed dependencies.
* Application source files.
* Runtime configuration.

Layers are reused and cached during builds, but they also affect image size and security.

A vulnerable package in a lower image layer may remain part of the resulting image even if a later instruction removes its files.

# 🗁 Image Attack Surface

Common image security risks include:

| Risk | Description |
|---|---|
| Vulnerable packages | Installed dependencies contain known vulnerabilities. |
| Outdated base image | The image uses unsupported or unpatched components. |
| Exposed credentials | Secrets are embedded in image layers. |
| Malicious dependencies | Packages contain malicious code. |
| Excessive packages | Unnecessary tools increase attack surface. |
| Insecure configuration | Default settings expose unnecessary functionality. |
| Untrusted source | Images originate from unknown publishers. |
| Mutable tags | Image references can point to different content over time. |
| Missing provenance | The origin and build process cannot be verified. |
| Missing signatures | Image authenticity is not cryptographically established. |

# 🗁 Use Trusted Base Images

A base image provides the starting filesystem and runtime environment for a container image.

Choose base images from trusted and maintained sources.

Examples include:

* Official Docker images.
* Verified publisher images.
* Cloud provider-maintained images.
* Enterprise-approved base images.
* Minimal hardened images.

Evaluate a base image using:

* Publisher identity.
* Maintenance status.
* Supported software versions.
* Vulnerability history.
* Package contents.
* Update frequency.
* Architecture support.
* License requirements.

Avoid selecting an image solely because it is popular or has a small download size.

# 🗁 Minimal Base Images

Minimal images contain fewer packages and components than general-purpose operating system images.

Reducing unnecessary components can reduce:

* Image size.
* Number of dependencies.
* Vulnerability exposure.
* Update requirements.
* Potential attack surface.

Common approaches include:

* Alpine-based images.
* Distroless images.
* Minimal Debian-based images.
* Purpose-built runtime images.

Minimal images may not contain a shell, package manager, or common debugging utilities.

This can improve production image minimization but requires appropriate external debugging and observability practices.

# 🗁 Pin Base Image Versions

Avoid relying on an unqualified floating tag such as:

```dockerfile
FROM node:latest
```

The meaning of `latest` can change as publishers update the image.

Prefer an explicitly selected version:

```dockerfile
FROM node:22-alpine
```

For stronger reproducibility, pin the image by digest:

```dockerfile
FROM node:22-alpine@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

A digest identifies a specific image manifest or image index.

Digest pinning helps ensure that a build uses the intended image content, but it does not automatically guarantee that the image remains secure. Pinned images must still be updated when security fixes become available.

# 🗁 Dockerfile Security

Dockerfiles define how container images are built.

Insecure Dockerfile instructions can introduce vulnerabilities and expose sensitive information.

Important security practices include:

* Use trusted base images.
* Pin important dependencies.
* Run applications as non-root.
* Avoid installing unnecessary packages.
* Use multi-stage builds.
* Exclude sensitive files from the build context.
* Avoid hardcoded secrets.
* Minimize writable locations.
* Use explicit image versions.
* Keep build instructions understandable and auditable.

# 🗁 Avoid Embedding Secrets

Never store credentials directly in Dockerfiles.

Insecure example:

```dockerfile
FROM node:22-alpine

ENV DATABASE_PASSWORD=supersecret
ENV API_TOKEN=example-token

COPY . /app

CMD ["node", "/app/server.js"]
```

The values may become accessible through image metadata, build history, configuration inspection, or image layers.

A safer approach is to inject secrets through a secure runtime secret management mechanism.

For build-time secrets, use a supported build secret mechanism instead of embedding credentials in image layers or ordinary build arguments.

# 🗁 Use .dockerignore

The `.dockerignore` file excludes unnecessary or sensitive files from the Docker build context.

Example:

```text
node_modules
.git
.env
.env.*
*.log
coverage
dist
tmp
.DS_Store
```

The correct entries depend on the application and build process.

A `.dockerignore` file helps prevent accidental inclusion of:

* Environment files.
* Credentials.
* Local development dependencies.
* Git history.
* Temporary files.
* Build artifacts that should not be copied.
* Local configuration.

Never assume that files outside the Dockerfile's `COPY` instructions are automatically excluded from the build context.

# 🗁 Multi-Stage Builds

Multi-stage builds separate build dependencies from the final runtime image.

This reduces the number of tools and packages included in production images.

Example:

```dockerfile
FROM node:22-alpine AS builder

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

COPY --from=builder /app/dist ./dist

USER node

CMD ["node", "dist/server.js"]
```

Benefits include:

* Smaller production images.
* Reduced unnecessary dependencies.
* Separation of build and runtime environments.
* Better control over production contents.

Review copied files carefully. Build outputs may accidentally contain source maps, configuration files, or sensitive data.

# 🗁 Image Vulnerability Scanning

Image vulnerability scanning identifies known security weaknesses in operating system packages, application dependencies, and other supported image components.

Scanners commonly compare detected software versions against vulnerability databases.

Scanning can identify:

* Critical vulnerabilities.
* High-severity vulnerabilities.
* Medium-severity vulnerabilities.
* Low-severity vulnerabilities.
* Unsupported packages.
* Outdated dependencies.
* Misconfigurations supported by the scanner.

A vulnerability scanner does not guarantee that an image is secure. Detection depends on package identification, database coverage, available metadata, and scanner capabilities.

# 🗁 Vulnerability Scanning Tools

Common container image scanning tools include:

| Tool | Purpose |
|---|---|
| Trivy | Scans container images, filesystems, repositories, and configurations. |
| Grype | Identifies vulnerabilities in container images and software artifacts. |
| Docker Scout | Analyzes image contents and vulnerability information. |
| Snyk Container | Provides container image and dependency security analysis. |
| Clair | Provides container image vulnerability analysis. |
| Anchore Enterprise | Provides image analysis and policy-based security controls. |

Tool capabilities, supported ecosystems, and licensing vary.

# 🗁 Scan Images with Trivy

Trivy is an open-source security scanner that supports container image vulnerability analysis.

Install Trivy using the official installation instructions for your operating system.

Scan an image:

```bash
trivy image nginx:stable
```

Scan with selected severity levels:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  nginx:stable
```

Generate JSON output:

```bash
trivy image \
  --format json \
  --output image-report.json \
  nginx:stable
```

Scan a local application image:

```bash
docker build -t my-application:v1 .

trivy image my-application:v1
```

Use the results to identify affected packages, available fixes, and remediation priorities.

# 🗁 Scan Images with Grype

Grype is a vulnerability scanner for container images and other software artifacts.

Scan a container image:

```bash
grype nginx:stable
```

Scan a local image:

```bash
docker build -t my-application:v1 .

grype my-application:v1
```

Generate JSON output:

```bash
grype nginx:stable -o json
```

Use the findings to review vulnerable dependencies and prioritize remediation.

# 🗁 Scan Images with Docker Scout

Docker Scout analyzes image contents and provides vulnerability information.

Example:

```bash
docker scout quickview nginx:stable
```

View vulnerabilities:

```bash
docker scout cves nginx:stable
```

Compare image versions:

```bash
docker scout compare nginx:stable --to nginx:latest
```

The exact commands and available features depend on the installed Docker Scout version and account configuration.

# 🗁 Vulnerability Severity

Vulnerabilities are commonly classified using severity levels.

| Severity | General Meaning |
|---|---|
| Critical | Very serious vulnerability with potentially severe impact. |
| High | Significant security risk. |
| Medium | Moderate security risk. |
| Low | Lower-impact security issue. |
| Unknown | Insufficient information for reliable classification. |

Severity alone should not determine remediation priority.

Consider:

* Exploitability.
* Whether the vulnerable component is reachable.
* Whether the affected code is used.
* Exposure of the application.
* Available mitigations.
* Asset importance.
* Available patches.
* Environmental context.

A vulnerability with a lower severity rating may still require urgent attention in a sensitive production environment.

# 🗁 Vulnerability Remediation

When a scanner identifies a vulnerability:

1. Identify the affected package.
2. Determine which image layer introduces it.
3. Check whether a fixed package version exists.
4. Update the base image or dependency.
5. Rebuild the image.
6. Scan the rebuilt image.
7. Test application compatibility.
8. Publish the verified image.
9. Redeploy affected workloads.
10. Monitor the deployed version.

Do not simply suppress vulnerability findings without documenting the reason, risk, and expiration or review conditions.

# 🗁 Image Signing

Image signing uses cryptographic mechanisms to establish the integrity and authenticity of an image artifact.

A signature helps establish that an image corresponds to an artifact approved or produced by a trusted signing identity.

Image signing does not prove that the image is vulnerability-free or that its source code is safe.

Common image signing technologies include:

* Sigstore Cosign.
* Notary-based signing systems.
* Cloud provider artifact signing integrations.

# 🗁 Sign Images with Cosign

Cosign is part of the Sigstore ecosystem and supports container image signing and verification.

Install Cosign using its official installation instructions.

Generate a key pair:

```bash
cosign generate-key-pair
```

This creates a private key and corresponding public key.

Sign an image:

```bash
cosign sign --key cosign.key \
  REGISTRY/PROJECT/IMAGE:TAG
```

Verify the image:

```bash
cosign verify --key cosign.pub \
  REGISTRY/PROJECT/IMAGE:TAG
```

Protect private signing keys carefully. In production, evaluate keyless signing or managed key storage according to organizational security requirements.

# 🗁 Image Digest Verification

Container image tags are mutable references.

For example:

```text
nginx:stable
```

The image associated with this tag may change over time.

A digest provides a content-specific identifier.

Example:

```text
nginx@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

Inspect an image digest:

```bash
docker image inspect nginx:stable \
  --format='{{index .RepoDigests 0}}'
```

Using digest references in deployment configurations helps ensure that the intended image content is deployed.

# 🗁 Software Bill of Materials

A Software Bill of Materials, commonly called SBOM, is an inventory of software components included in an artifact.

An SBOM may contain:

* Package names.
* Package versions.
* Dependencies.
* Licenses.
* Component relationships.
* Package identifiers.
* Supplier information.

SBOMs help security teams understand what software is included in a container image.

They are useful for:

* Vulnerability investigation.
* Dependency tracking.
* Software supply chain transparency.
* License compliance.
* Incident response.
* Regulatory and organizational requirements.

# 🗁 Generate an SBOM with Syft

Syft is an open-source tool for generating software bills of materials.

Scan an image and generate an SBOM:

```bash
syft nginx:stable
```

Generate SPDX JSON:

```bash
syft nginx:stable \
  -o spdx-json \
  > nginx-sbom.spdx.json
```

Generate CycloneDX JSON:

```bash
syft nginx:stable \
  -o cyclonedx-json \
  > nginx-sbom.cdx.json
```

Store SBOMs alongside the corresponding image release artifacts.

# 🗁 Image Provenance and Attestations

Image provenance describes how an artifact was produced.

It can provide information about:

* Source repository.
* Source revision.
* Build system.
* Build process.
* Build dependencies.
* Builder identity.
* Build parameters.

An attestation is a verifiable statement about an artifact.

Attestations can be used to record:

* Build provenance.
* SBOM information.
* Test results.
* Security scan results.
* Approval information.

A deployment policy can require specific provenance or attestations before an image is allowed to run.

# 🗁 Container Registry Security

A container registry stores and distributes container images.

Examples include:

* Amazon Elastic Container Registry.
* Azure Container Registry.
* Google Artifact Registry.
* Docker Hub.
* Harbor.

Registry security is important because registries are part of the software delivery supply chain.

Security practices include:

* Private repositories for internal applications.
* Strong authentication.
* Least-privilege access.
* Image vulnerability scanning.
* Image signing and verification.
* Immutable release references where supported.
* Audit logging.
* Lifecycle policies.
* Controlled image replication.
* Secure network access.

# 🗁 Registry Authentication and Authorization

Authentication verifies the identity of a user or workload.

Authorization determines which operations that identity is allowed to perform.

Common registry permissions include:

| Permission | Purpose |
|---|---|
| Pull | Download images |
| Push | Upload images |
| Delete | Remove images |
| List | View repository contents |
| Administer | Manage registry configuration and permissions |

Use separate identities for image publishing and image consumption.

For example:

* CI/CD identity: push approved images.
* Production workload identity: pull approved images.
* Security team: inspect and manage image policies.
* Registry administrator: manage repository configuration.

Avoid using broad administrative credentials in ordinary build pipelines.

# 🗁 Image Tagging Strategy

A consistent image tagging strategy improves traceability and release management.

Common tag formats include:

```text
application:1.0.0
application:1.0.1
application:2.0.0
application:build-105
application:git-a1b2c3d
```

Useful tagging practices:

* Use semantic versions for releases where appropriate.
* Include build identifiers.
* Associate images with source revisions.
* Avoid relying on `latest` for production deployments.
* Record image digests.
* Preserve rollback versions.
* Use immutable release references where supported.

Tags are labels, not guaranteed immutable identities. Use digests when exact image content must be referenced.

# 🗁 Image Lifecycle Management

Container images should have defined retention and cleanup policies.

A typical image lifecycle includes:

```mermaid
flowchart TD
    BUILD["Build Image"] --> TEST["Test Image"]
    TEST --> SCAN["Security Scan"]
    SCAN --> APPROVE["Approve Release"]
    APPROVE --> PUBLISH["Publish to Registry"]
    PUBLISH --> DEPLOY["Deploy"]
    DEPLOY --> MAINTAIN["Maintain and Monitor"]
    MAINTAIN --> UPDATE["Rebuild or Patch"]
    UPDATE --> TEST
    MAINTAIN --> RETIRE["Retire Image"]
```

Lifecycle policies should consider:

* Current production images.
* Supported release versions.
* Rollback requirements.
* Compliance retention.
* Security incident investigations.
* Development and temporary images.
* Storage costs.

Do not automatically delete images that are still referenced by production deployments or required for rollback.

# 🗁 CI/CD Image Security

CI/CD pipelines should enforce image security before deployment.

A secure image pipeline can include:

1. Source code validation.
2. Dependency review.
3. Secure image build.
4. Vulnerability scanning.
5. SBOM generation.
6. Image signing.
7. Provenance generation.
8. Policy evaluation.
9. Registry publication.
10. Deployment verification.

Example conceptual pipeline:

```mermaid
flowchart TD
    CODE["Source Commit"] --> BUILD["Build Image"]
    BUILD --> TEST["Application Tests"]
    TEST --> SCAN["Image Vulnerability Scan"]
    SCAN --> SBOM["Generate SBOM"]
    SBOM --> SIGN["Sign Image and Record Provenance"]
    SIGN --> POLICY{"Policy Passed?"}
    POLICY -->|No| BLOCK["Block Release"]
    POLICY -->|Yes| PUSH["Push to Registry"]
    PUSH --> VERIFY["Verify Deployment Artifact"]
    VERIFY --> DEPLOY["Deploy to Environment"]
```

The pipeline should fail or require approval when security policies are violated.

# 🗁 Kubernetes Image Security

Kubernetes deployments should reference trusted images and enforce appropriate image policies.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-application
spec:
  replicas: 2
  selector:
    matchLabels:
      app: secure-application
  template:
    metadata:
      labels:
        app: secure-application
    spec:
      containers:
        - name: application
          image: registry.example.com/application@sha256:REPLACE_WITH_VERIFIED_DIGEST
          imagePullPolicy: IfNotPresent
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
```

The image reference uses a digest placeholder to demonstrate immutable artifact selection.

Kubernetes admission controls can enforce policies such as:

* Approved registries.
* Required image signatures.
* Required attestations.
* Disallowed image tags.
* Approved image provenance.
* Vulnerability policy requirements.

The specific enforcement mechanism depends on the cluster and installed policy tooling.

# 🗁 Cloud Image Security Services

Cloud platforms provide managed image security capabilities.

| Platform | Registry | Security Capabilities |
|---|---|---|
| AWS | Amazon ECR | Image scanning, IAM integration, lifecycle policies, replication |
| Azure | Azure Container Registry | Supported image scanning integrations, Microsoft Entra integration, content trust integrations |
| Google Cloud | Artifact Registry | IAM, vulnerability scanning integrations, artifact metadata and security integrations |

Feature availability, scanning coverage, and signing integrations depend on service configuration, region, edition, and current provider capabilities.

# 🗁 Image Security Best Practices

**Image Construction**

* Use trusted base images.
* Pin important image references.
* Prefer minimal runtime images.
* Use multi-stage builds.
* Keep build tools out of production images.
* Apply `.dockerignore`.
* Avoid embedding secrets.
* Run applications as non-root.

**Image Analysis**

* Scan images regularly.
* Prioritize exploitable vulnerabilities.
* Generate SBOMs.
* Review package provenance.
* Verify software dependencies.
* Rebuild images when vulnerabilities are fixed.

**Artifact Integrity**

* Sign production images.
* Verify signatures before deployment.
* Record image digests.
* Generate build provenance.
* Protect signing credentials.
* Restrict registry permissions.

**Image Operations**

* Maintain image retention policies.
* Preserve rollback artifacts.
* Remove obsolete images safely.
* Monitor registry activity.
* Review deployed image versions.
* Rebuild and redeploy patched images.

# 🗁 Practical Lab: Scan a Container Image

**Objective**

Build an application image and inspect it for known vulnerabilities using Trivy.

**Step 1: Build an image**

```bash
docker build -t security-lab:v1 .
```

**Step 2: Scan the image**

```bash
trivy image security-lab:v1
```

**Step 3: Focus on important vulnerabilities**

```bash
trivy image \
  --severity HIGH,CRITICAL \
  security-lab:v1
```

**Step 4: Save the report**

```bash
trivy image \
  --format json \
  --output security-report.json \
  security-lab:v1
```

**Step 5: Review the results**

Identify:

* Vulnerable package.
* Installed version.
* Fixed version, if available.
* Vulnerability identifier.
* Severity.
* Available remediation.

**Step 6: Update the image**

Update the affected base image or application dependencies.

**Step 7: Rebuild and scan again**

```bash
docker build -t security-lab:v2 .

trivy image security-lab:v2
```

Compare the findings and verify that the intended vulnerabilities have been resolved.

# 🗁 Practical Lab: Generate an SBOM

**Objective**

Generate an SBOM for a container image using Syft.

**Step 1: Scan the image**

```bash
syft nginx:stable
```

**Step 2: Generate SPDX output**

```bash
syft nginx:stable \
  -o spdx-json \
  > nginx-sbom.spdx.json
```

**Step 3: Generate CycloneDX output**

```bash
syft nginx:stable \
  -o cyclonedx-json \
  > nginx-sbom.cdx.json
```

**Step 4: Review the SBOM**

Inspect package names, versions, and dependency information.

**Step 5: Associate the SBOM with the image release**

Store the SBOM with the image release metadata so that the artifact and its component inventory remain traceable.

# 🗁 Practical Lab: Sign and Verify an Image

**Objective**

Use Cosign to sign a container image and verify its signature.

**Step 1: Generate a signing key pair**

```bash
cosign generate-key-pair
```

**Step 2: Identify the image**

Use an image reference in a registry that you control:

```text
REGISTRY/PROJECT/IMAGE:TAG
```

**Step 3: Sign the image**

```bash
cosign sign --key cosign.key \
  REGISTRY/PROJECT/IMAGE:TAG
```

**Step 4: Verify the signature**

```bash
cosign verify --key cosign.pub \
  REGISTRY/PROJECT/IMAGE:TAG
```

**Step 5: Protect the private key**

Store the private key in an appropriately protected secret-management or key-management system.

Do not commit private signing keys to a source repository.

# 🗁 Common Image Security Mistakes

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Using untrusted base images | Malicious or vulnerable components | Use verified publishers |
| Using floating tags | Unpredictable image changes | Pin versions and digests |
| Embedding credentials | Secret exposure | Use secure secret management |
| Installing unnecessary packages | Increased attack surface | Minimize image contents |
| Skipping vulnerability scans | Known vulnerabilities remain undetected | Scan during build and maintenance |
| Ignoring SBOMs | Poor dependency visibility | Generate and retain SBOMs |
| No image signing | Weak artifact authenticity verification | Sign and verify images |
| Unrestricted registry access | Unauthorized image modification | Apply least privilege |
| Deleting rollback images | Recovery difficulties | Maintain retention policies |
| Ignoring provenance | Unverified build origin | Generate and verify attestations |

# 🗁 Knowledge Check

1. What is container image security?
2. Why are image layers important for security?
3. What is the purpose of a trusted base image?
4. Why should floating image tags be avoided in production?
5. What is the difference between an image tag and digest?
6. How does `.dockerignore` improve security?
7. What is the purpose of multi-stage builds?
8. What does vulnerability scanning detect?
9. What is the difference between Trivy and Syft?
10. What is image signing?
11. What does Cosign do?
12. What is an SBOM?
13. What is image provenance?
14. Why should registry permissions follow least privilege?
15. Why should production image references use immutable identifiers?
16. How should a CI/CD pipeline enforce image security?
17. Why is image scanning not a complete security guarantee?
18. What information should be retained during image lifecycle management?

# 🗁 Summary

Container image security protects the software artifacts used to create and deploy containers.

A strong image security strategy includes:

* Trusted and maintained base images.
* Minimal image contents.
* Secure Dockerfiles.
* Multi-stage builds.
* Vulnerability scanning.
* Software Bill of Materials.
* Image signing and verification.
* Build provenance.
* Registry access control.
* Controlled image lifecycle management.
* CI/CD security enforcement.

Images should be continuously reviewed and updated. Secure image creation, artifact verification, and controlled deployment help establish a trustworthy container software supply chain.

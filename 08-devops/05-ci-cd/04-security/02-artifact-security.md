# Artifact Security

Artifact security is the practice of protecting software artifacts throughout their lifecycle, from creation and storage to distribution and deployment.

In CI/CD pipelines, artifacts are generated during build and packaging stages. They may include executable files, container images, libraries, deployment packages, and other outputs required to run software.

If an attacker modifies an artifact, they may introduce malicious code into an otherwise trusted application.

Artifact security ensures that software outputs remain authentic, trustworthy, traceable, and protected against unauthorized modification.

# 🗁 Understanding Software Artifacts

### 🖆 What Is a Software Artifact?

A software artifact is a file or package produced or consumed by a software development and delivery process.

Common examples include:

| Artifact | Description |
|---|---|
| JAR | Java application package |
| WAR | Java web application package |
| ZIP | Compressed application package |
| TAR | Archive containing application files |
| Docker image | Containerized application |
| NPM package | JavaScript package |
| Python wheel | Distributable Python package |
| Binary executable | Compiled application |
| Helm chart | Kubernetes application package |
| Terraform module | Reusable infrastructure configuration |

Artifacts are commonly stored in artifact repositories or container registries.

### 🖆 Artifact Lifecycle

A typical artifact lifecycle includes:

```mermaid
flowchart TD
    A["Source Code"] --> B["Build"]
    B --> C["Test"]
    C --> D["Package"]
    D --> E["Scan"]
    E --> F["Sign"]
    F --> G["Publish"]
    G --> H["Deploy"]
    H --> I["Monitor"]
```

Each stage introduces potential security risks.

For example:

* Build systems may be compromised.
* Dependencies may contain malicious code.
* Packaging processes may introduce unexpected files.
* Registries may be accessed by unauthorized users.
* Artifacts may be replaced after verification.

### 🖆 Artifact Integrity

Integrity means an artifact has not been modified unexpectedly.

A cryptographic hash can help detect modifications.

Example:

```bash
sha256sum application.tar.gz
```

Example output:

```text
a4f8c2... application.tar.gz
```

If the artifact changes, its SHA-256 hash will almost certainly change.

A hash verifies content equality against a trusted expected value. It does not independently prove who created the artifact or whether its original contents were safe.

# 🗁 Artifact Security Threats

### 🖆 Artifact Tampering

Artifact tampering occurs when an unauthorized party modifies a software package.

Possible consequences include:

* Malicious code execution.
* Backdoor installation.
* Credential theft.
* Data exfiltration.
* Unauthorized system access.

An attacker who can replace an artifact in a registry may compromise every deployment that consumes it.

### 🖆 Dependency Confusion

Dependency confusion occurs when a package manager downloads an unintended package because of package naming or source-resolution behavior.

For example, an organization may use an internal package named:

```text
company-auth-library
```

An attacker may publish a malicious public package with the same name and attempt to make the package manager resolve the public package instead.

Mitigations include:

* Use controlled package registries.
* Configure trusted package sources.
* Reserve internal package names where possible.
* Use explicit package scopes.
* Pin dependency versions.
* Verify package integrity.

### 🖆 Malicious Dependencies

An application may include a compromised third-party dependency.

The malicious code may execute during:

* Package installation.
* Application startup.
* Build processes.
* Runtime execution.

Dependency scanning and provenance verification help reduce this risk.

### 🖆 Artifact Substitution

Artifact substitution happens when a legitimate artifact is replaced with another file before deployment.

For example:

```text
Expected: application:v1.4.0
Received: application:v1.4.0 (modified)
```

Using immutable artifact references, cryptographic verification, and signed provenance helps prevent substitution.

### 🖆 Registry Compromise

An attacker who gains access to an artifact registry may:

* Upload malicious packages.
* Replace existing artifacts.
* Delete trusted versions.
* Steal proprietary software.
* Modify package metadata.

Registry access should be restricted and audited.

# 🗁 Artifact Repositories

### 🖆 What Is an Artifact Repository?

An artifact repository is a centralized system for storing, managing, and distributing software packages.

It allows CI/CD pipelines to publish build outputs and deployment systems to retrieve them.

Common artifact repository solutions include:

* <Entity value="JFrog Artifactory" category="software" disambig="Universal artifact repository manager"/>.
* <Entity value="Sonatype Nexus Repository" category="software" disambig="Software artifact and dependency repository manager"/>.
* <Entity value="GitHub Packages" category="software" disambig="GitHub package hosting service"/>.
* <Entity value="GitLab Package Registry" category="software" disambig="GitLab integrated package repository"/>.
* <Entity value="Amazon Elastic Container Registry" category="software" disambig="AWS managed container image registry"/>.

### 🖆 Repository Types

| Repository Type | Purpose |
|---|---|
| Local repository | Stores internally produced artifacts |
| Remote repository | Proxies external package repositories |
| Virtual repository | Combines multiple repositories |
| Container registry | Stores container images |
| Package registry | Stores language-specific packages |

### 🖆 Repository Security Controls

Important security controls include:

* Authentication.
* Role-based access control.
* Immutable release policies.
* Transport encryption.
* Audit logging.
* Vulnerability scanning.
* Retention policies.
* Artifact signing and verification.

# 🗁 Artifact Versioning and Immutability

### 🖆 Artifact Versioning

Versioning identifies different releases of a software artifact.

Example:

```text
myapp:1.0.0
myapp:1.1.0
myapp:1.2.0
myapp:2.0.0
```

A consistent versioning strategy improves traceability and deployment reliability.

Semantic Versioning commonly follows:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
2.4.1
```

* `2`: Major version.
* `4`: Minor version.
* `1`: Patch version.

### 🖆 Immutable Artifacts

An immutable artifact cannot be silently replaced after publication under the same release identity.

For example, after publishing:

```text
myapp:1.2.0
```

the registry should prevent another upload from overwriting that release.

This ensures that the same artifact reference continues to identify the same content.

### 🖆 Avoid Mutable Production Tags

Tags such as `latest` are convenient but can refer to different images over time.

Example:

```bash
docker pull nginx:latest
```

The image returned may change when a new release is published.

For production deployments, prefer a specific version or immutable digest.

```bash
docker pull nginx:1.27
```

An even stronger reference uses a content digest:

```bash
docker pull nginx@sha256:EXAMPLE_DIGEST
```

The digest above is illustrative, not a valid image digest.

### 🖆 Why Immutability Matters

Immutability provides:

* Predictable deployments.
* Reliable rollback.
* Better auditability.
* Reproducible release identification.
* Reduced artifact substitution risk.

# 🗁 Artifact Checksums and Verification

### 🖆 Cryptographic Checksums

A checksum is a digest calculated from artifact contents.

Common algorithms include:

| Algorithm | Security Status |
|---|---|
| MD5 | Cryptographically broken |
| SHA-1 | Cryptographically broken for collision resistance |
| SHA-256 | Widely used and suitable for integrity verification |
| SHA-512 | Widely used cryptographic hash |

Use SHA-256 or another approved modern cryptographic hash algorithm.

### 🖆 Generate a Checksum

Linux:

```bash
sha256sum application.tar.gz
```

macOS:

```bash
shasum -a 256 application.tar.gz
```

PowerShell:

```powershell
Get-FileHash application.tar.gz -Algorithm SHA256
```

### 🖆 Verify a Checksum

Linux:

```bash
sha256sum -c application.sha256
```

Example checksum file:

```text
a4f8c2...  application.tar.gz
```

The expected checksum must come from a trusted source.

If an attacker can modify both the artifact and its checksum file, checksum verification alone will not protect against tampering.

### 🖆 Verify Docker Image Digests

Inspect an image:

```bash
docker image inspect nginx:1.27
```

Pull an image by digest:

```bash
docker pull nginx@sha256:EXPECTED_DIGEST
```

Using a digest ensures that the deployment references specific image content rather than relying only on a mutable tag.

# 🗁 Artifact Signing

### 🖆 What Is Artifact Signing?

Artifact signing uses cryptographic keys to establish the authenticity and integrity of software artifacts.

A publisher signs an artifact using a private key.

A consumer verifies the signature using the corresponding public key or trusted verification identity.

```mermaid
flowchart TD
    A["Build Artifact"] --> B["Calculate Digest"]
    B --> C["Sign Digest"]
    C --> D["Publish Artifact"]
    D --> E["Download Artifact"]
    E --> F["Verify Signature"]
    F --> G{"Valid?"}
    G -->|Yes| H["Accept Artifact"]
    G -->|No| I["Reject Artifact"]
```

### 🖆 Digital Signature Components

A digital signature system typically involves:

* Private key: Used to create signatures.
* Public key: Used to verify signatures.
* Digest: Represents the artifact contents.
* Signature: Cryptographic proof associated with the signed digest.
* Trust policy: Determines which identities or keys are trusted.

The private signing key must be protected carefully.

### 🖆 Signing with Cosign

<Entity value="Cosign" category="software" disambig="Container image and software artifact signing tool from the Sigstore project"/> is a tool for signing and verifying container images and other artifacts.

Example signing with a locally managed key pair:

```bash
cosign generate-key-pair
```

Sign an image:

```bash
cosign sign --key cosign.key \
  registry.example.com/myapp:v1.0.0
```

Verify an image:

```bash
cosign verify --key cosign.pub \
  registry.example.com/myapp:v1.0.0
```

The signing key must be stored securely and managed according to the organization's key-management policy.

Cosign also supports keyless signing through Sigstore identity and transparency infrastructure.

### 🖆 Why Sign Artifacts?

Artifact signing helps establish:

* Artifact authenticity.
* Content integrity.
* Publisher identity.
* Deployment trust.
* Supply-chain verification.

A valid signature proves that an artifact matches the signed content and satisfies the verification identity or key policy. It does not prove that the software is vulnerability-free.

# 🗁 Software Supply Chain Security

### 🖆 Understanding the Software Supply Chain

The software supply chain includes every component and process involved in creating and delivering software.

```mermaid
flowchart LR
    A["Source Code"] --> B["Dependencies"]
    B --> C["Build System"]
    C --> D["Artifact"]
    D --> E["Registry"]
    E --> F["Deployment"]
    F --> G["Production"]
```

An attacker may target any stage.

Supply-chain security protects the integrity and trustworthiness of these components and processes.

### 🖆 Software Bill of Materials (SBOM)

An SBOM is a structured inventory of software components and dependencies included in an application.

It helps teams understand what software is present in a build.

Common SBOM formats include:

* SPDX.
* CycloneDX.

An SBOM can include:

* Component names.
* Component versions.
* Package identifiers.
* Dependency relationships.
* Supplier information.
* License information.

Example conceptual SBOM:

```json
{
  "application": "myapp",
  "version": "1.0.0",
  "components": [
    {
      "name": "express",
      "version": "4.21.0"
    },
    {
      "name": "lodash",
      "version": "4.17.21"
    }
  ]
}
```

This is a simplified illustrative structure, not a complete SPDX or CycloneDX document.

### 🖆 Generate an SBOM

Syft can generate software bills of materials.

Example:

```bash
syft dir:. -o cyclonedx-json > sbom.json
```

For a container image:

```bash
syft myapp:1.0.0 -o spdx-json > sbom.spdx.json
```

The generated SBOM should be associated with the exact artifact it describes.

### 🖆 SBOM Security Benefits

An SBOM helps organizations:

* Identify vulnerable dependencies.
* Track third-party components.
* Investigate security incidents.
* Evaluate licensing obligations.
* Respond to newly disclosed vulnerabilities.
* Understand software composition.

An SBOM is an inventory, not proof that every component is secure.

# 🗁 Build Provenance and Attestations

### 🖆 What Is Build Provenance?

Build provenance is verifiable information describing how an artifact was produced.

It can record:

* Source repository.
* Source revision.
* Build system.
* Build parameters.
* Build environment.
* Dependencies.
* Output artifact identity.

Provenance allows consumers to evaluate whether an artifact was created through an approved build process.

### 🖆 SLSA Framework

<Entity value="SLSA" category="software security framework" disambig="Supply-chain Levels for Software Artifacts framework"/> is a security framework for improving software supply-chain integrity.

It defines requirements and maturity levels for protecting the software build and distribution process.

SLSA focuses on areas such as:

* Build integrity.
* Provenance.
* Build platform security.
* Source integrity.
* Artifact verification.

The exact requirements depend on the SLSA version and target level.

### 🖆 Attestations

An attestation is a verifiable statement about an artifact.

Examples include:

* Build provenance.
* SBOM statements.
* Vulnerability scan results.
* Test results.
* Policy evaluation results.

Attestations can be signed and associated with an artifact digest.

This allows deployment systems to enforce policies before accepting software.

### 🖆 Provenance Verification Workflow

```mermaid
flowchart TD
    A["Artifact"] --> B["Retrieve Attestation"]
    B --> C["Verify Signature"]
    C --> D["Inspect Provenance"]
    D --> E["Validate Source and Builder"]
    E --> F{"Policy Passed?"}
    F -->|Yes| G["Allow Deployment"]
    F -->|No| H["Reject Deployment"]
```

# 🗁 Secure Artifact Handling in CI/CD

### 🖆 Build Once, Deploy Many

A reliable release strategy builds an artifact once and promotes that same artifact through different environments.

Example:

```mermaid
flowchart LR
    A["Source"] --> B["Build"]
    B --> C["Artifact v1.0.0"]
    C --> D["Development"]
    D --> E["Staging"]
    E --> F["Production"]
```

Do not rebuild the application independently for every environment if the goal is to deploy identical software.

Environment-specific configuration should be supplied separately from the immutable application artifact.

### 🖆 Artifact Promotion

Artifact promotion moves an already validated artifact from one release stage to another.

A typical process is:

1. Build the application.
2. Run automated tests.
3. Scan dependencies and artifact contents.
4. Generate an SBOM.
5. Sign the artifact.
6. Publish it to a trusted registry.
7. Deploy to staging.
8. Validate staging.
9. Promote the same artifact to production.

This reduces inconsistencies between tested and deployed software.

### 🖆 Restrict Artifact Publishing

Only trusted CI/CD jobs should have permission to publish release artifacts.

Use:

* Separate read and write credentials.
* Protected release branches.
* Restricted publishing workflows.
* Registry authentication.
* Auditable publishing permissions.

Avoid giving untrusted pull request workflows permission to publish production artifacts.

# 🗁 Practical CI/CD Example

### 🖆 GitHub Actions: Build and Publish a Container Image

The following workflow builds an image, pushes it to GitHub Container Registry, and generates an artifact digest.

```yaml
name: Build and Publish

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push
        id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/example/myapp:${{ github.sha }}

      - name: Display Image Digest
        run: |
          echo "Image digest: ${{ steps.build.outputs.digest }}"
```

The workflow:

* Checks out the source code.
* Configures Docker Buildx.
* Authenticates with GHCR.
* Builds and publishes an image.
* Uses the commit SHA as the image tag.
* Exposes the resulting image digest.

The example uses a repository-specific image name placeholder. Replace it with the appropriate registry namespace and image name.

### 🖆 Deploy by Digest

A deployment should reference the exact image digest produced by the build.

Example Kubernetes image reference:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: ghcr.io/example/myapp@sha256:EXPECTED_DIGEST
```

Replace `EXPECTED_DIGEST` with the actual digest generated by the build.

This prevents a mutable tag from silently changing the deployed image content.

# 🗁 Artifact Security Best Practices

### 🖆 Protect Artifact Repositories

* Require authentication.
* Enforce role-based permissions.
* Use encrypted connections.
* Restrict publishing access.
* Enable audit logging.
* Configure retention policies.

### 🖆 Ensure Artifact Integrity

* Generate cryptographic checksums.
* Verify artifacts before deployment.
* Use immutable release references.
* Prefer digest-based container image deployment.
* Reject unexpected artifact modifications.

### 🖆 Establish Artifact Authenticity

* Sign release artifacts.
* Protect private signing keys.
* Verify signatures before deployment.
* Establish trusted signing identities.
* Use transparency and verification infrastructure where appropriate.

### 🖆 Secure the Build Process

* Use trusted build runners.
* Pin critical dependencies and actions.
* Restrict workflow permissions.
* Protect build credentials.
* Isolate untrusted builds.
* Record build provenance.

### 🖆 Maintain Software Inventory

* Generate SBOMs.
* Scan dependencies.
* Track artifact versions.
* Associate scan results with artifact digests.
* Monitor vulnerability disclosures.

# 🗁 Practical Exercises

### 🖆 Exercise: Artifact Checksums

1. Create a sample application archive.
2. Generate a SHA-256 checksum.
3. Modify one file in the archive.
4. Generate the checksum again.
5. Compare both results.
6. Verify that the original checksum no longer matches.

### 🖆 Exercise: Immutable Container Images

1. Build a Docker image.
2. Push it to a test registry.
3. Retrieve its digest.
4. Deploy the image using its digest.
5. Attempt to replace the same release tag.
6. Configure registry policies to prevent release overwrites.

### 🖆 Exercise: Generate an SBOM

1. Install Syft.
2. Generate an SBOM for a Node.js application.
3. Inspect the dependency inventory.
4. Identify outdated dependencies.
5. Associate the SBOM with the application release.
6. Repeat the process for a container image.

### 🖆 Exercise: Sign and Verify an Artifact

1. Install Cosign.
2. Generate a test signing key pair.
3. Build a container image.
4. Sign the image.
5. Verify the signature.
6. Test verification with an incorrect public key.
7. Observe the verification failure.

### 🖆 Exercise: Build Provenance

1. Create a GitHub Actions build workflow.
2. Build and publish a container image.
3. Generate provenance for the artifact.
4. Inspect the provenance statement.
5. Verify the attestation.
6. Confirm that the source revision matches the intended release.

# 🗁 Key Takeaways

* Artifact security protects software outputs throughout their lifecycle.
* Artifacts include binaries, packages, libraries, container images, and deployment files.
* Artifact repositories require authentication, access control, and audit logging.
* Immutable artifacts improve deployment consistency and rollback reliability.
* Cryptographic hashes detect content changes when compared against trusted values.
* Digital signatures help verify artifact authenticity and integrity.
* SBOMs provide inventories of software components and dependencies.
* Build provenance records how an artifact was produced.
* SLSA provides a framework for improving software supply-chain security.
* Build once and promote the same artifact through development, staging, and production.
* Production deployments should verify artifact identity and trust before execution.

# Container Image Security

Container image security is the practice of protecting container images against vulnerabilities, malicious components, unauthorized modifications, and software supply-chain attacks.

A container image contains application code, runtime dependencies, system libraries, configuration files, and other components required to run an application.

Because containers are created from images, an insecure image can introduce vulnerabilities into development, testing, staging, and production environments.

Image security focuses on ensuring that images are trustworthy, minimally constructed, regularly scanned, properly verified, and safely distributed.

# 🗁 What Is Container Image Security?

Container image security involves protecting images throughout their lifecycle.

Important activities include:

* Selecting trusted base images.
* Managing application dependencies.
* Scanning vulnerabilities.
* Minimizing image size and attack surface.
* Preventing secrets from entering image layers.
* Verifying image integrity and provenance.
* Managing image versions and tags.
* Controlling registry access.
* Rebuilding and updating vulnerable images.

Image security is an important component of container security and software supply-chain security.

# 🗁 Container Image Lifecycle

An image typically passes through several stages before reaching production.

```mermaid
flowchart TD
    A["Base Image Selection"] --> B["Dockerfile Development"]
    B --> C["Image Build"]
    C --> D["Vulnerability Scanning"]
    D --> E{"Security Checks Passed?"}
    E -->|No| F["Fix Vulnerabilities"]
    F --> C
    E -->|Yes| G["Image Signing"]
    G --> H["Registry Storage"]
    H --> I["Image Verification"]
    I --> J["Deployment"]
    J --> K["Runtime Monitoring"]
```

Security controls should be integrated into every stage rather than applied only before deployment.

# 🗁 Trusted Base Images

A base image provides the starting filesystem and runtime environment for an application image.

Choosing an untrusted or poorly maintained base image can introduce vulnerabilities before application dependencies are even installed.

Prefer:

* Official images from trusted publishers.
* Images maintained by reputable organizations.
* Minimal operating system images.
* Images with active security maintenance.
* Images with documented release and update policies.

Examples include:

* Official Node.js images.
* Official Python images.
* Official PostgreSQL images.
* Official Nginx images.
* Minimal images such as Alpine and distroless variants.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

CMD ["node", "server.js"]
```

The `node:22-alpine` image provides a Node.js runtime based on Alpine Linux.

However, a smaller image is not automatically a more secure image. Its maintenance status, dependencies, configuration, and vulnerability exposure must also be evaluated.

# 🗁 Pinning Base Image Versions

Using floating tags can make builds less predictable.

For example:

```dockerfile
FROM node:22
```

The tag may point to a different image after the publisher updates it.

A more specific tag provides better version control:

```dockerfile
FROM node:22.12.0-alpine3.21
```

For stronger reproducibility and integrity, pin the image by digest:

```dockerfile
FROM node:22-alpine@sha256:0123456789abcdef...
```

The digest shown above is illustrative; use the actual digest published for the image you intend to use.

An image digest identifies a specific image manifest or index and prevents a tag from silently resolving to a different image.

A practical approach is to combine:

* Version-controlled image references.
* Digest pinning.
* Automated update checks.
* Regular vulnerability scanning.

# 🗁 Minimal Base Images

Minimal images contain fewer operating system packages and utilities than general-purpose images.

Reducing unnecessary components helps reduce the attack surface.

Common image approaches include:

| Image type | Characteristics |
|---|---|
| Full distribution | General-purpose operating system environment |
| Slim image | Reduced package set |
| Alpine image | Small image based on Alpine Linux |
| Distroless image | Contains application runtime dependencies without a general-purpose shell and package manager |
| Scratch image | Empty base filesystem |

Example using a distroless image:

```dockerfile
FROM node:22 AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM gcr.io/distroless/nodejs22-debian12

WORKDIR /app

COPY --from=build /app/dist ./dist

CMD ["dist/server.js"]
```

Distroless images reduce the number of unnecessary tools available inside the runtime container.

However, they may require different debugging and operational workflows because they do not include a conventional shell or package manager.

# 🗁 Multi-Stage Builds for Image Security

Multi-stage builds separate build-time dependencies from production runtime dependencies.

This prevents unnecessary compilers, development tools, and temporary build files from being included in the final image.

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

CMD ["node", "dist/server.js"]
```

Benefits include:

* Smaller production images.
* Fewer unnecessary packages.
* Reduced attack surface.
* Separation of build and runtime environments.
* Easier production dependency management.

Multi-stage builds do not automatically guarantee secure images. Each stage and the final image still require appropriate security review.

# 🗁 Vulnerability Scanning

Vulnerability scanning identifies known security weaknesses in container images.

Scanners inspect operating system packages, application dependencies, and other image components.

They compare detected software versions against vulnerability databases.

Common vulnerability classifications include:

| Severity | Meaning |
|---|---|
| Critical | Potentially severe security impact |
| High | Significant security risk |
| Medium | Moderate security risk |
| Low | Limited security impact |
| Unknown | Severity cannot be determined |

Severity alone should not determine whether a vulnerability blocks deployment.

Consider:

* Whether the vulnerable component is actually present at runtime.
* Whether the vulnerable functionality is reachable.
* Whether an exploit is publicly available.
* Whether a fix is available.
* Whether compensating controls exist.

# 🗁 Trivy

<text> </text>Trivy is an open-source security scanner that can inspect container images, filesystems, repositories, and other software artifacts.

Scan an image:

```bash
trivy image nginx:stable
```

Scan an application image:

```bash
trivy image my-app:1.0.0
```

Show only high and critical vulnerabilities:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  my-app:1.0.0
```

Generate JSON output:

```bash
trivy image \
  --format json \
  --output report.json \
  my-app:1.0.0
```

Scan an image and fail when high or critical vulnerabilities are found:

```bash
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  my-app:1.0.0
```

The exit code can be used by CI/CD pipelines to enforce vulnerability policies.

# 🗁 Docker Scout

Docker Scout provides image analysis and vulnerability insights.

Analyze an image:

```bash
docker scout quickview my-app:1.0.0
```

View detected vulnerabilities:

```bash
docker scout cves my-app:1.0.0
```

Compare an image against a base image:

```bash
docker scout compare \
  my-app:1.0.0 \
  --to nginx:stable
```

Docker Scout can help identify vulnerable packages, outdated dependencies, and opportunities to improve image security.

# 🗁 Grype

Grype is a vulnerability scanner for container images and filesystems.

Scan an image:

```bash
grype my-app:1.0.0
```

Filter results by severity:

```bash
grype my-app:1.0.0 \
  --only-fixed \
  --fail-on high
```

Generate JSON output:

```bash
grype my-app:1.0.0 -o json
```

Grype can be integrated into automated image security workflows.

# 🗁 Comparing Image Scanning Tools

| Tool | Primary purpose |
|---|---|
| Trivy | Vulnerability and misconfiguration scanning |
| Docker Scout | Image analysis and vulnerability insights |
| Grype | Vulnerability scanning |
| Clair | Container image vulnerability analysis |
| Snyk Container | Container and dependency security analysis |

Tool selection depends on the required integrations, supported ecosystems, reporting capabilities, and security policies.

# 🗁 Scanning Images During Build

Image scanning should happen before an image is published or deployed.

A simple local workflow:

```bash
docker build -t my-app:1.0.0 .

trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  my-app:1.0.0

docker push registry.example.com/company/my-app:1.0.0
```

The push command runs only if the scanner succeeds.

A more complete pipeline should also scan dependencies, validate Dockerfile configuration, and verify the image's provenance.

# 🗁 Dependency Security

Application images contain dependencies that may introduce vulnerabilities.

For example, a Node.js application may include hundreds of direct and transitive npm packages.

Inspect dependencies:

```bash
npm ls --all
```

Check for known vulnerabilities:

```bash
npm audit
```

Attempt compatible dependency updates:

```bash
npm audit fix
```

For Python:

```bash
pip list
```

For Python dependency vulnerability scanning, tools such as `pip-audit` can be used:

```bash
pip-audit
```

For operating system packages, use the package manager and image scanner appropriate to the base distribution.

Dependency management practices:

* Commit lockfiles.
* Avoid unnecessary dependencies.
* Remove unused packages.
* Update vulnerable dependencies.
* Review transitive dependencies.
* Prefer maintained packages.
* Automate dependency monitoring.

# 🗁 Preventing Secrets in Images

Secrets should never be embedded in container images.

Examples of sensitive information include:

* API keys.
* Database passwords.
* Private SSH keys.
* Cloud credentials.
* TLS private keys.
* Access tokens.

Incorrect Dockerfile:

```dockerfile
FROM node:22-alpine

ENV API_SECRET=super-secret-value
```

This can expose the secret through image configuration and related metadata.

Another dangerous pattern is copying credentials into an image and deleting them later.

```dockerfile
COPY .env /app/.env

RUN rm /app/.env
```

Deleting a file in a later image layer does not remove the file from earlier layers.

Use BuildKit secret mounts when a secret is required during the build:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS build

WORKDIR /app

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm install

COPY . .

RUN npm run build
```

Build with:

```bash
docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t my-app:1.0.0 .
```

Build secrets are mounted temporarily for the relevant build instruction rather than being committed into the resulting image layer.

Runtime secrets should be provided through an appropriate runtime secret-management mechanism.

# 🗁 .dockerignore Security

The `.dockerignore` file prevents unnecessary files from entering the Docker build context.

This helps reduce accidental exposure of credentials, private files, and development artifacts.

Example:

```dockerignore
.git
.gitignore

.env
.env.*
!.env.example

node_modules
npm-debug.log

coverage
dist

*.pem
*.key

secrets/
credentials/

.DS_Store
```

Important considerations:

* Exclude environment files containing secrets.
* Exclude private keys and credentials.
* Exclude local dependency directories.
* Exclude version-control metadata when unnecessary.
* Review exceptions carefully.

The `.dockerignore` file protects against accidental inclusion in the build context, but it is not a substitute for proper secret management.

# 🗁 Image Signing

Image signing helps verify the identity of an image publisher and detect unauthorized changes.

A signed image includes cryptographic information that can be checked during deployment.

One commonly used tool is Cosign, which is part of the Sigstore ecosystem.

Sign an image:

```bash
cosign sign \
  registry.example.com/company/my-app:1.0.0
```

Verify an image:

```bash
cosign verify \
  registry.example.com/company/my-app:1.0.0 \
  --certificate-identity=builder@example.com \
  --certificate-oidc-issuer=https://accounts.example.com
```

The identity and issuer values must match the actual trusted signing identity and certificate issuer.

Image signing supports:

* Publisher verification.
* Image integrity verification.
* Supply-chain security.
* Deployment policy enforcement.
* Auditability.

A valid signature proves that an artifact was signed by an identity trusted under the verification policy. It does not prove that the image contains no vulnerabilities or malicious code.

# 🗁 Image Provenance

Image provenance describes where an image came from and how it was produced.

It may include:

* Source repository.
* Source commit.
* Build system.
* Build timestamp.
* Builder identity.
* Build dependencies.
* Build instructions.
* Artifact digest.

Provenance helps establish whether an image was produced through an expected and controlled process.

SLSA, pronounced salsa, provides a framework for improving software supply-chain security.

Build attestations can connect an image to its source and build process.

A secure pipeline should produce verifiable provenance and enforce policies that check the expected source repository and builder identity.

# 🗁 Software Bill of Materials

A Software Bill of Materials, or SBOM, is a structured inventory of software components included in an artifact.

An SBOM may describe:

* Operating system packages.
* Application libraries.
* Dependency versions.
* Package identifiers.
* Component relationships.
* License information.

Common SBOM formats include:

* SPDX.
* CycloneDX.

Generate an SBOM with Syft:

```bash
syft my-app:1.0.0 -o cyclonedx-json > sbom.json
```

Generate SPDX output:

```bash
syft my-app:1.0.0 -o spdx-json > sbom.spdx.json
```

SBOMs help organizations identify affected applications when a vulnerability is discovered in a shared dependency.

For example, if a vulnerable version of a library is announced, an organization can search its SBOM inventory to identify affected images.

An SBOM is an inventory, not a security certification. Its accuracy depends on the quality of the generation process and the information available to the tool.

# 🗁 Image Layer Security

Container images are composed of multiple filesystem layers.

Each Dockerfile instruction that changes the filesystem may create a new image layer.

Sensitive files added in one layer can remain recoverable even when removed in a later layer.

Incorrect example:

```dockerfile
FROM alpine:3.21

COPY secret.txt /tmp/secret.txt

RUN rm /tmp/secret.txt
```

The deletion creates a new layer, but the earlier layer can still contain the secret.

Avoid copying secrets into images.

For build-time credentials, use BuildKit secret mounts.

For files that must be created and removed during a single build operation, create and remove them within the same instruction where practical.

Example:

```dockerfile
RUN apk add --no-cache curl
```

This avoids leaving package-manager caches that are not required at runtime.

# 🗁 Image Tagging and Immutable References

Image tags identify image versions.

Examples:

```text
my-app:latest
my-app:1.0.0
my-app:1.0
my-app:production
```

The `latest` tag is not guaranteed to represent the newest or most secure image. It is simply a tag that publishers may choose to assign.

Production deployments should prefer controlled versioning and immutable digest references.

Example:

```bash
docker pull \
  registry.example.com/company/my-app:1.0.0
```

Inspect the image digest:

```bash
docker image inspect \
  registry.example.com/company/my-app:1.0.0 \
  --format '{{index .RepoDigests 0}}'
```

A digest-based reference can be used for deployment:

```text
registry.example.com/company/my-app@sha256:...
```

This ensures that deployment refers to a specific image content rather than a mutable tag.

# 🗁 Registry Security

Container registries store and distribute images.

Registry security is necessary to prevent unauthorized image uploads, downloads, replacement, and deletion.

Important controls include:

* Authentication.
* Role-based access control.
* TLS encryption.
* Private repository permissions.
* Image retention policies.
* Audit logging.
* Image signing and verification.
* Vulnerability scanning.
* Credential rotation.

Avoid sharing administrator credentials across development teams and automated systems.

Use dedicated identities with the minimum permissions required.

# 🗁 Image Security in CI/CD

Image security should be integrated into the CI/CD pipeline.

Example GitHub Actions workflow:

```yaml
name: Container Image Security

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  build-and-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Build image
        run: |
          docker build -t my-app:${{ github.sha }} .

      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: my-app:${{ github.sha }}
          severity: HIGH,CRITICAL
          exit-code: '1'
```

For production, pin third-party GitHub Actions to verified commit SHAs rather than relying on mutable version references.

A production-grade image security pipeline may include:

1. Source code analysis.
2. Dependency scanning.
3. Dockerfile configuration checks.
4. Image vulnerability scanning.
5. SBOM generation.
6. Image signing.
7. Provenance generation.
8. Registry publication.
9. Deployment-time signature verification.

# 🗁 Vulnerability Management Strategy

Finding vulnerabilities is only the first step. Organizations need a process for prioritizing and resolving them.

A practical remediation workflow:

```mermaid
flowchart TD
    A["Scan Container Image"] --> B["Identify Vulnerabilities"]
    B --> C["Assess Risk"]
    C --> D["Check Available Fixes"]
    D --> E{"Fix Available?"}
    E -->|Yes| F["Update Dependencies or Base Image"]
    E -->|No| G["Apply Mitigation and Track Risk"]
    F --> H["Rebuild Image"]
    G --> I["Document Exception"]
    H --> J["Rescan Image"]
    J --> K["Approve Deployment"]
```

A vulnerability management policy should define:

* Severity thresholds.
* Remediation deadlines.
* Exception approval processes.
* Ownership of vulnerable dependencies.
* Continuous scanning requirements.
* Image retirement procedures.

Risk assessment should consider exploitability, application exposure, and business impact rather than relying only on a severity score.

# 🗁 Common Container Image Security Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Using untrusted base images | Unknown vulnerabilities or malicious components | Use trusted publishers |
| Using floating tags | Unpredictable builds | Pin versions and digests |
| Ignoring image scans | Known vulnerabilities remain undetected | Scan continuously |
| Embedding secrets | Credential exposure | Use secret mounts and runtime secrets |
| Installing unnecessary packages | Larger attack surface | Use minimal runtime images |
| Running as root | Increased impact of compromise | Use non-root users |
| Ignoring dependency updates | Outdated vulnerable components | Automate dependency management |
| Trusting image tags alone | Image content may change | Verify image digests |
| Skipping image verification | Untrusted artifacts may be deployed | Verify signatures and provenance |
| Keeping old images indefinitely | Vulnerable images remain available | Apply retention and cleanup policies |

# 🗁 Image Security Best Practices

**Image construction**

* Start from trusted and maintained base images.
* Use specific version tags and digest pinning.
* Prefer minimal runtime images where appropriate.
* Use multi-stage builds.
* Install only required dependencies.
* Run applications as non-root users.
* Avoid unnecessary package managers and debugging tools in production images.

**Vulnerability management**

* Scan images during CI/CD.
* Scan images periodically in registries.
* Prioritize exploitable and high-impact vulnerabilities.
* Update vulnerable packages.
* Rebuild images after security updates.
* Maintain remediation records.

**Supply-chain protection**

* Generate SBOMs.
* Sign production images.
* Verify signatures before deployment.
* Generate and verify provenance attestations.
* Restrict registry write access.
* Use trusted build environments.

**Secret protection**

* Use `.dockerignore`.
* Never copy credentials into image layers.
* Use BuildKit secret mounts during builds.
* Provide runtime credentials through secret-management systems.
* Rotate exposed credentials immediately.

# 🗁 Container Image Security Checklist

* [ ] Base images come from trusted publishers.
* [ ] Base image versions are controlled.
* [ ] Production images use immutable references where practical.
* [ ] Unnecessary packages and files are removed.
* [ ] Multi-stage builds separate build and runtime dependencies.
* [ ] `.dockerignore` excludes sensitive files.
* [ ] No credentials are embedded in image layers.
* [ ] Application dependencies are maintained.
* [ ] Images are scanned for vulnerabilities.
* [ ] High-risk vulnerabilities are reviewed and remediated.
* [ ] SBOMs are generated where required.
* [ ] Image signatures are verified.
* [ ] Provenance is available for production artifacts.
* [ ] Registry permissions are restricted.
* [ ] Images are rebuilt regularly.
* [ ] Old and vulnerable images are retired.

# 🗁 Summary

Container image security protects the software artifacts used to create containers.

Its most important practices include:

* Selecting trusted base images.
* Using minimal and reproducible builds.
* Pinning image versions and digests.
* Scanning images for vulnerabilities.
* Managing application dependencies.
* Preventing secrets from entering image layers.
* Signing and verifying images.
* Generating SBOMs and provenance.
* Securing container registries.
* Integrating security checks into CI/CD.

A secure image lifecycle ensures that only trusted, verified, and appropriately maintained images progress toward production deployment.

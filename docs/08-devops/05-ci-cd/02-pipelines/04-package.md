# Package Stage

The package stage transforms validated build outputs into distributable, versioned, and deployable artifacts.

It prepares application components for storage, distribution, deployment, or publication to artifact repositories and container registries.

In a CI/CD pipeline, packaging creates a standardized output that can move between environments without rebuilding the application unnecessarily.

# 🗁 Understanding the Package Stage

### 🖆 What Is Packaging?

Packaging is the process of organizing application binaries, compiled assets, dependencies, configuration templates, and metadata into a distributable format.

Common package formats include:

* JAR and WAR files.
* ZIP and TAR archives.
* npm packages.
* Python wheels.
* NuGet packages.
* Container images.
* Helm charts.
* Operating-system packages such as DEB and RPM.

### 🖆 Package Stage Responsibilities

A typical package stage performs these operations:

* Collect validated build outputs.
* Organize application files.
* Include required runtime resources.
* Generate package metadata.
* Assign version numbers.
* Create archives or installable packages.
* Generate checksums and manifests.
* Validate package contents.
* Publish packages to artifact repositories.

### 🖆 Package Stage Workflow

```mermaid
flowchart TD
    A["Build Stage"] --> B["Collect Build Outputs"]
    B --> C["Prepare Package Structure"]
    C --> D["Generate Package Metadata"]
    D --> E["Assign Version"]
    E --> F["Create Package"]
    F --> G["Validate Package"]
    G --> H["Generate Checksum"]
    H --> I["Publish Artifact"]
```

# 🗁 Build vs Package

Build and package are related but have different responsibilities.

### 🖆 Build Stage

The build stage transforms source code into application outputs.

Examples:

* Compile Java source code.
* Bundle frontend assets.
* Compile Go applications.
* Generate production binaries.

### 🖆 Package Stage

The package stage organizes generated outputs into distributable artifacts.

Examples:

* Package a Java application into a JAR.
* Archive frontend assets into a ZIP file.
* Package a Python library into a wheel.
* Build a container image from application output.

### 🖆 Comparison

| Build | Package |
|---|---|
| Transforms source code | Organizes generated outputs |
| Produces compiled or bundled output | Produces distributable artifacts |
| Uses compilers and build tools | Uses archive and packaging tools |
| May generate intermediate files | Produces versioned packages |
| Example: `npm run build` | Example: `tar -czf app.tar.gz dist/` |

Some ecosystems combine building and packaging in one command. The distinction describes pipeline responsibilities rather than requiring separate commands or jobs.

# 🗁 Package Structure

A package should have a predictable structure that makes it easy to install, execute, inspect, and deploy.

### 🖆 Example Application Package

```text
application/
├── bin/
│   └── start.sh
├── config/
│   └── default.yaml
├── lib/
│   └── application.jar
├── logs/
├── README.md
└── manifest.json
```

### 🖆 Package Design Principles

* Include only required files.
* Keep directory structures predictable.
* Avoid unnecessary development dependencies.
* Exclude temporary build files.
* Avoid embedding environment-specific secrets.
* Include relevant metadata.
* Document installation and execution requirements.
* Use consistent naming conventions.

### 🖆 Package Manifest

A manifest describes important package information.

Example:

```json
{
  "name": "my-application",
  "version": "1.2.0",
  "description": "Example application package",
  "build": "2026.11.29",
  "commit": "a1b2c3d4",
  "runtime": "nodejs-22"
}
```

A manifest may also contain dependency information, file lists, checksums, licensing details, and build provenance.

# 🗁 Package Versioning

Versioning identifies package releases and helps distinguish one artifact from another.

### 🖆 Semantic Versioning

Semantic Versioning uses the following format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

* `1.0.0` — Initial stable release.
* `1.1.0` — New backward-compatible functionality.
* `1.1.1` — Bug-fix release.
* `2.0.0` — Breaking changes.

### 🖆 Pre-release Versions

Pre-release identifiers indicate versions that are not yet final.

Examples:

```text
1.0.0-alpha.1
1.0.0-beta.2
1.0.0-rc.1
```

Common stages:

* Alpha.
* Beta.
* Release candidate.
* Stable release.

### 🖆 Build Metadata

Semantic Versioning supports build metadata after a plus sign.

Example:

```text
1.2.0+build.45
```

Build metadata does not affect semantic version precedence.

### 🖆 CI Build Identifiers

CI systems can generate unique identifiers for each build.

Examples:

```text
my-app:build-125
my-app:commit-a1b2c3d
my-app:1.2.0-rc.1
```

A Git commit SHA is useful for associating an artifact with an exact source revision.

# 🗁 Archive Packaging

Archives combine multiple files into a single distributable file.

### 🖆 ZIP Archives

Create an archive:

```bash
zip -r application.zip dist/
```

Inspect contents:

```bash
unzip -l application.zip
```

Extract:

```bash
unzip application.zip -d extracted/
```

### 🖆 TAR Archives

Create an uncompressed archive:

```bash
tar -cf application.tar dist/
```

Create a compressed archive:

```bash
tar -czf application.tar.gz dist/
```

Inspect contents:

```bash
tar -tzf application.tar.gz
```

Extract:

```bash
tar -xzf application.tar.gz
```

### 🖆 Archive Considerations

* Preserve required file permissions.
* Avoid including unnecessary files.
* Use predictable archive paths.
* Validate archive contents.
* Avoid extracting untrusted archives without appropriate controls.
* Generate checksums for integrity verification.

# 🗁 Language-Specific Packaging

Different programming ecosystems provide dedicated packaging systems.

### 🖆 Node.js Packages

Node.js packages use npm, Yarn, or pnpm package-management ecosystems.

Example `package.json`:

```json
{
  "name": "my-library",
  "version": "1.0.0",
  "main": "index.js",
  "license": "MIT"
}
```

Create a package archive:

```bash
npm pack
```

This generates a `.tgz` package archive.

Inspect package contents before publishing:

```bash
npm pack --dry-run
```

Publish a package to npm:

```bash
npm publish
```

Publishing should be performed only from an authorized release workflow.

### 🖆 Python Packages

Python packages can be distributed as wheels and source distributions.

Build packages:

```bash
python -m build
```

Typical output:

```text
dist/
├── my_package-1.0.0-py3-none-any.whl
└── my_package-1.0.0.tar.gz
```

Install a wheel:

```bash
pip install dist/my_package-1.0.0-py3-none-any.whl
```

### 🖆 Java Packages

Maven can package Java applications:

```bash
mvn clean package
```

Typical output:

```text
target/
└── application-1.0.0.jar
```

Gradle:

```bash
./gradlew build
```

The generated JAR or WAR can be stored and deployed as a versioned artifact.

### 🖆 .NET Packages

Create a NuGet package:

```bash
dotnet pack
```

Typical output:

```text
bin/Release/
└── MyLibrary.1.0.0.nupkg
```

### 🖆 Go Applications

Go applications are commonly distributed as compiled executables.

Build:

```bash
go build -o application .
```

For cross-compilation:

```bash
GOOS=linux GOARCH=amd64 go build -o application-linux-amd64 .
```

The resulting binary can be archived and distributed with its required resources.

# 🗁 Container Image Packaging

A container image packages an application together with its runtime dependencies and filesystem environment.

### 🖆 Building a Container Image

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY dist/ ./dist/

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

Build:

```bash
docker build -t my-app:1.0.0 .
```

Inspect:

```bash
docker image inspect my-app:1.0.0
```

### 🖆 Image Tagging

Tags identify image versions and releases.

Examples:

```text
my-app:1.0.0
my-app:1.1.0
my-app:latest
my-app:commit-a1b2c3d
```

A commit-based tag provides a useful link between an image and its source revision.

Avoid relying exclusively on `latest` for production deployment because it is a mutable tag.

### 🖆 Image Digest

An image digest identifies the image content using a cryptographic hash.

Example:

```text
my-app@sha256:abcdef123456...
```

Deploying by digest ensures that the referenced image content remains fixed even if a tag is later moved.

# 🗁 Artifact Repositories

An artifact repository stores and distributes versioned packages produced by build pipelines.

### 🖆 Why Use Artifact Repositories?

Artifact repositories provide:

* Centralized artifact storage.
* Version management.
* Access control.
* Artifact retention.
* Dependency distribution.
* Release traceability.
* Integration with CI/CD systems.

### 🖆 Common Artifact Repositories

| Repository | Typical Use |
|---|---|
| JFrog Artifactory | Universal artifact management |
| Sonatype Nexus | Package and artifact repositories |
| GitHub Packages | Packages associated with GitHub |
| GitLab Package Registry | Packages associated with GitLab |
| npm Registry | Node.js packages |
| PyPI | Python packages |
| Maven Central | Java and JVM packages |
| NuGet Gallery | .NET packages |
| Docker Hub | Container images |

### 🖆 Repository Types

**Local repositories**

Store packages uploaded by an organization.

**Remote repositories**

Cache or proxy packages from external repositories.

**Virtual repositories**

Provide a unified endpoint over multiple repositories.

### 🖆 Repository Organization

A typical organization may separate repositories by purpose:

```text
artifacts/
├── snapshots/
├── releases/
├── development/
├── staging/
└── production/
```

The exact organization depends on the repository platform and release strategy.

# 🗁 Publishing Packages

Publishing makes validated artifacts available to other pipeline stages, environments, or consumers.

### 🖆 Publishing Workflow

```mermaid
flowchart TD
    A["Package Created"] --> B["Validate Package"]
    B --> C["Generate Metadata"]
    C --> D["Authenticate"]
    D --> E["Upload to Repository"]
    E --> F["Verify Publication"]
    F --> G["Record Artifact Reference"]
```

### 🖆 Publishing a Container Image

Authenticate:

```bash
docker login
```

Tag:

```bash
docker tag my-app:1.0.0 \
  registry.example.com/team/my-app:1.0.0
```

Push:

```bash
docker push registry.example.com/team/my-app:1.0.0
```

For automation, use a dedicated credential mechanism rather than interactive authentication.

### 🖆 Publishing a GitHub Package

A GitHub Actions workflow can publish a container image to GitHub Container Registry.

```yaml
name: Publish Container

on:
  push:
    tags:
      - "v*"

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.ref_name }}
```

This workflow publishes an image when a version tag is pushed.

In production, validate the release tag, configure package visibility, and consider pinning third-party actions to verified commit SHAs.

# 🗁 Artifact Integrity

Artifact integrity ensures that a package has not been accidentally or maliciously modified.

### 🖆 Checksums

A checksum is a hash calculated from artifact contents.

Generate a SHA-256 checksum:

```bash
sha256sum application.tar.gz > application.tar.gz.sha256
```

Verify:

```bash
sha256sum --check application.tar.gz.sha256
```

If the artifact changes, checksum verification fails.

### 🖆 Digital Signatures

Digital signatures use cryptographic keys to establish authenticity and integrity.

A signature can help verify that an artifact was signed by an authorized publisher and has not been modified since signing.

Unlike an ordinary checksum, a digital signature can provide an authenticity check when the signing key is trusted.

### 🖆 Software Bill of Materials

A Software Bill of Materials (SBOM) describes the components included in a software artifact.

An SBOM may contain:

* Package names.
* Package versions.
* Dependency relationships.
* Licenses.
* Component identifiers.
* Supplier information.

SBOM formats include:

* SPDX.
* CycloneDX.

SBOMs help organizations understand dependencies and assess software supply-chain risks.

### 🖆 Artifact Provenance

Provenance records how an artifact was produced.

It can describe:

* Source repository.
* Source revision.
* Build workflow.
* Builder identity.
* Build environment.
* Dependencies.
* Artifact digest.

Provenance supports verification and traceability across the software supply chain.

# 🗁 Package Security

Packages can introduce security risks when they contain vulnerable dependencies, exposed credentials, or untrusted files.

### 🖆 Dependency Security

* Use trusted package registries.
* Pin dependency versions where appropriate.
* Review dependency updates.
* Scan dependencies for known vulnerabilities.
* Remove unnecessary dependencies.
* Verify package integrity.

### 🖆 Secret Protection

Never include private credentials in distributable packages.

Check for:

* API keys.
* Database passwords.
* Private certificates.
* Access tokens.
* SSH private keys.
* Internal configuration files.

### 🖆 Package Access Control

Apply access permissions to package repositories.

Separate permissions for:

* Reading packages.
* Publishing packages.
* Deleting packages.
* Managing repository configuration.

### 🖆 Immutable Release Artifacts

Released artifacts should not be silently overwritten.

Prefer unique version identifiers and immutable release policies where supported.

If an artifact must change, publish a new version or build identifier.

# 🗁 Artifact Promotion

Artifact promotion moves an existing package through different environments.

### 🖆 Promotion Workflow

```mermaid
flowchart LR
    A["Build and Package"] --> B["Development"]
    B --> C["Testing"]
    C --> D["Staging"]
    D --> E["Production"]
```

The same artifact should be promoted through environments rather than rebuilt independently for each environment.

### 🖆 Why Promote the Same Artifact?

Using the same artifact provides:

* Consistent release contents.
* Better traceability.
* Reduced environmental differences.
* More reliable rollback.
* Clearer release auditing.

### 🖆 Environment-Specific Configuration

Keep environment-specific configuration outside the immutable application package whenever possible.

Examples include:

* Database connection strings.
* Service endpoints.
* Runtime feature settings.
* External service credentials.

Configuration should be injected through the deployment environment or a dedicated configuration and secrets-management system.

# 🗁 Package Retention

Artifact retention controls how long packages remain available.

### 🖆 Retention Policies

Common policies include:

* Keep production releases indefinitely or according to compliance requirements.
* Retain recent successful development builds.
* Remove expired temporary artifacts.
* Preserve artifacts associated with important releases.
* Retain packages required for rollback.

### 🖆 Storage Optimization

* Remove unnecessary intermediate artifacts.
* Compress archives.
* Configure retention periods.
* Avoid duplicate uploads.
* Use repository cleanup policies.
* Monitor storage consumption.

Retention policies should preserve all artifacts required for operational recovery, auditing, and compliance.

# 🗁 Package Stage Failure Handling

### 🖆 Common Packaging Failures

| Failure | Possible Cause |
|---|---|
| Missing files | Incorrect artifact path |
| Invalid archive | Packaging command failure |
| Version conflict | Existing immutable version |
| Authentication failure | Invalid credentials |
| Permission denied | Insufficient repository permissions |
| Upload failure | Network or repository problem |
| Checksum mismatch | Artifact modification or transfer issue |
| Image build failure | Invalid Dockerfile or missing input |

### 🖆 Troubleshooting Process

1. Identify the failed packaging command.
2. Inspect the build outputs.
3. Validate package structure.
4. Check version and metadata.
5. Verify repository credentials.
6. Confirm repository permissions.
7. Inspect upload and registry logs.
8. Recalculate checksums.
9. Retry only after resolving the underlying problem.

### 🖆 Avoid Partial Releases

A release should not be considered published until all required artifacts have been uploaded and verified.

Where multiple packages must be released together, define a release manifest or another mechanism to identify the complete artifact set.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an Application Archive

1. Build a frontend application.
2. Collect the generated output.
3. Create a ZIP archive.
4. Inspect archive contents.
5. Extract the archive.
6. Compare extracted files with the original output.

### 🖆 Exercise: Package a Node.js Library

1. Create a reusable Node.js library.
2. Define package metadata.
3. Assign a semantic version.
4. Run `npm pack --dry-run`.
5. Generate the package archive.
6. Inspect its contents.
7. Install it into a separate test project.

### 🖆 Exercise: Build a Container Image

1. Create a Dockerfile.
2. Build an application image.
3. Assign a version tag.
4. Inspect the image.
5. Run the container.
6. Verify the application.
7. Calculate or inspect the image digest.

### 🖆 Exercise: Publish a Package

1. Create an artifact repository or use a package registry.
2. Configure repository credentials.
3. Create a versioned package.
4. Authenticate from a CI/CD workflow.
5. Publish the package.
6. Verify that the package can be retrieved.

### 🖆 Exercise: Implement Artifact Integrity

1. Create an application archive.
2. Generate a SHA-256 checksum.
3. Verify the checksum.
4. Modify a copy of the archive.
5. Verify the modified copy.
6. Confirm that validation fails.

### 🖆 Exercise: Implement Artifact Promotion

1. Build and package an application.
2. Publish the artifact to a development repository.
3. Validate it in a test environment.
4. Promote the same artifact to staging.
5. Promote it to production.
6. Verify that the artifact digest remains unchanged.

# 🗁 Key Takeaways

* The package stage prepares validated build outputs for distribution and deployment.
* Build and packaging are related but distinct pipeline responsibilities.
* Packages should have predictable structures and useful metadata.
* Semantic Versioning provides a consistent release-versioning convention.
* Archives and language-specific packages are common distribution formats.
* Container images package applications with their runtime environments.
* Artifact repositories provide centralized storage and distribution.
* Checksums and signatures help establish artifact integrity and authenticity.
* SBOMs describe software components and dependencies.
* Provenance improves supply-chain traceability.
* Immutable artifacts reduce the risk of accidental release modification.
* Artifact promotion should reuse the same validated package across environments.
* Retention policies support recovery, auditing, and storage management.

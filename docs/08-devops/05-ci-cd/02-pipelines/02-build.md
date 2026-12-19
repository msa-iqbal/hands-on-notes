# Build Stage

The build stage is a core component of a CI/CD pipeline. It transforms application source code into executable, deployable, or distributable artifacts.

A build process may compile source code, resolve dependencies, bundle modules, generate static assets, package binaries, or create container images.

The objective is to produce a consistent, validated, and reproducible artifact that can be promoted through development, staging, and production environments.

# 🗁 Understanding the Build Stage

### 🖆 What Is a Build?

A build is the process of transforming source code and its dependencies into an output that can be executed, deployed, or distributed.

Examples include:

| Application Type | Build Output |
|---|---|
| Node.js backend | Application package or bundled output |
| React application | Static production assets |
| Java application | JAR or WAR file |
| .NET application | Compiled assemblies |
| Python application | Wheel package |
| Go application | Executable binary |
| Docker application | Container image |

### 🖆 Build Stage Responsibilities

A typical build stage performs several operations:

* Retrieve source code.
* Install required dependencies.
* Configure the build environment.
* Validate build configuration.
* Compile or bundle source code.
* Generate production assets.
* Package application outputs.
* Calculate artifact checksums or digests.
* Publish build artifacts when required.

### 🖆 Build Stage Workflow

```mermaid
flowchart TD
    A["Source Code"] --> B["Prepare Build Environment"]
    B --> C["Install Dependencies"]
    C --> D["Validate Configuration"]
    D --> E["Compile or Bundle"]
    E --> F["Generate Build Output"]
    F --> G["Validate Artifact"]
    G --> H["Publish Artifact"]
```

# 🗁 Build Environment

A build environment provides the runtime, tools, dependencies, and configuration required to execute the build process.

### 🖆 Build Environment Components

| Component | Purpose |
|---|---|
| Operating system | Provides the execution environment |
| Runtime | Executes build tools |
| Compiler | Converts source code into executable output |
| Package manager | Installs dependencies |
| Build tool | Orchestrates build operations |
| Environment variables | Provide build configuration |
| Storage | Holds temporary and generated files |
| Network access | Retrieves dependencies and external resources |

### 🖆 Build Environment Consistency

Different environments can produce different results if their tool versions or configurations differ.

For consistent builds, define:

* Operating system or container image.
* Runtime versions.
* Compiler versions.
* Package-manager versions.
* Dependency lockfiles.
* Build commands.
* Required environment variables.

Example:

```yaml
name: Build Application

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

For stricter reproducibility, pin the runner image or build container and explicitly control tool versions rather than relying entirely on a moving environment label.

# 🗁 Dependency Installation

Dependencies are external packages and tools required to build an application.

### 🖆 Dependency Types

**Runtime dependencies**

Packages required when the application executes.

**Development dependencies**

Packages required for development, testing, linting, or building.

**Build dependencies**

Compilers, bundlers, code generators, and other tools used to produce application output.

**System dependencies**

Operating-system libraries, command-line utilities, and native development packages.

### 🖆 Node.js Dependencies

Use the lockfile to install consistent dependency versions:

```bash
npm ci
```

### 🖆 Python Dependencies

```bash
python -m pip install -r requirements.txt
```

For more reproducible Python builds, use a pinned dependency set and a controlled build environment.

### 🖆 Java Dependencies

```bash
mvn dependency:resolve
```

### 🖆 Dependency Lockfiles

Lockfiles record resolved dependency versions.

Common examples:

| Ecosystem | Lockfile |
|---|---|
| npm | `package-lock.json` |
| Yarn | `yarn.lock` |
| pnpm | `pnpm-lock.yaml` |
| Python | Project-specific lockfile |
| Composer | `composer.lock` |
| Cargo | `Cargo.lock` |

Lockfiles reduce unexpected dependency changes between builds.

# 🗁 Compilation and Bundling

Compilation and bundling transform application source code into a form suitable for execution or deployment.

### 🖆 Compilation

Compilation converts source code into another representation, often machine code or intermediate code.

Examples:

```bash
javac Main.java
```

```bash
go build -o app .
```

```bash
dotnet build
```

### 🖆 Bundling

Bundling combines application modules and related assets into optimized output files.

Frontend bundlers may perform:

* Module resolution.
* Tree shaking.
* Code splitting.
* Minification.
* Asset optimization.
* Source map generation.

Example:

```bash
npm run build
```

### 🖆 Compilation vs Bundling

| Compilation | Bundling |
|---|---|
| Transforms source code | Combines application modules and assets |
| Often produces binaries or intermediate code | Often produces optimized bundles |
| Common in compiled languages | Common in frontend applications |
| Example: `go build` | Example: Vite build |

A build process may use both compilation and bundling.

# 🗁 Build Configuration

Build configuration controls how the application is generated.

### 🖆 Configuration Sources

Common configuration sources include:

* Build configuration files.
* Environment variables.
* Command-line arguments.
* Build tool options.
* Runtime and compiler settings.
* CI/CD pipeline variables.

### 🖆 Environment Variables

Example:

```bash
NODE_ENV=production npm run build
```

Build-time variables should be distinguished from runtime configuration.

A frontend bundler may embed selected environment variables into generated JavaScript files. These values become visible to users and must never contain private credentials.

### 🖆 Build Profiles

Different build profiles can control optimization and output behavior.

Examples:

* Development build.
* Testing build.
* Production build.

A production build commonly enables optimization, minification, and removal of development-only functionality.

### 🖆 Configuration Example

```json
{
  "scripts": {
    "build": "vite build",
    "build:development": "vite build --mode development",
    "build:production": "vite build --mode production"
  }
}
```

The actual commands and available options depend on the build tool.

# 🗁 Build Artifacts

A build artifact is a generated output that can be stored, distributed, tested, or deployed.

### 🖆 Common Build Artifacts

| Artifact | Example |
|---|---|
| Executable | `app` |
| Java package | `application.jar` |
| Frontend output | `dist/` |
| Python package | `application.whl` |
| Container image | `my-app:1.0.0` |
| Archive | `application.tar.gz` |
| Helm package | `application-chart.tgz` |

### 🖆 Artifact Directory

Example frontend build output:

```text
dist/
├── index.html
├── assets/
│   ├── index-a1b2c3.js
│   ├── index-d4e5f6.css
│   └── logo.svg
└── favicon.ico
```

### 🖆 Artifact Validation

Before publishing an artifact, validate:

* Expected files exist.
* File permissions are correct.
* Required binaries are present.
* Package metadata is valid.
* Artifact size is reasonable.
* Checksums or digests can be generated.
* The artifact can be executed or consumed in a test environment.

Example:

```bash
test -f dist/index.html
test -d dist/assets
```

# 🗁 Build Artifacts in CI/CD

### 🖆 Why Preserve Build Artifacts?

Preserving build artifacts allows later pipeline jobs to use the exact output generated by the build stage.

Benefits include:

* Avoiding unnecessary rebuilds.
* Maintaining artifact consistency.
* Supporting deployment promotion.
* Enabling debugging.
* Improving release traceability.
* Supporting rollback procedures.

### 🖆 Uploading Artifacts with GitHub Actions

```yaml
name: Build and Store Artifact

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: dist/
          if-no-files-found: error
```

### 🖆 Downloading Artifacts in Another Job

```yaml
  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: frontend-build
          path: dist/

      - name: Inspect artifact
        run: find dist -type f
```

The artifact is transferred between jobs rather than rebuilding the application.

# 🗁 Docker Image Builds

Docker builds package an application and its required runtime environment into a container image.

### 🖆 Dockerfile

Example:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
```

This is a multi-stage build:

* The first stage installs dependencies and builds the frontend.
* The second stage contains the Nginx runtime and generated static files.
* Development dependencies and build tools are excluded from the final image.

### 🖆 Building an Image

```bash
docker build -t my-app:1.0.0 .
```

### 🖆 Inspecting an Image

```bash
docker image inspect my-app:1.0.0
```

### 🖆 Running the Image

```bash
docker run -d \
  --name my-app \
  -p 8080:80 \
  my-app:1.0.0
```

### 🖆 Docker Build in GitHub Actions

```yaml
name: Docker Build

on:
  push:
    branches:
      - main

jobs:
  docker-build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Build Docker image
        run: |
          docker build \
            -t my-app:${{ github.sha }} \
            .
```

This example builds an image but does not publish it to a registry.

# 🗁 Build Caching

Build caching stores reusable intermediate results to reduce repeated work.

### 🖆 Why Build Caching Matters

Without caching, a build may repeatedly:

* Download unchanged dependencies.
* Compile unchanged source files.
* Generate unchanged intermediate output.
* Execute expensive build operations.

Caching can significantly reduce pipeline execution time.

### 🖆 Dependency Caching

Example using GitHub Actions:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

### 🖆 Docker Layer Caching

Docker can reuse previously built layers when the relevant instructions and inputs have not changed.

A useful Dockerfile pattern is:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build
```

Copying dependency manifests before application source code allows the dependency installation layer to remain reusable when only application source files change.

### 🖆 Cache Invalidation

A cache must be invalidated when its inputs change.

Typical invalidation causes include:

* Lockfile changes.
* Build configuration changes.
* Runtime version changes.
* Compiler version changes.
* Source code changes.
* Operating-system changes.

Incorrect cache keys can cause stale or incompatible build outputs.

# 🗁 Reproducible Builds

A reproducible build produces equivalent output when the same source and controlled build inputs are used.

### 🖆 Why Reproducibility Matters

Reproducible builds improve:

* Reliability.
* Debugging.
* Release consistency.
* Supply-chain security.
* Artifact verification.
* Auditability.

### 🖆 Reproducible Build Requirements

Control the following inputs:

* Source revision.
* Dependency versions.
* Build tool versions.
* Runtime versions.
* Operating-system environment.
* Build configuration.
* External build inputs.
* Generated timestamps where relevant.

### 🖆 Deterministic Builds

A deterministic build produces the same output for the same inputs.

Sources of nondeterminism may include:

* Unpinned dependencies.
* Current timestamps embedded in artifacts.
* Random values.
* Uncontrolled external downloads.
* Different filesystem ordering.
* Environment-specific configuration.

### 🖆 Build Provenance

Build provenance describes how an artifact was produced.

It can include:

* Source repository.
* Source revision.
* Build workflow.
* Builder identity.
* Build parameters.
* Dependency information.
* Artifact digest.

Provenance helps consumers verify where an artifact came from and how it was generated.

# 🗁 Build Security

The build environment is an important part of the software supply chain.

### 🖆 Build Environment Isolation

Use isolated build environments to reduce interference between pipeline executions.

Examples include:

* Ephemeral CI runners.
* Dedicated build containers.
* Isolated virtual machines.
* Restricted build workers.

### 🖆 Credential Protection

Build processes sometimes need credentials to retrieve private dependencies or publish artifacts.

Follow these practices:

* Use short-lived credentials where possible.
* Store secrets in a CI/CD secrets manager.
* Grant minimum required permissions.
* Avoid printing secrets in build logs.
* Avoid embedding credentials in artifacts.
* Restrict access to protected publishing workflows.

### 🖆 Dependency Integrity

Use lockfiles and trusted package registries.

Where supported, verify package integrity using checksums or signatures.

### 🖆 Untrusted Pull Requests

Do not expose privileged publishing credentials to untrusted pull-request workflows.

Separate validation workflows from privileged release workflows and apply appropriate permission boundaries.

### 🖆 Artifact Integrity

Generate checksums to detect accidental or unauthorized artifact changes.

Example:

```bash
sha256sum application.tar.gz > application.tar.gz.sha256
```

Verify:

```bash
sha256sum --check application.tar.gz.sha256
```

A checksum verifies content consistency against a trusted checksum value. It does not independently prove who created the artifact.

# 🗁 Build Failure Handling

Build failures should stop the pipeline from publishing or deploying an invalid artifact.

### 🖆 Common Build Failures

| Failure | Possible Cause |
|---|---|
| Dependency installation failure | Registry or version problem |
| Compilation error | Invalid source code |
| Missing configuration | Incorrect environment setup |
| Out-of-memory failure | Insufficient build resources |
| Build timeout | Slow or blocked build process |
| Missing output | Incorrect build configuration |
| Docker build failure | Invalid Dockerfile or context |
| Permission denied | Incorrect filesystem permissions |

### 🖆 Troubleshooting Process

1. Identify the failed pipeline job.
2. Locate the failing command.
3. Read the complete error output.
4. Verify runtime and tool versions.
5. Check dependency installation.
6. Reproduce the build locally or in an equivalent container.
7. Correct the underlying problem.
8. Run the pipeline again.

### 🖆 Fail Fast

Configure build commands to return nonzero exit codes when required operations fail.

Example:

```bash
set -euo pipefail

npm ci
npm run lint
npm test
npm run build
```

The script stops when a command fails, preventing later operations from running against an invalid state.

# 🗁 Build Performance Optimization

### 🖆 Use Dependency Caching

Cache dependencies using lockfile-based cache keys.

### 🖆 Use Incremental Builds

Rebuild only the components affected by source changes when the build system supports safe incremental compilation.

### 🖆 Optimize Docker Layers

Arrange Dockerfile instructions to maximize reusable layers.

### 🖆 Parallelize Independent Tasks

Run independent compilation or validation operations concurrently when resource capacity allows.

### 🖆 Reduce Build Context

Use `.dockerignore` to exclude unnecessary files from Docker build contexts.

Example:

```text
node_modules
.git
.env
coverage
dist
*.log
```

The exact exclusions should reflect the application's build requirements. Do not exclude files required by the Docker build.

### 🖆 Measure Build Performance

Track:

* Total build duration.
* Dependency installation duration.
* Cache hit rate.
* Compilation duration.
* Artifact size.
* Resource utilization.
* Build failure rate.

Use measurements to identify actual bottlenecks rather than optimizing blindly.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Node.js Build Pipeline

1. Create a Node.js application.
2. Add a build script to `package.json`.
3. Create a GitHub Actions workflow.
4. Configure the Node.js runtime.
5. Install dependencies using `npm ci`.
6. Execute the build command.
7. Validate the generated output.
8. Upload the build artifact.

### 🖆 Exercise: Create a Docker Build

1. Create a Dockerfile.
2. Configure a build stage.
3. Install dependencies.
4. Generate production output.
5. Create a smaller runtime image.
6. Build the image locally.
7. Run the container.
8. Verify application behavior.

### 🖆 Exercise: Implement Build Caching

1. Configure dependency caching.
2. Execute the pipeline.
3. Record the initial build duration.
4. Execute the pipeline again without changing dependencies.
5. Compare execution times.
6. Modify the lockfile.
7. Observe cache invalidation.

### 🖆 Exercise: Validate Artifact Integrity

1. Generate a build artifact.
2. Calculate its SHA-256 checksum.
3. Store the checksum alongside the artifact.
4. Verify the artifact.
5. Modify a copy of the artifact.
6. Verify that checksum validation fails.

### 🖆 Exercise: Improve Build Reproducibility

1. Pin the runtime version.
2. Use a dependency lockfile.
3. Control build configuration.
4. Use a consistent build environment.
5. Execute the same build twice.
6. Compare output files and checksums.
7. Investigate differences.

# 🗁 Key Takeaways

* The build stage transforms source code into deployable or distributable output.
* Build environments should use controlled runtime and tool versions.
* Dependency lockfiles improve consistency.
* Compilation and bundling generate application output.
* Build artifacts should be validated and versioned.
* CI/CD systems can preserve artifacts between jobs.
* Docker multi-stage builds separate build tools from runtime dependencies.
* Caching reduces repeated build work.
* Reproducible builds improve reliability and supply-chain security.
* Build credentials and privileged workflows require strict access control.
* Failed builds must prevent invalid artifacts from reaching deployment stages.
* Build performance should be measured and optimized systematically.

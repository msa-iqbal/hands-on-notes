# Docker Image Build Failure

A Docker image build failure occurs when Docker cannot successfully execute the instructions defined in a Dockerfile or complete the image-building process.

Docker builds images by processing instructions such as `FROM`, `WORKDIR`, `COPY`, `RUN`, `ENV`, and `CMD`.

A failure can occur during dependency installation, file copying, package compilation, application compilation, image-layer creation, or access to external resources.

Common symptoms include:

* `docker build` exits with an error.
* Docker cannot locate the Dockerfile.
* A `COPY` instruction cannot find a file.
* Dependency installation fails.
* Package repositories are unavailable.
* Build commands return non-zero exit codes.
* Docker cannot resolve an image referenced by `FROM`.
* BuildKit reports an execution or cache error.
* The build process runs out of memory or disk space.
* A multi-stage build cannot find artifacts from an earlier stage.

Effective troubleshooting requires identifying the exact Dockerfile instruction that failed and examining its build context, dependencies, environment, and execution environment.

# 🗁 Understand the Docker Image Build Process

A Docker image is created by processing instructions in a Dockerfile.

Each instruction contributes to the resulting image configuration or filesystem layers.

```mermaid
flowchart TD
    A["Docker Build Command"] --> B["Read Dockerfile"]
    B --> C["Prepare Build Context"]
    C --> D["Resolve Base Image"]
    D --> E["Execute Dockerfile Instructions"]
    E --> F{"Build Successful?"}
    F -->|No| G["Report Failed Instruction"]
    G --> H["Inspect Error and Build Context"]
    H --> I["Correct Dockerfile or Environment"]
    I --> E
    F -->|Yes| J["Create Final Image"]
    J --> K["Tag and Store Image"]
```

Important build components:

| Component | Purpose |
|---|---|
| Dockerfile | Defines image-building instructions |
| Build context | Files and directories available to the builder |
| Base image | Starting image specified by `FROM` |
| BuildKit | Docker's modern build engine |
| Build cache | Reuses previously completed build steps |
| Build stages | Separate stages used in multi-stage builds |
| Image layers | Filesystem changes created during building |
| Build arguments | Values supplied through `ARG` |

# 🗁 Verify Docker Build Environment

Before investigating the Dockerfile, verify the Docker environment.

Check Docker version:

```bash
docker --version
```

Check Docker Engine information:

```bash
docker info
```

Check Buildx:

```bash
docker buildx version
```

List available builders:

```bash
docker buildx ls
```

Inspect the active builder:

```bash
docker buildx inspect
```

Check available disk space:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Check available memory:

```bash
free -h
```

A build can fail even when the Dockerfile is correct if the builder is unavailable or the host lacks sufficient resources.

# 🗁 Identify the Failed Dockerfile Instruction

Run the build command with plain progress output:

```bash
docker build --progress=plain -t my-app:latest .
```

For a Buildx build:

```bash
docker buildx build --progress=plain -t my-app:latest .
```

The plain progress output helps identify:

* The failed build stage.
* The exact Dockerfile instruction.
* The command that returned an error.
* Whether a cached layer was used.
* Whether the failure occurred during image resolution or execution.

For additional diagnostic output:

```bash
docker build --no-cache --progress=plain -t my-app:debug .
```

Use `--no-cache` when investigating stale build results or suspected cache-related problems. It forces build steps to execute again and can increase build time.

# 🗁 Fix Dockerfile Not Found

A build may fail with:

```text
unable to prepare context:
unable to evaluate symlinks in Dockerfile path:
lstat Dockerfile: no such file or directory
```

Possible causes:

* Dockerfile does not exist.
* The command runs from the wrong directory.
* The Dockerfile has a different filename.
* The `-f` option points to an incorrect path.
* The Dockerfile is outside the expected build context.

Check the current directory:

```bash
pwd
```

List files:

```bash
ls -la
```

Locate Dockerfiles:

```bash
find . -name 'Dockerfile*'
```

Build from the directory containing the Dockerfile:

```bash
docker build -t my-app:latest .
```

If the Dockerfile has a custom name:

```bash
docker build -f Dockerfile.production -t my-app:latest .
```

If the Dockerfile is located in a subdirectory:

```bash
docker build -f docker/Dockerfile -t my-app:latest .
```

The final argument specifies the build context. It is not automatically the directory containing the Dockerfile.

# 🗁 Fix Build Context Problems

The build context determines which files are available to Docker during a build.

For example:

```bash
docker build -t my-app:latest .
```

Here, `.` represents the current directory as the build context.

Consider this project structure:

```text
project/
├── Dockerfile
├── package.json
├── package-lock.json
├── src/
│   └── server.js
└── docker/
    └── nginx.conf
```

If the build context is the project directory, the Dockerfile can access the listed project files.

However, this command uses the `docker` directory as its context:

```bash
docker build -f docker/Dockerfile -t my-app:latest docker/
```

A `COPY` instruction cannot access files outside that context.

For example:

```dockerfile
COPY package.json /app/
```

will fail if `package.json` is outside the selected build context.

Correct the command:

```bash
docker build -f docker/Dockerfile -t my-app:latest .
```

The build context should be the smallest directory containing all required build inputs.

# 🗁 Fix COPY and ADD Errors

A common build failure occurs when Docker cannot locate a file referenced by `COPY` or `ADD`.

Example error:

```text
COPY failed: file not found in build context
```

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Verify that the source files exist:

```bash
ls -la package.json package-lock.json
```

Check the build context:

```bash
docker build --progress=plain -t my-app:latest .
```

Common causes:

* Incorrect filename.
* Incorrect relative path.
* Incorrect capitalization.
* File excluded by `.dockerignore`.
* Wrong build context.
* Missing generated files.
* Incorrect monorepo directory selection.

Linux filesystems are commonly case-sensitive.

For example, `Package.json` and `package.json` are different filenames.

Correct the Dockerfile path or build context rather than copying files from arbitrary host locations.

# 🗁 Fix .dockerignore Problems

The `.dockerignore` file excludes files and directories from the build context.

Example:

```text
node_modules
.git
.env
dist
coverage
```

This prevents unnecessary files from being transferred to the builder.

However, an incorrect pattern can exclude required application files.

For example:

```text
*.json
```

may exclude `package.json` and `package-lock.json`.

Inspect the file:

```bash
cat .dockerignore
```

Temporarily rename it for diagnostic purposes:

```bash
mv .dockerignore .dockerignore.backup
```

Retry the build:

```bash
docker build --no-cache -t my-app:debug .
```

If the build succeeds, inspect the ignore patterns and restore the file with corrected rules:

```bash
mv .dockerignore.backup .dockerignore
```

Do not permanently remove `.dockerignore` without understanding its purpose. It may protect sensitive files and reduce build-context size.

# 🗁 Fix Base Image Resolution Failures

Docker must resolve the base image specified by `FROM`.

Example:

```dockerfile
FROM node:22-alpine
```

A build may fail because:

* The image name is incorrect.
* The requested tag does not exist.
* The registry is unavailable.
* Network connectivity is interrupted.
* Registry authentication is required.
* The image manifest does not support the target platform.

Test the image pull independently:

```bash
docker pull node:22-alpine
```

Inspect available local images:

```bash
docker images
```

Verify the image name and tag:

```dockerfile
FROM node:22-alpine
```

Avoid assuming that every tag exists. Confirm the intended image and version from its publisher.

For private registries, authenticate before building:

```bash
docker login <registry-host>
```

Then retry the build.

# 🗁 Fix Dependency Installation Failures

Dependency installation frequently fails during image construction.

Examples include:

```text
npm ERR! code ERESOLVE
```

```text
Could not resolve dependencies
```

```text
Unable to locate package
```

```text
Temporary failure resolving
```

Possible causes:

* Dependency version conflicts.
* Missing lockfiles.
* Incorrect package manager.
* Network connectivity problems.
* Registry outages.
* Invalid package configuration.
* Unsupported runtime versions.
* Missing system libraries.

For a Node.js application, use a lockfile-based installation:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

`npm ci` provides a reproducible installation based on the lockfile.

If using another package manager, copy its corresponding lockfile and use the appropriate installation command.

Examples:

```dockerfile
RUN pnpm install --frozen-lockfile
```

```dockerfile
RUN yarn install --immutable
```

The exact command depends on the package manager and version used by the project.

# 🗁 Fix Package Repository and Network Errors

A Docker build may fail while downloading operating-system packages.

Example:

```text
Temporary failure resolving 'deb.debian.org'
```

or:

```text
Could not connect to archive.ubuntu.com
```

Check host connectivity:

```bash
ping -c 4 1.1.1.1
```

Check DNS resolution:

```bash
getent hosts deb.debian.org
```

Check whether the registry or package repository is accessible:

```bash
curl -I https://deb.debian.org
```

For Debian-based images:

```dockerfile
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    curl \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*
```

For Alpine-based images:

```dockerfile
RUN apk add --no-cache curl ca-certificates
```

If DNS resolution fails inside the builder but works on the host, investigate Docker daemon DNS configuration, network restrictions, proxy configuration, and the selected BuildKit builder.

Avoid hardcoding temporary repository mirrors unless there is a documented operational requirement.

# 🗁 Fix RUN Command Failures

A Dockerfile `RUN` instruction executes a command during image construction.

Example:

```dockerfile
RUN npm run build
```

If the command returns a non-zero exit code, Docker stops the build.

Typical errors:

```text
/bin/sh: npm: not found
```

```text
/bin/sh: 1: make: not found
```

```text
Error: Cannot find module
```

Inspect the failing command and verify:

* Required executable is installed.
* Working directory is correct.
* Required files have been copied.
* Environment variables are available.
* Dependencies are installed.
* Command syntax is valid.
* Required system libraries exist.

For example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build
```

The dependency installation must occur before executing the application build command.

# 🗁 Fix Dockerfile Instruction Ordering

Dockerfile instruction order affects build correctness and cache efficiency.

Incorrect example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

RUN npm run build

COPY . .
```

The build command runs before the source files are copied.

Corrected example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build
```

A typical dependency-aware build sequence is:

1. Select the base image.
2. Set the working directory.
3. Copy dependency manifests.
4. Install dependencies.
5. Copy application source.
6. Build the application.
7. Configure the runtime command.

Correct instruction ordering avoids missing-file errors and unnecessary dependency reinstallation.

# 🗁 Fix Invalid Dockerfile Syntax

Dockerfile instructions must follow the supported syntax.

Incorrect example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json

RUN npm install
```

The `COPY` instruction requires both a source and a destination.

Corrected example:

```dockerfile
COPY package.json /app/
```

Another incorrect example:

```dockerfile
FROM node:22-alpine

RUN npm install
WORKDIR /app
```

This may execute the dependency installation in an unintended directory.

Corrected example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci
```

Review the Dockerfile reference and error output when an instruction is rejected.

# 🗁 Fix ARG and ENV Configuration

Docker provides `ARG` and `ENV` for build-time and runtime configuration.

`ARG` defines build-time variables:

```dockerfile
ARG NODE_ENV=production
```

`ENV` defines environment variables in the resulting image:

```dockerfile
ENV NODE_ENV=production
```

Supply a build argument:

```bash
docker build \
  --build-arg NODE_ENV=production \
  -t my-app:latest .
```

Example Dockerfile:

```dockerfile
FROM node:22-alpine

ARG NODE_ENV=production

ENV NODE_ENV=${NODE_ENV}

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

Important considerations:

* Build arguments are intended for build-time configuration.
* Environment variables are available to the application at runtime.
* Build arguments are not a secure secret-storage mechanism.
* Do not place passwords or access tokens in Dockerfile instructions.
* Use BuildKit secret mounts for sensitive build-time credentials.

# 🗁 Fix Multi-Stage Build Failures

Multi-stage builds use multiple `FROM` instructions to separate build dependencies from runtime dependencies.

Example:

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:stable-alpine AS production

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
```

Common failures:

* Incorrect stage name.
* Incorrect source path.
* Missing build artifacts.
* Build command did not generate the expected directory.
* Incorrect destination path.
* Required runtime dependencies were excluded.

Inspect the build stage:

```dockerfile
RUN npm run build && ls -la /app/dist
```

Verify the expected artifact directory exists before copying it into the final stage.

The following instruction:

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

requires `/app/dist` to exist in the `builder` stage.

# 🗁 Fix Cross-Platform Build Failures

Images and build tools may behave differently across CPU architectures.

Common architectures include:

| Architecture | Common platform identifier |
|---|---|
| x86-64 | `linux/amd64` |
| ARM 64-bit | `linux/arm64` |
| ARM 32-bit | `linux/arm/v7` |

Inspect the host architecture:

```bash
uname -m
```

Inspect the base image architecture:

```bash
docker image inspect --format '{{.Os}}/{{.Architecture}}' node:22-alpine
```

Build for a specific platform:

```bash
docker buildx build \
  --platform linux/amd64 \
  -t my-app:latest .
```

Build for multiple platforms:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/my-app:latest \
  --push .
```

Some cross-platform builds require emulation or a compatible remote builder.

A build can also fail when native dependencies are compiled for the build platform but later executed on a different target architecture.

Ensure that native binaries and dependencies are built for the intended runtime platform.

# 🗁 Fix Build Cache Problems

Docker reuses previously generated layers when their inputs and instructions permit cache reuse.

An outdated or unsuitable cached layer can cause unexpected build results.

Build without cache:

```bash
docker build --no-cache -t my-app:latest .
```

Use BuildKit explicitly:

```bash
DOCKER_BUILDKIT=1 docker build --progress=plain -t my-app:latest .
```

Inspect builder cache usage:

```bash
docker buildx du
```

Remove unused build cache:

```bash
docker builder prune
```

Remove all unused build cache:

```bash
docker builder prune --all
```

Use cache cleanup only when necessary. Removing cache can increase subsequent build times.

For reproducible builds, use dependency lockfiles and avoid relying on mutable external inputs.

# 🗁 Fix BuildKit Problems

BuildKit is Docker's modern build backend.

Inspect available builders:

```bash
docker buildx ls
```

Inspect the selected builder:

```bash
docker buildx inspect
```

Bootstrap the selected builder if required:

```bash
docker buildx inspect --bootstrap
```

Create a new builder:

```bash
docker buildx create --name troubleshooting-builder --driver docker-container --use
```

Inspect the builder:

```bash
docker buildx inspect --bootstrap
```

Build with detailed output:

```bash
docker buildx build --progress=plain -t my-app:debug .
```

If a builder is unavailable, check Docker Engine connectivity, builder-container state, network access, and daemon logs.

Do not delete builder resources without checking whether other projects depend on them.

# 🗁 Fix Docker Build Memory Problems

Large builds can consume significant memory.

Symptoms may include:

* Build process terminated unexpectedly.
* Compiler process killed.
* Exit code `137`.
* BuildKit worker termination.
* Host memory exhaustion.

Check available memory:

```bash
free -h
```

Check memory-related kernel messages:

```bash
sudo journalctl -k --no-pager | grep -i -E 'oom|out of memory|killed process'
```

Inspect active container resource usage:

```bash
docker stats
```

Potential solutions:

* Increase available host memory.
* Reduce parallel build tasks.
* Optimize application compilation.
* Avoid unnecessarily large build contexts.
* Use appropriate builder resource limits.
* Build large applications in smaller stages.
* Close unrelated memory-intensive processes.

For example, a Node.js build may use a larger heap:

```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=3072"
```

The value should be selected according to available memory. Increasing application memory limits without sufficient host memory can worsen system instability.

# 🗁 Fix Docker Build Disk Space Problems

Builds may fail because Docker cannot write additional image layers or temporary files.

Common error:

```text
no space left on device
```

Check filesystem capacity:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Inspect Docker storage usage:

```bash
docker system df
```

Inspect detailed usage:

```bash
docker system df -v
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Do not remove volumes or images that are required by active applications.

If Docker uses a dedicated data partition, verify that the partition is mounted and has sufficient capacity.

# 🗁 Fix Proxy and Certificate Errors

Corporate networks may require an HTTP or HTTPS proxy for image builds.

Common symptoms:

```text
proxyconnect tcp: connection refused
```

```text
x509: certificate signed by unknown authority
```

Check proxy variables:

```bash
env | grep -i proxy
```

Inspect Docker daemon proxy configuration:

```bash
docker info
```

For builds that require proxy access, pass appropriate proxy build arguments:

```bash
docker build \
  --build-arg HTTP_PROXY=http://proxy.example.com:8080 \
  --build-arg HTTPS_PROXY=http://proxy.example.com:8080 \
  -t my-app:latest .
```

Use the actual approved proxy endpoint.

For private certificate authorities, configure the appropriate CA trust on the host, Docker daemon, builder, and image as required by the network architecture.

Do not disable TLS verification as a permanent workaround.

# 🗁 Fix Build Secrets and Private Dependency Access

Some builds need private package registries, repositories, or authenticated downloads.

Avoid embedding credentials directly in the Dockerfile:

```dockerfile
ARG TOKEN
RUN echo "$TOKEN"
```

This can expose sensitive values through build metadata, logs, or image history.

Use BuildKit secret mounts instead.

Build command:

```bash
docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t my-app:latest .
```

Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci

COPY . .

CMD ["npm", "start"]
```

The secret is mounted for the relevant build instruction instead of being stored as a normal image layer.

Protect secret files on the host and ensure that build logs do not expose credentials.

# 🗁 Use Build Arguments and Targeted Debugging

A complex Dockerfile can be simplified temporarily to identify the failing stage.

For example:

```dockerfile
FROM node:22-alpine AS base

WORKDIR /app

COPY package*.json ./

FROM base AS dependencies

RUN npm ci

FROM dependencies AS builder

COPY . .

RUN npm run build
```

Build a particular stage:

```bash
docker build \
  --target dependencies \
  -t my-app:dependencies .
```

Build the final stage:

```bash
docker build \
  --target builder \
  -t my-app:builder .
```

This makes it easier to determine whether the problem originates in dependency installation or application compilation.

Temporary diagnostic instructions should be removed or reviewed before publishing the production image.

# 🗁 Validate a Dockerfile Before Building

Use Dockerfile-aware tooling where available.

BuildKit supports Dockerfile syntax checks through build options in supported versions:

```bash
docker build --check .
```

For projects using Hadolint:

```bash
hadolint Dockerfile
```

A Dockerfile linter can identify:

* Invalid or suspicious instructions.
* Unnecessary package installation.
* Missing dependency practices.
* Inefficient layer ordering.
* Risky configuration.
* Potential security problems.

A successful syntax check does not guarantee that external dependencies, build commands, or runtime behavior will work.

# 🗁 Diagnose Docker Image Build Failures

```mermaid
flowchart TD
    A["Docker Image Build Fails"] --> B["Run Build with Plain Progress"]
    B --> C["Identify Failed Instruction"]
    C --> D{"Failure Category"}
    D -->|Dockerfile Missing| E["Check Dockerfile Path"]
    D -->|COPY or ADD| F["Check Build Context and Ignore Rules"]
    D -->|FROM| G["Check Base Image and Registry"]
    D -->|RUN| H["Check Command and Dependencies"]
    D -->|BuildKit| I["Inspect Builder and Cache"]
    D -->|Resource Error| J["Check Memory and Disk"]
    D -->|Platform Error| K["Check Target Architecture"]
    D -->|Authentication| L["Check Registry and Build Secrets"]
    E --> M["Apply Correction"]
    F --> M
    G --> M
    H --> M
    I --> M
    J --> M
    K --> M
    L --> M
    M --> N["Rebuild Image"]
    N --> O{"Build Successful?"}
    O -->|Yes| P["Inspect and Test Image"]
    O -->|No| B
```

# 🗁 Common Docker Build Errors

| Error | Possible cause |
|---|---|
| `Dockerfile not found` | Incorrect Dockerfile path |
| `file not found in build context` | Incorrect `COPY` path or build context |
| `failed to solve` | BuildKit could not complete a build operation |
| `npm ERR! ERESOLVE` | Dependency version conflict |
| `Temporary failure resolving` | DNS or network problem |
| `manifest unknown` | Requested base image tag unavailable |
| `pull access denied` | Registry authentication or permission problem |
| `exec format error` | Platform or executable architecture mismatch |
| `no space left on device` | Disk or inode exhaustion |
| `permission denied` | File or execution permissions |
| `process killed` | Resource exhaustion or external termination |
| `checksum mismatch` | Invalid or inconsistent downloaded build input |

The same error message can have multiple causes. Use the full build output to identify the actual failed operation.

# 🗁 Best Practices

* Keep Dockerfiles organized and readable.
* Use official and trusted base images.
* Pin important dependency versions.
* Maintain package-manager lockfiles.
* Use `.dockerignore` to exclude unnecessary files.
* Keep build contexts small.
* Copy dependency manifests before application source to improve caching.
* Use multi-stage builds when appropriate.
* Avoid embedding credentials in Dockerfile instructions.
* Use BuildKit secrets for sensitive build-time information.
* Build and test images for their intended architectures.
* Monitor disk space and memory during large builds.
* Use plain progress output when diagnosing failures.
* Validate Dockerfile syntax and quality.
* Prefer reproducible builds.
* Record the root cause and corrective action.

# 🗁 Verification Checklist

After resolving an image build failure, verify:

* [ ] Docker Engine is available.
* [ ] The intended builder is active.
* [ ] The Dockerfile exists at the expected path.
* [ ] The build context is correct.
* [ ] Required files are not excluded by `.dockerignore`.
* [ ] The base image and tag are valid.
* [ ] Dependency installation succeeds.
* [ ] Required build commands complete successfully.
* [ ] Environment variables and build arguments are correct.
* [ ] Build secrets are supplied securely.
* [ ] Multi-stage build artifacts exist.
* [ ] The target architecture is supported.
* [ ] Sufficient memory and disk space are available.
* [ ] The final image is created successfully.
* [ ] The image has the intended tag.
* [ ] The image can be inspected.
* [ ] A test container starts successfully.
* [ ] Application functionality is verified.

# 🗁 Summary

Docker image build failures can originate from Dockerfile syntax, build-context selection, missing files, dependency installation, network access, registry authentication, build-cache problems, architecture incompatibility, or insufficient system resources.

A reliable troubleshooting process is:

1. Run the build with detailed progress output.
2. Identify the exact failed Dockerfile instruction.
3. Verify the Dockerfile and build context.
4. Inspect dependencies, base images, and external resources.
5. Check BuildKit, cache, and target architecture.
6. Inspect host memory and storage.
7. Correct the underlying problem.
8. Rebuild and inspect the resulting image.
9. Start a test container and verify application behavior.

The most effective approach is to isolate the failing build stage and correct its specific dependency or configuration problem instead of repeatedly rebuilding the entire image without examining the error.

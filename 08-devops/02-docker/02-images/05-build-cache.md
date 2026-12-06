# Docker Build Cache

Docker build cache is a mechanism that allows Docker to reuse the results of previously executed build instructions instead of executing them again.

When building an image, Docker processes instructions in the Dockerfile and creates intermediate build results. If an instruction and its relevant inputs have not changed, Docker can reuse the cached result.

Build caching reduces:

* Image build time.
* Repeated dependency installation.
* Unnecessary command execution.
* Resource consumption.
* Development and CI/CD build costs.

Understanding build cache is essential for writing efficient Dockerfiles and designing optimized container build pipelines.

# 🗁 What Is Docker Build Cache?

Docker build cache stores reusable results from previous build operations.

Consider this Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

During the first build, Docker executes each instruction.

During a subsequent build, Docker checks whether the previous results can be reused.

If the dependency manifests have not changed, Docker can reuse the cached dependency installation instead of running `npm ci` again.

### 🖆 Build Cache Workflow

```mermaid
flowchart TD
    A["Start Docker Build"] --> B["Read Dockerfile"]
    B --> C["Process Build Instruction"]
    C --> D{"Cache Match?"}
    D -->|Yes| E["Reuse Cached Result"]
    D -->|No| F["Execute Instruction"]
    F --> G["Store Build Result"]
    E --> H["Process Next Instruction"]
    G --> H
    H --> I{"More Instructions?"}
    I -->|Yes| C
    I -->|No| J["Build Image"]
```

The builder evaluates instructions and their relevant inputs to determine whether a cached result is reusable.

# 🗁 How Docker Build Cache Works

Docker uses build instructions and their inputs to determine cache validity.

For a typical Dockerfile instruction, the builder considers information such as:

* The instruction itself.
* Relevant files used by the instruction.
* Previous build results.
* Build arguments and other relevant build configuration.
* The behavior of the instruction type.

If the cache key matches an existing result, Docker can reuse it.

Otherwise, the instruction must be executed again.

### 🖆 Example Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

A simplified build sequence:

| Step | Instruction | First Build | Second Build |
|---|---|---|---|
| 1 | `FROM node:22-alpine` | Resolve base image | Reuse available base image |
| 2 | `WORKDIR /app` | Execute | Cached |
| 3 | `COPY package*.json` | Copy files | Cached if inputs are unchanged |
| 4 | `RUN npm ci` | Install dependencies | Cached if its cache key matches |
| 5 | `COPY . .` | Copy application | Reuse if relevant inputs are unchanged |
| 6 | `CMD` | Configure command | Cached |

The table is illustrative. Actual cache behavior depends on the builder, instruction type, build configuration, and available cache records.

# 🗁 Cache Invalidation

Cache invalidation occurs when a build instruction or one of its relevant inputs changes.

When Docker cannot reuse a cached result, it executes the instruction again.

### 🖆 Example: Source Code Changes

Suppose the application contains:

```text
my-app/
├── Dockerfile
├── package.json
├── package-lock.json
└── server.js
```

Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Build the image:

```bash
docker build -t my-app:1.0 .
```

Now modify `server.js` and build again:

```bash
docker build -t my-app:1.1 .
```

The dependency installation layer can remain cached because the dependency manifests have not changed.

The application-copy instruction must be rebuilt because its input changed.

### 🖆 Example: Dependency Changes

Modify `package.json` or `package-lock.json`.

Build again:

```bash
docker build -t my-app:1.2 .
```

The dependency-copy instruction now has different input.

Consequently, the dependency installation instruction must also be executed again.

### 🖆 Cache Invalidation and Instruction Order

When a build instruction cannot reuse its cache, subsequent instructions may also need to be rebuilt.

This is why Dockerfile instruction ordering matters.

A dependency change can invalidate dependency installation and later application-copy operations.

An application source change should ideally invalidate only the operations that actually depend on that source.

# 🗁 Dockerfile Layer Ordering

One of the most important Docker optimization techniques is placing frequently changing files after relatively stable dependencies.

### 🖆 Inefficient Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

RUN npm ci

CMD ["node", "server.js"]
```

This approach copies the entire application before installing dependencies.

When any copied file changes, the `COPY . .` instruction may need to run again, causing the dependency installation step to execute again.

### 🖆 Optimized Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

This approach separates dependency files from frequently changing application source files.

Advantages:

* Dependency installation can be reused when source code changes.
* Builds become faster during development.
* Dependency changes are isolated.
* Dockerfile behavior becomes easier to understand.

### 🖆 Recommended Ordering Strategy

A useful general order is:

1. Base image.
2. Build environment configuration.
3. Dependency manifests.
4. Dependency installation.
5. Stable application resources.
6. Frequently changing source code.
7. Runtime configuration.

The ideal ordering depends on the application's dependency structure and build requirements.

# 🗁 Build Cache and Dockerfile Instructions

Different Dockerfile instructions have different cache behavior.

### 🖆 FROM

```dockerfile
FROM node:22-alpine
```

Selects the base image.

Using a mutable tag means the image referenced by that tag can change over time.

To improve reproducibility, pin an image digest when appropriate.

```dockerfile
FROM node:22-alpine@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

A changed base image can affect subsequent build results.

### 🖆 WORKDIR

```dockerfile
WORKDIR /app
```

Sets the working directory for subsequent instructions.

Its result can normally be reused when the relevant build state is unchanged.

### 🖆 COPY

```dockerfile
COPY package.json package-lock.json ./
```

Copies files from the build context.

Changes to relevant copied files can invalidate the cache for that instruction.

### 🖆 RUN

```dockerfile
RUN npm ci
```

Executes a command during image construction.

If the cache is valid, Docker can reuse the previous result instead of executing the command again.

### 🖆 ADD

```dockerfile
ADD application.tar.gz /app/
```

Adds files or supported archives to the image.

Its cache behavior depends on the source inputs and relevant instruction details.

### 🖆 ARG

```dockerfile
ARG APP_ENV=production
```

Defines a build-time variable.

Changing an argument can affect cache validity for instructions that use it and subsequent dependent build operations.

### 🖆 ENV

```dockerfile
ENV NODE_ENV=production
```

Defines an environment variable in the image configuration.

Changing the instruction changes the build configuration and can affect subsequent cache reuse.

# 🗁 Build Cache Commands

Docker provides several options for controlling build-cache behavior.

### 🖆 Normal Build

```bash
docker build -t my-app:latest .
```

Docker uses available cache records by default.

### 🖆 Build Without Cache

```bash
docker build --no-cache -t my-app:latest .
```

This disables normal cache reuse for the build.

It is useful when you need to execute build instructions again rather than reuse cached results.

It does not necessarily force a fresh download of every base image.

To request an updated base image as well:

```bash
docker build --pull --no-cache -t my-app:latest .
```

### 🖆 Pull Latest Base Image

```bash
docker build --pull -t my-app:latest .
```

Attempts to retrieve an updated version of the referenced base image.

This is particularly useful when using mutable tags.

### 🖆 Build with Plain Progress Output

```bash
docker build --progress=plain -t my-app:latest .
```

Displays detailed build output, making cache reuse and instruction execution easier to inspect.

### 🖆 Build with Buildx

```bash
docker buildx build -t my-app:latest .
```

Uses Docker Buildx and BuildKit.

# 🗁 Build Cache Inspection and Management

Docker provides commands for inspecting and managing builder cache.

### 🖆 Inspect Disk Usage

```bash
docker system df
```

Displays Docker disk usage, including images, containers, volumes, and build cache.

### 🖆 Inspect Builder Cache

```bash
docker buildx du
```

Displays cache usage for the selected Buildx builder.

### 🖆 Prune Build Cache

```bash
docker builder prune
```

Removes unused build cache.

### 🖆 Prune Build Cache Without Confirmation

```bash
docker builder prune -f
```

Removes eligible unused build cache without prompting for confirmation.

### 🖆 Prune All Unused Build Cache

```bash
docker builder prune -a
```

Removes all unused build cache, including cache records that might otherwise remain available for reuse.

### 🖆 Prune Buildx Cache

```bash
docker buildx prune
```

Removes unused cache associated with the selected Buildx builder.

Cache cleanup should be performed according to storage requirements because removing cache can increase the time required for future builds.

# 🗁 BuildKit Cache Mounts

BuildKit supports cache mounts through the `RUN --mount=type=cache` instruction.

A cache mount stores reusable data outside the normal image layer.

This is useful for package managers that maintain their own download caches.

### 🖆 Node.js Example

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .

CMD ["node", "server.js"]
```

The npm cache directory is mounted during the build operation.

Benefits:

* Package downloads can be reused between builds.
* Repeated downloads can be reduced.
* Cached package data does not become part of the resulting image layer.
* Dependency installation can become more efficient.

### 🖆 Python Example

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt ./

RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

The pip download cache can be reused across builds.

### 🖆 Go Example

```dockerfile
# syntax=docker/dockerfile:1

FROM golang:1.24-alpine

WORKDIR /app

COPY go.mod go.sum ./

RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .

RUN go build -o app .

CMD ["./app"]
```

The Go module cache can be reused between builds.

# 🗁 BuildKit Cache Mount Options

A cache mount supports additional options.

Example:

```dockerfile
RUN --mount=type=cache,id=npm-cache,target=/root/.npm,sharing=locked \
    npm ci
```

Common options include:

| Option | Purpose |
|---|---|
| `id` | Identifies a cache mount |
| `target` | Specifies the mount location |
| `sharing` | Controls concurrent cache sharing |
| `readonly` | Mounts the cache as read-only |
| `from` | Specifies a source stage or image |
| `source` | Selects a source directory within the mount source |

The `sharing` option supports values such as:

* `shared`: Multiple builds can share the cache.
* `private`: Concurrent builds use separate cache instances.
* `locked`: Other builds wait until the cache is available.

Choose the sharing mode according to the package manager's concurrency requirements.

# 🗁 BuildKit Cache Export and Import

BuildKit supports exporting and importing cache records.

This is especially useful in CI/CD pipelines where build environments may be temporary.

Without external cache storage, a fresh CI runner may not have access to the cache produced by a previous runner.

### 🖆 Export Cache to a Registry

```bash
docker buildx build \
  --tag registry.example.com/my-app:latest \
  --cache-to type=registry,ref=registry.example.com/my-app:buildcache,mode=max \
  --push \
  .
```

The build cache is exported to a registry.

### 🖆 Import Cache from a Registry

```bash
docker buildx build \
  --tag registry.example.com/my-app:latest \
  --cache-from type=registry,ref=registry.example.com/my-app:buildcache \
  --push \
  .
```

The builder attempts to reuse cache records from the specified registry reference.

### 🖆 Cache Export Modes

| Mode | Description |
|---|---|
| `min` | Exports cache records for the resulting image |
| `max` | Exports cache records for intermediate build stages as well |

The maximum mode can improve cache reuse for complex multi-stage builds, although it may require more storage.

# 🗁 Cache in Multi-Stage Builds

Multi-stage builds can benefit significantly from caching.

Consider:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

FROM node:22-alpine AS build

WORKDIR /app

COPY --from=dependencies /app/node_modules ./node_modules

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html
```

The dependency stage can be reused when its inputs remain unchanged.

Changing application source files does not necessarily require reinstalling dependencies.

Only the affected build operations need to be executed again.

Multi-stage builds and cache optimization are complementary techniques, but they solve different problems:

* Multi-stage builds control which artifacts enter the final image.
* Build cache reduces repeated work during image construction.

# 🗁 Cache and Reproducible Builds

Build cache improves performance, but cache reuse does not automatically guarantee reproducibility.

A reproducible build should produce consistent outputs from controlled inputs.

Important considerations include:

* Pin base images to verified digests.
* Lock application dependencies.
* Use immutable source references.
* Avoid relying on changing external resources.
* Control build arguments and environment configuration.
* Use predictable build commands.
* Manage generated artifacts consistently.

For example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build
```

Using `npm ci` with a committed lock file provides more predictable dependency installation than relying on an unconstrained dependency installation process.

# 🗁 Common Build Cache Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Dependencies install on every build | Dependency files are copied after application source | Copy dependency manifests first |
| Cache is not reused | Relevant instruction inputs changed | Inspect build inputs and instruction order |
| Build uses outdated dependencies | Cached installation is still valid for unchanged inputs | Update lock files when dependencies change |
| Builds are slow in CI | Runner does not retain local cache | Import and export external BuildKit cache |
| Disk usage is high | Unused cache records accumulate | Inspect and prune unused cache |
| Package downloads repeat | Package-manager cache is not retained | Use BuildKit cache mounts |
| Base image is outdated | Mutable tag has not been refreshed | Build with `--pull` |
| Build unexpectedly reruns commands | Build arguments or earlier instructions changed | Inspect cache invalidation dependencies |

# 🗁 Practical Example: Optimize a Node.js Dockerfile

This exercise compares a basic Dockerfile with an optimized Dockerfile.

### 🖆 Step 1: Create a Project

```bash
mkdir docker-cache-demo

cd docker-cache-demo
```

### 🖆 Step 2: Create package.json

```json
{
  "name": "docker-cache-demo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

Generate the lock file:

```bash
npm install
```

### 🖆 Step 3: Create server.js

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Docker build cache example");
});

app.listen(3000, "0.0.0.0", () => {
  console.log("Application running on port 3000");
});
```

### 🖆 Step 4: Create an Inefficient Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

RUN npm ci

EXPOSE 3000

CMD ["node", "server.js"]
```

Save it as `Dockerfile.inefficient`.

Build:

```bash
docker build \
  -f Dockerfile.inefficient \
  -t cache-demo:inefficient \
  .
```

Modify `server.js` and build again.

Observe whether the dependency installation instruction can reuse its cache.

### 🖆 Step 5: Create an Optimized Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY server.js .

EXPOSE 3000

CMD ["node", "server.js"]
```

Save it as `Dockerfile.optimized`.

Build:

```bash
docker build \
  -f Dockerfile.optimized \
  -t cache-demo:optimized \
  .
```

Modify `server.js` and build again:

```bash
docker build \
  -f Dockerfile.optimized \
  -t cache-demo:optimized \
  .
```

The dependency installation step can remain cached when the dependency manifests and relevant build inputs are unchanged.

### 🖆 Step 6: Inspect Build Output

```bash
docker build \
  --progress=plain \
  -f Dockerfile.optimized \
  -t cache-demo:optimized \
  .
```

Inspect the output to identify cached and executed operations.

### 🖆 Step 7: Experiment with Dependency Changes

Modify `package.json` or regenerate `package-lock.json`.

Build again:

```bash
docker build \
  --progress=plain \
  -f Dockerfile.optimized \
  -t cache-demo:optimized \
  .
```

Observe how dependency installation is rebuilt when its relevant inputs change.

# 🗁 Docker Build Cache Best Practices

* Order Dockerfile instructions to maximize reuse.
* Copy dependency manifests before frequently changing source files.
* Use `.dockerignore` to exclude unnecessary context files.
* Use lock files for predictable dependency installation.
* Use BuildKit cache mounts for package-manager caches.
* Use external cache exporters and importers in CI/CD.
* Pin important base images to verified digests.
* Avoid unnecessary changes to early Dockerfile instructions.
* Separate build dependencies from runtime dependencies when appropriate.
* Inspect build output when cache behavior is unexpected.
* Prune unused cache when storage management requires it.
* Avoid placing secrets in build arguments or image layers.
* Do not assume a cached build is automatically reproducible or secure.

# 🗁 Key Takeaways

* Docker build cache reuses previous build results.
* Cache reuse depends on instructions and their relevant inputs.
* Changes to an instruction or its inputs can invalidate its cache.
* An invalidated instruction can cause subsequent operations to rebuild.
* Dockerfile ordering strongly affects build performance.
* Copying dependency manifests before application source is a common optimization.
* `--no-cache` disables normal cache reuse.
* `--pull` requests an updated base image.
* BuildKit supports cache mounts and external cache storage.
* Multi-stage builds can reuse intermediate build stages.
* Cache optimization improves performance but does not replace reproducible-build practices.

# 🗁 Practice Exercises

1. Explain how Docker build cache works.
2. Build an image twice and compare the build output.
3. Modify a source file and observe cache invalidation.
4. Modify a dependency manifest and observe the resulting build behavior.
5. Explain why Dockerfile instruction ordering matters.
6. Rewrite an inefficient Node.js Dockerfile to improve cache reuse.
7. Compare `--no-cache` and `--pull`.
8. Inspect build-cache disk usage.
9. Prune unused Docker build cache.
10. Configure a BuildKit cache mount for npm.
11. Configure a BuildKit cache mount for pip.
12. Explain the difference between a normal build layer and a cache mount.
13. Export BuildKit cache to a container registry.
14. Import external cache in a CI/CD pipeline.
15. Explain how cache works with multi-stage builds.
16. Describe how to make Docker builds more reproducible.

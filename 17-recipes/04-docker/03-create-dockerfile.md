# Create a Dockerfile

A Dockerfile is a text file containing instructions that Docker uses to build a container image. It defines the base image, working directory, application files, dependencies, environment variables, exposed ports, and startup command.

A well-structured Dockerfile makes application builds reproducible, improves build performance through layer caching, and helps create secure, maintainable container images.

This guide covers:

* Dockerfile structure and syntax.
* Essential Dockerfile instructions.
* Building and running an image.
* Layer caching and build optimization.
* Build arguments and environment variables.
* Multi-stage builds.
* Non-root execution and security.
* Common mistakes and troubleshooting.

# 🗁 Prerequisites

Install Docker Engine or Docker Desktop and verify the installation:

```bash
docker --version
docker info
```

Create a working directory:

```bash
mkdir dockerfile-example
cd dockerfile-example
```

# 🗁 Understand Dockerfile Structure

A Dockerfile contains a sequence of instructions. Docker processes these instructions to construct image layers and configure the resulting image.

Example:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

CMD ["npm", "start"]
```

Each instruction defines a particular part of the image configuration or build process.

The general structure is:

```text
Dockerfile
│
├── Base image
├── Build-time configuration
├── Working directory
├── Dependency installation
├── Application source
├── Runtime configuration
├── Port documentation
└── Startup command
```

# 🗁 Dockerfile Syntax

Dockerfile instructions are generally written in uppercase, followed by their arguments.

```dockerfile
INSTRUCTION arguments
```

For example:

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package.json ./
RUN npm install
CMD ["npm", "start"]
```

Instruction names are case-insensitive, but uppercase is the conventional style.

Comments begin with `#`:

```dockerfile
# Select the Node.js base image
FROM node:24-alpine

# Set the application directory
WORKDIR /app
```

A Dockerfile can contain parser directives at the beginning of the file:

```dockerfile
# syntax=docker/dockerfile:1
```

Parser directives must appear before ordinary comments and instructions. They configure how Docker interprets the Dockerfile.

# 🗁 Essential Dockerfile Instructions

### 🖆 FROM

The `FROM` instruction selects the base image.

```dockerfile
FROM node:24-alpine
```

General syntax:

```dockerfile
FROM image[:tag] [AS name]
```

Examples:

```dockerfile
FROM ubuntu:24.04

FROM python:3.13-slim

FROM node:24-alpine

FROM nginx:alpine
```

A base image supplies the filesystem and software environment on which the application image is built.

You can use multiple `FROM` instructions to create multiple build stages.

```dockerfile
FROM node:24-alpine AS builder

WORKDIR /app

# Build instructions go here

FROM nginx:alpine

# Runtime instructions go here
```

### 🖆 WORKDIR

The `WORKDIR` instruction sets the working directory for subsequent instructions.

```dockerfile
WORKDIR /app
```

If the directory does not exist, Docker creates it.

Example:

```dockerfile
FROM node:24-alpine

WORKDIR /app

RUN pwd
```

The `RUN` instruction executes from `/app`.

Prefer an explicit `WORKDIR` rather than repeatedly using `cd` inside shell commands.

### 🖆 COPY

The `COPY` instruction copies files or directories from the build context into the image.

```dockerfile
COPY package.json ./
```

General syntax:

```dockerfile
COPY [OPTIONS] source destination
```

Copy an individual file:

```dockerfile
COPY package.json /app/
```

Copy multiple files:

```dockerfile
COPY package.json package-lock.json ./
```

Copy a directory:

```dockerfile
COPY src/ ./src/
```

Copy the entire build context:

```dockerfile
COPY . .
```

Set file ownership:

```dockerfile
COPY --chown=node:node . .
```

The source paths are interpreted relative to the build context, not the Dockerfile's directory.

Files excluded through `.dockerignore` are not available to ordinary `COPY` operations from the build context.

### 🖆 ADD

The `ADD` instruction copies files into the image, with additional capabilities.

```dockerfile
ADD archive.tar.gz /app/
```

Unlike `COPY`, `ADD` can automatically extract supported local tar archives and retrieve remote resources using supported URL sources.

For ordinary file copying, prefer `COPY` because its behavior is simpler and more predictable.

Use `ADD` only when its additional functionality is intentionally required.

### 🖆 RUN

The `RUN` instruction executes commands during image construction.

```dockerfile
RUN npm install
```

Install system packages on Debian-based images:

```dockerfile
RUN apt-get update && apt-get install -y curl
```

For cleaner image layers, remove package metadata in the same instruction:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

Install packages on Alpine-based images:

```dockerfile
RUN apk add --no-cache curl
```

`RUN` executes during the build process. Its resulting filesystem changes are stored in image layers.

### 🖆 CMD

The `CMD` instruction defines the default command or arguments when a container starts.

Exec form:

```dockerfile
CMD ["node", "server.js"]
```

Shell form:

```dockerfile
CMD node server.js
```

A Dockerfile should normally have one effective `CMD` instruction. If multiple `CMD` instructions are present, only the last one takes effect.

The exec form is generally preferred because it starts the process directly rather than placing it behind a shell.

### 🖆 ENTRYPOINT

The `ENTRYPOINT` instruction defines the executable that runs when a container starts.

```dockerfile
ENTRYPOINT ["node", "server.js"]
```

A common combination uses `ENTRYPOINT` for the main executable and `CMD` for default arguments:

```dockerfile
ENTRYPOINT ["node"]

CMD ["server.js"]
```

The container runs:

```bash
node server.js
```

You can override the default command-line arguments:

```bash
docker run my-node-app worker.js
```

This executes:

```bash
node worker.js
```

Use `ENTRYPOINT` when the container is intended to behave like a specific executable. Use `CMD` when defining a default command that users may easily override.

### 🖆 ENV

The `ENV` instruction defines environment variables that are available during subsequent build instructions and in containers created from the image.

```dockerfile
ENV NODE_ENV=production
ENV PORT=3000
```

Multiple variables can also be declared:

```dockerfile
ENV NODE_ENV=production PORT=3000
```

Applications can read these values through their runtime environment.

For Node.js:

```javascript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

Environment variables are appropriate for ordinary configuration, not confidential credentials.

### 🖆 ARG

The `ARG` instruction defines a build-time variable.

```dockerfile
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine
```

Override the value during the build:

```bash
docker build \
  --build-arg NODE_VERSION=22 \
  -t my-node-app .
```

An argument declared before the first `FROM` can be used in a `FROM` instruction. To use it inside a build stage, declare it again within that stage:

```dockerfile
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine

ARG NODE_VERSION

RUN echo "Building with Node.js ${NODE_VERSION}"
```

Unlike `ENV`, `ARG` is intended for build-time configuration and does not automatically become a runtime environment variable.

Do not use build arguments to pass passwords, tokens, or other secrets. Build arguments can be exposed through image metadata, build history, or other build records.

### 🖆 EXPOSE

The `EXPOSE` instruction documents the port on which the application listens.

```dockerfile
EXPOSE 3000
```

For multiple ports:

```dockerfile
EXPOSE 3000
EXPOSE 3001
```

`EXPOSE` does not publish the port to the host.

Publish ports when starting a container:

```bash
docker run -d -p 3000:3000 my-node-app
```

### 🖆 USER

The `USER` instruction sets the user and optionally the group used by subsequent build instructions and runtime commands.

```dockerfile
USER node
```

Example:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

Running applications as non-root users reduces the impact of certain security vulnerabilities.

Ensure the selected user has the permissions required to read application files and write to necessary directories.

### 🖆 VOLUME

The `VOLUME` instruction declares mount points for persistent or externally managed data.

```dockerfile
VOLUME ["/app/data"]
```

A volume can be mounted when starting a container:

```bash
docker run -d \
  --name my-app \
  -v app-data:/app/data \
  my-app
```

Declaring a volume does not define a complete backup strategy. Manage volume lifecycle, access, and backups separately.

### 🖆 LABEL

The `LABEL` instruction adds metadata to an image.

```dockerfile
LABEL maintainer="team@example.com"
LABEL version="1.0"
LABEL description="Node.js application"
```

Multiple labels can be written in one instruction:

```dockerfile
LABEL version="1.0" \
      description="Production Node.js application" \
      vendor="Example Organization"
```

Labels can be inspected using:

```bash
docker image inspect my-app
```

Avoid placing confidential information in labels.

### 🖆 HEALTHCHECK

The `HEALTHCHECK` instruction defines a command that Docker executes to assess container health.

```dockerfile
HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=10s \
  --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

The application must provide the health endpoint, and the image must contain the required HTTP client.

Docker records health status separately from the container's running or stopped state.

A health check does not automatically restart an unhealthy container.

### 🖆 STOPSIGNAL

The `STOPSIGNAL` instruction defines the system signal sent to the container's main process when Docker stops it.

```dockerfile
STOPSIGNAL SIGTERM
```

Applications should handle termination signals properly so they can finish active work and release resources.

### 🖆 SHELL

The `SHELL` instruction changes the default shell used by shell-form instructions.

For example, on a Windows-based image:

```dockerfile
SHELL ["powershell", "-Command"]
```

For Linux images, the default shell is generally `/bin/sh -c`.

Use `SHELL` only when a different shell is specifically required.

# 🗁 CMD vs ENTRYPOINT vs RUN

These instructions have different execution purposes.

| Instruction | Execution time | Purpose |
|---|---|---|
| `RUN` | Image build | Executes commands while building the image. |
| `CMD` | Container startup | Defines the default command or arguments. |
| `ENTRYPOINT` | Container startup | Defines the main executable. |

Example:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

ENTRYPOINT ["node"]

CMD ["server.js"]
```

During the build:

```bash
RUN npm install
```

When the container starts:

```bash
node server.js
```

# 🗁 Shell Form vs Exec Form

Many Dockerfile instructions support different command formats.

### 🖆 Shell Form

```dockerfile
CMD node server.js
```

Docker executes the command through a shell.

On Linux, this is generally equivalent to:

```bash
/bin/sh -c "node server.js"
```

### 🖆 Exec Form

```dockerfile
CMD ["node", "server.js"]
```

Docker starts the executable directly.

Exec form is generally preferable for application processes because it avoids an intermediate shell and provides more predictable signal handling.

This distinction is particularly important for graceful shutdown and container lifecycle management.

# 🗁 Build Context and .dockerignore

The build context is the set of files made available to the Docker builder.

When running:

```bash
docker build -t my-app .
```

The current directory is used as the build context.

Docker reads `.dockerignore` to exclude unnecessary files from that context.

Example `.dockerignore`:

```dockerignore
node_modules
.git
.env
.env.*
coverage
dist
*.log
```

A smaller build context provides several benefits:

* Faster build preparation and transfer.
* Less unnecessary data available to build instructions.
* Reduced risk of accidentally including local secrets.
* Better build efficiency.

Keep the Dockerfile and `.dockerignore` in the intended build context and verify that required files are not excluded.

# 🗁 Docker Image Layers

Docker builds an image through a sequence of filesystem changes and image configuration.

Most instructions that modify the filesystem create or contribute to image layers. Instructions that configure image metadata may change image configuration without creating a filesystem layer.

For example:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

The build process can be represented as:

```mermaid
flowchart TD
    A["Base Image"] --> B["Working Directory"]
    B --> C["Copy Dependency Files"]
    C --> D["Install Dependencies"]
    D --> E["Copy Application Source"]
    E --> F["Final Image Configuration"]
    F --> G["Container Image"]
```

Image layers are reused through Docker's build cache when their relevant inputs and instructions remain unchanged.

# 🗁 Optimize Docker Layer Caching

Docker can reuse previously generated build results when instructions and their relevant inputs have not changed.

Consider this less efficient Dockerfile:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY . .

RUN npm install

CMD ["npm", "start"]
```

A source-code change can invalidate the layer containing `COPY . .`, which may also force dependency installation to run again.

A better arrangement is:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Now dependency installation can be reused when only application source files change.

### 🖆 Inspect Build Cache

Build the image:

```bash
docker build -t my-node-app .
```

Build it again without changing any inputs:

```bash
docker build -t my-node-app .
```

Docker can reuse cached results for eligible instructions.

### 🖆 Disable Build Cache

To force a fresh build:

```bash
docker build --no-cache -t my-node-app .
```

Use this when diagnosing cache-related problems or when a fresh dependency installation is intentionally required.

### 🖆 Use BuildKit Cache Mounts

BuildKit supports cache mounts for package-manager caches.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .

CMD ["npm", "start"]
```

The npm cache can persist between builds without being included in the final image layer.

Cache mounts are especially useful for builds that repeatedly install large dependency sets.

# 🗁 Use Build Arguments and Environment Variables

Build arguments and environment variables serve different purposes.

Example:

```dockerfile
FROM node:24-alpine

ARG APP_VERSION=1.0.0

WORKDIR /app

ENV NODE_ENV=production
ENV APP_VERSION=${APP_VERSION}

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Build with a custom version:

```bash
docker build \
  --build-arg APP_VERSION=2.0.0 \
  -t my-app:2.0.0 .
```

The build argument supplies a value during image construction. The `ENV` instruction makes the selected value available at runtime.

### 🖆 BuildKit Secrets

Do not pass confidential credentials through `ARG` or `ENV`.

BuildKit provides secret mounts for build-time operations that require credentials.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci

COPY . .

CMD ["npm", "start"]
```

Build with a local secret file:

```bash
docker build \
  --secret id=npmrc,src=$HOME/.npmrc \
  -t my-private-node-app .
```

The mounted secret is available only during the relevant build instruction and is not automatically stored in the resulting image layer.

Protect the source secret file and restrict access to it.

# 🗁 Create a Complete Node.js Dockerfile

Create a sample application:

```text
node-app/
├── src/
│   └── server.js
├── .dockerignore
├── Dockerfile
├── package.json
└── package-lock.json
```

Example `src/server.js`:

```javascript
const http = require("node:http");

const PORT = Number(process.env.PORT) || 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/json"
  });

  res.end(JSON.stringify({
    message: "Dockerfile example is running",
    version: process.env.APP_VERSION || "1.0.0"
  }));
});

server.listen(PORT, "0.0.0.0", () => {
  console.log(`Server listening on port ${PORT}`);
});
```

Example `package.json`:

```json
{
  "name": "node-app",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node src/server.js"
  }
}
```

Generate the lockfile:

```bash
npm install
```

Example `.dockerignore`:

```dockerignore
node_modules
.git
.env
.env.*
coverage
dist
*.log
```

Create `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY src ./src

USER node

EXPOSE 3000

CMD ["node", "src/server.js"]
```

Build the image:

```bash
docker build -t node-app:1.0 .
```

Run the container:

```bash
docker run -d \
  --name node-app \
  -p 3000:3000 \
  node-app:1.0
```

Test the application:

```bash
curl http://localhost:3000
```

Inspect logs:

```bash
docker logs node-app
```

# 🗁 Create a Multi-Stage Dockerfile

Multi-stage builds use multiple `FROM` instructions to separate build-time dependencies from the final runtime image.

This is useful for applications that need compilation, asset generation, or dependency preparation.

Example Node.js application:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:24-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


FROM node:24-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

The stages have different responsibilities:

| Stage | Responsibility |
|---|---|
| `builder` | Installs build dependencies and compiles the application. |
| `production` | Installs runtime dependencies and copies compiled output. |

Build the final stage:

```bash
docker build -t node-app:production .
```

Only the final stage is included in the resulting image by default. Intermediate build stages are not included as runtime filesystem content.

Benefits include:

* Smaller runtime images.
* Reduced build-tool exposure.
* Better separation of development and production dependencies.
* More controlled runtime environments.

The example assumes the project has a `build` script that generates `dist/server.js`.

# 🗁 Target a Specific Build Stage

A multi-stage Dockerfile allows a particular stage to be selected.

Example:

```dockerfile
FROM node:24-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci


FROM dependencies AS development

COPY . .

CMD ["npm", "run", "dev"]


FROM dependencies AS production

ENV NODE_ENV=production

RUN npm prune --omit=dev

COPY src ./src

USER node

CMD ["npm", "start"]
```

Build the development stage:

```bash
docker build \
  --target development \
  -t node-app:development .
```

Build the production stage:

```bash
docker build \
  --target production \
  -t node-app:production .
```

This pattern allows development and production images to share a common dependency stage while maintaining separate final configurations.

Ensure file ownership and permissions are correct when switching to a non-root user.

# 🗁 Build and Tag Docker Images

Build an image with a name and tag:

```bash
docker build -t my-app:1.0 .
```

Build with multiple tags:

```bash
docker build \
  -t my-app:1.0 \
  -t my-app:latest \
  .
```

List images:

```bash
docker images
```

Inspect image metadata:

```bash
docker image inspect my-app:1.0
```

Remove an image:

```bash
docker rmi my-app:1.0
```

Tags identify image versions, but tags such as `latest` are not guaranteed to represent the newest or safest release.

Use controlled versioning and immutable image digests when reproducibility is important.

# 🗁 Common Dockerfile Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Using an unpinned base image tag | Builds may use different image versions over time | Use an intentional versioned base image. |
| Copying everything before installing dependencies | Unnecessary cache invalidation | Copy dependency manifests first. |
| Omitting `.dockerignore` | Large build contexts and accidental file inclusion | Exclude unnecessary files. |
| Running as root | Increased impact of application vulnerabilities | Use a dedicated non-root user. |
| Storing secrets in `ENV` or `ARG` | Secrets may be exposed through build metadata or image configuration | Use secret mounts or runtime secret management. |
| Using shell form unnecessarily | Less predictable signal handling | Prefer exec form for application processes. |
| Assuming `EXPOSE` publishes a port | Application remains inaccessible through the host port | Publish ports with `docker run -p`. |
| Installing unnecessary packages | Larger images and increased attack surface | Install only required packages. |
| Using one large build stage | Build tools and temporary files may remain in the final image | Use multi-stage builds where appropriate. |
| Ignoring file ownership | Permission failures at runtime | Set ownership and permissions explicitly. |

# 🗁 Troubleshoot Dockerfile Builds

### 🖆 Build Fails Because a File Is Missing

Example error:

```text
COPY failed: file not found in build context
```

Possible causes:

* The source file does not exist.
* The path is incorrect.
* The file is outside the build context.
* `.dockerignore` excludes the file.

Inspect the project directory:

```bash
find . -maxdepth 3 -type f
```

Review `.dockerignore` and confirm the build context.

### 🖆 Dependency Installation Fails

For Node.js:

```bash
docker build --no-cache -t my-app .
```

Check that `package.json` and the appropriate lockfile exist.

For Python:

```bash
docker build --no-cache -t my-python-app .
```

Check that `requirements.txt` exists and contains valid dependency specifications.

### 🖆 Permission Denied

A container may not have permission to read or write application files.

Inspect the user:

```dockerfile
USER node
```

Set ownership when copying files:

```dockerfile
COPY --chown=node:node . .
```

For Linux images, inspect ownership and permissions using:

```bash
ls -la
```

### 🖆 Application Is Not Accessible

Check the application bind address:

```javascript
server.listen(3000, "0.0.0.0");
```

Publish the container port:

```bash
docker run -d -p 3000:3000 my-app
```

Verify that the container is running:

```bash
docker ps
```

Inspect logs:

```bash
docker logs my-app
```

### 🖆 Build Cache Is Not Being Reused

Check whether frequently changing files are copied before dependency installation.

Prefer:

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

Avoid copying the entire project before installing dependencies unless the build requires it.

# 🗁 Useful Dockerfile Commands

| Command | Description |
|---|---|
| `docker build -t my-app .` | Build an image. |
| `docker build --no-cache -t my-app .` | Build without using cached results. |
| `docker build --target development -t my-app:dev .` | Build a specific stage. |
| `docker images` | List local images. |
| `docker image inspect my-app` | Inspect image metadata. |
| `docker history my-app` | Display image layer history. |
| `docker run -d -p 3000:3000 my-app` | Start a container with port mapping. |
| `docker ps` | List running containers. |
| `docker logs my-app` | Display container logs. |
| `docker exec -it my-app sh` | Open a shell inside a container. |
| `docker stop my-app` | Stop a container. |
| `docker rm my-app` | Remove a container. |
| `docker rmi my-app` | Remove an image. |

# 🗁 Dockerfile Best Practices

* Use a supported and intentionally selected base image.
* Prefer smaller runtime images when compatible with application requirements.
* Keep the Dockerfile readable and logically organized.
* Use `.dockerignore` to exclude unnecessary files.
* Copy dependency manifests before application source code.
* Take advantage of Docker build caching.
* Use `npm ci` or equivalent reproducible dependency installation workflows.
* Use multi-stage builds when build-time dependencies are unnecessary at runtime.
* Run application processes as non-root users.
* Avoid storing secrets in Dockerfiles, image layers, `ARG`, or `ENV`.
* Use BuildKit secret mounts for build-time credentials.
* Prefer exec-form `CMD` and `ENTRYPOINT` for application processes.
* Configure meaningful health checks.
* Set appropriate resource limits when running containers.
* Review image contents, dependencies, and vulnerabilities.
* Tag images using a controlled versioning strategy.
* Rebuild and test images when base images or dependencies are updated.

# 🗁 Summary

A Dockerfile defines how a container image is built and how the resulting container behaves.

The essential instructions include:

* `FROM` for selecting a base image.
* `WORKDIR` for defining the working directory.
* `COPY` and `ADD` for adding files.
* `RUN` for executing build-time commands.
* `ENV` and `ARG` for configuration.
* `EXPOSE` for documenting application ports.
* `USER` for selecting the runtime user.
* `CMD` and `ENTRYPOINT` for defining startup behavior.

A production-quality Dockerfile should also consider build caching, multi-stage builds, secret handling, image size, dependency management, and runtime security.

Understanding these concepts provides the foundation for building efficient and maintainable Docker images for Node.js, Python, and other applications.

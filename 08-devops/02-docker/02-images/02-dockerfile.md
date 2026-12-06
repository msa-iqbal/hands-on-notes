# Dockerfile

A Dockerfile is a text file containing instructions used to build a Docker image.

It defines the application's base environment, dependencies, filesystem structure, configuration, and startup behavior.

Docker reads the Dockerfile and executes its instructions through the image-building system, commonly BuildKit.

Dockerfiles make application environments repeatable and help developers automate image creation.

# 🗁 What Is a Dockerfile?

A Dockerfile is a declarative sequence of build instructions.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

This Dockerfile:

1. Selects a Node.js base image.
2. Sets `/app` as the working directory.
3. Copies package manifest files.
4. Installs application dependencies.
5. Copies application source code.
6. Documents the application's listening port.
7. Defines the default startup command.

### 🖆 Dockerfile vs Docker Image

| Dockerfile | Docker Image |
|---|---|
| Text file containing build instructions | Built artifact |
| Defines how an image should be created | Contains filesystem and configuration |
| Used during image building | Used to create containers |
| Editable source definition | Immutable image reference |
| Usually stored with application source code | Stored locally or in a registry |

# 🗁 Dockerfile Naming Convention

The default filename is:

```text
Dockerfile
```

Example project structure:

```text
my-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── src/
│   └── server.js
└── public/
    └── index.html
```

Docker can also use a custom Dockerfile name:

```bash
docker build -f Dockerfile.dev -t my-app:dev .
```

Another example:

```bash
docker build -f docker/Dockerfile.production -t my-app:production .
```

# 🗁 Dockerfile Instructions

Dockerfiles provide several instructions for defining image construction.

The most commonly used instructions are:

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files from the build context |
| `ADD` | Copies files and supports additional source-handling features |
| `RUN` | Executes commands during image building |
| `CMD` | Defines the default container command |
| `ENTRYPOINT` | Defines the primary executable |
| `ENV` | Sets environment variables |
| `ARG` | Defines build-time variables |
| `EXPOSE` | Documents intended container listening ports |
| `USER` | Sets the default runtime user |
| `VOLUME` | Declares a mount point |
| `LABEL` | Adds image metadata |
| `SHELL` | Changes the shell used by shell-form instructions |
| `HEALTHCHECK` | Defines a container health-check command |
| `STOPSIGNAL` | Sets the signal used to stop the container |

# 🗁 FROM Instruction

`FROM` specifies the base image used to build the new image.

It is generally the first instruction in a Dockerfile, apart from parser directives and comments.

Syntax:

```dockerfile
FROM image
```

Example:

```dockerfile
FROM ubuntu:24.04
```

Use a Node.js base image:

```dockerfile
FROM node:22-alpine
```

Use a Python base image:

```dockerfile
FROM python:3.13-slim
```

Use an NGINX base image:

```dockerfile
FROM nginx:alpine
```

### 🖆 FROM with AS

The `AS` keyword assigns a name to a build stage.

```dockerfile
FROM node:22-alpine AS build
```

The stage can later be referenced by another stage:

```dockerfile
COPY --from=build /app/dist ./dist
```

This is commonly used in multi-stage builds.

# 🗁 WORKDIR Instruction

`WORKDIR` sets the working directory for subsequent instructions.

Syntax:

```dockerfile
WORKDIR /path
```

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app
```

Subsequent relative paths are resolved against the working directory.

```dockerfile
WORKDIR /app

COPY package.json .
COPY src ./src
```

The resulting paths are:

```text
/app/package.json
/app/src/
```

If the directory does not exist, Docker creates it.

### 🖆 Multiple WORKDIR Instructions

```dockerfile
WORKDIR /app

WORKDIR backend

WORKDIR src
```

The final working directory becomes:

```text
/app/backend/src
```

Prefer clear absolute paths in complex Dockerfiles.

# 🗁 COPY Instruction

`COPY` copies files and directories from the build context or an eligible build stage into the image.

Syntax:

```dockerfile
COPY source destination
```

Example:

```dockerfile
COPY package.json /app/package.json
```

Copy an entire directory:

```dockerfile
COPY src/ /app/src/
```

Copy multiple files:

```dockerfile
COPY package.json package-lock.json /app/
```

Copy files into the current working directory:

```dockerfile
WORKDIR /app

COPY . .
```

### 🖆 COPY with Ownership

The `--chown` option specifies ownership for copied files on supported Linux-based images.

```dockerfile
COPY --chown=node:node . /app
```

### 🖆 COPY from Another Build Stage

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html
```

The final stage receives the generated application files without copying the entire build environment.

# 🗁 ADD Instruction

`ADD` copies files into the image and provides additional source-handling features.

Syntax:

```dockerfile
ADD source destination
```

Example:

```dockerfile
ADD config.json /app/config.json
```

### 🖆 ADD Local Archives

For supported local archive formats, `ADD` can automatically extract archives into the destination.

```dockerfile
ADD application.tar.gz /app/
```

### 🖆 ADD Remote Sources

`ADD` also supports remote URL sources.

```dockerfile
ADD https://example.com/file.tar.gz /tmp/file.tar.gz
```

For predictable builds, explicit download and verification steps are often preferable.

### 🖆 COPY vs ADD

| Feature | COPY | ADD |
|---|---|---|
| Local files | Yes | Yes |
| Directory copying | Yes | Yes |
| Local archive extraction | No automatic extraction | Supported archive extraction |
| Remote URL sources | No | Yes |
| Git repositories | No direct Git URL cloning | Supports Git URL sources in supported BuildKit builds |
| Recommended for ordinary copying | Yes | Use when its additional features are required |

Prefer `COPY` for ordinary file and directory operations because its behavior is more explicit.

# 🗁 RUN Instruction

`RUN` executes commands during image building.

The command's filesystem changes become part of the resulting image.

Syntax:

```dockerfile
RUN command
```

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y curl
```

### 🖆 Shell Form

```dockerfile
RUN apt-get update && apt-get install -y curl
```

Shell form executes through the configured shell.

### 🖆 Exec Form

```dockerfile
RUN ["apt-get", "update"]
```

Exec form runs the specified executable directly without invoking a shell by default.

### 🖆 Combining RUN Instructions

A better package installation pattern is:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

This keeps package metadata cleanup in the same filesystem layer as package installation.

### 🖆 RUN vs CMD

| RUN | CMD |
|---|---|
| Executes during image building | Defines the default container startup command |
| Changes can become image layers | Does not execute during image building |
| Used to install dependencies | Used to start an application |
| Runs while building the image | Runs when a container starts |

# 🗁 CMD Instruction

`CMD` defines the default command or arguments for a container.

A Dockerfile should generally have one effective `CMD` instruction. If multiple are specified, the last one takes effect.

### 🖆 Exec Form

```dockerfile
CMD ["node", "server.js"]
```

Exec form is generally preferred for application startup because it runs the application directly rather than through a shell.

### 🖆 Shell Form

```dockerfile
CMD node server.js
```

Shell form runs through the configured shell.

### 🖆 CMD with ENTRYPOINT

`CMD` can provide default arguments to an `ENTRYPOINT`.

```dockerfile
ENTRYPOINT ["python"]

CMD ["app.py"]
```

The default command becomes:

```bash
python app.py
```

Arguments supplied to `docker run` replace the default `CMD` arguments.

### 🖆 Override CMD

Suppose the Dockerfile contains:

```dockerfile
CMD ["node", "server.js"]
```

Run the default command:

```bash
docker run my-app
```

Override the command:

```bash
docker run my-app node worker.js
```

The container runs the overridden command instead.

# 🗁 ENTRYPOINT Instruction

`ENTRYPOINT` configures the primary executable for a container.

It is useful when an image is designed to run a specific application or command-line tool.

### 🖆 Exec Form

```dockerfile
ENTRYPOINT ["node", "server.js"]
```

This defines the main application process.

### 🖆 Shell Form

```dockerfile
ENTRYPOINT node server.js
```

Shell form runs through a shell and can affect signal handling because the shell may become the process receiving signals.

Exec form is generally preferable for long-running applications.

### 🖆 ENTRYPOINT with CMD

Example:

```dockerfile
ENTRYPOINT ["python"]

CMD ["app.py"]
```

The resulting command is:

```bash
python app.py
```

Override the default argument:

```bash
docker run my-python-image worker.py
```

The resulting command is:

```bash
python worker.py
```

### 🖆 CMD vs ENTRYPOINT

| Feature | CMD | ENTRYPOINT |
|---|---|---|
| Purpose | Default command or arguments | Primary executable |
| Runtime arguments | Replaces default CMD | Passed as arguments to exec-form ENTRYPOINT |
| Common use | Default application startup | Fixed application executable |
| Can be combined | Yes | Yes |

# 🗁 ENV Instruction

`ENV` defines environment variables in the image.

Syntax:

```dockerfile
ENV KEY=value
```

Example:

```dockerfile
ENV NODE_ENV=production
```

Multiple environment variables:

```dockerfile
ENV NODE_ENV=production \
    PORT=3000 \
    APP_NAME=my-app
```

Applications can read these variables at runtime.

Example in Node.js:

```javascript
const port = process.env.PORT || 3000;

console.log(`Server running on port ${port}`);
```

### 🖆 Override ENV at Runtime

Dockerfile:

```dockerfile
ENV NODE_ENV=production
```

Override:

```bash
docker run -e NODE_ENV=development my-app
```

### 🖆 ENV vs ARG

| Feature | ENV | ARG |
|---|---|---|
| Availability | Build and container runtime | Build time |
| Defined with | `ENV` | `ARG` |
| Runtime persistence | Included in image configuration | Not automatically available at runtime |
| Override | `docker run -e` | `docker build --build-arg` |
| Suitable for secrets | No | No |

Environment variables are not an appropriate secret-storage mechanism for sensitive credentials.

# 🗁 ARG Instruction

`ARG` defines a build-time variable.

Syntax:

```dockerfile
ARG VARIABLE_NAME
```

Example:

```dockerfile
ARG NODE_VERSION=22

FROM node:${NODE_VERSION}-alpine
```

Build with a custom value:

```bash
docker build \
  --build-arg NODE_VERSION=20 \
  -t my-app:1.0 .
```

### 🖆 ARG after FROM

An `ARG` declared before the first `FROM` can be used in the `FROM` instruction.

However, that global argument is not automatically available inside the build stage.

Declare it again inside the stage when needed:

```dockerfile
ARG NODE_VERSION=22

FROM node:${NODE_VERSION}-alpine

ARG NODE_VERSION

RUN echo "Using Node.js version ${NODE_VERSION}"
```

### 🖆 ARG Scope

Each build stage has its own argument scope.

An argument declared in one stage is not automatically available in another stage.

Declare the required argument in each stage where it is needed.

# 🗁 EXPOSE Instruction

`EXPOSE` documents the network port on which an application inside the container is expected to listen.

Example:

```dockerfile
EXPOSE 3000
```

For multiple ports:

```dockerfile
EXPOSE 3000
EXPOSE 8080
```

### 🖆 EXPOSE Does Not Publish Ports

`EXPOSE` does not automatically publish a container port to the host.

Publish ports when creating the container:

```bash
docker run -d -p 8080:3000 my-app
```

Here:

* `8080` is the host port.
* `3000` is the container port.

### 🖆 EXPOSE with Protocol

```dockerfile
EXPOSE 3000/tcp
EXPOSE 53/udp
```

# 🗁 USER Instruction

`USER` sets the user and optionally the group used by subsequent build instructions and the container's runtime process.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

USER node

CMD ["node", "server.js"]
```

### 🖆 Create a Custom User

On Alpine Linux:

```dockerfile
RUN addgroup -S appgroup \
    && adduser -S appuser -G appgroup

USER appuser
```

On Debian-based images, user-management commands differ.

Example:

```dockerfile
RUN groupadd --system appgroup \
    && useradd --system --gid appgroup appuser

USER appuser
```

The selected user must have the permissions required to access application files and directories.

Running applications as non-root users is a useful security practice.

# 🗁 VOLUME Instruction

`VOLUME` declares a mount point intended for persistent or externally managed data.

Example:

```dockerfile
VOLUME /app/data
```

Docker can create an anonymous volume when a container is started without another mount configured for that location.

A named volume can also be mounted explicitly:

```bash
docker run -d \
  --name database \
  -v database-data:/var/lib/postgresql/data \
  postgres:17
```

### 🖆 VOLUME Limitations

`VOLUME` does not define a named volume or select a host directory.

For explicit storage management, configure volumes or bind mounts when creating containers.

# 🗁 LABEL Instruction

`LABEL` adds metadata to an image.

Example:

```dockerfile
LABEL maintainer="team@example.com"

LABEL version="1.0"

LABEL description="Node.js application image"
```

Multiple labels can be defined together:

```dockerfile
LABEL org.opencontainers.image.title="My Application" \
      org.opencontainers.image.version="1.0.0" \
      org.opencontainers.image.description="Production application"
```

Labels are useful for:

* Image identification.
* Version information.
* Build metadata.
* Automation.
* Image management.

# 🗁 SHELL Instruction

`SHELL` changes the default shell used by shell-form instructions.

Example:

```dockerfile
SHELL ["/bin/bash", "-c"]

RUN echo "Building application"
```

This is useful when a Dockerfile requires shell features that are unavailable in the default shell.

The specified shell must exist in the base image.

# 🗁 HEALTHCHECK Instruction

`HEALTHCHECK` defines a command Docker uses to assess container health.

Example:

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s \
            --timeout=5s \
            --start-period=10s \
            --retries=3 \
            CMD wget -q --spider http://127.0.0.1/ || exit 1
```

### 🖆 HEALTHCHECK Options

| Option | Purpose |
|---|---|
| `--interval` | Time between checks |
| `--timeout` | Maximum duration for a check |
| `--start-period` | Startup grace period |
| `--retries` | Consecutive failures required to report unhealthy |

A successful health check returns exit code `0`.

A failed health check returns exit code `1`.

Exit code `2` is reserved and should not be used.

### 🖆 Inspect Container Health

```bash
docker ps
```

Inspect detailed health information:

```bash
docker inspect --format '{{json .State.Health}}' container-name
```

A health check reports container health status. It does not automatically restart an unhealthy container.

# 🗁 STOPSIGNAL Instruction

`STOPSIGNAL` defines the signal sent to the container's main process when Docker requests that it stop.

Example:

```dockerfile
STOPSIGNAL SIGTERM
```

The default stop signal is generally `SIGTERM` for Linux containers unless configured otherwise.

Applications should handle termination signals gracefully so they can close connections and release resources.

# 🗁 Dockerfile Comments and Parser Directives

### 🖆 Comments

Comments begin with `#`.

Example:

```dockerfile
# Use Node.js as the base image
FROM node:22-alpine

# Set application directory
WORKDIR /app
```

### 🖆 Parser Directives

Parser directives configure how Docker interprets a Dockerfile.

Example:

```dockerfile
# syntax=docker/dockerfile:1
```

This selects a Dockerfile frontend version.

Another supported directive is:

```dockerfile
# escape=`
```

The escape directive changes the character used for escaping and line continuation. This is particularly useful for Windows Dockerfiles.

# 🗁 Dockerfile Build Context

The build context is the set of files made available to the builder during an image build.

Example:

```bash
docker build -t my-app:1.0 .
```

The final `.` identifies the current directory as the build context.

A Dockerfile can only access files included in its build context or files available through supported external build mechanisms.

### 🖆 Build with a Different Context

```bash
docker build -t my-app:1.0 ./application
```

### 🖆 Specify a Dockerfile

```bash
docker build \
  -f docker/Dockerfile \
  -t my-app:1.0 \
  .
```

The Dockerfile location and build-context location are separate concepts.

### 🖆 .dockerignore

A `.dockerignore` file excludes unnecessary files from the build context.

Example:

```text
node_modules
.git
.env
coverage
*.log
```

This helps:

* Reduce context transfer.
* Improve build performance.
* Avoid including unnecessary files.
* Reduce accidental exposure of sensitive files.

# 🗁 Complete Node.js Dockerfile Example

Consider a simple Node.js application.

### 🖆 Project Structure

```text
node-docker-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
└── server.js
```

### 🖆 package.json

```json
{
  "name": "node-docker-app",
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

### 🖆 server.js

```javascript
const express = require("express");

const app = express();

const port = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    message: "Hello from Docker!",
    environment: process.env.NODE_ENV || "development"
  });
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

### 🖆 Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm install --omit=dev

COPY server.js ./

EXPOSE 3000

USER node

CMD ["node", "server.js"]
```

For reproducible dependency installation, use a committed `package-lock.json` and replace `npm install --omit=dev` with:

```dockerfile
RUN npm ci --omit=dev
```

### 🖆 .dockerignore

```text
node_modules
.git
.env
*.log
coverage
```

### 🖆 Build the Image

```bash
docker build -t node-docker-app:1.0 .
```

### 🖆 Run the Container

```bash
docker run -d \
  --name node-app \
  -p 3000:3000 \
  node-docker-app:1.0
```

### 🖆 Test the Application

```bash
curl http://localhost:3000
```

Expected response:

```json
{
  "message": "Hello from Docker!",
  "environment": "production"
}
```

### 🖆 Inspect the Container

```bash
docker inspect node-app
```

### 🖆 View Application Logs

```bash
docker logs node-app
```

### 🖆 Remove the Container

```bash
docker rm -f node-app
```

# 🗁 Dockerfile Best Practices

### 🖆 Use Specific Base Image Versions

Prefer:

```dockerfile
FROM node:22-alpine
```

Avoid depending on a mutable `latest` tag in production builds.

### 🖆 Use a Suitable Base Image

Choose a base image based on:

* Runtime compatibility.
* Required system libraries.
* Security update availability.
* CPU architecture.
* Image maintenance.
* Operational debugging requirements.

### 🖆 Optimize Instruction Ordering

Copy dependency manifests before application source code.

Preferred:

```dockerfile
COPY package*.json ./

RUN npm ci

COPY . .
```

This allows Docker to reuse the dependency installation layer when only application source files change.

### 🖆 Use Multi-Stage Builds

Keep build tools and temporary dependencies out of the final runtime image whenever possible.

### 🖆 Run as a Non-Root User

Use `USER` to reduce unnecessary privileges.

### 🖆 Use .dockerignore

Exclude unnecessary files from the build context.

### 🖆 Avoid Secrets in Build Instructions

Do not pass sensitive credentials through ordinary `ARG` or `ENV` instructions.

Use BuildKit secret mounts when a build process needs temporary access to credentials.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:3.21

RUN --mount=type=secret,id=api_token \
    TOKEN="$(cat /run/secrets/api_token)" \
    && echo "Secret available during this build step"
```

Build with:

```bash
docker build \
  --secret id=api_token,src=./api_token.txt \
  -t secure-build:1.0 .
```

The example demonstrates secret access without placing the secret directly into an image layer. Avoid printing or otherwise exposing secret values in build output.

### 🖆 Prefer Exec Form

Use:

```dockerfile
CMD ["node", "server.js"]
```

This improves process and signal handling compared with shell-form startup commands.

### 🖆 Combine Related Package Operations

For Debian-based images:

```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

This prevents unnecessary package metadata from remaining in a separate image layer.

### 🖆 Add Health Checks Where Appropriate

Use `HEALTHCHECK` when the application provides a meaningful health endpoint or check command.

### 🖆 Use Labels

Add version, source, and ownership metadata where useful.

# 🗁 Common Dockerfile Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Using `latest` everywhere | Builds can change unexpectedly | Pin controlled versions or digests |
| Copying all files before dependency installation | Reduces cache reuse | Copy dependency manifests first |
| Forgetting `.dockerignore` | Unnecessary context files are included | Define excluded files |
| Running as root unnecessarily | Increases privilege exposure | Use a non-root user |
| Storing credentials in `ENV` | Secrets become part of image configuration | Use secret-management mechanisms |
| Using shell-form startup commands | Can complicate signal handling | Prefer exec form |
| Assuming `EXPOSE` publishes ports | Host port remains unpublished | Use `docker run -p` |
| Installing packages without cleanup | Leaves unnecessary data in image layers | Combine installation and cleanup |
| Copying build tools into production | Increases final image size | Use multi-stage builds |
| Using an incorrect build context | Required files cannot be found | Specify the correct context |

# 🗁 Dockerfile Troubleshooting

### 🖆 Inspect Build Output

```bash
docker build --progress=plain -t my-app:debug .
```

This displays detailed build output.

### 🖆 Disable Build Cache

```bash
docker build --no-cache -t my-app:debug .
```

This forces build instructions to execute again rather than reusing normal cached results.

### 🖆 Check Dockerfile Syntax

Dockerfile syntax support is available through Docker tooling and editor extensions.

BuildKit can also validate build definitions through supported build checks:

```bash
docker build --check .
```

### 🖆 Common Build Errors

| Error | Possible Cause |
|---|---|
| `COPY failed` | Incorrect source path or build context |
| `pull access denied` | Private image or incorrect repository reference |
| `no matching manifest` | Requested platform is unavailable |
| `command not found` | Required executable is missing |
| `permission denied` | Incorrect file ownership or user permissions |
| `npm ci` fails | Missing or inconsistent lock file |
| Application exits immediately | Incorrect startup command or application failure |

# 🗁 Key Takeaways

* Dockerfiles define instructions for building Docker images.
* `FROM` selects a base image.
* `WORKDIR` establishes the working directory.
* `COPY` and `ADD` place files into the image.
* `RUN` executes commands during image construction.
* `CMD` defines the default container command.
* `ENTRYPOINT` defines the primary executable.
* `ENV` defines environment variables.
* `ARG` defines build-time variables.
* `EXPOSE` documents intended container ports but does not publish them.
* `USER` controls the default execution identity.
* `VOLUME` declares a mount point.
* `LABEL` adds image metadata.
* `HEALTHCHECK` defines a container health check.
* `.dockerignore` controls which files enter the build context.
* Multi-stage builds help separate build-time and runtime dependencies.
* Exec-form startup commands improve signal handling.
* Secure Dockerfiles avoid embedding secrets and unnecessary privileges.

# 🗁 Practice Exercises

1. Create a Dockerfile using Ubuntu as its base image.
2. Build a Node.js image using `node:22-alpine`.
3. Explain the difference between `COPY` and `ADD`.
4. Explain the difference between `RUN` and `CMD`.
5. Create an image using both `ENTRYPOINT` and `CMD`.
6. Define environment variables using `ENV`.
7. Pass a build-time variable using `ARG`.
8. Configure a container to run as a non-root user.
9. Add an appropriate `HEALTHCHECK` instruction.
10. Explain why `EXPOSE` does not publish a host port.
11. Create a `.dockerignore` file for a Node.js project.
12. Optimize Dockerfile instruction ordering for cache reuse.
13. Build a multi-stage Dockerfile for a frontend application.
14. Configure a Dockerfile to use BuildKit secret mounts.
15. Investigate and fix a Docker build-context error.
16. Build and run a complete custom application image.

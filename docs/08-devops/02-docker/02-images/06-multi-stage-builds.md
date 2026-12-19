# Docker Multi-Stage Builds

Docker multi-stage builds allow developers to use multiple `FROM` instructions in a single Dockerfile to create separate build stages.

Each stage can have its own base image, dependencies, tools, and build instructions.

The final stage can selectively copy only the required artifacts from previous stages, leaving behind unnecessary build tools, source files, and intermediate dependencies.

Multi-stage builds are particularly useful for:

* Reducing final image size.
* Separating build-time and runtime dependencies.
* Improving container security.
* Creating production-ready images.
* Building applications with compiled languages.
* Simplifying complex build pipelines.

# 🗁 What Are Multi-Stage Builds?

A multi-stage build is a Docker build process that uses multiple stages to produce a final image.

Each stage begins with a `FROM` instruction.

Example:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html
```

This Dockerfile contains two stages:

1. `build`: Installs dependencies and builds the application.
2. `production`: Uses Nginx to serve the generated static files.

Only the application build output is copied into the final image.

The Node.js build environment does not need to be included in the production image.

# 🗁 Multi-Stage Build Architecture

```mermaid
flowchart TD
    A["Source Code"] --> B["Build Stage"]
    B --> C["Install Build Dependencies"]
    C --> D["Compile or Build Application"]
    D --> E["Build Artifacts"]
    E --> F["Production Stage"]
    F --> G["Copy Required Artifacts"]
    G --> H["Final Runtime Image"]
```

The build stage contains everything required to produce the application.

The final stage contains only what is necessary to run it.

# 🗁 Understanding Build Stages

Each `FROM` instruction starts a new build stage.

### 🖆 Creating a Named Stage

```dockerfile
FROM node:22-alpine AS build
```

The `AS` keyword assigns a name to the stage.

Here, `build` is the stage name.

A later stage can reference it:

```dockerfile
COPY --from=build /app/dist /usr/share/nginx/html
```

### 🖆 Unnamed Stages

Stage names are optional.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=0 /app/dist /usr/share/nginx/html
```

The first stage can be referenced by its index, `0`.

Named stages are generally preferable because they make Dockerfiles easier to read and maintain.

### 🖆 Multiple Build Stages

A Dockerfile can contain several stages.

Example:

```dockerfile
FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci

FROM dependencies AS build

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html
```

This example separates:

* Dependency installation.
* Application compilation.
* Production runtime.

Each stage has a distinct responsibility.

# 🗁 COPY --from

`COPY --from` copies files from another build stage, image, or supported named context.

Syntax:

```dockerfile
COPY --from=SOURCE_STAGE SOURCE_PATH DESTINATION_PATH
```

Example:

```dockerfile
COPY --from=build /app/dist /app/dist
```

This copies the build output from the `build` stage into the current stage.

### 🖆 Copy from a Specific Stage

```dockerfile
FROM alpine:3.21 AS build

WORKDIR /app

RUN echo "Hello Docker" > message.txt

FROM alpine:3.21 AS production

COPY --from=build /app/message.txt /app/message.txt
```

The final stage receives the generated file without inheriting the entire build stage.

### 🖆 Copy from an External Image

You can also copy files from an external image.

```dockerfile
FROM alpine:3.21

COPY --from=nginx:alpine /etc/nginx/nginx.conf /tmp/nginx.conf
```

This uses the external image as a source for copying files.

External image references should be pinned when reproducibility and supply-chain control are important.

# 🗁 Build a Node.js Application with Multi-Stage Builds

A Node.js application often requires development dependencies and build tools that are unnecessary at runtime.

Multi-stage builds allow these requirements to be separated.

### 🖆 Project Structure

```text
node-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── server.js
└── src/
    └── app.js
```

### 🖆 package.json

```json
{
  "name": "node-multistage-demo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node server.js",
    "build": "node src/app.js"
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

app.get("/", (req, res) => {
  res.json({
    message: "Node.js multi-stage Docker build",
    environment: process.env.NODE_ENV || "development"
  });
});

app.listen(3000, "0.0.0.0", () => {
  console.log("Server running on port 3000");
});
```

### 🖆 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

FROM dependencies AS build

COPY . .

RUN npm run build

FROM node:22-alpine AS production

ENV NODE_ENV=production

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY --from=build /app/server.js ./server.js

EXPOSE 3000

CMD ["node", "server.js"]
```

This example uses three stages:

| Stage | Responsibility |
|---|---|
| `dependencies` | Install application dependencies |
| `build` | Execute the application build |
| `production` | Install runtime dependencies and prepare the final image |

For this simple application, the build command is illustrative. In a real project, copy the actual compiled output and required runtime assets into the production stage.

# 🗁 Multi-Stage Builds for Frontend Applications

Frontend applications commonly use Node.js to install dependencies and generate static assets.

A web server such as Nginx can serve the resulting files without including Node.js in the final image.

### 🖆 Example Project Structure

```text
frontend/
├── Dockerfile
├── package.json
├── package-lock.json
├── index.html
├── src/
│   └── main.js
└── public/
```

### 🖆 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

The build stage generates static assets in `/app/dist`.

The production stage copies only those files into Nginx.

### 🖆 Build the Image

```bash
docker build -t frontend:1.0 .
```

### 🖆 Run the Container

```bash
docker run -d \
  --name frontend \
  -p 8080:80 \
  frontend:1.0
```

Open:

```text
http://localhost:8080
```

### 🖆 Benefits

* Node.js is not required in the final image.
* Development dependencies are excluded.
* The runtime image contains only the web server and static assets.
* Build and runtime environments are separated.

# 🗁 Multi-Stage Builds for Go Applications

Go applications are particularly suitable for multi-stage builds because they can often be compiled into standalone executables.

### 🖆 Project Structure

```text
go-app/
├── Dockerfile
├── go.mod
├── go.sum
└── main.go
```

### 🖆 main.go

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from a Go multi-stage Docker build")
    })

    http.ListenAndServe(":8080", nil)
}
```

### 🖆 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

FROM golang:1.24-alpine AS build

WORKDIR /src

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build \
    -o /out/app \
    .

FROM scratch AS production

COPY --from=build /out/app /app

EXPOSE 8080

ENTRYPOINT ["/app"]
```

The first stage contains the Go compiler and build dependencies.

The final stage uses `scratch`, an empty base image, and copies only the compiled executable.

This approach can produce a very small image.

However, applications that require certificates, timezone data, shared libraries, or other runtime files must include them explicitly or use a suitable runtime base image.

# 🗁 Multi-Stage Builds for Python Applications

Python applications can use separate stages for dependency preparation and runtime packaging.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.13-slim AS dependencies

WORKDIR /app

COPY requirements.txt ./

RUN pip install --no-cache-dir \
    --prefix=/install \
    -r requirements.txt

FROM python:3.13-slim AS production

WORKDIR /app

COPY --from=dependencies /install /usr/local

COPY . .

EXPOSE 8000

CMD ["python", "app.py"]
```

The dependency stage installs Python packages.

The production stage receives the installed packages and application source.

For packages containing native extensions, ensure that the build and runtime stages have compatible operating-system libraries and Python environments.

# 🗁 Selecting a Specific Build Target

Docker allows you to build a specific stage using `--target`.

Syntax:

```bash
docker build --target STAGE_NAME -t IMAGE_NAME .
```

Example Dockerfile:

```dockerfile
FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci

FROM dependencies AS development

COPY . .

CMD ["npm", "run", "dev"]

FROM dependencies AS build

COPY . .

RUN npm run build

FROM nginx:alpine AS production

COPY --from=build /app/dist /usr/share/nginx/html
```

### 🖆 Build the Development Stage

```bash
docker build \
  --target development \
  -t my-app:development \
  .
```

### 🖆 Build the Build Stage

```bash
docker build \
  --target build \
  -t my-app:build \
  .
```

### 🖆 Build the Production Stage

```bash
docker build \
  --target production \
  -t my-app:production \
  .
```

Target selection is useful for development workflows, testing, and CI/CD pipelines.

# 🗁 Multi-Stage Builds and Build Cache

Build stages can reuse cached operations when their instructions and relevant inputs remain unchanged.

Example:

```dockerfile
FROM node:22-alpine AS dependencies

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

FROM dependencies AS build

COPY . .

RUN npm run build
```

If only application source files change:

* Dependency installation can remain cached.
* The source-copy instruction may need to run again.
* The application build must be executed again.

This allows build stages to be optimized independently.

# 🗁 Multi-Stage Builds and Security

Multi-stage builds can reduce the number of tools and files included in production images.

For example, a build stage may contain:

* Compilers.
* Package managers.
* Development dependencies.
* Source files.
* Temporary build artifacts.

The final stage may contain only:

* Runtime dependencies.
* Compiled application artifacts.
* Required configuration.
* Runtime executables.

Reducing unnecessary components can reduce the image's attack surface.

However, multi-stage builds do not automatically guarantee image security.

Production images still require appropriate dependency management, user permissions, vulnerability scanning, and secret-handling practices.

### 🖆 Avoid Copying Secrets into the Final Image

Do not use ordinary build arguments or environment variables as a secure way to pass sensitive credentials.

For build-time secrets, use BuildKit secret mounts.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:3.21 AS build

RUN --mount=type=secret,id=api_token \
    TOKEN="$(cat /run/secrets/api_token)" && \
    ./build.sh
```

Build with:

```bash
docker build \
  --secret id=api_token,src=./api_token.txt \
  -t secure-build:1.0 \
  .
```

The secret is mounted temporarily for the relevant build instruction rather than being automatically stored as part of the image layer.

Ensure that build commands do not print secrets or copy them into generated artifacts.

# 🗁 Multi-Stage Builds and External Images

A stage can use an external image as a source of files.

Example:

```dockerfile
FROM alpine:3.21 AS tools

RUN apk add --no-cache curl

FROM alpine:3.21 AS production

COPY --from=tools /usr/bin/curl /usr/bin/curl

CMD ["curl", "--version"]
```

This copies the executable from the external build stage.

Be aware that copying a dynamically linked executable may not be sufficient. Its required shared libraries and runtime dependencies must also be available in the destination image.

# 🗁 Common Multi-Stage Build Problems

| Problem | Cause | Solution |
|---|---|---|
| Build output not found | Incorrect source path in `COPY --from` | Verify the output directory in the build stage |
| Stage not found | Incorrect stage name | Check the `AS` declaration |
| Runtime executable fails | Missing shared libraries or runtime dependencies | Include required runtime components |
| Final image remains large | Unnecessary files copied into the final stage | Copy only required artifacts |
| Application fails after deployment | Required runtime configuration or assets were omitted | Identify and include runtime requirements |
| Build stage cannot access source files | Incorrect build context | Verify context and `.dockerignore` |
| Production image contains development dependencies | Development artifacts copied into final stage | Separate dependency installation and runtime stages |
| Architecture mismatch | Build and target platforms differ | Configure compatible target platforms and build settings |

# 🗁 Inspecting Multi-Stage Builds

### 🖆 Build the Image

```bash
docker build -t multi-stage-demo:1.0 .
```

### 🖆 List Images

```bash
docker images
```

### 🖆 Inspect Image Configuration

```bash
docker image inspect multi-stage-demo:1.0
```

### 🖆 Inspect Image Size

```bash
docker image ls multi-stage-demo
```

### 🖆 Build a Specific Stage

```bash
docker build \
  --target build \
  -t multi-stage-demo:build \
  .
```

### 🖆 Display Detailed Build Output

```bash
docker build \
  --progress=plain \
  -t multi-stage-demo:1.0 \
  .
```

# 🗁 Multi-Stage Build Best Practices

* Use meaningful names for build stages.
* Separate build dependencies from runtime dependencies.
* Copy only required artifacts into the final stage.
* Use small, appropriate runtime base images.
* Keep dependency manifests separate from frequently changing source files.
* Use BuildKit features when they improve build efficiency.
* Avoid including credentials in image layers.
* Verify runtime libraries and certificates.
* Pin important base images when reproducibility is required.
* Use `--target` for development and testing stages.
* Scan final images for known vulnerabilities.
* Test the final image independently from the build stage.
* Use non-root runtime users where appropriate.
* Keep the final stage focused on running the application.

# 🗁 Key Takeaways

* Multi-stage builds use multiple `FROM` instructions in one Dockerfile.
* Each `FROM` starts a separate build stage.
* `AS` assigns a readable name to a stage.
* `COPY --from` transfers files from another stage or supported image source.
* `--target` selects a specific build stage.
* Multi-stage builds separate build-time requirements from runtime requirements.
* Frontend applications can be compiled in Node.js and served through Nginx.
* Go applications can often be compiled into standalone executables.
* Python and Node.js applications can separate dependency preparation from runtime packaging.
* Multi-stage builds can reduce final image size and attack surface.
* Runtime dependencies must still be included in the final image.

# 🗁 Practice Exercises

1. Explain the purpose of multi-stage Docker builds.
2. Create a Dockerfile containing two named stages.
3. Use `COPY --from` to transfer a generated file between stages.
4. Build a frontend application using Node.js and Nginx.
5. Build a Go application using a compiler stage and a `scratch` runtime stage.
6. Create separate development and production stages.
7. Build only the development stage using `--target`.
8. Compare the size of a single-stage and multi-stage image.
9. Inspect the final image and identify unnecessary files.
10. Use an external image as a source for `COPY --from`.
11. Explain why copying a dynamically linked executable may require additional libraries.
12. Use BuildKit secret mounts during a build.
13. Optimize a Node.js Dockerfile using separate dependency and production stages.
14. Explain how multi-stage builds improve security.
15. Design a production-ready multi-stage Dockerfile for a web application.

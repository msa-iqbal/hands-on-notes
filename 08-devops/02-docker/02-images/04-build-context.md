# Docker Build Context

The Docker build context is the set of files and directories made available to the Docker builder when building an image.

When you execute a command such as:

```bash
docker build -t my-app:1.0 .
```

The final `.` specifies the build context: the current directory.

Docker uses files from this context when processing instructions such as `COPY` and `ADD`.

Understanding build context is important for creating reliable Dockerfiles, improving build performance, avoiding unnecessary file transfers, and preventing sensitive files from entering image builds.

This chapter covers build-context fundamentals, context paths, Dockerfile locations, `.dockerignore`, named contexts, remote contexts, BuildKit behavior, and practical examples.

# 🗁 What Is a Build Context?

A build context is the collection of files that the builder can access during an image build.

Consider this project:

```text
my-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── server.js
├── src/
│   └── routes.js
└── public/
    └── index.html
```

Build the image:

```bash
docker build -t my-app:1.0 .
```

The current directory is the build context.

The Dockerfile can access files from this context:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Docker uses the build context to resolve the source paths in `COPY` and eligible `ADD` instructions.

### 🖆 Build Context Responsibilities

The build context provides:

* Application source code.
* Dependency manifests.
* Configuration files.
* Static assets.
* Local scripts.
* Other files required during image construction.

The builder uses the context as an input to the build process.

# 🗁 Build Context Architecture

The following diagram illustrates the relationship between the project directory, build context, Dockerfile, and resulting image.

```mermaid
flowchart TD
    A["Developer Project"] --> B["Docker Build Command"]
    B --> C["Build Context"]
    B --> D["Dockerfile"]
    C --> E["Docker Builder"]
    D --> E
    E --> F["Execute Build Instructions"]
    F --> G["Docker Image"]
```

The Dockerfile defines the build instructions, while the build context provides the files those instructions can use.

These are related but separate concepts.

# 🗁 Specifying the Build Context

The build context is specified as the final argument to `docker build`.

### 🖆 Current Directory Context

```bash
docker build -t my-app .
```

The current directory becomes the context.

### 🖆 Relative Directory Context

```bash
docker build -t my-app ./application
```

The `application` directory becomes the context.

Example:

```text
project/
├── docker/
│   └── Dockerfile
└── application/
    ├── package.json
    └── server.js
```

Build using the application directory:

```bash
docker build \
  -f docker/Dockerfile \
  -t my-app:1.0 \
  ./application
```

The Dockerfile is located in `docker/`, but the context is `application/`.

### 🖆 Absolute Directory Context

```bash
docker build -t my-app /home/user/projects/my-app
```

An absolute path can be used as the context.

### 🖆 Parent Directory Context

```bash
docker build -t my-app ..
```

The parent directory becomes the build context.

Be careful when using parent directories because they may contain unrelated files, dependencies, credentials, or large directories.

# 🗁 Dockerfile Location vs Build Context

The Dockerfile location and build-context location do not have to be the same.

Use `-f` to specify a Dockerfile path.

Syntax:

```bash
docker build -f PATH_TO_DOCKERFILE CONTEXT_PATH
```

Example:

```bash
docker build \
  -f docker/Dockerfile \
  -t backend-api:1.0 \
  ./backend
```

In this example:

| Item | Location |
|---|---|
| Dockerfile | `docker/Dockerfile` |
| Build context | `./backend` |
| Image name | `backend-api:1.0` |

The Dockerfile can access files within the specified build context, not arbitrary sibling directories on the host.

### 🖆 Example Project Structure

```text
project/
├── docker/
│   ├── Dockerfile
│   └── Dockerfile.dev
├── backend/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
└── frontend/
    ├── package.json
    └── src/
```

Build the backend:

```bash
docker build \
  -f docker/Dockerfile \
  -t backend:1.0 \
  ./backend
```

Build the frontend:

```bash
docker build \
  -f docker/Dockerfile.dev \
  -t frontend:dev \
  ./frontend
```

Each build has its own context.

# 🗁 Files Available Inside the Build Context

Files inside the context can be referenced by `COPY` and supported `ADD` instructions.

Example:

```dockerfile
FROM alpine:3.21

WORKDIR /app

COPY config.json .

COPY scripts/ ./scripts/

COPY public/index.html ./index.html
```

For this project:

```text
my-app/
├── Dockerfile
├── config.json
├── scripts/
│   └── start.sh
└── public/
    └── index.html
```

The resulting image contains:

```text
/app/
├── config.json
├── scripts/
│   └── start.sh
└── index.html
```

### 🖆 Relative Source Paths

`COPY` source paths are resolved relative to the build context.

Example:

```dockerfile
COPY src/ /app/src/
```

This expects:

```text
build-context/
└── src/
```

It does not refer to a directory relative to the Dockerfile's location unless the Dockerfile and context happen to make those paths equivalent.

### 🖆 Parent Directory References

Docker normalizes source paths used by `COPY` and `ADD`.

For example:

```dockerfile
COPY ../config.json /app/
```

This does not allow the Dockerfile to access an arbitrary file outside the build context.

Files outside the context are not made available simply by using `../`.

# 🗁 .dockerignore

`.dockerignore` is a file that excludes unnecessary files and directories from the build context.

It is usually placed at the root of the build-context directory.

Example:

```text
my-app/
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── node_modules/
├── .git/
├── .env
└── server.js
```

Example `.dockerignore`:

```text
node_modules
.git
.env
*.log
coverage
```

These patterns prevent matching files from being included in the build context.

### 🖆 Why .dockerignore Is Important

It helps:

* Reduce build-context size.
* Improve build performance.
* Avoid unnecessary file transfers.
* Prevent local dependencies from entering images.
* Reduce accidental exposure of sensitive files.
* Avoid copying development artifacts into production images.

### 🖆 Common .dockerignore Patterns

Ignore directories:

```text
node_modules
.git
coverage
dist
```

Ignore file extensions:

```text
*.log
*.tmp
*.bak
```

Ignore specific files:

```text
.env
.env.local
npm-debug.log
```

Ignore all files except selected files:

```text
*
!package.json
!package-lock.json
!server.js
!src/
!src/**
```

Use exclusion patterns carefully. A file excluded by a parent directory pattern may require explicitly including its parent directory before its child files can be included.

### 🖆 .dockerignore vs .gitignore

| Feature | `.dockerignore` | `.gitignore` |
|---|---|---|
| Purpose | Excludes files from Docker build context | Excludes files from Git tracking |
| Used by | Docker builder | Git |
| Controls image build inputs | Yes | No |
| Controls Git commits | No | Yes |
| File location | Build-context root | Git repository or applicable subdirectories |

A file ignored by Git is not automatically excluded from the Docker build context.

Maintain both files according to their separate responsibilities.

# 🗁 Dockerfile-Specific Ignore Files

BuildKit supports Dockerfile-specific ignore files.

These files allow different Dockerfiles to use different context-exclusion rules.

Example project:

```text
project/
├── Dockerfile
├── Dockerfile.dockerignore
├── Dockerfile.test
├── Dockerfile.test.dockerignore
├── package.json
├── package-lock.json
├── src/
└── tests/
```

When building with:

```bash
docker build -f Dockerfile.test -t my-app:test .
```

Docker can use:

```text
Dockerfile.test.dockerignore
```

The Dockerfile-specific ignore file takes precedence over the root `.dockerignore` for that build.

This is useful when production and test images require different sets of context files.

# 🗁 Build Context and Docker Build Performance

The amount of data in the build context can affect build performance.

Large contexts can increase file-processing and transfer overhead, particularly when using remote builders.

### 🖆 Example of an Inefficient Context

```text
project/
├── Dockerfile
├── node_modules/
├── .git/
├── coverage/
├── dist/
├── logs/
├── backups/
├── package.json
└── server.js
```

If these directories are not required for the build, including them creates unnecessary context data.

### 🖆 Optimized Context

Create `.dockerignore`:

```text
node_modules
.git
coverage
dist
logs
backups
.env
```

The builder receives only the files required by the build.

### 🖆 BuildKit and Context Transfer

BuildKit can optimize how build inputs are transferred and processed.

However, excluding unnecessary files remains important because it reduces the amount of data available to the build and helps keep builds predictable.

# 🗁 Build Context with BuildKit

BuildKit is Docker's modern image-building backend.

It supports advanced build features, including:

* Efficient context handling.
* Parallel build execution where possible.
* Build caching.
* Named contexts.
* Build secrets.
* SSH forwarding.
* Multi-stage builds.

### 🖆 Enable BuildKit

Modern Docker installations generally use BuildKit by default.

Build explicitly with BuildKit through the buildx command:

```bash
docker buildx build -t my-app:1.0 .
```

Inspect available builders:

```bash
docker buildx ls
```

Inspect the active builder:

```bash
docker buildx inspect
```

# 🗁 Named Build Contexts

BuildKit supports named contexts, allowing additional directories or sources to be supplied to a build.

This is useful when an application requires files from multiple project locations.

### 🖆 Example Project Structure

```text
project/
├── Dockerfile
├── backend/
│   └── server.js
└── shared/
    └── config.json
```

Suppose the build context is `backend/`, but the Dockerfile also needs files from `shared/`.

Build using a named context:

```bash
docker buildx build \
  --build-context shared=./shared \
  -t backend:1.0 \
  ./backend
```

### 🖆 Access a Named Context

Dockerfile:

```dockerfile
# syntax=docker/dockerfile:1

FROM alpine:3.21

WORKDIR /app

COPY server.js .

COPY --from=shared config.json ./config.json

CMD ["sh", "-c", "ls -la /app"]
```

The `shared` context is accessed through the `COPY --from` instruction.

Named contexts provide a controlled way to supply additional build inputs without making the entire parent directory the primary context.

# 🗁 Remote Build Contexts

Docker can build images using remote contexts.

A remote context allows the builder to retrieve source files from an external location.

Common remote context sources include:

* Git repositories.
* Remote tar archives.
* Supported HTTP sources.

### 🖆 Git Repository Context

Example:

```bash
docker build https://github.com/docker-library/hello-world.git
```

The builder retrieves the repository as the build context.

### 🖆 Git Branch Context

```bash
docker build \
  https://github.com/example/my-app.git#main
```

The repository reference identifies the branch to build.

For reproducible builds, pin a specific commit when using supported Git context syntax.

### 🖆 Remote Tarball Context

```bash
docker build https://example.com/my-app.tar.gz
```

The remote archive is used as the build context.

The builder must be able to access the remote source.

### 🖆 Remote Context Considerations

* Verify the source repository.
* Prefer immutable commit references.
* Avoid including credentials in repository URLs.
* Review downloaded files before production builds.
* Ensure remote sources are available to the builder.

# 🗁 Build from Standard Input

Docker supports providing build instructions or context through standard input.

This is useful for simple examples and automated workflows.

### 🖆 Dockerfile from Standard Input

```bash
docker build -t hello-image -f- . <<'EOF'
FROM alpine:3.21
CMD ["echo", "Hello from Docker"]
EOF
```

Here:

* `-f-` tells Docker to read the Dockerfile from standard input.
* `.` provides the local build context.

### 🖆 Build without a Local Filesystem Context

For a simple Dockerfile that does not need local files:

```bash
docker build -t hello-image - <<'EOF'
FROM alpine:3.21
CMD ["echo", "Hello from Docker"]
EOF
```

The Dockerfile is supplied through standard input, and the context is empty.

# 🗁 Build Context and COPY Instruction

The `COPY` instruction uses the build context as its source.

Example:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
```

Project structure:

```text
website/
├── Dockerfile
└── index.html
```

Build:

```bash
docker build -t website:1.0 .
```

The `index.html` file is available because it is inside the context.

### 🖆 COPY Cannot Access Arbitrary Host Files

Consider:

```text
project/
├── Dockerfile
└── app/
    └── server.js

secrets/
└── credentials.json
```

If the context is `project/`, this instruction cannot access the sibling `secrets/credentials.json` file:

```dockerfile
COPY ../secrets/credentials.json /app/
```

To supply files from another directory, use an appropriately structured context or a supported named context.

Avoid making a broad parent directory the context merely to access one file.

# 🗁 Build Context and ADD Instruction

`ADD` also uses the build context for local source files.

Example:

```dockerfile
FROM alpine:3.21

WORKDIR /app

ADD application.tar.gz /app/
```

The archive must be available in the build context.

For normal local file copying, prefer `COPY` because its behavior is more explicit.

Use `ADD` when its additional functionality, such as local archive extraction, is required.

# 🗁 Practical Example: Node.js Build Context

This exercise demonstrates how to organize a Node.js project and optimize its build context.

### 🖆 Step 1: Create the Project

```bash
mkdir docker-context-demo

cd docker-context-demo
```

### 🖆 Step 2: Create package.json

```json
{
  "name": "docker-context-demo",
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

Generate a lock file:

```bash
npm install
```

### 🖆 Step 3: Create server.js

```javascript
const express = require("express");

const app = express();

const port = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    message: "Docker build context example",
    status: "running"
  });
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

### 🖆 Step 4: Create a Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY server.js .

EXPOSE 3000

CMD ["node", "server.js"]
```

### 🖆 Step 5: Create .dockerignore

```text
node_modules
.git
.env
*.log
coverage
```

### 🖆 Step 6: Inspect the Project

```bash
find . -maxdepth 2 -type f
```

### 🖆 Step 7: Build the Image

```bash
docker build -t context-demo:1.0 .
```

### 🖆 Step 8: Run the Container

```bash
docker run -d \
  --name context-demo \
  -p 3000:3000 \
  context-demo:1.0
```

### 🖆 Step 9: Test the Application

```bash
curl http://localhost:3000
```

Expected response:

```json
{
  "message": "Docker build context example",
  "status": "running"
}
```

### 🖆 Step 10: Remove the Container

```bash
docker rm -f context-demo
```

# 🗁 Common Build Context Errors

| Error | Cause | Solution |
|---|---|---|
| `COPY failed: file not found` | Source file is outside the context or does not exist | Verify the context and source path |
| `no such file or directory` | Incorrect relative path | Check the project structure |
| Build context is very large | Unnecessary files are included | Add appropriate `.dockerignore` patterns |
| Sensitive files enter the build | Missing ignore rules | Exclude credentials and local environment files |
| Named context cannot be resolved | Incorrect context name or path | Check `--build-context` arguments |
| Remote build fails | Repository or archive is inaccessible | Verify source availability and permissions |
| Dockerfile cannot find sibling directory | Sibling directory is outside the context | Use a named context or restructure the build |

### 🖆 Troubleshooting Commands

Display the project structure:

```bash
find . -maxdepth 3 -type f
```

Inspect Docker build output:

```bash
docker build --progress=plain -t my-app:debug .
```

Build without using normal cache:

```bash
docker build --no-cache -t my-app:debug .
```

Check Docker version:

```bash
docker version
```

Check Buildx:

```bash
docker buildx version
```

# 🗁 Best Practices

* Keep build contexts as small as practical.
* Use `.dockerignore` to exclude unnecessary files.
* Do not assume `.gitignore` also controls Docker builds.
* Separate Dockerfile location from build-context location when appropriate.
* Avoid using a broad parent directory as a context.
* Keep credentials and environment files out of build contexts.
* Use named contexts when additional source directories are required.
* Prefer immutable Git references for reproducible remote builds.
* Organize application files to support efficient cache reuse.
* Review build output when troubleshooting context-related failures.
* Use BuildKit for modern build features.

# 🗁 Key Takeaways

* A Docker build context is the collection of files available to the builder.
* The final argument to `docker build` specifies the context.
* Dockerfile location and build-context location are separate.
* `COPY` and local `ADD` operations use context files.
* Files outside the context cannot be accessed through ordinary relative paths.
* `.dockerignore` excludes unnecessary files from the build context.
* `.dockerignore` and `.gitignore` serve different purposes.
* BuildKit supports Dockerfile-specific ignore files and named contexts.
* Remote Git repositories and supported archives can be used as build contexts.
* A smaller, well-organized context improves build efficiency and security.

# 🗁 Practice Exercises

1. Explain the purpose of a Docker build context.
2. Build an image using the current directory as its context.
3. Build an image using a separate application directory.
4. Specify a Dockerfile using the `-f` option.
5. Explain the difference between a Dockerfile path and a context path.
6. Create a `.dockerignore` file for a Node.js application.
7. Explain why `.gitignore` does not replace `.dockerignore`.
8. Demonstrate why `COPY ../file` cannot access an arbitrary file outside the context.
9. Create a Dockerfile-specific ignore file.
10. Build an image using a named context.
11. Build an image from a remote Git repository.
12. Supply a Dockerfile through standard input.
13. Identify unnecessary files in a large build context.
14. Compare build behavior with and without `.dockerignore`.
15. Explain how BuildKit improves build-context handling.
16. Design an efficient build-context structure for a project containing backend, frontend, and shared source directories.

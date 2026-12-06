# Set Up a Node.js Project with Docker

This guide explains how to create a Node.js application project and run it inside a Docker container. The goal is to establish a reproducible development environment without requiring Node.js or npm to be installed directly on the host machine.

Docker packages the application runtime, dependencies, and configuration into an isolated environment. This makes it easier to maintain consistent development workflows across different operating systems and machines.

By the end of this guide, you will have:

* A minimal Node.js application.
* A `package.json` file containing project metadata and scripts.
* A Dockerfile defining the application environment.
* A `.dockerignore` file excluding unnecessary files from the build context.
* A running application accessible from the host machine.
* A repeatable workflow for building and running the container.

# 🗁 Prerequisites

Install Docker Engine or Docker Desktop and verify that Docker is available:

```bash
docker --version
docker info
```

The Docker daemon must be running before building or starting containers.

Basic familiarity with Node.js, npm, the command line, and Docker concepts is recommended.

# 🗁 Create the Project Directory

Create a directory for the application:

```bash
mkdir node-docker-app
cd node-docker-app
```

The project will use the following structure:

```text
node-docker-app/
├── src/
│   └── server.js
├── .dockerignore
├── Dockerfile
└── package.json
```

# 🗁 Initialize the Node.js Project

Create a `package.json` file:

```bash
npm init -y
```

This command generates the initial project metadata.

Update `package.json`:

```json
{
  "name": "node-docker-app",
  "version": "1.0.0",
  "description": "A Node.js application running inside Docker",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js"
  },
  "keywords": [
    "nodejs",
    "docker"
  ],
  "author": "",
  "license": "MIT"
}
```

The `start` script runs the application in normal mode. The `dev` script uses Node.js watch mode to restart the process when watched files change.

# 🗁 Create the Application

Create the source directory:

```bash
mkdir src
```

Create `src/server.js`:

```javascript
const http = require("node:http");

const PORT = Number(process.env.PORT) || 3000;
const HOST = "0.0.0.0";

const server = http.createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/json"
  });

  res.end(
    JSON.stringify({
      message: "Hello from Node.js running in Docker!",
      status: "success"
    })
  );
});

server.listen(PORT, HOST, () => {
  console.log(`Server listening on http://${HOST}:${PORT}`);
});
```

The application uses Node.js's built-in HTTP module, so no external dependencies are required.

The server listens on `0.0.0.0` rather than `127.0.0.1`. This is important because a process listening only on the container's loopback interface cannot normally receive connections forwarded from the Docker host.

# 🗁 Create the Dockerfile

Create a file named `Dockerfile` in the project root:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY src ./src

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["npm", "start"]
```

### 🖆 Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects the base image containing Node.js. |
| `WORKDIR` | Sets the working directory inside the container. |
| `COPY` | Copies files from the build context into the image. |
| `RUN` | Executes a command while building the image. |
| `ENV` | Defines environment variables. |
| `EXPOSE` | Documents the port used by the application. |
| `CMD` | Defines the default container startup command. |

The Dockerfile copies package metadata before application source code. This improves build-cache reuse: changes to source files do not necessarily require reinstalling dependencies.

For a dependency-free example, `npm install --omit=dev` is harmless, although a real application should define its dependencies in `package.json` and commit its lockfile.

# 🗁 Create the .dockerignore File

Create `.dockerignore` in the project root:

```dockerignore
node_modules
npm-debug.log*
.git
.gitignore
.env
.env.*
coverage
dist
Dockerfile
.dockerignore
```

This prevents unnecessary or sensitive files from being included in the Docker build context.

Do not copy local `node_modules` into the image. Dependencies should be installed inside the container for the target runtime environment.

Environment files containing secrets should be supplied at runtime through an appropriate secret-management mechanism rather than copied into an image.

# 🗁 Build the Docker Image

Build the image from the project root:

```bash
docker build -t node-docker-app:1.0 .
```

Explanation:

* `docker build` starts an image build.
* `-t node-docker-app:1.0` assigns the image name and tag.
* `.` specifies the current directory as the build context.

List available images:

```bash
docker images
```

Inspect the image:

```bash
docker image inspect node-docker-app:1.0
```

# 🗁 Run the Container

Start the application:

```bash
docker run -d \
  --name node-docker-app \
  -p 3000:3000 \
  node-docker-app:1.0
```

The options mean:

| Option | Purpose |
|---|---|
| `-d` | Runs the container in the background. |
| `--name` | Assigns a readable container name. |
| `-p 3000:3000` | Maps host port 3000 to container port 3000. |

The application should now be accessible at:

```text
http://localhost:3000
```

Test it with curl:

```bash
curl http://localhost:3000
```

Expected response:

```json
{
  "message": "Hello from Node.js running in Docker!",
  "status": "success"
}
```

# 🗁 Understand the Docker Workflow

The complete workflow consists of creating the application, building an image, starting a container, and accessing the application through the published port.

```mermaid
flowchart TD
    A["Node.js Project"] --> B["Dockerfile"]
    A --> C[".dockerignore"]
    B --> D["docker build"]
    C --> D
    D --> E["Docker Image"]
    E --> F["docker run"]
    F --> G["Running Container"]
    G --> H["Published Host Port"]
    H --> I["Browser or HTTP Client"]
```

The relationship between the image, container, and application can be summarized as follows:

* **Image:** The packaged filesystem and runtime configuration used to create containers.
* **Container:** A running or stopped instance created from an image.
* **Application:** The Node.js process running inside the container.
* **Port mapping:** The connection between a host port and a container port.

# 🗁 Inspect Container Status and Logs

Check running containers:

```bash
docker ps
```

Check all containers, including stopped ones:

```bash
docker ps -a
```

View application logs:

```bash
docker logs node-docker-app
```

Follow logs continuously:

```bash
docker logs -f node-docker-app
```

Inspect container configuration:

```bash
docker inspect node-docker-app
```

Open a shell inside the running container:

```bash
docker exec -it node-docker-app sh
```

Inside the container, inspect the application directory:

```bash
pwd
ls -la
node --version
npm --version
```

Exit the container shell:

```bash
exit
```

# 🗁 Stop and Remove the Container

Stop the running container:

```bash
docker stop node-docker-app
```

Remove the stopped container:

```bash
docker rm node-docker-app
```

Remove the image when it is no longer required:

```bash
docker rmi node-docker-app:1.0
```

Stopping a container does not automatically remove it. Removing a container does not automatically remove its image.

# 🗁 Rebuild After Application Changes

When source code or configuration changes, rebuild the image:

```bash
docker build -t node-docker-app:1.0 .
```

If a container with the same name is already running, stop and remove it:

```bash
docker stop node-docker-app
docker rm node-docker-app
```

Start a new container from the rebuilt image:

```bash
docker run -d \
  --name node-docker-app \
  -p 3000:3000 \
  node-docker-app:1.0
```

Verify the updated application:

```bash
curl http://localhost:3000
```

# 🗁 Production Considerations

The example provides a simple foundation. Before using a Node.js container in production, consider the following improvements.

### 🖆 Use a Lockfile

Generate and commit `package-lock.json`:

```bash
npm install
```

For reproducible dependency installation, use `npm ci` in the Dockerfile when a valid lockfile is available:

```dockerfile
COPY package*.json ./

RUN npm ci --omit=dev
```

`npm ci` installs the exact dependency versions recorded in the lockfile and fails if the lockfile and `package.json` are inconsistent.

### 🖆 Run as a Non-Root User

The official Node.js image provides a `node` user. Use it to avoid running the application as root:

```dockerfile
FROM node:24-alpine

WORKDIR /app

COPY --chown=node:node package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node src ./src

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

USER node

CMD ["npm", "start"]
```

This version assumes `package-lock.json` exists.

### 🖆 Use a Supported Node.js Version

Select a Node.js image version that is supported and compatible with the application. Pinning a specific major version avoids unexpected runtime changes caused by switching to a different major release.

For stricter reproducibility, pin an image digest as well as the tag and update it through a controlled dependency-update process.

### 🖆 Configure Health Checks

For applications that expose a health endpoint, a Docker health check can monitor application responsiveness.

For example, if the application implements `/health` and the image includes a suitable HTTP client, a health check can be configured:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "require('node:http').get('http://127.0.0.1:3000/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"
```

A health check requires the application to implement the endpoint being tested. It is not a replacement for application-level monitoring.

### 🖆 Manage Configuration and Secrets

Pass configuration through environment variables:

```bash
docker run -d \
  --name node-docker-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  -e PORT=3000 \
  node-docker-app:1.0
```

Avoid embedding credentials, API keys, database passwords, or other secrets in Dockerfiles or image layers.

Use Docker secrets or an appropriate external secrets manager for sensitive configuration.

### 🖆 Set Resource Limits

Containers can be constrained to reduce the risk of excessive resource consumption:

```bash
docker run -d \
  --name node-docker-app \
  --memory=512m \
  --cpus=1.0 \
  -p 3000:3000 \
  node-docker-app:1.0
```

Choose limits based on measured application requirements rather than arbitrary production assumptions.

# 🗁 Common Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Cannot connect to the application | Application listens only on `127.0.0.1` | Listen on `0.0.0.0`. |
| Port is already allocated | Another process uses the host port | Use another host port, such as `-p 3001:3000`. |
| Container exits immediately | Application startup error | Inspect logs with `docker logs`. |
| Dependencies are missing | Dependencies were not installed in the image | Verify `package.json`, lockfile, and installation steps. |
| Changes are not visible | Container uses an older image | Rebuild the image and recreate the container. |
| Build context is unnecessarily large | Unneeded files are included | Update `.dockerignore`. |
| Permission errors occur | Files are owned by another user | Use appropriate ownership and permissions. |
| Container name is already in use | An existing container has that name | Stop and remove it, or choose another name. |

# 🗁 Useful Docker Commands

| Command | Description |
|---|---|
| `docker build -t node-docker-app:1.0 .` | Build an image. |
| `docker images` | List local images. |
| `docker run -d -p 3000:3000 node-docker-app:1.0` | Start a container. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker logs node-docker-app` | Display container logs. |
| `docker exec -it node-docker-app sh` | Open a container shell. |
| `docker stop node-docker-app` | Stop a container. |
| `docker rm node-docker-app` | Remove a container. |
| `docker rmi node-docker-app:1.0` | Remove an image. |

# 🗁 Best Practices

* Keep the Dockerfile in the project root unless the build design requires another location.
* Use `.dockerignore` to reduce build context size and avoid copying sensitive or unnecessary files.
* Commit the npm lockfile and use `npm ci` for reproducible builds.
* Prefer supported, versioned base images.
* Run application processes as a non-root user.
* Keep secrets outside the image and source repository.
* Publish only the ports required by the application.
* Configure resource limits and appropriate health checks.
* Use structured logs and external monitoring for production workloads.
* Rebuild and recreate containers after changing application code or image configuration.

# 🗁 Summary

A Node.js application can run inside Docker without installing Node.js directly on the host. The essential workflow is:

1. Create the Node.js project.
2. Implement the application.
3. Define the runtime environment in a Dockerfile.
4. Exclude unnecessary files with `.dockerignore`.
5. Build the Docker image.
6. Start a container with port mapping.
7. Verify the application and inspect logs.
8. Rebuild and recreate the container when the application changes.

This foundation prepares the project for more advanced Docker workflows, including dependency management, persistent storage, networking, Docker Compose, and production deployment.

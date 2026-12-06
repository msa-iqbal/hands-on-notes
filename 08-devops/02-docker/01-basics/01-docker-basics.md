# Docker Basics

Docker is a containerization platform that allows developers to package applications and their dependencies into portable, isolated environments called containers.

Docker simplifies application development, testing, deployment, and infrastructure management by providing consistent execution environments.

Instead of installing application dependencies directly on every server, developers can define an environment once and distribute it as a Docker image.

This chapter introduces Docker fundamentals, containerization concepts, core terminology, and essential Docker operations.

# 🗁 What Is Docker?

Docker is a platform for building, shipping, and running containerized applications.

A Docker image packages:

* Application source code.
* Runtime environment.
* Required libraries.
* System dependencies.
* Application configuration.
* Startup instructions.

A Docker container is created from an image and provides an isolated environment in which the application executes.

Example:

A Node.js application may require:

```text
Node.js Runtime
Express Framework
Application Source Code
NPM Dependencies
Environment Configuration
Startup Command
```

Docker packages these components into an image that can be used to create containers.

# 🗁 What Is Containerization?

Containerization is an operating-system-level virtualization technique that allows applications to execute in isolated environments called containers.

Containers share the host operating system kernel while maintaining isolation between processes, filesystems, networks, and other resources.

Each container can have its own:

* Process namespace.
* Filesystem view.
* Network interfaces.
* Environment variables.
* Resource limits.
* Application dependencies.

Containerization makes applications easier to package, distribute, and deploy.

# 🗁 How Docker Works

Docker follows a client-server architecture.

The Docker client sends requests to the Docker daemon through an API.

The daemon performs operations such as:

* Pulling images.
* Building images.
* Creating containers.
* Starting containers.
* Stopping containers.
* Managing networks.
* Managing volumes.

### 🖆 Docker Workflow

```mermaid
flowchart TD
    A["Developer"] --> B["Docker CLI"]
    B --> C["Docker Daemon"]
    C --> D["Pull Image from Registry"]
    D --> E["Create Container"]
    E --> F["Start Application"]
    F --> G["Running Container"]
```

For example:

```bash
docker run nginx
```

Docker performs several operations:

1. Checks whether the NGINX image is available locally.
2. Downloads the image if necessary.
3. Creates a container.
4. Configures the container.
5. Starts the container.
6. Runs the NGINX process.

# 🗁 Important Docker Terminology

Understanding Docker terminology is essential before working with containers.

### 🖆 Image

A Docker image is an immutable template containing everything required to create a container.

Example:

```text
nginx:latest
postgres:17
redis:7
node:22-alpine
```

### 🖆 Container

A container is an isolated instance created from an image.

Example:

```bash
docker run nginx
```

This command creates and starts a container from the NGINX image.

### 🖆 Dockerfile

A Dockerfile is a text file containing instructions for building a Docker image.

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

### 🖆 Docker Registry

A Docker registry stores and distributes Docker images.

Examples:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Google Artifact Registry.

### 🖆 Docker Volume

A Docker volume provides persistent storage for container data.

Volumes allow data to remain available independently of a container's lifecycle.

### 🖆 Docker Network

A Docker network allows containers to communicate with one another and, when configured, external networks.

### 🖆 Docker Compose

Docker Compose is a tool for defining and managing multi-container applications through a YAML configuration file.

# 🗁 Docker Images and Containers

Images and containers are related but represent different things.

| Docker Image | Docker Container |
|---|---|
| Template for creating containers | Instance created from an image |
| Immutable by design | Has a writable container layer |
| Can be stored in registries | Runs on a container runtime |
| Can create multiple containers | Represents one container instance |
| Built from image layers | Combines image layers with a writable layer |

One image can be used to create multiple independent containers.

```mermaid
flowchart TD
    A["Docker Image"] --> B["Container 1"]
    A --> C["Container 2"]
    A --> D["Container 3"]
```

Example:

```bash
docker run -d --name web-1 nginx
docker run -d --name web-2 nginx
docker run -d --name web-3 nginx
```

All three containers use the same NGINX image.

# 🗁 Docker Architecture Fundamentals

Docker consists of several important components.

### 🖆 Docker Client

The Docker client is the command-line interface used to communicate with Docker.

Example:

```bash
docker ps
docker images
docker run nginx
```

### 🖆 Docker Daemon

The Docker daemon manages Docker resources and handles client requests.

Its executable is commonly called:

```text
dockerd
```

### 🖆 Docker Engine API

The Docker Engine API provides an interface through which clients and other applications communicate with the Docker daemon.

### 🖆 Container Runtime

The container runtime is responsible for creating and managing container execution environments.

Docker Engine commonly uses containerd and runc as part of its runtime architecture.

### 🖆 Docker Registry

A registry provides image storage and distribution.

The Docker client can download images from registries using:

```bash
docker pull nginx
```

It can also upload images:

```bash
docker push username/my-image:1.0
```

# 🗁 Docker vs Virtual Machines

Docker containers and virtual machines both provide isolation, but their architectures differ.

### 🖆 Virtual Machine Architecture

A virtual machine runs a guest operating system on virtualized hardware.

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Host Operating System"]
    B --> C["Hypervisor"]
    C --> D["Virtual Machine 1"]
    C --> E["Virtual Machine 2"]
    D --> F["Guest Operating System"]
    E --> G["Guest Operating System"]
    F --> H["Application"]
    G --> I["Application"]
```

### 🖆 Container Architecture

Containers share the host kernel and use operating-system-level isolation.

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Host Operating System"]
    B --> C["Container Runtime"]
    C --> D["Container 1"]
    C --> E["Container 2"]
    C --> F["Container 3"]
    D --> G["Application"]
    E --> H["Application"]
    F --> I["Application"]
```

### 🖆 Comparison

| Feature | Docker Containers | Virtual Machines |
|---|---|---|
| Virtualization | OS-level | Hardware-level |
| Kernel | Shared host kernel | Separate guest kernel |
| Startup | Usually fast | Usually slower |
| Resource Usage | Generally lower | Generally higher |
| Isolation | Process and resource isolation | Separate guest OS boundary |
| Portability | High across compatible environments | High across compatible hypervisors |
| Operating System | Compatible with host kernel | Guest OS can differ from host OS |

Containers are not a complete replacement for virtual machines. Both technologies are frequently used together.

# 🗁 Docker and Linux Kernel Features

Linux provides several kernel capabilities that enable containerization.

### 🖆 Namespaces

Namespaces isolate system resources between processes.

Important Linux namespaces include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process identifiers. |
| NET | Isolates network interfaces and routing tables. |
| MNT | Isolates mount points and filesystem views. |
| UTS | Isolates hostname and domain name information. |
| IPC | Isolates inter-process communication resources. |
| USER | Isolates user and group identifiers. |
| CGROUP | Isolates the view of control groups. |

Namespaces provide the isolation boundaries used by containers.

### 🖆 Control Groups

Control groups, commonly called cgroups, manage and account for resource consumption.

They can control resources such as:

* CPU.
* Memory.
* Block I/O.
* Process counts.

Example:

```bash
docker run -d \
  --name limited-container \
  --memory=512m \
  --cpus=1 \
  nginx
```

This container is configured with a memory limit of 512 MB and a CPU limit of one CPU.

### 🖆 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permission units.

Docker uses capability restrictions to limit what processes inside containers can do.

For example:

```bash
docker run --cap-drop=ALL nginx
```

This drops all Linux capabilities from the container. Applications that require specific capabilities may need selected permissions added back.

### 🖆 Union Filesystems

Union filesystems allow multiple filesystem layers to be presented as a unified filesystem.

Docker image layers are commonly implemented using storage drivers and snapshot mechanisms.

These technologies allow image layers to be shared efficiently.

# 🗁 Docker Platform Components

Docker includes several tools and supporting technologies.

| Component | Description |
|---|---|
| Docker Engine | Builds and runs containers. |
| Docker CLI | Command-line interface for Docker. |
| Docker Desktop | Desktop application for local Docker development. |
| Docker Hub | Public image registry and repository platform. |
| Docker Compose | Manages multi-container applications. |
| BuildKit | Modern image-building backend. |
| containerd | Manages container lifecycle operations. |
| runc | Low-level container runtime. |

# 🗁 Common Docker Commands

The following commands introduce basic Docker operations.

### 🖆 Check Docker Version

```bash
docker version
```

Displays client and server version information.

### 🖆 Display Docker Information

```bash
docker info
```

Displays information about the Docker Engine and its environment.

### 🖆 Download an Image

```bash
docker pull nginx
```

Downloads the NGINX image from the configured registry.

### 🖆 List Images

```bash
docker images
```

Displays locally available images.

### 🖆 Run a Container

```bash
docker run nginx
```

Creates and starts an NGINX container.

### 🖆 List Running Containers

```bash
docker ps
```

Displays currently running containers.

### 🖆 List All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

### 🖆 Stop a Container

```bash
docker stop container-name
```

Gracefully stops a running container.

### 🖆 Remove a Container

```bash
docker rm container-name
```

Removes a stopped container.

# 🗁 Docker Container Lifecycle

A container passes through different lifecycle states.

Common states include:

* Created.
* Running.
* Paused.
* Restarting.
* Exited.
* Removing.
* Dead.

### 🖆 Lifecycle Diagram

```mermaid
flowchart TD
    A["Image"] --> B["Create Container"]
    B --> C["Created"]
    C --> D["Start"]
    D --> E["Running"]
    E --> F["Pause"]
    F --> G["Paused"]
    G --> H["Unpause"]
    H --> E
    E --> I["Stop"]
    I --> J["Exited"]
    J --> K["Remove"]
    K --> L["Removed"]
```

A container can be restarted after it has exited, provided it has not been removed.

# 🗁 Practical Example: Run NGINX

Run an NGINX container:

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Command breakdown:

| Option | Meaning |
|---|---|
| `docker run` | Creates and starts a container. |
| `-d` | Runs the container in detached mode. |
| `--name my-nginx` | Assigns a container name. |
| `-p 8080:80` | Maps host port 8080 to container port 80. |
| `nginx` | Specifies the image. |

Open the following address in a browser:

```text
http://localhost:8080
```

You should see the default NGINX welcome page.

Check the container:

```bash
docker ps
```

View container logs:

```bash
docker logs my-nginx
```

Stop the container:

```bash
docker stop my-nginx
```

Remove the container:

```bash
docker rm my-nginx
```

# 🗁 Docker Development Workflow

A typical Docker development workflow consists of:

1. Write application code.
2. Create a Dockerfile.
3. Build a Docker image.
4. Run a container.
5. Test the application.
6. Update the image when the application changes.
7. Push the image to a registry.
8. Deploy the image to the target environment.

```mermaid
flowchart TD
    A["Application Source Code"] --> B["Dockerfile"]
    B --> C["Build Image"]
    C --> D["Run Container"]
    D --> E["Test Application"]
    E --> F["Push to Registry"]
    F --> G["Deploy to Environment"]
```

# 🗁 Best Practices

* Use official and trusted base images.
* Use explicit image versions instead of relying on `latest`.
* Keep Dockerfiles readable and maintainable.
* Avoid unnecessary packages and dependencies.
* Use `.dockerignore` to exclude unnecessary build-context files.
* Run containers as non-root users when practical.
* Use volumes for persistent application data.
* Use environment variables for runtime configuration.
* Apply CPU and memory limits where appropriate.
* Scan images for known vulnerabilities.
* Remove unused resources periodically.
* Never include secrets in Dockerfiles or image layers.

# 🗁 Common Beginner Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Confusing images with containers | They represent different Docker objects. | Understand the image-to-container relationship. |
| Running every container as root | Increases security exposure. | Use non-root users where possible. |
| Storing persistent data in container layers | Data can disappear when the container is removed. | Use Docker volumes or bind mounts. |
| Using `latest` everywhere | Makes deployments less predictable. | Use explicit image versions or digests. |
| Ignoring container logs | Makes troubleshooting difficult. | Inspect logs using `docker logs`. |
| Exposing unnecessary ports | Increases the attack surface. | Publish only required ports. |
| Putting secrets in images | Secrets may remain in image layers. | Use dedicated secret-management mechanisms. |

# 🗁 Key Takeaways

* Docker provides tools for containerizing applications.
* Containerization packages applications and their dependencies.
* Images are templates, while containers are image instances.
* Docker follows a client-server architecture.
* Linux namespaces provide isolation.
* Control groups manage resource consumption.
* Docker uses container runtimes such as containerd and runc.
* Containers and virtual machines provide different isolation models.
* Docker integrates with modern development and deployment workflows.

# 🗁 Practice Exercises

1. Explain containerization in your own words.
2. Describe the difference between a Docker image and a container.
3. Explain Docker client-server architecture.
4. Compare containers with virtual machines.
5. Describe the purpose of Linux namespaces.
6. Explain how cgroups manage container resources.
7. Install Docker and run the NGINX image.
8. Create three containers from the same image.
9. Inspect a running container using Docker CLI commands.
10. Run NGINX with a published host port and access it through a browser.
11. Stop and remove the containers you created.
12. Explain why persistent data should be stored outside the container's writable layer.

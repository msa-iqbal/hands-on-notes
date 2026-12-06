# Docker

Docker is a containerization platform that enables developers and system administrators to package applications and their dependencies into portable, isolated containers.

This section contains practical, step-by-step Docker recipes for setting up development environments, building container images, managing persistent data, connecting containers, publishing images, and maintaining Docker environments.

Each recipe focuses on a specific task and provides commands, configuration examples, and practical implementation guidance.

# 🗁 Objectives

By completing these recipes, you will be able to:

* Set up Docker-based Node.js and Python projects.
* Create and optimize Dockerfiles.
* Configure multi-container applications using Docker Compose.
* Persist application data using Docker volumes.
* Establish communication between containers.
* Build and publish Docker images to container registries.
* Run development environments using containers.
* Clean up unused Docker resources safely.
* Apply practical Docker development and maintenance workflows.

# 🗁 Prerequisites

Before starting these recipes, ensure that you have:

* A working Windows, Linux, or macOS environment.
* Docker Engine or Docker Desktop installed.
* Docker CLI available in your terminal.
* Basic knowledge of command-line operations.
* Familiarity with application development and project structures.
* Basic understanding of containers, images, ports, and volumes.

Verify your Docker installation:

```bash
docker --version
docker compose version
```

Check whether Docker is running:

```bash
docker info
```

Run a test container:

```bash
docker run --rm hello-world
```

# 🗁 Table of Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Setup Node.js Project|Containerize a Node.js application, create the required Docker configuration, install dependencies, expose ports, and run the application in a container|
|02|Setup Python Project|Containerize a Python application, configure the Docker environment, install dependencies, expose ports, and run the application in a container|
|03|Create Dockerfile|Create and configure Dockerfiles, select base images, copy application files, install dependencies, configure environments, expose ports, and define startup commands|
|04|Setup Docker Compose|Create a Compose configuration, define services, networks, volumes, environment variables, dependencies, and manage multi-container applications|
|05|Persist Container Data|Create and use volumes and bind mounts, persist application data, manage storage, and verify data remains available across container lifecycle changes|
|06|Connect Containers|Create Docker networks, connect multiple containers, configure service discovery, expose ports, and enable communication between services|
|07|Build and Push Image|Build Docker images, apply tags, inspect images, authenticate with a container registry, and push images for distribution|
|08|Run Development Environment|Create a containerized development environment, mount source code, enable live development workflows, manage dependencies, and configure development services|
|09|Clean Docker Environment|Identify unused Docker resources, remove stopped containers, unused images, volumes, and networks, and safely reclaim disk space|

# 🗁 Recommended Learning Order

Follow the recipes sequentially to build practical Docker knowledge.

```mermaid
flowchart TD
    A["Setup Node.js Project"] --> B["Setup Python Project"]
    B --> C["Create Dockerfile"]
    C --> D["Setup Docker Compose"]
    D --> E["Persist Container Data"]
    E --> F["Connect Containers"]
    F --> G["Build and Push Image"]
    G --> H["Run Development Environment"]
    H --> I["Clean Docker Environment"]
```

# 🗁 Common Docker Commands

The following commands are useful throughout this section.

**Check Docker information**

```bash
docker version
docker info
```

**List containers**

```bash
docker ps
docker ps -a
```

**List images**

```bash
docker images
```

**Run a container**

```bash
docker run -d --name my-container nginx
```

**View container logs**

```bash
docker logs my-container
```

**Execute a command inside a running container**

```bash
docker exec -it my-container sh
```

**Stop and remove a container**

```bash
docker stop my-container
docker rm my-container
```

**Build an image**

```bash
docker build -t my-app:latest .
```

**Remove an image**

```bash
docker rmi my-app:latest
```

**List Docker volumes**

```bash
docker volume ls
```

**List Docker networks**

```bash
docker network ls
```

# 🗁 Docker Workflow Overview

A typical Docker application workflow involves developing the application, defining its environment, building an image, running containers, and maintaining the resulting resources.

```mermaid
flowchart TD
    A["Application Source Code"] --> B["Create Dockerfile"]
    B --> C["Build Docker Image"]
    C --> D["Run Docker Container"]
    D --> E["Test Application"]
    E --> F{"Application Ready?"}
    F -->|No| G["Modify Application or Configuration"]
    G --> B
    F -->|Yes| H["Configure Compose or Deployment"]
    H --> I["Publish Image"]
    I --> J["Maintain Containers and Resources"]
```

# 🗁 Best Practices

* Use official and trusted base images.
* Prefer small and maintained base images where appropriate.
* Keep Dockerfiles organized and readable.
* Use `.dockerignore` to exclude unnecessary build-context files.
* Avoid storing secrets inside Docker images.
* Use environment variables for configurable application settings.
* Use named volumes for persistent application data when appropriate.
* Configure health checks for services that require health monitoring.
* Apply resource limits where necessary.
* Use specific image tags instead of relying exclusively on `latest`.
* Remove unused containers, images, networks, and build cache periodically.
* Keep Docker Engine and related components updated.
* Follow the principle of least privilege when configuring containers.

# 🗁 Important Notes

* Containers are isolated processes, not complete virtual machines.
* Container filesystems are generally ephemeral unless data is stored using persistent storage mechanisms.
* Removing a container does not necessarily remove its associated volumes.
* Docker Compose manages applications composed of multiple services.
* Container-to-container communication should use appropriate Docker networks and service names.
* Image builds depend on the Docker build context and Dockerfile instructions.
* Commands and configuration options may differ slightly between Docker Engine versions and operating systems.

# 🗁 Expected Outcome

After completing this section, you should be able to create containerized application environments, build reusable Docker images, configure multi-container applications, manage persistent storage, publish images, and maintain Docker resources effectively.

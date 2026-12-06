# Docker CLI

Docker CLI (Command-Line Interface) is the primary command-line tool used to interact with Docker Engine.

It allows developers and system administrators to build images, create containers, manage networks, configure volumes, inspect resources, and troubleshoot containerized applications.

The Docker CLI communicates with the Docker daemon through the Docker Engine API.

This chapter covers Docker CLI architecture, command syntax, essential commands, container management, image management, networking, volumes, logging, and practical workflows.

# 🗁 What Is Docker CLI?

Docker CLI is a command-line client that provides access to Docker functionality.

The main executable is:

```bash
docker
```

Examples:

```bash
docker version
docker info
docker ps
docker images
docker run nginx
```

The CLI sends requests to the Docker daemon, which performs the requested operations.

# 🗁 Docker CLI Architecture

Docker CLI follows a client-server communication model.

```mermaid
flowchart TD
    A["Administrator / Developer"] --> B["Docker CLI"]
    B --> C["Docker Engine API"]
    C --> D["Docker Daemon"]
    D --> E["Images"]
    D --> F["Containers"]
    D --> G["Networks"]
    D --> H["Volumes"]
    D <--> I["Docker Registry"]
```

### 🖆 Docker CLI

The CLI accepts commands and arguments from the user.

### 🖆 Docker Engine API

The API provides communication between the CLI and Docker daemon.

### 🖆 Docker Daemon

The daemon processes requests and manages Docker resources.

# 🗁 Docker Command Syntax

The general Docker command structure is:

```bash
docker [OPTIONS] COMMAND [ARGUMENTS]
```

A more detailed command structure is:

```bash
docker [GLOBAL OPTIONS] COMMAND [SUBCOMMAND] [OPTIONS] [ARGUMENTS]
```

Example:

```bash
docker container run -d --name web nginx
```

Explanation:

| Part | Description |
|---|---|
| `docker` | Docker CLI executable |
| `container` | Resource management command group |
| `run` | Creates and starts a container |
| `-d` | Runs in detached mode |
| `--name web` | Assigns a container name |
| `nginx` | Specifies the image |

Docker also supports shorter command forms:

```bash
docker run -d --name web nginx
```

# 🗁 Getting Help

Docker provides built-in help for commands and subcommands.

### 🖆 Display General Help

```bash
docker --help
```

### 🖆 Display Command Help

```bash
docker run --help
```

### 🖆 Display Container Command Help

```bash
docker container --help
```

### 🖆 Display Image Command Help

```bash
docker image --help
```

### 🖆 Display Compose Help

```bash
docker compose --help
```

Help output includes available options, arguments, and usage examples.

# 🗁 Docker Version and System Information

### 🖆 Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### 🖆 Display Client and Server Versions

```bash
docker version
```

Displays information about both Docker client and server components.

### 🖆 Display Docker System Information

```bash
docker info
```

Provides details such as:

* Docker Engine version.
* Operating system.
* Architecture.
* Storage driver.
* Container count.
* Image count.
* Runtime information.
* Available resources.
* Docker root directory.

### 🖆 Check Docker Daemon Availability

```bash
docker info
```

If the CLI cannot communicate with the daemon, Docker reports a connection error.

# 🗁 Docker Image Commands

Docker image commands manage local images.

### 🖆 List Images

```bash
docker images
```

Alternative:

```bash
docker image ls
```

### 🖆 Pull an Image

```bash
docker pull nginx
```

Pull a specific version:

```bash
docker pull nginx:1.27
```

### 🖆 Inspect an Image

```bash
docker image inspect nginx
```

### 🖆 View Image History

```bash
docker history nginx
```

### 🖆 Tag an Image

```bash
docker tag nginx:latest my-nginx:1.0
```

### 🖆 Remove an Image

```bash
docker rmi nginx
```

Alternative:

```bash
docker image rm nginx
```

### 🖆 Remove Unused Images

```bash
docker image prune
```

Remove all unused images, not only dangling images:

```bash
docker image prune -a
```

Review the proposed cleanup before confirming.

# 🗁 Docker Container Commands

Container commands manage container creation, execution, inspection, and removal.

### 🖆 Run a Container

```bash
docker run nginx
```

### 🖆 Run in Detached Mode

```bash
docker run -d nginx
```

The `-d` option runs the container in the background.

### 🖆 Assign a Container Name

```bash
docker run -d --name web-server nginx
```

### 🖆 Publish a Port

```bash
docker run -d -p 8080:80 nginx
```

This maps host port `8080` to container port `80`.

### 🖆 List Running Containers

```bash
docker ps
```

### 🖆 List All Containers

```bash
docker ps -a
```

### 🖆 Display Container IDs

```bash
docker ps -q
```

### 🖆 Display Container Details

```bash
docker inspect web-server
```

### 🖆 Display Container Logs

```bash
docker logs web-server
```

Follow logs continuously:

```bash
docker logs -f web-server
```

Display the last 100 lines:

```bash
docker logs --tail 100 web-server
```

Display timestamps:

```bash
docker logs -t web-server
```

### 🖆 Stop a Container

```bash
docker stop web-server
```

### 🖆 Start a Stopped Container

```bash
docker start web-server
```

### 🖆 Restart a Container

```bash
docker restart web-server
```

### 🖆 Pause a Container

```bash
docker pause web-server
```

### 🖆 Unpause a Container

```bash
docker unpause web-server
```

### 🖆 Remove a Container

```bash
docker rm web-server
```

Force removal:

```bash
docker rm -f web-server
```

Force removal stops a running container before removing it.

# 🗁 Docker Container Execution Commands

Docker allows commands to be executed inside running containers.

### 🖆 Execute a Command

```bash
docker exec web-server ls
```

### 🖆 Open an Interactive Shell

```bash
docker exec -it web-server sh
```

If Bash is installed:

```bash
docker exec -it web-server bash
```

Options:

| Option | Meaning |
|---|---|
| `-i` | Keeps standard input open. |
| `-t` | Allocates a pseudo-terminal. |
| `-it` | Combines interactive input and terminal allocation. |

### 🖆 Execute a Command as a Specific User

```bash
docker exec -u root -it web-server sh
```

### 🖆 Execute a Command with Environment Variables

```bash
docker exec -e APP_MODE=debug web-server printenv APP_MODE
```

### 🖆 Execute a Command in a Specific Working Directory

```bash
docker exec -w /tmp web-server pwd
```

`docker exec` works with running containers. For stopped containers, start them first.

# 🗁 Docker Resource Management Commands

Docker provides commands for inspecting resource usage.

### 🖆 Display Container Resource Usage

```bash
docker stats
```

Display a specific container:

```bash
docker stats web-server
```

Display a one-time report:

```bash
docker stats --no-stream
```

### 🖆 Display Container Processes

```bash
docker top web-server
```

### 🖆 Display Container Port Mappings

```bash
docker port web-server
```

### 🖆 Display Container Changes

```bash
docker diff web-server
```

This displays filesystem changes made relative to the container's original image.

# 🗁 Docker Network Commands

Docker network commands manage container networking.

### 🖆 List Networks

```bash
docker network ls
```

### 🖆 Inspect a Network

```bash
docker network inspect bridge
```

### 🖆 Create a Network

```bash
docker network create app-network
```

### 🖆 Connect a Container

```bash
docker network connect app-network web-server
```

### 🖆 Disconnect a Container

```bash
docker network disconnect app-network web-server
```

### 🖆 Remove a Network

```bash
docker network rm app-network
```

### 🖆 Remove Unused Networks

```bash
docker network prune
```

# 🗁 Docker Volume Commands

Volumes provide persistent storage for containers.

### 🖆 List Volumes

```bash
docker volume ls
```

### 🖆 Create a Volume

```bash
docker volume create app-data
```

### 🖆 Inspect a Volume

```bash
docker volume inspect app-data
```

### 🖆 Remove a Volume

```bash
docker volume rm app-data
```

### 🖆 Remove Unused Volumes

```bash
docker volume prune
```

Volume cleanup can permanently delete data. Verify that a volume is no longer needed before removing it.

# 🗁 Docker Build Commands

Docker CLI supports building images from Dockerfiles.

### 🖆 Build an Image

```bash
docker build -t my-app:1.0 .
```

Explanation:

| Option | Meaning |
|---|---|
| `build` | Builds an image. |
| `-t` | Assigns an image name and tag. |
| `my-app:1.0` | Image name and version. |
| `.` | Current directory as the build context. |

### 🖆 Build Without Cache

```bash
docker build --no-cache -t my-app:1.0 .
```

### 🖆 Build with a Specific Dockerfile

```bash
docker build -f Dockerfile.prod -t my-app:production .
```

### 🖆 Build with Build Arguments

```bash
docker build \
  --build-arg NODE_ENV=production \
  -t my-app:1.0 .
```

### 🖆 Build with Docker Buildx

```bash
docker buildx build -t my-app:1.0 .
```

Build and load the resulting image into the local image store:

```bash
docker buildx build --load -t my-app:1.0 .
```

# 🗁 Docker Registry Commands

Registry commands manage image distribution.

### 🖆 Log In to a Registry

```bash
docker login
```

Log in to Docker Hub or another supported registry.

### 🖆 Log Out

```bash
docker logout
```

### 🖆 Tag an Image for a Registry

```bash
docker tag my-app:1.0 username/my-app:1.0
```

### 🖆 Push an Image

```bash
docker push username/my-app:1.0
```

### 🖆 Pull an Image

```bash
docker pull username/my-app:1.0
```

# 🗁 Docker System Commands

System commands help inspect and clean Docker resources.

### 🖆 Display Docker Disk Usage

```bash
docker system df
```

### 🖆 Display Detailed Disk Usage

```bash
docker system df -v
```

### 🖆 Remove Unused Resources

```bash
docker system prune
```

### 🖆 Remove More Unused Resources

```bash
docker system prune -a
```

### 🖆 Remove Unused Resources Including Volumes

```bash
docker system prune -a --volumes
```

This can remove unused images, stopped containers, unused networks, build cache, and eligible unused volumes.

Always review cleanup operations carefully, especially on production systems.

# 🗁 Docker Command Reference

| Command | Purpose |
|---|---|
| `docker version` | Display Docker versions. |
| `docker info` | Display Docker Engine information. |
| `docker ps` | List running containers. |
| `docker ps -a` | List all containers. |
| `docker images` | List local images. |
| `docker pull` | Download an image. |
| `docker push` | Upload an image. |
| `docker run` | Create and start a container. |
| `docker start` | Start an existing container. |
| `docker stop` | Stop a running container. |
| `docker restart` | Restart a container. |
| `docker pause` | Pause container processes. |
| `docker unpause` | Resume paused processes. |
| `docker exec` | Execute commands in a running container. |
| `docker logs` | Display container logs. |
| `docker inspect` | Display detailed resource information. |
| `docker stats` | Display resource usage. |
| `docker build` | Build an image. |
| `docker rmi` | Remove an image. |
| `docker rm` | Remove a container. |
| `docker network ls` | List networks. |
| `docker volume ls` | List volumes. |
| `docker system df` | Display Docker disk usage. |
| `docker system prune` | Remove unused Docker resources. |

# 🗁 Useful Command Combinations

### 🖆 Run a Web Server

```bash
docker run -d \
  --name nginx-server \
  -p 8080:80 \
  nginx
```

### 🖆 Inspect and Follow Logs

```bash
docker inspect nginx-server

docker logs -f nginx-server
```

### 🖆 Access a Running Container

```bash
docker exec -it nginx-server sh
```

### 🖆 Monitor Resource Usage

```bash
docker stats nginx-server
```

### 🖆 Stop and Remove a Container

```bash
docker stop nginx-server

docker rm nginx-server
```

# 🗁 Docker CLI Best Practices

* Use explicit container names.
* Prefer readable and consistent command structures.
* Use explicit image versions or digests.
* Inspect resources before deleting them.
* Avoid unnecessary force-removal commands.
* Use `docker logs` when investigating application problems.
* Use `docker inspect` to understand container configuration.
* Use `docker stats` to monitor resource consumption.
* Avoid exposing unnecessary ports.
* Use volumes for persistent data.
* Avoid putting secrets directly in command-line arguments.
* Be careful with `docker system prune`, especially on shared or production hosts.
* Use Docker Compose for applications with multiple interconnected containers.

# 🗁 Common Docker CLI Errors

| Error | Possible Cause | Solution |
|---|---|---|
| Cannot connect to Docker daemon | Daemon is unavailable. | Start Docker and inspect its status. |
| No such container | Incorrect container name or ID. | Check `docker ps -a`. |
| No such image | Image is not available locally. | Pull the required image. |
| Port already allocated | Another process is using the host port. | Select another host port or stop the conflicting service. |
| Container name already in use | A container already has that name. | Rename or remove the existing container. |
| Permission denied | Insufficient daemon access. | Check user permissions and Docker socket access. |
| Container exits immediately | Main process finishes or fails. | Inspect container logs and exit code. |

# 🗁 Practical Exercise: Manage an NGINX Container

Complete the following exercise using Docker CLI.

### 🖆 Step 1: Pull the Image

```bash
docker pull nginx
```

### 🖆 Step 2: Run the Container

```bash
docker run -d \
  --name practice-nginx \
  -p 8080:80 \
  nginx
```

### 🖆 Step 3: Verify the Container

```bash
docker ps
```

### 🖆 Step 4: Check Application Logs

```bash
docker logs practice-nginx
```

### 🖆 Step 5: Inspect the Container

```bash
docker inspect practice-nginx
```

### 🖆 Step 6: Check Resource Usage

```bash
docker stats --no-stream practice-nginx
```

### 🖆 Step 7: Access the Container

```bash
docker exec -it practice-nginx sh
```

Inside the container, execute:

```sh
nginx -v
```

Exit the shell:

```sh
exit
```

### 🖆 Step 8: Stop the Container

```bash
docker stop practice-nginx
```

### 🖆 Step 9: Remove the Container

```bash
docker rm practice-nginx
```

### 🖆 Step 10: Verify Cleanup

```bash
docker ps -a
```

# 🗁 Key Takeaways

* Docker CLI is the primary command-line interface for Docker.
* Docker CLI communicates with Docker Engine through its API.
* Commands follow a structured syntax with commands, subcommands, options, and arguments.
* Docker provides commands for managing images, containers, networks, and volumes.
* `docker run` creates and starts containers.
* `docker exec` executes commands inside running containers.
* `docker logs` helps troubleshoot application behavior.
* `docker inspect` provides detailed resource information.
* `docker stats` displays container resource consumption.
* Docker system commands help monitor and manage storage.
* Careful resource inspection is essential before destructive cleanup operations.

# 🗁 Practice Exercises

1. Display Docker client and server versions.
2. Display Docker Engine information.
3. Pull the `nginx` image.
4. List all local Docker images.
5. Run an NGINX container in detached mode.
6. Publish host port `8080` to container port `80`.
7. List running and stopped containers.
8. Inspect a container using `docker inspect`.
9. View container logs and follow them continuously.
10. Open an interactive shell inside a running container.
11. Display container CPU and memory usage.
12. Create a Docker network.
13. Create a Docker volume.
14. Build an image using a Dockerfile.
15. Tag an image and push it to a registry.
16. Inspect Docker disk usage.
17. Explain the differences between `docker stop`, `docker kill`, and `docker rm`.
18. Explain the differences between `docker run` and `docker start`.
19. Identify the risks of using `docker system prune -a --volumes`.
20. Complete the NGINX container-management exercise independently.

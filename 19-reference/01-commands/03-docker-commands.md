# Docker Commands Reference

Docker is a containerization platform used to build, package, distribute, and run applications in isolated environments called containers.

This reference covers frequently used Docker commands for managing images, containers, volumes, networks, Dockerfiles, Compose applications, registries, and system resources.

# 🗁 Docker Command Structure

Most Docker commands follow this structure:

```bash
docker [OPTIONS] COMMAND [SUBCOMMAND] [ARGUMENTS]
```

Examples:

```bash
docker version
docker ps
docker images
docker run -d -p 8080:80 nginx
docker compose up -d
```

# 🗁 Docker Installation and Version

### 🖆 Check Docker Version

```bash
docker --version
```

### 🖆 Display Detailed Version Information

```bash
docker version
```

### 🖆 Display Docker System Information

```bash
docker info
```

### 🖆 Check Docker Daemon Availability

```bash
docker info
```

### 🖆 Check Docker Compose Version

```bash
docker compose version
```

### 🖆 Check Buildx Version

```bash
docker buildx version
```

### 🖆 Check Docker Context

```bash
docker context show
```

# 🗁 Docker Daemon and Service Management

These commands apply primarily to Linux systems using systemd.

### 🖆 Start Docker Service

```bash
sudo systemctl start docker
```

### 🖆 Stop Docker Service

```bash
sudo systemctl stop docker
```

### 🖆 Restart Docker Service

```bash
sudo systemctl restart docker
```

### 🖆 Enable Docker at Boot

```bash
sudo systemctl enable docker
```

### 🖆 Disable Docker at Boot

```bash
sudo systemctl disable docker
```

### 🖆 Check Docker Service Status

```bash
sudo systemctl status docker
```

### 🖆 View Docker Service Logs

```bash
sudo journalctl -u docker
```

### 🖆 Follow Docker Service Logs

```bash
sudo journalctl -u docker -f
```

### 🖆 Show Recent Docker Service Logs

```bash
sudo journalctl -u docker -n 100
```

# 🗁 Container Management

### 🖆 List Running Containers

```bash
docker ps
```

### 🖆 List All Containers

```bash
docker ps -a
```

### 🖆 List Only Container IDs

```bash
docker ps -q
```

### 🖆 List Running Container IDs

```bash
docker ps -q --filter status=running
```

### 🖆 Show the Latest Created Container

```bash
docker ps -l
```

### 🖆 Display Container Information

```bash
docker inspect <container>
```

### 🖆 Display Container Names

```bash
docker ps --format "{{.Names}}"
```

### 🖆 Display Selected Container Fields

```bash
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### 🖆 Create a Container Without Starting It

```bash
docker create --name web-server nginx
```

### 🖆 Create and Start a Container

```bash
docker run nginx
```

### 🖆 Run a Container in Detached Mode

```bash
docker run -d nginx
```

### 🖆 Run a Container with a Name

```bash
docker run -d --name web-server nginx
```

### 🖆 Run a Container in Interactive Mode

```bash
docker run -it ubuntu bash
```

### 🖆 Run a Container in the Background with a Terminal

```bash
docker run -dit ubuntu
```

### 🖆 Run a Container with Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

The host port is `8080`, and the container port is `80`.

### 🖆 Bind a Container Port to a Specific Host Address

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
```

### 🖆 Run a Container with Multiple Port Mappings

```bash
docker run -d \
  -p 8080:80 \
  -p 8443:443 \
  nginx
```

### 🖆 Run a Container with a Restart Policy

```bash
docker run -d --restart unless-stopped nginx
```

Common restart policies:

| Policy | Description |
|---|---|
| `no` | Do not automatically restart |
| `always` | Always restart when stopped |
| `on-failure` | Restart when the container exits with an error |
| `unless-stopped` | Restart unless explicitly stopped |

### 🖆 Run a Container with an Environment Variable

```bash
docker run -d \
  --name app \
  -e NODE_ENV=production \
  node:22
```

### 🖆 Run a Container with Multiple Environment Variables

```bash
docker run -d \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e LOG_LEVEL=info \
  node:22
```

### 🖆 Load Environment Variables from a File

```bash
docker run --env-file .env node:22
```

### 🖆 Set a Container Hostname

```bash
docker run -d --hostname app-server nginx
```

### 🖆 Assign a Container a Specific IP Address

```bash
docker run -d \
  --network app-network \
  --ip 172.20.0.10 \
  nginx
```

The selected address must belong to the configured network subnet and must not conflict with another endpoint.

### 🖆 Set Container Resource Limits

```bash
docker run -d \
  --memory 512m \
  --cpus 1.5 \
  nginx
```

### 🖆 Set a Container Memory Reservation

```bash
docker run -d \
  --memory 1g \
  --memory-reservation 512m \
  nginx
```

### 🖆 Set a Container Process Limit

```bash
docker run -d \
  --pids-limit 200 \
  nginx
```

# 🗁 Starting, Stopping, and Restarting Containers

### 🖆 Start a Container

```bash
docker start <container>
```

### 🖆 Stop a Container Gracefully

```bash
docker stop <container>
```

### 🖆 Stop a Container with a Timeout

```bash
docker stop --time 30 <container>
```

### 🖆 Restart a Container

```bash
docker restart <container>
```

### 🖆 Pause a Container

```bash
docker pause <container>
```

### 🖆 Resume a Paused Container

```bash
docker unpause <container>
```

### 🖆 Kill a Container Immediately

```bash
docker kill <container>
```

### 🖆 Kill a Container with a Specific Signal

```bash
docker kill --signal SIGTERM <container>
```

### 🖆 Wait for a Container to Exit

```bash
docker wait <container>
```

### 🖆 Remove a Stopped Container

```bash
docker rm <container>
```

### 🖆 Force Remove a Running Container

```bash
docker rm -f <container>
```

### 🖆 Remove Multiple Containers

```bash
docker rm container1 container2 container3
```

### 🖆 Remove All Stopped Containers

```bash
docker container prune
```

### 🖆 Remove All Containers

```bash
docker rm -f $(docker ps -aq)
```

# 🗁 Executing Commands Inside Containers

### 🖆 Open an Interactive Shell

```bash
docker exec -it <container> bash
```

### 🖆 Open a Shell When Bash Is Unavailable

```bash
docker exec -it <container> sh
```

### 🖆 Execute a Command

```bash
docker exec <container> ls -la
```

### 🖆 Execute a Command as Root

```bash
docker exec -u root <container> whoami
```

### 🖆 Execute a Command as a Specific User

```bash
docker exec -u 1000:1000 <container> whoami
```

### 🖆 Execute a Command in a Specific Working Directory

```bash
docker exec -w /app <container> pwd
```

### 🖆 Execute a Command with Environment Variables

```bash
docker exec -e DEBUG=true <container> env
```

### 🖆 Run a Command in Detached Mode

```bash
docker exec -d <container> touch /tmp/marker
```

# 🗁 Container Logs and Monitoring

### 🖆 Display Container Logs

```bash
docker logs <container>
```

### 🖆 Follow Container Logs

```bash
docker logs -f <container>
```

### 🖆 Show the Last 100 Lines

```bash
docker logs --tail 100 <container>
```

### 🖆 Show Logs with Timestamps

```bash
docker logs -t <container>
```

### 🖆 Show Logs Since a Time

```bash
docker logs --since 1h <container>
```

### 🖆 Show Logs Until a Time

```bash
docker logs --until 2026-12-06T12:00:00 <container>
```

### 🖆 Show Logs with Tail and Follow

```bash
docker logs --tail 50 -f <container>
```

### 🖆 Display Container Resource Usage

```bash
docker stats
```

### 🖆 Monitor a Specific Container

```bash
docker stats <container>
```

### 🖆 Display a Single Resource Snapshot

```bash
docker stats --no-stream
```

### 🖆 Display Container Processes

```bash
docker top <container>
```

### 🖆 Display Container Filesystem Changes

```bash
docker diff <container>
```

# 🗁 Container Inspection and Metadata

### 🖆 Inspect a Container

```bash
docker inspect <container>
```

### 🖆 Display Container IP Address

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>
```

### 🖆 Display Container State

```bash
docker inspect -f '{{.State.Status}}' <container>
```

### 🖆 Display Container Exit Code

```bash
docker inspect -f '{{.State.ExitCode}}' <container>
```

### 🖆 Display Container Restart Count

```bash
docker inspect -f '{{.RestartCount}}' <container>
```

### 🖆 Display Container Mount Information

```bash
docker inspect -f '{{json .Mounts}}' <container>
```

### 🖆 Display Container Environment Variables

```bash
docker inspect -f '{{json .Config.Env}}' <container>
```

### 🖆 Display Container Network Information

```bash
docker inspect -f '{{json .NetworkSettings.Networks}}' <container>
```

### 🖆 Display Container Configuration as JSON

```bash
docker inspect --format '{{json .Config}}' <container>
```

# 🗁 Image Management

### 🖆 List Docker Images

```bash
docker images
```

### 🖆 List All Images

```bash
docker images -a
```

### 🖆 List Image IDs

```bash
docker images -q
```

### 🖆 Search Docker Hub for an Image

```bash
docker search nginx
```

### 🖆 Pull an Image

```bash
docker pull nginx
```

### 🖆 Pull a Specific Version

```bash
docker pull nginx:1.27
```

### 🖆 Pull an Image from a Registry

```bash
docker pull registry.example.com/team/app:1.0
```

### 🖆 Build an Image

```bash
docker build -t my-app .
```

### 🖆 Build an Image with a Specific Tag

```bash
docker build -t my-app:1.0 .
```

### 🖆 Build an Image Using a Specific Dockerfile

```bash
docker build -f Dockerfile.prod -t my-app:production .
```

### 🖆 Build an Image Without Using the Cache

```bash
docker build --no-cache -t my-app .
```

### 🖆 Build an Image with a Build Argument

```bash
docker build \
  --build-arg NODE_VERSION=22 \
  -t my-app .
```

### 🖆 Build an Image for a Specific Platform

```bash
docker build --platform linux/amd64 -t my-app .
```

### 🖆 Build an Image with a Target Stage

```bash
docker build --target production -t my-app .
```

### 🖆 Tag an Image

```bash
docker tag my-app:latest username/my-app:1.0
```

### 🖆 Push an Image to a Registry

```bash
docker push username/my-app:1.0
```

### 🖆 Remove an Image

```bash
docker rmi my-app:1.0
```

### 🖆 Force Remove an Image

```bash
docker rmi -f my-app:1.0
```

### 🖆 Remove Multiple Images

```bash
docker rmi image1 image2 image3
```

### 🖆 Remove Dangling Images

```bash
docker image prune
```

### 🖆 Remove All Unused Images

```bash
docker image prune -a
```

### 🖆 Inspect an Image

```bash
docker image inspect nginx
```

### 🖆 Show Image History

```bash
docker history nginx
```

### 🖆 Save an Image to a TAR Archive

```bash
docker save -o nginx.tar nginx:latest
```

### 🖆 Load an Image from a TAR Archive

```bash
docker load -i nginx.tar
```

### 🖆 Export an Image Filesystem from a Container

```bash
docker export <container> -o container-filesystem.tar
```

### 🖆 Import an Image from a Filesystem Archive

```bash
docker import container-filesystem.tar imported-image:latest
```

`docker save` and `docker load` preserve image layers and metadata. `docker export` and `docker import` work with a container filesystem and do not preserve the original image history.

# 🗁 Dockerfile and Build Commands

### 🖆 Build from the Current Directory

```bash
docker build -t my-app .
```

### 🖆 Specify a Dockerfile

```bash
docker build -f ./docker/Dockerfile -t my-app .
```

### 🖆 Specify a Build Context

```bash
docker build -t my-app ./app
```

### 🖆 Set a Build Argument

```bash
docker build --build-arg APP_ENV=production -t my-app .
```

### 🖆 Set Multiple Build Arguments

```bash
docker build \
  --build-arg APP_ENV=production \
  --build-arg APP_VERSION=1.0.0 \
  -t my-app .
```

### 🖆 Pull Updated Base Images During Build

```bash
docker build --pull -t my-app .
```

### 🖆 Display Plain Build Output

```bash
docker build --progress=plain -t my-app .
```

### 🖆 Use a Specific Build Platform

```bash
docker build --platform linux/arm64 -t my-app .
```

### 🖆 Remove Intermediate Build Containers and Cache

```bash
docker builder prune
```

### 🖆 Inspect Build Cache Usage

```bash
docker builder du
```

### 🖆 Build with Buildx

```bash
docker buildx build -t my-app .
```

### 🖆 Build and Push a Multi-Platform Image

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/my-app:1.0 \
  --push .
```

### 🖆 Create a Buildx Builder

```bash
docker buildx create --name multi-platform-builder --use
```

### 🖆 List Buildx Builders

```bash
docker buildx ls
```

### 🖆 Inspect the Current Builder

```bash
docker buildx inspect
```

### 🖆 Remove a Buildx Builder

```bash
docker buildx rm multi-platform-builder
```

# 🗁 Volume Management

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

### 🖆 Remove All Unused Volumes

```bash
docker volume prune
```

### 🖆 Force Remove All Unused Volumes

```bash
docker volume prune -f
```

### 🖆 Run a Container with a Named Volume

```bash
docker run -d \
  --name database \
  -v database-data:/var/lib/mysql \
  mysql:8
```

### 🖆 Mount a Volume Using the Long Syntax

```bash
docker run -d \
  --mount type=volume,source=app-data,target=/app/data \
  nginx
```

### 🖆 Mount a Read-Only Volume

```bash
docker run -d \
  --mount type=volume,source=app-data,target=/app/data,readonly \
  nginx
```

### 🖆 Mount a Bind Mount

```bash
docker run -d \
  -v "$(pwd)/app:/app" \
  node:22
```

### 🖆 Mount a Bind Directory as Read-Only

```bash
docker run -d \
  --mount type=bind,source="$(pwd)/config",target=/app/config,readonly \
  nginx
```

# 🗁 Network Management

### 🖆 List Docker Networks

```bash
docker network ls
```

### 🖆 Create a Bridge Network

```bash
docker network create app-network
```

### 🖆 Create a Network with a Custom Subnet

```bash
docker network create \
  --subnet 172.20.0.0/16 \
  app-network
```

### 🖆 Create a Network with a Gateway

```bash
docker network create \
  --subnet 172.20.0.0/16 \
  --gateway 172.20.0.1 \
  app-network
```

### 🖆 Inspect a Network

```bash
docker network inspect app-network
```

### 🖆 Connect a Container to a Network

```bash
docker network connect app-network web-server
```

### 🖆 Connect a Container with a Specific IP

```bash
docker network connect \
  --ip 172.20.0.10 \
  app-network web-server
```

### 🖆 Disconnect a Container from a Network

```bash
docker network disconnect app-network web-server
```

### 🖆 Remove a Network

```bash
docker network rm app-network
```

### 🖆 Remove All Unused Networks

```bash
docker network prune
```

### 🖆 Run a Container on a Specific Network

```bash
docker run -d \
  --name web-server \
  --network app-network \
  nginx
```

### 🖆 Run a Container Using Host Networking

```bash
docker run -d --network host nginx
```

### 🖆 Run a Container Without Networking

```bash
docker run -d --network none nginx
```

# 🗁 Registry and Authentication Commands

### 🖆 Log In to Docker Hub

```bash
docker login
```

### 🖆 Log In to a Private Registry

```bash
docker login registry.example.com
```

### 🖆 Log In Using a Username

```bash
docker login -u username
```

### 🖆 Log Out from Docker Hub

```bash
docker logout
```

### 🖆 Log Out from a Private Registry

```bash
docker logout registry.example.com
```

### 🖆 Tag an Image for a Private Registry

```bash
docker tag my-app:1.0 registry.example.com/team/my-app:1.0
```

### 🖆 Push an Image to a Private Registry

```bash
docker push registry.example.com/team/my-app:1.0
```

### 🖆 Pull an Image from a Private Registry

```bash
docker pull registry.example.com/team/my-app:1.0
```

For automated environments, prefer securely managed credential stores, access tokens, or secret-management integrations rather than embedding passwords in shell commands.

# 🗁 Docker Compose Commands

Docker Compose manages multi-container applications using a Compose YAML configuration file.

### 🖆 Check Compose Version

```bash
docker compose version
```

### 🖆 Start Services

```bash
docker compose up
```

### 🖆 Start Services in Detached Mode

```bash
docker compose up -d
```

### 🖆 Build Images and Start Services

```bash
docker compose up --build
```

### 🖆 Recreate Containers

```bash
docker compose up --force-recreate
```

### 🖆 Start a Specific Service

```bash
docker compose up -d web
```

### 🖆 Stop Services

```bash
docker compose stop
```

### 🖆 Stop a Specific Service

```bash
docker compose stop web
```

### 🖆 Start Existing Services

```bash
docker compose start
```

### 🖆 Restart Services

```bash
docker compose restart
```

### 🖆 Stop and Remove Containers and Networks

```bash
docker compose down
```

### 🖆 Remove Containers, Networks, and Named Volumes

```bash
docker compose down -v
```

### 🖆 Remove Containers and Images Built by Compose

```bash
docker compose down --rmi local
```

### 🖆 List Compose Services

```bash
docker compose ps
```

### 🖆 Display Service Logs

```bash
docker compose logs
```

### 🖆 Follow Service Logs

```bash
docker compose logs -f
```

### 🖆 Show Logs for a Specific Service

```bash
docker compose logs -f web
```

### 🖆 Display the Last 100 Lines of Logs

```bash
docker compose logs --tail 100
```

### 🖆 Build Compose Images

```bash
docker compose build
```

### 🖆 Rebuild Without Cache

```bash
docker compose build --no-cache
```

### 🖆 Pull Service Images

```bash
docker compose pull
```

### 🖆 Push Service Images

```bash
docker compose push
```

### 🖆 Execute a Command in a Service

```bash
docker compose exec web sh
```

### 🖆 Execute a Command as Root

```bash
docker compose exec -u root web sh
```

### 🖆 Run a One-Time Command

```bash
docker compose run --rm web npm test
```

### 🖆 Scale a Service

```bash
docker compose up -d --scale worker=3
```

### 🖆 Display Resolved Compose Configuration

```bash
docker compose config
```

### 🖆 Validate Compose Configuration

```bash
docker compose config -q
```

### 🖆 Display Compose Images

```bash
docker compose images
```

### 🖆 Display Compose Events

```bash
docker compose events
```

### 🖆 Display Compose Resource Usage

```bash
docker compose top
```

### 🖆 Use a Specific Compose File

```bash
docker compose -f compose.production.yaml up -d
```

### 🖆 Use Multiple Compose Files

```bash
docker compose \
  -f compose.yaml \
  -f compose.production.yaml \
  up -d
```

### 🖆 Use an Environment File

```bash
docker compose --env-file .env.production up -d
```

### 🖆 Start a Specific Profile

```bash
docker compose --profile monitoring up -d
```

# 🗁 Docker Context Commands

Docker contexts allow the Docker CLI to connect to different Docker daemons.

### 🖆 List Available Contexts

```bash
docker context ls
```

### 🖆 Show the Current Context

```bash
docker context show
```

### 🖆 Inspect a Context

```bash
docker context inspect default
```

### 🖆 Create a Context for a Remote Docker Host

```bash
docker context create remote-server \
  --docker "host=ssh://user@server.example.com"
```

### 🖆 Switch Context

```bash
docker context use remote-server
```

### 🖆 Run a Command Against a Specific Context

```bash
docker --context remote-server ps
```

### 🖆 Remove a Context

```bash
docker context rm remote-server
```

### 🖆 Switch Back to the Default Context

```bash
docker context use default
```

# 🗁 Docker Secrets and Security

### 🖆 Create a Secret from Standard Input

```bash
printf '%s' "secret-value" | docker secret create db_password -
```

### 🖆 List Secrets

```bash
docker secret ls
```

### 🖆 Inspect a Secret

```bash
docker secret inspect db_password
```

### 🖆 Remove a Secret

```bash
docker secret rm db_password
```

Docker secrets are designed for Swarm services. They are not directly available as a general-purpose secret mechanism for ordinary standalone containers.

### 🖆 Initialize Docker Swarm

```bash
docker swarm init
```

### 🖆 Show Swarm Information

```bash
docker info
```

### 🖆 Create a Swarm Service

```bash
docker service create \
  --name web \
  --publish 8080:80 \
  nginx
```

### 🖆 List Swarm Services

```bash
docker service ls
```

### 🖆 Inspect a Swarm Service

```bash
docker service inspect web
```

### 🖆 Display Swarm Service Logs

```bash
docker service logs web
```

### 🖆 Scale a Swarm Service

```bash
docker service scale web=3
```

### 🖆 Update a Swarm Service

```bash
docker service update --image nginx:latest web
```

### 🖆 Remove a Swarm Service

```bash
docker service rm web
```

### 🖆 Leave a Swarm

```bash
docker swarm leave
```

# 🗁 Docker System Management and Cleanup

### 🖆 Display Docker Disk Usage

```bash
docker system df
```

### 🖆 Display Detailed Disk Usage

```bash
docker system df -v
```

### 🖆 Remove Unused Containers, Networks, and Dangling Images

```bash
docker system prune
```

### 🖆 Remove All Unused Images

```bash
docker system prune -a
```

### 🖆 Remove Unused Volumes Too

```bash
docker system prune --volumes
```

### 🖆 Remove All Unused Resources Without Confirmation

```bash
docker system prune -a --volumes -f
```

### 🖆 Remove Build Cache

```bash
docker builder prune
```

### 🖆 Remove All Unused Build Cache

```bash
docker builder prune -a
```

### 🖆 Display Docker Events

```bash
docker events
```

### 🖆 Display Events Since a Specific Time

```bash
docker events --since 1h
```

### 🖆 Display Events for a Specific Container

```bash
docker events --filter container=<container>
```

# 🗁 Docker Troubleshooting Commands

### 🖆 Check Docker Daemon Status

```bash
sudo systemctl status docker
```

### 🖆 Inspect Docker Information

```bash
docker info
```

### 🖆 Check Container Exit Status

```bash
docker ps -a
```

### 🖆 Inspect Container Exit Code

```bash
docker inspect -f '{{.State.ExitCode}}' <container>
```

### 🖆 Inspect Container Error Message

```bash
docker inspect -f '{{.State.Error}}' <container>
```

### 🖆 Display Container Logs

```bash
docker logs --tail 200 <container>
```

### 🖆 Inspect Container Resource Usage

```bash
docker stats --no-stream
```

### 🖆 Check Container Processes

```bash
docker top <container>
```

### 🖆 Inspect Network Configuration

```bash
docker network inspect bridge
```

### 🖆 Check Container Mounts

```bash
docker inspect -f '{{json .Mounts}}' <container>
```

### 🖆 Check Image Layers

```bash
docker history <image>
```

### 🖆 Verify Docker Storage Usage

```bash
docker system df -v
```

### 🖆 Check Docker Daemon Logs on Linux

```bash
sudo journalctl -u docker -n 100 --no-pager
```

### 🖆 Check Docker Events

```bash
docker events --since 10m
```

# 🗁 Useful Docker Filters

Docker supports filters for narrowing command output.

### 🖆 Filter Containers by Name

```bash
docker ps -a --filter "name=web"
```

### 🖆 Filter Containers by Status

```bash
docker ps -a --filter "status=exited"
```

### 🖆 Filter Containers by Image

```bash
docker ps -a --filter "ancestor=nginx"
```

### 🖆 Filter Containers by Label

```bash
docker ps -a --filter "label=environment=production"
```

### 🖆 Filter Containers by Exit Code

```bash
docker ps -a --filter "exited=1"
```

### 🖆 Filter Images by Dangling Status

```bash
docker images --filter "dangling=true"
```

### 🖆 Filter Networks by Driver

```bash
docker network ls --filter "driver=bridge"
```

### 🖆 Filter Volumes by Name

```bash
docker volume ls --filter "name=database"
```

# 🗁 Useful Docker Formatting Options

### 🖆 Display Container Names

```bash
docker ps --format "{{.Names}}"
```

### 🖆 Display Container ID and Name

```bash
docker ps --format "{{.ID}} {{.Names}}"
```

### 🖆 Display Container Status and Ports

```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### 🖆 Display Image Repository and Tag

```bash
docker images --format "table {{.Repository}}\t{{.Tag}}"
```

### 🖆 Display Volume Names and Drivers

```bash
docker volume ls --format "table {{.Name}}\t{{.Driver}}"
```

### 🖆 Display Network Names and Drivers

```bash
docker network ls --format "table {{.Name}}\t{{.Driver}}"
```

# 🗁 Common Docker Workflows

### 🖆 Run an NGINX Web Server

```bash
docker pull nginx

docker run -d \
  --name web-server \
  --restart unless-stopped \
  -p 8080:80 \
  nginx

docker ps
docker logs web-server
```

Access the application at:

```text
http://localhost:8080
```

### 🖆 Run a Node.js Application

```bash
docker build -t node-app:1.0 .

docker run -d \
  --name node-app \
  -p 3000:3000 \
  -e NODE_ENV=production \
  --restart unless-stopped \
  node-app:1.0
```

### 🖆 Run a MySQL Database with Persistent Storage

```bash
docker volume create mysql-data

docker run -d \
  --name mysql-db \
  --restart unless-stopped \
  -e MYSQL_ROOT_PASSWORD=change-me \
  -e MYSQL_DATABASE=app_db \
  -v mysql-data:/var/lib/mysql \
  -p 127.0.0.1:3306:3306 \
  mysql:8
```

For production, supply credentials through a secure secret-management mechanism rather than storing real passwords in shell history or source-controlled files.

### 🖆 Back Up a Docker Volume

```bash
docker run --rm \
  -v mysql-data:/data:ro \
  -v "$(pwd)":/backup \
  alpine \
  tar -czf /backup/mysql-data.tar.gz -C /data .
```

### 🖆 Restore a Docker Volume

```bash
docker run --rm \
  -v mysql-data:/data \
  -v "$(pwd)":/backup \
  alpine \
  sh -c "tar -xzf /backup/mysql-data.tar.gz -C /data"
```

Stop applications that write to the volume before performing a backup or restore to maintain data consistency.

### 🖆 Build and Push an Application Image

```bash
docker build -t username/my-app:1.0 .

docker login

docker push username/my-app:1.0
```

### 🖆 Deploy an Application with Docker Compose

```bash
docker compose pull
docker compose build
docker compose up -d
docker compose ps
docker compose logs -f
```

### 🖆 Update a Running Container

```bash
docker pull nginx:latest

docker stop web-server
docker rm web-server

docker run -d \
  --name web-server \
  --restart unless-stopped \
  -p 8080:80 \
  nginx:latest
```

When replacing a container, preserve its required volumes, environment variables, networks, port mappings, and other runtime configuration. Docker Compose is generally preferable for repeatable application deployments.

# 🗁 Docker Command Quick Reference

| Task | Command |
|---|---|
| Check version | `docker --version` |
| System information | `docker info` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Run a container | `docker run <image>` |
| Run detached | `docker run -d <image>` |
| Run interactively | `docker run -it <image> sh` |
| Map ports | `docker run -p 8080:80 <image>` |
| Start container | `docker start <container>` |
| Stop container | `docker stop <container>` |
| Restart container | `docker restart <container>` |
| Remove container | `docker rm <container>` |
| Execute command | `docker exec <container> <command>` |
| Open container shell | `docker exec -it <container> sh` |
| View logs | `docker logs <container>` |
| Follow logs | `docker logs -f <container>` |
| Monitor resources | `docker stats` |
| Inspect container | `docker inspect <container>` |
| List images | `docker images` |
| Pull image | `docker pull <image>` |
| Build image | `docker build -t <name> .` |
| Tag image | `docker tag <source> <target>` |
| Push image | `docker push <image>` |
| Remove image | `docker rmi <image>` |
| Show image history | `docker history <image>` |
| Save image | `docker save -o image.tar <image>` |
| Load image | `docker load -i image.tar` |
| List volumes | `docker volume ls` |
| Create volume | `docker volume create <name>` |
| Remove volume | `docker volume rm <name>` |
| List networks | `docker network ls` |
| Create network | `docker network create <name>` |
| Inspect network | `docker network inspect <name>` |
| Compose up | `docker compose up -d` |
| Compose down | `docker compose down` |
| Compose logs | `docker compose logs -f` |
| Compose status | `docker compose ps` |
| Compose build | `docker compose build` |
| Compose execute | `docker compose exec <service> sh` |
| Docker disk usage | `docker system df` |
| Clean unused resources | `docker system prune` |

# 🗁 Important Docker Best Practices

* Prefer specific image tags instead of relying on `latest` for reproducible deployments.
* Use multi-stage Dockerfiles to reduce final image size.
* Keep Docker images small by selecting appropriate base images.
* Use `.dockerignore` to exclude unnecessary files from build contexts.
* Run application processes as non-root users whenever practical.
* Use named volumes or managed storage for persistent application data.
* Apply CPU, memory, and process limits to resource-intensive containers.
* Use dedicated Docker networks to isolate application components.
* Avoid exposing database ports publicly unless required.
* Store secrets outside Dockerfiles and source code.
* Regularly update base images and scan images for vulnerabilities.
* Use health checks to monitor application health.
* Use Docker Compose for repeatable multi-container development and deployment workflows.
* Avoid deleting volumes during routine cleanup unless their data is no longer needed.
* Inspect containers and review logs before restarting or removing them.
* Prefer declarative configuration over manually recreating containers.
* Use image digests when strict image immutability is required.

# 🗁 Additional Resources

* Docker official documentation: <https://docs.docker.com/>
* Docker CLI reference: <https://docs.docker.com/reference/cli/docker/>
* Docker Engine documentation: <https://docs.docker.com/engine/>
* Docker Compose documentation: <https://docs.docker.com/compose/>
* Dockerfile reference: <https://docs.docker.com/reference/dockerfile/>
* Docker Buildx documentation: <https://docs.docker.com/build/>
* Docker Hub: <https://hub.docker.com/>

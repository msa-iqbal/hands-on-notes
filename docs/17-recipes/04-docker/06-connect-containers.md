# Connect Docker Containers

Docker containers are isolated environments, but most applications require communication between multiple containers.

For example, a typical web application may contain:

* A frontend container serving the user interface.
* A backend container handling application logic.
* A database container storing application data.
* A Redis container providing caching or session storage.

Docker networking allows these containers to communicate with each other and, when required, with external systems.

Docker provides several network drivers and configuration options for connecting containers securely and efficiently.

This guide explains how to create Docker networks, connect containers, configure service discovery, expose ports, and troubleshoot network connectivity.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Understand Docker networking fundamentals.
* Explain common Docker network drivers.
* Create and inspect Docker networks.
* Connect multiple containers to the same network.
* Configure container-to-container communication.
* Use container names and network aliases for service discovery.
* Publish container ports to the host.
* Configure networking with Docker Compose.
* Isolate application services using multiple networks.
* Troubleshoot common Docker networking problems.

# 🗁 Prerequisites

You should have:

* Docker Engine installed and running.
* Basic knowledge of Docker images and containers.
* Familiarity with Docker CLI commands.
* Basic understanding of IP addresses, ports, and TCP/IP networking.

# 🗁 Understand Docker Networking

Docker networking provides communication between containers, the Docker host, and external networks.

Each container can have one or more network interfaces depending on its network configuration.

When containers are connected to the same user-defined bridge network, Docker provides automatic DNS-based service discovery.

This allows one container to communicate with another using its container name or network alias instead of relying on manually assigned IP addresses.

```mermaid
flowchart TB
    USER["External Client"]

    subgraph HOST["Docker Host"]
        subgraph NETWORK["Application Bridge Network"]
            FRONTEND["Frontend Container"]
            API["Backend API Container"]
            DATABASE["Database Container"]
            REDIS["Redis Container"]
        end

        DOCKER["Docker Engine"]
    end

    USER -->|"Published Host Port"| FRONTEND
    FRONTEND -->|"api:3000"| API
    API -->|"db:5432"| DATABASE
    API -->|"redis:6379"| REDIS

    DOCKER -. "Manages network connectivity" .-> NETWORK
```

# 🗁 Docker Network Drivers

Docker supports several network drivers for different networking requirements.

| Network Driver | Description | Typical Use |
|---|---|---|
| `bridge` | Connects containers through a virtual bridge on one Docker host | Applications running on a single host |
| `host` | Shares the host network namespace with the container | Specialized host-level networking requirements |
| `none` | Disables normal container network connectivity | Isolated workloads |
| `overlay` | Connects containers across multiple Docker hosts | Multi-host container networking |
| `macvlan` | Assigns containers MAC addresses so they can appear directly on a physical network | Network environments requiring direct Layer 2 connectivity |
| `ipvlan` | Provides container networking using IPvlan interfaces | Advanced host and physical network integration |

For most single-host applications, a user-defined bridge network is the recommended starting point.

# 🗁 Understand the Default Bridge Network

Docker creates a default bridge network named `bridge`.

List available networks:

```bash
docker network ls
```

Inspect the default bridge:

```bash
docker network inspect bridge
```

Run two containers without specifying a network:

```bash
docker run -dit --name container-one alpine sh

docker run -dit --name container-two alpine sh
```

Both containers are connected to the default bridge network.

However, the default bridge does not provide the same automatic name-based DNS resolution available on user-defined bridge networks.

For reliable container-to-container communication, create a user-defined bridge network.

# 🗁 Create a User-Defined Bridge Network

Create a network:

```bash
docker network create app_network
```

List available networks:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect app_network
```

The network uses the bridge driver by default.

You can explicitly specify the driver:

```bash
docker network create \
  --driver bridge \
  app_network
```

A user-defined bridge network provides:

* Automatic DNS-based service discovery.
* Isolation from containers on unrelated networks.
* Flexible container connection management.
* Support for custom network configuration.
* Communication between connected containers without publishing their ports to the host.

# 🗁 Connect Containers to a Network

Run the first container on the custom network:

```bash
docker run -dit \
  --name app-one \
  --network app_network \
  alpine sh
```

Run the second container on the same network:

```bash
docker run -dit \
  --name app-two \
  --network app_network \
  alpine sh
```

Both containers can communicate through the `app_network` network.

Check network membership:

```bash
docker network inspect app_network
```

The inspection output includes the containers attached to the network.

# 🗁 Test Container-to-Container Communication

Open a shell inside the first container:

```bash
docker exec -it app-one sh
```

Test DNS resolution:

```sh
getent hosts app-two
```

Test network connectivity:

```sh
ping -c 4 app-two
```

The `ping` command may not be available in minimal container images. DNS resolution can also be tested using `getent`, when available.

Exit the container:

```sh
exit
```

The second container can also communicate with the first:

```bash
docker exec app-two ping -c 4 app-one
```

The containers can resolve each other's names because they share a user-defined bridge network.

# 🗁 Communicate Using Container Names

Docker provides DNS resolution for containers connected to the same user-defined network.

For example, suppose you have:

```text
app_network
├── frontend
├── api
└── database
```

The frontend can connect to the backend using:

```text
api:3000
```

The backend can connect to the database using:

```text
database:5432
```

You do not need to manually configure the container IP addresses.

This is important because container IP addresses can change when containers are recreated.

Use stable service names or network aliases instead.

# 🗁 Configure Network Aliases

Network aliases provide additional DNS names for containers.

Create a container with a network alias:

```bash
docker run -dit \
  --name app-server \
  --network app_network \
  --network-alias api \
  alpine sh
```

The container can now be reached using:

```text
app-server
api
```

The alias is scoped to the network where it is configured.

You can configure multiple aliases:

```bash
docker run -dit \
  --name app-server \
  --network app_network \
  --network-alias api \
  --network-alias backend \
  alpine sh
```

Network aliases are useful when multiple services need a stable logical name independent of their container names.

# 🗁 Connect an Existing Container to a Network

A container can be connected to an additional network after it has been created.

Create a container:

```bash
docker run -dit \
  --name existing-app \
  alpine sh
```

Connect it to the custom network:

```bash
docker network connect app_network existing-app
```

Inspect its network configuration:

```bash
docker inspect existing-app
```

The container can now communicate with other containers connected to `app_network`.

A container can belong to multiple Docker networks simultaneously.

# 🗁 Disconnect a Container from a Network

Disconnect a container:

```bash
docker network disconnect app_network existing-app
```

Inspect the network:

```bash
docker network inspect app_network
```

The container is removed from that network but is not deleted.

A container must retain at least one network attachment while running. Docker will not allow you to disconnect its only network attachment while it is running.

# 🗁 Publish Container Ports

Containers connected to the same Docker network can communicate directly using their container ports.

External clients generally need a published port to access a service through the Docker host.

Use the `-p` option:

```bash
docker run -d \
  --name web-server \
  --network app_network \
  -p 8080:80 \
  nginx:alpine
```

The mapping follows this structure:

```text
HOST_PORT:CONTAINER_PORT
```

In this example:

* Host port: `8080`
* Container port: `80`

Access Nginx through:

```text
http://localhost:8080
```

The application listens inside the container on port `80`, while the Docker host exposes port `8080`.

# 🗁 Publish a Port on a Specific Host Address

You can bind a published port to a specific host IP address.

Example:

```bash
docker run -d \
  --name web-server \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

This makes the service available through the host's loopback interface.

It is useful when a service should be accessible only from the local machine.

To publish a port on all host interfaces:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:alpine
```

Avoid exposing internal services publicly unless external access is required.

# 🗁 Understand Exposed Ports vs Published Ports

Dockerfile and Compose configurations can declare exposed ports.

Example Dockerfile instruction:

```dockerfile
EXPOSE 3000
```

This documents the port on which the application listens inside the container.

It does not automatically publish the port to the Docker host.

A published port requires an explicit mapping:

```bash
docker run -d \
  --name api \
  -p 3000:3000 \
  my-api:latest
```

The distinction is important:

| Configuration | Purpose |
|---|---|
| `EXPOSE 3000` | Documents the application container port |
| `-p 3000:3000` | Publishes the container port on the host |
| `-P` | Publishes declared exposed ports to dynamically assigned host ports |
| `expose` in Compose | Documents or makes service ports available to connected services without publishing them to the host |

# 🗁 Inspect Published Ports

List running containers and their port mappings:

```bash
docker ps
```

Inspect a specific container:

```bash
docker port web-server
```

Inspect its complete configuration:

```bash
docker inspect web-server
```

Check host listening ports on Linux:

```bash
sudo ss -ltnp
```

# 🗁 Build a Multi-Container Application

Consider a simple application with three services:

* Nginx frontend.
* Node.js API.
* PostgreSQL database.

The architecture is:

```mermaid
flowchart TB
    USER["Browser"]

    subgraph DOCKER["Docker Host"]
        subgraph APP_NETWORK["Application Network"]
            FRONTEND["Nginx Frontend<br/>Port 80"]
            API["Node.js API<br/>Port 3000"]
            DATABASE["PostgreSQL<br/>Port 5432"]
        end
    end

    USER -->|"Host Port 8080"| FRONTEND
    FRONTEND -->|"api:3000"| API
    API -->|"db:5432"| DATABASE
```

Create a network:

```bash
docker network create application_network
```

Start PostgreSQL:

```bash
docker run -d \
  --name db \
  --network application_network \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-me \
  -e POSTGRES_DB=appdb \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:17-alpine
```

Start the API:

```bash
docker run -d \
  --name api \
  --network application_network \
  my-api:latest
```

Start Nginx:

```bash
docker run -d \
  --name frontend \
  --network application_network \
  -p 8080:80 \
  nginx:alpine
```

The API can connect to PostgreSQL using:

```text
db:5432
```

The frontend can connect to the API using:

```text
api:3000
```

Only the frontend port is published to the host in this example.

The API and database remain accessible to other containers on the application network without requiring host port publication.

The example assumes the API and frontend images are configured to use these service addresses.

# 🗁 Configure Multiple Networks

A container can be connected to multiple networks.

This is useful when an application needs to separate public-facing services from internal services.

For example:

* A frontend connects to a public-facing network and an internal application network.
* An API connects to the internal application network and a database network.
* A database connects only to the database network.

```mermaid
flowchart TB
    USER["External Client"]

    subgraph HOST["Docker Host"]
        subgraph PUBLIC["Public Network"]
            FRONTEND["Frontend"]
        end

        subgraph INTERNAL["Internal Application Network"]
            FRONTEND
            API["Backend API"]
        end

        subgraph DATABASE["Database Network"]
            API
            DB["PostgreSQL"]
        end
    end

    USER --> FRONTEND
    FRONTEND --> API
    API --> DB
```

Create the networks:

```bash
docker network create public_network

docker network create \
  --internal \
  internal_network

docker network create \
  --internal \
  database_network
```

Run the frontend:

```bash
docker run -d \
  --name frontend \
  --network public_network \
  -p 8080:80 \
  nginx:alpine
```

Connect the frontend to the internal network:

```bash
docker network connect internal_network frontend
```

Run the API on the internal network:

```bash
docker run -d \
  --name api \
  --network internal_network \
  my-api:latest
```

Connect the API to the database network:

```bash
docker network connect database_network api
```

Run PostgreSQL on the database network:

```bash
docker run -d \
  --name db \
  --network database_network \
  -e POSTGRES_USER=appuser \
  -e POSTGRES_PASSWORD=change-me \
  -e POSTGRES_DB=appdb \
  postgres:17-alpine
```

The frontend and API share `internal_network`, while the API and database share `database_network`.

This provides network-level separation between application components.

An internal network restricts external connectivity through that network, but it does not replace application authentication, host firewall rules, or other security controls.

# 🗁 Understand Host Networking

The host network driver removes the usual network namespace isolation between the container and the Docker host on supported Linux configurations.

Example:

```bash
docker run -d \
  --name host-nginx \
  --network host \
  nginx:alpine
```

With host networking:

* The container shares the host network namespace.
* Port publishing with `-p` is unnecessary and is not used.
* Services bind directly to host network ports.
* Port conflicts can occur between containers and host processes.

Host networking is useful in specialized scenarios where direct host network access is required.

It reduces network isolation and should not be the default choice for ordinary web applications.

# 🗁 Understand None Networking

The `none` driver disables normal container networking.

Example:

```bash
docker run -dit \
  --name isolated-container \
  --network none \
  alpine sh
```

Inspect the container:

```bash
docker inspect isolated-container
```

A container using this network does not have normal external or inter-container network connectivity.

This mode is useful for isolated processing tasks that do not require network access.

# 🗁 Configure Docker Networking with Compose

Docker Compose can create and manage application networks automatically.

Create a project directory:

```bash
mkdir docker-network-demo
cd docker-network-demo
```

Create `compose.yaml`:

```yaml
services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - frontend_network
      - backend_network

  api:
    image: my-api:latest
    networks:
      - backend_network
      - database_network

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - database_network

networks:
  frontend_network:
  backend_network:
    internal: true
  database_network:
    internal: true

volumes:
  postgres_data:
```

Start the application:

```bash
docker compose up -d
```

List the running services:

```bash
docker compose ps
```

List the project networks:

```bash
docker network ls
```

Inspect the application networks:

```bash
docker network inspect docker-network-demo_backend_network
```

Compose creates project-scoped network names unless explicit names or other configuration change the naming behavior.

# 🗁 Use Service Names in Compose

Compose automatically provides DNS resolution for services connected to the same network.

For example, the API can connect to PostgreSQL using:

```text
db:5432
```

The frontend can connect to the API using:

```text
api:3000
```

A backend environment configuration might look like:

```yaml
services:
  api:
    image: my-api:latest
    environment:
      DATABASE_HOST: db
      DATABASE_PORT: 5432
      REDIS_HOST: redis
      REDIS_PORT: 6379
```

Use service names rather than container IP addresses.

This keeps application configuration stable when containers are recreated.

# 🗁 Configure Network Aliases in Compose

You can define aliases for a service on a specific network.

```yaml
services:
  api:
    image: my-api:latest
    networks:
      backend_network:
        aliases:
          - backend
          - application-api

networks:
  backend_network:
```

Other services on `backend_network` can resolve the API using:

```text
api
backend
application-api
```

Aliases are scoped to the network where they are declared.

# 🗁 Configure a Custom Bridge Network

Compose supports custom network settings.

Example:

```yaml
services:
  api:
    image: my-api:latest
    networks:
      app_network:
        ipv4_address: 172.28.0.10

  db:
    image: postgres:17-alpine
    networks:
      app_network:
        ipv4_address: 172.28.0.20

networks:
  app_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
          gateway: 172.28.0.1
```

This configuration assigns static IPv4 addresses to the services.

Static container addresses should generally be avoided unless there is a specific requirement.

Service-name DNS resolution is usually easier to maintain.

Before choosing a subnet, verify that it does not overlap with existing host, VPN, cloud, or corporate network ranges.

# 🗁 Connect to a Container from the Host

A published container port can be accessed through the Docker host.

For example:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:alpine
```

From the Docker host:

```bash
curl http://localhost:8080
```

From another machine, use the Docker host's reachable IP address:

```text
http://DOCKER_HOST_IP:8080
```

This requires the host network and firewall configuration to permit the connection.

# 🗁 Connect Containers Across Different Docker Hosts

A standard bridge network connects containers on one Docker host.

It does not automatically provide a shared network across multiple Docker hosts.

Docker supports overlay networking for multi-host communication in supported configurations, such as Docker Swarm.

Create an overlay network in a Swarm environment:

```bash
docker swarm init
```

Create the network:

```bash
docker network create \
  --driver overlay \
  --attachable \
  multi_host_network
```

The `--attachable` option allows standalone containers to connect to the overlay network in addition to Swarm services.

Run a test service:

```bash
docker service create \
  --name web-service \
  --network multi_host_network \
  nginx:alpine
```

Inspect the network:

```bash
docker network inspect multi_host_network
```

Overlay networking requires appropriate cluster configuration and host-to-host network connectivity.

For production multi-host environments, also consider encryption, firewall rules, routing, service discovery, and the operational requirements of the orchestration platform.

# 🗁 Troubleshooting Docker Network Problems

**1. Containers cannot communicate**

Possible causes:

* Containers are attached to different networks.
* The application is listening on the wrong interface.
* The destination port is incorrect.
* A container firewall or host firewall is blocking traffic.
* The target application is not running.

Inspect network membership:

```bash
docker network inspect app_network
```

Inspect container configuration:

```bash
docker inspect container-name
```

Check application logs:

```bash
docker logs container-name
```

**2. Container name cannot be resolved**

Possible causes:

* Containers are not on the same user-defined network.
* The service name or alias is incorrect.
* The container is not attached to the expected network.

Test DNS resolution:

```bash
docker exec app-one getent hosts app-two
```

Verify network membership:

```bash
docker network inspect app_network
```

**3. Connection refused**

Possible causes:

* The application is not running.
* The application is listening on a different port.
* The application is bound only to `127.0.0.1` inside its container.
* The destination service is not ready.

Check listening ports inside the container:

```bash
docker exec api ss -ltnp
```

The `ss` utility may not be installed in minimal images.

For applications that must accept connections from other containers, configure the application to listen on an appropriate container interface, commonly `0.0.0.0`.

For example, a Node.js HTTP server:

```javascript
server.listen(3000, "0.0.0.0");
```

**4. Host port is already allocated**

Example error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Find the process using the port:

```bash
sudo ss -ltnp | grep ':8080'
```

Use another host port:

```bash
docker run -d \
  --name web-server \
  -p 8081:80 \
  nginx:alpine
```

**5. Container cannot access the internet**

Check the container's network configuration:

```bash
docker inspect container-name
```

Check whether the host can access the internet:

```bash
curl -I https://example.com
```

Inspect Docker network settings:

```bash
docker network inspect bridge
```

Possible causes include:

* Host routing problems.
* DNS configuration problems.
* Firewall restrictions.
* Incorrect proxy configuration.
* Docker bridge or NAT configuration issues.

**6. DNS resolution fails**

Check the container's resolver configuration:

```bash
docker exec container-name cat /etc/resolv.conf
```

Test DNS resolution:

```bash
docker exec container-name getent hosts example.com
```

If the container uses a user-defined bridge network, test the service name as well.

Investigate host DNS and Docker daemon DNS configuration if external name resolution fails.

**7. Container cannot reach a database**

Verify that both containers share a network:

```bash
docker network inspect app_network
```

Verify the database service is running:

```bash
docker ps
```

Check the database logs:

```bash
docker logs db
```

Use the database container name or service name as the hostname:

```text
db:5432
```

Do not use `localhost` from the application container to reach a separate database container.

# 🗁 Network Inspection Commands

List Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect app_network
```

Create a bridge network:

```bash
docker network create app_network
```

Connect a container:

```bash
docker network connect app_network app
```

Disconnect a container:

```bash
docker network disconnect app_network app
```

Remove a network:

```bash
docker network rm app_network
```

Remove unused networks:

```bash
docker network prune
```

Inspect container network configuration:

```bash
docker inspect app
```

Display a container's IP address:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  app
```

Display published ports:

```bash
docker port app
```

# 🗁 Docker Networking Best Practices

* Use user-defined bridge networks for ordinary single-host applications.
* Use service names instead of hard-coded container IP addresses.
* Publish only the ports that external clients actually need.
* Keep database and cache ports internal unless external access is required.
* Separate public-facing and internal application services using networks.
* Use network aliases when stable alternative service names are needed.
* Avoid host networking unless a specific requirement justifies it.
* Avoid the default bridge for new multi-container application designs.
* Use explicit network names when operational clarity is important.
* Verify subnet ranges before configuring custom IPAM settings.
* Use health checks and connection retry logic for dependent services.
* Apply host firewall rules and appropriate access controls.
* Monitor network connectivity and application logs.
* Avoid exposing administrative services directly to untrusted networks.
* Use encrypted communication for sensitive traffic where appropriate.

# 🗁 Security Considerations

Docker networks provide isolation boundaries, but they are not a complete application security solution.

Follow these practices:

* Restrict network access to only the services that need it.
* Avoid publishing database and cache ports unnecessarily.
* Use internal networks for services that do not require external connectivity.
* Authenticate application-to-application communication.
* Encrypt sensitive traffic where appropriate.
* Apply host firewall rules.
* Avoid using host networking without a clear reason.
* Restrict access to the Docker daemon and Docker socket.
* Monitor unexpected network connections.
* Review network attachments when containers are recreated or redeployed.

# 🗁 Complete Networking Workflow

```mermaid
flowchart TD
    A["Create Application Services"] --> B["Create Docker Network"]
    B --> C["Start Containers on Network"]
    C --> D["Configure Service Names and Aliases"]
    D --> E["Configure Container Ports"]
    E --> F["Publish Required Host Ports"]
    F --> G["Test DNS Resolution"]
    G --> H["Test Container Connectivity"]
    H --> I{"Communication Working?"}
    I -->|No| J["Inspect Networks and Logs"]
    J --> G
    I -->|Yes| K["Verify External Access"]
    K --> L["Apply Network Security"]
    L --> M["Monitor Application"]
```

# 🗁 Quick Reference

**Create a network:**

```bash
docker network create app_network
```

**Run a container on a network:**

```bash
docker run -dit \
  --name app \
  --network app_network \
  alpine sh
```

**Connect an existing container:**

```bash
docker network connect app_network app
```

**Disconnect a container:**

```bash
docker network disconnect app_network app
```

**Inspect a network:**

```bash
docker network inspect app_network
```

**Publish a container port:**

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:alpine
```

**Test container name resolution:**

```bash
docker exec app-one getent hosts app-two
```

**List networks:**

```bash
docker network ls
```

**Remove a network:**

```bash
docker network rm app_network
```

**Remove unused networks:**

```bash
docker network prune
```

# 🗁 Summary

Docker networking enables communication between containers, the host system, and external networks.

User-defined bridge networks are suitable for most single-host applications because they provide network isolation and automatic DNS-based service discovery.

Containers connected to the same network can communicate using container names or network aliases without requiring published host ports. Published ports are used when external clients need access through the Docker host.

For more complex applications, multiple networks can separate frontend, backend, and database services. Docker Compose simplifies network configuration by defining services and networks declaratively.

A well-designed Docker network improves application connectivity, maintainability, and security.

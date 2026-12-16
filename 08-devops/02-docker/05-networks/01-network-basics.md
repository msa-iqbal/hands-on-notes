# Docker Network Basics

Docker networking enables containers to communicate with one another, access external networks, and expose application services to the host machine.

Containers are isolated environments, but most applications require network communication to function correctly.

For example, a typical web application may contain:

* A frontend container serving the user interface.
* A backend container exposing an API.
* A database container storing application data.
* A reverse proxy routing incoming requests.

Docker networking provides the connectivity required between these components.

# 🗁 Why Docker Networking Is Important

Consider a three-tier application:

```mermaid
flowchart TD
    A[User Browser] --> B[Frontend Container]
    B --> C[Backend Container]
    C --> D[Database Container]
```

Each component runs independently but communicates through a network.

Docker networking provides:

* Container-to-container communication.
* Container-to-host communication.
* External network connectivity.
* Network isolation.
* Service discovery.
* Port publishing.
* Communication between containers on different hosts through suitable network technologies.

# 🗁 Docker Network Architecture

Docker Engine provides network management through its networking subsystem.

The architecture includes:

| Component | Responsibility |
|---|---|
| Docker Engine | Manages containers and networks |
| Network driver | Implements network connectivity |
| Linux bridge | Connects containers on a bridge network |
| Virtual Ethernet pair | Connects container network namespaces to host networking |
| Network namespace | Provides isolated network interfaces and routing |
| IP address | Identifies a container on a network |
| Port mapping | Exposes container ports through the host |

Docker uses the Container Network Model (CNM), which defines how network drivers connect container endpoints to networks.

# 🗁 Container Network Isolation

Containers generally have their own network namespaces.

A network namespace provides an isolated networking environment containing resources such as:

* Network interfaces.
* IP addresses.
* Routing tables.
* Firewall-related networking configuration.
* Network sockets.

This allows different containers to use independent network configurations.

Inspect a container's network information:

```bash
docker inspect container-name
```

Display network settings:

```bash
docker inspect \
  --format '{{json .NetworkSettings}}' \
  container-name
```

Inspect a container's network namespace from inside the container:

```bash
docker exec container-name ip addr
```

# 🗁 Docker Network Drivers

Docker supports multiple network drivers for different networking requirements.

The main drivers are:

| Driver | Purpose |
|---|---|
| `bridge` | Connects containers on a single Docker host |
| `host` | Shares the host network namespace |
| `none` | Disables normal container networking |
| `overlay` | Connects containers across multiple Docker hosts |
| `ipvlan` | Connects containers through IPvlan interfaces |
| `macvlan` | Assigns containers their own MAC addresses |

Each driver provides different isolation, routing, and connectivity characteristics.

# 🗁 Listing Docker Networks

List available networks:

```bash
docker network ls
```

Example output:

```text
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
b2c3d4e5f6a1   host      host      local
c3d4e5f6a1b2   none      null      local
```

Docker creates three default networks:

* `bridge`
* `host`
* `none`

Additional networks can be created according to application requirements.

# 🗁 Inspecting Docker Networks

Inspect a specific network:

```bash
docker network inspect bridge
```

The output includes:

* Network ID.
* Network name.
* Driver.
* Subnet configuration.
* Gateway address.
* Connected containers.
* Network options.

Display selected network properties:

```bash
docker network inspect \
  --format '{{.Driver}}' \
  bridge
```

List connected container names:

```bash
docker network inspect \
  --format '{{range .Containers}}{{.Name}}{{"\n"}}{{end}}' \
  bridge
```

# 🗁 Creating a Docker Network

Create a user-defined bridge network:

```bash
docker network create app-network
```

Verify it:

```bash
docker network ls
```

Inspect its configuration:

```bash
docker network inspect app-network
```

Docker automatically assigns an available subnet and gateway when they are not explicitly specified.

# 🗁 Connecting a Container to a Network

Start a container on a specific network:

```bash
docker run -d \
  --name web-app \
  --network app-network \
  nginx:latest
```

The container joins `app-network` when it starts.

Connect an existing container:

```bash
docker network connect app-network web-app
```

Disconnect it:

```bash
docker network disconnect app-network web-app
```

A container can connect to multiple Docker networks simultaneously.

This is useful when an application needs to communicate with different network segments.

# 🗁 Container-to-Container Communication

Containers connected to the same user-defined bridge network can communicate with one another.

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network app-network \
  nginx:alpine
```

Start a client container:

```bash
docker run --rm \
  --network app-network \
  curlimages/curl:latest \
  http://backend
```

Docker's embedded DNS resolves the container name `backend` to its network address.

This allows applications to communicate using container or network-alias names instead of hardcoding IP addresses.

# 🗁 Docker Embedded DNS

Docker provides an embedded DNS server for containers connected to user-defined networks.

The embedded DNS server allows containers to resolve:

* Other containers on the same user-defined network.
* Network aliases.
* Service names in supported Docker networking environments.

For example:

```bash
docker run -d \
  --name api \
  --network app-network \
  nginx:alpine
```

Another container can access it using:

```text
http://api
```

The container does not need to know the backend's IP address.

On user-defined networks, Docker commonly provides the embedded DNS resolver at:

```text
127.0.0.11
```

The resolver forwards external DNS queries according to Docker's DNS configuration.

# 🗁 Publishing Container Ports

Containers can expose services to the host through port publishing.

Example:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:latest
```

The syntax is:

```text
-p HOST_PORT:CONTAINER_PORT
```

In this example:

* Host port: `8080`
* Container port: `80`

Access the application through:

```text
http://localhost:8080
```

Publish a port on a specific host IP address:

```bash
docker run -d \
  --name web-server \
  -p 127.0.0.1:8080:80 \
  nginx:latest
```

This binds the published port to the host's loopback interface.

Publish multiple ports:

```bash
docker run -d \
  --name application \
  -p 8080:80 \
  -p 8443:443 \
  nginx:latest
```

# 🗁 EXPOSE vs Port Publishing

The `EXPOSE` instruction in a Dockerfile documents the ports an application is expected to use.

Example:

```dockerfile
FROM nginx:alpine

EXPOSE 80
```

`EXPOSE` does not automatically publish a container port to the host.

To publish the port, use:

```bash
docker run -d -p 8080:80 nginx:alpine
```

| Feature | EXPOSE | `-p` |
|---|---|---|
| Purpose | Documents container port | Publishes container port |
| Host access | Not created automatically | Configured |
| Dockerfile support | Yes | No, specified at runtime |
| Network behavior | Metadata/documentation | Port forwarding or equivalent publishing |

# 🗁 Docker Network Subnets

Docker networks use IP subnets to assign addresses to containers.

Inspect a network:

```bash
docker network inspect bridge
```

Example network configuration:

```json
{
  "Subnet": "172.18.0.0/16",
  "Gateway": "172.18.0.1"
}
```

Create a network with a specific subnet:

```bash
docker network create \
  --subnet 172.20.0.0/16 \
  custom-network
```

Specify a gateway:

```bash
docker network create \
  --subnet 172.21.0.0/16 \
  --gateway 172.21.0.1 \
  custom-network
```

Choose address ranges that do not conflict with existing host, VPN, cloud, or organizational networks.

# 🗁 Assigning Static Container IP Addresses

A container can receive a specific IP address when connected to a user-defined network with an appropriate subnet.

Create a network:

```bash
docker network create \
  --subnet 172.22.0.0/16 \
  app-network
```

Start a container with a static IP:

```bash
docker run -d \
  --name backend \
  --network app-network \
  --ip 172.22.0.10 \
  nginx:alpine
```

Verify its IP address:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  backend
```

Static IP assignments can be useful in specific integration scenarios, but service names and DNS-based discovery are generally more flexible for application communication.

# 🗁 Default Bridge vs User-Defined Bridge

Docker provides a default bridge network and supports creating custom bridge networks.

| Feature | Default Bridge | User-Defined Bridge |
|---|---|---|
| Created automatically | Yes | No |
| Container DNS discovery | Limited | Built-in |
| Network isolation | Shared default network | Separate network |
| Configuration | Limited | Flexible |
| Network aliases | Not supported in the same way | Supported |
| Recommended usage | Basic or legacy scenarios | Most single-host applications |

User-defined bridge networks are generally preferred for application deployments.

# 🗁 Docker Network Isolation

Separate Docker networks can isolate application components.

For example:

```mermaid
flowchart TD
    A[Frontend Container] --> B[Frontend Network]
    B --> C[Backend Container]
    C --> D[Backend Network]
    D --> E[Database Container]
```

Create two networks:

```bash
docker network create frontend-network
docker network create backend-network
```

Start the backend:

```bash
docker run -d \
  --name backend \
  --network backend-network \
  nginx:alpine
```

Start the database:

```bash
docker run -d \
  --name database \
  --network backend-network \
  alpine:latest \
  sleep infinity
```

Start the frontend:

```bash
docker run -d \
  --name frontend \
  --network frontend-network \
  nginx:alpine
```

The frontend cannot directly resolve or communicate with backend containers through these isolated networks.

A container that must connect to both networks can be attached to both:

```bash
docker network connect frontend-network backend
```

This example demonstrates network segmentation. A production architecture should also enforce application-level access controls and appropriate network policies.

# 🗁 Host Network Driver

The host network driver removes the normal network namespace isolation for the container by sharing the host's network namespace.

Example:

```bash
docker run -d \
  --name host-nginx \
  --network host \
  nginx:latest
```

The application uses the host's network interfaces directly.

In host networking mode:

* Container ports are not isolated from host ports.
* Port publishing options such as `-p` are ignored.
* Port conflicts can occur with host services.
* Network namespace isolation is reduced.

Host networking is useful in specific performance-sensitive or network-integration scenarios.

# 🗁 None Network Driver

The `none` driver disables normal container networking.

Example:

```bash
docker run -d \
  --name isolated-container \
  --network none \
  alpine:latest \
  sleep infinity
```

Inspect interfaces:

```bash
docker exec isolated-container ip addr
```

The container has loopback networking but no normal external Docker network connection.

This is useful for highly isolated workloads or custom networking configurations.

# 🗁 Overlay Network Overview

Overlay networking connects containers across multiple Docker hosts.

It is commonly associated with Docker Swarm services.

```mermaid
flowchart TD
    A[Docker Host 1] --> B[Overlay Network]
    C[Docker Host 2] --> B
    B --> D[Container A]
    B --> E[Container B]
```

Create an overlay network in a Swarm environment:

```bash
docker network create \
  --driver overlay \
  app-overlay
```

Overlay networking supports communication between services across participating hosts.

Its operation requires appropriate Swarm configuration and network connectivity between nodes.

# 🗁 Docker Network Troubleshooting Commands

List networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect app-network
```

Inspect container networking:

```bash
docker inspect container-name
```

Check container IP addresses:

```bash
docker exec container-name ip addr
```

Inspect routing:

```bash
docker exec container-name ip route
```

Test connectivity:

```bash
docker exec container-name ping another-container
```

Test HTTP connectivity:

```bash
docker exec container-name \
  wget -qO- http://another-container
```

Check listening ports:

```bash
docker exec container-name ss -tuln
```

The required diagnostic utilities may not be installed in minimal container images.

# 🗁 Docker Network Best Practices

* Use user-defined bridge networks for most single-host applications.
* Separate application tiers using different networks where appropriate.
* Use service names and DNS instead of hardcoded container IP addresses.
* Publish only the ports that must be accessible outside the Docker network.
* Bind published ports to specific host interfaces when appropriate.
* Avoid unnecessary use of host networking.
* Choose non-conflicting IP subnets.
* Use network aliases for stable service discovery.
* Avoid connecting unrelated containers to the same network.
* Understand the security implications of connecting containers to multiple networks.
* Use overlay networks when multi-host connectivity is required.
* Combine network isolation with application authentication and authorization.

# 🗁 Practical Example: Three-Tier Docker Application

Create an application network:

```bash
docker network create application-network
```

Start a PostgreSQL database:

```bash
docker volume create postgres-data

docker run -d \
  --name database \
  --network application-network \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=appdb \
  -v postgres-data:/var/lib/postgresql/data \
  postgres:17
```

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network application-network \
  nginx:alpine
```

Start a frontend container with a published port:

```bash
docker run -d \
  --name frontend \
  --network application-network \
  -p 8080:80 \
  nginx:alpine
```

Inspect the network:

```bash
docker network inspect application-network
```

Verify that all three containers are connected.

The frontend can be accessed through:

```text
http://localhost:8080
```

The containers share an application network and can resolve one another by container name.

This is a networking demonstration. A complete production application would additionally require actual frontend and backend services, database connectivity configuration, and appropriate access controls.

# 🗁 Summary

Docker networking enables isolated containers to communicate with one another, the host, and external systems.

Key concepts:

* Docker uses network namespaces to isolate container networking.
* Network drivers define how containers connect.
* The default bridge and user-defined bridge serve different use cases.
* User-defined bridge networks provide embedded DNS-based service discovery.
* Port publishing exposes container services through host ports.
* Subnets and gateways define container network addressing.
* Host networking shares the host network namespace.
* None networking disables normal container networking.
* Overlay networking supports multi-host communication in suitable environments.
* Network isolation improves application architecture and security.

Understanding Docker network fundamentals is essential before working with bridge networking, host networking, service discovery, and container-to-container communication.

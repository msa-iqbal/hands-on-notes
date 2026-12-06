# Docker Compose Networks

Docker Compose networks define how containers communicate with one another and with external systems.

In a multi-container application, services often need controlled communication paths.

For example:

* A frontend communicates with a backend API.
* A backend communicates with a database.
* A worker communicates with a message broker.
* A reverse proxy communicates with multiple application services.

Docker Compose simplifies network management by allowing networks to be declared directly in `compose.yaml`.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network

  backend:
    image: node:22-alpine
    networks:
      - frontend-network
      - backend-network

  database:
    image: postgres:17
    networks:
      - backend-network

networks:
  frontend-network:
    driver: bridge

  backend-network:
    driver: bridge
```

The frontend and backend share one network, while the backend and database share another.

This creates basic network segmentation between application components.

# 🗁 Default Network

When a Compose application starts without explicitly declaring networks, Compose creates a default network.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine

  backend:
    image: node:22-alpine

  database:
    image: postgres:17
```

Compose automatically creates a network associated with the project.

Its name normally follows this pattern:

```text
project-name_default
```

All services without explicit network assignments are connected to this default network.

Services can communicate using their service names:

```text
frontend
backend
database
```

For example, the backend can connect to PostgreSQL using:

```text
database:5432
```

The default network is sufficient for many small applications.

# 🗁 Declaring Custom Networks

Custom networks provide more control over service communication.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network

  backend:
    image: node:22-alpine
    networks:
      - frontend-network
      - backend-network

  database:
    image: postgres:17
    networks:
      - backend-network

networks:
  frontend-network:
    driver: bridge

  backend-network:
    driver: bridge
```

The `networks` section at the top level declares network resources.

The `networks` property inside each service connects that service to one or more declared networks.

A service connected to multiple networks can communicate with containers on each of those networks.

# 🗁 Bridge Network

The `bridge` driver is commonly used for Docker networks on a single host.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

Bridge networks provide:

* Container-to-container communication.
* Network isolation from unrelated bridge networks.
* Automatic service-name DNS resolution on user-defined networks.
* Host port publishing when external access is required.

Compose normally uses user-defined bridge networks for its applications.

# 🗁 Internal Networks

The `internal` property creates an internally isolated network.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    networks:
      - internal-network

  database:
    image: postgres:17
    networks:
      - internal-network

networks:
  internal-network:
    driver: bridge
    internal: true
```

An internal network restricts external connectivity through that network.

It is useful for database networks and other private application components.

However, a service connected to both an internal network and an external-capable network may still communicate externally through the latter.

Network isolation should therefore be evaluated across all network attachments.

# 🗁 Network Segmentation

Network segmentation divides an application into separate communication zones.

Consider a three-tier application:

```text
Internet
   |
   v
Reverse Proxy
   |
   v
Application API
   |
   v
Database
```

A Compose configuration can implement this architecture:

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - public-network

  api:
    image: my-api:1.0
    networks:
      - public-network
      - private-network

  database:
    image: postgres:17
    networks:
      - private-network

networks:
  public-network:
    driver: bridge

  private-network:
    driver: bridge
    internal: true
```

The resulting communication model is:

| Service | Public Network | Private Network |
|---|---|---|
| Proxy | Yes | No |
| API | Yes | Yes |
| Database | No | Yes |

The database is not directly attached to the public network.

This reduces unnecessary network exposure and limits communication paths.

# 🗁 Service Discovery and DNS

Docker Compose provides automatic DNS-based service discovery on its networks.

Example:

```yaml
services:
  api:
    image: nginx:alpine
    networks:
      - app-network

  database:
    image: postgres:17
    networks:
      - app-network

networks:
  app-network:
```

The API can resolve the database using:

```text
database
```

A database connection string might look like:

```text
postgresql://appuser:password@database:5432/appdb
```

The service name is used instead of a hardcoded container IP address.

This is important because container IP addresses can change when containers are recreated.

When a service has multiple replicas, Docker DNS can return addresses associated with its available containers. The exact distribution behavior should not be treated as a substitute for a dedicated production load balancer.

# 🗁 Network Aliases

Network aliases provide additional DNS names for services.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    networks:
      app-network:
        aliases:
          - api
          - internal-api

networks:
  app-network:
```

Other containers connected to `app-network` can resolve the service using its service name or configured aliases.

Aliases are scoped to the network where they are declared.

They are useful when:

* Multiple applications use a common service hostname.
* A service needs an alternative DNS name.
* A replacement service must provide an existing network name.

# 🗁 Static IP Addresses

Compose supports explicit IP address configuration through IPAM.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    networks:
      app-network:
        ipv4_address: 172.30.0.10

networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

The network subnet must be compatible with the configured static address.

Static container IP addresses are generally unnecessary when service-name DNS is available.

Use them only when an application or external integration requires fixed addressing.

# 🗁 IP Address Management

IPAM controls network address allocation.

Example:

```yaml
networks:
  app-network:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.30.0.0/24
          gateway: 172.30.0.1
```

Important IPAM properties include:

| Property | Purpose |
|---|---|
| `driver` | Selects the IPAM driver |
| `config` | Defines address allocation configuration |
| `subnet` | Defines the network address range |
| `gateway` | Defines the network gateway |
| `ip_range` | Defines the container address allocation range |
| `auxiliary_addresses` | Reserves specific addresses |

Example with an allocation range:

```yaml
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.30.0.0/24
          ip_range: 172.30.0.128/25
          gateway: 172.30.0.1
```

Choose subnets carefully to avoid overlapping with host, VPN, corporate, or other Docker networks.

# 🗁 External Networks

An external network is created outside the current Compose project and reused by Compose services.

Create a network manually:

```bash
docker network create shared-network
```

Reference it in `compose.yaml`:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - shared-network

networks:
  shared-network:
    external: true
```

Compose will use the existing network rather than creating and managing it as a project-owned network.

An external network must already exist.

Compose does not remove external networks when running:

```bash
docker compose down
```

This is useful when multiple Compose projects need to communicate through a shared network.

# 🗁 External Network Names

The `name` property can specify the actual Docker network name.

Example:

```yaml
networks:
  app-network:
    name: shared-application-network
```

Unlike the default project-scoped naming behavior, the specified name is used directly.

For an existing external network:

```yaml
networks:
  app-network:
    name: shared-application-network
    external: true
```

Here, `app-network` is the logical name used inside the Compose file, while `shared-application-network` is the actual Docker network name.

# 🗁 Host Network

The host network driver allows a container to share the host's network namespace on supported platforms.

Example:

```yaml
services:
  monitoring:
    image: your-monitoring-image
    network_mode: host
```

With host networking:

* The container shares the host network stack.
* Container port publishing is not used.
* The application binds directly to host network interfaces.
* Port conflicts can occur with host applications.

Host networking has platform-specific behavior. On Linux it provides native host network namespace sharing; Docker Desktop support has additional requirements and limitations.

Do not combine `network_mode` with a service-level `networks` declaration.

# 🗁 Container Network Mode

A service can use another container's network namespace.

Example:

```yaml
services:
  application:
    image: nginx:alpine

  network-inspector:
    image: alpine:latest
    network_mode: "service:application"
```

The second service shares the network namespace of the `application` service.

This means both containers share:

* Network interfaces.
* IP addresses.
* Listening ports.
* Loopback networking.

This is useful for certain sidecar-style configurations.

A service using `network_mode` cannot also declare its own `networks` property.

# 🗁 No Network Mode

The `none` network mode disables normal container networking.

Example:

```yaml
services:
  isolated-task:
    image: alpine:latest
    command: ["sleep", "infinity"]
    network_mode: none
```

The container has no normal external or inter-container network connectivity.

This is useful for isolated tasks that do not require network access.

# 🗁 Network Driver Options

Compose supports driver-specific network options through `driver_opts`.

Example:

```yaml
networks:
  app-network:
    driver: bridge
    driver_opts:
      com.docker.network.bridge.name: app-bridge
```

Driver options vary according to the selected network driver.

They are useful for advanced network configuration and integration with host networking.

# 🗁 Network Labels

Labels attach metadata to Docker networks.

Example:

```yaml
networks:
  app-network:
    labels:
      environment: production
      application: ecommerce
      managed-by: docker-compose
```

Inspect network labels:

```bash
docker network inspect project_app-network
```

Labels are useful for automation, monitoring, resource identification, and infrastructure management.

# 🗁 Network Commands

Docker Compose and Docker CLI provide commands for network inspection and management.

List Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect project_app-network
```

Display Compose application services:

```bash
docker compose ps
```

Inspect a service container:

```bash
docker inspect "$(docker compose ps -q backend)"
```

Display network-related container details:

```bash
docker inspect \
  --format '{{json .NetworkSettings.Networks}}' \
  "$(docker compose ps -q backend)"
```

Create a Docker network:

```bash
docker network create app-network
```

Remove a Docker network:

```bash
docker network rm app-network
```

Remove unused networks:

```bash
docker network prune
```

Disconnect a container from a network:

```bash
docker network disconnect app-network container-name
```

Connect a container to a network:

```bash
docker network connect app-network container-name
```

These manual Docker network operations are useful for troubleshooting, but Compose should generally remain the source of truth for networks defined in the Compose application.

# 🗁 Troubleshooting Network Connectivity

Network connectivity problems can result from incorrect service names, network assignments, ports, DNS resolution, or application binding.

**Problem: Service cannot resolve another service**

Check whether both services share a network:

```bash
docker network inspect project_app-network
```

Check DNS resolution from a container:

```bash
docker compose exec backend getent hosts database
```

The diagnostic utility may not be installed in every image.

**Problem: Connection refused**

Possible causes:

* The destination service is not running.
* The application is not listening on the expected port.
* The application is listening only on `127.0.0.1` inside its container.
* The destination port is incorrect.

Inspect listening sockets:

```bash
docker compose exec backend ss -lnt
```

The `ss` utility may need to be installed separately.

Applications that need to accept connections from other containers should generally bind to `0.0.0.0` inside the container.

**Problem: Cannot access the application from the host**

Inspect port publishing:

```bash
docker compose ps
```

Verify the Compose configuration:

```bash
docker compose config
```

Confirm that the service defines the correct `ports` mapping.

**Problem: Network creation fails**

Inspect available networks:

```bash
docker network ls
```

Check whether the configured subnet overlaps with another network.

Inspect existing address allocations:

```bash
docker network inspect bridge
```

# 🗁 Practical Lab: Network Segmentation

Create a three-tier application network with:

* Nginx reverse proxy.
* Backend API.
* PostgreSQL database.
* Public-facing network.
* Private database network.

**Step 1: Create the project directory**

```bash
mkdir compose-network-lab
cd compose-network-lab
```

**Step 2: Create `compose.yaml`**

```yaml
name: compose-network-lab

services:
  proxy:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - backend
    networks:
      - public-network

  backend:
    image: nginx:alpine
    expose:
      - "80"
    networks:
      - public-network
      - private-network

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: local-password
      POSTGRES_DB: appdb
    volumes:
      - database-data:/var/lib/postgresql/data
    networks:
      - private-network

networks:
  public-network:
    driver: bridge

  private-network:
    driver: bridge
    internal: true

volumes:
  database-data:
```

**Step 3: Start the application**

```bash
docker compose up -d
```

**Step 4: Inspect the networks**

```bash
docker network ls
```

**Step 5: Inspect the public network**

```bash
docker network inspect compose-network-lab_public-network
```

**Step 6: Inspect the private network**

```bash
docker network inspect compose-network-lab_private-network
```

**Step 7: Verify service connectivity**

Inspect the backend container:

```bash
docker compose exec backend hostname
```

Inspect database DNS resolution from the backend:

```bash
docker compose exec backend getent hosts database
```

The backend and database share the private network, so the database hostname should resolve.

**Step 8: Inspect network attachments**

```bash
docker inspect \
  "$(docker compose ps -q backend)" \
  --format '{{json .NetworkSettings.Networks}}'
```

The backend should be connected to both networks.

**Step 9: Clean up**

```bash
docker compose down
```

Remove the persistent database volume:

```bash
docker compose down -v
```

# 🗁 Best Practices

* Use the default network for simple applications.
* Create custom networks when communication boundaries are needed.
* Separate public-facing and internal services.
* Use service names instead of hardcoded container IP addresses.
* Avoid exposing database ports unless external access is required.
* Use `internal: true` for appropriate private network segments.
* Avoid unnecessary static IP assignments.
* Plan IP address ranges to prevent subnet conflicts.
* Use external networks only when sharing networks across projects.
* Avoid host networking unless the application requires it.
* Use network aliases only when they provide a clear benefit.
* Inspect network attachments during troubleshooting.
* Remember that containers must share a network to communicate directly through Docker networking.
* Treat network segmentation as one layer of security, not a complete security boundary.

# 🗁 Summary

Docker Compose networks control communication between application services.

Important concepts include:

* Default and custom networks.
* Bridge networking.
* Internal network isolation.
* Service discovery and DNS.
* Network aliases.
* Static IP addressing and IPAM.
* External networks.
* Host and container network modes.
* Network driver options and labels.
* Network inspection and troubleshooting.
* Multi-tier network segmentation.

A well-designed network architecture improves application connectivity, isolation, maintainability, and security.

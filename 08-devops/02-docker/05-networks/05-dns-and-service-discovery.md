# Docker DNS and Service Discovery

Docker DNS and service discovery allow containers to locate and communicate with other containers using names instead of manually configured IP addresses.

In containerized applications, containers are frequently created, removed, restarted, and replaced. Their IP addresses can change during these operations.

Relying on fixed IP addresses makes application communication difficult to maintain.

Docker provides an embedded DNS service for containers connected to user-defined networks. This allows applications to discover other containers through container names and network aliases.

Service discovery is especially important in microservices architectures, where multiple services communicate dynamically.

# 🗁 What Is DNS?

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses.

For example:

```text
example.com → 93.184.216.34
```

Without DNS, applications would need to communicate using IP addresses directly.

DNS provides a naming system that makes network communication easier to manage.

In Docker, DNS can resolve names of containers and services connected to supported Docker networks.

# 🗁 What Is Service Discovery?

Service discovery is the process of identifying available services and determining how to communicate with them.

In a distributed application, different services need to locate one another.

For example:

* A frontend needs to locate a backend API.
* A backend needs to locate a database.
* An authentication service needs to locate a user service.
* A monitoring service needs to locate application endpoints.

Instead of hardcoding IP addresses, applications use service names.

```mermaid id="q7m2xv"
flowchart TD
    A[Frontend]
    B[Backend API]
    C[Database]
    D[Authentication Service]
    A -->|backend| B
    B -->|database| C
    A -->|auth| D
```

Docker DNS provides basic service discovery within Docker networks.

# 🗁 Docker Embedded DNS

Docker provides an embedded DNS server for containers connected to user-defined networks.

The embedded DNS resolver is commonly available at:

```text
127.0.0.11
```

It resolves container names and network aliases for containers connected to the same user-defined network.

For example:

```bash
docker network create app-network
```

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network app-network \
  nginx:alpine
```

Start a client:

```bash
docker run --rm \
  --network app-network \
  alpine:latest \
  nslookup backend
```

Docker resolves `backend` to the backend container's IP address on that network.

The client can then communicate using:

```text
http://backend
```

# 🗁 How Docker DNS Works

When an application requests a hostname, the container's DNS resolver sends a query to its configured DNS server.

For a name associated with a Docker network, Docker's embedded DNS service resolves the name to the appropriate container or service address.

For external domain names, Docker's embedded DNS server forwards queries to configured upstream DNS servers.

```mermaid id="u2x8ka"
flowchart TD
    A[Application in Container]
    B[Container DNS Resolver]
    C[Docker Embedded DNS]
    D[Docker Network Records]
    E[Upstream DNS Server]
    F[Resolved IP Address]

    A --> B
    B --> C
    C --> D
    D --> F
    C --> E
    E --> F
```

The exact resolution behavior depends on the network driver, Docker platform, and DNS configuration.

# 🗁 Inspecting Container DNS Configuration

Inspect a container's resolver configuration:

```bash
docker exec container-name cat /etc/resolv.conf
```

A container connected to a user-defined Docker network commonly shows:

```text
nameserver 127.0.0.11
options ndots:0
```

The embedded resolver handles Docker network name resolution and forwards external queries when appropriate.

Inspect the DNS configuration of a running container:

```bash
docker exec backend cat /etc/resolv.conf
```

This helps identify which DNS resolver the container uses.

# 🗁 Container Name Resolution

Docker allows containers on the same user-defined bridge network to discover one another by container name.

Create a network:

```bash
docker network create backend-network
```

Start a database container:

```bash
docker run -d \
  --name database \
  --network backend-network \
  postgres:17
```

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network backend-network \
  nginx:alpine
```

Test database name resolution:

```bash
docker exec backend nslookup database
```

The result should contain the database container's IP address.

The backend can use the database hostname:

```text
database:5432
```

This is more maintainable than configuring a fixed IP address.

# 🗁 Network Aliases

A network alias provides an additional DNS name for a container on a particular network.

Aliases allow applications to use logical service names independent of container names.

Example:

```bash
docker run -d \
  --name backend-container \
  --network backend-network \
  --network-alias api \
  nginx:alpine
```

The container can now be discovered using:

```text
backend-container
```

or:

```text
api
```

Test the alias:

```bash
docker run --rm \
  --network backend-network \
  alpine:latest \
  nslookup api
```

# 🗁 Adding Network Aliases to Existing Containers

An additional alias can be configured when connecting a container to another network.

Example:

```bash
docker network connect \
  --alias internal-api \
  backend-network \
  backend-container
```

The container is now discoverable through `internal-api` on that network.

Inspect network configuration:

```bash
docker network inspect backend-network
```

Aliases are network-scoped. An alias configured on one network is not automatically available on every other network connected to the container.

# 🗁 Service Discovery with Docker Compose

Docker Compose provides service discovery for services defined in the same Compose application and connected to the same network.

Consider this Compose file:

```yaml
services:
  backend:
    image: nginx:alpine
    networks:
      - app-network

  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

Start the application:

```bash
docker compose up -d
```

The frontend can resolve the backend using:

```text
backend
```

For example, an application running inside the frontend container can request:

```text
http://backend
```

Docker Compose automatically creates DNS records for service names on shared networks.

This allows services to communicate without manually configuring container IP addresses.

# 🗁 Compose Service Names and Container Names

Docker Compose service names are the recommended identifiers for service-to-service communication.

Example:

```yaml
services:
  api:
    image: nginx:alpine

  database:
    image: postgres:17
```

The API service can access the database using:

```text
database:5432
```

The service name remains the logical identity even when Compose replaces the underlying container.

Container names can be customized, but application configuration should generally use service names rather than generated container names.

# 🗁 Service Discovery Across Multiple Networks

A container can connect to multiple networks and discover services on each network.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network

  backend:
    image: nginx:alpine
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

The resulting architecture is:

```mermaid id="w8p3mj"
flowchart TD
    A[Frontend]
    B[Frontend Network]
    C[Backend]
    D[Backend Network]
    E[Database]

    A --> B
    B --> C
    C --> D
    D --> E
```

The frontend can resolve the backend because both share `frontend-network`.

The backend can resolve the database because both share `backend-network`.

The frontend cannot directly resolve the database through these network memberships.

# 🗁 DNS Configuration for Containers

Docker allows custom DNS servers to be configured for containers.

Use the `--dns` option:

```bash
docker run -d \
  --name application \
  --dns 1.1.1.1 \
  --dns 8.8.8.8 \
  nginx:alpine
```

This configures the specified DNS servers for the container's DNS resolution.

Set a DNS search domain:

```bash
docker run -d \
  --name application \
  --dns-search example.local \
  nginx:alpine
```

Set DNS options:

```bash
docker run -d \
  --name application \
  --dns-opt timeout:2 \
  nginx:alpine
```

These settings can also be configured in Docker Compose.

Example:

```yaml
services:
  application:
    image: nginx:alpine
    dns:
      - 1.1.1.1
      - 8.8.8.8
    dns_search:
      - example.local
    dns_opt:
      - timeout:2
```

For user-defined networks, Docker's embedded resolver remains part of the service-discovery mechanism.

# 🗁 DNS Configuration at Docker Daemon Level

Docker Engine supports daemon-level DNS configuration.

A Linux Docker daemon can be configured through:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "dns": [
    "1.1.1.1",
    "8.8.8.8"
  ]
}
```

Restart Docker after changing daemon configuration:

```bash
sudo systemctl restart docker
```

Daemon-level DNS settings provide defaults for containers that do not specify their own DNS configuration.

Existing containers may need to be recreated to receive updated configuration.

# 🗁 DNS Round-Robin Behavior

When multiple containers share the same service alias on a Docker network, DNS queries can return multiple addresses.

This can provide basic DNS-based distribution across service instances.

For example, start two containers with the same network alias:

```bash
docker run -d \
  --name api-1 \
  --network app-network \
  --network-alias api \
  nginx:alpine
```

```bash
docker run -d \
  --name api-2 \
  --network app-network \
  --network-alias api \
  nginx:alpine
```

Query the alias:

```bash
docker run --rm \
  --network app-network \
  alpine:latest \
  nslookup api
```

The DNS response may contain multiple addresses.

This behavior is not a substitute for a dedicated load balancer or a production service-discovery system. DNS caching and client behavior can affect how addresses are used.

# 🗁 DNS TTL and Caching

DNS records can have a Time to Live (TTL), which indicates how long a DNS response may be cached.

Caching improves performance by reducing repeated DNS queries.

However, caching can create problems when containers are replaced and their IP addresses change.

For example:

1. A client resolves `backend`.
2. The client caches the returned IP address.
3. The backend container is recreated.
4. The backend receives a different IP address.
5. The client continues using the cached address until it refreshes its DNS information.

Applications should use appropriate DNS caching behavior and reconnect when services become unavailable.

Do not assume that every language runtime, DNS library, or application handles DNS updates identically.

# 🗁 External DNS Resolution

Docker's embedded DNS service can also resolve external domain names.

Example:

```bash
docker run --rm \
  --network app-network \
  alpine:latest \
  nslookup example.com
```

Test HTTPS connectivity:

```bash
docker run --rm \
  --network app-network \
  curlimages/curl:latest \
  curl -I https://example.com
```

If external DNS resolution fails, investigate:

* Docker daemon DNS configuration.
* Container resolver configuration.
* Host DNS availability.
* Firewall rules.
* Network routing.
* Upstream DNS server availability.

# 🗁 Internal Docker Networks

Docker supports internal bridge networks that restrict external connectivity through the normal external gateway path.

Create an internal network:

```bash
docker network create \
  --driver bridge \
  --internal \
  internal-network
```

Connect containers:

```bash
docker run -d \
  --name internal-api \
  --network internal-network \
  nginx:alpine
```

Containers on the same internal network can communicate with one another.

However, the network is designed to restrict external connectivity. Host-level access and platform-specific networking behavior should still be considered separately.

Inspect the network:

```bash
docker network inspect internal-network
```

Internal networks are useful for database and backend segments that should not have ordinary external network access.

# 🗁 Service Discovery in Microservices

Microservices architectures contain multiple independently deployed services.

Each service needs a reliable way to locate other services.

A typical architecture might include:

```mermaid id="z1v8qa"
flowchart TD
    A[API Gateway]
    B[User Service]
    C[Order Service]
    D[Payment Service]
    E[User Database]
    F[Order Database]

    A --> B
    A --> C
    C --> D
    B --> E
    C --> F
```

Docker Compose can provide basic service discovery through service names and shared networks.

For larger distributed environments, additional service-discovery technologies may be required, such as:

* Kubernetes Services.
* Consul.
* etcd-based discovery systems.
* Dedicated service registries.
* Cloud-provider service discovery.

Docker's built-in DNS is useful for Docker network environments, but it is not a complete replacement for distributed service registries.

# 🗁 DNS Troubleshooting

Common DNS problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Container name does not resolve | Containers are on different networks | Inspect network membership |
| Service alias does not resolve | Alias not configured on shared network | Inspect network configuration |
| External domain does not resolve | Upstream DNS issue | Test external DNS |
| DNS resolves an outdated IP | Client-side DNS cache | Inspect application caching |
| Compose service cannot resolve another service | No shared network | Review Compose network configuration |
| DNS queries time out | Resolver or network connectivity problem | Inspect resolver and routes |

Useful commands:

Inspect resolver configuration:

```bash
docker exec container-name cat /etc/resolv.conf
```

Resolve a container name:

```bash
docker exec container-name nslookup backend
```

Resolve an external domain:

```bash
docker exec container-name nslookup example.com
```

Inspect network membership:

```bash
docker network inspect app-network
```

Inspect container configuration:

```bash
docker inspect container-name
```

Test connectivity:

```bash
docker exec container-name ping -c 3 backend
```

Test an HTTP service:

```bash
docker exec container-name wget -qO- http://backend
```

Some minimal images do not include diagnostic tools. Use a suitable temporary troubleshooting container when necessary.

# 🗁 Practical Lab: Docker DNS and Service Discovery

This lab demonstrates how Docker resolves container names and network aliases.

**Step 1: Create a Docker network**

```bash
docker network create dns-lab
```

**Step 2: Start a backend container**

```bash
docker run -d \
  --name backend \
  --network dns-lab \
  --network-alias api \
  nginx:alpine
```

**Step 3: Start a database container**

```bash
docker run -d \
  --name database \
  --network dns-lab \
  postgres:17
```

**Step 4: Start a diagnostic client**

```bash
docker run -d \
  --name dns-client \
  --network dns-lab \
  alpine:latest \
  sleep infinity
```

**Step 5: Resolve the backend container**

```bash
docker exec dns-client nslookup backend
```

**Step 6: Resolve the network alias**

```bash
docker exec dns-client nslookup api
```

**Step 7: Resolve the database**

```bash
docker exec dns-client nslookup database
```

**Step 8: Test HTTP communication**

```bash
docker exec dns-client wget -qO- http://api
```

The Nginx welcome page should be returned.

**Step 9: Inspect the network**

```bash
docker network inspect dns-lab
```

**Step 10: Clean up**

```bash
docker rm -f backend database dns-client
docker network rm dns-lab
```

# 🗁 Best Practices

* Use user-defined networks for automatic container-name resolution.
* Use Docker Compose service names for service-to-service communication.
* Prefer DNS names over hardcoded container IP addresses.
* Use network aliases when logical service names are required.
* Keep unrelated services on separate networks.
* Configure custom DNS servers only when necessary.
* Understand the difference between internal Docker DNS and external DNS.
* Account for DNS caching in application code.
* Implement connection retries and appropriate timeouts.
* Use dedicated service-discovery systems for larger distributed environments.
* Avoid assuming DNS round-robin provides full load-balancing functionality.
* Test DNS resolution independently from application connectivity.

# 🗁 Summary

Docker DNS and service discovery allow containers to locate services using names instead of fixed IP addresses.

Important concepts include:

* Domain Name System.
* Service discovery.
* Docker embedded DNS.
* Container-name resolution.
* Network aliases.
* Docker Compose service discovery.
* DNS configuration and upstream resolvers.
* DNS caching and TTL.
* DNS round-robin behavior.
* Internal Docker networks.
* Microservices service discovery.
* DNS troubleshooting.

DNS-based service discovery makes containerized applications more flexible, maintainable, and resilient when containers are recreated or their IP addresses change.

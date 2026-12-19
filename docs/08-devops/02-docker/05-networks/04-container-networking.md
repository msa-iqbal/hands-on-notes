# Docker Container Networking

Docker container networking describes how containers communicate with one another, the Docker host, and external networks.

A container is an isolated execution environment. Its networking configuration determines how it sends and receives network traffic.

Understanding container networking is essential when deploying multi-container applications, microservices, databases, APIs, and distributed systems.

This document focuses on practical container connectivity, network interfaces, IP addressing, routing, port communication, and troubleshooting.

# 🗁 Container Networking Architecture

Docker containers typically use Linux network namespaces to isolate their networking environments.

Each container can have its own:

* Network interfaces.
* IP addresses.
* Routing table.
* DNS resolver configuration.
* Listening ports.
* Network connections.

Docker connects container networking environments through network drivers.

```mermaid
flowchart TD
    A[Docker Host]
    A --> B[Docker Engine]
    B --> C[Docker Network]
    C --> D[Container A]
    C --> E[Container B]
    C --> F[Container C]
    A --> G[External Network]
```

The actual networking implementation depends on the selected driver and Docker platform.

# 🗁 Network Namespace

A network namespace provides an isolated networking environment.

Linux network namespaces isolate network-related resources, including:

* Network devices.
* IPv4 and IPv6 protocol stacks.
* Routing tables.
* Firewall rules.
* Network sockets.
* Network-related configuration.

Docker normally creates a separate network namespace for each container.

Inspect a container:

```bash
docker inspect container-name
```

Inspect its interfaces:

```bash
docker exec container-name ip addr
```

Inspect its routing table:

```bash
docker exec container-name ip route
```

Inspect DNS configuration:

```bash
docker exec container-name cat /etc/resolv.conf
```

These commands help identify the container's networking environment.

# 🗁 Network Interfaces

A network interface provides a connection point for sending and receiving network traffic.

Common Linux network interface names include:

| Interface | Description |
|---|---|
| `lo` | Loopback interface |
| `eth0` | Common container network interface |
| `docker0` | Default Docker bridge on many Linux installations |
| `br-xxxxxxxxxxxx` | User-defined Docker bridge interface |
| `veth` | Virtual Ethernet interface |

Inspect interfaces inside a container:

```bash
docker exec container-name ip link
```

Display IP addresses:

```bash
docker exec container-name ip addr
```

Example output:

```text
1: lo: <LOOPBACK,UP,LOWER_UP>
    inet 127.0.0.1/8

2: eth0@if15: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 172.20.0.2/16
```

The interface `eth0` represents the container's network connection.

# 🗁 Virtual Ethernet Pairs

Docker commonly uses virtual Ethernet pairs, also called veth pairs, to connect container network namespaces to the host networking environment.

A veth pair behaves like a virtual network cable with two connected endpoints.

Typically:

* One endpoint exists inside the container's network namespace.
* The other endpoint exists in the host network namespace.
* The host-side endpoint connects to a bridge or another networking component.

```mermaid
flowchart TD
    A[Container Network Namespace]
    B[Host Network Namespace]
    A --> C[Container eth0]
    C <--> D[Veth Pair]
    D --> E[Host Veth Interface]
    E --> F[Docker Bridge]
```

Inspect host network interfaces:

```bash
ip link
```

Display bridge-connected interfaces:

```bash
bridge link
```

Veth pairs are an important part of traditional Linux bridge-based Docker networking.

# 🗁 IP Addressing in Containers

Containers connected to Docker networks receive IP addresses from the network's configured subnet.

Example:

```text
Network: 172.20.0.0/16
Gateway: 172.20.0.1
Container A: 172.20.0.2
Container B: 172.20.0.3
```

Inspect a container's IP address:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  container-name
```

Display all network addresses:

```bash
docker inspect container-name
```

IP addresses can change when containers are recreated or reconnected to networks.

Applications should generally use DNS-based service discovery instead of relying on container IP addresses.

# 🗁 Private IP Address Ranges

Docker bridge networks commonly use private IPv4 address ranges.

The three traditional private IPv4 ranges are:

| Range | CIDR | Address Space |
|---|---|---|
| Class A private | `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` |
| Class B private | `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` |
| Class C private | `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` |

Example Docker network:

```bash
docker network create \
  --subnet 172.30.0.0/16 \
  app-network
```

Avoid overlapping these ranges with existing LAN, VPN, cloud, or corporate networks.

# 🗁 Container Routing

Routing determines where network packets should be sent.

A container connected to a bridge network typically has:

* A directly connected route for its Docker subnet.
* A default route through the network gateway.

Inspect routing:

```bash
docker exec container-name ip route
```

Example:

```text
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 scope link
```

The default route directs traffic for destinations outside the directly connected subnet through the gateway.

# 🗁 Container-to-Container Communication

Containers connected to the same user-defined bridge network can communicate directly.

Create a network:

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

Start a client container:

```bash
docker run -d \
  --name client \
  --network app-network \
  alpine:latest \
  sleep infinity
```

Test connectivity:

```bash
docker exec client wget -qO- http://backend
```

Docker's embedded DNS resolves `backend` to its container IP address.

This makes service names more reliable than manually configured IP addresses.

# 🗁 Container-to-Host Communication

Containers sometimes need to access services running directly on the Docker host.

The connection method depends on the operating system and Docker networking configuration.

On native Linux with bridge networking, the Docker bridge gateway can often be used to reach services listening on the host's bridge-accessible addresses.

Inspect the container's default gateway:

```bash
docker exec container-name ip route
```

Example:

```text
default via 172.20.0.1 dev eth0
```

The gateway address may provide a route to host services, provided the service listens on an appropriate address and firewall rules allow access.

On Docker Desktop, the special hostname commonly used to reach the host is:

```text
host.docker.internal
```

Example:

```bash
docker run --rm \
  alpine:latest \
  ping -c 3 host.docker.internal
```

For Linux Docker Engine, this hostname can be configured for a container using:

```bash
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  alpine:latest \
  ping -c 3 host.docker.internal
```

The host service must listen on an address reachable from the container. A service bound only to `127.0.0.1` may not be accessible through the bridge gateway.

# 🗁 Container-to-Internet Communication

Containers on a bridge network can usually access external networks through the Docker host.

The typical traffic flow is:

1. The container sends a packet to its default gateway.
2. The Docker bridge forwards traffic toward the host networking stack.
3. Host routing and NAT rules process the packet.
4. The packet leaves through the host's external interface.
5. Return traffic is routed back to the container.

```mermaid
flowchart TD
    A[Container]
    B[Docker Bridge]
    C[Host Network Stack]
    D[NAT / Masquerading]
    E[External Network]
    A --> B
    B --> C
    C --> D
    D --> E
```

Test connectivity from a container:

```bash
docker run --rm \
  alpine:latest \
  ping -c 3 1.1.1.1
```

Test DNS resolution:

```bash
docker run --rm \
  alpine:latest \
  nslookup example.com
```

These tests help distinguish basic IP connectivity problems from DNS problems.

# 🗁 Port Mapping and Container Connectivity

A container can listen on a port without publishing that port to the host.

For example, an Nginx container normally listens on port `80`.

Start it with port publishing:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:alpine
```

The mapping is:

```text
Host:8080 → Container:80
```

Access the application:

```text
http://localhost:8080
```

For communication between containers on the same user-defined bridge network, port publishing is generally unnecessary.

The client can access the service through:

```text
http://web:80
```

# 🗁 TCP and UDP Communication

Containers support standard network protocols, including TCP and UDP.

TCP provides reliable, connection-oriented communication.

UDP provides connectionless communication without TCP's built-in delivery guarantees.

Examples of application protocols:

| Protocol | Transport | Common Port |
|---|---|---:|
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| SSH | TCP | 22 |
| DNS | UDP/TCP | 53 |
| PostgreSQL | TCP | 5432 |
| MySQL | TCP | 3306 |

Check listening TCP and UDP sockets:

```bash
docker exec container-name ss -tuln
```

Publish a TCP port:

```bash
docker run -d \
  --name web \
  -p 8080:80/tcp \
  nginx:alpine
```

Publish a UDP port:

```bash
docker run -d \
  --name dns-server \
  -p 5353:53/udp \
  your-dns-image
```

The application inside the container must actually listen on the specified port and protocol.

# 🗁 DNS Resolution Between Containers

Docker provides embedded DNS for containers connected to user-defined networks.

For example:

```bash
docker network create backend-network
```

Start a database:

```bash
docker run -d \
  --name database \
  --network backend-network \
  postgres:17
```

Start a client:

```bash
docker run --rm \
  --network backend-network \
  alpine:latest \
  nslookup database
```

The DNS resolver returns the address associated with the database container on that network.

Applications can use:

```text
database:5432
```

instead of hardcoding an IP address.

# 🗁 Network Aliases

Network aliases provide additional names for containers on a specific network.

Example:

```bash
docker run -d \
  --name backend \
  --network backend-network \
  --network-alias api \
  nginx:alpine
```

A client connected to the same network can access the service using:

```text
http://api
```

Aliases are particularly useful when the logical service name differs from the container name.

# 🗁 Network Segmentation

Network segmentation divides an application into separate network segments.

For example, a three-tier application can use:

* Frontend network.
* Backend network.
* Database network.

```mermaid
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

Create the networks:

```bash
docker network create frontend-network
docker network create backend-network
```

Start the database:

```bash
docker run -d \
  --name database \
  --network backend-network \
  postgres:17
```

Start the backend:

```bash
docker run -d \
  --name backend \
  --network backend-network \
  nginx:alpine
```

Connect the backend to the frontend network:

```bash
docker network connect frontend-network backend
```

Start the frontend:

```bash
docker run -d \
  --name frontend \
  --network frontend-network \
  -p 8080:80 \
  nginx:alpine
```

This structure separates the frontend network from the database network.

The backend acts as the component connected to both networks.

Network segmentation reduces unnecessary connectivity, but it should be combined with application authentication and other security controls.

# 🗁 Container Network Inspection

Docker provides several commands for inspecting container networking.

Inspect all container configuration:

```bash
docker inspect container-name
```

Display network mode:

```bash
docker inspect \
  --format '{{.HostConfig.NetworkMode}}' \
  container-name
```

Display connected network names:

```bash
docker inspect \
  --format '{{range $name, $config := .NetworkSettings.Networks}}{{$name}}{{"\n"}}{{end}}' \
  container-name
```

Display container IP addresses:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{"\n"}}{{end}}' \
  container-name
```

Inspect a network:

```bash
docker network inspect network-name
```

These commands are useful for verifying network membership, addressing, and configuration.

# 🗁 Network Connectivity Testing

Different tools test different aspects of network connectivity.

**Ping**

Tests basic IP reachability using ICMP:

```bash
docker exec container-name ping -c 4 172.20.0.2
```

**Curl**

Tests HTTP or HTTPS communication:

```bash
docker exec container-name curl -I http://backend
```

**Wget**

Tests HTTP communication when curl is unavailable:

```bash
docker exec container-name wget -qO- http://backend
```

**Nslookup**

Tests DNS resolution:

```bash
docker exec container-name nslookup backend
```

**Netcat**

Tests TCP connectivity to a specific port:

```bash
docker exec container-name nc -zv backend 80
```

Some minimal container images do not include these utilities. Use an appropriate diagnostic image when necessary.

# 🗁 Network Troubleshooting

Common networking problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Container cannot resolve another container | Different networks or DNS issue | Inspect network membership and DNS |
| Connection refused | Application is not listening | Check application process and listening port |
| Connection timeout | Firewall or routing problem | Inspect routes and firewall rules |
| Internet access fails | NAT, routing, or DNS issue | Test IP connectivity and DNS separately |
| Host service inaccessible | Incorrect host address or binding | Check host listener and gateway |
| Published port unavailable | Incorrect mapping or port conflict | Inspect Docker ports and host sockets |
| Container IP changes | Container recreation | Use DNS-based discovery |

Useful commands:

```bash
docker network ls
```

```bash
docker network inspect app-network
```

```bash
docker inspect container-name
```

```bash
docker exec container-name ip addr
```

```bash
docker exec container-name ip route
```

```bash
docker exec container-name cat /etc/resolv.conf
```

```bash
docker logs container-name
```

For host-level diagnostics on Linux:

```bash
ip addr
```

```bash
ip route
```

```bash
sudo ss -tulnp
```

# 🗁 Practical Lab: Test Container Networking

This lab demonstrates communication between containers on a user-defined bridge network.

**Step 1: Create a network**

```bash
docker network create networking-lab
```

**Step 2: Start an Nginx container**

```bash
docker run -d \
  --name lab-web \
  --network networking-lab \
  nginx:alpine
```

**Step 3: Start a client container**

```bash
docker run -d \
  --name lab-client \
  --network networking-lab \
  alpine:latest \
  sleep infinity
```

**Step 4: Inspect the network**

```bash
docker network inspect networking-lab
```

**Step 5: Check the client's IP address**

```bash
docker exec lab-client ip addr
```

**Step 6: Check the client's routing table**

```bash
docker exec lab-client ip route
```

**Step 7: Resolve the web container**

```bash
docker exec lab-client nslookup lab-web
```

**Step 8: Test HTTP communication**

```bash
docker exec lab-client wget -qO- http://lab-web
```

The Nginx welcome page should be returned.

**Step 9: Publish the web service**

The existing container was not started with a published port. Recreate it:

```bash
docker rm -f lab-web
```

```bash
docker run -d \
  --name lab-web \
  --network networking-lab \
  -p 8080:80 \
  nginx:alpine
```

**Step 10: Access the service from the host**

```bash
curl http://localhost:8080
```

**Step 11: Clean up**

```bash
docker rm -f lab-client lab-web
docker network rm networking-lab
```

# 🗁 Best Practices

* Use user-defined bridge networks for single-host application communication.
* Prefer DNS-based service discovery over hardcoded container IP addresses.
* Separate application tiers using network segmentation.
* Publish only the ports that need external access.
* Configure application listening addresses and ports correctly.
* Avoid unnecessary connections between unrelated containers.
* Monitor network configuration and connectivity.
* Use suitable diagnostic tools when troubleshooting.
* Avoid overlapping Docker subnets with existing network ranges.
* Combine network isolation with application-level security.

# 🗁 Summary

Docker container networking provides communication between containers, hosts, and external systems.

Important concepts include:

* Network namespaces and interfaces.
* Virtual Ethernet pairs.
* Container IP addressing and routing.
* Container-to-container communication.
* Container-to-host communication.
* External network access.
* TCP and UDP connectivity.
* DNS-based service discovery.
* Port publishing.
* Network segmentation.
* Connectivity testing and troubleshooting.

Understanding these concepts provides the foundation for designing reliable multi-container applications and managing Docker networking in production environments.

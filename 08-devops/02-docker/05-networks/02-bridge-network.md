# Docker Bridge Network

The Docker bridge network is a networking mechanism that allows containers running on the same Docker host to communicate with one another.

A bridge network creates a virtual network segment on the host. Containers connected to that network can communicate using their assigned IP addresses.

Docker uses Linux bridge technology to implement bridge networking on Linux hosts.

Bridge networking is one of the most common networking configurations for single-host Docker applications.

# 🗁 What Is a Bridge Network?

A bridge is a virtual Layer 2 networking device that connects multiple network interfaces.

In Docker, a bridge network connects container network interfaces through a virtual bridge on the host.

```mermaid
flowchart TD
    A[Docker Host]
    A --> B[Docker Bridge]
    B --> C[Container A]
    B --> D[Container B]
    B --> E[Container C]
    C <--> D
    D <--> E
    C <--> E
```

Each connected container receives an IP address from the network's subnet.

The bridge forwards traffic between connected containers and provides connectivity through the host's networking stack.

# 🗁 How Docker Bridge Networking Works

When a container joins a bridge network, Docker configures its networking environment.

The typical process includes:

1. Docker creates or selects a bridge network.
2. A network namespace provides the container's isolated network environment.
3. Docker creates a virtual Ethernet pair.
4. One end of the virtual Ethernet pair is placed inside the container.
5. The other end is connected to the host-side bridge.
6. Docker assigns an IP address to the container.
7. Routing and firewall rules support the required network communication.

```mermaid
flowchart TD
    A[Docker Engine] --> B[Create Container]
    B --> C[Create Network Namespace]
    C --> D[Create Virtual Ethernet Pair]
    D --> E[Connect Host Interface to Bridge]
    E --> F[Assign Container IP]
    F --> G[Configure Routing]
    G --> H[Container Network Ready]
```

The exact implementation details depend on the Docker platform and networking configuration.

# 🗁 Default Bridge Network

Docker automatically creates a default bridge network named `bridge`.

List Docker networks:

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

Inspect the default bridge:

```bash
docker network inspect bridge
```

The default bridge is suitable for basic container connectivity, but it has limitations compared with user-defined bridge networks.

For example:

* Automatic container-name DNS resolution is not provided in the same way.
* Containers generally need IP addresses or legacy linking mechanisms for discovery.
* Network configuration is less flexible.
* Containers share the same default bridge unless explicitly configured otherwise.

For most application deployments, user-defined bridge networks are preferable.

# 🗁 User-Defined Bridge Network

A user-defined bridge network is a custom bridge network created by the Docker user.

Create one:

```bash
docker network create app-network
```

Verify:

```bash
docker network ls
```

Inspect:

```bash
docker network inspect app-network
```

Docker automatically configures the network with an available subnet and gateway unless custom values are supplied.

Advantages include:

* Automatic DNS-based container discovery.
* Better application isolation.
* Custom subnet and gateway configuration.
* Network aliases.
* Dynamic container connection and disconnection.
* Multiple independent application networks.

# 🗁 Creating a Bridge Network

Create a bridge network explicitly:

```bash
docker network create \
  --driver bridge \
  app-network
```

The `--driver bridge` option selects the bridge network driver.

Inspect the created network:

```bash
docker network inspect app-network
```

Display its driver:

```bash
docker network inspect \
  --format '{{.Driver}}' \
  app-network
```

Expected output:

```text
bridge
```

# 🗁 Creating a Bridge Network with a Custom Subnet

A Docker bridge network can use a manually configured subnet.

Example:

```bash
docker network create \
  --driver bridge \
  --subnet 172.25.0.0/16 \
  app-network
```

Inspect its IPAM configuration:

```bash
docker network inspect \
  --format '{{json .IPAM.Config}}' \
  app-network
```

Example configuration:

```json
[
  {
    "Subnet": "172.25.0.0/16",
    "Gateway": "172.25.0.1"
  }
]
```

IPAM stands for IP Address Management.

Docker IPAM manages IP address allocation for Docker networks.

# 🗁 Configuring a Custom Gateway

A gateway is an address used by containers to reach destinations outside their local network.

Create a bridge network with a custom gateway:

```bash
docker network create \
  --driver bridge \
  --subnet 172.26.0.0/16 \
  --gateway 172.26.0.1 \
  app-network
```

Inspect the network:

```bash
docker network inspect app-network
```

The configured gateway must belong to the specified subnet.

# 🗁 Starting Containers on a Bridge Network

Start an Nginx container:

```bash
docker run -d \
  --name web-server \
  --network app-network \
  nginx:alpine
```

Start another container:

```bash
docker run -d \
  --name api-server \
  --network app-network \
  nginx:alpine
```

Both containers are connected to the same bridge network.

Inspect their network configuration:

```bash
docker network inspect app-network
```

Docker displays the connected containers and their assigned addresses.

# 🗁 Container-to-Container Communication

Containers connected to the same user-defined bridge network can communicate directly.

For example, start a backend service:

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

Docker's embedded DNS resolves `backend` to its container IP address.

This allows applications to use stable service names instead of relying on dynamically assigned IP addresses.

# 🗁 Connecting an Existing Container

A running container can be connected to an existing bridge network.

Example:

```bash
docker run -d \
  --name application \
  nginx:alpine
```

Connect it:

```bash
docker network connect app-network application
```

Inspect its network configuration:

```bash
docker inspect application
```

The container can now communicate with other containers on `app-network`.

# 🗁 Disconnecting a Container

Disconnect a container from a bridge network:

```bash
docker network disconnect app-network application
```

Verify:

```bash
docker network inspect app-network
```

The container remains running unless another operation stops it.

# 🗁 Connecting a Container to Multiple Networks

A container can participate in multiple bridge networks.

Create two networks:

```bash
docker network create frontend-network

docker network create backend-network
```

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network backend-network \
  nginx:alpine
```

Connect it to the frontend network:

```bash
docker network connect frontend-network backend
```

Inspect its network configuration:

```bash
docker inspect backend
```

The container now has connectivity through both networks.

This pattern can be used to connect an application component to separate frontend and backend network segments.

```mermaid
flowchart TD
    A[Frontend Container] --> B[Frontend Network]
    B --> C[Backend Container]
    C --> D[Backend Network]
    D --> E[Database Container]
```

Network membership provides connectivity, but it does not replace application-level authentication or authorization.

# 🗁 Assigning a Static IP Address

A container can receive a specific IP address on a user-defined bridge network.

First, create a network:

```bash
docker network create \
  --driver bridge \
  --subnet 172.27.0.0/16 \
  app-network
```

Start a container with a static IP:

```bash
docker run -d \
  --name backend \
  --network app-network \
  --ip 172.27.0.10 \
  nginx:alpine
```

Verify:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  backend
```

Expected output:

```text
172.27.0.10
```

The requested address must belong to the network subnet and must not already be allocated.

For most applications, DNS-based service discovery is preferable to static container IP assignments.

# 🗁 Network Aliases

Network aliases provide additional names through which containers can be discovered.

Start a container with an alias:

```bash
docker run -d \
  --name backend \
  --network app-network \
  --network-alias api \
  nginx:alpine
```

Another container on the same network can access the service using:

```text
http://api
```

A container can have multiple aliases.

Example:

```bash
docker network connect \
  --alias application-api \
  app-network \
  backend
```

Aliases are useful when applications need logical service names independent of container names.

# 🗁 Bridge Network Port Publishing

Containers on the same bridge network can communicate using their container ports.

However, external clients generally need published ports to access services through the Docker host.

Example:

```bash
docker run -d \
  --name web-server \
  --network app-network \
  -p 8080:80 \
  nginx:alpine
```

The application becomes accessible through:

```text
http://localhost:8080
```

The port mapping follows:

```text
HOST_PORT:CONTAINER_PORT
```

Publish a port on a specific host interface:

```bash
docker run -d \
  --name web-server \
  --network app-network \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

This restricts the published binding to the host's loopback interface.

Port publishing is not required for communication between containers on the same bridge network.

# 🗁 Bridge Network DNS Resolution

User-defined bridge networks provide automatic DNS-based discovery.

Suppose the network contains:

```text
frontend
backend
database
```

A frontend container can resolve:

```text
backend
database
```

A backend container can resolve:

```text
database
```

For example:

```bash
docker run --rm \
  --network app-network \
  alpine:latest \
  nslookup backend
```

The container image must contain the `nslookup` utility.

Docker's embedded DNS resolver handles container-name and network-alias resolution on user-defined networks.

# 🗁 Bridge Network Routing

Containers on a bridge network use their network gateway to reach destinations outside their local subnet.

Inspect the container's routing table:

```bash
docker exec backend ip route
```

Example output:

```text
default via 172.25.0.1 dev eth0
172.25.0.0/16 dev eth0 scope link
```

In this example:

* `172.25.0.0/16` is the directly connected network.
* `172.25.0.1` is the default gateway.
* `eth0` is the container's network interface.

The host's routing, firewall, and NAT configuration determine how traffic reaches external networks.

# 🗁 Inspecting the Linux Bridge

On Linux hosts, Docker bridge networks commonly use Linux bridge devices.

The default bridge is commonly named:

```text
docker0
```

User-defined bridge networks commonly create bridge interfaces with names such as:

```text
br-xxxxxxxxxxxx
```

List bridge interfaces:

```bash
ip link show type bridge
```

Display bridge details:

```bash
bridge link
```

Display bridge forwarding information:

```bash
bridge fdb show
```

List network interfaces:

```bash
ip addr
```

These commands are useful when investigating host-level Docker networking.

The exact bridge interface names and implementation details can differ by platform and configuration.

# 🗁 Bridge Network Configuration Options

Docker supports several bridge driver options.

| Option | Purpose |
|---|---|
| `com.docker.network.bridge.name` | Specifies the host bridge interface name |
| `com.docker.network.bridge.enable_icc` | Controls inter-container communication on the bridge |
| `com.docker.network.bridge.enable_ip_masquerade` | Controls IP masquerading |
| `com.docker.network.bridge.host_binding_ipv4` | Sets the default host IP for published port bindings |
| `com.docker.network.driver.mtu` | Configures the network MTU |

Example:

```bash
docker network create \
  --driver bridge \
  --opt com.docker.network.bridge.name=br-app \
  --opt com.docker.network.driver.mtu=1450 \
  app-network
```

Inspect the resulting network:

```bash
docker network inspect app-network
```

Driver options should be selected according to the host networking environment and application requirements.

# 🗁 Inter-Container Communication

Inter-container communication (ICC) describes communication between containers connected to a bridge network.

For user-defined bridge networks, containers can normally communicate with each other.

The bridge driver also provides the `enable_icc` option.

Example:

```bash
docker network create \
  --driver bridge \
  --opt com.docker.network.bridge.enable_icc=false \
  isolated-network
```

This option changes the bridge's inter-container communication behavior.

It should not be treated as a complete replacement for a properly designed network segmentation and security strategy.

# 🗁 IP Masquerading

IP masquerading allows traffic from containers to use the host's external IP address when communicating outside their Docker network.

Docker commonly uses NAT rules to implement this behavior.

```mermaid
flowchart TD
    A[Container]
    A --> B[Docker Bridge]
    B --> C[Host NAT]
    C --> D[External Network]
    D --> E[Internet]
```

Enable or disable bridge IP masquerading through the driver option.

Example:

```bash
docker network create \
  --driver bridge \
  --opt com.docker.network.bridge.enable_ip_masquerade=true \
  app-network
```

Masquerading is commonly enabled by default for bridge networks.

# 🗁 Removing a Bridge Network

Remove a network:

```bash
docker network rm app-network
```

Docker cannot remove a network while containers remain connected to it.

Disconnect or remove the connected containers first.

List unused networks:

```bash
docker network ls
```

Remove unused networks:

```bash
docker network prune
```

Review the cleanup operation carefully before confirming it.

# 🗁 Bridge Network Troubleshooting

Common problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| Containers cannot communicate | Different networks | Inspect network membership |
| Container name does not resolve | Default bridge or DNS issue | Check network driver and DNS |
| Application inaccessible from host | Port not published | Inspect port mappings |
| Port binding fails | Host port already in use | Check host listening ports |
| Container cannot access internet | Routing, DNS, NAT, or firewall issue | Inspect routes and host rules |
| Static IP assignment fails | Address outside subnet or already allocated | Inspect IPAM configuration |
| Network creation fails | Overlapping subnet | Review existing network ranges |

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

Test DNS:

```bash
docker exec container-name nslookup backend
```

Test HTTP connectivity:

```bash
docker exec container-name wget -qO- http://backend
```

On Linux hosts, inspect firewall and NAT rules using the tools available on the system, such as:

```bash
sudo iptables -t nat -L -n -v
```

Depending on the host configuration, Docker may use iptables or nftables-based firewall integration.

# 🗁 Practical Lab: Create and Test a Bridge Network

This lab demonstrates network creation, container connectivity, DNS resolution, and port publishing.

**Step 1: Create a bridge network**

```bash
docker network create lab-network
```

**Step 2: Start a web container**

```bash
docker run -d \
  --name web \
  --network lab-network \
  nginx:alpine
```

**Step 3: Start a client container**

```bash
docker run -d \
  --name client \
  --network lab-network \
  alpine:latest \
  sleep infinity
```

**Step 4: Test container-name resolution**

```bash
docker exec client nslookup web
```

**Step 5: Test HTTP communication**

```bash
docker exec client wget -qO- http://web
```

The Nginx welcome page should be returned.

**Step 6: Inspect network membership**

```bash
docker network inspect lab-network
```

**Step 7: Publish the web container port**

Connect the existing container to a new published port by recreating it:

```bash
docker rm -f web
```

```bash
docker run -d \
  --name web \
  --network lab-network \
  -p 8080:80 \
  nginx:alpine
```

**Step 8: Access the application**

Open:

```text
http://localhost:8080
```

**Step 9: Clean up**

```bash
docker rm -f client web
docker network rm lab-network
```

# 🗁 Best Practices

* Prefer user-defined bridge networks over the default bridge for application workloads.
* Create separate networks for application tiers when isolation is required.
* Use container names and network aliases for service discovery.
* Avoid depending on dynamically assigned container IP addresses.
* Publish only the ports that external clients need.
* Bind published ports to specific host interfaces when appropriate.
* Avoid overlapping Docker subnets with existing LAN, VPN, and cloud networks.
* Use static IP addresses only when a genuine integration requirement exists.
* Avoid unnecessary multi-network connections.
* Inspect network configuration during troubleshooting.
* Keep Docker Engine and host firewall configurations consistent.
* Combine network isolation with application-level security controls.

# 🗁 Summary

Docker bridge networking connects containers on a single Docker host through a virtual bridge.

Important concepts include:

* Default and user-defined bridge networks.
* Linux bridge interfaces and virtual Ethernet pairs.
* Container IP addressing and subnet configuration.
* Gateway and routing configuration.
* DNS-based container discovery.
* Network aliases and static IP addresses.
* Port publishing and host connectivity.
* IP masquerading and inter-container communication.
* Network inspection, troubleshooting, and cleanup.

User-defined bridge networks provide a flexible foundation for single-host Docker application architectures.

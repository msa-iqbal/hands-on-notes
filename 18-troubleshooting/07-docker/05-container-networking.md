# Docker Container Networking

Docker container networking enables containers to communicate with one another, access external networks, and expose application services to host systems.

Docker provides several network drivers and networking features, including:

* Bridge networks.
* Host networking.
* Overlay networks.
* Macvlan networks.
* IPvlan networks.
* Container-to-container communication.
* Network address translation (NAT).
* Port publishing.
* Embedded DNS and service discovery.

Container networking problems can occur because of incorrect network attachment, IP address conflicts, DNS failures, firewall restrictions, routing problems, invalid network configurations, or application binding issues.

Common symptoms include:

# 🗁

* Containers cannot communicate with each other.
* Containers cannot access the internet.
* DNS names cannot be resolved.
* A container cannot reach a host service.
* Applications cannot connect to backend containers.
* Containers receive unexpected IP addresses.
* Network creation or attachment fails.
* Published ports work locally but not remotely.
* Containers on different networks cannot communicate.
* Network connectivity disappears after container recreation.

Effective troubleshooting requires understanding Docker's network architecture and testing connectivity at each layer.

# 🗁 Understand Docker Networking Architecture

Docker creates isolated network environments for containers.

A container connected to a Docker network receives network configuration such as:

* IP address.
* Subnet.
* Gateway.
* DNS configuration.
* Network interface.
* Routing information.

On Linux, Docker commonly uses network namespaces, virtual Ethernet pairs, bridges, routing, and firewall rules to provide container connectivity.

```mermaid id="9f5m2w"
flowchart TD
    A["External Network"] --> B["Host Network Interface"]
    B --> C["Host Firewall and Routing"]
    C --> D["Docker Networking"]
    D --> E["Docker Bridge"]
    E --> F["Container A"]
    E --> G["Container B"]
    E --> H["Container C"]
    F --> I["Application"]
    G --> J["Application"]
    H --> K["Application"]
```

The exact implementation depends on the network driver, Docker platform, and firewall backend.

# 🗁 Verify Docker Engine Networking

Before troubleshooting individual containers, verify that Docker is running correctly.

Check Docker version:

```bash
docker --version
```

Check Docker Engine:

```bash
docker info
```

Check Docker service status on Linux systems using systemd:

```bash
sudo systemctl status docker
```

Inspect Docker daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Check host network interfaces:

```bash
ip -br address
```

Check host routing:

```bash
ip route
```

Check listening sockets:

```bash
sudo ss -lntp
```

If the Docker daemon is unavailable or its networking initialization fails, resolve that issue before investigating individual containers.

# 🗁 Inspect Existing Docker Networks

List Docker networks:

```bash
docker network ls
```

Example output:

```text
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
b2c3d4e5f6g7   host      host      local
c3d4e5f6g7h8   none      null      local
```

Inspect the default bridge:

```bash
docker network inspect bridge
```

Inspect a specific network:

```bash
docker network inspect my-network
```

Inspect network details such as:

* Network driver.
* Subnet.
* Gateway.
* Attached containers.
* IPAM configuration.
* Network options.

The default Docker networks are:

| Network | Purpose |
|---|---|
| `bridge` | Default bridge networking |
| `host` | Uses the host network namespace on supported platforms |
| `none` | Disables normal external container networking |

User-defined networks provide additional capabilities such as automatic DNS-based container discovery.

# 🗁 Fix Container Not Connected to a Network

A container may fail to communicate because it is not attached to the expected Docker network.

Inspect container networking:

```bash
docker inspect \
  --format '{{json .NetworkSettings.Networks}}' my-container
```

List available networks:

```bash
docker network ls
```

Attach a running container:

```bash
docker network connect my-network my-container
```

Verify the attachment:

```bash
docker network inspect my-network
```

Disconnect a container when necessary:

```bash
docker network disconnect my-network my-container
```

Connect it again:

```bash
docker network connect my-network my-container
```

Ensure that the application is attached to the network required by its dependent services.

# 🗁 Fix Container-to-Container Communication

Containers on the same user-defined bridge network can communicate through their container names or network aliases.

Create a network:

```bash
docker network create app-network
```

Start a backend container:

```bash
docker run -d \
  --name backend \
  --network app-network \
  my-backend:latest
```

Start a frontend container:

```bash
docker run -d \
  --name frontend \
  --network app-network \
  my-frontend:latest
```

The frontend can access the backend using:

```text
http://backend:3000
```

The application must listen on port `3000` inside the backend container.

Test connectivity from the frontend container when suitable diagnostic tools are available:

```bash
docker exec frontend \
  wget -S -O- http://backend:3000/
```

If `wget` is unavailable, use `curl`, `nc`, or a temporary diagnostic container attached to the same network.

Common causes of communication failure:

* Containers are on different networks.
* The backend container is stopped.
* The backend application is not listening.
* The wrong container port is used.
* DNS resolution fails.
* Firewall or network policies block traffic.

# 🗁 Fix Container Communication Across Different Networks

Containers attached to separate user-defined bridge networks are isolated from one another by default.

Example:

```bash
docker network create frontend-network
docker network create backend-network
```

Start containers:

```bash
docker run -d \
  --name frontend \
  --network frontend-network \
  my-frontend:latest
```

```bash
docker run -d \
  --name backend \
  --network backend-network \
  my-backend:latest
```

These containers cannot normally communicate directly through their network membership.

Connect the backend to the frontend network if the architecture requires communication:

```bash
docker network connect frontend-network backend
```

Alternatively, attach both services to a dedicated shared application network.

```bash
docker network create application-network
```

```bash
docker network connect application-network frontend
docker network connect application-network backend
```

Verify network membership:

```bash
docker network inspect application-network
```

Prefer a dedicated shared network instead of attaching every container to every network.

# 🗁 Fix Docker DNS Resolution Problems

Docker provides embedded DNS for containers connected to user-defined networks.

Containers can generally resolve other containers by name on the same user-defined network.

Example:

```bash
docker exec frontend getent hosts backend
```

If the command fails, investigate:

* Whether both containers share a user-defined network.
* Whether the backend container is running.
* Whether the container name or network alias is correct.
* Whether the embedded DNS service is functioning.
* Whether custom DNS settings interfere with resolution.

Inspect resolver configuration:

```bash
docker exec frontend cat /etc/resolv.conf
```

Inspect network membership:

```bash
docker network inspect app-network
```

Test an external hostname:

```bash
docker exec frontend getent hosts example.com
```

If `getent` is unavailable, use an available DNS diagnostic utility.

For a user-defined network, containers normally use Docker's embedded DNS server, commonly represented by `127.0.0.11` inside the container.

Do not assume that manually replacing `/etc/resolv.conf` inside a running container is a persistent solution. Docker manages this configuration.

# 🗁 Fix External Network Access

Containers may fail to access external services even when they can communicate internally.

Test connectivity from the container:

```bash
docker exec frontend \
  wget -S -O- https://example.com
```

Check DNS resolution:

```bash
docker exec frontend getent hosts example.com
```

Check the container's network configuration:

```bash
docker inspect \
  --format '{{json .NetworkSettings.Networks}}' frontend
```

Inspect the host default route:

```bash
ip route
```

Inspect Docker network configuration:

```bash
docker network inspect bridge
```

Potential causes:

* Host internet connectivity failure.
* Incorrect default gateway.
* DNS resolution problems.
* Firewall restrictions.
* Missing NAT configuration.
* Proxy requirements.
* VPN routing conflicts.
* Docker daemon network configuration errors.

If the host has internet access but containers do not, investigate Docker bridge networking, forwarding, NAT, and firewall rules.

# 🗁 Fix Default Gateway Problems

A container needs a valid gateway to communicate with networks outside its local subnet.

Inspect container routes:

```bash
docker exec frontend ip route
```

Example:

```text
default via 172.20.0.1 dev eth0
172.20.0.0/16 dev eth0 proto kernel scope link src 172.20.0.2
```

The default route forwards traffic outside the container's local subnet through the gateway.

Inspect the Docker network:

```bash
docker network inspect app-network
```

Verify:

* Container IP address.
* Network subnet.
* Gateway address.
* Host routing.
* Docker bridge interface.
* IP forwarding.

On Linux, inspect forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Enable IPv4 forwarding temporarily for diagnostic or approved configuration purposes:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

For persistent configuration, use an appropriate system configuration file:

```text
/etc/sysctl.d/99-docker-networking.conf
```

Example:

```ini
net.ipv4.ip_forward=1
```

Apply configuration:

```bash
sudo sysctl --system
```

Docker commonly manages forwarding-related settings. Do not modify host forwarding or routing blindly; verify the current Docker and host network configuration first.

# 🗁 Fix Docker Bridge Network Problems

The bridge driver allows containers to communicate through a virtual bridge.

Inspect the default bridge:

```bash
docker network inspect bridge
```

List host bridge interfaces:

```bash
ip -br link
```

Inspect bridge details:

```bash
ip addr show docker0
```

Check bridge routes:

```bash
ip route
```

Inspect Docker-created bridge interfaces:

```bash
ip -br address | grep docker
```

Potential causes:

* Bridge interface is missing.
* Docker network configuration is invalid.
* Subnet conflicts with the host LAN.
* Firewall rules interfere with forwarding.
* Docker daemon networking initialization failed.
* Another network manager modifies bridge configuration.

For a dedicated application network, create a user-defined bridge:

```bash
docker network create \
  --driver bridge \
  app-network
```

Connect a container:

```bash
docker network connect app-network frontend
```

Verify:

```bash
docker network inspect app-network
```

Avoid manually deleting Docker-managed bridge interfaces.

# 🗁 Fix Docker Subnet and IP Address Conflicts

Docker may assign container IP addresses from a private subnet.

A conflict can occur when the Docker subnet overlaps with:

* Host LAN.
* VPN networks.
* Corporate routes.
* Other Docker networks.
* Cloud network ranges.

Inspect network subnets:

```bash
docker network ls
```

```bash
docker network inspect bridge
```

Inspect host routes:

```bash
ip route
```

Inspect network addresses:

```bash
ip -br address
```

Create a network with an explicit subnet:

```bash
docker network create \
  --driver bridge \
  --subnet 172.30.0.0/24 \
  --gateway 172.30.0.1 \
  app-network
```

Assign a static container IP when required:

```bash
docker run -d \
  --name backend \
  --network app-network \
  --ip 172.30.0.10 \
  my-backend:latest
```

The selected subnet and IP must not overlap with existing networks.

For larger environments, maintain an IP address management plan instead of assigning subnets arbitrarily.

# 🗁 Fix Docker Network Creation Failure

Network creation may fail when the requested subnet overlaps with another network or Docker cannot configure the required networking resources.

Example:

```text
Pool overlaps with other one on this address space
```

Inspect existing networks:

```bash
docker network ls
```

Inspect their configurations:

```bash
docker network inspect bridge
```

Identify the conflicting subnet:

```bash
ip route
```

Create a network using a non-overlapping subnet:

```bash
docker network create \
  --driver bridge \
  --subnet 172.31.0.0/24 \
  app-network
```

If the error persists, inspect Docker daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Do not delete existing networks until their attached containers and dependencies have been identified.

# 🗁 Fix Docker Network Driver Problems

Docker network drivers provide different connectivity models.

Inspect network drivers:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect app-network
```

Common drivers:

| Driver | Purpose |
|---|---|
| `bridge` | Local container networking |
| `host` | Host network namespace on supported platforms |
| `overlay` | Multi-host container networking |
| `macvlan` | Assigns containers distinct MAC addresses |
| `ipvlan` | Provides IP-based network connectivity |
| `none` | Disables normal external networking |

Create a bridge network:

```bash
docker network create \
  --driver bridge \
  app-network
```

Create an overlay network in a Swarm environment:

```bash
docker network create \
  --driver overlay \
  app-overlay
```

An overlay network requires an appropriate Docker Swarm environment.

Do not select a network driver merely to bypass an unexplained connectivity problem. Choose the driver that matches the infrastructure design.

# 🗁 Fix Host Networking Problems

Host networking allows a container to use the host's network namespace on supported Linux environments.

Example:

```bash
docker run -d \
  --name monitoring \
  --network host \
  my-monitoring-app:latest
```

With host networking:

* The container shares the host network namespace.
* Container processes use host network interfaces.
* Published port mappings are not used.
* Host port conflicts can occur directly.
* Network isolation is reduced.

Inspect host interfaces:

```bash
ip -br address
```

Inspect listening ports:

```bash
sudo ss -lntp
```

If an application is expected to listen on port `9090`, verify that it binds to the correct host interface and does not conflict with another service.

Host networking behaves differently on Docker Desktop platforms. Verify platform-specific behavior before relying on Linux host-network assumptions.

# 🗁 Fix Container Network Attachment Errors

A container may fail to connect to a network because of invalid network configuration or unavailable Docker resources.

Inspect the container:

```bash
docker inspect frontend
```

Inspect network state:

```bash
docker network inspect app-network
```

Disconnect and reconnect a container when appropriate:

```bash
docker network disconnect app-network frontend
```

```bash
docker network connect app-network frontend
```

If the network itself is invalid or obsolete, plan a controlled replacement.

Before removing a network:

```bash
docker network inspect app-network
```

Remove it only after confirming that no required containers depend on it:

```bash
docker network rm app-network
```

Recreate it:

```bash
docker network create app-network
```

Reconnect the required containers.

# 🗁 Fix Docker Firewall and Packet Forwarding Problems

Docker networking on Linux commonly depends on packet forwarding, NAT, and firewall rules.

Depending on the installation, Docker may interact with:

* iptables.
* iptables-nft compatibility.
* nftables.
* firewalld.
* UFW.

Inspect firewall rules:

```bash
sudo iptables -L -n -v
```

Inspect NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

Inspect nftables rules:

```bash
sudo nft list ruleset
```

Check IP forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Potential causes:

* Forwarding disabled.
* Firewall blocks traffic between interfaces.
* NAT rules missing or incorrect.
* Custom firewall rules conflict with Docker.
* VPN or security software modifies routing.
* Firewall backend configuration differs from Docker's expectations.

Avoid flushing firewall rules:

```bash
sudo iptables -F
```

This can remove security controls and disrupt existing network connectivity.

Inspect the active firewall architecture and make only the required, persistent changes.

# 🗁 Fix VPN and Docker Routing Conflicts

VPN clients may introduce routes that overlap with Docker network subnets.

Symptoms include:

* Containers lose internet access after VPN connection.
* Internal services become unreachable.
* Container DNS stops resolving.
* Traffic follows an unexpected network interface.

Inspect routing:

```bash
ip route
```

Inspect routing rules:

```bash
ip rule
```

Inspect interfaces:

```bash
ip -br address
```

Inspect Docker subnets:

```bash
docker network inspect bridge
```

Potential solutions:

* Use non-overlapping Docker subnets.
* Correct VPN routing policy.
* Configure appropriate split tunneling.
* Verify VPN DNS settings.
* Review firewall and forwarding rules.
* Coordinate Docker and VPN network allocation.

Avoid changing corporate VPN routes without understanding their intended security and connectivity policies.

# 🗁 Fix Docker Network MTU Problems

An incorrect Maximum Transmission Unit (MTU) can cause connectivity issues, particularly with VPNs, overlays, and networks with reduced packet sizes.

Symptoms may include:

* Small requests succeed but large responses fail.
* HTTPS connections hang.
* Large downloads stop unexpectedly.
* Connections work without VPN but fail with VPN.

Inspect host interfaces:

```bash
ip link
```

Inspect Docker network configuration:

```bash
docker network inspect app-network
```

Inspect interface MTU:

```bash
ip link show docker0
```

Create a network with a specific MTU when required:

```bash
docker network create \
  --driver bridge \
  --opt com.docker.network.driver.mtu=1450 \
  app-network
```

The value `1450` is an example, not a universal recommendation.

Determine the correct MTU from the host, VPN, physical network, and tunnel configuration.

# 🗁 Fix Docker DNS Configuration

Docker allows DNS configuration at the daemon and container levels.

Inspect container resolver configuration:

```bash
docker exec frontend cat /etc/resolv.conf
```

Specify DNS servers for a container:

```bash
docker run -d \
  --name frontend \
  --dns 1.1.1.1 \
  --dns 8.8.8.8 \
  my-frontend:latest
```

For a private network, use DNS servers that can resolve the required internal domains.

A daemon-wide DNS configuration can be placed in:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "dns": [
    "192.168.1.10",
    "1.1.1.1"
  ]
}
```

Restart Docker after changing daemon configuration:

```bash
sudo systemctl restart docker
```

Changing daemon-level DNS settings can affect multiple containers.

Use DNS servers appropriate to the environment. Public DNS servers generally cannot resolve private internal hostnames.

# 🗁 Fix Container Access to Host Services

A container may need to access a service running directly on the Docker host.

For example, a backend container may need to connect to a host-based database.

Do not automatically use:

```text
localhost:5432
```

Inside a container, `localhost` refers to that container.

On Docker Desktop, the special hostname is generally available:

```text
host.docker.internal
```

Example:

```bash
docker run -d \
  --name backend \
  -e DATABASE_HOST=host.docker.internal \
  my-backend:latest
```

On supported Linux Docker Engine environments, configure the host-gateway mapping:

```bash
docker run -d \
  --name backend \
  --add-host=host.docker.internal:host-gateway \
  my-backend:latest
```

Then configure the application to connect to:

```text
host.docker.internal:5432
```

The host service must listen on an interface reachable from the container, and host firewall rules must permit the connection.

Do not expose a host database to every network interface unless required and appropriately secured.

# 🗁 Fix Docker Overlay Network Problems

Overlay networking enables containers on different Docker hosts to communicate through a shared virtual network.

It is commonly used with Docker Swarm.

Inspect Swarm status:

```bash
docker info --format '{{.Swarm.LocalNodeState}}'
```

Inspect overlay networks:

```bash
docker network ls
```

Inspect an overlay network:

```bash
docker network inspect app-overlay
```

Create an overlay network in a Swarm environment:

```bash
docker network create \
  --driver overlay \
  --attachable \
  app-overlay
```

Check:

* Swarm node availability.
* Node-to-node connectivity.
* Overlay network membership.
* Required firewall rules.
* Network encryption configuration.
* Service endpoint attachment.
* Address allocation.

Typical Docker Swarm networking ports include:

| Port | Protocol | Purpose |
|---|---|---|
| `2377` | TCP | Swarm management communication |
| `7946` | TCP and UDP | Node discovery and communication |
| `4789` | UDP | Overlay network data traffic |

Allow only the required traffic between trusted Swarm nodes.

For encrypted overlay networks, verify the applicable encryption and network configuration.

# 🗁 Fix Docker Macvlan and IPvlan Connectivity

Macvlan and IPvlan provide alternative network connectivity models.

They are often used when containers need direct access to an external Layer 2 or Layer 3 network.

Inspect available interfaces:

```bash
ip -br link
```

Inspect network configuration:

```bash
docker network ls
```

Create an example Macvlan network:

```bash
docker network create \
  -d macvlan \
  --subnet=192.168.10.0/24 \
  --gateway=192.168.10.1 \
  -o parent=eth0 \
  macvlan-network
```

The subnet, gateway, and parent interface must match the actual network.

Potential problems:

* Incorrect parent interface.
* IP address conflicts.
* Switch port security restrictions.
* VLAN configuration errors.
* Unsupported network topology.
* Host-to-container communication limitations.

Macvlan containers may not communicate directly with their host through the parent interface without additional host-side configuration.

Use these drivers only when their network behavior is required.

# 🗁 Troubleshoot Docker Compose Networking

Docker Compose creates a project network by default.

Example:

```yaml
services:
  frontend:
    image: nginx:latest
    ports:
      - "8080:80"
    depends_on:
      - backend

  backend:
    image: my-backend:latest
    expose:
      - "3000"
```

Both services can communicate through the default project network.

The frontend can reach the backend using:

```text
http://backend:3000
```

Inspect Compose services:

```bash
docker compose ps
```

Inspect networks:

```bash
docker network ls
```

Inspect the project network:

```bash
docker network inspect my-project_default
```

View logs:

```bash
docker compose logs
```

A custom network can be defined explicitly:

```yaml
services:
  frontend:
    image: nginx:latest
    networks:
      - application

  backend:
    image: my-backend:latest
    networks:
      - application

networks:
  application:
    driver: bridge
```

Start services:

```bash
docker compose up -d
```

Verify that both services are attached to the intended network.

# 🗁 Fix Docker Network Performance Problems

Slow container networking may originate from:

* Host network congestion.
* CPU saturation.
* High packet loss.
* DNS latency.
* VPN overhead.
* Incorrect MTU.
* Firewall inspection.
* Overlay encryption overhead.
* Storage or application bottlenecks.

Inspect host interfaces:

```bash
ip -s link
```

Inspect network statistics:

```bash
docker stats
```

Check network routes:

```bash
ip route
```

Test DNS resolution:

```bash
time getent hosts example.com
```

Test HTTP response time:

```bash
curl -o /dev/null \
  -s \
  -w 'Connect: %{time_connect}s\nTotal: %{time_total}s\n' \
  https://example.com
```

Compare container and host connectivity to identify where latency is introduced.

Do not assume every slow application response is caused by Docker networking. Inspect application performance, backend dependencies, and host resource utilization as well.

# 🗁 Inspect Network Traffic

Packet inspection can help identify whether traffic reaches the expected network interface.

Install `tcpdump` on the host if required.

Capture traffic on a host interface:

```bash
sudo tcpdump -i any port 8080
```

Capture DNS traffic:

```bash
sudo tcpdump -i any port 53
```

Inspect a Docker bridge:

```bash
sudo tcpdump -i docker0
```

For a specific network, identify the corresponding host bridge interface:

```bash
ip -br link
```

Packet captures can help determine:

* Whether packets arrive at the host.
* Whether packets reach the Docker bridge.
* Whether replies return.
* Whether DNS requests receive responses.
* Whether traffic is rejected or redirected.

Capture only the traffic required for diagnosis. Packet captures may contain sensitive application data.

# 🗁 Diagnose Docker Container Networking

```mermaid id="5j6z9x"
flowchart TD
    A["Container Network Problem"] --> B["Check Docker Engine"]
    B --> C["Inspect Docker Networks"]
    C --> D["Inspect Container Network Attachment"]
    D --> E{"Attached to Correct Network?"}
    E -->|No| F["Connect Container to Correct Network"]
    E -->|Yes| G["Test Container-to-Container Connectivity"]
    G --> H{"Internal Communication Works?"}
    H -->|No| I["Check DNS, Network Membership and Listening Ports"]
    H -->|Yes| J["Test External Connectivity"]
    J --> K{"External Access Works?"}
    K -->|No| L["Check Gateway, DNS, NAT and Firewall"]
    K -->|Yes| M["Inspect Application and Port Publishing"]
    F --> N["Retest"]
    I --> N
    L --> N
    M --> N
    N --> O["Verify End-to-End Connectivity"]
```

# 🗁 Common Docker Networking Errors

| Error or symptom | Possible cause |
|---|---|
| `Temporary failure in name resolution` | DNS configuration or resolver failure |
| `Connection refused` | Application not listening or incorrect port |
| `Connection timed out` | Firewall, routing, or network filtering |
| `Network is unreachable` | Missing or incorrect route |
| `No route to host` | Routing or network reachability problem |
| `Pool overlaps with other one` | Overlapping Docker subnet |
| `network not found` | Missing or incorrectly named Docker network |
| `endpoint already exists` | Existing network endpoint conflict |
| Containers cannot resolve each other | Different networks or DNS issue |
| Containers cannot access internet | Gateway, NAT, forwarding, or DNS issue |
| VPN breaks container connectivity | Route or subnet conflict |
| Large requests hang | Possible MTU or path-MTU problem |

Always examine the complete error output and compare the container, Docker network, and host configuration.

# 🗁 Best Practices

* Use user-defined bridge networks for application stacks.
* Separate unrelated services into appropriate networks.
* Use service names instead of hardcoded container IP addresses.
* Avoid unnecessary static IP assignments.
* Maintain a non-overlapping subnet plan.
* Use explicit network definitions in Docker Compose.
* Configure DNS appropriately for internal and external domains.
* Restrict network exposure to required services.
* Use host networking only when necessary.
* Monitor firewall and routing changes.
* Document network drivers and subnet assignments.
* Use overlay networks for suitable multi-host workloads.
* Monitor network performance and packet loss.
* Avoid manually modifying Docker-managed network interfaces.
* Test container connectivity after deployment and network changes.

# 🗁 Verification Checklist

After resolving a Docker container networking problem, verify:

* [ ] Docker Engine is running.
* [ ] Docker networks exist and are healthy.
* [ ] The container is attached to the correct network.
* [ ] The container has a valid IP address.
* [ ] The subnet does not overlap with existing networks.
* [ ] The gateway is correct.
* [ ] Container routing is correct.
* [ ] DNS resolution works.
* [ ] Containers can communicate where required.
* [ ] External network access works where required.
* [ ] Host services are reachable where required.
* [ ] Firewall and forwarding rules are correct.
* [ ] NAT configuration is working.
* [ ] VPN routes do not conflict.
* [ ] MTU settings are appropriate.
* [ ] Published ports work correctly.
* [ ] Docker Compose services share the intended networks.
* [ ] Application-level connectivity is verified.

# 🗁 Summary

Docker container networking problems can originate from network attachment, DNS, routing, IP address allocation, firewall rules, NAT, VPN conflicts, or incorrect network driver configuration.

A reliable troubleshooting process is:

1. Verify Docker Engine health.
2. Inspect existing Docker networks.
3. Check container network membership.
4. Verify container IP addresses and gateways.
5. Test container-to-container communication.
6. Test DNS resolution.
7. Check external connectivity.
8. Inspect host routing, firewall, and forwarding.
9. Investigate VPN, subnet, and MTU conflicts.
10. Verify the application and required ports.

The most effective approach is to isolate the failure between the container, Docker network, host, and external network instead of changing multiple network settings simultaneously.

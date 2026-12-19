# Docker Port Not Accessible

A Docker port accessibility problem occurs when an application running inside a container cannot be reached through the expected host IP address and port.

Docker containers use isolated network namespaces. An application listening inside a container is not automatically accessible from the host or external networks.

To expose a container application, Docker generally requires an appropriate port mapping, a correctly configured application listening address, and a reachable network path.

Common symptoms include:

* A web application works inside the container but not from the host.
* `localhost` returns connection refused.
* A browser reports that the site cannot be reached.
* Docker port mapping appears correct, but connections fail.
* A container port is accessible locally but not from another computer.
* An application listens on the wrong interface.
* The host port is already occupied.
* Firewall rules block incoming connections.
* Docker publishes a port on an unexpected host interface.
* Reverse proxy or load balancer connections fail.

The problem may originate from container port configuration, application binding, Docker networking, host firewall rules, routing, or the application process itself.

# 🗁 Understand Docker Port Mapping

Docker provides port publishing to make container services accessible through host network interfaces.

The general syntax is:

```bash
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

Example:

```bash
docker run -d \
  --name nginx \
  -p 8080:80 \
  nginx:latest
```

This maps:

* Host port: `8080`
* Container port: `80`
* Protocol: TCP by default

The application inside the container listens on port `80`, while users access it through port `8080` on the Docker host.

```mermaid
flowchart LR
    A["Client Browser"] --> B["Host IP:8080"]
    B --> C["Docker Port Publishing"]
    C --> D["Container IP:80"]
    D --> E["Application Listening on Port 80"]
```

# 🗁 Understand EXPOSE and Published Ports

The Dockerfile `EXPOSE` instruction documents the port on which an application is expected to listen.

Example:

```dockerfile
FROM nginx:stable-alpine

EXPOSE 80
```

`EXPOSE` does not publish the port to the host.

To publish the port, use `-p`:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:stable-alpine
```

The distinction is important:

| Configuration | Purpose |
|---|---|
| `EXPOSE 80` | Documents the container port |
| `-p 8080:80` | Publishes host port 8080 to container port 80 |
| `-P` | Publishes exposed ports to dynamically assigned host ports |
| `--network host` | Uses host networking on supported platforms |

# 🗁 Verify Container Status

First, verify that the container is running.

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Inspect the container:

```bash
docker inspect nginx
```

Check its current state:

```bash
docker inspect \
  --format '{{.State.Status}}' nginx
```

Check whether the application process is running:

```bash
docker top nginx
```

View container logs:

```bash
docker logs nginx
```

Follow live logs:

```bash
docker logs -f nginx
```

If the container is stopped or the application process has crashed, resolve that issue before investigating port publishing.

# 🗁 Verify Published Ports

Use `docker ps` to inspect published port mappings.

```bash
docker ps
```

Example output:

```text
CONTAINER ID   IMAGE          PORTS
a1b2c3d4e5f6   nginx:latest   0.0.0.0:8080->80/tcp
```

This indicates that host port `8080` forwards traffic to container port `80`.

Inspect port mappings for a specific container:

```bash
docker port nginx
```

Inspect published ports through Docker metadata:

```bash
docker inspect \
  --format '{{json .NetworkSettings.Ports}}' nginx
```

If no port mapping is shown, the container may have been started without publishing the required port.

# 🗁 Fix Missing Port Publishing

A container may be running correctly without exposing its application port to the host.

For example:

```bash
docker run -d \
  --name nginx \
  nginx:latest
```

The container runs, but port `80` is not published to the host.

Remove and recreate the container with the correct mapping:

```bash
docker rm -f nginx
```

```bash
docker run -d \
  --name nginx \
  -p 8080:80 \
  nginx:latest
```

Verify:

```bash
docker port nginx
```

Test from the Docker host:

```bash
curl -I http://localhost:8080
```

Docker port publishing is configured when the container is created. Use container recreation to change its published ports.

# 🗁 Fix Incorrect Host-to-Container Port Mapping

The host port and container port are separate values.

Consider an application listening on port `3000` inside the container.

Incorrect mapping:

```bash
docker run -d \
  --name node-app \
  -p 8080:80 \
  my-node-app
```

Correct mapping:

```bash
docker run -d \
  --name node-app \
  -p 8080:3000 \
  my-node-app
```

Access the application through:

```text
http://localhost:8080
```

The general mapping is:

```text
HOST_PORT:CONTAINER_PORT
```

Do not assume that the container port is always `80` or `443`. Verify the actual application listening port.

# 🗁 Fix Application Binding to Localhost

One of the most common Docker port accessibility problems occurs when an application listens only on `127.0.0.1` inside the container.

For example, a Node.js application may use:

```javascript
app.listen(3000, "127.0.0.1");
```

This binds the application to the container's loopback interface.

Docker port forwarding generally cannot reach an application bound only to that interface.

Bind the application to all container interfaces:

```javascript
app.listen(3000, "0.0.0.0");
```

For an Express application:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Docker application is accessible");
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server listening on port ${PORT}`);
});
```

For a development server:

```bash
npm run dev -- --host 0.0.0.0
```

The exact option depends on the framework.

Other common application examples:

| Application | Binding configuration |
|---|---|
| Express | `app.listen(3000, "0.0.0.0")` |
| Vite | `vite --host 0.0.0.0` |
| Next.js | `next dev -H 0.0.0.0` |
| Python HTTP server | `python -m http.server 8000 --bind 0.0.0.0` |
| Uvicorn | `uvicorn main:app --host 0.0.0.0` |

After changing the application binding, rebuild the image if the source is included in the image and recreate the container.

# 🗁 Fix Incorrect Container Port Configuration

Verify which port the application actually uses.

Inspect listening sockets inside the container:

```bash
docker exec nginx sh -c 'ss -lntp'
```

If `ss` is unavailable, use an available diagnostic tool:

```bash
docker exec nginx sh -c 'netstat -lntp'
```

For a Node.js container, inspect the application configuration:

```bash
docker exec node-app printenv PORT
```

Inspect the Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

ENV PORT=3000

EXPOSE 3000

CMD ["npm", "start"]
```

Start the container with matching port configuration:

```bash
docker run -d \
  --name node-app \
  -p 8080:3000 \
  my-node-app
```

Remember that `EXPOSE` is descriptive metadata. The application must actually listen on the specified container port.

# 🗁 Fix Host Port Already in Use

Docker cannot publish a host port that is already occupied by another process or conflicting service.

Common error:

```text
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

Find the process using the port:

```bash
sudo ss -lntp | grep ':8080'
```

Alternative:

```bash
sudo lsof -i :8080
```

Inspect Docker containers:

```bash
docker ps
```

Inspect published ports:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Possible solutions:

* Stop the conflicting service if it is no longer needed.
* Change the host port.
* Remove an obsolete container.
* Correct duplicate Compose port mappings.

Example using another host port:

```bash
docker run -d \
  --name nginx \
  -p 8081:80 \
  nginx:latest
```

Access the application:

```text
http://localhost:8081
```

Do not terminate an unknown process simply because it occupies the required port. Identify the service and its operational purpose first.

# 🗁 Fix Incorrect Host Interface Binding

Docker can publish a port on a specific host IP address.

For example:

```bash
docker run -d \
  --name nginx \
  -p 127.0.0.1:8080:80 \
  nginx:latest
```

This binds the published port to the host loopback interface.

The service is accessible from the Docker host through:

```text
http://127.0.0.1:8080
```

However, other computers cannot normally access it through the host's LAN IP address.

To publish on all host IPv4 interfaces:

```bash
docker run -d \
  --name nginx \
  -p 0.0.0.0:8080:80 \
  nginx:latest
```

To publish on a particular host interface:

```bash
docker run -d \
  --name nginx \
  -p 192.168.1.100:8080:80 \
  nginx:latest
```

The specified IP address must belong to an available host interface.

Inspect host addresses:

```bash
ip -br address
```

Inspect the mapping:

```bash
docker port nginx
```

Use a specific host interface when the service should be available only through a designated network.

# 🗁 Fix Host Firewall Blocking Docker Ports

A host firewall may prevent incoming connections to published Docker ports.

On Ubuntu systems using UFW, inspect the firewall:

```bash
sudo ufw status verbose
```

Allow the required TCP port:

```bash
sudo ufw allow 8080/tcp
```

Check the rules:

```bash
sudo ufw status numbered
```

For firewalld-based systems:

```bash
sudo firewall-cmd --list-all
```

Allow a port permanently:

```bash
sudo firewall-cmd --permanent \
  --add-port=8080/tcp
```

Reload firewalld:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-ports
```

Docker manages network rules for published ports. Depending on the Docker version, firewall backend, and network configuration, published traffic may not follow the same path as ordinary host traffic.

A host firewall rule alone may not explain every Docker networking issue.

Inspect:

* Docker-managed firewall rules.
* Host firewall policy.
* Network interface rules.
* Cloud security groups.
* Upstream router ACLs.
* Network segmentation policies.

Avoid disabling the entire firewall as a permanent solution.

# 🗁 Fix Docker Compose Port Mapping

Docker Compose uses the `ports` property to publish container ports.

Example:

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
```

Start the service:

```bash
docker compose up -d
```

Inspect running services:

```bash
docker compose ps
```

Inspect published ports:

```bash
docker compose port web 80
```

View logs:

```bash
docker compose logs web
```

A common mistake is using the wrong port order.

Correct:

```yaml
ports:
  - "8080:80"
```

Incorrect for the intended mapping:

```yaml
ports:
  - "80:8080"
```

The first value is the host port, and the second value is the container port.

For an application listening on port `3000`:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:3000"
```

Apply configuration changes:

```bash
docker compose up -d
```

If the configuration changes require container recreation, Compose handles that through the updated service definition.

# 🗁 Fix Docker Compose Port Conflicts

Two services cannot normally publish the same host IP, host port, and protocol combination.

Problematic configuration:

```yaml
services:
  frontend:
    image: nginx:latest
    ports:
      - "8080:80"

  backend:
    image: my-backend:latest
    ports:
      - "8080:3000"
```

Both services attempt to use host port `8080`.

Use different host ports:

```yaml
services:
  frontend:
    image: nginx:latest
    ports:
      - "8080:80"

  backend:
    image: my-backend:latest
    ports:
      - "8081:3000"
```

Alternatively, keep the backend internal and allow the frontend reverse proxy to communicate with it over the Compose network.

# 🗁 Fix Container-to-Container Port Confusion

Containers on the same Docker network can usually communicate directly through their service names and container listening ports.

Consider:

```yaml
services:
  frontend:
    image: nginx:latest
    ports:
      - "8080:80"

  backend:
    image: my-backend:latest
    expose:
      - "3000"
```

The frontend should connect to:

```text
http://backend:3000
```

It should not use:

```text
http://localhost:3000
```

Inside the frontend container, `localhost` refers to the frontend container itself.

The `expose` property documents an internal service port but does not publish it to the host.

Docker Compose automatically creates a project network unless configured otherwise.

# 🗁 Fix Docker Host Networking Problems

Docker host networking removes the normal container network isolation for supported platforms.

Example:

```bash
docker run -d \
  --name nginx \
  --network host \
  nginx:latest
```

With host networking on Linux, the container shares the host network namespace.

If Nginx listens on port `80`, access it through:

```text
http://localhost:80
```

Do not use `-p` with host networking because port publishing is not used in this mode.

Host networking has different behavior on Docker Desktop platforms and should not be assumed to provide identical Linux host-network semantics.

Use bridge networking and explicit port publishing for ordinary isolated container deployments.

# 🗁 Fix IPv4 and IPv6 Binding Problems

An application or Docker port mapping may be available over IPv4 but not IPv6, or vice versa.

Inspect host listening sockets:

```bash
sudo ss -lntp
```

Test IPv4:

```bash
curl -4 -I http://localhost:8080
```

Test IPv6:

```bash
curl -6 -I http://localhost:8080
```

Inspect host interfaces:

```bash
ip -br address
```

Verify:

* Application listening address.
* Published host IP address.
* IPv4 or IPv6 firewall rules.
* Docker network configuration.
* Client address family.
* DNS A and AAAA records.

Do not assume that a successful IPv4 test confirms IPv6 connectivity.

# 🗁 Fix Docker Port Accessibility from Another Computer

A service may work from the Docker host but remain inaccessible from other computers.

Example:

```bash
curl http://localhost:8080
```

works locally, but a LAN client cannot access it.

Use the Docker host's LAN address:

```bash
ip -br address
```

Test from another computer:

```bash
curl -v http://192.168.1.100:8080
```

Replace the example address with the actual Docker host address.

Check:

* The port is published on the correct host interface.
* The host firewall permits incoming traffic.
* The client and server can communicate.
* The router or switch permits traffic.
* VLANs and network segmentation are configured correctly.
* The service is not restricted to loopback.
* The application is running and listening.
* Any cloud firewall or security group permits the connection.

Test TCP connectivity from the client:

```bash
nc -vz 192.168.1.100 8080
```

If the connection fails, investigate the network path between the client and Docker host.

# 🗁 Fix Reverse Proxy and Docker Port Problems

Reverse proxies such as Nginx, Traefik, and Caddy often forward external requests to container services.

A reverse proxy may return:

```text
502 Bad Gateway
```

or:

```text
504 Gateway Timeout
```

Possible causes:

* Incorrect upstream hostname.
* Incorrect container port.
* Reverse proxy and application are on different networks.
* Application listens only on loopback.
* Backend container is stopped.
* Application takes too long to respond.

Example Nginx configuration:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://backend:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The `backend` hostname must resolve from the Nginx container.

Verify both services share a Docker network:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect my-project_default
```

Test backend connectivity from the proxy container when diagnostic tools are available:

```bash
docker exec nginx-proxy \
  wget -S -O- http://backend:3000/
```

If `wget` is unavailable, use another suitable HTTP client or a temporary diagnostic container attached to the same network.

# 🗁 Fix Docker Desktop Port Accessibility

Docker Desktop runs Linux containers through a managed Linux environment on supported desktop operating systems.

Published ports are generally made available through the host operating system using Docker Desktop's networking implementation.

Check:

* Docker Desktop is running.
* The container is running.
* The required port is published.
* No other application occupies the host port.
* The host firewall allows the connection.
* The application listens on `0.0.0.0` inside the container.
* Docker Desktop networking is healthy.

Inspect containers:

```bash
docker ps
```

Inspect port mappings:

```bash
docker port nginx
```

Test locally:

```bash
curl -I http://localhost:8080
```

If Docker Desktop networking becomes unresponsive, inspect Docker Desktop diagnostics and logs before restarting the application.

# 🗁 Inspect Docker Network Configuration

List Docker networks:

```bash
docker network ls
```

Inspect the default bridge network:

```bash
docker network inspect bridge
```

Inspect a container's network configuration:

```bash
docker inspect \
  --format '{{json .NetworkSettings.Networks}}' nginx
```

Inspect container IP addresses:

```bash
docker inspect \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' nginx
```

Inspect host routing:

```bash
ip route
```

Inspect listening sockets:

```bash
sudo ss -lntp
```

These commands help distinguish between:

* Application listening failures.
* Container network problems.
* Incorrect port publishing.
* Host routing problems.
* Host firewall restrictions.

# 🗁 Test Port Accessibility at Different Layers

Troubleshoot connectivity from the application outward.

Inside the container:

```bash
docker exec nginx wget -S -O- http://127.0.0.1/
```

From the Docker host:

```bash
curl -v http://127.0.0.1:8080/
```

From another LAN computer:

```bash
curl -v http://192.168.1.100:8080/
```

From an external network, if public access is intended:

```bash
curl -v http://PUBLIC_IP:8080/
```

Use the correct address and port for each environment.

The results help isolate the failure:

| Test result | Likely investigation area |
|---|---|
| Fails inside container | Application process or listening port |
| Works inside container, fails on host | Docker publishing or host network |
| Works on host, fails on LAN | Host binding, firewall, or LAN routing |
| Works on LAN, fails externally | Router NAT, upstream firewall, or public routing |
| TCP connects, HTTP fails | Application protocol or reverse proxy |

# 🗁 Diagnose Docker Port Accessibility

```mermaid
flowchart TD
    A["Application Not Accessible"] --> B["Check Container Status"]
    B --> C{"Container Running?"}
    C -->|No| D["Resolve Container Startup Problem"]
    C -->|Yes| E["Check Application Listening Port"]
    E --> F{"Application Listening?"}
    F -->|No| G["Inspect Application and Bind Address"]
    F -->|Yes| H["Inspect Docker Port Mapping"]
    H --> I{"Port Published Correctly?"}
    I -->|No| J["Recreate Container with Correct Mapping"]
    I -->|Yes| K["Test from Docker Host"]
    K --> L{"Host Connection Works?"}
    L -->|No| M["Check Docker Networking and Host Firewall"]
    L -->|Yes| N["Test from Another Computer"]
    N --> O{"Remote Connection Works?"}
    O -->|No| P["Check Host Binding, Firewall and Routing"]
    O -->|Yes| Q["Verify Application and Reverse Proxy"]
    D --> R["Retest"]
    G --> R
    J --> R
    M --> R
    P --> R
    Q --> R
    R --> S["Confirm Application Accessibility"]
```

# 🗁 Common Docker Port Accessibility Errors

| Error or symptom | Possible cause |
|---|---|
| `Connection refused` | No application listening or incorrect port |
| `Connection timed out` | Firewall, routing, or network filtering |
| `port is already allocated` | Host port conflict |
| `502 Bad Gateway` | Reverse proxy cannot reach backend |
| `504 Gateway Timeout` | Backend is unavailable or too slow |
| `curl: (7) Failed to connect` | Target port is not accepting connections |
| Works in container but not host | Missing or incorrect port publishing |
| Works on host but not LAN | Loopback-only binding or firewall |
| `localhost` fails inside another container | Incorrect use of loopback instead of service DNS |
| Port appears in `docker ps` but is inaccessible | Application binding, firewall, or network path problem |

# 🗁 Best Practices

* Publish only the ports that applications actually require.
* Use explicit host-to-container port mappings.
* Verify application listening ports.
* Bind network-facing container applications to `0.0.0.0` when appropriate.
* Avoid publishing internal services unnecessarily.
* Use Docker Compose service names for container-to-container communication.
* Avoid using `localhost` to reach another container.
* Check host port conflicts before deploying services.
* Restrict published ports to specific host interfaces when appropriate.
* Configure firewall rules deliberately.
* Use reverse proxies for centralized HTTP and HTTPS routing.
* Verify IPv4 and IPv6 behavior separately.
* Monitor container health and application logs.
* Document port assignments for every service.
* Avoid disabling security controls to make a port accessible.

# 🗁 Verification Checklist

After resolving a Docker port accessibility problem, verify:

* [ ] The container is running.
* [ ] The application process is healthy.
* [ ] The application listens on the expected container port.
* [ ] The application binds to the correct network interface.
* [ ] The Docker port mapping is correct.
* [ ] The host port is available.
* [ ] The published port appears in `docker ps`.
* [ ] `docker port` reports the expected mapping.
* [ ] The service responds from inside the container.
* [ ] The service responds from the Docker host.
* [ ] The service responds from another LAN computer when required.
* [ ] Host firewall rules permit the intended traffic.
* [ ] Docker network configuration is correct.
* [ ] Reverse proxy configuration is correct when applicable.
* [ ] External routing is verified when public access is required.
* [ ] Only intended ports are exposed.

# 🗁 Summary

Docker port accessibility problems usually originate from incorrect port publishing, application binding, host port conflicts, firewall restrictions, or network routing.

A reliable troubleshooting process is:

1. Verify the container and application are running.
2. Identify the actual application listening port.
3. Confirm the application binds to the correct interface.
4. Inspect Docker's published port mapping.
5. Check host port conflicts.
6. Test connectivity from inside the container and from the Docker host.
7. Investigate firewall and routing when remote access fails.
8. Verify reverse proxy and Docker Compose configuration when applicable.
9. Test the service from the intended client network.

The key diagnostic principle is to test connectivity layer by layer. This identifies whether the problem belongs to the application, container, Docker port publishing, host, or external network.

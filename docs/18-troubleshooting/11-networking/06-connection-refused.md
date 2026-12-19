# Connection Refused

A connection refused error occurs when a client attempts to establish a network connection, but the destination actively rejects the connection.

It commonly occurs when a client tries to access a TCP service that is not listening on the requested address and port, or when a host or network device explicitly rejects the connection.

For example:

```text
Client IP:       192.168.10.50
Server IP:       192.168.10.20
Application:     Web Application
Protocol:        TCP
Port:            8080
Expected URL:    http://192.168.10.20:8080
```

The client may receive an error such as:

```text
Connection refused
```

Other common messages include:

```text
ECONNREFUSED
```

```text
connect: connection refused
```

```text
Failed to connect: Connection refused
```

```text
ERR_CONNECTION_REFUSED
```

Connection refused is different from a connection timeout. A refusal generally indicates that an explicit rejection was received, often through a TCP reset (RST), whereas a timeout usually means no successful response arrived within the configured period.

Common symptoms include:

* A website displays `ERR_CONNECTION_REFUSED`.
* An SSH client cannot connect to the remote server.
* A database client reports `ECONNREFUSED`.
* An API request fails immediately.
* A Docker application cannot connect to another container.
* A reverse proxy returns `502 Bad Gateway`.
* A local development application is inaccessible.
* A service works on the server but refuses remote connections.

The goal is to identify why the destination rejects the connection and restore the intended service without weakening unrelated network security controls.

# 🗁 Understand How Connection Refused Happens

TCP uses a three-way handshake to establish a connection.

When a client sends a SYN packet to a destination port where no application is listening, the destination operating system may respond with a TCP RST packet.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S-->>C: RST
    Note over C,S: Connection rejected
```

A normal successful TCP connection follows this sequence:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: Connection established
```

A connection refusal can occur at different points in the network path:

* The destination server has no listener on the requested port.
* The application is stopped.
* The application listens on a different port.
* The service listens only on the loopback interface.
* A firewall actively rejects the connection.
* A container or reverse proxy forwards traffic to an unavailable backend.
* The destination address is incorrect and belongs to another host.

A TCP RST is a common indication of refusal, but the exact behavior depends on the operating system, application, and network devices involved.

# 🗁 Connection Refused vs Connection Timeout

These errors indicate different connection outcomes.

| Error | Meaning | Common Causes |
|---|---|---|
| Connection refused | Connection actively rejected | No listener, service stopped, firewall REJECT rule |
| Connection timed out | No successful response received before timeout | Packet filtering, routing problem, unreachable host |
| Network unreachable | Local system cannot find a usable network route | Missing route, interface or gateway problem |
| Host unreachable | Destination host cannot be reached | Layer 2, routing, or neighbor resolution issue |
| Connection reset | Established or partially established connection was forcibly terminated | Application crash, proxy reset, server-side interruption |
| DNS resolution failure | Hostname cannot be resolved | DNS configuration or resolver problem |

A refused connection usually fails quickly. A timeout generally takes longer because the client waits for a response or retransmits packets.

# 🗁 Common Causes of Connection Refused

| Cause | Description |
|---|---|
| Service stopped | The target application is not running |
| Port not listening | No process has opened the requested port |
| Incorrect port | Client connects to the wrong port |
| Incorrect IP address | Client connects to an unintended host |
| Loopback binding | Service listens only on `127.0.0.1` |
| Wrong bind interface | Application listens on a different network interface |
| Firewall rejection | Host or network firewall actively rejects traffic |
| Application startup failure | Service fails before opening its listener |
| Port conflict | Another process occupies the required port |
| Docker configuration | Container port is not published or backend is unavailable |
| Kubernetes configuration | Service or Pod port mapping is incorrect |
| Reverse proxy failure | Proxy cannot connect to its backend |
| Database configuration | Database listener is disabled or bound incorrectly |
| IPv4/IPv6 mismatch | Client and service use incompatible address families |
| Service overload | Application cannot accept new connections or has failed |

# 🗁 Step 1: Confirm the Destination Address and Port

First, verify that the client is connecting to the correct server and port.

Example:

```text
Application:  Internal Web Application
Server IP:    192.168.10.20
Protocol:     TCP
Port:         8080
URL:          http://192.168.10.20:8080
```

Check:

* Server IP address.
* Hostname or domain name.
* Destination port.
* Transport protocol.
* Application URL.
* Whether the service is expected to accept remote connections.

If the application uses a hostname, verify its DNS resolution.

Windows:

```powershell
nslookup app.example.com
```

Linux:

```bash
getent hosts app.example.com
```

macOS:

```bash
dscacheutil -q host -a name app.example.com
```

Compare the resolved address with the expected server address.

If the hostname resolves to an incorrect IP address, investigate DNS records, local host files, or resolver configuration.

# 🗁 Step 2: Reproduce the Error

Use a direct connection test to reproduce the problem independently of the application interface.

Windows PowerShell:

```powershell
Test-NetConnection 192.168.10.20 -Port 8080
```

Linux:

```bash
nc -vz 192.168.10.20 8080
```

macOS:

```bash
nc -vz 192.168.10.20 8080
```

For an HTTP application:

```bash
curl -v http://192.168.10.20:8080/
```

Example output:

```text
* Trying 192.168.10.20:8080...
* connect to 192.168.10.20 port 8080 failed:
  Connection refused
```

Record:

* Destination address.
* Destination port.
* Error message.
* Time of the failure.
* Client IP address.
* Whether the failure occurs consistently or intermittently.

This information helps correlate client-side errors with server logs and firewall events.

# 🗁 Step 3: Check Whether the Server Is Running

A stopped application cannot accept new connections.

**Windows**

Check running services:

```powershell
Get-Service
```

Inspect a specific service:

```powershell
Get-Service -Name W3SVC
```

Start the service if it is stopped:

```powershell
Start-Service -Name W3SVC
```

For an application running as a normal process, inspect:

```powershell
Get-Process
```

**Linux**

Check the service:

```bash
sudo systemctl status nginx
```

Start it if necessary:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

Inspect service logs:

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

**macOS**

Inspect processes:

```bash
ps aux
```

For services managed by `launchd`:

```bash
launchctl list
```

Check the application's startup configuration and logs.

Starting a service is only the first step. Confirm that it successfully opens the expected listening socket.

# 🗁 Step 4: Verify That the Application Is Listening

A process may be running without listening on the expected port.

For example, the application may be running on port `3000`, while the client attempts to connect to port `8080`.

**Windows**

Inspect listening TCP connections:

```powershell
Get-NetTCPConnection -State Listen
```

Check a specific port:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

Use `netstat` as an alternative:

```powershell
netstat -ano
```

**Linux**

Inspect listening sockets:

```bash
sudo ss -lntup
```

Filter for port `8080`:

```bash
sudo ss -lntup | grep ':8080'
```

Use `lsof` to identify the process:

```bash
sudo lsof -i :8080
```

**macOS**

Inspect listening TCP sockets:

```bash
sudo lsof -nP -iTCP -sTCP:LISTEN
```

Check a particular port:

```bash
sudo lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Interpret the listening address:

| Address | Meaning |
|---|---|
| `127.0.0.1:8080` | Listens only on IPv4 loopback |
| `0.0.0.0:8080` | Listens on all IPv4 interfaces |
| `192.168.10.20:8080` | Listens on a specific IPv4 address |
| `[::1]:8080` | Listens only on IPv6 loopback |
| `[::]:8080` | Listens on the IPv6 wildcard address; IPv4 acceptance depends on socket configuration |

If no listener exists on the expected port, investigate the application configuration and startup logs.

# 🗁 Step 5: Correct an Incorrect Port Configuration

Applications often use configurable ports.

For example, a Node.js application may use:

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.send("Application is running");
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server listening on port ${PORT}`);
});
```

If the application listens on port `3000`, the client must connect to that port unless a reverse proxy or port mapping provides another entry point.

Check:

* Application environment variables.
* Configuration files.
* Startup commands.
* Reverse proxy settings.
* Container port mappings.
* Client connection settings.

For example:

```bash
PORT=3000 node server.js
```

The expected URL is then:

```text
http://192.168.10.20:3000
```

Changing the client port without verifying the actual listener can create further connectivity problems.

# 🗁 Step 6: Fix Loopback Binding Problems

One of the most common causes of connection refusal in development and server environments is binding an application to the loopback interface.

Example:

```javascript
app.listen(3000, "127.0.0.1");
```

This allows connections through the local machine's loopback interface but normally prevents access through the server's LAN address.

For remote access within the intended network, configure the application to listen on an appropriate interface.

Example:

```javascript
app.listen(3000, "0.0.0.0", () => {
  console.log("Application listening on port 3000");
});
```

Restart the application after changing the configuration.

Verify:

```bash
sudo ss -lntp | grep ':3000'
```

Expected listener:

```text
0.0.0.0:3000
```

Test locally:

```bash
curl -v http://127.0.0.1:3000/
```

Then test through the server's LAN address:

```bash
curl -v http://192.168.10.20:3000/
```

Binding to all interfaces increases network exposure. Ensure the host firewall and application access controls permit only intended clients.

# 🗁 Step 7: Check Firewall REJECT Rules

A firewall may reject a connection rather than silently dropping it.

A firewall can use different actions:

| Action | Behavior |
|---|---|
| ACCEPT | Permits matching traffic |
| REJECT | Explicitly rejects matching traffic |
| DROP | Silently discards matching traffic |

A REJECT rule may return a TCP reset or another rejection response, depending on the firewall configuration.

**Windows Defender Firewall**

Inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

List enabled inbound rules:

```powershell
Get-NetFirewallRule -Enabled True -Direction Inbound
```

Inspect rules associated with a particular port:

```powershell
Get-NetFirewallPortFilter |
    Where-Object { $_.LocalPort -eq "8080" }
```

Create an inbound rule for a required TCP service:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow Application TCP 8080" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 8080 `
  -Action Allow `
  -Profile Domain,Private
```

Restrict the rule to an approved subnet:

```powershell
Set-NetFirewallRule `
  -DisplayName "Allow Application TCP 8080" `
  -RemoteAddress 192.168.10.0/24
```

**UFW**

Check firewall status:

```bash
sudo ufw status verbose
```

Allow the required TCP port:

```bash
sudo ufw allow 8080/tcp
```

Restrict access to a specific subnet:

```bash
sudo ufw allow from 192.168.10.0/24 to any port 8080 proto tcp
```

**firewalld**

Inspect active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Inspect rules:

```bash
sudo firewall-cmd --list-all
```

Allow a TCP port permanently:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

Apply the change:

```bash
sudo firewall-cmd --reload
```

Check the rules again:

```bash
sudo firewall-cmd --list-ports
```

Use the correct firewall zone and restrict access to the appropriate source networks.

# 🗁 Step 8: Check Whether the Service Is Listening on IPv4 or IPv6

An application may listen on IPv6 while the client attempts an IPv4 connection, or the reverse.

For example, the application may listen on:

```text
[::1]:3000
```

But the client connects to:

```text
127.0.0.1:3000
```

These are different address families.

Test IPv4:

```bash
curl -4 -v http://localhost:3000/
```

Test IPv6:

```bash
curl -6 -v http://localhost:3000/
```

Inspect listening sockets:

```bash
sudo ss -lntp
```

For a hostname, inspect address resolution:

```bash
getent ahosts localhost
```

On Windows:

```powershell
Resolve-DnsName localhost
```

Check:

* IPv4 listener.
* IPv6 listener.
* DNS address records.
* Application bind configuration.
* Client address selection.
* Firewall rules for each address family.

Configure the application and client to use compatible address families.

Do not assume that binding to `::` always provides IPv4 access. Dual-stack behavior depends on the operating system and socket configuration.

# 🗁 Step 9: Check Application Startup Errors

An application may fail before creating its listening socket.

Common startup problems include:

* Missing environment variables.
* Invalid configuration files.
* Missing dependencies.
* Incorrect permissions.
* Database connection failure during startup.
* Port already in use.
* Invalid TLS certificate paths.
* Missing files.
* Runtime exceptions.

For a Linux systemd service:

```bash
sudo journalctl -u myapp -n 200 --no-pager
```

Follow logs in real time:

```bash
sudo journalctl -u myapp -f
```

Check service status:

```bash
sudo systemctl status myapp
```

For a Docker container:

```bash
docker logs my-container
```

Follow container logs:

```bash
docker logs -f my-container
```

For a Node.js application:

```bash
node server.js
```

Run the application directly in a controlled environment to observe startup errors.

Resolve the actual startup failure before repeatedly restarting the service.

# 🗁 Step 10: Check for Port Conflicts

A port conflict occurs when another process already owns the required listening port.

For example, an application attempts to start on port `8080`, but another process is already listening there.

**Linux**

```bash
sudo lsof -i :8080
```

```bash
sudo ss -lntp | grep ':8080'
```

**Windows**

```powershell
netstat -ano | findstr :8080
```

Identify the process:

```powershell
Get-Process -Id 1234
```

Replace `1234` with the actual process ID.

**macOS**

```bash
sudo lsof -nP -i :8080
```

Possible solutions:

* Stop the unintended service.
* Change the application port.
* Update reverse proxy configuration.
* Update container port mapping.
* Correct service startup configuration.

Do not terminate an unknown process without identifying its purpose and dependencies.

# 🗁 Step 11: Check Docker Container Connectivity

Docker applications may report connection refused when the target service is unavailable or the port mapping is incorrect.

Inspect running containers:

```bash
docker ps
```

Inspect container ports:

```bash
docker port my-container
```

Inspect application logs:

```bash
docker logs my-container
```

Inspect container configuration:

```bash
docker inspect my-container
```

Example:

```bash
docker run -d \
  --name web-app \
  -p 8080:80 \
  nginx
```

This maps host TCP port `8080` to container TCP port `80`.

The client connects to:

```text
http://localhost:8080
```

If the application runs inside the container but listens only on the container's loopback interface, Docker port publishing may not make it accessible externally.

Configure the application to listen on the container interface, typically `0.0.0.0`, when external container access is intended.

For Docker Compose:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

Check container-to-container connectivity using the service name and container port on the shared Docker network.

For example:

```text
http://backend:3000
```

Do not use the host-published port for container-to-container communication unless the architecture specifically requires it.

# 🗁 Step 12: Check Kubernetes Connectivity

Kubernetes connection refusal can originate from an unavailable Pod, incorrect Service configuration, or a mismatch between Service and application ports.

Inspect Pods:

```bash
kubectl get pods -o wide
```

Inspect Services:

```bash
kubectl get services
```

Inspect a specific Service:

```bash
kubectl describe service my-service
```

Check endpoints:

```bash
kubectl get endpoints my-service
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices
```

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 3000
  type: ClusterIP
```

The Service forwards traffic from port `80` to port `3000` on selected Pods.

Verify:

* Pod readiness.
* Service selector.
* Endpoint addresses.
* Application listening port.
* Service `targetPort`.
* NetworkPolicy restrictions.
* Ingress backend configuration.

Test inside a Pod:

```bash
kubectl exec -it my-pod -- sh
```

Then:

```bash
wget -qO- http://127.0.0.1:3000/
```

Use an appropriate diagnostic tool if `wget` is unavailable.

# 🗁 Step 13: Check Reverse Proxy and Backend Connectivity

A reverse proxy may accept client connections but fail to connect to the backend application.

Example architecture:

```mermaid
flowchart LR
    A["Client"] -->|"TCP 443"| B["Nginx Reverse Proxy"]
    B -->|"TCP 3000"| C["Backend Application"]
```

If the backend is stopped or listening on a different port, Nginx may return:

```text
502 Bad Gateway
```

Inspect Nginx configuration:

```bash
sudo nginx -t
```

Check service status:

```bash
sudo systemctl status nginx
```

Inspect error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Test the backend directly from the proxy server:

```bash
curl -v http://127.0.0.1:3000/
```

Example configuration:

```nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Verify:

* Backend process status.
* Backend listening address.
* Backend port.
* Proxy destination.
* Firewall rules between proxy and backend.
* DNS resolution if the backend is identified by hostname.

# 🗁 Step 14: Check Database Connection Refused Errors

Database applications commonly report connection refused when the database server is unavailable or does not listen on the expected address and port.

Common database ports:

| Database | Default Port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| Microsoft SQL Server | 1433 |
| MongoDB | 27017 |
| Redis | 6379 |

Check the database service.

PostgreSQL:

```bash
sudo systemctl status postgresql
```

MySQL:

```bash
sudo systemctl status mysql
```

Check listening sockets:

```bash
sudo ss -lntp
```

Test PostgreSQL connectivity:

```bash
nc -vz 192.168.10.20 5432
```

Test MySQL connectivity:

```bash
nc -vz 192.168.10.20 3306
```

For PostgreSQL, inspect:

```text
postgresql.conf
```

Relevant setting:

```text
listen_addresses = '*'
```

This permits listening on all available interfaces, subject to firewall and client authentication rules. A narrower address is preferable when only a specific interface is required.

Also inspect:

```text
pg_hba.conf
```

This file controls which clients can authenticate and how they authenticate. A client authentication rejection is different from a TCP connection refusal.

For MySQL, inspect:

```text
bind-address
```

in the MySQL server configuration.

Confirm that the database listener, firewall rules, and client connection settings agree.

# 🗁 Step 15: Check SSH Connection Refused

An SSH connection refusal usually indicates that the SSH server is not listening on the requested address and port or that a network control actively rejects the connection.

Test:

```bash
ssh -v user@192.168.10.20
```

Specify a custom port:

```bash
ssh -v -p 2222 user@192.168.10.20
```

On the Linux server, check the SSH service:

```bash
sudo systemctl status ssh
```

Some distributions use:

```bash
sudo systemctl status sshd
```

Inspect the listener:

```bash
sudo ss -lntp | grep ssh
```

Validate SSH configuration:

```bash
sudo sshd -t
```

Restart the service after correcting configuration:

```bash
sudo systemctl restart ssh
```

Check firewall access:

```bash
sudo ufw status
```

If SSH uses port `2222`, ensure the daemon and firewall both use the intended port.

Do not assume that the default port `22` is in use.

# 🗁 Step 16: Check HTTP and HTTPS Connection Refused

A browser may report connection refused when the web server is unavailable on the requested port.

For HTTP:

```bash
curl -v http://192.168.10.20:80/
```

For HTTPS:

```bash
curl -v https://192.168.10.20:443/
```

Check the web server:

```bash
sudo systemctl status nginx
```

Or:

```bash
sudo systemctl status apache2
```

Inspect listening ports:

```bash
sudo ss -lntp | grep -E ':80|:443'
```

Check:

* Web server status.
* HTTP listener on port `80`.
* HTTPS listener on port `443`.
* Virtual host configuration.
* TLS configuration.
* Host firewall.
* Reverse proxy backend.
* DNS records.
* Load balancer configuration.

A TLS certificate error is not the same as connection refused. If the TCP connection succeeds but TLS negotiation fails, investigate certificates and TLS configuration instead.

# 🗁 Step 17: Inspect TCP Packets

Packet capture helps determine whether the server or another network device is actively rejecting the connection.

On Linux:

```bash
sudo tcpdump -i any -nn host 192.168.10.50 and port 8080
```

Capture TCP reset packets:

```bash
sudo tcpdump -i any -nn 'tcp[tcpflags] & tcp-rst != 0'
```

Capture a specific server port:

```bash
sudo tcpdump -i eth0 -nn tcp port 8080
```

Save packets for later inspection:

```bash
sudo tcpdump -i eth0 -w connection-refused.pcap tcp port 8080
```

Useful Wireshark filters:

```text
tcp.port == 8080
```

```text
tcp.flags.syn == 1
```

```text
tcp.flags.reset == 1
```

```text
ip.addr == 192.168.10.20
```

Interpret the packet exchange:

| Observation | Possible Meaning |
|---|---|
| Client sends SYN, server responds with RST | Destination or an intermediate device actively rejects the connection |
| Client sends SYN, no response | Possible packet filtering or routing issue |
| Server sends SYN-ACK | TCP listener accepted the connection attempt |
| TCP handshake completes, then connection resets | Application or an intermediate device terminates the connection |
| RST appears before reaching the server | A firewall or other intermediate device may be rejecting traffic |

Capture traffic on both the client and server when possible. This helps determine which device generates the rejection.

# 🗁 Step 18: Investigate Application Resource Problems

An application may fail to accept new connections because of resource exhaustion or internal errors.

Investigate:

* Worker process availability.
* Connection limits.
* File descriptor limits.
* Memory exhaustion.
* CPU saturation.
* Database connection pool limits.
* Application crashes.
* Listen backlog configuration.
* Reverse proxy connection limits.

Linux system resource summary:

```bash
uptime
```

Memory:

```bash
free -h
```

CPU and process usage:

```bash
top
```

Open files for a process:

```bash
sudo lsof -p 1234
```

Replace `1234` with the actual process ID.

Inspect recent system errors:

```bash
sudo journalctl -p warning -n 100 --no-pager
```

On Windows, inspect Event Viewer, Task Manager, and Performance Monitor.

If the application repeatedly stops or crashes, investigate the underlying resource or runtime problem rather than repeatedly restarting it.

# 🗁 Step 19: Follow a Structured Troubleshooting Workflow

Use this workflow to isolate the source of a connection refusal.

```mermaid
flowchart TD
    A["Start Troubleshooting"] --> B["Confirm Destination IP and Port"]
    B --> C["Reproduce the Connection Error"]
    C --> D["Check Service Status"]
    D --> E{"Service Running?"}
    E -->|No| F["Inspect Logs and Start Service"]
    E -->|Yes| G["Inspect Listening Socket"]
    F --> G
    G --> H{"Expected Port Listening?"}
    H -->|No| I["Correct Application Port or Bind Address"]
    H -->|Yes| J["Test Locally on Server"]
    I --> J
    J --> K{"Local Connection Works?"}
    K -->|No| L["Inspect Application, Port Conflict, and Local Firewall"]
    K -->|Yes| M["Test from Remote Client"]
    L --> M
    M --> N{"Remote Connection Works?"}
    N -->|Yes| O["Verify Application-Level Response"]
    N -->|No| P["Inspect Host and Network Firewall Rules"]
    P --> Q["Check Routing, NAT, and Network Configuration"]
    Q --> R["Capture TCP Packets"]
    R --> S["Identify the Device Sending the Rejection"]
    S --> T["Apply Targeted Correction"]
    T --> M
    O --> U["Document Root Cause and Resolution"]
```

# 🗁 Common Connection Refused Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Website shows `ERR_CONNECTION_REFUSED` | Web server stopped | Start the web server and inspect logs |
| SSH reports connection refused | SSH daemon not listening | Check SSH service and listener port |
| Database reports `ECONNREFUSED` | Database unavailable | Verify database service and bind address |
| Localhost works but remote access fails | Loopback-only binding | Bind to the intended network interface |
| Application uses the wrong port | Incorrect client or server configuration | Align the client with the actual listener |
| Docker application refuses connections | Port mapping or application listener issue | Verify published port and container bind address |
| Kubernetes Service refuses connections | Incorrect target port or unavailable Pod | Inspect Pods, selectors, and endpoints |
| Nginx returns `502 Bad Gateway` | Backend unavailable | Test the backend directly |
| Connection works on IPv4 but not IPv6 | Address-family mismatch | Inspect listeners and DNS records |
| Connection works intermittently | Application instability or resource limits | Inspect logs, health, and resource usage |
| Firewall sends rejection | REJECT rule | Correct the specific firewall policy |
| Application fails during startup | Configuration or dependency error | Resolve startup errors and verify the listener |

# 🗁 Prevention and Best Practices

**Application management**

* Monitor service availability.
* Configure reliable service startup.
* Validate configuration before deployment.
* Document listening addresses and ports.
* Monitor application startup and runtime logs.
* Use health checks for critical services.
* Configure appropriate restart policies.

**Network configuration**

* Maintain accurate IP and port documentation.
* Verify DNS records.
* Keep firewall rules synchronized with application changes.
* Document NAT and reverse proxy configurations.
* Validate network paths after infrastructure changes.
* Monitor important TCP services.

**Security**

* Expose only required services.
* Restrict administrative ports.
* Use least-privilege firewall rules.
* Avoid binding development applications to public interfaces unnecessarily.
* Use encrypted protocols.
* Keep application dependencies and operating systems updated.

**Container and cloud environments**

* Document container port mappings.
* Verify Kubernetes Service selectors and target ports.
* Monitor load balancer health checks.
* Review cloud security groups and network ACLs.
* Test service connectivity after deployments.

**Monitoring**

* Monitor listening services.
* Alert when critical services stop.
* Track connection refusal rates.
* Centralize application and system logs.
* Monitor resource utilization.
* Record configuration changes.

# 🗁 Troubleshooting Checklist

* [ ] Confirm the destination hostname and IP address.
* [ ] Confirm the destination TCP port.
* [ ] Reproduce the error with a direct connection test.
* [ ] Verify that the target service is running.
* [ ] Inspect application startup logs.
* [ ] Confirm that the expected port is listening.
* [ ] Verify the listening interface and address family.
* [ ] Check for incorrect port configuration.
* [ ] Check for port conflicts.
* [ ] Test the connection locally on the server.
* [ ] Test the connection from a remote client.
* [ ] Inspect host firewall REJECT rules.
* [ ] Inspect network firewall policies.
* [ ] Verify Docker port publishing if applicable.
* [ ] Verify Kubernetes Service and Pod configuration if applicable.
* [ ] Inspect reverse proxy backend connectivity.
* [ ] Check database listener configuration if applicable.
* [ ] Check SSH daemon configuration if applicable.
* [ ] Capture TCP packets when the rejection source is unclear.
* [ ] Investigate application resource exhaustion.
* [ ] Apply a targeted correction.
* [ ] Repeat the connection test.
* [ ] Verify the application-level response.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Connection refused means that a connection attempt was actively rejected. The most common causes are a stopped service, a missing listener, an incorrect port, loopback-only binding, or a firewall rejection.

Start by confirming the destination address and port. Check the application process and listening socket, then test locally and remotely. If the service works locally but refuses remote connections, investigate bind addresses and firewall policies.

For containerized and cloud applications, also verify port publishing, Service mappings, security rules, and reverse proxy configuration.

Use packet capture when the source of the rejection is unclear. Once the root cause is identified, apply a targeted correction, verify the application response, and document the resolution.

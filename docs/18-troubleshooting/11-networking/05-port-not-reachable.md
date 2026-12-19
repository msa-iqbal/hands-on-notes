# Port Not Reachable

A port not reachable problem occurs when a client cannot establish communication with a service through its expected TCP or UDP port.

Network ports identify application-level communication endpoints. A server may be online and its IP address reachable while a particular service port remains inaccessible.

For example:

```text
Server IP:       192.168.10.20
Application:     Web Server
Protocol:        TCP
Port:            8080
Expected URL:    http://192.168.10.20:8080
```

If the server responds to ping but the application cannot be accessed through TCP port `8080`, the issue may involve the application listener, host firewall, network firewall, routing, NAT, or service configuration.

Common symptoms include:

* Browser displays a connection error.
* Remote application cannot be accessed.
* SSH connection cannot be established.
* Database clients cannot connect to the database port.
* Port scanning reports a port as filtered or closed.
* A service works locally but not from another device.
* A service works inside a LAN but not from the internet.
* Only specific ports or protocols are inaccessible.
* Application connections fail after firewall or network changes.

The objective is to identify where communication is being blocked or where the service is failing to listen, then restore access without unnecessarily exposing other services.

# 🗁 Understand Network Ports

A port is a logical communication endpoint used by transport-layer protocols such as TCP and UDP.

TCP and UDP use separate port spaces. Therefore, TCP port `53` and UDP port `53` are distinct endpoints.

Port numbers range from `0` to `65535`.

| Port Range | Category | Description |
|---|---|---|
| 0–1023 | Well-known ports | Common system and standard services |
| 1024–49151 | Registered ports | Common application and vendor services |
| 49152–65535 | Dynamic/private ports | Commonly used for temporary client connections |

Common network ports:

| Port | Protocol | Service |
|---:|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67 | UDP | DHCP Server |
| 68 | UDP | DHCP Client |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 162 | UDP | SNMP Trap |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 465 | TCP | SMTP over TLS |
| 587 | TCP | SMTP Submission |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 1433 | TCP | Microsoft SQL Server |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 5432 | TCP | PostgreSQL |
| 5672 | TCP | AMQP |
| 6379 | TCP | Redis |
| 8080 | TCP | Alternative HTTP |
| 8443 | TCP | Alternative HTTPS |
| 27017 | TCP | MongoDB |

The actual protocol and port used by an application depend on its configuration.

# 🗁 Understand TCP and UDP Connectivity

TCP establishes a connection before application data is exchanged.

A TCP connection normally begins with a three-way handshake:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: TCP connection established
```

If the server is listening and the connection is permitted, the handshake can complete.

Common TCP connection outcomes:

| Result | Meaning |
|---|---|
| Connection established | TCP handshake completed |
| Connection refused | Destination actively rejected the connection |
| Connection timed out | No successful response within the timeout |
| Network unreachable | Routing or network path problem |
| Host unreachable | Destination host cannot be reached |
| Filtered | A firewall or filtering device may be dropping probes |

UDP does not establish a connection through a TCP-style handshake.

A UDP application sends datagrams without first negotiating a transport connection. Consequently, a lack of response does not necessarily mean the UDP port is closed.

# 🗁 Common Causes of Port Connectivity Problems

| Cause | Description |
|---|---|
| Service not running | Application is stopped |
| Service not listening | Application does not bind to the expected port |
| Wrong port number | Client uses an incorrect port |
| Wrong protocol | Client uses TCP when the service expects UDP, or vice versa |
| Incorrect bind address | Service listens only on loopback or another interface |
| Host firewall | Operating system blocks incoming traffic |
| Network firewall | Router or firewall blocks the port |
| Cloud security rules | Cloud firewall or security group blocks access |
| NAT configuration | Port forwarding is missing or incorrect |
| Routing problem | Packets cannot reach the destination |
| Container port mapping | Container port is not published correctly |
| Reverse proxy issue | Proxy does not forward requests to the backend |
| Service overload | Application cannot accept additional connections |
| Source IP restrictions | Access is limited to approved clients |
| Network ACL | Subnet-level filtering blocks communication |

# 🗁 Step 1: Confirm the Destination IP and Port

Start by verifying that the client is connecting to the correct destination.

Example:

```text
Application:  Internal Web Service
Destination:  192.168.10.20
Protocol:     TCP
Port:         8080
URL:          http://192.168.10.20:8080
```

Check:

* Destination IP address.
* Hostname or domain name.
* Destination port.
* Transport protocol.
* Application URL.
* Whether the service is expected to be reachable from the client network.

An incorrect port number can produce the same symptoms as a firewall problem.

If the application uses a hostname, verify that DNS resolves to the expected address:

```bash
nslookup app.example.com
```

On Linux or macOS:

```bash
getent hosts app.example.com
```

`getent` is generally available on Linux systems and may not be installed by default on macOS.

# 🗁 Step 2: Check Whether the Server Is Reachable

Before investigating a specific port, check basic network connectivity.

```bash
ping 192.168.10.20
```

If ICMP is permitted, a successful response confirms that the destination can respond to ping.

Inspect the route to the destination.

Windows:

```powershell
tracert 192.168.10.20
```

Linux:

```bash
traceroute 192.168.10.20
```

macOS:

```bash
traceroute 192.168.10.20
```

If `traceroute` is unavailable on Linux, install the appropriate package for the distribution.

A failed ping does not prove that the server is offline. Firewalls commonly block ICMP while allowing application traffic.

The important distinction is that IP reachability and port reachability are separate tests.

# 🗁 Step 3: Check Whether the Service Is Running

A service cannot accept connections if its application process is stopped or has failed.

**Windows**

Inspect running services:

```powershell
Get-Service
```

Check a specific service:

```powershell
Get-Service -Name "W3SVC"
```

Inspect its status:

```powershell
Get-Service -Name "W3SVC" | Format-List Name,Status,StartType
```

Start a stopped service when appropriate:

```powershell
Start-Service -Name "W3SVC"
```

**Linux**

Check a service:

```bash
sudo systemctl status nginx
```

Start the service:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

Inspect recent service logs:

```bash
sudo journalctl -u nginx -n 100 --no-pager
```

**macOS**

Inspect running processes:

```bash
ps aux
```

For services managed by `launchd`:

```bash
launchctl list
```

Check the application's own logs and startup configuration.

Do not assume that starting a service automatically makes it reachable. The application must also listen on the expected address and port.

# 🗁 Step 4: Verify That the Service Is Listening

A running application may not be listening on the expected port.

For example, a web application may be running on port `3000` while the client attempts to connect to port `8080`.

**Windows**

Inspect listening TCP ports:

```powershell
Get-NetTCPConnection -State Listen
```

Filter by port:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

Inspect the process associated with a listening port:

```powershell
$connection = Get-NetTCPConnection -LocalPort 8080 -State Listen
Get-Process -Id $connection.OwningProcess
```

Alternatively:

```powershell
netstat -ano
```

**Linux**

Inspect listening sockets:

```bash
sudo ss -lntup
```

Filter by port:

```bash
sudo ss -lntup | grep ':8080'
```

Inspect the process using a port:

```bash
sudo lsof -i :8080
```

**macOS**

Inspect listening TCP sockets:

```bash
sudo lsof -nP -iTCP -sTCP:LISTEN
```

Filter by port:

```bash
sudo lsof -nP -iTCP:8080 -sTCP:LISTEN
```

Interpret the listening address:

| Listening Address | Meaning |
|---|---|
| `127.0.0.1:8080` | IPv4 loopback only |
| `0.0.0.0:8080` | All IPv4 interfaces |
| `192.168.10.20:8080` | Specific IPv4 interface |
| `[::1]:8080` | IPv6 loopback only |
| `[::]:8080` | IPv6 wildcard address; IPv4 behavior depends on socket configuration |

If the service listens only on `127.0.0.1`, remote devices cannot normally connect to it through the server's LAN address.

# 🗁 Step 5: Test the Port Locally on the Server

Testing from the server itself helps separate application problems from network filtering.

For a TCP service:

```bash
nc -vz 127.0.0.1 8080
```

Test through the server's LAN address:

```bash
nc -vz 192.168.10.20 8080
```

On Windows PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 8080
```

Test the server's LAN address:

```powershell
Test-NetConnection 192.168.10.20 -Port 8080
```

For an HTTP service:

```bash
curl -v http://127.0.0.1:8080/
```

Then:

```bash
curl -v http://192.168.10.20:8080/
```

Interpretation:

* Loopback works, but the LAN address fails: inspect bind address, interface configuration, and host firewall.
* Both fail: investigate the service, listener, application configuration, and local security controls.
* Both work: continue testing from a remote client.

A successful TCP connection does not guarantee that the application itself is functioning correctly. Check the application response as well.

# 🗁 Step 6: Test the Port from a Remote Client

A remote test determines whether the service is accessible across the network.

**Windows**

```powershell
Test-NetConnection 192.168.10.20 -Port 8080
```

For detailed output:

```powershell
Test-NetConnection 192.168.10.20 -Port 8080 -InformationLevel Detailed
```

Important output fields include:

* `RemoteAddress`
* `RemotePort`
* `InterfaceAlias`
* `SourceAddress`
* `TcpTestSucceeded`

**Linux**

```bash
nc -vz 192.168.10.20 8080
```

**macOS**

```bash
nc -vz 192.168.10.20 8080
```

Example successful result:

```text
Connection to 192.168.10.20 port 8080 [tcp/http-alt] succeeded!
```

Example unsuccessful result:

```text
nc: connect to 192.168.10.20 port 8080 (tcp) failed: Connection timed out
```

A timeout can indicate packet filtering, routing problems, an unavailable destination, or a service that does not respond.

# 🗁 Step 7: Check the Host Firewall

The operating system's firewall may block incoming connections even when the application is listening.

### 🖆 Windows Defender Firewall

Inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

List enabled inbound rules:

```powershell
Get-NetFirewallRule -Enabled True -Direction Inbound
```

Search for rules related to a specific application or port.

Create a TCP inbound rule:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow Application TCP 8080" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 8080 `
  -Action Allow `
  -Profile Domain,Private
```

This example allows TCP port `8080` on Domain and Private profiles. Choose profiles and remote address restrictions according to the actual security requirements.

Remove the rule if it is no longer needed:

```powershell
Remove-NetFirewallRule -DisplayName "Allow Application TCP 8080"
```

### 🖆 UFW on Ubuntu and Debian-Based Systems

Check firewall status:

```bash
sudo ufw status verbose
```

Allow a TCP port:

```bash
sudo ufw allow 8080/tcp
```

Allow access only from a specific subnet:

```bash
sudo ufw allow from 192.168.10.0/24 to any port 8080 proto tcp
```

Inspect numbered rules:

```bash
sudo ufw status numbered
```

Delete an unnecessary rule:

```bash
sudo ufw delete allow 8080/tcp
```

### 🖆 firewalld

Check firewall status:

```bash
sudo firewall-cmd --state
```

List active zones:

```bash
sudo firewall-cmd --get-active-zones
```

Allow a TCP port permanently:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

Apply the configuration:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-ports
```

Use the correct zone for the server interface.

Do not disable the entire firewall as a routine troubleshooting method. Create narrowly scoped rules for the required service and source networks.

# 🗁 Step 8: Check Router and Network Firewall Rules

A network firewall may block traffic between the client and server.

Inspect:

* Source IP address.
* Destination IP address.
* Source subnet.
* Destination subnet.
* Destination port.
* Transport protocol.
* Firewall rule order.
* Access control lists.
* VLAN security policies.
* Inter-VLAN routing rules.
* Network segmentation policies.

Example firewall policy:

```text
Source:       192.168.10.0/24
Destination:  192.168.20.10
Protocol:     TCP
Port:         8080
Action:       Allow
```

If the client belongs to `192.168.10.0/24` and the server belongs to `192.168.20.0/24`, the firewall must permit the required traffic between these networks.

Inspect firewall logs to determine whether the connection attempt is:

* Accepted.
* Rejected.
* Dropped.
* Denied by policy.
* Blocked by an implicit default rule.

A firewall rule must match the actual traffic direction and interface or zone.

# 🗁 Step 9: Check Cloud Security Rules

Cloud environments commonly enforce network access through multiple security layers.

Examples include:

* AWS Security Groups.
* AWS Network ACLs.
* Azure Network Security Groups.
* Google Cloud VPC firewall rules.
* Cloud-hosted firewall appliances.

Verify:

* Instance or VM network interface.
* Private IP address.
* Public IP address, if required.
* Inbound rules.
* Outbound rules.
* Source CIDR ranges.
* Destination port.
* Transport protocol.
* Subnet route tables.
* Network ACLs.
* Load balancer listeners.
* Backend health checks.

Example inbound rule:

```text
Protocol:     TCP
Port:         443
Source:       203.0.113.10/32
Action:       Allow
```

This example allows HTTPS access only from one public source address.

Avoid allowing `0.0.0.0/0` to administrative ports such as SSH or RDP unless a carefully controlled architecture explicitly requires it.

Prefer VPN access, private connectivity, or restricted source IP ranges for administrative services.

# 🗁 Step 10: Check NAT and Port Forwarding

When a service hosted on a private network must be accessed from the internet, the router or firewall may need a destination NAT or port-forwarding rule.

Example:

```text
Public IP:       203.0.113.10
Public Port:     8443
Internal Server: 192.168.10.20
Internal Port:   443
Protocol:        TCP
```

The expected traffic flow is:

```mermaid
flowchart LR
    A["Internet Client"] --> B["Public IP: 203.0.113.10:8443"]
    B --> C["Router / Firewall"]
    C --> D["DNAT / Port Forwarding"]
    D --> E["192.168.10.20:443"]
    E --> F["Internal Application"]
```

Check:

* Correct public IP address.
* Correct external port.
* Correct internal server address.
* Correct internal port.
* Correct TCP or UDP protocol.
* Firewall permission.
* Return routing.
* Server default gateway.
* Whether the ISP permits inbound connections.
* Whether the connection is affected by carrier-grade NAT.

If the ISP uses carrier-grade NAT, ordinary router port forwarding may not make the service publicly reachable.

For security, expose only the required application port and use appropriate authentication, encryption, and access restrictions.

# 🗁 Step 11: Check Whether the Service Is Bound to Loopback

A frequent application configuration problem occurs when the service listens only on the loopback interface.

Example:

```text
127.0.0.1:3000
```

This means the application accepts connections through the local loopback interface.

Remote clients attempting to connect to the server's LAN address will fail.

For a Node.js application:

```javascript
const http = require("http");

const server = http.createServer((req, res) => {
  res.end("Application is running");
});

server.listen(3000, "0.0.0.0", () => {
  console.log("Server listening on port 3000");
});
```

Binding to `0.0.0.0` makes the application listen on all IPv4 interfaces.

For an Express application:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Application is running");
});

app.listen(3000, "0.0.0.0", () => {
  console.log("Server listening on port 3000");
});
```

For a production environment, use the intended interface and network exposure policy rather than automatically exposing development services to every interface.

After changing the bind address, restart the application and verify the listening socket.

# 🗁 Step 12: Check Docker Port Publishing

A container may expose a port internally without publishing it to the Docker host.

Inspect running containers:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect my-container
```

Example Docker command:

```bash
docker run -d \
  --name web-app \
  -p 8080:80 \
  nginx
```

This maps:

```text
Host Port:      8080
Container Port: 80
Protocol:       TCP
```

Access the application through:

```text
http://localhost:8080
```

For Docker Compose:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
```

Verify published ports:

```bash
docker port web-app
```

Inspect Docker network configuration:

```bash
docker network inspect bridge
```

Common Docker port problems:

* Missing `ports` configuration.
* Incorrect host port.
* Incorrect container port.
* Application listening only on container loopback.
* Container process not running.
* Host firewall blocking the published port.
* Incorrect Docker network.
* Port already allocated by another process.

A Dockerfile `EXPOSE` instruction documents the intended container port but does not publish it automatically.

# 🗁 Step 13: Check Kubernetes Service and Ingress Ports

Kubernetes applications can be inaccessible when Service, Pod, or Ingress port mappings are incorrect.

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

Example Service configuration:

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
      targetPort: 8080
  type: ClusterIP
```

Understand the port fields:

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Kubernetes Service |
| `targetPort` | Port where the application listens in the Pod |
| `nodePort` | Port exposed on cluster nodes for a NodePort Service |

Check Service endpoints:

```bash
kubectl get endpoints my-service
```

On newer Kubernetes versions, inspect EndpointSlices:

```bash
kubectl get endpointslices
```

Investigate:

* Incorrect Service selector.
* Missing ready Pods.
* Incorrect `targetPort`.
* Application listening on the wrong port.
* NetworkPolicy restrictions.
* Ingress controller configuration.
* Load balancer health checks.
* Incorrect NodePort access.

A ClusterIP Service is normally accessible only from within the cluster unless additional routing or exposure is configured.

# 🗁 Step 14: Check Reverse Proxy Configuration

A reverse proxy may accept traffic on one port and forward it to a backend service on another port.

Example:

```text
Client
  |
  | TCP 443
  v
Nginx Reverse Proxy
  |
  | TCP 3000
  v
Backend Application
```

If the proxy is reachable but the backend is unavailable, users may receive HTTP `502 Bad Gateway` or `504 Gateway Timeout`.

Inspect Nginx configuration:

```bash
sudo nginx -t
```

Check service status:

```bash
sudo systemctl status nginx
```

Inspect logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Example reverse proxy configuration:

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

* Proxy listener port.
* Backend destination address.
* Backend port.
* Backend service status.
* Proxy firewall rules.
* Backend firewall rules.
* DNS and virtual host configuration.

Test the backend directly from the proxy server:

```bash
curl -v http://127.0.0.1:3000/
```

# 🗁 Step 15: Check Source IP Restrictions

Some services accept connections only from approved source IP addresses.

Examples include:

* Database servers.
* SSH servers.
* Administrative dashboards.
* Internal APIs.
* Management interfaces.
* Cloud security groups.

A connection may work from one client but fail from another because the source address is not permitted.

Inspect the actual client source address:

Windows:

```powershell
ipconfig
```

Linux:

```bash
ip addr
```

Inspect firewall rules and application access-control configuration.

For database applications, inspect database listener and client access rules.

For example, PostgreSQL uses `pg_hba.conf` to control client authentication and network access.

A service can be listening correctly while rejecting a client because of source restrictions or authentication policy.

Differentiate network-level blocking from application-level rejection.

# 🗁 Step 16: Investigate TCP Connection Failures

TCP connection failures can provide useful clues.

| Observation | Possible Explanation |
|---|---|
| Immediate connection refusal | No listener or active rejection |
| Connection timeout | Filtering, routing issue, or unresponsive destination |
| Connection succeeds but HTTP fails | Application or HTTP configuration problem |
| Connection works locally only | Bind address or host firewall |
| Connection works from one subnet only | Firewall, ACL, or routing restriction |
| Connection closes immediately | Application or protocol mismatch |
| TLS handshake fails | Certificate, TLS, or protocol configuration |

Use a verbose connection test:

```bash
nc -vz -w 5 192.168.10.20 8080
```

Inspect HTTP behavior:

```bash
curl -v http://192.168.10.20:8080/
```

For HTTPS:

```bash
curl -vk https://192.168.10.20:443/
```

The `-k` option disables certificate verification for diagnostic purposes. Do not use it as a permanent production configuration.

# 🗁 Step 17: Investigate UDP Port Connectivity

UDP does not provide the same connection feedback as TCP.

A UDP probe may be sent successfully without receiving a response.

Use netcat where supported:

```bash
nc -vzu 192.168.10.20 53
```

For more detailed UDP testing, use protocol-specific tools when possible.

DNS example:

```bash
dig @192.168.10.20 example.com
```

NTP example:

```bash
ntpdate -q 192.168.10.20
```

The availability of `ntpdate` depends on the operating system and installed packages.

Inspect UDP listeners on Linux:

```bash
sudo ss -lnup
```

On Windows:

```powershell
Get-NetUDPEndpoint
```

Use packet capture to confirm whether UDP requests reach the destination and whether responses return.

Do not interpret an empty UDP response as definitive proof that the port is closed. The service may silently ignore requests, or a firewall may drop packets.

# 🗁 Step 18: Inspect Network Traffic with Packet Capture

Packet capture helps determine whether connection requests reach the server and whether responses leave it.

On Linux:

```bash
sudo tcpdump -i eth0 -nn host 192.168.10.20 and port 8080
```

Capture only TCP traffic:

```bash
sudo tcpdump -i eth0 -nn tcp port 8080
```

Capture UDP traffic:

```bash
sudo tcpdump -i eth0 -nn udp port 53
```

Save the capture:

```bash
sudo tcpdump -i eth0 -w port-connectivity.pcap
```

Useful Wireshark display filters:

```text
tcp.port == 8080
```

```text
udp.port == 53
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

Interpret common packet patterns:

| Packet Observation | Possible Meaning |
|---|---|
| SYN reaches server, SYN-ACK returns | Server accepts TCP connection attempt |
| SYN reaches server, RST returns | Port closed or connection actively rejected |
| SYN reaches server, no response | Host firewall, filtering, or server-side issue |
| SYN never reaches server | Routing, upstream firewall, NAT, or client-side issue |
| SYN-ACK leaves server but client never receives it | Return-path or intermediate filtering problem |
| TCP handshake succeeds | Transport connection established |

Capture traffic on both client and server when possible. Comparing both sides helps identify where packets disappear.

# 🗁 Step 19: Check Port Conflicts on the Server

Another process may already occupy the required port.

Linux:

```bash
sudo lsof -i :8080
```

```bash
sudo ss -lntp | grep ':8080'
```

Windows:

```powershell
netstat -ano | findstr :8080
```

Find the process:

```powershell
Get-Process -Id 1234
```

Replace `1234` with the actual process ID.

macOS:

```bash
sudo lsof -nP -i :8080
```

Possible solutions:

* Stop the unintended process.
* Change the application port.
* Update reverse proxy configuration.
* Update container port mappings.
* Update firewall rules.
* Update service discovery configuration.

Do not terminate a process until its purpose and dependencies are understood.

# 🗁 Step 20: Check Listening Backlog and Connection Limits

A service may be listening but unable to accept new connections because of resource limits or application overload.

Investigate:

* Application worker capacity.
* Connection pool limits.
* TCP listen backlog.
* File descriptor limits.
* Operating system resource limits.
* Reverse proxy connection limits.
* Load balancer connection limits.
* Service health.

Linux socket summary:

```bash
ss -s
```

Inspect the listening socket:

```bash
sudo ss -lntp
```

Inspect open files for a process:

```bash
sudo lsof -p 1234
```

Replace `1234` with the actual process ID.

Check system logs:

```bash
sudo journalctl -p warning -n 100 --no-pager
```

On Windows, inspect application logs and system resource usage through Event Viewer and Performance Monitor.

Increasing connection limits without understanding the cause may hide an application-level resource problem.

# 🗁 Step 21: Check Whether the ISP or Upstream Network Blocks the Port

Some ISPs and upstream network providers restrict inbound connections or specific traffic types.

Possible reasons include:

* Residential service restrictions.
* Carrier-grade NAT.
* ISP filtering.
* Upstream firewall policies.
* Routing limitations.
* Public IP address changes.
* Incorrect public DNS records.

To investigate:

* Verify the assigned public IP address.
* Check whether the router has a public WAN address.
* Compare the router WAN address with the externally observed public address.
* Inspect NAT and port-forwarding rules.
* Check the ISP's service policy.
* Test from an independent external network.
* Review upstream firewall logs.

If the router's WAN address belongs to a private or shared address range, direct inbound access may not be possible without an appropriate public IP or alternative connectivity arrangement.

# 🗁 Step 22: Follow a Structured Troubleshooting Workflow

Use the following workflow to isolate the problem systematically.

```mermaid
flowchart TD
    A["Start Port Connectivity Troubleshooting"] --> B["Confirm Destination IP, Protocol, and Port"]
    B --> C["Check Server Reachability"]
    C --> D["Verify Application Service Status"]
    D --> E{"Service Running?"}
    E -->|No| F["Start Service and Inspect Logs"]
    E -->|Yes| G["Check Listening Socket"]
    F --> G
    G --> H{"Listening on Expected Port?"}
    H -->|No| I["Correct Application Bind and Port Configuration"]
    H -->|Yes| J["Test Port Locally"]
    I --> J
    J --> K{"Local Test Successful?"}
    K -->|No| L["Inspect Application and Host Firewall"]
    K -->|Yes| M["Test from Remote Client"]
    L --> M
    M --> N{"Remote Test Successful?"}
    N -->|Yes| O["Verify Application Protocol and Response"]
    N -->|No| P["Inspect Host and Network Firewalls"]
    P --> Q["Check Routing, NAT, and Cloud Rules"]
    Q --> R["Capture Network Traffic"]
    R --> S["Identify Blocking Point"]
    S --> T["Apply Targeted Correction"]
    T --> M
    O --> U["Document Root Cause and Resolution"]
```

# 🗁 Common Port Connectivity Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Port appears closed | No service listening | Start or configure the service |
| Port times out | Firewall or routing issue | Inspect network path and filtering |
| Local access works but remote access fails | Loopback binding or firewall | Check bind address and inbound rules |
| Service works on LAN but not internet | Missing NAT or upstream restriction | Inspect port forwarding and public connectivity |
| Docker application inaccessible | Port not published | Configure Docker port mapping |
| Kubernetes Service inaccessible | Incorrect selector or target port | Inspect Service and Pod endpoints |
| HTTPS port inaccessible | Incorrect listener or TLS configuration | Verify port 443 and certificate setup |
| Database port inaccessible | Host firewall or database access rules | Verify listener and source restrictions |
| SSH port inaccessible | SSH service stopped or filtered | Check SSH daemon and firewall |
| UDP service appears unreachable | No response or filtering | Use protocol-specific tests and packet capture |
| Port occupied | Another process owns the socket | Identify the process and resolve the conflict |
| Cloud VM port inaccessible | Security group or network ACL | Correct cloud network access rules |
| Reverse proxy returns 502 | Backend unavailable | Verify backend listener and proxy target |
| Intermittent port failures | Resource exhaustion or unstable network | Inspect connection limits and packet loss |

# 🗁 Prevention and Best Practices

**Application configuration**

* Document every application listener.
* Use consistent port assignments.
* Bind services to the intended interfaces.
* Avoid exposing development servers unnecessarily.
* Monitor service health.
* Maintain application and service logs.
* Use process supervision and automatic recovery where appropriate.

**Firewall management**

* Apply least-privilege firewall rules.
* Restrict access by source subnet where possible.
* Separate administrative and public-facing services.
* Review firewall rule order.
* Remove obsolete rules.
* Monitor denied connections.
* Document firewall changes.

**Network infrastructure**

* Maintain network diagrams.
* Document NAT and port-forwarding rules.
* Monitor routing and ACL changes.
* Verify VLAN policies.
* Review cloud security rules.
* Test connectivity after infrastructure changes.

**Security**

* Avoid exposing unnecessary ports.
* Use encrypted protocols.
* Restrict SSH and RDP access.
* Use VPN or private connectivity for administration.
* Monitor unexpected listening services.
* Patch exposed applications.
* Review externally accessible services regularly.

**Monitoring**

* Monitor critical TCP and UDP services.
* Use application health checks.
* Monitor connection failures.
* Track service availability.
* Alert on unexpected listener changes.
* Review firewall and application logs.

# 🗁 Troubleshooting Checklist

* [ ] Confirm the destination IP address.
* [ ] Confirm the destination port.
* [ ] Confirm TCP or UDP protocol.
* [ ] Verify hostname resolution.
* [ ] Check basic server reachability.
* [ ] Verify that the application service is running.
* [ ] Inspect the listening socket.
* [ ] Confirm the service binds to the correct interface.
* [ ] Test the port locally on the server.
* [ ] Test the port from a remote client.
* [ ] Inspect host firewall rules.
* [ ] Inspect network firewall and ACL policies.
* [ ] Verify cloud security rules.
* [ ] Check NAT and port-forwarding configuration.
* [ ] Verify Docker port publishing if containers are involved.
* [ ] Inspect Kubernetes Service and endpoint configuration if applicable.
* [ ] Check reverse proxy configuration.
* [ ] Verify source IP restrictions.
* [ ] Investigate port conflicts.
* [ ] Inspect routing and return traffic.
* [ ] Capture packets when the blocking point is unclear.
* [ ] Check application resource limits.
* [ ] Verify external connectivity and ISP restrictions.
* [ ] Confirm the application response after connectivity is restored.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

A port not reachable problem can originate from the application, operating system, firewall, router, cloud network, NAT configuration, container platform, or upstream provider.

Start by verifying the destination address, protocol, and port. Confirm that the application is running and listening on the expected interface. Test locally before testing remotely.

If local connectivity works but remote connectivity fails, investigate host firewalls, network firewalls, routing, NAT, and source restrictions. Use packet capture to identify whether requests reach the server and whether responses return.

After applying a targeted correction, repeat the connectivity test and verify the application-level response. Document the final configuration and keep access limited to the networks and users that require it.

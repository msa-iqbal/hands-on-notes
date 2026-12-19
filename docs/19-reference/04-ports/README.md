# Network Ports Reference

Network ports are logical communication endpoints used by applications and services to exchange data over a network. They help the operating system identify which application or service should receive incoming network traffic.

This section provides a practical reference to commonly used network ports across web services, databases, remote access, email, file sharing, containers, orchestration, monitoring, and software development.

Understanding network ports is essential for software development, system administration, network engineering, DevOps, cybersecurity, firewall configuration, and infrastructure troubleshooting.

# 🗁 What Is a Network Port?

A network port is a logical endpoint associated with a network protocol and an IP address.

For TCP and UDP, port numbers identify the destination application or service on a host.

For example:

```text
https://example.com:443
```

| Component | Value | Description |
|---|---|---|
| Protocol | HTTPS | Application-layer protocol |
| Hostname | `example.com` | Destination host |
| Port | `443` | Destination TCP port |

When a client connects to a web server using HTTPS, the server commonly listens on TCP port `443`.

# 🗁 How Network Ports Work

Network communication commonly uses an IP address, transport protocol, and port number to identify a communication endpoint.

```mermaid
flowchart TD
    A[Client Application] --> B[Network Request]
    B --> C[Destination IP Address]
    C --> D[Transport Protocol]
    D --> E[Destination Port]
    E --> F[Operating System]
    F --> G[Listening Application or Service]
    G --> H[Response]
```

Example:

```text
Client
  |
  | TCP connection
  v
192.168.1.100:52000
  |
  | Destination: 203.0.113.10:443
  v
Web Server
  |
  v
HTTPS Application
```

The client typically uses an ephemeral source port, while the server listens on a known destination port.

# 🗁 TCP and UDP Ports

TCP and UDP are transport-layer protocols that use port numbers.

| Feature | TCP | UDP |
|---|---|---|
| Full name | Transmission Control Protocol | User Datagram Protocol |
| Connection model | Connection-oriented | Connectionless |
| Delivery guarantee | Reliable delivery mechanisms | No delivery guarantee |
| Ordering | Maintains ordered byte stream | No ordering guarantee |
| Retransmission | Supported | Not provided by UDP itself |
| Flow control | Supported | Not provided by UDP itself |
| Typical applications | HTTPS, SSH, SMTP, databases | DNS, DHCP, VoIP, streaming |
| Header size | Minimum 20 bytes | 8 bytes |

Some application protocols can use both TCP and UDP, depending on their implementation and configuration.

# 🗁 Port Number Ranges

The Internet Assigned Numbers Authority (IANA) divides the 16-bit port number space into three ranges.

| Port Range | Category | Description |
|---|---|---|
| `0–1023` | System Ports (Well-Known Ports) | Common standard services |
| `1024–49151` | User Ports (Registered Ports) | Registered application services |
| `49152–65535` | Dynamic and/or Private Ports | Commonly used for temporary client connections |

A port number is a 16-bit unsigned value, so the theoretical range is:

```text
0–65535
```

Port `0` is reserved and is not normally used as a destination port for ordinary application services.

# 🗁 Common Port Categories

| Category | Purpose |
|---|---|
| Web Ports | HTTP, HTTPS, web applications |
| Database Ports | Database client connections |
| SSH and Remote Access | Secure administration and remote sessions |
| Mail Ports | Email delivery and retrieval |
| File Sharing Ports | File transfer and network file access |
| Container and Orchestration Ports | Docker, Kubernetes, and related services |
| Monitoring Ports | Metrics collection and monitoring systems |
| Development Ports | Local development servers and debugging tools |

# 🗁 Common Network Ports at a Glance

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
| 69 | UDP | TFTP |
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
| 514 | UDP | Syslog |
| 587 | TCP | SMTP Submission |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 1433 | TCP | Microsoft SQL Server |
| 1521 | TCP | Oracle Database Listener |
| 2049 | TCP/UDP | NFS |
| 3306 | TCP | MySQL |
| 3389 | TCP | Remote Desktop Protocol |
| 5432 | TCP | PostgreSQL |
| 5672 | TCP | AMQP |
| 5900 | TCP | VNC |
| 6379 | TCP | Redis |
| 6443 | TCP | Kubernetes API Server |
| 8080 | TCP | Alternative HTTP / Web Application |
| 8443 | TCP | Alternative HTTPS |
| 9090 | TCP | Prometheus |
| 9200 | TCP | Elasticsearch HTTP API |
| 27017 | TCP | MongoDB |

Port assignments and defaults can vary by product, deployment, and configuration. A service may listen on a different port, and the presence of a port does not prove that a service is running.

# 🗁 How to Check Listening Ports

Linux provides several tools for inspecting network ports and listening services.

**Using `ss`:**

```bash
# Display listening TCP and UDP sockets
sudo ss -tuln

# Display listening TCP sockets
sudo ss -tln

# Display listening UDP sockets
sudo ss -uln

# Display process information
sudo ss -tulnp

# Display all TCP connections
sudo ss -tan
```

**Using `lsof`:**

```bash
# Display listening network ports
sudo lsof -i -P -n

# Check a specific port
sudo lsof -i :8080

# Display TCP listening services
sudo lsof -iTCP -sTCP:LISTEN -P -n
```

**Using `netstat`:**

```bash
# Display listening TCP and UDP ports
sudo netstat -tulnp

# Display all network connections
sudo netstat -an
```

`netstat` is provided by the `net-tools` package and may not be installed by default. `ss` is generally preferred on modern Linux systems.

# 🗁 How to Test a Network Port

**Using Netcat:**

```bash
# Test TCP port 443
nc -vz example.com 443

# Test TCP port 22
nc -vz 192.168.1.100 22

# Listen on TCP port 8080
nc -l 8080
```

**Using Nmap:**

```bash
# Scan one port
nmap -p 443 example.com

# Scan multiple ports
nmap -p 22,80,443 example.com

# Scan a range of ports
nmap -p 1-1000 192.168.1.100

# Detect service versions
nmap -sV -p 80,443 example.com

# Scan common TCP ports
nmap 192.168.1.100
```

Only scan systems and networks you are authorized to assess.

# 🗁 Common Port Troubleshooting

| Problem | Possible Cause | Investigation |
|---|---|---|
| Connection refused | No service listening or active rejection | Check the service and listening socket |
| Connection timed out | Firewall, routing, or unreachable host | Check network path and firewall rules |
| Address already in use | Another process owns the port | Identify the process using `ss` or `lsof` |
| Service unreachable externally | Service bound to loopback or blocked by firewall | Inspect listening address and firewall |
| Port appears open but application fails | Application-level error or incorrect protocol | Inspect application logs and protocol configuration |
| DNS resolution failure | DNS configuration or resolver issue | Test DNS resolution |
| Intermittent connection failures | Network instability or resource constraints | Inspect logs, connection states, and network metrics |

# 🗁 Linux Firewall Port Management

Linux firewall tools can control which network ports are accessible.

**UFW examples:**

```bash
# Check firewall status
sudo ufw status verbose

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP
sudo ufw allow 80/tcp

# Allow HTTPS
sudo ufw allow 443/tcp

# Allow a custom TCP port
sudo ufw allow 8080/tcp

# Allow a custom UDP port
sudo ufw allow 51820/udp

# Remove a firewall rule
sudo ufw delete allow 8080/tcp

# Reload firewall rules
sudo ufw reload
```

**Firewalld examples:**

```bash
# Check firewall status
sudo firewall-cmd --state

# List active firewall rules
sudo firewall-cmd --list-all

# Allow HTTP permanently
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS permanently
sudo firewall-cmd --permanent --add-service=https

# Allow TCP port 8080 permanently
sudo firewall-cmd --permanent --add-port=8080/tcp

# Reload firewall configuration
sudo firewall-cmd --reload

# Remove TCP port 8080
sudo firewall-cmd --permanent --remove-port=8080/tcp
```

A firewall rule allowing a port does not automatically start a service or make it listen on that port.

# 🗁 Port Forwarding and NAT

Network Address Translation (NAT) allows a router or firewall to translate addresses and ports between networks.

Port forwarding directs incoming traffic on a particular public address and port to an internal host and port.

```mermaid
flowchart TD
    A[Internet Client] --> B[Public IP: 203.0.113.10]
    B --> C[Router or Firewall]
    C --> D[NAT Port Forwarding]
    D --> E[Private IP: 192.168.1.100]
    E --> F[Internal Web Server: TCP 80]
```

Example port-forwarding rule:

| Setting | Value |
|---|---|
| Protocol | TCP |
| External Port | `8080` |
| Internal IP | `192.168.1.100` |
| Internal Port | `80` |
| Purpose | Expose an internal web server through the router |

Port forwarding should be configured with appropriate access controls and only for services that need external access.

# 🗁 Security Considerations

* Expose only the ports required by the application.
* Avoid exposing administrative interfaces directly to the public internet.
* Prefer SSH over Telnet for remote administration.
* Use encrypted protocols such as HTTPS, SFTP, and IMAPS.
* Restrict database ports to trusted application networks.
* Use firewall rules to limit source addresses where practical.
* Disable unused services and close unnecessary listening ports.
* Monitor exposed services and investigate unexpected listeners.
* Keep network-facing applications and operating systems updated.
* Use VPNs or private network access for sensitive internal services.
* Remember that changing a default port does not replace authentication, encryption, or access controls.
* Regularly review firewall rules, NAT mappings, and cloud security groups.

# 🗁 Reference Standards and Resources

| Resource | Purpose |
|---|---|
| IANA Service Name and Transport Protocol Port Number Registry | Official port assignments |
| RFC 6335 | Service Name and Transport Protocol Port Number Registry procedures |
| RFC 793 | TCP specification (historical; TCP has since been updated by later RFCs) |
| RFC 768 | User Datagram Protocol specification |
| RFC 9293 | Current core TCP specification |
| Linux `ss` manual | Socket inspection |
| Nmap documentation | Network discovery and port scanning |

Official resources:

* [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
* [RFC 6335](https://www.rfc-editor.org/rfc/rfc6335)
* [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293)
* [RFC 768](https://www.rfc-editor.org/rfc/rfc768)
* [Nmap Reference Guide](https://nmap.org/book/man.html)
* [Linux `ss` Manual](https://man7.org/linux/man-pages/man8/ss.8.html)

# 🗁 Files in This Section

| File | Description |
|---|---|
| `README.md` | Overview of network ports and this reference section |
| `01-common-ports.md` | Common network ports and their services |
| `02-web-ports.md` | HTTP, HTTPS, proxies, and web application ports |
| `03-database-ports.md` | Database server ports |
| `04-ssh-and-remote-access.md` | SSH and remote administration ports |
| `05-mail-ports.md` | Email transmission and retrieval ports |
| `06-file-sharing-ports.md` | File transfer and network file-sharing ports |
| `07-container-and-orchestration-ports.md` | Docker and Kubernetes ports |
| `08-monitoring-ports.md` | Monitoring, metrics, and observability ports |
| `09-development-ports.md` | Common software development ports |

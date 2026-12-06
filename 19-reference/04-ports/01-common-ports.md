# Common Network Ports

Common network ports are standardized communication endpoints used by operating systems, applications, and network services. They allow clients and servers to communicate using well-known transport protocols such as TCP and UDP.

Knowing common port numbers is essential for configuring firewalls, troubleshooting connectivity, deploying applications, managing servers, and securing network infrastructure.

This document provides a categorized reference to frequently encountered network ports, their protocols, default services, and practical administration commands.

# 🗁 Understanding Port Numbers

A port number identifies a communication endpoint associated with a transport protocol on a host.

TCP and UDP use 16-bit port numbers, ranging from `0` to `65535`.

A network endpoint is commonly identified by:

```text
IP Address + Transport Protocol + Port Number
```

Example:

```text
192.168.1.100:443
```

This represents a service reachable at IP address `192.168.1.100` using port `443`. The transport protocol must also be known to identify the complete endpoint.

# 🗁 Port Number Ranges

The Internet Assigned Numbers Authority (IANA) defines three major port ranges.

| Range | Category | Description |
|---|---|---|
| `0–1023` | System Ports | Well-known ports assigned to standard services |
| `1024–49151` | User Ports | Registered ports used by applications and services |
| `49152–65535` | Dynamic/Private Ports | Commonly used for temporary client-side connections |

Port `0` is reserved and is not normally assigned to an application service.

# 🗁 Common Network Ports Overview

The following table lists frequently encountered ports.

| Port | Protocol | Service | Purpose |
|---:|---|---|---|
| 20 | TCP | FTP Data | FTP data transfer in active mode |
| 21 | TCP | FTP Control | FTP command and control channel |
| 22 | TCP | SSH | Secure remote administration |
| 23 | TCP | Telnet | Unencrypted remote terminal access |
| 25 | TCP | SMTP | Email transfer between mail servers |
| 49 | TCP | TACACS+ | Network device authentication and authorization |
| 53 | TCP/UDP | DNS | Domain name resolution |
| 67 | UDP | DHCP Server | DHCP address assignment service |
| 68 | UDP | DHCP Client | DHCP client communication |
| 69 | UDP | TFTP | Trivial File Transfer Protocol |
| 80 | TCP | HTTP | Unencrypted web traffic |
| 88 | TCP/UDP | Kerberos | Network authentication |
| 110 | TCP | POP3 | Email retrieval |
| 111 | TCP/UDP | RPCbind | Remote procedure call service mapping |
| 119 | TCP | NNTP | Network News Transfer Protocol |
| 123 | UDP | NTP | Network time synchronization |
| 135 | TCP | MS RPC Endpoint Mapper | Microsoft RPC endpoint mapping |
| 137 | UDP | NetBIOS Name Service | NetBIOS name resolution |
| 138 | UDP | NetBIOS Datagram Service | NetBIOS datagram communication |
| 139 | TCP | NetBIOS Session Service | NetBIOS session communication |
| 143 | TCP | IMAP | Email access and synchronization |
| 161 | UDP | SNMP | Network management queries |
| 162 | UDP | SNMP Trap | Network monitoring notifications |
| 179 | TCP | BGP | Border Gateway Protocol |
| 194 | TCP | IRC | Internet Relay Chat |
| 389 | TCP/UDP | LDAP | Directory service access |
| 443 | TCP | HTTPS | Encrypted web traffic |
| 445 | TCP | SMB | Windows file and printer sharing |
| 465 | TCP | SMTP over TLS | Email submission using implicit TLS |
| 500 | UDP | IKE | IPsec key exchange |
| 514 | UDP | Syslog | Traditional syslog message transport |
| 515 | TCP | LPD | Line Printer Daemon |
| 520 | UDP | RIP | Routing Information Protocol |
| 546 | UDP | DHCPv6 Client | DHCPv6 client communication |
| 547 | UDP | DHCPv6 Server | DHCPv6 server communication |
| 587 | TCP | SMTP Submission | Email submission |
| 631 | TCP/UDP | IPP | Internet Printing Protocol |
| 636 | TCP | LDAPS | LDAP over TLS |
| 989 | TCP | FTPS Data | FTP over TLS data channel |
| 990 | TCP | FTPS Control | FTP over TLS control channel |
| 993 | TCP | IMAPS | IMAP over TLS |
| 995 | TCP | POP3S | POP3 over TLS |
| 1080 | TCP | SOCKS Proxy | SOCKS proxy connections |
| 1194 | TCP/UDP | OpenVPN | OpenVPN, depending on configuration |
| 1433 | TCP | Microsoft SQL Server | Database connectivity |
| 1521 | TCP | Oracle Listener | Oracle Database client connections |
| 1701 | UDP | L2TP | Layer 2 Tunneling Protocol |
| 1723 | TCP | PPTP | Point-to-Point Tunneling Protocol control |
| 1812 | UDP | RADIUS Authentication | Network authentication |
| 1813 | UDP | RADIUS Accounting | Network accounting |
| 2049 | TCP/UDP | NFS | Network File System |
| 2082 | TCP | cPanel | Unencrypted cPanel interface, when enabled |
| 2083 | TCP | cPanel SSL | Secure cPanel interface |
| 2086 | TCP | WHM | Unencrypted WHM interface, when enabled |
| 2087 | TCP | WHM SSL | Secure WHM interface |
| 2181 | TCP | Apache ZooKeeper | ZooKeeper client connections |
| 2375 | TCP | Docker API | Docker remote API without TLS |
| 2376 | TCP | Docker API TLS | Docker remote API with TLS |
| 3000 | TCP | Development Web Server | Common application development port |
| 3306 | TCP | MySQL | MySQL database connections |
| 3389 | TCP/UDP | RDP | Remote Desktop Protocol |
| 3690 | TCP | Subversion | SVN version control |
| 4369 | TCP | Erlang EPMD | Erlang Port Mapper Daemon |
| 5000 | TCP | Development Web Server | Common development application port |
| 5432 | TCP | PostgreSQL | PostgreSQL database connections |
| 5672 | TCP | AMQP | RabbitMQ and AMQP messaging |
| 5900 | TCP | VNC | Remote desktop access |
| 5985 | TCP | WinRM HTTP | Windows Remote Management |
| 5986 | TCP | WinRM HTTPS | Secure Windows Remote Management |
| 6379 | TCP | Redis | Redis database and cache |
| 6443 | TCP | Kubernetes API Server | Kubernetes control-plane API |
| 6667 | TCP | IRC | Internet Relay Chat |
| 8000 | TCP | Development Web Server | Common development server |
| 8080 | TCP | Alternative HTTP | Web applications and proxy services |
| 8081 | TCP | Alternative HTTP | Application-specific web service |
| 8443 | TCP | Alternative HTTPS | Secure web application |
| 8888 | TCP | Jupyter Notebook | Jupyter development interface, by default |
| 9000 | TCP | Application Service | Common application and development port |
| 9090 | TCP | Prometheus | Prometheus web interface, by default |
| 9200 | TCP | Elasticsearch HTTP API | Elasticsearch REST API |
| 9300 | TCP | Elasticsearch Transport | Elasticsearch node-to-node transport |
| 9418 | TCP | Git Protocol | Git native protocol |
| 11211 | TCP/UDP | Memcached | Distributed memory caching |
| 15672 | TCP | RabbitMQ Management | RabbitMQ management interface |
| 27017 | TCP | MongoDB | MongoDB database connections |

**Important:** The table describes common or registered defaults, not an exhaustive list of every port assignment. Actual service configurations can use different ports and transport protocols.

# 🗁 Web and HTTP Ports

Web applications use ports to receive browser and API requests.

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 80 | TCP | HTTP | Standard unencrypted HTTP |
| 443 | TCP | HTTPS | HTTPS over TCP |
| 443 | UDP | HTTP/3 | HTTP over QUIC |
| 3000 | TCP | Development Server | Common frontend and backend development port |
| 4000 | TCP | Development Server | Common application development port |
| 5000 | TCP | Development Server | Common Flask and other application development port |
| 5173 | TCP | Vite | Default Vite development server port |
| 8000 | TCP | Development Server | Common Python and web application port |
| 8080 | TCP | Alternative HTTP | Application servers and proxies |
| 8081 | TCP | Alternative HTTP | Application-specific service |
| 8443 | TCP | Alternative HTTPS | Secure alternative web port |
| 8888 | TCP | Jupyter | Jupyter Notebook default port |

# 🗁 Remote Access Ports

Remote administration services use network ports to provide terminal, desktop, or management access.

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 22 | TCP | SSH | Secure shell access |
| 23 | TCP | Telnet | Unencrypted remote terminal |
| 3389 | TCP/UDP | RDP | Windows Remote Desktop |
| 5900 | TCP | VNC | Remote desktop access |
| 5985 | TCP | WinRM | Windows Remote Management over HTTP |
| 5986 | TCP | WinRM | Windows Remote Management over HTTPS |

# 🗁 Email Ports

Email services use different ports for server-to-server transfer, message submission, and mailbox retrieval.

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 25 | TCP | SMTP | Mail transfer between servers |
| 110 | TCP | POP3 | Mail retrieval |
| 143 | TCP | IMAP | Mailbox access |
| 465 | TCP | SMTP over TLS | Submission using implicit TLS |
| 587 | TCP | SMTP Submission | Authenticated message submission |
| 993 | TCP | IMAPS | IMAP over TLS |
| 995 | TCP | POP3S | POP3 over TLS |

# 🗁 Database Ports

Database servers listen on network ports to accept client connections.

| Port | Protocol | Database | Description |
|---:|---|---|---|
| 1433 | TCP | Microsoft SQL Server | Default database listener |
| 1521 | TCP | Oracle Database | Common Oracle listener port |
| 3306 | TCP | MySQL | Default MySQL port |
| 5432 | TCP | PostgreSQL | Default PostgreSQL port |
| 6379 | TCP | Redis | Default Redis port |
| 9042 | TCP | Apache Cassandra | Native client protocol |
| 9200 | TCP | Elasticsearch | HTTP REST API |
| 9300 | TCP | Elasticsearch | Internal transport communication |
| 11211 | TCP/UDP | Memcached | Cache service |
| 27017 | TCP | MongoDB | Default MongoDB port |

# 🗁 File Transfer and Sharing Ports

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 20 | TCP | FTP Data | Active FTP data channel |
| 21 | TCP | FTP Control | FTP control channel |
| 22 | TCP | SFTP/SCP | Secure file transfer over SSH |
| 69 | UDP | TFTP | Trivial File Transfer |
| 137 | UDP | NetBIOS Name Service | NetBIOS name resolution |
| 138 | UDP | NetBIOS Datagram Service | NetBIOS datagrams |
| 139 | TCP | NetBIOS Session Service | NetBIOS sessions |
| 445 | TCP | SMB | Windows file sharing |
| 2049 | TCP/UDP | NFS | Network file sharing |
| 873 | TCP | Rsync | Rsync daemon protocol |

# 🗁 Network Infrastructure Ports

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 53 | TCP/UDP | DNS | Domain name resolution |
| 67 | UDP | DHCP Server | IPv4 address assignment |
| 68 | UDP | DHCP Client | IPv4 client communication |
| 123 | UDP | NTP | Time synchronization |
| 161 | UDP | SNMP | Network device monitoring |
| 162 | UDP | SNMP Trap | Monitoring notifications |
| 179 | TCP | BGP | Inter-network routing |
| 389 | TCP/UDP | LDAP | Directory access |
| 500 | UDP | IKE | IPsec key exchange |
| 514 | UDP | Syslog | System log messages |
| 1812 | UDP | RADIUS | Authentication |
| 1813 | UDP | RADIUS | Accounting |

# 🗁 Container and Orchestration Ports

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 2375 | TCP | Docker API | Docker remote API without TLS |
| 2376 | TCP | Docker API TLS | Secure Docker remote API |
| 4243 | TCP | Docker API | Legacy or custom Docker API configurations |
| 6443 | TCP | Kubernetes API Server | Kubernetes control-plane API |
| 2379 | TCP | etcd Client API | etcd client communication |
| 2380 | TCP | etcd Peer API | etcd peer communication |
| 10250 | TCP | Kubernetes Kubelet | Kubelet API |
| 10257 | TCP | kube-controller-manager | Controller manager secure endpoint |
| 10259 | TCP | kube-scheduler | Scheduler secure endpoint |
| 30000–32767 | TCP/UDP | Kubernetes NodePort | Default NodePort allocation range |

These ports may vary by Kubernetes distribution, cluster configuration, and deployment architecture.

# 🗁 Monitoring and Observability Ports

| Port | Protocol | Service | Description |
|---:|---|---|---|
| 9090 | TCP | Prometheus | Prometheus web interface |
| 9093 | TCP | Alertmanager | Alertmanager web interface |
| 9100 | TCP | Node Exporter | Linux host metrics |
| 9115 | TCP | Blackbox Exporter | Endpoint probing metrics |
| 9187 | TCP | PostgreSQL Exporter | PostgreSQL metrics |
| 9121 | TCP | Redis Exporter | Redis metrics |
| 8086 | TCP | InfluxDB | InfluxDB HTTP API in common configurations |
| 3000 | TCP | Grafana | Grafana web interface, by default |
| 3100 | TCP | Loki | Loki HTTP API, by default |
| 16686 | TCP | Jaeger UI | Jaeger query interface |

# 🗁 Development and Application Ports

Many development frameworks use conventional default ports.

| Port | Protocol | Application | Description |
|---:|---|---|---|
| 3000 | TCP | Node.js / React | Common development server |
| 4000 | TCP | Express / Application | Custom application server |
| 4200 | TCP | Angular CLI | Angular development server |
| 5000 | TCP | Flask | Flask development server |
| 5173 | TCP | Vite | Vite development server |
| 8000 | TCP | Django / Python | Common development server |
| 8080 | TCP | Java / Tomcat | Common web application port |
| 8081 | TCP | Application Server | Alternative development port |
| 8888 | TCP | Jupyter Notebook | Notebook interface |
| 9000 | TCP | PHP-FPM / Application | Common service port; PHP-FPM commonly uses a Unix socket or TCP |
| 9229 | TCP | Node.js Inspector | Node.js debugging interface |
| 27017 | TCP | MongoDB | Local database development |

These are common conventions rather than mandatory assignments. Frameworks and applications can be configured to listen on other ports.

# 🗁 How to Check Whether a Port Is Open

**Using `ss`:**

```bash
# Show all listening TCP and UDP sockets
sudo ss -tuln

# Show listening TCP ports
sudo ss -tln

# Show listening UDP ports
sudo ss -uln

# Show listening ports with process information
sudo ss -tulnp

# Check whether TCP port 8080 is listening
sudo ss -tlnp | grep ':8080'
```

**Using `lsof`:**

```bash
# Identify the process using port 8080
sudo lsof -i :8080

# Show TCP listening services
sudo lsof -iTCP -sTCP:LISTEN -P -n

# Show all network connections
sudo lsof -i -P -n
```

**Using Netcat:**

```bash
# Test TCP port 443 on a remote host
nc -vz example.com 443

# Test TCP port 22
nc -vz 192.168.1.100 22

# Test a local service
nc -vz localhost 8080
```

**Using Nmap:**

```bash
# Scan one port
nmap -p 443 example.com

# Scan multiple ports
nmap -p 22,80,443 192.168.1.100

# Scan a port range
nmap -p 1-1000 192.168.1.100

# Detect service versions
nmap -sV -p 22,80,443 192.168.1.100
```

Only scan systems and networks you are authorized to assess.

# 🗁 How to Identify Which Process Uses a Port

A port conflict occurs when an application attempts to bind to a port that another process is already using.

**Find the process:**

```bash
# Identify process using port 3000
sudo lsof -i :3000

# Alternative using ss
sudo ss -ltnp | grep ':3000'

# Find process ID using fuser
sudo fuser -n tcp 3000
```

**Example output:**

```text
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node     2450 user   20u  IPv4  ...        0t0  TCP *:3000 (LISTEN)
```

The output indicates that a Node.js process is listening on port `3000`.

**Stop the process when appropriate:**

```bash
# Gracefully terminate process
kill 2450

# Force termination only if necessary
kill -9 2450
```

Before terminating a process, verify what application it belongs to and whether it is safe to stop.

# 🗁 Firewall Configuration Examples

**UFW:**

```bash
# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP and HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow PostgreSQL from an authorized network
sudo ufw allow from 192.168.1.0/24 to any port 5432 proto tcp

# Deny external access to MySQL
sudo ufw deny 3306/tcp

# Show firewall rules
sudo ufw status numbered
```

**Firewalld:**

```bash
# Allow SSH
sudo firewall-cmd --permanent --add-service=ssh

# Allow HTTP
sudo firewall-cmd --permanent --add-service=http

# Allow HTTPS
sudo firewall-cmd --permanent --add-service=https

# Allow custom TCP port
sudo firewall-cmd --permanent --add-port=8080/tcp

# Apply changes
sudo firewall-cmd --reload

# Show active firewall configuration
sudo firewall-cmd --list-all
```

# 🗁 Common Port Troubleshooting Scenarios

| Symptom | Possible Cause | Recommended Check |
|---|---|---|
| Connection refused | Service is not listening or actively rejects connections | Check `ss -tulnp` |
| Connection timed out | Firewall, routing, or unreachable destination | Check connectivity and firewall rules |
| Address already in use | Another process owns the port | Check `lsof -i :PORT` |
| Port is open locally but inaccessible remotely | Service bound only to loopback or network filtering | Inspect listening address and firewall |
| DNS works but application connection fails | Service port or application issue | Test the destination port |
| Port scan reports filtered | Firewall silently drops packets | Inspect network and host firewall policies |
| Application cannot connect to database | Incorrect host, port, credentials, or network policy | Verify connection configuration |
| Intermittent connection failures | Resource limits, unstable network, or application issues | Inspect logs and socket states |

# 🗁 Important Network Port Concepts

**Listening port**

A listening port is a local endpoint waiting for incoming connections or datagrams.

Example:

```bash
sudo ss -ltnp
```

**Ephemeral port**

An ephemeral port is a temporary port typically selected by the operating system for the client side of a connection.

Example:

```text
Client: 192.168.1.10:52341
Server: 203.0.113.20:443
```

Here, `52341` is an example of a client-side ephemeral port.

**Port binding**

Port binding associates an application socket with a local IP address and port.

Example:

```bash
# Application listens on all IPv4 interfaces on port 8080
python3 -m http.server 8080 --bind 0.0.0.0
```

**Loopback binding**

An application bound to `127.0.0.1` accepts connections through the local loopback interface, not directly from remote hosts.

Example:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

**Wildcard binding**

An application bound to `0.0.0.0` listens on all available IPv4 interfaces, subject to operating-system and firewall configuration.

# 🗁 Best Practices

* Maintain an inventory of ports used by servers and applications.
* Document the application, protocol, owner, and purpose of each exposed port.
* Use TCP or UDP according to the application's protocol requirements.
* Avoid exposing databases directly to untrusted networks.
* Restrict administrative services to trusted networks or VPNs.
* Use encrypted protocols for remote access and sensitive communication.
* Check for unexpected listening ports during security reviews.
* Use firewall rules to allow only required traffic.
* Avoid unnecessary port conflicts between applications.
* Monitor services and investigate unexpected connection failures.
* Do not assume a service uses its default port; verify its actual configuration.
* Distinguish between an open port, an accessible service, and a functioning application.
* Review cloud security groups, host firewalls, and router rules together.

# 🗁 Quick Reference

| Port | Service | Protocol |
|---:|---|---|
| 20 | FTP Data | TCP |
| 21 | FTP Control | TCP |
| 22 | SSH | TCP |
| 23 | Telnet | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP/UDP |
| 67 | DHCP Server | UDP |
| 68 | DHCP Client | UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 123 | NTP | UDP |
| 143 | IMAP | TCP |
| 161 | SNMP | UDP |
| 162 | SNMP Trap | UDP |
| 389 | LDAP | TCP/UDP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 465 | SMTP over TLS | TCP |
| 514 | Syslog | UDP |
| 587 | SMTP Submission | TCP |
| 636 | LDAPS | TCP |
| 993 | IMAPS | TCP |
| 995 | POP3S | TCP |
| 1433 | Microsoft SQL Server | TCP |
| 1521 | Oracle Database | TCP |
| 2049 | NFS | TCP/UDP |
| 2375 | Docker API | TCP |
| 2376 | Docker API TLS | TCP |
| 3306 | MySQL | TCP |
| 3389 | RDP | TCP/UDP |
| 5432 | PostgreSQL | TCP |
| 5672 | AMQP | TCP |
| 5900 | VNC | TCP |
| 6379 | Redis | TCP |
| 6443 | Kubernetes API | TCP |
| 8080 | Alternative HTTP | TCP |
| 8443 | Alternative HTTPS | TCP |
| 9090 | Prometheus | TCP |
| 9200 | Elasticsearch HTTP API | TCP |
| 27017 | MongoDB | TCP |

# 🗁 Related Topics

* [Network Ports Reference](./README.md)
* [Web Ports](./02-web-ports.md)
* [Database Ports](./03-database-ports.md)
* [SSH and Remote Access Ports](./04-ssh-and-remote-access.md)
* [Mail Ports](./05-mail-ports.md)
* [File Sharing Ports](./06-file-sharing-ports.md)
* [Container and Orchestration Ports](./07-container-and-orchestration-ports.md)
* [Monitoring Ports](./08-monitoring-ports.md)
* [Development Ports](./09-development-ports.md)

# 🗁 References

* [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
* [RFC 6335 – Service Name and Transport Protocol Port Number Registry](https://www.rfc-editor.org/rfc/rfc6335)
* [RFC 9293 – Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
* [RFC 768 – User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
* [Nmap Reference Guide](https://nmap.org/book/man.html)
* [Linux `ss` Manual](https://man7.org/linux/man-pages/man8/ss.8.html)

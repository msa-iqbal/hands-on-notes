# Servers

Servers are computing systems that provide resources, applications, data, and services to other systems over a network.

They are fundamental components of IT infrastructure because they host websites, APIs, databases, authentication systems, file services, monitoring platforms, and other business workloads.

In DevOps, understanding server architecture, provisioning, configuration, administration, security, and monitoring is essential for operating reliable production environments.

# 🗁 What Is a Server?

A server is a computer system or software process that provides services to clients.

A client sends a request, and the server processes it and returns a response.

Examples:

* A web server delivers web pages.
* An application server executes business logic.
* A database server stores and retrieves information.
* A file server provides shared files.
* A DNS server resolves domain names.
* A mail server handles email communication.

Basic client-server architecture:

```text
       Client 1          Client 2
           |                 |
           v                 v
       Request           Request
           |                 |
           +--------+--------+
                    |
                    v
                [Server]
                    |
                    v
             Process Requests
                    |
                    v
              Return Responses
```

A server can be physical, virtual, cloud-based, or containerized.

# 🗁 How Servers Work

Servers generally operate through a request-response or message-processing model.

A typical HTTP request workflow:

```text
Browser
   |
   | HTTP Request
   v
Web Server
   |
   v
Application Logic
   |
   v
Database Query
   |
   v
Database Response
   |
   v
Application Processing
   |
   v
HTTP Response
   |
   v
Browser
```

The server listens for incoming requests, processes them using the appropriate service, and returns results.

Depending on the workload, a server may handle many concurrent requests.

# 🗁 Types of Servers

Servers are commonly categorized according to their responsibilities.

| Server Type | Primary Responsibility |
|---|---|
| Web Server | Serves HTTP and HTTPS requests |
| Application Server | Executes application logic |
| Database Server | Stores and retrieves data |
| File Server | Provides shared file storage |
| DNS Server | Resolves domain names |
| Mail Server | Handles email services |
| Proxy Server | Forwards requests between systems |
| Load Balancer | Distributes incoming traffic |
| Authentication Server | Verifies identities |
| Monitoring Server | Collects infrastructure metrics |
| Backup Server | Stores backup data |
| Cache Server | Stores frequently accessed data |

A production environment often uses multiple server types working together.

# 🗁 Physical Servers

A physical server is a dedicated hardware system designed to run server workloads.

Typical components include:

* CPU processors.
* RAM modules.
* Storage drives.
* Network interface cards.
* Motherboard.
* Power supply units.
* Cooling fans.
* Hardware controllers.
* Remote management interfaces.

<text id="physical-server-placeholder" color="secondary" size="xs"> </text>

Physical servers are commonly installed in data centers and server rooms.

Their resources can be used directly by an operating system or abstracted through virtualization.

# 🗁 Server Hardware Components

**CPU**

The Central Processing Unit executes instructions and performs computations.

Important CPU specifications include:

* Processor architecture.
* Number of physical cores.
* Number of logical processors.
* Clock frequency.
* Cache size.
* Supported instruction sets.

**RAM**

Random Access Memory stores data and instructions used by running processes.

Insufficient RAM can cause memory pressure, swapping, and application performance degradation.

**Storage**

Server storage provides persistent data storage.

Common technologies include:

* HDD.
* SATA SSD.
* NVMe SSD.
* SAS drives.
* RAID storage arrays.

**Network Interface Card**

A Network Interface Card (NIC) connects the server to a network.

Server NICs may support multiple interfaces, higher bandwidth, VLAN tagging, and hardware offloading.

**Power Supply**

Enterprise servers often use redundant power supplies to reduce downtime caused by a single power supply failure.

**Cooling System**

Cooling systems maintain suitable operating temperatures for server components.

# 🗁 Server Form Factors

Physical servers are available in different hardware form factors.

**Tower Servers**

Tower servers resemble desktop computers and are suitable for smaller environments.

**Rack Servers**

Rack servers are designed to be installed in standardized equipment racks.

Common rack heights include:

* 1U.
* 2U.
* 4U.

One rack unit (1U) is 1.75 inches high.

**Blade Servers**

Blade servers are modular computing systems installed inside a shared chassis.

They can share power, cooling, and network infrastructure.

# 🗁 Server Virtualization

Server virtualization allows multiple virtual machines to run on a single physical server.

A hypervisor manages virtual machines and allocates physical hardware resources.

Architecture:

```text
             Physical Server
                    |
                    v
                Hypervisor
                    |
          +---------+---------+
          |         |         |
          v         v         v
         VM 1      VM 2      VM 3
          |         |         |
          v         v         v
        Linux    Windows    Linux
```

Benefits include:

* Better hardware utilization.
* Workload isolation.
* Flexible resource allocation.
* Easier server provisioning.
* Simplified infrastructure management.
* Support for snapshots and migration, depending on the platform.

Popular virtualization platforms include:

* VMware ESXi.
* Microsoft Hyper-V.
* KVM.
* Xen.
* Proxmox VE.

# 🗁 Bare-Metal Servers

A bare-metal server provides dedicated physical hardware to a customer or workload.

Unlike virtual machines, it does not require multiple customer workloads to share the same physical server through a hypervisor.

Common use cases include:

* High-performance databases.
* Large-scale data processing.
* Specialized hardware workloads.
* High-throughput networking.
* Applications requiring predictable hardware performance.

Bare-metal infrastructure provides direct access to hardware resources but generally requires more infrastructure management.

# 🗁 Cloud Servers

Cloud servers are computing instances provisioned through cloud service providers.

Examples include:

* AWS EC2.
* Azure Virtual Machines.
* Google Compute Engine.
* DigitalOcean Droplets.
* Oracle Cloud Compute.

Cloud servers can be provisioned through web consoles, command-line tools, APIs, or Infrastructure as Code.

Example AWS CLI command:

```bash
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.micro \
  --count 1
```

The example AMI identifier must be replaced with a valid image for the selected region.

Cloud servers provide flexible resource allocation, automation, and integration with managed infrastructure services.

# 🗁 Server Operating Systems

A server operating system manages hardware resources and provides the execution environment for server applications.

Common server operating systems include:

| Operating System | Typical Use |
|---|---|
| Ubuntu Server | Web hosting and cloud workloads |
| Debian | Stable server environments |
| RHEL | Enterprise Linux infrastructure |
| Rocky Linux | Enterprise-compatible Linux systems |
| AlmaLinux | Enterprise-compatible Linux systems |
| Windows Server | Microsoft infrastructure and applications |
| FreeBSD | Network and specialized server workloads |

Linux is widely used in DevOps environments because of its automation capabilities, package-management systems, command-line tools, and container ecosystem.

# 🗁 Server Installation

A typical server installation process includes:

1. Select suitable hardware or a virtual machine.
2. Choose the operating system.
3. Create installation media or select a cloud image.
4. Configure boot settings.
5. Install the operating system.
6. Configure storage partitions.
7. Create administrative accounts.
8. Configure network interfaces.
9. Apply system updates.
10. Configure remote administration.
11. Apply baseline security controls.
12. Verify server operation.

For production servers, installation should follow a documented and repeatable configuration process.

# 🗁 Server Provisioning

Server provisioning creates a server environment and prepares it for workloads.

Provisioning may involve:

* Selecting compute capacity.
* Allocating memory.
* Creating storage volumes.
* Assigning IP addresses.
* Configuring network access.
* Installing an operating system.
* Creating administrative identities.
* Applying security policies.
* Registering monitoring agents.

Provisioning can be manual or automated.

Example Terraform configuration:

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name        = "web-server"
    Environment = "production"
  }
}
```

Terraform can manage the server as part of a larger infrastructure deployment.

# 🗁 Server Configuration Management

Configuration management ensures that servers maintain the intended software and system configuration.

Common configuration tasks include:

* Installing packages.
* Creating system users.
* Managing SSH configuration.
* Configuring services.
* Managing firewall rules.
* Applying system updates.
* Creating directories.
* Managing permissions.
* Configuring logging.

Example Ansible playbook:

```yaml
- name: Configure web server
  hosts: web_servers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Configuration management helps keep multiple servers consistent.

# 🗁 Server Naming and Hostnames

A hostname identifies a server within an infrastructure environment.

Examples:

```text
web-01
web-02
app-01
db-01
monitor-01
backup-01
```

A useful naming convention can include:

* Environment.
* Server role.
* Location or region.
* Instance number.

For example:

```text
prod-web-dhaka-01
staging-api-dhaka-02
dev-db-local-01
```

Consistent naming improves infrastructure inventory, monitoring, automation, and troubleshooting.

Set a hostname on Linux:

```bash
sudo hostnamectl set-hostname prod-web-01
```

Verify it:

```bash
hostnamectl
```

# 🗁 Server Network Configuration

Servers require network configuration to communicate with clients, databases, and other infrastructure components.

Common network settings include:

* IP address.
* Subnet mask or prefix.
* Default gateway.
* DNS resolver.
* Network interface.
* Routing configuration.
* Firewall rules.

Inspect network interfaces:

```bash
ip addr
```

Inspect routing:

```bash
ip route
```

Inspect DNS configuration:

```bash
cat /etc/resolv.conf
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution:

```bash
getent hosts example.com
```

Test a TCP service:

```bash
nc -vz example.com 443
```

For production systems, network configuration should be managed through the operating system's supported network-management tools.

# 🗁 Remote Server Administration

Remote administration allows engineers to manage servers over a network.

Common methods include:

**SSH**

Secure Shell is widely used for remote Linux administration.

Connect to a server:

```bash
ssh admin@192.168.1.10
```

Connect using a private key:

```bash
ssh -i ~/.ssh/server_key admin@192.168.1.10
```

Copy a file:

```bash
scp application.tar.gz admin@192.168.1.10:/tmp/
```

**RDP**

Remote Desktop Protocol is commonly used to administer Windows systems.

**Remote Management Interfaces**

Enterprise hardware may provide dedicated management interfaces such as:

* Dell iDRAC.
* HPE iLO.
* Lenovo XClarity Controller.

These interfaces can support remote power management, hardware monitoring, and console access.

# 🗁 SSH Server Security

SSH should be configured securely because it provides administrative access to servers.

Important controls include:

* Use SSH key authentication.
* Disable password authentication where operationally appropriate.
* Restrict administrative access.
* Avoid direct root login.
* Use supported cryptographic algorithms.
* Keep OpenSSH updated.
* Restrict access through firewalls or VPNs.
* Monitor authentication attempts.

Example SSH configuration:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

These settings should be applied only after confirming that an authorized key-based administrative access path works.

Validate configuration:

```bash
sudo sshd -t
```

Reload the service:

```bash
sudo systemctl reload ssh
```

On some distributions, the service is named `sshd` instead of `ssh`.

# 🗁 Server Services and Processes

A server runs processes and services that provide its functionality.

Examples include:

* Nginx.
* Apache HTTP Server.
* PostgreSQL.
* MySQL.
* Redis.
* Docker.
* SSH.
* Prometheus Node Exporter.

Check running processes:

```bash
ps aux
```

Monitor processes interactively:

```bash
top
```

Check services:

```bash
systemctl list-units --type=service
```

Inspect a service:

```bash
systemctl status nginx
```

Start a service:

```bash
sudo systemctl start nginx
```

Enable automatic startup:

```bash
sudo systemctl enable nginx
```

# 🗁 Server Resource Monitoring

Server monitoring helps engineers understand system health and resource utilization.

Important metrics include:

| Metric | Description |
|---|---|
| CPU Usage | Processor utilization |
| Memory Usage | RAM consumption |
| Disk Usage | Storage capacity utilization |
| Disk I/O | Storage read/write activity |
| Network Throughput | Data transfer rate |
| Network Latency | Communication delay |
| Load Average | System scheduling demand |
| Process Count | Number of running processes |
| Uptime | Time since the last boot |

Useful Linux commands:

**CPU and Load**

```bash
uptime
top
lscpu
```

**Memory**

```bash
free -h
```

**Disk Usage**

```bash
df -h
du -sh /var/log
```

**Disk Devices**

```bash
lsblk
```

**Network Statistics**

```bash
ip -s link
ss -s
```

**System Uptime**

```bash
uptime -p
```

For centralized monitoring, metrics can be collected using Prometheus Node Exporter and visualized through Grafana.

# 🗁 Server Logs

Server logs provide information about system activities, errors, authentication, and service operations.

Common log locations on Linux include:

| Log | Typical Location |
|---|---|
| General System Logs | `/var/log/syslog` or `/var/log/messages` |
| Authentication Logs | `/var/log/auth.log` or `/var/log/secure` |
| Kernel Logs | `journalctl -k` |
| Nginx Access Logs | `/var/log/nginx/access.log` |
| Nginx Error Logs | `/var/log/nginx/error.log` |
| Application Logs | Application-specific paths |

Inspect system logs:

```bash
sudo journalctl
```

Inspect recent logs:

```bash
sudo journalctl -n 100
```

Follow logs continuously:

```bash
sudo journalctl -f
```

Inspect a service:

```bash
sudo journalctl -u nginx
```

Log retention and access permissions should be configured to protect operational and security information.

# 🗁 Server Security Hardening

Server hardening reduces the attack surface by removing unnecessary services, restricting access, and applying secure configurations.

Important practices include:

* Install only required software.
* Remove unnecessary packages and services.
* Apply security updates.
* Use non-root administrative accounts.
* Enforce strong authentication.
* Restrict network access.
* Configure host firewalls.
* Protect sensitive files.
* Enable security auditing.
* Monitor authentication activity.
* Configure time synchronization.
* Maintain tested backups.

Example UFW firewall rules:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw enable
sudo ufw status verbose
```

Firewall policies should reflect the actual application requirements. Avoid exposing administrative services to unrestricted networks.

# 🗁 Server Backup and Recovery

Server backup protects important data and configuration against accidental deletion, corruption, hardware failure, and security incidents.

Common backup categories include:

**Full Backup**

Copies all selected data.

**Incremental Backup**

Copies changes made since the previous backup.

**Differential Backup**

Copies changes made since the last full backup.

**System Image Backup**

Captures an image of a system or disk for recovery.

Important backup targets include:

* Application data.
* Database data.
* Configuration files.
* Infrastructure definitions.
* Certificates and required key material.
* System state.
* Operational documentation.

A backup process should define:

* Backup frequency.
* Retention period.
* Storage location.
* Encryption requirements.
* Access permissions.
* Recovery procedures.
* Restoration testing.

A backup is only useful when it can be restored successfully.

# 🗁 Server High Availability

High availability reduces service interruptions by introducing redundancy and automated recovery.

Common approaches include:

* Multiple application servers.
* Load balancing.
* Database replication.
* Cluster management.
* Redundant storage.
* Multiple network paths.
* Health checks.
* Automated failover.

Example:

```text
              Load Balancer
                    |
          +---------+---------+
          |                   |
          v                   v
      Web Server A        Web Server B
          |                   |
          +---------+---------+
                    |
              Database Cluster
               |          |
               v          v
            Primary     Replica
```

High availability requires careful handling of failure detection, failover, data consistency, and shared dependencies.

# 🗁 Server Maintenance

Regular maintenance keeps servers secure, stable, and operational.

Typical maintenance tasks include:

* Installing security patches.
* Updating software packages.
* Reviewing system logs.
* Checking disk capacity.
* Monitoring memory and CPU usage.
* Testing backups.
* Reviewing user accounts.
* Inspecting network connectivity.
* Checking service health.
* Verifying certificates.
* Reviewing security configurations.

Maintenance should follow documented change-management procedures, especially for production infrastructure.

# 🗁 Server Performance Optimization

Server performance optimization improves resource utilization and application responsiveness.

Common techniques include:

* Right-sizing CPU and memory.
* Using suitable storage devices.
* Optimizing database queries.
* Enabling appropriate caching.
* Reducing unnecessary processes.
* Optimizing network communication.
* Tuning application worker counts.
* Using connection pooling.
* Monitoring resource bottlenecks.
* Distributing workloads across multiple servers.

Optimization should be guided by measurements rather than assumptions.

# 🗁 Server Capacity Planning

Capacity planning estimates the resources needed to support workloads over time.

Important factors include:

* Number of concurrent users.
* Requests per second.
* CPU consumption.
* Memory requirements.
* Database connection counts.
* Storage growth.
* Network bandwidth.
* Peak traffic patterns.

A practical capacity-planning workflow:

```text
Collect Server Metrics
         |
         v
Analyze Resource Utilization
         |
         v
Identify Bottlenecks
         |
         v
Estimate Future Workload
         |
         v
Select Scaling Strategy
         |
         v
Monitor Results
```

Scaling can involve increasing server resources vertically or adding more servers horizontally.

# 🗁 Server Troubleshooting

Server troubleshooting identifies and resolves problems affecting system operation.

Common symptoms include:

| Symptom | Possible Causes |
|---|---|
| High CPU | Expensive processes or excessive traffic |
| High Memory | Memory leaks or insufficient RAM |
| Disk Full | Logs, backups, or application data growth |
| Server Unreachable | Network or routing problems |
| Service Failed | Configuration errors or missing dependencies |
| Slow Response | Resource contention or application bottlenecks |
| Authentication Failure | Incorrect credentials or access policies |
| DNS Failure | Resolver or DNS record problems |

Useful diagnostic commands:

```bash
uptime
free -h
df -h
top
ps aux
ss -tulpn
ip route
systemctl --failed
journalctl -p err -n 100
```

Troubleshooting should begin with evidence collection, followed by isolation of the failing component and verification of the corrective action.

# 🗁 Server Decommissioning

Server decommissioning is the controlled process of removing a server from active infrastructure.

Typical steps include:

1. Identify the server and its owner.
2. Review application and infrastructure dependencies.
3. Schedule the removal.
4. Notify relevant teams.
5. Back up required data.
6. Migrate workloads where necessary.
7. Remove DNS and load-balancer references.
8. Revoke credentials and access.
9. Remove monitoring and automation registrations.
10. Securely erase or dispose of storage.
11. Release infrastructure resources.
12. Update inventory and documentation.

Decommissioning should include verification that no production service still depends on the server.

# 🗁 Practical Server Administration Workflow

A basic Linux server administration workflow can be performed with the following commands.

Inspect the operating system:

```bash
cat /etc/os-release
hostnamectl
```

Inspect CPU and memory:

```bash
lscpu
free -h
```

Inspect storage:

```bash
lsblk
df -h
```

Inspect network configuration:

```bash
ip addr
ip route
```

Inspect active services:

```bash
systemctl --type=service --state=running
```

Inspect listening ports:

```bash
sudo ss -tulpn
```

Inspect system errors:

```bash
sudo journalctl -p err -n 50
```

Update packages on Debian-based systems:

```bash
sudo apt update
sudo apt upgrade
```

These commands provide a foundation for routine server inspection and administration.

# 🗁 Server Best Practices

* Choose hardware or cloud instances according to workload requirements.
* Use consistent hostname and naming conventions.
* Automate provisioning and configuration.
* Restrict administrative access.
* Prefer SSH key authentication for Linux administration.
* Keep operating systems and packages updated.
* Monitor CPU, memory, storage, and network usage.
* Centralize logs and monitor important events.
* Apply firewall and network segmentation policies.
* Maintain encrypted and tested backups.
* Document server dependencies and ownership.
* Use redundancy for critical workloads.
* Follow controlled maintenance and decommissioning procedures.
* Review capacity and performance regularly.

# 🗁 Key Takeaways

* Servers provide computing resources and services to clients and other systems.
* Physical, virtual, bare-metal, and cloud servers support different infrastructure requirements.
* Server hardware includes CPU, RAM, storage, networking, power, and cooling.
* Operating systems manage resources and provide application execution environments.
* Provisioning and configuration management establish consistent server environments.
* SSH and remote management interfaces enable administration.
* Monitoring and logging provide visibility into server health.
* Security hardening reduces the server attack surface.
* Backups and high availability improve resilience.
* Capacity planning and performance optimization support reliable workloads.
* Controlled decommissioning prevents abandoned resources and security exposure.

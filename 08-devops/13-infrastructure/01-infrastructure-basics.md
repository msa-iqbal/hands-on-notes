# Infrastructure Basics

Infrastructure basics cover the fundamental concepts, components, architectures, and operational practices required to build and maintain reliable computing environments.

Understanding these fundamentals is essential for DevOps engineers because application deployment depends on properly provisioned, configured, connected, and secured infrastructure.

# 🗁 Infrastructure Fundamentals

Infrastructure is the combination of hardware, software, networking, storage, and services that supports application workloads.

A basic infrastructure environment may contain:

* Servers for running applications.
* Operating systems for managing hardware resources.
* Networks for communication.
* Storage for persistent data.
* Databases for application information.
* Load balancers for traffic distribution.
* Firewalls for network protection.
* Monitoring systems for operational visibility.
* Backup systems for data recovery.

These components work together to provide a complete application runtime environment.

# 🗁 Physical and Logical Infrastructure

Infrastructure can be understood from two perspectives.

**Physical Infrastructure**

Physical infrastructure consists of tangible hardware components.

Examples:

* Rack servers.
* Network switches.
* Routers.
* Firewalls.
* Storage arrays.
* Power distribution units.
* Cooling systems.
* Data-center facilities.

**Logical Infrastructure**

Logical infrastructure describes how physical resources are organized and presented to applications.

Examples:

* Virtual machines.
* Virtual networks.
* Subnets.
* VLANs.
* Virtual disks.
* Containers.
* Cloud resources.
* Software-defined firewalls.

A single physical server can host multiple virtual machines, each with its own operating system and allocated resources.

# 🗁 Infrastructure Layers

Infrastructure is commonly organized into logical layers.

```text
+----------------------------------+
|          Application Layer      |
+----------------------------------+
|          Platform Layer          |
|   Runtime, Middleware, Database  |
+----------------------------------+
|          Operating System       |
+----------------------------------+
|       Virtualization Layer       |
+----------------------------------+
|          Hardware Layer         |
|     CPU, RAM, Disk, Network      |
+----------------------------------+
```

**Hardware Layer**

Provides physical computing, memory, storage, and networking resources.

**Virtualization Layer**

Abstracts physical resources into virtual machines and other logical resources.

**Operating System Layer**

Manages processes, memory, devices, filesystems, and system-level services.

**Platform Layer**

Provides application runtimes, middleware, databases, and supporting services.

**Application Layer**

Contains the business applications and services used by end users or other systems.

Not every infrastructure architecture uses all these layers. Containers, managed cloud services, and serverless platforms may abstract or combine several layers.

# 🗁 Compute Infrastructure

Compute infrastructure provides processing resources for executing applications and services.

The main compute resources include:

| Resource | Responsibility |
|---|---|
| CPU | Executes instructions |
| RAM | Holds active processes and data |
| GPU | Accelerates parallel and specialized workloads |
| Virtual Machines | Provide isolated virtual computing environments |
| Containers | Package applications and dependencies |
| Bare-Metal Servers | Provide direct access to physical hardware |

Compute capacity should be selected according to workload requirements.

For example:

* Web applications may require moderate CPU and memory.
* Databases may require high memory and fast storage.
* Machine-learning workloads may require GPUs.
* Background workers may require high CPU capacity.
* Caching systems may require substantial memory.

# 🗁 Memory and Resource Allocation

Infrastructure systems allocate memory and processing resources to workloads.

Important concepts include:

**CPU Allocation**

Determines how much processing capacity a workload can use.

**Memory Allocation**

Determines how much RAM a workload can consume.

**Resource Limits**

Define maximum resource consumption for a workload.

**Resource Reservations**

Reserve resources for workloads that require guaranteed capacity.

In container environments, resource requests and limits help control resource allocation and prevent one workload from consuming excessive shared resources.

# 🗁 Network Infrastructure Basics

Network infrastructure connects servers, applications, storage systems, and external networks.

Common components include:

* Routers.
* Switches.
* Firewalls.
* Network interfaces.
* Wireless access points.
* Gateways.
* Load balancers.
* DNS servers.
* VPN gateways.

A basic infrastructure network:

```text
                  Internet
                     |
                     v
                  Router
                     |
                     v
                  Firewall
                     |
                     v
                 Core Switch
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Servers    Storage    Management
```

Network infrastructure provides connectivity, traffic control, segmentation, and communication between systems.

# 🗁 IP Addressing

IP addresses identify network interfaces and allow devices to communicate over IP networks.

Two commonly used IP versions are:

| Version | Address Size | Example |
|---|---:|---|
| IPv4 | 32 bits | `192.168.1.10` |
| IPv6 | 128 bits | `2001:db8::10` |

Example IPv4 network:

```text
Network: 192.168.10.0/24

Gateway: 192.168.10.1
Server:  192.168.10.10
Client:  192.168.10.20
```

The `/24` prefix indicates that the first 24 bits identify the network portion.

Infrastructure engineers should understand:

* Static IP addresses.
* Dynamic IP addressing.
* Subnetting.
* Default gateways.
* Private and public addresses.
* DNS resolution.
* Routing.
* Network address translation.

# 🗁 Network Segmentation

Network segmentation divides a network into smaller logical or physical sections.

Common segmentation approaches include:

* VLANs.
* Subnets.
* Firewall zones.
* Virtual private clouds.
* Network policies.

Example:

```text
                 Enterprise Network
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Web Zone   Application   Database
                       Zone          Zone
```

Segmentation helps isolate workloads and restrict unnecessary communication.

For example, a database server should generally accept database connections only from authorized application systems rather than from every network segment.

# 🗁 Storage Infrastructure Basics

Storage infrastructure provides persistent storage for operating systems, applications, databases, backups, and user data.

Common storage technologies include:

**Direct-Attached Storage (DAS)**

Storage directly connected to a server.

**Network-Attached Storage (NAS)**

File-based storage accessed over a network.

**Storage Area Network (SAN)**

A dedicated network that provides block-level storage access.

**Object Storage**

Stores data as objects with metadata and unique identifiers.

**Block Storage**

Provides storage volumes divided into addressable blocks.

**File Storage**

Organizes information through files and directories.

| Storage Type | Typical Use |
|---|---|
| Block Storage | Databases and virtual machine disks |
| File Storage | Shared directories and file services |
| Object Storage | Backups, media, and large unstructured datasets |
| DAS | Local server storage |
| NAS | Shared file access |
| SAN | Enterprise storage infrastructure |

# 🗁 Storage Performance

Storage performance affects application response time and throughput.

Important metrics include:

| Metric | Meaning |
|---|---|
| IOPS | Input/output operations per second |
| Throughput | Amount of data transferred per second |
| Latency | Time required to complete an operation |
| Capacity | Available storage space |
| Utilization | Percentage of consumed storage |

Different workloads require different storage characteristics.

For example, a transactional database may require low latency and high IOPS, while an archival system may prioritize capacity and cost.

# 🗁 Operating System Infrastructure

An operating system manages the computing resources used by applications.

Common server operating systems include:

* Ubuntu Server.
* Debian.
* Red Hat Enterprise Linux.
* Rocky Linux.
* AlmaLinux.
* Windows Server.

Important operating-system responsibilities include:

* Process management.
* Memory management.
* Filesystem management.
* User and permission management.
* Network configuration.
* Service management.
* Device management.
* Security enforcement.

DevOps engineers frequently use Linux systems for application hosting, automation, container runtimes, and infrastructure management.

# 🗁 Virtualization Basics

Virtualization allows multiple isolated computing environments to share the resources of physical hardware.

A hypervisor manages virtual machines and allocates physical resources to them.

Two common hypervisor categories are:

**Type 1 Hypervisor**

Runs directly on physical hardware.

Examples:

* VMware ESXi.
* Microsoft Hyper-V Server architecture.
* Xen.

**Type 2 Hypervisor**

Runs as an application on a host operating system.

Examples:

* Oracle VirtualBox.
* VMware Workstation.

Basic architecture:

```text
          Physical Server
                |
                v
            Hypervisor
                |
       +--------+--------+
       |        |        |
       v        v        v
      VM 1     VM 2     VM 3
       |        |        |
       v        v        v
     Linux   Windows   Linux
```

Virtualization improves resource utilization, isolation, and infrastructure flexibility.

# 🗁 Container Infrastructure Basics

Containers package applications and their dependencies into isolated execution environments.

Unlike traditional virtual machines, containers generally share the host operating-system kernel.

A simplified architecture:

```text
          Physical Server
                |
                v
          Host Operating System
                |
                v
          Container Runtime
                |
       +--------+--------+
       |        |        |
       v        v        v
    Container Container Container
       A        B        C
```

Common container technologies include:

* Docker.
* containerd.
* Podman.
* Kubernetes.

Containers are useful for consistent application packaging, deployment automation, and workload portability.

# 🗁 Cloud Infrastructure Basics

Cloud infrastructure provides computing, networking, storage, and managed services through cloud platforms.

Major providers include:

* Amazon Web Services (AWS).
* Microsoft Azure.
* Google Cloud Platform (GCP).

Common cloud services include:

| Service Category | Examples |
|---|---|
| Compute | Virtual machines and container services |
| Storage | Object, block, and file storage |
| Networking | Virtual networks, gateways, and load balancers |
| Databases | Managed relational and NoSQL databases |
| Identity | IAM and workload identities |
| Monitoring | Metrics, logs, and alerting |
| Security | Key management and security monitoring |

Cloud infrastructure allows organizations to provision resources without directly managing all underlying physical hardware.

# 🗁 Infrastructure Deployment Models

Infrastructure can be deployed using different models.

**On-Premises**

Infrastructure is hosted and operated within an organization's own facilities.

**Public Cloud**

Infrastructure is provided by a cloud provider and shared across customers through isolated services and resource boundaries.

**Private Cloud**

Cloud infrastructure is dedicated to one organization.

**Hybrid Cloud**

Combines on-premises infrastructure with cloud environments.

**Multi-Cloud**

Uses services from multiple cloud providers.

Each deployment model has different operational, financial, security, and compliance considerations.

# 🗁 Infrastructure as Code Fundamentals

Infrastructure as Code defines infrastructure resources using configuration files or programming languages.

Instead of manually creating servers and networks, engineers describe the desired state.

Example Terraform configuration:

```hcl
resource "aws_instance" "application" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "application-server"
  }
}
```

Common IaC tools include:

* Terraform.
* OpenTofu.
* Pulumi.
* AWS CloudFormation.
* Azure Bicep.

IaC makes infrastructure changes reviewable, repeatable, and suitable for automated deployment workflows.

# 🗁 Configuration Management Fundamentals

Configuration management ensures that infrastructure systems maintain their intended configuration.

Typical configuration tasks include:

* Installing packages.
* Creating users.
* Managing files.
* Configuring services.
* Applying firewall rules.
* Managing system settings.
* Enforcing security policies.

Example Ansible playbook:

```yaml
- name: Configure application server
  hosts: application_servers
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

Configuration management helps maintain consistency across multiple systems.

# 🗁 Infrastructure Reliability

Infrastructure reliability describes the ability of systems to operate correctly over time.

Reliability is improved through:

* Redundant components.
* Fault isolation.
* Health checks.
* Automated recovery.
* Monitoring and alerting.
* Capacity planning.
* Regular maintenance.
* Tested backup procedures.

A reliable infrastructure design anticipates failures instead of assuming that every component will remain operational.

# 🗁 Fault Tolerance and Redundancy

Fault tolerance is the ability of a system to continue operating when one or more components fail.

Redundancy provides additional resources that can take over or maintain service during failures.

Examples include:

* Multiple web servers.
* Redundant network links.
* Database replicas.
* Multiple load balancers.
* Distributed storage.
* Multiple availability zones.

A system should also account for shared dependencies. Two application servers connected to one failing database may still experience a complete service outage.

# 🗁 Infrastructure Capacity Planning

Capacity planning estimates the resources required to support current and future workloads.

Important capacity considerations include:

* CPU requirements.
* Memory consumption.
* Storage growth.
* Network bandwidth.
* Database connections.
* Concurrent users.
* Request throughput.
* Traffic growth.
* Peak workload patterns.

A basic planning process:

```text
Collect Workload Metrics
          |
          v
Analyze Current Utilization
          |
          v
Estimate Future Demand
          |
          v
Identify Resource Constraints
          |
          v
Plan Infrastructure Capacity
          |
          v
Monitor and Reassess
```

Capacity planning helps prevent resource exhaustion and unnecessary infrastructure spending.

# 🗁 Infrastructure Security Fundamentals

Infrastructure security protects computing environments against unauthorized access, vulnerabilities, and operational threats.

Core security practices include:

* Strong authentication.
* Multi-factor authentication.
* Least-privilege permissions.
* Network segmentation.
* Secure system configuration.
* Regular patching.
* Encryption.
* Secrets management.
* Vulnerability scanning.
* Audit logging.
* Backup protection.

Security controls should cover infrastructure components from network boundaries to individual workloads.

# 🗁 Infrastructure Lifecycle

Infrastructure follows a lifecycle similar to application delivery.

```text
Planning
   |
   v
Design
   |
   v
Provisioning
   |
   v
Configuration
   |
   v
Deployment
   |
   v
Monitoring
   |
   v
Maintenance
   |
   v
Scaling or Decommissioning
```

Each stage requires appropriate automation, documentation, access control, and operational procedures.

# 🗁 Practical Infrastructure Inventory

An infrastructure inventory records the systems and resources managed by an organization.

Example:

| Hostname | Role | IP Address | Operating System | Environment |
|---|---|---|---|---|
| web-01 | Web Server | 10.0.1.10 | Ubuntu | Production |
| app-01 | Application Server | 10.0.2.10 | Ubuntu | Production |
| db-01 | Database Server | 10.0.3.10 | Debian | Production |
| monitor-01 | Monitoring | 10.0.4.10 | Ubuntu | Production |

A useful inventory may also include:

* Hardware specifications.
* CPU and memory allocation.
* Storage capacity.
* Network interfaces.
* Software versions.
* Resource ownership.
* Backup status.
* Maintenance schedules.
* Service dependencies.

Inventory data should be maintained and synchronized with actual infrastructure changes.

# 🗁 Practical Infrastructure Inspection Commands

Linux provides several commands for inspecting infrastructure resources.

**System Information**

```bash
hostnamectl
uname -a
cat /etc/os-release
```

**CPU Information**

```bash
lscpu
```

**Memory Information**

```bash
free -h
```

**Storage Information**

```bash
lsblk
df -h
```

**Network Information**

```bash
ip addr
ip route
```

**Running Services**

```bash
systemctl --type=service --state=running
```

**Listening Ports**

```bash
ss -tulpn
```

**System Load**

```bash
uptime
```

These commands provide a useful starting point for infrastructure discovery and troubleshooting.

# 🗁 Infrastructure Best Practices

* Maintain an accurate infrastructure inventory.
* Separate physical, virtual, and logical infrastructure concerns.
* Design networks with appropriate segmentation.
* Select compute and storage resources based on workload requirements.
* Automate infrastructure provisioning.
* Use configuration management for consistent system configuration.
* Apply least-privilege access controls.
* Monitor resource utilization and availability.
* Plan for component failures.
* Maintain and test backups.
* Document architecture and dependencies.
* Review capacity and costs regularly.
* Apply security patches consistently.
* Use version control for infrastructure definitions.

# 🗁 Key Takeaways

* Infrastructure combines computing, networking, storage, operating systems, and supporting services.
* Physical and logical infrastructure represent different views of the same environment.
* Infrastructure layers help organize system responsibilities.
* Compute, network, and storage resources determine application capabilities.
* Virtualization and containers improve resource utilization and workload isolation.
* Cloud platforms provide managed infrastructure services.
* Infrastructure as Code and configuration management improve repeatability.
* Reliability requires redundancy, monitoring, recovery, and capacity planning.
* Security must be applied across every infrastructure layer.
* Infrastructure inventories and documentation support effective operations.

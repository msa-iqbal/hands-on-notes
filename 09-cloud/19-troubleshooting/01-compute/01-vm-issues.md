# Virtual Machine Troubleshooting

Virtual machine (VM) troubleshooting is the process of diagnosing and resolving problems affecting cloud-based virtual machines, including availability, boot failures, operating system errors, resource exhaustion, networking, storage, and access.

A cloud VM depends on several interconnected layers:

* Cloud infrastructure and physical hosts.
* Virtualization platform.
* VM configuration.
* Operating system.
* Network interfaces and security rules.
* Attached storage.
* Application services.
* Identity and access management.

A VM may appear healthy in the cloud console while its operating system or application is unavailable. Effective troubleshooting requires examining both cloud-level resource information and the guest operating system.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Diagnose VM availability problems.
* Investigate boot and operating system failures.
* Troubleshoot SSH and RDP connectivity.
* Identify CPU, memory, and disk exhaustion.
* Diagnose network interface and firewall problems.
* Investigate VM performance degradation.
* Use cloud-provider diagnostic tools.
* Recover VMs safely.
* Establish preventive monitoring and operational practices.

# 🗁 VM Troubleshooting Architecture

### 🖆 Virtual Machine Components

```mermaid
flowchart TD
    CLOUD[Cloud Infrastructure]
    HYPERVISOR[Virtualization Layer]
    VM[Virtual Machine]
    OS[Guest Operating System]
    NETWORK[Virtual Network Interface]
    DISK[Attached Storage]
    APP[Application Services]
    USER[Administrator or Client]

    CLOUD --> HYPERVISOR
    HYPERVISOR --> VM
    VM --> OS
    VM --> NETWORK
    VM --> DISK
    OS --> APP
    USER --> NETWORK
    NETWORK --> APP
```

### 🖆 Troubleshooting Layers

| Layer | What to Investigate |
|---|---|
| Cloud provider | Service health, host status, quotas |
| VM resource | Power state, instance status, size |
| Operating system | Boot, kernel, processes, services |
| Networking | IP, routes, firewall, DNS |
| Storage | Disk attachment, capacity, filesystem |
| Application | Process health, ports, dependencies |
| Access | SSH, RDP, credentials, IAM permissions |

### 🖆 Initial VM Health Checks

Before making changes, collect:

* VM identifier.
* Cloud region and availability zone.
* Instance size.
* Power state.
* Health-check results.
* Private and public IP addresses.
* Attached disk information.
* Network security configuration.
* Recent configuration changes.
* Operating system and application logs.

# 🗁 VM Availability Problems

### 🖆 VM Is Stopped

A stopped VM may result from:

* Manual shutdown.
* Automated shutdown policy.
* Failed maintenance.
* Operating system shutdown.
* Cloud automation.
* Administrative action.
* Provider-side infrastructure events.

Investigation:

1. Check the VM power state.
2. Inspect activity or audit logs.
3. Identify the shutdown timestamp.
4. Determine whether the shutdown was intentional.
5. Review automation and scheduled tasks.
6. Start the VM if authorized and safe.
7. Verify operating system and application health.

### 🖆 VM Is Running but Unreachable

A running state does not guarantee that the operating system is responsive.

Possible causes:

* Operating system freeze.
* Network interface failure.
* Incorrect firewall rules.
* Missing route.
* SSH or RDP service failure.
* CPU or memory exhaustion.
* Boot process stuck.
* Incorrect IP address.

Use the following diagnostic sequence:

```mermaid
flowchart TD
    START[VM Running but Unreachable]
    STATE[Check Cloud VM State]
    NETWORK[Check Network Configuration]
    PORT[Check SSH or RDP Port]
    OS[Inspect Operating System]
    RESOURCE[Check CPU and Memory]
    SERVICE[Check Remote Access Service]
    RECOVER[Apply Corrective Action]
    VERIFY[Verify Connectivity]

    START --> STATE
    STATE --> NETWORK
    NETWORK --> PORT
    PORT --> OS
    OS --> RESOURCE
    RESOURCE --> SERVICE
    SERVICE --> RECOVER
    RECOVER --> VERIFY
```

### 🖆 Cloud Health Checks

Cloud providers commonly expose infrastructure-level and instance-level health information.

Distinguish between:

* **Infrastructure health:** Whether the underlying cloud host and platform are operating normally.
* **Instance health:** Whether the VM and its operating system respond to provider-defined checks.
* **Application health:** Whether the workload inside the VM is functioning correctly.

An application health check may fail even when both infrastructure and instance health checks pass.

# 🗁 Boot and Startup Problems

### 🖆 Common Boot Failures

| Problem | Possible Cause |
|---|---|
| Boot failure | Corrupted operating system |
| Kernel panic | Kernel or driver problem |
| Boot loop | Startup configuration failure |
| Emergency mode | Filesystem or mount failure |
| Missing boot device | Disk attachment or boot configuration |
| Long boot time | Startup services or filesystem checks |
| Windows recovery screen | Startup or system file failure |

### 🖆 Linux Boot Investigation

Inspect boot-related messages:

```bash
sudo journalctl -b
```

Inspect previous boot:

```bash
sudo journalctl -b -1
```

Inspect kernel messages:

```bash
sudo dmesg -T
```

Check failed systemd units:

```bash
systemctl --failed
```

Inspect system startup targets:

```bash
systemctl get-default
```

Check filesystem mounts:

```bash
findmnt
```

### 🖆 Windows Boot Investigation

Use Windows recovery and diagnostic tools where available.

Useful commands in an elevated terminal:

```powershell
Get-WinEvent -LogName System -MaxEvents 100
```

Check disk status:

```powershell
Get-Disk
```

Inspect volumes:

```powershell
Get-Volume
```

Check system files:

```powershell
sfc /scannow
```

Check Windows image health:

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

### 🖆 Serial Console and Recovery Access

When normal SSH or RDP access is unavailable, use provider-supported recovery options.

Possible methods include:

* Serial console.
* Boot diagnostics.
* Rescue VM.
* Recovery mode.
* Offline disk attachment.
* Snapshot restoration.
* Provider-supported system repair.

Recovery capabilities vary by provider, VM family, operating system, and configuration.

### 🖆 Rescue VM Architecture

A rescue VM can help investigate a damaged boot disk without relying on the original VM operating system.

```mermaid
flowchart TD
    VM[Unbootable VM]
    DISK[Problematic Boot Disk]
    SNAPSHOT[Create Snapshot]
    RESCUE[Recovery VM]
    ATTACH[Attach Disk to Recovery VM]
    INSPECT[Inspect and Repair Filesystem]
    DETACH[Detach Repaired Disk]
    RESTORE[Reattach to Original VM]
    START[Boot and Verify]

    VM --> DISK
    DISK --> SNAPSHOT
    SNAPSHOT --> RESCUE
    RESCUE --> ATTACH
    ATTACH --> INSPECT
    INSPECT --> DETACH
    DETACH --> RESTORE
    RESTORE --> START
```

Use a snapshot before performing offline repair operations.

# 🗁 SSH Connectivity Problems

### 🖆 Common SSH Problems

| Error | Possible Cause |
|---|---|
| Connection timed out | Firewall or routing problem |
| Connection refused | SSH service unavailable or port not listening |
| Permission denied | Authentication or account permission problem |
| Host key verification failed | Server host key changed |
| No route to host | Network route unavailable |
| Too many authentication failures | SSH agent or authentication configuration |

### 🖆 Test SSH Connectivity

Check basic network reachability:

```bash
ping SERVER_IP
```

Test TCP port 22:

```bash
nc -vz SERVER_IP 22
```

Connect with verbose output:

```bash
ssh -vvv username@SERVER_IP
```

Inspect local SSH configuration:

```bash
cat ~/.ssh/config
```

Inspect private key permissions:

```bash
chmod 600 ~/.ssh/id_ed25519
```

### 🖆 Verify SSH Service on Linux

Check service status:

```bash
sudo systemctl status ssh
```

On distributions using `sshd` as the service name:

```bash
sudo systemctl status sshd
```

Start the service:

```bash
sudo systemctl start ssh
```

Enable startup:

```bash
sudo systemctl enable ssh
```

Inspect listening ports:

```bash
sudo ss -tlnp | grep ':22'
```

Validate SSH configuration:

```bash
sudo sshd -t
```

### 🖆 SSH Authentication Investigation

Check:

* Username.
* Private key selection.
* Public key installation.
* Authorized keys permissions.
* Account status.
* SSH server configuration.
* Authentication method.
* Cloud-provided login configuration.

Inspect authorized keys:

```bash
cat ~/.ssh/authorized_keys
```

Typical permission settings:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Do not disable authentication controls as a permanent troubleshooting solution.

# 🗁 RDP Connectivity Problems

### 🖆 Common RDP Problems

Remote Desktop Protocol (RDP) problems commonly involve:

* Incorrect username or password.
* RDP service stopped.
* TCP port 3389 blocked.
* Windows firewall rules.
* Network security rules.
* NLA configuration.
* VM resource exhaustion.
* Remote Desktop licensing or policy configuration.

### 🖆 Test RDP Port Connectivity

From PowerShell:

```powershell
Test-NetConnection SERVER_IP -Port 3389
```

Inspect the Remote Desktop service:

```powershell
Get-Service TermService
```

Inspect firewall rules:

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop"
```

Inspect listening connections:

```powershell
Get-NetTCPConnection -LocalPort 3389
```

### 🖆 RDP Troubleshooting Workflow

```mermaid
flowchart TD
    START[RDP Connection Fails]
    IP[Verify IP and DNS]
    NETWORK[Test TCP 3389]
    RULES[Inspect Cloud Security Rules]
    FIREWALL[Inspect Windows Firewall]
    SERVICE[Check Remote Desktop Service]
    AUTH[Check User and NLA]
    VERIFY[Retry Connection]

    START --> IP
    IP --> NETWORK
    NETWORK --> RULES
    RULES --> FIREWALL
    FIREWALL --> SERVICE
    SERVICE --> AUTH
    AUTH --> VERIFY
```

# 🗁 CPU and Memory Problems

### 🖆 High CPU Utilization

Common causes:

* Application processing spikes.
* Infinite loops.
* Background jobs.
* Excessive concurrent requests.
* Malware or unwanted processes.
* Resource-intensive queries.
* Incorrect application configuration.

Linux investigation:

```bash
top
```

Identify high-CPU processes:

```bash
ps aux --sort=-%cpu | head -10
```

Inspect CPU information:

```bash
lscpu
```

Check load average:

```bash
uptime
```

Windows investigation:

```powershell
Get-Process |
  Sort-Object CPU -Descending |
  Select-Object -First 10
```

### 🖆 High Memory Utilization

Possible causes:

* Memory leaks.
* Large application caches.
* Excessive processes.
* Insufficient VM memory.
* Memory-intensive workloads.
* Excessive concurrent connections.

Linux commands:

```bash
free -h
```

```bash
vmstat 1 5
```

```bash
ps aux --sort=-%mem | head -10
```

Windows commands:

```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

### 🖆 Swap and Memory Pressure

Linux swap information:

```bash
swapon --show
```

Inspect memory statistics:

```bash
cat /proc/meminfo
```

Check for out-of-memory events:

```bash
sudo journalctl -k | grep -i "out of memory"
```

A VM may remain technically available while severe memory pressure causes application timeouts and slow response times.

### 🖆 CPU and Memory Troubleshooting Workflow

```mermaid
flowchart TD
    ALERT[High Resource Alert]
    METRICS[Review Resource Metrics]
    PROCESS[Identify Resource-Intensive Processes]
    LOGS[Inspect Application and System Logs]
    CAUSE[Determine Workload or Application Cause]
    ACTION[Optimize, Restart or Resize]
    VERIFY[Verify Resource Recovery]

    ALERT --> METRICS
    METRICS --> PROCESS
    PROCESS --> LOGS
    LOGS --> CAUSE
    CAUSE --> ACTION
    ACTION --> VERIFY
```

# 🗁 Disk and Filesystem Problems

### 🖆 Disk Full

Common causes:

* Growing application logs.
* Large temporary files.
* Database files.
* Container images.
* Backup accumulation.
* Unexpected application output.
* Insufficient disk allocation.

Check filesystem usage:

```bash
df -h
```

Find large directories:

```bash
sudo du -xhd1 /var
```

Find large files:

```bash
sudo find /var -type f -size +500M
```

Check inode usage:

```bash
df -i
```

A filesystem can run out of inodes even when substantial disk space remains.

### 🖆 Filesystem Read-Only

Possible causes:

* Filesystem errors.
* Storage device problems.
* Kernel protection after detecting corruption.
* Incorrect mount options.

Inspect mounts:

```bash
findmnt
```

Inspect kernel messages:

```bash
dmesg -T | tail -100
```

Investigate the underlying storage and filesystem before attempting a remount.

### 🖆 Disk Expansion Problems

After increasing a cloud disk size, the guest operating system may still show the original partition or filesystem capacity.

The expansion process commonly involves:

1. Increase the cloud volume size.
2. Confirm the operating system detects the new capacity.
3. Expand the partition if required.
4. Expand the filesystem.
5. Verify available capacity.

Inspect block devices:

```bash
lsblk
```

Inspect filesystem information:

```bash
df -hT
```

For an appropriate ext4 partition, filesystem expansion can use:

```bash
sudo resize2fs /dev/sda1
```

For an appropriate XFS filesystem, expansion can use:

```bash
sudo xfs_growfs /
```

The device, partition layout, and mount point must match the actual VM configuration.

# 🗁 VM Networking Problems

### 🖆 Network Interface Problems

Check network interfaces:

```bash
ip addr
```

Check interface status:

```bash
ip link
```

Inspect routing:

```bash
ip route
```

Check interface statistics:

```bash
ip -s link
```

Possible causes include:

* Interface disabled.
* Incorrect IP configuration.
* DHCP failure.
* Missing default route.
* Incorrect subnet.
* Network security rules.
* Route table changes.

### 🖆 Connectivity Diagnosis

Use a layered approach:

1. Check local interface configuration.
2. Verify the subnet and default gateway.
3. Test gateway reachability where ICMP is permitted.
4. Test remote IP connectivity.
5. Test the destination TCP port.
6. Check firewall and cloud security rules.
7. Investigate DNS separately.

### 🖆 Network Troubleshooting Diagram

```mermaid
flowchart TD
    VM[Virtual Machine]
    NIC[Network Interface]
    SUBNET[Subnet]
    ROUTE[Route Table]
    FIREWALL[Security Rules]
    GATEWAY[Network Gateway]
    DESTINATION[Remote Service]

    VM --> NIC
    NIC --> SUBNET
    SUBNET --> ROUTE
    ROUTE --> FIREWALL
    FIREWALL --> GATEWAY
    GATEWAY --> DESTINATION
```

### 🖆 DNS Problems

Check DNS resolution:

```bash
dig example.com
```

Check the configured resolver:

```bash
cat /etc/resolv.conf
```

Test a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

If an application cannot connect using a hostname but can connect using an IP address, investigate DNS configuration, resolution, and application-level name handling.

# 🗁 Cloud Provider VM Diagnostics

### 🖆 AWS EC2

Useful EC2 diagnostic capabilities include:

* Instance state.
* Instance status checks.
* System status checks.
* Instance reachability checks.
* EC2 console output.
* EC2 serial console where supported.
* CloudWatch metrics.
* CloudTrail activity history.
* EBS volume status.
* Systems Manager capabilities.

AWS CLI examples:

Describe an instance:

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0
```

Check instance status:

```bash
aws ec2 describe-instance-status \
  --instance-ids i-0123456789abcdef0
```

Retrieve console output:

```bash
aws ec2 get-console-output \
  --instance-id i-0123456789abcdef0
```

Check attached volumes:

```bash
aws ec2 describe-volumes \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0
```

### 🖆 Microsoft Azure Virtual Machines

Useful Azure diagnostic capabilities include:

* VM power state.
* Boot diagnostics.
* Serial console.
* VM health information.
* Activity logs.
* Network Watcher.
* Effective security rules.
* Resource metrics.
* Run Command.
* VM repair capabilities.

Azure CLI examples:

Show VM information:

```bash
az vm show \
  --resource-group my-resource-group \
  --name my-vm \
  --show-details
```

Get instance view:

```bash
az vm get-instance-view \
  --resource-group my-resource-group \
  --name my-vm
```

Start a VM:

```bash
az vm start \
  --resource-group my-resource-group \
  --name my-vm
```

Restart a VM:

```bash
az vm restart \
  --resource-group my-resource-group \
  --name my-vm
```

### 🖆 Google Cloud Compute Engine

Useful diagnostic capabilities include:

* VM instance state.
* Serial port output.
* Cloud Monitoring metrics.
* Cloud Logging.
* Network Intelligence Center.
* Firewall configuration.
* OS Login.
* Guest environment diagnostics.
* Persistent disk information.

Google Cloud CLI examples:

Describe a VM:

```bash
gcloud compute instances describe my-vm \
  --zone=asia-south1-a
```

List instances:

```bash
gcloud compute instances list
```

Retrieve serial port output:

```bash
gcloud compute instances get-serial-port-output my-vm \
  --zone=asia-south1-a
```

Start a VM:

```bash
gcloud compute instances start my-vm \
  --zone=asia-south1-a
```

# 🗁 VM Recovery and Remediation

### 🖆 Restart vs Stop and Start

| Operation | Description |
|---|---|
| Restart | Reboots the guest operating system |
| Stop | Powers off the VM |
| Start | Powers on a stopped VM |
| Deallocate | Releases certain allocated cloud compute resources where supported |
| Rebuild | Recreates a VM from an image or template |
| Restore | Recovers from a snapshot or backup |

The behavior and billing implications of these operations vary by provider.

### 🖆 Recovery Decision Process

```mermaid
flowchart TD
    ISSUE[VM Failure]
    CHECK[Check Provider Health]
    GUEST[Can Guest OS Be Accessed?]
    SERVICE[Can Application Be Recovered?]
    RESTART[Restart Application or Service]
    OSRECOVERY[Perform OS-Level Recovery]
    SNAPSHOT[Restore from Snapshot or Backup]
    REBUILD[Rebuild VM]
    VERIFY[Validate VM and Application]

    ISSUE --> CHECK
    CHECK --> GUEST
    GUEST -->|Yes| SERVICE
    GUEST -->|No| OSRECOVERY
    SERVICE -->|Yes| RESTART
    SERVICE -->|No| OSRECOVERY
    OSRECOVERY -->|Recovered| VERIFY
    OSRECOVERY -->|Not Recovered| SNAPSHOT
    SNAPSHOT -->|Recovered| VERIFY
    SNAPSHOT -->|Not Recovered| REBUILD
    REBUILD --> VERIFY
```

### 🖆 Snapshot and Backup Considerations

Before recovery operations:

* Identify the correct VM and disk.
* Check snapshot consistency.
* Preserve relevant diagnostic information.
* Confirm recovery point objectives.
* Confirm recovery time objectives.
* Verify application data consistency.
* Check dependencies and network configuration.
* Validate the restored system before production use.

A disk snapshot is not automatically equivalent to an application-consistent backup, particularly when applications are actively writing data.

# 🗁 VM Troubleshooting Best Practices

### 🖆 Monitoring

Monitor:

* VM availability.
* CPU utilization.
* Memory utilization.
* Disk capacity.
* Disk IOPS and latency.
* Network throughput.
* Network packet errors.
* Boot and instance health checks.
* Application availability.

### 🖆 Access Management

* Use managed administrative access where available.
* Restrict SSH and RDP exposure.
* Prefer private connectivity or controlled administrative access.
* Use identity-based access.
* Rotate credentials appropriately.
* Audit privileged access.
* Avoid shared administrator accounts.

### 🖆 Backup and Recovery

* Define backup schedules.
* Retain appropriate recovery points.
* Protect snapshots.
* Test restoration procedures.
* Document recovery dependencies.
* Maintain VM configuration records.
* Periodically validate recovery objectives.

### 🖆 Operational Documentation

Maintain a VM inventory containing:

| Field | Description |
|---|---|
| VM Name | Resource name |
| VM ID | Unique cloud resource identifier |
| Provider | AWS, Azure, or Google Cloud |
| Region | Deployment region |
| Operating System | Guest operating system |
| Private IP | Internal address |
| Public IP | External address, if assigned |
| Instance Size | Compute configuration |
| Disk Configuration | Attached volumes and capacity |
| Application | Hosted workload |
| Owner | Responsible team |
| Backup Policy | Configured recovery policy |
| Monitoring | Monitoring and alert configuration |

# 🗁 Practical Labs

### 🖆 Lab: Diagnose an Unreachable Linux VM

Tasks:

* Deploy a Linux VM.
* Confirm its cloud state.
* Test network reachability.
* Test SSH port connectivity.
* Inspect security rules.
* Verify SSH service status.
* Review system logs.
* Restore access.

Expected commands:

```bash
ping SERVER_IP
nc -vz SERVER_IP 22
ssh -vvv username@SERVER_IP
sudo systemctl status ssh
sudo journalctl -u ssh -n 100
```

### 🖆 Lab: Diagnose High CPU and Memory Usage

Tasks:

* Deploy a test VM.
* Generate controlled CPU load.
* Observe resource metrics.
* Identify high-resource processes.
* Inspect system logs.
* Stop the test workload.
* Verify resource recovery.

### 🖆 Lab: Troubleshoot a Full Disk

Tasks:

* Create test files.
* Monitor filesystem utilization.
* Identify large directories.
* Check inode consumption.
* Remove disposable test data.
* Verify filesystem recovery.

### 🖆 Lab: Investigate a Failed Boot

Tasks:

* Create a recoverable test VM.
* Examine boot diagnostics.
* Review serial console output.
* Inspect boot-related logs.
* Identify a simulated boot problem.
* Use a supported recovery method.
* Verify successful startup.

### 🖆 Lab: Troubleshoot RDP Access

Tasks:

* Deploy a Windows VM.
* Verify VM state.
* Test TCP port 3389.
* Inspect network security rules.
* Check Windows firewall.
* Verify Remote Desktop service.
* Test authentication.
* Restore connectivity.

### 🖆 Lab: Recover a VM from a Snapshot

Tasks:

* Create a test VM.
* Create a disk snapshot.
* Introduce a controlled filesystem problem.
* Restore a recovery disk.
* Attach it to a recovery VM.
* Inspect and repair the filesystem.
* Restore the disk to the original VM.
* Verify operating system and application health.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are the main layers involved in VM troubleshooting?
2. Why does a running VM state not guarantee application availability?
3. What is the difference between infrastructure health and application health?
4. What are common causes of Linux boot failures?
5. How can you inspect failed systemd services?
6. What does SSH connection timeout usually indicate?
7. How can you test TCP port 22?
8. Which Windows service provides Remote Desktop functionality?
9. How can you identify high-CPU processes on Linux?
10. How can you investigate memory pressure?
11. What is the difference between disk capacity exhaustion and inode exhaustion?
12. Why might a VM still show its old filesystem size after cloud disk expansion?
13. What is the purpose of a serial console?
14. When is a rescue VM useful?
15. What is the difference between restarting and rebuilding a VM?
16. Why should snapshots be created before certain recovery operations?
17. Which AWS tools can help investigate EC2 instance health?
18. Which Azure capabilities can help diagnose VM boot problems?
19. How can Google Cloud serial port output support troubleshooting?
20. Why must application health be verified after VM recovery?

### 🖆 Practical Assignment

Prepare a complete VM troubleshooting runbook for an organization operating Linux and Windows cloud VMs.

Include:

* VM availability checks.
* Boot failure investigation.
* SSH troubleshooting.
* RDP troubleshooting.
* CPU and memory diagnostics.
* Disk and filesystem investigation.
* Network and DNS checks.
* Cloud-provider diagnostic procedures.
* Snapshot and recovery procedures.
* Incident documentation.
* Recovery verification.

For each scenario, record:

* Problem description.
* Symptoms.
* Diagnostic commands.
* Evidence collected.
* Root cause.
* Corrective action.
* Verification steps.
* Preventive measures.

# 🗁 Summary

VM troubleshooting requires investigation across cloud infrastructure, virtualization, operating systems, networking, storage, and application layers.

Start by verifying the VM state and provider health, then investigate operating system access, resource utilization, networking, and application dependencies.

Use cloud-native diagnostics alongside operating system tools. Preserve evidence before recovery operations, verify application functionality after remediation, and document preventive improvements.

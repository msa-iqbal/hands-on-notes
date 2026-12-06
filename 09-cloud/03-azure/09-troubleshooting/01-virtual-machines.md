# Troubleshooting Azure Virtual Machines

Azure Virtual Machine troubleshooting is the process of identifying, diagnosing, and resolving problems affecting virtual machine availability, connectivity, performance, configuration, and operating system behavior.

Azure VMs can experience problems at different layers:

* Azure infrastructure and platform.
* Virtual machine configuration.
* Operating system.
* Network connectivity.
* Storage and disks.
* Applications and services.
* Identity and access.

Effective troubleshooting requires identifying the affected layer, collecting relevant evidence, isolating the root cause, and applying the appropriate corrective action.

# 🗁 Common Virtual Machine Problems

| Problem | Possible Symptoms |
|---|---|
| VM fails to start | Start operation fails or VM remains unavailable |
| VM is unreachable | SSH or RDP connection fails |
| High CPU utilization | Applications respond slowly |
| Memory exhaustion | Processes crash or the OS becomes unresponsive |
| Disk capacity exhausted | Applications cannot write files |
| Disk performance issues | Slow application and database operations |
| Network connectivity failure | VM cannot reach required endpoints |
| Boot failure | Operating system does not load |
| Extension failure | VM extension provisioning reports an error |
| Authentication failure | SSH, RDP, or operating system login is unsuccessful |

# 🗁 Troubleshooting Architecture

A virtual machine depends on multiple interconnected Azure services and operating system components.

```mermaid
flowchart TD
    A["Virtual Machine Problem"] --> B["Azure Platform"]
    A --> C["VM Configuration"]
    A --> D["Operating System"]
    A --> E["Networking"]
    A --> F["Storage"]
    A --> G["Application"]

    B --> H["Azure Resource Health"]
    C --> I["VM Configuration Review"]
    D --> J["Boot and OS Diagnostics"]
    E --> K["Network Diagnostics"]
    F --> L["Disk Diagnostics"]
    G --> M["Application Logs"]

    H --> N["Root Cause Analysis"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N

    N --> O["Corrective Action"]
    O --> P["Validate Recovery"]
```

# 🗁 Initial Troubleshooting Checklist

Before changing the VM configuration, collect basic information.

1. Identify the affected VM and resource group.
2. Confirm the subscription and Azure region.
3. Check the VM power state.
4. Review Azure Resource Health.
5. Inspect recent Activity Log events.
6. Check VM configuration and recent changes.
7. Review network interfaces and security rules.
8. Inspect disk attachment and capacity.
9. Review boot diagnostics and operating system logs.
10. Determine whether the problem affects one VM or multiple resources.

Avoid restarting or redeploying a VM before collecting relevant diagnostic information when the existing state may help identify the root cause.

# 🗁 Inspecting Virtual Machine Status

Azure CLI can retrieve the VM's current configuration and power state.

### 🖆 List Virtual Machines

```bash
az vm list \
  --resource-group "<RESOURCE_GROUP>" \
  --output table
```

### 🖆 Inspect VM Details

```bash
az vm show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output json
```

### 🖆 Retrieve Power State

```bash
az vm get-instance-view \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --query "instanceView.statuses[].displayStatus" \
  --output table
```

Common power states include:

| State | Meaning |
|---|---|
| VM running | VM is running |
| VM stopped | VM is stopped |
| VM deallocated | VM compute resources are released |
| VM starting | VM is starting |
| VM stopping | VM is stopping |
| VM deallocating | VM is being deallocated |

A running VM does not necessarily mean the operating system or application is healthy.

# 🗁 VM Fails to Start

A VM may fail to start because of:

* Invalid configuration.
* Insufficient regional capacity.
* Quota restrictions.
* Platform-related problems.
* Disk or boot failures.
* Resource provider errors.
* Failed extensions or provisioning operations.

### 🖆 Investigation

1. Check the VM instance view.
2. Review the Activity Log for failed operations.
3. Inspect Azure Resource Health.
4. Check the VM size and regional availability.
5. Review attached disk configuration.
6. Inspect boot diagnostics if the OS does not start.

### 🖆 Start a Virtual Machine

```bash
az vm start \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>"
```

### 🖆 Check the Operation Result

```bash
az vm get-instance-view \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output json
```

If the start operation fails, inspect the returned error details rather than repeatedly retrying the same operation.

# 🗁 VM Is Running but Unreachable

A VM can report a running state while SSH or RDP connections fail.

Possible causes include:

* Incorrect public IP address.
* Network Security Group restrictions.
* Incorrect route configuration.
* Guest operating system firewall rules.
* SSH or RDP service stopped.
* Incorrect username or credentials.
* Routing or DNS problems.
* Application or operating system resource exhaustion.

### 🖆 Troubleshooting Flow

```mermaid
flowchart TD
    A["VM Is Unreachable"] --> B["Check VM Power State"]
    B --> C{"VM Running?"}
    C -->|No| D["Investigate Startup"]
    C -->|Yes| E["Check IP Configuration"]
    E --> F["Check NSG Rules"]
    F --> G["Check Routes"]
    G --> H["Check Guest Firewall"]
    H --> I["Check SSH or RDP Service"]
    I --> J["Test Connection"]
    J --> K["Identify Root Cause"]
```

# 🗁 Troubleshooting SSH Connectivity

Linux virtual machines commonly use SSH over TCP port 22.

### 🖆 Check Public IP Address

```bash
az vm list-ip-addresses \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output table
```

### 🖆 Test SSH Connectivity

From a client machine:

```bash
ssh -vvv username@<PUBLIC_IP>
```

The verbose output can help identify authentication, connection, and protocol problems.

### 🖆 Check Network Security Group Rules

List network interfaces attached to the VM.

```bash
az vm show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --query "networkProfile.networkInterfaces[].id" \
  --output tsv
```

Inspect the associated NSG and its rules.

```bash
az network nsg list \
  --resource-group "<RESOURCE_GROUP>" \
  --output table
```

Check that the required inbound rule permits TCP port 22 from the intended client source.

### 🖆 Check the SSH Service

If another management channel is available, inspect the SSH service inside the Linux VM.

Ubuntu and Debian:

```bash
sudo systemctl status ssh
```

RHEL-based systems commonly use:

```bash
sudo systemctl status sshd
```

Restart the service when appropriate:

```bash
sudo systemctl restart ssh
```

# 🗁 Troubleshooting RDP Connectivity

Windows virtual machines commonly use Remote Desktop Protocol over TCP port 3389.

### 🖆 Check the Public IP

```bash
az vm list-ip-addresses \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output table
```

### 🖆 Test RDP Connectivity

From Windows PowerShell:

```powershell
Test-NetConnection <PUBLIC_IP> -Port 3389
```

A successful TCP test confirms that the tested port is reachable from that client. It does not guarantee successful authentication or a healthy Remote Desktop session.

### 🖆 Check RDP Service

If another management channel is available, inspect the Remote Desktop Services service.

```powershell
Get-Service TermService
```

Restart the service only when appropriate:

```powershell
Restart-Service TermService
```

Also inspect:

* Windows Defender Firewall rules.
* Network Security Group rules.
* Local security policies.
* User account permissions.
* Remote Desktop configuration.

# 🗁 High CPU Utilization

High CPU utilization can cause slow responses, application timeouts, and system instability.

Possible causes:

* Excessive application workload.
* Infinite loops or inefficient code.
* Too many concurrent processes.
* Background jobs.
* Malware or unexpected processes.
* Insufficient VM compute capacity.

### 🖆 Inspect CPU Metrics

Azure Monitor provides platform metrics for virtual machines, including CPU percentage.

Use Metrics Explorer to inspect:

* Average CPU utilization.
* Maximum CPU utilization.
* Time-based CPU trends.

### 🖆 Check CPU from Linux

```bash
top
```

Or:

```bash
htop
```

Additional process inspection:

```bash
ps aux --sort=-%cpu | head
```

### 🖆 Check CPU from Windows

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

### 🖆 Resolution

* Identify CPU-intensive processes.
* Optimize application code.
* Reduce unnecessary background processing.
* Review workload concurrency.
* Resize the VM when additional compute capacity is justified.
* Consider VM Scale Sets or other scaling approaches for workloads that need horizontal scaling.

# 🗁 Memory Problems

Memory exhaustion can cause application failures, slow response times, and operating system instability.

Common symptoms include:

* Processes being terminated.
* Applications failing to allocate memory.
* Excessive paging or swapping.
* Slow system performance.
* Out-of-memory errors.

### 🖆 Check Memory on Linux

```bash
free -h
```

Inspect processes:

```bash
ps aux --sort=-%mem | head
```

Inspect swap usage:

```bash
swapon --show
```

### 🖆 Check Memory on Windows

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

Inspect processes:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id, WorkingSet64
```

### 🖆 Resolution

* Identify processes consuming excessive memory.
* Investigate memory leaks.
* Optimize application memory usage.
* Review cache and worker configurations.
* Add memory capacity by selecting an appropriate VM size.
* Monitor memory trends over time.

Azure platform metrics do not automatically expose every guest operating system memory measurement. Guest-level memory monitoring may require Azure Monitor Agent and an appropriate Data Collection Rule.

# 🗁 Disk Space Problems

A VM can become unstable when its operating system or data disk runs out of available space.

Typical symptoms:

* Applications cannot write files.
* Database operations fail.
* Logs cannot be generated.
* Operating system updates fail.
* Temporary files cannot be created.

### 🖆 Check Disk Space on Linux

```bash
df -h
```

Identify large directories:

```bash
sudo du -sh /var/* 2>/dev/null
```

Find large files:

```bash
sudo find /var -type f -size +500M -exec ls -lh {} \;
```

### 🖆 Check Disk Space on Windows

```powershell
Get-Volume
```

Inspect logical disks:

```powershell
Get-CimInstance Win32_LogicalDisk |
    Select-Object DeviceID, Size, FreeSpace
```

### 🖆 Resolution

* Remove unnecessary temporary files.
* Rotate or archive large logs.
* Clean application caches.
* Move suitable data to separate storage.
* Expand the disk when required.
* Extend the partition and filesystem after increasing disk capacity.

Increasing an Azure managed disk's capacity does not automatically extend the guest operating system partition or filesystem.

# 🗁 Disk Performance Problems

Disk performance issues can affect databases, application response times, and operating system operations.

Possible causes include:

* High disk latency.
* Excessive read or write operations.
* Throughput limits.
* IOPS limits.
* Disk bursting limits.
* Incorrect disk configuration.
* Shared workload contention.

### 🖆 Linux Disk Inspection

```bash
iostat -xz 1 5
```

The `iostat` command is provided by the `sysstat` package on many Linux distributions.

Inspect block devices:

```bash
lsblk
```

### 🖆 Windows Disk Inspection

```powershell
Get-Disk
```

Inspect volumes:

```powershell
Get-Volume
```

### 🖆 Azure Monitor Metrics

Review available disk-related metrics, such as:

* Disk read operations.
* Disk write operations.
* Disk read bytes.
* Disk write bytes.
* Disk latency metrics where exposed.
* VM cached and uncached disk performance indicators where supported.

Metric availability depends on the VM and disk configuration.

### 🖆 Resolution

* Identify the disk causing the bottleneck.
* Review workload IOPS and throughput requirements.
* Inspect disk SKU and performance limits.
* Separate workloads with conflicting I/O patterns.
* Consider a higher-performance disk.
* Review caching configuration where appropriate.

# 🗁 Boot Diagnostics

Boot Diagnostics helps troubleshoot virtual machines that fail during operating system startup.

It can provide:

* Boot screenshots.
* Serial console output.
* Startup error information.

It is particularly useful when:

* Linux fails to boot.
* Windows becomes stuck during startup.
* The VM shows an unexpected boot error.
* The operating system cannot be accessed through SSH or RDP.

### 🖆 Check Boot Diagnostics Configuration

```bash
az vm boot-diagnostics get-boot-log \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>"
```

The command retrieves the available serial console boot log when supported and accessible.

You can also inspect boot diagnostics in the Azure portal:

1. Open the virtual machine.
2. Select Boot diagnostics.
3. Review the screenshot.
4. Inspect serial log output when available.
5. Identify the startup stage where the failure occurs.

### 🖆 Boot Diagnostics Workflow

```mermaid
flowchart TD
    A["VM Startup Failure"] --> B["Open Boot Diagnostics"]
    B --> C["Inspect Screenshot"]
    B --> D["Inspect Serial Log"]
    C --> E["Identify Boot Failure"]
    D --> E
    E --> F["Choose Recovery Method"]
    F --> G["Apply Correction"]
    G --> H["Restart and Validate"]
```

# 🗁 Serial Console

Azure Serial Console provides a text-based console for troubleshooting supported virtual machines.

It can be useful when:

* Network connectivity is unavailable.
* SSH or RDP is not working.
* The operating system has startup problems.
* Network configuration prevents remote access.

Serial Console access depends on VM, operating system, boot configuration, and Azure permissions.

For Linux, it can provide access to a serial console session when the guest is configured appropriately.

For Windows, Serial Console can provide access to supported special administrative console functionality.

Serial Console is not a replacement for all operating system recovery procedures.

# 🗁 VM Agent and Extension Problems

The Azure VM Agent enables communication between the Azure platform and the guest operating system for supported management operations.

Extensions provide additional VM capabilities, such as:

* Monitoring.
* Configuration management.
* Custom scripts.
* Guest diagnostics.
* Security management.

Problems with the VM Agent or extensions can cause provisioning failures and prevent management operations from completing.

### 🖆 Inspect VM Extensions

```bash
az vm extension list \
  --resource-group "<RESOURCE_GROUP>" \
  --vm-name "<VM_NAME>" \
  --output table
```

### 🖆 Inspect VM Agent Status

```bash
az vm get-instance-view \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --query "instanceView.vmAgent" \
  --output json
```

### 🖆 Inspect Extension Details

```bash
az vm extension show \
  --resource-group "<RESOURCE_GROUP>" \
  --vm-name "<VM_NAME>" \
  --name "<EXTENSION_NAME>" \
  --output json
```

### 🖆 Resolution

* Confirm the VM Agent is installed and healthy.
* Review extension provisioning status.
* Inspect extension-specific logs inside the guest OS.
* Verify outbound connectivity to required Azure endpoints.
* Check extension compatibility with the operating system.
* Review extension configuration and permissions.

Avoid repeatedly reinstalling extensions without first identifying the underlying failure.

# 🗁 Network Troubleshooting

Network problems may prevent a VM from reaching other resources or external services.

Common causes include:

* Incorrect subnet configuration.
* Network Security Group restrictions.
* User-defined routes.
* Incorrect DNS configuration.
* Missing public IP.
* Firewall restrictions.
* VPN or peering configuration.
* Network interface problems.

### 🖆 Inspect Network Interfaces

```bash
az vm show \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --query "networkProfile.networkInterfaces" \
  --output json
```

### 🖆 Inspect Network Interface Details

```bash
az network nic list \
  --resource-group "<RESOURCE_GROUP>" \
  --output table
```

### 🖆 Inspect IP Configuration

```bash
az network nic ip-config list \
  --resource-group "<RESOURCE_GROUP>" \
  --nic-name "<NIC_NAME>" \
  --output table
```

### 🖆 Test Connectivity from Linux

```bash
ping <DESTINATION_IP>
```

```bash
traceroute <DESTINATION_IP>
```

```bash
curl -v https://example.com
```

Some networks block ICMP, so an unsuccessful ping does not necessarily indicate that TCP connectivity is unavailable.

### 🖆 Test Connectivity from Windows

```powershell
Test-NetConnection <DESTINATION_IP> -Port 443
```

```powershell
tracert <DESTINATION_IP>
```

```powershell
Resolve-DnsName example.com
```

# 🗁 Network Watcher

Azure Network Watcher provides network diagnostic and troubleshooting capabilities.

Useful features include:

| Feature | Purpose |
|---|---|
| IP flow verify | Determines whether traffic is allowed or denied by NSG rules |
| Connection troubleshoot | Diagnoses connectivity between supported endpoints |
| Next hop | Identifies the next hop for traffic from a VM |
| Effective security rules | Displays effective NSG rules for a network interface |
| Packet capture | Captures network traffic for analysis |
| Connection monitor | Monitors connectivity and performance between endpoints |

### 🖆 Check Effective Security Rules

```bash
az network nic list-effective-nsg \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<NIC_NAME>" \
  --output json
```

### 🖆 Check the Next Hop

```bash
az network watcher show-next-hop \
  --resource-group "<NETWORK_WATCHER_RESOURCE_GROUP>" \
  --vm "<VM_NAME>" \
  --nic "<NIC_NAME>" \
  --source-ip "<SOURCE_PRIVATE_IP>" \
  --dest-ip "<DESTINATION_IP>" \
  --output json
```

The Network Watcher resource group and region must correspond to the appropriate Network Watcher configuration.

### 🖆 Verify an IP Flow

```bash
az network watcher test-ip-flow \
  --resource-group "<RESOURCE_GROUP>" \
  --vm "<VM_NAME>" \
  --nic "<NIC_NAME>" \
  --direction Inbound \
  --protocol TCP \
  --local "<VM_PRIVATE_IP>:22" \
  --remote "<CLIENT_PUBLIC_IP>:55000" \
  --output json
```

The result identifies whether the tested traffic is allowed or denied and the applicable security rule.

# 🗁 Azure Resource Health

Azure Resource Health provides information about the availability of individual Azure resources.

It helps distinguish between:

* Platform-related availability problems.
* Resource-specific health issues.
* User-initiated operations.
* Temporary service interruptions.

Resource Health can be inspected through the Azure portal.

For a virtual machine:

1. Open the VM resource.
2. Select Resource Health.
3. Review the current health state.
4. Inspect available event details.
5. Correlate the event with Activity Log and monitoring information.

Resource Health and VM power state provide different information. A VM can be running while an application inside it is unhealthy.

# 🗁 Activity Log Investigation

Activity Log helps identify resource-management changes that may have caused a VM problem.

Examples include:

* VM restart operations.
* VM deletion or redeployment.
* Network interface modifications.
* NSG rule changes.
* Disk detachment.
* VM size changes.
* Role assignment changes.

### 🖆 Retrieve Recent VM Events

```bash
az monitor activity-log list \
  --resource-group "<RESOURCE_GROUP>" \
  --offset 24h \
  --output table
```

### 🖆 Filter by Resource ID

```bash
az monitor activity-log list \
  --resource-id "<VM_RESOURCE_ID>" \
  --offset 7d \
  --output json
```

Review the event timestamp, caller, operation, status, and correlation ID.

# 🗁 VM Recovery Options

Azure provides several recovery mechanisms for different failure scenarios.

| Recovery Option | Purpose |
|---|---|
| Restart | Restarts the VM |
| Redeploy | Moves the VM to a different host while preserving its underlying VM configuration and attached resources |
| Repair VM | Uses a repair workflow to troubleshoot certain operating system problems |
| Restore from backup | Recovers VM data from a configured backup |
| Disk recovery | Restores or replaces an operating system or data disk |
| Serial Console | Provides a console-based troubleshooting interface |

Choose the recovery mechanism based on the actual failure.

### 🖆 Restart a VM

```bash
az vm restart \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>"
```

### 🖆 Redeploy a VM

```bash
az vm redeploy \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>"
```

Redeployment is useful for certain underlying host-related problems. It does not repair corrupted operating system files or incorrect guest configuration.

It can also result in temporary loss of ephemeral data and changes to temporary host-associated resources. Review the implications before using it.

### 🖆 Repair a Linux VM

Azure provides repair workflows for supported VM recovery scenarios.

A typical repair process involves:

1. Stop the affected VM when required by the recovery procedure.
2. Use a supported repair workflow to create a temporary repair VM.
3. Attach or access the affected OS disk.
4. Inspect and repair the filesystem or operating system configuration.
5. Restore the repaired disk to the original VM.
6. Start the original VM.
7. Validate operating system and application health.

The exact steps depend on the repair method and the failure scenario.

# 🗁 Backup and Restore Troubleshooting

Azure Backup can protect virtual machines and support recovery from data loss or certain VM failures.

Common recovery scenarios include:

* Accidental file deletion.
* Operating system corruption.
* Data disk loss.
* Application data recovery.
* Full VM restoration.

Before restoring, identify:

* The required recovery point.
* Whether the recovery should restore the full VM or selected files.
* The destination resource group.
* Disk and network configuration requirements.
* The impact on the existing VM.

A restore operation should be validated before production traffic is redirected to the recovered workload.

# 🗁 Performance Troubleshooting Workflow

A systematic workflow helps avoid unnecessary configuration changes.

```mermaid
flowchart TD
    A["Performance Complaint"] --> B["Identify Affected Workload"]
    B --> C["Review Azure Metrics"]
    C --> D["Inspect CPU and Memory"]
    D --> E["Inspect Disk Performance"]
    E --> F["Inspect Network Performance"]
    F --> G["Review Application Telemetry"]
    G --> H["Identify Bottleneck"]
    H --> I["Apply Optimization"]
    I --> J["Measure Performance Again"]
    J --> K{"Issue Resolved?"}
    K -->|No| H
    K -->|Yes| L["Document Findings"]
```

# 🗁 Practical Lab: Diagnose an Unreachable Linux VM

This lab demonstrates a structured process for investigating SSH connectivity failures.

### 🖆 Prerequisites

* An Azure subscription.
* An existing Linux VM.
* Azure CLI installed.
* Permission to inspect VM and network resources.
* A client machine with an SSH client.

### 🖆 Step 1: Inspect the VM

```bash
az vm get-instance-view \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output json
```

Confirm that the VM is running.

### 🖆 Step 2: Retrieve the Public IP

```bash
az vm list-ip-addresses \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<VM_NAME>" \
  --output table
```

Confirm that the expected public IP is assigned.

### 🖆 Step 3: Test SSH Connectivity

From the client machine:

```bash
ssh -vvv username@<PUBLIC_IP>
```

Record the exact error.

Examples:

* Connection timed out.
* Connection refused.
* Permission denied.
* Host key verification failed.

Each error points to a different possible failure layer.

### 🖆 Step 4: Inspect Network Security Rules

Identify the NIC and its effective NSG rules.

```bash
az network nic list-effective-nsg \
  --resource-group "<RESOURCE_GROUP>" \
  --name "<NIC_NAME>" \
  --output json
```

Confirm that inbound TCP port 22 is allowed from the intended source.

### 🖆 Step 5: Test Network Flow

```bash
az network watcher test-ip-flow \
  --resource-group "<RESOURCE_GROUP>" \
  --vm "<VM_NAME>" \
  --nic "<NIC_NAME>" \
  --direction Inbound \
  --protocol TCP \
  --local "<VM_PRIVATE_IP>:22" \
  --remote "<CLIENT_PUBLIC_IP>:55000"
```

Investigate the matching security rule if the traffic is denied.

### 🖆 Step 6: Inspect Guest OS Services

If an alternative management method is available, inspect SSH:

```bash
sudo systemctl status ssh
```

Check the firewall:

```bash
sudo ufw status verbose
```

The firewall tool and service name depend on the Linux distribution.

### 🖆 Step 7: Apply the Correction

Examples:

* Correct an NSG rule.
* Correct a route.
* Start the SSH service.
* Fix the guest firewall.
* Correct the IP address or DNS configuration.

### 🖆 Step 8: Validate Recovery

```bash
ssh username@<PUBLIC_IP>
```

Confirm that the connection succeeds and that the VM remains healthy.

# 🗁 Troubleshooting Best Practices

* Start with the actual symptoms rather than assuming the cause.
* Check Azure Resource Health before making infrastructure changes.
* Review Activity Log for recent configuration changes.
* Use Azure Monitor metrics to identify performance trends.
* Use Boot Diagnostics for startup problems.
* Use Network Watcher for connectivity investigations.
* Inspect guest operating system logs.
* Distinguish Azure platform issues from guest OS problems.
* Avoid unnecessary restarts and redeployments.
* Preserve diagnostic evidence during incidents.
* Validate application health after recovery.
* Document the root cause and corrective action.

# 🗁 Knowledge Check

1. What are the main layers involved in Azure VM troubleshooting?
2. How can you inspect a VM's power state using Azure CLI?
3. Why can a running VM still be unreachable?
4. What is the difference between an SSH connection timeout and an authentication failure?
5. How can you identify CPU-intensive processes in Linux?
6. Which Linux commands help inspect disk capacity?
7. What is Azure Boot Diagnostics?
8. When is Serial Console useful?
9. What is the purpose of the Azure VM Agent?
10. How does Network Watcher IP flow verify help diagnose NSG problems?
11. What is the difference between Resource Health and VM power state?
12. What does redeploying a VM do?
13. Why does increasing a managed disk's size not automatically extend the guest filesystem?
14. Which Azure monitoring tools can help identify VM performance bottlenecks?

# 🗁 Summary

Azure VM troubleshooting requires a systematic investigation of the Azure platform, VM configuration, operating system, network, storage, and application layers.

Azure Monitor, Activity Log, Resource Health, Boot Diagnostics, Serial Console, and Network Watcher provide important diagnostic capabilities.

By collecting evidence, isolating the affected layer, applying targeted corrections, and validating recovery, administrators can resolve VM problems more efficiently and improve workload reliability.
